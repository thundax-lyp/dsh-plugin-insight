# 牛马经纪人

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6463e6d](https://github.com/Nimbus318/dsh-niuma-broker/tree/6463e6d5843898d81584418e4358ed65f1dad818)

<!-- BEGIN META -->
[![GitHub ★ 102](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=102&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nimbus318/dsh-niuma-broker) [![npm 30d 3,320](https://img.shields.io/static/v1?label=npm+30d&message=3%2C320&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-niuma-broker) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-niuma-broker)
<!-- END META -->

> **功能**：在 DSH 中巡检目标公司的岗位，整理市场信息，并将经过核对的工作成果用于多版本简历和申请交接。

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 支持的贡献是让公开岗位、已审履历证据和不同简历版本在同一工作台互相定位。招聘板结果还可按目标和原文复核，[Q02](#research-q02)。

> **主要限制**：[Q03](#research-q03) 显示截止时间、来源范围和人工审核都影响证据使用，模型仍可收到选中对话正文。[Q02](#research-q02) 的招聘板样本也可能缺数据。依据两类材料做决定前应核对原件。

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
  - [Q01 · 相对手工收集招聘信息，插件的实际增量是什么？](#detail-section-11)
  - [Q02 · 官网岗位是如何轮询、筛选和入库的？](#detail-section-12)
  - [Q03 · 工作对话如何进入提炼、外部模型与简历？](#detail-section-13)
  - [Q04 · 这套流程适用范围、退出、验证和代价是什么？](#detail-section-14)
  - [Q05 · 如何验证在撤销授权后更易核对已有成果的去向？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想持续跟踪少量目标招聘板、且经常用 DSH 处理工作事项的用户，可以把岗位变化和经本人核对的成果放进同一个工作台。

公司招聘页、表格和独立简历编辑器可以完成人工查岗与整理。插件改变的是资料在 DSH 对话、岗位和版本之间的交接方式。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 岗位巡检 | 针对目标招聘板定期更新岗位 | 源可访问，缺失不等同已关闭 |
| 岗位对照 | 查看原文、匹配和薪资线索 | 公开薪资与 JD 推断有别 |
| 会话成果提炼 | 从授权范围捕获有引文候选 | 默认不自动送模；手动模型操作另有条件 |
| 审核和简历版本 | 将许可共享的成果组织为版本 | 导出需人工批准及有效证据 |
| 申请交接 | 返回岗位网址与材料版本 | 所查路径只准备材料 |
| 市场样本观察 | 汇集目标语料和岗位变化 | 不代表整个市场 |
| 来源撤销 | 停止来源阅读并按选项擦除本地数据 | 已外发的材料需独立核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 兼容 profile 与 Node 22+ | 宿主装载必需 | 加载后台及客户端 | 需更换兼容环境 |
| 可访问的公开招聘板 | 自动岗位巡检必需 | 读取在招与公开字段 | 留下错误或回退手工录入 |
| 会话来源授权与范围 | 会话提炼必需 | 选择指定项目范围 | 跳过提炼 |
| DSH 模型和送模条件 | 模型提炼、分析或改稿必需 | 产生候选与建议 | 仅保留人工或本地工作流 |
| 相应系统集成 | 原生日程可选 | 个人日历与提醒同步 | 手工核对或导出日历项 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备隔离数据 | 用户选独立配置和公开岗位 | 来源和使用权限可解释 |
| 核对岗位 | 用户查源站，检查状态与薪资标签 | 原件能对齐，缺失保留未知 |
| 审阅成果 | 用户查看引文并批准有权分享的事例 | 未通过审阅的材料留在待办 |
| 导出与交接 | 用户选择已批准简历并核对外部地址 | 由用户决定是否递交 |
| 退出 | 用户停用观察，必要时撤销来源 | 独立核对本地、导出与模型去向 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主、可选模型及网络 | 设目标、招聘板、权限与模板 | 配置耗时未知 |
| 持续使用 | 可选模型 token、本地存储 | 复核在招状态、体量、原句和版本 | 真实调用量和费用未知 |
| 失败恢复 | 重新采集及本地资料留存 | 查来源、恢复或确认旧数据 | 已外发内容需独立处理 |
| 退出 | 已保存和外部投递资料另管 | 撤销来源、核对本地派生与记录 | 无外部删除保证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 职位跟踪 | 模式、来源巡检及招聘板状态处理 | 跨站覆盖率与仍有效岗位比例 |
| 审阅履历 | 原文约束、人工批准和版本引用 | 实际事实复核准确率 |
| 求职交接 | 输出批准材料、待办及岗位链接 | 申请结果与匹配收益 |
| 市场洞察 | 以来源和用户目标绘制本地样本 | 全市场代表性与趋势有效性 |

> **思考**：[Q03](#research-q03) 显示截止时间、来源范围和人工审核都影响证据使用，模型仍可收到选中对话正文。[Q02](#research-q02) 的招聘板样本也可能缺数据。依据两类材料做决定前应核对原件。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 支持的贡献是让公开岗位、已审履历证据和不同简历版本在同一工作台互相定位。招聘板结果还可按目标和原文复核，[Q02](#research-q02)。

[Q02](#research-q02) 将招聘板结果与来源、样本完整性和闭岗状态绑定。[Q03](#research-q03) 划出输入授权、模型提炼、人工审阅三层，固定引文减少无来源建议，需要配合实际源核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 显示截止时间、来源范围和人工审核都影响证据使用，模型仍可收到选中对话正文。[Q02](#research-q02) 的招聘板样本也可能缺数据。依据两类材料做决定前应核对原件。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先在独立配置内只查公开岗位、用可丢弃事实练习审核和导出。对实际工作历史或录音，先明确模型与可公开权限；任何岗位链接和薪资提示应独立回到来源确认。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持工作台、招聘板采集、成果证据与审批/导出边界。市场覆盖、隐私流程及宿主可用性未实测。撤销回执是待验证设计。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、build.mjs、package.json、src/host.mjs、client/index.jsx、src/host-resume-actions.mjs、src/opportunities.mjs、src/host-watch.mjs、src/host-triage.mjs、src/watch.mjs、src/career.mjs、README.md、.github/workflows/ci.yml、src/profile-store.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交源码抽查宿主路由、岗位巡检、薪资标记、会话成果、简历导出和撤销。未运行插件、访问真实岗位、读取用户会话或调用模型；没有验证原生系统日程及全流程投递。
- 下一步：先用公开岗位链接与虚构会话验证来源、批准、导出及撤销。若另行接模型或原生日历，需要确认服务、范围及数据实际去向。

**分析版本**

- **仓库**：[Nimbus318/dsh-niuma-broker](https://github.com/Nimbus318/dsh-niuma-broker)
- **版本号**：0.2.1（[固定提交 6463e6d](https://github.com/Nimbus318/dsh-niuma-broker/tree/6463e6d5843898d81584418e4358ed65f1dad818)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出在撤销后回执中显示受影响的本地成果和派生简历，同时保留外部去向待核。改动的价值要以操作者的实测定位结果判断。

先用公开岗位链接与虚构会话验证来源、批准、导出及撤销。若另行接模型或原生日历，需要确认服务、范围及数据实际去向。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 2699 | — | — | 27139 |
| .mjs | source | 69 | 38947 | 35909 | 1064 | — |
| .jsx | source | 40 | 25002 | 23645 | 152 | — |
| .js | source | 7 | 2386 | 2157 | 70 | — |
| .mjs | example | 1 | 51 | 46 | 4 | — |
| .mjs | test | 57 | 34865 | 31469 | 1300 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Nimbus318/dsh-niuma-broker/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查岗位来源、会话授权、成果批准与简历交接能否组成可由求职者核对的个人流程。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对手工收集招聘信息，插件的实际增量是什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合已经在 DSH 记录工作、要持续查看一批目标公司招聘板，并需要用可核对成果编辑简历的人。手工方式常从招聘板和表格核对岗位，另写简历；插件在一个工作台组织岗位、回执和可复核的履历来源，并可把当前资料交给 DSH 讨论。可接受的结果是带来源的对照清单、本人批准的简历版本和可核查的岗位链接；面试或录用结果仍由实际招聘流程决定。

固定包由 Cordis 补丁加载，宿主提供类型化路由和工具，Web 入口挂载主面板和侧栏。控制台尝试通过原生桥交给 DSH，桥不可用时可复制文字作为退路。外部投递是另一动作：已关闭岗位拒绝准备，正式岗位回传已核对 URL 和材料版本，返回 draft_only 交接数据；本核查路径没有代为正式提交。和人工管理相比，最能解释的增量是来源和本地目标的关联，以及无需复制粘贴全部上下文，而非自动完成求职。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:26-36](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/package.json#L26-L36)

真实 host 与 Web 导出。

<details>
<summary>查看原文（11行）</summary>

```text
  "main": "./src/host.mjs",
  "exports": {
    ".": "./src/host.mjs",
    "./client": "./dist/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./icon.svg": "./icon.svg",
    "./locale/*.json": "./locale/*.json",
    "./docs/*.md": "./docs/*.md",
    "./LICENSE": "./LICENSE",
    "./THIRD_PARTY_NOTICES.md": "./THIRD_PARTY_NOTICES.md",
    "./package.json": "./package.json"
```

</details>

**依据 2 · 源码核查**：[src/host.mjs:2680-2701](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L2680-L2701)

宿主注册 fetch 路由与首组工具。

<details>
<summary>查看原文（22行）</summary>

```text
  try {
    for (const { slug, methods, requestBody } of FETCH_ROUTES) {
      removeRoutes.push(ctx.connection.fetch.register({
        path: `${API_PREFIX}/${slug}`,
        methods,
        requestBody,
        fetch: handleFetch,
      }))
    }
  } catch (err) {
    for (const fn of removeRoutes.splice(0)) {
      try { Promise.resolve(fn?.()).catch(() => {}) } catch {}
    }
    throw err
  }

  ctx.effect(() => {
    const disposeBrokerTools = registerBrokerDshTools({
      ctx,
      optionalService,
      exclusive,
      stageOpportunities,
```

</details>

**依据 3 · 源码核查**：[client/index.jsx:748-772](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/client/index.jsx#L748-L772)

桥接、剪贴板退路和宿主面板。

<details>
<summary>查看原文（25行）</summary>

```text
export function apply(ctx) {
  let bridge = null
  const startDshSession = payload => {
    if (bridge?.sendPrompt?.(payload)) return true
    const text = payload && typeof payload === 'object' ? String(payload.prompt ?? payload.text ?? '').trim() : String(payload || '').trim()
    if (text) void writeClipboard(text)
    return false
  }
  connectHostLocale(ctx, {
    onBound: setHostLocaleBound,
    onLocaleChange: setActiveHostLocale,
  })
  const workspaceCacheRef = { current: null }
  const renderSidebarPanel = extraProps => (
    <Panel onStartSession={startDshSession} workspaceCacheRef={workspaceCacheRef} {...extraProps} />
  )
  bridge = installDshNativeBridge(ctx, { renderFullWorkbench: renderSidebarPanel })
  const BoundMain = () => (
    <I18nProvider>
      {readCtxService(ctx, 'sidebarRight') && readCtxService(ctx, 'uiWorkspace')
        ? <NiumaEntryRedirect ctx={ctx} workspaceCacheRef={workspaceCacheRef} />
        : renderSidebarPanel({})}
    </I18nProvider>
  )
  ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: ID }, BoundMain))
```

</details>

**依据 4 · 源码核查**：[src/host-resume-actions.mjs:409-421](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-resume-actions.mjs#L409-L421)

交接检查关闭状态和已审批简历。

<details>
<summary>查看原文（13行）</summary>

```text
  async function handoff(id, explicitResumeId) {
    const control = getControl()
    const job = picked(control, id)
    if (job.closedAt) throw new Error('岗位已从招聘板撤下。')
    const draft = control.drafts.find(row => row.opportunityId === id)
    const core = await store.summary()
    const version = (typeof explicitResumeId === 'string' && explicitResumeId.trim())
      ? explicitResumeId.trim()
      : (draft?.resumeId ?? resumeFor(core.resumes, id, core.defaultMasterTrackId)?.id)
    if (!version) return { url: job.url, status: 'link_only' }
    await store.exportResume(version)
    if (job.provider === 'manual') return { url: job.url, status: 'draft_only', material: version, materialId: version, message: draft?.message ?? '' }
    return { ...prepareApplicationHandoff(job, { material: version, message: draft?.message }), materialId: version }
```

</details>

**依据 5 · 源码核查**：[src/opportunities.mjs:1745-1755](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/opportunities.mjs#L1745-L1755)

使用已核对岗位 URL 返回待交接草稿。

<details>
<summary>查看原文（11行）</summary>

```text
export function prepareApplicationHandoff(opportunity, { material, message = '' } = {}) {
  const { provider, slug, externalId, cursorUrl, verifiedUrl } = opportunityIdentity(opportunity);
  const url = cursorUrl || canonicalPostingUrl(provider, slug, externalId, opportunity.publicId, opportunity.deptCodes);
  if (opportunity.url !== url && opportunity.url !== verifiedUrl) {
    throw new TypeError('The opportunity URL does not match its verified board posting.');
  }
  return {
    status: 'draft_only', opportunityId: opportunity.id, url,
    company: requiredText(opportunity.company, 'company', 160), title: requiredText(opportunity.title, 'title', 300),
    material: requiredText(material, 'material version', 200), message: optionalText(message, 'message', 6000),
  };
```

</details>

#### 缺口

- 没有相同求职任务的人工表格与工作台对照。
  **影响**：节省的时间及匹配改善仍未知。
  **进一步探讨**：使用虚构履历和同一批公开岗位比对交付的来源完整性。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 官网岗位是如何轮询、筛选和入库的？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

Host 注册固定时间间隔的唤醒器，实际是否巡检由模式与下一次到期时间控制，不能从 5 秒轮询推断每 5 秒请求网站。巡检按目标、已有简历与反馈生成轮换词，先用配置的招聘板。没有来源且显式允许发现时才会走 DSH 网页搜索。源适配结果含错误及完整性，合并会保留带回执、手工条目和用户记录等受保护对象；对国内分页样本，未出现某岗位不当成已完整查无。

市场研判基于活跃来源、选取的匹配和目标样本，不能当作全市场统计。公开薪资和 JD 推断以来源标签区分；详情补拉在 Greenhouse、Ashby、Lever 的部分缺字段情况触发，写入不会替换已存在的薪资。岗位筛选需送模时，关闭默认送模仍可有绑定范围的一次性确认，过期或状态变化的确认会被拒。接受任务与已投递不能只由模型输出推定。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.mjs:2729-2742](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L2729-L2742)

后台唤醒及作用于不同步骤。

<details>
<summary>查看原文（14行）</summary>

```text
    const runBackgroundLoop = () => {
      tick().catch(error => ctx.logger?.warn?.('牛马经纪人后台检查未完成: %s', error.message))
      synchronize().catch(() => ctx.logger?.warn?.('牛马经纪人未能记录个人日程同步结果。'))
    }
    const timerSvc = optionalService('timer')
    let stopLoop = null
    if (typeof timerSvc?.interval === 'function') {
      stopLoop = timerSvc.interval(runBackgroundLoop, 5000)
    } else if (typeof ctx.interval === 'function') {
      stopLoop = ctx.interval(runBackgroundLoop, 5000)
    } else {
      const timer = setInterval(runBackgroundLoop, 5000)
      timer.unref()
      stopLoop = () => clearInterval(timer)
```

</details>

**依据 2 · 源码核查**：[src/host-watch.mjs:488-525](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L488-L525)

模式、到期与作业版本约束。

<details>
<summary>查看原文（38行）</summary>

```text
  async function tick(manual = false, { scope = 'all', explicitManual = false } = {}) {
    if (isClosed() || getRun()) return { running: getRun() !== null }
    const control = getControl()
    const runScope = RUN_SCOPES.has(scope) ? scope : 'all'
    const wantSessions = runScope === 'all' || runScope === 'sessions'
    const wantBoards = runScope === 'all' || runScope === 'boards'
    const wantRecordings = runScope === 'all' || runScope === 'sessions'
    const hasBoards = control.config.boards.length > 0
      || (control.config.discoverFromWeb === true && (control.config.searchTerms?.length ?? 0) > 0)
    const modeNow = getCurrentMode()
    if (!manual && modeNow === 'off') return { paused: true }
    if (manual && runScope === 'sessions' && modeNow === 'off') return { paused: true }
    if (manual && runScope === 'boards' && !hasBoards) return { paused: true, results: [] }
    if (manual && runScope === 'all' && modeNow === 'off' && !hasBoards) return { paused: true }
    const now = Date.now()
    const boardNextRunMs = Date.parse(control.watch.nextRun ?? '')
    const boardDue = !Number.isFinite(boardNextRunMs) || boardNextRunMs <= now
    const wakeAtMs = getWakeAt()
    const wakeDue = wakeAtMs != null && wakeAtMs <= now
    if (!manual && !boardDue && !wakeDue) return { due: false }
    const pass = await exclusive(async () => {
      if (isClosed() || getRun()) return { running: getRun() !== null }
      const core = await store.summary()
      const ctrl = getControl()
      const boardsNow = ctrl.config.boards.length > 0
        || (ctrl.config.discoverFromWeb === true && (ctrl.config.searchTerms?.length ?? 0) > 0)
      if (!manual && core.mode === 'off') return { paused: true }
      if (manual && runScope === 'sessions' && core.mode === 'off') return { paused: true }
      if (manual && runScope === 'boards' && !boardsNow) return { paused: true, results: [] }
      if (manual && runScope === 'all' && core.mode === 'off' && !boardsNow) return { paused: true }
      const nowExclusive = Date.now()
      const ctrlBoardNextMs = Date.parse(ctrl.watch.nextRun ?? '')
      const boardDueNow = manual || !Number.isFinite(ctrlBoardNextMs) || ctrlBoardNextMs <= nowExclusive
      const wakeAtExclusive = getWakeAt()
      const wakeDueNow = wakeAtExclusive != null && wakeAtExclusive <= nowExclusive
      if (!manual && !boardDueNow && !wakeDueNow) return { due: false }
      const job = { abort: new AbortController(), revision: getRevision(), startedAt: Date.now(), scope: runScope }
      setRun(job)
```

</details>

**依据 3 · 源码核查**：[src/host-watch.mjs:321-359](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L321-L359)

目标词轮换与可选网页发现。

<details>
<summary>查看原文（39行）</summary>

```text
    const patrolProfile = buildPatrolSearchProfile({
      resumeText: primaryResumeText,
      goal: config.goal,
      searchTerms: config.searchTerms,
      targetCities: config.targetCities,
      evidence: core?.evidence ?? [],
      feedback: control.jobFeedback ?? {},
    })
    // 100% filtered user-owned queries (excluding avoidHints, cities, channels, and company names).
    // When >6 filtered terms exist, anchor the top 2 and rotate the remaining filtered pool across patrol cycles.
    const filteredPool = Array.isArray(patrolProfile.effectiveQueries)
      ? patrolProfile.effectiveQueries
      : patrolProfile.expandedQueries
    let queryKeywords = filteredPool.slice(0, 6)
    if (filteredPool.length > 6) {
      const anchors = filteredPool.slice(0, 2)
      const tail = filteredPool.slice(2)
      const rot = Number(control.watch?.queryRotation || 0) % tail.length
      const rotated = [...tail.slice(rot), ...tail.slice(0, rot)].slice(0, 4)
      queryKeywords = [...anchors, ...rotated]
    }
    if (config.discoverFromWeb && !sources.length && queryKeywords.length) {
      const goalAndTerms = `${config.goal || ''} ${queryKeywords.join(' ')} ${(config.targetCities || []).join(' ')}`
      const wantsDomestic = /[\u4e00-\u9fff]|china|shanghai|beijing|shenzhen|hangzhou|guangzhou|chengdu/i.test(goalAndTerms)
      const configuredScopes = ['experienced', 'campus'].includes(config.hiringScope) ? [config.hiringScope] : []
      const goalScopes = hiringScopesFromText(config.goal)
      const effectiveScopes = goalScopes.length ? goalScopes : configuredScopes
      if (wantsDomestic) {
        const seeds = ['字节跳动', '腾讯', '美团', '智谱 AI', 'MiniMax']
        discovered.push(...seeds.flatMap(name => findNamedCompanyBoards(name).flatMap(board => companyHiringBoards(board, effectiveScopes))).map(validateBoardSource))
      }
      const web = optionalService('web')
      const terms = queryKeywords.slice(0, 6).join(' ').slice(0, 200)
      try {
        if (!web) throw new Error('unavailable')
        const effectiveModel = config.model || await defaultModelRoute()
        const response = await web.search({
          query: `${terms} jobs (site:job-boards.greenhouse.io OR site:jobs.ashbyhq.com OR site:jobs.lever.co OR site:jobs.feishu.cn OR site:app.mokahr.com)`,
          maxResults: 20, ...(effectiveModel ? { llmProvider: modelRoute(effectiveModel).provider } : {}),
```

</details>

**依据 4 · 源码核查**：[src/host-watch.mjs:374-396](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L374-L396)

适配器收录与闭岗状态探测。

<details>
<summary>查看原文（23行）</summary>

```text
    const latestControl = getControl()
    const existingJdIds = new Set(
      (latestControl.opportunities ?? [])
        .filter(job => job?.id && !job.jdPreview && typeof job.jd === 'string' && job.jd.trim().length > 0)
        .map(job => job.id),
    )
    const result = await collectOpportunities([...sources, ...discovered], { keywords: queryKeywords, existingJdIds, signal })
    const priorityIds = new Set(
      (latestControl.opportunities ?? [])
        .filter(job => {
          if (!job?.id || job.closedAt) return false
          const m = latestControl.jobMatches?.[job.id]
          return Boolean(m && m.tier !== 'skip' && m.rubric?.D !== 0)
        })
        .map(job => job.id),
    )
    const closureProbes = await probeDomesticOpportunityStatuses(latestControl.opportunities ?? [], {
      incoming: result.opportunities,
      results: result.results,
      priorityIds,
      signal,
    }).catch(() => Object.create(null))
    return { ...result, closureProbes, discovered, patrolProfile, patrolConfigKey, results: [...notices, ...result.results] }
```

</details>

**依据 5 · 源码核查**：[src/host-watch.mjs:869-915](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L869-L915)

合并保护及国内样本不等同全量。

<details>
<summary>查看原文（47行）</summary>

```text
export function mergeBoards(next, board) {
  const linked = new Set((next.receipts ?? []).map(row => row.opportunityId))
  const isProtectedOpportunity = job => Boolean(job) && (
    job.provider === 'manual'
    || job.oneOff === true
    || linked.has(job.id)
    || Boolean(next.jobFeedback?.[job.id])
    || hasUserJobNote(next.jobNotes?.[job.id])
    || (next.jobMatches?.[job.id]?.mode === 'llm'
      && next.jobMatches[job.id]?.tier !== 'skip'
      && next.jobMatches[job.id]?.rubric?.D !== 0)
  )
  const existingIds = new Set((next.opportunities ?? []).map(job => job?.id).filter(Boolean))
  // Keep all structurally valid scraped observations so later intent/city changes never lose past board jobs.
  const admittedIncoming = (board.opportunities ?? []).filter(job => Boolean(job?.id))

  const existingOpenIds = new Set(
    (next.opportunities ?? []).filter(job => job && !job.closedAt).map(job => job.id),
  )
  let newCount = 0
  for (const job of admittedIncoming) {
    if (job?.id && !existingOpenIds.has(job.id)) {
      existingOpenIds.add(job.id)
      newCount += 1
    }
  }
  const existingSourceIds = new Set((next.opportunities ?? []).map(job => job?.sourceId).filter(Boolean))
  const okSources = new Set((board.results ?? []).filter(row => row.status === 'ok').map(row => row.sourceId))
  const incomingCountBySource = new Map()
  for (const job of admittedIncoming) {
    if (job?.sourceId) incomingCountBySource.set(job.sourceId, (incomingCountBySource.get(job.sourceId) || 0) + 1)
  }
  const okSourceHasRows = new Set(
    (board.results ?? [])
      .filter(row => row?.sourceId && row.status === 'ok' && ((row.count ?? 0) > 0 || (incomingCountBySource.get(row.sourceId) || 0) > 0))
      .map(row => row.sourceId),
  )
  const closureProbes = board.closureProbes && typeof board.closureProbes === 'object' ? board.closureProbes : null
  const initialSeedSources = new Set([...okSources].filter(sid => !existingSourceIds.has(sid)))
  const seen = new Map(admittedIncoming.map(job => {
    const isInitial = Boolean(job?.id && !existingIds.has(job.id) && job.sourceId && initialSeedSources.has(job.sourceId))
    return [job.id, isInitial ? { ...job, initialSeed: true } : job]
  }))
  // Domestic adapters return keyword/page samples. An omitted job may still be open until stale TTL expires.
  const complete = new Set((board.results ?? []).filter(row => row.status === 'ok' && !row.rejected
    && row.complete !== false && (!CN_PROVIDERS.has(row.sourceId.split(':')[0]) || row.complete === true))
    .map(row => row.sourceId))
```

</details>

**依据 6 · 源码核查**：[src/host-watch.mjs:582-620](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L582-L620)

市场快照取特定来源、目标与用户状态。

<details>
<summary>查看原文（39行）</summary>

```text
                const activeBoardSet = new Set(next.config.boards.map(boardSourceId))
                const activeOpps = next.opportunities.filter(o => o && !o.closedAt && (o.provider === 'manual' || o.oneOff === true || activeBoardSet.has(o.sourceId)))
                const patrolProfile = buildPatrolSearchProfile({
                  resumeText: snapshotResumeText,
                  goal: next.config.goal,
                  searchTerms: next.config.searchTerms,
                  targetCities: next.config.targetCities,
                  evidence: core.evidence,
                  feedback: next.jobFeedback ?? {},
                })
                const enriched = enrichMarketOpportunities({
                  opportunities: activeOpps,
                  cachedMatches: next.jobMatches ?? {},
                  feedbackMap: next.jobFeedback ?? {},
                  searchTerms: next.config.searchTerms,
                  patrolProfile,
                  locale: loc,
                  currentModel: snapshotCurrentModel,
                })
                const shareableEvidence = (core.evidence ?? []).filter(isShareableEvidence)
                const watchResults = board.value.results ?? next.watch?.results ?? []
                const nowIso = new Date().toISOString()
                const targetSnap = analyzeMarketCorpus({
                  opportunities: enriched,
                  allRawOpportunities: next.opportunities,
                  activeBoardIds: activeBoardSet,
                  watchResults,
                  receipts: next.receipts ?? [],
                  resumeText: snapshotResumeText,
                  evidence: shareableEvidence,
                  intent: next.intent ?? next.config.intent ?? null,
                  goal: next.config.goal,
                  searchTerms: next.config.searchTerms,
                  targetCities: next.config.targetCities,
                  history: next.marketHistory ?? [],
                  scope: 'target',
                  locale: loc,
                  basisResume: snapshotBasisResume,
                })
```

</details>

**依据 7 · 源码核查**：[src/host.mjs:850-864](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L850-L864)

公开薪资与 JD 提示各有来源标签。

<details>
<summary>查看原文（15行）</summary>

```text
      const isOpenListing = job => !job.closedAt && (job.oneOff === true || activeBoards.has(job.sourceId))
      const mappedJobs = control.opportunities.map(job => {
        const cached = cachedMatches[job.id]
        const resolved = resolveCachedJobMatch(cached, job, patrolProfile, locale, { currentModel: stateCurrentModel })
        const matchWithZone = { ...resolved.match, zone: resolved.zone }
        const feedback = feedbackMap[job.id] ?? null
        const oppReceipts = receiptsByOpp.get(job.id) ?? []
        const jdSalaryHint = job.listedSalary ? '' : extractSalaryHint(job.jd)
        return {
          ...job,
          ...(job.listedSalary
            ? { salaryHint: job.listedSalary, salarySource: 'listed' }
            : (jdSalaryHint ? { salaryHint: jdSalaryHint, salarySource: 'jd' } : {})),
          ...projectOpportunityStage(oppReceipts, job.id),
          matches: matches(job),
```

</details>

**依据 8 · 源码核查**：[src/host.mjs:1535-1549](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L1535-L1549)

薪资补拉限定提供商与条件。

<details>
<summary>查看原文（15行）</summary>

```text
  const SALARY_DETAIL_PROVIDERS = new Set(['greenhouse', 'ashby', 'lever'])
  const inFlightJdFetch = new Map()
  const salaryHydratedIds = new Set()
  async function ensureOpportunityJd(id, { strict = false, signal = null } = {}) {
    const existing = picked(control, id)
    const hasFullJd = Boolean(existing.jd && String(existing.jd).trim() && !existing.jdPreview)
    const target = resolveOpportunityDetailTarget(existing)
    const needsSalaryOnly = hasFullJd
      && !existing.listedSalary
      && !salaryHydratedIds.has(id)
      && Boolean(target && SALARY_DETAIL_PROVIDERS.has(target.provider))
    if (hasFullJd && !needsSalaryOnly) {
      return { opportunity: existing, jd: existing.jd, fetched: false, cached: true }
    }
    if (!target) {
```

</details>

**依据 9 · 源码核查**：[src/host.mjs:1602-1609](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L1602-L1609)

不覆盖已有明确薪资。

```text
              if (!row.listedSalary && detailSalary) {
                row.listedSalary = detailSalary
                changed = true
              }
              updated = { ...row }
            })
            committed = true
          })
```

**依据 10 · 源码核查**：[src/host-triage.mjs:947-978](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-triage.mjs#L947-L978)

手工确认票据及陈旧回执处理。

<details>
<summary>查看原文（32行）</summary>

```text
    // Explicit confirmation tokens MUST ALWAYS bind to their disclosed scope regardless of whether sendToModel was later toggled ON,
    // while stale auto-confirmed requests when sendToModel is OFF must be rejected back to explicit dialog confirmation.
    const isExplicitConfirmRequest = body?.confirmed === true || body?.confirmToken !== undefined
    const sendToModelEnabled = isSendToModelAllowed()
    if (isExplicitConfirmRequest || !sendToModelEnabled) {
      const hasConfirmFlag = body?.confirmed === true
      const rawToken = typeof body?.confirmToken === 'string' ? body.confirmToken.trim() : ''
      const preview = hasConfirmFlag && rawToken ? pendingTriagePreviews.get(rawToken) : null
      if (rawToken) pendingTriagePreviews.delete(rawToken)
      if (!preview || Date.now() - preview.createdAt > TRIAGE_PREVIEW_TTL_MS
        || (preview.revision !== undefined && preview.revision !== getRevision())) {
        return {
          skipped: true,
          requiresConfirmation: true,
          ...(isExplicitConfirmRequest ? { staleConfirmation: true } : {}),
          triagedCount: 0,
          llmScoredCount: 0,
        }
      }
      if (body?.autoConfirmed === true && (!sendToModelEnabled || preview.sendToModelAtPreview !== true)) {
        return {
          skipped: true,
          requiresConfirmation: true,
          staleConfirmation: true,
          triagedCount: 0,
          llmScoredCount: 0,
        }
      }
      if (!Array.isArray(preview.targetJobIds) || preview.targetJobIds.length === 0) {
        return emptyRunResponse()
      }
      return runJobTriage({
```

</details>

#### 缺口

- 未测试真实招聘板覆盖、更新节奏和筛选误差。
  **影响**：不能把薪资提示、排名或市场走势当作完整招聘数据。
  **进一步探讨**：用少量已知岗位逐站核对状态、原文及薪资口径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工作对话如何进入提炼、外部模型与简历？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

后台会话监听要求非关闭模式、开启观察和允许送模，而且存在来源授权。只有完成的用户轮次被纳入，排除继承前缀、外部来源会话和超出时间条件的部分。当前范围如果按工作区授权，会在提交给模型前再核对成员。模型收到选中的用户正文和部分交付摘要，摘要有敏感字样清洗，但路径里并没有证明任意敏感内容都能被检出。还存在手动明确要求的提炼与改稿送模路径，默认关闭主要约束自动送模。

提炼要求模型给出能在发送正文或交付摘要查到的短引文，结果以待审证据保存。通过来源仍授权、人工批准和 shareable 标记的条目，才可作为新增简历证据。简历导出本身核对批准状态和证据引用，改稿的数字与链接规则只是护栏，不能证实改写的全部事实。撤销输入会使授权状态变化，终止本地待处理工作；它不能代表已发送给外部模型或已导出的资料被追回。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.mjs:84-89](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L84-L89)

默认不发送给模型，采集来源另授权。

```text
const MODES = new Set(['off', 'observe', 'search'])
const DEFAULT_CONFIG = {
  intervalMinutes: 360, historyDays: 30, sendToModel: false, tabAutocomplete: true, watchSessions: true, autoJobIntel: false, model: '', tabModel: '', reasoningEffort: '', tabReasoningEffort: '',
  goal: '', hiringScope: '', searchTerms: [], targetCities: [], dismissedTerms: [], boards: [], discoverFromWeb: false, locale: 'auto',
  careerLevel: 'ic',
}
```

**依据 2 · 源码核查**：[src/host.mjs:2466-2473](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L2466-L2473)

转入后台队列的明确条件。

```text
  ctx.on('session/event', (session, event) => {
    if (event.type !== 'turn/end' || currentMode === 'off' || control.config.watchSessions === false || !control.config.sendToModel || !sessionGrant) return
    if (!session.header?.origin && canIngest({ mode: currentMode, sources: [sessionGrant] }, SESSION_SOURCE, session.id)) {
      if (pendingTurns.size >= 512 && !pendingTurns.has(session.id)) pendingTurns.delete(pendingTurns.keys().next().value)
      pendingTurns.set(session.id, event.seq)
      wakeAt = Math.min(wakeAt ?? Infinity, Date.now() + 15 * MINUTE)
    }
  })
```

**依据 3 · 源码核查**：[src/watch.mjs:231-249](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/watch.mjs#L231-L249)

剔除继承上下文，仅提取已结束轮次。

<details>
<summary>查看原文（19行）</summary>

```text
export function observedInputs(snapshot, after, since, limit = MAX_MESSAGES) {
  const events = snapshot.events.slice(snapshot.inheritedEventCount ?? 0)
  // Only read messages belonging to turns that have settled.
  const settled = events.findLast(e => e.type === 'turn/end')?.seq ?? -1
  if (settled < 0) return { result: [], through: after, more: false }

  const turns = []
  let current = []
  for (const entry of events) {
    if (entry.seq > settled) break
    if (entry.type === 'turn/start') {
      current = [entry]
      continue
    }
    current.push(entry)
    if (entry.type === 'turn/end') {
      turns.push(current)
      current = []
    }
```

</details>

**依据 4 · 源码核查**：[src/watch.mjs:283-295](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/watch.mjs#L283-L295)

用户原文经过长度截取后形成投喂条目。

<details>
<summary>查看原文（13行）</summary>

```text
      through = entry.seq
      if (entry.type !== 'user/message' || entry.time < since || entry.data?.source?.kind !== 'user') continue
      const text = extractTextParts(entry.data.content)
      if (!text) continue
      if (failedTurn && !COMPLETED_DELIVERY_RE.test(text)) continue
      result.push({
        key: `${snapshot.session.id}:${entry.seq}`,
        sourceId: SESSION_SOURCE,
        projectId: snapshot.session.id,
        occurredAt: new Date(entry.time).toISOString(),
        body: text.slice(0, MAX_CHARS),
        ...(deliverySummary ? { deliverySummary } : {}),
      })
```

</details>

**依据 5 · 源码核查**：[src/host-watch.mjs:204-215](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L204-L215)

缺授权停止；明确手工提炼另有条件。

<details>
<summary>查看原文（12行）</summary>

```text
  async function scanSessions(core, current, signal, pending, { explicitManual = false } = {}) {
    if (current.config.watchSessions === false) {
      return { proposals: [], cursors: {}, results: [{ sourceId: SESSION_SOURCE, status: 'skipped', reason: 'disabled' }] }
    }
    const grant = core.sources.find(row => row.id === SESSION_SOURCE && !row.revokedAt)
    if (!grant) {
      return { proposals: [], cursors: {}, results: [{ sourceId: SESSION_SOURCE, status: 'skipped', reason: 'no_scope' }] }
    }
    if (!current.config.sendToModel && !explicitManual) {
      return { proposals: [], cursors: {}, results: [{ sourceId: SESSION_SOURCE, status: 'skipped', reason: 'no_model_auth' }] }
    }
    const effectiveModel = current.config.model || await defaultModelRoute()
```

</details>

**依据 6 · 源码核查**：[src/host-watch.mjs:278-295](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L278-L295)

重新核对 workspace 成员并发给模型。

<details>
<summary>查看原文（18行）</summary>

```text
    const latestMembership = workspaceScoped ? resolveProjects(grant) : undefined
    const allowed = all || !latestMembership ? seen : seen.filter(row => latestMembership.has(row.projectId))
    const keptForLlm = allowed.filter(row => !isLowSignalEpisode(row))
    const careerContext = {
      goal: current.config.goal,
      searchTerms: current.config.searchTerms,
      missingSkills: marketMissingSkills(current),
    }
    const proposals = keptForLlm.length && effectiveModel
      ? await extractEvidence(
        ctx.llm,
        llmCallConfig(current.config, effectiveModel, explicitManual ? { sendToModel: true } : {}),
        keptForLlm,
        signal,
        false,
        activeLocale(),
        { careerContext, careerLevel: current.config.careerLevel, exclusions: core.exclusions ?? [] },
      )
```

</details>

**依据 7 · 源码核查**：[src/watch.mjs:813-842](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/watch.mjs#L813-L842)

请求包含正文和交付摘要，输出必须有原文引证。

<details>
<summary>查看原文（30行）</summary>

```text
export async function extractEvidence(llm, config, messages, signal, fromRecording = false, locale = 'zh', options = {}) {
  const deliveryByKey = new Map()
  const input = messages.map(({ key, body, deliverySummary }) => {
    const cleanDelivery = deliverySummary ? scrubSecretText(deliverySummary) : ''
    if (cleanDelivery) deliveryByKey.set(key, cleanDelivery)
    return {
      key,
      text: body,
      ...(cleanDelivery ? { delivery: cleanDelivery } : {}),
    }
  })
  const system = buildEvidenceSystem({
    fromRecording,
    locale,
    careerContext: options?.careerContext,
    careerLevel: options?.careerLevel,
    exclusions: options?.exclusions,
  })
  const output = await modelJson(llm, config, system, input, signal)
  if (!Array.isArray(output.records) || output.records.length > 8) throw new Error('模型未返回有效的证据列表。')
  const used = new Set()
  return output.records.flatMap(item => {
    if (!item || typeof item !== 'object') return []
    const message = messages.find(candidate => candidate.key === item.key)
    const scrubbedDelivery = deliveryByKey.get(item.key)
    const quoteInSource = typeof item.quote === 'string'
      && item.quote.length >= 8
      && item.quote.length <= 160
      && (message?.body?.includes(item.quote) || (scrubbedDelivery && scrubbedDelivery.includes(item.quote)))
    if (!message || used.has(item.key) || !quoteInSource) return []
```

</details>

**依据 8 · 源码核查**：[src/host-watch.mjs:174-185](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-watch.mjs#L174-L185)

保存成果候选并通知 evidence.proposed。

<details>
<summary>查看原文（12行）</summary>

```text
  async function consumeEvidence(events, allowReflections) {
    const newBricks = []
    for (const { event, reflection, brick } of events) {
      let evidence
      if (event) {
        const saved = await store.ingestEvents([event])
        evidence = saved.evidence[0] ?? (saved.duplicates
          ? (await store.summary()).evidence.find(row => row.eventId === event.id && row.sourceId === event.sourceId
            && row.projectId === event.projectId && ['pending', 'approved'].includes(row.status))
          : undefined)
        if (saved.accepted) publish('evidence.proposed', { eventId: event.id, count: saved.evidence.length })
      }
```

</details>

**依据 9 · 源码核查**：[src/career.mjs:1049-1086](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/career.mjs#L1049-L1086)

人工审批、可分享与相关简历状态失效。

<details>
<summary>查看原文（38行）</summary>

```text
  async reviewEvidence(id, options) {
    if (options.shareable !== undefined && typeof options.shareable !== 'boolean') {
      throw new Error('Evidence shareability must be explicitly true or false.');
    }
    return this.transact((state, now) => {
      const evidence = findRecord(state.evidence, id, 'evidence');
      const alreadyApproved = evidence.status === 'approved';
      const previouslyShareable = evidence.shareable;
      const correctedFields = {};
      if (options.action === 'approve') {
        if (!isAuthorized(state, evidence.sourceId, evidence.projectId)) throw new Error('The evidence source is no longer authorized.');
        // A correction becomes part of the reviewed claim and keeps the original proposal for accountability.
        for (const field of ['title', 'text', 'role', 'impact']) {
          if (options[field] !== undefined) {
            const max = { title: 180, text: 6000, role: 1200, impact: 2000 }[field];
            const corrected = ['title', 'text'].includes(field)
              ? requiredString(options[field], `Evidence ${field}`, max)
              : optionalString(options[field], `Evidence ${field}`, max);
            if (evidence[field] === corrected) continue;
            correctedFields[field] = evidence[field];
            evidence[field] = corrected;
          }
        }
        if (Object.keys(correctedFields).length) {
          evidence.originalProposal = { ...correctedFields, ...evidence.originalProposal };
        }
      }
      if (options.action === 'approve' && alreadyApproved) evidence.reviewedAt = now;
      else review(evidence, options.action, now);
      evidence.shareable = options.action === 'approve' && (options.shareable ?? previouslyShareable);
      if (options.note !== undefined) evidence.reviewNote = optionalString(options.note, 'Review note', 2000);
      if (alreadyApproved && (Object.keys(correctedFields).length || (previouslyShareable && !evidence.shareable))) {
        const invalidated = includeDependentResumes(state.resumes, new Set(state.resumes
          .filter(row => resumeDirectlyUsesEvidence(row, eid => eid === evidence.id))
          .map(row => row.id)));
        for (const resume of state.resumes) {
          if (invalidated.has(resume.id) && ['pending', 'approved'].includes(resume.status)) {
            review(resume, 'revoke', now);
```

</details>

**依据 10 · 源码核查**：[src/host-resume-actions.mjs:66-96](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host-resume-actions.mjs#L66-L96)

生成前要求来源及审批并区分模型合并。

<details>
<summary>查看原文（31行）</summary>

```text
    const requestedBase = typeof options?.baseId === 'string' && options.baseId.trim()
      ? core.resumes.find(row => row.id === options.baseId.trim() && row.status === 'approved' && isGeneralResume(row))
      : null
    const base = requestedBase || resumeFor(core.resumes, undefined, core.defaultMasterTrackId)
    const included = resumeEvidenceIds(core.resumes, base?.id)
    const eligible = core.evidence.filter(row => row.status === 'approved' && row.shareable
      && !included.has(row.id) && canIngest({ ...core, mode: 'observe' }, row.sourceId, row.projectId))
    if (!eligible.length && base && included.size) return base
    if (!eligible.length) throw new Error('请先批准可公开的经历证据。')
    const preferred = eligible.find(row => row.id === preferredEvidenceId)
    const additions = preferred && !eligible.slice(-40).includes(preferred)
      ? [preferred, ...eligible.slice(-39)] : eligible.slice(-40)
    const loc = normalizeLocale(options?.locale || activeLocale(), 'zh')
    const baseText = base ? await store.exportResume(base.id) : ''
    let merged = null
    if (base && baseText.trim()) {
      const resolvedModel = (typeof options?.model === 'string' && options.model.trim()) || await defaultModelRoute()
      const allowAiMerge = options?.explicitAi === true || control.config.sendToModel === true
      merged = await mergeEvidenceIntoResume({
        llm: (resolvedModel && allowAiMerge) ? ctx.llm : null,
        config: resolvedModel ? llmCallConfig(control.config, resolvedModel, options?.explicitAi === true ? { sendToModel: true } : {}) : control.config,
        baseMarkdown: baseText,
        baseTitle: base.trackTitle || base.title || '',
        additions,
        locale: loc,
      })
    }
    return store.proposeResume({
      title: loc === 'en' ? 'Resume Update' : '简历更新',
      baseId: base?.id,
      items: additions.map(item => ({ evidenceIds: [item.id], text: item.text })),
```

</details>

**依据 11 · 源码核查**：[src/career.mjs:1852-1856](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/career.mjs#L1852-L1856)

导出需要已批准。

```text
  async exportResume(id) {
    const state = await this.state();
    const resume = findRecord(state.resumes, id, 'resume');
    if (resume.status !== 'approved') throw new Error('Only a human-approved resume version can be exported.');
    return resumeMarkdown(state, resume);
```

#### 缺口

- 未确认实际模型提供方数据处理条款和撤销后外部数据去向。
  **影响**：不能用本地标记保证外部删除或保密。
  **进一步探讨**：采用隔离 profile 和虚构对话核对请求摘要、批准及导出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 这套流程适用范围、退出、验证和代价是什么？

**研究主题**：效果与总成本、采用判断

#### 完整回答

目前合理的有限试用是符合兼容版本的个人 DSH 使用者，用独立 profile、公开岗位和虚构或已明确可共享的工作事例，先检查手工录入、对照、待审与导出。数字、岗位有效性和个人成就在审批前回原件核实；若未确认模型授权，就保留默认不自动送模，也避免显式模型动作。系统日历等集成随 OS 变化，README 将完整原生日程体验限于 macOS，不能据此承诺其他平台完成相同操作。

首次成本包括配置目标招聘板、数据边界及模板，持续成本包括模型费用、岗位复核、与自己的求职目录对账。停用和撤销前应区分已有导出、宿主原对话及插件副本，插件擦除不会替代外部系统处理。处理的资料高度个人化，若已有更轻单用户表格、缺少可共享素材或仅偶尔投递，维护一套工作台的新增负担可能不合适。作者工作流定义验证建立在构建、测试与打包，但本轮未执行或独立读取其实际 CI 状态。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:252-263](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/README.md#L252-L263)

作者列兼容、装载和原生日程平台。

<details>
<summary>查看原文（12行）</summary>

````text
需要 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) `>=0.2.2-rc.5 <0.3.0` 与 Node.js `>=22`（使用 AI 能力前需在 DSH 中配置至少一个模型）。

- **界面安装（推荐）**：打开 DeepSeek Harness → 左侧栏 **插件** → **添加插件** → 填入 `dsh-niuma-broker`（或 [Releases](https://github.com/Nimbus318/dsh-niuma-broker/releases/latest) 下载的 `dsh-niuma-broker-0.2.1.tgz` 本地路径）→ **安装并启用**。
- **CLI 安装**（桌面端需先完全退出；Web 端将 `desktop` 改为 `web`）：

```bash
dsh plugin --profile desktop add dsh-niuma-broker
# 推荐搭配全屏悬浮对话窗（可选）
dsh plugin --profile desktop add dsh-duangduang-chat
```

> 最佳体验平台为 **macOS**（原生支持系统日历、提醒事项与 Things 同步），Linux / Windows 支持核心简历、岗位与洞察功能。
````

</details>

**依据 2 · 源码核查**：[src/host.mjs:369-386](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L369-L386)

按 profile 建构本地 store，浏览器命名空间不做隔离保证。

<details>
<summary>查看原文（18行）</summary>

```text
  // Collision-resistant namespace for same-origin browser storage isolation (not a security boundary).
  const profileKey = createHash('sha256').update(String(ctx.profileContext.dir || '')).digest('hex').slice(0, 12)
  // Never read uninjected services directly on ctx when ctx.get exists: Cordis throws when optional services are disabled.
  const optionalService = key => {
    try {
      return typeof ctx.get === 'function' ? (ctx.get(key) ?? null) : (ctx?.[key] ?? null)
    } catch {
      return null
    }
  }
  const registry = () => optionalService('workspaceRegistry')
  const resolveProjects = source => source.id === SESSION_SOURCE
    && !source.projects.includes('*') && source.projects.some(project => project.startsWith(WORKSPACE_SCOPE_PREFIX))
      ? resolveSessionProjects(source.projects, registry()) : undefined
  const profileStore = new ProfileStore({ dir, defaultConfig: DEFAULT_CONFIG })
  await profileStore.init({ freshInstallVersion: PLUGIN_VERSION })
  const store = new CareerStore({ file: join(dir, 'career.json'), engine: profileStore.careerEngine(), resolveProjects })
  let control = await profileStore.snapshot({ withJds: true })
```

</details>

**依据 3 · 源码核查**：[.github/workflows/ci.yml:28-43](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/.github/workflows/ci.yml#L28-L43)

固定 CI 配置声明构建、测试、打包。

<details>
<summary>查看原文（16行）</summary>

```text
      - name: Install CJK fonts for the PDF round-trip test
        timeout-minutes: 4
        run: bash scripts/ci/install-cjk-fonts.sh

      - name: Build client bundle
        run: npm run build

      - name: Run full test suite
        # The transport and PDF round-trip tests each launch a local Chromium process.
        run: node --test --test-concurrency=1 test/*.test.mjs

      - name: Pack candidate and checksum
        run: |
          node pack-release.mjs
          cd artifacts
          sha256sum -- *.tgz > SHA256SUMS.txt
```

</details>

**依据 4 · 源码核查**：[src/host.mjs:2415-2443](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L2415-L2443)

撤销、选配擦除与后台队列清理的实际入口。

<details>
<summary>查看原文（29行）</summary>

```text
        case 'forget': {
          const sourceId = typeof body.source === 'string' ? body.source.trim() : ''
          const isRecordingSource = sourceId.startsWith(RECORDING_PREFIX) && sourceId.length > RECORDING_PREFIX.length
          if (!SOURCES.has(sourceId) && !isRecordingSource) {
            throw new Error(loc === 'en' ? 'Please select a valid source to revoke.' : '请选择一个要撤销的来源。')
          }
          invalidate()
          recentChatProvenance.clear()
          const rawRecId = isRecordingSource ? sourceId.slice(RECORDING_PREFIX.length) : ''
          const { view } = await profileStore.forgetSourceAtomic({
            sourceId,
            erase: Boolean(body.erase),
            isRecordingSource,
            rawRecId,
            sessionSourceId: SESSION_SOURCE,
            now: store.timestamp(),
          })
          control = view
          controlEpoch += 1
          cachedView = null
          cachedMarket = null
          inspector?.touch?.()
          if (sourceId === SESSION_SOURCE) {
            sessionGrant = undefined
            pendingTurns.clear()
            wakeAt = null
          }
          publish('source.revoked', { sourceId })
          return { revoked: true, erased: Boolean(body.erase) }
```

</details>

**依据 5 · 源码核查**：[src/career.mjs:389-411](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/career.mjs#L389-L411)

导出递归校验保存履历及相关版本。

<details>
<summary>查看原文（23行）</summary>

```text
function resumeMarkdown(state, resume, visited = new Set()) {
  if (visited.has(resume.id)) throw new Error('The resume version history is circular.');
  visited.add(resume.id);
  if (Array.isArray(resume.evidenceIds) && resume.evidenceIds.length) {
    referencedEvidence(state, resume.evidenceIds, true);
  }
  if (resume.kind === 'import') return resume.text;
  if (resume.kind === 'revised') {
    if (resume.baseId) {
      const base = findRecord(state.resumes, resume.baseId, 'base resume');
      if (!['pending', 'approved'].includes(base.status)) throw new Error('这版简历的原稿已经撤销或忽略。');
      resumeMarkdown(state, base, visited);
    }
    return resume.text;
  }
  if (resume.kind === 'tailored') {
    if (!resume.baseId && typeof resume.text === 'string') return resume.text;
    const base = findRecord(state.resumes, resume.baseId, 'base resume');
    if (resume.variant === 'conversation') {
      if (!['pending', 'approved'].includes(base.status)) throw new Error('这版简历的原稿已经撤销或忽略。');
      return applyResumeConversation(resumeMarkdown(state, base, visited), resume.items);
    }
    if (base.status !== 'approved') throw new Error('A base resume requires explicit human approval.');
```

</details>

#### 缺口

- 缺少本版本的实际宿主、真实模型、市场覆盖与完成求职任务所耗时的证据。
  **影响**：只建议低风险试用，不推导自动化收益。
  **进一步探讨**：离线用虚构项目验证回滚，再按实际授权核对数据完整性和人工投入。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证在撤销授权后更易核对已有成果的去向？

**研究主题**：新假设与验证

#### 完整回答

可验证的补充是一个不含正文的撤销回执，告诉用户哪些读取已停止、哪些本地成果或派生简历已失效、哪些副本只能手工处理。现有实现抓取受影响证据和简历的内部 ID，二选一执行撤销或擦除，并能清本地排队和部分派生状态；返回给用户的 revoked/erased 不等于能定位外部分发的每一个副本。回执应从已知本地状态生成，外部模型和已经手工导出的去向只能保留待核对。

用同一个虚构证据生成主版和岗位版本，另保存一份可控的导出，然后分别走撤销及擦除，记录两种界面对受影响数据定位、误认外部已删和完成时间的差别。如果现有设置已能让操作者完备核对这些对象，或增加回执反而让外部去向显得过于确定，则设计失去价值。

#### 证据与依据

**依据 1 · 源码核查**：[src/profile-store.mjs:876-895](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/profile-store.mjs#L876-L895)

事务预先计算受影响的本地证据和简历。

<details>
<summary>查看原文（20行）</summary>

```text
  async forgetSourceAtomic({ sourceId, erase = false, isRecordingSource = false, rawRecId = '', sessionSourceId = 'dsh-session', now = new Date().toISOString() }) {
    return this.transact(async (view) => {
      const coreBefore = view.career
      const forgottenEvidenceIds = new Set(
        (coreBefore.evidence ?? []).filter(ev => ev.sourceId === sourceId).map(ev => ev.id),
      )
      const forgottenResumeIds = new Set(
        (coreBefore.resumes ?? [])
          .filter(r => [...resumeEvidenceIds(coreBefore.resumes, r.id)].some(eid => forgottenEvidenceIds.has(eid)))
          .map(r => r.id),
      )
      if (erase) {
        applyForgetSourceToCareerState(view.career, sourceId, now)
      } else {
        applyRevokeSourceToCareerState(view.career, sourceId, now)
      }

      view.drafts = []
      if (erase) {
        view.jobMatches = {}
```

</details>

**依据 2 · 源码核查**：[src/profile-store.mjs:932-951](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/profile-store.mjs#L932-L951)

本地游标、记录和备份处理有各自作用范围。

<details>
<summary>查看原文（20行）</summary>

```text
      if (sourceId === sessionSourceId) {
        view.cursors = {}
        if (view.watch) view.watch = { ...view.watch, sessionNextRun: null, pendingSessionIds: [] }
      }
      if (sourceId === 'transcript' && erase) view.interviewNotes = []
      if (isRecordingSource && erase) {
        view.recordings = (view.recordings ?? []).filter(row => row.sourceId !== rawRecId)
        view.interviewNotes = (view.interviewNotes ?? []).filter(row => row.recordingSourceId !== rawRecId && row.sourceId !== sourceId)
      }
      if (erase) {
        view.pendingBackupErase = true
      }
      return { forgottenEvidenceIds, forgottenResumeIds }
    }, { bumpAuthEpoch: true }).then(async out => {
      if (erase) {
        await withFileLock(this.backupsLockTarget, () => rm(this.backupsDir, { recursive: true, force: true }))
        await this.transact(view => {
          view.pendingBackupErase = false
        }, { withCatalog: false, withEvals: false, withJds: false })
      }
```

</details>

**依据 3 · 源码核查**：[src/host.mjs:2421-2443](https://github.com/Nimbus318/dsh-niuma-broker/blob/6463e6d5843898d81584418e4358ed65f1dad818/src/host.mjs#L2421-L2443)

对外控制台回执只返回撤销与擦除布尔量。

<details>
<summary>查看原文（23行）</summary>

```text
          invalidate()
          recentChatProvenance.clear()
          const rawRecId = isRecordingSource ? sourceId.slice(RECORDING_PREFIX.length) : ''
          const { view } = await profileStore.forgetSourceAtomic({
            sourceId,
            erase: Boolean(body.erase),
            isRecordingSource,
            rawRecId,
            sessionSourceId: SESSION_SOURCE,
            now: store.timestamp(),
          })
          control = view
          controlEpoch += 1
          cachedView = null
          cachedMarket = null
          inspector?.touch?.()
          if (sourceId === SESSION_SOURCE) {
            sessionGrant = undefined
            pendingTurns.clear()
            wakeAt = null
          }
          publish('source.revoked', { sourceId })
          return { revoked: true, erased: Boolean(body.erase) }
```

</details>

#### 缺口

- 没有真实使用者的撤销工作流记录。
  **影响**：不能预设新增提示降低错误判断。
  **进一步探讨**：先对现有 UI 做同一输入测试，再验证候选改动。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
