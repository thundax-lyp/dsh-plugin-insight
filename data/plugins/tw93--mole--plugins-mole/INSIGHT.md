# Mole

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[13b09a8](https://github.com/tw93/Mole/tree/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole)

<!-- BEGIN META -->
[![GitHub ★ 78,334](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=78%2C334&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tw93/Mole) [![npm 30d 14,629](https://img.shields.io/static/v1?label=npm+30d&message=14%2C629&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mole) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mole)
<!-- END META -->

> **功能**：在 DSH 中提供 macOS 和 Windows 的 Mole 磁盘分析、清理预览与应用维护指引。

> **亮点**：把空间目标、候选范围与恢复代价一起交给用户核对，提醒不要累加嵌套目录。[Q02](#research-q02)

> **主要限制**：手册里的同意要求由人和执行环境落实，子包没有命令拦截器。Windows 应用清单也无法说明厂商最终会删什么。[Q03](#research-q03)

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
  - [Q01 · DSH 得到的是命令工具还是可调用手册？](#detail-section-11)
  - [Q02 · 怎样避免把磁盘占用误算成释放量？](#detail-section-12)
  - [Q03 · 相同的预览请求在两种系统上意味着什么？](#detail-section-13)
  - [Q04 · 哪类用户适合先试读，怎样检验其价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：空间告警时，帮助已有 Mole 用户解释哪些目录占用大、哪些只有预览后才能判断。[Q02](#research-q02)

系统存储页可查看剩余空间，直接阅读 CLI 帮助也能核对参数。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能调用 | 定位维护手册 | 依赖宿主技能服务 |
| 平台参考 | 解释不同预览含义 | 本机版本优先 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主技能服务 | 加载必需 | 读取正文 | 未注册则无法调用 |
| 本机 CLI 及匹配版本 | 真实诊断需要 | 产生报告 | 静态试读可用历史样例 |
| 用户终端 | 交互维护需要 | 本人判断范围 | 本次试读不进入此步骤 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户准备脱敏回执 | 标出系统与版本 |
| 加载 | 核对技能来源与参考 | 不匹配则停用 |
| 试读 | 要求解释占用和候选 | 拒绝重复计数 |
| 验收 | 本人核对未知项 | 不执行删除 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 模型阅读令牌 | 核对手册和版本 | 费率未知 |
| 持续使用 | 长清单上下文 | 检查路径与候选 | 核验时间未测 |
| 失败恢复 | 重新诊断资源 | 查本机帮助 | 真实重建开销未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录解释 | 手册要求排除重叠 | 代理遵守率 |
| 空间判断 | 要求参考预览 | 实际释放量 |

> **思考**：手册里的同意要求由人和执行环境落实，子包没有命令拦截器。Windows 应用清单也无法说明厂商最终会删什么。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把空间目标、候选范围与恢复代价一起交给用户核对，提醒不要累加嵌套目录。[Q02](#research-q02)

正文和查找描述共用解析器，便于保持一致。字段格式和目录打包都应单独校验。

<a id="detail-section-5"></a>

### 1.4 主要限制

手册里的同意要求由人和执行环境落实，子包没有命令拦截器。Windows 应用清单也无法说明厂商最终会删什么。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先给一份含父子目录的历史报告，检查回答是否区分未知项。若把占用写成可释放量，立即改用人工核对。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实手册装载与平台指引，实际 CLI 行为和分栏效果未验证。

- 已检查：作者 README、包清单、源码路径 plugins/mole/package.json、plugins/mole/cordis.patch.yml、plugins/mole/index.js、plugins/mole/skills/mole/SKILL.md、plugins/mole/skills/mole/references/macos.md、plugins/mole/skills/mole/references/windows.md 及固定范围 inventory；组件：plugins/mole。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅检查 DSH 技能提供者与手册，不验证 Mole 二进制、厂商卸载器或真实删除行为。
- 下一步：对比相同脱敏回执的误报与复核工时。

**分析版本**

- **仓库**：[tw93/Mole](https://github.com/tw93/Mole)
- **版本号**：0.1.11（[固定提交 13b09a8](https://github.com/tw93/Mole/tree/13b09a8376b674b9b721e08cb271b195471d54bb)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可用合成回执测试分栏标示占用、候选与未知项能否减少误报。[Q04](#research-q04)

对比相同脱敏回执的误报与复核工时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 74 | 58 | 9 | — |
| .md | source | 5 | 254 | — | — | 3668 |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 121](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=121&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 116](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=116&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：空间告警时能否借助 DSH 手册区分占用、候选和真实释放量？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 得到的是命令工具还是可调用手册？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

组件声明 DSH 0.2 系列，补丁加载入口后通过 skills 服务注册提供者。列表请求与正文请求都读取本地手册，前者组合描述和触发词，后者返回正文与资源目录。用户和模型都可调用。平台参考以文件形式提供，实际选择由阅读指引的代理完成。

解析器处理 Windows 换行，但要求特定格式的带引号字段。缺字段会抛错，资源不可读也无法形成完整手册。注册代码没有接管终端、执行扫描或校验授权。复用这种做法时应分别检查能列出技能、取到正文和打开参考文件，不能只看名称。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/package.json:33-39](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/package.json#L33-L39)

声明版本和配置层。

```text
  "engines": {
    "dsh": ">=0.2.0 <0.3.0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 2 · 源码核查**：[plugins/mole/cordis.patch.yml:1-3](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/cordis.patch.yml#L1-L3)

挂入根入口。

```text
- insert:
    - id: mole
      name: dsh-mole
```

**依据 3 · 源码核查**：[plugins/mole/index.js:10-16](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/index.js#L10-L16)

资源定位与调用选项。

```text
const SKILL_DIR = fileURLToPath(new URL('./skills/mole/', import.meta.url))
const SKILL_FILE = new URL('./skills/mole/SKILL.md', import.meta.url)
const PROVIDER = 'dsh-mole'
// BUNDLED_SKILL_RANK in @deepseek-ai/dsh-skill: a user's own `mole` skill wins.
const RANK = 600
const INVOCATION = { modelInvocable: true, userInvocable: true }
const RESOURCE_BASE = { kind: 'directory', path: SKILL_DIR }
```

**依据 4 · 源码核查**：[plugins/mole/index.js:18-33](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/index.js#L18-L33)

换行处理、字段提取及错误。

<details>
<summary>查看原文（16行）</summary>

```text
function parseSkill(raw) {
  // A Git checkout on Windows may turn line endings into CRLF.
  const text = raw.replace(/\r\n/gu, '\n')
  const match = /^---\n([\s\S]*?)\n---\n/u.exec(text)
  if (match === null) throw new Error('dsh-mole: SKILL.md has no frontmatter')
  const field = (key) => {
    const line = new RegExp(`^${key}: (".*")$`, 'mu').exec(match[1])
    if (line === null) throw new Error(`dsh-mole: SKILL.md has no ${key}`)
    return JSON.parse(line[1])
  }
  return {
    // The host's catalog shows the model only name and description, so the
    // non-English trigger phrases have to live in the description here.
    description: `${field('description')} Triggers: ${field('when_to_use')}`,
    content: text.slice(match[0].length).trim(),
  }
```

</details>

**依据 5 · 源码核查**：[plugins/mole/index.js:40-65](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/index.js#L40-L65)

列表和正文分离。

<details>
<summary>查看原文（26行）</summary>

```text
const provider = {
  name: PROVIDER,
  async list() {
    const { description } = await loadSkill()
    return [{
      name: 'mole',
      description,
      invocation: INVOCATION,
      provider: PROVIDER,
      source: 'bundled',
      resourceBase: RESOURCE_BASE,
      rank: RANK,
      locator: SKILL_FILE,
    }]
  },
  async get() {
    const { description, content } = await loadSkill()
    return {
      name: 'mole',
      description,
      invocation: INVOCATION,
      provider: PROVIDER,
      source: 'bundled',
      resourceBase: RESOURCE_BASE,
      content,
    }
```

</details>

**依据 6 · 源码核查**：[plugins/mole/index.js:69-74](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/index.js#L69-L74)

接入技能服务。

```text
export const name = 'dsh-mole'
export const inject = ['skills']

export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 怎样避免把磁盘占用误算成释放量？

**研究主题**：场景与需求、贡献与相对优势、缺陷与关键质疑

#### 完整回答

例如系统升级前还差一部分空间，用户需要一份能解释哪些文件可以保留的清单。直接按目录大小排序会把父子目录重复计算，还可能把媒体、备份算入可移除范围。手册要求按用途分流，个人文件只报告位置和大小，根据可恢复性与重新下载代价决定顺序。有足够空间时可以结束。

指引把范围交给本机预览，模型只能缩小建议。它还提醒沙箱可能阻止写入清单或日志，预览失败时应报告未知，不应报零。即使得到总量也只代表当时的候选，未比较处理前后的可用空间就没有实测释放量。直接阅读 CLI 帮助也能得到参数，这个子包的增量在于把目标与取舍放进同一会话。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:64-66](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/SKILL.md#L64-L66)

指引将目录类型交给不同流程。

```text
| "Keep this folder" | Whitelist section in the reference | Never invent an ad-hoc exclusion |

Map `analyze` findings cleanly: `cleanable: true` caches, logs and deleted-app leftovers -> `clean`; project build/dependency directories -> `purge`; installed apps -> `uninstall`; user documents, media, VMs and backups -> report size/location only.
```

**依据 2 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:70-76](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/SKILL.md#L70-L76)

目标、恢复成本与重叠大小边界。

```text
Mole decides what is safe; you help decide what is worth removing today. Your judgment only ever narrows: rank, explain, warn and advise keeping, never widen scope beyond Mole's preview.

- **Start from the goal.** If `status` shows plenty of free space, say cleanup is unnecessary. Given a target ("30 GB for an OS update"), suggest the smallest set of steps that reaches it.
- **Rank by regret, not size.** Offline-rebuildable logs/caches first; redownloadable package/container/model caches second; anything the user might miss last.
- **Separate reading from measurement.** You may identify what tool owns a folder, but label it as your inference, say "unknown" instead of guessing, and rely on `--dry-run` (not Mole's source) for coverage.
- **Check previews against context.** Flag items the user likely cares about (active projects, running tools, costly downloads, Trash contents) and offer the whitelist first.
- **Never sum overlapping `analyze` sizes.** Entries nest and include non-cleanable data; only a preview total answers how much can be freed.
```

**依据 3 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:47-52](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/SKILL.md#L47-L52)

作者列出沙箱限制，未在本机重现。

```text
Agent sandboxes often block writes outside the workspace. Because Mole writes under the home directory and deletes files, sandbox denials look like: `Operation not permitted` / `No such file or directory` on `clean-list.txt` or `operations.log`, `audit log unavailable`, `Unable to create a safe cleanup preview file`, `top_processes: null` (`fork/exec /bin/ps: operation not permitted`), or on Windows `Access to the path ... is denied` on `.config`, `clean-list.txt` or `app_scan_cache`.

- **What still works:** `mo analyze --json`, `mo status --json`, `mo history --json`, and on macOS `mo uninstall --list`. Without `top_processes`, say the CPU owner is unknown and hand the user `mo status`.
- **What fails:** `mo clean --dry-run`, `mo optimize --dry-run`, and on Windows `mo uninstall --list` (writes `app_scan_cache`). Treat a failed preview as a sandbox block, never as an empty result or Mole bug.
- **Windows first run:** `mo --version` failing on `.config` means Mole has never initialized for this user; ask them to run `mo --version` once in their terminal.
- **Never run a removing command in a sandbox.** A denied delete can report `Cleanup complete` with exit 0 and nothing removed. Either request host approval for the exact command with the reason, or hand the command to the user's terminal. Rule 3 still applies.
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 相同的预览请求在两种系统上意味着什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

手册要求先读取 CLI 版本与系统，再看对应参考，旧版本以本机帮助为准。Linux 不在范围内。以应用卸载为例，macOS 参考按名称给出计划，并提到旧版本退出码差异。Windows 参考对部分版本的非交互预览只承诺应用清单，进入选择后还要由厂商卸载器决定实际范围。清单不能替代删除计划。

Windows 清单被列为只读操作，但总手册另指出它可能写扫描缓存。只读在这里最多代表没有执行卸载，不能推出完全没有落盘。预览后要求明确同意，交互操作交由本人在终端处理。这个流程是文字约束，无法保证代理每次遵守，也不应从平台参考推断真实系统已验证。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:24-31](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/SKILL.md#L24-L31)

版本选择及排除平台。

```text
Run `mo --version`. The second line names the OS (`macOS: …` or `Windows: …`). Read only that reference and use only its commands:

- macOS: [references/macos.md](references/macos.md)
- Windows: [references/windows.md](references/windows.md)

Mole CLI (Linux) on the `linux` branch is not covered here yet; on Linux, point the user to https://github.com/tw93/Mole/tree/linux#readme instead of running macOS commands.

Flags, JSON fields and Trash/Recycle Bin behavior differ between editions; never carry a command across. If the installed version is older than the reference or rejects a flag, run `mo <command> --help` and trust it over this skill.
```

**依据 2 · 源码核查**：[plugins/mole/skills/mole/references/macos.md:27-28](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/references/macos.md#L27-L28)

macOS 路径和旧版差异。

```text
| `mo uninstall --dry-run <name>` | Prints removal plan, exits 0 ("Dry run complete"). Mole 1.61.0 and older exit 1 ("Uninstall confirmation needs an interactive terminal"); nothing removed either way | Agent |
| `mo uninstall <name>` | Refuses without a terminal | User |
```

**依据 3 · 源码核查**：[plugins/mole/skills/mole/references/windows.md:20-21](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/references/windows.md#L20-L21)

清单与预览分类。

```text
| `mo uninstall --list` | Read-only JSON app inventory | Agent |
| `mo clean --dry-run` | Preview, writes path list | Agent |
```

**依据 4 · 源码核查**：[plugins/mole/skills/mole/references/windows.md:31-36](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/references/windows.md#L31-L36)

非交互清单与厂商处理范围。

```text
| `mo uninstall --dry-run` | 1.44.0+: prints app inventory and exits 0 off-console; opens list naming each uninstaller with one | Agent |
| `mo uninstall` | Selection list, then each app's uninstaller | User |
| `mo clean --whitelist` | Opens whitelist in Notepad and waits | User, or edit file below |
| `mo purge --paths` | Interactive editor | User |

- **Uninstall:** takes no app name. After `--list`, give the user the `name` to pick (list supports type-to-search) and suggest `mo uninstall --dry-run` first. Vendor uninstallers decide what they delete inside their install folder (warn about game libraries or local saves). There is no `--yes` and no `slim` command on Windows.
```

**依据 5 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:37-40](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/SKILL.md#L37-L40)

同意和终端交接要求。

```text
1. **Read before changing.** Start with read-only commands (`analyze --json`, `status --json`, `history --json`, `uninstall --list`, and `--dry-run`); they are safe to run without asking.
2. **Preview before every removal.** Run `--dry-run` and summarize total size, largest groups, and whether each group is deleted permanently, moved to Trash/Recycle Bin, or needs a redownload. Previews are snapshots; real runs rescan, so never promise an exact total.
3. **Get explicit consent after the preview.** Without a terminal, `mo clean` and `mo optimize` run immediately with no prompt. Ask in conversation after showing the preview ("why is my disk full" is not consent). Consent covers only what was previewed; to skip part of `clean` or `optimize`, whitelist it first.
4. **Hand terminal-only steps to the user.** Interactive selection lists, app uninstall, whitelist editors, and anything needing sudo or elevation cannot run from an agent. Give the exact command for the user's terminal and stop. Never run `sudo`, ask for passwords, or elevate.
```

**依据 6 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:49-51](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/SKILL.md#L49-L51)

Windows 缓存依赖。

```text
- **What still works:** `mo analyze --json`, `mo status --json`, `mo history --json`, and on macOS `mo uninstall --list`. Without `top_processes`, say the CPU owner is unknown and hand the user `mo status`.
- **What fails:** `mo clean --dry-run`, `mo optimize --dry-run`, and on Windows `mo uninstall --list` (writes `app_scan_cache`). Treat a failed preview as a sandbox block, never as an empty result or Mole bug.
- **Windows first run:** `mo --version` failing on `.config` means Mole has never initialized for this user; ask them to run `mo --version` once in their terminal.
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪类用户适合先试读，怎样检验其价值？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合已能读懂本机诊断结果、经常遇到空间告警的用户，先在 DSH 用脱敏的历史回执试读。初次要核实技能来源和平台版本，持续投入包括解释清单、排查路径及复核活跃项目。若恢复缓存涉及大量下载，删除量较大也未必划算。偶尔看一次剩余容量时，系统存储页面通常足够。

可试验把手册输出拆成测得占用、预览候选和未知范围三列。用父子目录、预览拒绝和仅有应用名的合成记录，比较普通问答与分栏提示。按能正确拒绝虚报释放量的报告统计耗时、人工修正和模型费用。误报不降或复核更慢就不采用分栏。整个验证无需真实删除。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:72-76](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/SKILL.md#L72-L76)

筛选目标及不可直接相加的约束。

```text
- **Start from the goal.** If `status` shows plenty of free space, say cleanup is unnecessary. Given a target ("30 GB for an OS update"), suggest the smallest set of steps that reaches it.
- **Rank by regret, not size.** Offline-rebuildable logs/caches first; redownloadable package/container/model caches second; anything the user might miss last.
- **Separate reading from measurement.** You may identify what tool owns a folder, but label it as your inference, say "unknown" instead of guessing, and rely on `--dry-run` (not Mole's source) for coverage.
- **Check previews against context.** Flag items the user likely cares about (active projects, running tools, costly downloads, Trash contents) and offer the whitelist first.
- **Never sum overlapping `analyze` sizes.** Entries nest and include non-cleanable data; only a preview total answers how much can be freed.
```

**依据 2 · 源码核查**：[plugins/mole/skills/mole/references/windows.md:31-36](https://github.com/tw93/Mole/blob/13b09a8376b674b9b721e08cb271b195471d54bb/plugins/mole/skills/mole/references/windows.md#L31-L36)

清单与实际后果存在差异。

```text
| `mo uninstall --dry-run` | 1.44.0+: prints app inventory and exits 0 off-console; opens list naming each uninstaller with one | Agent |
| `mo uninstall` | Selection list, then each app's uninstaller | User |
| `mo clean --whitelist` | Opens whitelist in Notepad and waits | User, or edit file below |
| `mo purge --paths` | Interactive editor | User |

- **Uninstall:** takes no app name. After `--list`, give the user the `name` to pick (list supports type-to-search) and suggest `mo uninstall --dry-run` first. Vendor uninstallers decide what they delete inside their install folder (warn about game libraries or local saves). There is no `--yes` and no `slim` command on Windows.
```

#### 缺口

- 没有同一组回执的独立阅读对照。
  **影响**：无法判断省下的解释时间能否覆盖复核。
  **进一步探讨**：让熟悉不同平台的读者盲判回执并记录误报率。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
