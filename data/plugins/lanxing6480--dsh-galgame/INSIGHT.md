# DSH Galgame

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[16718a4](https://github.com/Lanxing6480/dsh-galgame/tree/16718a488ebfd4bd7181a1daa7676b8223fbe74a)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lanxing6480/dsh-galgame) [![npm 30d 569](https://img.shields.io/static/v1?label=npm+30d&message=569&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@lanxing/dsh-galgame) [![最新发布 2026-10-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@lanxing/dsh-galgame)
<!-- END META -->

> **功能**：把一个普通 DSH 会话投影为剧情式分段阅读和输入视图。

> **亮点**：视图以选中的 sessionId 注册自身输入；只匹配该会话的原生 composer 被让位。空闲时向宿主队列发送，正在运行时走宿主引导路径。 见 [Q01](#research-q01)。

> **主要限制**：等待问题或审批时自动播放停止并切回手动，独立呈现原本的交互。播放位置按会话保存，页面投影不能替代宿主判断。 见 [Q02](#research-q02)。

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
  - [Q01 · 剧情视图替换所有会话的输入框吗？](#detail-section-11)
  - [Q02 · 自动翻页会越过问题和审批吗？](#detail-section-12)
  - [Q03 · 图像资源依赖什么边界？](#detail-section-13)
  - [Q04 · 为什么有必要试着换视图？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：喜欢剧情化呈现的用户阅读和回复长对话

原生聊天视图和原生输入框

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 界面 | 剧情视图、输入、选择及审批面板。 | 媒体解码、真实路径及部署边界未验证 | 
 | Host 路由 | 随包角色素材。 | 媒体解码、真实路径及部署边界未验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容的 Web slots、会话状态和可加载的随包媒体 | 回原生聊天视图和原生输入框 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 喜欢剧情化呈现的用户阅读和回复长对话 | 固定插件载入 | 
 | 对照 | 比较阅读、待处理交互和退出 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容的 Web slots、会话状态和可加载的随包媒体 | 验收入口 | 实际时间未知 | 
 | 持续 | 等待问题或审批时自动播放停止并切回手动，独立呈现原本的交互。播放位置按会话保存，页面投影不能替代宿主判断。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 原生聊天视图和原生输入框 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 会话范围内替换视图，并保留原会话发送和审批交互 | 真实可访问性和资源成本未知 |

> **思考**：等待问题或审批时自动播放停止并切回手动，独立呈现原本的交互。播放位置按会话保存，页面投影不能替代宿主判断。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：视图以选中的 sessionId 注册自身输入；只匹配该会话的原生 composer 被让位。空闲时向宿主队列发送，正在运行时走宿主引导路径。 见 [Q01](#research-q01)。

根挂宿主管理随包图像，客户端需要宿主会话与 slots。路由有词法资源根范围，真实文件系统边界需由部署独立核验。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

等待问题或审批时自动播放停止并切回手动，独立呈现原本的交互。播放位置按会话保存，页面投影不能替代宿主判断。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

偏好剧情式阅读的 DSH 用户可观察此会话视图。比原生聊天多会话范围内的分段播放和待处理交互停顿。审批不可见、输入不一致或切回有问题时继续用原生视图。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/client/GalgameView.tsx、src/client/index.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：比较阅读、待处理交互和退出

**分析版本**

- **仓库**：[Lanxing6480/dsh-galgame](https://github.com/Lanxing6480/dsh-galgame)
- **版本号**：1.2.1（[固定提交 16718a4](https://github.com/Lanxing6480/dsh-galgame/tree/16718a488ebfd4bd7181a1daa7676b8223fbe74a)）
- **版本日期**：2026-10-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较阅读、待处理交互和退出 见 [Q04](#research-q04)。

比较阅读、待处理交互和退出

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1441 | — | — | 17886 |
| .js | source | 3 | 2544 | 2281 | 386 | — |
| .mjs | source | 1 | 36 | 34 | 3 | — |
| .ts | source | 11 | 1182 | 851 | 253 | — |
| .tsx | source | 9 | 1382 | 1069 | 230 | — |
| .mjs | test | 5 | 1272 | 1131 | 69 | — |
| .md | example | 1 | 33 | — | — | 873 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Lanxing6480/dsh-galgame/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Lanxing6480/dsh-galgame/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Lanxing6480/dsh-galgame/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：喜欢剧情化呈现的用户阅读和回复长对话能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 剧情视图替换所有会话的输入框吗？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

视图以选中的 sessionId 注册自身输入；只匹配该会话的原生 composer 被让位。空闲时向宿主队列发送，正在运行时走宿主引导路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:146-180](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/src/client/index.ts#L146-L180)

会话范围与两种输入。

<details>
<summary>查看原文（35行）</summary>

```text
  // conversation.composer 是 root 作用域的全局 chain。侧栏、分屏等插件
  // 可同时展示多个会话，因此不能用 select: () => ({}) 全局抢占。
  // 每个挂载独立注册，只匹配所属 session；slots.inject 同时处理上游重载
  // 导致的 slot 撤销/重声明，以及插件卸载。空组件让位给 GalGame 自有输入。
  const activateGalgameMode = (sessionId: string): (() => void) =>
    ctx.slots.inject('conversation.composer', () =>
      ctx.slots.register(
        {
          name: 'conversation.composer',
          priority: -100,
          select: (input: { sessionId?: string }) =>
            input.sessionId === sessionId ? {} : null,
        },
        function EmptyComposer() { return null },
      ),
    )

  ctx.slots.inject(
    'conversation.view',
    () =>
      ctx.slots.register(
        {
          name: 'conversation.view',
          id: 'galgame',
          order: 20,
          locale: NS,
          label: () => t('view.galgame'),
          inject: (sessionId: string) => ({
            // 空闲时排队发送（新回合）。
            sendTurn: (text: string) => promptSession(ctx, sessionId, text, 'queue'),
            // 任务执行中用户输入默认 steer 而非排队（经 session.prompt 直达 agent 循环）。
            sendSteer: (text: string) => promptSession(ctx, sessionId, text, 'steer'),
            // 每次挂载取得独立释放句柄，避免多会话/多挂载互相覆盖。
            activateGalgameMode: () => activateGalgameMode(sessionId),
          }),
```

</details>

#### 缺口

- 并列视图切换未运行
  **影响**：随时回原生视图
  **进一步探讨**：用两个无敏会话看所选视图

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动翻页会越过问题和审批吗？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

等待问题或审批时自动播放停止并切回手动，独立呈现原本的交互。播放位置按会话保存，页面投影不能替代宿主判断。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/GalgameView.tsx:126-142](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/src/client/GalgameView.tsx#L126-L142)

取当前会话和待处理交互。

<details>
<summary>查看原文（17行）</summary>

```text
  activateGalgameMode,
  t,
}: GalgameViewProps) {
  // props 缺失时用模块级常量替身：hook 身份在渲染之间稳定，不违反 hooks 规则。
  const chatHook = useChat ?? constChatHook
  const sessionHook = useSession ?? constSessionHook
  const statusHook = useSessionStatus ?? constStatusHook

  const nodes = chatHook((snapshot) => snapshot?.legacy?.nodes ?? EMPTY_NODES)
  const partial = chatHook((snapshot) => snapshot?.legacy?.partial ?? null)
  const running = sessionHook((snapshot) => snapshot?.running ?? false)
  const openState = sessionHook((snapshot) => snapshot?.openState ?? 'open')
  const pending = statusHook((statuses) => statuses?.get?.(sessionId)?.pendingInteraction as PendingInteraction | undefined)

  // 提问 / 审批等待（供自动推进暂停判断，需在 effect 前定义）。
  const questionWait = asQuestionWait(pending)
  const approvalWait = asApprovalWait(pending)
```

</details>

**依据 2 · 源码核查**：[src/client/GalgameView.tsx:260-290](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/src/client/GalgameView.tsx#L260-L290)

阻止自动翻页。

<details>
<summary>查看原文（31行）</summary>

```text
    if (!running) setMode('manual')
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [running, streaming !== null, lineIdx, settledLines.length, settings.autoMode, isAssistantLine])

  // 流式推进：句子按节奏自动前进（用户点击后 manual 暂停）。
  // 选择框（question/approval）弹出时暂停自动翻页，让用户自己点击切换（优化）。
  useEffect(() => {
    if (streaming === null || mode !== 'auto') return
    if (questionWait !== undefined || approvalWait !== undefined) return
    if (unitIdx >= sentences.length - 1) return
    const timer = setTimeout(() => {
      setUnitIdx((index) => Math.min(index + 1, sentences.length - 1))
    }, STREAM_ADVANCE_MS)
    return () => clearTimeout(timer)
  }, [streaming, mode, unitIdx, sentences.length, questionWait, approvalWait])

  // 定稿行自动推进（仅 assistant 行）；选择框弹出时同样暂停。
  useEffect(() => {
    if (mode !== 'auto' || streaming !== null || !isAssistantLine || sentences.length === 0) return
    if (questionWait !== undefined || approvalWait !== undefined) return
    if (unitIdx >= sentences.length - 1) return
    const timer = setTimeout(() => {
      setUnitIdx((index) => Math.min(index + 1, sentences.length - 1))
    }, AUTO_ADVANCE_MS)
    return () => clearTimeout(timer)
  }, [mode, streaming, unitIdx, sentences.length, isAssistantLine, questionWait, approvalWait])

  // 选择框弹出时强制回到手动模式（停止自动，用户自己点击切换）。
  useEffect(() => {
    if (questionWait !== undefined || approvalWait !== undefined) setMode('manual')
  }, [questionWait, approvalWait])
```

</details>

#### 缺口

- 所有宿主交互能否投影未知
  **影响**：回原生审批位置
  **进一步探讨**：核对出现待处理项时是否可见

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 图像资源依赖什么边界？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

根挂宿主管理随包图像，客户端需要宿主会话与 slots。路由有词法资源根范围，真实文件系统边界需由部署独立核验。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-8](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/cordis.patch.yml#L1-L8)

双端部署。

```text
# dsh-galgame bundle patch: inserts the dual-face plugin row into the
# web profile roster. The node half (exports ".") serves the character
# portrait assets over /api/dsh-galgame/assets/*, and the `dsh.client`
# declaration in package.json loads the browser half (exports "./client")
# into the web GUI, where it registers the third conversation view tab.
- insert:
    - id: galgame
      name: '@lanxing/dsh-galgame'
```

**依据 2 · 源码核查**：[src/index.ts:43-70](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/src/index.ts#L43-L70)

随包媒体及路径范围。

<details>
<summary>查看原文（28行）</summary>

```text
function apply(ctx) {
  ctx.effect(() => {
    return ctx.webServer.register({
      kind: 'prefix',
      path: ROUTE_PREFIX,
      handler: async (req, res) => {
        try {
          let pathname = '/'
          try {
            pathname = new URL(req.url ?? '/', 'http://localhost').pathname
          } catch {
            // fall through with '/'
          }
          const rel = decodeURIComponent(pathname.slice(ROUTE_PREFIX.length)).replace(/^[/\\]+/, '')
          const target = resolve(ASSETS_ROOT, rel)
          // 防目录穿越：解析结果必须仍位于 assets 根内。
          const within = target === ASSETS_ROOT || target.startsWith(ASSETS_ROOT + sep)
          if (!within) {
            res.writeHead(403, { 'content-type': 'text/plain; charset=utf-8' })
            res.end('forbidden')
            return
          }
          const data = await readFile(target)
          res.writeHead(200, {
            'content-type': mimeOf(target),
            'cache-control': 'public, max-age=3600',
            'x-content-type-options': 'nosniff',
          })
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:139-161](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/src/client/index.ts#L139-L161)

可释放宿主插槽绑定。

<details>
<summary>查看原文（23行）</summary>

```text
function apply(ctx: any) {
  ctx.effect(
    () => ctx.locale.register(NS, { zh, en }),
    'galgame: dictionaries',
  )
  const t = ctx.locale.bind(NS)

  // conversation.composer 是 root 作用域的全局 chain。侧栏、分屏等插件
  // 可同时展示多个会话，因此不能用 select: () => ({}) 全局抢占。
  // 每个挂载独立注册，只匹配所属 session；slots.inject 同时处理上游重载
  // 导致的 slot 撤销/重声明，以及插件卸载。空组件让位给 GalGame 自有输入。
  const activateGalgameMode = (sessionId: string): (() => void) =>
    ctx.slots.inject('conversation.composer', () =>
      ctx.slots.register(
        {
          name: 'conversation.composer',
          priority: -100,
          select: (input: { sessionId?: string }) =>
            input.sessionId === sessionId ? {} : null,
        },
        function EmptyComposer() { return null },
      ),
    )
```

</details>

#### 缺口

- 媒体解码、真实路径及部署边界未验证
  **影响**：使用原生视图
  **进一步探讨**：只选无敏默认场景观测

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 为什么有必要试着换视图？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

同一段无敏长对话比较阅读速度、漏看审批情况、切回后的输入和位置。相同内容和流程下只把交互偏好作为收益。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:146-180](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/src/client/index.ts#L146-L180)

可用视图及输入。

<details>
<summary>查看原文（35行）</summary>

```text
  // conversation.composer 是 root 作用域的全局 chain。侧栏、分屏等插件
  // 可同时展示多个会话，因此不能用 select: () => ({}) 全局抢占。
  // 每个挂载独立注册，只匹配所属 session；slots.inject 同时处理上游重载
  // 导致的 slot 撤销/重声明，以及插件卸载。空组件让位给 GalGame 自有输入。
  const activateGalgameMode = (sessionId: string): (() => void) =>
    ctx.slots.inject('conversation.composer', () =>
      ctx.slots.register(
        {
          name: 'conversation.composer',
          priority: -100,
          select: (input: { sessionId?: string }) =>
            input.sessionId === sessionId ? {} : null,
        },
        function EmptyComposer() { return null },
      ),
    )

  ctx.slots.inject(
    'conversation.view',
    () =>
      ctx.slots.register(
        {
          name: 'conversation.view',
          id: 'galgame',
          order: 20,
          locale: NS,
          label: () => t('view.galgame'),
          inject: (sessionId: string) => ({
            // 空闲时排队发送（新回合）。
            sendTurn: (text: string) => promptSession(ctx, sessionId, text, 'queue'),
            // 任务执行中用户输入默认 steer 而非排队（经 session.prompt 直达 agent 循环）。
            sendSteer: (text: string) => promptSession(ctx, sessionId, text, 'steer'),
            // 每次挂载取得独立释放句柄，避免多会话/多挂载互相覆盖。
            activateGalgameMode: () => activateGalgameMode(sessionId),
          }),
```

</details>

**依据 2 · 源码核查**：[src/client/GalgameView.tsx:260-290](https://github.com/Lanxing6480/dsh-galgame/blob/16718a488ebfd4bd7181a1daa7676b8223fbe74a/src/client/GalgameView.tsx#L260-L290)

中止翻页条件。

<details>
<summary>查看原文（31行）</summary>

```text
    if (!running) setMode('manual')
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [running, streaming !== null, lineIdx, settledLines.length, settings.autoMode, isAssistantLine])

  // 流式推进：句子按节奏自动前进（用户点击后 manual 暂停）。
  // 选择框（question/approval）弹出时暂停自动翻页，让用户自己点击切换（优化）。
  useEffect(() => {
    if (streaming === null || mode !== 'auto') return
    if (questionWait !== undefined || approvalWait !== undefined) return
    if (unitIdx >= sentences.length - 1) return
    const timer = setTimeout(() => {
      setUnitIdx((index) => Math.min(index + 1, sentences.length - 1))
    }, STREAM_ADVANCE_MS)
    return () => clearTimeout(timer)
  }, [streaming, mode, unitIdx, sentences.length, questionWait, approvalWait])

  // 定稿行自动推进（仅 assistant 行）；选择框弹出时同样暂停。
  useEffect(() => {
    if (mode !== 'auto' || streaming !== null || !isAssistantLine || sentences.length === 0) return
    if (questionWait !== undefined || approvalWait !== undefined) return
    if (unitIdx >= sentences.length - 1) return
    const timer = setTimeout(() => {
      setUnitIdx((index) => Math.min(index + 1, sentences.length - 1))
    }, AUTO_ADVANCE_MS)
    return () => clearTimeout(timer)
  }, [mode, streaming, unitIdx, sentences.length, isAssistantLine, questionWait, approvalWait])

  // 选择框弹出时强制回到手动模式（停止自动，用户自己点击切换）。
  useEffect(() => {
    if (questionWait !== undefined || approvalWait !== undefined) setMode('manual')
  }, [questionWait, approvalWait])
```

</details>

#### 缺口

- 真实可访问性和资源成本未知
  **影响**：回原生视图
  **进一步探讨**：比较阅读、待处理交互和退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
