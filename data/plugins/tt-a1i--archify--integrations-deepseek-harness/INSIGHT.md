# Archify DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[35b2230](https://github.com/tt-a1i/archify/tree/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 113,031](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=113%2C031&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tt-a1i/archify) [![npm 30d 54,748](https://img.shields.io/static/v1?label=npm+30d&message=54%2C748&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tt-a1i/archify-dsh)
<!-- END META -->

> **功能**：按需为 DeepSeek Harness 提供 Archify 架构图技能包。

> **亮点**：按包分发锁定来源，验收设计进一步比对实际加载正文与路径，有助于定位旧副本覆盖。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：默认根保留同名优先级，根项目新版本也不会自动进入适配器。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 交接架构图时适配器增加了哪些能力？](#detail-section-11)
  - [Q02 · 根项目的版本更新会直接进入 DSH 包吗？](#detail-section-12)
  - [Q03 · 升级后为什么仍可能加载旧正文？](#detail-section-13)
  - [Q04 · 怎样判定一次隔离制图试用值得保留？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：仓库接手者需要能对照源码的架构图。[Q01](#research-q01)

手工复制也可得到同一技能，但各环境副本需自行管理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能分发 | 按配置加载架构图指令 | 需安装预制包 |
| 保留默认目录 | 与个人和项目技能共存 | 同名副本可能优先 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 精确 CLI 与兼容 Node | 试用需要 | 加载文件系统提供者 | 不扩大版本结论 |
| 预制包 | 必需 | 携带技能正文 | 原仓子目录不等同制品 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者创建隔离配置 | 记录基础技能 |
| 验证 | 读取有效路径和正文 | 核实来源后制图 |
| 退出 | 移除测试包并回查 | 基础技能仍在 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 下载空间未知 | 核对宿主与来源 | 有重名风险 |
| 持续 | 模型与渲染用量未知 | 图上关系回查 | 需人工复核 |
| 恢复 | 保存副本开销未知 | 卸载并核对默认目录 | 勿删除个人技能 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分发 | 固定版本与资源目录 | 制品实际内容 |
| 交接 | 可设计路径对照 | 图形正确性 |

> **思考**：默认根保留同名优先级，根项目新版本也不会自动进入适配器。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：按包分发锁定来源，验收设计进一步比对实际加载正文与路径，有助于定位旧副本覆盖。[Q02](#research-q02) [Q03](#research-q03)

制品固定和有效来源断言分开，避免只看安装声明。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

默认根保留同名优先级，根项目新版本也不会自动进入适配器。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在目标 CLI 的隔离配置试用，先核对路径和正文再复核三条图上关系。若基础技能受影响，卸载测试包并回查配置。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查适配器、固定清单、制包与验收脚本。未安装或生成实际图。 把有效技能来源与图一起交接或可减少版本误判，若返工不降则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/package.json、integrations/deepseek-harness/cordis.patch.yml、integrations/deepseek-harness/lib/index.js、integrations/deepseek-harness/README.md、integrations/deepseek-harness/scripts/distribution-acceptance.mjs、CHANGELOG.md、integrations/deepseek-harness/release.json、integrations/deepseek-harness/scripts/release-source.mjs、integrations/deepseek-harness/scripts/pack.mjs 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查适配器、固定清单、制包与验收脚本。未安装或生成实际图。
- 下一步：对照有效路径、正文摘要和可独立打开的图。

**分析版本**

- **仓库**：[tt-a1i/archify](https://github.com/tt-a1i/archify)
- **版本号**：1.2.0（[固定提交 35b2230](https://github.com/tt-a1i/archify/tree/35b223035dc0f99287838ed3d51f9ac373877ffe)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把有效技能来源与图一起交接或可减少版本误判，若返工不降则放弃。[Q04](#research-q04)

对照有效路径、正文摘要和可独立打开的图。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 287 | — | — | 5362 |
| .js | source | 1 | 21 | 19 | 0 | — |
| .mjs | source | 5 | 1009 | 904 | 43 | — |
| .mjs | test | 10 | 1227 | 1130 | 19 | — |

</details>

**活跃度**

[![Issue 未关闭 199](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=199&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 83](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=83&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=54&color=737b86&logo=github)](https://github.com/tt-a1i/archify/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：接手者能否在目标 DSH 环境加载正确版本并复核架构图？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 交接架构图时适配器增加了哪些能力？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

接手陌生仓库的开发者需要一张能打开且能对应源码的架构图。个人手动复制 Skill 也能获得制图指令。子包的补丁直接配置宿主文件系统提供者，从当前 profile 解析已安装包的清单，以同目录 skills 为打包根，同时保留默认搜索目录。导出的定位函数展示相同解析条件，补丁本身使用内联表达式。增量在于可按环境安装固定技能；渲染与分析归上游，补丁没有额外注入原生制图工具。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:2-16](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/package.json#L2-L16)

发布范围和入口

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:4-10](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/cordis.patch.yml#L4-L10)

真正生效的提供者配置

```text
- insert:
    - id: archify-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: archify-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@tt-a1i/archify-dsh/package.json')), 'skills')
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/lib/index.js:7-20](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/lib/index.js#L7-L20)

定位辅助与错误条件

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

**依据 4 · 源码核查**：[integrations/deepseek-harness/README.md:13-15](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/README.md#L13-L15)

作者界定适配范围

```text
`release.json` records the released package's immutable Skill source commit, Skill version, and target DSH acceptance version; historical release pins remain in their tags. Packaging uses the canonical clean-Skill stager against that commit, preserving license notices and excluding development files. Adapter version 0.1.0 and its `archify-dsh-v0.1.0` tag remain unchanged; reproduce that old release by checking out its tag first.

The adapter registers no native render/validate/deliver tools, custom Web client, Produced Files chips, telemetry, credentials handling, background services, or install hooks. The bundled Skill includes an optional, notification-only stable Archify update checker; it never upgrades the plugin. Authored remote brand assets may also use the Skill's bounded network path. The adapter itself makes no network requests.
```

**依据 5 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:494-501](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L494-L501)

作者设计的工作区演练

```text
for (const args of [['doctor'], ['demo', path.join(workspace, 'installed-smoke')]]) {
  const installedSmoke = run(process.execPath, [installedCli, ...args], {
    cwd: workspace,
    timeout: 120_000,
  });
  requireStatus('installed-skill-smoke', installedSmoke, { command: `installed archify ${args[0]}` });
}
pass('installed-skill-smoke', { skillRoot, commands: ['doctor', 'demo'] });
```

#### 缺口

- 没有实际渲染和图上关系准确率。
  **影响**：安装不能证明架构解释正确。
  **进一步探讨**：用有三条已知调用路径的小仓库，请接手者逐条回查。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 根项目的版本更新会直接进入 DSH 包吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

不会。固定树根变更记录列出 3.4.0 的编辑与导出功能，适配器 1.2.0 的清单锁定技能 3.3.0 与目标 CLI 0.2.2-rc.5。制包读取独立提交，在暂存副本核验技能版本，并检查包内关键文件。当前根代码、通用压缩包和已安装技能因此不能互作版本证据。即便当前制包脚本可读，也未直接复验锁定提交的所有功能与远端制品。

#### 证据与依据

**依据 1 · 源码核查**：[CHANGELOG.md:7-15](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/CHANGELOG.md#L7-L15)

根发布单列功能

```text
## [3.4.0] — 2026-12-19

### Added

- **Offline Direct Edit mode in Viewer (#1807).** Opt-in interactive canvas editing with magnetic alignment guides, multi-select, styling controls, and JSON patch recovery directly inside self-contained HTML diagrams.
- **Four hand-drawn visual presets (#1778).** Added `sketch`, `pastel`, `playbook`, and `notebook` visual presets alongside Classic in the Viewer.
- **Direction 1 visual system, +28 semantic icons, and Style V2 upgrades (#1810, #1835, #1865, #1867).** Expanded the semantic icon library (+28 icons), shipped Direction 1 cards and Stripe/Linear connectors, Tree Style V2 corners with haloed branch junctions, and Sequence centered Direction 1 participant headers with fixed-size open chevron message arrows.
- **Editable PowerPoint (`.pptx`) Story decks and `.excalidraw` export (#1791, #1792, #1809).** Added offline `.pptx` slide deck export with Stage presenter step mode for Story, and native offline `.excalidraw` export in both CLI and Viewer (preserving ERD field change markers).
- **GitHub Action for PR architecture diffs and GitLab MR Story walkthroughs (#1790, #1604).** Added `archify-action` for live pull-request architecture diffs and drift checks, plus GitLab merge request Story walkthrough support.
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/release.json:1-5](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/release.json#L1-L5)

固定技能来源和目标 CLI

```text
{
  "sourceCommit": "af3aaf3c36762f2afb62a4a09533f6c7273b07e5",
  "skillVersion": "3.3.0",
  "dshVersion": "0.2.2-rc.5"
}
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/release-source.mjs:78-93](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/release-source.mjs#L78-L93)

取独立源码并检查版本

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

**依据 4 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:21-26](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/pack.mjs#L21-L26)

分开暂存适配器与技能

```text
try {
  stageAdapter(stage);
  releaseSnapshot(snapshot);
  stageCleanSkill({ repoRoot: snapshot, destination: path.join(stage, 'skills', 'archify') });


```

**依据 5 · 源码核查**：[integrations/deepseek-harness/scripts/pack.mjs:60-66](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/pack.mjs#L60-L66)

制品文件检查

```text
  const files = packMeta.files.map((file) => ({ path: file.path }));
  const packagedPaths = new Set(files.map(({ path: filePath }) => filePath.replace(/^package\//, '')));
  for (const required of ['package.json', 'release.json', 'cordis.patch.yml', 'README.md', 'CHANGELOG.md', 'LICENSE', 'lib/index.js', 'skills/archify/SKILL.md']) {
    if (!packagedPaths.has(required)) throw new Error(`DSH tarball is missing required file: ${required}`);
  }
  const destination = path.resolve(out || path.join(process.cwd(), produced));
  fs.mkdirSync(path.dirname(destination), { recursive: true });
```

**依据 6 · 源码核查**：[integrations/deepseek-harness/README.md:41-51](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/README.md#L41-L51)

指定预制包和独立升级

<details>
<summary>查看原文（11行）</summary>

````text
Use the prebuilt npm package with an exact version. Do not install from Git source.

```bash
dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0
```

## Upgrade

The 1.2.0 release gate covers a clean installation and upgrading the previous plugin releases 0.1.0, 1.0.0, and 1.1.0 to 1.2.0 in the same isolated profile on `@deepseek-ai/dsh@0.2.2-rc.5`. Older hosts are not 1.2 targets: update the host separately before upgrading the plugin. The Node requirement remains `^22.19.0 || >=24.0.0`; the three-platform release gate runs on Node 22. See the [adapter changelog](CHANGELOG.md) for the bundled Archify change.

Run the same exact-version install command above in each profile that uses Archify. Updating DSH itself or the Archify repository does not update an already installed plugin.
````

</details>

#### 缺口

- 没有下载并核对发布包和上游固定提交。
  **影响**：不能把编辑和导出能力作为本次推荐依据。
  **进一步探讨**：核对实际包版本、内容和打开结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 升级后为什么仍可能加载旧正文？

**研究主题**：依赖、兼容与流程、工程质量与复用、效果与总成本

#### 完整回答

保留默认目录可以继续使用个人和项目技能，却也使同名副本有机会优先。验收脚本在独立目录准备旧正文，去掉前言后独立计算摘要，再同时校验有效路径和正文，覆盖个人、项目、并存及移除覆盖后的回落。卸载还要检查配置层和基础环境。由此可借鉴的是直接检查运行时加载对象；脚本本身不代表当前用户环境已通过。用户需核对宿主版本及路径，不能擅自删除已有副本。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/README.md:17-31](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/README.md#L17-L31)

优先级及重复扫描负担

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

**依据 2 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:525-546](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L525-L546)

独立摘要与路径断言

<details>
<summary>查看原文（22行）</summary>

```text
// A new bundle must not be mistaken for the effective Skill when an older
// personal/project copy has precedence. Use a real historical Skill body,
// only in disposable roots, and restart the host for each observation.
const oldSkillSource = run('git', ['show', '7158026e852f3aa6578c741e673b46d7878c92c1:archify/SKILL.md'], { cwd: repoRoot });
requireStatus('shadowing-source', oldSkillSource);
// The pinned CLI host loads the frontmatter-free, trimmed Markdown body.
// Hash that expected historical body independently of the host probe; hashing
// raw SKILL.md bytes would test frontmatter/outer whitespace instead of loading.
// A host parser change requires reviewing this exact-host contract, not weakening
// the loaded-body/path checks or copying the observed hash into the expectation.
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
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:548-562](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L548-L562)

覆盖和回落组合

<details>
<summary>查看原文（15行）</summary>

```text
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

**依据 4 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:565-579](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L565-L579)

卸载后核对配置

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

- 其他 CLI 和桌面环境未验证。
  **影响**：兼容判断限于声明环境。
  **进一步探讨**：在独立 profile 检查安装前后默认技能和有效来源。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判定一次隔离制图试用值得保留？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

仅考虑作者指定版本的独立 CLI 环境。先核对已加载技能，再交付一张可独立打开的图，并附三条源码路径和技能来源。与手动复制技能及只附包版本的交付对照，统计错误版本识别、关系核对耗时和总返工。若来源回执未降低误用或准备时间超过收益，就放弃。卸载测试包、核查默认技能，保留用户自己的技能文件。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:538-545](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L538-L545)

来源回执可以包含路径和摘要

```text
async function verifyShadow(stage, expectedFile, expectedHash) {
  const { probe } = await probeProfile(PROFILE, stage);
  const definition = probe.definitions.archify;
  if (!definition?.path || sameEntry(expectedFile, definition.path).status !== 'match'
    || definition.contentSha256 !== expectedHash) {
    fail(stage, 'effective Archify body/path does not match the expected precedence', { definition, expectedFile });
  }
  pass(stage, { effectivePath: definition.path, contentSha256: definition.contentSha256 });
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/scripts/distribution-acceptance.mjs:659-671](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/scripts/distribution-acceptance.mjs#L659-L671)

升级后退出检查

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

**依据 3 · 源码核查**：[integrations/deepseek-harness/README.md:5-5](https://github.com/tt-a1i/archify/blob/35b223035dc0f99287838ed3d51f9ac373877ffe/integrations/deepseek-harness/README.md#L5-L5)

作者明确目标环境

```text
The currently published npm package is **v1.2.0**. It bundles Archify Skill **3.3.0** and supports the exact developer-preview **`@deepseek-ai/dsh@0.2.2-rc.5`** on Node.js **`^22.19.0 || >=24.0.0`**. The 1.2 adapter contract covers this exact DSH host version; it does not make the host stable or guarantee compatibility with other DSH versions.
```

#### 缺口

- 尚无接手者独立验收。
  **影响**：只能支持有限试用。
  **进一步探讨**：记录核查命中数、漏项和准备时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
