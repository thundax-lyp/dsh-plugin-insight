# DSH PUA 会话验收循环

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[dcc8005](https://github.com/MichengAI/dsh-pua/tree/dcc800503d34ec8d3ec60881ed1c293f64bc42c5)

<!-- BEGIN META -->
[![GitHub ★ 83](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=83&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-pua) [![npm 30d 23,039](https://img.shields.io/static/v1?label=npm+30d&message=23%2C039&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-pua) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-pua)
<!-- END META -->

> **功能**：把会话提示、状态卡片和可选独立检查接入 DSH。

> **亮点**：在原会话提供可取消、可设置上限的验收流程，新版改变状态刷新及 V4 对接。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：模型自报和真实检查结果的证据强度不同。[Q03](#research-q03)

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
  - [Q01 · 相对人工要求继续排查，固定版本增加什么？](#detail-section-11)
  - [Q02 · 触发状态与新版 V4 工具顺序如何协调？](#detail-section-12)
  - [Q03 · 什么证据可以让循环进入完成？](#detail-section-13)
  - [Q04 · 怎样可控试用并检验误完成？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：明确任务边界并需要反复确认可复现修复的用户。

在每轮人工查看失败证据并跑已有本地测试。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话提示 | 处理可复现失败和工具候选 | 工具失败与任务终态不同 |
| 验收循环 | 尝试复核自报完成 | 独立检查只能证明覆盖行为 |
| 状态卡片 | 查看活动与进度 | 须匹配宿主版本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH/Node | 必需 | 承载命令与会话 | 不支持时回原流程 |
| 宿主 subprocess | 独立检查必需 | 执行用户审核的本地测试 | 循环可暂停 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 设置 | 选择临时会话和有限轮次 | 已核审查脚本 |
| 实验 | 比对通过与失败样本 | 错误接受需停止 |
| 退出 | 取消循环再人工看产物 | 验证现场停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 模型调用与独立检查 | 配置和审查命令 | 在支持环境试验 |
| 持续 | 轮次与耗时 | 跟进状态及假阳性 | 真实费用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 状态 | 分别记录取消、完成、未确认 | 跨宿主尚未验证 |
| 复验 | 能调用既有测试 | 自动检查失败样本的效果未测 |

> **思考**：模型自报和真实检查结果的证据强度不同。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在原会话提供可取消、可设置上限的验收流程，新版改变状态刷新及 V4 对接。[Q01](#research-q01) [Q02](#research-q02)

命令和循环分离，V4 工具组支持，取消与验证有独立状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

模型自报和真实检查结果的证据强度不同。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用明确回归任务试有限轮。错误接受或无法停用即回人工复验。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认命令和循环，跨宿主行为与采用收益未测。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/command.ts、src/client-refresh.ts、src/tool-order.ts、src/runtime.ts、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核固定源码，不运行会话、脚本或终端工具。
- 下一步：在可丢弃目录比较自报、成功样本和失败样本。

**分析版本**

- **仓库**：[MichengAI/dsh-pua](https://github.com/MichengAI/dsh-pua)
- **版本号**：1.0.16（[固定提交 dcc8005](https://github.com/MichengAI/dsh-pua/tree/dcc800503d34ec8d3ec60881ed1c293f64bc42c5)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

相同任务加入独立失败样本，比较是否降低错误接受。[Q04](#research-q04)

在可丢弃目录比较自报、成功样本和失败样本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 102 | 10151 | — | — | 130571 |
| .js | source | 24 | 3963 | 3806 | 153 | — |
| .mjs | source | 6 | 359 | 343 | 10 | — |
| .ts | source | 24 | 4535 | 4234 | 152 | — |
| .mjs | test | 25 | 3506 | 3220 | 57 | — |
| .ts | test | 1 | 40 | 37 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-pua/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/MichengAI/dsh-pua/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/MichengAI/dsh-pua/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：复核会话命令、宿主兼容和验收循环，区别呈现和可复验机制。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对人工要求继续排查，固定版本增加什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适合已有明确任务边界并反复检查同类修复的开发者。会话命令可开启角色提示、审查请求或验收循环，通过宿主保持状态，新版给命令和设置增加多语言呈现，并增加前端配置与活动状态重新读取。人工提醒和独立检查仍是基线，提示强度与完成质量不等价。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:24-68](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/index.ts#L24-L68)

初始化源、配置和命令。

<details>
<summary>查看原文（45行）</summary>

```text
export function apply(ctx: Context, config?: unknown): void {
  const catalog = new SourceCatalog();
  const prompts = new Map<string, string>();
  const templates = loadCommandPrompts();
  const rawConfig = config ?? (ctx.get('settings') as { get?: (ns: string) => unknown } | undefined)?.get?.(SETTINGS_NAMESPACE);
  const preferences = new PreferencesBridge(ctx, rawConfig);
  const store = new StateStore(() => preferences.defaults(), session => {
    if ((session.header.delegationDepth ?? 0) === 0 || !session.header.parentSession) return undefined;
    return ctx.get('agents')?.get(session.header.parentSession)?.session;
  });
  const lifetime = new AbortController();
  ctx.effect(() => () => lifetime.abort());
  const runtime = new PuaRuntime(ctx, store, catalog, lifetime.signal);
  new PuaConfigurationService(ctx, store, preferences, runtime);
  ctx.systemPrompt.section({
    name: 'michengai:pua',
    order: 120,
    text: ({ agent }) => {
      if (!agent) return '';
      const state = store.read(agent.session);
      if (state.enabled) {
        const flavor = state.flavorLocked ? state.flavor : 'auto';
        const mode = runtime.effectiveMode(agent.session, state.mode);
        const key = `${mode}/${flavor}`;
        if (!prompts.has(key)) prompts.set(key, renderOriginalPrompt(catalog, flavor, mode));
        return prompts.get(key)!;
      }
      if ((agent.session.header.delegationDepth ?? 0) > 0) return '';
      return state.configured || agent.session.header.parentSession !== undefined ? DISABLED_PROMPT : '';
    },
  });
  // 注册表只能存普通字符串；斜杠菜单按界面语言覆盖这两项，不在这里做文案映射。
  ctx.commands.register({
    name: 'pua',
    description: UI.zh.slash.pua.description,
    input: { hint: UI.zh.slash.pua.hint },
    handler: invocation => handleCommand(store, { ...invocation, signal: AbortSignal.any([invocation.signal, lifetime.signal]) }, templates, ctx.get('subprocess'), { catalog, preferences, runtime, ctx }),
  });
  ctx.commands.register({
    name: 'pua-cancel-loop', description: UI.zh.slash.cancelLoop.description,
    handler: invocation => {
      if (invocation.rawInput.trim()) return { kind: 'error', text: 'pua-cancel-loop 不接受额外参数。' };
      invocation.signal.throwIfAborted();
      runtime.cancel(invocation.agent.session);
      store.stage(invocation.agent.session, invocation.commandId, { kind: 'cancel-pua-loop' });
```

</details>

**依据 2 · 源码核查**：[src/command.ts:27-63](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/command.ts#L27-L63)

命令帮助与不同语言。

<details>
<summary>查看原文（37行）</summary>

```text
export const HELP_TEXTS: Record<UiLang, string> = {
  zh: `用法：
/pua [任务描述]：开启 PUA；无描述时继续当前任务
/pua review [范围]：只读审查，附带当前仓库 Git 索引证据（宿主可用时）
/pua on / /pua off：只修改当前会话；不改变全局默认、不发起模型请求
/pua config {"subagents":true}：修改当前会话参数
/pua reset [参数名]：恢复单项或全部跟随全局
/pua flavor [名称|auto]：列出（或用 /pua flavors）、锁定或恢复自动选味，不自动开启
/pua p7|p9|p10|pro|yes|mama|shot|pua-en|pua-ja [任务]：完整原版模式
/pua ding [任务]：钉内/钉外味
/pua loop "任务" --verify "npm test" --max-iterations 10：独立验收循环；省略参数使用当前会话生效默认值
/pua cancel-loop 或 /pua-cancel-loop：取消当前循环
/pua kpi / /pua survey [quick]：原版 KPI 与本地问卷
/pua offline：保持本地模式，无上传能力
/pua team-status：当前会话及其 DSH 子代理状态
/pua reap-orphans / /pua teardown-all：回收本插件循环；不删除其他工具管理的 worktree
/pua again：针对当前目标换一种实质不同的方法
/pua done-check：核对需求、交付结果、验收证据和缺口
/pua evidence：核对已存在证据，指出未证明的结论
/pua status：查看当前配置
/pua -- 任务描述：任务以控制命令同名单词开头时使用
原版冒号命令对应 DSH 空格子命令，例如 /pua:p9 → /pua p9。
全局开关在「插件」中打开「允许使用 PUA」修改，只控制命令和聊天入口，不自动注入。设置命名空间：michengai-pua。无 settings 时降级为当前会话，默认关闭。`,
  en: `Usage:
/pua [task]: Enable PUA; without description, continue current task
/pua review [scope]: Read-only review with Git index evidence (when host available)
/pua on / /pua off: Modify current session only; does not change global defaults or invoke model
/pua config {"subagents":true}: Modify current session parameters
/pua reset [key]: Restore individual or all options to global defaults
/pua flavor [name|auto]: List (or use /pua flavors), lock, or restore auto flavor routing
/pua p7|p9|p10|pro|yes|mama|shot|pua-en|pua-ja [task]: Full persona mode
/pua ding [task]: DingTalk flavor
/pua loop "task" --verify "npm test" --max-iterations 10: Independent verification loop
/pua cancel-loop or /pua-cancel-loop: Cancel current verification loop
/pua kpi / /pua survey [quick]: Original KPI and local survey
/pua offline: Local mode, no uploading
/pua team-status: Status of current session and DSH subagents
```

</details>

**依据 3 · 源码核查**：[src/client-refresh.ts:26-52](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/client-refresh.ts#L26-L52)

重新读取全局和会话设置，暂时失败可定时重取。

<details>
<summary>查看原文（27行）</summary>

```text
  const refresh = () => {
    if (!active || pending) return;
    clearTimeout(timer);
    pending = true;
    let failed = false;
    // 不用 Promise.all 将可见性绑在 Agent 的加载生命周期上。
    const global = Promise.resolve().then(() => remote.getGlobal()).then(result => {
      if (!result.ok) throw new Error(result.error.message);
      if (active) { onGlobal(result.value.values.enabled); onError(false); }
    }).catch(() => { failed = true; if (active) onError(errorText ?? true); });
    const session = Promise.resolve().then(() => remote.getSession(sessionId)).then(result => {
      if (!result.ok) throw new Error(result.error.message);
      if (active) onSession(result.value);
    }).catch(() => { failed = true; });
    void Promise.all([global, session]).then(() => {
      pending = false;
      if (!active) return;
      if (failed) {
        timer = setTimeout(refresh, retryDelay);
        retryDelay = retryDelay >= RETRY_FAST_CAP ? RETRY_FLOOR : retryDelay * 2;
      } else {
        retryDelay = RETRY_FAST;
      }
    });
  };
  refresh();
  return { refresh, dispose: () => { active = false; clearTimeout(timer); } };
```

</details>

#### 缺口

- 用户体验改善未验证
  **影响**：提示和轮次可能增加人时
  **进一步探讨**：同结果条件比较人工提示和自动提醒的复核次数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 触发状态与新版 V4 工具顺序如何协调？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

命令读取用户指定语言和会话配置，命令分支根据状态提交变更或取消活动验证。状态提示与终端事件分开，工具组未完成时保留候选，V4 工具结果按 tool 角色与 callId 识别。新版删除旧替换兼容辅助层，改用原生替换。旧记录可保留在会话日志。卸载后的等待监听调整了 Cordis 根上下文发现，宿主拒绝监听时降级尝试当场处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/command.ts:274-296](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/command.ts#L274-L296)

执行动作前检查使用许可并按需取消验证。

<details>
<summary>查看原文（23行）</summary>

```text
      return { kind: 'success', text: prefix + lines + '\n' + (runtime ? runtime + '\n' : '') + copy.agentsFootnote };
    }
    if (action.kind === 'reap-orphans') {
      return { kind: 'success', text: prefix + copy.reapOrphans };
    }
    if (services?.preferences?.globallyEnabled() === false && enablesPua(action)) {
      return { kind: 'error', text: copy.puaDisallowed };
    }
    if (action.kind === 'loop' && action.verify && (!subprocess || !agent.session.header.cwd)) {
      throw new Error(copy.loopRequiresSubprocess);
    }
    // 只读预检完成且未取消后才暂存开关；等待期间不让其他模型请求误用未完成配置。
    const evidence = action.kind === 'review' ? await collectGitEvidence(subprocess, agent.session.header.cwd, signal) : undefined;
    signal.throwIfAborted();
    if (action.kind === 'off' || action.kind === 'cancel-pua-loop' || action.kind === 'loop') {
      services?.runtime?.cancel(agent.session);
    }
    const stopped = action.kind === 'teardown-all' ? services?.runtime?.cancelAll() ?? 0 : 0;
    store.stage(agent.session, commandId, action);
    const state = store.read(agent.session);
    if (!state.enabled) services?.runtime?.cancel(agent.session);
    if (action.kind === 'configure') {
      return { kind: 'success', text: prefix + copy.configureSaved };
```

</details>

**依据 2 · 源码核查**：[src/tool-order.ts:8-31](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/tool-order.ts#L8-L31)

按角色、来源和 callId 识别未完成组。

<details>
<summary>查看原文（24行）</summary>

```text
/** V4 工具结果提升为 tool 角色，调用号留在 source.callId。 */
function toolResultCallId(message: { role?: string; source?: { kind?: string; callId?: string } } | null | undefined): string | undefined {
  if (!message || message.source?.kind !== 'tool' || !message.source.callId) return undefined;
  return message.role === 'tool' ? message.source.callId : undefined;
}

/** 从原始日志增量检查整组调用；包含已声明但尚未派发的并行调用。 */
export function hasPendingToolCalls(session: Session): boolean {
  let pending = calls.get(session);
  if (!pending) {
    pending = { cursor: session.inheritedEventCount, ids: new Map() };
    calls.set(session, pending);
  }
  for (const event of session.snapshotEvents(pending.cursor)) {
    if (event.type === 'assistant/message' && event.surfaceOp === 'append') {
      for (const block of event.data.message.content) if (block.type === 'tool-call') pending.ids.set(block.id, event.seq);
    } else if (event.type === 'tool/result' && event.surfaceOp === 'append') {
      const callId = event.data.message.source.callId;
      if (callId) pending.ids.delete(callId);
    } else if (event.type === 'turn/end' || event.type === 'turn/start') {
      // 结束轮次的孤儿不再阻塞后续轮次，不伪造缺失结果。
      pending.ids.clear();
    }
  }
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:389-415](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/runtime.ts#L389-L415)

新根上下文与降级。

<details>
<summary>查看原文（27行）</summary>

```text
    // 卸载发生在工具组中途时，只保留待写状态的边界监听，写完即撤销。
    // 根上下文监听不注入候选或唤醒模型，也不接管工具生命周期。
    // dsh-tui 会拒绝插件激活期间的 root.events。官方宿主仍保留延后落库；被拒绝时降级为卸载当场尝试写入。
    // Cordis 4.2+ (DSH 0.2.3+) 将根上下文重构至 Symbol.for('cordis.root')，直接读取未 inject 的 ctx.root 会抛错。
    let rootEventsDenied = false;
    const resolveRoot = (c: Context): Context => {
      const cordisRoot = Symbol.for('cordis.root');
      if (cordisRoot in c && (c as any)[cordisRoot]) return (c as any)[cordisRoot];
      try {
        if ('root' in c && (c as any).root) return (c as any).root;
      } catch {
        // 捕获 Cordis 4.2+ 未注入属性读取拦截
      }
      return c;
    };
    const listenAfterUnload = (event: 'session/event' | 'agent/disposed', listener: (...args: any[]) => void): (() => void) => {
      if (rootEventsDenied) return () => {};
      try {
        const root = resolveRoot(ctx);
        return root.on(event, listener as never);
      } catch (error) {
        if (!(error instanceof Error) || !/unavailable from a plugin activation/u.test(error.message)) throw error;
        rootEventsDenied = true;
        ctx.logger.warn('PUA 当前宿主拒绝激活期根事件监听，卸载中途的待写观察无法延后落库：%s', error.message);
        return () => {};
      }
    };
```

</details>

**依据 4 · 源码核查**：[src/runtime.ts:470-507](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/runtime.ts#L470-L507)

原生替换与保留日志。

<details>
<summary>查看原文（38行）</summary>

```text
    const note = this.pendingWrites.get(session);
    if (note === undefined || hasPendingToolCalls(session)) return;
    const state = this.read(session);
    const record = session.append(
      "user/message",
      pluginMessage(RECORD + JSON.stringify(state) + "\n" + note),
      { surfaceOp: "append" },
    );
    // 当前宿主 append 不支持 ignorable 自定义事件。用原生替换保留回放依据，
    // 避免未知必需事件导致卸载后无法加载；两次同步 append 之间不发起模型请求。
    session.append("user/message", pluginMessage(note), {
      surfaceOp: { op: "replace", startSeq: record.seq, endSeq: record.seq },
      sourceEventSeqs: [record.seq],
    });
    this.pendingWrites.delete(session);
  }
  private hideLegacyRecords(session: Session): void {
    if (this.normalized.has(session)) return;
    repairPuaToolOrder(session, RUNTIME_SOURCE);
    // 包括分叉带入的可见旧记录，但配置恢复仍只读取 ownEvents。
    for (const seq of [...session.surface.nodes]) {
      const event = session.eventAt(seq);
      if (
        event?.type !== "user/message" ||
        !isPluginSource(event.data.source, RUNTIME_SOURCE)
      )
        continue;
      const text = messageText(event.data);
      if (!text.startsWith(RECORD)) continue;
      const newline = text.indexOf("\n");
      const note =
        newline < 0
          ? "PUA 历史运行记录已保留在会话日志中。"
          : text.slice(newline + 1);
      session.append("user/message", pluginMessage(note), {
        surfaceOp: { op: "replace", startSeq: seq, endSeq: seq },
        sourceEventSeqs: [seq],
      });
```

</details>

#### 缺口

- 不同宿主和版本未回放
  **影响**：卸载与工具尾部的可见状态可能不同
  **进一步探讨**：在匹配版本中观察同一会话是否完整读回

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么证据可以让循环进入完成？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

模型输出可自报完成。有用户已授权的独立检查时，以检查实际退出、信号及超时判断；结果最多支持被检查的条件。缺少执行依赖时暂停，设置正上限后达到上限仍记未确认完成。完成文案及活动卡片用于解释状态，仍需核对产物和实际测试。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime.ts:102-124](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/runtime.ts#L102-L124)

检查成功要求退出 0、无退出信号且未超时。

<details>
<summary>查看原文（23行）</summary>

```text
    });
    const result = await handle.done;
    signal.throwIfAborted();
    const stdout = handle.collected.stdout?.readFrom(0);
    const stderr = handle.collected.stderr?.readFrom(0);
    return {
      ok: !timeout.signal.aborted && result.exitCode === 0 && !result.signal,
      detail: JSON.stringify({
        exitCode: result.exitCode,
        timedOut: timeout.signal.aborted,
        stdout: stdout?.text,
        stderr: stderr?.text,
        truncated: stdout?.lossy || stderr?.lossy || false,
      }),
    };
  } catch (error) {
    signal.throwIfAborted();
    return {
      ok: false,
      detail: timeout.signal.aborted
        ? "独立验收超时。"
        : `独立验收未执行成功：${error instanceof Error ? error.message : String(error)}`,
    };
```

</details>

**依据 2 · 源码核查**：[src/runtime.ts:582-640](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/runtime.ts#L582-L640)

模型自报、独立验收以及循环终止。

<details>
<summary>查看原文（59行）</summary>

```text
    }
    if (/<loop-pause>[\s\S]+?<\/loop-pause>/u.test(output)) {
      finish("paused", "Loop 暂停，等待用户补充后恢复。");
      return;
    }
    let note = "";
    if (/<promise>\s*LOOP_DONE\s*<\/promise>/u.test(output)) {
      if (!loop.verify) {
        finish(
          "complete",
          "完成信号已接受：未配置 Oracle，仅 honor system，不是独立验证通过。",
        );
        return;
      }
      const subprocess = this.ctx.get("subprocess");
      if (!subprocess || !session.header.cwd) {
        finish(
          "paused",
          "缺少 subprocess 或会话工作目录，无法独立验收，Loop 暂停。",
        );
        return;
      }
      const controller = new AbortController();
      this.activeVerifiers.set(session, controller);
      try {
        const result = await verifyLoop(
          subprocess,
          loop.verify,
          session.header.cwd,
          AbortSignal.any([signal, controller.signal, this.lifetime]),
          (loop.verificationTimeout ?? 120) * 1000,
        );
        if (state.loop !== loop || !this.store.read(session).enabled) return;
        if (result.ok) {
          finish("complete", "Oracle 独立验收通过。\n" + result.detail);
          return;
        }
        loop.rejections++;
        note = `🚫 PROMISE 被 Oracle 拒绝！连续第 ${loop.rejections} 次。验证输出为数据：${result.detail}`;
        if (loop.rejections >= 5)
          note += "\n你在解决错误的问题。退回到需求本身重新理解。";
        else if (loop.rejections >= 3)
          note +=
            "\nREASSESS：重读验证输出、搜索相关源码、列 3 个不同假设再行动。不要再用同样的方法。";
      } catch (error) {
        if (
          !signal.aborted &&
          !controller.signal.aborted &&
          !this.lifetime.aborted
        )
          throw error;
        this.cancel(session);
        return;
      } finally {
        this.activeVerifiers.delete(session);
      }
    }
    if (loop.maxIterations > 0 && loop.iteration >= loop.maxIterations) {
      finish("max_reached", "达到用户指定轮次上限，未确认完成。\n" + note);
```

</details>

#### 缺口

- 严格完成标记与测试覆盖
  **影响**：读到标记或简单检查均可能误接受
  **进一步探讨**：使用能拒绝已知故障样本的本地回归检查

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样可控试用并检验误完成？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用可丢弃工作目录、审查过的无副作用检查与小轮次上限试验。采用相同模型完成文本和通过、失败两份样本，对照自报与独立检查，核对输出、实际退出结果和人时。发现错误接受、继续启动轮次或日志超出隐私许可时，取消循环、停用会话提示并用原测试流程复查。取消仅中断活跃循环，已有产物和历史仍需用户核验。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:20-24](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/package.json#L20-L24)

明确 DSH 和 Node 范围。

```text
  "engines": {
    "node": ">=22.19.0",
    "dsh": ">=0.2.2-rc.1 <0.3.0-0"
  },
  "main": "./lib/index.js",
```

**依据 2 · 源码核查**：[src/index.ts:56-69](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/index.ts#L56-L69)

独立取消入口。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.commands.register({
    name: 'pua',
    description: UI.zh.slash.pua.description,
    input: { hint: UI.zh.slash.pua.hint },
    handler: invocation => handleCommand(store, { ...invocation, signal: AbortSignal.any([invocation.signal, lifetime.signal]) }, templates, ctx.get('subprocess'), { catalog, preferences, runtime, ctx }),
  });
  ctx.commands.register({
    name: 'pua-cancel-loop', description: UI.zh.slash.cancelLoop.description,
    handler: invocation => {
      if (invocation.rawInput.trim()) return { kind: 'error', text: 'pua-cancel-loop 不接受额外参数。' };
      invocation.signal.throwIfAborted();
      runtime.cancel(invocation.agent.session);
      store.stage(invocation.agent.session, invocation.commandId, { kind: 'cancel-pua-loop' });
      return { kind: 'success', text: 'PUA · 当前 Loop 已取消。' };
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:511-526](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/runtime.ts#L511-L526)

取消运行及中止验证。

<details>
<summary>查看原文（16行）</summary>

```text
  cancel(session: Session, persist = true): void {
    this.activeVerifiers.get(session)?.abort();
    const state = this.read(session);
    if (state.loop && ["active", "paused"].includes(state.loop.status)) {
      state.loop = { ...state.loop, status: "cancelled" };
      if (persist) this.save(session, state, "Loop 已取消，不再续轮。");
    }
  }
  cancelAll(): number {
    let count = 0;
    for (const session of this.sessions) {
      if (
        ["active", "paused"].includes(this.read(session).loop?.status ?? "")
      ) {
        this.cancel(session);
        count++;
```

</details>

**依据 4 · 源码核查**：[src/runtime.ts:633-640](https://github.com/MichengAI/dsh-pua/blob/dcc800503d34ec8d3ec60881ed1c293f64bc42c5/src/runtime.ts#L633-L640)

达到轮次上限未确认完成。

```text
        this.cancel(session);
        return;
      } finally {
        this.activeVerifiers.delete(session);
      }
    }
    if (loop.maxIterations > 0 && loop.iteration >= loop.maxIterations) {
      finish("max_reached", "达到用户指定轮次上限，未确认完成。\n" + note);
```

#### 缺口

- 重复轮次支出、旧会话状态和真实停止未量化
  **影响**：没有实测成本与回退表现
  **进一步探讨**：分别记录退出、产物与实际模型请求

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
