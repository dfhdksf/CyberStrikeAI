# Agent 引擎、ReAct 与工具调用

## Q1: ReAct 框架的工程实现细节，消息格式如何设计？toolresponse 应该用什么角色传回？为什么？

### 原理剖析

**先给结论：ToolResponse 应该使用 `tool` 角色传回，并携带与原始工具调用完全一致的 `tool_call_id`。** 一次标准工具调用的消息顺序是：

```text
system → user → assistant(tool_calls) → tool(tool_call_id) → assistant
```

其中，第一条 `assistant` 消息表示“模型决定执行什么动作”，`tool` 消息表示“外部世界返回的观察结果”，最后一条 `assistant` 才是模型基于观察结果继续推理后给出的答案。Eino 对角色的定义也明确区分了 `assistant`、`user`、`system` 和表示工具调用输出的 `tool`；本项目锁定的 Eino 版本为 v0.8.13。`go.mod:11 github.com/cloudwego/eino`、`github.com/cloudwego/eino@v0.8.13/schema/message.go:99 RoleType`

#### 1. ReAct 在工程里不是解析 `Thought/Action/Observation` 文本，而是一个状态机

经典 ReAct 可以抽象为“推理 → 行动 → 观察 → 再推理”，但生产实现不应该依靠正则表达式解析模型输出的 `Action: xxx`。更稳妥的做法是使用结构化工具调用：

1. 将系统指令、历史消息、用户问题和工具 JSON Schema 发给模型；
2. 模型若返回普通 `assistant.content`，说明可以结束；
3. 模型若返回 `assistant.tool_calls`，按工具名和参数执行工具；
4. 每个执行结果转换成一条 `tool` 消息，并通过 `tool_call_id` 与调用配对；
5. 将完整消息带再次发给模型，直到返回最终文本或达到最大迭代次数。

本项目通过 Eino 的聊天模型代理配置模型、工具节点和最大迭代次数。`internal/multiagent/eino_single_runner.go:183 RunEinoSingleChatModelAgent`、`internal/multiagent/eino_single_runner.go:198 adk.NewChatModelAgent` Eino 内部 ReAct 图根据模型输出中是否存在工具调用，在“结束”和“工具节点”之间分支；工具节点执行完后再连回模型节点。`github.com/cloudwego/eino@v0.8.13/adk/react.go:302 newReact`、`github.com/cloudwego/eino@v0.8.13/adk/react.go:372 toolCallCheck`

因此，真正驱动控制流的是结构化字段 `tool_calls`，而不是自然语言“思考过程”。项目虽然额外保存了兼容部分推理模型的 `reasoning_content`，但它属于提供商扩展信息，不能代替工具调用状态机。`internal/agent/agent.go:114 ChatMessage`

#### 2. 推荐的消息格式

| 角色 | 谁产生 | 核心字段 | 工程语义 |
|---|---|---|---|
| `system` | 应用 | `content` | 规则、身份、工具使用约束；不应伪装成普通用户消息 |
| `user` | 用户 | `content` | 新任务或用户补充信息 |
| `assistant` | 模型 | `content`、`tool_calls`、可选 `reasoning_content` | 模型回复；需要执行工具时，由这里声明调用 ID、工具名和参数 |
| `tool` | 工具执行层 | `content`、`tool_call_id`，可选工具名 | 某次工具调用的观察结果；成功和失败都使用该角色 |

本项目的统一消息结构包含 `role`、`content`、`tool_calls`、`tool_call_id`、可选工具名和推理内容。`internal/agent/agent.go:114 ChatMessage` 在 OpenAI 兼容序列化中，`function.arguments` 会被编码为 JSON 字符串，而不是直接发送 Go map。`internal/agent/agent.go:126 ChatMessage.MarshalJSON`

一个完整示例是：

```json
[
  {
    "role": "system",
    "content": "你是安全测试代理，只能在授权范围内操作。"
  },
  {
    "role": "user",
    "content": "扫描 10.0.0.8 的开放端口。"
  },
  {
    "role": "assistant",
    "tool_calls": [
      {
        "id": "call_01",
        "type": "function",
        "function": {
          "name": "nmap",
          "arguments": "{\"target\":\"10.0.0.8\"}"
        }
      }
    ]
  },
  {
    "role": "tool",
    "tool_call_id": "call_01",
    "content": "{\"exit_code\":0,\"stdout\":\"22/tcp open ssh\"}"
  },
  {
    "role": "assistant",
    "content": "扫描发现 22/tcp 开放，服务为 SSH。"
  }
]
```

调用工具的 `assistant.content` 可以为空或被网关省略，但 `tool_calls[*].id`、工具名和参数必须完整。项目在流式工具调用结束后，会把合并后的调用重新保存成一条只包含工具调用的 `assistant` 消息，避免续跑时只剩工具结果而丢失调用源。`internal/multiagent/eino_adk_run_loop.go:965 runEinoADKAgentLoop`、`internal/multiagent/eino_adk_run_loop.go:971 runEinoADKAgentLoop`

#### 3. 为什么 ToolResponse 必须是 `tool`，不能伪装成 `user` 或 `assistant`

**第一，保证消息来源和语义正确。** `user` 表示用户的新意图，`assistant` 表示模型生成的内容，只有 `tool` 才表示外部执行结果。如果把扫描输出包装成 `user`，模型可能把工具输出误认为用户追加的命令；如果包装成 `assistant`，则相当于伪造“模型自己已经说过的话”。Eino 的工具消息构造器会固定生成 `Role: tool`，并写入调用 ID。`github.com/cloudwego/eino@v0.8.13/schema/message.go:1300 ToolMessage`

**第二，支持精确关联和并行工具调用。** 一条 `assistant` 消息可以同时产生多个工具调用，执行完成顺序也可能不同，因此不能仅靠数组位置或工具名配对。每条 `tool` 消息都要带 `tool_call_id`，形成：

```text
assistant.tool_calls[i].id == tool.tool_call_id
```

项目恢复历史时用调用 ID 建立待匹配集合，只保留能与先前工具调用配对的 `tool` 消息；孤立结果和没有结果的未完成调用都会被清理。`internal/agent/agent.go:675 repairOrphanToolMessages`、`internal/agent/agent.go:689 repairOrphanToolMessages`

**第三，让 ReAct 循环能够可靠路由。** 模型输出 `tool_calls` 后，框架进入工具节点；工具节点输出 `tool` 消息后，图再回到模型节点。角色和调用 ID 共同构成状态机的协议边界，而不是只为了前端显示。`github.com/cloudwego/eino@v0.8.13/adk/react.go:364 newReact`、`github.com/cloudwego/eino@v0.8.13/adk/react.go:429 newReact`

**第四，错误结果也必须保持 `tool` 角色。** 工具超时、权限拒绝、退出码非零或参数错误，都仍然是“这次工具调用的观察结果”；应在 `content` 或额外状态字段中表达失败，而不能改成 `user` 或 `assistant`。项目无论流式工具结果成功还是失败，都会从 `schema.Tool` 事件中读取内容，并重新构造成带调用 ID 的工具消息。`internal/multiagent/eino_adk_run_loop.go:702 runEinoADKAgentLoop`、`internal/multiagent/eino_adk_run_loop.go:1071 runEinoADKAgentLoop`

**第五，有利于安全分层，但角色本身不是完整安全边界。** 把工具输出标记为 `tool`，可以明确告诉模型“这是数据，不是用户授权或系统指令”，降低来源混淆；但网页、命令输出和第三方 MCP 返回值仍可能包含提示注入文本，所以还需要输出裁剪、审核、权限控制和沙箱，不能只依赖角色字段。

#### 4. 工程上应维护的关键不变量

```text
1. 每个 assistant.tool_calls[*].id 必须唯一且非空；
2. 每个非直返调用最终必须有且只有一个匹配的 tool.tool_call_id；
3. tool 消息不能无来源地单独出现；
4. 工具失败仍返回 tool 消息，错误写在结果内容/状态中；
5. 下一轮模型输入必须同时保留 assistant(tool_calls) 和 tool(result)；
6. 达到迭代上限、取消或中断时，要处理未闭合的工具调用；
7. tool 输出按不可信数据处理，不能提升为 system/user 指令。
```

本项目在恢复轨迹时保留 `user`、含工具调用的 `assistant` 和 `tool` 三类消息，并用工具调用 ID 重建工具消息。`internal/multiagent/runner.go:636 historyToMessages` 它还会在加载持久化轨迹后执行失配修复，避免 OpenAI 兼容接口因孤立工具消息报错，或在续跑时错误重放未完成调用。`internal/handler/agent.go:2218 loadHistoryFromAgentTrace`、`internal/handler/agent.go:2359 loadHistoryFromAgentTrace`

### 结合代码的实现总结

本项目当前单代理 ReAct 的实现地图如下：

