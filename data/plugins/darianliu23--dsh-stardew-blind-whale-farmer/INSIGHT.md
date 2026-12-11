# Blind Whale Farmer

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2fabe9a](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/tree/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer)
<!-- END META -->

> **功能**：在 DSH 中连接 Blind Whale Farmer 星露谷模组，同步游戏设置，并提供游戏操作入口与会话预设。

> **亮点**：把预设、设置同步和本地模组工具收拢到 DSH 入口，降低手工连接控制面所需动作。[Q01](#research-q01)

> **主要限制**：网关超时只停止等待，游戏仍可能执行；自动更新按文件写入，不能承诺一起恢复。[Q02](#research-q02)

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
  - [Q01 · 工具怎样按会话着陆并连接游戏？](#detail-section-11)
  - [Q02 · 超时和升级怎样影响模组状态与存档？](#detail-section-12)
  - [Q03 · 谁值得试，怎样分辨是否减少操作负担？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望由 DSH 协助部分星露谷模拟游玩的玩家，可把一次受控游戏任务放入独立测试会话。[Q01](#research-q01)

自己游玩，或手配 SMAPI 模组和 MCP 再通过游戏画面检查结果。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话预设 | 隔离游戏工具到新会话 | 依赖宿主预设及基础配置 |
| 游戏网关 | 列出和调用游戏工具 | 依赖本地运行中的模组；超时后动作可能继续 |
| 配置同步 | 将改动送进游戏 | 游戏未开时重试，保存配置不等于已生效 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 游戏、SMAPI 和 Blind Whale Farmer | 是 | 提供本地游戏工具 | 请求无法取得游戏状态 |
| 兼容 DSH 工具或预设服务 | 是 | 分发会话入口 | 注册跳过或退回手工配置 |
| 保留备份的测试存档 | 首次试用建议 | 避免重要游戏数据受影响 | 不要用正式存档试错 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户确认游戏和模组版本、复制存档 | 确认目标存档可恢复 |
| 试用 | 在新预设至多尝试一项短操作 | 比较工具与画面的可见状态 |
| 退出 | 用户在游戏中停止并核对存档 | 超时后先确认，没有结果就恢复手工流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 游戏和宿主运行资源 | 核对版本、端口及备份 | 未测试装配耗时 |
| 持续 | 模型调用及游戏运行 | 核查发出的动作与游戏保存 | 消耗和节时均未知 |
| 失败恢复 | 保留备份文件 | 检查模组版本和存档 | 缺跨端恢复时长 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话入口 | 可选预设与全局网关方式 | 目标宿主的实际兼容 |
| 设置同步 | 哈希按变化推送 | 到游戏中实际生效及回滚 |

> **思考**：网关超时只停止等待，游戏仍可能执行；自动更新按文件写入，不能承诺一起恢复。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把预设、设置同步和本地模组工具收拢到 DSH 入口，降低手工连接控制面所需动作。[Q01](#research-q01)

设置摘要减少重复推送，多个 effect 为相应注册提供释放函数；游戏操作和模组写盘需单独核对。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

网关超时只停止等待，游戏仍可能执行；自动更新按文件写入，不能承诺一起恢复。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在备份的新存档选独立会话做一次短测试，超时或状态不明时停发操作，到游戏界面核对并退回手工。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接口接线与配置；未运行游戏、模组或 DSH 宿主。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/mod-install.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定发布包的 DSH 接线和模组安装边界，不评估游戏模型效果。
- 下一步：在可丢弃存档测试正常与异常回执后对照画面、文件版本和可恢复的存档。[Q03](#research-q03)

**分析版本**

- **仓库**：[Darianliu23/dsh-stardew-blind-whale-farmer](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer)
- **版本号**：1.1.42（[固定提交 2fabe9a](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/tree/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证：用可查状态的动作引用补足超时后的核对。若同任务没有减少重复操作或更误导，就放弃。[Q03](#research-q03)

在可丢弃存档测试正常与异常回执后对照画面、文件版本和可恢复的存档。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 26 | 1880 | — | — | 50732 |
| .js | source | 5 | 2031 | 1715 | 209 | — |
| .mjs | test | 5 | 1572 | 1381 | 77 | — |
| .mjs | source | 1 | 253 | 222 | 17 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-11），可前往 [GitHub Issues](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 SMAPI 模组的玩家怎样从 DSH 查看试验游玩状态并判断能否安全退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 工具怎样按会话着陆并连接游戏？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已经玩星露谷且想让 DSH 协助观察和执行短回合的玩家，可以使用插件配置把设置同步进运行中的模组。宿主按当前配置读取本地设置，采用内容摘要比对修订值，只有值不同才推送；游戏没开时后续继续尝试，不能把保存插件设置当成游戏收到了。

调用入口有两种。会话预设先等基础预设存在，再复制插件行并追加 MCP Client 和 launcher，只给用该预设建立的会话；重名时不注册。另一种给工具服务注册 stardew 入口，检测不到工具服务就记录日志。网关通过本机模组取工具列表并转发调用，发现游戏未运行时给出说明，实际游戏操作仍由运行中的模组负责。相较手配 MCP，预设把安装、控制入口和设置连接起来，但用户不能把全局入口当成隔离的会话预设。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:485-517](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L485-L517)

设置修订值及等待失败的行为。

<details>
<summary>查看原文（33行）</summary>

```text
  const sync = async () => {
    // 顺便更新设置备份（插件页里改了设置不会重启插件，所以每轮看一眼）
    saveBackup(config, log)
    if (running) return
    running = true
    try {
      // 每次现读：配置卡片里改了设置不会重启插件
      const url = `http://127.0.0.1:${Number(currentConfig(config).port)}/settings`
      const settings = settingsOf(config)
      // 版本号 = 设置内容的哈希：游戏那边记着上次收到的版本号，不一样（改了设置、或者游戏重开过）才推
      const revision = createHash('sha256').update(JSON.stringify(settings)).digest('hex').slice(0, 16)
      const current = await fetch(url, { signal: AbortSignal.timeout(3000) }).then((r) => r.json())
      if (current?.revision === revision) return
      const res = await fetch(url, {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ revision, settings }),
        signal: AbortSignal.timeout(5000),
      })
      const body = await res.json().catch(() => ({}))
      if (res.ok) log('info', body?.message ?? '已把设置推送到游戏')
      else log('warn', `游戏拒绝了设置（HTTP ${res.status}）：${body?.error ?? ''}`)
    } catch {
      // 游戏没开或者还在加载：下一轮再试
    } finally {
      running = false
    }
  }

  ctx.effect(() => {
    sync()
    const timer = setInterval(sync, SYNC_EVERY_MS)
    return () => clearInterval(timer)
```

</details>

**依据 2 · 源码核查**：[lib/index.js:588-618](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L588-L618)

等待玩家基础会话配置及加载约束。

<details>
<summary>查看原文（31行）</summary>

```text
    const attempt = async () => {
      if (disposed) return
      let presets
      try {
        presets = ctx.get?.('agentPresets')
      } catch {}
      const base = presets?.definitions?.get?.(c.basePreset)
      if (!presets || !base) {
        // 预设都是启动时注册的，可能比本插件晚一点；等 2 分钟还没有就放弃
        if (++tries <= 60) timer = setTimeout(attempt, 2000)
        else log('warn', presets ? `找不到基础预设“${c.basePreset}”，没有创建星露谷预设` : '这个版本的 DSH 没有会话预设服务，没有创建星露谷预设')
        return
      }
      if (presets.definitions.has(PRESET_ID)) {
        log('warn', `已经有 id 为“${PRESET_ID}”的预设了（可能在 profile 里手动写过），没有重复创建`)
        return
      }
      try {
        const remove = await presets.register({
          id: PRESET_ID,
          name: c.presetName,
          description: `在“${c.basePreset}”预设的基础上，加上玩星露谷的工具（需要装了大肥鱼种白饭模组；游戏没开时 AI 能自己启动游戏、读存档）`,
          order: 50,
          // 每一行浅拷贝一份：Loader 可能会给行补 id 之类的字段，别改到 standard 自己的数据
          plugins: [...base.config.plugins.map((row) => ({ ...row })), mcpClientRow(c), launcherRow(c)],
        })
        if (disposed) await remove?.()
        else {
          unregister = remove
          log('info', `已创建会话预设“${c.presetName}”（${PRESET_ID}）：新建会话时选它就能玩星露谷`)
        }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:688-710](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L688-L710)

游戏转发、列表与本地网关响应。

<details>
<summary>查看原文（23行）</summary>

```text
    async execute(args, exec) {
      const action = String(args?.action ?? '').trim()
      const signal = exec?.signal ? AbortSignal.any([exec.signal, AbortSignal.timeout(timeoutMs)]) : AbortSignal.timeout(timeoutMs)
      try {
        // 开游戏、读存档：游戏没开时模组不在，只能插件这边做
        if (action === 'launch_game')
          return await launchGame({ port: c.port, gamePath: currentConfig(config).gamePath, save: args?.args?.save, signal })
        if (!action || action === 'help') {
          const init = await mcpCall(c.port, 'initialize', {
            protocolVersion: '2025-06-18', capabilities: {}, clientInfo: { name: 'dsh-stardew-gateway', version: '1' },
          }, signal)
          const list = await mcpCall(c.port, 'tools/list', {}, signal)
          return helpText(init?.instructions, list?.tools ?? [])
        }
        const result = await mcpCall(c.port, 'tools/call', { name: action, arguments: args?.args ?? {} }, signal)
        const text = (result?.content ?? []).filter((p) => p.type === 'text').map((p) => p.text).join('\n')
        return text || '（游戏没有返回内容）'
      } catch (error) {
        if (signal.aborted && !exec?.signal?.aborted) return `失败：等了 ${c.toolTimeoutMinutes} 分钟还没做完，已放弃等待（游戏里的动作可能还在继续）。先 action="get_state" 看看现在的情况`
        const reason = error?.cause?.code === 'ECONNREFUSED' || /fetch failed/i.test(String(error?.message))
          ? '连不上游戏：游戏可能没开。用 action="launch_game" 启动游戏并读存档（args 可传 {"save":"存档名"}）'
          : String(error?.message ?? error)
        return '失败：' + reason
```

</details>

**依据 4 · 源码核查**：[lib/index.js:714-732](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L714-L732)

全局入口注册及清理。

<details>
<summary>查看原文（19行）</summary>

```text
  ctx.effect(() => {
    let tools
    try {
      tools = ctx.get?.('tools')
    } catch {}
    if (!tools?.register) {
      log('warn', '这个版本的 DSH 没有工具注册服务，没有添加 stardew 入口工具')
      return () => {}
    }
    let off
    try {
      off = tools.register(tool)
      log('info', '已在所有会话里添加 stardew 入口工具')
    } catch (error) {
      log('warn', '添加 stardew 入口工具失败：' + (error?.message ?? error))
    }
    return () => {
      try { typeof off === 'function' ? off() : off?.dispose?.() } catch {}
    }
```

</details>

#### 缺口

- 没有真实 DSH 与 SMAPI 双端运行
  **影响**：无法确认两个入口在目标版本都可用
  **进一步探讨**：在新测试存档分别核对预设与全局入口的启闭

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 超时和升级怎样影响模组状态与存档？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

宿主等待达到配置的时限后只报告已放弃等待，而且文案明确游戏动作可能仍在继续。此前请求是否已写入存档，必须从游戏内状态核对；重复发出同一个动作不能视为无害。作者提醒游戏休息会自动保存。处理退出时，宿主 timer、预设和工具可按各自的 effect 解绑，已经进行的游戏操作或 Mods 目录里已经落盘的组件有独立生命周期。

自动安装先检查 SMAPI、目录及当前版本，再逐件复制 DLL、攻略和清单，已有 config 不主动覆盖；文件占用或权限错误会等后续周期。这个程序不是文件集事务，若中间失败可能已有部分文件被替换，停止自动更新后仍需核对模组目录。就算恢复 DSH 配置，也不能据此承诺恢复游戏存档。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:688-710](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L688-L710)

本机请求与超时后可能仍在执行。

<details>
<summary>查看原文（23行）</summary>

```text
    async execute(args, exec) {
      const action = String(args?.action ?? '').trim()
      const signal = exec?.signal ? AbortSignal.any([exec.signal, AbortSignal.timeout(timeoutMs)]) : AbortSignal.timeout(timeoutMs)
      try {
        // 开游戏、读存档：游戏没开时模组不在，只能插件这边做
        if (action === 'launch_game')
          return await launchGame({ port: c.port, gamePath: currentConfig(config).gamePath, save: args?.args?.save, signal })
        if (!action || action === 'help') {
          const init = await mcpCall(c.port, 'initialize', {
            protocolVersion: '2025-06-18', capabilities: {}, clientInfo: { name: 'dsh-stardew-gateway', version: '1' },
          }, signal)
          const list = await mcpCall(c.port, 'tools/list', {}, signal)
          return helpText(init?.instructions, list?.tools ?? [])
        }
        const result = await mcpCall(c.port, 'tools/call', { name: action, arguments: args?.args ?? {} }, signal)
        const text = (result?.content ?? []).filter((p) => p.type === 'text').map((p) => p.text).join('\n')
        return text || '（游戏没有返回内容）'
      } catch (error) {
        if (signal.aborted && !exec?.signal?.aborted) return `失败：等了 ${c.toolTimeoutMinutes} 分钟还没做完，已放弃等待（游戏里的动作可能还在继续）。先 action="get_state" 看看现在的情况`
        const reason = error?.cause?.code === 'ECONNREFUSED' || /fetch failed/i.test(String(error?.message))
          ? '连不上游戏：游戏可能没开。用 action="launch_game" 启动游戏并读存档（args 可传 {"save":"存档名"}）'
          : String(error?.message ?? error)
        return '失败：' + reason
```

</details>

**依据 2 · 源码核查**：[lib/index.js:520-534](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L520-L534)

自动安装开关及重试定时。

<details>
<summary>查看原文（15行）</summary>

```text
  // 自动装模组：结果和上次一样就不重复记日志（游戏开着时每分钟都会是 busy）
  let lastInstall = ''
  const install = () => {
    const c = currentConfig(config)
    if (!c.autoInstallMod) return
    let result
    try { result = installMod({ gameDir: c.gamePath }) } catch (err) { result = { state: 'error', message: String(err?.message ?? err) } }
    if (result.message === lastInstall) return
    lastInstall = result.message
    log(result.state === 'installed' || result.state === 'current' ? 'info' : 'warn', result.message)
  }
  ctx.effect(() => {
    install()
    const timer = setInterval(install, INSTALL_EVERY_MS)
    return () => clearInterval(timer)
```

</details>

**依据 3 · 源码核查**：[lib/mod-install.js:91-124](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/mod-install.js#L91-L124)

检测目录和版本后逐个复制，保留配置及忙分支。

<details>
<summary>查看原文（34行）</summary>

```text
export function installMod({ gameDir: override, bundleDir = BUNDLED_MOD_DIR } = {}) {
  const bundled = manifestVersion(bundleDir)
  if (!bundled || !existsSync(join(bundleDir, `${MOD_FOLDER}.dll`)))
    return { state: 'no-bundle', message: '插件包里没有编译好的模组' }
  const gameDir = findGameDir(override)
  if (!gameDir || !existsSync(gameDir))
    return { state: 'no-game', message: '找不到星露谷的安装目录：在配置卡片的“星露谷目录”里填上游戏文件夹' }
  if (!hasSmapi(gameDir))
    return { state: 'no-smapi', message: `${gameDir} 里没有 SMAPI：先装 SMAPI（https://smapi.io），插件会自动把模组装进去` }

  // 平常的 Mods 一定装；联机时 AI 窗口用的 Mods-AI 只在装过的时候更新（coop.ps1 建的）
  const targets = [join(gameDir, 'Mods', MOD_FOLDER)]
  const aiTarget = join(gameDir, 'Mods-AI', MOD_FOLDER)
  if (existsSync(aiTarget)) targets.push(aiTarget)

  const updated = []
  for (const target of targets) {
    const installed = manifestVersion(target)
    if (installed && compareVersions(installed, bundled) >= 0) continue
    try {
      mkdirSync(join(target, 'guide'), { recursive: true })
      // DLL 先复制：游戏开着时它被占用，在这一步就失败，manifest 还是旧版本，下一轮会再试
      copyFileSync(join(bundleDir, `${MOD_FOLDER}.dll`), join(target, `${MOD_FOLDER}.dll`))
      for (const file of readdirSync(join(bundleDir, 'guide')))
        copyFileSync(join(bundleDir, 'guide', file), join(target, 'guide', file))
      if (!existsSync(join(target, 'config.json')) && existsSync(join(bundleDir, 'config.json')))
        copyFileSync(join(bundleDir, 'config.json'), join(target, 'config.json'))
      copyFileSync(join(bundleDir, 'manifest.json'), join(target, 'manifest.json'))
      updated.push(`${target}（${installed ? installed + ' → ' : ''}${bundled}）`)
    } catch (err) {
      if (['EBUSY', 'EPERM', 'EACCES'].includes(err?.code))
        return { state: 'busy', message: `模组 ${bundled} 还没装上：游戏开着（关掉后会自动装），或者没有写入游戏目录的权限` }
      return { state: 'error', message: `装模组失败：${err?.message ?? err}` }
    }
```

</details>

**依据 4 · 作者声明**：[README.md:31-38](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/README.md#L31-L38)

作者说明保存及先备份。

```text
3. **填 API Key**：打开 `游戏目录\Mods\BlindWhaleFarmer\config.json`（用压缩包安装的，先通过 SMAPI 启动一次游戏，这个文件会自动生成；以后更新解压覆盖也不会清掉你的设置），把 `ApiKey` 填成你的 DeepSeek Key（<https://platform.deepseek.com>）。也可以不写在文件里，改设系统环境变量 `DEEPSEEK_API_KEY`。

## 使用

1. 通过 SMAPI 启动游戏，读取存档（**建议先备份存档，或者新开一个存档给 AI 玩**，AI 睡觉时会自动保存）。
2. 按 **F8** 启动 / 停止 AI。屏幕左上角会显示 AI 的想法和正在执行的动作。
3. 游戏窗口失去焦点时星露谷默认会暂停，想让它在后台跑：游戏设置里关闭"窗口不活动时暂停"。

```

#### 缺口

- 切断工具请求后实际 Mod 状态及半安装恢复未测
  **影响**：时间限制无法承诺游戏操作本身停止
  **进一步探讨**：在副本观察超时后时间、任务和文件版本，再决定是否重试

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁值得试，怎样分辨是否减少操作负担？

**研究主题**：新假设与验证、效果与总成本、采用判断

#### 完整回答

有备份存档和正确游戏/SMAPI 版本的玩家，可在全新存档里先用独立预设观察一个日内任务，并确认工具收到的游戏状态和画面一致。先停用自动安装和全局入口，按需选开明确功能，核心增量是少手动转录游戏状态及使用单独会话。现金与资源可能包括游戏、模型调用和运行时间，实际金钱与节时都未在材料里核查。若确认请求未结束、读了错误存档或游戏版本不符，用游戏暂停／退出，保留日志，在原备份上恢复手工游玩。

待验证：当网关放弃等待时给每次动作附一个可查看状态的引用，可以减少玩家未确认就重复操作。对同一可丢弃任务比较现有超时提示与有回执版本；如果没有降低重复行为，或回执让玩家错误以为动作结束，不保留这个交互。现有组件未提供该实验。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:594-617](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L594-L617)

限定插件作用范围的独立预设及依赖。

<details>
<summary>查看原文（24行）</summary>

```text
      const base = presets?.definitions?.get?.(c.basePreset)
      if (!presets || !base) {
        // 预设都是启动时注册的，可能比本插件晚一点；等 2 分钟还没有就放弃
        if (++tries <= 60) timer = setTimeout(attempt, 2000)
        else log('warn', presets ? `找不到基础预设“${c.basePreset}”，没有创建星露谷预设` : '这个版本的 DSH 没有会话预设服务，没有创建星露谷预设')
        return
      }
      if (presets.definitions.has(PRESET_ID)) {
        log('warn', `已经有 id 为“${PRESET_ID}”的预设了（可能在 profile 里手动写过），没有重复创建`)
        return
      }
      try {
        const remove = await presets.register({
          id: PRESET_ID,
          name: c.presetName,
          description: `在“${c.basePreset}”预设的基础上，加上玩星露谷的工具（需要装了大肥鱼种白饭模组；游戏没开时 AI 能自己启动游戏、读存档）`,
          order: 50,
          // 每一行浅拷贝一份：Loader 可能会给行补 id 之类的字段，别改到 standard 自己的数据
          plugins: [...base.config.plugins.map((row) => ({ ...row })), mcpClientRow(c), launcherRow(c)],
        })
        if (disposed) await remove?.()
        else {
          unregister = remove
          log('info', `已创建会话预设“${c.presetName}”（${PRESET_ID}）：新建会话时选它就能玩星露谷`)
```

</details>

**依据 2 · 源码核查**：[lib/index.js:703-710](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/lib/index.js#L703-L710)

现有失败提示与等待后建议。

```text
        const text = (result?.content ?? []).filter((p) => p.type === 'text').map((p) => p.text).join('\n')
        return text || '（游戏没有返回内容）'
      } catch (error) {
        if (signal.aborted && !exec?.signal?.aborted) return `失败：等了 ${c.toolTimeoutMinutes} 分钟还没做完，已放弃等待（游戏里的动作可能还在继续）。先 action="get_state" 看看现在的情况`
        const reason = error?.cause?.code === 'ECONNREFUSED' || /fetch failed/i.test(String(error?.message))
          ? '连不上游戏：游戏可能没开。用 action="launch_game" 启动游戏并读存档（args 可传 {"save":"存档名"}）'
          : String(error?.message ?? error)
        return '失败：' + reason
```

**依据 3 · 作者声明**：[README.md:31-38](https://github.com/Darianliu23/dsh-stardew-blind-whale-farmer/blob/2fabe9a0ac42071500ddec2bbdb49dfdb1fb1848/README.md#L31-L38)

作者给出的初次打开与备份建议。

```text
3. **填 API Key**：打开 `游戏目录\Mods\BlindWhaleFarmer\config.json`（用压缩包安装的，先通过 SMAPI 启动一次游戏，这个文件会自动生成；以后更新解压覆盖也不会清掉你的设置），把 `ApiKey` 填成你的 DeepSeek Key（<https://platform.deepseek.com>）。也可以不写在文件里，改设系统环境变量 `DEEPSEEK_API_KEY`。

## 使用

1. 通过 SMAPI 启动游戏，读取存档（**建议先备份存档，或者新开一个存档给 AI 玩**，AI 睡觉时会自动保存）。
2. 按 **F8** 启动 / 停止 AI。屏幕左上角会显示 AI 的想法和正在执行的动作。
3. 游戏窗口失去焦点时星露谷默认会暂停，想让它在后台跑：游戏设置里关闭"窗口不活动时暂停"。

```

#### 缺口

- 没有同一个任务的试玩效果或人工干预次数
  **影响**：静态机制只能支持小范围可撤销试用
  **进一步探讨**：用新局比较手工控制和单预设控制，记录重复请求及恢复时间

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
