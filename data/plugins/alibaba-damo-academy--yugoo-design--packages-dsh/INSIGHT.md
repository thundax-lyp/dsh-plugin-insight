# Yugoo Design for DSH

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[7cae8e9](https://github.com/alibaba-damo-academy/yugoo-design/tree/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh)

<!-- BEGIN META -->
[![GitHub ★ 153](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=153&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/alibaba-damo-academy/yugoo-design) [![npm 30d 3,677](https://img.shields.io/static/v1?label=npm+30d&message=3%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yugoo-design/dsh-design-system-dsh) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yugoo-design/dsh-design-system-dsh)
<!-- END META -->

> **功能**：通过配置包装入网页设计套件、知识服务、设计面板与 Studio 创作入口。

> **亮点**：一份补丁同时给出设计套件、会话面板和执行预算，降低逐项找配置的负担。[Q01](#research-q01)

> **主要限制**：保存后仍可能缺少文件来源回执，设计清晰度也可能尚未评估。[Q03](#research-q03)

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
  - [Q01 · 空入口如何提供设计界面？](#detail-section-11)
  - [Q02 · 创作服务退出会恢复环境吗？](#detail-section-12)
  - [Q03 · 保存结果能证明工作者产物和设计质量吗？](#detail-section-13)
  - [Q04 · 如何用一次交接衡量整套装配价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：网页团队可以在 DSH 中组织设计迭代，并核对交接文件的来源。[Q04](#research-q04)

手动选择各包更灵活，截图交接更简单，但需要另行记录配置和文件来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 组合配置 | 指定设计套件与执行参数 | 需要依赖解析 |
| 会话面板 | 查看命令反馈 | 成员包提供 |
| 执行回执 | 核对委派文件 | 不能代替质量评审 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与多包解析 | 必需 | 加载各模块 | 标记入口本身无功能 |
| 网页插槽 | 面板需要 | 显示工具和通知 | 界面可能缺入口 |
| 可写目录 | 创作需要 | 保存状态和工作材料 | 初始化可能失败并留目录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核对已解析版本 | 使用空白环境 |
| 加载 | 检查会话设计入口 | 确认错误通知 |
| 试作 | 提交一个样例设计 | 检查实际文件和修订 |
| 验收 | 审阅者复核来源和质量 | 缺回执时单独复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 多包与目录空间 | 核对模块 | 初始化时间未知 |
| 持续使用 | 模型与文件读取 | 审查执行结果 | 每页成本未知 |
| 失败恢复 | 重复生成或保存 | 检查残留目录 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 配置 | 声明多项入口 | 实际装载成功率 |
| 交接 | 可核文件来源 | 设计合格率 |

> **思考**：保存后仍可能缺少文件来源回执，设计清晰度也可能尚未评估。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：一份补丁同时给出设计套件、会话面板和执行预算，降低逐项找配置的负担。[Q01](#research-q01)

先注册清理再启动子服务能够覆盖部分初始化中断，但目录留存需要独立恢复流程。

<a id="detail-section-5"></a>

### 1.4 主要限制

保存后仍可能缺少文件来源回执，设计清晰度也可能尚未评估。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在空白项目检查一次生成与读回，不把命令通知当成完成凭据。退出时保留需要的原件。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认组合接线与部分成员实现，未验证发布环境及交接效率。

- 已检查：作者 README、包清单、源码路径 packages/dsh/index.js、packages/dsh/package.json、packages/dsh/cordis.patch.yml、packages/panel/package.json、packages/panel/src/client/index.tsx、packages/studio-dsh/package.json、packages/studio-dsh/src/authoring-entry.ts、packages/core/package.json、packages/core/src/dsh-design-execution-plugin.ts、packages/core/src/dsh-execution-provenance.ts 及固定范围 inventory；组件：packages/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：安装组合包和同提交直接依赖中的代表路径。未验证全部知识服务、模型执行或实际制品。
- 下一步：用相同页面对比单一通知与分项回执的评审结果。

**分析版本**

- **仓库**：[alibaba-damo-academy/yugoo-design](https://github.com/alibaba-damo-academy/yugoo-design)
- **版本号**：0.0.0（[固定提交 7cae8e9](https://github.com/alibaba-damo-academy/yugoo-design/tree/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11)）
- **版本日期**：2026-11-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可分别展示发布、文件认证和评审状态，观察是否少把保存当成验收。[Q04](#research-q04)

用相同页面对比单一通知与分项回执的评审结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 2 | 1 | 1 | — |
| .md | source | 2 | 773 | — | — | 7438 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/alibaba-damo-academy/yugoo-design/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/alibaba-damo-academy/yugoo-design/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/alibaba-damo-academy/yugoo-design/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：一次安装能否帮助设计团队区分已保存、来源可核实和设计合格？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 空入口如何提供设计界面？

**研究主题**：功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

安装包入口只是标记。实际装配来自 DSH 补丁，它把知识服务、网页设计套件、执行服务和面板放进同一配置，还选定委派提供者和输入上限。比逐个挑选模块更便于审查一套默认配置。面板功能属于被挂载的包，不能把这些实现归为安装包自身算法。

面板网页入口会注册会话头切换按钮和设计工具视图。执行设计命令后有返回文本时，监听器也可显示通知，其中包括错误。看见通知只说明收到了结果，不能证明项目已创建。仓库使用工作区依赖，目标机还要核对实际制品解析和网页插槽。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh/index.js:1-2](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/index.js#L1-L2)

空标记入口。

```text
/** Package marker for the single-install Design System configuration bundle. */
export function apply() {}
```

**依据 2 · 源码核查**：[packages/dsh/package.json:26-45](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/package.json#L26-L45)

声明配置与工作区依赖。

<details>
<summary>查看原文（20行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "files": [
    "index.js",
    "cordis.patch.yml",
    "README.md",
    "LICENSE",
    "NOTICE",
    "THIRD_PARTY_NOTICES.md"
  ],
  "dependencies": {
    "dsh-design-core": "workspace:^",
    "dsh-design-knowledge-ladybug": "workspace:^",
    "dsh-design-panel": "workspace:^",
    "dsh-design-provider-web-app": "workspace:^",
    "dsh-design-studio-dsh": "workspace:^",
    "dsh-design-skills-web-app": "workspace:^"
```

</details>

**依据 3 · 源码核查**：[packages/dsh/cordis.patch.yml:1-9](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/cordis.patch.yml#L1-L9)

核心与知识服务。

```text
- insert:
    - id: dsh-design-core
      name: dsh-design-core
    - id: dsh-design-knowledge
      name: dsh-design-knowledge-ladybug/dsh
      config:
        writerAttempts: 16
        writerRetryMs: 5
        projectLockRetries: 8
```

**依据 4 · 源码核查**：[packages/dsh/cordis.patch.yml:18-24](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/cordis.patch.yml#L18-L24)

网页套件。

```text
    - id: dsh-design-provider-web-app
      name: dsh-design-provider-web-app
    - id: dsh-design-kit-web-app
      name: dsh-design-core/kit-loader
      config:
        packageName: dsh-design-skills-web-app
        discoveryRoots: []
```

**依据 5 · 源码核查**：[packages/dsh/cordis.patch.yml:31-49](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/cordis.patch.yml#L31-L49)

执行参数和面板。

<details>
<summary>查看原文（19行）</summary>

```text
    - id: dsh-design-execution
      name: dsh-design-core/execution
      config:
        producerMaxDepth: 4
        delegation:
          provider: dsh-design-file-worker
          maxDepth: 4
          maxTokens: 32768
          maxConcurrency: 4
        maxArtifactInputFiles: 64
        maxArtifactInputPathBytes: 512
        maxArtifactInputFileBytes: 262144
        maxArtifactInputTotalBytes: 2097152
    - id: dsh-design-panel-remote
      name: dsh-design-core/panel-remote
      config:
        maxBinaryArtifactBytes: 26214400
    - id: dsh-design-panel
      name: dsh-design-panel
```

</details>

**依据 6 · 源码核查**：[packages/panel/package.json:45-52](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/package.json#L45-L52)

网页声明。

```text
    "client": {
      "platform": "web",
      "inject": [
        "dsh-design-core",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-session",
        "@deepseek-ai/dsh-client-ui-tool",
```

**依据 7 · 源码核查**：[packages/panel/src/client/index.tsx:767-780](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/src/client/index.tsx#L767-L780)

命令通知与会话入口。

<details>
<summary>查看原文（14行）</summary>

```text
  commandEvents.on('command/executed', (_sessionId, name, result) => {
    if ((name !== 'yugoo' && name !== 'design') || result.text === undefined) return
    showDesignToast(result.text, result.kind)
  })
  // The official open-in-app entry uses order -10 in this same public slot.
  face.slots.inject('conversation.session.header.utilities', () => face.slots.register({
    name: 'conversation.session.header.utilities',
    id: 'design-toggle',
    order: -20,
  }, DesignToggle))
  face.slots.inject('tool.call.toolview', () => face.slots.register({
    name: 'tool.call.toolview',
    key: 'run_design_skill',
  }, DesignSkillToolView))
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 创作服务退出会恢复环境吗？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

创作入口先注册清理函数和生命周期监听，再处理目录。默认状态目录和工作目录分别位于宿主数据区。每次准备完成后重新检查是否已关闭，两处都就绪才挂载服务。若中途退出，关闭路径会尝试释放子服务并等待初始化结束，清理错误可以汇总。

这些操作处理服务生命周期，已创建的目录不会随启动失败自动回滚。团队试用前要明确由谁保管已有设计内容，失败后先检查目录和配置，再决定是否重试。卸载成功也不足以证明已有设计已迁移。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh/cordis.patch.yml:50-57](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/cordis.patch.yml#L50-L57)

配置挂载创作入口。

```text
    - id: dsh-design-studio
      name: dsh-design-studio-dsh
      config:
        followInstalledSources: true
    - id: dsh-design-studio-page
      name: dsh-design-studio-dsh/studio-page
    - id: dsh-design-studio-authoring
      name: dsh-design-studio-dsh/authoring-entry
```

**依据 2 · 源码核查**：[packages/studio-dsh/package.json:69-71](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/studio-dsh/package.json#L69-L71)

实际子路径。

```text
    "./authoring-entry": {
      "types": "./lib/authoring-entry.d.ts",
      "default": "./lib/authoring-entry.js"
```

**依据 3 · 源码核查**：[packages/studio-dsh/src/authoring-entry.ts:11-17](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/studio-dsh/src/authoring-entry.ts#L11-L17)

入口声明保留创建的目录。

```text
/**
 * Prepare private single-leaf roots, then mount the one existing Service.
 * Failed or interrupted initialization preserves already-created directories
 * and namespace metadata; no rollback or automatic retry is attempted.
 * Async keeps this plugin callback non-constructible for Cordis activation.
 */
export async function apply(ctx: Context, config: DshStudioAuthoringEntryConfig = {}): Promise<void> {
```

**依据 4 · 源码核查**：[packages/studio-dsh/src/authoring-entry.ts:23-42](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/studio-dsh/src/authoring-entry.ts#L23-L42)

清理和启动衔接。

<details>
<summary>查看原文（20行）</summary>

```text
    if (shutdown) return shutdown
    closed = true
    const completion = Promise.withResolvers<void>()
    shutdown = completion.promise
    void shutdown.catch(() => {})
    // Start child disposal synchronously, before joining bootstrap. The child
    // Service owns native admission and its raw Host initialization join.
    let stop: Promise<void> | undefined
    try { stop = child?.dispose() } catch (error) { stop = Promise.reject(error) }
    void Promise.allSettled([stop, initialization?.then(() => undefined, () => undefined)]).then(results => {
      const failures = results.filter((r): r is PromiseRejectedResult => r.status === 'rejected').map(r => r.reason)
      if (failures.length) throw new AggregateError(failures, 'Studio authoring entry cleanup failed')
    }).then(completion.resolve, completion.reject)
    return shutdown
  }
  // Registered before path resolution, queued work, directory I/O or Service init.
  ctx.effect(() => close, 'studio-authoring-entry')
  // Public disposal notification fires when uid is cleared, including while
  // LOADING would defer a status transition. Events start closing; cleanup joins.
  ctx.on('internal/plugin', fiber => { if (fiber === ctx.fiber && fiber.uid === null) void close() })
```

</details>

**依据 5 · 源码核查**：[packages/studio-dsh/src/authoring-entry.ts:45-66](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/studio-dsh/src/authoring-entry.ts#L45-L66)

路径和服务初始化。

<details>
<summary>查看原文（22行）</summary>

```text
  try {
    if (config === null || typeof config !== 'object' || Array.isArray(config)) throw new TypeError('Studio authoring entry requires a trusted configuration object')
    const roots = Object.freeze({
      stateRoot: config.stateRoot === undefined ? dshHomePath('yugoo-design-studio') : config.stateRoot,
      workspaceRoot: config.workspaceRoot === undefined ? dshHomePath('yugoo-design-studio-workspace') : config.workspaceRoot,
    })
    const active = () => { if (closed || ctx.fiber.uid === null) throw new Error('Studio authoring entry closed during initialization') }
    // Assign the original pending task before its first operation can run. It
    // never waits for close(), so shutdown can join it without a self-cycle.
    initialization = Promise.resolve().then(async () => {
      active()
      const stateRoot = await prepareStudioAuthoringDirectory(roots.stateRoot)
      active()
      const workspaceRoot = await prepareStudioAuthoringDirectory(roots.workspaceRoot)
      active()
      child = ctx.plugin(DshStudioAuthoringService, { stateRoot, workspaceRoot })
      await child
      active()
    })
  } catch (error) { initialization = Promise.reject(error) }
  void initialization.catch(() => {})
  return initialization
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 保存结果能证明工作者产物和设计质量吗？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

执行服务在有固定状态信息时投影执行证据。它把调用身份、宿主观察、是否接受发布和文件预算一并交给校验器。完成结果仍可将清晰度留为待评估，所以保存、来源和设计可用性需要分开判断。

核查委派产物时要匹配当前尝试和运行关系、确认路径进入被接受的状态，再从指定修订读取字节，比较长度与摘要。超出预算、文件不可读或内容已变化会形成未认证诊断。没有回执不能推断没有尝试；有回执也只说明对应文件和执行关系，不能代替设计评审。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh/cordis.patch.yml:31-43](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/cordis.patch.yml#L31-L43)

输入预算与委派参数。

<details>
<summary>查看原文（13行）</summary>

```text
    - id: dsh-design-execution
      name: dsh-design-core/execution
      config:
        producerMaxDepth: 4
        delegation:
          provider: dsh-design-file-worker
          maxDepth: 4
          maxTokens: 32768
          maxConcurrency: 4
        maxArtifactInputFiles: 64
        maxArtifactInputPathBytes: 512
        maxArtifactInputFileBytes: 262144
        maxArtifactInputTotalBytes: 2097152
```

</details>

**依据 2 · 源码核查**：[packages/core/package.json:46-48](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/package.json#L46-L48)

执行服务入口映射。

```text
    "./execution": {
      "types": "./lib/dsh-design-execution-plugin.d.ts",
      "default": "./lib/dsh-design-execution-plugin.js"
```

**依据 3 · 源码核查**：[packages/core/src/dsh-design-execution-plugin.ts:1515-1537](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/dsh-design-execution-plugin.ts#L1515-L1537)

生成追踪信息及待评估状态。

<details>
<summary>查看原文（23行）</summary>

```text
      const finish = async (result: RunDesignSkillResult, pin?: DesignExecutionPin): Promise<RunDesignSkillResult> => {
        if (pin !== undefined) {
          const execution = await projectDesignExecutionProvenance({
            pin,
            rootCallId: request.rootCallId,
            parentSessionId: String(request.agent.session.id),
            mode: skill.execution.mode === 'main' ? 'main' : 'subagent',
            observations: host.design.executionAttemptsFor(request.agent, String(project.projectId)),
            publicationAccepted: result.kind === 'completed' || (result.kind === 'await_user' && result.gate !== undefined),
            files: store,
            limits: {
              maxFileCount: config.maxArtifactInputFiles,
              maxFileBytes: config.maxArtifactInputFileBytes,
              maxTotalBytes: config.maxArtifactInputTotalBytes,
            },
            signal: request.signal,
          })
          result = Object.freeze({ ...result, execution })
        }
        if (result.kind !== 'completed') return result
        return Object.freeze({ ...result, clarity: Object.freeze({ status: 'pending' as const,
          summary: 'Design saved. The main Agent can assess this result through report_design_clarity; no second assessment Agent is required for completion.' }) })
      }
```

</details>

**依据 4 · 源码核查**：[packages/core/src/dsh-execution-provenance.ts:150-181](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/dsh-execution-provenance.ts#L150-L181)

按运行身份、路径、字节和摘要确认。

<details>
<summary>查看原文（32行）</summary>

```text
          || latestPath.get(receipt.path) !== last.attemptId
          || !history.some(row => row.phase === 'working' && row.runId === last.runId && row.parentRunId === last.parentRunId)
          || history.some(row => row.role !== 'worker' || row.artifactFile !== last.artifactFile
            || row.artifactId !== last.artifactId || row.artifactKind !== last.artifactKind
            || row.parentRunId !== last.parentRunId || (row.runId !== undefined && row.runId !== last.runId))
          || !(request.mode === 'main' ? last.parentRunId === request.parentSessionId : producerRunIds.includes(last.parentRunId))) {
          throw new Error('Worker identity, lifecycle, current attempt or Host receipt is not established')
        }
        if (!references.has(receipt.path)) throw new Error('Receipt path is not referenced by the accepted canonical state')
        const remainingBytes = request.limits.maxTotalBytes - totalBytes
        if (++fileCount > request.limits.maxFileCount || remainingBytes <= 0) throw new Error('Receipt verification exceeds the configured read budget')
        let bytes: Uint8Array | undefined
        try {
          // The original size permits an early metadata rejection, but is not the final artifact's capacity limit.
          bytes = await request.files.readBytesAt(pin.stateRevision, receipt.path, request.signal,
            Math.min(receipt.bytes, request.limits.maxFileBytes, remainingBytes))
        } catch (error) {
          if (!(error instanceof GitBlobSizeLimitError)) throw error
          if (error.size > request.limits.maxFileBytes) throw new GitBlobSizeLimitError(receipt.path, error.size, request.limits.maxFileBytes)
          if (error.size > remainingBytes) throw new Error('Receipt verification exceeds the configured read budget')
          throw new Error(INTEGRATED_BYTES_CHANGED)
        }
        if (bytes === undefined) throw new Error('Published artifact is unavailable')
        totalBytes += bytes.byteLength
        if (bytes.byteLength !== receipt.bytes
          || createHash('sha256').update(bytes).digest('hex') !== receipt.sha256) {
          throw new Error(INTEGRATED_BYTES_CHANGED)
        }
        receipts.push(Object.freeze({ attemptId: last.attemptId, runId: last.runId, parentRunId: last.parentRunId,
          artifactId: last.artifactId, path: receipt.path, sha256: receipt.sha256, bytes: receipt.bytes }))
      } catch (error) {
        diagnostics.push(`Worker attempt ${JSON.stringify(last.attemptId)} is not certified: ${error instanceof Error ? error.message : String(error)}`)
```

</details>

**依据 5 · 源码核查**：[packages/core/src/dsh-execution-provenance.ts:193-204](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/dsh-execution-provenance.ts#L193-L204)

区分缺少回执与未尝试。

<details>
<summary>查看原文（12行）</summary>

```text
function renderProvenanceFrame(provenance: DesignExecutionProvenance | undefined, previousCopy: boolean): string {
  const receipts = provenance?.integratedWorkerReceipts ?? []
  return [
    DESIGN_EXECUTION_PROVENANCE_HEADING,
    ...(provenance === undefined ? ['Unavailable for this result.'] : [JSON.stringify(provenance)]),
    receipts.length === 0
      ? previousCopy
        ? 'No verified integrated Worker completion receipt is available. Do not report Worker execution as successful; absence of a receipt does not establish whether a delegation call was attempted or rejected.'
        : 'Delegated Worker completion is unverified; this does not establish whether delegation was attempted or rejected, or whether Producer scripts or validation succeeded or failed.'
      : `Verified integrated Worker completion receipts: ${receipts.length}. Report only these exact attempts and paths as Worker-produced.`,
    previousCopy
      ? 'A published Bundle or a model-generated clarity summary does not prove that a Worker ran. Do not repeat execution or delegation claims from the design assessment; Host execution provenance takes precedence.'
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何用一次交接衡量整套装配价值？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

需要多人确认设计来源和变更的网页团队，可在空白测试项目中试交接一个页面。相比发送截图，团队能进一步查找保存状态、修订文件和委派关系。不过若只要一张草图，引入多包和持久目录未必划算。初次要核实制品和目录，运行中承担模型与文件资源，恢复时还要区分加载失败和来源未认证。

可把发布状态、已认证文件和人工评审三项分列，给评审者展示已保存未评估、超过读取预算、内容变更等案例。比较只看命令通知时的误通过数和复核工时，按验收合格页面计入模型费用。若分列没有减少误判，或工作量抵消价值，改用独立验收表。

#### 证据与依据

**依据 1 · 源码核查**：[packages/panel/src/client/index.tsx:767-770](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/src/client/index.tsx#L767-L770)

命令反馈的粒度。

```text
  commandEvents.on('command/executed', (_sessionId, name, result) => {
    if ((name !== 'yugoo' && name !== 'design') || result.text === undefined) return
    showDesignToast(result.text, result.kind)
  })
```

**依据 2 · 源码核查**：[packages/core/src/dsh-design-execution-plugin.ts:1534-1536](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/dsh-design-execution-plugin.ts#L1534-L1536)

完成后评估仍可待定。

```text
        if (result.kind !== 'completed') return result
        return Object.freeze({ ...result, clarity: Object.freeze({ status: 'pending' as const,
          summary: 'Design saved. The main Agent can assess this result through report_design_clarity; no second assessment Agent is required for completion.' }) })
```

**依据 3 · 源码核查**：[packages/core/src/dsh-execution-provenance.ts:158-170](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/dsh-execution-provenance.ts#L158-L170)

读取预算可能影响认证。

<details>
<summary>查看原文（13行）</summary>

```text
        if (!references.has(receipt.path)) throw new Error('Receipt path is not referenced by the accepted canonical state')
        const remainingBytes = request.limits.maxTotalBytes - totalBytes
        if (++fileCount > request.limits.maxFileCount || remainingBytes <= 0) throw new Error('Receipt verification exceeds the configured read budget')
        let bytes: Uint8Array | undefined
        try {
          // The original size permits an early metadata rejection, but is not the final artifact's capacity limit.
          bytes = await request.files.readBytesAt(pin.stateRevision, receipt.path, request.signal,
            Math.min(receipt.bytes, request.limits.maxFileBytes, remainingBytes))
        } catch (error) {
          if (!(error instanceof GitBlobSizeLimitError)) throw error
          if (error.size > request.limits.maxFileBytes) throw new GitBlobSizeLimitError(receipt.path, error.size, request.limits.maxFileBytes)
          if (error.size > remainingBytes) throw new Error('Receipt verification exceeds the configured read budget')
          throw new Error(INTEGRATED_BYTES_CHANGED)
```

</details>

#### 缺口

- 缺少真实团队评审及实际部署记录。
  **影响**：不能证明交接更快或成本更低。
  **进一步探讨**：在同一页面和验收标准下比较复核时间与错误通过率。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
