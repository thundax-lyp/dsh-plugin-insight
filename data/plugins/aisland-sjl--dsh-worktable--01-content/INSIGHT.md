# DSH Worktable

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0f8cd2d](https://github.com/Aisland-SJL/dsh-worktable/tree/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content)

<!-- BEGIN META -->
[![GitHub ★ 905](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=905&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aisland-SJL/dsh-worktable)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供项目侧栏、可停靠的分屏内容窗和集中查看会话运行状态的控制室。

> **亮点**：[Q01](#research-q01) 的首次引导和 [Q02](#research-q02) 的归属校验让项目、会话与当前产物引用集中到可停靠窗口。

> **主要限制**：[Q02](#research-q02) 能核验产物挂在哪个窗，内容修订仍需核对；[Q03](#research-q03) 终端与文件权限沿用宿主环境，项目切换没有资源隔离。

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
  - [Q01 · 控制室的首次配置会建立哪些状态，为什么比切换多个原生会话更集中？](#detail-section-11)
  - [Q02 · 自定义窗与会话、文件夹如何关联，晚到的结果会不会误挂？](#detail-section-12)
  - [Q03 · 精确宿主版本、预览及终端对权限有哪些依赖？](#detail-section-13)
  - [Q04 · 何时值得试用，怎样区分归属正确与产物可验收？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在个人 DSH 环境并行处理多个项目时，把宿主会话、项目文件和页面预览放在一个工作区里。

原生会话结合独立终端、文件管理器和浏览器也可完成任务；插件组织切换，文件和进程权限仍由宿主管理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话与目录追随 | 在项目视图定位对应宿主会话 | 手动指定目录可保留，需核对实际归属 |
| 控制室 | 集中显示多个项目运行快照 | 结束状态需人工验收 |
| 产物窗口 | 按 manifest 显示任务文件 | 只校验归属和当前引用 |
| 终端与文件窗 | 就地操作项目文件 | 依赖宿主和本地授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 Node | 必需 | 宿主 UI 和会话绑定 | 选择包声明的精确版本 |
| connection 认证 | 文件及终端必需 | 判定私有权限 | 缺服务时拒绝 |
| node-pty 与 ws | 终端按需 | 宿主终端 | 服务欠依赖时无法提供 |
| 独立无敏感目录 | 试用前提 | 对照归属和恢复 | 路径混用时先停止文件操作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 建项目 | 操作者选择会话和目录 | 绑定与实际目录一致 |
| 看状态 | 宿主打开控制室和目标窗 | 运行状态与宿主会话一致 |
| 核产物 | 操作者打开可辨认样例 | 内容、路径和归属都正确 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地宿主、预览和备份 | 独立目录、配置会话 | 耗时未测 |
| 持续 | 网页、终端、模型资源 | 核对绑定与真正输出 | 模型调用按实际任务 |
| 失败恢复 | 目录备份和可能重试 | 关终端、撤挂并确认文件 | 授权与重启恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 多项目状态 | 从现有宿主会话快照显示 | 任务是否已达到业务结果 |
| 窗口自动挂载 | 身份和异步读取序号校验 | 同名内容是否已是正确修订 |
| 本机文件及终端 | 私有 API 授权和预览范围 | 跨环境即时撤权和并发资源 |

> **思考**：[Q02](#research-q02) 能核验产物挂在哪个窗，内容修订仍需核对；[Q03](#research-q03) 终端与文件权限沿用宿主环境，项目切换没有资源隔离。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的首次引导和 [Q02](#research-q02) 的归属校验让项目、会话与当前产物引用集中到可停靠窗口。

[Q02](#research-q02) 在异步读取后重新查归属。[Q03](#research-q03) 把私有操作面与临时预览文件的读取范围分开。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 能核验产物挂在哪个窗，内容修订仍需核对；[Q03](#research-q03) 终端与文件权限沿用宿主环境，项目切换没有资源隔离。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在声明支持的个人宿主用两个小目录试验绑定，再验证文件和页面，权限或归属异常时回原生操作。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持多项目组织、身份与预览照看，兼容性与实际工作收益仅能在限定环境试验。

- 已检查：作者 README、包清单、源码路径 01_content/README.md、01_content/build.mjs、01_content/cordis.patch.yml、01_content/package.json、01_content/src/client/SandboxedFrame.tsx、01_content/src/client/changelog.ts、01_content/src/client/index.tsx、01_content/src/client/split.tsx、01_content/src/client/widgetMount.ts、01_content/src/index.ts、01_content/src/previewFiles.ts、01_content/src/requestAuth.ts、README.md 及固定范围 inventory；组件：01_content。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅 01_content 源码，检查首次设置、会话送入、产物挂载、私有请求与文件预览；运行及平台兼容来自不同证据层。
- 下一步：用两个独立可丢弃项目通过工作台完成建组、切换、预览和关闭，对照实际文件及终端活动状态。

**分析版本**

- **仓库**：[Aisland-SJL/dsh-worktable](https://github.com/Aisland-SJL/dsh-worktable)
- **版本号**：0.6.0（[固定提交 0f8cd2d](https://github.com/Aisland-SJL/dsh-worktable/tree/0f8cd2d5a1a4f67e9607883108e6d881a25367de)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 建议可见的内容摘要与人工验收关联，测试是否比当前绑定检查更能减少错版误认。

用两个独立可丢弃项目通过工作台完成建组、切换、预览和关闭，对照实际文件及终端活动状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 4 | 599 | 474 | 97 | — |
| .mjs | test | 1 | 72 | 45 | 14 | — |
| .js | source | 2 | 25152 | 23713 | 1982 | — |
| .md | source | 1 | 135 | — | — | 4472 |
| .ts | source | 16 | 2870 | 2483 | 235 | — |
| .tsx | source | 3 | 6731 | 5979 | 529 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/Aisland-SJL/dsh-worktable/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Aisland-SJL/dsh-worktable/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/Aisland-SJL/dsh-worktable/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同时维护多个 DSH 项目时，工作台如何建立正确的会话和目录归属，查看任务状态和预览结果有哪些边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 控制室的首次配置会建立哪些状态，为什么比切换多个原生会话更集中？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用于同一操作者需要轮询多个有明确归属的项目。首次打开时，有有效绑定就打开控制室；缺绑定或宿主列表显示失效时，打开配置。默认建议采用主目录下的 Worktable 文件夹。选择复用时写入选中的既有会话 ID，并在具备已知会话目录时同步目录及跟随标记。新建则要求绝对路径，经宿主路由先建目录，再尝试创建指定工作区的宿主会话；会话完整配置后写入绑定和目录。不需要发送一条提示来启动会话；如果创建会话失败，之前已建目录可以保留。监控按已有绑定读取已有宿主会话快照，让用户一次查看进展；运行结束只是宿主状态，用户还要打开产物查看是否符合任务要求。单项目时原生会话切换的成本低，工作台的管理负担可能超过收益。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:23-40](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/README.md#L23-L40)

作者说明工作台流程和运行结束的语义。

<details>
<summary>查看原文（18行）</summary>

```text
### 🧩 Sidebar app drawer

- Collects your self-hosted projects (and resident plugins like dsh-travelatlas) in one place
- Rename / icon / reorder / hide each project; per-project folder; **project ↔ conversation binding** — opening a project switches the chat pane to its bound conversation
- Collapse the sidebar and every project becomes a tappable square tile (icon only)

### 🪟 Dockable split workspace

- Declarative layout presets (left column / top row / main grid + right chat pane)
- Draggable dividers, per-pane tabs, per-layout width persistence
- Built-in panes: **file explorer, terminal, browser, animation site, custom window**
- Custom window: send a requirement to a new or existing conversation; the agent builds it and the result auto-mounts into the window (locked)

### 🖥️ Control room (built-in default project)

- A pinned, undeletable first project — bind one management conversation on first open
- A configurable card grid mirrors visible projects: working / needs you / run ended, with available runtime and the latest readable assistant reply. Run ended does not indicate task success.
- Event-driven host snapshot mirroring; status monitoring does not call a model
```

</details>

**依据 2 · 源码核查**：[01_content/src/client/index.tsx:1675-1708](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/index.tsx#L1675-L1708)

区分有效绑定与首次引导，并尝试默认目录。

<details>
<summary>查看原文（34行）</summary>

```text
  const consoleReady = (): boolean => {
    const sid = projectsRef.current.projects.bindings[CONSOLE_ID]
    if (!sid) return false
    let snap: any = null
    try { snap = sessionBridge?.list?.getSnapshot?.() } catch {}
    if (isStaleBinding(snap, sid)) { setProjectBinding(CONSOLE_ID, null); return false }
    return true
  }

  /** 控制室卡片点击：已设置 → 打开控制室；未设置 → 首次引导 */
  const clickConsoleCard = (anchor: HTMLElement) => {
    void anchor
    if (consoleReady()) { openConsole(); return }
    openConsoleSetup()
  }

  /** 控制室两个小点：未设置时与卡片同一入口（首次引导），已设置后才是「修改设置」弹窗 */
  const clickConsoleDots = (anchor: HTMLElement) => {
    if (consoleReady()) { openBindPick(CONSOLE_ID, anchor); return }
    openConsoleSetup()
  }

  /** 打开首次引导弹窗（居中，不依赖锚点） */
  const openConsoleSetup = () => {
    setConsoleBind({ x: 0, y: 0 })
    setConsoleChoice('new')
    setConsolePick('')
    setConsoleErr('')
    setConsoleGroups([])
    fetchSessionGroups().then((res) => setConsoleGroups(res.groups)).catch(() => setConsoleGroups([]))
    // 默认文件夹 = 用户主目录/Worktable；拿不到就留空，由占位提示引导用户选择
    fetch('/api/worktable/home').then((r) => r.ok ? r.json() : null).then((d) => {
      if (d && typeof d.home === 'string' && d.home) setConsoleFolder((prev) => prev || joinPath(d.home, 'Worktable'))
    }).catch(() => {})
```

</details>

**依据 3 · 源码核查**：[01_content/src/client/index.tsx:1711-1759](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/index.tsx#L1711-L1759)

复用和新建顺序及分阶段错误。

<details>
<summary>查看原文（49行）</summary>

```text
  /** 首次引导：用已有对话（绑定后直接打开控制室）。项目文件夹跟随该对话所在文件夹。 */
  const bindConsoleExisting = (sid: string) => {
    const path = bindInfoOf(consoleGroups, sid).path
    persistProjects((prev) => ({
      ...prev,
      bindings: { ...prev.bindings, [CONSOLE_ID]: sid },
      ...(path ? { folders: { ...prev.folders, [CONSOLE_ID]: path }, folderFollows: { ...prev.folderFollows, [CONSOLE_ID]: true } } : {}),
    }))
    setConsoleBind(null)
    openConsole(sid)
  }

  /** 新建专属对话：用户选定的文件夹即分组（新宿主经 createHostSession 注册/复用该目录的工作区，
   *  旧宿主按 cwd 建会话）。不创建未分组空会话、不替用户改组、不发激活消息。
   *  每一步失败都给出具体原因，不再只提示「创建失败」。 */
  const bindConsoleNew = async () => {
    const b = sessionBridge
    if (!b || typeof b.sessions?.create !== 'function') { setConsoleErr(t('console.errHost')); return }
    const folder = consoleFolder.trim()
    if (!folder) { setConsoleErr(t('console.errFolderEmpty')); return }
    if (!isAbs(folder)) { setConsoleErr(t('console.errFolderRelative')); return }
    setConsoleBusy(true); setConsoleErr('')
    let stage: 'folder' | 'session' = 'folder'
    try {
      // 宿主 workspace.create 要求目录已存在：先建（已存在视为成功）
      const r = await fetch('/api/worktable/mkdir', { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ path: folder }) })
      const d = await r.json().catch(() => ({}))
      if (!r.ok || !d?.ok) {
        if (d?.error === 'parent not found') throw new Error(t('console.errParentMissing'))
        throw new Error(t('console.errFolder', { msg: String(d?.error ?? 'HTTP ' + r.status) }))
      }
      stage = 'session'
      const dir = typeof d.path === 'string' && d.path ? d.path : folder
      const sessionId = await createHostSession(b.sessions, b.workspaces, { cwd: dir }, 'auto')
      await ensureSessionPreset(sessionId) // 管理对话同样应用部署默认预设
      await ensureSessionModel(sessionId) // 管理对话同样修复失效 provider
      markPluginSessionOpen(sessionId)
      // 引导一次写齐两项：绑定对话 + 项目文件夹（文件夹跟随该对话），之后「修改设置」弹窗两项都有值
      persistProjects((prev) => ({
        ...prev,
        bindings: { ...prev.bindings, [CONSOLE_ID]: sessionId },
        folders: { ...prev.folders, [CONSOLE_ID]: dir },
        folderFollows: { ...prev.folderFollows, [CONSOLE_ID]: true },
      }))
      setConsoleBind(null)
      openConsole(sessionId)
    } catch (e: any) {
      const msg = typeof e?.message === 'string' && e.message ? e.message : String(e ?? 'unknown')
      setConsoleErr(stage === 'folder' ? msg : t('console.errSession', { msg }))
```

</details>

**依据 4 · 源码核查**：[01_content/src/client/index.tsx:1182-1201](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/index.tsx#L1182-L1201)

监控查看现有绑定，而非激活冷会话。

<details>
<summary>查看原文（20行）</summary>

```text
      const e = byId[sid]
      if (!e) return 'idle'
      // Read an existing binding only; never activate a cold session to classify status.
      let face: any
      try { face = sessionBridge?.sessions?.binding?.(sid)?.session?.getSnapshot?.() } catch {}
      return consoleStatusOf(e, pendingAckForSession(sid), face)
    }
    // 运行时长：任务 startedAt → 新版 chat legacy.turnTimings → 旧会话面；未知不虚构。
    const runtimeOf = (sid: string | undefined): number | null => {
      if (!sid) return null
      return sessionRuntimeMs(snap, sid, sessionBridge?.sessions, sessionConversationSource, now)
    }
    const ackMap = loadNotifyAck()
    const make = (id: string, name: string, icon: string, self: boolean): ConsoleCardData => {
      const sid = pr.projects.bindings[id]
      const status = statusOf(sid)
      // 发光 = 本轮结束/待决且未被确认；结束不承诺任务成功。
      const glow = !!sid && ((status === 'done' && ackMap[sid] !== 'done') || (status === 'need' && ackMap[sid] !== pendingAckForSession(sid)))
      return {
        id, name, icon,
```

</details>

#### 缺口

- 宿主服务响应失败时的实际残留和可重试性未运行
  **影响**：影响中止后能否自动恢复
  **进一步探讨**：使用空目录配置后在测试宿主检查目录和会话创建分别失败的实际状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自定义窗与会话、文件夹如何关联，晚到的结果会不会误挂？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

自定义窗默认采用新建会话流程，也可主动选择当前或其他项目的会话。发送到已归属其他项目的可用会话时，客户端可确认后发送需求，但在该分支不给当前项目自动绑定，避免把发送动作误作会话所有权迁移。目录为空或设置成跟随时，改绑可更新项目目录；手动布局与目录需要操作者核对，绑定或目录改变会使已有自动结果挂载失效。

挂载函数异步读取 manifest 前后都检查身份和读取序号，再解析窗口对应的结果，对当前开启项目替换目标窗；关闭时保留待用记录，异常时保持原样。这个过程验证归属和最新读取请求，不验证目标 HTML 内容的发布修订或原子切换。两个项目若使用相同物理目录，宿主权限及文件都仍然共享。看见对应项目的窗口变化只说明插件接受了结果引用，真正交付仍要检查文件内容和任务版本。

#### 证据与依据

**依据 1 · 源码核查**：[01_content/src/client/split.tsx:2714-2734](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/split.tsx#L2714-L2734)

新建与复用步骤不同，共享会话场景只发送不自动改绑。

<details>
<summary>查看原文（21行）</summary>

```text
      const proj = projects.find((p) => p.id === projectId)
      const pname = proj?.name ?? projectId
      if (mode === 'new') {
        let group: any = { kind: 'none' }
        if (groupMode === 'existing' && groupId) group = { kind: 'existing', workspaceId: groupId }
        else if (groupMode === 'new') {
          const p = newGroupPath.trim()
          if (!p) { setFail(T('custom.errFolderEmpty')); return }
          if (!isAbs(p)) { setFail(T('custom.errFolderRelative')); return }
          group = { kind: 'new', path: p }
        }
        const sid = await custom.submit(projectId, pname, text, group, paneTitle)
        setBindNote((custom.autoBind?.(sid) ?? 'none') as any)
      } else {
        if (!sessionId) return
        const others = othersOf(sessionId)
        await custom.sendToSession(sessionId, projectId, pname, text, paneTitle)
        // 对话已属于其他项目：只发送，不自动绑定，避免两个项目共用一个对话
        if (others.length > 0 && !mineOf(sessionId)) { setSharedWith(others.join('、')); setBindNote('shared') }
        else setBindNote((custom.autoBind?.(sessionId) ?? 'none') as any)
      }
```

</details>

**依据 2 · 源码核查**：[01_content/src/client/index.tsx:1896-1911](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/index.tsx#L1896-L1911)

绑定及目录改动触发既有自动挂载失效。

<details>
<summary>查看原文（16行）</summary>

```text
  /** 绑定 / 解绑会话（弹窗保持打开，绑定结果即时显示在「绑定对话」框里）。
   *  绑定时：项目文件夹为空或「跟随对话」→ 同步为对话所在文件夹；用户手动设过 → 不动，由弹窗提示。
   *  控制室解绑 = 回到未设置状态：关闭设置弹窗，下次点击走首次引导。 */
  const setProjectBinding = (id: string, sessionId: string | null) => {
    if ((projectsRef.current.projects.bindings[id] ?? null) !== sessionId) invalidateWidgetProject(id)
    const path = sessionId ? bindInfoOf(bindGroups, sessionId).path : ''
    const cur = projectsRef.current.projects
    const follow = !!path && (!cur.folders[id] || cur.folderFollows[id] === true)
    if (follow && cur.folders[id] !== path) invalidateWidgetProject(id)
    persistProjects((prev) => {
      const next = { ...prev.bindings }
      if (sessionId) next[id] = sessionId
      else delete next[id]
      if (!follow) return { ...prev, bindings: next }
      return { ...prev, bindings: next, folders: { ...prev.folders, [id]: path }, folderFollows: { ...prev.folderFollows, [id]: true } }
    })
```

</details>

**依据 3 · 源码核查**：[01_content/src/client/index.tsx:1959-1989](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/index.tsx#L1959-L1989)

确认项目归属、读取序号及目标窗口后挂载。

<details>
<summary>查看原文（31行）</summary>

```text
  /** 只处理当前有效绑定。await 后与实际替换前重新查归属，窗口编号非法时不退到窗口1。 */
  const applyWidgetManifest = useCallback(async (binding: WidgetBinding, rawManifest: string | null, force = false): Promise<void> => {
    let current = widgetProjectOf(binding.projectId)
    if (!mountedRef.current || !widgetRegistry.isCurrent(binding, current.spec, current.folder)) return
    const readSeq = (widgetReadSeqRef.current[binding.bindingId] ?? 0) + 1
    widgetReadSeqRef.current[binding.bindingId] = readSeq
    try {
      let raw = rawManifest
      if (raw == null) {
        const r = await fetch('/api/worktable/file?path=' + encodeURIComponent(widgetManifestPath(binding)), { cache: 'no-store' })
        if (!r.ok) return
        raw = (await r.text()).trim()
      }
      current = widgetProjectOf(binding.projectId)
      if (!mountedRef.current || !raw || widgetReadSeqRef.current[binding.bindingId] !== readSeq) return
      const resolved = widgetRegistry.resolve(binding, raw, current.spec, current.folder)
      if (!resolved || (!force && mountedWidgetRef.current[binding.bindingId] === raw)) return
      const content = buildMountContent(binding.folder, resolved.item)
      if (!content) return
      const open = splitStore.active && splitStore.spec?.id === binding.projectId
      if (open) {
        // 新标签 id 使同名 HTML 在下一次完成后重新加载；不会用 raw 指纹挡住追改。
        splitStore.lockPane(resolved.target.row, resolved.target.index, content)
        recordMountedWidget(binding.bindingId, raw)
        delete pendingMountRef.current[binding.bindingId]
        persistPendingWidgets()
      } else {
        pendingMountRef.current[binding.bindingId] = { binding }
        persistPendingWidgets()
      }
    } catch { /* 没有可验证的结果，不挂载旧目录的其他文件。 */ }
```

</details>

#### 缺口

- 同名文件跨任务写入时，操作端看到的内容版本未验证
  **影响**：影响项目归属正确但交付内容不对的风险
  **进一步探讨**：用不同内容的两份低敏感项目验收切换与手动校对

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 精确宿主版本、预览及终端对权限有哪些依赖？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

包声明兼容版本集合是 0.2.0-rc.2、0.2.1-rc.3、0.2.1-rc.5、0.2.2-rc.1、0.2.2-rc.5，Node 至少 22；作者分别列出 Windows Desktop 与隔离 Web 的不同验证深度，不能把这一组版本当作各操作系统等价。补丁挂载包主入口，客户端依赖宿主 slots、primitives 和 locale。文件类私有 API 经宿主 connection.admit 判定。新宿主只允许 owner principal；旧版回退只接受与宿主当前 operator 为同一个对象且没有 principal 的 peer。未登录返回 401，非授权者返回 403，鉴权服务缺失、失败或没有有效响应返回 503。终端 WebSocket 升级也走此鉴权，并依赖 ws/node-pty 和能启动的 shell。实际 PTY 使用宿主完整进程环境（含宿主可访问的环境变量，而非按项目筛选）。授权发生在升级，已建立连接的消息处理未重新读取鉴权；套接字关闭会尝试结束终端，插件卸载另尝试终止所有仍存的客户端和终端。因而更新权限不能直接等同已经建立的终端被立即撤销。
 
文件保存把当前编辑文本发给宿主，宿主按权限直接写实际路径、没有按项目生成副本或做修订冲突检查，共享目录中的其它操作可被后续写入覆盖。另一个撤销边界在自动挂载：撤销记录先更新内存，落盘失败被吞掉，当前页生效但无法保证重载后仍生效。建立新任务绑定的存储失败有回滚，不能外推到撤销路径。

预览 HTML 目录走短期只读授权和页面隔离；仅已挂目录范围内的常规文件允许通过单句柄读取，单项有尺寸上限，并在读前后复核身份和授权仍有效。它是受控的本机预览面，不提供操作系统沙箱或并发资源配额。iframe 不共享宿主文档来源，关闭时以 keepalive 请求撤销临时授权，反馈失败被忽略；后端还有空闲失效和插件卸载清空，切项目或发出请求本身不能证明授权马上失效。授权失败、终端欠依赖或必须避免接触共享目录时，不宜启用对应窗格。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:7-9](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/README.md#L7-L9)

作者报告版本边界及端侧验证范围。

```text
> Version **0.6.0**: a first-run setup for the control room (create a dedicated conversation or use an existing one; defaults to a `Worktable` folder), project folders that follow the bound conversation, custom windows that default to a new conversation and label which project owns each conversation, and redesigned sidebar status dots (blue breathing / green run ended / yellow needs you). Adds exact compatibility with DSH **0.2.2-rc.1 / 0.2.2-rc.5**. Publication status follows [GitHub Releases](https://github.com/Aisland-SJL/dsh-worktable/releases).

> Compatibility is limited to the tested DSH versions **0.2.0-rc.2 / 0.2.1-rc.3 / 0.2.1-rc.5 / 0.2.2-rc.1 / 0.2.2-rc.5** on Windows; coverage varies by environment. 0.2.2-rc.5 was confirmed by the user on the official Windows Desktop for the main screens and interactions; for 0.2.2-rc.1 only the isolated web-profile install, cold start, health route, boot manifest and client factory gate were checked. The Web build and full model-task flows were not re-accepted in this release. DSH 0.1.x is outside this release’s support range. Version 0.6.0 retains the identity checks, page isolation, preview limits and layout fixes introduced in 0.5.0. Embedded storage, login, WebGL textures and automatic annotation text extraction can be affected. See [compatibility and security](docs/compatibility-and-security.md) for evidence and limits.
```

**依据 2 · 源码核查**：[01_content/package.json:16-49](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/package.json#L16-L49)

宿主/Web 客户端发布入口及兼容声明。

<details>
<summary>查看原文（34行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "lib/index.js",
    "lib/client.js",
    "cordis.patch.yml",
    "dsh.plugin.json",
    "README.md",
    "LICENSE"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-locale"
      ]
    },
    "compatibility": {
      "dsh": "0.2.0-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.5",
      "dshReleases": {
        "0.2.0-rc.2": "compatible",
        "0.2.1-rc.3": "compatible",
        "0.2.1-rc.5": "compatible",
        "0.2.2-rc.1": "compatible",
        "0.2.2-rc.5": "compatible"
```

</details>

**依据 3 · 源码核查**：[01_content/src/requestAuth.ts:1-22](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/requestAuth.ts#L1-L22)

私有入口按宿主实际鉴权决策。

<details>
<summary>查看原文（22行）</summary>

```text
/** Use the host's current authentication service for every request, never a cached grant. */
export async function requestRejection(ctx: any, req: any): Promise<number | undefined> {
  try {
    const connection = typeof ctx.get === 'function' ? ctx.get('connection') : undefined
    if (!connection) return 503
    if (typeof connection.admit === 'function') {
      const admission = await connection.admit(req)
      if (!admission || typeof admission !== 'object') return 503
      if ('rejection' in admission) return admission.rejection === 401 ? 401 : 403
      const peer = admission.peer
      // 0.2.1 has owner/non-owner principals. 0.2.0 has a single operator Peer.
      if (peer?.principal?.kind === 'owner') return undefined
      if (peer && peer === connection.operator && peer.principal === undefined) return undefined
      return 403
    }
  } catch {}
  // An unavailable or failed security service must not turn into public filesystem access.
  return 503
}

export function rejectionText(status: number): string {
  return status === 401 ? 'unauthorized' : status === 403 ? 'forbidden' : 'Host authentication unavailable'
```

</details>

**依据 4 · 源码核查**：[01_content/src/index.ts:284-306](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/index.ts#L284-L306)

私有路由封装和预览授权。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.effect(() => () => previews.clear(), 'dsh-worktable: preview capabilities')
  // Direct WebServer routes do NOT inherit the host's /api authentication route.
  const register = (route: any, publicAsset = false) => ctx.effect(() => webServer.register({
    ...route,
    handler: async (req: any, res: any) => {
      if (!publicAsset && route.path !== HEALTH_PATH) {
        const rejected = await requestRejection(ctx, req)
        if (rejected !== undefined) { json(res, rejected, { error: rejectionText(rejected) }); return }
      }
      return route.handler(req, res)
    },
  }), 'dsh-worktable: ' + route.path)

  register({
    kind: 'exact', path: '/api/worktable/preview',
    handler: async (req: any, res: any) => {
      if (req.method !== 'POST') { json(res, 405, { error: 'method not allowed' }); return }
      try {
        const body = await readJsonBody(req)
        if (typeof body.revoke === 'string') { previews.revoke(body.revoke); json(res, 200, { ok: true }); return }
        if (typeof body.root !== 'string') { json(res, 400, { error: 'missing root' }); return }
        const token = await previews.mount(body.root)
        json(res, 200, { token, base: PREVIEW_PREFIX + '/' + token + '/' })
```

</details>

**依据 5 · 源码核查**：[01_content/src/previewFiles.ts:46-68](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/previewFiles.ts#L46-L68)

受控文件检查和读入限制。

<details>
<summary>查看原文（23行）</summary>

```text
      // Keep the read bound to one handle. Recheck path/identity around the read
      // to reject ordinary replacement races; this is not an OS filesystem jail
      // against an adversarial local process coordinating ABA path swaps.
      const handle = await open(canonical, 'r').catch(() => null)
      if (!handle) return null
      try {
        const before = await handle.stat({ bigint: true })
        if (!before.isFile()) return null
        const sameFile = (other: typeof before) => other.isFile()
          && other.dev === before.dev && other.ino === before.ino
          && other.size === before.size && other.mtimeNs === before.mtimeNs
          && other.ctimeNs === before.ctimeNs
        const stillValid = async () => {
          const current = await realpath(canonical)
          if (current !== canonical || !inside(mount.root, current)) return false
          const named = await stat(current, { bigint: true })
          const opened = await handle.stat({ bigint: true })
          return sameFile(named) && sameFile(opened)
            && mounts.get(token) === mount && now() - mount.touched < IDLE_MS
        }
        const tooLarge = () => Object.assign(new Error('file too large'), { status: 413 })
        if (before.size > BigInt(PREVIEW_MAX_BYTES)) throw tooLarge()
        if (!(await stillValid())) return null
```

</details>

**依据 6 · 源码核查**：[01_content/src/index.ts:208-226](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/index.ts#L208-L226)

缺依赖则不注册终端；卸载尝试关闭活跃连接和终端。

<details>
<summary>查看原文（19行）</summary>

```text
  const ptyMod = loadPkg('node-pty')
  ctx.logger?.info?.('[dsh-worktable] term deps: ws=' + (wsMod ? 'ok' : 'MISSING') + ' node-pty=' + (ptyMod ? 'ok' : 'MISSING'))
  if (!wsMod || !ptyMod) {
    ctx.logger?.warn('[dsh-worktable] 终端路由未注册：ws/node-pty 不可用')
    return
  }
  const WebSocketServer = wsMod.WebSocketServer ?? wsMod.default?.WebSocketServer
  if (!WebSocketServer) return
  const pty = ptyMod.default ?? ptyMod
  const wss = new WebSocketServer({ noServer: true })
  let disposed = false
  const terminals = new Set<any>()
  ctx.effect(() => () => {
    disposed = true
    for (const ws of wss.clients ?? []) { try { ws.terminate() } catch {} }
    for (const term of terminals) { try { term.kill() } catch {} }
    terminals.clear()
    try { wss.close() } catch {}
  }, 'dsh-worktable: terminal sessions')
```

</details>

**依据 7 · 源码核查**：[01_content/src/index.ts:233-258](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/index.ts#L233-L258)

入口升级鉴权，终端进程传入完整宿主环境。

<details>
<summary>查看原文（26行）</summary>

```text
  ctx.effect(() => webServer.registerUpgrade({
    path: '/api/worktable/term',
    handler: async (req: any, socket: any, head: any) => {
      let rejected = await requestRejection(ctx, req)
      if (disposed) rejected = 503
      if (rejected !== undefined) {
        socket.end(`HTTP/1.1 ${rejected} ${rejectionText(rejected)}\r\nConnection: close\r\nContent-Length: 0\r\n\r\n`)
        return
      }
      wss.handleUpgrade(req, socket, head, (ws: any) => {
        const u = new URL(req.url ?? '/', 'http://dsh.internal')
        const cwd = serverCwd(ctx, u.searchParams.get('sessionId') || undefined, u.searchParams.get('cwd') || undefined)
        const cols = clampDim(Number(u.searchParams.get('cols')), 80)
        const rows = clampDim(Number(u.searchParams.get('rows')), 24)
        let term: any = null
        try {
          const shell = spawnShell()
          term = pty.spawn(shell.cmd, shell.args, { name: 'xterm-256color', cols, rows, cwd, env: process.env })
          terminals.add(term)
        } catch (err) {
          try { ws.send('\r\n[worktable] 终端启动失败：' + String(err)) } catch {}
          try { ws.close() } catch {}
          return
        }
        term.onData((d: string) => { try { ws.send(d) } catch {} })
        term.onExit(() => { terminals.delete(term); try { ws.close() } catch {} })
```

</details>

**依据 8 · 源码核查**：[01_content/src/index.ts:259-283](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/index.ts#L259-L283)

消息处理没有重复鉴权，关闭连接时尝试结束终端。

<details>
<summary>查看原文（25行）</summary>

```text
        ws.on('message', (raw: any) => {
          const text = String(raw)
          try {
            const msg = JSON.parse(text)
            if (msg && msg.type === 'resize' && Number.isFinite(msg.cols) && Number.isFinite(msg.rows)) {
              term.resize(clampDim(msg.cols, cols), clampDim(msg.rows, rows))
              return
            }
          } catch {}
          try { term.write(text) } catch {}
        })
        ws.on('close', () => { terminals.delete(term); try { term.kill() } catch {} })
      })
    },
  }), 'dsh-worktable: terminal upgrade')
}

export function apply(ctx: Context) {
  const webServer = (ctx as any).webServer
  if (!webServer) {
    ctx.logger?.warn('[dsh-worktable] ctx.webServer 不可用（headless profile？），跳过服务端路由')
    return
  }

  const previews = createPreviewFiles()
```

</details>

**依据 9 · 源码核查**：[01_content/src/index.ts:505-521](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/index.ts#L505-L521)

鉴权后的文字保存直接落到实际文件，无项目版本比较。

<details>
<summary>查看原文（17行）</summary>

```text
    kind: 'exact',
    path: '/api/worktable/write',
    handler: async (req: any, res: any) => {
      try {
        if (req.method !== 'POST') { res.writeHead(405); res.end(); return }
        const body = await readJsonBody(req)
        const p = typeof body.path === 'string' ? body.path : ''
        const content = typeof body.content === 'string' ? body.content : ''
        if (!p) { json(res, 400, { error: 'missing path' }); return }
        if (content.length > 20 * 1024 * 1024) { json(res, 413, { error: 'content too large' }); return }
        const abs = pathResolve(p)
        await import('node:fs/promises').then((m) => m.writeFile(abs, content, 'utf8'))
        json(res, 200, { ok: true })
      } catch (err) {
        json(res, (err as any).status ?? 500, { error: String(err) })
      }
    },
```

</details>

**依据 10 · 源码核查**：[01_content/src/client/split.tsx:2538-2555](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/split.tsx#L2538-L2555)

前端提交真实路径与编辑内容，并提示保存失败。

<details>
<summary>查看原文（18行）</summary>

```text
  const enterEdit = () => { setDraft(text ?? ''); setSaveFail(false); setMode('edit') }
  const save = async () => {
    setSaving(true)
    setSaveFail(false)
    try {
      const r = await fetch('/api/worktable/write', {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ path: props.path, content: draft }),
      })
      if (!r.ok) throw new Error('HTTP ' + r.status)
      setText(draft)
      setMode('preview')
    } catch {
      setSaveFail(true)
    } finally {
      setSaving(false)
    }
```

</details>

**依据 11 · 源码核查**：[01_content/src/client/widgetMount.ts:89-107](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/widgetMount.ts#L89-L107)

建立绑定和撤销的存储失败处理不同。

<details>
<summary>查看原文（19行）</summary>

```text
    this.records[projectId] = next
    try { this.persist() } catch (error) { if (before) this.records[projectId] = before; else delete this.records[projectId]; throw error }
    return this.entries(projectId).filter((b) => b.sessionId === sessionId)
  }
  revokePane(projectId: string, paneId: string) {
    const b = this.records[projectId]?.[paneId]
    if (!b || !b.enabled) return
    this.records[projectId] = { ...this.records[projectId], [paneId]: { ...b, enabled: false } }
    try { this.persist() } catch { /* Revocation takes effect in memory even if storage is full. */ }
  }
  revokeProject(projectId: string) {
    if (!this.records[projectId]) return
    for (const b of this.entries(projectId)) this.revokePane(projectId, b.paneId)
  }
  isCurrent(binding: WidgetBinding, spec: WidgetSpec | null | undefined, folder: string | undefined): boolean {
    const current = this.records[binding.projectId]?.[binding.paneId]
    return !!current?.enabled && current.bindingId === binding.bindingId && current.sessionId === binding.sessionId &&
      current.folder === folder && binding.folder === folder && spec?.id === binding.projectId &&
      widgetTargets(spec).filter((t) => t.pane.id === binding.paneId).length === 1
```

</details>

**依据 12 · 源码核查**：[01_content/src/client/SandboxedFrame.tsx:22-56](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/SandboxedFrame.tsx#L22-L56)

隔离预览，关闭时以 keepalive 发起尽力撤销。

<details>
<summary>查看原文（35行）</summary>

```text
/** Untrusted project pages never share the host's document origin or storage. */
export function SandboxedFrame(props: { url: string; title?: string; reloadKey: number }) {
  const [src, setSrc] = useState('about:blank')
  const [error, setError] = useState('')
  useEffect(() => {
    let alive = true
    let token: string | undefined
    const revoke = (value: string) => { void fetch('/api/worktable/preview', {
      method: 'POST', headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ revoke: value }), keepalive: true,
    }).catch(() => {}) }
    setSrc('about:blank')
    setError('')
    void (async () => {
      if (!props.url || props.url === 'about:blank') return
      const target = previewTarget(props.url, location.href)
      if ('url' in target) { if (alive) setSrc(target.url!); return }
      const response = await fetch('/api/worktable/preview', {
        method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ root: target.root }),
      })
      if (!response.ok) throw new Error('Preview HTTP ' + response.status)
      const grant = await response.json()
      if (typeof grant.token !== 'string' || !/^[\w-]{32}$/.test(grant.token) || grant.base !== '/api/worktable/preview-static/' + grant.token + '/') throw new Error('Invalid preview grant')
      token = grant.token
      if (!alive) { revoke(token!); token = undefined; return }
      setSrc(hostPreviewUrl(grant.base + target.relative + target.suffix))
    })().catch(err => {
      if (token) { revoke(token); token = undefined }
      if (alive) setError(String(err))
    })
    return () => { alive = false; if (token) revoke(token) }
  }, [props.url, props.reloadKey])
  if (error) return <div className="dsh-wt_paneWip"><span className="dsh-wt_paneWipText">{error}</span></div>
  return <iframe key={props.reloadKey} className="dsh-wt_paneFrame" src={src}
    data-source-url={props.url} title={props.title ?? ''} sandbox={SANDBOX} referrerPolicy="no-referrer" />
```

</details>

#### 缺口

- 不同端侧兼容、终端撤权和并发资源无独立运行记录
  **影响**：不能据源码保证真实宿主隔离和回收
  **进一步探讨**：用隔离 profile 的 Windows 桌面或声明版本检查卸载和新连接拒绝

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得试用，怎样区分归属正确与产物可验收？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

两个并行低风险项目最容易发现这个组合的价值。先准备两个隔离目录和会话，检查首次控制室绑定和文件夹跟随，再让每个会话生成可辨认的输出样例。手动查看文件、预览页内容与运行状态。遇到错挂或正在编辑的路径失配，就停止共享目录的操作并退回宿主会话与独立窗口。退出时先关闭相关 HTML 预览标签和每个 PTY，核对真实进程、文件与会话；如果仅切换项目，旧窗可能保活。布局和项目、绑定基于同浏览器来源的 localStorage；媒体原始 Blob 另写 IndexedDB，文件窗写的是真实项目文件。禁用界面不能当作删除持久数据或撤销已经写入文件。需要能回到原配置时，先留存项目文件与必要浏览器数据副本，核对挂载撤销是否落盘。首次需要配置与备份；持续存在网页、终端、模型运行以及人工判断开销，状态镜像自身不触发模型并不意味着工作流全部免费；失败时还需核对现场终端、文件和挂载状态。

可检验的未来方向是在产物挂载时展示写入时的内容摘要与会话归属，将 UI 的“运行结束”与人工验收明确关联。当前 manifest 过滤对归属已经有作用，附加摘要要避免误将随后合法编辑视作失效。可用两个独立任务模拟同名产物先后覆盖，与现有体验对照统计误认结果次数；若用户现有核对已能同等发现，新增交互不值得。

#### 证据与依据

**依据 1 · 源码核查**：[01_content/src/client/index.tsx:1959-1989](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/index.tsx#L1959-L1989)

归属与读取检查为验证增量提供参照。

<details>
<summary>查看原文（31行）</summary>

```text
  /** 只处理当前有效绑定。await 后与实际替换前重新查归属，窗口编号非法时不退到窗口1。 */
  const applyWidgetManifest = useCallback(async (binding: WidgetBinding, rawManifest: string | null, force = false): Promise<void> => {
    let current = widgetProjectOf(binding.projectId)
    if (!mountedRef.current || !widgetRegistry.isCurrent(binding, current.spec, current.folder)) return
    const readSeq = (widgetReadSeqRef.current[binding.bindingId] ?? 0) + 1
    widgetReadSeqRef.current[binding.bindingId] = readSeq
    try {
      let raw = rawManifest
      if (raw == null) {
        const r = await fetch('/api/worktable/file?path=' + encodeURIComponent(widgetManifestPath(binding)), { cache: 'no-store' })
        if (!r.ok) return
        raw = (await r.text()).trim()
      }
      current = widgetProjectOf(binding.projectId)
      if (!mountedRef.current || !raw || widgetReadSeqRef.current[binding.bindingId] !== readSeq) return
      const resolved = widgetRegistry.resolve(binding, raw, current.spec, current.folder)
      if (!resolved || (!force && mountedWidgetRef.current[binding.bindingId] === raw)) return
      const content = buildMountContent(binding.folder, resolved.item)
      if (!content) return
      const open = splitStore.active && splitStore.spec?.id === binding.projectId
      if (open) {
        // 新标签 id 使同名 HTML 在下一次完成后重新加载；不会用 raw 指纹挡住追改。
        splitStore.lockPane(resolved.target.row, resolved.target.index, content)
        recordMountedWidget(binding.bindingId, raw)
        delete pendingMountRef.current[binding.bindingId]
        persistPendingWidgets()
      } else {
        pendingMountRef.current[binding.bindingId] = { binding }
        persistPendingWidgets()
      }
    } catch { /* 没有可验证的结果，不挂载旧目录的其他文件。 */ }
```

</details>

**依据 2 · 作者声明**：[README.md:36-53](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/README.md#L36-L53)

控制室的状态提示和项目本地存储是任务组织线索。

<details>
<summary>查看原文（18行）</summary>

```text
### 🖥️ Control room (built-in default project)

- A pinned, undeletable first project — bind one management conversation on first open
- A configurable card grid mirrors visible projects: working / needs you / run ended, with available runtime and the latest readable assistant reply. Run ended does not indicate task success.
- Event-driven host snapshot mirroring; status monitoring does not call a model
- Glassmorphism cards, dark / light / system theme, neon status glows and a rotating comet on busy cards

---

## At a glance

| | |
|---|------|
| 🧩 Plugin type | Cordis plugin — host routes + web client, pure additive (no official plugin replaced) |
| 🪟 Workspace engine | Self-built split engine rendered into the host shell overlay seat |
| 💬 Chat pane | Reuses the host conversation; navigation uses the host's new or legacy session API |
| 📡 Status data | Mirror of the host session runtime snapshots (subscription-driven) |
| 💾 State | Projects/layouts/bindings in localStorage; media in IndexedDB; file panes access configured project directories |
```

</details>

**依据 3 · 源码核查**：[01_content/src/client/split.tsx:2714-2742](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/split.tsx#L2714-L2742)

用户需要自行选择创建、共享和文件夹，错误由 UI 反馈。

<details>
<summary>查看原文（29行）</summary>

```text
      const proj = projects.find((p) => p.id === projectId)
      const pname = proj?.name ?? projectId
      if (mode === 'new') {
        let group: any = { kind: 'none' }
        if (groupMode === 'existing' && groupId) group = { kind: 'existing', workspaceId: groupId }
        else if (groupMode === 'new') {
          const p = newGroupPath.trim()
          if (!p) { setFail(T('custom.errFolderEmpty')); return }
          if (!isAbs(p)) { setFail(T('custom.errFolderRelative')); return }
          group = { kind: 'new', path: p }
        }
        const sid = await custom.submit(projectId, pname, text, group, paneTitle)
        setBindNote((custom.autoBind?.(sid) ?? 'none') as any)
      } else {
        if (!sessionId) return
        const others = othersOf(sessionId)
        await custom.sendToSession(sessionId, projectId, pname, text, paneTitle)
        // 对话已属于其他项目：只发送，不自动绑定，避免两个项目共用一个对话
        if (others.length > 0 && !mineOf(sessionId)) { setSharedWith(others.join('、')); setBindNote('shared') }
        else setBindNote((custom.autoBind?.(sessionId) ?? 'none') as any)
      }
      setDone(true)
    } catch (e: any) {
      const raw = typeof e?.message === 'string' ? e.message : String(e)
      if (raw === 'wt:folderEmpty') setFail(T('custom.errFolderEmpty'))
      else if (raw === 'wt:folderRelative') setFail(T('custom.errFolderRelative'))
      else if (raw === 'wt:parentMissing') setFail(T('custom.errParentMissing'))
      else if (raw.startsWith('wt:folderCreate:')) setFail(T('custom.errFolderCreate', { msg: raw.slice('wt:folderCreate:'.length) }))
      else setFail(T('custom.fail') + '：' + raw)
```

</details>

**依据 4 · 源码核查**：[01_content/src/client/index.tsx:1390-1406](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/index.tsx#L1390-L1406)

项目、布局保存到当前浏览器存储。

<details>
<summary>查看原文（17行）</summary>

```text
  }, [])
  const floatRef = useRef<FloatRect | null>(null)

  const persistView = (patch: Partial<ViewState>) => {
    setView((prev) => {
      const next = { ...prev, ...patch }
      try { localStorage.setItem(PERSIST_KEY, JSON.stringify({ ...next, sortMigratedV2: true })) } catch {}
      return next
    })
  }

  const persistProjects = (patch: Partial<ProjectsState> | ((prev: ProjectsState) => ProjectsState)) => {
    setProjects((prev) => {
      const next = typeof patch === 'function' ? patch(prev) : { ...prev, ...patch }
      try { localStorage.setItem(PROJECTS_KEY, JSON.stringify(next)) } catch {}
      return next
    })
```

</details>

**依据 5 · 源码核查**：[01_content/src/client/split.tsx:1682-1693](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/split.tsx#L1682-L1693)

照片或视频 Blob 持久保存于独立的 IndexedDB。

<details>
<summary>查看原文（12行）</summary>

```text
  /** 新增媒体（照片/视频）：原始 Blob 存 IndexedDB（零压缩），显示用对象 URL；自动设为当前 */
  const onFilePhoto = async (file: Blob) => {
    let id = ''
    let url = ''
    let kind: 'photo' | 'video' = file.type && file.type.indexOf('video/') === 0 ? 'video' : 'photo'
    const rec = await (splitEnv?.console?.addPhoto?.(file) ?? Promise.resolve(null)).catch(() => null)
    if (rec) { id = rec.id; url = rec.url; kind = rec.kind } else {
      url = URL.createObjectURL(file)
    }
    photoUrlRef.current = url
    setPhotoIdLocal(id)
    if (id) setPhotoList((prev) => [{ id, kind, url }, ...prev])
```

</details>

**依据 6 · 源码核查**：[01_content/src/client/split.tsx:2465-2472](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/split.tsx#L2465-L2472)

终端窗卸载关闭插件客户端连接。

```text
    ro.observe(el)
    return () => {
      disposed = true
      ro.disconnect()
      try { ws?.close() } catch {}
      try { term.dispose() } catch {}
    }
  }, [])
```

**依据 7 · 作者声明**：[01_content/src/client/changelog.ts:49-55](https://github.com/Aisland-SJL/dsh-worktable/blob/0f8cd2d5a1a4f67e9607883108e6d881a25367de/01_content/src/client/changelog.ts#L49-L55)

作者说明项目保活与临时授权边界。

```text
【项目网页隔离】浏览器、动画及自定义 HTML 窗格不再拥有 DSH 主界面的同源权限。本地 HTML 通过临时只读地址加载该目录内的资源；地址不写入项目存档，关闭网页标签、刷新替换或卸载会撤销。切换项目仍保留原有最多 6 个项目保活，不等于立即撤销。网页仍能联网，不应给不可信页面挂载含敏感文件的目录。

【隔离带来的影响】部分网页的浏览器存储、Cookie 登录、嵌套页面、WebGL 贴图及标注自动取字可能受限，旧网页可能需要项目侧适配。工作台不自动改写项目网页，也不通过取消隔离恢复这些能力。窗口级标注仍可用，必要时补截图。工作台自己的项目、布局与媒体不清空、不迁移。

【分栏与侧栏】修复小数尺寸经浏览器规范化后误判、反复重排，以及会话根更换后仍观察旧元素的问题。展开和折叠侧栏共用一份弹窗层，控制室的新建入口及绑定、图标、删除弹窗不再因侧栏收起而缺失，避免重复渲染。

【预览读取】单资源上限 40 MiB，读取期间也执行限制；使用同一文件句柄并复核路径与文件身份，遇到文件替换、变化或挂载撤销则拒绝返回内容。它不是针对恶意本地进程的操作系统级文件沙箱。
```

#### 缺口

- 尚无相同任务使用原生会话与插件的对照
  **影响**：节时与重要项目的错挂改善幅度未知
  **进一步探讨**：记录两个无敏感信息的项目从建立、预览、退出到复核的时间和错挂次数

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
