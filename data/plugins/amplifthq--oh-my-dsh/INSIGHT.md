# oh-my-dsh

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ff620e9](https://github.com/amplifthq/oh-my-dsh/tree/ff620e9a498778174966a4066389bdb8cf9121ce)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/amplifthq/oh-my-dsh) [![npm 30d 479](https://img.shields.io/static/v1?label=npm+30d&message=479&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oh-my-dsh)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供精选插件组合、Web 与非交互 profile，以及安装、更新和回滚启动器。

> **亮点**：把可运行组合、固定官方依赖和能力发现接到同一入口，变更动作由有所有者的提案承接。见 [Q01](#research-q01) 和 [Q03](#research-q03)。

> **主要限制**：profile 依赖就绪只确认入口；应用提案和整套升级都要读回实际结果，不能从审批或符号链接判定业务完成。见 [Q02](#research-q02) 至 [Q04](#research-q04)。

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
  - [Q01 · 哪类 DSH 工程任务值得先用组合好的 profile？](#detail-section-11)
  - [Q02 · 启动器如何物化 profile，缺依赖时有什么可见结果？](#detail-section-12)
  - [Q03 · 统一发现与含副作用的动作怎样分开，业务失败如何界定？](#detail-section-13)
  - [Q04 · 升级、回滚与已有配置给试用带来哪些负担？](#detail-section-14)
  - [Q05 · 能否降低跨组合升级的核验负担？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常组装 DSH 开发环境的人，可用两个独立 profile 比较现有项目工作流。见 [Q01](#research-q01)。

官方 DSH 配置由用户按项目安装和固定插件；已维护成熟配置时无需整体替换。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| profile 组合 | 使用已有 DSH 引擎与精选配置 | 依赖相应渠道、版本和有效闭包 |
| 能力查找 | 查看当前会话可发现的候选 | 查找不激活能力 |
| 变更提案 | 审阅具体效果后提交 | 由宿主批准，完成后需读回影响 |
| 便携版本回退 | 重新指向上一版归档 | 需要上一版本目录，项目数据另验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 固定上游 DSH 组合 | 是 | 运行宿主和模式 | 版本漂移后须重新核对 |
| 包依赖或便携闭包 | 按分发 | 物化 profile | 缺失时 setup 失败或须重连 |
| 宿主工具审批服务 | 执行提案时 | 向用户呈现效果 | 只观察能力列表 |
| 已核对的独立 DSH_HOME | 安装、修复或启动前必需 | 隔离新建或重写的 profile 与状态 | 无法隔离时只观察源码 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离目录 | 安装、修复或启动前确认独立 DSH_HOME，两个发行渠道分别使用不同目录 | 无法隔离时只观察源码 |
| 建隔离组合 | 用户选择 Web 或非交互，并保留原配置 | 核对版本与实际挂载 |
| 任务对照 | 只读样例核对能力和宿主反应 | 只运行只读任务，评估和提案另行核对 |
| 退出 | 停用额外组合或回到原版 | 核对应用版本和项目工件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | Node 或实际便携制品 | 复核闭包和权限 | 平台差异未测 |
| 持续使用 | 外部能力可能需凭据和资源 | 跟踪上游及模块改动 | 暂无工时实测 |
| 失败恢复 | 旧版和 profile 副本 | 回读链接和工程状态 | 无目标时需要替代路径 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 组合启动 | 固定配置和依赖呈现 | 宿主运行与跨版本兼容 |
| 发现与执行分离 | 只读工具和提案分别挂载 | 实际授权拒绝和失败行为 |
| 便携回滚 | 比较安装链路和以前版本 | 项目状态的用户级恢复 |

> **思考**：profile 依赖就绪只确认入口；应用提案和整套升级都要读回实际结果，不能从审批或符号链接判定业务完成。见 [Q02](#research-q02) 至 [Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把可运行组合、固定官方依赖和能力发现接到同一入口，变更动作由有所有者的提案承接。见 [Q01](#research-q01) 和 [Q03](#research-q03)。

启动器区分依赖闭包与运行时，提案按 Agent 所有者隔离。各路径的成功条件不同，参见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

profile 依赖就绪只确认入口；应用提案和整套升级都要读回实际结果，不能从审批或符号链接判定业务完成。见 [Q02](#research-q02) 至 [Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在安装、修复与启动前建立并核对独立 DSH_HOME 的条件下试用。便携与 npm 两渠道应分别使用不同目录；无法隔离时只观察源码。试用只做只读任务，评估、生成、晋升和应用提案另行核对。 暂停时先核对实际目录和当前 profile，再返回原 DSH 环境。见 [Q02](#research-q02)、[Q03](#research-q03) 和 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定版本组合、部分实际模块、提案生命周期与启动器模式。未安装或执行目标任务。

- 已检查：作者 README、包清单、源码路径 package.json、README.zh.md、bin/omd、bundles/omd.cordis.yml、packages/capability-discovery/src/index.ts、packages/proposals/src/index.ts、bin/distribution-state.js、packages/harness-eval/src/index.ts、packages/harness-opt/src/index.ts、packages/plugin-forge/src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码深读启动、组合、只读能力查询、通用提案受理和便携恢复。仅核实技能和插件生成、评估与晋升的挂载及代表性边界，未逐项验收其权限和全过程。未运行目标代码。
- 下一步：在互相独立的 DSH_HOME 中对照现有 DSH 与组合，核对实际目录及启动后的有效模块。使用固定公开项目做只读任务并记录退出，生成、评估、晋升或应用提案另行验证。

**分析版本**

- **仓库**：[amplifthq/oh-my-dsh](https://github.com/amplifthq/oh-my-dsh)
- **版本号**：0.1.7（[固定提交 ff620e9](https://github.com/amplifthq/oh-my-dsh/tree/ff620e9a498778174966a4066389bdb8cf9121ce)）
- **版本日期**：2026-08-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以实际生效模块、宿主版本及任务证据生成升级比对，检验是否缩短恢复与排查。见 [Q05](#research-q05)。

在互相独立的 DSH_HOME 中对照现有 DSH 与组合，核对实际目录及启动后的有效模块。使用固定公开项目做只读任务并记录退出，生成、评估、晋升或应用提案另行验证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 25 | 4609 | — | — | 35262 |
| .js | source | 6 | 595 | 518 | 24 | — |
| .ts | source | 51 | 15684 | 14201 | 440 | — |
| .mjs | example | 4 | 68 | 60 | 0 | — |
| .mjs | source | 1 | 524 | 475 | 5 | — |
| .mjs | test | 28 | 9451 | 8672 | 166 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/amplifthq/oh-my-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/amplifthq/oh-my-dsh/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/amplifthq/oh-my-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：既有 DSH 开发工作流采用组合 profile 后，实际装配、受审查变更与回退如何影响日常使用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪类 DSH 工程任务值得先用组合好的 profile？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

想在同一机器反复用 DSH 进行代码导航、工具发现和受审查变更的开发者，可以用打包组合先核对 Web 与非交互环境的配置。通常的原办法是官方 DSH 基础 profile，然后自行安装和固定每种模块，逐个验证依赖。启动器定义两个 profile 都在基础和相应宿主模式之上附加同一个 oh-my-dsh bundle。补丁同时覆盖提示、工具和权限等配置，并挂专有模块。其增量在预装选择、配套依赖和版本回退，而非新的 Agent 引擎。团队已经有维护良好的 profile 或只需一种工具时，替换整套配置增加核对面，未必更合算。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh.md:22-30](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/README.zh.md#L22-L30)

作者定义精选组合、版本与平台范围。

```text
DeepSeek Harness 提供了优秀的插件框架和一套保守的参考组合。`oh-my-dsh` 把这些零件装成一台能直接工作的机器：正式 profile、惰性复用现有 MCP 配置、LSP 导航与可恢复语义改名、上游 `@file` 发现与带 anchor 的行范围快照、安全编辑、默认开启的 SSRF 加固网页抓取、可选 DAP 调试、通知、usage 汇总、持久代码 kernel，以及经审批把验证过的流程蒸馏成可复用技能的 skill forge。

它是原生精选发行版，不是 fork。上游“一切皆插件”的架构保持不变，每项默认选择都可以覆盖。

> DeepSeek Harness 仍处于 developer preview。`oh-my-dsh` 会锁定经过验证的上游版本，不会静默追随破坏性升级。

## 快速开始

便携版发行包自带 Node.js 运行时和生产依赖闭包，支持 **macOS arm64** 和 **Linux x64（glibc）**。无需系统 Node.js、npm、pnpm 或 root 权限。CI 覆盖 Linux 与 macOS（Node 22、24）。原生 Windows 不受支持，请使用 [WSL2](#windows-wsl2)。
```

**依据 2 · 源码核查**：[bin/omd:74-84](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L74-L84)

两条 profile 复用官方 base、模式和附加组合。

<details>
<summary>查看原文（11行）</summary>

```text
const profiles = {
  omd: ['@deepseek-ai/dsh-base', '@deepseek-ai/dsh-web-app', 'oh-my-dsh'],
  'omd-headless': ['@deepseek-ai/dsh-base', '@deepseek-ai/dsh-headless', 'oh-my-dsh'],
}
const profilePluginDependencies = [
  '@deepseek-ai/dsh-lsp',
  '@deepseek-ai/dsh-tool-lsp',
  '@deepseek-ai/dsh-web-fetch-http',
  '@deepseek-ai/dsh-web-search-exa',
  '@deepseek-ai/dsh-web-search-perplexity',
]
```

</details>

**依据 3 · 源码核查**：[bundles/omd.cordis.yml:5-33](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bundles/omd.cordis.yml#L5-L33)

组合主动覆盖具体默认行。

<details>
<summary>查看原文（29行）</summary>

```text
- id: system-prompt
  config:
    includeHarnessIdentity: true
    includeRuntimeContext: true
    persona: >-
      You are a pragmatic software-engineering agent powered by {{model}}, working in {{cwd}}.
      Inspect before editing, prefer the smallest correct change, preserve user work, and verify
      behavior with the narrowest relevant checks before claiming completion. Use semantic code
      navigation when text search is ambiguous. Keep the user informed only when progress,
      assumptions, or blockers materially change.

- id: tools
  config:
    mode: both
    maxParallelSubCalls: 10

- id: permission
  config:
    defaultPreset: workspace-write
    presets:
      read-only:
        sandbox: read-only
        approval: ask
      workspace-write:
        sandbox: workspace-write
        approval: ask
      danger-full-access:
        sandbox: danger-full-access
        approval: ask
```

</details>

**依据 4 · 源码核查**：[bundles/omd.cordis.yml:97-125](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bundles/omd.cordis.yml#L97-L125)

实际注册评估、发现及导航等模块。

<details>
<summary>查看原文（29行）</summary>

```text
    # Frozen-suite scoring: snapshot, run, compare, show. Does not apply
    # proposals or write the curated catalog.
    - id: omd-harness-eval
      name: 'oh-my-dsh/harness-eval'

    # Durable bandit over promote/forge/unload/save. Suggests only; never applies.
    - id: omd-harness-opt
      name: 'oh-my-dsh/harness-opt'

    # Read-only unified search across tools, skills, commands, MCP servers,
    # and curated plugins. Activation still goes through the control tools.
    - id: omd-capability-discovery
      name: 'oh-my-dsh/capability-discovery'

    - id: omd-refactor
      name: 'oh-my-dsh/refactor'

    - id: omd-lsp-auto
      name: 'oh-my-dsh/lsp-auto'

    - id: omd-tool-lsp
      name: '@deepseek-ai/dsh-tool-lsp'
      config:
        maxLocations: 100
        maxResultChars: 16000
        timeoutMs: 60000

    - id: omd-banner
      name: 'oh-my-dsh/banner'
```

</details>

#### 缺口

- 没有和现有 profile 对照的部署工时、权限或结果数据
  **影响**：可以判断职责和接线，不能声称真实收益
  **进一步探讨**：让同一开发者用原配置和隔离组合跑同一只读仓库任务并记录交接

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动器如何物化 profile，缺依赖时有什么可见结果？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

两种发布模式写同名 profile 的 package.json 和 Cordis 层。npm 模式运行 npm 安装实际依赖，失败会退出，写入方案在安装前形成。便携模式从内置分发元数据取版本，检查不可变依赖闭包存在，再把 profile 依赖目录指向闭包。启动前用当前模式对应的规则检查链接存在或是否落到当前闭包，异常会调用 setup 修复；这只表示依赖呈现，不能替代宿主能力检查。启动器最后解析随包提供的上游 DSH 入口；显式指定其他源码路径仍要兼容自己的组合。两条安装渠道都可能接触相同 DSH 用户状态，所以切换时应核对真实 profile 和依赖所有者，不能把两个渠道理解为互不接触的环境。

启动器先从 DSH_HOME 读取根目录，未设置时使用当前用户的 ~/.dsh。即使项目是副本，两种 setup 也会写所选根目录下的 profiles。必须在任何安装、启动、修复或可能触发自动 setup 的操作前提供独立 DSH_HOME，核对实际解析为预期绝对目录。两种发行渠道分别使用各自目录，无法隔离时仅观察源码。

#### 证据与依据

**依据 1 · 源码核查**：[bin/omd:185-204](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L185-L204)

npm 方式先写配置再安装依赖并检查退出状态。

<details>
<summary>查看原文（20行）</summary>

```text
    dsh: {
      ...(current.dsh || {}),
      profile: {
        ...(current.dsh?.profile || {}),
        bundles,
      },
    },
  }
  writeFileSync(packagePath, `${JSON.stringify(next, null, 2)}\n`)

  writeCordisPatch(directory)

  console.log(`omd: installing profile ${name}...`)
  const status = run(
    process.env.OMD_NPM || 'npm',
    ['install', '--omit=dev', '--no-audit', '--no-fund'],
    { cwd: directory },
  )
  if (status !== 0) fail(`profile ${name} dependency installation failed`, status)
}
```

</details>

**依据 2 · 源码核查**：[bin/omd:206-252](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L206-L252)

便携模式设置固定版本并链接实际闭包。

<details>
<summary>查看原文（47行）</summary>

```text
function writeProfilePortable(name, bundles, mode) {
  const directory = join(dshHome, 'profiles', name)
  mkdirSync(directory, { recursive: true })

  const packagePath = join(directory, 'package.json')
  let current = {}
  if (existsSync(packagePath)) {
    try {
      current = JSON.parse(readFileSync(packagePath, 'utf8'))
    } catch (error) {
      fail(`cannot parse ${packagePath}: ${error.message}`)
    }
  }

  const omdVersion = mode.distributionInfo.omdVersion
  const next = {
    ...current,
    name: `dsh-profile-${name}`,
    private: true,
    type: 'module',
    dependencies: {
      ...(current.dependencies || {}),
      'oh-my-dsh': omdVersion,
      ...Object.fromEntries(
        profilePluginDependencies.map((dependency) => [
          dependency,
          manifest.dependencies[dependency],
        ]),
      ),
    },
    dsh: {
      ...(current.dsh || {}),
      profile: {
        ...(current.dsh?.profile || {}),
        bundles,
      },
    },
  }
  writeFileSync(packagePath, `${JSON.stringify(next, null, 2)}\n`)
  writeCordisPatch(directory)

  const target = portableNodeModulesTarget(mode)
  if (!existsSync(target)) {
    fail(`portable dependency closure is missing: ${target}`)
  }
  linkPortableNodeModules(directory, target)
  console.log(`omd: linked profile ${name} to portable dependency closure`)
```

</details>

**依据 3 · 源码核查**：[bin/omd:265-305](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L265-L305)

两种 setup 分支和按模式检查、修复的行为。

<details>
<summary>查看原文（41行）</summary>

```text
function setup() {
  const mode = distributionContext()
  if (mode.mode === 'portable') {
    for (const [name, bundles] of Object.entries(profiles)) {
      writeProfilePortable(name, bundles, mode)
    }
    console.log(`omd: profiles linked under ${join(dshHome, 'profiles')}`)
    return
  }
  ensureBuilt()
  for (const [name, bundles] of Object.entries(profiles)) writeProfile(name, bundles)
  console.log(`omd: profiles installed under ${join(dshHome, 'profiles')}`)
}

function profileRuntimeState(name) {
  const mode = distributionContext()
  const profileDir = join(dshHome, 'profiles', name)
  if (mode.mode === 'portable') {
    return portableProfileState(profileDir, portableNodeModulesTarget(mode))
  }
  return existsSync(join(profileDir, 'node_modules', 'oh-my-dsh')) ? 'linked' : 'missing'
}

function profileReady(name) {
  const mode = distributionContext()
  if (mode.mode === 'portable') {
    return portableProfileReady(join(dshHome, 'profiles', name), portableNodeModulesTarget(mode))
  }
  return existsSync(join(dshHome, 'profiles', name, 'node_modules', 'oh-my-dsh'))
}

function ensureProfile(name) {
  if (profileReady(name)) return
  const state = profileRuntimeState(name)
  if (state === 'stale-tree' || state === 'stale-link') {
    console.log(`omd: profile ${name} is not linked to this portable closure; relinking now.`)
  } else {
    console.log(`omd: profile ${name} is not installed; setting it up now.`)
  }
  setup()
}
```

</details>

**依据 4 · 源码核查**：[bin/omd:307-321](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L307-L321)

最后解析官方 DSH 命令入口或显式作出的外部选择。

<details>
<summary>查看原文（15行）</summary>

```text
function dshBin() {
  if (process.env.OMD_DSH) {
    const candidate = resolve(process.env.OMD_DSH, 'apps', 'cli', 'src', 'bin.ts')
    if (!existsSync(candidate))
      fail(`OMD_DSH is not a DeepSeek Harness checkout: ${process.env.OMD_DSH}`)
    return {
      command: process.env.OMD_PNPM || 'pnpm',
      prefix: ['-C', resolve(process.env.OMD_DSH), 'dsh'],
    }
  }
  const packagePath = require.resolve('@deepseek-ai/dsh/package.json')
  return {
    command: process.execPath,
    prefix: [join(dirname(packagePath), 'lib', 'bin.js')],
  }
```

</details>

**依据 5 · 作者声明**：[README.zh.md:100-107](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/README.zh.md#L100-L107)

两种分发共享用户状态，依赖目录一次只能归一个渠道。

```text
## 发行渠道

| 渠道       | 受众                             | 运行时           | 安装方式                        |
| ---------- | -------------------------------- | ---------------- | ------------------------------- |
| **便携版** | 终端用户                         | 归档内嵌 Node.js | `install.sh` 引导或手动 tarball |
| **npm**    | 开发者、自定义 profile、下游组合 | 自备 Node.js     | `npm install -g` 或 `npx`       |

便携模式由内嵌 `distribution.json` 检测，不依赖环境变量。用户状态（`~/.dsh/`）在两个渠道间共享，但每个 profile 的 `node_modules` 同时只归一个渠道所有：便携版 setup 符号链接到不可变闭包；npm setup 用 npm 物化。两者都不会改动你的 `cordis.patch.yml`。
```

**依据 6 · 源码核查**：[bin/omd:52-56](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L52-L56)

DSH_HOME 未设置时解析为当前用户的 ~/.dsh。

```text
const require = createRequire(import.meta.url)
const packageRoot = resolve(dirname(fileURLToPath(import.meta.url)), '..')
const manifest = JSON.parse(readFileSync(join(packageRoot, 'package.json'), 'utf8'))
const dshHome = resolve(process.env.DSH_HOME || join(homedir(), '.dsh'))
const omdConfigPath = join(dshHome, 'omd.json')
```

#### 缺口

- 未验证真实制品或切换两个渠道
  **影响**：不能把路径存在宣称为可运行的安装
  **进一步探讨**：在同一版本的干净临时 profile 核对闭包、启动和依赖报告

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 统一发现与含副作用的动作怎样分开，业务失败如何界定？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

统一能力查询通过模型工具按当前会话查看工具、技能、命令或服务等目录。搜索本身只读，不启动候选。真实变更走分开的提案服务，按 Agent 对象保存与副作用对应的结构，创建时克隆效果描述，生产者取消可丢掉仍处于 pending 的提案。调用 apply 会经工具前置检查请求宿主显式审批，接着从同一所有者定位记录并执行 commit。commit 成功删除记录，失败标为 failed，不能再当作同一待办直接应用。该容器是内存表，不提供跨重启恢复、跨实现回滚或对所有底层副作用的共同事务。审批确认的是效果声明和动作许可，操作者仍应回读变更目标。

组合还挂载技能与插件生成、评估和晋升准备。补丁把这些模块与只读查询分别挂载。评估运行会写本次运行产物；优化模块建议后续动作，不代为应用。晋升准备会核对候选源码摘要，在评估服务存在时核对评价条件，再创建写审查包的提案。批准后还要复核摘要，写的是供人工审查的晋升材料，不会直接更新精选目录。这些固定接线说明提案边界，生成模块的读写权限、评估执行与晋升全过程均未逐项验收。首次只读试用不使用上述能力，提案留待单独核对。

#### 证据与依据

**依据 1 · 源码核查**：[packages/capability-discovery/src/index.ts:272-310](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/capability-discovery/src/index.ts#L272-L310)

发现工具命令和所支持的只读操作。

<details>
<summary>查看原文（39行）</summary>

```text
    ctx.tools.register(
      defineTool({
        name: 'capability_search',
        description:
          'Search the unified capability catalog (tools, skills, commands, MCP servers, curated plugins, forged plugins) or show one stable ref. Read-only: never activates MCP servers or loads plugins. Zero-hit searches are recorded as capability gaps.',
        parameters: {
          action: {
            type: 'string',
            required: true,
            enum: ['search', 'show'],
            description: 'search ranks matching capabilities; show returns one ref.',
          },
          query: {
            type: 'string',
            description: 'Free-text query for action=search.',
          },
          ref: {
            type: 'string',
            description: 'Stable ref such as mcp:omd-playwright for action=show.',
          },
          kinds: {
            type: 'string',
            description: 'Optional comma-separated kind filter: tool,skill,command,mcp,plugin.',
          },
          limit: {
            type: 'number',
            description: 'Maximum search hits (default 12, max 50).',
          },
        },
        output: {
          schema: { type: 'string' },
          render: (_args, value) => [{ type: 'text', text: value }],
        },
        execute: async (args, exec) => {
          const agent = requireAgent(exec)
          const snapshot = await this.snapshot(agent, exec.signal)
          if (args.action === 'show') {
            if (!args.ref?.trim()) throw new Error('show requires ref')
            const entry = showCapability(snapshot.capabilities, args.ref)
```

</details>

**依据 2 · 源码核查**：[packages/proposals/src/index.ts:63-88](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/proposals/src/index.ts#L63-L88)

提案所有者、效果复制与取消处置。

<details>
<summary>查看原文（26行）</summary>

```text
export class ProposalStore {
  private sequence = 0
  private readonly byOwner = new WeakMap<object, Map<string, ProposalRecord>>()

  create(owner: object, input: CreateProposalInput): ProposalView {
    if (input.signal?.aborted) throw new Error('cannot create a proposal from an aborted producer')
    const id = `proposal-${++this.sequence}`
    const record: ProposalRecord = {
      id,
      kind: input.kind,
      title: input.title,
      summary: input.summary,
      effects: structuredClone(input.effects),
      status: 'pending',
      commit: input.commit,
    }
    const records = this.records(owner)
    records.set(id, record)
    if (input.signal) {
      const onAbort = () => {
        if (record.status === 'pending' && records.get(id) === record) records.delete(id)
      }
      input.signal.addEventListener('abort', onAbort, { once: true })
      record.detachAbort = () => input.signal?.removeEventListener('abort', onAbort)
    }
    return this.view(record)
```

</details>

**依据 3 · 源码核查**：[packages/proposals/src/index.ts:111-128](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/proposals/src/index.ts#L111-L128)

成功删除、失败标记与提交后回执。

<details>
<summary>查看原文（18行）</summary>

```text
  async apply(owner: object, id: string, exec: ToolRunContext): Promise<ProposalCommitResult> {
    const record = this.byOwner.get(owner)?.get(id)
    if (!record) throw new Error(`unknown proposal "${id}"`)
    if (record.status !== 'pending') {
      throw new Error(`proposal "${id}" is not pending`)
    }
    record.status = 'applying'
    try {
      const result = await record.commit(exec)
      record.detachAbort?.()
      this.byOwner.get(owner)?.delete(id)
      return structuredClone(result)
    } catch (error) {
      record.status = 'failed'
      record.error = error instanceof Error ? error.message : String(error)
      record.detachAbort?.()
      throw error
    }
```

</details>

**依据 4 · 源码核查**：[packages/proposals/src/index.ts:168-189](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/proposals/src/index.ts#L168-L189)

应用前交给宿主发出显式询问。

<details>
<summary>查看原文（22行）</summary>

```text
  constructor(ctx: Context) {
    super(ctx, 'proposals')

    ctx.systemPrompt.section({
      name: 'omd:proposals',
      order: 109,
      text: 'Capability activation and semantic refactors return proposals. Inspect the exact effects, then use proposal_control apply only when the effects match the user intent. Applying always requires explicit user approval.',
    })

    ctx.on('tools/pre-execute', async (exec, next) => {
      if (!requiresProposalApproval(exec.name, exec.arguments)) return next()
      const proposalId = (exec.arguments as { proposal_id?: unknown }).proposal_id
      if (!exec.agent || typeof proposalId !== 'string') {
        return { kind: 'deny', reason: 'proposal apply requires an active agent and proposal_id' }
      }
      const proposal = this.store.show(exec.agent, proposalId)
      if (!proposal) return { kind: 'deny', reason: `unknown proposal "${proposalId}"` }
      return {
        kind: 'ask',
        reason: proposalApprovalReason(proposal),
      }
    })
```

</details>

**依据 5 · 源码核查**：[bundles/omd.cordis.yml:76-109](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bundles/omd.cordis.yml#L76-L109)

提案、能力和评估作为独立模块挂载。

<details>
<summary>查看原文（34行）</summary>

```text
    - id: omd-proposals
      name: 'oh-my-dsh/proposals'

    # Distill session-verified procedures into durable skills; writes go
    # through the proposal plane and the upstream skill watcher picks them up.
    - id: omd-skill-forge
      name: 'oh-my-dsh/skill-forge'

    - id: omd-mcp-control
      name: 'oh-my-dsh/mcp-control'

    # Session-scoped curated plugins stay inert until an approved proposal
    # mounts one exact-pinned entry from the curated bank.
    - id: omd-plugin-control
      name: 'oh-my-dsh/plugin-control'

    # Agent-authored session plugins: full source rides an approval-gated
    # proposal; nothing is written or mounted without an approved apply.
    - id: omd-plugin-forge
      name: 'oh-my-dsh/plugin-forge'

    # Frozen-suite scoring: snapshot, run, compare, show. Does not apply
    # proposals or write the curated catalog.
    - id: omd-harness-eval
      name: 'oh-my-dsh/harness-eval'

    # Durable bandit over promote/forge/unload/save. Suggests only; never applies.
    - id: omd-harness-opt
      name: 'oh-my-dsh/harness-opt'

    # Read-only unified search across tools, skills, commands, MCP servers,
    # and curated plugins. Activation still goes through the control tools.
    - id: omd-capability-discovery
      name: 'oh-my-dsh/capability-discovery'
```

</details>

**依据 6 · 源码核查**：[bundles/omd.cordis.yml:76-109](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bundles/omd.cordis.yml#L76-L109)

技能生成、插件生成、评估、优化和只读发现是分开的挂载行。

<details>
<summary>查看原文（34行）</summary>

```text
    - id: omd-proposals
      name: 'oh-my-dsh/proposals'

    # Distill session-verified procedures into durable skills; writes go
    # through the proposal plane and the upstream skill watcher picks them up.
    - id: omd-skill-forge
      name: 'oh-my-dsh/skill-forge'

    - id: omd-mcp-control
      name: 'oh-my-dsh/mcp-control'

    # Session-scoped curated plugins stay inert until an approved proposal
    # mounts one exact-pinned entry from the curated bank.
    - id: omd-plugin-control
      name: 'oh-my-dsh/plugin-control'

    # Agent-authored session plugins: full source rides an approval-gated
    # proposal; nothing is written or mounted without an approved apply.
    - id: omd-plugin-forge
      name: 'oh-my-dsh/plugin-forge'

    # Frozen-suite scoring: snapshot, run, compare, show. Does not apply
    # proposals or write the curated catalog.
    - id: omd-harness-eval
      name: 'oh-my-dsh/harness-eval'

    # Durable bandit over promote/forge/unload/save. Suggests only; never applies.
    - id: omd-harness-opt
      name: 'oh-my-dsh/harness-opt'

    # Read-only unified search across tools, skills, commands, MCP servers,
    # and curated plugins. Activation still goes through the control tools.
    - id: omd-capability-discovery
      name: 'oh-my-dsh/capability-discovery'
```

</details>

**依据 7 · 源码核查**：[packages/harness-eval/src/index.ts:247-268](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/harness-eval/src/index.ts#L247-L268)

实际评估运行写入得分、执行树和轨迹等工件。

<details>
<summary>查看原文（22行）</summary>

```text
        intervention: request.intervention,
      })
      interpreted.score.duration_ms = Date.now() - started
      const { run_id } = await writeRun(roots, {
        task_id: request.task_id,
        snapshot_digest: request.snapshot_digest,
        suite_digest: suite,
        intervention: request.intervention,
        score: interpreted.score,
        tree: interpreted.tree,
        traces: interpreted.traces,
        meta: { task_id: request.task_id, snapshot_digest: request.snapshot_digest },
      })
      return envelope(
        'run',
        {
          run_id,
          task_id: request.task_id,
          snapshot_digest: request.snapshot_digest,
          condition_digest: conditionDigest(request.snapshot_digest, request.intervention),
          pass: interpreted.score.pass,
          intervention: request.intervention,
```

</details>

**依据 8 · 源码核查**：[packages/harness-opt/src/index.ts:53-60](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/harness-opt/src/index.ts#L53-L60)

优化模块声明只建议后续动作，不直接应用提案。

```text
    ctx.systemPrompt.section({
      name: 'omd:harness-opt',
      order: 114,
      text:
        'Call opt_control suggest to pick the next harness mutation from a durable policy. ' +
        'The reply is one arm and a next tool call — never an apply. ' +
        'Promote still needs eval_control compare mode=diff and mode=ablate. ' +
        'opt_control never writes source, skills, or presets/plugins.json.',
```

**依据 9 · 源码核查**：[packages/plugin-forge/src/index.ts:719-743](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/plugin-forge/src/index.ts#L719-L743)

晋升检查存档摘要和可用的评估条件。

<details>
<summary>查看原文（25行）</summary>

```text
    const target = resolveForgedPluginTarget(scope, name, roots)
    const state = await readForgedPlugin(target)
    if (!state) throw new Error(`no forged plugin "${name}" in ${scope} scope`)
    if (!state.digestMatches || state.source === undefined) {
      throw new Error(
        `forged plugin "${name}" source does not hash to its stored digest; ` +
          'forge a fresh revision before promoting',
      )
    }
    const report = await scanPluginSource(state.source)
    const evalRuntime = this.ctx.get('harnessEval') as
      | {
          roots(owner: Agent): { dshHome: string; workspace?: string; bundledTasks: string }
          assertPromotionAllowed(
            roots: { dshHome: string; workspace?: string; bundledTasks: string },
            pluginRef: string,
          ): Promise<unknown>
        }
      | undefined
    if (evalRuntime) {
      await evalRuntime.assertPromotionAllowed(
        evalRuntime.roots(agent),
        capabilityRef('plugin', `forged/${scope}/${name}`),
      )
    }
```

</details>

**依据 10 · 源码核查**：[packages/plugin-forge/src/index.ts:752-782](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/plugin-forge/src/index.ts#L752-L782)

晋升创建独立提案，应用时再次核对摘要，写入审查材料。

<details>
<summary>查看原文（31行）</summary>

```text
    const reviewedDigest = state.meta.digest
    return this.ctx.proposals.create(agent, {
      kind: 'plugin-promote',
      title: `Promote forged plugin "${state.meta.slug}" to a catalog pull-request draft`,
      summary:
        `Write an audit packet under ${target.directory}/promotions/. ` +
        'Runtime never writes presets/plugins.json. ' +
        FORGED_PRIVILEGE_WARNING,
      effects: [
        {
          type: 'plugin-promote',
          target: `${state.meta.slug}@${state.meta.digest.slice(0, 12)}`,
          summary:
            'Assemble a human-reviewed promotion packet. Does not write the curated catalog.',
          details: jsonSafe({
            ...packet,
            catalogPath: 'presets/plugins.json',
            writesCatalog: false,
          }),
        },
      ],
      signal: this.lifecycle.signal,
      commit: async () => {
        const fresh = await readForgedPlugin(target)
        if (!fresh || fresh.meta.digest !== reviewedDigest) {
          throw new Error(
            `forged plugin "${name}" changed after the proposal was prepared; ` +
              'prepare a fresh promotion packet',
          )
        }
        const written = await writePromotionPacket(target, packet)
```

</details>

#### 缺口

- 未在宿主执行询问、拒绝和中途失败
  **影响**：已知有接线，不证明每一种底层动作的撤回能力
  **进一步探讨**：用无副作用或可丢弃的样件，分别核查拒绝、正常提交和受控失败

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 升级、回滚与已有配置给试用带来哪些负担？

**研究主题**：效果与总成本、采用判断

#### 完整回答

合适的试用者已有一个可回退的官方 DSH，能在自己认可的 Node 和系统上比较组合。第一次用项目副本核对实际启用行、命令和权限。持续维护涉及上游固定版本、两种渠道、可选模块授权和与其他私有插件交互。便携版保存 current 与 previous 版本，更新有事务记录，恢复读实际 current 符号链接判定切换是否完成；没有上一版本或目标目录丢失就明确拒绝回滚。回滚代码处理版本与归档链接，不由它恢复用户此前手工改写过的项目数据。发现实际宿主与原任务不兼容、关键配置不符合审批要求或无回滚目标时，退出到原版 DSH，核查项目工件和 profile，而不是在生产配置反复运行 setup。

即便只有只读项目任务，启动器也可能先安装或修复 profile。因此必须先隔离并核验 DSH_HOME，再做任何安装、修复或启动。便携版与 npm 版不并用同一目录。无法隔离时只观察源码。只在此范围试读，发现、提案审阅和提交是不同动作，评估执行或晋升另行核对。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:60-74](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/package.json#L60-L74)

构建命令与上游 DSH 依赖钉版本。

<details>
<summary>查看原文（15行）</summary>

```text
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "test": "npm run build && node --test --test-concurrency=1 tests/*.test.mjs",
    "typecheck": "tsc -p tsconfig.json",
    "prepack": "npm run build",
    "prepare": "husky",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  },
  "dependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh": "0.1.0-rc.8",
    "@deepseek-ai/dsh-agent": "0.1.0-rc.8",
    "@deepseek-ai/dsh-commands": "0.1.0-rc.8",
    "@deepseek-ai/dsh-fs": "0.1.0-rc.8",
```

</details>

**依据 2 · 作者声明**：[README.zh.md:28-30](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/README.zh.md#L28-L30)

作者限定便携平台和 Node 组合。

```text
## 快速开始

便携版发行包自带 Node.js 运行时和生产依赖闭包，支持 **macOS arm64** 和 **Linux x64（glibc）**。无需系统 Node.js、npm、pnpm 或 root 权限。CI 覆盖 Linux 与 macOS（Node 22、24）。原生 Windows 不受支持，请使用 [WSL2](#windows-wsl2)。
```

**依据 3 · 源码核查**：[bin/distribution-state.js:107-151](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/distribution-state.js#L107-L151)

恢复只按可见安装链接和事务收敛。

<details>
<summary>查看原文（45行）</summary>

```text
export function reconcileTransactions(installRoot) {
  const state = readInstallState(installRoot)
  if (!state.openTransaction) {
    return { recovered: false, activeVersion: state.currentVersion }
  }

  const currentLink = join(installRoot, 'current')
  let currentTargetVersion = null
  if (existsSync(currentLink)) {
    try {
      const rawTarget = readlinkSync(currentLink)
      currentTargetVersion = rawTarget.replace(/^versions\//, '')
    } catch {}
  }

  const tx = state.openTransaction
  let resolvedCurrent = state.currentVersion
  let resolvedPrevious = state.previousVersion

  if (currentTargetVersion === tx.candidateVersion) {
    // Current switch succeeded
    resolvedCurrent = tx.candidateVersion
    resolvedPrevious = tx.oldCurrent
  } else if (currentTargetVersion === tx.oldCurrent) {
    // Current switch never completed
    resolvedCurrent = tx.oldCurrent
    resolvedPrevious = tx.oldPrevious
  }

  const resolvedPreviousDir = resolvedPrevious
    ? join(installRoot, 'versions', resolvedPrevious)
    : null
  if (resolvedPrevious && resolvedPreviousDir && existsSync(resolvedPreviousDir)) {
    atomicSymlink(installRoot, `versions/${resolvedPrevious}`, 'previous')
  } else {
    try {
      unlinkSync(join(installRoot, 'previous'))
    } catch (error) {
      if (error.code !== 'ENOENT') throw error
    }
  }

  const nextState = {
    ...state,
    currentVersion: resolvedCurrent,
```

</details>

**依据 4 · 源码核查**：[bin/distribution-state.js:206-238](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/distribution-state.js#L206-L238)

前一版本目录存在才有回退路径。

<details>
<summary>查看原文（33行）</summary>

```text
export function rollbackToPreviousVersion(installRoot) {
  const state = readInstallState(installRoot)
  const current = state.currentVersion
  const previous = state.previousVersion
  if (!previous) {
    throw new Error('no rollback target available: no previous version is recorded')
  }

  const previousDir = join(installRoot, 'versions', previous)
  if (!existsSync(previousDir)) {
    throw new Error(`cannot rollback: version directory ${previousDir} is missing`)
  }

  beginInstallTransaction(installRoot, {
    op: 'rollback',
    candidateVersion: previous,
    oldCurrent: current,
    oldPrevious: previous,
  })

  // Swap links: current -> previous version, previous -> old current version
  atomicSymlink(installRoot, `versions/${current}`, 'previous')
  atomicSymlink(installRoot, `versions/${previous}`, 'current')

  const nextState = {
    ...state,
    currentVersion: previous,
    previousVersion: current,
    updatedAt: new Date().toISOString(),
    openTransaction: null,
  }
  writeInstallState(installRoot, nextState)
  return { from: current, to: previous }
```

</details>

**依据 5 · 源码核查**：[bin/omd:288-305](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L288-L305)

自动 setup 是对应 profile 依赖修复而非产品验收。

<details>
<summary>查看原文（18行）</summary>

```text
function profileReady(name) {
  const mode = distributionContext()
  if (mode.mode === 'portable') {
    return portableProfileReady(join(dshHome, 'profiles', name), portableNodeModulesTarget(mode))
  }
  return existsSync(join(dshHome, 'profiles', name, 'node_modules', 'oh-my-dsh'))
}

function ensureProfile(name) {
  if (profileReady(name)) return
  const state = profileRuntimeState(name)
  if (state === 'stale-tree' || state === 'stale-link') {
    console.log(`omd: profile ${name} is not linked to this portable closure; relinking now.`)
  } else {
    console.log(`omd: profile ${name} is not installed; setting it up now.`)
  }
  setup()
}
```

</details>

**依据 6 · 源码核查**：[bin/omd:52-56](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L52-L56)

默认使用当前用户的真实状态目录，项目副本不改变这个默认值。

```text
const require = createRequire(import.meta.url)
const packageRoot = resolve(dirname(fileURLToPath(import.meta.url)), '..')
const manifest = JSON.parse(readFileSync(join(packageRoot, 'package.json'), 'utf8'))
const dshHome = resolve(process.env.DSH_HOME || join(homedir(), '.dsh'))
const omdConfigPath = join(dshHome, 'omd.json')
```

#### 缺口

- 便携升级和原 profile 回退未运行
  **影响**：不能确认用户修改和未审核效果可一并恢复
  **进一步探讨**：在可抛弃目录验证一次有效回退和一次候选缺失时的拒绝日志

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否降低跨组合升级的核验负担？

**研究主题**：新假设与验证

#### 完整回答

现有组合把只读能力索引与安装当前版本分开，但二者没有共同展示某个特定宿主版本下的实际启用状态。可设想给两个隔离 profile 生成一条包含有效宿主版本、实际生效模块和一次任务回读结果的比对记录，比较更新前后的差异。测量维护者能否发现偏离、花多少时间、是否能回退原版启动；对照组沿用当前 profile 检查和手工对照。若实际启用能力不能可靠得到，或新功耗和试验时长超过人工核对节省，就暂不采用。该比较面当前未实现。

#### 证据与依据

**依据 1 · 源码核查**：[bin/omd:279-305](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/omd#L279-L305)

当前 profile 检查主要识别依赖和闭包。

<details>
<summary>查看原文（27行）</summary>

```text
function profileRuntimeState(name) {
  const mode = distributionContext()
  const profileDir = join(dshHome, 'profiles', name)
  if (mode.mode === 'portable') {
    return portableProfileState(profileDir, portableNodeModulesTarget(mode))
  }
  return existsSync(join(profileDir, 'node_modules', 'oh-my-dsh')) ? 'linked' : 'missing'
}

function profileReady(name) {
  const mode = distributionContext()
  if (mode.mode === 'portable') {
    return portableProfileReady(join(dshHome, 'profiles', name), portableNodeModulesTarget(mode))
  }
  return existsSync(join(dshHome, 'profiles', name, 'node_modules', 'oh-my-dsh'))
}

function ensureProfile(name) {
  if (profileReady(name)) return
  const state = profileRuntimeState(name)
  if (state === 'stale-tree' || state === 'stale-link') {
    console.log(`omd: profile ${name} is not linked to this portable closure; relinking now.`)
  } else {
    console.log(`omd: profile ${name} is not installed; setting it up now.`)
  }
  setup()
}
```

</details>

**依据 2 · 源码核查**：[packages/capability-discovery/src/index.ts:272-282](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/packages/capability-discovery/src/index.ts#L272-L282)

已存在只读能力入口，可独立与发布状态对照。

<details>
<summary>查看原文（11行）</summary>

```text
    ctx.tools.register(
      defineTool({
        name: 'capability_search',
        description:
          'Search the unified capability catalog (tools, skills, commands, MCP servers, curated plugins, forged plugins) or show one stable ref. Read-only: never activates MCP servers or loads plugins. Zero-hit searches are recorded as capability gaps.',
        parameters: {
          action: {
            type: 'string',
            required: true,
            enum: ['search', 'show'],
            description: 'search ranks matching capabilities; show returns one ref.',
```

</details>

**依据 3 · 源码核查**：[bin/distribution-state.js:184-203](https://github.com/amplifthq/oh-my-dsh/blob/ff620e9a498778174966a4066389bdb8cf9121ce/bin/distribution-state.js#L184-L203)

更新持久化的是链接、版本和工件，不是宿主任务结果。

<details>
<summary>查看原文（20行）</summary>

```text
  // 2. Link current
  atomicSymlink(installRoot, `versions/${newCurrentVersion}`, 'current')

  // 3. Update state
  const nextArtifacts = { ...state.verifiedArtifacts }
  if (artifactRecord) {
    nextArtifacts[newCurrentVersion] = artifactRecord
  }

  const nextState = {
    schemaVersion: 1,
    currentVersion: newCurrentVersion,
    previousVersion:
      oldCurrent && oldCurrent !== newCurrentVersion ? oldCurrent : state.previousVersion,
    installedAt: state.installedAt || new Date().toISOString(),
    updatedAt: new Date().toISOString(),
    openTransaction: null,
    verifiedArtifacts: nextArtifacts,
  }
  writeInstallState(installRoot, nextState)
```

</details>

#### 缺口

- 假设尚未经过试用
  **影响**：不应作为已实现能力、使用收益或创新增量
  **进一步探讨**：按固定输入跑两个安装版本并记录异常检测及根因定位时长

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
