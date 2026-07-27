# AI Agent 中间件：Redis、消息队列与缓存

## Q1: Redis 在 AI Agent 系统中可能有哪些应用场景？如何设计缓存策略？

### 原理剖析

**先给结论：Redis 在 AI Agent 中应定位为“低延迟、可共享、可过期的派生状态层”，而不是对话、审计、工作流定义等事实数据的唯一真相源。** 先按收益接入精确缓存、限流和跨实例去重；只有多实例、异步长任务或短期会话恢复确有需求时，再扩展到分布式会话、队列和锁。当前项目并未发现活跃的 Redis 客户端配置、连接或调用；`go.sum` 仅保留了旧的 `go-redis/v8` 模块校验记录，不能据此认定 Redis 已接入。`go.sum:87 github.com/go-redis/redis/v8`

项目现有缓存是单进程内存缓存：外部 MCP 工具列表缓存 60 秒，且通过缓存条目中的更新时间判定新鲜度。`internal/mcp/external_manager.go:18 externalToolListCacheTTL`、`internal/mcp/external_manager.go:25 toolListCacheEntry` 工作流编译结果则以“工作流 ID + 版本号”作为键，命中直接复用，保存或删除工作流后失效。`internal/workflow/types.go:72 cacheKey`、`internal/workflow/engine.go:91 Engine.getOrCompile`、`internal/handler/workflow.go:188 WorkflowHandler.save`、`internal/handler/workflow.go:205 WorkflowHandler.Delete` 因而 Redis 的第一价值不是“把所有数据搬进去”，而是将这些**可重新计算、跨副本共享且允许短暂过期**的缓存从 L1 进程内存扩展为 L2 Redis。

#### 1. AI Agent 中适合 Redis 的场景

| 场景 | 推荐缓存/数据 | 键必须包含的上下文 | 不应缓存或必须绕过的情况 |
|---|---|---|---|
| LLM 精确响应缓存 | 幂等、确定性较高的问答结果 | 租户、用户/权限范围、模型与参数、系统提示词版本、工具集版本、知识库版本、规范化输入 | 高风险决策、要求实时数据的提问、温度较高的创作、含敏感结果 |
| Embedding / RAG 检索缓存 | 文本向量、检索候选 ID 与分数 | 嵌入模型版本、文本规范化版本、知识库/索引版本、检索参数、`risk_type`、权限范围 | 直接跨用户缓存文档正文；权限或索引变更后仍复用旧结果 |
| MCP 元数据与只读工具结果 | 工具列表、Schema、健康状态；短时幂等读取结果 | MCP 服务名、配置/Schema 版本、租户、目标资源、授权摘要 | 写操作、扫描/删除/下单等副作用调用，以及需要人工确认的高风险操作 |
| 会话与运行态 | 短期会话、流式连接路由、运行进度、幂等键 | 会话 ID、运行 ID、租户、过期时间 | 审计轨迹、最终业务记录；它们应落在持久化数据库 |
| 分布式限流与配额 | 用户/租户/模型/工具维度的令牌桶或滑动窗口计数 | 租户、用户、模型、工具、时间窗口 | 仅在应用内用普通 map 计数；多副本下会失真 |
| 异步任务协调 | 任务队列、延迟重试、消费者进度、短租约锁 | 任务 ID、幂等键、重试次数、可见性/过期时间 | 无幂等设计的危险操作；消费者必须可重放并写入审计 |

RAG 检索缓存是本项目较自然的候选：路线图已明确提出“相同 query + risk_type 短期缓存”，但它目前仍是待办而非现有功能。`docs/interview/TODO.md:163 Phase 3（大规模）— 架构升级`、`docs/interview/TODO.md:168 检索结果缓存` 对 MCP 而言，当前实现已经证明“工具目录”适合短 TTL：连接正常时先读新鲜缓存，过期但仍有旧值时立即返回旧值并触发后台刷新，远端拉取失败时再降级为旧缓存。`internal/mcp/external_manager.go:393 ExternalMCPManager.getToolsForClient`、`internal/mcp/external_manager.go:422 ExternalMCPManager.getCachedTools`、`internal/mcp/external_manager.go:523 ExternalMCPManager.triggerToolListRefresh`

