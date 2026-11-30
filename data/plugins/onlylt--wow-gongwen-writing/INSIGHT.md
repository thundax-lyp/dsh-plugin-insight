# 公文写作助手

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[afd9e46](https://github.com/onlyLT/wow-gongwen-writing/tree/afd9e464775f0fc216cec39fa879a411855abf75)

<!-- BEGIN META -->
[![GitHub ★ 61](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=61&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/onlyLT/wow-gongwen-writing)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中加载公文写作技能，提供文种模板、草稿核对清单和可选 Word 导出。

> **亮点**：[Q01](#research-q01) 确认宿主技能注册。[Q02](#research-q02) 的占位与文种流程、[Q03](#research-q03) 的结构渲染把起草、复核和打印前确认分成可检查的步骤。

> **主要限制**：[Q02](#research-q02) 的规则由模型执行，[Q03](#research-q03) 的保存结果不能证明事实真实、审签完成或实际 Word 版式符合机构要求。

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
  - [Q01 · 技能怎样进入 DSH，谁适合使用？](#detail-section-11)
  - [Q02 · 阶段化起草如何减少事实补写，为什么不能替代审签？](#detail-section-12)
  - [Q03 · 导出器实际做什么，什么情况下仍要人工改版？](#detail-section-13)
  - [Q04 · 能否试用，什么实验会推翻建议？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：整理公共会议材料和例行通知的人，可以先将已知事实与待核事项拆出来，再用既有核稿流程验证初稿。

现有文种模板及人工核稿能做同样的业务交付，通用模型也能扩写。包的增量是会话内组织模板、待核项和独立输出路径。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件与边界 |
|---|---|---|
| 公文起草技能 | 按文种整理材料和初稿 | 依赖模型遵循和人工终审 |
| Word 导出脚本 | 根据 JSON 规格排版 | 取决于运行库和目标字体 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 是否必需 | 用途 | 缺失时 |
|---|---|---|---|
| DSH skills 服务和已准用模型 | 草稿需要 | 挂载技能、生成内容 | 保留手工文种模板 |
| Python、排版库和目标字体 | Word 导出所需 | 生成或呈现模板文档 | 可保留文本稿或调整字体 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
|---|---|---|
| 取料 | 用已获授权的公开材料 | 标出真实与待核项 |
| 起草 | 按文种核对大纲和正文 | 未核事实保留占位 |
| 复核 | 人工校验并按需导出 | 事实、范围和打印版均符合使用要求 |

#### 成本

| 阶段 | 现金与资源 | 人工时间 | 未知项 |
|---|---|---|---|
| 首次 | 宿主、模型和字体环境 | 核对模板与工具依赖 | 配置耗时未测 |
| 持续 | 按具体模型计费 | 事实对照和核稿 | 收益未量化 |
| 失败恢复 | 重新导出或回手工模板 | 修正事实、字体与格式 | 返工量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 草稿复核 | 模板、占位和核对流程 | 真实防错率 |
| Word 输出 | 字段驱动排版 | 打印版审核结果 |

> **思考**：[Q02](#research-q02) 的规则由模型执行，[Q03](#research-q03) 的保存结果不能证明事实真实、审签完成或实际 Word 版式符合机构要求。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 确认宿主技能注册。[Q02](#research-q02) 的占位与文种流程、[Q03](#research-q03) 的结构渲染把起草、复核和打印前确认分成可检查的步骤。

[Q01](#research-q01) 去耦技能注册与文书内容。[Q03](#research-q03) 将格式化放在独立规格与脚本内。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的规则由模型执行，[Q03](#research-q03) 的保存结果不能证明事实真实、审签完成或实际 Word 版式符合机构要求。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先比对公开例行任务，用本单位流程核对初稿、来源与打印呈现。发现事实偏差即回退。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认技能注册和字段排版，写作流程来自作者技能指引。实际防错、核稿时间和未来事实索引效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、index.js、SKILL.md、scripts/export_docx.py、references/export-docx-notes.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本只核代码、技能材料和字段映射，不对法定适用范围、审签或真实排版合格下结论。
- 下一步：选公开非敏感材料先核事实及文种，再用所需编辑器检查版面和字体，逐项记录人工核稿负担。

**分析版本**

- **仓库**：[onlyLT/wow-gongwen-writing](https://github.com/onlyLT/wow-gongwen-writing)
- **版本号**：0.3.0（[固定提交 afd9e46](https://github.com/onlyLT/wow-gongwen-writing/tree/afd9e464775f0fc216cec39fa879a411855abf75)）
- **版本日期**：2026-11-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出待验证的来源索引，让核稿人逐条从占位或事实回到同一份材料。

选公开非敏感材料先核事实及文种，再用所需编辑器检查版面和字体，逐项记录人工核稿负担。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 139 | 66 | 64 | — |
| .md | source | 11 | 1497 | — | — | 30007 |
| .js | test | 1 | 99 | 79 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/onlyLT/wow-gongwen-writing/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：政府口径的常规公文准备工作中，宿主技能和可选排版能帮助完成哪一步，哪些事实与审批还要交回人？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 技能怎样进入 DSH，谁适合使用？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

面向反复把已许可的会议要点、例行通知素材整理成初稿的人。根包组合补丁加载技能 provider，依赖宿主 skills 服务；程序列出包内技能候选并按需读取正文，提供本包资源目录。前置信息不可解析时抛出错误。它可作为用户或模型调用的技能，但能否在实际宿主正确路由还需验证。相比手工开文种模板，增量是把资源、流程和成品约束一起交给会话。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-7](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/cordis.patch.yml#L5-L7)

组合插入

```text
- insert:
    - id: wow-gongwen-writing
      name: wow-gongwen-writing
```

**依据 2 · 源码核查**：[package.json:2-20](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/package.json#L2-L20)

固定版本、入口与打包资源

<details>
<summary>查看原文（19行）</summary>

```text
  "name": "wow-gongwen-writing",
  "version": "0.3.0",
  "description": "DeepSeek Harness plugin that registers the 公文写作（政府口径） skill: statutory and routine Chinese government documents, GB/T 9704-2012 layout checks, and a .docx exporter.",
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "files": [
    "index.js",
    "cordis.patch.yml",
    "SKILL.md",
    "manifest.json",
    "references",
    "templates",
    "scripts",
    "agents"
```

</details>

**依据 3 · 源码核查**：[index.js:54-68](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/index.js#L54-L68)

技能前置信息解释与失败

<details>
<summary>查看原文（15行）</summary>

```text
export function parseSkill(raw, path) {
  const match = /^---\r?\n([\s\S]*?)\r?\n---(?:\r?\n|$)/u.exec(raw)
  if (match === null || match[1] === undefined) {
    throw new Error(`wow-gongwen-writing: ${path} has no YAML frontmatter`)
  }
  const line = /^description:[ \t]*(.+)$/mu.exec(match[1])
  if (line === null || line[1] === undefined) {
    throw new Error(`wow-gongwen-writing: ${path} has no description in its frontmatter`)
  }
  const quoted = /^(['"])([\s\S]*)\1$/u.exec(line[1].trim())
  const description = (quoted?.[2] ?? line[1]).trim()
  if (description.length === 0) {
    throw new Error(`wow-gongwen-writing: ${path} has an empty description`)
  }
  return { description, content: raw.slice(match[0].length).trim() }
```

</details>

**依据 4 · 源码核查**：[index.js:99-120](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/index.js#L99-L120)

按需读取正文、返回资源基准

<details>
<summary>查看原文（22行）</summary>

```text
  async list(options) {
    const raw = await readFile(SKILL_PATH, { encoding: 'utf8', signal: options?.signal })
    return [candidate(parseSkill(raw, SKILL_PATH).description)]
  },
  /**
   * Load the instruction body for a listed candidate.
   * @param _candidate - the candidate previously returned by `list`.
   * @param options - lookup options; only `signal` is honoured.
   * @returns the complete skill definition, body without frontmatter.
   */
  async get(_candidate, options) {
    const raw = await readFile(SKILL_PATH, { encoding: 'utf8', signal: options?.signal })
    const { description, content } = parseSkill(raw, SKILL_PATH)
    return {
      name: SKILL_NAME,
      description,
      invocation: INVOCATION,
      provider: PROVIDER_NAME,
      source: 'bundled',
      resourceBase: RESOURCE_BASE,
      content,
      path: SKILL_PATH,
```

</details>

**依据 5 · 源码核查**：[index.js:125-136](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/index.js#L125-L136)

依赖及真实注册

<details>
<summary>查看原文（12行）</summary>

```text
/** Cordis plugin name. */
export const name = 'wow-gongwen-writing'

/** Service this plugin needs before it mounts. */
export const inject = ['skills']

/**
 * Register the bundled skill provider.
 * @param ctx - host context carrying the skill registry.
 */
export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
```

</details>

#### 缺口

- 目标宿主匹配能力与实际模型采用概率未知
  **影响**：清单状态不可视为输出通过
  **进一步探讨**：用非敏感样例核对技能可见与调用行为

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 阶段化起草如何减少事实补写，为什么不能替代审签？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

技能材料要求先定文种和行文方向，再用匹配模板构造框架。常规场景先停住等确认；用户明确直接出稿或整理型任务只跳过大纲停顿。缺事实使用占位符，代拟措施和原文待核用不同标记，终稿另交版式核对与占位汇总。相对通用聊天提示，增量是角色、工序和未核项明确交接。这里的限制来自文字指引，程序仅加载正文，没有独立执行事实名录、制度有效期或机关审签。用公开材料检查模型是否遵循规则，内部及涉密内容由实际平台数据授权和单位流程决定。

#### 证据与依据

**依据 1 · 作者声明**：[SKILL.md:39-49](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/SKILL.md#L39-L49)

作者技能约束、正常及直接分支

<details>
<summary>查看原文（11行）</summary>

```text
## 贯穿全流程的三条硬规则

1. **行文规则冲突 → 直接纠正，不照办**。用户指定的结构违反行文规则（多头主送、上行文抄送下级、部门向下级政府发指令、报告夹带请示、对不相隶属机关用请示等）时：按合规方案直接写，在回复开头用一两句说明改了什么、依据哪条、给出替代路径（如"批复后另发通知告知各校"）。合规方案有两个以上时，以**保留用户原定发文机关和报送对象、改动最小**的方案为推荐方案成稿，其余方案各一句话列明；**不把违规写法列为可选项**。纠正引入的待办程序（报政府同意、会签）列为「印发前提」，放在占位符汇总最前。规则全文见 `references/xingwen-rules.md`。
2. **事实不杜撰**。凡已发生的事实——数据、成效、事件经过、问题表现、案例、文号、人名、日期——材料里没有就占位，用户要求"按常见情况编得像样点"也不编（理由一句话：上报数据失实，责任在报送单位和签发人），改为交付「取数清单 + 取不到就整句删 + 降级写法」。占位写法见下方「占位符约定」。
3. **不代替把关**。涉密、重大决策、对外表述，一律提示"须经本单位核稿人/保密审查终审"。

## 核心工作流

先选路径：
- **默认**：走 1→6，第 3 步出大纲后停下等确认。
- **直接出稿**：用户说"直接出成稿/来不及/不用大纲"，或属**整理型任务**（会议记录→纪要、旧稿改文种、要点已齐只需成文）时，**只跳过第 3 步**；1、2、4、5 照走，第 1 步的取舍与推定写成稿前的「起草说明」供用户否决。
```

</details>

**依据 2 · 作者声明**：[SKILL.md:52-65](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/SKILL.md#L52-L65)

取料、分类、大纲、复核与可选导出

<details>
<summary>查看原文（14行）</summary>

```text
1. **取料**：
   - 先通读用户已提供的一切材料（上级来文、旧稿、会议记录、要点清单）。
   - 四项要素——①文种 ②发文机关/主送机关/行文方向（上行/下行/平行）③事由与核心诉求 ④关键事实与数据（时间、地点、数字、依据文件、落款）——能从材料提取的直接提取并复述确认，不再提问。
   - 一次涉及多个文种（如"出一套材料"）：先列文件清单、排定顺序，逐件走流程，不混收多件的料。
   - 只对**影响骨架的未知项**（文种、行文方向、事由诉求、主送机关）提问，合并为一轮；文种、方向这类封闭问题给出推荐判断和理由、以选择题形式问，不开放式反问。用户已指定但违规的，不算未知项，按硬规则 1 处理。
   - 凡可用占位符解决的事实数据一律不问；一轮不超过 3～4 问，超过即回头检查是否混入了可占位项。
   - 相对时间（"年底""明年""下月"）按当前日期推定成具体年月，列入起草说明请用户核对。
   - **完成判据**：四项要素每一项都处于三种状态之一——①已从材料提取并复述 ②已列入唯一一轮提问 ③已按「占位符约定」占位——三态全覆盖才进入第 2 步。
2. **定文种与行文方向**：先按上方「文种速判表」定文种，再读 `references/wenzhong-handbook.md` 对应条目核对结构骨架与易错点，读 `references/xingwen-rules.md` 核对行文关系（谁能给谁发、主送抄送怎么排）。方向错是硬伤，先卡住。
3. **先出大纲/框架**：给出标题（发文机关+事由+文种）+ 分层骨架（每段一句话点明要写什么），**停下来等用户确认**。大纲骨架取自 `references/wenzhong-handbook.md` 对应文种的"结构骨架"。
4. **逐段填成稿**：确认后按骨架展开为完整正文，语言按 `references/style-and-diction.md`（政府口径文风、开头结尾套路、称谓用语、数字标点）；标题拟写、谋篇分条、素材化用按 `references/craft-principles.md`（标题技法、分条法则、种子例句——仿写不粘贴）；并对照 `references/negative-checklist.md` 自查雷区。
5. **版式与规则校验**：按 `references/format-gbt9704.md` 核对版式要素（标题、主送、发文字号、签发人、成文日期、附件说明、附注、版记、印章位等）与行文规则，输出一份「校验清单」随稿附上。
6. **导出 Word（按需）**：用户要 .docx 时，先读 `references/export-docx-notes.md`（命令、JSON 契约入口、字体层级、降级策略、导出后随稿提示，均以它为准），按其流程调 `scripts/export_docx.py` 产出 GB/T 9704 版式公文。

```

</details>

**依据 3 · 作者声明**：[SKILL.md:68-74](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/SKILL.md#L68-L74)

缺事实与代拟、待核对的不同口径

```text
### 占位符约定（防杜撰，全流程通用）

- `【待补：xx】`——缺失的**事实**（数字、文号、人名、日期、落款、事件经过、问题表现等），须由用户补齐后方可定稿。可带提示例：`【待补：原办理方式，如"企业线下跑多个部门"】`——引号里的例子只为说明该填什么，不是事实。
- `【示意·待核】`——起草者**代拟的设计性内容**：建议的时限、目标值、分工、表格栏目、参考量级，以及替用户拟的"下一步打算""工作措施"。**不得用于已发生的事实和成效数据**，上报类材料（报告、政务信息、汇报、总结）里的实绩一律用 `【待补】`。
- `【待核对原文】`——引用重要论述、上级文件表述拿不准时的标记，定稿前须对照原文核对。可以引入用户未提供、但确知存在的依据文件，名称后标本标记；文号拿不准一律 `【待补：文号】`，不凭记忆写。

除此三种外不用其他占位写法；宁可占位，绝不杜撰。用户给的概数、化名、拿不准的机构名称**照录**，在校验清单「须核实」一栏列出，不改成占位符。
```

**依据 4 · 作者声明**：[SKILL.md:98-104](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/SKILL.md#L98-L104)

交付复核栏目与终审边界

```text
- 走大纲流程时：先只给「标题 + 分层骨架」，明确请用户确认后再展开，不要一次冲到底。
- 出成稿时依次给：
  1. **起草说明**（有才写，不超过 5 条）：按硬规则 1 做的纠正、取舍与推定。
  2. **完整正文**：版式位置用行首标签 `▍版头` `▍标题` `▍主送` `▍正文` `▍附件说明` `▍出席` `▍署名` `▍附注` `▍附件`（附件正文）`▍版记` `▍报送栏`（信息、简报）标注，标签后接该要素内容；正文里的方括号 `【】` 只留给占位符（校验清单的栏目名不受此限）。
  3. **校验清单**：版式/行文规则/风险点逐条，另列「须核实」（用户所给但需核对的信息）。
  4. **占位符汇总**：先列「印发前提」（有才写），再三类分别列出，决定稿件能否成立的关键项标 ★ 排在最前；用户拿不到数据时，汇总写成取数清单（每项注明去哪取、取不到怎么删）。
- 涉密、重大决策、对外表述一律提示"须经本单位核稿人/保密审查终审"，不代替把关。
```

**依据 5 · 源码核查**：[index.js:109-121](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/index.js#L109-L121)

程序只返回正文与资源基准

<details>
<summary>查看原文（13行）</summary>

```text
  async get(_candidate, options) {
    const raw = await readFile(SKILL_PATH, { encoding: 'utf8', signal: options?.signal })
    const { description, content } = parseSkill(raw, SKILL_PATH)
    return {
      name: SKILL_NAME,
      description,
      invocation: INVOCATION,
      provider: PROVIDER_NAME,
      source: 'bundled',
      resourceBase: RESOURCE_BASE,
      content,
      path: SKILL_PATH,
    }
```

</details>

#### 缺口

- 模型按指引执行的可靠性与规则在目标机构的适用性未知
  **影响**：草稿存在事实、文种和流转上的人工复核负担
  **进一步探讨**：请有授权核稿人从非敏感材料盲审占位、引文和复核记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 导出器实际做什么，什么情况下仍要人工改版？

**研究主题**：效果与总成本、工程质量与复用

#### 完整回答

导出由独立 Python 脚本完成。程序接受 JSON 与输出路径，映射标题、主送、正文和附件等结构到 Office 文档。未知键给警告并略过，标题、署名等按提供字段渲染，输出文件成功只能说明构建和保存完成。字体缺失、替换、样式多页分页与红头实际排版仍需在目标 Word 检查。维护者承担导出环境、资料整理和审签时间，未测自动排版节时。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/export_docx.py:476-512](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/scripts/export_docx.py#L476-L512)

按字段绘制并警告未知键

<details>
<summary>查看原文（37行）</summary>

```text
def build(spec):
    fonts = dict(DEFAULT_FONTS); fonts.update(spec.get("fonts", {}))
    global LATIN_FONT
    LATIN_FONT = fonts["latin"]
    unknown = set(spec) - KNOWN_KEYS
    if unknown:
        warn("unknown key(s) %s ignored -- see the JSON contract in this script's docstring" % sorted(unknown))

    doc = Document()
    setup_page(doc, fonts, spec.get("page_number", True))
    has_header = build_header(doc, spec, fonts)

    if spec.get("title"):
        if has_header:
            blank(doc, 2)                     # 标题在红色分隔线下空二行
        render_title(doc, spec["title"], fonts)
    if spec.get("zhusong"):
        blank(doc)                            # 主送机关在标题下空一行
        p = new_para(doc, "justify")
        add_run(p, spec["zhusong"], fonts["body"])
    elif spec.get("title") or has_header:
        blank(doc)                            # 无主送（纪要、简报等）时正文前空一行

    render_blocks(doc, spec.get("body", []), fonts)
    render_fujian(doc, spec.get("fujian"), fonts)
    render_attendees(doc, spec, fonts)
    render_signoff(doc, spec, fonts)

    if spec.get("fuzhu"):
        p = new_para(doc, "justify", first_indent=2)
        add_run(p, spec["fuzhu"], fonts["body"])

    for att in spec.get("attachments", []):
        doc.add_paragraph().add_run().add_break(WD_BREAK.PAGE)
        p = new_para(doc, "left")             # "附件"及序号：黑体，版心左上第一行顶格
        add_run(p, att.get("label", "附件"), fonts["h1"])
        blank(doc)
```

</details>

**依据 2 · 源码核查**：[scripts/export_docx.py:546-571](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/scripts/export_docx.py#L546-L571)

独立命令消费规格并写输出

<details>
<summary>查看原文（26行）</summary>

```text
def main():
    ap = argparse.ArgumentParser(description="通用公文 → Word 导出器")
    ap.add_argument("spec", nargs="?", help="JSON 规格文件路径")
    ap.add_argument("-o", "--out", help="覆盖输出路径")
    ap.add_argument("--demo", metavar="PATH", help="写一份示例 JSON 到 PATH")
    args = ap.parse_args()

    if args.demo:
        with open(args.demo, "w", encoding="utf-8") as f:
            json.dump(DEMO, f, ensure_ascii=False, indent=2)
        print("DEMO written:", args.demo); return

    if not args.spec:
        ap.error("需要提供 JSON 规格文件（或用 --demo 生成示例）")

    with open(args.spec, "r", encoding="utf-8-sig") as f:   # 兼容 PowerShell 写出的带 BOM 文件
        spec = json.load(f)
    out = args.out or spec.get("output")
    if not out:
        ap.error("未指定输出路径（JSON 的 output 或 -o）")

    d = os.path.dirname(os.path.abspath(out))
    if d and not os.path.isdir(d):
        os.makedirs(d, exist_ok=True)
    build(spec).save(out)
    print("SAVED:", out)
```

</details>

**依据 3 · 作者声明**：[references/export-docx-notes.md:13-25](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/references/export-docx-notes.md#L13-L25)

字段核查与占位保留说明

<details>
<summary>查看原文（13行）</summary>

```text
- 脚本路径以本 skill 根目录为基准，从其他目录调用时写全路径。
- 输出 `SAVED:` 即成功；stderr 出现 `WARNING: unknown key(s)` 说明 JSON 写了契约外的字段名，改正后重跑。

## 编 JSON 的要点

- **版头**：`red_header`（发文机关标志）+ `wenhao`；上行文加 `signer`（只写姓名，脚本自动排成与发文字号同行、居右空一字）。简报/专报用 `brief_header` + `issue_no` + `issuer_left/right`。纪要用 `red_header: "××县人民政府常务会议纪要"` + `issue_no` + `issuer_left/right`。
- **标题**：超过一行（二号字每行约 20 字）时在 `title` 里用 `\n` 手动断行——按词意断、排成梯形或菱形，不把"经费""工作"之类词拆到两行。
- **正文块**：`h1/h2/h3` 与 `text` 同段时，标题末尾带句号（`"h1": "一、总体要求。"`）；独立成行的标题不带。
- **附件说明**：用 `fujian` 列表，只写名称；1 个不编号、多个自动编 `1.` `2.`，名称后的标点会被去掉。附件正文放 `attachments`，排在版记之前另起一页。
- **署名**：`seal` 缺省为 true（加盖印章的排法：日期右空四字、署名居中于日期之上，正文下留两行给印章）；纪要、以署名代章的文件设 `"seal": false`。
- **版记**：`chaosong`（或纪要/简报的 `fensong`）+ `yinfa_org` + `yinfa_date`，固定在最后一页版心底部；放不下时整块移到下一页。
- **纪要名单**：`chuxi` / `liexi` / `qingjia`，排在正文之后。
- 占位符 `【待补：…】` 原样写进 JSON，生成后仍保留在 docx 中，提示用户填定后方可发文。红头、标题、署名里的机关名称若是占位，随稿提示"补齐后改 JSON 重新导出"——直接在 Word 里改，红头压缩比例和标题断行不会跟着变。机关名称占位写成 `【待补：县名】人民政府`（县名含"县"字），不写成 `【待补：县名】县`。
```

</details>

**依据 4 · 作者声明**：[references/export-docx-notes.md:27-43](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/references/export-docx-notes.md#L27-L43)

作者字体缺省及替换边界

<details>
<summary>查看原文（17行）</summary>

```text
## 版式与字体缺省（GB/T 9704-2012）

A4，天头 37mm、订口 28mm，版心 156mm×225mm；文档网格每页 22 行、每行 28 字；页码四号宋体"— 1 —"，单页居右、双页居左。

| 要素 | 字体 | 字号 |
|---|---|---|
| 发文机关标志 | 方正小标宋简体（红，加粗，超宽自动横向压缩） | 约 40 磅 |
| 标题 | 方正小标宋简体（加粗） | 二号 |
| 一级标题 (h1) | 黑体 | 三号 |
| 二级标题 (h2) | 楷体_GB2312 | 三号 |
| 三级标题 (h3) | 仿宋_GB2312（加粗） | 三号 |
| 正文、附注、附件说明 | 仿宋_GB2312 | 三号 |
| 签发人姓名 | 楷体_GB2312 | 三号 |
| 版记（抄送、印发） | 仿宋_GB2312 | 四号 |
| 数字 / 西文（全部层级） | Times New Roman | 随所在层级 |

单位另有要求时在 JSON 的 `fonts` 里覆盖（数字/西文键名为 `latin`）；本机未装的字体 Word 会自动替换，不影响生成。
```

</details>

#### 缺口

- 未运行导出或跨 Word 环境渲染
  **影响**：凭文件扩展名无法判断真实版式
  **进一步探讨**：用批准的本机字体与公开用例检查每页输出

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 能否试用，什么实验会推翻建议？

**研究主题**：采用判断、新假设与验证

#### 完整回答

已有模板及核稿流程的团队，可先用公开纪要素材试做一次初稿。验收时对照原记录核实每个已发生事实，核对文种关系、占位和稿件打印版。发现无来源事实、组织口径不合或审批无法追踪，即停止推荐并回到原模板。未验证方向是让占位汇总伴随每条事实的材料索引，敏感项只用已有本地引用，在同题盲审中比较错引、漏填和核稿耗时。若人工回查更慢且未减少事实错误，就撤回。

#### 证据与依据

**依据 1 · 作者声明**：[SKILL.md:68-83](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/SKILL.md#L68-L83)

占位和修订流程可用作实验基线

<details>
<summary>查看原文（16行）</summary>

```text
### 占位符约定（防杜撰，全流程通用）

- `【待补：xx】`——缺失的**事实**（数字、文号、人名、日期、落款、事件经过、问题表现等），须由用户补齐后方可定稿。可带提示例：`【待补：原办理方式，如"企业线下跑多个部门"】`——引号里的例子只为说明该填什么，不是事实。
- `【示意·待核】`——起草者**代拟的设计性内容**：建议的时限、目标值、分工、表格栏目、参考量级，以及替用户拟的"下一步打算""工作措施"。**不得用于已发生的事实和成效数据**，上报类材料（报告、政务信息、汇报、总结）里的实绩一律用 `【待补】`。
- `【待核对原文】`——引用重要论述、上级文件表述拿不准时的标记，定稿前须对照原文核对。可以引入用户未提供、但确知存在的依据文件，名称后标本标记；文号拿不准一律 `【待补：文号】`，不凭记忆写。

除此三种外不用其他占位写法；宁可占位，绝不杜撰。用户给的概数、化名、拿不准的机构名称**照录**，在校验清单「须核实」一栏列出，不改成占位符。

### 改稿/润色分支（用户拿已有稿来时走这条，不走取料-大纲）

按 `references/craft-principles.md`「改稿七步与优先级」执行三遍式：
1. **诊断**：七步顺查（文种→主送→逻辑→事实→语言→格式→错字），按 **P0（事实/数据/文种方向/行文规则）→ P1（观点/结论/结构）→ P2（语言/格式/标点）** 分级，输出诊断表（级别｜原文｜问题｜改法），末尾列不超过 3 个待确认问题（带推荐选项），**停下等用户确认**改哪些。用户说"直接改/来不及/明天就要报"时不停：诊断表 + 修改稿一次交付，拿不准的处理方式按推荐项执行并在表中注明。
2. **修改**：按确认范围逐级改（P0 先行），逐段润色先开头、再主体、后结尾标题。
3. **通读复核**：前后口径一致，数据/人名/地名/日期/引文二次确认，成文日期与当前日期、报送时间是否对得上，照常附 `negative-checklist.md` 校验清单。改动处逐条说明改了什么、为什么。

改稿交付的顺序：开头一两句说明行文硬伤的纠正（硬规则 1）→ 诊断表（兼作逐条改动说明，不另写起草说明）→ 修改稿（用 ▍ 标签；拆出的请示等新增文件一并起草）→ 校验清单 → 占位符汇总。
```

</details>

**依据 2 · 作者声明**：[SKILL.md:98-104](https://github.com/onlyLT/wow-gongwen-writing/blob/afd9e464775f0fc216cec39fa879a411855abf75/SKILL.md#L98-L104)

出稿及审批边界

```text
- 走大纲流程时：先只给「标题 + 分层骨架」，明确请用户确认后再展开，不要一次冲到底。
- 出成稿时依次给：
  1. **起草说明**（有才写，不超过 5 条）：按硬规则 1 做的纠正、取舍与推定。
  2. **完整正文**：版式位置用行首标签 `▍版头` `▍标题` `▍主送` `▍正文` `▍附件说明` `▍出席` `▍署名` `▍附注` `▍附件`（附件正文）`▍版记` `▍报送栏`（信息、简报）标注，标签后接该要素内容；正文里的方括号 `【】` 只留给占位符（校验清单的栏目名不受此限）。
  3. **校验清单**：版式/行文规则/风险点逐条，另列「须核实」（用户所给但需核对的信息）。
  4. **占位符汇总**：先列「印发前提」（有才写），再三类分别列出，决定稿件能否成立的关键项标 ★ 排在最前；用户拿不到数据时，汇总写成取数清单（每项注明去哪取、取不到怎么删）。
- 涉密、重大决策、对外表述一律提示"须经本单位核稿人/保密审查终审"，不代替把关。
```

#### 缺口

- 没有实际保密流程、报告正确率与核稿耗时的数据
  **影响**：建议限低风险样例试用
  **进一步探讨**：对同一公开材料比较原模板、通用模型与技能

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
