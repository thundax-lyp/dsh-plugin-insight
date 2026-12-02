# Quantum Practices

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[572a24c](https://github.com/unitarylab/quantum-practices/tree/572a24c9b5c9787caec98810351f5cb17c82250e)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/unitarylab/quantum-practices)
<!-- END META -->

> **功能**：按自然语言查询随包提供的量子算法指引。

> **亮点**：自然语言交给 get，必要时 search 消歧；固定宿主入口注册量子查询工具。目录是包内资料，可供对照回答。 见 [Q01](#research-q01)。

> **主要限制**：自然语言排序使用名称、标识、说明和正文的词面匹配，按得分及标识排序；精确 get 按键读取。默认 brief，完整输出与简版受不同预算。这是文本检索，不会求解量子电路。 见 [Q02](#research-q02)。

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
  - [Q01 · 模型怎样取得算法指引？](#detail-section-11)
  - [Q02 · 搜索和精确定位如何区分？](#detail-section-12)
  - [Q03 · 运行需要外部计算环境吗？](#detail-section-13)
  - [Q04 · 怎样评估是否值得加入学习流程？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：学习者反复查量子算法概念和实现资料

手工浏览版本固定的算法指南

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 模型工具 | 量子算法条目查询。 | 外部库兼容性未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容 DSH tools 和随包条目 | 回手工浏览版本固定的算法指南 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 学习者反复查量子算法概念和实现资料 | 固定插件载入 | 
 | 对照 | 比较 VQE 和梯度等入门问题的条目命中率 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容 DSH tools 和随包条目 | 验收入口 | 实际时间未知 | 
 | 持续 | 自然语言排序使用名称、标识、说明和正文的词面匹配，按得分及标识排序；精确 get 按键读取。默认 brief，完整输出与简版受不同预算。这是文本检索，不会求解量子电路。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 手工浏览版本固定的算法指南 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 模型工具在内置目录中查找条目 | 未测节省时间 |

> **思考**：自然语言排序使用名称、标识、说明和正文的词面匹配，按得分及标识排序；精确 get 按键读取。默认 brief，完整输出与简版受不同预算。这是文本检索，不会求解量子电路。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：自然语言交给 get，必要时 search 消歧；固定宿主入口注册量子查询工具。目录是包内资料，可供对照回答。 见 [Q01](#research-q01)。

工具入口只有 tools 依赖，调用内置资料分派。源码显示这条路径只读检索，使用者仍需独立核对外部算法库的当前接口。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

自然语言排序使用名称、标识、说明和正文的词面匹配，按得分及标识排序；精确 get 按键读取。默认 brief，完整输出与简版受不同预算。这是文本检索，不会求解量子电路。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

正在重复查量子算法指南的学习者可观察该检索入口。比手工翻目录多按表达直接挑选简版或全文的过程。命中歧义或外部库版本不明时回人工指南。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/skill-store.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：比较 VQE 和梯度等入门问题的条目命中率

**分析版本**

- **仓库**：[unitarylab/quantum-practices](https://github.com/unitarylab/quantum-practices)
- **版本号**：0.1.0（[固定提交 572a24c](https://github.com/unitarylab/quantum-practices/tree/572a24c9b5c9787caec98810351f5cb17c82250e)）
- **版本日期**：2026-08-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较 VQE 和梯度等入门问题的条目命中率 见 [Q04](#research-q04)。

比较 VQE 和梯度等入门问题的条目命中率

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 67 | 17582 | — | — | 116834 |
| .js | source | 3 | 743 | 741 | 15 | — |
| .mjs | source | 2 | 430 | 339 | 3 | — |
| .ts | source | 4 | 850 | 770 | 15 | — |
| .ts | test | 3 | 205 | 170 | 0 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/unitarylab/quantum-practices/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：学习者反复查量子算法概念和实现资料能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型怎样取得算法指引？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

自然语言交给 get，必要时 search 消歧；固定宿主入口注册量子查询工具。目录是包内资料，可供对照回答。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:5-18](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/index.ts#L5-L18)

宿主注册与查询建议。

<details>
<summary>查看原文（14行）</summary>

```text
export const name = 'dsh-unitarylab-quantum-practices'
export const inject = ['tools'] as const

export function apply(ctx: Context): void {
  ctx.tools.register(defineTool({
    name: 'quantum_practices',
    description:
      'Quantum Algorithms Best Practices retrieval tool for quantum-computing questions. '
      + 'Use this whenever the user asks about quantum algorithms, simulators, HHL, QPE, QFT, Shor, VQE, QAOA, '
      + 'gradients, Hamiltonian simulation, Schrodingerization, or quantum error correction. '
      + 'For natural-language questions, call get with query set to the user request; use search only when you need '
      + 'to disambiguate multiple skills. The default get detail is brief to save tokens; request full only when '
      + 'implementation details or complete examples are needed. Do not ask the user to provide catalog ids. '
      + 'Read-only: no code execution, subprocess, network access, or file writes.',
```

</details>

**依据 2 · 源码核查**：[src/skill-store.ts:70-110](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/skill-store.ts#L70-L110)

内置条目及动作分派。

<details>
<summary>查看原文（41行）</summary>

```text
const catalog: QuantumSkillRecord[] = skills.map(skill => ({
  id: skill.id,
  name: skill.name,
  description: skill.description,
  content: skill.content
}))

const skillById: Map<string, QuantumSkillRecord> = new Map(catalog.map(skill => [skill.id, skill]))

export function executeQuantumSkill(args: QuantumSkillArgs): string {
  assertPlainObject(args)

  if (!VALID_ACTIONS.has(args.action)) {
    throw new Error('quantum_practices: action must be one of list, search, or get')
  }

  const limit = normalizeLimit(args.limit)

  if (args.action === 'list') {
    return renderSummaries('Quantum practice catalog', listSkills(limit), catalog.length)
  }

  if (args.action === 'search') {
    const query = normalizeQuery(args.query)
    return renderSummaries(
      `Quantum practice search results for "${query}"`,
      searchSkills(query, limit),
      catalog.length
    )
  }

  if (args.id !== undefined) {
    const id = normalizeId(args.id)
    return renderSkill(getSkillById(id), {
      detail: normalizeDetail(args.detail)
    })
  }

  const query = normalizeQuery(args.query, 'get')
  return renderSkill(getSkillByQuery(query), {
    detail: normalizeDetail(args.detail),
```

</details>

#### 缺口

- 回答相关性未测
  **影响**：手工版本固定指南
  **进一步探讨**：能用描述召回正确条目

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 搜索和精确定位如何区分？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

自然语言排序使用名称、标识、说明和正文的词面匹配，按得分及标识排序；精确 get 按键读取。默认 brief，完整输出与简版受不同预算。这是文本检索，不会求解量子电路。

#### 证据与依据

**依据 1 · 源码核查**：[src/skill-store.ts:24-30](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/skill-store.ts#L24-L30)

简版和完整版预算。

```text
export const MAX_QUERY_CHARS = 256
export const MAX_ID_CHARS = 256
export const MAX_LIMIT = 20
export const DEFAULT_LIMIT = 10
export const MAX_BRIEF_OUTPUT_CHARS = 12_000
export const MAX_FULL_OUTPUT_CHARS = 40_000
export const MAX_OUTPUT_CHARS = MAX_FULL_OUTPUT_CHARS
```

**依据 2 · 源码核查**：[src/skill-store.ts:115-148](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/skill-store.ts#L115-L148)

数量限制和选取。

<details>
<summary>查看原文（34行）</summary>

```text
export function listSkills(limit = DEFAULT_LIMIT): QuantumSkillSummary[] {
  const normalizedLimit = normalizeLimit(limit)
  return catalog.slice(0, normalizedLimit).map(toSummary)
}

export function searchSkills(query: string, limit = DEFAULT_LIMIT): QuantumSkillSummary[] {
  const normalizedQuery = normalizeQuery(query)
  const normalizedLimit = normalizeLimit(limit)

  return rankSkills(normalizedQuery)
    .slice(0, normalizedLimit)
    .map(result => toSummary(result.skill))
}

export function getSkillById(id: string): QuantumSkillRecord {
  const normalizedId = normalizeId(id)
  const skill = skillById.get(normalizedId)

  if (!skill) {
    throw new Error(`quantum_practices: unknown skill id "${normalizedId}"`)
  }

  return skill
}

export function getSkillByQuery(query: string): QuantumSkillRecord {
  const normalizedQuery = normalizeQuery(query, 'get')
  const [match] = rankSkills(normalizedQuery)

  if (!match) {
    throw new Error(`quantum_practices: no skill matched query "${normalizedQuery}"`)
  }

  return match.skill
```

</details>

**依据 3 · 源码核查**：[src/skill-store.ts:223-255](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/skill-store.ts#L223-L255)

词面得分与排序。

<details>
<summary>查看原文（33行）</summary>

```text
function rankSkills(query: string): { skill: QuantumSkillRecord, score: number }[] {
  const queryLower = query.toLowerCase()
  const terms = queryLower
    .split(/[^a-z0-9]+/)
    .filter(term => term.length > 1 && !STOP_TERMS.has(term))

  return catalog
    .map(skill => ({ skill, score: scoreSkill(skill, queryLower, terms) }))
    .filter(result => result.score > 0)
    .sort((a, b) => b.score - a.score || a.skill.id.localeCompare(b.skill.id))
}

function scoreSkill(skill: QuantumSkillRecord, query: string, terms: string[]): number {
  let score = 0
  const name = skill.name.toLowerCase()
  const id = skill.id.toLowerCase()
  const idSegments = id.split('/')
  const description = skill.description.toLowerCase()
  const content = skill.content.toLowerCase()

  if (name === query || id === query) score += 100
  if (name.includes(query)) score += 40
  if (id.includes(query)) score += 35
  if (description.includes(query)) score += 20
  if (content.includes(query)) score += 5

  for (const term of terms) {
    if (name === term || idSegments.includes(term)) score += 80
    if (name.includes(term)) score += 12
    if (id.includes(term)) score += 10
    if (description.includes(term)) score += 6
    if (content.includes(term)) score += 1
  }
```

</details>

#### 缺口

- 语义近似和准确率未知
  **影响**：直接看相应指南正文
  **进一步探讨**：用同题对照歧义输出

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 运行需要外部计算环境吗？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

工具入口只有 tools 依赖，调用内置资料分派。源码显示这条路径只读检索，使用者仍需独立核对外部算法库的当前接口。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:5-9](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/index.ts#L5-L9)

宿主依赖。

```text
export const name = 'dsh-unitarylab-quantum-practices'
export const inject = ['tools'] as const

export function apply(ctx: Context): void {
  ctx.tools.register(defineTool({
```

**依据 2 · 源码核查**：[src/index.ts:44-52](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/index.ts#L44-L52)

输出为文本，调用检索。

```text
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [
        { type: 'text', text: value }
      ]
    },
    execute: async args => executeQuantumSkill(args),
    timeoutMs: 1000
  }))
```

**依据 3 · 源码核查**：[src/skill-store.ts:70-110](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/skill-store.ts#L70-L110)

预生成资料及纯文本派发。

<details>
<summary>查看原文（41行）</summary>

```text
const catalog: QuantumSkillRecord[] = skills.map(skill => ({
  id: skill.id,
  name: skill.name,
  description: skill.description,
  content: skill.content
}))

const skillById: Map<string, QuantumSkillRecord> = new Map(catalog.map(skill => [skill.id, skill]))

export function executeQuantumSkill(args: QuantumSkillArgs): string {
  assertPlainObject(args)

  if (!VALID_ACTIONS.has(args.action)) {
    throw new Error('quantum_practices: action must be one of list, search, or get')
  }

  const limit = normalizeLimit(args.limit)

  if (args.action === 'list') {
    return renderSummaries('Quantum practice catalog', listSkills(limit), catalog.length)
  }

  if (args.action === 'search') {
    const query = normalizeQuery(args.query)
    return renderSummaries(
      `Quantum practice search results for "${query}"`,
      searchSkills(query, limit),
      catalog.length
    )
  }

  if (args.id !== undefined) {
    const id = normalizeId(args.id)
    return renderSkill(getSkillById(id), {
      detail: normalizeDetail(args.detail)
    })
  }

  const query = normalizeQuery(args.query, 'get')
  return renderSkill(getSkillByQuery(query), {
    detail: normalizeDetail(args.detail),
```

</details>

#### 缺口

- 外部库兼容性未知
  **影响**：回固定出版资料
  **进一步探讨**：确认用的是哪版项目目录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样评估是否值得加入学习流程？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用相同的非密码学入门算法问题对照固定目录，记录正确条目、相关性、歧义和额外确认次数。路由到错误条目就返回人工指南。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:19-42](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/index.ts#L19-L42)

用户问题可对应参数和结果容量。

<details>
<summary>查看原文（24行）</summary>

```text
    parameters: {
      action: {
        type: 'string',
        required: true,
        enum: ['list', 'search', 'get'],
        description: 'Operation to perform. Use get for most natural user questions; use search for disambiguation; use list for broad discovery.'
      },
      query: {
        type: 'string',
        description: 'Natural-language skill query. Required for search and accepted by get when id is unknown. Maximum 256 characters.'
      },
      id: {
        type: 'string',
        description: 'Exact catalog id for get when already known. Example: algorithms/linear-systems/hhl. Do not ask users for ids.'
      },
      detail: {
        type: 'string',
        enum: ['brief', 'full'],
        description: 'Output detail for get. Defaults to brief to save tokens; use full only for complete skill text or implementation detail.'
      },
      limit: {
        type: 'number',
        description: 'Maximum list or search results to return. Integer from 1 to 20.'
      }
```

</details>

**依据 2 · 源码核查**：[src/skill-store.ts:120-148](https://github.com/unitarylab/quantum-practices/blob/572a24c9b5c9787caec98810351f5cb17c82250e/src/skill-store.ts#L120-L148)

匹配和无结果路径。

<details>
<summary>查看原文（29行）</summary>

```text
export function searchSkills(query: string, limit = DEFAULT_LIMIT): QuantumSkillSummary[] {
  const normalizedQuery = normalizeQuery(query)
  const normalizedLimit = normalizeLimit(limit)

  return rankSkills(normalizedQuery)
    .slice(0, normalizedLimit)
    .map(result => toSummary(result.skill))
}

export function getSkillById(id: string): QuantumSkillRecord {
  const normalizedId = normalizeId(id)
  const skill = skillById.get(normalizedId)

  if (!skill) {
    throw new Error(`quantum_practices: unknown skill id "${normalizedId}"`)
  }

  return skill
}

export function getSkillByQuery(query: string): QuantumSkillRecord {
  const normalizedQuery = normalizeQuery(query, 'get')
  const [match] = rankSkills(normalizedQuery)

  if (!match) {
    throw new Error(`quantum_practices: no skill matched query "${normalizedQuery}"`)
  }

  return match.skill
```

</details>

#### 缺口

- 未测节省时间
  **影响**：用固定文档查阅
  **进一步探讨**：比较 VQE 和梯度等入门问题的条目命中率

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
