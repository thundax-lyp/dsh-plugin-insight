# dsh-deja

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[14ea5c5](https://github.com/vshulcz/deja-vu/tree/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh)

<!-- BEGIN META -->
[![GitHub ★ 1,768](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C768&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/vshulcz/deja-vu) [![npm 30d 9,375](https://img.shields.io/static/v1?label=npm+30d&message=9%2C375&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deja) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deja)
<!-- END META -->

> **功能**：为 DSH 提供本机历史正文搜索、跨编码助手会话检索和可选自动回忆。

> **亮点**：[Q01](#research-q01) 在宿主内提供本机跨助手查询，同时保留限定 DSH 的手工正文搜索。[Q02](#research-q02) 两种分发汇合到同一宿主入口，CLI 兼容逻辑和日常人工查询分开。[Q03](#research-q03) 缓存与压缩前后调度使回忆机制可以针对具体会话跟踪。

> **主要限制**：[Q01](#research-q01) 索引命中可能无法打开，访问控制和可见范围取决于宿主。[Q03](#research-q03) 自动模式会将本机历史交给模型并记入缓存。查询成功与内容适用性需要分别验证。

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
  - [Q01 · 同一个本机历史库为何产生不同搜索范围？](#detail-section-11)
  - [Q02 · 安装形式如何合流，实际运行的是哪个二进制？](#detail-section-12)
  - [Q03 · 自动上下文何时入模、失败和缓存如何表现？](#detail-section-13)
  - [Q04 · 哪种试用能验证收益且容易退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者迁移编码助手或在多个本机会话复用已有排障信息，但只记得错误、文件或几句正文，无法凭会话标题知道原始出处。

原生标题搜索仍能快速打开已知会话；不同助手的日志可手工检索。最近成功研究已观察到两种检索范围和同步提示，本次新增结构化 CLI hook、缓存、压缩和工具生命周期边界。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 手工正文搜索 | 查找 DSH 会话内的错误、名称与词句 | 查询接入索引的本机会话，打开仍经宿主 |
| 跨助手历史工具 | 依据发起会话工作区查询历史 | 需本地 deja、注册状态和对应索引 |
| 自动回忆及恢复 | 将历史摘要、工具结果和压缩恢复片段接入模型 | 本地数据可能进入模型及缓存，已有 CLI 接线单独生效 |
| 用户命令 | 主动查阅项目或查询历史 | 已有 CLI 命令时抑制重复登记 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| deja 可执行程序及本机索引 | 查询需要 | 阅读已接入历史并搜索 | 报不可用或无结果，回原会话 |
| DSH Web connection 与 webServer | 正文侧栏需要 | 注册宿主查询路由 | 手工使用原生会话查看 |
| DSH 工具、命令、提示上下文 | 按模式使用 | 注册工具与生命周期回忆 | 相关功能缺失，手工查询与之独立 |
| 明确的个人会话范围 | 试用所需 | 约束索引和结果访问 | 暂停开启扩展 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 检查 | 用户检查独立会话、实际二进制及已有 CLI 接线 | 仅包含计划使用的非敏感历史 |
| 查询 | 从侧栏正文检索已知词并打开记录 | 命中确属预期会话且可回查原文 |
| 退出 | 关闭扩展，核对是否还存在 CLI 接线及本地缓存 | 恢复原生会话列表或日志路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 二进制、索引占本机磁盘 | 确认范围及两套接线 | 耗时、空间和引导成本未知 |
| 持续 | 本地检索进程；自动模式可能增加模型上下文 | 回查历史来源和版本，留意提示延迟 | 未测索引规模、运行延迟和模型费用 |
| 恢复与退出 | 本机历史状态及缓存可能保留 | 核对失败原因、停用后检查仍生效的 CLI 接线 | 未测完整清理与恢复时间 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 找回正文 | 有搜索限制、片段和打开会话 | 索引覆盖与真实会话成功率 |
| 跨助手回查 | 工具使用当前工作目录调用本机历史库 | 历史与本次代码的因果关联 |
| 自动上下文 | 记录启动、提示缓存和工具回执 | 判断准确度、权限、实际送模内容 |

> **思考**：[Q01](#research-q01) 索引命中可能无法打开，访问控制和可见范围取决于宿主。[Q03](#research-q03) 自动模式会将本机历史交给模型并记入缓存。查询成功与内容适用性需要分别验证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在宿主内提供本机跨助手查询，同时保留限定 DSH 的手工正文搜索。[Q02](#research-q02) 两种分发汇合到同一宿主入口，CLI 兼容逻辑和日常人工查询分开。[Q03](#research-q03) 缓存与压缩前后调度使回忆机制可以针对具体会话跟踪。

异步查询的取消、错误分类、响应裁限和 UI 去过期响应构成可复用链。结构化钩子在旧程序上兼容回退，自动回忆仍占用同步进程且会写入基于会话的本地缓存。临时文件替换保证读者不见部分文件，不能证明跨进程更新不相互覆盖。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 索引命中可能无法打开，访问控制和可见范围取决于宿主。[Q03](#research-q03) 自动模式会将本机历史交给模型并记入缓存。查询成功与内容适用性需要分别验证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先试本机 DSH 手动搜索，限制为非敏感合成记录，并检查没有已有 CLI 自动接线持续注入。原始会话打不开、命中项目不明或权限不明确就退回原生标题搜索和手工日志。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源代码、主机接线和本机运行程序的桥接入口。没有验证宿主鉴权、索引覆盖、模型输入结果或任务增益。

- 已检查：作者 README、包清单、源码路径 extensions/dsh/package.json、extensions/dsh/README.md、extensions/dsh/cordis.patch.yml、package.json、extensions/dsh/index.js、cmd/deja/hook_ext.go、extensions/dsh/search.js、extensions/dsh/client.js、extensions/dsh/lib.js 及固定范围 inventory；组件：extensions/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包及同仓根清单和本地运行程序的 hook 外层入口；使用正式快照中 31f7328bba06c2cb30b5163be859a4530ffb5d3e 的内嵌旧源码与报告核对变更。
- 下一步：源码核查。未执行目标程序、测试、安装或实际会话，未验证平台包产物、索引脱敏覆盖及部署访问控制。

**分析版本**

- **仓库**：[vshulcz/deja-vu](https://github.com/vshulcz/deja-vu)
- **版本号**：0.25.5（[固定提交 14ea5c5](https://github.com/vshulcz/deja-vu/tree/14ea5c5a16cf15aec31998c65093f9538e97bbe0)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对同一错误但不同代码版本的旧会话明确显示来源和版本，或能减少沿用过期排障建议。通过同任务对照可检验，若错误下降不明显或核对时间抵消收益则不支持。

源码核查。未执行目标程序、测试、安装或实际会话，未验证平台包产物、索引脱敏覆盖及部署访问控制。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 2561 | 2057 | 372 | — |
| .md | source | 5 | 665 | — | — | 6721 |
| .js | test | 9 | 2223 | 1868 | 210 | — |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/vshulcz/deja-vu/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 165](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=165&color=737b86&logo=github)](https://github.com/vshulcz/deja-vu/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 172](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=172&color=737b86&logo=github)](https://github.com/vshulcz/deja-vu/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：迁移到 DSH 的开发者如何准确找到历史，哪些条件决定先手工查阅还是允许旧上下文进入模型？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一个本机历史库为何产生不同搜索范围？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

迁移到 DSH 的开发者若记得某个错误或文件名，却记不得此前用哪个助手处理过，可让模型工具按查询词回查 déjà vu 本机索引。宿主传入发起会话的工作目录，先用已结构化的 tool hook，得到正文或错误；旧二进制走旧 recall 参数。固定 Go 侧把工具参数传给 recall 并裁限页长。工作目录用于项目排序，JS 工具入口没有强制固定为 DSH；因此这一入口可利用接入索引的其他客户端记录。

用户手工侧栏则要求只查 deepseek 来源，JS 执行器不用 shell，标准化响应时再次丢弃非 deepseek 行。命中上限 20，摘要最多三条，读取时是请求当前本机索引。UI 延迟发起输入查询、销毁旧请求并防止旧查询结果覆写当前状态。按命中调用 uiWorkspace 打开会话，索引落后或会话被归档后仍可能出现结果而打不开。它在原生标题搜索之外增加正文命中，保留原生快捷键。路由绑定在 DSH 的 connection／webServer，组件自身主要检查参数、取消和输出限制，登录与会话可见性需要在实际宿主核对。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh/index.js:198-210](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L198-L210)

查询在会话目录执行，并明确两套协议及错误降级。

<details>
<summary>查看原文（13行）</summary>

```text
    async execute(args, exec) {
      // The page the MCP recall tool serves, framed and budgeted by deja. It
      // puts the project of its working directory first, so it runs in the
      // calling session's workspace rather than wherever dsh was launched.
      const cwd = sessionCwd(exec && exec.agent);
      const req = { tool: "deja_recall", query: String((args && args.query) || ""), cwd };
      if (args && args.limit !== undefined) req.limit = args.limit;
      if (args && args.offset !== undefined) req.offset = args.offset;
      const ext = await runExtAsync("tool", req, cwd);
      if (ext !== null) return ext.ok ? (ext.output || NOTHING) : (ext.error || NOTHING);
      const call = recallArgv(args);
      const out = await runAsync(call, undefined, cwd);
      return answer(out || (INSTALLED ? recallSilence(call) : ""));
```

</details>

**依据 2 · 源码核查**：[cmd/deja/hook_ext.go:348-376](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/cmd/deja/hook_ext.go#L348-L376)

Go 工具侧限定分页并调用本地 recall。

<details>
<summary>查看原文（29行）</summary>

```text
	case "deja_recall", "recall":
		q := strings.TrimSpace(arg)
		if q == "" {
			return hookengine.ExtResponse{Ok: false, Kind: "error", Error: "recall: what to recall? deja recall <words>"}
		}
		limit := req.Limit
		if limit <= 0 {
			limit = 5
		} else if limit > 20 {
			limit = 20
		}
		offset := max(0, min(1_000_000_000, req.Offset))
		flags := []string{"--limit", strconv.Itoa(limit)}
		if offset > 0 {
			flags = append(flags, "--offset", strconv.Itoa(offset))
		}
		if req.Project != "" {
			flags = append(flags, "--project", req.Project)
		}
		args := hookengine.BuildQueryArgs("", flags, q)
		var buf bytes.Buffer
		if err := runRecall(dir, args, &buf); err != nil {
			return hookengine.ExtResponse{Ok: false, Kind: "error", Error: err.Error()}
		}
		output := strings.TrimSpace(buf.String())
		if host == "dsh" || req.Neutralize {
			output = hookengine.NeutralizeHostTemplates(output)
		}
		return hookengine.ExtResponse{Ok: true, Kind: "success", Output: output}
```

</details>

**依据 3 · 源码核查**：[extensions/dsh/search.js:17-35](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/search.js#L17-L35)

限定 deepseek 来源、有时间与输出边界的进程调用。

<details>
<summary>查看原文（19行）</summary>

```text
export function searchArgv(query) {
  return ["search", "--harness", "deepseek", "--json", "--limit", String(SEARCH_LIMIT), "--", query];
}

// A callback seam lets tests exercise the actual process options without
// starting a shell, touching an index, or reading anybody's session history.
export function createSearchExecutor(execute = execFile) {
  return (binary, args, signal) => new Promise((resolve, reject) => {
    try {
      execute(binary, args, {
        shell: false,
        windowsHide: true,
        encoding: "utf8",
        timeout: SEARCH_TIMEOUT,
        maxBuffer: SEARCH_MAX_BUFFER,
        ...(signal ? { signal } : {}),
      }, (error, stdout) => {
        if (error) reject(error);
        else resolve(String(stdout || ""));
```

</details>

**依据 4 · 源码核查**：[extensions/dsh/search.js:46-75](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/search.js#L46-L75)

重复校验来源、规范会话 ID、裁限命中与摘要数量。

<details>
<summary>查看原文（30行）</summary>

```text
export function normalizeSearchResult(payload) {
  // Older deja releases emitted a bare array for exact matches.
  const rows = Array.isArray(payload) ? payload : payload?.hits;
  // Go encodes a nil hit slice as null when there are no matches.
  if (!Array.isArray(rows) && !(rows === null && payload && !Array.isArray(payload))) {
    throw new Error("invalid search envelope");
  }
  const hits = [];
  for (const row of rows || []) {
    const session = row?.session;
    if (session?.harness !== "deepseek" || !text(session.id)) continue;
    const bare = session.id.replace(/^session-/, "");
    if (!bare) continue;
    hits.push({
      sessionId: `session-${bare}`,
      title: text(session.title),
      project: text(session.project),
      updated: text(session.updated),
      snippets: Array.isArray(row.snippets) ? row.snippets.filter((s) => typeof s === "string").slice(0, 3) : [],
      count: number(row.count),
      score: number(row.score),
    });
  }
  const total = Array.isArray(payload) ? rows.length : Math.max(0, number(payload.total));
  return {
    hits: hits.slice(0, SEARCH_LIMIT),
    hasMore: payload.capped === true || total > (rows || []).length || hits.length > SEARCH_LIMIT,
    total,
    tier: text(payload.tier),
  };
```

</details>

**依据 5 · 源码核查**：[extensions/dsh/search.js:104-124](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/search.js#L104-L124)

探测只验证路由，正式调用分类缺失和错误。

<details>
<summary>查看原文（21行）</summary>

```text
    // The probe answers before any deja work: the browser only needs to know
    // whether this route exists and which plugin serves it.
    if (url.searchParams.has("probe")) {
      return json({ ok: true, plugin: "dsh-deja", version: VERSION });
    }
    if (!query) return json({ hits: [], hasMore: false, total: 0, tier: "" });
    if (query.length > 500) return failure(400, "query_too_long", "Search queries must be at most 500 characters.");
    const cancelled = () => failure(499, "cancelled", "Deja search was cancelled.");
    if (request.signal?.aborted) return cancelled();
    if (!binary) return failure(503, "unavailable", "Deja is not installed or could not be found.");
    let stdout;
    try {
      stdout = await run(binary, searchArgv(query), request.signal);
    } catch (error) {
      return request.signal?.aborted ? cancelled() : executionFailure(error);
    }
    if (request.signal?.aborted) return cancelled();
    try {
      return json(normalizeSearchResult(JSON.parse(stdout)));
    } catch {
      return failure(502, "invalid_output", "Deja returned invalid search data. Update Deja and try again.");
```

</details>

**依据 6 · 源码核查**：[extensions/dsh/search.js:129-142](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/search.js#L129-L142)

路由是通过 DSH 自身服务挂载。

<details>
<summary>查看原文（14行）</summary>

```text
// Match notesRoute: DSH's API mount supplies its Host/Origin and login fence.
// Cordis owns route disposal; duplicate/older/headless hosts may stand down.
export function installSearchRoute(ctx, binary, options) {
  if (typeof ctx?.inject !== "function") return;
  try {
    ctx.inject(["connection", "webServer"], (c) => {
      try {
        c.connection.fetch.register({
          path: SEARCH_PATH,
          methods: ["GET"],
          requestBody: "buffered",
          fetch: createSearchHandler(binary, options),
        });
      } catch {}
```

</details>

**依据 7 · 源码核查**：[extensions/dsh/client.js:880-915](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/client.js#L880-L915)

取消过期查询、区分出错和无结果、支持按命中打开。

<details>
<summary>查看原文（36行）</summary>

```text
    function Results({ query, open }) {
      const [result, setResult] = React.useState({ query: "", status: "idle", hits: [] });
      const [openError, setOpenError] = React.useState("");
      React.useEffect(() => {
        setOpenError("");
        if (!query.trim()) { setResult({ query, status: "idle", hits: [] }); return undefined; }
        const controller = new AbortController();
        let alive = true;
        setResult({ query, status: "loading", hits: [] });
        const timer = setTimeout(() => {
          searchHistory(query, controller.signal).then(
            (body) => { if (alive) setResult({ ...body, query, status: "ready" }); },
            (error) => { if (alive) setResult({ query, status: "error", hits: [], message: error.message }); },
          );
        }, 250);
        return () => { alive = false; clearTimeout(timer); controller.abort(); };
      }, [query]);
      // Do not show the old query's hits while the next effect is being committed.
      const current = result.query === query ? result : { status: "loading", hits: [] };
      return h("section", { "aria-label": "Deja search results", className: "deja-results" },
        h("div", { className: "deja-search-label" }, "Deja · DSH conversations"),
        current.status === "idle" ? h("p", { role: "status" }, "Enter a keyword to search conversation text.") : null,
        current.status === "loading" ? h("p", { role: "status" }, "Searching Deja…") : null,
        current.status === "error" ? h("p", { role: "alert" }, current.message) : null,
        current.status === "ready" && current.hits.length === 0 ? h("p", { role: "status" }, "No matching conversations.") : null,
        openError ? h("p", { role: "alert" }, openError) : null,
        h("ul", null, ...current.hits.map((hit) => h("li", { key: hit.sessionId },
          h("button", { type: "button", className: "deja-hit", onClick: async () => {
            try { setOpenError(""); await open(hit.sessionId); }
            catch { setOpenError("This conversation could not be opened. It may have been archived or removed from DSH."); }
          } },
            h("strong", null, hit.title || hit.sessionId),
            ...(hit.snippets || []).map((snippet, i) => h("span", { key: i }, snippet)),
          ),
        ))),
        current.hasMore ? h("p", { role: "status" }, "Showing the first 20 matches. Narrow your query for more precise results.") : null,
```

</details>

**依据 8 · 源码核查**：[extensions/dsh/client.js:954-979](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/client.js#L954-L979)

正文和标题搜索交互分开，实际打开经工作区接口。

<details>
<summary>查看原文（26行）</summary>

```text
      // Mod+Shift+K is Deja's own gesture: it opens the sidebar search and
      // switches that expansion to Deja full-text mode. DSH's native Mod+K
      // (session.search) keeps its title search. The magnifier click is the
      // way back to the title search for a Deja-owned opening.
      ctx.inject(["shortcuts", "uiSession", "sessions", "conversation"], (c) => {
        // Registration failures must be loud: silently swallowing them is
        // exactly how a rejected default once left both shortcuts dead on
        // every platform. The host isolates a throwing apply, so rethrow.
        c.effect(() => installFind(c, prefs), "dsh-deja: find in conversation");
      });
      ctx.inject(["uiWorkspace"], (c) => {
        let portal;
        try { portal = require("react-dom").createPortal; } catch { return; }
        if (typeof portal !== "function") return;
        c.slots.inject("shell.overlay", () => c.slots.register({
          name: "shell.overlay", id: "deja-search", order: 950,
        }, () => h(Sidebar, { prefs, portal, route, open: (id) => c.uiWorkspace.openSession(id) })));
      });
      // The direct binding is Mod+Shift+K — `primary` in the defaults below,
      // the registry's logical modifier (Cmd on macOS, Ctrl elsewhere), the
      // same convention dsh-shortcuts uses. It only fires when both switches
      // are on, and claims the sidebar search it opens. An unproven route is
      // a pass: the key stays DSH's until the probe confirms the search this
      // shortcut opens can actually answer.
      const takeoverEnabled = () => route.getSnapshot() === "present"
        && prefs.getSnapshot().sidebar && prefs.getSnapshot().opensDeja;
```

</details>

#### 缺口

- 未实测索引覆盖、原文打开率和宿主多账号的会话隔离
  **影响**：不能承诺跨助手历史完整或所有索引命中均可见
  **进一步探讨**：仅在本机单用户的两个合成会话以正文词和标题词对照，另用隔离宿主核验鉴权

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 安装形式如何合流，实际运行的是哪个二进制？

**研究主题**：依赖、兼容与流程、工程质量与复用、效果与总成本

#### 完整回答

npm 子包和仓库根清单均名为 dsh-deja。根清单的两类入口和 Cordis 补丁直接落回 extensions/dsh，因而裸 Git 安装是同一组件的另一安装形式。发布清单依赖 @vshulcz/deja-vu 的兼容版本范围，源码固定提交不等于用户当前实际运行的 Go 二进制。

本版导入时先解析 DEJA_BIN 环境配置，再看 PATH、常用路径与平台依赖，最后保留程序名交给操作系统查找。路径类覆盖先检查可执行文件，纯名称覆盖可直接交给操作系统；插件未对每个候选执行版本探测，存在包装失败和组件版本不一致的验证负担。hook-ext 有结构化结果时使用它；旧命令不支持且返回特定退出状态时可记住并改用旧命令。已有 CLI 安装通过 DSH_HOME 下文件存在性分别抑制命令／工具和自动钩子，人工查询独立登记。若文件仍在但对应宿主配置没有生效，可出现功能被抑制，须查看实际加载状态，不能仅以存在文件断定安装成功。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-14](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/package.json#L2-L14)

根安装形式共用同一个包名和实际插件入口。

<details>
<summary>查看原文（13行）</summary>

```text
  "name": "dsh-deja",
  "version": "0.25.5",
  "private": true,
  "description": "Repository-root manifest for the DeepSeek Harness plugin that lives in extensions/dsh — the same package published to npm as dsh-deja. It re-exports the subdirectory so the plugin installs from a bare git URL or from github:vshulcz/deja-vu#path:extensions/dsh; the npm package is the shorter path. The repository itself is the Go project behind the deja binary.",
  "type": "module",
  "main": "./extensions/dsh/index.js",
  "exports": {
    ".": "./extensions/dsh/index.js",
    "./client": "./extensions/dsh/client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "extensions/dsh",
```

</details>

**依据 2 · 源码核查**：[package.json:54-67](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/package.json#L54-L67)

根目录使用子包补丁路径，并引用二进制的 npm 分发包。

<details>
<summary>查看原文（14行）</summary>

```text
  "engines": {
    "node": ">=18",
    "dsh": ">=0.2.0-rc.2"
  },
  "dsh": {
    "bundle": {
      "patch": "./extensions/dsh/cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    }
  },
  "dependencies": {
    "@vshulcz/deja-vu": "^0.25.5"
```

</details>

**依据 3 · 源码核查**：[extensions/dsh/package.json:59-82](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/package.json#L59-L82)

子包宿主和 Node 要求、挂载声明与二进制版本范围。

<details>
<summary>查看原文（24行）</summary>

```text
  "engines": {
    "node": ">=18",
    "dsh": ">=0.2.0-rc.2"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    },
    "compatibility": {
      "dsh": ">=0.2.0-rc.2",
      "dshReleases": {
        "0.1.1-rc.2": "compatible",
        "0.2.0-rc.2": "compatible",
        "0.2.1-rc.5": "compatible",
        "0.2.2-rc.1": "compatible"
      }
    }
  },
  "dependencies": {
    "@vshulcz/deja-vu": "^0.25.5"
  },
```

</details>

**依据 4 · 源码核查**：[extensions/dsh/index.js:17-27](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L17-L27)

工具 peer 缺失时跳过模型工具；启动选择运行程序。

<details>
<summary>查看原文（11行）</summary>

```text
// The tool registry lives in the host. A plugin that throws on a missing peer
// takes the whole profile down with it, so this degrades: without dsh-tools the
// command and automatic recall still work, only the model-facing tools are
// skipped.
let defineTool = null;
try {
  ({ defineTool } = await import("@deepseek-ai/dsh-tools"));
} catch {}

const DEJA = resolveDeja();
const promptCache = createSessionStore("dsh-pkg-cache", { dejaBin: DEJA });
```

</details>

**依据 5 · 源码核查**：[extensions/dsh/lib.js:457-491](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/lib.js#L457-L491)

运行程序的覆盖、PATH、已知位置、平台包及末级查找。

<details>
<summary>查看原文（35行）</summary>

```text
export function resolveDeja(setting, opts = {}) {
  const env = opts.env ?? process.env;
  const home = opts.home ?? homedir();
  const platform = opts.platform ?? process.platform;
  const arch = opts.arch ?? process.arch;
  const exists = opts.exists ?? isExecutableFile;
  const bundledResolve = opts.bundledResolve ?? ((pkg) => require.resolve(pkg));
  const exe = platform === "win32" ? "deja.exe" : "deja";
  const explicit = typeof setting === "string" ? setting.trim() : "";
  const envBin = typeof env?.DEJA_BIN === "string" ? env.DEJA_BIN.trim() : "";

  for (const candidate of [explicit, envBin]) {
    if (!candidate) continue;
    if (candidate.includes("/") || candidate.includes("\\")) {
      if (exists(candidate, platform)) return candidate;
      continue;
    }
    return candidate;
  }

  const fromPath = findOnPath(env, platform, exists);
  if (fromPath) return fromPath;

  for (const candidate of wellKnown(home, platform, env)) {
    if (exists(candidate, platform)) return candidate;
  }

  const goPlatform = platform === "win32" ? "windows" : platform;
  const goArch = arch === "x64" ? "amd64" : arch;
  try {
    const bundled = bundledResolve(`@vshulcz/deja-vu-${goPlatform}-${goArch}/bin/${exe}`);
    if (bundled && exists(bundled, platform)) return bundled;
  } catch {}

  return exe;
```

</details>

**依据 6 · 源码核查**：[extensions/dsh/index.js:68-99](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L68-L99)

旧二进制探测和结构化回复的兼容分支。

<details>
<summary>查看原文（32行）</summary>

```text
function isLegacyHookExtUnsupported(err) {
  return hookExt !== true && err != null && (err.status === 2 || err.code === 2);
}

function runExt(op, payload, cwd, timeoutMs = HOOK_TIMEOUT_MS) {
  if (hookExt === false) return null;
  const body = JSON.stringify(payload || {});
  try {
    const out = execFileSync(DEJA, ["hook-ext", "--host", "dsh", "--op", op], {
      windowsHide: true,
      cwd,
      encoding: "utf8",
      timeout: timeoutMs,
      maxBuffer: 8 * 1024 * 1024,
      input: body,
      stdio: ["pipe", "pipe", "ignore"],
    });
    const parsed = parseHookExtEnvelope(out);
    if (parsed !== null) {
      hookExt = true;
      return parsed;
    }
    if (hookExt !== true) hookExt = false;
    return null;
  } catch (err) {
    const parsed = parseHookExtEnvelope(err && err.stdout);
    if (parsed !== null) {
      hookExt = true;
      return parsed;
    }
    if (isLegacyHookExtUnsupported(err)) hookExt = false;
    return null;
```

</details>

**依据 7 · 源码核查**：[extensions/dsh/index.js:839-867](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L839-L867)

按 CLI 配置文件存在性和加载开关控制注册。

<details>
<summary>查看原文（29行）</summary>

```text
function cliPluginDir() {
  const home = process.env.DSH_HOME || join(homedir(), ".dsh");
  return join(home, "plugins", "deja");
}

function installedByCLI(file) {
  try {
    return existsSync(join(cliPluginDir(), file));
  } catch {
    return false;
  }
}

function apply(ctx, config) {
  const adds = contributions(
    { command: installedByCLI("command.js"), auto: installedByCLI("auto.js") },
    config,
  );
  const board = noteBoard();
  // User-initiated search remains available when automatic recall is disabled.
  installSearchRoute(ctx, DEJA);
  if (adds.tools) tools(ctx);
  if (adds.command) command(ctx, board);
  if (adds.recall) {
    autoDigest(ctx, board);
    autoRecall(ctx, board);
    notesRoute(ctx, board);
    toolNotes(ctx);
    sessionEnds(ctx);
```

</details>

**依据 8 · 源码核查**：[extensions/dsh/lib.js:113-129](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/lib.js#L113-L129)

已有命令屏蔽模型工具，已有自动接线单独屏蔽自动回忆。

<details>
<summary>查看原文（17行）</summary>

```text
// contributions says what this package adds, given what `deja install` already
// wrote into DSH_HOME and what the profile turned off. The rule is the same
// everywhere: fill the gaps, never repeat the installer.
//
// command.js and the mcp-deja profile row are written by the same install, so
// the command file standing there means the model can already reach deja —
// registering these tools would list every answer twice. auto.js is separate:
// only `deja install dsh-auto` writes it, so a profile can take the command
// from the installer and still want recall from here.
export function contributions(wiring, config) {
  const wired = wiring || {};
  const settings = config || {};
  return {
    tools: !wired.command,
    command: !wired.command,
    recall: settings.autoRecall !== false && !wired.auto,
  };
```

</details>

#### 缺口

- 未对系统 PATH、平台包与历史 CLI 残留组合做宿主实测
  **影响**：无法确认采用的实际二进制、两套接线同时存在时的开关覆盖
  **进一步探讨**：用隔离 DSH_HOME 记录真实二进制版本和生效 profile，逐一检查路由、工具与钩子

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 自动上下文何时入模、失败和缓存如何表现？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

自动链注册时，启动摘要在打开步骤读取项目内容，随后停止发送启动摘要。常规回忆按最后一条人类输入、项目目录和会话标识查找，压缩后可重问同一输入，结果进入 systemPrompt.context。组件走本机 hook-ext 结构化响应时把备注和正文分开，旧二进制回到原先的参数形态。条款拒绝、异常或无结果可能看起来都是空白。单次同步进程上限由旧稿中记载的 20 秒收紧为代码常量 3 秒，冷调用及兼容回退仍可能在提示组装时阻塞，工具调用另有异步路径。提示文本关闭宿主插值并替换成对花括号，减少历史模板破坏对话的风险，但不能证明回忆内容准确或适合下一次模型调用。

新版缓存依据目录和会话键写入本机 JSON，包括用户问题和实际召回文本，和只是本地全文检索有不同数据边界。缓存使用有上限的会话集合并临时文件替换，非 Windows 尝试限制权限；读取后更新和改名不构成跨进程事务。压缩时尽可能先刷新会话，再串行调用捕获，模型下一步等待捕获，既让恢复材料更可能存在，也增加冷路径等待。通过工具后置回执产生的上下文只在接受分支追加，编辑字段、命令和错误正文可作为本地 hook 输入，并可能影响模型下一步。这个版本不宜把本机查询或索引脱敏声明等同于模型侧无历史数据。使用受控项目验证实际注入的内容、缓存留存和延迟。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh/index.js:29-46](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L29-L46)

缓存以目录与会话区分；同步与异步预算不同。

<details>
<summary>查看原文（18行）</summary>

```text
function dshScope(cwd, sid) {
  return (cwd || "") + "\0" + (sid || "default");
}

const HOOK_TIMEOUT_MS = 3000;
const TOOL_TIMEOUT_MS = 20000;
let hookExt = null;

function parseHookExtEnvelope(raw) {
  const text = String(raw || "").trim();
  if (!text) return null;
  try {
    const parsed = JSON.parse(text);
    if (parsed && typeof parsed === "object" && !Array.isArray(parsed) && typeof parsed.ok === "boolean") {
      return parsed;
    }
  } catch {}
  return null;
```

</details>

**依据 2 · 源码核查**：[extensions/dsh/index.js:408-448](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L408-L448)

启动摘要在打开步骤内复用缓存。

<details>
<summary>查看原文（41行）</summary>

```text
function autoDigest(ctx, board) {
  guarded(() =>
    ctx.systemPrompt.context({
      name: "deja:project",
      order: 110,
      interpolate: false,
      text: (assembly) => {
        const agent = assembly && assembly.agent;
        if (!agent) return "";
        const sid = sessionId(agent);
        const scope = sid ? dshScope(sessionCwd(agent), sid) : "";
        if (pastOpeningStep(agent.session)) {
          if (scope) {
            const snap = promptCache.read(scope);
            if (!Object.hasOwn(snap.session, "digest") || snap.session.digest !== "") {
              promptCache.write(scope, snap.epoch, (s) => {
                s.digest = "";
              });
            }
          }
          return "";
        }
        if (scope) {
          const snap = promptCache.read(scope);
          if (Object.hasOwn(snap.session, "digest")) return snap.session.digest;
        }
        const text = inert(askHook(
          "context",
          ["hook-context", "--plain"],
          ["hook-context"],
          JSON.stringify({ session_id: sid, cwd: sessionCwd(agent), source: "startup", deja_once: true, harness: "deepseek" }),
          sid,
          board,
        ));
        if (scope) {
          const snap = promptCache.read(scope);
          promptCache.write(scope, snap.epoch, (s) => {
            s.digest = text;
          });
        }
        return text;
```

</details>

**依据 3 · 源码核查**：[extensions/dsh/index.js:498-515](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L498-L515)

结构化回忆及备注分开，异常和旧协议回退。

<details>
<summary>查看原文（18行）</summary>

```text
function askHook(op, plain, json, payload, sid, board) {
  const wantNotes = board.hasReader();
  let reqObj = {};
  try {
    reqObj = JSON.parse(payload);
  } catch {}
  if (reqObj.deja_once) reqObj.once = true;
  const ext = runExt(op, { ...reqObj, plain: !wantNotes }, reqObj.cwd, HOOK_TIMEOUT_MS);
  if (ext !== null) {
    if (!ext.ok) return "";
    if (wantNotes && ext.note) board.push(sid, ext.note);
    return ext.context || "";
  }
  if (!wantNotes) return run(plain, payload);
  const reply = splitHookReply(run(json, payload));
  board.push(sid, reply.notes);
  return reply.context;
}
```

</details>

**依据 4 · 源码核查**：[cmd/deja/hook_ext.go:61-82](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/cmd/deja/hook_ext.go#L61-L82)

Go 侧按 hook 操作分发。

<details>
<summary>查看原文（22行）</summary>

```text
	var resp hookengine.ExtResponse
	switch op {
	case "context":
		resp = runHookExtContext(dir, host, req, raw)
	case "prompt":
		resp = runHookExtPrompt(dir, host, req, raw)
	case "tool-before":
		resp = runHookExtToolBefore(dir, host, req, raw)
	case "tool-after":
		resp = runHookExtToolAfter(dir, host, req, raw)
	case "precompact":
		resp = runHookExtPrecompact(dir, host, req, raw)
	case "session-end":
		payload := buildHookExtPayload(raw, req, nil)
		runHookSessionEnd(dir, bytes.NewReader(payload))
		resp = hookengine.ExtResponse{Ok: true}
	case "tool":
		resp = runHookExtTool(dir, host, req)
	case "remember":
		resp = runHookExtRemember(dir, req)
	case "slash":
		resp = runHookExtSlash(dir, req)
```

</details>

**依据 5 · 源码核查**：[cmd/deja/hook_ext.go:222-233](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/cmd/deja/hook_ext.go#L222-L233)

Go 提示 hook 将请求交给既有召回模式并组装回应。

<details>
<summary>查看原文（12行）</summary>

```text
func runHookExtPrompt(dir, host string, req hookengine.ExtRequest, raw []byte) hookengine.ExtResponse {
	restore := saveHookOutputFlags()
	defer restore()
	if req.Silent {
		strictHookOutput = true
	}

	var buf bytes.Buffer
	payload := buildHookExtPayload(raw, req, nil)
	_ = runHookPromptMode(dir, bytes.NewReader(payload), &buf, req.Plain)
	return finalizeExtHookReply(host, req, buf.String())
}
```

</details>

**依据 6 · 源码核查**：[extensions/dsh/index.js:521-568](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L521-L568)

以问题、目录和会话决定回忆；写回缓存并送入系统上下文。

<details>
<summary>查看原文（48行）</summary>

```text
  guarded(() =>
    ctx.systemPrompt.context({
      name: "deja:recall",
      order: 120,
      interpolate: false,
      text: (assembly) => {
        const agent = assembly && assembly.agent;
        if (!agent) return "";
        const prompt = lastHumanText(agent);
        if (!prompt) return "";
        const cwd = sessionCwd(agent);
        const sid = sessionId(agent);
        const scope = dshScope(cwd, sid);
        const snap = promptCache.read(scope);
        const rec = snap.session.recalled;
        let asked = typeof rec.__asked__ === "string" ? rec.__asked__ : "";
        let askedIn = typeof rec.__cwd__ === "string" ? rec.__cwd__ : "";
        let askedBy = typeof rec.__sid__ === "string" ? rec.__sid__ : "";
        let recalled = typeof rec.__recalled__ === "string" ? rec.__recalled__ : "";
        const afterCompaction = compacted.delete(sid) || Boolean(rec.__compacted__);
        // The same question asked in another workspace is a different question,
        // and so is one asked again after its session compacted: deja then
        // answers with the recovery packet, which only a prompt naming the
        // session gets back.
        if (prompt !== asked || cwd !== askedIn || sid !== askedBy || afterCompaction) {
          asked = prompt;
          askedIn = cwd;
          askedBy = sid;
          recalled = inert(askHook(
            "prompt",
            ["hook-prompt", "--plain"],
            ["hook-prompt"],
            JSON.stringify({ prompt, cwd, session_id: sid, harness: "deepseek" }),
            sid,
            board,
          ));
          promptCache.write(scope, snap.epoch, (s) => {
            s.recalled.__asked__ = asked;
            s.recalled.__cwd__ = askedIn;
            s.recalled.__sid__ = askedBy;
            s.recalled.__recalled__ = recalled;
            delete s.recalled.__compacted__;
          });
        }
        // Silence is the common case: this speaks only when the history answers.
        return recalled;
      },
    }),
```

</details>

**依据 7 · 源码核查**：[extensions/dsh/lib.js:103-110](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/lib.js#L103-L110)

历史模板字符的防御性中和。

```text
// know, which ends the turn before the model is called. Past sessions quote
// templates, and that very error, so one recall carrying {{cwd}} broke every
// turn after it (#5421). `interpolate: false` tells dsh 0.2.1-alpha.2 and later
// to leave the text alone; older hosts ignore it, and a listener on
// system-prompt/assemble may drop it, so the braces are split as well:
// { {cwd} } still reads as braces and holds no {{ to resolve.
export function inert(text) {
  return String(text || "").replace(/\{(?=\{)/g, "{ ").replace(/\}(?=\})/g, "} ");
```

**依据 8 · 源码核查**：[extensions/dsh/lib.js:252-263](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/lib.js#L252-L263)

缓存位置由本地环境决定。

<details>
<summary>查看原文（12行）</summary>

```text
export function promptCachePath(name, dejaBin = "") {
  const override = process.env.DEJA_PROMPT_CACHE_FILE;
  if (override) return override;
  if (isTempDejaBin(dejaBin)) {
    return join(dirname(dejaBin), ".deja-cache", name + ".json");
  }
  const xdg = process.env.XDG_CACHE_HOME;
  if (xdg && isAbsolute(xdg)) return join(xdg, "deja-vu", name + ".json");
  const base = process.platform === "win32"
    ? (process.env.LOCALAPPDATA || join(homedir(), "AppData", "Local"))
    : join(homedir(), ".cache");
  return join(base, "deja-vu", name + ".json");
```

</details>

**依据 9 · 源码核查**：[extensions/dsh/lib.js:304-335](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/lib.js#L304-L335)

缓存裁限、权限与文件替换。

<details>
<summary>查看原文（32行）</summary>

```text
function writePromptCacheFile(file, data, keepKey, maxSessions) {
  try {
    const entries = Object.entries(data.sessions);
    if (entries.length > maxSessions) {
      entries.sort((a, b) => ((b[1] && b[1].updatedAt) || 0) - ((a[1] && a[1].updatedAt) || 0));
      const trimmed = Object.create(null);
      if (keepKey && Object.hasOwn(data.sessions, keepKey) && data.sessions[keepKey]) {
        trimmed[keepKey] = data.sessions[keepKey];
      }
      for (const [k, v] of entries) {
        if (Object.keys(trimmed).length >= maxSessions) break;
        trimmed[k] = v;
      }
      data.sessions = trimmed;
    }
    const dir = dirname(file);
    mkdirSync(dir, { recursive: true, mode: 0o700 });
    if (
      process.platform !== "win32" &&
      dir !== "/" &&
      dir !== "/tmp" &&
      dir !== "/private/tmp" &&
      dir !== tmpdir().replace(/\/+$/, "") &&
      dir !== homedir().replace(/\/+$/, "")
    ) {
      try { chmodSync(dir, 0o700); } catch {}
    }
    const tmp = file + "." + process.pid + "." + Math.random().toString(36).slice(2) + ".tmp";
    try {
      writeFileSync(tmp, JSON.stringify(data), { encoding: "utf8", mode: 0o600 });
      if (process.platform !== "win32") chmodSync(tmp, 0o600);
      renameSync(tmp, file);
```

</details>

**依据 10 · 源码核查**：[extensions/dsh/lib.js:353-372](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/lib.js#L353-L372)

读后重写全局缓存及 epoch 检查的实际范围。

<details>
<summary>查看原文（20行）</summary>

```text
export function createSessionStore(name, { maxSessions = 128, dejaBin = "" } = {}) {
  const file = () => promptCachePath(name, dejaBin);
  const read = (sessionKey) => {
    const data = readPromptCacheFile(file());
    const raw = Object.hasOwn(data.sessions, sessionKey) ? data.sessions[sessionKey] : undefined;
    const session = clonePromptSession(raw);
    return { epoch: session.epoch, session };
  };
  const write = (sessionKey, expectedEpoch, mutate) => {
    if (!sessionKey) return false;
    const f = file();
    const data = readPromptCacheFile(f);
    const raw = Object.hasOwn(data.sessions, sessionKey) ? data.sessions[sessionKey] : undefined;
    const current = clonePromptSession(raw);
    if (current.epoch !== expectedEpoch) return false;
    mutate(current);
    current.updatedAt = Date.now();
    data.sessions[sessionKey] = current;
    writePromptCacheFile(f, data, sessionKey, maxSessions);
    return true;
```

</details>

**依据 11 · 源码核查**：[extensions/dsh/index.js:655-684](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L655-L684)

压缩串行及下一步等待。

<details>
<summary>查看原文（30行）</summary>

```text
      const before = capturing.get(sid) || Promise.resolve();
      const capture = before.then(async () => {
        try {
          if (c.sessions && typeof c.sessions.flush === "function") await c.sessions.flush(session);
        } catch {}
        if ((await runExtAsync("precompact", { session_id: sid, cwd, harness: "deepseek", source: "dsh" }, cwd)) === null) {
          await runAsync(["hook-precompact"], JSON.stringify({ session_id: sid, cwd, harness: "deepseek" }));
        }
        compacted.add(sid);
        const snap = promptCache.read(dshScope(cwd, sid));
        promptCache.write(dshScope(cwd, sid), snap.epoch, (s) => {
          s.recalled.__compacted__ = "1";
        });
      });
      capturing.set(sid, capture);
      capture.then(() => {
        if (capturing.get(sid) === capture) capturing.delete(sid);
      });
    });
  try {
    if (typeof ctx.inject === "function") ctx.inject(["sessions"], listen);
    else listen(ctx);
  } catch {}
  try {
    ctx.on("agent/pre-step", async (step, next) => {
      const sid = sessionId(step && step.agent);
      if (capturing.has(sid)) await capturing.get(sid);
      const decision = await next();
      if (capturing.has(sid)) await capturing.get(sid);
      return decision;
```

</details>

**依据 12 · 源码核查**：[extensions/dsh/index.js:695-709](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L695-L709)

只对接受结果追加上下文。

<details>
<summary>查看原文（15行）</summary>

```text
function toolNotes(ctx) {
  if (typeof ctx.on !== "function") return;
  try {
    ctx.on("tools/post-execute", async (exec, result, next) => {
      const decision = await next();
      try {
        if (!decision || decision.kind !== "accept" || !exec) return decision;
        const note = await toolNote(exec, result);
        if (!note) return decision;
        return {
          ...decision,
          additionalContexts: [...(decision.additionalContexts || []), noteMessage(note)],
        };
      } catch {
        return decision;
```

</details>

**依据 13 · 源码核查**：[extensions/dsh/index.js:749-776](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L749-L776)

文件编辑和出错命令的数据进入本地 hook。

<details>
<summary>查看原文（28行）</summary>

```text
async function toolNote(exec, result) {
  const args = exec.arguments || {};
  const base = { session_id: sessionId(exec.agent), cwd: sessionCwd(exec.agent) };
  const editFields = {};
  if (args.old_string || args.old_str) editFields.old_string = String(args.old_string || args.old_str);
  if (args.new_string || args.new_str || args.content || args.file_text) editFields.new_string = String(args.new_string || args.new_str || args.content || args.file_text);
  if ((exec.name === "read" || exec.name === "edit" || exec.name === "write") && args.file_path) {
    const req = { tool_name: exec.name, tool_input: { file_path: String(args.file_path), ...editFields }, plain: true, ...base };
    const ext = await runExtAsync("tool-before", req, base.cwd);
    if (ext !== null) return ext.ok ? (ext.context || "") : "";
    return runAsync(["hook-tool", "--plain"], JSON.stringify({ tool_name: exec.name, tool_input: { file_path: String(args.file_path), ...editFields }, ...base }));
  }
  // The profile's other editor names the file "path"; view is its read.
  if (exec.name === "str_replace_editor" && args.path) {
    const tName = args.command === "view" ? "read" : "edit";
    const req = { tool_name: tName, tool_input: { file_path: String(args.path), ...editFields }, plain: true, ...base };
    const ext = await runExtAsync("tool-before", req, base.cwd);
    if (ext !== null) return ext.ok ? (ext.context || "") : "";
    return runAsync(["hook-tool", "--plain"], JSON.stringify({ tool_name: tName, tool_input: { file_path: String(args.path), ...editFields }, ...base }));
  }
  // pwsh is the Windows shell, with the same markers.
  if (exec.name === "bash" || exec.name === "pwsh") {
    const status = exitStatus(resultText(result));
    if (!(result && result.isError) && !status.failed) return "";
    const shellName = exec.name === "pwsh" ? "powershell" : "bash";
    const req = { tool_name: shellName, tool_input: { command: String(args.command || "") }, tool_response: status.body, is_error: Boolean((result && result.isError) || status.failed), plain: true, ...base };
    const ext = await runExtAsync("tool-after", req, base.cwd);
    if (ext !== null) return ext.ok ? (ext.context || "") : "";
```

</details>

#### 缺口

- 未观察真实宿主给所选模型的 payload，也未测并发缓存和压缩时延
  **影响**：无法确定实际曝露范围、失效历史清除与等待上界
  **进一步探讨**：对可丢弃项目记录本机缓存、受控模型输入以及压缩前后回忆

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪种试用能验证收益且容易退出？

**研究主题**：采用判断、新假设与验证、效果与总成本、场景与需求

#### 完整回答

先试手动正文搜索，条件是只有目标用户可访问的本机单用户 DSH Web，且索引范围能解释。在独立的测试配置中用两份非敏感记录，混用标题词及正文专有词，分别用原生标题搜索、现有历史浏览和 Deja 正文路由找到原文。确认原始会话可打开、片段确属该会话且当前项目状态没有被历史覆盖；只标记命中、打不开、误命中和找到有效内容的人工操作，避免把查找到内容等同于省时。包级关闭自动回忆只控制本包，不会撤销已有 CLI 配置，应先确认没有别的配置注入。出现项目来源未知、登录边界不明、结果打不开或内容不能回查时回原流程。

一个待验证设计是在正文和模型引用结果同时显示当前项目关联、原会话对应代码版本与来源有效性。用两份含同一错误但版本不同的合成历史比较，查看读者是否更少照抄已过期方法。现有响应已有项目和更新时间，但客户端结果主要展示标题和片段，缺少对当前代码状态的明确确认。若额外版本标注依旧无法分辨可复用内容或核实成本超过收益，此方向不成立。

#### 证据与依据

**依据 1 · 源码核查**：[extensions/dsh/search.js:59-75](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/search.js#L59-L75)

结果带项目、更新时间与片段，未承诺与当前代码版本对应。

<details>
<summary>查看原文（17行）</summary>

```text
    hits.push({
      sessionId: `session-${bare}`,
      title: text(session.title),
      project: text(session.project),
      updated: text(session.updated),
      snippets: Array.isArray(row.snippets) ? row.snippets.filter((s) => typeof s === "string").slice(0, 3) : [],
      count: number(row.count),
      score: number(row.score),
    });
  }
  const total = Array.isArray(payload) ? rows.length : Math.max(0, number(payload.total));
  return {
    hits: hits.slice(0, SEARCH_LIMIT),
    hasMore: payload.capped === true || total > (rows || []).length || hits.length > SEARCH_LIMIT,
    total,
    tier: text(payload.tier),
  };
```

</details>

**依据 2 · 源码核查**：[extensions/dsh/client.js:897-915](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/client.js#L897-L915)

结果展示标题片段和打不开时的单独回执。

<details>
<summary>查看原文（19行）</summary>

```text
      // Do not show the old query's hits while the next effect is being committed.
      const current = result.query === query ? result : { status: "loading", hits: [] };
      return h("section", { "aria-label": "Deja search results", className: "deja-results" },
        h("div", { className: "deja-search-label" }, "Deja · DSH conversations"),
        current.status === "idle" ? h("p", { role: "status" }, "Enter a keyword to search conversation text.") : null,
        current.status === "loading" ? h("p", { role: "status" }, "Searching Deja…") : null,
        current.status === "error" ? h("p", { role: "alert" }, current.message) : null,
        current.status === "ready" && current.hits.length === 0 ? h("p", { role: "status" }, "No matching conversations.") : null,
        openError ? h("p", { role: "alert" }, openError) : null,
        h("ul", null, ...current.hits.map((hit) => h("li", { key: hit.sessionId },
          h("button", { type: "button", className: "deja-hit", onClick: async () => {
            try { setOpenError(""); await open(hit.sessionId); }
            catch { setOpenError("This conversation could not be opened. It may have been archived or removed from DSH."); }
          } },
            h("strong", null, hit.title || hit.sessionId),
            ...(hit.snippets || []).map((snippet, i) => h("span", { key: i }, snippet)),
          ),
        ))),
        current.hasMore ? h("p", { role: "status" }, "Showing the first 20 matches. Narrow your query for more precise results.") : null,
```

</details>

**依据 3 · 源码核查**：[extensions/dsh/lib.js:122-129](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/lib.js#L122-L129)

关闭包级自动回忆和已有 CLI 钩子是不同控制点。

```text
export function contributions(wiring, config) {
  const wired = wiring || {};
  const settings = config || {};
  return {
    tools: !wired.command,
    command: !wired.command,
    recall: settings.autoRecall !== false && !wired.auto,
  };
```

**依据 4 · 源码核查**：[extensions/dsh/index.js:852-867](https://github.com/vshulcz/deja-vu/blob/14ea5c5a16cf15aec31998c65093f9538e97bbe0/extensions/dsh/index.js#L852-L867)

手动查询登记不依赖自动回忆开关。

<details>
<summary>查看原文（16行）</summary>

```text
function apply(ctx, config) {
  const adds = contributions(
    { command: installedByCLI("command.js"), auto: installedByCLI("auto.js") },
    config,
  );
  const board = noteBoard();
  // User-initiated search remains available when automatic recall is disabled.
  installSearchRoute(ctx, DEJA);
  if (adds.tools) tools(ctx);
  if (adds.command) command(ctx, board);
  if (adds.recall) {
    autoDigest(ctx, board);
    autoRecall(ctx, board);
    notesRoute(ctx, board);
    toolNotes(ctx);
    sessionEnds(ctx);
```

</details>

#### 缺口

- 无真实用户对比、常驻资源或模型输入耗时测量
  **影响**：不能将阅读便利折算节省百分比，不能判断规模上限
  **进一步探讨**：以同项目原文任务报告正确会话、版本匹配、人工动作及运行等待

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
