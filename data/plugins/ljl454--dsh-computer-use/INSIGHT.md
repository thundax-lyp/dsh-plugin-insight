# dsh-computer-use

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d9018b7](https://github.com/LJL454/dsh-computer-use/tree/d9018b722c63d98de7be970a15c30039887ef4cc)

<!-- BEGIN META -->
[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LJL454/dsh-computer-use) [![npm 30d 2,306](https://img.shields.io/static/v1?label=npm+30d&message=2%2C306&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-ljl454) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-computer-use-ljl454)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中提供 Windows 桌面与浏览器观察、应用会话和桌面输入控制。

> **亮点**：把授权范围、观察帧与应用运行环境接到 DSH 会话，帮助读者区分看到什么与已发送什么。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：启用会话、取得截图或发出审批均不是完成标志；环境未就绪、帧过期和目标变化需要独立处理。[Q02](#research-q02)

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
  - [Q01 · 授权 Windows 测试时可在 DSH 同时核对什么？](#detail-section-11)
  - [Q02 · 从会话授权到窗口动作之间还有哪些独立门槛？](#detail-section-12)
  - [Q03 · 有多少试用可在不发送输入的情况下验证？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：Windows GUI 测试人员可以在 DSH 中核对获准测试窗口的截图和会话归属。[Q01](#research-q01)

普通桌面和独立浏览器可人工检查；本包增加会话内的观察、目标标识与控制状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 窗口与截图 | 核对测试目标与视觉画面 | 依赖匹配 Windows 和已获准会话 |
| 应用和浏览器模式 | 区分浏览器与子会话应用 | 实际后台 readiness 独立 |
| 动作审批 | 在指定条件下确认对应输入 | 以当前会话和目标为准 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 受控 Windows 与匹配宿主 | 是 | 下载与装配原生工具 | 用原生桌面 |
| 已许可的临时会话 | 试用必需 | 确定当前测试目标 | 停止 |
| 可用后台执行器 | 对应模式才需 | 确认应用目标环境 | 仅保留观察与人工核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 打开已授权的无敏感测试窗口 | 知晓实际标题和任务 |
| 观察 | 核对插件界面与实际目标 | 保持只读 |
| 退出 | 停止测试工具会话 | 核对状态和资源 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 原生组件与宿主资源未知 | 核对版本和目标 | 未执行 |
| 持续 | 截图与渲染成本未知 | 检查目标和授权 | 节时未测 |
| 恢复 | 进程开销未知 | 查退出状态 | 不补发 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目标观察 | 截图、帧与会话接线 | 真实窗口一致性 |
| 审批 | 票据与动作绑定 | Windows 运行边界 |
| 回退 | 浏览器通道有释放 | 端到端停止效果 |

> **思考**：启用会话、取得截图或发出审批均不是完成标志；环境未就绪、帧过期和目标变化需要独立处理。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把授权范围、观察帧与应用运行环境接到 DSH 会话，帮助读者区分看到什么与已发送什么。[Q01](#research-q01) [Q02](#research-q02)

会话拒绝有明确的未派发结果，帧事务和审批只接受匹配的当前对象。应用后台 readiness 独立于其他模式。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

启用会话、取得截图或发出审批均不是完成标志；环境未就绪、帧过期和目标变化需要独立处理。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离的 Windows profile 中只观察一个获准的无敏感测试窗口。发现目标或退出状态无法确认时返回原生桌面。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 DSH 接线、帧与审批限制。Windows 真实宿主与使用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、client.js、index.js、README.md、internal/child-session-readiness.mjs、internal/approval-store.mjs、internal/action-decision.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 装配、客户端观察、授权和帧绑定、后台 readiness。未执行目标代码、授权登录或操作桌面，不验证全部子应用。
- 下一步：用合成窗口核查只读观察、拒绝和退出，实际鼠标键盘及远程操作另行验收。[Q03](#research-q03)

**分析版本**

- **仓库**：[LJL454/dsh-computer-use](https://github.com/LJL454/dsh-computer-use)
- **版本号**：3.1.1（[固定提交 d9018b7](https://github.com/LJL454/dsh-computer-use/tree/d9018b722c63d98de7be970a15c30039887ef4cc)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用可见窗口身份、环境和阶段报告验证是否减少错页或重复操作。未验证。[Q03](#research-q03)

用合成窗口核查只读观察、拒绝和退出，实际鼠标键盘及远程操作另行验收。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 4179 | — | — | 65211 |
| .mjs | source | 339 | 84919 | 65586 | 15092 | — |
| .js | source | 6 | 16464 | 12699 | 3256 | — |
| .mjs | example | 1 | 13 | 10 | 3 | — |
| .mjs | test | 10 | 1770 | 1380 | 247 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/LJL454/dsh-computer-use/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/LJL454/dsh-computer-use/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)

暂未获取：近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Windows 临时测试中的观察、目标和输入授权怎样分别验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 授权 Windows 测试时可在 DSH 同时核对什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在测试 GUI 或自有浏览器页面的开发者，可以让 DSH 观察窗口并核对一张实际截图及任务归属。普通桌面手工检查同样可完成内容验收，但跨窗口时要人工记下当前目标；独立浏览器自动化适用于网页，不能直接解释桌面 GUI 控件。本包的增量是把桌面和浏览器工具与会话内开关和观察入口放进同一宿主。Cordis 挂载命中实际包名，客户端设置和当前会话的审批栏分别注册。成功标准是截图来自已批准环境且与预期窗口一致，工具可见性不能证明启动和截图已成功。稿件以源码检查界定，不使用真实桌面。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:18-25](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/cordis.patch.yml#L18-L25)

作为 DSH 根包插入独立会话入口。

```text
- insert:
    - id: ljl454-computer-use
      name: 'dsh-computer-use-ljl454'
      config:
        # Computer control stays off until the user flips the 电脑操作 chip, per
        # Session. Set this to true only on a machine where every Session is
        # allowed to drive the mouse and keyboard without asking.
        defaultEnabled: false
```

**依据 2 · 源码核查**：[client.js:4625-4645](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/client.js#L4625-L4645)

界面确实装配设置、会话开关与审批。

<details>
<summary>查看原文（21行）</summary>

```text
        ctx.slots.inject('settings.section', () => ctx.slots.register(
          { name: 'settings.section', id: 'computer-use-settings', order: 30, label: () => '电脑控制插件' },
          ComputerUseSettings,
        ));
        // 合成器上**只留「电脑操作」**这一个芯片：它是本次会话的开关（开/关能力）。
        // 持久偏好放在插件设置，当前会话的诊断继续从「详情」打开。
        // Deliberately not wrapped in ctx.effect: slots.inject already runs the
        // callback inside its own effect, waits until the slot is actually
        // declared, and re-runs it whenever that declaration changes epochs. The
        // callback returns the registration disposer, which is what it expects.
        ctx.slots.inject('conversation.input.left', () => ctx.slots.register(
          { name: 'conversation.input.left', id: 'computer-use', order: 40, label: LABEL },
          ComputerUseChip,
        ));
        ctx.slots.inject('conversation.input.dock', () => ctx.slots.register(
          { name: 'conversation.input.dock', id: 'computer-use-foreground', order: 40, inject: sid => ({ slotSessionId: sid }) },
          props => {
            const sid = props?.sessionId || props?.slotSessionId || props?.session?.id || '';
            return React.createElement(ForegroundApprovalPanel, { key: sid, sessionId: sid });
          },
        ));
```

</details>

**依据 3 · 源码核查**：[index.js:7325-7329](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/index.js#L7325-L7329)

应用工具实际进入宿主工具表。

```text
  });
  if (typeof ctx.tools?.register === 'function') {
    backgroundAppTool = defineGatedTracedTool(createAppSessionTool({ appSessions: appSessionsWired, modes, taskIdOf, ops: environmentOpsWired, stepRunner: runStep, resolveGuest, readiness: childSessionReadiness }));
    safeRegister(backgroundAppTool);
  }
```

**依据 4 · 作者声明**：[README.md:5-15](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/README.md#L5-L15)

作者界定三个操作环境及后台条件。

<details>
<summary>查看原文（11行）</summary>

```text
## 3.1.1 应用后台配置与弹窗防遮挡

应用后台未就绪时，「后台自动」继续以无头浏览器处理网页，桌面写入经主桌面审批。在「设置 → 电脑控制插件 → 常规与权限」可检测和配置应用后台。子会话守卫在应用任务期间处理遮挡目标窗口的异进程弹窗，人工接管时暂停。

## 3.1.0 后台应用光标和版本检查

默认执行模式为「后台（自动）」。网页使用无头浏览器并在宿主侧栏查看。已接入的 Windows 应用通过 computer_app_session 在本机独立子会话启动，由任务栏查看器观察。画图与记事本使用同一套窗口身份核对、通用键鼠和人工接管，IDLE 使用专用文本输入、保存和交付。

后台应用自动登录子会话失败时，插件会弹出 Windows 登录窗口。请在 Windows 安全中心输入账户凭据，登录成功后，当前任务会接着打开原应用。关闭登录窗口可取消这次启动。

启用和连接由随包发布的原生启动器执行。开关关闭时，启动器在 Windows 授权允许时临时启用，连接器界面运行于不可见桌面。任务结束、显式关闭、停止或宿主释放时，注销由此任务新建的子会话并恢复开关。已有子会话按借用处理。需要主桌面的独立动作需在当前 agent 对话中取得批准。
```

</details>

#### 缺口

- 未运行 Windows DSH 或读取真实桌面，实际截图和前后台目标未验证。
  **影响**：源代码只能说明操作路径与责任分工。
  **进一步探讨**：先使用合成窗口与无敏感图片在隔离 Windows profile 核对目标。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 从会话授权到窗口动作之间还有哪些独立门槛？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

当前会话要有操作授权，入口对不支持的平台和缺失授权返回输入尚未派发。后台自动模式的应用能力看 readiness，未就绪时不会被当作可用的独立子会话；作者说明浏览器背景模式和前台控制仍可各自使用。带当前帧的事务再次核对帧权、目标窗口和附着尺寸；不能核对时要求重新观察。需审批的动作其票据会核对会话、轮次、意图和已消费状态，交给用户时不会由该决策直接派发。框架可以产生动作前拒绝与动作后结果两种证据，不能用授权或观察成功推断目标操作已完成，任何其他工具入口仍需独立判断。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2270-2288](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/index.js#L2270-L2288)

授予门槛在派发前并可报告未发送。

<details>
<summary>查看原文（19行）</summary>

```text
  function requireGrant(exec) {
    // B8: a refusal here happens **before any input**, so it is structurally `not_sent`.
    // The bracketed code in the message is for a human; `code`/`delivery` on the error object are
    // what the evidence table reads. The old shape carried only the message, so a gate refusal was
    // recorded as "a failure with an unknown delivery" - worse than not recording it at all.
    const refuse = (code, message) => {
      const error = new Error(`[${code}] ${message}`);
      error.code = code;
      error.delivery = 'not_sent';
      return error;
    };
    if (!SUPPORTED) {
      throw refuse('UNSUPPORTED_PLATFORM', UNSUPPORTED_REASON);
    }
    sessions.remember(exec?.agent?.session);
    const lineage = lineageFor(exec?.agent?.session?.id);
    const code = grantFailure(lineage);
    if (code !== null) {
      visibility.sync(exec?.agent);
```

</details>

**依据 2 · 源码核查**：[internal/child-session-readiness.mjs:13-26](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/internal/child-session-readiness.mjs#L13-L26)

后台可用状态与前台回退是独立判断。

<details>
<summary>查看原文（14行）</summary>

```text
export function appBackgroundStatus(report) {
  if (!report?.ok || !report.supportedByBuild || !report.mstscaxPresent || !report.isInteractive) return 'unsupported';
  if (report.termServiceStatus === 'Unavailable' || report.termServiceStartType === 'Unknown') return 'unsupported';
  if (!report.childSessionsEnabled || report.termServiceStartType === 'Disabled') return 'needs_setup';
  return report.isElevated || report.brokerRunning ? 'ready' : 'needs_admin_restart';
}

export function shouldAdvertiseAppBackground(mode, status) {
  return mode === 'app-background' || (mode === 'background' && status === 'ready');
}

export function shouldUseForegroundFallback(mode, status, activeChild) {
  return mode === 'background' && status !== 'ready' && !activeChild;
}
```

</details>

**依据 3 · 源码核查**：[index.js:2455-2472](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/index.js#L2455-L2472)

帧事务需核对当前目标和几何信息。

<details>
<summary>查看原文（18行）</summary>

```text
  async function dispatchFrameAction(exec, { frameId, hwnd, action, points, argsFor, prepareOnly = false }) {
    const capabilities = Array.isArray(backend?.info?.capabilities) ? backend.info.capabilities : [];
    if (capabilities.includes('writer.frame-transaction.v1') !== true) {if(registryMode==='host')return {ok:false,code:'FEATURE_UNSUPPORTED',reason:'host frames require v5 transactions'};return null;}
    const session = sessionKey(exec?.agent?.session?.id);
    const generation = String(backend?.info?.generation ?? '');
    const token = hostFrames.tokenFor(frameId);
    const refuse = (code, reason, extra = {}) => ({ ok: false, code, reason, ...extra });
    if (token === '') return refuse('TOKEN_UNKNOWN','this frame has no committed host authority; observe again');
    const authority = hostFrames.authorize({ token, session, generation, hwnd: Number(hwnd ?? 0), forAction: true });
    if (authority.ok !== true) return refuse(authority.code, authority.reason);
    const descriptor = authority.descriptor ?? null;
    const attached = descriptor?.attachedSizePx ?? null;
    if (attached === null || !(Number(attached.width) > 0) || !(Number(attached.height) > 0)) {
      return refuse('MAPPING_UNKNOWN', 'this frame has no attachment size, so no point in it can be placed on the desktop');
    }
    if (!Array.isArray(points) || points.length === 0) {
      return refuse('POINT_INVALID', 'a frame action needs at least one point in the image');
    }
```

</details>

**依据 4 · 源码核查**：[internal/approval-store.mjs:170-189](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/internal/approval-store.mjs#L170-L189)

一次性票据校验成功条件。

<details>
<summary>查看原文（20行）</summary>

```text
  function consume({ ticketId = '', intent = null, sessionId = '', turnId = null, epochs = {} } = {}) {
    const ticket = tickets.get(String(ticketId));
    if (ticket === undefined) return { ok: false, code: 'APPROVAL_UNKNOWN_TICKET', reason: `no ticket ${String(ticketId)}` };
    if (verifyReceipt && !verifyReceipt(ticket.receipt, { sessionId: ticket.ownerSession, pendingActionId: ticket.pendingActionId, actionHash: ticket.actionHash, epochs: { authEpoch: ticket.authEpoch, policyVersion: ticket.policyVersion, registryEpoch: ticket.registryEpoch } })) return { ok: false, code: 'APPROVAL_AUTHORITY_REQUIRED', reason: 'the host approval receipt cannot be verified' };
    if (ticket.consumedAt !== null) {
      return { ok: false, code: 'APPROVAL_TICKET_CONSUMED', reason: `that ticket was already used at ${new Date(ticket.consumedAt).toISOString()}` };
    }
    if (ticket.expiresAt <= now()) {
      return { ok: false, code: 'APPROVAL_TICKET_EXPIRED', reason: 'that ticket expired before it was presented' };
    }
    if (ticket.ownerSession !== String(sessionId ?? '')) {
      return { ok: false, code: 'APPROVAL_OWNER_CHANGED', reason: 'that ticket belongs to a different session' };
    }
    const askingTurn = turnId === null || turnId === undefined ? null : String(turnId);
    if (ticket.originTurnId !== askingTurn && ticket.resumeLinkId === null) {
      return { ok: false, code: 'APPROVAL_TURN_CHANGED', reason: `that ticket was approved in turn ${String(ticket.originTurnId)} and is being presented in ${String(askingTurn)}; continuing across turns needs a host-verified resume link` };
    }
    if (intent === null || intent?.actionHash !== ticket.actionHash) {
      return { ok: false, code: 'APPROVAL_ACTION_CHANGED', reason: 'the action being dispatched is not the action that was approved (its parameters or target changed)' };
    }
```

</details>

**依据 5 · 源码核查**：[internal/action-decision.mjs:200-220](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/internal/action-decision.mjs#L200-L220)

审批与交还用户的不同决定。

<details>
<summary>查看原文（21行）</summary>

```text
export function decideAction({ decision = 'auto', kind = 'write', hasPreapproval = false, hasTicket = false } = {}) {
  const chosen = ACTION_DECISIONS.includes(String(decision)) ? String(decision) : 'auto';
  if (String(kind) === 'read') {
    // 读是观察，不是动作：给它发票只会让"看一眼"也变成申请流程。
    return { proceed: true, needs: 'none', code: 'ACTION_AUTO', reason: 'reads are observations; the four action decisions do not gate them' };
  }
  if (chosen === 'auto') {
    return { proceed: true, needs: 'none', code: 'ACTION_AUTO', reason: 'actionDecision is "auto": ordinary checks apply and no ticket is needed' };
  }
  if (chosen === 'confirm') {
    return hasTicket
      ? { proceed: true, needs: 'none', code: 'ACTION_TICKET_OK', reason: 'a one-shot ticket bound to this exact action was consumed' }
      : { proceed: false, needs: 'ticket', code: 'APPROVAL_PENDING', reason: 'actionDecision is "confirm": this exact action needs one approval before anything is dispatched' };
  }
  if (chosen === 'preapprovable') {
    if (hasTicket) return { proceed: true, needs: 'none', code: 'ACTION_TICKET_OK', reason: 'a one-shot ticket for this exact action was presented' };
    if (hasPreapproval) return { proceed: true, needs: 'none', code: 'ACTION_PREAPPROVED', reason: 'a live preapproval covers this action and scope' };
    return { proceed: false, needs: 'preapproval', code: 'APPROVAL_REQUIRED', reason: 'actionDecision is "preapprovable": ask for a scope approval (object, actions, expiry, count) before this runs' };
  }
  // handoff：模型不派发，由用户自己做，然后重新观察。这是四档里唯一"不是等待"的一档。
  return { proceed: false, needs: 'handoff', code: 'HANDOFF_REQUIRED', reason: 'actionDecision is "handoff": this action is the user\'s to perform; nothing is dispatched and the next step is to look again afterwards' };
```

</details>

#### 缺口

- 没有 Windows 真实进程、应用后台、跨窗口审批或停止结果。
  **影响**：无法确认平台版本、驱动和权限条件下的可靠性。
  **进一步探讨**：用本机隔离样本模拟拒绝和退出，仅对照状态与派发计数。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 有多少试用可在不发送输入的情况下验证？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已掌握本机 Windows 测试环境的人，可打开一个无敏感内容的普通窗口，仅验证观察图像及实际标题与当前会话一致。首次成本包括匹配宿主和原生组件、了解平台配置；持续成本包括截图、渲染和人工授权；失败恢复应停止当前工具会话，再以系统窗口和会话状态独立核对，无已知授权动作时不补发。可试验在观察结果同时显示窗口身份、环境与阶段，比较仅给截图与给明确结果标记两组的错页风险和等待时间。如果不能降低识别错误，或增加额外隐私暴露，就保留普通截图和人工检查。未实施此设计。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:39-53](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/package.json#L39-L53)

实际支持声明范围。

<details>
<summary>查看原文（15行）</summary>

```text
    "manifestVersion": 1,
    "compatibility": {
      "dsh": ">=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-rc.1 <0.3.0-0",
      "node": ">=20",
      "systems": [
        "win32"
      ],
      "profiles": [
        "desktop"
      ],
      "dshReleases": {
        "0.2.1-rc.1": "unknown",
        "0.2.1-rc.2": "compatible",
        "0.2.1-rc.3": "compatible",
        "0.2.2-rc.5": "compatible"
```

</details>

**依据 2 · 源码核查**：[index.js:7126-7140](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/index.js#L7126-L7140)

停止时释放会话与浏览器通道。

<details>
<summary>查看原文（15行）</summary>

```text
  /** Tear down every browser session of one session id (a stopped session keeps no channel).
   * @returns how many channels were closed.
   */
  function disposeBrowserSessionsFor(sessionKey, keepRecord = false) {
    if (!keepRecord) managedBrowsers.delete(String(sessionKey));
    let closed = 0;
    for (const [key, entry] of browserSessions) {
      if (!key.startsWith(`${sessionKey}|`)) continue;
      entry.detachEvents?.();
      // `dispose()` 现在返回"恢复会话改过的外部状态"的 promise（方案 P2-5 的恢复栈）。这里不等它：
      // 调用点是同步的，而恢复是幂等的、失败也只记录。但**必须**挂一个 catch——否则一次失败的恢复
      // 会变成 unhandled rejection，把真正的原因埋掉。
      Promise.resolve(entry.session.dispose()).catch(() => {});
      entry.connection.close('the session was disposed', 'CDP_SESSION_DISPOSED');
      browserSessions.delete(key);
```

</details>

**依据 3 · 源码核查**：[index.js:2458-2472](https://github.com/LJL454/dsh-computer-use/blob/d9018b722c63d98de7be970a15c30039887ef4cc/index.js#L2458-L2472)

窗口与帧状态可用于确认当前目标。

<details>
<summary>查看原文（15行）</summary>

```text
    const session = sessionKey(exec?.agent?.session?.id);
    const generation = String(backend?.info?.generation ?? '');
    const token = hostFrames.tokenFor(frameId);
    const refuse = (code, reason, extra = {}) => ({ ok: false, code, reason, ...extra });
    if (token === '') return refuse('TOKEN_UNKNOWN','this frame has no committed host authority; observe again');
    const authority = hostFrames.authorize({ token, session, generation, hwnd: Number(hwnd ?? 0), forAction: true });
    if (authority.ok !== true) return refuse(authority.code, authority.reason);
    const descriptor = authority.descriptor ?? null;
    const attached = descriptor?.attachedSizePx ?? null;
    if (attached === null || !(Number(attached.width) > 0) || !(Number(attached.height) > 0)) {
      return refuse('MAPPING_UNKNOWN', 'this frame has no attachment size, so no point in it can be placed on the desktop');
    }
    if (!Array.isArray(points) || points.length === 0) {
      return refuse('POINT_INVALID', 'a frame action needs at least one point in the image');
    }
```

</details>

#### 缺口

- 缺少真实部署与人工接手、停止耗时。
  **影响**：当前试用结论只覆盖受控观察，不覆盖生产桌面自动执行。
  **进一步探讨**：用同一测试窗口分别收集原生和插件观察状态，再核对关闭与退出。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
