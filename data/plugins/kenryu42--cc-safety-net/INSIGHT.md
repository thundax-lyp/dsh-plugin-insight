# CC Safety Net

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[267e8d0](https://github.com/kenryu42/cc-safety-net/tree/267e8d083eccd0512da3652c6b632bb20b33d2fd)

<!-- BEGIN META -->
[![GitHub ★ 2,185](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C185&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenryu42/cc-safety-net) [![npm 30d 205,484](https://img.shields.io/static/v1?label=npm+30d&message=205%2C484&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/cc-safety-net)
<!-- END META -->

> **功能**：在 DSH 的工具调用前应用本地安全规则，报告拒绝原因、配置降级和部分未声明工具。

> **亮点**：为 DSH 工具入口提供执行前的规则判断，同时报告实际策略降级和事后未覆盖项，便于维护人员定位。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：后置提醒无法逆转已执行操作，启用守卫也不能推定所有工具已受前置规则覆盖。活动来源及原生审批应分别核对。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 这个守卫实际位于工具执行链哪里？](#detail-section-11)
  - [Q02 · 策略来源故障和误报变化会如何影响防护判断？](#detail-section-12)
  - [Q03 · 哪种试用可以发现盲区而不执行危险操作？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护 DSH 工作区的人可以在不动真实文件的测试环境里核对工具规则是否在操作前生效。[Q01](#research-q01)

原生审批同样保留用户判断，系统权限限制实际资源。附加价值是将重复条件作为本地可诊断规则。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 执行前守卫 | 按实际策略判定工具请求 | 需要 DSH tools 和有效工作区 |
| 配置诊断 | 查看降级和保护默认 | 要确认生效的规则来源 |
| 事后覆盖提示 | 发现部分未声明工具 | 不会撤销已经发生的执行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH tools 与 Node 22+ | 是 | 注册前置与后置接线 | 通过既有审批 |
| 明确工作区和策略来源 | 验证必需 | 判读规则覆盖 | 状态未知就暂停扩大 |
| 无副作用的内存 mock | 试用边界 | 检查是否执行 | 保持原流程 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 建临时受控 profile 并保留审批 | 确认规则来源 |
| 核对 | 验证安全模拟工具的计数与审批 | 拒绝样本不进入执行 |
| 退出 | 停用临时组件 | 检查宿主流程恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配置与日志资源未知 | 盘点工具和策略来源 | 实际用时未知 |
| 持续 | 解析与审计成本未知 | 处理误报和规则变化 | 真实负担未量化 |
| 失败恢复 | 重复验证资源未知 | 定位降级后回到原审批 | 不执行危险动作 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 前置规则 | 有工具接线和拒绝投影 | 真实宿主拦截率 |
| 策略可见 | 降级原因和仍有效规则可查 | 覆盖及诊断节时 |
| 恢复 | 能采取独立宿主审批退路 | 安装和卸载未实证 |

> **思考**：后置提醒无法逆转已执行操作，启用守卫也不能推定所有工具已受前置规则覆盖。活动来源及原生审批应分别核对。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：为 DSH 工具入口提供执行前的规则判断，同时报告实际策略降级和事后未覆盖项，便于维护人员定位。[Q01](#research-q01) [Q02](#research-q02)

宿主适配、共享配置与最终判定各有职责；前置拒绝和后置告警分开，降级快照保留可读原因。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

后置提醒无法逆转已执行操作，启用守卫也不能推定所有工具已受前置规则覆盖。活动来源及原生审批应分别核对。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在保留原审批的临时 profile 里用无副作用的模拟工具核对执行计数与策略原因。事实不符时停用临时插件，维持原审批和系统权限。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持守卫和可读诊断，本轮未验证实际工具覆盖、跨宿主执行或分发一致性。

- 已检查：作者 README、包清单、源码路径 dist/deepseek-harness/cordis.patch.yml、src/entries/deepseek-harness/index.ts、src/hosts/deepseek-harness/guard.ts、src/hosts/hook/plugin-adapter.ts、src/core/policy/snapshot.ts、src/gate/secret/secret-protection.ts、tests/gate/secret/secret-protection.test.ts、src/gate/pipeline.ts、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只查固定 DSH 入口、共享策略的防御性行为和诊断。未尝试规避、未测试真实敏感文件或危险命令，未执行插件或其他宿主。
- 下一步：用无副作用的内存 mock 定位前置拒绝、原审批和已配置策略，观察覆盖清单是否减少错误判断。[Q03](#research-q03)

**分析版本**

- **仓库**：[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)
- **版本号**：2.9.1（[固定提交 267e8d0](https://github.com/kenryu42/cc-safety-net/tree/267e8d083eccd0512da3652c6b632bb20b33d2fd)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可将活动规则来源、注册范围和安全的内存计数合成验收结果，测试能否较只读拒绝提示更快发现覆盖盲区。尚未验证。[Q03](#research-q03)

用无副作用的内存 mock 定位前置拒绝、原审批和已配置策略，观察覆盖清单是否减少错误判断。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 65 | 3843 | — | — | 38672 |
| .ts | source | 308 | 59338 | 54438 | 188 | — |
| .ts | test | 265 | 68917 | 64022 | 1102 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/kenryu42/cc-safety-net/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 37](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=37&color=737b86&logo=github)](https://github.com/kenryu42/cc-safety-net/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 30](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=30&color=737b86&logo=github)](https://github.com/kenryu42/cc-safety-net/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者如何在隔离 DSH profile 核对前置守卫、有效规则和未知工具的提示边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 这个守卫实际位于工具执行链哪里？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

管理 DSH 工作区的人希望重复执行一套本地规则，而不必在每次人审时重新辨认同类操作。构建好的 DSH 入口注入 tools，注册前置 guard 把宿主事件交给共享判定器，并把拒绝原因投影回宿主；正常允许路径交还宿主自己处理审批。工作目录由会话与执行工具参数分别提供，不可用时返回拒绝结果。独立的 post-execute 回调只针对需要维护者核对的未声明命令工具给出事后可见提示，无法撤销它已经完成的操作。这些设计能为宿主审批增加稳定的规则检查，部署的原生授权和系统级隔离仍应通过各自的控制核对。

#### 证据与依据

**依据 1 · 源码核查**：[dist/deepseek-harness/cordis.patch.yml:1-3](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/dist/deepseek-harness/cordis.patch.yml#L1-L3)

宿主补丁独立挂载编译的 DSH 模块。

```text
- insert:
    - id: cc-safety-net
      name: ./index.js
```

**依据 2 · 源码核查**：[src/entries/deepseek-harness/index.ts:1-7](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/entries/deepseek-harness/index.ts#L1-L7)

应用 tools 注入并调用适配器。

```text
import { registerDeepSeekHarnessGuard } from '@/hosts/deepseek-harness/guard';

export default {
  name: 'cc-safety-net',
  inject: ['tools'],
  apply: registerDeepSeekHarnessGuard,
};
```

**依据 3 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:49-69](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/hosts/deepseek-harness/guard.ts#L49-L69)

前置与后置接线不同，允许返回宿主。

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

**依据 4 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:129-143](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/hosts/deepseek-harness/guard.ts#L129-L143)

会话目录不可用时进入拒绝。

<details>
<summary>查看原文（15行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[src/hosts/hook/plugin-adapter.ts:85-107](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/hosts/hook/plugin-adapter.ts#L85-L107)

异常输入与有拒绝结论的投影。

<details>
<summary>查看原文（23行）</summary>

```text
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
```

</details>

#### 缺口

- 未在同版本 DSH 运行可计数的合成工具验证前序 guard 阻止。
  **影响**：无法确认项目宿主的注册顺序和执行覆盖。
  **进一步探讨**：只用无副作用的内存 mock 确认允许与拒绝分支的调用计数。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 策略来源故障和误报变化会如何影响防护判断？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

策略快照把可用策略和配置状态分开。某个规则来源损坏时，诊断记录哪些来源退出，仍保留其它生效规则；无有效用户策略时可以采用保护默认。适配器对未预期的顶层异常返回拒绝，与有规则配置但降级的继续执行不是同一语义。当前共享秘密保护对正常代码中的普通标识作更细分类，意图减少把代码词误当成受保护文件的误报；对应测试是源码中的期望，本轮没有执行。共享管线依然在找到受保护目标时生成结构化拒绝，不可因为一个正常标识用例就假定所有保护不受影响。维护者仍需独立清点已支持工具及实际生效规则；后置提示只是复核入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/policy/snapshot.ts:79-110](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/core/policy/snapshot.ts#L79-L110)

配置来源告警和默认策略回退可读。

<details>
<summary>查看原文（32行）</summary>

```text
export function describeConfigState(snapshot: PolicySnapshot): ConfigStateInfo {
  if (snapshot.state === 'ready') return { state: snapshot.state };
  return { state: snapshot.state, reason: snapshot.reason };
}

function getSnapshotFailure(
  rules: LoadedRulesPolicy,
  userPolicy: ReturnType<typeof loadPolicyConfig>,
) {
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

**依据 2 · 源码核查**：[src/core/policy/snapshot.ts:119-142](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/core/policy/snapshot.ts#L119-L142)

降级状态与有效策略一并冻结。

<details>
<summary>查看原文（24行）</summary>

```text
export function createPolicySnapshot(
  policy: EffectivePolicy,
  failure?: { readonly diagnostics: readonly string[]; readonly reason: string },
  ruleMetadata: Readonly<Record<string, CustomRuleMetadata>> = Object.freeze({}),
  policyScopes?: PolicyScopes,
): PolicySnapshot {
  const frozenPolicy = deepFreeze(structuredClone(policy));
  const scopes = policyScopes ? { policyScopes: deepFreeze(structuredClone(policyScopes)) } : {};
  if (!failure) {
    return Object.freeze({
      state: 'ready',
      policy: frozenPolicy,
      diagnostics: Object.freeze([]),
      ruleMetadata,
      ...scopes,
    });
  }
  return Object.freeze({
    state: 'degraded',
    policy: frozenPolicy,
    diagnostics: Object.freeze([...failure.diagnostics]),
    reason: failure.reason,
    ruleMetadata,
    ...scopes,
```

</details>

**依据 3 · 源码核查**：[src/hosts/hook/plugin-adapter.ts:65-76](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/hosts/hook/plugin-adapter.ts#L65-L76)

守卫异常转拒绝。

<details>
<summary>查看原文（12行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[src/gate/secret/secret-protection.ts:294-302](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/gate/secret/secret-protection.ts#L294-L302)

共享分类结果增加普通代码词标记。

```text
  readonly isRedirectionWriteTarget?: true;
  readonly isCreatedPath?: true;
  readonly isCertificateInput?: true;
  readonly isIdentityFile?: true;
  readonly certificateOutputMayFeedReader?: true;
  readonly literalRole?: 'data' | 'write';
  readonly loopVariable?: string;
  readonly isBareCodeWord?: true;
};
```

**依据 5 · 源码核查**：[tests/gate/secret/secret-protection.test.ts:2048-2048](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/tests/gate/secret/secret-protection.test.ts#L2048-L2048)

测试名称声明正常代码词识别边界；未运行测试。

```text
  test('a word outside the string literals of python or JS code is not a path in standard mode', () => {
```

**依据 6 · 源码核查**：[src/gate/pipeline.ts:268-280](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/gate/pipeline.ts#L268-L280)

受保护目标仍产生规则拒绝。

<details>
<summary>查看原文（13行）</summary>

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
```

</details>

#### 缺口

- 缺少目标 profile 的实际策略组合、声明覆盖及误报对照。
  **影响**：不能从同仓测试名字判断真实项目拦截率或所有自定义方案。
  **进一步探讨**：先在临时配置检查健康与降级报告，再用无副作用假工具和纯合成输入做对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪种试用可以发现盲区而不执行危险操作？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

维护者应先在保留原生审批的临时 profile 检查活动策略来源，使用只增加内存计数的模拟工具和无真实文件的测试参数。合格结果是拒绝样本计数不增加、允许样本仍遵循原审批、卸载后宿主流程正常。若宿主无法提供前置入口、规则降级原因不明或计数与期望不符，应停用临时 profile 的插件并继续使用原审批与系统权限，而不是测试危险命令。维护还有日志、规则更新与供应链核对的开销，未量化。可试验把活动来源和工具覆盖清单用于一次审查，与只看拒绝通知相比测定位时间和漏掉未登记路径；若盲区发现率不提高、误报核查负担增加，应保留原方式。此对照未执行。

#### 证据与依据

**依据 1 · 源码核查**：[src/hosts/deepseek-harness/guard.ts:60-69](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/hosts/deepseek-harness/guard.ts#L60-L69)

真实前置检查与后置提示为不同反馈。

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

**依据 2 · 源码核查**：[src/core/policy/snapshot.ts:127-142](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/src/core/policy/snapshot.ts#L127-L142)

活动快照与降级诊断能用于审查。

<details>
<summary>查看原文（16行）</summary>

```text
  if (!failure) {
    return Object.freeze({
      state: 'ready',
      policy: frozenPolicy,
      diagnostics: Object.freeze([]),
      ruleMetadata,
      ...scopes,
    });
  }
  return Object.freeze({
    state: 'degraded',
    policy: frozenPolicy,
    diagnostics: Object.freeze([...failure.diagnostics]),
    reason: failure.reason,
    ruleMetadata,
    ...scopes,
```

</details>

**依据 3 · 源码核查**：[package.json:135-142](https://github.com/kenryu42/cc-safety-net/blob/267e8d083eccd0512da3652c6b632bb20b33d2fd/package.json#L135-L142)

部署需 Node 与 DSH 加载接口。

```text
  "engines": {
    "node": ">=22"
  },
  "packageManager": "bun@1.4.4",
  "dsh": {
    "bundle": {
      "patch": "./dist/deepseek-harness/cordis.patch.yml"
    }
```

#### 缺口

- 未测真实环境中审批保持、拦截率或排障时间。
  **影响**：适用性限于可逆的隔离验证，不能替代工作区安全设计。
  **进一步探讨**：用无害内存 mock 和原审批对照，确认回退足以恢复原有流程。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
