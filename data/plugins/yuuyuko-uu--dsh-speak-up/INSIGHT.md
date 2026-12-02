# DSH 主动搭话

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[de0bb39](https://github.com/Yuuyuko-uu/dsh-speak-up/tree/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac)

<!-- BEGIN META -->
[![GitHub ★ 241](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=241&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-speak-up) [![npm 30d 29,219](https://img.shields.io/static/v1?label=npm+30d&message=29%2C219&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-speak-up) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-speak-up)
<!-- END META -->

> **功能**：按可配置时间、概率和会话状态触发 DSH 伙伴搭话，并提供演练与设置面板。

> **亮点**：在原有会话里由宿主触发一轮，增加了演练、最近会话选择和失败可见性。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：候选、投递、实际回复和停用是不同阶段。模型仍可能误读提示，真实部署也要核查管理访问控制。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 既有 DSH 伙伴会话怎样出现用户没有手动发起的一轮？](#detail-section-11)
  - [Q02 · 新版跟随最近会话的选择顺序为何改变？](#detail-section-12)
  - [Q03 · 部署限制和升级提示怎样影响使用与退出？](#detail-section-13)
  - [Q04 · 怎样比较打扰、主动对话机会与模型用量？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长期伙伴会话的使用者希望偶尔得到提示，同时可以控制时段和目标。

手工向伙伴发消息或使用普通定时提醒。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 主动会话 | 按规则触发伙伴开轮 | 忙、归档或停用时跳过 |
| 演练 | 检查计划动作 | 不发送请求 |
| 选择逻辑 | 跟随最近或指定活会话 | 配对和可用性仍需现场确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、Agent 与 timer | 相关功能必需 | 运行自动调度和设置 | 降级手工提醒 |
| 可用目标会话 | 投递必需 | 请求宿主开轮 | 本轮跳过 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户在独立 profile 选择目标 | 仅演练 |
| 观察 | 对照日志与会话 | 区分跳过和实际回复 |
| 退出 | 停用并检查后续活动 | 停止后保留必要记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地测试 profile | 时段和会话选择 | 投入未测 |
| 持续 | 可能添加宿主推理请求 | 检查打扰和状态 | 费用未测 |
| 失败恢复 | 可继续使用普通会话 | 停用并核对旧结果 | 不移除旧消息 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 主动开始会话 | 受控时段与具体会话 | 主动机会和误投频率 |
| 演练 | 报告计划而不调用宿主 | 真实模型如何响应 |

> **思考**：候选、投递、实际回复和停用是不同阶段。模型仍可能误读提示，真实部署也要核查管理访问控制。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在原有会话里由宿主触发一轮，增加了演练、最近会话选择和失败可见性。[Q01](#research-q01) [Q02](#research-q02)

按阶段保留冷却、概率和宿主投递信息；自动定时与宿主效果负责不同阶段。

<a id="detail-section-5"></a>

### 1.4 主要限制

候选、投递、实际回复和停用是不同阶段。模型仍可能误读提示，真实部署也要核查管理访问控制。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在测试环境只看演练。核实最近活跃、忙会话与关闭状态再决定是否开真实提醒。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码核查已覆盖触发、目标选择、提示边界和管理约束，尚无本轮宿主试验。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/client.js、lib/host.js、lib/selfupdate.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只检查固定源码，未开模型请求，未执行宿主接口。
- 下一步：用固定时钟和两会话测试空闲、忙、安静时段及停用。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-speak-up](https://github.com/Yuuyuko-uu/dsh-speak-up)
- **版本号**：0.3.4（[固定提交 de0bb39](https://github.com/Yuuyuko-uu/dsh-speak-up/tree/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用可读的跳过、投递、开口分段状态评估能否控制打扰，同时保留有价值的主动对话。[Q04](#research-q04)

用固定时钟和两会话测试空闲、忙、安静时段及停用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 540 | — | — | 7869 |
| .js | source | 2 | 2159 | 1493 | 554 | — |
| .mjs | source | 1 | 286 | 227 | 48 | — |
| .mjs | test | 3 | 1142 | 898 | 153 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-speak-up/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-speak-up/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-speak-up/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：主动搭话在新版如何挑选会话、避免误投，并区分定时判定、投递、实际回复和可控退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 既有 DSH 伙伴会话怎样出现用户没有手动发起的一轮？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

使用长期伙伴且希望偶尔开口提醒的人，原本可本人发消息或使用普通钟表；插件可选择空闲的活会话，通过宿主 followup 请求开一轮。新版把触发提示、时间和语句围在闭合块内，由提示告诉模型只把块内视为角色自身念头，降低模型把后续用户发言混为提示的机会。该边界属于文本协议，不证明模型服从，也不改变实际宿主消息的来源格式。只在演练模式记入日志，不请求宿主 followup。代码等待 followup 并捕获拒绝，落盘是另一个确认，实际出现有正文的助手消息才算角色开口。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:554-562](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L554-L562)

闭合触发块。

```text
function 框住内心话(文案, 现在 = new Date()) {
  const 原话 = String(文案 || '').trim()
  const 换行 = String.fromCharCode(10)
  return '<speak-up>'
    + 换行 + '（这个块里的内容是你自己心里冒出来的念头，不是对方说的话；'
    + '顺着它去做就行，别把它当成对方发来的消息、也不用回应它。）'
    + 换行 + 现在这行(现在)
    + 换行 + 原话
    + 换行 + '</speak-up>'
```

**依据 2 · 源码核查**：[lib/host.js:855-887](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L855-L887)

演练、实际投递、落盘和异常。

<details>
<summary>查看原文（33行）</summary>

```text
    if (配置.角色 === 'developer') {
      // 不是「没实现」，是**当前 DSH 版本上做不到**（见文件头注释的三条证据）。
      // 在这里主动拦下来，是为了不去污染她的会话日志（真发出去会让那一轮 turn 直接 error）。
      return 记账(`${前缀}角色填的是 developer，但当前 DSH 送不了 developer 角色（详见 README「做不到的地方」），这轮**主动不发**`)
    }

    if (演练) {
      return 记账(`${前缀}演练：本来要往「${目标id}」送一句「${框住内心话(配置.触发文案, 现在).split(String.fromCharCode(10)).join(' ')}」`)
    }

    const 文案 = 框住内心话(配置.触发文案, 现在)
    try {
      const 工厂 = await 拿造消息工厂()
      const 消息 = 工厂
        ? 工厂.createUserMessage({ content: [{ type: 'text', text: 文案 }], source: { kind: 源标记 } })
        : 手搓用户消息(文案)
      // ⚠⚠ 必须 await：followup 返回的是 Promise，不接住的话——
      //   它一旦 reject（会话正忙 / agent 已释放 / 流出错），就是**未处理的 rejection**，
      //   Node 22+ 默认当致命错误处理 ⇒ **整个 DSH 宿主进程退出**（2026-10-21 有用户报"装了鱼就死了"）
      await agent.followup(消息)
      // ⭐ 0.2.9（issue #8 前半段）：这里**不再**记「自己上次开口」。
      //   投递只是把一句念头塞进她的会话，她完全可以看完选择不说
      //   （真机上就发生过：投递成功、这一轮 1 秒结束、一个字没发，却照样吃掉了整个冷却）。
      //   现在改成「真的出现一条有正文的 assistant 消息」才算开口 —— 见 记她说话()。
      记账(`${前缀}已送出一句，DSH 会照常开一轮：「${文案}」`)
      // 让这一条先落到磁盘上，掉电也不会丢（拿不到 sessions 服务就算了）
      try {
        if (ctx.sessions && typeof ctx.sessions.flush === 'function') await ctx.sessions.flush(agent.session)
      } catch (error) {
        记账(`（提示：落盘没确认：${String((error && error.message) || error)}）`)
      }
    } catch (error) {
      记账(`followup 失败：${String((error && error.message) || error)}`)
```

</details>

**依据 3 · 源码核查**：[lib/host.js:954-973](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L954-L973)

会话事件决定实际开口时机。

<details>
<summary>查看原文（20行）</summary>

```text
    记她说话(session, event) {
      if (!event) return
      if (event.type === 'user/message') {
        const 来源 = event.data && event.data.source
        if (来源 && 来源.kind === 源标记) return
        她上次说话.set(String(session.id), event.time)
        return
      }
      // ⭐ 0.2.9（issue #8 前半段）：冷却只认「她**真的说了话**」。
      //   · assistant/message 里没有非空 text 块（只想了、只调了工具）→ 不算
      //   · 不是勾着的目标会话（别的会话、子代理）→ 也不算
      if (event.type !== 'assistant/message') return
      if (!说了话(event.data && event.data.message)) return
      const sid = String(session.id)
      if (!读配置().目标会话.some((id) => 会话键(id) === 会话键(sid))) return
      自己上次开口 = event.time
    },
    目标活着() {
      const 配置 = 读配置()
      if (配置.目标会话.length === 0) return false
```

</details>

#### 缺口

- 没有实测模型是否稳定区分块和相邻消息
  **影响**：原会话开轮增量依赖正确归因
  **进一步探讨**：以虚构提示比较有无新标签时模型对后续用户的解释。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版跟随最近会话的选择顺序为何改变？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

0.3.4 把忙会话留在最近活跃排序中。跟随模式先排除归档和无有效 ID，再从活会话只选最高项。第二轮统一检查选中项当前是否可用；最近活跃项正忙时本轮跳过，不转投次近的闲会话。手动配置多个目标会继续在符合条件的候选中挑一个。自动才会检查开关、安静时段、概率和冷却；冷却是进程内对开口的计时，不是每个候选一套。后台缺 timer 时仅手动和设置仍可用，回调错误被记录。真正开口仍要从助手事件确认，自动分支停用不保证取消此前接受的已在途模型工作。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:731-768](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L731-L768)

自动门槛和新版跟随排序。

<details>
<summary>查看原文（38行）</summary>

```text
  async function 掷一次(来源, 模式) {
    const 配置 = 读配置()
    const 演练 = 模式 === '演练' || (模式 === '自动' && 配置.试运行)
    // ⚠ 整轮**只取一次"现在"**（安静时段、峰谷判档、记账都用它）——
    //   免得刚好压在边界上（比如 12:00:00）时，判档和记账说的不是同一档。
    const 现在 = new Date()

    if (模式 === '自动' && !配置.总开关) return 记账('总开关是关着的，这轮不动')
    if (模式 === '自动') {
      const 小时 = 现在.getHours()
      if (在安静时段(小时, 配置.安静起, 配置.安静止)) {
        return 记账(`现在 ${小时} 点在安静时段（${配置.安静起}~${配置.安静止}）里，这轮不掷`)
      }
    }

    // ⭐ 1.3.3（issue #9）：「跟随最近活跃」模式 —— 不用勾，自己找她最近在说话的那一间
    let 候选ids = Array.isArray(配置.目标会话) ? 配置.目标会话.slice() : []
    if (配置.跟随模式) {
      const 归档的0 = 归档名单(ctx)
      const 活的 = []
      try {
        for (const a of ctx.agents.list() || []) {
          const id = a && (a.id || (a.session && a.session.id))
          if (!id) continue
          if (归档的0.has(会话键(id))) continue
          // ⭐ 0.3.4（issue #11）：这里**不能**先把「忙」的会话筛掉。
          //   以前先 `continue` 掉 status !== 'idle'，然后才按最近活跃排 ——
          //   等于「最近活跃」只在闲着的会话里选：你正在聊的那间再新也进不来，
          //   只能挑到旁边闲着的旧会话，形成「搭话 → 我回 → 它更活跃 → 又被搭话」的循环。
          //   正确做法是照旧排序，选出来之后交给下游统一的「忙 → 不可用」判断（忙就这轮不搭话）。
          活的.push({ id: String(id), 时: 最近活跃(ctx, String(id)) })
        }
      } catch (error) {}
      if (!活的.length) return 记账('跟随最近活跃：现在没有活着的会话，这轮什么都不做')
      活的.sort((x, y) => y.时 - x.时)
      候选ids = [活的[0].id]
      记账('跟随最近活跃：这次选 ' + 短id(活的[0].id))
    }
```

</details>

**依据 2 · 源码核查**：[lib/host.js:774-811](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L774-L811)

第二阶段可用性检查及全体冷却变量。

<details>
<summary>查看原文（38行）</summary>

```text
    const 可用 = []
    const 不可用 = []
    // ⭐ 已归档的会话不参与（归档只是藏起来，agent 可能还在；往里塞话等于往废纸篓里说）
    const 归档的 = 归档名单(ctx)
    for (const id of 候选ids) {
      if (归档的.has(会话键(id))) {
        不可用.push(`${短id(id)}(已归档)`)
        continue
      }
      const a = 找agent(ctx, id)
      if (a === undefined) {
        不可用.push(`${短id(id)}(没活着)`)
        continue
      }
      const 状态 = a.status
      if (状态 !== undefined && 状态 !== 'idle') {
        不可用.push(`${短id(id)}(忙)`)
        continue
      }
      可用.push({ id, agent: a })
    }
    if (可用.length === 0) {
      return 记账(
        `勾的目标会话现在都不能说话（${不可用.join('、') || '（空）'}）—— 按设计**不自动唤醒**，这轮什么都不做`,
      )
    }
    const 挑中 = 可用[Math.floor(Math.random() * 可用.length)]
    const 目标id = 挑中.id
    const agent = 挑中.agent
    const 挑的说法 = 可用.length > 1 ? `（勾了 ${可用.length} 个可用，这次挑 ${短id(目标id)}）` : ''

    // 「主动搭话」之后的冷却（单独一格配置；跟"她多久没说话"那两个阈值是两回事）。
    // ⚠ 0 = 不冷却：刚开口过也照投。
    if (模式 === '自动' && 配置.搭话冷却分钟 > 0 && 自己上次开口 !== 0) {
      const 冷却 = (Date.now() - 自己上次开口) / 60000
      if (冷却 < 配置.搭话冷却分钟) {
        return 记账(`自己刚开过口（${冷却.toFixed(1)} 分钟前，冷却 ${配置.搭话冷却分钟} 分钟），这轮不重复`)
      }
```

</details>

**依据 3 · 源码核查**：[lib/host.js:892-921](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L892-L921)

计时器可用性、配置轮换和错误处理。

<details>
<summary>查看原文（30行）</summary>

```text
  function 换表(间隔分钟) {
    if (停表 !== null) {
      try {
        停表()
      } catch (error) {
        // 停表失败也无所谓：表本身会在插件卸载时被 Cordis 收走
      }
      停表 = null
    }
    if (间隔分钟 === null) return
    if (typeof ctx.interval !== 'function') {
      记账('拿不到 timer 服务（ctx.interval 不在），定时掷骰不会跑 —— 但设置页和手动手动按钮还能用')
      return
    }
    表上的间隔 = 间隔分钟
    停表 = ctx.interval(() => {
      void 掷一次('定时', '自动')
        .catch((error) => 记账(`这一轮出错：${String((error && error.message) || error)}`))
        .finally(() => {
          // 设置里改了间隔 → 下一轮按新间隔走（这样从设置页改完不用重启插件）
          try {
            const 现在间隔 = 读配置().间隔分钟
            if (现在间隔 !== 表上的间隔) 换表(现在间隔)
          } catch (error) {
            // ⚠ finally 里再抛出会变成"未处理的 rejection"，等于把宿主带走 —— 这里必须吞掉
            记账(`换间隔时出错（已忽略）：${String((error && error.message) || error)}`)
          }
        })
        .catch(() => {})   // 最后一道兜底：这条链绝不许漏出未处理的 rejection
    }, 间隔分钟 * 60 * 1000)
```

</details>

**依据 4 · 源码核查**：[lib/host.js:954-973](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L954-L973)

识别有效助手消息再更新开口时间。

<details>
<summary>查看原文（20行）</summary>

```text
    记她说话(session, event) {
      if (!event) return
      if (event.type === 'user/message') {
        const 来源 = event.data && event.data.source
        if (来源 && 来源.kind === 源标记) return
        她上次说话.set(String(session.id), event.time)
        return
      }
      // ⭐ 0.2.9（issue #8 前半段）：冷却只认「她**真的说了话**」。
      //   · assistant/message 里没有非空 text 块（只想了、只调了工具）→ 不算
      //   · 不是勾着的目标会话（别的会话、子代理）→ 也不算
      if (event.type !== 'assistant/message') return
      if (!说了话(event.data && event.data.message)) return
      const sid = String(session.id)
      if (!读配置().目标会话.some((id) => 会话键(id) === 会话键(sid))) return
      自己上次开口 = event.time
    },
    目标活着() {
      const 配置 = 读配置()
      if (配置.目标会话.length === 0) return false
```

</details>

#### 缺口

- 快速状态变化和并发定时判断未在同宿主验证
  **影响**：不能从排序顺序推出零误投
  **进一步探讨**：对照一个忙而活跃、一个闲而更旧的会话，用固定时钟观察日志与实际请求。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 部署限制和升级提示怎样影响使用与退出？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

新版优先让宿主连接服务对管理动作判断；宿主办理并允许时不再额外运行插件的本机来源规则。服务未提供或异常时保留本地来源检查作为防御，后者只是一层限制，不应作为远程管理授权保证。更新 helper 同样转用反射取得 Host pluginManager，将已应用、需重启、取消和失败翻译为不同回报；没有结果对象时仅提示可能安装，实际版本仍需读回。卸载关闭定时器和会话监听，但以前触发的内容属于宿主会话，退出应核对后续无调度与历史状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:1146-1167](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L1146-L1167)

宿主连接的拒绝和确认判定。

<details>
<summary>查看原文（22行）</summary>

```text
    let 拒
    // ⭐ 0.3.4（issue #12）：宿主有没有真的把关过。
    //   以前不管宿主认没认，这里都再用「只认 loopback」的名单拦一遍 ——
    //   从局域网 IP / 反代域名打开时会话清单能看、**所有 POST 全 403**（保存、勾选、掷一次都失败）。
    let 宿主已把关 = false
    try {
      const 连接 = ctx.get && ctx.get('connection')
      if (连接 && typeof 连接.requestRejection === 'function') {
        宿主已把关 = true
        拒 = 连接.requestRejection(req)
      }
    } catch (error) {
      拒 = undefined
      宿主已把关 = false
    }
    if (拒 !== undefined) {
      res.writeHead(拒 || 403, { 'content-type': 'text/plain; charset=utf-8' })
      res.end(拒 === 401 ? 'unauthorized' : 'forbidden')
      return true
    }
    // 宿主那套同源判断比我们全（trustedHosts / 本机 bind 地址 / 同源 Origin 都认），它放行就放行
    if (宿主已把关) return false
```

</details>

**依据 2 · 源码核查**：[lib/host.js:1427-1459](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L1427-L1459)

事件监听与停表生命周期。

<details>
<summary>查看原文（33行）</summary>

```text
  ctx.effect(() => {
    const 摘 = ctx.on('session/event', (session, event) => {
      try {
        体.记她说话(session, event)
      } catch (error) {}
    })
    return () => {
      try {
        if (typeof 摘 === 'function') 摘()
      } catch (error) {}
    }
  }, 'speak-up: 记下她上次说话的时间')

  // 目标会话那一轮要是炸了，至少在日志里留一句（角色填 developer 时就会走到这儿）
  ctx.effect(() => {
    const 摘 = ctx.on('agent/error', ({ agent, error }) => {
      try {
        if (!agent || !体.配置().目标会话.some((id) => 会话键(id) === 会话键(agent.id))) return
        体.记账(`目标会话这一轮报错了：${String((error && error.message) || error)}`)
      } catch (e2) {}
    })
    return () => {
      try {
        if (typeof 摘 === 'function') 摘()
      } catch (error) {}
    }
  }, 'speak-up: 目标会话报错留痕')

  // 挂表 + 卸载时收摊
  ctx.effect(() => {
    体.开表()
    return () => 体.收摊()
  }, 'speak-up: 定时掷骰')
```

</details>

**依据 3 · 源码核查**：[lib/selfupdate.mjs:178-201](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/selfupdate.mjs#L178-L201)

更新服务获取和回报分类。

<details>
<summary>查看原文（24行）</summary>

```text
  function 取插件管理(c) {
    if (!c) return null
    try {
      const 反 = c.reflect
      if (反 && typeof 反.get === 'function') return 反.get('pluginManager') || null
    } catch (e) { /* 没有 reflect 就退回直接读 */ }
    try {
      return c.pluginManager || null
    } catch (e) {
      return null
    }
  }

  // 把宿主的安装结果翻成一句人话。
  // 宿主 installBundle 返回的是 { changed, application, restartReason?, stage, error?: { code } }，
  // 以前不看它，一律报「已经开始装了」—— 其实可能是 already-installed 被拒。
  function 看装的结果(r) {
    if (!r) return { ok: true, 说: '宿主没回结果，可能已经在装了 —— 重启（或重载）一次 dsh 后看版本' }
    const 状态 = String(r.application || '')
    if (状态 === 'applied' || 状态 === 'overridden') return { ok: true, 说: '装好了' }
    if (状态 === 'restart-required') {
      return { ok: true, 说: '装好了，重启（或重载）一次 dsh 才生效' + (r.restartReason ? '（' + String(r.restartReason) + '）' : '') }
    }
    if (状态 === 'cancelled') return { ok: false, 说: '安装被取消了（已恢复原来的文件）' }
```

</details>

**依据 4 · 源码核查**：[lib/selfupdate.mjs:217-236](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/selfupdate.mjs#L217-L236)

宿主安装过程和失败退路。

<details>
<summary>查看原文（20行）</summary>

```text
  async function install(ctx) {
    if (是开发副本) {
      return { ok: false, error: '这是本地开发副本（link: 进来的），一键更新会把你正在改的目录换成仓库里的版本 —— 要更新请在仓库里 git pull' }
    }
    const pm = 取插件管理(ctx)
    if (!pm || typeof pm.installBundle !== 'function') {
      return { ok: false, error: '这版 DSH 没有插件管理接口，装不了；请手动更新' }
    }
    const spec = 取安装来源() || (meta.name ? String(meta.name) : '')
    if (!spec) return { ok: false, error: '不知道该从哪儿装（既没有仓库地址，也没记录安装来源）' }
    try {
      log('一键更新：开始装 ' + spec)
      const r = await pm.installBundle(spec)
      const 判 = 看装的结果(r)
      log('一键更新：' + 判.说 + (r ? '（application=' + String(r.application || '?') + (r.error && r.error.code ? ', code=' + String(r.error.code) : '') + '）' : ''))
      return 判.ok
        ? { ok: true, spec, say: 判.说, result: r || null }
        : { ok: false, spec, error: 判.说, result: r || null }
    } catch (e) {
      log('一键更新失败：' + String((e && e.message) || e))
```

</details>

#### 缺口

- 局域网和反向代理宿主的真实授权以及实际升级均未测
  **影响**：不根据插件一项判定部署访问控制
  **进一步探讨**：在隔离宿主用授权的面板会话检查不同部署和版本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较打扰、主动对话机会与模型用量？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

对频繁使用同伙伴并接受可预期提醒的人，先用两条虚构会话演练，不开真实后台。对照固定提醒和自己发消息，对应会话不忙、确需提示而且没有将用户文本误解是合格结果。定时体有额外模型费用风险，人工要调整安静时段和回顾失败回执。分别统计因忙或安静时段而跳过、演练未调用 followup、已请求但无有效回复、已请求且有有效回复。费用以模型供应商实际用量及账单为准。以这些状态为基础，检查用户能否管住打扰的同时保留希望主动获得的对话机会。若演练仍频繁导向意外会话或停用状态与记录不一致，就回到手动提醒。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host.js:738-768](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L738-L768)

自动启用、时间和候选条件。

<details>
<summary>查看原文（31行）</summary>

```text
    if (模式 === '自动' && !配置.总开关) return 记账('总开关是关着的，这轮不动')
    if (模式 === '自动') {
      const 小时 = 现在.getHours()
      if (在安静时段(小时, 配置.安静起, 配置.安静止)) {
        return 记账(`现在 ${小时} 点在安静时段（${配置.安静起}~${配置.安静止}）里，这轮不掷`)
      }
    }

    // ⭐ 1.3.3（issue #9）：「跟随最近活跃」模式 —— 不用勾，自己找她最近在说话的那一间
    let 候选ids = Array.isArray(配置.目标会话) ? 配置.目标会话.slice() : []
    if (配置.跟随模式) {
      const 归档的0 = 归档名单(ctx)
      const 活的 = []
      try {
        for (const a of ctx.agents.list() || []) {
          const id = a && (a.id || (a.session && a.session.id))
          if (!id) continue
          if (归档的0.has(会话键(id))) continue
          // ⭐ 0.3.4（issue #11）：这里**不能**先把「忙」的会话筛掉。
          //   以前先 `continue` 掉 status !== 'idle'，然后才按最近活跃排 ——
          //   等于「最近活跃」只在闲着的会话里选：你正在聊的那间再新也进不来，
          //   只能挑到旁边闲着的旧会话，形成「搭话 → 我回 → 它更活跃 → 又被搭话」的循环。
          //   正确做法是照旧排序，选出来之后交给下游统一的「忙 → 不可用」判断（忙就这轮不搭话）。
          活的.push({ id: String(id), 时: 最近活跃(ctx, String(id)) })
        }
      } catch (error) {}
      if (!活的.length) return 记账('跟随最近活跃：现在没有活着的会话，这轮什么都不做')
      活的.sort((x, y) => y.时 - x.时)
      候选ids = [活的[0].id]
      记账('跟随最近活跃：这次选 ' + 短id(活的[0].id))
    }
```

</details>

**依据 2 · 源码核查**：[lib/host.js:861-887](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L861-L887)

演练与已投递的区别。

<details>
<summary>查看原文（27行）</summary>

```text
    if (演练) {
      return 记账(`${前缀}演练：本来要往「${目标id}」送一句「${框住内心话(配置.触发文案, 现在).split(String.fromCharCode(10)).join(' ')}」`)
    }

    const 文案 = 框住内心话(配置.触发文案, 现在)
    try {
      const 工厂 = await 拿造消息工厂()
      const 消息 = 工厂
        ? 工厂.createUserMessage({ content: [{ type: 'text', text: 文案 }], source: { kind: 源标记 } })
        : 手搓用户消息(文案)
      // ⚠⚠ 必须 await：followup 返回的是 Promise，不接住的话——
      //   它一旦 reject（会话正忙 / agent 已释放 / 流出错），就是**未处理的 rejection**，
      //   Node 22+ 默认当致命错误处理 ⇒ **整个 DSH 宿主进程退出**（2026-10-21 有用户报"装了鱼就死了"）
      await agent.followup(消息)
      // ⭐ 0.2.9（issue #8 前半段）：这里**不再**记「自己上次开口」。
      //   投递只是把一句念头塞进她的会话，她完全可以看完选择不说
      //   （真机上就发生过：投递成功、这一轮 1 秒结束、一个字没发，却照样吃掉了整个冷却）。
      //   现在改成「真的出现一条有正文的 assistant 消息」才算开口 —— 见 记她说话()。
      记账(`${前缀}已送出一句，DSH 会照常开一轮：「${文案}」`)
      // 让这一条先落到磁盘上，掉电也不会丢（拿不到 sessions 服务就算了）
      try {
        if (ctx.sessions && typeof ctx.sessions.flush === 'function') await ctx.sessions.flush(agent.session)
      } catch (error) {
        记账(`（提示：落盘没确认：${String((error && error.message) || error)}）`)
      }
    } catch (error) {
      记账(`followup 失败：${String((error && error.message) || error)}`)
```

</details>

**依据 3 · 源码核查**：[lib/host.js:1455-1459](https://github.com/Yuuyuko-uu/dsh-speak-up/blob/de0bb3903d8bb61c93a61a3c7f0267e5a01af6ac/lib/host.js#L1455-L1459)

退出前后定时器边界。

```text
  // 挂表 + 卸载时收摊
  ctx.effect(() => {
    体.开表()
    return () => 体.收摊()
  }, 'speak-up: 定时掷骰')
```

#### 缺口

- 没有同条件用户体验、令牌用量或打扰率数据
  **影响**：现在只建议演练而非持续开启
  **进一步探讨**：以固定时间表并比较两会话处理后进入模型的次数。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
