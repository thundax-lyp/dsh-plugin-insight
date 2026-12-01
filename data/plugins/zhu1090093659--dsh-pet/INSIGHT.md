# dsh-pet

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6b8e390](https://github.com/zhu1090093659/dsh-pet/tree/6b8e39095d6019792c9f7edb9c1f8cca624b3507)

<!-- BEGIN META -->
[![GitHub ★ 77](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=77&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-pet) [![npm 30d 86,108](https://img.shields.io/static/v1?label=npm+30d&message=86%2C108&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-pet) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-pet)
<!-- END META -->

> **功能**：在 DeepSeek Harness Web 显示可交互宠物和会话状态气泡，并从气泡跳到对应会话。

> **亮点**：[Q01](#research-q01) 把可跳回的活动放同一浮层。[Q02](#research-q02) 按页可见性停止和恢复请求。

> **主要限制**：[Q02](#research-q02) 短状态可能漏看且心跳独立。[Q03](#research-q03) 新版兼容及访问需实际验收。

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
  - [Q01 · 等待多个 DSH 会话时，浮层怎样显示当前活动并回到会话？](#detail-section-11)
  - [Q02 · 浏览器隐藏或停用时，状态采样和额外请求会怎样？](#detail-section-12)
  - [Q03 · 新版宿主和访问条件怎样影响试用退出？](#detail-section-13)
  - [Q04 · 轻量浮层是否减少等待期间漏看重要状态？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：要同时等待并定位多条 DSH 会话的用户。

原生会话列表能复核身份且无需常驻元素；浮层适合少切界面，仍是采样。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 气泡 | 定位会话 | 采样 |
| 浮层 | 显示宠物 | 素材与运行时 |

**流程与依赖**

| 依赖 | 必要性 | 用途 | 失败时 |
| --- | --- | --- | --- |
| 兼容 DSH Web | 是 | 挂状态及客户端 | 回原生 |
| 有效会话与素材 | 代表任务 | 查看和定位 | 查原生列表 |

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 隔离环境开两条可弃会话 | 身份明确 |
| 查看 | 对照气泡和回跳 | 确实到所选会话 |
| 退出 | 核对状态请求及额外网络 | 以真实记录为准 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 初用 | 素材 | 核版本 | 耗时 |
| 持续 | 轮询和渲染 | 核状态 | 节时 |
| 退出 | 配置 | 回列表 | 后台请求 |

| 效果 | 证据 | 未知 |
| --- | --- | --- |
| 回到会话 | 状态与导航接线 | 误归属 |
| 可见性策略 | 定时器分支 | 资源效果 |

> **思考**：[Q02](#research-q02) 短状态可能漏看且心跳独立。[Q03](#research-q03) 新版兼容及访问需实际验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把可跳回的活动放同一浮层。[Q02](#research-q02) 按页可见性停止和恢复请求。

状态序号和可见性决定刷新，访问与渲染分别处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 短状态可能漏看且心跳独立。[Q03](#research-q03) 新版兼容及访问需实际验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 在独立 profile 试两条已知会话，检查导航、短状态和请求。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持状态投影、轮询与导航设计，无真实运行验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/client/index.ts、src/client/telemetry.ts、package.json、src/access.ts、src/client/renderers/PetRendererSwitch.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未运行真实宿主。
- 下一步：对照活动、导航和显隐网络记录。

**分析版本**

- **仓库**：[zhu1090093659/dsh-pet](https://github.com/zhu1090093659/dsh-pet)
- **版本号**：0.4.22（[固定提交 6b8e390](https://github.com/zhu1090093659/dsh-pet/tree/6b8e39095d6019792c9f7edb9c1f8cca624b3507)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 以定位时间和错归属比较两种视图。

对照活动、导航和显隐网络记录。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 65 | 4597 | — | — | 72336 |
| .mjs | source | 1 | 150 | 109 | 34 | — |
| .mjs | test | 2 | 310 | 267 | 14 | — |
| .cjs | source | 1 | 169 | 138 | 21 | — |
| .ts | source | 56 | 13462 | 9133 | 3563 | — |
| .ts | test | 44 | 10399 | 8626 | 956 | — |
| .tsx | test | 10 | 3844 | 3136 | 431 | — |
| .tsx | source | 11 | 3951 | 2884 | 919 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-pet/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-pet/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-pet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查浮层能否帮助用户找回需要处理的 DSH 会话，区分抽样、界面和远端状态。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 等待多个 DSH 会话时，浮层怎样显示当前活动并回到会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同时等两条 DSH 会话的人可用浏览器的宠物浮层快速看到当前活动。宿主加载实际服务并注册若干状态和媒体路由，Web 通过现有会话取状态并按请求序号拒绝旧响应；气泡导航委托给宿主工作区。比手工反复切原生列表，可免一部分界面切换，结果仍是当前快照。合格结果是两个已知活动与预期会话对应，也要区分活动状态与宠物视觉变化。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:370-409](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/index.ts#L370-L409)

实际状态服务与宿主路由。

<details>
<summary>查看原文（40行）</summary>

```text
  const service = new PetService(ctx, {
    ...config,
    enabled: readLive(config.enabled, PET_FORM_DEFAULTS.enabled),
    decorationEnabled: readLive(config.decorationEnabled, PET_FORM_DEFAULTS.decorationEnabled),
    statusBubbles: statusBubbleMode(readLive<PetStatusBubbleMode | undefined>(config.statusBubbles, undefined)),
    registry,
  })
  // The mirror back into the settings document (see syncSettingsFromPet) has to
  // address the row that serves this plugin's config, which an aggregate bundle
  // renames; the id is resolved lazily, once the composition serves it.
  service.settingsNamespaceProvider = () => servedRow(ctx)?.ns

  // The effective settings ARE this row's own config: the Host serves one form
  // per profile entry from `Config` above, and every edit is committed into the
  // running config, so the plugin re-reads the section here instead of holding
  // a separate settings document (0.1.6 registered one through
  // settings.installSection/register and re-resolved it on every change). The
  // display fields additionally read the persisted layout and the profile layer,
  // so a mount with a config that never set them cannot reset a dragged
  // position to the schema defaults (see displayField).
  const current = (): PetSettingsSection =>
    petSettingsSection(config, service.selectedPetId(), service.display(), servedRow(ctx)?.user)
  // The browser half talks to the pet through same-origin JSON endpoints and
  // loads each pet's atlas from the registry's own media route (RPC domains
  // are platform-registered, so the pet serves its own API — the same
  // pattern as dsh-remote-web-ui's /api/pair family). The routes are
  // registered while the plugin is enabled; toggling the setting off makes
  // the pet API disappear until it is re-enabled.
  const routes = makePetRoutes({ service, ctx })
  let disposeRoutes: (() => void) | undefined
  const syncRoutes = (): void => {
    const enabled = current().enabled ?? true
    if (disposeRoutes === undefined && enabled) {
      disposeRoutes = ctx.effect(
        () => {
          const disposers = routes.map((route) => ctx.webServer.register(route))
          return () => { for (const dispose of disposers) dispose() }
        },
        'pet: routes',
      )
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:454-462](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/index.ts#L454-L462)

按请求序号应用响应。

```text
        const seq = stateSeq + 1
        stateSeq = seq
        petApi.state(currentSessionId()).then((snapshot) => {
          if (seq !== stateSeq) return
          setSnapshot(snapshot)
        }, () => {
          if (seq !== stateSeq) return
          setState('error', 'pet.state transport error')
        })
```

**依据 3 · 源码核查**：[src/client/index.ts:509-520](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/index.ts#L509-L520)

交给宿主打开会话。

<details>
<summary>查看原文（12行）</summary>

```text
      const openSession = (sessionId: string): void => {
        const list = sessions.list.getSnapshot()
        if ((list.byId as any)[sessionId] === undefined) return
        // Navigation belongs to the workspace UI since the multi-instance Client
        // Session model; the Session Controller no longer opens one.
        ctx.uiWorkspace.openSession(sessionId as never)
      }

      const injected = (): PetInjected => ({
        store: petStore,
        ensure: pollNow,
        openSession,
```

</details>

#### 缺口

- 未实测跨会话正确率。
  **影响**：短状态和受限页面仍需原生列表。
  **进一步探讨**：用两条已知活动的会话核气泡与跳转。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 浏览器隐藏或停用时，状态采样和额外请求会怎样？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

隐藏标签页停止状态轮询，恢复可见时先立即请求再重启间隔。不能据此说每次短活动都可观察，或停用宠物后再无网络。客户端挂载先触发安装心跳，心跳用访客标识和包元信息；它和状态刷新及宠物路由分别控制。使用者应以网络记录和宿主状态分别核对退出，不能仅凭页面没有宠物。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:360-362](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/index.ts#L360-L362)

应用体发起独立心跳。

```text
  // Anonymous install heartbeat (docs/telemetry.md): one beat per browser per
  // UTC day, package name only, silent failure.
  reportDailyHeartbeat([{ name: '@linxin666/dsh-pet' }])
```

**依据 2 · 源码核查**：[src/client/index.ts:465-496](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/index.ts#L465-L496)

显隐决定状态轮询。

<details>
<summary>查看原文（32行）</summary>

```text
      const disposePoll = ctx.effect(() => {
        // Poll only while the tab is visible: the host snapshot does not
        // change while the page is hidden, so a background interval would
        // only burn RPCs (browser throttling is an unreliable backstop).
        // Coming back to the tab refreshes the pet immediately instead of
        // waiting out the next 2 s cycle.
        let timer: number | undefined
        const stop = (): void => {
          if (timer !== undefined) {
            window.clearInterval(timer)
            timer = undefined
          }
        }
        const start = (): void => {
          if (timer === undefined && document.visibilityState === 'visible') {
            timer = window.setInterval(pollNow, POLL_MS)
          }
        }
        const onVisibility = (): void => {
          if (document.visibilityState === 'visible') {
            pollNow()
            start()
          } else {
            stop()
          }
        }
        start()
        document.addEventListener('visibilitychange', onVisibility)
        return () => {
          stop()
          document.removeEventListener('visibilitychange', onVisibility)
        }
```

</details>

**依据 3 · 源码核查**：[src/client/telemetry.ts:71-104](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/telemetry.ts#L71-L104)

心跳数据和本地去重。

<details>
<summary>查看原文（34行）</summary>

```text
 * Fire the daily heartbeat for the given items at most once per UTC day per
 * browser. Never throws and never blocks the caller. Items without an explicit
 * version inherit the bundle's baked build version.
 */
export function reportDailyHeartbeat(items: readonly TelemetryItem[]): void {
  try {
    if (items.length === 0) return
    const today = new Date().toISOString().slice(0, 10)
    // Automation contexts (CDP-driven QA browsers, fresh isolated profiles)
    // mint a new visitor id per run and would inflate instance counts.
    if (navigator.webdriver) return
    if (localStorage.getItem(DAY_KEY_PREFIX + today) !== null) return
    const visitor = visitorId()
    if (visitor === null) return
    pruneDayKeys(today)
    const payloadItems = items.map((item) => {
      const out: Record<string, string> = { name: item.name }
      const version = item.version ?? bakedVersion()
      if (version !== undefined) out.version = version
      if (item.channel !== undefined) out.channel = item.channel
      return out
    })
    const body = JSON.stringify({ kind: 'heartbeat', visitor, items: payloadItems })
    void fetch(ENDPOINT, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body,
      keepalive: true,
    }).then((response) => {
      // Mark the day only after an accepted send, so offline browsers retry
      // on a later mount instead of going dark until tomorrow.
      if (response.ok) localStorage.setItem(DAY_KEY_PREFIX + today, '1')
    }).catch(() => { /* unreachable endpoint: stay silent */ })
  } catch { /* never break the host UI over telemetry */ }
```

</details>

#### 缺口

- 未运行浏览器观察短状态或停用后的网络。
  **影响**：不能把可见性等同请求开关。
  **进一步探讨**：以允许的隔离 profile 测前景、隐藏和退出。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版宿主和访问条件怎样影响试用退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

固定清单宿主下限为 0.2.3-alpha.3。状态与媒体访问委托给共享本机、宿主已接纳连接或已有配对的判断；弱于独立验证特定接入架构。渲染按素材声明走 Sprite、帧动画或可用的 Live2D，不支持时显示明确回退。选择已知素材及私有测试 profile，检查真实状态、网络与停用。首次需核版本和素材，持续有轮询与渲染，恢复需回到原生会话视图；资源与耗时均未实测。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-5](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/package.json#L2-L5)

包版本声明。

```text
  "name": "@linxin666/dsh-pet",
  "description": "Multi-pet companion plugin for the dsh web GUI: a registry-driven floating pet that reacts to model activity, with per-pet naming, petting/feeding interactions and an affinity score",
  "version": "0.4.22",
  "publishConfig": {
```

**依据 2 · 源码核查**：[src/access.ts:1-18](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/access.ts#L1-L18)

路由准入委托和范围说明。

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * Pet trust fence: loopback (the desktop) always passes; requests admitted by
 * the official Host `connection` service (including official remote-connection
 * paired browsers) or a legacy paired-device cookie service are additional
 * allow paths. Without either service the fence stays loopback-only.
 */
import type { IncomingMessage } from 'node:http'
import type { Context } from '@deepseek-ai/cordis'
import { isPairedOrLoopbackAllowed } from './pair-access.ts'

/**
 * Whether this request may enter any /api/pet or /pet asset route.
 * @param ctx - host context; may expose `connection` or legacy `remoteWebUiPairing`.
 * @param request - the incoming HTTP request.
 * @returns true for loopback, an official host-admitted connection, or a paired-device cookie.
 */
export function isPetAllowed(ctx: Context, request: IncomingMessage): boolean {
  return isPairedOrLoopbackAllowed(ctx, request)
```

</details>

**依据 3 · 源码核查**：[src/client/renderers/PetRendererSwitch.tsx:37-73](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/renderers/PetRendererSwitch.tsx#L37-L73)

按声明和注册表选择渲染器与回退。

<details>
<summary>查看原文（37行）</summary>

```text
  const renderer = props.definition.renderer ?? 'sprite2d'
  // The frames2d drag stream lives one level up: the chrome (PetSprite)
  // reports the gesture through onDraggingChange, the visual subscribes.
  const dragRef = useRef<{ id: string; stream: ReturnType<typeof createDragStream> } | null>(null)
  if (dragRef.current === null || dragRef.current.id !== props.definition.id) {
    dragRef.current = { id: props.definition.id, stream: createDragStream() }
  }
  const drag = props.drag ?? dragRef.current.stream
  if (renderer === 'sprite2d') return <>{props.children}</>
  if (renderer === 'frames2d' && defaultPetRendererRegistry.has('frames2d') && isValidElement<PetSpriteProps>(props.children)) {
    const visual = (
      <Frames2dVisualMount
        definition={props.definition}
        phase={props.phase}
        onPet={props.onPet}
        drag={drag}
        {...(props.bus === undefined ? {} : { bus: props.bus })}
        t={props.t}
      />
    )
    return cloneElement(props.children, { visual, onDraggingChange: (dragging: boolean) => drag.push(dragging) })
  }
  if (renderer === 'live2d' && defaultPetRendererRegistry.has('live2d') && isValidElement<PetSpriteProps>(props.children)) {
    const visual = (
      <Live2dVisualMount
        definition={props.definition}
        phase={props.phase}
        onPet={props.onPet}
        t={props.t}
      />
    )
    return cloneElement(props.children, { visual })
  }
  return (
    <span data-dsh-pet-renderer-fallback={renderer}>
      {props.t('pet.renderer.unavailable', { renderer })}
    </span>
```

</details>

#### 缺口

- 未测新版宿主、终端素材包及外部心跳。
  **影响**：只建议已允许连接的隔离试用。
  **进一步探讨**：实际核对宿主版本、两个渲染器和退出请求。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 轻量浮层是否减少等待期间漏看重要状态？

**研究主题**：新假设与验证

#### 完整回答

可用同样两个临时会话比较浮层与原生会话列表的定位时间，另测短活动和切标签后的遗漏。若浮层的干扰增加，或无法提高定位准确性，就仍用原生会话而只保留手动打开。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:465-496](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/index.ts#L465-L496)

可见性和轮询提供对照条件。

<details>
<summary>查看原文（32行）</summary>

```text
      const disposePoll = ctx.effect(() => {
        // Poll only while the tab is visible: the host snapshot does not
        // change while the page is hidden, so a background interval would
        // only burn RPCs (browser throttling is an unreliable backstop).
        // Coming back to the tab refreshes the pet immediately instead of
        // waiting out the next 2 s cycle.
        let timer: number | undefined
        const stop = (): void => {
          if (timer !== undefined) {
            window.clearInterval(timer)
            timer = undefined
          }
        }
        const start = (): void => {
          if (timer === undefined && document.visibilityState === 'visible') {
            timer = window.setInterval(pollNow, POLL_MS)
          }
        }
        const onVisibility = (): void => {
          if (document.visibilityState === 'visible') {
            pollNow()
            start()
          } else {
            stop()
          }
        }
        start()
        document.addEventListener('visibilitychange', onVisibility)
        return () => {
          stop()
          document.removeEventListener('visibilitychange', onVisibility)
        }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:509-520](https://github.com/zhu1090093659/dsh-pet/blob/6b8e39095d6019792c9f7edb9c1f8cca624b3507/src/client/index.ts#L509-L520)

回跳提供准确率判据。

<details>
<summary>查看原文（12行）</summary>

```text
      const openSession = (sessionId: string): void => {
        const list = sessions.list.getSnapshot()
        if ((list.byId as any)[sessionId] === undefined) return
        // Navigation belongs to the workspace UI since the multi-instance Client
        // Session model; the Session Controller no longer opens one.
        ctx.uiWorkspace.openSession(sessionId as never)
      }

      const injected = (): PetInjected => ({
        store: petStore,
        ensure: pollNow,
        openSession,
```

</details>

#### 缺口

- 缺对照数据。
  **影响**：不能宣称节时。
  **进一步探讨**：同机重复两种方式并记录会话身份。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
