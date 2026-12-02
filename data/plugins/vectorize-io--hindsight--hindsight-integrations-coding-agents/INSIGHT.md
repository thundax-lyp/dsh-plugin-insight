# Hindsight Coding Agents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a4299d0](https://github.com/hindsightai/hindsight/tree/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents)

<!-- BEGIN META -->
[![GitHub ★ 64,482](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64%2C482&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hindsightai/hindsight) [![npm 30d 139,367](https://img.shields.io/static/v1?label=npm+30d&message=139%2C367&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents)
<!-- END META -->

> **功能**：把 Hindsight 项目记忆接入 DeepSeek Harness，按工作区召回工程决策，并可自动写回会话。

> **亮点**：让记忆查询和写回自然经过 DSH 会话阶段，并按工作区绑定。支持条件工具的宿主还可按步骤减少无关模型工具。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：旧宿主可能忽略工具隐藏选项。即使屏蔽了新项目会话，旧 bank 的排队写回仍需在服务端与本地单查。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 在新会话重复工程交接时，什么时候会收到记忆，如何避免重复注入？](#detail-section-11)
  - [Q02 · 禁用工作区或子 Agent 会不会看见工具，它们执行时绑定到哪里？](#detail-section-12)
  - [Q03 · 初次启动会做哪些后台工作，远端可能收到哪些会话内容？](#detail-section-13)
  - [Q04 · 异步写回失败时，旧会话何时被补发，什么不能从成功日志推出？](#detail-section-14)
  - [Q05 · 谁值得试用，怎样比较有出处的回忆与人工交接？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：项目维护者可在新会话查找已记录的技术决定和验证办法。

先从项目文档、Git 记录与人工交接单找可证实的决策，把记忆视为线索。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工程记忆召回 | 将旧项目线索送入新用户步 | 内容和出处需复核 |
| 工作区工具 | 按调用者工作区读取或写入 | 宿主版本决定是否能隐藏定义 |
| 会话写回 | 保存当前会话自己的交换内容 | 服务接收和抽取分别核对 |
| 遗留会话补偿 | 在可读持久服务存在时恢复失败写入 | 检查 bank 权限和预算 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Agent 服务 | 必需 | 接入原生生命周期 | 无自动注入或写回 |
| Hindsight 服务与项目 bank | 必需 | 索引与查询项目记录 | 任务保留人工处理 |
| 支持按步工具条件的宿主 | 可见性需要 | 隐藏禁用作用域工具 | 老宿主可能仍展示定义 |
| 会话持久服务 | 重启补偿需要 | 重读旧会话自己的内容 | 旧重放未完成 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者标记独立项目和 bank | 记录输出服务及写入范围 |
| 会话 | 用户给出对照任务 | 检查注入及工具目录 |
| 退出 | 核对待发与服务端资料 | 异常时改回人工交接 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试服务和存储 | 确认工作区、bank 和授权 | 费用未量化 |
| 持续 | 服务查询、抽取和记忆存储 | 核对引用和批准记录内容 | 延迟和正确率未知 |
| 失败恢复 | 可能有待发送及旧数据 | 检查重放与删除责任 | 无法用工具隐藏推断已停写 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 项目交接 | 注入与记录绑定会话工作区 | 找到正确决策的比率 |
| 跨重启补偿 | 可选持久服务下可查旧会话 | 后端抽取及停用后的查阅范围 |

> **思考**：旧宿主可能忽略工具隐藏选项。即使屏蔽了新项目会话，旧 bank 的排队写回仍需在服务端与本地单查。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：让记忆查询和写回自然经过 DSH 会话阶段，并按工作区绑定。支持条件工具的宿主还可按步骤减少无关模型工具。[Q01](#research-q01) [Q02](#research-q02)

结构化绑定减少 npm profile 的显式宿主包依赖，但需要宿主事件和工具约定匹配。工作区缓存与每请求的鉴权更新承担不同作用。

<a id="detail-section-5"></a>

### 1.4 主要限制

旧宿主可能忽略工具隐藏选项。即使屏蔽了新项目会话，旧 bank 的排队写回仍需在服务端与本地单查。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

用一个隔离工作区和公开样例对照查出处，确认工作区与存储服务预期一致后再评估持续使用。发现旧写回范围不清时先暂停并采用原有交接资料。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码证实宿主注册、工作区匹配、按步过滤与历史补发路径。宿主版本差异、数据归属和项目收益待验。

- 已检查：作者 README、包清单、源码路径 hindsight-integrations/coding-agents/package.json、hindsight-integrations/coding-agents/cordis.patch.yml、hindsight-integrations/coding-agents/tsconfig.json、hindsight-integrations/coding-agents/src/dsh.ts、hindsight-integrations/coding-agents/src/core/host-client.ts、hindsight-integrations/coding-agents/src/core/runtime.ts、hindsight-integrations/coding-agents/src/core/transcript-dsh.ts、hindsight-integrations/coding-agents/src/core/retain-hook.ts、hindsight-integrations/coding-agents/src/core/session-start.ts、hindsight-integrations/coding-agents/src/core/transcript-util.ts 及固定范围 inventory；组件：hindsight-integrations/coding-agents。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：研究范围限于 DSH 子包的固定版本与依赖调用；目标宿主、实际远端和项目收益未执行。
- 下一步：各以一条唯一可追溯公开决策做正常、禁用、继承和故障恢复对照，记录目录、服务端及用户结果。

**分析版本**

- **仓库**：[hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- **版本号**：0.9.1（[固定提交 a4299d0](https://github.com/hindsightai/hindsight/tree/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把工程验证方法与固定出处配对，对照人工交接测试是否真的减少误采和核对时间。[Q05](#research-q05)

各以一条唯一可追溯公开决策做正常、禁用、继承和故障恢复对照，记录目录、服务端及用户结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 13 | 1 | 12 | — |
| .md | source | 5 | 2303 | — | — | 24041 |
| .mjs | source | 1 | 157 | 103 | 45 | — |
| .ts | source | 138 | 24151 | 15260 | 7793 | — |
| .ts | test | 91 | 29217 | 24550 | 2492 | — |

</details>

**活跃度**

[![Issue 未关闭 143](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=143&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 456](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=456&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 483](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=483&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：项目负责人在 DSH 更换会话后，如何按工作区核对 Hindsight 回忆、工具暴露和远端记忆写回的实际边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在新会话重复工程交接时，什么时候会收到记忆，如何避免重复注入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合在同一个项目反复交接决策和验证步骤。没有该插件时，维护者可查 Git、任务记录和手写交接。宿主会取实际会话的工作目录创建或复用 RuntimeCore，在最终决策准入之后只提取真实用户文本，工具续步的空提示不触发新的查询。Hindsight 得到带来源标记的回忆内容后，与宿主日志已有的最近注入块比较，只有变化才附到当前 step。Fork 和重启继承的标记不会仅因进程内状态丢失被重复插入。优势是减少自己定位旧决策的动作，找到的文字还要依据当前仓库再查，不能当作历史决定或验收的真相源。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:263-289](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L263-L289)

子 Agent 和用户文本过滤。

<details>
<summary>查看原文（27行）</summary>

```text
function workspaceForAgent(agent: DshAgent): Workspace | undefined {
  // A subagent session is a child of a conversation we already track: injecting into it would pay
  // for a second recall per delegation, and retaining it would file a fragment of a session that
  // the parent already stores in full.
  if (agent.session.header.origin === "subagent") return undefined;
  return workspaceFor(workspaceRoot(agent));
}

// ── message helpers ─────────────────────────────────────────────────────────────

/**
 * The human text in this step's claimed batch.
 *
 * `agent/pre-step` fires before EVERY step, including tool continuations that claimed no new input,
 * and other plugins contribute their own context messages to the same batch (V3 hosts tag them
 * `kind: 'plugin'`, V4 hosts use a producer-owned kind such as `time-context`). Only a
 * `kind: 'user'` message is a prompt worth recalling on.
 */
function promptOf(messages: readonly DshUserMessage[]): string {
  return (messages || [])
    .filter((message) => message?.source?.kind === "user")
    .flatMap((message) => message.content || [])
    .filter((block) => block?.type === "text" && block.text)
    .map((block) => block.text!)
    .join("\n")
    .trim();
}
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:291-315](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L291-L315)

标记消息和跨 fork/restart 去重根据。

<details>
<summary>查看原文（25行）</summary>

```text
/**
 * Build the injected memory message.
 *
 * `form: 'recall'` is dsh's own vocabulary for retrieved context, so its UI renders the block as
 * recalled material rather than as something the user typed. Session format V4 requires injected
 * messages to use a producer-owned source kind; `plugin:hindsight` is the canonical fallback name
 * for an unregistered plugin. The non-user source also keeps the block out of a write-back.
 */
function injectionMessage(text: string): DshUserMessage {
  return {
    id: randomUUID(),
    role: "user",
    content: [{ type: "text", text }],
    source: { kind: `plugin:${HINDSIGHT_PLUGIN}`, form: "recall" },
  };
}

/**
 * The text of the last memory block this session's history carries, if any.
 *
 * dsh keeps every injected message in the history it sends, so re-appending an unchanged block (the
 * per-turn roster) only stacks identical copies (#5026). This used to be remembered in a map keyed
 * by session id, which a fork (new id, inherited history) and a restart (empty map) both reset while
 * the block was still in the history — so the next unchanged recall appended a second copy (#5940).
 * Reading it off the history itself is what the model will actually see.
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:343-371](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L343-L371)

最终准入、召回进出及不重复附加。

<details>
<summary>查看原文（29行）</summary>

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
      if (!prompt) return decision;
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

#### 缺口

- 未测独立维护者能否更准确复查旧决策
  **影响**：回忆存在无法推断交接收益
  **进一步探讨**：用过期和仍有效的项目条目作反例，对照手工 Git 与记忆辅助的正确率。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 禁用工作区或子 Agent 会不会看见工具，它们执行时绑定到哪里？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

挂载在宿主工具面，而具体项目由会话 cwd 结合配置解析成工作区；关闭作用域缓存为 null，活跃作用域缓存 core、client 和 bank。调用带 Agent 时，会按呼叫会话重新绑定对应 bank 的工具，禁用工作区或子 Agent 则拒绝。没有 Agent 上下文的执行用注册模板，这是需要保持宿主调用边界的前提。新版在同一注册项额外传入 when，按准备步的 Agent 过滤工具；查询异常也返回隐藏。固定源码的兼容注释指出有的 0.2.3 alpha 忽略这类选项，因此入口不可见、拒绝执行和服务端权限是三个独立判断。连接端点在 client 构建时固定；配置可刷新相同端点的 token，但作用域切换不要假定老客户端立刻改址。同一进程可服务多个目录，应核对最终映射，并把服务授权配置当作独立控制。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:211-249](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L211-L249)

会话路径与进程域缓存。

<details>
<summary>查看原文（39行）</summary>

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
  // memory, so unlike opencode there is nothing to refetch over HTTP.
  core.setTranscriptSource(async (sessionId) => {
    const agent = liveAgents.get(sessionId);
    return agent ? readDshEvents(ownEvents(agent.session)) : [];
  });
  // A session whose write-back failed before the app quit has no live agent any more: it is read
  // back from the host's store, so a later process can replay it (#6559).
  core.setPastSessionSource(readStoredSession);
  const workspace: Workspace = { core, root };
  workspaces.set(root, workspace);
  return workspace;
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:478-505](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L478-L505)

带上下文执行绑定和按步可见性。

<details>
<summary>查看原文（28行）</summary>

```text
  for (const spec of specsOf(template)) {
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
          const workspace = exec?.agent ? workspaceForAgent(exec.agent) : template;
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
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:518-525](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L518-L525)

无 Agent 和查询失败时的判定。

```text
/** Whether the calling agent's workspace has memory on: the tools' visibility for that agent. */
export function hasMemory(agent: DshAgent | undefined): boolean {
  if (!agent) return false;
  try {
    return Boolean(workspaceForAgent(agent));
  } catch {
    return false;
  }
```

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/host-client.ts:30-49](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/host-client.ts#L30-L49)

全局禁用、项目身份、每库配置与项目范围。

<details>
<summary>查看原文（20行）</summary>

```text
/** Resolve config for one workspace: env + file + `harnesses.<name>`, then the `banks.<id>`
 *  section for the bank that directory maps to, with `optInOnly` enforced. */
export function resolveHostConfig(
  harness: string,
  directory: string
): { cfg: Config; bankId: string; project?: string } {
  const cfg0 = loadConfig({ harness });
  // A globally disabled plugin stops HERE, before bank derivation: `disabled` exists to be a
  // zero-overhead baseline — the same agent with no memory — not merely a silent one. Callers
  // return early on `cfg.disabled`, so the empty bank id never reaches a request.
  if (cfg0.disabled) return { cfg: cfg0, bankId: "" };
  const bankId = deriveBankIdOrSkip(cfg0, directory, harness);
  // An unidentifiable repository takes the same exit: no bank id is safer than a guessed one, and
  // `disabled` is the signal every caller already handles (#3950).
  if (bankId === null) return { cfg: { ...cfg0, disabled: true }, bankId: "" };
  const resolved = applyBankConfig(cfg0, bankId, directory);
  // The repository the bank is ABOUT, for page scoping — the same rule as deepen.ts: only a bank
  // that is this repo's, not one a `banks.<id>.bank` rename points several repos at (#4490).
  const project = resolved.bankId === bankId ? bankProjectName(resolved.cfg, directory) : undefined;
  return { ...resolved, project };
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/host-client.ts:60-88](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/host-client.ts#L60-L88)

端点固定与同端点令牌刷新分开。

<details>
<summary>查看原文（29行）</summary>

```text
export function resolveHostMemory(harness: string, directory: string): HostMemory {
  const { cfg, bankId, project } = resolveHostConfig(harness, directory);
  return {
    cfg,
    bankId,
    client: new HindsightClient({
      apiUrl: cfg.apiUrl,
      apiToken: cfg.apiToken,
      headers: cfg.apiHeaders,
      bank: bankId,
      // Names the repo in the initiative pages this host captures, as the seeded pages do.
      project,
      pageScope: cfg.pageScope,
      maxParallelRetains: cfg.maxParallelRetains,
      observationScopes: cfg.observationScopes,
      pageSearchLimit: cfg.pageSearchLimit,
      recallOptions: cfg.recallOptions,
      recallTags: resolveRecallTags(cfg.recallTags, { directory, harness, bankId }),
      recallTagsMatch: cfg.recallTagsMatch,
      // The credential a host STARTED with is not the one it must keep using: enable auth or
      // rotate the key mid-session and the snapshot 401s every call until restart (#3600). Read
      // through the same pipeline the constructor used, so a per-bank `banks.<id>.apiToken` is
      // honoured on re-resolution exactly as it was on the first one.
      // The URL stays the one this client was built with, so a token re-read after the config
      // moved this directory to ANOTHER server is that server's credential: never send it here.
      tokenProvider: () => {
        const live = resolveHostConfig(harness, directory).cfg;
        return live.apiUrl === cfg.apiUrl ? live.apiToken : cfg.apiToken;
      },
```

</details>

#### 缺口

- 0.2.2 及 0.2.3 alpha 没有宿主对照结果
  **影响**：工具架构变化可能使只读或禁用的用户仍看到定义
  **进一步探讨**：为两个独立 bank、禁用目录和子 Agent 对照模型目录及真实调用回执。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 初次启动会做哪些后台工作，远端可能收到哪些会话内容？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

会话启动并不等同于 0 网络、0 写入：runtime 可以同步配套 Skill，预热 daemon，在允许配置下尝试更新，并进入共享冷启动配置。在未进行深化且服务未失联时，关闭自动种子仍可进入配置 bank 的步骤；该步骤提交策略和默认配置，是否管理由配置决定；直接禁用工作区才会提前退出。会话转录转换保留真实用户和助手文本并按工具动作选择性提供元信息，剔除插件注入，这里不保存独立的工具结果事件。未列入保留策略的工具写成简明动作，keepToolInputs 所选字段可以作为助手文字写入；这和工具副作用是否成功也不是一件事。首次治理投入包括有效 bank、出站地址和允许留存的数据范围；无法仅靠 prompt 文字过滤或用户从界面没有看到工具推断服务端没有记录。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:154-183](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/runtime.ts#L154-L183)

会话开启的配套 Skill、daemon、更新与启动上下文。

<details>
<summary>查看原文（30行）</summary>

```text
  async seedIfCold(repoPath: string | undefined): Promise<void> {
    // Anti-recursion: a headless survey session runs the agent (which loads this plugin) with
    // HINDSIGHT_DISABLE_HOOKS=1 — the tools stay registered (toolSpecs, so the survey can ingest),
    // but seeding/recall/write-back must no-op or the survey would re-seed itself (see core/survey.ts).
    if (process.env.HINDSIGHT_DISABLE_HOOKS) return;
    // Companion skill, the same housekeeping `runSessionStartHook` does for hook harnesses — but
    // with `install`, because a persistent-plugin host can be wired by its OWN plugin manager
    // (`dsh plugin add …`, `cline plugin install`), a route our installer never sees, leaving the
    // plugin loaded with its tools registered and no skill on disk at all (#4406). No-op for a host
    // with no skills directory (opencode; opencode2 registers it in memory instead).
    syncCompanionSkill(this.harness, { install: true });
    // Daemon mode: this is the SessionStart of a persistent-plugin host, so it owns the same
    // warm-up the hook harnesses do in `runSessionStartHook` — start it before the user has typed
    // anything, wait only briefly, and let a cold one keep coming up in the background. Without it
    // these hosts never started a daemon at all and every request failed with ECONNREFUSED (#3524);
    // `runSessionStartHook` is a hook-only wrapper, so calling `buildSessionStartContext` directly
    // (as every plugin harness does) skipped the ensure entirely.
    await ensureDaemon(this.cfg, this.harness, { waitMs: DAEMON_WAIT_SESSION_START_MS });
    // Same session-start housekeeping the hook harnesses do in `runSessionStartHook`: a persistent
    // plugin host is a session start too, and leaving it out would mean opencode/Kilo/Cline users
    // never got an update — the parity gap `ensureDaemon` above already had to be fixed for.
    void maybeAutoUpdate(this.cfg);
    try {
      const out = await buildSessionStartContext({
        cwd: repoPath || process.cwd(),
        bankId: this.bankId,
        cfg: this.cfg,
        client: this.client,
        harness: this.harness,
      });
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/core/transcript-dsh.ts:73-97](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/transcript-dsh.ts#L73-L97)

转录源角色、筛选和工具动作转换。

<details>
<summary>查看原文（25行）</summary>

```text
export function readDshEvents(events: readonly DshSessionEvent[]): TransportTurn[] {
  const turns: TransportTurn[] = [];
  for (const event of events || []) {
    if (!event || typeof event !== "object") continue;
    const stamp = stampOf(event);
    if (event.type === "user/message") {
      const message = event.data as DshMessage | undefined;
      if (!message || message.source?.kind !== "user") continue;
      const text = stripInjectedMemory(textOf(message)).trim();
      if (text) turns.push({ role: "user", content: text, ...stamp });
    } else if (event.type === "assistant/message") {
      const message = (event.data as { message?: DshMessage } | undefined)?.message;
      if (!message) continue;
      const text = stripInjectedMemory(textOf(message)).trim();
      if (text) turns.push({ role: "assistant", content: text, ...stamp });
    } else if (event.type === "tool/call") {
      const call = event.data as { name?: string; arguments?: string } | undefined;
      if (!call?.name) continue;
      turns.push({
        ...toolTurn(call.name, parseArgs(call.arguments)),
        ...stamp,
      });
    }
  }
  return turns;
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/core/host-client.ts:30-49](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/host-client.ts#L30-L49)

禁用和 bank 配置的实际位置。

<details>
<summary>查看原文（20行）</summary>

```text
/** Resolve config for one workspace: env + file + `harnesses.<name>`, then the `banks.<id>`
 *  section for the bank that directory maps to, with `optInOnly` enforced. */
export function resolveHostConfig(
  harness: string,
  directory: string
): { cfg: Config; bankId: string; project?: string } {
  const cfg0 = loadConfig({ harness });
  // A globally disabled plugin stops HERE, before bank derivation: `disabled` exists to be a
  // zero-overhead baseline — the same agent with no memory — not merely a silent one. Callers
  // return early on `cfg.disabled`, so the empty bank id never reaches a request.
  if (cfg0.disabled) return { cfg: cfg0, bankId: "" };
  const bankId = deriveBankIdOrSkip(cfg0, directory, harness);
  // An unidentifiable repository takes the same exit: no bank id is safer than a guessed one, and
  // `disabled` is the signal every caller already handles (#3950).
  if (bankId === null) return { cfg: { ...cfg0, disabled: true }, bankId: "" };
  const resolved = applyBankConfig(cfg0, bankId, directory);
  // The repository the bank is ABOUT, for page scoping — the same rule as deepen.ts: only a bank
  // that is this repo's, not one a `banks.<id>.bank` rename points several repos at (#4490).
  const project = resolved.bankId === bankId ? bankProjectName(resolved.cfg, directory) : undefined;
  return { ...resolved, project };
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/session-start.ts:398-422](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/session-start.ts#L398-L422)

先按配置维护 bank，后按 autoSeed 选择是否建页。

<details>
<summary>查看原文（25行）</summary>

```text
  if (!deepening && !noAnswer) {
    // The deepen engine is what configures the bank; without it a session write-back would name a
    // `conversation` strategy the bank does not have, and the server would extract it with its
    // generic rules (CL-Bench: "The user is working on Question 11", "The agent ran a query").
    // Best-effort: an unreachable server is retried next session.
    const configured = await client
      .configureBankSettings?.({
        manage: cfg.manageBankConfig,
        extractionMode: cfg.retainExtractionMode,
        defaults: cfg.defaultBankConfig,
      })
      .then(
        () => true,
        (e: unknown) => {
          noAnswer = isNoAnswerError(e);
          return false;
        }
      );
    // A directory with no git history gets its pages here too (#5982): they are written from the
    // bank's memories, not from git, so only `autoSeed: false` (which also stops deepen) skips them.
    // Only once the settings went through: a server that just timed out on them would otherwise
    // make the session start wait out a second timeout for nothing.
    if (configured && cfg.autoSeed !== false) {
      // Best-effort, like the settings above.
      await client.seedPages?.(buildPageTrigger(cfg), cfg.pages, cfg.customPages).catch(() => {});
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/transcript-util.ts:110-128](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/transcript-util.ts#L110-L128)

有明确输入保留策略时可把工具调用升级为包含原输入文本的助手轮。

<details>
<summary>查看原文（19行）</summary>

```text
/**
 * The turn one tool call becomes: an assistant turn holding the text it delivered, when it is a
 * tool the user named in `keepToolInputs`, otherwise the compact action line. A reply sent through
 * a tool IS what the assistant told the human; as a bare tool name the session kept none of it,
 * and the human's next message ("yes, do that") lost what it answered. A call the host reports as
 * FAILED delivered nothing, so it stays an action line: pass `failed` where the reader knows it.
 *
 * Every reader builds its tool turns here, so "each tool call becomes a compact action line" in the
 * readers' own docs always means: unless `keepToolInputs` names the tool.
 */
export function toolTurn(
  tool: string,
  input: unknown,
  failed = false
): { role: string; content: string } {
  const said = failed ? "" : keptToolText(tool, input);
  return said
    ? { role: "assistant", content: said }
    : { role: "action", content: actionLine(tool, input) };
```

</details>

#### 缺口

- 未检查服务器端抽取、可见性和保留策略实效
  **影响**：私有代码及含敏感信息的工具参数应在授权范围内单独核对
  **进一步探讨**：使用人工造样、授权 bank、无秘钥占位符，对照服务请求和最终文档。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 异步写回失败时，旧会话何时被补发，什么不能从成功日志推出？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主在 turn-stopping 读同会话自己的事件，fork 的继承前缀不重新写。core 对完全相同的转录用指纹跳过，修改或变短仍可继续处理。写回被后台调度，日志 retain_ok 表示该调用成功，不能代表远端抽取或文档可查。一次成功后才会尝试有时间预算的 orphan 重放，使用宿主可选的 sessionPersistence 取旧会话自己的事件。补偿根据旧 cursor 的 bank 套用当前对应配置，不能重新做旧目录范围判断，撤销本轮项目配置时仍需查看旧 cursor、持久存储与远端状态。持久服务不可用时读回为空，不承诺跨重启补全。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:126-145](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L126-L145)

宿主持久化可选和读取自有事件。

<details>
<summary>查看原文（20行）</summary>

```text
/** Held while the host provides it (see `apply`); without it a past session reads back as empty,
 *  so it is not replayed. */
let sessionStore: DshSessionPersistence | undefined;

/** Every workspace core's past-session source: whatever store the host provides right now. */
export async function readStoredSession(sessionId: string): Promise<TransportTurn[]> {
  return sessionStore ? readPastSession(sessionStore, sessionId) : [];
}

/** A stored session's own turns, read through the host's store — the same slice `ownEvents` takes. */
export async function readPastSession(
  store: DshSessionPersistence,
  sessionId: string
): Promise<TransportTurn[]> {
  const handle = await store.open(sessionId, "read");
  try {
    const { events } = await handle.read();
    return readDshEvents(events.slice(handle.inheritedEventCount ?? 0));
  } finally {
    await handle.close();
```

</details>

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:191-208](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L191-L208)

写回排除继承前缀。

<details>
<summary>查看原文（18行）</summary>

```text
export function dshSessionEvents(
  session: Pick<DshSession, "snapshotEvents" | "events">
): readonly DshSessionEvent[] {
  return session.snapshotEvents?.() ?? session.events ?? [];
}

/**
 * The events this session produced itself — what its write-back saves. A fork saves only its new
 * turns (#5940): the prefix it inherited is the parent's conversation, which the parent already
 * stores, and the child's first write-back used to send all of it again under its own document,
 * re-extracting history the bank already held. The full log is still what the model sees, so
 * everything else (the injection dedupe below) reads `dshSessionEvents`.
 */
export function ownEvents(
  session: Pick<DshSession, "snapshotEvents" | "events" | "inheritedEventCount">
): readonly DshSessionEvent[] {
  return dshSessionEvents(session).slice(session.inheritedEventCount ?? 0);
}
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:332-364](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/runtime.ts#L332-L364)

turn idle 取历史、写回开关及指纹。

<details>
<summary>查看原文（33行）</summary>

```text
  async onSessionIdle(sessionId: string): Promise<void> {
    if (process.env.HINDSIGHT_DISABLE_HOOKS) return; // anti-recursion (see seedIfCold)
    if (!sessionId || !this.fetchTranscript) return;
    let turns: TransportTurn[];
    try {
      turns = await this.fetchTranscript(sessionId);
    } catch (e) {
      diag(this.harness, "idle_fetch_failed", {
        error: describeError(e),
        session: sessionId,
      });
      return;
    }
    if (!turns.length) return;
    this.recordUsage(sessionId, turns, true); // idle: the reply is in
    if (!this.writeBackEnabled) return; // usage above is local and recorded regardless (#5391)
    const st = this.stateFor(sessionId);
    // idle can fire more than once for one exchange (and again on a session with no new activity),
    // so skip a transcript identical to the one idle last wrote. Only IDENTICAL: a growth-only count
    // stalled write-back for good once a compaction shortened the transcript (#6314) — the count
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
    this.retain(sessionId, turns, st.startTs, "idle");
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:445-489](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/runtime.ts#L445-L489)

一次成功触发受限重放。

<details>
<summary>查看原文（45行）</summary>

```text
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
      );
    this.inFlight.add(write);
    void write.finally(() => this.inFlight.delete(write));
  }

  /**
   * Re-send the write-backs of this harness's other sessions whose last one failed — the shared
   * replay the hook harnesses run on every Stop (#6097), fed by the host's session store instead of
   * a transcript file, since these hosts keep their turns in memory (#6559). Same filters, bank
   * routing and cursor, so a write that did land collapses server-side. Never throws.
   */
  private async replayOrphans(currentSessionId: string): Promise<void> {
    if (!this.fetchPastSession || replaying.has(this.harness)) return;
    replaying.add(this.harness);
    try {
      await replayOrphanedSessions({
        harness: this.harness,
        currentSessionId,
        // Unresolved: each orphan is routed through its OWN bank's overrides.
        cfg: loadConfig({ harness: this.harness }),
        fetchTurns: this.fetchPastSession,
        deadline: Date.now() + REPLAY_BUDGET_MS,
        cursors: this.cursors,
      });
    } catch (e) {
      diag(this.harness, "retain_replay_failed", { error: describeError(e) });
    } finally {
      replaying.delete(this.harness);
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/retain-hook.ts:237-275](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/retain-hook.ts#L237-L275)

对旧 cursor 使用其 bank 配置并重建请求客户端。

<details>
<summary>查看原文（39行）</summary>

```text
    if (sessionId === args.currentSessionId) continue;
    // Never start one that cannot finish before the host kills this process.
    if (Date.now() + REQUEST_BUDGET_MS > args.deadline) return;
    // A cursor with no file is a persistent-plugin session: only its host can give its turns back.
    const transcriptPath = cursor.paths?.at(-1);
    if (transcriptPath ? !existsSync(transcriptPath) : !args.fetchTurns) continue;
    // Resolved from the bank id alone: the ended session's working folder is not known here, so a
    // folder-scoped (`paths`) override does not apply — a `banks.<id>` section does.
    const { cfg, bankId } = applyBankConfig(args.cfg, cursor.bank);
    if (cfg.disabled || !cfg.retainSessions) continue;
    if (transcriptPath && cfg.skipOriginators.length) {
      const originator = args.originator?.(transcriptPath);
      if (originator && cfg.skipOriginators.includes(originator)) continue;
    }
    let turns: TransportTurn[];
    try {
      // Guarded: a reader can throw on a damaged file (see transcript-qwen.ts), and one bad old
      // transcript must neither reject this Stop hook nor stop the others from being replayed.
      turns = transcriptPath ? readTranscript(transcriptPath) : await args.fetchTurns!(sessionId);
    } catch (e) {
      // A host that no longer has the session (deleted, or another project's) is not a failed
      // write: say so quietly. The cursor stays owed, so it is asked again — one cheap local read
      // per save — until the age window drops it. ponytail: clear its owed flags if that shows up.
      diag(harness, transcriptPath ? "retain_replay_failed" : "retain_replay_unavailable", {
        error: describeError(e),
        session: sessionId,
      });
      continue;
    }
    if (!turns.length) continue;
    const client = (args.makeClient ?? ((o) => new HindsightClient(o)))({
      apiUrl: cfg.apiUrl,
      apiToken: cfg.apiToken,
      headers: cfg.apiHeaders,
      bank: bankId,
      maxParallelRetains: cfg.maxParallelRetains,
      observationScopes: cfg.observationScopes,
    });
    const t0 = Date.now();
```

</details>

#### 缺口

- 服务端是否被重复提交、最终闩锁清除及撤权后孤儿记录状态未测
  **影响**：不能将待补发视为保存或者删除承诺
  **进一步探讨**：用测试 bank 在故障前后检查本地 cursor、远端接收和抽取。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 谁值得试用，怎样比较有出处的回忆与人工交接？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已获项目授权的维护者可用虚构或公开样例试一个隔离 bank，先明确哪些工作区启用、哪些内容允许写。跟踪一个更改过的工程决定和一个验证方法，比较工具召回与手写交接能否指回同一固定证据。首次设置和持续核对都需要维护人，服务资源、存量清理和重放时间未知。尚未验证的方向是把验证方法和固定出处作为记忆交付的硬条件，然后观察新人误采旧结论、核查时间和回滚负担。混淆真实和旧代结论，或关停后无法核清遗留写回时，停止自动交接，保留仓库里的人工材料。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:343-371](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L343-L371)

召回产生消息但未验证出处正确。

<details>
<summary>查看原文（29行）</summary>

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
      if (!prompt) return decision;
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

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:445-489](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/core/runtime.ts#L445-L489)

补偿需要纳入退出检查。

<details>
<summary>查看原文（45行）</summary>

```text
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
      );
    this.inFlight.add(write);
    void write.finally(() => this.inFlight.delete(write));
  }

  /**
   * Re-send the write-backs of this harness's other sessions whose last one failed — the shared
   * replay the hook harnesses run on every Stop (#6097), fed by the host's session store instead of
   * a transcript file, since these hosts keep their turns in memory (#6559). Same filters, bank
   * routing and cursor, so a write that did land collapses server-side. Never throws.
   */
  private async replayOrphans(currentSessionId: string): Promise<void> {
    if (!this.fetchPastSession || replaying.has(this.harness)) return;
    replaying.add(this.harness);
    try {
      await replayOrphanedSessions({
        harness: this.harness,
        currentSessionId,
        // Unresolved: each orphan is routed through its OWN bank's overrides.
        cfg: loadConfig({ harness: this.harness }),
        fetchTurns: this.fetchPastSession,
        deadline: Date.now() + REPLAY_BUDGET_MS,
        cursors: this.cursors,
      });
    } catch (e) {
      diag(this.harness, "retain_replay_failed", { error: describeError(e) });
    } finally {
      replaying.delete(this.harness);
```

</details>

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:488-505](https://github.com/hindsightai/hindsight/blob/a4299d0d7db09393484aa72cdb1bf0b4a8d5daa7/hindsight-integrations/coding-agents/src/dsh.ts#L488-L505)

显示和实际执行范围需按工作区观察。

<details>
<summary>查看原文（18行）</summary>

```text
        async execute(args: Record<string, unknown>, exec: DshToolRunContext): Promise<string> {
          // Bind to the caller's repository, not to whichever workspace happened to load first.
          const workspace = exec?.agent ? workspaceForAgent(exec.agent) : template;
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
```

</details>

#### 缺口

- 逐任务的查证准确率、运营费用和退出时间未取样
  **影响**：目前只能提出有限试用条件
  **进一步探讨**：用同一变更案例交叉评估，识别无效引用和额外检查成本。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
