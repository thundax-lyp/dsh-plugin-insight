# LintLang for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2f5be77](https://github.com/hermes-labs-ai/lintlang/tree/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 157](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=157&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hermes-labs-ai/lintlang)
<!-- END META -->

> **功能**：在 DSH 注册 lintlang 技能，指导用户用本地扫描器检查智能体指令、技能文件和工具定义。

> **亮点**：把运行器版本选择和检查步骤带进 DSH，便于复查同一项名称诊断。规则实现来自独立扫描器。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：注册成功不代表扫描器已安装。两个文件各自通过，也没有回答它们是否存在相互矛盾的要求。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 安装后得到的是扫描器，还是宿主中的检查说明？](#detail-section-11)
  - [Q02 · 目录名和技能名称不一致的提示来自哪里？](#detail-section-12)
  - [Q03 · 同一任务的两个指令文件分别通过，是否表示要求一致？](#detail-section-13)
  - [Q04 · 何时值得在 DSH 中保留这个入口？](#detail-section-14)
  - [Q05 · 附上实际覆盖清单能减少对通过结果的误读吗？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多份指令的开发者可以在 DSH 内查看检查步骤，按指定文件核对技能名称和直接冲突。

直接调用相同版本的命令行也能得到同一套规则；人工评阅仍要判断业务条件和语义。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能注册 | 提供检查步骤 | 需宿主技能服务 |
| 扫描指引 | 解释单文件及跨文件模式 | 需另备扫描器并人工复核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 声明兼容的 DSH 与 skills 服务 | 注册需要 | 加载随包正文 | 无技能入口 |
| Python 3.10+ 与指定扫描器 | 实际检查需要 | 执行静态规则 | 只能阅读说明 |
| 可控的工具权限和输出路径 | 处理私有资料需要 | 保护原文 | 停止处理敏感材料 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者确认子包和版本 | 避免装成根包 |
| 加载 | 宿主注册技能 | 核对名称及正文 |
| 检查 | 用户指定样本及比较范围 | 检查是否有输入错误 |
| 验收 | 复核报告并对照原文 | 不确定时人工判断 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 获取扫描器的流量与空间未知 | 核对版本和权限 | 安装时间未测 |
| 持续使用 | 本地计算与宿主对话成本未知 | 核实规则、误报和覆盖 | 投入随文件数量变化 |
| 失败恢复 | 重新获取工具成本未知 | 复查路径或转人工 | 排障耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主入口 | 注册随包说明 | 目标环境是否成功加载 |
| 规则检查 | 同仓代码能构造名称诊断 | 实装版本结果及漏报率 |

> **思考**：注册成功不代表扫描器已安装。两个文件各自通过，也没有回答它们是否存在相互矛盾的要求。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把运行器版本选择和检查步骤带进 DSH，便于复查同一项名称诊断。规则实现来自独立扫描器。[Q01](#research-q01) [Q02](#research-q02)

静态正文和检测器分开发行，宿主侧结构简单，版本是否匹配由实际执行者检查。名称规则还依赖文件路径语义。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

注册成功不代表扫描器已安装。两个文件各自通过，也没有回答它们是否存在相互矛盾的要求。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用无敏感信息的样例核对版本和诊断。若已有等效命令行流程或不能控制输出记录，沿用原流程并保留人工语义评审。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实注册路径及同仓规则源码，未运行发布包或测量误报。

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/README.md、package.json、integrations/deepseek-harness/package.json、integrations/deepseek-harness/cordis.patch.yml、integrations/deepseek-harness/index.js、integrations/deepseek-harness/skills/lintlang/SKILL.md、pyproject.toml、src/lintlang/cli.py、src/lintlang/scanner.py、src/lintlang/patterns.py、src/lintlang/parsers.py、src/lintlang/detectors/h1.py、src/lintlang/orchestration.py 及固定范围 inventory；组件：integrations/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查 DSH 子包与同仓 Python 的名称和跨文件冲突路径，未验证实际安装制品或运行行为。
- 下一步：按实际输入路径、规则编号和错误状态比较修改前后结果，区分未检查与未命中。

**分析版本**

- **仓库**：[hermes-labs-ai/lintlang](https://github.com/hermes-labs-ai/lintlang)
- **版本号**：0.1.2（[固定提交 2f5be77](https://github.com/hermes-labs-ai/lintlang/tree/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把实际读取路径和跨文件开关放到结果前面，检验能否减少把未检查误认为通过的情况。[Q05](#research-q05)

按实际输入路径、规则编号和错误状态比较修改前后结果，区分未检查与未命中。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 24 | 21 | 0 | — |
| .md | source | 2 | 292 | — | — | 2346 |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/hermes-labs-ai/lintlang/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/hermes-labs-ai/lintlang/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/hermes-labs-ai/lintlang/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：安装 LintLang 子包后能否直接得到可信的指令检查结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装后得到的是扫描器，还是宿主中的检查说明？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

经常维护多份智能体指令的开发者，需要在提交前找出可重复核对的格式错误，并能在改动后复查。手工评审可以判断真实意图，却容易漏掉目录与字段的不一致。应选择 integrations/deepseek-harness 子包，仓库根清单属于 Pi。子包补丁加载 JavaScript 入口，要求宿主有 skills 服务。入口按相对位置读取 Markdown，检查开头和结束分隔符，截取正文后用固定名称、描述及资源目录注册。缺少要求的分隔符会抛错，文件使用不同换行形式也需验证兼容性。

注册调用没有启动 Python，也没有挂入每次编辑的自动检查。可见的技能只说明 DSH 能接收这份操作说明，真正出具报告还需另行准备扫描器并允许工具执行。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/deepseek-harness/README.md:3-11](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/README.md#L3-L11)

作者区分安装、调用及子目录

```text
Use the `lintlang` skill to audit a named `SKILL.md`, agent instruction file, or tool definition. LintLang reports rule IDs and repair guidance through a deterministic local scan. The bundle registers the skill at startup. Scanning runs on request through the normal DSH tool permissions.

Install the scanner version specified in the [bundled LintLang skill](skills/lintlang/SKILL.md) on the host's `PATH`, or make `uvx` available to fetch that release. The scanner works offline once installed.

## Install

Check your version with `dsh --version`. Bundle `0.1.2` supports DeepSeek Harness `0.2.2-rc.5`, `0.3.0-rc.2` and `0.3.0-rc.3`. If DSH rejects an older bundle on one of these versions, install the updated bundle below. Keep the host version check enabled.

Use the full quoted URL, including the subdirectory. The repository root contains the Pi package. For a reproducible installation, replace `main` with the complete commit SHA shown in the marketplace or source history.
```

**依据 2 · 源码核查**：[package.json:1-4](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/package.json#L1-L4)

根包针对 Pi

```text
{
  "name": "@hermes-labs/lintlang-pi",
  "version": "0.10.0",
  "description": "Lint agent instructions, SKILL.md, AGENTS.md, system prompts and tool descriptions in Pi. LintLang flags ambiguous tools and missing constraints locally without model calls.",
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/package.json:10-18](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/package.json#L10-L18)

DSH 子包路径、清单和引擎版本

```text
  "repository": {
    "type": "git",
    "url": "https://github.com/hermes-labs-ai/lintlang.git",
    "directory": "integrations/deepseek-harness"
  },
  "homepage": "https://github.com/hermes-labs-ai/lintlang/tree/main/integrations/deepseek-harness",
  "files": ["cordis.patch.yml", "index.js", "skills"],
  "engines": {"dsh": "0.2.2-rc.5 || 0.3.0-rc.2 || 0.3.0-rc.3"},
  "dsh": {"bundle": {"patch": "./cordis.patch.yml"}}
```

**依据 4 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:1-3](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/cordis.patch.yml#L1-L3)

补丁加载入口

```text
- insert:
    - id: hermes-lintlang-skill
      name: '@hermes-labs-ai/dsh-lintlang'
```

**依据 5 · 源码核查**：[integrations/deepseek-harness/index.js:5-24](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/index.js#L5-L24)

读取正文并注册 Skill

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

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目录名和技能名称不一致的提示来自哪里？

**研究主题**：功能与机制、工程质量与复用、贡献与相对优势

#### 完整回答

随包说明要求先确认指定版本的扫描器，否则尝试由 uvx 获取同版工具；两者不可用就停下。项目 Python 元数据也标为 0.10.0，但没有校验实际分发字节。以下只说明同仓源码的机制。命令行把指定文件交给扫描函数，读取并解析后按选定规则运行。文件名恰为 SKILL.md 时，解析器记录其路径的父目录名。H1 检查在有名称、目录名且并非特殊代理配置时，先判断名称格式，再检查名称与目录是否相同。两种原因均可产生 H1.9，所以应读具体说明后再决定改字段还是目录。

与仅凭模型自由评阅相比，这个条件可以明确复查。不过算法属于外部扫描器，子包贡献是把版本、输入与解读步骤放入当前工作流。已有固定命令行检查的团队不会因安装插件多得到一套规则。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:37-49](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/skills/lintlang/SKILL.md#L37-L49)

随包运行器选择约定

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

**依据 2 · 源码核查**：[pyproject.toml:5-12](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/pyproject.toml#L5-L12)

同仓 Python 版本与要求

```text
[project]
name = "lintlang"
version = "0.10.0"
description = "Static linter for AI agent configs, tool descriptions, and system prompts with zero-LLM CI gating"
readme = "README.md"
license = {text = "Apache-2.0"}
license-files = ["LICENSE"]
requires-python = ">=3.10"
```

**依据 3 · 源码核查**：[src/lintlang/cli.py:707-717](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/cli.py#L707-L717)

指定文件进入扫描并按严重度过滤

<details>
<summary>查看原文（11行）</summary>

```text
        try:
            result = scan_file(
                path, patterns=args.patterns, explicit=not args.allow_uninspected,
                selection_path=selection_paths.get(path),
            )
            result.structural_findings = [
                f for f in result.structural_findings if severity_order.get(f.severity.value, 4) <= min_sev
            ]
            record_scan(str(path), result)
        except Exception as e:
            results[str(path)] = input_error_result(path, f"Failed to parse: {e}")
```

</details>

**依据 4 · 源码核查**：[src/lintlang/scanner.py:680-700](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/scanner.py#L680-L700)

路径错误及解析分支

<details>
<summary>查看原文（21行）</summary>

```text
    path = Path(path)
    if not path.exists():
        return input_error_result(path, "File not found")
    if not path.is_file():
        return input_error_result(path, f"File scan requires a file: {path}")

    try:
        if path.suffix.lower() == ".py":
            return _enforce_explicit(scan_python_file(path, patterns=patterns), explicit)
        if selection_path is None and path.name.endswith(".md"):
            layout = Path(os.path.abspath(path))
            if is_claude_rule_path(layout) or is_copilot_agent_path(layout):
                selection_path = layout
        text = read_file_text(path)
        config = parse_source(text, path, selection_path=selection_path)
        result = scan_config(config, patterns=patterns)
        return _enforce_explicit(result, explicit)
    except UnicodeDecodeError as error:
        return input_error_result(path, str(error))
    except Exception as error:
        return input_error_result(path, f"Failed to parse: {error}")
```

</details>

**依据 5 · 源码核查**：[src/lintlang/scanner.py:582-592](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/scanner.py#L582-L592)

分派结构规则

<details>
<summary>查看原文（11行）</summary>

```text
    # Structural detectors (H1-H7) as supplementary findings
    pattern_ids = patterns or list(PATTERNS.keys())
    if config.kind == "dify":
        structural = _dify_prompt_findings(config, pattern_ids)
    else:
        structural = []
        for pid in pattern_ids:
            if pid not in PATTERNS:
                continue
            detector = PATTERNS[pid]["detect"]
            structural.extend(detector(config))
```

</details>

**依据 6 · 源码核查**：[src/lintlang/patterns.py:3241-3244](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/patterns.py#L3241-L3244)

H1 注册

```text
PATTERNS = {
    "H1": {"name": "Tool Description Ambiguity", "detect": detect_h1},
    "H2": {"name": "Missing Constraint Scaffolding", "detect": detect_h2},
    "H3": {"name": "Schema-Intent Mismatch", "detect": detect_h3},
```

**依据 7 · 源码核查**：[src/lintlang/parsers.py:712-720](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/parsers.py#L712-L720)

名称与目录元数据

```text
        description=description if isinstance(description, str) else "",
        has_name="name" in meta,
        has_description="description" in meta,
        name_line=line_of("name"),
        description_line=line_of("description"),
        # A bare SKILL.md still has a parent. Resolve its lexical directory
        # without following symlinks or opening a virtual stdin path.
        dir_name=Path(os.path.abspath(path)).parent.name if path.name == "SKILL.md" else "",
    )
```

**依据 8 · 源码核查**：[src/lintlang/detectors/h1.py:619-629](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/detectors/h1.py#L619-L629)

格式先行

<details>
<summary>查看原文（11行）</summary>

```text
    if skill.has_name and skill.dir_name and not config.copilot_agent:
        name = skill.name
        if not name or len(name) > _SKILL_NAME_LIMIT or not _SKILL_NAME.match(name):
            add(
                "H1.9", Severity.MEDIUM, "name", skill.name_line,
                f"Skill name '{name}' is not a valid Agent Skills name (1-{_SKILL_NAME_LIMIT} characters: "
                "lowercase letters, digits and single hyphens).",
                "Rename it, for example 'pdf-form-filler'.",
                evidence=name,
            )
        elif name != skill.dir_name:
```

</details>

**依据 9 · 源码核查**：[src/lintlang/detectors/h1.py:638-646](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/detectors/h1.py#L638-L646)

目录不匹配提示

```text
            add(
                "H1.9", Severity.MEDIUM, "name", skill.name_line,
                f"Skill name '{name}' does not match its directory '{skill.dir_name}'. The Agent Skills "
                "specification and VS Code require them to match, and `gh skill publish` rejects the "
                "mismatch. Claude Code supports a differing name, so the mismatch can be intentional "
                "in a Claude Code-only skill.",
                f"Set 'name: {skill.dir_name}' or rename the directory.",
                evidence=name,
            )
```

**依据 10 · 源码核查**：[src/lintlang/detectors/h1.py:650-652](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/detectors/h1.py#L650-L652)

入口检查技能元数据

```text
def detect_h1(config: AgentConfig) -> list[Finding]:
    """Detect tool description ambiguity."""
    findings: list[Finding] = _detect_skill_metadata(config)
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 同一任务的两个指令文件分别通过，是否表示要求一致？

**研究主题**：缺陷与关键质疑、工程质量与复用、功能与机制

#### 完整回答

单文件路径不会自动把多份文件中的指令拿来比较。跨文件冲突需要显式启用，并把共同约束同一任务的文档纳入比较范围。CLI 把该选项传给跨文件检查器。实现按动作分组，在不同来源间配对肯定与否定表达，形成包含另一文件位置的 O1 提示。用同一个动作表达的直接相反要求适合这样检查，重述、翻译或依赖业务条件的冲突仍需人工判断。

此外，不存在的文件和解析异常会产生输入错误。部分文件没有成功读取时，即使其他文件没有诊断，也不能推断所有目标已检查。先把预期路径与实际回执逐项比对，再阅读规则结果。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:107-108](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/skills/lintlang/SKILL.md#L107-L108)

说明要求比对路径

```text
Compare the returned `file` paths with the expected list. Report missing
or unexpected paths and any discovery warnings from stderr.
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:128-147](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/skills/lintlang/SKILL.md#L128-L147)

作者说明跨文件范围和局限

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

**依据 3 · 源码核查**：[src/lintlang/cli.py:228-234](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/cli.py#L228-L234)

跨文件检查选项

```text
    scan_parser.add_argument(
        "--orchestration",
        action="store_true",
        help=(
            "Opt in to cross-file checks for exact opposite directives in scanned "
            "instruction documents, including Markdown soft wraps. Does not infer semantic equivalence"
        ),
```

**依据 4 · 源码核查**：[src/lintlang/cli.py:808-817](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/cli.py#L808-L817)

传递开关并记录错误

<details>
<summary>查看原文（10行）</summary>

```text
        orchestration_findings, orchestration_errors = detect_cross_file_conflicts(
            group, baseline_root=baseline_root, conflicts=args.orchestration,
            repetitions=args.repeated_directives, priorities=args.priority_claims,
            required=args.require_directive,
        )
        for key, message in orchestration_errors:
            results[key].input_error = message
        for key, finding in orchestration_findings:
            if severity_order[finding.severity.value] <= min_sev:
                results[key].structural_findings.append(finding)
```

</details>

**依据 5 · 源码核查**：[src/lintlang/orchestration.py:841-841](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/orchestration.py#L841-L841)

按选项进入冲突逻辑

```text
    findings = _conflicts(directives, results, document_paths) if conflicts else []
```

**依据 6 · 源码核查**：[src/lintlang/orchestration.py:1041-1067](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/orchestration.py#L1041-L1067)

按动作和方向配对不同文件

<details>
<summary>查看原文（27行）</summary>

```text
        seen_directives.add(identity)
        grouped.setdefault(directive.action, {True: [], False: []})[directive.positive].append(directive)

    findings: list[tuple[str, Finding]] = []
    for action in sorted(grouped):
        positive = grouped[action][True]
        negative = grouped[action][False]
        primary_negative = [d for d in negative if not d.alternative]
        for affirmative in positive:
            for prohibition in primary_negative if affirmative.alternative else negative:
                if affirmative.source_path == prohibition.source_path:
                    continue
                # Mixed absolute and relative arguments or symlinks must not
                # swap the primary artifact and change the GitLab fingerprint.
                first, second = sorted(
                    (affirmative, prohibition),
                    key=lambda item: canonical[item.source_key],
                )
                findings.append(
                    (
                        first.source_key,
                        _Conflict(
                            peer=(Path(results[second.source_key].file).as_posix(), second.line),
                            pattern_id="O1",
                            pattern_name="Cross-file Instruction Conflict",
                            severity=Severity.MEDIUM,
                            location=(
```

</details>

**依据 7 · 源码核查**：[src/lintlang/scanner.py:680-685](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/scanner.py#L680-L685)

输入异常不是干净结果

```text
    path = Path(path)
    if not path.exists():
        return input_error_result(path, "File not found")
    if not path.is_file():
        return input_error_result(path, f"File scan requires a file: {path}")

```

#### 缺口

- 中文改写或条件冲突的覆盖率未测
  **影响**：不能用无提示代替语义评审
  **进一步探讨**：用人工标注的直接冲突和改写样本分组核对漏报

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得在 DSH 中保留这个入口？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

已经在 DSH 编写技能、需要反复查找命令参数的维护者，可以先拿非敏感样本比较修订前后的同一规则。项目声明三个候选宿主版本，其他版本需另核实。首次要准备 Python 3.10 以上环境及固定扫描器，缺包时获取过程可能联网。离线扫描是作者对就绪工具的说明，不能外推到下载、DSH 对话或终端日志。结果可能引用原文，私有资料只适合已核准的输入输出路径。

日常成本在复核误报、检查覆盖与维护版本。扫描器不可用或无法控制日志时，停止处理私有文件，退回人工评阅。已有命令行流程可以继续使用，移除 DSH 子包也要单独清点外部 Python 环境。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/package.json:16-18](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/package.json#L16-L18)

声明兼容范围

```text
  "files": ["cordis.patch.yml", "index.js", "skills"],
  "engines": {"dsh": "0.2.2-rc.5 || 0.3.0-rc.2 || 0.3.0-rc.3"},
  "dsh": {"bundle": {"patch": "./cordis.patch.yml"}}
```

**依据 2 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:6-6](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/skills/lintlang/SKILL.md#L6-L6)

Python 和扫描器要求

```text
compatibility: Requires Python 3.10+ and lintlang 0.10.0 on PATH or uvx to fetch that release. Scans run fully offline once the release is present.
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:25-29](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/skills/lintlang/SKILL.md#L25-L29)

作者对离线运行的描述

```text
LintLang is a static linter for the natural-language instructions that control
AI agents: SKILL.md files, CLAUDE.md, AGENTS.md, GEMINI.md, tool descriptions,
system prompts, and agent configs (YAML, JSON, Markdown, text, Python). It is
zero-LLM — deterministic parsing and structural checks only. No model call, no
telemetry, no network access during a scan.
```

**依据 4 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:42-54](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/skills/lintlang/SKILL.md#L42-L54)

获取工具和输出隐私边界

<details>
<summary>查看原文（13行）</summary>

```text
2. If the PATH check fails, verify the pinned fallback with
   `uvx --from lintlang==0.10.0 lintlang --version`.
   If the command succeeds and prints `lintlang 0.10.0`, use the examples
   as written. The fetch uses uv's cache and leaves PATH as it was. The
   scanner itself makes no network calls.
3. If neither runner works, stop, summarize any setup error from stderr, and
   offer `python -m pip install lintlang==0.10.0` (Python 3.10+). Do not install
   anything persistently on the user's machine yourself.

## Scan

For any scan of private material, use an approved route that keeps stdin,
stdout, and stderr private and unlogged. Findings can quote source text.
```

</details>

**依据 5 · 作者声明**：[integrations/deepseek-harness/README.md:28-32](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/README.md#L28-L32)

作者举例与移除流程

```text
## Try an audit

Create `ticket-lookup/SKILL.md` in a scratch project with `name: different-name` in its frontmatter and a description such as “Look up an existing ticket by its ID when asked for its current status.” Ask DSH to use `lintlang` and audit that file. Look for `H1.9`, correct the name to `ticket-lookup`, and audit again to confirm the finding clears.

To remove the bundle, run `dsh plugin --profile web remove @hermes-labs-ai/dsh-lintlang` and restart DSH.
```

#### 缺口

- 固定发布包、宿主权限和端到端耗时未验证
  **影响**：不能承诺开箱即用或节时
  **进一步探讨**：使用相同非敏感样例比较 DSH 与直接命令行的准备时间、诊断一致性和复查成本

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 附上实际覆盖清单能减少对通过结果的误读吗？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

说明要求人工核对文件清单，而扫描器还区分输入错误及跨文件模式。可以试验在报告顶部列出实际读取的目标、扫描器版本和跨文件开关，把未覆盖文件与规则提示分开。与只展示通过或失败相比，使用者可能更容易发现漏检，但单文件任务也可能因此变慢。用缺文件、未启用跨文件模式和完整输入三组样例，比较参与者正确识别覆盖缺口的比例及所需时间。若误判不减或单文件复查负担明显增加，就不支持默认展开。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/deepseek-harness/skills/lintlang/SKILL.md:120-124](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/integrations/deepseek-harness/skills/lintlang/SKILL.md#L120-L124)

输出中有输入错误和规则结果

```text
The JSON array normally contains one object per file with `file`, `verdict`,
`input_error`, and `structural_findings`. A scan-level `ERROR` can cover
multiple paths, for example when every input was skipped. Report that as a
coverage failure for the affected inputs. Each finding carries `code` like
`H1.1`, `severity`, `location`, `description`, and a fix `suggestion`.
```

**依据 2 · 源码核查**：[src/lintlang/cli.py:808-815](https://github.com/hermes-labs-ai/lintlang/blob/2f5be77c27dbaf64fe2bbb18cf30d9f25c4b49a7/src/lintlang/cli.py#L808-L815)

独立的比较参数和错误记录

```text
        orchestration_findings, orchestration_errors = detect_cross_file_conflicts(
            group, baseline_root=baseline_root, conflicts=args.orchestration,
            repetitions=args.repeated_directives, priorities=args.priority_claims,
            required=args.require_directive,
        )
        for key, message in orchestration_errors:
            results[key].input_error = message
        for key, finding in orchestration_findings:
```

#### 缺口

- 覆盖提示对读者理解的影响未测
  **影响**：未计入现有能力
  **进一步探讨**：比较三组输入下的判断正确率和操作时间

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