```text
历史 ChatMessage + 当前 user 消息
        │
        ▼
historyToMessages：转换成 Eino Message
        │  user      → UserMessage
        │  assistant → AssistantMessage(content, tool_calls)
        │  tool      → ToolMessage(content, tool_call_id)
        ▼
ChatModelAgent + ToolsNode + MaxIterations
        │
        ▼
模型返回 assistant.tool_calls
        │
        ▼
Eino ToolsNode 调用 MCP 工具
        │
        ▼
工具结果以 schema.Tool / ToolMessage 回传
        │
        ▼
重新进入 ChatModel，继续推理或生成最终回答
        │
        ▼
完整消息轨迹 JSON 持久化，供中断恢复和下轮续跑
```

1. **消息模型**：项目用一个统一结构承载普通对话、工具调用、工具结果和推理提供商扩展字段。`internal/agent/agent.go:114 ChatMessage`
2. **线路序列化**：工具参数在发送时编码成 JSON 字符串，工具结果通过 `tool_call_id` 回绑原调用。`internal/agent/agent.go:126 ChatMessage.MarshalJSON`
3. **代理构造**：单代理入口把模型、工具节点、中间件、系统指令和最大迭代次数组装进 Eino 聊天模型代理。`internal/multiagent/eino_single_runner.go:31 RunEinoSingleChatModelAgent`、`internal/multiagent/eino_single_runner.go:183 RunEinoSingleChatModelAgent`
4. **历史恢复**：`user`、`assistant`、`tool` 分别转换为 Eino 的对应消息；工具消息使用内容、调用 ID和可选工具名构造。`internal/multiagent/runner.go:636 historyToMessages`
5. **工具调用参数兼容**：历史中的 Go 参数对象会重新序列化成字符串；空参数强制补成 `{}`，避免部分兼容网关认为缺少 `arguments`。`internal/multiagent/runner.go:595 chatToolCallsToSchema`
6. **工具结果接收**：流式工具事件只有在角色为 `tool` 时进入工具结果分支，框架提取工具名、结果正文和调用 ID，并追加为 `ToolMessage`。`internal/multiagent/eino_adk_run_loop.go:702 runEinoADKAgentLoop`
7. **非流式结果接收**：普通事件同样通过消息角色判断工具结果，并以调用 ID更新前端执行状态。`internal/multiagent/eino_adk_run_loop.go:1071 runEinoADKAgentLoop`
8. **轨迹持久化**：运行结束后把累计消息序列化为 JSON，分别保存轨迹输入和最后的助手输出，支持续跑。`internal/multiagent/eino_adk_run_loop.go:1225 buildEinoRunResultFromAccumulated`
9. **配对修复**：恢复历史时，以 `assistant.tool_calls[].id` 和 `tool.tool_call_id` 做配对，删除孤立工具结果及未闭合调用，维护 OpenAI/Eino 消息协议不变量。`internal/agent/agent.go:675 repairOrphanToolMessages`、`internal/handler/agent.go:2359 loadHistoryFromAgentTrace`

一句话概括项目的数据流：**模型用 `assistant.tool_calls` 发出动作，MCP/Eino 执行层用 `tool + tool_call_id` 返回观察，完整消息带再送回模型，直到模型输出不含工具调用的最终 `assistant` 消息。**

### 面试口述版

一句话概括，ReAct 的工程实现本质上不是解析“思考、行动、观察”文本，而是维护一个有严格消息协议的循环状态机。用户问题进入模型后，模型如果能直接回答，就返回助手消息；如果需要外部能力，就在助手消息里输出结构化的工具调用，包括唯一调用编号、工具名和参数。执行层完成调用后，必须用工具角色返回结果，并带回相同的调用编号，然后把整段历史再次交给模型继续推理。不能把工具结果伪装成用户消息，因为那会被理解成新的用户意图；也不能伪装成助手消息，因为那等于篡改模型自己的历史。调用编号还能解决并行工具执行时结果乱序的问题。工程上还要处理超时、失败、迭代上限和中断恢复：失败结果仍然是工具消息，只是在内容中标记错误；持久化时必须同时保存工具调用和对应结果，并清理失配消息。这样做的效果是协议清晰、可恢复、可并发，也便于监控和审计；权衡是状态管理更复杂，而且工具输出仍属于不可信数据，角色隔离不能替代权限控制、内容净化和执行沙箱。

## Q2: 假如你是一名agent开发求职者,当前这个项目作为你实习三四个月参与构建和维护的项目,你准备将其写入到简历中,可以列举四五条你参与构建或维护的模块,给出背景,解决方案,达到的效果等

### 原理剖析

#### 1. 项目背景如何概括

CyberStrikeAI 可以概括为一个基于 Go、Eino 与 MCP 的安全自动化 Agent 平台：模型不仅要生成答案，还要完成任务规划、子代理协作、知识检索、外部工具调用和高风险操作审批。工程难点不是单次模型调用，而是把长链路中的状态、工具、错误、上下文、安全边界和前端进度统一起来。

如果实习周期只有三到四个月，简历表述建议使用“参与建设 / 负责其中某条链路 / 持续维护”，不要把整个平台写成个人从零主导。最合理的写法是：选择四条作为正式简历要点，第五条作为面试扩展，并确保每一条都能讲清楚**问题背景、个人工作、技术方案、工程效果和权衡**。

#### 2. 可直接写进简历的五条经历

**（1）Agent 与多 Agent 编排链路**

- **背景**：安全任务通常包含信息收集、分析、工具执行和结果汇总，单一 ReAct Agent 容易出现职责混杂、长任务上下文膨胀以及中间过程不可见的问题。
- **参与工作 / 方案**：参与维护基于 Eino 的单 Agent 与多 Agent 运行链路，接入深度任务、规划执行和监督者三种编排模式；统一主代理、子代理、推理内容、工具调用和最终回复的流式事件；在上下文接近模型窗口时触发摘要压缩，并保留压缩前转录，方便后续恢复和排查。多种编排模式在同一入口中按配置构建，执行结果统一进入公共事件循环。`internal/multiagent/runner.go:56 RunDeepAgent`、`internal/multiagent/runner.go:433 RunDeepAgent`、`internal/multiagent/eino_adk_run_loop.go:1003 runEinoADKAgentLoop`、`internal/multiagent/eino_summarize.go:82 newEinoSummarizationMiddleware`
- **效果**：让简单问答与复杂安全任务能够按成本和复杂度选择执行模式；前端可以持续展示推理、子任务和工具状态；长会话具备上下文压缩能力，降低因上下文过长导致任务中断的风险。摘要中间件按上下文阈值触发、保留近期消息并落盘转录。`internal/multiagent/eino_summarize.go:95 newEinoSummarizationMiddleware`、`internal/multiagent/eino_summarize.go:165 newEinoSummarizationMiddleware`、`internal/multiagent/eino_summarize.go:202 newEinoSummarizationMiddleware`

**（2）MCP 工具接入与故障恢复**

- **背景**：平台需要接入本地命令、安全扫描器和第三方服务，不同工具的传输协议、Schema、生命周期和错误格式不一致；某个外部 MCP 断连或模型生成错误参数时，不应直接拖垮整轮 Agent 执行。
- **参与工作 / 方案**：参与维护外部 MCP 管理器和 Eino 工具适配层，支持 stdio、SSE、HTTP 三种传输；按服务名前缀隔离同名工具；增加工具列表缓存、部分成功返回、断连识别和指数退避重连；将 OpenAI 风格工具定义转换为 Eino 工具，并把参数解析失败、未知工具和工具业务失败包装成软错误结果，让模型在当前 ReAct 循环内自行修正。`internal/mcp/client_sdk.go:340 createSDKClient`、`internal/mcp/external_manager.go:337 ExternalMCPManager.GetAllTools`、`internal/mcp/connection_recovery.go:40 ExternalMCPManager.handleConnectionDead`、`internal/einomcp/mcp_tools.go:31 ToolsFromDefinitions`、`internal/einomcp/mcp_tools.go:129 runMCPToolInvocation`、`internal/einomcp/mcp_tools.go:197 UnknownToolReminderHandler`
- **效果**：统一了异构工具的注册和调用方式，减少工具重名、长连接超时和单服务故障对整体工具集的影响；可恢复错误由模型重试，而连接类硬错误进入重连与监控链路，提升工具调用链的可用性和可维护性。

**（3）知识库 RAG 检索流水线**

