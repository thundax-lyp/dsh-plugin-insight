# Notify Me

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[fc4e4e5](https://github.com/chromoany/dsh-notify-me/tree/fc4e4e509e2c361f699f1b60210d79dffff20ded)

<!-- BEGIN META -->
[![GitHub ★ 179](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=179&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chromoany/dsh-notify-me) [![npm 30d 35,145](https://img.shields.io/static/v1?label=npm+30d&message=35%2C145&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-notify-me) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-notify-me)
<!-- END META -->

> **功能**：插件按实际可见面板决定提醒，经不同承载通道把用户引回原会话，宿主有可配置的兜底。

> **亮点**：机制使用布局服务识别眼前的对话，主会话身份保留用来关联事件。[Q01](#research-q01)

> **主要限制**：Host 的路由能尝试抬窗，helper 不可用有脚本退路，页面区分系统/浏览器通道。[Q02](#research-q02)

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
  - [Q01 · 主会话仍存在但被主面板盖住时，静音按什么判断？](#detail-section-11)
  - [Q02 · 通知到达、窗口焦点、审批提交分别可核到什么？](#detail-section-12)
  - [Q03 · 何时值得用通知辅助代替反复查看原窗口？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时运行多个 DSH 对话的人反复切插件或工具面板，又必须手工处理等待的合成审批。

原先停留对话或周期性查看原生侧栏中的待办理解与会话内容。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 提示和通道诊断 | 当前 Web 环境 |
| 事件监听 | 等待与结束 | 宿主或页面事件来源 |
| Host 路由 | 窗口焦点尝试 | 系统 helper 与授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | 插件按实际可见面板决定提醒，经不同承载通道把用户引回原会话，宿主有可配置的兜底。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 原先停留对话或周期性查看原生侧栏中的待办理解与会话内容。 | 确认原状态 |
| 检查代表路径 | 多对话工作者可先用合成待办测试界面通知。 | 作者说明面板遮挡和构造器样例。 |
| 对照和恢复 | 用同一等待分三种可见状态，人工抄录原会话真值。 | 长时间离开仍不能依赖提醒代替人工检查。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 合成通知与兼容宿主 | 授权并核通道 | 时间未知 |
| 持续 | 系统静音和 helper 运行 | 人工复核回跳及裁决 | 到达率未知 |
| 恢复 | 原会话和侧栏 | 手工确认待办 | 等待时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 机制使用布局服务识别眼前的对话，主会话身份保留用来关联事件。 | 长时间离开仍不能依赖提醒代替人工检查。 |
| 假设目标 | 未验证假设：同会话回跳及被遮挡辨识能减少等待时间和误点。 | 缺少跨系统通知到达率、误路由和长期维护工时。 |

> **思考**：Host 的路由能尝试抬窗，helper 不可用有脚本退路，页面区分系统/浏览器通道。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：机制使用布局服务识别眼前的对话，主会话身份保留用来关联事件。[Q01](#research-q01)

无按钮审批正文补提示。 Host 的路由能尝试抬窗，helper 不可用有脚本退路，页面区分系统/浏览器通道。

<a id="detail-section-5"></a>

### 1.4 主要限制

Host 的路由能尝试抬窗，helper 不可用有脚本退路，页面区分系统/浏览器通道。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

多对话工作者可先用合成待办测试界面通知。对比反复切回原会话，可核它能否把人带回确切位置。没有通知、无动作或裁决不明时应直接回原会话。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、lib/client.js、CHANGELOG.md、lib/mac-notify.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定部署代码与文档，未发真实通知、审批、系统命令或测试。
- 下一步：用同一等待分三种可见状态，人工抄录原会话真值。

**分析版本**

- **仓库**：[chromoany/dsh-notify-me](https://github.com/chromoany/dsh-notify-me)
- **版本号**：1.28.9（[固定提交 fc4e4e5](https://github.com/chromoany/dsh-notify-me/tree/fc4e4e509e2c361f699f1b60210d79dffff20ded)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：同会话回跳及被遮挡辨识能减少等待时间和误点。[Q03](#research-q03)

用同一等待分三种可见状态，人工抄录原会话真值。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 4904 | — | — | 159054 |
| .mjs | source | 9 | 3771 | 2933 | 638 | — |
| .js | source | 8 | 10412 | 6236 | 4000 | — |
| .cjs | source | 1 | 5833 | 4643 | 899 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/chromoany/dsh-notify-me/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 38](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=38&color=737b86&logo=github)](https://github.com/chromoany/dsh-notify-me/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=36&color=737b86&logo=github)](https://github.com/chromoany/dsh-notify-me/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 掉到其它面板或离开桌面时，用户如何收到等待处理的通知并回到确切会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 主会话仍存在但被主面板盖住时，静音按什么判断？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

机制使用布局服务识别眼前的对话，主会话身份保留用来关联事件。用户反复切到插件页时仍能看到等待或结束事件，切回原对话可安静。验收在两会话各放一条合成等待，比较对话可见、被面板覆盖与返回的提示，并确认点击回对会话。旧侧栏信号有自己的状态，不能代替此实测。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:55-58](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/cordis.patch.yml#L55-L58)

挂载包入口。

```text
- insert:
    - id: notify-me
      name: 'dsh-notify-me'
      config:
```

**依据 2 · 源码核查**：[lib/index.js:905-919](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/lib/index.js#L905-L919)

Host 注册抬窗与图标路由。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[lib/client.js:6526-6543](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/lib/client.js#L6526-L6543)

Web 设置入口注册。

<details>
<summary>查看原文（18行）</summary>

```text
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
            }, function (ownerProps) {
              return React.createElement(NotifySettingsView, { ctx: ctx, t: t });
            });
          });
          // Same page, different layer: give the sidebar row the bell instead of
          // the gear the shell falls back to for unknown section ids.
```

</details>

**依据 4 · 源码核查**：[lib/client.js:3407-3432](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/lib/client.js#L3407-L3432)

主布局与当前 session 分开。

<details>
<summary>查看原文（26行）</summary>

```text
    function mainSlotCoversConversation() {
      return !!activeMainPanelId();
    }
    // The session whose conversation the user can actually see: the retained
    // main session only while the conversation itself is the visible panel.
    // This is the flag the alert rules want; currentSessionId() stays the raw
    // host fact (it is also what the sidebar/row mute rules key off).
    function onScreenSessionId() {
      return mainSlotCoversConversation() ? null : currentSessionId();
    }
    // Display label for a session id we only know from the interaction map:
    // the list row's title, the localized "current" placeholder for the selected
    // session, the raw id as a last resort.
    function labelForSessionId(sid) {
      try {
        var st = listStore && listStore.getSnapshot();
        if (st) {
          var sum = st.byId && st.byId[sid];
          if (sum) return sessionLabelText({ label: sum.displayTitle || sum.title || "" });
          if (currentSessionId() === sid) return texts().current;
        }
      } catch (e) {}
      return sid;
    }
    // Should this session's alerts stay muted as a subagent? Every child session
    // a subagent run created is listed as a row carrying `origin: 'subagent'`
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:9-22](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/CHANGELOG.md#L9-L22)

作者说明面板遮挡和构造器样例。

<details>
<summary>查看原文（14行）</summary>

```text
### 修复

- **打开插件 / 技能 / 自动化任务页后，「当前对话不提醒」把整段提醒都吞掉**（[#79](https://github.com/chromoany/dsh-notify-me/issues/79)）：DSH 把主槽位从对话换成插件页、技能页或自动化任务页时，并不会释放对话的 `retainedBy.mainView` 持有量——`navigation.ts` 只在面板回到对话、或另一个会话顶进来时才 `clearMain`——于是宿主和我们自己都还认为那个对话「在屏幕上」。插件现在的「在屏幕上」直接问 layout 服务的 `panelInfo.activePanelId`：主槽位被任何页占着，就当作对话不在眼前，`currentHiddenOnly` 不再静音，`donePolicy: smart` 也照常提醒。对话本身仍是宿主的「主会话」（`currentSessionId()` 不动），子代理静音、对话标题、完成正文的取文都按原来的主会话走；切回对话后同一套规则立刻恢复安静。
- **那种状态下列表也不会出现绿点**：这是宿主 `ui-session` 自己的判定（`isMain` 同样只看 `retainedBy.mainView`），插件写不了那个状态。现在 `debug().onScreenSession` 与 `debug().mainPanel` 分别给出「用户眼前是哪个对话」与「是谁盖住了它」，报告问题时一眼能看清是哪一层，已在上游单独说明。

### 变更

- **按钮画不出来时，审批正文自己说明白**（[#80](https://github.com/chromoany/dsh-notify-me/issues/80)）：页面的 `new Notification()` 按规范带不了 `actions`，只有 Service Worker 的 `showNotification` 能画按钮；审批走到构造器或普通 worker 通道时，正文末尾补一句「（点开通知回到对话里裁决）」，点开仍是抬窗 + 切会话，等待不会过期。按通知语言给简中 / 繁中 / 英 / 俄四份文案，带按钮的那条通道不加这句。
- `debug()` 新增 `lastToastChannel`（最近一条通知走的哪条通道：`win-native` / `mac-native` / `sw-actions` / `constructor` / `worker` / `refused`）与 `displayMode`（`standalone` = 安装成应用后打开的窗口 / `browser`），设置页「运行环境与诊断」同步。

### 测试

- `smoke/smoke-test.cjs` 新增 `panelCoversConversation()`：假 layout 服务把主槽位切到插件页后，被盖住的审批与完成都要发提醒（`currentHiddenOnly` 与 `donePolicy: smart` 都开着），切回对话后重新安静；断言 `debug().onScreenSession` / `mainPanel` / `currentSession` 三个口径互不串味。
- 新增 `approvalBodyWhenButtonsImpossible()`：没有 Service Worker 时审批走构造器，正文带提示、`actions` 未定义、`lastToastChannel.channel === "constructor"`、`displayMode === "browser"`，切英文后提示跟着变；桥接可用时审批走 `showNotification` 带两个按钮、正文不带提示、通道记 `sw-actions`；桥接可用但 worker 拒收时，兜底到构造器的那条正文同样带提示。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 通知到达、窗口焦点、审批提交分别可核到什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

Host 的路由能尝试抬窗，helper 不可用有脚本退路，页面区分系统/浏览器通道。无动作按钮时正文提示回对话决定。宿主兜底租约或页面记下通道仅表示尝试走了那条路；必须在原会话确认决定已落地。macOS 迟到 helper 有每次复查，系统静音等行为依旧取决于宿主与系统。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2065-2079](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/lib/client.js#L2065-L2079)

无按钮审批正文补提示。

<details>
<summary>查看原文（15行）</summary>

```text
    // debug() so a PWA-only complaint names its own environment (issue #80).
    function pageDisplayMode() {
      try {
        if (typeof matchMedia !== "function") return "browser";
        return matchMedia("(display-mode: standalone)").matches ? "standalone" : "browser";
      } catch (e) { return "browser"; }
    }
    // The body of an approval toast that reaches a channel without action
    // buttons. Without it the toast reads as a broken approval — the user sees
    // a request, no buttons, and no way to act (issue #80).
    function withNoActionsHint(body) {
      var hint = texts().noActions;
      if (!hint) return body || "";
      if (!body) return hint;
      // Full-width brackets already carry their own breathing room; an ASCII
```

</details>

**依据 2 · 源码核查**：[lib/index.js:576-603](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/lib/index.js#L576-L603)

Windows native helper 与 fallback。

<details>
<summary>查看原文（28行）</summary>

```text
 * it exists. The script stays as the fallback for a machine where the build is
 * impossible, and for tests that inject their own stand-in.
 *
 * @returns a result carrying `focused` and a short `detail` tag.
 */
async function runFocusScript() {
  const pid = focusTargetPid();
  if (scriptOverride() === undefined) {
    const host = focusHostPath();
    if (host !== null) {
      const viaHost = await spawnFocusRunner(host, ["--pid", String(pid)]);
      if (viaHost.spawnFailed !== true) return viaHost;
    }
  }
  return spawnFocusRunner(powershellPath(), [
    "-NoProfile",
    "-NonInteractive",
    "-ExecutionPolicy",
    "Bypass",
    "-File",
    focusScriptPath(),
    "-ProcessId",
    String(pid),
  ]);
}

let pendingRaise = null;
let lastRaiseAt = 0;
```

</details>

**依据 3 · 源码核查**：[lib/mac-notify.js:236-255](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/lib/mac-notify.js#L236-L255)

请求时复查 helper。

<details>
<summary>查看原文（20行）</summary>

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
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:51-68](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/CHANGELOG.md#L51-L68)

作者示例含 helper 缺失、禁用、后恢复。

<details>
<summary>查看原文（18行）</summary>

```text
## [1.28.7] — 2026-12-01

macOS 桌面端两个「看起来像插件坏了」的坑（[#75](https://github.com/chromoany/dsh-notify-me/issues/75)，报告 [lhy1111](https://github.com/lhy1111)）：助手晚于 DSH 编译时永远认不出来，以及系统在「镜像或共享屏幕」时把通知整体静音、插件侧完全看不见。后者是系统行为，不是插件缺陷，只能写进文档。

### 修复

- **助手在 DSH 启动之后才编译好，就再也认不出来**（[#75](https://github.com/chromoany/dsh-notify-me/issues/75)）：`lib/mac-notify.js` 把「助手是否可用」算成挂载时的一次性常量（`existsSync(binaryOf(appPath))`），之后 `GET` 恒回 `enabled: false`、`POST` 恒 `501`，助手后来编译好了也不会恢复，只能重启宿主。现在改成惰性复查的 `helperState()`，每次请求都重新看盘；第一次发现助手时还会补一次 `lsregister -f`——宿主直接 spawn 助手、不经 LaunchServices，缺这条注册时 `requestAuthorization` 直接回 `ERROR=not-authorized`，系统连授权窗都不弹。探测结果同时带上 `reason`（`helper-missing` / `disabled`），页面据此区分「没编译」与「主动关掉」。
- **助手缺席时「试一试」仍报「已发送」**：`canToast()` 在 `macNative.enabled` 为假时会回落到 `Notification.permission`，而 macOS 桌面壳里它恒为 `granted`，于是页面的 `new Notification()` 交出去就没了、设置页却显示发送成功。现在 `runTest()` 遇到 `reason === "helper-missing"` 直接说「没找到 macOS 助手」；点测试前还会重新探测一次，助手在这期间编译好就能立刻用上。

### 变更

- 设置页「运行环境与诊断」新增一行「macOS 通知助手」：已就绪时带上助手最近一次的返回（`OK` / `ERROR=…`，此前只藏在 `debug().macNativeLast` 里），未编译、已关闭、探测失败各有对应文案。

### 测试

- `smoke/mac-notify-test.mjs`：新增「挂载后才编译」用例——先报 `helper-missing`，写入二进制后下一次 `GET` 转 `enabled: true`，且 `lsregister -f` 恰好补一次、之后不再重复；新增 `macNotify.enabled: false` 用例，`GET` 报 `disabled`、`POST` 501。
- `smoke/smoke-test.cjs`：新增 `macHelperDiagnostics()`，在 macOS 桌面环境下渲染设置页，断言诊断行写「未编译」、点「试一试」会说没找到助手而不是「已发送」；助手出现后同一个按钮能正常发出，诊断行转为「已就绪」。

```

</details>

#### 缺口

- 系统通知到达率、焦点和宿主审批确认未复测。
  **影响**：不能用 toast 发送或动作点击代替最终状态。
  **进一步探讨**：在隔离测试 profile 观察单个合成等待及无按钮回原会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得用通知辅助代替反复查看原窗口？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：同会话回跳及被遮挡辨识能减少等待时间和误点。首次要授权所用通知通道并确认 Host 与浏览器；持续核静音、helper、客户端版本；失败回原会话手工处理，必要时停用通知。用合成对话测首次授权耗时、到达率、错误会话及回退，实际指标未测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:3407-3432](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/lib/client.js#L3407-L3432)

可见状态判据。

<details>
<summary>查看原文（26行）</summary>

```text
    function mainSlotCoversConversation() {
      return !!activeMainPanelId();
    }
    // The session whose conversation the user can actually see: the retained
    // main session only while the conversation itself is the visible panel.
    // This is the flag the alert rules want; currentSessionId() stays the raw
    // host fact (it is also what the sidebar/row mute rules key off).
    function onScreenSessionId() {
      return mainSlotCoversConversation() ? null : currentSessionId();
    }
    // Display label for a session id we only know from the interaction map:
    // the list row's title, the localized "current" placeholder for the selected
    // session, the raw id as a last resort.
    function labelForSessionId(sid) {
      try {
        var st = listStore && listStore.getSnapshot();
        if (st) {
          var sum = st.byId && st.byId[sid];
          if (sum) return sessionLabelText({ label: sum.displayTitle || sum.title || "" });
          if (currentSessionId() === sid) return texts().current;
        }
      } catch (e) {}
      return sid;
    }
    // Should this session's alerts stay muted as a subagent? Every child session
    // a subagent run created is listed as a row carrying `origin: 'subagent'`
```

</details>

**依据 2 · 作者声明**：[CHANGELOG.md:14-22](https://github.com/chromoany/dsh-notify-me/blob/fc4e4e509e2c361f699f1b60210d79dffff20ded/CHANGELOG.md#L14-L22)

作者对无按钮分支的说明。

```text
### 变更

- **按钮画不出来时，审批正文自己说明白**（[#80](https://github.com/chromoany/dsh-notify-me/issues/80)）：页面的 `new Notification()` 按规范带不了 `actions`，只有 Service Worker 的 `showNotification` 能画按钮；审批走到构造器或普通 worker 通道时，正文末尾补一句「（点开通知回到对话里裁决）」，点开仍是抬窗 + 切会话，等待不会过期。按通知语言给简中 / 繁中 / 英 / 俄四份文案，带按钮的那条通道不加这句。
- `debug()` 新增 `lastToastChannel`（最近一条通知走的哪条通道：`win-native` / `mac-native` / `sw-actions` / `constructor` / `worker` / `refused`）与 `displayMode`（`standalone` = 安装成应用后打开的窗口 / `browser`），设置页「运行环境与诊断」同步。

### 测试

- `smoke/smoke-test.cjs` 新增 `panelCoversConversation()`：假 layout 服务把主槽位切到插件页后，被盖住的审批与完成都要发提醒（`currentHiddenOnly` 与 `donePolicy: smart` 都开着），切回对话后重新安静；断言 `debug().onScreenSession` / `mainPanel` / `currentSession` 三个口径互不串味。
- 新增 `approvalBodyWhenButtonsImpossible()`：没有 Service Worker 时审批走构造器，正文带提示、`actions` 未定义、`lastToastChannel.channel === "constructor"`、`displayMode === "browser"`，切英文后提示跟着变；桥接可用时审批走 `showNotification` 带两个按钮、正文不带提示、通道记 `sw-actions`；桥接可用但 worker 拒收时，兜底到构造器的那条正文同样带提示。
```

#### 缺口

- 缺少跨系统通知到达率、误路由和长期维护工时。
  **影响**：长时间离开仍不能依赖提醒代替人工检查。
  **进一步探讨**：用同一等待分三种可见状态，人工抄录原会话真值。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
