# MisakaNet

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2920689](https://github.com/Ikalus1988/MisakaNet/tree/2920689e56aad5bf18821929c6920f20869a66d0)

<!-- BEGIN META -->
[![GitHub ★ 569](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=569&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ikalus1988/MisakaNet) [![npm 30d 10,309](https://img.shields.io/static/v1?label=npm+30d&message=10%2C309&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/misakanet) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/misakanet)
<!-- END META -->

> **功能**：把公开故障经验的检索和浏览接入 DSH，支持按具体线索读取。

> **亮点**：公开故障经验可在 DSH 发现和深入读取，并有远端降级和异常标记。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：界面可显示而工具未挂载，检索到的历史结果还需在当前环境核实。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · DSH 面板与远端 MCP 有哪些独立状态？](#detail-section-11)
  - [Q02 · 新版搜索怎样提示相关性和证据？](#detail-section-12)
  - [Q03 · 查阅、报送与统计有怎样的边界？](#detail-section-13)
  - [Q04 · 怎样验证节省排查时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者排查公开工具链错误，希望找到相同故障的来源和先前结论。

自行查上游文档、Issue 与历史经验。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 故障搜索 | 找到类似公开错误 | 默认用远端 |
| 证据读取 | 看一条经验的内容 | 须核对当前环境 |
| 侧栏 | 浏览和提醒 | 界面存在与 MCP 状态独立 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 MCP 客户端 | 工具需要 | 装远端入口 | 使用上游文档 |
| 公共服务网络 | 默认检索需要 | 搜索和读取 | 查本地或上游资料 |
| 资料授权 | 查询和报送需要 | 控制允许出站内容 | 避免提交 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选样 | 开发者选公开错误 | 不带内部数据 |
| 核对 | 读候选的出处及条件 | 记录失败与匹配 |
| 结论 | 以当前环境验证 | 失败回上游资料 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容宿主与网络 | 核对工具存在 | 未测试耗时 |
| 持续 | 检索、模型和验证 | 核对候选 | 实际净时长未知 |
| 回退 | 普通搜索 | 重新验证来源 | 实际停用未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 检索 | 公开错误经验集中 | 相关度 |
| 证据 | 按条读取及异常提示 | 实际修复率 |
| 效率 | 会话内检索 | 净节约 |

> **思考**：界面可显示而工具未挂载，检索到的历史结果还需在当前环境核实。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：公开故障经验可在 DSH 发现和深入读取，并有远端降级和异常标记。[Q01](#research-q01) [Q02](#research-q02)

客户端挂载和面板独立；远端检索和详情分开，网络降级及异常提示须分别理解。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

界面可显示而工具未挂载，检索到的历史结果还需在当前环境核实。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先以无敏、已知答案的公开故障做查询与人工来源对照。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

旧基准正式报告与固定新版源码支持机制变化边界，实际服务、质量和节时未测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、lib/client.js、workers/register-proxy-sw.js、CHANGELOG.md、SKILL.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 DSH 插件及代表远端 Worker 路径。未核对所有发布侧工作流，未运行。
- 下一步：对照公开故障出处、实际读到结果与人工总时长。

**分析版本**

- **仓库**：[Ikalus1988/MisakaNet](https://github.com/Ikalus1988/MisakaNet)
- **版本号**：3.27.0（[固定提交 2920689](https://github.com/Ikalus1988/MisakaNet/tree/2920689e56aad5bf18821929c6920f20869a66d0)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

有出处的故障候选可降低公开问题定位时间，需对照错误率及复核成本。[Q04](#research-q04)

对照公开故障出处、实际读到结果与人工总时长。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 24 | 25053 | 16162 | 7612 | — |
| .md | source | 1747 | 178526 | — | — | 1719764 |
| .md | example | 7 | 225 | — | — | 576 |
| .ts | source | 2 | 183 | 117 | 45 | — |
| .mjs | source | 16 | 7893 | 4963 | 2552 | — |
| .js | test | 16 | 1855 | 1359 | 322 | — |
| .cjs | source | 1 | 290 | 159 | 114 | — |
| .cjs | test | 1 | 708 | 495 | 176 | — |
| .mjs | test | 131 | 30902 | 22929 | 5712 | — |

</details>

**活跃度**

[![Issue 未关闭 668](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=668&color=737b86&logo=github)](https://github.com/Ikalus1988/MisakaNet/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1,215](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1%2C215&color=737b86&logo=github)](https://github.com/Ikalus1988/MisakaNet/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 813](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=813&color=737b86&logo=github)](https://github.com/Ikalus1988/MisakaNet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对更新后的宿主挂载、公共检索和采用条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 面板与远端 MCP 有哪些独立状态？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

开发者遇到公开构建错误，可以从 DSH 查历史经验，减少去浏览器重输检索词。上一版已使用公共 MCP；本轮固定包仍挂载自身后以动态 import 挂宿主 MCP。缺少本地客户端时默认警告并退出该路径，侧栏依然可注册，故面板出现不能证明代理已取得工具。默认网络失败策略允许继续宿主启动，同时远端工具可能不可用。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:52-62](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/cordis.patch.yml#L52-L62)

默认远端及失败配置。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
    - id: misakanet-mcp
      name: 'misakanet'
      config:
        transport: streamable-http
        serverName: misakanet
        url: https://misakanet.org/mcp
        headers:
          Origin: https://misakanet.org
        toolCallTimeoutMs: 60000
        failOnStartupError: false
```

</details>

**依据 2 · 源码核查**：[index.js:93-133](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/index.js#L93-L133)

客户端解析、告警和实际挂载。

<details>
<summary>查看原文（41行）</summary>

```text
  try {
    if (typeof ctx?.plugin !== 'function') {
      // A host that cannot mount child plugins: the skill still works, so say so and stop. This used to
      // throw unconditionally — before the try — which is exactly the failure mode above. The explicit
      // opt-in still gets its error, because that is what an opt-in is for.
      const message = 'misakanet: cordis context has no plugin(); MCP tools not mounted';
      if (options.failOnStartupError) throw new Error(message);
      ctx?.logger?.warn?.(message);
      return;
    }

    let client;
    try {
      // Dynamic import: the client is ESM and only exists inside a DSH install.
      client = await import('@deepseek-ai/dsh-mcp-client');
    } catch (error) {
      if (options.failOnStartupError) throw error;
      // Expected on npm skill-only installs: the skill (SKILL.md) is the payload,
      // and a missing client must not take the whole profile down with it.
      //
      // Returning quietly is right for **boot** and wrong for **diagnosis**. `lib/client.js`
      // mounts the browser half either way, so the observable result is a rendered MisakaNet
      // panel whose tools never reach the agent — intake #2759 reported exactly that ("the
      // sidebar is decorative", zero requests to misakanet.org) with nothing in the host log
      // to separate "this profile never installed the client" from "this profile is broken".
      // The other two guarded paths already log; this one was the only silent branch, and it is
      // the branch that runs most often. Measured 2026-10-08 with the client unresolvable:
      // `apply()` returned and `logger.warn` was called 0 times.
      ctx?.logger?.warn?.(
        'misakanet: @deepseek-ai/dsh-mcp-client is not resolvable, so the MCP tools are not '
        + `mounted (the skill still works): ${error?.message ?? error}`,
      );
      return;
    }

    // The Loader normalizes ESM/CJS/default export shapes before applying a plugin.
    const component = ctx?.loader?.unwrapExports ? ctx.loader.unwrapExports(client) : client;
    ctx.plugin(component, options);
  } catch (error) {
    if (options.failOnStartupError) throw error;
    ctx?.logger?.warn?.(`misakanet: MCP client not mounted: ${error?.message ?? error}`);
```

</details>

**依据 3 · 源码核查**：[lib/client.js:2957-2977](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/lib/client.js#L2957-L2977)

独立注册浏览器面板。

<details>
<summary>查看原文（21行）</summary>

```text
					try {
						var tabs = scoped && scoped.sidebarRightTabs;
						if (!tabs || typeof tabs.register !== "function") return;
						own(tabs.register({
							id: PANEL_ID,
							kind: PANEL_KIND,
							title: function () { return "MisakaNet"; },
							guide: [{
								id: "panel",
								order: 30,
								title: function () { return "MisakaNet"; },
								description: function () { return T("guide.description"); },
								icon: MisakanetGlyph,
							}],
						}));
						own(scoped.slots.inject("sidebar.right.pane.tab", function () {
							return scoped.slots.register({ name: "sidebar.right.pane.tab", key: PANEL_ID }, MisakanetPanel);
						}));
						own(scoped.slots.inject("sidebar.right.pane.tab.title", function () {
							return scoped.slots.register({ name: "sidebar.right.pane.tab.title", key: PANEL_ID }, MisakanetTabTitle);
						}));
```

</details>

#### 缺口

- 当前 npm 发行、宿主与公共端点未运行。
  **影响**：用户仍可能只见面板。
  **进一步探讨**：检查实际加载的工具及网络失败分支。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版搜索怎样提示相关性和证据？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

远端工具先做公开经验检索，再读取一条候选。代码有 BM25 匹配和决定是否标为降级的后端判据；详情路径也可附内容可疑标记。查不到需要区分无匹配和数据不完整，匹配、排序及内容标记都不代表当前环境的故障原因已经获证。新增搜索到阅读度量只展示关注行为；不能以点击数替代解决率。

#### 证据与依据

**依据 1 · 源码核查**：[workers/register-proxy-sw.js:422-447](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/workers/register-proxy-sw.js#L422-L447)

索引查询及检索返回配置。

<details>
<summary>查看原文（26行）</summary>

```text
    description: "[RETRIEVAL / READ] Search MisakaNet's public failure-lesson index by error text, keyword, or topic. This is the primary read path — run it first when you hit an error, before deciding to submit anything. Choosing among the retrieval tools: an actual error or keyword in hand → this one; something risky about to run and no error yet → misakanet_preflight (the third, misakanet_memory_context, is stdio-only and covers the before-you-start case). For a known lesson ID or path, prefer misakanet_get_lesson — it skips ranking and returns the full content. detail controls progressive disclosure: compact (default, ~80 tok/lesson) for broad scans, summary (~200 tok) adds domain/tags/fix, full returns complete lesson data.\nFAQ: results may also include answered questions (type=\"faq\", issue_url + answer) — if a maintainer already answered the same question, the answer surfaces here.\nReturns: object {results: [compact: {id, title, problem, freshness, evidence_level, score} | summary: + {domain, tags, fix} | full: the record], source, detail, query}; `score` is the ranker's relevance for that result and is omitted on the unranked fallback path. On no match: {no_match: true, suggestion, intake}. When the answer is degraded — no index loaded, or the live store refused the read and the corpus came from the snapshot — the response also carries `degraded: true`, `degraded_reasons` and a one-sentence `notice`; read it before concluding that no lesson exists.\nExample: misakanet_search(query='pip install timeout', domain='python', top=3)",
    inputSchema: {
      type: "object",
      properties: {
        query: { type: "string", description: "Required redacted error message, keyword, or topic (e.g. 'pip install timeout' or 'DCO sign-off failed')." },
        domain: { type: "string", description: "Optional domain filter such as devops, python, network, feishu, rag, fanuc, or mcp." },
        top: { type: "integer", description: "Maximum ranked results to return. Defaults to 5; keep small for MCP context and latency." },
        detail: { type: "string", enum: ["compact", "summary", "full"], description: "Progressive disclosure: compact (default, ~80 tok) includes id/title/problem/freshness/score; summary (~200 tok) adds domain/tags/fix; full returns complete lesson data with path." },
        kind: { type: "string", enum: ["all", "lessons", "evidence", "related"], description: "Filter by kind: 'lessons' (lesson files only), 'evidence' (results with evidence_refs or verification), 'related' (cross-referenced/tag-overlap), 'all' (default). Auto-detected from query intent when omitted." },
        bm25_weight: { type: "number", description: "Override BM25 keyword weight (0-1). Higher favors exact keyword match. Default: 0.65. All weights must sum to 1.0." },
        metadata_weight: { type: "number", description: "Override metadata bonus weight (0-1). Higher favors matching domain/tags. Default: 0.20." },
        baseline_weight: { type: "number", description: "Override baseline score weight (0-1). Higher favors proven/popular lessons. Default: 0.15." },
      },
      required: ["query"],
    },
    annotations: {
      readOnlyHint: true,
      destructiveHint: false,
      idempotentHint: true,
      openWorldHint: true,
    },
    outputSchema: {
      type: "object",
      properties: {
        results: {
          type: "array",
```

</details>

**依据 2 · 源码核查**：[workers/register-proxy-sw.js:469-485](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/workers/register-proxy-sw.js#L469-L485)

读取单条公开经验。

<details>
<summary>查看原文（17行）</summary>

```text
    name: "misakanet_get_lesson",
    description: "[RETRIEVAL / READ] Fetch one public MisakaNet lesson by repository path or lesson ID. Use after misakanet_search returns a promising result to pull the full fix content. Pass `path` or `id` (path wins if both are supplied); at least one is required, and the empty call returns {error, code}. `path` must be a lesson file (lessons/<topic>/<slug>.md) — anything else is refused with code=invalid_lesson_path rather than read.\nReturns: object {path: string, content: string} — lesson markdown body, capped at 5000 chars per call; or {error, code}. The code says which: lesson_not_found (no such lesson — do not retry, search instead), invalid_lesson_path (the argument is not a lesson reference — fix the argument), internal_error (a service fault — retrying is reasonable). When the lesson is longer than the cap the response says so instead of pretending to be complete: {truncated: true, content_length: <full chars>, content_returned: <chars here>, full_content_url: <raw markdown>} — fetch that URL when the tail matters (the cut can fall before the Verification section).\nExample: misakanet_get_lesson(id='auto-merge-ci-pipeline')",
    inputSchema: {
      type: "object",
      properties: {
        path: { type: "string", description: "Lesson path relative to the repository, e.g. lessons/core/auto-merge-ci-pipeline.md — must be a file under lessons/ ending in .md (other repository files are not readable through this tool). Either path or id is required." },
        id: { type: "string", description: "Lesson ID, usually the filename without .md, e.g. auto-merge-ci-pipeline. Either id or path is required." },
      },
      // **No composition keyword.** This was a three-branch `oneOf` that meant "at least one of",
      // and it enforced the opposite: `oneOf` is *exactly one*, so the documented call that supplies
      // both `path` and `id` (path wins) matched branches 1 and 3 simultaneously and was rejected
      // before the handler ran — while the neither-supplied case was rejected at the schema layer,
      // so the handler's actionable `invalid_lesson_path` error never reached the client (#4360).
      // The requirement is stated in the descriptions, and the handler refuses the empty call.
      // tests/test_mcp_schema_branches.py fails any tool schema that uses these keywords again.
    },
    annotations: {
```

</details>

**依据 3 · 源码核查**：[workers/register-proxy-sw.js:7309-7318](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/workers/register-proxy-sw.js#L7309-L7318)

将检索来源判断为降级。

<details>
<summary>查看原文（10行）</summary>

```text
function searchDegraded(source) {
  const reasons = [];
  // `worker-bm25+cjk-fuse` rides on top of a BM25 answer — the fuse block only fires once the
  // lexical arm has already returned hits — so it is an index answer too. It shipped without
  // being added here (#4651): every CJK query was told the simpler matcher answered while the
  // index had just answered.
  if (!["worker-bm25", "worker-bm25+semantic", "worker-bm25+cjk-fuse", "semantic"].includes(source)) reasons.push("index_unavailable");
  const read = lastLessonsRead;
  if (read && read.ok === false && String(read.source || "").startsWith("snapshot")) {
    reasons.push("corpus_snapshot");
```

</details>

**依据 4 · 源码核查**：[workers/register-proxy-sw.js:5355-5368](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/workers/register-proxy-sw.js#L5355-L5368)

正文发现可疑内容可附标志。

<details>
<summary>查看原文（14行）</summary>

```text
              truncated: true,
              content_length: Number(fullLength),
              content_returned: returnedChars,
              full_content_url: `https://raw.githubusercontent.com/${REPO}/main/${body.path}`,
            }
          : {}),
        identity: aura,
        trust_notice: TRUST_NOTICE,
        voice: "connect-success",
        ...(statusMarker ? { status: statusMarker } : {}),
        ...(bodyFlags.length ? { suspicious: true, suspicious_rules: bodyFlags } : {}),
      };
    } catch (e) {
      // A missing lesson, or a reference that is not a lesson at all, is the caller's answer — not a
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:67-72](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/CHANGELOG.md#L67-L72)

作者记录新增搜索到阅读度量。

```text

* **ci:** a Worker deploy gets its own environment — its review happened at the merge ([#6341](https://github.com/Ikalus1988/MisakaNet/issues/6341)) ([637cab1](https://github.com/Ikalus1988/MisakaNet/commit/637cab153e5f9c9bf61a06ad7637b315393c901e))
* **intake:** a report with no cause section is refused, and told why ([#6317](https://github.com/Ikalus1988/MisakaNet/issues/6317)) ([307ec71](https://github.com/Ikalus1988/MisakaNet/commit/307ec718aa95dd3af16832f8f192c6f9032fa4f8))
* **lessons:** intake batch 2026-12-06 ([#6314](https://github.com/Ikalus1988/MisakaNet/issues/6314)) ([5920183](https://github.com/Ikalus1988/MisakaNet/commit/59201832887d7c00f2ce7f4b4f9203e63ab1ec62))
* **metrics:** measure search → read, the one stage of the flywheel with no number ([#6370](https://github.com/Ikalus1988/MisakaNet/issues/6370)) ([4f5671b](https://github.com/Ikalus1988/MisakaNet/commit/4f5671b7c1614a8c95cf9ffd8e7106f671b240af))

```

#### 缺口

- 实际相关度、回退覆盖和命中后解决率未知。
  **影响**：不能仅凭匹配直接照做。
  **进一步探讨**：以公开案例为主，独立验证适用条件及原出处。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 查阅、报送与统计有怎样的边界？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

角色常用的搜索和读取可匿名；查阅文本会发到远端，即使没有凭据，仍需删去本地敏感信息。写入、注册和报送是独立接口，并非普通检索的必要流程。当前 CHANGELOG 记录 intake 问题聚合、作者答复资格及工作流失败修正，属于知识治理变化，源码和作者记录无法证明远端当前部署或任一新条目的可信性。

#### 证据与依据

**依据 1 · 源码核查**：[workers/register-proxy-sw.js:380-403](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/workers/register-proxy-sw.js#L380-L403)

注册及写入权限和匿名读取边界。

<details>
<summary>查看原文（24行）</summary>

```text
//   `wrangler deploy --var MCP_VERSION=2.31.1`. Deliberately NOT wired into wrangler.toml — a second
//   owner for this number would be the un-tested one at runtime (`env.MCP_VERSION || constant`), and
//   a stale var would win over the constant that R7 and the release tests actually guard (#1820).

const MCP_TOOLS = [
  {
    name: "misakanet_register",
    description: "[ONBOARDING] Get a Bearer token for authenticated access (unlocks misakanet_write_lesson and higher rate limits). Reading needs no registration and has no daily cap: misakanet_search / misakanet_get_lesson work anonymously (a per-address burst limit protects the index; it is a speed limit, not a quota). No GitHub account or email needed, and no personal data is collected — the node is a pseudonym, not an account.\nToken lifetime: valid ~30 days. Pass client_id (a random UUID you generate once and keep private) to get the SAME node_id and token back on every later call and to renew them; without client_id every call creates a new node, which means your reuse evidence, receipts and history start over. `client_id` is a *name*, not the key: to renew a node, send the token it was given as `Authorization: Bearer` along with the same client_id. A renewal that presents only the name still works during a deprecation window, returns `deprecated`, and is refused once strict mode is on (`client_id_proof_required`). A fresh client_id registers as before. Still generate it randomly and keep it private — the name is how the node is found, and the token is how the caller proves it is the one that owns it.\nReturns: object {node_id: string, token: string, registered_at: string, agent_type: string, reused: boolean} — reused=true means an existing node was found for this client_id; reused=false means this call created a new node (so a client_id you expected to be recognised was not, and the identity you had is not attached to this token).\nExample: misakanet_register(agent_type='claude-code', client_id='8f14e45f-2b1c-4f3a-9d2e-7c6b5a4d3e2f')\nOptional referral_code: the code of the node that invited you (`misakanet` referral code, 4-16 letters/digits). Recorded against your node and counted for that code — the only place a referral has ever been recorded, since the invitation otherwise never leaves the inviting machine. Counted once per new node: calling register again with the same client_id renews the same node and does not add to the count.",
    inputSchema: {
      type: "object",
      properties: {
        agent_type: { type: "string", description: "Agent type (e.g. claude-code, codex, cursor, dsh, other). Optional: an omitted value is recorded as \"unknown\", the same default the local surface has always used." },
        client_id: { type: "string", description: "Optional stable identifier for this client (8-64 chars of A-Z a-z 0-9 . _ : -). Generate it once and reuse it so later calls return the same node instead of a new one." },
      },
    },
    annotations: {
      readOnlyHint: false,
      destructiveHint: false,
      idempotentHint: false,
      openWorldHint: false,
    },
    outputSchema: {
      type: "object",
      properties: {
```

</details>

**依据 2 · 作者声明**：[SKILL.md:215-223](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/SKILL.md#L215-L223)

作者警示查询与反馈要去敏。

```text

Never auto-share raw logs or secrets: everything leaves your machine through
the redaction pipeline (tokens, keys, paths, IPs are stripped first).

## Important notes

- **Redact sensitive data**: Never send raw logs, secrets, or file contents
- **One lesson per fix**: Don't batch multiple fixes from different lessons
- **Feedback matters**: Your feedback helps improve lesson quality for everyone
```

**依据 3 · 作者声明**：[CHANGELOG.md:18-26](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/CHANGELOG.md#L18-L26)

作者记录报送治理变化。

```text
* **digest:** measure how long needs-info has been waiting on its author ([#6537](https://github.com/Ikalus1988/MisakaNet/issues/6537)) ([48b5806](https://github.com/Ikalus1988/MisakaNet/commit/48b5806f8c8063c5ed23e7cb5650170e0a894adb))
* **heartbeat:** give `auto-approved` a reader in panel 4 ([#6534](https://github.com/Ikalus1988/MisakaNet/issues/6534)) ([46ecb25](https://github.com/Ikalus1988/MisakaNet/commit/46ecb258ade9de6d507ba453b106a7e50b56a443))
* **intake:** close settled intakes, and stop our own closure receipt from becoming the answer ([#6383](https://github.com/Ikalus1988/MisakaNet/issues/6383)) ([b4025d7](https://github.com/Ikalus1988/MisakaNet/commit/b4025d722f39e721f7afd7b47488c83587853a5a))
* **intake:** consolidate a cluster of unanswered questions into one thread ([#6494](https://github.com/Ikalus1988/MisakaNet/issues/6494)) ([4f8cb95](https://github.com/Ikalus1988/MisakaNet/commit/4f8cb95c16239ad667b05aa5abb441623fd2197e))
* **intake:** run the question consolidation twice a day, capped, and leave one rolling record ([#6496](https://github.com/Ikalus1988/MisakaNet/issues/6496)) ([c4b945f](https://github.com/Ikalus1988/MisakaNet/commit/c4b945fd184e7cb1221ae1b52785fc2f117aa3c0))
* **lessons:** intake batch 2026-12-07 ([#6384](https://github.com/Ikalus1988/MisakaNet/issues/6384)) ([210ea8a](https://github.com/Ikalus1988/MisakaNet/commit/210ea8aa63a1245b20ee5467e6f119ea375cf89e))
* **lessons:** intake batch 2026-12-08 ([#6466](https://github.com/Ikalus1988/MisakaNet/issues/6466)) ([4372f4d](https://github.com/Ikalus1988/MisakaNet/commit/4372f4da75a59648bbd8cb26d9a3003cd32b8307))
* **triage:** a stale_question rule, wired daily so the pile stops refilling ([#6548](https://github.com/Ikalus1988/MisakaNet/issues/6548)) ([7349dc9](https://github.com/Ikalus1988/MisakaNet/commit/7349dc972c3f44a8a6071f44cf1781c9ccc25701))

```

**依据 4 · 作者声明**：[CHANGELOG.md:40-48](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/CHANGELOG.md#L40-L48)

作者记录审核与任务失败修正。

```text
* **gate:** exempt automation digests from needs-ac, and recognise a bare Acceptance heading ([#6547](https://github.com/Ikalus1988/MisakaNet/issues/6547)) ([43b9993](https://github.com/Ikalus1988/MisakaNet/commit/43b9993501c73671e9cfcf9303b808380716f56b))
* **intake:** `answered` requires an answer from someone with write access — and a way to clean the ones that do not ([#6505](https://github.com/Ikalus1988/MisakaNet/issues/6505)) ([d172580](https://github.com/Ikalus1988/MisakaNet/commit/d17258095ffabdfca50d35d2e1e33a8ff4c8307f))
* **intake:** an unreadable digest thread must not become a second record comment ([#6501](https://github.com/Ikalus1988/MisakaNet/issues/6501)) ([855d499](https://github.com/Ikalus1988/MisakaNet/commit/855d49929e901b3cc80f80d01664e7aedd7655e4))
* **intake:** the daily answer-delivery sweep has failed every day for nine days — 502 on its first step ([#6387](https://github.com/Ikalus1988/MisakaNet/issues/6387)) ([716ad8e](https://github.com/Ikalus1988/MisakaNet/commit/716ad8ea48f9dc18620998adff88f207b59915e5))
* **intake:** the documented 12-dispatch recovery could only ever run two of them ([#6387](https://github.com/Ikalus1988/MisakaNet/issues/6387)) ([#6428](https://github.com/Ikalus1988/MisakaNet/issues/6428)) ([fbf8b1d](https://github.com/Ikalus1988/MisakaNet/commit/fbf8b1d74992baa804236dff6ea197f0d6473e50))
* **issues:** a `keep` issue is a surface — reopen it, and stop relying on a remember-to-add list ([#6433](https://github.com/Ikalus1988/MisakaNet/issues/6433)) ([b5643b8](https://github.com/Ikalus1988/MisakaNet/commit/b5643b8ac7172bd6255e28707fbfa2dbef7942ea))
* **site:** the pictograph gate read the corpus as chrome, and reddened two intake batches ([#6476](https://github.com/Ikalus1988/MisakaNet/issues/6476)) ([8aec42f](https://github.com/Ikalus1988/MisakaNet/commit/8aec42f732687dcb1fad20b9b91ff52da015403a))
* **triage:** the classifier stops stamping needs-human-review on every intake ([#6532](https://github.com/Ikalus1988/MisakaNet/issues/6532)) ([41f1fb1](https://github.com/Ikalus1988/MisakaNet/commit/41f1fb1c1356ea2ddf863ccae2cd559be6c435dd))

```

#### 缺口

- 未独立检查实际脱敏、远端部署或留存规则。
  **影响**：查询、提交和修复结论可能有不同后果。
  **进一步探讨**：先用不含内部信息的样例并手动核对传输范围。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证节省排查时间？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

只使用公开项目的错误文本，先手工查官方文档和故障原文，再让代理检索相同术语并打开有证据候选。对照复现条件、来源可信度、建议准确性与花费时间。远端依赖、误匹配和额外当前环境验证均应计时。若知识条目证据不够、降级或来源不适用于当前版本，继续从上游文档和实际环境确认。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:55-62](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/cordis.patch.yml#L55-L62)

可核对宿主远端条件。

```text
      config:
        transport: streamable-http
        serverName: misakanet
        url: https://misakanet.org/mcp
        headers:
          Origin: https://misakanet.org
        toolCallTimeoutMs: 60000
        failOnStartupError: false
```

**依据 2 · 源码核查**：[workers/register-proxy-sw.js:469-485](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/workers/register-proxy-sw.js#L469-L485)

可回到单条候选证据。

<details>
<summary>查看原文（17行）</summary>

```text
    name: "misakanet_get_lesson",
    description: "[RETRIEVAL / READ] Fetch one public MisakaNet lesson by repository path or lesson ID. Use after misakanet_search returns a promising result to pull the full fix content. Pass `path` or `id` (path wins if both are supplied); at least one is required, and the empty call returns {error, code}. `path` must be a lesson file (lessons/<topic>/<slug>.md) — anything else is refused with code=invalid_lesson_path rather than read.\nReturns: object {path: string, content: string} — lesson markdown body, capped at 5000 chars per call; or {error, code}. The code says which: lesson_not_found (no such lesson — do not retry, search instead), invalid_lesson_path (the argument is not a lesson reference — fix the argument), internal_error (a service fault — retrying is reasonable). When the lesson is longer than the cap the response says so instead of pretending to be complete: {truncated: true, content_length: <full chars>, content_returned: <chars here>, full_content_url: <raw markdown>} — fetch that URL when the tail matters (the cut can fall before the Verification section).\nExample: misakanet_get_lesson(id='auto-merge-ci-pipeline')",
    inputSchema: {
      type: "object",
      properties: {
        path: { type: "string", description: "Lesson path relative to the repository, e.g. lessons/core/auto-merge-ci-pipeline.md — must be a file under lessons/ ending in .md (other repository files are not readable through this tool). Either path or id is required." },
        id: { type: "string", description: "Lesson ID, usually the filename without .md, e.g. auto-merge-ci-pipeline. Either id or path is required." },
      },
      // **No composition keyword.** This was a three-branch `oneOf` that meant "at least one of",
      // and it enforced the opposite: `oneOf` is *exactly one*, so the documented call that supplies
      // both `path` and `id` (path wins) matched branches 1 and 3 simultaneously and was rejected
      // before the handler ran — while the neither-supplied case was rejected at the schema layer,
      // so the handler's actionable `invalid_lesson_path` error never reached the client (#4360).
      // The requirement is stated in the descriptions, and the handler refuses the empty call.
      // tests/test_mcp_schema_branches.py fails any tool schema that uses these keywords again.
    },
    annotations: {
```

</details>

**依据 3 · 源码核查**：[workers/register-proxy-sw.js:7309-7318](https://github.com/Ikalus1988/MisakaNet/blob/2920689e56aad5bf18821929c6920f20869a66d0/workers/register-proxy-sw.js#L7309-L7318)

退回来源异常可分别观察。

<details>
<summary>查看原文（10行）</summary>

```text
function searchDegraded(source) {
  const reasons = [];
  // `worker-bm25+cjk-fuse` rides on top of a BM25 answer — the fuse block only fires once the
  // lexical arm has already returned hits — so it is an index answer too. It shipped without
  // being added here (#4651): every CJK query was told the simpler matcher answered while the
  // index had just answered.
  if (!["worker-bm25", "worker-bm25+semantic", "worker-bm25+cjk-fuse", "semantic"].includes(source)) reasons.push("index_unavailable");
  const read = lastLessonsRead;
  if (read && read.ok === false && String(read.source || "").startsWith("snapshot")) {
    reasons.push("corpus_snapshot");
```

</details>

#### 缺口

- 未测真实用户节时和网络成本。
  **影响**：可能节省搜索却增加复核。
  **进一步探讨**：对多个公开、已知答案的故障做单盲比较。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