#### 2. 推荐的缓存策略：Cache-Aside + L1/L2 + 显式失效

读路径建议采用 **L1 本地缓存 → L2 Redis → 权威数据源/远端服务**：L1 降低热点网络开销，L2 在多副本间共享；L2 未命中时由一个请求回源、写回带 TTL 的结果，其余请求等待或读取旧值。写路径应先提交权威数据源，再删除或按版本淘汰相关缓存；不要先更新缓存再异步写数据库，否则失败时会产生“缓存比事实更新”的假象。项目的工作流缓存正是版本化键加写后失效的雏形。`internal/workflow/types.go:72 cacheKey`、`internal/workflow/engine.go:50 InvalidateCompiledCache`、`internal/handler/workflow.go:188 WorkflowHandler.save`

键不要直接拼用户原文，推荐采用如下逻辑结构：

```text
csai:{env}:{tenant}:{scope}:{domain}:v{schema_or_source_version}:{sha256(canonical_input)}
```

其中 `canonical_input` 必须是稳定序列化后的请求，而不是只取 query。对于 LLM 结果，应纳入模型提供方/模型名、采样参数、系统提示词版本、工具定义哈希、知识库版本和安全策略版本；对于 RAG，应纳入嵌入模型、索引版本、召回/重排参数、`risk_type` 与权限摘要。**权限边界必须进入键**，否则同一个 query 的缓存可能让低权限用户读到高权限用户的检索结果。

值建议使用带元数据的 envelope，而不是裸字符串：

```json
{
  "data": {"...": "..."},
  "created_at": "2026-07-23T10:00:00Z",
  "soft_expire_at": "2026-07-23T10:01:00Z",
  "hard_expire_at": "2026-07-23T10:05:00Z",
  "source_version": "kb-42",
  "trace_id": "..."
}
```

`soft_expire` 到期后，可对低风险的只读元数据采用 stale-while-revalidate：先返回旧值、后台刷新；`hard_expire` 后必须同步回源。项目的外部 MCP 工具列表已经实现了同类思路：60 秒内视为新鲜；过期但存在值时异步刷新；断连或拉取失败时可使用旧缓存。`internal/mcp/external_manager.go:440 ExternalMCPManager.isToolCacheFresh`、`internal/mcp/external_manager.go:463 ExternalMCPManager.getAnyCachedTools`、`internal/mcp/external_manager.go:523 ExternalMCPManager.triggerToolListRefresh` 高风险动作、授权校验、实时资产状态和用户显式“强制刷新”则必须 bypass cache。

#### 3. TTL、击穿和一致性的工程细节

TTL 应按数据变化速度和错误代价分层，而不是全局一个值：工具 Schema/目录可从几十秒开始；RAG 候选通常是分钟级并由索引版本失效；embedding 可更长，但必须随嵌入模型版本切换；外部只读工具结果通常仅秒到分钟级；写操作结果不作为通用缓存。TTL 要加入少量随机抖动，避免大量键同时过期。

为避免缓存击穿，同一个键的回源要合并。当前 MCP 工具列表以 `listToolsInflight` 记录正在进行的拉取，后续请求等待同一结果，成功后再更新缓存；这就是单实例 singleflight 的实现。`internal/mcp/external_manager.go:31 listToolsInflight`、`internal/mcp/external_manager.go:473 ExternalMCPManager.listToolsDeduped`、`internal/mcp/external_manager.go:531 ExternalMCPManager.updateToolCache` 部署多副本后，可保留本地合并，并只在 L2 未命中回源的临界段使用 Redis 短租约锁或原子脚本；锁超时必须可恢复，真正的防重依据仍应是任务/工具的幂等键与权威记录。

失效优先级是：**版本化键 > 事件驱动删除 > 短 TTL 兜底**。例如工作流 ID 与版本构成键，编辑后清除该 ID 的旧编译产物。`internal/workflow/engine.go:50 InvalidateCompiledCache`、`internal/workflow/engine.go:58 InvalidateCompiledCache` 对知识库文档更新、MCP 配置变更、权限变更和用户删除请求，应发布失效事件并按租户/资源前缀删除；TTL 只负责处理漏网和远端异常，不能代替一致性设计。项目在用户主动刷新外部工具时已显式清空全部工具列表缓存。`internal/handler/config.go:361 ConfigHandler.GetTools`、`internal/handler/config.go:561 ConfigHandler.GetTools`、`internal/mcp/external_manager.go:516 ExternalMCPManager.InvalidateAllToolCaches`

