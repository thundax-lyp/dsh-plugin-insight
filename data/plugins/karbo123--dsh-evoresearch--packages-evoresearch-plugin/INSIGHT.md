# EvoResearch DSH 插件

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[7453572](https://github.com/Karbo123/DSH-EvoResearch/tree/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Karbo123/DSH-EvoResearch)
<!-- END META -->

> **功能**：为 DSH 提供科研工作区、实验进程与账本、科研笔记和记忆，并带可单独启用的 Web 扩展。

> **亮点**：在同一实验目录约定下组织引用资料、自由格式笔记和工件，并把宿主进程状态及阶段记录挂在一起方便追溯。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：账本的解释器字段不能固定实际子进程环境，成功进程状态也不校验产物；阶段可以在 Git 留痕失败时完成。每一层都要检查自己的材料。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 科研人员每次改变一个参数后，插件能帮助保留哪些原始材料？](#detail-section-11)
  - [Q02 · 加载宿主插件是否也会出现 Web 面板或得到完整桌面工作台？](#detail-section-12)
  - [Q03 · 一次实验从接受到退出经历哪些状态，解释器字段能不能固定运行环境？](#detail-section-13)
  - [Q04 · 阶段完成、Git 记录和实验结论之间能否互相代替？](#detail-section-14)
  - [Q05 · 最小试用如何判断价值，并在状态对不上时退回已有流程？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在本地项目反复运行可独立检查的小型实验时，研究人员要从某次参数变更追到笔记、运行和结果文件。[Q01](#research-q01)

普通版本库加脚本、日志和 Markdown 已能留存输入及结果。插件把散落材料关联到实验目录与阶段，但仍依赖既有研究方法验证数据。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 实验目录及笔记 | 存储过程解释和工件地址 | 引用导入不复制原件 |
| 实验进程 | 启动本地工作及留存日志 | 依赖实际 shell、解释器和命令；进程退出需独立检查结果 |
| 回合及 Git 留痕 | 保存阶段文本及尝试版本 | 回合成功不保证快照成功 |
| 可选 Web 面板 | 从宿主界面查看研究入口 | 独立客户端默认关闭，需官方槽位 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 服务、Node 与可写数据根 | 宿主必需 | 加载包、注册服务并保存状态 | 启动或数据记录无法完成 |
| 已启用 Web 客户端及官方 slots | 仅此包 Web 扩展 | 显示侧栏、面板和会话提示 | 客户端默认不显示 |
| 本地 shell、所需解释器与工具依赖 | 仅相应实验执行 | 运行研究者指定的本地程序 | 失败或环境不可复现 |
| Git | 仅独立试验版本账本等操作 | 保存各次尝试的快照 | Git 留痕可能缺失 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 在可丢弃项目核对宿主版本及数据根 | 应能读回实验条目，避免触及已有数据 |
| 试验 | 获准后用小样本核对实际环境和日志 | 独立确认过程退出、文件是否齐全 |
| 复盘 | 检查阶段文本与 Git 及产物 | 有缺口则停止把阶段写成结论，保存必要件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Node、解释器与依赖资源未测 | 核对宿主、项目、权限和数据根 | 宿主启动与实验运行分别准备 |
| 持续 | Git、日志及产物占用未测 | 验证依赖、账本与实际结果 | 需要核对提交数据范围 |
| 故障或退出 | 重跑开销未知 | 独立检查进程状态与备份 | 保留已有脚本和手工记录可回退 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 关联项目材料 | 目录、笔记、产物入口 | 是否提高独立重现效率 |
| 执行跟踪 | shell 进程、日志和终态记录 | 真实宿主中的停止与恢复表现 |
| 实验审阅 | 阶段文件和 Git 快照 | 是否可减少科研结果误判 |

> **思考**：账本的解释器字段不能固定实际子进程环境，成功进程状态也不校验产物；阶段可以在 Git 留痕失败时完成。每一层都要检查自己的材料。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在同一实验目录约定下组织引用资料、自由格式笔记和工件，并把宿主进程状态及阶段记录挂在一起方便追溯。[Q01](#research-q01) [Q03](#research-q03)

进程结束后等待日志流终止再尝试落终态，回合状态与 Git 留痕则独立推进。两层行为都保留部分失败可能，实际复盘需联读。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

账本的解释器字段不能固定实际子进程环境，成功进程状态也不校验产物；阶段可以在 Git 留痕失败时完成。每一层都要检查自己的材料。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先核对固定 DSH、数据根和当前可见入口，只观察可丢弃的本地样本。目录、日志、阶段和产物对不上时停用试验操作，保留原始脚本与 Markdown 记录。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定子包的宿主、可选 Web、试验处理和典型测试定义。未执行目标代码、安装、真实宿主验收或真实科研实验。

- 已检查：作者 README、包清单、源码路径 README.md、packages/evoresearch-plugin/src/host/experiment-workspace.ts、packages/evoresearch-plugin/package.json、packages/evoresearch-plugin/cordis.patch.yml、packages/evoresearch-plugin/src/host/index.ts、packages/evoresearch-plugin/src/client/index.ts、package.json、packages/evoresearch-plugin/src/host/api.ts、packages/evoresearch-plugin/src/host/experiment-process.ts、packages/evoresearch-plugin/test/experiment-process.test.ts、packages/evoresearch-plugin/src/host/experiment-rounds.ts、packages/evoresearch-plugin/src/host/experiment-ledger.ts 及固定范围 inventory；组件：packages/evoresearch-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核查固定插件子包中与工作区、进程、账本和界面加载相关的代表性调用。自定义应用、桌面包装、联网资料检索效果和多智能体产出未独立验收。
- 下一步：用非敏感、可丢弃样本同条件对照手工和插件管理，验证实际解释器、退出状态、文件、命令与研究结果的关联。[Q05](#research-q05)

**分析版本**

- **仓库**：[Karbo123/DSH-EvoResearch](https://github.com/Karbo123/DSH-EvoResearch)
- **版本号**：0.1.0-rc.1（[固定提交 7453572](https://github.com/Karbo123/DSH-EvoResearch/tree/7453572a3a03be08dfb681e609bce8f4faca0698)）
- **版本日期**：2026-09-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可另设一份能回读的产物和环境摘要，与既有进程、阶段与 Git 记录对照，检验能否减少把流程状态误认成结果的情况。[Q05](#research-q05)

用非敏感、可丢弃样本同条件对照手工和插件管理，验证实际解释器、退出状态、文件、命令与研究结果的关联。[Q05](#research-q05)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 95 | 44009 | 34368 | 6869 | — |
| .ts | test | 49 | 13495 | 11393 | 1262 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Karbo123/DSH-EvoResearch/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Karbo123/DSH-EvoResearch/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Karbo123/DSH-EvoResearch/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何在固定 DSH 子包中将实验目录、执行记录和真实可复核结果联系起来，哪些能力仍需独立核验？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 科研人员每次改变一个参数后，插件能帮助保留哪些原始材料？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适用对象是反复在本地项目运行小型可重复实验、靠手工目录、终端和笔记拼接过程的研究者。固定子包可创建实验目录和自由文本 LAB_NOTE，也可登记已有来源路径，必要时复制一份。默认引用导入不会把原件复制成本地副本，原位置后续移动、变化或失去访问权时需要独立补全。产物视图列举实验目录约定的 artifacts 子目录，缺目录会给空树。相比单存脚本和讨论，增量在于让笔记、运行和工件拥有共同实验目录约定与入口。研究者仍需核对输入数据和脚本版本、结果文件以及自己的指标，既不能从目录空白推断未执行，也不能以目录存在视为结果有效。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:31-52](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/README.md#L31-L52)

作者描述科研材料分散的问题和实验控制台用法。

<details>
<summary>查看原文（22行）</summary>

```text
> 🔁 **上周问过的问题，今天又得从头解释一遍** —— 对话一关，上下文全丢
>
> 📂 **文献散在文件夹里，笔记散在 5 个 App 里，实验结果散在终端里**
>
> 🧪 **实验跑了几十轮，哪轮改了什么、为什么改，再也说不清了**
>
> 🧵 **一个复杂课题想并行推进多条思路，普通聊天窗口根本撑不住**

**EvoResearch 就是为解决这些而生的。** 它是一个懂科研的本地智能体工作台——
你的对话、文献、项目文件、实验记录和长期记忆全部连成一体，
让每一次提问都沿着清晰的研究脉络继续下去，而不是从零开始。

## 🚀 为什么是 EvoResearch？

| | 能力 | 对你意味着什么 |
|---|---|---|
| 🧠 | **科研记忆** | 重要结论、研究笔记自动沉淀，下次对话随取随用——不再重复自我介绍 |
| 🕸️ | **Chat Graph 分支探索** | 从任意消息分叉出不同假设路线，并行推进、随时回溯关键节点 |
| 📁 | **项目工作区与官方引用** | 文献、代码、数据集中一处；输入 `@` 可引用工作区文件或历史会话，由 DSH 官方引用链按需读取或生成可追溯快照 |
| 🧪 | **实验控制台** | 账本 + 回合 + 日报：每轮实验做了什么、为什么做，全程留痕可回放 |
| 👥 | **多智能体协作** | 规划、调研、编码、分析、写作等科研角色组队干活，你是 PI |
| ⏰ | **定时研究任务** | 让文献追踪、进展汇总每天自动运行，成果送回你的对话 |
```

</details>

**依据 2 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-workspace.ts:232-260](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-workspace.ts#L232-L260)

建立实验目录、笔记；重建路径有显式覆写条件。

<details>
<summary>查看原文（29行）</summary>

```text
   * 在项目下创建实验目录：<project>/experiments/<slug>/ + 自由格式 LAB_NOTE.md。
   * 不创建 phase-0、不写 manifest、不要求任何表单字段。
   * @param project 项目名 或 项目目录绝对路径（须已存在）。
   * @param name 实验显示名（用于 slug 与笔记模板标题）。
   * @param opts.overwrite=true 时覆盖同名实验（删除重建，同时删除对应账本）。
   */
  createWorkspace(project: string, name: string, opts?: { overwrite?: boolean }): ExperimentWorkspaceInfo {
    const ws = this.resolveProject(project)
    const root = path.join(ws, EXP_DIR_NAME)
    fs.mkdirSync(root, { recursive: true })
    const trimmed = String(name ?? '').trim()
    if (trimmed === '') throw new Error('实验名称不能为空')
    const baseSlug = this.slugify(trimmed)
    const targetDir = path.join(root, baseSlug)
    if (fs.existsSync(targetDir)) {
      if (opts?.overwrite !== true) throw new Error(`实验已存在: ${baseSlug}`)
      // 覆盖并重建：删除实验目录及对应账本（A.5 纪律 6）
      fs.rmSync(targetDir, { recursive: true, force: true })
      // 账本键解析单点收敛（与 ExperimentLedgerService.repoDir 同源，含碰撞消解）
      const sanitized = resolveLedgerDirKey(this.config.dataRoot, projectNameFromWorkspace(this.config.dataRoot, this.assertWorkspace(ws)) ?? path.basename(ws))
      const ledgerRepo = path.join(this.config.dataRoot, 'plugins', 'ledgers', sanitized, `${baseSlug}.git`)
      try { fs.rmSync(ledgerRepo, { recursive: true, force: true }) } catch { /* best effort */ }
    }
    const slug = baseSlug
    const dir = path.join(root, slug)
    fs.mkdirSync(dir, { recursive: true })
    const note = path.join(dir, NOTE_NAME)
    if (!fs.existsSync(note)) fs.writeFileSync(note, noteTemplate(trimmed), 'utf8')
    return this.infoOf(dir, slug)
```

</details>

**依据 3 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-workspace.ts:273-290](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-workspace.ts#L273-L290)

引用是默认模式；复制和记录源路径有独立分支。

<details>
<summary>查看原文（18行）</summary>

```text
    if (!fs.existsSync(source) || !fs.statSync(source).isDirectory()) {
      throw new Error(`源目录不存在或不是文件夹: ${sourceDir}`)
    }
    // 自引用/嵌套防护：项目根、实验视图内、项目数据目录内均拒绝
    if (normPath(source) === normPath(ws)) throw new Error('不能把项目根目录本身作为实验导入')
    if (isInside(source, root)) throw new Error(`源目录已在实验视图内: ${source}`)
    if (isInside(source, path.join(ws, '.evoresearch-data'))) throw new Error(`源目录位于项目数据目录内: ${source}`)
    fs.mkdirSync(root, { recursive: true })
    const base = typeof opts?.name === 'string' && opts.name.trim() !== '' ? opts.name.trim() : path.basename(source)
    const slug = this.uniqueSlug(root, this.slugify(base))
    const dir = path.join(root, slug)
    fs.mkdirSync(dir, { recursive: true })
    const mode: 'reference' | 'copy' = opts?.copy === true ? 'copy' : 'reference'
    if (mode === 'copy') copyTree(source, dir)
    this.writeSidecar(dir, { sourcePath: source, mode, importedAt: Date.now() })
    const note = path.join(dir, NOTE_NAME)
    if (!fs.existsSync(note)) fs.writeFileSync(note, importNoteTemplate(base, source, mode), 'utf8')
    return this.infoOf(dir, slug)
```

</details>

**依据 4 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-workspace.ts:406-418](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-workspace.ts#L406-L418)

产物视图只列约定目录的文件。

<details>
<summary>查看原文（13行）</summary>

```text
  /**
   * 列出实验产物目录 artifacts/ 的树（EXP-09；目录不存在时 exists=false 空树）。
   * 脚本/Agent 把图表、模型、结果文件写进 artifacts/ 后即可在实验视图展示。
   */
  artifacts(workspaceDir: string, slug: string): { dir: string; exists: boolean; entries: ExperimentWorkspaceEntry[]; dirs: number; files: number; totalBytes: number } {
    const detail = this.listDetail(workspaceDir, slug)
    const dir = path.join(detail.dir, ARTIFACTS_DIR_NAME)
    if (!fs.existsSync(dir) || !fs.statSync(dir).isDirectory()) {
      return { dir, exists: false, entries: [], dirs: 0, files: 0, totalBytes: 0 }
    }
    const state = { items: 0, dirs: 0, files: 0, bytes: 0, truncated: false }
    const entries = walkTree(dir, dir, TREE_MAX_DEPTH, TREE_MAX_ITEMS, state)
    return { dir, exists: true, entries, dirs: state.dirs, files: state.files, totalBytes: state.bytes }
```

</details>

#### 缺口

- 未以代表性研究任务验证人工整理成本
  **影响**：不能断言能节省多少时间或涵盖所有实验文件
  **进一步探讨**：在可丢弃项目对照整理时间、遗漏件数与对目录的独立核对

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 加载宿主插件是否也会出现 Web 面板或得到完整桌面工作台？

**研究主题**：依赖、兼容与流程、功能与机制

#### 完整回答

固定身份是 @evoresearch/dsh-plugin 子包。它的 profile 补丁插入宿主导出，宿主启动时解析数据根并运行旧数据迁移检查，然后构造工作区、实验、账本等服务，注册 Remote API、命令和有宿主支持时的提问工具。Web 客户端是同包的另一个导出与补丁行，默认关闭；其 apply 进一步查找官方 slots 服务，只有相应前端具备槽位且组件启用，才有侧栏、overlay 和输入区提示。完整 EvoResearch 界面位于另一个 workspace 包，根构建脚本也分别构建两者。宿主能注册接口只能说明入口就绪，不能证明用户在默认 DSH Web 看到此界面，也不能把桌面端运行情况映射到子包。

#### 证据与依据

**依据 1 · 源码核查**：[packages/evoresearch-plugin/package.json:8-44](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/package.json#L8-L44)

独立导出及 Web 客户端、补丁和构建声明。

<details>
<summary>查看原文（37行）</summary>

```text
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./host": {
      "types": "./lib/types/host/index.d.ts",
      "default": "./lib/host/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client/index.js"
    },
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "cordis.patch.yml",
    "README.md"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-api-remotes"
      ],
      "platform": "web"
    }
  },
  "scripts": {
    "build": "tsc -p tsconfig.json && tsc -p tsconfig.client.json && node ../../scripts/build-client.mjs",
    "typecheck": "tsc --noEmit -p tsconfig.json && tsc --noEmit -p tsconfig.client.json",
```

</details>

**依据 2 · 源码核查**：[packages/evoresearch-plugin/cordis.patch.yml:10-21](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/cordis.patch.yml#L10-L21)

宿主与 Web 组成分开，后者默认禁用。

<details>
<summary>查看原文（12行）</summary>

```text
- insert:
    - id: evoresearch-host
      name: '@evoresearch/dsh-plugin/host'

    # client 行指向包的 node half（根导出）；浏览器 half 由 dsh-client-modules
    # 经 package.json 的 dsh.client 声明读取 exports["./client"]。
    # 注意：EvoResearch 自定义表面（@evoresearch/dsh-app）下官方 ui-* 外壳
    # 不加载，本行的 slot UI（sidebar.footer.action 等）没有宿主 slot，
    # 因此默认 disabled；需要 DSH 官方表面时再启用。
    - id: evoresearch-client
      name: '@evoresearch/dsh-plugin'
      disabled: true
```

</details>

**依据 3 · 源码核查**：[packages/evoresearch-plugin/src/host/index.ts:138-148](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/index.ts#L138-L148)

宿主依赖、本地数据迁移和启动范围。

<details>
<summary>查看原文（11行）</summary>

```text
const inject = ['commands', 'tools', 'systemPrompt', 'settings', 'web'] as const

function apply(ctx: Context): void {
  const config = resolveConfig(ctx)
  const dataRoot = config.dataRoot ?? process.cwd()
  const legacyMigration = migrateLegacyPluginData(dataRoot)
  if (legacyMigration.moved) console.log(`[evoresearch] 已将旧插件数据目录迁移到 ${pluginDataDir(dataRoot)}`)
  if (legacyMigration.conflicts.length > 0) {
    console.warn(`[evoresearch] 旧插件数据迁移存在 ${legacyMigration.conflicts.length} 个冲突，已保留目标目录文件`)
  }
  console.log(`[evoresearch] host 插件激活（dataRoot: ${dataRoot}）`)
```

</details>

**依据 4 · 源码核查**：[packages/evoresearch-plugin/src/host/index.ts:575-598](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/index.ts#L575-L598)

服务及命令接线。

<details>
<summary>查看原文（24行）</summary>

```text

  // 6) Remote API（构造即注册 services.evoresearch）；figureService 在下方 7.5 节
  // 构造，此处用 getter 延迟解析（Remote 方法调用时已就绪）。
  const services: HostServices = {
    workspace, memory, scheduler, channels, autoskills, experts, experiments,
    experimentWorkspace, experimentProcess, worktrees, experimentLedger,
    experimentRounds, dailyReport, scienceLoops, scienceGraphBridge, chatGraph,
    chatGraphSync,
    projectEnv, rewind, notes, libraryIndexer, librarySearch, manuscript,
    webSearch,
    evo: { signals, registry }, contextGuard, contextRuntime, contextAssembler,
    platform, jobHub,
    get figureService() { return figureServiceRef.current },
  }
  void new EvoResearchApiService(ctx, services)

  // 7) 斜杠命令
  const disposeCommands = registerCommands(ctx, { workspace, memory, scheduler, channels, autoskills, experts })

  // 7.5) NF 批次工具接线（P0-3/P1-3/P1-4/P2-1/P2-2）：
  const disposersNf: Array<() => void> = []
  // P1-3 ask_researcher（平台 userQuestions 可用时注册；缺失时告警降级为文本提问）
  const disposeAskTool = registerAskResearcherTool(ctx)
  if (disposeAskTool) disposersNf.push(disposeAskTool)
```

</details>

**依据 5 · 源码核查**：[packages/evoresearch-plugin/src/client/index.ts:407-435](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/client/index.ts#L407-L435)

缺槽位退出，否则注册真实侧栏入口。

<details>
<summary>查看原文（29行）</summary>

```text
/** Client 插件 apply：注册三个 Slot 与 i18n。 */
export function apply(ctx: Context): void {
  const slots = ctx.get('slots')
  if (!slots) return

  // i18n：自包含字典（语言偏好读 localStorage）；同时注册到平台 locale（供 DSH 语言切换）
  const t = makeTranslate()
  const locale = ctx.get('locale')
  if (locale) {
    ctx.effect(() => locale.register(NS, DICT))
  }

  // 1) 侧栏底部入口
  slots.inject('sidebar.footer.action', () =>
    slots.register(
      { name: 'sidebar.footer.action', id: 'evoresearch-research', order: 90 },
      () => {
        const [open, setOpen] = React.useState(false)
        React.useEffect(() => {
          const listener = (): void => setOpen(true)
          window.addEventListener(PANEL_EVENT, listener)
          return () => window.removeEventListener(PANEL_EVENT, listener)
        }, [])
        return React.createElement(
          React.Fragment,
          null,
          React.createElement(SidebarEntry, { onClick: () => setOpen(true), t }),
          open ? React.createElement(ResearchPanel, { ctx, onClose: () => setOpen(false), t }) : null,
        )
```

</details>

**依据 6 · 源码核查**：[package.json:1-15](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/package.json#L1-L15)

根是 workspace，插件与完整应用分开构建。

<details>
<summary>查看原文（15行）</summary>

```text
{
  "name": "dsh-EvoResearch",
  "version": "0.1.0-rc.1",
  "private": true,
  "description": "面向科研的自主智能体（基于 deepseek-harness 0.1.3-alpha.2）：科研记忆 / 项目工作区 / 多智能体团队 / 定时任务 / 多通道接入 / 自定义工作台界面 / Windows 桌面版",
  "type": "module",
  "workspaces": [
    "packages/*"
  ],
  "scripts": {
    "build": "npm run build -w @evoresearch/dsh-plugin && npm run build -w @evoresearch/dsh-app",
    "start:web": "node scripts/start-web.mjs --port 3081",
    "test:launcher": "node --test scripts/web-port.test.mjs",
    "typecheck": "npm run typecheck -w @evoresearch/dsh-plugin",
    "test": "npm run test -w @evoresearch/dsh-plugin",
```

</details>

#### 缺口

- 没有真实 DSH profile 的加载、迁移和 Web 槽位执行记录
  **影响**：无法确认固定制品在用户宿主版本中的默认使用方式
  **进一步探讨**：在获准的临时 profile 分别验证宿主接口和客户端渲染，核对 dataRoot

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 一次实验从接受到退出经历哪些状态，解释器字段能不能固定运行环境？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

Remote 将命令、实验位置、工作目录与可选环境传给运行服务。服务用宿主平台的 shell 启动子进程，继承进程环境并叠加显式配置；pythonPath 存在运行记录中，核查到的启动分支并不据它切换解释器。若命令使用 Python 或额外依赖，它们须能从实际环境解析，账本字段不能替代锁文件或环境复现。服务写运行记录和附加日志，依退出、错误及主动停止确定状态；退出码零只是进程层成功。停止先写 user-stopped 再尝试停止，不核实全部进程均退出就能返回。恢复接口重新探测之前写为 running 的进程，可能保留 running 或写入不明确分类。测试文件定义了成功、非零、同步创建失败和注入探针的恢复场景，此轮只阅读测试代码，未执行。

#### 证据与依据

**依据 1 · 源码核查**：[packages/evoresearch-plugin/src/host/api.ts:1899-1913](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/api.ts#L1899-L1913)

Remote 确实执行服务调用，返回运行记录或错误。

<details>
<summary>查看原文（15行）</summary>

```text
  @Remote('experimentRunStart')
  experimentRunStart(args: { workspaceDir?: string; slug: string; command: string; cwd?: string; pythonPath?: string; env?: Record<string, string> }): { run: RunRecord } | { error: string } {
    try {
      const svc = this.services.experimentProcess
      if (svc === undefined) return { error: 'experimentProcess 服务不可用' }
      const run = svc.run(String(args?.workspaceDir ?? ''), String(args?.slug ?? ''), {
        command: String(args?.command ?? ''),
        ...(typeof args?.cwd === 'string' && args.cwd.trim() !== '' ? { cwd: args.cwd } : {}),
        ...(typeof args?.pythonPath === 'string' && args.pythonPath.trim() !== '' ? { pythonPath: args.pythonPath } : {}),
        ...(args?.env !== undefined ? { env: args.env } : {}),
      })
      return { run }
    } catch (error) {
      return { error: error instanceof Error ? error.message : String(error) }
    }
```

</details>

**依据 2 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-process.ts:564-595](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-process.ts#L564-L595)

主机 shell、继承环境、Python 路径与 Git 记录。

<details>
<summary>查看原文（32行）</summary>

```text
  run(workspaceDir: string, slug: string, spec: RunSpec): RunRecord {
    const command = String(spec.command ?? '').trim()
    if (command === '') throw new Error('命令不能为空')
    const expDir = this.expDirOf(workspaceDir, slug)
    const cwd = spec.cwd !== undefined && String(spec.cwd).trim() !== ''
      ? this.assertRunCwd(workspaceDir, String(spec.cwd))
      : expDir
    const shell = process.platform === 'win32'
    const file = shell ? (process.env.ComSpec ?? 'cmd.exe') : '/bin/sh'
    const argv = shell ? ['/d', '/s', '/c', command] : ['-c', command]
    const env: NodeJS.ProcessEnv = { ...process.env, ...(spec.env ?? {}) }
    const runId = `r-${randomUUID().slice(0, 8)}`
    const now = Date.now()
    const record: RunRecord = {
      runId,
      command,
      argv,
      cwd,
      pythonPath: typeof spec.pythonPath === 'string' && spec.pythonPath !== '' ? spec.pythonPath : null,
      gitCommit: gitRevParse(cwd),
      startedAt: now,
      pid: null,
      status: 'running',
      exitCode: null,
      exitSignal: null,
      error: null,
      stopRequested: false,
      stoppedBy: null,
      endedAt: null,
      stdoutLog: 'stdout.log',
      stderrLog: 'stderr.log',
      recoveredAt: null,
```

</details>

**依据 3 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-process.ts:228-248](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-process.ts#L228-L248)

按退出信息或停止标志归类。

<details>
<summary>查看原文（21行）</summary>

```text
/** 状态机（EXP-07）：根据结束信息 + 是否主动停止决定终态。 */
export function decideExitStatus(stopRequested: boolean, outcome: ExitOutcome): RunStatus {
  if (stopRequested) return 'user-stopped'
  if (outcome.error !== null) return 'failed'
  if (outcome.exitCode === 0) return 'success'
  if (outcome.exitCode !== null) return 'failed'
  if (outcome.exitSignal !== null) return 'unknown'
  return 'unknown'
}

/** 终结一条运行记录（纯函数；endedAt=now）。 */
export function finalizeRun(record: RunRecord, outcome: ExitOutcome, now = Date.now()): RunRecord {
  const status = decideExitStatus(record.stopRequested, outcome)
  return {
    ...record,
    status,
    exitCode: outcome.exitCode,
    exitSignal: outcome.exitSignal,
    error: outcome.error ?? record.error,
    stoppedBy: status === 'user-stopped' ? 'user' : record.stoppedBy,
    endedAt: now,
```

</details>

**依据 4 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-process.ts:633-670](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-process.ts#L633-L670)

等待日志流终止，再尝试写回进程终态。

<details>
<summary>查看原文（38行）</summary>

```text
    const finalize = async (outcome: ExitOutcome): Promise<void> => {
      if (finalized) return
      if (!ledgerReady) {
        pendingOutcome ??= outcome
        return
      }
      finalized = true
      this.running.delete(runId)
      // Child close can race with pipe writes. Do not publish a terminal
      // ledger state until both log streams have finished flushing.
      const finish = (stream: NodeJS.WritableStream): Promise<void> => new Promise((resolve) => {
        if ((stream as NodeJS.WritableStream & { writableFinished?: boolean }).writableFinished === true) {
          resolve()
          return
        }
        stream.once('finish', resolve)
        stream.once('error', resolve)
        try { stream.end() } catch { resolve() }
      })
      await Promise.all([finish(stdoutStream), finish(stderrStream)])
      try {
        this.updateLedger(expDir, (ledger) => {
          const runs = ledger.runs.map((r) => (r.runId === runId ? finalizeRun(r, outcome) : r))
          return { ...ledger, runs: pruneRuns(runs) }
        })
      } catch {
        // 实验目录被删除/移动等：静默（日志文件仍在时数据已落盘）
      }
    }
    child.on('error', (err) => { void finalize({ exitCode: null, exitSignal: null, error: err?.message ?? 'spawn 失败' }) })
    child.on('close', (code, signal) => { void finalize({ exitCode: code, exitSignal: signal ?? null, error: null }) })
    this.updateLedger(expDir, (ledger) => ({
      ...ledger,
      runs: pruneRuns([...ledger.runs, withPid]),
    }))
    ledgerReady = true
    if (pendingOutcome !== null) void finalize(pendingOutcome)
    return withPid
```

</details>

**依据 5 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-process.ts:720-748](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-process.ts#L720-L748)

标记与发停止信号分开，返回成功没有同一步的退出核对。

<details>
<summary>查看原文（29行）</summary>

```text
  stop(workspaceDir: string, slug: string, opts?: { runId?: string }): { ok: true; run: RunRecord } {
    const expDir = this.expDirOf(workspaceDir, slug)
    const run = this.get(workspaceDir, slug, opts?.runId)
    if (run.status !== 'running') throw new Error(`实验进程不在运行中（${run.status}）`)
    const now = Date.now()
    const stopped: RunRecord = { ...run, stopRequested: true, status: 'user-stopped', stoppedBy: 'user', endedAt: now }
    this.updateLedger(expDir, (ledger) => ({
      ...ledger,
      runs: ledger.runs.map((r) => (r.runId === run.runId ? stopped : r)),
    }))
    const child = this.running.get(run.runId)
    let killed = false
    if (run.pid !== null) killed = this.killImpl(run.pid)
    if (!killed && child !== undefined) {
      try {
        child.kill()
        killed = true
      } catch {
        killed = false
      }
    }
    if (!killed && run.pid !== null) {
      try {
        process.kill(run.pid)
      } catch {
        // 进程可能已自行退出；close 事件会按 stopRequested 终结为 user-stopped
      }
    }
    return { ok: true, run: stopped }
```

</details>

**依据 6 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-process.ts:833-863](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-process.ts#L833-L863)

仅检查之前 running 的项，按探测分类写回。

<details>
<summary>查看原文（31行）</summary>

```text
  restartRecovery(workspaceDir: string, slug: string): { checked: number; changed: number; notes: string[] } {
    const expDir = this.expDirOf(workspaceDir, slug)
    const notes: string[] = []
    let changed = 0
    let checked = 0
    this.updateLedger(expDir, (ledger) => {
      const runs = ledger.runs.map((run) => {
        if (run.status !== 'running') return run
        checked += 1
        const probe: RestartProbeResult = run.pid !== null
          ? { alive: this.probe.alive(run.pid), commandLine: this.probe.commandLine(run.pid) }
          : { alive: false, commandLine: null }
        const logTail = this.readLogFile(path.join(expDir, 'stderr.log'), { tail: 2048 }).text
        const classification = classifyAfterRestart(run, probe, { logTail })
        if (classification === null) return run
        const now = Date.now()
        // 确认归属（仍 running）：记录 recoveredAt 以便界面展示「重启后重新挂接」
        const updated = {
          ...run,
          status: classification.status,
          endedAt: classification.status === 'running' ? null : now,
          recoveredAt: now,
          recoveredNote: classification.note,
        }
        notes.push(`[${run.runId}] ${classification.note}`)
        if (classification.status !== run.status) changed += 1
        return updated
      })
      return { ...ledger, runs: pruneRuns(runs) }
    })
    return { checked, changed, notes }
```

</details>

**依据 7 · 源码核查**：[packages/evoresearch-plugin/test/experiment-process.test.ts:344-385](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/test/experiment-process.test.ts#L344-L385)

固定测试定义了成功、非零和同步创建失败断言，未运行这些代码。

<details>
<summary>查看原文（42行）</summary>

```text
  it('运行成功：账本落盘 + stdout 日志 + success', async () => {
    const svc = new ExperimentProcessService({ dataRoot })
    const exp = workspace.createWorkspace('demo', 'ok-run')
    const cmd = writeScript(exp.slug, "console.log('hello-from-exp')")
    const run = svc.run(projectDir, exp.slug, { command: cmd })
    assert.equal(run.status, 'running')
    assert.ok(run.runId.startsWith('r-'))
    assert.ok(fs.existsSync(path.join(exp.dir, RUN_LEDGER_NAME)), '账本文件已创建')
    await waitFor(() => svc.status(projectDir, exp.slug).running === null)
    const status = svc.status(projectDir, exp.slug)
    assert.equal(status.latest?.status, 'success')
    assert.equal(status.latest?.exitCode, 0)
    assert.ok(status.latest?.endedAt !== null)
    assert.ok(fs.existsSync(path.join(exp.dir, 'stdout.log')))
    await waitFor(() => /hello-from-exp/.test(svc.readLog(projectDir, exp.slug, 'stdout', { tail: 512 }).text))
  })

  it('运行失败：非零退出码 → failed', async () => {
    const svc = new ExperimentProcessService({ dataRoot })
    const exp = workspace.createWorkspace('demo', 'fail-run')
    const cmd = writeScript(exp.slug, "console.error('boom'); process.exit(3)")
    svc.run(projectDir, exp.slug, { command: cmd })
    await waitFor(() => svc.status(projectDir, exp.slug).latest?.status !== 'running')
    const latest = svc.status(projectDir, exp.slug).latest
    assert.equal(latest?.status, 'failed')
    assert.equal(latest?.exitCode, 3)
    await waitFor(() => /boom/.test(svc.readLog(projectDir, exp.slug, 'stderr', { tail: 128 }).text))
  })

  it('spawn 同步抛异常：仍写入 failed 账本记录而不是丢失运行', () => {
    const svc = new ExperimentProcessService({
      dataRoot,
      spawnImpl: ((_file, _args, _opts) => {
        throw new Error('executable unavailable')
      }) as SpawnFn,
    })
    const exp = workspace.createWorkspace('demo', 'spawn-error')
    const run = svc.run(projectDir, exp.slug, { command: 'missing-executable' })
    assert.equal(run.status, 'failed')
    assert.match(run.error ?? '', /executable unavailable/)
    assert.equal(svc.status(projectDir, exp.slug).latest?.status, 'failed')
    assert.match(fs.readFileSync(path.join(exp.dir, RUN_LEDGER_NAME), 'utf8'), /executable unavailable/)
```

</details>

#### 缺口

- 未实测真实环境中的子进程停止、恢复或用到的解释器
  **影响**：无依据承诺停止同组进程、隔离或依赖复现
  **进一步探讨**：在后续获准的临时环境用非敏感小脚本对照实际解释器、独立进程检查与产物内容

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 阶段完成、Git 记录和实验结论之间能否互相代替？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

实验回合限制阶段顺序，将阶段文本写文件并推进状态。调用方不提供文本时可保留模板照样推进；Git 留痕失败不会阻止阶段完成。独立的 Git 试验账本尝试将实验目录的内容强制暂存并提交，忽略规则不等于这些文件不会进入快照，所以实验目录中的日志、模型或临时数据需要在使用前按范围核对。话题计划、解释文字和图表存在应分别检查。若某一阶段调用实际试验脚本，还需回读工件和日志；阶段完成或 commit SHA 仅能支持对应文本或文件版本的定位，不评判实验设计，不能当作因果推断或召回结果。

#### 证据与依据

**依据 1 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-rounds.ts:239-282](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-rounds.ts#L239-L282)

阶段顺序、空文本和完成状态入库。

<details>
<summary>查看原文（44行）</summary>

```text
   * 会自动把内容写文件，并尝试调 ledger.trial 留痕（失败不阻塞）。
   */
  completePhase(projectDir: string, slug: string, phaseId: string, outputText: string): { ok: true; round: ExperimentRound } {
    const expDir = this.expDirOf(projectDir, slug)
    const state = this.loadState(expDir)
    const round = state.current
    if (round === null || round.status !== 'running') {
      throw new Error('当前没有进行中的回合')
    }
    if (!PHASE_ORDER.includes(phaseId as RoundPhaseId)) {
      throw new Error(`非法的阶段: ${phaseId}`)
    }
    const expected = round.phases[round.currentIndex]?.id
    if (expected !== phaseId) {
      throw new Error(`当前阶段是 ${expected}，不能完成 ${phaseId}`)
    }
    const phase = round.phases[round.currentIndex]!
    const file = phase.outputFile ?? path.join(this.roundDir(expDir, round.roundId), `${phaseId}.md`)
    fs.mkdirSync(path.dirname(file), { recursive: true })
    // 若调用方传入非空文本则覆盖模板；空文本保留模板
    const text = String(outputText ?? '')
    if (text.trim() !== '') {
      const tmp = `${file}.tmp-${process.pid}`
      fs.writeFileSync(tmp, text, 'utf8')
      fs.renameSync(tmp, file)
    }
    // 标记 done，推进索引
    phase.status = 'done'
    phase.outputFile = file

    if (round.currentIndex < PHASE_ORDER.length - 1) {
      round.currentIndex += 1
      const next = round.phases[round.currentIndex]!
      next.status = 'running'
    } else {
      // 全部完成
      round.status = 'done'
      // 将完成回合归档到 history，current 清空
      state.history.push({ ...round, phases: round.phases.map((p) => ({ ...p })) })
      // 限制历史保留 50 轮（避免无限增长）
      if (state.history.length > 50) state.history.splice(0, state.history.length - 50)
      state.current = null
      this.saveState(expDir, state)
      this.tryLedgerTrial(projectDir, slug, round.roundId, phaseId, text)
```

</details>

**依据 2 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-rounds.ts:286-309](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-rounds.ts#L286-L309)

阶段状态保存后尝试独立 Git 留痕，失败不阻止推进。

<details>
<summary>查看原文（24行）</summary>

```text
    // 仍有后续阶段：保存 current
    // 深拷贝保存避免引用问题
    state.current = { ...round, phases: round.phases.map((p) => ({ ...p })) }
    this.saveState(expDir, state)
    this.tryLedgerTrial(projectDir, slug, round.roundId, phaseId, text)
    // 返回最新 current
    return { ok: true, round: state.current }
  }

  private tryLedgerTrial(projectDir: string, slug: string, roundId: string, phaseId: string, outputText: string): void {
    if (!this.ledger) return
    try {
      const note = `${roundId} ${phaseId}: ${outputText.slice(0, 80).replace(/\s+/g, ' ').trim() || phaseId}`
      const result = this.ledger.trial(projectDir, slug, {
        kind: 'run',
        note,
        state: { roundId, phaseId, outputPreview: outputText.slice(0, 500) },
        createdAt: Date.now(),
      })
      // ledger trial 可能返回 {ok:false...}，忽略
      void result
    } catch {
      // 留痕失败不阻塞阶段完成
    }
```

</details>

**依据 3 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-ledger.ts:196-212](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-ledger.ts#L196-L212)

强制暂存整个实验工作树，再创建 Git 提交；错误另行返回。

<details>
<summary>查看原文（17行）</summary>

```text

      if (payload.state !== undefined) {
        const stateFile = path.join(exp, LEDGER_STATE_NAME)
        // 原子写
        const tmp = `${stateFile}.tmp-${process.pid}`
        fs.writeFileSync(tmp, JSON.stringify(payload.state, null, 2), 'utf8')
        fs.renameSync(tmp, stateFile)
      }

      // 纪律 4 + 纪律 2：-f 保证 ignore 不生效，--allow-empty 保证空改动也有 commit
      runGit(['add', '-A', '-f', '--', '.'], { gitDir: repo, workTree: exp })
      const message = `${payload.kind}: ${String(payload.note ?? '').trim() || payload.kind}`
      runGit(['commit', '--allow-empty', '-m', message], { gitDir: repo, workTree: exp })
      const sha = runGit(['rev-parse', 'HEAD'], { gitDir: repo })
      return { ok: true, sha }
    } catch (error) {
      return { ok: false, error: error instanceof Error ? error.message : String(error) }
```

</details>

**依据 4 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-workspace.ts:406-418](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-workspace.ts#L406-L418)

产物内容独立于 Git 状态，仅枚举文件。

<details>
<summary>查看原文（13行）</summary>

```text
  /**
   * 列出实验产物目录 artifacts/ 的树（EXP-09；目录不存在时 exists=false 空树）。
   * 脚本/Agent 把图表、模型、结果文件写进 artifacts/ 后即可在实验视图展示。
   */
  artifacts(workspaceDir: string, slug: string): { dir: string; exists: boolean; entries: ExperimentWorkspaceEntry[]; dirs: number; files: number; totalBytes: number } {
    const detail = this.listDetail(workspaceDir, slug)
    const dir = path.join(detail.dir, ARTIFACTS_DIR_NAME)
    if (!fs.existsSync(dir) || !fs.statSync(dir).isDirectory()) {
      return { dir, exists: false, entries: [], dirs: 0, files: 0, totalBytes: 0 }
    }
    const state = { items: 0, dirs: 0, files: 0, bytes: 0, truncated: false }
    const entries = walkTree(dir, dir, TREE_MAX_DEPTH, TREE_MAX_ITEMS, state)
    return { dir, exists: true, entries, dirs: state.dirs, files: state.files, totalBytes: state.bytes }
```

</details>

#### 缺口

- 未量化快照增长及失败后的留痕修复工作
  **影响**：不能认定持续保管时间低或保留范围恰好适合协作
  **进一步探讨**：先在不含凭证和受限数据的目录核对被纳入路径、缺失件和恢复步骤

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 最小试用如何判断价值，并在状态对不上时退回已有流程？

**研究主题**：新假设与验证、采用判断

#### 完整回答

现阶段适合先观察独立子包启动条件，实际试验设计用一份可丢弃、无敏感数据的统计样例。若以后获准执行，在相同输入和本地解释器条件下分别用现有脚本加 Markdown 及 EvoResearch 管理，比较另一位检查者能否从参数定位到运行记录、从结果定位到实际产物，记录其耗时和漏项。核对成功须包含进程实际退出、日志、Git 记录和按验收标准核好的结果。日志缺失、运行未确认停止、预设解释器与实际不一致或账本可能纳入受限材料时，回本地脚本与既有版本控制，另存必要实验文本，避免覆写已有实验。后续可加入独立的产物摘要和四类状态回执，假设能减少用步骤状态替代研究结果；若错判不降或记录成本增加过多则推翻。

#### 证据与依据

**依据 1 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-process.ts:571-595](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-process.ts#L571-L595)

运行记录可提供参数、工作目录、版本与解释器声明。

<details>
<summary>查看原文（25行）</summary>

```text
    const shell = process.platform === 'win32'
    const file = shell ? (process.env.ComSpec ?? 'cmd.exe') : '/bin/sh'
    const argv = shell ? ['/d', '/s', '/c', command] : ['-c', command]
    const env: NodeJS.ProcessEnv = { ...process.env, ...(spec.env ?? {}) }
    const runId = `r-${randomUUID().slice(0, 8)}`
    const now = Date.now()
    const record: RunRecord = {
      runId,
      command,
      argv,
      cwd,
      pythonPath: typeof spec.pythonPath === 'string' && spec.pythonPath !== '' ? spec.pythonPath : null,
      gitCommit: gitRevParse(cwd),
      startedAt: now,
      pid: null,
      status: 'running',
      exitCode: null,
      exitSignal: null,
      error: null,
      stopRequested: false,
      stoppedBy: null,
      endedAt: null,
      stdoutLog: 'stdout.log',
      stderrLog: 'stderr.log',
      recoveredAt: null,
```

</details>

**依据 2 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-process.ts:720-748](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-process.ts#L720-L748)

退出检查必须补看实际进程。

<details>
<summary>查看原文（29行）</summary>

```text
  stop(workspaceDir: string, slug: string, opts?: { runId?: string }): { ok: true; run: RunRecord } {
    const expDir = this.expDirOf(workspaceDir, slug)
    const run = this.get(workspaceDir, slug, opts?.runId)
    if (run.status !== 'running') throw new Error(`实验进程不在运行中（${run.status}）`)
    const now = Date.now()
    const stopped: RunRecord = { ...run, stopRequested: true, status: 'user-stopped', stoppedBy: 'user', endedAt: now }
    this.updateLedger(expDir, (ledger) => ({
      ...ledger,
      runs: ledger.runs.map((r) => (r.runId === run.runId ? stopped : r)),
    }))
    const child = this.running.get(run.runId)
    let killed = false
    if (run.pid !== null) killed = this.killImpl(run.pid)
    if (!killed && child !== undefined) {
      try {
        child.kill()
        killed = true
      } catch {
        killed = false
      }
    }
    if (!killed && run.pid !== null) {
      try {
        process.kill(run.pid)
      } catch {
        // 进程可能已自行退出；close 事件会按 stopRequested 终结为 user-stopped
      }
    }
    return { ok: true, run: stopped }
```

</details>

**依据 3 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-rounds.ts:286-309](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-rounds.ts#L286-L309)

阶段和账本应分开比较。

<details>
<summary>查看原文（24行）</summary>

```text
    // 仍有后续阶段：保存 current
    // 深拷贝保存避免引用问题
    state.current = { ...round, phases: round.phases.map((p) => ({ ...p })) }
    this.saveState(expDir, state)
    this.tryLedgerTrial(projectDir, slug, round.roundId, phaseId, text)
    // 返回最新 current
    return { ok: true, round: state.current }
  }

  private tryLedgerTrial(projectDir: string, slug: string, roundId: string, phaseId: string, outputText: string): void {
    if (!this.ledger) return
    try {
      const note = `${roundId} ${phaseId}: ${outputText.slice(0, 80).replace(/\s+/g, ' ').trim() || phaseId}`
      const result = this.ledger.trial(projectDir, slug, {
        kind: 'run',
        note,
        state: { roundId, phaseId, outputPreview: outputText.slice(0, 500) },
        createdAt: Date.now(),
      })
      // ledger trial 可能返回 {ok:false...}，忽略
      void result
    } catch {
      // 留痕失败不阻塞阶段完成
    }
```

</details>

**依据 4 · 源码核查**：[packages/evoresearch-plugin/src/host/experiment-workspace.ts:232-260](https://github.com/Karbo123/DSH-EvoResearch/blob/7453572a3a03be08dfb681e609bce8f4faca0698/packages/evoresearch-plugin/src/host/experiment-workspace.ts#L232-L260)

新建试验目录，既有同名实验需明确覆写才会重建。

<details>
<summary>查看原文（29行）</summary>

```text
   * 在项目下创建实验目录：<project>/experiments/<slug>/ + 自由格式 LAB_NOTE.md。
   * 不创建 phase-0、不写 manifest、不要求任何表单字段。
   * @param project 项目名 或 项目目录绝对路径（须已存在）。
   * @param name 实验显示名（用于 slug 与笔记模板标题）。
   * @param opts.overwrite=true 时覆盖同名实验（删除重建，同时删除对应账本）。
   */
  createWorkspace(project: string, name: string, opts?: { overwrite?: boolean }): ExperimentWorkspaceInfo {
    const ws = this.resolveProject(project)
    const root = path.join(ws, EXP_DIR_NAME)
    fs.mkdirSync(root, { recursive: true })
    const trimmed = String(name ?? '').trim()
    if (trimmed === '') throw new Error('实验名称不能为空')
    const baseSlug = this.slugify(trimmed)
    const targetDir = path.join(root, baseSlug)
    if (fs.existsSync(targetDir)) {
      if (opts?.overwrite !== true) throw new Error(`实验已存在: ${baseSlug}`)
      // 覆盖并重建：删除实验目录及对应账本（A.5 纪律 6）
      fs.rmSync(targetDir, { recursive: true, force: true })
      // 账本键解析单点收敛（与 ExperimentLedgerService.repoDir 同源，含碰撞消解）
      const sanitized = resolveLedgerDirKey(this.config.dataRoot, projectNameFromWorkspace(this.config.dataRoot, this.assertWorkspace(ws)) ?? path.basename(ws))
      const ledgerRepo = path.join(this.config.dataRoot, 'plugins', 'ledgers', sanitized, `${baseSlug}.git`)
      try { fs.rmSync(ledgerRepo, { recursive: true, force: true }) } catch { /* best effort */ }
    }
    const slug = baseSlug
    const dir = path.join(root, slug)
    fs.mkdirSync(dir, { recursive: true })
    const note = path.join(dir, NOTE_NAME)
    if (!fs.existsSync(note)) fs.writeFileSync(note, noteTemplate(trimmed), 'utf8')
    return this.infoOf(dir, slug)
```

</details>

#### 缺口

- 没有执行该对照实验，也没有独立用户数据
  **影响**：试用成本与追溯的真实价值仍需复核，故保守观察
  **进一步探讨**：授权后用固定脚本、可独立复算产物与已知失败样本核查，退出前手工保存必要件

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
