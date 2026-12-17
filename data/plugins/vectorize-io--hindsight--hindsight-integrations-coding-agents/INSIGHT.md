# Hindsight Coding Agents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[cf1536c](https://github.com/hindsightai/hindsight/tree/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents)

<!-- BEGIN META -->
[![GitHub ★ 74,285](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74%2C285&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hindsightai/hindsight) [![npm 30d 100,496](https://img.shields.io/static/v1?label=npm+30d&message=100%2C496&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents)
<!-- END META -->

> **功能**：为 DSH 编码会话提供长期记忆检索、页面工具与后台写回。

> **亮点**：工具可按当前工作区选择，记忆随人工输入进入对话，重复内容可省去再次追加。[Q01](#research-q01)[Q02](#research-q02)

> **主要限制**：轮停时指纹先于后台写入更新，重复事件可能直接跳过。要判断是否入库，还得核对实际条目。[Q03](#research-q03)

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
  - [Q01 · 哪些输入会触发检索，重复注入如何避免？](#detail-section-11)
  - [Q02 · 工具能否按调用仓库隔离？](#detail-section-12)
  - [Q03 · 轮停后能立即确认入库吗？](#detail-section-13)
  - [Q04 · 按标签列举文档能作为写入凭据吗？](#detail-section-14)
  - [Q05 · 怎样验收一次跨会话交接并控制成本？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：轮换仓库修复故障时，可在新会话查找上次验证参数。[Q05](#research-q05)

手工交接可明确写出仓库和命令，但需要开发者持续整理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆注入 | 带回历史线索 | 需要新人工输入及有效工作区 |
| 后台写回 | 保存完成交换 | 轮停不保证成功 |
| 页面工具 | 操作记忆页面 | 依赖宿主工具服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 代理事件 | 必需 | 触发注入和轮停 | 宿主版本不兼容时无法接入 |
| Hindsight 服务及独立库 | 试用必需 | 查询和保存 | 网络、权限及单价须另核 |
| 工具条件支持 | 按仓库隐藏时需要 | 过滤入口 | 旧版可能仍显示 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员分配两个测试库 | 核对不同库名 |
| 加载 | 开发者向测试配置加入子包 | 确认工具可见范围 |
| 执行 | 分别记录不同验证参数 | 检查写入诊断和正文 |
| 验收 | 换会话查询 | 串库则禁用并核查残留 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 测试服务资源 | 配置库与权限 | 单价未知 |
| 持续使用 | 查询与写回资源 | 检查参数是否过期 | 等待与工时未知 |
| 失败恢复 | 重查与存储费用 | 比对记录并处理留存 | 重放完成时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 检索 | 按条件追加记忆 | 实际命中率 |
| 后台保存 | 按指纹去重 | 跨进程补写成功率 |

> **思考**：轮停时指纹先于后台写入更新，重复事件可能直接跳过。要判断是否入库，还得核对实际条目。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：工具可按当前工作区选择，记忆随人工输入进入对话，重复内容可省去再次追加。[Q01](#research-q01)[Q02](#research-q02)

可复用工作区重绑定，但应把工具可见、成功调用和远端确认分开监测。

<a id="detail-section-5"></a>

### 1.4 主要限制

轮停时指纹先于后台写入更新，重复事件可能直接跳过。要判断是否入库，还得核对实际条目。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用两条互斥命令测试仓库切换，在新会话逐字复核。查不到时先排除分页遗漏，暂停依赖自动交接。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

宿主接线与后台路径已有源码支持。提示改动及真实节时仍待验证。

- 已检查：作者 README、包清单、源码路径 hindsight-integrations/coding-agents/package.json、hindsight-integrations/coding-agents/cordis.patch.yml、hindsight-integrations/coding-agents/src/dsh.ts、hindsight-integrations/coding-agents/src/core/runtime.ts、hindsight-integrations/coding-agents/src/core/hook.ts、hindsight-integrations/coding-agents/src/core/hindsight.ts 及固定范围 inventory；组件：hindsight-integrations/coding-agents。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查 DSH 入口及共享查询、写回和分页分支。未验证实际库权限、网络或其他宿主。
- 下一步：按正确复现次数比较交接时间与查询成本，另测后台失败后重启。

**分析版本**

- **仓库**：[hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- **版本号**：0.9.1（[固定提交 cf1536c](https://github.com/hindsightai/hindsight/tree/cf1536c47b091c3f02739f4612fcdc5477c03a7e)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验在提示旁显示库名和写入结果，检查能否减少跨仓库误用命令。[Q05](#research-q05)

按正确复现次数比较交接时间与查询成本，另测后台失败后重启。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 13 | 1 | 12 | — |
| .md | source | 5 | 2311 | — | — | 24329 |
| .mjs | source | 1 | 157 | 103 | 45 | — |
| .ts | source | 144 | 25510 | 16234 | 8113 | — |
| .ts | test | 94 | 30178 | 25417 | 2524 | — |

</details>

**活跃度**

[![Issue 未关闭 184](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=184&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 501](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=501&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 564](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=564&color=737b86&logo=github)](https://github.com/hindsightai/hindsight/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：跨仓库开发者能否在下次 DSH 会话找回上次验证方法且不误用别处记录？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些输入会触发检索，重复注入如何避免？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

配置层挂载包的 dsh 导出，在模型步骤前等待下游决定。只有进入步骤、未取消且工作区可用才继续。工具续步没有新人工输入时直接返回。核心清除嵌入的旧记忆，空文本删除待注入块。首轮还会加入页面说明与可用的固定上下文。

走反思分支时，客户端按配置时限请求低预算综合。只有符合回退条件的错误才进入替代查询。返回块若与历史最后一次插件注入相同就不再追加。这个比较发生在核心处理之后，减少重复消息并不保证没有检索开销；即使有页面说明，也不能据此认定召回了具体决策。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/package.json:59-61](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/package.json#L59-L61)

导出原生入口。

```text
    "./server": "./index.js",
    "./dsh": "./dist/dsh.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
```

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/package.json:73-76](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/package.json#L73-L76)

指向配置层。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/cordis.patch.yml:16-18](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/cordis.patch.yml#L16-L18)

挂载子路径。

```text
- insert:
    - id: hindsight
      name: "@vectorize-io/hindsight-coding-agents/dsh"
```

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:540-551](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L540-L551)

注册步骤与轮停事件。

<details>
<summary>查看原文（12行）</summary>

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
```

</details>

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:347-371](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L347-L371)

检查人工消息并按完整文本去重。

<details>
<summary>查看原文（25行）</summary>

```text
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

**依据 6 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:213-219](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/runtime.ts#L213-L219)

空查询清掉旧块。

```text
    const prompt = stripInjectedMemory(rawPrompt).trim();
    // No prompt text means no recall, so no block for this turn either: the previous turn's block
    // must not be handed out again, since every host now persists it into the user message.
    if (!prompt) {
      this.injection.delete(sessionId);
      return;
    }
```

**依据 7 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:245-250](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/runtime.ts#L245-L250)

首轮说明独立于返回内容。

```text
    if (turns === 1) {
      blocks.push(buildPagesPreamble(output.pages, toolGuideOpts(this.cfg)));
      const pinned = await loadSessionContext(this.client, this.cfg.sessionContext, this.harness);
      if (pinned) blocks.push(pinned);
    }
    if (output.context) blocks.push(output.context);
```

**依据 8 · 源码核查**：[hindsight-integrations/coding-agents/src/core/hook.ts:350-358](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/hook.ts#L350-L358)

反思请求带预算与时限。

```text
    const timeoutMs = cfg.reflectTimeoutMs;
    try {
      reflectAnswer = await client.reflect(buildReflectQuery(prompt), {
        // Automatic reflection runs inside the host's hook window. Hindsight's low budget is the
        // supported default for bounded reflect calls; callers that explicitly invoke the MCP
        // tool still get the deeper high-budget path.
        budget: "low",
        timeoutMs,
      });
```

**依据 9 · 源码核查**：[hindsight-integrations/coding-agents/src/core/hook.ts:390-394](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/hook.ts#L390-L394)

符合条件时可回退。

```text
      if (e instanceof ReflectError && e.fallbackEligible) {
        fallback = await reflectFallback(harness, query, client, cfg.injectTimeoutMs);
        // The fallback body is cached exactly like a reflect answer: injected once, not retried.
        if (fallback) reflectAnswer = fallback;
      }
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具能否按调用仓库隔离？

**研究主题**：工程质量与复用、缺陷与关键质疑、贡献与相对优势

#### 完整回答

按目录获取的工作区内保存客户端与记忆库配置，禁用状态也缓存。子代理直接跳过。支持工具条件的宿主用当前代理判断是否展示工具，工作区解析抛错时隐藏。相比给所有仓库固定一份工具描述，可避免向已停用仓库展示无用入口。旧版忽略条件时仍可能展示。

执行工具时有代理就重新绑定其工作区，查不到定义会返回不可用文本。没有代理上下文时会用注册模板，不能把显示层过滤当作数据隔离证明。若两个仓库实际共用库名，目录不同也不够。试用前应对照库名并以两个无敏感数据的仓库验证交叉查询。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:223-238](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L223-L238)

按根目录缓存工作区及禁用判定。

<details>
<summary>查看原文（16行）</summary>

```text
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

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:263-268](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L263-L268)

排除子代理。

```text
function workspaceForAgent(agent: DshAgent): Workspace | undefined {
  // A subagent session is a child of a conversation we already track: injecting into it would pay
  // for a second recall per delegation, and retaining it would file a fragment of a session that
  // the parent already stores in full.
  if (agent.session.header.origin === "subagent") return undefined;
  return workspaceFor(workspaceRoot(agent));
```

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:488-495](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L488-L495)

执行时代理缺失回退模板。

```text
        async execute(args: Record<string, unknown>, exec: DshToolRunContext): Promise<string> {
          // Bind to the caller's repository, not to whichever workspace happened to load first.
          const workspace = exec?.agent ? workspaceForAgent(exec.agent) : template;
          if (!workspace) return "Hindsight memory is disabled for this workspace.";
          const bound = specsOf(workspace).find((candidate) => candidate.name === spec.name);
          if (!bound) return `Hindsight tool ${spec.name} is unavailable.`;
          return runSpec(bound, args);
        },
```

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:497-505](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L497-L505)

条件注册与旧版兼容边界。

```text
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

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:519-525](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L519-L525)

解析异常隐藏工具。

```text
export function hasMemory(agent: DshAgent | undefined): boolean {
  if (!agent) return false;
  try {
    return Boolean(workspaceForAgent(agent));
  } catch {
    return false;
  }
```

#### 缺口

- 不同宿主是否始终提供调用代理未实测。
  **影响**：不能断言模板分支永远不可达。
  **进一步探讨**：对比有无代理上下文的测试请求实际命中的记忆库。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 轮停后能立即确认入库吗？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

轮停让核心从活跃代理读取本会话事件。读取失败只留下诊断，空记录直接结束。即便统计了本地使用量，写回开关也可能关闭。开启后以内容指纹跳过相同记录，缩短的记录仍可重新提交，适应会话压缩。

指纹在发起写入前更新，后台任务带目录、库和会话信息写入，成功后尝试重放其他失败记录，异常则记失败。因此同一份记录再次触发轮停可能被去重，无法靠重复触发保证补写。应先核对写入诊断，再用独立会话核实目标内容；跨进程补读还依赖历史会话可取。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:374-381](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L374-L381)

轮停移交核心。

```text
    async turnStopping({ agent }: { agent: DshAgent }): Promise<void> {
      const workspace = resolve(agent);
      if (!workspace) return;
      const sessionId = agent.session.header.id;
      liveAgents.set(sessionId, agent);
      // The stop boundary is the only moment the completed exchange is readable, so this bypasses
      // the turn cadence exactly like the opencode idle path it shares (`onSessionIdle`).
      await workspace.core.onSessionIdle(sessionId);
```

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/dsh.ts:240-246](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/dsh.ts#L240-L246)

实时事件及旧会话来源。

```text
  core.setTranscriptSource(async (sessionId) => {
    const agent = liveAgents.get(sessionId);
    return agent ? readDshEvents(ownEvents(agent.session)) : [];
  });
  // A session whose write-back failed before the app quit has no live agent any more: it is read
  // back from the host's store, so a later process can replay it (#6559).
  core.setPastSessionSource(readStoredSession);
```

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:332-355](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/runtime.ts#L332-L355)

读失败、写回开关和去重。

<details>
<summary>查看原文（24行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:362-364](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/runtime.ts#L362-L364)

先记指纹再触发写回。

```text
    st.retainedTurns = turns.length;
    st.retainedFingerprint = fingerprint;
    this.retain(sessionId, turns, st.startTs, "idle");
```

**依据 5 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:428-443](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/runtime.ts#L428-L443)

传递目录和记忆库标记。

<details>
<summary>查看原文（16行）</summary>

```text
        retainLiveSession(
          this.client,
          sessionId,
          turns,
          turns[0]?.timestamp ?? startTs,
          this.harness,
          {
            cursors: this.cursors,
            stamp: buildRetainStamp(this.cfg, {
              directory: this.projectDir,
              harness: this.harness,
              bankId: this.bankId,
              sessionId,
            }),
          }
        )
```

</details>

**依据 6 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:445-463](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/runtime.ts#L445-L463)

成功后重放，失败诊断，跟踪后台写入。

<details>
<summary>查看原文（19行）</summary>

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
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 按标签列举文档能作为写入凭据吗？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

文档列表可辅助寻找记录，但不适合独立证明写回成功或失败。按标签查询时优先使用服务端游标，否则用偏移量，ID 集合合并重复项。无游标时页长不足或集合达到总数就停止。若服务没有给总数，默认值为零，首个无游标页就可能结束。解析失败也会跳出并返回已收集部分。

分页遗漏与尚未写入都可能表现为查不到目标；找到 ID 也没有核对内容版本。验收应查具体条目和当时的验证命令，先比对库与标签，再排查分页、失败日志和历史源。此处检验的是枚举辅助方法，不假设每次模型请求都会枚举文档。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/src/core/hindsight.ts:776-797](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/hindsight.ts#L776-L797)

游标、默认总数、异常退出与集合返回。

<details>
<summary>查看原文（22行）</summary>

```text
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
```

</details>

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验收一次跨会话交接并控制成本？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

在多个仓库轮流修复相似故障时，开发者常得翻旧会话找特定分支上的验证参数。若规范文档已经包含最新命令，直接引用通常更便宜。对文档尚未更新的情形，可在两个隔离测试库放入互斥参数，结束首轮并核查写入，换会话询问同一故障，再核对命令和仓库。

假设把实际命中的库名和写入结果与记忆提示一起展示，能减少把相似命令用错仓库。与手工交接、原提示分组比较，在同样故障和模型下记录错库率、首次正确定位时间、检索费用和核验工时。若准确性不升且核验更慢，放弃提示改动。若出现错库，立即禁用配置行并核查远端留存；停用不能替代清理。

#### 证据与依据

**依据 1 · 源码核查**：[hindsight-integrations/coding-agents/cordis.patch.yml:9-15](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/cordis.patch.yml#L9-L15)

外部配置及停用办法。

```text
# Memory itself is configured OUTSIDE dsh, in ~/.hindsight/coding-agent.json (server URL, token,
# bank naming, opt-outs) — the same file every other Hindsight coding-agent harness reads. To turn
# it off for one profile without uninstalling, patch this row in the profile's own
# cordis.patch.yml:
#
#   - id: hindsight
#     disabled: true
```

**依据 2 · 源码核查**：[hindsight-integrations/coding-agents/src/core/runtime.ts:436-441](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/runtime.ts#L436-L441)

已有目录与库信息用于标记。

```text
            stamp: buildRetainStamp(this.cfg, {
              directory: this.projectDir,
              harness: this.harness,
              bankId: this.bankId,
              sessionId,
            }),
```

**依据 3 · 源码核查**：[hindsight-integrations/coding-agents/src/core/hook.ts:350-358](https://github.com/hindsightai/hindsight/blob/cf1536c47b091c3f02739f4612fcdc5477c03a7e/hindsight-integrations/coding-agents/src/core/hook.ts#L350-L358)

自动请求占用预算和等待时间。

```text
    const timeoutMs = cfg.reflectTimeoutMs;
    try {
      reflectAnswer = await client.reflect(buildReflectQuery(prompt), {
        // Automatic reflection runs inside the host's hook window. Hindsight's low budget is the
        // supported default for bounded reflect calls; callers that explicitly invoke the MCP
        // tool still get the deeper high-budget path.
        budget: "low",
        timeoutMs,
      });
```

#### 缺口

- 缺少真实交接工时和错库对照。
  **影响**：无法认定维护服务划算。
  **进一步探讨**：以正确复现故障为合格单位分别统计费用和时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