- **背景**：安全领域查询包含漏洞编号、命令参数、攻击手法和自然语言描述，直接把整篇知识文档塞入模型会造成上下文浪费，而只做单次向量召回又容易受用户表达方式影响。
- **参与工作 / 方案**：参与建设知识库索引与检索链路：索引侧先按 Markdown 标题切分，再递归切块、补充块序号并批量写入 SQLite；查询侧采用 MultiQuery 改写、多路向量召回、余弦相似度过滤、HTTP reranker 精排，最后进行内容去重、字符或 token 预算截断和最终 TopK 控制。`internal/knowledge/index_pipeline.go:31 buildKnowledgeIndexChain`、`internal/knowledge/chunk_eino.go:37 newKnowledgeSplitter`、`internal/knowledge/wire_retriever.go:20 WireRetrieverPipeline`、`internal/knowledge/retriever.go:190 Retriever.vectorSearch`、`internal/knowledge/eino_pipeline_retriever.go:34 knowledgePipelineRetriever.Retrieve`、`internal/knowledge/retrieval_postprocess.go:189 ApplyPostRetrieve`
- **效果**：通过查询改写扩大语义表达覆盖，通过重排提升候选相关性，并用统一预算控制进入模型的上下文规模；检索配置更新后能够重建流水线，便于在不同模型和知识规模下调整召回阈值、候选数和上下文预算。`internal/knowledge/retriever.go:56 Retriever.UpdateConfig`

**（4）可视化 Agent 工作流与可恢复执行**

- **背景**：复杂任务若全部写死在提示词中，分支、工具参数、人工审批和上下游数据依赖难以复用，也不利于非开发人员配置和排查。
- **参与工作 / 方案**：参与维护图工作流引擎，将开始、Agent、MCP 工具、条件、人工审批、输出等节点编译为 Eino Workflow；在保存阶段校验图结构、节点配置、条件表达式和多上游汇聚策略；按工作流版本缓存编译产物，通过 checkpoint 和 interrupt 支持审批暂停与恢复，并提供不真实调用 Agent/MCP 的 dry-run 与回放脚本。`internal/workflow/engine.go:66 ValidateGraphJSON`、`internal/workflow/engine.go:91 Engine.getOrCompile`、`internal/workflow/engine.go:114 Engine.compile`、`internal/workflow/eino_compile.go:17 invokeEinoGraph`、`internal/workflow/runner.go:28 RunRoleBoundWorkflow`、`internal/workflow/dry_run.go:21 DryRunGraphJSON`
- **效果**：把固定代码逻辑转成可配置、可复用、可审计的任务流程；保存前校验和安全试运行能够提前暴露配置错误，checkpoint 使人工审批后的流程从中断位置继续，而不是从头重复执行。

**（5）HITL 高风险审批、安全执行与审计**

- **背景**：安全 Agent 可能执行扫描、命令或其他有副作用的工具。如果模型参数错误、目标范围错误或工具结果被提示注入影响，直接执行会产生安全和合规风险。
- **参与工作 / 方案**：参与维护工具调用前的人机协同门控，对普通与流式工具统一拦截；按会话白名单决定是否审批，将待审批项持久化，并支持批准、拒绝和修改参数；命令执行层支持 stdout/stderr 流式回传、上下文取消和进程树终止；审计层记录操作者、资源、结果和客户端信息，并对密码、令牌、密钥等字段脱敏和限长。`internal/multiagent/hitl_middleware.go:46 hitlToolCallMiddleware`、`internal/handler/hitl.go:212 HITLManager.shouldInterrupt`、`internal/handler/hitl.go:237 HITLManager.CreatePendingInterrupt`、`internal/handler/hitl.go:317 HITLManager.ResolveInterrupt`、`internal/security/executor.go:75 Executor.ExecuteTool`、`internal/security/executor.go:1017 streamCommandOutput`、`internal/audit/service.go:45 Service.Record`、`internal/audit/sanitize.go:14 SanitizeDetail`
- **效果**：将高风险动作从“模型直接执行”改成“执行前可审批、执行中可取消、执行后可追溯”；同时保留低风险工具免审批能力，在安全性和任务自动化效率之间做平衡。

#### 3. 简历中的推荐排版

项目描述可写成：

> **CyberStrikeAI｜AI Agent 开发实习生｜Go / Eino / MCP / SQLite**  
> 参与安全自动化 Agent 平台的构建与维护，负责 Agent 编排、MCP 工具接入、RAG 检索、工作流及人机协同等链路，提升复杂任务的可执行性、可恢复性和安全可控性。

正式简历建议从上述五条中选最熟悉的四条，每条控制在两行左右；“效果”优先写可证明的工程能力，例如支持三类传输、三种编排模式、审批恢复、上下文预算和故障隔离。若没有压测或线上统计，不要编造“准确率提升 30%”“延迟下降 50%”等数字，可改成“降低整轮中断风险”“控制上下文规模”“减少单点故障影响”。

### 结合代码的实现总结

本项目五个模块的真实调用关系可以概括为：

```text
用户请求
  → 单 Agent / 多 Agent 模式选择
  → Eino 运行与统一流式事件
  → 模型产生工具调用
      → HITL 判断是否需要审批
      → MCP 适配层解析参数并执行
      → 外部 MCP / 本地安全工具
  → 工具结果回到 Agent 继续推理
  → 必要时调用知识库 RAG
  → 可选：整条任务由 Workflow 图编排
  → 对话、执行、审批和审计信息持久化
```

1. **Agent 运行入口**：单代理通过独立入口构建聊天代理，多代理入口根据配置选择深度任务、规划执行或监督者模式，最终复用同一运行循环输出推理、主代理回复、子代理回复和工具事件。`internal/multiagent/eino_single_runner.go:31 RunEinoSingleChatModelAgent`、`internal/multiagent/runner.go:56 RunDeepAgent`、`internal/multiagent/runner.go:433 RunDeepAgent`、`internal/multiagent/runner.go:569 RunDeepAgent`
2. **长上下文治理**：按最大 token 和触发比例计算摘要阈值，保留部分用户消息与近期工具轨迹，压缩前把转录写入会话制品目录。`internal/multiagent/eino_summarize.go:95 newEinoSummarizationMiddleware`、`internal/multiagent/eino_summarize.go:165 newEinoSummarizationMiddleware`、`internal/multiagent/eino_summarize.go:202 newEinoSummarizationMiddleware`
3. **MCP 接入**：客户端工厂按配置创建 stdio、SSE 或 HTTP 传输；管理器聚合工具、添加服务前缀并处理部分成功；Eino 适配层把工具 Schema 和执行结果转换到 Agent 运行时。`internal/mcp/client_sdk.go:340 createSDKClient`、`internal/mcp/external_manager.go:337 ExternalMCPManager.GetAllTools`、`internal/einomcp/mcp_tools.go:31 ToolsFromDefinitions`
4. **MCP 错误恢复**：断连错误会触发状态更新和退避重连；参数 JSON 错误或未知工具被转换为带错误语义的工具结果，使模型可以继续迭代，而不是直接终止整张图。`internal/mcp/connection_recovery.go:21 isConnectionDeadError`、`internal/mcp/connection_recovery.go:40 ExternalMCPManager.handleConnectionDead`、`internal/einomcp/mcp_tools.go:129 runMCPToolInvocation`、`internal/einomcp/mcp_tools.go:197 UnknownToolReminderHandler`
5. **RAG 索引与检索**：索引链完成标题切分、递归切块、元数据补齐和 SQLite 写入；检索链完成查询改写、向量召回、重排、去重和预算裁剪。`internal/knowledge/index_pipeline.go:31 buildKnowledgeIndexChain`、`internal/knowledge/wire_retriever.go:20 WireRetrieverPipeline`、`internal/knowledge/eino_pipeline_retriever.go:34 knowledgePipelineRetriever.Retrieve`
6. **工作流执行**：画布图先做保存期校验，再按工作流 ID 和版本编译缓存；运行时使用 run ID 作为 checkpoint ID，遇到人工节点时中断并记录恢复信息，审批后继续执行。`internal/workflow/engine.go:66 ValidateGraphJSON`、`internal/workflow/engine.go:91 Engine.getOrCompile`、`internal/workflow/eino_compile.go:17 invokeEinoGraph`、`internal/workflow/eino_compile.go:138 ResumeWorkflowRun`
7. **安全闭环**：审批管理器持久化待处理记录并通过通道接收决策；工具中间件覆盖普通和流式调用；命令执行层在请求取消时终止进程树；审计详情在落库前脱敏。`internal/handler/hitl.go:237 HITLManager.CreatePendingInterrupt`、`internal/handler/hitl.go:317 HITLManager.ResolveInterrupt`、`internal/multiagent/hitl_middleware.go:46 hitlToolCallMiddleware`、`internal/security/executor.go:1017 streamCommandOutput`、`internal/audit/sanitize.go:14 SanitizeDetail`

需要注意，当前分支的检索主体仍是**纯向量召回 + MultiQuery + reranker**，没有落地 BM25/RRF，因此简历中不能写“已实现混合检索”。`internal/knowledge/retriever.go:22 Retriever`、`internal/knowledge/retriever.go:190 Retriever.vectorSearch`

### 面试口述版

