# DSH CUA Turbo

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[86c9c05](https://github.com/howtomakeaname/dsh-cua-turbo/tree/86c9c05f777438dacb00210996091431c24b98db)

<!-- BEGIN META -->
[![GitHub ★ 169](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=169&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/howtomakeaname/dsh-cua-turbo) [![npm 30d 625](https://img.shields.io/static/v1?label=npm+30d&message=625&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cua-turbo) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cua-turbo)
<!-- END META -->

> **功能**：在授权窗口中批量处理重复表单与核对任务，也可按模型逐步生成的指令操作桌面。

> **亮点**：重复核对可共享菜单路径和目标字段，动态任务还能边生成边读取步骤。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：首次输入提前仍可能整轮更慢。已发送也可能尚未保存，停止后应按项回查。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 首个输入更早就能更快完成核对吗？](#detail-section-11)
  - [Q02 · 批量与流式输入是同一条路径吗？](#detail-section-12)
  - [Q03 · 收到输入确认后，哪一步才算完成？](#detail-section-13)
  - [Q04 · 哪些窗口值得试用？](#detail-section-14)
  - [Q05 · 把回执缺失单列能否减少误报？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在同一测试窗口核对多个条目的相同字段。

逐次调用内置电脑工具或手工打开每个对话框。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 批量核对 | 共享字段和菜单路径 | 要求可识别控件 |
| 动态规划 | 逐步解析模型指令 | 需模型与窗口授权 |
| 结果检查 | 按项记录匹配 | 不能证明已持久化 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 本地 DSH 与 Node 22 起 | 是 | 承载工具 | 停止操作 |
| 桌面通道 | 是 | 观察与输入 | 核查锁屏和权限 |
| 模型 | 动态规划需要 | 生成步骤 | 保留人工核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 使用者隔离未登录窗口 | 只留合成数据 |
| 观察 | 确认通道和标签 | 不匹配就停 |
| 复核 | 对照每个字段 | 不明项人工检查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试窗口 | 准备副本 | 耗时未知 |
| 持续 | 模型调用 | 审批与检查 | 费用未测 |
| 恢复 | 副本重建 | 回读已处理行 | 无自动回滚 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 减少交接 | 同类项合成计划 | 真实任务耗时 |
| 回读 | 记录每项状态 | 实际保存率 |

> **思考**：首次输入提前仍可能整轮更慢。已发送也可能尚未保存，停止后应按项回查。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：重复核对可共享菜单路径和目标字段，动态任务还能边生成边读取步骤。[Q01](#research-q01) [Q02](#research-q02)

批量读写约束和步骤回读可复用，窗口变化和跨 Agent 并发仍需额外协调。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

首次输入提前仍可能整轮更慢。已发送也可能尚未保存，停止后应按项回查。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在无敏感信息的隔离窗口查通道状态，再核对两条模拟记录。出现不明输入就停止并人工逐条检查。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认源码路径，基准来自作者其他开发批次，本版效果未测。

- 已检查：作者 README、包清单、源码路径 README.md、BENCHMARK.md、src/workflow.js、package.json、cordis.patch.yml、src/plugin.js、src/dsh.js、src/run.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查普通本机工具和重复对话框分支。没有执行插件、语音、PTC、桌面输入或模型请求。
- 下一步：用同一清单计入审批和人工复核时间，逐条比对独立真值。[Q05](#research-q05)

**分析版本**

- **仓库**：[howtomakeaname/dsh-cua-turbo](https://github.com/howtomakeaname/dsh-cua-turbo)
- **版本号**：0.3.0（[固定提交 86c9c05](https://github.com/howtomakeaname/dsh-cua-turbo/tree/86c9c05f777438dacb00210996091431c24b98db)）
- **版本日期**：2026-12-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

逐行突出缺失回执可能减少误报完成，仍待对照。[Q05](#research-q05)

用同一清单计入审批和人工复核时间，逐条比对独立真值。[Q05](#research-q05)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 1739 | — | — | 36276 |
| .js | source | 53 | 5852 | 5399 | 203 | — |
| .js | test | 25 | 4087 | 3831 | 16 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/howtomakeaname/dsh-cua-turbo/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/howtomakeaname/dsh-cua-turbo/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/howtomakeaname/dsh-cua-turbo/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：CUA Turbo 能否让多项核对更快且不牺牲结果可信度？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 首个输入更早就能更快完成核对吗？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

经常在同一应用核对多行数据的人，逐行调用内置工具会反复等待观察和计划。把相同字段的读取编成一组，能少做外层交接，但还要确认每一行取值，并且原记录保持不变。作者报告四类任务中双方各过 3/8，插件首输入中位数从 4.35 秒缩到 2.55 秒，包含失败的整轮反而由 22.86 秒增至 30.35 秒。另批办公测试插件通过比例较高，也有误报。这些批次版本和数据不同，不能合并为本版速度保证。单次简单检查用原工具即可。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:55-56](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/README.md#L55-L56)

作者给出清单核查和跨窗口任务。

```text
- **批量核对**　在测试窗口中逐条核对这六个项目的网址。只列出与清单不符的项，不要修改。
- **跨窗口对账**　按订单号核对两份报表，把缺失记录和金额差异写进已打开的交接单，保留原始报表。
```

**依据 2 · 作者声明**：[BENCHMARK.md:9-19](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/BENCHMARK.md#L9-L19)

作者保留失败与不同批次的计时差异。

<details>
<summary>查看原文（11行）</summary>

```text
**四类任务**中，DSH 内置 CUA 和 DSH-SkyDive 均通过 3/8。插件的首次输入提交中位数从内置的 4.35 秒降到 2.55 秒，包含失败的整轮中位数从 22.86 秒升到 30.35 秒。双方共同通过的两份清单用时从 16.10 秒降到 6.07 秒。另一次先激活办公窗口的对照中，内置通过 3/4，插件通过 2/4。[逐次结果、误报与窗口焦点](https://github.com/howtomakeaname/dsh-cua-turbo/blob/main/bench/scenarios/README.md)

[同一时期的候选版](https://github.com/howtomakeaname/dsh-cua-turbo/blob/main/bench/scenarios/README.md#本地候选版复测)复用上述数据，单独复测通过 7/8。办公场景先激活应用，另有一次演示文稿超时。此轮没有同步重跑内置组，不能用于估算相对提升。

**同一开发版的 20 次办公实测**使用了两套新的业务数据，内置通过 5/10，Skydive 通过 9/10。两组各有一次误报完成。双方都通过的 5 对全部来自双窗口，Skydive 首次输入提前 1.73 秒，整轮节省 4.63 秒，降幅 28.9%。三项均为逐对计算后的中位数。[逐次记录、输入间隔与保存核验](https://github.com/howtomakeaname/dsh-cua-turbo/blob/main/bench/office/fresh.md)

**另录的 6 个会话**复用了其中一套数据。双方都写对 13/13 项。Skydive 对账快 16.43 秒，审计快 11.35 秒，但迁移书签时超出调用上限，严格通过 2/3，内置通过 3/3。[分任务计时与本地回放方法](https://github.com/howtomakeaname/dsh-cua-turbo/blob/main/bench/office/fresh.md#另录的三组办公对照)

## 不同批次的表现

各批次使用不同开发版本或业务数据，分开列出。整轮速度只比较同一数据下双方都严格通过的任务。失败和超限保留在通过率中。
```

</details>

**依据 3 · 作者声明**：[BENCHMARK.md:83-87](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/BENCHMARK.md#L83-L87)

双窗口组基于开发版，未计人工审批。

```text
## 双窗口实验环境与计时

- 2026-12-16，macOS arm64，Node.js 22，DSH 0.3.0-rc.2，官方 `deepseek-flash`，关闭推理，使用静态虚拟指针。两组使用隔离的真实应用和合成数据。
- 使用 [14239f1](https://github.com/howtomakeaname/dsh-cua-turbo/commit/14239f1) 打包的开发版。npm 0.2.0 和后续的整篇替换修复均未参与本组测试。
- 从提交请求计时至首次原生输入和完整回复。模型、工具及相关等待计入耗时。应用启动、环境初始化、人工审批及独立评分不计时。每次最多 36 次外层调用、60 次模型请求、120 秒。
```

**依据 4 · 源码核查**：[src/workflow.js:51-73](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/workflow.js#L51-L73)

共享字段编成逐项对话框计划。

<details>
<summary>查看原文（23行）</summary>

```text
function dialogs(items, path, submit, read) {
  if (!list(items).length || items.length > 6 || !list(path).length) throw new Error('Use 1..6 items and a shared path')
  const button = clean(submit).trim()
  const labels = list(read).map(name => clean(name).trim())
  if (read !== undefined && (!labels.length || new Set(labels).size !== labels.length ||
    !/^(cancel|取消)$/i.test(button))) throw new Error('Reading dialogs requires unique fields and Cancel or 取消')
  const names = new Set(), receipts = new Set()
  return items.flatMap(item => {
    if (!item || Object.keys(item).some(k => !['menu', 'fields', 'until'].includes(k))) throw new Error('Invalid dialog item')
    const name = clean(item.menu).trim()
    if (names.has(name.toLowerCase())) throw new Error('Duplicate menu')
    names.add(name.toLowerCase())
    let receipt = null
    if (labels.length) {
      if (item.fields !== undefined || item.until !== undefined) throw new Error('Cannot mix dialog reads and writes')
    } else {
      receipt = clean(item.until).trim()
      if (!list(item.fields).length || receipts.has(receipt.toLowerCase())) throw new Error('Each update needs fields and a distinct receipt')
      receipts.add(receipt.toLowerCase())
    }
    const plan = compile({ op: 'apply', menu: name, path, fields: item.fields }).plan
    return [plan, ...labels.map(label => 'read-field ' + label), 'end-dialog ' + JSON.stringify([button, receipt])]
  }).join('\n')
```

</details>

#### 缺口

- 没有本提交含人工审批的配对试验。
  **影响**：不能承诺总时间更短。
  **进一步探讨**：用合成清单记录正确项和总用时。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 批量与流式输入是同一条路径吗？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

根补丁直接装入 JavaScript，要求 tools 和 agents，本机 Agent 才能执行，另有可选技能。已知标签时，批量读取要求字段唯一并用取消按钮，拒绝混写。写入项则需要独立回执，最后编成 act 计划。动态任务另需模型，驱动将窗口观察与目标交给流式规划器，执行器逐步解码。两者依赖底层桌面工具与目标窗口。每个 Agent 同时只运行一项，合并停止信号与两分钟超时；这无法替代不同 Agent 之间的窗口协调。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:30-40](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/package.json#L30-L40)

根导出与文件范围。

<details>
<summary>查看原文（11行）</summary>

```text
  "main": "./src/plugin.js",
  "exports": {
    ".": "./src/plugin.js",
    "./ptc": "./src/ptc.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "files": [
    "src",
    "SKILL.md",
    "cordis.patch.yml",
```

</details>

**依据 2 · 源码核查**：[package.json:59-63](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/package.json#L59-L63)

指定补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

**依据 3 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/cordis.patch.yml#L1-L3)

挂载插件。

```text
- insert:
    - id: cua-flow
      name: dsh-cua-turbo
```

**依据 4 · 源码核查**：[src/plugin.js:14-14](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/plugin.js#L14-L14)

强依赖。

```text
export const inject = ['tools', 'agents']
```

**依据 5 · 源码核查**：[src/plugin.js:156-168](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/plugin.js#L156-L168)

本机限制与技能注册。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.inject(['skills'], scope => {
    scope.skills.register({ name: 'cua-flow', provider: name, source: 'runtime',
      description: 'Stream desktop actions, watch a window and verify a multi-step UI task with cua_flow.',
      content: readFileSync(new URL('../SKILL.md', import.meta.url), 'utf8') })
  })
  ctx.tools.register({
    name: 'cua_flow', parameters: schema, output: { schema: {}, render },
    guidance: { order: 'TOOL_COMPUTER_USE', text: instructions },
    description: '电脑操作。后台执行传 mode="background"，省略只预览。已知标签的菜单、表单、开关或文档修改优先一次 apply。多个同类菜单用 apply 的 items。需动态读取时一次 task 传完整 goal。工具自动观察、执行、回读。Use act for a fixed plan. Never supply both plan and goal.',
    async execute(args, exec) {
      const { agent } = exec
      if (!agent || exec.host) throw new Error('A local DSH agent is required')
      const operation = args?.op
```

</details>

**依据 6 · 源码核查**：[src/plugin.js:198-219](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/plugin.js#L198-L219)

并发与超时。

<details>
<summary>查看原文（22行）</summary>

```text
      if (active.has(agent)) throw new Error('Another desktop operation is running for this agent')
      const controller = new AbortController()
      const signal = AbortSignal.any([exec.signal, controller.signal, shutdown.signal, AbortSignal.timeout(120000)])
      const stats = metrics()
      const started = performance.now()
      const entry = { controller }
      active.set(agent, entry)
      let status = 'failed'
      try {
        const retained = handles.get(agent) ?? new Map()
        handles.set(agent, retained)
        const driver = createDriver(ctx, exec, route, retained)
        if (exec.toolStep) {
          driver.guard = guards.get(agent) ?? { key: null }
          guards.set(agent, driver.guard)
        }
        driver.snapshot = snapshots.get(agent) ?? new Snapshot()
        snapshots.set(agent, driver.snapshot)
        entry.promise = panel
          ? import('./voice/session.js').then(mod => mod.voiceSession(args, driver, signal, stats))
          : driver.execute(args, signal, stats)
        const result = await entry.promise
```

</details>

**依据 7 · 源码核查**：[src/workflow.js:53-86](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/workflow.js#L53-L86)

读写分开，批量转换。

<details>
<summary>查看原文（34行）</summary>

```text
  const button = clean(submit).trim()
  const labels = list(read).map(name => clean(name).trim())
  if (read !== undefined && (!labels.length || new Set(labels).size !== labels.length ||
    !/^(cancel|取消)$/i.test(button))) throw new Error('Reading dialogs requires unique fields and Cancel or 取消')
  const names = new Set(), receipts = new Set()
  return items.flatMap(item => {
    if (!item || Object.keys(item).some(k => !['menu', 'fields', 'until'].includes(k))) throw new Error('Invalid dialog item')
    const name = clean(item.menu).trim()
    if (names.has(name.toLowerCase())) throw new Error('Duplicate menu')
    names.add(name.toLowerCase())
    let receipt = null
    if (labels.length) {
      if (item.fields !== undefined || item.until !== undefined) throw new Error('Cannot mix dialog reads and writes')
    } else {
      receipt = clean(item.until).trim()
      if (!list(item.fields).length || receipts.has(receipt.toLowerCase())) throw new Error('Each update needs fields and a distinct receipt')
      receipts.add(receipt.toLowerCase())
    }
    const plan = compile({ op: 'apply', menu: name, path, fields: item.fields }).plan
    return [plan, ...labels.map(label => 'read-field ' + label), 'end-dialog ' + JSON.stringify([button, receipt])]
  }).join('\n')
}

export function compile(args) {
  if (args?.op !== 'apply') return args
  const { menu, path, fields, enable, disable, submit, replacements, items, read, ...base } = args
  if (Object.keys(base).some(k => !['op', 'app', 'windowId', 'mode', 'frame', 'query', 'until', 'timeoutMs'].includes(k)) ||
      base.mode === 'drive') throw new Error('Use apply with labels or replacements and background or preview mode')
  if (items !== undefined) {
    if ([menu, fields, enable, disable, replacements, base.until].some(value => value !== undefined)) {
      throw new Error('Use only items, path, submit and optional read for repeated dialogs')
    }
    return { ...base, op: 'act', plan: dialogs(items, path, submit, read) }
  }
```

</details>

**依据 8 · 源码核查**：[src/dsh.js:34-46](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/dsh.js#L34-L46)

规划器流。

<details>
<summary>查看原文（13行）</summary>

```text
  return async function* ({ observation, goal, until, previous, allowImageRequest }, signal) {
    const llm = ctx.get('llm')
    const selected = route ?? agent.model?.current()
    if (!llm || !selected) throw new Error('Select a DSH model or provide an explicit plan')
    const { image, ...state } = observation
    const content = [{ type: 'text', text: JSON.stringify({ goal, until, previous, state }) }]
    if (image) content.push(image)
    const askImage = 'If the goal depends on visual details (position, color, layout, icons, canvas) unavailable from these controls, output only request-image as your first command. This asks for a fresh screenshot without sending input. Never infer coordinates or color from the list order.'
    const visual = 'If a target is only visible in the screenshot, use click X Y at its center in window thousandths (0..999), origin top left. Never invent a control ID or use find for a purely visual target. Output exactly one click command for a single visual target. For example, the center of the window is click 500 500. Use refresh after the click if another view is needed.'
    yield* llm.stream({ provider: selected.provider, model: selected.model, maxTokens: 1024,
      ...(selected.reasoningEffort && { reasoningEffort: selected.reasoningEffort }),
      messages: [{ role: 'user', content }], system: [system, image ? visual : allowImageRequest ? askImage : ''].filter(Boolean).join('\n'),
      sessionId: agent.session.id, signal })
```

</details>

**依据 9 · 源码核查**：[src/dsh.js:58-77](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/dsh.js#L58-L77)

执行依赖宿主工具。

<details>
<summary>查看原文（20行）</summary>

```text
    const entry = ctx.tools.get(name, agent)
    return entry && (!toolStep || toolStep.declares(entry))
  }
  const raw = available('cua')
  if (!raw && !available('cua_run_code')) {
    throw Object.assign(new Error('Computer Use is unavailable in this step'), { code: 'CUA_MISSING' })
  }
  const transport = raw ? 'cua' : 'cua_run_code'

  async function dispatch(args, signal) {
    signal.throwIfAborted()
    const batch = await ctx.tools.execute({
      agent, toolStep, signal, calls: [{ type: 'tool-call', name: transport,
        id: 'flow-' + randomUUID(), arguments: JSON.stringify(args) }],
    })
    for (const message of batch.additionalContexts) exec.deferContext(message)
    if (batch.concluded) exec.concludeTurn()
    signal.throwIfAborted()
    const result = batch.results[0]?.result
    if (!result || result.isError) throw new Error(result?.error?.message ?? 'No response from DSH')
```

</details>

**依据 10 · 源码核查**：[src/dsh.js:111-131](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/dsh.js#L111-L131)

普通与回退路径调用 run。

<details>
<summary>查看原文（21行）</summary>

```text
    async execute(args, signal, stats) {
      const start = performance.now()
      const handle = retained.get(args.app)
      const steps = !raw && eligible(args, handle)
      if (!steps) return run(args, this, signal, stats)
      const target = { appHandle: handle, windowId: args.windowId }
      const view = this.snapshot.take(target, args, steps)
      const prior = view && view.tree.length <= 12000 ? { tree: view.tree, meta: compact(view) } : undefined
      const url = JSON.stringify(new URL('./single.js', import.meta.url).href)
      const request = literal({ args, retained: handle, prior, guard: this.guard })
      const code = '{const mod=await import(' + url + ').catch(()=>null);' +
        'inspect(JSON.stringify(mod ? await mod.single(' + request + ',req=>tools.cua(req)) : {unavailable:true}))}'
      const response = await program(code, 'Invoke window control and verify result', signal)
      if (response.unavailable) return run(args, this, signal, stats)
      if (response.stats) Object.assign(stats, response.stats)
      if (response.review) {
        const { frame } = response
        if (!frame) throw new Error('Missing review frame')
        const elapsed = performance.now() - start
        const result = await run({ ...args, frame }, this, signal, stats)
        if (stats.firstInputMs !== null) stats.firstInputMs += elapsed
```

</details>

**依据 11 · 源码核查**：[src/run.js:90-101](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L90-L101)

逐条解码。

<details>
<summary>查看原文（12行）</summary>

```text
async function* planSteps(driver, request, signal, stats) {
  const cancel = new AbortController()
  const combined = AbortSignal.any([signal, cancel.signal])
  let started = now()
  try {
    const chunks = driver.plan(request, combined)
    for await (const step of decode(chunks, combined, { allowImageRequest: request.allowImageRequest })) {
      stats.modelWaitMs += now() - started
      yield step
      started = now()
    }
    stats.modelWaitMs += now() - started
```

</details>

**依据 12 · 源码核查**：[src/run.js:247-259](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L247-L259)

按顺序消费步骤。

<details>
<summary>查看原文（13行）</summary>

```text
    stats.rounds++
    const source = steps ?? planSteps(driver, {
      goal: args.goal, until: args.until, observation: readback(surface.view),
      previous: trace.map(t => t.op),
      allowImageRequest: !!(surface.autoVision && !original.image && !surface.hasSecureField &&
        !trace.length && round === 0 && maxRounds > 1),
    }, signal, stats)
    let end, checked = false, acted = false, independent = true
    for await (let step of source) {
      signal.throwIfAborted()
      if (isEnd(step) || step.op === 'request-image') { end = step.op; break }
      if (trace.length >= limits.lines) throw new Error('Command budget exhausted')
      if (step.op === 'wait' || step.op === 'expect') {
```

</details>

#### 缺口

- 没有真实窗口的控件树。
  **影响**：自绘控件是否可匹配未知。
  **进一步探讨**：用隔离窗口验证标签唯一性及缺项。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 收到输入确认后，哪一步才算完成？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

默认预览对普通输入记录操作轨迹。执行模式遇到需要批准的动作时，拒绝或缺少审批会中止，通过后还会复核窗口并重新解析。发送成功仅表示输入已分发，对话框结束还要轮询匹配才加入 completed，失败可返回未核实或值不匹配。最终持久化结果还要独立回读。停止不撤销先前输入，不能整批盲重试。逐项回执值得复用，但移植到不同语言界面时必须重新映射字段和取消按钮。

#### 证据与依据

**依据 1 · 源码核查**：[src/run.js:118-123](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L118-L123)

批准缺失或拒绝。

```text
    const before = now()
    const ok = await driver.approve?.(detail, signal)
    stats.approvalMs += now() - before
    signal.throwIfAborted()
    if (ok !== true) throw new Error('Approval denied or unavailable')
  }
```

**依据 2 · 源码核查**：[src/run.js:185-187](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L185-L187)

默认预览。

```text
  const mode = args.mode ?? 'preview'
  const live = mode === 'background' || mode === 'drive'
  const instant = args.op === 'task' && shortcut(args.goal)
```

**依据 3 · 源码核查**：[src/run.js:344-379](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L344-L379)

预览、批准、重验和分发。

<details>
<summary>查看原文（36行）</summary>

```text
      if (!live) {
        trace.push({ op: step.op, preview: step, approval: action.approval, ...(action.risk && { risk: action.risk }), label: action.label,
          ...(mode === 'guide' && { marker: action.marker }) })
        continue
      }
      const button = item?.role === 'Button' && ['click', 'invoke'].includes(action.op.method)
      if (button && !args.frame && driver.guard?.key === buttonKey(surface.view.frame, item.name)) {
        return result('repeat-blocked')
      }
      const save = action.op.method === 'pressKey' && step.key === 's' &&
        step.mods.length === 1 && step.mods[0] === 'command'
      if (save && mode === 'background' && !stats.dispatched && !args.frame && !args.query &&
          !surface.view.secureFocus && driver.guard?.key?.startsWith('save:')) {
        const paragraphs = visibleParagraphs(surface.view)
        if (paragraphs && driver.guard.key === saveKey(paragraphs.join('\n'))) {
          return { ...result('repeat-blocked'), saveReadback: 'repeat-blocked' }
        }
      }
      if (action.approval || edit) {
        if (surface.dirty) return resultAfterRefresh('reobserve')
        await approve({ app: args.app, windowId, mode, step, label: action.label, risk: edit ? 'replacement' : action.risk })
        await surface.verifyUnchanged()
        action = resolve(step, surface.view, target, mode)
      }
      const sent = now()
      stats.firstInputMs ??= sent - start
      const { method, params } = action.op
      const cellClick = method === 'click' && item?.role === 'TextField' &&
        /^[A-Z]{1,3}[1-9]\d{0,6}$/.test(item.name) && grid(surface.view)
      const verify = edit?.verify ?? ((named || !steps || step.op === 'set') &&
        params.elementId && postcondition(step, surface.view, params.elementId))
      independent &&= !edit && !!verify
      const response = await call(method, params)
      stats.inputMs += now() - sent
      if (response?.dispatched !== true) throw new Error('Input was not dispatched')
      if (save && !args.query && !surface.view.secureFocus) {
```

</details>

**依据 4 · 源码核查**：[src/run.js:386-399](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L386-L399)

匹配后才计完成。

<details>
<summary>查看原文（14行）</summary>

```text
      trace.push({ op: step.op, ms: Math.round((now() - sent) * 100) / 100 })
      if (cellClick && !satisfies(await surface.read(), 'activeCell=' + item.name)) return result('selection-mismatch')
      if (closing) {
        const matches = view => dialogClosed(view, closing.name, closing.receipt, dialog.menu)
        if (!await surface.poll({ matches, timeout })) return result('unverified')
        completed.push(dialog)
        checked = true
        continue
      }
      // Never wait for a trailing model response or dispatch a queued step after success.
      if (verify || (!steps && args.until)) {
        const next = await surface.read()
        if (verify && !verify(next)) return result('value-mismatch')
        if (confirmed(next)) return result('matched')
```

</details>

**依据 5 · 源码核查**：[src/run.js:425-438](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L425-L438)

分发、匹配、未核实分开。

<details>
<summary>查看原文（14行）</summary>

```text
      if (surface.view.frame !== before) {
        if (args.until && confirmed(surface.view)) return result('matched')
        continue
      }
      return result('no-progress')
    }
    if (args.until) {
      if (await surface.poll({ until: args.until, timeout, matches: submission ? confirmed : undefined })) return result('matched')
      if (steps || end === 'done') return result('unverified')
    } else {
      return resultAfterRefresh(checked ? 'matched' : stats.dispatched ? 'dispatched' : 'unverified')
    }
  }
  return result('unverified')
```

</details>

**依据 6 · 源码核查**：[src/plugin.js:238-254](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/plugin.js#L238-L254)

失败时清理与记录。

<details>
<summary>查看原文（17行）</summary>

```text
      } catch (error) {
        snapshots.get(agent)?.clear()
        if (signal.aborted || /STALE_APP|APP_ACCESS|UNKNOWN_TOOL|NATIVE_|CONNECTION|SESSION_LOCKED/.test(error.message)) handles.delete(agent)
        if (signal.aborted) throw signal.reason
        const reason = stopReason(operation, error)
        if (reason) {
          handles.delete(agent)
          status = 'blocked'
          stats.totalMs = performance.now() - started
          return boundary.block(exec, reason, report(stats))
        }
        throw new Error(`${error.message} (${stats.dispatched} acknowledged inputs. Inspect before retrying.)`)
      } finally {
        active.delete(agent)
        stats.totalMs = performance.now() - started
        const record = { op: operation, status: signal.aborted ? 'cancelled' : status, ...report(stats) }
        history.set(agent, [...(history.get(agent) ?? []).slice(-19), record])
```

</details>

**依据 7 · 作者声明**：[README.md:80-80](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/README.md#L80-L80)

作者提示已执行输入不会自动撤销。

```text
默认只预览，后台执行需明确指定。删除、发送、付款等高风险操作及系统键鼠输入需逐步确认。预览时也可能向模型发送窗口文字。`task` 会在控件信息不足时补充目标窗口截图。只允许文字时请传 `vision: false`，并省略 `screenOnly`。可随时在 DSH 中停止，已经执行的操作不会自动撤销。
```

#### 缺口

- 未验证真实应用持久化。
  **影响**：界面匹配后仍可能没有保存。
  **进一步探讨**：关闭再打开测试副本，逐项对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些窗口值得试用？

**研究主题**：采用判断、效果与总成本、依赖、兼容与流程

#### 完整回答

只建议具备匹配 Mac 环境的人员，在未登录、不同步且数据可丢弃的独立窗口先检查通道与锁屏状态。只用非敏感样本，预览也可能向模型传送窗口文本，动态规划还可能使用截图。再对照内置工具核对少量字段，缺标签、结果不全或窗口变更就停止，回人工检查已完成项。首次准备隔离环境，持续付出模型调用、等待和人工审批，失败时要逐项恢复副本。按每组全对且无意外改动的任务计时、计费。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:14-16](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/package.json#L14-L16)

Node 22 起。

```text
  "engines": {
    "node": ">=22"
  },
```

**依据 2 · 作者声明**：[README.md:45-55](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/README.md#L45-L55)

作者的试跑范围。

<details>
<summary>查看原文（11行）</summary>

```text
新建 DSH 会话，先确认电脑操作可用。

> 只调用一次 cua_flow 的 status。告诉我当前通道和桌面状态。不可用就停止。不要打开应用、执行输入、调用终端或读写文件。

确认返回 `caps.sessionLocked: false` 和 `transport` 后，再用[操作示例](docs/usage.md)检查测试窗口。

**请勿用日常浏览器配置试跑。** 仅用独立、未登录、未开启同步的测试环境和可丢弃的数据。若 DSH 提议改用脚本、切换配置目录或直接操作应用文件，请停止任务。[旧包迁移与安全说明](docs/installation.md#从旧包迁移)

## 更多用法

- **批量核对**　在测试窗口中逐条核对这六个项目的网址。只列出与清单不符的项，不要修改。
```

</details>

**依据 3 · 作者声明**：[README.md:80-80](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/README.md#L80-L80)

预览数据与截图边界。

```text
默认只预览，后台执行需明确指定。删除、发送、付款等高风险操作及系统键鼠输入需逐步确认。预览时也可能向模型发送窗口文字。`task` 会在控件信息不足时补充目标窗口截图。只允许文字时请传 `vision: false`，并省略 `screenOnly`。可随时在 DSH 中停止，已经执行的操作不会自动撤销。
```

**依据 4 · 作者声明**：[BENCHMARK.md:85-87](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/BENCHMARK.md#L85-L87)

审批时间未纳入该组。

```text
- 2026-12-16，macOS arm64，Node.js 22，DSH 0.3.0-rc.2，官方 `deepseek-flash`，关闭推理，使用静态虚拟指针。两组使用隔离的真实应用和合成数据。
- 使用 [14239f1](https://github.com/howtomakeaname/dsh-cua-turbo/commit/14239f1) 打包的开发版。npm 0.2.0 和后续的整篇替换修复均未参与本组测试。
- 从提交请求计时至首次原生输入和完整回复。模型、工具及相关等待计入耗时。应用启动、环境初始化、人工审批及独立评分不计时。每次最多 36 次外层调用、60 次模型请求、120 秒。
```

#### 缺口

- 用量账单与人工审批耗时缺失。
  **影响**：实际单位成本未知。
  **进一步探讨**：分别记录模型费、授权等待和核验工时。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 把回执缺失单列能否减少误报？

**研究主题**：新假设与验证

#### 完整回答

未验证设想是把目标行、已收值和未核实行对齐展示，缺一项就提示人工核查。相较只看总状态，这能暴露中途停止后的空缺。用相同六行数据模拟缺项、重复标签和正常响应，盲评误报完成次数与人工用时。若误报不降或复核耗时超过节省的输入等待，就取消该提示。

#### 证据与依据

**依据 1 · 源码核查**：[src/run.js:386-399](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/src/run.js#L386-L399)

已有按项完成记录。

<details>
<summary>查看原文（14行）</summary>

```text
      trace.push({ op: step.op, ms: Math.round((now() - sent) * 100) / 100 })
      if (cellClick && !satisfies(await surface.read(), 'activeCell=' + item.name)) return result('selection-mismatch')
      if (closing) {
        const matches = view => dialogClosed(view, closing.name, closing.receipt, dialog.menu)
        if (!await surface.poll({ matches, timeout })) return result('unverified')
        completed.push(dialog)
        checked = true
        continue
      }
      // Never wait for a trailing model response or dispatch a queued step after success.
      if (verify || (!steps && args.until)) {
        const next = await surface.read()
        if (verify && !verify(next)) return result('value-mismatch')
        if (confirmed(next)) return result('matched')
```

</details>

**依据 2 · 作者声明**：[BENCHMARK.md:39-39](https://github.com/howtomakeaname/dsh-cua-turbo/blob/86c9c05f777438dacb00210996091431c24b98db/BENCHMARK.md#L39-L39)

作者报告曾发生未保存却宣称完成。

```text
第 3、4 套中，内置与插件分别完成 13/32 和 27/32 项。Skydive 有一次改完书签后没有保存报告，仍回答 DONE。两组相邻输入最长间隔的中位数分别为 16.47 秒和 2.46 秒，授权请求的中位数分别为 2 和 4。这里由测试程序处理授权，人工操作时可能有额外等待。
```

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