最后要把缓存视为可观测的性能层：记录 L1/L2 命中率、回源耗时、旧值服务次数、锁等待、失效延迟、Redis 错误率、键大小和按租户的命中分布，并把 `trace_id` 贯穿 Agent、工具与缓存。不要把 API Key、原始敏感工具输出或完整长期对话不加控制地放入 Redis；设置最小 TTL、访问控制、加密/脱敏和删除联动。项目当前的业务数据使用 SQLite（WAL 模式）打开，因此在引入 Redis 后仍应让 SQLite/后续主库承担工作流定义、会话事实和审计等持久化职责。`internal/database/database.go:122 NewDB`、`internal/database/database.go:124 NewDB`

### 结合代码的实现总结

项目目前不是“Redis 缓存系统”，而是两个 L1 缓存样板；面试时应先讲清这一事实，再说明 Redis 的演进落点：

```text
请求
 │
 ├─ L1：进程内存（热点、极低延迟）
 │     ├─ MCP 工具目录：60 秒 TTL、旧值降级、后台刷新
 │     └─ 工作流编译产物：workflowID:version、保存/删除即失效
 │
 ├─ L2：Redis（多实例共享；建议新增）
 │     ├─ 工具目录 / Schema
 │     ├─ RAG 检索候选、embedding、低风险精确回答
 │     ├─ 限流计数、幂等键、跨实例回源合并
 │     └─ 短期运行态与异步任务协调
 │
 └─ 权威源：SQLite、知识库索引、外部 MCP/业务系统
       └─ 写成功后发布失效或切换 source_version
```

1. **先识别部署边界**：单实例时，已有 `map + RWMutex` 已能覆盖工具目录和编译产物的热点访问；Redis 会额外增加网络、序列化和运维复杂度。外部 MCP 管理器将工具缓存、读写锁和并发拉取表维护在进程内。`internal/mcp/external_manager.go:38 ExternalMCPManager`、`internal/mcp/external_manager.go:49 ExternalMCPManager.toolCache`、`internal/mcp/external_manager.go:51 ExternalMCPManager.listToolsMu`
2. **MCP 缓存落点**：把现有 `toolCache[name]` 作为 L1，同时在它未命中时读取 Redis；Redis 键应包含 MCP 名称与配置/Schema 版本。成功远端 `ListTools` 后同时更新 L1/L2；断连时仅在缓存存在的前提下使用旧值。该项目当前已实现本地更新、失效和断连降级。`internal/mcp/external_manager.go:409 ExternalMCPManager.getToolsForClient`、`internal/mcp/external_manager.go:492 ExternalMCPManager.listToolsDeduped`、`internal/mcp/external_manager.go:509 ExternalMCPManager.InvalidateToolCache`
3. **工作流缓存落点**：不要把可变图定义只按工作流 ID 缓存；应沿用 `workflowID:version`，把编译产物或其可序列化派生信息放入 Redis，并在保存、删除时发布失效。当前版本键避免了新旧图直接复用，保存、删除路径也会调用失效函数。`internal/workflow/types.go:72 cacheKey`、`internal/workflow/engine.go:92 Engine.getOrCompile`、`internal/handler/workflow.go:188 WorkflowHandler.save`、`internal/handler/workflow.go:205 WorkflowHandler.Delete`
4. **RAG 缓存落点**：项目路线图中的“query + risk_type”还不够；生产键至少要再补租户/权限、知识库索引版本和检索参数。缓存“文档 ID + 分数”优于跨权限缓存正文，命中后仍要做授权过滤。该能力目前处于规划阶段。`docs/interview/TODO.md:168 检索结果缓存`
5. **回源保护与降级**：沿用当前同键并发合并的思路；单副本用本地 singleflight，多副本再以 Redis 原子操作/短锁协调。远端故障时，仅对低风险、只读且仍在硬过期内的数据返回旧值；不能把这一降级策略用于执行型工具。`internal/mcp/external_manager.go:473 ExternalMCPManager.listToolsDeduped`、`internal/mcp/external_manager.go:502 ExternalMCPManager.listToolsDeduped`
6. **数据分层**：Redis 只保存可丢失或可重建的派生状态；权威业务数据继续由 SQLite/后续主库持久化。当前数据库连接明确使用 SQLite WAL。`internal/database/database.go:122 NewDB`、`internal/database/database.go:124 NewDB`

