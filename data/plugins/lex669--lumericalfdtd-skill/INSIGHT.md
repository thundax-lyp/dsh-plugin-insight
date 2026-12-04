# Lumerical FDTD Skills

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[04e49f1](https://github.com/Lex669/LumericalFDTD-skill/tree/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lex669/LumericalFDTD-skill)
<!-- END META -->

> **功能**：在 DeepSeek Harness 注册 Ansys Lumerical FDTD 技能，覆盖建模、仿真、数据分析和结果验收。

> **亮点**：把既有模型技术分成建模、求解和不依赖求解器的后处理，同时通过宿主注册技能，便于查找和使用。见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：独立 Python 样板不写结果数组，正文的重试限制没有程序门禁，真实任务须回读日志、数组和物理判据。见 [Q03](#research-q03)。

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
  - [Q01 · 哪种重复仿真受益于技能分段？](#detail-section-11)
  - [Q02 · DSH 如何发现、读取与卸载技能？](#detail-section-12)
  - [Q03 · 求解和后处理如何交接，失败如何停止？](#detail-section-13)
  - [Q04 · 在什么成本和失败条件下值得试用？](#detail-section-14)
  - [Q05 · 运行清单是否能减少错认最新结果？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有已验证光学仿真环境的工程师，可以沿分阶段技能准备脚本和验收工件。见 [Q01](#research-q01)。

基线是用 Lumerical 图形界面和现有脚本做同一个任务，再人工记录参数、结果和图表。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| DSH 技能提供者 | 发现、加载仿真流程和相对资源 | 依赖 DSH skills 服务，提供者只读 |
| 分阶段流程 | 指导建模、执行与已有数组后处理 | 求解需用户授权的本地环境和目标依赖 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH skills 服务 | 是 | 导入技能而非安装求解器 | 提供者不能注册 |
| Lumerical、许可与对应 Python API | 求解阶段必需 | 执行仿真 | 改为用户确认环境 |
| NumPy 与 Matplotlib | 后处理必需 | 处理数组和绘制图表 | 无法复现图表 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 用户核对宿主与求解器 | 技能可载入且基准模型已知 |
| 执行 | 会话按授权运行并回读任务 | 检查工程、日志及本次数组 |
| 验收 | 工程师读指标、图表和输入 | 不一致时退出辅助流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 已有求解器及许可 | 确认路径、依赖和判据 | 授权与上手时长未知 |
| 持续使用 | 求解时间与计算资源 | 复核模型、日志和图表 | 重复开销待测 |
| 失败恢复 | 可能占用额外求解资源 | 核对后台任务、回退原脚本 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 技能发现 | 宿主可注册并按资源目录读取 | 目标宿主上的可用性 |
| 分段交接 | 正文约定工件和物理验收 | 实际结果质量 |
| 重画图与重跑分离 | 后处理以数组为输入 | 实际节省的时间 |

> **思考**：独立 Python 样板不写结果数组，正文的重试限制没有程序门禁，真实任务须回读日志、数组和物理判据。见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把既有模型技术分成建模、求解和不依赖求解器的后处理，同时通过宿主注册技能，便于查找和使用。见 [Q01](#research-q01) 与 [Q02](#research-q02)。

技能注册与求解职责分离，宿主管理提供者卸载。解析器按规定键加载，坏元数据按条忽略，见 [Q02](#research-q02)。

<a id="detail-section-5"></a>

### 1.4 主要限制

独立 Python 样板不写结果数组，正文的重试限制没有程序门禁，真实任务须回读日志、数组和物理判据。见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在有基准结果的隔离目录核对一个公开两维样例。运行结束后核对数组和工程出处。条件不符时保留日志并返回原脚本。见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认宿主技能接线以及流程与样板边界。真实求解、真实宿主兼容和采用收益未验证。

- 已检查：作者 README、包清单、源码路径 skills/LumericalFDTD/SKILL.md、skills/LumericalFDTD-modeling/SKILL.md、skills/LumericalFDTD-analysis/SKILL.md、package.json、.dsh-plugin/index.js、skills/LumericalFDTD-simulation/SKILL.md、skills/LumericalFDTD/scripts/template.py、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：已核对固定宿主提供者、四项技能职责和公开样板。未执行目标代码、宿主、许可证检查或仿真。
- 下一步：用公开模型对照同版求解器上的已知结果，比较人工脚本和技能，包括记录数组归属与退出行为。

**分析版本**

- **仓库**：[Lex669/LumericalFDTD-skill](https://github.com/Lex669/LumericalFDTD-skill)
- **版本号**：1.3.0（[固定提交 04e49f1](https://github.com/Lex669/LumericalFDTD-skill/tree/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为一次运行绑定工程、数组、任务状态和图表目录，可用受控小样检验是否减少错认。见 [Q05](#research-q05)。

用公开模型对照同版求解器上的已知结果，比较人工脚本和技能，包括记录数组归属与退出行为。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 2400 | — | — | 23148 |
| .js | source | 5 | 1029 | 956 | 31 | — |
| .mjs | source | 5 | 430 | 407 | 6 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Lex669/LumericalFDTD-skill/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Lex669/LumericalFDTD-skill/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Lex669/LumericalFDTD-skill/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在已有求解器和基准模型条件下，DSH 技能如何把建模、求解、分析与结果验收连成一项可核查任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪种重复仿真受益于技能分段？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已有 Lumerical 授权和固定基准模型的光学工程师或课题组，重复变化材料或源参数时，需要把仿真输入、工程文件、结果数组、图表和关键指标交接给下一位读者。原办法是用 Lumerical GUI 操作并人工记参数，或用自己维护的 Python 脚本。完整技能把建模、执行、检查日志、后处理和验收组织在一个工作流内，同时保留只建模和只分析的入口。只需要从已有数值重画图时，分析脚本可以不重启求解器；建模技能交付不带求解的模型脚本。贡献在交接格式与小样任务约束，求解器和光学模型仍来自原有环境与用户。用户未能定义材料或量化判据时，分阶段并不能补足物理假设。

#### 证据与依据

**依据 1 · 作者声明**：[skills/LumericalFDTD/SKILL.md:13-35](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD/SKILL.md#L13-L35)

作者要求完整任务交付运行、数据、图表和报告，而非只生成脚本。

<details>
<summary>查看原文（23行）</summary>

```text
每次处理完整 FDTD 任务时严格遵循以下三阶段流水线。**创建文件只是准备阶段，运行仿真才是核心工作。**

### 阶段 A：准备与建模

1. **理解需求** — 确认器件结构（几何参数、材料）、光源（波长范围、偏振）、监视器要求、验收条件
2. **环境探测**（本会话首次时）— 定位 Lumerical Python 解释器路径
3. **编写 `*_sim.py`** — 生成仿真脚本，包含结构构建、光源、监视器、`fdtd.run()`、数据保存

> 仅需建模不跑仿真 → 改用 `lumerical-fdtd-modeling` skill

### 阶段 B：执行仿真（不可跳过，不可省略）

4. **运行仿真脚本** — 用 shell 工具（DeepSeek Harness: `pwsh` / Claude Code: Bash）调用 Lumerical Python 解释器执行 `*_sim.py`
5. **检查输出** — 确认 `.fsp` 和 `.npz` 文件已生成，检查日志无致命错误
6. **如遇错误** — 读取 `references/common-errors.md`，修复脚本，回到步骤 4。**最多重试 5 次**，超过则向用户报告所有尝试过的修复及错误，请求人工介入
7. **编写并运行 `*_analysis.py`** — 读取 `.npz` 数据，计算指标，绘图保存 `.png` 到**新建的 `pic/<label>_run_<NN>/` 子目录**（归档约定见「文件管理规则」；辅助函数 `new_run_dir` 见 `lumerical-fdtd-analysis` skill 模板，只写入 `*_analysis.py`，不写入 `*_sim.py`）

> 仅需分析已有数据 → 改用 `lumerical-fdtd-analysis` skill

### 阶段 C：验收

8. **验证结果** — 进入**最新 run 子目录**（`NN` 最大者）检查其中的 `.png` 图表是否满足验收条件（透射率、模式分布、衍射环等），不满足则调整 `*_sim.py` 参数回到步骤 4
9. **更新 REPORT.md** — 记录仿真参数、结果摘要、图表说明，并注明本次图表的 run 目录路径（如 `pic/glass_gaussian_run_02/`）
```

</details>

**依据 2 · 作者声明**：[skills/LumericalFDTD-modeling/SKILL.md:8-20](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-modeling/SKILL.md#L8-L20)

建模技能的范围和需要确认的输入。

<details>
<summary>查看原文（13行）</summary>

```text
# FDTD 结构建模器

## 职责范围

本 skill **仅负责**结构建模阶段：构建几何、设置材料、配置光源和监视器、定义网格覆盖。输出纯建模脚本（不含 `fdtd.run()`），供后续仿真 skill 使用。

**不负责**：运行仿真（→ `lumerical-fdtd-simulation`）、数据分析（→ `lumerical-fdtd-analysis`）、端到端全流程（→ `lumerical-fdtd`）。

## 工作流

### 1. 理解需求

确认以下信息后开始编写脚本。若用户未明确提供，主动询问：
```

</details>

**依据 3 · 作者声明**：[skills/LumericalFDTD-analysis/SKILL.md:23-41](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-analysis/SKILL.md#L23-L41)

分析阶段用数组，主要依赖数据与绘图库，无需重新调用求解器。

<details>
<summary>查看原文（19行）</summary>

````text

```powershell
ls path/to/project/data/
# 确认 results.npz 等文件存在
```

### 2. 编写分析脚本

按模板生成 `*_analysis.py`（纯数据分析，不调 `lumapi.FDTD`）。

> **每次运行分析脚本必须新建独立的 run 子目录保存图表（`pic/<label>_run_<NN>/`），禁止直接写入 `pic/` 根目录**。下方模板内嵌的 `new_run_dir()` 辅助函数及调用**必须完整保留**，不得删除或改写；`label` 需按本次仿真内容填写（规则见「图表归档约定」）。

```python
import os
import glob
import numpy as np
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
````

</details>

#### 缺口

- 没有实际小组工时或采用数据
  **影响**：只能说明流程结构和可能减少的重复整理
  **进一步探讨**：选择具可靠基准的小样比较图形界面、已有脚本和技能流程

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · DSH 如何发现、读取与卸载技能？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

根 manifest 导出宿主文件，通过 Cordis patch 挂载包。宿主注入 skills，注册只读提供者并保留卸载 disposer。列举时读取技能目录，加载目录内 SKILL.md 或顶层 Markdown，检查名称和入口标志，将技能自己的目录作为资源基址。目录打不开回空列表并标 complete=false；个别内容打不开或 frontmatter 无效会被忽略，不能因安装成功就认定四项都可加载。读取正文时按定位重新打开，因而正文可反映修改，而提供者读盘不调用 Lumerical。frontmatter 是窄格式解析，接受规范可调用键，旧键会拒绝，不应把它当通用 YAML 实现。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:13-29](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/package.json#L13-L29)

根导出、发布清单和补丁走实际宿主入口。

<details>
<summary>查看原文（17行）</summary>

```text
  "exports": {
    ".": "./.dsh-plugin/index.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./.dsh-plugin/icon.svg"
  },
  "files": [
    ".dsh-plugin/index.js",
    ".dsh-plugin/cordis.patch.yml",
    ".dsh-plugin/icon.svg",
    "locale/*.json",
    ".dsh-plugin/docs",
    "skills"
  ],
  "dsh": {
    "bundle": { "patch": "./.dsh-plugin/cordis.patch.yml" }
  }
```

</details>

**依据 2 · 源码核查**：[.dsh-plugin/index.js:20-35](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/.dsh-plugin/index.js#L20-L35)

提供者动线为挂载后注册、卸载后释放。

<details>
<summary>查看原文（16行）</summary>

```text
export const name = 'lumerical-fdtd-skills'
export const inject = ['skills']

/**
 * Serve this repository's skills directory to the harness skill registry.
 * @param ctx - host plugin context carrying `ctx.skills`.
 * @param config - optional `{ skillsDir }`; a relative directory resolves against this package.
 */
export function apply(ctx, config = {}) {
  const skillsDir = resolveSkillsDir(config.skillsDir)
  const dispose = ctx.skills.registerProvider((control) => new RepositorySkillProvider(ctx, control, skillsDir))
  // The registry owns the entry; this effect guarantees that unloading the
  // bundle also releases the provider instead of leaving a stale registration.
  ctx.effect(function* () {
    yield () => { dispose() }
  }, 'lumerical-fdtd skill provider')
```

</details>

**依据 3 · 源码核查**：[.dsh-plugin/index.js:53-94](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/.dsh-plugin/index.js#L53-L94)

枚举与按目录返回资源基址，直读当前正文。

<details>
<summary>查看原文（42行）</summary>

```text
  /** Discover every readable skill summary. */
  async list(options = {}) {
    const candidates = []
    let entries
    try {
      entries = await readdir(this.skillsDir, { withFileTypes: true })
    } catch (error) {
      this.ctx.logger.warn(`lumerical-fdtd skills: cannot read ${this.skillsDir}: ${errorMessage(error)}`)
      return { candidates, complete: false }
    }
    entries.sort((left, right) => left.name.localeCompare(right.name))
    for (const entry of entries) {
      if (this.disposed) break
      if (entry.name.startsWith('.')) continue
      const path = skillFileOf(this.skillsDir, entry)
      if (path === undefined) continue
      const parsed = await this.readSkill(path, options.signal)
      if (parsed === undefined) continue
      candidates.push({
        ...parsed.summary,
        provider: PROVIDER_NAME,
        source: SOURCE,
        rank: RANK,
        locator: { path, directory: dirname(path) },
        resourceBase: { kind: 'directory', path: dirname(path) },
      })
    }
    return { candidates, complete: true }
  }

  /** Load the current body for one previously discovered skill. */
  async get(candidate, options = {}) {
    const locator = candidate.locator
    const parsed = await this.readSkill(locator.path, options.signal)
    if (parsed === undefined) return undefined
    return {
      ...parsed.summary,
      provider: PROVIDER_NAME,
      source: SOURCE,
      resourceBase: { kind: 'directory', path: locator.directory },
      content: parsed.content,
    }
```

</details>

**依据 4 · 源码核查**：[.dsh-plugin/index.js:110-141](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/.dsh-plugin/index.js#L110-L141)

无内容或无效 frontmatter 时不输出技能候选。

<details>
<summary>查看原文（32行）</summary>

```text
    const frontmatter = parseFrontmatter(raw)
    if (frontmatter === undefined) {
      this.ctx.logger.warn(`lumerical-fdtd skills: ${path} ignored, missing YAML frontmatter`)
      return undefined
    }
    const skillName = stringField(frontmatter.data, 'name')
    const description = stringField(frontmatter.data, 'description')
    if (skillName === undefined || description === undefined) {
      this.ctx.logger.warn(`lumerical-fdtd skills: ${path} ignored, frontmatter requires name and description`)
      return undefined
    }
    if (!SKILL_NAME.test(skillName)) {
      this.ctx.logger.warn(`lumerical-fdtd skills: ${path} ignored, invalid skill name "${skillName}"`)
      return undefined
    }
    let invocation
    try {
      invocation = parseInvocation(frontmatter.data)
    } catch (error) {
      this.ctx.logger.warn(`lumerical-fdtd skills: ${path} ignored, ${errorMessage(error)}`)
      return undefined
    }
    const whenToUse = stringField(frontmatter.data, 'whenToUse')
    return {
      summary: {
        name: skillName,
        description,
        ...whenToUse === undefined ? {} : { whenToUse },
        invocation,
        path,
      },
      content: frontmatter.body.trim(),
```

</details>

**依据 5 · 源码核查**：[.dsh-plugin/index.js:146-166](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/.dsh-plugin/index.js#L146-L166)

解析文件规则和规范调用标志。

<details>
<summary>查看原文（21行）</summary>

```text
function skillFileOf(root, entry) {
  if (entry.isDirectory()) return join(root, entry.name, 'SKILL.md')
  if (entry.isFile() && entry.name.toLowerCase().endsWith('.md')) return join(root, entry.name)
  return undefined
}

function parseInvocation(data) {
  rejectLegacyInvocationKey(data, 'disableModelInvocation', 'disable-model-invocation')
  rejectLegacyInvocationKey(data, 'userInvocable', 'user-invocable')
  const disableModelInvocation = frontmatterBoolean(data, 'disable-model-invocation')
  const userInvocable = frontmatterBoolean(data, 'user-invocable')
  return {
    modelInvocable: disableModelInvocation !== true,
    userInvocable: userInvocable !== false,
  }
}

function rejectLegacyInvocationKey(data, legacy, canonical) {
  if (Object.hasOwn(data, legacy)) {
    throw new Error(`frontmatter field "${legacy}" is unsupported; use "${canonical}"`)
  }
```

</details>

#### 缺口

- 未真机验证四份技能在目标宿主均能被解析和调用
  **影响**：安装可见和技能实际可用需分别确认
  **进一步探讨**：经授权在目标宿主检查四个名字和相对资源能否加载

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 求解和后处理如何交接，失败如何停止？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

提供者交付流程文本，执行由会话调用授权的 shell。仿真说明先定位 Lumerical 对应 Python，找不到推荐 Windows 或 Linux 路径就询问用户。脚本经 lumapi 构建仿真区域、工程和监视器，执行并提取数值。仿真技能要求查看工程、结果数组和日志。若宿主返回后台任务 ID，应等待并回读，而不是把超时当进程退出。失败最多五次的规则写在技能正文及伪代码中，没有宿主插件代码计数、限额或重启求解器。后处理单独生成图和数值检查。独立 Python 样板在运行前保存工程，读取 E/T 后仅打印完成，不持久化数组或绘图，还需要按工作流补写导出并确认路径。已有文件或成功打印不足以证明本次产物正确。

#### 证据与依据

**依据 1 · 作者声明**：[skills/LumericalFDTD-simulation/SKILL.md:16-45](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-simulation/SKILL.md#L16-L45)

环境定位按说明执行，缺安装路径需要人工提供。

<details>
<summary>查看原文（30行）</summary>

````text
## 前置条件

仿真脚本 `*_sim.py`（或 `*_model.py` 加上 `fdtd.run()` 和 `fdtd.save()` 调用）必须已存在。若不存在，先使用建模 skill。

## 环境探测（本会话首次执行）

### 1. 探测操作系统

- **Windows**: `python.exe`，路径含盘符，反斜杠分隔
- **Linux**: `python` 或 `python3`，正斜杠分隔

### 2. 定位 Lumerical Python 解释器

按以下优先级尝试：

**Windows 常见路径：**
```
C:\Apps\ANSYS Inc\v252\Lumerical\python\python.exe
C:\Program Files\ANSYS Inc\v252\Lumerical\python\python.exe
C:\Program Files\Lumerical\v252\python\python.exe
```

**Linux 常见路径：**
```
/opt/ansys_inc/v252/Lumerical/python/python
/opt/lumerical/v252/python/python
/usr/local/lumerical/v252/python/python
```

若所有默认路径都不存在，**向用户询问**实际安装路径和版本号。
````

</details>

**依据 2 · 作者声明**：[skills/LumericalFDTD-simulation/SKILL.md:59-104](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-simulation/SKILL.md#L59-L104)

执行、检查日志和有限重试是文本流程，含后台任务边界。

<details>
<summary>查看原文（46行）</summary>

````text
## 仿真执行

### 执行步骤

```
# 步骤 1：运行仿真脚本（耗时最长）
shell: & 'PYTHON_PATH' 'path/to/project_sim.py'      # DSH: pwsh 工具，设 timeoutMs；Claude Code: Bash，设 timeout

# 步骤 2：确认输出
shell: ls path/to/project/data/
# 预期：results.npz 等文件

# 步骤 3：检查日志
shell: cat path/to/project/fsp/*_p0.log
# 确认无致命错误
```

### 超时设置

| 仿真规模 | 超时（DSH `timeoutMs` / Claude Code `timeout`） |
|---------|---------|
| 简单 2D | 300,000ms (5 分钟) |
| 中等 3D | 1,200,000ms (20 分钟) |
| 大型参数扫描 | 6,000,000ms (100 分钟) |

> DeepSeek Harness 的 `pwsh` 超时后命令转入后台 job（返回 job id），不会中断仿真：不要重复运行，改用 `job_output` 等待并收集结果。

## 错误处理循环（最多 5 次重试）

```
重试次数 = 0
while 仿真未成功 and 重试次数 < 5:
    运行 sim.py
    if 报错:
        读取 ../LumericalFDTD/references/common-errors.md
        根据错误类型定位解决方案
        修复脚本
        重试次数 += 1
    else:
        检查 .npz 存在 → 继续
        检查 .fsp 存在 → 继续

if 重试次数 >= 5:
    向用户报告：自动修复已达上限，需人工介入
    列出所有尝试过的修复及对应错误信息
```
````

</details>

**依据 3 · 源码核查**：[skills/LumericalFDTD/scripts/template.py:34-46](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD/scripts/template.py#L34-L46)

模板依赖真实路径并使用已安装求解器。

<details>
<summary>查看原文（13行）</summary>

```text
# 输出路径（根据 OS 使用对应格式）
# Windows: "C:\\path\\to\\output"
# Linux:   "/path/to/output"
output_dir = "__OUTPUT_DIR__"

# ==========================================
# 仿真构建
# ==========================================
with lumapi.FDTD(hide=True) as fdtd:
    # --- 2025 R2 仿真区域（必须显式 addfdtd()）---
    fdtd.addfdtd()                          # ← 不可省略！构造函数不自动创建 FDTD 求解器
    fdtd.set("x", 0)
    fdtd.set("y", 0)
```

</details>

**依据 4 · 源码核查**：[skills/LumericalFDTD/scripts/template.py:90-102](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD/scripts/template.py#L90-L102)

样板只保存工程并提取变量，无数组落盘和图表。

<details>
<summary>查看原文（13行）</summary>

```text
    # --- 保存并运行 ---
    fdtd.save(f"{output_dir}\\simulation.fsp")
    fdtd.run()

    # --- 提取结果 ---
    E = fdtd.getresult("monitor", "E")
    T = fdtd.getresult("monitor", "T")

# ==========================================
# 后处理（with 块外）
# ==========================================
# E 和 T 在此可用
print("Simulation completed.")
```

</details>

**依据 5 · 作者声明**：[skills/LumericalFDTD-analysis/SKILL.md:87-96](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-analysis/SKILL.md#L87-L96)

验收还要求按预期波长、场型和单位核查。

<details>
<summary>查看原文（10行）</summary>

```text
### 4. 验证结果

进入**最新 run 子目录**（`NN` 最大者，如 `pic/glass_gaussian_run_02/`），检查其中的 `.png` 图表是否满足验收条件：

| 验收维度 | 检查项 |
|---------|--------|
| **透射率** | 峰值/谷值在预期波长？数值合理（0-1）？ |
| **场分布** | 模式图样是否符合物理预期？ |
| **衍射图案** | Airy 环是否可见？中央亮斑尺寸是否符合 `r₁ = 1.22λL/D`？ |
| **图表质量** | 坐标轴标注、单位、图例是否齐全？分辨率是否足够？ |
```

</details>

#### 缺口

- 没有本版求解器和许可证环境验证
  **影响**：模型具备何种计算能力及工具超时行为尚待核对
  **进一步探讨**：用已知透射率的小样核对日志、唯一任务、数组维度与图表

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 在什么成本和失败条件下值得试用？

**研究主题**：效果与总成本、采用判断

#### 完整回答

适合已有合法 Lumerical 安装、懂物理判据并已维护一套参考脚本的人，先用能由团队人工复核的小样。首次要确认宿主许可的 shell、Python API、求解器授权、NumPy 与 Matplotlib，以及单位与预期峰值。持续负担由仿真规模、参数扫描、求解席位和模型复核决定。分析脚本独立能免除仅调整绘图时重跑求解，但毫无数据时仍得拿到可信仿真结果。发现模板缺导出、数组单位不明、输出来自旧运行，或已有后台任务还未结束时，应停止自动追加仿真，返回已验证的原脚本或图形界面并人工对照。尚无测量支持节省多少工时、硬件或许可费。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:142-146](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/README.md#L142-L146)

作者给出 2025 R2 或兼容版本、Python 环境与库。

```text
## 依赖

- **Ansys Lumerical FDTD**（2025 R2 或兼容版本）
- Lumerical 内置 Python 解释器（自动探测，无需用户配置）
- Python packages：`numpy`、`matplotlib`（Lumerical 解释器自带）
```

**依据 2 · 作者声明**：[skills/LumericalFDTD-simulation/SKILL.md:76-104](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-simulation/SKILL.md#L76-L104)

运行耗时规模只是由作者给出的配置例子，异常由操作者核查。

<details>
<summary>查看原文（29行）</summary>

````text
### 超时设置

| 仿真规模 | 超时（DSH `timeoutMs` / Claude Code `timeout`） |
|---------|---------|
| 简单 2D | 300,000ms (5 分钟) |
| 中等 3D | 1,200,000ms (20 分钟) |
| 大型参数扫描 | 6,000,000ms (100 分钟) |

> DeepSeek Harness 的 `pwsh` 超时后命令转入后台 job（返回 job id），不会中断仿真：不要重复运行，改用 `job_output` 等待并收集结果。

## 错误处理循环（最多 5 次重试）

```
重试次数 = 0
while 仿真未成功 and 重试次数 < 5:
    运行 sim.py
    if 报错:
        读取 ../LumericalFDTD/references/common-errors.md
        根据错误类型定位解决方案
        修复脚本
        重试次数 += 1
    else:
        检查 .npz 存在 → 继续
        检查 .fsp 存在 → 继续

if 重试次数 >= 5:
    向用户报告：自动修复已达上限，需人工介入
    列出所有尝试过的修复及对应错误信息
```
````

</details>

**依据 3 · 作者声明**：[skills/LumericalFDTD-analysis/SKILL.md:29-41](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-analysis/SKILL.md#L29-L41)

重新绘图纯数据读取，避免不必要地重新求解。

<details>
<summary>查看原文（13行）</summary>

````text
### 2. 编写分析脚本

按模板生成 `*_analysis.py`（纯数据分析，不调 `lumapi.FDTD`）。

> **每次运行分析脚本必须新建独立的 run 子目录保存图表（`pic/<label>_run_<NN>/`），禁止直接写入 `pic/` 根目录**。下方模板内嵌的 `new_run_dir()` 辅助函数及调用**必须完整保留**，不得删除或改写；`label` 需按本次仿真内容填写（规则见「图表归档约定」）。

```python
import os
import glob
import numpy as np
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
````

</details>

**依据 4 · 作者声明**：[skills/LumericalFDTD-analysis/SKILL.md:89-96](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-analysis/SKILL.md#L89-L96)

独立验收要检查指标和图表单位。

```text
进入**最新 run 子目录**（`NN` 最大者，如 `pic/glass_gaussian_run_02/`），检查其中的 `.png` 图表是否满足验收条件：

| 验收维度 | 检查项 |
|---------|--------|
| **透射率** | 峰值/谷值在预期波长？数值合理（0-1）？ |
| **场分布** | 模式图样是否符合物理预期？ |
| **衍射图案** | Airy 环是否可见？中央亮斑尺寸是否符合 `r₁ = 1.22λL/D`？ |
| **图表质量** | 坐标轴标注、单位、图例是否齐全？分辨率是否足够？ |
```

#### 缺口

- 首次配置时长、授权与资源费用均未测
  **影响**：不能据 README 参数估计实际回报
  **进一步探讨**：记录环境授权、运行时长、重试和复核时间，与已验证脚本比较

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 运行清单是否能减少错认最新结果？

**研究主题**：新假设与验证

#### 完整回答

图表按同名标签扫描最大序号加一，串行运行便于保留历史。图表序号与输入数组、工程参数、求解任务之间没有由提供者强制绑定，多个任务的并发环境还可能分配相同目录。可假设一次独立运行的清单把配置摘要、所用工程和实际输入数组、后端任务状态及图表目录一并绑定，可以降低图表取错和重复求解。设置两个只改变单一材料参数的小样，分别模拟旧数组和正常完成，在相同资源条件下比较目前流程和附清单流程的错认率、重跑次数和人工核对时长。若增加清单后核验未改善或成本大于复核收益，就不推广。

#### 证据与依据

**依据 1 · 作者声明**：[skills/LumericalFDTD/SKILL.md:32-35](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD/SKILL.md#L32-L35)

原流程以最新目录与报告记录连接图表。

```text
### 阶段 C：验收

8. **验证结果** — 进入**最新 run 子目录**（`NN` 最大者）检查其中的 `.png` 图表是否满足验收条件（透射率、模式分布、衍射环等），不满足则调整 `*_sim.py` 参数回到步骤 4
9. **更新 REPORT.md** — 记录仿真参数、结果摘要、图表说明，并注明本次图表的 run 目录路径（如 `pic/glass_gaussian_run_02/`）
```

**依据 2 · 源码核查**：[skills/LumericalFDTD-analysis/SKILL.md:43-56](https://github.com/Lex669/LumericalFDTD-skill/blob/04e49f15be42798bfb7c17ca32ca4b9adb0b67e0/skills/LumericalFDTD-analysis/SKILL.md#L43-L56)

模板通过查目录和 exist_ok 生成序号，未提供跨进程独占。

<details>
<summary>查看原文（14行）</summary>

```text
def new_run_dir(pic_dir, label):
    """本次运行的图表目录 pic/<label>_run_<NN>（NN 自动递增，从 01 起补零）"""
    n = 0
    for d in glob.glob(os.path.join(pic_dir, label + "_run_*")):
        suffix = os.path.basename(d)[len(label) + 5:]  # 去掉 "<label>_run_" 前缀
        if suffix.isdigit():
            n = max(n, int(suffix))
    run_dir = os.path.join(pic_dir, f"{label}_run_{n + 1:02d}")
    os.makedirs(run_dir, exist_ok=True)
    return run_dir

# label = 本次仿真内容的 1-3 个区分关键词（snake_case，如 glass_gaussian / si_planewave_1550nm）
pic_dir = os.path.join(project_dir, "pic")
run_dir = new_run_dir(pic_dir, "glass_gaussian")
```

</details>

#### 缺口

- 清单机制还未实现，没有运行实验
  **影响**：只作为假设，不能给现有贡献分
  **进一步探讨**：分别验证串行和并行两任务的产物账目，再决定是否引入

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
