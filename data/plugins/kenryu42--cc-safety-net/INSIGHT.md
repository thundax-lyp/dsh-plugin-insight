# CC Safety Net

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[01dd651](https://github.com/kenryu42/cc-safety-net/tree/01dd651930caf03774678164d8bb635c916a5433)

<!-- BEGIN META -->
[![GitHub ★ 2,278](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C278&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenryu42/cc-safety-net) [![npm 30d 219,328](https://img.shields.io/static/v1?label=npm+30d&message=219%2C328&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net)
<!-- END META -->

> **功能**：为 DSH 工具调用添加执行前规则检查，并在执行后提示部分未纳入检查的工具。

> **亮点**：将部分审批条件落实为可追查规则编号的判断，并附加覆盖提醒。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：事后提醒无法撤销操作，提醒去重也让沉默不足以证明已检查。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 团队希望降低误操作风险时，如何区分事先检查和事后提醒？](#detail-section-11)
  - [Q02 · 拒绝记录能说明什么？](#detail-section-12)
  - [Q03 · 已有审批流程还需哪些维护？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护开发环境时，需要区分规则拒绝、检查故障和执行后提醒。

原生审批由人逐次判断，管理员仍须负责工作区权限与工具清单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 执行前检查 | 规则判断 | 不能替代权限控制 |
| 事件监听 | 追加覆盖提示 | 没有撤销作用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node 22+ 与 DSH | 必需 | 加载插件 | 无法确认兼容 |
| 工具守卫服务 | 必需 | 登记规则判断 | 保留原生审批 |
| 审核人员 | 采用需要 | 核对配置与记录 | 不可确认覆盖 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核实目标配置 | 确认守卫已登记 |
| 检查 | 核对无害样例记录 | 分开故障与拒绝 |
| 复查 | 对照工具清单 | 缺项保留人工审查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 部署 | 本机环境开销未知 | 安排桌面退出 | 时间未测 |
| 运行 | 分析与日志开销未知 | 核对策略及误报 | 随工具数量变化 |
| 恢复 | 审计保管成本未知 | 恢复人工核验 | 排查时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 规则 | 可返回带编号的拒绝 | 实际误报率 |
| 提醒 | 按会话与工具去重 | 完整覆盖率 |

> **思考**：事后提醒无法撤销操作，提醒去重也让沉默不足以证明已检查。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将部分审批条件落实为可追查规则编号的判断，并附加覆盖提醒。[Q01](#research-q01) [Q02](#research-q02)

常规拒绝和分析故障分开处理，审计材料可能带输入内容，须限制可见范围。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

事后提醒无法撤销操作，提醒去重也让沉默不足以证明已检查。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

保留原生审批，仅在隔离样例中验证覆盖，无法确认错误策略时继续人工复核。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查守卫和审计分支，未运行插件或测试实际拦截率。

- 已检查：作者 README、包清单、源码路径 package.json、src/entries/deepseek-harness/index.ts、src/hosts/deepseek-harness/guard.ts、dist/deepseek-harness/cordis.patch.yml、src/gate/pipeline.ts、src/hosts/hook/plugin-adapter.ts、src/gate/secret/secret-protection.ts、src/hosts/deepseek-harness/install.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅限 DSH 工具入口和防御性使用边界，不评价其他宿主。
- 下一步：使用无敏感内容的模拟记录对照启用清单、判定阶段及审批结果。

**分析版本**

- **仓库**：[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)
- **版本号**：2.10.3（[固定提交 01dd651](https://github.com/kenryu42/cc-safety-net/tree/01dd651930caf03774678164d8bb635c916a5433)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用仅含工具名和检查阶段的统计辅助清单核对，比较工时与漏记次数。[Q03](#research-q03)

使用无敏感内容的模拟记录对照启用清单、判定阶段及审批结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 65 | 3880 | — | — | 39377 |
| .ts | source | 308 | 59821 | 54681 | 415 | — |
| .ts | test | 265 | 70426 | 64904 | 1678 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/kenryu42/cc-safety-net/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 37](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=37&color=737b86&logo=github)](https://github.com/kenryu42/cc-safety-net/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 31](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=31&color=737b86&logo=github)](https://github.com/kenryu42/cc-safety-net/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者如何确认 DSH 中哪些操作真正经过执行前检查？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队希望降低误操作风险时，如何区分事先检查和事后提醒？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

维护者需先确认运行环境满足 Node 22 及以上要求，目标配置实际加载 DSH 补丁。入口将执行信息和启动目录交给工具守卫，拒绝以文字返回。同时订阅执行后事件，在原有结果上附加上下文。后者即使指出覆盖问题也已经晚于执行，不能撤销操作。应保留宿主审批及工作区权限限制。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:135-143](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/package.json#L135-L143)

环境与补丁

```text
  "engines": {
    "node": ">=22"
  },
  "packageManager": "bun@1.4.4",
  "dsh": {
    "bundle": {
      "patch": "./dist/deepseek-harness/cordis.patch.yml"
    }
  },
```

**依据 2 · 源码核查**：[src/entries/deepseek-harness/index.ts:1-6](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/entries/deepseek-harness/index.ts#L1-L6)

绑定守卫

```text
import { registerDeepSeekHarnessGuard } from '@/hosts/deepseek-harness/guard';

export default {
  name: 'cc-safety-net',
  inject: ['tools'],
  apply: registerDeepSeekHarnessGuard,
```

**依据 3 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:49-69](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/hosts/deepseek-harness/guard.ts#L49-L69)

拒绝格式及事件顺序

<details>
<summary>查看原文（21行）</summary>

```text
const DEEPSEEK_HARNESS_HOST: PluginToolCallHost<unknown, string, string | undefined> = {
  agent: 'deepseek-harness',
  debugLabel: 'deepseek-harness tool guard',
  extract: (execution, launchCwd, paths) => getDeepSeekHarnessToolCall(execution, launchCwd, paths),
  getSessionId: (execution) =>
    (execution as DeepSeekHarnessToolExecution | null)?.agent?.session.header.id,
  allow: undefined,
  block: (denial) => formatDenial(denial),
  includeEvidenceOnError: (toolCall) => toolCall.route.kind === 'command',
};

export function registerDeepSeekHarnessGuard(ctx: DeepSeekHarnessContext): void {
  const handle = createDeepSeekHarnessGuardHandler();
  ctx.tools.guard((execution) => handle(execution, process.cwd()));
  const noticed = new Set<string>();
  ctx.on('tools/post-execute', async (execution, _result, next) => {
    const decision = await next();
    const notice = noticeUndeclaredCommandTool(execution, noticed);
    if (!notice) return decision;
    return { ...decision, additionalContexts: [notice, ...(decision.additionalContexts ?? [])] };
  });
```

</details>

**依据 4 · 源码核查**：[dist/deepseek-harness/cordis.patch.yml:1-3](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/dist/deepseek-harness/cordis.patch.yml#L1-L3)

相对路径挂载守卫

```text
- insert:
    - id: cc-safety-net
      name: ./index.js
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 拒绝记录能说明什么？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

守卫先取会话目录并核实工作根，无法识别的工作区有独立处理。规则管线结合已声明的工具和语义信息分析请求，命中敏感资料保护时生成拒绝、规则编号与证据。异常路径另有审计和失败策略，不能从一次正常拒绝推断分析故障时的行为。拒绝证据可能带原始命令和目标，应限制记录访问并在分享前脱敏。处理 Git 操作数时会单独检查目标是否也出现在重定向集合中，按上下文归属区分路径。需在自有模拟目录校验审计所指对象，尚未核实不同命令组合的覆盖率。

#### 证据与依据

**依据 1 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:125-145](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/hosts/deepseek-harness/guard.ts#L125-L145)

会话根处理

<details>
<summary>查看原文（21行）</summary>

```text
function getDeepSeekHarnessToolCall(
  execution: unknown,
  launchCwd: string,
  paths: PathResolver,
): MalformedToolCall | ToolInvocation {
  if (!execution || typeof execution !== 'object') {
    return failedClosedToolCall(null, { hookFailure: 'unreadable hook input' });
  }
  const toolCall = execution as DeepSeekHarnessToolExecution;
  const sessionCwd = toolCall.agent?.session.header.cwd ?? launchCwd;
  const workspace = firstTrustedRoot([sessionCwd], paths);
  const toolName = toolCall.name;
  if (typeof toolName !== 'string' || toolName.trim() === '') {
    return malformedToolCall(workspace ?? null);
  }
  if (!workspace) {
    return refusedCwdToolCall(
      { directory: 'session', problem: 'unusable', cwd: sessionCwd },
      { toolName },
    );
  }
```

</details>

**依据 2 · 源码核查**：[src/gate/pipeline.ts:138-156](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/gate/pipeline.ts#L138-L156)

声明与语义事实

<details>
<summary>查看原文（19行）</summary>

```text
  const promotion =
    declaration && inputCommand
      ? promoteDeclaredCommandTool(
          hostInvocation,
          inputCommand,
          declaration.cwd,
          options.environment.paths,
        )
      : hostInvocation;
  if ('decision' in promotion) return promotion;
  const invocation = promotion;
  const promoted = invocation === hostInvocation ? {} : { promotedInvocation: invocation };
  const command = isCommandInvocation(invocation) ? invocation.command : inputCommand;

  const facts = callDependency('policy-protection', command, () => createSemanticFacts(invocation));
  const inputCandidate = getCommandSyntaxFact(facts, 'input-candidate');
  const declaredCommand = getCommandSyntaxFact(facts, 'declared-command');
  if (
    isCommandInvocation(invocation) &&
```

</details>

**依据 3 · 源码核查**：[src/gate/pipeline.ts:284-298](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/gate/pipeline.ts#L284-L298)

规则编号和拒绝证据

<details>
<summary>查看原文（15行）</summary>

```text
  if (secretTarget) {
    const displayCommand = command ?? secretTarget.target;
    const message = policy.ruleMessages?.[secretTarget.ruleId];
    return {
      stage: 'secret-protection',
      ...reported,
      decision: {
        kind: 'deny',
        reason: message?.reason ?? REASON_SECRET_PROTECTION,
        intent: message?.intent ?? SECRET_PROTECTION_INTENT,
        ruleId: secretTarget.ruleId,
        evidence: { command: displayCommand, segment: secretTarget.target },
      },
    };
  }
```

</details>

**依据 4 · 源码核查**：[src/hosts/hook/plugin-adapter.ts:76-100](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/hosts/hook/plugin-adapter.ts#L76-L100)

异常决策及审计

<details>
<summary>查看原文（25行）</summary>

```text
    const environment = createProcessEnvironment();
    const failOpen = !blocksOnHookFailure(environment.env);
    try {
      return handlePluginToolCall(event, ctx, host, options, environment, failOpen);
    } catch (error) {
      console.error('CC Safety Net error:', error);
      const denial = createFailedClosedDenial({ hookFailure: 'an unexpected error' });
      writeIntegrationDenialAudit(environment, denial, () => host.getSessionId(event, ctx), {
        agent: host.agent,
        decision: failOpen ? 'allow' : 'deny',
      });
      return answerDenial(host, failOpen, denial);
    }
  };
}

function answerDenial<Result>(
  host: Pick<PluginToolCallHost<never, never, Result>, 'allow' | 'block'>,
  failOpen: boolean,
  denial: IntegrationDenial,
): Result {
  if (!failOpen || !denial.hookFailure) return host.block(denial);
  console.error(formatHookFailureNotice(denial.hookFailure));
  return host.allow;
}
```

</details>

**依据 5 · 源码核查**：[src/hosts/hook/plugin-adapter.ts:126-152](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/hosts/hook/plugin-adapter.ts#L126-L152)

正常判定与分析异常

<details>
<summary>查看原文（27行）</summary>

```text
  try {
    const evaluation = evaluateRuntimeGuard(environment, toolCall, {
      guard: {
        auditAllowed: shouldRecordAllowedCommands(environment.env),
        policyOptions: options.policyOptions,
        dependencies: options.guardDependencies,
      },
      audit: { agent: host.agent, getSessionId, failOpen },
    });
    const denial = projectGuardDenial(evaluation, { includeEvidence: true });
    return denial ? host.block(denial) : host.allow;
  } catch (error) {
    if (!(error instanceof GuardEvaluationError)) throw error;
    if (envTruthy(ENV_FLAGS.debug, environment.env)) {
      console.error(
        `CC Safety Net debug: ${host.debugLabel} analysis failed: ${formatIntegrationError(error.cause)}`,
      );
    }
    const denial = projectGuardDenial(error.evaluation, {
      includeEvidence: host.includeEvidenceOnError(toolCall),
    });
    if (!denial) return host.allow;
    return answerDenial(
      host,
      failOpen,
      isAnalysisCrash(error) ? { ...denial, hookFailure: 'an unexpected error' } : denial,
    );
```

</details>

**依据 6 · 源码核查**：[src/gate/secret/secret-protection.ts:951-958](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/gate/secret/secret-protection.ts#L951-L958)

Git 候选路径的归属判断

```text
  if (command === 'git') {
    return [
      ...preludeTargets,
      ...extractGitOperandPathTargets(post, cwd, environment, budget).map((candidate) =>
        redirectionTargets.has(candidate.target) ? here(candidate.target) : candidate,
      ),
    ];
  }
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 已有审批流程还需哪些维护？

**研究主题**：采用判断、贡献与相对优势、效果与总成本、新假设与验证

#### 完整回答

前置规则能把部分判断交给机器，但维护者要核对实际启用的配置、工具声明和错误策略。执行后提醒按会话与工具名去重，沉默不能证明全覆盖。桌面端变更还要安排退出时间。可在隔离样例中比对人工维护的工具清单和仅含工具名、检查阶段的统计，观察是否缩短核查时间，若漏记增加则继续人工核验。

#### 证据与依据

**依据 1 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:72-97](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/hosts/deepseek-harness/guard.ts#L72-L97)

按会话和工具去重

<details>
<summary>查看原文（26行）</summary>

```text
function noticeUndeclaredCommandTool(execution: unknown, noticed: Set<string>) {
  try {
    const toolCall = execution as DeepSeekHarnessToolExecution | null;
    const header = toolCall?.agent?.session.header;
    const toolName = toolCall?.name;
    const input = toolCall?.arguments;
    const command = (input as { command?: unknown } | null | undefined)?.command;
    if (
      !header ||
      typeof toolName !== 'string' ||
      DEEPSEEK_HARNESS_COMMAND_TOOLS.has(toolName) ||
      getNonCommandToolInputKind(toolName) !== 'unknown' ||
      typeof command !== 'string' ||
      command.trim() === ''
    ) {
      return undefined;
    }
    const key = JSON.stringify([header.id, toolName]);
    if (noticed.has(key)) return undefined;
    const environment = createProcessEnvironment();
    const declared = loadPolicySnapshot(environment, {
      cwd: header.cwd ?? process.cwd(),
    }).policy.commandTools.some((tool) => tool.name === toolName);
    if (declared) return undefined;
    noticed.add(key);
    const profilesDir = getDeepSeekHarnessProfilesDir(environment);
```

</details>

**依据 2 · 源码核查**：[src/hosts/deepseek-harness/install.ts:21-29](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/hosts/deepseek-harness/install.ts#L21-L29)

桌面配置变更条件

```text
const DESKTOP_APP_NAME = 'DeepSeek Harness';
const DESKTOP_USER_DATA = ['@deepseek-ai', 'dsh-desktop'] as const;
const DESKTOP_RUNNING =
  'Quit DeepSeek Harness Desktop, then run this command again: Desktop plugins can only change while it is closed.';
const desktopNotFound = (verb: 'add' | 'remove') =>
  `DeepSeek Harness Desktop is not in its default location, so ${verb} ${PACKAGE_NAME} from its Plugins page.`;

const hasProfile = (environment: Environment, name: 'desktop' | 'web') =>
  existsSync(join(getDeepSeekHarnessProfilesDir(environment), name, 'package.json'));
```

**依据 3 · 源码核查**：[src/hosts/hook/plugin-adapter.ts:126-136](https://github.com/kenryu42/cc-safety-net/blob/01dd651930caf03774678164d8bb635c916a5433/src/hosts/hook/plugin-adapter.ts#L126-L136)

执行判断与审计配置

<details>
<summary>查看原文（11行）</summary>

```text
  try {
    const evaluation = evaluateRuntimeGuard(environment, toolCall, {
      guard: {
        auditAllowed: shouldRecordAllowedCommands(environment.env),
        policyOptions: options.policyOptions,
        dependencies: options.guardDependencies,
      },
      audit: { agent: host.agent, getSessionId, failOpen },
    });
    const denial = projectGuardDenial(evaluation, { includeEvidence: true });
    return denial ? host.block(denial) : host.allow;
```

</details>

#### 缺口

- 未实测宿主加载和提醒覆盖
  **影响**：不能替代已有权限控制
  **进一步探讨**：仅以无敏感内容的模拟记录逐项核对

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