一句话概括，我在这段实习中主要参与的是把一个“能调用模型的演示”维护成“能执行复杂任务的 Agent 系统”。首先，安全任务链路长、工具多，我参与接入了单代理和多代理编排，并统一了推理、子任务、工具和回复的流式状态，同时增加长上下文压缩。其次，为了解决外部工具协议不统一和断连问题，我维护了多种工具传输、缓存、重连和软错误恢复，让模型可以在参数或工具名出错后继续修正。知识检索方面，我参与了文档切块、查询改写、向量召回、重排和上下文预算控制。对于可重复任务，又把代理、工具、条件和审批抽象成可配置工作流。最后，针对安全工具的副作用，我参与建设执行前审批、执行中取消、执行后审计的闭环。整体效果是让任务执行更稳定、过程更可见、流程可恢复，同时保留必要的人工安全边界。

## Q3: 如果使用这个系统对一个目标进行一次侦察→攻击面建模→漏洞发现→验证→报告生成的全流程，使用什么模式？如何实现覆盖率驱动？

### 原理剖析

#### 1. 模式选择：首选 Supervisor，不建议只用单 Agent 或纯 Plan-Execute

这条链路最适合使用 **`supervisor` 模式 + 项目绑定 + HITL**，必要时在外层增加 Workflow 做阶段门禁。

| 模式 | 特点 | 是否适合本场景 |
|---|---|---|
| `eino_single` | 一个 Agent 同时规划、扫描、验证和汇总 | 不推荐；长流程容易职责混杂，阶段证据和缺口难管理 |
| `plan_execute` | Planner 制定/修订计划，Executor 逐步调用工具；不使用专项子代理 | 适合边界清楚的串行任务，但不能充分复用现有侦察、攻击面、分诊、验证、报告专家 |
| `deep` | 主代理通过 task 动态委派子任务，适合开放式深挖 | 可以使用，但委派边界和阶段门禁相对隐式 |
| `supervisor` | 监督者按专项 transfer 给命名子代理，再统一补缺和汇总 | **最适合**既有明确阶段、又需要多轮补测的完整安全评估 |

项目在请求中通过 `orchestration` 选择 `deep | plan_execute | supervisor`，并由多代理入口统一执行。`internal/handler/agent.go:334 ChatRequest`、`internal/handler/agent.go:343 ChatRequest` Supervisor 在运行时由主协调 Agent 和子代理列表构建。`internal/multiagent/runner.go:495 RunDeepAgent`、`internal/multiagent/runner.go:514 RunDeepAgent`

选择 Supervisor 的核心原因是：项目已经存在与这条生命周期一一对应的专家角色，包括参与规划、信息收集、攻击面枚举、漏洞分诊、渗透验证和报告生成。`agents/engagement-planning.md:2 engagement-planning`、`agents/intel-collection.md:2 intel-collection`、`agents/attack-surface-enumeration.md:2 attack-surface-enumeration`、`agents/vulnerability-triage.md:2 vulnerability-triage`、`agents/penetration.md:2 penetration`、`agents/reporting-remediation.md:2 reporting-remediation`

Supervisor 提示明确要求优先将枚举、验证、归纳和报告素材交给对应专家，同时在 transfer 中携带目标、范围、已知资产、唯一子目标和成功标准，避免下一个专家重复从侦察开始。`agents/orchestrator-supervisor.md:95 委派策略`、`agents/orchestrator-supervisor.md:102 transfer 前目标完整性校验`、`agents/orchestrator-supervisor.md:108 亲自执行与补缺`

#### 2. 推荐的完整执行链

```text
项目/范围初始化
  ↓
参与规划专家
  → 定义 Scope、ROE、成功标准、覆盖矩阵初始模板
  ↓
信息收集专家
  → 域名、IP、端口、服务、技术栈、公开入口
  ↓
攻击面枚举专家
  → 资产 × 服务 × 入口 × 信任边界图谱
  ↓
漏洞分诊专家
  → 将攻击面转换为“可验证安全假设”和优先级队列
  ↓
渗透验证专家
  → 对高优先级假设做最小影响验证，固化正/负证据
  ↓
覆盖率评估器
  ├─ 未达到退出门槛 → Supervisor 把最大缺口重新委派给对应专家
  └─ 达到退出门槛 → 报告专家生成最终报告与修复路线图
```

规划专家本身已经要求输出范围、成功标准、阶段计划和证据清单。`agents/engagement-planning.md:38 参与规划专员工作内容`、`agents/engagement-planning.md:43 参与规划专员输出格式` 攻击面专家输出资产、服务、入口、信任边界和后续验证计划。`agents/attack-surface-enumeration.md:24 攻击面枚举专员职责`、`agents/attack-surface-enumeration.md:55 Trust Boundaries & Entry Points` 漏洞分诊专家把风险线索转成验证假设、最小证据集和优先队列。`agents/vulnerability-triage.md:42 漏洞分诊专员工作内容`、`agents/vulnerability-triage.md:47 漏洞分诊专员输出格式`

全流程必须绑定一个项目，使各阶段的新事实能够写入项目黑板并在后续会话或子任务中重新注入。系统根据对话绑定的项目生成黑板索引，并把事实摘要和关系边加入 Agent 上下文。`internal/handler/project_context.go:47 AgentHandler.projectBlackboardBlock`、`internal/project/blackboard.go:31 BuildFactIndexBlock`

#### 3. 什么叫“覆盖率驱动”

覆盖率驱动不是“让 Agent 多跑几轮”，而是把执行决策从“模型觉得还要继续”改成：

```text
当前已知范围 → 生成覆盖单元 → 标记测试状态 → 计算缺口 → 优先补最大风险缺口 → 满足退出门槛
```

应至少维护五类覆盖维度：

1. **资产覆盖**：已确认/已排除资产 ÷ 当前已知资产；
2. **服务覆盖**：已完成指纹和基础测试的服务 ÷ 已发现服务；
3. **入口覆盖**：已测试的 URL、API、参数、上传点、认证入口 ÷ 已发现入口；
4. **身份覆盖**：匿名、普通用户、管理员等身份与关键入口组合的测试比例；
5. **漏洞类型覆盖**：对每个适用入口，认证、授权、注入、文件处理、业务逻辑、配置暴露等假设的关闭比例。

一个覆盖单元不能只记录“已执行工具”，而应记录以下状态：

```text
unknown → queued → running →
  verified_positive   已确认漏洞，有证据
  verified_negative   已执行有效验证，未发现问题，有负证据
  inapplicable        经规则判断不适用，有原因
  blocked             因账号、环境或权限条件阻塞
  stale               资产变化后需要重测
```

只有 `verified_positive`、`verified_negative` 和有理由的 `inapplicable` 才进入有效覆盖分子；单纯“扫描过”不能算完成。

#### 4. 覆盖率如何计算

对某个维度可采用加权覆盖率：

```text
Coverage_dimension = Σ(coverage_item_weight × completion) / Σ(coverage_item_weight)
```

其中 `completion` 可定义为：

```text
verified_positive / verified_negative = 1.0
inapplicable（有理由）                = 1.0
blocked                               = 0.2
running                               = 0.1
unknown / queued                      = 0
```

总覆盖率不能简单平均，建议按风险加权：

```text
OverallCoverage =
  20% × AssetCoverage
+ 20% × ServiceCoverage
+ 25% × EntryPointCoverage
+ 15% × IdentityCoverage
+ 20% × VulnerabilityClassCoverage
```

还要把“发现完整度”和“已知面测试覆盖率”分开。外部资产总量本身未知，因此资产发现阶段不应声称绝对 100%，而应使用**发现饱和度**：连续 N 轮不同来源/工具没有产生新资产，且多个来源结果趋于一致，才允许进入下一阶段。新发现资产会扩大分母、使覆盖率下降，这是正确行为，不应为了保持分数而冻结分母。

#### 5. 如何根据覆盖缺口调度

Supervisor 每轮不应机械执行固定列表，而应从未关闭的覆盖单元中选择优先级最高的一个：

```text
Priority =
  BusinessCriticality
× Exposure
× VulnerabilityRisk
× Uncertainty
× DependencyUnlockValue
÷ EstimatedCost
```

例如：一个公网管理接口虽然只占一个入口，但业务关键度、暴露度和权限提升价值都很高，应优先于大量低价值静态页面。验证失败也不是简单删除任务，而是写入负证据并降低同类假设的优先级；如果失败暴露出新服务或新入口，则生成新的覆盖单元并重新计算。

推荐设置以下退出门槛：

- 高价值资产和公网入口覆盖率达到预设阈值；
- critical/high 候选假设不存在 `unknown/queued/blocked`，或者阻塞原因已写入报告；
- 所有 confirmed 漏洞均有目标、复现步骤、证据、影响和修复建议；
- 连续若干轮新增资产、入口和高风险假设的边际增益低于阈值；
- 报告证据完整度达到要求。

#### 6. 当前项目已经具备什么，缺什么

