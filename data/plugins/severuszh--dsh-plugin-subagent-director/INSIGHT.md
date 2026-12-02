# Subagent Director

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2bf003a](https://github.com/SeverusZh/dsh-plugin-subagent-director/tree/2bf003a7d48267703fdc03e02f904d188cc24ec9)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SeverusZh/dsh-plugin-subagent-director) [![npm 30d 4,224](https://img.shields.io/static/v1?label=npm+30d&message=4%2C224&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subagent-director) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subagent-director)
<!-- END META -->

> **功能**：用角色卡组织 DSH 子代理，并为主协调器设置独立工具和生命周期。

> **亮点**：持久角色可减少反复编写分工，主流程可定向移交同类任务，见 [Q01](#research-q01)。

> **主要限制**：工具可见性与执行保护不同，执行门依宿主 guard，子代理权限和释放须独立核查，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 角色卡如何用于重复内部审阅？](#detail-section-11)
  - [Q02 · 主协调器怎样保持边界？](#detail-section-12)
  - [Q03 · 退出时哪些子代理仍需确认？](#detail-section-13)
  - [Q04 · 什么试用能证明比手工分工更稳定？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者将一份非敏感内部说明交给两个固定分工的审阅角色，主会话负责汇总。

用普通宿主子代理手工贴角色说明，管理每个子代理和结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 角色卡 | 复用普通分工 | 依赖宿主存储 | 
 | 协调 | 区分主代理与工作代理 | 权限须各自确认 | 
 | 退出 | 按保留登记处理子代理 | 非本插件任务和重启后另核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH tools、subagents、llm、settings | 必需 | 提供角色和委派工具 | 依赖不齐时委派不可用 | 
 | 宿主 guard 与已批准的 worker preset | 安全边界 | 约束主工具并复核子代理权限 | 只看可见目录不足 | 
 | Web bridge | 按需 | 展示设置 | 核心与 Web 解耦 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 单独测试会话与自有资料 | 限定角色、权限和模型 | 
 | 分工 | 按卡片委派普通审阅 | 核对可见结果与归属 | 
 | 退出 | 确认释放测试子代理 | 不使用未知活跃 worker |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主和角色卡 | 确认版本、范围和任务分工 | 未核实生产依赖 | 
 | 持续 | 子代理模型及资料 | 审核结果和活动代理 | 成本未量化 | 
 | 退出 | 人工可继续 | 核查回执、释放和其他状态 | 保留证据范围未知 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 角色重复使用 | 卡片持久及主入口 | 任务质量 | 
 | 边界 | 主工具控制和释放登记 | 真实 worker 权限与状态 |

> **思考**：工具可见性与执行保护不同，执行门依宿主 guard，子代理权限和释放须独立核查，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：持久角色可减少反复编写分工，主流程可定向移交同类任务，见 [Q01](#research-q01)。

将卡、主工具展示、主执行门和连续子代理的释放独立处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具可见性与执行保护不同，执行门依宿主 guard，子代理权限和释放须独立核查，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先研究卡片和只读任务，实际 guard 或回执未确认前保持观察。[Q04](#research-q04) 可回普通子代理或人工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查宿主接线、主角色约束与释放设计。没有运行 DSH 或子代理。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/director-guard.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的角色复用、主角色安全约束和正常收尾。
- 下一步：在获授权测试宿主用非敏感文档核对主工具、worker 和退出状态。

**分析版本**

- **仓库**：[SeverusZh/dsh-plugin-subagent-director](https://github.com/SeverusZh/dsh-plugin-subagent-director)
- **版本号**：0.10.0（[固定提交 2bf003a](https://github.com/SeverusZh/dsh-plugin-subagent-director/tree/2bf003a7d48267703fdc03e02f904d188cc24ec9)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用同一份无敏感说明比较角色卡与人工分工的复核一致性，并核查退出结果，见 [Q04](#research-q04)。

在获授权测试宿主用非敏感文档核对主工具、worker 和退出状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1792 | — | — | 23230 |
| .mjs | source | 1 | 58 | 41 | 10 | — |
| .ts | source | 41 | 9940 | 7421 | 1930 | — |
| .tsx | source | 9 | 2379 | 2095 | 114 | — |
| .ts | test | 43 | 8582 | 7454 | 399 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/SeverusZh/dsh-plugin-subagent-director/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/SeverusZh/dsh-plugin-subagent-director/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/SeverusZh/dsh-plugin-subagent-director/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同一团队能否重复交接内部评审任务，同时看清角色、主代理约束和子代理收尾？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 角色卡如何用于重复内部审阅？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

同一类资料由维护者复用角色卡，以减少手工重复输入分工。入口创建 CardService，并注册创建、查询和更新的工具。Director 的会话内委派要求角色并使用独立工具注册。依赖提供方实际可用后才挂载，维护者仍需交叉确认建议和出处。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:253-261](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L253-L261)

角色卡服务。

```text
  // ---- character cards ---------------------------------------------------
  // Cards are persisted by their own storage domain; the raw settings getter
  // remains the migration source for the legacy `roles` field.
  const cards = new CardService({ ctx, getSettings: getRawSettings, logger: ctx.logger });
  ctx.provide(CARD_SERVICE_NAME, cards);
  ctx.effect(
    () => () => cards.dispose(),
    'subagent-director: card service',
  );
```

**依据 2 · 源码核查**：[src/index.ts:305-329](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L305-L329)

角色卡工具。

<details>
<summary>查看原文（25行）</summary>

```text
  const cardTools = new AgentToolRegistry();
  ctx.effect(
    () =>
      cardTools.register(
        createCardCreateTool({
          cards,
          toolName,
          workerPreset: config.directorWorkerPreset ?? 'standard',
        }),
      ),
    'subagent-director: card create tool',
  );
  ctx.effect(
    () => cardTools.register(createCardSearchTool({ cards })),
    'subagent-director: card search tool',
  );
  ctx.effect(
    () => cardTools.register(createCardGetTool({ cards })),
    'subagent-director: card get tool',
  );
  ctx.effect(
    () => cardTools.register(createCardUpdateTool({ cards })),
    'subagent-director: card update tool',
  );
  ctx.effect(() => ctx.tools.include(cardTools), 'subagent-director: card tool registry');
```

</details>

**依据 3 · 源码核查**：[src/index.ts:452-471](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L452-L471)

会话专属注册。

<details>
<summary>查看原文（20行）</summary>

```text
    if (!shadows.has(id) && activeProvider !== undefined) {
      try {
        const dispose = agent.ctx.tools.register(
          createDelegationTool({
            // Execution needs the host entry's injected services; registration
            // through agent.ctx still makes the tool agent-scoped.
            ctx,
            config,
            provider: activeProvider,
            getSettings,
            cards,
            requireRole: true,
            forceContinuable: true,
            includeBuiltInCards: true,
            defaultWorkerPreset: config.directorWorkerPreset ?? 'standard',
            directorProvider: config.directorProvider ?? 'spawn',
            directorGuard: () => true,
          }),
        );
        shadows.set(id, dispose);
```

</details>

#### 缺口

- 角色质量与真实复用未测
  **影响**：分工仍需人工复核
  **进一步探讨**：对比两份无敏感审阅产物

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 主协调器怎样保持边界？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

Director 状态切换会给主 Agent 安装或撤掉模型工具目录限制，稳定后接运行时 guard。宿主没有 guard 方法时，不注册该执行门；有服务时按实时角色判断工作工具。该检查只针对主 Agent，不能替代子代理自己的工具、文件与网络授权。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:425-450](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L425-L450)

可见性限制与失败。

<details>
<summary>查看原文（26行）</summary>

```text
  const syncDirectorAgent = (agent: Agent, director: boolean): void => {
    const id = String(agent.id);
    if (!director) {
      cardTools.set(agent, []);
      disposeShadow(id);
      liftRestriction(id);
      return;
    }
    cardTools.set(agent, cardToolNames);
    if (!restrictions.has(id)) {
      try {
        const dispose = restrictDirectorWorkTools(agent, toolName);
        if (dispose !== undefined) restrictions.set(id, dispose);
        else {
          ctx.logger.warn(
            '[' +
              name +
              '] no orchestration tool is visible yet for a Director session; the tool catalog will be narrowed on the next tools/change',
          );
        }
      } catch (error) {
        ctx.logger.warn(
          '[' + name + '] could not restrict work tools for the Director session: ' +
            (error instanceof Error ? error.message : String(error)),
        );
      }
```

</details>

**依据 2 · 源码核查**：[src/director-guard.ts:54-77](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/director-guard.ts#L54-L77)

运行时 guard 与缺服务。

<details>
<summary>查看原文（24行）</summary>

```text
export function applyDirectorToolGuard(
  ctx: Context,
  isDirector: (agent?: Agent) => boolean,
  delegationTool: string,
): void {
  const tools = ctx.tools as unknown as {
    guard?: (guard: (execution: { name: string; agent?: Agent }) => unknown) => () => void;
  };
  if (typeof tools.guard !== 'function') return;
  ctx.effect(
    () =>
      tools.guard!((execution) => {
        if (!isDirector(execution.agent)) return undefined;
        if (isDirectorAllowedTool(execution.name, delegationTool)) return undefined;
        return {
          reason:
            'Director Mode cannot call work tool "' +
            execution.name +
            '" directly. Delegate the work to a character-card subagent with ' +
            delegationTool +
            '.',
        };
      }),
    'subagent-director: director tool guard',
```

</details>

**依据 3 · 源码核查**：[src/index.ts:549-568](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L549-L568)

创建与释放时同步。

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.on('agent/created', async ({ agent }) => {
    const director = isDirectorAgent(ctx, agent);
    if (!director) {
      syncDirectorAgent(agent, false);
      return;
    }
    try {
      // Enable the board first: the allow-list is computed from the tools visible
      // at that moment, and Team tools are added per agent once the mode is on.
      await ensureDirectorTeam(agent);
      if (!isStillDirector(agent)) return;
      syncDirectorAgent(agent, true);
    } catch {
      /* a superseded or disposed agent leaves no Director state to install */
    }
  });
  ctx.on('agent/disposed', ({ agent }) => {
    const id = String(agent.id);
    disposeShadow(id);
    liftRestriction(id);
```

</details>

#### 缺口

- 实际宿主和 worker 范围未知
  **影响**：不能据主工具目录断言全链隔离
  **进一步探讨**：获批准宿主核对目录及阻断行为

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 退出时哪些子代理仍需确认？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

已有的连续子代理激活回执由当前插件保留，关闭工具只能释放可归属的回执。父或宿主处置时移除陈旧记录，释放由 Agent 生命周期执行。重启后、其他插件创建的或尚在运行的工作仍需由宿主按真实状态确认。Web 设置桥与核心宿主不同入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:223-240](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L223-L240)

主依赖与 Web bridge 分离。

<details>
<summary>查看原文（18行）</summary>

```text
export const inject = ['tools', 'subagents', 'llm', 'settings'];

export function apply(ctx: Context, config: import('./config.js').DirectorConfig & DirectorSettingsHandles) {
  const backgroundMode = config.backgroundMode ?? 'one-shot';
  const toolName = config.toolName ?? 'subagent_role';
  const providerName = config.subagentProvider ?? 'spawn';

  // NOTE: the /subagent-director settings bridge route is installed by the
  // separate `subagent-director-bridge` plugin entry (src/bridge-entry.ts),
  // which injects webServer — tree-external plugins cannot see that service
  // through ctx.get(). The main entry must not touch webServer, or headless
  // profiles would lose the delegation tool.

  // ---- settings (0.1.7: plugin Config schema, volatile = live) ------------
  // 设置声明为插件 Config schema（src/config.ts 的 SettingsFields），读取用
  // `config.<field>.get()`；写入经 configEditor 就地更新引用，插件无需重启即
  // 生效（设置面板改动即时生效）。页面策略 auto:false = 使用插件自建 UI。
  installDirectorSettingsPage(ctx);
```

</details>

**依据 2 · 源码核查**：[src/index.ts:331-343](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L331-L343)

登记与生命周期。

<details>
<summary>查看原文（13行）</summary>

```text
  // ---- close_subagent tool ----------------------------------------------
  // Registers at mount time like the control tools. It releases only the
  // activation receipts this plugin retains for its own continuable children;
  // a target started elsewhere or before a host restart is rejected.
  ctx.effect(() => ctx.tools.register(createCloseSubagentTool({ ctx, cards })), 'subagent-director: close_subagent tool');

  // A disposed child may have been released by its parent/teardown instead of
  // close_subagent; drop the stale receipt so the registry does not retain it.
  ctx.on('agent/disposed', ({ agent }) => {
    forgetResident(String(agent.id));
    void cards.endBinding(String(agent.id), { onlyEphemeral: true }).catch(() => {});
  });
  ctx.effect(() => () => clearResidentHandles(), 'subagent-director: resident receipts');
```

</details>

**依据 3 · 源码核查**：[src/index.ts:549-575](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L549-L575)

主角色工具释放。

<details>
<summary>查看原文（27行）</summary>

```text
  ctx.on('agent/created', async ({ agent }) => {
    const director = isDirectorAgent(ctx, agent);
    if (!director) {
      syncDirectorAgent(agent, false);
      return;
    }
    try {
      // Enable the board first: the allow-list is computed from the tools visible
      // at that moment, and Team tools are added per agent once the mode is on.
      await ensureDirectorTeam(agent);
      if (!isStillDirector(agent)) return;
      syncDirectorAgent(agent, true);
    } catch {
      /* a superseded or disposed agent leaves no Director state to install */
    }
  });
  ctx.on('agent/disposed', ({ agent }) => {
    const id = String(agent.id);
    disposeShadow(id);
    liftRestriction(id);
  });
  ctx.effect(
    () => () => {
      for (const id of [...shadows.keys()]) disposeShadow(id);
      for (const id of [...restrictions.keys()]) liftRestriction(id);
    },
    'subagent-director: director lifecycle',
```

</details>

#### 缺口

- 宿主重启和正在运行子代理未测
  **影响**：不应将 UI 关闭当清退
  **进一步探讨**：在授权无敏感工作中查完成、释放和重新加载

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么试用能证明比手工分工更稳定？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在独立主会话用非敏内部说明与受限角色比较卡片与普通委派。记录角色设置、误分工、人工汇总工作量及退出后仍活动的代理。提供方或运行约束不确定就保持人工，通过这条前提可避免真实工作资料外发。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:53-70](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/package.json#L53-L70)

DSH 和 Web 配置。

<details>
<summary>查看原文（18行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "slots",
        "locale",
        "connection",
        "remote"
      ],
      "platform": "web"
    },
    "compatibility": {
      "dshReleases": {
        "0.2.3-alpha.3": "compatible"
      },
      "node": ">=20"
```

</details>

**依据 2 · 源码核查**：[src/index.ts:394-412](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L394-L412)

提供方及团队服务条件。

<details>
<summary>查看原文（19行）</summary>

```text
  const present = ctx.subagents.getProvider(providerName);
  if (present !== undefined) mount(present);
  else ctx.logger.info('[' + name + '] subagent provider ' + '"' + providerName + '" not registered yet; the "' + toolName + '" tool will register when it appears');

  // ---- Director lifecycle ------------------------------------------------
  // A blank session switches presets through agentPresets.select() without a
  // new agent/created event. Restrictions and the card-required shadow tool are
  // therefore keyed by agent and synchronized on both creation and selection.
  const ensureDirectorTeam = async (agent: Agent): Promise<void> => {
    if (!shouldEnableDirectorTeam(agent, config.directorTeamDefault !== false)) return;
    const teams = ctx.get('agentTeams') as { setEnabled(agent: Agent, enabled: boolean): Promise<void> } | undefined;
    if (teams === undefined) return;
    try {
      await teams.setEnabled(agent, true);
    } catch (error) {
      ctx.logger.warn(
        '[' + name + '] could not enable Agent Teams for the Director session: ' +
          (error instanceof Error ? error.message : String(error)),
      );
```

</details>

**依据 3 · 源码核查**：[src/index.ts:331-343](https://github.com/SeverusZh/dsh-plugin-subagent-director/blob/2bf003a7d48267703fdc03e02f904d188cc24ec9/src/index.ts#L331-L343)

回执与退出。

<details>
<summary>查看原文（13行）</summary>

```text
  // ---- close_subagent tool ----------------------------------------------
  // Registers at mount time like the control tools. It releases only the
  // activation receipts this plugin retains for its own continuable children;
  // a target started elsewhere or before a host restart is rejected.
  ctx.effect(() => ctx.tools.register(createCloseSubagentTool({ ctx, cards })), 'subagent-director: close_subagent tool');

  // A disposed child may have been released by its parent/teardown instead of
  // close_subagent; drop the stale receipt so the registry does not retain it.
  ctx.on('agent/disposed', ({ agent }) => {
    forgetResident(String(agent.id));
    void cards.endBinding(String(agent.id), { onlyEphemeral: true }).catch(() => {});
  });
  ctx.effect(() => () => clearResidentHandles(), 'subagent-director: resident receipts');
```

</details>

#### 缺口

- 真实模型与成本未验
  **影响**：仅观察
  **进一步探讨**：定量记录流程差异和异常退回

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
