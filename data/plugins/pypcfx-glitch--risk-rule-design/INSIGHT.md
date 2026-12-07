# 风控规则设计

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[89dff51](https://github.com/pypcfx-glitch/risk-rule-design/tree/89dff5161873917548ae28c1b1cb5f36f2f817fd)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/pypcfx-glitch/risk-rule-design) [![npm 30d 120](https://img.shields.io/static/v1?label=npm+30d&message=120&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-risk-rule-design) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-risk-rule-design)
<!-- END META -->

> **功能**：在 DSH 对本地样本做质检、查找单规则和并行组合，并生成 HTML 报告与快照。

> **亮点**：[Q01](#research-q01) 规则组合可重复计算并按同一指标预算比较。

> **主要限制**：[Q02](#research-q02) 选择与评估同源会有乐观偏差，必须做样本外对照。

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
  - [Q01 · 规则候选怎样由一个 CSV 找到？](#detail-section-11)
  - [Q02 · 同一数据的高分能证明部署收益吗？](#detail-section-12)
  - [Q03 · 什么输出够审阅和恢复？](#detail-section-13)
  - [Q04 · 什么条件下试用有意义？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要离线比较脱敏规则候选的数据人员。

逐组人工计算命中、漏报和组合覆盖。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 组合 | 统一比较研究候选 | 样本内结果 |
| 报告 | 独立留档 | 同时核对 JSON |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 及本地 CSV | 必要 | 质检和候选计算 | 进行人工统计 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 质检 | 使用者筛查变量和目标 | 记录样本范围 |
| 复算 | 人工抽查样本外 | 无法对齐则不采用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初试 | 合成样本和本机 | 准备输入与标签 | 无耗时 |
| 持续 | 文本和模型资源 | 审阅差异 | 未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 候选 | 预算和多指标作筛选 | 样本外效能 |

> **思考**：[Q02](#research-q02) 选择与评估同源会有乐观偏差，必须做样本外对照。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 规则组合可重复计算并按同一指标预算比较。

[Q02](#research-q02) 组合率是 OR 覆盖，性能是对该批样本的评价。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 选择与评估同源会有乐观偏差，必须做样本外对照。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 使用有已知标签规律的合成数据，人工复算。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持计算与报告路径，未验证真实统计效果。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/engine.js、src/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 v1.0.2 的样本质检、评分约束与报告交付；未执行代码，不评价真实信贷、交易或个人决策。
- 下一步：核对样本、阈值、报告、快照和独立统计。

**分析版本**

- **仓库**：[pypcfx-glitch/risk-rule-design](https://github.com/pypcfx-glitch/risk-rule-design)
- **版本号**：1.0.2（[固定提交 89dff51](https://github.com/pypcfx-glitch/risk-rule-design/tree/89dff5161873917548ae28c1b1cb5f36f2f817fd)）
- **版本日期**：2026-08-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证在报告区分探索与独立验收，能否减少误用。

核对样本、阈值、报告、快照和独立统计。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 82 | 69 | 6 | — |
| .md | source | 1 | 159 | — | — | 1297 |
| .js | source | 3 | 1815 | 1578 | 125 | — |
| .mjs | test | 3 | 254 | 209 | 16 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/pypcfx-glitch/risk-rule-design/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/pypcfx-glitch/risk-rule-design/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/pypcfx-glitch/risk-rule-design/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在已脱敏的历史样本里探查阈值组合时，怎样复核样本内结果并识别在新数据上可能失败的规则？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 规则候选怎样由一个 CSV 找到？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主工具读取本地样本，提交目标列与候选变量，并提供缺失和重复等质量信息。规则组合用 OR 合并命中，需满足覆盖预算和最低提升，再按 F1 或指定目标选优。和手工遍历多个阈值相比，这里能按同一命中定义计算候选。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:140-159](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/index.js#L140-L159)

样本概况和自动排除结果。

<details>
<summary>查看原文（20行）</summary>

```text
    const dataset = await loadDataset(args.dataset)
    const profile = profileDataset(dataset, args.target, { features: args.features, exclude: args.exclude })
    return {
      summary: {
        datasetPath: resolve(args.dataset),
        rows: profile.n,
        columnsTotal: profile.columns.length + 1,
        target: profile.target,
        targetMissingRows: profile.targetMissingRows,
        duplicateRows: profile.duplicateRows,
        featureCount: profile.requestedFeatures.length,
      },
      y: { column: profile.target, badCount: profile.y.badCount, goodCount: profile.y.goodCount, badRate: profile.y.badRate },
      columns: profile.columns.map((c) => ({
        name: c.name, type: c.type, missingRate: c.missingRate, cardinality: c.cardinality, dropReason: c.dropReason || '',
      })),
      recommendedFeatures: profile.requestedFeatures,
      autoExcluded: profile.autoExcluded,
      excludedByUser: profile.excludedByUser,
      issues: profile.issues,
```

</details>

**依据 2 · 源码核查**：[src/engine.js:471-499](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/engine.js#L471-L499)

命中按 OR 合并并比较 F1、提升和预算。

<details>
<summary>查看原文（29行）</summary>

```text
function evaluateSet(masks, yBad, n, b0) {
  const acc = new Bits(n)
  for (const m of masks) acc.orInPlace(m)
  const hit = acc.count()
  const badHit = acc.andCount(yBad)
  const h = hit / n
  const badRateHit = hit > 0 ? badHit / hit : 0
  const lift = badRateHit / b0
  return { hit, h, badHit, badRateHit, lift, acc }
}

/** F1 = 2·P·R/(P+R)：精准率与召回率最平衡且都大的指标 */
function f1Score(p, r) {
  if (p <= 0 || r <= 0) return 0
  return 2 * p * r / (p + r)
}

function makeComparator(objective, opts) {
  const budget = opts.hitRateBudget
  const minLift = opts.minLift
  // 基础约束（集合级）：命中率预算 + 最小 Lift
  const ok = (r) => r.hit > 0 && r.h <= budget && r.lift >= minLift
  const cmp = (a, b) => { // 返回 true 表示 a 优于 b（组合择优；top_lift 有独立逻辑）
    if (objective === 'f1') {
      // 默认：精准率与召回率最平衡且都大（F1 最大）；并列取 lift 更大、命中率更小
      const fa = f1Score(a.precision, a.recall), fb = f1Score(b.precision, b.recall)
      if (Math.abs(fa - fb) > 1e-9) return fa > fb
      if (Math.abs(a.lift - b.lift) > 1e-9) return a.lift > b.lift
      return a.h < b.h
```

</details>

#### 缺口

- 未用合成样本验算。
  **影响**：无法保证每种列形状或异常值处理正确。
  **进一步探讨**：用手算几组命中和漏报。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同一数据的高分能证明部署收益吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

条件中的覆盖率、区分度和 F1 根据传入数据计算。变量和阈值也从同一批候选寻找，当前分数只能帮助研究备选规则。应另取时间切片或独立样本，核对标签、数据泄漏及数据覆盖；不同误判代价和群体影响也需要各自观察。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine.js:471-510](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/engine.js#L471-L510)

比较同批样本命中及不同优化目标。

<details>
<summary>查看原文（40行）</summary>

```text
function evaluateSet(masks, yBad, n, b0) {
  const acc = new Bits(n)
  for (const m of masks) acc.orInPlace(m)
  const hit = acc.count()
  const badHit = acc.andCount(yBad)
  const h = hit / n
  const badRateHit = hit > 0 ? badHit / hit : 0
  const lift = badRateHit / b0
  return { hit, h, badHit, badRateHit, lift, acc }
}

/** F1 = 2·P·R/(P+R)：精准率与召回率最平衡且都大的指标 */
function f1Score(p, r) {
  if (p <= 0 || r <= 0) return 0
  return 2 * p * r / (p + r)
}

function makeComparator(objective, opts) {
  const budget = opts.hitRateBudget
  const minLift = opts.minLift
  // 基础约束（集合级）：命中率预算 + 最小 Lift
  const ok = (r) => r.hit > 0 && r.h <= budget && r.lift >= minLift
  const cmp = (a, b) => { // 返回 true 表示 a 优于 b（组合择优；top_lift 有独立逻辑）
    if (objective === 'f1') {
      // 默认：精准率与召回率最平衡且都大（F1 最大）；并列取 lift 更大、命中率更小
      const fa = f1Score(a.precision, a.recall), fb = f1Score(b.precision, b.recall)
      if (Math.abs(fa - fb) > 1e-9) return fa > fb
      if (Math.abs(a.lift - b.lift) > 1e-9) return a.lift > b.lift
      return a.h < b.h
    }
    if (objective === 'max_lift') {
      if (Math.abs(a.lift - b.lift) > 1e-9) return a.lift > b.lift
      return a.h < b.h
    }
    if (objective === 'min_hit') {
      if (Math.abs(a.h - b.h) > 1e-9) return a.h < b.h
      return a.lift > b.lift
    }
    // composite：lift × (1 - h)，兼顾「通过率减少越小越好 且 lift 越高越好」
    const sa = a.lift * (1 - a.h), sb = b.lift * (1 - b.h)
```

</details>

**依据 2 · 源码核查**：[src/index.js:311-319](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/index.js#L311-L319)

返回已有候选与质量字段。

```text
    return {
      summary: { dataset: resolve(args.dataset), rows: profile.n, target: args.target, featuresUsed: features },
      final: mining.final,
      singleRules: mining.singleRules,
      combos: mining.combos,
      selection: mining.selection,
      prCurve: mining.prCurve,
      consideredCandidates: mining.consideredCandidates,
      options: mining.options,
```

#### 缺口

- 未见独立测试样本和真实审核结果。
  **影响**：无法推断生产稳定或公平性。
  **进一步探讨**：在独立合成片段复算并确认候选来自训练片段。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么输出够审阅和恢复？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

报告可生成独立 HTML 和 JSON 快照，先写 HTML 再写 JSON。目录或第二次写入失败可能只留下部分产物，故同时核对文件、样本数和绘图结果。合格成本包括数据清理、指标复核和保存访问权限；无需将真实业务数据交给试验。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:294-319](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/index.js#L294-L319)

报告、快照写入和模型回执。

<details>
<summary>查看原文（26行）</summary>

```text
    }
    let report = { generated: false, path: '', basename: '' }
    let snap = { path: '', savedAt: '' }
    if (args.generateReport !== false) {
      const dir = await reportDirOf(args.reportDir, args.dataset)
      const ts = timestamp()
      const htmlPath = join(dir, `risk_rule_report_${ts}.html`)
      const snapPath = join(dir, `risk_rule_mining_${ts}.json`)
      await mkdir(dir, { recursive: true })
      await writeFile(htmlPath, buildReport({
        profile: stripProfile(profile), mining,
        meta: { ...snapshot.meta, generatedAt: ts },
      }), 'utf8')
      await writeFile(snapPath, JSON.stringify(snapshot, null, 2), 'utf8')
      report = { generated: true, path: htmlPath, basename: basename(htmlPath) }
      snap = { path: snapPath, savedAt: ts }
    }
    return {
      summary: { dataset: resolve(args.dataset), rows: profile.n, target: args.target, featuresUsed: features },
      final: mining.final,
      singleRules: mining.singleRules,
      combos: mining.combos,
      selection: mining.selection,
      prCurve: mining.prCurve,
      consideredCandidates: mining.consideredCandidates,
      options: mining.options,
```

</details>

**依据 2 · 源码核查**：[src/index.js:428-450](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/index.js#L428-L450)

工具注册依赖 DSH 服务。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx) {
  const tools = ctx.get('tools')
  if (tools === undefined) {
    ctx.logger?.warn?.('[risk-rule-design] tools 服务不可用，跳过工具注册')
  } else {
    for (const def of [profilingDef, miningDef, reportDef]) {
      tools.register(def)
      ctx.logger?.info?.(`[risk-rule-design] 已注册工具 ${def.name}`)
    }
  }

  const skills = ctx.get('skills')
  if (skills === undefined) {
    ctx.logger?.warn?.('[risk-rule-design] skills 服务不可用，跳过技能注册')
  } else {
    skills.register({
      name: SKILL_NAME,
      description: SKILL_DESCRIPTION,
      whenToUse: SKILL_WHEN_TO_USE,
      content: SKILL_CONTENT,
      // 加载时 validateDefinition 要求 source 为字符串（runtime 技能固定为 'runtime'），
      // 缺失会导致技能出现在目录中、加载内容时报 "loaded skill ... source must be a string"
      source: 'runtime',
```

</details>

#### 缺口

- 未验证部分写入后恢复。
  **影响**：不能由 HTML 已存在推定快照也合格。
  **进一步探讨**：检查合成样本的两份文件。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么条件下试用有意义？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先用随机合成标签做负面样例，再用含已知信号的数据测试候选发现。手动作原参考，记录规则重现、样本外结果和审核负担。不能独立复算时只保留人工分析。待验方向是在报告并列区分样本内选优与独立样本验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine.js:488-510](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/engine.js#L488-L510)

明确指标选择和取舍。

<details>
<summary>查看原文（23行）</summary>

```text
function makeComparator(objective, opts) {
  const budget = opts.hitRateBudget
  const minLift = opts.minLift
  // 基础约束（集合级）：命中率预算 + 最小 Lift
  const ok = (r) => r.hit > 0 && r.h <= budget && r.lift >= minLift
  const cmp = (a, b) => { // 返回 true 表示 a 优于 b（组合择优；top_lift 有独立逻辑）
    if (objective === 'f1') {
      // 默认：精准率与召回率最平衡且都大（F1 最大）；并列取 lift 更大、命中率更小
      const fa = f1Score(a.precision, a.recall), fb = f1Score(b.precision, b.recall)
      if (Math.abs(fa - fb) > 1e-9) return fa > fb
      if (Math.abs(a.lift - b.lift) > 1e-9) return a.lift > b.lift
      return a.h < b.h
    }
    if (objective === 'max_lift') {
      if (Math.abs(a.lift - b.lift) > 1e-9) return a.lift > b.lift
      return a.h < b.h
    }
    if (objective === 'min_hit') {
      if (Math.abs(a.h - b.h) > 1e-9) return a.h < b.h
      return a.lift > b.lift
    }
    // composite：lift × (1 - h)，兼顾「通过率减少越小越好 且 lift 越高越好」
    const sa = a.lift * (1 - a.h), sb = b.lift * (1 - b.h)
```

</details>

**依据 2 · 源码核查**：[src/index.js:300-319](https://github.com/pypcfx-glitch/risk-rule-design/blob/89dff5161873917548ae28c1b1cb5f36f2f817fd/src/index.js#L300-L319)

结果可留档供复核。

<details>
<summary>查看原文（20行）</summary>

```text
      const htmlPath = join(dir, `risk_rule_report_${ts}.html`)
      const snapPath = join(dir, `risk_rule_mining_${ts}.json`)
      await mkdir(dir, { recursive: true })
      await writeFile(htmlPath, buildReport({
        profile: stripProfile(profile), mining,
        meta: { ...snapshot.meta, generatedAt: ts },
      }), 'utf8')
      await writeFile(snapPath, JSON.stringify(snapshot, null, 2), 'utf8')
      report = { generated: true, path: htmlPath, basename: basename(htmlPath) }
      snap = { path: snapPath, savedAt: ts }
    }
    return {
      summary: { dataset: resolve(args.dataset), rows: profile.n, target: args.target, featuresUsed: features },
      final: mining.final,
      singleRules: mining.singleRules,
      combos: mining.combos,
      selection: mining.selection,
      prCurve: mining.prCurve,
      consideredCandidates: mining.consideredCandidates,
      options: mining.options,
```

</details>

#### 缺口

- 没有真实生产证据。
  **影响**：建议限于离线探索。
  **进一步探讨**：独立团队以同样指标盲审。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