当前项目已经具备覆盖率闭环所需的多数基础设施，但**尚未实现一等公民的 Coverage Engine**。

已有能力：

- 项目事实有 `category`、`confidence`、来源会话和漏洞关联，可保存资产、入口、假设和证据。`internal/database/project.go:43 ProjectFact`
- 项目事实工具要求发现后立即落库，并支持事实之间的攻击链关系。`internal/app/project_fact_tools.go:40 registerProjectFactTools`
- 漏洞记录有 open、confirmed、false_positive 等状态，并要求复现步骤、证据、影响和修复建议。`internal/database/vulnerability.go:93 Vulnerability`、`internal/app/vulnerability_tools.go:200 registerRecordVulnerabilityTool`
- 项目黑板会把事实和关系边重新注入后续 Agent 上下文。`internal/project/blackboard.go:31 BuildFactIndexBlock`

缺失能力：

- 当前项目统计只有事实数、漏洞数、对话数和稀疏事实数，没有资产/服务/入口/身份/漏洞类型覆盖率。`internal/database/project_stats.go:10 ProjectStats`
- 没有结构化覆盖单元、覆盖快照、缺口优先级和停止门槛；仅靠 prompt 中的“广度优先、持续迭代”仍属于策略提示，不是可验证的调度闭环。
- Workflow 强制为 DAG，不允许回边，因此不能直接在一张工作流图内画出“覆盖不足 → 回到侦察/验证”的循环。`internal/workflow/validation.go:243 validateDAG` 真正的反馈循环应放在 Supervisor 运行循环中，或者由外部调度器多次启动 DAG 工作流。

#### 7. 推荐的最小落地方案

第一阶段可以复用项目黑板，不立刻修改数据库：

```text
coverage/manifest                 总范围与覆盖维度
coverage/asset/<asset-id>         资产覆盖单元
coverage/service/<asset>/<port>   服务覆盖单元
coverage/entry/<entry-id>         URL/API/参数/认证入口
coverage/hypothesis/<id>          漏洞类型验证单元
coverage/snapshot/latest          当前覆盖率和 Top-N 缺口
```

每个专家返回后，由 Supervisor 更新这些事实，再读取最新 snapshot 决定下一次 transfer。这种方案改动小，但统计查询和并发更新能力有限。

生产化方案应新增 `coverage_items` 与 `coverage_snapshots` 表，并提供三个内置工具：

```text
upsert_coverage_item     发现或更新一个覆盖单元
get_coverage_summary     返回各维度覆盖率、阻塞项和 Top-N 缺口
close_coverage_item      用正证据、负证据或不适用理由关闭单元
```

然后在 Supervisor 提示中增加硬门禁：每次专家返回后必须先更新事实/漏洞和覆盖单元，再调用覆盖摘要；只有满足退出门槛才能 transfer 给报告专家或结束。

### 结合代码的实现总结

当前代码中的推荐调用关系是：

```text
POST /api/multi-agent/stream
  orchestration = supervisor
  projectId = 当前评估项目
  hitl = 高风险工具审批配置
        ↓
RunDeepAgent 根据 supervisor 模式构建监督者 + 专家子代理
        ↓
Supervisor transfer
  engagement-planning
    → intel-collection
    → attack-surface-enumeration
    → vulnerability-triage
    → penetration
        ↓
upsert_project_fact / record_vulnerability
        ↓
项目黑板重新注入主代理和后续任务
        ↓
[建议新增] Coverage Service 计算缺口
  未达标 → 再次 transfer 补缺
  达标   → reporting-remediation
```

1. 请求对象已经支持项目绑定、编排模式和 HITL 配置。`internal/handler/agent.go:334 ChatRequest`
2. Supervisor 运行时由一个主协调 Agent 和多个 Markdown/YAML 子代理组成。`internal/multiagent/runner.go:495 RunDeepAgent`、`internal/multiagent/runner.go:514 RunDeepAgent`
3. 监督者提示要求根据子目标类型选择专家，并在每次 transfer 中携带完整上下文和证据要求。`agents/orchestrator-supervisor.md:95 委派策略`、`agents/orchestrator-supervisor.md:102 transfer 前目标完整性校验`
4. 各阶段专家的输入输出天然可以形成覆盖单元：攻击面专家产出入口和信任边界，分诊专家产出验证假设和证据缺口，渗透专家负责关闭假设，报告专家只消费已确认的阶段证据。`agents/attack-surface-enumeration.md:55 Trust Boundaries & Entry Points`、`agents/vulnerability-triage.md:47 漏洞分诊专员输出格式`、`agents/penetration.md:24 渗透测试专员职责`、`agents/reporting-remediation.md:36 报告专员核心职责`
5. 已知事实与漏洞可以跨会话持久化，但现有项目统计不能回答“哪些攻击面还没测”。`internal/project/blackboard.go:31 BuildFactIndexBlock`、`internal/database/project_stats.go:10 ProjectStats`
6. 因为 Workflow 禁止环路，所以适合做“规划 → 侦察 → 建模 → 分诊 → HITL → 报告”的阶段门禁；覆盖率不足时的反复补测应由 Supervisor 或外部调度器完成。`internal/workflow/validation.go:243 validateDAG`

一句话总结：**Supervisor 负责“该把什么缺口交给哪个专家”，项目黑板负责“记住已知事实和证据”，Coverage Engine 负责“量化还有哪些地方没测以及什么时候可以停止”。**

### 面试口述版

一句话说，这种端到端安全评估我会选择监督者多代理模式，而不是让一个代理从头跑到尾。监督者先让规划专家定义范围、成功标准和证据清单，再依次调度情报、攻击面、漏洞分诊、验证和报告专家；每个阶段的资产、入口、假设和证据都实时写入项目黑板。覆盖率驱动的关键不是统计调用了多少工具，而是把资产、服务、入口、身份和漏洞类型拆成可关闭的测试单元，只有存在正证据、负证据或明确不适用理由才算完成。每轮执行后重新计算风险加权覆盖率，优先补业务价值高、暴露度高且不确定性大的缺口。达到高风险假设关闭、发现趋于饱和和证据完整等退出门槛后，才进入报告阶段。当前项目已有专家代理、事实存储和漏洞记录，但还需要补充结构化覆盖单元、评分服务和停止门禁。

## Q4: 项目事实/漏洞记录是如何保存的，又是如何被重新注入到后续的 Agent 中的？

### 原理剖析

#### 1. 为什么项目事实和漏洞记录要分开保存

本项目把两类数据分开建模：

| 数据 | 用途 | 更新方式 | 后续使用方式 |
|---|---|---|---|
| 项目事实 `project_facts` | 保存资产、端口、认证态、攻击面、候选发现、POC 上下文和攻击链 | 以 `project_id + fact_key` 幂等 Upsert | 摘要自动注入 Agent；完整 body 按需读取 |
| 漏洞记录 `vulnerabilities` | 保存正式可交付 finding，包括等级、状态、复现步骤、证据、影响和修复建议 | 每条漏洞有独立 UUID，可继续更新状态 | 不批量塞进系统提示，通过列表/详情工具按需读取 |

分开的原因是：事实是“持续演进的共享认知”，例如同一个服务的版本或认证状态可能被多轮任务不断修正；漏洞是“独立可交付、可统计、可复测的正式记录”。系统提示也明确要求，同一发现可能在项目事实和漏洞系统中各记录一次：事实侧保留攻击路径与上下文，漏洞侧保留正式 findings 字段。`internal/projectprompt/blackboard.go:69 FactRecordingBlackboardSection`、`internal/projectprompt/blackboard.go:81 FactRecordingBlackboardSection`、`internal/projectprompt/blackboard.go:82 FactRecordingBlackboardSection`

#### 2. 项目事实如何保存

Agent 调用 `upsert_project_fact` 后，执行链如下：

```text
Agent tool_call: upsert_project_fact
  ↓
从工具调用 Context 获取 conversation_id
  ↓
根据 conversation_id 查询 project_id
  ↓
组装 ProjectFact
  ↓
按 project_id + fact_key 查询已有记录
  ├─ 已存在：UPDATE，保留原 ID 和 created_at
  └─ 不存在：INSERT，新建 UUID
  ↓
可选：保存事实之间的关系边
```

工具首先通过当前对话找到绑定项目；未绑定项目时拒绝写入，避免事实落入错误范围。`internal/app/project_fact_tools.go:18 projectIDFromConversation`、`internal/app/project_fact_tools.go:119 registerProjectFactTools`

写入内容包括：

- `project_id`：项目隔离边界；
- `fact_key`：项目内稳定业务键，例如 `target/primary_domain`；
- `category`：target、auth、infra、finding、chain、exploit、poc 等；
- `summary`：后续注入上下文的一行摘要；
- `body`：完整请求响应、命令输出、POC 和攻击链；
- `confidence`：confirmed、tentative、deprecated；
- `source_conversation_id`：事实来自哪个对话；
- `related_vulnerability_id`：可选的正式漏洞关联。

