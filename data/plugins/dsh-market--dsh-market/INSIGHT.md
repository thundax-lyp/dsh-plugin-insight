# DSH 插件市场

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[18004a1](https://github.com/dsh-market/dsh-market/tree/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce)

<!-- BEGIN META -->
[![GitHub ★ 13,797](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=13%2C797&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-market/dsh-market) [![npm 30d 1,215,840](https://img.shields.io/static/v1?label=npm+30d&message=1%2C215%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中查找插件、比较兼容版本、安装和更新包，并管理配置备份和更新提醒。

> **亮点**：[Q01](#research-q01) 说明市场连接选择与实际 profile。[Q03](#research-q03) 定位 Desktop 的来源判据、请求进度和失败恢复，能让操作者在管理器失答时判断是否继续操作。

> **主要限制**：[Q02](#research-q02) 的选项与模型理由不能证明需求匹配。[Q03](#research-q03) 中路由截止后底层写入仍可能在途，[Q05](#research-q05) 的配置备份也有范围。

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
  - [Q01 · 市场如何进入现有宿主管理流程？](#detail-section-11)
  - [Q02 · 兼容检查和 AI 查找能说明什么？](#detail-section-12)
  - [Q03 · 新版 Desktop 更新何时委托宿主，迟到或失败怎么办？](#detail-section-13)
  - [Q04 · 管理请求、Agent 等待和功能激活分别在哪一层完成？](#detail-section-14)
  - [Q05 · 配置备份、失败提醒和可选遥测带来哪些额外负担？](#detail-section-15)
  - [Q06 · 怎样低代价尝试，何种设计值得验证？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多个社区包的 DSH 使用者，可以在一个 profile 内将候选筛选、安装来源和更新结果关联起来。

目录或原生 Discover 已可查名字，手工操作也可固定版本。市场增加了同一管理界面的候选、变更和状态追踪，仍需独立验证业务功能。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 检索及版本声明核对 | 筛选可能合适的插件 | 依赖目录和清单，业务需独立验收 |
| 安装与更新 | 将固定目标提交到 profile | Desktop 与 Web 运行时各有条件 |
| 更新通知与排队 | 判断哪些变更可尝试 | 陈旧标记与实际状态分开 |
| 配置备份与回退 | 保存恢复线索 | 包、锁状态和业务数据不在整份配置备份内 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| webServer、loader 和客户端依赖 | 基本入口必需 | 挂载服务和市场界面 | 对应能力不可用 |
| 可用目录和包来源 | 发现和变更需要 | 核对兼容或取得制品 | 保留未知并停止强行切换来源 |
| 合适的 Desktop 管理器、启动器或 Web 包管理器 | 按运行时 | 操作实际 profile | 不能用另一宿主的结果替代 |
| 已配置的模型与同意状态 | AI 按需 | 检索和个性化 | 无模型时使用普通目录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 管理者核对试用 profile 和数据副本 | 正式 profile 可独立使用 |
| 变更 | 从已核定来源选择一个非关键包 | 版本与来源分别回查 |
| 验收 | 查落盘、激活，再执行代表任务 | 状态未知时暂停下一次变更 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 获取包和依赖的资源 | 对照运行时、来源和版本 | 总用时未知 |
| 持续 | 网络及可选模型费用 | 检查通知和操作结果 | 预算上限不是账单 |
| 恢复 | 重取制品和保留数据副本 | 检查磁盘与待修复状态 | 耗时未知 |
| 退出 | 继续维持原 profile | 停止变更、验证配置和业务数据 | 备份范围仅配置 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 目录选择 | 可检查 manifest 与合法候选 | 真实需求适配率 |
| 变更进度 | Desktop 可追踪底层写入和恢复 | 目标宿主写入及恢复成功率 |
| 通知管理 | 带来源和版本核对，失败保留陈旧标记 | 提醒实际误扰 |

> **思考**：[Q02](#research-q02) 的选项与模型理由不能证明需求匹配。[Q03](#research-q03) 中路由截止后底层写入仍可能在途，[Q05](#research-q05) 的配置备份也有范围。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 说明市场连接选择与实际 profile。[Q03](#research-q03) 定位 Desktop 的来源判据、请求进度和失败恢复，能让操作者在管理器失答时判断是否继续操作。

[Q03](#research-q03) 将底层写入生命周期从 HTTP 等待窗口拆开。 [Q04](#research-q04) 在代理任务等待、变更和激活之间保留独立状态，便于定位失败层。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的选项与模型理由不能证明需求匹配。[Q03](#research-q03) 中路由截止后底层写入仍可能在途，[Q05](#research-q05) 的配置备份也有范围。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q06](#research-q06) 建议复制 Web profile，用一个非关键包验证固定来源、可以激活的版本及代表功能。写入仍未决或恢复结果不明时不要继续改包。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持市场挂载、候选选择、Desktop 更新分支和状态管理。真实安装成功率和恢复耗时未知，任务凭证为未验证设计。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、tsdown.config.ts、src/index.ts、src/discovery-compatibility.ts、src/find-plugin.ts、src/official-desktop.ts、src/drain.ts、src/update-api-v1.ts、src/hot.ts、src/routes.ts、src/backup.ts、src/update-notifications.ts、src/telemetry.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核固定根插件与题内源码。发布包、真实宿主、第三方服务、全部子系统与业务数据恢复未验收。
- 下一步：在隔离 profile 用固定来源制品记录实际落盘、激活和最小功能回执。中止场景需追查底层管理器状态并验证配置与业务数据恢复。

**分析版本**

- **仓库**：[dsh-market/dsh-market](https://github.com/dsh-market/dsh-market)
- **版本号**：1.82.0（[固定提交 18004a1](https://github.com/dsh-market/dsh-market/tree/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q06](#research-q06) 提出未验证的任务凭证，将候选原因、固定制品、激活状态和功能验收归到一次可复查变更。

在隔离 profile 用固定来源制品记录实际落盘、激活和最小功能回执。中止场景需追查底层管理器状态并验证配置与业务数据恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 2058 | — | — | 29868 |
| .js | source | 2 | 25636 | 22770 | 4457 | — |
| .mjs | source | 18 | 2686 | 1935 | 615 | — |
| .ts | source | 115 | 56718 | 36544 | 17872 | — |
| .tsx | source | 35 | 13240 | 10590 | 2353 | — |
| .ts | test | 147 | 62693 | 47846 | 10759 | — |
| .tsx | test | 18 | 18350 | 15314 | 1900 | — |
| .md | test | 1 | 15 | — | — | 120 |
| .js | example | 11 | 361 | 178 | 163 | — |

</details>

**活跃度**

[![Issue 未关闭 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=20&color=737b86&logo=github)](https://github.com/dsh-market/dsh-market/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 141](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=141&color=737b86&logo=github)](https://github.com/dsh-market/dsh-market/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 171](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=171&color=737b86&logo=github)](https://github.com/dsh-market/dsh-market/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护多个 DSH 插件的人能否从候选发现走到可确认的 profile 变更，并在宿主失答时保持可恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 市场如何进入现有宿主管理流程？

**研究主题**：场景与需求、依赖、兼容与流程

#### 完整回答

已有 DSH profile 的操作者使用原生 Discover 或目录网页通常可以找到插件名字。这里的增量是把候选选择、目标 profile 和后续变更回执放在同一宿主界面。根包 dshmarket 经补丁挂载，Web 客户端独立构建。宿主注入 webServer 和 loader，官方 Desktop 通过 profile 名称及启动器上下文选择插件管理器；Web 路径按显式配置、启动器、命令参数及默认值取目标。包管理器归属不能从浏览器页面名字猜测。固定源码映射能证明装配关系，不能证明每个已发布包和宿主版本均可成功加载。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/cordis.patch.yml#L1-L4)

组合插入包

```text
# dsh bundle patch: inserts this plugin into a profile's layer stack.
- insert:
    - id: dsh-market
      name: 'dshmarket'
```

**依据 2 · 源码核查**：[package.json:48-71](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/package.json#L48-L71)

宿主和浏览器导出及客户端依赖

<details>
<summary>查看原文（24行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-theme"
      ],
      "platform": "web"
    }
  },
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./update-api-v1": {
      "types": "./lib/types/update-api-v1.d.ts",
      "default": "./lib/update-api-v1.js"
    },
    "./client": "./client/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
```

</details>

**依据 3 · 源码核查**：[tsdown.config.ts:37-44](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/tsdown.config.ts#L37-L44)

浏览器构建产出与导出对齐

```text
export default defineConfig({
  entry: { client: 'src/client/index.ts' },
  // The published artifact location: package.json exports "./client" points
  // at client/client.js, so the bundle lands there directly.
  outDir: 'client',
  format: 'cjs',
  platform: 'browser',
  target: 'es2022',
```

**依据 4 · 源码核查**：[src/index.ts:331-336](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/index.ts#L331-L336)

入口注入的宿主服务

```text
export function apply(ctx: Context, config?: Config): void {
  ctx.inject(['webServer', 'loader'], (hostCtx: Context) => {
    const host = hostCtx as unknown as MarketEffectHost
    // Before any branch mounts: every host-version surface reads detection
    // through the anchor, so it has to be in place before those exist.
    host.effect(() => useLauncherInstallAnchor(ctx), 'dsh-market: launcher install anchor')
```

**依据 5 · 源码核查**：[src/index.ts:365-387](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/index.ts#L365-L387)

官方 Desktop 接入管理器和实际 profile

<details>
<summary>查看原文（23行）</summary>

```text
      const officialElectron = launched !== undefined && launched.name.toLowerCase() === 'desktop'
      // An explicitly configured `profile: desktop` takes this branch too. The
      // CLI refuses that profile by NAME (see above — from inside the running
      // app on every version), so routing it there — which is what
      // an operator's own workaround for a host that hides `profileContext`
      // does (#744) — makes every install fail for certain. The configuration
      // still wins over the launcher for the name; it just cannot win a branch
      // that is guaranteed to fail.
      if (configuredDesktop || (configured === undefined && officialElectron)) {
        const profileName = configured ?? launched!.name
        // The launcher owns where a profile lives — and its directory rides
        // along only when the launcher is the one that named this profile.
        const profileDirectory = launched !== undefined && launched.name.toLowerCase() === profileName.toLowerCase()
          ? launched.dir
          : undefined
        const runtime = createOfficialDesktopRuntime(
          () => hostCtx.get('pluginManager') as OfficialPluginManagerLike | undefined,
          profileName,
          profileDirectory,
          // Hand the invocation to the runtime only. Do not register it
          // globally: other official-desktop installs still go through the
          // manager (#702). The market itself is the one exception (#982).
          hostPackageManagerOf(profileContext),
```

</details>

**依据 6 · 源码核查**：[src/index.ts:454-469](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/index.ts#L454-L469)

其他宿主的 profile 与包管理器选择

<details>
<summary>查看原文（16行）</summary>

```text
      // The launcher's own package manager, when it publishes one. Registering
      // it here covers both the pnpm probe and every install spawn, since the
      // invocation's environment reaches both through spawnEnv (#653).
      setHostPackageManager(hostPackageManagerOf(profileContext))
      const useLaunchedDir = config?.profile === undefined && launched !== undefined
      const resolved: MarketConfig = {
        profile: config?.profile ?? launched?.name ?? argvProfile() ?? 'web',
        ...(useLaunchedDir ? { profileDirectory: launched.dir } : {}),
        origin: {
          profileSource: config?.profile !== undefined ? 'configured (cordis.yml)'
            : launched !== undefined ? 'launcher profileContext'
            : argvProfile() !== undefined ? '--profile flag'
            : 'default (no configured profile, no launcher profileContext, no --profile flag)',
          launcherAtStart: describeProfileContext(profileContext),
          launcherNow: () => describeProfileContext(ctx.get('profileContext')),
        },
```

</details>

#### 缺口

- 实际发布包与目标宿主未验收
  **影响**：无法由源码推断安装成功
  **进一步探讨**：对照固定归档与测试 profile 的运行版本

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 兼容检查和 AI 查找能说明什么？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

目录候选的版本筛选以 manifest 声明和可见的宿主能力为基础，只选符合查询条件的版本。AI 查找把本地召回的候选给用户选择的模型，返回候选 ID 与理由，ID 解析会拒绝越界项和重复项。个性化使用的已装与收藏条目只在同意后读取。候选符合声明、模型能给出理由和插件确实解决问题仍是三个判断。目录截断可能漏掉长尾候选，模型解释也不能做安装验证；不愿把查询和候选传给其模型服务的团队可继续用基础查找。

#### 证据与依据

**依据 1 · 源码核查**：[src/discovery-compatibility.ts:596-607](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/discovery-compatibility.ts#L596-L607)

仅返回静态判为兼容的版本

<details>
<summary>查看原文（12行）</summary>

```text
  const candidates = Object.keys(versions)
    .filter(version => isSemver(version)
      && (!stableOnly || isStableReleaseVersion(version))
      && (minimumVersionExclusive === null || compareSemver(version, minimumVersionExclusive) > 0))
    .sort((left, right) => compareSemver(right, left))
  for (const version of candidates) {
    if (deriveHostCompatibility(manifestFacts(versions[version]), hostVersion, hostPackages).status === 'compatible') {
      return version
    }
  }
  return null
}
```

</details>

**依据 2 · 源码核查**：[src/find-plugin.ts:376-386](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/find-plugin.ts#L376-L386)

模型返回值受固定候选映射约束

<details>
<summary>查看原文（11行）</summary>

```text
  const byId = new Map(options.candidates.map(({ plugin }, index) => [candidateId(index), plugin]))
  let parsed: ReturnType<typeof parsePickReply>
  try {
    const allowed = new Set(byId.keys())
    // Out of budget before the answer: the thinking often already holds it.
    parsed = text.trim() === '' && reasoning !== '' ? parsePickReply(reasoning, allowed, options.max) : parsePickReply(text, allowed, options.max)
  } catch {
    logEvent('warn', 'find-plugin', `unreadable model reply (${String(text.length)} chars, ${String(reasoning.length)} thinking): ${text.slice(0, 300)} … ${text.slice(-200)} | chunks: ${seen.join(' ')}`)
    throw new FindPluginError('model-failed', '模型的回答格式不对，没法整理成结果。请重试一次。 / The model\'s answer was not in the expected shape. Try again.')
  }
  return { intro: parsed.intro, picks: parsed.picks.map(({ id, why }) => ({ plugin: byId.get(id)!, why })) }
```

</details>

**依据 3 · 源码核查**：[src/find-plugin.ts:405-411](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/find-plugin.ts#L405-L411)

模型、候选、上限与展示结果

```text
  const answer = await askForPicks({
    llm: llm!, selection, prompt: buildPickPrompt(request, registry, found, have), candidates: found.candidates,
    max: 5, maxTokens: 6000, ...(options.signal === undefined ? {} : { signal: options.signal }),
  })
  const preferZh = /\p{Script=Han}/u.test(request)
  const picks = answer.picks.map(({ plugin, why }) => toPick(plugin, registry, preferZh, why))
  return { request, intro: answer.intro, picks, model: selection.model, at: new Date().toISOString(), selectionVersion: 2, personalized: have !== undefined }
```

**依据 4 · 源码核查**：[src/find-plugin.ts:620-640](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/find-plugin.ts#L620-L640)

经用户选择后才使用已装和收藏种子

<details>
<summary>查看原文（21行）</summary>

```text
/** The user's own plugins for a search, or undefined when they have not allowed it. */
function allowedSeeds(registry: Registry): UserSeeds | undefined {
  if (!usesMyPlugins()) return undefined
  try {
    return userSeeds(registry, readUserPlugins())
  } catch (error) {
    logEvent('warn', 'find-plugin', `could not read the user's plugins: ${error instanceof Error ? error.message : String(error)}`)
    return undefined
  }
}

/** The market page's AI search: the same recall and pick, with the default model. */
export async function aiSearch(request: string, loadRegistry: () => Promise<Registry>, signal?: AbortSignal): Promise<FindResult> {
  let registry: Registry
  try {
    registry = await loadRegistry()
  } catch (error) {
    throw new FindPluginError('catalog', `暂时拿不到插件目录（${error instanceof Error ? error.message : String(error)}）。 / Could not reach the plugin catalog.`)
  }
  const have = allowedSeeds(registry)
  return findPlugins({ request, registry, llm: access.llm(), selection: access.defaultSelection(), ...(have === undefined ? {} : { have }), ...(signal === undefined ? {} : { signal }) })
```

</details>

#### 缺口

- 真实需求适配、模型成本和宿主兼容率未知
  **影响**：不能将候选理由当作集成验收
  **进一步探讨**：用独立任务验收给自然查找和基线查找做对照

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版 Desktop 更新何时委托宿主，迟到或失败怎么办？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

旧研究中的拆旧重装和迟到写入处理仍是重要的基础。新版增加能力探测，只有宿主提供 updateBundle 与 listBundles 时才尝试原位更新。注册表分支需要已装且可更新条目及确切版本；Git 分支要求固定提交、同来源及可读取目标版本。条件不成时保留普通路径。委托前记录恢复意图，调用关联进度 ID，HTTP 等待超时与插件管理器真正结束分开。写入 Promise 直到 resolve 或 reject 才从跟踪集合删除。宿主报道旧版已恢复时结束登记，双失败路径则保留面向旧版的启动修复记录。并发工具、宿主退出和实际写入结果仍需在具体 profile 核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/official-desktop.ts:464-505](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/official-desktop.ts#L464-L505)

新宿主能力、来源及版本候选判据

<details>
<summary>查看原文（42行）</summary>

```text
async function planInPlaceUpdate(
  manager: OfficialPluginManagerLike,
  spec: string,
  context?: UpdateContext,
): Promise<InPlaceUpdate | null> {
  // Why a spec went the old way, in the log: "did it use updateBundle" is the
  // first thing a bug report about an update has to answer.
  const decline = (reason: string): null => {
    logEvent('info', 'update-in-place', `${spec}: not updated in place (${reason}); using remove and install`)
    return null
  }
  if (typeof manager.updateBundle !== 'function' || typeof manager.listBundles !== 'function') return null
  let rows: ManagedBundleRow[]
  try {
    rows = await manager.listBundles()
  } catch {
    // Reading the profile failed: the ordinary path reports that in its own words.
    return decline('the host could not list its bundles')
  }
  if (!Array.isArray(rows)) return decline('the host listed no bundles')
  const named = registryNameOf(spec)
  let row: ManagedBundleRow | undefined
  let to = ''
  let gitSpec: string | undefined
  if (named !== undefined) {
    row = rows.find(entry => entry.name === named)
    if (row?.update !== 'registry') return decline(row === undefined ? 'not an installed bundle' : 'the host does not list it as updatable from a registry')
    to = targetVersionOf(spec)
    if (to === '') return decline('the target is not an exact version')
  } else {
    const origin = pinnedGitOrigin(spec)
    if (origin === null) return decline('not a Git spec pinned to one commit')
    row = rows.find(entry => entry.update === 'git' && typeof entry.source === 'string' && pinnedGitOrigin(entry.source) === origin)
    if (row === undefined) return decline('no installed Git bundle comes from that repository commit pin')
    if (context?.gitVersionAt === undefined) return decline('the commit version cannot be read here')
    try {
      to = (await context.gitVersionAt(spec)) ?? ''
    } catch {
      to = ''
    }
    if (to === '') return decline('the commit version could not be read')
    gitSpec = spec
```

</details>

**依据 2 · 源码核查**：[src/official-desktop.ts:550-584](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/official-desktop.ts#L550-L584)

记录进度、委托并识别截止

<details>
<summary>查看原文（35行）</summary>

```text
    to: plan.to,
    spec,
  })
  const settle = (): void => { if (record !== undefined) context?.journal.finish(record.id) }
  // The line a bug report needs to tell which path an update took.
  logEvent('info', 'update-in-place', `${plan.name} ${plan.from} -> ${plan.to}: asking the host to update it in place`)
  progress.lastLine = UPDATE_STEP_LINES.checking!
  const unwatch = options.requestId === undefined
    ? undefined
    : context?.watchUpdateSteps?.(options.requestId, step => {
      const line = UPDATE_STEP_LINES[step]
      if (line !== undefined) progress.lastLine = line
    })
  let outcome: ManagedUpdateResult
  try {
    outcome = await withDeadline(
      trackManagerWrite(manager.updateBundle!(plan.name, plan.to, {
        ...(options.registry === undefined ? {} : { registry: options.registry }),
        ...(plan.gitSpec === undefined ? {} : { spec: plan.gitSpec }),
        ...(options.requestId === undefined ? {} : { requestId: options.requestId }),
      })),
      IN_PLACE_UPDATE_DEADLINE_MS,
      `update ${plan.name}`,
    )
  } catch (error) {
    if (error instanceof DeadlineExceeded) return interrupted()
    // A call that threw never reported a result, which this host does only
    // before it changes anything (the profile could not be read, the manager
    // was disposed). The record stays unless the disk shows the old build.
    if (context !== undefined && readInstalledVersion(context.profile, plan.name, context.profileDirectory) === plan.from) settle()
    throw error
  } finally {
    // The listener hangs off the context that asked, which a self-update has
    // already disposed by now; letting go of it must never decide the answer.
    try { unwatch?.() } catch { /* nothing left to release */ }
```

</details>

**依据 3 · 源码核查**：[src/official-desktop.ts:608-648](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/official-desktop.ts#L608-L648)

各失败阶段与旧版修复分支

<details>
<summary>查看原文（41行）</summary>

```text
    settle()
    if (last.application === 'restart-required') markRestartPending()
    return swapped({ ...asManaged(last), ...(last.application === 'applied' ? { liveSwap: true } : {}) })
  }
  if (outcome.step === 'check') {
    settle()
    // The host cannot express this update at all (not newer, not updatable):
    // nothing changed, and the ordinary path can still do it.
    if (managementCode(last.error) === 'invalid-spec') return null
    return { ...asManaged(last), untouched: true }
  }
  if (outcome.step === 'remove') {
    // The removal itself failed or was cancelled, so nothing was unloaded.
    settle()
    if (last.application === 'failed' && managementCode(last.error) === 'bundle-in-use' && restartPending()) {
      return { ...asManaged(last), needsRestart: true, untouched: true }
    }
    return { ...asManaged(last), untouched: true }
  }
  // The install failed or was cancelled. With HMR the host removed the old
  // version first and has tried to put it back.
  if (outcome.restore !== undefined) {
    if (kept(outcome.restore)) {
      settle()
      return swapped({
        ...asManaged(last),
        untouched: true,
        note: '旧版本已经装回，没有丢东西。 / The old version was put back; nothing was lost.',
      })
    }
    // Neither version is installed. Do not ask the same host to restore it
    // again from the route (it just failed to) and keep the record, re-aimed
    // at the OLD version: the target just failed to install, and the next
    // start's repair must put back what the user had, not retry what failed.
    if (record !== undefined && context !== undefined) {
      context.journal.begin({ profile: context.profile, name: plan.name, from: plan.from, to: plan.from, spec: `${plan.name}@${plan.from}` })
    }
    return swapped({
      ...asManaged(last),
      repairOnRestart: true,
      note: `旧版本也没能装回，这个插件现在是缺的。重新打开 DSH 后市场会自动装回 ${plan.from}；也可以现在从「设置 → 插件」重新安装它。 / The old version could not be put back either, so the plugin is missing right now. Reopen DSH and the market will reinstall ${plan.from}, or reinstall it from Settings → Plugins now.`,
```

</details>

**依据 4 · 源码核查**：[src/official-desktop.ts:876-886](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/official-desktop.ts#L876-L886)

底层写入脱离路由等待独立跟踪

<details>
<summary>查看原文（11行）</summary>

```text
function pendingManagerWrites(): Set<Promise<unknown>> {
  const processState = globalThis as { [WRITE_SLOT]?: Set<Promise<unknown>> }
  return processState[WRITE_SLOT] ??= new Set()
}

function trackManagerWrite<T>(work: Promise<T>): Promise<T> {
  const pending = pendingManagerWrites()
  pending.add(work)
  const remove = () => pending.delete(work)
  void work.then(remove, remove)
  return work
```

</details>

#### 缺口

- 宿主接口实际响应及中断恢复未复现
  **影响**：不能承诺所有 Desktop 已具备该能力或一定恢复旧版
  **进一步探讨**：在模拟管理器和隔离宿主分别检查超时、迟到与下一启动

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 管理请求、Agent 等待和功能激活分别在哪一层完成？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

新宿主请求门通过连接服务注入读取。旧接口存在时继续采用旧判定，新接口提供 admit 时转换为请求门的结果；效果依赖宿主实际装配。等待更新的编排只有在取得相关 Agent 保留并再次核对清单时进入执行，用户请求取消可在执行前停止。公开 API 单独保存排队原因和完成前的 verifying 状态。热挂载会等待宿主句柄，挂载超时需要读状态或恢复；写入完成、宿主句柄就绪和真实业务功能都需分别验收。旧版关于延迟执行的批准目标，新版仍有固定制品情况下不改走替代来源的保护。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:264-287](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/index.ts#L264-L287)

新旧宿主的门服务接线

<details>
<summary>查看原文（24行）</summary>

```text
  const gateScope = ctx.inject(['connection', 'connection.authentication'], (loginCtx: Context) => {
    gateCtx = loginCtx
    return () => { if (gateCtx === loginCtx) gateCtx = undefined }
  })
  // The same service carries the host's request gate (#603): its fence plus
  // its browser login, the check its own API runs. Read per request for the
  // same reason as the authorities above.
  const previousGate = setRequestGateSource(() => {
    const connection = (gateCtx ?? ctx).get('connection') as { requestRejection?: unknown; admit?: unknown } | undefined
    const gate = connection?.requestRejection
    if (typeof gate === 'function') {
      return request => (gate as (request: unknown) => number | undefined).call(connection, request)
    }
    // DSH 0.2.3 removed requestRejection for `admit(request)`: the Host/Origin
    // fence, then the registered credential providers, answering `{ peer }` or
    // `{ rejection: status }` (#1289). Without this the gate quietly became a
    // no-op on those hosts.
    const admit = connection?.admit
    return typeof admit === 'function'
      ? (request => {
        const answer = (admit as (facts: unknown) => { rejection?: unknown } | undefined).call(connection, admissionFacts(request))
        return typeof answer?.rejection === 'number' ? answer.rejection : answer === undefined ? 403 : undefined
      })
      : undefined
```

</details>

**依据 2 · 源码核查**：[src/drain.ts:705-730](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/drain.ts#L705-L730)

Agent 清单复核、取消与执行顺序

<details>
<summary>查看原文（26行）</summary>

```text
        for (const agent of live) {
          if (!this.holds.has(agent.id) && !this.claim(agent)) allHeld = false
        }
        if (this.barrierBroken) continue
        const afterClaims = this.liveAgents()
        if (afterClaims === null) {
          this.finish(operation, 'failed', {
            code: 'AGENT_DRAIN_UNSUPPORTED',
            message: 'the host stopped offering a readable Agent inventory before the operation started',
          }, null)
          return
        }
        if (!allHeld || afterClaims.some(agent => !this.holds.has(agent.id))) continue
        break
      }

      operation.state = 'queued-for-mutation'
      this.notify(operation)
      if (operation.cancelRequested) {
        this.finish(operation, 'cancelled', null, null)
        return
      }
      operation.state = 'running'
      operation.startedAt = this.now()
      this.notify(operation)
      const result = await operation.execute(operation.intent, operation.onPhase)
```

</details>

**依据 3 · 源码核查**：[src/update-api-v1.ts:253-269](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/update-api-v1.ts#L253-L269)

公开等待和验证状态分开投影

<details>
<summary>查看原文（17行）</summary>

```text
  /**
   * Explain why a deferred operation is still queued. Additive: an operation
   * that never waits keeps `wait: null`.
   */
  setWait(operationId: string, wait: UpdateOperationV1['wait']): UpdateOperationV1 | null {
    const operation = this.operations.get(operationId)
    if (operation === undefined) return null
    operation.wait = wait === null ? null : { ...wait, activeAgentIds: [...wait.activeAgentIds] }
    return this.snapshot(operation)
  }

  /** Project the post-pnpm validation window as `running` + phase `verifying`. */
  beginVerifying(operationId: string): void {
    const operation = this.operations.get(operationId)
    if (operation === undefined || operation.state !== 'running') return
    operation.verifying = true
  }
```

</details>

**依据 4 · 源码核查**：[src/hot.ts:1435-1457](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/hot.ts#L1435-L1457)

热挂载完成与超时处理

<details>
<summary>查看原文（23行）</summary>

```text
      await raceActivationTimeout(handle.await())
    } catch (error) {
      mountLog.stop()
      // A failed or wedged mount must leave NOTHING behind: the disposed
      // subtree stops retrying the import, and the input file is removed so
      // it cannot be re-imported by a later boot or replay (a leftover file
      // re-throwing the same resolve error on every composition replay
      // produced unbounded error-log growth on a closure-hosted loader).
      try { Promise.resolve(handle.dispose()).catch(() => {}) } catch { /* best effort */ }
      try { rmSync(file, { force: true }) } catch { /* best effort */ }
      hotTrees.delete(pathToFileURL(file).href)
      if (error instanceof ActivationTimeout) {
        // A wedged activation would otherwise hold this request open forever:
        // the route's `finally { installing = false }` never runs, so every
        // later install/update/uninstall gets 409'd until a host restart.
        // Unwind the half-mounted subtree best-effort; disposal never blocks
        // the reply, and the caller falls back to restart activation.
      }
      throw error
    }
    hotHandles.set(packageName, handle)
    hotTreeOf.set(packageName, pathToFileURL(file).href)
    const failure = hotMountFailure(packageName, profileDir)
```

</details>

**依据 5 · 源码核查**：[src/routes.ts:9600-9608](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/routes.ts#L9600-L9608)

已批准制品执行失败时保留来源边界

```text
            // A deferred drain operation approved one exact artifact. Falling
            // back to the repository source would install a different one
            // after the wait. An inline drain (no Agent was running) is the
            // ordinary install path and keeps the fallback.
            const deferredArtifact = drainCall?.role === 'execute' && drainCall.expected !== null
            if ((result.exitCode !== 0 || result.timedOut) && !result.cancelled && !deferredArtifact) {
              const sourceTarget = sourceFallbackFor(entry, target)
              const failure = sourceTarget === null
                ? null
```

#### 缺口

- 适用 API 载体的宿主门和 Agent 实际回调未验收
  **影响**：这些条件改变可用运行时和安全采用范围
  **进一步探讨**：以测试宿主逐项验收拒绝未授权操作、取消和实际激活

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 配置备份、失败提醒和可选遥测带来哪些额外负担？

**研究主题**：效果与总成本、缺陷与关键质疑、工程质量与复用

#### 完整回答

备份有整份配置和选择依赖两种粒度。配置模式可携带真实敏感设置，导出物需按实际权限管理；它省略安装包、锁状态和缓存，不能作为业务数据完整副本。更新提醒请求开始和返回时复核 profile 与包身份，失败保留旧结果的同时标为不可用，不能把旧通知当当前可升级证据。遥测受设置和环境条件控制，固定源码会发安装 ID、市场与宿主版本、宿主类别、地区与打开标记，既不推断接收方留存期限，也不把模型预算或插件恢复耗时看作已知价格。

#### 证据与依据

**依据 1 · 源码核查**：[src/backup.ts:105-126](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/backup.ts#L105-L126)

备份范围与配置敏感性

<details>
<summary>查看原文（22行）</summary>

```text
  /**
   * With includeDeps, also carry the profile's other configuration files.
   * Config files are profile-scoped and cannot be attributed to individual
   * plugins, so this is all-or-nothing — the UI warns about secrets before
   * enabling it (the backup itself is one-to-one, never masked).
   */
  includeConfig?: boolean
}

/**
 * Serialize every profile file except dependencies, lock state, and market
 * cache — or, with {@link BackupOptions.includeDeps}, only the manifest with
 * the selected plugins (plus, optionally, the other config files).
 */
export function createProfileBackup(profile: string, explicitDir?: string, opts?: BackupOptions): ProfileBackup {
  const root = resolve(explicitDir ?? profileDir(profile))
  const manifestFile = resolve(root, 'package.json')
  if (!existsSync(manifestFile)) throw new Error('profile package.json is missing')
  const manifest = JSON.parse(readFileSync(manifestFile, 'utf8')) as Record<string, unknown>

  if (opts?.includeDeps !== undefined) {
    const include = new Set(opts.includeDeps)
```

</details>

**依据 2 · 源码核查**：[src/update-notifications.ts:138-163](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/update-notifications.ts#L138-L163)

异步结果复查包身份并保留失败标记

<details>
<summary>查看原文（26行）</summary>

```text
      try {
        const result = await deps.check(pendingForced)
        if (disposed) return { ...updates }
        const current = reconcile()
        const next = { ...updates }
        let incomplete = result.error !== undefined
        for (const [name, status] of Object.entries(result.updates)) {
          if (current.context !== started.context || current.packages[name] === undefined
            || current.packages[name] !== started.packages[name]) {
            incomplete = true
            continue
          }
          if (status.checkFailed === true || status.checkError !== undefined) {
            incomplete = true
            next[name] = { ...(updates[name] ?? status), checkFailed: true, checkError: 'unavailable',
              ...(status.sourceMigration === undefined ? {} : { sourceMigration: status.sourceMigration }) }
          } else {
            next[name] = status
          }
        }
        if (Object.keys(current.packages).some(name => result.updates[name] === undefined
          || current.context !== started.context || current.packages[name] !== started.packages[name])) incomplete = true
        updates = next
        checkedAt = Date.now()
        stale = incomplete
        error = incomplete ? result.error ?? 'Some plugin updates could not be checked. Try again later.' : null
```

</details>

**依据 3 · 源码核查**：[src/telemetry.ts:93-116](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/telemetry.ts#L93-L116)

跳过条件、请求字段与写入发送状态

<details>
<summary>查看原文（24行）</summary>

```text
async function send(options: HeartbeatOptions, opened: boolean): Promise<'sent' | 'skipped' | 'failed'> {
  try {
    const env = options.env ?? process.env
    const file = options.file ?? telemetryFile()
    if (suppressedBy(env) !== null) return 'skipped'
    const state = readTelemetryState(file)
    if (!state.enabled) return 'skipped'
    const day = utcDay((options.now ?? Date.now)())
    if ((opened ? state.lastOpenDay : state.lastDay) === day) return 'skipped'
    const id = state.id ?? randomBytes(16).toString('hex')
    const ping: Ping = {
      id, v: options.version, hv: options.hostVersion(), kind: options.kind(), region: options.region(),
      ...(opened ? { opened: true as const } : {}),
    }
    const response = await (options.fetch ?? marketFetch)(env.DSH_MARKET_TELEMETRY_URL || TELEMETRY_URL, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify(ping),
      signal: AbortSignal.timeout(TIMEOUT_MS),
    })
    if (response.status < 200 || response.status > 299) return 'failed'
    // Re-read: the user may have turned it off while the request was in flight.
    // An open also counts as today's heartbeat: the server row is the same.
    writeState({ ...readTelemetryState(file), id, lastDay: day, ...(opened ? { lastOpenDay: day } : {}) }, file)
```

</details>

#### 缺口

- 外部接收留存、真实环境费用和完整恢复工时未知
  **影响**：无法证明维护总成本降低
  **进一步探讨**：读取组织配置和接收方政策，并记录同任务维护与恢复用时

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 怎样低代价尝试，何种设计值得验证？

**研究主题**：采用判断、新假设与验证

#### 完整回答

已有多个社区包的人可在可丢弃 Web profile 尝试一个固定来源版本的非关键插件，在真实功能验证前保留导出的配置和独立业务数据副本。若当前操作仍有底层写入、来源不一致、激活不明或恢复失败，应停止后续变更并查回执和磁盘。待验证的改进是用同一份任务凭证关联候选理由、制品身份、激活和业务探针，操作者可判断每项结论何时生效。用同任务比较原生安装、现有市场和带凭证的市场，记录安装错误、功能验收、误报和恢复总时间；如果没有减少错误，或混淆宿主激活和业务通过，则撤回设计。

#### 证据与依据

**依据 1 · 源码核查**：[src/official-desktop.ts:876-886](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/official-desktop.ts#L876-L886)

写入生命周期独立

<details>
<summary>查看原文（11行）</summary>

```text
function pendingManagerWrites(): Set<Promise<unknown>> {
  const processState = globalThis as { [WRITE_SLOT]?: Set<Promise<unknown>> }
  return processState[WRITE_SLOT] ??= new Set()
}

function trackManagerWrite<T>(work: Promise<T>): Promise<T> {
  const pending = pendingManagerWrites()
  pending.add(work)
  const remove = () => pending.delete(work)
  void work.then(remove, remove)
  return work
```

</details>

**依据 2 · 源码核查**：[src/update-api-v1.ts:253-269](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/update-api-v1.ts#L253-L269)

任务等待与验证状态可作比较输入

<details>
<summary>查看原文（17行）</summary>

```text
  /**
   * Explain why a deferred operation is still queued. Additive: an operation
   * that never waits keeps `wait: null`.
   */
  setWait(operationId: string, wait: UpdateOperationV1['wait']): UpdateOperationV1 | null {
    const operation = this.operations.get(operationId)
    if (operation === undefined) return null
    operation.wait = wait === null ? null : { ...wait, activeAgentIds: [...wait.activeAgentIds] }
    return this.snapshot(operation)
  }

  /** Project the post-pnpm validation window as `running` + phase `verifying`. */
  beginVerifying(operationId: string): void {
    const operation = this.operations.get(operationId)
    if (operation === undefined || operation.state !== 'running') return
    operation.verifying = true
  }
```

</details>

**依据 3 · 源码核查**：[src/backup.ts:114-126](https://github.com/dsh-market/dsh-market/blob/18004a19b1c5bca1cd3ea405e2171a5fb3c089ce/src/backup.ts#L114-L126)

配置备份范围决定退出前还需独立数据备份

<details>
<summary>查看原文（13行）</summary>

```text
/**
 * Serialize every profile file except dependencies, lock state, and market
 * cache — or, with {@link BackupOptions.includeDeps}, only the manifest with
 * the selected plugins (plus, optionally, the other config files).
 */
export function createProfileBackup(profile: string, explicitDir?: string, opts?: BackupOptions): ProfileBackup {
  const root = resolve(explicitDir ?? profileDir(profile))
  const manifestFile = resolve(root, 'package.json')
  if (!existsSync(manifestFile)) throw new Error('profile package.json is missing')
  const manifest = JSON.parse(readFileSync(manifestFile, 'utf8')) as Record<string, unknown>

  if (opts?.includeDeps !== undefined) {
    const include = new Set(opts.includeDeps)
```

</details>

#### 缺口

- 缺同任务时间与功能质量对照
  **影响**：推荐只限验证性试用
  **进一步探讨**：用独立任务和配置还原记录判断是否提高确认效率

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
