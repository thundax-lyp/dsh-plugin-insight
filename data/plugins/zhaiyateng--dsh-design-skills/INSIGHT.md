# DSH 设计风格技能包

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7412727](https://github.com/zhaiyateng/dsh-design-skills/tree/741272753c257c9b48fb60b015b4ecdb438d86e3)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhaiyateng/dsh-design-skills)
<!-- END META -->

> **功能**：在 DSH Profile 装入可按需调用的页面设计初稿技能。

> **亮点**：把可复用专题规则接入宿主并可按需查看。[Q01](#research-q01)

> **主要限制**：发现成功和模型正确执行规则需要分别核对。[Q02](#research-q02)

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
  - [Q01 · 技能给页面设计初稿提供哪些可复用输入？](#detail-section-11)
  - [Q02 · 宿主怎样发现、读取和校验技能？](#detail-section-12)
  - [Q03 · 怎样判断是否值得采用与退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常用 DSH 制作页面初稿的前端开发者可在已有助手中使用专题规则。

把设计指南直接写入项目，使用原组件库。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 专题 Skill | 页面设计初稿规则 | 需要安装宿主提供者 |
| 相对资源 | 按技能目录读取参考资料 | 遵循包内目录 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 技能注册器 | 必需 | 发现与读取 | 回项目原流程 |
| 包内技能文件 | 必需 | 读取内容 | 发现可能失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 挂载 | 在临时 Profile 装组件 | 确认技能可见 |
| 验证 | 取同一输入与人工基线 | 核对输出及用时 |
| 退出 | 撤组件挂载 | 原工作流可用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 模型 token | 安装和复核 | 未实测 |
| 持续 | 原模型调用 | 人工审查 | 收益需对照 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 复用 | 固定包提供专题规则 | 未量化效果 |
| 撤回 | 独立挂载 | 宿主状态需核查 |

> **思考**：发现成功和模型正确执行规则需要分别核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把可复用专题规则接入宿主并可按需查看。[Q01](#research-q01)

启动会同步检查技能目录，并在 list/get 重新读盘。frontmatter 缺字段、非法名称和重名会抛错；候选向宿主传资源目录和调用策略。风格文本中的 whenToUse 没有被候选投影。

<a id="detail-section-5"></a>

### 1.4 主要限制

发现成功和模型正确执行规则需要分别核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

以同一设计简报对照项目现有 token 和包内风格，查看布局、键盘焦点、小屏及品牌一致性。登记候选安装、审查和返工时间。出现较大偏差时撤试用 Profile 挂载，回归项目原设计规范。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定文件和注册调用，未运行宿主。

- 已检查：作者 README、包清单、源码路径 package.json、skills/dark-saas/SKILL.md、index.js、cordis.patch.yml 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核固定代码、补丁和代表性 skill。
- 下一步：以同一设计简报对照项目现有 token 和包内风格，查看布局、键盘焦点、小屏及品牌一致性。登记候选安装、审查和返工时间。出现较大偏差时撤试用 Profile 挂载，回归项目原设计规范。

**分析版本**

- **仓库**：[zhaiyateng/dsh-design-skills](https://github.com/zhaiyateng/dsh-design-skills)
- **版本号**：0.1.0（[固定提交 7412727](https://github.com/zhaiyateng/dsh-design-skills/tree/741272753c257c9b48fb60b015b4ecdb438d86e3)）
- **版本日期**：2026-08-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同输入对照，可测实际输出与人工复核时间。[Q03](#research-q03)

以同一设计简报对照项目现有 token 和包内风格，查看布局、键盘焦点、小屏及品牌一致性。登记候选安装、审查和返工时间。出现较大偏差时撤试用 Profile 挂载，回归项目原设计规范。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 1202 | — | — | 11890 |
| .js | source | 1 | 191 | 147 | 31 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/zhaiyateng/dsh-design-skills/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/zhaiyateng/dsh-design-skills/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：检查DSH 设计风格技能包的宿主接线与页面设计初稿增量。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 技能给页面设计初稿提供哪些可复用输入？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

深色 SaaS 技能附颜色、字体与组件层次说明。适合反复试原型或明确风格的前端团队，项目已有组件库时先沿用库的 token，避免不同风格规则冲突。内容给模型可复用起点，页面质量和无障碍需要独立检查。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dark-saas/SKILL.md:2-18](https://github.com/zhaiyateng/dsh-design-skills/blob/741272753c257c9b48fb60b015b4ecdb438d86e3/skills/dark-saas/SKILL.md#L2-L18)

用实际技能内容核对工作针对性。

<details>
<summary>查看原文（17行）</summary>

```text
name: dark-saas
description: 深色 SaaS 产品界面风格（Linear 式）：近黑画布、浅灰文字、单一高饱和强调色、炭黑面板 + hairline 描边、自定义无衬线字体与负字距标题。适合开发者工具、数据看板、AI 产品官网与后台。Use when the user asks for a dark, premium SaaS / developer-tool aesthetic, "Linear style", "Linear-like", or a dark dashboard/product landing page.
whenToUse: 用户想要深色科技感、开发者工具、SaaS 后台、数据密集型产品界面，或明确提到 Linear / 深色 SaaS 风格时
---

# 深色 SaaS 风格（Dark SaaS / Linear-inspired）

> 风格参考来源见仓库根 `THIRD_PARTY_NOTICES.md`（VoltAgent/awesome-design-md, MIT）。
> 完整设计 token 见 `references/dark-saas-tokens.md`。

## 设计总原则

1. **近黑画布，不是纯黑**：画布用 `#010102` 这类带一点蓝黑的近黑色，纯黑 `#000000` 会让界面发闷。
2. **一个强调色**：全站只允许一个高饱和强调色（如 `#5e6ad2` 薰衣草蓝），只出现在品牌标记、焦点环、主要 CTA——**绝不做装饰性点缀**。
3. **层级靠表面色，不靠边框阴影**：用逐级提亮的炭黑面板（surface-1 → surface-4）区分层级，hairline（`1px` 细线）做分隔，**避免大面积投影**。
4. **文字是主角**：浅灰文字分级（ink / ink-muted / ink-subtle），正文至少 400 字重、13-14px；标题 500-600 字重 + 负字距。
5. **排版密度偏技术文档**：紧凑、信息密集，像"软件工程的说明书"，而不是营销页的松散留白。
```

</details>

#### 缺口

- 真实质量增益未知
  **影响**：提示可能与项目规则冲突
  **进一步探讨**：比较相同输入下的实际决策与复核时间

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主怎样发现、读取和校验技能？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

启动会同步检查技能目录，并在 list/get 重新读盘。frontmatter 缺字段、非法名称和重名会抛错；候选向宿主传资源目录和调用策略。风格文本中的 whenToUse 没有被候选投影。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:28-47](https://github.com/zhaiyateng/dsh-design-skills/blob/741272753c257c9b48fb60b015b4ecdb438d86e3/index.js#L28-L47)

注册与查询入口。

<details>
<summary>查看原文（20行）</summary>

```text
export function apply(ctx) {
  // Fail loudly at mount time rather than serving an empty catalog later.
  if (loadSkillsSync().length === 0) {
    throw new Error(`dsh-design-skills: no SKILL.md bundles found under ${SKILLS_ROOT}`)
  }
  ctx.skills.registerProvider(() => ({
    name: PROVIDER_NAME,
    async list(options) {
      options?.signal?.throwIfAborted()
      const listed = await loadSkills(options?.signal)
      options?.signal?.throwIfAborted()
      return listed.map(toCandidate)
    },
    async get(candidate, options) {
      options?.signal?.throwIfAborted()
      const listed = await loadSkills(options?.signal)
      const skill = listed.find(entry => entry.name === candidate.name)
      return skill === undefined ? undefined : toDefinition(skill)
    },
  }))
```

</details>

**依据 2 · 源码核查**：[index.js:87-126](https://github.com/zhaiyateng/dsh-design-skills/blob/741272753c257c9b48fb60b015b4ecdb438d86e3/index.js#L87-L126)

发现或校验分支。

<details>
<summary>查看原文（40行）</summary>

```text
function parseSkill(raw, directory, skillFile) {
  const parsed = parseFrontmatter(raw)
  if (parsed === undefined) {
    throw new Error(`dsh-design-skills: ${skillFile} is missing YAML frontmatter`)
  }
  const skillName = stringField(parsed.data, 'name')
  const description = stringField(parsed.data, 'description')
  if (skillName === undefined || description === undefined) {
    throw new Error(`dsh-design-skills: ${skillFile} frontmatter requires name and description`)
  }
  if (!SKILL_NAME.test(skillName)) {
    throw new Error(`dsh-design-skills: invalid skill name "${skillName}"`)
  }
  return {
    name: skillName,
    description,
    // Same frontmatter keys the shipped local provider reads; both default to true.
    invocation: {
      modelInvocable: parsed.data['disable-model-invocation'] !== true,
      userInvocable: parsed.data['user-invocable'] !== false,
    },
    provider: PROVIDER_NAME,
    source: 'bundled',
    resourceBase: { kind: 'directory', path: directory },
    rank: BUNDLED_SKILL_RANK,
    locator: skillFile,
    path: skillFile,
    content: parsed.body.trim(),
  }
}

function sortSkills(skills) {
  const names = new Set()
  for (const skill of skills) {
    if (names.has(skill.name)) {
      throw new Error(`dsh-design-skills: duplicate skill name "${skill.name}"`)
    }
    names.add(skill.name)
  }
  return [...skills].sort((left, right) => left.name.localeCompare(right.name))
```

</details>

**依据 3 · 源码核查**：[index.js:129-153](https://github.com/zhaiyateng/dsh-design-skills/blob/741272753c257c9b48fb60b015b4ecdb438d86e3/index.js#L129-L153)

对宿主输出的资源或调用信息。

<details>
<summary>查看原文（25行）</summary>

```text
function toCandidate(skill) {
  return {
    name: skill.name,
    description: skill.description,
    invocation: skill.invocation,
    provider: skill.provider,
    source: skill.source,
    resourceBase: skill.resourceBase,
    rank: skill.rank,
    locator: skill.locator,
    path: skill.path,
  }
}

function toDefinition(skill) {
  return {
    name: skill.name,
    description: skill.description,
    invocation: skill.invocation,
    provider: skill.provider,
    source: skill.source,
    resourceBase: skill.resourceBase,
    path: skill.path,
    content: skill.content,
  }
```

</details>

#### 缺口

- 宿主版本和同名覆盖未实测
  **影响**：实际可见性取决于宿主注册
  **进一步探讨**：用独立 Profile 查包内名与项目重名时的结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断是否值得采用与退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

以同一设计简报对照项目现有 token 和包内风格，查看布局、键盘焦点、小屏及品牌一致性。登记候选安装、审查和返工时间。出现较大偏差时撤试用 Profile 挂载，回归项目原设计规范。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/zhaiyateng/dsh-design-skills/blob/741272753c257c9b48fb60b015b4ecdb438d86e3/cordis.patch.yml#L4-L6)

独立挂载行。

```text
- insert:
    - id: dsh-design-skills
      name: dsh-design-skills
```

**依据 2 · 源码核查**：[skills/dark-saas/SKILL.md:7-18](https://github.com/zhaiyateng/dsh-design-skills/blob/741272753c257c9b48fb60b015b4ecdb438d86e3/skills/dark-saas/SKILL.md#L7-L18)

抽取可对照的实际技能规则。

<details>
<summary>查看原文（12行）</summary>

```text
# 深色 SaaS 风格（Dark SaaS / Linear-inspired）

> 风格参考来源见仓库根 `THIRD_PARTY_NOTICES.md`（VoltAgent/awesome-design-md, MIT）。
> 完整设计 token 见 `references/dark-saas-tokens.md`。

## 设计总原则

1. **近黑画布，不是纯黑**：画布用 `#010102` 这类带一点蓝黑的近黑色，纯黑 `#000000` 会让界面发闷。
2. **一个强调色**：全站只允许一个高饱和强调色（如 `#5e6ad2` 薰衣草蓝），只出现在品牌标记、焦点环、主要 CTA——**绝不做装饰性点缀**。
3. **层级靠表面色，不靠边框阴影**：用逐级提亮的炭黑面板（surface-1 → surface-4）区分层级，hairline（`1px` 细线）做分隔，**避免大面积投影**。
4. **文字是主角**：浅灰文字分级（ink / ink-muted / ink-subtle），正文至少 400 字重、13-14px；标题 500-600 字重 + 负字距。
5. **排版密度偏技术文档**：紧凑、信息密集，像"软件工程的说明书"，而不是营销页的松散留白。
```

</details>

#### 缺口

- 同任务质量和用时未量化
  **影响**：承担人工复核
  **进一步探讨**：记录各项通过率和后续修改时间

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
