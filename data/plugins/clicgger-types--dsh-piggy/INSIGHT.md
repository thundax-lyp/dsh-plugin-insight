# dsh-piggy

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[cee4545](https://github.com/CLICGGER-TYPES/dsh-piggy/tree/cee4545a0206cb1eafd7ab364e43608967d460a1)

<!-- BEGIN META -->
[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/CLICGGER-TYPES/dsh-piggy) [![npm 30d 2,398](https://img.shields.io/static/v1?label=npm+30d&message=2%2C398&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-piggy) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-piggy)
<!-- END META -->

> **功能**：在 DeepSeek Harness 网页内养一只宠物猪，可用面板或命令照顾，并按宿主工作事件改变其游戏状态。

> **亮点**：把会话事件分类、非模型式养成与本地收据相连，重新送达同一事件时可识别重复。见 [Q02](#research-q02)。

> **主要限制**：宿主暂存事件的队列有限且只存内存，外部投递、内嵌保存和实际可见状态需分别核对。见 [Q03](#research-q03)。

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
  - [Q01 · 为什么直接放在工作会话里，而非另开宠物程序？](#detail-section-11)
  - [Q02 · 宿主事件如何改变本地状态？](#detail-section-12)
  - [Q03 · 何时会漏计，外部及云保存和默认模式如何区分？](#detail-section-13)
  - [Q04 · 谁适合在可退出条件下试用？](#detail-section-14)
  - [Q05 · 能否用收据降低模式切换后的诊断负担？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：日常使用 DSH Web 的个人可在当前界面内照顾宠物并查看宿主事件带来的游戏变化。见 [Q01](#research-q01)。

独立桌面宠物可在宿主外提供娱乐，无需依赖 DSH 事件，也没有默认的工作养成联动。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Web 面板 | 显示并操作宠物 | 使用 DSH Web，客户端构建需可读 |
| /pig 命令 | 文本查看与照顾 | 宿主命令服务可用，模式影响输出 |
| 工作事件联动 | 将会话及工具结果分类输入养成规则 | 队列未送达事件不保证恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与主机发布物 | 是 | 加载内嵌面板和事件 | 界面或宿主接线缺失 |
| 可写本地存档目录 | 是 | 保存宠物状态和工作收据 | 需查日志并保留现场 |
| 兼容桌面实例、Git 远端 | 按模式 | 外部宠物接入、云存档 | 保留独立内嵌使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 用户使用隔离 Web profile，保留原档 | 同一配置只装一种包身份 |
| 体验 | 用户发一个请求并检查面板和命令 | 两者读同一游戏状态 |
| 回退 | 用户停用后检查本地备份 | 不把外部暂存当已迁移 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 现有宿主和本地目录 | 版本核对和隔离试用 | 安装时长未知 |
| 持续使用 | 浏览器、运行时与磁盘 | 照顾、清理浮层和错误 | 开销未实测 |
| 失败恢复 | 存档副本 | 停用并核对存档收据 | 跨模式恢复工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主内养成 | 命令、面板与工作事件接线 | 界面可用性与干扰 |
| 单次游戏更新 | 本地事务和收据去重 | 跨重启总可靠性 |
| 模式切换 | 分离内嵌及外部路由 | 实际断开与恢复效果 |

> **思考**：宿主暂存事件的队列有限且只存内存，外部投递、内嵌保存和实际可见状态需分别核对。见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把会话事件分类、非模型式养成与本地收据相连，重新送达同一事件时可识别重复。见 [Q02](#research-q02)。

接入 DSH 的适配层与运行时分离，事务保存前后状态和正式收据。恢复阶段先比对实际内容，再继续状态提交。见 [Q02](#research-q02)。

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主暂存事件的队列有限且只存内存，外部投递、内嵌保存和实际可见状态需分别核对。见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在隔离 DSH 里用单一内嵌模式核对一次活动和存档，保持云关闭。若面板、命令或档案不一致，停止并保留副本。见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认 DSH 挂载、宿主事件映射和本地账本机制，未进行桌面、真实宿主或故障恢复复验。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、cordis.patch.yml、adapters/dsh/default-mode.js、src/client/index.js、adapters/dsh/work-observer-wiring.js、adapters/dsh/work-observer.js、runtime/index.js、runtime/work-ledger.js、adapters/dsh/external-controller.js、adapters/dsh/index.js、runtime/cloud-save-settings.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：本次只研究固定仓库的 DSH 根包，桌面、外部、云存档仅核对与根接线的依赖关系。
- 下一步：用隔离 profile 和可抛弃存档分别验证一次事件、重复回执、暂时不可写和卸载退出。

**分析版本**

- **仓库**：[CLICGGER-TYPES/dsh-piggy](https://github.com/CLICGGER-TYPES/dsh-piggy)
- **版本号**：0.37.3-rc.7（[固定提交 cee4545](https://github.com/CLICGGER-TYPES/dsh-piggy/tree/cee4545a0206cb1eafd7ab364e43608967d460a1)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

由各段可获得的状态拼成无正文的短回执，测试能否降低模式切换后的误判。见 [Q05](#research-q05)。

用隔离 profile 和可抛弃存档分别验证一次事件、重复回执、暂时不可写和卸载退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 630 | 97774 | 76260 | 16280 | — |
| .md | source | 193 | 25768 | — | — | 440899 |
| .cjs | source | 6 | 738 | 612 | 95 | — |
| .mjs | source | 49 | 6532 | 5343 | 912 | — |
| .js | test | 397 | 72794 | 63852 | 3649 | — |
| .md | example | 2 | 6 | — | — | 84 |
| .mjs | example | 1 | 23 | 20 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/CLICGGER-TYPES/dsh-piggy/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/CLICGGER-TYPES/dsh-piggy/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/CLICGGER-TYPES/dsh-piggy/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：宿主工作事件如何改变宠物状态，模式切换、存档和事件故障是否适合日常开启？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 为什么直接放在工作会话里，而非另开宠物程序？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合日常在 DSH Web 使用多轮消息或工具，同时想偶尔照顾宠物的个人。基线是桌面独立宠物或没有宿主联动的网页挂件，需要主动切换界面，无法直接使用宿主通知来让宠物进展。根包挂载后为 Web 注入面板，并通过 DSH commands 注册默认 /pig 文本入口。工作事件只抽象为消息、回合、工具结果或错误等类型，与桌面窗口无关。增量在于让游戏状态和工作事件发生关联，同时保留主动照顾入口。它并不改变用户任务是否正确，也没有直接依据说明提高生产效率。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:16-43](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/README.md#L16-L43)

作者区分 DSH 内嵌与桌面版、默认存档与主动照顾。

<details>
<summary>查看原文（28行）</summary>

```text
养一只会长大、上学、打工、旅行，也会跟你搭话的小猪。QQ 宠物式的单机养成，动森 NookPhone 风格的界面；同一份代码提供两种形态：住在 DeepSeek Harness 网页里的 DSH 插件，和独立的桌面版。

> **桌面版正在用 Rust 重构**  
> 现有桌面版仍是 Electron。后续桌面客户端将改用 Rust 重写（GPUI + Bevy），代码放在独立仓库 [CLICGGER-TYPES/piggy](https://github.com/CLICGGER-TYPES/piggy)，采用 MIT 许可。新客户端尚在开发中；在它完成前，本仓库继续维护 DSH 插件和现有 Electron 桌面版。

鼠标就能完成全部玩法。忙的时候，它会用背包里的东西照顾自己。游戏不注册模型工具，也不向对话注入宠物状态，照顾小猪不消耗模型 token。

## 亮点

- **养成**：最高 60 级，33 种职业，15 个旅行地点，12 种性格，1008 句台词。
- **菜园**：29 种作物、18 块地，按真实时间生长；浇水、除草、杀虫、施肥、多季收获，可雇帮工并安排巡逻。
- **小游戏**：20 层矿洞、盲盒与扭蛋、40 种鱼的钓鱼、番茄钟。
- **桌面多猪**：最多 4 个宠物窗口，共享同一 owner 的金币、背包和菜园。
- **联机房间（桌面版）**：同一局域网创建/加入房间，多位玩家各带一只猪同屏；只同步外观、位置和表情，不动存档。
- **本地优先**：存档在你自己机器上；云同步和局域网联机都默认关闭，需要时显式开启。
- **可扩展**：皮肤包、动作/音效素材包、在线扩展，都有格式校验和回退。

## 两种形态

| | DSH 插件 | 桌面版 |
|---|---|---|
| 运行位置 | DeepSeek Harness 页面内 | 独立 Electron 应用 |
| 安装 | `dsh plugin add` | 下载安装包或便携版 |
| 小猪 | 单猪 | 单猪，最多 4 个窗口 |
| 存档 | DSH 自己的存档 | 本地 userData，可导入 DSH 存档 |
| 适合 | 边工作边养 | 常驻桌面、多猪、托盘 |

两边的猪默认各自独立；需要合并时走导出/预览/备份后的完整档迁移，不会静默覆盖。
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:12-15](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/cordis.patch.yml#L12-L15)

实际包名进入宿主 profile。

```text
- insert:
    - id: dsh-piggy
      name: dsh-piggy
      config: {}
```

**依据 3 · 源码核查**：[adapters/dsh/default-mode.js:187-208](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/default-mode.js#L187-L208)

实际注入 Web 和命令，命令按模式用内嵌运行时或外部面板。

<details>
<summary>查看原文（22行）</summary>

```text
  ctx.inject(['webServer'], webCtx => {
    webServer = webCtx.webServer ?? null
    if (webServer === null) return () => {}
    // controller.init() 可能还没跑完，模式以它自己的状态为准；init 结束时还会再同步一次。
    syncRoutes()
    return () => { unmountEmbedded(); unmountPanel(); unmountManagement() }
  })

  ctx.inject(['commands'], commandCtx => commandCtx.commands.register({
    name: command,
    description: 'your pig 🐖: status · study · work · shop · travel · bag',
    input: { hint: '[hatch|feed|bathe|play|pet|study <科目>|work <job>|trip <目的地>|shop|buy|use|weigh|about]' },
    handler: invocation => {
      // 内嵌模式必须保持同步返回（旧宿主与兼容测试按同步结果读 text）；外部模式返回 Promise。
      try {
        if (controller.mode === 'external') return controller.panel.command(String(invocation.rawInput ?? ''))
        const runtime = embedded.ensure()
        return runtime.dispatchCommand(command, String(invocation.rawInput ?? ''), sessionOf(runtime))
      } catch (error) {
        return { kind: 'error', text: `🐖 猪摔了一跤：${error instanceof Error ? error.message : String(error)}` }
      }
    },
```

</details>

**依据 4 · 源码核查**：[src/client/index.js:41-55](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/src/client/index.js#L41-L55)

Web 游戏面板有实际挂载，并拦截重复实例。

<details>
<summary>查看原文（15行）</summary>

```text
export function mountGame(mountOptions) {
    var devMode = false
    // 整屏舞台是可选的挂载参数：网页版/默认桌面版不传，行为和以前完全一样。
    var stageCandidate = mountOptions !== null && typeof mountOptions === 'object' ? mountOptions.stage : null
    var stageOptions = stageCandidate !== null && typeof stageCandidate === 'object'
      && (stageCandidate.role === 'stage' || stageCandidate.role === 'ext') ? stageCandidate : null
    // Optional writable registry; a child keeps first-party packs in the default parent.
    var artResources = mountOptions !== null && typeof mountOptions === 'object' ? mountOptions.artResources : null
    if (artResources === null || artResources === undefined) artResources = createArtResourceRegistry()
    var identity = mountOptions !== null && typeof mountOptions === 'object' ? mountOptions.identity : null
    function mount() {
      if (document.querySelector('[' + MOUNTED + ']') !== null) {
        console.warn('[dsh-piggy] 已存在实例，跳过重复挂载')
        return () => {}
      }
```

</details>

#### 缺口

- 未观察用户是否愿意持续开启浮动界面
  **影响**：持续娱乐价值和干扰负担未知
  **进一步探讨**：以一周宿主会话与独立宠物使用时间作小型自愿对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主事件如何改变本地状态？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

适配器监听 DSH inbox 领取、回合停止、Agent 错误和工具结果。工具回调只用 isError 决定分类，事件由来源、进程启动生成的生产者标识加序号、类别和时间构成。默认在内嵌运行时中检查绑定会话和接受状态，然后将事务交给本地账本。已存在同键同内容收据返回重复，同键不同内容报冲突。接收先刷新旧记录，克隆状态，更新游戏规则并写带前后状态和收据的事务，恢复时比较实际磁盘及当前内存状态。冲突就保留现场，正常路径补齐状态和收据后删除待恢复事务。已死亡或未有宠物会生成 ignored 的处置，不能把有收据都理解成可见成长。该可靠性只从已收到适用事件的写入阶段算起，不替代宿主重启时的事件重放。

#### 证据与依据

**依据 1 · 源码核查**：[adapters/dsh/work-observer-wiring.js:17-27](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/work-observer-wiring.js#L17-L27)

事件映射只抽取类型，不复制工具正文或任务内容。

<details>
<summary>查看原文（11行）</summary>

```text
export function registerDshWorkObserver(ctx, { accept, warn }) {
  // Host callbacks have no durable identity; keep each generated event ID stable across 503 retries.
  // The accept callback names the exact runtime generation whose session owns the save; a
  // replaced/disposed runtime refuses instead of falling back to another pig or file.
  const observer = createWorkObserver({ accept, source: 'dsh', producer: randomUUID(), warn })
  const observe = type => observer.observe(type)
  ctx.on('agent/inbox/claimed', () => observe('message'))
  ctx.on('agent/turn-stopping', () => observe('turn'))
  ctx.on('agent/error', () => observe('agentError'))
  ctx.on('tools/result', (exec, result) => observe(result?.isError === true ? 'toolError' : 'tool'))
  return observer
```

</details>

**依据 2 · 源码核查**：[adapters/dsh/work-observer.js:38-47](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/work-observer.js#L38-L47)

事件结构与内存队列。

<details>
<summary>查看原文（10行）</summary>

```text
  function observe(type) {
    if (disposed) return false
    const event = { version: 1, source, id: `${producer}:${++sequence}`, type, at: now() }
    if (pending.length > 0) {
      if (pending.length >= limit) {
        warn('[dsh-piggy] DSH work event queue full; newest event dropped')
        return false
      }
      pending.push(event)
      return true
```

</details>

**依据 3 · 源码核查**：[runtime/index.js:327-339](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/runtime/index.js#L327-L339)

运行时检查会话并将持久接收结果接到状态更新。

<details>
<summary>查看原文（13行）</summary>

```text
    acceptWorkEvent(event, binding) {
      guards.assertAccepting()
      guards.selectSession(binding)
      try {
        guards.available()
        const result = ledger.receive(store, event)
        if (result.status === 'applied') epoch += 1
        if (result.status !== 'duplicate') options.onStateChanged?.()
        return result
      } catch (error) {
        store.journal?.record?.('error', 'work', '工作事务未确认，保留现场', { reason: error.message })
        throw error
      }
```

</details>

**依据 4 · 源码核查**：[runtime/work-ledger.js:57-85](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/runtime/work-ledger.js#L57-L85)

恢复核对磁盘、内存与收据，成功后撤销待恢复文件。

<details>
<summary>查看原文（29行）</summary>

```text
  function finish(store) {
    if (pending === null) return
    const disk = identity(savedState(statePath))
    const before = identity(pending.beforeState)
    const after = identity(pending.nextState)
    if (disk !== before && disk !== after) throw new Error('work state conflict; evidence preserved')
    if (store && ![before, after].includes(identity(store.state))) {
      throw new Error('work memory conflict; evidence preserved')
    }
    // 发布后的目录同步可能失败；恢复时先持久化 WAL，再写游戏状态。
    syncDirectory(directory)
    if (disk === before && pending.nextState !== null) {
      writeStateFile(statePath, pending.nextState)
    }
    // 上一次状态 rename 后的目录同步也可能失败，已是 nextState 时仍需补同步。
    syncDirectory(dirname(statePath))
    // flush 已撤下旧状态的节流计时器；安装不能再安排一次旧快照写盘。
    if (store) store.installCommittedState(structuredClone(pending.nextState))
    const key = workEventKey(pending.receipt)
    const existing = receipts.get(key)
    if (existing && identity(existing) !== identity(pending.receipt)) throw new Error('work receipt conflict; evidence preserved')
    if (!existing) {
      const next = new Map(receipts)
      next.set(key, pending.receipt)
      writeWorkJson(receiptPath, { version: 1, receipts: [...next.values()] })
      receipts = next
    }
    removeWorkFile(walPath)
    pending = null
```

</details>

**依据 5 · 源码核查**：[runtime/work-ledger.js:91-118](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/runtime/work-ledger.js#L91-L118)

收到重复、冲突、容量上限和新事务时各走不同分支。

<details>
<summary>查看原文（28行）</summary>

```text
  function receive(store, event) {
    const nowMs = now()
    validateWorkEvent(event, nowMs)
    finish(store)
    const existing = receipts.get(workEventKey(event))
    if (existing) {
      if (existing.at !== event.at || existing.type !== event.type) throw workError('work event id conflict', 409)
      return { ok: true, status: 'duplicate', disposition: existing.disposition }
    }
    const kept = new Map([...receipts].filter(([, receipt]) => receipt.at >= nowMs - WORK_EVENT_WINDOW_MS))
    if (kept.size !== receipts.size) {
      writeWorkJson(receiptPath, { version: 1, receipts: [...kept.values()] })
      receipts = kept
    }
    if (receipts.size >= RECEIPT_LIMIT) throw workError('work receipt capacity reached', 429)
    // 保存完整内存基线，让 WAL 的 beforeState 与当前 Store 一致。
    store.flush(true)
    syncDirectory(dirname(statePath))
    const beforeState = savedState(statePath)
    const nextState = structuredClone(store.state)
    const disposition = nextState === null || nextState.dead ? 'ignored' : 'applied'
    if (nextState !== null) { feed(nextState, event.type, nowMs); settleAchievements(nextState, nowMs) }
    const receipt = { ...event, disposition }
    const wal = { version: 1, statePath: resolve(statePath), beforeState, nextState, receipt }
    writeWorkJson(walPath, wal, () => { pending = wal })
    finish(store)
    return { ok: true, status: 'applied', disposition }
  }
```

</details>

#### 缺口

- 没有实际重启或断电注入结果
  **影响**：只能支持源码事务和分支，不能证明所有崩溃都无丢失
  **进一步探讨**：在隔离存档重放同一事件并分别在事务各个步骤中断，然后核对状态和收据

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时会漏计，外部及云保存和默认模式如何区分？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

运行时暂不可写返回 503 时，工作观察器在内存用同一事件 ID 退避，队列满丢最新事件并发告警，卸载清整个内存队列。没有宿主持久事件身份时，该环节不能保证每次宿主回调跨重启送达。默认内嵌和外部模式分别挂载运行时 Web 路由和面板代理，切换要移除旧路由；管理路由持续存在。外部模式单独把事件放进发件箱，开始调度并在关闭时刷盘，目标设备是否已处理应从后续收据确认。外部连接、OwnerDocument 模式和 Git 云存档均需分别理解。工作区默认 cloud settings 明确 off；还可配置显式 owner 路径，这会切到另一模式。此项未做实际多进程切换或外部同步验证。

#### 证据与依据

**依据 1 · 源码核查**：[adapters/dsh/work-observer.js:15-35](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/work-observer.js#L15-L35)

503 退避，其他异常告警并继续处理。

<details>
<summary>查看原文（21行）</summary>

```text
  function schedule() {
    if (timer !== null || disposed) return
    const delay = Math.min(MAX_RETRY_MS, 100 * 2 ** Math.min(Math.max(attempts - 1, 0), 6))
    timer = setTimer(() => { timer = null; drain() }, delay)
    timer?.unref?.()
  }

  function drain() {
    if (disposed) return
    while (pending.length > 0) {
      try {
        accept(pending[0])
        pending.shift()
        attempts = 0
      } catch (error) {
        if (error?.status === 503) { attempts += 1; schedule(); return }
        pending.shift()
        attempts = 0
        warn('[dsh-piggy] DSH work event failed; evidence preserved')
      }
    }
```

</details>

**依据 2 · 源码核查**：[adapters/dsh/work-observer.js:38-67](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/work-observer.js#L38-L67)

队列有限，卸载丢去待发送缓存。

<details>
<summary>查看原文（30行）</summary>

```text
  function observe(type) {
    if (disposed) return false
    const event = { version: 1, source, id: `${producer}:${++sequence}`, type, at: now() }
    if (pending.length > 0) {
      if (pending.length >= limit) {
        warn('[dsh-piggy] DSH work event queue full; newest event dropped')
        return false
      }
      pending.push(event)
      return true
    }
    try { accept(event); return true }
    catch (error) {
      if (error?.status === 503) {
        pending.push(event)
        attempts = 1
        schedule()
        return true
      }
      warn('[dsh-piggy] DSH work event failed; evidence preserved')
      return false
    }
  }

  function dispose() {
    if (disposed) return
    disposed = true
    if (timer !== null) clearTimer(timer)
    timer = null
    pending.length = 0
```

</details>

**依据 3 · 源码核查**：[adapters/dsh/default-mode.js:125-172](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/default-mode.js#L125-L172)

管理路由常驻，内嵌和代理路由互斥，切换处理旧运行时。

<details>
<summary>查看原文（48行）</summary>

```text
  /**
   * 路由只有这一套规矩，模式直接从 controller 读，不在插件里另存一份：
   * - 管理路由（/external/*）两个模式都挂：正常模式打开设置也要能读状态、重查。
   * - 面板代理只在外部模式挂：内嵌模式下运行时会注册同路径的 /state、/act、/ext，
   *   两套同时挂上就重复占位；代理是外部猪的唯一入口，切换时必须补上。
   * 幂等：重复调用只会补齐缺的那一组。
   */
  function syncRoutes() {
    if (webServer === null || closed) return
    mountManagement()
    if (controller.mode === 'external') {
      unmountEmbedded()
      mountPanel()
    } else {
      unmountPanel()
      mountEmbedded()
    }
  }

  const embedded = {
    ensure: () => {
      if (closed) throw new Error('dsh-piggy disposed')
      const current = ensureRuntime()
      syncRoutes()
      return current
    },
    stop: async () => {
      unmountEmbedded()
      const old = runtime
      runtime = null
      return old?.dispose()
    },
    runtime: () => runtime,
  }

  const controller = createExternalController({
    statePath, embedded,
    onModeChange: async next => {
      // 离开内嵌模式就把它的运行时交还出去；回内嵌模式时 syncRoutes 会重建。
      let disposalError = null
      if (next === 'external') {
        unmountEmbedded()
        const old = runtime
        runtime = null
        try { await old?.dispose() } catch (error) { disposalError = error }
      }
      syncRoutes()
      if (disposalError !== null) throw disposalError
```

</details>

**依据 4 · 源码核查**：[adapters/dsh/external-controller.js:346-359](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/external-controller.js#L346-L359)

外部投递另有发件箱、调度和关闭刷盘。

<details>
<summary>查看原文（14行）</summary>

```text
    retryRetirement: () => commit.retryRetirement(),
    enqueue(event) {
      if (mode !== 'external') return { ok: false, reason: 'embedded' }
      if (session.disposed) return { ok: false, reason: SESSION_BOUNDARY.DISPOSED }
      const result = outbox.add(event)
      delivery.schedule(0)
      return result
    },
    close() {
      closed = true
      delivery.close()
      if (expiryTimer !== null) clearTimeout(expiryTimer)
      outbox.flush()
      session.dispose()
```

</details>

**依据 5 · 源码核查**：[adapters/dsh/index.js:6-17](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/index.js#L6-L17)

owner 模式要求显式非空路径。

<details>
<summary>查看原文（12行）</summary>

```text
export const name = 'dsh-piggy'
export const inject = []

export function apply(ctx, config = {}) {
  if (Object.hasOwn(config, 'ownerDocumentPath')) {
    if (typeof config.ownerDocumentPath !== 'string' || config.ownerDocumentPath.trim() === '') {
      throw new TypeError('ownerDocumentPath opt-in must be a non-empty explicit path')
    }
    return applyOwnerDocumentOptIn(ctx, config)
  }
  return applyDefaultMode(ctx, config)
}
```

</details>

**依据 6 · 源码核查**：[runtime/cloud-save-settings.js:7-14](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/runtime/cloud-save-settings.js#L7-L14)

独立云存档配置默认关闭。

```text
export const CLOUD_SETTINGS_VERSION = 1
export const DEFAULT_CLOUD_SETTINGS = Object.freeze({
  version: CLOUD_SETTINGS_VERSION,
  enabled: false,
  provider: 'github',
  remote: '',
  branch: 'main',
})
```

#### 缺口

- 没有多进程模式切换及暂时断线现场
  **影响**：无法量化丢事件和退出变更后恢复的频率
  **进一步探讨**：在两个隔离存档分别验证 503、外部断开、切回内嵌和读回收据

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 谁适合在可退出条件下试用？

**研究主题**：效果与总成本、采用判断

#### 完整回答

希望宿主内体验宠物的 DSH Web 用户，可先在独立 profile 用默认内嵌模式试一轮消息或工具活动，再键入状态命令和浏览器面板核对同一个本地存档。保持云配置关闭，已有桌面存档不混用。首次需要确认所选包版本和 profile，Web 与命令各用一次；持续成本是浮层注意力、本地写入和浏览器资源，是否值得由使用者判断。多模式迁移有明确备份及回退负担，不应作为首次验收。出现重复浮层、重复加分、写入不确定或两个存档不一致时，先停用插件，保留副本与收据，再用独立宠物或无挂件的宿主。没有安装、性能或现金成本的实测材料。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:33-55](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/README.md#L33-L55)

作者描述两种形态、独立默认存档及安装版本边界。

<details>
<summary>查看原文（23行）</summary>

````text
## 两种形态

| | DSH 插件 | 桌面版 |
|---|---|---|
| 运行位置 | DeepSeek Harness 页面内 | 独立 Electron 应用 |
| 安装 | `dsh plugin add` | 下载安装包或便携版 |
| 小猪 | 单猪 | 单猪，最多 4 个窗口 |
| 存档 | DSH 自己的存档 | 本地 userData，可导入 DSH 存档 |
| 适合 | 边工作边养 | 常驻桌面、多猪、托盘 |

两边的猪默认各自独立；需要合并时走导出/预览/备份后的完整档迁移，不会静默覆盖。

## 快速开始

### DSH 插件

```sh
dsh plugin --profile web add dsh-piggy
```

安装后重启 DSH 并刷新页面。也可以安装别名包 [`dsh-plugin-piggy`](https://www.npmjs.com/package/dsh-plugin-piggy)，同一个 profile 只需装其中一个。

> 不带版本号安装 npm `latest`。想固定版本请显式指定，例如 `dsh-piggy@0.37.2`；npm 标签和 GitHub Release 可能不同步，以发布页为准。
````

</details>

**依据 2 · 源码核查**：[runtime/cloud-save-settings.js:7-14](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/runtime/cloud-save-settings.js#L7-L14)

固定默认无云推送。

```text
export const CLOUD_SETTINGS_VERSION = 1
export const DEFAULT_CLOUD_SETTINGS = Object.freeze({
  version: CLOUD_SETTINGS_VERSION,
  enabled: false,
  provider: 'github',
  remote: '',
  branch: 'main',
})
```

**依据 3 · 源码核查**：[adapters/dsh/default-mode.js:210-228](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/default-mode.js#L210-L228)

初始化报错独立处理，卸载释放资源和本地运行时。

<details>
<summary>查看原文（19行）</summary>

```text

  controller.init().then(() => {
    if (closed) return
    // 模式没变时 onModeChange 不会触发，这里补一次；幂等，不会重复注册。
    syncRoutes()
  }).catch(error => {
    console.warn(`[dsh-piggy] external mode init failed: ${error instanceof Error ? error.message : String(error)}`)
  })

  ctx.effect(() => async () => {
    closed = true
    observer.dispose()
    controller.close()
    unmountEmbedded()
    unmountPanel()
    unmountManagement()
    const old = runtime
    runtime = null
    await old?.dispose()
```

</details>

**依据 4 · 源码核查**：[runtime/work-ledger.js:91-117](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/runtime/work-ledger.js#L91-L117)

按收据区分重复、忽略和实际落地。

<details>
<summary>查看原文（27行）</summary>

```text
  function receive(store, event) {
    const nowMs = now()
    validateWorkEvent(event, nowMs)
    finish(store)
    const existing = receipts.get(workEventKey(event))
    if (existing) {
      if (existing.at !== event.at || existing.type !== event.type) throw workError('work event id conflict', 409)
      return { ok: true, status: 'duplicate', disposition: existing.disposition }
    }
    const kept = new Map([...receipts].filter(([, receipt]) => receipt.at >= nowMs - WORK_EVENT_WINDOW_MS))
    if (kept.size !== receipts.size) {
      writeWorkJson(receiptPath, { version: 1, receipts: [...kept.values()] })
      receipts = kept
    }
    if (receipts.size >= RECEIPT_LIMIT) throw workError('work receipt capacity reached', 429)
    // 保存完整内存基线，让 WAL 的 beforeState 与当前 Store 一致。
    store.flush(true)
    syncDirectory(dirname(statePath))
    const beforeState = savedState(statePath)
    const nextState = structuredClone(store.state)
    const disposition = nextState === null || nextState.dead ? 'ignored' : 'applied'
    if (nextState !== null) { feed(nextState, event.type, nowMs); settleAchievements(nextState, nowMs) }
    const receipt = { ...event, disposition }
    const wal = { version: 1, statePath: resolve(statePath), beforeState, nextState, receipt }
    writeWorkJson(walPath, wal, () => { pending = wal })
    finish(store)
    return { ok: true, status: 'applied', disposition }
```

</details>

#### 缺口

- 真实宿主界面资源占用、注意力和失败频次未知
  **影响**：不够支持普遍安装或长期启用结论
  **进一步探讨**：以不带插件的宿主和只启用内嵌模式对照多轮工作

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否用收据降低模式切换后的诊断负担？

**研究主题**：新假设与验证

#### 完整回答

可以试做给用户看的一条简短宿主事件处理回执，表达事件是否已本地提交、等待外部投递、被忽略或因卸载失去待发送内容。现有宿主队列是暂时内存状态，本地运行时另有独立收据，外部也另建发件箱。若把三者不含会话正文的状态连成可解释记录，可能减少用户把界面变化停滞误判成丢存档。验证时在两个隔离模式注入相同的暂时拒绝和切换顺序，比较有无回执时重复操作次数、凭据或内容暴露和事件归属的核对耗时。若状态无法可靠映射、改善不足以弥补复杂度，或必须长期留存额外用户信息，则否定。

#### 证据与依据

**依据 1 · 源码核查**：[adapters/dsh/work-observer.js:22-34](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/work-observer.js#L22-L34)

临时队列已有独立的可识别状态，未实现跨重启合并。

<details>
<summary>查看原文（13行）</summary>

```text
  function drain() {
    if (disposed) return
    while (pending.length > 0) {
      try {
        accept(pending[0])
        pending.shift()
        attempts = 0
      } catch (error) {
        if (error?.status === 503) { attempts += 1; schedule(); return }
        pending.shift()
        attempts = 0
        warn('[dsh-piggy] DSH work event failed; evidence preserved')
      }
```

</details>

**依据 2 · 源码核查**：[runtime/work-ledger.js:95-117](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/runtime/work-ledger.js#L95-L117)

本地收据足以区分重复和新处理。

<details>
<summary>查看原文（23行）</summary>

```text
    const existing = receipts.get(workEventKey(event))
    if (existing) {
      if (existing.at !== event.at || existing.type !== event.type) throw workError('work event id conflict', 409)
      return { ok: true, status: 'duplicate', disposition: existing.disposition }
    }
    const kept = new Map([...receipts].filter(([, receipt]) => receipt.at >= nowMs - WORK_EVENT_WINDOW_MS))
    if (kept.size !== receipts.size) {
      writeWorkJson(receiptPath, { version: 1, receipts: [...kept.values()] })
      receipts = kept
    }
    if (receipts.size >= RECEIPT_LIMIT) throw workError('work receipt capacity reached', 429)
    // 保存完整内存基线，让 WAL 的 beforeState 与当前 Store 一致。
    store.flush(true)
    syncDirectory(dirname(statePath))
    const beforeState = savedState(statePath)
    const nextState = structuredClone(store.state)
    const disposition = nextState === null || nextState.dead ? 'ignored' : 'applied'
    if (nextState !== null) { feed(nextState, event.type, nowMs); settleAchievements(nextState, nowMs) }
    const receipt = { ...event, disposition }
    const wal = { version: 1, statePath: resolve(statePath), beforeState, nextState, receipt }
    writeWorkJson(walPath, wal, () => { pending = wal })
    finish(store)
    return { ok: true, status: 'applied', disposition }
```

</details>

**依据 3 · 源码核查**：[adapters/dsh/external-controller.js:346-358](https://github.com/CLICGGER-TYPES/dsh-piggy/blob/cee4545a0206cb1eafd7ab364e43608967d460a1/adapters/dsh/external-controller.js#L346-L358)

外部工作投递的状态来自不同组件。

<details>
<summary>查看原文（13行）</summary>

```text
    retryRetirement: () => commit.retryRetirement(),
    enqueue(event) {
      if (mode !== 'external') return { ok: false, reason: 'embedded' }
      if (session.disposed) return { ok: false, reason: SESSION_BOUNDARY.DISPOSED }
      const result = outbox.add(event)
      delivery.schedule(0)
      return result
    },
    close() {
      closed = true
      delivery.close()
      if (expiryTimer !== null) clearTimeout(expiryTimer)
      outbox.flush()
```

</details>

#### 缺口

- 统一回执尚未实现或运行验证
  **影响**：不计入现版能力或评分
  **进一步探讨**：受控模拟两种模式和断开过程，逐条比对用户判读与真实存档

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
