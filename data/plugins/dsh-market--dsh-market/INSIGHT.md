# dsh-market

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[5cdbf23](https://github.com/dsh-market/dsh-market/tree/5cdbf235bf577b349b51dc65f9cc50609c692b7e)

<!-- BEGIN META -->
[![GitHub ★ 14,955](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=14%2C955&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-market/dsh-market) [![npm 30d 1,215,840](https://img.shields.io/static/v1?label=npm+30d&message=1%2C215%2C840&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dshmarket)
<!-- END META -->

> **功能**：在 DeepSeek Harness 内浏览、搜索、安装和更新社区插件。

> **亮点**：不同包也会占用同一个配置行标识。市场能在写入前指出与宿主受保护行的冲突，省去逐包手查这部分标识的步骤。[Q02](#research-q02)

> **主要限制**：没有拦截可能是候选包读不到。集合安装成功也可能只留下部分组件，必须按原清单核对实际功能。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 市场从哪里接入，查找能证明适用吗？](#detail-section-11)
  - [Q02 · 哪些配置行冲突会在写入前被拒绝？](#detail-section-12)
  - [Q03 · 成功响应等于全部插件生效吗？](#detail-section-13)
  - [Q04 · 桌面端超时、取消后能立即重试吗？](#detail-section-14)
  - [Q05 · 恢复能复制环境吗，怎样控制试用代价？](#detail-section-15)
  - [Q06 · 怎样验证增加预检状态能改善决策？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理多个社区插件时，维护者可在 DSH 内查找候选，安装到目标配置并检查哪些组件留下来了。

手工方案可以检索目录、提取包补丁、对照当前配置再执行安装。已有同等预检脚本的团队，额外收益主要来自集中操作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聊天查找 | 筛选目录插件 | 需命令服务和模型，受候选集限制 |
| 安装预检 | 识别宿主配置行重名 | 候选不可读时会继续 |
| 安装结果检查 | 辨认未保留的组件 | 集合成功仍需逐项确认 |
| 恢复配置 | 合并备份清单 | 沿用目标构建授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 加载器与 Web 服务 | 管理路由必需 | 接入当前配置 | 路由无法按该路径挂载 |
| 可写试验配置与包源 | 安装时必需 | 获取并写入依赖 | 下载或写入受阻 |
| 桌面管理服务 | 按桌面类型需要 | 执行包变更 | 应先查宿主服务 |
| 命令服务与模型 | 聊天查找需要 | 筛选候选 | 改用目录，调用费用未知 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员复制配置并记录版本 | 确认可退回原目录 |
| 加载 | 宿主加载市场层 | 核对设置入口和目标目录 |
| 安装 | 管理员选择已核源的包 | 冲突时暂停并检查行归属 |
| 验收 | 管理员重启并逐个调用 | 版本或功能不符则隔离副本 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 配置副本占用磁盘，费用未知 | 确认权限与来源 | 准备耗时未测 |
| 持续使用 | 下载流量和可选模型费用未知 | 逐次检查版本 | 调用频率未知 |
| 失败恢复 | 可能重新下载，费用未知 | 等待写入并复验 | 恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 配置冲突 | 可拒绝部分同名行 | 实际拦截覆盖率 |
| 集合安装 | 校验新增依赖 | 各组件任务成功率 |

> **思考**：没有拦截可能是候选包读不到。集合安装成功也可能只留下部分组件，必须按原清单核对实际功能。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：不同包也会占用同一个配置行标识。市场能在写入前指出与宿主受保护行的冲突，省去逐包手查这部分标识的步骤。[Q02](#research-q02)

将受保护行归属与候选标识提取分开，便于替换解析规则。两种未拦截原因在布尔返回值上合并，调用方难以仅靠该值解释检查覆盖。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

没有拦截可能是候选包读不到。集合安装成功也可能只留下部分组件，必须按原清单核对实际功能。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在副本中记录一个熟悉插件的版本和验收动作，再试用市场。桌面回执迟到时等写入结束再检查目录，无法确认结果就保留原配置。[Q04](#research-q04) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持配置行冲突拦截和安装后校验。提示能否改善判断仍是假设。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/index.ts、src/find-plugin.ts、src/routes.ts、src/row-conflicts.ts、src/official-desktop.ts、src/backup.ts、src/telemetry.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽查安装预检、桌面写入、恢复授权及命令筛选，未验证分发制品、宿主兼容性与用户效果。
- 下一步：在可还原配置中记录候选读取状态、安装前后依赖差异和重启后的实际功能，分别统计误判和排障耗时。

**分析版本**

- **仓库**：[dsh-market/dsh-market](https://github.com/dsh-market/dsh-market)
- **版本号**：1.88.4（[固定提交 5cdbf23](https://github.com/dsh-market/dsh-market/tree/5cdbf235bf577b349b51dc65f9cc50609c692b7e)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

尝试把候选不可读单独提示，检验能否减少管理员将未知误判为通过的次数，同时记录额外核查时间。[Q06](#research-q06)

在可还原配置中记录候选读取状态、安装前后依赖差异和重启后的实际功能，分别统计误判和排障耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2612 | — | — | 35252 |
| .js | source | 2 | 27702 | 24639 | 4743 | — |
| .mjs | source | 20 | 3259 | 2474 | 646 | — |
| .ts | source | 123 | 63377 | 41630 | 19144 | — |
| .tsx | source | 37 | 14094 | 11322 | 2436 | — |
| .ts | test | 159 | 71122 | 55098 | 11502 | — |
| .tsx | test | 20 | 19898 | 16717 | 1967 | — |
| .md | test | 1 | 15 | — | — | 120 |
| .js | example | 11 | 361 | 178 | 163 | — |

</details>

**活跃度**

[![Issue 未关闭 31](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=31&color=737b86&logo=github)](https://github.com/dsh-market/dsh-market/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 107](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=107&color=737b86&logo=github)](https://github.com/dsh-market/dsh-market/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 192](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=192&color=737b86&logo=github)](https://github.com/dsh-market/dsh-market/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：管理员怎样判断社区插件确实装对并可用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 市场从哪里接入，查找能证明适用吗？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

每次给多个工作配置（profile）添插件，维护者都要从目录找到对应包，确认准备修改的配置，再检查用户要的功能。手动搜索和逐包安装也能完成任务，反复切换目录和宿主时却可能把相似包名误作同一入口。市场把浏览和安装放到 DSH 内，根包声明设置服务，补丁插入 dshmarket，服务端等待 Web 服务及加载器后挂载路由。普通路径和桌面路径使用不同执行环境。

有命令服务且未关闭时，聊天也可用 /find-plugin。模型返回的候选会按允许的标识过滤、去重并限量。这样能剔除集合外的条目，但被漏召回的适合项也无法靠这一轮排序补进来。候选说明不能替代核对来源和实际功能。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:14-14](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/README.md#L14-L14)

项目声明市场用途

```text
The plugin market inside DeepSeek Harness: browse 12,000+ community plugins, install with one click, keep them updated.
```

**依据 2 · 源码核查**：[package.json:48-57](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/package.json#L48-L57)

声明补丁及设置依赖

<details>
<summary>查看原文（10行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:2-4](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/cordis.patch.yml#L2-L4)

插入市场层

```text
- insert:
    - id: dsh-market
      name: 'dshmarket'
```

**依据 4 · 源码核查**：[src/index.ts:352-353](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/index.ts#L352-L353)

等待宿主服务

```text
export function apply(ctx: Context, config?: Config): void {
  ctx.inject(['webServer', 'loader'], (hostCtx: Context) => {
```

**依据 5 · 源码核查**：[src/index.ts:506-509](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/index.ts#L506-L509)

普通设置与路由

```text
      installMarketSettings(ctx, resolved)
      host.effect(() => {
        const restoreTrustedHosts = useTrustedHosts(ctx)
        const disposeRoutes = mountMarketRoutes(host, resolved, undefined, agentsLookupOf(ctx))
```

**依据 6 · 源码核查**：[src/index.ts:608-614](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/index.ts#L608-L614)

命令开关与注册

```text
  if (valueOf(config?.findPluginCommand) === false) return
  ctx.inject(['commands'], (commandsCtx: Context) => {
    const commands = (commandsCtx as unknown as { commands: CommandsServiceLike }).commands
    ;(commandsCtx as unknown as MarketEffectHost).effect(
      () => registerFindPlugin(commands, () => loadRegistry(), modelAccess()),
      'dsh-market: /find-plugin command',
    )
```

**依据 7 · 源码核查**：[src/find-plugin.ts:286-295](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/find-plugin.ts#L286-L295)

限制模型输出

<details>
<summary>查看原文（10行）</summary>

```text
  const picks: Array<{ id: string; why: string }> = []
  const seen = new Set<string>()
  if (Array.isArray(value.picks)) {
    for (const item of value.picks) {
      const id = typeof item?.id === 'string' ? item.id.trim() : ''
      if (!allowed.has(id) || seen.has(id)) continue
      seen.add(id)
      picks.push({ id, why: typeof item?.why === 'string' ? item.why.trim().slice(0, 300) : '' })
      if (picks.length === max) break
    }
```

</details>

#### 缺口

- 真实检索漏选率未知
  **影响**：不能认定自然语言查找优于目录搜索
  **进一步探讨**：用同一批带已知目标的任务比较前列命中和人工筛选时间

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些配置行冲突会在写入前被拒绝？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

两个不同名称的包也可能向加载配置插入同一个行标识。只核对包名的安装清单看不到这一层冲突。安装路由在有 npm 名称时调用预检，从候选包声明的补丁及约定文件提取插入标识，并按当前配置构建受保护行映射。官方层或受保护模块的标识发生碰撞，路由返回 HTTP 409 和冲突明细，提前结束该次安装。用户补丁和个人目录补丁行被跳过，因此不能将范围扩大为所有同名行。

这套办法把需要人逐份阅读的检查提前到变更之前。代价是依赖候选包可读、版本形式受支持，且预检时的配置要能代表安装时的环境。无法读取和没有插入项在拦截函数中都返回 false，后续仍可继续。迁移到其他宿主时可复用候选与现状求交的做法，但必须重写行归属规则和补丁解析器。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:10443-10447](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L10443-L10447)

安装路径调用预检

```text
            // #1260: a package that re-declares a row the host owns installs
            // cleanly and then cannot be switched off or uninstalled. Judged
            // on the artifact pnpm is about to install; an unreadable one
            // proceeds (see refuseProtectedRowConflict).
            if (npmName !== null && await refuseProtectedRowConflict(npmName, pinnedTarget, entry.name, region, response)) return
```

**依据 2 · 源码核查**：[src/row-conflicts.ts:168-187](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/row-conflicts.ts#L168-L187)

读取声明与约定补丁，异常返回空值

<details>
<summary>查看原文（20行）</summary>

```text
    const manifestBytes = read(MANIFEST_ENTRY)
    let declared: string[] = []
    if (manifestBytes !== null) {
      try {
        declared = declaredPatchPaths(JSON.parse(manifestBytes.toString('utf8')) as unknown)
      } catch {
        return null
      }
    }
    const entries = [...declared.map(path => `package/${path}`), CONVENTIONAL_PATCH_ENTRY]
    for (const entry of entries) {
      const bytes = read(entry)
      if (bytes === null) continue
      for (const id of insertedIdsOf(bytes.toString('utf8'))) ids.add(id)
    }
    return [...ids]
  } catch {
    // A registry that cannot be read is not a verdict on the package.
    return null
  }
```

</details>

**依据 3 · 源码核查**：[src/row-conflicts.ts:57-72](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/row-conflicts.ts#L57-L72)

保护范围取决于行归属

<details>
<summary>查看原文（16行）</summary>

```text
export function protectedRowIds(report: Pick<CheckReport, 'bundles' | 'rows'>): Map<string, string> {
  const officialLayers = new Set(
    report.bundles.filter(bundle => bundle.kind === 'official').map(bundle => bundle.name),
  )
  const protectedIds = new Map<string, string>()
  for (const row of report.rows) {
    if (row.layer === 'user-patch' || row.layer === 'home-patch') continue
    let owner: string | null = null
    if (officialLayers.has(row.layer)) {
      owner = row.layer
    } else if (isProtectedModule(row.name)) {
      owner = row.name ?? row.layer
    }
    if (owner !== null) protectedIds.set(row.id, owner)
  }
  return protectedIds
```

</details>

**依据 4 · 源码核查**：[src/routes.ts:2142-2155](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L2142-L2155)

区分拦截与继续，冲突响应为 409

<details>
<summary>查看原文（14行）</summary>

```text
    // `target` is either the bare name (latest) or `<pkg>@<version>`.
    const exact = target.startsWith(`${pkg}@`) ? target.slice(pkg.length + 1) : null
    if (exact !== null && !/^\d+\.\d+\.\d+(?:-[0-9A-Za-z.-]+)?$/u.test(exact)) return false
    const inserted = await candidateInsertedIds(routesFor(region).npmRegistry, pkg, exact)
    if (inserted === null || inserted.length === 0) return false
    const conflicts = findRowIdConflicts(inserted, protectedRowIds(analyzeActiveProfile()))
    if (conflicts.length === 0) return false
    const first = conflicts[0]!
    const extra = conflicts.length > 1 ? `（另有 ${String(conflicts.length - 1)} 处同名行）` : ''
    logEvent('warn', 'install-rejected',
      `${displayName}: bundle patch inserts row id "${first.rowId}" already owned by ${first.owner}${conflicts.length > 1 ? ` (+${String(conflicts.length - 1)} more)` : ''}`)
    sendJson(response, 409, {
      errorCode: 'ROW_ID_CONFLICT',
      conflicts,
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 成功响应等于全部插件生效吗？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

安装路线可通过 add 命令写入配置，部分指定版本失败后还会按裸包名重试，须复核最后解析的版本。符合条件的结果还要经过新增插件校验。没有留下任何有效项时，即使命令成功，市场也会判失败。反过来，集合只保留部分内容仍可判成功。因此验收集合时要把原清单逐项对照实际保留结果，尤其要检查被移除的构建不完整项。

运行中的宿主可能自行加载变更。市场会在指定窗口轮询接管状态，避免已加载时再挂一次。这个信号没有观察插件的业务输出。客户端包损坏或兼容风险可触发保存回滚信息，仅名称遮蔽告警不触发同一保存条件。应逐个重启复查目标功能，不能依赖每条提示都有撤销入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:10513-10523](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L10513-L10523)

指定版本失败分类

<details>
<summary>查看原文（11行）</summary>

```text
            let heldByAge = false
            // Two ways a pinned add can fail that a bare add would not, and
            // both go back to the bare name once, with the reason logged.
            // Any other failure keeps its own diagnosis.
            if (pinned && (result.exitCode !== 0 || result.timedOut) && !result.cancelled) {
              const failure = classifyPnpmFailure(`${result.stderr}\n${result.stdout}`, result.exitCode)
              const aboutThisPackage = failure?.pkg === undefined || failure.pkg === plainTarget
              // The profile's minimumReleaseAge, set on purpose, holds the
              // pinned release back: let it pick the mature one as before,
              // and leave the newer one for the update check to offer.
              const heldBack = failure?.code === 'release-age-violation'
```

</details>

**依据 2 · 源码核查**：[src/routes.ts:10560-10566](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L10560-L10566)

按包名重试

```text
                  // was asked for and did not deliver. Both end on the bare
                  // name, which is the version pnpm admits.
                  if (heldBack) heldByAge = true
                  target = plainTarget
                  if (!assertDrainMutation(request, response)) return
                  result = await runPlugin(config.profile, ['add', target])
                }
```

**依据 3 · 源码核查**：[src/routes.ts:10592-10596](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L10592-L10596)

执行添加命令

```text
                target = await acceleratedTarget(sourceTarget, region)
                if (await refuseWorkspaceRoot(target, entry.name, response)) return
                if (!assertDrainMutation(request, response)) return
                result = await runPlugin(config.profile, ['add', target])
              }
```

**依据 4 · 源码核查**：[src/routes.ts:10634-10652](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L10634-L10652)

逐项验证后仍允许部分成功

<details>
<summary>查看原文（19行）</summary>

```text
            if ((result.exitCode === 0 || portCollisionLanded) && !cancelled) {
              if (!assertDrainMutation(request, response)) return
              const validated = await validateAddedPlugins(runPlugin, config.profile, before, activeProfileDir)
              removedBroken = validated.removedBroken
              conflicts = validated.conflicts
              if (removedBroken.length > 0) {
                logEvent('warn', 'install', `${target}: removed uninstallable pieces (no dsh manifest or missing build artifacts): ${removedBroken.join(', ')}`)
              }
              if (validated.keep.length === 0) {
                ok = false
                notAPlugin = true
                addedNothing = validated.added.length === 0
                logEvent('error', 'install', addedNothing
                  ? `${target}: the plugin command reported success but added nothing to the profile`
                  : `${target}: nothing installable survived validation (added: ${validated.added.join(', ')})`)
              } else {
                // Partial success across a collection still counts as success.
                ok = true
              }
```

</details>

**依据 5 · 源码核查**：[src/routes.ts:10719-10730](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L10719-L10730)

轮询宿主接管结果

<details>
<summary>查看原文（12行）</summary>

```text
                    const replayWaitMs = config.hostReplayWaitMs
                      ?? (declaresBundle(activeProfileDir, name) && liveNames().has(PROFILE_HMR_ENTRY) ? PROFILE_HMR_REPLAY_WAIT_MS : 0)
                    const waitUntil = Date.now() + replayWaitMs
                    while (!adopted && Date.now() < waitUntil) {
                      await new Promise(resolve => setTimeout(resolve, 250))
                      adopted = isAdopted()
                    }
                    if (adopted && replayWaitMs > 0) {
                      logEvent('info', 'install', `${name}: the host's own replay activated it; adopted instead of mounting a second copy (#814, #827)`)
                    }
                    let live = adopted
                    if (!adopted && !pluginCategories(entry).includes('theme')) {
```

</details>

**依据 6 · 源码核查**：[src/routes.ts:10791-10803](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L10791-L10803)

回滚保存条件和不可用分支

<details>
<summary>查看原文（13行）</summary>

```text
              const needsRollback = risks.length > 0 || brokenBundles.length > 0
              if (needsRollback || shadowed.length > 0) {
                const rollbackId = needsRollback ? savePendingRollback({ kind: 'install', names: addedPackages }) : null
                compatibility = {
                  code: 'soft-incompatible',
                  risks,
                  shadowedNames: shadowed.length > 0 ? shadowed : undefined,
                  brokenBundles: brokenBundles.length > 0 ? brokenBundles : undefined,
                  ...(needsRollback
                    ? rollbackId !== null
                      ? { rollbackId }
                      : { rollbackUnavailable: '安装完成后无法安全捕获 profile 状态，因此自动回滚不可用；需要时请手工卸载新安装的插件。 / The post-install profile state could not be captured safely, so automatic rollback is unavailable. Remove the newly installed plugin manually if needed.' }
                    : {}),
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 桌面端超时、取消后能立即重试吗？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

应先查当前配置目录和宿主操作状态。第三方桌面壳分支把 desktopPnpm 与当前目录交给 dsh-cli.ts 的 createDesktopPluginRuntime。桌面宿主负责重启，不能照搬普通环境的重启步骤。

官方 desktop 配置由 official-desktop.ts 的 createOfficialDesktopRuntime 接入 pluginManager。其安装流程在管理器报告已安装且无法按注册表包名识别目标时，会查当前配置清单中声明的 GitHub 子包。它按仓库和子路径比对，恰好命中一项才采用其包名，否则沿用原拒绝结果。这个比对不核实安装的提交，仍要另查实际版本。

官方适配器将管理操作包在截止等待中，到期返回未答复。被追踪的写入在进程全局集合中保留到实际结束，跨市场重载仍可能存在，不能由页面超时推断磁盘未改。若宿主已经成功，随后到达的取消也不把它改判为取消。此时先等管理操作结束，确认依赖和版本，再决定补装或恢复。进程内集合无法充当重启后持久记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:395-405](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/index.ts#L395-L405)

官方管理服务

<details>
<summary>查看原文（11行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[src/index.ts:524-527](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/index.ts#L524-L527)

桌面包服务与目录

```text
    hostCtx.inject(['desktopPnpm'], (desktopCtx: Context) => {
      const current = desktopProfiles.current
      const service = (desktopCtx as unknown as { desktopPnpm: DesktopPnpmLike }).desktopPnpm
      const runtime = createDesktopPluginRuntime(service, current.dir)
```

**依据 3 · 源码核查**：[src/index.ts:539-545](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/index.ts#L539-L545)

重启归宿主

```text
        desktopHost: true,
        // A shell that cannot be asked to replay still replays on its own,
        // shortly after the install lands (#814): wait for it and adopt.
        ...(desktopProfiles.pluginActivation === undefined ? { hostReplayWaitMs: 8000 } : {}),
        // Relaunching a raw Electron process would bypass Desktop's launcher
        // lifecycle. The shell remains responsible for restart in this mode.
        allowRestart: false,
```

**依据 4 · 源码核查**：[src/official-desktop.ts:509-519](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/official-desktop.ts#L509-L519)

官方桌面适配器按仓库与子路径寻找唯一匹配项

<details>
<summary>查看原文（11行）</summary>

```text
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
}
```

</details>

**依据 5 · 源码核查**：[src/official-desktop.ts:1435-1447](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/official-desktop.ts#L1435-L1447)

等待截止处理

<details>
<summary>查看原文（13行）</summary>

```text
      const deadline = command === 'remove'
        ? REMOVE_DEADLINE_MS
        : typeof manager.updateBundle === 'function' ? IN_PLACE_OPERATION_DEADLINE_MS : OPERATION_DEADLINE_MS
      operation = withDeadline(
        command === 'remove'
          ? trackManagerWrite(manager.removeBundle(target))
          : installOrReinstall(manager, spec, options, updateContext),
        deadline,
        `${command} ${target}`,
      ).catch((error: unknown) => {
        if (!(error instanceof DeadlineExceeded)) throw error
        return unanswered()
      })
```

</details>

**依据 6 · 源码核查**：[src/official-desktop.ts:1255-1266](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/official-desktop.ts#L1255-L1266)

尚未结束的写入

<details>
<summary>查看原文（12行）</summary>

```text
/** Keep the native promises across a market reload, including after a route deadline. */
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

**依据 7 · 源码核查**：[src/official-desktop.ts:1517-1523](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/official-desktop.ts#L1517-L1523)

取消服从实际应用结果

```text
        // A cancel request that raced an already-applied manager result did not
        // cancel the change — the host already applied it on disk (#1360).
        // Returning `{ exitCode: 0, cancelled: true }` turned a landed update
        // into `{ ok: false, cancelled: true }` and defeated drain's `landed()`
        // check whenever the updated plugin reloaded the market tree.
        cancelled: !ok && (current.cancelled || result.application === 'cancelled'),
        // No package result means the manager stopped before it ran pnpm: the
```

**依据 8 · 源码核查**：[src/index.ts:9-10](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/index.ts#L9-L10)

两条桌面执行路线来自不同模块

```text
import { createDesktopPluginRuntime, setHostPackageManager, type DesktopPnpmLike, type HostPackageManager } from './dsh-cli.ts'
import { createOfficialDesktopRuntime, type OfficialPluginManagerLike } from './official-desktop.ts'
```

**依据 9 · 源码核查**：[src/official-desktop.ts:1051-1057](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/official-desktop.ts#L1051-L1057)

官方安装函数追踪管理器写入

```text
async function installOrReinstall(
  manager: OfficialPluginManagerLike,
  spec: string,
  options: { requestId?: string; registry?: string; approvedBuilds?: readonly string[] },
  context?: UpdateContext,
): Promise<ManagedResult> {
  const install = (): Promise<ManagedResult> => trackManagerWrite(manager.installBundle(spec, options))
```

**依据 10 · 源码核查**：[src/official-desktop.ts:1081-1091](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/official-desktop.ts#L1081-L1091)

已安装拒绝后尝试恢复子包名，无法识别则保留拒绝

<details>
<summary>查看原文（11行）</summary>

```text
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
```

</details>

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 恢复能复制环境吗，怎样控制试用代价？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

恢复逻辑合并清单后仍需安装依赖。它跳过备份中的构建授权和钩子，保留目标侧对应设置。这样可以沿用本地决定，但换机后相同包清单可能仍需重新审批和构建。首次试用应保留独立副本，记录原配置、依赖与审批，并检查默认开启的统计设置。持续使用要付出目录与包下载、升级核查和必要的模型调用成本。失败时由管理员等待写入结束、检查清单并重做功能验收。

对多包维护者，值得先在可丢弃配置上比较一次有明确验收动作的安装。若不能确认写入范围或恢复结果，丢弃副本并退回手工安装。偶尔安装单个已知包的人可能更适合继续用原流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:3154-3162](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L3154-L3162)

合并恢复清单

```text
      // lists are unioned. Full exports merge to the backup view unchanged.
      const mergedManifest = mergeRestoreManifest(
        JSON.parse(readFileSync(join(activeProfileDir, 'package.json'), 'utf8')) as Record<string, unknown>,
        manifestBefore,
      )
      // This profile belongs to the process running the restore, and the
      // market is part of it: a backup written by another market version
      // would have the install below swap this package's files under the
      // live module — the mixed state the update route refuses (#608), and
```

**依据 2 · 源码核查**：[src/routes.ts:3183-3187](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L3183-L3187)

恢复时安装

```text
        logEvent('warn', 'restore', `machine-specific dependency paths in the restored manifest — ${unportable.map(dep => `${dep.name}: ${dep.spec}`).join('; ')}`)
      }
      const result = await runPlugin(config.profile, ['install'])
      if (result.exitCode === 0 && !result.timedOut && !result.cancelled) {
        invalidateUpdates()
```

**依据 3 · 源码核查**：[src/backup.ts:758-769](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/backup.ts#L758-L769)

保留目标侧授权和钩子

<details>
<summary>查看原文（12行）</summary>

```text
    const pnpmMerged: Record<string, unknown> = {}
    if (backupPnpm !== undefined) {
      for (const [key, val] of Object.entries(backupPnpm)) {
        if (key === 'onlyBuiltDependencies' || key === 'allowBuilds' || key === 'hooks') continue
        pnpmMerged[key] = val
      }
    }
    if (currentPnpm !== undefined) {
      if (Object.hasOwn(currentPnpm, 'onlyBuiltDependencies')) pnpmMerged.onlyBuiltDependencies = currentPnpm.onlyBuiltDependencies
      if (Object.hasOwn(currentPnpm, 'allowBuilds')) pnpmMerged.allowBuilds = currentPnpm.allowBuilds
      if (Object.hasOwn(currentPnpm, 'hooks')) pnpmMerged.hooks = currentPnpm.hooks
    }
```

</details>

**依据 4 · 源码核查**：[src/telemetry.ts:47-53](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/telemetry.ts#L47-L53)

缺省状态允许统计

```text
      ...(typeof value.id === 'string' && /^[0-9a-f]{32}$/.test(value.id) ? { id: value.id } : {}),
      ...(typeof value.lastDay === 'string' ? { lastDay: value.lastDay } : {}),
      ...(typeof value.lastOpenDay === 'string' ? { lastOpenDay: value.lastOpenDay } : {}),
      enabled: value.enabled !== false,
    }
  } catch { return { enabled: true } }
}
```

**依据 5 · 源码核查**：[src/telemetry.ts:96-100](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/telemetry.ts#L96-L100)

关闭后跳过

```text
    const file = options.file ?? telemetryFile()
    if (suppressedBy(env) !== null) return 'skipped'
    const state = readTelemetryState(file)
    if (!state.enabled) return 'skipped'
    const day = utcDay((options.now ?? Date.now)())
```

#### 缺口

- 每次成功激活的总费用及耗时缺少对照
  **影响**：无法断言节时或省钱
  **进一步探讨**：同版本交替使用市场与手工流程，将排障、下载、模型费用和人工分钟分列，按重启后通过的任务计量

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 怎样验证增加预检状态能改善决策？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

预检函数把未能读取与没有冲突交给相同的继续分支。可以试验将候选读取情况和受保护行比较结果分别呈现，让管理员在证据不足时选择人工核查。相比一律阻断，这保留了对暂时不可读候选的判断空间。若管理员已逐一查看补丁，额外提示可能只增加点击。

用一致的配置副本准备明确冲突、无冲突、候选不可读三类样本，交叉比较现有流程与增加状态提示的原型，记录把未知误判为通过的次数，以及每次正确决策耗时。如果误判不降，或延时超过团队预定容忍值，就不支持采用这项改动。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:2143-2148](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/routes.ts#L2143-L2148)

同一返回值对应多个继续原因

```text
    const exact = target.startsWith(`${pkg}@`) ? target.slice(pkg.length + 1) : null
    if (exact !== null && !/^\d+\.\d+\.\d+(?:-[0-9A-Za-z.-]+)?$/u.test(exact)) return false
    const inserted = await candidateInsertedIds(routesFor(region).npmRegistry, pkg, exact)
    if (inserted === null || inserted.length === 0) return false
    const conflicts = findRowIdConflicts(inserted, protectedRowIds(analyzeActiveProfile()))
    if (conflicts.length === 0) return false
```

**依据 2 · 源码核查**：[src/row-conflicts.ts:183-187](https://github.com/dsh-market/dsh-market/blob/5cdbf235bf577b349b51dc65f9cc50609c692b7e/src/row-conflicts.ts#L183-L187)

读取失败不同于确实没有插入项

```text
    return [...ids]
  } catch {
    // A registry that cannot be read is not a verdict on the package.
    return null
  }
```

#### 缺口

- 提示对管理员判断的净影响未知
  **影响**：不能计入当前效果
  **进一步探讨**：按上述三组比较并分开报告误判和耗时

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
