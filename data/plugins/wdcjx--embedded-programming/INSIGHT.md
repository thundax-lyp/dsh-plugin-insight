# embed

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5827880](https://github.com/wdcjx/Embedded-programming/tree/5827880a6dadcb246384d440a19de064a749cee0)

<!-- BEGIN META -->
[![GitHub ★ 90](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=90&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wdcjx/Embedded-programming)
<!-- END META -->

> **功能**：向 DSH 注册 STM32 固件开发技能，提供代码模板、接线交付要求和静态检查脚本。

> **亮点**：把模板、接线说明和静态检查要求放在同一技能资源目录，方便按交付物核对。[Q01](#research-q01)

> **主要限制**：退出成功不说明所有源文件都参与检查，也不能证明编译或上板成功。[Q02](#research-q02)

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
  - [Q01 · 插件比目录副本多做什么？](#detail-section-11)
  - [Q02 · 检查通过是否完整？](#detail-section-12)
  - [Q03 · 怎样限制试用成本？](#detail-section-13)
  - [Q04 · 如何减少遗漏？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：教学项目交接时，助教需要知道学生采用了哪些规则和检查。[Q01](#research-q01)

完整课程模板也可直接分发，需自行维护查验记录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能发现 | 读取模板与说明 | 同名来源可能覆盖 |
| 静态检查 | 统计违规 | 需另行执行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH ^0.3.0-rc.2 与 skills | 必需 | 注册 | 缺失无法列出 |
| Python | 脚本必需 | 静态检查 | 退回人工核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 助教选择项目副本 | 记录原模板 |
| 加载 | 学生核对技能来源 | 识别同名副本 |
| 验收 | 助教核对警告和编译记录 | 未运行须注明 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 工具链资源 | 配置技能 | 时间未测 |
| 持续使用 | 模型用量 | 审阅警告 | 金额未知 |
| 失败恢复 | 副本存储 | 恢复模板 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 技能分发 | 绑定目录 | 实际选中版本 |
| 检查 | 可统计违规 | 工程正确性 |

> **思考**：退出成功不说明所有源文件都参与检查，也不能证明编译或上板成功。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把模板、接线说明和静态检查要求放在同一技能资源目录，方便按交付物核对。[Q01](#research-q01)

候选摘要和正文分开读取，适合复用，升级后需核实实际来源。

<a id="detail-section-5"></a>

### 1.4 主要限制

退出成功不说明所有源文件都参与检查，也不能证明编译或上板成功。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在教学副本上做离线评审，缺检查记录时回原模板。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

技能和脚本已查，生成质量未知。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、dsh/index.js、README.md、SKILL.md、scripts/validate_generated.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未生成或运行固件。
- 下一步：对照退出码和检查清单的误收率。

**分析版本**

- **仓库**：[wdcjx/Embedded-programming](https://github.com/wdcjx/Embedded-programming)
- **版本号**：0.16.2（[固定提交 5827880](https://github.com/wdcjx/Embedded-programming/tree/5827880a6dadcb246384d440a19de064a749cee0)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可在交接页并列显示目标和实际检查范围，再验证能否减少误收。[Q04](#research-q04)

对照退出码和检查清单的误收率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 63 | 9756 | — | — | 190300 |
| .js | source | 1 | 72 | 56 | 10 | — |
| .mjs | test | 1 | 99 | 80 | 11 | — |
| .md | test | 1 | 81 | — | — | 973 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wdcjx/Embedded-programming/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/wdcjx/Embedded-programming/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wdcjx/Embedded-programming/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 STM32 教学项目能否追溯生成依据及静态检查范围。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件比目录副本多做什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在多次 STM32 教学项目交接中，学生需交代选用的库、接线表和是否做过检查。相对逐次粘贴模板，插件将技能说明和参考目录一并提供给会话。入口先解析名称和描述，缺失或无效时拒绝；列表只给摘要，按需读取正文，资源基址固定到包目录。项目已有同名副本时作者预期其优先，装包后应看实际来源。团队本来就分发完整技能目录时，新增价值主要是接入包管理，不会获得另一套固件算法。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:30-36](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/package.json#L30-L36)

补丁与宿主要求。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "engines": {
    "dsh": "^0.3.0-rc.2"
```

**依据 2 · 源码核查**：[cordis.patch.yml:3-5](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/cordis.patch.yml#L3-L5)

挂载入口。

```text
- insert:
    - id: embed-skill
      name: '@wdcjx/dsh-embed'
```

**依据 3 · 源码核查**：[dsh/index.js:18-25](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/dsh/index.js#L18-L25)

资源与优先级。

```text
const root = dirname(dirname(fileURLToPath(import.meta.url)))
const skillPath = join(root, 'SKILL.md')
const PROVIDER = 'embed-skill'
const SOURCE = 'bundled'
// Same rank the shipped filesystem provider gives a bundled directory. Project
// and user skills (ranks 100-500) win over this copy when both define "embed".
const RANK = 600
const NAME_RE = /^[a-z0-9]+(?:-[a-z0-9]+)*$/
```

**依据 4 · 源码核查**：[dsh/index.js:37-56](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/dsh/index.js#L37-L56)

元数据和定义。

<details>
<summary>查看原文（20行）</summary>

```text
  const skillName = field('name')
  const description = field('description')
  if (!NAME_RE.test(skillName)) {
    throw new Error(`embed-skill: SKILL.md has an invalid name "${skillName}"`)
  }
  if (!description) throw new Error('embed-skill: SKILL.md has no description')
  return { skillName, description, content: raw.slice(m[0].length).trim() }
}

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
```

</details>

**依据 5 · 源码核查**：[dsh/index.js:59-71](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/dsh/index.js#L59-L71)

列表与读取。

<details>
<summary>查看原文（13行）</summary>

```text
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
```

</details>

**依据 6 · 作者声明**：[README.md:68-71](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/README.md#L68-L71)

独立目录替代。

```text
- **DeepSeek Harness (DSH)**，两种装法：
  - **插件包（可一键装卸）**：`dsh plugin add github:wdcjx/Embedded-programming`——装完即生效、无需重启；技能由包内 `SKILL.md` 提供，`references/`、`scripts/`、`templates/` 一并带上；
  - **技能库**：侧边栏「技能库」→ 粘贴仓库链接 `https://github.com/wdcjx/Embedded-programming`（自动克隆 + 热加载），或把整个 `embed` 文件夹放到 `~/.dsh/skills/embed`。
- **手动**：`git clone https://github.com/wdcjx/Embedded-programming.git`，把克隆出的文件夹改名为 `embed` 放到 `~/.claude/skills/`（或 `~/.dsh/skills/`）。
```

**依据 7 · 作者声明**：[SKILL.md:35-36](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/SKILL.md#L35-L36)

交付说明。

```text
3. **生成完整代码**：初始化函数 + IRQHandler（涉及中断时）+ 主循环集成，**三件套一次给全**；附接线表、烧录方式（ST-Link/SWD 或 ISP+BOOT0）、声明"未经编译验证"及验证路径。骨架参考 [templates/main.c](templates/main.c)，API 细节查 [references/stm32-stdperiph-api.md](references/stm32-stdperiph-api.md)，典型场景查 [references/peripheral-recipes.md](references/peripheral-recipes.md)。多文件工程按 [assets/spl-project-template.md](assets/spl-project-template.md) §7 的模块化布局（每外设一模块，向量名全工程唯一，NVIC 分组全工程一次）。
4. **（纪律模式）静态检查到零违规**：
```

#### 缺口

- 同名副本实际优先顺序未测。
  **影响**：可能沿用旧规则。
  **进一步探讨**：在有无项目副本两种配置回读来源及正文。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检查通过是否完整？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

静态检查是技能要求，入口并未替模型自动执行。快速示例与默认纪律模式要求不同；没有 Python 时说明允许人工核查并标明未运行。目录模式递归搜集 C 文件，按路径跳过部分库目录。JSON 分支在违规时返回 1，没有检查文件且无违规时返回 2，已查且无违规时可返回 0，即使有警告也要单独解释。这个分离便于审阅，但需要对照目标文件清单，不能把退出成功等同于全工程覆盖、编译通过或上板可用。

#### 证据与依据

**依据 1 · 作者声明**：[SKILL.md:18-19](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/SKILL.md#L18-L19)

模式边界。

```text
| **快速模式** | 用户明确要简单示例、学习验证、点灯试板 | 完整可编译代码 + 基本纪律（时钟先开、GPIO 先于外设、等待带超时） |
| **纪律模式（默认）** | 正式工程代码；用户提到 规范/纪律/审查/检查/validate/上产品；或未指明 | 全部硬约束 + validate 清零 + 坑位申报 + 完整交付物 |
```

**依据 2 · 作者声明**：[SKILL.md:38-43](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/SKILL.md#L38-L43)

要求与降级。

````text
   python scripts/validate_generated.py <生成的全部.c文件> [--density md|hd|xl|f4|l0]
   python scripts/validate_generated.py --dir <应用代码目录>   # 目录递归；厂商库目录（Libraries/StdPeriph/CMSIS/HAL_Driver 等）自动跳过
   ```
   `--density` 可省略：自动推导（manifest mcu 字段 > 文件内 #include stm32f4xx.h 家族头/#define 宏 > 默认 md），推导来源见输出 `density_source`；多文件工程建议一并传入以启用跨文件 volatile 检查（第一遍全工程全局表）。
   所有 `VIOLATION` 必须修复后才能交付；每条 `WARNING` 必须逐条说明可接受的理由，不能静默忽略。退出码：0=通过，1=有违规，2=用法错误。
   宿主无 Python 时的降级路径：跳过 validator，人工逐条核对上方硬约束与本任务触及的 known-pitfalls 条目，并在交付声明中注明「静态检查未运行」。
````

**依据 3 · 源码核查**：[scripts/validate_generated.py:749-753](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/scripts/validate_generated.py#L749-L753)

目录收集。

```text
    paths = [Path(p) for p in args.files]
    if args.dir:
        paths.extend(sorted(p for p in Path(args.dir).rglob("*.c")))
    # 保序去重（审计 V5：同一文件经 --dir 与显式参数重复传入 -> findings/files 计数翻倍）
    seen = set()
```

**依据 4 · 源码核查**：[scripts/validate_generated.py:774-787](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/scripts/validate_generated.py#L774-L787)

跳过条件。

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[scripts/validate_generated.py:854-867](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/scripts/validate_generated.py#L854-L867)

统计和退出码。

<details>
<summary>查看原文（14行）</summary>

```text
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

- 真实工程文件被跳过的比例未知。
  **影响**：自动验收可能漏掉应用代码。
  **进一步探讨**：对照编译目标清单和检查输入，逐项解释排除。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样限制试用成本？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

建议有现成编译环境的教学团队只在副本上做离线评审。管理员核对宿主范围及 skills 服务，学生说明库和芯片假设，助教逐份检查警告、实际参与文件和编译记录。按一次能复核的交接分别计模型账单和人工检查时间。若没有可核对的工具链结果，保留未验证标签，停用包并回到课程模板，移除技能不撤销生成文件。单次使用成熟模板可能更省事。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/index.js:15-16](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/dsh/index.js#L15-L16)

宿主依赖。

```text
export const name = 'embed-skill'
export const inject = ['skills']
```

**依据 2 · 作者声明**：[SKILL.md:25-26](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/SKILL.md#L25-L26)

先确认组合。

```text
1. **确认硬件信息与库组合**（缺省先询问；未确认必须声明假设）：
   - **库组合**：裸机 SPL（默认）/ SPL + FreeRTOS——RTOS 组合读 [references/freertos-spl-integration.md](references/freertos-spl-integration.md)，SysTick 归内核、中断只用 FromISR、分组改 Group_4，模板用 [templates/main_rtos_spl.c](templates/main_rtos_spl.c) + [templates/FreeRTOSConfig.h](templates/FreeRTOSConfig.h)；裸机 HAL（CubeMX+Keil，F103C8T6）——读 [references/hal-basics.md](references/hal-basics.md)，业务代码只进 USER CODE 区、回调=中断上下文、F1 ADC 校准手动加；HAL + FreeRTOS——读 [references/freertos-hal-integration.md](references/freertos-hal-integration.md)（CubeMX 实测：时基 TIM2 文件地图/三宏联动/CMSIS V1↔V2 对照/双堆模型/手写集成清单），两条铁律（时基迁 TIM、任务禁 HAL_Delay 用 osDelay）同见 hal-basics.md §8。
```

**依据 3 · 作者声明**：[SKILL.md:111-111](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/SKILL.md#L111-L111)

检查清单。

```text
- [ ] （纪律模式）validate_generated.py 已跑且 VIOLATION=0，WARNING 已逐条解释
```

#### 缺口

- 未评估生成质量与人工复核成本。
  **影响**：不建议生产采用。
  **进一步探讨**：在相同教学任务比较返工次数和合格交接耗时。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何减少遗漏？

**研究主题**：新假设与验证

#### 完整回答

可在提交页并列显示目标、已查和排除的文件数量及原因，再独立标记是否编译。相比只展示退出码，可能减少遗漏，但若课程系统已有覆盖记录则只会重复。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/validate_generated.py:854-867](https://github.com/wdcjx/Embedded-programming/blob/5827880a6dadcb246384d440a19de064a749cee0/scripts/validate_generated.py#L854-L867)

已有计数和状态可利用。

<details>
<summary>查看原文（14行）</summary>

```text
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

- 记录是否减少误收未测。
  **影响**：仅作验证方向。
  **进一步探讨**：混入未检查文件的样例进行盲评，若误收率未降或复核时间明显增加则撤回。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
