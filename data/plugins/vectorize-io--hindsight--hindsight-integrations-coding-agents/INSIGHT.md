# Hindsight Coding Agents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[e37ab0a](https://github.com/hindsightai/hindsight/tree/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents)

<!-- BEGIN META -->
[![GitHub ★ 75,689](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=75%2C689&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hindsightai/hindsight) [![npm 30d 101,993](https://img.shields.io/static/v1?label=npm+30d&message=101%2C993&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents)
<!-- END META -->

> **功能**：Host 将 prompt 前检索、轮停处理及显式工具绑定到会话工作区；共享客户端按标签枚举服务端 bank。

> **亮点**：DSH pre-step 在有新人工输入且当前工作区已解析时查询；相同注入不重复，轮停由该工作区处理已完成交换。[Q01](#research-q01)

> **主要限制**：分页解析失败可能留下不完整清单，轮停也不能证明异步写回已完成。交接时需核对原文归属和服务端记录。[Q02](#research-q02)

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
  - [Q01 · 工程交接在什么点得到上下文且不把另一个工作区带进来？](#detail-section-11)
  - [Q02 · 游标分页影响哪条路径，旧服务或部分结果如何看待？](#detail-section-12)
  - [Q03 · 按工作区的记忆是否能降低交接成本？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复接手同一工程的维护者，要找最近技术决定和验证步骤，且避免把另一仓库的内容带入当前会话。

先读工程决策记录和人工交接，再按固定提交复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件监听 | 查回和写回项目资料 | 工作区获准和目的明确 |
| 模型工具 | 显式记忆操作 | 宿主条件注册及获准工作区 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Host 将 prompt 前检索、轮停处理及显式工具绑定到会话工作区；共享客户端按标签枚举服务端 bank。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 先读工程决策记录和人工交接，再按固定提交复核。 | 确认原状态 |
| 检查代表路径 | 需要重复接手工程的开发者可只用隔离合成仓库核对回读。 | 确认记忆来源指向当前项目。 |
| 对照和恢复 | 在两个隔离的合成项目对照按工作区回读和人工查证。 | 不可承诺取代工程交接记录或量化性能收益。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离工作区和 bank | 准备合成决策 | 耗时未测 |
| 持续 | 保留与查证、服务开销 | 检查不同工作区与冷扫描 | 延迟未知 |
| 恢复 | 停用测试写回 | 回固定交接文档 | 服务端状态待核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | DSH pre-step 在有新人工输入且当前工作区已解析时查询；相同注入不重复，轮停由该工作区处理已完成交换。 | 不可承诺取代工程交接记录或量化性能收益。 |
| 假设目标 | 未验证假设：正确范围和可辨证据令下一次会话更快找到验证方法。 | 目前没有隔离环境的正确出处率、首次布置和恢复耗时。 |

> **思考**：分页解析失败可能留下不完整清单，轮停也不能证明异步写回已完成。交接时需核对原文归属和服务端记录。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：DSH pre-step 在有新人工输入且当前工作区已解析时查询；相同注入不重复，轮停由该工作区处理已完成交换。[Q01](#research-q01)

按工作区绑定和按指纹去重可复用，但分页中断缺少完整性标记，释放时也没有等待所有写回。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

分页解析失败可能留下不完整清单，轮停也不能证明异步写回已完成。交接时需核对原文归属和服务端记录。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

需要重复接手工程的开发者可只用隔离合成仓库核对回读。相比手工翻记录，当前工作区注入增加同会话线索。若归属或写回状态不清，停用测试并回固定文档。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 hindsight-integrations/coding-agents/package.json、hindsight-integrations/coding-agents/cordis.patch.yml、hindsight-integrations/coding-agents/tsup.config.ts、hindsight-integrations/coding-agents/src/dsh.ts、hindsight-integrations/coding-agents/src/core/hindsight.ts、hindsight-integrations/coding-agents/src/core/session-start.ts、hindsight-integrations/coding-agents/src/core/runtime.ts 及固定范围 inventory；组件：hindsight-integrations/coding-agents。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 coding-agents 子包；本轮不运行宿主、向服务发送记录或写入 bank。
- 下一步：在两份公开合成条例对照按工作区回读和人工查证。

**分析版本**

- **仓库**：[hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- **版本号**：0.10.1（[固定提交 e37ab0a](https://github.com/hindsightai/hindsight/tree/e37ab0a5ea7431d6c4cf9bb261182ec244af4445)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：正确范围和可辨证据令下一次会话更快找到验证方法。[Q03](#research-q03)

在两份公开合成条例对照按工作区回读和人工查证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 13 | 1 | 12 | — |
| .md | source | 5 | 2501 | — | — | 27944 |
| .mjs | source | 1 | 157 | 103 | 45 | — |
| .ts | source | 152 | 27618 | 17554 | 8840 | — |
| .ts | test | 103 | 33640 | 28454 | 2741 | — |

</details>

**活跃度**

[![Issue 未关闭 189](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=189&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 507](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=507&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 557](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=557&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：工程人员能否跨 DSH 会话查回项目决策，并区分冷启动扫描、会话检索和停止后写回？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 工程交接在什么点得到上下文且不把另一个工作区带进来？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

DSH pre-step 在有新人工输入且当前工作区已解析时查询；相同注入不重复，轮停由该工作区处理已完成交换。原先维护者逐次翻项目文档，使用时应在两份合成仓库核同题仅回本仓并能找出证据来源。工作区未开启时调用显式返回禁用；早期 Host 可能仍显示工具项，目录不代表已访问。 会话头没有 cwd 时回退到进程目录，因此必须确认工程映射和实际记忆库，不能从工具可见就断言隔离。子代理不单独解析工作区。没有调用 Agent 的工具路径可能沿用模板工作区。与翻阅文档相比，增量是将检索前移到输入阶段，验证证据仍要回到项目。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/package.json:54-61](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/package.json#L54-L61)

导出 dsh 子入口。

```text
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./server": "./index.js",
    "./dsh": "./dist/dsh.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
```

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/package.json:73-76](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/package.json#L73-L76)

引用补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/cordis.patch.yml:9-18](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/cordis.patch.yml#L9-L18)

外部配置和挂载。

<details>
<summary>查看原文（10行）</summary>

```text
# Memory itself is configured OUTSIDE dsh, in ~/.hindsight/coding-agent.json (server URL, token,
# bank naming, opt-outs) — the same file every other Hindsight coding-agent harness reads. To turn
# it off for one profile without uninstalling, patch this row in the profile's own
# cordis.patch.yml:
#
#   - id: hindsight
#     disabled: true
- insert:
    - id: hindsight
      name: "@vectorize-io/hindsight-coding-agents/dsh"
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/tsup.config.ts:28-29](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/tsup.config.ts#L28-L29)

构建来源。

```text
    // DeepSeek Harness loads this as a native Cordis plugin — see src/dsh.ts.
    dsh: "src/dsh.ts",
```

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:43-43](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L43-L43)

要求 agents。

```text
export const inject = ["agents"];
```

**依据 6 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:597-615](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L597-L615)

挂接事件与可选服务。

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(ctx: DshContext): void {
  const hooks = createDshHooks(workspaceForAgent);
  ctx.on("agent/session-start", hooks.sessionStart);
  // `prepend: true` puts this listener outermost, so the injection is appended AFTER every other
  // contributor's messages — the memory block reads last, closest to the model's turn.
  ctx.on("agent/pre-step", hooks.preStep, { prepend: true });
  ctx.on("agent/turn-stopping", hooks.turnStopping);
  ctx.on("agent/disposed", hooks.disposed);
  // The tools registry is optional: a composition without it (a bare headless assembly) still gets
  // recall, injection and write-back.
  ctx.inject(["tools"], (toolCtx) => {
    registerTools(toolCtx, process.cwd());
  });
  // Optional too: without it, a session that failed to save before a restart is not retried.
  ctx.inject(["sessionPersistence"], (scoped) => {
    const store = scoped.sessionPersistence;
    sessionStore = store;
    // Cordis disposes this scope when the service goes away; a re-inject sets the new one.
    scoped.on?.("dispose", () => {
```

</details>

**依据 7 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:214-241](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L214-L241)

按会话目录派生记忆库。

<details>
<summary>查看原文（28行）</summary>

```text
function workspaceRoot(agent: DshAgent): string {
  return agent.session.header.cwd || process.cwd();
}

/**
 * The memory runtime for one workspace root, built on first use.
 *
 * Bank derivation and the per-bank opt-out live here rather than in `apply`, because the plugin
 * loads before any session exists and the process may end up serving several unrelated
 * repositories. Building one has NO side effect: the seed is started by `ensureSeeded` when a
 * session actually opens, so merely registering the tools never seeds the launch directory.
 */
function workspaceFor(root: string): Workspace | undefined {
  const cached = workspaces.get(root);
  if (cached !== undefined) return cached ?? undefined;

  // One shared builder for every long-lived host (core/host-client.ts): the global switch, the
  // per-bank opt-out and `optInOnly` all land in `cfg.disabled`.
  const { cfg, bankId, client } = resolveHostMemory(HARNESS, root);
  if (cfg.disabled) {
    workspaces.set(root, null); // inert: same agent, no memory (baseline parity)
    return undefined;
  }
  // The 5th argument is this host's whole reason for existing here: RuntimeCore binds the
  // page tools (and retain stamps) to the workspace it is given, and dsh's process cwd is the
  // launch directory, routinely a different repository from the session's.
  const core = new RuntimeCore(client, bankId, cfg, HARNESS, root);
  // The write-back path reads the log back off the live agent — dsh keeps the whole session in
```

</details>

**依据 8 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:266-272](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L266-L272)

跳过子代理。

```text
function workspaceForAgent(agent: DshAgent): Workspace | undefined {
  // A subagent session is a child of a conversation we already track: injecting into it would pay
  // for a second recall per delegation, and retaining it would file a fragment of a session that
  // the parent already stores in full.
  if (agent.session.header.origin === "subagent") return undefined;
  return workspaceFor(workspaceRoot(agent));
}
```

**依据 9 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:371-412](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L371-L412)

只处理进入步骤，查询后比较相同文本。

<details>
<summary>查看原文（42行）</summary>

```text
    async preStep(
      { agent, signal }: PreStepPayload,
      next: () => Promise<PreStepDecision>
    ): Promise<PreStepDecision> {
      const decision = await next();
      if (decision.kind !== "enter" || signal.aborted) return decision;
      const workspace = resolve(agent);
      if (!workspace) return decision;
      const sessionId = agent.session.header.id;
      liveAgents.set(sessionId, agent);
      // A resumed session gets no `agent/session-start` in some compositions; seeding here too
      // keeps the cold-check exactly-once without depending on which events a host fired.
      ensureSeeded(workspace);
      // No new human input means a tool continuation: recall already ran for this turn, and its
      // block is already in the history the model is about to be sent.
      const prompt = promptOf(decision.messages);
      if (!prompt) {
        // A batch with messages but no prompt is the case that once went silent (#7033): a kind
        // this adapter does not read. Say so, once per session and set of kinds, since a plugin's
        // context message can ride along on every tool step. An empty batch is a plain
        // continuation and stays quiet.
        const kinds = [...new Set(decision.messages.map((m) => m?.source?.kind))].sort().join(",");
        const seen = skipped.get(sessionId) ?? new Set<string>();
        if (decision.messages.length && !seen.has(kinds)) {
          seen.add(kinds);
          skipped.set(sessionId, seen);
          diag(HARNESS, "inject_skipped", { session: sessionId, reason: "no-user-message", kinds });
        }
        return decision;
      }
      await workspace.core.onPrompt(sessionId, prompt);
      const injection = workspace.core.getInjection(sessionId);
      if (!injection) {
        diag(HARNESS, "inject_empty", { session: sessionId });
        return decision;
      }
      if (injection === lastInjectedText(dshSessionEvents(agent.session))) {
        diag(HARNESS, "inject_unchanged", { session: sessionId });
        return decision;
      }
      diag(HARNESS, "inject_ok", { session: sessionId, chars: injection.length });
      return { kind: "enter", messages: [...decision.messages, injectionMessage(injection)] };
```

</details>

**依据 10 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:532-563](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L532-L563)

工具执行时绑定调用者。

<details>
<summary>查看原文（32行）</summary>

```text
    toolCtx.tools.register(
      {
        name: spec.name,
        description: spec.description,
        parameters: toDshParameters(spec),
        output: {
          schema: { type: "string" },
          render: (_args: unknown, value: string) => [{ type: "text", text: value }],
        },
        async execute(args: Record<string, unknown>, exec: DshToolRunContext): Promise<string> {
          // Bind to the caller's repository, not to whichever workspace happened to load first.
          const workspace = exec?.agent
            ? workspaceForAgent(exec.agent)
            : template.schemaOnly
              ? undefined
              : template;
          if (!workspace) return "Hindsight memory is disabled for this workspace.";
          const bound = specsOf(workspace).find((candidate) => candidate.name === spec.name);
          if (!bound) return `Hindsight tool ${spec.name} is unavailable.`;
          return runSpec(bound, args);
        },
      },
      // Registered on the host plane, so without a condition every session saw the suite, including
      // one whose workspace `optInOnly` leaves off: 8 schemas it pays for and can only get "memory
      // is disabled" from (#7032). dsh evaluates this per model step with the preparing agent, so a
      // session sees the tools only where its own workspace has memory. A subagent sees none, as
      // `workspaceForAgent` gives it no workspace and its calls already answered "disabled". A
      // throw here would fail the whole step (TOOL_ACTIVATION_FAILED), so a lookup that throws
      // hides the tools instead.
      // dsh 0.2.3 alphas take no options and ignore it: there the tools stay visible, as before.
      { when: ({ agent }) => hasMemory(agent) }
    );
```

</details>

#### 缺口

- 未观察实际目录与记忆库映射。
  **影响**：无法保证跨库隔离。
  **进一步探讨**：用同名不同结论的两个合成工程检验出处。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 游标分页影响哪条路径，旧服务或部分结果如何看待？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

按标签枚举已入库文档使用游标优先，旧服务未给游标时仍走 offset。session-start 冷检查读取 git 文档与盘点标记，这一变化影响已存在文档的判断与后端读取量，没有改变 prompt 前的选择条件。解析失败退出循环并返回当时的 ID 集，不能把少量结果当成真正全量。工作区关闭也不能证明服务器已有条目被删除，需要独立核对写回队列与存储边界。 请求异常使冷检查状态未知，而首个响应无法解析时可能返回空集，缺少盘点标记时会影响首次导入判断。轮停按内容指纹决定是否提交保留任务；处理返回不能证明写回成功。释放监听清除本地引用，不等待冲刷，需从服务端回读确认。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/core/hindsight.ts:946-979](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/core/hindsight.ts#L946-L979)

游标与 offset 以及解析失败返回。

<details>
<summary>查看原文（34行）</summary>

```text
    tag: string,
    tagsMatch: "all" | "all_strict" = "all",
    timeoutMs?: number
  ): Promise<Set<string>> {
    const ids = new Set<string>();
    const limit = 500;
    // Follow `next_cursor` when the server hands one out: stepping `offset` made it re-sort every
    // document before each page and re-count the bank on every request (#7184). A server older
    // than the cursor ignores the param and sends none, so the walk falls back to `offset`.
    let cursor: string | undefined;
    for (let offset = 0; ; offset += limit) {
      const page = cursor ? `cursor=${encodeURIComponent(cursor)}` : `offset=${offset}`;
      const q = `?tags=${encodeURIComponent(tag)}&tags_match=${tagsMatch}&limit=${limit}&${page}`;
      const r = await this.req("GET", this.bankUrl(`/documents${q}`), undefined, [], timeoutMs);
      let items: { id?: string }[] = [];
      let total = 0;
      try {
        const j = (await r.json()) as {
          items?: { id?: string }[];
          total?: number;
          next_cursor?: string | null;
        };
        items = j.items || [];
        total = j.total ?? 0;
        cursor = j.next_cursor ?? undefined;
      } catch {
        break;
      }
      for (const it of items) if (it.id) ids.add(it.id);
      if (cursor) continue;
      if (items.length < limit || ids.size >= total) break; // last page reached
    }
    return ids;
  }
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/core/session-start.ts:285-310](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/core/session-start.ts#L285-L310)

请求失败与空集的冷检查分支。

<details>
<summary>查看原文（26行）</summary>

```text
  if (cfg.autoSeed !== false) {
    if (hasGit(cwd)) {
      // The LIVE bank is the ONLY state (cold-check-wins): delete the bank and the next session is
      // a true first-open — no client-side flags can contradict it. Opting out of memory is the
      // `disabled` config field (global or per-harness), not a hidden state file.
      {
        let docIds: Set<string> | undefined;
        try {
          docIds = await client.listDocumentIds("source:git", "all_strict", cfg.injectTimeoutMs);
        } catch (e) {
          docIds = undefined; // server unreachable: transient — do nothing, try again next session
          noAnswer = isNoAnswerError(e);
        }

        // No git documents is not the whole story: under `gitIngest: "none"` none are ever
        // written, so a bank an earlier session already surveyed still reads as cold and every
        // session would launch another survey (#5124). Its survey-baseline markers say otherwise
        // — the same evidence the warm branch below reads. An unreadable marker list keeps the
        // git-only answer.
        let baselines: Set<string> | undefined;
        if (docIds?.size === 0) {
          baselines = await client
            .listDocumentIds(SURVEY_BASELINE_TAG, "all_strict")
            .catch(() => undefined);
        }
        cold = docIds !== undefined ? docIds.size === 0 && !baselines?.size : undefined;
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:415-430](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L415-L430)

轮停调用 idle，释放不等待 flush。

<details>
<summary>查看原文（16行）</summary>

```text
    async turnStopping({ agent }: { agent: DshAgent }): Promise<void> {
      const workspace = resolve(agent);
      if (!workspace) return;
      const sessionId = agent.session.header.id;
      liveAgents.set(sessionId, agent);
      // The stop boundary is the only moment the completed exchange is readable, so this bypasses
      // the turn cadence exactly like the opencode idle path it shares (`onSessionIdle`).
      await workspace.core.onSessionIdle(sessionId);
    },

    // No `core.flush()` here, unlike the opencode/pi/amp exit hooks (#7671): dsh calls this
    // listener synchronously and awaits nothing, so a flush could not hold the exit.
    disposed({ agent }: { agent: DshAgent }): void {
      liveAgents.delete(agent.session.header.id);
      skipped.delete(agent.session.header.id);
    },
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:363-376](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/core/runtime.ts#L363-L376)

按指纹去重后交给保留流程。

<details>
<summary>查看原文（14行）</summary>

```text
    // never climbed back past the old high-water mark. A shorter or rewritten transcript is retained
    // and planRetain turns it into a replace.
    const fingerprint = fingerprintTurns(turns, turns.length);
    if (fingerprint === st.retainedFingerprint) return;
    if (turns.length < st.retainedTurns)
      diag(this.harness, "retain_after_shrink", {
        from: st.retainedTurns,
        to: turns.length,
        session: sessionId,
      });
    st.retainedTurns = turns.length;
    st.retainedFingerprint = fingerprint;
    this.retain(sessionId, turns, st.startTs, "idle", true);
  }
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:449-491](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/core/runtime.ts#L449-L491)

后台保留有成功与失败诊断。

<details>
<summary>查看原文（43行）</summary>

```text
    // unlike the Stop hook it costs the host nothing: this call already returns before the retain
    // does. Deliberately not gated on the result — retain proceeds either way, so an unreachable
    // daemon produces the same `retain_failed` diagnostic as an unreachable Cloud server.
    const write = ensureDaemon(this.cfg, this.harness, { waitMs: DAEMON_WAIT_RETAIN_MS })
      .then(() =>
        // Dated by the transcript's first turn when it has one, like the hook path: the date is in
        // the replace's bytes, and a replay from another process (which only has the turns) has to
        // rebuild the same bytes to go out as the same operation (#6559).
        retainLiveSession(
          this.client,
          sessionId,
          turns,
          turns[0]?.timestamp ?? startTs,
          this.harness,
          {
            cursors: this.cursors,
            stamp,
            ...(usesSessionsApi(this.cfg, this.harness)
              ? {
                  session: turnSessionOptions(this.cfg, sessionId, this.harness, stamp),
                  turnEnd,
                }
              : {}),
          }
        )
      )
      .then(() => {
        diag(this.harness, "retain_ok", {
          ms: Date.now() - t0,
          turns: turns.length,
          session: sessionId,
          trigger,
        });
        // The server just took a write, so it is worth retrying the ones that failed (#6559).
        return this.replayOrphans(sessionId);
      })
      .catch((e) =>
        diag(this.harness, "retain_failed", {
          ms: Date.now() - t0,
          error: describeError(e),
          session: sessionId,
          trigger,
        })
```

</details>

#### 缺口

- 未测新旧服务分页在数据变化、异常响应和大量条目时的一致性。
  **影响**：不能据客户端分支确认增量同步无遗漏或性能提升。
  **进一步探讨**：用隔离服务替身核查三页、末页无游标和一页无效 JSON。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 按工作区的记忆是否能降低交接成本？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：正确范围和可辨证据令下一次会话更快找到验证方法。首次要隔离测试 repo、服务和 bank；持续有服务器和笔记保留、索引及队列复查；失败停写回并按人工记录恢复。未测召回质量、维护工时、数据量和时延；另比游标与旧分页的服务耗时。 分别用人工文档和会话注入回答两个项目的同题，记录首次找对原文的时间、误归属率和每次交接服务费。若出现跨库引用或确认出处更慢，停用对应 profile 的插件行，回到文档，并单独核查已存文档和待处理写回。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/cordis.patch.yml:9-18](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/cordis.patch.yml#L9-L18)

独立配置与关闭方式。

<details>
<summary>查看原文（10行）</summary>

```text
# Memory itself is configured OUTSIDE dsh, in ~/.hindsight/coding-agent.json (server URL, token,
# bank naming, opt-outs) — the same file every other Hindsight coding-agent harness reads. To turn
# it off for one profile without uninstalling, patch this row in the profile's own
# cordis.patch.yml:
#
#   - id: hindsight
#     disabled: true
- insert:
    - id: hindsight
      name: "@vectorize-io/hindsight-coding-agents/dsh"
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:407-430](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/dsh.ts#L407-L430)

重复文本与轮停处理。

<details>
<summary>查看原文（24行）</summary>

```text
      if (injection === lastInjectedText(dshSessionEvents(agent.session))) {
        diag(HARNESS, "inject_unchanged", { session: sessionId });
        return decision;
      }
      diag(HARNESS, "inject_ok", { session: sessionId, chars: injection.length });
      return { kind: "enter", messages: [...decision.messages, injectionMessage(injection)] };
    },

    async turnStopping({ agent }: { agent: DshAgent }): Promise<void> {
      const workspace = resolve(agent);
      if (!workspace) return;
      const sessionId = agent.session.header.id;
      liveAgents.set(sessionId, agent);
      // The stop boundary is the only moment the completed exchange is readable, so this bypasses
      // the turn cadence exactly like the opencode idle path it shares (`onSessionIdle`).
      await workspace.core.onSessionIdle(sessionId);
    },

    // No `core.flush()` here, unlike the opencode/pi/amp exit hooks (#7671): dsh calls this
    // listener synchronously and awaits nothing, so a flush could not hold the exit.
    disposed({ agent }: { agent: DshAgent }): void {
      liveAgents.delete(agent.session.header.id);
      skipped.delete(agent.session.header.id);
    },
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:476-491](https://github.com/hindsightai/hindsight/blob/e37ab0a5ea7431d6c4cf9bb261182ec244af4445/hindsight-integrations/coding-agents/src/core/runtime.ts#L476-L491)

写回结果诊断。

<details>
<summary>查看原文（16行）</summary>

```text
        diag(this.harness, "retain_ok", {
          ms: Date.now() - t0,
          turns: turns.length,
          session: sessionId,
          trigger,
        });
        // The server just took a write, so it is worth retrying the ones that failed (#6559).
        return this.replayOrphans(sessionId);
      })
      .catch((e) =>
        diag(this.harness, "retain_failed", {
          ms: Date.now() - t0,
          error: describeError(e),
          session: sessionId,
          trigger,
        })
```

</details>

#### 缺口

- 目前没有隔离环境的正确出处率、首次布置和恢复耗时。
  **影响**：不可承诺取代工程交接记录或量化性能收益。
  **进一步探讨**：在两份公开合成条例对照按工作区回读和人工查证。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
