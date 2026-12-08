# MoA+

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[979c013](https://github.com/Burns1028/moa-plus/tree/979c0136d3ff754f8b21dc63952d3618ee43206e)

<!-- BEGIN META -->
[![GitHub ★ 496](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=496&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Burns1028/moa-plus)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供项目多 Agent 协作，包括持久 Worker 会话、共享上下文、直接通信和独立复核。

> **亮点**：让 Worker 结果保留会话身份及回合出处并进入可恢复的协调投递；比只在协调文本中说完成多一条原生回执链。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：派发未知与完成待消费都可能出现在中断边界，不能把派发回执或 Worker 结束等同结果已交付。宿主的版本兼容也须核实。[Q02](#research-q02)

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
  - [Q01 · 任务分派为何能从协调会话回到原生 Worker 会话，根包实际挂载哪套实现？](#detail-section-11)
  - [Q02 · 原生回执、Worker 完成和结果被上游消费如何区分，失败如何恢复？](#detail-section-12)
  - [Q03 · 需要什么验证才能让它承担项目协作，什么时候还应手工分会话？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：为同一 DSH 项目中需要并行查证与协调交付的操作者提供原生会话分工。

用户手工创建多个 DSH 会话，复制任务、记下身份并把报告整理回主会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Worker 分派 | 以原生会话承办任务 | 可存在未知回执，需要核对 |
| 点对点消息 | 面向同项目成员 | 检查会话身份 |
| 完成投递 | 向指定会话返回可核对结果 | 须区分完成、排队和消费 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的 DSH Host、会话、工具和存储 API | 是 | 管理 Worker 与回执 | 状态或工具无法闭合 |
| 兼容 Web 模块 | 查看原生面板时 | 会话界面及反馈 | 只能独立检查宿主状态 |
| 可独立核验的模型与工作区 | 执行时 | 并行产出报告 | 版本或费用未知时不用于重要任务 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户确认固定兼容配置 | 只读测试项目可复原 |
| 派发 | 协调者给清楚的证据目标 | 有唯一 Worker 与原生分配回执 |
| 验收 | 用户检查 Worker 报告及协调消费 | 未知或重复时先停止重派 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主和依赖资源 | 确认匹配配置 | 尚无启动时间 |
| 持续使用 | 多会话模型用量及存储 | 项目分派和报告核对 | 未量化净节省 |
| 失败恢复 | 重复调用或临时工作区资源 | 查回执与消费状态 | 未复现故障清理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| Agent 归属 | 以 DSH 会话身份核对参与者 | 实际界面稳定性 |
| 完成交付 | 可区分派发、完成与消费 | 实际异常交付和人工成本 |

> **思考**：派发未知与完成待消费都可能出现在中断边界，不能把派发回执或 Worker 结束等同结果已交付。宿主的版本兼容也须核实。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：让 Worker 结果保留会话身份及回合出处并进入可恢复的协调投递；比只在协调文本中说完成多一条原生回执链。[Q01](#research-q01) [Q02](#research-q02)

打包脚本检查两个发行形态，宿主对原生会话回执与投递进行独立记录。源码中的回执检测给恢复留下依据，未作故障注入。

<a id="detail-section-5"></a>

### 1.4 主要限制

派发未知与完成待消费都可能出现在中断边界，不能把派发回执或 Worker 结束等同结果已交付。宿主的版本兼容也须核实。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

持谨慎观察。必须使用时先在可恢复的测试配置验证原生 Agent ID、Worker 回执、上游结果与人工退路，再决定实际采用。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持双封装、成员边界和多阶段交付。跨宿主恢复、模型经济性和产物质量未验证。

- 已检查：作者 README、包清单、源码路径 package.json、packages/project-mode/cordis.patch.yml、scripts/verify-package.mjs、packages/project-mode/src/host/index.ts、packages/project-mode/src/host/moa/tools.ts、packages/project-mode/src/host/worker-operations.ts、packages/project-mode/src/host/completion-outbox.ts、packages/project-mode/src/host/moa/messages.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查 Project Mode 转发、原生会话派发及完成投递。未实际安装、执行、验证版本或完整审计角色工具。
- 下一步：先在隔离测试环境对一次只读多 Worker 任务记录完整会话、回复和消费边界，再对中断与重新打开对照人工方案。

**分析版本**

- **仓库**：[Burns1028/moa-plus](https://github.com/Burns1028/moa-plus)
- **版本号**：0.3.3（[固定提交 979c013](https://github.com/Burns1028/moa-plus/tree/979c0136d3ff754f8b21dc63952d3618ee43206e)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在协调界面分别标识未知分配与尚待消费的完成，可能降低重启后重复派发风险。[Q03](#research-q03)

先在隔离测试环境对一次只读多 Worker 任务记录完整会话、回复和消费边界，再对中断与重新打开对照人工方案。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 45 | 3725 | — | — | 61408 |
| .mjs | source | 18 | 3532 | 3347 | 67 | — |
| .mjs | test | 23 | 3907 | 3719 | 57 | — |
| .md | example | 11 | 59 | — | — | 283 |
| .mjs | example | 10 | 275 | 252 | 7 | — |
| .js | source | 9 | 19548 | 19181 | 488 | — |
| .tsx | source | 7 | 1905 | 1859 | 24 | — |
| .ts | source | 52 | 11588 | 11007 | 362 | — |
| .md | test | 2 | 42 | — | — | 842 |
| .ts | test | 74 | 21368 | 20719 | 138 | — |
| .tsx | test | 12 | 3419 | 3303 | 34 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Burns1028/moa-plus/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Burns1028/moa-plus/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Burns1028/moa-plus/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：MoA+ 能否把多 Agent 交付落实在可重开的 DSH 会话与可核对的消息投递状态上？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 任务分派为何能从协调会话回到原生 Worker 会话，根包实际挂载哪套实现？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合可拆为并行调查、执行或独立查证的 DSH 项目。人工开多个会话可以分工，但上下文、交接和结果归属由人追。根包虽为私有 workspace，却明确转发宿主、客户端和补丁到 Project Mode 的包产物。宿主只给项目参与者按角色注册工作、笔记、消息等工具。派发带当前 Agent、结构化任务和操作 ID 进入宿主；创建投递之前持久化分配，再接收原生消息 ID 和回执。作者所称可直接打开 Worker 会话是这条原生宿主集成的用途，实际界面和各主机版本仍待验证。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:58-65](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/README.md#L58-L65)

作者说明原生子会话和协调面板任务。

```text
## Native experience

MoA+ integrates directly into DSH's native interface and interaction model:

- **Per-conversation toggle**: click the **MoA+** wordmark before the first message to enable the mode; once started, the conversation keeps that identity.
- **Capsules are live child conversations**: click any Worker capsule (or expand the Coordinator in the sidebar) to open its native conversation and give direct instructions; the Coordinator observes your updates automatically.
- **Live human steering**: while Workers execute, the Coordinator stays clean and responsive to native `steer`, `queue`, attachments, and file references.
- **Workers timeline & working notes**: inspect turn-by-turn Worker inputs, outputs, and file artifacts in the closable `Workers` tab alongside the session's `notes.md` view.
```

**依据 2 · 源码核查**：[package.json:143-189](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/package.json#L143-L189)

根转发宿主与客户端且绑定补丁。

<details>
<summary>查看原文（47行）</summary>

```text
  "license": "MIT",
  "main": "./packages/project-mode/lib/index.js",
  "types": "./packages/project-mode/lib/types/host/index.d.ts",
  "exports": {
    ".": {
      "types": "./packages/project-mode/lib/types/host/index.d.ts",
      "default": "./packages/project-mode/lib/index.js"
    },
    "./shared": {
      "types": "./packages/project-mode/lib/types/shared/index.d.ts",
      "default": "./packages/project-mode/lib/types/shared/index.js"
    },
    "./typert": {
      "types": "./packages/project-mode/lib/typert.host.d.ts",
      "default": "./packages/project-mode/lib/typert.host.js"
    },
    "./remote": {
      "types": "./packages/project-mode/lib/typert.remote-client.d.ts",
      "default": "./packages/project-mode/lib/typert.remote-client.js"
    },
    "./package.json": "./package.json",
    "./icon": "./packages/project-mode/assets/icon.svg",
    "./locale/*.json": "./packages/project-mode/locale/*.json",
    "./client": {
      "types": "./packages/project-mode/lib/types/client/index.d.ts",
      "default": "./packages/project-mode/lib/client.js"
    }
  },
  "icon": "./packages/project-mode/assets/icon.svg",
  "dsh": {
    "bundle": {
      "patch": "./packages/project-mode/cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-api-gateway",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-api-workspace-controller",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-chat",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-input-trigger"
      ]
```

</details>

**依据 3 · 源码核查**：[packages/project-mode/src/host/index.ts:653-686](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/index.ts#L653-L686)

按参与关系挂载工具与角色限制。

<details>
<summary>查看原文（34行）</summary>

```text
    if (old?.key === key) return;
    this.reconcilingTools = true;
    try {
      this.mounted.delete(agent);
      old?.dispose();
      if (participant) {
        const restrictions = deny.length
          ? agent.ctx.tools.suppress({ deny })
          : () => {};
        const tools: (() => void)[] = [];
        try {
          if (controls)
            for (const tool of this.moaTools)
              tools.push(agent.ctx.tools.register(tool));
          if (enabled) {
            tools.push(agent.ctx.tools.register(this.notesTool));
            tools.push(agent.ctx.tools.register(this.workspaceTool));
          }
          tools.push(agent.ctx.tools.register(this.messageTool));
          tools.push(agent.ctx.tools.register(this.contextTool));
          if (descriptor) {
            tools.push(applyRoleRestrictions(this.ctx, agent, descriptor.role));
          }
          this.mounted.set(agent, {
            key,
            dispose: () => {
              for (const off of tools.reverse()) off();
              restrictions();
            },
          });
        } catch (error) {
          for (const off of tools.reverse()) off();
          restrictions();
          throw error;
```

</details>

**依据 4 · 源码核查**：[packages/project-mode/src/host/moa/tools.ts:218-228](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/moa/tools.ts#L218-L228)

工具调用传入真实 Agent 和操作 ID。

<details>
<summary>查看原文（11行）</summary>

```text
    },
    output,
    async execute(args, exec) {
      if (!exec.agent) throw new Error("moa/agent-required");
      return JSON.stringify(
        await agents.dispatch(
          exec.agent,
          assignmentSchema.parse(args).tasks,
          toolOperationId(exec),
          exec.signal,
        ),
```

</details>

**依据 5 · 源码核查**：[packages/project-mode/src/host/worker-operations.ts:254-289](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/worker-operations.ts#L254-L289)

先准备分配、后原生入队和回执。

<details>
<summary>查看原文（36行）</summary>

```text
    const assignmentId = randomUUID();
    await this.prepareAssignment(
      agent,
      req,
      operationId,
      workerId,
      assignmentId,
      turn,
      placement,
      rootId,
    );
    let accepted = false;
    try {
      const messageId = nativeAdmit
        ? await nativeAdmit(signal)
        : await this.admitWorkerInput(
            agent,
            req,
            operationId,
            workerId,
            signal,
            options,
          );
      accepted = true;
      const receipt = await this.acceptReceipt(
        agent,
        operationId,
        workerId,
        assignmentId,
        messageId,
        turn,
        req.action === "spawn" ? undefined : req.delivery,
        rootId,
      );
      this.host.enqueue(rootId, () => this.host.ingest(workerId));
      return receipt;
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 原生回执、Worker 完成和结果被上游消费如何区分，失败如何恢复？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

派发入口捕获原生接收失败：能确定拒绝时写拒绝，否则把分配标为未知。早于分配回执到达的 Worker 完成会等待，避免把暂未确认的回合纳入完成；之后用项目、Worker 和回合结束序号构造完成身份。结果作为有 Worker 身份和回合号的消息，与投递条目一起持久化，再尝试入上游会话。恢复时只有原生历史对得上的收据才采用为消费状态。点对点消息也按真实会话身份和项目成员关系核对，无法凭外部标签选择任意会话。这些路径能解释为何收到派发回执并不等于协调者已读结果，但不能由源码断言异常情况下总可无重或零丢失，更不能把 Worker 完成当作业务成果合格。

#### 证据与依据

**依据 1 · 源码核查**：[packages/project-mode/src/host/worker-operations.ts:290-311](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/worker-operations.ts#L290-L311)

区分已知拒绝和未知交付。

<details>
<summary>查看原文（22行）</summary>

```text
    } catch (error) {
      const rejection = accepted ? undefined : nativeAdmissionRejection(error);
      await this.host.update(rootId, (r) => ({
        ...r,
        workers:
          rejection && req.action === "spawn"
            ? r.workers.map((w) =>
                w.id === workerId && w.lifecycle === "provisioning"
                  ? { ...w, lifecycle: "provision-failed" }
                  : w,
              )
            : r.workers,
        assignments: r.assignments.map((a) =>
          a.id === assignmentId
            ? {
                ...a,
                admission: rejection ? "rejected" : "unknown",
                ...(rejection ? { rejection } : {}),
              }
            : a,
        ),
      }));
```

</details>

**依据 2 · 源码核查**：[packages/project-mode/src/host/completion-outbox.ts:35-75](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/completion-outbox.ts#L35-L75)

早到结果等待，按项目、会话与结束序号识别完成。

<details>
<summary>查看原文（41行）</summary>

```text
  private async ingestCompletion(workerId: SessionId) {
    let r = this.host.owner(workerId);
    if (!r) return;
    const parentId = SessionId(r.project.coordinatorSessionId),
      agent = this.host.ctx.agents.get(workerId);
    let state: Projection;
    if (agent) state = projected(this.host.ctx, agent.session);
    else if (this.workerCuts.has(workerId))
      state = this.workerCuts.get(workerId)!;
    else {
      using observed =
        await this.host.ctx.sessionQuery.observeSession(workerId);
      state = observed.events.reduce(
        projection.apply,
        projection.init(observed.header, observed.inheritedEventCount),
      );
    }
    // Fast completion can precede the spawn/send receipt. Wait for accepted assignments.
    if (
      r.assignments.some(
        (a) =>
          a.workerId === workerId &&
          (a.admission === "prepared" || a.admission === "unknown"),
      )
    )
      return;
    for (const finished of state.finished) {
      const id = `${r.project.id}:${workerId}:${finished.seq}`;
      if (this.host.record(parentId)!.completions.some((c) => c.id === id))
        continue;
      const completion = {
        id,
        workerId,
        workerTurn: finished.turn,
        turnEndSeq: finished.seq,
        assignmentIds: r.assignments
          .filter(
            (a) => a.messageId && finished.messageIds.includes(a.messageId),
          )
          .map((a) => a.id),
        outcome: finished.reason,
```

</details>

**依据 3 · 源码核查**：[packages/project-mode/src/host/completion-outbox.ts:125-165](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/completion-outbox.ts#L125-L165)

保留结果身份、消息和待投递条目。

<details>
<summary>查看原文（41行）</summary>

```text
      const message = createUserMessage({
        source: {
          kind: "project-mode-result",
          form: "relay",
          completionId: id,
          workerId,
          workerTurn: finished.turn,
          senderSessionId: workerId,
          senderName: this.host.worker(r, workerId).name,
        },
        content: [
          {
            type: "text",
            text: `Worker ${this.host.worker(r, workerId).name} (${workerId}), turn ${finished.turn}, outcome ${finished.reason}. Completion ${id}. ${finished.lastAssistant ? `Final assistant ${finished.lastAssistant.messageId} at seq ${finished.lastAssistant.seq}:` : "No final assistant message in this turn."}`,
          },
          ...deliveredContent,
        ],
      });
      const recordedCompletion = reportPath
        ? { ...completion, reportPath }
        : completion;
      await this.host.update(parentId, (r) => settleContinuedOutcomes({
        ...r,
        completions: [...r.completions, recordedCompletion],
        deliveries: [
          ...r.deliveries,
          {
            completionId: id,
            targetId,
            message,
            state:
              (this.host.worker(r, workerId).lifecycle === "deleting" ||
                this.host.worker(r, workerId).lifecycle === "deleted") &&
              completion.outcome === "aborted"
                ? "suppressed"
                : "pending",
            attempts: 0,
          },
        ],
      }));
    }
```

</details>

**依据 4 · 源码核查**：[packages/project-mode/src/host/completion-outbox.ts:285-307](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/completion-outbox.ts#L285-L307)

通过匹配收据推进到已消费。

<details>
<summary>查看原文（23行）</summary>

```text
    const adopted = this.host
      .record(parentId)!
      .deliveries.filter(
        (d) =>
          d.state !== "consumed" &&
          d.state !== "suppressed" &&
          receipts.has(d.completionId) &&
          (d.targetId ?? parentId) === targetId &&
          !this.claimed.get(targetId)?.has(d.message.id),
      );
    if (adopted.length) {
      await this.host.update(parentId, (r) => ({
        ...r,
        deliveries: r.deliveries.map((d) =>
          adopted.some((a) => a.message.id === d.message.id)
            ? {
                ...d,
                state: "consumed",
                nativeReceipt: receipts.get(d.completionId),
                lastError: undefined,
              }
            : d,
        ),
```

</details>

**依据 5 · 源码核查**：[packages/project-mode/src/host/moa/messages.ts:492-509](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/moa/messages.ts#L492-L509)

原生 Agent 对象与协调项目成员绑定。

<details>
<summary>查看原文（18行）</summary>

```text
    membership(actor, targetId) {
      const record = host.record(actor.id) ?? host.owner(actor.id);
      if (
        !record ||
        record.project.mode !== "enabled" ||
        host.ctx.agents.get(actor.id) !== actor
      )
        throw new Error("moa/not-member");
      const member = (id: string) =>
        id === record.project.coordinatorSessionId ||
        record.workers.some(
          (w) =>
            w.id === id &&
            (w.lifecycle === "active" || w.lifecycle === "provisioning"),
        );
      if (!member(actor.id) || !member(targetId))
        throw new Error("moa/not-member");
      return record.project.coordinatorSessionId;
```

</details>

#### 缺口

- 异常关闭与后续恢复在各被声明支持的 DSH 版本未复现。
  **影响**：不能保证无重复结果或所有分配都可恢复。
  **进一步探讨**：使用可回滚测试配置检查派发回执前后重启，以及未驻留的目标会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 需要什么验证才能让它承担项目协作，什么时候还应手工分会话？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合已经用兼容 DSH、可以重建测试配置且经常平行处理研究或代码任务的人。应先用一个只读协调任务明确每个 Worker 要交的证据，比对手工派发所需的会话切换、结果确认及模型调用。另记录 Worker 完成态迟于或早于上游消费的情况，只有能核对原生结果和报告归属才算交付。路由变化、未知分配或结果无法确认消费时，保存会话与记录，切回人工协调。可验证的新设计是把未知分配与尚未消费的完成结果分别标记并显示恢复建议；如果现有记录能准确处理故障或该提示不能减少重复派发，就无须增加面板复杂度。

#### 证据与依据

**依据 1 · 源码核查**：[packages/project-mode/src/host/worker-operations.ts:277-308](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/worker-operations.ts#L277-L308)

回执失败不是统一的可安全重派状态。

<details>
<summary>查看原文（32行）</summary>

```text
      accepted = true;
      const receipt = await this.acceptReceipt(
        agent,
        operationId,
        workerId,
        assignmentId,
        messageId,
        turn,
        req.action === "spawn" ? undefined : req.delivery,
        rootId,
      );
      this.host.enqueue(rootId, () => this.host.ingest(workerId));
      return receipt;
    } catch (error) {
      const rejection = accepted ? undefined : nativeAdmissionRejection(error);
      await this.host.update(rootId, (r) => ({
        ...r,
        workers:
          rejection && req.action === "spawn"
            ? r.workers.map((w) =>
                w.id === workerId && w.lifecycle === "provisioning"
                  ? { ...w, lifecycle: "provision-failed" }
                  : w,
              )
            : r.workers,
        assignments: r.assignments.map((a) =>
          a.id === assignmentId
            ? {
                ...a,
                admission: rejection ? "rejected" : "unknown",
                ...(rejection ? { rejection } : {}),
              }
```

</details>

**依据 2 · 源码核查**：[packages/project-mode/src/host/completion-outbox.ts:285-307](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/packages/project-mode/src/host/completion-outbox.ts#L285-L307)

消费态能用原生收据判定。

<details>
<summary>查看原文（23行）</summary>

```text
    const adopted = this.host
      .record(parentId)!
      .deliveries.filter(
        (d) =>
          d.state !== "consumed" &&
          d.state !== "suppressed" &&
          receipts.has(d.completionId) &&
          (d.targetId ?? parentId) === targetId &&
          !this.claimed.get(targetId)?.has(d.message.id),
      );
    if (adopted.length) {
      await this.host.update(parentId, (r) => ({
        ...r,
        deliveries: r.deliveries.map((d) =>
          adopted.some((a) => a.message.id === d.message.id)
            ? {
                ...d,
                state: "consumed",
                nativeReceipt: receipts.get(d.completionId),
                lastError: undefined,
              }
            : d,
        ),
```

</details>

**依据 3 · 源码核查**：[scripts/verify-package.mjs:48-89](https://github.com/Burns1028/moa-plus/blob/979c0136d3ff754f8b21dc63952d3618ee43206e/scripts/verify-package.mjs#L48-L89)

作者对两种产物有独立验证路径，本次未执行。

<details>
<summary>查看原文（42行）</summary>

```text
try {
  for (const [label, cwd] of [
    ["npm", nested],
    ["forwarder", root],
  ]) {
    const [pack] = Object.values(JSON.parse(
      run(
        "npm",
        [
          "pack",
          "--json",
          "--ignore-scripts",
          "--workspaces=false",
          "--pack-destination",
          dist,
        ],
        cwd,
      ),
    ));
    const files = pack.files.map((f) => f.path);
    assert.ok(files.length > 25);
    assert.ok(
      !files.some((p) =>
        /(?:node_modules|\.tsbuildinfo|_build-|\.superpowers)/.test(p),
      ),
    );
    assert.ok(
      !files.some((p) => /lib\/types\/(?:host|client)\/.*\.js$/.test(p)),
    );
    const prefix = label === "npm" ? "" : "packages/project-mode/";
    for (const file of [
      "lib/index.js",
      "lib/client.js",
      "lib/types/host/index.d.ts",
      "lib/types/client/index.d.ts",
      "lib/types/shared/index.js",
      "lib/typert.host.js",
      "lib/typert.remote-client.js",
      "assets/icon.svg",
      "cordis.patch.yml",
    ])
      assert.ok(files.includes(prefix + file), file);
```

</details>

#### 缺口

- 未测真实团队的有效并行次数、净人工时间及模型用量。
  **影响**：无法推定节时或每个 Worker 都来源可靠。
  **进一步探讨**：比较同一批只读任务的受理、完成、核对时间和总模型账单。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
