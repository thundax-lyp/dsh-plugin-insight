# ESP32 Agent DSH 集成

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5e47d3b](https://github.com/onehumanbeing/esp32-iphone-agent/tree/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh)

<!-- BEGIN META -->
[![GitHub ★ 5,970](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C970&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/onehumanbeing/esp32-iphone-agent) [![npm 30d 1,569](https://img.shields.io/static/v1?label=npm+30d&message=1%2C569&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-esp32agent) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-esp32agent)
<!-- END META -->

> **功能**：为 DSH 挂载真实 iPhone 的 ESP32 Agent MCP 与 manina 技能，适合在授权测试机核对屏幕导航。

> **亮点**：[Q01](#research-q01) 固定 MCP 包版本和改名后的技能，保留 Host 装配路径和设备选择。

> **主要限制**：[Q02](#research-q02) 区分配置存在与设备可用；[Q03](#research-q03) 只有行为说明，需按真实设备权限判定。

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
  - [Q01 · 当前版本如何加载工具和技能，与历史版本有哪些变化？](#detail-section-11)
  - [Q02 · 设备画面和动作依赖哪些条件？](#detail-section-12)
  - [Q03 · 设备权限和动作确认由谁执行？](#detail-section-13)
  - [Q04 · 怎样衡量在独立测试机上的工作价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有板卡和专用手机的移动应用开发者需要复现低影响导航、保留画面证据。

同组件 0.1.3 归档，旧 CLI 0.1.5 和 handsy；生产流程另可对照手动配置相同 MCP 或手工手机导航。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| MCP | 读取授权测试机画面和控制 | 板卡及画面路径可用 |
| manina | 向 Agent 说明检查步骤 | 行为提示需操作者约束 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH MCP 和技能 | 必需 | 挂载工具和说明 | 只有部分入口 |
| 板卡、固件及测试机 | 设备验证 | 真实画面和动作 | 不能确认导航 |
| Node 与截图依赖 | 上游所需 | 启动 CLI 和读取图像 | 无 MCP 或画面 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选专用试验机 | 设备识别正确 |
| 验证 | 在无状态页面测试 | 核对图像与实际页面 |
| 结束 | 留存合成证据并回起点 | 异常即退回手工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 准备 | 板卡及手机 | 配置与联通 | 价格、耗时未测 |
| 使用 | 宿主模型和截图 | 核对页面 | 时延和净成本未知 |
| 恢复 | 无额外付费证据 | 终止并手工恢复 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 装配 | Skill 和 MCP 两个入口 | 真实加载成功率 |
| 导航 | 说明有逐步反馈 | 端到端净工时 |
| 复用 | 可提供同一流程提示 | 跨设备可重复性 |

> **思考**：[Q02](#research-q02) 区分配置存在与设备可用；[Q03](#research-q03) 只有行为说明，需按真实设备权限判定。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 固定 MCP 包版本和改名后的技能，保留 Host 装配路径和设备选择。

MCP 和 Skill 独立挂载，失败条件分开；本次变化升级分发依赖并改技能名。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 区分配置存在与设备可用；[Q03](#research-q03) 只有行为说明，需按真实设备权限判定。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 使用授权独立测试机，以人工路径作基准并核验屏幕结果。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认 DSH 接入及同组件版本变化，未经设备和宿主实测。

- 已检查：作者 README、包清单、源码路径 integrations/dsh/README.md、integrations/dsh/cordis.patch.yml、integrations/dsh/index.js、integrations/dsh/package.json、integrations/dsh/skills/manina/SKILL.md 及固定范围 inventory；组件：integrations/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 integrations/dsh 子包。板端、外部 npm 构件及真实设备只作为依赖而未执行。
- 下一步：建议固定宿主与单一测试设备，记录工具发现、画面、新旧技能名和结束后状态。

**分析版本**

- **仓库**：[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)
- **版本号**：0.1.8（[固定提交 5e47d3b](https://github.com/onehumanbeing/esp32-iphone-agent/tree/5e47d3b53785354a2c74f130b2ea91f2cf08d41a)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将可回查的屏幕反馈纳入同一 DSH 会话，可能降低重复导航与复述成本。

建议固定宿主与单一测试设备，记录工具发现、画面、新旧技能名和结束后状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 41 | 34 | 2 | — |
| .md | source | 3 | 312 | — | — | 2955 |

</details>

**活跃度**

[![Issue 未关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/onehumanbeing/esp32-iphone-agent/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 37](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=37&color=737b86&logo=github)](https://github.com/onehumanbeing/esp32-iphone-agent/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/onehumanbeing/esp32-iphone-agent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何在 DSH 中接入一台授权测试 iPhone 并核对可观察的操作？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 当前版本如何加载工具和技能，与历史版本有哪些变化？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

正式基线 0.1.3 使用名为 handsy 的技能和 esp32agent npm 0.1.5。本次子包 0.1.8 把候选改为 manina，并将 stdio 调用固定至 npm 0.1.10。Host 从包内读 frontmatter，注册可由模型或用户调用的候选，调用时再从本地读取正文。工具仍由补丁中的宿主 MCP client 挂载，并不由 Skill provider 定义。以往按名调用 handsy 的用法要核对，不能根据包版本推断板端协议和传输能力。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/package.json:1-29](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/package.json#L1-L29)

固定版本和独立发布入口。

<details>
<summary>查看原文（29行）</summary>

```text
{
  "name": "dsh-esp32agent",
  "version": "0.1.8",
  "description": "DeepSeek Harness plugin: see and drive a real iPhone through an ESP32 Agent (Manina AI) board. Adds the esp32agent MCP server and the manina skill.",
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg",
    "./package.json": "./package.json"
  },
  "files": [
    "index.js",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.svg",
    "skills"
  ],
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "*",
    "@deepseek-ai/dsh-skill": "*"
  },
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/cordis.patch.yml:3-20](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/cordis.patch.yml#L3-L20)

CLI 固定目标和 Skill 二路挂载。

<details>
<summary>查看原文（18行）</summary>

```text
    # The esp32agent CLI is a stdio MCP server; tools show up as mcp__esp32agent__<tool>.
    - id: esp32agent-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: esp32agent
        transport: stdio
        command: npx
        args: [-y, esp32agent@0.1.10, mcp]
        # dsh scrubs the inherited env before spawning, so pass the board selector through explicitly.
        env: !!js "process.env.ESP32AGENT_DEVICE ? { ESP32AGENT_DEVICE: process.env.ESP32AGENT_DEVICE } : {}"
        # First run downloads the CLI binary; screenshots go through AirPlay decode.
        startupTimeoutMs: 120000
        toolCallTimeoutMs: 120000
        # Keep dsh usable when the board is unplugged; the tools report the error instead.
        failOnStartupError: false
    # Registers the manina skill (see-act loop, safety rules).
    - id: esp32agent-skill
      name: dsh-esp32agent
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/index.js:10-40](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/index.js#L10-L40)

包内资源、候选及实际注册。

<details>
<summary>查看原文（31行）</summary>

```text
const SKILL_DIR = fileURLToPath(new URL('./skills/manina/', import.meta.url))
const SKILL_PATH = `${SKILL_DIR}SKILL.md`
// Same rank as dsh's bundled skills (BUNDLED_SKILL_RANK), so a user's own manina skill wins.
const RANK = 600

function parse(raw) {
  const match = /^---\r?\n([\s\S]*?)\r?\n---(?:\r?\n|$)/u.exec(raw)
  if (!match) throw new Error(`dsh-esp32agent: ${SKILL_PATH} has no frontmatter`)
  const description = /^description:\s*(.+)$/mu.exec(match[1])?.[1]?.trim()
  if (!description) throw new Error(`dsh-esp32agent: ${SKILL_PATH} has no description`)
  return { description, content: raw.slice(match[0].length).trim() }
}

export function apply(ctx) {
  const { description } = parse(readFileSync(SKILL_PATH, 'utf8'))
  const candidate = {
    name: 'manina', description,
    invocation: { modelInvocable: true, userInvocable: true },
    provider: name, source: 'bundled', rank: RANK,
    resourceBase: { kind: 'directory', path: SKILL_DIR },
    locator: SKILL_PATH,
  }
  ctx.skills.registerProvider(() => ({
    name,
    list: () => Promise.resolve([candidate]),
    async get(c, options) {
      const { rank: _rank, locator, ...summary } = c
      const raw = await readFile(locator, { encoding: 'utf8', signal: options?.signal })
      return { ...summary, content: parse(raw).content }
    },
  }))
```

</details>

#### 缺口

- 只有归档旧证据和本轮固定组件文件
  **影响**：旧名称、版本变化可验，板端兼容及远程发布内容仍未知
  **进一步探讨**：用同一台隔离测试设备检查技能发现和 MCP 健康

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 设备画面和动作依赖哪些条件？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

stdio MCP 有 120 秒启动和调用等待，仅显式透传可选设备选择变量，启动失败可容忍。因此 profile 和 Skill 可用时，板卡或画面仍可能不可用。作者列出配套板卡和固件、真实手机画面镜像、输入连接、Node 与 ffmpeg 等依赖。Skill 的逐步反馈指引建立在镜像反映最新屏幕的前提上；它不能证明截图在某个平台及时，也不能保证每次输入准确。组件内没有板端实现或实际硬件测量。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/cordis.patch.yml:8-17](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/cordis.patch.yml#L8-L17)

等待、选择变量和启动失败策略。

<details>
<summary>查看原文（10行）</summary>

```text
        transport: stdio
        command: npx
        args: [-y, esp32agent@0.1.10, mcp]
        # dsh scrubs the inherited env before spawning, so pass the board selector through explicitly.
        env: !!js "process.env.ESP32AGENT_DEVICE ? { ESP32AGENT_DEVICE: process.env.ESP32AGENT_DEVICE } : {}"
        # First run downloads the CLI binary; screenshots go through AirPlay decode.
        startupTimeoutMs: 120000
        toolCallTimeoutMs: 120000
        # Keep dsh usable when the board is unplugged; the tools report the error instead.
        failOnStartupError: false
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/skills/manina/SKILL.md:23-32](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/skills/manina/SKILL.md#L23-L32)

随包说明列出外部条件。

<details>
<summary>查看原文（10行）</summary>

```text
## Prerequisites

- A Seeed Studio XIAO ESP32S3 board (8 MB flash, 8 MB PSRAM), or a similar ESP32-S3 board with native USB.
- Board firmware v0.2.2 or later. Install it in Chrome or Edge at https://manina.ai/install?ref=skill
  (one USB data cable, nothing else to install). Bluetooth mode needs v0.2.7 or later with both inputs.
- On the iPhone:
  - AssistiveTouch on (Settings > Accessibility > Touch > AssistiveTouch), so the mouse pointer shows and taps.
  - Screen Mirroring to the board: join the board's Wi-Fi, then Control Center > Screen Mirroring > ESP32 Agent.
  - The phone unlocked while the agent works.
- On the computer: Bluetooth, Node.js 18 or later (for `npx`), and `ffmpeg` (needed for screenshots).
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/skills/manina/SKILL.md:109-116](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/skills/manina/SKILL.md#L109-L116)

逐次检查画面与单个动作。

```text
## The see-act loop

1. Take a screenshot (`screenshot` tool, or `esp32agent screenshot` and read the PNG at `filePath`).
   It waits until the screen has settled after your last action.
2. Decide one action from what you see.
3. Do that one action, with coordinates in pixels of that full-size screenshot. If you used `--scale` or
   `--max-size`, convert the coordinates back to full size.
4. Take another screenshot and check the result before the next step. Never chain several taps blind.
```

#### 缺口

- 未核对真实蓝牙与画面时延
  **影响**：失败原因和重复操作代价未知
  **进一步探讨**：使用不含账户数据的自有测试机验收稳定性

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 设备权限和动作确认由谁执行？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

Cordis 注册提供者与 MCP 客户端，Skill 正文要求在有影响的动作前请用户确认、回避无关私人内容，并将凭据页面交给用户。配置只向 MCP 发起 stdio 请求，没实现按动作拦截；作者亦说明宿主无逐动作确认。因此模型纪律与物理设备的授权是实际边界。测试范围宜是独立手机上的无状态导航，收包和画面能取到并不等于得到账号授权。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/cordis.patch.yml:3-20](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/cordis.patch.yml#L3-L20)

该组件没定义拦截代理。

<details>
<summary>查看原文（18行）</summary>

```text
    # The esp32agent CLI is a stdio MCP server; tools show up as mcp__esp32agent__<tool>.
    - id: esp32agent-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: esp32agent
        transport: stdio
        command: npx
        args: [-y, esp32agent@0.1.10, mcp]
        # dsh scrubs the inherited env before spawning, so pass the board selector through explicitly.
        env: !!js "process.env.ESP32AGENT_DEVICE ? { ESP32AGENT_DEVICE: process.env.ESP32AGENT_DEVICE } : {}"
        # First run downloads the CLI binary; screenshots go through AirPlay decode.
        startupTimeoutMs: 120000
        toolCallTimeoutMs: 120000
        # Keep dsh usable when the board is unplugged; the tools report the error instead.
        failOnStartupError: false
    # Registers the manina skill (see-act loop, safety rules).
    - id: esp32agent-skill
      name: dsh-esp32agent
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/index.js:23-40](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/index.js#L23-L40)

技能仅提供说明。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx) {
  const { description } = parse(readFileSync(SKILL_PATH, 'utf8'))
  const candidate = {
    name: 'manina', description,
    invocation: { modelInvocable: true, userInvocable: true },
    provider: name, source: 'bundled', rank: RANK,
    resourceBase: { kind: 'directory', path: SKILL_DIR },
    locator: SKILL_PATH,
  }
  ctx.skills.registerProvider(() => ({
    name,
    list: () => Promise.resolve([candidate]),
    async get(c, options) {
      const { rank: _rank, locator, ...summary } = c
      const raw = await readFile(locator, { encoding: 'utf8', signal: options?.signal })
      return { ...summary, content: parse(raw).content }
    },
  }))
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/skills/manina/SKILL.md:141-148](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/skills/manina/SKILL.md#L141-L148)

明确动作确认和凭据委托。

```text
## Safety

You are using a real phone with the owner's accounts, money and contacts.
- Ask the user to confirm before anything that spends money, sends a message, email or post, calls someone,
  deletes data, changes passwords or security settings, or accepts terms.
- Do not read or copy private content (messages, photos, codes, passwords) beyond what the task needs.
- If a screen asks for a password, passcode, Face ID or a one-time code, stop and hand it to the user.
- Stop and ask when the screen is not what you expected.
```

**依据 4 · 作者声明**：[integrations/dsh/README.md:66-71](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/README.md#L66-L71)

区分宿主能力和作者建议。

```text
## Safety

dsh has no per-action confirmation for MCP tools, and these tools act on a real phone. The `manina` skill tells the
agent to ask before anything that spends money, sends a message, calls someone, deletes data or changes security
settings, and to hand passwords and one-time codes to you. Review
the [skill](skills/manina/SKILL.md) before you give the agent open-ended tasks.
```

#### 缺口

- 没有可证明逐动作拦截的运行记录
  **影响**：不能用于无人值守高影响操作验收
  **进一步探讨**：检查受控范围和人能随时终止的界面

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量在独立测试机上的工作价值？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

对照人工与 DSH 在独立手机上的无账号测试页面导航，要求抵达预定页面、取得真实反馈并返回起点。分开记录首次硬件配备、接入及每轮验证时间，统计图像滞后、误点和退出。假设打包技能和 MCP 可减少录入配置与复述步骤；收益取决于已有板卡、能否识别真实页面和失败重试成本。出现错误设备、不明屏幕或需要凭据就结束测试，随后手工回到起点。该方案是研究验证设计。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/cordis.patch.yml:8-17](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/cordis.patch.yml#L8-L17)

可观测的加载与设备选择条件。

<details>
<summary>查看原文（10行）</summary>

```text
        transport: stdio
        command: npx
        args: [-y, esp32agent@0.1.10, mcp]
        # dsh scrubs the inherited env before spawning, so pass the board selector through explicitly.
        env: !!js "process.env.ESP32AGENT_DEVICE ? { ESP32AGENT_DEVICE: process.env.ESP32AGENT_DEVICE } : {}"
        # First run downloads the CLI binary; screenshots go through AirPlay decode.
        startupTimeoutMs: 120000
        toolCallTimeoutMs: 120000
        # Keep dsh usable when the board is unplugged; the tools report the error instead.
        failOnStartupError: false
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/skills/manina/SKILL.md:109-116](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/skills/manina/SKILL.md#L109-L116)

反馈闭环。

```text
## The see-act loop

1. Take a screenshot (`screenshot` tool, or `esp32agent screenshot` and read the PNG at `filePath`).
   It waits until the screen has settled after your last action.
2. Decide one action from what you see.
3. Do that one action, with coordinates in pixels of that full-size screenshot. If you used `--scale` or
   `--max-size`, convert the coordinates back to full size.
4. Take another screenshot and check the result before the next step. Never chain several taps blind.
```

**依据 3 · 源码核查**：[integrations/dsh/skills/manina/SKILL.md:141-148](https://github.com/onehumanbeing/esp32-iphone-agent/blob/5e47d3b53785354a2c74f130b2ea91f2cf08d41a/integrations/dsh/skills/manina/SKILL.md#L141-L148)

合成任务终止边界。

```text
## Safety

You are using a real phone with the owner's accounts, money and contacts.
- Ask the user to confirm before anything that spends money, sends a message, email or post, calls someone,
  deletes data, changes passwords or security settings, or accepts terms.
- Do not read or copy private content (messages, photos, codes, passwords) beyond what the task needs.
- If a screen asks for a password, passcode, Face ID or a one-time code, stop and hand it to the user.
- Stop and ask when the screen is not what you expected.
```

#### 缺口

- 无本轮实际对照
  **影响**：不能量化人工收益和首装成本
  **进一步探讨**：记录同一页面导航、次数和成功判据

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
