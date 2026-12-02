# DSH Notify Me

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[579ad29](https://github.com/chromoany/dsh-notify-me/tree/579ad29d15106987d41c7523579301398bc74bf7)

<!-- BEGIN META -->
[![GitHub ★ 172](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=172&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chromoany/dsh-notify-me) [![npm 30d 33,208](https://img.shields.io/static/v1?label=npm+30d&message=33%2C208&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-notify-me) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-notify-me)
<!-- END META -->

> **功能**：为 DeepSeek Harness 的审批等待和会话结束提供桌面通知与可选转发。

> **亮点**：[Q01](#research-q01) 在原会话前增加跨页面提示，[Q02](#research-q02) 使离开页面时有可配置的宿主兜底。

> **主要限制**：[Q03](#research-q03) 的原生动作和宿主裁决不同步；[Q02](#research-q02) 的租约也不能证明实际通知到达。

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
  - [Q01 · 用户离开宿主时，何种提醒比轮流看标签页多做成什么？](#detail-section-11)
  - [Q02 · 关闭页面后的兜底怎样协调，何时可能没有通知？](#detail-section-12)
  - [Q03 · 新版的原生通知能否证明动作和审批真正完成？](#detail-section-13)
  - [Q04 · 小范围试用时，怎样区分触达价值、安装维护和误判？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的用户在多个对话保留人工审批，需要离开标签页时仍能知道哪个会话待查。

定时查看各标签页并从同一宿主处理动作，插件增加当时可见的提醒与跳回入口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话提醒 | 离开页面时发现待办 | 通知触达及宿主状态单独看 |
| 原生通知 | 返回会话或提交动作 | 平台助手或注册需要成功 |
| 外发兜底 | 页面无租约时转发 | 只允许受控渠道与已审阅资料 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、宿主事件 | 必需 | 接线提醒与返回会话 | 靠原会话查看 |
| 通知权限或平台助手 | 按渠道 | 显示通知 | 诊断未就绪或未触达 |
| 受控网关 | 仅外发 | 离线转发 | 保持本地 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户审查通知设置和系统状态 | 先仅本地 |
| 核对 | 用无害测试审批观察可见提醒 | 回到正确会话检查 |
| 失败 | 动作不一致时从宿主处理 | 不要重复触发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 平台通知资源 | 确认许可和助手 | 工时未知 |
| 持续 | 可选站外网关 | 维护渠道与会话 | 实测频次缺失 |
| 失败恢复 | 可能重启或停用提醒 | 回宿主核对审批 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 本机提醒 | 平台接线和测试分支 | 系统实际触达 |
| 页面交接 | 有租约与事件去重 | 关闭前后无漏报 |
| 真实裁决 | 动作会调用宿主 | 已确认并结束 |

> **思考**：[Q03](#research-q03) 的原生动作和宿主裁决不同步；[Q02](#research-q02) 的租约也不能证明实际通知到达。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在原会话前增加跨页面提示，[Q02](#research-q02) 使离开页面时有可配置的宿主兜底。

[Q02](#research-q02) 分开在线状态与消息去重，[Q03](#research-q03) 保留系统和宿主确认不同层。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的原生动作和宿主裁决不同步；[Q02](#research-q02) 的租约也不能证明实际通知到达。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 使用本地、无害和可退出的测试，确认真实待办后再评估。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码已核对宿主与 Web 通知，也包含平台及确认边界。真实平台与投递未测。

- 已检查：作者 README、包清单、源码路径 lib/client.js、lib/host-fallback.js、lib/index.js、lib/mac-notify.js、lib/page-bridge.js、lib/win-toast.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定宿主、客户端、Windows 激活注册、macOS 助手与页面租约源码。
- 下一步：仅用自有隔离 DSH、无害待办和自有通知渠道验证触达、裁决和退出。

**分析版本**

- **仓库**：[chromoany/dsh-notify-me](https://github.com/chromoany/dsh-notify-me)
- **版本号**：1.28.7（[固定提交 579ad29](https://github.com/chromoany/dsh-notify-me/tree/579ad29d15106987d41c7523579301398bc74bf7)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对比明确宿主确认的反馈，若误认未下降或等待更长就回到原流程。

仅用自有隔离 DSH、无害待办和自有通知渠道验证触达、裁决和退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 4806 | — | — | 152423 |
| .mjs | source | 9 | 3661 | 2846 | 618 | — |
| .js | source | 7 | 10007 | 6020 | 3833 | — |
| .cjs | source | 1 | 5649 | 4490 | 877 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/chromoany/dsh-notify-me/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以正式成功版本 71ffecacbaa49fa03e92463f8eb71b4743336b6c 为基线，复核 1.28.7 的本地与外发提醒能否帮助用户找到待办，同时正确区分试发、触达和裁决？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户离开宿主时，何种提醒比轮流看标签页多做成什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适用于自有 DSH 有多个对话，用户需要暂离页面但仍会回宿主检查审批或终态。Host 提供原生通道，页面设置显示通知状态；与各标签页定时查看相比，能收到相应会话的提示和返回入口。系统是否展示、通知是否路由到正确会话以及宿主是否已经处理各属于不同结果。若设置面测试成功只说明试发这一层，不能跳过真实任务中的初次验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:880-919](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/index.js#L880-L919)

Host 注入 Web 服务、实际登记本机通知和常驻探测。

<details>
<summary>查看原文（40行）</summary>

```text
  ctx.inject(["webServer"], (webCtx) => {
    // The listener may be bound to one concrete LAN interface; read it so the
    // gate can accept the self-addressed request the shell makes in that setup.
    // The bridge and relay handlers read it from `shared` at request time, so
    // one read serves every route that was mounted before this callback ran.
    shared.bindHost = bindHostOf(webCtx.webServer);

    webCtx.effect(
      () => webCtx.webServer.register({ kind: "exact", path: FOCUS_ROUTE, handler: createHandler(shared) }),
      "dsh-notify-me: window focus route",
    );

    webCtx.effect(
      () => webCtx.webServer.register({ kind: "exact", path: ICON_ROUTE, handler: createIconHandler() }),
      "dsh-notify-me: toast icon route",
    );

    // macOS native notifications (on by default on macOS when the helper app
    // has been built; `macNotify: { enabled: false }` turns it off).
    mountMacNotify(webCtx, section(config?.macNotify), shared, ctx.logger, {
      // A completion alert has no caption on hosts that stopped carrying
      // message nodes in the page snapshot, so the body is filled from the
      // session log here. `ctx.get` keeps this optional: a host without the
      // session-query service simply leaves the body empty, exactly as before.
      readSnippet: (sessionId) => replySnippet(ctx, sessionId),
    });

    // Windows native approvals: the host posts the toast because Electron's
    // renderer path drops the action buttons (issue #33). `winToast: { enabled:
    // false }` turns it off and leaves approval alerts on the page channel.
    mountWinToast(webCtx, section(config?.winToast), shared, ctx.logger);

    // Registered unconditionally, unlike the optional modules: the page probes
    // this path whether or not a bridge exists, and createBridgeHandler answers
    // the no-bridge case with a quiet 204 instead of letting the probe 404 on
    // every page load and every 60 s tick.
    webCtx.effect(
      () => webCtx.webServer.register({ kind: "exact", path: BRIDGE_ROUTE, handler: createBridgeHandler(state, shared) }),
      "dsh-notify-me: page bridge route",
    );
```

</details>

**依据 2 · 源码核查**：[lib/client.js:6401-6428](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/client.js#L6401-L6428)

Web 客户端挂设置面和运行支撑。

<details>
<summary>查看原文（28行）</summary>

```text
    function apply(ctx) {
      rootCtx = ctx;
      try {
        if (ctx.locale && typeof ctx.locale.getLocale === "function") localeSvc = ctx.locale;
      } catch (e) {}
      // Settings UI — only when the full web profile (react + slots + locale)
      // is present. The reminder core above never depends on this.
      try {
        if (React && React.createElement && ctx.slots && ctx.locale && typeof ctx.locale.register === "function" && typeof ctx.slots.inject === "function") {
          // The effect returns register()'s own disposer, so a client-plugin
          // reload (HMR) unregisters the dictionaries before re-registering
          // them; locale.register throws when a namespace already has a locale.
          ctx.effect(function () {
            return ctx.locale.register(NS, { zh: UI_zh, "zh-TW": UI_zhTW, en: UI_en, ru: UI_ru });
          }, "dsh-notify-me: settings dictionaries");
          // The settings copy follows the same language id as the
          // notifications ("auto" resolves through currentUILang()), so
          // zh-TW reads from UI_DICTS rather than the host catalog.
          var tBase = ctx.locale.bind(NS);
          var t = function (key) { return pageText(tBase, key); };
          ctx.slots.inject("settings.section", function () {
            return ctx.slots.register({
              name: "settings.section",
              id: "dsh-notify-me",
              order: 45,
              label: function () { return t("nav"); },
              locale: NS,
              inject: function () { return { t: t }; }
```

</details>

**依据 3 · 源码核查**：[lib/client.js:1830-1853](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/client.js#L1830-L1853)

本地收起与宿主 answer 异步结果分离。

<details>
<summary>查看原文（24行）</summary>

```text
    function decidePending(key, outcome, fromToast) {
      var rec = key ? pendingActions[key] : null;
      if (!rec) return false; // already answered elsewhere, or a stale toast
      delete pendingActions[key];
      if (!rec.test) {
        closeNotificationTag(rec.tag);
        if (!fromToast && isWindowsDesktopPage()) removeWinToast(rec.tag);
      }
      if (rec.test) {
        // Test toasts settle nothing real; the feedback toast IS the proof that
        // the button clicked all the way through the worker bridge.
        deliver("done", texts().doneTitle, outcome === "allowed-once" ? texts().testApproved : texts().testRejected, null, null);
        notifyEvent("decision", { key: key, outcome: outcome, sessionId: rec.sessionId || null, test: true });
        return true;
      }
      var target = findPendingByKey(key) || rec.interaction;
      if (!target || target.key !== key || typeof target.answer !== "function") return false;
      try {
        var p = target.answer(outcome);
        if (p && typeof p.catch === "function") p.catch(function () {});
      } catch (e) { return false; }
      unmarkAttention(key);
      notifyEvent("decision", { key: key, outcome: outcome, sessionId: rec.sessionId || null });
      return true;
```

</details>

#### 缺口

- 真实通知到达时延、渠道失败率和用户漏看频率未测
  **影响**：不能声称工作更快或提醒不会漏
  **进一步探讨**：在自有测试会话记录事件、可见通知和实际回到对话的时刻

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 关闭页面后的兜底怎样协调，何时可能没有通知？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

可选宿主外发按事件类型和用户开关处理，发现页面仍持有租约便不额外推。审批再按 ID 限量去重，正常结束受会话限频，仍活跃的 Goal 中间轮不作为完成提醒。页面租约只代表近期存在，不等于已经送达，因此在切换期仍可能漏发。两个宿主模块均未启用时，常驻探测返回无数据的无功能状态，启用后才检查实际路由授权。转发内容可含会话描述、工具名和截短理由；外发前要审阅数据范围及网关权限。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:880-919](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/index.js#L880-L919)

Host 注入 Web 服务、实际登记本机通知和常驻探测。

<details>
<summary>查看原文（40行）</summary>

```text
  ctx.inject(["webServer"], (webCtx) => {
    // The listener may be bound to one concrete LAN interface; read it so the
    // gate can accept the self-addressed request the shell makes in that setup.
    // The bridge and relay handlers read it from `shared` at request time, so
    // one read serves every route that was mounted before this callback ran.
    shared.bindHost = bindHostOf(webCtx.webServer);

    webCtx.effect(
      () => webCtx.webServer.register({ kind: "exact", path: FOCUS_ROUTE, handler: createHandler(shared) }),
      "dsh-notify-me: window focus route",
    );

    webCtx.effect(
      () => webCtx.webServer.register({ kind: "exact", path: ICON_ROUTE, handler: createIconHandler() }),
      "dsh-notify-me: toast icon route",
    );

    // macOS native notifications (on by default on macOS when the helper app
    // has been built; `macNotify: { enabled: false }` turns it off).
    mountMacNotify(webCtx, section(config?.macNotify), shared, ctx.logger, {
      // A completion alert has no caption on hosts that stopped carrying
      // message nodes in the page snapshot, so the body is filled from the
      // session log here. `ctx.get` keeps this optional: a host without the
      // session-query service simply leaves the body empty, exactly as before.
      readSnippet: (sessionId) => replySnippet(ctx, sessionId),
    });

    // Windows native approvals: the host posts the toast because Electron's
    // renderer path drops the action buttons (issue #33). `winToast: { enabled:
    // false }` turns it off and leaves approval alerts on the page channel.
    mountWinToast(webCtx, section(config?.winToast), shared, ctx.logger);

    // Registered unconditionally, unlike the optional modules: the page probes
    // this path whether or not a bridge exists, and createBridgeHandler answers
    // the no-bridge case with a quiet 204 instead of letting the probe 404 on
    // every page load and every 60 s tick.
    webCtx.effect(
      () => webCtx.webServer.register({ kind: "exact", path: BRIDGE_ROUTE, handler: createBridgeHandler(state, shared) }),
      "dsh-notify-me: page bridge route",
    );
```

</details>

**依据 2 · 源码核查**：[lib/index.js:770-800](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/index.js#L770-L800)

无桥与启用桥的探测和授权路径不同。

<details>
<summary>查看原文（31行）</summary>

```text
 * @param state - normalized config.
 * @param shared - `{ version, bindHost, presence }`.
 * @returns the web-server route handler.
 */
function createBridgeHandler(state, shared) {
  return function handleBridge(req, res) {
    const method = req.method ?? "GET";
    if (method !== "GET" && method !== "HEAD" && method !== "POST") {
      respond(res, 405, { ok: false, reason: "method-not-allowed" });
      return;
    }
    if (!(state.hostFallback.enabled || state.relay.enabled)) {
      if (method === "POST") {
        respond(res, 404, { ok: false, reason: "bridge-disabled" });
        return;
      }
      respondEmpty(res, 204);
      return;
    }
    const guard = guardRequest(req, {
      bindHost: shared.bindHost,
      allowedOrigins: shared.allowedOrigins,
      connection: shared.connection,
    });
    if (guard !== null) {
      respond(res, guard.status, { ok: false, reason: guard.reason });
      return;
    }
    if (method === "GET" || method === "HEAD") {
      respond(res, 200, bridgeStatus(state, shared));
      return;
```

</details>

**依据 3 · 源码核查**：[lib/host-fallback.js:265-311](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/host-fallback.js#L265-L311)

外发类型、页面租约、去重和活动 Goal 判定。

<details>
<summary>查看原文（47行）</summary>

```text
    if (type === "approval/asked") {
      if (!events.has("approval/asked")) return;
      // The page's master switch or its 「需要你」 switch says this alert goes
      // nowhere outside the machine. Checked before the dedupe cache for the
      // same reason as the lease: an alert held back by a switch must not burn
      // the id, or turning the switch back on would never deliver that ask.
      if (!presence.externalAllowed("attention")) return;
      // An open page raised its own approval alert; pushing here would be the
      // second notification for one event. Checked before the dedupe cache, so
      // a skipped approval does not burn the id and the host can still report
      // a later ask for it.
      if (presence.isAlive()) return;
      const id = String(event.data?.id ?? "");
      if (id.length > 0) {
        if (seenApprovals.has(id)) return;
        seenApprovals.add(id);
        if (seenApprovals.size > CACHE_LIMIT) seenApprovals.delete(seenApprovals.values().next().value);
      }
      const words = copy();
      const tool = typeof event.data?.toolName === "string" && event.data.toolName.length > 0 ? event.data.toolName : "tool";
      const reason = clip(typeof event.data?.reason === "string" ? event.data.reason : "", APPROVAL_REASON_LIMIT);
      // Exactly what the page's toast says for an approval: the tool, then its
      // reason, joined by ` · ` inside the body — the tool alone ("pwsh") is
      // not a sentence anyone can act on.
      void push({
        title: `${prefix}${words.separator}${words.approval}`,
        body: `${describe(session, key)}${words.bodySeparator}${tool}${reason.length > 0 ? `${words.detailJoiner}${reason}` : ""}`,
        type: "warning",
      });
      return;
    }
    if (type === "turn/end") {
      if (!events.has("turn/end")) return;
      // Same gate as the approval branch, before the throttle so a turn held
      // back by a switch does not spend this session's window either.
      if (!presence.externalAllowed("done")) return;
      // The lease is checked before the throttle so a turn the page delivered
      // does not consume this session's window: the window exists to keep the
      // host's own alerts apart, and it is only spent when one is sent.
      if (presence.isAlive()) return;
      // A Goal turn is one round of a longer job, not an answer. The round
      // driver queues the next round as soon as the agent goes idle, and an
      // intermediate round usually writes no `goal/change` at all (the round
      // prompt tells the model to leave the goal active), so phase `active`
      // here means "more work is coming". Only the round that takes the goal
      // out of `active` (complete / blocked / paused) is news worth waking up
      // for — and it is exactly the round whose phase is no longer active.
```

</details>

**依据 4 · 源码核查**：[lib/host-fallback.js:312-330](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/host-fallback.js#L312-L330)

只有普通完成按会话限频，保留异常的状态提示。

<details>
<summary>查看原文（19行）</summary>

```text
      if (goalPhase(session, key) === "active") return;
      const now = Date.now();
      const reason = turnEndReason(event.data?.reason);
      // Only a normal finish is throttled. The window exists to keep a burst of
      // completed turns from becoming a burst of alerts; an abnormal end is
      // exactly the alert worth interrupting for, and it is rare by nature —
      // swallowing it because the previous turn finished 15 s ago loses the one
      // notification the user had to act on.
      if (reason === "completed" && now - (lastTurnAt.get(key) ?? 0) < throttleMs) return;
      lastTurnAt.set(key, now);

      const words = copy();
      // The page's "reply finished" toast is the session label and nothing
      // else; the only addition here is the parenthetical naming an abnormal
      // end, which is the one fact the page cannot show once it is closed.
      const suffix = reason.length > 0 && reason !== "completed" ? words.reason(reason) : "";
      void push({
        title: `${prefix}${words.separator}${words.done}`,
        body: `${describe(session, key)}${suffix}`,
```

</details>

**依据 5 · 源码核查**：[lib/page-bridge.js:700-728](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/page-bridge.js#L700-L728)

页面续约、显式释放和超时的机制。

<details>
<summary>查看原文（29行）</summary>

```text
     *   replaces the whole list when present: the page always sends it whole.
     * @returns the instant the lease now runs to (`0` when disabled).
     */
    touch(beat = {}) {
      lastBeatAt = Date.now();
      released = beat.alive === false;
      if (LANGUAGES.includes(beat.language)) language = beat.language;
      if (Array.isArray(beat.muted)) muted = normalizeMuted(beat.muted);
      const switches = normalizeExternal(beat.external);
      if (switches !== null) external = switches;
      return leaseUntil();
    },
    /**
     * Record that the page is gone. The language survives: the host's next
     * alerts still have to arrive in the language the user reads.
     */
    clear() {
      released = true;
      lastBeatAt = 0;
    },
    /**
     * @param now - clock to compare against, injectable for tests.
     * @returns whether the page is currently believed to be delivering alerts
     *   itself.
     */
    isAlive(now = Date.now()) {
      if (leaseMs <= 0) return false; // coordination off: the host always pushes
      if (lastBeatAt === 0 || released) return false;
      return now - lastBeatAt < leaseMs;
```

</details>

#### 缺口

- 安装环境的真正路由与投递未验证
  **影响**：无法保证关闭页面前后的每条通知交接
  **进一步探讨**：使用自建测试载具比较在线、断开和外发禁止三类结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版的原生通知能否证明动作和审批真正完成？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

macOS 助手不再只在挂载时探测，后续查询可看到新编译的助手，尝试向系统注册并区分缺失、禁用和可用。桌面试发在缺助手时直接给反馈，系统静音或共享屏幕仍可能让通知未见。Windows 现统一使用原生 COM 激活器，升级时尽力移除旧协议注册，实际平台接收仍要核验。客户端仍先移除待办通知再调用宿主 answer，异步错误未反映成有确认的审批结果。测试按钮只结束测试通知，真实审批应回宿主检查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mac-notify.js:236-260](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/mac-notify.js#L236-L260)

每次调用复查助手，首次发现时尝试注册；失败只告警。

<details>
<summary>查看原文（25行）</summary>

```text
  function helperState() {
    if (!enabled) return { enabled: false, reason: "disabled" };
    if (!existsSync(binaryOf(appPath))) {
      // A bundle that was removed and rebuilt must be registered again.
      registered = false;
      if (!missingWarned) {
        missingWarned = true;
        logger?.warn?.(`dsh-notify-me: macOS helper not found at ${appPath}, run macos/build.sh`);
      }
      return { enabled: false, reason: "helper-missing" };
    }
    missingWarned = false;
    if (!registered) {
      registered = true;
      // The registration itself may fail (hardened runtime, odd install path);
      // that only costs click-to-relaunch, so it is reported and not thrown.
      try {
        execFileFn(LSREGISTER, ["-f", appPath], (error) => {
          if (error) logger?.warn?.("dsh-notify-me: lsregister failed: " + String(error?.message ?? error));
        });
      } catch (error) {
        logger?.warn?.("dsh-notify-me: lsregister failed: " + String(error?.message ?? error));
      }
    }
    return { enabled: true, reason: null };
```

</details>

**依据 2 · 源码核查**：[lib/mac-notify.js:278-289](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/mac-notify.js#L278-L289)

助手状态由当前请求复查并返回。

<details>
<summary>查看原文（12行）</summary>

```text
    if (method === "GET") {
      const state = helperState();
      const body = { ok: true, enabled: state.enabled, click: state.enabled ? takeClick(clickFile) : null };
      // The page shows this verbatim in its diagnostics, so "no helper built"
      // reads differently from "disabled on purpose".
      if (state.reason) body.reason = state.reason;
      respond(res, 200, body);
      return;
    }
    const state = helperState();
    if (!state.enabled) {
      respond(res, 501, { ok: false, reason: state.reason || "unavailable" });
```

</details>

**依据 3 · 源码核查**：[lib/client.js:5719-5726](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/client.js#L5719-L5726)

不把助手缺席的试发显示为发送。

```text
          // On the macOS desktop the page channel cannot post anything: the
          // helper is the notification. Without it the toast falls back to
          // `new Notification()`, which this shell drops on the floor, so
          // "sent" would be the same lie one layer further out (issue #75).
          if (isMacPage() && isDesktopShell() && macNative.reason === "helper-missing") {
            setFeedback(t("testMacNoHelper"));
            return;
          }
```

**依据 4 · 源码核查**：[lib/win-toast.js:220-247](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/win-toast.js#L220-L247)

Windows 统一注册原生激活器并尽力清理旧协议入口。

<details>
<summary>查看原文（28行）</summary>

```text
    // Up to 1.28.5 the click came back through a `dsh-notify-me://` handler, a
    // generated VBS script. Here its registration goes away, and the script only
    // after the key is gone: a leftover key pointing at a deleted file answers
    // the next click of an old toast with the WSH "script not found" dialog.
    // Both steps are best effort — a fresh profile has neither.
    const staleCleared = await new Promise((resolve) => {
      try {
        execFileFn("reg", ["delete", "HKCU\\Software\\Classes\\" + PROTOCOL, "/f"], (error) => resolve(!error));
      } catch (error) {
        resolve(false);
      }
    });
    if (staleCleared) {
      try { unlinkSync(legacyHandlerPath); } catch (e) {}
    }
    const appKey = "HKCU\\Software\\Classes\\AppUserModelId\\" + aumid;
    const clsidKey = "HKCU\\Software\\Classes\\CLSID\\" + ACTIVATOR_CLSID;
    const commands = [
      // Own AUMID: the name Windows shows on the toast, and the activator it
      // points at. That activator must be a real COM local server — behind a
      // stub CLSID an unpackaged app is left hoping the shell dispatches the
      // XML's protocol activation, which it did on 26200 and not on 19045 or
      // 22631 (#41, #74).
      ["add", appKey, "/v", "DisplayName", "/d", AUMID_DISPLAY_NAME, "/f"],
      ["add", appKey, "/v", "CustomActivator", "/d", ACTIVATOR_CLSID, "/f"],
    ];
    // App logo for the toast header. Optional: a stale copy that lost the
    // asset still posts, it just shows the platform's blank mark.
```

</details>

**依据 5 · 源码核查**：[lib/client.js:1830-1853](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/client.js#L1830-L1853)

本地收起与宿主 answer 异步结果分离。

<details>
<summary>查看原文（24行）</summary>

```text
    function decidePending(key, outcome, fromToast) {
      var rec = key ? pendingActions[key] : null;
      if (!rec) return false; // already answered elsewhere, or a stale toast
      delete pendingActions[key];
      if (!rec.test) {
        closeNotificationTag(rec.tag);
        if (!fromToast && isWindowsDesktopPage()) removeWinToast(rec.tag);
      }
      if (rec.test) {
        // Test toasts settle nothing real; the feedback toast IS the proof that
        // the button clicked all the way through the worker bridge.
        deliver("done", texts().doneTitle, outcome === "allowed-once" ? texts().testApproved : texts().testRejected, null, null);
        notifyEvent("decision", { key: key, outcome: outcome, sessionId: rec.sessionId || null, test: true });
        return true;
      }
      var target = findPendingByKey(key) || rec.interaction;
      if (!target || target.key !== key || typeof target.answer !== "function") return false;
      try {
        var p = target.answer(outcome);
        if (p && typeof p.catch === "function") p.catch(function () {});
      } catch (e) { return false; }
      unmarkAttention(key);
      notifyEvent("decision", { key: key, outcome: outcome, sessionId: rec.sessionId || null });
      return true;
```

</details>

#### 缺口

- 真实 macOS、Windows 与宿主审批回执未运行
  **影响**：界面动作与真实裁决不可当作一个事件
  **进一步探讨**：在拥有的无害审批中分别查试发、原生按钮、宿主终态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 小范围试用时，怎样区分触达价值、安装维护和误判？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

有等待审批且需要暂离标签页的开发者可仅试本机提醒，不能只用是否弹窗评估。首次核对宿主版本、浏览器通知许可或系统助手；持续要维护系统权限、升级后原生接线及正确会话识别；外发另带敏感文字、渠道及登录管理。失败先回宿主查看待办而非重复批准。可对比加入宿主确认状态的提醒方案，观察过期交互、正常和网络失败时的误认次数及等待。如果没有降低误判，或正常审批需要更多操作，保留从通知返回宿主的流程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:1830-1853](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/client.js#L1830-L1853)

本地收起与宿主 answer 异步结果分离。

<details>
<summary>查看原文（24行）</summary>

```text
    function decidePending(key, outcome, fromToast) {
      var rec = key ? pendingActions[key] : null;
      if (!rec) return false; // already answered elsewhere, or a stale toast
      delete pendingActions[key];
      if (!rec.test) {
        closeNotificationTag(rec.tag);
        if (!fromToast && isWindowsDesktopPage()) removeWinToast(rec.tag);
      }
      if (rec.test) {
        // Test toasts settle nothing real; the feedback toast IS the proof that
        // the button clicked all the way through the worker bridge.
        deliver("done", texts().doneTitle, outcome === "allowed-once" ? texts().testApproved : texts().testRejected, null, null);
        notifyEvent("decision", { key: key, outcome: outcome, sessionId: rec.sessionId || null, test: true });
        return true;
      }
      var target = findPendingByKey(key) || rec.interaction;
      if (!target || target.key !== key || typeof target.answer !== "function") return false;
      try {
        var p = target.answer(outcome);
        if (p && typeof p.catch === "function") p.catch(function () {});
      } catch (e) { return false; }
      unmarkAttention(key);
      notifyEvent("decision", { key: key, outcome: outcome, sessionId: rec.sessionId || null });
      return true;
```

</details>

**依据 2 · 源码核查**：[lib/mac-notify.js:236-260](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/mac-notify.js#L236-L260)

每次调用复查助手，首次发现时尝试注册；失败只告警。

<details>
<summary>查看原文（25行）</summary>

```text
  function helperState() {
    if (!enabled) return { enabled: false, reason: "disabled" };
    if (!existsSync(binaryOf(appPath))) {
      // A bundle that was removed and rebuilt must be registered again.
      registered = false;
      if (!missingWarned) {
        missingWarned = true;
        logger?.warn?.(`dsh-notify-me: macOS helper not found at ${appPath}, run macos/build.sh`);
      }
      return { enabled: false, reason: "helper-missing" };
    }
    missingWarned = false;
    if (!registered) {
      registered = true;
      // The registration itself may fail (hardened runtime, odd install path);
      // that only costs click-to-relaunch, so it is reported and not thrown.
      try {
        execFileFn(LSREGISTER, ["-f", appPath], (error) => {
          if (error) logger?.warn?.("dsh-notify-me: lsregister failed: " + String(error?.message ?? error));
        });
      } catch (error) {
        logger?.warn?.("dsh-notify-me: lsregister failed: " + String(error?.message ?? error));
      }
    }
    return { enabled: true, reason: null };
```

</details>

**依据 3 · 源码核查**：[lib/win-toast.js:220-247](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/win-toast.js#L220-L247)

Windows 统一注册原生激活器并尽力清理旧协议入口。

<details>
<summary>查看原文（28行）</summary>

```text
    // Up to 1.28.5 the click came back through a `dsh-notify-me://` handler, a
    // generated VBS script. Here its registration goes away, and the script only
    // after the key is gone: a leftover key pointing at a deleted file answers
    // the next click of an old toast with the WSH "script not found" dialog.
    // Both steps are best effort — a fresh profile has neither.
    const staleCleared = await new Promise((resolve) => {
      try {
        execFileFn("reg", ["delete", "HKCU\\Software\\Classes\\" + PROTOCOL, "/f"], (error) => resolve(!error));
      } catch (error) {
        resolve(false);
      }
    });
    if (staleCleared) {
      try { unlinkSync(legacyHandlerPath); } catch (e) {}
    }
    const appKey = "HKCU\\Software\\Classes\\AppUserModelId\\" + aumid;
    const clsidKey = "HKCU\\Software\\Classes\\CLSID\\" + ACTIVATOR_CLSID;
    const commands = [
      // Own AUMID: the name Windows shows on the toast, and the activator it
      // points at. That activator must be a real COM local server — behind a
      // stub CLSID an unpackaged app is left hoping the shell dispatches the
      // XML's protocol activation, which it did on 26200 and not on 19045 or
      // 22631 (#41, #74).
      ["add", appKey, "/v", "DisplayName", "/d", AUMID_DISPLAY_NAME, "/f"],
      ["add", appKey, "/v", "CustomActivator", "/d", ACTIVATOR_CLSID, "/f"],
    ];
    // App logo for the toast header. Optional: a stale copy that lost the
    // asset still posts, it just shows the platform's blank mark.
```

</details>

**依据 4 · 源码核查**：[lib/host-fallback.js:265-311](https://github.com/chromoany/dsh-notify-me/blob/579ad29d15106987d41c7523579301398bc74bf7/lib/host-fallback.js#L265-L311)

外发类型、页面租约、去重和活动 Goal 判定。

<details>
<summary>查看原文（47行）</summary>

```text
    if (type === "approval/asked") {
      if (!events.has("approval/asked")) return;
      // The page's master switch or its 「需要你」 switch says this alert goes
      // nowhere outside the machine. Checked before the dedupe cache for the
      // same reason as the lease: an alert held back by a switch must not burn
      // the id, or turning the switch back on would never deliver that ask.
      if (!presence.externalAllowed("attention")) return;
      // An open page raised its own approval alert; pushing here would be the
      // second notification for one event. Checked before the dedupe cache, so
      // a skipped approval does not burn the id and the host can still report
      // a later ask for it.
      if (presence.isAlive()) return;
      const id = String(event.data?.id ?? "");
      if (id.length > 0) {
        if (seenApprovals.has(id)) return;
        seenApprovals.add(id);
        if (seenApprovals.size > CACHE_LIMIT) seenApprovals.delete(seenApprovals.values().next().value);
      }
      const words = copy();
      const tool = typeof event.data?.toolName === "string" && event.data.toolName.length > 0 ? event.data.toolName : "tool";
      const reason = clip(typeof event.data?.reason === "string" ? event.data.reason : "", APPROVAL_REASON_LIMIT);
      // Exactly what the page's toast says for an approval: the tool, then its
      // reason, joined by ` · ` inside the body — the tool alone ("pwsh") is
      // not a sentence anyone can act on.
      void push({
        title: `${prefix}${words.separator}${words.approval}`,
        body: `${describe(session, key)}${words.bodySeparator}${tool}${reason.length > 0 ? `${words.detailJoiner}${reason}` : ""}`,
        type: "warning",
      });
      return;
    }
    if (type === "turn/end") {
      if (!events.has("turn/end")) return;
      // Same gate as the approval branch, before the throttle so a turn held
      // back by a switch does not spend this session's window either.
      if (!presence.externalAllowed("done")) return;
      // The lease is checked before the throttle so a turn the page delivered
      // does not consume this session's window: the window exists to keep the
      // host's own alerts apart, and it is only spent when one is sent.
      if (presence.isAlive()) return;
      // A Goal turn is one round of a longer job, not an answer. The round
      // driver queues the next round as soon as the agent goes idle, and an
      // intermediate round usually writes no `goal/change` at all (the round
      // prompt tells the model to leave the goal active), so phase `active`
      // here means "more work is coming". Only the round that takes the goal
      // out of `active` (complete / blocked / paused) is news worth waking up
      // for — and it is exactly the round whose phase is no longer active.
```

</details>

#### 缺口

- 实际维护人时、平台许可和外发资源成本未知
  **影响**：本地小试的结果不能外推到团队或远端
  **进一步探讨**：记录正常、错误会话和过期审批三种反馈与退出所需动作

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
