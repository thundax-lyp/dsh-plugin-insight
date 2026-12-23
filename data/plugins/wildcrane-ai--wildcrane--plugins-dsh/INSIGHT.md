# WildCrane for dsh

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[eb4359d](https://github.com/wildcrane-ai/wildcrane/tree/eb4359d956918ce2df30b516c16b3eff9b85b784/plugins/dsh)

<!-- BEGIN META -->
[![GitHub ★ 52](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=52&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wildcrane-ai/wildcrane) [![npm 30d 1,436](https://img.shields.io/static/v1?label=npm+30d&message=1%2C436&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/wildcrane-dsh) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/wildcrane-dsh)
<!-- END META -->

> **功能**：把会话目标交给本机 WildCrane，继续讨论、修订或实施已有任务。

> **亮点**：技能把查找命令、定位任务与按动作取上下文连起来，减少依赖旧卡片文本的机会。[Q02](#research-q02)

> **主要限制**：安装版本相同，实际运行端也相同吗？首次下载和动态加载使复现还需记录运行端版本。[Q01](#research-q01)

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
  - [Q01 · 安装插件是否同时固定执行端？](#detail-section-11)
  - [Q02 · 任务技能比手动交接多了什么？](#detail-section-12)
  - [Q03 · 什么条件下值得接续任务？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：协作者重新接手看板任务时，需要在当前项目找回对应任务及动作。

手动寻找命令并从任务网页粘贴上下文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 任务定位|按看板和动作恢复上下文|依赖真实运行端 |
| 交付指引|区分讨论和实施|不能替代授权检查 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| macOS 或 Linux、Node 24 及以上、pnpm 10.5 及以上|作者要求|启动本机服务|环境兼容性未知 |
| 网络与运行端|首次下载必需|提供工具|下载失败退出 |
| 已授权工作区|实施必需|绑定任务|退回正常执行流程 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|维护者确认本机项目与平台|记录预期看板 |
| 加载|在网页配置加载包并重启|核对运行端来源与版本 |
| 讨论|用户定位已有卡片|核对动作和看板 |
| 验收|查看授权与上下文|不明就回网页 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|下载与本地存储|核实运行端|流量费用未知 |
| 持续使用|模型和本机开销未知|复核项目与动作|每卡耗时未测 |
| 失败恢复|重试下载费用未知|检查登录及连接|恢复时长未知 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 任务交接|约定按动作取上下文|真实错接率未知 |

> **思考**：安装版本相同，实际运行端也相同吗？首次下载和动态加载使复现还需记录运行端版本。[Q01](#research-q01)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：技能把查找命令、定位任务与按动作取上下文连起来，减少依赖旧卡片文本的机会。[Q02](#research-q02)

启动器独立于任务技能，迁移时需连同命令发现和版本记录一起设计。

<a id="detail-section-5"></a>

### 1.4 主要限制

安装版本相同，实际运行端也相同吗？首次下载和动态加载使复现还需记录运行端版本。[Q01](#research-q01)

<a id="detail-section-6"></a>

### 1.5 使用建议

暂保留任务网页，能核实运行端、登录和任务归属后再评估只读讨论。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

启动及技能约定可查，实际运行端未确认，交接提示尚属假设。

- 已检查：作者 README、包清单、源码路径 plugins/dsh/package.json、plugins/dsh/cordis.patch.yml、plugins/dsh/server/bin/wildcrane、runner/scripts/plugin-skills.mjs、runner/scripts/build.mjs、runner/src/plugin-start.ts、plugins/dsh/README.md、plugins/dsh/skills/task/SKILL.md、runner/src/plugin.ts 及固定范围 inventory；组件：plugins/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对仓内实现，没有取得实际下载的运行端。
- 下一步：对照同名任务的归属、命令路径和运行端版本，记录核验耗时。

**分析版本**

- **仓库**：[wildcrane-ai/wildcrane](https://github.com/wildcrane-ai/wildcrane)
- **版本号**：0.1.28（[固定提交 eb4359d](https://github.com/wildcrane-ai/wildcrane/tree/eb4359d956918ce2df30b516c16b3eff9b85b784)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

交接前展示看板、动作与运行端版本，或能帮助用户识别错接任务。[Q03](#research-q03)

对照同名任务的归属、命令路径和运行端版本，记录核验耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 68 | — | — | 515 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wildcrane-ai/wildcrane/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 WildCrane 任务能否从 DSH 会话中可靠地接续？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装插件是否同时固定执行端？

**研究主题**：依赖、兼容与流程、功能与机制、工程质量与复用

#### 完整回答

不固定。补丁同时指定标准输入输出客户端及独立技能根。命令解析到包内脚本，脚本寻找 Node 24 以上环境，再执行由构建脚本生成的启动模块。该模块按宿主和版本解析运行端入口并动态导入，首次需要下载，失败会输出错误退出。将引导逻辑与实际执行端分离便于更新，却意味着仅记录 npm 版本不足以复现实验。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/package.json:20-21](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/plugins/dsh/package.json#L20-L21)

声明发布文件与补丁。

```text
  "files": ["cordis.patch.yml", "server/bin/wildcrane", "server/dist/start.mjs", "skills"],
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
```

**依据 2 · 源码核查**：[plugins/dsh/cordis.patch.yml:1-17](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/plugins/dsh/cordis.patch.yml#L1-L17)

传入 dsh 并限定技能目录。

<details>
<summary>查看原文（17行）</summary>

```text
# WildCrane: one MCP server, the plugin's component, and this package's skills.
- insert:
    - id: wildcrane-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: wildcrane
        transport: stdio
        command: !!js process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('wildcrane-dsh/server/bin/wildcrane')
        args: [dsh]

    - id: wildcrane-skills
      name: '@deepseek-ai/dsh-skill-filesystem'
      config:
        providerName: wildcrane
        includeDefaultRoots: false
        customSkillDirs:
          - !!js process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('wildcrane-dsh/package.json'), '..', 'skills')
```

</details>

**依据 3 · 源码核查**：[plugins/dsh/server/bin/wildcrane:5-23](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/plugins/dsh/server/bin/wildcrane#L5-L23)

解释器筛选和启动。

<details>
<summary>查看原文（19行）</summary>

```text
here=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
entry="$here/../dist/start.mjs"

# Node's fetch ignores https_proxy without this.
export NODE_USE_ENV_PROXY=1

ok() {
  [ -x "$1" ] || return 1
  major=$("$1" -p 'process.versions.node.split(".")[0]' 2>/dev/null) || return 1
  [ "${major:-0}" -ge 24 ] 2>/dev/null
}

for node in "$(command -v node 2>/dev/null)" \
  "${VOLTA_HOME:-$HOME/.volta}/bin/node" \
  /opt/homebrew/bin/node /usr/local/bin/node \
  $(ls -d "${NVM_DIR:-$HOME/.nvm}"/versions/node/v*/bin/node 2>/dev/null | sort -r) \
  $(ls -d "$HOME"/.local/share/fnm/node-versions/v*/installation/bin/node 2>/dev/null) \
  "$HOME"/.asdf/shims/node "$HOME"/.local/share/mise/shims/node; do
  if [ -n "$node" ] && ok "$node"; then exec "$node" "$entry" "$@"; fi
```

</details>

**依据 4 · 源码核查**：[runner/scripts/plugin-skills.mjs:10-10](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/scripts/plugin-skills.mjs#L10-L10)

构建目标包含 dsh。

```text
  dsh: { 'discuss-goal': 'mcp', task: 'mcp', wildcrane: '' },
```

**依据 5 · 源码核查**：[runner/scripts/build.mjs:24-25](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/scripts/build.mjs#L24-L25)

按宿主选择产物目录。

```text
const PLUGINS_DIR = path.join(PKG_DIR, '..', 'plugins')
const PLUGIN_DISTS = Object.keys(SKILLS).map((host) => path.join(PLUGINS_DIR, host, 'server', 'dist'))
```

**依据 6 · 源码核查**：[runner/scripts/build.mjs:37-37](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/scripts/build.mjs#L37-L37)

启动模块映射。

```text
  ...PLUGIN_DISTS.map((dir) => ['plugin-start.ts', path.join(dir, 'start.mjs')]),
```

**依据 7 · 源码核查**：[runner/src/plugin-start.ts:1-2](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/src/plugin-start.ts#L1-L2)

首次下载。

```text
// What a plugin runs (#529): the component of the newest Runner on this computer, downloaded on
// first start. Everything else ships with the Runner.
```

**依据 8 · 源码核查**：[runner/src/plugin-start.ts:17-27](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/src/plugin-start.ts#L17-L27)

动态导入及失败退出。

<details>
<summary>查看原文（11行）</summary>

```text
useRunnerHome()
const source = process.argv[2] ?? 'claude-code'
try {
  const entry = await pluginEntry(source, VERSION)
  if (entry) await import(pathToFileURL(entry).href)
  else {
    logRunner('launcher', 'startup_failed', { source, stage: 'plugin_entry', code: 'unavailable' })
    const message = 'WildCrane could not download its Runner. Check the network, then restart.\n'
    logRunnerOutput('launcher', 'stderr', message, { source })
    process.stderr.write(message)
    process.exit(1)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 任务技能比手动交接多了什么？

**研究主题**：场景与需求、贡献与相对优势、缺陷与关键质疑

#### 完整回答

反复接手任务卡的协作者可以按讨论、修订或实施意图取上下文，合格交接要对上看板、任务和动作。相比手找命令路径并粘贴旧卡片，技能要求优先复用绑定工具，否则先查当前目录的状态，再按缺失情况取上下文。状态实现会分开处理未登录和已有连接，并非总会返回命令路径。实施和落地要求任务与会话获授权；这是技能指示，不能单独证明强制执行。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/dsh/README.md:3-9](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/plugins/dsh/README.md#L3-L9)

目标和平台条件。

```text
Shape goals with dsh in your own chat and start them as WildCrane tasks, run on this computer.

- **Needs**: dsh, [pnpm](https://pnpm.io/installation) 10.5 or later, and Node 24 or later. macOS and Linux.
- **`discuss-goal`** helps you shape new work with dsh. On the web, review saved goals, change
  their Studio, discard them, or select **Start**.
- **`task`** lets you discuss, refine, revise, resolve questions, implement, or land an existing task.
- **Ask dsh**: for your projects, recent discussions and agent connections.
```

**依据 2 · 源码核查**：[plugins/dsh/skills/task/SKILL.md:8-21](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/plugins/dsh/skills/task/SKILL.md#L8-L21)

动作、上下文与授权退路。

<details>
<summary>查看原文（14行）</summary>

```text
- `card-chat` for questions or discussion about the task.
- `refine` to prepare the requirements and selected Previews for review.
- `revise` to apply requested changes to the card or a Preview.
- `resolve` to apply the user's answers to open questions.
- `implement` to build the approved requirements.
- `land` to land the saved delivery.

Reuse the active instructions when they match both the task and the action, including instructions supplied by WildCrane web or Runner sessions. Load context when the task or action changes.

In a Runner session, use its bound `akb`. Otherwise, when you need the executable, call `wildcrane_status` once per chat with `path` set to the current working directory and reuse only the returned `akb` path.

If you need to identify the task, run `akb task list`. When context is missing, run `akb task context <task> --action <action>` once. Use the task's board for both commands when known. For the five flow actions, pass the user's changes, answers, or extra notes as one `--notes` argument when supplied. For `card-chat`, use the current message directly.

Follow the action instructions and the Review boundaries. For `implement` and `land`, proceed only with a saved local delivery workspace authorized for this task and session. If the authorized workspace or required Runner authorization is missing, direct the user to the task's normal execution or Land flow.
```

</details>

**依据 3 · 源码核查**：[runner/src/plugin.ts:368-380](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/src/plugin.ts#L368-L380)

仓内状态工具的登录与路径分支。

<details>
<summary>查看原文（13行）</summary>

```text
    mcp.registerTool('wildcrane_status', {
      description: "WildCrane on this computer: whether the user is signed in, the `akb` to run, the projects added here with their boards (the one for `path` marked), this computer's recent discussions, which agent CLIs are ready, and `next` when the plugin needs an update, setup on this computer is unfinished, or a newer one is out.",
      inputSchema: { path: z.string().optional().describe('The current working directory.') },
    }, async ({ path: given }, extra) => {
      const dir = pathOf(given, extra._meta as Meta)
      const now = await state(dir || os.homedir())
      const { connections: found, akb: entry } = await settings.connections()
      const akb = !process.env.WILDCRANE_JOB && entry ? { akb: entry } : {}
      if (!now.signedIn) return text({ signedIn: false, ...akb, signing: settings.signingState(), connections: found })
      const recent = (await chats()).chats.map((c) => ({ title: c.title, goals: c.goals, at: c.at, dir: c.dir, url: discussionUrl(c.discussion) }))
      const { next: _, ...rest } = now
      const next = nextOf(host, runnerState, now.plugin, { connections: found, folder: 'folder' in now ? now.folder : null, refused: 'refused' in now ? now.refused : undefined, web: now.web })
      return text({ ...rest, ...akb, ...(next ? { next } : {}), dir: dir ? home(dir) : null, recent, connections: found })
```

</details>

**依据 4 · 源码核查**：[runner/src/plugin.ts:392-395](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/src/plugin.ts#L392-L395)

标准输入输出传输。

```text
  const out = new Writable({ write: (chunk, encoding, done) => void write(chunk, encoding, done) })
  process.stdout.write = process.stderr.write.bind(process.stderr) as typeof process.stdout.write
  const transport = new StdioServerTransport(process.stdin, out)
  let accountWatch: ReturnType<typeof setInterval> | null = null
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么条件下值得接续任务？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先观察实际运行端版本和登录状态，仅在可确认两者后考虑非写入讨论。取错看板的返工和首次下载可能超过一次手工查卡的成本。设想在操作前回显任务、动作及运行端版本；用两个看板的同名任务比较有无回显时的错接与核验耗时，若错接不降则保留原网页流程。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh/skills/task/SKILL.md:15-21](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/plugins/dsh/skills/task/SKILL.md#L15-L21)

复用条件与授权不足时的正常流程。

```text
Reuse the active instructions when they match both the task and the action, including instructions supplied by WildCrane web or Runner sessions. Load context when the task or action changes.

In a Runner session, use its bound `akb`. Otherwise, when you need the executable, call `wildcrane_status` once per chat with `path` set to the current working directory and reuse only the returned `akb` path.

If you need to identify the task, run `akb task list`. When context is missing, run `akb task context <task> --action <action>` once. Use the task's board for both commands when known. For the five flow actions, pass the user's changes, answers, or extra notes as one `--notes` argument when supplied. For `card-chat`, use the current message directly.

Follow the action instructions and the Review boundaries. For `implement` and `land`, proceed only with a saved local delivery workspace authorized for this task and session. If the authorized workspace or required Runner authorization is missing, direct the user to the task's normal execution or Land flow.
```

**依据 2 · 源码核查**：[runner/src/plugin-start.ts:19-27](https://github.com/wildcrane-ai/wildcrane/blob/eb4359d956918ce2df30b516c16b3eff9b85b784/runner/src/plugin-start.ts#L19-L27)

下载不可用会中断。

```text
try {
  const entry = await pluginEntry(source, VERSION)
  if (entry) await import(pathToFileURL(entry).href)
  else {
    logRunner('launcher', 'startup_failed', { source, stage: 'plugin_entry', code: 'unavailable' })
    const message = 'WildCrane could not download its Runner. Check the network, then restart.\n'
    logRunnerOutput('launcher', 'stderr', message, { source })
    process.stderr.write(message)
    process.exit(1)
```

#### 缺口

- 实际下载的运行端与仓内实现是否一致未知
  **影响**：不能承诺状态工具和交接行为一致
  **进一步探讨**：留存运行端版本及状态响应，对照同名任务的看板和动作。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
