# modsearch

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[4adb573](https://github.com/liustack/modsearch/tree/4adb573bfb3332dc05da89debb26ba52fd86d060)

<!-- BEGIN META -->
[![GitHub ★ 1,060](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C060&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liustack/modsearch) [![npm 30d 85,953](https://img.shields.io/static/v1?label=npm+30d&message=85%2C953&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modsearch) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@liustack/modsearch)
<!-- END META -->

> **功能**：在 DSH 提供网页搜索、X 检索和页面读取，支持多引擎及项目级搜索偏好。

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 在宿主检索入口保留 CLI 路由能力，同时区分项目偏好与用户全局配置。

> **主要限制**：[Q03](#research-q03) 网页投影不等于全部路由，[Q04](#research-q04) 代理和共享管理需另核。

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
  - [Q01 · 网页查询与阅读如何走不同提供方？](#detail-section-11)
  - [Q02 · 项目配置可以改变哪些偏好，能否替用户同意外发？](#detail-section-12)
  - [Q03 · 当请求 X 但结果为 Web 时，怎样判断引用和预算？](#detail-section-13)
  - [Q04 · 怎么区分自带读取、外部网络与管理边界，何时回原生？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：用户在 DSH 查公开技术文档时需要可回查的来源，并区别二手网页和真实平台语料。

原生搜索可返回默认来源。插件增加供应商回退和项目偏好，但正文仍以原来源为准。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 网页及 X 查询 | 检索公开资料 | 核对实际语料 |
| 页面读取 | 打开原始内容 | 区分 HTTP 和云 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 CLI | 必需 | 注册和执行 | 保留原生入口 |
| 批准引擎与网络 | 按能力 | 查询或读取 | 回退或不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户使用固定公开查询 | 预知可核来源 |
| 核对 | 分别看 CLI 与宿主结果 | 识别实际语料 |
| 退出 | 来源不明则回原生 | 不沿用未知摘要 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 安装和宿主未知 | 核配置与引擎 | 未执行 |
| 持续 | 配额及网络未测 | 打开并核对出处 | 节时未知 |
| 恢复 | 重试资源未知 | 切回原路由 | 留错误状态 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 多引擎搜索 | 候选与路径 | 真实质量 |
| 来源降级 | 可区分 X 与 web | 用户识别率 |

> **思考**：[Q03](#research-q03) 网页投影不等于全部路由，[Q04](#research-q04) 代理和共享管理需另核。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 在宿主检索入口保留 CLI 路由能力，同时区分项目偏好与用户全局配置。

分离宿主结果投影和 CLI 运行信息，单独标记项目来源便于核对意图。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 网页投影不等于全部路由，[Q04](#research-q04) 代理和共享管理需另核。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 从固定公开查询试用，对照实际引擎与原来源，范围不明回原生。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接线、项目配置和 X 降级。真实网络、账务以及部署鉴权未核验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、dsh/index.js、src/config.ts、src/providers/httpFetch.ts、src/router.ts、src/search.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读根包、宿主、项目配置和路由，未审全部外部引擎、账务和部署。
- 下一步：计划以公开查询对照 CLI 与宿主。未运行目标。

**分析版本**

- **仓库**：[liustack/modsearch](https://github.com/liustack/modsearch)
- **版本号**：5.10.17（[固定提交 4adb573](https://github.com/liustack/modsearch/tree/4adb573bfb3332dc05da89debb26ba52fd86d060)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出对照项目偏好、真正引擎及语料的脱敏摘要，尚未验证。

计划以公开查询对照 CLI 与宿主。未运行目标。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 32 | 4464 | — | — | 60896 |
| .js | source | 4 | 2609 | 1974 | 536 | — |
| .mjs | source | 12 | 839 | 687 | 122 | — |
| .mjs | test | 3 | 104 | 87 | 3 | — |
| .ts | test | 31 | 10309 | 8859 | 829 | — |
| .ts | source | 33 | 7408 | 5539 | 1299 | — |
| .ts | example | 1 | 50 | 39 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liustack/modsearch/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/liustack/modsearch/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/liustack/modsearch/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 搜索实际使用的资料来源、覆盖配置与读取边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 网页查询与阅读如何走不同提供方？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

需要在 DSH 里查公开项目资料的开发者可使用宿主搜索。补丁显式将 searchProvider 指向 modsearch，fetchProvider 保留 HTTP；模块另外提供 focused 页面读取与 X 工具。宿主网页搜索将查询及预算传给独立 CLI，读取第一条可用来源、返回摘要与链接。缺少宿主 provider API 时该功能会跳过。相较原生单一网页查询，增加多来源调度与 focused 工具，仍需核对实际阅读路径。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:11-18](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/cordis.patch.yml#L11-L18)

挂载及默认搜索和阅读路由。

```text
- id: web
  config:
    searchProvider: modsearch
    fetchProvider: http

- insert:
    - id: modsearch
      name: '@liustack/modsearch'
```

**依据 2 · 源码核查**：[dsh/index.js:73-89](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/dsh/index.js#L73-L89)

宿主注册各扩展。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx, config = {}) {
  if (config.searchProvider !== false) {
    registerSearchProvider(ctx, config);
  }
  if (config.fetchProvider !== false) {
    registerFetchProvider(ctx, config);
  }
  // Registered as raw JSON-Schema tool definitions (no dsh package imports:
  // the developer-preview registry accepts these and out-of-tree resolution
  // of @deepseek-ai/dsh-tools is not yet reliable), so this plugin owns its
  // own argument validation inside execute.
  if (config.xSearch !== false) {
    registerXSearchTool(ctx);
  }
  if (config.readPage !== false) {
    registerReadPageTool(ctx);
  }
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:149-185](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/dsh/index.js#L149-L185)

CLI 预算及返回投影。

<details>
<summary>查看原文（37行）</summary>

```text
function registerSearchProvider(ctx, config) {
  if (typeof ctx.web?.registerSearchProvider !== 'function') {
    // A developer-preview surface move: degrade to the tools-only plugin,
    // but say so in the harness log instead of vanishing.
    console.error('[modsearch] web seam has no registerSearchProvider; search provider skipped');
    return;
  }
  const timeoutMs = config.providerTimeoutMs ?? PROVIDER_TIMEOUT_MS;
  const deadlineMs = config.providerDeadlineMs ?? PROVIDER_DEADLINE_MS;
  ctx.web.registerSearchProvider({
    id: 'modsearch',
    available: () => true,
    async search(request, signal) {
      const args = [
        '-q',
        request.query,
        '--source',
        'web',
        '--timeout',
        String(timeoutMs),
        '--deadline',
        String(deadlineMs),
      ];
      if (typeof request.maxResults === 'number') {
        args.push('--max-results', String(request.maxResults));
      }
      const entry = await runCli(args, signal);
      const lines = [entry.summary];
      const uncertainty = Array.isArray(entry.uncertainty) ? entry.uncertainty : [];
      if (uncertainty.length > 0) {
        lines.push(`Uncertain: ${uncertainty.join('; ')}`);
      }
      return {
        content: lines.filter(Boolean).join('\n'),
        sources: toSources(entry.items),
        // The CLI already enforces --max-results; the seam re-caps regardless.
        truncated: false,
```

</details>

#### 缺口

- 未执行已知宿主和发行物。
  **影响**：宿主接线可判断、实际网络尚未知。
  **进一步探讨**：在隔离配置核对公开网页、单独读取和实际使用的提供者。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 项目配置可以改变哪些偏好，能否替用户同意外发？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

新版先读全局配置，允许最近项目配置覆盖一部分引擎和模型偏好。覆盖过的 engine/fetchEngine 由单独映射标记，涉及配置偏好的 keyless cloud fetch 同意判定时，项目来源不会被识别为用户全局选择。帮助文本同时明确凭据、端点和网络来自全局配置。实际 resolver 会跳过不能处理该用途或本机没准备的项目偏好，用户需要看最终实际状态。配置来源控制与出网规则是两层条件，前者不能单独验证真实出口。

#### 证据与依据

**依据 1 · 源码核查**：[src/config.ts:443-470](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/config.ts#L443-L470)

项目选择的来源标记与用户同意判定。

<details>
<summary>查看原文（28行）</summary>

```text
    merged.engine = project.engine;
    fromProject.add('engine');
  }
  if (project.fetchEngine !== undefined) {
    merged.fetchEngine = project.fetchEngine;
    fromProject.add('fetchEngine');
  }
  if (fromProject.size > 0) {
    PROJECT_ENGINE_CHOICE.set(merged, fromProject);
  }
  const seen = SEEN_API_KEYS.get(global);
  if (seen) {
    SEEN_API_KEYS.set(merged, seen);
  }
  return merged;
}

/**
 * Does the engine named in this preference field count as the user's consent
 * to its keyless cloud fetch, overriding `keylessFetch: false`? Only when the
 * user chose it in their own global config. A project file cannot opt anyone
 * into the cloud.
 */
export function engineChoiceIsConsent(
  config: ModsearchConfig,
  field: PreferenceField = 'engine',
): boolean {
  return !PROJECT_ENGINE_CHOICE.get(config)?.has(field);
```

</details>

**依据 2 · 源码核查**：[src/config.ts:479-505](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/config.ts#L479-L505)

最近项目配置组合及限制。

<details>
<summary>查看原文（27行）</summary>

```text
/** The global config with the nearest project file laid over it. */
export function loadEffectiveConfig(
  options: {
    cwd?: string;
    env?: NodeJS.ProcessEnv;
    configPath?: string;
    home?: string;
  } = {},
): EffectiveConfig {
  const global = loadConfigFile(options.configPath ?? currentConfigPath());
  if (projectConfigDisabled(options.env ?? process.env)) {
    return { config: global };
  }
  const projectPath = findProjectConfigPath(options.cwd, options.home);
  if (!projectPath) {
    return { config: global };
  }
  const project = loadProjectConfig(projectPath);
  return { config: applyProjectConfig(global, project), project };
}

/** One line for stderr when a project file set things it may not. */
export function describeIgnoredProjectFields(project: ProjectConfig): string | undefined {
  if (project.ignored.length === 0) {
    return undefined;
  }
  return `modsearch: ignored ${project.ignored.join(', ')} in ${project.path}. A project config may set only engine, fetchEngine, engines.<name>.enabled false, and engines.<name>.model. Keys, binaries, endpoints, and network settings come from ~/.modsearch/config.json.`;
```

</details>

**依据 3 · 源码核查**：[src/router.ts:156-183](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/router.ts#L156-L183)

偏好无效、停用或不可用时降级。

<details>
<summary>查看原文（28行）</summary>

```text
    if (!engine) {
      notes.push(
        `Unknown engine "${configured}" (${field} in the config file), so modsearch chose one that works.`,
      );
    } else if (field === 'fetchEngine' && !engine.roles.includes(role)) {
      // Unlike `engine`, this field exists only to pick a fetcher, so naming
      // one that cannot fetch is a mistake worth saying out loud.
      notes.push(
        `The configured fetchEngine ${engine.name} cannot fetch pages, so modsearch chose one that can.`,
      );
    } else if (engine.roles.includes(role)) {
      if (!enabled(engine)) {
        notes.push(
          `The configured ${engine.name} preference is disabled by engines.${engine.name}.enabled, so modsearch skipped it.`,
        );
      } else if (engineChoiceIsConsent(config, field) || usable(engine)) {
        // The user's own choice is added even when not usable on its face:
        // choosing a cloud engine is consent to its keyless fetch, and a
        // missing key should fail loudly rather than be skipped. A project
        // file's choice carries no such weight, so it must be usable as is.
        add(engine);
      } else {
        notes.push(
          `The project config prefers ${engine.name}, which is not set up for ${role} here, so modsearch skipped it.`,
        );
      }
    }
    // A configured search engine that cannot fetch is the normal case, not a
```

</details>

#### 缺口

- 未测试 DSH 子进程实际工作目录和命令行配置来源。
  **影响**：不能假定在终端和宿主下总用同项目设置。
  **进一步探讨**：以无敏感查询对照批准的终端和宿主工作区，核实际设置来源。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 当请求 X 但结果为 Web 时，怎样判断引用和预算？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

引擎列表按当前计划与后备依次尝试，调度和每次供应商费用需要独立核查。若用普通网页引擎回答 X 请求，CLI 将实际来源改为 web 并标 degraded，网页来源只能作为二手线索。宿主网页提供方仅投影摘要、uncertainty 和来源条目，无法凭回答复建每次尝试。诊断要结合 CLI 原记录并保护敏感配置。没有匹配或缺少真实 X 数据时，应缩小断言而非改成直接平台证据。

#### 证据与依据

**依据 1 · 源码核查**：[src/search.ts:291-313](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/search.ts#L291-L313)

按候选安排和记录尝试。

<details>
<summary>查看原文（23行）</summary>

```text
  const candidates = [plan.engine, ...plan.fallbacks].filter(Boolean) as SearchEngine[];

  if (candidates.length === 0) {
    const base = noEngineMessage(SOURCE_ROLE[plan.source] === 'social' ? 'social' : mode);
    // A typo in --engine is the actual problem: do not bury it under generic
    // setup advice.
    throw new SourceRunError(plan.notes.length > 0 ? `${plan.notes.join(' ')}\n${base}` : base, []);
  }

  const controller = options.cooldown;
  const failures: string[] = [];
  const attempts: EngineAttempt[] = [];
  // Global network policy for the run: the config's top-level switch, or the
  // --allow-private-network flag as a one-off override for this run.
  const allowPrivateNetwork =
    options.allowPrivateNetwork === true || config.allowPrivateNetwork === true;
  // Notes about engines that hit a quota wall this run, surfaced on the entry
  // that finally answers so the reader sees who is now cooling and until when.
  const cooldownNotes: string[] = [];
  for (const engine of candidates) {
    const failuresBeforeEngine = failures.length;
    const settings = engineSettings(engine.name, config, env);
    const model = options.model || settings.model || engine.defaultModel;
```

</details>

**依据 2 · 源码核查**：[src/search.ts:435-452](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/search.ts#L435-L452)

实际语料与降级状态。

<details>
<summary>查看原文（18行）</summary>

```text
      // A web engine answering an X request is second-hand evidence whether the
      // X engine was missing or died mid-run.
      if (plan.degradeNote && !engine.roles.includes('social')) {
        warnings.push(plan.degradeNote);
      }
    }

    // The corpus this answer really came from. An X plan served by a web engine
    // (Grok missing or dead) is second-hand web data: label it `web` with
    // `status: "degraded"` so nobody reads it as X coverage. A social engine
    // answering an X plan is the real thing.
    const requestedSource = plan.source;
    let actualSource: Source = plan.source;
    let status: SourceStatus = 'ok';
    if (plan.source === 'x' && !engine.roles.includes('social')) {
      actualSource = 'web';
      status = 'degraded';
    }
```

</details>

**依据 3 · 源码核查**：[dsh/index.js:175-185](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/dsh/index.js#L175-L185)

网页 provider 返回摘要与来源。

<details>
<summary>查看原文（11行）</summary>

```text
      const entry = await runCli(args, signal);
      const lines = [entry.summary];
      const uncertainty = Array.isArray(entry.uncertainty) ? entry.uncertainty : [];
      if (uncertainty.length > 0) {
        lines.push(`Uncertain: ${uncertainty.join('; ')}`);
      }
      return {
        content: lines.filter(Boolean).join('\n'),
        sources: toSources(entry.items),
        // The CLI already enforces --max-results; the seam re-caps regardless.
        truncated: false,
```

</details>

**依据 4 · 源码核查**：[dsh/index.js:512-537](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/dsh/index.js#L512-L537)

CLI 错误或不可用状态。

<details>
<summary>查看原文（26行）</summary>

```text
async function runCli(args, signal) {
  const cli = cliPath();
  const { stdout, stderr, code } = await run(process.execPath, [cli, ...args], signal, childEnv());
  if (code !== 0) {
    throw new Error(`modsearch failed (exit ${code}): ${(stderr || stdout).trim().slice(0, 500)}`);
  }
  let parsed;
  try {
    parsed = JSON.parse(stdout);
  } catch {
    throw new Error(`modsearch produced no JSON: ${stdout.trim().slice(0, 300)}`);
  }
  const entry = Array.isArray(parsed.results) ? parsed.results[0] : undefined;
  if (!entry || typeof entry.summary !== 'string') {
    throw new Error('modsearch returned an envelope without a usable source entry');
  }
  if (entry.status === 'unavailable') {
    const attempts = (Array.isArray(entry.attempts) ? entry.attempts : [])
      .map((attempt) => `${attempt.engine}: ${attempt.error ?? 'skipped'}`)
      .join('; ');
    throw new Error(
      `modsearch could not reach the requested source${attempts ? ` (${attempts})` : ''}. ` +
        'Run `npx @liustack/modsearch doctor` in a terminal to check the engine setup.',
    );
  }
  return entry;
```

</details>

#### 缺口

- 未核对供应商当前接入、请求数和真实费用。
  **影响**：成功结果不能证明请求路径和账务。
  **进一步探讨**：以固定公开问题比对原始链接、CLI 与宿主文本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎么区分自带读取、外部网络与管理边界，何时回原生？

**研究主题**：采用判断、新假设与验证、效果与总成本、依赖、兼容与流程

#### 完整回答

先在独立 profile 对同一公开问题比较原生搜索与插件，只接受能回原文的答复。读取会涉及本机 HTTP、代理及可选外部云路径，代理负责实际解析这一边界需要与直连区分。配置管理路由响应 GET/POST，能看到服务逻辑但本轮未确认部署鉴权，不能在共享配置下沿用个人假设。安装、设置和复查来源均有人工成本；假设是把项目偏好来源、实际引擎和语料合成一条不含查询原文的状态，可以减少误认为使用了预期来源。若仍错认或人工核对时间增加，就保留 CLI 与原生独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/providers/httpFetch.ts:199-214](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/providers/httpFetch.ts#L199-L214)

代理和连接的职责边界。

<details>
<summary>查看原文（16行）</summary>

```text
/**
 * TCP goes to the proxy host, not the target, so pinning lookup to the checked
 * IP would mis-route the socket. The proxy does DNS.
 * ProxyAgent ignores AgentOptions.connect. Origin TLS is requestTls, TLS to
 * the proxy is proxyTls.
 */
function proxyDispatcher(proxyUrl: string, allowPrivateNetwork: boolean): EnvHttpProxyAgent {
  const ca = allowPrivateNetwork ? mergedOsCaCertificates() : undefined;
  const tls = ca ? { ca } : undefined;
  return new EnvHttpProxyAgent({
    httpProxy: proxyUrl,
    httpsProxy: proxyUrl,
    noProxy: '',
    ...(tls ? { requestTls: tls, proxyTls: tls } : {}),
  });
}
```

</details>

**依据 2 · 源码核查**：[dsh/index.js:1077-1115](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/dsh/index.js#L1077-L1115)

配置管理 HTTP 的实现。

<details>
<summary>查看原文（39行）</summary>

```text
function registerConfigRoute(ctx) {
  const route = {
    name: 'modsearch-config',
    kind: 'exact',
    path: '/modsearch/config',
    handler: async (req, res) => {
      const send = (status, body) => {
        res.writeHead(status, { 'content-type': 'application/json' });
        res.end(JSON.stringify(body));
      };
      if (req.method === 'GET') {
        try {
          const summary = engineSummary();
          if (new URL(req.url, 'http://localhost').searchParams.has('doctor')) {
            // null when the probe failed: the card then shows no readiness
            // section rather than inventing one.
            summary.readiness = await engineReadiness();
          }
          send(200, summary);
        } catch (error) {
          send(409, { error: String(error?.message ?? error) });
        }
        return;
      }
      if (req.method !== 'POST') {
        res.writeHead(405).end();
        return;
      }
      try {
        const chunks = [];
        let total = 0;
        for await (const chunk of req) {
          total += chunk.length;
          if (total > 64 * 1024) {
            send(413, { error: 'config payload too large' });
            req.destroy();
            return;
          }
          chunks.push(chunk);
```

</details>

**依据 3 · 源码核查**：[src/config.ts:479-497](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/config.ts#L479-L497)

合成状态可以核对配置来源。

<details>
<summary>查看原文（19行）</summary>

```text
/** The global config with the nearest project file laid over it. */
export function loadEffectiveConfig(
  options: {
    cwd?: string;
    env?: NodeJS.ProcessEnv;
    configPath?: string;
    home?: string;
  } = {},
): EffectiveConfig {
  const global = loadConfigFile(options.configPath ?? currentConfigPath());
  if (projectConfigDisabled(options.env ?? process.env)) {
    return { config: global };
  }
  const projectPath = findProjectConfigPath(options.cwd, options.home);
  if (!projectPath) {
    return { config: global };
  }
  const project = loadProjectConfig(projectPath);
  return { config: applyProjectConfig(global, project), project };
```

</details>

**依据 4 · 源码核查**：[src/search.ts:442-452](https://github.com/liustack/modsearch/blob/4adb573bfb3332dc05da89debb26ba52fd86d060/src/search.ts#L442-L452)

实际语料标记。

<details>
<summary>查看原文（11行）</summary>

```text
    // The corpus this answer really came from. An X plan served by a web engine
    // (Grok missing or dead) is second-hand web data: label it `web` with
    // `status: "degraded"` so nobody reads it as X coverage. A social engine
    // answering an X plan is the real thing.
    const requestedSource = plan.source;
    let actualSource: Source = plan.source;
    let status: SourceStatus = 'ok';
    if (plan.source === 'x' && !engine.roles.includes('social')) {
      actualSource = 'web';
      status = 'degraded';
    }
```

</details>

#### 缺口

- 无同问题对照、部署鉴权及收益测量。
  **影响**：建议仅在公开问题上隔离试用。
  **进一步探讨**：固定同一查询和来源，记录误判率、外发状态和人工总耗时。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