一句话概括：**把现有单机 L1 缓存保留在进程内，把 Redis 作为多副本共享 L2；每个键带版本和权限边界，回源做合并，写后显式失效，危险或实时动作绕过缓存，事实数据仍由主库和审计系统保存。**

### 面试口述版

Redis 在 AI Agent 里不应该被当成万能数据库，而应该作为低延迟、可共享的派生状态层。最常见的价值是缓存模型回答、文本向量、知识库检索候选、工具目录和低风险只读工具结果，同时做租户级限流、幂等控制、跨实例回源合并和异步任务协调。缓存设计上我会采用本地加 Redis 的两级模式：本地扛热点，Redis 负责多副本共享，未命中再访问数据库、知识库或外部工具。键不能只用用户问题，必须带租户、权限、模型和提示词版本、知识库或工具版本以及检索参数，否则会出现串数据或命中旧结果。写操作先落权威库再删缓存或切版本；读取用短过期、随机抖动和旧值后台刷新来防止击穿。高风险执行、实时资产信息和用户强制刷新必须绕过缓存。最后 Redis 里只放可重建数据，审计和事实记录仍放主库；代价是要处理失效、监控、敏感数据隔离和分布式一致性。

## Q2: 消息队列在 AI Agent 系统中的作用是什么？为什么不直接通过数据库通信？

### 原理剖析

**先给结论：消息队列解决的是“把一次长、慢、会失败且需要扩缩容的 Agent 工作，变成可异步投递、可削峰、可重试、可独立消费的消息流”；数据库解决的是“保存事实和提供事务”。两者不是替代关系。** 小规模、单实例、低频任务可以用数据库表充当任务队列；但不能把“不断轮询数据库”误当成通用的实时通信和异步调度架构。

AI Agent 的一次请求通常会跨越模型推理、工具调用、人工审批、长时间扫描、RAG 索引、通知和审计等阶段。同步 HTTP 链路若等待这些阶段完成，会占用连接和 Web worker，遇到突发流量也会把模型、工具或数据库一起压垮。消息队列把生产者和消费者解耦：入口只校验、持久化任务并投递消息；不同 worker 按能力消费；结果再以事件更新任务状态或通知前端。它带来四类核心能力：

1. **削峰和背压**：队列积压本身就是可观测的压力缓冲，消费者可按模型、工具或租户设置并发，防止外部 API、沙箱或数据库被瞬时打满。
2. **可靠执行**：消费者成功完成副作用后才确认；失败按退避重试，超过次数进入死信队列。生产环境通常按“至少一次投递”设计，消费者必须用幂等键抵御重复，而不要空谈“恰好一次”。
3. **工作流解耦**：例如“文档上传 → 解析 → 分块 → 嵌入 → 索引 → 通知”可由多个消费者独立演进和扩缩容；工具执行结果也可形成事件，供审计、指标和用户通知分别消费。
4. **事件扇出与实时性**：同一任务状态变化可分别发给前端、审计、告警、计费和分析模块；每个消费者有自己的消费位点，不必竞争同一条数据库记录。

消息体必须是稳定的业务事件，而不是把内存对象或整个上下文原样序列化。建议统一 envelope：

```json
{
  "event_id": "evt_...",
  "type": "agent.task.requested.v1",
  "schema_version": 1,
  "occurred_at": "2026-07-23T10:00:00Z",
  "tenant_id": "tenant_...",
  "task_id": "task_...",
  "trace_id": "trace_...",
  "correlation_id": "conversation_...",
  "causation_id": "previous_event_...",
  "idempotency_key": "...",
  "partition_key": "conversation_...",
  "payload_ref": "db://..."
}
```

