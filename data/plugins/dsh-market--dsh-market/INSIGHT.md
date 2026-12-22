# DSH 插件市场

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[be75b05](https://github.com/dsh-market/dsh-market/tree/be75b0522dad9c6d3e44f977c625500ab709954e)

<!-- BEGIN META -->
[![GitHub ★ 15,225](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=15%2C225&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-market/dsh-market) [![npm 30d 1,128,364](https://img.shields.io/static/v1?label=npm+30d&message=1%2C128%2C364&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket) [![最新发布 2026-12-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)
<!-- END META -->

> **功能**：在 DeepSeek Harness 内浏览并检索社区插件、安装和更新包，管理 profile 配置备份与更新提醒。

> **亮点**：[Q03](#research-q03) 所示的 Desktop 子包处理能保留选择的分支及组件路径，并在宿主称已装时回查真正的依赖身份。[Q04](#research-q04) 核对了回执、配置组合和恢复信号的不同含义，便于管理者定位写入停在哪一步。 对聊天中的安装提议，市场还能重新查目录再提交安装，省去手工复制地址的步骤。[Q02](#research-q02)

> **主要限制**：[Q02](#research-q02) 的卡片只确认目录命中，运行效果仍要另验。Desktop 移除后重装可能中断，等待截止时写入也可能仍在进行。[Q03](#research-q03) [Q04](#research-q04) 备份恢复会合并依赖并保留组织指定版本，无法保证还原原环境。[Q05](#research-q05)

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
  - [Q01 · 市场接入哪个宿主和 profile，服务缺失时什么还可用？](#detail-section-11)
  - [Q02 · 市场怎样筛出候选，兼容信息与模型建议各能说明什么？](#detail-section-12)
  - [Q03 · Desktop 如何保留 GitHub 子包的分支来源及更新目标？](#detail-section-13)
  - [Q04 · 停止等待、写入和激活如何分别判断？](#detail-section-14)
  - [Q05 · 备份、更新提醒与可选遥测怎样影响成本和退路？](#detail-section-15)
  - [Q06 · 应如何试用，什么状态证据能改变采用判断？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多个社区插件的 DSH 管理者，需要在包变更前后核对候选来源、目标 profile 及激活结果。[Q01](#research-q01)

手工流程需要在目录、制品与宿主管理入口之间核对来源，再读取 profile 依赖及实际激活结果。对已由组织固定来源且极少更新的包，集中发现的增量有限。[Q02](#research-q02) [Q06](#research-q06)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 市场浏览与检索 | 比较目录候选及兼容声明 | 声明缺失会保留未知 |
| AI 查找 | 依据请求筛选并解释候选 | 需要宿主模型，受召回集合限制 |
| 安装与更新 | 将明确来源交给实际 profile 管理 | Desktop 路线取决于包管理服务，回执与激活需分别确认 |
| 配置备份与恢复 | 保存或回退 profile 配置 | 未覆盖完整依赖与运行状态 |
| 更新提醒 | 在满足条件时提示可处理的变更 | 提示需要重新确认来源和写入条件 |
| 聊天安装卡片 | 将提议重新匹配到目录后交给安装路由 | 需要宿主卡片服务和市场桥接器，仍需核对激活 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Cordis、webServer 和 loader | 市场路由需要 | 装载服务和读取当前组合 | 路由不开启 |
| DSH Web 的设置槽、locale 与 theme | 图形入口需要 | 显示市场和提示文字 | 相应界面不能按源码路径挂载 |
| 官方 Desktop pluginManager | Desktop 写入需要 | 让宿主管理器写包和组合 | 等待服务或拒绝操作 |
| 目录、目标制品或可用缓存 | 发现与变更分别依赖 | 确认来源和实际安装目标 | 查询不全或安装失败 |
| DSH 已选模型及凭据 | AI 查找才需要 | 重排及解释候选 | AI 查找停用，仍可浏览目录 |
| actionCards 服务 | 聊天卡片需要 | 注册安装提议处理器 | 不提供该卡片路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 接入独立 profile | 维护者检查市场挂载及管理目标 | 设置出现且诊断能指出预期 profile |
| 选一个非关键包 | 维护者检查来源、版本和兼容要求 | 解析后的目标与选择一致，未知兼容另记 |
| 请求写入 | 市场按 profile 路线委托宿主 | 核对安装回执、清单和有效组合，超时先回读 |
| 确认功能 | 维护者运行一个代表性任务 | 同一目标版本完成任务；失败时隔离该 profile 并保留之前的运行环境 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 需宿主、依赖和制品下载，金额未知 | 安装市场并核对 profile | Desktop 与普通路径不同 |
| 持续使用 | 目录请求，AI 查找额外消耗模型额度 | 核对来源、兼容性、更新目标 | 格式异常可多请求一次，频率未知 |
| 失败恢复 | 可能重新下载制品，资源量未知 | 等待收敛、检查配置和功能，必要时重启 | 配置备份有范围，耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 发现与候选筛选 | 结构化兼容声明与候选召回 | 相对人工检索准确度 |
| 更新来源核对 | Desktop 子包身份和 ref 保留有实际代码 | 所有宿主均接受该制品 |
| 恢复判断 | 回执、组合与在途写入有独立状态 | 给定故障下的恢复时长和成功率 |

> **思考**：[Q02](#research-q02) 的卡片只确认目录命中，运行效果仍要另验。Desktop 移除后重装可能中断，等待截止时写入也可能仍在进行。[Q03](#research-q03) [Q04](#research-q04) 备份恢复会合并依赖并保留组织指定版本，无法保证还原原环境。[Q05](#research-q05)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q03](#research-q03) 所示的 Desktop 子包处理能保留选择的分支及组件路径，并在宿主称已装时回查真正的依赖身份。[Q04](#research-q04) 核对了回执、配置组合和恢复信号的不同含义，便于管理者定位写入停在哪一步。 对聊天中的安装提议，市场还能重新查目录再提交安装，省去手工复制地址的步骤。[Q02](#research-q02)

将包来源对应到具体组件路径和配置身份使同仓多包可区分。把主机拒绝、已落盘未激活及写入仍在途分别保留，可避免把同一个后台状态变成不同的恢复动作。[Q03](#research-q03) [Q04](#research-q04) 复用安装路由使卡片和页面共享安装判据，移植时仍要重新适配宿主服务、目录身份和重启信号。恢复流程逐文件替换，无法把后续包安装与文件写入视作同一次原子操作。[Q02](#research-q02) [Q05](#research-q05)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的卡片只确认目录命中，运行效果仍要另验。Desktop 移除后重装可能中断，等待截止时写入也可能仍在进行。[Q03](#research-q03) [Q04](#research-q04) 备份恢复会合并依赖并保留组织指定版本，无法保证还原原环境。[Q05](#research-q05)

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立的 Web profile 选一个已能手工安装的非关键插件。分别检查目录来源、依赖写入和重启后的核心功能。使用 Desktop 时先确认宿主的包管理服务和实际目录。出现回执不明确时暂停追加变更，待证据收敛再退出测试 profile。[Q03](#research-q03) [Q04](#research-q04) [Q06](#research-q06)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已有贡献为固定源码支持的入口组合、来源校验及操作状态处理。流程收益和状态证据整合假设待验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、tsconfig.json、tsdown.config.ts、src/client/index.ts、src/index.ts、src/routes.ts、src/discovery-compatibility.ts、src/find-plugin.ts、src/updates.ts、src/official-desktop.ts、src/drain.ts、src/backup.ts、src/update-notifications.ts、src/telemetry.ts、src/action-cards.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：以运行管理、来源识别、候选查找、配置恢复及遥测为范围。效果、实际运行依赖、外部服务可用性与用户反馈未测。
- 下一步：用同一固定制品对照市场和手工操作，独立核对选中的来源、profile 清单、宿主加载状态和任务结果；另给一次无回执场景，记录收敛前有没有重复变更。

**分析版本**

- **仓库**：[dsh-market/dsh-market](https://github.com/dsh-market/dsh-market)
- **版本号**：1.88.8（[固定提交 be75b05](https://github.com/dsh-market/dsh-market/tree/be75b0522dad9c6d3e44f977c625500ab709954e)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 的回执与激活分层提示一个待验证方向。把目标来源、宿主写入回执和重启后的功能核验保存在同一记录，或能减少无回执时的误重试。按 [Q06](#research-q06) 用同一制品比较正常和无回执路径，若状态仍难区分或核验增加耗时则放弃该假设。

用同一固定制品对照市场和手工操作，独立核对选中的来源、profile 清单、宿主加载状态和任务结果；另给一次无回执场景，记录收敛前有没有重复变更。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2612 | — | — | 35252 |
| .js | source | 2 | 29826 | 26742 | 4834 | — |
| .mjs | source | 20 | 3301 | 2518 | 643 | — |
| .ts | source | 126 | 65394 | 43493 | 19265 | — |
| .tsx | source | 38 | 14951 | 12116 | 2471 | — |
| .ts | test | 166 | 72381 | 56131 | 11660 | — |
| .tsx | test | 23 | 20643 | 17351 | 2017 | — |
| .md | test | 1 | 15 | — | — | 120 |
| .js | example | 11 | 361 | 178 | 163 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-22），可前往 [GitHub Issues](https://github.com/dsh-market/dsh-market/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护多个 DSH 插件的人能否在明确的 profile 和安装来源边界内，更可控地完成发现、安装、更新和故障恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 市场接入哪个宿主和 profile，服务缺失时什么还可用？

**研究主题**：场景与需求、依赖、兼容与流程

#### 完整回答

市场适合在 DSH 图形界面内反复管理多个社区包的人。合格的管理操作需要能从目录候选找到一个具体包，并确认操作落在目标 profile。包补丁将 dshmarket 放进 profile，Web 客户端把市场挂到设置槽；宿主端 apply 先等 webServer 和 loader。显式配置或启动器指向 Desktop 时接入 Desktop 的 pluginManager，且启动器目录只跟随同名 profile。普通路径采用配置、启动器、命令行参数、web 的优先顺序，只有未另行配置才继承启动器目录。依赖尚未出现时不能凭挂载推断操作可用，尤其不能把图形入口可见当作 Desktop 包管理器可写。常规 Web 请求通过路由入口准入并在读取请求体后复核，Desktop 路由走自己的宿主分支。 客户端会先检查必需的界面控件，缺失时直接退出。具备对应插槽时还可注册插件页入口。聊天命令另需 commands，配置关闭该命令不等于关闭整个市场。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:48-82](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/package.json#L48-L82)

发布清单把补丁和双端入口放入可分发范围

<details>
<summary>查看原文（35行）</summary>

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
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "files": [
    "assets/logo.svg",
    "locale",
    "lib",
    "client",
    "UPDATE-API-V1.md",
    "cordis.patch.yml",
    "LICENSE"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/cordis.patch.yml#L1-L4)

将市场包插入宿主组合

```text
# dsh bundle patch: inserts this plugin into a profile's layer stack.
- insert:
    - id: dsh-market
      name: 'dshmarket'
```

**依据 3 · 源码核查**：[src/client/index.ts:269-286](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/client/index.ts#L269-L286)

设置插槽实际注册市场入口

<details>
<summary>查看原文（18行）</summary>

```text
  const sectionGate = createSectionGate(() => {
    const off = ctx.slots.register({
      name: 'settings.section',
      id: 'market',
      order: 40,
      label: () => t('nav'),
      locale: NS,
      inject: () => ({ t }),
    }, (ownerProps: { preferredSubsectionId?: string; renderFactorySlot?: RenderFactorySlot } = {}) => h(
      SettingsNoticeFrame,
      { t, entries, hostNavigation },
      buildMarketElement({ ...ownerProps, surface: 'settings' }) as ReactNode,
    ))
    // `slots.register` may not hand back a disposer on every host; the gate
    // needs one regardless, so the absence becomes a no-op rather than a
    // silently unretractable entry.
    return typeof off === 'function' ? off as () => void : () => {}
  })
```

</details>

**依据 4 · 源码核查**：[src/index.ts:352-367](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/index.ts#L352-L367)

宿主服务注入和启动 profile 线索

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx: Context, config?: Config): void {
  ctx.inject(['webServer', 'loader'], (hostCtx: Context) => {
    const host = hostCtx as unknown as MarketEffectHost
    // Before any branch mounts: policy resolution and host-version detection
    // both need their launcher/config inputs ready before routes serve traffic.
    host.effect(() => useConfigPolicyPath(valueOf(config?.policy)), 'dsh-market: config policy path')
    host.effect(() => useLauncherInstallAnchor(ctx), 'dsh-market: launcher install anchor')
    const desktopProfiles = ctx.get('desktopProfiles') as DesktopProfilesLike | undefined
    if (desktopProfiles === undefined) {
      // An explicit `profile:` in cordis.yml is the operator speaking and
      // still wins; the launcher's own answer comes next, and only then the
      // flag-and-default guesswork. The launcher's directory rides along with
      // its name, and never with somebody else's.
      const profileContext = ctx.get('profileContext') as ProfileContextLike | undefined
      const launched = launchedProfile(profileContext)
      // The official Electron app owns this profile. Its CLI refuses
```

</details>

**依据 5 · 源码核查**：[src/index.ts:386-406](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/index.ts#L386-L406)

Desktop 目标和管理器选择

<details>
<summary>查看原文（21行）</summary>

```text
      const configuredDesktop = configured !== undefined && configured.toLowerCase() === 'desktop'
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
```

</details>

**依据 6 · 源码核查**：[src/index.ts:478-492](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/index.ts#L478-L492)

普通路径的 profile 选择

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 7 · 源码核查**：[src/routes.ts:4016-4058](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L4016-L4058)

普通 Web 路由准入与读取后复核

<details>
<summary>查看原文（43行）</summary>

```text
  const enforceHostGate = config.desktopHost !== true
  // Every dispose the host hands back is recorded as it arrives, so a later
  // registration that throws can undo the ones before it: `webServer.register`
  // fails when another plugin already owns the path, and by then the routes
  // registered earlier have no other owner (#1309).
  const settledRoutes: (() => void)[] = []
  const registerRoute = (route: Parameters<WebServerService['register']>[0]): (() => void) => {
    const handler = route.handler
    const dispose = enforceHostGate
      ? host.webServer.register({
          ...route,
          handler: (request: IncomingMessage, response: ServerResponse) => {
            if (refuseUnadmitted(request, response)) return
            return handler(request, response)
          },
        })
      : host.webServer.register(route)
    settledRoutes.push(dispose)
    return dispose
  }

  type AdmittedRead<T> = { ok: true; value: T } | { ok: false }

  const readAdmittedRawBody = async (
    request: IncomingMessage,
    response: ServerResponse,
    maxBytes: number,
    options?: ReadBodyOptions,
  ): Promise<AdmittedRead<Buffer>> => {
    let raw: Buffer
    try {
      raw = await readRawBody(request, maxBytes, options)
    } catch (error) {
      if (error instanceof RequestBodyTimeoutError) {
        sendBodyTimeout(request, response)
        return { ok: false }
      }
      throw error
    }
    if (!internalReplays.has(request) && enforceHostGate && refuseUnadmitted(request, response)) {
      return { ok: false }
    }
    return { ok: true, value: raw }
```

</details>

**依据 8 · 源码核查**：[src/client/index.ts:132-145](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/client/index.ts#L132-L145)

必要控件不可用时提前终止注册

<details>
<summary>查看原文（14行）</summary>

```text
export function apply(ctx: MarketClientContext): void {
  // Older hosts resolve the primitives module but lack the rc.6 exports the
  // market renders with. Skip registration (market simply absent from the
  // settings list) rather than throwing mid-render and blanking the dialog.
  // Icons are different (#671): 0.1.7 renamed …14/…16 to weight names with no
  // alias. icons.ts accepts either spelling and skips a missing glyph so the
  // next rename costs one icon, not the whole page — do not fold icon gaps
  // into this hard disable.
  const mod = primitives as unknown as Record<string, unknown>
  const gaps = missingPrimitives(mod)
  if (gaps.length > 0) {
    console.warn('[dsh-market] host ui-primitives missing ' + gaps.join(', ') + ' — market section disabled (dsh web >= 0.1.0-rc.6 required)')
    return
  }
```

</details>

**依据 9 · 源码核查**：[src/client/index.ts:543-553](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/client/index.ts#L543-L553)

宿主提供插件页插槽时可注册额外入口

<details>
<summary>查看原文（11行）</summary>

```text
  pluginsTabCtx.slots.inject('settings.plugins.tab', () => pluginsTabCtx.slots.register({
    name: 'settings.plugins.tab',
    id: NS,
    order: 60,
    label: () => t('nav'),
    locale: NS,
    inject: () => ({ t }),
  }, () => h(SettingsCard, { t, locale: ctx.locale, sidebar, entries, onRemoved: retire })))

  // The Plugins page tab itself (#1015). Its registration now lives behind
  // `pluginsTabGate` above; this only tells the controller the slot exists,
```

</details>

**依据 10 · 源码核查**：[src/index.ts:583-615](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/index.ts#L583-L615)

卡片和命令采用独立的可选服务注册

<details>
<summary>查看原文（33行）</summary>

```text
  // Native DSH Action Cards (0.2.2+ / 0.2.3-alpha): lets the assistant offer a
  // clickable community-plugin install card below answers with persistent
  // decision state. Optional nested inject so older hosts ignore it silently.
  ctx.inject(['actionCards'], (cardsCtx: Context) => {
    const actionCards = (cardsCtx as unknown as { actionCards?: ActionCardsServiceLike }).actionCards
    if (typeof actionCards?.register !== 'function') return
    ;(cardsCtx as unknown as MarketEffectHost).effect(
      () => registerMarketActionCards(actionCards, { loadRegistry: () => loadRegistry() }),
      'dsh-market: action cards',
    )
    cardsCtx.inject(['skills'], (skillsCtx: Context) => {
      const skills = (skillsCtx as unknown as { skills?: SkillsServiceLike }).skills
      if (skills === undefined) return
      ;(skillsCtx as unknown as MarketEffectHost).effect(
        () => registerMarketActionCardSkill(actionCards, skills),
        'dsh-market: action card skill',
      )
    })
  })

  // `/find-plugin` in the chat. Only hosts that ship the command registry
  // (dsh-commands) offer it; on an older host this never runs and nothing
  // else depends on it. `findPluginCommand: false` opts out of it entirely,
  // for operators who keep the slash menu short; the market's own AI search is
  // unaffected.
  if (valueOf(config?.findPluginCommand) === false) return
  ctx.inject(['commands'], (commandsCtx: Context) => {
    const commands = (commandsCtx as unknown as { commands: CommandsServiceLike }).commands
    ;(commandsCtx as unknown as MarketEffectHost).effect(
      () => registerFindPlugin(commands, () => loadRegistry(), modelAccess()),
      'dsh-market: /find-plugin command',
    )
  })
```

</details>

**依据 11 · 源码核查**：[package.json:1-9](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/package.json#L1-L9)

市场的自述、版本及主模块

```text
{
  "name": "dshmarket",
  "description": "Visual plugin market inside DeepSeek Harness — browse, search, and one-click install community plugins. · DSH 可视化插件市场：逛一逛，点一下，装好。",
  "version": "1.88.8",
  "icon": "assets/logo.svg",
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "license": "MIT",
```

**依据 12 · 源码核查**：[tsconfig.json:8-12](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/tsconfig.json#L8-L12)

服务端源码与输出目录

```text
    "moduleResolution": "bundler",
    "outDir": "lib",
    "rootDir": "src",
    "declaration": true,
    "declarationDir": "lib/types",
```

**依据 13 · 源码核查**：[tsdown.config.ts:36-43](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/tsdown.config.ts#L36-L43)

客户端打包入口

```text

export default defineConfig({
  entry: { client: 'src/client/index.ts' },
  // The published artifact location: package.json exports "./client" points
  // at client/client.js, so the bundle lands there directly.
  outDir: 'client',
  format: 'cjs',
  platform: 'browser',
```

#### 缺口

- 同版本 Web 与 Desktop 各发行载体的能力清单未实测。
  **影响**：影响能否在操作前获得管理器和设置入口。
  **进一步探讨**：在各自独立 profile 记录实际入口、profile 名、目录和只读包列表。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 市场怎样筛出候选，兼容信息与模型建议各能说明什么？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

兼容判定从清单读取 peer 及部分与宿主同一发布节奏的普通依赖，再与已识别宿主版本比较。任一声明不满足时为不兼容，全部得到肯定时才是兼容，缺宿主版本或无声明保留未知。宿主 API 在所用路径上是否完整、插件能否启动及核心任务结果仍要独立核对。AI 查找先按请求词召回并排除已授权输入中的已装项，再请求所选模型，最终只从召回白名单取结果。无模型或凭据错误会停在模型路径，格式无法解析时再发一次完整指令；因此格式恢复会增加一次调用，也无法找回第一步遗漏的候选。普通目录检索及目标插件 README 仍是人工核查入口。模型给出的理由适合排序和解释线索，需回到包来源和宿主能力判断。 另一个入口是宿主提供 actionCards 时的聊天安装卡片。点击后会重新按名称查目录，桥接器不可用、目录读取失败或名称未命中时拒绝，已装则单独返回。市场把目录中的地址交给内部安装路由，要求 HTTP 成功且业务结果为真，并传回重启提示。与照抄聊天中的安装地址相比，它把来源选择限制在当前目录内。目录命中仍不能保证制品可信或安装后能执行任务。

#### 证据与依据

**依据 1 · 源码核查**：[src/discovery-compatibility.ts:322-344](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/discovery-compatibility.ts#L322-L344)

只将已知宿主同发布线依赖纳入，显式区分未知

<details>
<summary>查看原文（23行）</summary>

```text
    // dsh-credentials as ordinary dependencies at `^0.1.0-rc.5` over a
    // 0.2.2-rc.1 runtime — which the peer-only check could not see.
    // Still only the lockstep line: the range is judged against the DSH
    // version, and cordis (4.x) / schemastery (3.x) are not on it — a plugin
    // that depends on `@deepseek-ai/cordis@^4` would otherwise read as
    // incompatible with every host.
    if (!hostPackages.has(name) || !/^@deepseek-ai\/dsh(?:-|$)/.test(name)) continue
    declarations.push({ kind: 'dependency', package: name, range: declared })
  }
  const requirement = displayRequirement(declarations)
  if (declarations.length === 0) {
    return { status: 'unknown', basis: 'undeclared', requirement: null, declarations: [] }
  }
  if (hostVersion === null) {
    return { status: 'unknown', basis: 'manifest', requirement, declarations }
  }
  const outcomes = declarations.map(item => declarationResult(item, hostVersion))
  const status: HostCompatibilityStatus = outcomes.some(item => item === false)
    ? 'incompatible'
    : outcomes.every(item => item === true)
      ? 'compatible'
      : 'unknown'
  return { status, basis: 'manifest', requirement, declarations }
```

</details>

**依据 2 · 源码核查**：[src/find-plugin.ts:379-413](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/find-plugin.ts#L379-L413)

凭据错误与格式重试分别处理，选择限制在候选 ID

<details>
<summary>查看原文（35行）</summary>

```text
  }
  const attempt = async (userText: string): Promise<void> => {
    try {
      await callModel(userText)
    } catch (error) {
      const code = errorCode(error)
      if (code === 'MISSING_CREDENTIAL' || code === 'INVALID_CREDENTIAL') throw new FindPluginError('no-model', NO_MODEL)
      const reason = error instanceof Error ? error.message : String(error)
      throw new FindPluginError('model-failed', `模型这次没有回答（${reason}）。请稍后重试，或换一个模型。 / The model did not answer (${reason}). Try again, or switch models.`)
    }
  }
  const byId = new Map(options.candidates.map(({ plugin }, index) => [candidateId(index), plugin]))
  const allowed = new Set(byId.keys())
  const read = (): ReturnType<typeof parsePickReply> =>
    // Out of budget before the answer: the thinking often already holds it.
    text.trim() === '' && reasoning !== '' ? parsePickReply(reasoning, allowed, options.max) : parsePickReply(text, allowed, options.max)
  // The instruction rides in the user's message too: a model that reasons
  // before it answers can take the lists for a chat and reply in prose, which
  // is how "AI picks for you" kept failing on thinking models (#1331).
  await attempt(`${prompt.user}\n\n${JSON_ONLY_REMINDER}`)
  let parsed: ReturnType<typeof parsePickReply>
  try {
    parsed = read()
  } catch {
    logEvent('warn', 'find-plugin', `unreadable model reply, asking once more with the full instruction (${String(text.length)} chars, ${String(reasoning.length)} thinking): ${text.slice(0, 300)} … ${text.slice(-200)} | chunks: ${seen.join(' ')}`)
    await attempt(`${prompt.system}\n\n---\n\n${prompt.user}\n\n${JSON_ONLY_REMINDER}`)
    try {
      parsed = read()
    } catch {
      logEvent('warn', 'find-plugin', `unreadable model reply (${String(text.length)} chars, ${String(reasoning.length)} thinking): ${text.slice(0, 300)} … ${text.slice(-200)} | chunks: ${seen.join(' ')}`)
      throw new FindPluginError('model-failed', text.trim() === ''
        ? '模型没有给出回答（可能把输出额度都用在了思考上）。请重试一次，或在 DSH 里换一个模型。 / The model gave no answer (it may have spent its whole output budget thinking). Try again, or switch to another model in DSH.'
        : '模型回答了，但没有按要求的格式，没法整理成结果。请重试一次，或在 DSH 里换一个模型。 / The model replied, but not in the format asked for, so it could not be turned into results. Try again, or switch to another model in DSH.')
    }
  }
```

</details>

**依据 3 · 源码核查**：[src/find-plugin.ts:418-439](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/find-plugin.ts#L418-L439)

请求词召回、已装项排除及模型调用约束

<details>
<summary>查看原文（22行）</summary>

```text
export async function findPlugins(options: {
  request: string
  registry: Registry
  llm: LlmLike | undefined
  selection: ModelSelectionLike | undefined
  /** The user's own plugins, only when they allowed reading them. */
  have?: UserSeeds
  signal?: AbortSignal
}): Promise<FindResult> {
  const request = options.request.trim()
  if (request === '') throw new FindPluginError('empty', USAGE)
  const { llm, registry, selection } = options
  if (!hasModel(llm, selection)) throw new FindPluginError('no-model', NO_MODEL)
  const { have } = options
  const found = recall(registry, extractTerms(request), CANDIDATE_LIMIT, new Set((have?.installed ?? []).map(plugin => plugin.name)))
  const answer = await askForPicks({
    llm: llm!, selection, prompt: buildPickPrompt(request, registry, found, have), candidates: found.candidates,
    max: 5, maxTokens: 6000, ...(options.signal === undefined ? {} : { signal: options.signal }),
  })
  const preferZh = /\p{Script=Han}/u.test(request)
  const picks = answer.picks.map(({ plugin, why }) => toPick(plugin, registry, preferZh, why))
  return { request, intro: answer.intro, picks, model: selection.model, at: new Date().toISOString(), selectionVersion: 2, personalized: have !== undefined }
```

</details>

**依据 4 · 源码核查**：[src/find-plugin.ts:624-649](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/find-plugin.ts#L624-L649)

用户插件个性化由单独同意开关控制

<details>
<summary>查看原文（26行）</summary>

```text
export function consentFile(home: string = resolveDshHome()): string {
  return join(home, 'dsh-market', 'ai-consent.json')
}

export function usesMyPlugins(file: string = consentFile()): boolean {
  try {
    return (JSON.parse(readFileSync(file, 'utf8')) as { useMyPlugins?: unknown }).useMyPlugins === true
  } catch {
    return false
  }
}

export function setUsesMyPlugins(on: boolean, file: string = consentFile()): void {
  mkdirSync(dirname(file), { recursive: true })
  const temp = `${file}.${process.pid}.tmp`
  writeFileSync(temp, JSON.stringify({ useMyPlugins: on }))
  renameSync(temp, file)
}

export interface UserPluginLists { installed: string[]; favorites: string[] }
let readUserPlugins: () => UserPluginLists = () => ({ installed: [], favorites: [] })
/** Set by the routes, which know the active profile. */
export function setUserPluginsReader(next: () => UserPluginLists): void { readUserPlugins = next }

/** The user's own plugins for a search, or undefined when they have not allowed it. */
function allowedSeeds(registry: Registry): UserSeeds | undefined {
```

</details>

**依据 5 · 源码核查**：[src/action-cards.ts:255-300](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/action-cards.ts#L255-L300)

点击时重新读目录，未找到则拒绝，实际安装使用目录 URL

<details>
<summary>查看原文（46行）</summary>

```text
    async act(agent, proposal, verb) {
      if (verb !== 'install') return { status: 'refused', reason: 'unavailable' }
      const bridge = getBridge()
      if (bridge === null) return { status: 'refused', reason: 'unavailable' }

      let registry: Registry
      try {
        registry = await deps.loadRegistry()
      } catch (error) {
        logEvent('warn', 'action-card', `catalog load failed for ${proposal.details.name}: ${error instanceof Error ? error.message : String(error)}`)
        return { status: 'refused', reason: 'unavailable' }
      }
      const entry = resolveCatalogPlugin(registry, proposal.details.name)
      if (entry === undefined) {
        logEvent('warn', 'action-card', `rejected card install not in loaded catalog: ${proposal.details.name}`)
        return { status: 'refused', reason: 'not-in-catalog' }
      }

      const existing = installedKeyOf(bridge.readInstalled(), proposal.details.name, entry)
      if (existing !== undefined) {
        const decision: ActionCardDecisionLike = {
          cardId: proposal.cardId,
          action: MARKET_INSTALL_ACTION,
          phase: 'already-installed',
          data: { name: existing },
        }
        actionCards.record(agent, decision)
        return { status: 'settled', decision }
      }

      actionCards.record(agent, {
        cardId: proposal.cardId,
        action: MARKET_INSTALL_ACTION,
        phase: 'installing',
        data: { name: entry.npm ?? entry.name },
      })

      try {
        const outcome = await bridge.installByUrl(entry.url)
        if (outcome.ok) {
          const decision: ActionCardDecisionLike = {
            cardId: proposal.cardId,
            action: MARKET_INSTALL_ACTION,
            phase: 'installed',
            data: {
              name: entry.npm ?? entry.name,
```

</details>

**依据 6 · 源码核查**：[src/routes.ts:11273-11297](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L11273-L11297)

桥接器读取当前安装清单并调用市场安装路由，按 HTTP 与业务结果判定

<details>
<summary>查看原文（25行）</summary>

```text
  const actionCardBridge: ActionCardBridge = {
    readInstalled: () => readInstalled(config.profile, activeProfileDir),
    installByUrl: async (url: string) => {
      const syntheticSource = {
        headers: { host: '127.0.0.1', origin: 'http://127.0.0.1' },
        socket: { remoteAddress: '127.0.0.1' },
      } as unknown as IncomingMessage
      const { status, payload } = await invokeLegacy('/dsh-market/install', syntheticSource, 'POST', { url })
      const body = (payload !== null && typeof payload === 'object' ? payload : {}) as {
        ok?: unknown; hot?: unknown; restartRequired?: unknown; error?: unknown
      }
      if (status >= 200 && status < 300 && body.ok === true) {
        return {
          ok: true,
          hot: body.hot === true,
          restartRequired: body.restartRequired === true || body.hot === false,
        }
      }
      return {
        ok: false,
        error: typeof body.error === 'string' && body.error !== '' ? body.error : `HTTP ${status}`,
      }
    },
  }
  setActionCardBridge(actionCardBridge)
```

</details>

#### 缺口

- 同一真实查询下的漏召率、推荐有效率和两次模型调用成本未知。
  **影响**：无法计算优于手动检索的任务比例。
  **进一步探讨**：固定目录与一组真实需求，由维护者独立标注可用包，比较目录检索和 AI 候选。
- 未验证目标宿主是否提供卡片服务及确认界面。
  **影响**：无法预期聊天内完成安装的覆盖率。
  **进一步探讨**：在隔离宿主对照已装、未收录和需重启的三个候选并回读实际清单。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · Desktop 如何保留 GitHub 子包的分支来源及更新目标？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

Desktop 安装接受符合该实现条件的 GitHub ref 加子路径，将目标作为一个参数交给宿主管理器。更新目标保留非完整提交的选择器和有效子路径，完整 40 位提交 pin 会在更新目标构造时丢弃；显式 ref 探测不把默认分支包版本直接当所选发布线的答案。Desktop 优先尝试宿主原位更新，但其 Git 判据要求单一完整提交并匹配宿主已列来源；路径选择器不满足该判据。若 installBundle 返回 already-installed，可按仓库和子路径在当前 profile 清单里找唯一的真实包名，记录更新日志后执行移除与重装。匹配不唯一或无法读到上下文时保留宿主拒绝。同样是 GitHub 安装，显式分支＋子包的来源保留和安装身份查找解决的是包选错问题；其传统回退仍会跨过移除窗口，用户应单独核对新安装、配置组合和功能。宿主在预检查阶段以 not-bundle 拒绝时可以退回真实包安装路径，后者仍可能拒绝。 市场自身更新有额外保护。移除正在运行的市场会中断余下步骤，因此能确定注册表包名时走覆盖路径，否则保留拒绝。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:438-466](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L438-L466)

更新目标保留 ref 与受限子路径

<details>
<summary>查看原文（29行）</summary>

```text
function githubUpdateTarget(spec: string): string {
  const fragmentAt = spec.indexOf('#')
  if (fragmentAt === -1) return spec
  const repo = spec.slice(0, fragmentAt)
  let subpath: string | null = null
  let ref: string | null = null
  for (const selector of spec.slice(fragmentAt + 1).split('&')) {
    if (!selector.startsWith('path:/')) {
      // `semver:<range>` selects a release line, so it is preserved for the
      // same reason a branch is.
      const isCommitPin = /^[0-9a-f]{40}$/i.test(selector)
      if (selector !== '' && !isCommitPin) {
        // Two refs in one fragment is not a shape pnpm produces; refuse to
        // guess which one the user meant and fall back to the bare repo.
        if (ref !== null) return repo
        ref = selector
      }
      continue
    }
    const candidate = selector.slice('path:/'.length)
    const valid = /^[A-Za-z0-9_./-]+$/.test(candidate)
      && !candidate.split('/').some(segment => segment === '' || segment === '.' || segment === '..')
    // Multiple path selectors are ambiguous; an invalid selector is never
    // forwarded to the package manager from a hand-edited profile.
    if (subpath !== null || !valid) return repo
    subpath = candidate
  }
  const selectors = [...(ref === null ? [] : [ref]), ...(subpath === null ? [] : [`path:/${subpath}`])]
  return selectors.length === 0 ? repo : `${repo}#${selectors.join('&')}`
```

</details>

**依据 2 · 源码核查**：[src/updates.ts:880-908](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/updates.ts#L880-L908)

显示更新时显式来源及默认分支探测的取舍

<details>
<summary>查看原文（29行）</summary>

```text
async function gitVersionUpdate(
  spec: string,
  installedVersion: string | null,
  region: Region,
): Promise<boolean | null> {
  if (installedVersion === null) return null
  // `#branch`, `#tag`, and `#semver:` installs chose a line of their own: a
  // new commit on it is exactly what those users asked to hear about (#446).
  // `refOfFragment` skips `semver:` ranges (they compare against the default
  // branch), so they need their own probe — otherwise a range pinned at ^2
  // with a 3.0.0 at HEAD would advertise an install the range cannot produce.
  const explicitRef = spec.startsWith('github:') ? githubRefOfTarget(spec) : gitRefOfTarget(spec)
  if (explicitRef !== null || hasSemverSelector(spec)) return null
  const remoteVersion = await remoteGitVersion(spec, region)
  if (remoteVersion === null) return null
  const compared = compareVersions(remoteVersion, installedVersion)
  return compared === null ? null : compared > 0
}

/**
 * A held update whose window has passed is available again. The cache lives
 * 30 minutes; without this a user would watch "in about 1 hour" sit there
 * after the hour ended, and could not update until the TTL happened to turn
 * over. Pure: returns the same map when nothing expired.
 */
/**
 * When the profile's fresh-release wait ends for `latest`, or null when the
 * release is old enough to install now (or the registry cannot say).
 */
```

</details>

**依据 3 · 源码核查**：[src/official-desktop.ts:486-518](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L486-L518)

子包目标接纳以及清单中唯一包名匹配

<details>
<summary>查看原文（33行）</summary>

```text
function pinnedGitOrigin(spec: string): string | null {
  const hash = spec.indexOf('#')
  if (hash === -1 || !/^[0-9a-f]{40}$/i.test(spec.slice(hash + 1))) return null
  let location = spec.slice(0, hash)
  const shorthand = /^(github|gitlab|bitbucket):([A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+)$/i.exec(location)
  if (shorthand !== null) location = `${GIT_HOSTS[shorthand[1]!.toLowerCase()]!}/${shorthand[2]!}`
  else if (/^(?:git\+)?https?:\/\/[^@]+$/i.test(location)) location = location.replace(/^git\+/i, '').replace(/^https?:\/\//i, '')
  else return null
  return location.replace(/\/+$/, '').replace(/\.git$/i, '').replace(/^[^/]+/, host => host.toLowerCase())
}

// Desktop passes the spec as a single argument to installBundle. Keep a named
// ref for future updates, while exact rollback continues to require a commit.
function acceptsDesktopAddTarget(target: string): boolean {
  if (acceptsManagedAddTarget(target)) return true
  const source = githubShortcut(target)
  if (source?.subpath == null) return false
  const ref = githubRefOfTarget(target)
  return ref !== null && /^[A-Za-z0-9_][A-Za-z0-9._/-]*$/.test(ref)
    && target === `github:${source.repo}#${ref}&path:/${source.subpath}`
}

/** Identify one declared subpackage after the manager reports already-installed. */
function installedGithubSubpackage(spec: string, context?: UpdateContext): string | undefined {
  const source = githubShortcut(spec)
  if (source?.subpath == null || context === undefined) return undefined
  const manifest = readProfileManifestSnapshot(context.profile, context.profileDirectory)
  const matches = Object.entries(manifest.dependencies).filter(([name, declared]) => {
    if (!NPM_NAME_RE.test(name) || typeof declared !== 'string') return false
    const installed = githubShortcut(declared)
    return installed?.repo.toLowerCase() === source.repo.toLowerCase() && installed.subpath === source.subpath
  })
  return matches.length === 1 ? matches[0]![0] : undefined
```

</details>

**依据 4 · 源码核查**：[src/official-desktop.ts:565-591](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L565-L591)

原位更新要求可识别的完整提交来源和较新的版本

<details>
<summary>查看原文（27行）</summary>

```text
  const named = registryNameOf(spec)
  let row: ManagedBundleRow | undefined
  let to = ''
  let gitSpec: string | undefined
  if (named !== undefined) {
    row = rows.find(entry => entry.name === named)
    if (row?.update !== 'registry' && !(row?.update === undefined && row?.updatable === true)) return decline(row === undefined ? 'not an installed bundle' : 'the host does not list it as updatable from a registry')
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
  }
  const from = row.version
  if (typeof from !== 'string' || !isSemver(from) || !isSemver(to)) return decline('a version is not a semver')
  if (compareSemver(to, from) <= 0) return decline(`${to} is not newer than ${from}`)
  return { name: row.name, from, to, ...(gitSpec === undefined ? {} : { gitSpec }) }
```

</details>

**依据 5 · 源码核查**：[src/official-desktop.ts:793-812](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L793-L812)

预检查阶段拒绝的回退判据

<details>
<summary>查看原文（20行）</summary>

```text
  if (outcome.step === 'check') {
    settle()
    // The host cannot express this update at all (not newer, not updatable):
    // nothing changed, and the ordinary path can still do it.
    if (managementCode(last.error) === 'invalid-spec') return null
    // `not-bundle` at the check is the host reading `dsh` out of `pnpm view`,
    // and pnpm 11 can answer that from its own install cache, which keeps only
    // the fields an install needs: no `dsh`. Measured on dsh 0.2.2-rc.5 with
    // the Tencent mirror (the China region's registry): any plugin that had
    // not been republished since it was installed was refused this way, the
    // market included, while the same `pnpm view` with an empty cache printed
    // the bundle. Nothing changed yet, and the ordinary path installs and
    // checks the real package, so it takes over; a version that truly is not
    // a bundle is still refused there, by the install, and rolled back.
    // (Libraries never get this far: the update list leaves them out, #793.)
    if (managementCode(last.error) === 'not-bundle') {
      logEvent('warn', 'update-in-place', `${plan.name}: the host's registry check found no bundle in ${plan.to}, which pnpm's metadata cache can cause; using the ordinary update path instead`)
      return null
    }
    return { ...asManaged(last), untouched: true }
```

</details>

**依据 6 · 源码核查**：[src/official-desktop.ts:1076-1117](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L1076-L1117)

先安装请求，遇已装后按真实身份写恢复记录并移除

<details>
<summary>查看原文（42行）</summary>

```text
  let first: ManagedResult
  try {
    // Bounded like every other manager call: a plain install the host never
    // answers used to be bounded only by the whole-operation backstop, which
    // has to cover remove-then-install and is therefore twice as long (#1250).
    first = await withDeadline(install(), INSTALL_DEADLINE_MS, `install ${spec}`)
  } catch (error) {
    if (error instanceof DeadlineExceeded) return unanswered()
    if (managementCode(error) !== 'already-installed') throw error
    first = { application: 'failed', error }
  }
  if (first.application !== 'failed' || managementCode(first.error) !== 'already-installed') return first
  const registryName = registryNameOf(spec)
  const name = registryName ?? installedGithubSubpackage(spec, context)
  // A refusal we cannot turn into a name is the manager's answer to give.
  if (name === undefined) return first
  // Removing the market would unload this very code before the reinstall runs
  // (#900). Overlay the version with the host's own pnpm instead — no remove.
  if (SELF_NAMES.has(name)) {
    if (registryName === undefined) return first
    return updateMarketInPlace(manager, spec, name, options, context)
  }
  const record = context === undefined
    ? undefined
    : context.journal.begin({
      profile: context.profile,
      name,
      from: readInstalledVersion(context.profile, name, context.profileDirectory) ?? '',
      to: targetVersionOf(spec),
      spec,
      ...(declaredSourceOf(context, name) === undefined ? {} : { source: declaredSourceOf(context, name) }),
    })
  progress.lastLine = '先移除旧版本，桌面端才能装新版本 / Removing the old version so the desktop app can install the new one'
  let removed: ManagedResult
  try {
    removed = await withDeadline(trackManagerWrite(manager.removeBundle(name)), REMOVE_DEADLINE_MS, `remove ${name}`)
  } catch (error) {
    if (error instanceof DeadlineExceeded) return interrupted()
    if (record !== undefined) context?.journal.forget(context.profile, name)
    throw error
  }
  if (removed.application === 'failed' || removed.application === 'cancelled') {
```

</details>

#### 缺口

- 实际 Desktop 对带分支和子路径的制品回执及完整失败恢复未实测。
  **影响**：源码分支无法证明宿主自身接受所有目标，也无法证明失败后可立即工作。
  **进一步探讨**：在目标 Desktop 挑一个专用子包验证安装来源、更新及失败恢复，核对 package、lockfile 和实际功能。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 停止等待、写入和激活如何分别判断？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

Desktop 的等待截止意味着市场失去明确回执。管理器调用在另一个持续跟踪集合里直到真正 settle；超时回执标出需重启修复，不能当成写入未发生的证据。已成功应用却与取消竞争时保留成功语义。原位更新的恢复如果进入启用阶段失败，市场要求旧版本确实落盘且仍参与组合才收敛旧构建已保留，单看 node_modules 不够。普通宿主卸载后如由 profile HMR watcher 接管，会有界等待旧 loader 条目消失以减少立即重装合并为同一次变更的机会；有界等待仍需回读。Agent drain 在写入前以固定意图复核目标并在最终用执行结果收敛任务状态，是否激活和执行合格功能需另看宿主输出和实际任务。 宿主在启用阶段失败时，即使底层包管理器返回零，市场也会将这次应用映射为失败。遇到过期批准或不支持的平台时还可标为没有写入，维护者应先分清拒绝和中途失败。

#### 证据与依据

**依据 1 · 源码核查**：[src/official-desktop.ts:429-443](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L429-L443)

截止后的回执携带修复标记

<details>
<summary>查看原文（15行）</summary>

```text
/** A manager call that never settled: the profile may be half-updated. */
function interrupted(): ManagedResult {
  return { application: 'failed', error: { code: 'update-incomplete' }, repairOnRestart: true }
}

/**
 * A manager call the market stopped waiting for.
 *
 * Neither "nothing happened" nor "undo it": the manager may have written the
 * change already, so the next start reconciles against disk instead of the
 * market inventing an answer here (#1066).
 */
function unanswered(): ManagedResult {
  return { application: 'failed', error: { code: 'operation-incomplete' }, repairOnRestart: true }
}
```

</details>

**依据 2 · 源码核查**：[src/official-desktop.ts:1256-1267](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L1256-L1267)

保留实际管理调用是否仍在途

<details>
<summary>查看原文（12行）</summary>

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
}
```

</details>

**依据 3 · 源码核查**：[src/official-desktop.ts:1503-1533](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L1503-L1533)

落盘成功与取消竞争、未写入与需修复独立

<details>
<summary>查看原文（31行）</summary>

```text
      // The manager never settled: the profile may be half-updated, so this
      // is neither "nothing happened" nor something the route can restore
      // through the same stuck manager (#928).
      const repairOnRestart = !ok && result.repairOnRestart === true
      const refusal = ok ? undefined : managementCode(result.error)
      return {
        // `||`, not `??`: a failure at stage `enable` follows a SUCCESSFUL
        // pnpm step, so packageResult.exitCode is 0 there — and every route
        // reads exit 0 as success. A failed application must never be 0.
        exitCode: ok ? 0 : (result.packageResult?.exitCode || 1),
        timedOut: false,
        stdout: output,
        stderr: message,
        ...(pendingBuilds.length > 0 ? { ignoredBuilds: pendingBuilds } : {}),
        // A cancel request that raced an already-applied manager result did not
        // cancel the change — the host already applied it on disk (#1360).
        // Returning `{ exitCode: 0, cancelled: true }` turned a landed update
        // into `{ ok: false, cancelled: true }` and defeated drain's `landed()`
        // check whenever the updated plugin reloaded the market tree.
        cancelled: !ok && (current.cancelled || result.application === 'cancelled'),
        // No package result means the manager stopped before it ran pnpm: the
        // profile is untouched, and the route must not try to "restore" it.
        // A pre-install host check (#912) or platform/stale-approval refusal is
        // the same shape even when the manager attached a package result.
        wroteNothing: !ok && !repairOnRestart
          && (result.untouched === true
            || result.packageResult === undefined
            || prePnpmHostFailure(result)
            || refusal === 'unsupported-platform'
            || refusal === 'stale-approval'),
        ...(repairOnRestart ? { repairOnRestart: true } : {}),
```

</details>

**依据 4 · 源码核查**：[src/official-desktop.ts:845-874](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L845-L874)

旧版本落盘和组合状态共同决定恢复

<details>
<summary>查看原文（30行）</summary>

```text
  // The install failed or was cancelled. With HMR the host removed the old
  // version first and has tried to put it back.
  if (outcome.restore !== undefined) {
    if (kept(outcome.restore)) {
      settle()
      return {
        ...asManaged(last),
        untouched: true,
        note: '旧版本已经装回，没有丢东西。 / The old version was put back; nothing was lost.',
      }
    }
    // The restore's install landed and only its activation failed (#1354).
    // `stage: 'enable'` comes after pnpm wrote the files, so the old build is
    // on disk even though the host calls its own restore `failed` — and the
    // disk, not the host's verdict, is what says whether anything is missing.
    // A version in `node_modules` is not enough either (#928 / #949): the
    // manager can write the files and fail before the profile declares the
    // package, so the same version check that `repairInterruptedUpdates` uses
    // applies here — otherwise a half-removed profile is called untouched and
    // its repair record is cleared.
    if (outcome.restore.stage === 'enable'
      && context !== undefined
      && stillComposed(context, plan)) {
      settle()
      return {
        ...asManaged(last),
        untouched: true,
        note: `新版本没能启用，旧版本 ${plan.from} 还在，没有丢东西。可以完全退出 DSH 再打开，然后重试这次更新。 / The new version failed to start; ${plan.from} is still installed and nothing was lost. Quit DSH completely, reopen it, then try the update again.`,
      }
    }
```

</details>

**依据 5 · 源码核查**：[src/routes.ts:10227-10252](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L10227-L10252)

HMR 等待旧 loader 条目退出

<details>
<summary>查看原文（26行）</summary>

```text
              // When the host runs its own profile HMR watcher, wait for it to
              // drop the uninstalled bundle's loader entry (and evict its ESM
              // modules) before returning. Returning while chokidar is still in
              // its write-finish debounce lets an immediate reinstall coalesce
              // the remove+add into a no-op, leaving the disabled entry behind
              // and preventing the reinstalled version from loading (#1317).
              if (!hostActivation) {
                const ownedSet = new Set(ownedRows)
                const hasHostLoaderEntry = (): boolean => [...host.loader.entries()].some(entry => {
                  const id = loaderEntryId(entry)
                  const bare = id.split(':').pop() ?? id
                  if (bare.startsWith('mkt-')) return false
                  const entryName = entry.options.name
                  if (typeof entryName === 'string' && (entryName === name || packageOfEntryName(entryName) === name)) return true
                  return ownedSet.has(bare)
                })
                const replayWaitMs = hasHostLoaderEntry()
                  ? (config.hostReplayWaitMs ?? (liveNames().has(PROFILE_HMR_ENTRY) ? PROFILE_HMR_REPLAY_WAIT_MS : 0))
                  : 0
                if (replayWaitMs > 0) {
                  const waitUntil = Date.now() + replayWaitMs
                  while (hasHostLoaderEntry() && Date.now() < waitUntil && !disposed) {
                    await new Promise(resolve => setTimeout(resolve, 250))
                  }
                }
              }
```

</details>

**依据 6 · 源码核查**：[src/routes.ts:10741-10769](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L10741-L10769)

等待 Agent 后重新核对变更意图

<details>
<summary>查看原文（29行）</summary>

```text
            if (drainCall !== undefined) {
              // Only a deferred operation needs an immutable target. The
              // inline path runs immediately, exactly like an ordinary
              // install, so a registry that cannot pin a version must not
              // turn into a refusal there.
              if (drainCall.role === 'probe' || drainCall.expected !== null) {
                const exact = NPM_NAME_RE.test(plainTarget)
                  ? requestedVersion !== null || registryLatest !== null
                  : /^https?:|^file:/i.test(target)
                    || githubCommitOfTarget(target) !== null
                    || gitCommitOfTarget(target) !== null
                if (!exact) {
                  sendJson(response, 409, {
                    targetChanged: true,
                    error: '无法确认这次要装的精确版本，因此不会在等待后执行。请刷新市场后重新选择。 / The exact release could not be verified, so it will not run after waiting. Refresh the market and choose again.',
                  })
                  return
                }
              }
              const intent: DrainIntent = { kind: 'install', name: entry.name, url, expected: { target } }
              if (drainCall.role === 'probe') {
                drainCall.onIntent(intent)
                sendJson(response, 200, { ok: true, drainPreflight: true })
                return
              }
              if (drainCall.expected !== null && !drainIntentMatches(drainCall.expected, intent)) {
                sendJson(response, 409, {
                  targetChanged: true,
                  error: '等待期间要安装的版本或来源变了，没有执行安装。请重新确认后再试。 / The release or source to install changed while waiting; nothing was installed. Confirm it again and retry.',
```

</details>

**依据 7 · 源码核查**：[src/drain.ts:1083-1094](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/drain.ts#L1083-L1094)

终态依据真实路由回执

<details>
<summary>查看原文（12行）</summary>

```text
  private finishFromResult(operation: Operation, result: DrainExecutionResult): void {
    const payload = record(result.payload)
    const cancelled = payload?.cancelled === true
    const ok = result.status >= 200 && result.status < 300 && payload?.ok !== false && !cancelled
    const state: DrainTerminalState = cancelled ? 'cancelled' : ok ? 'succeeded' : 'failed'
    const failure = ok || cancelled
      ? null
      : {
          code: failureCode(result.status, payload),
          message: safeMessage(payload?.error) ?? `mutation failed with HTTP ${String(result.status)}`,
        }
    this.finish(operation, state, failure, ok ? outcomeOf(operation.kind, operation.name, payload) : null)
```

</details>

#### 缺口

- 重启后因宿主 watcher 和在途任务引起的修复时延未知。
  **影响**：无法承诺超时后可立刻进行下一次写入。
  **进一步探讨**：针对一次无回执操作记录任务、目录和 loader 时间线，待稳定后再比较重启前后状态。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 备份、更新提醒与可选遥测怎样影响成本和退路？

**研究主题**：效果与总成本、依赖、兼容与流程

#### 完整回答

配置备份适用于回退一部分 profile 文件。导出排除 pnpm-lock.yaml、依赖目录、市场状态、缓存和符号链接，且受文件数及体积限制。选中插件可单独保存其依赖项和 bundle 引用，勾选配置会把可采集的 profile 配置整体纳入而不是做插件归属判断，隐藏配置文件仍可能含凭据。恢复对覆盖文件留存此前内容并逐文件替换，出错回滚触及文件，其边界限于配置，不重建精确的依赖安装环境和会话状态。更新提醒依赖调用方开关和可取得的检查结果，维护者仍要核对目标来源。遥测默认开启，可按开关、组织策略及环境关闭；请求含随机 ID、宿主版本、运行类型及区域，使用者应把对外流量纳入部署条件。首次配置和持续核对由维护者承担，节省时间、流量和跨环境恢复成功率均未知。 备份限 2 MiB、256 个文件，扫描会略过带 .bak 或 .tmp 标记的文件。远程恢复拒绝含 .npmrc 的备份。恢复步骤合并目标原有依赖，保留运行中的市场声明，再套用组织固定版本。因此即便写文件成功，目标依赖也可能与备份不同，需单独对比合并结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/backup.ts:89-115](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/backup.ts#L89-L115)

排除项、数量边界及配置不按插件切分

<details>
<summary>查看原文（27行）</summary>

```text
function profileFiles(root: string, dir = root): string[] {
  const files: string[] = []
  for (const entry of readdirSync(dir, { withFileTypes: true })) {
    // Any .bak or .tmp marker, not just the numeric-suffixed one this codebase
    // writes. Recovery, atomic writes, and pnpm leave other shapes —
    // `package.json.bak-asm`, `cordis.patch.yml.rp-merged.bak`,
    // `context-trim-calibration.json.tmp-30356`, `pnpm-lock.yaml.c8068e4d5141.tmp`
    // — and a backup that carried them restored them too, so the profile came
    // back with the wreckage or stale temp files (#205 by @Rudyy898, #1393).
    if (SKIP_NAMES.has(entry.name) || /\.(?:bak|tmp)\b/i.test(entry.name)) continue
    // Plugin caches live in hidden directories (`.dsh-mattskillsdeck-cache`,
    // `.plugin-manager`, …). Walking them counted megabytes of logs as
    // "configuration" and blew the 2 MB cap (#972). Hidden FILES stay —
    // `.env` and `.npmrc` are real profile config.
    if (entry.isDirectory() && entry.name.startsWith('.')) continue
    // Same rule, one name the dot check cannot cover (#1064).
    if (entry.isDirectory() && SKIP_DIRS.has(entry.name)) continue
    const path = resolve(dir, entry.name)
    if (entry.isSymbolicLink()) continue
    if (entry.isDirectory()) files.push(...profileFiles(root, path))
    else if (entry.isFile()) files.push(relative(root, path).split(sep).join('/'))
    // Told in the user's words, with the way out: this is the cap a heavy
    // profile actually hits, and the per-plugin export is the answer.
    if (files.length > MAX_FILES) {
      throw new Error(`这个 profile 的配置文件超过 ${MAX_FILES} 个，整份备份放不下。${EXPORT_SELECTED_ZH}。 / this profile has more than ${MAX_FILES} configuration files, which is too many for one whole-profile backup; ${EXPORT_SELECTED_EN}.`)
    }
  }
```

</details>

**依据 2 · 源码核查**：[src/backup.ts:176-208](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/backup.ts#L176-L208)

依赖裁剪和配置选项

<details>
<summary>查看原文（33行）</summary>

```text
  if (opts?.includeDeps !== undefined) {
    const include = new Set(opts.includeDeps)
    if (include.size === 0) throw new Error('no plugins selected')
    const dependencies = manifest.dependencies === null || typeof manifest.dependencies !== 'object' || Array.isArray(manifest.dependencies)
      ? {}
      : manifest.dependencies as Record<string, unknown>
    const filteredDeps: Record<string, unknown> = {}
    for (const [name, spec] of Object.entries(dependencies)) if (include.has(name)) filteredDeps[name] = spec
    const dsh = manifest.dsh === null || typeof manifest.dsh !== 'object' || Array.isArray(manifest.dsh)
      ? undefined
      : manifest.dsh as { profile?: unknown }
    const profileBlock = dsh?.profile === null || typeof dsh?.profile !== 'object' || Array.isArray(dsh?.profile)
      ? undefined
      : dsh.profile as { bundles?: unknown }
    const bundles = Array.isArray(profileBlock?.bundles) ? profileBlock.bundles as unknown[] : []
    const filteredBundles = bundles.filter((name): name is string => typeof name === 'string' && include.has(name))
    if (Object.keys(filteredDeps).length === 0 && filteredBundles.length === 0) {
      throw new Error('none of the selected plugins are in this profile')
    }
    const filteredManifest: Record<string, unknown> = { ...manifest }
    filteredManifest.dependencies = filteredDeps
    if (dsh !== undefined) {
      filteredManifest.dsh = { ...dsh, profile: { ...(profileBlock ?? {}), bundles: filteredBundles } }
    }
    const files: BackupFile[] = [{ path: 'package.json', json: filteredManifest }]
    if (opts.includeConfig === true) {
      for (const path of profileFiles(root).sort()) {
        if (path === 'package.json') continue
        files.push({ path, lines: readFileSync(resolve(root, path), 'utf8').split(/\r?\n/) })
      }
    }
    const partial: ProfileBackup = { format: BACKUP_FORMAT, version: 0.2, createdAt: new Date().toISOString(), profile, files }
    if (Buffer.byteLength(JSON.stringify(partial)) > MAX_BACKUP_BYTES) throw backupTooLargeError(root)
```

</details>

**依据 3 · 源码核查**：[src/backup.ts:269-304](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/backup.ts#L269-L304)

配置文件覆盖时的有限回退

<details>
<summary>查看原文（36行）</summary>

```text
export function restoreProfileBackup(
  profile: string,
  value: unknown,
  explicitDir?: string,
  options?: RestoreProfileOptions,
): { files: number; rollback(): void } {
  const backup = validatedBackup(value)
  const root = resolve(explicitDir ?? profileDir(profile))
  const previous = new Map<string, Buffer | null>()
  mkdirSync(root, { recursive: true })
  const rollback = (): void => {
    for (const [target, content] of previous) {
      if (content === null) rmSync(target, { force: true })
      else writeFileSync(target, content)
    }
  }
  try {
    for (const file of backup.files) {
      const { path } = file
      if (options?.skipProtectedPackageManagerFiles === true && isProtectedPackageManagerFile(path)) {
        continue
      }
      const target = resolve(root, path)
      if (!target.startsWith(root + sep)) throw new Error(`unsafe backup path: ${path}`)
      ensureSafeParent(root, dirname(target), path)
      if (existsSync(target) && !lstatSync(target).isFile()) throw new Error(`backup path is not a file: ${path}`)
      previous.set(target, existsSync(target) ? readFileSync(target) : null)
      const temp = `${target}.dsh-restore-${String(process.pid)}`
      writeFileSync(temp, 'json' in file ? `${JSON.stringify(file.json, null, 2)}\n` : file.lines.join('\n'), 'utf8')
      renameSync(temp, target)
    }
  } catch (error) {
    rollback()
    throw error
  }
  return {
```

</details>

**依据 4 · 源码核查**：[src/update-notifications.ts:61-96](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/update-notifications.ts#L61-L96)

提醒依赖检查条件及开关

<details>
<summary>查看原文（36行）</summary>

```text
export function createUpdateNotificationMonitor(deps: MonitorDependencies): UpdateNotificationMonitor {
  let enabled = deps.enabled
  let intervalHours = isUpdateCheckIntervalHours(deps.intervalHours) ? deps.intervalHours : DEFAULT_UPDATE_CHECK_INTERVAL_HOURS
  let disposed = false
  let timer: ReturnType<typeof setTimeout> | undefined
  let nextCheckAt: number | null = null
  let checkedAt: number | null = null
  let lastSuccessAt: number | null = null
  let error: string | null = null
  let stale = false
  let failures = 0
  let updates: Record<string, UpdateStatus> = {}
  let identity = deps.inventory()
  let pending: Promise<Record<string, UpdateStatus>> | null = null
  let pendingForced = false
  let queuedForce: Promise<Record<string, UpdateStatus>> | null = null

  const reconcile = (): UpdateNotificationInventory => {
    const current = deps.inventory()
    if (current.context !== identity.context) {
      updates = {}
      checkedAt = null
      lastSuccessAt = null
      error = null
      stale = true
    } else {
      const kept: Record<string, UpdateStatus> = {}
      for (const [name, status] of Object.entries(updates)) {
        if (current.packages[name] !== undefined && current.packages[name] === identity.packages[name]) kept[name] = status
        else stale = true
      }
      if (Object.keys(current.packages).some(name => current.packages[name] !== identity.packages[name])) stale = true
      updates = kept
    }
    identity = current
    return current
```

</details>

**依据 5 · 源码核查**：[src/telemetry.ts:43-64](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/telemetry.ts#L43-L64)

默认开启与开关持久化

<details>
<summary>查看原文（22行）</summary>

```text
export function readTelemetryState(file: string = telemetryFile()): TelemetryState {
  try {
    const value = JSON.parse(readFileSync(file, 'utf8')) as Record<string, unknown>
    return {
      ...(typeof value.id === 'string' && /^[0-9a-f]{32}$/.test(value.id) ? { id: value.id } : {}),
      ...(typeof value.lastDay === 'string' ? { lastDay: value.lastDay } : {}),
      ...(typeof value.lastOpenDay === 'string' ? { lastOpenDay: value.lastOpenDay } : {}),
      enabled: value.enabled !== false,
    }
  } catch { return { enabled: true } }
}

function writeState(state: TelemetryState, file: string): void {
  mkdirSync(dirname(file), { recursive: true })
  const temp = `${file}.${process.pid}.tmp`
  writeFileSync(temp, JSON.stringify(state))
  renameSync(temp, file)
}

/** Turn the count on or off. Keeps the rest of the file; deletes nothing else. */
export function setTelemetryEnabled(enabled: boolean, file: string = telemetryFile()): void {
  writeState({ ...readTelemetryState(file), enabled }, file)
```

</details>

**依据 6 · 源码核查**：[src/telemetry.ts:70-79](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/telemetry.ts#L70-L79)

关闭条件

<details>
<summary>查看原文（10行）</summary>

```text
export function suppressedBy(env: Record<string, string | undefined>): string | null {
  // An organization that forbids the count wins over the user's own switch.
  if (getPolicy().telemetry === false) return 'organization policy'
  if (env.DSH_MARKET_TELEMETRY === '0') return 'DSH_MARKET_TELEMETRY=0'
  if (env.DO_NOT_TRACK === '1') return 'DO_NOT_TRACK=1'
  // Tests and CI never count, unless a test points the URL at its own server.
  const overridden = (env.DSH_MARKET_TELEMETRY_URL ?? '') !== ''
  if (!overridden && env.CI !== undefined && env.CI !== '' && env.CI !== '0' && env.CI !== 'false') return 'CI'
  if (!overridden && (env.VITEST !== undefined || env.NODE_ENV === 'test')) return 'test run'
  return null
```

</details>

**依据 7 · 源码核查**：[src/telemetry.ts:93-116](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/telemetry.ts#L93-L116)

发送内容、日限与成功记账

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

**依据 8 · 源码核查**：[src/backup.ts:19-23](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/backup.ts#L19-L23)

2 MiB 与 256 个文件的限制及明确排除的锁文件

```text
export const BACKUP_FORMAT = 'dsh-profile-backup'
export const MAX_BACKUP_BYTES = 2 * 1024 * 1024
const MAX_FILES = 256
const SKIP_NAMES = new Set(['node_modules', '.dsh-market', '.git', 'pnpm-lock.yaml'])

```

**依据 9 · 源码核查**：[src/routes.ts:3124-3134](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L3124-L3134)

远程恢复对 .npmrc 另作拒绝处理

<details>
<summary>查看原文（11行）</summary>

```text
    // any files to disk, so a refused backup leaves activeProfileDir untouched.
    const validated = validatedBackup(value)
    if (remoteRequest && validated.files.some(file => isNpmrcPath(file.path))) {
      throw new RestoreForbiddenError('backups containing .npmrc cannot be restored from a remote host / 远程访问不允许恢复包含 .npmrc 的备份')
    }

    // Snapshot the target's manifest BEFORE the backup files overwrite it, so
    // the restore can merge rather than replace: plugins the target already
    // has that are NOT in the backup stay installed instead of silently
    // dropping off the manifest (partial exports, issue #89). The mutation
    // lock is owned by withMutationLock now, so no `installing` flag here.
```

</details>

**依据 10 · 源码核查**：[src/routes.ts:3202-3229](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L3202-L3229)

恢复时合并声明、保护运行中的市场并应用组织指定版本

<details>
<summary>查看原文（28行）</summary>

```text
    const restored = restoreProfileBackup(config.profile, value, activeProfileDir, {
      skipProtectedPackageManagerFiles: policyActive || remoteRequest,
    })
    try {
      // Merge: current deps stay, backup specs win on name conflicts; bundle
      // lists are unioned. Full exports merge to the backup view unchanged.
      const mergedManifest = mergeRestoreManifest(
        JSON.parse(readFileSync(join(activeProfileDir, 'package.json'), 'utf8')) as Record<string, unknown>,
        manifestBefore,
      )
      // This profile belongs to the process running the restore, and the
      // market is part of it: a backup written by another market version
      // would have the install below swap this package's files under the
      // live module — the mixed state the update route refuses (#608), and
      // here it also removes the code that is going to answer this request.
      // The running spec wins; the backup's is reported so the update flow
      // can apply it as its own restart-aware operation.
      const selfPins = pinRunningDeps(mergedManifest, manifestBefore, SELF_NAMES)
      const mergedDeps = { ...selfPins.dependencies }
      for (const [name, orgPin] of forcedSpecs) {
        mergedDeps[name] = orgPin
      }
      mergedManifest.dependencies = mergedDeps
      const allPinned = [...selfPins.pinned, ...policyPinned]
      if (allPinned.length > 0) {
        logEvent('warn', 'restore', `kept pinned version(s) — ${allPinned.map(dep => `${dep.name}: ${dep.from} -> ${dep.to}`).join('; ')}`)
      }
      writeFileSync(join(activeProfileDir, 'package.json'), `${JSON.stringify(mergedManifest, null, 2)}\n`)
```

</details>

#### 缺口

- 带真实配置和插件状态的恢复工时未测。
  **影响**：不能把备份功能折算为已验证可回滚整次更新。
  **进一步探讨**：用同一已脱敏 profile 分别比较配置导出与独立副本能恢复的状态。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 应如何试用，什么状态证据能改变采用判断？

**研究主题**：新假设与验证、采用判断

#### 完整回答

建议维护多个社区包的人在隔离 Web profile 中试用一个非关键插件；实际以可检查的来源、配置写入和重启后可用功能为完成标准。已有做法是在同一个测试 profile 内手工查看目录、执行宿主安装及回读结果；市场将这些操作集中，并用 Desktop 进度和待修复信号提供判断线索。对于只维护少量固定包，或无法核实 Desktop 运行目录的团队，维持原有方式较容易审计。待验证假设是将目标来源身份、宿主回执以及启动后的功能验收分别保留到同一操作记录，能减少超时后的人工误重试。可让两位维护者分别用手工检查与市场记录处理一项正常更新和一项模拟无回执任务，比较是否选对目标、是否再次发出变更及完成核验用时；若无回执时仍判断不了在途、最终写入与激活，或核验时间反而增加，假设不成立。 试验应同时保留变更前的完整环境，恢复后对比合并清单与备份声明，避免把组织固定版本造成的差异误算为更新成功。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:417-426](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/index.ts#L417-L426)

进度按请求 ID 关联，但还不是功能验收

<details>
<summary>查看原文（10行）</summary>

```text
            watchUpdateSteps: (requestId, listener) => {
              const subscribe = (hostCtx as unknown as {
                on?: (event: string, listener: (progress: { requestId?: string; step?: string }) => void) => () => void
              }).on
              if (typeof subscribe !== 'function') return () => {}
              const dispose = subscribe.call(hostCtx, 'plugin-manager/update-state', progress => {
                if (progress.requestId === requestId && typeof progress.step === 'string') listener(progress.step)
              })
              return typeof dispose === 'function' ? dispose : () => {}
            },
```

</details>

**依据 2 · 源码核查**：[src/official-desktop.ts:1503-1533](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/official-desktop.ts#L1503-L1533)

可辨识待修复和已有成功回执

<details>
<summary>查看原文（31行）</summary>

```text
      // The manager never settled: the profile may be half-updated, so this
      // is neither "nothing happened" nor something the route can restore
      // through the same stuck manager (#928).
      const repairOnRestart = !ok && result.repairOnRestart === true
      const refusal = ok ? undefined : managementCode(result.error)
      return {
        // `||`, not `??`: a failure at stage `enable` follows a SUCCESSFUL
        // pnpm step, so packageResult.exitCode is 0 there — and every route
        // reads exit 0 as success. A failed application must never be 0.
        exitCode: ok ? 0 : (result.packageResult?.exitCode || 1),
        timedOut: false,
        stdout: output,
        stderr: message,
        ...(pendingBuilds.length > 0 ? { ignoredBuilds: pendingBuilds } : {}),
        // A cancel request that raced an already-applied manager result did not
        // cancel the change — the host already applied it on disk (#1360).
        // Returning `{ exitCode: 0, cancelled: true }` turned a landed update
        // into `{ ok: false, cancelled: true }` and defeated drain's `landed()`
        // check whenever the updated plugin reloaded the market tree.
        cancelled: !ok && (current.cancelled || result.application === 'cancelled'),
        // No package result means the manager stopped before it ran pnpm: the
        // profile is untouched, and the route must not try to "restore" it.
        // A pre-install host check (#912) or platform/stale-approval refusal is
        // the same shape even when the manager attached a package result.
        wroteNothing: !ok && !repairOnRestart
          && (result.untouched === true
            || result.packageResult === undefined
            || prePnpmHostFailure(result)
            || refusal === 'unsupported-platform'
            || refusal === 'stale-approval'),
        ...(repairOnRestart ? { repairOnRestart: true } : {}),
```

</details>

**依据 3 · 源码核查**：[src/routes.ts:438-466](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L438-L466)

来源选择器作为独立核验字段

<details>
<summary>查看原文（29行）</summary>

```text
function githubUpdateTarget(spec: string): string {
  const fragmentAt = spec.indexOf('#')
  if (fragmentAt === -1) return spec
  const repo = spec.slice(0, fragmentAt)
  let subpath: string | null = null
  let ref: string | null = null
  for (const selector of spec.slice(fragmentAt + 1).split('&')) {
    if (!selector.startsWith('path:/')) {
      // `semver:<range>` selects a release line, so it is preserved for the
      // same reason a branch is.
      const isCommitPin = /^[0-9a-f]{40}$/i.test(selector)
      if (selector !== '' && !isCommitPin) {
        // Two refs in one fragment is not a shape pnpm produces; refuse to
        // guess which one the user meant and fall back to the bare repo.
        if (ref !== null) return repo
        ref = selector
      }
      continue
    }
    const candidate = selector.slice('path:/'.length)
    const valid = /^[A-Za-z0-9_./-]+$/.test(candidate)
      && !candidate.split('/').some(segment => segment === '' || segment === '.' || segment === '..')
    // Multiple path selectors are ambiguous; an invalid selector is never
    // forwarded to the package manager from a hand-edited profile.
    if (subpath !== null || !valid) return repo
    subpath = candidate
  }
  const selectors = [...(ref === null ? [] : [ref]), ...(subpath === null ? [] : [`path:/${subpath}`])]
  return selectors.length === 0 ? repo : `${repo}#${selectors.join('&')}`
```

</details>

**依据 4 · 源码核查**：[src/backup.ts:269-304](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/backup.ts#L269-L304)

退路可覆盖的 profile 文件范围

<details>
<summary>查看原文（36行）</summary>

```text
export function restoreProfileBackup(
  profile: string,
  value: unknown,
  explicitDir?: string,
  options?: RestoreProfileOptions,
): { files: number; rollback(): void } {
  const backup = validatedBackup(value)
  const root = resolve(explicitDir ?? profileDir(profile))
  const previous = new Map<string, Buffer | null>()
  mkdirSync(root, { recursive: true })
  const rollback = (): void => {
    for (const [target, content] of previous) {
      if (content === null) rmSync(target, { force: true })
      else writeFileSync(target, content)
    }
  }
  try {
    for (const file of backup.files) {
      const { path } = file
      if (options?.skipProtectedPackageManagerFiles === true && isProtectedPackageManagerFile(path)) {
        continue
      }
      const target = resolve(root, path)
      if (!target.startsWith(root + sep)) throw new Error(`unsafe backup path: ${path}`)
      ensureSafeParent(root, dirname(target), path)
      if (existsSync(target) && !lstatSync(target).isFile()) throw new Error(`backup path is not a file: ${path}`)
      previous.set(target, existsSync(target) ? readFileSync(target) : null)
      const temp = `${target}.dsh-restore-${String(process.pid)}`
      writeFileSync(temp, 'json' in file ? `${JSON.stringify(file.json, null, 2)}\n` : file.lines.join('\n'), 'utf8')
      renameSync(temp, target)
    }
  } catch (error) {
    rollback()
    throw error
  }
  return {
```

</details>

**依据 5 · 源码核查**：[src/routes.ts:3219-3229](https://github.com/dsh-market/dsh-market/blob/be75b0522dad9c6d3e44f977c625500ab709954e/src/routes.ts#L3219-L3229)

验收需以合并后的真实版本为准

<details>
<summary>查看原文（11行）</summary>

```text
      const selfPins = pinRunningDeps(mergedManifest, manifestBefore, SELF_NAMES)
      const mergedDeps = { ...selfPins.dependencies }
      for (const [name, orgPin] of forcedSpecs) {
        mergedDeps[name] = orgPin
      }
      mergedManifest.dependencies = mergedDeps
      const allPinned = [...selfPins.pinned, ...policyPinned]
      if (allPinned.length > 0) {
        logEvent('warn', 'restore', `kept pinned version(s) — ${allPinned.map(dep => `${dep.name}: ${dep.from} -> ${dep.to}`).join('; ')}`)
      }
      writeFileSync(join(activeProfileDir, 'package.json'), `${JSON.stringify(mergedManifest, null, 2)}\n`)
```

</details>

#### 缺口

- 尚无独立维护者的任务对照。
  **影响**：只支持隔离范围试用，无法评价高频批量发布时的收益。
  **进一步探讨**：按同一制品、宿主和 profile 对照，分别记录来源、落盘、激活与实际成功。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
