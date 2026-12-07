# Eval Control

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5c2eddd](https://github.com/xyrrrrr-r/dsh-eval-control/tree/5c2edddea0dd221215cfd11c2fc69e791651a385)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xyrrrrr-r/dsh-eval-control) [![npm 30d 1,709](https://img.shields.io/static/v1?label=npm+30d&message=1%2C709&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eval-control) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-eval-control)
<!-- END META -->

> **功能**：Cordis 默认挂载已提交事件的轨迹投影和处于独立状态的 transport；Web 登记会话分析、证据抽屉与可选分享。

> **亮点**：维护者以前需要逐份检查原生事件日志。[Q01](#research-q01)

> **主要限制**：分析依靠 sessionProjections 与 Web 客户端，在默认 standalone 模式不拦截模型调用。[Q02](#research-q02)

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
  - [Q01 · 每次复盘可否从工具错误指标定位到正确的源事件？](#detail-section-11)
  - [Q02 · 普通分析、AI 诊断和完整评测控制的启用条件相同吗？](#detail-section-12)
  - [Q03 · 导出原日志和只读分享之间，使用者要核对什么？](#detail-section-13)
  - [Q04 · 如何验证它比手审事件日志更省而且可复核？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：每周回顾多个 DSH 任务的维护者，需要反复确认上下文压缩、明确失败的工具和可读日志，便于决定接下来查哪一段。

原流程是从每条 DSH 导出中的事件手查，再在表里按同任务和同模型对照；该手工证据保留为验收依据。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 会话指标、时间线和原事件证据 | 支持对应 Web 与会话服务 |
| 事件监听 | 已提交事件归约 | 需要 sessionProjections |
| Host 路由 | 报告快照 | Web 与当前 profile 可用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis 默认挂载已提交事件的轨迹投影和处于独立状态的 transport；Web 登记会话分析、证据抽屉与可选分享。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 原流程是从每条 DSH 导出中的事件手查，再在表里按同任务和同模型对照；该手工证据保留为验收依据。 | 确认原状态 |
| 检查代表路径 | 定期复盘 DSH 轨迹的维护者可以用自有合成事件测试。 | 真实事件精确定位并明确缺失。 |
| 对照和恢复 | 用两个同任务合成会话记录定位耗时，并以人工分母复核。 | 无法从视图效果推断团队效率或模型质量。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容 DSH 与合成轨迹 | 核分母和证据引用 | 准备时间未测 |
| 持续 | 投影和会话读取 | 复核缺失与保留期限 | 查询负载和复盘耗时未知 |
| 恢复 | 原生本地日志 | 停止有误的报告或撤销专用测试快照 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 维护者以前需要逐份检查原生事件日志。 | 无法从视图效果推断团队效率或模型质量。 |
| 假设目标 | 未验证假设：准确引用可减少每周重复找到目标事件及说明原因的时间。 | 档案中没有定位效率、分母覆盖和恢复耗时的实测。 |

> **思考**：分析依靠 sessionProjections 与 Web 客户端，在默认 standalone 模式不拦截模型调用。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：维护者以前需要逐份检查原生事件日志。[Q01](#research-q01)

默认注册诊断配置和报告分享，AI 诊断服务被注释。 分析依靠 sessionProjections 与 Web 客户端，在默认 standalone 模式不拦截模型调用。

<a id="detail-section-5"></a>

### 1.4 主要限制

分析依靠 sessionProjections 与 Web 客户端，在默认 standalone 模式不拦截模型调用。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

定期复盘 DSH 轨迹的维护者可以用自有合成事件测试。相比逐条翻原生日志，面板能把统计和有关的事件放在一起核对。缺结果或计算口径对不上时回原始日志，不发布快照。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/analytics_entry.ts、client-src/plugin.ts、scripts/build-client.mjs、src/analytics/projection.ts、client-src/evidencePanel.tsx、src/sandbox_entry.ts、src/index.ts、README.md、src/report_share.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，仅验证可追溯实现；未安装、未跑 DSH/模型/aeval，未创建或分享链接。
- 下一步：用两个同任务合成会话记录定位耗时，并以人工分母复核。

**分析版本**

- **仓库**：[xyrrrrr-r/dsh-eval-control](https://github.com/xyrrrrr-r/dsh-eval-control)
- **版本号**：0.5.0（[固定提交 5c2eddd](https://github.com/xyrrrrr-r/dsh-eval-control/tree/5c2edddea0dd221215cfd11c2fc69e791651a385)）
- **版本日期**：2026-10-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：准确引用可减少每周重复找到目标事件及说明原因的时间。[Q04](#research-q04)

用两个同任务合成会话记录定位耗时，并以人工分母复核。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1823 | — | — | 24813 |
| .tsx | source | 18 | 4432 | 4097 | 155 | — |
| .ts | source | 40 | 8671 | 7581 | 589 | — |
| .js | source | 1 | 6282 | 6186 | 103 | — |
| .mjs | source | 6 | 360 | 241 | 97 | — |
| .ts | test | 18 | 3749 | 3333 | 171 | — |
| .mjs | test | 15 | 711 | 695 | 0 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/xyrrrrr-r/dsh-eval-control/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xyrrrrr-r/dsh-eval-control/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 维护者复盘失败任务时，能否从汇总回到准确的原始事件，同时分清分析、评测控制和分享？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 每次复盘可否从工具错误指标定位到正确的源事件？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护者以前需要逐份检查原生事件日志。当前 Host 将已提交事件归约为会话摘要与上下文时间线；工具结果的内容表面替换不增计数，明确 isError 增错误计数。Web 用 sessionId 和 seq 回查原始事件，找不到时报缺失而不会替用相邻记录。验收用一个合成会话，包含一个明确失败、一个后续成功、一个替换和一个缺结果，指标分母、错误数和事件定位应与原日志相符。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:25-31](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/cordis.patch.yml#L25-L31)

默认启动 transport 与独立轨迹模块。

```text
- insert:
    - id: aeval-broker-transport
      name: './dist/sandbox_entry.js'
      config: {}
    - id: dsh-trajectory-analytics
      name: './dist/analytics_entry.js'
      config: {}
```

**依据 2 · 源码核查**：[src/analytics_entry.ts:10-22](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/src/analytics_entry.ts#L10-L22)

真实登记两个 sessionProjections，并挂本地分享与诊断配置。

<details>
<summary>查看原文（13行）</summary>

```text
export const name = 'dsh-trajectory-analytics';
export const inject = ['sessionProjections'];
export const usage = 'Realtime, bounded trajectory analytics from committed DSH session events.';
export const Config = z.object({});

export function apply(ctx: Context, _config: Record<string, never> = {}): void {
  ctx.plugin(DiagnosticConfig);
  // ctx.plugin(AiDiagnostic); // 待诊断效果完善后恢复
  ctx.plugin(ReportShare);
  ctx.sessionProjections.register(trajectoryAnalyticsProjection);
  ctx.sessionProjections.register(contextTimelineProjection);
  ctx.logger('dsh-trajectory-analytics').info('Realtime trajectory projection registered.');
  ctx.logger('dsh-trajectory-analytics').info('Context timeline projection registered.');
```

</details>

**依据 3 · 源码核查**：[client-src/plugin.ts:24-48](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/client-src/plugin.ts#L24-L48)

客户端登记输入区入口、详情状态和会话轨迹视图。

<details>
<summary>查看原文（25行）</summary>

```text
      const t = ctx.locale.bind(NS);
      const Chip = createChip(createLoader(ctx), t);
      ctx.slots.inject('conversation.composer.dock', () => ctx.slots.register({
        name: 'conversation.composer.dock',
        id: 'dsh-eval-control',
        order: 5,
      }, Chip));

      // The sidebar Plugins page declares this list slot; contributing to it
      // puts the same mode and next step on this bundle's own detail page.
      const Section = createSection(t);
      ctx.slots.inject('plugins.detail.section', () => ctx.slots.register({
        name: 'plugins.detail.section',
        id: 'dsh-eval-control-status',
        locale: NS,
        order: 10,
      }, Section));

      const AnalyticsView = createDashboardView(ctx);
      ctx.slots.inject('conversation.view', () => ctx.slots.register({
        name: 'conversation.view',
        id: 'dsh-trajectory-analytics',
        order: 20,
        label: () => '轨迹分析',
      }, AnalyticsView));
```

</details>

**依据 4 · 源码核查**：[scripts/build-client.mjs:21-30](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/scripts/build-client.mjs#L21-L30)

Web 源入口到声明产物的映射。

<details>
<summary>查看原文（10行）</summary>

```text
const entry = join(root, 'client-src', 'entry.ts');
const outfile = join(root, 'client', 'client.js');

const result = await build({
  entryPoints: [entry],
  bundle: true,
  format: 'iife',
  outfile,
  jsx: 'transform',
  jsxFactory: 'h',
```

</details>

**依据 5 · 源码核查**：[src/analytics/projection.ts:390-423](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/src/analytics/projection.ts#L390-L423)

实际归约及工具结果、错误与使用数据区分。

<details>
<summary>查看原文（34行）</summary>

```text
  apply: (state, event) => {
    const metricState = foldLifecycleMetrics(state.metricState, event);
    let compactionElapsedMs = 0;
    for (const [compactionId, end] of Object.entries(metricState.compactionEndsById)) {
      const start = metricState.compactionStartsById[compactionId];
      if (start && end.timeMs >= start.timeMs) compactionElapsedMs += end.timeMs - start.timeMs;
    }
    const next: AnalyticsState = {
      ...state,
      eventsSeen: state.eventsSeen + 1,
      metricState,
      metricResults: metricState.recentMetricResults,
      teamInput: teamInputForWire(metricState),
      compactionElapsedMs,
    };
    let relevant = true;
    switch (event.type) {
      case 'turn/start': next.turnsStarted++; break;
      case 'turn/end': next.turnsEnded++; break;
      case 'step/start': next.stepsStarted++; break;
      case 'step/end': next.stepsEnded++; break;
      case 'tool/call': next.toolCalls++; break;
      case 'tool/result':
        if (!isToolResultSurfaceReplacement(event)) {
          next.toolResults++;
          if (event.data.message.isError) next.toolErrors++;
        }
        break;
      case 'assistant/message':
        if (event.data.usage?.inputTokens !== undefined) {
          next.inputTokens += event.data.usage.inputTokens;
          next.inputUsageSteps++;
        }
        break;
```

</details>

**依据 6 · 源码核查**：[client-src/evidencePanel.tsx:29-46](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/client-src/evidencePanel.tsx#L29-L46)

真实事件精确定位并明确缺失。

<details>
<summary>查看原文（18行）</summary>

```text
export async function readEvidenceEvents(sessions:SessionsService|undefined, ref:EvidenceRef, signal?:AbortSignal, fullHistory=false):Promise<RawEvent[]> {
  if(!sessions?.using) throw Error('会话服务不可用；可下载日志后按事件序号查找。');
  if(!ref.sessionId || !Number.isSafeInteger(ref.seq) || ref.seq<0) throw Error('无效的事件引用');
  return await sessions.using(ref.sessionId,{source:'dsh-eval-control-analytics',signal},async(reference)=>{
    const held=reference as {ready?:Promise<unknown>;binding?:EvidenceBinding};
    await abortable(held.ready,signal);
    signal?.throwIfAborted();
    const binding=held.binding;
    if(!binding?.eventSource) throw Error('当前宿主未提供原始事件源。');
    if(binding.session?.loadThrough) await abortable(binding.session.loadThrough(fullHistory?0:ref.seq),signal);
    signal?.throwIfAborted();
    const entries=binding.eventSource.getSnapshot().entries.filter(entry=>entry.type==='event').map(entry=>entry.event);
    const index=entries.findIndex(event=>event.seq===ref.seq);
    if(index<0) throw Error(`原始事件 #${ref.seq} 不在可读取日志中，可能已被清理或当前权限不可读；不会用相邻事件代替。`);
    if(fullHistory && binding.eventSource.getSnapshot().hasMore)throw Error('原始历史未读完整，不能判断全程重试与恢复');
    return fullHistory?entries:entries.slice(Math.max(0,index-3),index+4);
  }) as RawEvent[];
}
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 普通分析、AI 诊断和完整评测控制的启用条件相同吗？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

分析依靠 sessionProjections 与 Web 客户端，在默认 standalone 模式不拦截模型调用。AI 诊断类在固定源码里存在，实际 analytics_entry 的注册已注释，不能按默认可用计入。完整控制栈还需要独立 transport、broker 和匹配配置，控制端主动拒绝缺失或不一致。评测编排与评分的能力由配套 aeval 提供，不由轨迹面板代替。

#### 证据与依据

**依据 1 · 源码核查**：[src/analytics_entry.ts:10-22](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/src/analytics_entry.ts#L10-L22)

默认注册诊断配置和报告分享，AI 诊断服务被注释。

<details>
<summary>查看原文（13行）</summary>

```text
export const name = 'dsh-trajectory-analytics';
export const inject = ['sessionProjections'];
export const usage = 'Realtime, bounded trajectory analytics from committed DSH session events.';
export const Config = z.object({});

export function apply(ctx: Context, _config: Record<string, never> = {}): void {
  ctx.plugin(DiagnosticConfig);
  // ctx.plugin(AiDiagnostic); // 待诊断效果完善后恢复
  ctx.plugin(ReportShare);
  ctx.sessionProjections.register(trajectoryAnalyticsProjection);
  ctx.sessionProjections.register(contextTimelineProjection);
  ctx.logger('dsh-trajectory-analytics').info('Realtime trajectory projection registered.');
  ctx.logger('dsh-trajectory-analytics').info('Context timeline projection registered.');
```

</details>

**依据 2 · 源码核查**：[src/sandbox_entry.ts:64-76](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/src/sandbox_entry.ts#L64-L76)

缺配置只发布 standalone 状态。

<details>
<summary>查看原文（13行）</summary>

```text
export async function apply(ctx: Context, rawConfig: unknown): Promise<void> {
  const source = resolveControlConfigSource(rawConfig);
  if (source.kind === 'standalone') {
    // Nothing to mount. Publishing the status (and saying so once) is the
    // whole effect; the control row stays pending on `evalBroker`, so a
    // profile that merely installed the bundle keeps working untouched.
    publishControlStatus(ctx, {
      plugin: 'dsh-eval-control',
      mode: 'standalone',
      reason: source.reason ?? 'no control configuration',
    });
    notify(ctx, 'dsh-eval-control: standalone (no control configuration) — model calls are not redirected');
    return;
```

</details>

**依据 3 · 源码核查**：[src/index.ts:136-156](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/src/index.ts#L136-L156)

控制层拒绝缺 transport 或配置不一致。

<details>
<summary>查看原文（21行）</summary>

```text
export function apply(ctx: Context, rawConfig: unknown): void {
  const source = resolveControlConfigSource(rawConfig);
  if (source.kind === 'standalone') {
    // Unreachable while `evalBroker` is injected (a standalone transport
    // provides nothing, so this row stays pending). Reaching it means the
    // row was mounted against a foreign broker, which must not be silent.
    throw new Error(
      'dsh-eval-control: this row needs a control configuration when the broker transport is active '
      + `(${source.reason ?? 'none supplied'})`,
    );
  }
  const config = resolveEvalControlConfig(source.config);
  const transport = brokerTransportOf(ctx);
  if (transport === undefined) {
    throw new Error(
      'dsh-eval-control: the broker transport is not installed; '
      + "mount './dist/sandbox_entry.js' before this row",
    );
  }
  if (!isDeepStrictEqual(transport.config, config)) throw new Error('Control and broker configurations differ');
  if (transport.owner.fiber === ctx.fiber) throw new Error('Broker transport must be owned independently of control');
```

</details>

**依据 4 · 作者声明**：[README.md:245-249](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/README.md#L245-L249)

作者把编排和评分划给外部 aeval。

```text
## aeval 评测控制

本插件同时提供 aeval 评测控制能力（变量注入、步骤与 Token 预算、fork 血统校验和 bundle descriptor），编排、评分与评测报告由 aeval 完成。默认以 `standalone` 状态运行，不影响普通轨迹分析；接入完整控制栈后启用评测控制。

详细配置、行配置示例和自检方法见 [aeval 评测控制文档](docs/aeval-control.md)。
```

#### 缺口

- 固定材料未实际运行配套 aeval、控制栈或部署后的 Web 服务。
  **影响**：不能证明测试预算生效或报告代表真实任务质量。
  **进一步探讨**：代表场景仅验证本地轨迹，外部完整评测另以隔离环境验证控制边界。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 导出原日志和只读分享之间，使用者要核对什么？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

证据抽屉可下载原始事件与会话日志；只读分享则由客户端创建快照并在 Host profile 中保持，可设有效期和口令。服务端接受经 RPC 传来的 HTML 快照，因此分享的内容仍取决于调用方实际提供什么，不能把前端的普通模板选择当作服务端字段级过滤。控制查看范围时先在本机预览合成报告。

#### 证据与依据

**依据 1 · 源码核查**：[client-src/evidencePanel.tsx:152-165](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/client-src/evidencePanel.tsx#L152-L165)

明确区分附近事件和完整会话下载。

<details>
<summary>查看原文（14行）</summary>

```text
        h('details',{'aria-label':'附近轨迹',key:`neighbors-${target.sessionId}-${target.seq}`,style:{margin:'10px 0'}},[
          h('summary',{style:{cursor:'pointer'}},`查看附近轨迹（${Math.max(0,raw.events.length-1)} 条，仅辅助核查）`),
          h('small',{},'相邻事件不自动成为该指标的计算依据；点击行可检查原始内容。'),
          h('table',{style:{width:'100%',fontSize:12,marginTop:8}},h('tbody',{},raw.events.map(event=>h('tr',{key:event.seq,'data-evidence-target':event.seq===target.seq,style:{background:event.seq===target.seq?'#4285f426':undefined}},[
            h('td',{},h('button',{'aria-pressed':selectedSeq===event.seq,onClick:()=>setSelectedSeq(event.seq)},`#${event.seq}`)),h('td',{},event.type),h('td',{},formatDateTime(event.time)),
          ])))),
        ]),
        selectedSeq !== target.seq ? h('p',{role:'status'},`正在查看附近事件 #${selectedSeq}；本次定位的计算来源仍为 #${target.seq}。`) : null,
        h('pre',{'aria-label':'原始事件 JSON',style:{whiteSpace:'pre-wrap',overflowWrap:'anywhere',maxHeight:360,overflowY:'auto',padding:12,background:'#9991'}},rawJson.slice(0,100000)),
        rawJson.length>100000?h('small',{},'JSON 显示已截断；下载可获取本条完整原始事件。'):null,
        h('button',{onClick:download},'下载本条原始事件'),
        typeof callId==='string'&&target.sessionId===props.currentSessionId&&props.inspectCall?h('button',{onClick:()=>{props.onClose();props.inspectCall?.(callId);}},'在宿主 Trajectory 定位工具调用'):null,
      ]):null,
      h('a',{href:`/api/session.export?sessionId=${encodeURIComponent(target.sessionId)}&includeDescendants=false`,download:true},'下载该会话完整日志'),
```

</details>

**依据 2 · 源码核查**：[src/report_share.ts:26-56](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/src/report_share.ts#L26-L56)

本地存储、创建、大小和撤销。

<details>
<summary>查看原文（31行）</summary>

```text
/** Public bearer links only serve isolated snapshots; creation remains authenticated Gateway RPC. */
export class ReportShare extends TypertRemoteService {
  private attempts=new Map<string,{at:number;count:number}>();
  constructor(ctx:Context) {
    super(ctx,'trajectorySharing');
    ctx.inject(['webServer'],(scope)=>scope.effect(()=>scope.webServer.register({kind:'prefix',path:'/trajectory-share',handler:(req,res)=>this.serve(req,res)})));
  }
  private directory() {
    const profile=this.ctx.get('profileContext');
    if (!profile) throw new Error('当前宿主没有本地 profile 存储');
    return join(profile.dir,'trajectory-shares');
  }
  @Remote
  async create(html:string,days:number,password:string) {
    if (!this.ctx.get('webServer')) throw new Error('当前宿主未启用 HTTP 分享服务');
    const report=newSharedReport(html,days,password);
    const directory=this.directory();await mkdir(directory,{recursive:true,mode:0o700});
    const files=(await readdir(directory)).filter((file)=>/^[a-f0-9]{48}\.json$/.test(file));
    for (const file of files) {
      try {const old=JSON.parse(await readFile(join(directory,file),'utf8')) as SharedReport;if (old.expiresAt!==null&&old.expiresAt<Date.now()-86400000) await unlink(join(directory,file));} catch { /* ignore unrelated damaged files */ }
    }
    if ((await readdir(directory)).length>=100) throw new Error('分享快照已达 100 份，请先删除不再使用的分享');
    const id=randomBytes(24).toString('hex');
    await writeFile(join(directory,`${id}.json`),JSON.stringify(report),{mode:0o600,flag:'wx'});
    return {path:`/trajectory-share/${id}`,expiresAt:report.expiresAt,protected:!!password};
  }
  @Remote
  async revoke(id:string) {
    if (!/^[a-f0-9]{48}$/.test(id)) throw new Error('无效的分享标识');
    await unlink(join(this.directory(),`${id}.json`)).catch((error:NodeJS.ErrnoException)=>{if(error.code!=='ENOENT')throw error;});
    return {revoked:true};
```

</details>

**依据 3 · 作者声明**：[README.md:224-243](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/README.md#L224-L243)

普通分享模板与导出的敏感内容提示。

<details>
<summary>查看原文（20行）</summary>

```text
### 只读分享

点击顶部 **分享**，选择报告模板，设置有效期（7 天 / 30 天 / 永久）和访问权限（公开或密码保护）。

分享快照保存在当前宿主 profile 的 `trajectory-shares/` 目录。宿主停止期间链接不可用，重启同一 profile 后可继续访问。`127.0.0.1` / `localhost` 链接仅本机可用；团队访问需从可达地址的宿主页面生成链接。

分享报告不包含原始消息正文、工具参数或替换内容节选。当前最多保留 100 份分享，每份 HTML 不超过 2 MB。密码以随机 salt + scrypt 存储。

## 数据口径与隐私

| 数据 | 口径 |
| --- | --- |
| 顶部及对比中的 Token 消耗 | 未缓存输入 + 输出，不等于计费金额 |
| 上下文窗口占用 | 请求输入占用，包含缓存读 |
| 上下文内容估算 Token | 启发式估算，`CHARS_PER_TOKEN = 4`，与 `dsh-token-meter` 镜像算法一致 |
| 压缩频率 | 摘要压缩次数 / 千输入 Token；历史修剪单独统计 |
| 工具错误率 | 已观察到的显式工具错误 / 已知工具结果数；缺失结果不算成功 |
| 雷达及最低值排名 | 所选会话内的资源表现；比较时应同时考虑任务规模、模型与完成质量 |

本插件的分析与分享数据保存在本地，不上传到外部服务。内容节选、复制和导出可能包含原会话中已保留的路径或正文，分享前应核对所选导出内容。诊断中的配置应用由用户显式触发，会持久化修改对应宿主配置。
```

</details>

#### 缺口

- 没有在隔离宿主实测各模板的实际导出字段和有效期。
  **影响**：无法据只读标签承诺所有创建方式都会清除正文。
  **进一步探讨**：用自有合成事件标记检查生成文件和只读快照的文本差异。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证它比手审事件日志更省而且可复核？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：准确引用可减少每周重复找到目标事件及说明原因的时间。首次核宿主版本、Web 与合成样本，持续核指标口径、缺失率和引用可读性，失败退回已授权的本机原始日志。用同一组事件在人工流程与面板中对照耗时、错误率和回退耗时；未测持续维护、时间和资源。

#### 证据与依据

**依据 1 · 源码核查**：[src/analytics/projection.ts:406-423](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/src/analytics/projection.ts#L406-L423)

计数口径是对照基准。

<details>
<summary>查看原文（18行）</summary>

```text
    switch (event.type) {
      case 'turn/start': next.turnsStarted++; break;
      case 'turn/end': next.turnsEnded++; break;
      case 'step/start': next.stepsStarted++; break;
      case 'step/end': next.stepsEnded++; break;
      case 'tool/call': next.toolCalls++; break;
      case 'tool/result':
        if (!isToolResultSurfaceReplacement(event)) {
          next.toolResults++;
          if (event.data.message.isError) next.toolErrors++;
        }
        break;
      case 'assistant/message':
        if (event.data.usage?.inputTokens !== undefined) {
          next.inputTokens += event.data.usage.inputTokens;
          next.inputUsageSteps++;
        }
        break;
```

</details>

**依据 2 · 源码核查**：[client-src/evidencePanel.tsx:29-46](https://github.com/xyrrrrr-r/dsh-eval-control/blob/5c2edddea0dd221215cfd11c2fc69e791651a385/client-src/evidencePanel.tsx#L29-L46)

精确引用和缺失退路。

<details>
<summary>查看原文（18行）</summary>

```text
export async function readEvidenceEvents(sessions:SessionsService|undefined, ref:EvidenceRef, signal?:AbortSignal, fullHistory=false):Promise<RawEvent[]> {
  if(!sessions?.using) throw Error('会话服务不可用；可下载日志后按事件序号查找。');
  if(!ref.sessionId || !Number.isSafeInteger(ref.seq) || ref.seq<0) throw Error('无效的事件引用');
  return await sessions.using(ref.sessionId,{source:'dsh-eval-control-analytics',signal},async(reference)=>{
    const held=reference as {ready?:Promise<unknown>;binding?:EvidenceBinding};
    await abortable(held.ready,signal);
    signal?.throwIfAborted();
    const binding=held.binding;
    if(!binding?.eventSource) throw Error('当前宿主未提供原始事件源。');
    if(binding.session?.loadThrough) await abortable(binding.session.loadThrough(fullHistory?0:ref.seq),signal);
    signal?.throwIfAborted();
    const entries=binding.eventSource.getSnapshot().entries.filter(entry=>entry.type==='event').map(entry=>entry.event);
    const index=entries.findIndex(event=>event.seq===ref.seq);
    if(index<0) throw Error(`原始事件 #${ref.seq} 不在可读取日志中，可能已被清理或当前权限不可读；不会用相邻事件代替。`);
    if(fullHistory && binding.eventSource.getSnapshot().hasMore)throw Error('原始历史未读完整，不能判断全程重试与恢复');
    return fullHistory?entries:entries.slice(Math.max(0,index-3),index+4);
  }) as RawEvent[];
}
```

</details>

#### 缺口

- 档案中没有定位效率、分母覆盖和恢复耗时的实测。
  **影响**：无法从视图效果推断团队效率或模型质量。
  **进一步探讨**：用两个同任务合成会话记录定位耗时，并以人工分母复核。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