其中 `event_id` 用于去重，`correlation_id` 贯穿一次 Agent 运行，`causation_id` 表示由哪个前序事件触发，`partition_key` 用于保证同一会话或同一任务的局部有序，`payload_ref` 用于避免把大模型上下文、文件或敏感工具输出塞进消息系统。消费者应在权威库中记录已处理的幂等键，并且在**副作用落库成功之后**再 ack；失败采用指数退避、最大重试次数和死信队列。对“同一会话串行、不同会话并行”的 Agent，可按 `conversation_id` 分区；对可并行工具调用，则按 `task_id` 分区并在汇总节点等待全部结果。

#### 为什么不能只用数据库通信

数据库表当然可以实现一个简化版持久任务队列：任务行保存 `pending/running/completed/failed` 状态，worker 用事务领取并更新状态。当前项目的 C2 下发就是这个模式：在同一事务中查询已授权的 `queued` 任务，并把取到的任务更新为 `sent` 后提交，避免同一会话的 beacon 重复领取。`internal/database/c2.go:869 DB.PopQueuedC2Tasks`、`internal/database/c2.go:884 DB.PopQueuedC2Tasks`、`internal/database/c2.go:913 DB.PopQueuedC2Tasks` 这适合“客户端主动 check-in、任务量有限、状态必须审计”的场景；它不是反例，而是说明数据库负责**可靠事实和领取状态机**。

但若所有服务都靠查表“通信”，会有五个问题：

- **轮询成本和延迟不可兼得**：轮询频率低则实时性差；频率高则大量空查询、索引扫描和连接占用。数据库不会天然向所有消费者主动推送新任务。
- **锁竞争会侵蚀主数据**：高并发消费者不断查询、领取、重试、更新状态，会与会话、审计、配置等核心读写争抢数据库连接和事务资源。尤其当前项目使用 SQLite WAL 作为主数据存储，更应避免把高吞吐事件流全部压到同一库。`internal/database/database.go:122 NewDB`、`internal/database/database.go:124 NewDB`
- **扇出语义笨重**：一个“任务完成”事件若要通知前端、审计、告警、计费四个模块，查表方案要维护四套游标/状态或重复扫描；消息队列以独立消费者组表达这一需求更自然。
- **背压、重试和死信需要自行造轮子**：数据库表能存状态，但延迟重试、可见性超时、失败隔离、并发配额、积压监控和按键有序都需要额外协议与运维。
- **双写一致性仍会出现**：业务事务已提交，但“通知其他服务”的消息没发出；或消息先发出而事务回滚。正确做法是事务内同时写业务数据和 outbox 事件，再由 relay 可靠发布到队列；消费者靠幂等键处理重复投递。

因此正确分层是：**数据库保存任务、状态、审计和 outbox；消息队列传输待执行命令和领域事件；内存事件总线只服务本进程的低延迟在线订阅。**

### 结合代码的实现总结

项目已经呈现了这三层的雏形，但尚未接入 Kafka、RabbitMQ、NATS 或 Redis Streams 这类跨进程消息中间件：

```text
C2/Agent 状态变化
      │
      ├─ SQLite：持久化任务、事件与审计事实
      │      └─ 重启后可查询、恢复和重新领取
      │
      ├─ 进程内 EventBus / TaskEventBus：在线 SSE 推送
      │      └─ 非阻塞、慢消费者可丢帧，不作为可靠任务通道
      │
      └─ 建议新增的 Broker：跨实例异步任务和领域事件
             ├─ Agent 长任务、RAG 索引、工具执行
             ├─ 延迟重试、死信、消费者组、按键有序
             └─ Outbox relay → broker → 幂等 consumer
```

