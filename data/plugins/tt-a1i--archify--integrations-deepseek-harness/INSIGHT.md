# Archify

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[694919b](https://github.com/tt-a1i/archify/tree/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 111,674](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=111%2C674&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tt-a1i/archify) [![npm 30d 49,827](https://img.shields.io/static/v1?label=npm+30d&message=49%2C827&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh)
<!-- END META -->

> **功能**：为 DSH 配置挂载 Archify 技能，辅助绘制仓库运行架构。

> **亮点**：安装包和技能源分别固定，团队可以沿发行清单追踪交接用的技能，无须逐仓复制。[Q01](#research-q01)

> **主要限制**：同名项目技能仍可优先加载。包升级成功后，实际使用的正文可能未变。[Q02](#research-q02)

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
  - [Q01 · 分发适配器比手工复制多做了什么？](#detail-section-11)
  - [Q02 · 包版本能保证哪个技能生效？](#detail-section-12)
  - [Q03 · 怎样试用并退出，代价如何？](#detail-section-13)
  - [Q04 · 如何检验交接记录能否减少误判？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：跨仓交接时，开发者可为各个 DSH 配置安装指定版本的架构分析技能。[Q01](#research-q01)

单仓直接维护项目副本更方便定制。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 架构分析指引 | 在 DSH 请求仓库架构图 | 同名项目技能可能优先 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^22.19.0 或 ≥24 | 必需 | 解析宿主表达式 | 超出清单范围 |
| DSH CLI 0.2.2-rc.5 | 作者限定 | 提供文件系统技能 | 其他版本兼容未知 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核对补丁与配置 | 允许宿主求值后再继续 |
| 加载 | 在临时配置安装 1.2.0 | 对照技能定义路径 |
| 交接 | 开发者请求仓库架构图 | 打开工作区文件核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 下载流量 | 审阅补丁 | 工时未知 |
| 持续使用 | 模型消耗 | 检查图稿与技能 | 单价未知 |
| 失败恢复 | 重装流量 | 识别覆盖并回退 | 频率未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分发 | 固定构建输入 | 发行包一致性 |
| 分析 | 说明提供调用示例 | 实际图稿准确度 |

> **思考**：同名项目技能仍可优先加载。包升级成功后，实际使用的正文可能未变。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：安装包和技能源分别固定，团队可以沿发行清单追踪交接用的技能，无须逐仓复制。[Q01](#research-q01)

独立计算历史正文摘要能区分同名版本，前提是宿主可回读实际定义。

<a id="detail-section-5"></a>

### 1.4 主要限制

同名项目技能仍可优先加载。包升级成功后，实际使用的正文可能未变。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

限指定 CLI 隔离试用，发现意外覆盖时保留原副本，移除适配包并检查基础配置。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

构建与挂载有源码依据，交接改善仍是假设。

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/PACKAGE_README.md、integrations/deepseek-harness/package.json、integrations/deepseek-harness/cordis.patch.yml、integrations/deepseek-harness/lib/index.js、integrations/deepseek-harness/release.json、integrations/deepseek-harness/scripts/release-source.mjs、integrations/deepseek-harness/scripts/pack.mjs、integrations/deepseek-harness/scripts/distribution-acceptance.mjs 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未取发行物或评估图稿准确性。
- 下一步：比较只看版本与同时记录路径摘要时定位旧副本的时间及误判率。

**分析版本**

- **仓库**：[tt-a1i/archify](https://github.com/tt-a1i/archify)
- **版本号**：1.2.0（[固定提交 694919b](https://github.com/tt-a1i/archify/tree/694919b8b402137380e97b4f65f0f9ae244cf622)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

交接时可试记实际路径和正文摘要，再检验是否更容易识别旧副本。[Q04](#research-q04)

比较只看版本与同时记录路径摘要时定位旧副本的时间及误判率。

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

[![Issue 未关闭 185](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=185&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 74](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=74&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 53](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=53&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：评估仓库交接团队能否在指定 CLI 复用可追踪的架构技能。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 分发适配器比手工复制多做了什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

接手多个仓库的开发者若反复复制架构分析指令，容易漏更某个配置。适配器把安装单位变成指定 profile 的版本化包。补丁在宿主进程中以 baseUrl 为解析起点，找到已安装包的清单后拼出 skills 目录，交给宿主已有的文件系统提供方。真正生效的是补丁内联表达式，不能凭 lib 中有同类辅助函数就说宿主调用了它。包定位失败会阻断该路径。它没有重写架构分析算法，单人单仓直接维护项目技能也可满足需求。交接验收仍应包括实际加载来源以及能打开的工作区图稿。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/PACKAGE_README.md:11-17](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/PACKAGE_README.md#L11-L17)

每个配置单独安装和升级。

````text
Install the exact version in each profile that uses Archify:

```bash
dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0
```

The same command upgrades an existing plugin. Host migration is a separate action: use the exact host recorded in the accepted release, not an inferred `0.2.x` range. Updating DSH itself or the Archify repository does not update an installed plugin. Do not install from Git source: the repository root is not a DSH package.
````

**依据 2 · 源码核查**：[integrations/deepseek-harness/package.json:40-44](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/package.json#L40-L44)

清单声明补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

保留默认根并解析安装目录。

```text
- insert:
    - id: archify-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: archify-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@tt-a1i/archify-dsh/package.json')), 'skills')
```

**依据 4 · 源码核查**：[integrations/deepseek-harness/lib/index.js:7-20](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/lib/index.js#L7-L20)

独立辅助函数同样依赖配置定位。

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

**依据 5 · 作者声明**：[integrations/deepseek-harness/PACKAGE_README.md:30-38](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/PACKAGE_README.md#L30-L38)

示例要求映射运行架构，并提示在工作区取文件。

````text

```text
Use the archify skill to map this repository's runtime architecture.
Show 8–12 core components, one primary path, external dependencies, and trust boundaries.
Put supporting detail in cards instead of adding more edges.
After delivery, return the exact workspace paths of the specification JSON and the HTML artifact.
```

Archify uses DSH's ordinary Skill, shell, and filesystem paths. Generated files do not automatically appear in the Web Produced Files strip; ask for their **exact workspace paths** and open them from the workspace.
````

#### 缺口

- 未见多仓交接的返工统计。
  **影响**：不能量化包分发的节省。
  **进一步探讨**：记录同组项目手工复制与配置分发的漏更次数。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 包版本能保证哪个技能生效？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

版本能限定构建输入，不能决定最终加载顺序。适配包 1.2.0 单独指定 Archify 3.3.0 的源提交与 CLI 预览版。打包程序取指定快照并检查技能版本，再把技能放入包中。主仓升级不自动改变该输入。默认根依旧启用，作者脚本单独和同时设置个人及项目副本，预期两者并存时项目优先，移走后恢复包内版本。它独立计算旧正文摘要，并同时检查加载路径，避免用观察值自证。可借鉴这组断言，但移植到别的宿主需能取得实际定义和源码位置。这是脚本意图，不能证明发行物和当前安装符合预期。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/PACKAGE_README.md:1-3](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/PACKAGE_README.md#L1-L3)

标示适配器版本。

```text
# `@tt-a1i/archify-dsh` 1.2.0

Community DeepSeek Harness integration for [Archify](https://github.com/tt-a1i/archify). This is **not** an official DeepSeek product and does not imply DeepSeek endorsement.
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/release.json:1-5](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/release.json#L1-L5)

固定上游提交、技能和宿主。

```text
{
  "sourceCommit": "af3aaf3c36762f2afb62a4a09533f6c7273b07e5",
  "skillVersion": "3.3.0",
  "dshVersion": "0.2.2-rc.5"
}
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/release-source.mjs:78-93](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/scripts/release-source.mjs#L78-L93)

检出指定版本并检查技能清单。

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

**依据 4 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:23-24](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/scripts/pack.mjs#L23-L24)

构建落位。

```text
  releaseSnapshot(snapshot);
  stageCleanSkill({ repoRoot: snapshot, destination: path.join(stage, 'skills', 'archify') });
```

**依据 5 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:538-562](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L538-L562)

检查历史正文、覆盖顺序和恢复。

<details>
<summary>查看原文（25行）</summary>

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
  probeReceipt.definitions.archify.contentSha256);
```

</details>

#### 缺口

- 未独立核对发布包摘要与真实加载结果。
  **影响**：不能把安装成功当作技能升级成功。
  **进一步探讨**：对同一发行物分别检查纯净、项目覆盖和撤下覆盖后的路径与正文。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样试用并退出，代价如何？

**研究主题**：效果与总成本、依赖、兼容与流程、采用判断

#### 完整回答

只有已经采用作者指定 CLI 的团队值得在临时配置试验。清单要求 Node ^22.19.0 或 ≥24，作者仅声明 CLI 0.2.2-rc.5，桌面端无相同保证。管理员先审阅在宿主进程运行的补丁，再检查包定位；交接者逐次核实当前技能和图稿，按可打开且对应当前仓库的图稿计一次合格任务。遇到遮盖应先识别副本归属，保留个人文件并回到项目技能。卸载脚本检查依赖、补丁和基础配置，不能据此推断已清理生成文件。安装带宽、模型资源与人工核图分账；偶发使用可能抵不过版本维护负担。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/PACKAGE_README.md:7-7](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/PACKAGE_README.md#L7-L7)

作者限定预览版及验收平台。

```text
The accepted host is the exact developer-preview **`@deepseek-ai/dsh@0.2.2-rc.5`** on Node.js **`^22.19.0 || >=24.0.0`**. It does not make the host stable or guarantee compatibility with other DSH versions. The three-platform release gate establishes clean installation and same-profile upgrades from plugin 0.1.0, 1.0.0, and 1.1.0 to 1.2.0 on Linux, macOS, and Windows using Node 22; the release record carries the verified tarball digest. CLI acceptance does not establish Desktop/Electron or running-host updater support.
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/package.json:27-29](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/package.json#L27-L29)

Node 范围。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
```

**依据 3 · 作者声明**：[integrations/deepseek-harness/PACKAGE_README.md:50-52](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/PACKAGE_README.md#L50-L52)

宿主表达式与上游技能的职责边界。

```text
The bundle mounts one filesystem Skill provider named `archify-plugin`. Its `cordis.patch.yml` contains a `!!js` expression evaluated by the DSH host outside the agent sandbox. The expression uses Node's built-in `path` and `module` helpers to locate this installed package's `skills` directory; it does not fetch data, read credentials, spawn processes, or register another permission path. Review patch changes as host-process code.

The adapter adds no native tools, custom Web client, telemetry, credentials handling, network client, background service, dependencies, or install hooks. The bundled Skill has an optional notification-only stable Archify update checker and bounded network access for authored remote brand assets. It never upgrades this plugin automatically.
```

**依据 4 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:565-579](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L565-L579)

移除后核对依赖与基础启动。

<details>
<summary>查看原文（15行）</summary>

```text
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
```

</details>

#### 缺口

- 未计量模型账单及核图时间。
  **影响**：无法给出单位交接成本。
  **进一步探讨**：同仓同模型对照手工维护，按合格图稿分别记录账单和分钟。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何检验交接记录能否减少误判？

**研究主题**：新假设与验证

#### 完整回答

只显示包版本会遗漏同名优先级，只显示路径又难发现同目录正文发生变化。可在交接清单同时写入包版本、实际技能路径和独立计算的正文摘要，保留项目有意定制的说明。与单看包版本相比，这可能减少把定制版误判为过期的次数，但若团队已锁定项目副本，额外记录只会增加维护负担。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/PACKAGE_README.md:23-23](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/PACKAGE_README.md#L23-L23)

作者提示个人与项目技能可覆盖包。

```text
Personal and project copies named `archify` outrank this bundle on the target host. A successful plugin upgrade does not necessarily upgrade the effective Skill. Check the actual loaded source path and body/version when diagnosing a stale Skill; do not automatically remove live personal/project copies.
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:538-547](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L538-L547)

实际定义路径和摘要提供对照信号。

<details>
<summary>查看原文（10行）</summary>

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
```

</details>

#### 缺口

- 记录对排障是否有帮助尚无对照。
  **影响**：不纳入已有收益。
  **进一步探讨**：随机交叉分配纯净、定制与陈旧副本，比较定位错误率和用时；错误不降或耗时上升则放弃。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
