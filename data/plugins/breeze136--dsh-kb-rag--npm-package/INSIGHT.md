# DSH KB RAG

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2ce4679](https://github.com/Breeze136/dsh-kb-rag/tree/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Breeze136/dsh-kb-rag) [![npm 30d 3,234](https://img.shields.io/static/v1?label=npm+30d&message=3%2C234&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-kb-rag) [![最新发布 2026-10-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-kb-rag)
<!-- END META -->

> **功能**：从已入库的文献中定向检索，在 DSH 返回片段及可核引用。

> **亮点**：[Q01](#research-q01) 模型按问题找片段并保留上下文和引用

> **主要限制**：[Q02](#research-q02) 引用准确性和长期索引留存

**本文目录**

- [1 插件分析](#detail-section-1)
  - [1.1 用途与适用场景](#detail-section-2)
  - [1.2 能力、流程与成本](#detail-section-3)
  - [1.3 工程亮点](#detail-section-4)
  - [1.4 主要限制](#detail-section-5)
  - [1.5 使用建议](#detail-section-6)
  - [1.6 核查说明与分析版本](#detail-section-7)
- [2 未来设计假设（未验证）](#detail-section-8)
- [3 辅助信息](#detail-section-9)
- [4 研究问题与完整回答](#detail-section-10)
  - [Q01 · 读一组已获权论文时可省哪些往返？](#detail-section-11)
  - [Q02 · 入库和关闭时什么资料还留着？](#detail-section-12)
  - [Q03 · 怎样采纳并保留可核证据？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 在固定论文资料库里反复查证

打开多份全文逐一搜索

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 入库、检索和组织证据 | 获授权文献及测试资料，真实模型和环境待验 |
| 用户命令 | 调整检索状态 | 获授权文献及测试资料，真实模型和环境待验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host、子进程服务与 Python 引擎 | 是 | 执行入库与查询 | 继续使用本地资料检索 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 在公开且已知答案的小语料做人工查找对照 | 与旧路径结果一致 |
| 退出 | 对照多文档题的可核引用和排查人时 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 小型公开语料、准备索引和检查原文 | 环境核对和对照 | 实际投入未测 |
| 退出 | 停工具，单独审查资料及生成索引 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 模型按问题找片段并保留上下文和引用 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 引用准确性和长期索引留存

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 模型按问题找片段并保留上下文和引用

DSH 工具调用本地引擎处理入库、检索与证据组织

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 引用准确性和长期索引留存

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 对照多文档题的可核引用和排查人时

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 npm-package/kb_engine.py、npm-package/lib/index.js、npm-package/package.json 及固定范围 inventory；组件：npm-package。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Breeze136/dsh-kb-rag](https://github.com/Breeze136/dsh-kb-rag)
- **版本号**：1.6.8（[固定提交 2ce4679](https://github.com/Breeze136/dsh-kb-rag/tree/2ce4679db93c52eaeb0b903f0c774c56f5ca0708)）
- **版本日期**：2026-10-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 小语料准确时能减少重复查全文的人时

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 2 | 289 | 244 | 23 | — |
| .js | source | 3 | 2854 | 2367 | 398 | — |
| .md | source | 2 | 315 | — | — | 3212 |

</details>

**活跃度**

[![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Breeze136/dsh-kb-rag/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Breeze136/dsh-kb-rag/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 2ce4679db93c52eaeb0b903f0c774c56f5ca0708，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 读一组已获权论文时可省哪些往返？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件从已经入库的文档提取查询相关片段，RAG 路径组织证据并附引用信息。相对逐篇打开全文，可先按题找证据；仍需核片段所在文档和作者论点，引用格式不证明学术结论可靠。

#### 证据与依据

**依据 1 · 源码核查**：[npm-package/lib/index.js:1527-1569](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/lib/index.js#L1527-L1569)

模型触发检索并返回片段

<details>
<summary>查看原文（43行）</summary>

```text
    name: "kb_search",
    description: "在知识库中做混合检索（关键词 BM25 + 向量余弦，RRF 融合，×章节权重），返回最相关片段及精确来源（文件/标题/作者/年份/期刊/DOI/章节）。想在已入库文档中查找事实、数据或术语时优先于直接读文件（更省 token）。depth 双模式：quick（默认）=快速检索，混合召回直出、跳过精排与引文扩展，亚秒级响应，适合事实性查询；工具返回后立即作答，不展开背景与延伸分析；deep=深度检索，bge-reranker 精排 + 引文链 + 关联文献（适合领域调研与综述性问题）。query 的语言要和库内正文一致：英文库先把中文问句转写成英文术语串（BM25 对中文空转，只靠向量侧跨语言匹配会明显变差）；中文库直接用中文术语；写法为 3–12 个词，结构「材料/体系 + 方法/工艺 + 性质/表征」（如 \"graphene CVD copper single crystal nucleation suppression\"），不要用整句问句，年份/期刊/作者请放 filters，需要中文文献时用用户原话另发一条中文查询；引擎按原样检索，不会替你翻译；mode 可选 keyword/vector/hybrid（默认 hybrid）；filters 支持 authors/year/section/title/journal/kind 元数据预过滤（year 可用 \">=2020\" 形式）；其中 journal 目前只由 Zotero 迁移填充，kb_ingest 入库的文档该字段为 NULL，用它过滤通常零命中。查询范围由会话开始时的范围询问或 kb_scope 工具控制；返回的 scope/scope_note 指明当前范围。strict 可选（true=严格模式：答案仅基于本次结果，禁止库外知识/常识外延；默认继承 kb_scope 设置）。回答用户时必须标注来源：正文引用统一写 `[文献标题, 年份](https://doi.org/DOI)`（用来源字段里的 doi，保证能点开；标题超过 40 字截断加「…」，年份缺失写「年份未记录」）；无 DOI 时写纯文本 `（标题, 年份, 文件名）`。**不要**只写 `[n]` 或把 `[n]` 当链接文字。无命中时先检查是否已入库（kb_stats）。相同查询命中缓存，零重计算。",
    parameters: {
      query: { type: "string", required: true, description: "检索词：3–12 个术语，语言与库内正文一致（英文库用英文术语串，中文库用中文术语），结构「材料/体系 + 方法/工艺 + 性质/表征」（如 \"graphene CVD copper single crystal nucleation suppression\"）；限定条件放 filters；引擎按原样检索、不翻译。需要中文文献时用中文原话另发一条查询。" },
      depth: { type: "string", enum: ["quick", "deep"], description: "quick=快速检索（默认：无精排/引文链/关联文献，响应最快，适合查个信息）；deep=深度检索（精排+引文链+关联文献，适合领域调研与综述性问题）。默认继承 kb_scope 的会话 depth 设置。" },
      top_k: { type: "integer", description: "返回结果数（默认 quick 3 / deep 5，上限 10）。" },
      snippet: { type: "integer", description: "片段长度字符数（默认 quick 300 / deep 400）。" },
      mode: { type: "string", enum: ["keyword", "vector", "hybrid"], description: "检索模式（默认 hybrid）。" },
      rerank: { type: "boolean", description: "是否启用 bge-reranker-base 精排（默认 quick 关 / deep 开）。短术语查询想要更准时传 true，代价约 +0.5–1.5s。" },
      related: { type: "boolean", description: "true 时附带 related 关联文献列表（默认 quick 关 / deep 开，供补充建议引用）。" },
      strict: { type: "boolean", description: "严格模式：true 时答案仅基于本次检索结果，禁止补充库外知识/常识外延（默认继承 kb_scope 的 strict 设置）。" },
      kb_root: { type: "string", description: "知识库目录（默认：工作区下的 .kb）。" },
      probe: { type: "boolean", description: "true 时只做意图探针：快速召回 Top-5 的标题/作者/年份，不返回正文、不生成答案（约 0.3s）。用于“开放问题但用户没说要多深”时先看一眼库里有什么、再决定是否问用户；事实问题不要用它。" },
      filters: filterSchema,
    },
    output: { schema: { type: "json" }, render: withNotes("kb_search", renderSources), presentationMeta: sourcesMeta },
    presentCall: presentQueryCall,
    execute(args, exec) {
      const strict = args.strict === undefined ? stateOf(exec).strict : args.strict === true;
      const root = kbRootOf(args, exec);
      if (args.probe === true) {
        const probe = runEngine("search", {
          query: args.query,
          depth: "quick",
          top_k: args.top_k === undefined ? PROBE_TOP_K : args.top_k,
          snippet: 40,
          mode: args.mode,
          filters: args.filters,
          kb_root: root,
        }, exec).then(toProbe);
        return scopeWrapped(exec, probe, strict, root);
      }
      const call = runEngine("search", {
        query: args.query,
        depth: args.depth === undefined ? stateOf(exec).depth : args.depth,
        top_k: args.top_k,
        snippet: args.snippet,
        mode: args.mode,
        rerank: args.rerank,
        related: args.related,
        filters: args.filters,
        kb_root: root,
      }, exec);
```

</details>

**依据 2 · 源码核查**：[npm-package/kb_engine.py:3624-3675](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/kb_engine.py#L3624-L3675)

引擎选择检索并构造 RAG 响应

<details>
<summary>查看原文（52行）</summary>

```text
def cmd_search(req):
    t0 = time.time()
    query = (req.get("query") or "").strip()
    if not query:
        return {"ok": False, "error": "query is required"}
    depth = _depth_of(req, "quick")           # kb_search 是查信息入口：默认快速检索
    quick = depth == "quick"
    top_k = min(max(int(req.get("top_k") or (3 if quick else 5)), 1), 10)
    snippet_w = min(max(int(req.get("snippet") or (300 if quick else 400)), 100), 2000)
    filters = req.get("filters") or {}
    mode = req.get("mode") or "hybrid"
    use_cache = req.get("cache") is not False
    rerank_flag = _depth_flag(req, "rerank", depth, False, True)
    related_flag = _depth_flag(req, "related", depth, False, True)
    related_k = min(max(int(req.get("related_k") or 5), 1), 10)
    db = connect(req.get("kb_root") or ".kb")
    try:
        resp = _search_core(db, query, top_k, snippet_w, filters, mode, use_cache,
                            rerank_flag, related_flag, related_k)
        db.commit()
    finally:
        db.close()
    resp["ok"] = True
    resp["depth"] = depth
    resp["ms_total"] = round((time.time() - t0) * 1000)
    return resp


def cmd_rag(req):
    """Evidence assembly for the DSH kb_rag tool; generation is the model's job."""
    query = (req.get("query") or "").strip()
    if not query:
        return {"ok": False, "error": "query is required"}
    depth = _depth_of(req, "quick")           # #7 两段式：kb_rag 第一跳也先给 quick 直答
    quick = depth == "quick"
    top_k = min(max(int(req.get("top_k") or (2 if quick else 3)), 1), 10)
    snippet_w = 400 if quick else 600
    filters = req.get("filters") or {}
    rerank_flag = _depth_flag(req, "rerank", depth, False, True)
    related_flag = _depth_flag(req, "related", depth, False, True)
    related_k = min(max(int(req.get("related_k") or 5), 1), 10)
    db = connect(req.get("kb_root") or ".kb")
    try:
        resp = _search_core(db, query, top_k, snippet_w, filters, "hybrid", True,
                            rerank_flag, related_flag, related_k)
        db.commit()
    finally:
        db.close()
    resp["ok"] = True
    resp["depth"] = depth
    resp["evidence"] = resp.pop("results")
    if quick:
```

</details>

**依据 3 · 源码核查**：[npm-package/kb_engine.py:3750-3766](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/kb_engine.py#L3750-L3766)

证据保留引用信息

<details>
<summary>查看原文（17行）</summary>

```text
    for r in (resp.get("evidence") or resp.get("results") or [])[:limit]:
        if not isinstance(r, dict):
            continue
        out.append({"title": r.get("title") or r.get("file") or "(无标题)",
                    "doi": r.get("doi") or None,
                    "authors": r.get("authors") or None,
                    "year": r.get("year"),
                    "journal": r.get("journal") or None,
                    "section": r.get("section") or None,
                    "page": _answer_page(r.get("page")),
                    "snippet": (r.get("snippet") or "")[:400] or None,
                    "score": r.get("score"),
                    "zotero_key": r.get("zotero_key") or None,
                    "citations": r.get("citations") or []})
    return out


```

</details>

#### 缺口

- 真实片段命中与引文正确率
  **影响**：决定能否节省研究时间
  **进一步探讨**：在公开且已知答案的小语料做人工查找对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 入库和关闭时什么资料还留着？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

宿主需要子进程执行服务。入库工具将所选材料交给本地引擎形成资料库。关闭检索有明确的工具撤注册分支，完整退出要区分工具消失、后台进程与引擎索引，关闭工具并不清空资料库。

#### 证据与依据

**依据 1 · 源码核查**：[npm-package/lib/index.js:28-35](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/lib/index.js#L28-L35)

缺少工具执行服务即不注册

```text
function apply(ctx) {
  // inject 已声明 subprocess，正常情况下这里一定有值；保留兜底只为诊断注入被改坏的场景。
  const subprocess = ctx.get("subprocess");
  if (subprocess === undefined) {
    console.error("[kb-rag] subprocess service unavailable despite inject; tools not registered");
    return;
  }

```

**依据 2 · 源码核查**：[npm-package/lib/index.js:1827-1845](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/lib/index.js#L1827-L1845)

停用工具按范围撤注册

<details>
<summary>查看原文（19行）</summary>

```text
            st.enabled = true;
            if (needRepair) {
              disposeTools(function () { return true; });   // 先全撤，避免重复注册
              registerAllTools();
            }
            lines.push("kb-rag 已开启" + (needRepair ? "（工具已重新注册齐全，" + toolsRegistered() + "/10）"
                                                     : "（本来就是开着的）") + "。");
            break;
          }
          case "off":
            if (arg === "hard") {
              st.enabled = false;
              disposeTools(function () { return true; });
              lines.push("kb-rag 已**硬关闭**：10 个工具已从本进程所有会话撤销（/kb on 可恢复，无需重启）。");
            } else if (arg === "search") {
              st.enabled = true;
              disposeTools(function (n) { return SEARCH_TOOLS.indexOf(n) >= 0; });
              lines.push("kb-rag 已**半关闭**：kb_search / kb_rag 已从本进程所有会话撤掉，入库与统计仍可用（/kb on 恢复）。");
            } else {
```

</details>

**依据 3 · 源码核查**：[npm-package/lib/index.js:1487-1518](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/lib/index.js#L1487-L1518)

入库工具将用户选定材料交引擎

<details>
<summary>查看原文（32行）</summary>

```text
    name: "kb_ingest",
    description: "把本地文档（PDF/TXT/MD/DOCX）导入 DSH 知识库并建立索引（轻量 RAG 工作流的入库步骤）。支持单个文件或目录（递归扫描并只处理 PDF/TXT/MD/DOCX）；按章节切分并抽取元数据（标题/作者/年份/DOI）；同时用本地 bge-small 模型生成向量（数据持久化在工作区/.kb）。已入库且内容未变的文件自动跳过；同一内容（sha256 相同）在其他路径已入库时标记为 duplicate 跳过（增量）。paths 用工作区内的相对路径或绝对路径。**省略 paths 时入默认收件箱 <DSH_HOME>/kb-rag/inbox**（Windows 通常是 C:\\Users\\<你>\\.dsh\\kb-rag\\inbox）：交互式会话会先问一次（默认收件箱 / 当前工作区 / 先不入库），问不了（MCP、TUI、超时）就直接用默认收件箱；收件箱为空时明确报错并给出该路径，不会假装入库成功。入库后用 kb_search 检索、kb_rag 问答、kb_stats 看统计。重复调用安全。metadata_only=true 只刷新元数据（秒级，不重切块/不重嵌入，适合引擎升级后让老库的标题/作者/DOI 生效）；rebuild=true 原地重灌库内全部已入库文档（不会因传目录而重复入库）；大批量会自动转后台并返回 job_id，用 kb_status 轮询。",
    parameters: {
      // paths 与 rebuild 二选一：rebuild=true 时引擎按库内现有路径重灌，不需要 paths；
      // 都不传时走默认收件箱（先问一次，问不了用默认）。
      paths: { type: "array", items: { type: "string" }, description: "要入库的文件或目录路径列表。省略时入默认收件箱 <DSH_HOME>/kb-rag/inbox，交互式会话会先问一次；rebuild=true 时也不需要它。" },
      kb_root: { type: "string", description: "知识库目录（默认：工作区下的 .kb）。" },
      force: { type: "boolean", description: "true 时强制重新解析并重新编码向量（默认 false）。" },
      metadata_only: { type: "boolean", description: "true 时只刷新元数据（重抽标题/作者/年份/期刊/DOI，秒级；不重切块、不重嵌入；内容已变的文件不动）。" },
      rebuild: { type: "boolean", description: "true 时原地重灌库内全部已入库文档（路径取自库内，可省略 paths）。大批量会自动转后台并返回 job_id。" },
    },
    output: { schema: { type: "json" }, render: withNotes("kb_ingest", renderIngest), presentationMeta: ingestMeta },
    timeoutMs: 1800000,
    execute(args, exec) {
      const base = {
        kb_root: kbRootOf(args, exec),
        force: args.force === true,
        metadata_only: args.metadata_only === true,
        rebuild: args.rebuild === true,
        async_if_large: true,
      };
      if (args.rebuild === true || (Array.isArray(args.paths) && args.paths.length > 0)) {
        return runEngine("ingest", Object.assign({ paths: args.paths }, base), exec);
      }
      // 没给路径：先问一次再用默认收件箱（见 pickIngestPaths）。
      return pickIngestPaths(exec).then(function (pick) {
        if (pick.kind === "cancel") {
          throw new Error("用户选择先不入库：本轮未改动知识库。收件箱：" + defaultInboxDir());
        }
        const dir = pick.paths[0];
        if (countIngestible(dir, 1) === 0) {
          throw new Error("入库目录为空或不存在：" + dir
```

</details>

#### 缺口

- 后台活动及持久索引实际去向
  **影响**：影响隐私与磁盘成本
  **进一步探讨**：用独立测试库核对停用与已入库对象

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样采纳并保留可核证据？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议要从一组已获权文献反复查证的研究者先观察。相较逐篇翻页，它提供定向片段和引用信息，能减少找文本的切换。若公开样本的原文定位经常对不上或资料范围无法核对，停用工具并保留获准原文件，回到手工检索。

#### 证据与依据

**依据 1 · 源码核查**：[npm-package/lib/index.js:1527-1569](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/lib/index.js#L1527-L1569)

模型触发检索并返回片段

<details>
<summary>查看原文（43行）</summary>

```text
    name: "kb_search",
    description: "在知识库中做混合检索（关键词 BM25 + 向量余弦，RRF 融合，×章节权重），返回最相关片段及精确来源（文件/标题/作者/年份/期刊/DOI/章节）。想在已入库文档中查找事实、数据或术语时优先于直接读文件（更省 token）。depth 双模式：quick（默认）=快速检索，混合召回直出、跳过精排与引文扩展，亚秒级响应，适合事实性查询；工具返回后立即作答，不展开背景与延伸分析；deep=深度检索，bge-reranker 精排 + 引文链 + 关联文献（适合领域调研与综述性问题）。query 的语言要和库内正文一致：英文库先把中文问句转写成英文术语串（BM25 对中文空转，只靠向量侧跨语言匹配会明显变差）；中文库直接用中文术语；写法为 3–12 个词，结构「材料/体系 + 方法/工艺 + 性质/表征」（如 \"graphene CVD copper single crystal nucleation suppression\"），不要用整句问句，年份/期刊/作者请放 filters，需要中文文献时用用户原话另发一条中文查询；引擎按原样检索，不会替你翻译；mode 可选 keyword/vector/hybrid（默认 hybrid）；filters 支持 authors/year/section/title/journal/kind 元数据预过滤（year 可用 \">=2020\" 形式）；其中 journal 目前只由 Zotero 迁移填充，kb_ingest 入库的文档该字段为 NULL，用它过滤通常零命中。查询范围由会话开始时的范围询问或 kb_scope 工具控制；返回的 scope/scope_note 指明当前范围。strict 可选（true=严格模式：答案仅基于本次结果，禁止库外知识/常识外延；默认继承 kb_scope 设置）。回答用户时必须标注来源：正文引用统一写 `[文献标题, 年份](https://doi.org/DOI)`（用来源字段里的 doi，保证能点开；标题超过 40 字截断加「…」，年份缺失写「年份未记录」）；无 DOI 时写纯文本 `（标题, 年份, 文件名）`。**不要**只写 `[n]` 或把 `[n]` 当链接文字。无命中时先检查是否已入库（kb_stats）。相同查询命中缓存，零重计算。",
    parameters: {
      query: { type: "string", required: true, description: "检索词：3–12 个术语，语言与库内正文一致（英文库用英文术语串，中文库用中文术语），结构「材料/体系 + 方法/工艺 + 性质/表征」（如 \"graphene CVD copper single crystal nucleation suppression\"）；限定条件放 filters；引擎按原样检索、不翻译。需要中文文献时用中文原话另发一条查询。" },
      depth: { type: "string", enum: ["quick", "deep"], description: "quick=快速检索（默认：无精排/引文链/关联文献，响应最快，适合查个信息）；deep=深度检索（精排+引文链+关联文献，适合领域调研与综述性问题）。默认继承 kb_scope 的会话 depth 设置。" },
      top_k: { type: "integer", description: "返回结果数（默认 quick 3 / deep 5，上限 10）。" },
      snippet: { type: "integer", description: "片段长度字符数（默认 quick 300 / deep 400）。" },
      mode: { type: "string", enum: ["keyword", "vector", "hybrid"], description: "检索模式（默认 hybrid）。" },
      rerank: { type: "boolean", description: "是否启用 bge-reranker-base 精排（默认 quick 关 / deep 开）。短术语查询想要更准时传 true，代价约 +0.5–1.5s。" },
      related: { type: "boolean", description: "true 时附带 related 关联文献列表（默认 quick 关 / deep 开，供补充建议引用）。" },
      strict: { type: "boolean", description: "严格模式：true 时答案仅基于本次检索结果，禁止补充库外知识/常识外延（默认继承 kb_scope 的 strict 设置）。" },
      kb_root: { type: "string", description: "知识库目录（默认：工作区下的 .kb）。" },
      probe: { type: "boolean", description: "true 时只做意图探针：快速召回 Top-5 的标题/作者/年份，不返回正文、不生成答案（约 0.3s）。用于“开放问题但用户没说要多深”时先看一眼库里有什么、再决定是否问用户；事实问题不要用它。" },
      filters: filterSchema,
    },
    output: { schema: { type: "json" }, render: withNotes("kb_search", renderSources), presentationMeta: sourcesMeta },
    presentCall: presentQueryCall,
    execute(args, exec) {
      const strict = args.strict === undefined ? stateOf(exec).strict : args.strict === true;
      const root = kbRootOf(args, exec);
      if (args.probe === true) {
        const probe = runEngine("search", {
          query: args.query,
          depth: "quick",
          top_k: args.top_k === undefined ? PROBE_TOP_K : args.top_k,
          snippet: 40,
          mode: args.mode,
          filters: args.filters,
          kb_root: root,
        }, exec).then(toProbe);
        return scopeWrapped(exec, probe, strict, root);
      }
      const call = runEngine("search", {
        query: args.query,
        depth: args.depth === undefined ? stateOf(exec).depth : args.depth,
        top_k: args.top_k,
        snippet: args.snippet,
        mode: args.mode,
        rerank: args.rerank,
        related: args.related,
        filters: args.filters,
        kb_root: root,
      }, exec);
```

</details>

**依据 2 · 源码核查**：[npm-package/lib/index.js:1827-1845](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/lib/index.js#L1827-L1845)

停用工具按范围撤注册

<details>
<summary>查看原文（19行）</summary>

```text
            st.enabled = true;
            if (needRepair) {
              disposeTools(function () { return true; });   // 先全撤，避免重复注册
              registerAllTools();
            }
            lines.push("kb-rag 已开启" + (needRepair ? "（工具已重新注册齐全，" + toolsRegistered() + "/10）"
                                                     : "（本来就是开着的）") + "。");
            break;
          }
          case "off":
            if (arg === "hard") {
              st.enabled = false;
              disposeTools(function () { return true; });
              lines.push("kb-rag 已**硬关闭**：10 个工具已从本进程所有会话撤销（/kb on 可恢复，无需重启）。");
            } else if (arg === "search") {
              st.enabled = true;
              disposeTools(function (n) { return SEARCH_TOOLS.indexOf(n) >= 0; });
              lines.push("kb-rag 已**半关闭**：kb_search / kb_rag 已从本进程所有会话撤掉，入库与统计仍可用（/kb on 恢复）。");
            } else {
```

</details>

**依据 3 · 源码核查**：[npm-package/kb_engine.py:3750-3766](https://github.com/Breeze136/dsh-kb-rag/blob/2ce4679db93c52eaeb0b903f0c774c56f5ca0708/npm-package/kb_engine.py#L3750-L3766)

证据保留引用信息

<details>
<summary>查看原文（17行）</summary>

```text
    for r in (resp.get("evidence") or resp.get("results") or [])[:limit]:
        if not isinstance(r, dict):
            continue
        out.append({"title": r.get("title") or r.get("file") or "(无标题)",
                    "doi": r.get("doi") or None,
                    "authors": r.get("authors") or None,
                    "year": r.get("year"),
                    "journal": r.get("journal") or None,
                    "section": r.get("section") or None,
                    "page": _answer_page(r.get("page")),
                    "snippet": (r.get("snippet") or "")[:400] or None,
                    "score": r.get("score"),
                    "zotero_key": r.get("zotero_key") or None,
                    "citations": r.get("citations") or []})
    return out


```

</details>

#### 缺口

- 真实人工复核与索引维护开销
  **影响**：决定能否长期运行
  **进一步探讨**：对照多文档题的可核引用和排查人时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
