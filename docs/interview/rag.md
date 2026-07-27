# RAG：知识库检索、索引与排序

## Q1: RAG 流程中为什么要引入父子索引？BM25和向量检索如何融合？

### 原理剖析

**先给结论：父子索引用“小块召回精度”换取“答案上下文完整性”；BM25 与向量检索用两路召回互补，再在统一的候选标识上做排名融合，而不是直接相加两个原始分数。**

#### 1. 父子索引解决什么矛盾

RAG 分块存在一个天然冲突：

- 块太大，单个 embedding 混入多个主题，检索命中位置不精确，BM25 的词频也更容易被无关正文稀释；
- 块太小，召回虽然精准，但定义、前置条件、代码上下文和结论可能被切到相邻块，模型只看命中块就容易断章取义。

父子索引把两种粒度拆开：**父文档保存完整、可阅读的上下文和元数据；子块保存可检索的短文本、向量和倒排词项。** 查询时只在子块层做向量/BM25 召回，获得精确命中；融合和重排后，按 `parent_id + chunk_index` 回查命中块附近窗口，或在预算允许时取父文档的相关章节，再把有限上下文交给模型。

推荐的数据关系是：

```text
父文档（parent）
  parent_id / 标题 / 来源 / ACL / 更新时间 / 正文或章节
       │ 1:N
       ├─ 子块 0：child_id / chunk_index / text / embedding / BM25 terms
       ├─ 子块 1：child_id / chunk_index / text / embedding / BM25 terms
       └─ 子块 2：child_id / chunk_index / text / embedding / BM25 terms

查询 → 子块双路召回 → 子块级融合/重排 → 按父文档去重
     → 取命中块 ± 邻块或相关父章节 → token 预算截断 → LLM
```

父子索引不是“召回后把整个父文档都塞给模型”。应以命中的 child 为锚点，通常补 `i-1、i、i+1` 或同一标题小节；每个父文档限制保留的窗口数，并按 token 预算裁剪。这样既保住上下文，又避免长文档吞掉 prompt 预算、同一父文档的多个相邻块垄断 TopK。

本项目已经具备**物理上的父子数据模型**：`knowledge_base_items` 存知识项的正文和元数据，`knowledge_embeddings` 存 `item_id`、`chunk_index`、`chunk_text` 和 embedding，且以外键关联知识项。`internal/database/database.go:1485 DB.initKnowledgeTables`、`internal/database/database.go:1488 DB.initKnowledgeTables`、`internal/database/database.go:1500 DB.initKnowledgeTables` 索引链先接收以知识项 ID 为根文档 ID 的正文，再切块、为每个子块写入顺序索引并落向量行。`internal/knowledge/indexer.go:171 Indexer.IndexItem`、`internal/knowledge/index_pipeline.go:55 buildKnowledgeIndexChain`、`internal/knowledge/index_pipeline.go:70 newChunkEnrichLambda`、`internal/knowledge/eino_sqlite_indexer.go:125 SQLiteIndexer.Store`

但要准确区分：项目目前**不是完整的父子检索**。向量检索返回的是 child chunk；工具层只把已命中的 chunk 按同一个 `item_id` 分组并按 `chunk_index` 排序展示，并不会按命中块额外从数据库补邻块或完整父章节。`internal/knowledge/retriever.go:189 Retriever.vectorSearch`、`internal/knowledge/retriever.go:312 Retriever.vectorSearch`、`internal/knowledge/tool.go:166 RegisterKnowledgeTool`、`internal/knowledge/tool.go:215 RegisterKnowledgeTool` 因此，父子“存储关系”已有，父块 hydration/window 扩展仍是可演进能力，不能说成现成功能。

#### 2. BM25 与向量检索各解决什么问题

