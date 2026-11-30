# 同花顺金融数据

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[3484eec](https://github.com/Hithink-Tech-Org/Financial-API/tree/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance)

<!-- BEGIN META -->
[![GitHub ★ 4,718](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C718&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Hithink-Tech-Org/Financial-API) [![npm 30d 697](https://img.shields.io/static/v1?label=npm+30d&message=697&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hithink-tech/dsh-finance) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hithink-tech/dsh-finance)
<!-- END META -->

> **功能**：在 DeepSeek Harness 接入同花顺金融数据，显示行情、财报与图表，并保存可回访和刷新的工作台看板。

> **亮点**：把已有金融查询的结果转成 DSH 图表和可保存的修订页面，其受约束的刷新可返回来源。适合反复核对历史专题的使用者。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：自动选源在特定 CLI 上会回退远端。应检查实际来源和记录时间，再解读页面上的刷新时间。[Q03](#research-q03)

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
  - [Q01 · 可回访的看板比一次 CLI 查询多什么？](#detail-section-11)
  - [Q02 · 如何从 DSH 接到 CLI、图表及账号？](#detail-section-12)
  - [Q03 · 本地优先是否意味着一定离线？](#detail-section-13)
  - [Q04 · 账户、自动同步与保存范围有什么副作用？](#detail-section-14)
  - [Q05 · 怎样判断现有工作流是否值得迁移？](#detail-section-15)
  - [Q06 · 在看板固化来源回执能否减少误读？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：获准使用历史行情和财报的人可用 DSH 把一次取数保存成之后能回访、核对和刷新的主题看板。[Q01](#research-q01)

手工 CLI 和电子表格可明确存留查询与数据，再独立打开。适配器把图表与复用放进同一会话，仍要核对来源与时间。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 图表卡片 | 呈现已有结构化金融记录 | 字段、时间和来源仍须核对 |
| 可修订看板 | 在不同会话打开页面与回访 | 刷新受绑定和许可范围约束 |
| 本地同步管理 | 维持取数缓存并回查看操作记录 | 只在宿主运行且启用时触发，检查数据库实际时间 |
| 账号连接 | 关联许可的数据来源 | 使用共享 CLI 凭据，切换影响同用户会话 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH、Node 和同花顺 CLI | 是 | 加载适配器与取数命令 | 使用原查询流程 |
| 获准的历史数据和模型账号 | 远端和模型任务需要 | 获取数据并在会话选择渲染 | 可先核对固定离线样例 |
| 本地 DuckDB 与相应覆盖检查 | 选本地日线时必需 | 限制本地选源与记录区间 | 显式本地报错，自动可能远端 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 研究者记录版本和获准的历史日期 | 权限、来源与对照口径清楚 |
| 查看 | 在 DSH 用获准数据做卡片 | 完整日期与字段可复核 |
| 保存 | 导入页并保留页面修订 | 重开可读取，刷新来源可对照 |
| 退出 | 分别处理宿主配置及共享账号 | 原数据表流程可继续，已存内容有清单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配额与环境投入未核 | 配置并复核日期范围 | 已有账号与独立样例 |
| 持续 | 模型和取数配额、磁盘未测 | 核对日期、来源及修订 | 按合格专题页记录 |
| 失败恢复 | 自动远端请求或停机资源未测 | 处理来源、同步或共享账号异常 | 可回到原工具并盘点数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 保留看板 | 保存页面并在其他会话回访 | 实际交接成功率 |
| 辨认来源 | 查询结果含来源与查询完成时间 | 数据完整性与时效 |
| 持续复用 | 版本与查询可分别核查 | 对手工表格的节时 |

> **思考**：自动选源在特定 CLI 上会回退远端。应检查实际来源和记录时间，再解读页面上的刷新时间。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把已有金融查询的结果转成 DSH 图表和可保存的修订页面，其受约束的刷新可返回来源。适合反复核对历史专题的使用者。[Q01](#research-q01) [Q03](#research-q03)

查询绑定限制参数和来源，修订存储为保存与刷新提供冲突提示。数据与账户的正常状态还需依靠当前 CLI 核实。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

自动选源在特定 CLI 上会回退远端。应检查实际来源和记录时间，再解读页面上的刷新时间。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用已许可的历史数据做一页小看板，先对照原表确认记录日及实际来源，再判断定期回访是否有价值。账号或口径不清楚时回到原流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持对话工具、可持久的看板及受限刷新。授权、数据覆盖、兼容性和手工流程对照待核验。

- 已检查：作者 README、包清单、源码路径 dsh-plugins/hithink-finance/README.md、dsh-plugins/hithink-finance/src/host/render.js、dsh-plugins/hithink-finance/src/host/workbench.js、dsh-plugins/hithink-finance/package.json、dsh-plugins/hithink-finance/cordis.patch.yml、dsh-plugins/hithink-finance/src/host/index.js、dsh-plugins/hithink-finance/src/host/workbench-data.js、dsh-plugins/hithink-finance/src/host/account.js、dsh-plugins/hithink-finance/src/host/data-management.js、dsh-plugins/hithink-finance/src/host/workbench-store.js 及固定范围 inventory；组件：dsh-plugins/hithink-finance。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定适配器源码和作者资料。未运行、签入、取数、生成金融建议或观察真实数据；上游实际 CLI、宿主和账户状态未核。
- 下一步：在许可的历史日期样例，用对照表核查记录、实际来源、缺失和完成时间，对比从原表回查的人工步骤。[Q05](#research-q05) [Q06](#research-q06)

**分析版本**

- **仓库**：[Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API)
- **版本号**：0.1.2（[固定提交 3484eec](https://github.com/Hithink-Tech-Org/Financial-API/tree/3484eec4d939a5928ec62c37dd442ffb41fdc1a4)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在页面顶部保存记录日、实际来源和刷新完成时间三栏，并绑定现有修订。用缺数据和来源切换场景验证是否减少误读。[Q06](#research-q06)

在许可的历史日期样例，用对照表核查记录、实际来源、缺失和完成时间，对比从原表回查的人工步骤。[Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 499 | — | — | 8496 |
| .mjs | source | 4 | 556 | 541 | 1 | — |
| .js | source | 46 | 7232 | 6753 | 44 | — |
| .js | test | 9 | 2152 | 2035 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 48](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=48&color=737b86&logo=github)](https://github.com/Hithink-Tech-Org/Financial-API/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=23&color=737b86&logo=github)](https://github.com/Hithink-Tech-Org/Financial-API/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 24](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=24&color=737b86&logo=github)](https://github.com/Hithink-Tech-Org/Financial-API/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有许可金融数据的研究人员，能否在 DSH 中把一次历史数据查询变成可回访且来源可核查的看板？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 可回访的看板比一次 CLI 查询多什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

面向已有该资料授权、在同一研究口径反复查历史数据的研究人员。选一组可核对的历史日线作为例子：先生成含日期区间和来源的卡片，再存成可保存、可重开和必要时刷新参数的专题页。合格交付是一张能再次打开且能从数据表复核记录的页面，并能辨认静态快照与动态查询。手工调用同一 CLI 和表格也可做同样统计，新增的是把结果文件、渲染、页面引用和重取过程串在当前 DSH。作者案例的表现不是本轮实测，也不证明金融推断或投资价值。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugins/hithink-finance/README.md:33-47](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/README.md#L33-L47)

作者描述对话图表、记录明细与静态／动态样例。

<details>
<summary>查看原文（15行）</summary>

```text
### 在对话里问行情，直接看图表卡片

直接说出想看的标的、区间和问题，Agent 会用同花顺金融数据 CLI 的领域 Skills 取数、计算并说明口径。下图是用户在 DSH 中询问冰山冷热与九阳股份近一个月行情的实际对话。 [CLI 能力说明](../../hithink-finance-cli/README.md)

![对话中的双股行情提问和 Agent 给出的交易日区间与复权口径](assets/docs/conversation-answer.png)

同一个会话可以继续追问，使用行情快照、K 线与成交量、折线、排名、财务对比或数据表展示结果。下图是九阳股份的日 K 卡片。移动十字光标可核对单日开高低收和成交量，也可切换观察窗口、拖动或缩放时间轴。卡片的数据表可用来核对明细。

![九阳股份日 K 对话卡片，展示区间切换、十字光标、价格和成交量](assets/docs/conversation-kline.png)

### 从案例游廊带入创作提示词

案例游廊收录官网最佳实践、金融看板和互动应用，可以按场景浏览或搜索。静态样例自带行情快照，支持页内交互和「保存到我的看板」。动态看板用当前连接的金融数据账号取数，支持切换条件和刷新。

「本地市场数据面板」可离线查询 DuckDB 中最多 6 只 A 股、30 个自然日的不复权日线，展示每只股票的实际记录范围。「个股、板块与指数联动」选择「不复权（本地优先）」后，个股日线使用 CLI 选源并显示结果来源。验证本地日线覆盖需要支持交易日历覆盖检查的 CLI。旧版 CLI 的自动选源会使用远端。
```

</details>

**依据 2 · 作者声明**：[dsh-plugins/hithink-finance/README.md:53-63](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/README.md#L53-L63)

作者提出保存、回访、修改与刷新。

<details>
<summary>查看原文（11行）</summary>

```text
### 生成、保存和修改自己的看板

以「单股行情与趋势速览」为例，在案例提示词里补充要看九阳股份，Agent 可以做出包含收盘价、均线、成交额和回撤的看板。下图是会话里显示的保存结果。

![Agent 确认九阳股份看板已保存并展示生成的页面](assets/docs/workbench-save-result.png)

在「工作台 → 我的看板」搜索名称即可回访。点「让 Agent 修改」会在对话中引用这张看板，补充修改要求后发送即可继续调整。需要每次重新取数时，可以让 Agent 制作动态看板，打开后用「刷新数据」更新。

![我的看板中保存的九阳股份静态看板和让 Agent 修改入口](assets/docs/saved-workbench.png)

作品可以在切换会话或重启 DSH 后再次打开。「设置 → 看板目录」可以切换保存位置，并选择是否复制当前作品。相同作品会跳过，遇到内容冲突时会提示处理。
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/render.js:167-193](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/render.js#L167-L193)

工具对已有数据做视图转换。

<details>
<summary>查看原文（27行）</summary>

```text
export function createRender({ signal, getWorkspacePolicy }) {
  return async (input, exec) => {
    const callSignal = AbortSignal.any([signal, exec.signal]);
    try {
      if (callSignal.aborted) throw cancelled();
      if (Object.hasOwn(input, 'data') === Object.hasOwn(input, 'file')) {
        throw invalid('请从 data 和 file 中选择一种数据来源。');
      }
      const source = input.file === undefined ? input.data
        : await readResultFile(input.file, exec.agent?.session, getWorkspacePolicy(exec), callSignal);
      if (callSignal.aborted) throw cancelled();
      return { ok: true, view: normalizeView(input, source) };
    } catch (error) {
      return { ok: false, error: publicError(error) };
    }
  };
}

const string = { type: 'string' };
const path = { type: 'array', items: { oneOf: [string, { type: 'integer' }] } };

export function renderTool(execute) {
  return {
    name: TOOL_NAME,
    description: '将已有金融数据呈现为 DSH 对话中的表格、图表或隔离的自定义组件。传入 JSON 或会话工作区中的 JSON 文件，选择字段和展示模板。',
    parameters: {
      data: { type: 'json', description: '已有记录、记录数组或 CLI JSON 响应。与 file 二选一。' },
```

</details>

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench.js:236-252](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench.js#L236-L252)

导入工具处理持久复用和修订约束。

<details>
<summary>查看原文（17行）</summary>

```text
export function workbenchImportTool(workbench, getWorkspacePolicy) {
  return defineTool({
    name: 'hithink_finance_workbench_import',
    description: '将完成的金融数据看板保存到本机金融数据工作台。可在其他会话查找或读取当前看板库中已保存的作品，并沿用原 ID 保存新版。',
    parameters: {
      action: { type: 'string', description: 'save 保存（默认），list 按更新时间查找看板，get 读取指定看板的位置和一段 HTML。' },
      file: { type: 'string', description: '保存时必填。会话工作区内的 UTF-8 .html 或 .htm 文件，最大 1 MiB。' },
      title: { type: 'string', description: '保存时必填。看板在工作台中显示的标题。' },
      id: { type: 'string', description: '读取或更新已有看板时传入其 ID。' },
      revision: { type: 'integer', description: '读取引用看板时使用引用版本。更新或续读必填，沿用读取或保存回执中的版本。' },
      expectedDirectory: { type: 'string', description: '读取引用看板时使用引用目录。更新或续读必填，沿用引用或工具回执中的目录，核对当前看板库。' },
      search: { type: 'string', description: '查找时可选。按看板标题关键词筛选，最多返回 50 条。' },
      offset: { type: 'integer', description: '读取时可选。传入上次读取返回的 nextOffset 继续读取 HTML。' },
    },
    timeoutMs: 10_000,
    output: { schema: { type: 'json' }, render: (_args, result) => [{ type: 'text', text: JSON.stringify(result) }] },
    execute: (input, exec) => workbench.importPage(input, exec, getWorkspacePolicy),
```

</details>

#### 缺口

- 没有真实历史资料的同任务对照。
  **影响**：不能证实看板减少取数错误或截点手工复核。
  **进一步探讨**：用获准的固定日期数据比较表格与看板，回查记录日期、来源及修改结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 如何从 DSH 接到 CLI、图表及账号？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

宿主补丁装配独立包，入口先解析作为运行依赖的同花顺 CLI，再接入 CLI 的领域 Skill 和 shell；Web 工作台有另一个出口。适配器注册渲染工具与看板导入，前者读取内联 JSON 或经当前会话策略允许的文件，把现有数据转成视图。看板刷新可由工作台 Host 桥传入受约束的查询。账号与缓存管理走同一 CLI，Web 账号操作记录调用会话的 peer 上下文。版本要求来自清单，CLI 依赖声明 latest，单独确认插件版本不足以保证实际安装的查询能力一致。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/hithink-finance/package.json:8-15](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/package.json#L8-L15)

Host 与 Web 出口分离。

```text
  "main": "./src/host/index.js",
  "exports": {
    ".": "./src/host/index.js",
    "./client": "./dist/client.js",
    "./package.json": "./package.json",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json"
  },
```

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/package.json:27-52](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/package.json#L27-L52)

客户端构建、运行版本和 CLI 最新依赖声明。

<details>
<summary>查看原文（26行）</summary>

```text
  "scripts": {
    "build": "node scripts/sync-workbench-samples.mjs && node scripts/build-client.mjs",
    "pretest": "node scripts/sync-workbench-samples.mjs",
    "test": "node --test",
    "verify:release-package": "node scripts/verify-release-package.mjs",
    "prepack": "npm run build"
  },
  "engines": {
    "node": "^22.13.0 || >=24.0.0",
    "dsh": ">=0.2.0-rc.1"
  },
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    }
  },
  "dependencies": {
    "@hithink-tech/hithink-finance-cli": "latest"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-tools": ">=0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.2-alpha.2 || ^0.2.3-alpha.1",
    "@deepseek-ai/dsh-typert-protocol": ">=0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.2-alpha.2 || ^0.2.3-alpha.1"
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/cordis.patch.yml:1-3](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/cordis.patch.yml#L1-L3)

独立包的实际 Cordis 挂载。

```text
- insert:
    - id: hithink-finance
      name: '@hithink-tech/dsh-finance'
```

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/index.js:18-47](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/index.js#L18-L47)

从 CLI 与技能装配到图表和导入、工作台服务。

<details>
<summary>查看原文（30行）</summary>

```text
export async function apply(ctx) {
  const cliPackage = resolveCliPackage();
  await mountFinanceSkills(ctx, cliPackage.directory);
  mountFinanceShell(ctx, cliPackage.entry);

  const lifetime = new AbortController();
  const cli = createCliRunner({ resolvePackage: () => cliPackage });
  const account = createAccount(cli, lifetime.signal);
  const data = createDataManagement({ cli, signal: lifetime.signal });
  const workbench = createWorkbench({
    cli, profileDirectory: ctx.get('profileContext')?.dir, signal: lifetime.signal,
    templates: workbenchTemplates, getTemplateHtml, getTemplateSample,
  });
  function getWorkspacePolicy(exec) {
    const session = exec.agent?.session;
    return session ? ctx.get('sandboxPolicy')?.resolve({ session }) : undefined;
  }
  const execute = createRender({ signal: lifetime.signal, getWorkspacePolicy });
  const pending = new Set();
  ctx.tools.register(defineTool({
    ...renderTool((args, exec) => {
      const operation = execute(args, exec);
      pending.add(operation);
      return operation.finally(() => pending.delete(operation));
    }),
    timeoutMs: 10_000,
  }));
  ctx.tools.register(workbenchImportTool(workbench, getWorkspacePolicy));

  mountFinanceBridge(ctx, account, workbench, data);
```

</details>

**依据 5 · 源码核查**：[dsh-plugins/hithink-finance/src/host/index.js:99-125](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/index.js#L99-L125)

浏览器服务使用调用者上下文进入账号操作。

<details>
<summary>查看原文（27行）</summary>

```text
    bridge.plugin(class FinanceAccountService extends TypertRemoteService {
      constructor(serviceCtx) {
        super(serviceCtx, accountNamespace);
      }

      status() {
        return account.status();
      }

      start(requesterId, signal) {
        return account.start(this.ctx.invocation?.peer.id, requesterId, signal);
      }

      cancel(requesterId, attemptId) {
        return account.cancel(this.ctx.invocation?.peer.id, requesterId, attemptId);
      }

      loginApiKey(key) {
        return account.loginApiKey(this.ctx.invocation?.peer.id, key);
      }

      selectMethod(method) {
        return account.selectMethod(this.ctx.invocation?.peer.id, method);
      }

      logout(confirm) {
        return account.signOut(this.ctx.invocation?.peer.id, confirm);
```

</details>

**依据 6 · 源码核查**：[dsh-plugins/hithink-finance/src/host/render.js:167-193](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/render.js#L167-L193)

渲染处理数据源、工作区与取消。

<details>
<summary>查看原文（27行）</summary>

```text
export function createRender({ signal, getWorkspacePolicy }) {
  return async (input, exec) => {
    const callSignal = AbortSignal.any([signal, exec.signal]);
    try {
      if (callSignal.aborted) throw cancelled();
      if (Object.hasOwn(input, 'data') === Object.hasOwn(input, 'file')) {
        throw invalid('请从 data 和 file 中选择一种数据来源。');
      }
      const source = input.file === undefined ? input.data
        : await readResultFile(input.file, exec.agent?.session, getWorkspacePolicy(exec), callSignal);
      if (callSignal.aborted) throw cancelled();
      return { ok: true, view: normalizeView(input, source) };
    } catch (error) {
      return { ok: false, error: publicError(error) };
    }
  };
}

const string = { type: 'string' };
const path = { type: 'array', items: { oneOf: [string, { type: 'integer' }] } };

export function renderTool(execute) {
  return {
    name: TOOL_NAME,
    description: '将已有金融数据呈现为 DSH 对话中的表格、图表或隔离的自定义组件。传入 JSON 或会话工作区中的 JSON 文件，选择字段和展示模板。',
    parameters: {
      data: { type: 'json', description: '已有记录、记录数组或 CLI JSON 响应。与 file 二选一。' },
```

</details>

#### 缺口

- 未运行具体 DSH／Node／CLI 组合。
  **影响**：不能保证所有声明兼容版本均能使用。
  **进一步探讨**：选用独立测试配置，记录实际 CLI 与宿主版本、静态页和许可历史数据的工具可见情况。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地优先是否意味着一定离线？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

看板必须声明绑定，刷新调用只能改变声明允许的参数和来源，宿主再次验证查询范围；同一页面和修订的同查询可共享在途请求，且查询并行有限。日线选择 local 时要求 CLI 提供交易日历覆盖验证，否则返回升级提示。auto 在旧 CLI 下会改查远端，配置本地优先不能据此承诺无网络或无配额。宿主检查实际 local／remote／mixed 来源，显式选源不匹配则报错。结果给出 fetchedAt 和可选 requestId，前者是查询收据生成时间；行情的记录日仍须从具体数据字段核对。最新数据日期可能落后于当前时间。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench.js:87-111](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench.js#L87-L111)

验证修订、绑定、并发、远端账号并执行查询。

<details>
<summary>查看原文（25行）</summary>

```text
  async function query({ pageId, revision, name, params, source, expectedDirectory }) {
    const page = library.has(pageId) ? await templateDocument(pageId) : await store.get(pageId, signal, expectedDirectory);
    if (page.revision !== undefined && (!isRevision(revision) || revision !== page.revision)) {
      throw pageError('CONFLICT', '页面已更新，请重新打开后再刷新。');
    }
    const binding = page.queries.find((entry) => entry.name === name);
    if (!binding) throw invalidQuery('当前页面未声明此查询。');
    const request = queryArguments(binding, params, source);
    const key = JSON.stringify([pageId, page.revision, request.argv]);
    const active = inFlight.get(key);
    if (active) return active;
    if (inFlight.size >= maxConcurrentQueries) throw pageError('BUSY', '正在刷新其他数据，请稍后重试。');
    const operation = (async () => {
      await validateBinding(binding, request.params, []);
      if (request.source === 'remote' ||
        !['market.history', 'market.history-batch', 'market.adjustment-factors'].includes(binding.command)) {
        await checkRemoteAccount();
      }
      return runPageQuery(cli, binding, request, signal);
    })();
    inFlight.set(key, operation);
    try {
      return await operation;
    } finally {
      inFlight.delete(key);
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:121-130](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench-data.js#L121-L130)

限制页面动态参数和来源。

<details>
<summary>查看原文（10行）</summary>

```text
export function queryArguments(binding, params = {}, source = binding.source) {
  if (!isRecord(params) || Object.keys(params).some((key) => !binding.inputs.includes(key))) {
    throw invalidQuery('只能修改页面声明允许的查询参数。');
  }
  if (!binding.sources.includes(source)) throw invalidQuery('页面未声明此数据源。');
  const rule = commands.get(binding.command);
  const args = { ...binding.params, ...params };
  validateArgs(rule, args);
  return { source, params: args, argv: ['--source', source, ...binding.command.split('.'),
    ...Object.entries(args).flatMap(([key, value]) => [`--${key}`, String(value)])] };
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:227-256](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench-data.js#L227-L256)

覆盖能力缺失时的分支、CLI 实际来源及回执处理。

<details>
<summary>查看原文（30行）</summary>

```text
export async function runWorkbenchQuery(cli, command, { source, argv }, signal, maxCaptureBytes = 512 * 1024) {
  const localPanel = command === 'db.query';
  try {
    let args = localPanel ? ['--db', await requireLocalDatabase(cli, signal), ...argv] : argv;
    if (source !== 'remote' && ['market.history', 'market.history-batch'].includes(command) &&
        (await schema(cli, command, signal)).coverage !== 'trading-calendar') {
      if (source === 'local')
        throw new FinanceError('FINANCE_WORKBENCH_CLI_UPGRADE', '当前 CLI 版本无法验证本地日线覆盖。请更新金融数据插件。');
      source = 'remote';
      args = ['--source', source, ...argv.slice(2)];
    }
    const envelope = checkedEnvelope(await cli.run(args, {
      signal, timeoutMs: 25_000, maxCaptureBytes,
    }), command);
    const actual = envelope.meta?.source ?? (localPanel ? 'local' : undefined);
    if (!['local', 'remote', 'mixed'].includes(actual) || (source !== 'auto' && actual !== source)) {
      throw new FinanceError('FINANCE_WORKBENCH_SOURCE_MISMATCH', 'CLI 返回的数据来源与页面要求不一致。');
    }
    const id = requestId(envelope.meta?.request_id ?? envelope.meta?.requestId);
    let data = envelope.data;
    if (localPanel) data = { item: data };
    if (command === 'market.history' && actual === 'local' && Array.isArray(data))
      data = localHistoryPayload(data);
    return { data, meta: { source: actual, fetchedAt: new Date().toISOString(), ...(id ? { requestId: id } : {}) },
      truncated: envelope.meta?.truncated === true };
  } catch (error) {
    if (localPanel && error?.code === 'CLI_INTERNAL_ERROR') {
      throw new FinanceError(error.code, '无法打开本地行情库。请等待同步完成，或在设置中检查本地数据。', error.requestId);
    }
    throw safeQueryError(error);
```

</details>

#### 缺口

- 未独立核对 CLI 确切版本、实际覆盖、数据授权与远端延迟。
  **影响**：无法承诺查询完整或总是离线。
  **进一步探讨**：固定查询区间，分别回读显式本地及自动来源的元数据和实际记录日期。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 账户、自动同步与保存范围有什么副作用？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

账户设置与同一系统用户的 CLI 共用，这是作者披露的状态边界。宿主 API Key 登录把值作为 CLI 输入，退出要从具体 UI peer 确认；关闭插件时停止活动授权和维护。定时同步默认禁用，只在宿主运行且命中设定时间时尝试，按同一数据库维护记录和时段去重。回执区分最近动作、最近同步与最近成功同步，失败不会等同成功。看板 HTML 保存为不可变修订，原子申领修订号，冲突报错。相关切换、退出与卸载是不同动作，不能从宿主卸载推断 CLI 凭据、数据库或已保存看板已删除。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugins/hithink-finance/README.md:17-31](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/README.md#L17-L31)

作者披露共享身份和主机运行中的本地同步。

<details>
<summary>查看原文（15行）</summary>

```text
### 用 OAuth 或 API Key 连接账号

在「设置 → 账号连接」点击「连接账号」，即可打开同花顺官方 OAuth 授权窗口，扫码并确认。等待授权时，侧栏会显示状态，可以点「打开授权窗口」继续，或点「取消授权」。

![侧栏等待同花顺 OAuth 授权，提供继续打开和取消入口](assets/docs/oauth-authorization.png)

也可以在设置中输入 API Key，验证通过后即可取数。两种方式都保存时，可以从设置切换当前连接。凭据与同一系统用户下的同花顺金融数据 CLI 共用，切换或断开会同步影响该用户的其他 CLI 会话。

![账号已通过 OAuth 连接，旁边显示已保存的 API Key 和切换按钮](assets/docs/account-connection.png)

### 管理和自动同步本地数据

打开「设置 → 本地数据」，可查看 CLI 当前使用的 DuckDB、行情截至日期和同步记录。首次使用可初始化数据库，之后可以立即同步、校验数据或重建复权因子。同步使用「账号连接」中启用的凭据。已经在同一台电脑配置好 CLI 的用户可以复用原有数据库。

「启用每日定时同步」可设置北京时间的运行时刻，预填为 08:00。同步在 DSH 宿主运行时执行。关机或退出后错过的任务可以用「立即同步」补做。Desktop 和 Web 使用同一数据库时共用该时段的同步记录。
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/src/host/account.js:186-211](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/account.js#L186-L211)

凭据操作、退出确认和关闭等待。

<details>
<summary>查看原文（26行）</summary>

```text
  function loginApiKey(peer, value) {
    const key = typeof value === 'string' ? value.trim() : '';
    if (!key || Buffer.byteLength(key, 'utf8') > 16 * 1024 || /[\u0000-\u001f\u007f]/.test(key)) {
      return failure(new FinanceError('FINANCE_INVALID_API_KEY_INPUT', '请输入单行 API Key。'), snapshot);
    }
    return changeCredential(peer, ['auth', 'login', '--method', 'api-key', '--api-key-stdin'], 'auth.login', key);
  }

  function selectMethod(peer, method) {
    if (method !== 'oauth' && method !== 'api-key') {
      return failure(new FinanceError('FINANCE_INVALID_AUTH_METHOD', '请选择账号授权或 API Key。'), snapshot);
    }
    return changeCredential(peer, ['auth', 'use', method], 'auth.use');
  }

  function signOut(peer, confirm) {
    if (!peer || confirm !== true) {
      return failure(new FinanceError('AUTH_CONFIRM_REQUIRED', '请在插件账号页确认退出共享的本机凭证。'), snapshot);
    }
    return changeCredential(peer, ['auth', 'logout'], 'auth.logout');
  }

  async function close() {
    const active = attempt;
    active?.controller.abort();
    await Promise.all([active?.done, change]);
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/index.js:47-55](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/index.js#L47-L55)

定时槽、关闭和有序等待。

```text
  mountFinanceBridge(ctx, account, workbench, data);
  const syncClock = setInterval(() => { void data.tick().catch(() => {}); }, 15_000);
  syncClock.unref();
  void data.tick().catch(() => {});
  ctx.effect(() => async () => {
    clearInterval(syncClock);
    lifetime.abort();
    await Promise.allSettled([account.close(), workbench.close(), data.close(), ...pending]);
  });
```

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/data-management.js:158-173](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/data-management.js#L158-L173)

成功与失败回执分开记。

<details>
<summary>查看原文（16行）</summary>

```text
  async function flushReceipt(filename) {
    const receipt = completed.get(filename);
    if (!receipt) return;
    const { root, jobId, finished } = receipt;
    await writeLocked(root, undefined, async () => {
      const state = await readJson(filename, {});
      if (state.active?.id !== jobId) return;
      delete state.active;
      state.lastAction = finished;
      if (finished.action === 'sync') {
        state.lastSync = finished;
        if (finished.ok && finished.quality?.passed !== false) state.lastSuccessfulSync = finished;
      }
      await writeAtomic(filename, JSON.stringify(state), { replace: true });
    });
    if (completed.get(filename) === receipt) completed.delete(filename);
```

</details>

**依据 5 · 源码核查**：[dsh-plugins/hithink-finance/src/host/data-management.js:190-235](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/data-management.js#L190-L235)

原子维护和单时段控制。

<details>
<summary>查看原文（46行）</summary>

```text
    const job = await writeLocked(root, signal, async () => {
      const state = await readJson(filename, {});
      if (slot) {
        const settings = await schedule();
        const alreadySynced = [state.lastSync?.startedAt, state.lastSync?.finishedAt].some((time) =>
          Number.isFinite(time) && dayFormat.format(time) + ' ' + timeFormat.format(time) === slot);
        if (state.scheduledSlot === slot || alreadySynced || !settings.enabled || settings.time !== slot.slice(-5))
          return null;
      }
      if (activeJob(state.active, now())) {
        if (slot) return null;
        throw busy();
      }
      const canRun = action === 'init' ? data.databaseState === 'uninitialized' : data.databaseState === 'ready';
      if (!canRun) {
        if (slot) return null;
        if (data.databaseState === 'busy') throw busy();
        throw dataError('FINANCE_DATA_UNAVAILABLE', data.databaseState === 'uninitialized'
          ? '请先初始化本地数据库。' : '当前数据库状态不支持此操作，请刷新后查看。');
      }
      const active = {
        id: randomUUID(), pid: process.pid, action, trigger: slot ? 'scheduled' : 'manual', startedAt: now(),
      };
      await writeAtomic(filename, JSON.stringify({ ...state, active, database: data,
        ...(slot && { scheduledSlot: slot }) }), { signal, replace: true });
      return active;
    });
    if (!job) return false;
    void track(runJob(filename, root, job, databasePath)).catch(() => {});
    return true;
  }

  async function runClock() {
    if (signal.aborted || clockBusy) return;
    const timestamp = now();
    const time = timeFormat.format(timestamp);
    const slot = dayFormat.format(timestamp) + ' ' + time;
    clockBusy = true;
    try {
      await Promise.allSettled([...completed.keys()].map(flushReceipt));
      if (slot === lastTimerSlot) return;
      const settings = await schedule();
      if (settings.enabled && settings.time === time && await startJob('sync', slot)) lastTimerSlot = slot;
    } finally {
      clockBusy = false;
    }
```

</details>

**依据 6 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-store.js:106-128](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench-store.js#L106-L128)

看板修订不可变申领，设计冲突与失败清理。

<details>
<summary>查看原文（23行）</summary>

```text
async function publish(path, page, signal) {
  if (!(await isManagedDirectory(path))) throw notFound();
  const blob = randomUUID();
  const { html, revision, ...summary } = page;
  const filename = htmlName(revision, blob);
  const staged = [];
  try {
    if (!page.deleted) {
      const document = join(path, filename);
      await writeExclusive(document, html, signal);
      staged.push(document);
      const metadata = join(path, `${blob}.page`);
      await writeExclusive(metadata, JSON.stringify({ ...summary, revision }), signal);
      staged.push(metadata);
    }
    // The revision claim is immutable even after its previous document is retired.
    await writeAtomic(join(path, `${revision}.json`), page.deleted ? '-' : blob, { signal });
    return filename;
  } catch (error) {
    await Promise.allSettled(staged.map((file) => rm(file, { force: true })));
    if (error.code === 'EEXIST') throw conflict();
    throw error;
  }
```

</details>

#### 缺口

- 未运行多进程共享 CLI 或更换账号。
  **影响**：不能量化写冲突，或确认卸载期间所有凭据和看板的状态。
  **进一步探讨**：用独立系统账户／试验目录核对保存冲突、手工与定时运行、卸载后数据位置。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样判断现有工作流是否值得迁移？

**研究主题**：效果与总成本、采用判断

#### 完整回答

有合法数据访问、常需核对同一历史专题且已经用 DSH 的人，可以用获准的短日期历史样例对照手工查询，先测可回读来源和修订，再评估更多用例。初次投入为配置版本、许可、只读查询及看板样稿。持续成本含使用配额、模型与渲染资源、本地数据库维护和纠正口径；本轮无价格和时间数据。失败时辨认账号、刷新、源切换或缺记录，保留原表作为退路。退出前区分注销共享 CLI、撤下宿主和处理已保存内容。若使用制度要求确定离线且选源无法明确，继续用独立的合规数据表。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugins/hithink-finance/README.md:121-146](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/README.md#L121-L146)

作者从连账号到看板回访的流程。

<details>
<summary>查看原文（26行）</summary>

```text
## 快速开始

### 1. 连接数据账号

在「同花顺金融数据 → 设置 → 账号连接」任选一种方式，看到「已连接」后即可取数。

- **同花顺账号（OAuth）** 推荐首次使用。点「连接账号」，在同花顺官方窗口扫码并确认授权。窗口被拦截或误关时，回到设置点「打开授权窗口」。请在运行 DSH 的电脑上完成扫码授权。
- **API Key** 从同花顺金融数据管理页获取 Key，在插件设置点「输入 API Key」，填写后点「验证并启用」。已保存的凭据可以点「使用 API Key」或「使用同花顺账号」切换。 [API Key 管理](https://fuyao.aicubes.cn/admin/)

### 2. 在对话里查一次行情

在 DSH 中选择工作区和可用模型，开启对话并发送下面这句话。展开行情卡片的数据表可核对价格、涨跌幅、数据时点和明细。

> 查询浦发银行和平安银行的最新价和涨跌幅，标明行情时间，并用行情卡片展示。

想保存这两只股票的行情，可在工作台点「快速开始 → 跟着做第一个看板」，按需编辑预填的请求后发送。

> 请对比浦发银行和平安银行的最新价和涨跌幅，显示行情时间，支持手动刷新，缺失项标明状态。把看板保存到同花顺金融数据工作台，命名为「我的双股行情看板」。

### 3. 从案例做自己的可刷新看板

1. 在「案例游廊」打开「个股、板块与指数联动」。先用默认的 `600726.SH`、`881105.TI`、`000300.SH` 看一遍三条走势，再点击「我也要做一个」。
2. 在对话草稿中补充自己的要求，再发送。比如「做一个我的板块观察台，以沪深 300 为基准。显示 20 日和 60 日相对强弱，把三条走势归一到同一起点，再将个股日 K 和成交量放在旁边。保留刷新入口并保存到工作台」。
3. 等 Agent 确认已保存后，从「工作台 → 我的看板」打开作品。用「刷新数据」重新查询，或点「让 Agent 修改」，继续调整标的、比较区间和展示指标。

也可以在「工作台 → 我的看板」点「跟着做第一个看板」，用预填提示词制作一个可刷新的双股行情看板。
```

</details>

**依据 2 · 作者声明**：[dsh-plugins/hithink-finance/README.md:164-172](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/README.md#L164-L172)

作者给出卸载和版本回退步骤。

````text
## 更新与卸载

更新或恢复指定版本时，按[安装步骤](#安装)使用带目标版本号的 npm 包名或该版本的 `.tgz`，再重启 DSH。

卸载可在「插件 → 已安装」操作。也可以从终端执行下面的命令。Desktop 使用自带的 `dsh.cmd`，将 `web` 换成 `desktop`，并在操作前完全退出应用。

```sh
dsh plugin --profile web remove @hithink-tech/dsh-finance
```
````

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:227-251](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench-data.js#L227-L251)

来源和出错可回读的证据边界。

<details>
<summary>查看原文（25行）</summary>

```text
export async function runWorkbenchQuery(cli, command, { source, argv }, signal, maxCaptureBytes = 512 * 1024) {
  const localPanel = command === 'db.query';
  try {
    let args = localPanel ? ['--db', await requireLocalDatabase(cli, signal), ...argv] : argv;
    if (source !== 'remote' && ['market.history', 'market.history-batch'].includes(command) &&
        (await schema(cli, command, signal)).coverage !== 'trading-calendar') {
      if (source === 'local')
        throw new FinanceError('FINANCE_WORKBENCH_CLI_UPGRADE', '当前 CLI 版本无法验证本地日线覆盖。请更新金融数据插件。');
      source = 'remote';
      args = ['--source', source, ...argv.slice(2)];
    }
    const envelope = checkedEnvelope(await cli.run(args, {
      signal, timeoutMs: 25_000, maxCaptureBytes,
    }), command);
    const actual = envelope.meta?.source ?? (localPanel ? 'local' : undefined);
    if (!['local', 'remote', 'mixed'].includes(actual) || (source !== 'auto' && actual !== source)) {
      throw new FinanceError('FINANCE_WORKBENCH_SOURCE_MISMATCH', 'CLI 返回的数据来源与页面要求不一致。');
    }
    const id = requestId(envelope.meta?.request_id ?? envelope.meta?.requestId);
    let data = envelope.data;
    if (localPanel) data = { item: data };
    if (command === 'market.history' && actual === 'local' && Array.isArray(data))
      data = localHistoryPayload(data);
    return { data, meta: { source: actual, fetchedAt: new Date().toISOString(), ...(id ? { requestId: id } : {}) },
      truncated: envelope.meta?.truncated === true };
```

</details>

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/account.js:201-211](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/account.js#L201-L211)

退出不是显示开关，涉及共享凭据。

<details>
<summary>查看原文（11行）</summary>

```text
  function signOut(peer, confirm) {
    if (!peer || confirm !== true) {
      return failure(new FinanceError('AUTH_CONFIRM_REQUIRED', '请在插件账号页确认退出共享的本机凭证。'), snapshot);
    }
    return changeCredential(peer, ['auth', 'logout'], 'auth.logout');
  }

  async function close() {
    const active = attempt;
    active?.controller.abort();
    await Promise.all([active?.done, change]);
```

</details>

#### 缺口

- 未核实可用配额、价格、收入或维修成本。
  **影响**：无法估算每个可复查专题的总成本。
  **进一步探讨**：在同许可和复核标准下记录人工分钟、用量和缺口数。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 在看板固化来源回执能否减少误读？

**研究主题**：新假设与验证

#### 完整回答

候选做法是在页面标题旁强制显示三个独立字段：数据记录区间、实际选源和查询结束时间。将每次成功刷新关联当前修订，缺数据时提示此前数据仍在。源码已提供实际来源与查询时间，修订号可区分当前页面，但是否减少误读、怎样呈现截点未验证。用合成数据分别模拟本地过期、自动转远端和刷新冲突，一组用原界面，一组加回执，测试读者是否区分记录日与查询时点。若误读没减少或被判断为新数据的旧记录增多，则维持现状。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:238-251](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench-data.js#L238-L251)

可复用数据来源和查询完成时间。

<details>
<summary>查看原文（14行）</summary>

```text
    const envelope = checkedEnvelope(await cli.run(args, {
      signal, timeoutMs: 25_000, maxCaptureBytes,
    }), command);
    const actual = envelope.meta?.source ?? (localPanel ? 'local' : undefined);
    if (!['local', 'remote', 'mixed'].includes(actual) || (source !== 'auto' && actual !== source)) {
      throw new FinanceError('FINANCE_WORKBENCH_SOURCE_MISMATCH', 'CLI 返回的数据来源与页面要求不一致。');
    }
    const id = requestId(envelope.meta?.request_id ?? envelope.meta?.requestId);
    let data = envelope.data;
    if (localPanel) data = { item: data };
    if (command === 'market.history' && actual === 'local' && Array.isArray(data))
      data = localHistoryPayload(data);
    return { data, meta: { source: actual, fetchedAt: new Date().toISOString(), ...(id ? { requestId: id } : {}) },
      truncated: envelope.meta?.truncated === true };
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench.js:87-98](https://github.com/Hithink-Tech-Org/Financial-API/blob/3484eec4d939a5928ec62c37dd442ffb41fdc1a4/dsh-plugins/hithink-finance/src/host/workbench.js#L87-L98)

页面修订和查新冲突给出判断依据。

<details>
<summary>查看原文（12行）</summary>

```text
  async function query({ pageId, revision, name, params, source, expectedDirectory }) {
    const page = library.has(pageId) ? await templateDocument(pageId) : await store.get(pageId, signal, expectedDirectory);
    if (page.revision !== undefined && (!isRevision(revision) || revision !== page.revision)) {
      throw pageError('CONFLICT', '页面已更新，请重新打开后再刷新。');
    }
    const binding = page.queries.find((entry) => entry.name === name);
    if (!binding) throw invalidQuery('当前页面未声明此查询。');
    const request = queryArguments(binding, params, source);
    const key = JSON.stringify([pageId, page.revision, request.argv]);
    const active = inFlight.get(key);
    if (active) return active;
    if (inFlight.size >= maxConcurrentQueries) throw pageError('BUSY', '正在刷新其他数据，请稍后重试。');
```

</details>

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
