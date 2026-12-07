# dsh-pet

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[3903361](https://github.com/PC2005-cloud/dsh-pet/tree/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet)

<!-- BEGIN META -->
[![GitHub ★ 7,072](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C072&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PC2005-cloud/dsh-pet) [![npm 30d 315,701](https://img.shields.io/static/v1?label=npm+30d&message=315%2C701&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet)
<!-- END META -->

> **功能**：在 DeepSeek Harness 内显示桌面宠物，提供动画、任务提醒、余额展示与聊天。

> **亮点**：通知保存触发事件的会话身份，点击时先导航再请求激活窗口。[Q01](#research-q01) [Q02](#research-q02) 新的共用唤起判据可区分状态码正常与宿主明确没有唤起，且避免浏览器再次打开可能属于别的应用的固定协议。

> **主要限制**：宿主的成功结果只表示 opener 启动，正确会话的窗口仍可能没被提到前台。[Q02](#research-q02) 权限、导航与实际待办状态需要分别核对。[Q01](#research-q01)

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
  - [Q01 · 通知怎样回到正确会话？](#detail-section-11)
  - [Q02 · 唤起改动能保证什么？](#detail-section-12)
  - [Q03 · 聊天与记忆的读写边界如何？](#detail-section-13)
  - [Q04 · 如何确定哪种发行入口适用？](#detail-section-14)
  - [Q05 · 风级兼容实际影响哪一条链路？](#detail-section-15)
  - [Q06 · 何时值得试用以及如何证伪？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：并行运行 DSH 会话的用户离开窗口后，可用宠物提醒定位需要处理的待办。[Q01](#research-q01)

手工切回 DSH 并检查各待办面板不需要附加窗口和模型。原生桌面提示也可提示有事件，集成增量需要通过携带会话来源的回跳体现。[Q01](#research-q01) [Q06](#research-q06)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 宠物界面 | 显示状态与交互 | 依赖宿主客户端与素材 |
| 待办提醒和回跳 | 从消息找到原会话 | 需要通知权限及会话导航 |
| 系统窗口请求 | 让目标宿主回前台 | 成功回执仍需核对前台 |
| 宠物聊天与记忆 | 保留对话上下文 | 可增加模型和远端服务依赖 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主的会话与路由服务 | 插件联动使用 | 生成通知、导航及状态应答 | 会话联动不成立 |
| 浏览器通知权限和宿主导航服务 | 会话回跳需要 | 弹出提示及打开原会话 | 通知可能静默或只唤起窗口 |
| 系统协议处理器或浏览器激活支持 | 桌面回跳依赖 | 让正确宿主窗口前置 | 请求成功也需确认实际前台 |
| 模型和额外记忆或天气服务 | 相应附加功能需要 | 聊天、环境或记忆 | 审批通知可单独验证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 接入子包 | 用户用隔离 DSH 检查挂载 | 宿主和客户端均指向同一组件 |
| 准备两条测试会话 | 用户允许测试通知 | 观察到不同待办来源 |
| 回到目标会话 | 用户点击专门测试消息 | 显示正确窗口且审批可定位 |
| 恢复 | 用户关闭提醒并核对辅助窗 | 可以沿原入口处理待办 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 素材、运行时下载成本未知 | 准备窗口、许可与宿主 | 不同发行入口有差异 |
| 持续使用 | 动画和可选聊天流量未知 | 处理提醒及复核会话 | 天气及聊天另有服务依赖 |
| 失败恢复 | 可能重新准备载体 | 核查协议归属与原会话 | 前台确认需要人工验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 提醒溯源 | 帧保存会话 ID | 是否减少错过通知 |
| 窗口回跳 | 相应平台请求和明确失败应答 | 窗口是否真正获得焦点 |
| 天气展示 | 支持中文和区间风级 | 实时响应与显示准确度 |

> **思考**：宿主的成功结果只表示 opener 启动，正确会话的窗口仍可能没被提到前台。[Q02](#research-q02) 权限、导航与实际待办状态需要分别核对。[Q01](#research-q01)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：通知保存触发事件的会话身份，点击时先导航再请求激活窗口。[Q01](#research-q01) [Q02](#research-q02) 新的共用唤起判据可区分状态码正常与宿主明确没有唤起，且避免浏览器再次打开可能属于别的应用的固定协议。

通知帧和窗口唤起用不同状态处理，避免导航错误阻断唤起。天气解析统一风级字符处理及裁剪，来源未知仍应留意默认值。[Q02](#research-q02) [Q05](#research-q05)

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主的成功结果只表示 opener 启动，正确会话的窗口仍可能没被提到前台。[Q02](#research-q02) 权限、导航与实际待办状态需要分别核对。[Q01](#research-q01)

<a id="detail-section-6"></a>

### 1.5 使用建议

在测试 profile 中只开启通知并生成两个不同会话的待办。点击后确认前台窗口、会话和待办均匹配。出现错跳或频繁干扰时关闭提醒，回到 DSH 原审批入口。[Q01](#research-q01) [Q02](#research-q02) [Q06](#research-q06)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持会话事件与通知导航接线。窗口前置及相对原提醒的采用收益待验证。

- 已检查：作者 README、包清单、源码路径 dsh-pet/README.md、dsh-pet/src/host/plugin/session-watch.ts、dsh-pet/src/client/notify.ts、dsh-pet/src/host/routes/reveal.ts、dsh-pet/src/host/reveal.ts、dsh-pet/src/shared/focus.ts、dsh-pet/src/host/index.ts、dsh-pet/src/host/plugin/chat-memory.ts、dsh-pet/src/host/memory/powercontext.ts、dsh-pet/package.json、dsh-pet/cordis.patch.yml、dsh-pet/tsdown.config.mjs、dsh-pet/src/host/environment.ts、dsh-pet/src/host/uapi.ts 及固定范围 inventory；组件：dsh-pet。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查子包挂载、通知、唤起、聊天记忆和天气分支。未在目标宿主打开窗口或测试外部端点。
- 下一步：同一台测试宿主上对照原提醒与宠物提醒，分别验证提示到达、目标会话、真实前台及停用退出。

**分析版本**

- **仓库**：[PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)
- **版本号**：0.4.12（[固定提交 3903361](https://github.com/PC2005-cloud/dsh-pet/tree/390336115622748b64d8058f1f4c6039c2f2ef44)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证的是单独回读启动请求、真实前台和目标会话三个状态能否减少漏回。若 [Q06](#research-q06) 的同任务对照没有提高正确定位，或增加干扰与复核成本，应保留原提醒流程。

同一台测试宿主上对照原提醒与宠物提醒，分别验证提示到达、目标会话、真实前台及停用退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 38 | 8109 | 5760 | 2119 | — |
| .md | source | 1 | 7 | — | — | 65 |
| .mjs | source | 15 | 1107 | 753 | 289 | — |
| .mjs | test | 10 | 1460 | 1275 | 108 | — |
| .md | test | 1 | 26 | — | — | 294 |
| .js | test | 1 | 17 | 16 | 0 | — |
| .ts | test | 258 | 43128 | 35561 | 3549 | — |
| .ts | source | 444 | 56249 | 37879 | 14919 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 102](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=102&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 101](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=101&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：并行使用 DSH 的用户能否从宠物通知返回正确的待确认会话，并能选择是否承担聊天、天气和桌面运行的额外依赖？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 通知怎样回到正确会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合多开 DSH 会话，离开当前窗口但还要回来处理确认的用户。服务端在会话事件监听里筛选审批、提问与轮完成等通知，给通知帧留 sessionId；客户端收到帧后依据是否启用、页面是否活跃及浏览器授权决定是否弹出。点击通知先请会话导航服务打开原始会话，然后单独请求激活窗口；会话不存在或服务缺席时仍可能只叫出窗口。合格结果是看到提示、回来定位原待办并核对仍等待处理。相比切回窗口后手工浏览各会话，通知把任务来源带到点击路径，未授权、消息被过滤或导航失效时仍要手工回查。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/plugin/session-watch.ts:313-345](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/plugin/session-watch.ts#L313-L345)

事件筛选及通知关联原始会话

<details>
<summary>查看原文（33行）</summary>

```text
  // shared/notify.ts 一致）。事件源：turn/end、approval/asked、tool/call（ask_user_question）、
  // agent/error。两道门：会话门（子代理/委派不发）+ 活动门（只拦「对话完成」，延迟确认没活了再弹）。
  // 纯监听不调用模型；通知是网页端能力，桌面模式不消费。
  ctx.effect(() => {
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
      },
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/client/notify.ts:123-142](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/client/notify.ts#L123-L142)

导航和窗口呼叫分别执行

<details>
<summary>查看原文（20行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[dsh-pet/src/client/notify.ts:153-178](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/client/notify.ts#L153-L178)

通知授权和活跃状态门控

<details>
<summary>查看原文（26行）</summary>

```text
/** 发一条系统通知；总开关关闭、环境不支持、未授权或本页正在看时静默跳过。
 * 日志只在门之后记录：被拦下的触发不产生「弹窗」日志。 */
function toast(title: string, body?: string, icon?: string, sessionId?: string): void {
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
  }
}

/**
 * 帧 → toast 并发出；未知帧静默跳过，帧里的 sessionId 一并透传给点击行为。
 * 标题优先用会话名：同一个宿主上可以并行跑多条会话，通知里必须能认出是哪一条回来了。
 */
function toastFrame(frame: NotifyFrame): void {
  const sessionId = typeof frame.sessionId === 'string' ? frame.sessionId : undefined;
```

</details>

#### 缺口

- 未见同版本对两个并行待确认会话的独立验收。
  **影响**：不能确认事件、导航与桌面通知权限在用户环境都成功。
  **进一步探讨**：在隔离宿主产生两条不同来源的模拟待办，用通知点击分别核对原 session。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 唤起改动能保证什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

桌面调用在宿主读取配置协议名，按平台启动 opener。Windows 按系统目录选 shell 程序，另外规避 Electron 以纯 Node 模式运行的继承变量；macOS 与 Linux 用各自系统入口。协议归属仍由系统环境决定，客户端已移除从页面直接开固定协议的第二条路，以避免正确窗口被另一个接管相同协议的应用替代。Electron 路径从服务端拿到响应体，要求 2xx 和 revealed 才是肯定提示；宿主在子进程发出 spawn 即答成功，不能证明目标应用已前置。普通浏览器另外尝试宿主浏览器激活。相对「所有失败直接兜底」，目前优先避免叫错应用，却会在 opener 未引起真正前置时静默失败。审批入口仍要看正确会话和实际窗口。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/routes/reveal.ts:23-40](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/routes/reveal.ts#L23-L40)

从实际配置读协议与请求动作限制

<details>
<summary>查看原文（18行）</summary>

```text
function revealSchemeOf(deps: PetRouteDeps): string | undefined {
  try {
    const scheme = readAllConfig(deps.configPaths).main?.revealScheme;
    return typeof scheme === 'string' ? scheme : undefined;
  } catch {
    // 配置读取失败＝安装损坏；唤起仍按缺省协议走，不把一次读盘故障变成 POST 失败。
    return undefined;
  }
}

/** 桌面窗口唤起领域：未命中返回 undefined，命中返回应答。 */
export async function handleRevealRoutes(deps: PetRouteDeps, input: RouteInput): Promise<RouteResult | undefined> {
  if (input.rest === 'reveal') {
    // 只有 POST：GET 会被浏览器预取/缓存，唤起窗口有副作用，必须是显式动作。
    if (input.method !== 'POST') return methodNotAllowed();
    const outcome = await revealDesktopWindow(revealSchemeOf(deps), deps.log);
    if (outcome.revealed) return okResult({ revealed: true });
    return okResult({ revealed: false, reason: outcome.reason });
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/host/reveal.ts:46-70](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/reveal.ts#L46-L70)

按平台构造系统入口并限制继承环境

<details>
<summary>查看原文（25行）</summary>

```text
export function revealCommand(
  platform: NodeJS.Platform,
  scheme: string,
  systemRoot = process.env.SystemRoot || process.env.WINDIR || 'C:\\Windows',
): { command: string; args: string[] } {
  // win32 分支必须用 win32.join：语义上是 Windows 路径，拼在别的平台上跑测试也不能出现混合分隔符。
  const url = revealUrl(scheme);
  if (platform === 'win32') return { command: win32.join(systemRoot, 'explorer.exe'), args: [url] };
  if (platform === 'darwin') return { command: 'open', args: [url] };
  return { command: 'xdg-open', args: [url] };
}

/**
 * 组装给子进程用的环境：去掉 `ELECTRON_RUN_AS_NODE`。
 *
 * 宿主自己就是被这个变量以纯 Node 模式拉起来的；透传下去，协议处理器（DSH 的 exe）会以 node 模式
 * 跑、开不了窗口，然后立刻退出——协议空转，连日志都没有（与 issue #63 同一个坑）。
 *
 * @param base - 起始环境（通常是 `process.env`）。
 * @returns 副本；`base` 本身不被修改。
 */
export function openerEnv(base: NodeJS.ProcessEnv): NodeJS.ProcessEnv {
  const env: NodeJS.ProcessEnv = { ...base };
  delete env.ELECTRON_RUN_AS_NODE;
  return env;
```

</details>

**依据 3 · 源码核查**：[dsh-pet/src/host/reveal.ts:101-118](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/reveal.ts#L101-L118)

收到 spawn 即答复，非实际前台回执

<details>
<summary>查看原文（18行）</summary>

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
    });
```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/shared/focus.ts:17-46](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/shared/focus.ts#L17-L46)

按 HTTP 与 revealed 双条件解释结果

<details>
<summary>查看原文（30行）</summary>

```text
/**
 * `/reveal` 的应答是否算「窗口已（被）唤起」。
 *
 * 宿主把「本该做但没做成」也回 200（`revealed:false`，例如 spawn 失败）：只看状态码会把失败当成功。
 *
 * @param status - HTTP 状态码。
 * @param body - 已解析的 JSON；解析失败时传 `undefined`。
 * @returns 仅当 2xx 且 `revealed === true` 时为 true。
 */
export function revealSucceeded(status: number, body: unknown): boolean {
  if (status < 200 || status >= 300) return false;
  return typeof body === 'object' && body !== null && (body as { revealed?: unknown }).revealed === true;
}

/**
 * 请宿主把窗口叫回前台。
 *
 * 失败不抛：窗口没被点亮不该连累刚刚切好的会话，调用方也不需要为它分支。
 *
 * @param routePath - 宿主路由前缀（浏览器侧 `ROUTE_PATH`，桌面 helper 侧为 `BASE`）。
 * @returns 宿主是否确认已经唤起。
 */
export async function revealHost(routePath: string): Promise<boolean> {
  try {
    const response = await fetch(routePath + '/reveal', { method: 'POST' });
    const body: unknown = await response.json().catch(() => undefined);
    return revealSucceeded(response.status, body);
  } catch {
    // 网络层失败（旧版宿主没有该路由）与「没做成」同一处理：调用方不需要区分。
    return false;
```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/client/notify.ts:132-142](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/client/notify.ts#L132-L142)

浏览器分流及不再直接使用页内协议兜底

<details>
<summary>查看原文（11行）</summary>

```text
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
```

</details>

#### 缺口

- 未执行跨宿主协议绑定和失焦的现场回归。
  **影响**：客户端仍无法从成功回执判断任务窗口真的在前台。
  **进一步探讨**：分别记录点击、导航实际会话、opener 回执及窗口前台归属。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 聊天与记忆的读写边界如何？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

面向宠物的聊天是额外工作流，依赖宿主模型和凭据。聊天记录按条目与宠物身份保存到本地 memory.json，并在有界的最近轮次中组织模型上下文。生成开始记录删除代数，持锁写回时若期间清除了该宠物记录就跳过；这是阻止迟到生成恢复旧本地状态的设计。可配置 provider 的异步捕获另有生命周期；PowerContext 实现有独立配置的远程调用，选择它时应单独验证存储与清理。任务通知验证可以只用宿主事件，聊天成功、是否消耗模型费用以及远端记忆服务是否可用均不应替代待办回跳验收。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/index.ts:47-57](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/index.ts#L47-L57)

宿主模型、凭据和命令注入

<details>
<summary>查看原文（11行）</summary>

```text
export const name = 'pet';
/** 需要注入的服务：webServer（路由）+ agentDefaultModel（当前服务商）+ credentials（凭证）+ llm（对话模型调用）+ commands（/balance 斜杠命令）+ connection（桌面 Helper「打开 AI 设置」用的已鉴权站点 URL） */
export const inject = ['webServer', 'agentDefaultModel', 'credentials', 'llm', 'commands', 'connection'];

/** 检索查询的改写提示词：结合最近几轮还原指代，只要一条能拿去检索的查询，不要解释、不要多行。 */
const REWRITE_QUERY_SYSTEM =
  '把用户这句话改写成一条用于检索长期记忆的查询：结合最近几轮对话还原「它」「那个」「继续」这类指代，保留检索需要的名词与限定词，去掉寒暄、语气词与称呼，不要解释、不要引号、不要换行。只输出这条查询本身。';

/** 宿主插件主体：注册 `/dsh-pet-7340` 前缀路由与斜杠命令（/balance /pet /chat）；ctx 暂用 any（peer 类型包本地不可解析）。 */
// eslint-disable-next-line @typescript-eslint/no-explicit-any -- DSH 注入的 ctx（webServer/locale 等 service 无静态类型）
export function apply(ctx: any): void {
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/host/plugin/chat-memory.ts:118-151](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/plugin/chat-memory.ts#L118-L151)

本地记录位置和坏文件处理

<details>
<summary>查看原文（34行）</summary>

```text
  const memoryPath = join(userRoot, 'memory.json');

  // 对话写操作串行队列：read-modify-write 排队执行，防两端同时对话时交错写盘
  let chatQueue: Promise<void> = Promise.resolve();

  /** 每只宠物的删除代数：对话开始时记下，写回前比对，变了说明生成期间历史被删过。 */
  const deletedEpoch = new Map<string, number>();

  /** 读记忆文件：不存在 → 空；解析失败/根不是对象 → 记日志 + 空记忆（不备份、不改写源文件） */
  const readMemory = async (): Promise<Record<string, Record<string, { messages: ChatMemoryMessage[] }>>> => {
    let raw: string;
    try {
      raw = await readFile(memoryPath, 'utf8');
    } catch {
      return {}; // 文件不存在 = 尚无记忆
    }
    try {
      const parsed = JSON.parse(raw) as Record<string, unknown>;
      if (!parsed || typeof parsed !== 'object' || Array.isArray(parsed)) throw new Error('not an object');
      return parsed as Record<string, Record<string, { messages: ChatMemoryMessage[] }>>;
    } catch (e) {
      log.error(
        `dsh-pet: 记忆文件无法解析（对话将从头开始）：${memoryPath}（${e instanceof Error ? e.message : String(e)}）`,
      );
      return {};
    }
  };

  const writeMemory = async (mem: Record<string, Record<string, { messages: ChatMemoryMessage[] }>>): Promise<void> => {
    await mkdir(userRoot, { recursive: true });
    await writeFile(memoryPath, JSON.stringify(mem, null, 2), 'utf8');
  };

  /** 把一次读写封进串行队列（同进程内防交错），返回 fn 的结果 */
```

</details>

**依据 3 · 源码核查**：[dsh-pet/src/host/plugin/chat-memory.ts:223-237](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/plugin/chat-memory.ts#L223-L237)

提供器捕获走独立异步分支

<details>
<summary>查看原文（15行）</summary>

```text
   * @param provider - 本轮生效的实现；与召回同一个，避免写到别处。
   * @param turn - 本轮问答与元信息；action/image 只是名字，不含素材本体。
   */
  const captureTurn = (provider: ChatMemoryProvider, turn: CaptureTurn): void => {
    const capture = provider.capture;
    if (!capture) return;
    void Promise.resolve()
      .then(() => capture.call(provider, turn))
      .catch((error) => {
        log.warn(
          '[dsh-pet] 记忆接收失败 id=' + provider.id + '：' + (error instanceof Error ? error.message : String(error)),
        );
      });
  };

```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/host/plugin/chat-memory.ts:378-407](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/plugin/chat-memory.ts#L378-L407)

分桶、持锁和删除代数

<details>
<summary>查看原文（30行）</summary>

```text
  const writeTurn = (args: {
    petId: string;
    entryKey: string;
    text: string;
    reply: GeneratedTurn;
    image?: PetImageRef;
    ts: number;
    epochAtStart: number;
  }): Promise<boolean> =>
    withMemoryLock(async () => {
      if ((deletedEpoch.get(args.petId) ?? 0) !== args.epochAtStart) return false;
      const mem = await readMemory();
      // 坏结构（数组/标量）按空桶重建；messages 不是数组的条目按新会话处理，避免 push 到坏对象上崩溃
      const bucket =
        mem[args.entryKey] && typeof mem[args.entryKey] === 'object' && !Array.isArray(mem[args.entryKey])
          ? mem[args.entryKey]
          : (mem[args.entryKey] = {});
      const existing = bucket[args.petId];
      if (existing !== undefined && (!existing || !Array.isArray(existing.messages))) {
        log.error(`[dsh-pet] 记忆结构异常（messages 不是数组）pet=${args.petId}，按新会话处理：${memoryPath}`);
      }
      const entry = existing && Array.isArray(existing.messages) ? existing : (bucket[args.petId] = { messages: [] });
      // 用户上传的图只存不送：记忆要能还原「这一轮带过图」（聊天记录存档），但不把图本体重发给模型；
      // AI 配的图只回填名称标记（见 chat.ts 的 historyMarkersOf），同样不带图本体。
      entry.messages.push({
        role: 'user',
        content: args.text,
        ts: args.ts,
        ...(args.image ? { image: args.image } : {}),
      });
```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/host/memory/powercontext.ts:214-246](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/memory/powercontext.ts#L214-L246)

可选提供器走额外网络服务

<details>
<summary>查看原文（33行）</summary>

```text
  readonly timeoutMs: number;
}

/**
 * 发一次 JSON 请求。
 *
 * 超时、断网、非 2xx、响应不是 JSON 一律回 `undefined`——调用方只按「这步没成」处理。
 * 错误只记端点与状态码：地址里可能带内网主机名，令牌更是不该出现在日志里。
 *
 * @param deps - 取地址与令牌。
 * @param call - 方法、路径、请求体与本次超时。
 * @returns 解析后的 JSON 值，未校验形状（调用方逐字段判）。
 */
async function callApi(deps: PowerContextDeps, call: ApiCall): Promise<unknown> {
  const base = deps.endpoint().trim().replace(/\/+$/, '');
  if (base === '') return undefined;
  const token = deps.token().trim();
  try {
    const response = await fetch(base + call.path, {
      method: call.method,
      headers: {
        'content-type': 'application/json',
        ...(token === '' ? {} : { authorization: 'Bearer ' + token }),
      },
      ...(call.body === undefined ? {} : { body: JSON.stringify(call.body) }),
      signal: AbortSignal.timeout(call.timeoutMs),
    });
    if (!response.ok) {
      defaultLog(
        'warn',
        'dsh-pet: PowerContext ' + call.method + ' ' + call.path.split('?')[0] + ' 返回 HTTP ' + response.status,
      );
      return undefined;
```

</details>

#### 缺口

- 没有同一次生成跨本地清除与外部服务清除的实测。
  **影响**：不能用本地记录消失推断远端同时清理。
  **进一步探讨**：只用合成消息分别核对本地、模型请求和配置中的远端数据范围。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何确定哪种发行入口适用？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

真正的插件是 dsh-pet 子目录。包提供宿主 lib/index.js、浏览器 lib/client.js 和单独的桌宠命令，补丁插入实际宿主模块。宿主从声明的服务注入并登记会话监听和 HTTP；浏览器入口由宿主模块系统加载。清单列示三种 DSH 版本的作者兼容声明，并另含实际依赖范围，未实测 Desktop、Web 或独立模式的等价能力。应用素材和 Electron helper 也在不同构建路径；本轮能定位可发布范围而未拆实际制品。部署排查先确认究竟运行哪种入口和宿主版本，退出也要分别确认 Web 客户端、辅助窗口与宿主注册是否停止。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/package.json:43-75](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/package.json#L43-L75)

双端入口、独立命令和制品范围

<details>
<summary>查看原文（33行）</summary>

```text
  "type": "module",
  "main": "lib/index.js",
  "bin": {
    "dsh-pet-standalone": "lib/standalone.js"
  },
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./src/*": "./src/*",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "src",
    "assets/webm",
    "runtime/electron-helper",
    "assets/fonts",
    "assets/pic",
    "assets/memes",
    "assets/sound",
    "assets/config.jsonc",
    "assets/logo.png",
    "assets/main-character.png",
    "scripts/ensure-electron.mjs",
    "cordis.patch.yml"
  ],
```

</details>

**依据 2 · 源码核查**：[dsh-pet/package.json:114-138](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/package.json#L114-L138)

版本声明和客户端宿主依赖

<details>
<summary>查看原文（25行）</summary>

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
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "~4.1.0",
    "@deepseek-ai/dsh-agent-default-model": "^0.2.0-rc.1",
    "@deepseek-ai/dsh-client-connection": "^0.2.0-rc.1",
    "@deepseek-ai/dsh-client-ui-primitives": "^0.2.0-rc.1",
    "@deepseek-ai/dsh-commands": "^0.2.0-rc.1",
    "@deepseek-ai/dsh-credentials": "^0.2.0-rc.1",
```

</details>

**依据 3 · 源码核查**：[dsh-pet/cordis.patch.yml:23-25](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/cordis.patch.yml#L23-L25)

DSH 宿主装配位置

```text
- insert:
    - id: dsh-pet
      name: 'dsh-pet'             # 模块名：解析到 lib/index.js
```

**依据 4 · 源码核查**：[dsh-pet/tsdown.config.mjs:39-62](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/tsdown.config.mjs#L39-L62)

双端入口的源文件与构建目标

<details>
<summary>查看原文（24行）</summary>

```text
    entry: {
      client: 'src/client/index.ts',
    },
    external: [/^@deepseek-ai\//, /^@electron\//, /^node:/],
    // 浏览器半侧必须能被**重复执行**：DSH 把 lib/client.js 当经典脚本加载，而 bundle
    // 重建后（HMR 换 rev）或 combo 请求重试时，同一个文件会在同一页面里再执行一次。
    // 经典脚本的顶层 const/let/function 落在页面的全局词法作用域，第二次解析直接
    // SyntaxError（Identifier 'PET_DISPLAYS' has already been declared），entry 激活
    // 失败 → 桌宠 overlay 与设置页插槽都不注册，只能刷新才恢复。因此整份产物包一层
    // IIFE，让所有模块体声明留在函数作用域内；前导 ';' 抵消 combo 拼接（多个插件
    // bundle 连成一个脚本）时的 ASI 歧义。
    outputOptions: { banner: ';(()=>{', footer: '})();' },
  },
  {
    ...shared,
    // 宿主半侧保持 ESM（由 DSH 的 Loader import），绝不能包 IIFE。
    entry: {
      index: 'src/host/index.ts',
    },
    external: [/^@deepseek-ai\//, /^@electron\//, /^node:/],
  },
  {
    ...shared,
    // 独立模式只在 Node ≥ 22.12 上运行（package.json 的 engines 已声明），因此目标可以是 es2022：
```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/host/index.ts:225-245](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/index.ts#L225-L245)

宿主实际接线

<details>
<summary>查看原文（21行）</summary>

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
    scheduleTerminalCleanup,
    terminalTimers,
    toolsInFlight,
    turnFlags,
    workStatus,
  });

  registerBalanceCommand({ ctx, effectivePetList, refreshBalance, sleep, sleepRefusalText });

```

</details>

#### 缺口

- 未核验已发布制品与各运行模式的功能交集。
  **影响**：不能把 Web 的行为归于所有桌面或独立版本。
  **进一步探讨**：对具体制品读取包入口，并在目标载体核对通知和窗口实例。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 风级兼容实际影响哪一条链路？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

天气模块优先向 UAPI 获取城市及观测数据，按成功结果缓存并合并在途请求；手工城市优先，失败时按条件转到城市查询或经 IP 定位的备选天气链。新版 wind_power 解析先识别中文风名，再识别区间并取对应两级速度的均值，之后识别数值；范围越界会钳制，空值或无法识别落到 0。输出是基于风级映射的估算，既不是原始观测精确风速，也不能把回退 0 当作无风。该变更只影响天气快照与相关展示或聊天环境，不改变审批消息路由。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/environment.ts:58-90](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/environment.ts#L58-L90)

城市优先与网络回退

<details>
<summary>查看原文（33行）</summary>

```text
export async function currentEnvironment(deps: EnvironmentDeps = {}): Promise<EnvironmentFacts> {
  // 配置的城市优先：用户既然写了，就不该再让 IP 归属地库替他决定
  const city = (deps.city ?? cityProvider() ?? '').trim();
  try {
    // 首选 UAPI：一次请求同时给城市与天气，省掉「IP 定位 + 地名搜索」两次往返；
    // 它的 IP 定位实测比 ip-api 准（同一个教育网出口，它给南昌、ip-api 给上海）
    const uapi = await fetchUapiWeather(city === '' ? deps : { ...deps, city });
    if (uapi !== null) {
      return {
        ...(uapi.region === '' ? {} : { region: uapi.region }),
        city: uapi.city,
        weather: uapi.weather,
      };
    }
    // 配了城市：UAPI 不可用就直接按城市名查，跳过 IP 定位——用户已经说了在哪，
    // 再让 IP 库投票只会把它改回省会或邻市
    if (city !== '') {
      const weather = await queryWeather(city, deps);
      return weather === null ? { city } : { city: weather.city, weather };
    }
    // 回落：自建链路（IP 定位 → 地名搜索 → 天气）
    const located = await locateCity(deps);
    if (located === null) return {};
    const weather = await queryWeather(located.city, deps);
    return {
      ...(located.region === '' ? {} : { region: located.region }),
      city: located.city,
      ...(weather === null ? {} : { weather }),
    };
  } catch {
    // 两条链路都自带兜底，走到这里只可能是意料外的事：宁可不写，也别让这一句对话挂掉
    return {};
  }
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/host/uapi.ts:140-150](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/uapi.ts#L140-L150)

缓存成功结果并复用在途请求

<details>
<summary>查看原文（11行）</summary>

```text
export async function fetchUapiWeather(deps: UapiDeps = {}): Promise<UapiEnvironment | null> {
  const now = deps.now ?? Date.now;
  if (deps.force !== true && cached !== null && now() - cached.at < CACHE_TTL_MS) return cached.value;
  if (inFlight !== null) return inFlight;
  const pending = requestUapi(deps)
    .then((value) => {
      if (value !== null) cached = { value, at: now() };
      return value;
    })
    .finally(() => {
      inFlight = null;
```

</details>

**依据 3 · 源码核查**：[dsh-pet/src/host/uapi.ts:182-201](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/uapi.ts#L182-L201)

天气字段选择与输出来源

<details>
<summary>查看原文（20行）</summary>

```text
  const summary = textOf(body.weather);
  const temperatureC = numOf(body.temperature);
  const humidityPercent = numOf(body.humidity);
  if (city === undefined || summary === undefined || temperatureC === undefined || humidityPercent === undefined) {
    return null;
  }
  const apparentC = numOf(body.feels_like) ?? temperatureC;
  return {
    region: textOf(body.province) ?? '',
    city,
    weather: {
      city,
      summary,
      temperatureC,
      apparentC,
      humidityPercent,
      windKph: windKphOf(textOf(body.wind_power)),
      code: wmoOf(numOf(body.weather_icon)),
      observedAt: observedAtOf(body.report_time, nowMs),
    },
```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/host/uapi.ts:205-227](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/uapi.ts#L205-L227)

中文风名、区间、数字及默认值

<details>
<summary>查看原文（23行）</summary>

```text
/**
 * 风级文本 → 风速（km/h）。
 *
 * 上游三种写法：国标风名（「微风」）、数字级（「2级」「Level 1」）、区间（「4-5」）。
 * @param text - 上游 wind_power；缺失或空白按认不出处理。
 * @returns 0–118；认不出时为 0（「无风」走 0.5，两者不混）。
 */
function windKphOf(text: string | undefined): number {
  const raw = text?.trim() ?? '';
  if (raw === '') return 0;
  const named = WIND_LEVEL_BY_NAME.get(raw);
  if (named !== undefined) return WIND_KPH_BY_LEVEL[named] ?? 0;
  const range = /(\d+)\s*[-~～至到]\s*(\d+)/.exec(raw);
  if (range !== null) {
    return (kphOfLevel(Number(range[1])) + kphOfLevel(Number(range[2]))) / 2;
  }
  const single = /(\d+)/.exec(raw);
  return single === null ? 0 : kphOfLevel(Number(single[1]));
}

/** 级数 → 风速；越界按 0–12 夹取。 */
function kphOfLevel(level: number): number {
  return WIND_KPH_BY_LEVEL[Math.min(Math.max(level, 0), WIND_KPH_BY_LEVEL.length - 1)] ?? 0;
```

</details>

#### 缺口

- 未实测上游当前响应分布和最终客户端对未知风速的呈现。
  **影响**：不能根据解析补丁承诺展示风速都来自有效观测。
  **进一步探讨**：用固定响应样例验证有效风级、无法解析和上游断开时的用户表示。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 何时值得试用以及如何证伪？

**研究主题**：新假设与验证、采用判断

#### 完整回答

可在清楚宿主形态且常用并行会话的用户中做小范围试用，先关闭与通知验收无关的聊天及天气。测试一条未通过窗口焦点打开的提醒与两个真实目标会话，分别人工确认提示、定位、窗口实际前置和审批是否可做。带 sessionId 的通知减少人工查找有明确机制；如果频率低，手工返回 DSH 的代价也小。可验证的下一步是给发起唤起、窗口前台确认和会话目标确认三个独立回执，观察是否减少漏回或叫错窗口；如果目标恢复率不提高，或用户收到更多干扰而手工复核仍不减少，应关闭通知并保留原工作流程。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/client/notify.ts:123-142](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/client/notify.ts#L123-L142)

会话导航与窗口激活有独立结果

<details>
<summary>查看原文（20行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/client/notify.ts:155-169](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/client/notify.ts#L155-L169)

提醒可能受焦点和宿主权限影响

<details>
<summary>查看原文（15行）</summary>

```text
function toast(title: string, body?: string, icon?: string, sessionId?: string): void {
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

**依据 3 · 源码核查**：[dsh-pet/src/host/reveal.ts:101-119](https://github.com/PC2005-cloud/dsh-pet/blob/390336115622748b64d8058f1f4c6039c2f2ef44/dsh-pet/src/host/reveal.ts#L101-L119)

宿主回执的可测边界

<details>
<summary>查看原文（19行）</summary>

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
    });
  });
```

</details>

#### 缺口

- 没有同条件的人因对照或漏回统计。
  **影响**：只支持有退出条件的低代价试用。
  **进一步探讨**：比较原生会话提示和宠物提醒的正确定位、漏回次数、额外注意力和耗时。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