这些字段在工具层组装后交给数据库 Upsert。`internal/app/project_fact_tools.go:132 registerProjectFactTools`、`internal/database/project.go:43 ProjectFact`

数据库以 `(project_id, fact_key)` 为唯一键，同一个 Agent 或多个会话重复写相同 fact_key 时更新同一条记录，而不是生成重复事实。`internal/database/database.go:342 createProjectFactsTable`、`internal/database/database.go:359 createProjectFactsTable`、`internal/database/project.go:346 DB.UpsertProjectFact`

更新已有事实时，如果只想更新 summary、置信度或关联关系而没有传 body，代码会保留原 body，避免把已经保存的攻击链或证据覆盖为空。`internal/database/project.go:338 mergeFactBodyOnUpdate`、`internal/database/project.go:359 DB.UpsertProjectFact`

如果工具参数带 `links`，系统还会把事实关系保存到独立的 `project_fact_edges` 表；没有显式 links 时，也可以从 body 的关系段解析入边。`internal/app/project_fact_tools.go:149 registerProjectFactTools`、`internal/project/fact_edges_apply.go:31 PersistFactIncomingLinks` 项目事实边以项目、来源 key、目标 key 和边类型作为唯一关系，用于生成攻击路径。`internal/database/database.go:362 createProjectFactEdgesTable`

#### 3. 漏洞记录如何保存

Agent 验证出可复现漏洞后调用 `record_vulnerability`。工具层会先检查：

- title 和 severity 是否存在；
- severity 是否属于合法枚举；
- 是否具备目标、复现步骤、证据、影响和修复建议等独立复现字段。

字段不完整时工具直接返回软错误，不创建半成品漏洞。`internal/app/vulnerability_tools.go:258 registerRecordVulnerabilityTool`、`internal/app/vulnerability_tools.go:283 registerRecordVulnerabilityTool`

保存前，代码从工具上下文获得当前 conversation_id，再通过对话绑定关系补出 project_id；新漏洞默认状态为 `open`。`internal/app/vulnerability_tools.go:287 registerRecordVulnerabilityTool`、`internal/app/vulnerability_tools.go:292 registerRecordVulnerabilityTool`

数据库为每条漏洞分配独立 UUID，并写入 `vulnerabilities` 表。记录字段包括标题、等级、状态、类型、目标、前置条件、复现步骤、证据、影响、修复建议和复测说明。`internal/database/vulnerability.go:93 Vulnerability`、`internal/database/vulnerability.go:118 DB.CreateVulnerability` 漏洞表与事实表分离，但两者都保存 project_id 和 conversation_id，因此既能按项目汇总，也能追溯来源会话。`internal/database/database.go:378 createVulnerabilitiesTable`

#### 4. 项目事实如何自动重新注入

项目事实不是把所有 body 原文直接塞给模型，而是采用“**自动注入轻量索引 + 按需获取详情**”两级机制。

每次 Agent 请求开始时，Handler 根据 conversation_id 查询 project_id，然后调用 `BuildProjectBlackboardBlock`，组合两部分内容：

```text
项目授权范围 Scope
+
项目事实索引 Fact Index
```

`internal/handler/project_context.go:47 AgentHandler.projectBlackboardBlock`、`internal/project/scope_block.go:77 BuildProjectBlackboardBlock`

事实索引从数据库读取当前项目下的事实，默认排除 `deprecated`，并按 pinned、类别和更新时间排序。`internal/database/project.go:255 DB.ListProjectFactsForIndex`、`internal/project/blackboard.go:31 BuildFactIndexBlock`

注入的每一行只包含：

```text
[fact_key] category — summary (confidence) + 关系边提示
```

完整 body 不进入系统提示，以免大量 HTTP 响应、扫描输出和 POC 挤占模型上下文。索引还会附带关系边和攻击路径速览，并受到最大字符预算限制。`internal/project/blackboard.go:58 BuildFactIndexBlock`、`internal/project/blackboard.go:74 BuildFactIndexBlock`、`internal/project/blackboard.go:92 BuildFactIndexBlock`

如果 Agent 需要详细内容，系统提示要求它调用 `get_project_fact(fact_key)`，再从数据库读取完整 body、来源会话和关联漏洞 ID。`internal/projectprompt/blackboard.go:73 FactRecordingBlackboardSection`、`internal/app/project_fact_tools.go:175 registerProjectFactTools`、`internal/app/project_fact_tools.go:187 registerProjectFactTools`

#### 5. 不同 Agent 模式中的注入位置

**单 Agent：** Handler 构建会话上下文块后传给单 Agent Runner，Runner 把它追加到系统指令。`internal/handler/project_context.go:12 AgentHandler.agentSessionContextBlock`、`internal/multiagent/eino_single_runner.go:169 RunEinoSingleChatModelAgent`

**多 Agent 主协调器 / Supervisor：** 同一个上下文块作为 `systemPromptExtra` 传入多代理 Runner，并追加到 orchestrator 的系统提示，因此主协调器能够直接看到当前项目的范围和事实索引。`internal/multiagent/runner.go:324 RunDeepAgent`

**Deep 模式 task 子任务：** 项目额外构建一份事实索引，通过 task 中间件追加到 task 的 description，避免子代理只收到一句模糊委派而看不到项目共识。`internal/multiagent/runner.go:376 RunDeepAgent`、`internal/multiagent/runner.go:384 RunDeepAgent`、`internal/multiagent/sub_agent_context.go:35 newTaskContextEnrichMiddleware`

**Supervisor 专家：** 主 Supervisor 自动看到黑板索引；具体专家依靠 transfer 交接包获得本轮必要事实，并且可以通过项目事实 MCP 工具继续查询完整详情。当前代码没有把完整黑板 body 复制进每个专家的系统提示，这可以减少上下文重复和敏感证据扩散。

**上下文摘要后：** 长会话触发 summarization 时，Finalize 会重新从数据库构建最新事实索引，并替换系统消息中的旧索引，避免摘要压缩后仍使用过期的攻击面或漏洞状态。`internal/multiagent/eino_summarize.go:191 newEinoSummarizationMiddleware`、`internal/multiagent/eino_summarize.go:233 refreshFactIndexInMessages`、`internal/multiagent/eino_summarize.go:261 refreshFactIndexInMessages`

#### 6. 漏洞记录是否自动注入

**漏洞详情不会被自动批量注入系统提示。** 自动注入的是项目事实索引，而不是完整漏洞列表和 POC。

后续 Agent 获取漏洞使用两步按需加载：

1. 调用 `list_vulnerabilities` 获取当前项目的漏洞摘要和 ID；对话已绑定项目时，默认查询项目范围。`internal/app/vulnerability_tools.go:41 buildVulnerabilityListFilter`、`internal/app/vulnerability_tools.go:331 registerListVulnerabilitiesTool`
2. 对某个 ID 调用 `get_vulnerability`，读取完整 POC、影响和修复字段，并检查该漏洞是否属于当前项目或当前会话。`internal/app/vulnerability_tools.go:416 registerGetVulnerabilityTool`、`internal/app/vulnerability_tools.go:433 registerGetVulnerabilityTool`

因此推荐同一确认漏洞写两份互相关联的数据：

```text
project_fact:
  finding/sqli-login
  summary = 登录接口存在可复现 SQL 注入
  body = 攻击链、原始请求响应、上下游关系
  related_vulnerability_id = <漏洞 ID>

vulnerability:
  title / severity / target / reproduction_steps
  evidence / impact / recommendation / retest_notes
```

事实摘要负责让后续 Agent 知道“项目已经发现了什么”，正式漏洞记录负责在需要写报告或复测时按 ID 取回完整交付信息。

### 结合代码的实现总结

完整数据流可以概括为：

```text
Agent 发现新事实
  → upsert_project_fact
  → conversation_id 查询 project_id
  → project_facts 按 project_id + fact_key Upsert
  → project_fact_edges 保存攻击路径关系

Agent 验证漏洞
  → record_vulnerability
  → 校验复现和证据字段
  → conversation_id 关联 project_id
  → vulnerabilities INSERT，状态默认为 open

下一次 Agent 请求
  → conversation_id 查询 project_id
  → BuildProjectBlackboardBlock
      ├─ BuildScopeBlock
      └─ BuildFactIndexBlock
  → agentSessionContextBlock
  → 追加到单 Agent / 多 Agent 主协调器 system prompt
  → Deep task 再把事实索引追加到子任务 description

需要详情时
  → get_project_fact(fact_key)
  → list_vulnerabilities
  → get_vulnerability(id)
```

