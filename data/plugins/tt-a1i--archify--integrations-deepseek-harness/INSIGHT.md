# Archify DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[fe63737](https://github.com/tt-a1i/archify/tree/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 101,418](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=101%2C418&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tt-a1i/archify) [![npm 30d 57,201](https://img.shields.io/static/v1?label=npm+30d&message=57%2C201&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh)
<!-- END META -->

> **功能**：为 DeepSeek Harness 的文件系统 Skill 提供器分发 Archify，支持生成仓库架构图与交互式说明页面。

> **亮点**：适配包把内置 Skill 源、包版本与验收宿主分开固定，能明确重建目标内容和升级起点。对使用 DSH 配置分发的团队，复用宿主提供器即可把固定版本送到各个试用 profile。[Q02](#research-q02) [Q04](#research-q04)

> **主要限制**：适配包更新以后，同名项目或个人 Skill 仍可能生效。应先辨认实际加载的正文与路径，再判断升级是否触达当前任务。[Q03](#research-q03)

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
  - [Q01 · 团队使用 DSH 分发 Archify 时，什么才算完成一次可交接的仓库制图？](#detail-section-11)
  - [Q02 · 宿主怎样实际找到包里的 Skill，何时会在加载前失败？](#detail-section-12)
  - [Q03 · 升级后为什么仍可能用到旧 Skill，退出会影响哪些状态？](#detail-section-13)
  - [Q04 · 此次发版能把哪些上游改动交到 DSH，三种版本如何查证？](#detail-section-14)
  - [Q05 · 什么人适合小范围试用，在哪一步判断投入或失败不可接受？](#detail-section-15)
  - [Q06 · 给团队增加有效来源回执能减少谁的误判？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH CLI 中反复交接仓库的开发团队，可按 profile 分发 Archify，让接手人从工作区打开架构图并沿源码复核主链。[Q01](#research-q01)

手工复制同版 Skill 仍可得到相同制图能力，但团队要另行约定版本与清理路径。包分发统一了该 profile 中的安装移除，制图结果仍需要逐张核对。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 固定 Archify Skill 分发 | 在 DSH profile 加载包内 Skill | 包可解析且实际定义不被意外副本覆盖 |
| 仓库架构图交接 | 返回规范 JSON 与 HTML 的工作区路径 | 由内置 Skill 与宿主 shell 产出，文件栏需要另行打开 |
| 仓库结构诊断 | 查看源证据与代码结构工作台 | 固定 Skill 指示明确请求后调用，与普通画图分开 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH CLI 0.2.2-rc.5、Node ^22.19.0 或 ≥24 | 本次试用范围 | 解释配置并加载提供器 | 沿用已经可用的制图办法 |
| 精确的 1.2.0 npm 包和隔离 profile | 是 | 定位包内 Skill | 先检查 profile 的包解析与配置组合 |
| 模型、可写工作区及渲染条件 | 实际制图必需 | 生成候选、校验并交接 | 先检查行为范围与文件路径 |
| 外部网络 | 仅相应功能 | 取得安装包或可选更新与品牌资源 | 使用已核实的本地归档和本地素材 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者记录精确 CLI、Node 和已有来源 | 隔离配置可识别，并能回查原状态 |
| 加载 | 宿主装入 1.2.0，开发者核对生效定义 | 路径和正文来自预期位置 |
| 交接 | Agent 用熟悉仓库生成规范 JSON 与 HTML | 接手人能从工作区打开并回查主链 |
| 退出 | 开发者仅移除试用配置中的适配包 | 原配置能启动，已有技能保留 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 包下载与运行环境资源未计量 | 核版本、配置及同名副本 | 需要隔离的精确宿主配置 |
| 持续 | 模型、渲染和保存费用未知 | 核对真实主链与文件，升级后重查来源 | 以可交接且可核对的一张图为单位 |
| 失败恢复 | 重试与排障使用的资源未知 | 识别问题在配置、校验还是文件交接，按需移除试用包 | 回读基础配置和原有 Skill |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分发版本 | 构建输入可定位到 adapter 与 Skill pin | 具体工作区实际加载哪一份 |
| 升级与退出 | 源码检查同配置升级及移除后可读状态 | Desktop 与其他宿主版本的结果 |
| 交接图与说明页 | 作者说明交付工作区文件，固定 Skill 有相关入口 | 同条件任务准确率、人工耗时与返工变化 |

> **思考**：适配包更新以后，同名项目或个人 Skill 仍可能生效。应先辨认实际加载的正文与路径，再判断升级是否触达当前任务。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：适配包把内置 Skill 源、包版本与验收宿主分开固定，能明确重建目标内容和升级起点。对使用 DSH 配置分发的团队，复用宿主提供器即可把固定版本送到各个试用 profile。[Q02](#research-q02) [Q04](#research-q04)

发布构建直接使用已提交的适配器字节，再把单独固定的 Skill 源装入包中。测试把已经安装、实际加载和可以退出拆成独立断言，对照的是实际加载正文和路径。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

适配包更新以后，同名项目或个人 Skill 仍可能生效。应先辨认实际加载的正文与路径，再判断升级是否触达当前任务。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用符合要求的 CLI 和独立配置试一条熟悉的请求链。记录安装前后的定义来源，并从工作区打开规范与 HTML。遇到来源不符或结果不可交接时，移除试用包并复查原工具链。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持固定 Skill 的挂载和打包机制，作者另有精确 CLI 的发行报告。用户工作区是否覆盖包内 Skill、真实交接效果及诊断回执收益仍需验证。

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/README.md、integrations/deepseek-harness/package.json、integrations/deepseek-harness/cordis.patch.yml、integrations/deepseek-harness/lib/index.js、integrations/deepseek-harness/scripts/pack.mjs、integrations/deepseek-harness/test/probe-skills.mjs、integrations/deepseek-harness/scripts/distribution-acceptance.mjs、integrations/deepseek-harness/release.json、integrations/deepseek-harness/scripts/release-source.mjs、.github/workflows/dsh.yml 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对固定适配器、官方发行记载及上游固定 Skill 的静态摘录。作者发布矩阵与本轮只读检查分属不同证据。本轮未核公开包字节、各类工作区状态、原生 Desktop 或真实升级。
- 下一步：针对同一仓库和模型，分别在测试配置加载包和手工 Skill。回读实际路径、正文摘要、可打开文件与主链依据，记录交接错误与耗时。未减少误判或试用无法干净退出时保留原方案。[Q05](#research-q05) [Q06](#research-q06)

**分析版本**

- **仓库**：[tt-a1i/archify](https://github.com/tt-a1i/archify)
- **版本号**：1.2.0（[固定提交 fe63737](https://github.com/tt-a1i/archify/tree/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可以为试用和升级增加只读的有效来源回执，记录包版本、实际来源类别与正文摘要。它借鉴现有测试探针，收益需通过路径误判和排障时间对照证实。[Q06](#research-q06)

针对同一仓库和模型，分别在测试配置加载包和手工 Skill。回读实际路径、正文摘要、可打开文件与主链依据，记录交接错误与耗时。未减少误判或试用无法干净退出时保留原方案。[Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 286 | — | — | 5321 |
| .js | source | 1 | 21 | 19 | 0 | — |
| .mjs | source | 5 | 994 | 890 | 43 | — |
| .mjs | test | 10 | 1181 | 1086 | 18 | — |

</details>

**活跃度**

[![Issue 未关闭 172](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=172&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 69](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=69&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=33&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 精确版本的隔离配置中，Archify 1.2.0 能否把可辨认来源的架构制图 Skill 交给团队，而不把已安装包、实际调用的 Skill 与真实交付效果混为一谈？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队使用 DSH 分发 Archify 时，什么才算完成一次可交接的仓库制图？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适用的是已经用 DSH CLI 做仓库交接、需要反复解释请求链和边界的开发者。用一个团队熟悉的真实仓库画一张图，要求候选规范 JSON 与独立 HTML 保存在可交接的工作区路径，另一位开发者能打开图并把主链、外部依赖和边界对应回源码。作者给出的操作是按名调用 Archify 并要求返回两个准确路径。普通 shell 已能生成文件，手工放同一版本的 Skill 也能得到相同制图能力。适配器增加的是按 DSH profile 安装、移除和定位固定包的方式，团队仍要用同样的证据复核图。Web 的 Produced Files 栏不会自动列出 shell 文件，要求路径是交付的一部分。内置 3.3.0 的 Skill 还把仓库结构诊断交给单独的代码分析入口，普通制图并不要求先跑诊断。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/README.md:170-185](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/README.md#L170-L185)

给出实际调用和工作区路径约定，明确 Web 文件栏不会接收普通 shell 文件。

<details>
<summary>查看原文（16行）</summary>

````text
## Invoke

Ask DSH to load Archify by name:

```text
Use the archify skill to map this repository's runtime architecture.
Show 8–12 core components, one primary path, external dependencies, and trust boundaries.
Put supporting detail in cards instead of adding more edges.
After delivery, return the exact workspace paths of the specification JSON and the HTML artifact.
```

Archify then runs through DSH's ordinary Skill, shell, and filesystem paths. Generated JSON and HTML are normal workspace files.

## Produced Files limitation

Files created by shell commands do **not** automatically appear in the Web Produced Files strip. Ask the agent to return the **exact workspace paths** of the specification JSON and the HTML artifact, then open those files from the workspace.
````

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/package.json:7-20](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/package.json#L7-L20)

包公开普通模块入口并分发 skills，文件清单没有 Web 客户端入口。

<details>
<summary>查看原文（14行）</summary>

```text
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "cordis.patch.yml",
    "skills",
    "README.md",
    "CHANGELOG.md",
    "LICENSE",
    "release.json"
  ],
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

唯一挂载目标是宿主文件系统 Skill 提供器。

```text
- insert:
    - id: archify-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: archify-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@tt-a1i/archify-dsh/package.json')), 'skills')
```

#### 缺口

- 缺少同一仓库、同一模型和验证标准下的交接对照。
  **影响**：无法判断文件完备率、图准确率或节时。
  **进一步探讨**：用相同的 Skill 版本分别经包与手工根交接，记录源链复核错误、返工及耗时。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主怎样实际找到包里的 Skill，何时会在加载前失败？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

宿主根据独立包清单启用 cordis.patch.yml，补丁直接插入宿主现成的 @deepseek-ai/dsh-skill-filesystem。包位置由当前 profile 的 baseUrl 经 Node 包解析得到，取可导出的 package.json 所在目录，再定到 skills。lib/index.js 有同类解析辅助函数及缺 baseUrl、缺包时的错误分支，补丁实际解析在 YAML 表达式里。这个表达式在宿主配置加载时执行，范围是 Node 内置的路径与模块解析，要求包在该 profile 可解析并具备已发布的 skills 文件。打包器把已固定的 archify 暂存到 skills/archify 并检查 tarball 确含 SKILL.md。未建包的 Git 源树没有那份生成目录。选择错 profile 或包未解析时应先检查安装与配置，制图模型不会修复宿主装载问题。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:7-20](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/package.json#L7-L20)

包清单导出 package.json 并列出补丁与 skills。

<details>
<summary>查看原文（14行）</summary>

```text
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "cordis.patch.yml",
    "skills",
    "README.md",
    "CHANGELOG.md",
    "LICENSE",
    "release.json"
  ],
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/package.json:40-44](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/package.json#L40-L44)

宿主补丁字段指向 cordis.patch.yml。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

直接挂载宿主提供器并从 profile 锚定解析。

```text
- insert:
    - id: archify-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: archify-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@tt-a1i/archify-dsh/package.json')), 'skills')
```

**依据 4 · 源码核查**：[integrations/deepseek-harness/lib/index.js:7-20](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/lib/index.js#L7-L20)

普通模块提供相似的解析辅助函数，错误包含缺少 baseUrl 或解析失败。

<details>
<summary>查看原文（14行）</summary>

```text
export function resolveArchifySkillRoot(profileBaseUrl) {
  if (!profileBaseUrl) {
    throw new Error('archify-dsh: missing DSH profile baseUrl for package resolution');
  }
  let manifestPath;
  try {
    manifestPath = createRequire(profileBaseUrl).resolve(`${PACKAGE_NAME}/package.json`);
  } catch (error) {
    throw new Error(
      `archify-dsh: cannot resolve ${PACKAGE_NAME}/package.json from the DSH profile`,
      { cause: error },
    );
  }
  return join(dirname(manifestPath), 'skills');
```

</details>

**依据 5 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:21-30](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/pack.mjs#L21-L30)

独立快照产生 skills/archify，再由 npm 打包。

<details>
<summary>查看原文（10行）</summary>

```text
try {
  stageAdapter(stage);
  releaseSnapshot(snapshot);
  stageCleanSkill({ repoRoot: snapshot, destination: path.join(stage, 'skills', 'archify') });


  const packed = spawnCliSync('npm', ['pack', '--json', '--ignore-scripts', '--pack-destination', stage], {
    cwd: stage,
    encoding: 'utf8',
  });
```

</details>

**依据 6 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:60-64](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/pack.mjs#L60-L64)

打包阶段检查必须出现的 SKILL.md 及其他发布文件。

```text
  const files = packMeta.files.map((file) => ({ path: file.path }));
  const packagedPaths = new Set(files.map(({ path: filePath }) => filePath.replace(/^package\//, '')));
  for (const required of ['package.json', 'release.json', 'cordis.patch.yml', 'README.md', 'CHANGELOG.md', 'LICENSE', 'lib/index.js', 'skills/archify/SKILL.md']) {
    if (!packagedPaths.has(required)) throw new Error(`DSH tarball is missing required file: ${required}`);
  }
```

**依据 7 · 作者声明**：[integrations/deepseek-harness/README.md:33-37](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/README.md#L33-L37)

作者说明表达式的宿主执行环境与实际激活入口。

```text
## Patch execution boundary

The `cordis.patch.yml` file is configuration consumed by the DSH host. Its `bundledSkillDir` value uses the host loader's `!!js` expression to resolve the installed package's `skills` directory when the entry is activated. This expression runs in the DSH host process, outside the agent sandbox; it is not an inert YAML value and should be treated as host-loaded code.

The current expression is intentionally limited to Node's built-in `path` and `module` helpers for package resolution. It does not fetch data, read credentials, spawn processes, or register another permission path. The normal `lib/index.js` resolver documents the same package-root logic, but the filesystem provider is mounted directly by the patch, so that module is not the activation hook for this bundle. Keep the published install exact-pinned and review any patch change as host-process code.
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 升级后为什么仍可能用到旧 Skill，退出会影响哪些状态？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

安装包与生效来源需要分开核查。补丁保留默认个人和项目根。发布验收脚本放入一份历史 Skill，要求读取到真实的文件路径和去 frontmatter 后的正文摘要，分别覆盖个人、项目、两者共存时项目优先，以及删除测试副本后恢复包内 Skill。同名影子不能靠 npm 版本或 skills.list 列出名称来辨认。宿主基础提供器同时活跃时，作者报告默认根会被两套提供器扫描和监听，并记同名覆盖告警。证据对应历史 CLI，不能由此断言本机或最新 CLI 的告警频率和监视行为。移除适配包以后，验收脚本要求配置不再包含包依赖或补丁、组合配置可读取，升级用例还要求基础文件系统提供器仍在。个人或项目旧 Skill、已经生成的工作区文件均应作为各自管理对象，不能据脚本断言卸载会删除用户文件或恢复用户所有状态。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

补丁启用默认根，解释出现多个可能来源的条件。

```text
- insert:
    - id: archify-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: archify-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@tt-a1i/archify-dsh/package.json')), 'skills')
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/test/probe-skills.mjs:16-34](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/test/probe-skills.mjs#L16-L34)

探针既查发现又读实际定义路径与正文摘要。

<details>
<summary>查看原文（19行）</summary>

```text
  do {
    list = await skills.list({ cwd });
    if (expectedNames.every((name) => list.some((skill) => skill.name === name))) break;
    if (Date.now() >= deadline) break;
    await sleep(pollMs);
  } while (true);
  const definitions = {};
  for (const name of expectedNames) {
    if (!list.some((skill) => skill.name === name)) continue;
    const definition = await skills.get(name, { cwd });
    if (!definition) continue;
    definitions[name] = {
      name: definition.name,
      provider: definition.provider,
      resourceBase: definition.resourceBase,
      path: definition.path,
      contentLength: definition.content?.length || 0,
      contentSha256: createHash('sha256').update(definition.content || '').digest('hex'),
    };
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:523-549](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L523-L549)

同名个人／项目副本、优先级与恢复的具体断言。

<details>
<summary>查看原文（27行）</summary>

```text
const personalShadow = path.join(agentsHome, 'skills', 'archify');
const projectShadow = path.join(workspace, '.agents', 'skills', 'archify');
async function verifyShadow(stage, expectedFile, expectedHash) {
  const { probe } = await probeProfile(PROFILE, stage);
  const definition = probe.definitions.archify;
  if (!definition?.path || sameEntry(expectedFile, definition.path).status !== 'match'
    || definition.contentSha256 !== expectedHash) {
    fail(stage, 'effective Archify body/path does not match the expected precedence', { definition, expectedFile });
  }
  pass(stage, { effectivePath: definition.path, contentSha256: definition.contentSha256 });
}
const oldBodyHash = createHash('sha256').update(oldBody).digest('hex');
for (const [label, root] of [['personal', personalShadow], ['project', projectShadow]]) {
  fs.mkdirSync(root, { recursive: true });
  fs.writeFileSync(path.join(root, 'SKILL.md'), oldSkillSource.stdout);
  await verifyShadow(`shadowing-${label}`, path.join(root, 'SKILL.md'), oldBodyHash);
  fs.rmSync(root, { recursive: true });
}
fs.mkdirSync(personalShadow, { recursive: true });
fs.mkdirSync(projectShadow, { recursive: true });
fs.writeFileSync(path.join(personalShadow, 'SKILL.md'), oldSkillSource.stdout);
fs.writeFileSync(path.join(projectShadow, 'SKILL.md'), oldSkillSource.stdout);
await verifyShadow('shadowing-project-over-personal', path.join(projectShadow, 'SKILL.md'), oldBodyHash);
fs.rmSync(projectShadow, { recursive: true });
fs.rmSync(personalShadow, { recursive: true });
await verifyShadow('shadowing-removal-restores-bundle', probeReceipt.definitions.archify.path,
  probeReceipt.definitions.archify.contentSha256);
```

</details>

**依据 4 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:551-568](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L551-L568)

正常移除后回读依赖、组合层及提供器。

<details>
<summary>查看原文（18行）</summary>

```text
const remove = dsh(['plugin', '--profile', PROFILE, 'remove', PACKAGE_NAME], { timeout: PLUGIN_MUTATION_TIMEOUT });
requireStatus('uninstall', remove, { command: `dsh plugin --profile ${PROFILE} remove ${PACKAGE_NAME}` });
const removedManifest = JSON.parse(fs.readFileSync(path.join(profileDir, 'package.json'), 'utf8'));
if ((removedManifest.dsh?.profile?.bundles || []).includes(PACKAGE_NAME)
  || removedManifest.dependencies?.[PACKAGE_NAME]) {
  fail('uninstall', 'adapter dependency or bundle layer remained after plugin remove', { removedManifest });
}
pass('uninstall', { bundles: removedManifest.dsh?.profile?.bundles || [] });

const baseBootDump = dsh(['--profile', PROFILE, '--dump-config']);
requireStatus('base-profile', baseBootDump, { command: 'dsh --dump-config after uninstall' });
const leftover = parseDump(baseBootDump.stdout).rows.filter((row) => (
  row.id === 'archify-skill-filesystem' || row.config.providerName === 'archify-plugin'
));
if (leftover.length > 0) {
  fail('base-profile', 'uninstalled profile still contains the Archify provider', { leftover });
}
pass('base-profile', { bundles: removedManifest.dsh?.profile?.bundles || [] });
```

</details>

**依据 5 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:646-658](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L646-L658)

升级后移除的分支明确检查基础 provider。

<details>
<summary>查看原文（13行）</summary>

```text
  requireStatus(`upgrade-uninstall-${PREVIOUS_RELEASE.version}`, dsh(['plugin', '--profile', UPGRADE_PROFILE, 'remove', PACKAGE_NAME], {
    timeout: PLUGIN_MUTATION_TIMEOUT,
  }));
  const afterUpgrade = JSON.parse(fs.readFileSync(path.join(dshHome, 'profiles', UPGRADE_PROFILE, 'package.json'), 'utf8'));
  const afterUpgradeDump = dsh(['--profile', UPGRADE_PROFILE, '--dump-config']);
  requireStatus(`upgrade-uninstall-${PREVIOUS_RELEASE.version}`, afterUpgradeDump);
  const afterRows = parseDump(afterUpgradeDump.stdout).rows;
  if (afterUpgrade.dependencies?.[PACKAGE_NAME] || (afterUpgrade.dsh?.profile?.bundles || []).includes(PACKAGE_NAME)
    || afterRows.some((row) => row.id === 'archify-skill-filesystem' || row.config.providerName === 'archify-plugin')
    || !afterRows.some((row) => row.id === 'skill-filesystem')) {
    fail(`upgrade-uninstall-${PREVIOUS_RELEASE.version}`, 'upgraded plugin did not uninstall cleanly while preserving the base profile');
  }
  pass(`upgrade-uninstall-${PREVIOUS_RELEASE.version}`, { profile: UPGRADE_PROFILE, bundles: afterUpgrade.dsh?.profile?.bundles || [] });
```

</details>

**依据 6 · 作者声明**：[integrations/deepseek-harness/README.md:17-31](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/README.md#L17-L31)

作者说明优先级、旧版默认根变更和重复扫描的历史 CLI 复现场景。

<details>
<summary>查看原文（15行）</summary>

```text
## Which Archify actually loads?

On a supported host, personal and project Skill sources outrank the bundled snapshot. An existing same-name `archify` can therefore shadow the bundle, even after the plugin has upgraded successfully. Upgrading the plugin does **not** necessarily upgrade the effective Skill. The acceptance matrix must check the actual loaded body and source path for older personal and project copies, then check that removing only the disposable test copy restores the bundled body. A version in the installed package alone is insufficient evidence.

When diagnosing a real installation, inspect the effective `archify` source path and version before changing anything. Updating or removing a personal/project copy is a separate user-controlled action; do not delete live Skills automatically to make the bundle win.

## Default Skill roots

Published **1.1.0** sets `includeDefaultRoots: true`, retaining the host's default personal and project roots alongside the packaged Archify root. The provider name and bundle directory are unchanged. Published **1.0.0** set `includeDefaultRoots: false`; when its `archify-plugin` provider was the profile's only live filesystem Skill source, personal and project Skills disappeared while Archify remained available. That was reported on macOS Desktop `0.2.0-rc.2` in [#906](https://github.com/tt-a1i/archify/issues/906) and is fixed by 1.1.0.

The same `true` has a cost where the host's own `skill-filesystem` row is already live. Both providers then scan the same four default roots in the same registry layer, so the host logs one shadowing warning per personal or project Skill on every uncached catalog read even though only one copy exists on disk, and both providers keep a watcher on each of those roots. The warning reads `skill "<name>" from <source> ignored because a higher-priority skill already exists`. On the `web` template the global `archify-plugin` provider also carries the default roots into every preset scope, including presets whose own `skill-filesystem` sets `includeDefaultRoots: false`. That tradeoff is reported in [#1336](https://github.com/tt-a1i/archify/issues/1336) and reproduced against the pinned `0.2.1-rc.2` host with four fixture Skills: four warnings on the first read and four again after one invalidation. There is no patch-side switch for it; the provider flag is all-or-nothing, so removing the duplication needs a host-side change.

The acceptance script seeds distinct Skills in both DSH and shared-agent personal/project roots and checks their actual loaded bodies and paths after clean installation and same-profile upgrade. It repeats those checks with the base filesystem provider disabled, so the Archify provider must preserve the roots by itself. The immutable 0.1.0 and 1.0.0 upgrade baselines retain their original `false` expectation; 1.1.0 requires `true`.

The 1.2.0 automated checks target the exact npm CLI host in `release.json` (`0.2.2-rc.5`), retaining `includeDefaultRoots: true` from 1.1.0. Neither 1.1.0 (`0.2.1-rc.2`) nor 1.2.0 establishes macOS Desktop `0.2.0-rc.2` acceptance or explains why the reporter's original provider was inactive. That native Desktop verification remains pending, and no support range is claimed for all `0.2.x` hosts.
```

</details>

#### 缺口

- 目标工作区加载的正文和实际路径、0.2.2-rc.5 在多默认根时的行为尚无本次观察。
  **影响**：决定团队升级是否实际生效以及检索冗余是否可接受。
  **进一步探讨**：在隔离配置分别用空工作区与测试同名副本，复查实际加载路径、正文摘要和组合配置。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 此次发版能把哪些上游改动交到 DSH，三种版本如何查证？

**研究主题**：工程质量与复用、贡献与相对优势

#### 完整回答

外层清单为 1.2.0，release.json 将内置源码锁到 af3aaf3c36762f2afb62a4a09533f6c7273b07e5（Archify 3.3.0），验收宿主精确到 0.2.2-rc.5。release-source 从 Git 对象读取已提交的适配器文件，按另一个固定提交准备 Skill，再校验它的版本。包的 MIT 声明与复制进包的 Skill 授权说明分别适用。直接读取内置 pin 的静态原件确认：该版 SKILL.md 已描述独立 Code Analysis 和引导式演示，check-render-output.mjs 56–63 行已有等待 JSON 回执写完再退出的 explainer 分支。它随固定源码进入发布构建输入，读者仍应按实际归档确认运行字节。源文件证据随交付中的 PINNED-SKILL-EVIDENCE.json 保留。作者把三平台发布验收绑定到已发布的独立 tag 和包摘要。当前脚本明确把 1.1.0 添入旧版基线并核对升级前后的 Skill 字节，尝试 doctor、demo 和移除。CI 使用 Node 22、pnpm 10 和适配器清单，设置变更专属发布流水线，不能提高 Desktop 或其他版本的兼容范围。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:1-5](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/package.json#L1-L5)

外层包名称和 1.2.0 版本。

```text
{
  "name": "@tt-a1i/archify-dsh",
  "version": "1.2.0",
  "description": "Opt-in DeepSeek Harness Skill-only bundle for the Archify architecture-diagram skill.",
  "license": "MIT",
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/release.json:1-5](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/release.json#L1-L5)

Skill 源提交、Skill 版本和目标 CLI 分开固定。

```text
{
  "sourceCommit": "af3aaf3c36762f2afb62a4a09533f6c7273b07e5",
  "skillVersion": "3.3.0",
  "dshVersion": "0.2.2-rc.5"
}
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/release-source.mjs:37-51](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/release-source.mjs#L37-L51)

装配只读提交中的普通 Git blob 并解析清单、发布 pin。

<details>
<summary>查看原文（15行）</summary>

```text
// Capture Git blobs, not working-tree paths: local edits and symlink swaps cannot
// change the package identified by adapterCommit.
validatePortablePathSet(adapterEntries.map((entry) => entry.relative), { profile: 'archive' });
const adapterFiles = new Map(adapterEntries.map((entry) => {
  if (entry.mode === '120000') {
    throw new Error(`refusing to package committed DSH adapter symlink: ${entry.relative}`);
  }
  if (entry.type !== 'blob' || !['100644', '100755'].includes(entry.mode)) {
    throw new Error(`DSH adapter input must be a regular Git file: ${entry.relative} (${entry.mode})`);
  }
  return [entry.relative, { ...entry, content: readGit(['cat-file', 'blob', entry.objectId]) }];
}));

export const manifest = JSON.parse(adapterFiles.get('package.json').content.toString('utf8'));
export const release = JSON.parse(adapterFiles.get('release.json').content.toString('utf8'));
```

</details>

**依据 4 · 源码核查**：[integrations/deepseek-harness/scripts/release-source.mjs:78-93](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/release-source.mjs#L78-L93)

只从已固定源码 checkout，并校验 Skill 版本。

<details>
<summary>查看原文（16行）</summary>

```text
export function releaseSnapshot(destination) {
  // A separate checkout gives the canonical stager a real index, preserves Git
  // modes, and cannot include uncommitted or untracked files from the caller.
  for (const args of [
    ['clone', '--shared', '--no-checkout', '--', repoRoot, destination],
    ['-C', destination, '-c', 'core.autocrlf=false', 'checkout', '--detach', release.sourceCommit],
  ]) {
    const result = spawnCliSync('git', args, { cwd: repoRoot, encoding: 'utf8' });
    if (result.error || result.status !== 0) {
      throw new Error(`unable to read DSH source ${release.sourceCommit}: ${result.stderr || result.error?.message}`);
    }
  }
  const skill = JSON.parse(fs.readFileSync(path.join(destination, 'archify', 'package.json'), 'utf8'));
  if (skill.version !== release.skillVersion) {
    throw new Error(`DSH Skill version mismatch: ${skill.version} != ${release.skillVersion}`);
  }
```

</details>

**依据 5 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:18-37](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L18-L37)

升级矩阵同时保存旧包版本、Skill 版本、默认根布尔值及完整性。

<details>
<summary>查看原文（20行）</summary>

```text
const DSH_RELEASE_REF = release.sourceCommit;
const DSH_PACKAGE_NAME = '@deepseek-ai/dsh';
const DSH_SPEC = `${DSH_PACKAGE_NAME}@${release.dshVersion}`;
const PROFILE = 'archify-dsh-acceptance';
const PREVIOUS_RELEASES = Object.freeze([{
  version: '0.1.0',
  skillVersion: '2.14.0',
  includeDefaultRoots: false,
  integrity: 'sha512-D8fDqV6DV/vo80Gj/3rgidd+hwBbhTVncaVoD5Uhh+DbgYlEoQQOmBVbhU5HW33wE5OqJP/2HkTRPJ0hf7W0tA==',
}, {
  version: '1.0.0',
  skillVersion: '3.0.1',
  includeDefaultRoots: false,
  integrity: 'sha512-ae5L+SyZngy3EzYnWHHfccAYJCZh5e9MTkEBh7mrwTMfpwpFtkIhiOg2vI5xnluCS8CSb+Ne1hi1kOWRQQtGBQ==',
}, {
  version: '1.1.0',
  skillVersion: '3.2.0',
  includeDefaultRoots: true,
  integrity: 'sha512-UgC/xWfN9lh+ns0unXd5/+o5k9NdWGjar2stGtp4nPGdDw7eP1oiLqcLJusQhaaQKCqRyBvAn+HdKSsyR0zPWw==',
}]);
```

</details>

**依据 6 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:590-602](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L590-L602)

校验安装树的文件清单和字节逐一一致。

<details>
<summary>查看原文（13行）</summary>

```text
  async function verifyUpgradeProfile(stage, version, skillVersion, expectedRoot, includeDefaultRoots) {
    const root = path.join(dshHome, 'profiles', UPGRADE_PROFILE);
    const installed = path.join(root, 'node_modules', '@tt-a1i', 'archify-dsh');
    const pkg = JSON.parse(fs.readFileSync(path.join(installed, 'package.json'), 'utf8'));
    const skill = path.join(installed, 'skills', 'archify');
    const skillPkg = JSON.parse(fs.readFileSync(path.join(skill, 'package.json'), 'utf8'));
    if (pkg.name !== PACKAGE_NAME || pkg.version !== version || skillPkg.version !== skillVersion) {
      fail(stage, 'installed upgrade identity mismatch', { version: pkg.version, skillVersion: skillPkg.version });
    }
    const expectedFiles = listRelativeFiles(expectedRoot);
    if (JSON.stringify(listRelativeFiles(installed)) !== JSON.stringify(expectedFiles)
      || expectedFiles.some((file) => !fs.readFileSync(path.join(installed, file)).equals(fs.readFileSync(path.join(expectedRoot, file))))) {
      fail(stage, 'installed upgrade payload differs from the verified tarball');
```

</details>

**依据 7 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:629-645](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L629-L645)

在同一测试 profile 升级，再从实际安装 Skill 目录调用冒烟命令。

<details>
<summary>查看原文（17行）</summary>

```text
  requireStatus(`upgrade-baseline-install-${PREVIOUS_RELEASE.version}`, dsh(['plugin', '--profile', UPGRADE_PROFILE, 'add', previousTarball], {
    timeout: PLUGIN_MUTATION_TIMEOUT,
  }));
  await verifyUpgradeProfile(`upgrade-baseline-load-${PREVIOUS_RELEASE.version}`, PREVIOUS_RELEASE.version, PREVIOUS_RELEASE.skillVersion,
    path.join(previousRoot, 'package'), PREVIOUS_RELEASE.includeDefaultRoots);
  requireStatus(`plugin-upgrade-${PREVIOUS_RELEASE.version}`, dsh(['plugin', '--profile', UPGRADE_PROFILE, 'add', tarball], {
    timeout: PLUGIN_MUTATION_TIMEOUT,
  }));
  const upgradedSkill = await verifyUpgradeProfile(`plugin-upgrade-load-${PREVIOUS_RELEASE.version}`, PACKAGE_VERSION, release.skillVersion,
    path.join(inspectRoot, 'package'), true);
  for (const args of [['doctor'], ['demo', path.join(workspace, 'upgraded-smoke')]]) {
    requireStatus(`upgraded-skill-smoke-${PREVIOUS_RELEASE.version}`, run(process.execPath, [path.join(upgradedSkill, 'bin', 'archify.mjs'), ...args], {
      cwd: workspace,
      timeout: 120_000,
    }));
  }
  pass(`upgraded-skill-smoke-${PREVIOUS_RELEASE.version}`, { from: PREVIOUS_RELEASE.version, to: PACKAGE_VERSION, commands: ['doctor', 'demo'] });
```

</details>

**依据 8 · 源码核查**：[.github/workflows/dsh.yml:77-105](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/.github/workflows/dsh.yml#L77-L105)

发行矩阵绑定三个平台、Node 22 与 pnpm 10，并执行真实 tarball 验收的脚本。

<details>
<summary>查看原文（29行）</summary>

```text
  adapter-release:
    name: adapter release (${{ matrix.os }})
    needs: contract
    if: >-
      github.event_name == 'workflow_dispatch' && inputs.adapter_release
      || startsWith(github.ref, 'refs/tags/archify-dsh-v')
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    timeout-minutes: 40
    steps:
      - uses: actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09 # v5.1.0
        with:
          fetch-depth: 0
      - uses: actions/setup-node@a0853c24544627f65ddf259abe73b1d18a591444 # v5.0.0
        with:
          package-manager-cache: false
          node-version: 22
      - uses: pnpm/action-setup@fc06bc1257f339d1d5d8b3a19a8cae5388b55320 # v5.0.0
        with:
          version: 10
          package_json_file: integrations/deepseek-harness/package.json
      - name: Adapter staging regressions on the release host
        run: node --test integrations/deepseek-harness/test/adapter-staging.test.mjs
        shell: bash
      - name: Real DSH distribution acceptance
        run: node integrations/deepseek-harness/scripts/distribution-acceptance.mjs
```

</details>

**依据 9 · 作者声明**：[integrations/deepseek-harness/README.md:145-154](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/README.md#L145-L154)

作者给出包摘要、tag、CLI 组合及历史验收边界。

<details>
<summary>查看原文（10行）</summary>

```text
The first row is the current **1.2.0** release. The remaining rows are historical 1.1.0 and 1.0.0 evidence (1.0.0 tarball SHA256 `d009c4709000915e254d709b8f023b20d2cced142cd086e56f03d96baf370b50`, adapter tag commit `594f6087358610bd16e64e5602976020871b6bff`); they are not re-certified by this documentation revision.

| Exact host / carrier | Environment and procedure | Evidence / status |
| --- | --- | --- |
| Published **1.2.0** tarball, SHA256 `6dbe684f5723d7ea07b1d66a0d3b1d4f810f4c58b889d3f2db1ea41d1f4d342a`, adapter tag commit `428ca6765`, Archify 3.3.0 | Three-platform tag gate on `@deepseek-ai/dsh@0.2.2-rc.5`, Node 22: adapter staging regressions and the real tarball install, discovery/full load, `doctor`/`demo`, package smoke, uninstall, and same-profile upgrades from 0.1.0, 1.0.0, and 1.1.0, plus npm Trusted Publishing (OIDC provenance). The same script also passed on macOS under Node 22.23.3. No running Desktop updater. | Current support baseline: [three-platform tag gate & npm publish](https://github.com/tt-a1i/archify/actions/runs/45095276646), [release record dated 2026-11-23](https://github.com/tt-a1i/archify/releases/tag/archify-dsh-v1.2.0). |
| Published **1.1.0** tarball, SHA256 `e65d77e4d7ca34562d33f22480b0b4eae2b1e51ef13cd542c2618b228830b20d`, adapter tag commit `cfca6b601`, Archify 3.2.0 | Three-platform tag gate on `@deepseek-ai/dsh@0.2.1-rc.2`, Node 22: adapter staging regressions and the real tarball install, discovery/full load, `doctor`/`demo`, package smoke, uninstall, and same-profile upgrades from both 0.1.0 and 1.0.0. The same script also passed on macOS under official Node 22.23.2. No running Desktop updater. | Previous support baseline: [three-platform tag gate](https://github.com/tt-a1i/archify/actions/runs/42499004935), [release record dated 2026-11-08](https://github.com/tt-a1i/archify/releases/tag/archify-dsh-v1.1.0). |
| Official npm CLI `0.1.2-rc.1` | Linux/macOS/Windows, Node 22, isolated profiles; clean install, load, installed CLI smoke, 0.1.0 → 1.0.0 upgrade, uninstall/base-profile preservation. No running Desktop updater. | Published support baseline: [three-platform tag gate](https://github.com/tt-a1i/archify/actions/runs/37219862967), [release record dated 2026-10-04](https://github.com/tt-a1i/archify/releases/tag/archify-dsh-v1.0.0). |
| Official npm CLI `0.2.0-rc.2` | macOS, Node 26.8.1, pnpm 11.5.2, isolated `web` profile; clean install, unique discovery/full load, `doctor`/`demo`, uninstall, same-profile 0.1.0 → 1.0.0 upgrade and repeat checks. CLI probes stop before package mutation. | Passed in the 2026-10-05 investigation; [maintainer evidence](https://github.com/tt-a1i/archify/issues/716#issuecomment-5991963398). Reused, not an expansion of support. |
| Official npm CLI `0.2.1-alpha.1` | Same isolated macOS procedure and Node/pnpm versions as the preceding row. | Passed in the same [2026-10-05 investigation](https://github.com/tt-a1i/archify/issues/716#issuecomment-5991963398); reused, not an expansion of support. |
| Other OS/Node combinations on these 0.2 hosts; packaged Electron Desktop | Not covered by the two macOS CLI experiments. Reporter: Windows 11 build 26200, Desktop `0.2.0-rc.2`, separate CLI `0.2.1-alpha.1`, updater `1.6.4`; new adapter not yet installed when reported. | Pending native acceptance and exact Desktop binary/command provenance in [#716](https://github.com/tt-a1i/archify/issues/716). No Windows/Desktop success claim. |
```

</details>

#### 缺口

- 本轮未独立下载 1.2.0 tarball 核对回执文件字节或检查发布运行原始日志。
  **影响**：能确认 pin 内容及构建路径，不能确认分发字节或真实 CLI 结果。
  **进一步探讨**：获取精确发布归档及作者报告的校验摘要，核查归档内 Skill 版本和该文件内容。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么人适合小范围试用，在哪一步判断投入或失败不可接受？

**研究主题**：效果与总成本、采用判断

#### 完整回答

建议已有符合 Node 约束和精确 DSH CLI 的开发者，在隔离 web profile 用一条熟悉的仓库主链试用。先记录当前 Skill 路径，安装精确版本并核对实际读取的定义。如果同名副本改变命中的内容，保留现有文件并暂停判断，避免用本机的个人或项目 Skill 覆盖情况推断整个团队。交付时两份工作区文件可打开，且接手人能按源码找回图中的主链，才计一次合格任务。首次人工成本在确认版本、环境和根目录。持续成本含模型、渲染、文件保存及校正时间，环境费用与人工时长均无对照数字。失败时先分辨装载失败、图校验失败和路径错误，只有此次试用配置有变动时撤下测试包并回读基础配置。已有团队统一管理手工 Skill，或仅用未经覆盖的 Desktop，则先沿原有办法。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/README.md:39-55](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/README.md#L39-L55)

精确安装方式、旧 host 及失败情况下的本地归档路径边界。

<details>
<summary>查看原文（17行）</summary>

````text
## Install

Use the prebuilt npm package with an exact version. Do not install from Git source.

```bash
dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0
```

## Upgrade

The 1.2.0 release gate covers a clean installation and upgrading the previous plugin releases 0.1.0, 1.0.0, and 1.1.0 to 1.2.0 in the same isolated profile on `@deepseek-ai/dsh@0.2.2-rc.5`. Older hosts are not 1.2 targets: update the host separately before upgrading the plugin. The Node requirement remains `^22.19.0 || >=24.0.0`; the three-platform release gate runs on Node 22. See the [adapter changelog](CHANGELOG.md) for the bundled Archify change.

Run the same exact-version install command above in each profile that uses Archify. Updating DSH itself or the Archify repository does not update an already installed plugin.

For newer-host investigations, see the [host migration review and evidence matrix](#host-migration-review). The CLI checks recorded there do not extend the published support contract to Desktop or other DSH versions.

Do **not** use `dsh plugin add tt-a1i/archify`: the repository root is not a DSH package and has no bundle metadata (see [#341](https://github.com/tt-a1i/archify/issues/341)). For an npm download problem, a locally downloaded, integrity-verified `.tgz` can be passed to `dsh plugin --profile web add /absolute/path/to/package.tgz`.
````

</details>

**依据 2 · 作者声明**：[integrations/deepseek-harness/README.md:170-193](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/README.md#L170-L193)

正常使用、路径交付以及宿主移除命令。

<details>
<summary>查看原文（24行）</summary>

````text
## Invoke

Ask DSH to load Archify by name:

```text
Use the archify skill to map this repository's runtime architecture.
Show 8–12 core components, one primary path, external dependencies, and trust boundaries.
Put supporting detail in cards instead of adding more edges.
After delivery, return the exact workspace paths of the specification JSON and the HTML artifact.
```

Archify then runs through DSH's ordinary Skill, shell, and filesystem paths. Generated JSON and HTML are normal workspace files.

## Produced Files limitation

Files created by shell commands do **not** automatically appear in the Web Produced Files strip. Ask the agent to return the **exact workspace paths** of the specification JSON and the HTML artifact, then open those files from the workspace.

## Uninstall

```bash
dsh plugin --profile web remove @tt-a1i/archify-dsh
```

The standard plugin command removes the adapter dependency and bundle layer. The base profile remains usable.
````

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:551-568](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L551-L568)

移除后的可逆性验收明确可检查哪些配置状态。

<details>
<summary>查看原文（18行）</summary>

```text
const remove = dsh(['plugin', '--profile', PROFILE, 'remove', PACKAGE_NAME], { timeout: PLUGIN_MUTATION_TIMEOUT });
requireStatus('uninstall', remove, { command: `dsh plugin --profile ${PROFILE} remove ${PACKAGE_NAME}` });
const removedManifest = JSON.parse(fs.readFileSync(path.join(profileDir, 'package.json'), 'utf8'));
if ((removedManifest.dsh?.profile?.bundles || []).includes(PACKAGE_NAME)
  || removedManifest.dependencies?.[PACKAGE_NAME]) {
  fail('uninstall', 'adapter dependency or bundle layer remained after plugin remove', { removedManifest });
}
pass('uninstall', { bundles: removedManifest.dsh?.profile?.bundles || [] });

const baseBootDump = dsh(['--profile', PROFILE, '--dump-config']);
requireStatus('base-profile', baseBootDump, { command: 'dsh --dump-config after uninstall' });
const leftover = parseDump(baseBootDump.stdout).rows.filter((row) => (
  row.id === 'archify-skill-filesystem' || row.config.providerName === 'archify-plugin'
));
if (leftover.length > 0) {
  fail('base-profile', 'uninstalled profile still contains the Archify provider', { leftover });
}
pass('base-profile', { bundles: removedManifest.dsh?.profile?.bundles || [] });
```

</details>

#### 缺口

- 模型调用、浏览器渲染和人工纠错耗时未测量。
  **影响**：无法得出净节时或单位成本。
  **进一步探讨**：按合格交接图统计重试、Token／渲染资源和人工分钟数，与手工 Skill 同设定比较。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 给团队增加有效来源回执能减少谁的误判？

**研究主题**：新假设与验证

#### 完整回答

提出尚未验证的设计：在试用或升级时输出只读回执，同时显示安装包版本、实际 Skill 来源类别、工作区相对路径和正文摘要。当项目或个人版本抢先时提示来源差异，把检查点挪到制图之前。现有测试探针已读取定义的路径、资源根和摘要，可为这项设计提供数据来源。用户侧应避免泄露本机个人目录，也不能因诊断而改写 Skill 选择。最小对照是在隔离环境重复三种根场景，请操作者分别凭安装版本或带回执判断，比较来源判错率和排障时间。若没有降低误判、提示噪音拖长排障或回执报告的是发现路径而非成功加载路径，就不应推广。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/test/probe-skills.mjs:23-43](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/test/probe-skills.mjs#L23-L43)

探针已有实际定义来源和正文摘要字段。

<details>
<summary>查看原文（21行）</summary>

```text
  for (const name of expectedNames) {
    if (!list.some((skill) => skill.name === name)) continue;
    const definition = await skills.get(name, { cwd });
    if (!definition) continue;
    definitions[name] = {
      name: definition.name,
      provider: definition.provider,
      resourceBase: definition.resourceBase,
      path: definition.path,
      contentLength: definition.content?.length || 0,
      contentSha256: createHash('sha256').update(definition.content || '').digest('hex'),
    };
  }
  return {
    skills: list.map((skill) => ({
      name: skill.name,
      provider: skill.provider,
      resourceBase: skill.resourceBase,
      path: skill.path,
    })),
    definitions,
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/test/probe-skills.mjs:47-55](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/test/probe-skills.mjs#L47-L55)

输出机制属于测试探针，不能当作产品已有诊断。

```text
export async function apply(ctx) {
  const out = process.env.ARCHIFY_DSH_PROBE_OUT;
  if (!out) throw new Error('ARCHIFY_DSH_PROBE_OUT is required for the test-only skill probe');
  const expectedNames = JSON.parse(process.env.ARCHIFY_DSH_PROBE_SKILLS || '["archify"]');
  const result = await probeSkills(ctx.skills, process.env.ARCHIFY_DSH_PROBE_CWD || process.cwd(), expectedNames);
  fs.mkdirSync(path.dirname(out), { recursive: true });
  fs.writeFileSync(out, `${JSON.stringify(result, null, 2)}\n`);
  const exit = ctx.cmdlineArgs?.exit || ctx.appExit;
  if (typeof exit === 'function') exit(0);
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:523-549](https://github.com/tt-a1i/archify/blob/fe63737a0e06dc59db4d4e0f11e44bd4c0ff6ffd/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L523-L549)

三种来源以及移除测试副本的差异可构成对照。

<details>
<summary>查看原文（27行）</summary>

```text
const personalShadow = path.join(agentsHome, 'skills', 'archify');
const projectShadow = path.join(workspace, '.agents', 'skills', 'archify');
async function verifyShadow(stage, expectedFile, expectedHash) {
  const { probe } = await probeProfile(PROFILE, stage);
  const definition = probe.definitions.archify;
  if (!definition?.path || sameEntry(expectedFile, definition.path).status !== 'match'
    || definition.contentSha256 !== expectedHash) {
    fail(stage, 'effective Archify body/path does not match the expected precedence', { definition, expectedFile });
  }
  pass(stage, { effectivePath: definition.path, contentSha256: definition.contentSha256 });
}
const oldBodyHash = createHash('sha256').update(oldBody).digest('hex');
for (const [label, root] of [['personal', personalShadow], ['project', projectShadow]]) {
  fs.mkdirSync(root, { recursive: true });
  fs.writeFileSync(path.join(root, 'SKILL.md'), oldSkillSource.stdout);
  await verifyShadow(`shadowing-${label}`, path.join(root, 'SKILL.md'), oldBodyHash);
  fs.rmSync(root, { recursive: true });
}
fs.mkdirSync(personalShadow, { recursive: true });
fs.mkdirSync(projectShadow, { recursive: true });
fs.writeFileSync(path.join(personalShadow, 'SKILL.md'), oldSkillSource.stdout);
fs.writeFileSync(path.join(projectShadow, 'SKILL.md'), oldSkillSource.stdout);
await verifyShadow('shadowing-project-over-personal', path.join(projectShadow, 'SKILL.md'), oldBodyHash);
fs.rmSync(projectShadow, { recursive: true });
fs.rmSync(personalShadow, { recursive: true });
await verifyShadow('shadowing-removal-restores-bundle', probeReceipt.definitions.archify.path,
  probeReceipt.definitions.archify.contentSha256);
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
