# DSH Tavern 桌面启动器

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[ce61281](https://github.com/flizzywine/dsh-tavern/tree/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern)

<!-- BEGIN META -->
[![GitHub ★ 1,841](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C841&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/flizzywine/dsh-tavern) [![npm 30d 9,793](https://img.shields.io/static/v1?label=npm+30d&message=9%2C793&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tavern)
<!-- END META -->

> **功能**：维护 Tavern Profile 的桌面用户可通过宿主处理安装或切换并查请求回执，HTTP 200 的结果体仍可表示失败。

> **亮点**：在 DSH 桌面连接 Tavern Profile 安装与切换。 [Q01](#research-q01)

> **主要限制**：目录与活动选择可能在人工恢复时需要分别检查。[Q02](#research-q02)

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
  - [Q01 · 桌面启动器相较手动管理 Profile 增加哪些能力？](#detail-section-11)
  - [Q02 · 目录或进程失败时，哪些状态值得信任？](#detail-section-12)
  - [Q03 · 一次性桌面续接如何改变采用和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经使用 Tavern Profile 的桌面维护者

手工处理 Profile 路径及桌面重启。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 启动器 | 管理桌面 Profile | 需要平台配合和可撤范围 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 桌面及备份目录 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 兼容 DSH 桌面及备份目录 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 桌面连接 Tavern Profile 安装与切换。 | 实际收益未测 |

> **思考**：目录与活动选择可能在人工恢复时需要分别检查。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 桌面连接 Tavern Profile 安装与切换。 [Q01](#research-q01)

后台尝试按记录处理目录占用。只有可验证且符合场景的已有进程才会尝试清理，未知占用只等待。成功才写 succeeded；失败记录 failed 及 recoveryRequired。要求人工恢复时不会自行打开桌面，保留日志以避免覆盖已存在结果。

<a id="detail-section-5"></a>

### 1.4 主要限制

目录与活动选择可能在人工恢复时需要分别检查。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

需反复切换 Tavern Profile 的桌面维护者可在可丢弃配置中试点。相比手工切目录，组件提供分阶段回执、桌面一次性续接及 NEXT 卸载状态记录。若两次重开不符、活动选择和目录出现分歧或回执要求人工恢复，就保留日志并回原配置。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 tavern-plugin/packages/dsh-tavern/package.json、tavern-plugin/packages/dsh-tavern/cordis.patch.yml、tavern-plugin/packages/dsh-tavern/index.js、tavern-plugin/packages/dsh-tavern/lib/worker.mjs、tavern-plugin/packages/dsh-tavern/lib/installation.mjs、tavern-plugin/packages/dsh-tavern/lib/state.mjs、tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs 及固定范围 inventory；组件：tavern-plugin/packages/dsh-tavern。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：传统桌面切换成功时尝试写短期续接标记，重开宿主后只有当前 Profile 匹配且标记未过期才跳过默认 Profile 自动切换；标记只消费一次，写入失败不阻断工作流。试点逐项核切换、首次重开、第二次重开和回原入口，NEXT 另核卸载后的活动选择和失败回执。

**分析版本**

- **仓库**：[flizzywine/dsh-tavern](https://github.com/flizzywine/dsh-tavern)
- **版本号**：1.5.4（[固定提交 ce61281](https://github.com/flizzywine/dsh-tavern/tree/ce61281471320e0e64f3f4d363ee220ad6888944)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

核切换前后目录与失败标记，再用原入口核结果。[Q03](#research-q03)

传统桌面切换成功时尝试写短期续接标记，重开宿主后只有当前 Profile 匹配且标记未过期才跳过默认 Profile 自动切换；标记只消费一次，写入失败不阻断工作流。试点逐项核切换、首次重开、第二次重开和回原入口，NEXT 另核卸载后的活动选择和失败回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1186 | 1071 | 84 | — |
| .mjs | source | 13 | 2337 | 2029 | 201 | — |
| .md | source | 1 | 284 | — | — | 4997 |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/flizzywine/dsh-tavern/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 126](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=126&color=737b86&logo=github)](https://github.com/flizzywine/dsh-tavern/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 123](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=123&color=737b86&logo=github)](https://github.com/flizzywine/dsh-tavern/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 桌面连接 Tavern Profile 安装与切换。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 桌面启动器相较手动管理 Profile 增加哪些能力？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护 Tavern Profile 的桌面用户可通过宿主处理安装或切换并查请求回执，HTTP 200 的结果体仍可表示失败。新版把 CLI 更新与桌面管理分开：CLI 依赖注入的 updater，只给有限状态及更新操作；桌面重启仅在官方桌面、新版已待退出时受理。成就库已进入单独路由，不改变 Profile 成功口径。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:28-72](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/index.js#L28-L72)

桌面更新可用性及重启就绪检查。

<details>
<summary>查看原文（45行）</summary>

```text
  const installation = inspectInstallation(paths)
  const next = paths.host === 'next'
  const original = paths.activeDir === join(paths.profilesDir, 'desktop')
  const desktopApp = isDesktopApp()
  if (!next && !(original && desktopApp) && !isDesktopTavernWindow(paths, installation)) {
    fail('not-desktop', '请在 DSH 桌面或 DSH 酒馆独立窗口中管理更新。')
  }
  if (!installation.available) fail('update-unavailable', installation.reason)
  // Official updates run from Tavern and refresh the inactive original launcher.
  // NEXT prepares the update from either managed Profile before asking to restart.
  // The Windows publisher needs the native desktop's exit gate to replace the running install.
  const standaloneWindows = !next && !desktopApp && process.platform === 'win32'
  const canUpdate = !standaloneWindows && (isActiveTavern(paths, installation) || (next && original))
  if (['start', 'cancel', 'restart'].includes(method) && !canUpdate) {
    if (standaloneWindows) fail('update-unavailable', '请打开官方 DeepSeek Harness，切换到酒馆并停止独立后台后，再在启动器中更新。')
    fail('update-unavailable', next ? '请在 NEXT 的原版 DSH 或酒馆配置中更新。' : '请先切换到 DSH 酒馆，再在启动器中更新。')
  }
  const sourceRoot = installation.appDir
  const dataRoot = join(installation.sharedHome, 'profile-data', 'tavern', 'data')
  const runtimeHost = next ? 'next' : 'desktop'
  const key = JSON.stringify([sourceRoot, dataRoot, runtimeHost])
  if (installedUpdater?.key !== key) {
    // Use the updater in the verified Tavern installation.
    const runtime = join(sourceRoot, 'tavern-plugin', 'lib')
    const entry = pathToFileURL(join(runtime, 'application-updater.js'))
    const service = import(entry.href).then(({ createApplicationUpdater }) => createApplicationUpdater({
      dataRoot, sourceRoot, dshHome: installation.sharedHome, runtimeHost,
      hostDependencyAnchor: join(runtime, 'index.js'),
    }))
    installedUpdater = { key, service }
    service.catch(() => { if (installedUpdater?.service === service) installedUpdater = undefined })
  }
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
```

</details>

**依据 2 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:139-155](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/index.js#L139-L155)

成就查询与 CLI 能力分支。

<details>
<summary>查看原文（17行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:305-332](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/index.js#L305-L332)

解析 RPC 封套和实际宿主结果。

<details>
<summary>查看原文（28行）</summary>

```text
        const pathname = new URL(req.url ?? '/', 'http://localhost').pathname
        const endpoint = decodeURIComponent(pathname.slice(CHANNEL.length).replace(/^\/+/u, ''))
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
      } catch (error) {
        ctx.logger?.warn?.(`profile-bridge: ${String(error?.message ?? error)}`)
        if (!res.headersSent) {
          sendJson(res, 500, {
            type: 'server-response',
            rpcId: 'invalid-request',
            result: { ok: false, error: { code: 'internal', message: String(error?.message ?? error) } },
          })
        } else {
          res.destroy()
        }
      }
    },
  }
  ctx.effect(() => ctx.webServer.register(route), 'profile-bridge: rpc route')
```

</details>

**依据 4 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/state.mjs:35-57](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/lib/state.mjs#L35-L57)

不同宿主的路径解析。

<details>
<summary>查看原文（23行）</summary>

```text
  return ['app', 'app.asar'].some(dir => readManifest(join(resources, dir))?.name === '@deepseek-ai/dsh-desktop')
}

export function launcherPaths(ctx, env = process.env) {
  const profile = ctx.get?.('profileContext') ?? ctx.profileContext
  const desktop = ctx.get?.('desktopProfiles')?.current
  if (desktop && profile && desktop.dir === profile.dir) {
    return { ...resolvePaths({ DSH_HOME: profile.home, DSH_PROFILE: profile.name, DSH_PROFILE_DIR: profile.dir }), host: 'next' }
  }
  if (env.DSH_TAVERN_RUNTIME_HOST === 'cli' && !isDesktopApp()) {
    return { ...resolvePaths(env), host: 'cli' }
  }
  if (env.DSH_TAVERN_RUNTIME_HOST === 'desktop' && !isDesktopApp() && profile?.name === 'tavern' &&
      typeof profile.home === 'string' && isAbsolute(profile.home) && typeof profile.dir === 'string' && isAbsolute(profile.dir)) {
    return resolvePaths({ DSH_HOME: profile.home, DSH_PROFILE: profile.name, DSH_PROFILE_DIR: profile.dir })
  }
  return resolvePaths(env)
}

export function isActiveTavern(paths, installation) {
  if (!installation.available) return false
  try { return relative(realpathSync(paths.activeDir), installation.profileDir) === '' } catch { return false }
}
```

</details>

#### 缺口

- CLI 更新服务与桌面退出未运行
  **影响**：HTTP 状态与结果对象都不足以证明切换或退出落地
  **进一步探讨**：在隔离环境分别核对各宿主可用操作、真实 Profile 和请求回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目录或进程失败时，哪些状态值得信任？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

继续只对可验证且符合场景的已知进程尝试清理，失败保留 recoveryRequired 且跳过自动打开。新版 Windows 阶段对限定暂态错误做重试，危险租约状态保留供人工接管。NEXT 卸载如当前选择为 Tavern，先在日志保存选择状态，再将活动选择写为 desktop；回滚会尝试恢复原选择和目录，恢复失败仍交人工。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/worker.mjs:118-135](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/lib/worker.mjs#L118-L135)

Windows 暂态重试和保留危险租约。

<details>
<summary>查看原文（18行）</summary>

```text
    throw error
  } finally {
    // Unsafe transactions retain the install fence until explicit recovery.
    for (let retry = 0; ; retry++) {
      try {
        if (!lease.owner.unsafeToRetry) lease.release()
        break
      } catch (error) {
        if (process.platform !== 'win32' || !['EPERM', 'EACCES', 'EBUSY'].includes(error.code) || retry >= 5) {
          options.log(`安装锁清理未完成：${error.message}`)
          break
        }
        await delay(50 * (retry + 1))
      }
    }
  }
}

```

</details>

**依据 2 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/worker.mjs:169-201](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/lib/worker.mjs#L169-L201)

进程边界和完成、失败、人工恢复分支。

<details>
<summary>查看原文（33行）</summary>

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
    try {
```

</details>

**依据 3 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/installation.mjs:209-228](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/lib/installation.mjs#L209-L228)

NEXT 活动选择纳入日志。

<details>
<summary>查看原文（20行）</summary>

```text
  }
  const registryFile = path.join(request.stateDir, 'installation.json')
  const previousRegistry = present(registryFile) ? fs.readFileSync(registryFile, 'utf8') : null
  // NEXT remembers the selected Profile separately and would reopen Tavern after a restart.
  const nextProfileFile = path.join(fresh.installation.home, 'desktop-next.json')
  let previousNextProfile
  if (request.mode === 'uninstall' && request.host === 'next') {
    identity.ordinary(nextProfileFile)
    if (present(nextProfileFile)) {
      const selection = json(nextProfileFile)
      if (selection?.active === 'tavern') previousNextProfile = selection
    }
  }
  let nextProfileWritten = false
  let registryWritten = false
  const stamp = randomUUID(), journalFile = path.join(request.stateDir, 'installation-operation.json')
  const journal = { schemaVersion: 1, mode: request.mode, phase: 'preparing', stamp, actions: [], retained: [] }
  if (previousNextProfile) journal.nextProfile = { file: nextProfileFile, previous: previousNextProfile }
  guard(() => fs.mkdirSync(request.stateDir, { recursive: true })); persist(journalFile, journal)
  const move = async (from, to) => {
```

</details>

**依据 4 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/installation.mjs:261-296](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/lib/installation.mjs#L261-L296)

写新选择并在恢复链尝试还原原选择。

<details>
<summary>查看原文（36行）</summary>

```text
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
    throw error
  }
```

</details>

#### 缺口

- Windows 文件占用与多步回滚未运行
  **影响**：目录与活动选择可能在人工恢复时需要分别检查
  **进一步探讨**：用隔离状态对比目录和活动选择，并确认 recoveryRequired 后无自动重启

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 一次性桌面续接如何改变采用和退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

传统桌面切换成功时尝试写短期续接标记，重开宿主后只有当前 Profile 匹配且标记未过期才跳过默认 Profile 自动切换；标记只消费一次，写入失败不阻断工作流。试点逐项核切换、首次重开、第二次重开和回原入口，NEXT 另核卸载后的活动选择和失败回执。

#### 证据与依据

**依据 1 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/worker.mjs:178-201](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/lib/worker.mjs#L178-L201)

成功状态前尝试记一次性续接；失败时可跳重启。

<details>
<summary>查看原文（24行）</summary>

```text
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
    try {
```

</details>

**依据 2 · 源码核查**：[tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs:23-52](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/lib/startup-profile.mjs#L23-L52)

原子声明、单次领取、匹配及过期。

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

**依据 3 · 源码核查**：[tavern-plugin/packages/dsh-tavern/index.js:243-254](https://github.com/flizzywine/dsh-tavern/blob/ce61281471320e0e64f3f4d363ee220ad6888944/tavern-plugin/packages/dsh-tavern/index.js#L243-L254)

实际启动消费与默认切换分支。

<details>
<summary>查看原文（12行）</summary>

```text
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
```

</details>

#### 缺口

- 连续两次重启和转回原配置未运行
  **影响**：默认 Profile 可能再次覆盖本次选择，带来额外恢复工作
  **进一步探讨**：验证首次重开保留本次选择，第二次回到默认策略，再核回原入口和恢复人时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
