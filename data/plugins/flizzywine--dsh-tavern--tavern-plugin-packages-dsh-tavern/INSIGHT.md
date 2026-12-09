# DSH Tavern 桌面启动器

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[3ae9a86](https://github.com/flizzywine/dsh-tavern/tree/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern)

<!-- BEGIN META -->
[![GitHub ★ 1,922](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C922&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/flizzywine/dsh-tavern) [![npm 30d 9,302](https://img.shields.io/static/v1?label=npm+30d&message=9%2C302&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern)
<!-- END META -->

> **功能**：在官方 DeepSeek Harness 桌面和 DSH NEXT 中安装、切换及管理 Tavern Profile。

> **亮点**：[Q01](#research-q01) 的任务回执把桌面关闭与目录处置接入同一入口。[Q03](#research-q03) 所述的中断记录和受控恢复提供明确的停止边界。

> **主要限制**：[Q02](#research-q02) 的认证取决于目标宿主。即使传输成功，仍须按 [Q03](#research-q03) 核对回执、活动选择与备份，分别确认操作和恢复完成。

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
  - [Q01 · 哪些工作由 Tavern 启动器代办，哪些必须回宿主处理？](#detail-section-11)
  - [Q02 · 新版认证分工改变哪条处理链，如何识别通信与业务故障？](#detail-section-12)
  - [Q03 · 上次更新中断，何时可以恢复，NEXT 退出如何判断？](#detail-section-13)
  - [Q04 · 切换成功后首次、再次启动有何差异？](#detail-section-14)
  - [Q05 · 怎样在可恢复前提下试点，哪些结果会推翻收益假设？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经使用 Tavern Profile 又需返回原版的桌面维护者，要求每次切换后确认运行入口和用户数据仍然正确。

对照官方宿主原生的 Profile 选择，以及手工确认配置入口、关闭桌面、重新启动和回退。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 传统桌面切换 | 在原版 DSH 与 Tavern 入口之间切换 | 需兼容桌面和已验证的目录状态 |
| NEXT 安装和退出 | 安装更新或隔离 Tavern 并恢复选择 | NEXT 使用原生 Profile，数据须单独查验 |
| 应用更新管理 | 检查更新和安排宿主配合 | 取决于宿主类型、updater 和退出状态 |
| 任务回执和续接 | 查看后台结果并维持一次明确选择 | 成功回执需再核对重开，进程和标记生命周期不同 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容官方 DSH 或 DSH NEXT | 对应宿主必需 | 装载双端模块并管理 Profile | 对照原生 Profile 操作 |
| Connection 与宿主认证 | 管理请求必需 | 识别合法浏览器会话 | 不以素材加载推断已授权 |
| 可核对的本地目录与备份 | 管理操作需要 | 提交或回滚目录和选择 | 保留原状态检查日志 |
| Tavern 应用 updater | 对应更新需要 | 检查并安排应用更新 | 不在现场强行重启 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户检查走传统还是 NEXT 原生选择，备份试验目录 | 不动正在运行的真实 Profile |
| 安排 | 在宿主提交测试切换并记录任务标识 | 仅表示排队 |
| 核对 | 对照任务结果、实际目录和重开 | 日志不完整则停止继续操作 |
| 退出 | 还原入口和活动选择，核实用户数据位置 | 未恢复先保留备份和日志 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 测试宿主、Profile 与备份空间 | 确认宿主和权限范围 | 实际空间与现金成本未知 |
| 持续使用 | 后台助手和重开占用 | 核对回执及实时入口 | 切换耗时及失败率未知 |
| 失败恢复 | 原目录、隔离目录与日志需要暂存 | 手工查记录、活动选择和用户数据 | 无恢复耗时实证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 受控切换 | 已知任务标识连接排队和后台回执 | 目标版本宿主实际成功率 |
| 重开续接 | 有一次性记录、有效期和进程标记 | 异常重开后的用户体验 |
| 回滚 | 日志与备份有分阶段保留与边界 | 所有 Windows 或 NEXT 实际路径能否恢复 |

> **思考**：[Q02](#research-q02) 的认证取决于目标宿主。即使传输成功，仍须按 [Q03](#research-q03) 核对回执、活动选择与备份，分别确认操作和恢复完成。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的任务回执把桌面关闭与目录处置接入同一入口。[Q03](#research-q03) 所述的中断记录和受控恢复提供明确的停止边界。

把授权请求、排队、持久回执和界面重开拆成可观察阶段，并限定目录占用重试与任务所有权。完整性门槛优先于自动打开桌面，便于人工接手。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的认证取决于目标宿主。即使传输成功，仍须按 [Q03](#research-q03) 核对回执、活动选择与备份，分别确认操作和恢复完成。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先备份并用测试 Profile，独立核对排队、两次启动和原入口。任务回执需恢复或目录与状态分歧时保留证据，回到受控原生配置。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

证据来自固定子包和安装恢复源码，真实宿主的认证、文件占用、重启和收益均待验证。

- 已检查：作者 README、包清单、源码路径 bin/desktop-profile-installation.mjs、bin/original-bridge-update.mjs、tavern-plugin/packages/dsh-tavern/README.md、tavern-plugin/packages/dsh-tavern/cordis.patch.yml、tavern-plugin/packages/dsh-tavern/index.js、tavern-plugin/packages/dsh-tavern/lib/helper.mjs、tavern-plugin/packages/dsh-tavern/lib/installation.mjs、tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs、tavern-plugin/packages/dsh-tavern/lib/worker.mjs、tavern-plugin/packages/dsh-tavern/package.json 及固定范围 inventory；组件：tavern-plugin/packages/dsh-tavern。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包与同仓直接安装恢复链。涉及静态资源、宿主认证及本机目录事务，未评价 Tavern 故事和角色功能。
- 下一步：复核目标宿主上的会话准入和失败回执，以有备份的隔离目录测试首次及第二次启动和中断状态。

**分析版本**

- **仓库**：[flizzywine/dsh-tavern](https://github.com/flizzywine/dsh-tavern)
- **版本号**：1.5.4（[固定提交 3ae9a86](https://github.com/flizzywine/dsh-tavern/tree/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出一个待验证假设。把切换、重开和恢复各阶段留回执，能在频繁往返两套配置时降低人工返工。

复核目标宿主上的会话准入和失败回执，以有备份的隔离目录测试首次及第二次启动和中断状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1199 | 1084 | 84 | — |
| .mjs | source | 13 | 2337 | 2029 | 201 | — |
| .md | source | 1 | 288 | — | — | 5012 |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/flizzywine/dsh-tavern/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 132](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=132&color=737b86&logo=github)](https://github.com/flizzywine/dsh-tavern/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 133](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=133&color=737b86&logo=github)](https://github.com/flizzywine/dsh-tavern/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：兼容更新后，Tavern Profile 管理的请求、切换、故障恢复和退出有哪些能独立核查的状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些工作由 Tavern 启动器代办，哪些必须回宿主处理？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

须在官方桌面反复切换原版 DSH 和 Tavern 的人，可以用启动器安排操作并核对回执，省去自行改 Profile 目录、找占用进程、启动桌面和追查进程状态。传统 GUI 写死 desktop，因此切换经独立助手在桌面退出后处置已验证的入口；NEXT 原生支持独立 Profile，这个子包拒绝在 NEXT 走传统链接、取消链接或迁移接口。首次安装有显式确认和安装环境判断。CLI 路径仅在注入 Tavern updater 时提供更新状态及有限更新操作，不执行桌面重启；成就库走单独的读取分支，不是 Profile 是否正常的依据。对于官方桌面，更新重启请求还需要 updater 告知已经准备好等待退出。排队返回只说明任务已安排，用户仍需按同一任务标识核对结果和实际打开的 Profile。具备官方原生 Profile 切换能力的用户，先以原生流程作为对照。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:87-114](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L87-L114)

传统桌面与 NEXT 分流、确认、宿主环境、后台调度。

<details>
<summary>查看原文（28行）</summary>

```text
async function runSwitch(mode, paths, payload, updateInstallation) {
  const request = typeof payload === 'object' && payload !== null ? payload : {}
  const next = paths.host === 'next'
  if (next && ['link', 'unlink', 'relocate'].includes(mode)) fail('unsupported', 'NEXT 使用原生 Profile 切换，酒馆 Profile 必须保留为独立目录。')
  if (mode === 'install' && (request.confirmed !== true || (!updateInstallation && !canInstallTavern(paths)))) {
    fail('install-unavailable', '请在桌面的原版配置中确认首次安装。')
  }
  if (mode === 'link' && basename(paths.activeDir) !== 'desktop') {
    fail(
      'not-desktop',
      `This Harness is running profile "${paths.activeName}" (${paths.activeDir}), which you already chose by hand. `
      + 'The profile link exists only for the Desktop app, which hardcodes profiles/desktop; start the app, or run `dsh --profile <name>` instead.',
    )
  }
  const management = ['relocate', 'uninstall'].includes(mode)
    ? validateInstallationRequest(paths, mode, request) : undefined
  const target = mode === 'link' ? validateTarget(paths, request.target) : undefined
  const relaunch = next || mode === 'install' ? process.execPath : detectAppExe()
  if (!process.versions.electron || !process.send || process.ppid <= 1) {
    fail('not-desktop', '请在 DSH 桌面中执行此操作。')
  }
  // Snapshot before quitting: detached children lose a trustworthy parent once it exits.
  const ownership = await captureOwnedProcesses([process.pid, process.ppid])
  const result = scheduleSwitch({ ...management, mode, host: paths.host, appDir: updateInstallation?.logicalAppDir,
    home: paths.home, profilesRoot: management?.profilesRoot ?? paths.profilesDir, liveDir: management?.liveDir ?? paths.activeDir,
    activeName: paths.activeName, targetDir: target?.dir, stateDir: paths.stateDir,
    stamp: new Date().toISOString().replace(/[:.]/g, '-') + '-' + process.pid,
    pids: [process.pid, process.ppid], ownership, relaunch })
```

</details>

**依据 2 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:139-164](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L139-L164)

CLI、成就读取、桌面更新和 Profile 操作分流。

<details>
<summary>查看原文（26行）</summary>

```text
async function handleCall(ctx, endpoint, payload) {
  try {
    const paths = launcherPaths(ctx)
    if (endpoint === 'achievements') {
      const sourceRoot = paths.host === 'cli' ? undefined : inspectInstallation(paths).appDir
      return { ok: true, value: await readAchievementLibrary(paths.home, { sourceRoot }) }
    }
    if (paths.host === 'cli') {
      const updater = ctx.get?.('tavernApplicationUpdater')
      if (endpoint === 'status') return { ok: true, value: { host: 'cli', updateSupported: Boolean(updater) } }
      const method = updateActions.get(endpoint)
      if (!method || method === 'restart') fail('unsupported', '此操作仅适用于桌面宿主。')
      if (!updater) fail('update-unavailable', '酒馆更新服务尚未加载。')
      return { ok: true, value: { ...await updater[method](), canUpdate: true } }
    }
    if (endpoint === 'status') return { ok: true, value: statusPayload(paths) }
    if (endpoint === 'set-default') {
      if (paths.host === 'next' || !isOfficialDesktopApp() || basename(paths.activeDir) !== 'desktop') fail('not-desktop', '请在官方桌面中设置默认配置。')
      if (payload?.profile === 'tavern') validateTarget(paths, 'tavern')
      return { ok: true, value: setDefaultProfile(paths.home, payload?.profile) }
    }
    if (endpoint === 'restart-update') return { ok: true, value: confirmNextUpdate(paths, payload?.stamp) }
    if (updateActions.has(endpoint)) return { ok: true, value: await runUpdate(updateActions.get(endpoint), paths) }
    if (['link', 'unlink', 'install', 'relocate', 'uninstall'].includes(endpoint)) return { ok: true, value: await runSwitch(endpoint, paths, payload) }
    if (endpoint === 'shortcut' && paths.host !== 'next') return { ok: true, value: createTavernShortcut({ paths }) }
    if (endpoint === 'openOriginal') return { ok: true, value: openOriginal() }
```

</details>

**依据 3 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:60-74](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L60-L74)

桌面版本等待退出及 NEXT 更新准备的各自条件。

<details>
<summary>查看原文（15行）</summary>

```text
  const updater = await installedUpdater.service
  if (method === 'restart') {
    if (next || !isOfficialDesktopApp()) fail('not-desktop', '请在官方 DeepSeek Harness 中重启应用。')
    const current = await updater.status()
    if (!current.awaitingDesktopExit) fail('update-not-ready', '新版尚未准备好，或当前更新已结束。')
    const closesApp = await requestDesktopQuit({ pid: process.ppid, executable: process.execPath })
    return { ...current, canUpdate, closesApp }
  }
  if (next && method === 'start') {
    const current = await updater.check()
    if (!['update-available', 'repair-required'].includes(current.phase)) return { ...current, canUpdate }
    const scheduled = await runSwitch('install', paths, { confirmed: true }, installation)
    return { ...current, canUpdate: false, scheduled }
  }
  return { ...await updater[method](), canUpdate }
```

</details>

**依据 4 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/worker.mjs:150-169](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/worker.mjs#L150-L169)

工作器按任务标识留结果并等待桌面退出。

<details>
<summary>查看原文（20行）</summary>

```text
    log = message => appendFileSync(join(request.stateDir, 'last-run.log'), new Date().toISOString() + ' ' + message + '\n')
    const persist = result => writeFileSync(join(request.stateDir, 'last-result.json'), JSON.stringify({
      mode: request.mode, stamp: request.stamp, finishedAt: new Date().toISOString(),
      logPath: join(request.stateDir, 'last-run.log'), ...result,
    }), { mode: 0o600 })
    log(`已排队 ${request.stamp} (${request.mode})。`)
    try {
      const stagedUpdate = stagesNextUpdate(request)
      const waitForDesktop = async () => {
        if (request.ownership) await waitOwned(request.ownership)
        else await wait(request.pids)
        exited = true
        // NEXT terminals can outlive the GUI. The installer independently checks
        // for other desktops and rolls back if an open handle blocks publication.
        if (!stagedUpdate && ['install', 'relocate', 'uninstall'].includes(request.mode) && request.ownership?.descendants?.length) {
          await waitOwned({ roots: request.ownership.descendants }, { timeout: 15000 })
        }
      }
      if (!stagedUpdate && (request.mode !== 'install' || request.host === 'next')) await waitForDesktop()
      let cleaned = false
```

</details>

#### 缺口

- 官方桌面和 NEXT 实际装载未发生
  **影响**：不能把排队机制视为目标环境已可用
  **进一步探讨**：在测试 Profile 对照任务标识、最终结果与实际入口

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版认证分工改变哪条处理链，如何识别通信与业务故障？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

主路径仍由 DSH Connection 服务注册 RPC 频道，插件把注销交给宿主作用域。注册不可用才提供自身 Web 备用通道。当前版明确将管理通道声明为需认证，将图标与成就插画等固定静态资源声明为匿名读取，静态处理器只响应读取请求。对于宿主传入的请求身份，插件以宿主已经进行了准入为前提并识别信号取消；缺少宿主身份对象时，代码还适配不同的 Connection 认证接口。这里的设计依赖目标宿主兑现自己的认证、受信来源和会话语义。备用通道的认证失败与请求结构失败作为传输响应区分，完成派发后 HTTP 200 的 result.ok 仍可为 false。因而 UI 能加载图片、HTTP 连通和目录操作成功是三个需分开验证的事实。相对基线，这是权限声明与跨版本接线补齐，差异没有替换 Profile 后台事务。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:190-205](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L190-L205)

宿主身份与不同 Connection 认证接口的兼容分支。

<details>
<summary>查看原文（16行）</summary>

```text
function rejectRequest(ctx, req, peer) {
  if (peer !== undefined) return peer?.signal?.aborted ? 401 : undefined
  try {
    if (typeof ctx.connection?.requestRejection === 'function') {
      return ctx.connection.requestRejection({ headers: req.headers })
    }
    const auth = ctx.get?.('connection.authentication')
    if (auth && typeof auth.authenticate === 'function') {
      if (typeof ctx.connection?.isTrustedRequest === 'function' && !ctx.connection.isTrustedRequest({ headers: req.headers })) return 403
      const admission = auth.authenticate({ headers: req.headers })
      return admission && 'rejection' in admission ? admission.rejection : undefined
    }
    if (typeof ctx.connection?.admit === 'function') {
      const admission = ctx.connection.admit({ headers: req.headers })
      return admission && 'rejection' in admission ? admission.rejection : undefined
    }
```

</details>

**依据 2 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:269-287](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L269-L287)

开放读取的是清单内固定资源。

<details>
<summary>查看原文（19行）</summary>

```text
    ...['medal', 'badges', 'paper', 'icons'].map(asset => [
      `${CHANNEL}/achievement-${asset}.webp`, `achievement-${asset}.webp`, 'image/webp',
    ]),
    [`${CHANNEL}/achievement-art.css`, 'achievement-art.css', 'text/css; charset=utf-8'],
  ]) {
    const image = readFileSync(new URL('./assets/' + filename, import.meta.url))
    ctx.effect(() => ctx.webServer.register({
      kind: 'exact',
      path: route,
      auth: 'anonymous',
      handler(req, res) {
        if (req.method !== 'GET' && req.method !== 'HEAD') {
          res.writeHead(405, { allow: 'GET, HEAD' }).end()
          return
        }
        res.writeHead(200, { 'content-type': type, 'content-length': image.length })
        res.end(req.method === 'HEAD' ? undefined : image)
      },
    }), 'profile-bridge: ' + filename)
```

</details>

**依据 3 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:290-311](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L290-L311)

优先共享频道，备用入口声明需认证并区分拒绝。

<details>
<summary>查看原文（22行）</summary>

```text
  // Preferred: the Connection service's own channel registry (it also applies the
  // browser-trust fence and session authentication).
  try {
    const disposer = ctx.connection.rpc.handle(CHANNEL, async (endpoint, payload) => handleCall(ctx, endpoint, payload))
    ctx.effect(() => disposer, 'profile-bridge: shared rpc channel')
    return
  } catch (error) {
    ctx.logger?.debug?.(`profile-bridge: connection.rpc.handle unavailable (${String(error?.message ?? error)}); serving the channel directly`)
  }

  // Fallback: the same envelope on our own Web route, guarded by the same fence.
  const route = {
    kind: 'prefix',
    path: CHANNEL,
    auth: 'required',
    handler: async (req, res, peer) => {
      try {
        const rejection = rejectRequest(ctx, req, peer)
        if (rejection !== undefined) {
          res.writeHead(rejection, { 'content-type': 'text/plain; charset=utf-8' })
          res.end(rejection === 401 ? 'unauthorized' : 'forbidden')
          return
```

</details>

**依据 4 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:320-330](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L320-L330)

业务结果仍在响应体内。

<details>
<summary>查看原文（11行）</summary>

```text
        const message = await readJsonBody(req)
        const rpcId = typeof message?.rpcId === 'string' ? message.rpcId : 'invalid-request'
        if (message?.type !== 'client-request' || typeof message.method !== 'string' || message.method !== endpoint) {
          sendJson(res, 400, {
            type: 'server-response',
            rpcId,
            result: { ok: false, error: { code: 'bad-request', message: 'the client-request envelope must name this endpoint' } },
          })
          return
        }
        sendJson(res, 200, { type: 'server-response', rpcId, result: await handleCall(ctx, endpoint, message.payload) })
```

</details>

**依据 5 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:166-175](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L166-L175)

业务错误的稳定封装。

<details>
<summary>查看原文（10行）</summary>

```text
  } catch (error) {
    return {
      ok: false,
      error: {
        code: typeof error?.code === 'string' ? error.code : 'bridge-error',
        message: error instanceof Error ? error.message : String(error),
        // The Connection client rejects a failure without a details record.
        details: {},
      },
    }
```

</details>

#### 缺口

- 未在任何目标 Host 版本观察真实准入结果
  **影响**：不能用静态权限声明证明实际宿主授权行为或各版本都能正常请求
  **进一步探讨**：在隔离宿主以无敏 Profile 核对正常登录、会话结束、静态素材与失败回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 上次更新中断，何时可以恢复，NEXT 退出如何判断？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

工作器只在存在可验证的所有权记录且操作类型允许时尝试清理相关进程，未知占用一般等待。安装和目录处理对短暂的 Windows 占用有限重试，还存在命名冲突与所有权失效等需要人工恢复的状态。固定版本的 helper 仍拒绝未完成的 bridge 更新，只是提示从检查备份改为由安装器重跑恢复。实际安装入口确实先调用恢复函数，但只有可读取、受管的 preparing 才进入恢复流程，事务所有者仍活着时不会回滚，日志或路径冲突也可导致恢复失败。日志不可读或人工恢复状态不能按提示当成已经安全，更不能用重启验证破坏性目录操作。NEXT 卸载将代码和 Profile 隔离保留，提交时按原状态把活动选择切回 desktop，独立数据路径继续保留。如果后续失败，依次尝试撤回目录操作、安装记录及原选择，回滚失败会要求人工保留备份及日志。工作器遇到这一状态不会自动重开桌面。退出须分别检查激活状态、入口目录和数据位置，不能只看窗口关闭。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/helper.mjs:358-377](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/helper.mjs#L358-L377)

固定版本日志门槛和重跑指引。

<details>
<summary>查看原文（20行）</summary>

```text
function assertBridgeUpdateComplete(stateDir) {
  const file = join(stateDir, 'bridge-update.json')
  if (!present(file)) return
  try {
    trustedHome(dirname(resolve(stateDir))).ordinary(file)
    const record = JSON.parse(readFileSync(file, 'utf8'))
    if (record.schemaVersion === 1 && ['completed', 'rolled-back'].includes(record.phase)) return
  } catch {}
  throw Object.assign(new Error(`原版切换组件更新尚未安全结束，未安排切换；重新运行安装器会自动恢复中断的更新（记录：${file}）。`), { code: 'recovery-required', recoveryRequired: true })
}

function assertManagementJournalComplete(stateDir) {
  const file = join(stateDir, 'installation-operation.json')
  if (!present(file)) return
  try {
    trustedHome(dirname(resolve(stateDir))).ordinary(file)
    const record = JSON.parse(readFileSync(file, 'utf8'))
    if (record.schemaVersion === 1 && ['completed', 'rolled-back'].includes(record.phase)) return
  } catch {}
  throw Object.assign(new Error(`安装管理记录尚未安全结束；请先检查备份与 ${file}，未安排切换。`), { code: 'recovery-required', recoveryRequired: true })
```

</details>

**依据 2 · 源码核查**：[bin/desktop-profile-installation.mjs:89-105](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/bin/desktop-profile-installation.mjs#L89-L105)

同仓安装入口在进一步处置前调用恢复。

<details>
<summary>查看原文（17行）</summary>

```text
// Existing installs retain their independent original profile and refresh only its
// bridge. Tavern-active updates need no Desktop shutdown or profile replacement.
export function beginDesktopProfileInstallation({ home, sourceRoot, host = 'desktop', guiRoot, preparingForPid, launcherGate, prepareNext = false, checkStopped = (allowedPid) => assertDesktopStopped([home], { requireGuiClosed: true, guiRoot, preparingForPid: allowedPid }), rename = renameSync, retry = {} }) {
  const moveDirectory = (from, to) => renameWithRetrySync(from, to, { ...retry, rename })
  recoverInterruptedBridgeUpdate(home, { rename })
  const profiles = path.join(home, 'profiles'), live = path.join(profiles, 'desktop'), tavern = path.join(profiles, 'tavern')
  let replacesNext = hasNextTavern(home)
  const interrupted = (() => { try { return JSON.parse(readFileSync(path.join(home, 'profile-bridge', 'install.json'), 'utf8')).phase === 'preparing' } catch { return false } })()
  const linkedToTavern = present(live) && lstatSync(live).isSymbolicLink() && present(tavern) && realpathSync(live) === realpathSync(tavern)
  const registryFile = path.join(home, 'profile-bridge', 'installation.json')
  const hasInstallationRecord = present(registryFile)
  const installationRecord = (() => {
    try {
      return JSON.parse(readFileSync(registryFile, 'utf8'))
    } catch (error) {
      if (error.code === 'ENOENT') return null
      throw Error(`安装位置记录不可读，请先恢复安装管理记录与备份：${error.message}`)
```

</details>

**依据 3 · 源码核查**：[bin/original-bridge-update.mjs:114-127](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/bin/original-bridge-update.mjs#L114-L127)

准备阶段与事务所有者退出条件，失败保留证据。

<details>
<summary>查看原文（14行）</summary>

```text
// An installer killed mid-update (e.g. a stopped debug start) leaves its journal
// in preparing. Once the process holding its switch fence is gone, finish that
// rollback from the journal; the fence it left is then reclaimed as stale.
export function recoverInterruptedBridgeUpdate(home, { rename = renameSync } = {}) {
  home = installationLocation.trustedHome(home).physical
  const state = path.join(home, 'profile-bridge'), journalFile = path.join(state, 'bridge-update.json')
  ordinary(state)
  if (!present(journalFile) || lstatSync(journalFile).isSymbolicLink()) return
  const journal = JSON.parse(readFileSync(journalFile, 'utf8'))
  if (journal.schemaVersion !== 1 || journal.phase !== 'preparing') return
  const owner = transactionOwner(state, journal)
  if (processAlive(owner)) throw unsafe(`切换组件更新仍在进程 ${owner} 中进行，请等它结束后重试；若该进程已不是安装器，结束它后重试会自动恢复。`)
  try { revertJournal(journal, journalFile, path.join(state, 'installation-operation.json'), rename) }
  catch (error) { throw unsafe(`上次中断的切换组件更新自动恢复失败，请勿启动桌面或切换；保留 ${journalFile} 与备份：${error.message}`) }
```

</details>

**依据 4 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/installation.mjs:17-23](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/installation.mjs#L17-L23)

Windows 限定重试。

```text
  // A Windows reader or scanner can briefly lock the previous record.
  for (let retry = 0; ; retry++) {
    try { fs.renameSync(temp, file); break } catch (error) {
      if (process.platform !== 'win32' || !['EPERM', 'EACCES', 'EBUSY'].includes(error.code) || retry >= 5) throw error
      Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 10 * (retry + 1))
    }
  }
```

**依据 5 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/installation.mjs:257-294](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/installation.mjs#L257-L294)

NEXT 卸载隔离目录、更改活动状态和回滚。

<details>
<summary>查看原文（38行）</summary>

```text
    } else {
      // Quarantine both code and profile; never delete user data or backups.
      for (const e of entries.filter(e => e.kind !== 'data')) {
        const backup = e.source + '.switch-removed-' + stamp
        await move(e.source, backup); journal.retained.push(backup); persist(journalFile, journal)
        if (e.from !== e.source) { const aliasBackup = e.from + '.switch-removed-' + stamp; await move(e.from, aliasBackup); journal.retained.push(aliasBackup); persist(journalFile, journal) }
      }
      if (previousNextProfile) {
        persist(nextProfileFile, { ...previousNextProfile, active: 'desktop' })
        nextProfileWritten = true
      }
      persist(registryFile, { schemaVersion: 1, phase: 'uninstalled', retained: journal.retained, dataDir: fresh.installation.dataDir }); registryWritten = true
    }
    journal.phase = 'completed'; persist(journalFile, journal)
    return { changed: true, mode: request.mode, destination: request.destination, retained: journal.retained, dataDir: request.mode === 'relocate' ? path.join(request.destination, 'data') : fresh.installation.dataDir }
  } catch (error) {
    try {
      ownership?.assertOwnership()
      for (const action of [...journal.actions].reverse()) {
        if (!action.done) continue
        if (action.type === 'link' && present(action.from)) {
          if (!fs.lstatSync(action.from).isSymbolicLink() || !same(path.resolve(path.dirname(action.from), fs.readlinkSync(action.from)), action.to)) fail(`恢复时发现链接改变：${action.from}`)
          guard(() => { try { fs.unlinkSync(action.from) } catch (unlinkError) {
            if (process.platform !== 'win32' || !['EPERM', 'EISDIR'].includes(unlinkError.code)) throw unlinkError
            fs.rmdirSync(action.from) // Windows junction itself only; never recursive.
          } })
        } else if (action.type === 'move' && present(action.to)) {
          if (present(action.from)) fail(`恢复路径冲突：${action.from}`)
          await renameWithRetry(action.to, action.from, { ...retry, rename: ownedRename })
        }
      }
      if (registryWritten) {
        if (previousRegistry === null) guard(() => fs.unlinkSync(registryFile))
        else persist(registryFile, JSON.parse(previousRegistry))
      }
      if (nextProfileWritten) persist(nextProfileFile, previousNextProfile)
      journal.phase = 'rolled-back'; journal.error = error.message; persist(journalFile, journal)
    } catch (rollback) { throw Object.assign(new Error(`操作失败且需人工恢复；请保留所有目录和日志 ${journalFile}：${rollback.message}`, { cause: error }), { code: 'recovery-required', recoveryRequired: true }) }
```

</details>

**依据 6 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/worker.mjs:169-200](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/worker.mjs#L169-L200)

按所有权清理、持久回执与人工恢复时不重启。

<details>
<summary>查看原文（32行）</summary>

```text
      let cleaned = false
      const result = await perform(request, { log, waitForDesktop: stagedUpdate ? waitForDesktop : undefined, retry: { onRetry: async ({ from, to, code, attempt }) => {
        log(`目录占用重试 ${attempt}: ${code} ${from} → ${to}`)
        if (!cleaned) {
          cleaned = true
          // Only identities captured while Desktop was still alive are eligible.
          // Unrelated sessions and unknown occupiers are never force-closed.
          if (request.ownership && !['relocate', 'uninstall'].includes(request.mode)) await cleanup(request.ownership, { log })
          else log('无可验证的桌面子进程记录；仅等待目录锁释放，不结束任何进程。')
        }
      } } })
      log(JSON.stringify(result))
      if (request.host !== 'next' && ['link', 'unlink'].includes(request.mode)) {
        try { recordProfileContinuation(request.home || dirname(resolve(request.stateDir)), request.mode === 'link' ? 'tavern' : 'desktop') } catch {}
      }
      const message = stagedUpdate ? '酒馆更新完成。' : request.mode === 'install' ? '酒馆安装完成。' : '切换完成。'
      persist({ status: 'succeeded', message, updated: stagedUpdate })
      log(message)
    } catch (error) {
      failed = true
      recoveryRequired = error.recoveryRequired === true
      log('ERROR: ' + error.message)
      persist({ status: 'failed', message: error.message, code: error.code, recoveryRequired })
    }
  } catch (error) {
    failed = true
    log('ERROR: ' + error.message)
  } finally {
    if (exited && !recoveryRequired && request?.relaunch) {
      try { relaunch(request.relaunch, { continueProfile: request.host !== 'next' }); log('已重新打开桌面。') } catch (error) { log('ERROR: 无法重新打开桌面：' + error.message) }
    }
    if (recoveryRequired) log('入口需要手动恢复，未重新打开桌面；请保留备份和日志。')
```

</details>

#### 缺口

- 没有在实际 Windows 目录占用、退出与中断情境执行
  **影响**：无法确认重跑会恢复具体一套历史目录
  **进一步探讨**：用有备份的隔离工作区检查正常退出、仍活跃安装器与需人工恢复的报告范围

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 切换成功后首次、再次启动有何差异？

**研究主题**：功能与机制、依赖、兼容与流程、效果与总成本

#### 完整回答

传统 link 或 unlink 成功后，工作器尝试写入带目标 Profile 与过期时间的一次性记录，写失败不阻断写入成功回执。记录有效期两分钟，通过改名认领，只有身份和时间都匹配才跳过默认自动切换；不匹配也消费记录。桌面桥接重启另外携带本次会话的进程标记。Host 只在官方桌面且活动入口名为 desktop 的新进程执行一次默认检查；同进程插件重载不会反复触发。下一次独立启动如果既没有进程标记也没有有效的续接记录，则按已保存的启动偏好选择原版或 Tavern。操作成功和重新打开桌面分属不同步骤，后者失败可出现在成功回执之后，需另外看日志和实际 Profile。NEXT 不继承传统一次性链接入口，采用自己原生的选择记录。验证退出时，应分别观察切换后重开和下一次独立启动，以免把预期的默认恢复误读为切换丢失。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs:6-9](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs#L6-L9)

区分桥接重启与普通启动，明确续接期限。

```text
// A bridge-controlled restart continues the selected session. A fresh launch
// from the official app entry has no marker and applies the saved preference.
export const SESSION_SWITCH_ENV = 'DSH_TAVERN_CONTINUE_PROFILE'
const CONTINUATION_TTL_MS = 2 * 60 * 1000
```

**依据 2 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs:23-52](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs#L23-L52)

一次性记录写入与按目标和时间消费。

<details>
<summary>查看原文（30行）</summary>

```text
export function recordProfileContinuation(home, profile, { now = Date.now } = {}) {
  if (!['desktop', 'tavern'].includes(profile)) return
  const file = continuationFile(home)
  mkdirSync(join(home, 'profile-bridge'), { recursive: true })
  const temporary = file + '.' + randomUUID() + '.tmp'
  try {
    writeFileSync(temporary, JSON.stringify({ schemaVersion: 1, profile, expiresAt: now() + CONTINUATION_TTL_MS }) + '\n', { flag: 'wx', mode: 0o600 })
    renameSync(temporary, file)
  } finally {
    try { rmSync(temporary, { force: true }) } catch {}
  }
}

export function consumeProfileContinuation(home, currentProfile, { now = Date.now } = {}) {
  let claimed
  try {
    const file = continuationFile(home)
    const candidate = file + '.' + randomUUID() + '.consumed'
    renameSync(file, candidate)
    claimed = candidate
    const value = JSON.parse(readFileSync(claimed, 'utf8'))
    return value?.schemaVersion === 1
      && value.profile === currentProfile
      && Number.isFinite(value.expiresAt)
      && value.expiresAt >= now()
  } catch {
    return false
  } finally {
    if (claimed) try { rmSync(claimed, { force: true }) } catch {}
  }
```

</details>

**依据 3 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs:75-94](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs#L75-L94)

默认偏好与进程标记的优先关系。

<details>
<summary>查看原文（20行）</summary>

```text
export function initializeDefaultProfile(home, currentProfile) {
  // Preserve the explicitly selected default from older launcher releases once.
  // Thereafter switching never writes this setting.
  if (!existsSync(preferenceFile(home))) setDefaultProfile(home, currentProfile === 'tavern' ? 'tavern' : null)
  return readDefaultProfile(home)
}

export function startupSwitchMode(currentProfile, defaultProfile, env = process.env) {
  if (env[SESSION_SWITCH_ENV] === '1' || !['desktop', 'tavern'].includes(currentProfile)) return undefined
  const desired = defaultProfile || 'desktop'
  if (desired === currentProfile) return undefined
  return desired === 'tavern' ? 'link' : 'unlink'
}

export function relaunchEnvironment(env, continueProfile = false) {
  const result = { ...env }
  delete result.ELECTRON_RUN_AS_NODE
  delete result[SESSION_SWITCH_ENV]
  if (continueProfile) result[SESSION_SWITCH_ENV] = '1'
  return result
```

</details>

**依据 4 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:249-266](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L249-L266)

每进程一次的官方桌面启动判定。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx) {
  // The official GUI hardcodes profiles/desktop. On a fresh process launch the
  // Host applies the saved preference using the existing guarded transaction.
  // Explicit switches carry a process-only continuation marker, so they do not
  // immediately bounce back to the default. Never repeat this on plugin reload.
  const startupKey = Symbol.for('dsh-tavern.startup-profile')
  const paths = launcherPaths(ctx)
  if (isOfficialDesktopApp() && basename(paths.activeDir) === 'desktop' && !globalThis[startupKey]) {
    globalThis[startupKey] = true
    Promise.resolve().then(async () => {
      const link = readLinkTarget(paths.activeDir)
      const current = link ? basename(link) : 'desktop'
      const preferred = initializeDefaultProfile(paths.home, current)
      const continued = consumeProfileContinuation(paths.home, current)
      const mode = continued ? undefined : startupSwitchMode(current, preferred)
      if (mode) await runSwitch(mode, paths, { target: 'tavern' })
    }).catch(error => ctx.logger?.warn?.(`默认配置未能应用：${error.message}`))
  }
```

</details>

**依据 5 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/worker.mjs:180-200](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/worker.mjs#L180-L200)

状态提交和重开分离。

<details>
<summary>查看原文（21行）</summary>

```text
      log(JSON.stringify(result))
      if (request.host !== 'next' && ['link', 'unlink'].includes(request.mode)) {
        try { recordProfileContinuation(request.home || dirname(resolve(request.stateDir)), request.mode === 'link' ? 'tavern' : 'desktop') } catch {}
      }
      const message = stagedUpdate ? '酒馆更新完成。' : request.mode === 'install' ? '酒馆安装完成。' : '切换完成。'
      persist({ status: 'succeeded', message, updated: stagedUpdate })
      log(message)
    } catch (error) {
      failed = true
      recoveryRequired = error.recoveryRequired === true
      log('ERROR: ' + error.message)
      persist({ status: 'failed', message: error.message, code: error.code, recoveryRequired })
    }
  } catch (error) {
    failed = true
    log('ERROR: ' + error.message)
  } finally {
    if (exited && !recoveryRequired && request?.relaunch) {
      try { relaunch(request.relaunch, { continueProfile: request.host !== 'next' }); log('已重新打开桌面。') } catch (error) { log('ERROR: 无法重新打开桌面：' + error.message) }
    }
    if (recoveryRequired) log('入口需要手动恢复，未重新打开桌面；请保留备份和日志。')
```

</details>

#### 缺口

- 未测宿主重开速度、标记读写失败和 NEXT 窗口行为
  **影响**：不能确认两次重开的入口符合实际用户预期
  **进一步探讨**：使用同一测试配置依序记录显式切换、首次重开与第二次独立启动

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样在可恢复前提下试点，哪些结果会推翻收益假设？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已认领 Tavern Profile 且要在原版和 Tavern 间反复切换的桌面维护者，可在有备份的测试环境走一次操作闭环，手工基线是使用宿主原生 Profile 或手工确认目录与重开状态。用同一套非生产目录记录选择、排队、最终状态、首次重开、下一次启动及回到原入口。NEXT 检查活跃选择恢复而非仅看卸载界面。路由返回拒绝、回执要求人工恢复、日志未写完或目录及活动选择不一致时终止下一次操作，保留原始备份并回到可验证的已知 Profile；先核对原目录及用户数据，再判断是否恢复工具。假设是启动器可以用任务标识和失败日志降低人工核对的返工，即使多一次进程交接。若重开失配或单次恢复比原生切换更耗人工，收益假设不成立。首次需要准备匹配的宿主和备份空间，持续有重开和核对成本，恢复可能需要人工检视和额外目录，未测具体耗时或现金支出。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:101-122](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/index.js#L101-L122)

宿主排队标识、条件和关闭状态。

<details>
<summary>查看原文（22行）</summary>

```text
  const management = ['relocate', 'uninstall'].includes(mode)
    ? validateInstallationRequest(paths, mode, request) : undefined
  const target = mode === 'link' ? validateTarget(paths, request.target) : undefined
  const relaunch = next || mode === 'install' ? process.execPath : detectAppExe()
  if (!process.versions.electron || !process.send || process.ppid <= 1) {
    fail('not-desktop', '请在 DSH 桌面中执行此操作。')
  }
  // Snapshot before quitting: detached children lose a trustworthy parent once it exits.
  const ownership = await captureOwnedProcesses([process.pid, process.ppid])
  const result = scheduleSwitch({ ...management, mode, host: paths.host, appDir: updateInstallation?.logicalAppDir,
    home: paths.home, profilesRoot: management?.profilesRoot ?? paths.profilesDir, liveDir: management?.liveDir ?? paths.activeDir,
    activeName: paths.activeName, targetDir: target?.dir, stateDir: paths.stateDir,
    stamp: new Date().toISOString().replace(/[:.]/g, '-') + '-' + process.pid,
    pids: [process.pid, process.ppid], ownership, relaunch })
  if (mode === 'install' && !next) return { ...result, mode, warnings: [], reopensApp: true }
  const closesApp = !next && await requestDesktopQuit({ pid: process.ppid, executable: relaunch }, {
    onError: error => {
      try { appendFileSync(result.logPath, new Date().toISOString() + ' 自动退出失败，可从托盘退出：' + error.message + '\n') } catch {}
    },
  })
  if (!next) recordPendingQuitStatus(paths.stateDir, result.stamp, closesApp)
  return { ...result, mode, target: target?.name, warnings: target?.warnings ?? [], closesApp, reopensApp: true }
```

</details>

**依据 2 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/installation.mjs:257-271](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/installation.mjs#L257-L271)

退出保留清单和 data 位置提供复核对象。

<details>
<summary>查看原文（15行）</summary>

```text
    } else {
      // Quarantine both code and profile; never delete user data or backups.
      for (const e of entries.filter(e => e.kind !== 'data')) {
        const backup = e.source + '.switch-removed-' + stamp
        await move(e.source, backup); journal.retained.push(backup); persist(journalFile, journal)
        if (e.from !== e.source) { const aliasBackup = e.from + '.switch-removed-' + stamp; await move(e.from, aliasBackup); journal.retained.push(aliasBackup); persist(journalFile, journal) }
      }
      if (previousNextProfile) {
        persist(nextProfileFile, { ...previousNextProfile, active: 'desktop' })
        nextProfileWritten = true
      }
      persist(registryFile, { schemaVersion: 1, phase: 'uninstalled', retained: journal.retained, dataDir: fresh.installation.dataDir }); registryWritten = true
    }
    journal.phase = 'completed'; persist(journalFile, journal)
    return { changed: true, mode: request.mode, destination: request.destination, retained: journal.retained, dataDir: request.mode === 'relocate' ? path.join(request.destination, 'data') : fresh.installation.dataDir }
```

</details>

**依据 3 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/worker.mjs:184-200](https://github.com/flizzywine/dsh-tavern/blob/3ae9a86b8e16360b2d0cb84ca1187ce90daa0fb6/tavern-plugin/packages/dsh-tavern/lib/worker.mjs#L184-L200)

失败、人工恢复及重启分阶段可观察。

<details>
<summary>查看原文（17行）</summary>

```text
      const message = stagedUpdate ? '酒馆更新完成。' : request.mode === 'install' ? '酒馆安装完成。' : '切换完成。'
      persist({ status: 'succeeded', message, updated: stagedUpdate })
      log(message)
    } catch (error) {
      failed = true
      recoveryRequired = error.recoveryRequired === true
      log('ERROR: ' + error.message)
      persist({ status: 'failed', message: error.message, code: error.code, recoveryRequired })
    }
  } catch (error) {
    failed = true
    log('ERROR: ' + error.message)
  } finally {
    if (exited && !recoveryRequired && request?.relaunch) {
      try { relaunch(request.relaunch, { continueProfile: request.host !== 'next' }); log('已重新打开桌面。') } catch (error) { log('ERROR: 无法重新打开桌面：' + error.message) }
    }
    if (recoveryRequired) log('入口需要手动恢复，未重新打开桌面；请保留备份和日志。')
```

</details>

#### 缺口

- 没有实地对照人工流程、空间峰值和恢复耗时
  **影响**：只支持有备份条件下的试点判断
  **进一步探讨**：按同一受控切换的首次、持续及恢复阶段记录人工干预次数和耗时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
