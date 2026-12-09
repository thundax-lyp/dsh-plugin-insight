# DSH Ego Browser

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f567dcf](https://github.com/omdsh-dev/dsh-ego-browser/tree/f567dcf225f12a7212a026a2f887f0b1a1290961)

<!-- BEGIN META -->
[![GitHub ★ 618](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=618&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-ego-browser) [![npm 30d 43,429](https://img.shields.io/static/v1?label=npm+30d&message=43%2C429&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ego-browser)
<!-- END META -->

> **功能**：在 DSH 会话中操作本机浏览器，查看页面结构、实时画面并进行人工接管。

> **亮点**：结构化快照和实时观察窗把页面变化与工具调用保留在同一任务。本版为状态文件缺失时的观察窗恢复补上端点发现，并修正每会话空间开启时的工具提示。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

> **主要限制**：端点探测成功只说明观察窗可能接回浏览器，关闭结果还要核对进程和锁。显式指定共享空间与旧式认证均需在所用环境单独核查。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04) [Q05](#research-q05)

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
  - [Q01 · 语义观察如何成为一次可验收的页面操作？](#detail-section-11)
  - [Q02 · 状态文件不见时观察窗为何可能恢复？](#detail-section-12)
  - [Q03 · macOS 停止和重启如何保留可恢复状态？](#detail-section-13)
  - [Q04 · 多会话的空间选择在哪一层改变？](#detail-section-14)
  - [Q05 · 观察窗、网关与登录上下文依赖什么？](#detail-section-15)
  - [Q06 · 自有应用的开发者何时值得试用？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在自有应用上重复排查页面变化、需要把操作结果留在 DSH 任务中的开发者。

在专用浏览器手工操作，再把页面文字、截图和结果带回任务对话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 页面语义观察 | 读取结构化快照及差异 | 差异输出主要供观察，动作应使用最近完整快照 |
| 观察窗和接管 | 查看实际标签和浏览器状态 | 需要宿主路由、前端和工作进程可用 |
| 会话空间 | 减少不同会话误选标签 | 按配置派生，仍要核对实际空间 |
| 停止及恢复 | 尝试关闭浏览器并保留未完成状态 | 进程与端口结果须分别核查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具及子进程服务 | 必需 | 加载工具并驱动运行时 | 工具无法正常调用 |
| 本机兼容浏览器及专用 profile | 必需 | 承载目标测试页 | 无法取得正确页面状态 |
| 认证路由和支持的 Web 客户端 | 观察窗需要 | 接入观察窗 | 回本机人工核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员挂载固定包并使用专用测试 profile | 已选中有访问权限的自有页面 |
| 验收 | 开发者观察后执行一个受控操作 | 结构、画面和实际结果对应同页 |
| 退出 | 操作者确认后台停止与状态 | 未退出时保留定位信息并停止后续试验 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 浏览器、工作进程和 DSH 资源 | 核对宿主、路由与测试 profile | 未测耗时与费用 |
| 持续 | 浏览器进程及帧推送资源 | 核对版本与页面身份 | 帧率和资源用量未测 |
| 失败恢复 | 可能存在残留进程 | 校验退出并回人工浏览 | 未量化恢复时长 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同会话回执 | 快照、变化与操作返回 | 人工返工减少多少 |
| 观察窗恢复 | 缺状态时可验证本机端点 | 目标宿主的恢复时间 |
| 多会话与退出 | 按会话默认空间和停止状态保留 | 并发质量及真实进程退出 |

> **思考**：端点探测成功只说明观察窗可能接回浏览器，关闭结果还要核对进程和锁。显式指定共享空间与旧式认证均需在所用环境单独核查。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04) [Q05](#research-q05)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：结构化快照和实时观察窗把页面变化与工具调用保留在同一任务。本版为状态文件缺失时的观察窗恢复补上端点发现，并修正每会话空间开启时的工具提示。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

观察端点的只读发现和进程状态写入各有边界，避免面板恢复时凭空制造停止句柄。关闭消息依赖端口状态，端口故障与进程退出仍需独立观察。

<a id="detail-section-5"></a>

### 1.4 主要限制

端点探测成功只说明观察窗可能接回浏览器，关闭结果还要核对进程和锁。显式指定共享空间与旧式认证均需在所用环境单独核查。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04) [Q05](#research-q05)

<a id="detail-section-6"></a>

### 1.5 使用建议

使用本机专用测试 profile 和自有页面核对观察窗、标签归属以及结果断言。如果身份不符、权限拒绝或无法确认后台停止，结束试用并回手工浏览。[Q06](#research-q06)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认工具注册、观察窗发现兜底、停止状态保留和会话提示差异。实际宿主兼容、恢复时长及单位任务成本仍待对照。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/worker-client.ts、src/worker/browser-endpoint.ts、src/cast-server.ts、runtime/ego-linux/src/chrome.mjs、runtime/ego-linux/bin/ego-browser.mjs、src/route-auth.ts、src/gateway.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定宿主与 Web 入口、语义快照和动作回执、端点发现与观察窗、macOS 进程退出和会话空间。安全权限分析限于合法访问与审计。
- 下一步：用无敏本地样例测同一结果，核对多会话标签归属、实际退出与恢复。

**分析版本**

- **仓库**：[omdsh-dev/dsh-ego-browser](https://github.com/omdsh-dev/dsh-ego-browser)
- **版本号**：0.15.4（[固定提交 f567dcf](https://github.com/omdsh-dev/dsh-ego-browser/tree/f567dcf225f12a7212a026a2f887f0b1a1290961)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将操作回执绑定到会话空间、快照代次和终态身份，有望降低重复页面操作和误选。用两条自有测试页对照人工流程和工具流程，确认真实标签归属、合格结果及恢复总投入。[Q01](#research-q01) [Q04](#research-q04) [Q06](#research-q06)

用无敏本地样例测同一结果，核对多会话标签归属、实际退出与恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 20 | 13181 | 9594 | 3185 | — |
| .md | source | 23 | 4011 | — | — | 61734 |
| .js | source | 10 | 14152 | 13132 | 1083 | — |
| .ts | source | 46 | 17557 | 14367 | 2607 | — |
| .ts | test | 73 | 7824 | 6639 | 530 | — |
| .cjs | example | 1 | 36 | 26 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-ego-browser/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=21&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-ego-browser/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=20&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-ego-browser/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Ego Browser 能否在自有测试应用上提供可归因的页面操作回执，0.15.4 对观察窗、会话空间和关闭恢复有何实际改变？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 语义观察如何成为一次可验收的页面操作？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要核对自有应用交互的 DSH 开发者通常要另开浏览器，操作后把页面变化贴回会话。这里工具经宿主子进程服务驱动内置浏览器运行时。快照从页面语义树取文字，空内容会短暂重试，失败有明确原因。差异模式按当前会话、空间与范围对照缓存。若采用需要元素引用的动作，传最近一次完整快照的标识能够触发代次校验，过期时须重新观察。兼容旧调用仍可省略标识，所以不能把它当成对每个操作强制生效的栅栏。

相对人工浏览，这个入口可以在同一会话记录操作和结果，而且把局部变化送回模型。对于无语义节点的画布等目标，仍需截图或手工核验。浏览器观察窗和工具输出应一起对上同一测试页，以确认报告的结果真的来自本次操作。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:73-76](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L73-L76)

宿主工具与子进程服务注入。

```text
export const inject = ['tools', 'subprocess']
// Schemastery schema for the composition entry and the `ego-browser` settings
// namespace. Re-exported from config.ts so cordis's loader validates the
// composition layer and ctx.settings.register() validates the user layer.
```

**依据 2 · 源码核查**：[src/index.ts:2154-2165](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L2154-L2165)

有引用代次的受保护工具检查当前快照。

<details>
<summary>查看原文（12行）</summary>

```text
          markEgoToolCall(sessionId)
          const requestedSnapshotId = typeof args.snapshotId === 'string' ? args.snapshotId.trim() : ''
          if (requestedSnapshotId !== '' && SNAPSHOT_GUARDED_ACTIONS.has(opts.name)) {
            const guardKey = `${sessionId ?? '-'}:${str(args.space, cfg.defaultSpace)}:${str(args.scope, 'full_page')}`
            const currentSnapshotId = snapshotCache.currentId(guardKey)
            if (currentSnapshotId !== requestedSnapshotId) {
              return failureValue(
                opts.name,
                `stale snapshot: expected ${requestedSnapshotId}, current ${currentSnapshotId ?? 'none'} — call ego_snapshot again`,
              )
            }
          }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:3047-3074](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L3047-L3074)

空捕获重试且按实际会话、空间和范围形成缓存键。

<details>
<summary>查看原文（28行）</summary>

```text
      buildScript: (args) => {
        const scope = str(args.scope, '')
        const call =
          scope === ''
            ? 'await page.snapshotRaw()'
            : `await page.snapshotRaw({ scope: ${j(scope)} })`
        // The host can return an empty DOM capture right after a navigation;
        // retry briefly so a mid-load snapshot does not come back empty.
        return (
          `${useSpace(str(args.space, cfg.defaultSpace))}${ensureRealTab()}` +
          `let s = ${call}\n` +
          `let tries = 0\n` +
          `while (!(s.content ?? '') && tries < 3) { await page.waitForTimeout(400); s = ${call}; tries++ }\n` +
          `const text = s.content ?? ''\n` +
          // Distinguish a genuinely empty page from a failed/empty capture:
          // signal ok:false when no content came back after all retries, so
          // callers never mistake a dead capture for a legitimate blank page.
          `console.log('${SENTINEL}' + JSON.stringify(text === ''\n` +
          `  ? { ok: false, text, tries, reason: 'snapshot returned no content after retries (page may be blank, still loading, or the browser dropped)' }\n` +
          `  : { ok: true, text, tries }))\n`
        )
      },
      transformValue: (args, value, context) => {
        const payload = value as { ok?: unknown; text?: unknown; tries?: unknown } | null
        if (payload === null || payload.ok !== true || typeof payload.text !== 'string') return value
        const key = `${context.sessionId ?? '-'}:${String(
          args.space ?? cfg.defaultSpace,
        )}:${str(args.scope, 'full_page')}`
```

</details>

**依据 4 · 源码核查**：[src/index.ts:3111-3127](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L3111-L3127)

快照走差异或切片返回路径。

<details>
<summary>查看原文（17行）</summary>

```text
        const observed = snapshotCache.observe(key, payload.text, {
          diff: bool(args.diff, false),
          tries,
        })
        if (observed.text === undefined) return observed
        const slice = sliceSnapshotText(observed.text, { subtreeRef, maxChars })
        if (slice.error !== undefined) {
          return failureValue('ego_snapshot', `ego_snapshot: ${slice.error}`)
        }
        return {
          ...observed,
          text: slice.text,
          truncated: slice.truncated,
          ...(slice.nextOffset === undefined
            ? {}
            : { continuation: `${observed.snapshotId}:${slice.nextOffset}` }),
        }
```

</details>

#### 缺口

- 没有实际页面对照
  **影响**：不能量化语义树与操作结果的一致率
  **进一步探讨**：用固定自有页面对照浏览器所见、工具报告及结果断言

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 状态文件不见时观察窗为何可能恢复？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

正常的观察窗先由 Host 判断有无活跃状态，再由工作进程连接浏览器。前版 Host 只读状态文件和 PID。新版在状态文件读不到活 PID 时尝试 profile 内的 DevTools 端点记录。工作进程优先使用管理员显式给出的端点，随后试状态文件的端口，再做同一 profile 兜底。兜底须得到浏览器探测返回且浏览器路径与记录一致才采纳，陈旧或不一致的记录被拒。Host 因此能够启动工作进程，再向它读取空间列表。

兜底只读而且没有补 PID，观察窗恢复与关闭权限或进程收尾是独立问题。正常状态文件分支验证端口响应，缺失状态的兜底分支才绑定 profile 记录的浏览器路径；应在预期的本机测试 profile 内核对页面身份。

#### 证据与依据

**依据 1 · 源码核查**：[src/worker-client.ts:234-258](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/worker-client.ts#L234-L258)

Host 从状态文件失败回退到 profile 端点，且不恢复 PID。

<details>
<summary>查看原文（25行）</summary>

```text
export async function readBrowserState(): Promise<BrowserProcessState> {
  try {
    const { readFile } = await import('node:fs/promises')
    const state = JSON.parse(await readFile(join(resolveEgoStateDir(), 'browser.json'), 'utf8')) as { pid?: unknown; headless?: unknown }
    const running = typeof state.pid === 'number' && isProcessAlive(state.pid)
    return { running, ...(typeof state.headless === 'boolean' ? { headless: state.headless } : {}) }
  } catch {
    return { running: false }
  }
}

/**
 * readBrowserState() plus the worker's DevToolsActivePort fallback, for every
 * host path where `running` gates behaviour (#123). browser.json can be gone
 * while Chrome lives, and trusting it alone short-circuited the panel to "no
 * live agent browser" without ever starting the worker that could attach.
 * Read-only, like the worker: it reports no pid and never writes browser.json,
 * because `--stop` kills whatever pid that file names.
 */
export async function readBrowserStateWithFallback(): Promise<BrowserProcessState> {
  const state = await readBrowserState()
  if (state.running) return { ...state, source: 'state-file' }
  const found = await discoverDevToolsActivePort(resolveEgoProfileDir())
  // A dead state file's `headless` describes an earlier browser, so drop it.
  return found ? { running: true, source: 'devtools-active-port' } : state
```

</details>

**依据 2 · 源码核查**：[src/worker/browser-endpoint.ts:107-118](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/worker/browser-endpoint.ts#L107-L118)

探测实时浏览器路径与文件记录一致才采纳。

<details>
<summary>查看原文（12行）</summary>

```text
export async function discoverDevToolsActivePort(profileDir: string, timeoutMs = 1500): Promise<{ wsUrl: string; port: number } | null> {
  let entry: DevToolsActivePort | null
  try {
    entry = parseDevToolsActivePortFile(await readFile(join(profileDir, 'DevToolsActivePort'), 'utf8'))
  } catch {
    return null
  }
  if (!entry) return null
  const live = await probeDevToolsEndpoint(entry.port, timeoutMs)
  if (!live || urlPath(live) !== entry.browserPath) return null
  return { wsUrl: entry.wsUrl, port: entry.port }
}
```

</details>

**依据 3 · 源码核查**：[src/worker/browser-endpoint.ts:137-153](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/worker/browser-endpoint.ts#L137-L153)

工作进程三层发现顺序及来源标记。

<details>
<summary>查看原文（17行）</summary>

```text
export async function resolveBrowserEndpoint(options: {
  stateFile: string
  /** Defaults to resolveEgoProfileDir(env). */
  profileDir?: string
  env?: NodeJS.ProcessEnv
  timeoutMs?: number
}): Promise<BrowserEndpoint | null> {
  const env = options.env ?? process.env
  if (env.EGO_LINUX_CDP_URL) return { wsUrl: env.EGO_LINUX_CDP_URL, port: null, source: 'env' }
  const port = await readStatePort(options.stateFile)
  if (port !== null) {
    const wsUrl = await probeDevToolsEndpoint(port, options.timeoutMs)
    if (wsUrl) return { wsUrl, port, source: 'state-file' }
  }
  const found = await discoverDevToolsActivePort(options.profileDir ?? resolveEgoProfileDir(env), options.timeoutMs)
  return found ? { ...found, source: 'devtools-active-port' } : null
}
```

</details>

**依据 4 · 源码核查**：[src/cast-server.ts:471-485](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/cast-server.ts#L471-L485)

空态短路解除后启动 worker 并读取空间。

<details>
<summary>查看原文（15行）</summary>

```text
      if (relayDisabled()) return refuseFrameRelay(res, { spaces: [], toolCallCount })
      const workerState = await knownWorkerState()
      const hasLiveWorker = workerState.pid !== null && isProcessAlive(workerState.pid)
      // A missing browser.json is not proof that no browser runs (#123): the
      // fallback checks DevToolsActivePort before skipping the worker.
      if (!hasLiveWorker && !(await readBrowserStateWithFallback()).running) {
        return sendJson(res, 200, { ok: false, spaces: [], toolCallCount, reason: 'no live agent browser', frameRelay: true })
      }
      const port = await ensureWorker()
      if (port === null) {
        return sendJson(res, 200, { ok: false, spaces: [], toolCallCount, reason: 'no live agent browser', frameRelay: true })
      }
      const data = await proxyFrom(port, '/api/spaces')
      if (!data) return sendJson(res, 200, { ok: false, spaces: [], toolCallCount, reason: 'worker not ready', frameRelay: true })
      // Attach the host-side tool-call counter (the worker doesn't know about
```

</details>

#### 缺口

- 未重现缺文件的活浏览器
  **影响**：该环境中的侧栏恢复时间和实际帧推送未知
  **进一步探讨**：在专用测试 profile 观察状态缺失前后同一标签和帧是否对应

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · macOS 停止和重启如何保留可恢复状态？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

上版的归属检查取进程文件系统，macOS 不具备相同接口。新版按平台读取进程表，过滤辅助进程并比对 profile 参数，处理仍占有该目录的主进程。若仍有幸存者，不删除锁；不可读进程表时保守处理，只允许清理能确认锁对应 PID 已不存活的情况。浏览器停止函数另沿记录的 DevTools 端口请求关闭，若已有 PID 则等待退出；未退出时发停止信号再等待。仍有 PID 且未确认停止时保留状态，不抹掉后续定位线索。

CLI 的消息由停止结果与浏览器状态探测组合，状态探测依据端口应答而非直接确认进程退出，且 CLI 无论消息都返回零。若 PID 仍活而端口没有应答，就可能出现状态保留和文案不一致。自动化验收应看专用测试 profile 的状态和实际进程，单凭命令返回码或侧栏空白不足。

#### 证据与依据

**依据 1 · 源码核查**：[runtime/ego-linux/src/chrome.mjs:530-560](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/runtime/ego-linux/src/chrome.mjs#L530-L560)

macOS 所有者经 profile 参数匹配并排除辅助进程。

<details>
<summary>查看原文（31行）</summary>

```text
/** Is this listed command line the browser process (not a helper) of `profileDir`? */
function isProfileOwner(command, profileDir) {
  return !isChildProcess(command) && hasFlag(command, `${PROFILE_FLAG}${profileDir}`);
}

/**
 * Pids of the browsers running against `profileDir` on macOS — never our own —
 * or null when the process table could not be read.
 */
async function findProfileOwners(profileDir, host) {
  const processes = await listDarwinProcesses(host);
  if (!processes) return null;
  return processes
    .filter(({ pid, command }) => pid !== process.pid && isProfileOwner(command, profileDir))
    .map(({ pid }) => pid);
}

/**
 * What the profile-owner sweeps need from the machine. The unit tests pass
 * their own, so the macOS paths run against a staged process table on any host
 * and nothing real is ever signalled.
 */
const HOST = {
  platform: process.platform,
  capture: captureOutput,
  kill: (pid, signal) => process.kill(pid, signal),
  readlink: (path) => readlink(path),
  // A pid we can no longer signal is not ours any more — the same test
  // waitForProcessExit() applies.
  isAlive: (pid) => {
    try {
```

</details>

**依据 2 · 源码核查**：[runtime/ego-linux/src/chrome.mjs:800-820](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/runtime/ego-linux/src/chrome.mjs#L800-L820)

进程表不可读与终止后有幸存者时保留锁。

<details>
<summary>查看原文（21行）</summary>

```text
async function clearDarwinProfileLock(profileDir, host) {
  const lock = join(profileDir, "SingletonLock");
  let lockPid = null;
  try {
    const target = await host.readlink(lock);
    const pid = Number(target.slice(target.lastIndexOf("-") + 1));
    if (Number.isFinite(pid) && pid > 0) lockPid = pid;
  } catch {
    // no lock at all
  }

  const owners = await findProfileOwners(profileDir, host);
  if (owners === null) {
    // The process table could not be read. Without it there is nothing to
    // signal safely, and removing the lock could strand a browser that still
    // holds it — so only a lock whose named pid is already dead may go.
    return lockPid !== null && !(await host.isAlive(lockPid)) ? removeSingletonFiles(profileDir) : false;
  }
  if ((await terminateProfileOwners(owners, host)).length > 0) return false;

  return removeSingletonFiles(profileDir);
```

</details>

**依据 3 · 源码核查**：[runtime/ego-linux/src/chrome.mjs:1360-1379](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/runtime/ego-linux/src/chrome.mjs#L1360-L1379)

停止信号和等待被分别检查。

<details>
<summary>查看原文（20行）</summary>

```text
  const state = await readBrowserState(stateFile);
  let stopped = false;

  if (state?.port) stopped = await closeBrowserGracefully(state.port);
  // Answering the request is not the same as acting on it. A browser that
  // stayed up has to be signalled anyway — otherwise --stop removes the state
  // file that is the only handle on it and leaves it running, unreachable.
  if (stopped && state?.pid && !(await waitForProcessExit(state.pid, termWaitMs, host))) stopped = false;

  // The blunt instrument, only when the browser did not take the polite request.
  if (!stopped && state?.pid) {
    try {
      host.kill(state.pid, "SIGTERM");
      // The signal is not proof of exit: only a confirmed exit may forget the
      // browser, or the state file that names a survivor gets deleted and the
      // orphan is unreachable from then on (#123, #125).
      stopped = await waitForProcessExit(state.pid, termWaitMs, host);
    } catch (error) {
      stopped = error?.code === "ESRCH"; // already gone; any other error means still alive
    }
```

</details>

**依据 4 · 源码核查**：[runtime/ego-linux/src/chrome.mjs:1392-1406](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/runtime/ego-linux/src/chrome.mjs#L1392-L1406)

只在相应确认条件下清理状态、锁及恢复文件。

<details>
<summary>查看原文（15行）</summary>

```text
  // Only a confirmed stop may forget the browser. A browser that survived the
  // polite close and the SIGTERM keeps its state file — that file is the only
  // handle left on it — and its profile stays untouched while it lives.
  if (stopped || !state?.pid) {
    await rm(stateFile, { force: true });
    // A SIGTERMed Chrome does not always release its profile lock, which would
    // block the next launch. After a graceful close there is nothing left to
    // clear, and this is a no-op.
    await clearProfileLock(profileDir, host);
  }
  // A stopped browser must not resurrect its tabs on the next cold start
  // (issue #67): only touch the restore files when nothing is running, so a
  // --stop that failed to terminate the browser never edits its live profile.
  if (stopped || !state) await clearSessionRestore(profileDir);
  return stopped;
```

</details>

**依据 5 · 源码核查**：[runtime/ego-linux/src/chrome.mjs:1427-1445](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/runtime/ego-linux/src/chrome.mjs#L1427-L1445)

状态与消息用端口探测，无法独立证实 PID 退出。

<details>
<summary>查看原文（19行）</summary>

```text
export async function browserStatus() {
  const state = await readBrowserState();
  if (!state?.port) return { running: false };
  const wsUrl = await probe(state.port);
  return wsUrl ? { running: true, ...state, wsUrl } : { running: false, ...state };
}

/**
 * The one line `--stop` prints for a result. `stopped` is stopBrowser()'s
 * return; `stillRunning` must be browserStatus().running taken after the call,
 * so a browser that survived the graceful close and the SIGTERM is reported
 * instead of a lock that was never cleared (#125).
 */
export function stopMessage(stopped, stillRunning) {
  if (stopped) return "backing browser stopped; the next run launches a fresh one";
  if (stillRunning) {
    return "the backing browser did not exit; its state file is kept so the next --stop can find it";
  }
  return "no backing browser was running; profile lock cleared";
```

</details>

**依据 6 · 源码核查**：[runtime/ego-linux/bin/ego-browser.mjs:509-515](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/runtime/ego-linux/bin/ego-browser.mjs#L509-L515)

CLI 打印消息且返回零。

```text
  if (argv[0] === "--stop") {
    const stopped = await stopBrowser();
    // `stopped === false` means either "nothing was running" or "a browser was
    // running and did not exit" (#125); browserStatus() tells them apart.
    const status = await browserStatus();
    process.stdout.write(`${stopMessage(stopped, status.running)}\n`);
    return 0;
```

#### 缺口

- 未测试真实 macOS 多进程退场
  **影响**：无法证明真实 profile 安全回收
  **进一步探讨**：用测试 profile 核对终止、状态、锁与冷重启结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 多会话的空间选择在哪一层改变？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

已有会话级空间根据会话 ID 派生默认空间，输入无 ID 或配置关闭时使用通用默认值。工具执行将调用作用域绑定到当前会话，标签游标也用会话与空间组合键。真正改变的是 ego_space_open 在三种配置下呈现不同描述。默认的持久模式结合每会话空间时，说明引导沿用自身空间并禁止在文案中推荐共享 default；会话划分关闭时才继续推荐共用空间。

名字仍是调用参数，运行代码按照选中的名称打开，因此描述消除旧提示的误导，并未增加一个跨会话不可访问的强制权限边界。默认派生还会截断会话标识。并发试用的验收应核对每个会话的实际标签和结果，而不仅是工具文字。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:279-290](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L279-L290)

派生空间名的开关、缺身份回退与截断规则。

<details>
<summary>查看原文（12行）</summary>

```text
export function spaceNameForSession(
  sessionId: string | undefined,
  baseDefault: string | number,
  scoped: boolean,
): string | number {
  if (!scoped || sessionId === undefined || sessionId === '') return baseDefault
  const short = String(sessionId)
    .replace(/^session-/, '')
    .replace(/[^A-Za-z0-9_-]/g, '')
    .slice(0, 8)
  if (short === '') return baseDefault
  return `${String(baseDefault)}-${short}`
```

</details>

**依据 2 · 源码核查**：[src/index.ts:2141-2154](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L2141-L2154)

调用进入会话作用域并为客户端更新观察活动。

<details>
<summary>查看原文（14行）</summary>

```text
    execute: async (args: Record<string, unknown>, exec: ToolExec) =>
      withEgoLock(() => observeEgoTool(cfg, opts.name, args, async () => {
        // Scope the whole call to its session: space resolution, the tab
        // cursor and afterExecute hooks all read pendingSessionId.
        const sessionId = callingSessionId(exec)
        pendingSessionId = sessionId
        const startedAt = Date.now()
        try {
          // Signal the client to auto-open the sidebar Tab on the first ego_*
          // tool call. markEgoToolCall() bumps a host-side counter surfaced via
          // /api/ego/spaces; the LivePreviewController transitions on 0 → >0 and
          // calls betterSidebar.openTab(). Idempotent: the client's transition
          // guard means only the first call per session opens the Tab.
          markEgoToolCall(sessionId)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:2956-2984](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L2956-L2984)

三态工具说明发生变化，仍由用户参数指定明确空间。

<details>
<summary>查看原文（29行）</summary>

```text
  reg(
    t({
      name: 'ego_space_open',
      get description() {
        if (cfg.isolateSpaces) return 'Open (or reuse) an ego-lite task space in isolated sandbox mode.'
        if (cfg.sessionScopedSpaces) {
          return "Open (or reuse) an ego-lite task space. This session already has its own task space (dsh-agent-<sid8>), which all other ego_* tools use by default — call this tool only to switch to a different space, passing its real name as reported by ego_tabs list. Do NOT pass 'default': every conversation shares it. Login credentials automatically persist on disk across restarts — if a page requires login, prompt user to log in manually in the opened window."
        }
        return "Open (or reuse) the ego-lite task space. In persistent profile mode, ALWAYS use or reuse the single 'default' space. Login credentials automatically persist on disk across restarts — if a page requires login, prompt user to log in manually in the opened window. DO NOT create numbered spaces like #4, #5."
      },
      parameters: {
        name: {
          type: 'string',
          required: true,
          get description() {
            if (cfg.isolateSpaces) return 'Task-space name or numeric id.'
            if (cfg.sessionScopedSpaces) {
              return "Task-space name. This session already has its own task space (dsh-agent-<sid8>), used by default by all other ego_* tools — call ego_space_open only to switch, passing the target space's real name (as reported by ego_tabs list). Do NOT pass 'default': every conversation shares it."
            }
            return "Task-space name. In persistent mode, ALWAYS specify 'default'. Reuse this single space for all browsing tasks."
          },
        },
      },
      buildScript: (args) =>
        `${useSpace(str(args.name, cfg.defaultSpace))}` +
        `console.log('${SENTINEL}' + JSON.stringify({ ok: true, id: task.id ?? null, name: task.name ?? ${j(
          str(args.name, cfg.defaultSpace),
        )} }))\n`,
    }),
```

</details>

#### 缺口

- 未实测多个会话同时运行
  **影响**：不能确认实际切换时间或共享 profile 下所有状态边界
  **进一步探讨**：用两条可识别的自有测试页核对各会话的标签与工具回执

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 观察窗、网关与登录上下文依赖什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

包清单有宿主和 Web 客户端两套出入口。宿主通过工具和子进程服务访问本机兼容浏览器；面板另需要宿主路由和客户端服务。新版 DSH 认证依赖宿主按路由放行并传入已接纳 peer，兼容分支沿用 Cookie 形态检查。该分支不等同于独立验证 Cookie 有效性，旧宿主上应核对实际权限。设置网关对存在 Origin 的请求检查同源，另有执行相关配置禁止 HTTP 写入的本地约束。固定版本还包含持久 profile 和人工介入路径。会话空间改善标签选择，不能代替账号隔离。起步宜用专用测试 profile，由人确认有权限访问的页面；面板鉴权或页面身份不清楚时应回普通浏览器。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:26-39](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/package.json#L26-L39)

宿主补丁、Web 平台及客户端依赖。

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.1.2-rc.1"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings-plugins"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[src/route-auth.ts:40-54](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/route-auth.ts#L40-L54)

声明宿主必需认证及已接纳 peer、兼容 Cookie 的分支。

<details>
<summary>查看原文（15行）</summary>

```text
  const register = server.register!.bind(server)
  return register({
    ...route,
    // Harmless on hosts that do not know the option; explicit on hosts that do
    // (their default is already `required`).
    auth: 'required',
    handler(req: unknown, res: unknown, peer?: AdmittedPeer) {
      const peerAdmitted = peer !== undefined && peer !== null
      const hasCookie = DSH_AUTH_COOKIE_RE.test(String((req as IncomingMessage).headers.cookie ?? ''))
      if (!peerAdmitted && !hasCookie) {
        reject(res as ServerResponse)
        return
      }
      return route.handler(req, res)
    },
```

</details>

**依据 3 · 源码核查**：[src/gateway.ts:100-126](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/gateway.ts#L100-L126)

同源判断、请求方法和格式限制。

<details>
<summary>查看原文（27行）</summary>

```text
    return registerAuthenticatedRoute(webServer, {
      kind: 'prefix',
      path: API_PREFIX,
      handler: async (reqRaw: unknown, resRaw: unknown) => {
        const req = reqRaw as IncomingMessage
        const res = resRaw as ServerResponse
        if (req.method !== 'POST') {
          writeJson(res, 405, envelopeError('method-not-allowed', 'POST only'))
          return
        }
        const origin = req.headers.origin
        if (origin) {
          let originHost: string
          try {
            originHost = new URL(origin).host
          } catch {
            writeJson(res, 400, envelopeError('invalid-origin', 'invalid Origin header'))
            return
          }
          if (!req.headers.host || originHost !== req.headers.host) {
            writeJson(res, 403, envelopeError('origin-not-allowed', 'same-origin requests only'))
            return
          }
        }
        if (!String(req.headers['content-type'] || '').toLowerCase().startsWith('application/json')) {
          writeJson(res, 415, envelopeError('content-type-not-supported', 'application/json required'))
          return
```

</details>

**依据 4 · 源码核查**：[src/gateway.ts:183-195](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/gateway.ts#L183-L195)

设置网关将执行相关配置限定到本地。

<details>
<summary>查看原文（13行）</summary>

```text
): Promise<SetResult> {
  const rawPatch = body && typeof body === 'object' ? (body as { patch?: unknown }).patch : undefined
  const localOnly = rawPatch && typeof rawPatch === 'object'
    ? Object.keys(rawPatch as Record<string, unknown>).filter((key) => LOCAL_ONLY_SETTING_KEYS.has(key))
    : []
  if (localOnly.length > 0) {
    const error = new Error(
      `ego-browser: ${localOnly.join(', ')} can only be changed in local profile configuration, not over HTTP`,
    ) as CodedErrorLike
    error.code = 'local-config-only'
    throw error
  }
  const patch = extractPatch(body)
```

</details>

#### 缺口

- 未测试不同宿主版本与前端组合
  **影响**：不同代的授权边界和面板可用性仍待宿主验收
  **进一步探讨**：对照合规测试账号的正常会话与拒绝响应，并确认面板呈现目标测试页

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 自有应用的开发者何时值得试用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

相对人工浏览器开页、操作、观察并回填结果，这个组合的增量在一次会话里的语义输出、观察窗和可核查的目标变化。首次需要本机浏览器、兼容 DSH、单独测试 profile；后续安装与版本调整、观察状态确认和故障重启由操作者承担。没有本轮耗时、现金或额外资源数据。

适合用完全可控的测试页面对照同一个步骤，记录页面目标辨认、结果回填和故障恢复耗时。需要并发核查时，可在两个会话里显示独立的无敏标记，比较页面归属是否一致。若出现目标不符、权限拒绝、结果断言失败或后台停止状态不明，应结束试用并回手工浏览。只有当相同结果标准下减少了人工往返和返工，才支持扩大使用。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2154-2164](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/index.ts#L2154-L2164)

观察代次错误可被明确发现。

<details>
<summary>查看原文（11行）</summary>

```text
          markEgoToolCall(sessionId)
          const requestedSnapshotId = typeof args.snapshotId === 'string' ? args.snapshotId.trim() : ''
          if (requestedSnapshotId !== '' && SNAPSHOT_GUARDED_ACTIONS.has(opts.name)) {
            const guardKey = `${sessionId ?? '-'}:${str(args.space, cfg.defaultSpace)}:${str(args.scope, 'full_page')}`
            const currentSnapshotId = snapshotCache.currentId(guardKey)
            if (currentSnapshotId !== requestedSnapshotId) {
              return failureValue(
                opts.name,
                `stale snapshot: expected ${requestedSnapshotId}, current ${currentSnapshotId ?? 'none'} — call ego_snapshot again`,
              )
            }
```

</details>

**依据 2 · 源码核查**：[src/cast-server.ts:474-487](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/src/cast-server.ts#L474-L487)

观察窗的浏览器空态、工作进程准备和空间查询有不同反馈。

<details>
<summary>查看原文（14行）</summary>

```text
      // A missing browser.json is not proof that no browser runs (#123): the
      // fallback checks DevToolsActivePort before skipping the worker.
      if (!hasLiveWorker && !(await readBrowserStateWithFallback()).running) {
        return sendJson(res, 200, { ok: false, spaces: [], toolCallCount, reason: 'no live agent browser', frameRelay: true })
      }
      const port = await ensureWorker()
      if (port === null) {
        return sendJson(res, 200, { ok: false, spaces: [], toolCallCount, reason: 'no live agent browser', frameRelay: true })
      }
      const data = await proxyFrom(port, '/api/spaces')
      if (!data) return sendJson(res, 200, { ok: false, spaces: [], toolCallCount, reason: 'worker not ready', frameRelay: true })
      // Attach the host-side tool-call counter (the worker doesn't know about
      // tool invocations; only the host's defineEgoTool path does).
      return sendJson(res, 200, { ...(data as Record<string, unknown>), toolCallCount, frameRelay: true })
```

</details>

**依据 3 · 源码核查**：[runtime/ego-linux/src/chrome.mjs:1392-1406](https://github.com/omdsh-dev/dsh-ego-browser/blob/f567dcf225f12a7212a026a2f887f0b1a1290961/runtime/ego-linux/src/chrome.mjs#L1392-L1406)

状态保留有利于故障接续，退出要检查状态。

<details>
<summary>查看原文（15行）</summary>

```text
  // Only a confirmed stop may forget the browser. A browser that survived the
  // polite close and the SIGTERM keeps its state file — that file is the only
  // handle left on it — and its profile stays untouched while it lives.
  if (stopped || !state?.pid) {
    await rm(stateFile, { force: true });
    // A SIGTERMed Chrome does not always release its profile lock, which would
    // block the next launch. After a graceful close there is nothing left to
    // clear, and this is a no-op.
    await clearProfileLock(profileDir, host);
  }
  // A stopped browser must not resurrect its tabs on the next cold start
  // (issue #67): only touch the restore files when nothing is running, so a
  // --stop that failed to terminate the browser never edits its live profile.
  if (stopped || !state) await clearSessionRestore(profileDir);
  return stopped;
```

</details>

#### 缺口

- 未测对照工时或工作负载资源
  **影响**：不能估计总拥有成本或任务完成收益
  **进一步探讨**：使用同一合格结果和恢复口径记录人工流程与工具流程总投入

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