1. **事实写入入口**：工具从当前会话解析项目，并组装 ProjectFact。`internal/app/project_fact_tools.go:119 registerProjectFactTools`、`internal/app/project_fact_tools.go:132 registerProjectFactTools`
2. **事实幂等更新**：数据库以项目和 fact_key 定位旧记录，更新时保留 ID、创建时间和未覆盖的 body。`internal/database/project.go:346 DB.UpsertProjectFact`、`internal/database/project.go:359 DB.UpsertProjectFact`
3. **攻击链关系**：links 被持久化到独立关系表，索引注入时重新生成关系提示和攻击路径速览。`internal/app/project_fact_tools.go:149 registerProjectFactTools`、`internal/project/blackboard.go:92 BuildFactIndexBlock`
4. **漏洞写入入口**：工具校验完整字段后创建漏洞，并从会话继承项目 ID。`internal/app/vulnerability_tools.go:283 registerRecordVulnerabilityTool`、`internal/app/vulnerability_tools.go:287 registerRecordVulnerabilityTool`、`internal/database/vulnerability.go:118 DB.CreateVulnerability`
5. **主 Agent 注入**：请求开始时构建范围和事实索引，作为附加系统提示传给单 Agent 或多 Agent 主协调器。`internal/project/scope_block.go:77 BuildProjectBlackboardBlock`、`internal/handler/project_context.go:12 AgentHandler.agentSessionContextBlock`、`internal/multiagent/runner.go:324 RunDeepAgent`
6. **子任务注入**：Deep 的 task 调用被中间件改写，自动附带用户上下文和项目事实索引。`internal/multiagent/sub_agent_context.go:35 newTaskContextEnrichMiddleware`、`internal/multiagent/sub_agent_context.go:50 taskContextEnrichMiddleware.WrapInvokableToolCall`
7. **摘要后刷新**：上下文压缩完成时重新从数据库加载索引并替换旧 system 段。`internal/multiagent/eino_summarize.go:233 refreshFactIndexInMessages`
8. **漏洞按需读取**：正式漏洞不自动批量注入，Agent 先取摘要列表，再根据 ID 获取完整详情。`internal/app/vulnerability_tools.go:331 registerListVulnerabilitiesTool`、`internal/app/vulnerability_tools.go:416 registerGetVulnerabilityTool`

一句话总结：**项目事实采用“稳定 key 幂等更新、摘要自动注入、正文按需读取”，漏洞采用“独立记录、项目归属、按 ID 查询”；两者通过项目 ID、来源会话和关联漏洞 ID 串成可追溯的共享记忆。**

### 面试口述版

一句话说，这个项目没有把所有历史扫描结果直接塞进模型上下文，而是做了分层记忆。资产、端口、认证态和攻击链等持续变化的认知，以项目和稳定业务键为唯一维度做幂等更新；正式漏洞则单独保存等级、状态、复现步骤、证据、影响和修复建议。后续请求开始时，系统根据对话绑定的项目读取最新事实，只把事实键、摘要、置信度和关系边组成轻量索引追加到主代理系统提示，完整请求响应和证明材料需要时再通过工具查询。深度任务还会把事实索引附加到子任务交接中；长上下文压缩后也会从数据库刷新索引。漏洞详情不会批量自动注入，而是先列出项目漏洞摘要，再按编号读取完整记录。这样既保证跨会话共享，又避免大量证据占满上下文。

## Q5: 共享事实黑板全部存入数据库吗？报告生成阶段是如何检索并生成报告的？

### 原理剖析

#### 1. 黑板的“权威状态”存数据库，但并不是所有评估数据都只存数据库

如果把“共享事实黑板”严格定义为项目范围、结构化事实和事实关系边，那么它的权威数据确实保存在 SQLite：

```text
projects.scope_json       项目授权范围
project_facts             结构化事实
project_fact_edges        事实之间的攻击路径关系
vulnerabilities           正式漏洞记录
```

项目、事实、关系边和漏洞表在数据库初始化时分别创建。`internal/database/database.go:329 createProjectsTable`、`internal/database/database.go:342 createProjectFactsTable`、`internal/database/database.go:362 createProjectFactEdgesTable`、`internal/database/database.go:378 createVulnerabilitiesTable`

但以下内容不等于黑板本体，也不一定全部存在数据库中：

| 数据 | 主要存储位置 | 说明 |
|---|---|---|
| 事实 summary/body、confidence、来源和关联漏洞 | SQLite `project_facts` | 黑板权威状态 |
| 事实关系边 | SQLite `project_fact_edges` | 攻击路径结构 |
| 正式漏洞字段 | SQLite `vulnerabilities` | 可交付 findings |
| MCP 工具执行参数和结果 | SQLite 工具监控表 | 供执行详情和审计查询 |
| 下载文件、HTML、JS、截图、报告素材 | 项目/会话 workspace 文件系统 | 数据库事实中通常保存路径和摘要 |
| 过长工具输出的 reduction 工件 | 文件系统 | 模型只保留截断正文和可读取路径 |
| 上下文压缩前 transcript | 文件系统 `conversation_artifacts/...` | 便于摘要后恢复历史细节 |
| 注入 Agent 的“项目黑板索引” | 不单独持久化 | 每次请求时由数据库动态生成 |

项目绑定会话共享 `projects/<project_id>` 工作目录，未绑定项目时使用会话独立目录。`internal/project/workspace.go:25 WorkspaceRootDir`、`internal/project/workspace.go:42 EnsureWorkspace` 大工具结果启用 reduction 时也按项目或会话创建文件目录。`internal/multiagent/eino_middleware.go:106 reductionCacheRootDir`、`internal/multiagent/eino_middleware.go:121 buildReductionMiddleware` 上下文压缩前的转录则写到数据库旁的 `conversation_artifacts` 目录。`internal/multiagent/eino_summarize.go:130 newEinoSummarizationMiddleware`、`internal/multiagent/eino_summarize.go:447 writeSummarizationTranscript`

因此准确说法是：**共享事实的结构化索引与正文以数据库为准，大体量原始证据可以落文件系统，数据库事实保存摘要、路径和关联。**

#### 2. 黑板索引不是数据库里的一张快照表

Agent 看到的黑板索引不是提前保存的一段字符串，而是每次运行时动态查询 `project_facts` 和 `project_fact_edges` 后生成的投影：

```text
SQLite 权威事实
  → 排除 deprecated
  → pinned/类别/更新时间排序
  → 提取 fact_key + category + summary + confidence
  → 拼接关系边与攻击路径速览
  → 按字符预算截断
  → 追加到 system prompt
```

索引构建入口是 `BuildFactIndexBlock`。`internal/project/blackboard.go:31 BuildFactIndexBlock` 它读取事实和全部关系边，但输出行只使用 key、类别、摘要、置信度和关系提示，不把所有 body 直接塞进上下文。`internal/project/blackboard.go:45 BuildFactIndexBlock`、`internal/project/blackboard.go:74 BuildFactIndexBlock`

这意味着数据库中的事实发生更新后，下次 Agent 请求会得到新的索引，不需要额外同步一份“黑板文本”。

#### 3. 当前报告生成有两条不同路径

当前项目需要区分：

1. **Agent 语义报告**：由 `reporting-remediation` 专家读取范围、事实和漏洞后，使用大模型生成管理摘要、发现、时间线和修复路线图；
2. **漏洞批量导出**：后端直接查询漏洞表并拼接 Markdown，不经过大模型，也不读取项目事实和攻击链。

这两条路径解决的问题不同：前者负责综合分析和风险沟通，后者负责确定性导出正式漏洞记录。

#### 4. Agent 报告阶段如何检索

报告专家提示明确说明，它默认不拥有父代理全部上下文，只能依赖 transfer/task description 中的目标、范围、证据来源和阶段结论；缺少信息时不能直接生成最终报告。`agents/reporting-remediation.md:24 报告撰写与修复建议子代理`、`agents/reporting-remediation.md:26 输入前置条件`

推荐的真实检索流程是：

```text
Supervisor/主代理
  ↓ 交接 Scope、阶段结论、关键 fact_key、漏洞 ID、工件路径
报告专家
  ↓
读取自动附带的项目事实索引
  ↓
list_project_facts / search_project_facts
  ↓
对关键 fact_key 调用 get_project_fact 读取完整 body
  ↓
list_vulnerabilities(scope=project)
  ↓
对每个正式漏洞调用 get_vulnerability(id)
  ↓
必要时 read_file 读取 reduction/workspace 中的大证据工件
  ↓
归一化、去重、检查证据完整性
  ↓
生成结构化 Markdown 报告
```

项目事实提供三种读取方式：分页列表、关键词搜索和按 key 获取完整详情。`internal/app/project_fact_tools.go:227 registerProjectFactTools`、`internal/app/project_fact_tools.go:264 registerProjectFactTools`、`internal/app/project_fact_tools.go:175 registerProjectFactTools`

漏洞则先按项目列出摘要和 ID，再按 ID 获取完整字段。`internal/app/vulnerability_tools.go:331 registerListVulnerabilitiesTool`、`internal/app/vulnerability_tools.go:416 registerGetVulnerabilityTool`

