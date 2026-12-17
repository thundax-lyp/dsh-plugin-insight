# AI 小说创作助手

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[c327dc9](https://github.com/Wooooooooood/ai-fiction-writer/tree/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8)

<!-- BEGIN META -->
[![GitHub ★ 88](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=88&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wooooooooood/ai-fiction-writer) [![最新发布 2026-12-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ai-fiction-writer)
<!-- END META -->

> **功能**：为 DSH 提供长篇小说规划、角色设定、续写、进度追踪与审稿技能。

> **亮点**：章节材料包标出缺失切片和截断位置，作者可以回查原件再确认细纲。[Q02](#research-q02)

> **主要限制**：回修早期章节时，按目录末尾选择的切片可能带入后文信息。合演提示也不能保证角色只看到了该看的材料。[Q03](#research-q03)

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
  - [Q01 · 安装后哪些写作能力会注册？](#detail-section-11)
  - [Q02 · 写前材料如何组织，谁执行确认？](#detail-section-12)
  - [Q03 · 角色合演开关是否保证独立角色参与？](#detail-section-13)
  - [Q04 · 如何检验长篇续写收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长篇作者续写时可以集中核对前文片段和人物设定。[Q02](#research-q02)

手工选取前文和人物表更易控制阅读范围，但需要反复整理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能组 | 组织创作流程 | 需要宿主注册 |
| 材料脚本 | 整理章节线索 | 需要核查切片范围 |
| 合演开关 | 调整提示 | 不保证独立执行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主技能与配置库 | 必需 | 注册手册 | 加载失败时缺入口 |
| Python 与可写项目目录 | 自动整理需要 | 生成材料包 | 手工核对原文 |
| 系统提示与子代理 | 独立合演需要 | 传递角色分工 | 可能只做单代理模拟 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 作者备份章节与设定 | 使用项目副本 |
| 加载 | 检查实际技能列表 | 缺失时核对文件 |
| 续写 | 核实切片范围并确认细纲 | 先关闭合演 |
| 验收 | 对照角色知识与时间线 | 越界时改用手工材料 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地项目空间 | 整理设定与切片 | 建档工时未知 |
| 持续使用 | 模型上下文和可选合演 | 阅读截断原文 | 令牌费用未测 |
| 失败恢复 | 重写与重建材料 | 恢复旧稿并复核时间线 | 返工量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 章节选材 | 汇总最近切片 | 回修时范围是否合适 |
| 角色合演 | 按设置提供规则 | 实际独立参与及质量 |

> **思考**：回修早期章节时，按目录末尾选择的切片可能带入后文信息。合演提示也不能保证角色只看到了该看的材料。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：章节材料包标出缺失切片和截断位置，作者可以回查原件再确认细纲。[Q02](#research-q02)

技能加载和设置提示彼此分开，便于单独使用手册。对缺失目录和格式错误应分别检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

回修早期章节时，按目录末尾选择的切片可能带入后文信息。合演提示也不能保证角色只看到了该看的材料。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

从副本中选择顺序续写场景，逐一核实来源。若要回修旧章，先排除目标章节及之后的资料。[Q02](#research-q02)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查技能提供、脚本和设置接线。写作质量及角色独立性未实测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、纯净版skill/novel-writing/SKILL.md、纯净版skill/scripts/build_context.py、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查注册器、网页开关、写作手册与材料脚本，未运行脚本、调用模型或评测全部技能。
- 下一步：按相同章节对比手工选材与目标章过滤，记录越界和返工。

**分析版本**

- **仓库**：[Wooooooooood/ai-fiction-writer](https://github.com/Wooooooooood/ai-fiction-writer)
- **版本号**：1.3.1（[固定提交 c327dc9](https://github.com/Wooooooooood/ai-fiction-writer/tree/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可尝试按目标章号过滤切片，比较早期章节回修时越界与遗漏是否同时减少。[Q04](#research-q04)

按相同章节对比手工选材与目标章过滤，记录越界和返工。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 26 | 7333 | — | — | 64487 |
| .js | source | 2 | 568 | 494 | 39 | — |
| .md | example | 7 | 277 | — | — | 2086 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Wooooooooood/ai-fiction-writer/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Wooooooooood/ai-fiction-writer/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Wooooooooood/ai-fiction-writer/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：小说作者能否在跨章续写时发现角色越界和设定遗漏？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装后哪些写作能力会注册？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主加载补丁后需要技能服务和配置库。入口先在模块所在环境解析配置库，失败后再尝试配置目录。两处均失败会抛出加载错误。技能读取遍历目录下的手册，校验名称与说明，再逐个按运行时技能注册，允许用户和模型调用。缺文件的目录会跳过，格式不合法却会让整次加载在注册前返回。因此总提示列出十项也不能代替实际目录检查。

手册提到的 Python 文件若存在于包内，加载器会加入复制提示。宿主入口负责提供文本和资源目录，脚本执行与写作仍要靠宿主环境及模型。系统提示为可选服务，缺失时不能假设自动工作流会出现。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:40-55](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/package.json#L40-L55)

宿主、同伴依赖和补丁声明。

<details>
<summary>查看原文（16行）</summary>

```text
  "engines": {
    "dsh": "^0.3.0-rc.2"
  },
  "peerDependencies": {
    "@deepseek-ai/schemastery": "^3.18.0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-locale"
      ]
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/cordis.patch.yml#L1-L3)

实际挂载。

```text
- insert:
    - id: ai-fiction-writer
      name: ai-fiction-writer
```

**依据 3 · 源码核查**：[index.js:16-22](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/index.js#L16-L22)

资源和技能服务。

```text
const ROOT = dirname(fileURLToPath(import.meta.url))
const SKILLS_DIR = join(ROOT, '纯净版skill')
const SCRIPTS_DIR = join(SKILLS_DIR, 'scripts')
const INIT_SCRIPT = join(SCRIPTS_DIR, 'init_workspace.py')
const SKILL_NAME = /^[a-z0-9][a-z0-9-]*$/

export const inject = ['skills']
```

**依据 4 · 源码核查**：[index.js:30-46](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/index.js#L30-L46)

配置库加载与回退。

<details>
<summary>查看原文（17行）</summary>

```text
function loadSchemastery() {
  try {
    const loaded = createRequire(import.meta.url)('@deepseek-ai/schemastery')
    return loaded.default ?? loaded
  } catch (primaryError) {
    const profileDir = process.env.DSH_PROFILE_DIR
      || (process.env.DSH_HOME && process.env.DSH_PROFILE
        ? join(process.env.DSH_HOME, 'profiles', process.env.DSH_PROFILE)
        : '')
    if (!profileDir) throw primaryError
    try {
      const loaded = createRequire(join(profileDir, 'package.json'))('@deepseek-ai/schemastery')
      return loaded.default ?? loaded
    } catch {
      throw primaryError
    }
  }
```

</details>

**依据 5 · 源码核查**：[index.js:181-199](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/index.js#L181-L199)

扫描脚本引用并构造提示。

<details>
<summary>查看原文（19行）</summary>

```text
function bundledScripts(body) {
  const names = new Set()
  for (const match of body.matchAll(/\.novel\/scripts\/([A-Za-z0-9._-]+\.py)/g)) {
    const name = match[1]
    if (existsSync(join(SCRIPTS_DIR, name))) names.add(name)
  }
  return [...names]
}

function scriptHint(body) {
  const scripts = bundledScripts(body)
  if (scripts.length === 0) return ''
  const rows = scripts
    .map((name) => `- \`${name}\`：\`${join(SCRIPTS_DIR, name)}\``)
    .join('\n')
  return [
    '> **DSH 插件提示（ai-fiction-writer）**：本 Skill 提到的 `.novel/scripts/*.py` 若当前工作区还没有，请先复制插件自带的脚本再运行（已存在则跳过）：',
    rows,
    '> 复制命令示例：`mkdir -p .novel/scripts && cp "<上面的脚本路径>" .novel/scripts/`。',
```

</details>

**依据 6 · 源码核查**：[index.js:205-238](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/index.js#L205-L238)

遍历、异常与返回。

<details>
<summary>查看原文（34行）</summary>

```text
function loadSkills() {
  const entries = []
  for (const entry of readdirSync(SKILLS_DIR, { withFileTypes: true })) {
    if (!entry.isDirectory()) continue
    const dir = join(SKILLS_DIR, entry.name)
    const file = join(dir, 'SKILL.md')
    if (!existsSync(file) || !statSync(file).isFile()) continue
    const parsed = parseSkill(readFileSync(file, 'utf8'), entry.name)
    if (!SKILL_NAME.test(parsed.name)) {
      throw new Error(`invalid skill name "${parsed.name}" in ${file}`)
    }
    if (parsed.description === '') {
      throw new Error(`missing description in ${file}`)
    }
    entries.push({
      name: parsed.name,
      description: parsed.description,
      content: scriptHint(parsed.content) + parsed.content,
      resourceBase: { kind: 'directory', path: dir },
    })
  }
  return entries.sort((a, b) => a.name.localeCompare(b.name))
}

export function apply(ctx, config) {
  let entries
  try {
    entries = loadSkills()
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    if (typeof ctx.logger?.warn === 'function') {
      ctx.logger.warn('[ai-fiction-writer] skills were not registered: ' + message)
    }
    return
```

</details>

**依据 7 · 源码核查**：[index.js:240-263](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/index.js#L240-L263)

运行时注册和独立提示。

<details>
<summary>查看原文（24行）</summary>

```text
  for (const entry of entries) {
    ctx.effect(
      () => ctx.skills.register({
        name: entry.name,
        description: entry.description,
        content: entry.content,
        source: 'runtime',
        resourceBase: entry.resourceBase,
        invocation: { modelInvocable: true, userInvocable: true },
      }),
      'ai-fiction-writer: skill ' + entry.name,
    )
  }

  optionalService(ctx, 'systemPrompt', function (systemPrompt) {
    if (typeof systemPrompt.section !== 'function') return
    ctx.effect(function () {
      return systemPrompt.section({
        name: 'ai-fiction-writer:workflow',
        order: 156,
        text: () => buildWorkflowGuidance(config),
      })
    }, 'ai-fiction-writer: workflow guidance')
  })
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写前材料如何组织，谁执行确认？

**研究主题**：贡献与相对优势、缺陷与关键质疑、场景与需求

#### 完整回答

长篇作者续写时需要核对上一章角色知道什么、哪些伏笔尚未兑现。手册要求先核实材料，确认逻辑骨架与细纲后才写正文，存疑回原文。相比从聊天记录手工找片段，配套脚本能生成按章命名的 Markdown，标出缺失切片，给出角色和世界观文件索引。作者仍要确认内容，注册代码没有把确认做成无法跳过的状态机。

脚本默认选最近十个切片，每份长文本截到 4000 字符并标明来源。显式章号参与目标编号，但切片按现有列表末尾选择，未按目标章号过滤。若写到第 30 章后回修第 8 章，包里就可能出现角色此时还不知道的信息。回修时必须按目标章之前的范围重新筛选，尤其不能把后文伏笔答案当成当前角色知识。

#### 证据与依据

**依据 1 · 源码核查**：[纯净版skill/novel-writing/SKILL.md:8-10](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/novel-writing/SKILL.md#L8-L10)

手册要求人工确认。

```text
整合大纲、角色、知识库、进度、质检能力，提供从细纲到正文的完整写作流程。

> **核心原则**：先规划后写作，先质检后发布。每章必须经过「读上下文→写逻辑骨架→确认骨架→写细纲→确认细纲→写正文→逻辑扫描→质检→修改→定稿」十步流程。
```

**依据 2 · 源码核查**：[纯净版skill/novel-writing/SKILL.md:91-99](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/novel-writing/SKILL.md#L91-L99)

按目标章前序核对。

```text
### 第一步：读上下文（Read Context）

写作前必须掌握以下上下文。优先读上下文包：如果 `.novel/progress/context/ch{NN}-context.md` 不存在或已过期，先运行 `python3 .novel/scripts/build_context.py --chapter {NN}`，再读生成的文件；上下文包未覆盖或你存疑的细节，再按 1.1–1.5 回原始文件核对（文风与时间线仍按 1.2 精读前 5 章正文）。偷工减料会导致设定吃书、角色OOC、伏笔断裂。

#### 1.1 读取前 10 章切片（强制）

进入 `.novel/progress/slices/`，按顺序阅读 `ch{N-10}_slice` 到 `ch{N-1}_slice`：
- 若切片不存在，则通过阅读对应章节正文补全
- 重点关注：**人物状态变化轨迹、物质细节一致性、情感线进展、伏笔回收情况**
```

**依据 3 · 源码核查**：[纯净版skill/scripts/build_context.py:111-120](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/scripts/build_context.py#L111-L120)

默认窗口和项目根。

<details>
<summary>查看原文（10行）</summary>

```text
def main() -> int:
    parser = argparse.ArgumentParser(description='生成 ai-fiction-writer 的章节上下文包')
    parser.add_argument('--chapter', type=int, default=None, help='目标章节号；默认按进度/已写章节推算下一章')
    parser.add_argument('--slices', type=int, default=10, help='最多带入最近多少章的切片（默认 10）')
    parser.add_argument('--root', default='.', help='项目根目录，默认当前目录')
    args = parser.parse_args()

    root = Path(args.root).expanduser().resolve()
    config_path = root / '.novel' / 'config.yaml'
    config = parse_simple_yaml(read_text(config_path) or '')
```

</details>

**依据 4 · 源码核查**：[纯净版skill/scripts/build_context.py:133-143](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/scripts/build_context.py#L133-L143)

目标章和切片选取分开。

<details>
<summary>查看原文（11行）</summary>

```text
    max_written = chapters[-1][0] if chapters else 0
    target = args.chapter if args.chapter is not None else max(recorded_current, max_written) + 1
    if target < 1:
        target = 1

    slices = slice_entries(root)
    all_slice_numbers = {number for number, _ in slices}
    selected_slices = slices[-args.slices:] if args.slices > 0 else []
    written_numbers = [number for number, _ in chapters]
    recent_written = written_numbers[-args.slices:] if args.slices > 0 else []
    missing_slices = [number for number in recent_written if number not in all_slice_numbers]
```

</details>

**依据 5 · 源码核查**：[纯净版skill/scripts/build_context.py:172-183](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/scripts/build_context.py#L172-L183)

写入切片及缺口。

<details>
<summary>查看原文（12行）</summary>

```text
    lines.append('## 最近章节切片')
    if selected_slices:
        for number, path in selected_slices:
            body = read_text(path)
            lines.append(f'### ch{number:02d}（{path.name}）')
            lines.append(clip(body, 4000, str(path.relative_to(root))) if body else '（空文件）')
            lines.append('')
    else:
        lines.append('- 还没有章节切片。写前请按 `novel-writing` 1.1 用正文补读，或先补 `.novel/progress/slices/`。')
        lines.append('')
    if missing_slices:
        lines.append('- 缺失切片的已写章节：' + '、'.join(f'ch{number:02d}' for number in missing_slices))
```

</details>

**依据 6 · 源码核查**：[纯净版skill/scripts/build_context.py:43-47](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/scripts/build_context.py#L43-L47)

长文本截断。

```text
def clip(text: str, limit: int, source: str) -> str:
    body = text.strip()
    if len(body) <= limit:
        return body
    return body[:limit].rstrip() + f"\n\n…（已截断，完整内容见 {source}）"
```

**依据 7 · 源码核查**：[纯净版skill/scripts/build_context.py:222-235](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/scripts/build_context.py#L222-L235)

生成文件和索引。

<details>
<summary>查看原文（14行）</summary>

```text
    lines.append('## 按需查阅的文件（不要全部读）')
    lines.append('- 角色：' + ('、'.join(list_markdown(root, 'characters', 24)) or '（暂无 md 档案）'))
    lines.append('- 世界观：' + ('、'.join(list_markdown(root, 'worldbuilding', 24)) or '（暂无 md 档案）'))
    lines.append('- 知识库：' + ('、'.join(list_markdown(root, 'knowledge', 24)) or '（暂无 md 档案）'))
    lines.append('')

    output = root / '.novel' / 'progress' / 'context' / f'ch{target:02d}-context.md'
    output.parent.mkdir(parents=True, exist_ok=True)
    text = '\n'.join(lines).rstrip() + '\n'
    output.write_text(text, encoding='utf-8')
    print(f'已生成第 {target} 章上下文包：{output}（{len(text)} 字符）')
    if missing_slices:
        print('提示：这些已写章节还没有切片：' + '、'.join(f'ch{number:02d}' for number in missing_slices))
    return 0
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 角色合演开关是否保证独立角色参与？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

角色合演默认关闭。设置卡需要可写作用域，异步保存返回明确接受才显示成功。开启后宿主会在可选系统提示段追加合演要求。它还要求本书配置未关闭、作者没有拒绝且具备角色资料。人数与关键场景选项写入提示，并未在入口代码中直接创建演员进程。

手册要求角色只提出建议，由主写作者裁决。没有可用子代理时允许单代理模拟并注明。因此设置成功、模型声称讨论过、实际有独立参与者需要分别核实。提示里的知情边界不能代替对每个角色所见材料的检查。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:55-60](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/index.js#L55-L60)

默认开关和人数。

```text
export const Config = Schema.object({
  characterEnsemble: Schema.boolean().default(false).volatile(),
  characterEnsembleAskBeforeUse: Schema.boolean().default(false).volatile(),
  characterEnsembleMaxActors: Schema.number().min(1).step(1).default(4).volatile(),
  characterEnsembleKeyScenesOnly: Schema.boolean().default(true).volatile(),
})
```

**依据 2 · 源码核查**：[client.js:293-300](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/client.js#L293-L300)

设置卡注册。

```text
          if (scope === undefined || scope === null) return
          const SettingsCard = makeSettingsCard(scope, ctx.locale)
          ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({
            name: 'plugins.bundle.config',
            key: ENTRY_ID,
            locale: LOCALE_NS,
          }, SettingsCard))
        })
```

**依据 3 · 源码核查**：[client.js:161-178](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/client.js#L161-L178)

保存结果反馈。

<details>
<summary>查看原文（18行）</summary>

```text
        const writable = state.writable === true
        const keyScenesOnly = value.characterEnsembleKeyScenesOnly !== false
        const askBeforeUse = value.characterEnsembleAskBeforeUse === true

        function commit(field, next) {
          if (!writable || busy || scope === undefined || scope === null || typeof scope.set !== 'function') return
          setBusy(true)
          setNotice(null)
          Promise.resolve()
            .then(() => scope.set(field, next))
            .then((accepted) => {
              setBusy(false)
              setNotice(accepted === true ? 'saved' : 'saveFailed')
            }, () => {
              setBusy(false)
              setNotice('saveFailed')
            })
        }
```

</details>

**依据 4 · 源码核查**：[index.js:85-106](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/index.js#L85-L106)

按设置拼接条件与建议。

<details>
<summary>查看原文（22行）</summary>

```text
function buildCharacterEnsembleGuidance(config) {
  const rawMaxActors = Number(readConfigValue(config, 'characterEnsembleMaxActors', 4))
  const maxActors = Number.isFinite(rawMaxActors) ? Math.max(1, Math.round(rawMaxActors)) : 4
  const keyScenesOnly = readConfigValue(config, 'characterEnsembleKeyScenesOnly', true) !== false
  const askBeforeUse = readConfigValue(config, 'characterEnsembleAskBeforeUse', false) === true
  return [
    '【角色合演 · 总开关已开启（实验）】',
    '仅当当前项目 `.novel/config.yaml` 的 `character_ensemble` 不为 false，且作者没有说“不用角色合演”时，在细纲确认后、写正文前，执行 `novel-writing` 中「角色合演（可选）」步骤；若该字段为 false、没有 `.novel/` 或没有角色卡，则按标准十步流程。',
    `- 你当导演；演员是临时子智能体（不要用 subagent_fork，也不要用 Agent Teams）：每场最多 ${maxActors} 个在场关键角色，${keyScenesOnly ? '只在群像、冲突、对话等关键场景使用，其余场景跳过。' : '各章场景都可以使用，但单人推进/说明性段落仍可跳过。'}`,
    '- 每个演员只拿自己的角色卡、当前状态、已知信息与本场 brief；不写整章、不改文件、不看后文或作者真相；只输出意图、动作、台词、情绪与越界提醒。',
    '- 导演裁决冲突并写最终正文。角色只能提议，不能改大纲、设定、进度或时间线；偏离大纲的建议记录下来交作者拍板。',
    '- 裁判沿用 novel-logic（知情边界、时间线、能力边界）与 novel-humanizer/novel-review（口吻、OOC、去 AI 味）。',
    '- 若角色卡缺失，先用 novel-character 补卡或跳过角色合演；没有可用的子智能体能力时，用单智能体角色模拟并在回复中说明。',
    askBeforeUse ? '- 每章第一次执行角色合演前，先问作者一次“本章是否使用角色合演？”，得到同意才执行。' : '',
    '- 角色合演总开关、本书 `character_ensemble`、演员人数与场景范围只由作者在插件设置或本书配置中决定；不要自行修改。',
  ].filter(Boolean).join('\n')
}

function buildWorkflowGuidance(config) {
  if (readConfigValue(config, 'characterEnsemble', false) !== true) return WORKFLOW_GUIDANCE
  return WORKFLOW_GUIDANCE + '\n\n' + buildCharacterEnsembleGuidance(config)
}
```

</details>

**依据 5 · 源码核查**：[纯净版skill/novel-writing/SKILL.md:355-365](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/novel-writing/SKILL.md#L355-L365)

角色分工和模拟退路。

<details>
<summary>查看原文（11行）</summary>

```text
- 每场只给在场的关键角色开子智能体，人数不超过系统提示中给出的“每场最多角色数”；龙套与不在场角色由导演模拟。
- 如果系统提示说明“每章开始前先询问”，第一次执行前只问作者一次“本章是否使用角色合演？”，作者同意才做；拒绝则按标准流程。

**导演 / 演员 / 裁判**

1. **导演（你，主智能体）**：读细纲、写本场 brief，给每个关键角色创建临时子智能体，收集提案并裁决，最终由你写正文、统一文风、同步文件。演员只是建议者，不是第二作者。
2. **演员（每个关键角色一个临时 subagent）**：
   - 用 `subagent` 创建（不要用 `subagent_fork`，也不要用 Agent Teams）；角色卡内容由你直接放进提示，不要求它读工作区。
   - 每个演员只拿到：该角色的角色卡（口吻、目标、恐惧、关系、当前状态、知情边界）、本场 brief（时间、地点、在场者、公开信息、本场目标、上一场结果）、该角色已知/未知信息和输出格式。
   - 明确告诉它：**不能读后文大纲或作者批注，不能替其他角色说话，不能写整章，不能使用与写作无关的工具，不能改任何文件。**
   - 若没有可用的子智能体能力，改用单智能体角色模拟，并在回复里注明“本轮为单智能体模拟”。
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何检验长篇续写收益？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合已有章节切片、角色卡和追踪表的作者。首次建档要整理散落设定，持续使用要维护切片、检查截断并承担模型上下文费用。短篇或材料稀疏时，手工附一页人物表可能更快。试用时先在项目副本做顺序续写，关掉实验模式，验收知情范围和伏笔衔接。发现越界就退回原文，避免直接把错误信息写入后续追踪。

可试验让切片选择同时满足章号早于目标和最近十章两个条件。用同一故事中的顺写和回修任务，与现有脚本及手工选材比较，统计后文泄露、缺失条件、人工复核分钟和令牌量。若只减少材料却增加遗漏，或并未降低越界率，保留人工选取。

#### 证据与依据

**依据 1 · 源码核查**：[纯净版skill/scripts/build_context.py:138-143](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/scripts/build_context.py#L138-L143)

现有选择规则。

```text
    slices = slice_entries(root)
    all_slice_numbers = {number for number, _ in slices}
    selected_slices = slices[-args.slices:] if args.slices > 0 else []
    written_numbers = [number for number, _ in chapters]
    recent_written = written_numbers[-args.slices:] if args.slices > 0 else []
    missing_slices = [number for number in recent_written if number not in all_slice_numbers]
```

**依据 2 · 源码核查**：[纯净版skill/novel-writing/SKILL.md:95-99](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/novel-writing/SKILL.md#L95-L99)

手册所需窗口。

```text
#### 1.1 读取前 10 章切片（强制）

进入 `.novel/progress/slices/`，按顺序阅读 `ch{N-10}_slice` 到 `ch{N-1}_slice`：
- 若切片不存在，则通过阅读对应章节正文补全
- 重点关注：**人物状态变化轨迹、物质细节一致性、情感线进展、伏笔回收情况**
```

**依据 3 · 源码核查**：[纯净版skill/novel-writing/SKILL.md:390-393](https://github.com/Wooooooooood/ai-fiction-writer/blob/c327dc9be8f7e67f4691ac9de87b28b858d7bbd8/%E7%BA%AF%E5%87%80%E7%89%88skill/novel-writing/SKILL.md#L390-L393)

多角色成本限制。

```text
  - [ ] 没有子智能体能力时，已说明采用单智能体模拟。
- 关闭条件：总开关关闭、本书 `character_ensemble: false`、作者明确说“不用角色合演”，或角色卡缺失且来不及补。满足任一条件就跳过本节，按原十步流程继续。

**成本提醒**：每场演员数量以系统提示中的「每场最多 N 个」为准（由作者在设置卡填写，默认 4）；不要为整章每个角色都开子智能体；不要把演员输出当成正文。
```

#### 缺口

- 没有作者盲评或同条件模型用量。
  **影响**：不能断言文章质量提升或总耗时下降。
  **进一步探讨**：按通过角色知情和伏笔核验的章节计算成本。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
