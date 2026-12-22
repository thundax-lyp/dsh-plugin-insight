# dsh-pet

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[41adc39](https://github.com/PC2005-cloud/dsh-pet/tree/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet)

<!-- BEGIN META -->
[![GitHub ★ 7,368](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C368&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PC2005-cloud/dsh-pet) [![npm 30d 246,105](https://img.shields.io/static/v1?label=npm+30d&message=246%2C105&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet) [![最新发布 2026-12-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet)
<!-- END META -->

> **功能**：在 DSH 网页和桌面展示宠物，联动会话状态、待办、聊天和余额查询。

> **亮点**：审批携带来源，用户可从提示回到相关会话。完成状态延迟检查活动任务，有助于区分轮次结束与任务结束。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：进程启动无法证明焦点正确，提醒状态写入也无法确认用户已看到气泡。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 用户在别的窗口工作时如何找回待审批的会话？](#detail-section-11)
  - [Q02 · 任务结束和窗口唤起分别能证明什么？](#detail-section-12)
  - [Q03 · 待办提醒和宠物聊天分别需要什么投入？](#detail-section-13)
  - [Q04 · 怎样验证回到正确会话比窗口弹出更有用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：并行任务中的用户可借宠物提醒找回需要回复的会话。[Q01](#research-q01)

人工逐个查看标签能直接核实待办，代价是频繁切换。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话提示 | 定位审批 | 受自动化静默影响 |
| 待办提醒 | 到期显示气泡 | 需要在线端与可用宠物 |
| 聊天和余额命令 | 按需交互 | 相关模型和凭据需配置 |
| 桌面唤起 | 请求显示宿主 | 无法确认实际焦点 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 服务与加载器 | 必需 | 挂载两端 | 无法显示会话联动 |
| 活动客户端 | 待办必需 | 接收气泡 | 跳过该次检查 |
| 可用模型 | 聊天需要 | 生成宠物回复 | 聊天失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核对网页插件与测试会话 | 确认覆盖层可见 |
| 验证 | 用户点击模拟审批 | 核对会话与工具名称 |
| 退出 | 用户关闭提示并停用助手 | 改用宿主列表 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 助手下载与存储量未知 | 配置显示和通知 | 平台兼容待测 |
| 持续 | 常驻资源与模型费用未知 | 处理提示及聊天历史 | 干扰程度待测 |
| 恢复 | 重新加载消耗未测 | 人工查找会话 | 聚焦可能失败 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 审批定位 | 通知携带来源 | 真实落点 |
| 待办 | 在线时尝试写气泡 | 是否阅读 |

> **思考**：进程启动无法证明焦点正确，提醒状态写入也无法确认用户已看到气泡。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：审批携带来源，用户可从提示回到相关会话。完成状态延迟检查活动任务，有助于区分轮次结束与任务结束。[Q01](#research-q01) [Q02](#research-q02)

延迟判定结合代际检查，可避免旧事件覆盖新活动；查询异常仍放行是可靠性边界。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

进程启动无法证明焦点正确，提醒状态写入也无法确认用户已看到气泡。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

建议观察。在两个模拟会话中验证导航和通知范围，出现误跳或漏报时停用提醒并回到宿主清单。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码覆盖桌宠双端入口、通知、待办和聊天写回。未执行插件。 点击后比对工作区会话标识或可减少误跳，若误跳未降则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 dsh-pet/package.json、dsh-pet/cordis.patch.yml、dsh-pet/tsdown.config.mjs、dsh-pet/src/host/index.ts、dsh-pet/src/host/plugin/session-watch.ts、dsh-pet/src/host/notify-events.ts、dsh-pet/src/client/app.ts、dsh-pet/src/client/notify.ts、dsh-pet/src/host/plugin/completion-settle.ts、dsh-pet/src/shared/focus.ts、dsh-pet/src/host/reveal.ts、dsh-pet/src/client/index.ts、dsh-pet/src/host/plugin/todo-reminders.ts、dsh-pet/src/host/plugin/chat-memory.ts 及固定范围 inventory；组件：dsh-pet。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码覆盖桌宠双端入口、通知、待办和聊天写回。未执行插件。
- 下一步：分别记录窗口激活、目标会话和最终审批。

**分析版本**

- **仓库**：[PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)
- **版本号**：0.4.14（[固定提交 41adc39](https://github.com/PC2005-cloud/dsh-pet/tree/41adc398ee51c7cd966e01f8d97a906c7a363199)）
- **版本日期**：2026-12-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

点击后比对工作区会话标识或可减少误跳，若误跳未降则放弃。[Q04](#research-q04)

分别记录窗口激活、目标会话和最终审批。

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

[![近30天新建 56](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=56&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 63](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=63&color=737b86&logo=github)](https://github.com/PC2005-cloud/dsh-pet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：桌宠提示能否帮助用户准确找回待办会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户在别的窗口工作时如何找回待审批的会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

并行跑多个任务的开发者通常要逐个回看 DSH 标签。子包的宿主模块监听会话事件，把审批的工具名、原因以及可识别的会话标识装进通知，客户端将通知交给提示层，点击可请求工作区打开对应会话。用户仍须在宿主确认审批内容。来源明确的子代理和静默自动化轮次可能不发通知，因此不能把它当作所有任务的审批清单。与固定时间回看相比，增量在于从提醒直接定位原会话。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/package.json:2-5](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/package.json#L2-L5)

桌宠用途

```text
  "name": "dsh-pet",
  "version": "0.4.14",
  "description": "吃白饭的蓝色大肥鱼，赖在 DeepSeek Harness 里不走了。平时爱玩魔方、爱吃各种零食、偶尔打个盹，闲不住就在桌面上溜达两圈，被你拖来甩去也照旧赖着；你忙起来它跟着忙前忙后，也会帮你打理余额钱包，闲下来爱碎碎念，还乐意陪你唠两句。",
  "icon": "assets/logo.png",
```

**依据 2 · 源码核查**：[dsh-pet/cordis.patch.yml:23-25](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/cordis.patch.yml#L23-L25)

挂载子包

```text
- insert:
    - id: dsh-pet
      name: 'dsh-pet'             # 模块名：解析到 lib/index.js
```

**依据 3 · 源码核查**：[dsh-pet/tsdown.config.mjs:38-57](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/tsdown.config.mjs#L38-L57)

宿主和网页构建映射

<details>
<summary>查看原文（20行）</summary>

```text
    ...shared,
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
```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/host/index.ts:231-250](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/index.ts#L231-L250)

注册会话观察与余额命令

<details>
<summary>查看原文（20行）</summary>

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

**依据 5 · 源码核查**：[dsh-pet/src/host/plugin/session-watch.ts:318-344](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/session-watch.ts#L318-L344)

筛选事件并附加会话标识

<details>
<summary>查看原文（27行）</summary>

```text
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

**依据 6 · 源码核查**：[dsh-pet/src/host/notify-events.ts:164-170](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/notify-events.ts#L164-L170)

审批事件生成通知

```text
    case 'approval/asked': {
      const data = event.data ?? {};
      return {
        type: 'approval/requested',
        ...(typeof data.toolName === 'string' && data.toolName ? { toolName: data.toolName } : {}),
        ...(typeof data.reason === 'string' && data.reason ? { reason: data.reason } : {}),
      };
```

**依据 7 · 源码核查**：[dsh-pet/src/client/app.ts:101-109](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/app.ts#L101-L109)

连接工作区导航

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
```

**依据 8 · 源码核查**：[dsh-pet/src/client/notify.ts:230-245](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/notify.ts#L230-L245)

提示入口与设置

<details>
<summary>查看原文（16行）</summary>

```text
/** 一帧通知 → toast；由容器统一轮询 `/state` 发现 `sections.notify` 变化后调用。 */
export function notifyFromFrame(frame: unknown): void {
  toastFrame(frame as NotifyFrame);
}

/**
 * 初始化通知引擎：记住会话跳转器、读总开关、兜底申请权限并跟踪页面聚焦；不做轮询。
 * @param navigator - 会话跳转与命名服务；不传时点击只叫窗口、标题回落固定文案。
 * @returns 释放函数，摘掉聚焦监听。
 */
export function initNotify(navigator?: SessionNavigator): () => void {
  sessionNavigator = navigator;
  // 总开关读成品配置（拉取失败不阻塞，默认开启）；之后由设置页保存后 reloadNotifications 重读。
  void readNotifySettings().then((settings) => {
    notifyEnabled = settings.enabled;
    notifyWhenFocused = settings.whenFocused;
```

</details>

#### 缺口

- 没有真实系统通知投递数据。
  **影响**：不能保证用户看见审批。
  **进一步探讨**：用两条测试会话记录通知标识和实际落点。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 任务结束和窗口唤起分别能证明什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

并行工具尚未返回时，气泡可继续展示活动任务。轮次结束后先等待，再查询是否仍有工作；代际变化会作废旧判断，但查询异常时仍可提交成功状态。点击通知则先尝试打开会话，即使跳转失败也继续唤起窗口。浏览器分支请求宿主聚焦，桌面分支请求重新唤起。后者仅在请求成功且正文明确成功时返回真，然而宿主以启动进程事件作为成功依据，点击处也未等待结果。故前台窗口出现、正确会话可见和所有任务结束要分别判断。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/host/plugin/session-watch.ts:103-113](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/session-watch.ts#L103-L113)

活动工具详情优先

<details>
<summary>查看原文（11行）</summary>

```text
    return { task: phase.detail, keepWorking: true };
  }
  const pending = ledger.get(sessionId);
  // 缺标识的结果只释放一个匿名条目：不猜它是哪个具名调用，宁可少记一条也不删错别人的。
  const key = phase.callId ?? [...(pending?.keys() ?? [])].find((id) => typeof id === 'symbol');
  if (key !== undefined) pending?.delete(key);
  const remaining = [...(pending?.values() ?? [])];
  if (pending?.size === 0) ledger.delete(sessionId);
  const active = remaining.pop();
  if (active !== undefined) return { task: active, keepWorking: true };
  return { task: lastTodo, keepWorking: false };
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/host/plugin/session-watch.ts:271-276](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/session-watch.ts#L271-L276)

延迟更新成功状态

```text
        // 完成态先挂起：与通知同口径，确认这条会话确实没活了才写；有活什么都不写（不合成状态）。
        settle.schedule(sessionId, () => {
          if (!workStatus.setState(sessionId, 'success', seq)) return;
          publishWorkStatus();
          scheduleTerminalCleanup(sessionId);
        });
```

**依据 3 · 源码核查**：[dsh-pet/src/host/plugin/completion-settle.ts:68-89](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/completion-settle.ts#L68-L89)

异常放行与代际检查

<details>
<summary>查看原文（22行）</summary>

```text
  const schedule = (sessionId: string, commit: () => void): void => {
    if (disposed) return;
    invalidate(sessionId); // 代际 +1：之后任何事件再 invalidate 都会让这次判定作废
    const generation = generations.get(sessionId) ?? 0;
    const timer = setTimeout(() => {
      timers.delete(sessionId);
      void (async () => {
        try {
          if (await deps.hasRunningWork(sessionId)) {
            // 有活：不写、不清理、不补发；本次判定到此为止，释放键。
            release(sessionId, generation);
            return;
          }
        } catch {
          /* 判据抛错按放行处理，与通知链路一致 */
        }
        if (disposed || generations.get(sessionId) !== generation) return;
        commit();
        release(sessionId, generation);
      })();
    }, delayMs);
    timers.set(sessionId, timer);
```

</details>

**依据 4 · 源码核查**：[dsh-pet/src/client/notify.ts:124-142](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/notify.ts#L124-L142)

导航失败仍继续请求聚焦

<details>
<summary>查看原文（19行）</summary>

```text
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

**依据 5 · 源码核查**：[dsh-pet/src/shared/focus.ts:24-28](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/shared/focus.ts#L24-L28)

明确检查响应正文

```text
 * @returns 仅当 2xx 且 `revealed === true` 时为 true。
 */
export function revealSucceeded(status: number, body: unknown): boolean {
  if (status < 200 || status >= 300) return false;
  return typeof body === 'object' && body !== null && (body as { revealed?: unknown }).revealed === true;
```

**依据 6 · 源码核查**：[dsh-pet/src/host/reveal.ts:104-119](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/reveal.ts#L104-L119)

成功仅代表进程启动

<details>
<summary>查看原文（16行）</summary>

```text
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

- 未在桌面和浏览器分别测量前台焦点。
  **影响**：可能唤起窗口却没有切到预期目标。
  **进一步探讨**：对照目标会话、可见窗口和工作清单，记录三者不一致的次数。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 待办提醒和宠物聊天分别需要什么投入？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

包发布范围含桌面助手，网页宠物通过宿主加载器与覆盖层展示。提醒循环读取等待客户端数，无监听者时跳过；到期后还要有未休眠且未被占用的宠物。写入气泡后才标记已提醒，语音受独立开关控制，没有看到用户确认步骤。监听事件本身不必生成聊天回复，启用聊天则涉及模型调用、历史读取和生成后的本地记录。只想跟踪审批时应先关闭无关播报并避免额外聊天，减少打扰和历史维护。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/package.json:43-74](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/package.json#L43-L74)

导出与助手文件范围

<details>
<summary>查看原文（32行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[dsh-pet/src/host/index.ts:50-58](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/index.ts#L50-L58)

宿主服务要求

```text
export const inject = ['webServer', 'agentDefaultModel', 'credentials', 'llm', 'commands', 'connection'];

/** 检索查询的改写提示词：结合最近几轮还原指代，只要一条能拿去检索的查询，不要解释、不要多行。 */
const REWRITE_QUERY_SYSTEM =
  '把用户这句话改写成一条用于检索长期记忆的查询：结合最近几轮对话还原「它」「那个」「继续」这类指代，保留检索需要的名词与限定词，去掉寒暄、语气词与称呼，不要解释、不要引号、不要换行。只输出这条查询本身。';

/** 宿主插件主体：注册 `/dsh-pet-7340` 前缀路由与斜杠命令（/balance /pet /chat）；ctx 暂用 any（peer 类型包本地不可解析）。 */
// eslint-disable-next-line @typescript-eslint/no-explicit-any -- DSH 注入的 ctx（webServer/locale 等 service 无静态类型）
export function apply(ctx: any): void {
```

**依据 3 · 源码核查**：[dsh-pet/src/client/index.ts:17-20](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/index.ts#L17-L20)

客户端工厂

```text
window.__ModuleLoader__.load({
  id: 'dsh-pet',
  factory: makeFactory(),
});
```

**依据 4 · 源码核查**：[dsh-pet/src/client/app.ts:190-199](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/app.ts#L190-L199)

覆盖层和设置

<details>
<summary>查看原文（10行）</summary>

```text
      ctx.slots.inject('shell.overlay', function* () {
        yield ctx.slots.register({ name: 'shell.overlay', id: 'pet', order: 1000 }, () => h(PetMulti, {}));
      });

      // 设置页「桌宠配置」：大小、位置、模型，保存即时生效。
      // useRef 供「AI 模型」下拉的浮层定位与外部点击判定使用。
      const PetConfigSection = makePetConfigSection({ h, useState, useEffect, useRef, useCallback, t }, ctx);
      ctx.slots.inject('settings.section', function* () {
        yield ctx.slots.register(
          { name: 'settings.section', id: 'pet-config', order: 30, label: () => t('nav'), inject: () => ({ t }) },
```

</details>

**依据 5 · 源码核查**：[dsh-pet/src/host/index.ts:272-284](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/index.ts#L272-L284)

待办与等待者计数

<details>
<summary>查看原文（13行）</summary>

```text
  // 待办提醒：随插件生命周期起停；锁被第三方持有时由 pickReminderSpeaker 跳过该宠物。
  // 播报开关现读现用：改配置后下一次提醒即生效，不必重启。
  registerTodoReminders({
    ctx,
    effectivePetList,
    isVoiceTodoEnabled: () => readAllConfig(configPaths).main?.voiceTodoEnabled === true,
    lock,
    log,
    sleep,
    state,
    todos,
    waiterCount: () => state.waiterCount(),
  });
```

</details>

**依据 6 · 源码核查**：[dsh-pet/src/host/plugin/todo-reminders.ts:125-138](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/todo-reminders.ts#L125-L138)

按在线监听者决定是否进入提醒

<details>
<summary>查看原文（14行）</summary>

```text
  const tick = async (): Promise<void> => {
    try {
      await tickTodoReminders({
        effectivePetList,
        hasListener: () => waiterCount() > 0,
        isSleeping: (petId) => sleep.sleeping(petId),
        isVoiceTodoEnabled,
        lock,
        log,
        state,
        todos,
      });
    } catch (error) {
      log.warn('[dsh-pet] 待办提醒失败：' + (error instanceof Error ? error.message : String(error)));
```

</details>

**依据 7 · 源码核查**：[dsh-pet/src/host/plugin/todo-reminders.ts:88-110](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/todo-reminders.ts#L88-L110)

选宠物、写入气泡、标记已提醒

<details>
<summary>查看原文（23行）</summary>

```text
export async function tickTodoReminders(deps: TodoReminderTickDeps): Promise<void> {
  // 没有端在线时整拍跳过、不推进 lastRemindedAt：下一次有人连上时还是「到点」状态。
  if (deps.hasListener !== undefined && !deps.hasListener()) return;
  const now = deps.now?.() ?? Date.now();
  const due = pickReminder(await deps.todos.list(), now);
  if (due === null) return;
  const pets = deps.effectivePetList();
  const speaker = pickReminderSpeaker(
    pets,
    (petId) => deps.lock.locked(petId),
    (petId) => deps.isSleeping?.(petId) ?? false,
  );
  if (speaker === null) return;
  // 该由哪一端念：pickReminderSpeaker 已排除 display=none，所以这里不会是 null（防御性保留可选）；
  // 播报开关关掉时干脆不写这个键（叶子不带 = 谁都不念），气泡照旧弹。
  const display = String(pets.find((pet) => String(pet.id ?? '') === speaker)?.display ?? '');
  const voiceTo = deps.isVoiceTodoEnabled() ? pickVoiceSurface(display) : null;
  deps.state.writePet(speaker, 'say', {
    text: reminderText(due.todo, now),
    duration: BUBBLE_DURATION_MS,
    ...(voiceTo ? { voiceTo } : {}),
  });
  await deps.todos.markReminded(due.todo.id, now);
```

</details>

**依据 8 · 源码核查**：[dsh-pet/src/host/plugin/chat-memory.ts:516-532](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/plugin/chat-memory.ts#L516-L532)

历史、模型及写回路径

<details>
<summary>查看原文（17行）</summary>

```text
      ctx,
      system: body.system,
      history: body.history,
      userText: body.userText,
      pool,
      actions,
      preferred: configuredModel(found.conf, 'chatModel'),
      image,
    });
    if (!generated.ok) return generated;
    const now = Date.now();
    // 写回再读一次拿最新内容，占一次短锁；生成期间历史被删过（代数变了）就整轮丢弃。
    const persisted = await writeTurn({
      petId,
      entryKey: found.entry,
      text,
      reply: {
```

</details>

#### 缺口

- 未测前后台资源与聊天费用。
  **影响**：无法认定常驻成本可忽略。
  **进一步探讨**：区分仅提醒、桌面助手和聊天三种配置，记录资源和历史清理工作。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证回到正确会话比窗口弹出更有用？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议观察。可在提醒点击后读取当前工作区的会话标识，不一致时提示手动选择。以相同的多会话模拟审批对照定时人工回看、现有提醒与增加落点核验的提醒，记录每次正确处理的耗时、误跳率和漏回率。若误跳未降，或额外提示使总耗时超过人工回看，就放弃。低并发或静默环境可直接使用宿主会话列表。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-pet/src/client/notify.ts:124-132](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/client/notify.ts#L124-L132)

导航可失败而点击仍继续

```text
  if (sessionId !== undefined) {
    // 跳转失败（会话已删 / 旧版没有该服务）绝不能连累「把窗口叫回来」那条腿。
    try {
      sessionNavigator?.openSession(sessionId);
    } catch {
      /* 不跳会话而已，继续叫窗口。 */
    }
  }
  window.focus();
```

**依据 2 · 源码核查**：[dsh-pet/src/host/reveal.ts:114-118](https://github.com/PC2005-cloud/dsh-pet/blob/41adc398ee51c7cd966e01f8d97a906c7a363199/dsh-pet/src/host/reveal.ts#L114-L118)

启动回执不足以验收

```text
    child.once('spawn', () => {
      // unref 之后父进程不再等它：explorer 会把请求转给 shell 再自己退出，与我们无关。
      child.unref();
      resolve({ revealed: true, command: spec.command });
    });
```

#### 缺口

- 没有用户中断成本和漏回率数据。
  **影响**：无法据此替代原审批渠道。
  **进一步探讨**：先在无真实权限操作的演练中记录各组结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
