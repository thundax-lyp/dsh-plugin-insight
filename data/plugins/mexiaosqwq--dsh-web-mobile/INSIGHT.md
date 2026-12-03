# dsh-web-mobile

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[80cbc1b](https://github.com/mexiaosqwq/dsh-web-mobile/tree/80cbc1bf062639d338e46f72a97cc0cc33a483f5)

<!-- BEGIN META -->
[![GitHub ★ 202](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=202&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mexiaosqwq/dsh-web-mobile) [![npm 30d 19,739](https://img.shields.io/static/v1?label=npm+30d&message=19%2C739&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-mobile) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-web-mobile)
<!-- END META -->

> **功能**：为 DeepSeek Harness Web 窄屏提供触屏抽屉、输入布局和文件交互适配，并调整宿主 JSON 响应。

> **亮点**：以触屏状态驱动抽屉和输入切换，预热使用宿主现有开关并在用户交互时让出。[Q01](#research-q01)

> **主要限制**：删除影响持久化会话。压缩在宿主级生效，需分别核查访问、失败恢复和系统开销。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 窄屏抽屉由什么状态驱动，预热如何影响首次打开？](#detail-section-11)
  - [Q02 · 移动注入对宿主版本、触屏输入和退出有何要求？](#detail-section-12)
  - [Q03 · 手机删除会话触发的后果如何核对？](#detail-section-13)
  - [Q04 · 宿主 JSON 压缩和手机体验应如何分别评估？](#detail-section-14)
  - [Q05 · 何种提示能降低删除部分失败后的误操作？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：手机竖屏使用 DSH Web，反复在对话、输入与文件之间切换的用户可在窄屏保留主要阅读区。[Q01](#research-q01)

使用宿主 Web 和原生侧栏。在仅需阅读时，旋屏或使用宿主已有布局是可行退路。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 触屏抽屉与输入 | 切换阅读、输入和文件 | 取决于手机断点、宿主插槽 |
| 异步响应压缩 | 响应协商压缩大 JSON | 影响宿主，多数小响应直通 |
| 会话操作 | 请求删除并提供阶段反馈 | 依赖当前持久化与主机路由 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与客户端槽 | 客户端必需 | 装载触屏入口 | 交互功能不齐 |
| 触屏环境与手机断点 | 抽屉适配必需 | 选择响应模式 | 预热跳过 |
| 宿主 webServer/sessionPersistence | 删除必需 | 注册路由和变更会话 | 没有路由或返回服务不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户在独立 profile 启用后用手机连接 | 会话与输入区可用 |
| 2 | 查文件、切换抽屉并返回输入 | 状态与焦点符合预期 |
| 3 | 另核对宿主压缩和删除路径 | 先检查隔离会话，不确定时停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未量化 | 核对宿主、浏览器和输入方式 | 设备组合待验 |
| 持续 | 响应压缩开销未知 | 更新后复核触控与宿主 | 需确认同屏插件 |
| 失败恢复 | 未量化 | 撤回适配或核对删除阶段 | 持久操作需备份 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 窄屏操作 | 局部抽屉状态及触控入口 | 响应速度改善 |
| 网络传输 | 依条件压缩大 JSON | 真实传输与开销比 |
| 删除处理 | 多阶段错误信息 | 完整访问和恢复 |

> **思考**：删除影响持久化会话。压缩在宿主级生效，需分别核查访问、失败恢复和系统开销。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：以触屏状态驱动抽屉和输入切换，预热使用宿主现有开关并在用户交互时让出。[Q01](#research-q01)

移动布局作用域与宿主挂载分别管理。局部标记通过筛选变化减少重复 DOM 操作；提前写头响应退原始路径。

<a id="detail-section-5"></a>

### 1.4 主要限制

删除影响持久化会话。压缩在宿主级生效，需分别核查访问、失败恢复和系统开销。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先把项目放到独立 profile，只检查抽屉、文件与输入。删除仅用可丢弃的测试会话，失败时对照日志阶段调整。若宿主响应有异常，先停用插件并核对。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码证明抽屉与宿主接线，未做实机、网络或权限验收。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/client/index.tsx、src/client/effects/drawer-open-marker.ts、src/client/effects/drawer-prewarm.ts、src/delete-session.ts、src/compress.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查当前固定浏览器与宿主关键路径，以最后完成研究和当前源码差异判断变化；未运行实际手机或宿主。
- 下一步：同设备拿同一会话对照原宿主与适配，覆盖抽屉中断、软键盘、文件入口、压缩以及删除恢复。

**分析版本**

- **仓库**：[mexiaosqwq/dsh-web-mobile](https://github.com/mexiaosqwq/dsh-web-mobile)
- **版本号**：3.3.6（[固定提交 80cbc1b](https://github.com/mexiaosqwq/dsh-web-mobile/tree/80cbc1bf062639d338e46f72a97cc0cc33a483f5)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在删除失败时展示阶段与已改变状态可能避免错误重试，待使用隔离会话对照此假设。[Q05](#research-q05)

同设备拿同一会话对照原宿主与适配，覆盖抽屉中断、软键盘、文件入口、压缩以及删除恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 27 | 4564 | — | — | 129921 |
| .js | source | 4 | 17411 | 12486 | 4939 | — |
| .mjs | source | 38 | 10489 | 7984 | 2048 | — |
| .tsx | source | 4 | 843 | 499 | 270 | — |
| .ts | source | 79 | 20737 | 11497 | 8307 | — |
| .ts | test | 81 | 16388 | 12133 | 3003 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/mexiaosqwq/dsh-web-mobile/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=17&color=737b86&logo=github)](https://github.com/mexiaosqwq/dsh-web-mobile/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)

暂未获取：近30天关闭。

统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：手机端用 DSH 阅读长会话并切换文件时，插件如何改变抽屉与输入体验，是否引入独立宿主操作边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 窄屏抽屉由什么状态驱动，预热如何影响首次打开？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在手机竖屏看输出、切会话或文件时，移动 Web 的收益是能快速切换抽屉而不用侧栏长期占用阅读宽度。浏览器 apply 接入抽屉作用域与手势。新的左抽屉观察器把宿主 frame 的折叠态用局部标记反映到 body，只有当前 frame 折叠属性变化才写，并避免重复设置。预热不是后台另建缓存，等待期间用户任何交互可止，由正常开关短暂打开、等待提交再关闭左侧，右侧监测实际面板标记。非手机、已开面板或有弹窗时跳过，右文件入口不可用也退出。旧源码基础上将复杂选择器判断集中到状态更新，首次挂载工作被提前；未测首屏代价和滑动延迟。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:188-246](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/client/index.tsx#L188-L246)

宿主 apply 实际接线到抽屉和手势。

<details>
<summary>查看原文（59行）</summary>

```text
  // Shared mobile infrastructure: frame marker ownership and the single
  // full-tree reconciler. Installed inside one effect so a plugin reload in
  // the same JS environment tears the whole reconciler down and rebuilds it.
  ctx.effect(() => {
    const stops = [
      installFrameController(),
      installReconciler(ctx),
      registerReconcileTasks(ctx, panelExit),
      // Last: stop the tasks before releasing the exit instance they drive.
      () => panelExit.dispose(),
    ]
    return () => {
      for (const stop of stops) stop()
    }
  }, 'dsh-web-mobile: reconciler infrastructure')

  // Right drawer push: the phone poses used to key on whole-tree relational
  // selectors over the host's right panel. This mirrors the same signal onto a
  // frame marker (see effects/right-drawer-marker.ts), so CSS matches a local
  // attribute instead of walking the conversation tree on every flip.
  installRightDrawerMarker(ctx)

  // Left drawer open state: mirror the frame's collapsed flag onto a direct
  // body attribute so the four z-band gates match in constant time instead of
  // walking the whole conversation tree via `body:has(...)` on every flip
  // (see effects/drawer-open-marker.ts).
  installDrawerOpenMarker(ctx)

  // Selection handle drag: while a conversation selection is live the header drops
  // out of the hit test, so the native extent stays local instead of snapping to the
  // flow's first item and revealing it (teleporting to the top of the session).
  installSelectionChromeYield(ctx)



  // Drawer close interactions: Escape and navigation taps inside the drawer.
  installOverlayInteractions(ctx)

  // Sidebar panel exit: re-tapping the already-selected panel row returns to
  // the conversation (the system-back route is a reconciler task; both call the
  // same action).
  installPanelRowExit(ctx, panelExit.exit)

  // Session deletion, injected into each session row's ⋯ menu (beside
  // rename / fork / archive) with a confirm dialog. Mobile-only.
  installSessionMenuDelete(ctx)

  // Sidebar swipe gestures: edge swipe-in opens the drawer, content swipe-out
  // closes it (release-classified, zero inline transforms — A 档). Since
  // 2026-09-13 the layer also owns the right-edge files gesture (leftward
  // opens the files panel via openFilesPanel, rightward closes whatever is
  // on top — the panel or the drawer); a leftward stroke never collapses
  // anything.
  installSidebarSwipe(ctx, openFilesPanel)

  // Idle prewarm: one invisible open→close per drawer during the first idle
  // window, so the first REAL open is warm instead of a ~1s main-thread mount.
  // Same host entry points as a real open (toggleSidebar / openFilesPanel).
  installDrawerPrewarm(ctx, openFilesPanel)
```

</details>

**依据 2 · 源码核查**：[src/client/effects/drawer-open-marker.ts:25-59](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/client/effects/drawer-open-marker.ts#L25-L59)

局部标记跟随当前 frame 并在卸载恢复。

<details>
<summary>查看原文（35行）</summary>

```text
export function installDrawerOpenMarker(ctx: ClientContext): void {
  installMobileEffect(ctx, 'dsh-web-mobile: drawer open marker', () => {
    const sync = (): void => {
      const frame = getFrame()
      if (frame === null) return
      const body = document.body
      if (body === undefined || body === null) return
      const open = !frame.hasAttribute(COLLAPSED)
      // Conditional writes: a same-value setAttribute still queues an attribute
      // record, which would re-enter this observer on every unrelated flip.
      if (open) {
        if (!body.hasAttribute(MARKER)) body.setAttribute(MARKER, '')
      } else if (body.hasAttribute(MARKER)) body.removeAttribute(MARKER)
    }
    const observer = new MutationObserver((records) => {
      for (const record of records) {
        // Only the current frame's collapsed flip matters. This also handles a
        // host frame replacement: stale records target the old node, and a
        // flip on the new node is a record against the re-resolved getFrame().
        if (record.target === getFrame()) {
          sync()
          return
        }
      }
    })
    observer.observe(document.documentElement, {
      attributes: true,
      attributeFilter: [COLLAPSED],
      subtree: true,
    })
    // Re-arm with an already-open drawer must not wait for the next flip.
    sync()
    return () => {
      observer.disconnect()
      document.body?.removeAttribute(MARKER)
```

</details>

**依据 3 · 源码核查**：[src/client/effects/drawer-prewarm.ts:109-126](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/client/effects/drawer-prewarm.ts#L109-L126)

用户交互退出与左抽屉两帧开关。

<details>
<summary>查看原文（18行）</summary>

```text
    for (const type of USER_EVENTS) {
      const handler = (): void => abandon()
      window.addEventListener(type, handler, { capture: true, passive: true })
      disposers.push(() => window.removeEventListener(type, handler, true))
    }

    /** Left: the same entry point a real open uses, then the same close. Two
     * frames between them — the host commits the open asynchronously, and closing
     * in the same task would cancel the very mount being paid for. */
    const prewarmLeft = (): void => {
      ctx.layout.toggleSidebar()
      requestAnimationFrame(() => {
        requestAnimationFrame(() => {
          if (done) return
          if (leftDrawerOpen()) ctx.layout.toggleSidebar()
          prewarmRight()
        })
      })
```

</details>

**依据 4 · 源码核查**：[src/client/effects/drawer-prewarm.ts:129-175](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/client/effects/drawer-prewarm.ts#L129-L175)

右文件面板等待路由和移动窗口条件，定时触发。

<details>
<summary>查看原文（47行）</summary>

```text
    /** Right: the dock is absent until asked for, so wait for its marker instead
     * of guessing a delay. An entry that never becomes usable (hero / empty
     * session phases may not render it) means skip — not an error. */
    const prewarmRight = (): void => {
      if (done || !filesToggle()) {
        done = true
        detach()
        uncloak()
        return
      }
      const settle = (): void => {
        mountTimer = undefined
        if (done) return
        if (rightDrawerOpen()) filesToggle()
        done = true
        detach()
        uncloak()
      }
      const observer = new MutationObserver(() => {
        if (!rightDrawerOpen()) return
        observer.disconnect()
        // Close on the next task: the open commit is what we wanted; closing
        // before it lands would unmount the tree we just mounted.
        mountTimer = window.setTimeout(settle, 0)
      })
      observer.observe(document.body, { childList: true, subtree: true, attributes: true, attributeFilter: ['data-sidebar-right-open'] })
      disposers.push(() => observer.disconnect())
      mountTimer = window.setTimeout(settle, MOUNT_WAIT_MS)
    }

    const run = (): void => {
      idleTimer = undefined
      if (done) return
      // Re-check the live conditions at the moment of truth, not at arm time: the
      // user may have opened a panel or a sheet during the idle wait.
      if (!window.matchMedia(PHONE_DRAWER_QUERY).matches || foreignModalOpen() || leftDrawerOpen() || rightDrawerOpen()) {
        done = true
        detach()
        uncloak()
        return
      }
      document.documentElement.dataset.mobileDrawerPrewarm = ''
      prewarmLeft()
    }

    idleTimer = window.setTimeout(run, IDLE_DELAY_MS)

```

</details>

#### 缺口

- 未测实际首次滑动和低端机热启动
  **影响**：不能确认减耗或稳定性增量
  **进一步探讨**：比较同手机同一会话首次和后续打开时间及预热前后的资源曲线。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 移动注入对宿主版本、触屏输入和退出有何要求？

**研究主题**：工程质量与复用、依赖、兼容与流程

#### 完整回答

当前版本通过 package manifest 暴露 Web 浏览器入口与宿主服务出口。实际在对话头操作和输入区插槽放开关和文件按钮；这些入口依赖加载器提供的 locale、layout、slots 和 session 等运行时。作者说明宿主旧于 0.2.2-rc.1 应留旧线，判断实际可用应核对运行的宿主、浏览器输入类型与配套 UI 服务。退出时局部标记观察器清理，宿主压缩作用域也单独回收。桌面端的视觉处理是否不变与服务端压缩是否启用是两件事。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-38](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/package.json#L24-L38)

声明宿主和 Web 客户端产物。

<details>
<summary>查看原文（15行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
  },
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:338-367](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/client/index.tsx#L338-L367)

注册对话头与输入区已实际接线。

<details>
<summary>查看原文（30行）</summary>

```text
  ctx.slots.inject('conversation.session.header.actions', () => ctx.slots.register({
    name: 'conversation.session.header.actions',
    id: 'mobile-nav-toggle',
    order: 10,
    locale: NS,
    inject: () => ({
      toggleSidebar: () => toggleDrawer(ctx),
    }),
  }, MobileNavToggle))

  // Session log download lives in the drawer brand row as an icon (issue #225):
  // the reconciler task in effects/drawer-session-log.ts injects it there, so
  // the drawer footer no longer carries a plugin row.

  // Composer file entry (0.1.6 host): the host deleted the paperclip attach
  // button, leaving the 「文件」row inside the "+" listbox as the only file
  // entry. Re-add a permanent one in the host's own conversation.input.left
  // seat (inside the tools lane, beside the plus button). It triggers the
  // host's hidden input[type=file] — the same fileInputRef.current.click()
  // the host's own command runs — so intake validation, upload and the
  // availability policy stay host-owned.
  ctx.slots.inject('conversation.input.left', () => ctx.slots.register({
    name: 'conversation.input.left',
    id: 'mobile-nav-file-upload',
    order: 10,
    locale: NS,
    inject: () => ({}),

  }, ComposerFileButton))
}
```

</details>

**依据 3 · 源码核查**：[src/client/effects/drawer-open-marker.ts:50-59](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/client/effects/drawer-open-marker.ts#L50-L59)

停止观察及移除标记。

<details>
<summary>查看原文（10行）</summary>

```text
    observer.observe(document.documentElement, {
      attributes: true,
      attributeFilter: [COLLAPSED],
      subtree: true,
    })
    // Re-arm with an already-open drawer must not wait for the next flip.
    sync()
    return () => {
      observer.disconnect()
      document.body?.removeAttribute(MARKER)
```

</details>

**依据 4 · 作者声明**：[README.md:59-82](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/README.md#L59-L82)

作者说明 Web 版本适用条件与移动输入行为。

<details>
<summary>查看原文（24行）</summary>

```text
- 点抽屉外空白关闭时，右侧不再闪一下变亮（#280，方案源头 #278 by @RedContritio）
- 装了 forge 时，输入框上方的工作树块独占一行，模式选择不再被挤窄
- 插件管理页页首恢复宿主手机排版，标题与说明不再被压成窄列
- 插件页显示插件自己的图标、中英文标题与一句话描述
- 兼容：只改手机与平板（<1024 触屏），桌面不变；宿主低于 0.2.2-rc.1 请留在 v3.2.3

### v3.3.1 (兼容 0.2.2 及以后)

- 抽屉账户菜单、面板返回：各去掉一次白付的 DOM 查询，界面行为不变
- 流式输出（跑命令/工具）时，移动端适配层按批复用判断，对主线程的占用更低
- 从左边缘右滑呼出抽屉不再中途弹回
- 在把插件依赖当启动门槛的宿主里，不再因 `react` 被误报缺失而禁用插件（React 仍由宿主模块加载器提供）
- 兼容：只改手机与平板（<1024 触屏），桌面不变；宿主低于 0.2.2-rc.1 请留在 v3.2.3

### v3.3.0 (兼容 0.2.2 及以后)

- 适配宿主 0.2.2：修掉整页白屏、顶栏开关被裁、文件键消失、页签叠字、文件面板标签条被顶栏盖住
- 回车键改为换行，发送改走发送键；外接键盘 Ctrl/⌘+回车仍是发送
- 只有手指点中输入框才会弹键盘，点别处收回；返回、切页签、开关面板都不再自己弹出来
- 手机档设置弹层回到官方全屏形态，「打开配置文件」隐藏
- 插件页顶部空白清掉，标题回到返回键下方，页首随页面一起滚动；插件二级页去掉多余的悬浮返回键
- 抽屉：账户菜单不再弹跳，账户行与齿轮按下有反馈；开抽屉时先收键盘、遮罩与抽屉同时出现
- 侧栏在窄屏启动时自动收起，浏览器打开不再被压成一条
- 兼容：只改手机与平板（<1024 触屏），桌面不变；宿主低于 0.2.2-rc.1 请留在 v3.2.3
```

</details>

#### 缺口

- 宿主、操作系统和软键盘组合未运行
  **影响**：触控输入细节不能按源码泛化
  **进一步探讨**：用相同任务检查键盘收起、焦点及文件入口。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 手机删除会话触发的后果如何核对？

**研究主题**：缺陷与关键质疑、功能与机制

#### 完整回答

浏览器入口触发宿主 POST；入口核对来源条件和输入，持久化服务缺失返回 503，防护条件自身不能证明宿主上游身份授权。持久操作包括找会话、处理活跃会话状态、搬移日志到本地回收路径、再解除工作区归属。搬移分阶段失败时核心记录是否已经改变，进程状态与磁盘状态可能不同。用户看到失败应核对错误阶段及原会话目录状态，不假定仍可继续对话。回收路径的清理逻辑存在，不能把软删除视为无限保留或已经证实可恢复。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:129-168](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/index.ts#L129-L168)

路由检查与缺服务结果。

<details>
<summary>查看原文（40行）</summary>

```text
  ctx.inject(['webServer'], (webCtx) => {
    webCtx.effect(() => webCtx.webServer.register({
      kind: 'exact',
      path: '/api/mobile-nav.session.delete',
      handler: async (req, res) => {
        if (req.method !== 'POST') {
          respond(res, 405, { error: { code: 'method-not-allowed', message: 'POST required' } })
          return
        }
        if (!sameOrigin(req)) {
          respond(res, 403, { error: { code: 'cross-origin', message: 'cross-origin request rejected: Origin host does not match the request host' } })
          return
        }
        let body: DeleteSessionBody
        try {
          body = JSON.parse(await readBody(req)) as DeleteSessionBody
        } catch (error) {
          if (error instanceof PayloadTooLargeError) {
            respond(res, 413, { error: { code: 'payload-too-large', message: `request body exceeds the ${MAX_BODY_BYTES}-byte limit` } })
            return
          }
          respond(res, 400, {
            error: { code: 'invalid-body', message: 'expected a JSON body of the form { "sessionId": string }' },
          })
          return
        }
        const { sessionId } = body
        if (typeof sessionId !== 'string' || sessionId === '') {
          respond(res, 400, {
            error: { code: 'invalid-session-id', message: 'sessionId must be a non-empty string' },
          })
          return
        }

        const persistence = ctx.get('sessionPersistence')
        if (persistence === undefined) {
          respond(res, 503, {
            error: { code: 'persistence-unavailable', message: 'session persistence is not configured' },
          })
          return
```

</details>

**依据 2 · 源码核查**：[src/delete-session.ts:250-279](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/delete-session.ts#L250-L279)

逐个 payload 重命名，出错时尝试回滚。

<details>
<summary>查看原文（30行）</summary>

```text
    entries = await readdir(dir, { withFileTypes: true })
  } catch (error) {
    throw new TrashMoveError('rename-payloads', error)
  }
  const renamed: { from: string; to: string }[] = []
  for (const entry of entries) {
    if (!entry.isFile() || !PAYLOAD_NAME.test(entry.name)) continue
    const to = `${entry.name}.trash`
    try {
      await trashRename(join(dir, entry.name), join(dir, to))
    } catch (error) {
      // C10：失败即按**逆序**回滚此前已改名的 payload（最晚改名的先还原），
      // 然后据实报告：全部还原 ⇒ rolled-back（此时"untouched"才是真话）；
      // 有还原失败的 ⇒ partial + 精确残留映射（绝不再对外说 untouched）。
      const residual: { from: string; to: string }[] = []
      for (const done of [...renamed].reverse()) {
        try {
          await trashRename(join(dir, done.to), join(dir, done.from))
        } catch {
          residual.unshift(done)
        }
      }
      throw new TrashMoveError('rename-payloads', error, {
        renamed: [...renamed],
        failedTarget: entry.name,
        recovery: residual.length === 0 ? 'rolled-back' : 'partial',
        residual,
      })
    }
    renamed.push({ from: entry.name, to })
```

</details>

**依据 3 · 源码核查**：[src/delete-session.ts:286-318](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/delete-session.ts#L286-L318)

搬移、清单和清理边界。

<details>
<summary>查看原文（33行）</summary>

```text
    await mkdir(trashRoot, { recursive: true })
    await rename(dir, trashDir)
  } catch (error) {
    // C10：stash 失败时不回滚（既定判据：会话已隐藏），但必须带上**精确已改名清单**
    // 与恢复状态，供对外文案给出可执行的恢复指引。
    throw new TrashMoveError('stash', error, {
      renamed: [...renamed],
      failedTarget: dir,
      recovery: renamed.length === 0 ? 'not-needed' : 'partial',
    })
  }
  // 3. Best-effort manifest: the entry is already invisible to the host, so a
  //    failed manifest only degrades the restore info. Never fails the move.
  try {
    const manifest = { id: sessionId, cwd, deletedAt: new Date().toISOString(), files: renamed }
    await writeFile(join(trashDir, 'manifest.json'), `${JSON.stringify(manifest, null, 2)}\n`)
  } catch {
    // restore info degrades to the deterministic from→to rule
  }
  // 4. Best-effort purge of stale trash entries (synchronous, no timers).
  await purgeStaleTrash(trashRoot)
}

/** Remove trash entries older than TRASH_TTL_MS; every failure is swallowed. */
async function purgeStaleTrash(trashRoot: string): Promise<void> {
  try {
    const cutoff = Date.now() - TRASH_TTL_MS
    for (const name of await readdir(trashRoot)) {
      try {
        const stats = await stat(join(trashRoot, name))
        if (stats.mtimeMs < cutoff) await rm(join(trashRoot, name), { recursive: true, force: true })
      } catch {
        // skip an entry that vanished or cannot be stat-ed
```

</details>

**依据 4 · 源码核查**：[src/delete-session.ts:459-489](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/delete-session.ts#L459-L489)

处理转移失败时记录活跃会话和阶段。

<details>
<summary>查看原文（31行）</summary>

```text
    await moveToTrash(resolvedRoot, dir, snapshot.cwd, sessionId, deps.trashRename)
  } catch (error) {
    // The trash move failed; report the observable state per stage. A live
    // session was already stopped, flushed and unregistered above, so settle
    // the workspace accounting now (best effort — the cleanup-failed response
    // must not be overridden) and report the distinct outcome instead of
    // implying the session is still intact.
    const stage = error instanceof TrashMoveError ? error.stage : 'stash'
    const trash = error instanceof TrashMoveError
      ? error
      : new TrashMoveError(stage, error)
    if (live !== undefined) {
      try {
        await detachFromWorkspaces(deps, sessionId)
      } catch {
        // The stale workspace id stays until the host reconciles it.
      }
      return {
        status: 500,
        ok: false,
        deletedLiveSession: true,
        error: {
          code: 'cleanup-failed',
          stage: trash.stage,
          failedTarget: trash.failedTarget,
          renamed: trash.renamed,
          recovery: trash.recovery,
          residual: trash.residual,
          message: stage === 'rename-payloads'
            ? (trash.recovery !== 'partial'
              ? `session '${sessionId}' was stopped and unregistered, but its log directory could not be moved to the trash and remains untouched in place: ${errorMessage(error)} (stage=rename-payloads target=${trash.failedTarget ?? 'unknown'}; renamed=${describeRenamed(trash.renamed)}${trash.recovery === 'rolled-back' ? ' (all previously renamed payloads were rolled back, so the directory is exactly as before)' : ''}); the session will not resume — retry the delete to clean up the leftover files`
```

</details>

#### 缺口

- 上游认证与宿主真实删除尚未校验
  **影响**：不宜在重要会话上直接使用
  **进一步探讨**：仅用隔离测试会话核对确认、刷新、错误和恢复。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 宿主 JSON 压缩和手机体验应如何分别评估？

**研究主题**：效果与总成本、采用判断、缺陷与关键质疑

#### 完整回答

宿主 apply 即通过 effect 挂载响应压缩，不受设备状态门槛。实现只考虑 JSON 且未有 Content-Encoding 的数据形态，依据协商选 gzip 或 Brotli。小响应走原始处理，提前发头时不再另写压缩头；大响应缓存后异步压缩，下载可减少字节但服务端承担缓存和压缩开销。未测网络传输与内存占用，首次安装负担还包括版本核对与多插件 UI 兼容。先只在独立 profile 中比较输入、抽屉和不破坏的菜单操作，服务端压缩与删除功能二次评估。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:119-123](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/index.ts#L119-L123)

网络响应改动在宿主 apply。

```text
export function apply(ctx: HostContext): void {
  // Transparent gzip/brotli for large JSON responses (long-session history
  // is megabytes on a phone). Patches http.ServerResponse.prototype; the
  // disposer restores it on plugin unload/reload.
  ctx.effect(() => installResponseCompression(), 'dsh-web-mobile: response compression')
```

**依据 2 · 源码核查**：[src/compress.ts:100-127](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/compress.ts#L100-L127)

协商和适用内容类型。

<details>
<summary>查看原文（28行）</summary>

```text
export function pickEncoding(res: ServerResponse): 'br' | 'gzip' | null {
  const accepted = (res.req as IncomingMessage | undefined)?.headers['accept-encoding'] ?? ''
  const quality = parseAcceptedEncodings(accepted)
  const wildcard = quality.get('*') ?? 0
  const br = quality.get('br') ?? wildcard
  const gzip = quality.get('gzip') ?? wildcard
  if (br > 0 && br >= gzip) return 'br'
  return gzip > 0 ? 'gzip' : null
}

/**
 * Find a header value regardless of the caller's key casing. The patch sees
 * the RAW writeHead argument (before Node lowercases), and HTTP header names
 * are case-insensitive — a caller may pass `Content-Type` or `content-type`.
 * (Case-insensitivity fix ported from community fork wzxmt-zhc/dsh-web-mobile.)
 */
export function headerValue(headers: Record<string, string | number | string[]>, name: string): string | undefined {
  for (const key of Object.keys(headers)) {
    if (key.toLowerCase() === name) return String(headers[key])
  }
  return undefined
}

/** Whether a response warrants deferred (potentially compressed) handling. */
export function isDeferrable(headers: Record<string, string | number | string[]>): boolean {
  if (headerValue(headers, 'content-encoding') !== undefined) return false
  const contentType = headerValue(headers, 'content-type') ?? ''
  return contentType.includes('json')
```

</details>

**依据 3 · 源码核查**：[src/compress.ts:297-341](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/compress.ts#L297-L341)

原响应回退、异步压缩与恢复方法。

<details>
<summary>查看原文（45行）</summary>

```text
    // may have sent the headers first: `flushHeaders()`, a `write()` issued
    // before `writeHead()`, or any other path Node treats as an implicit
    // header write. Replaying the stored writeHead() then throws
    // ERR_HTTP_HEADERS_SENT synchronously out of end(), which terminates the
    // process when the caller has no try/catch. Abandon the deferral instead:
    // hand the buffered body to the native path verbatim (uncompressed, no
    // header replay) so the response still completes and no bytes are lost.
    if (this.headersSent) {
      const ended = body.byteLength === 0
        ? origEnd.apply(this, callbacks as never) as ServerResponse
        : origEnd.apply(this, [body, ...callbacks] as never) as ServerResponse
      fireWriteCallbacks(pending)
      return ended
    }

    // Small or empty JSON: replay the ORIGINAL header write and body verbatim
    // (no Content-Encoding, original Content-Length intact).
    if (body.byteLength < MIN_JSON_BYTES) {
      writeHeadWith(this, origWriteHead, pending, pending.headers)
      const ended = body.byteLength === 0
        ? origEnd.apply(this, callbacks as never) as ServerResponse
        : origEnd.apply(this, [body, ...callbacks] as never) as ServerResponse
      fireWriteCallbacks(pending)
      return ended
    }

    // Large JSON: compress ASYNCHRONOUSLY and finish the reply from the zlib
    // callback. See the module doc: keeping zlib on the event loop here used to
    // stall every other in-flight request on a phone-sized host (first-run
    // notice at 「正在保存…」). end() must therefore return before any byte of
    // this response is written — headers, body and the buffered write()
    // callbacks all land in finishDeferred().
    finishDeferred(this, pending, body, callbacks, origWriteHead, origWrite, origEnd)
    return this
  }

  proto.writeHead = patchedWriteHead
  proto.write = patchedWrite
  proto.end = patchedEnd

  return () => {
    if (proto.writeHead === patchedWriteHead) proto.writeHead = origWriteHead
    if (proto.write === patchedWrite) proto.write = origWrite
    if (proto.end === patchedEnd) proto.end = origEnd
  }
```

</details>

#### 缺口

- 缺少实际网络大小和运行耗时
  **影响**：无从判断收益与宿主开销平衡
  **进一步探讨**：按同一长会话比较有无启用的首包、整体耗时、内存和响应正确性。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何种提示能降低删除部分失败后的误操作？

**研究主题**：新假设与验证

#### 完整回答

可将当前阶段、会话是否停止、日志是否仍在源位置和处理建议一同展示，防止用户把任何失败都理解成状态完全没变。当前服务端提供部分阶段信息，移动 UI 用户需要快速核对单个动作。用已停活跃会话但搬移失败、搬移成功但归属失败、无改动失败三种测试样例比较误重试和恢复耗时。若用户能用现有错误等量恢复、提示造成误判或增加等待，则不加步骤。

#### 证据与依据

**依据 1 · 源码核查**：[src/delete-session.ts:459-489](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/delete-session.ts#L459-L489)

现有后端区分停会话与搬移失败阶段。

<details>
<summary>查看原文（31行）</summary>

```text
    await moveToTrash(resolvedRoot, dir, snapshot.cwd, sessionId, deps.trashRename)
  } catch (error) {
    // The trash move failed; report the observable state per stage. A live
    // session was already stopped, flushed and unregistered above, so settle
    // the workspace accounting now (best effort — the cleanup-failed response
    // must not be overridden) and report the distinct outcome instead of
    // implying the session is still intact.
    const stage = error instanceof TrashMoveError ? error.stage : 'stash'
    const trash = error instanceof TrashMoveError
      ? error
      : new TrashMoveError(stage, error)
    if (live !== undefined) {
      try {
        await detachFromWorkspaces(deps, sessionId)
      } catch {
        // The stale workspace id stays until the host reconciles it.
      }
      return {
        status: 500,
        ok: false,
        deletedLiveSession: true,
        error: {
          code: 'cleanup-failed',
          stage: trash.stage,
          failedTarget: trash.failedTarget,
          renamed: trash.renamed,
          recovery: trash.recovery,
          residual: trash.residual,
          message: stage === 'rename-payloads'
            ? (trash.recovery !== 'partial'
              ? `session '${sessionId}' was stopped and unregistered, but its log directory could not be moved to the trash and remains untouched in place: ${errorMessage(error)} (stage=rename-payloads target=${trash.failedTarget ?? 'unknown'}; renamed=${describeRenamed(trash.renamed)}${trash.recovery === 'rolled-back' ? ' (all previously renamed payloads were rolled back, so the directory is exactly as before)' : ''}); the session will not resume — retry the delete to clean up the leftover files`
```

</details>

**依据 2 · 源码核查**：[src/delete-session.ts:515-529](https://github.com/mexiaosqwq/dsh-web-mobile/blob/80cbc1bf062639d338e46f72a97cc0cc33a483f5/src/delete-session.ts#L515-L529)

归属清理作为独立后续步骤。

<details>
<summary>查看原文（15行）</summary>

```text
  // account (idempotent; unknown ids resolve without writing). The session
  // directory is already in the trash, so
  // a failing store must never fail an already-finished deletion — the caller
  // reports success and the host reconciles the stale id (same isolation as
  // the cleanup-failed branch above).
  try {
    await detachFromWorkspaces(deps, sessionId)
  } catch {
    // Best effort: the deletion itself already succeeded.
  }
  return { status: 200, ok: true, deleted: sessionId }
}

/** C10：对外只暴露这一层 —— 任何未预期异常都收敛为结构化 500，绝不裸抛给调用方。 */
export async function deleteSession(deps: DeleteSessionDeps, sessionId: string): Promise<DeleteSessionResult> {
```

</details>

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
