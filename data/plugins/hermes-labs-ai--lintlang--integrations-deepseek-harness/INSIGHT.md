# LintLang for DeepSeek Harness

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f07ecef](https://github.com/hermes-labs-ai/lintlang/tree/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 157](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=157&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hermes-labs-ai/lintlang)
<!-- END META -->

> **功能**：向 DSH 注册 LintLang 技能，按需引导审查代理指令、技能文件和工具定义。

> **亮点**：集中版本、范围和解释约定，降低重复查阅成本。[Q01](#research-q01)

> **主要限制**：联合审查需要显式选择，规则也可能漏掉改写后的冲突。[Q02](#research-q02)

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
  - [Q01 · 安装后会自动审查新写的指令吗？](#detail-section-11)
  - [Q02 · 离线扫描需要哪些前提，如何避免把漏扫当成通过？](#detail-section-12)
  - [Q03 · 怎样试用才不会把规则通过当作语义正确？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者可在变更代理指令前要求定向审查。[Q01](#research-q01)

直接调用同一工具可以获得相同规则。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能登记 | 将检查步骤放入宿主 | 需 skills 服务 |
| 范围核对 | 引导核查错误和遗漏 | 依赖执行者遵守 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容宿主 | 必需 | 注册技能 | 无法发现 |
| 固定扫描器 | 执行需要 | 产生规则结果 | 缺失需停下 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者选子包并核对版本 | 技能可发现 |
| 试查 | 指定练习文件 | 核对路径和规则 |
| 退出 | 移除插件后重启 | 恢复手查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 下载量未知 | 核对运行器 | 可能需联网 |
| 持续 | 本地计算未测 | 处理误报 | 需人工解释 |
| 恢复 | 缓存占用未知 | 重新核对覆盖 | 错误需单列 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 审查流程 | 提供指定步骤 | 执行一致性 |
| 冲突提示 | 明确直接反义限制 | 改写召回率 |

> **思考**：联合审查需要显式选择，规则也可能漏掉改写后的冲突。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：集中版本、范围和解释约定，降低重复查阅成本。[Q01](#research-q01)

入口短且清晰，依赖严格前言分隔和外部运行器，安装时不验证后者。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

联合审查需要显式选择，规则也可能漏掉改写后的冲突。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在公开练习文件上试用。缺文件或工具版本不符就停下，回到人工核对。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查子包入口与随包技能，未执行外部扫描器。 加入换词反例或可降低误读，若仍宣称全部一致则放弃。[Q03](#research-q03)

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/package.json、integrations/deepseek-harness/cordis.patch.yml、integrations/deepseek-harness/index.js、integrations/deepseek-harness/skills/lintlang/SKILL.md、integrations/deepseek-harness/README.md 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查子包入口与随包技能，未执行外部扫描器。
- 下一步：从可定位的命名错误开始，检查修复前后差异。

**分析版本**

- **仓库**：[hermes-labs-ai/lintlang](https://github.com/hermes-labs-ai/lintlang)
- **版本号**：0.1.3（[固定提交 f07ecef](https://github.com/hermes-labs-ai/lintlang/tree/f07ecefc6afcfdbe91269b21c550785bef7d5105)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

加入换词反例或可降低误读，若仍宣称全部一致则放弃。[Q03](#research-q03)

从可定位的命名错误开始，检查修复前后差异。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 24 | 21 | 0 | — |
| .md | source | 2 | 292 | — | — | 2350 |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/hermes-labs-ai/lintlang/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=12&color=737b86&logo=github)](https://github.com/hermes-labs-ai/lintlang/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/hermes-labs-ai/lintlang/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 内的 LintLang 能否让指定指令审查可复核？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装后会自动审查新写的指令吗？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

不会。维护多个代理指令文件的人可在提交前指定文件，要求反馈规则号、位置和建议。宿主从补丁载入子包，入口同步读取随包 Markdown，检查前言分隔符并把正文和资源根登记给 skills。扫描由后续请求按指令启动。相较每次手查命令，插件集中保存版本选择、范围确认和报告流程；已有固定扫描脚本的团队并未因此获得新规则。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:3-18](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/package.json#L3-L18)

入口、兼容声明及文件范围

<details>
<summary>查看原文（16行）</summary>

```text
  "version": "0.1.3",
  "description": "Audit DeepSeek Harness skills, agent instructions, and tool definitions with the offline LintLang scanner.",
  "type": "module",
  "main": "./index.js",
  "license": "Apache-2.0",
  "author": "Hermes Labs",
  "keywords": ["dsh-plugin", "deepseek-harness", "agent-skills", "linting"],
  "repository": {
    "type": "git",
    "url": "https://github.com/hermes-labs-ai/lintlang.git",
    "directory": "integrations/deepseek-harness"
  },
  "homepage": "https://github.com/hermes-labs-ai/lintlang/tree/main/integrations/deepseek-harness",
  "files": ["cordis.patch.yml", "index.js", "skills"],
  "engines": {"dsh": "0.2.2-rc.5 || 0.3.0-rc.2 || 0.3.0-rc.3 || 0.3.0-rc.4"},
  "dsh": {"bundle": {"patch": "./cordis.patch.yml"}}
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:1-3](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/cordis.patch.yml#L1-L3)

子包挂载

```text
- insert:
    - id: hermes-lintlang-skill
      name: '@hermes-labs-ai/dsh-lintlang'
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/index.js:5-24](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/index.js#L5-L24)

入口只注册技能

<details>
<summary>查看原文（20行）</summary>

```text
export const name = 'hermes-lintlang-skill'
export const inject = ['skills']

export function apply(ctx) {
  const path = fileURLToPath(new URL('./skills/lintlang/SKILL.md', import.meta.url))
  const markdown = readFileSync(path, 'utf8')
  const end = markdown.indexOf('\n---\n', 4)
  if (!markdown.startsWith('---\n') || end === -1) {
    throw new Error('The bundled LintLang skill is missing its frontmatter')
  }

  ctx.skills.register({
    name: 'lintlang',
    description: 'Audit a named agent instruction, skill, or tool definition for ambiguous instructions, missing boundaries, and schema mismatches before runtime.',
    content: markdown.slice(end + '\n---\n'.length).trim(),
    path,
    source: 'bundled',
    resourceBase: { kind: 'directory', path: dirname(path) },
  })
}
```

</details>

**依据 4 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:53-65](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/skills/lintlang/SKILL.md#L53-L65)

指定文件和结构化输出要求

<details>
<summary>查看原文（13行）</summary>

````text
For any scan of private material, use an approved route that keeps stdin,
stdout, and stderr private and unlogged. Findings can quote source text.

Audit the file or files the user named. If no file was named, ask which one —
do not guess, and do not silently sweep a whole repository. Verify each named
path resolves to an authorized regular file before scanning. The CLI can
recurse into directory arguments. Pass each file as a literal argument and
use shell-safe escaping if your tool requires a shell command.

Scan the named files once with JSON output:

```bash
uvx --from lintlang==0.10.0 lintlang scan --format json -- 'path/to/AGENTS.md'
````

</details>

#### 缺口

- 未验证宿主是否逐步遵守指令。
  **影响**：登记成功不保证扫描。
  **进一步探讨**：用无敏感内容的指定文件比对实际处理列表。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 离线扫描需要哪些前提，如何避免把漏扫当成通过？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

前言依赖精确换行分隔，缺失会在注册前报错。正文要求先检查本机版本，再尝试固定版本的临时运行器，两个都失败便停下；首次获取可能需要网络。结果要比对预期路径并阅读错误字段。默认逐文件检查不会自动比较冲突，联合检查也仅覆盖特定形式的直接反义表达，改写可能漏过。规则来自外部工具，这些步骤由文字约定，插件没有代码强制检查。维护者还需控制包含原文的日志范围并承担误报复核。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/index.js:9-19](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/index.js#L9-L19)

前言解析与正文登记

<details>
<summary>查看原文（11行）</summary>

```text
  const path = fileURLToPath(new URL('./skills/lintlang/SKILL.md', import.meta.url))
  const markdown = readFileSync(path, 'utf8')
  const end = markdown.indexOf('\n---\n', 4)
  if (!markdown.startsWith('---\n') || end === -1) {
    throw new Error('The bundled LintLang skill is missing its frontmatter')
  }

  ctx.skills.register({
    name: 'lintlang',
    description: 'Audit a named agent instruction, skill, or tool definition for ambiguous instructions, missing boundaries, and schema mismatches before runtime.',
    content: markdown.slice(end + '\n---\n'.length).trim(),
```

</details>

**依据 2 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:37-49](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/skills/lintlang/SKILL.md#L37-L49)

版本要求及停止规则

<details>
<summary>查看原文（13行）</summary>

```text
## Resolve a runner, in this order

1. Run `lintlang --version`. Use the PATH runner only if the command succeeds
   and prints exactly `lintlang 0.10.0`. In every example below, replace
   `uvx --from lintlang==0.10.0 lintlang` with `lintlang`, keeping all arguments.
2. If the PATH check fails, verify the pinned fallback with
   `uvx --from lintlang==0.10.0 lintlang --version`.
   If the command succeeds and prints `lintlang 0.10.0`, use the examples
   as written. The fetch uses uv's cache and leaves PATH as it was. The
   scanner itself makes no network calls.
3. If neither runner works, stop, summarize any setup error from stderr, and
   offer `python -m pip install lintlang==0.10.0` (Python 3.10+). Do not install
   anything persistently on the user's machine yourself.
```

</details>

**依据 3 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:107-124](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/skills/lintlang/SKILL.md#L107-L124)

覆盖与报错核验

<details>
<summary>查看原文（18行）</summary>

````text
Compare the returned `file` paths with the expected list. Report missing
or unexpected paths and any discovery warnings from stderr.

For prompt text with no file, pipe it in instead of writing it to disk:

```bash
printf '%s\n' 'You are a support agent.' |
  uvx --from lintlang==0.10.0 lintlang scan --format json --stdin-filename prompt.md -
```

Keep private prompt text out of command arguments, shell history, and
persistent files.

The JSON array normally contains one object per file with `file`, `verdict`,
`input_error`, and `structural_findings`. A scan-level `ERROR` can cover
multiple paths, for example when every input was skipped. Report that as a
coverage failure for the affected inputs. Each finding carries `code` like
`H1.1`, `severity`, `location`, `description`, and a fix `suggestion`.
````

</details>

**依据 4 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:128-147](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/skills/lintlang/SKILL.md#L128-L147)

跨文件模式及措辞限制

<details>
<summary>查看原文（20行）</summary>

````text
The default scan reads each file on its own, so two files that contradict each
other can both return `PASS`. When the user asks whether instruction files
conflict or disagree, add `--orchestration`. Include all files that govern the
same task in one run, by name or through `--discover`. Run independent pairs
or control examples separately so a rule in one group cannot conflict with a
rule in another:

```bash
uvx --from lintlang==0.10.0 lintlang scan --format json --orchestration -- 'path/to/AGENTS.md' 'path/to/CLAUDE.md'
```

A conflict is reported as `O1` (`MEDIUM`). It is listed under only one of the
files, and its `location` names both lines.

`O1` is narrow. It compares instruction lines in Markdown and text files: a line
starting with `always`, `must`, `should`, `shall` or `do` against one starting
with `never`, `do not`, `don't`, `must not`, `should not` or `shall not`, where
the rest of the line states the same action in the same words. It does not
detect paraphrases, and it cannot read standard input. Report a run without `O1`
as "no direct opposite found", not as proof that the files agree. Before calling
````

</details>

#### 缺口

- 没有核实外部扫描器运行、缓存和网络行为。
  **影响**：不能承诺首次使用离线或检查完整。
  **进一步探讨**：记录离线环境的工具版本、路径清单及每文件结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样试用才不会把规则通过当作语义正确？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

可用公开练习文件试用，核对目录名和前言名字不一致时是否能定位，改后再查。同时加入一对直接矛盾和一对换词矛盾，比较手动调用与技能引导是否少漏联合检查、覆盖缺口是否明确。若仍把改写漏报当作一致，或每次返工时间不降，就退回手工审阅。真正的语义判断仍由维护者负责。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/README.md:28-32](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/README.md#L28-L32)

作者示例与移除方式

```text
## Try an audit

Create `ticket-lookup/SKILL.md` in a scratch project with `name: different-name` in its frontmatter and a description such as “Look up an existing ticket by its ID when asked for its current status.” Ask DSH to use `lintlang` and audit that file. Look for `H1.9`, correct the name to `ticket-lookup`, and audit again to confirm the finding clears.

To remove the bundle, run `dsh plugin --profile web remove @hermes-labs-ai/dsh-lintlang` and restart DSH.
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:139-147](https://github.com/hermes-labs-ai/lintlang/blob/f07ecefc6afcfdbe91269b21c550785bef7d5105/integrations/deepseek-harness/skills/lintlang/SKILL.md#L139-L147)

规则边界

```text
A conflict is reported as `O1` (`MEDIUM`). It is listed under only one of the
files, and its `location` names both lines.

`O1` is narrow. It compares instruction lines in Markdown and text files: a line
starting with `always`, `must`, `should`, `shall` or `do` against one starting
with `never`, `do not`, `don't`, `must not`, `should not` or `shall not`, where
the rest of the line states the same action in the same words. It does not
detect paraphrases, and it cannot read standard input. Report a run without `O1`
as "no direct opposite found", not as proof that the files agree. Before calling
```

#### 缺口

- 未测维护者的误判率。
  **影响**：正式流程收益待证。
  **进一步探讨**：统计每份正确复核报告的耗时与漏项。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
