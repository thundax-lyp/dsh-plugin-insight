# DSH Cockpit

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[b353ca5](https://github.com/zoe1nan/dsh-cockpit/tree/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zoe1nan/dsh-cockpit) [![npm 30d 429](https://img.shields.io/static/v1?label=npm+30d&message=429&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cockpit) [![最新发布 2026-08-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cockpit)
<!-- END META -->

> **功能**：在 DSH 指挥台查看会话、任务与事件状态，提供诊断及可选桌面胶囊。

> **亮点**：[Q01](#research-q01) 集中查看多会话与最新动作。

> **主要限制**：[Q02](#research-q02) 窗口不足和快照失败影响完整性，需独立回读。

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
  - [Q01 · 面板怎样获得已经进行中的会话？](#detail-section-11)
  - [Q02 · 逾出事件窗口会呈现什么盲区？](#detail-section-12)
  - [Q03 · 依赖和诊断要查哪些？](#detail-section-13)
  - [Q04 · 如何对照是否节省排查？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要同时检查本机多个 DSH 会话的人。

逐个打开主会话检查历史。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 事件观察 | 寻找最近进度 | 有限尾部 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH Web 与会话事件 | 必要 | 面板状态 | 回原会话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 观察 | 用户核对两个会话 | 命中正确回执 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 试用 | 本地配置 | 定位任务 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 集中显示 | 近期事件 | 任务验收 |

> **思考**：[Q02](#research-q02) 窗口不足和快照失败影响完整性，需独立回读。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 集中查看多会话与最新动作。

[Q02](#research-q02) 重放和新事件以序号衔接。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 窗口不足和快照失败影响完整性，需独立回读。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 对照两个合成会话与实际回执。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持路由及事件使用，未运行。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 b353ca50 的本地面板、事件回放和诊断可见性。未运行、连接远端或触发控制操作。
- 下一步：检查界面所选会话、最新事件及产物。

**分析版本**

- **仓库**：[zoe1nan/dsh-cockpit](https://github.com/zoe1nan/dsh-cockpit)
- **版本号**：1.2.2（[固定提交 b353ca5](https://github.com/zoe1nan/dsh-cockpit/tree/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934)）
- **版本日期**：2026-10-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证显示事件窗口与更新时间能否减少误判。

检查界面所选会话、最新事件及产物。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 1279 | — | — | 13594 |
| .js | source | 4 | 8201 | 7059 | 785 | — |
| .js | example | 1 | 93 | 75 | 11 | — |
| .md | example | 1 | 37 | — | — | 289 |
| .mjs | source | 4 | 1016 | 892 | 80 | — |
| .mjs | test | 3 | 312 | 253 | 25 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/zoe1nan/dsh-cockpit/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zoe1nan/dsh-cockpit/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 会话中途打开指挥台，怎样辨认当前任务、最近事件和主会话里的真实结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 面板怎样获得已经进行中的会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主挂载独立界面和数据路由。每个首次察觉的会话从有限的最新历史重放，随后记录实时事件和序号，并通过间隔检查补可读增量。比手工对照多个会话能集中观察，但必须确认面板正在显示相应会话。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2651-2665](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/index.js#L2651-L2665)

注册本地面板。

<details>
<summary>查看原文（15行）</summary>

```text
    () => ctx.webServer.register({
      kind: 'exact',
      path: '/cockpit',
      handler: (req, res) => {
        res.writeHead(302, { Location: '/cockpit/' })
        res.end()
      },
    }),
    'dsh-cockpit: /cockpit',
  )
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/cockpit/', handler: indexRoute }), 'dsh-cockpit: /cockpit/')
  ctx.effect(
    () => ctx.webServer.register({ kind: 'prefix', path: '/cockpit', handler: cockpitRoute }),
    'dsh-cockpit: /cockpit prefix',
  )
```

</details>

**依据 2 · 源码核查**：[index.js:2227-2251](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/index.js#L2227-L2251)

首读有界重放与后续增量。

<details>
<summary>查看原文（25行）</summary>

```text
  function replayTail(session) {
    const id = safe(() => String(session.id), '')
    if (id === '') return
    const end = safe(() => Number(session.seq) || 0, 0)
    const from = Math.max(0, end - REPLAY_EVENTS)
    if (end > from) {
      const events = safe(() => session.snapshotEvents(from, end), null)
      if (Array.isArray(events)) for (const event of events) tracker.feed(session, event)
    }
    lastSeq.set(id, end)
  }

  // Sessions whose tail has been replayed once; afterwards only deltas are fed.
  const hydrated = new Set()

  ctx.on('session/event', (session, event) => {
    const id = safe(() => String(session.id), '')
    if (id !== '' && !hydrated.has(id)) {
      hydrated.add(id)
      replayTail(session)
      return
    }
    tracker.feed(session, event)
    lastSeq.set(id, safe(() => Number(session.seq) || 0, 0))
  })
```

</details>

#### 缺口

- 未运行多个会话。
  **影响**：不能保证初次状态和界面选择。
  **进一步探讨**：用两条非敏感合成流对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 逾出事件窗口会呈现什么盲区？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

只取有限尾部，窗口没有对应起始事件时不能从面板证实这一轮正在执行。读取异常和不可用事件快照也使局部状态不可依赖，须回主会话、真实文件或明确回执。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2223-2237](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/index.js#L2223-L2237)

窗口只覆盖可读取尾部。

<details>
<summary>查看原文（15行）</summary>

```text
   * `lastSeq` without replaying history, so an in-flight turn stayed invisible
   * until the next turn/start. Feeding the tail through the same Tracker folds
   * turn/start + turn/end pairs in order; a window that opens inside a turn
   * never contains turn/start, so it cannot fabricate a "ghost running". */
  function replayTail(session) {
    const id = safe(() => String(session.id), '')
    if (id === '') return
    const end = safe(() => Number(session.seq) || 0, 0)
    const from = Math.max(0, end - REPLAY_EVENTS)
    if (end > from) {
      const events = safe(() => session.snapshotEvents(from, end), null)
      if (Array.isArray(events)) for (const event of events) tracker.feed(session, event)
    }
    lastSeq.set(id, end)
  }
```

</details>

**依据 2 · 源码核查**：[index.js:2253-2269](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/index.js#L2253-L2269)

轮询追踪序号和快照。

<details>
<summary>查看原文（17行）</summary>

```text
  const poll = setInterval(() => {
    for (const session of watchedSessions()) {
      const id = safe(() => String(session.id), '')
      if (id === '') continue
      const known = lastSeq.get(id)
      const end = safe(() => Number(session.seq) || 0, 0)
      if (known === undefined) {
        hydrated.add(id)
        replayTail(session)
        continue
      }
      if (end <= known) continue
      const events = safe(() => session.snapshotEvents(known, end), null)
      if (Array.isArray(events)) {
        for (const event of events) tracker.feed(session, event)
      }
      lastSeq.set(id, end)
```

</details>

#### 缺口

- 无超窗口或缺流测试。
  **影响**：无法确认漏事件提示。
  **进一步探讨**：在合成事件复制里比较主线。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 依赖和诊断要查哪些？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

宿主路由存在后获得面板，实际运行依赖会话事件源。作者说明桌面胶囊限 Windows，网络通知还有浏览器上下文要求；在本机浏览器中先查回会话，比依赖附加界面容易核实。诊断导出前先检查本地内容范围。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2661-2665](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/index.js#L2661-L2665)

宿主依赖。

```text
  ctx.effect(() => ctx.webServer.register({ kind: 'exact', path: '/cockpit/', handler: indexRoute }), 'dsh-cockpit: /cockpit/')
  ctx.effect(
    () => ctx.webServer.register({ kind: 'prefix', path: '/cockpit', handler: cockpitRoute }),
    'dsh-cockpit: /cockpit prefix',
  )
```

**依据 2 · 作者声明**：[README.md:24-32](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/README.md#L24-L32)

作者说明事件、诊断和视图。

```text
- **实时编队**：每个成员的模型、真实 token 数、当前动作、负责范围（自动从任务主题/改动文件归纳）；按运行中 / 空闲 / 异常分组，运行中永远在前
- **任务板**：共享任务、状态列、依赖关系（`blockedBy`）、两人的写域重叠会被标成「双写风险」
- **计划兜底**：没有共享任务板时，自动用本轮 todo 计划铺满任务板，永远不空
- **实时流**：工具调用说人话（`运行命令` / `编辑文件` / `搜索内容` …），参数一行省略、点击展开
- **本轮数据**：进度、token、耗时、步骤、模型、状态，液面进度条随事件实时更新
- **会话切换**：点左栏会话或顶部 pill 即切换，每个标签页记住自己的选择；顶栏「复制链接」给出可分享的视图链接，别人打开就落在同一个会话（v1.1）
- **自检与诊断**：设置页一键自检（插件 / 状态数据 / 实时流 / 胶囊 / HUD 数据桥 / 远程 / 待审批 / 宿主接口），异常一眼可见，可复制完整报告发给维护者（v1.1）
- **设置页重排**：连接/设备 → 胶囊 → 自检 → 通知 → 别名 → 关于，卡头与说明统一，窄屏同序（v1.2）
- **反馈一致**：成功/提醒/失败用同一套语气与停留时长，失败文案直接给出下一步（v1.2）
```

**依据 3 · 作者声明**：[README.md:133-138](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/README.md#L133-L138)

作者限定桌面和通知。

```text
## 已知限制

- 桌面胶囊仅 Windows；macOS / Linux 只有指挥台
- PWA 安装与系统通知要求安全上下文（HTTPS 或 localhost）；局域网 HTTP 只能当网页用（设置页会提示）
- 后台 Web Push 尚未实现，当前只有前台/系统通知
- DSH 团队模型只增不减：同一会话里 teammate 无法删除，Cockpit 用折叠分组保持界面干净
```

#### 缺口

- 未跑平台浏览器。
  **影响**：无法承诺跨端通知与数据准确。
  **进一步探讨**：保留 DSH 本地状态作为对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何对照是否节省排查？

**研究主题**：采用判断、新假设与验证

#### 完整回答

用两条无害会话，一条已完成、一条长时间运行，对照面板和本地原入口。检查面板是否早发现异常、能否找到真实回执。偏差时回到 DSH 主线。可检验显示重放起点和最新事件时间是否降低误判。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2227-2237](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/index.js#L2227-L2237)

可记录窗口和序号。

<details>
<summary>查看原文（11行）</summary>

```text
  function replayTail(session) {
    const id = safe(() => String(session.id), '')
    if (id === '') return
    const end = safe(() => Number(session.seq) || 0, 0)
    const from = Math.max(0, end - REPLAY_EVENTS)
    if (end > from) {
      const events = safe(() => session.snapshotEvents(from, end), null)
      if (Array.isArray(events)) for (const event of events) tracker.feed(session, event)
    }
    lastSeq.set(id, end)
  }
```

</details>

**依据 2 · 源码核查**：[index.js:2253-2269](https://github.com/zoe1nan/dsh-cockpit/blob/b353ca50fe88f70fbde1fd3a8e9a9aa2bf96c934/index.js#L2253-L2269)

可核对增量。

<details>
<summary>查看原文（17行）</summary>

```text
  const poll = setInterval(() => {
    for (const session of watchedSessions()) {
      const id = safe(() => String(session.id), '')
      if (id === '') continue
      const known = lastSeq.get(id)
      const end = safe(() => Number(session.seq) || 0, 0)
      if (known === undefined) {
        hydrated.add(id)
        replayTail(session)
        continue
      }
      if (end <= known) continue
      const events = safe(() => session.snapshotEvents(known, end), null)
      if (Array.isArray(events)) {
        for (const event of events) tracker.feed(session, event)
      }
      lastSeq.set(id, end)
```

</details>

#### 缺口

- 没有排查耗时或任务结果。
  **影响**：只建议受控试用。
  **进一步探讨**：比较误判和真实回执。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
