# DSH Overdrive Gateway Core

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[b551e3d](https://github.com/temotee2103/dsh-overdrive/tree/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/temotee2103/dsh-overdrive) [![npm 30d 1,292](https://img.shields.io/static/v1?label=npm+30d&message=1%2C292&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-overdrive/gateway-core) [![最新发布 2026-09-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-overdrive/gateway-core)
<!-- END META -->

> **功能**：在 DeepSeek Harness 宿主内桥接消息渠道、会话和用户审批。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 支持两种宿主连接和结构化的会话提交与审批过渡。

> **主要限制**：[Q02](#research-q02) 提交确认不能证明模型已完成或消息已被对端接收。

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
  - [Q01 · 它如何把渠道接到真实宿主，和仓库根有什么区别？](#detail-section-11)
  - [Q02 · 发送收到确认和审批通过各能证明什么？](#detail-section-12)
  - [Q03 · 可信身份、运行成本和退出如何独立检查？](#detail-section-13)
  - [Q04 · 如何验证跨渠道衔接有可观察的好处？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH 会话且能独立授权消息渠道的开发者，希望在离开主界面后提交任务并核对其落点。实际可装配的是 gateway-core 子包，补丁指向它的宿主入口，根仓库还含外部网关等代码。宿主入口可启动进程内 Telegram，或者在具备另一组配置后启动外部网关所用的协议端。两种条件分别判断，不能以一条已启动日志推断另一条路径可用。与手工从聊天复制到 DSH 相比，插件增加实时提交和反馈，但要求确认目标渠道、宿主会话和真正交付结果。

人工把已获授权的测试消息带回原宿主并独立复核会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 宿主消息桥接 | 把渠道关联到会话 | 需要已授权的账号和启用形态 |
| 审批转发 | 等待用户处理候选请求 | 接收或结束不能替代业务验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH agents | 必需 | 会话运行和消息衔接 | 宿主服务缺失不能加载 |
| 受批准的渠道 | 按路径必需 | 接收外部消息与回执 | 未配置保持禁用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核对使用形态及受控账号 | 明确只启用预期模式 |
| 查看 | 对照合成消息和目标宿主会话 | 核对接收和会话身份 |
| 退出 | 停用并回读连接、会话和审批 | 状态未知则不重复发送 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与外部渠道 | 检查身份、工作区及停止手段 | 未测 |
| 持续 | 消息与模型调用 | 确认目标与外部传输 | 费用未测 |
| 恢复 | 释放服务和等待项 | 核对原始会话 | 未知不能盲重发 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 消息桥接 | 两种真实宿主接线 | 真实投递未证实 |
| 取消和到期 | 处理待决审批 | 已有副作用不由它撤销 |

> **思考**：[Q02](#research-q02) 提交确认不能证明模型已完成或消息已被对端接收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 支持两种宿主连接和结构化的会话提交与审批过渡。

[Q02](#research-q02) 待决审批、普通提交与渠道交付分开解释。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 提交确认不能证明模型已完成或消息已被对端接收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察无副作用且不含敏感资料的合成消息。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持上述接线。运行结果、采用效果与假设仍待验证。

- 已检查：作者 README、包清单、源码路径 packages/gateway-core/package.json、packages/gateway-core/cordis.patch.yml、packages/gateway-core/src/index.ts、packages/gateway-core/src/bridge.ts 及固定范围 inventory；组件：packages/gateway-core。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定提交中所列源码、宿主补丁及包清单。
- 下一步：仅检查固定源码。未执行目标插件、真实宿主或外部请求。用同一合成问题比较人工转贴与插件交给宿主。核对实际会话、收到的文本、正确反馈及退出所需的总用时。待验证假设是把收到确认、宿主执行与渠道投递三种状态并列呈现会减少重复提交。若会话归属不清、断连后无法分辨是否已转交，或原宿主反而更快，立即退回现有界面。试用场景不包含执行有副作用的工具。

**分析版本**

- **仓库**：[temotee2103/dsh-overdrive](https://github.com/temotee2103/dsh-overdrive)
- **版本号**：0.2.1（[固定提交 b551e3d](https://github.com/temotee2103/dsh-overdrive/tree/b551e3d1f91230108901aa644ae1960156a9712f)）
- **版本日期**：2026-09-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 分列提交、执行及投递回执可能降低错误重发。

仅检查固定源码。未执行目标插件、真实宿主或外部请求。用同一合成问题比较人工转贴与插件交给宿主。核对实际会话、收到的文本、正确反馈及退出所需的总用时。待验证假设是把收到确认、宿主执行与渠道投递三种状态并列呈现会减少重复提交。若会话归属不清、断连后无法分辨是否已转交，或原宿主反而更快，立即退回现有界面。试用场景不包含执行有副作用的工具。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 11 | 1616 | 1330 | 178 | — |
| .ts | test | 10 | 1290 | 1139 | 54 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/temotee2103/dsh-overdrive/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/temotee2103/dsh-overdrive/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/temotee2103/dsh-overdrive/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查已获准的 DSH 使用者能否从第二个消息渠道提交与追踪合成会话，以及如何解释审批、超时与退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 它如何把渠道接到真实宿主，和仓库根有什么区别？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有 DSH 会话且能独立授权消息渠道的开发者，希望在离开主界面后提交任务并核对其落点。实际可装配的是 gateway-core 子包，补丁指向它的宿主入口，根仓库还含外部网关等代码。宿主入口可启动进程内 Telegram，或者在具备另一组配置后启动外部网关所用的协议端。两种条件分别判断，不能以一条已启动日志推断另一条路径可用。与手工从聊天复制到 DSH 相比，插件增加实时提交和反馈，但要求确认目标渠道、宿主会话和真正交付结果。

#### 证据与依据

**依据 1 · 源码核查**：[packages/gateway-core/package.json:5-16](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/package.json#L5-L16)

发布主入口与补丁归属子包。

<details>
<summary>查看原文（12行）</summary>

```text
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "files": [
    "dist",
    "cordis.patch.yml"
  ],
```

</details>

**依据 2 · 源码核查**：[packages/gateway-core/cordis.patch.yml:11-14](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/cordis.patch.yml#L11-L14)

补丁插入所选模块。

```text
- insert:
    - id: overdrive-gateway-core
      name: '@dsh-overdrive/gateway-core'
      config:
```

**依据 3 · 源码核查**：[packages/gateway-core/src/index.ts:151-184](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/src/index.ts#L151-L184)

原生模式和协议桥有不同条件。

<details>
<summary>查看原文（34行）</summary>

```text
  const telegram = resolveTelegramOptions({ ui: uiSettings, config: rawConfig, env: process.env });
  if (telegram) {
    startNativeTelegram(ctx, rawConfig, {
      telegram,
      sessionPrefix,
      cwd,
      reminderTimers,
      onStart: (p) => {
        native.push(p);
        console.log('[dsh-overdrive-gateway-core] telegram 原生桥接已启动（进程内，无外部 gateway）');
      },
      onStop: (stop) => stopFns.push(stop),
    });
  }

  // —— 旧模式：外部 gateway 的协议服务端（仅当显式配置 token）——
  const token = rawConfig.token ?? process.env.DSH_OVERDRIVE_TOKEN;
  let server: ProtocolServer | undefined;
  let ready: Promise<{ port: number }> | undefined;
  let bridge: DshBridge | undefined;
  if (token) {
    const port = rawConfig.port ?? 3192;
    const approvalTimeoutMs = rawConfig.approvalTimeoutMs ?? 120_000;
    const handlers = {} as ProtocolHandlers;
    server = new ProtocolServer({ token, handlers, version: '0.1.0' });
    const runtime = createDshRuntime(ctx, { cwd, sessionPrefix, model: rawConfig.model });
    bridge = new DshBridge(server, runtime, { approvalTimeoutMs, cwd });
    Object.assign(handlers, bridge.handlers());
    bridge.start();
    ready = server.listen(port).then((p) => ({ port: p }));
    stopFns.push(() => {
      bridge?.dispose();
      void server?.close();
    });
```

</details>

#### 缺口

- 未实测两种路由或发行物
  **影响**：不知道配置和版本组合能否稳定接线
  **进一步探讨**：仅在独立 profile 使用一个明确批准的渠道验证

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 发送收到确认和审批通过各能证明什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

外部协议的普通消息从平台、渠道和用户标识定位会话，交给 Agent 的后续消息入口后返回运行标识。它没有在该方法等待模型完成或外部渠道投递。审批另用请求对象跟踪待决状态，收到结果后消费，超过等待时限进入拒绝，运行中止会标取消。审批结果仅说明该次决策，不能证明任务结果，也不能据此推断先前已发生的操作被撤销。应对原始会话、运行反馈、审批回执与最终结果分别核对。

#### 证据与依据

**依据 1 · 源码核查**：[packages/gateway-core/src/bridge.ts:177-195](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/src/bridge.ts#L177-L195)

普通消息先提交，审批单独完成并移除等待项。

<details>
<summary>查看原文（19行）</summary>

```text
  handlers(): ProtocolHandlers {
    return {
      upsertSession: async ({ platform, channel, user }) => {
        await this.runtime.ensureAgent(toDshSessionId(platform, channel, user));
        return { sessionId: sessionKey(platform, channel, user) };
      },
      sendMessage: async (protocolSessionId, req) => {
        const { platform, channel, user } = parseSessionKey(protocolSessionId);
        const agent = await this.runtime.ensureAgent(toDshSessionId(platform, channel, user));
        agent.followup(await this.runtime.buildUserMessage(req.text, req.media));
        return { runId: `${Date.now()}` };
      },
      resolveApproval: async (reqId, decision) => {
        const pending = this.pendings.get(reqId);
        if (!pending) return { ok: false };
        clearTimeout(pending.timeout);
        this.pendings.delete(reqId);
        pending.resolve(decision === 'approve' ? 'allowed-once' : 'rejected');
        return { ok: true };
```

</details>

**依据 2 · 源码核查**：[packages/gateway-core/src/bridge.ts:259-286](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/src/bridge.ts#L259-L286)

定时拒绝和中止取消各有状态。

<details>
<summary>查看原文（28行）</summary>

```text
    return new Promise<ApprovalOutcome>((resolve) => {
      const pending: PendingApproval = {
        sessionId,
        resolve,
        timeout: setTimeout(() => {
          this.pendings.delete(reqId);
          resolve('rejected');
        }, this.approvalTimeoutMs),
      };
      pending.timeout.unref?.();
      this.pendings.set(reqId, pending);

      this.server.emit({
        type: 'approval.request',
        sessionId,
        ts: Date.now(),
        reqId,
        summary: `工具 ${req.toolName}${req.reason ? `：${req.reason}` : ''}`,
        timeoutMs: this.approvalTimeoutMs,
      });

      req.signal?.addEventListener('abort', () => {
        const current = this.pendings.get(reqId);
        if (current !== pending) return;
        clearTimeout(pending.timeout);
        this.pendings.delete(reqId);
        resolve('cancelled');
      }, { once: true });
```

</details>

#### 缺口

- 没有丢失回执或退出时的真实对照
  **影响**：未知提交容易被当成失败重发
  **进一步探讨**：合成通知和测试审批分别记录发送、宿主和对端事件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 可信身份、运行成本和退出如何独立检查？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

宿主需要 Agent 服务；Telegram 入口把用户列表和开放模式传给驱动，平台真实身份及宿主部署权限仍需要核对。设置声明重启生效，修改后应回读实际状态。清理走宿主 effect 调用此前登记的各模式停止函数；收到关闭信号不能推定外部已接收的事件或历史也消失。初始需核查渠道授权、宿主版本、真实工作区及可控退出；持续有网络与模型消耗和人工核对；恢复要回原宿主查看任务、待审及已发送消息。没有测得时延或费用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/gateway-core/src/index.ts:129-148](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/src/index.ts#L129-L148)

设置作用域标记重启生效。

<details>
<summary>查看原文（20行）</summary>

```text
  // —— 注册 DSH 设置页命名空间（有 settings 服务才注册；失败仅告警）——
  let settingsRegistered = false;
  let uiSettings: Partial<OverdriveUiSettings> | undefined;
  try {
    const get = (ctx as unknown as { get?: (key: string) => unknown }).get?.bind(ctx);
    const settings = get?.('settings') as
      | { register?: (ns: unknown, schema: unknown, opts?: unknown) => { get?: () => Partial<OverdriveUiSettings> } }
      | undefined;
    if (settings?.register) {
      const scope = settings.register(settingsNamespace(OVERDRIVE_SETTINGS_NAMESPACE), OverdriveUiSettingsSchema, {
        applies: 'restart',
      });
      uiSettings = scope.get?.();
      settingsRegistered = true;
      console.log('[dsh-overdrive-gateway-core] 已注册设置项：DSH 设置 → Plugins → overdrive（保存后重启生效）');
    }
  } catch (error) {
    console.warn(
      `[dsh-overdrive-gateway-core] 设置项注册跳过：${error instanceof Error ? error.message : String(error)}`,
    );
```

</details>

**依据 2 · 源码核查**：[packages/gateway-core/src/index.ts:195-225](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/src/index.ts#L195-L225)

生命周期和渠道驱动的安全条件接线。

<details>
<summary>查看原文（31行）</summary>

```text
    return { native, settingsRegistered, disabled: true as const };
  }

  if (stopFns.length > 0) {
    ctx.effect(() => () => {
      for (const stop of stopFns) stop();
    });
  }

  return { server, ready, bridge, native, settingsRegistered };
}

/** 启动进程内原生 telegram 桥接（含 /remind /trace /help /new /clear 与审批回投）。 */
function startNativeTelegram(
  ctx: Context,
  rawConfig: GatewayCoreConfig,
  opts: {
    telegram: TelegramOverrides;
    sessionPrefix: string;
    cwd?: string;
    reminderTimers: Set<ReturnType<typeof setTimeout>>;
    onStart: (platform: string) => void;
    onStop: (stop: () => void) => void;
  },
): void {
  try {
    const driver = new TelegramNativeDriver({
      token: opts.telegram.token,
      allowedUserIds: opts.telegram.allowedUserIds,
      allowAllUsers: opts.telegram.allowAllUsers,
    });
```

</details>

#### 缺口

- 没有真实权限矩阵和费用数据
  **影响**：不宜用于不可信多租户或不可逆任务
  **进一步探讨**：先确认账号和通道属于测试环境，仅观察不含敏感资料的消息

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证跨渠道衔接有可观察的好处？

**研究主题**：新假设与验证、采用判断

#### 完整回答

用同一合成问题比较人工转贴与插件交给宿主。核对实际会话、收到的文本、正确反馈及退出所需的总用时。待验证假设是把收到确认、宿主执行与渠道投递三种状态并列呈现会减少重复提交。若会话归属不清、断连后无法分辨是否已转交，或原宿主反而更快，立即退回现有界面。试用场景不包含执行有副作用的工具。

#### 证据与依据

**依据 1 · 源码核查**：[packages/gateway-core/src/bridge.ts:177-195](https://github.com/temotee2103/dsh-overdrive/blob/b551e3d1f91230108901aa644ae1960156a9712f/packages/gateway-core/src/bridge.ts#L177-L195)

返回提交和等待决策的契约不同。

<details>
<summary>查看原文（19行）</summary>

```text
  handlers(): ProtocolHandlers {
    return {
      upsertSession: async ({ platform, channel, user }) => {
        await this.runtime.ensureAgent(toDshSessionId(platform, channel, user));
        return { sessionId: sessionKey(platform, channel, user) };
      },
      sendMessage: async (protocolSessionId, req) => {
        const { platform, channel, user } = parseSessionKey(protocolSessionId);
        const agent = await this.runtime.ensureAgent(toDshSessionId(platform, channel, user));
        agent.followup(await this.runtime.buildUserMessage(req.text, req.media));
        return { runId: `${Date.now()}` };
      },
      resolveApproval: async (reqId, decision) => {
        const pending = this.pendings.get(reqId);
        if (!pending) return { ok: false };
        clearTimeout(pending.timeout);
        this.pendings.delete(reqId);
        pending.resolve(decision === 'approve' ? 'allowed-once' : 'rejected');
        return { ok: true };
```

</details>

#### 缺口

- 复核提示的实用性未测
  **影响**：不能主张降低重复提交及人工费用
  **进一步探讨**：统计两条路径的错投、重复数和核对总时

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
