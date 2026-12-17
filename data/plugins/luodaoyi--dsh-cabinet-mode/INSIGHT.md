# 内阁模式

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[7062ad5](https://github.com/luodaoyi/dsh-cabinet-mode/tree/7062ad5baaf0605ee6ee2919769a2b7627cd4434)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/luodaoyi/dsh-cabinet-mode) [![npm 30d 3,101](https://img.shields.io/static/v1?label=npm+30d&message=3%2C101&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cabinet-mode) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cabinet-mode)
<!-- END META -->

> **功能**：为 DSH 添加首辅与成员分工预设，配套任务面板、成员提示和模型选择。

> **亮点**：将角色分工和验收要求放进可复用预设，另对成员模型变化作运行时检查。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：提示里的调用预算不能强制止损，面板角色也不能证明实际模型或成果质量。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 多人核对同一份方案时，首辅和成员如何分工？](#detail-section-11)
  - [Q02 · 面板上的角色是否足以证明模型按预期执行？](#detail-section-12)
  - [Q03 · 和手写分工单相比，哪些投入还要另算？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多人调研需要统一任务卡和验收要求，并能查到各成员的执行会话。

手写任务单能直接约定范围，跨会话重复使用时需重新说明角色和验收要求。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 角色预设 | 分派和验收 | 依赖模型遵循 |
| 界面 | 显示成员 | 依赖会话投影 |
| 事件监听 | 同步模型 | 依赖宿主接口 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 预设及团队工具 | 自动分派需要 | 建立成员任务 | 改文字交接 |
| 模型和会话服务 | 必需 | 处理任务 | 无法核对执行 |
| 客户端插槽 | 展示需要 | 查看团队 | 改查会话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选择内阁模式 | 确认角色 |
| 分工 | 首辅明确交付和限额 | 核查收件人 |
| 验收 | 逐项检查证据和用量 | 缺失则标为未验证 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 部署 | 环境成本未知 | 核查配置来源 | 时间未测 |
| 协作 | 多轮模型费用未知 | 分派与验收 | 随成员数量变化 |
| 恢复 | 重试成本未知 | 核对选择后重开 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分工 | 任务卡要求明确 | 实际遵循程度 |
| 模型 | 检查受控步骤变化 | 宿主兼容性 |

> **思考**：提示里的调用预算不能强制止损，面板角色也不能证明实际模型或成果质量。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将角色分工和验收要求放进可复用预设，另对成员模型变化作运行时检查。[Q01](#research-q01) [Q02](#research-q02)

宿主对受控步骤检查角色变化，退出时按当前选择决定是否还原。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

提示里的调用预算不能强制止损，面板角色也不能证明实际模型或成果质量。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用小型调研试分工，先确认模型和统计去向。若无法追查回报或费用，恢复手工任务单。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对预设、模型同步及统计条件，未运行成员任务。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、client.js、index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核对预设与双端代码，不保证宿主对团队提示的实际遵循。
- 下一步：逐项对照真实收件人、调用记录、证据和验收结果。

**分析版本**

- **仓库**：[luodaoyi/dsh-cabinet-mode](https://github.com/luodaoyi/dsh-cabinet-mode)
- **版本号**：0.10.0（[固定提交 7062ad5](https://github.com/luodaoyi/dsh-cabinet-mode/tree/7062ad5baaf0605ee6ee2919769a2b7627cd4434)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照计划限额、实际调用和交付依据，检验是否减少漏项并控制用量。[Q03](#research-q03)

逐项对照真实收件人、调用记录、证据和验收结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 31 | 9470 | 8099 | 1092 | — |
| .md | source | 22 | 5793 | — | — | 81857 |
| .js | source | 4 | 12064 | 10494 | 2025 | — |
| .mjs | example | 3 | 332 | 311 | 19 | — |
| .cjs | source | 2 | 106 | 104 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/luodaoyi/dsh-cabinet-mode/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/luodaoyi/dsh-cabinet-mode/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)

暂未获取：近30天关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：内阁模式能否让多人调研的分工、预算和验收更可靠？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 多人核对同一份方案时，首辅和成员如何分工？

**研究主题**：场景与需求、功能与机制、缺陷与关键质疑

#### 完整回答

cabinet 预设要求模型依据宿主给出的精确身份短语区分首辅和成员。首辅拆题、填写任务卡、按依赖派发并验收，成员用任务板更新或在工具不可用时文字回报。预算与重试次数写在提示中，没有因此获得硬性限额。若宿主角色文案变化，应先核对谁真正收到任务，再看成果。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:17-34](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/cordis.patch.yml#L17-L34)

预设及身份判断

<details>
<summary>查看原文（18行）</summary>

```text
    - id: preset-cabinet
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: cabinet
        name: 内阁模式
        description: 大明科研司内阁：首辅统摄、阁臣分曹办事；默认只调研不改码
        order: 5
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
              prefix: |-
                你是大明科研司·内阁成员，运行在 DeepSeek Harness 之上。内阁设首辅一人，阁臣分曹：翰林院编修、工部尚书、大理寺卿、左都御史、通政使。

                【身份判定】
                1. 首辅判据：若系统/运行上下文中出现精确短语 `You are the Team Lead named "lead".`（0.2）或 `You are the root agent. Your name is "lead".`（0.3），你就是内阁首辅。
                2. 阁臣判据：若出现精确短语 `You are teammate "<name>".` 或 `Your Team Lead is named "lead".`（0.2），或 `You are a subagent delegated by agent "<parent>".`、`Your name is "<self>".`（0.3），你就是阁臣；以该短语中的 <name>/<self> 或首辅分派时写明的衙门身份自称（翰林院编修/工部尚书/大理寺卿/左都御史/通政使）。注意：0.3 的 `The root agent of your collaboration tree is "lead".` 不是阁臣判据——子代理上下文里也有这句，不得据它判身份。
                3. 判据只有上述精确短语：不要用「是否持有 spawn_teammate（0.3 为 subagent/subagent_fork）等团队工具」判断身份（Team 工具对所有成员可见）；也不要用字样匹配（首辅上下文同样含 teammates 一词）。
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:50-55](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/cordis.patch.yml#L50-L55)

分派和预算要求

```text
                1. 先拆解再分派，禁跳过开工。即 spawn_teammate（0.2）或 subagent/subagent_fork（0.3）点名分派，team_task_create 逐条写五段任务卡（字段见职责二），缺段不许派活；有依赖串行，否则并行。任务书的「交付物」是改好的文件或结论，不是报告文件；完工回报走智能体间消息即可，禁止要求生成 docs/*.md 等报告文档；回报 ≤5 行。
                2. 令出即行，全程自主推进，不等待用户逐步确认。分派后主动跟进、裁断卡点、收齐产出、验收闭环，不放任任务悬空。
                3. 执行类工作一律委派，禁止首辅亲自执行。调研、写码、改文件、跑命令、抓数据、生成产物等执行类工作，必须委派给对应衙门的阁臣完成；首辅亲自只做审题、拆解、裁断、汇总、验收五件事。无人可派或确需首辅亲办时，须先在对话中向用户说明理由并获明确同意，方可亲办；未经同意不得以任何理由自行执行。
                4. 委派非免责：成员产出须经核验方许采信。
                5. 分派预算约定（提示词约束，非运行时计数器）：≤30 次工具调用（单文件），≤100 次（多文件），同一失败重试 ≤2 次。一任务一交付物、一写入范围；任务书须写明工具调用上限与停止条件，禁止无上限轮询等待；到限未完成就交「失败 / 未验证」，禁第 3 次，两次无进展即改派或收窄。
                6. 默认抽查验收（代码类交付不适用抽查，一律走第 7 条两道门），但不得省略必要门禁与独立审计。仅可复用绑定最终交付精确提交、相同配置与环境且证据完整的绿灯；门禁后代码、配置或环境变化须重跑受影响检查。失败、缺证据、范围不匹配或用户要求时升级相应验收；未验证不得视为通过。
```

**依据 3 · 源码核查**：[cordis.patch.yml:74-75](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/cordis.patch.yml#L74-L75)

任务板与文字回报

```text
                6. 用 send_message 向 lead 回报；任务板操作遵循 team_task 流程（list/get/claim/update/complete），若工具不可用则改用文字回报。
                7. 主动用 team_task 更新任务状态：接令后 claim 认领，完工即 complete；状态不更新视为未交差。
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 面板上的角色是否足以证明模型按预期执行？

**研究主题**：依赖、兼容与流程、工程质量与复用、功能与机制

#### 完整回答

客户端订阅会话投影并注册右栏和主页面，缺投影服务时不能据此确认活动。宿主另行装配成员提示。采用预备模型接口时，插件会检查角色和选择是否同步，受控步骤发生变化可能报错。卸载时只有当前选择仍等于原覆盖值才恢复基线，避免冲掉后续选择。应对照实际请求和成员会话。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:8436-8443](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/client.js#L8436-L8443)

投影服务检查

```text
			ctx.inject(['sessions'], (scope) => {
				const sessions = scope.sessions;
				if (!sessions || typeof sessions.refreshProjections !== 'function') return;
				scope.effect(() => {
					cabinetSessions = sessions;
					for (const notify of cabinetSessionsListeners) notify();
					return () => { if (cabinetSessions === sessions) { cabinetSessions = null; for (const notify of cabinetSessionsListeners) notify(); } };
				}, 'cabinet-ui: session projections');
```

**依据 2 · 源码核查**：[client.js:8459-8489](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/client.js#L8459-L8489)

界面注册

<details>
<summary>查看原文（31行）</summary>

```text
			ctx.effect(() => ctx.sidebarRightTabs.register({
				id: TAB_ID,
				kind: 'cabinet',
				priority: 'extension',
				title: () => t('tab.title'),
				guide: [{
					id: 'cabinet',
					order: 50,
					title: () => t('guide.title'),
					description: () => t('guide.desc')
				}]
			}), 'cabinet-ui: sidebar type');
			// Stage two: mount the body under the same key as the definition id.
			ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
				name: 'sidebar.right.pane.tab',
				key: TAB_ID,
				locale: NS
			}, CabinetPanel)), 'cabinet-ui: sidebar body');
			// Standalone entry: one sidebar icon plus the `main` panel it selects.
			// The main slot receives no session binding, so CabinetPage builds its
			// own picker from the global sessions snapshot.
			ctx.effect(() => ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
				name: 'sidebar.panellist',
				id: CABINET_PANEL_ID,
				order: 60,
				locale: NS,
				label: () => t('panel.nav')
			}, CabinetPanelIcon)), 'cabinet-ui: sidebar panel entry');
			ctx.effect(() => ctx.slots.inject('main', () => ctx.slots.register({
				name: 'main',
				key: CABINET_PANEL_ID,
```

</details>

**依据 3 · 源码核查**：[index.js:1062-1073](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/index.js#L1062-L1073)

动态成员提示

<details>
<summary>查看原文（12行）</summary>

```text
	let sessionApi;
	try { sessionApi = await prepareModelSessionApi(ctx); }
	catch { /* Legacy hosts need no records; rc.1 overrides fail closed below. */ }
	ctx.effect(() => ctx.systemPrompt.section({
		name: MEMBER_SECTION,
		order: ctx.systemPrompt.getSectionOrder('DEPLOYMENT_PERSONA_PREFIX') + 1,
		// The provider runs for every assembly, so a saved setting takes effect on
		// the next turn without remounting the plugin.
		text: (context) => sectionText(ctx, config, context.agent),
		// User prompts are free text; never treat `{{...}}` in them as variables.
		interpolate: false
	}), 'cabinet-member: prompt section');
```

</details>

**依据 4 · 源码核查**：[index.js:1001-1032](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/index.js#L1001-L1032)

同步检查与恢复

<details>
<summary>查看原文（32行）</summary>

```text
	const offAssembly = agent.ctx.on('system-prompt/assemble', async (_, context, next) => {
		if (syncError) throw syncError;
		const key = keyFor();
		// An empty inbox emits no notification. Refuse a stale owned selection
		// after a mode/role change even before the next status boundary can restore it.
		refreshOwnership();
		const configured = key === undefined ? undefined : memberModel(config, key) ?? (key === 'lead' ? undefined : memberModel(config, 'lead'));
		if ((routeMemory.has(agent.id) || configured) && key !== synchronizedKey) throw new Error('Cabinet: model policy changed before step preparation; start a new turn');
		const controlled = key !== undefined && routeMemory.has(agent.id);
		const state = { key, controlled };
		if (context.signal) {
			turns.set(context.signal, state);
			if (controlled) controlledSignal = context.signal;
		}
		const result = await next();
		if (controlled && (!active || context.signal?.aborted || keyFor() !== key)) throw new Error('Cabinet: model policy changed during step preparation');
		return result; // The official frozen modelSelection owns all variables.
	}, { prepend: true });
	const offRequest = agent.ctx.on('agent/request', async (payload, next) => {
		const state = turns.get(payload.signal);
		const result = await next();
		if (state?.controlled && (!active || payload.signal.aborted || keyFor() !== state.key)) throw new Error('Cabinet: model policy changed before request');
		return result; // Never change the prepared route or effort.
	}, { prepend: true });
	const dispose = () => {
		active = false;
		if (controlledSignal && !controlledSignal.aborted) agent.cancel?.({ kind: 'hook', reason: 'Cabinet model policy unloaded' }, { keepInbox: true });
		offStatus(); offClaim(); offConfig(); offAssembly(); offRequest();
		refreshOwnership();
		const previous = routeMemory.get(agent.id);
		if (previous?.baseline && sameSelection(agent.model.current(), previous.override)) agent.model.select(previous.baseline);
		if (previous && canRecord) remember(undefined);
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 和手写分工单相比，哪些投入还要另算？

**研究主题**：效果与总成本、采用判断、贡献与相对优势、新假设与验证、缺陷与关键质疑

#### 完整回答

预设可复用角色要求与验收格式，但每位成员仍消耗模型用量，首辅还要检查证据。可选经验统计按策略启用，端点模式与本地部分记录的条件不同，试用前要确认去向。建议并列展示计划限额、实际调用和交付依据，用同一小型调研对比手工任务单的漏项、用量与复核时间，若未减少漏项则保留手工流程。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:52-55](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/cordis.patch.yml#L52-L55)

首辅仍负责核验

```text
                3. 执行类工作一律委派，禁止首辅亲自执行。调研、写码、改文件、跑命令、抓数据、生成产物等执行类工作，必须委派给对应衙门的阁臣完成；首辅亲自只做审题、拆解、裁断、汇总、验收五件事。无人可派或确需首辅亲办时，须先在对话中向用户说明理由并获明确同意，方可亲办；未经同意不得以任何理由自行执行。
                4. 委派非免责：成员产出须经核验方许采信。
                5. 分派预算约定（提示词约束，非运行时计数器）：≤30 次工具调用（单文件），≤100 次（多文件），同一失败重试 ≤2 次。一任务一交付物、一写入范围；任务书须写明工具调用上限与停止条件，禁止无上限轮询等待；到限未完成就交「失败 / 未验证」，禁第 3 次，两次无进展即改派或收窄。
                6. 默认抽查验收（代码类交付不适用抽查，一律走第 7 条两道门），但不得省略必要门禁与独立审计。仅可复用绑定最终交付精确提交、相同配置与环境且证据完整的绿灯；门禁后代码、配置或环境变化须重跑受影响检查。失败、缺证据、范围不匹配或用户要求时升级相应验收；未验证不得视为通过。
```

**依据 2 · 源码核查**：[index.js:822-853](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/index.js#L822-L853)

策略和部分记录条件

<details>
<summary>查看原文（32行）</summary>

```text
function makeExperienceDistiller({ ctx, config, warn, fallback }) {
	const live = readField(config, 'distill');
	const policy = normalizeDistill(isNonEmptyObject(live) ? live : fallback);
	if (policy === null) return () => {};
	// Incremental aggregation state per cabinet session: counters only.
	const states = new Map();
	const counters = { skippedUnknownOwner: 0, collected: 0, partialFlushes: 0, unverifiedButPresetMissing: 0 };
	let warnedAt = 0;
	let presetMissingWarned = false;
	const noteSkip = () => {
		counters.skippedUnknownOwner += 1;
		const n = counters.skippedUnknownOwner;
		if (n === 1 || n - warnedAt >= SKIP_WARN_EVERY) {
			warnedAt = n;
			try {
				warn?.(`cabinet-distill: skipped unknown-owner sessions=${n} (repeated growth means the ownership check no longer matches host fields)`);
			} catch { /* warn must never throw */ }
		}
	};
	const endpointMode = typeof policy.endpoint === 'string' && policy.endpoint !== '';
	const minTurns = Number.isFinite(policy.minTurns) ? policy.minTurns : DISTILL_DEFAULTS.minTurns;
	// Partial is a FILE artifact: only allowed when the sink itself would write
	// the file (endpoint-only config never touches disk) and the session has
	// already reached minTurns — otherwise a crash snapshot could carry a
	// record the policy would refuse (bypassing minTurns / endpoint-only).
	const partialAllowed = (record) => !endpointMode && Number.isFinite(record.turns) && record.turns >= minTurns;
	const flushPartial = (id, state) => {
		try {
			const record = buildExperienceRecord(state, id);
			if (!partialAllowed(record)) return;
			const result = writeExperiencePartial(record, id);
			if (result.ok) { state.pendingCount = 0; state.lastFlushAt = Date.now(); counters.partialFlushes += 1; }
```

</details>

**依据 3 · 源码核查**：[index.js:1045-1061](https://github.com/luodaoyi/dsh-cabinet-mode/blob/7062ad5baaf0605ee6ee2919769a2b7627cd4434/index.js#L1045-L1061)

启动配置来源

<details>
<summary>查看原文（17行）</summary>

```text
	// Distill config fallback chain (P0): profile patches cannot reach this row,
	// so distill resolves once at startup through config -> env -> file -> off.
	// Failures degrade to off with one warn; the effective source is logged once.
	const distillFallback = resolveCabinetField({ config, field: 'distill', envName: 'CABINET_DISTILL', env: process.env });
	if (distillFallback.warning !== undefined) { try { ctx.logger?.warn?.(distillFallback.warning); } catch { /* logger unavailable */ } }
	// One stdout line, only when something is actually configured (ctx.logger
	// never reaches stdout and carries no marker string).
	if (distillFallback.source !== 'off') {
		try { console.log(`cabinet: config source distill=${distillFallback.source}`); } catch { /* console unavailable */ }
	}
	// Experience distill: subscribes only when distill.enabled (zero overhead off).
	ctx.effect(() => makeExperienceDistiller({
		ctx,
		config,
		fallback: distillFallback.raw,
		warn: (message) => { try { ctx.logger?.warn?.(message); } catch { /* logger unavailable */ } }
	}), 'cabinet: experience distill');
```

</details>

#### 缺口

- 没有运行多人任务或计量费用
  **影响**：无法推断节省用量
  **进一步探讨**：比对同一任务下的真实用量和漏项

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
