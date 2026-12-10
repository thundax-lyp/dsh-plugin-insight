# OpenWrite

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[f9c93c2](https://github.com/LiPu-jpg/Openwrite/tree/f9c93c2cd9da98b1436878991bb7b9e6234ff10e)

<!-- BEGIN META -->
[![GitHub ★ 1,091](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C091&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LiPu-jpg/Openwrite) [![npm 30d 7,677](https://img.shields.io/static/v1?label=npm+30d&message=7%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openwrite) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-openwrite)
<!-- END META -->

> **功能**：在 DSH 提供长篇创作预设、托管 Core 与原生工作台，支持单章编辑和浏览。

> **亮点**：更新补齐精确宿主版本与面板包识别，准备环境可观察，仍按作品及版本核对稿件。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：安装、面板出现、运行连接与稿件实际写入各有独立状态，不能由一个 ready 推断。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 根套件为何在部分新宿主能装且能发现面板？](#detail-section-11)
  - [Q02 · 安装后何谓写作环境就绪，故障怎么排查？](#detail-section-12)
  - [Q03 · 单章操作怎样选作品并发现冲突？](#detail-section-13)
  - [Q04 · 何时用它试写，升级后要验证什么？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长篇作者希望在同一工作区让模型参与章节修订，并核对修改是否落到正确稿件。

在普通编辑器维护书稿，手工将上下文复制到 DSH 并核对回写。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 创作预设与工作台 | 同作品上下文推进修订 | 匹配宿主、工作区和模型 |
| 托管状态 | 提供准备、取消和诊断 | 无法替代稿件对账 |
| 章节编辑 | 带版本提交和识别冲突 | 需要验证 Core 写入和恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容宿主和面板包 | 必需 | 注册工作台 | 界面可能不可用 |
| Core、Node 与运行环境 | 编辑需要 | 存取稿件 | 查看诊断及原版资料 |
| 模型服务 | 辅助创作需要 | 生成与校阅 | 本地编辑与手工校验 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 作者在隔离 profile 检查预设与面板 | 确定打开正确作品 |
| 保存 | 作者改一章并读回实际稿件 | 版本和内容匹配 |
| 退出 | 作者模拟冲突并核对可退出 | 原稿可恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主及 Core | 准备环境和备份 | 耗时未知 |
| 持续 | 模型和存储 | 长篇内容与版本对账 | 收益未测 |
| 退出 | 原稿副本 | 核对数据和进程 | 未实跑 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 兼容性 | 补齐 peer 和面板真实包 | 实际各环境安装 |
| 编辑可靠性 | 版本随请求并辨别冲突 | 并发和离线恢复表现 |
| 排障 | 阶段刷新及限定诊断 | 整体恢复耗时 |

> **思考**：安装、面板出现、运行连接与稿件实际写入各有独立状态，不能由一个 ready 推断。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：更新补齐精确宿主版本与面板包识别，准备环境可观察，仍按作品及版本核对稿件。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

根配置、Bridge 生命周期和稿件状态分别可核对。面板替换包标识并独立声明客户端。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

安装、面板出现、运行连接与稿件实际写入各有独立状态，不能由一个 ready 推断。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先隔离试一章，以文件对账、冲突与退出作为接受条件。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源确认兼容声明、托管可见状态和文档写入边界。未跑宿主及 Core。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、packages/studio-panel/package.json、plugin.mjs、CHANGELOG.md、packages/openwrite-bridge/src/managed-runtime.ts、packages/studio-panel/src/client/OpenWriteSettings.tsx、packages/openwrite-bridge/src/index.ts、packages/studio-panel/src/client/CreationView.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：对照固定 0.2.38 到 0.2.42，核查根、桥接与面板代表路径；未运行，不覆盖所有联动和 Core 内部。
- 下一步：用目标宿主和虚构单章对账保存、冲突及退出。

**分析版本**

- **仓库**：[LiPu-jpg/Openwrite](https://github.com/LiPu-jpg/Openwrite)
- **版本号**：0.2.42（[固定提交 f9c93c2](https://github.com/LiPu-jpg/Openwrite/tree/f9c93c2cd9da98b1436878991bb7b9e6234ff10e)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

统一修订入口可能减少手工粘贴，但总收益受工作区配置、冲突回查和模型成本影响。[Q04](#research-q04)

用目标宿主和虚构单章对账保存、冲突及退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 112 | 11482 | — | — | 192160 |
| .mjs | source | 37 | 6539 | 5440 | 858 | — |
| .js | source | 14 | 9307 | 8373 | 999 | — |
| .mjs | test | 18 | 5703 | 4584 | 858 | — |
| .ts | source | 44 | 17635 | 15526 | 1326 | — |
| .ts | test | 16 | 1747 | 1524 | 102 | — |
| .tsx | test | 29 | 8377 | 7357 | 358 | — |
| .tsx | source | 30 | 15200 | 13671 | 840 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/LiPu-jpg/Openwrite/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=20&color=737b86&logo=github)](https://github.com/LiPu-jpg/Openwrite/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/LiPu-jpg/Openwrite/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查升级后的挂载、托管环境和单章写作边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 根套件为何在部分新宿主能装且能发现面板？

**研究主题**：功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

上一版解决预设挂载报错和可选项门槛。固定 0.2.42 将宿主 0.2.2-rc.2 到 rc.5 纳入声明和相关 peer。当前根补丁仍装套件与托管桥，但面板直接以真实包名注册，该包声明 Web 客户端并作为根包 bundled dependency。作者说明 rc.4/5 先前被安装拒绝、0.2.41 的面板子路径无法让宿主发现客户端。这分别属于安装、宿主加载与客户端发现。根预设仍以宿主实际服务注册。已有创作者升级应查看这三个状态再恢复自己的书稿。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:108-125](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/package.json#L108-L125)

工作台捆绑依赖和精确宿主 peer。

<details>
<summary>查看原文（18行）</summary>

```text
  "dependencies": {
    "@dsh-novel/studio-panel": "file:packages/studio-panel",
    "@deepseek-ai/schemastery": "3.18.2",
    "ajv": "^8.20.0",
    "ajv-formats": "^3.0.1",
    "fflate": "0.8.2",
    "js-yaml": "4.3.1",
    "proper-lockfile": "4.1.2",
    "tar": "7.5.7"
  },
  "bundledDependencies": [
    "@dsh-novel/studio-panel"
  ],
  "peerDependencies": {
    "@deepseek-ai/cordis": "4.0.2 || ~4.0.4 || ~4.1.0",
    "@deepseek-ai/dsh-home-paths": "0.1.2-rc.1 || 0.1.5-alpha.1 || 0.1.7-rc.2 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.4 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-settings": "0.1.2-rc.1 || 0.1.5-alpha.1 || 0.1.7-rc.2 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.4 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-tools": "0.1.2-rc.1 || 0.1.5-alpha.1 || 0.1.7-rc.2 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.4 || 0.2.2-rc.5"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/cordis.patch.yml#L1-L9)

根、桥与面板挂载。

```text
- insert:
    - id: openwrite-bundle
      name: dsh-openwrite
    - id: openwrite-bridge
      name: dsh-openwrite/bridge
      config:
        mode: managed
    - id: studio-panel
      name: '@dsh-novel/studio-panel'
```

**依据 3 · 源码核查**：[packages/studio-panel/package.json:10-36](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/studio-panel/package.json#L10-L36)

工作台包实际声明客户端入口。

<details>
<summary>查看原文（27行）</summary>

```text
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-tool",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-api-workspace-controller",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-client-ui-chat"
      ],
      "platform": "web"
    },
```

</details>

**依据 4 · 源码核查**：[plugin.mjs:191-205](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/plugin.mjs#L191-L205)

根据现有服务注册稳定预设。

<details>
<summary>查看原文（15行）</summary>

```text
  // 0.1 discovers the managed directory above; 0.2 only accepts registered
  // definitions. The declaring context owns registration and its resolution base.
  ctx.inject(['agentPresets'], async function* (presetCtx) {
    if (typeof presetCtx.agentPresets.register !== 'function') {
      // A host from the 0.1 generation discovers presets from the filesystem
      // and registers nothing, so the managed directory above is all it needs.
      // A host that offers the service without this method would get no
      // preset at all, and the workbench would fail with a message that names
      // only a fallback identity. Say so in the host log instead.
      ctx.logger?.warn?.('OpenWrite: this host registers no agent preset; the managed preset directory is used')
      return
    }
    const definition = await presetDefinition(version, true)
    yield await presetCtx.agentPresets.register(definition)
    const discovered = (await readdir(join(home, '.agent-presets')).catch(() => []))
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:3-12](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/CHANGELOG.md#L3-L12)

作者描述安装拒绝及面板子路径回归。

<details>
<summary>查看原文（10行）</summary>

```text
## 0.2.42：宿主兼容扩到 dsh 0.2.2-rc.4 与 0.2.2-rc.5，修复安装拒绝与工作台客户端装载

修 [#175](https://github.com/LiPu-jpg/Openwrite/issues/175)、[#176](https://github.com/LiPu-jpg/Openwrite/issues/176)–[#185](https://github.com/LiPu-jpg/Openwrite/issues/185)（`dsh-openwrite@0.2.40/0.2.41` 在 `dsh 0.2.2-rc.4` / `0.2.2-rc.5` 上被安装前版本闸门直接拒绝，`plugin does not support the DSH version in use`）：

- 根包与两个内嵌子包（`@dsh-novel/openwrite-bridge`、`@dsh-novel/studio-panel`）以及三个 lock 文件的 `@deepseek-ai/dsh-*` peer 范围、`dsh.compatibility.dsh`、`dshReleases` 同步加入精确宿主 `0.2.2-rc.4` 与 `0.2.2-rc.5`。宿主安装闸门读的是 peer 范围，`dsh.compatibility` 仅为展示元数据。
- 两个新宿主仍使用 `@deepseek-ai/cordis ~4.1.0`，既有 peer 匹配集合只增不改（`0.1.2-rc.1`、`0.1.5-alpha.1`、`0.1.7-rc.2`、`0.2.0-rc.2`、`0.2.1-rc.2`–`0.2.1-rc.5`、`0.2.2-rc.1`–`0.2.2-rc.3` 不受影响）。
- 同时修复 0.2.41 引入的工作台客户端回归：`dsh-openwrite/panel` 子路径不会被宿主的客户端模块扫描器识别。面板改用真实包根 `@dsh-novel/studio-panel`，并作为 bundled dependency 随根包发布；发布面只保留一份面板运行文件，已编译进 `client.js` 的前端库归为开发依赖，避免传递依赖重复进入 tarball。Bundle Patch 仍是商店要求的包标识，rc.3–rc.5 的真实客户端验收均覆盖。
- 发布矩阵与最终验收门禁新增 `0.2.2-rc.4` 与 `0.2.2-rc.5` 的客户端验收任务，按上游发布时间（11-17 / 11-18）设 `--before` 截止，防止后续 0.2.2 构建窜入该腿。
- 已发布版本不追溯补声明：在 `0.2.2-rc.4` / `0.2.2-rc.5` 宿主上遇到该拒绝时，请升级到 `0.2.42` 或更高版本。

```

</details>

#### 缺口

- 未运行实际 rc.2–rc.5，未比对 npm 包内容。
  **影响**：清单声明无法证明用户的 profile 和面板可用。
  **进一步探讨**：在隔离 profile 分别核查安装、菜单、入口与预设。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 安装后何谓写作环境就绪，故障怎么排查？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

托管运行器先复用连接或进行中的准备请求；进到新准备时立即更新 starting，再设置取消控制，异常与取消进入不同状态。设置面板在准备期间轮询，并在转到 ready 时提示模型与搜索界面重新读取。ready 是运行时状态，仍须另核对模型、内容及持久状态。反馈把特定环境字段写入报告，字符串替换覆盖常见家目录和令牌形态；用户填写的内容仍应预览，固定源不能证明各种数据都自动消隐。

#### 证据与依据

**依据 1 · 源码核查**：[packages/openwrite-bridge/src/managed-runtime.ts:244-275](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/openwrite-bridge/src/managed-runtime.ts#L244-L275)

连接复用、准备阶段和错误分支。

<details>
<summary>查看原文（32行）</summary>

```text
    if (this.connection) return this.verifyConnection(this.connection)
    if (this.pending) {
      if (['error', 'cancelled', 'stopped'].includes(this.state.phase) || this.controller?.signal.aborted === true) {
        // A ready child can exit while prepare is still saving active.json.
        // The terminal state is visible before that promise settles; returning
        // it would hand a manual retry the dead connection or its old error.
        const prior = this.pending
        const epoch = this.cancelEpoch
        const retry = () => {
          if (epoch !== this.cancelEpoch) throw new Error('Setup was cancelled; retry when ready')
          if (this.pending === prior) this.pending = undefined
          return this.ensure()
        }
        return prior.then(retry, retry)
      }
      return this.pending
    }
    this.allowRevive = true
    if (this.state.phase === 'error' || this.state.phase === 'cancelled' || this.state.phase === 'stopped') {
      this.restartAttempts = 0
      this.recovered = false
    }
    this.update('starting', 'Preparing the writing environment')
    const controller = new AbortController()
    this.controller = controller
    this.pending = this.prepare(controller.signal).catch(error => {
      this.state = { phase: controller.signal.aborted ? 'cancelled' : 'error',
        message: controller.signal.aborted ? 'Setup was cancelled; retry when ready' : 'The writing environment is not ready; retry setup',
        error: controller.signal.aborted ? undefined : sanitizeDiagnostic(String(error instanceof Error ? error.message : error)) }
      throw error
    }).finally(() => { this.pending = undefined; this.controller = undefined })
    return this.pending
```

</details>

**依据 2 · 源码核查**：[packages/studio-panel/src/client/OpenWriteSettings.tsx:461-486](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/studio-panel/src/client/OpenWriteSettings.tsx#L461-L486)

准备时轮询，ready 时刷新。

<details>
<summary>查看原文（26行）</summary>

```text
  // Detect when runtime transitions to ready so sibling tabs (Models / Search)
  // refresh automatically without forcing the user to close and reopen Settings.
  useEffect(() => {
    const phase = runtime?.phase
    if (phase === undefined) return
    if (TERMINAL_PHASES.has(phase)) setPreparePending(false)
    if (phase === 'ready' && prevPhaseRef.current !== undefined && prevPhaseRef.current !== 'ready') {
      setReadyEpoch(value => value + 1)
    }
    prevPhaseRef.current = phase
  }, [runtime?.phase])

  // The environment reports its progress through the runtime route. While it
  // is working — or right after the author clicked prepare/retry before the
  // bridge switches out of idle — poll it so the dialog turns ready live.
  useEffect(() => {
    if (runtime === null || (!BUSY_PHASES.has(runtime.phase) && !preparePending)) return
    const controller = new AbortController()
    const timer = window.setInterval(() => {
      void fetchRuntimeStatus(controller.signal).then(next => {
        if (controller.signal.aborted || next === null) return
        setRuntime(next)
      }).catch(() => undefined)
    }, 1_000)
    return () => { controller.abort(); window.clearInterval(timer) }
  }, [runtime, preparePending])
```

</details>

**依据 3 · 源码核查**：[packages/studio-panel/src/client/OpenWriteSettings.tsx:196-215](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/studio-panel/src/client/OpenWriteSettings.tsx#L196-L215)

诊断替换器及环境摘要入口。

<details>
<summary>查看原文（20行）</summary>

```text
export function sanitizeDiagnosticText(input: string): string {
  return input
    .replace(/[A-Za-z]:[\\/]Users[\\/][^\\/\s"':;]+/g, '<HOME>')
    .replace(/\/Users\/[^/\s"':;]+/g, '<HOME>')
    .replace(/\/home\/[^/\s"':;]+/g, '<HOME>')
    .replace(/Bearer\s+[A-Za-z0-9._~+/-]+=*/gi, 'Bearer <REDACTED>')
    .replace(/([?&](?:api_?key|token|secret|auth)=)[^&\s"'`]+/gi, '$1<REDACTED>')
    .replace(/\b(?:sk-[A-Za-z0-9_-]{8,}|gh[po]_[A-Za-z0-9]{16,}|AIza[0-9A-Za-z_-]{20,})\b/g, '<REDACTED_KEY>')
}

/**
 * Build a privacy-safe diagnostic summary containing only environment, host,
 * and companion metadata — never novel manuscripts, outlines, character/world
 * assets, workspace paths, or API keys.
 */
export function formatDiagnosticReport(
  runtime: RuntimeStatus | null,
  backend: StudioBackend | null,
  hostModel: HostModelSelection | null,
  companions: CompanionStatus | null,
```

</details>

**依据 4 · 源码核查**：[packages/studio-panel/src/client/OpenWriteSettings.tsx:232-246](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/studio-panel/src/client/OpenWriteSettings.tsx#L232-L246)

摘环境状态及过滤运行时文字。

<details>
<summary>查看原文（15行）</summary>

```text
    `backend_available: ${backend === null ? 'unknown' : String(backend.available !== false)}`,
    `host_model: ${hostModel === null ? 'unavailable' : hostModel.available ? `${hostModel.provider}/${hostModel.model}` : 'none'}`,
    `companions: ${[
      companionLine('dsh-dog', companions?.dog),
      companionLine('dsh-ops', companions?.ops),
      companionLine('dsh-our-free-model', companions?.freeModel),
    ].join(', ')}`,
  ]
  if (runtime?.message !== undefined && runtime.message !== '') {
    lines.push(`runtime_message: ${sanitizeDiagnosticText(runtime.message)}`)
  }
  if (runtime?.error !== undefined && runtime.error !== '') {
    lines.push(`runtime_error: ${sanitizeDiagnosticText(runtime.error)}`)
  }
  return lines.join('\n')
```

</details>

#### 缺口

- 未复测实际恢复、模型开关或外部反馈。
  **影响**：故障可能只得到局部诊断。
  **进一步探讨**：在断开测试运行器时同时记录状态、模型与稿件。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 单章操作怎样选作品并发现冲突？

**研究主题**：场景与需求、功能与机制、缺陷与关键质疑

#### 完整回答

继续采用上一版单章基线：桥接从宿主工作区注册表查出工作路径，编辑器快照同时保存工作区、会话、文档身份、内容与版本；写回带原版本。响应须匹配当前文档与内容，409 进入冲突，其他失败进入离线。正常保存移除对应已提交草稿，并更新编辑器状态；这可辅助识别冲突，无法仅凭控件判断 Core 最終写入路径、同一文件的持久化或恢复后的真实结果。相对聊天生成后粘贴，操作上下文和对账在同一页面。

#### 证据与依据

**依据 1 · 源码核查**：[packages/openwrite-bridge/src/index.ts:102-112](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/openwrite-bridge/src/index.ts#L102-L112)

以宿主注册表解析工作区。

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx: Context, config: Config) {
  validateConfig(config)
  // The web host process mounts ctx.workspaceRegistry. Resolve it lazily on
  // every call: plugin start order must not strand the lookup, an absent
  // registry (null) fails closed in the domain, and ctx.inject(['webServer',
  // ...]) would silently never fire if we inject-required a second service.
  const resolveWorkspace = (workspaceId: string): string | undefined | null => {
    const registry = ctx.get('workspaceRegistry')
    if (registry === undefined) return null
    return registry.get(workspaceId as WorkspaceId)?.path
  }
```

</details>

**依据 2 · 源码核查**：[packages/studio-panel/src/client/CreationView.tsx:1260-1303](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/studio-panel/src/client/CreationView.tsx#L1260-L1303)

快照绑定工作区、会话和版本，返回后核对身份。

<details>
<summary>查看原文（44行）</summary>

```text
    const currentDocument = documentRef.current
    const currentContext = workbenchStore.getSnapshot().context
    if (currentDocument === null || currentContext === null) return
    const request: SaveRequestSnapshot = {
      identity: documentIdentityRef.current,
      context: { workspaceId: currentContext.workspaceId, sessionId: currentContext.sessionId },
      document: currentDocument,
      content: draftRef.current,
      force,
      saveOrigin: origin,
      draftIdentity: draftIdentityRef.current,
    }
    saveInFlightRef.current = true
    saveQueuedRef.current = false
    queuedForceRef.current = false
    queuedManualRef.current = false
    workbenchStore.setEditorStatus('saving')
    let succeeded = false
    try {
      const response = await putStudioApi('/document', {
        path: request.document.path,
        content: request.content,
        version: request.document.version,
        save_origin: request.saveOrigin,
        ...(force ? { force: true } : {}),
      }, request.context)
      const result = parseDocument(response)
      succeeded = true
      if (!mountedRef.current || documentIdentityRef.current !== request.identity) return
      if (result.path !== request.document.path || result.content !== request.content) {
        throw new StudioApiError(t('creation.conflict'), 409, 'DOCUMENT_RESPONSE_MISMATCH')
      }
      const next = { ...request.document, ...result, content: request.content }
      setDocument(next)
      documentRef.current = next
      savedContentRef.current = request.content
      dirtyRef.current = draftRef.current !== request.content
      const savedDraftIdentity = request.draftIdentity
      if (savedDraftIdentity !== null) {
        queueDraftOperation(savedDraftIdentity, () =>
          manuscriptDraftStore.removeIfContent(savedDraftIdentity, request.content))
      }
      workbenchStore.setEditorStatus(dirtyRef.current ? 'dirty' : 'saved')
      workbenchStore.invalidate('workspace')
```

</details>

**依据 3 · 源码核查**：[packages/studio-panel/src/client/CreationView.tsx:1304-1328](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/studio-panel/src/client/CreationView.tsx#L1304-L1328)

响应、冲突和离线分支。

<details>
<summary>查看原文（25行）</summary>

```text
      setWorkBriefReload(value => value + 1)
      const nextAcceptance = parseManuscriptAcceptance(response, chapterId(request.document.path))
      if (nextAcceptance !== null) {
        setAcceptance(nextAcceptance)
        setAcceptanceState('ready')
      }
      if (record(response)['author_version'] !== undefined) setInspectorReload(value => value + 1)
    } catch (cause: unknown) {
      if (!mountedRef.current || documentIdentityRef.current !== request.identity) return
      succeeded = false
      if (cause instanceof StudioApiError && cause.status === 409) {
        workbenchStore.setEditorStatus('conflict', t('creation.conflict'))
      } else {
        workbenchStore.setEditorStatus('offline', cause instanceof Error ? cause.message : String(cause))
      }
    } finally {
      saveInFlightRef.current = false
      const queued = saveQueuedRef.current
      const queuedForce = queuedForceRef.current
      const queuedManual = queuedManualRef.current
      saveQueuedRef.current = false
      queuedForceRef.current = false
      queuedManualRef.current = false
      if (!mountedRef.current) return
      const requestStillCurrent = documentIdentityRef.current === request.identity
```

</details>

#### 缺口

- 未用多个窗口或文档版本触发实际写入冲突。
  **影响**：无法确认真实稿件回退边界。
  **进一步探讨**：对照 Core 文件和初始版本，刻意制造一次冲突。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时用它试写，升级后要验证什么？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合已有长篇计划又需要将单章修订与写作对话绑定的作者。先备份原稿，在新 profile 用虚构章节测试预设、托管环境、编辑保存、阅读回查和停止。对照本地编辑器加普通 DSH 会话，量化减少来回粘贴的时间、丢稿与误写、模型成本。联动、额外模型或搜索先按需启用。若新宿主仍不能发现面板，或稿件与查看状态对不上，回本地编辑器与独立副本。

#### 证据与依据

**依据 1 · 源码核查**：[packages/openwrite-bridge/src/index.ts:208-228](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/openwrite-bridge/src/index.ts#L208-L228)

写作环境有单独的受保护状态与取消入口。

<details>
<summary>查看原文（21行）</summary>

```text
  ctx.inject(['webServer'], webCtx => webCtx.effect(() => webCtx.webServer.register({
    kind: 'exact', path: '/studio-panel/runtime', handler: async (req, res) => {
      const respond = (code: number, data: unknown) => { res.writeHead(code, { 'content-type': 'application/json', 'cache-control': 'no-store' }); res.end(JSON.stringify(data)) }
      const rejection = authorizeRequest(req.headers)
      if (rejection !== undefined) { respond(rejection, { error: 'dsh browser authentication required', message: 'dsh browser authentication required', code: 'AUTHENTICATION_REQUIRED' }); return }
      if (req.method === 'GET') { respond(200, runtime?.status() ?? { phase: 'ready', message: 'Using an external writing environment' }); return }
      if (req.method !== 'POST' || req.headers['x-openwrite-studio'] !== '1') { respond(405, { error: 'Method not allowed', message: 'Method not allowed', code: 'METHOD_NOT_ALLOWED' }); return }
      const chunks: Buffer[] = []
      let size = 0
      // Answering 413 while still iterating `req` resets the connection, so the
      // client sees a truncated response. Drain first, then respond.
      let tooLarge = false
      for await (const chunk of req) {
        size += chunk.length
        if (size > 1024) { tooLarge = true; break }
        chunks.push(Buffer.from(chunk))
      }
      if (tooLarge) { respond(413, { error: 'Request too large', message: 'Request too large', code: 'REQUEST_TOO_LARGE' }); return }
      try {
        const action = JSON.parse(Buffer.concat(chunks).toString()).action
        if (action === 'cancel') await runtime?.cancel()
```

</details>

**依据 2 · 源码核查**：[packages/studio-panel/src/client/CreationView.tsx:1278-1318](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/packages/studio-panel/src/client/CreationView.tsx#L1278-L1318)

观察文档保存、回执与故障。

<details>
<summary>查看原文（41行）</summary>

```text
    try {
      const response = await putStudioApi('/document', {
        path: request.document.path,
        content: request.content,
        version: request.document.version,
        save_origin: request.saveOrigin,
        ...(force ? { force: true } : {}),
      }, request.context)
      const result = parseDocument(response)
      succeeded = true
      if (!mountedRef.current || documentIdentityRef.current !== request.identity) return
      if (result.path !== request.document.path || result.content !== request.content) {
        throw new StudioApiError(t('creation.conflict'), 409, 'DOCUMENT_RESPONSE_MISMATCH')
      }
      const next = { ...request.document, ...result, content: request.content }
      setDocument(next)
      documentRef.current = next
      savedContentRef.current = request.content
      dirtyRef.current = draftRef.current !== request.content
      const savedDraftIdentity = request.draftIdentity
      if (savedDraftIdentity !== null) {
        queueDraftOperation(savedDraftIdentity, () =>
          manuscriptDraftStore.removeIfContent(savedDraftIdentity, request.content))
      }
      workbenchStore.setEditorStatus(dirtyRef.current ? 'dirty' : 'saved')
      workbenchStore.invalidate('workspace')
      setWorkBriefReload(value => value + 1)
      const nextAcceptance = parseManuscriptAcceptance(response, chapterId(request.document.path))
      if (nextAcceptance !== null) {
        setAcceptance(nextAcceptance)
        setAcceptanceState('ready')
      }
      if (record(response)['author_version'] !== undefined) setInspectorReload(value => value + 1)
    } catch (cause: unknown) {
      if (!mountedRef.current || documentIdentityRef.current !== request.identity) return
      succeeded = false
      if (cause instanceof StudioApiError && cause.status === 409) {
        workbenchStore.setEditorStatus('conflict', t('creation.conflict'))
      } else {
        workbenchStore.setEditorStatus('offline', cause instanceof Error ? cause.message : String(cause))
      }
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:14-26](https://github.com/LiPu-jpg/Openwrite/blob/f9c93c2cd9da98b1436878991bb7b9e6234ff10e/CHANGELOG.md#L14-L26)

分发变化及作者声明的联动边界。

<details>
<summary>查看原文（13行）</summary>

```text

修 DSH STORE 对本仓库的固定 Commit 自动预检（[AI-Scarlett/DSH-Store#682](https://github.com/AI-Scarlett/DSH-Store/issues/682)、[#1969](https://github.com/AI-Scarlett/DSH-Store/issues/1969)）：

- **根包 `cordis.patch.yml` 的 `studio-panel` 条目 `name` 由文件路径改为包标识 `dsh-openwrite/panel`**：Bundle Patch 的 `name` 必须是 Node 包标识，商店的固定 Commit 校验器只接受 `包名` / `包名/子路径` 形式；此前 `./packages/studio-panel/lib/index.js` 会被判为「包身份不明确」并拒绝入库。根包 `package.json` 的 `exports` 早已包含 `"./panel": "./packages/studio-panel/lib/index.js"`，因此解析目标与运行时装载路径均不变，与已在生产运行的 `dsh-openwrite/bridge` 同一机制。
- 三个插入的插件 ID（`openwrite-bundle`、`openwrite-bridge`、`studio-panel`）保持不变，宿主侧行为与既有安装一致。
- 商城安装目标仍为根包 `dsh-openwrite`；`packages/openwrite-bridge`、`packages/studio-panel` 仍是内部开发子包，不单独登记商城条目。

## 0.2.40：修复 @fuxi-ailabs/dsh-dog 伴生识别与 DoG 协作规范、智能问题反馈助手及稳定性修复

修 [#174](https://github.com/LiPu-jpg/Openwrite/issues/174) 并完成全功能与多插件联动实机审计与修复：

- **修复 `dsh-dog` 新包名识别与指引（[#174](https://github.com/LiPu-jpg/Openwrite/issues/174)）**：`companions.mjs` 与联动插件面板优先识别 `@fuxi-ailabs/dsh-dog`（`2.0.0-alpha.2`，同时保留 `@dsh-external/dsh-dog` 兼容），并将安装命令更新为 `dsh plugin --profile web add -w @fuxi-ailabs/dsh-dog@alpha`。
- **修复 `dsh-dog` 技能与增量验证规范**：更新 `dog-delivery-verification`、`export-book` 与主预设提示，改为同作用域复用 `graph.id` 触发 `inherited` 增量继承、使用 `dependsOn` 门控、正确使用 `dog_wait` 后台任务唤醒（禁止循环轮询与 `job_output(wait: true)`），并补充 `dog_cancel` 与 `ddog_*` 动态质量演进说明。
```

</details>

#### 缺口

- 没有耗时、模型费或真实多章数据。
  **影响**：单章通过也只能作为受控路径结果。
  **进一步探讨**：完成一份虚构草稿的可回滚修订并手工比对。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
