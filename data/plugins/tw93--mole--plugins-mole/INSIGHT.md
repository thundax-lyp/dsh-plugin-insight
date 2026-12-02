# Mole DSH Skill

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[3786184](https://github.com/tw93/Mole/tree/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole)

<!-- BEGIN META -->
[![GitHub ★ 76,828](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=76%2C828&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tw93/Mole) [![npm 30d 9,139](https://img.shields.io/static/v1?label=npm+30d&message=9%2C139&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mole) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mole)
<!-- END META -->

> **功能**：在 DSH 中用 Mole CLI 指导磁盘占用查询、清理预览、应用卸载和系统状态检查。

> **亮点**：把系统识别、检查结果说明和需要用户亲自操作的节点写成一套可被 DSH 加载的流程，清理能力仍来自独立 CLI。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：新版 macOS 默认方案会选中应用标识下的数据，Windows 的非交互清单也不能说明卸载器后果。真实权限和最终范围需要独立核对。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 磁盘占用询问如何实际进入 Mole Skill，Linux 机器怎么办？](#detail-section-11)
  - [Q02 · 新版在 macOS 与 Windows 上怎样改变助手看到的信息与自动化范围？](#detail-section-12)
  - [Q03 · 预览和对话确认能否约束真实桌面清理？](#detail-section-13)
  - [Q04 · 哪些人值得试只读诊断，怎样检查建议有没有帮助？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在本机 macOS 或 Windows 上频繁检查磁盘告警的人，可以请 DSH 汇总 Mole CLI 的诊断和预览结果。

直接使用系统存储界面、Mole CLI 帮助或共享运维手册，是更简单的对照。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 磁盘诊断 | 解释磁盘、历史和状态结果 | 需要本机 CLI 和正确版本 |
| 处置预览 | 整理计划与用户决定 | 最终动作和权限由本机/用户控制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH skills 服务 | 必需 | 加载本地 Skill | 不会注册入口 |
| 本机 Mole CLI 和 macOS/Windows shell | 执行必需 | 读取当前机器状态 | 只能阅读或解释既有结果 |
| 版本和权限匹配 | 具体操作必需 | 决定预览及交互范围 | 停止并独立核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 识别 | 用户核对本机与 CLI 版本 | 只沿对应平台指导 |
| 读取 | 助手解释占用和健康信息 | 报告数据来源与局限 |
| 交接 | 用户核对预览和权限限制 | 不清楚时停止在报告 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机安装环境和存储 | 核版本和执行位置 | 金额与耗时未测 |
| 持续 | 预览或诊断使用本机资源 | 解释输出及复核重要数据 | 频率未测 |
| 失败恢复 | 可能需要独立副本 | 人工核对可回收状态 | 取决于实际操作 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 诊断交接 | 提供分平台动作建议和用户选择 | 模型采纳率与实际节时 |
| 处置预览 | 指导描述版本和负责人边界 | 实机候选、数据恢复和退出结果 |

> **思考**：新版 macOS 默认方案会选中应用标识下的数据，Windows 的非交互清单也不能说明卸载器后果。真实权限和最终范围需要独立核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把系统识别、检查结果说明和需要用户亲自操作的节点写成一套可被 DSH 加载的流程，清理能力仍来自独立 CLI。[Q01](#research-q01) [Q02](#research-q02)

加载器将描述和正文分别提供给宿主，并归一化 Windows 换行。共享资源和主程序解耦，外部工具行为仍随平台和版本变化。

<a id="detail-section-5"></a>

### 1.4 主要限制

新版 macOS 默认方案会选中应用标识下的数据，Windows 的非交互清单也不能说明卸载器后果。真实权限和最终范围需要独立核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

从只读磁盘告警解释开始，看到授权不足或版本不符时停下。将系统工具或本人阅读原生输出保留为可行退路。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主注册和平台指导。外部 CLI 输出、临时权限环境及清理效果待验证。

- 已检查：作者 README、包清单、源码路径 plugins/mole/package.json、plugins/mole/cordis.patch.yml、plugins/mole/index.js、plugins/mole/skills/mole/SKILL.md、plugins/mole/skills/mole/references/macos.md、plugins/mole/skills/mole/references/windows.md 及固定范围 inventory；组件：plugins/mole。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核查插件子包与已固定指导文件，未验证 CLI 发行版、实际文件、宿主加载与清理。
- 下一步：采用可丢弃卷，对照只读结果完整度、版本判定、用户交接和失败后状态。

**分析版本**

- **仓库**：[tw93/Mole](https://github.com/tw93/Mole)
- **版本号**：0.1.7（[固定提交 3786184](https://github.com/tw93/Mole/tree/37861845c9c04a6176716003c86408e98cbbd66e)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可以比较带时限、执行前自动复核目标的候选清单与现有人工预览，观察是否减少越范围误判。[Q04](#research-q04)

采用可丢弃卷，对照只读结果完整度、版本判定、用户交接和失败后状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 74 | 58 | 9 | — |
| .md | source | 5 | 517 | — | — | 5208 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 122](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=122&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 121](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=121&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Mole 子包怎样给 DSH 提供跨平台磁盘诊断和处置建议，哪些更新改变了预览范围与用户判断？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 磁盘占用询问如何实际进入 Mole Skill，Linux 机器怎么办？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用场景是在本机调查反复出现的磁盘告警，需要把占用、预计处理和使用者决定区分开。该组件把本地 SKILL.md 的描述和触发词交给 DSH 的 provider 目录，通过 list 与 get 提供资源和正文，用户或模型均可调用。同名个人 Skill 可优先。挂载并没有在宿主中登记磁盘清理工具，实际诊断和处置仍依赖本机 CLI 和相应平台。应用层相对手工查命令帮助的增量，是统一了系统识别、结果解释和交接。新版明确 Linux 分支另有项目资料，当前 Skill 只教 macOS/Windows，由安装版本的帮助覆盖旧文档。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/index.js:10-16](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/index.js#L10-L16)

本地资源路径、可调用范围和优先级。

```text
const SKILL_DIR = fileURLToPath(new URL('./skills/mole/', import.meta.url))
const SKILL_FILE = new URL('./skills/mole/SKILL.md', import.meta.url)
const PROVIDER = 'dsh-mole'
// BUNDLED_SKILL_RANK in @deepseek-ai/dsh-skill: a user's own `mole` skill wins.
const RANK = 600
const INVOCATION = { modelInvocable: true, userInvocable: true }
const RESOURCE_BASE = { kind: 'directory', path: SKILL_DIR }
```

**依据 2 · 源码核查**：[plugins/mole/index.js:40-74](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/index.js#L40-L74)

清单和正文方法及 DSH 注册。

<details>
<summary>查看原文（35行）</summary>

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
  },
}

export const name = 'dsh-mole'
export const inject = ['skills']

export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

</details>

**依据 3 · 作者声明**：[plugins/mole/skills/mole/SKILL.md:27-44](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/SKILL.md#L27-L44)

作者区分两平台和不覆盖 Linux。

<details>
<summary>查看原文（18行）</summary>

```text
## 1. Identify the edition

Run `mo --version`. The second line names the system (`macOS: …` or
`Windows: …`). Then read exactly one reference and use only its commands:

- macOS: [references/macos.md](references/macos.md)
- Windows: [references/windows.md](references/windows.md)

Mole CLI (Linux) on the `linux` branch is not covered by this skill yet; on Linux, point the user to https://github.com/tw93/Mole/tree/linux#readme instead of using macOS commands.

The two editions differ in flags, JSON fields and what goes to the Trash or
Recycle Bin, so never carry a command across. If the installed version is older
than the one the reference names, or a flag is rejected, run
`mo <command> --help` and trust it over this skill.

If `mo` is not found, tell the system from the shell (`uname` prints `Darwin`;
in PowerShell, `$env:OS` is `Windows_NT`), say so and offer the install command
from that system's reference. Install only after the user agrees.
```

</details>

#### 缺口

- 未测真实 DSH 和同名 Skill 解析
  **影响**：用户意图是否命中该 provider 未验证
  **进一步探讨**：在临时配置中检查同名个人 Skill 与本包的实际显示和调用。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版在 macOS 与 Windows 上怎样改变助手看到的信息与自动化范围？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

macOS 指导按 1.73.0 撰写。应用标识下的数据在默认方案中进入选中项，按名字发现的其他个人数据默认保留；两组需要分别给用户看，不能沿用以前的默认不选个人数据。Windows 指导按 1.46.0 撰写，从 1.44.0 起无控制台可预览项目产物或读取卸载清单并退出，而旧版可能等交互。卸载清单只列应用与已注册卸载程序，不能由此承诺厂商会留下哪些数据或驱动。即使能无控制台预览，实际交互选择和卸载仍由使用者操作。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/mole/skills/mole/references/macos.md:41-47](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/references/macos.md#L41-L47)

macOS 默认应用标识数据选择与显式保留。

```text

`mo uninstall` takes the `uninstall_name` from `--list`, several at once
(`mo uninstall slack zoom`). By default data stored under the app's own
identifier (its container, settings, web storage) starts selected and other
personal data is kept; `--with-data` starts with all of it selected and
`--keep-data` with none. `--permanent` skips the Trash; never suggest it unless
the user asks to bypass the Trash.
```

**依据 2 · 作者声明**：[plugins/mole/skills/mole/references/macos.md:63-70](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/references/macos.md#L63-L70)

预览单列去除和保留的个人数据。

```text

For `mo uninstall`, "remove it completely" is a question about personal data:
by default the app's own identifier data goes with it and data found by name
is kept, `--with-data` starts with everything selected and `--keep-data` with
nothing. Show the user the "Personal data to remove" and "Personal data kept"
lists from the dry run and let them choose. The plan marks apps that are running; ask the user to quit them
first.

```

**依据 3 · 作者声明**：[plugins/mole/skills/mole/references/windows.md:34-50](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/references/windows.md#L34-L50)

新旧 Windows 无控制台预览和厂商卸载边界。

<details>
<summary>查看原文（17行）</summary>

```text
| `mo optimize --dry-run` | Preview of maintenance tasks | Agent |
| `mo optimize` | **Starts immediately, no confirmation.** It ends with a y/N question about System File Checker, which takes minutes | Agent after consent; SFC is the user's call in their own console |
| `mo purge --dry-run` | 1.44.0 and newer. Preview of project artifacts; without a console it previews every project and exits 0 (on 1.43.0 and older it opens a selection list that needs a console) | Agent |
| `mo purge` | Selection list and a y/N confirmation | User |
| `mo installer --dry-run` | 1.45.0 and newer. Preview of `.msi` installers in Downloads that are at least 14 days old; without a console it previews them all, with one it opens a selection list | Agent |
| `mo installer` | 1.45.0 and newer. Selection list and a y/N confirmation; chosen files go to the Recycle Bin | User |
| `mo uninstall --dry-run` | 1.44.0 and newer. Without a console prints the installed-app inventory and exits 0; with one opens the selection list and names each app's uninstaller (on 1.43.0 and older it needs a console) | Agent |
| `mo uninstall` | Selection list, then each app's own uninstaller | User |
| `mo clean --whitelist` | Opens the whitelist in Notepad and waits | User, or edit the file (below) |
| `mo purge --paths` | Interactive editor | User |

`mo uninstall` takes no app name. After `--list`, tell the user which entry to
pick by its `name`; the selection list supports type-to-search. Ask them to run
`mo uninstall --dry-run` first, which names the uninstaller each app would use.
The vendor's uninstaller decides what it removes inside its own folder, such as
a game library or local saves; warn the user when the app keeps data there. There is no
`--yes` on any Windows command, and no slim command.
```

</details>

#### 缺口

- 未核对外部 CLI 在各发行版及分支的输出
  **影响**：作者指导与实际安装版可能有出入
  **进一步探讨**：在可丢弃环境仅预览并核对精确安装版本，保持测试文件独立。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 预览和对话确认能否约束真实桌面清理？

**研究主题**：效果与总成本、工程质量与复用、缺陷与关键质疑

#### 完整回答

不能从 provider 接线推出强制授权。接线只发正文，实际 shell 权限由 DSH、外部调用工具和操作系统配置决定。Skill 要求读取、预览并确认，明确后续清理重新扫描，以及沙箱中权限不足会让结果失真。新旧目录、预览日志以及终端选择可能另需人工核对。两平台指南都区分部分操作永久移除与可回收；Windows 厂商卸载程序的后果另行决定，不能把程序退出或预览成功当作恢复依据。留独立备份和人工核对的时间没有测量，误删后是否可恢复取决于具体操作。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/index.js:69-74](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/index.js#L69-L74)

挂载仅注册 provider。

```text
export const name = 'dsh-mole'
export const inject = ['skills']

export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

**依据 2 · 作者声明**：[plugins/mole/skills/mole/SKILL.md:48-68](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/SKILL.md#L48-L68)

作者要求预览后确认，指出执行重新扫描与终端交接。

<details>
<summary>查看原文（21行）</summary>

```text
1. **Read before you change.** Answer with the read-only commands first:
   `analyze --json`, `status --json`, `history --json`, `uninstall --list`, and
   every `--dry-run`. They are safe to run without asking.
2. **Preview before every removal.** Run the command with `--dry-run`, read
   the result, and summarize it for the user: total size, the largest groups,
   and for each group whether it is gone for good, goes to the Trash or Recycle
   Bin, or needs a download to rebuild. A preview is a snapshot; the real run
   rescans, so do not promise an exact number.
3. **Get consent before you type a removing command.** Without a terminal,
   `mo clean` and `mo optimize` do not ask for confirmation: they start as soon
   as they are invoked. The consent therefore has to come first, in this
   conversation, after the user has seen the preview. "Why is my disk full" is
   a question, not consent; "go ahead and clean those" after the preview is.
   Consent covers what the preview showed. `mo clean` and `mo optimize` have no
   selection list, so if the user wants only part of it, protect the rest first;
   commands with a list go to the user.
4. **Some steps belong to the user's terminal.** App uninstall, interactive
   selection lists, whitelist editors, and anything that needs an administrator
   password or an elevated shell cannot be completed from an agent. Give the
   user the exact command to run in their own terminal and stop. Never run
   `sudo`, ask for a password, or try to elevate.
```

</details>

**依据 3 · 作者声明**：[plugins/mole/skills/mole/SKILL.md:83-106](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/SKILL.md#L83-L106)

沙箱和无输出时的处理规则。

<details>
<summary>查看原文（24行）</summary>

```text
## 3. If your shell is sandboxed

Many agent hosts deny writes outside the workspace. Mole writes under the home
folder, and removing a file counts as a write, so a sandbox changes what its
output means. The signs are `Operation not permitted` or `No such file or
directory` on `clean-list.txt` or `operations.log`, `audit log unavailable`,
`Unable to create a safe cleanup preview file`, and `top_processes: null` with
`fork/exec /bin/ps: operation not permitted`. On Windows they are `Access to the
path ... is denied` on `.config`, `clean-list.txt` or `app_scan_cache`, and a
bare `Access is denied` in the language of the system. There `mo analyze --json`
and `mo status --json` still work; `mo clean --dry-run`, `mo optimize --dry-run`
and `mo uninstall --list` do not.

- A failed preview is the sandbox, not an empty result and not a Mole bug. Say
  so.
- `mo --version` failing on `.config` on Windows means Mole has never run for
  this user. Running `mo --version` once in their own terminal creates the
  folder, and the read-only commands then work here.
- **Never run a removing command inside the sandbox.** `mo clean` can print
  `Cleanup complete` and exit 0 with nothing removed, because a denied delete
  reads as nothing to clean.
- Ask for wider access through the host's approval flow, for the exact command
  and with the reason, only if the host offers one. Otherwise give the user the
  command for their own terminal and stop. Rule 3 still applies either way.
```

</details>

**依据 4 · 作者声明**：[plugins/mole/skills/mole/references/windows.md:59-66](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/references/windows.md#L59-L66)

永久移除、外部卸载器和可回收操作的差别。

```text

- `mo clean`, `mo purge` and `mo optimize` delete permanently. `mo clean` does
  not empty the Recycle Bin.
- `mo uninstall` runs the app's registered uninstaller, which behaves as that
  vendor wrote it. Afterwards Mole moves a verified leftover install folder to
  the Recycle Bin, never deleting it permanently.
- Files deleted inside the interactive `mo analyze` go to the Recycle Bin.
- `mo installer` moves the `.msi` files the user picks to the Recycle Bin.
```

#### 缺口

- 本机权限、目标漂移与失败恢复无实测
  **影响**：不能据对话文本判断变更受控
  **进一步探讨**：比较隔离环境中的只读权限、拒绝访问和同一预览后目标变化。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些人值得试只读诊断，怎样检查建议有没有帮助？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

有本机 Mole CLI、经常解释磁盘告警的 DSH 用户可以先进行只读诊断。合格结果是定位主要占用、正确报告平台和版本并识别哪些动作需本人在控制台进行。与直接查看 Mole 输出相比，价值在于将清单和决策整理成清楚说明；若只有一次简单查询，系统磁盘设置或直接执行原生只读命令的维护量可能更小。尚未验证的设计是生成具有时限的候选清单，仅在执行前重新核查实际目标仍在受审范围内才允许继续，帮助把会话中的同意绑定到可核结果。对照人工流程，以模拟器复现候选新增、删除和路径变化，观察越范围误判及让正常操作等待的成本。若需要更宽权限才能给出可靠诊断，停在现状说明。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/mole/skills/mole/SKILL.md:48-63](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/SKILL.md#L48-L63)

重扫与确认边界给出未验证设计的理由。

<details>
<summary>查看原文（16行）</summary>

```text
1. **Read before you change.** Answer with the read-only commands first:
   `analyze --json`, `status --json`, `history --json`, `uninstall --list`, and
   every `--dry-run`. They are safe to run without asking.
2. **Preview before every removal.** Run the command with `--dry-run`, read
   the result, and summarize it for the user: total size, the largest groups,
   and for each group whether it is gone for good, goes to the Trash or Recycle
   Bin, or needs a download to rebuild. A preview is a snapshot; the real run
   rescans, so do not promise an exact number.
3. **Get consent before you type a removing command.** Without a terminal,
   `mo clean` and `mo optimize` do not ask for confirmation: they start as soon
   as they are invoked. The consent therefore has to come first, in this
   conversation, after the user has seen the preview. "Why is my disk full" is
   a question, not consent; "go ahead and clean those" after the preview is.
   Consent covers what the preview showed. `mo clean` and `mo optimize` have no
   selection list, so if the user wants only part of it, protect the rest first;
   commands with a list go to the user.
```

</details>

**依据 2 · 作者声明**：[plugins/mole/skills/mole/SKILL.md:113-128](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/skills/mole/SKILL.md#L113-L128)

任务到只读诊断、人工操作和用户文件范围的分流。

<details>
<summary>查看原文（16行）</summary>

```text
| The user asks | Read first | Then |
|---|---|---|
| "What is using my disk?" | `mo analyze --json`, then `mo analyze --json <path>` on the largest entries | Map each large entry to the command below that handles it; say plainly when none does (documents, media, VMs) |
| "Free up space" | `mo clean --dry-run` and its path list | After consent, `mo clean` |
| "Remove this app" | `mo uninstall --list` | Per reference; the final uninstall runs in the user's terminal |
| "Clean old projects" | `mo purge --dry-run` | Per reference |
| "My computer is slow" | `mo status --json`, plus a short `--watch` sample if one snapshot is not enough | Name the process or resource; offer `mo optimize --dry-run` only when maintenance fits the finding |
| "Did Mole delete my file?" | `mo history --json --limit 200` | Match the path and anything under it, then offer to protect it. If the oldest entry returned is newer than the date in question, read the log file named in `logs`. No match means Mole has no record of it, not that Mole did not touch it. Stop there: do not search other logs, the Trash or the user's folders |
| "Keep this folder" | The whitelist section of the reference | Never a hand-made exclusion |

When explaining a disk analysis, map what you found: cache directories
(`cleanable: true`), logs and leftovers of deleted apps go to `clean`; build
output and dependency folders inside projects go to `purge`; installed apps go
to `uninstall`. Documents, photos, media libraries, virtual machines and device
backups are the user's data: report their size and location and let the user
decide, since no Mole command removes them.
```

</details>

**依据 3 · 源码核查**：[plugins/mole/index.js:40-74](https://github.com/tw93/Mole/blob/37861845c9c04a6176716003c86408e98cbbd66e/plugins/mole/index.js#L40-L74)

没有候选授权对象或执行接口。

<details>
<summary>查看原文（35行）</summary>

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
  },
}

export const name = 'dsh-mole'
export const inject = ['skills']

export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

</details>

#### 缺口

- 收益、误判及权限流程未量化
  **影响**：只读采用建议限于明确人群和任务
  **进一步探讨**：比较命令解释的正确率、用户交接次数和误读上限。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
