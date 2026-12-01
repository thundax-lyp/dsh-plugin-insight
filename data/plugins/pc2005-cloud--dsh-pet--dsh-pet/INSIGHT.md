# dsh-pet

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e314a33](https://github.com/PC2005-cloud/dsh-pet/tree/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet)

<!-- BEGIN META -->
[![GitHub ★ 6,897](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C897&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PC2005-cloud/dsh-pet) [![npm 30d 390,356](https://img.shields.io/static/v1?label=npm+30d&message=390%2C356&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet) [![最新发布 2026-11-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet)
<!-- END META -->

> **功能**：住在 DeepSeek Harness 的桌面宠物，支持动画、多开、桌面显示，并提供任务提醒和聊天。

> **亮点**：[Q01](#research-q01) 将会话来源保留到点击回跳，能用通知直接定位待办。[Q02](#research-q02) 把会话导航、桌面请求和失败回退拆开，让会话定位不依赖单一窗口路径。这是一条任务接回的集成，增益仍取决于通知到达和正确归属。

> **主要限制**：[Q02](#research-q02) 宿主成功应答只反映 opener 启动，实际窗口没有到前台时可能跳过兜底。即使弹窗成功，也须在 [Q01](#research-q01) 的会话核对中确认用户回到了原始审批。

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
  - [Q01 · 用户离开 DSH 窗口后怎样找到待处理的会话？](#detail-section-11)
  - [Q02 · 桌面唤起的回退能覆盖哪些失败？](#detail-section-12)
  - [Q03 · 聊天记忆与主工作流有什么资源和数据边界？](#detail-section-13)
  - [Q04 · 如何安装到正确的宿主与浏览器入口，试用何时退出？](#detail-section-14)
  - [Q05 · 怎样验证窗口唤起设计能减少漏回审批？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：用户在多会话执行时离开当前窗口，需要收到待审批提醒并定位原会话。合格结果是看到正确通知、切回正确会话并找到真实待办。

原有办法是直接查看宿主会话和已配置的提醒。这里比较跨窗口定位步骤，宿主既有提醒若已提供可靠的回会话能力，边际收益会收窄。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 会话通知 | 识别待处理会话 | 依赖状态轮询、前台策略和通知权限 |
| 会话跳转与窗口唤起 | 从提醒返回操作 | 依赖工作区能力与系统协议，启动回执不能证明焦点 |
| 聊天记忆 | 将可选召回用于宠物聊天 | 取决于 provider 配置与留存策略 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 宿主及兼容 peer | 挂载必需 | 驱动双端入口与会话服务 | 无法确认挂载 |
| 通知权限 | 提醒必需 | 展示系统通知 | 静默跳过 |
| Electron 与协议处理 | 桌面唤起必需 | 切回应用 | 使用界面或窗口列表手动打开 |
| 外部 provider | 可选 | 召回和捕获 | 聊天按可用请求继续 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户核对版本与权限 | 确认双端加载和通知许可 |
| 触发 | 用户在非敏感会话触发待审批事件 | 显示可识别的会话通知 |
| 回查 | 用户点击通知并确认原审批 | 失败时直接打开宿主会话列表 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 安装包和媒体占用 | 启用通知，核对宿主版本 | 耗时和大小未实测 |
| 持续使用 | 状态轮询，可选模型和外部记忆调用 | 复核误报与来源 | 单位任务费用未知 |
| 失败恢复 | 回退协议或额外请求 | 手动定位会话、检查权限 | 平台成功率未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 任务接回 | 通知传递会话 ID 并尝试打开会话 | 到达率及与原生提醒差异 |
| 桌面聚焦 | 原生 opener 与协议回退 | 实际前台切换成功率 |
| 记忆 | 召回与本地保存后的异步捕获 | 实际体验、费用及留存 |

> **思考**：[Q02](#research-q02) 宿主成功应答只反映 opener 启动，实际窗口没有到前台时可能跳过兜底。即使弹窗成功，也须在 [Q01](#research-q01) 的会话核对中确认用户回到了原始审批。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将会话来源保留到点击回跳，能用通知直接定位待办。[Q02](#research-q02) 把会话导航、桌面请求和失败回退拆开，让会话定位不依赖单一窗口路径。这是一条任务接回的集成，增益仍取决于通知到达和正确归属。

通知帧与浏览器策略分离，设置能单独控制前台打扰。源码测试覆盖命令选取、启动失败和非桌面分支，实际聚焦仍需 OS 可见结果。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 宿主成功应答只反映 opener 启动，实际窗口没有到前台时可能跳过兜底。即使弹窗成功，也须在 [Q01](#research-q01) 的会话核对中确认用户回到了原始审批。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先在匹配版本的临时 DSH 配置，用两条非敏感会话分别触发审批。观察实际通知、原会话定位和窗口切换，只打开这条路径。若漏报或跳错则回到宿主原生会话视图，独立评估外部记忆留存。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

会话通知、回跳分支和可选记忆的边界有固定源码支持。实际窗口切换与上文回报设计尚未验证。

- 已检查：作者 README、包清单、源码路径 dsh-pet/src/host/plugin/session-watch.ts、dsh-pet/src/client/pet/multi.ts、dsh-pet/src/client/notify.ts、dsh-pet/src/client/app.ts、dsh-pet/src/host/routes/reveal.ts、dsh-pet/src/host/reveal.ts、dsh-pet/src/host/reveal.test.ts、dsh-pet/src/host/plugin/chat-memory.ts、dsh-pet/src/host/memory/powercontext.ts、dsh-pet/package.json、dsh-pet/cordis.patch.yml、dsh-pet/tsdown.config.mjs、dsh-pet/src/host/index.ts、dsh-pet/src/client/index.ts 及固定范围 inventory；组件：dsh-pet。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包源码，聚焦双端接线、会话提醒、桌面调用和聊天记忆，不评估所有素材、运行时和独立桌面模式。
- 下一步：核对构建入口、事件接线、HTTP 结果、浏览器回退及 provider 调用。未执行目标代码或宿主验收。

**分析版本**

- **仓库**：[PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)
- **版本号**：0.4.9（[固定提交 e314a33](https://github.com/PC2005-cloud/dsh-pet/tree/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 可试用宿主聚焦后回报与可见失败阶段，按正确会话到达、人工操作与错误夺焦对照现有路径。如果只增加延迟或抢焦点，则取消该改动。

核对构建入口、事件接线、HTTP 结果、浏览器回退及 provider 调用。未执行目标代码或宿主验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 34 | 7061 | 5018 | 1872 | — |
| .md | source | 1 | 7 | — | — | 65 |
| .mjs | source | 15 | 1077 | 728 | 285 | — |
| .mjs | test | 7 | 1011 | 900 | 67 | — |
| .md | test | 1 | 26 | — | — | 294 |
| .js | test | 1 | 17 | 16 | 0 | — |
| .ts | test | 243 | 41417 | 34140 | 3423 | — |
| .ts | source | 434 | 54559 | 36801 | 14406 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 130](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=130&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 128](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=128&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 用户能否通过桌宠通知识别待处理会话并返回操作，核实桌面唤起和可选聊天记忆的失效条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户离开 DSH 窗口后怎样找到待处理的会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用任务是个人用户同时运行多条会话，切去别的应用后仍须识别哪个任务待审批。宿主从会话事件筛掉静音轮次，将审批或交互等事件转成通知帧并附会话 ID。前端从统一状态轮询取得帧，在通知许可和焦点门槛通过时弹窗，优先查会话名。点击尝试用工作区服务跳到原会话。相对用户手动回会话列表，这条路径减少定位步骤的可能性，但要求用户看到通知、跳对会话并找到原始审批；弹窗本身不代替审批。同一轮询窗口内的可靠到达和相对已有提醒的增益需要对照。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/plugin/session-watch.ts:313-345](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/plugin/session-watch.ts#L313-L345)

事件筛选、种类与会话标识来自宿主观察器。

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

**依据 2 · 源码核查**：[dsh-pet/src/client/pet/multi.ts:247-259](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/client/pet/multi.ts#L247-L259)

状态叶子变化触发通知。

<details>
<summary>查看原文（13行）</summary>

```text
            const hit = readEnv(leaf);
            if (hit) {
              setEnv(hit);
              setEnvTick((t) => t + 1);
            }
            return;
          }
          case 'notify':
            // 系统通知：单槽，由 host 决定保留哪一条，内部有开关与权限门。
            notifyFromFrame(leaf.data);
            return;
          case 'menu':
            // 第三方菜单快照只更新 ref，不触发渲染；同一份交给页面内菜单镜像，供 petApi7340.menuEvents 读取。
```

</details>

**依据 3 · 源码核查**：[dsh-pet/src/client/notify.ts:176-205](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/client/notify.ts#L176-L205)

焦点、权限和会话名决定展示。

<details>
<summary>查看原文（30行）</summary>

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
  const t = frameToToast(frame, sessionTitleFrom(sessionNavigator, sessionId));
  if (!t) return;
  toast(t.title, t.body, PIC(t.icon), sessionId);
}
```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/client/app.ts:100-115](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/client/app.ts#L100-L115)

向通知注入宿主工作区跳转。

<details>
<summary>查看原文（16行）</summary>

```text
      // 系统通知：host 把通知帧写进 /state 的 sections.notify，统一轮询发现变化后弹 toast。
      ctx.effect(
        () =>
          initNotify({
            // 惰性取服务：它可能晚于本插件注册；缺失时退化为只把窗口叫回前台。
            // eslint-disable-next-line @typescript-eslint/no-explicit-any -- DSH 注入服务无静态类型
            openSession: (sessionId: string) => (ctx as any).get?.('uiWorkspace')?.openSession?.(sessionId),
            // 通知标题用会话名：会话列表里那一行的 title；空白会话 / 未命名会话取到空串就返回 undefined。
            sessionTitle: (sessionId: string) => {
              // eslint-disable-next-line @typescript-eslint/no-explicit-any -- DSH 注入服务无静态类型
              const row = (ctx as any).get?.('sessions')?.list?.getSnapshot?.()?.byId?.[sessionId];
              const name = typeof row?.title === 'string' ? row.title.trim() : '';
              return name || undefined;
            },
          }),
        'dsh-pet: notifications',
```

</details>

#### 缺口

- 并发事件下的到达与正确归属未测
  **影响**：直接影响能否用它作为可靠的审批入口
  **进一步探讨**：给两个已知会话分别触发审批，与原生界面对照收到和跳对的次数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 桌面唤起的回退能覆盖哪些失败？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

点击先尝试会话导航，再调用窗口焦点，只有 Electron UA 走宿主唤起。宿主选择系统 opener，Windows 使用系统目录下的 explorer.exe，避免依赖 PATH；路由返回成功状态与 revealed 字段，客户端两者均通过才不回退。网络失败、无法解析的应答或 revealed=false 会触发隐藏 iframe 的协议导航。这个设计隔离了导航与唤起失败，也修复单看 HTTP 成功码漏掉回退的问题。剩余缺口在宿主只确认子进程已启动，尚未观察前台窗口或协议处理完成，因而可能把没切到前台判成已唤起。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/client/notify.ts:122-165](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/client/notify.ts#L122-L165)

先导航再唤起，显式失败走协议回退。

<details>
<summary>查看原文（44行）</summary>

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
  if (!/electron/i.test(navigator.userAgent)) return;
  // 叫窗口走宿主侧 `/reveal`：宿主用 explorer 转发 dsh://open，前台权限由系统 shell 转交，
  // 被别的窗口盖住时也带得起来（页内直连 `dsh://` 只有最小化场景有效）。
  void fetch(ROUTE_PATH + '/reveal', { method: 'POST' })
    .then(async (response) => {
      const body: unknown = await response.json().catch(() => undefined);
      if (!revealSucceeded(response.status, body)) openProtocolFrame();
    })
    // 网络层失败或旧版宿主没有这个路由：一样退回页内深链，至少把最小化的窗口叫回来。
    .catch(() => openProtocolFrame());
}

/**
 * `/reveal` 的应答是否算「窗口已（被）唤起」。
 *
 * 宿主把「本该做但没做成」也回 200（`revealed:false`，例如 spawn 失败），所以不能只看 `ok`：
 * 只看状态码会把失败当成成功，连页内深链兜底都不走。
 *
 * @param status - HTTP 状态码。
 * @param body - 已解析的 JSON；解析失败时传 `undefined`。
 * @returns 仅当 2xx 且 `revealed === true` 时为 true。
 */
export function revealSucceeded(status: number, body: unknown): boolean {
  if (status < 200 || status >= 300) return false;
  return typeof body === 'object' && body !== null && (body as { revealed?: unknown }).revealed === true;
}

/** 页内深链兜底：隐藏 iframe 导航 `dsh://open`，由协议拉起宿主第二实例（只对最小化有效）。 */
function openProtocolFrame(): void {
  const frame = document.createElement('iframe');
  frame.style.display = 'none';
  frame.src = 'dsh://open';
  document.body.append(frame);
  setTimeout(() => frame.remove(), 1000);
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/host/routes/reveal.ts:18-24](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/routes/reveal.ts#L18-L24)

方法限制与应用层结果。

```text
export async function handleRevealRoutes(deps: PetRouteDeps, input: RouteInput): Promise<RouteResult | undefined> {
  if (input.rest === 'reveal') {
    // 只有 POST：GET 会被浏览器预取/缓存，唤起窗口有副作用，必须是显式动作。
    if (input.method !== 'POST') return methodNotAllowed();
    const outcome = await revealDesktopWindow(deps.log);
    if (outcome.revealed) return okResult({ revealed: true });
    return okResult({ revealed: false, reason: outcome.reason });
```

**依据 3 · 源码核查**：[dsh-pet/src/host/reveal.ts:35-41](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/reveal.ts#L35-L41)

按平台选择命令并固定 Windows 路径。

```text
export function revealCommand(
  platform: NodeJS.Platform,
  systemRoot = process.env.SystemRoot || process.env.WINDIR || 'C:\\Windows',
): { command: string; args: string[] } {
  if (platform === 'win32') return { command: join(systemRoot, 'explorer.exe'), args: [REVEAL_URL] };
  if (platform === 'darwin') return { command: 'open', args: [REVEAL_URL] };
  return { command: 'xdg-open', args: [REVEAL_URL] };
```

**依据 4 · 源码核查**：[dsh-pet/src/host/reveal.ts:91-109](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/reveal.ts#L91-L109)

spawn 事件即成功，没有拿到窗口焦点反馈。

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
    child.once('error', (e) => {
      logger?.warn?.(`[dsh-pet] 唤起桌面窗口失败（${spec.command}）：${e.message}`);
      resolve({ revealed: false, reason: 'spawn-failed', message: e.message });
    });
    child.once('spawn', () => {
      // unref 之后父进程不再等它：explorer 会把请求转给 shell 再自己退出，与我们无关。
      child.unref();
      resolve({ revealed: true, command: spec.command });
    });
  });
```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/host/reveal.test.ts:102-112](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/reveal.test.ts#L102-L112)

源码测试将进程启动定义为成功，未执行此测试。

<details>
<summary>查看原文（11行）</summary>

```text
  test('进程起得来就算成功', async () => {
    const outcome = await spawnOpener({ command: process.execPath, args: ['-e', '0'] });
    assert.equal(outcome.revealed, true);
    if (outcome.revealed) assert.equal(outcome.command, process.execPath);
  });

  test('命令不存在时给出 spawn-failed 而不是抛异常', async () => {
    const rec = recordingLogger();
    const outcome = await spawnOpener({ command: 'dsh-pet-no-such-command-xyz', args: [] }, rec.logger);
    assert.equal(outcome.revealed, false);
    if (!outcome.revealed) assert.equal(outcome.reason, 'spawn-failed');
```

</details>

#### 缺口

- 缺少三平台窗口前台结果
  **影响**：无法判定新版点击后实际接回成功率
  **进一步探讨**：按窗口被遮挡、最小化和协议失效三类分别观察实际前台及会话

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 聊天记忆与主工作流有什么资源和数据边界？

**研究主题**：功能与机制、依赖、兼容与流程、效果与总成本

#### 完整回答

可选记忆通过 provider 接口参与对话。召回带等待上限，遇到失败可用原请求继续；生成后先尝试保存本地历史，只有本地保存成功才异步发送用户与回复文本等给 provider。若生成中清空历史，当前轮不保存也不发送，但回复仍返回。日志与本地清除分支能解释本地边界，已经发送的回合没有在这条流程里被撤回。审批提醒试用无须把记忆作为成功条件。启用外部记忆前须查传输、服务端保留和计费；源码无法提供单位任务成本。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/plugin/chat-memory.ts:196-232](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/plugin/chat-memory.ts#L196-L232)

召回时限与异步捕获封装。

<details>
<summary>查看原文（37行）</summary>

```text
  const recallChat = async (provider: ChatMemoryProvider, req: RecallRequest): Promise<ChatRequest | undefined> => {
    const recall = provider.recall;
    if (!recall) return undefined;
    // 竞速而不是只传 signal：provider 可以忽略 signal，核心不能因此挂住。
    const signal = AbortSignal.timeout(provider.timeoutMs ?? DEFAULT_MEMORY_TIMEOUT_MS);
    const deadline = new Promise<undefined>((resolve) => {
      signal.addEventListener('abort', () => resolve(undefined), { once: true });
    });
    try {
      const result = await Promise.race([Promise.resolve(recall.call(provider, req, signal)), deadline]);
      if (result === undefined) return undefined;
      if (!isChatRequest(result)) {
        log.warn('[dsh-pet] 记忆召回返回非法请求体 id=' + provider.id);
        return undefined;
      }
      return result;
    } catch (error) {
      log.warn(
        '[dsh-pet] 记忆召回失败 id=' + provider.id + '：' + (error instanceof Error ? error.message : String(error)),
      );
      return undefined;
    }
  };

  /**
   * 落盘后接收这一轮问答：核心不等待，失败只记实现 id 与原因。
   *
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
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/host/plugin/chat-memory.ts:528-553](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/plugin/chat-memory.ts#L528-L553)

本地写入作为新捕获门槛，保存失败仍返回回复。

<details>
<summary>查看原文（26行）</summary>

```text
    const persisted = await writeTurn({
      petId,
      entryKey: found.entry,
      text,
      reply: {
        text: generated.text,
        ...(generated.image !== undefined ? { image: generated.image } : {}),
        ...(generated.action !== undefined ? { action: generated.action } : {}),
      },
      ...(image === undefined ? {} : { image }),
      ts: now,
      epochAtStart,
    });
    if (persisted) {
      // 第三方记忆：落盘后异步接收；不等待、失败只记日志，不能影响这一轮回复。
      captureTurn(provider, {
        petId,
        userText: text,
        replyText: generated.text,
        ts: now,
        ...(generated.action !== undefined ? { action: generated.action } : {}),
        ...(generated.image !== undefined ? { image: generated.image } : {}),
      });
    } else {
      // 用户在生成期间删了历史：本轮不落盘、不通知第三方，回复照常返回。
      log.info('[dsh-pet] 生成期间历史被删除，跳过写回与接收 pet=' + petId);
```

</details>

**依据 3 · 源码核查**：[dsh-pet/src/host/memory/powercontext.ts:152-186](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/memory/powercontext.ts#L152-L186)

PowerContext 将召回与捕获交给外部接口。

<details>
<summary>查看原文（35行）</summary>

```text
  const recall = async (req: RecallRequest): Promise<ChatRequest | undefined> => {
    const scopeId = await ensureScope(req.petId);
    if (scopeId === undefined) return undefined;
    const query = await buildQuery(req);
    if (query === '') return undefined;
    // 两层并行：总耗时取较慢的那一路，不让一层慢拖成两层的和。
    const [topics, atoms] = await Promise.all([searchTopics(deps, scopeId, query), search(deps, scopeId, query)]);
    const evidence = formatEvidence({ topics, atoms });
    if (evidence === '') {
      logEmptyRecall(req.petId, topics, atoms);
      return undefined;
    }
    return { ...req.prepared, userText: evidence + '\n\n' + req.prepared.userText };
  };

  const capture = async (turn: CaptureTurn): Promise<void> => {
    const scopeId = await ensureScope(turn.petId);
    if (scopeId === undefined) return;
    // 写的是 CaptureContentSourceRequest（202 受理，抽取在服务端后台跑）。
    // source_id 只带轮次时间戳：唯一性按 (scope, source_id) 算，而 scope 已是「一只宠物一个」，重试仍得同一个 id。
    // 注意不能走 /v1/scopes/{id}/sources——那条路收的是 CreateSourceRequest，不认 scope_id 与 source_id。
    await callApi(deps, {
      method: 'POST',
      path: '/v1/sources/content',
      body: {
        scope_id: scopeId,
        source_id: 'dsh-pet:' + turn.ts,
        content: '用户：' + turn.userText + '\n宠物：' + turn.replyText,
      },
      timeoutMs: CRUD_TIMEOUT_MS,
    });
  };

  return {
    id: POWERCONTEXT_MEMORY_ID,
```

</details>

#### 缺口

- provider 实际留存与计费未知
  **影响**：无法判断敏感对话能否采用该插件的可选记忆
  **进一步探讨**：核对供应方保留协议与已发送历史的删除接口，再用非敏感对话观察

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何安装到正确的宿主与浏览器入口，试用何时退出？

**研究主题**：场景与需求、依赖、兼容与流程、采用判断

#### 完整回答

包声明 bundle patch，补丁插入宿主模块，构建配置分别接宿主和客户端源码。宿主注入 Web 服务、会话连接、默认模型、凭据、命令及 LLM。浏览器独立入口注册模块，再从工作区服务取会话导航。包清单的 Node 下限是 22.12.0，多项 DSH peer 固定在 0.2.2-rc.5；其他兼容版本来自声明。读者宜先用相符的临时配置与非敏感会话，只验证通知和回跳。若误归属、常漏提醒或唤不起，被测任务应退回会话列表，卸载前另外核对可选聊天数据留存。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/package.json:103-143](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/package.json#L103-L143)

Node、声明兼容版本、客户端和 peer 约束。

<details>
<summary>查看原文（41行）</summary>

```text
  "engines": {
    "node": ">=22.12.0"
  },
  "dependencies": {
    "@andresaya/edge-tts": "^1.9.1",
    "@anthropic-ai/sdk": "0.135.0",
    "@electron-internal/extract-zip": "^1.0.5",
    "@electron/get": "^5.1.0",
    "openai": "7.39.0",
    "zod": "4.6.7"
  },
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
    "@deepseek-ai/dsh-agent-default-model": "0.2.2-rc.5",
    "@deepseek-ai/dsh-client-connection": "0.2.2-rc.5",
    "@deepseek-ai/dsh-client-ui-primitives": "0.2.2-rc.5",
    "@deepseek-ai/dsh-commands": "0.2.2-rc.5",
    "@deepseek-ai/dsh-credentials": "0.2.2-rc.5",
    "@deepseek-ai/dsh-home-paths": "0.2.2-rc.5",
    "@deepseek-ai/dsh-host-webserver": "0.2.2-rc.5",
    "@deepseek-ai/dsh-llm": "0.2.2-rc.5",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
```

</details>

**依据 2 · 源码核查**：[dsh-pet/cordis.patch.yml:23-25](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/cordis.patch.yml#L23-L25)

插件模块挂载声明。

```text
- insert:
    - id: dsh-pet
      name: 'dsh-pet'             # 模块名：解析到 lib/index.js
```

**依据 3 · 源码核查**：[dsh-pet/tsdown.config.mjs:39-59](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/tsdown.config.mjs#L39-L59)

构建两个入口。

<details>
<summary>查看原文（21行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/host/index.ts:40-55](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/index.ts#L40-L55)

宿主入口与注入条件。

<details>
<summary>查看原文（16行）</summary>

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
  const setup = createHostSetup(ctx);
  const {
    userRoot,
    log,
    configPaths,
```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/client/index.ts:17-20](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/client/index.ts#L17-L20)

浏览器工厂在宿主注册。

```text
window.__ModuleLoader__.load({
  id: 'dsh-pet',
  factory: makeFactory(),
});
```

#### 缺口

- 未确认发布包与固定源码同构
  **影响**：声明适配与实际装载仍不可互换
  **进一步探讨**：将发布包产物与入口映射独立比对，再由获授权的宿主试用者验证

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证窗口唤起设计能减少漏回审批？

**研究主题**：新假设与验证、效果与总成本、采用判断

#### 完整回答

可探索让目标宿主窗口在接到固定会话导航请求且真实换到前台后回报状态，并向用户显示「会话已切换、仍须手动打开窗口」等具体失败阶段。现有设计以进程启动作为成功，这给出了可以观测的差距。与现有回退路径在同一平台、窗口状态和任务负载下比较正确会话到达率、重复弹窗、错误夺焦与人工操作数。如果确认状态只增加等待或误抢焦点而无回查提升，应保留现有路径并由用户手动切回。需评估宿主增加回报接口的维护与权限成本。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/reveal.ts:100-107](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/host/reveal.ts#L100-L107)

目前没有宿主可见结果确认。

```text
    child.once('error', (e) => {
      logger?.warn?.(`[dsh-pet] 唤起桌面窗口失败（${spec.command}）：${e.message}`);
      resolve({ revealed: false, reason: 'spawn-failed', message: e.message });
    });
    child.once('spawn', () => {
      // unref 之后父进程不再等它：explorer 会把请求转给 shell 再自己退出，与我们无关。
      child.unref();
      resolve({ revealed: true, command: spec.command });
```

**依据 2 · 源码核查**：[dsh-pet/src/client/notify.ts:122-141](https://github.com/PC2005-cloud/dsh-pet/blob/e314a33e09d1ccab5ae9a0186c4919b5e1c686eb/dsh-pet/src/client/notify.ts#L122-L141)

现有路径将会话导航与窗口唤起拆开。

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
  if (!/electron/i.test(navigator.userAgent)) return;
  // 叫窗口走宿主侧 `/reveal`：宿主用 explorer 转发 dsh://open，前台权限由系统 shell 转交，
  // 被别的窗口盖住时也带得起来（页内直连 `dsh://` 只有最小化场景有效）。
  void fetch(ROUTE_PATH + '/reveal', { method: 'POST' })
    .then(async (response) => {
      const body: unknown = await response.json().catch(() => undefined);
      if (!revealSucceeded(response.status, body)) openProtocolFrame();
    })
    // 网络层失败或旧版宿主没有这个路由：一样退回页内深链，至少把最小化的窗口叫回来。
    .catch(() => openProtocolFrame());
```

</details>

#### 缺口

- 尚无可访问的宿主聚焦回报接口证据
  **影响**：方案可能需要宿主协作而无法仅改插件
  **进一步探讨**：先查正式 IPC 或窗口聚焦事件，再编制跨平台对照

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
