# Yugoo Design

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7cae8e9](https://github.com/alibaba-damo-academy/yugoo-design/tree/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh)

<!-- BEGIN META -->
[![GitHub ★ 137](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=137&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/alibaba-damo-academy/yugoo-design) [![npm 30d 1,432](https://img.shields.io/static/v1?label=npm+30d&message=1%2C432&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yugoo-design/dsh-design-system-dsh) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yugoo-design/dsh-design-system-dsh)
<!-- END META -->

> **功能**：为 DSH 组合设计面板、结构化知识和 Web 应用设计套件，支持会话内迭代。

> **亮点**：统一挂载设计套件，使面板改动可以作为项目差异交给会话。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：附加评估登记失败时，编辑和普通消息可能已经成功，需要分开核验。[Q03](#research-q03)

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
  - [Q01 · 在会话里改稿，比口述修改多留下什么？](#detail-section-11)
  - [Q02 · 空的 apply 为什么仍能组成插件？](#detail-section-12)
  - [Q03 · 提示保存凭据登记失败时需要重做修改吗？](#detail-section-13)
  - [Q04 · 试用前要准备哪些退路？](#detail-section-14)
  - [Q05 · 分开显示保存和登记能否减少重复提交？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复改动 Web 应用设计时，把字段差异交给下一轮会话。

口述变更后在独立设计文件手工对照。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 设计面板 | 编辑结构化状态 | 需客户端槽位 |
| 项目交接 | 发送差异 | 依赖会话绑定 |
| 知识记录 | 保存项目知识 | 依赖缓存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 核心服务 | 是 | 管理项目 | 无法注册呈现 |
| 会话持久化 | 远程保存需要 | 关联工程 | 停止提交 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者核对锁版本 | 保留原项目 |
| 编辑 | 设计者修改单个字段 | 检查项目归属 |
| 复核 | 重开核对差异 | 不明时回到副本 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 工作区副本 | 核配置 | 工时未知 |
| 持续 | 模型与存储 | 核对变更 | 账单未测 |
| 恢复 | 保留版本 | 查项目记录 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 交接 | 生成差异说明 | 实际遗漏率 |
| 评估 | 追加登记 | 失败后显示效果 |

> **思考**：附加评估登记失败时，编辑和普通消息可能已经成功，需要分开核验。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：统一挂载设计套件，使面板改动可以作为项目差异交给会话。[Q01](#research-q01) [Q02](#research-q02)

保存与评估的分离避免把附加失败归因给已完成编辑，但重开后的提示仍待验证。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

附加评估登记失败时，编辑和普通消息可能已经成功，需要分开核验。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用一个字段检验保存、重开与会话交接，无法核对项目归属就停止并恢复副本。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持装配与差异交接，未实测制品、保存或登记。

- 已检查：作者 README、包清单、源码路径 packages/dsh/README.md、packages/panel/src/client/index.tsx、packages/core/src/panel-remote.ts、packages/dsh/index.js、packages/dsh/package.json、packages/dsh/cordis.patch.yml、packages/core/src/index.ts、packages/core/src/design-service.ts、packages/provider-web-app/src/index.ts、packages/panel/package.json、packages/panel/tsdown.config.ts、packages/panel/src/host.ts、packages/knowledge-ladybug/src/dsh-plugin.ts 及固定范围 inventory；组件：packages/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：以组合清单和同仓面板保存为代表。未执行构建、项目写入、模型调用或 Studio 发布。
- 下一步：对照三种登记结果和用户的重试选择。[Q05](#research-q05)

**分析版本**

- **仓库**：[alibaba-damo-academy/yugoo-design](https://github.com/alibaba-damo-academy/yugoo-design)
- **版本号**：0.0.0（[固定提交 7cae8e9](https://github.com/alibaba-damo-academy/yugoo-design/tree/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11)）
- **版本日期**：2026-11-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分列检查点、消息和登记状态或能降低误重试，需对照确认。[Q05](#research-q05)

对照三种登记结果和用户的重试选择。[Q05](#research-q05)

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

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/alibaba-damo-academy/yugoo-design/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/alibaba-damo-academy/yugoo-design/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/alibaba-damo-academy/yugoo-design/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Yugoo 组合包能否让设计修改在对话和工程间可追溯？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在会话里改稿，比口述修改多留下什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

Web 应用设计者反复调整同一份需求时，口述改动还要人工把对话对应到工程版本。这里可以从当前会话提交结构化面板状态，宿主按实际选定项目记录设计变化，有新变化时向 Agent 注入差异说明。合格交接应能重新打开目标项目、确认字段并核对下一轮收到的差异。一次性讨论仍可用文本，无需承担完整设计套件的维护。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh/README.md:1-5](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/README.md#L1-L5)

作者定位可编辑面板与设计迭代。

```text
# Yugoo Design for DeepSeek Harness

Yugoo Design turns your DeepSeek Harness conversation into an interactive
workspace for ideation and design, with editable panels, structured knowledge
and guided iteration.
```

**依据 2 · 源码核查**：[packages/panel/src/client/index.tsx:614-619](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/src/client/index.tsx#L614-L619)

保存携带会话及表单状态。

```text
    savePanel: async (sessionId, skill, state, artifacts, eventId) => {
      const result = await timedRequest(sessionId, 'save-rpc', async () => unwrap('designPanel/savePanel',
        await face.remote.designPanel.savePanel(sessionId, skill, state, artifacts ?? [], eventId)))
      refreshPanelWorkspace(sessionId)
      return result
    },
```

**依据 3 · 源码核查**：[packages/core/src/panel-remote.ts:1030-1045](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/panel-remote.ts#L1030-L1045)

变更记录带项目和版本。

<details>
<summary>查看原文（16行）</summary>

```text
      let settledNewChange = false
      trace('publication-start')
      const result = await applyPanelEdit(store, { skill, state: prepared.state,
        ...(panelInput && Object.hasOwn(panelInput, 'before') ? { before: panelInput.before } : {}),
      }, async (event) => {
        trace('commit-accepted')
        this.design.assertProjectSelection(agent, project.projectId)
        const revision = await this.design.recordDesignChange(agent, project.projectId, {
          kit: kit.name,
          version: kit.version,
          skill,
          state: event.state,
          origin: 'panel',
          ...(event.commit === undefined ? {} : { commit: event.commit }),
          ...(typeof skillDef.metadata?.panelYaml === 'string' ? { panelYaml: skillDef.metadata.panelYaml } : {}),
          ...(typeof skillDef.metadata?.skillManifest === 'object' && skillDef.metadata.skillManifest !== null
```

</details>

**依据 4 · 源码核查**：[packages/core/src/panel-remote.ts:1075-1089](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/panel-remote.ts#L1075-L1089)

按新变化注入差异。

<details>
<summary>查看原文（15行）</summary>

```text
      trace('handoff-settled')
      const checkpoint = result.commit ?? priorHead
      if (settledNewChange) agent.inject(createYugooDesignMessage({
        content: [{ type: 'text', text: buildPanelSaveNote(skill, result.diff,
          result.diff.trim() === '' || checkpoint === undefined ? undefined : {
            projectId: project.projectId, assessedCheckpoint: checkpoint,
            selectionRevision: this.design.clarityInputForAgent?.(agent)?.selectionRevision,
            kitContentHash: projectKitContentHash(kit),
          }) }],
        notice: `design panel saved: ${skill}`,
      }))
      if (checkpoint !== undefined) assessmentReceipt = {
        project, kit, kitContentHash: projectKitContentHash(kit), eventId, commit: checkpoint,
        ...(result.commit === undefined ? {} : { returnedCommit: result.commit }), meaningful: result.diff.trim() !== '',
      }
```

</details>

#### 缺口

- 没有真实设计者对照记录。
  **影响**：无法证明减少需求遗漏。
  **进一步探讨**：同一组修改分别用文字和面板交接，比对字段。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 空的 apply 为什么仍能组成插件？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

当前子包的 JavaScript 入口只是标记。实际补丁直接装入工作区中的核心服务、知识模块、Web App 提供方与套件加载器、执行器、面板和 Studio。核心依赖子进程、系统提示和工具服务，提供方将呈现注册到 design。面板服务端负责资源路径，浏览器构建入口向会话槽位注册界面；远程保存另需会话和持久化服务。只拿到标记文件不足以装配这些能力。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh/index.js:1-2](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/index.js#L1-L2)

标记函数。

```text
/** Package marker for the single-install Design System configuration bundle. */
export function apply() {}
```

**依据 2 · 源码核查**：[packages/dsh/package.json:22-46](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/package.json#L22-L46)

生成配置依赖同仓模块。

<details>
<summary>查看原文（25行）</summary>

```text
  "exports": {
    ".": "./index.js",
    "./package.json": "./package.json"
  },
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
  }
```

</details>

**依据 3 · 源码核查**：[packages/dsh/cordis.patch.yml:1-25](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/cordis.patch.yml#L1-L25)

注册核心、知识和套件。

<details>
<summary>查看原文（25行）</summary>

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
        projectLockMinTimeoutMs: 25
        projectLockStaleMs: 10000
        maxQueryLimit: 1000
        maxFilterValues: 64
        maxTextBytes: 16384
        maxImpactDepth: 8
        maxImpactSeeds: 128
        maxArchiveRecords: 100000
    - id: dsh-design-provider-web-app
      name: dsh-design-provider-web-app
    - id: dsh-design-kit-web-app
      name: dsh-design-core/kit-loader
      config:
        packageName: dsh-design-skills-web-app
        discoveryRoots: []
    - id: dsh-design-advisory-scheduler
```

</details>

**依据 4 · 源码核查**：[packages/dsh/cordis.patch.yml:31-57](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/cordis.patch.yml#L31-L57)

执行与面板配置。

<details>
<summary>查看原文（27行）</summary>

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
    - id: dsh-design-studio
      name: dsh-design-studio-dsh
      config:
        followInstalledSources: true
    - id: dsh-design-studio-page
      name: dsh-design-studio-dsh/studio-page
    - id: dsh-design-studio-authoring
      name: dsh-design-studio-dsh/authoring-entry
```

</details>

**依据 5 · 源码核查**：[packages/core/src/index.ts:10-17](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/index.ts#L10-L17)

重导出核心服务。

```text
export {
  default,
  type DesignServiceConfig,
  type DesignWorkspaceChange,
  type DesignWorkspaceChangeListener,
  type DesignAdvisoryActionClaimRequest,
  type DesignAdvisoryActionClaimResult,
} from './design-service.ts'
```

**依据 6 · 源码核查**：[packages/core/src/design-service.ts:277-280](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/design-service.ts#L277-L280)

硬依赖。

```text
export default class DesignService extends Service {
  /** Hard dependencies supplied by the unmodified DSH plugin host. */
  static inject = ['subprocess', 'systemPrompt', 'tools']

```

**依据 7 · 源码核查**：[packages/provider-web-app/src/index.ts:66-79](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/provider-web-app/src/index.ts#L66-L79)

向设计服务注册贡献。

<details>
<summary>查看原文（14行）</summary>

```text
export const name = 'dsh-design-provider-web-app'
export const inject = ['design']
export type Config = Record<string, never>

/** Register native presentation contributions; Bundle logic stays in the Kit. */
export async function apply(ctx: Context, _config: Config = {}): Promise<void> {
  attachPackagedCssAssetRoutes(ctx, fileURLToPath(new URL('.', import.meta.url)), [
    '/design-system-assets/dsh-design-provider-web-app-client/',
  ])
  const design = (ctx as unknown as { design: DesignService }).design
  for (const contribution of createWebAppBundleContributions()) {
    ctx.effect(() => design.registerBundleContribution(contribution))
  }
}
```

</details>

**依据 8 · 源码核查**：[packages/panel/package.json:22-33](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/package.json#L22-L33)

面板双端出口。

<details>
<summary>查看原文（12行）</summary>

```text
    },
    ".": {
      "types": "./lib/host.d.ts",
      "default": "./lib/host.js"
    },
    "./ui": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "default": "./lib/client.js"
    },
```

</details>

**依据 9 · 源码核查**：[packages/panel/tsdown.config.ts:44-46](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/tsdown.config.ts#L44-L46)

宿主入口。

```text
  {
    entry: ['src/host.ts', 'src/index.ts', 'src/client-api.ts'],
    outDir: 'lib',
```

**依据 10 · 源码核查**：[packages/panel/tsdown.config.ts:104-107](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/tsdown.config.ts#L104-L107)

客户端入口。

```text
  {
    entry: { client: 'src/client/index.tsx' },
    outDir: 'lib',
    format: 'cjs',
```

**依据 11 · 源码核查**：[packages/panel/src/host.ts:9-15](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/src/host.ts#L9-L15)

绑定样式资源。

```text
export function apply(ctx: Context): void {
  attachPackagedCssAssetRoutes(ctx, fileURLToPath(new URL('.', import.meta.url)), [
    '/design-system-assets/dsh-design-panel-renderer/',
    '/design-system-assets/dsh-design-panel-client/',
    '/design-system-assets/dsh-design-panel-sample-preview/',
  ])
}
```

**依据 12 · 源码核查**：[packages/panel/src/client/index.tsx:772-802](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/src/client/index.tsx#L772-L802)

会话及输入槽位。

<details>
<summary>查看原文（31行）</summary>

```text
  face.slots.inject('conversation.session.header.utilities', () => face.slots.register({
    name: 'conversation.session.header.utilities',
    id: 'design-toggle',
    order: -20,
  }, DesignToggle))
  face.slots.inject('tool.call.toolview', () => face.slots.register({
    name: 'tool.call.toolview',
    key: 'run_design_skill',
  }, DesignSkillToolView))
  face.slots.inject('sidebar.footer.action', () => face.slots.register({
    name: 'sidebar.footer.action',
    id: 'design-sidebar-actions',
    order: 90,
  }, DesignSidebarActionsHost))
  face.slots.inject('conversation.input.left', () => face.slots.register({
    name: 'conversation.input.left',
    id: 'design-advisory-entry',
    order: 90,
  }, AdvisoryComposerEntry))
  face.slots.inject('conversation.input.dock', () => face.slots.register({
    name: 'conversation.input.dock',
    id: 'design-advisories',
    order: 20,
  }, AdvisoryComposerInbox))
  face.slots.inject('conversation.input.dock', () => face.slots.register({
    name: 'conversation.input.dock',
    id: 'design-continuation',
    order: 30,
  }, DesignContinuationHost))
  face.slots.inject('shell.overlay', () => face.slots.register({
    name: 'shell.overlay',
```

</details>

**依据 13 · 源码核查**：[packages/core/src/panel-remote.ts:345-345](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/panel-remote.ts#L345-L345)

远程服务依赖。

```text
  static inject = ['design', 'sessions', 'sessionPersistence']
```

#### 缺口

- 未核实发布制品及工作区版本解析。
  **影响**：无法确认给定宿主可同时装入所有模块。
  **进一步探讨**：比对锁文件与三个实际服务的加载记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 提示保存凭据登记失败时需要重做修改吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

先核对实际工程。客户端等待保存接口返回再刷新。宿主处理编辑时检查所选项目，记录变化和可能的提交编号。没有新提交时仍可能沿用先前检查点。随后发送提示依赖会话绑定，普通消息成功之后才尝试附加评估凭据。凭据登记失败会记录警告，当前会话还可能出现提示。此时重新提交整个编辑会混淆实际状态。可复用的是把核心保存与可选分析分开处理，跨宿主迁移需保留项目、请求和检查点对应关系。

#### 证据与依据

**依据 1 · 源码核查**：[packages/core/src/panel-remote.ts:1032-1043](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/panel-remote.ts#L1032-L1043)

核验项目并写入变更。

<details>
<summary>查看原文（12行）</summary>

```text
      const result = await applyPanelEdit(store, { skill, state: prepared.state,
        ...(panelInput && Object.hasOwn(panelInput, 'before') ? { before: panelInput.before } : {}),
      }, async (event) => {
        trace('commit-accepted')
        this.design.assertProjectSelection(agent, project.projectId)
        const revision = await this.design.recordDesignChange(agent, project.projectId, {
          kit: kit.name,
          version: kit.version,
          skill,
          state: event.state,
          origin: 'panel',
          ...(event.commit === undefined ? {} : { commit: event.commit }),
```

</details>

**依据 2 · 源码核查**：[packages/core/src/panel-remote.ts:1075-1093](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/panel-remote.ts#L1075-L1093)

返回值可无新提交，凭据另行处理。

<details>
<summary>查看原文（19行）</summary>

```text
      trace('handoff-settled')
      const checkpoint = result.commit ?? priorHead
      if (settledNewChange) agent.inject(createYugooDesignMessage({
        content: [{ type: 'text', text: buildPanelSaveNote(skill, result.diff,
          result.diff.trim() === '' || checkpoint === undefined ? undefined : {
            projectId: project.projectId, assessedCheckpoint: checkpoint,
            selectionRevision: this.design.clarityInputForAgent?.(agent)?.selectionRevision,
            kitContentHash: projectKitContentHash(kit),
          }) }],
        notice: `design panel saved: ${skill}`,
      }))
      if (checkpoint !== undefined) assessmentReceipt = {
        project, kit, kitContentHash: projectKitContentHash(kit), eventId, commit: checkpoint,
        ...(result.commit === undefined ? {} : { returnedCommit: result.commit }), meaningful: result.diff.trim() !== '',
      }
      return result.commit === undefined ? {} : { commit: result.commit }
    }, () => trace('mutation-entered'), scopeId)
    // Record receipt only after the whole mutation/gate transaction succeeded.
    // Optional analysis must never turn an already durable save into failure.
```

</details>

**依据 3 · 源码核查**：[packages/panel/src/client/index.tsx:656-677](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/src/client/index.tsx#L656-L677)

绑定缺失和普通消息成功后的附加登记失败。

<details>
<summary>查看原文（22行）</summary>

```text
    sendPrompt: async (sessionId, text, requestId, saved) => {
      const binding = face.sessions.binding(sessionId)
      if (binding === undefined) throw new Error(`design panel: no session binding for "${sessionId}"`)
      const session = binding.session as unknown as PanelPromptSession<RemoteResult<{ accepted: true }>>
      await timedRequest(sessionId, 'queue-prompt', async () => unwrap('session.prompt',
        await submitDesignPanelPrompt(session, text, requestId, saved?.length ? id => {
          // The ordinary prompt already succeeded. This metadata-only RPC may
          // validate legacy receipt metadata; main-turn reporting owns scoring.
          void Promise.resolve().then(() => face.remote.designPanel.admitSavedAssessment(sessionId, { requestId: id, saves: saved }))
            .then(result => unwrap('designPanel/admitSavedAssessment', result))
            .then(result => {
              if (result.status === 'unavailable') throw new Error('Saved-checkpoint receipt registration is unavailable.')
            }).catch((error: unknown) => {
              // The save and ordinary message already succeeded. Do not label
              // either failed, or silently pretend assessment has started.
              if (currentDockSession() === sessionId) showDesignToast(currentLanguage() === 'zh_CN'
                ? '设计已保存，消息已发送；保存凭据未能登记。'
                : 'Design saved and message sent; save receipts could not be registered.', 'error')
              try { ctx.logger.warn(`design panel assessment admission: ${(error instanceof Error ? error.message : String(error)).slice(0, 1000)}`) } catch { /* Diagnostics cannot undo admission. */ }
            }).finally(() => { refreshPanelWorkspace(sessionId) })
        } : undefined)))
    },
```

</details>

#### 缺口

- 未模拟切换会话和登记中断。
  **影响**：不能保证所有用户看到同一错误反馈。
  **进一步探讨**：在测试工程中分别观察重载、消息和登记记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 试用前要准备哪些退路？

**研究主题**：效果与总成本、采用判断

#### 完整回答

只在可丢弃的配置和独立副本上核对组件版本，保留原项目与模型设置。先修改一个字段，重开项目比对，并核对会话差异。知识模块能把记录持久化到项目，缓存未打开时会拒绝保存，停用插件不会自动恢复文件。首次需核对多包版本和宿主批准，持续要维护项目副本、模型调用和存储，异常时按版本恢复。按每次字段正确且能追溯的交接记录费用和人工时间，无法确认落盘时停止并回原项目。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh/README.md:13-18](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/dsh/README.md#L13-L18)

作者建议锁定版本并核对激活。

````text
Reuse a matching installation; otherwise use my requested version or resolve latest once to an exact stable npm release. If latest is a prerelease, report and stop. Run pnpm add --save-exact yugoo-design@<exact-version> in a persistent version directory outside my projects and host profile, preparing compatible Node/pnpm only if missing.
Run pnpm exec yugoo-design install --host dsh there and execute its returned native plugin_manager call in this conversation. DSH handles the current profile, package checks, configuration and activation; do not build a host fingerprint/configuration file.
Keep my projects, Studio content and model/search settings. Follow the host approval and any required restart step, confirm the loaded version in Plugins, and invoke /yugoo. Give me one first-project request using Web App Kit; do not create a project during installation.
```

The same `yugoo-design` product connects to the native DSH integration; you do not select its internal modules. See the [DSH installation and recovery guide](../companion/HOSTS.md#install-or-update-deepseek-harness) for additional setup and update details.
````

**依据 2 · 源码核查**：[packages/knowledge-ladybug/src/dsh-plugin.ts:72-82](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/knowledge-ladybug/src/dsh-plugin.ts#L72-L82)

缓存未打开时报错，保存可提交项目记录。

<details>
<summary>查看原文（11行）</summary>

```text
  const unregister = design.registerDesignKnowledgeRuntime({
    persistProjectRecords: async projectId => {
      const provider = providers.get(projectId)
      if (!provider) throw new Error('Knowledge project cache is not open')
      const projectRoot = await design.knowledgeProjectRoot(projectId)
      await saveDesignKnowledgeRecords({
        projectRoot, projectId, service: provider, cache: provider,
        publication: await readDesignKnowledgePublication(provider),
        persist: paths => commitDesignProjectRecords({ projectRoot, paths, message: 'design(knowledge): save project records' }),
      })
    },
```

</details>

**依据 3 · 源码核查**：[packages/core/src/panel-remote.ts:1035-1043](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/core/src/panel-remote.ts#L1035-L1043)

工程变更归属。

```text
        trace('commit-accepted')
        this.design.assertProjectSelection(agent, project.projectId)
        const revision = await this.design.recordDesignChange(agent, project.projectId, {
          kit: kit.name,
          version: kit.version,
          skill,
          state: event.state,
          origin: 'panel',
          ...(event.commit === undefined ? {} : { commit: event.commit }),
```

#### 缺口

- 没有部署费用和恢复实验。
  **影响**：不能推断整套工具的维护回报。
  **进一步探讨**：按独立副本记录安装、重载及回退工时。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 分开显示保存和登记能否减少重复提交？

**研究主题**：新假设与验证

#### 完整回答

设想将项目检查点、消息和评估登记分成三项可回查状态，补充当前会话弹出的提醒。对照正常、切换会话和登记失败三组模拟记录，观察误重提次数和核查时间，若重复率不降或检查更慢即放弃。该改进尚未验证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/panel/src/client/index.tsx:664-675](https://github.com/alibaba-damo-academy/yugoo-design/blob/7cae8e9a0cc65e62b2c15349a5e69c7a93583e11/packages/panel/src/client/index.tsx#L664-L675)

附加失败通知依赖当前会话。

<details>
<summary>查看原文（12行）</summary>

```text
          void Promise.resolve().then(() => face.remote.designPanel.admitSavedAssessment(sessionId, { requestId: id, saves: saved }))
            .then(result => unwrap('designPanel/admitSavedAssessment', result))
            .then(result => {
              if (result.status === 'unavailable') throw new Error('Saved-checkpoint receipt registration is unavailable.')
            }).catch((error: unknown) => {
              // The save and ordinary message already succeeded. Do not label
              // either failed, or silently pretend assessment has started.
              if (currentDockSession() === sessionId) showDesignToast(currentLanguage() === 'zh_CN'
                ? '设计已保存，消息已发送；保存凭据未能登记。'
                : 'Design saved and message sent; save receipts could not be registered.', 'error')
              try { ctx.logger.warn(`design panel assessment admission: ${(error instanceof Error ? error.message : String(error)).slice(0, 1000)}`) } catch { /* Diagnostics cannot undo admission. */ }
            }).finally(() => { refreshPanelWorkspace(sessionId) })
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
