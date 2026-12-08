# Google Trends for Agent

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[899b98f](https://github.com/meka-im/google-trends-for-agent/tree/899b98fadf35ec7619dc13bcadffc4a7666a250c)

<!-- BEGIN META -->
[![GitHub ★ 353](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=353&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/meka-im/google-trends-for-agent) [![npm 30d 769](https://img.shields.io/static/v1?label=npm+30d&message=769&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/google-trends-for-agent) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/google-trends-for-agent)
<!-- END META -->

> **功能**：在 DeepSeek Harness 查询公开词条的相对趋势、相关词、校准量级与查询记录。

> **亮点**：把查询条件、相对曲线、可选校准和查询历史放进可编程的 DSH 流程，允许重复核对相同范围的数据。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：估算依赖同批锚点和外部基线，不能从相关榜的分值推导实际流量。取消结果和费用仍需独立回读外部记录。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 从 DSH 提交如何取得可核对的比较结果？](#detail-section-11)
  - [Q02 · 哪些情况下可以从相对指数估量？](#detail-section-12)
  - [Q03 · 出口、费用和取消分别如何确认？](#detail-section-13)
  - [Q04 · 留存和重复查询会怎样影响审计？](#detail-section-14)
  - [Q05 · 什么用户场景值得试，如何证明相对增量？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常整理公开主题的研究人员，需要比较数个词在同地区和窗口的相对变化，保留供同事核对的条件与结果。

打开 Google Trends 官方页面，人工固定查询条件并保存曲线和相对分值。绝对量采用另有权使用的测量或基线。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 比较词条 | 同地区同窗口对照相对趋势 | 不可把分值当绝对搜索量 |
| 锚点估量 | 按合适基线提供数量级 | 无可信锚点或低样本时留空 |
| 回看历史 | 读回参数和结果 | 已有外部账单需独立核查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Web Profile | 宿主模式必需 | 注册工具和设置入口 | 可用原有网页流程 |
| 已批准的上游访问 | 取数需 | 获得相对数据 | 限流与不可访问时暂停 |
| 已核实的相容锚点 | 估算需 | 换算日搜索量量级 | 只用相对趋势 |
| 外部服务许可与费用预算 | 选择 Actor 时需 | 从相应外部服务运行 | 不发外部任务 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 固定口径 | 操作者选公开词、地区和窗口 | 确认同批响应范围 |
| 读取 | 运行允许出口的任务 | 区分相对分值、估算和缺失 |
| 收尾 | 核对历史，必要时查看外部记录 | 无法确认状态则回退手工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 安装与访问上游 | 确认权限和口径 | 未测实际用时 |
| 持续 | 同批查询及可能额外校准 | 维护基线与查错误 | 云端可计费，金额以实际结果为准 |
| 失败与退出 | 可能已有远端任务开销 | 查取消、费用与记录 | 本地退出不证明账单结束 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 结构化趋势 | 实际工具注册和范围参数 | 实时服务稳定性 |
| 相对加估算 | 弱锚和低样本结果清楚 | 具体真实流量误差 |
| 记录 | 可能保存本地结果与费用关联 | 每次采集一致性 |

> **思考**：估算依赖同批锚点和外部基线，不能从相关榜的分值推导实际流量。取消结果和费用仍需独立回读外部记录。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把查询条件、相对曲线、可选校准和查询历史放进可编程的 DSH 流程，允许重复核对相同范围的数据。[Q01](#research-q01) [Q02](#research-q02)

本地结果记录、外部服务终态与统计依赖分开。弱锚留空比把估算写成测量可靠，需要继续以目标口径验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

估算依赖同批锚点和外部基线，不能从相关榜的分值推导实际流量。取消结果和费用仍需独立回读外部记录。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用小批公开词试用，保留地区、窗口和实际出口。没有可靠锚点时只描述相对变化，遇网络限制或费用不明时按规则停止。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认真实工具入口、分流、校准和本地留存，有条件支持用公开词试用。上游当前服务、真实误差、费用和使用结果未执行验证。

- 已检查：作者 README、包清单、源码路径 README.zh-CN.md、dsh/cordis.patch.yml、src/actor-on-demand.ts、src/calibration.ts、src/dsh.ts、src/index.ts、src/query-history.ts、src/trends-snapshot.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核查宿主工具及查询、校准、授权与取消、历史边界；未访问目标上游以验证运行，不执行目标应用。
- 下一步：办一次获授权公开查询并按实际样本核对相对曲线、可信锚点、留存和费用。无外部服务授权时仅验证独立网页或本地合成证据。

**分析版本**

- **仓库**：[meka-im/google-trends-for-agent](https://github.com/meka-im/google-trends-for-agent)
- **版本号**：0.2.68（[固定提交 899b98f](https://github.com/meka-im/google-trends-for-agent/tree/899b98fadf35ec7619dc13bcadffc4a7666a250c)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给每份图表绑定实际出口、校准状态与基线版本及历史身份，可能减少相对与绝对数据的误判。需用同口径手工对照验证。[Q05](#research-q05)

办一次获授权公开查询并按实际样本核对相对曲线、可信锚点、留存和费用。无外部服务授权时仅验证独立网页或本地合成证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 27 | 3509 | — | — | 46823 |
| .mjs | source | 7 | 409 | 376 | 12 | — |
| .ts | source | 68 | 15806 | 14344 | 673 | — |
| .tsx | source | 7 | 4988 | 4691 | 73 | — |
| .ts | test | 39 | 14494 | 13389 | 475 | — |
| .mjs | test | 2 | 162 | 154 | 8 | — |
| .tsx | test | 3 | 2204 | 2023 | 49 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/meka-im/google-trends-for-agent/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/meka-im/google-trends-for-agent/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/meka-im/google-trends-for-agent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Google Trends for Agent 能否在 DSH 提供可追溯的趋势比较与有限的量级判断？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从 DSH 提交如何取得可核对的比较结果？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

内容研究人员反复看某些公开词在同地区和同时间窗口的相对变化，需要从同批样本中保留词条、过滤范围、时间和结果，供同事重查。宿主入口把趋势工具的参数接到运行层，实际先做 schema 校验和重复关键词检查，再按输入来源和设置选择执行路径。手工单词快照会带上先前校准信息并可能进入额外估量阶段；Agent 工具直接交给同一执行封装，不能默认把手工与 Agent 的自动校准次数视为相同。结果使用可读取的 JSON 信封，并尽力保存本地记录。

相比在 Google Trends 网页查看后手工抄录，新增了可编程入口和统一的证据记录方式。相对兴趣的基底仍依赖上游数据，结构化返回不能证明同一地区的长期排名或真实流量。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:28-28](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/index.ts#L28-L28)

主入口导出真正的 DSH apply。

```text
export { name, inject, Config, apply } from './dsh.js';
```

**依据 2 · 源码核查**：[src/dsh.ts:440-465](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L440-L465)

实际校验输入、拒绝重复项并分辨手工查询。

<details>
<summary>查看原文（26行）</summary>

```text
  const run = async (tool: GtfaTool, args: unknown, signal: AbortSignal | undefined, source: QueryRecord['source'], progress?: (phase: QueryPhase) => void) => {
    throwIfAborted(signal);
    const current = settings(), startedAt = Date.now();
    const rawObj = args && typeof args === 'object' && !Array.isArray(args) ? args as Record<string, unknown> : {};
    const parsed = tool.inputSchema.safeParse(args ?? {});
    if (!parsed.success) return zodRejectionEnvelope(parsed.error);
    const parsedInput = parsed.data as Record<string, unknown>;
    const input = source === 'manual' && (tool.name === 'trends_snapshot' || tool.name === 'trends_ask')
      ? {
          ...parsedInput,
          ...(rawObj.points === undefined ? { points: true } : {}),
          ...(tool.name === 'trends_ask' && rawObj.full === undefined ? { full: true } : {}),
        }
      : parsedInput;
    if (tool.name === 'trends_compare' && findDuplicateKeyword(input.keywords as string[])) return invalidInputEnvelope('Compare keywords must be distinct.');
    const single = source === 'manual' && tool.name === 'trends_snapshot';
    const actorIds: string[] = [];
    const runGeo = tool.name === 'trends_now'
      ? (Array.isArray(input.geos) ? input.geos.map(item => String(item)).join(', ') : String(input.geos ?? 'default'))
      : String(input.geo ?? current.geo);
    const runTime = tool.name === 'trends_now' ? `${input.hours ?? 24}h` : String(input.time ?? (tool.name === 'trends_snapshot' ? 'now 7-d' : 'now 1-d'));
    let result: Record<string, unknown>;
    try {
      if (single) {
        const filter = volumeFilter(String(input.geo ?? current.geo), String(input.time ?? 'now 7-d'));
        const previous = await new QueryHistoryStore(current.snapshotDir).previousCalibration(String(input.term), filter.geo, filter.time).catch(() => null);
```

</details>

**依据 3 · 源码核查**：[src/dsh.ts:463-491](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L463-L491)

查询按来源走手工辅助估量或一般执行。

<details>
<summary>查看原文（29行）</summary>

```text
      if (single) {
        const filter = volumeFilter(String(input.geo ?? current.geo), String(input.time ?? 'now 7-d'));
        const previous = await new QueryHistoryStore(current.snapshotDir).previousCalibration(String(input.term), filter.geo, filter.time).catch(() => null);
        result = await singleVolume(input, current, previous, (name, args) => {
          const subTool = tools.find(t => t.name === name)!;
          const anchorArg = name === 'trends_snapshot' && typeof args.anchor === 'string' && args.anchor !== input.term
            ? args.anchor
            : name === 'trends_compare' && Array.isArray(args.keywords)
              ? (args.keywords as unknown[]).slice(1).map(v => String(v)).join(', ')
              : undefined;
          return execute(subTool, args, current, signal, progress, id => actorIds.push(id), {
            purpose: name === 'trends_snapshot' ? 'query' : 'single-retry',
            ...(anchorArg ? { anchor: anchorArg } : {}),
            source,
            terms: [String(input.term ?? '')].filter(Boolean),
            geo: filter.geo,
            time: filter.time,
          });
        }, () => progress?.('calibrating'));
      } else {
        result = await execute(tool, input, current, signal, progress, id => actorIds.push(id), {
          purpose: 'query',
          ...(typeof input.anchor === 'string' && input.anchor.trim() ? { anchor: input.anchor.trim() } : {}),
          source,
          terms: termsFromInput(tool.name, input, current.geo),
          geo: runGeo,
          time: runTime,
        });
        if (source === 'manual') result = { ...result, onDemand: true };
```

</details>

**依据 4 · 源码核查**：[src/dsh.ts:529-544](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L529-L544)

实际注册工具及 Agent 执行回调。

<details>
<summary>查看原文（16行）</summary>

```text
  for (const tool of tools) {
    ctx.tools.register({
      name: tool.name,
      description: tool.description.replace(REGIONAL_CALIBRATION_GUIDANCE,
        `dsh uses regional Google Ads baselines from ${MEKA_BASELINES_URL} for estimated searches/day. Explicit anchor and baseline overrides take priority. Sparse samples retain null traffic.`),
      parameters: dshParameters(tool.inputSchema),
      output: {
        schema: { type: 'object' },
        render: (_args: unknown, value: unknown) => [{ type: 'text', text: JSON.stringify(value) ?? '{}' }],
      },
      async execute(args: unknown, exec: { signal?: AbortSignal }) {
        return run(tool, args, exec.signal, 'agent');
      },
    });
  }
  registerSkill(ctx);
```

</details>

#### 缺口

- 未取得实际宿主 JSON 与网页结果对照
  **影响**：不能认定查询和历史留存已在目标宿主可用
  **进一步探讨**：以公开词对照同地区、窗口、时间和信封结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些情况下可以从相对指数估量？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

估算以同时可比较的词项和锚点为基础：过滤时间间隔等异常点后，取锚点保留样本均值，将外部基线记载的日量除以该均值。该比率再乘目标词分数，得到按锚点校准的日量估计。分母弱或稀疏、缺少已知日量、过滤范围与锚点范围不合或目标样本不足时，代码可保留相对数据并留下 null。上下限来自基线容忍度配置，并非实测置信区间。相关热门词与上升词的分值属于另一比较尺度，代码明确不给它们日量。

所以可用目标和锚点的交叠段做数量级研究，保留基线版本、地区、类别、时间、稀疏提示与未校准状态。不能把某个 0–100 分数直接换成绝对流量或把不同窗口值拼作一条可同比曲线。

#### 证据与依据

**依据 1 · 源码核查**：[src/calibration.ts:86-109](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/calibration.ts#L86-L109)

保留样本、弱锚条件、分母比率与估算。

<details>
<summary>查看原文（24行）</summary>

```text
export function calibrateTraffic(termPoints: readonly CalibrationPoint[], anchorPoints: readonly CalibrationPoint[], opts: CalibrationOptions): CalibrationResult {
  const termMarked = markGaps(termPoints, opts.filter);
  const anchorMarked = markGaps(anchorPoints, opts.filter);
  const anchorKept = anchorMarked.filter(p => !p.gap);
  const kept = termMarked.filter(p => !p.gap);
  const anchorLevel = anchorKept.length ? mean(anchorKept.map(p => p.value)) : 0;
  const anchorSampleCount = anchorKept.length;
  const anchorNonzeroCount = anchorKept.filter(p => p.value > 0).length;
  const nonzeroFraction = anchorSampleCount ? anchorNonzeroCount / anchorSampleCount : 0;
  const daily = opts.dailySearches !== null && Number.isFinite(opts.dailySearches) && opts.dailySearches > 0 ? opts.dailySearches : null;
  const tolerance = daily === null ? null : opts.tolerance;
  const hasCalibration = daily !== null;
  const weakAnchor = hasCalibration && (anchorSampleCount === 0 || anchorLevel < MIN_ANCHOR_LEVEL || nonzeroFraction < MIN_ANCHOR_NONZERO_FRACTION);
  const anchorUsable = anchorSampleCount > 0 && anchorLevel >= MIN_ANCHOR_LEVEL && nonzeroFraction >= MIN_ANCHOR_NONZERO_FRACTION && kept.length > 0;
  const factor = anchorUsable && daily !== null ? daily / anchorLevel : null;
  const trafficFor = (score: number) => factor === null ? null : round(score * factor);
  const trafficValues = factor === null ? [] : kept.map(p => trafficFor(p.value) as number);
  const trafficAverage = factor === null ? null : round(mean(trafficValues));
  const trafficLatest = factor === null ? null : trafficFor(kept.at(-1)?.value ?? 0);
  const settled = settledPoints(termMarked, opts.filter).filter(p => !p.gap);
  const trafficSettledLatest = factor === null || !settled.length ? null : trafficFor(settled.at(-1)!.value);
  const trafficPeak = factor === null ? null : Math.max(0, ...trafficValues);
  const gapCount = termMarked.length - kept.length;
  const termAverageScore = mean(kept.map(p => p.value));
```

</details>

**依据 2 · 源码核查**：[src/calibration.ts:110-128](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/calibration.ts#L110-L128)

区间按容忍度生成，实际说明是校准估算。

<details>
<summary>查看原文（19行）</summary>

```text
  const ratio = anchorUsable ? round2(termAverageScore / anchorLevel) : null;
  const traffic: TrafficEstimate = {
    unit: 'searches/day',
    average: trafficAverage,
    latest: trafficLatest,
    settledLatest: trafficSettledLatest,
    peak: trafficPeak,
    low: trafficAverage === null || tolerance === null ? null : round(trafficAverage * (1 - tolerance)),
    high: trafficAverage === null || tolerance === null ? null : round(trafficAverage * (1 + tolerance)),
    gapCount,
  };
  const warning = weakAnchor ? ANCHOR_WEAK_WARNING : undefined;
  const geoLabel = opts.filter.geo || 'Worldwide';
  const note = daily === null
    ? `No calibration for geo ${geoLabel}; traffic fields are null`
    : weakAnchor
      ? `${ANCHOR_WEAK_WARNING} (${anchorNonzeroCount}/${anchorSampleCount} non-gap anchor points nonzero, level ${round2(anchorLevel)})`
      : anchorUsable
        ? 'Anchor calibration estimate; not measured volume'
```

</details>

**依据 3 · 源码核查**：[src/trends-snapshot.ts:156-176](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/trends-snapshot.ts#L156-L176)

快照匹配范围、低样本和缺锚时收窄结果。

<details>
<summary>查看原文（21行）</summary>

```text
function calibrate(snap: TermSnapshot, opts: TrafficEnvelopeOptions) {
  const filter = snap.filter;
  const anchorTerm = snap.anchor?.term ?? defaultAnchorFor(filter.time, opts.baselines, filter.geo);
  const calibration = findAnchor(opts.baselines, anchorTerm, filter.geo, filter);
  const daily = calibration ? anchorDailySearches(calibration) : null;
  const tolerance = daily === null ? null : calibration?.tolerance ?? .5;
  const scopeMismatch = baselineScopeMismatch(filter);
  const scopeWarning = scopeMismatch ? `${scopeMismatch}; traffic fields are null` : undefined;
  const lowSample = isLowSample(snap);
  const c = calibrateTraffic(snap.interest.points, snap.anchor?.points ?? [], { filter, dailySearches: lowSample ? null : daily, tolerance });
  if (lowSample) { c.ratio = null; c.note = LOW_SAMPLE_WARNING; c.warning = LOW_SAMPLE_WARNING; }
  else if (daily === null) c.note = scopeMismatch ? `${scopeMismatch}; traffic fields are null` : `No calibration for geo ${filter.geo || 'Worldwide'}; traffic fields are null`;
  const anchor = {
    term: anchorTerm,
    dailySearches: daily === null ? null : round(daily),
    tolerance,
    level: c.anchorSampleCount ? round2(c.anchorLevel) : null,
    ratio: c.ratio,
    source: 'baseline' as const,
    note: c.note,
  };
```

</details>

**依据 4 · 源码核查**：[src/trends-snapshot.ts:333-339](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/trends-snapshot.ts#L333-L339)

相关词项保留相对值，日量字段为空。

```text
  const terms = {
    popular: snap.popular.map(r => ({ rank: r.rank, query: r.query, value: r.value, formattedValue: String(r.value), estDaily: null })),
    rising: snap.rising.map(r => {
      const formatted = r.formattedValue ?? (r.breakout ? 'Breakout' : `+${r.value}%`);
      return { rank: r.rank, query: r.query, value: r.value, formattedValue: formatted, breakout: r.breakout, estDaily: null };
    }),
    ...(snap.popular.length > 0 || snap.rising.length > 0 ? { note: RELATED_TABLES_NOTE } : {}),
```

**依据 5 · 作者声明**：[README.zh-CN.md:278-282](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/README.zh-CN.md#L278-L282)

作者给出校准范围及不同表的口径。

```text
`snapshot`、`ask --validate` 与 `compare --calibrate` 把词条与 MEKA 地区锚点放在同一个 0–100 尺度上，再按 `traffic = round(score ÷ anchorLevel × dailySearches)` 计算。这些是基于锚点的估算，不是 Google 实测搜索量；没有可用校准或锚点未通过可靠性门槛时，流量为 `null`。

全端（Library API、CLI、MCP、Apify Actor 与 dsh 插件）统一使用同一套 **MEKA v1 校准基线**（59 个 Google Ads Keyword Planner 锚点，覆盖 7 个地区，版本 `2026-11-19`；安装/首次启动自动同步一次，之后可通过 `gtfa baselines --sync` 或 dsh 设置页手动同步）。`trends_snapshot` 在未固定锚点且首轮超出量程时，会自动执行第二轮多档位换锚重试，成功时回填更准确的 `anchor` 与 `traffic`。

标定基线（包括 version 2 文件和用户提供的锚点行）只适用于 **Web、category 0**。CLI 使用其他 property 或分类过滤时仍可返回相对兴趣，`traffic` / `traffic7d` 对象继续存在，但其中的每日搜索量字段为 `null` 并附带说明；version 2 格式没有扩展。只有 Snapshot 的 Popular/Rising 行保留 `estDaily` 以兼容公开 schema，且它始终为 `null`：相关查询榜单是组内相对分值，与主词并不共享同一标尺（如需子词每日搜索量估算，请调用 `trends_compare(..., calibrate: true)`）；`rising[].value` 为 Google Trends 原始百分比增幅（`>= 5000` 显示 `"Breakout"`），不是搜索量。Ask 的相关词表不包含 `estDaily`。
```

#### 缺口

- 独立地区和日期的偏差没有统计
  **影响**：输出只可用于有限相对和量级判断
  **进一步探讨**：对可获得同口径公开计数的词回测偏差，记录失败锚点与区间

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 出口、费用和取消分别如何确认？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

配置默认 local，意味着请求由插件所在 Host 发出，仍需连接外部数据源。另可选择外部 Actor，执行前解析所需授权，无令牌时走错误信封，实际服务运行与本机历史分开记录。云端运行账本保留已得到的使用金额，缺失仍是未知。调用者取消会中止等待，若有运行 ID 且尚未读到终态，代码用单独期限向外部服务请求停止。远端请求失败会降级，某些状态按本地中止推导，看到界面取消不能直接推断云端已停止或账单归零。

真实试用只使用已获得许可的出口和公开数据。发生限流时暂停并按上游返回的可用时间或已有合规方式处理。无需为了得到一个结论切换未批准的出口或开启付费查询。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/cordis.patch.yml:1-5](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/dsh/cordis.patch.yml#L1-L5)

默认选择 local。

```text
- insert:
    - id: gtfa
      name: 'google-trends-for-agent'
      config:
        egress: local
```

**依据 2 · 源码核查**：[src/dsh.ts:380-391](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L380-L391)

按已配置 Actor 出口解析授权及执行。

<details>
<summary>查看原文（12行）</summary>

```text
    let result: Record<string, unknown>;
    if (current.egress !== 'local' && !overrides.transport) {
      const resolved = await oauth.resolveToken(current.apifyToken);
      if (!resolved.token) {
        const rejected = invalidInputEnvelope(resolved.message ?? 'Sign in with Apify to run an Actor query.');
        return { ...rejected, error: { ...rejected.error, code: resolved.code === 'network' ? 'NETWORK_ERROR' : 'INVALID_INPUT' } };
      }
      const actorId = current.egress === 'actor-public' ? GTFA_PUBLIC_ACTOR_ID : current.apifyActor ?? '';
      const actorEgress = current.egress as 'actor-public' | 'actor-own';
      result = await callActorTool(onDemand, {
        token: resolved.token, actorId,
        name: tool.name, input: queryInput, settings: executionSettings, egress: current.egress, signal, progress, started,
```

</details>

**依据 3 · 源码核查**：[src/dsh.ts:404-423](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L404-L423)

记录运行、查询来源与所取得的使用值。

<details>
<summary>查看原文（20行）</summary>

```text
          await new ActorRunStore(current.snapshotDir).record({
            runId: outcome.runId,
            actorId: outcome.actorId || actorId || null,
            egress: actorEgress,
            purpose: ctxMeta.purpose,
            ...(ctxMeta.round !== undefined ? { round: ctxMeta.round } : {}),
            ...(recordedAnchor ? { anchor: recordedAnchor } : {}),
            source: ctxMeta.source,
            tool: tool.name,
            terms: ctxMeta.terms,
            geo: ctxMeta.geo,
            time: ctxMeta.time,
            status: outcome.status,
            ...(outcome.toolStatus !== undefined ? { toolStatus: outcome.toolStatus } : {}),
            startedAt: outcome.startedAt,
            finishedAt: outcome.finishedAt,
            durationMs: outcome.durationMs,
            costUsd: outcome.usageUsd,
            queryRecordId: ctxMeta.queryRecordId ?? null,
          }).catch(() => {});
```

</details>

**依据 4 · 源码核查**：[src/dsh.ts:424-431](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L424-L431)

本地路径实际执行工具。

```text
        },
      });
      const observed = parseActorRuntime(row(result.meta).actorRuntime);
      if (actorId && observed && !row(result.meta).cached) void versionStatus.recordActorRuntime(actorId, observed);
    } else {
      result = await tool.execute(queryInput, { signal, settings: executionSettings });
    }
    return relative ? relativeDshResult(result, snapshot, filter.geo) : result;
```

**依据 5 · 源码核查**：[src/actor-on-demand.ts:210-238](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/actor-on-demand.ts#L210-L238)

远端结束请求、费用尝试和不能确认时的记录机制。

<details>
<summary>查看原文（29行）</summary>

```text
        ...(finalUsageUsd !== null ? { usageUsd: finalUsageUsd } : {}) };
    } catch (error) {
      if (callerSignal?.aborted) throw abortError(callerSignal);
      if (deadline.aborted) throw new GTrendsError('TRENDS_TIMEOUT', 'On-demand Actor run exceeded its deadline.');
      if (error instanceof GTrendsError) throw error;
      throw new GTrendsError('NETWORK_ERROR', 'Could not complete the on-demand Apify run.');
    } finally {
      if (runId && !terminal) {
        // Cancellation also stops cloud billing. A separate cleanup signal is
        // essential because the caller's signal may already be aborted.
        const aborted = await this.request(`/actor-runs/${encodeURIComponent(runId)}/abort?gracefully=false`, token, AbortSignal.timeout(10_000), 'POST', undefined, true)
          .then(res => row(res.data))
          .catch((): Record<string, unknown> => ({}));
        finalUsageUsd = parseUsage(aborted) ?? finalUsageUsd;
        finalStatus = callerSignal?.aborted || aborted.status === 'ABORTED'
          ? 'ABORTED'
          : deadline.aborted ? 'TIMED-OUT' : 'ERROR';
      }
      if (runId && finished) {
        await Promise.resolve(finished({
          runId,
          actorId,
          status: finalStatus,
          startedAt: new Date(runStartedMs).toISOString(),
          finishedAt: new Date().toISOString(),
          durationMs: Math.max(0, Date.now() - runStartedMs),
          usageUsd: finalUsageUsd,
          toolStatus: finalToolStatus,
        })).catch(() => {});
```

</details>

#### 缺口

- 没有实际服务使用记录、费用和取消回读
  **影响**：不能验证无副作用或实际单次成本
  **进一步探讨**：有明确服务授权时独立回读该次服务终态和账单

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 留存和重复查询会怎样影响审计？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

工具执行后尝试把输入、输出、来源和相关 Actor ID 收进本地历史。写入失败只对结果附警告，因此看到有效数据并不保证留有可重放证据。查询历史在配置的快照目录下单独记录；按目录序列化同进程队列，源代码限定历史条数。外部任务的记账另有记录，查已保存内容并不等同再向上游请求，清理本地列表不会撤出已经交给外部服务的请求或终止实际云任务。运营上应明确保存的数据、使用的工作目录与留存边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh.ts:509-525](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L509-L525)

查询结果与 Actor 运行记录的链接及历史失败告警。

<details>
<summary>查看原文（17行）</summary>

```text
      } : undefined;
      const retry = row(row(result.meta).calibrationRetry);
      const primaryId = row(result.meta).cached ? undefined : row(result.meta).actorRunId;
      const volumeRuns = actorIds.filter(id => id !== primaryId).map(id => ({
        actorRunId: id, createdAt: new Date(startedAt).toISOString(),
        costUsd: retry.actorRunId === id && typeof retry.actorUsageUsd === 'number' ? retry.actorUsageUsd : null,
      }));
      const record = await new QueryHistoryStore(current.snapshotDir).save({ tool: tool.name, input, result, source, singleVolume: singleVolumeStats, volumeRuns, egress: current.egress, defaultGeo: current.geo, startedAt });
      if (actorIds.length) {
        await new ActorRunStore(current.snapshotDir).linkQuery(actorIds, record.id).catch(() => {});
      }
      const meta = result.meta && typeof result.meta === 'object' ? result.meta as Record<string, unknown> : {};
      result = { ...result, meta: { ...meta, queryRecordId: record.id } };
    } catch {
      const meta = result.meta && typeof result.meta === 'object' ? result.meta as Record<string, unknown> : {};
      result = { ...result, meta: { ...meta, warnings: [...(Array.isArray(meta.warnings) ? meta.warnings : []), 'Local query history could not be saved.'] } };
    }
```

</details>

**依据 2 · 源码核查**：[src/query-history.ts:11-13](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/query-history.ts#L11-L13)

历史条数常量。

```text
export const HISTORY_LIMIT = 1000;
const ID = /^[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}$/;
const object = (v: unknown): Record<string, unknown> => v !== null && typeof v === 'object' && !Array.isArray(v) ? v as Record<string, unknown> : {};
```

**依据 3 · 源码核查**：[src/query-history.ts:43-70](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/query-history.ts#L43-L70)

在配置目录维护与读取本地记录。

<details>
<summary>查看原文（28行）</summary>

```text
/** Local query journal, separate from the calibration/cache store. No user paths are accepted by its API. */
export class QueryHistoryStore {
  readonly directory: string;
  constructor(snapshotDir: string) { this.directory = resolve(snapshotDir, '.query-history'); }

  private serial<T>(operation: () => Promise<T>): Promise<T> {
    const previous = queues.get(this.directory) ?? Promise.resolve();
    const task = previous.catch(() => {}).then(operation);
    queues.set(this.directory, task);
    void task.finally(() => { if (queues.get(this.directory) === task) queues.delete(this.directory); }).catch(() => {});
    return task;
  }
  private async entries(includeVolume = false): Promise<QueryRecord[]> {
    let names: string[];
    try { names = await readdir(this.directory); }
    catch (error) { if ((error as NodeJS.ErrnoException).code === 'ENOENT') return []; throw error; }
    const files = new Set(names);
    const metadata = names.filter(name => name.endsWith('.meta.json') && ID.test(name.slice(0, -10)));
    const rows: Array<QueryRecord | null> = [];
    for (let offset = 0; offset < metadata.length; offset += 32) {
      rows.push(...await Promise.all(metadata.slice(offset, offset + 32).map(async name => {
        try {
          const record = JSON.parse(await readFile(join(this.directory, name), 'utf8')) as QueryRecord;
          if (record?.id !== name.slice(0, -10) || !Array.isArray(record.terms) || !Number.isFinite(Date.parse(record.createdAt))) return null;
          if (!includeVolume || !files.has(record.id + VOLUME_SUFFIX)) return record;
          const checks = await this.volumeChecks(record.id);
          const volumeRuns = checks.filter(check => check.actorRunId).map(({ actorRunId, costUsd, createdAt }) => ({ actorRunId, costUsd, createdAt }));
          const checkedVolume = extractDailyVolume({}, checks);
```

</details>

**依据 4 · 作者声明**：[README.zh-CN.md:232-236](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/README.zh-CN.md#L232-L236)

作者区分本地历史、缓存、外部运行和账单。

```text
查询统一输入 1–5 个关键词，用逗号分隔并自动选择工具。多词使用同一批数据、一次按需 Actor 运行，有空位时把校准锚点一并带上。当前适配器使用 Classic Explore 的五项对比接口；Google 的[新版 Explore 页面支持更多对比组](https://support.google.com/trends/answer/4359550?hl=en)。5 个关键词占满当前适配器的本批对比项，此时需其中已有本地区的已知锚点，才能同批估算搜索量；没有可用校准时如实留空。页面显示实际运行阶段和已用时间；切到其他 dsh 页面后，草稿、进行中的请求和结果都会保留。点击「取消」可停止请求；关闭或刷新浏览器、卸载插件会取消请求。

Host 将最近 1,000 次手动和 Agent 调用（包含失败及结果副本）保存在 `<snapshotDir>/.query-history`。回看和刷新记录不会重新查询。可确认清理单条、所选或全部记录，统计随之变化；查询缓存、Apify 运行和账单独立保留。Actor 费用只展示关联运行实际返回的金额，缺失时保持未知。打开页面不会启动 Actor，也不会在后台持续取数。

相对 `snapshotDir` / `chartDir` 路径以启动 `dsh web` 的目录（cwd）为基准；图表默认写入 `<cwd>/.gtfa/charts/`。
```

#### 缺口

- 未在多 Host 和异常写入场景复查本地历史
  **影响**：不能确认每次查询都有完整审计记录
  **进一步探讨**：在一次合成查询后回查试用目录与记录摘要，验证断开的退路

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么用户场景值得试，如何证明相对增量？

**研究主题**：采用判断、新假设与验证

#### 完整回答

重复检索公开词的研究人员可从一个国家和短窗口的对照试起，用两到三个词确认同批曲线、指定输入与结果语义。先留意样本时间和过滤字段。若没有可用锚点，只使用相对变化，说明缺绝对量；遇限流、支付或外部传输未批准时停止，改用官方可访问的查询页面和人工保存。没有可信绝对基线或目标是采购、投放预算等时，不把这类估算设成单一决策依据。

可以尝试给每个出图结果额外绑定实际出口、校准状态、基线版本与留存 ID。用相同公开词和同口径基准比较官方页面抄录、现有结构化结果与显式标记三种方式，记录上下游无法区分相对和绝对的错误、重复请求次数、读入时间。若不能改善这些指标，原手工流程即可满足任务。

#### 证据与依据

**依据 1 · 源码核查**：[src/calibration.ts:110-128](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/calibration.ts#L110-L128)

带估算单位和弱锚说明，可作为校准回执起点。

<details>
<summary>查看原文（19行）</summary>

```text
  const ratio = anchorUsable ? round2(termAverageScore / anchorLevel) : null;
  const traffic: TrafficEstimate = {
    unit: 'searches/day',
    average: trafficAverage,
    latest: trafficLatest,
    settledLatest: trafficSettledLatest,
    peak: trafficPeak,
    low: trafficAverage === null || tolerance === null ? null : round(trafficAverage * (1 - tolerance)),
    high: trafficAverage === null || tolerance === null ? null : round(trafficAverage * (1 + tolerance)),
    gapCount,
  };
  const warning = weakAnchor ? ANCHOR_WEAK_WARNING : undefined;
  const geoLabel = opts.filter.geo || 'Worldwide';
  const note = daily === null
    ? `No calibration for geo ${geoLabel}; traffic fields are null`
    : weakAnchor
      ? `${ANCHOR_WEAK_WARNING} (${anchorNonzeroCount}/${anchorSampleCount} non-gap anchor points nonzero, level ${round2(anchorLevel)})`
      : anchorUsable
        ? 'Anchor calibration estimate; not measured volume'
```

</details>

**依据 2 · 源码核查**：[src/dsh.ts:509-525](https://github.com/meka-im/google-trends-for-agent/blob/899b98fadf35ec7619dc13bcadffc4a7666a250c/src/dsh.ts#L509-L525)

调用结果与历史 ID 的关联为审阅提供入口。

<details>
<summary>查看原文（17行）</summary>

```text
      } : undefined;
      const retry = row(row(result.meta).calibrationRetry);
      const primaryId = row(result.meta).cached ? undefined : row(result.meta).actorRunId;
      const volumeRuns = actorIds.filter(id => id !== primaryId).map(id => ({
        actorRunId: id, createdAt: new Date(startedAt).toISOString(),
        costUsd: retry.actorRunId === id && typeof retry.actorUsageUsd === 'number' ? retry.actorUsageUsd : null,
      }));
      const record = await new QueryHistoryStore(current.snapshotDir).save({ tool: tool.name, input, result, source, singleVolume: singleVolumeStats, volumeRuns, egress: current.egress, defaultGeo: current.geo, startedAt });
      if (actorIds.length) {
        await new ActorRunStore(current.snapshotDir).linkQuery(actorIds, record.id).catch(() => {});
      }
      const meta = result.meta && typeof result.meta === 'object' ? result.meta as Record<string, unknown> : {};
      result = { ...result, meta: { ...meta, queryRecordId: record.id } };
    } catch {
      const meta = result.meta && typeof result.meta === 'object' ? result.meta as Record<string, unknown> : {};
      result = { ...result, meta: { ...meta, warnings: [...(Array.isArray(meta.warnings) ? meta.warnings : []), 'Local query history could not be saved.'] } };
    }
```

</details>

#### 缺口

- 没有这种对照实验的数据
  **影响**：不能声称取证成本或运营效果改善
  **进一步探讨**：同一词组使用同一范围对照详细回执和人工记录

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
