# Live2D Mao

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[21b9db2](https://github.com/xkk6663/dsh-live2d-mao/tree/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xkk6663/dsh-live2d-mao) [![npm 30d 487](https://img.shields.io/static/v1?label=npm+30d&message=487&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-live2d-mao) [![最新发布 2026-11-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-live2d-mao)
<!-- END META -->

> **功能**：DSH Host 订阅、折叠事件并向独立桌宠后端推送状态，部分消息文本可形成条带或气泡。

> **亮点**：连接器不持有桌宠窗口，Host 订阅全局事件并维护定时器，配套程序负责呈现。[Q01](#research-q01)

> **主要限制**：phase 以外，正文流可以进入条带，纯文本助手答复也可进入气泡。[Q02](#research-q02)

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
  - [Q01 · 显示的状态来自哪里，和另一个会话怎样区分？](#detail-section-11)
  - [Q02 · 是否确实只发 phase？没有后端或目标不明怎么办？](#detail-section-12)
  - [Q03 · 桌宠比看原会话能减少多少切换？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：用户反复在多个桌面应用间切换，想瞥一眼获准临时任务是等待、运行、完成还是异常。

查看 DSH 原生会话或原生状态通知。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件监听 | 聚合 DSH 状态 | 依赖可用会话 |
| 后台 | 推送到独立桌宠 | 仅获准处理状态及文本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 订阅、折叠事件并向独立桌宠后端推送状态，部分消息文本可形成条带或气泡。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 查看 DSH 原生会话或原生状态通知。 | 确认原状态 |
| 检查代表路径 | 切多个应用的 DSH 用户可试验合成会话状态。 | 作者确立窗体依赖。 |
| 对照和恢复 | 以自有合成后端对比两次状态变化及独立 DSH 显示。 | 不清楚持续使用是否适合重复任务。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 独立桌宠后端 | 确认兼容 | 时间未知 |
| 持续 | 状态推送、正文可见性 | 维护客户端 | 资源未测 |
| 恢复 | 原生会话 | 停用连接器 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 连接器不持有桌宠窗口，Host 订阅全局事件并维护定时器，配套程序负责呈现。 | 不清楚持续使用是否适合重复任务。 |
| 假设目标 | 未验证假设：只读临时会话状态可以减少频繁切回次数。 | 未实际测安装负担、资源消耗或状态正确率。 |

> **思考**：phase 以外，正文流可以进入条带，纯文本助手答复也可进入气泡。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：连接器不持有桌宠窗口，Host 订阅全局事件并维护定时器，配套程序负责呈现。[Q01](#research-q01)

正文条带。 phase 以外，正文流可以进入条带，纯文本助手答复也可进入气泡。

<a id="detail-section-5"></a>

### 1.4 主要限制

phase 以外，正文流可以进入条带，纯文本助手答复也可进入气泡。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

切多个应用的 DSH 用户可试验合成会话状态。相比频繁回看，共享桌宠可让等待态外显。看到过期状态或不宜推送的正文时回原生界面。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-live2d-mao/cordis.patch.yml、packages/dsh-live2d-mao/lib/index.js、packages/dsh-live2d-mao/README.md 及固定范围 inventory；组件：packages/dsh-live2d-mao。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只读固定源，未运行桌宠、后端或向外推送会话。
- 下一步：以自有合成后端对比两次状态变化及独立 DSH 显示。

**分析版本**

- **仓库**：[xkk6663/dsh-live2d-mao](https://github.com/xkk6663/dsh-live2d-mao)
- **版本号**：1.4.0（[固定提交 21b9db2](https://github.com/xkk6663/dsh-live2d-mao/tree/21b9db21d0abfc974fe88b155517563d155e9c51)）
- **版本日期**：2026-11-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：只读临时会话状态可以减少频繁切回次数。[Q03](#research-q03)

以自有合成后端对比两次状态变化及独立 DSH 显示。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 15 | 2967 | 1670 | 1065 | — |
| .md | source | 2 | 41 | — | — | 512 |
| .js | test | 11 | 2876 | 2246 | 338 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xkk6663/dsh-live2d-mao/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/xkk6663/dsh-live2d-mao/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xkk6663/dsh-live2d-mao/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：经常切离 DSH 的桌面用户能否从桌宠读到可靠状态，并清楚哪些正文会离开会话界面？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 显示的状态来自哪里，和另一个会话怎样区分？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

连接器不持有桌宠窗口，Host 订阅全局事件并维护定时器，配套程序负责呈现。对两个合成会话分别置等待、结束，验收应核对桌宠新旧状态、原会话和关闭时不再保留过期气泡。只读状态页可对照推送诊断。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-live2d-mao/cordis.patch.yml:14-16](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/cordis.patch.yml#L14-L16)

挂载独立桌宠连接器。

```text
- insert:
    - id: dsh-live2d-mao
      name: dsh-live2d-mao
```

**依据 2 · 源码核查**：[packages/dsh-live2d-mao/lib/index.js:142-154](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/lib/index.js#L142-L154)

订阅宿主事件并启心跳。

<details>
<summary>查看原文（13行）</summary>

```text
      // ── 6.2 事件订阅：DSH session 事件 → facts → phase ──
      // ⚠ 首参是 session、第二个才是 event（源码三处一致，见 docs/M7-协议测绘-源码级.md §1）。
      // ⚠ `{global:true}`：不加只能拿到本插件作用域内的事件，多 session 收不全（M7 7.4 必须）。
      const disposers = []
      safeCall(() => {
        disposers.push(ctx.on('session/event', (session, event) => {
          safeCall(() => connector.handleSessionEvent(session, event))
        }, { global: true }))
      })

      // ── 6.5 推送：定时器（同 phase 补发 + 心跳）──
      const stopTimers = connector.startTimers()
      disposers.push(stopTimers)
```

</details>

**依据 3 · 源码核查**：[packages/dsh-live2d-mao/lib/index.js:272-281](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/lib/index.js#L272-L281)

实际注册 DSH Web 路由。

<details>
<summary>查看原文（10行）</summary>

```text
      /** 统一注册入口：所有路由自动套上信任栅栏（照抄 whale `registerRoute`）。 */
      function registerRoute(route) {
        const inner = route && route.handler
        const wrapped = Object.assign({}, route, {
          handler: async (req, res) => {
            if (gate.rejected(req, res)) return
            return inner(req, res)
          },
        })
        return ctx.webServer.register(wrapped)
```

</details>

**依据 4 · 源码核查**：[packages/dsh-live2d-mao/lib/index.js:215-224](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/lib/index.js#L215-L224)

轮结束移除气泡。

<details>
<summary>查看原文（10行）</summary>

```text
      // turn/end → 移除该 session 的气泡（会话已结束，不再需要占窗位）
      safeCall(() => {
        disposers.push(ctx.on('session/event', (session, event) => {
          safeCall(() => {
            if (!event || event.type !== 'turn/end') return
            bubbles.remove(session)
            const a = bubbles.active()
            if (a !== lastBubbleActive) {
              lastBubbleActive = a
              if (a) {
```

</details>

**依据 5 · 作者声明**：[packages/dsh-live2d-mao/README.md:3-12](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/README.md#L3-L12)

作者确立窗体依赖。

<details>
<summary>查看原文（10行）</summary>

```text
DSH 专用 Live2D 桌宠连接器 —— 把 DeepSeek Harness 的实时工作状态，推给一只住在你桌面上的 Live2D 看板娘。

> ⚠ 本插件是**连接器**：它只负责「把 DSH 在干什么」推给桌宠，**不持有窗口**。
> 桌宠本体（Live2D 渲染窗口）由配套的桌宠程序提供，二者通过 12 态状态总线对接。

## 它做什么

- 订阅 DSH 会话事件（`session/event`、`agent/assistant-stream`）
- 折叠成 12 态 phase（规划 / 思考中 / 执行工具 / 回复中 / 聆听中 / 说话中 / 待确认 / 完成 / 出错 / 暂停 / 待机 / 在线）
- 经 HTTP 推送到桌宠总线（`POST /api/plugin/dsh/ingest`）
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 是否确实只发 phase？没有后端或目标不明怎么办？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

phase 以外，正文流可以进入条带，纯文本助手答复也可进入气泡。宿主 Web 路由检查和内容发往连接器的投递是不同路径；本地后端仍存在正文副本风险。故障后应回 DSH 原生状态，不能把心跳解读为通知到达。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-live2d-mao/lib/index.js:161-178](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/lib/index.js#L161-L178)

正文条带。

<details>
<summary>查看原文（18行）</summary>

```text
      // ── 7.1 逐 token：`agent/assistant-stream` ──
      // 帧结构见 lib/stream.js 头部注释（含"不需要 session/follow"的修正说明）。
      const assembler = createStreamAssembler()
      safeCall(() => {
        disposers.push(ctx.on('agent/assistant-stream', (payload) => {
          safeCall(() => {
            const frame = payload && payload.frame ? payload.frame : payload
            const parsed = parseStreamFrame(frame, { session: sessionIdOf(payload && payload.session) })
            // parseStreamFrame 已把 reasoning-chunks / tool-call-chunks 挡掉；
            // 返回 null 即"本帧不外发"，直接丢。
            if (!parsed) return
            assembler.push(parsed)
            // 流式正文走**横条**（7.6 ①），不走气泡 —— 与说话气泡互斥
            strip.pushStream(parsed.final_text, {
              sessionId: parsed.session, append: true, sticky: true,
            })
          })
        }, { global: true }))
```

</details>

**依据 2 · 源码核查**：[packages/dsh-live2d-mao/lib/index.js:193-209](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/lib/index.js#L193-L209)

气泡发纯文本。

<details>
<summary>查看原文（17行）</summary>

```text
            // 只喂"纯文本 assistant 消息"（带 tool-call 块的是工具调用，不冒泡正文）
            if (!event || event.type !== 'assistant/message') return
            const data = event.data && typeof event.data === 'object' ? event.data : {}
            if (!isTextOnlyMessage(data)) return
            const text = extractText(data).trim()
            if (!text) return
            const res = bubbles.push(session, { text, phase: 'streaming' })
            // 活跃者变化 → 投递新活跃者的最近一句话
            if (res.accepted && res.active && res.active !== lastBubbleActive) {
              lastBubbleActive = res.active
              const activeText = bubbles.textOf(res.active)
              if (activeText) {
                // 气泡存活时长交给桌宠主体（pushBubble duration 0 = 主体默认）
                Promise.resolve()
                  .then(() => pusher.pushBubble(activeText, 0))
                  .catch(() => {})
              }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-live2d-mao/lib/index.js:309-320](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/lib/index.js#L309-L320)

读取连接器和推送诊断。

<details>
<summary>查看原文（12行）</summary>

```text
      // 只读诊断：桌宠连接器当前状态（排障主入口）
      safeCall(() => registerRoute({
        method: 'GET',
        path: '/dsh-live2d-mao/status',
        handler: async (req, res) => json(res, 200, {
          ok: true,
          // plugin = 插件自身身份（dsh-live2d-mao）；bus_agent_id = 它在桌宠总线上代表谁（dsh）
          plugin: { id: PLUGIN_ID, name: PLUGIN_NAME, accent: AGENT_ACCENT },
          bus_agent_id: AGENT_ID,
          connector: connector.snapshot(),
          push: pusher.diagnostics(),
          fence: gate.snapshot(),
```

</details>

#### 缺口

- 未测后端容错、消息可见性和多个会话竞争。
  **影响**：不能当作仅元数据或审批与任务终态确认。
  **进一步探讨**：只用自有隔离后端及合成文本观察线路。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 桌宠比看原会话能减少多少切换？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：只读临时会话状态可以减少频繁切回次数。首次需要独立桌宠和后端，持续核正文推送范围、闲置和计时器，失败回 DSH。分别量准备、每次观察和停用后的退回耗时，均未知。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-live2d-mao/README.md:20-23](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/README.md#L20-L23)

宿主外依赖。

```text
## 依赖

- 一个在 `http://127.0.0.1:8000` 上运行、带 `/api/plugin/dsh/*` 路由的桌宠后端
- 桌宠窗口本身（配套程序，不随本插件分发）
```

**依据 2 · 源码核查**：[packages/dsh-live2d-mao/lib/index.js:249-257](https://github.com/xkk6663/dsh-live2d-mao/blob/21b9db21d0abfc974fe88b155517563d155e9c51/packages/dsh-live2d-mao/lib/index.js#L249-L257)

资源回收。

```text
      //   `projectionService` 保留：capabilities 路由用它如实报告该能力是否可用；
      //   `lib/projections.js` 与它的测试也保留（未来接「上下文压力/用量」UI 时直接用）。
      const projectionService = safeCall(
        () => ctx.get?.('sessionProjections') || ctx.sessionProjections, null)

      // 热重载/卸载时必须清干净：否则定时器与监听器泄漏到下一次 apply
      safeCall(() => root.effect(() => () => {
        for (const d of disposers) safeCall(d)
      }))
```

#### 缺口

- 未实际测安装负担、资源消耗或状态正确率。
  **影响**：不清楚持续使用是否适合重复任务。
  **进一步探讨**：以自有合成后端对比两次状态变化及独立 DSH 显示。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