- **向量检索**：将 query 和 child chunk 编码为向量，按余弦相似度找语义近似内容；擅长“身份验证绕过”和“绕过认证”这类同义改写。项目当前正是对查询生成 embedding、遍历候选向量、计算余弦相似度，再按阈值与 TopK 截断。`internal/knowledge/retriever.go:189 Retriever.vectorSearch`、`internal/knowledge/retriever.go:216 Retriever.vectorSearch`、`internal/knowledge/retriever.go:279 Retriever.vectorSearch`、`internal/knowledge/retriever.go:301 Retriever.vectorSearch`
- **BM25**：基于词项匹配、词频、逆文档频率和长度归一化排序；擅长 CVE 编号、函数名、参数、命令、payload、错误码等稀有精确字面量。例如 `pg_sleep(5)`、`UNION SELECT` 或某个工具名，不能只赌 embedding 能把精确符号保留下来。

当前项目尚未实现 BM25 或 RRF：检索器注释明确为“纯向量检索”，源码中未找到 BM25/RRF 实现；混合检索在路线图中仍是待办，包括引入 BM25 倒排索引、实现 RRF 和查询分类器。`internal/knowledge/retriever.go:20 Retriever`、`internal/knowledge/retriever.go:189 Retriever.vectorSearch`、`docs/interview/TODO.md:148 Phase 1（短期）— BM25 混合`、`docs/interview/TODO.md:150 引入 BM25 引擎`、`docs/interview/TODO.md:152 实现 RRF 融合函数`

#### 3. 正确的融合方式：同一 child ID 上做 RRF，再重排和回填父上下文

不要直接把“余弦相似度 + BM25 分数”线性相加：二者的数值尺度、分布和截断方式不同，权重会随语料和查询漂移。更稳妥的是 **Reciprocal Rank Fusion，RRF**，只使用每一路的排名：

```text
score(child) = w_vec / (k + rank_vec(child))
             + w_bm25 / (k + rank_bm25(child))
```

- 每路先取 Top-N child；两路必须使用相同的租户/ACL、`risk_type`、知识库版本和过滤条件；
- 使用稳定的 `child_id` 去重并累计 RRF 分；未命中的通道贡献为 0；
- `k` 用于平滑头部排名，常以 60 作为起点，但应通过离线评测调参；
- 查询包含 CVE、函数名、payload、命令或特殊符号时可提高 `w_bm25`；自然语言问题可提高 `w_vec`；分类不可靠时先 0.5/0.5；
- 取融合 Top-M 后交给 cross-encoder reranker，让它对 `(query, child text)` 做精排；最后按父文档聚合、控制每父文档数量，并回填命中窗口。

项目路线图已采用这一漏斗：两路各召回 10 条、去重后按加权 RRF 排序，取 Top-15 做 rerank，最终返回 Top-5；其文档也给出了排名而非原始分数的 RRF 公式，以及查询类型驱动的动态权重示例。`docs/interview/TODO.md:16 混合检索整体架构`、`docs/interview/TODO.md:43 数量变化`、`docs/interview/TODO.md:57 动态权重`、`docs/interview/TODO.md:81 RRF 融合`

现有流水线可复用其中的后半段：项目已将 MultiQuery、向量候选、HTTP reranker 和后处理串起来；reranker 接收 query 和候选正文并返回新的候选顺序，后处理再做内容去重、上下文预算截断和最终 TopK。`internal/knowledge/wire_retriever.go:18 WireRetrieverPipeline`、`internal/knowledge/wire_retriever.go:53 WireRetrieverPipeline`、`internal/knowledge/eino_pipeline_retriever.go:17 knowledgePipelineRetriever`、`internal/knowledge/eino_pipeline_retriever.go:70 knowledgePipelineRetriever.Retrieve`、`internal/knowledge/retrieval_postprocess.go:188 ApplyPostRetrieve`、`internal/knowledge/rerank_http.go:59 HTTPReranker.Rerank`

### 结合代码的实现总结

本项目的当前实现与建议演进路径如下：

```text
当前：
知识项正文
  → 标题/递归切块
  → item_id + chunk_index + chunk_text + embedding
  → MultiQuery → 纯向量 Top-N → Rerank → 去重/预算 → TopK

建议：
同一批 child chunks
  ├─ Vector Top-N（语义召回）
  └─ BM25 Top-N（精确词召回）
        ↓
  child_id 去重 + 加权 RRF
        ↓
  Top-M Rerank
        ↓
  parent_id 聚合、每父限额、命中块邻窗回填
        ↓
  token 预算截断 → Agent
```

