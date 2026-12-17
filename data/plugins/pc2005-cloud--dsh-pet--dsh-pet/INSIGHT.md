# DSH Pet

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[41adc39](https://github.com/PC2005-cloud/dsh-pet/tree/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet)

<!-- BEGIN META -->
[![GitHub ★ 7,285](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C285&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PC2005-cloud/dsh-pet) [![npm 30d 242,718](https://img.shields.io/static/v1?label=npm+30d&message=242%2C718&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet) [![最新发布 2026-12-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet)
<!-- END META -->

> **功能**：在 DSH 中提供桌宠陪伴、工作状态提醒与聊天入口。

> **亮点**：通知保留了触发会话的标识。用户不必仅凭完成文案猜测该打开哪个任务。[Q01](#research-q01)

> **主要限制**：桌面启动进程成功后，用户看到的仍可能是原窗口或其他会话。通知单槽也不能保证逐条送达。[Q02](#research-q02)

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
  - [Q01 · 通知比普通提醒多带来什么？](#detail-section-11)
  - [Q02 · 唤起成功能否证明导航完成？](#detail-section-12)
  - [Q03 · 新笔记接线如何改变采用和退出？](#detail-section-13)
  - [Q04 · 怎样检验误跳？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时跑多个任务时，用户可从桌宠通知请求回到触发提醒的会话。[Q01](#research-q01)

直接查看会话列表能核对全部任务，但需要主动切回。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话提醒 | 请求回到目标会话 | 需要系统权限与导航服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ≥22.12.0 和匹配 DSH | 必需 | 运行宿主 | 清单列 0.2.2-alpha.2、rc.1、rc.5，其他组合未知 |
| 系统通知授权 | 弹窗必需 | 显示提醒 | 不创建通知 |
| uiWorkspace | 跳转必需 | 打开会话 | 可能只聚焦 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户启用测试配置 | 核对通知权限 |
| 触发 | 让两个无敏感任务交错完成 | 检查弹窗归属 |
| 验收 | 点击后检查前台和会话 | 错跳时手动查看列表 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主安装资源 | 配置权限 | 耗时未知 |
| 持续使用 | 轮询与桌面资源 | 核对通知 | 占用未知 |
| 失败恢复 | 日志与本地存储 | 手查任务和残留 | 退出成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 定位 | 标识透传至导航 | 实际命中率 |
| 唤起 | 请求系统启动 | 窗口是否前置 |

> **思考**：桌面启动进程成功后，用户看到的仍可能是原窗口或其他会话。通知单槽也不能保证逐条送达。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：通知保留了触发会话的标识。用户不必仅凭完成文案猜测该打开哪个任务。[Q01](#research-q01)

导航缺失时仍尝试聚焦，两个结果应分别验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

桌面启动进程成功后，用户看到的仍可能是原窗口或其他会话。通知单槽也不能保证逐条送达。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只试非敏感通知，检查控制台输出，漏接或误跳时关提醒并回会话列表。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持导航请求，前台结果及短队列效果未知。

- 已检查：作者 README、包清单、源码路径 dsh-pet/package.json、dsh-pet/cordis.patch.yml、dsh-pet/src/host/index.ts、dsh-pet/src/host/plugin/session-watch.ts、dsh-pet/src/host/plugin/session-notify.ts、dsh-pet/src/client/pet/multi.ts、dsh-pet/src/client/notify.ts、dsh-pet/src/client/app.ts、dsh-pet/src/host/routes/reveal.ts、dsh-pet/src/host/reveal.ts、dsh-pet/src/host/routes/notes.ts、dsh-pet/src/host/note/store.ts 及固定范围 inventory；组件：dsh-pet。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未核实真实系统权限、聊天与天气服务或笔记全流程。
- 下一步：按事件到达顺序对照目标会话、前台窗口与失效提醒。

**分析版本**

- **仓库**：[PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)
- **版本号**：0.4.14（[固定提交 41adc39](https://github.com/PC2005-cloud/dsh-pet/tree/41adc398ee51c7cd966e01f8d97a906c7a363199)）
- **版本日期**：2026-12-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验短时保留待处理会话，并按真实前台和目标会话共同确认，检查是否减少漏接。[Q04](#research-q04)

按事件到达顺序对照目标会话、前台窗口与失效提醒。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 38 | 8361 | 5946 | 2177 | — |
| .md | source | 1 | 7 | — | — | 65 |
| .mjs | source | 15 | 1148 | 784 | 298 | — |
| .mjs | test | 11 | 2083 | 1868 | 123 | — |
| .md | test | 1 | 26 | — | — | 294 |
| .js | test | 1 | 17 | 16 | 0 | — |
| .ts | test | 271 | 45597 | 37571 | 3736 | — |
| .ts | source | 470 | 61045 | 40920 | 16367 | — |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 65](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=65&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 63](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=63&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断多会话用户离开 DSH 后能否通过桌宠提醒回到正确会话。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 通知比普通提醒多带来什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

同时跟进两段任务的用户离开页面时，普通完成提示仍要靠人回忆任务归属。桌宠在监听会话事件时过滤静默轮，按事件决定延后完成通知或构造带会话标识的帧，写入通知区。客户端消费单槽状态，把标识传给通知点击处理。这样可从一次提醒请求返回目标会话，但连续变化可能在读取前覆盖，不能替代逐条任务清单。关闭开关、页面活跃且不允许打扰、权限未获准或通知构造失败都可能没有弹窗。合格提醒应在实测中同时匹配事件与目标，不能只数弹窗。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/package.json:114-129](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/package.json#L114-L129)

声明宿主与客户端。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "compatibility": {
      "dshReleases": {
        "0.2.2-alpha.2": "compatible",
        "0.2.2-rc.1": "compatible",
        "0.2.2-rc.5": "compatible"
      }
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-connection"
      ],
      "platform": "web"
```

</details>

**依据 2 · 源码核查**：[dsh-pet/cordis.patch.yml:24-25](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/cordis.patch.yml#L24-L25)

注册插件。

```text
    - id: dsh-pet
      name: 'dsh-pet'             # 模块名：解析到 lib/index.js
```

**依据 3 · 源码核查**：[dsh-pet/src/host/index.ts:231-242](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/index.ts#L231-L242)

监听接线。

<details>
<summary>查看原文（12行）</summary>

```text
  registerHttpRoute(ctx, httpRoute.handlePetRoute);

  registerSessionWatch({
    ctx,
    isAutomationSilent: () => readAllConfig(configPaths).main?.automationSilent === true,
    cancelTerminalCleanup,
    lastTodoText,
    lastReplyText,
    notifyActivityTimers,
    publishWorkStatus,
    pushNotifyFrame,
    scheduleCompletionNotify,
```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/host/plugin/session-watch.ts:317-344](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/session-watch.ts#L317-L344)

筛选并携带会话身份。

<details>
<summary>查看原文（28行）</summary>

```text
    const sessionDispose = ctx.on(
      'session/event',
      // eslint-disable-next-line @typescript-eslint/no-explicit-any -- session/event 载荷无公开类型，any 只用于接收，函数内立刻交给 shouldNotifySession / reduceNotifyFrame 推导
      (session: any, event: any) => {
        // 会话门（issue #82）：子代理 / 委派会话不发通知——你等的是父对话，不是某一路子代理跑完。
        // 判据用 header.origin（不是 parentSession，那会把普通 fork 的主对话一起静音），
        // 判据不可用时放行，绝不把通知整体打哑。详见 notify-events.ts 的 shouldNotifySession。
        if (!shouldNotifySession(session)) return;
        // 自动化轮完全静默：完成、失败、等待一律不推帧。
        if (notifySilentRounds.observe(sessionIdOf(session), event)) return;
        // 回复正文来源：只记最近一段 assistant 文本，供完成通知的正文使用。取不到就不记，
        // 下游回落空正文（宁可少一行字，也不能让通知整体失效）。
        if (event?.type === 'assistant/message') {
          const text = lastAssistantText(event as { type?: string; data?: Record<string, unknown> });
          if (text) lastReplyText.set(sessionIdOf(session), text);
        }
        // 活动门（issue #114）：「对话完成」延迟确认这条会话确实没活了再弹——团队会话里 Lead 的
        // 这一轮结束 ≠ 团队收工，成员还在跑时弹「对话完成」是误报。生成失败/输出截断、权限申请、
        // 用户选择不过这道门，直接放行（理由见 notify-events.ts 的 isCompletionTurnEnd）。
        if (isCompletionTurnEnd(event)) {
          scheduleCompletionNotify(sessionIdOf(session), event);
          return;
        }
        // 非完成收尾（出错 / 输出截断 / 中止）用不到这段正文，一并清掉，免得留到下一次完成。
        if (event?.type === 'turn/end') lastReplyText.delete(sessionIdOf(session));
        const frame = reduceNotifyFrame(event as Parameters<typeof reduceNotifyFrame>[0]);
        // 帧带上「这条通知是哪条会话发出的」：点击时网页据此跳到那条会话（见 withSessionId）
        if (frame) pushNotifyFrame(withSessionId(frame, sessionIdOf(session)));
```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/host/plugin/session-notify.ts:37-39](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/session-notify.ts#L37-L39)

写入通知区。

```text
  const pushNotifyFrame = (frame: HostNotifyFrame): void => {
    state.writeSection('notify', frame);
  };
```

**依据 6 · 源码核查**：[dsh-pet/src/client/pet/multi.ts:254-257](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/pet/multi.ts#L254-L257)

按单槽处理。

```text
          case 'notify':
            // 系统通知：单槽，由 host 决定保留哪一条，内部有开关与权限门。
            notifyFromFrame(leaf.data);
            return;
```

**依据 7 · 源码核查**：[dsh-pet/src/client/notify.ts:156-169](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/notify.ts#L156-L169)

显示前的权限和焦点条件。

<details>
<summary>查看原文（14行）</summary>

```text
  if (!notifyEnabled) return;
  // 开关关着时维持「聚焦不打扰」；打开后照常弹，不再看页面是否活跃。
  if (!shouldRemind(notifyWhenFocused, isPageActive())) return;
  if (typeof Notification === 'undefined' || Notification.permission !== 'granted') return;
  console.log('[dsh-pet] 【弹窗】' + title + (body ? '：' + body : ''));
  try {
    const opts: NotificationOptions = {};
    if (body) opts.body = clip(body);
    if (icon) opts.icon = icon;
    // 点击行为与真实事件通知共用 wireNotificationClick；图标加载失败只降级为无图标，不会关闭弹窗。
    const n = new Notification(title, opts);
    wireNotificationClick(n, sessionId);
  } catch {
    /* 个别桌面壳在构造时抛错：忽略，不打断业务。 */
```

</details>

**依据 8 · 源码核查**：[dsh-pet/src/client/notify.ts:174-181](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/notify.ts#L174-L181)

传递标识。

```text
 * 帧 → toast 并发出；未知帧静默跳过，帧里的 sessionId 一并透传给点击行为。
 * 标题优先用会话名：同一个宿主上可以并行跑多条会话，通知里必须能认出是哪一条回来了。
 */
function toastFrame(frame: NotifyFrame): void {
  const sessionId = typeof frame.sessionId === 'string' ? frame.sessionId : undefined;
  const t = frameToToast(frame, sessionTitleFrom(sessionNavigator, sessionId));
  if (!t) return;
  toast(t.title, t.body, PIC(t.icon), sessionId);
```

#### 缺口

- 相邻事件间隔与丢失比例未测。
  **影响**：不能用于必须送达的提醒。
  **进一步探讨**：用两会话按不同间隔交错完成，比对事件与点击记录。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 唤起成功能否证明导航完成？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

导航和窗口激活彼此独立。点击先请求 uiWorkspace 打开会话，服务缺失时可跳过，同步异常也不妨碍后续聚焦。浏览器分支向宿主请求聚焦，异常静默；桌面分支调用 reveal，宿主路由只转发启动结果。子进程触发 spawn 即算成功，不能证明首实例已在前台，更不能证明异步导航完成。拆开两条路径有助于保留人工找回窗口的机会，移植时仍需平台激活接口和当前会话读数。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/client/app.ts:101-108](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/app.ts#L101-L108)

惰性取导航服务。

```text
      // 系统通知：host 把通知帧写进 /state 的 sections.notify，统一轮询发现变化后弹 toast。
      ctx.effect(
        () =>
          initNotify({
            // 惰性取服务：它可能晚于本插件注册；缺失时退化为只把窗口叫回前台。
            // eslint-disable-next-line @typescript-eslint/no-explicit-any -- DSH 注入服务无静态类型
            openSession: (sessionId: string) => (ctx as any).get?.('uiWorkspace')?.openSession?.(sessionId),
            // 通知标题用会话名：会话列表里那一行的 title；空白会话 / 未命名会话取到空串就返回 undefined。
```

**依据 2 · 源码核查**：[dsh-pet/src/client/notify.ts:123-150](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/notify.ts#L123-L150)

点击、切换与分支。

<details>
<summary>查看原文（28行）</summary>

```text
export function jumpToSession(sessionId?: string): void {
  if (sessionId !== undefined) {
    // 跳转失败（会话已删 / 旧版没有该服务）绝不能连累「把窗口叫回来」那条腿。
    try {
      sessionNavigator?.openSession(sessionId);
    } catch {
      /* 不跳会话而已，继续叫窗口。 */
    }
  }
  window.focus();
  if (!/electron/i.test(navigator.userAgent)) {
    // 浏览器宿主没有激活窗口的权限（Wayland 不给跨应用激活）：交给跑在桌面会话里的宿主进程，
    // 它走 X11 EWMH / KDE KWin 把浏览器窗口叫到前台。失败静默——会话已经切好，不连累点击本身。
    void fetch(ROUTE_PATH + '/focus-browser', { method: 'POST' }).catch(() => {});
    return;
  }
  // 叫窗口走宿主侧 `/reveal`：宿主重新拉起自己，第二实例把 second-instance 交给主实例去
  // restore + show + focus。页内导航 `dsh://` 不再兜底——协议归属由注册表决定，内嵌 dsh 运行时的
  // 宿主会被拉起别的应用（点了自己的通知却弹出别人的窗口）。
  void revealHost(ROUTE_PATH);
}

/** 点通知：收起弹窗并跳到它指的那条会话（跳转细化见 {@link jumpToSession}）。 */
export function wireNotificationClick(n: Notification, sessionId?: string): void {
  n.onclick = () => {
    n.close();
    jumpToSession(sessionId);
  };
```

</details>

**依据 3 · 源码核查**：[dsh-pet/src/host/routes/reveal.ts:35-40](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/routes/reveal.ts#L35-L40)

返回唤起结果。

```text
  if (input.rest === 'reveal') {
    // 只有 POST：GET 会被浏览器预取/缓存，唤起窗口有副作用，必须是显式动作。
    if (input.method !== 'POST') return methodNotAllowed();
    const outcome = await revealDesktopWindow(revealSchemeOf(deps), deps.log);
    if (outcome.revealed) return okResult({ revealed: true });
    return okResult({ revealed: false, reason: outcome.reason });
```

**依据 4 · 源码核查**：[dsh-pet/src/host/reveal.ts:101-117](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/reveal.ts#L101-L117)

进程事件判定。

<details>
<summary>查看原文（17行）</summary>

```text
export function spawnOpener(spec: { command: string; args: string[] }, logger?: RevealLogger): Promise<RevealOutcome> {
  return new Promise((resolve) => {
    let child: ReturnType<typeof spawn>;
    try {
      child = spawn(spec.command, spec.args, openerSpawnOptions(process.env));
    } catch (e: unknown) {
      resolve({ revealed: false, reason: 'spawn-failed', message: e instanceof Error ? e.message : String(e) });
      return;
    }
    child.once('error', (err) => {
      logger?.warn?.(`[dsh-pet] 唤起桌面窗口失败（${spec.command}）：${err.message}`);
      resolve({ revealed: false, reason: 'spawn-failed', message: err.message });
    });
    child.once('spawn', () => {
      // unref 之后父进程不再等它：explorer 会把请求转给 shell 再自己退出，与我们无关。
      child.unref();
      resolve({ revealed: true, command: spec.command });
```

</details>

#### 缺口

- 不同窗口管理器能否实际激活未知。
  **影响**：有提示也可能需要手动找窗口。
  **进一步探讨**：分别记录活动窗口和当前会话，对照已删除会话和最小化场景。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新笔记接线如何改变采用和退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

只建议在独立配置里用无敏感任务试验提醒。清单列出三个 DSH 预发布版本，运行环境和系统权限都要匹配。通知代码会将标题及正文写入控制台，不能把裁剪后的弹窗视为全部暴露范围。宿主还会为笔记建立用户目录存储，路由支持增改删，落盘采用临时文件替换。此处只核查宿主数据路径，未确认端到端笔记编辑。试用无需启用聊天或输入真实笔记。退出要停用通知和插件，检查日志与个人文件，勿假定卸载自动清除。以一次准确返回为单位分记宿主资源和人工复查时间，低频用户手查列表更直接。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/package.json:103-105](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/package.json#L103-L105)

Node 约束。

```text
  "engines": {
    "node": ">=22.12.0"
  },
```

**依据 2 · 源码核查**：[dsh-pet/src/client/notify.ts:159-164](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/notify.ts#L159-L164)

日志在正文裁剪之前。

```text
  if (typeof Notification === 'undefined' || Notification.permission !== 'granted') return;
  console.log('[dsh-pet] 【弹窗】' + title + (body ? '：' + body : ''));
  try {
    const opts: NotificationOptions = {};
    if (body) opts.body = clip(body);
    if (icon) opts.icon = icon;
```

**依据 3 · 源码核查**：[dsh-pet/src/host/index.ts:113-117](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/index.ts#L113-L117)

创建用户目录笔记存储。

```text
  const todos = new TodoStore({ file: join(userRoot, TODO_FILE_NAME), log });

  // 笔记清单：同样是一份用户级数据（不分宠物）。与待办各占一个文件、各有一条串行队列，
  // 互不阻塞——笔记保存要重写整个文件，不该排在待办提醒后面。
  const notes = new NoteStore({ file: join(userRoot, NOTE_FILE_NAME), log });
```

**依据 4 · 源码核查**：[dsh-pet/src/host/routes/notes.ts:151-160](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/routes/notes.ts#L151-L160)

更新和删除处理。

<details>
<summary>查看原文（10行）</summary>

```text
      if (patch.todoId !== undefined && !(await todoIdAccepted(deps, patch.todoId))) {
        return failResult('bad-request', 'todoId 指向的待办不存在');
      }
      const note = await notes.update(id, patch);
      if (note === null) return failResult('note-not-found', '没有这篇笔记');
      return okResult({ ok: true, note });
    }

    if (method === 'DELETE') return okResult({ ok: true, removed: await notes.remove(id) });

```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/host/note/store.ts:247-254](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/note/store.ts#L247-L254)

临时文件替换。

```text
  /** 原子写：临时文件写完再 rename，进程中途退出不会留下半个 JSON。 */
  private async persist(next: readonly NoteRecord[]): Promise<void> {
    const file: NoteFile = { version: NOTE_FILE_VERSION, notes: [...next] };
    await mkdir(dirname(this.file), { recursive: true });
    const temp = this.file + '.tmp';
    await writeFile(temp, JSON.stringify(file, null, 2) + '\n', 'utf8');
    await rename(temp, this.file);
    this.cached = [...next];
```

#### 缺口

- 资源消耗与退出后保留情况未实测。
  **影响**：不能承诺轻量或无残留。
  **进一步探讨**：用临时配置对比关闭前后的进程与文件清单。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检验误跳？

**研究主题**：新假设与验证

#### 完整回答

可在本地短时保留待处理会话标识，并在观察到前台和目标会话一致后才消除提醒。与当前单槽加启动回执相比，可区分未观察到的事件和已经点击却未跳转的事件。删除会话后应失效，避免把陈旧提醒带回工作区。低并发时额外提醒可能反而增加打扰。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/client/pet/multi.ts:254-257](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/pet/multi.ts#L254-L257)

只有一条通知槽。

```text
          case 'notify':
            // 系统通知：单槽，由 host 决定保留哪一条，内部有开关与权限门。
            notifyFromFrame(leaf.data);
            return;
```

**依据 2 · 源码核查**：[dsh-pet/src/host/reveal.ts:93-95](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/reveal.ts#L93-L95)

启动不代表前台。

```text
 * 起一个进程去打开协议，`spawn` 事件到达即算成功。
 *
 * 判定只看「进程起没起来」：真正把窗口提到前台的是协议处理器与首实例，opener 成功启动后自己会退出。
```

#### 缺口

- 短队列可能制造过期提醒。
  **影响**：仅作候选设计。
  **进一步探讨**：对照单槽与短队列，交错完成、删除目标并切换窗口。漏提醒不降或误跳增加即推翻。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