1. **实时事件与历史数据分层**：C2 的 `EventBus` 明确把数据库事件称为“实时投影”：数据库保存完整历史用于审计和分页，内存总线只面向在线 SSE/WS 订阅。`internal/c2/eventbus.go:9 Event`、`internal/c2/eventbus.go:24 EventBus` SSE handler 订阅总线并把事件写给浏览器。`internal/handler/c2.go:829 C2Handler.EventStream`、`internal/handler/c2.go:839 C2Handler.EventStream`
2. **内存总线不是可靠队列**：每位订阅者有独立缓冲 channel，发布时非阻塞；缓冲满会丢弃事件。这个取舍能防止慢浏览器拖住 beacon 或 listener，但意味着它适合“最新 UI 状态”，不适合唯一的任务派发、审计或计费通道。`internal/c2/eventbus.go:24 EventBus`、`internal/c2/eventbus.go:91 EventBus.Publish`
3. **事件先持久化再投影的意图**：C2 管理器构造事件后写入 `c2_events`，再投递到内存总线。`internal/c2/manager.go:763 Manager.publishEvent`、`internal/c2/manager.go:777 Manager.publishEvent`、`internal/c2/manager.go:780 Manager.publishEvent` 这里仍有一个面试可主动指出的边界：写库失败时当前代码只记录告警但仍继续广播，所以在线用户可能看到一条未进入历史记录的事件；若该事件需要可靠外发，应使用同事务 outbox，而不是依赖这段 best-effort 广播。
4. **数据库队列在当前场景是合理的**：C2 beacon 主动 check-in 时，管理器从数据库取出待发送任务并映射成下发信封。`internal/c2/manager.go:640 Manager.PopTasksForBeacon`、`internal/c2/manager.go:643 Manager.PopTasksForBeacon` 数据库层使用事务完成“查询 queued/approved → 更新 sent → 提交”，所以任务领取具备持久化和基本防重能力。`internal/database/c2.go:869 DB.PopQueuedC2Tasks`、`internal/database/c2.go:913 DB.PopQueuedC2Tasks`
5. **批量 Agent 队列是本地 worker 池，不是分布式 MQ**：`BatchTaskManager` 保存队列、取消函数和活跃执行器标记；`executeBatchQueue` 根据配置启动多个 goroutine worker，每个 worker 原子领取内存中的 pending 任务。`internal/handler/batch_task_manager.go:95 BatchTaskManager`、`internal/handler/batch_queue_executor.go:23 AgentHandler.executeBatchQueue`、`internal/handler/batch_task_manager.go:1181 BatchTaskManager.ClaimNextPendingTask` 为了重启恢复，任务状态遵循“DB 优先、内存后更新”，启动时也会从数据库重新加载队列。`internal/handler/batch_task_manager.go:522 BatchTaskManager.LoadFromDB`、`internal/handler/batch_task_manager.go:645 BatchTaskManager.UpdateTaskStatusWithConversationID`、`internal/handler/agent.go:242 NewAgentHandler`
6. **演进方案**：当需要多实例消费、长任务隔离、可靠重试、延迟任务或一个事件被多个独立模块消费时，将“创建任务 + 写 outbox”放入同一 SQLite/主库事务；relay 发布 `agent.task.requested.v1` 等事件；worker 以消费者组拉取、按幂等键执行、成功后 ack，失败退避并转死信。保留数据库中的任务状态作为真相源，保留当前内存总线作为 SSE 加速层，而不是让任一层承担全部职责。

一句话概括：**数据库能当轻量、可审计的任务表，但它不擅长高频推送、扇出、背压和跨实例消费；消息队列负责可靠异步流转，数据库负责事实与事务，内存总线负责本机实时体验。**

### 面试口述版

消息队列在 AI Agent 系统里主要解决异步化和解耦问题。一个任务可能经过模型推理、工具执行、人工审批、长时间扫描和结果通知，如果全部放在同步请求里，会占用连接，也容易把下游模型和工具打满。队列让入口只负责校验和投递，多个消费者按并发能力处理，并通过重试、死信和幂等控制保证失败可恢复。数据库不是不能做队列，小规模场景下可以用任务表加事务领取，优点是状态和审计天然持久；但把所有通信都变成查表轮询，会在实时性和空查询之间两难，还会带来锁竞争、扇出困难和重试逻辑膨胀。工程上我会让数据库保存任务事实和事务外箱，让消息队列传递命令和事件，让内存总线只服务在线推送。这样既能可靠恢复，又能独立扩容；代价是要处理消息重复、顺序、监控和最终一致性。
