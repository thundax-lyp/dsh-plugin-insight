# Archify DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[fb0725d](https://github.com/tt-a1i/archify/tree/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 104,381](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=104%2C381&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tt-a1i/archify) [![npm 30d 54,678](https://img.shields.io/static/v1?label=npm+30d&message=54%2C678&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中分发 Archify Skill，用于生成仓库架构图和交互式说明页面。

> **亮点**：适配包让团队通过 DSH 包管理分发一个固定的 Skill 快照，同时保留个人和项目 Skill。[Q02](#research-q02) [Q03](#research-q03) 打包将适配器、Skill 与宿主验收版本分别固定，独立根 ZIP 的回归检查可以有自己的输入与回执。[Q04](#research-q04)

> **主要限制**：包升级后，个人或项目的同名 Skill 仍可能生效。[Q03](#research-q03) 根项目的稳定版本也可能领先于包内 Skill，目录、包版本和根 ZIP 回执都不能单独说明本次实际用了哪份正文。[Q04](#research-q04)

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
  - [Q01 · 交接人拿到什么才算完成一次仓库制图？](#detail-section-11)
  - [Q02 · 包在宿主何处挂载，哪些前提错误会阻断加载？](#detail-section-12)
  - [Q03 · 为什么升级后实际加载正文可能没变，怎样退出？](#detail-section-13)
  - [Q04 · 新版根项目 ZIP 的验收如何变化，是否改了 DSH 制品？](#detail-section-14)
  - [Q05 · 隔离试用的必要投入、成功标准和退出条件是什么？](#detail-section-15)
  - [Q06 · 有效来源回执怎样有可能减少误判？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH CLI 中反复交接仓库的开发团队，可通过 profile 管理制图 Skill 的版本，并把可阅读的架构文件交给接手人。[Q01](#research-q01)

手工复制确定的同版 Skill 可得到相同制图逻辑。集中使用 DSH profile 的团队可经宿主包管理分发、升级和移除，仍需分别核对实际生效的来源与交付文件。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Profile 内分发 Archify | 让团队复用固定的制图 Skill 快照 | 需要支持的 CLI、包和文件系统提供器，同名目录可能覆盖 |
| 通过 Archify 交付工作区架构文件 | 交接人从 JSON 和 HTML 复核组件关系 | 依赖通常的宿主工具与模型，工作区产物需直接交付路径 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH CLI 0.2.2-rc.5 与可加载文件系统提供器 | 作者支持路径 | 解析补丁、注册并载入定义 | 其他宿主需另验 |
| Node.js ^22.19.0 或 >=24 | 清单条件 | 解析包及 Skill 工具运行 | 超出适配器声明 |
| 主机可查到固定 npm 包或本地可信制品 | 安装需要 | 保供固定 Skill 正文和资源 | 不能用仓库根代装 |
| 工作区、宿主工具与适配渲染能力 | 制图时需要 | 读代码、写入与打开交付文件 | 有 Skill 名称也可能无法交付 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 安装固定包 | 维护者在隔离 CLI profile 安装 | 读回包、提供器与预期 profile |
| 检查 Skill | 维护者确认来源路径和正文 | 未被个人或项目副本覆盖 |
| 提交仓库制图 | 维护者交给 Agent 核查并生成文件 | 可打开 HTML 并从其关键链路找到源码 |
| 退出试用 | 维护者移除测试包并核查基础 profile | 恢复原有 Skill，独立保留需移交的文件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主、包及制图依赖资源量未知 | 建立隔离 profile、核对 Skill 来源 | Node 与 CLI 版本需匹配 |
| 持续使用 | 模型、渲染用量未知 | 查代码并复核主要路径 | 同名副本可能需要另查 |
| 失败恢复 | 重新安装及生成的费用未知 | 移除测试包、复核基础 Skill 和交付文件 | 宿主中的其他副本不随之删除 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 版本分发 | 适配包能指定固定 Skill 源 | 当地宿主是否正常载入 |
| 有效来源诊断 | 维护脚本按正文与路径核对 | 诊断在实际团队中能否减少误判 |
| 交接 | 作者说明生成工作区 JSON 和 HTML | 读者完成复核的时间与正确率 |

> **思考**：包升级后，个人或项目的同名 Skill 仍可能生效。[Q03](#research-q03) 根项目的稳定版本也可能领先于包内 Skill，目录、包版本和根 ZIP 回执都不能单独说明本次实际用了哪份正文。[Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：适配包让团队通过 DSH 包管理分发一个固定的 Skill 快照，同时保留个人和项目 Skill。[Q02](#research-q02) [Q03](#research-q03) 打包将适配器、Skill 与宿主验收版本分别固定，独立根 ZIP 的回归检查可以有自己的输入与回执。[Q04](#research-q04)

发布输入从已提交对象读出，独立的 Skill pin 避免根仓升级无意进入适配包。两套制品各有独立的内容核对方式，宿主定义探针还检查正文和实际加载路径。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

包升级后，个人或项目的同名 Skill 仍可能生效。[Q03](#research-q03) 根项目的稳定版本也可能领先于包内 Skill，目录、包版本和根 ZIP 回执都不能单独说明本次实际用了哪份正文。[Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在作者覆盖的精确 CLI 上，用隔离 profile 核对安装包和实际加载的 Archify。选一张有三条可验证源码路径的图，交给接手人独立打开并核查。若版本实际未生效或基础 Skill 受到影响，移除测试包后检查原 profile。[Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

分发和回归边界由固定源码支持，制图交付效果和来源回执的改进仍需验证。

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/README.md、integrations/deepseek-harness/package.json、integrations/deepseek-harness/cordis.patch.yml、integrations/deepseek-harness/lib/index.js、integrations/deepseek-harness/scripts/pack.mjs、integrations/deepseek-harness/scripts/distribution-acceptance.mjs、integrations/deepseek-harness/release.json、README.md、scripts/package-archive.mjs、integrations/deepseek-harness/scripts/release-source.mjs 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核查 DSH 子包挂载、源码构建和作者验收脚本；主仓最新版的特性很可能晚于已分发的 Skill pin，未按根 README 将其归入子包。
- 下一步：先比较固定包到实际 Skill 定义的路径与正文，再核对一份工作区交付物。记录隔离 profile 的卸载及基础 Skill 恢复，避免用 ZIP 回归回执代替宿主实测。

**分析版本**

- **仓库**：[tt-a1i/archify](https://github.com/tt-a1i/archify)
- **版本号**：1.2.0（[固定提交 fb0725d](https://github.com/tt-a1i/archify/tree/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证的是把包身份、实际加载路径、正文摘要和 Skill 版本合成一份来源回执，降低维护者在覆盖场景里的误判。用同一固定 profile 对照有无回执，若混用旧副本的判定错误不降，或确认耗时增加，则应修改方案或放弃。[Q06](#research-q06)

先比较固定包到实际 Skill 定义的路径与正文，再核对一份工作区交付物。记录隔离 profile 的卸载及基础 Skill 恢复，避免用 ZIP 回归回执代替宿主实测。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 286 | — | — | 5321 |
| .js | source | 1 | 21 | 19 | 0 | — |
| .mjs | source | 5 | 1009 | 904 | 43 | — |
| .mjs | test | 10 | 1225 | 1128 | 19 | — |

</details>

**活跃度**

[![Issue 未关闭 170](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=170&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 73](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=73&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 47](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=47&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：使用 DSH CLI 管理 Skill 的团队能否把 Archify 的确定版本分发到试用 profile，证明实际加载的是该版本，并交付可独立查阅的仓库制图成果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 交接人拿到什么才算完成一次仓库制图？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合在 DSH CLI 里多次交接仓库的团队。交接成果应包含 JSON 规格与可打开的 HTML，并让接手人能沿关键分支复核组件、依赖和源码依据。作者给出的典型调用要求返回这两个工作区文件的确切路径，因为通过 shell 写入的文件不会自动进入 Web Produced Files。与手工复制同一版 Skill 相比，这个子包改变的是分发和卸载责任，团队可将版本及包身份交由 profile 管理。图的结构选择、源码核查和工作区写入仍由模型、工具与维护者处理。只在聊天窗口看一张图，或只查到 Skill 已注册，仍不足以验收交接。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/README.md:170-185](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/README.md#L170-L185)

作者说明工作区文件路径、真实请求及 Web 文件可见性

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

**依据 2 · 源码核查**：[integrations/deepseek-harness/package.json:2-19](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/package.json#L2-L19)

发布身份、版本及包含的 Skill 目录

<details>
<summary>查看原文（18行）</summary>

```text
  "name": "@tt-a1i/archify-dsh",
  "version": "1.2.0",
  "description": "Opt-in DeepSeek Harness Skill-only bundle for the Archify architecture-diagram skill.",
  "license": "MIT",
  "type": "module",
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
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

通过配置提供分发模块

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

- 未获得独立团队对交接结果的验收记录。
  **影响**：判断不了读者能否找全关键链路及实际节时。
  **进一步探讨**：将同一仓库材料交给陌生维护者，核对图中三条关键路径与源码。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 包在宿主何处挂载，哪些前提错误会阻断加载？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

发布清单的 dsh.bundle.patch 指到 cordis.patch.yml，补丁用名称明确的行挂载宿主已有的 dsh-skill-filesystem，并把 provider 设为 archify-plugin。bundledSkillDir 由宿主进程在 profile 的 Loader baseUrl 解析已安装包清单，相对于包所在目录取 skills。lib/index.js 的相似解析函数是可导出的辅助函数，补丁直接挂载提供器。若 profile 无法解析包、宿主没有对应提供器或制品未带 skills，不能靠 JS 模块存在弥补。打包脚本从 releaseSnapshot 取固定来源，再运行干净的 Skill stager；制品缺 skills/archify/SKILL.md 会使这一路径失败。当前清单要求 Node ^22.19.0 或 >=24，作者宿主支持限定精确 CLI。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:7-20](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/package.json#L7-L20)

模块入口及制品文件范围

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

**依据 2 · 源码核查**：[integrations/deepseek-harness/package.json:27-44](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/package.json#L27-L44)

Node 范围、子包位置及 DSH 补丁

<details>
<summary>查看原文（18行）</summary>

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/tt-a1i/archify.git",
    "directory": "integrations/deepseek-harness"
  },
  "homepage": "https://github.com/tt-a1i/archify/tree/main/integrations/deepseek-harness",
  "bugs": "https://github.com/tt-a1i/archify/issues",
  "publishConfig": {
    "access": "public"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

实际挂载及定位表达式

```text
- insert:
    - id: archify-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: archify-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@tt-a1i/archify-dsh/package.json')), 'skills')
```

**依据 4 · 源码核查**：[integrations/deepseek-harness/lib/index.js:7-21](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/lib/index.js#L7-L21)

辅助解析失败条件

<details>
<summary>查看原文（15行）</summary>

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
}
```

</details>

**依据 5 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:21-32](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/pack.mjs#L21-L32)

制品内容来自单独准备的 Skill snapshot

<details>
<summary>查看原文（12行）</summary>

```text
try {
  stageAdapter(stage);
  releaseSnapshot(snapshot);
  stageCleanSkill({ repoRoot: snapshot, destination: path.join(stage, 'skills', 'archify') });


  const packed = spawnCliSync('npm', ['pack', '--json', '--ignore-scripts', '--pack-destination', stage], {
    cwd: stage,
    encoding: 'utf8',
  });
  if (packed.status !== 0) {
    throw new Error(`npm pack failed: ${packed.stderr || packed.stdout || packed.error?.message}`);
```

</details>

**依据 6 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:60-75](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/pack.mjs#L60-L75)

缺少主文件直接拒绝打包

<details>
<summary>查看原文（16行）</summary>

```text
  const files = packMeta.files.map((file) => ({ path: file.path }));
  const packagedPaths = new Set(files.map(({ path: filePath }) => filePath.replace(/^package\//, '')));
  for (const required of ['package.json', 'release.json', 'cordis.patch.yml', 'README.md', 'CHANGELOG.md', 'LICENSE', 'lib/index.js', 'skills/archify/SKILL.md']) {
    if (!packagedPaths.has(required)) throw new Error(`DSH tarball is missing required file: ${required}`);
  }
  const destination = path.resolve(out || path.join(process.cwd(), produced));
  fs.mkdirSync(path.dirname(destination), { recursive: true });
  fs.copyFileSync(path.join(stage, produced), destination);
  const result = {
    name: packMeta.name || '@tt-a1i/archify-dsh',
    version: packMeta.version || manifest.version,
    adapterCommit,
    sourceCommit: release.sourceCommit,
    skillVersion: release.skillVersion,
    filename: path.basename(destination),
    destination,
```

</details>

#### 缺口

- 当前环境未执行该实际宿主版本。
  **影响**：已确认静态接线，运行可用范围仍限作者覆盖。
  **进一步探讨**：在隔离 profile 检查提供器配置和实际载入正文及路径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么升级后实际加载正文可能没变，怎样退出？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

旧的项目或个人副本仍可抢占 Archify 名称。脚本为两种根分别写同名测试副本，检查宿主实际交给模型的正文摘要与路径，还检验项目优于个人以及移除临时副本后回到包内定义。这个判据能发现只升级 npm 包、实际 Skill 无变化的情况。当前补丁保留默认根，因此单独依赖此适配包的 profile 仍会扫描个人与项目 Skill。作者同时记录另一种代价，已启用宿主原提供器的环境可能重复扫描、产生重复警告并增加 watcher；对 Web preset 的作用范围需在目标 profile 核实。退出时核对卸载后依赖、bundle、archify-plugin 提供器消失而基础提供器仍在。个人、项目副本及工作区交付文件要单独处理。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

默认根与包内根同时保留

```text
- insert:
    - id: archify-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: archify-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@tt-a1i/archify-dsh/package.json')), 'skills')
```

**依据 2 · 作者声明**：[integrations/deepseek-harness/README.md:17-31](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/README.md#L17-L31)

作者报告同名优先、默认根重复扫描及宿主范围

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

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:535-562](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L535-L562)

真实定义路径、正文摘要与撤掉同名副本后的回读

<details>
<summary>查看原文（28行）</summary>

```text
const oldBody = oldSkillSource.stdout.replace(/^---\r?\n[\s\S]*?\r?\n---\r?\n/, '').trim();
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

**依据 4 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:659-671](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L659-L671)

卸载成功的 profile 与提供器条件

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

#### 缺口

- 本轮未复现特定 Desktop 或现在 Web preset 的扫描与作用域差异。
  **影响**：无法把作者的其他宿主观察泛化。
  **进一步探讨**：记录目标 profile 中的两个提供器和实际载入路径，以探针比较切换前后。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新版根项目 ZIP 的验收如何变化，是否改了 DSH 制品？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

固定源码中 DSH 包 1.2.0 仍从 af3aaf3c36762f2afb62a4a09533f6c7273b07e5 取 Skill 3.3.0，验收目标仍是 DSH CLI 0.2.2-rc.5。根文档标识的 3.3.5 和默认 Explainer 行为属于当前根代码，无法作为适配器所带正文的依据。本提交的分发验收新增选择 ZIP 的输入，可由显式参数或环境变量选择文件，无选择时回到根 archify.zip。入口拒绝重复或空参数，检查输入对象为文件并计算所选 ZIP 的 Git blob；Windows 解包后跑包冒烟，其他平台解包后对照新构建，Linux 另要求 ZIP 字节一致。独立 DSH 制品仍从适配器 Git HEAD 扫文件并用 release.json 的固定 Skill 源生成，ZIP 检查用于当前根制品的回归证据，改变该输入不会改变 npm 子包的 Skill 版本。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:1-10](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/package.json#L1-L10)

适配包版本和正式 npm 身份

<details>
<summary>查看原文（10行）</summary>

```text
{
  "name": "@tt-a1i/archify-dsh",
  "version": "1.2.0",
  "description": "Opt-in DeepSeek Harness Skill-only bundle for the Archify architecture-diagram skill.",
  "license": "MIT",
  "type": "module",
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./package.json": "./package.json"
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/release.json:1-5](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/release.json#L1-L5)

Skill pin、Skill 版本和宿主三者直接绑定

```text
{
  "sourceCommit": "af3aaf3c36762f2afb62a4a09533f6c7273b07e5",
  "skillVersion": "3.3.0",
  "dshVersion": "0.2.2-rc.5"
}
```

**依据 3 · 作者声明**：[README.md:35-38](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/README.md#L35-L38)

根文档标识自己的稳定版本

```text
  <a href="https://skills.sh/tt-a1i/archify/archify"><img src="https://img.shields.io/badge/installs-200K%2B-0EA5E9?style=flat-square" alt="200K+ installs on skills.sh" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-22c55e?style=flat-square" alt="Apache License 2.0" /></a>
  <a href="#installation-options"><img src="https://img.shields.io/badge/works_with-Claude_Code_%7C_Codex_%7C_Cursor_%7C_OpenCode_%7C_Copilot-7C3AED?style=flat-square" alt="Works with Claude Code, Codex, Cursor, OpenCode, and GitHub Copilot" /></a>
  <a href="CHANGELOG.md#335--2026-12-06"><img src="https://img.shields.io/badge/version-3.3.5-0891b2?style=flat-square" alt="Stable version 3.3.5" /></a>
```

**依据 4 · 作者声明**：[README.md:96-103](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/README.md#L96-L103)

当前根文档的页面模式，未归给适配包

````text
```text
Use Archify to answer as one page: our API's P99 went from 80 ms to 600 ms
while the mean barely moved. What is the likely cause, and how should we investigate?
```

The default `offer` mode answers in chat first and may suggest an Explainer once per conversation for a complex flow, a diagnosis, a comparison or a report. Ask for an Explainer or a page to create it directly.

To change the default, tell your agent or add a line to its global rules file (such as `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md`). Use `[archify explainer: on-demand]` to silence offers, `[archify explainer: proactive]` to make pages automatically for eligible complex answers, or `[archify explainer: always-on]` to add a compact page to each eligible reply that reaches a conclusion. Remove the line to restore `offer`.
````

**依据 5 · 源码核查**：[scripts/package-archive.mjs:4-14](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/scripts/package-archive.mjs#L4-L14)

ZIP 独立输入与文件检查

<details>
<summary>查看原文（11行）</summary>

```text
export function resolvePackageArchive(repoRoot, configured = process.env.ARCHIFY_PACKAGE_ARCHIVE) {
  const value = typeof configured === 'string' ? configured.trim() : '';
  const archive = value ? path.resolve(value) : path.join(repoRoot, 'archify.zip');
  const entry = fs.statSync(archive, { throwIfNoEntry: false });
  if (!entry) {
    throw new Error(`Package archive does not exist: ${archive}`);
  }
  if (!entry.isFile()) {
    throw new Error(`Package archive is not a file: ${archive}`);
  }
  return archive;
```

</details>

**依据 6 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:156-165](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L156-L165)

接收显式参数并拒绝多个选择

<details>
<summary>查看原文（10行）</summary>

```text
let archivePath;
try {
  const { values } = parseArgs({ options: { archive: { type: 'string', multiple: true } } });
  if (values.archive && (values.archive.length !== 1 || !values.archive[0].trim())) {
    throw new Error('--archive requires exactly one non-empty ZIP path');
  }
  archivePath = resolvePackageArchive(repoRoot, values.archive?.[0]);
} catch (error) {
  fail('zero-regression', error.message);
}
```

</details>

**依据 7 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:674-712](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L674-L712)

各平台 ZIP 内容或字节验证

<details>
<summary>查看原文（39行）</summary>

```text
const zipBlob = run('git', ['hash-object', '--no-filters', archivePath], { cwd: repoRoot });
requireStatus('zero-regression', zipBlob, { command: 'git hash-object <selected-zip>', archivePath });
const pkgBlob = run('git', ['hash-object', 'archify/package.json'], { cwd: repoRoot });
requireStatus('zero-regression', pkgBlob, { command: 'git hash-object archify/package.json', archivePath });
const skipFreshZipRebuild = process.platform === 'win32';
let unzipContentsIdentical = 'not-asserted';
let canonicalZipBytes = 'not-asserted';
if (skipFreshZipRebuild) {
  receipt.zipContainerNote = 'Windows extracts and smokes the selected ZIP; canonical rebuild and fresh-vs-selected equality are owned by Linux CI.';
  const checkedDir = path.join(scratch, 'checked');
  fs.mkdirSync(checkedDir);
  fs.copyFileSync(archivePath, path.join(checkedDir, 'selected.zip'));
  requireStatus('zero-regression', run('tar', ['-xf', 'selected.zip'], { cwd: checkedDir }));
  const currentSmoke = run(process.execPath, [
    path.join(repoRoot, 'scripts', 'package-smoke.mjs'),
    path.join(checkedDir, 'archify'),
  ], { cwd: repoRoot, timeout: 120_000 });
  requireStatus('zero-regression', currentSmoke, { command: 'current package-smoke.mjs <selected-zip-skill-root>' });
  unzipContentsIdentical = 'not-asserted-on-windows';
} else {
  const freshZip = path.join(scratch, 'fresh.zip');
  const freshDir = path.join(scratch, 'fresh');
  const checkedDir = path.join(scratch, 'checked');
  requireStatus('zero-regression', run('bash', [path.join(repoRoot, 'scripts', 'build-zip.sh'), freshZip], { cwd: repoRoot }));
  fs.mkdirSync(freshDir);
  fs.mkdirSync(checkedDir);
  requireStatus('zero-regression', run('unzip', ['-q', freshZip, '-d', freshDir]));
  requireStatus('zero-regression', run('unzip', ['-q', archivePath, '-d', checkedDir]));
  const unzipDiff = run('diff', ['-r', freshDir, checkedDir]);
  if (unzipDiff.status !== 0) {
    fail('zero-regression', 'fresh ZIP contents drifted from the selected archive', { diff: unzipDiff.stdout });
  }
  if (process.platform === 'linux') {
    if (!fs.readFileSync(freshZip).equals(fs.readFileSync(archivePath))) {
      fail('zero-regression', 'canonical Linux ZIP bytes drifted from the selected archive');
    }
    canonicalZipBytes = 'verified';
  }
  unzipContentsIdentical = true;
```

</details>

**依据 8 · 源码核查**：[integrations/deepseek-harness/scripts/release-source.mjs:78-93](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/release-source.mjs#L78-L93)

适配制品选择另一个固定源码快照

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

**依据 9 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:21-27](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/pack.mjs#L21-L27)

取 releaseSnapshot 打包，而非读独立 ZIP

```text
try {
  stageAdapter(stage);
  releaseSnapshot(snapshot);
  stageCleanSkill({ repoRoot: snapshot, destination: path.join(stage, 'skills', 'archify') });


  const packed = spawnCliSync('npm', ['pack', '--json', '--ignore-scripts', '--pack-destination', stage], {
```

#### 缺口

- 本轮未重跑 ZIP 各平台验收或独立比对已发布 tgz。
  **影响**：只能确定代码中的输入与验证判据。
  **进一步探讨**：在一次发布验收保存 ZIP 及 tgz 各自摘要、实际 Skill manifest 和目标 CLI 版本。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 隔离试用的必要投入、成功标准和退出条件是什么？

**研究主题**：效果与总成本、采用判断

#### 完整回答

可从作者声明支持的精确 CLI 与 Node 环境开始。维护者需要准备非生产 profile、安装固定 npm 版本并确认实际 Skill 路径，然后在单个仓库完成一张图并从接手者角度核查。常态成本包含模型、源码分析和渲染，制图正确性及交接仍依赖人工复核。作者验收脚本会在升级后跑已安装 Skill 的 doctor 和 demo 及卸载检查，这可作为早期验证清单，但小样例与团队真实仓库的规模不同。同名覆盖、基础 Skill 掉线或文件无法打开时，试用应停在隔离环境，恢复原工作方式。直接复制已固定的同版 Skill 可作为对照，若团队并未统一 profile，增加 npm 生命周期管理未必划算。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/README.md:41-55](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/README.md#L41-L55)

精确 npm 与宿主版本建议，列有本地制品路径

<details>
<summary>查看原文（15行）</summary>

````text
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

**依据 2 · 作者声明**：[integrations/deepseek-harness/README.md:147-154](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/README.md#L147-L154)

作者运行记录限定的环境和范围

```text
| Exact host / carrier | Environment and procedure | Evidence / status |
| --- | --- | --- |
| Published **1.2.0** tarball, SHA256 `6dbe684f5723d7ea07b1d66a0d3b1d4f810f4c58b889d3f2db1ea41d1f4d342a`, adapter tag commit `428ca6765`, Archify 3.3.0 | Three-platform tag gate on `@deepseek-ai/dsh@0.2.2-rc.5`, Node 22: adapter staging regressions and the real tarball install, discovery/full load, `doctor`/`demo`, package smoke, uninstall, and same-profile upgrades from 0.1.0, 1.0.0, and 1.1.0, plus npm Trusted Publishing (OIDC provenance). The same script also passed on macOS under Node 22.23.3. No running Desktop updater. | Current support baseline: [three-platform tag gate & npm publish](https://github.com/tt-a1i/archify/actions/runs/45095276646), [release record dated 2026-11-23](https://github.com/tt-a1i/archify/releases/tag/archify-dsh-v1.2.0). |
| Published **1.1.0** tarball, SHA256 `e65d77e4d7ca34562d33f22480b0b4eae2b1e51ef13cd542c2618b228830b20d`, adapter tag commit `cfca6b601`, Archify 3.2.0 | Three-platform tag gate on `@deepseek-ai/dsh@0.2.1-rc.2`, Node 22: adapter staging regressions and the real tarball install, discovery/full load, `doctor`/`demo`, package smoke, uninstall, and same-profile upgrades from both 0.1.0 and 1.0.0. The same script also passed on macOS under official Node 22.23.2. No running Desktop updater. | Previous support baseline: [three-platform tag gate](https://github.com/tt-a1i/archify/actions/runs/42499004935), [release record dated 2026-11-08](https://github.com/tt-a1i/archify/releases/tag/archify-dsh-v1.1.0). |
| Official npm CLI `0.1.2-rc.1` | Linux/macOS/Windows, Node 22, isolated profiles; clean install, load, installed CLI smoke, 0.1.0 → 1.0.0 upgrade, uninstall/base-profile preservation. No running Desktop updater. | Published support baseline: [three-platform tag gate](https://github.com/tt-a1i/archify/actions/runs/37219862967), [release record dated 2026-10-04](https://github.com/tt-a1i/archify/releases/tag/archify-dsh-v1.0.0). |
| Official npm CLI `0.2.0-rc.2` | macOS, Node 26.8.1, pnpm 11.5.2, isolated `web` profile; clean install, unique discovery/full load, `doctor`/`demo`, uninstall, same-profile 0.1.0 → 1.0.0 upgrade and repeat checks. CLI probes stop before package mutation. | Passed in the 2026-10-05 investigation; [maintainer evidence](https://github.com/tt-a1i/archify/issues/716#issuecomment-5991963398). Reused, not an expansion of support. |
| Official npm CLI `0.2.1-alpha.1` | Same isolated macOS procedure and Node/pnpm versions as the preceding row. | Passed in the same [2026-10-05 investigation](https://github.com/tt-a1i/archify/issues/716#issuecomment-5991963398); reused, not an expansion of support. |
| Other OS/Node combinations on these 0.2 hosts; packaged Electron Desktop | Not covered by the two macOS CLI experiments. Reporter: Windows 11 build 26200, Desktop `0.2.0-rc.2`, separate CLI `0.2.1-alpha.1`, updater `1.6.4`; new adapter not yet installed when reported. | Pending native acceptance and exact Desktop binary/command provenance in [#716](https://github.com/tt-a1i/archify/issues/716). No Windows/Desktop success claim. |
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:648-671](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L648-L671)

同 profile 升级、冒烟和退出验收

<details>
<summary>查看原文（24行）</summary>

```text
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

**依据 4 · 作者声明**：[integrations/deepseek-harness/README.md:170-185](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/README.md#L170-L185)

交付通过工作区文件完成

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

#### 缺口

- 未测真实仓库首次制图和日常维护的模型、人工及时间消耗。
  **影响**：边界未知，无法判断批量分发的净节省。
  **进一步探讨**：用一个已有可追溯架构文档的仓库，对照手工复制与 npm profile 两种方式。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 有效来源回执怎样有可能减少误判？

**研究主题**：新假设与验证、采用判断

#### 完整回答

待验证的是将当前有效定义的来源层、Skill 版本、定义路径与正文摘要和 DSH 包身份同时展示，管理者更容易发现「包已更新、正文仍是旧副本」的情况。可复用已经用来验证优先序的探针字段，再把根 ZIP 回执放在独立层，避免把 ZIP 回归通过当成 DSH 生效。最小对照固定同一个宿主和制品，给操作员两种回执分别检查无同名、项目同名、个人同名以及卸载后的四种状态，比较其判定错误和排查时间。若正文和路径在重复加载中不稳定，或新增字段仍不能区分来源，先修改回执语义或放弃假设。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:538-561](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L538-L561)

已有生效定义定位和正文摘要，可作为回执字段的依据

<details>
<summary>查看原文（24行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:716-721](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L716-L721)

独立 ZIP 检查已有单独输出字段

```text
pass('zero-regression', {
  archivePath,
  archifyZipBlob: zipBlob.stdout.trim(),
  archifyPackageBlob: pkgBlob.stdout.trim(),
  unzipContentsIdentical,
  canonicalZipBytes,
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/release.json:1-5](https://github.com/tt-a1i/archify/blob/fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f/integrations/deepseek-harness/release.json#L1-L5)

包制品有独立的上游来源信息

```text
{
  "sourceCommit": "af3aaf3c36762f2afb62a4a09533f6c7273b07e5",
  "skillVersion": "3.3.0",
  "dshVersion": "0.2.2-rc.5"
}
```

#### 缺口

- 没有操作人员使用合并来源回执的对照。
  **影响**：无法证明误判或耗时能减少。
  **进一步探讨**：按固定四态组织盲判并保留真实来源，记录错误数、复核步骤和耗时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
