# DeepSeek-Ducktor

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[c276ed0](https://github.com/HKUSTDial/DeepSeek-Ducktor/tree/c276ed0f066207e94ad52d89c7f270a934643815)

<!-- BEGIN META -->
[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HKUSTDial/DeepSeek-Ducktor) [![npm 30d 701](https://img.shields.io/static/v1?label=npm+30d&message=701&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-ducktor) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-ducktor)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供科研复盘技能、文稿编辑前检查，以及展示决策、笔记和核对事项的侧栏。

> **亮点**：[Q01](#research-q01) 宿主侧栏连接报告与工作区。[Q02](#research-q02) 首次编辑前返回提醒，使模型再编辑时有机会显式处理未决定的取舍。

> **主要限制**：[Q02](#research-q02) 检查点只覆盖指定调用类型，后续写入无需通过事实校验。[Q03](#research-q03) 面板和检查点可以独立降级。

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
  - [Q01 · 科研初学者在 DSH 中修一段结果表述时，Ducktor 增加了哪一步？](#detail-section-11)
  - [Q02 · 一次改稿被挡下后，检查点实际保证什么？](#detail-section-12)
  - [Q03 · 侧栏、项目与历史上下文各用什么依赖？](#detail-section-13)
  - [Q04 · 什么时候值得试用，怎样判断它帮助了研究者而非增加重试？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：早期研究者修改带数据与引文的文稿，需要保留谁做决定和原始证据。

用 DSH 照已有项目规则改稿，并手工维护参考文献及研究决策日志。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 复盘技能 | 查证据并记录决策 | 模型和原始材料 |
| 编辑提醒 | 拦截一次涵盖调用 | 启用且路径符合 |
| 侧栏 | 读项目决策与卡片 | 宿主工作区读取 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、skills、agents | 是 | 注册技能和会话钩子 | 手工核对 |
| 适用上游版本和工作目录 | 检查点需要 | 发现文稿操作 | 降级或放行 |
| 宿主 Web 服务 | 侧栏需要 | 读取项目记录 | 直接查看文件 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选择可回滚草稿 | 记录原始数据和定稿权限 |
| 改稿 | 检查是否保留证据及决定 | 回看来源和实际写入 |
| 退出 | 关闭项目模式 | 保留手工复盘 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 面板无独立模型费用 | 设置模式、找代表样例 | 安装未测 |
| 持续 | 上下文、重试与模型生成 | 人工核对引用和决定 | 真实费用未知 |
| 恢复 | 可能再次生成 | 关闭模式并复核文件 | 卸载未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 定位依据 | 记录和阅览接口存在 | 真实引用正确率 |
| 编辑提醒 | 覆盖调用需要重试 | 减少误改的比例 |

> **思考**：[Q02](#research-q02) 检查点只覆盖指定调用类型，后续写入无需通过事实校验。[Q03](#research-q03) 面板和检查点可以独立降级。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 宿主侧栏连接报告与工作区。[Q02](#research-q02) 首次编辑前返回提醒，使模型再编辑时有机会显式处理未决定的取舍。

[Q02](#research-q02) 按轮次和步骤判断检查触发。[Q03](#research-q03) 面板与规则路径独立降级。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 检查点只覆盖指定调用类型，后续写入无需通过事实校验。[Q03](#research-q03) 面板和检查点可以独立降级。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在一份小草稿先试手动复盘，再决定是否启用持续模式。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持注册、会话指导和条件编辑检查；当前版本的模型遵从与训练价值未实测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、client/client.js、duck/skills/duck-learn/SKILL.md、lib/duck.js、lib/checkpoint.js、README.md、tests/checkpoint.test.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件、随包规则、检查点和 Web 侧栏。未执行宿主或模型。
- 下一步：[Q04](#research-q04) 比较引用准确、决策归属、重试和人工复核时间。

**分析版本**

- **仓库**：[HKUSTDial/DeepSeek-Ducktor](https://github.com/HKUSTDial/DeepSeek-Ducktor)
- **版本号**：0.2.4（[固定提交 c276ed0](https://github.com/HKUSTDial/DeepSeek-Ducktor/tree/c276ed0f066207e94ad52d89c7f270a934643815)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 测量首次改稿前检查是否减少擅自决定与错误引用，以及是否增加无必要的重试。

[Q04](#research-q04) 比较引用准确、决策归属、重试和人工复核时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 6 | 1677 | 1226 | 348 | — |
| .md | source | 195 | 21286 | — | — | 298891 |
| .mjs | source | 3 | 199 | 162 | 27 | — |
| .mjs | test | 8 | 1124 | 982 | 94 | — |
| .md | example | 12 | 390 | — | — | 7137 |
| .cjs | test | 4 | 1270 | 952 | 273 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/HKUSTDial/DeepSeek-Ducktor/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/HKUSTDial/DeepSeek-Ducktor/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/HKUSTDial/DeepSeek-Ducktor/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：早期研究者用 DSH 修改科研文稿时，Ducktor 如何让关键选择和证据能够审阅？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 科研初学者在 DSH 中修一段结果表述时，Ducktor 增加了哪一步？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

研究者想检查模型修改的论断是否有来源，以及关键取舍到底由谁确定。原本可用 DSH 提示和手工研究日志，平常在论文、聊天和链接间核对。合格结果是能指出原始数据、解释理由并区分学生的决定与 AI 建议。固定根包把 Ducktor 的上游指令、卡片和可选项目规则注册为一组 DSH Skill。文稿复盘指令要求先回原文，不从摘要推具体数字，并把出处及决策记录留在普通文件中，方便后续检查。

新增加的是 DSH 和上游方法的联动：Host 读取随包或指定版本的技能，给会话提供开场指令，还把经验卡交给 Web；右侧独立界面注册到宿主并读工作区。由模型和用户决定引用是否正确及能否形成研究训练；上游经验卡并非新生成证据。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-28](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/package.json#L1-L28)

固定根名和分发。

<details>
<summary>查看原文（28行）</summary>

```text
{
  "name": "deepseek-ducktor",
  "version": "0.2.4",
  "description": "Ducktor, the research mentor that explains why, as a native DeepSeek Harness plugin.",
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client/client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.png",
    "./package.json": "./package.json"
  },
  "files": [
    "index.js",
    "lib/",
    "client/",
    "mentor/",
    "cordis.patch.yml",
    "locale/*.json",
    "docs/",
    "icon.png",
    "duck/",
    "duck.lock.json",
    "LICENSE",
    "README.md"
  ],
  "engines": {
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/cordis.patch.yml#L1-L5)

插件实际挂载。

```text
# One Host row. It uses the skill registry and the agent registry, which every shipped
# dsh profile mounts on the Host, so no agent preset needs to change.
- insert:
    - id: deepseek-ducktor
      name: deepseek-ducktor
```

**依据 3 · 源码核查**：[index.js:90-114](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/index.js#L90-L114)

源 Skill 读取、宿主注册和经验卡出口。

<details>
<summary>查看原文（25行）</summary>

```text
  const root = resolveDuckRoot(config.duckRoot)
  // Every dsh launcher, Desktop's included, names a file inside its own dsh package here.
  const anchors = [ctx.get('profileContext')?.installAnchor, process.argv[1]]
  const { BUNDLED_SKILL_RANK } = await hostImport('@deepseek-ai/dsh-skill', anchors)
  // dsh-llm is a peer of dsh-skill, so it sits next to wherever dsh-skill was found.
  const { createUserMessage } = await hostImport('@deepseek-ai/dsh-llm',
    [...anchors.map(anchor => resolveFrom(anchor, '@deepseek-ai/dsh-skill')), ...anchors])
  const candidates = duckSkills(root, BUNDLED_SKILL_RANK)
  ctx.skills.registerProvider(() => ({
    name: PROVIDER,
    list: () => Promise.resolve(candidates),
    async get(candidate, options) {
      const { rank: _rank, locator, ...summary } = candidate
      const raw = await readFile(locator, { encoding: 'utf8', signal: options.signal })
      const { meta, content } = parseSkill(raw, locator)
      if (meta.name !== candidate.name) return undefined
      return { ...summary, content }
    },
  }))
  // The Ducktor sidebar tab (client/client.js) shows the experience cards; only the Web GUI's page
  // server emits this event, so other profiles skip it.
  const cards = readCards([join(root, 'cards'), MENTOR_CARDS])
  ctx.on('webserver/index-inject', (table) => {
    table.push({ kind: 'global', name: '__DEEPSEEK_DUCKTOR__', value: { cards } })
  })
```

</details>

**依据 4 · 源码核查**：[client/client.js:457-473](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/client/client.js#L457-L473)

实际 Web 侧栏。

<details>
<summary>查看原文（17行）</summary>

```text
module.exports = {
  name: 'deepseek-ducktor',
  inject: ['slots', 'sidebarRightTabs', 'remote', 'remote.workspaceFiles'],
  apply(ctx) {
    ctx.effect(installStyle, 'deepseek-ducktor: style')
    ctx.effect(() => ctx.sidebarRightTabs.register({
      id: TAB_ID,
      kind: TAB_KIND,
      keepMounted: false,
      title: () => 'Ducktor',
      guide: [{ id: 'duck', order: 40, title: () => 'Ducktor', description: () => 'AI 替你定了什么、能带走的原则、该你核对的' }],
    }), 'deepseek-ducktor: tab type')
    const Body = makeBody(createReader(ctx.remote))
    ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register(
      { name: 'sidebar.right.pane.tab', key: TAB_ID },
      Body,
    )), 'deepseek-ducktor: tab body')
```

</details>

**依据 5 · 源码核查**：[duck/skills/duck-learn/SKILL.md:24-33](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/duck/skills/duck-learn/SKILL.md#L24-L33)

阶段复盘要求检查来源与决定。

<details>
<summary>查看原文（10行）</summary>

```text
### 每次都照做
- 用学生的语言。学生写英文，所有输出（回复、菜单、决策行、写进 .duck/ 的文字）都用英文，卡片译过去；学生写中文，原技能模板里的英文标题和术语也译成中文，术语第一次出现时括号里留原词。学生这次还没写过话（只敲了命令），照 .duck/ 和学生笔记的语言说，论文和 README 不算，看不出来用中文。
- 说学生稿子里有没有某样东西，说里面的数字、比较对象、表号、行号，或者说某篇论文做了什么，先回原文核对。只读过摘要的写明「摘要级」，可以转述，但不凭它定轻重、不凭它说某个方向没人做；论文的数字、比较对象和表号只从正文取。只看过标题的，或者凭记忆说的（题项数、年份、结论的方向这类），标「待核」；从别人的参考文献里转来的，标「转引」。引用论文写全名，带编号或链接。转述前面的结论，原来的限定语（只查到、摘要级、转引、待核）一起带上；写进学生要交出去的稿子、幻灯片和开题报告时也一样。
- 学生的话有两种读法时，先问是哪种，不按一种读法去纠正学生。学生反驳你的判断时，只有学生给了新事实，或者你回原文发现自己看错了，才改判；你自己改判也一样，并说清前后两个判断和为什么改。只是时间紧、不想做，判断不改口。学生要照自己的意思改稿（删一句说明、留一个词、把结论写强这类），这一轮就照改，记「你定」，在回复里讲一次这样改的后果；你想到的补救列给学生，点头再做。
- 要问学生的放在回复最后（引用块之后），单独一段。问的事会改变后面的做法，问完就停，等学生回答；要改稿的，不靠答案的部分先改完。问题要写进回复：只写进 .duck/ 的文件，学生看不到。顺着学生已经要的事往下做的小步骤，直接做，不问「要不要我……」；小步骤不包括改学生这一轮没点到的句子。
- 写 .duck/ 用文件编辑工具（Claude Code 里是 Write、Edit），不用 echo、printf、sed：shell 改文件会弹窗。没写成就照实说。
- 只改学生这次要改的地方。学生要改一个说法、结论或数字，在这次的稿子和配套的文件（摘要、引言、结论、图注、幻灯片大纲，每处都读一遍）里按意思找意思相同的说法（措辞可以不同，由这个数算出来的数也算），在回复里逐条列出：在哪、原句、建议改成什么；学生说改，就一起改；学生后来改口，也先列再改。别的你觉得也该改的（包括学生定过的写法），也列出来，点头再改。.duck/reports/ 里的旧说法不删，在后面注明哪天改成了什么。写明改了什么，没改的列给学生。
- 决策行和笔记本里，谁定的只写「你定」或「AI 定」（英文写「▸ Decision: …… (you decided)」或「(AI decided)」），对学生称「你」，不写「我定的」。学生只给了方向（「越少越好」「你看着办」），具体选哪个是你挑的，写「AI 定」；学生对你提的具体做法点了头，写「你定，AI 提议」（英文 you decided, AI proposed）。
- 学生说「这类我懂了」，在 .duck/config.md 的「按类静音」（Muted topics）下记一行，以后这一类只记不讲。学生嫌回复长，在 config.md 记一行「回复：短」（英文 config 写 Reply: short），学生改口再删。学生说某类事以后想自己定或自己先试，先给学生看要记进 config.md「我自己定」（I decide）一节的那一行，学生同意再记。config.md 还没有就新建，不写开关行。改了 config.md 的哪一行，都告诉学生。
- 新会话只看得到文件和 .duck/ 的记录，看不到以前的对话。学生说起记录里没有的事，照实这样说，不说「我没说过」。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 一次改稿被挡下后，检查点实际保证什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

开场注入跟随宿主 pre-step，拒绝、首步为空或默认子会话会过滤。根据项目初始 cwd 生成规则，将新内容按摘要身份去重后插入消息；对可见历史变了的情况可重新贡献。是否给常驻规则、项目开关 off 或 quiet 与本次是否已加载属于不同层。

编辑检查从标准 write、edit 与部分文本替换工具解析文件，在项目启用模式且符合上游条件时拒绝该轮第一次符合的写入，同一步的其他相关编辑一起拒绝，之后可重新提交。纯 Shell 写入不在该解析范围，子代理、非文稿及分支所列的规则文件受不同条件；工作目录无法解析的相对路径放行，异常也会放行。固定错误提醒促使模型重新想一遍，后续允许执行并不取决于学生已确认或证据正确。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:117-130](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/index.js#L117-L130)

编辑检查与上下文开关独立。

<details>
<summary>查看原文（14行）</summary>

```text
  // The edit checkpoint holds with or without the session context (design 0.2.4). A failure here
  // must not cost the student the commands or the session context: edits then go unchecked.
  try {
    registerCheckpoint(ctx, root)
  } catch (err) {
    ctx.logger.warn('Ducktor edit checkpoint not registered, edits are not checked: %s', err?.message ?? err)
  }
  if (config.sessionContext === false) return

  ctx.on('agent/pre-step', async ({ agent, messages, step, signal }, next) => {
    const decision = await next()
    if (signal.aborted || !stepWantsContext({ agent, step, decision, subagents: config.subagents })) return decision
    return withContext(decision, { agent, messages }, { root, project: projectOf(agent), makeMessage: createUserMessage })
  })
```

</details>

**依据 2 · 源码核查**：[lib/duck.js:164-199](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/lib/duck.js#L164-L199)

可见历史、项目根与上下文过滤。

<details>
<summary>查看原文（36行）</summary>

```text
export function visibleContext(agent, batch) {
  for (let i = batch.length - 1; i >= 0; i -= 1) {
    if (isContextKind(batch[i].source?.kind)) return batch[i].source
  }
  const nodes = agent.session.surface?.nodes ?? []
  for (let i = nodes.length - 1; i >= 0; i -= 1) {
    const event = agent.session.eventAt(nodes[i])
    if (event?.type === 'user/message' && isContextKind(event.data.source?.kind)) return event.data.source
  }
  return undefined
}

/** True for sessions created as subagent children (dsh records it in the session header). */
export function isSubagent(agent) {
  const header = agent.session.header ?? {}
  return header.origin === 'subagent' || (header.delegationDepth ?? 0) > 0
}

/**
 * The project whose .duck/ the context reads: the directory the session was created in, as the
 * SessionStart hook sees it. Not the current working directory, which the model can move.
 */
export function projectOf(agent) {
  return agent.session.header?.cwd ?? process.cwd()
}

/**
 * Whether this step should carry the context at all, before any file is read. Same guards as
 * dsh's AGENTS.md loader: a rejected step, or an empty first entry (a turn with no request),
 * carries nothing; the next real step gets the context.
 */
export function stepWantsContext({ agent, step, decision, subagents }) {
  if (decision.kind === 'reject') return false
  if (step === 1 && decision.messages.length === 0) return false
  if (subagents !== true && isSubagent(agent)) return false
  return true
```

</details>

**依据 3 · 源码核查**：[lib/duck.js:210-221](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/lib/duck.js#L210-L221)

身份去重与新消息位置。

<details>
<summary>查看原文（12行）</summary>

```text
export function withContext(decision, { agent, messages }, { root, project, makeMessage }) {
  const visible = visibleContext(agent, decision.messages)
  const { body, identity } = duckContext(root, project)
  if (visible?.identity === identity) return decision
  const message = makeMessage({
    content: [{ type: 'text', text: frameContext(body, visible !== undefined) }],
    source: { kind: SOURCE_KIND, form: 'instructions', identity, root },
  })
  // Right after the student's own messages, like dsh's workspace instructions; a /duck-*
  // command's body is appended later in the chain, so the command still comes after it.
  const lastClaimed = decision.messages.findLastIndex(m => messages.includes(m))
  return { ...decision, messages: decision.messages.toSpliced(lastClaimed + 1, 0, message) }
```

</details>

**依据 4 · 源码核查**：[lib/checkpoint.js:21-26](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/lib/checkpoint.js#L21-L26)

只识别列出的文件编辑调用。

```text
/** The files a dsh edit tool call names, or [] for calls that do not change a file. */
export function editedFiles(name, args) {
  if (args === null || typeof args !== 'object') return []
  if (name === 'write' || name === 'edit') return [args.file_path]
  if (name === 'str_replace_editor' && ['create', 'str_replace', 'insert'].includes(args.command)) return [args.path]
  return []
```

**依据 5 · 源码核查**：[lib/checkpoint.js:71-122](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/lib/checkpoint.js#L71-L122)

轮次记录、同一步拒绝和失败回退。

<details>
<summary>查看原文（52行）</summary>

```text
  ctx.on('agent/pre-step', (payload, next) => {
    if (payload?.agent?.id !== undefined && payload.turn !== undefined) remember(turns, payload.agent.id, { turn: payload.turn, step: payload.step })
    return next()
  })

  ctx.on('tools/pre-execute', async (exec, next) => {
    const files = editedFiles(exec.name, exec.arguments)
    if (files.length === 0 || exec.agent === undefined) return next()
    let decision = 'allow'
    let batch = false
    let reminder = ''
    const { turn, step } = turns.get(exec.agent.id) ?? {}
    try {
      const project = projectOf(exec.agent)
      let config = null
      try { config = readFileSync(join(project, '.duck', 'config.md'), 'utf8') } catch { /* no config */ }
      let cwd = ''
      try { cwd = await ctx.get('workingDirectory')?.ensure(exec.agent, exec.signal) ?? '' } catch { /* unknown */ }
      // Without the working directory a relative path cannot be placed: let it through (design 0.2.4, step 16).
      if (!cwd && files.some((f) => typeof f !== 'string' || !isAbsolute(f))) return next()
      reminder = duck.checkpointReminder(config, root)
      const facts = {
        mode: duck.modeOf(config).mode,
        isSubagent: isSubagent(exec.agent),
        session: safeId(exec.agent.id),
        turn: turn === undefined ? '' : String(turn),
        cwd,
        project,
        files,
      }
      if (reminder && duck.checkpointDecision(facts) === 'claim') {
        const first = refused.get(exec.agent.id)
        // Checked and set with no await in between, so two calls of one step cannot both be first.
        if (!first || first.turn !== facts.turn) {
          remember(refused, exec.agent.id, { turn: facts.turn, step })
          decision = 'deny'
        } else if (step !== undefined && first.step === step) {
          // Sent in the same step as the first refused edit: the model has not read the reminder yet.
          decision = 'deny'
          batch = true
        }
      }
      duck.writeCheckpointLog(dir, {
        host: 'dsh', session: String(exec.agent.id), turn: facts.turn, tool: exec.name,
        subagent: facts.isSubagent, decision, batch, duck: duckCommit(),
      }, PACKAGE_ROOT)
    } catch {
      decision = 'allow'
    }
    // Refuse before next(): dsh's own approval prompt never shows for a call that is refused anyway.
    if (decision === 'deny') return { kind: 'deny', reason: reminder }
    return next()
```

</details>

**依据 6 · 作者声明**：[README.md:312-315](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/README.md#L312-L315)

作者说明对模型遵从和不同写法的边界。

```text
<details>
<summary><b>6. 为什么每一轮第一次改稿会被拦一次？</b></summary>
<br>
开启 Ducktor 后（on 或 quiet），每一轮 AI 第一次改文本稿（.md、.tex、.txt 这类）时，插件先拒绝这次修改，交给 AI 一段固定提醒：查一查这次修改有没有替你定下还没定的研究决定，稿子里互相矛盾的地方有没有替你选边。AI 读完提醒再重新改。检查只保证 AI 改稿前读到这段提醒，不保证照做。测试里，AI 有时仍把只适用于其中一种选择的写法写进稿子。这一版以前的候选在 DeepSeek-Ducktor 上测出过另一个问题：AI 读完提醒常把这次拦截当成「改得不对」，比如把你说「你定吧」交给它的事改回待定、再问你。这一版的提醒写明了拦下不代表改得不对、「你定吧」算定了，「你定吧」的测试改后都过了；只改文字的活会不会停下来问、重发时会不会改掉你认可过的写法，都没有重测。数字和例子见 Ducktor 的 CHANGELOG 0.2.4「已知问题」。同一步里一起发出的几处修改一起拒绝一次。改代码、改 <code>.duck/</code> 里的记录、子代理的修改不拦；关着（off）时不拦。被拦下的是整份重写时，要多花差不多重写一遍的时间。命令行的 <code>--json</code> 输出里，这次拒绝是一个状态为 error 的工具结果，内容就是这段提醒；网页界面里怎么显示，没有截图核对过。AI 改用 shell 命令写稿子时，这道检查拦不住。
```

#### 缺口

- 未实测固定宿主的 CLI 或 Web 指令和重发行为。
  **影响**：不能用首次拒绝来证明稿件正确或推断路径全覆盖。
  **进一步探讨**：对照同一未确定的论断在标准修改与其它合法流程中的实际结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 侧栏、项目与历史上下文各用什么依赖？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主提供 skills、agents 与相关 peer，Web 侧栏另用 DSH 工作区文件接口。侧栏读取项目的配置、决策、笔记、背景及报告，按所读文件构建检查清单和经验卡，文件内容缺失时无法凭空汇总，面板本身无需独立模型请求。接入口的项目初始目录与当前工具目录可以不同，编辑 checkpoint 还需要知道当前工作目录。若配置外部 duckRoot 指向旧版或缺 API，宿主发警告，命令和上下文仍能启动但编辑检查不挂载。

开场脚本读不到时会放入失败提示；知识卡展示不能证明来源被独立核验。写记录由技能引导宿主模型执行，能否访问项目、应否提交 .duck/、能否在重开时读到都需按项目验收。读入会话的项目资料由模型供应商处理，所谓本地面板只描述 UI 的读取过程。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:67-96](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/index.js#L67-L96)

宿主依赖、外部根与配置。

<details>
<summary>查看原文（30行）</summary>

```text
export const name = 'deepseek-ducktor'
/** Skill registry for the commands, agent registry for the session context. */
export const inject = ['skills', 'agents']

/** Row configuration; every field is optional. */
export const Config = z?.object({
  duckRoot: z.string().min(1)
    .description('Absolute path of a Ducktor checkout to use instead of the copy shipped in this package.'),
  sessionContext: z.boolean().default(true)
    .description('Give each session Ducktor\'s opening context (plugin root, switch, resident rules). Off leaves only the commands.'),
  subagents: z.boolean().default(false)
    .description('Also give the opening context to subagent sessions.'),
})

/**
 * Register the commands and, unless turned off, the per-session context.
 * @param {import('@deepseek-ai/cordis').Context} ctx
 * @param {{ duckRoot?: string, sessionContext?: boolean, subagents?: boolean }} config
 */
export async function apply(ctx, config) {
  // Without the schema an empty `config:` arrives as null.
  config ??= {}
  if (Config === undefined) ctx.logger.warn('@deepseek-ai/schemastery not found; settings are used unchecked')
  const root = resolveDuckRoot(config.duckRoot)
  // Every dsh launcher, Desktop's included, names a file inside its own dsh package here.
  const anchors = [ctx.get('profileContext')?.installAnchor, process.argv[1]]
  const { BUNDLED_SKILL_RANK } = await hostImport('@deepseek-ai/dsh-skill', anchors)
  // dsh-llm is a peer of dsh-skill, so it sits next to wherever dsh-skill was found.
  const { createUserMessage } = await hostImport('@deepseek-ai/dsh-llm',
    [...anchors.map(anchor => resolveFrom(anchor, '@deepseek-ai/dsh-skill')), ...anchors])
```

</details>

**依据 2 · 源码核查**：[lib/duck.js:138-147](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/lib/duck.js#L138-L147)

读取规则失败的提示。

<details>
<summary>查看原文（10行）</summary>

```text
export function duckContext(root, project) {
  let hookText
  try {
    // Same code path as the SessionStart hook (duck.js main('session-start')), minus stdin.
    hookText = createRequire(import.meta.url)(join(root, 'bin', 'duck.js')).buildContext(project)
  } catch (error) {
    hookText = `Ducktor 插件根目录：${root}\n\n（开场脚本出错，常驻规则这次没加载：${error instanceof Error ? error.message : String(error)}）`
  }
  const body = `${hookText}\n\n${hostNote(project)}`
  return { body, identity: createHash('sha256').update(body).digest('hex').slice(0, 16) }
```

</details>

**依据 3 · 源码核查**：[lib/checkpoint.js:48-60](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/lib/checkpoint.js#L48-L60)

旧根或缺接口的降级。

<details>
<summary>查看原文（13行）</summary>

```text
export function registerCheckpoint(ctx, root) {
  let duck
  try {
    duck = createRequire(import.meta.url)(join(root, 'bin', 'duck.js'))
  } catch {
    duck = {}
  }
  // A duckRoot that points at a Ducktor older than 0.2.4 has no checkpoint: the commands and the
  // session context still work, and no edit is checked.
  const missing = NEEDED.filter((name) => typeof duck[name] !== 'function')
  if (missing.length > 0) {
    ctx.logger?.warn?.('Ducktor at %s has no edit checkpoint (it needs Ducktor 0.2.4 or newer; missing %s): edits are not checked', root, missing.join(', '))
    return false
```

</details>

**依据 4 · 源码核查**：[client/client.js:348-388](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/client/client.js#L348-L388)

通过宿主工作区读文件和报告。

<details>
<summary>查看原文（41行）</summary>

```text
  const files = () => remote.workspaceFiles
  async function readText(sessionId, path, signal) {
    let result = await files().read(sessionId, path, {}, signal)
    if (!result.ok) return { error: result.error }
    let text = result.value.text
    for (let page = 0; !result.value.eof && page < 20; page++) {
      result = await files().read(sessionId, path, { offset: result.value.offset + result.value.lines }, signal)
      if (!result.ok) return { error: result.error }
      text += result.value.text
    }
    return { text }
  }
  const missing = error => /not-found|not-directory/.test(failure(error))
  return {
    /** A cheap fingerprint of .duck/, so the panel rereads only when something changed. */
    async signature(sessionId, signal) {
      const parts = await Promise.all(Object.values(FILES).map(path => files().stat(sessionId, path, signal)
        .then(result => result.ok ? result.value.version : '-', () => '?')))
      const listing = await files().list(sessionId, REPORTS, signal).then(result => result.ok
        ? result.value.entries.map(entry => `${entry.name}:${entry.size ?? ''}`).join(',') : '-', () => '?')
      return `${parts.join('|')}|${listing}`
    },
    async load(sessionId, signal) {
      const raw = { errors: [] }
      await Promise.all(Object.entries(FILES).map(async ([key, path]) => {
        const result = await readText(sessionId, path, signal)
        if (result.text !== undefined) raw[key] = result.text
        else if (!missing(result.error)) raw.errors.push(`${path}（${failure(result.error)}）`)
      }))
      const listing = await files().list(sessionId, REPORTS, signal)
      raw.reports = []
      if (listing.ok) {
        const names = listing.value.entries.filter(entry => entry.type === 'file' && entry.name.endsWith('.md'))
          .map(entry => entry.name).sort().reverse().slice(0, 12)
        raw.reports = await Promise.all(names.map(async (name) => {
          const path = `${REPORTS}/${name}`
          const result = await readText(sessionId, path, signal)
          return { name, path, text: result.text ?? '' }
        }))
      } else if (!missing(listing.error)) raw.errors.push(`${REPORTS}（${failure(listing.error)}）`)
      return raw
```

</details>

**依据 5 · 作者声明**：[README.md:98-110](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/README.md#L98-L110)

作者说明本地记录和经验卡归属。

<details>
<summary>查看原文（13行）</summary>

```text
### 3. 网页里的「Ducktor」页签

在 DeepSeek Harness 的 Web 界面里，右侧边栏多一个「Ducktor」页签，把 `.duck/` 里的决策、原则和要你核对的地方摆在对话旁边。它只读本地文件，不花模型的 token；命令行里没有这个页签。详见 [docs/DETAIL.zh.md](docs/DETAIL.zh.md)。

### 4. 个人知识沉淀（`.duck/`）

所有记录都是项目里 `.duck/` 下的 Markdown 文件：笔记本 `notebook.md`、决策记录 `decisions.md`、复盘与讲解报告 `reports/`。可以随论文代码一起提交进 Git；不想提交，把 `.duck/` 写进 `.git/info/exclude`。

### 5. 可溯源的导师知识库

规则要求 Ducktor：讲道理时，依据只从经验卡、名家文章的转述（`cards/MENTORS.md`）和科研手册（`handbook/`）的具体章节里取。对话里化成经验来讲，人名、文章和卡号写进报告，你问起时直接给；找不到依据，就直说这是它自己的判断。

经验卡有两组。Ducktor 带 23 张。这个插件另带 10 张（`mentor/cards/`），讲读论文、进新方向、实验习惯、和导师开会、审稿时用 AI 的规矩。每张写明出处，附原文链接。写卡时对过原文，发布前又让两个独立的模型会话当红队逐条复核过（不是人工审）。
```

</details>

#### 缺口

- 未检查实际项目配置、恢复或模型数据目的地。
  **影响**：兼容故障可能只关闭检查点，不能从侧栏加载推断拦截生效。
  **进一步探讨**：用公开合成文稿核对右侧读取、当前配置与实际检查点。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得试用，怎样判断它帮助了研究者而非增加重试？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先在短小可回滚的研究草稿上用手动复盘技能，再决定是否启用项目模式。除首次配置，额外上下文、首次拦截后重发与人工证据核对都要花时间。关闭项目模式后可回旧的流程，保留项目记录和手动命令。

用同一模型、原始数据与草稿，对照原生 DSH 提示和 Ducktor。核对错误引文、擅自决定、实际首次写入和人工复核时间，记录应当直接写入却重试的反例。如果首稿证据或决策归属没有改善，或重试让核对更慢，就回手动方式。作者个例和随仓测试无法证明固定版本效果，尤其长期学习价值尚未测。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:82-104](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/README.md#L82-L104)

模式与项目记录。

<details>
<summary>查看原文（23行）</summary>

```text
### 1. 双模式运行与「证据护栏」

刚装好时，Ducktor 在每个项目里都没开启，只在你敲 `/duck-*` 命令时介入。在项目里敲 `/duck on`，开启当前项目的**伴随指导模式**：

* **即时方法论点拨**：AI 做完一步实质性的工作（定了方法、改了实验、写完一段），Ducktor 在回复末尾用一到三行讲为什么。
* **关键决策前置征询**：会改变做法的决定，AI 动手之前先问你，一次最多问三件。你说过「这类事我想自己定」或「下次让我先试」的，这一类先问你打算怎么做，听完再动手。
* **决策溯源**：有取舍时，Ducktor 记一行决策，写明是你定的还是 AI 定的。
* **结果入文前的「证据护栏」**：你要 AI 把实验结果写进表格或论文时，动手前先看三件事：只跑了一次、或者差距没和结果本身的波动比过；提升很大，却没拆出来源；结论说得比证据强。撞上了先讲一次哪里不够、建议怎么补；你已经明说要写，就照你的写，记「你定」。不是计算机方向的，换成你那一行的标准（比如样本量、看过数据才定的分析、效应量和置信区间）。

`/duck quiet` 照样先问、照样记，只是不在对话里讲。`/duck off` 回到刚装好的样子：平时不出声，敲命令时照常讲、照常记。

### 2. 事后追问（`/duck-why`）与阶段复盘（`/duck-learn`）

* **即时追问**：AI 已经做完了，你也可以随时问 `/duck <你的问题>`，或用 `/duck-why` 针对刚才的操作（或指定的文件、段落）讲最值得学的一处判断：常见做法和有经验的人为什么这样选、什么条件下不成立、该核对的文件和行号。这一步是你拍板的、你又没说过理由时，它先问一句你当时怎么想的。名家和经验卡的道理化成经验讲，出处写进报告，你问起时直接给。
* **阶段复盘**：一个阶段告一段落时用 `/duck-learn`。它先读这一段的记录和写出的稿子，先看稿子和方案本身站不站得住（比较是否只差一个因素、推出来的数能否从数据算回来、写进去的事实有没有出处），再对比本来想干什么和实际怎样，指出有经验的导师会盯的薄弱环节，列出这次交给 AI 的判断，给一到两条下一步；记录里涉及上一次复盘的下一步时，照实说做了没有。最后请你回看一件具体的决定，说说会怎么定（可以不答）。

### 3. 网页里的「Ducktor」页签

在 DeepSeek Harness 的 Web 界面里，右侧边栏多一个「Ducktor」页签，把 `.duck/` 里的决策、原则和要你核对的地方摆在对话旁边。它只读本地文件，不花模型的 token；命令行里没有这个页签。详见 [docs/DETAIL.zh.md](docs/DETAIL.zh.md)。

### 4. 个人知识沉淀（`.duck/`）

所有记录都是项目里 `.duck/` 下的 Markdown 文件：笔记本 `notebook.md`、决策记录 `decisions.md`、复盘与讲解报告 `reports/`。可以随论文代码一起提交进 Git；不想提交，把 `.duck/` 写进 `.git/info/exclude`。
```

</details>

**依据 2 · 作者声明**：[README.md:312-315](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/README.md#L312-L315)

作者说明个例和重试。

```text
<details>
<summary><b>6. 为什么每一轮第一次改稿会被拦一次？</b></summary>
<br>
开启 Ducktor 后（on 或 quiet），每一轮 AI 第一次改文本稿（.md、.tex、.txt 这类）时，插件先拒绝这次修改，交给 AI 一段固定提醒：查一查这次修改有没有替你定下还没定的研究决定，稿子里互相矛盾的地方有没有替你选边。AI 读完提醒再重新改。检查只保证 AI 改稿前读到这段提醒，不保证照做。测试里，AI 有时仍把只适用于其中一种选择的写法写进稿子。这一版以前的候选在 DeepSeek-Ducktor 上测出过另一个问题：AI 读完提醒常把这次拦截当成「改得不对」，比如把你说「你定吧」交给它的事改回待定、再问你。这一版的提醒写明了拦下不代表改得不对、「你定吧」算定了，「你定吧」的测试改后都过了；只改文字的活会不会停下来问、重发时会不会改掉你认可过的写法，都没有重测。数字和例子见 Ducktor 的 CHANGELOG 0.2.4「已知问题」。同一步里一起发出的几处修改一起拒绝一次。改代码、改 <code>.duck/</code> 里的记录、子代理的修改不拦；关着（off）时不拦。被拦下的是整份重写时，要多花差不多重写一遍的时间。命令行的 <code>--json</code> 输出里，这次拒绝是一个状态为 error 的工具结果，内容就是这段提醒；网页界面里怎么显示，没有截图核对过。AI 改用 shell 命令写稿子时，这道检查拦不住。
```

**依据 3 · 源码核查**：[tests/checkpoint.test.mjs:40-79](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/tests/checkpoint.test.mjs#L40-L79)

测试首次拦截同一步。

<details>
<summary>查看原文（40行）</summary>

```text
test('editedFiles names the files of write, edit and the changing str_replace_editor commands', () => {
  assert.deepEqual(editedFiles('write', { file_path: 'a.md' }), ['a.md'])
  assert.deepEqual(editedFiles('edit', { file_path: 'a.md' }), ['a.md'])
  assert.deepEqual(editedFiles('str_replace_editor', { command: 'insert', path: 'a.md' }), ['a.md'])
  assert.deepEqual(editedFiles('str_replace_editor', { command: 'view', path: 'a.md' }), [])
  assert.deepEqual(editedFiles('read', { file_path: 'a.md' }), [])
  assert.deepEqual(editedFiles('write', null), [])
})

test('dsh checkpoint refuses the first text-draft edit of a turn and the rest of its step, before next()', async () => {
  const project = temp({ '.duck/config.md': '开关：on\n', 'plan.md': 'a' })
  const state = temp()
  process.env.XDG_STATE_HOME = state
  const h = setup(project)
  const a = agent('agent-1', project)
  await h['agent/pre-step']({ agent: a, turn: 1, step: 1 }, next)
  let called = 0
  const counting = () => { called += 1; return Promise.resolve(ALLOW) }
  const first = await h['tools/pre-execute']({ name: 'edit', arguments: { file_path: 'plan.md' }, agent: a }, counting)
  assert.equal(first.kind, 'deny')
  assert.match(first.reason, /这不是学生的拒绝/)
  assert.equal(called, 0)
  // Another edit sent in the same step: the model has not read the reminder yet, so it is refused too.
  const batch = await h['tools/pre-execute']({ name: 'write', arguments: { file_path: join(project, 'notes.md') }, agent: a }, next)
  assert.equal(batch.kind, 'deny')
  assert.match(batch.reason, /这不是学生的拒绝/)
  // The next step comes after the model read the refusals: its edits go through.
  await h['agent/pre-step']({ agent: a, turn: 1, step: 2 }, next)
  assert.equal(await h['tools/pre-execute']({ name: 'write', arguments: { file_path: join(project, 'plan.md') }, agent: a }, next), ALLOW)
  assert.equal(await h['tools/pre-execute']({ name: 'edit', arguments: { file_path: 'notes.md' }, agent: a }, next), ALLOW)
  await h['agent/pre-step']({ agent: a, turn: 2, step: 1 }, next)
  assert.equal((await h['tools/pre-execute']({ name: 'edit', arguments: { file_path: 'plan.md' }, agent: a }, next)).kind, 'deny')
  // A second session with the same turn number has its own record.
  const b = agent('agent-2', project)
  await h['agent/pre-step']({ agent: b, turn: 2, step: 1 }, next)
  assert.equal((await h['tools/pre-execute']({ name: 'edit', arguments: { file_path: 'plan.md' }, agent: b }, next)).kind, 'deny')
  delete process.env.XDG_STATE_HOME
})

test('dsh checkpoint lets through: off, subagents, code files, .duck/, no turn yet; a step without a number refuses only once', async () => {
```

</details>

**依据 4 · 源码核查**：[tests/checkpoint.test.mjs:128-154](https://github.com/HKUSTDial/DeepSeek-Ducktor/blob/c276ed0f066207e94ad52d89c7f270a934643815/tests/checkpoint.test.mjs#L128-L154)

测试旧根降级和未知当前目录。

<details>
<summary>查看原文（27行）</summary>

```text
test('a duckRoot older than 0.2.4 (no checkpoint functions) or a broken bin/duck.js: no handlers, a warning, no throw', () => {
  const old = temp({
    'bin/duck.js': "'use strict';\nmodule.exports = { main() {}, modeOf() { return { mode: 'on' } }, buildContext() { return '' }, insideRoot() { return false }, ROOT: __dirname };\n",
  })
  const broken = temp({ 'bin/duck.js': 'this is not javascript (\n' })
  for (const root of [old, broken]) {
    const handlers = {}
    const warnings = []
    const ctx = { on: (event, fn) => { handlers[event] = fn }, get: () => undefined, logger: { warn: (...args) => warnings.push(args) } }
    assert.equal(registerCheckpoint(ctx, root), false)
    assert.deepEqual(Object.keys(handlers), [])
    assert.equal(warnings.length, 1)
    assert.match(String(warnings[0][0]), /no edit checkpoint/)
  }
})

test('dsh checkpoint lets a relative path through when the working directory is unknown (design 0.2.4, step 16)', async () => {
  const project = temp({ '.duck/config.md': '开关：on\n', 'plan.md': 'a' })
  process.env.XDG_STATE_HOME = temp()
  const h = setup('')
  const a = agent('agent-cwd', project)
  await h['agent/pre-step']({ agent: a, turn: 1, step: 1 }, next)
  assert.equal(await h['tools/pre-execute']({ name: 'edit', arguments: { file_path: 'plan.md' }, agent: a }, next), ALLOW)
  // An absolute path is still checked.
  assert.equal((await h['tools/pre-execute']({ name: 'edit', arguments: { file_path: join(project, 'plan.md') }, agent: a }, next)).kind, 'deny')
  delete process.env.XDG_STATE_HOME
})
```

</details>

#### 缺口

- 没有固定宿主的真实同任务对照和预算。
  **影响**：不能确定反复使用能否减少不当决定和净成本。
  **进一步探讨**：在预置正确结果和引用的合成文稿对照两组。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