报告专家 Markdown 中的 `tools: []` 并不表示无工具。当前工具选择逻辑规定：角色工具列表为空时使用全部已注册工具，因此报告专家具备项目事实、漏洞查询和文件读取等工具能力。`internal/agent/agent.go:303 Agent.getAvailableTools`、`internal/agent/agent.go:305 Agent.getAvailableTools`、`internal/agent/agent.go:321 Agent.getAvailableTools`

这也是一个值得优化的点：报告 Agent 原则上应显式限制为只读工具，避免它在报告阶段仍拥有扫描、命令执行等有副作用的工具。

#### 5. 不同编排模式下报告专家获得上下文的方式

**Deep 模式：** task 中间件会把用户上下文和项目事实索引自动追加到 task description，所以报告子代理天然能看到事实目录，再按 key 深取。`internal/multiagent/sub_agent_context.go:35 newTaskContextEnrichMiddleware`、`internal/multiagent/sub_agent_context.go:50 taskContextEnrichMiddleware.WrapInvokableToolCall`

**Supervisor 模式：** 主 Supervisor 自动看到项目黑板索引，但报告专家主要依赖 Supervisor 的 transfer 交接包。Supervisor 提示要求交接时写清已知事实、唯一任务、成功标准和工件路径，避免专家在上下文隔离时重新猜测。`agents/orchestrator-supervisor.md:95 委派策略`、`agents/orchestrator-supervisor.md:97 transfer 交接包`、`agents/orchestrator-supervisor.md:111 工件减失忆`

因此报告阶段不能只发送“请生成报告”，更合理的交接内容应类似：

```text
目标与范围：project scope 摘要
评估时间线：侦察/枚举/验证阶段及时间
关键事实：target/*、infra/*、auth/*、chain/*
正式漏洞：vuln ID 列表，排除 false_positive/ignored
阻塞项：未验证原因及残余风险
工件路径：扫描清单、截图、请求响应、工具输出
交付结构：Executive Summary / Findings / Timeline / Roadmap / Appendix
```

#### 6. 报告内容如何生成

报告专家读取证据后，由大模型按固定结构完成语义综合：

1. **Executive Summary**：范围、总体风险、Top-3 风险和建议方向；
2. **Findings & Evidence**：按严重程度和影响面组织正式漏洞；
3. **Timeline & Process**：整合事实来源会话和阶段过程；
4. **Remediation Roadmap**：按优先级、成本和收益排序；
5. **Appendix**：证据索引、假设、阻塞项和工件路径。

这套输出格式定义在报告专家提示中。`agents/reporting-remediation.md:36 核心职责`、`agents/reporting-remediation.md:42 输出格式`

生成时应该以 `vulnerabilities` 作为正式 findings 主表，以 `project_facts` 补充背景、攻击链、失败尝试和资产关系；不能把 tentative 候选直接写成已确认漏洞，也不能把 false_positive 当作正式发现。

当前源码中**未找到一个独立的 `ReportService` 或 `generate_project_report` 工具**自动完成“查询全部项目事实 + 查询全部漏洞 + 生成并保存 DOCX/PDF”的完整后端流水线。现在的语义报告主要由 Agent 在对话中生成 Markdown 文本，是否写入文件取决于 Agent 是否使用文件工具或上层是否另行保存。

#### 7. 后端漏洞导出与 Agent 报告有什么区别

项目已有确定性的漏洞导出接口。它根据筛选条件查询全部漏洞，可以按对话或任务分组，并生成汇总或拆分 Markdown。`internal/handler/vulnerability.go:389 VulnerabilityHandler.ExportVulnerabilities`

导出代码逐条写入标题、严重程度、状态、目标、复现步骤、证据、影响、修复建议和复测方式。`internal/handler/vulnerability.go:480 appendVulnerabilityMarkdown`

但它有三个限制：

- 只读取 `vulnerabilities`，不会读取 `project_facts`；
- 不会重建攻击路径或业务背景；
- 返回的是 `filename + content` JSON，由前端下载，不是服务端持久化的正式报告文件。`internal/handler/vulnerability.go:452 VulnerabilityHandler.ExportVulnerabilities`、`internal/handler/vulnerability.go:472 VulnerabilityHandler.ExportVulnerabilities`

因此它更像“漏洞记录导出器”，而不是完整的项目安全评估报告生成器。

#### 8. 推荐的生产化报告流水线

若要把当前能力做成稳定的报告生成模块，建议新增一个后端 Report Builder，而不是完全依赖报告 Agent 自主选工具：

```text
GenerateProjectReport(projectID)
  ↓
加载 projects.scope_json
  ↓
加载非 deprecated 的 project_facts + edges
  ↓
加载 open/confirmed 漏洞，过滤 false_positive/ignored
  ↓
校验证据完整性和关联关系
  ↓
生成 ReportContext（结构化 JSON）
  ↓
报告 Agent 只负责总结和风险沟通
  ↓
模板渲染 Markdown/HTML/DOCX/PDF
  ↓
reports 表保存版本、状态、文件路径和证据快照时间
```

建议将报告 Agent 的工具限制为：

```text
list_project_facts
search_project_facts
get_project_fact
list_vulnerabilities
get_vulnerability
read_file
analyze_image（可选）
```

这样能够减少报告阶段误调用扫描或执行工具的风险，并确保同一数据库快照生成的报告可重复、可审计。

### 结合代码的实现总结

当前项目的存储和报告链路可以概括为：

```text
结构化共享记忆
  projects.scope_json
  project_facts
  project_fact_edges
  vulnerabilities
        ↓ SQLite

大体量证据
  workspace 文件
  reduction 工件
  summarization transcript
        ↓ 文件系统

报告阶段
  Supervisor/Deep 交接范围、fact_key、漏洞 ID、工件路径
        ↓
  reporting-remediation
        ↓
  list/search/get project facts
  list/get vulnerabilities
  read_file 工件
        ↓
  LLM 生成结构化 Markdown

另一条确定性路径
  GET /vulnerabilities/export
        ↓
  只查询 vulnerabilities
        ↓
  后端拼接 Markdown filename + content
```

1. **黑板权威状态**：项目事实和边存 SQLite，项目事实按稳定 key 更新。`internal/database/database.go:342 createProjectFactsTable`、`internal/database/database.go:362 createProjectFactEdgesTable`
2. **索引是运行时投影**：每次请求从数据库读取事实和边，生成受预算控制的摘要索引，不另存索引快照。`internal/project/blackboard.go:31 BuildFactIndexBlock`
3. **大证据不强塞数据库黑板**：下载文件和分析素材使用项目 workspace，过长工具输出由 reduction 落文件。`internal/project/workspace.go:25 WorkspaceRootDir`、`internal/multiagent/eino_middleware.go:121 buildReductionMiddleware`
4. **报告专家的检索入口**：项目事实有 list/search/get，漏洞有 list/get；角色工具为空时当前实现给予全部工具。`internal/app/project_fact_tools.go:227 registerProjectFactTools`、`internal/app/vulnerability_tools.go:331 registerListVulnerabilitiesTool`、`internal/agent/agent.go:305 Agent.getAvailableTools`
5. **Agent 语义报告**：报告专家按管理摘要、发现、时间线、修复路线和附录组织证据。`agents/reporting-remediation.md:36 核心职责`、`agents/reporting-remediation.md:42 输出格式`
6. **后端漏洞导出**：现有导出接口只从漏洞表确定性生成 Markdown，不等价于融合黑板和攻击链的完整报告。`internal/handler/vulnerability.go:389 VulnerabilityHandler.ExportVulnerabilities`

一句话总结：**黑板的结构化事实和关系存数据库，原始大证据可存文件系统；当前报告主要由报告 Agent 按需检索事实、漏洞和工件后生成 Markdown，后端另有只面向漏洞表的确定性导出，但还没有完整的项目级报告构建服务。**

### 面试口述版

一句话说，共享黑板的权威状态主要在数据库中，包括项目范围、结构化事实、事实关系和正式漏洞，但并不是所有原始证据都塞进数据库。大体量扫描输出、截图和下载文件会按项目保存到隔离工作目录，过长工具结果和上下文转录也会落文件，黑板事实只记录摘要、关键证据和路径。报告阶段由协调代理把范围、关键事实、漏洞编号和工件路径交给报告专家；报告专家先读取事实索引，再按关键词或事实键获取完整攻击链，并按项目列出正式漏洞、逐条读取证据，最后生成管理摘要、详细发现、时间线和修复路线。目前项目还提供了只读取漏洞表的 Markdown 导出，但没有一个完整的后端报告服务自动融合黑板、攻击链和文件证据，所以更稳妥的演进方向是先由后端构建结构化报告上下文，再让模型只负责总结和风险沟通。
