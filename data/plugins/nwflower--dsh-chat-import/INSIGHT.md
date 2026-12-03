# DSH Chat Import

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6f55282](https://github.com/Nwflower/dsh-chat-import/tree/6f552826a1c424bd3ad4166de2dd2301c5469bf8)

<!-- BEGIN META -->
[![GitHub ★ 339](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=339&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nwflower/dsh-chat-import) [![npm 30d 21,683](https://img.shields.io/static/v1?label=npm+30d&message=21%2C683&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chat-import) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chat-import)
<!-- END META -->

> **功能**：将其他 Agent 的聊天历史导入 DeepSeek Harness，以便在原生会话界面查看并继续对话。

> **亮点**：[Q01](#research-q01) 的宿主会话适配与 [Q02](#research-q02) 的保守旧日志修复，使外部转录可作为可读、可能续用的宿主记录，并在旧工件不可核实时尝试保留副本。

> **主要限制**：[Q02](#research-q02) 的读回和基线守卫无法承诺跨步骤事务，显式覆盖可跳过旧形状检查，[Q03](#research-q03) 的占位与丢弃意味着逐字保真仍需核对。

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
  - [Q01 · 旧转录如何由宿主面板或工具进入可续聊的会话？](#detail-section-11)
  - [Q02 · 重导遇到旧版日志形状和已有续聊时，如何决定原地修复或另建？](#detail-section-12)
  - [Q03 · 格式漂移和工具结果异常会怎样改变迁移保真？](#detail-section-13)
  - [Q04 · 如何试迁移，何时暂停重导并保存原记录？](#detail-section-14)
  - [Q05 · 写入前能否揭示这次迁移预计覆盖、另建还是跳过？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要从外部编码 Agent 迁往 DSH 的开发者，可以用原会话历史继续工作。

归档原转录保留原貌，人工摘要移交关键背景；结构化导入减少手工整理且增加宿主续聊入口，代价是解析和事件归一化可能丢失信息。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话导入 | 在宿主现有工作区继续使用历史 | 来源需可解析且可访问，保真须比对 |
| 导入日志验证 | 找出宿主读不回的记录 | 依赖宿主读事件接口 |
| 保守重导 | 修复存量事件形状 | 靠已知事件基线决定替换或另建 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 会话持久化、文件系统、工具服务 | 宿主装载必需 | 读取与写入会话 | 入口要求全部服务 |
| Web 服务 | 使用面板时必需 | 注册请求路由 | 无面板，宿主工具可独立注册 |
| 源文件或数据库的读取授权 | 导入必需 | 解析历史 | 报错或逐项跳过 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 预览 | 操作者保存备份并选择非敏感样本 | 能识别来源并审查条数 |
| 执行 | 宿主按归一事件与已知映射写入 | 检查返回的会话 ID、状态与部分失败 |
| 核对 | 操作者查看目标会话和导入映射 | 重要记录对得上再逐步加量 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 安装与存储量未知 | 备份、选样、核对 | 来源兼容依版本 |
| 持续 | 续聊会产生模型用量 | 核对格式变化及隐私范围 | 费用和频率未知 |
| 失败恢复 | 保留旧副本占用额外存储 | 核对两份 ID 与导入映射 | 跨步骤中断未复现 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 迁入后继续使用 | 宿主入口能生成会话事件并管理导入映射 | 指定宿主版本的展示及工具状态 |
| 修复旧镜像 | 按形状校验选择就地替换或另建 | 中断后所有路径回到一致状态 |
| 兼容新数据布局 | 代表来源的字段回退和逐库隔离 | 全格式、全附件与逐字保真 |

> **思考**：[Q02](#research-q02) 的读回和基线守卫无法承诺跨步骤事务，显式覆盖可跳过旧形状检查，[Q03](#research-q03) 的占位与丢弃意味着逐字保真仍需核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的宿主会话适配与 [Q02](#research-q02) 的保守旧日志修复，使外部转录可作为可读、可能续用的宿主记录，并在旧工件不可核实时尝试保留副本。

[Q02](#research-q02) 将旧形状修复并入保守重导守卫。[Q03](#research-q03) 的同轮工具结果配对保持宿主能读的结构，同时为合成占位留出审计边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的读回和基线守卫无法承诺跨步骤事务，显式覆盖可跳过旧形状检查，[Q03](#research-q03) 的占位与丢弃意味着逐字保真仍需核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 保留原转录并先做单份预览，入档后核对标题、关键消息与附件。源与目标不一致时暂停扩大范围，检查修复类型和旧 ID；保留有用户续聊的会话，避免对其显式覆盖。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码并形成使用条件；写前修复分类是未验证假设。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.md、README.md、README.zh-CN.md、cordis.patch.yml、lib/convert/cherrystudio.mjs、lib/convert/doubao.mjs、lib/convert/events.mjs、lib/file-import.mjs、lib/import-core.mjs、lib/import-state.mjs、lib/imports.mjs、lib/index.mjs、lib/panel.mjs、lib/purge.mjs、lib/sources/teleagent.mjs、lib/toolkit.mjs、lib/verify.mjs、package.json、src/client/discovery.js、src/client/file-import.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：逐题检查宿主装载、会话写入和若干核心格式；缺真实宿主、性能、跨来源完整语料和宿主版本对照。
- 下一步：下一步在隔离宿主以保存原件的非敏感三份转录复核预览、运行结果、重启后读回和旧记录保留。

**分析版本**

- **仓库**：[Nwflower/dsh-chat-import](https://github.com/Nwflower/dsh-chat-import)
- **版本号**：0.26.9（[固定提交 6f55282](https://github.com/Nwflower/dsh-chat-import/tree/6f552826a1c424bd3ad4166de2dd2301c5469bf8)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 设想提供只读的预期修复动作与目标状态，帮助迁入者提前发现可能新增副本的历史记录。

下一步在隔离宿主以保存原件的非敏感三份转录复核预览、运行结果、重启后读回和旧记录保留。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 4119 | — | — | 109451 |
| .mjs | source | 174 | 38496 | 28227 | 8192 | — |
| .js | source | 16 | 9364 | 7535 | 1661 | — |
| .mjs | test | 177 | 41459 | 35141 | 3471 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/Nwflower/dsh-chat-import/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：外部 Agent 的历史何时可在 DSH 内重读与续用，源格式适配和存量日志修复如何改变安全迁移条件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 旧转录如何由宿主面板或工具进入可续聊的会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

从另一个 Agent 迁到 DSH 的开发者可以先导入一段已有会话，随后在宿主界面查阅并以 DSH 的模型和工具续聊。手工保留 JSONL 或复制摘要都能保住文本，导入的实际增量是构造宿主识别的会话记录并提供工作区归组。源运行时、服务权限和工具执行环境仍由原工具与当前 DSH 分别管理。

补丁挂载包主入口。apply 要求宿主会话持久化、文件系统和工具服务，并另挂宿主导入服务。Web 服务晚到时才注册面板路由，headless 没有面板仍可保留工具入口，工具注入档位决定模型侧是否可见。写入端把导入决策落到宿主创建、尾部追加或分组路径，再更新导入 registry。导入屏幕能看见新记录，不能据此推断能恢复旧工具环境。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh-CN.md:5-7](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/README.zh-CN.md#L5-L7)

作者给出导入后在 DSH 继续对话的主用途。

```text
# DSH Chat Import

**基于 DeepSeek Harness 构建的会话导入插件：把其他 Agent 的聊天历史一键导入，接着在 DeepSeek Harness 里继续对话。**
```

**依据 2 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/cordis.patch.yml#L1-L3)

补丁把发布包挂入宿主。

```text
- insert:
    - id: import-claude
      name: dsh-chat-import
```

**依据 3 · 源码核查**：[lib/index.mjs:47-79](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/index.mjs#L47-L79)

硬依赖、工具注入、可选面板与宿主服务的真实入口。

<details>
<summary>查看原文（33行）</summary>

```text
const name = 'import-claude'
// 硬依赖只有这三项：webServer / skills / commands / settings 都是可选服务（headless / 无 Web
// 的 profile 不挂载），放进 inject 会让插件在 CI headless 冒烟与 CLI 会话里整体无法激活，
// 连导入工具都用不了。可选服务一律在 apply 内经 ctx.inject 按需注册。
const inject = ['sessionPersistence', 'fs', 'tools']

// config 是宿主解析后的条目配置：条目模型（DSH 0.1.7+）下 volatile 字段是带 .get() 的实时引用
//（宿主在设置写入时原地更新），registerImportPrefs 据此读初值——apply 期 fiber 还是 state 1，
// settings.describe() 会跳过本条目，只能从 config 读。
function apply(ctx, config) {
  // imports registry 目录：$DSH_HOME/dsh-chat-import（$DSH_HOME 缺省 ~/.dsh）
  const registryDir = resolveRegistryDir()
  // registerTools 先构建工具定义（makeImportChatTool 同时把 IMPORT_SPECS 落进
  // lib/toolkit.mjs，面板/命令依赖它），再默认全量注入并返回 reconcile——settings
  // 就绪 / injectTools 变化时由 registerImportPrefs 驱动按档位对账（'off' 不注入省
  // 上下文、'minimal' 仅注入 import_chat 入口、'full' 全量；GUI 面板任何档位都可转换）。
  const reconcileTools = registerTools(ctx, registryDir)
  // Public host service for third-party plugins. It delegates to the same specs
  // and state machine as import_chat.
  registerChatImportService(ctx)
  // 面板路由：webServer 是可选且晚挂载的 host 服务——web 组合的服务插件在本插件 apply 之后
  // 才发布它，apply 时 ctx.get('webServer') 为空。ctx.inject(['webServer'], …) 在服务可用时
  // 再注册路由（dsh 各包处理晚挂载依赖的标准姿势）：headless / CI 冒烟时回调永不执行，
  // 工具照常可用，apply 不因缺服务失败。
  ctx.inject(['webServer'], (webCtx) => {
    // 路由必须经 effect 登记：webServer.register 只**返回** disposer，不像 harness 注册表
    //（tools / commands / skills）那样自动附着到调用插件上。直接调用会在插件卸载后把这 11 条
    // 路由留在服务器上——而卸载是会发生的：inject 的服务（sessionPersistence / fs / tools）
    // 被重新提供时 Cordis 就卸载并重跑本回调（装了 dsh-hmr 时保存文件同理）。重跑时重复
    // (kind, path) 抛错、注册中断，面板从此由旧实例的已 dispose ctx 接管，每个请求都回
    // 「cannot get required service "fs" in inactive context」。与 import-prefs 里
    // settings.configure 的处置同一口径（见 lib/panel.mjs 的说明）。
    webCtx.effect(() => registerPanelRoutes(ctx, webCtx.webServer, registryDir))
```

</details>

**依据 4 · 源码核查**：[lib/import-core.mjs:350-386](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/import-core.mjs#L350-L386)

创建、追加与持久化形成宿主可读取记录。

<details>
<summary>查看原文（37行）</summary>

```text
    persisted.add(target.id)
    await stampStoredEvents(ctx, record, target.id, stored)
    return target.id
  }
  // 续写一段尾部（单会话 append 与多会话 appends 同口径）：图片按目标会话代次落地 →
  // 宿主 append → 结构校验。
  const appendTail = async (targetId, events) => {
    await materialize(events, targetId)
    await appendHostEvents(ctx, targetId, events)
    // 尾片不含会话头部（protected head / session/title），跨事件检查要跳过，否则每次
    // 增量续写都会误报 system-head-missing
    check(events, true)
  }

  if (decision.__action === 'create') {
    await writeOneSession({
      events: decision.__events,
      meta: decision.__meta,
      record: decision.__record,
      onGhost: (previous, current) => {
        decision.__meta = { ...decision.__meta, id: current }
        decision.sessionId = current
        if (decision.__itemRecord) decision.__itemRecord.dshId = current
        if (decision.__record && decision.__record.kind === 'single') decision.__record.dshId = current
        decision.staleGhost = { previous, current }
      },
    })
  } else if (decision.__action === 'replace') {
    await writeOneSession({
      events: decision.__events,
      meta: decision.__meta,
      record: decision.__record,
      replace: true,
      retryGhost: false,
    })
  } else if (decision.__action === 'append') {
    await appendTail(decision.__targetId, decision.__tailEvents)
```

</details>

**依据 5 · 源码核查**：[lib/import-core.mjs:418-432](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/import-core.mjs#L418-L432)

工作区忽略处理及 registry 写入发生在操作末尾。

<details>
<summary>查看原文（15行）</summary>

```text
    for (const a of decision.__appends) await appendTail(a.targetId, a.events)
  }
  // 被删工作区出现新会话：解除工作区忽略（旧会话的 'workspace-deleted' 墓碑保留，
  // 不会把已删除的源带回来）；失败只告警，不影响本次导入结果。
  if (Array.isArray(decision.__restoreWorkspaces)) {
    for (const cwd of decision.__restoreWorkspaces) {
      try {
        await forgetWorkspaceIgnore(registryDir, cwd)
      } catch (err) {
        console.warn('[dsh-chat-import] 恢复工作区忽略失败（' + cwd + '）：' + String((err && err.message) || err))
      }
    }
  }
  if (decision.__record) await rememberImport(registryDir, sourcePath, decision.__record)
  const pub = {}
```

</details>

#### 缺口

- 没有同版本宿主 UI 与续聊结果
  **影响**：无法确认特定宿主版本上的兼容和展示保真
  **进一步探讨**：在隔离 profile 以单份非敏感副本核对可读记录、归组和续聊

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重导遇到旧版日志形状和已有续聊时，如何决定原地修复或另建？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

旧的来源未变快速路径会让损坏镜像一再跳过。现在 registry 记录携带形状戳，未确认形状的历史记录在短路或续写前可接受校验。确认只有镜像且读回的事件数等于已存基线时，修复可沿用原 ID；已续聊、截短、缺基线或读不回时，采取另建副本策略，把旧 ID 关联保留下来。会话检查工具对读不到日志的情况报 stored-log-unreadable 和 ok=false，不给空日志判健康。

上述保护适用于通常的、未显式要求覆盖的旧形状修复。如果已有 __repair，它会优先于 replace 消费。单会话正常入口在显式 replace 时直接跳过短路径形状闸；没有修复标记而已有可续写记录时，args.replace 在基线比较和增长校验之前选择原 ID 重建，也先于 force 的另建分支。发现面板的共用提交函数可将 replace 布尔值发给 /api-import/import，宿主将它交给 importDiscoveryItem 并进入同一状态机。当前固定前端所核的列表刷新只增加扫描代数，普通单选和批量导入均不发起覆盖。应区分这个可见的刷新与源码旧注释所称“刷新已导入”或显式覆盖请求。

对同 ID 重建，宿主先材料化图片并规划挂接，再清理旧会话工件，最后 create。清理拒绝运行中的 Agent；已停会话则解绑存储、删除持久化工件并尝试移除索引。新 create 或后续步骤失败时，此路径没有显示恢复旧工件的补偿事务，原会话可能已被清理。因而默认流程的保守策略不能套用于显式覆盖。通常重导的守卫减少把用户后续对话覆盖掉的机会。它依据宿主读回和已知事件计数判断，无法证明任意外部修改都被识别。创建、追加以及最终 rememberImport 仍是多步写入，源码未给跨步骤原子提交的凭证。日志不可读时若已另建干净副本，操作者还要决定如何处理旧工件，不能把两个会话当成误重复立即删除。

#### 证据与依据

**依据 1 · 源码核查**：[lib/imports.mjs:465-491](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/imports.mjs#L465-L491)

正常落盘形状戳和旧记录处理。

<details>
<summary>查看原文（27行）</summary>

```text
  // 形状戳默认随全新落盘写入（STORED_SHAPE_VERSION 注释）；不写盘的分支经 extra 显式
  // 传 shape: known.shape（保留旧值）或 shape: undefined（legacy 回填：日志未经校验）。
  const itemRecord = (dshId, t, ev, format, extra = {}) => ({
    dshId,
    turns: t,
    events: ev,
    shape: STORED_SHAPE_VERSION,
    ...(format ? { format } : {}),
    ...extra,
  })

  // 记录指向的会话已不存在（被删 / DSH_HOME 迁移 / 日志被手工清理）或被归档（隐藏但仍占
  // id）→ 视作无记录重导：不能按 already-imported 跳过，走下方「无记录」分支重建（归档会话
  // 保留，建后缀新副本）。单会话源的记录在 loadKnownRecord（lib/import-state.mjs）已按同一
  // 口径过滤；多会话源的子会话记录由 decideMulti 原样传入，在这里过滤。日志缺失时在条目里
  // 点名 staleRegistry（失败要大声：避免「registry 说有、宿主里没有」被静默重建）；输出
  // schema 见 lib/tools/schema.mjs。
  if (known && (!persisted.has(known.dshId) || archived.has(known.dshId))) {
    if (!persisted.has(known.dshId) && typeof known.dshId === 'string') {
      base.staleRegistry = { previous: known.dshId, reason: 'session-log-missing' }
    }
    known = null
  }

  // 存量旧形状修复（D26）：短路径闸（lib/import-state.mjs 的 singleShortPathChecked）
  // 或下方增长分支的一次性校验判定日志损坏后，在 known 上挂 __repair 标记，这里消费。
  // 修复动作沿用 D13 的保守守卫：纯镜像（实测长度 == 基线）才同 id 原地 replace；
```

</details>

**依据 2 · 源码核查**：[lib/imports.mjs:491-542](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/imports.mjs#L491-L542)

旧修复标记先于一般覆盖；无标记时显式覆盖进入同 ID 重建。

<details>
<summary>查看原文（52行）</summary>

```text
  // 修复动作沿用 D13 的保守守卫：纯镜像（实测长度 == 基线）才同 id 原地 replace；
  // 已被续聊 / 被截短 / 无基线 / 读不回（当前宿主上损坏日志本身就过不了读取校验）
  // 一律另铸副本，旧会话收进 copies，绝不销毁无法检查的日志。
  const repairDecision = (mode) => {
    const previous = known.dshId
    if (mode === 'replace') {
      return {
        ...base,
        sessionId: previous,
        status: 'replaced',
        repaired: 'legacy-shape',
        __action: 'replace',
        __meta: { ...meta, id: previous },
        __events: events,
        __itemRecord: itemRecord(previous, turns.length, events.length, importFormat, { copies: known.copies }),
      }
    }
    const newId = persisted.has(meta.id) ? mintForceSessionId(persisted, meta.id) : meta.id
    return {
      ...base,
      sessionId: newId,
      status: 'imported',
      repaired: 'legacy-shape',
      __action: 'create',
      __meta: { ...meta, id: newId },
      __events: events,
      __itemRecord: itemRecord(newId, turns.length, events.length, importFormat, { copies: supersededEntry(known) }),
      reimported: { previous, current: newId, reason: 'legacy-shape' },
    }
  }
  if (known && known.__repair && typeof known.dshId === 'string'
    && persisted.has(known.dshId) && !archived.has(known.dshId)) {
    return repairDecision(known.__repair)
  }

  // 已知记录且为可续写形态（有 dshId + turns）时走增量状态机；缺 turns 的
  // legacy/残缺记录（unwrapRecord 解出的旧 string 记录只有 dshId）被挡在此守卫外，
  // 落进下方「无记录」分支做 legacy 回填。
  if (known && typeof known.dshId === 'string' && typeof known.turns === 'number') {
    const targetId = known.dshId
    // replace：同 id 删工件后全量重导（面板「刷新已导入」）；不新建副本。
    if (args.replace === true) {
      return {
        ...base,
        sessionId: targetId,
        status: 'replaced',
        __action: 'replace',
        __meta: { ...meta, id: targetId },
        __events: events,
        __itemRecord: itemRecord(targetId, turns.length, events.length, importFormat, { copies: known.copies }),
      }
    }
```

</details>

**依据 3 · 源码核查**：[lib/import-state.mjs:54-64](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/import-state.mjs#L54-L64)

replace 显式绕过来源未变的短路径。

<details>
<summary>查看原文（11行）</summary>

```text
/**
 * 单会话源的「源未变」短路径（不读源）。force / replace / 显式 sessionId 变更必须重读
 * 重转，不在此跳过。参数指纹或预算变了而源未重导 → 跳过并点名（argsChanged /
 * budgetChanged；要按新参数导入用 force）。返回单文件结果或 null（短路径不成立）。
 */
export function singleShortPath(known, args, fingerprint, stat) {
  if (!known || args.force === true || args.replace === true || isSessionIdChange(args, known.dshId)) return null
  if (typeof known.args === 'string' && fingerprint !== known.args) return alreadyImported(known, { argsChanged: true })
  if (budgetChanged(known, args)) return alreadyImported(known, { budgetChanged: true })
  if (stat && stat.version === known.version && stat.size === known.sizeBytes) return alreadyImported(known)
  return null
```

</details>

**依据 4 · 源码核查**：[lib/import-state.mjs:86-108](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/import-state.mjs#L86-L108)

只有短路径成立且缺形状戳才会补验并挂处理标记。

<details>
<summary>查看原文（23行）</summary>

```text
export async function singleShortPathChecked(ctx, known, args, fingerprint, stat, { registryDir, sourcePath } = {}) {
  const skip = singleShortPath(known, args, fingerprint, stat)
  if (!skip || !known || known.shape === STORED_SHAPE_VERSION) return skip
  const { verdict, events } = await legacyShapeVerdict(ctx, known.dshId)
  if (verdict === 'no-read-face') return skip
  if (verdict === 'healthy') {
    known.shape = STORED_SHAPE_VERSION
    if (registryDir && sourcePath) {
      await updateImport(registryDir, sourcePath, (raw) => {
        const record = unwrapRecord(raw)
        return record ? { ...record, shape: STORED_SHAPE_VERSION } : undefined
      })
    }
    return skip
  }
  // corrupt / unreadable：放行重导。unreadable 无法量长度，一律按保守副本处理；
  // corrupt 且实测长度等于基线 = 纯镜像（用户没续聊过），同 id 原地重建。
  known.__repair = 'copy'
  if (verdict === 'corrupt') {
    const baseline = typeof known.storedEvents === 'number' ? known.storedEvents : null
    if (events !== null && baseline !== null && events.length === baseline) known.__repair = 'replace'
  }
  return null
```

</details>

**依据 5 · 源码核查**：[src/client/discovery.js:629-640](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/src/client/discovery.js#L629-L640)

共用导入请求将 replace 传给面板宿主 API，默认 false。

<details>
<summary>查看原文（12行）</summary>

```text
      // 执行导入（单选/多选共用）：POST /api-import/import → 摘要 → 刷新列表状态
      const doImport = async (items, { replace = false, force = false, archiveSources = false, workspace = null } = {}) => {
        if (!items || items.length === 0 || importing) return;
        setImporting(true);
        setResult(null);
        try {
          const r = await postJson("/api-import/import", {
            items, replace: replace === true, force: force === true, archiveSources: archiveSources === true,
            // dropped onto a sidebar workspace: always a DSH session, attached to that workspace
            target: workspace && !String(target).startsWith("dsh") ? "dsh" : target,
            ...(workspace ? { workspaceId: workspace.id } : {}),
          });
```

</details>

**依据 6 · 源码核查**：[src/client/discovery.js:853-858](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/src/client/discovery.js#L853-L858)

当前面板列表刷新触发重新扫描。

```text
            hasItems: items.length > 0,
            onToggleAll: toggleAll,
            onClearSelection: () => setSelected(new Map()),
            onRefresh: () => setEpoch((n) => n + 1),
            workspaceFilter, workspaceOptions,
            onWorkspaceFilter: (v) => { setWorkspaceFilter(v); setPage(0); },
```

**依据 7 · 源码核查**：[src/client/discovery.js:902-910](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/src/client/discovery.js#L902-L910)

批量普通导入调用未携带覆盖。

```text
              onClick: () => doImport([...selected.values()].map(toItem), { archiveSources: true }),
            }, importing ? t("importing") : (narrow
              ? t("import.selectedArchive.short", { n: selected.size })
              : t("import.selectedArchive", { n: selected.size }))),
            h("button", {
              style: { ...style.primaryBtn, opacity: selected.size === 0 || importing ? 0.55 : 1 },
              disabled: selected.size === 0 || importing,
              onClick: () => doImport([...selected.values()].map(toItem)),
            }, importing ? t("importing") : t("import.selected", { n: selected.size }))));
```

**依据 8 · 源码核查**：[lib/panel.mjs:432-441](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/panel.mjs#L432-L441)

宿主读取覆盖开关。

<details>
<summary>查看原文（10行）</summary>

```text
    }
    const importOptions = {
      force: body.force === true,
      replace: body.replace === true,
      budget: budgetInfo.budget,
      budgetSource: budgetInfo.source,
      ...(budgetInfo.clampedFrom !== undefined ? { budgetClampedFrom: budgetInfo.clampedFrom } : {}),
      // a dropped copy ends "now" so it appears at the top of that workspace, not at the bottom
      ...(dropWorkspace ? { workspaceMode: 'dedicated', workspaceDir: dropWorkspace.path, restamp: 'end' } : {}),
    }
```

</details>

**依据 9 · 源码核查**：[lib/panel.mjs:461-468](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/panel.mjs#L461-L468)

宿主交给同一发现导入管线。

```text
          }
          const runImport = () => importDiscoveryItem(ctx, group.format, group.sourcePath, group.sessionIds, importOptions)
          // dsh3 / dsh4：header.version 与事件形状都按显式代次产出（宿主 create(header) 认
          // header.version）；dsh 跟宿主当前版本。
          const out = dshVersion === undefined ? await runImport() : await withHostFormatVersion(ctx, dshVersion, runImport)
          results.push({ sourcePath: group.sourcePath, format: group.format, ...summarizeImport(out) })
        } catch (err) {
          results.push({ sourcePath: group.sourcePath, format: group.format, status: 'failed', error: errorText(err) })
```

**依据 10 · 源码核查**：[lib/toolkit.mjs:261-272](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/toolkit.mjs#L261-L272)

宿主发现导入向格式执行器传递覆盖参数。

<details>
<summary>查看原文（12行）</summary>

```text
export async function importDiscoveryItem(ctx, format, sourcePath, sessionIds, { force, replace, budget, budgetSource, storeImages, workspaceMode, workspaceDir, restamp } = {}) {
  const spec = IMPORT_SPECS.get(format)
  if (!spec) throw new Error('未知格式: ' + format)
  const args = { path: sourcePath, force: force === true, replace: replace === true, budget, budgetSource, importSystemPrompt: readImportPrefs(ctx).importSystemPrompt === true }
  if (storeImages !== undefined) args.storeImages = storeImages
  // drop onto a sidebar workspace: dedicated mode pinned to that workspace's path
  if (workspaceMode) args.workspaceMode = workspaceMode
  if (workspaceDir) args.workspaceDir = workspaceDir
  if (restamp === true || restamp === 'end') args.restamp = restamp
  if (spec.multiSession && Array.isArray(sessionIds) && sessionIds.length > 0) args.sessionIds = [...new Set(sessionIds)]
  return runImportSpec(ctx, spec, args)
}
```

</details>

**依据 11 · 源码核查**：[lib/import-core.mjs:327-334](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/import-core.mjs#L327-L334)

同 ID 重建先清旧工件再尝试新建。

```text
  const writeOneSession = async ({ events, meta, record, replace = false, retryGhost = true, onGhost }) => {
    await materialize(events)
    const prepared = await prepareGrouping(meta)
    let target = prepared.meta
    if (replace) await clearSessionArtifactsForReplace(ctx, target.id)
    try {
      await createSession(ctx, target, events)
    } catch (err) {
```

**依据 12 · 源码核查**：[lib/purge.mjs:211-231](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/purge.mjs#L211-L231)

拒绝正在运行会话；否则解绑并清理旧存储及索引。

<details>
<summary>查看原文（21行）</summary>

```text
/** 覆盖刷新前清理会话工件（保留 registry 与工作区挂接）。 */
export async function clearSessionArtifactsForReplace(ctx, sessionId) {
  if (!SESSION_ID_RE.test(sessionId)) throw new Error('非法 sessionId：' + sessionId)
  const agents = ctx.get('agents')
  const agent = agents && typeof agents.get === 'function' ? agents.get(sessionId) : undefined
  if (agent !== undefined && agent.status === 'running') {
    throw new Error('会话正在运行，请先停止再刷新：' + sessionId)
  }
  if (agent !== undefined) {
    const stopped = await disposeAgentFiber(agent)
    if (!stopped) throw new Error('无法停止附着 agent：' + sessionId)
  }
  const sessions = ctx.get('sessions')
  detachLiveStore(sessions, sessionId)
  const sp = ctx.get('sessionPersistence')
  let files = await removeArtifactsByLocate(sp, sessionId)
  if (files === 0) files = await removeArtifactsByScan(sessionId)
  if (sp && typeof sp.remove === 'function') {
    try { await sp.remove(sessionId) } catch { /* 测试 mock / 可选宿主面：移除内存索引 */ }
  }
  return { sessionId, files }
```

</details>

**依据 13 · 源码核查**：[lib/verify.mjs:70-91](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/verify.mjs#L70-L91)

宿主拒读是明确失败并带修复提示。

<details>
<summary>查看原文（22行）</summary>

```text
export async function verifySession(ctx, args) {
  const sp = ctx.get('sessionPersistence')
  if (!sp || typeof sp.list !== 'function' || !canReadSessionEvents(sp)) {
    throw new Error('sessionPersistence 不可用（需要 list + 读事件面）')
  }
  const headers = await listPersistedHeaders(ctx)
  const header = headers.find((h) => h.id === args.sessionId)
  if (!header) throw new Error('会话不存在: ' + args.sessionId)
  const events = await readSessionEvents(ctx, args.sessionId, 0)
  if (events === null) {
    // 读不回 ≠ 健康：宿主读取路径对损坏日志 fail-closed（旧形状 / 持久化损坏），
    // 静默按空日志报 ok:true 会让诊断面失明。大声报出并给修复路径（失败要大声）。
    return {
      mode: 'single',
      sessionId: args.sessionId,
      ok: false,
      eventCount: 0,
      turns: 0,
      problems: [{ kind: 'stored-log-unreadable', seq: null, message: '会话日志读不回（宿主读取校验拒载或持久化损坏），无法校验事件结构' }],
      repairHints: [{ kind: 'stored-log-unreadable', hint: REPAIR_HINTS['stored-log-unreadable'] }],
      ...(header.title ? { title: header.title } : {}),
    }
```

</details>

**依据 14 · 源码核查**：[lib/import-core.mjs:418-432](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/import-core.mjs#L418-L432)

独立 registry 操作位于写入后。

<details>
<summary>查看原文（15行）</summary>

```text
    for (const a of decision.__appends) await appendTail(a.targetId, a.events)
  }
  // 被删工作区出现新会话：解除工作区忽略（旧会话的 'workspace-deleted' 墓碑保留，
  // 不会把已删除的源带回来）；失败只告警，不影响本次导入结果。
  if (Array.isArray(decision.__restoreWorkspaces)) {
    for (const cwd of decision.__restoreWorkspaces) {
      try {
        await forgetWorkspaceIgnore(registryDir, cwd)
      } catch (err) {
        console.warn('[dsh-chat-import] 恢复工作区忽略失败（' + cwd + '）：' + String((err && err.message) || err))
      }
    }
  }
  if (decision.__record) await rememberImport(registryDir, sourcePath, decision.__record)
  const pub = {}
```

</details>

#### 缺口

- 宿主写入与 registry 更新之间中断的真实恢复结果
  **影响**：影响能否安全重复执行同一次迁移
  **进一步探讨**：在副本配置中让写入中断一次，再比对原 ID、新 ID 和导入记账

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 格式漂移和工具结果异常会怎样改变迁移保真？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

修复针对具体读入边界。豆包的协议记录识别新增账户前缀并在会话号写成空串时从接收消息里回取首个非空会话号。TeleAgent 的多账户目录逐库读取，对某库的失败计数并继续；单库显式导入仍返回失败。Cherry Studio 先按流式调用键选正文最长的一份再交给 Claude 转换器，避免把同一回复的前缀当作不同消息；若来源里的短快照有独有内容，取最长策略也不是逐字归档。

工具结果合成会先按调用 ID 建映射，去掉孤立和重复结果，把真实结果归到声明调用的步骤；无结果时写空载荷以满足宿主结构，空载荷代表合成占位。新版变化还包括 Codex 外部工具信封扫描收敛和若干 Agent 来源的兼容，变更日志只能作为线索。此次针对三个来源和共享事件合成取样，未把所有转换器和附件回退当成无损认证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/convert/doubao.mjs:88-104](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/convert/doubao.mjs#L88-L104)

会话号从任务主字段降级到 receivedMessages。

<details>
<summary>查看原文（17行）</summary>

```text
 */
export function normalizeDoubaoTask(taskId, task, stats) {
  if (!task || typeof task !== 'object') return null
  const sync = task.requestQuery && task.requestQuery.syncTask
  const meta = sync && sync.client_meta
  // 豆包 2.37+ 把 client_meta.conversation_id 写成空串，会话 id 只在每条 received
  // 消息的 extra.conversation_id 上（同一 task 的全部消息归属同一会话，任取一条非空）。
  const conversationId =
    (meta && typeof meta.conversation_id === 'string' && meta.conversation_id) ||
    Object.values(task.receivedMessages ?? {})
      .map((r) => r && r.extra && r.extra.conversation_id)
      .find((id) => typeof id === 'string' && id) ||
    null
  if (!conversationId) return null
  const prompt = textOfBlocks(
    (Array.isArray(sync.messages) ? sync.messages : []).flatMap((m) => (m && Array.isArray(m.content_block) ? m.content_block : [])),
    stats,
```

</details>

**依据 2 · 源码核查**：[lib/sources/teleagent.mjs:98-126](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/sources/teleagent.mjs#L98-L126)

多库逐项隔离并记录失败。

<details>
<summary>查看原文（29行）</summary>

```text
// 多账户目录逐账户导入并汇总结果；单账户库损坏/读失败只记入 failed 并隔离跳过，不拖垮其余账户。
export async function importTeleagentDirectory(ctx, dirTarget, args, options = {}) {
  const resolved = await resolveTeleagentDirTargets(ctx, dirTarget)
  if (!resolved) {
    return importTeleagentFile(ctx, await resolveDbInDirectory(ctx, dirTarget, TELEAGENT_DB_NAME), args, options)
  }
  if (resolved.single) return importTeleagentFile(ctx, resolved.single, args, options)
  const persisted = options.persisted ?? await listPersistedIds(ctx)
  const results = []
  const tally = createBatchTally()
  let total = 0
  beginRegistryBatch(options.registryDir)
  try {
    for (const dbTarget of resolved.accounts) {
      const dbPath = dbTarget.displayPath || ctx.fs.processPath(dbTarget)
      try {
        const result = await importTeleagentFile(ctx, dbTarget, args, { ...options, persisted })
        total += typeof result.total === 'number' ? result.total : 0
        tallyBatch(tally, result)
        results.push(...(result.results || []))
      } catch (error) {
        tally.failed++
        results.push(failedItem(dbPath, error))
      }
    }
  } finally {
    await endRegistryBatch()
  }
  return batchSummary(tally, total, results)
```

</details>

**依据 3 · 源码核查**：[lib/convert/cherrystudio.mjs:41-70](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/convert/cherrystudio.mjs#L41-L70)

最长流式快照保留后复用 Claude 转换。

<details>
<summary>查看原文（30行）</summary>

```text
export function collapseCherryStudioSnapshots(raw) {
  const { recs } = parseJsonlLines(raw)
  const best = new Map() // key -> 该组最优记录在原数组的下标
  const weights = new Map() // key -> 最优记录的正文长度
  for (let i = 0; i < recs.length; i += 1) {
    const key = snapshotKey(recs[i])
    if (!key) continue
    const w = snapshotWeight(recs[i])
    if (!best.has(key) || w > weights.get(key)) {
      best.set(key, i)
      weights.set(key, w)
    }
  }
  const keep = new Set(best.values())
  const lines = []
  for (let i = 0; i < recs.length; i += 1) {
    const rec = recs[i]
    if (!rec || typeof rec !== 'object') continue
    const key = snapshotKey(rec)
    // 有键但非组内最优 = 流式前缀快照，丢弃；无键的记录（queue-operation /
    // attachment / last-prompt / mode 等）原样保留，Claude 转换器已按元数据忽略。
    if (key && !keep.has(i)) continue
    lines.push(JSON.stringify(rec))
  }
  return lines.join('\n') + (lines.length ? '\n' : '')
}

/** Cherry Studio 转录 → DSH 会话事件。 */
export function convertCherrystudioJsonl(raw, args = {}) {
  return convertClaudeJsonl(collapseCherryStudioSnapshots(raw), args)
```

</details>

**依据 4 · 源码核查**：[lib/convert/events.mjs:162-184](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/convert/events.mjs#L162-L184)

用调用 ID 配对并明确统计孤立或重复结果。

<details>
<summary>查看原文（23行）</summary>

```text
  // 结果也会出现，所以先按 callId 全程归位，再合成：
  //   - 真实结果统一发射在**调用的 step**（紧随其 tool/call）；跨 step/跨轮到达的
  //     异步结果提前到调用旁——调用所在 step 从此必然闭合，wire 顺序合法，配对语义
  //     不变（callId 关联保持，sourceEventSeqs 指向其 tool/call）；
  //   - 无广告调用的孤儿结果、同一调用的第 2+ 条结果：丢弃并计数（失败大声），
  //     计数经 attachConversionDetails / batchItem 上报，与 interchange 管线的
  //     orphan-tool-result 丢弃策略同口径。
  const callById = new Map()
  const resultByCallId = new Map()
  let duplicateToolResults = 0
  for (const t of turns) {
    for (const s of t.steps) {
      for (const tc of s.toolCalls) if (!callById.has(tc.id)) callById.set(tc.id, tc)
      for (const tr of s.toolResults) {
        if (resultByCallId.has(tr.toolCallId)) { duplicateToolResults++; continue }
        resultByCallId.set(tr.toolCallId, tr)
      }
    }
  }
  let orphanToolResults = 0
  for (const callId of [...resultByCallId.keys()]) {
    if (!callById.has(callId)) { orphanToolResults++; resultByCallId.delete(callId) }
  }
```

</details>

**依据 5 · 源码核查**：[lib/convert/events.mjs:308-324](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/convert/events.mjs#L308-L324)

无原结果时保住宿主事件形状。

<details>
<summary>查看原文（17行）</summary>

```text
        const callSeqs = []
        for (const tc of step.toolCalls) {
          const ev = push('tool/call', {
            turn,
            step: stepNum,
            callId: tc.id,
            name: tc.name,
            arguments: tc.arguments,
          })
          callSeqs.push(ev.seq)
        }
        // 配对不变量：每个 tool/call 在其广告的同一 step 内闭合——真实结果（预扫描
        // 已按调用归位）优先，全程无结果的调用（Cursor 无 tool_result、Claude/Codex/
        // Reasonix/Gemini 中断）补发空 result；content 用空数组：不虚构文本，wire
        // 适配器会把空内容归一为 "(no output)"（dsh-llm-deepseek / dsh-llm-pi-ai 的
        // serialize 均 `|| "(no output)"`）。不闭合则 resume 时模型 API 拒绝
        // （assistant 带 tool_calls 但缺 tool 消息），V4 迁移也在 step/end 拒载。
```

</details>

**依据 6 · 作者声明**：[CHANGELOG.md:9-15](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/CHANGELOG.md#L9-L15)

作者描述本版本适配及失败隔离。

```text
<h3 id="cn-0.26.9">问题修复</h3>

- **豆包 2.35 / 2.37+ 协议主键与会话 ID 字段漂移适配（`format: "doubao"`）**：新版豆包桌面端给协议存储主键加上了账户前缀 `im-sdk:user:<uid>:default-chat-im-protocol-store`，并在 2.37+ 将 `client_meta.conversation_id` 写为空串（真实会话 ID 位于 `receivedMessages` 各条消息的 `extra.conversation_id`），此前导致新版豆包库提取出 0 条会话。现在协议记录同时匹配旧版裸键与整键锚定的账户前缀形态（`uid` 段不含冒号，不误收共享后缀的无关键），`client_meta.conversation_id` 为空时自动回退取首条非空的 `extra.conversation_id`。
- **豆包 IndexedDB V8 反序列化补齐对象引用表槽位**：`deserializeV8` 解析 `RegExp`、包装 `String` 与 `BigInt` 对象后此前未登记进对象引用表，会导致后续所有 `kObjectReference` 索引整体错位、取到错误对象或 `undefined`；现为三类对象补占槽位，同时为 `logRecords` 的 `stats.goodFrames` 补充空值保护。
- **TeleAgent 多账户目录导入、单账户故障隔离与环境变量自动发现（`format: "teleagent"`）**：`import_chat` 与 `dryRun` 预览的目录模式现在同时支持单账户目录、`users/` 多账户目录与 `TeleAgent/` 数据根，逐账户枚举 `<account>/teleagent.db` 导入并汇总；多账户扫描或导入中某个账户的库损坏时只隔离跳过该账户（发现层记入带账户路径的警告、导入层记入 `failed`），不再拖垮其余正常账户（显式指向单账户或单库仍大声报错）。发现层与导入层现共用同一套路径解析（`TELEAGENT_HOME` > `XDG_DATA_HOME/TeleAgent` > `~/.local/share/TeleAgent`，仅认绝对路径），设置环境变量后不传 `path` 的默认自动发现即可生效。
- **opencode V2 读取器兼容 `session_v2` 缺 `model` 列（TeleAgent V2 形态）**：`readOpencodeV2` 此前写死 `SELECT ... model FROM session_v2`，遇到无 `model` 列的 V2 库直接失败；现按表列探测降级查询，会话级模型回退 `undefined`，消息级继续从 `data.modelID` 读取。
- **Codex 外部导入信封扫描收敛为线性时间**：`splitExternalAgentEnvelopes` 遇到大量未闭合的外部工具调用 / 结果信封时此前逐条向后扫描至文件尾（最坏复杂度 O(n²)）；现按标记类别记录「剩余文本已无闭合标记」，每类最多扫一次全文，保留正文内容与 `malformed` 计数口径不变。
```

#### 缺口

- 各来源变体真实数据中的丢失、顺序变化及附件恢复比例
  **影响**：决定是否可转交重要历史
  **进一步探讨**：抽样比对文件副本的文本、工具时序和附件索引

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何试迁移，何时暂停重导并保存原记录？

**研究主题**：采用判断、效果与总成本、缺陷与关键质疑

#### 完整回答

适合已明确迁往 DSH 且有关键旧历史需要继续查阅的开发者，从单个非敏感转录开始。先保存原始版本，再用预览核对识别格式和条数。已发现会话面板调用 /api-import/preview，经扫描行查找来源和样本，再走该格式 spec 的 dryRun。文件面板另向 /api-import/file 发 preview:true，路由直接返回预览，在导入和覆盖参数生效之前就已退出。便携包在普通文件预览只显示包类型和说明，消息内容走独立还原路径，不能用这一界面验证其还原明细。TeleAgent 库目录有专门 dryRun，逐库读出并隔离错误。真正点击导入后比对会话正文、关键工具结果、附件和工作区绑定，并检查旧记录是否被保留。有外部资料或敏感系统提示词的历史应先核对用户自己的数据使用权限和 DSH 上下文设置。批次中部分成功时先核对失败文件及导入映射，避免按预期总数误认全成功。遇到读回失败或已在 DSH 中继续过的会话，保留两端备份，先用常规重导并核对实际状态；不要用覆盖请求修复可能含独有续聊的会话。可见的发现列表刷新只重扫；若其他入口明确要求覆盖，应把它视为清理旧工件后重建，待可用备份确认再独立决定。

现金成本主要可能来自在宿主继续调用模型和保存会话附件，具体资费、容量及时间未知。首次需要备份、核对预览和目的地；持续成本是跟进来源格式漂移及敏感信息；恢复需要读回宿主日志及核对 registry。源码给出了受控试用路径，无法将迁移量大、跨版本或需要精确保真的任务直接判为低成本。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/file-import.js:197-207](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/src/client/file-import.js#L197-L207)

实际文件预览请求使用 preview:true。

<details>
<summary>查看原文（11行）</summary>

```text
        setError(null);
        setResult(null);
        setPreview(null);
        setShowFailures(false);
        let data = null;
        try {
          const r = await postJson("/api-import/file", { ...source, preview: true });
          data = r.data;
          if (r.ok) {
            setPreview({ source, kind: data.kind, data, sourceKind: source.uploadId ? "upload" : "path" });
            if (data.kind === "batch") {
```

</details>

**依据 2 · 源码核查**：[lib/panel.mjs:529-548](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/panel.mjs#L529-L548)

文件预览在执行路径和覆盖参数之前返回。

<details>
<summary>查看原文（20行）</summary>

```text
      path: filePath,
      format: body.format,
      budget: budgetInfo.budget,
      budgetSource: budgetInfo.source,
      importSystemPrompt: readImportPrefs(ctx).importSystemPrompt === true,
      // 目录是否下钻：面板先按「仅当前目录」预览，弹窗确认后才用 recursive:true 重扫
      //（省略 = 该格式的既有默认：目录导入递归、单文件无意义）
      recursive: body.recursive === true ? true : body.recursive === false ? false : undefined,
    }
    if (body.preview === true || body.dryRun === true) return byOk(await previewFileTarget(ctx, common))
    const target = typeof body.target === 'string' && body.target ? body.target : 'dsh'
    const importOptions = {
      ...common,
      registryDir,
      force: body.force === true,
      replace: body.replace === true,
      workspaceMode: body.workspaceMode,
      workspaceDir: body.workspaceDir,
      cwdRemap: body.cwdRemap,
      storeImages: body.storeImages,
```

</details>

**依据 3 · 源码核查**：[lib/panel.mjs:627-636](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/panel.mjs#L627-L636)

发现会话预览从扫描结果调格式预览。

<details>
<summary>查看原文（10行）</summary>

```text
  // Session preview: POST /api-import/preview { source, sourcePath, sessionId? } → the import
  // dry-run (zero side effects) plus a readable message sample.
  ws.register(jsonRoute('/api-import/preview', async (req) => {
    const body = await readBody(req)
    const { found } = scannedRows([body])
    if (found.length === 0) return badRequest('Session is not in the current list; refresh and try again')
    const { entry } = found[0]
    const out = await previewDiscoveryItem(ctx, entry.format, entry.sourcePath, entry.sessionId, { sample: PREVIEW_SAMPLE_LIMIT })
    const item = out.mode === 'batch' && Array.isArray(out.results) ? out.results[0] : out
    if (!item || !item.sample) return [200, { ok: false, error: (item && (item.error || item.skipReason)) || 'Nothing to preview in this session' }]
```

</details>

**依据 4 · 源码核查**：[lib/toolkit.mjs:224-240](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/toolkit.mjs#L224-L240)

格式执行器按 preview 状态调用专门预览、避免导入。

<details>
<summary>查看原文（17行）</summary>

```text
export async function runImportSpec(ctx, spec, args, { preview = false } = {}) {
  const ops = opsOf(spec)
  const flag = preview ? { preview: true } : {}
  const target = await ctx.fs.resolve(args.path)
  const info = await ctx.fs.stat(target)
  if (info && info.type === 'directory') {
    if (ops.dirSingle && await ops.dirSingle(ctx, target)) {
      const single = preview ? await ops.previewSingle(ctx, target, args) : await ops.importSingle(ctx, target, args)
      return { mode: 'single', ...flag, ...single }
    }
    const batch = preview ? await ops.previewBatch(ctx, target, args) : await ops.importBatch(ctx, target, args)
    return { mode: 'batch', ...flag, ...batch }
  }
  const fileArgs = { ...args, ...(await ops.deriveArgs(target)) }
  const mode = await ops.batchFile(ctx, target) ? 'batch' : 'single'
  const out = preview ? await ops.previewSingle(ctx, target, fileArgs) : await ops.importSingle(ctx, target, fileArgs)
  return { mode, ...flag, ...out }
```

</details>

**依据 5 · 源码核查**：[lib/toolkit.mjs:278-284](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/toolkit.mjs#L278-L284)

发现预览把单一会话与样本收束到 dryRun。

```text
export async function previewDiscoveryItem(ctx, format, sourcePath, sessionId, { sample } = {}) {
  const spec = IMPORT_SPECS.get(format)
  if (!spec) throw new Error('未知格式: ' + format)
  const args = { path: sourcePath, preview: true, previewSample: sample, importSystemPrompt: false }
  if (spec.multiSession && typeof sessionId === 'string' && sessionId) args.sessionIds = [sessionId]
  return runImportSpec(ctx, spec, args, { preview: true })
}
```

**依据 6 · 源码核查**：[lib/file-import.mjs:133-159](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/file-import.mjs#L133-L159)

普通文件预览只解析，遇便携包只给识别说明。

<details>
<summary>查看原文（27行）</summary>

```text
async function previewOneTarget(ctx, target, base) {
  const p = target.displayPath || ctx.fs.processPath(target)
  let raw
  try {
    assertTextReadLimit(await ctx.fs.stat(target), p)
    raw = await readDshText(ctx, target)
  } catch (err) {
    return { path: p, status: 'failed', error: '读取失败：' + errorText(err) }
  }
  // 便携包：识别但不在普通导入里转换——面板把它标成「还原」，导入走 restore_bundle
  if (sniffInterchangeMarker(raw) === 'bundle') {
    return { path: p, bundle: true, note: 'interchange 便携包：导入即还原为可继续的 DSH 会话' }
  }
  let derived = {}
  try {
    derived = await deriveImportFileArgs(ctx, target)
  } catch (err) {
    return { path: p, status: 'failed', error: '派生参数失败：' + errorText(err) }
  }
  let out
  try {
    out = markTrimmedSource(convertLocalJsonl(raw, { ...base, ...derived, sourcePath: p }), base)
    out = applyCwdRemap(out, base)
  } catch (err) {
    return { path: p, status: 'failed', error: '解析失败：' + errorText(err) }
  }
  const entry = { path: p, ...previewEntry(out, base) }
```

</details>

**依据 7 · 源码核查**：[lib/sources/teleagent.mjs:131-154](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/sources/teleagent.mjs#L131-L154)

TeleAgent 数据库走专门的读取与逐账户预览。

<details>
<summary>查看原文（24行）</summary>

```text
// teleagent 预览：opencode 预览编排 + 同一组差异参数（无 model 列 schema 由读取器兼容）。
export async function previewTeleagentFile(ctx, target, args) {
  return previewOpencodeFile(ctx, target, args, TELEAGENT_OPTIONS)
}

export async function previewTeleagentDirectory(ctx, dirTarget, args) {
  const resolved = await resolveTeleagentDirTargets(ctx, dirTarget)
  if (!resolved) {
    return previewTeleagentFile(ctx, await resolveDbInDirectory(ctx, dirTarget, TELEAGENT_DB_NAME), args)
  }
  if (resolved.single) return previewTeleagentFile(ctx, resolved.single, args)
  const results = []
  let total = 0
  for (const dbTarget of resolved.accounts) {
    const dbPath = dbTarget.displayPath || ctx.fs.processPath(dbTarget)
    try {
      const preview = await previewTeleagentFile(ctx, dbTarget, args)
      total += preview.total
      results.push(...preview.results)
    } catch (error) {
      results.push(failedItem(dbPath, error))
    }
  }
  return { total, results }
```

</details>

**依据 8 · 源码核查**：[lib/import-core.mjs:327-334](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/import-core.mjs#L327-L334)

显式覆盖在新日志构建成功之前清理旧工件。

```text
  const writeOneSession = async ({ events, meta, record, replace = false, retryGhost = true, onGhost }) => {
    await materialize(events)
    const prepared = await prepareGrouping(meta)
    let target = prepared.meta
    if (replace) await clearSessionArtifactsForReplace(ctx, target.id)
    try {
      await createSession(ctx, target, events)
    } catch (err) {
```

**依据 9 · 源码核查**：[lib/imports.mjs:489-519](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/imports.mjs#L489-L519)

读回及基线守卫影响另建或替换。

<details>
<summary>查看原文（31行）</summary>

```text
  // 存量旧形状修复（D26）：短路径闸（lib/import-state.mjs 的 singleShortPathChecked）
  // 或下方增长分支的一次性校验判定日志损坏后，在 known 上挂 __repair 标记，这里消费。
  // 修复动作沿用 D13 的保守守卫：纯镜像（实测长度 == 基线）才同 id 原地 replace；
  // 已被续聊 / 被截短 / 无基线 / 读不回（当前宿主上损坏日志本身就过不了读取校验）
  // 一律另铸副本，旧会话收进 copies，绝不销毁无法检查的日志。
  const repairDecision = (mode) => {
    const previous = known.dshId
    if (mode === 'replace') {
      return {
        ...base,
        sessionId: previous,
        status: 'replaced',
        repaired: 'legacy-shape',
        __action: 'replace',
        __meta: { ...meta, id: previous },
        __events: events,
        __itemRecord: itemRecord(previous, turns.length, events.length, importFormat, { copies: known.copies }),
      }
    }
    const newId = persisted.has(meta.id) ? mintForceSessionId(persisted, meta.id) : meta.id
    return {
      ...base,
      sessionId: newId,
      status: 'imported',
      repaired: 'legacy-shape',
      __action: 'create',
      __meta: { ...meta, id: newId },
      __events: events,
      __itemRecord: itemRecord(newId, turns.length, events.length, importFormat, { copies: supersededEntry(known) }),
      reimported: { previous, current: newId, reason: 'legacy-shape' },
    }
```

</details>

**依据 10 · 源码核查**：[lib/index.mjs:101-108](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/index.mjs#L101-L108)

桥接默认关闭，另一项系统提示词注入偏好默认开启。

```text
  // 上下文桥接（默认关闭，env DSH_IMPORT_CONTEXT_BRIDGE=1 开启）：Claude 的
  // memory / CLAUDE.md / skills 桥进 agent 的 scoped systemPrompt / skills 注册。
  registerContextBridge(ctx)
  // 导入偏好设置：「导入系统提示词作为上下文注入」开关（默认开）、工具注入档位 injectTools
  //（'off' | 'minimal' | 'full'，默认 'minimal'；boolean 由 normalizeInjectTools 归一）与侧栏
  // 入口开关。settings 可选，缺席时读默认；injectTools 变化经 reconcileTools 按档位
  // 注销/重注册工具。
  registerImportPrefs(ctx, reconcileTools, config)
```

**依据 11 · 作者声明**：[README.zh-CN.md:133-141](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/README.zh-CN.md#L133-L141)

作者给出文件预览、导入历史与撤回界面。

```text
## 功能一览

| 能力 | 入口 | 说明 |
| --- | --- | --- |
| 导入 | 侧边栏面板的「导入」页 | 从其他 Agent 导入对话，保留推理过程、工具调用结果和系统提示词（可选） |
| 文件导入 | 面板「从文件导入」/ `/import auto <path>` | 任意本地文件或目录：三级探测（显式格式 > 内容标记 > 逐格式试跑）、预览先行、目录会问要不要搜索子文件夹。识别失败时摊开各解析器的原因，一键复制可直接发给 Agent 的任务模板，并注册 `dsh-chat-import-convert` 转换 skill |
| 撤回导入 | 侧边栏面板的「历史」页 | 查看导入记录，一键删除本插件创建的会话 |
| 导出 | 上下文工具 | 把 DSH 会话序列化回外部 Agent 的格式 |
| 忽略 | 自动登记 + `/ignores` 命令 | 归档、删除、删工作区时自动登记源，重扫时跳过；用 `/ignore`、`/unignore` 管理忽略表 |
```

#### 缺口

- 真实迁移的人时、存储及模型支出没有可复用测量
  **影响**：影响大批量迁移的投入判断
  **进一步探讨**：以小批已获授权的转录记录逐条核对人工时间，分开记录宿主模型用量

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 写入前能否揭示这次迁移预计覆盖、另建还是跳过？

**研究主题**：新假设与验证

#### 完整回答

假设是在格式预览旁显示只读的预期写入分类，并给出依据，如版本戳缺失、源未变或目标日志不可检查。现有 dryRun 重点在读入转换；发现行预览由路由接到格式的 preview 函数，普通文件预览直接返回转换和样本结果，均没有调用维护 registry 或续写的执行分支。便携包在文件预览只识别类型，不预测还原对象。而旧形状保守决策或显式覆盖会改变目标 ID 是否保留及旧文件是否先清理。若用户在确认前就知道将新建副本，可提早保留原会话和精确核对目标。预期分类要标注可能失效条件，真正执行时仍要重新读目标状态。

用同一组三份转录（纯镜像、已续聊、日志不可读）比较现有预览和显示分类的新界面，观察任务参与者是否更准确预判落盘结果以及是否需要随后清理误副本。若现有提示已达到同样正确率，或分类在预览后因状态变化经常失效且无法清晰解释，可以推翻该设想。

#### 证据与依据

**依据 1 · 源码核查**：[lib/toolkit.mjs:224-240](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/toolkit.mjs#L224-L240)

格式预览从具体调用支路就与写入分开。

<details>
<summary>查看原文（17行）</summary>

```text
export async function runImportSpec(ctx, spec, args, { preview = false } = {}) {
  const ops = opsOf(spec)
  const flag = preview ? { preview: true } : {}
  const target = await ctx.fs.resolve(args.path)
  const info = await ctx.fs.stat(target)
  if (info && info.type === 'directory') {
    if (ops.dirSingle && await ops.dirSingle(ctx, target)) {
      const single = preview ? await ops.previewSingle(ctx, target, args) : await ops.importSingle(ctx, target, args)
      return { mode: 'single', ...flag, ...single }
    }
    const batch = preview ? await ops.previewBatch(ctx, target, args) : await ops.importBatch(ctx, target, args)
    return { mode: 'batch', ...flag, ...batch }
  }
  const fileArgs = { ...args, ...(await ops.deriveArgs(target)) }
  const mode = await ops.batchFile(ctx, target) ? 'batch' : 'single'
  const out = preview ? await ops.previewSingle(ctx, target, fileArgs) : await ops.importSingle(ctx, target, fileArgs)
  return { mode, ...flag, ...out }
```

</details>

**依据 2 · 源码核查**：[lib/panel.mjs:529-548](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/panel.mjs#L529-L548)

普通文件预览和导入入口的实际分流。

<details>
<summary>查看原文（20行）</summary>

```text
      path: filePath,
      format: body.format,
      budget: budgetInfo.budget,
      budgetSource: budgetInfo.source,
      importSystemPrompt: readImportPrefs(ctx).importSystemPrompt === true,
      // 目录是否下钻：面板先按「仅当前目录」预览，弹窗确认后才用 recursive:true 重扫
      //（省略 = 该格式的既有默认：目录导入递归、单文件无意义）
      recursive: body.recursive === true ? true : body.recursive === false ? false : undefined,
    }
    if (body.preview === true || body.dryRun === true) return byOk(await previewFileTarget(ctx, common))
    const target = typeof body.target === 'string' && body.target ? body.target : 'dsh'
    const importOptions = {
      ...common,
      registryDir,
      force: body.force === true,
      replace: body.replace === true,
      workspaceMode: body.workspaceMode,
      workspaceDir: body.workspaceDir,
      cwdRemap: body.cwdRemap,
      storeImages: body.storeImages,
```

</details>

**依据 3 · 源码核查**：[lib/file-import.mjs:142-155](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/file-import.mjs#L142-L155)

便携包只探测类型，普通文本样本才参与转换。

<details>
<summary>查看原文（14行）</summary>

```text
  // 便携包：识别但不在普通导入里转换——面板把它标成「还原」，导入走 restore_bundle
  if (sniffInterchangeMarker(raw) === 'bundle') {
    return { path: p, bundle: true, note: 'interchange 便携包：导入即还原为可继续的 DSH 会话' }
  }
  let derived = {}
  try {
    derived = await deriveImportFileArgs(ctx, target)
  } catch (err) {
    return { path: p, status: 'failed', error: '派生参数失败：' + errorText(err) }
  }
  let out
  try {
    out = markTrimmedSource(convertLocalJsonl(raw, { ...base, ...derived, sourcePath: p }), base)
    out = applyCwdRemap(out, base)
```

</details>

**依据 4 · 源码核查**：[lib/imports.mjs:489-519](https://github.com/Nwflower/dsh-chat-import/blob/6f552826a1c424bd3ad4166de2dd2301c5469bf8/lib/imports.mjs#L489-L519)

真实修复不同路径导致不同 ID 和保留结果。

<details>
<summary>查看原文（31行）</summary>

```text
  // 存量旧形状修复（D26）：短路径闸（lib/import-state.mjs 的 singleShortPathChecked）
  // 或下方增长分支的一次性校验判定日志损坏后，在 known 上挂 __repair 标记，这里消费。
  // 修复动作沿用 D13 的保守守卫：纯镜像（实测长度 == 基线）才同 id 原地 replace；
  // 已被续聊 / 被截短 / 无基线 / 读不回（当前宿主上损坏日志本身就过不了读取校验）
  // 一律另铸副本，旧会话收进 copies，绝不销毁无法检查的日志。
  const repairDecision = (mode) => {
    const previous = known.dshId
    if (mode === 'replace') {
      return {
        ...base,
        sessionId: previous,
        status: 'replaced',
        repaired: 'legacy-shape',
        __action: 'replace',
        __meta: { ...meta, id: previous },
        __events: events,
        __itemRecord: itemRecord(previous, turns.length, events.length, importFormat, { copies: known.copies }),
      }
    }
    const newId = persisted.has(meta.id) ? mintForceSessionId(persisted, meta.id) : meta.id
    return {
      ...base,
      sessionId: newId,
      status: 'imported',
      repaired: 'legacy-shape',
      __action: 'create',
      __meta: { ...meta, id: newId },
      __events: events,
      __itemRecord: itemRecord(newId, turns.length, events.length, importFormat, { copies: supersededEntry(known) }),
      reimported: { previous, current: newId, reason: 'legacy-shape' },
    }
```

</details>

#### 缺口

- 新增提示对迁移决策的影响未验证
  **影响**：假设不能计为现有插件贡献
  **进一步探讨**：对照试验分别记录预判正确和误操作数

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
