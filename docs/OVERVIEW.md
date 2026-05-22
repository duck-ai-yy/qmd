# qmd · 一页速览

## 解决什么问题

- 一个上千篇 markdown 的笔记/文档库,`grep` 只能命中**逐字相同**的关键词——同义词、改写、换个说法的提问全部漏掉。
- 想让 LLM 回答"我的笔记里关于 X 怎么说",只能把整个文件夹**粘进上下文**——又贵又超长,而且大部分内容无关。
- 写过的东西**记不住在哪个文件**——知道写过,翻不到,靠文件名瞎猜。
- 想要语义搜索,现成方案几乎都要**联网 + API key + 把私有笔记上传**给第三方。

## 用什么办法

> **一句查询,扇出成 N 路检索,再融合 —— 全程本地,零联网。**

输入:一个或多个 markdown / 代码目录(`index.yml` 里登记为 collection)+ 一句自然语言查询。
qmd 先把目录切块、用本地 GGUF 模型算向量、灌进 SQLite;查询时把这句话**扩写成多个带类型的变体**(lex / vec / hyde),分别走关键词检索和向量检索,用 RRF 融合排名,再让本地 LLM 对候选块重排。
输出:按相关度排好的文档/片段,可输出 json / csv / md / xml / cli,或经 MCP 喂给 AI agent。

---

## 实现架构

```
        ┌──────────────────── Entry ────────────────────┐
     cli/qmd.ts          mcp/server.ts          index.ts (SDK)
        └───────────────────────┬───────────────────────┘
                                ▼
  ═══════════════════════ Core / Pipeline ═══════════════════════

  [索引流]  collections.ts ──► reindexCollection() ──► chunk
            (index.yml)              │             (ast.ts / regex)
                                     ▼
                          llm.ts: embed ──► content_vectors

  [查询流]  query ──► hybridQuery()
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
     llm.ts: expandQuery        searchFTS (BM25)
     → lex / vec / hyde         + 向量检索
              └───────────┬───────────┘
                          ▼
            reciprocalRankFusion (RRF)
                          ▼
            chunk 选择 ──► llm.ts 重排(只排块,不排全文)
                          │
  ════════════════════ Cross-cutting ════════════════════
   db.ts (SQLite + sqlite-vec, 跨 Bun/Node)   llm_cache 表
                          │
  ═══════════════════════ Output ═══════════════════════
            formatter.ts ──► json / csv / md / xml / cli
```

**4 层结构**

| 层 | 角色 | 模块 |
|---|---|---|
| Entry | 三个入口共用同一内核 | `cli/qmd.ts`、`mcp/server.ts`、`index.ts` |
| Core | 索引 + 检索主流程 | `store.ts`、`llm.ts`、`ast.ts`、`collections.ts` |
| Cross-cutting | 被多处共用、吸收环境地狱 | `db.ts`、`llm_cache` 表、`paths.ts` |
| Output | 把裸数据塑成各种形态 | `cli/formatter.ts`、`maintenance.ts` |

---

## 关键洞察

**1. 查询先扇出再融合,而不是单路检索**
`expandQuery()` 把一句话拆成带类型的变体:`lex` 走 BM25、`vec` 走向量、`hyde` 先编一段假设性答案再向量检索。每种检索器各有盲区(关键词漏同义词,向量漏专有名词),`reciprocalRankFusion` 用排名互补补盲。

**2. BM25 strong-signal 旁路,让常见查询不付 LLM 税**
`hybridQuery` Step 1 先跑一次 BM25:若 top 分数够高、且与第二名差距够大,直接判定"信号强",**跳过整个 LLM 扩写**。昂贵的模型调用只留给真正模糊的查询。

**3. reranker 只吃 chunk,不吃整篇文档**
Step 6 注释直接写明 "NOT full bodies — O(tokens) trap"。先切块、按关键词挑出每篇最相关的块,只把块送进 reranker——否则重排成本随文档长度爆炸。

**4. 内容寻址存储,天然去重 + 增量更新**
`content` 表按内容 hash 存,`documents` 表只引用 hash,docid 就是 hash 前 6 位。同样内容的多个副本只存一份;重建索引时 hash 没变的文件直接跳过,只处理改动过的。

**5. 横切层专门吸收"贵"和"危险"**
`llm_cache` 表缓存 LLM 响应(扩写/重排是幂等的,可缓存)。`db.ts` 一整个模块只为处理:macOS 系统 SQLite 禁用扩展加载、Bun 与 Node 两套 sqlite 绑定的差异。环境地狱和 LLM 成本被关进可替换的横切层,主流程保持干净。

**6. store 返回裸数据,formatter 决定形态**
`store.ts` 顶部注释:"returns raw data structures that can be formatted by CLI or MCP consumers"。检索内核不关心输出格式,所以 CLI、MCP server、SDK 三个入口能共用同一套 `hybridQuery`。

**7. 优雅降级是默认设计,不是补丁**
`sqlite-vec` 加载失败 → 仍能跑 BM25;tree-sitter 解析失败或语言不支持 → 回退 regex 分块;LLM 扩写抛错 → 用 fallback queryables。每一层都假设下游依赖可能缺席,缺了就降级而不是崩溃。

---

## 最短描述

> qmd 是 **一个本地的语义文档搜索引擎**:把 markdown/代码目录切块、用本地 GGUF 模型算向量灌进 SQLite,查询时一句话扇出成多路检索、RRF 融合、本地 LLM 重排——让任何人在不联网、不交 API key、不上传私有笔记的前提下,对自己的文档库做"按意思找"而非"按字找"。
