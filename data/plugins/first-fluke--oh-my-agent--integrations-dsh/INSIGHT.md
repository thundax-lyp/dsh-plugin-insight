# OMA for DeepSeek Harness

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f56733e](https://github.com/first-fluke/oh-my-agent/tree/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh)

<!-- BEGIN META -->
[![GitHub ★ 1,503](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C503&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/first-fluke/oh-my-agent)
<!-- END META -->

> **功能**：在 DSH 中使用 OMA 项目技能，将工具调用前后和回合停止事件接入 OMA 校验。

> **亮点**：复用 OMA 的项目规则时，拒绝可在工具体执行前生效，工具后与回合停止的失败反馈可以送入下一模型请求。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：后置校验不能撤销已发生的副作用。停止校验上限用尽后仅记告警，读者仍需核对任务产物和独立验收。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 桥接为已有 OMA 规则的开发者省下什么？](#detail-section-11)
  - [Q02 · 工具调用前后如何传播拒绝、错误和取消？](#detail-section-12)
  - [Q03 · 首用初始化如何定项目、下载和落盘？](#detail-section-13)
  - [Q04 · 停止钩子为何无法单独证明验收通过？](#detail-section-14)
  - [Q05 · DSH 工作轨迹何时能关联 OMA 会话？](#detail-section-15)
  - [Q06 · 如何评估一条任务的试用价值并退出？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 OMA 项目规则的 DSH 开发者可复用该规则，检查本地工作区的工具调用和回合收尾。

项目文本规则依赖模型主动遵守，手动运行 OMA 则需要操作者记住每次检查。插件把检查绑定到宿主执行事件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工具前校验 | 拒绝或请求审批 | 项目有可用规则 |
| 工具后反馈 | 返回检查结果 | 副作用已发生 |
| 回合停止校验 | 有界请求继续 | 耗尽只告警 |
| 初始化 | 准备项目资产 | 自动初始化开启且未有配置标记 |
| 根会话关联 | 尝试联结 DSH 与 OMA 日志 | 需要活动 OMA 会话 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH 和 Node 22+ | 必需 | 宿主钩子 | 核对 Web profile 配置 |
| OMA CLI 20.4.1 | 默认必需 | 执行校验 | 前置校验可能拒绝 |
| 网络与写权限 | 自动设置需要 | 拉取并安装项目资产 | 修复原因后重载 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者备份并检查 Web profile 与规则 | 显示 oma 配置行 |
| 加载 | 宿主启动会话，插件识别或准备工程 | 项目配置和运行提示可核对 |
| 验收 | 开发者运行一个可回滚的检查样例 | 前置决定与独立验收结果均清楚 |
| 退出 | 移除试用插件并核查工程差异 | 原检查流程仍能使用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 依赖与项目磁盘用量 | 备份和规则审查 | 耗时未知 |
| 持续 | 钩子进程 | 误拦排查 | 实际时延未知 |
| 失败恢复 | 重载和重新检查 | 核对失败、次限和文件 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 事前质控 | 拒绝与审批 | 实际覆盖程度 |
| 事后反馈 | 注入后置校验结果 | 已发生动作的恢复 |
| 结束判断 | 有界继续和未解决告警 | 最终任务合格率 |

> **思考**：后置校验不能撤销已发生的副作用。停止校验上限用尽后仅记告警，读者仍需核对任务产物和独立验收。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：复用 OMA 的项目规则时，拒绝可在工具体执行前生效，工具后与回合停止的失败反馈可以送入下一模型请求。[Q01](#research-q01) [Q02](#research-q02)

初始化最后才写标记，区分可挂钩与部分复制。执行器使用参数数组、输入输出界限和取消控制；前置决策、后置反馈及停止续写分别作用于不同的宿主事件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

后置校验不能撤销已发生的副作用。停止校验上限用尽后仅记告警，读者仍需核对任务产物和独立验收。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

在已有规则且可回滚的副本验证一次允许、拒绝与失败，再核对停止告警和实际验收结果。[Q06](#research-q06)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持桥接、已核规则路径和失败收敛。真实宿主覆盖和采用收益仍未知，终态设计仅为未验证假设。

- 已检查：作者 README、包清单、源码路径 integrations/dsh/package.json、integrations/dsh/cordis.patch.yml、integrations/dsh/index.mjs、integrations/dsh/bridge.mjs、integrations/dsh/skills.mjs、integrations/dsh/README.md、integrations/dsh/protocol.mjs、integrations/dsh/runner.mjs、integrations/dsh/setup.mjs 及固定范围 inventory；组件：integrations/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅复核 integrations/dsh 的固定源码和随包说明，未执行目标代码、下载安装、真实 DSH 宿主或真实 OMA 钩子。
- 下一步：在兼容宿主以同一测试任务对照手工与自动检查，覆盖允许、拒绝、超时、最终告警和退出。

**分析版本**

- **仓库**：[first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent)
- **版本号**：0.2.0（[固定提交 f56733e](https://github.com/first-fluke/oh-my-agent/tree/f56733e022245f9bdb6350e4e77e71a77416cf90)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将停止验证未解决状态附在回合结果可能减少把次限耗尽误判成通过。按同等任务观察新增状态能否降低误判而不过度阻塞。[Q06](#research-q06)

在兼容宿主以同一测试任务对照手工与自动检查，覆盖允许、拒绝、超时、最终告警和退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 8 | 1241 | 1179 | 15 | — |
| .mjs | test | 5 | 1420 | 1355 | 2 | — |
| .md | source | 1 | 199 | — | — | 1361 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/first-fluke/oh-my-agent/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/first-fluke/oh-my-agent/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/first-fluke/oh-my-agent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：使用 OMA 的 DSH 开发者能在哪些执行节点复用项目校验，如何识别校验未完成、钩子不可用和项目写入边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 桥接为已有 OMA 规则的开发者省下什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有 OMA 项目规则的 DSH 开发者可把工具检查交给宿主真正的执行入口，省去在各个重要节点提醒模型或手动执行 OMA CLI。子包补丁挂载 oma 行，其主入口使用 DSH 消息格式并注册桥。工具前校验可直接影响工具是否被允许，工具后反馈则进入下一模型请求。工作区技能依靠宿主文件发现，插件注册的提供者只取得目录失效控制，列表为空。反复写文件、执行命令及验证产物的开发更可能受益；普通问答不一定需要这层开销。作者标明未提供自动关键字流程或原生角色分派，因此不能把挂载子包当成迁移了整个 OMA 工作流。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/package.json:2-19](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/package.json#L2-L19)

子包具备自己的主入口和发行文件集合。

<details>
<summary>查看原文（18行）</summary>

```text
  "name": "dsh-plugin-oma",
  "version": "0.2.0",
  "description": "Use OMA project skills and tool validation hooks in DeepSeek Harness.",
  "type": "module",
  "main": "./index.mjs",
  "exports": {
    ".": "./index.mjs",
    "./cordis.patch.yml": "./cordis.patch.yml"
  },
  "files": [
    "index.mjs",
    "bridge.mjs",
    "protocol.mjs",
    "runner.mjs",
    "runtime.mjs",
    "setup.mjs",
    "skills.mjs",
    "cordis.patch.yml",
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/cordis.patch.yml:1-3](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/cordis.patch.yml#L1-L3)

宿主实际插入 oma 插件。

```text
- insert:
    - id: oma
      name: dsh-plugin-oma
```

**依据 3 · 源码核查**：[integrations/dsh/index.mjs:1-9](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/index.mjs#L1-L9)

apply 将宿主消息和桥接串起。

```text
import { createUserMessage } from "@deepseek-ai/dsh-llm/message";
import { registerBridge } from "./bridge.mjs";

export const name = "oma";
export const inject = [];

export function apply(ctx, config = {}) {
  registerBridge(ctx, config, createUserMessage);
}
```

**依据 4 · 源码核查**：[integrations/dsh/bridge.mjs:176-199](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L176-L199)

工具执行前可直接拒绝。

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.on("tools/pre-execute", async (execution, next) => {
    const agent = execution.agent;
    try {
      if (!(await active(agent, execution.signal)))
        return inactive(agent, execution.signal) ? { kind: "cancel" } : next();
      const output = await run(
        "PreToolUse",
        agent,
        execution.signal,
        execution,
      );
      if (inactive(agent, execution.signal)) return { kind: "cancel" };
      const context = hookContext(output);
      if (context) agent.inject(message(context));
      return preDecision(output, execution.arguments) ?? next();
    } catch (error) {
      if (inactive(agent, execution.signal)) return { kind: "cancel" };
      if (!(error instanceof WorkspaceSetupError)) report(error);
      return {
        kind: "deny",
        reason: `OMA hook could not validate this tool: ${error.message}`,
      };
    }
  });
```

</details>

**依据 5 · 源码核查**：[integrations/dsh/skills.mjs:15-26](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/skills.mjs#L15-L26)

提供者负责取得失效控制，自身没有 Skill 内容。

<details>
<summary>查看原文（12行）</summary>

```text
    const unregister = serviceContext.skills.registerProvider((value) => {
      control = value;
      return {
        name: "oma-project-setup",
        async list() {
          return [];
        },
        async get() {
          return undefined;
        },
      };
    });
```

</details>

**依据 6 · 作者声明**：[integrations/dsh/README.md:122-124](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/README.md#L122-L124)

作者划定原生工作流和分派的边界。

```text
Automatic OMA keyword-triggered workflows and OMA native role dispatch are not
part of this version. OMA Markdown workflows are instructions; they are not
converted into DSH JavaScript workflow scripts.
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具调用前后如何传播拒绝、错误和取消？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

钩子载荷包括物理工作目录、工具名、输入和调用 ID；后置会加入已经发生的工具结果。执行器把 JSON 写到 CLI 的标准输入，使用命令参数数组并禁用外层 shell。超时和取消先尝试终止再升级，限制输出并收敛等待时间。运行账户、宿主环境和项目规则仍影响 CLI 能做的事，不能用参数数组概括为执行隔离。

前置执行解析到拒绝或阻断就返回 deny，审批要求可转为 ask。输入被冻结，OMA 要求换输入时插件拒绝原调用，由 Agent 发出新调用。运行失败、超时或无效响应在前置阶段导致拒绝，合法空输出产生无决定。后置错误成为模型反馈，无法撤销工具已写入的文件或其他副作用。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/protocol.mjs:14-45](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/protocol.mjs#L14-L45)

实际目录、输入与结果装入载荷。

<details>
<summary>查看原文（32行）</summary>

```text
export async function hookPayload(event, agent, execution, result) {
  const payload = {
    cwd: agent.session.header.cwd,
    session_id: agent.id ?? agent.session.header.id,
    hook_event_name: event,
  };
  if (execution) {
    const workdir = execution.arguments?.workdir;
    if (
      (event === "PreToolUse" || event === "PostToolUse") &&
      execution.name === "bash" &&
      typeof workdir === "string" &&
      workdir.length > 0
    ) {
      payload.cwd = isAbsolute(workdir)
        ? workdir
        : `${payload.cwd}${sep}${workdir}`;
    }
    payload.tool_name = Object.hasOwn(aliases, execution.name)
      ? aliases[execution.name]
      : execution.name;
    payload.tool_input = execution.arguments;
    payload.tool_use_id = execution.callId;
  }
  if (result) {
    payload.tool_response = result.isError
      ? { isError: true, error: result.error, content: result.content }
      : { isError: false, value: result.value, content: result.content };
  }
  if (event === "Stop") payload.stop_hook_active = false;
  payload.cwd = await realpath(payload.cwd);
  return payload;
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/protocol.mjs:48-61](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/protocol.mjs#L48-L61)

空输出和不合格式的错误区别。

<details>
<summary>查看原文（14行）</summary>

```text
export function decodeOutput(stdout, event) {
  if (!stdout.trim()) return {};
  const output = JSON.parse(stdout);
  if (!output || typeof output !== "object" || Array.isArray(output)) {
    throw new Error("OMA hook returned a non-object response");
  }
  const specific = output.hookSpecificOutput ?? {};
  if (typeof specific !== "object" || Array.isArray(specific)) {
    throw new Error("OMA hook returned invalid hookSpecificOutput");
  }
  if (specific.hookEventName && specific.hookEventName !== event) {
    throw new Error("OMA hook response names a different event");
  }
  return output;
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/protocol.mjs:74-101](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/protocol.mjs#L74-L101)

拒绝、改变参数和审批的分支。

<details>
<summary>查看原文（28行）</summary>

```text
export function preDecision(output, argumentsValue) {
  const specific = output.hookSpecificOutput ?? {};
  const reason = [specific.permissionDecisionReason, output.reason].find(
    (value) => typeof value === "string" && value.trim(),
  );
  if (
    specific.permissionDecision === "deny" ||
    output.decision === "block" ||
    output.continue === false
  ) {
    return { kind: "deny", reason: reason || "Blocked by an OMA hook." };
  }
  const updatedInput = Object.hasOwn(specific, "updatedInput")
    ? specific.updatedInput
    : output.updatedInput;
  if (
    updatedInput !== undefined &&
    !isDeepStrictEqual(updatedInput, argumentsValue)
  ) {
    return {
      kind: "deny",
      reason: `OMA requested changed tool input. DSH 0.2.0-rc.2 freezes arguments before hooks; retry the tool with this required input: ${JSON.stringify(updatedInput)}`,
    };
  }
  if (specific.permissionDecision === "ask") {
    return { kind: "ask", ...(reason ? { reason } : {}) };
  }
  return undefined;
```

</details>

**依据 4 · 源码核查**：[integrations/dsh/bridge.mjs:176-223](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L176-L223)

宿主前置拒绝与后置追加反馈。

<details>
<summary>查看原文（48行）</summary>

```text
  ctx.on("tools/pre-execute", async (execution, next) => {
    const agent = execution.agent;
    try {
      if (!(await active(agent, execution.signal)))
        return inactive(agent, execution.signal) ? { kind: "cancel" } : next();
      const output = await run(
        "PreToolUse",
        agent,
        execution.signal,
        execution,
      );
      if (inactive(agent, execution.signal)) return { kind: "cancel" };
      const context = hookContext(output);
      if (context) agent.inject(message(context));
      return preDecision(output, execution.arguments) ?? next();
    } catch (error) {
      if (inactive(agent, execution.signal)) return { kind: "cancel" };
      if (!(error instanceof WorkspaceSetupError)) report(error);
      return {
        kind: "deny",
        reason: `OMA hook could not validate this tool: ${error.message}`,
      };
    }
  });
  ctx.on("tools/post-execute", async (execution, result, next) => {
    const agent = execution.agent;
    let context;
    try {
      if (!(await active(agent, execution.signal))) return next();
      context = postContext(
        await run("PostToolUse", agent, execution.signal, execution, result),
      );
    } catch (error) {
      if (
        !inactive(agent, execution.signal) &&
        !(error instanceof WorkspaceSetupError)
      )
        report(error);
      context = `OMA post-tool validation failed: ${error.message}`;
    }
    const downstream = await next();
    if (!context || inactive(agent, execution.signal)) return downstream;
    return {
      ...downstream,
      additionalContexts: [
        message(context),
        ...(downstream.additionalContexts ?? []),
      ],
```

</details>

**依据 5 · 源码核查**：[integrations/dsh/runner.mjs:25-35](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/runner.mjs#L25-L35)

默认时间与输入输出上限。

<details>
<summary>查看原文（11行）</summary>

```text
  const timeoutMs = positiveInteger(config.timeoutMs, 10000, "timeoutMs");
  const maxOutputBytes = positiveInteger(
    config.maxOutputBytes,
    262144,
    "maxOutputBytes",
  );
  const maxInputBytes = positiveInteger(
    config.maxInputBytes,
    4194304,
    "maxInputBytes",
  );
```

</details>

**依据 6 · 源码核查**：[integrations/dsh/runner.mjs:85-110](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/runner.mjs#L85-L110)

取消与超时的终止和排空。

<details>
<summary>查看原文（26行）</summary>

```text
        signal?.removeEventListener("abort", abort);
        active.delete(record);
        if (error) reject(error);
        else resolve(stdout);
      }
      function terminate(error) {
        if (failure || finished) return;
        failure = error;
        kill("SIGTERM");
        terminationTimer = setTimeout(() => {
          kill("SIGKILL");
          escalated = true;
          if (closed) finish(failure);
        }, 250);
        drainTimer = setTimeout(() => {
          child?.stdin.destroy();
          child?.stdout.destroy();
          child?.stderr.destroy();
          finish(failure);
        }, 1000);
      }
      const abort = () => terminate(new Error("OMA hook was cancelled"));
      const timeout = setTimeout(() => {
        terminate(
          new Error(`OMA ${event} hook timed out after ${timeoutMs} ms`),
        );
```

</details>

**依据 7 · 源码核查**：[integrations/dsh/runner.mjs:122-135](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/runner.mjs#L122-L135)

以参数数组启动，禁用外层 shell。

<details>
<summary>查看原文（14行）</summary>

```text
              "run",
              "--vendor",
              "claude",
              "--event",
              event,
            ]),
          ],
          {
            cwd: payload.cwd,
            shell: false,
            detached: group,
            stdio: ["pipe", "pipe", "pipe"],
            windowsHide: true,
          },
```

</details>

**依据 8 · 作者声明**：[integrations/dsh/README.md:152-157](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/README.md#L152-L157)

作者说明真实工作目录、环境继承和被取消进程的边界。

```text
The host environment is inherited so OMA can use the project's configured
tools. Hook processes run in the agent's actual working
directory, including an explicit Bash `workdir`. Directories are resolved to
their physical paths so symlinks and relative paths are checked from the same
location as the tool. Cancellation, agent disposal, and plugin unload terminate
owned hook processes.
```

#### 缺口

- 现场延迟及跨平台取消未核实
  **影响**：不能推断工具所有调用点都被实际覆盖
  **进一步探讨**：对允许、拒绝、超时和取消做可回滚宿主验证

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 首用初始化如何定项目、下载和落盘？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

初始化沿真实工作目录向上找已有 OMA 标记或最近 Git 根。已有标记直接继续，未初始化且关闭自动设置时跳过。首次需要能下载固定 CLI 版本的归档与旁置校验文件；归档限体积，先核 SHA-256，再用临时目录提取、检查模板版本和代表性 Skill。两份输入来自同一发布位置，能发现归档与校验值不一致，对发布方信任没有额外保证。

项目目录必须区别于主目录和文件系统根，异常的 .agents 路径会拒绝。初始化只复制缺少的文件，配置标记最后以不覆盖方式写入。失败时部分文件可能保留，但没有可用标记就不会被当作初始化完成。失败会进入该插件实例的根目录映射，重载前不会反复下载。退出时要检查试用期间的工程差异，不能把移除插件当成撤销文件资产。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/setup.mjs:65-87](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/setup.mjs#L65-L87)

工作目录与项目根判定。

<details>
<summary>查看原文（23行）</summary>

```text
export async function findWorkspace(agent) {
  const session = agent?.session?.header;
  const id = agent?.id ?? session?.id;
  if (
    typeof session?.cwd !== "string" ||
    !isAbsolute(session.cwd) ||
    typeof id !== "string" ||
    !id
  )
    return undefined;
  const cwd = await realpath(session.cwd);
  if (!(await lstat(cwd)).isDirectory())
    throw new Error("OMA workspace must be a directory");
  let current = cwd;
  while (true) {
    if (await initialized(current)) return { root: current, initialized: true };
    if (await info(join(current, ".git")))
      return { root: current, initialized: false };
    const parent = dirname(current);
    if (parent === current) return { root: cwd, initialized: false };
    current = parent;
  }
}
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/setup.mjs:137-165](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/setup.mjs#L137-L165)

同来源下载并比对校验值。

<details>
<summary>查看原文（29行）</summary>

```text
export async function downloadProjectAssets(
  directory,
  signal,
  dependencies = {},
) {
  const request = dependencies.fetch ?? globalThis.fetch;
  const base = `https://github.com/first-fluke/oh-my-agent/releases/download/cli-v${OMA_VERSION}/agent-skills.tar.gz`;
  const checksum = (
    await responseBytes(
      await request(`${base}.sha256`, { signal }),
      4096,
      signal,
    )
  )
    .toString("utf8")
    .trim()
    .match(/^([a-fA-F0-9]{64})(?:\s|$)/)?.[1]
    ?.toLowerCase();
  if (!checksum)
    throw new Error("OMA project asset checksum is missing or invalid");
  const archive = await responseBytes(
    await request(base, { signal }),
    MAX_ARCHIVE_BYTES,
    signal,
  );
  if (createHash("sha256").update(archive).digest("hex") !== checksum)
    throw new Error(
      "OMA project asset checksum mismatch; refusing to initialize the project",
    );
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/setup.mjs:166-188](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/setup.mjs#L166-L188)

临时提取及版本和样例复验。

<details>
<summary>查看原文（23行）</summary>

```text
  const archivePath = join(dirname(directory), "agent-skills.tar.gz");
  await writeFile(archivePath, archive, { flag: "wx" });
  const extract = dependencies.extract ?? (await import("tar")).x;
  signal.throwIfAborted();
  await extract({
    file: archivePath,
    cwd: directory,
    strip: 1,
    strict: true,
    preservePaths: false,
    filter: projectArchiveFilter(),
    signal,
  });
  signal.throwIfAborted();
  const version = JSON.parse(
    await readFile(join(directory, "skills", "_version.json"), "utf8"),
  );
  if (version.version !== OMA_VERSION)
    throw new Error(
      "OMA project asset version does not match the installed CLI",
    );
  if (!(await info(join(directory, "skills", "oma-qa", "SKILL.md")))?.isFile())
    throw new Error("OMA project assets do not contain the OMA skills");
```

</details>

**依据 4 · 源码核查**：[integrations/dsh/setup.mjs:191-211](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/setup.mjs#L191-L211)

只复制缺失文件并拒绝异常目标目录。

<details>
<summary>查看原文（21行）</summary>

```text
async function mergeMissing(source, destination, signal) {
  signal.throwIfAborted();
  const existing = await info(destination);
  if (existing && (!existing.isDirectory() || existing.isSymbolicLink()))
    throw new Error(`OMA setup will not write through ${destination}`);
  await mkdir(destination, { recursive: true });
  for (const entry of await readdir(source, { withFileTypes: true })) {
    signal.throwIfAborted();
    const from = join(source, entry.name);
    const to = join(destination, entry.name);
    if (entry.isDirectory()) await mergeMissing(from, to, signal);
    else if (entry.isFile()) {
      try {
        await copyFile(from, to, constants.COPYFILE_EXCL);
      } catch (error) {
        if (error.code !== "EEXIST") throw error;
      }
    } else
      throw new Error(
        "OMA setup assets must contain only files and directories",
      );
```

</details>

**依据 5 · 源码核查**：[integrations/dsh/setup.mjs:277-325](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/setup.mjs#L277-L325)

项目边界与最后写入标记。

<details>
<summary>查看原文（49行）</summary>

```text
async function prepareWorkspace(root, signal, prepareProject) {
  if (root === parse(root).root || root === (await realpath(homedir())))
    throw new Error(
      "Choose a project directory for OMA setup, rather than your home or filesystem root",
    );
  const release = await acquireLock(root, signal);
  let staging;
  try {
    if (await initialized(root)) return;
    // Do not follow an uninitialized .agents symlink into another project.
    const existing = await info(join(root, ".agents"));
    if (existing && (!existing.isDirectory() || existing.isSymbolicLink()))
      throw new Error("OMA setup needs a project-local .agents directory");
    for (const marker of MARKERS) {
      if (await info(join(root, ".agents", marker)))
        throw new Error(
          `Existing OMA config ${marker} is not a usable file; it was preserved`,
        );
    }
    staging = await mkdtemp(join(tmpdir(), "oma-dsh-setup-"));
    const assets = join(staging, "assets");
    await mkdir(assets);
    await prepareProject(assets, signal);
    signal.throwIfAborted();
    if (await initialized(root)) return;
    await mergeMissing(assets, join(root, ".agents"), signal);
    signal.throwIfAborted();
    // The marker is committed last; partial copies never activate OMA guards.
    if (!(await initialized(root))) {
      const marker = join(root, ".agents", `.oma-config-${randomUUID()}.tmp`);
      try {
        await writeFile(marker, INITIAL_CONFIG, { flag: "wx" });
        signal.throwIfAborted();
        try {
          await link(marker, join(root, ".agents", "oma-config.yaml"));
        } catch (error) {
          if (error.code !== "EEXIST") throw error;
        }
      } finally {
        await rm(marker, { force: true });
      }
      if (!(await initialized(root)))
        throw new Error(
          "Existing OMA config is not a usable file; it was preserved",
        );
    }
  } finally {
    if (staging) await rm(staging, { recursive: true, force: true });
    await release();
```

</details>

**依据 6 · 源码核查**：[integrations/dsh/setup.mjs:354-386](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/setup.mjs#L354-L386)

已有项目、关闭初始化、并发及失败留存。

<details>
<summary>查看原文（33行）</summary>

```text
    async ensure(agent, signal) {
      controller.signal.throwIfAborted();
      signal?.throwIfAborted();
      const workspace = await findWorkspace(agent);
      controller.signal.throwIfAborted();
      signal?.throwIfAborted();
      if (!workspace) return false;
      if (workspace.initialized) return true;
      if (!autoSetup) return false;
      if (failures.has(workspace.root)) throw failures.get(workspace.root);
      let setup = pending.get(workspace.root);
      if (!setup) {
        const timer = AbortSignal.timeout(timeoutMs);
        const setupSignal = AbortSignal.any([controller.signal, timer]);
        setup = prepareWorkspace(workspace.root, setupSignal, prepareProject)
          .catch((error) => {
            const failure =
              timer.aborted && !controller.signal.aborted
                ? new Error(
                    `OMA project setup timed out after ${timeoutMs} ms`,
                    { cause: error },
                  )
                : error;
            failures.set(workspace.root, failure);
            throw failure;
          })
          .finally(() => pending.delete(workspace.root));
        pending.set(workspace.root, setup);
      }
      await waitForSetup(setup, signal);
      controller.signal.throwIfAborted();
      signal?.throwIfAborted();
      return true;
```

</details>

**依据 7 · 源码核查**：[integrations/dsh/bridge.mjs:68-86](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L68-L86)

准备好后失效刷新，失败会注入反馈。

<details>
<summary>查看原文（19行）</summary>

```text
  async function active(agent, signal) {
    if (inactive(agent, signal)) return false;
    try {
      const ready = await setup.ensure(agent, signal);
      if (!ready || inactive(agent, signal)) return false;
      if (!preparedAgents.has(agent)) {
        skillInvalidator.invalidate();
        preparedAgents.add(agent);
      }
      return true;
    } catch (error) {
      if (inactive(agent, signal)) throw error;
      const failure = new WorkspaceSetupError(error);
      if (!setupFailures.has(agent)) {
        setupFailures.add(agent);
        report(failure);
        agent.inject(message(failure.message));
      }
      throw failure;
```

</details>

#### 缺口

- 未执行下载与现场写入恢复
  **影响**：首次启用与重载可用性尚待验证
  **进一步探讨**：在临时副本检查校验失败、并发和部分文件留存

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 停止钩子为何无法单独证明验收通过？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

插件按会话保存最新、未中断的助手文本，并限制长度。只有保存的文本属于同一回合时，才放进 Stop 的校验载荷。阻断或显式不继续的输出，甚至钩子运行失败，都会形成一次 steer，让模型尝试纠正。插件按代理和回合记录正在检查和阻断次数，避免重入。达到配置上限后不再请求继续，只记录一次未解决告警，默认上限是 2。

所以观察到回合结束时，还要核对对应测试、工具结果和最后的拒绝原因。结束可能来自检查通过，也可能来自次数用尽。对修改文件或产生外部动作的任务，留一条独立的验收路径比提高重试次数更可核对。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/bridge.mjs:37-43](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L37-L43)

停止续写的默认值与允许区间。

```text
  const maxStopBlocks = config?.maxStopBlocks ?? 2;
  if (
    !Number.isSafeInteger(maxStopBlocks) ||
    maxStopBlocks < 1 ||
    maxStopBlocks > 10
  ) {
    throw new TypeError("maxStopBlocks must be an integer between 1 and 10");
```

**依据 2 · 源码核查**：[integrations/dsh/bridge.mjs:167-175](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L167-L175)

保存最近未中断的同会话答案。

```text
  ctx.on("session/event", (session, event) => {
    if (event.type !== "assistant/message" || event.data.interrupted) return;
    const text = event.data.message.content
      .filter((block) => block.type === "text")
      .map((block) => block.text)
      .join("\n")
      .slice(-65536);
    assistantResponses.set(session, { turn: event.data.turn, text });
  });
```

**依据 3 · 源码核查**：[integrations/dsh/protocol.mjs:104-110](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/protocol.mjs#L104-L110)

需要续写的协议决定。

```text
export function stopReason(output) {
  if (output.decision === "block" || output.continue === false) {
    return typeof output.reason === "string" && output.reason.trim()
      ? output.reason
      : "An OMA stop hook requires follow-up work.";
  }
  return undefined;
```

**依据 4 · 源码核查**：[integrations/dsh/bridge.mjs:226-267](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L226-L267)

回合级去重、纠正及耗尽后只告警。

<details>
<summary>查看原文（42行）</summary>

```text
  ctx.on("agent/turn-stopping", async ({ agent, turn, signal }) => {
    let state = stopStates.get(agent);
    if (state?.turn !== turn) {
      state = { turn, blocks: 0, inFlight: false, warned: false };
      stopStates.set(agent, state);
    }
    if (state.inFlight) return;
    state.inFlight = true;
    let reason;
    try {
      if (!(await active(agent, signal))) return;
      const payload = await hookPayload("Stop", agent);
      if (inactive(agent, signal)) return;
      const latest = assistantResponses.get(agent.session);
      if (latest?.turn === turn) payload.response = latest.text;
      const stdout = await runner.run("Stop", payload, {
        signal,
        owner: agent,
      });
      reason = stopReason(decodeOutput(stdout, "Stop"));
    } catch (error) {
      if (!inactive(agent, signal) && !(error instanceof WorkspaceSetupError))
        report(error);
      reason = `OMA stop validation failed: ${error.message}`;
    } finally {
      state.inFlight = false;
    }
    if (!reason || inactive(agent, signal)) return;
    if (state.blocks >= maxStopBlocks) {
      if (!state.warned) {
        state.warned = true;
        report(
          new Error(
            `Stop validation remains unresolved after ${maxStopBlocks} continuation requests: ${reason}`,
          ),
        );
      }
      return;
    }
    state.blocks += 1;
    agent.steer(message(reason));
  });
```

</details>

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · DSH 工作轨迹何时能关联 OMA 会话？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

已准备好的根 DSH 代理创建时尝试给活动 OMA 会话发送一次 boundary 事件，带 DSH 会话标识，可附 DSH_HOME。委派深度大于零时跳过。如果没有活动 OMA 会话，或者所用 CLI 不支持该命令，错误被吸收，随后仍可启用宿主提示。标记尝试的动作在发送前执行，同一代理不会自动重试。因此这里的确存在会话关联的发出端，而且不会把根代理关联扩大到子代理；没有报错不能证明活动会话已留下关联。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/bridge.mjs:107-142](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L107-L142)

根代理标识、一次性尝试、子代理跳过与错误吸收。

<details>
<summary>查看原文（36行）</summary>

```text
  // Tie the active OMA session to this DSH session, so `oma state trajectory`
  // can join the session's events with the DSH log. The session is named in
  // the payload: `--vendor` accepts only OMA's own vendor list. Best effort:
  // with no active OMA session there is nothing to tie it to, and the command
  // fails.
  async function announce(agent, signal) {
    const header = agent.session.header;
    if (announcedAgents.has(agent) || (header.delegationDepth ?? 0) > 0) return;
    announcedAgents.add(agent);
    const vendorSid = header.id ?? agent.id;
    const dshHome = process.env.DSH_HOME?.trim();
    try {
      const cwd = await realpath(header.cwd);
      if (inactive(agent, signal)) return;
      await runner.run(
        "boundary",
        { cwd },
        {
          signal,
          owner: agent,
          args: [
            "state",
            "emit",
            "boundary",
            JSON.stringify({
              reason: "dsh-session",
              toVendor: "dsh",
              toVendorSid: vendorSid,
              ...(dshHome ? { vendorHome: dshHome } : {}),
            }),
          ],
        },
      );
    } catch {
      // No active OMA session, or an older OMA CLI.
    }
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/bridge.mjs:145-159](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L145-L159)

关联尝试之后仍可注入运行提示。

<details>
<summary>查看原文（15行）</summary>

```text
  ctx.on("agent/created", async ({ agent, signal }) => {
    try {
      if (!(await active(agent, signal))) return;
      await announce(agent, signal);
      if (inactive(agent, signal) || initializedAgents.has(agent)) return;
      initializedAgents.add(agent);
      agent.inject(
        message(
          `${RUNTIME_NOTE}\nOMA CLI command (argument array): ${JSON.stringify(runner.invocation())}. Use this command for OMA instructions instead of assuming a global oma executable.`,
        ),
      );
    } catch (error) {
      if (!inactive(agent, signal) && !(error instanceof WorkspaceSetupError))
        report(error);
    }
```

</details>

**依据 3 · 作者声明**：[integrations/dsh/README.md:106-111](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/README.md#L106-L111)

作者描述日志轨迹的预期联结和无活动会话边界。

```text
When an OMA session is active, a root agent records its DSH session id (and
`DSH_HOME`, when set) on that session as a `boundary` event. `oma state
trajectory` uses it to join the session's events with the DSH session log, so
DSH turns, tool calls, and token usage appear in the trajectory. With no active
OMA session there is nothing to attach to and nothing is recorded. Subagents
are not recorded; their work lives in separate DSH sessions.
```

#### 缺口

- 同版本 OMA CLI 的实际轨迹联结未运行
  **影响**：不能推断 token 轨迹的覆盖或费用准确度
  **进一步探讨**：对照有无活动 OMA 会话时的轨迹输出

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 如何评估一条任务的试用价值并退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已有 OMA 规则的 DSH 开发者可对临时项目副本上的有测试文件改动做一轮比较。固定同一规则与输入，分别手动运行 OMA 和让钩子自动生效，记录拒绝发生时点、误拦、额外等待和实际通过的测试。已有项目可关闭自动初始化以隔离资产准备的影响。若兼容条件不清晰、合法任务持续误拦或无法识别结束时仍未验收，应撤下试用 Web profile 插件并核查工程差异，然后恢复手工校验。

一个可检验的改动是把次数耗尽后的未解决状态同步到回合结果。对照只有日志的当前版本，以多次允许、拒绝和持续失败的同类小任务检验是否减少误判及是否带来不必要的阻塞。若原先告警与测试结果已足以稳定识别，或新状态误标正常任务，则这一改动没有获得支持。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/bridge.mjs:190-197](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L190-L197)

前置运行异常对应可识别的拒绝条件。

```text
      return preDecision(output, execution.arguments) ?? next();
    } catch (error) {
      if (inactive(agent, execution.signal)) return { kind: "cancel" };
      if (!(error instanceof WorkspaceSetupError)) report(error);
      return {
        kind: "deny",
        reason: `OMA hook could not validate this tool: ${error.message}`,
      };
```

**依据 2 · 源码核查**：[integrations/dsh/bridge.mjs:253-267](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/bridge.mjs#L253-L267)

仅日志告警可作为结构状态方案的比较基线。

<details>
<summary>查看原文（15行）</summary>

```text
    if (!reason || inactive(agent, signal)) return;
    if (state.blocks >= maxStopBlocks) {
      if (!state.warned) {
        state.warned = true;
        report(
          new Error(
            `Stop validation remains unresolved after ${maxStopBlocks} continuation requests: ${reason}`,
          ),
        );
      }
      return;
    }
    state.blocks += 1;
    agent.steer(message(reason));
  });
```

</details>

**依据 3 · 作者声明**：[integrations/dsh/README.md:49-53](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/README.md#L49-L53)

作者说明移除 Web profile 插件的操作。

````text
To remove it:

```sh
dsh plugin --profile web remove dsh-plugin-oma
```
````

**依据 4 · 作者声明**：[integrations/dsh/README.md:128-144](https://github.com/first-fluke/oh-my-agent/blob/f56733e022245f9bdb6350e4e77e71a77416cf90/integrations/dsh/README.md#L128-L144)

关闭自动初始化的配置及作用。

<details>
<summary>查看原文（17行）</summary>

````text
Override the `oma` row through your profile's `cordis.patch.yml`:

```yaml
- id: oma
  config:
    autoSetup: true
    setupTimeoutMs: 120000
    timeoutMs: 10000
    maxOutputBytes: 262144
    maxInputBytes: 4194304
    maxStopBlocks: 2
```

Set `autoSetup: false` to enable the plugin only in projects you have already
initialized with `.agents/oma-config.yaml` or `.agents/oma-config.cue`. With
that setting, uninitialized workspaces are left alone. `setupTimeoutMs` limits
automatic setup separately from the per-hook `timeoutMs`.
````

</details>

#### 缺口

- 同等任务的误拦、人工成本和测试通过率未知
  **影响**：无法声称提升验收率或节约时间
  **进一步探讨**：先做有限的可回滚任务对照

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