1. **父子存储基础已存在**：知识项表是 parent，向量表是 child；child 通过 `item_id` 归属知识项，并保存 `chunk_index`。`internal/database/database.go:1488 DB.initKnowledgeTables`、`internal/database/database.go:1500 DB.initKnowledgeTables`、`internal/database/database.go:1510 DB.initKnowledgeTables`
2. **切块与编号**：索引链根据 Markdown 标题和递归分隔符切块，再为输出块写连续的 `chunk_index`。`internal/knowledge/index_pipeline.go:55 buildKnowledgeIndexChain`、`internal/knowledge/index_pipeline.go:64 buildKnowledgeIndexChain`、`internal/knowledge/index_pipeline.go:70 newChunkEnrichLambda`、`internal/knowledge/chunk_eino.go:35 newKnowledgeSplitter`
3. **当前召回粒度是 child**：查询向量化后，代码从 `knowledge_embeddings` 联表取 chunk 行，对每条 chunk 做余弦相似度排序、阈值过滤和 TopK 截断。`internal/knowledge/retriever.go:171 Retriever.knowledgeEmbeddingSelectSQL`、`internal/knowledge/retriever.go:189 Retriever.vectorSearch`、`internal/knowledge/retriever.go:279 Retriever.vectorSearch`、`internal/knowledge/retriever.go:297 Retriever.vectorSearch`
4. **当前只做展示级父文档聚合**：知识库工具会按知识项分组、以组内最大分排序，并按 `chunk_index` 输出已经命中的 chunks；没有“根据主匹配再查询相邻 chunks”的数据访问。`internal/knowledge/tool.go:166 RegisterKnowledgeTool`、`internal/knowledge/tool.go:193 RegisterKnowledgeTool`、`internal/knowledge/tool.go:215 RegisterKnowledgeTool`
5. **BM25/RRF 是待落地能力，不是现状**：当前检索器仅做纯向量；规划文件列出 BM25 倒排、RRF、动态权重和复用 reranker 的步骤。`internal/knowledge/retriever.go:20 Retriever`、`docs/interview/TODO.md:148 Phase 1（短期）— BM25 混合`、`docs/interview/TODO.md:150 引入 BM25 引擎`、`docs/interview/TODO.md:153 复用现有 Reranker`
6. **最小改造方案**：新增 child 级倒排索引，保证 BM25 与向量检索使用同一 `chunk_id` 和相同权限过滤；实现 `HybridRetriever` 并行取两路候选、执行 RRF、调用既有 reranker；最后新增 `FetchChunkWindow(itemID, chunkIndex, radius)`，按父文档去重并将窗口交给现有 token/字符预算后处理。现有后处理已经具备“正文去重 → 预算截断 → TopK”的边界，可继续复用。`internal/knowledge/retrieval_postprocess.go:100 dedupeByNormalizedContent`、`internal/knowledge/retrieval_postprocess.go:170 EffectivePrefetchTopK`、`internal/knowledge/retrieval_postprocess.go:188 ApplyPostRetrieve`

一句话概括：**child 负责找得准，parent/window 负责讲得全；向量负责语义召回，BM25 负责精确字面量召回，RRF 负责在不可比较的分数之间合理排队，reranker 负责最终判相关性。**

### 面试口述版

一句话说，父子索引是为了解决 RAG 里“切得小才找得准、上下文大才答得全”的矛盾。做法是把完整文档作为父级，把可检索的小片段作为子级；查询时在子片段上召回，命中后只回填相邻片段或相关章节，而不是把整篇文档塞进模型。这样既提高定位精度，又能保留定义、条件和结论等上下文。检索上，向量方式擅长理解同义表达，BM25 擅长函数名、编号、命令和 payload 这类精确词。两者不能直接相加，因为分数尺度不同；我会让两路各召回一批子片段，再按排名做加权融合，然后用重排序模型精排。最后按父文档去重、限制每篇文档占用的片段数，并按上下文预算裁剪。效果是召回更全、引用更完整；代价是多了一套索引、融合逻辑和离线评测工作。
