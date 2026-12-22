# BloomTutor

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[f4b6601](https://github.com/Li-Evan/BloomTutor/tree/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e)

<!-- BEGIN META -->
[![GitHub ★ 385](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=385&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Li-Evan/BloomTutor) [![npm 30d 1,074](https://img.shields.io/static/v1?label=npm+30d&message=1%2C074&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/bloomtutor-dsh) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/bloomtutor-dsh)
<!-- END META -->

> **功能**：为 DSH 提供课程大纲、按反馈逐篇教学的导师技能以及六种学习方法。

> **亮点**：[Q01](#research-q01) 可在一个 profile 统一引入七份技能。[Q02](#research-q02) 把批注、下一课和进度记录连到同一课题目录。

> **主要限制**：[Q02](#research-q02) 的进度勾选依据是已覆盖的内容。模型即使漏读反馈，也可能继续推进课程。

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
  - [Q01 · 装包与复制技能有什么差别？](#detail-section-11)
  - [Q02 · 批注怎样进入下一篇？](#detail-section-12)
  - [Q03 · 怎样区分打勾进度和掌握？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想长期维护同一门课的中文自学者可把疑问写在课文里供下次续课。[Q02](#research-q02)

已有技能副本可直接使用。相对零散对话，课程文件留下了反馈和进度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 导师课程 | 按上次批注调整下一篇 | 要求模型读写目录并遵循中文指令 |
| 复述自查 | 解释概念并接受追问 | 须另行调用，不能保证掌握 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主文件系统技能服务 | 必需 | 加载技能目录 | 无法发现导师 |
| 模型及工作区读写 | 连续授课需要 | 维护课件和进度 | 改用人工记录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 检查 | 学习者确认加载路径 | 避免同名旧副本 |
| 试读 | 学习者在课文留下问题 | 续篇回应并更新大纲 |
| 复核 | 学习者隔日独立答题 | 错误则撤回勾选 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 模型调用费未知 | 准备独立课程目录 | 宿主兼容待核 |
| 持续使用 | 历史重读占用上下文 | 阅读反馈和复述 | 消耗随篇幅变化 |
| 失败恢复 | 可能重生成课件 | 从备份核对大纲 | 返工时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 课程延续 | 文件组织与反馈规则 | 是否漏读 |
| 理解核对 | 有独立复述方法 | 隔日掌握程度 |

> **思考**：[Q02](#research-q02) 的进度勾选依据是已覆盖的内容。模型即使漏读反馈，也可能继续推进课程。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 可在一个 profile 统一引入七份技能。[Q02](#research-q02) 把批注、下一课和进度记录连到同一课题目录。

[Q01](#research-q01) 只挂载一个目录，移植时必须重做包定位与同名优先级检查。[Q02](#research-q02) 的文件约定便于手工检查，但缺少强制状态校验。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的进度勾选依据是已覆盖的内容。模型即使漏读反馈，也可能继续推进课程。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先用两节短课和一条已知疑问试读，检查续篇是否回应。若读错目录或未采纳反馈，保留笔记并停止自动推进。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认技能加载配置和课程指令。未运行宿主，学习收益仅为假设。

- 已检查：作者 README、包清单、源码路径 integrations/deepseek-harness/README.md、integrations/deepseek-harness/cordis.patch.yml、package.json、skills/bloom-tutor/SKILL.md、skills/learn-feynman/SKILL.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码确认技能加载配置和课程指令。未运行宿主，学习收益仅为假设。
- 下一步：让两个相近章节分别采用直接勾选和复述复核，比较隔天迁移题及用量，若准确率无提升则取消附加步骤。

**分析版本**

- **仓库**：[Li-Evan/BloomTutor](https://github.com/Li-Evan/BloomTutor)
- **版本号**：0.1.0（[固定提交 f4b6601](https://github.com/Li-Evan/BloomTutor/tree/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可用独立复述检查已勾项目，看能否提前发现误解。

让两个相近章节分别采用直接勾选和复述复核，比较隔天迁移题及用量，若准确率无提升则取消附加步骤。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 26 | 2266 | — | — | 23024 |
| .md | example | 20 | 2721 | — | — | 49581 |
| .mjs | source | 8 | 440 | 340 | 67 | — |
| .js | source | 2 | 200 | 163 | 24 | — |
| .tsx | source | 129 | 17333 | 15312 | 1038 | — |
| .ts | source | 103 | 7297 | 5678 | 803 | — |
| .mjs | test | 79 | 11750 | 9953 | 774 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Li-Evan/BloomTutor/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Li-Evan/BloomTutor/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Li-Evan/BloomTutor/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：这套 DSH 配置能否让自学者在多个回合里延续同一门课？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 装包与复制技能有什么差别？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

常用 DSH 读写课程笔记的自学者可以按 profile 引入七份技能。根包只把技能与集成资源列入发布范围。补丁通过宿主 Node 环境从 baseUrl 解析已装包清单并定位 skills，依赖宿主支持该表达式、文件系统提供器和目录解析。与手工拷贝相比，七份指令能随包统一分发，自己的目录仍保留。作者声明同名本地版本优先，因此装好包后应核查实际加载路径。已有同一套指令的个人不一定需要再装。没有证据说明插件会同时交付仓库中的 Web 应用。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-17](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/package.json#L1-L17)

名称、技能范围及导出

<details>
<summary>查看原文（17行）</summary>

```text
{
  "name": "bloomtutor-dsh",
  "version": "0.1.0",
  "description": "BloomTutor's AI tutor skills for DeepSeek Harness: a syllabus, one adaptive lesson at a time, and six learning-method skills.",
  "license": "MIT",
  "icon": "./integrations/deepseek-harness/icon.svg",
  "exports": {
    "./package.json": "./package.json",
    "./locale/*.json": "./integrations/deepseek-harness/locale/*.json"
  },
  "files": [
    "skills",
    "integrations/deepseek-harness/cordis.patch.yml",
    "integrations/deepseek-harness/icon.svg",
    "integrations/deepseek-harness/locale/*.json",
    "integrations/deepseek-harness/docs"
  ],
```

</details>

**依据 2 · 源码核查**：[package.json:40-45](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/package.json#L40-L45)

指定的组合补丁

```text
  "dsh": {
    "bundle": {
      "patch": "./integrations/deepseek-harness/cordis.patch.yml"
    }
  }
}
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/cordis.patch.yml:12-18](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/integrations/deepseek-harness/cordis.patch.yml#L12-L18)

实际 provider 名、默认根和路径表达式

```text
- insert:
    - id: bloomtutor-skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: bloomtutor-plugin
        includeDefaultRoots: true
        bundledSkillDir: !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('bloomtutor-dsh/package.json')), 'skills')
```

**依据 4 · 源码核查**：[integrations/deepseek-harness/README.md:35-49](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/integrations/deepseek-harness/README.md#L35-L49)

作者列出的技能与同名覆盖规则

<details>
<summary>查看原文（15行）</summary>

```text
| Skill | What it does |
|-------|-------------|
| `bloom-tutor` | The full tutoring loop: syllabus → one lesson at a time → your `???` marks and feedback → next lesson → review → summary |
| `learn-deep` | Explains a new concept through all five lenses below in one pass |
| `learn-crossover` | Learn something new through what you already know |
| `learn-occam` | Decide whether something is worth learning, and how deep |
| `learn-graph` | Map a field and plan a learning path |
| `learn-prototype` | Learn by building the roughest working version, then improving it |
| `learn-feynman` | Check your understanding by explaining it back |

The tutor keeps everything as Markdown in your workspace: a folder per topic with `syllabus.md`, `01.md`, `02.md` … and a `learning-log.jsonl` at the workspace root.

## Which copy loads

Skills you installed yourself win over this plugin when they have the same name. DeepSeek Harness looks in `<project>/.dsh/skills`, `<project>/.agents/skills`, `~/.dsh/skills` and `~/.agents/skills` before it looks here. If you copied `bloom-tutor` into one of those folders earlier, that copy is the one that loads.
```

</details>

#### 缺口

- 安装制品和不同 profile 的加载顺序未实测。
  **影响**：同名副本可能改变实际课程指令。
  **进一步探讨**：分别在干净和有同名副本的 profile 核对来源。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 批注怎样进入下一篇？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

主技能要求中文授课，新课同时生成大纲与首篇。每次续课先读同一目录的历史、文末反馈和行内疑问，遇严重误解最多追问两轮，随后把覆盖项打勾并追加进度。尚未全勾就继续写课文，全勾后转为评估篇，读完评估篇才产出总结。以文件为状态让用户能自己复查，与普通对话相比更容易跨次交接。代价是课程越长需重读的文档越多。进度按覆盖更新，指令没有强制独立答题通过，模型也可能漏读批注。

#### 证据与依据

**依据 1 · 源码核查**：[skills/bloom-tutor/SKILL.md:12-26](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/skills/bloom-tutor/SKILL.md#L12-L26)

语言、首篇与重读要求

<details>
<summary>查看原文（15行）</summary>

```text
## 永远中文

所有回复、解释、提问、文档一律使用中文。

## 工作守则（不可违背）

触发本 skill 后，以下守则在整个学习交互全程生效——**违反字面就是违反精神**：

1. **每次只生成一篇文档。** 输出后必须等用户读完并反馈，才能生成下一篇。无论用户怎么要求，绝不一次性批量生成多篇（如 `01.md`+`02.md`+`03.md`）。
2. **启动新课题必须在同一轮内**生成 `syllabus.md` + 首篇 `01.md`，不拆成两轮，不先做任何苏格拉底诊断提问——用户会在 `01.md` 反馈区给出理解情况，你据此再调整。
3. **大纲学习深度**支持「简单 / 标准 / 深入」三档；用户未指定时默认「标准」，具体条目范围见 `references/syllabus.md`。
4. **用户不能主动触发 `summary.md`。** 任何「总结一下」「生成总结」类请求，统一回应：「总结会在你学完所有掌握项后自动生成，现在还没到时候。」
5. **生成任何新文档前必读**：该课题所有已有 `.md` + 文末「你的反馈」+ 全文所有 `???`/`？？？` 标注。
6. **每次对话先读根目录 `learning-log.jsonl`** 了解整体学习状态（渐进式加载，详见 `references/logging.md`）。
7. 衔接阶段的苏格拉底式提问**每次最多 2 轮**，到点必出下一篇，每轮只问 1-2 个指向核心薄弱点的问题。
```

</details>

**依据 2 · 源码核查**：[skills/bloom-tutor/SKILL.md:39-61](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/skills/bloom-tutor/SKILL.md#L39-L61)

推进分支与课程文件组织

<details>
<summary>查看原文（23行）</summary>

````text
## 「我读完了 / 提交反馈」决策树

这是一条**连贯判断**，不要拆开执行：

1. 读该课题全部 `.md` + 文末「你的反馈」+ 全文 `???`；同时收集所有 `#summary:` 类标注追加到 `pre-summary.md`（识别规则见 `references/summary.md`）
2. 综合 `???` 与反馈判断理解程度；如有严重误解，先苏格拉底提问澄清（≤2 轮），否则跳过
3. **更新 `syllabus.md`**：把本篇覆盖的掌握项 `[ ]` 改 `[x]`，在「学习进度」表追加一行（详见 `references/syllabus.md`）—— 此步每次必做，不得跳过
4. 判断刚读完的文档**是不是评估篇**（开头第一行是否为 `<!-- eval-article -->`）：
   - **是评估篇** → 触发课程完结，自动生成 `summary.md`（步骤见 `references/summary.md`），不再生成新文档
   - **不是** → 看 `syllabus.md` 掌握项是否**全部已勾 `[x]`**：
     - **全勾** → 生成**评估篇**（编号 = 上一篇正文 +1，只复盘思考题 + 解答 `???`，不含新内容）
     - **没全勾** → 生成**下一篇正文 `XX.md`**（续篇格式见 `references/articles.md`）

## 课题文件夹长什么样

```
<课题名>/
├── syllabus.md        # 最先生成，定义可验证的学习目标
├── 01.md, 02.md ...   # 逐篇讲解，自适应推进
├── <评估篇>.md         # 开头含 <!-- eval-article -->，只复盘不加新内容
├── pre-summary.md     # 中间产物，学完自动删除，绝不展示也绝不提及
└── summary.md         # 读完评估篇后自动生成
根目录/learning-log.jsonl   # 全局学习日志，仅追加，勿手改
````

</details>

#### 缺口

- 未验证长目录下模型逐项读取的完整性。
  **影响**：遗漏反馈会影响下一篇。
  **进一步探讨**：预置一条刻意错误的笔记，核对追问与下一篇例子。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样区分打勾进度和掌握？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

只在愿意持续写反馈且能给模型独立目录权限时试用。首次核对实际技能路径，后续支付模型上下文成本并投入阅读、校对和备份时间，具体金额未知。另有独立的费曼技能要求自己复述并接受追问，主流程没有强制以它作为打勾条件。可将其放在勾选之后作为独立核验，在两个难度相近的章节对比普通进度和附加复述，隔天做迁移题。若错误勾选未减少或篇幅负担不可接受，就回到手工笔记并保留原课程目录。

#### 证据与依据

**依据 1 · 源码核查**：[skills/bloom-tutor/SKILL.md:20-26](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/skills/bloom-tutor/SKILL.md#L20-L26)

反馈等待和重读决定持续成本

```text
1. **每次只生成一篇文档。** 输出后必须等用户读完并反馈，才能生成下一篇。无论用户怎么要求，绝不一次性批量生成多篇（如 `01.md`+`02.md`+`03.md`）。
2. **启动新课题必须在同一轮内**生成 `syllabus.md` + 首篇 `01.md`，不拆成两轮，不先做任何苏格拉底诊断提问——用户会在 `01.md` 反馈区给出理解情况，你据此再调整。
3. **大纲学习深度**支持「简单 / 标准 / 深入」三档；用户未指定时默认「标准」，具体条目范围见 `references/syllabus.md`。
4. **用户不能主动触发 `summary.md`。** 任何「总结一下」「生成总结」类请求，统一回应：「总结会在你学完所有掌握项后自动生成，现在还没到时候。」
5. **生成任何新文档前必读**：该课题所有已有 `.md` + 文末「你的反馈」+ 全文所有 `???`/`？？？` 标注。
6. **每次对话先读根目录 `learning-log.jsonl`** 了解整体学习状态（渐进式加载，详见 `references/logging.md`）。
7. 衔接阶段的苏格拉底式提问**每次最多 2 轮**，到点必出下一篇，每轮只问 1-2 个指向核心薄弱点的问题。
```

**依据 2 · 源码核查**：[skills/learn-feynman/SKILL.md:14-22](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/skills/learn-feynman/SKILL.md#L14-L22)

独立的复述与追问办法

```text
## 流程（考官 / 学生模式：用户讲，你挑漏洞）

### 第一步：让用户讲

请他**用自己的话、把你当外行**，把概念讲一遍。别让他背定义——要他解释、打比方。

### 第二步：扮好奇学生追问

专挑他**含糊带过、用术语糊弄、跳过的环节**追问："为什么？""那这个是怎么来的？""举个例子？"命中他答不上来或开始绕的地方。
```

**依据 3 · 源码核查**：[integrations/deepseek-harness/README.md:51-62](https://github.com/Li-Evan/BloomTutor/blob/f4b6601fa4e379cdce11ecdcb1ff35d396476d6e/integrations/deepseek-harness/README.md#L51-L62)

移除方式和工作区文件操作

<details>
<summary>查看原文（12行）</summary>

````text
## Uninstall

```bash
dsh plugin --profile web remove bloomtutor-dsh
```

## What it changes in DeepSeek Harness

- [`cordis.patch.yml`](cordis.patch.yml) adds one `@deepseek-ai/dsh-skill-filesystem` provider, named `bloomtutor-plugin`, over the repository's top-level [`skills/`](../../skills/) folder. It keeps your own project and personal skill folders in view.
- Its `bundledSkillDir` value is a `!!js` expression that DeepSeek Harness runs in the host process. It only uses Node's built-in `path` and `module` helpers to find this installed package.
- The plugin has no tools, dependencies, install scripts, network requests or telemetry.
- The skills read and write Markdown files in your workspace.
````

</details>

#### 缺口

- 没有独立学习结果和模型用量对照。
  **影响**：无法证明提升学习成绩。
  **进一步探讨**：记录隔日独立答题正确率、误勾次数和实际用量。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
