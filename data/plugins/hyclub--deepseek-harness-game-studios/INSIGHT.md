# DeepSeek Harness Game Studios

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[54c6bda](https://github.com/HYClub/deepseek-harness-game-studios/tree/54c6bda515ee0b01156f93d1186b0d41fbac9a46)

<!-- BEGIN META -->
[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HYClub/deepseek-harness-game-studios)
<!-- END META -->

> **功能**：为 DSH 中的原创游戏原型提供从简报、试玩、调优到可分享构建的项目工作流。

> **亮点**：[Q01](#research-q01) 用同一项目约定协同简报、调优和试玩证据，另提供会话状态显示。

> **主要限制**：[Q02](#research-q02) 阶段显示只是项目数据的投影，可玩性和重放由独立产物确认。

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
  - [Q01 · 从原创设计到可玩的文件，框架放了哪些检查？](#detail-section-11)
  - [Q02 · 会话状态栏能证明实际试玩通过吗？](#detail-section-12)
  - [Q03 · 安装和运行的边界是什么？](#detail-section-13)
  - [Q04 · 何时适合用现有制作流程对照？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要以可玩的构建接受原创网页原型的小团队。

用引擎自带模板、项目说明和人工试玩清单完成原创原型。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 流程载荷 | 组织迭代和发布 | 需要独立的验收文件 |
| 状态栏 | 提示项目阶段 | 不能证明试玩或构建 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH profile | 必要 | 加载状态和钩子 | 采用人工清单 |
| 受信原创项目与浏览器 | 试玩必要 | 执行并验收构建 | 保持人工试玩 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 定简报 | 使用者定义一关和验收指标 | 留存简单独立原型 |
| 验收 | 独立玩家打开真实构建 | 看截图、日志和实际效果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 浏览器和引擎依赖 | 核查写入与权限 | 无授予第三方执行 |
| 持续 | 模型和测试资源 | 试玩与调优记录 | 节时不明 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 制作手顺 | 有作者文档和产物示例 | 实际可玩性及重放 |
| 可见状态 | 已实现会话投影 | 与当前实现一致性 |

> **思考**：[Q02](#research-q02) 阶段显示只是项目数据的投影，可玩性和重放由独立产物确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用同一项目约定协同简报、调优和试玩证据，另提供会话状态显示。

[Q02](#research-q02) 用项目配置显示阶段与强度，运行证据另查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 阶段显示只是项目数据的投影，可玩性和重放由独立产物确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用自有原型比对构建与真实试玩完成率。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

有固定宿主接线和作者流程记录，未实测游戏构建、试玩或回放。

- 已检查：作者 README、包清单、源码路径 README.md、README.zh-CN.md、cordis.patch.yml、hooks.js、package.json、statusline/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 0.3.8 的工作流约定、项目范围和状态显示。只研究原创项目的工作流，未运行钩子或复刻任何现有游戏。
- 下一步：从隔离原创项目验证完成路径，保留独立的可玩构建和验收附件。

**分析版本**

- **仓库**：[HYClub/deepseek-harness-game-studios](https://github.com/HYClub/deepseek-harness-game-studios)
- **版本号**：0.3.8（[固定提交 54c6bda](https://github.com/HYClub/deepseek-harness-game-studios/tree/54c6bda515ee0b01156f93d1186b0d41fbac9a46)）
- **版本日期**：2026-11-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证让状态行引用最近的有效验收件，能否降低阶段误判。

从隔离原创项目验证完成路径，保留独立的可玩构建和验收附件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1133 | 200204 | — | — | 1459037 |
| .js | source | 14 | 3398 | 2398 | 936 | — |
| .ts | source | 18 | 1918 | 1506 | 352 | — |
| .mjs | source | 116 | 31704 | 22059 | 7489 | — |
| .mjs | test | 34 | 8660 | 6838 | 1144 | — |
| .mjs | example | 3 | 11 | 6 | 3 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-07），可前往 [GitHub Issues](https://github.com/HYClub/deepseek-harness-game-studios/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：小团队制作原创网页游戏原型时，怎样用 brief、试玩和构建证据协同，并防止把阶段标签当验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从原创设计到可玩的文件，框架放了哪些检查？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

作者用一个短流程把原创设想落为简报和原型目录，完成初次试玩后记截图，再检查简报和配置，修改数值后构建可分享版本。扩成完整 Web 工程时另留重放对照、接受记录和截图。相较自制脚本，约定强调把调试材料、可玩成品与检查留下的产物区分开。作者示例只能支持预期流程及某次记录。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh-CN.md:49-72](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/README.zh-CN.md#L49-L72)

作者列出原型、试玩、调优、分享、重放和验收。

<details>
<summary>查看原文（24行）</summary>

````text
## 一次完整的玩法

one-shot 流水线是「一个想法 → 一个别人能玩的游戏」最短的一条路，也是最值得看它真的跑起来的一段：

```
/prototype          → one-shot-new    prototypes/<name>/ ：页面、配置、来源记录、brief 副本
                      [/run]          → one-shot-run     用 headless Chrome 从新开局玩一次，
                                                         在该停的地方停下并截图
/check              → one-shot-check  Keep 钉子对 config、brief 清单、证据、检查记录
/tune               → one-shot-tune   调好的数值写回 config.js，并记一行 feel log
/share              → one-shot-share  去掉调试面板的 dist/；任何文件里还留着 tune.js 就失败
/grow               → one-shot-grow   guard → copy → replay：在根目录长成 Web 工程，
                                      并与原始版本逐帧对比
```

一次 grow（从装依赖到最后的比对）看起来是这样：

```
npm ci                     → added 47 packages
npm run build:single       → dist-single/index.html 4.14 kB
replay --as reference      → errors 0 · exact yes
replay --as copy           → errors 0 · match yes
replay --as story          → against reference · match yes
accept                     → accepted.tsv + accepted.png
````

</details>

#### 缺口

- 未运行固定包产物。
  **影响**：无法确认流程在任何引擎都走通。
  **进一步探讨**：用完全原创的单场景 Web 原型对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话状态栏能证明实际试玩通过吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

状态行从项目 YAML 读取阶段和工作强度，缺少字段可显示默认值。当前显示适于提醒团队方向，接受截图、构建、试玩输入与重放结果要单独查看。作者运行示例同时有生成文件和接受记录，不能用阶段名替代这些文件。

#### 证据与依据

**依据 1 · 源码核查**：[statusline/index.js:64-85](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/statusline/index.js#L64-L85)

以项目字段生成阶段与强度。

<details>
<summary>查看原文（22行）</summary>

```text
export function projectLine(projectDir) {
  const yamlPath = join(projectDir, 'project.yaml')
  if (!existsSync(yamlPath)) return ''
  let text
  try {
    text = readFileSync(yamlPath, 'utf8')
  } catch {
    return ''
  }
  const field = (name) => {
    const match = new RegExp(`^\\s*${name}\\s*:\\s*["']?([\\w .-]+?)["']?\\s*$`, 'm').exec(text)
    return match === null ? '' : match[1].trim()
  }
  const stage = field('stage')
  const posture = { minimal: 'Minimal', standard: 'Standard', full: 'Full' }[field('rigor')] ?? ''
  // Upstream's renderer always prints something ("ctx: -- | Unknown | Minimal · brief"), so the bar
  // is visible even before a project states a stage. Defaults: the stage mirror/em dash for the
  // stage, and the documented `rigor` default for the posture.
  const stageText = stage.length > 0 ? stage : '—'
  const postureText = posture.length > 0 ? posture : 'Minimal'
  return `${stageText} · ${postureText}`
}
```

</details>

**依据 2 · 源码核查**：[statusline/index.js:95-107](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/statusline/index.js#L95-L107)

启动时选择项目和初始状态。

<details>
<summary>查看原文（13行）</summary>

```text
/**
 * Register the projection.
 * @param {object} ctx - cordis context
 * @param {{projectDir?: string, schema?: object}} [config] - `projectDir` wins over the launch
 *   directory; `schema` accepts an injected `z` for tests
 */
export function apply(ctx, config = {}) {
  const projectDir = typeof config.projectDir === 'string' && config.projectDir.length > 0
    ? config.projectDir
    : process.cwd()
  const z = config.schema
  latest = projectLine(projectDir)
  ctx.logger.info(`dsgs-statusline: projection "${PROJECTION_KEY}" registered (line: ${latest || '—'})`)
```

</details>

**依据 3 · 作者声明**：[README.zh-CN.md:64-72](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/README.zh-CN.md#L64-L72)

作者示例的独立构建与验收件。

````text
一次 grow（从装依赖到最后的比对）看起来是这样：

```
npm ci                     → added 47 packages
npm run build:single       → dist-single/index.html 4.14 kB
replay --as reference      → errors 0 · exact yes
replay --as copy           → errors 0 · match yes
replay --as story          → against reference · match yes
accept                     → accepted.tsv + accepted.png
````

#### 缺口

- 未检查多工作区状态同步。
  **影响**：不能断言屏幕的一行信息一定对应当前项目。
  **进一步探讨**：两个独立原创样例核对状态和产物文件摘要。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 安装和运行的边界是什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

根包同时包含工作流载荷和两个组件，挂载范围由 DSH profile 决定。插件寻找项目的钩子配置，并把配置选择和项目路径绑定。作者说明用户级安装会写框架与引导技能，项目中的钩子是可执行内容，有关权限的判断需要查原项目和宿主。维护者应只在自己审核过的原创仓库判断试用，并独立检查浏览器依赖和写入范围。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:19-27](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/package.json#L19-L27)

包包含载荷及运行组件。

```text
  "files": [
    "hooks.js",
    "selfinstall.mjs",
    "payload/",
    "SELF-INSTALL.md",
    "statusline/",
    "cordis.patch.yml",
    "README.md",
    "README.zh-CN.md"
```

**依据 2 · 源码核查**：[hooks.js:324-333](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/hooks.js#L324-L333)

向上定位项目配置。

<details>
<summary>查看原文（10行）</summary>

```text
export function findHookConfig(startDir) {
  let dir = resolve(startDir)
  for (;;) {
    const candidate = join(dir, '.dsh', 'hooks.json')
    if (existsSync(candidate)) return candidate
    const parent = dirname(dir)
    if (parent === dir) return undefined
    dir = parent
  }
}
```

</details>

**依据 3 · 作者声明**：[README.zh-CN.md:146-154](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/README.zh-CN.md#L146-L154)

作者列出用户级与项目写入范围。

```text
## 插件会往你机器上写什么（与撤销）

| 路径 | 内容 |
|---|---|
| `~/.dsh/dsgs/**` | 框架载荷（技能、代理、规则、钩子、脚本、引擎、文档、指令文件） |
| `~/.dsh/skills/dsgs-init/SKILL.md`、`~/.dsh/skills/start/SKILL.md` | 用户级引导技能 |

安装过程**不写项目目录**、**不覆盖项目里的文件**。另外，钩子在工作区激活之后会留下自己的日志
（`production/session-logs/`、`.verify-logs/`），`/start` 会建工作室需要的项目目录。撤销安装：
```

**依据 4 · 作者声明**：[README.zh-CN.md:162-171](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/README.zh-CN.md#L162-L171)

作者限定信任和项目作用域。

<details>
<summary>查看原文（10行）</summary>

```text
## 作用域与信任模型

在这个目录里启用之前，有两点值得知道：

- **钩子是按 profile 装、不是按工作区装。** 装好后，这个 profile 下任何目录的会话都会跑它们。
  插件会从会话的工作目录解析出项目（如果 DSH 本身就是在项目目录里启动的，也可从启动目录解析），
  把每个钩子的工作目录钉到该项目，日志和检查也落在那里 —— 但钩子集合本身是共享的。
- **仓库里的 `.dsh/hooks.json` 是可执行内容。** 插件用你的用户身份直接跑其中的命令
  （与 Claude Code 对钩子的信任模型一致），而不是走沙箱化 shell——因为那条路在 Windows 上会把每个
  钩子静默变成 no-op。**只在信任的仓库里启用**，打开别人的项目前先读一眼 `hooks.json`。
```

</details>

#### 缺口

- 未核实实际安装、初始化副作用及框架卸载。
  **影响**：宿主作用域不能代替对仓库信任的判定。
  **进一步探讨**：仅使用自己管理的单独试验项目检查文件增量。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时适合用现有制作流程对照？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先制作完全原创的一关原型，两种方式交付一份简报、一个可玩的构建及验收截图。复盘所耗设计、排障和调优时间，比较旁观者能否根据材料成功试玩。若资源依赖或工作区钩子不适合团队，在已有引擎脚本与人工清单中保留验收要求。可验证把状态行指向最近验收文件的做法能否减少误判断。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh-CN.md:53-72](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/README.zh-CN.md#L53-L72)

可据作者的产物结构定义对照。

<details>
<summary>查看原文（20行）</summary>

````text
```
/prototype          → one-shot-new    prototypes/<name>/ ：页面、配置、来源记录、brief 副本
                      [/run]          → one-shot-run     用 headless Chrome 从新开局玩一次，
                                                         在该停的地方停下并截图
/check              → one-shot-check  Keep 钉子对 config、brief 清单、证据、检查记录
/tune               → one-shot-tune   调好的数值写回 config.js，并记一行 feel log
/share              → one-shot-share  去掉调试面板的 dist/；任何文件里还留着 tune.js 就失败
/grow               → one-shot-grow   guard → copy → replay：在根目录长成 Web 工程，
                                      并与原始版本逐帧对比
```

一次 grow（从装依赖到最后的比对）看起来是这样：

```
npm ci                     → added 47 packages
npm run build:single       → dist-single/index.html 4.14 kB
replay --as reference      → errors 0 · exact yes
replay --as copy           → errors 0 · match yes
replay --as story          → against reference · match yes
accept                     → accepted.tsv + accepted.png
````

</details>

**依据 2 · 源码核查**：[statusline/index.js:73-84](https://github.com/HYClub/deepseek-harness-game-studios/blob/54c6bda515ee0b01156f93d1186b0d41fbac9a46/statusline/index.js#L73-L84)

状态行字段不含验收附件。

<details>
<summary>查看原文（12行）</summary>

```text
  const field = (name) => {
    const match = new RegExp(`^\\s*${name}\\s*:\\s*["']?([\\w .-]+?)["']?\\s*$`, 'm').exec(text)
    return match === null ? '' : match[1].trim()
  }
  const stage = field('stage')
  const posture = { minimal: 'Minimal', standard: 'Standard', full: 'Full' }[field('rigor')] ?? ''
  // Upstream's renderer always prints something ("ctx: -- | Unknown | Minimal · brief"), so the bar
  // is visible even before a project states a stage. Defaults: the stage mirror/em dash for the
  // stage, and the documented `rigor` default for the posture.
  const stageText = stage.length > 0 ? stage : '—'
  const postureText = posture.length > 0 ? posture : 'Minimal'
  return `${stageText} · ${postureText}`
```

</details>

#### 缺口

- 无可玩成品、复跑结果或团队耗时数据。
  **影响**：采用限于实验性原型。
  **进一步探讨**：记录实际构建和独立试玩完成率。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
