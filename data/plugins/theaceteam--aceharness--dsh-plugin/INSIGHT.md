# AceFlow for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[402f7d0](https://github.com/TheAceTeam/AceHarness/tree/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 102](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=102&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TheAceTeam/AceHarness)
<!-- END META -->

> **功能**：为 DSH 提供角色协作、任务看板及需要审阅的 LangX 或 YAML 状态机工作流。

> **亮点**：OPC 用依赖验收和输出复核约束任务交接，DSL 模式把经确认的角色与模型分配记录到运行。[Q02](#research-q02)

> **主要限制**：本地状态可回读，中断后的子会话及文件副作用仍需核对。重试也要检查原工作目录。[Q03](#research-q03)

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
  - [Q01 · 角色、模型和看板如何从包加载？](#detail-section-11)
  - [Q02 · OPC 和 DSL 分别如何交接与审阅？](#detail-section-12)
  - [Q03 · 中断和试用怎样处理？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH Web，想在一个主会话追踪文档草稿或评审等可核验小任务的协调者。

在 DSH 手工发起子会话，用文本或看板另记依赖和验收。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| OPC 任务板 | 组织依赖、派发及验收 | 依赖须被接受才继续 |
| 工作流审阅 | 确认节点角色和模型 | 绑定当前版次和目录 |
| 事件与状态 | 按会话回看执行进度 | 中断后须人工核对文件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 和客户端服务 | 必需 | 宿主与侧栏接线 | 面板或会话无法访问 |
| 模型和凭据 | 执行必需 | 角色和节点的运行 | 校验失败 |
| 稳定工作目录 | 确认及重试需 | 绑定任务与文件 | 目录变更会要求复核 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 启动 | 协调者先选小任务及角色 | 先确认模型路线 |
| 审阅 | 协调者核对计划和相关子会话 | OPC 结果需要验收，DSL 需要对应草稿确认 |
| 恢复 | 协调者比对中断和已有输出 | 确认副作用再继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 模型和宿主资源未知 | 安装并核对原生路由 | 兼容范围待验 |
| 持续 | 多个执行节点的用量未知 | 分配角色并复核产物 | 实际节时未知 |
| 失败恢复 | 重新执行费用未知 | 回读子会话和文件 | 避免重复生成 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 任务交接 | 前置依赖须通过验收 | 任务质量和协调工时 |
| 中断记录 | 运行标记中断并可人工重试 | 实际副作用状态 |

> **思考**：本地状态可回读，中断后的子会话及文件副作用仍需核对。重试也要检查原工作目录。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：OPC 用依赖验收和输出复核约束任务交接，DSL 模式把经确认的角色与模型分配记录到运行。[Q02](#research-q02)

人工确认前面对会话、版次和路径三类检查；重启恢复保留记录并报告中断。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地状态可回读，中断后的子会话及文件副作用仍需核对。重试也要检查原工作目录。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

从隔离的普通文档任务做两个角色的依赖和审阅。中断后若无法核对产物状态，先切回手工处理。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认宿主挂载、原生会话接线、审阅版本和本地状态恢复。未运行宿主或模型。

- 已检查：作者 README、包清单、源码路径 dsh-plugin/package.json、dsh-plugin/index.js、dsh-plugin/src/client/index.tsx、dsh-plugin/host/opc/opc-service.js、dsh-plugin/host/workflow/workflow-service.js、dsh-plugin/host/workflow/workflow-engine.js、dsh-plugin/README.md、dsh-plugin/cordis.patch.yml 及固定范围 inventory；组件：dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定聚合子包的宿主、客户端、审阅、任务派发与恢复抽读，未安装和调用模型。
- 下一步：在隔离 DSH 中以副本文档测试改版、人工复核和中断三种情形。

**分析版本**

- **仓库**：[TheAceTeam/AceHarness](https://github.com/TheAceTeam/AceHarness)
- **版本号**：0.1.0（[固定提交 402f7d0](https://github.com/TheAceTeam/AceHarness/tree/402f7d0dafbe9077325df41a3672ca8b990623dc)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

重试面板若同时显示上次任务关联文件与验收状态，有机会降低重复生成。[Q03](#research-q03)

在隔离 DSH 中以副本文档测试改版、人工复核和中断三种情形。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 160 | — | — | 3619 |
| .js | source | 31 | 14759 | 13754 | 879 | — |
| .mjs | source | 3 | 327 | 309 | 2 | — |
| .tsx | source | 31 | 5653 | 5281 | 13 | — |
| .ts | source | 50 | 8449 | 7832 | 20 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/TheAceTeam/AceHarness/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/TheAceTeam/AceHarness/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/TheAceTeam/AceHarness/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：项目协调者能否用 AceFlow 在 DSH 中分配可复核的普通交付任务，并在计划改动或宿主退出后辨明工作状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 角色、模型和看板如何从包加载？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

负责重复协调文件整理、文档草稿或代码评审等工作的人，合格结果是能看到分工、对应子会话和人工复核状态。插件的 Cordis 补丁将当前默认选择设为 OPC，宿主根据原生模型和技能目录创建角色服务，通过凭据服务或 CLI 登录条件核对所选路径。Web 侧界面注册主面板、资源路由、右栏及会话动作。它的价值依赖用户已有可用的 DSH 模型、会话服务及兼容 Web 客户端；作者声称打包归档在特定宿主做过安装，研究只核对当前固定源码和仓内产物，未用新安装接手真实工作目录。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/package.json:10-24](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/package.json#L10-L24)

Cordis 和 Web 注入声明。

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-resources",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-ui-subagent",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-api-session-controller",
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/cordis.patch.yml:1-9](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/cordis.patch.yml#L1-L9)

插件插入和 OPC 默认选择。

```text
- id: agent-preset-registry
  config:
    default: standard
    # DSH updates this field in place, preserving live Agent scope bindings.
    selectedDefault: aceflow-opc

- insert:
    - id: aceflow
      name: dsh-plugin-aceflow
```

**依据 3 · 源码核查**：[dsh-plugin/index.js:83-114](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/index.js#L83-L114)

宿主服务、鉴权和角色执行装配。

<details>
<summary>查看原文（32行）</summary>

```text
function apply(ctx) {
  const home = process.env.DSH_HOME || join(homedir(), ".dsh");
  const nativeCatalog = {
    llm: ctx.llm,
    getSkillCatalog: () => ctx.get("sessionSkillCatalog")
  };
  const management = createManagement(home, nativeCatalog);
  const auth = createProviderAuth({ credentials: () => ctx.get("credentials"), settings: () => ctx.get("settings") });
  ctx.on("llm/stream", ({ provider, signal }, next) => auth.stream(provider, signal, next));
  ctx.on("tools/pre-execute", async ({ name: name2, signal }, next) => {
    const signIn = await authToolIssue(name2, signal);
    return signIn ? { kind: "deny", reason: signIn } : next();
  });
  const onboarding = createOnboarding({ manager: () => ctx.get("pluginManager"), llm: ctx.llm, providerIssue: auth.issue });
  async function validateRoute(route) {
    await auth.check(route.provider);
    await management.validateWorkflowModel(route);
  }
  ctx.inject(["agentPresets"], (scope) => {
    scope.effect(async function* () {
      yield await registerWorkflowPreset(scope.agentPresets);
    });
    scope.effect(async function* () {
      yield await registerWorkflowPreset(scope.agentPresets, true);
    });
  });
  const isCoordinator = registerWorkflowCoordinator(ctx, ctx);
  registerWorkflowTurnReminder(ctx, isCoordinator);
  const isOpc = (agent) => coordinatorPreset(ctx.get("agentPresets"), agent) === opcPresetId;
  const runChild = registerNativeRolePrompt(ctx, nativeCatalog, management.getSelectedRole, (agent) => isCoordinator(agent) || isOpc(agent));
  const activity = createAgentActivity(ctx);
  const nativeExecutor = createNativeExecutor(ctx, runChild, (agent) => ctx.get("agentPresets")?.composedPreset(agent.ctx), activity.track);
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/index.js:199-207](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/index.js#L199-L207)

Host 关键路由需 Web 服务和连接。

```text
  ctx.inject(["webServer", "connection"], (webCtx) => {
    registerLocalPage(webCtx, "/aceflow/management", management.dispatch);
    registerLocalPage(webCtx, "/aceflow/onboarding", onboarding.dispatch);
    registerLocalPage(webCtx, "/aceflow/workflows", workflows.dispatch);
    registerWorkflowEventStream(webCtx, "/aceflow/workflows/events", engine, opc, activity);
    registerLocalPage(webCtx, "/aceflow/library", workflowLibrary.dispatch);
    registerLocalPage(webCtx, "/aceflow/opc", opc.dispatch);
  });
  ctx.tools.register(createOpcTool(opc, isOpc), { when: ({ agent }) => isOpc(agent) });
```

**依据 5 · 源码核查**：[dsh-plugin/src/client/index.tsx:325-353](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/src/client/index.tsx#L325-L353)

客户端实际注册界面与导航。

<details>
<summary>查看原文（29行）</summary>

```text
  ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: panelId }, localized(RolePanel)));
  ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({ name: 'sidebar.panellist', id: panelId, order: 20, label: () => translate('roles.title') }, () => <Bot size={17} />));
  ctx.effect(() => ctx.resources.register({
    protocol: boardProtocol,
    async *open(address, { signal }) {
      const value = readBoardResource(address);
      if (value && !signal.aborted) yield { ok: true, value };
    },
  }));
  ctx.effect(() => ctx.sidebarRightTabs.register({
    id: boardTabId,
    kind: boardProtocol,
    patterns: [`${boardAddressPrefix}**`],
    canOpen: (address) => readBoardResource(address) !== undefined,
    title: (address) => translate(readBoardResource(address)?.runId === opcBoardId ? 'tasks.title' : 'dashboard.title'),
    keepMounted: true,
  }));
  ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
    name: 'sidebar.right.pane.tab', key: boardTabId,
  }, localized(WorkflowBoardTab))));
  registerBoardGuides(ctx, live, {
    opc: (parentSessionId) => workflowBoardAddress({ parentSessionId, runId: opcBoardId }),
    workflow: (parentSessionId) => workflowBoardAddress({ parentSessionId, runId: workflowSessionBoardId }),
  });
  ctx.slots.inject('conversation.session.header.actions', () => ctx.slots.register({
    name: 'conversation.session.header.actions', id: 'aceflow-session-actions', order: 0,
  }, localized(HeaderActions)));
  ctx.slots.inject('conversation.composer', () => ctx.slots.register({
    name: 'conversation.composer', order: -20, select: selectWorkflowReview,
```

</details>

**依据 6 · 作者声明**：[dsh-plugin/README.md:39-51](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/README.md#L39-L51)

作者预览及凭据说明。

<details>
<summary>查看原文（13行）</summary>

```text
开发预览默认使用 DSH CLI `0.2.2-rc.5`，可以通过 `ACEFLOW_DSH_CLI` 指定本地 DSH 的 Node 入口。先在 DSH 的账号或模型设置添加可用凭据，再使用原生模型选择器查看当前可用的模型目录。

Codex 和 Claude 使用 DSH 对应提供商目录里每个模型声明的思考强度。配置重启开发预览后仍保留。自定义提供商的模型可以在 DSH 模型设置中为每个模型声明可用档位。

## 会话模式

- **OPC 模式**是启用插件后的新会话默认模式。主 Agent 复用或创建角色，按分工记录任务范围、依赖和验收条件，并行派发独立任务，按证据验收。侧边栏显示进度、任务角色和子会话入口，任务状态随会话保存。
- **工作流模式**让主 Agent 为任务编写状态机 DSL，为每个节点指定角色和 DSH 模型。工作流校验通过后，在对话中预览状态图并审阅节点分配。用户可以更换角色、模型与推理强度，也可以要求 Agent 修改方案。用户确认当前草稿版本后才启动。每批完成、等待审批、执行中断或运行结束时，主 Agent 会根据运行记录主动汇报，也可以直接询问当前进度。可从会话侧边栏或 **工作流看板** 跟踪运行并打开子对话。
- **标准模式**和 **Creator** 仍可手动选择。也可以在 **工作流看板** 选 **项目概览**，审阅并启动示例工作流。

主 Agent 和工作流节点使用 DSH 原生模型目录。在 DSH 的 **设置 → 模型** 添加并配置 `openai-codex`、`openai` 或 `anthropic`，然后在对话的模型选择器或工作流节点审阅中选择模型与推理强度。Codex 帐号登录通过 `openai-codex` 的 DSH 原生设置完成。OpenAI API Key 由 `openai` 配置，Anthropic API Key 由 `anthropic` 配置。

DSH 官方 CLI 子 Agent 使用本机登录。可在终端通过 `codex login` 或 `claude auth login` 登录。AceFlow 首次设置会分别显示本机 CLI 登录状态和 DSH 模型凭据状态。
```

</details>

#### 缺口

- 实际发行下载包与固定 Git 源码的字节一致性未校验
  **影响**：安装后是否获得同一产物仍待确认
  **进一步探讨**：核对归档和当前入口，再在隔离 profile 查看预设、界面和模型路由

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · OPC 和 DSL 分别如何交接与审阅？

**研究主题**：贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

人工分别开会话时，协调者要单独记录输入、完成及验收。OPC 查任务的前置依赖，只允许已获验收的依赖参与派发，将已有产物和证据传给工作子会话，完成后保留 review 状态，不能自动视为 succeeded。工作流模式在启动前托管受会话约束的草稿审阅，检查调用是否已有已确认运行、工作目录与复核版号，确认后才进引擎。角色和模型的编辑必须在现有版本上完成，验证新配置成功才更新 revision。两种模式保留不同口径，任务板验收与 DSL 的版本确认不能互换。源码上角色与子会话提供任务组织，尚无文件系统权限隔离的验证。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/host/opc/opc-service.js:150-160](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/opc/opc-service.js#L150-L160)

只对等待审阅的 OPC 结果接受或退回。

<details>
<summary>查看原文（11行）</summary>

```text
    if (args.action === "review") {
      const evidence = required(args.evidence, "review evidence");
      if (typeof args.passed !== "boolean") throw new Error("Specify whether validation passed.");
      return change(sessionId, ({ tasks }) => {
        signal.throwIfAborted();
        const task = find(tasks, id);
        if (task.status !== "review") throw new Error("Only work awaiting review can be accepted or returned.");
        task.status = args.passed ? "succeeded" : "failed";
        task.evidence = evidence;
        task.reviewedAt = (/* @__PURE__ */ new Date()).toISOString();
        return task;
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/host/opc/opc-service.js:170-193](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/opc/opc-service.js#L170-L193)

角色路由、依赖状态、重试历史。

<details>
<summary>查看原文（24行）</summary>

```text
      const current = find((await read(sessionId)).tasks, id);
      const [role, cwd] = await Promise.all([
        dependencies.getRole(current.roleId),
        resolveNativeWorkspace(ctx, sessionId, signal),
        dependencies.validateRoute(route)
      ]);
      const { task, inputs, previousAttempt, designLocks } = await change(sessionId, ({ tasks, designLocks: designLocks2 }) => {
        signal.throwIfAborted();
        const task2 = find(tasks, id);
        if (!["pending", "failed", "interrupted"].includes(task2.status)) throw new Error(`Task ${id} cannot be dispatched in its current state.`);
        const inputs2 = task2.dependsOn.map((dependency) => find(tasks, dependency));
        if (inputs2.some((input) => input.status !== "succeeded")) throw new Error(`Accept the dependencies of ${id} before dispatching it.`);
        const previousAttempt2 = { output: task2.output, evidence: task2.evidence, error: task2.error };
        if (task2.sessionId) {
          (task2.previousAttempts ??= []).push({
            sessionId: task2.sessionId,
            roleName: task2.roleName,
            roleAvatar: task2.roleAvatar ?? defaultRoleAvatar(task2.roleId),
            status: task2.status,
            route: task2.route,
            finishedAt: task2.finishedAt,
            evidence: task2.evidence,
            error: task2.error
          });
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/host/opc/opc-service.js:231-253](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/opc/opc-service.js#L231-L253)

工作输出进入审阅，异常区分失败与中断。

<details>
<summary>查看原文（23行）</summary>

```text
            designLocks.length && `Confirmed design locks:
${JSON.stringify(designLocks)}`,
            inputs.length && `Accepted dependencies:
${JSON.stringify(inputs.map(({ id: id2, output, evidence }) => ({ id: id2, output, evidence })))}`,
            (previousAttempt.evidence || previousAttempt.error) && `Previous attempt to address:
${JSON.stringify(previousAttempt)}`,
            "Carry out only the assigned scope. Return the deliverables, validation evidence, and blockers to the coordinator."
          ].filter(Boolean).join("\n\n") }]
        }, (child) => change(sessionId, ({ tasks }) => {
          find(tasks, id).sessionId = child;
        }), role.skills);
        return await change(sessionId, ({ tasks }) => Object.assign(find(tasks, id), {
          status: "review",
          output: result.output.slice(0, 1e4),
          finishedAt: (/* @__PURE__ */ new Date()).toISOString()
        }));
      } catch (cause) {
        const error = cause instanceof Error ? cause.message : String(cause);
        return await change(sessionId, ({ tasks }) => Object.assign(find(tasks, id), {
          status: signal.aborted ? "interrupted" : "failed",
          error,
          finishedAt: (/* @__PURE__ */ new Date()).toISOString()
        }));
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/host/workflow/workflow-service.js:90-132](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/workflow/workflow-service.js#L90-L132)

草稿确认绑定当前会话、版本及工作目录。

<details>
<summary>查看原文（43行）</summary>

```text
  async function reviewAndStart(input) {
    const { sessionId, callId, source: source2, langxSource, routes, objective, ask } = input;
    assertMainSession(sessionId);
    if (pending.has(sessionId)) throw new Error("\u5F53\u524D\u4F1A\u8BDD\u5DF2\u6709\u5F85\u786E\u8BA4\u7684\u5DE5\u4F5C\u6D41");
    pending.add(sessionId);
    const signal = AbortSignal.any([input.signal, lifetime.signal]);
    try {
      signal.throwIfAborted();
      if (callId) {
        const existing = await engine.confirmedCall(sessionId, callId);
        if (existing) return existing;
      }
      const cwd = await workspace(sessionId, signal);
      const prepared = await engine.prepareStart({
        source: source2,
        langxSource,
        routes,
        objective,
        sessionId,
        cwd,
        requireExplicitRoutes: input.requireExplicitRoutes,
        requireTasklistPlan: input.requireTasklistPlan
      });
      signal.throwIfAborted();
      const review = { id: `aceflow-edit-${randomUUID()}`, revision: 0, workflow: prepared };
      reviews.set(sessionId, review);
      const confirmedRevision = await ask(review.id, prepared, signal);
      if (confirmedRevision === null) return null;
      if (confirmedRevision !== review.revision) throw new Error("\u5DE5\u4F5C\u6D41\u5206\u914D\u5DF2\u66F4\u65B0\uFF0C\u8BF7\u91CD\u65B0\u5BA1\u9605\u5E76\u786E\u8BA4\u3002");
      reviews.delete(sessionId);
      const workflow = review.workflow;
      const id = review.id;
      const at = (/* @__PURE__ */ new Date()).toISOString();
      assertMainSession(sessionId);
      if (await workspace(sessionId, signal) !== cwd) throw new Error("\u4E3B\u4F1A\u8BDD\u7684\u5DE5\u4F5C\u76EE\u5F55\u5DF2\u66F4\u6539\uFF0C\u8BF7\u91CD\u65B0\u786E\u8BA4\u5DE5\u4F5C\u6D41");
      signal.throwIfAborted();
      await beforeStart(sessionId, signal);
      signal.throwIfAborted();
      return await engine.startConfirmed(workflow, { id, at, callId }, signal);
    } finally {
      reviews.delete(sessionId);
      pending.delete(sessionId);
    }
```

</details>

**依据 5 · 源码核查**：[dsh-plugin/host/workflow/workflow-service.js:163-188](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/workflow/workflow-service.js#L163-L188)

改派角色模型重新校验并增加修订。

<details>
<summary>查看原文（26行）</summary>

```text
      case "updateReview": {
        const review = readReview(sessionId, id);
        const revision = input.revision;
        if (revision !== review.revision) throw new Error("\u5DE5\u4F5C\u6D41\u5BA1\u9605\u5DF2\u66F4\u65B0\uFF0C\u8BF7\u91CD\u65B0\u6253\u5F00\u540E\u63D0\u4EA4");
        if (!Array.isArray(input.assignments) || !input.assignments.length) throw new Error("\u7F3A\u5C11\u8282\u70B9\u914D\u7F6E");
        const definition = structuredClone(review.workflow.definition);
        const edited = /* @__PURE__ */ new Set();
        for (const item of input.assignments) {
          const { stateId, stepId, roleId, provider, model, reasoningEffort } = item ?? {};
          if (typeof stateId !== "string" || !Object.hasOwn(definition.states, stateId) || typeof stepId !== "string" || typeof roleId !== "string" || !roleId.trim()) {
            throw new Error("\u8282\u70B9\u6216\u89D2\u8272\u65E0\u6548");
          }
          const step = definition.states[stateId].steps.find(({ id: id2 }) => id2 === stepId);
          if (!step) throw new Error(`\u627E\u4E0D\u5230\u8282\u70B9 ${stateId} / ${stepId}`);
          const key = `${stateId}/${stepId}`;
          if (edited.has(key)) throw new Error(`\u8282\u70B9 ${key} \u91CD\u590D\u63D0\u4EA4`);
          edited.add(key);
          step.agent = roleId.trim();
          step.route = readWorkflowRoute({ provider, model, reasoningEffort }, key);
        }
        const prepared = await engine.prepareStart(review.workflow, definition);
        signal.throwIfAborted();
        if (readReview(sessionId, id) !== review || revision !== review.revision) throw new Error("\u5DE5\u4F5C\u6D41\u5BA1\u9605\u5DF2\u66F4\u65B0\uFF0C\u8BF7\u91CD\u65B0\u6253\u5F00\u540E\u63D0\u4EA4");
        review.workflow = prepared;
        review.revision += 1;
        return describeReview(review);
```

</details>

#### 缺口

- 真实多子会话共享工作区时，文件写入的碰撞策略和权限边界未验
  **影响**：不能从角色和依赖规则推出工作目录隔离
  **进一步探讨**：用两个只读子任务对照会话、依赖及完成，再明确受控写入边界

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 中断和试用怎样处理？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

工单或运行持久化需要本地数据与可复用的宿主会话，模型调用有额外的消耗，费用由实际 provider 定价和调用量决定。引擎重启时读取运行文件，将曾运行或取消中的记录标为中断并落盘；没有自动续跑保证。任务板发现进程未跟踪的 running 项也显示 interrupted。继续前应回看原工作区和子会话中已留下的文件，避免再次执行非幂等工作。适合先在副本验收审阅、改版和中断，不适合把来源时间未知的结果交给后台自动执行。可检验在重试前展示每个任务的关联文件与实际副作用，是否比仅提示状态更能降低重复生成和误接手；若两种模式的差异不能在固定任务中观察，就没有改动依据。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/host/workflow/workflow-engine.js:147-170](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/workflow/workflow-engine.js#L147-L170)

恢复判断，运行态转中断，与自动续跑区分。

<details>
<summary>查看原文（24行）</summary>

```text
  async recover() {
    await mkdir(this.options.directory, { recursive: true });
    const entries = await readdir(this.options.directory, { withFileTypes: true });
    for (const entry of entries) {
      if (!entry.isFile() || !entry.name.endsWith(".json")) continue;
      const run = JSON.parse(await readFile(join(this.options.directory, entry.name), "utf8"));
      if (run?.version !== 1 || typeof run.id !== "string" || entry.name !== run.id + ".json" || !Array.isArray(run.events) || !Array.isArray(run.visits) || !current(run)) {
        throw new Error(`\u65E0\u6CD5\u8BFB\u53D6\u5DE5\u4F5C\u6D41\u8FD0\u884C\u8BB0\u5F55 ${entry.name}`);
      }
      this.publishedRevisions.set(run.id, run.events.length);
      this.sequence += run.events.length;
      if (run.status === "running" || run.status === "cancelling") {
        interrupt(run, "Host \u5DF2\u91CD\u542F\u3002\u8BF7\u5148\u786E\u8BA4\u5173\u8054\u7684\u5B50\u4F1A\u8BDD\uFF0C\u518D\u91CD\u8BD5\u6216\u53D6\u6D88\u3002");
        await this.save(run);
      } else {
        this.runs.set(run.id, run);
      }
    }
  }
  ready() {
    this.loaded ??= this.recover().catch((error) => {
      this.loaded = void 0;
      throw error;
    });
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/host/workflow/workflow-engine.js:173-190](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/workflow/workflow-engine.js#L173-L190)

引擎写入队列和文件替换。

<details>
<summary>查看原文（18行）</summary>

```text
  async mutate(operation) {
    await this.ready();
    const next = this.queue.then(operation);
    this.queue = next.catch(() => void 0);
    return next;
  }
  async save(run) {
    const path = join(this.options.directory, run.id + ".json");
    const temporary = path + "." + randomUUID() + ".tmp";
    try {
      await writeFile(temporary, JSON.stringify(run), { encoding: "utf8", mode: 384 });
      for (let retries = 0; ; retries += 1) {
        try {
          await rename(temporary, path);
          break;
        } catch (error) {
          const code = error.code;
          if (process.platform !== "win32" || retries >= 3 || code !== "EPERM" && code !== "EBUSY") throw error;
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/host/opc/opc-service.js:28-55](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/opc/opc-service.js#L28-L55)

任务板读取和本地写入。

<details>
<summary>查看原文（28行）</summary>

```text
    return join(directory, sessionId + ".json");
  }
  async function read(sessionId) {
    try {
      const stored = JSON.parse(await readFile(file(sessionId), "utf8"));
      const board = Array.isArray(stored) ? { tasks: stored, designLocks: [], blockers: [] } : stored;
      board.tasks = board.tasks.map((task) => task.status === "running" && !live.has(sessionId + "/" + task.id) ? { ...task, status: "interrupted" } : task);
      return board;
    } catch (error) {
      if (error.code === "ENOENT") return { tasks: [], designLocks: [], blockers: [] };
      throw error;
    }
  }
  function change(sessionId, fn) {
    const job = (queues.get(sessionId) ?? Promise.resolve()).catch(() => {
    }).then(async () => {
      const board = await read(sessionId);
      const wasEmpty = board.tasks.length === 0;
      const outcome = fn(board);
      await mkdir(directory, { recursive: true });
      const path = file(sessionId);
      const tmp = path + "." + randomUUID();
      try {
        await writeFile(tmp, JSON.stringify(board), { mode: 384 });
        await rename(tmp, path);
      } finally {
        await rm(tmp, { force: true });
      }
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/host/workflow/workflow-service.js:203-216](https://github.com/TheAceTeam/AceHarness/blob/402f7d0dafbe9077325df41a3672ca8b990623dc/dsh-plugin/host/workflow/workflow-service.js#L203-L216)

重试和批准前检查目录，取消另走独立路径。

<details>
<summary>查看原文（14行）</summary>

```text
      case "cancel":
        return engine.cancel(id, sessionId);
      case "retry":
      case "approve": {
        const run = await engine.get(id, sessionId);
        const cwd = await workspace(sessionId, signal);
        signal.throwIfAborted();
        if (cwd !== run.cwd) throw new Error("\u4E3B\u4F1A\u8BDD\u7684\u5DE5\u4F5C\u76EE\u5F55\u5DF2\u66F4\u6539");
        if (action === "retry") return engine.retry(id, sessionId);
        if (typeof input.approvalId !== "string" || input.decision !== "approved" && input.decision !== "rejected") {
          throw new Error("\u5BA1\u6279\u4FE1\u606F\u65E0\u6548");
        }
        return engine.decide(id, sessionId, input.approvalId, input.decision);
      }
```

</details>

#### 缺口

- 故障后的外部副作用、时延和额外 token 无实验数据
  **影响**：不能从源码推算工作流总体成本
  **进一步探讨**：用隔离工作区的同一批文档任务对照原始会话，检查中断后是否重复写、能否找回上下文

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
