# STM32 固件技能 embed

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0dec14a](https://github.com/wdcjx/Embedded-programming/tree/0dec14a5f0690b0bb582a9376e09b0aee37271c8)

<!-- BEGIN META -->
[![GitHub ★ 93](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=93&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wdcjx/Embedded-programming)
<!-- END META -->

> **功能**：将 STM32 固件生成技能、引脚和接线表要求以及静态检查脚本带入 DSH。

> **亮点**：[Q01](#research-q01) 将指令和脚本一并注册到可定位的资源目录。[Q02](#research-q02) 交付要求将警告单列，方便逐项复核。

> **主要限制**：[Q02](#research-q02) 即使部分文件读取失败，只要还有可查文件并且没有违规，JSON 结果也可能通过。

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
  - [Q01 · 插件相对直接复制技能增加什么？](#detail-section-11)
  - [Q02 · 静态通过是否覆盖全部工程文件？](#detail-section-12)
  - [Q03 · 何时值得用来复核固件草稿？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常审核 STM32 代码草稿的开发者可在交付时核对实际检查范围。[Q01](#research-q01)

直接安装同一技能目录可获得相同内容，既有构建和代码审查仍有必要。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能注册 | 随包加载固件技能及模板 | 需要宿主技能服务 |
| 静态复核 | 按指令检查代码并报告警告 | 需要 Python，入口不自动执行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主技能服务 | 必需 | 注册并加载技能 | 无法列出候选 |
| Python | 自动静态检查需要 | 运行验证器 | 标记未运行并人工核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认来源 | 开发者检查技能目录 | 匹配目标版本 |
| 检查范围 | 开发者比对预期文件和警告 | 遗漏则另查 |
| 审阅报告 | 开发者独立复核编译证据 | 无输出则保留未知 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地工具与模型 | 配置测试副本 | 价格未知 |
| 持续使用 | 检查器与模型资源 | 解释警告 | 耗时未知 |
| 失败恢复 | 重新检查 | 恢复原审查方法 | 补查量随遗漏范围变化 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 一致交付 | 技能列明报告项目 | 模型是否按要求填写 |
| 静态结果 | 区分违规和警告 | 实际漏报率 |

> **思考**：[Q02](#research-q02) 即使部分文件读取失败，只要还有可查文件并且没有违规，JSON 结果也可能通过。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将指令和脚本一并注册到可定位的资源目录。[Q02](#research-q02) 交付要求将警告单列，方便逐项复核。

[Q01](#research-q01) 注册摘要与读取正文分离，可供具备资源目录的技能宿主借鉴。头部解析只处理有限字段。[Q02](#research-q02) 统计和退出条件必须一起看。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 即使部分文件读取失败，只要还有可查文件并且没有违规，JSON 结果也可能通过。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 选已有参考报告的离线副本，先核对文件清单和警告。范围不清时回到项目原有审查流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持加载和静态检查规则，未验证生成质量、编译或硬件结果。

- 已检查：作者 README、包清单、源码路径 README.md、SKILL.md、cordis.patch.yml、dsh/index.js、package.json、scripts/validate_generated.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码支持加载和静态检查规则，未验证生成质量、编译或硬件结果。
- 下一步：比较普通报告和附预期清单的报告，统计缺失文件被误放行的次数与耗时，若没有改善则放弃。

**分析版本**

- **仓库**：[wdcjx/Embedded-programming](https://github.com/wdcjx/Embedded-programming)
- **版本号**：0.16.4（[固定提交 0dec14a](https://github.com/wdcjx/Embedded-programming/tree/0dec14a5f0690b0bb582a9376e09b0aee37271c8)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 把预期文件集合与实查集合并列，可能减少只看通过标志的误判。

比较普通报告和附预期清单的报告，统计缺失文件被误放行的次数与耗时，若没有改善则放弃。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 72 | 11262 | — | — | 218341 |
| .js | source | 1 | 72 | 56 | 10 | — |
| .mjs | test | 1 | 99 | 80 | 11 | — |
| .md | test | 1 | 81 | — | — | 973 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wdcjx/Embedded-programming/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/wdcjx/Embedded-programming/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wdcjx/Embedded-programming/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：STM32 开发者能否从技能加载到交付报告判断代码哪些部分已检查？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件相对直接复制技能增加什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

需要反复整理 STM32 固件草稿的开发者，可以按 DSH profile 安装同一套技能和辅助资源。补丁挂入根 JS 模块，依赖 skills 服务。启动时从根文件读取名字和说明，缺少有效头部会抛错；选择技能时按定位路径再次读取正文，资源基目录指回包根。这样可一同分发模板、规则和脚本。与直接复制完整技能目录相比，新增的是包管理和注册，既有教学内容与静态脚本不由宿主入口重新实现。同名选择仍要核对宿主实际排序。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:68-71](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/README.md#L68-L71)

作者同时给出插件和技能库两条路径

```text
- **DeepSeek Harness (DSH)**，两种装法：
  - **插件包（可一键装卸）**：`dsh plugin add github:wdcjx/Embedded-programming`——装完即生效、无需重启；技能由包内 `SKILL.md` 提供，`references/`、`scripts/`、`templates/` 一并带上；
  - **技能库**：侧边栏「技能库」→ 粘贴仓库链接 `https://github.com/wdcjx/Embedded-programming`（自动克隆 + 热加载），或把整个 `embed` 文件夹放到 `~/.dsh/skills/embed`。
- **手动**：`git clone https://github.com/wdcjx/Embedded-programming.git`，把克隆出的文件夹改名为 `embed` 放到 `~/.claude/skills/`（或 `~/.dsh/skills/`）。
```

**依据 2 · 源码核查**：[package.json:1-37](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/package.json#L1-L37)

入口、发布范围和版本要求

<details>
<summary>查看原文（37行）</summary>

```text
{
  "name": "@wdcjx/dsh-embed",
  "version": "0.16.4",
  "description": "STM32 firmware skill for DeepSeek Harness: SPL/HAL x bare-metal/FreeRTOS code generation with a pin table, wiring table and a static discipline validator.",
  "type": "module",
  "main": "dsh/index.js",
  "exports": {
    ".": "./dsh/index.js",
    "./locale/*.json": "./locale/*.json",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "files": [
    "assets/spl-project-template.md",
    "dsh",
    "locale",
    "ROADMAP.md",
    "SKILL.md",
    "references",
    "scripts",
    "templates",
    "examples",
    "tests",
    "README.md",
    "CHANGELOG.md",
    "CONTRIBUTING.md",
    "LICENSE",
    "cordis.patch.yml"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "engines": {
    "dsh": "^0.3.0-rc.2"
  },
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/cordis.patch.yml#L1-L5)

绑定包名

```text
# DSH bundle patch: inserts the host plugin in dsh/index.js, which registers the
# bundled SKILL.md (package root) with the session skill registry.
- insert:
    - id: embed-skill
      name: '@wdcjx/dsh-embed'
```

**依据 4 · 源码核查**：[dsh/index.js:15-43](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/dsh/index.js#L15-L43)

依赖、排序和头部校验

<details>
<summary>查看原文（29行）</summary>

```text
export const name = 'embed-skill'
export const inject = ['skills']

const root = dirname(dirname(fileURLToPath(import.meta.url)))
const skillPath = join(root, 'SKILL.md')
const PROVIDER = 'embed-skill'
const SOURCE = 'bundled'
// Same rank the shipped filesystem provider gives a bundled directory. Project
// and user skills (ranks 100-500) win over this copy when both define "embed".
const RANK = 600
const NAME_RE = /^[a-z0-9]+(?:-[a-z0-9]+)*$/

function parse(raw) {
  const m = /^---\r?\n([\s\S]*?)\r?\n---(?:\r?\n|$)/u.exec(raw)
  if (!m) throw new Error(`embed-skill: ${skillPath} has no frontmatter`)
  const field = (key) => {
    const line = new RegExp(`^${key}:[ \\t]*(.+)$`, 'mu').exec(m[1])
    if (!line) return ''
    let value = line[1].trim()
    if (/^["']/.test(value)) value = value.slice(1, -1).replace(/\\"/g, '"')
    return value
  }
  const skillName = field('name')
  const description = field('description')
  if (!NAME_RE.test(skillName)) {
    throw new Error(`embed-skill: SKILL.md has an invalid name "${skillName}"`)
  }
  if (!description) throw new Error('embed-skill: SKILL.md has no description')
  return { skillName, description, content: raw.slice(m[0].length).trim() }
```

</details>

**依据 5 · 源码核查**：[dsh/index.js:46-72](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/dsh/index.js#L46-L72)

注册与资源定位

<details>
<summary>查看原文（27行）</summary>

```text
function definition(skillName, description, content) {
  return {
    name: skillName,
    description,
    invocation: { modelInvocable: true, userInvocable: true },
    source: SOURCE,
    provider: PROVIDER,
    resourceBase: { kind: 'directory', path: root.split('\\').join('/') },
    path: skillPath,
    content,
  }
}

export function apply(ctx) {
  const { skillName, description, content } = parse(readFileSync(skillPath, 'utf8'))
  const { content: _content, ...summary } = definition(skillName, description, content)
  const candidate = { ...summary, rank: RANK, locator: skillPath }
  ctx.skills.registerProvider(() => ({
    name: PROVIDER,
    list: () => Promise.resolve([candidate]),
    async get(selected, options) {
      const { rank: _rank, locator, ...rest } = selected
      const raw = await readFile(locator, { encoding: 'utf8', signal: options?.signal })
      return { ...rest, content: parse(raw).content }
    },
  }))
}
```

</details>

**依据 6 · 源码核查**：[SKILL.md:1-4](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/SKILL.md#L1-L4)

实际技能名与说明

```text
---
name: embed
version: 0.16.4
description: STM32 固件代码生成与工程纪律技能：SPL/HAL × 裸机/FreeRTOS 四轨，实测覆盖 F1/F4/L0/WB 及 CAN、Modbus、以太网 LwIP、RTT/SWO/semihosting 调试日志与 printf 重定向、FOC、PID、低功耗 STOP、IAP/Bootloader、LVGL/GUI、BLE 等域；每次交付自带引脚分配表、接线表与 validator 静态纪律检查（VIOLATION 清零）。用户请求 STM32 单片机代码的编写、审查、排错、调试、编译烧录、外设驱动、RTOS 集成，或给出 STM32 现成工程/目录要求梳理（芯片、库、时钟、链接区、RTOS）时使用；非 STM32 平台不适用。
```

#### 缺口

- 未验证同名副本与已装制品。
  **影响**：可能读取另一份规则。
  **进一步探讨**：在测试 profile 核对提供器名称和资源根。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 静态通过是否覆盖全部工程文件？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

技能区分快速示例与默认纪律模式。后者要求执行 Python 检查并逐项解释警告，缺少 Python 时改为人工检查并声明未运行。入口只注册技能，能否实际启动脚本依赖执行环境。检查器在目录模式跳过指定库路径，个别文件不存在或无法读取时记录警告。第二遍分析已读文件并交叉核对清单。JSON 模式下只要至少一份文件读到且没有违规，即使有警告仍可显示 PASS。若用户只看退出码，可能误以为运行覆盖了所有应用文件，必须对照预期文件表、警告和已检查数。

#### 证据与依据

**依据 1 · 源码核查**：[SKILL.md:16-19](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/SKILL.md#L16-L19)

模式条件

```text
| 模式 | 触发条件 | 要求 |
|---|---|---|
| **快速模式** | 用户明确要简单示例、学习验证、点灯试板 | 完整可编译代码 + 基本纪律（时钟先开、GPIO 先于外设、等待带超时） |
| **纪律模式（默认）** | 正式工程代码；用户提到 规范/纪律/审查/检查/validate/上产品；或未指明 | 全部硬约束 + validate 清零 + 坑位申报 + 完整交付物 |
```

**依据 2 · 源码核查**：[SKILL.md:35-44](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/SKILL.md#L35-L44)

脚本调用与降级要求

<details>
<summary>查看原文（10行）</summary>

````text
3. **生成完整代码**：初始化函数 + IRQHandler（涉及中断时）+ 主循环集成，**三件套一次给全**；附接线表、烧录方式（ST-Link/SWD 或 ISP+BOOT0）、声明"未经编译验证"及验证路径。骨架参考 [templates/main.c](templates/main.c)，API 细节查 [references/stm32-stdperiph-api.md](references/stm32-stdperiph-api.md)，典型场景查 [references/peripheral-recipes.md](references/peripheral-recipes.md)。多文件工程按 [assets/spl-project-template.md](assets/spl-project-template.md) §7 的模块化布局（每外设一模块，向量名全工程唯一，NVIC 分组全工程一次）。引用寄存器位域/时序/命令时必须给出手册章节+页码（无出处标「待手册核对」），**不凭记忆写成确定断言**；注释写 why 不只写 what。
4. **（纪律模式）静态检查到零违规**：
   ```
   python scripts/validate_generated.py <生成的全部.c文件> [--density md|hd|xl|f4|l0]
   python scripts/validate_generated.py --dir <应用代码目录>   # 目录递归；厂商库目录（Libraries/StdPeriph/CMSIS/HAL_Driver 等）自动跳过
   ```
   `--density` 可省略：自动推导（manifest mcu 字段 > 文件内 #include stm32f4xx.h 家族头/#define 宏 > 默认 md），推导来源见输出 `density_source`；多文件工程建议一并传入以启用跨文件 volatile 检查（第一遍全工程全局表）。
   所有 `VIOLATION` 必须修复后才能交付；每条 `WARNING` 必须逐条说明可接受的理由，不能静默忽略。退出码：0=通过，1=有违规，2=用法错误。
   宿主无 Python 时的降级路径：跳过 validator，人工逐条核对上方硬约束与本任务触及的 known-pitfalls 条目，并在交付声明中注明「静态检查未运行」。
5. **（纪律模式）审查**：除规则化检查外，按 [references/review-checklist.md](references/review-checklist.md) 的 P0–P3 六维清单（内存安全 / 中断并发 / 硬件接口 / C 语言陷阱 / 架构 / 安全）逐维过一遍；交付说明列「级别 + 位置 + 依据（规则/坑号/手册）+ 修法」，P0/P1 清零才可交付。
````

</details>

**依据 3 · 源码核查**：[scripts/validate_generated.py:764-796](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/scripts/validate_generated.py#L764-L796)

目录排除、读取失败与计数

<details>
<summary>查看原文（33行）</summary>

```text
    if not paths:
        ap.error("请提供至少一个 .c 文件或 --dir 目录")


    findings = []  # (file, line, level, msg)
    irq_owner = {}
    manifests = {}  # 显示名 -> parse_manifest 结果（多文件工程聚合用）
    checked = 0
    skipped = 0
    # 库/中间件目录不检查：时钟使能由应用层负责，厂商库源码没有 RCC 调用是正常的
    SKIP_DIR_PARTS = ("libraries", "stm32f10x_stdperiph_driver", "cmsis",
                      "hal_driver", "middlewares", "stdperiph")

    # ---- 第一遍：读文件 + manifest + 全工程全局变量表（审计 V1 跨文件 volatile）----
    work = []  # [(path, raw, neutralized_text, manifest)]
    for p in paths:
        if args.dir and any(part.lower() in SKIP_DIR_PARTS for part in p.parts):
            skipped += 1
            continue
        if not p.is_file():
            findings.append((str(p), 0, WARN, "R99", "文件不存在，已跳过"))
            continue
        try:
            raw = p.read_text(encoding="utf-8", errors="replace")
        except OSError as exc:
            findings.append((str(p), 0, WARN, "R99", f"无法读取：{exc}"))
            continue
        checked += 1
        mf = parse_manifest(raw)
        work.append((p, raw, neutralize(raw), mf))
        if mf:
            mf_name = mf.get("module") or p.name
            manifests[f"{mf_name} ({p.name})"] = mf
```

</details>

**依据 4 · 源码核查**：[scripts/validate_generated.py:841-867](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/scripts/validate_generated.py#L841-L867)

交叉检查和 JSON 判定

<details>
<summary>查看原文（27行）</summary>

```text
    # ---- 第二遍：逐文件分析 ----
    for p, raw, nt, _ in work:
        analyze(p, nt, vectors, findings, irq_owner,
                density=density, raw_text=raw,
                project_globals=project_globals if len(work) > 1 else None)

    cross_check(manifests, findings)

    n_v = sum(1 for x in findings if x[2] == VIOL)
    n_w = sum(1 for x in findings if x[2] == WARN)
    if args.format == "json":
        print(json.dumps({
            "validator_version": VALIDATOR_VERSION,
            "density": density,
            "density_source": density_source,
            "files_checked": checked,
            "files_skipped": skipped,
            "violations": n_v,
            "warnings": n_w,
            "result": "FAIL" if n_v else ("PASS" if checked else "NO_FILES"),
            "manifests": len(manifests),
            "findings": [
                {"file": f, "line": line, "level": level.strip(), "rule": rule, "message": msg}
                for f, line, level, rule, msg in findings
            ],
        }, ensure_ascii=False, indent=2))
        return 1 if n_v else (2 if checked == 0 else 0)
```

</details>

#### 缺口

- 未以实际工程测量误报与漏报。
  **影响**：无法判断规则是否有效覆盖目标芯片工程。
  **进一步探讨**：用已知完整与缺失各一个文件的离线样本比较警告和结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得用来复核固件草稿？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

建议只用已知参考结果的离线代码副本试读交付报告。初次需要核对版本、Python 和项目范围，持续需要解释警告，编译与实物结果仍须分别记录。模型费用和复核时长未知。可在原报告之外加上预期应用文件清单与实际读取差异，比较同一批混有缺失文件的样本，看是否减少错误放行。若未能减少误判或额外复核耗时过长，回到原有工程检查流程。

#### 证据与依据

**依据 1 · 源码核查**：[SKILL.md:48-54](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/SKILL.md#L48-L54)

交付表分列静态、编译和物理结果

````text
8. **交付契约（每次交付末尾的分项报告，两种模式都要）**：逐项如实填写，不确定的写「未做」，**不得把「代码写完」表述为「已验证」**：
   ```text
   交付契约
   - 改了什么：<文件/函数清单；新增 or 修改>
   - 跑过什么：<validator V/W 数；编译：未编译 | arm-gcc 通过 | Keil 通过；单元测试：无 | 结果>
   - 是否接过硬件：否 | 是（<板名/探针/测了什么>）
   - 物理检查：未执行 | <限流值/电流/波形等实测值>
````

**依据 2 · 源码核查**：[scripts/validate_generated.py:851-867](https://github.com/wdcjx/Embedded-programming/blob/0dec14a5f0690b0bb582a9376e09b0aee37271c8/scripts/validate_generated.py#L851-L867)

可用已有计数和警告核查覆盖

<details>
<summary>查看原文（17行）</summary>

```text
    if args.format == "json":
        print(json.dumps({
            "validator_version": VALIDATOR_VERSION,
            "density": density,
            "density_source": density_source,
            "files_checked": checked,
            "files_skipped": skipped,
            "violations": n_v,
            "warnings": n_w,
            "result": "FAIL" if n_v else ("PASS" if checked else "NO_FILES"),
            "manifests": len(manifests),
            "findings": [
                {"file": f, "line": line, "level": level.strip(), "rule": rule, "message": msg}
                for f, line, level, rule, msg in findings
            ],
        }, ensure_ascii=False, indent=2))
        return 1 if n_v else (2 if checked == 0 else 0)
```

</details>

#### 缺口

- 缺少交付报告对照和真实用时。
  **影响**：不能断定相对现有检查更省时。
  **进一步探讨**：以同一组已知问题比较人工漏判和耗时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
