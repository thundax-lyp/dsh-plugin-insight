# DSH Theme Plugin

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[de545f9](https://github.com/nevertoday/dsh-theme-plugin/tree/de545f9d305dacc64de172b9fd13ae28d87a7409)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/nevertoday/dsh-theme-plugin) [![npm 30d 835](https://img.shields.io/static/v1?label=npm+30d&message=835&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-theme-plugin) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-theme-plugin)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供以中国传统色为锚的亮暗主题，可从 Web 设置或深链切换。

> **亮点**：将传统锚色、亮暗成组令牌和设置接入同一宿主，注册和直接绘制复用相同修补结果，见 [Q01](#research-q01)、[Q03](#research-q03)。

> **主要限制**：主题直接写入宿主 DOM 并依赖 theme API，可能与重绘或别的主题插件相互影响。静态 token 检查不能覆盖实际页面，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 一个想换阅读主题的 DSH 用户能得到什么？](#detail-section-11)
  - [Q02 · 重载、设置同步和主动恢复分别如何影响显示？](#detail-section-12)
  - [Q03 · 修补令牌和对比度检查能证明哪些视觉结果？](#detail-section-13)
  - [Q04 · 适合怎样试用，如何判断重绘策略的代价？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向长期在 DSH Web 阅读、想在内置亮暗选项之外使用传统色的人。

宿主自带亮暗和系统跟随，通常不需要另加浏览器存储和直写令牌。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 亮暗主题 | 改变宿主界面令牌 | 依赖 Web theme 服务 | 
 | 选择与记忆 | 即时选择并恢复同浏览器偏好 | localStorage 不同步到别设备 | 
 | 宿主回退 | 切回内置或卸载 | 需确认当前宿主重绘 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH Web、theme、settings 与 locale | 是 | 提供主题和设置入口 | 可能没有注册或界面 | 
 | localStorage | 偏好跨重载需要 | 保存该浏览器选择 | 仍能尝试选色，重载可能忘记 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 打开设置 | 用户选择可识别主题 | 宿主区域显出预期色 | 
 | 复核 | 刷新和改内置设置 | 确认优先级和令牌 | 
 | 退出 | 改回内置或卸载 | 检查实际背景及偏好 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 已核实包和宿主 | 查看两套主题 | 安装用时未知 | 
 | 持久 | 本地偏好、浏览器绘制 | 升级后核对 | 绘制开销未测 | 
 | 失败 | 可能需清理浏览器偏好 | 确认撤销状态 | 与其他主题同时运行未验证 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 传统色亮暗选择 | 注册宿主令牌与切换入口 | 用户可读性收益 | 
 | 对比度约束 | 固定源码有列出的组合检查 | 真实页面覆盖 |

> **思考**：主题直接写入宿主 DOM 并依赖 theme API，可能与重绘或别的主题插件相互影响。静态 token 检查不能覆盖实际页面，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将传统锚色、亮暗成组令牌和设置接入同一宿主，注册和直接绘制复用相同修补结果，见 [Q01](#research-q01)、[Q03](#research-q03)。

将选择机制、绘制和对比度检查分开，且注册与绘制共用修补值。直接 DOM 保持需要跟目标宿主版本验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

主题直接写入宿主 DOM 并依赖 theme API，可能与重绘或别的主题插件相互影响。静态 token 检查不能覆盖实际页面，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先用一个临时 Web profile 检查选择、改设置和复位；内置主题不能恢复时卸载再核对真实页面，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持客户端注册、选择、重绘和退出，实际宿主及全页可访问性未验证。

- 已检查：作者 README、包清单、源码路径 README.zh-CN.md、cordis.patch.yml、scripts/check-contrast.mjs、src/client/index.ts、src/client/selector.ts、src/index.ts、src/repairs.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定客户端注册、选择、令牌修补及测试脚本，未安装或运行。
- 下一步：固定主题、页面和宿主版本核对重载、深链、内置切换以及可见文本与背景对比。

**分析版本**

- **仓库**：[nevertoday/dsh-theme-plugin](https://github.com/nevertoday/dsh-theme-plugin)
- **版本号**：0.3.3（[固定提交 de545f9](https://github.com/nevertoday/dsh-theme-plugin/tree/de545f9d305dacc64de172b9fd13ae28d87a7409)）
- **版本日期**：2026-09-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

如果宿主提供正式的持久主题选择和清退句柄，可验证减少直接绘制和覆盖竞态是否降低失败成本，见 [Q04](#research-q04)。

固定主题、页面和宿主版本核对重载、深链、内置切换以及可见文本与背景对比。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 490 | — | — | 6899 |
| .js | source | 3 | 27295 | 27189 | 143 | — |
| .mjs | source | 6 | 2392 | 1697 | 642 | — |
| .ts | source | 9 | 1115 | 677 | 372 | — |
| .tsx | source | 1 | 443 | 350 | 86 | — |
| .ts | test | 10 | 1145 | 888 | 121 | — |
| .ts | example | 1 | 7 | 5 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/nevertoday/dsh-theme-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/nevertoday/dsh-theme-plugin/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/nevertoday/dsh-theme-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：传统色主题如何在宿主实际显示、记忆和让位，什么条件影响长期可读性？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一个想换阅读主题的 DSH 用户能得到什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

面向在同一 DSH Web 界面长期阅读、想用传统色改变外观的人。作者用若干锚色生成亮暗变体，客户端对主题数据应用修补，注册主题 ID、色系和 token，再挂独立设置面板。主入口为空并不妨碍客户端生效；真正依赖 theme、slots、locale。与内置亮暗切换相比，增量是同宿主组件下可选颜色、语法色和预览。若宿主主题服务缺失，入口记日志后返回，不会完成主题注册。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh-CN.md:1-4](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/README.zh-CN.md#L1-L4)

作者给出的传统锚色和主题声明。

```text
# dsh-theme-plugin

以中国传统色为锚色的 **DeepSeek Harness 主题包**。49 个锚色 × 亮/暗 = **98 套主题**，每套写满完整的令牌词表（98 个：89 个 `--dsw-*` + 9 个 `--shiki-token-*` 语法槽），3136 条对比度断言逐条通过 WCAG AA。其中 12 个锚色标为精选。

```

**依据 2 · 源码核查**：[src/client/index.ts:33-41](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L33-L41)

缺主题服务直接退出。

```text
export function apply(ctx: ClientContext): void {
  // Defensive: inject ['theme'] should guarantee the service, but if the
  // plugin is ever composed without ui-theme, degrade to a logged no-op
  // instead of throwing during boot.
  const theme = (ctx as { theme?: { register?: unknown } }).theme
  if (!theme || typeof theme.register !== 'function') {
    warn('ctx.theme unavailable — no themes registered')
    return
  }
```

**依据 3 · 源码核查**：[src/client/index.ts:54-78](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L54-L78)

共享修补后 token 并逐项注册。

<details>
<summary>查看原文（25行）</summary>

```text
  const painted = new Map(
    THEMES.map(t => [t.id, { ...t.tokens, ...repairTokens(t.colorScheme, t.tokens) }] as const),
  )

  let failed = 0
  for (const t of THEMES) {
    try {
      // ctx.effect ties the disposer returned by register() to plugin
      // unload / HMR, so every theme unregisters cleanly.
      //
      // Only the three ThemeDefinition fields are forwarded. Every other
      // key on the generated row (nameZh/nameEn, family/familyNote, paperHue,
      // seal*/link/err|suc|wrn names, identityShiftDL, degraded) is
      // provenance for the generator, README and preview page — it is
      // deliberately NOT passed to register(), which has no such fields.
      const tokens = painted.get(t.id)!
      ctx.effect(
        () => ctx.theme.register({ id: t.id, colorScheme: t.colorScheme, tokens }),
        `theme-zhongguo: ${t.id}`,
      )
    } catch (err) {
      // One bad row (e.g. duplicate id) must not kill the whole roster.
      warn(`failed to register ${t.id}: ${String(err)}`)
      failed++
    }
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:301-314](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L301-L314)

设置面板读取实际页面色系与主题服务。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'theme-zhongguo',
    // Default 40: after 通用设置 / 模型 / 插件 / Agent 预设 — a palette is a
    // preference, not something to meet before the model is configured.
    order: 40,
    label: () => tr('nav'),
    locale: NS,
    inject: () => ({
      rows,
      // 面板打开时页面已经是暗的，就先给暗色那一支 —— 而不是恒从 light 开始。
      initialScheme: (document.body.hasAttribute('data-ds-dark-theme') ? 'dark' : 'light') as 'light' | 'dark',
      getPreference: readPreference,
      subscribe: (listener: () => void) => ctx.on('theme/change', listener),
```

</details>

#### 缺口

- 各目标宿主加载分发包后的实际效果未知
  **影响**：不能确认任意宿主的主题功能会工作
  **进一步探讨**：在临时 Web profile 选一套亮和暗，看注册及文本实际颜色

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重载、设置同步和主动恢复分别如何影响显示？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

作者实现深链优先，其次读取同浏览器 localStorage；保存失败时可切换，但重载可能不记住。主题选择后调用服务并同步写 DOM，微任务只在期望 ID 仍相同才补绘；选择器检查实际背景令牌，还可有限重试。显式宿主切换时让位，取消定时器并撤销直写令牌，自动设置同步可触发重新声明。使主题不易因一般设置变化意外丢失，但它会包裹宿主 setTheme 且与其他主题在同一 DOM 写令牌，宿主升级或同时启用多个主题插件应单独核查。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:42-55](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L42-L55)

包裹主题 API 以分辨用户意图。

<details>
<summary>查看原文（14行）</summary>

```text
  // 「这次 theme/change 是谁发的」的权威来源。
  //
  // 宿主的显式切换入口只有 ThemeRuntime.setTheme()（内置 Appearance 行的三个
  // 方块就调它），而 adopt() —— 任何插件写任何设置都会触发的那一条 —— 不经过
  // 它，却一样 emit theme/change。包一层 setTheme，事件到达时就能直接读出这次
  // 变更是不是显式切换，不必再靠「2 秒内用户点过东西」去猜（issue #1：猜错了，
  // 于是调一次字号主题就没了）。见 src/client/intercept.ts。
  const tap = tapSetTheme(ctx.theme as unknown as SetThemeHost, warn)
  ctx.effect(() => () => { tap.dispose() }, 'theme-zhongguo: setTheme tap')
  // 修补后的令牌，每套主题算一次。**注册与直写 DOM 的绘制路径共用这一份** ——
  // 只修其中一条，画出来的就是没修的那份（实机踩过：绘制层用原始 tokens，于是
  // body 上永远是 89 个令牌、阴影仍是中性灰）。见 src/repairs.ts。
  const painted = new Map(
    THEMES.map(t => [t.id, { ...t.tokens, ...repairTokens(t.colorScheme, t.tokens) }] as const),
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:121-135](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L121-L135)

本地持久化，失败降级。

<details>
<summary>查看原文（15行）</summary>

```text
  // localStorage 可能被隐私模式/配额拒绝，读写都不许把 boot 弄挂。
  const store = {
    read(): string | undefined {
      try {
        const v = localStorage.getItem(STORE_KEY)
        return v !== null && THEME_ID.test(v) ? v : undefined
      } catch { return undefined }
    },
    write(id: string): void {
      try { localStorage.setItem(STORE_KEY, id) } catch { /* 记不住就算了，不是错误 */ }
    },
    clear(): void {
      try { localStorage.removeItem(STORE_KEY) } catch { /* 同上 */ }
    },
  }
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:160-181](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L160-L181)

移除旧令牌、直接绘制以及微任务补绘。

<details>
<summary>查看原文（22行）</summary>

```text
  const paintTheme = (id: string | undefined): void => {
    const body = document.body
    if (!body) return
    for (const name of paintedTokens) body.style.removeProperty(name)
    paintedTokens = []
    if (id === undefined) return
    const theme = THEMES.find(t => t.id === id)
    if (!theme) return
    document.documentElement.style.colorScheme = theme.colorScheme
    if (theme.colorScheme === 'dark') body.setAttribute('data-ds-dark-theme', '')
    else body.removeAttribute('data-ds-dark-theme')
    // 画修补后的那份，与 register 完全一致（painted，而不是 theme.tokens）。
    for (const [name, value] of Object.entries(painted.get(id) ?? theme.tokens)) {
      body.style.setProperty(name, value)
      paintedTokens.push(name)
    }
  }
  // 任务结束、浏览器绘制前再补一次。同一次 theme/change 里 presenter 的监听器
  // 若注册在我们后面，它同步画完会盖掉我们的同步绘制；microtask 排在所有同步
  // 监听器之后、浏览器绘制之前，能稳定赢回来。desired 变了就不画（防过期）。
  const repaintTheme = (id: string): void => {
    queueMicrotask(() => { if (selector.desired === id) paintTheme(id) })
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:235-261](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L235-L261)

让位更新、卸载与重载优先级。

<details>
<summary>查看原文（27行）</summary>

```text
      ? tap.foreign === snapshot.preference
      : snapshot.preference !== selector.fallback
    selector.onPreference(snapshot.preference, explicit)
    // 只有"判定了用户意图"的让位才清记忆。我们自己放弃时**绝不能清** ——
    // 一次 adopt() 会顺手销毁用户记住的选择，表现就是"选完刷新永久复原"。
    if (before !== undefined && selector.desired === undefined && selector.yieldedToUser) {
      store.clear()
    }
  })

  ctx.effect(() => {
    addEventListener('hashchange', applyFromHash)
    return () => {
      removeEventListener('hashchange', applyFromHash)
      restoreGlobalAppearance()
      selector.dispose()
    }
  }, 'theme-zhongguo: #theme= hash selector')

  // 启动优先级：深链 > 记住的上次选择。两者都来自用户动作。
  const hashId = themeFromHash()
  if (hashId !== undefined) {
    chooseAndRemember(hashId)                        // 点进一条深链也是一次选择
  } else {
    const bootId = store.read()
    if (bootId !== undefined) selector.choose(bootId)
  }
```

</details>

**依据 5 · 源码核查**：[src/client/selector.ts:135-153](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/selector.ts#L135-L153)

实际背景检查与重试上限。

<details>
<summary>查看原文（19行）</summary>

```text
  function ensureApplied(attempt: number): void {
    cancel()
    if (desired === undefined) return
    const want = deps.expectedGround(desired)
    if (want === undefined) return
    if (deps.appliedGround() === want) {                // 已经是我们的了
      // 赢了一次就把额度还回来：长会话里 adopt 可能来很多轮（重连、设置同步），
      // 全局只给 5 次会被耗尽。settle 意味着 DOM 里就是我们的，不可能形成循环。
      reasserts = 0
      gaveUp = false
      return
    }
    if (attempt >= maxAttempts) {
      deps.warn(`${desired} did not reach the DOM after ${attempt} tries`)
      return
    }
    forceSet(desired)
    timer = deps.setTimer(() => { ensureApplied(attempt + 1) }, retryStepMs * (attempt + 1))
  }
```

</details>

**依据 6 · 源码核查**：[src/client/selector.ts:190-210](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/selector.ts#L190-L210)

复位、显式切换时停止与撤销。

<details>
<summary>查看原文（21行）</summary>

```text
    reset(): void {
      desired = undefined
      yieldedToUser = true                             // 用户主动交还，记忆也该忘掉
      cancel()
      deps.retract()                                   // 撤掉我们直写的令牌，DOM 交还 presenter
      deps.setTheme(fallback)
    },

    onPreference(preference: string, explicit: boolean): void {
      // 别人的偏好值就是我们的回退目标 —— 我们要对抗的那次 adopt()，
      // 恰好也是我们唯一能学到「持久化偏好到底是什么」的机会。
      if (!deps.isKnown(preference)) fallback = preference
      if (desired === undefined) return
      if (preference === desired) return
      if (explicit) {
        desired = undefined                            // 用户主权：让位，不再抢
        yieldedToUser = true
        cancel()
        deps.retract()
        return
      }
```

</details>

#### 缺口

- 双主题和未来宿主 API 的重绘顺序未知
  **影响**：不能保证无闪动和所有情况下恢复
  **进一步探讨**：测试刷新、非主题设置、内置切换与卸载后的令牌

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 修补令牌和对比度检查能证明哪些视觉结果？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑、贡献与相对优势

#### 完整回答

注册与直接绘制共用修补后的令牌集合，浅色输入面在亮度不足时回到纸背景，另有阴影与思考块的修补。仓库检查脚本逐主题比较列出的前景、背景与阈值，可定位可测的对比度断言；覆盖取决于列出的组合，不包含实际页面在不同尺寸、第三方插件、系统字体或交互状态下的完整可访问性。作者的断言数与截图属于项目材料。对比宿主原生配色，增量是有分发的成组令牌与自动检查，是设计迭代机制而非用户可读性已提升。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:51-56](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L51-L56)

两个绘制路径复用修补结果。

```text
  // 修补后的令牌，每套主题算一次。**注册与直写 DOM 的绘制路径共用这一份** ——
  // 只修其中一条，画出来的就是没修的那份（实机踩过：绘制层用原始 tokens，于是
  // body 上永远是 89 个令牌、阴影仍是中性灰）。见 src/repairs.ts。
  const painted = new Map(
    THEMES.map(t => [t.id, { ...t.tokens, ...repairTokens(t.colorScheme, t.tokens) }] as const),
  )
```

**依据 2 · 源码核查**：[src/repairs.ts:119-144](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/repairs.ts#L119-L144)

亮色输入面与组合修补逻辑。

<details>
<summary>查看原文（26行）</summary>

```text
export function repairInputSurface(
  colorScheme: 'light' | 'dark',
  tokens: Readonly<Record<string, string>>,
): Record<string, string> {
  if (colorScheme !== 'light') return {}
  const paper = tokens['--dsw-alias-bg-base']
  const paperRgb = parseRgb(paper)
  const inputRgb = parseRgb(tokens['--dsw-specific-input-major'])
  if (paper === undefined || paperRgb === undefined || inputRgb === undefined) return {}
  return luminance(inputRgb) < luminance(paperRgb) ? { '--dsw-specific-input-major': paper } : {}
}

/**
 * 该主题需要叠加的全部修补。**注册与直写 DOM 两条路都必须用它** ——
 * 只修其中一条，画出来的就是没修的那份（实机踩过：绘制层用原始 tokens，
 * 于是 body 上永远是 89 个令牌、阴影仍是中性灰）。
 */
export function repairTokens(
  colorScheme: 'light' | 'dark',
  tokens: Readonly<Record<string, string>>,
): Record<string, string> {
  return {
    ...shadowTokens(colorScheme, tokens),
    ...repairInputSurface(colorScheme, tokens),
    ...repairThinkGradients(colorScheme, tokens),
  }
```

</details>

**依据 3 · 源码核查**：[scripts/check-contrast.mjs:133-145](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/scripts/check-contrast.mjs#L133-L145)

对比阈值检查的实际循环。

<details>
<summary>查看原文（13行）</summary>

```text
let failThemes = 0, failRows = 0, totalRows = 0, failInv = 0;
const fails = [];
const fail = msg => { failInv++; fails.push(`✗ ${msg}`); };

for (const t of themes) {
  const bad = [];
  const rows = t.colorScheme === 'light' ? [...PAIRS, ...PAIRS_LIGHT] : PAIRS;
  for (const [fg, bg, floor] of rows) {
    totalRows++;
    const c = contrast(rgbOf(t.tokens[fg]), rgbOf(t.tokens[bg]));
    if (c < floor - 1e-9) { bad.push(`  ${fg} vs ${bg}: ${c.toFixed(2)} < ${floor}`); failRows++; }
  }
  if (bad.length) { failThemes++; console.log(`✗ ${t.id} (${t.nameZh})\n` + bad.join('\n')); }
```

</details>

#### 缺口

- 未运行脚本及真实浏览器视觉验收
  **影响**：不能宣称任意文本对比和落地画面达标
  **进一步探讨**：在同一宿主用原生与传统配色核对输入、正文和错误提示

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 适合怎样试用，如何判断重绘策略的代价？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

在同一浏览器长期使用 DSH Web 且想换色的人可用临时 profile 选亮暗各一，检查重载、改字体、切回宿主和卸载。首次是安装已核实包、确认色词与宿主结构，持续需复查宿主升级或与其他主题相互覆盖，失败时使用内置主题、清除该偏好或移除插件。未发现需要外部部署的主路径，不能由此断言无运行开销。可试验由宿主提供正式主题偏好句柄替换直接补绘，若主题覆盖与退出残留失败率并未下降，就保留当前实现。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:137-151](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L137-L151)

直接绘制的目的、状态与潜在宿主重绘。

<details>
<summary>查看原文（15行）</summary>

```text
  // 直接写 DOM 的令牌绘制 —— 不依赖 presenter 的重绘往返。
  //
  // 为什么需要它：settings scope 启动时会多次 adopt() 内置偏好，每次 emit
  // theme/change、presenter 同步把 body 重画成内置主题；插件再重新断言又画回来。
  // 中间态如果在任务边界上落了一帧，就是可见的闪动（实机刷新实测来回 5 次）。
  // 这里在**同一个任务里**就把我们的令牌写进 body，任务末尾（浏览器绘制前）再
  // 补一次，于是无论监听器顺序如何，画出来的始终是我们的主题。
  //
  // paintedTokens 记我们写过的名字：换主题/复位/让位时先撤掉，免得 presenter 只
  // 撤它自己写的那份、把我们残留的令牌留在 body 上（内置主题不写 --dsw-alias-*，
  // 残留的会盖住内置底色）。
  let paintedTokens: string[] = []
  const rootStyle = document.documentElement.style
  const originalColorScheme = rootStyle.getPropertyValue('color-scheme')
  const originalDarkMarker = document.body?.hasAttribute('data-ds-dark-theme') ?? false
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:245-261](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/src/client/index.ts#L245-L261)

启动及卸载边界。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.effect(() => {
    addEventListener('hashchange', applyFromHash)
    return () => {
      removeEventListener('hashchange', applyFromHash)
      restoreGlobalAppearance()
      selector.dispose()
    }
  }, 'theme-zhongguo: #theme= hash selector')

  // 启动优先级：深链 > 记住的上次选择。两者都来自用户动作。
  const hashId = themeFromHash()
  if (hashId !== undefined) {
    chooseAndRemember(hashId)                        // 点进一条深链也是一次选择
  } else {
    const bootId = store.read()
    if (bootId !== undefined) selector.choose(bootId)
  }
```

</details>

**依据 3 · 作者声明**：[README.zh-CN.md:19-41](https://github.com/nevertoday/dsh-theme-plugin/blob/de545f9d305dacc64de172b9fd13ae28d87a7409/README.zh-CN.md#L19-L41)

作者给出的验证、切换和卸载方式。

<details>
<summary>查看原文（23行）</summary>

````text
## 安装

```sh
npx -y @deepseek-ai/dsh plugin --profile web add dsh-theme-plugin@latest
npx -y @deepseek-ai/dsh --profile web          # 启动 → 打开 http://127.0.0.1:3080/
```

装的是 npm 上的预构建产物，不用 clone，也不用构建。`web` profile 会在首次启动时自动建于 `~/.dsh/profiles/web`。

- **验证** —— 浏览器控制台会打印 `registered 98/98 themes (49 light / 49 dark)`；`dsh --profile web --dump-config` 里应出现 `theme-zhongguo` 行。
- **更新** —— 把上面那条 `add` 再跑一次。
- **卸载** —— `dsh plugin --profile web remove dsh-theme-plugin`

## 使用

打开**设置 → 传统色主题**点选，即时生效。也可以用深链：

```
http://127.0.0.1:3080/#theme=zhuqing-light      # 竹青·亮
http://127.0.0.1:3080/#theme=qunqing-dark       # 群青·暗
```

改 hash 即时切换。深链优先于浏览器里记住的选择。记忆存在 `localStorage`，不写进 `settings.yaml`，所以换设备不跟随。
````

</details>

#### 缺口

- 眼疲劳、可读性、实测开销与恢复成本未知
  **影响**：试用只能按个人需求与真实宿主结果决定
  **进一步探讨**：同任务比较宿主默认和一套传统色的状态与读写效果

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
