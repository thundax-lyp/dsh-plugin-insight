# CC Safety Net

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[26c78b4](https://github.com/kenryu42/cc-safety-net/tree/26c78b465e85d5f50f4702d3209c66c6761ec519)

<!-- BEGIN META -->
[![GitHub ★ 2,132](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C132&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenryu42/cc-safety-net) [![npm 30d 194,634](https://img.shields.io/static/v1?label=npm+30d&message=194%2C634&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net)
<!-- END META -->

> **功能**：为 DSH 等编码工具检查待执行命令和敏感路径访问，并提供规则拒绝与审计信息。

> **亮点**：[Q01](#research-q01) 将可重复的本地策略放到 DSH 执行之前。[Q02](#research-q02) 把可解释的参数规则和配置降级状态交给维护者检查。

> **主要限制**：[Q03](#research-q03) 后置提示只能发现部分未声明调用，无法撤销执行。真实工具列表和执行环境超出静态源码能证明的覆盖范围。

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
  - [Q01 · 真正的 DSH 工具调用如何在执行前得到规则决定？](#detail-section-11)
  - [Q02 · 新版策略变化会怎样改变判断和排障？](#detail-section-12)
  - [Q03 · 哪些工具仍可能落在完整的命令治理之外？](#detail-section-13)
  - [Q04 · 怎样试用才能分辨治理增量、误拦与配置维护成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护 DSH 工作区的人需要重复核对工具操作是否符合规则。合格结果是在可解释的规则下让拒绝动作不进入实际工具执行，并维持允许动作的原生审批。

基线是宿主默认审批与用户逐次检查目录和命令。这里增加执行前规则、拒绝依据与审计。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 守卫 | 执行前应用策略 | 依赖可识别工具和实际工作目录 |
| 执行后提示 | 发现部分未声明工具 | 不能撤销已完成调用 |
| 降级诊断 | 排查配置与规则来源 | 要核查有效规则而非只看仍能运行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH tools 接口与 Node >=22 | 必需 | 辨认调用并应用守卫 | 无法确认加载 |
| 正确目录与声明 | 自定义工具所需 | 解析工作区策略 | 部分工具只有后置提醒 |
| 合法策略来源 | 配置规则所需 | 扩展内建规则 | 有诊断或回退，须核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户保存原审批并核对工具声明 | 工作目录和宿主版本明确 |
| 测量 | 用户调用只记次数的模拟工具 | 预期拒绝未进入工具 |
| 回查 | 用户核对诊断和活动来源 | 不符时回退原审批 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主和策略资源 | 盘点工具与规则 | 环境配置耗时未知 |
| 持续使用 | 解析与审计存储 | 观察误拦、更新规则 | 运行耗时未知 |
| 失败恢复 | 排障和重复验证 | 定位降级规则及目录 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 执行约束 | 有前置评估与拒绝投影 | 真实宿主拦截率 |
| 可维护性 | 可报告降级和活动来源 | 团队排障节时 |
| 工具覆盖 | 内建、声明和后置路径有区分 | 真实 profile 的完整覆盖 |

> **思考**：[Q03](#research-q03) 后置提示只能发现部分未声明调用，无法撤销执行。真实工具列表和执行环境超出静态源码能证明的覆盖范围。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将可重复的本地策略放到 DSH 执行之前。[Q02](#research-q02) 把可解释的参数规则和配置降级状态交给维护者检查。

守卫负责宿主适配，共享规则负责策略判断。降级诊断显式列出退出的来源，便于排障。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 后置提示只能发现部分未声明调用，无法撤销执行。真实工具列表和执行环境超出静态源码能证明的覆盖范围。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在保留原审批的临时 profile 中验证良性假工具。若执行计数、目录或回退与规则决定不符，停止扩大使用。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持预执行注入、回退和通知链。真实宿主拦截、整体漏报及成本仍待测。

- 已检查：作者 README、包清单、源码路径 package.json、dist/deepseek-harness/cordis.patch.yml、dist/deepseek-harness/index.js、src/entries/deepseek-harness/index.ts、src/hosts/deepseek-harness/guard.ts、src/hosts/hook/plugin-adapter.ts、src/core/policy/rulebook.ts、src/core/policy/scope-policy.ts、src/core/rules/custom.ts、src/gate/secret/secret-protection.ts、src/gate/pipeline.ts、src/core/policy/store.ts、src/core/policy/snapshot.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：读取根清单、固定 DSH 入口、守卫和相关共享策略；不对其他宿主和全部规则环境作结论。
- 下一步：对比两次固定提交和 DSH 源码路径。未安装插件、运行规则测试或触发实际工具。

**分析版本**

- **仓库**：[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)
- **版本号**：2.9.0（[固定提交 26c78b4](https://github.com/kenryu42/cc-safety-net/tree/26c78b465e85d5f50f4702d3209c66c6761ec519)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照使用活动来源诊断与声明清点的试用流程，检验能否更早发现盲区并减少排查工时。

对比两次固定提交和 DSH 源码路径。未安装插件、运行规则测试或触发实际工具。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 65 | 3834 | — | — | 38575 |
| .ts | source | 308 | 59323 | 54423 | 188 | — |
| .ts | test | 265 | 68888 | 63993 | 1102 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/kenryu42/cc-safety-net/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 工作区能否在保留宿主审批的情况下添加执行前守卫，并核查新版规则匹配、配置降级和第三方工具漏覆盖。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 真正的 DSH 工具调用如何在执行前得到规则决定？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护 DSH 开发工作区的人可以保留宿主审批，同时用根包的 bundle 挂载一个工具守卫。挂载入口注入 tools，前置 guard 把当前会话和工具执行资料交给通用策略适配器。适配器把异常和畸形事件投影为拒绝，正常调用进入评估与审计。内建 shell 路径区分会话目录与执行目录，不可用目录会拒绝。比逐次人工审批，增量是把可重复检查和拒绝依据接在执行前。合格结果是本应拒绝的模拟动作没有进入实际执行，允许动作沿原生审批继续。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:132-140](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/package.json#L132-L140)

根包的 Node 要求和 DSH bundle。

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

**依据 2 · 源码核查**：[dist/deepseek-harness/cordis.patch.yml:1-3](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/dist/deepseek-harness/cordis.patch.yml#L1-L3)

挂载同目录入口。

```text
- insert:
    - id: cc-safety-net
      name: ./index.js
```

**依据 3 · 源码核查**：[dist/deepseek-harness/index.js:1-1](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/dist/deepseek-harness/index.js#L1-L1)

构建产物注入 tools。

```text
import"../chunks/index-7378s4m6.js";import{It}from"../chunks/index-9vgbp2kf.js";import"../chunks/index-f2jdb2d4.js";import"../chunks/index-vsbzj5mk.js";var t={name:"cc-safety-net",inject:["tools"],apply:It};export{t as default};
```

**依据 4 · 源码核查**：[src/entries/deepseek-harness/index.ts:1-7](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/entries/deepseek-harness/index.ts#L1-L7)

源码入口绑定守卫。

```text
import { registerDeepSeekHarnessGuard } from '@/hosts/deepseek-harness/guard';

export default {
  name: 'cc-safety-net',
  inject: ['tools'],
  apply: registerDeepSeekHarnessGuard,
};
```

**依据 5 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:125-185](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/hosts/deepseek-harness/guard.ts#L125-L185)

会话与执行目录分别解析。

<details>
<summary>查看原文（61行）</summary>

```text
function getDeepSeekHarnessToolCall(
  execution: unknown,
  launchCwd: string,
  paths: PathResolver,
): MalformedToolCall | ToolInvocation {
  if (!execution || typeof execution !== 'object') return failedClosedToolCall(null);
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

  const input = toolCall.arguments;
  const shell = DEEPSEEK_HARNESS_COMMAND_TOOLS.get(toolName);
  if (!shell) {
    return createToolInvocation(
      toolName,
      input,
      { kind: getNonCommandToolInputKind(toolName) },
      { configCwd: workspace, executionCwd: workspace },
      null,
    );
  }

  if (!input || typeof input !== 'object' || Array.isArray(input)) {
    return malformedToolCall(workspace, { toolName });
  }
  const shellInput = input as Record<string, unknown>;
  const command = shellInput.command;
  if (typeof command !== 'string' || command.trim() === '') {
    return malformedToolCall(workspace, { toolName });
  }

  const workdir = shellInput.workdir;
  if (workdir !== undefined && (typeof workdir !== 'string' || workdir.trim() === '')) {
    return malformedToolCall(workspace, { command, toolName });
  }
  const executionCwd =
    workdir === undefined ? workspace : firstTrustedRoot([resolve(workspace, workdir)], paths);
  if (!executionCwd) {
    return refusedCwdToolCall(
      { directory: 'requested', problem: 'unusable', cwd: workdir as string },
      { command, toolName },
    );
  }

  return createToolInvocation(
    toolName,
    input,
    { kind: 'command', shell },
    { configCwd: workspace, executionCwd },
    command,
  );
```

</details>

**依据 6 · 源码核查**：[src/hosts/hook/plugin-adapter.ts:65-126](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/hosts/hook/plugin-adapter.ts#L65-L126)

异常闭合、审计和拒绝投影。

<details>
<summary>查看原文（62行）</summary>

```text
export function createPluginToolCallHandler<Event, Context, Result>(
  host: PluginToolCallHost<Event, Context, Result>,
  options: PluginHandlerOptions = {},
): (event: Event, ctx: Context) => Result {
  return (event, ctx) => {
    try {
      return handlePluginToolCall(event, ctx, host, options);
    } catch (error) {
      console.error('CC Safety Net error:', error);
      return host.block(createFailedClosedDenial());
    }
  };
}

function handlePluginToolCall<Event, Context, Result>(
  event: Event,
  ctx: Context,
  host: PluginToolCallHost<Event, Context, Result>,
  options: PluginHandlerOptions,
): Result {
  const environment = createProcessEnvironment();
  if (host.cancelled?.(ctx)) return host.block(createFailedClosedDenial());

  const toolCall = host.extract(event, ctx, environment.paths);
  if (!toolCall) return host.allow;

  const getSessionId = () => host.getSessionId(event, ctx);
  if ('malformed' in toolCall) {
    writeIntegrationDenialAudit(environment, toolCall.denial, getSessionId, {
      agent: host.agent,
      toolName: toolCall.denial.toolName,
      cwd: toolCall.cwd,
    });
    return host.block(toolCall.denial);
  }

  const project = (
    evaluation: Parameters<typeof projectGuardDenial>[0],
    includeEvidence: boolean,
  ) => {
    const denial = projectGuardDenial(evaluation, { includeEvidence });
    return denial ? host.block(denial) : host.allow;
  };

  try {
    const evaluation = evaluateRuntimeGuard(environment, toolCall, {
      guard: {
        auditAllowed: shouldRecordAllowedCommands(environment.env),
        policyOptions: options.policyOptions,
        dependencies: options.guardDependencies,
      },
      audit: { agent: host.agent, getSessionId },
    });
    return project(evaluation, true);
  } catch (error) {
    if (!(error instanceof GuardEvaluationError)) throw error;
    if (envTruthy(ENV_FLAGS.debug, environment.env)) {
      console.error(
        `CC Safety Net debug: ${host.debugLabel} analysis failed: ${formatIntegrationError(error.cause)}`,
      );
    }
    return project(error.evaluation, host.includeEvidenceOnError(toolCall));
```

</details>

#### 缺口

- 真实宿主 guard 回执与执行次数未测
  **影响**：无法声称实际进程已被拦截
  **进一步探讨**：使用只增计数的假工具，经符合版本的宿主调用并查看原生执行计数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版策略变化会怎样改变判断和排障？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

V2 规则簿可按命令声明哪些选项带参数值，校验器限制版本、结构、命令归属和选项前缀，载入后把声明传给自定义规则匹配。这样可以减少固有语法假定导致的参数错位。命中敏感目标时新版默认意图为 hard_stop，可由用户规则消息覆盖；意图表达提供给调用侧，不能证明模型会遵守。配置读取遇到可解析但局部无效的值时保留可用部分，空或坏 JSON 则应用默认值并出诊断。策略仍在运转不表示所有自定义规则有效，运维应同时检查活动来源和降级消息。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/policy/rulebook.ts:254-276](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/core/policy/rulebook.ts#L254-L276)

V2 按命令校验带值选项。

<details>
<summary>查看原文（23行）</summary>

```text
function optionsWithValuesIssues(rulebook: Record<string, unknown>, v2: boolean): Issue[] {
  const declared = rulebook.options_with_values;
  if (declared === undefined) return [];
  if (!v2) return [typed(['options_with_values'], 'not supported in rulebook_version 1')];
  if (!isRecord(declared)) {
    return [typed(['options_with_values'], 'must be an object of command names to option lists')];
  }
  const ruleCommands = new Set(
    (Array.isArray(rulebook.rules) ? rulebook.rules : []).flatMap((rule) =>
      isRecord(rule) && typeof rule.command === 'string' ? [rule.command] : [],
    ),
  );
  return Object.entries(declared).flatMap(([command, options]) => [
    ...(ruleCommands.has(command)
      ? []
      : [custom(['options_with_values', command], 'is not the command of any rule')]),
    ...tokenArrayIssues(options, ['options_with_values', command], TOKEN_LIST_ERROR, true),
    ...(Array.isArray(options) ? options : []).flatMap((option, index) =>
      typeof option === 'string' && option !== '' && !option.startsWith('-')
        ? [custom(['options_with_values', command, index], 'must start with "-"')]
        : [],
    ),
  ]);
```

</details>

**依据 2 · 源码核查**：[src/core/policy/scope-policy.ts:228-244](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/core/policy/scope-policy.ts#L228-L244)

载入规则时绑定按命令的选项声明。

<details>
<summary>查看原文（17行）</summary>

```text
function toPolicyRules(rulebook: Rulebook): CustomRule[] {
  if (rulebook.rulebook_version === 2) {
    return rulebook.rules.map((rule) => ({
      name: `${rulebook.name}/${rule.name}`,
      command: rule.command,
      block_args: [],
      match: rule.match,
      options_with_values: declaredOptionsWithValues(rulebook, rule.command),
      reason: rule.reason,
      intent: rule.intent,
    }));
  }
  return rulebook.rules.map((rule) => ({
    ...rule,
    name: `${rulebook.name}/${rule.name}`,
    match: undefined,
  }));
```

</details>

**依据 3 · 源码核查**：[src/core/rules/custom.ts:48-77](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/core/rules/custom.ts#L48-L77)

规则匹配将内建与声明的带值选项合并。

<details>
<summary>查看原文（30行）</summary>

```text

function matchesCustomRuleMatch(
  command: string,
  tokens: readonly string[],
  match: CustomRuleMatch,
  declaredOptionsWithValues: readonly string[] | undefined,
): boolean {
  const args = tokens.slice(1);
  if (match.exclude_args?.some((arg) => args.includes(arg))) {
    return false;
  }
  if (match.any_args && !match.any_args.some((arg) => args.includes(arg))) {
    return false;
  }
  return matchesCommandPath(
    args,
    match.command_path,
    declaredOptionsWithValues
      ? new Set([...getMatchGlobalOptionsWithValues(command), ...declaredOptionsWithValues])
      : getMatchGlobalOptionsWithValues(command),
  );
}

function matchesCommandPath(
  args: readonly string[],
  commandPath: readonly string[],
  optionsWithValues: ReadonlySet<string>,
): boolean {
  let pathIndex = 0;
  let skipNext = false;
```

</details>

**依据 4 · 源码核查**：[src/gate/secret/secret-protection.ts:48-49](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/gate/secret/secret-protection.ts#L48-L49)

敏感路径拒绝的默认意图。

```text
export const REASON_SECRET_PROTECTION = 'Access to a sensitive path is not allowed.';
export const SECRET_PROTECTION_INTENT = 'hard_stop';
```

**依据 5 · 源码核查**：[src/gate/pipeline.ts:268-285](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/gate/pipeline.ts#L268-L285)

命中时输出拒绝、意图及定位。

<details>
<summary>查看原文（18行）</summary>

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

  if (!isCommandInvocation(invocation)) {
    return { stage: 'non-command', ...reported, decision: { kind: 'allow' } };
```

</details>

**依据 6 · 源码核查**：[src/core/policy/store.ts:650-680](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/core/policy/store.ts#L650-L680)

解析、局部保留及默认回退。

<details>
<summary>查看原文（31行）</summary>

```text
  if (!existsSync(path)) return { exists: false, policy: createDefaultGuiPolicy(), errors: [] };

  try {
    const content = readFileSync(path, 'utf-8');
    if (!content.trim()) {
      return {
        exists: true,
        policy: createDefaultGuiPolicy(),
        errors: [`${path}: Config file is empty`],
        fallback: 'defaults',
      };
    }
    const parsed = JSON.parse(content) as unknown;
    const salvaged = validateUserPolicy(parsed, home);
    if (salvaged.issues.length === 0) {
      return { exists: true, parsed, policy: salvaged.policy, errors: [] };
    }
    return {
      exists: true,
      parsed,
      policy: salvaged.policy,
      errors: salvaged.issues.map((issue) => `${path}: ${renderSalvageIssue(issue)}`),
      fallback: isRecord(parsed) ? 'salvaged' : 'defaults',
    };
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error);
    return {
      exists: true,
      policy: createDefaultGuiPolicy(),
      errors: [`${path}: ${error instanceof SyntaxError ? 'Invalid JSON' : message}`],
      fallback: 'defaults',
```

</details>

**依据 7 · 源码核查**：[src/core/policy/snapshot.ts:88-110](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/core/policy/snapshot.ts#L88-L110)

被丢弃来源和回退诊断。

<details>
<summary>查看原文（23行）</summary>

```text
  const policyWarning = getPolicyFallbackWarning(userPolicy);
  if (rules.errors.length === 0 && rules.warnings.length === 0 && !policyWarning) return undefined;
  return {
    diagnostics: [...rules.errors, ...rules.warnings, ...userPolicy.errors],
    reason: combineInvalidReasons(
      rules.errors.length > 0 ? withDroppedSourceAdvice(rules.errors) : undefined,
      rules.warnings.length > 0 ? withTerminalPeriod(rules.warnings.join('; ')) : undefined,
      policyWarning,
    ),
  };
}

function withDroppedSourceAdvice(errors: string[]): string {
  return `${withTerminalPeriod(errors.join('; '))} Those rule sources are not active; every other rule and all built-in protections still apply`;
}

function getPolicyFallbackWarning(userPolicy: ReturnType<typeof loadPolicyConfig>) {
  if (userPolicy.errors.length === 0) return undefined;
  const fallback =
    userPolicy.fallback === 'salvaged'
      ? 'the salvaged policy with protective defaults'
      : 'built-in protective defaults';
  return `invalid policy config: ${userPolicy.errors.join('; ')}. Enforcing ${fallback}; the invalid values are not active. Fix the policy file manually`;
```

</details>

#### 缺口

- 未测复杂指令上的误拦分布
  **影响**：影响启用新增规则簿的维护成本
  **进一步探讨**：以良性参数夹具对照两版规则匹配和有效来源清单

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些工具仍可能落在完整的命令治理之外？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

前置守卫有明确的内建命令工具名单，其他工具按其注册的输入种类或配置进入对应分支。对于未声明、带有命令形状的第三方调用，后置监听器先等待原执行结果，再按会话和工具给出一次提示。提示不能撤回已完成的调用，并且提示分支还有参数形状和会话条件。远端工具若实际工作目录与会话目录不一致，本地目录只能提供有限上下文。运维应检查声明映射、工作区和宿主原生审批，并把未知执行路径留在外部权限边界内。

#### 证据与依据

**依据 1 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:44-69](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/hosts/deepseek-harness/guard.ts#L44-L69)

命令工具名单与后置等待顺序。

<details>
<summary>查看原文（26行）</summary>

```text
export const DEEPSEEK_HARNESS_COMMAND_TOOLS = new Map<string, CommandToolKind>([
  ['bash', 'posix'],
  ['pwsh', 'powershell'],
]);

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

**依据 2 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:72-97](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/hosts/deepseek-harness/guard.ts#L72-L97)

不识别的工具触发条件、配置和去重。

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

**依据 3 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:145-184](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/hosts/deepseek-harness/guard.ts#L145-L184)

按工具输入类型与目录塑形执行资料。

<details>
<summary>查看原文（40行）</summary>

```text
  const input = toolCall.arguments;
  const shell = DEEPSEEK_HARNESS_COMMAND_TOOLS.get(toolName);
  if (!shell) {
    return createToolInvocation(
      toolName,
      input,
      { kind: getNonCommandToolInputKind(toolName) },
      { configCwd: workspace, executionCwd: workspace },
      null,
    );
  }

  if (!input || typeof input !== 'object' || Array.isArray(input)) {
    return malformedToolCall(workspace, { toolName });
  }
  const shellInput = input as Record<string, unknown>;
  const command = shellInput.command;
  if (typeof command !== 'string' || command.trim() === '') {
    return malformedToolCall(workspace, { toolName });
  }

  const workdir = shellInput.workdir;
  if (workdir !== undefined && (typeof workdir !== 'string' || workdir.trim() === '')) {
    return malformedToolCall(workspace, { command, toolName });
  }
  const executionCwd =
    workdir === undefined ? workspace : firstTrustedRoot([resolve(workspace, workdir)], paths);
  if (!executionCwd) {
    return refusedCwdToolCall(
      { directory: 'requested', problem: 'unusable', cwd: workdir as string },
      { command, toolName },
    );
  }

  return createToolInvocation(
    toolName,
    input,
    { kind: 'command', shell },
    { configCwd: workspace, executionCwd },
    command,
```

</details>

**依据 4 · 源码核查**：[src/gate/pipeline.ts:268-285](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/gate/pipeline.ts#L268-L285)

敏感目标与其他非命令调用分支有差异。

<details>
<summary>查看原文（18行）</summary>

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

  if (!isCommandInvocation(invocation)) {
    return { stage: 'non-command', ...reported, decision: { kind: 'allow' } };
```

</details>

#### 缺口

- 真实团队安装的全部工具与执行地点未核实
  **影响**：不能从内建保护推出全工作区覆盖
  **进一步探讨**：在目标 profile 列出插件工具、负责人、目录与权限，用良性假工具核对是否进入预执行守卫

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用才能分辨治理增量、误拦与配置维护成本？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

选择临时 profile 加入只记次数的模拟工具，通过规则、错误配置、未声明和正确声明四种情形比对原生宿主和加守卫的实际执行次数。可验证假设是加入显示活动规则来源的诊断与前置覆盖核对后，用户更早发现策略缺失，并能降低盲目依赖。只比较模拟工作流，用正例、反例和默认回退记录误拦率、修复人工和附加延迟。若应拒的模拟动作仍进入执行、工作目录对不上或误拦无法定位，退回宿主默认审批。

#### 证据与依据

**依据 1 · 源码核查**：[src/hosts/hook/plugin-adapter.ts:91-118](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/hosts/hook/plugin-adapter.ts#L91-L118)

可对照拒绝、审计与正常评估位置。

<details>
<summary>查看原文（28行）</summary>

```text
  const getSessionId = () => host.getSessionId(event, ctx);
  if ('malformed' in toolCall) {
    writeIntegrationDenialAudit(environment, toolCall.denial, getSessionId, {
      agent: host.agent,
      toolName: toolCall.denial.toolName,
      cwd: toolCall.cwd,
    });
    return host.block(toolCall.denial);
  }

  const project = (
    evaluation: Parameters<typeof projectGuardDenial>[0],
    includeEvidence: boolean,
  ) => {
    const denial = projectGuardDenial(evaluation, { includeEvidence });
    return denial ? host.block(denial) : host.allow;
  };

  try {
    const evaluation = evaluateRuntimeGuard(environment, toolCall, {
      guard: {
        auditAllowed: shouldRecordAllowedCommands(environment.env),
        policyOptions: options.policyOptions,
        dependencies: options.guardDependencies,
      },
      audit: { agent: host.agent, getSessionId },
    });
    return project(evaluation, true);
```

</details>

**依据 2 · 源码核查**：[src/core/policy/snapshot.ts:88-110](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/core/policy/snapshot.ts#L88-L110)

回退与无效来源的可核对诊断。

<details>
<summary>查看原文（23行）</summary>

```text
  const policyWarning = getPolicyFallbackWarning(userPolicy);
  if (rules.errors.length === 0 && rules.warnings.length === 0 && !policyWarning) return undefined;
  return {
    diagnostics: [...rules.errors, ...rules.warnings, ...userPolicy.errors],
    reason: combineInvalidReasons(
      rules.errors.length > 0 ? withDroppedSourceAdvice(rules.errors) : undefined,
      rules.warnings.length > 0 ? withTerminalPeriod(rules.warnings.join('; ')) : undefined,
      policyWarning,
    ),
  };
}

function withDroppedSourceAdvice(errors: string[]): string {
  return `${withTerminalPeriod(errors.join('; '))} Those rule sources are not active; every other rule and all built-in protections still apply`;
}

function getPolicyFallbackWarning(userPolicy: ReturnType<typeof loadPolicyConfig>) {
  if (userPolicy.errors.length === 0) return undefined;
  const fallback =
    userPolicy.fallback === 'salvaged'
      ? 'the salvaged policy with protective defaults'
      : 'built-in protective defaults';
  return `invalid policy config: ${userPolicy.errors.join('; ')}. Enforcing ${fallback}; the invalid values are not active. Fix the policy file manually`;
```

</details>

**依据 3 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:60-69](https://github.com/kenryu42/cc-safety-net/blob/26c78b465e85d5f50f4702d3209c66c6761ec519/src/hosts/deepseek-harness/guard.ts#L60-L69)

模拟记录可区分 guard 与后置提醒。

<details>
<summary>查看原文（10行）</summary>

```text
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

#### 缺口

- 尚无误拦率、延迟及部署维护实测
  **影响**：推广成本不能量化
  **进一步探讨**：取得授权后在无敏感文件的等条件环境重复测量

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
