# DSH 开发文档索引

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[41590bd](https://github.com/klarkxy/dsh-plugins/tree/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index)

<!-- BEGIN META -->
[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/klarkxy/dsh-plugins) [![npm 30d 4,142](https://img.shields.io/static/v1?label=npm+30d&message=4%2C142&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@klarkxy/dsh-dev-index) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@klarkxy/dsh-dev-index)
<!-- END META -->

> **功能**：在 DeepSeek Harness 内浏览开发文档，并在 Creator 模式检索文档和核对候选插件信息。

> **亮点**：[Q01](#research-q01) 确认工具限 Creator。[Q02](#research-q02) 和 [Q03](#research-q03) 展示网页修订与候选提交怎样进入可核查输出。

> **主要限制**：[Q02](#research-q02) 的目录搜索不覆盖正文，实时站点也不能保证与当前宿主版本一致。[Q03](#research-q03) 的固定包信息有各自权限和可用条件。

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
  - [Q01 · 谁能用到文档查看和宿主工具？](#detail-section-11)
  - [Q02 · 文档工具的查询如何帮助核对 API？](#detail-section-12)
  - [Q03 · 插件信息查到哪里，何时会降级？](#detail-section-13)
  - [Q04 · 如何采用并避免把候选选错？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：重复核对开发接口、目录、npm 和 GitHub 源的 Creator 用户，可把一项 API 与候选来源放进同一会话。

官方站点、npm 及 GitHub 网页可手工核查。插件把来源读取和复核信息放到同一会话，但最终版本确认与安装仍由用户处理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件与边界 |
|---|---|---|
| 开发文档查询 | 发现索引与读取固定修订 | 目录非全文、须核对宿主版本 |
| 候选插件核对 | 查 npm 和 GitHub 固定来源 | 按来源需要权限，操作只读 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 是否必需 | 用途 | 缺失时 |
|---|---|---|---|
| Creator 及工具服务 | 智能体工具时 | 限定能力范围 | 不向该会话发工具 |
| 允许的文档与登记源 | 对应查询必需 | 取得证据 | 能力报错或回退手工查询 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
|---|---|---|
| 选择 | 用 Creator 测试会话打开公开样例 | 工具清单正确 |
| 核对 | 确认文档修订、提交与宿主版本 | 无法核验时切回官方入口 |

#### 成本

| 阶段 | 现金与资源 | 人工时间 | 未知项 |
|---|---|---|---|
| 首次 | 目标宿主及网络 | 待核入口与凭据 | 安装时间未知 |
| 持续 | 网络和配额 | 手工对照版本 | 工作量未测 |
| 失败恢复 | 可回手工浏览 | 重查来源 | 错误频率未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 文档定位 | 目录检索与修订分页 | API 对实际宿主适用性 |
| 插件来源 | GitHub 指定提交与包清单 | 实际分发与功能 |

> **思考**：[Q02](#research-q02) 的目录搜索不覆盖正文，实时站点也不能保证与当前宿主版本一致。[Q03](#research-q03) 的固定包信息有各自权限和可用条件。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 确认工具限 Creator。[Q02](#research-q02) 和 [Q03](#research-q03) 展示网页修订与候选提交怎样进入可核查输出。

[Q02](#research-q02) 的分页修订避免跨版本拼接。[Q03](#research-q03) 的清单读取和运输范围独立处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的目录搜索不覆盖正文，实时站点也不能保证与当前宿主版本一致。[Q03](#research-q03) 的固定包信息有各自权限和可用条件。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议在 Creator 模式用公开 API 和一个候选核对来源，只读使用，记录版本。材料不同步时回到官方与本机核对。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 Creator 门控、文档分页和候选核对。实际站点、宿主兼容和未来版本判断均未验证。

- 已检查：作者 README、包清单、源码路径 plugins/dsh-dev-index/cordis.patch.yml、plugins/dsh-dev-index/package.json、plugins/dsh-dev-index/src/index.ts、plugins/dsh-dev-index/client.js、plugins/dsh-dev-index/README.md、plugins/dsh-dev-index/src/docs.ts、plugins/dsh-dev-index/src/registry-tools.ts、plugins/dsh-dev-index/src/github.ts 及固定范围 inventory；组件：plugins/dsh-dev-index。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只研究固定子目录的源码与包声明，没有运行宿主、网络查询或目标代码。
- 下一步：建立同题公开样例，核对 Creator 工具范围、文档分页和版本是否足以真正作出采用判断。

**分析版本**

- **仓库**：[klarkxy/dsh-plugins](https://github.com/klarkxy/dsh-plugins)
- **版本号**：0.3.7（[固定提交 41590bd](https://github.com/klarkxy/dsh-plugins/tree/41590bdbbf497ac83373c93a45d08b8688fd8aee)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出未验证的版本并列提示，以降低文档引用被误用到另一宿主版本的概率。

建立同题公开样例，核对 Creator 工具范围、文档分页和版本是否足以真正作出采用判断。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 185 | 148 | 24 | — |
| .md | source | 2 | 130 | — | — | 1121 |
| .mjs | source | 1 | 39 | 32 | 4 | — |
| .ts | source | 8 | 1429 | 1275 | 63 | — |
| .ts | test | 7 | 1693 | 1540 | 87 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/klarkxy/dsh-plugins/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/klarkxy/dsh-plugins/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/klarkxy/dsh-plugins/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Creator 模式能否用同一套只读工具发现并核验文档和候选包，怎样避免将当前网站或包声明误当作宿主契约？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁能用到文档查看和宿主工具？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

手工查官方网页、npm 与 GitHub 已可完成大部分开发前查询。此插件为 Creator 开发者把多类证据放进同一会话。固定子包的组合声明挂载源宿主入口，宿主用 agentPresets 在每一步判断当前组合，只有 Creator 才能看见工具和提示说明。浏览器另经插件配置面注册文档浏览器。是否能安装或是否默认使用该模式由宿主和实际包决定，源注册不能替代验收。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-dev-index/cordis.patch.yml:1-3](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/cordis.patch.yml#L1-L3)

固定子包挂载

```text
- insert:
    - id: dsh-dev-index
      name: '@klarkxy/dsh-dev-index'
```

**依据 2 · 源码核查**：[plugins/dsh-dev-index/package.json:38-47](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/package.json#L38-L47)

宿主与客户端导出

<details>
<summary>查看原文（10行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./package.json": "./package.json",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json"
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-dev-index/src/index.ts:45-68](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/index.ts#L45-L68)

Creator 逐步门与释放

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx: Context & CreatorPromptHost, config: Config): void {
  resolveConfig(config);
  const logger = installPluginLogger(ctx, name);
  // Both tools exist for plugin and preset development: the step-time condition
  // keeps them out of sessions whose composition is not the Creator preset, so no
  // other preset ever sees or dispatches them.
  const creatorOnly: ToolRegistrationOptions = {
    when: ({ agent }) => ctx.agentPresets.composedPreset(agent.ctx) === CREATOR_PRESET_ID,
  };
  const client = new DocsClient();
  ctx.effect(() => () => client.dispose(), "dsh-dev-index.docs-client");
  ctx.tools.register(docsTool(client, logger), creatorOnly);
  const registry = new PluginRegistry();
  ctx.effect(() => () => registry.dispose(), "dsh-dev-index.plugin-registry");
  const github = new GitHubClient();
  ctx.effect(() => () => github.dispose(), "dsh-dev-index.github-client");
  ctx.tools.register(pluginsTool(registry, github, logger), creatorOnly);
  ctx.effect(() => ctx.systemPrompt.section({
    name: "dsh-dev-index.creator-docs",
    order: 100,
    text: ({ agent }) => agent !== undefined && ctx.agentPresets.composedPreset(agent.ctx) === CREATOR_PRESET_ID
      ? CREATOR_GUIDANCE
      : "",
  }), "dsh-dev-index.creator-docs");
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-dev-index/client.js:178-181](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/client.js#L178-L181)

浏览器文档面板

```text
        ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({
          name: 'plugins.bundle.config',
          key: '@klarkxy/dsh-dev-index',
        }, () => h(DocumentationBrowser, { hostLocale: ctx.locale })));
```

**依据 5 · 作者声明**：[plugins/dsh-dev-index/README.md:31-40](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/README.md#L31-L40)

作者声明工具范围

<details>
<summary>查看原文（10行）</summary>

```text
### 智能体工具（仅 Creator 模式）

Creator 模式下，智能体自动获得以下只读工具；其他模式不会向会话注册这两个工具：

| 工具 | 主要能力 |
| --- | --- |
| `dsh_docs` | 按标题、分类或路径搜索官方文档索引（`search`），并按返回的文档 ID 分段读取正文（`fetch`）。 |
| `dsh_plugins` | 从 klarkxy 目录、npm 或 GitHub 搜索插件候选（`search`），读取指定包的 npm 元数据与版本（`fetch_npm`），或读取 GitHub 仓库元数据并将分支解析为可锁定的 commit spec（`fetch_github`）。 |

同一模式下，系统提示还会引导智能体优先通过 `dsh_docs` 核对官方 API，并配合 `cordis_inspect_list` 与 `cordis_inspect_query` 查验运行时接口合约。
```

</details>

#### 缺口

- 尚未验证工具可见性和发布制品
  **影响**：目标 profile 可能缺少模式与依赖
  **进一步探讨**：在两个测试会话比较工具清单后验证文档与插件查询

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 文档工具的查询如何帮助核对 API？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

文档工具先查官方 llms.txt 目录，以标题、描述和路径词加权。目录没有搜索正文，返回总匹配和有限条目。读取要求 ID 仍在索引，分页从第二段起传回原修订，内容变化会拒绝继续，能避免把两个文档版本拼接。它改善在 Creator 会话中回查来源的步骤，仍需把实时网站与当前安装 DSH 的 API 版本单独比对。下载失败或文档目录缺项时可以使用官方资料与本机宿主类型继续核对。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-dev-index/src/docs.ts:147-168](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/docs.ts#L147-L168)

带来源、修订、匹配范围与结果上限

<details>
<summary>查看原文（22行）</summary>

```text
  async search(args: { query: string; language?: string; limit?: number; refresh?: boolean }, signal: AbortSignal) {
    if (!args.query.trim() || args.query.length > 200) throw new Error("query must contain 1–200 characters.");
    const terms = tokens(args.query);
    if (!terms.length) throw new Error("query must contain searchable words.");
    const limit = args.limit ?? 8;
    if (!Number.isInteger(limit) || limit < 1 || limit > 20) throw new Error("limit must be an integer from 1 to 20.");
    if (args.language !== undefined && !["zh", "en", "all"].includes(args.language)) throw new Error("language must be zh, en, or all.");
    const page = await this.page(DOCS_INDEX, signal, args.refresh ?? false, parseIndex);
    const entries = parseIndex(page.text);
    const ranked = entries.filter(e => !args.language || args.language === "all" || e.language === args.language).map(entry => {
      const title = entry.title.toLowerCase();
      const description = entry.description.toLowerCase();
      const path = entry.id.toLowerCase();
      const score = terms.reduce((n, term) => n + (title.includes(term) ? 5 : 0) + (description.includes(term) ? 2 : 0) + (path.includes(term) ? 1 : 0), 0);
      return { entry, score };
    }).filter(r => r.score > 0).sort((a, b) => b.score - a.score || a.entry.id.localeCompare(b.entry.id));
    return {
      source: DOCS_INDEX, fetchedAt: page.fetchedAt, cached: page.cached, revision: page.revision,
      searchScope: "directory", version: "Live official website docs; verify APIs against the installed DSH version.",
      totalMatches: ranked.length, results: ranked.slice(0, limit).map(r => r.entry),
      note: "Indexes directory titles, categories, and paths only; topics absent from directory results may still appear inside document bodies.",
    };
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-dev-index/src/docs.ts:171-190](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/docs.ts#L171-L190)

要求当前目录 ID 与分页修订匹配

<details>
<summary>查看原文（20行）</summary>

```text
  async read(args: { id: string; offset?: number; length?: number; revision?: string; refresh?: boolean }, signal: AbortSignal) {
    const url = docUrl(args.id);
    const offset = args.offset ?? 0;
    const length = args.length ?? 12_000;
    if (!Number.isInteger(offset) || offset < 0) throw new Error("offset must be a non-negative integer.");
    if (!Number.isInteger(length) || length < 1 || length > 16_000) throw new Error("length must be an integer from 1 to 16000.");
    if (offset > 0 && !args.revision) throw new Error("Pass the revision from the previous response when continuing a document.");
    const catalog = await this.page(DOCS_INDEX, signal, args.refresh ?? false, parseIndex);
    const entry = parseIndex(catalog.text).find(e => e.id === args.id);
    if (!entry) throw new Error("Document ID is not in the current official index. Search again.");
    const page = await this.page(url, signal, args.refresh ?? false);
    if (args.revision && args.revision !== page.revision) throw new Error("Document changed since the previous response. Read again from offset 0 without revision.");
    if (offset > page.text.length) throw new Error("offset is past the end of this document.");
    const end = Math.min(offset + length, page.text.length);
    return {
      ...entry, fetchedAt: page.fetchedAt, cached: page.cached, revision: page.revision,
      version: "Live official website docs; verify APIs against the running DSH version.",
      offset, totalCharacters: page.text.length, nextOffset: end < page.text.length ? end : null,
      content: page.text.slice(offset, end),
    };
```

</details>

#### 缺口

- 没有已固定宿主的 API 一致性验收
  **影响**：新索引中内容可能不适用已装宿主
  **进一步探讨**：比对同一 API 的文档与目标宿主类型或检查器

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 插件信息查到哪里，何时会降级？

**研究主题**：功能与机制、工程质量与复用、效果与总成本

#### 完整回答

工具根据动作选择目录/npm 检索、精确 npm 包版本、GitHub 仓库或代码检索。普通 GitHub 查询在已登录 CLI 可用时使用它，认证不可用或判断客户端失效才落到匿名路径；代码搜索需要认证。读取 GitHub 候选时先核对仓库和默认分支，将目标 ref 固定提交，再读组件目录下包清单和插件说明。显示固定提交改善来源可复核性，不能证明制品、安装或权限安全。调用者仍承担网络限额、身份授权以及人工作出安装决定。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-dev-index/src/registry-tools.ts:42-65](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/registry-tools.ts#L42-L65)

不同证据渠道及读取动作

<details>
<summary>查看原文（24行）</summary>

```text
        switch (args.action as Action) {
          case "search": {
            if (typeof args.query !== "string") throw new Error('action "search" requires query.');
            if (!(SOURCES as readonly string[]).includes(source)) {
              throw new Error("Search source must be catalog, npm, github or github-code.");
            }
            if (source === "github" || source === "github-code") {
              if (!github) throw new Error("GitHub search is not available in this build.");
              const rest = { query: args.query, limit: args.limit, offset: args.offset };
              result = asResult(source === "github" ? await github.searchRepos(rest, exec.signal) : await github.searchCode(rest, exec.signal));
              break;
            }
            result = asResult(await client.search({ query: args.query, source, limit: args.limit, offset: args.offset }, exec.signal));
            break;
          }
          case "fetch_npm":
            if (typeof args.package !== "string") throw new Error('action "fetch_npm" requires an exact package name.');
            result = asResult(await client.versions({ package: args.package, version: args.version, limit: args.limit, offset: args.offset }, exec.signal));
            break;
          case "fetch_github":
            if (typeof args.repo !== "string") throw new Error('action "fetch_github" requires repo.');
            if (!github) throw new Error("GitHub fetch is not available in this build.");
            result = asResult(await github.fetchPlugin({ repo: args.repo, path: args.path, ref: args.ref }, exec.signal));
            break;
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-dev-index/src/github.ts:398-410](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/github.ts#L398-L410)

普通查询的鉴权与匿名回退

<details>
<summary>查看原文（13行）</summary>

```text
  private async request(path: string, signal?: AbortSignal): Promise<{ data: unknown; transport: "gh" | "anonymous" }> {
    const merged = this.merged(signal);
    merged.throwIfAborted();
    const probe = await this.probe(merged);
    merged.throwIfAborted();
    if (probe) {
      try {
        return { data: await this.track(this.viaGh(probe.executable, path, signal)), transport: "gh" };
      } catch (error) {
        if (!this.ghBroken(error)) throw error;
      }
    }
    return { data: await this.track(this.viaHttp(path, signal)), transport: "anonymous" };
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-dev-index/src/github.ts:531-548](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/github.ts#L531-L548)

代码搜索无匿名通道

<details>
<summary>查看原文（18行）</summary>

```text
  async searchCode(args: GitHubSearchArgs, signal?: AbortSignal) {
    closed(args, ["query", "limit", "offset"], "GitHub code search");
    const words = searchTerms(args.query);
    const limit = integer(args.limit, 10, 1, 20);
    const offset = integer(args.offset, 0, 0, SEARCH_RESULT_CAP - 1);
    const probe = await this.probe(this.merged(signal));
    if (!probe) {
      throw new GitHubError("auth", "GitHub code search needs an authenticated GitHub CLI: install gh and run gh auth login, or use the github source instead.");
    }
    const query = buildQuery(words, ["filename:dsh.plugin.json"]);
    const page = Math.floor(offset / PER_PAGE) + 1;
    const inPage = offset % PER_PAGE;
    const path = `search/code?q=${encodeURIComponent(query)}&per_page=${PER_PAGE}&page=${page}`;
    let data: unknown;
    try {
      data = await this.track(this.viaGh(probe.executable, path, signal));
    } catch (error) {
      this.ghBroken(error); // code search has no anonymous lane, but the next call re-probes
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-dev-index/src/github.ts:574-611](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/github.ts#L574-L611)

解析仓库、固定提交和清单

<details>
<summary>查看原文（38行）</summary>

```text
  async fetchPlugin(args: GitHubFetchArgs, signal?: AbortSignal) {
    closed(args, ["repo", "path", "ref"], "GitHub repository fetch");
    const requested = parseRepo(args.repo);
    const directory = cleanPath(args.path);
    const refInput = cleanRef(args.ref);

    // 1. Repository metadata. gh follows GitHub's rename redirect; the anonymous
    //    transport reports the new name instead, so both end up consistent.
    const first = await this.request(`repos/${requested.owner}/${requested.name}`, signal);
    const repo = first.data;
    const parsed = object(repo) ? splitFullName(repo.full_name) : null;
    if (!parsed) throw new GitHubError("invalid", "Invalid GitHub repository identity.");
    const fullName = `${parsed.owner}/${parsed.name}`;
    const requestedName = `${requested.owner}/${requested.name}`;
    const renamedFrom = fullName.toLowerCase() !== requestedName.toLowerCase() ? requestedName : null;
    const defaultBranch = string((repo as Record<string, unknown>).default_branch);
    if (!defaultBranch) throw new GitHubError("invalid", "The repository has no default branch.");
    const repoRecord = repo as Record<string, unknown>;

    // 2. Pin the requested ref (or the default branch) to an exact commit.
    const ref = refInput ?? defaultBranch;
    const encodedRef = ref.split("/").map(encodeURIComponent).join("/");
    const commit = (await this.request(`repos/${parsed.owner}/${parsed.name}/commits/${encodedRef}`, signal)).data;
    const sha = object(commit) ? string(commit.sha) : null;
    if (!sha || !SHA.test(sha)) {
      throw new GitHubError("invalid", "GitHub did not resolve the ref to a commit SHA.");
    }
    const commitMeta = object(commit) && object(commit.commit) ? commit.commit : {};
    const committedAt = object(commitMeta.committer) ? string(commitMeta.committer.date) : null;

    // 3. package.json and dsh.plugin.json at that commit; either may not exist.
    const base = directory ? `${directory}/` : "";
    const [packageJson, pluginManifest] = await Promise.all([
      this.readJsonFile(parsed.owner, parsed.name, `${base}package.json`, sha, signal),
      this.readJsonFile(parsed.owner, parsed.name, `${base}dsh.plugin.json`, sha, signal),
    ]);
    const packageInfo = packageJson === null ? null : packageSummary(packageJson);
    const manifestInfo = pluginManifest === null ? null : manifestSummary(pluginManifest);
```

</details>

#### 缺口

- 目标凭据权限、速率与线上可用性未知
  **影响**：跨组织部署的总成本不能量化
  **进一步探讨**：用授权账户和同一公开样例对比 transport 与错误类别

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何采用并避免把候选选错？

**研究主题**：采用判断、新假设与验证

#### 完整回答

反复开发 DSH 插件的人可在 Creator 测试会话试用一项公开 API 与一个包来源核对，记录目录结果、固定清单和实际宿主版本。无法获取修订、遇到未经许可的查询或发现文档与版本不符时，退回手工浏览及本机类型。待验证改进是同时返回已装宿主版本、网页修订和可选局部声明证据，让模型说明每条建议相对于哪个版本成立。用同样的 API 迁移题对照来源引用正确性、错误安装建议和人工复核时间。若错误率不降或版本对照本身持续缺失，取消该功能。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-dev-index/src/docs.ts:171-190](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/docs.ts#L171-L190)

修订与版本提示可用于核对

<details>
<summary>查看原文（20行）</summary>

```text
  async read(args: { id: string; offset?: number; length?: number; revision?: string; refresh?: boolean }, signal: AbortSignal) {
    const url = docUrl(args.id);
    const offset = args.offset ?? 0;
    const length = args.length ?? 12_000;
    if (!Number.isInteger(offset) || offset < 0) throw new Error("offset must be a non-negative integer.");
    if (!Number.isInteger(length) || length < 1 || length > 16_000) throw new Error("length must be an integer from 1 to 16000.");
    if (offset > 0 && !args.revision) throw new Error("Pass the revision from the previous response when continuing a document.");
    const catalog = await this.page(DOCS_INDEX, signal, args.refresh ?? false, parseIndex);
    const entry = parseIndex(catalog.text).find(e => e.id === args.id);
    if (!entry) throw new Error("Document ID is not in the current official index. Search again.");
    const page = await this.page(url, signal, args.refresh ?? false);
    if (args.revision && args.revision !== page.revision) throw new Error("Document changed since the previous response. Read again from offset 0 without revision.");
    if (offset > page.text.length) throw new Error("offset is past the end of this document.");
    const end = Math.min(offset + length, page.text.length);
    return {
      ...entry, fetchedAt: page.fetchedAt, cached: page.cached, revision: page.revision,
      version: "Live official website docs; verify APIs against the running DSH version.",
      offset, totalCharacters: page.text.length, nextOffset: end < page.text.length ? end : null,
      content: page.text.slice(offset, end),
    };
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-dev-index/src/github.ts:593-611](https://github.com/klarkxy/dsh-plugins/blob/41590bdbbf497ac83373c93a45d08b8688fd8aee/plugins/dsh-dev-index/src/github.ts#L593-L611)

固定提交和组件材料可留作对照

<details>
<summary>查看原文（19行）</summary>

```text
    // 2. Pin the requested ref (or the default branch) to an exact commit.
    const ref = refInput ?? defaultBranch;
    const encodedRef = ref.split("/").map(encodeURIComponent).join("/");
    const commit = (await this.request(`repos/${parsed.owner}/${parsed.name}/commits/${encodedRef}`, signal)).data;
    const sha = object(commit) ? string(commit.sha) : null;
    if (!sha || !SHA.test(sha)) {
      throw new GitHubError("invalid", "GitHub did not resolve the ref to a commit SHA.");
    }
    const commitMeta = object(commit) && object(commit.commit) ? commit.commit : {};
    const committedAt = object(commitMeta.committer) ? string(commitMeta.committer.date) : null;

    // 3. package.json and dsh.plugin.json at that commit; either may not exist.
    const base = directory ? `${directory}/` : "";
    const [packageJson, pluginManifest] = await Promise.all([
      this.readJsonFile(parsed.owner, parsed.name, `${base}package.json`, sha, signal),
      this.readJsonFile(parsed.owner, parsed.name, `${base}dsh.plugin.json`, sha, signal),
    ]);
    const packageInfo = packageJson === null ? null : packageSummary(packageJson);
    const manifestInfo = pluginManifest === null ? null : manifestSummary(pluginManifest);
```

</details>

#### 缺口

- 没有真实同题比较数据
  **影响**：仅支持受控信息查证试用
  **进一步探讨**：固定一组公开 DSH API 与候选来源样例比较

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
