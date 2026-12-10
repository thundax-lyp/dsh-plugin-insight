# 大肥鱼 Life

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[90071ce](https://github.com/minedalang/dsh-dafeiyu-life/tree/90071cef1a7267caa5f102fb32b5b033cebf75fc)

<!-- BEGIN META -->
[![GitHub ★ 59](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=59&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/minedalang/dsh-dafeiyu-life) [![npm 30d 8,312](https://img.shields.io/static/v1?label=npm+30d&message=8%2C312&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dafeiyu-life) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dafeiyu-life)
<!-- END META -->

> **功能**：在 DSH 主会话中延续角色、记忆与观察，并按独立授权连接 B 站活动和实际回执。

> **亮点**：[Q01](#research-q01) 把 DSH 会话和记忆协调起来。[Q02](#research-q02) 通过技术回执区分角色选择与实际动作。

> **主要限制**：[Q02](#research-q02) 启动和回执之间还有平台状态。[Q03](#research-q03) 忘记与资料副本清除边界各自不同。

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
  - [Q01 · 角色会话如何把真实发生过的经历带回对话？](#detail-section-11)
  - [Q02 · 自主选择、视频观看和外部动作什么时候才算已办结？](#detail-section-12)
  - [Q03 · 记忆、管理账号和禁用如何维持边界？](#detail-section-13)
  - [Q04 · 什么测试能判断持续记忆和技术回执值得额外运维？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在主 DSH 会话中延续角色与经历，且要核对材料和实际结果的个人。

以普通会话和本地笔记整理经历，手工核查并做平台动作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 主会话 | 关联角色与经历 | 绑定会话和数据 |
| 回忆 | 按账号和场景筛选 | 相关语义配置 |
| 平台动作 | 在明确权限范围内执行 | 另需账号、权限及回执 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host/Web 和数据根 | 是 | 角色和管理 | 手工记录 |
| 会话、模型、语义运行时 | 对应操作需要 | 主会话和记忆 | 退回只读或文本 |
| 平台账号和独立权限 | 可选 | 实际外部操作 | 保持停用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离数据与账户选择 | 核对主会话 |
| 对照 | 用合成经历查事实和回执 | 按来源比较 |
| 停止 | 停用自动模式并关闭 | 核对留存和进程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 环境资源 | 核对模型与配置 | 用时未测 |
| 持续 | 模型、存储及可选媒体 | 查回执和资料范围 | 费用未知 |
| 恢复 | 备份、回滚和复核 | 等停机、检查状态 | 跨版本未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 经历可查 | 记忆和真实来源有对应 | 准确及隐私 |
| 动作可核 | 当前条件与回执分别判断 | 真实平台可靠性 |

> **思考**：[Q02](#research-q02) 启动和回执之间还有平台状态。[Q03](#research-q03) 忘记与资料副本清除边界各自不同。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把 DSH 会话和记忆协调起来。[Q02](#research-q02) 通过技术回执区分角色选择与实际动作。

[Q02](#research-q02) 授权、发送与结算分别控制。[Q03](#research-q03) 实例 lease 阻止同时修改共享目录。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 启动和回执之间还有平台状态。[Q03](#research-q03) 忘记与资料副本清除边界各自不同。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只观察无实际社交动作的合成案例，结果不一致及时退回。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认真实注册、会话桥、回忆筛选和执行前检查。固定版未运行，长期效果未知。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、client.js、README.md、lib/life-agent-read-runtime.mjs、lib/life-memory-gateway.mjs、docs/release/2.8.5-release-checklist.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，代表性主会话、Life、记忆与权限路径；未运行目标插件、网络账号或媒体组件。
- 下一步：[Q04](#research-q04) 比较普通会话与本插件对合成经历归源、回执与正常停止。

**分析版本**

- **仓库**：[minedalang/dsh-dafeiyu-life](https://github.com/minedalang/dsh-dafeiyu-life)
- **版本号**：2.8.5（[固定提交 90071ce](https://github.com/minedalang/dsh-dafeiyu-life/tree/90071cef1a7267caa5f102fb32b5b033cebf75fc)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照同一批合成经历，测原文归属、权限变化和未知回执是否容易核验。

[Q04](#research-q04) 比较普通会话与本插件对合成经历归源、回执与正常停止。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 343 | 53325 | 46248 | 6613 | — |
| .md | source | 416 | 36735 | — | — | 1176677 |
| .js | source | 4 | 25635 | 23307 | 2273 | — |
| .mjs | test | 663 | 71163 | 66699 | 1032 | — |
| .mjs | example | 2 | 69 | 65 | 7 | — |
| .md | test | 3 | 35 | — | — | 873 |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/minedalang/dsh-dafeiyu-life/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/minedalang/dsh-dafeiyu-life/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/minedalang/dsh-dafeiyu-life/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在主 DSH 会话中延续角色的已验证经历时，观察、记忆、平台行为与技术回执怎样区分？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 角色会话如何把真实发生过的经历带回对话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合希望在同一 DSH 主会话里对话，又需要明确区分哪些经历真实发生的用户。原流程把观影笔记和聊天信息各自留在文件里，按需复制到会话。合格结果是对应原始材料与接收会话，并区分角色表达、记忆摘要和实际平台记录。

根包加载管理页、工具和 Host 管理。主会话桥绑定真实 DSH 代理和存储；变更绑定会比较预期旧值。游戏式角色意愿与技术动作分开，主会话新事件交给记忆协调器，失败记录待补偿。加载插件不等于自动取得平台帐号权限；主会话桥和自主模式都有独立配置，自主模式默认 off。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-30](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/package.json#L24-L30)

根包实际 Host 与客户端。

```text
  "license": "MIT",
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./package.json": "./package.json"
```

**依据 2 · 源码核查**：[cordis.patch.yml:15-20](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/cordis.patch.yml#L15-L20)

真实挂载。

```text
- insert:
    - id: dafeiyu-life
      name: dsh-dafeiyu-life
      config:
        # 真正的用户配置在插件自己的 config 里（设置页可改），这里只放默认值
        enabled: true
```

**依据 3 · 源码核查**：[index.js:302-311](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/index.js#L302-L311)

自主模式配置默认值。

<details>
<summary>查看原文（10行）</summary>

```text
  /** 一键暂停：关闭后停止新任务并拦截所有外发，保留全部配置与历史 */
  masterEnabled: z.boolean().default(true).extra('volatile', true),
  /** 已退役：历史谷时视频调度标记，仅兼容旧数据，不再启动定时器。 */
  peakValley: z.boolean().default(false).extra('volatile', true),
  /** off=暂停新生活自主调度；shadow=只观察；active=Life Agent 唯一自动生活驱动。 */
  lifeAgentMode: z.string().default('off').extra('volatile', true),
  /** Phase 5: independent opt-in for short-lived DM friend / public comment shadow reading. */
  lifeAgentSocialContextOptIn: z.boolean().default(false).extra('volatile', true),
  commentPublicProfileReadEnabled: z.boolean().default(true).extra('volatile', true),
  /** 自定义时间段（JSON 数组，如 [{\"start\":\"09:00\",\"end\":\"11:00\"}]）；默认空列表不自动运行。 */
```

</details>

**依据 4 · 源码核查**：[index.js:9154-9187](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/index.js#L9154-L9187)

会话绑定、事件与停机。

<details>
<summary>查看原文（34行）</summary>

```text
  mainSessionBridge = createMainSessionBridge({
    onMaintenanceTick:()=>{if(!instanceWork.isClosed())void instanceWork.run(()=>mainSessionCompactor.check())},
    getSessionIntegration:bridgePolicy,
    dataDir: stateDir,
    agents: ctx.agents,
    getWorkspaceRegistry:()=>ctx.get('workspaceRegistry'),
    bindSession:async(id,expectedId)=>{
      refreshCfg()
      if(String(cfg.mainSessionId||'').replace(/^session-/,'')!==expectedId)throw Error('主 Session 已改变')
      await persistCfg({mainSessionId:id})
    },
    getAccountTag: trustedLifeAccountTag,
    titleOf: (agent) => {
      try { const row=ctx.sessionTitle?.get?.(agent?.session); return typeof row==='string'?row:String(row?.title||'') } catch { return '' }
    },
    getConfig: () => cfg,
    shouldShortPause:async({sourceKey})=>{
      if(!lifeWillingness?.decide)return {ok:false,reason:'life-willingness-not-ready'}
      const choice=await lifeWillingness.decide({scene:'main',trigger:'main-conversation-short-pause',sourceKey,
        candidates:[{id:'pause_followon',kind:'owner_care',label:'刚刚对话自然停顿，要不要自愿接一句或继续好奇的问题？也可以保持沉默'}],
        hint:'仅考虑本轮真实主 Session 聊天的短暂停顿；与长时间主动找主人聊天独立，切勿编造用户意图。'},{queueIfBusy:true})
      return {...choice,settle:status=>choice?.proof&&lifeWillingness.receipt(choice.proof,{status})}
    },
    getWatched: () => parseSeenTable(),
    getComments: (opt) => recentComments(stateDir,{...opt,recipientMetadataDir:accountRuntimeDir}),
    onNewEvents: (_sid,events) => {
      void lifeMemoryCoordinator?.recordEvents(events,{reflect:true}).catch(e=>log('主 Session 经历同步待补偿：'+String(e?.message||e).slice(0,130)));
      if(emotionRecall&&events.some(x=>['watch','comment'].includes(x.kind))){scheduleEmotionRecall()}
    },
    logger: {warn:(m)=>log('⚠️ '+m),info:(m)=>log(m)},
  })
  mainSessionBridge.start()
  instanceShutdown.register('main-session-bridge',()=>{mainSessionCompactor.stop();return mainSessionBridge.closeAndWait()})
  ctx.effect(() => () => { mainSessionCompactor.stop(); mainSessionBridge.stop() }, 'bili-duty: 主 Session 记忆桥')
```

</details>

**依据 5 · 源码核查**：[client.js:1516-1530](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/client.js#L1516-L1530)

设置与会话界面接线。

<details>
<summary>查看原文（15行）</summary>

```text
        slots.inject('settings.section', () => slots.register(
          { name: 'settings.section', id: 'dafeiyu-life', order: 30, label: '大肥鱼' },
          () => h(Panel),
        ))

        // Slot may not exist on older Desktop builds. Settings/manual binding
        // remain available independently; the host owns the row and its identity.
        try{slots.inject('sidebar.workspaces.session.menu.item',()=>slots.register({
          name:'sidebar.workspaces.session.menu.item',id:'dafeiyu-life.bind-main-session',order:500,
        },BindMainSessionMenu))}catch{/* optional host slot */}

        // Optional keyed native view; missing host support leaves the original tool row.
        try{slots.inject('tool.call.toolview',()=>slots.register({
          name:'tool.call.toolview',key:'dafeiyu_share_observation',
        },ObservationShareToolRow))}catch{/* optional host slot */}
```

</details>

**依据 6 · 作者声明**：[README.md:51-69](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/README.md#L51-L69)

作者说明主会话、模式边界和分别停用。

<details>
<summary>查看原文（19行）</summary>

```text
## 💬 主 Session：直接聊天，也能一起做事

在 DSH 主 Session（主会话）直接和鱼鱼聊天，**不需要任何命令前缀**；已有自动提示时无需手工粘贴额外说明。支持原生扩展的会话列表可显示已绑定角色的原有缩略图。她可以说「我想先休息，暂时不重发这张图」「今天暂时不继续补看」，也可以选择不把私下聊天带到公开评论里。

复杂任务可以先查公开资料，再决定是否读取私人素材或对外发布；如果之后不想继续，已经真实完成的成果仍保留。

必须执行明确任务时，可在真实绑定的主 Session 使用 `/fishforce 再发一下刚刚那张图片`。此时不再单独决定是否接受、拒绝或延期，但不是万能授权：仍受当前任务、账号、隐私和平台权限限制，主人可取消。B站私信、评论、动态里的 `/fishforce` 只是普通文字。主人也可私下询问已授权资料及不含敏感信息的运行情况。

目前适合先尝试小任务；长期学习和创作留待规划中的 2.9.x 自由工作台。[交互与工具能力](docs/interaction-tools.md) · [Life 架构可视化图](docs/architecture/life-system-current-view.md)。在「鱼鱼正在做」查看观察回放，在「鱼的记忆」查看深浅记忆。

### 暂停自主生活后还能聊天吗？

可以。「自主生活」暂停后台探索、计划和主动联系，不关闭主 Session 或已授权的主人私信回复。总开关、互动回复和账号权限仍分别生效；依赖后台的补看和待办可能暂停。只想暂时不看画面，可单独关闭「视频感知」。

## 🎥 视频感知与模型选择

**先看全貌，再看细节**。鱼鱼自主挑选视频，一次决定看不看，也可以自己决定看几段。看过哪些画面，有时间和记录可查。可以按设备和需要选轻量、均衡或详查；视频视觉与转写均为可选能力，不自动授予社交权限。

设置位置：快速设置 → 配置视频感知与语音。关闭「视频感知」暂停新画面观察，不影响字幕、语音、已有记忆和社交图片；已开始的推理可能收尾。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自主选择、视频观看和外部动作什么时候才算已办结？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

一个行为先要满足当前能力与账号、总开关和间隔门槛。视频探索资格再次验证后才调原有视频运行器，准备或启动不表示已经看过，视频资料是采样信息。外部写入接入主会话角色工作时进一步核对主人本轮精确委托与目标，工作模式还用独立范围判定；在实际发送前再检查当前权限。角色说想做或不想做属于决定，回执才描述技术结果。提交后无法确认时保留未知，不自动重试，权限后来变化也不能让原发送者放弃结算。这样降低重复动作风险，真实账号与平台故障仍可能让结果落在未知。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:8052-8101](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/index.js#L8052-L8101)

事件、能力、账号与冷却，以及运行分工。

<details>
<summary>查看原文（50行）</summary>

```text
  // Bounded independent agent decision. It never sends a main-Session follow-up,
  // never chooses write tools, and never treats the model's words as memory evidence.
  // Dev.4: this inbox stores only account-scoped anonymous wake signals, never life memories.
  lifeAgentEvents=createLifeAgentEvents({stateDir,getAccountTag:trustedLifeAccountTag})
  // The video executor is a platform capability; it does not become a second life mind.
  const lifeCapabilities=createLifeCapabilities([{
    id:'bilibili.video-explore',risk:'delegated-existing-permissions',
    description:'自主选择运行原 B站视频 Agent；原有点赞/评论/关注等权限与审计不变',
    available:()=>{
      refreshCfg()
      if(!platformReady()||accountBinding.status().blocked||!trustedLifeAccountTag())return {ok:false,reason:'account-not-ready'}
      if(cfg.masterEnabled!==true||cfg.autonomousPlannerEnabled!==true)return {ok:false,reason:'disabled'}
      if(dutyChild&&dutyChild.exitCode===null&&!dutyChild.killed)return {ok:false,reason:'video-busy'}
      // Do not advertise a video delegation while its configured launch
      // interval gate is closed. This does not prevent Life from considering non-video
      // activities or reading a completed video-round feedback receipt.
      let budget
      try{budget=lifeAgentEvents.status()}catch{return {ok:false,reason:'account-not-ready'}}
      if(!lifeVideoGate(cfg,budget,Date.now()).eligible)return {ok:false,reason:'video-launch-cooldown'}
      return {ok:true}
    },
    execute:async({entryMode='mixed',manualTrigger=false}={})=>{
      // The Life Planner has already made the single AI willingness choice
      // and validated this exact capability in its offered action menu. Do not
      // ask a second AI to approve the same activity. This layer performs only
      // technical/privacy checks: account, configuration, live capability,
      // process state and launch cooldown.
      const scopeBefore=trustedLifeAccountTag()
      if(!scopeBefore||!platformReady()||accountBinding.status().blocked)
        return {started:false,reason:'account-not-ready'}
      refreshCfg()
      if(cfg.masterEnabled!==true||cfg.autonomousPlannerEnabled!==true)
        return {started:false,reason:'disabled'}
      if(dutyChild&&dutyChild.exitCode===null&&!dutyChild.killed)
        return {started:false,reason:'video-busy'}
      let budget
      try{budget=lifeAgentEvents.status()}catch{return {started:false,reason:'account-not-ready'}}
      if(!lifeVideoGate(cfg,budget,Date.now()).eligible)
        return {started:false,reason:'video-launch-cooldown'}
      const admission=lifeCapabilities.inspect()
      const blocked=admission.blocked.find(x=>x.id==='bilibili.video-explore')
      if(blocked)return {started:false,reason:blocked.reason}
      if(trustedLifeAccountTag()!==scopeBefore)return {started:false,reason:'life-account-changed'}
      // Delegation is a technical execution of the already-approved Life
      // choice, not a second willingness decision or proof of watched media.
      if(manualTrigger===true)return {...await runDuty('manual-video-agent',entryMode==='home'?'home':'mixed'),
          reason:'manual-trigger'}
      const launched=await runDuty('life-agent',entryMode==='home'?'home':'mixed')
      return {...launched,reason:videoLaunchFailureReason(launched)}
    },
```

</details>

**依据 2 · 源码核查**：[lib/life-agent-read-runtime.mjs:105-114](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/lib/life-agent-read-runtime.mjs#L105-L114)

队列后的权限重检。

<details>
<summary>查看原文（10行）</summary>

```text
// A write cannot use the read gateway's post-I/O rejection: after dispatch
// the original sender must settle the real receipt, even if permissions change.
// Only the trusted adapter supplies the guard and the already sealed operation.
export async function executeRegisteredLifeWrite({scene,action,isCurrent,write}={}){
  if(!registeredLifeWrite(scene,action))return {ok:false,status:'blocked',code:'life-write-not-registered',attempted:false}
  let current=false
  try{current=typeof isCurrent==='function'&&isCurrent()===true}catch{}
  if(!current||typeof write!=='function')return {ok:false,status:'blocked',code:'authorization-changed-after-queue',attempted:false}
  return write()
}
```

</details>

**依据 3 · 源码核查**：[lib/life-agent-read-runtime.mjs:251-288](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/lib/life-agent-read-runtime.mjs#L251-L288)

绑定本轮授权和实际回执。

<details>
<summary>查看原文（38行）</summary>

```text
/** Original host owns the real turn, original sender owns the platform
 * transaction. This helper seals only the proposed operation, not its result. */
export async function executeMainSessionOwnerWrite({willingness,ownerTurn,isCurrent,tool,args,dispatch}={}){
  const current=()=>{try{return isCurrent?.()===true&&ownerTurn?.()===true}catch{return false}}
  const workMode=ownerTurn?.mode==='work'
  const denied=(reason=workMode?'owner-work-scope-mismatch':'life-owner-write-unavailable')=>({ok:false,blocked:true,needsConfirmation:true,reason,
    error:workMode?'该操作未通过当前 /fishforce 任务范围核验，或原有平台权限不可用；未提交。':'未取得当前主人精确委托与 Life 意愿，未提交；请自然澄清或尊重鱼鱼的选择。'})
  const target=exactSessionOwnerWrite({tool,args}),request=ownerTurn?.writeRequest
  if(!current()||!target||typeof request!=='string'||!request.trim()||!ownerTurn?.claimWrite||!ownerTurn?.settleWrite||typeof dispatch!=='function'||
    (workMode?typeof willingness?.verifyOwnerWorkScope!=='function':(!willingness?.decide||!willingness?.verify||!willingness?.receipt)))return denied()
  const key=sessionOwnerWriteKey(target)
  if(!key||ownerTurn.claimWrite(key)!==true)return denied('life-owner-write-already-considered')
  let proof,consumed=false,completed=false,status='not-sent',receiptAttempted=false,receiptSettled=false
  const settleReceipt=()=>{
    if(!proof||receiptAttempted)return
    receiptAttempted=true
    try{receiptSettled=willingness.receipt(proof,{status})?.ok===true}catch{}
  }
  try{
    if(workMode){
      let matches=false
      try{matches=await willingness.verifyOwnerWorkScope({request,action:{kind:'external-write',tool:target.tool,target:target.args},
        evidence:ownerTurn.workEvidence?.()||[],isCurrent:current})===true}catch{}
      if(!matches||!current())return denied('owner-work-scope-mismatch')
      const consume=(actualTool,actualArgs)=>{
        if(consumed||!current())return false
        const actual=exactSessionOwnerWrite({tool:actualTool,args:actualArgs})
        if(!actual||JSON.stringify(actual)!==JSON.stringify(target)||!current())return false
        consumed=true;status='uncertain';return true
      }
      const result=await dispatch(target.tool,target.args,{isCurrent:current,beforeDispatch:consume})
      if(!consumed)return denied()
      let row=result
      if(typeof row==='string')try{row=JSON.parse(row)}catch{row=null}
      completed=ownerWriteConfirmed(target,row)
      status=completed?'verified':'uncertain'
      if(!current())return {ok:false,submitted:true,no_retry:true,reason:'owner-work-scope-changed',receiptStatus:status}
      return completed?result:(row&&typeof row==='object'?{...row,ok:false,no_retry:true}:{ok:false,no_retry:true,reason:'owner-work-write-unconfirmed'})
```

</details>

**依据 4 · 源码核查**：[lib/life-agent-read-runtime.mjs:290-308](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/lib/life-agent-read-runtime.mjs#L290-L308)

自然模式意愿、新鲜状态、实际确认与未知。

<details>
<summary>查看原文（19行）</summary>

```text
    const choice=await willingness.decide({scene:'main',trigger:'main-session-owner-write',sourceKey:'main-owner-write:'+randomUUID(),isCurrent:current,
      candidates:[{id:'owner-write',kind:'session_owner_write',label:'当前主人精确委托的单项平台操作'}],evidence:{sessionOwnerWrite:{...target,request}}},{queueIfBusy:true})
    proof=choice?.proof
    if(choice?.ok!==true)return choice?.voluntary===true?{ok:false,blocked:true,reason:'life-owner-write-'+choice.action,lifeAction:choice.action,error:'鱼鱼本轮选择不执行，未提交。'}:denied()
    if(!current()||choice.candidateId!=='owner-write'||!proof)return denied()
    const consume=(actualTool,actualArgs)=>{
      if(consumed||!current()||willingness.verify(proof,'session_owner_write',{tool:actualTool,args:actualArgs})?.ok!==true||!current())return false
      consumed=true;status='uncertain';return true
    }
    const result=await dispatch(target.tool,target.args,{isCurrent:current,beforeDispatch:consume})
    if(!consumed)return denied()
    let row=result
    if(typeof row==='string')try{row=JSON.parse(row)}catch{row=null}
    completed=ownerWriteConfirmed(target,row)
    status=completed?'verified':'uncertain'
    settleReceipt()
    if(!current())return {ok:false,submitted:true,no_retry:true,reason:'life-owner-write-scope-changed',receiptStatus:status}
    return completed?result:(row&&typeof row==='object'?{...row,ok:false,no_retry:true}:{ok:false,no_retry:true,reason:'life-owner-write-unconfirmed'})
  }catch{return consumed?{ok:false,submitted:true,no_retry:true,reason:'life-owner-write-unconfirmed',error:'已交付原发送器，结果未确认，请勿自动重试。'}:denied()}
```

</details>

#### 缺口

- 未同平台运行实际视频、授权范围或结果未知的恢复。
  **影响**：不能外推真实授权可靠性和外部结果。
  **进一步探讨**：仅用模拟台账验证授权撤回及回执状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 记忆、管理账号和禁用如何维持边界？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

回忆层在候选排名前筛掉不符合账号、角色、场景或已忘记的候选，公共或私有访问各有条件。检索排除效果不代表所有日志、备份和缓存副本同时擦除。真实感知、语义回忆与平台访问需要各自的本机或外部运行依赖；模型提供方仍受用户配置。主管理接口宣告宿主鉴权，并检查同源、owner 与实例是否允许接新任务，额外有意限定的公开静态或状态入口。

启动时多个 profile 竞争同一目录要先取共享实例 lease。第二实例不获准时停止业务激活；真实停机会等待已准入工作和部分子进程，异常或未完成时作者设计保留锁。关自主生活又不同于卸载，手动聊天和已许可路径需分别确认。只检查源码和发布说明，没有运行清理、不同账号或双实例。

#### 证据与依据

**依据 1 · 源码核查**：[lib/life-memory-gateway.mjs:530-567](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/lib/life-memory-gateway.mjs#L530-L567)

按场景、账号与忘记状态做相关检索前筛选。

<details>
<summary>查看原文（38行）</summary>

```text
  const publicScene=domain!=='main-session'
  const explore=domain==='bili-explore'
  const uid=publicScene&&!explore&&validUid(actorUid)?String(actorUid):''
  if(publicScene&&!explore&&(!uid||!['owner','friend','stranger'].includes(role)))return []
  if(publicScene&&!explore&&!['bili-life','bili-dm','bili-public-understanding'].includes(domain))return []
  const allowedKinds=Array.isArray(kinds)?new Set(kinds.filter(k=>['watch','comment','social','private-social','action'].includes(k))):null
  const excludedId=excludeEventKey?'e-'+hash(clean(excludeEventKey,220)):''
  const accountTag=String(getAccountTag()||'')
  return data.episodes.filter(e=>(e.kind!=='action'||ACCOUNT.test(accountTag)&&e.accountTag===accountTag&&!publicScene&&role==='owner')&&
    // Public Bilibili consumers may only recall explicitly public memories of
    // the verified account. Do not launder old unscoped records into public AI.
    (!publicScene||ACCOUNT.test(accountTag)&&e.accountTag===accountTag&&
      (e.kind==='private-social'||e.visibility==='public-event'))&&
    (!ACCOUNT.test(accountTag)||!ACCOUNT.test(String(e.accountTag||''))||e.accountTag===accountTag)&&
    e.stage!=='forgotten'&&e.text&&e.id!==excludedId&&(!allowedKinds||allowedKinds.has(e.kind))&&
    (e.kind==='private-social'?canReadPrivate({visibility:e.visibility,subjectUid:e.subjectUid,domain,role,actorUid})&&
      (domain!=='bili-public-understanding'||ACCOUNT.test(accountTag)&&e.accountTag===accountTag):
    (!publicScene||(explore?e.kind==='watch':(e.kind==='watch'&&e.visibility==='public-event'||e.kind==='social'&&e.stage==='clear'&&(e.actorUid===uid||domain==='bili-life'&&validUid(e.actorUid)))))))
 }
 function recall({query='',domain='main-session',role='owner',actorUid='',kinds=null,maxItems=8,maxChars=900,reinforce=false,excludeEventKey=''}={}){
  const {data}=decay(),t=now(),q=tokens(query),allowed=accessible(data,{domain,role,actorUid,kinds,excludeEventKey})
   // An empty ordinary recall keeps the familiar-recipient fallback; other
   // public encounters must be relevant to a real query, not gratuitous context.
   .filter(e=>domain!=='bili-life'||e.kind!=='social'||e.actorUid===String(actorUid)||q.size)
  const isPublic=domain!=='main-session',ids=new Set(allowed.map(e=>e.id))
  const minEvidence=Math.max(.10,Math.min(.80,Number(getConfig()?.mainSessionMemoryThreshold)||.25))
  const lookup=new Map(allowed.map(e=>[e.id,e]))
  // Privacy, UID and forgetting gates precede ALL lexical/FTS/time routes.
  // Never pass archive text or a removed clear detail into the index.
  const exact=['main-session','bili-explore'].includes(domain)&&/^BV[0-9A-Za-z]{10}$/.test(String(query).trim())?String(query).trim():''
  const ranked=exact?[]:searchLive(data).search(query,{now:t,limit:Math.min(MAX_EPISODES,Math.max(160,Number(maxItems)*18)),filter:r=>ids.has(r.id)})
  const results=[]
  if(exact)results.push(...allowed.filter(e=>e.stage==='clear'&&e.bvid===exact&&['watch','action'].includes(e.kind)).sort((a,b)=>Number(b.kind==='watch')-Number(a.kind==='watch')||b.at-a.at))
  for(const item of exact?[]:ranked){
   const e=lookup.get(item.id);if(!e)continue
   const familiarRecently=isPublic&&e.kind==='social'&&e.actorUid===String(actorUid)&&t-e.at<=7*DAY
   if(q.size&&item.evidence<minEvidence&&!familiarRecently)continue
   results.push(e)
```

</details>

**依据 2 · 源码核查**：[index.js:647-682](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/index.js#L647-L682)

实例互斥和只读迁移路径。

<details>
<summary>查看原文（36行）</summary>

```text
export function apply(ctx, config) {
  const pluginDir = dirname(fileURLToPath(import.meta.url))
  // ⭐ 自己的版本号（从 package.json 读，设置页要显示它）
  let myVer = ''
  const myVersion = () => {
    if (myVer) return myVer
    try { myVer = String(JSON.parse(readFileSync(join(pluginDir, 'package.json'), 'utf8')).version || '') } catch { myVer = '' }
    return myVer
  }
  // Snapshot the loaded code version before an installer can replace its manifest.
  const loadedPluginVersion=myVersion()
  // A restore can temporarily rename the live root. Check the sibling request
  // before stateDirOf creates directories or checks the cold-transaction fence.
  const bootRoot=originalStateDir(ctx)
  // Shared by all Profiles; acquire before recovery reconciliation or any data initialization.
  const sharedInstance=claimSharedInstance(bootRoot,{managed:true})
  if(!sharedInstance.ok){registerSharedInstanceBlocked(ctx,sharedInstance);return}
  const instanceShutdown=sharedInstance.shutdown
  const instanceWork=createInstanceWork()
  const instanceChildren=createInstanceChildObserver(spawnProcess)
  const spawn=instanceChildren.start
  instanceShutdown.register('admitted-work',()=>instanceWork.closeAndWait())
  instanceShutdown.register('direct-children-snapshot',()=>instanceWork.closeAndWait().then(()=>instanceChildren.waitForCurrent()))
  // Fallback for partial activation; normal activation also starts this at
  // the beginning of teardown (reverse-order Host disposal).
  ctx.effect(()=>()=>instanceShutdown.stop(),'bili-duty: 共享实例停止协调')
  reconcilePortableDisasterJob(bootRoot,{refreshPresentation:true})
  if(portableDisasterNeedsMaintenance(bootRoot)&&registerMigrationMaintenance(ctx,{root:bootRoot,pluginDir}))return
  const bootLocation=storageLocationStatus(bootRoot)
  if(bootLocation.relocated)reconcilePortableDisasterJob(bootLocation.currentDir,{refreshPresentation:true})
  if(bootLocation.relocated&&portableDisasterNeedsMaintenance(bootLocation.currentDir)&&registerMigrationMaintenance(ctx,{root:bootLocation.currentDir,pluginDir}))return
  const stateDir = stateDirOf(ctx)
  // Migration maintenance is a deliberately read-only activation. No Life,
  // Python, MCP, cache initialization or authoritative data write may follow
  // until the detached worker has safely settled and DSH restarts once more.
  if(registerMigrationMaintenance(ctx,{root:stateDir,pluginDir}))return
```

</details>

**依据 3 · 源码核查**：[index.js:13571-13596](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/index.js#L13571-L13596)

实际主人鉴权管理、准入停机与释放。

<details>
<summary>查看原文（26行）</summary>

```text
    ctx.effect(() => ctx.webServer.register({
      kind: 'prefix',
      path: '/api/bili-duty',
      auth: 'required',
  // ⭐ 2026-10-23 安全加固（审计点名"未鉴权的控制接口"）：**只接受本机同源请求** ——
  //    别的网页在你浏览器里也能打到 127.0.0.1，所以要比对 Host 与本机、Origin/Referer 与同源 ✓
      handler: async (req, res, peer) => {
    if (!sameOriginOk(req)) {
      try { sendJson(res, 403, { ok: false, error: '只接受本机同源请求' }) } catch { /* 忽略 */ }
      return
    }
        const status = await managementOwnerStatus(ctx, req, peer)
        if (status !== 200) return sendJson(res, status, managementAuthError(status))
        const leave=instanceWork.enter()
        if(!leave)return sendJson(res,503,{ok:false,error:'大肥鱼正在安全停止，请等待重启'})
        try { await handle(req, res, new URL(req.url, 'http://127.0.0.1')) } catch (e) {
          sendJson(res, 500, { ok: false, error: e?.message ?? String(e) })
        } finally {leave()}
      },
    }), 'bili-duty: /api/bili-duty 路由')
  } catch (e) { log(`HTTP 路由没挂上：${e?.message ?? e}`) }

  // Normal activation has registered the main business entrypoints and cleanup.
  // Reuse the bounded shutdown: release only our lease after registered work
  // settles. Partial activation/maintenance and failed or timed-out stops retain it.
  ctx.effect(()=>()=>instanceShutdown.stop(),'bili-duty: 收 MCP 子进程及共享实例结算')
```

</details>

**依据 4 · 作者声明**：[README.md:83-95](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/README.md#L83-L95)

作者说明主配置、语义与视觉依赖。

<details>
<summary>查看原文（13行）</summary>

```text
### 2. 第一次安装

在 **DSH Desktop → 插件管理 / 插件市场** 搜索 `dsh-dafeiyu-life` 并安装。Web 用户可在已关闭 Web 宿主时使用 `dsh plugin --profile web add dsh-dafeiyu-life`；Desktop 优先使用宿主自身的插件管理。

安装后完全退出并重启 DSH，进入设置 → 大肥鱼 → 管理中心。已有浏览器访问权限可直接打开；首次自动尝试 DSH 官方授权，失败再使用「浏览器授权与故障恢复」备用配对。

### 3. 跟着快速设置完成配置

1. 打开 **管理中心 → 🚀 快速设置**，安装主运行依赖，按需登录 B站并按提示重启确认；不使用 B站也可以使用本地角色和记忆。
2. 按引导选择一次默认模型，准备并验证后台文字连接，保存后继续绑定主 Session（新装默认启用 AI 检索）。安装必需的本地语义回忆，插件自动准备运行环境，不需要另装 Ollama 或 Python 来运行这个回忆模型。
3. 设置生活节奏并保存，按需要逐项授权私信、评论、关注等能力。浏览预设不等于保存或授权。
4. **按需开启视频视觉**：推荐增强 → 配置视频感知与语音，选择内置视觉（推荐）或已有 Ollama 本地视觉，远程视觉可在 AI 模型页配置；图片测试通过后再启用。采样不等于看完整段视频，模型识图也可能出错；云端模型可能产生费用。不想配置视频视觉也可以使用文字探索、聊天和记忆。
5. 去「鱼鱼正在做」「鱼鱼想做」「鱼的记忆」看看她的生活。
```

</details>

#### 缺口

- 未运行多 profile、账号迁移或数据恢复。
  **影响**：不能确认真实环境停用后及旧数据的全部状态。
  **进一步探讨**：用隔离数据根与合成账号信息对照重启和只读查询。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么测试能判断持续记忆和技术回执值得额外运维？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合先观察一个不含外部发帖或真实私信的本地场景。首次配置模型、宿主、数据根和可选语义环境，联网平台另外需要后台连接与独立授权。模型、后台观察、视频处理和本地资源费用要分别核对；作者尚无同任务用量报告。停用自主生活和退出宿主后，数据、外部已完成操作、记忆与进程分别确认。发布清单记录过维护者同版本 Desktop 禁用重载，明确没有跨版本热更与回滚完整证据。

设一份合成的私下与公开经历，比较普通会话加笔记和本插件，在恢复会话后核对是否把同一个事实归给正确来源，模拟拒绝或未知后看回执，记录时间和留存。若访问范围混淆、角色复述与真凭据对不上或恢复成本增加，就回到手工日志。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:128-159](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/package.json#L128-L159)

Node、宿主和浏览器组合。

<details>
<summary>查看原文（32行）</summary>

```text
  "engines": {
    "dsh": ">=0.1.7-rc.1",
    "node": ">=22"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-tools": "*",
    "@deepseek-ai/schemastery": "*"
  },
  "dependencies": {
    "@deepseek-ai/schemastery": "^3.18.1",
    "yaml": "^2.8.1"
  },
  "peerDependenciesMeta": {
    "@deepseek-ai/dsh-tools": {
      "optional": true
    },
    "@deepseek-ai/schemastery": {
      "optional": true
    }
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-settings-plugins"
      ]
    }
```

</details>

**依据 2 · 作者声明**：[README.md:79-95](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/README.md#L79-L95)

作者说明升级与初次成本。

<details>
<summary>查看原文（17行）</summary>

```text
2.8.0、2.8.1、2.8.2 等老用户无需重新养一条鱼。升级不会自动重置原有角色、记忆、设置或授权。**先备份，再升级，完全退出并重启 DSH Desktop**。不要删除旧目录；从设置 → 大肥鱼 → 管理中心打开，检查原有模型、登录、权限和新增的本地语义回忆是否就绪。已有登录无需重扫；首次绑定或更换账号仍须按提示重启。同账号续登通常无需重启，但仍需确认登录状态。

[2.8.3 使用与升级指南](docs/release/2.8.3-user-upgrade-guide.md) · [安装网络排查](docs/release/2.8.3-user-upgrade-guide.md#安装网络排查)。不同渠道可能同步时间不同，请以 GitHub Release、npm 和 DSHMarket 的实际版本为准。

### 2. 第一次安装

在 **DSH Desktop → 插件管理 / 插件市场** 搜索 `dsh-dafeiyu-life` 并安装。Web 用户可在已关闭 Web 宿主时使用 `dsh plugin --profile web add dsh-dafeiyu-life`；Desktop 优先使用宿主自身的插件管理。

安装后完全退出并重启 DSH，进入设置 → 大肥鱼 → 管理中心。已有浏览器访问权限可直接打开；首次自动尝试 DSH 官方授权，失败再使用「浏览器授权与故障恢复」备用配对。

### 3. 跟着快速设置完成配置

1. 打开 **管理中心 → 🚀 快速设置**，安装主运行依赖，按需登录 B站并按提示重启确认；不使用 B站也可以使用本地角色和记忆。
2. 按引导选择一次默认模型，准备并验证后台文字连接，保存后继续绑定主 Session（新装默认启用 AI 检索）。安装必需的本地语义回忆，插件自动准备运行环境，不需要另装 Ollama 或 Python 来运行这个回忆模型。
3. 设置生活节奏并保存，按需要逐项授权私信、评论、关注等能力。浏览预设不等于保存或授权。
4. **按需开启视频视觉**：推荐增强 → 配置视频感知与语音，选择内置视觉（推荐）或已有 Ollama 本地视觉，远程视觉可在 AI 模型页配置；图片测试通过后再启用。采样不等于看完整段视频，模型识图也可能出错；云端模型可能产生费用。不想配置视频视觉也可以使用文字探索、聊天和记忆。
5. 去「鱼鱼正在做」「鱼鱼想做」「鱼的记忆」看看她的生活。
```

</details>

**依据 3 · 作者声明**：[docs/release/2.8.5-release-checklist.md:5-24](https://github.com/minedalang/dsh-dafeiyu-life/blob/90071cef1a7267caa5f102fb32b5b033cebf75fc/docs/release/2.8.5-release-checklist.md#L5-L24)

历史作者重载报告及缺陷。

<details>
<summary>查看原文（20行）</summary>

```text
- [x] 从此前 2.8.4 稳定交付源码重建独立基线，不混入记忆重构。
- [x] dev.1 精确所有者释放、失败保锁、部分停止结算接线。
- [x] dev.2 管理请求、主 Session 工具、部分后台工作及内置更新器回执加入停止等待。
- [x] dev.3 自动作用域、五个周期任务及已审计上游后的 outbox 快照等待；交付 [Market 只读验收工具与矩阵](2.8.5-market-acceptance.md)。
- [x] dev.4 互动批处理、通知轮询、主 Session 桥接、视频授权 HTTP 服务加入停机等待；禁止终止后重新准入。
- [x] dev.5 正常生产入口 seal，主要清理有限等待后原所有者释放；失败/超时、未完成初始化保锁。不以穷尽所有理论风险为前置。
- [x] 隔离宿主生产入口同 PID 卸载后重新激活、换锁、拒绝旧入口、重复清理不误删新锁。
- [x] 维护者报告真实 Desktop dev.5 `PASS_LOCK_RELOAD`：PID 28720，实际禁用后释放锁、重新启用取得新锁。同版重载证据，不代表跨版更新或资料核验。
- [x] rc.1 候选：仅版本和验收文档变更，保持 dev.5 运行逻辑。
- [ ] 真实 DSH 同宿主跨版本 Market 热更新与失败回滚；未取得实机证据。
- [ ] 真实 2.8.4 内置检查更新 → 一键 npm 安装 → 完全重启 → 2.8.5 实际加载与资料核验（不能假定 CLI 不触发其他热加载器）。
- [ ] 真实 2.8.4 → 2.8.5 首次 npm 停机升级，原资料及实际加载版本核验；旧锁不抢占。
- [ ] 真实 Windows Desktop/Web 独占竞争、禁用再启用、异常退出恢复及 DSH Market 热更新/回滚（或明确经验证的冷更新限制）。
- [ ] 本机双全量、PR/main/Tag 门禁、正式发布说明与用户升级指南；维护者实机签认。
  - RC.1 维护者首轮 Windows full：Node 测试文件 650/650，运行器汇总 4537/4539（含单列重复专项）、2 项失败、0 跳过；Python 全量 549/549、自检通过。首轮不视为全量通过。
- [x] 维护者报告 RC.1 修订停机测试及 README 后 Windows full 成功并已 push；普通/管理员分别记录及最终正式源码 full 尚待确认。
- [x] 2.8.5 正式发布材料与 npm files 清单准备（不等于发布放行）。
- [ ] 正式版本原生设置页亮点及真实浏览器验收。

见 [共享实例生命周期](../architecture/2.8.5-hotfix-instance-lifecycle.md)。原记忆重构保留，后续迁至 2.8.6。当前不得作为修复完成的正式版本发布。
```

</details>

#### 缺口

- 无同条件的真实模型、长时运行和账单。
  **影响**：判断仅限观察，不能把角色连贯性当作已实证。
  **进一步探讨**：先用纯合成记录核查正确归源和进程停止。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
