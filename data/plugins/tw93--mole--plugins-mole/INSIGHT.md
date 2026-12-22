# Mole DSH Skill

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e6a4a37](https://github.com/tw93/Mole/tree/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole)

<!-- BEGIN META -->
[![GitHub ★ 78,744](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=78%2C744&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tw93/Mole) [![npm 30d 15,351](https://img.shields.io/static/v1?label=npm+30d&message=15%2C351&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mole) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mole)
<!-- END META -->

> **功能**：Cordis 挂载 skills provider，将本地 Mole CLI 的平台化维护手册交给 DSH 会话；执行能力仍在本机 CLI。

> **亮点**：技能为本机重复磁盘告警提供可调用手册，先识别 CLI 平台和版本，再把占用、状态和历史组织成解释。[Q01](#research-q01)

> **主要限制**：DSH Host 只注册维护指导，授权仍由使用者和执行环境落实。预览可能因沙箱写入失败，成功时也只表示候选；实际扫描范围与 Windows 厂商卸载器后果仍需核对。[Q02](#research-q02)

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
  - [Q01 · DSH 入口给用户的重复任务增加什么，实际承担什么？](#detail-section-11)
  - [Q02 · 预览、沙箱和卸载器的哪些限制会影响采用？](#detail-section-12)
  - [Q03 · 何时比系统存储及 CLI 输出手审更值得使用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理一台 macOS 或 Windows 工作机的人，在升级或空间告警时反复判断哪些缓存值得处理。

原先打开系统存储界面或直接读 Mole 诊断和预览，自行辨认缓存、个人文件和重下载代价。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Skill | 解释诊断和预览 | 本机 CLI，正式删除单独确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis 挂载 skills provider，将本地 Mole CLI 的平台化维护手册交给 DSH 会话；执行能力仍在本机 CLI。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |
| 匹配平台的 Mole CLI 和本机读取权限 | 实际诊断必需 | 提供扫描输出 | 停在已有样本解释，不推断本机空间 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 原先打开系统存储界面或直接读 Mole 诊断和预览，自行辨认缓存、个人文件和重下载代价。 | 确认原状态 |
| 检查代表路径 | 反复处理磁盘告警的人可先取合成只读回执检查解释。 | 正文收敛结论、避免重复求和及区分缺失。 |
| 对照和恢复 | 就四个合成回执与原生说明独立评估大小、失败标记及解释时间。 | 把未知判成零时退出试用。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地 CLI 与安全样本 | 核对版本 | 准备时间未知 |
| 持续 | 双平台规则与版本兼容 | 复核候选和未知项 | 工时未测 |
| 恢复 | 回系统存储或原始输出 | 解释预览失败 | 恢复耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 技能为本机重复磁盘告警提供可调用手册，先识别 CLI 平台和版本，再把占用、状态和历史组织成解释。 | 跨版本报告是否可靠。 |
| 假设目标 | 未验证假设：用平台手册整理预览和未知项，可减少重复确认时间。 | 缺少使用频率、同一告警的处理耗时及误判率。 |

> **思考**：DSH Host 只注册维护指导，授权仍由使用者和执行环境落实。预览可能因沙箱写入失败，成功时也只表示候选；实际扫描范围与 Windows 厂商卸载器后果仍需核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：技能为本机重复磁盘告警提供可调用手册，先识别 CLI 平台和版本，再把占用、状态和历史组织成解释。[Q01](#research-q01)

Skill 的权限提示、系统识别和终端交接能为解释流程划界。Host provider 不介入命令执行，本地预览与实际清除之间没有由此子包强制执行的授权事务。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

DSH Host 只注册维护指导，授权仍由使用者和执行环境落实。预览可能因沙箱写入失败，成功时也只表示候选；实际扫描范围与 Windows 厂商卸载器后果仍需核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用合成回执核对尺寸、许可提示和预览失败。真实处理交给用户及现有权限流程，缺少可靠预览则回系统存储界面。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 plugins/mole/cordis.patch.yml、plugins/mole/index.js、plugins/mole/skills/mole/SKILL.md、plugins/mole/package.json、plugins/mole/skills/mole/references/macos.md、plugins/mole/skills/mole/references/windows.md 及固定范围 inventory；组件：plugins/mole。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包及平台手册，未运行 Mole、DSH、系统命令或真实删除。
- 下一步：就四个合成回执与原生说明独立评估大小、失败标记及解释时间。

**分析版本**

- **仓库**：[tw93/Mole](https://github.com/tw93/Mole)
- **版本号**：0.1.11（[固定提交 e6a4a37](https://github.com/tw93/Mole/tree/e6a4a372dd94582edebceab7997f96ce5dea38b2)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：按同一平台的指导分别显示预览来源、未知项与预计处理方式，可减少重复确认及误读；对照只用合成回执。[Q03](#research-q03)

就四个合成回执与原生说明独立评估大小、失败标记及解释时间。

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

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 118](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=118&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 116](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=116&color=737b86&logo=github)](https://github.com/tw93/Mole/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：反复收到磁盘告警的人能否在 DSH 获得可核对的清理建议，并区分当前机器候选和删除结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 入口给用户的重复任务增加什么，实际承担什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

技能为本机重复磁盘告警提供可调用手册，先识别 CLI 平台和版本，再把占用、状态和历史组织成解释。发布包确实注册 provider，并由本地资源读取正文。这个入口不替代 CLI，不构成宿主权限产品。与系统存储或直接预览对照后，合格结果是能指出一项实际候选的大小与限制，区别未知或失败结果，并在未明确同意时停在报告。 插件以技能目录为资源基址，允许模型和用户调用。列举和取正文都会读文件，若头部缺少双引号包裹的触发说明，解析会抛错。相对手工查文档，它把平台判断和失败处理一起交给会话，不能保证模型遵守。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/cordis.patch.yml:1-3](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/cordis.patch.yml#L1-L3)

插入 dsh-mole。

```text
- insert:
    - id: mole
      name: dsh-mole
```

**依据 2 · 源码核查**：[plugins/mole/index.js:36-66](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/index.js#L36-L66)

bundle provider 实际读技能，声明双入口。

<details>
<summary>查看原文（31行）</summary>

```text
async function loadSkill() {
  return parseSkill(await readFile(SKILL_FILE, 'utf8'))
}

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
```

</details>

**依据 3 · 源码核查**：[plugins/mole/index.js:69-74](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/index.js#L69-L74)

skills 服务实接。

```text
export const name = 'dsh-mole'
export const inject = ['skills']

export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

**依据 4 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:20-43](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/SKILL.md#L20-L43)

平台、版本和读写责任。

<details>
<summary>查看原文（24行）</summary>

```text
Mole (`mo`) is a maintenance CLI with two editions: **Mole CLI (macOS)** and **Mole CLI (Windows)**. It deletes real files on the user's machine. Inspect first, show what would change, and let the user decide. Nothing is removed without the user seeing and approving the preview.

## 1. Identify the edition

Run `mo --version`. The second line names the OS (`macOS: …` or `Windows: …`). Read only that reference and use only its commands:

- macOS: [references/macos.md](references/macos.md)
- Windows: [references/windows.md](references/windows.md)

Mole CLI (Linux) on the `linux` branch is not covered here yet; on Linux, point the user to https://github.com/tw93/Mole/tree/linux#readme instead of running macOS commands.

Flags, JSON fields and Trash/Recycle Bin behavior differ between editions; never carry a command across. If the installed version is older than the reference or rejects a flag, run `mo <command> --help` and trust it over this skill.

If `mo` is missing, detect the OS (`uname` -> `Darwin`; PowerShell `$env:OS` -> `Windows_NT`) and offer that reference's install command. Install only after the user agrees.

## 2. Rules

1. **Read before changing.** Start with read-only commands (`analyze --json`, `status --json`, `history --json`, `uninstall --list`, and `--dry-run`); they are safe to run without asking.
2. **Preview before every removal.** Run `--dry-run` and summarize total size, largest groups, and whether each group is deleted permanently, moved to Trash/Recycle Bin, or needs a redownload. Previews are snapshots; real runs rescan, so never promise an exact total.
3. **Get explicit consent after the preview.** Without a terminal, `mo clean` and `mo optimize` run immediately with no prompt. Ask in conversation after showing the preview ("why is my disk full" is not consent). Consent covers only what was previewed; to skip part of `clean` or `optimize`, whitelist it first.
4. **Hand terminal-only steps to the user.** Interactive selection lists, app uninstall, whitelist editors, and anything needing sudo or elevation cannot run from an agent. Give the exact command for the user's terminal and stop. Never run `sudo`, ask for passwords, or elevate.
5. **Stay on documented surfaces.** Never parse full-screen TUI frames, invent unlisted flags (`--yes`, `--force`), or fall back to `rm`, `find -delete`, or `Remove-Item` for skipped or protected paths. A skip is Mole's answer.
6. **Leave Mole itself alone.** Never run `mo update`, `mo remove`, nightly installs, or config edits unless explicitly asked.
7. **Stay out of personal files.** Answer from Mole's output and logs only. Do not list or `find`/`mdfind` personal folders, repeat file names from documents/photos unless asked, or rerun `mo` with a different `HOME`.
```

</details>

**依据 5 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:68-85](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/SKILL.md#L68-L85)

正文收敛结论、避免重复求和及区分缺失。

<details>
<summary>查看原文（18行）</summary>

```text
## 5. Where your judgment helps

Mole decides what is safe; you help decide what is worth removing today. Your judgment only ever narrows: rank, explain, warn and advise keeping, never widen scope beyond Mole's preview.

- **Start from the goal.** If `status` shows plenty of free space, say cleanup is unnecessary. Given a target ("30 GB for an OS update"), suggest the smallest set of steps that reaches it.
- **Rank by regret, not size.** Offline-rebuildable logs/caches first; redownloadable package/container/model caches second; anything the user might miss last.
- **Separate reading from measurement.** You may identify what tool owns a folder, but label it as your inference, say "unknown" instead of guessing, and rely on `--dry-run` (not Mole's source) for coverage.
- **Check previews against context.** Flag items the user likely cares about (active projects, running tools, costly downloads, Trash contents) and offer the whitelist first.
- **Never sum overlapping `analyze` sizes.** Entries nest and include non-cleanable data; only a preview total answers how much can be freed.
- **Diagnose slowness carefully.** Compare 2-3 samples before blaming an app, consider indexing/backups/thermal throttling, and call causes likely unless sustained.
- **Point to native tools for uncovered data.** For Xcode archives, container images or photo libraries, name that app's own setting or command rather than `rm`.

## 6. Reporting

- Lead with the conclusion, then concise recommendations and reasons; keep Mole measurements distinct from your inferences.
- Quote Mole's own sizes, counts, and `partial`/`unavailable` markers (never substitute `du` or `Get-ChildItem`); a partial scan is a lower bound.
- After a real run, check the summary and `mo history --json --limit 1`, report removed/failed/skipped items, and never retry deliberate skips.

```

</details>

**依据 6 · 源码核查**：[plugins/mole/package.json:5-16](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/package.json#L5-L16)

包根导出本地入口。

<details>
<summary>查看原文（12行）</summary>

```text
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json",
    "./.claude-plugin/icon.png": "./.claude-plugin/icon.png"
  },
  "icon": "./.claude-plugin/icon.png",
  "files": [
    "index.js",
    "cordis.patch.yml",
```

</details>

**依据 7 · 源码核查**：[plugins/mole/package.json:36-40](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/package.json#L36-L40)

声明补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
```

**依据 8 · 源码核查**：[plugins/mole/index.js:18-34](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/index.js#L18-L34)

解析带引号的字段，缺少字段会中断加载。

<details>
<summary>查看原文（17行）</summary>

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
}
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 预览、沙箱和卸载器的哪些限制会影响采用？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主只注册 Skill 指导，明确同意和终端交接由实际使用者与执行环境落实。预览可能因写本机配置目录失败；这时应报告无法形成候选，还要识别 Windows 安装清单等动作会写本地缓存。macOS 指南要求同时查卸载预览拟删和保留的个人数据，Windows 清单无法规定第三方卸载器的数据后果。预览是当时的候选，实际操作会重新扫描；它既不能证明操作完成，也不能保证最终范围可恢复。CLI 行为版本区分来自固定作者手册，本轮未运行。 macOS 手册对 1.77.0 的多路径分析按行描述结果，任一路径失败会使整次退出码为 1。应逐项保留成功记录，部分扫描只报下界，失败项记为未知，不能把嵌套路径大小相加或当作可释放量。duration_ms 只表示扫描耗时。复用该手册时应同时保留版本与路径状态，换一款工具得重新核对字段。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:35-52](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/SKILL.md#L35-L52)

许可、沙箱和失败状态。

<details>
<summary>查看原文（18行）</summary>

```text
## 2. Rules

1. **Read before changing.** Start with read-only commands (`analyze --json`, `status --json`, `history --json`, `uninstall --list`, and `--dry-run`); they are safe to run without asking.
2. **Preview before every removal.** Run `--dry-run` and summarize total size, largest groups, and whether each group is deleted permanently, moved to Trash/Recycle Bin, or needs a redownload. Previews are snapshots; real runs rescan, so never promise an exact total.
3. **Get explicit consent after the preview.** Without a terminal, `mo clean` and `mo optimize` run immediately with no prompt. Ask in conversation after showing the preview ("why is my disk full" is not consent). Consent covers only what was previewed; to skip part of `clean` or `optimize`, whitelist it first.
4. **Hand terminal-only steps to the user.** Interactive selection lists, app uninstall, whitelist editors, and anything needing sudo or elevation cannot run from an agent. Give the exact command for the user's terminal and stop. Never run `sudo`, ask for passwords, or elevate.
5. **Stay on documented surfaces.** Never parse full-screen TUI frames, invent unlisted flags (`--yes`, `--force`), or fall back to `rm`, `find -delete`, or `Remove-Item` for skipped or protected paths. A skip is Mole's answer.
6. **Leave Mole itself alone.** Never run `mo update`, `mo remove`, nightly installs, or config edits unless explicitly asked.
7. **Stay out of personal files.** Answer from Mole's output and logs only. Do not list or `find`/`mdfind` personal folders, repeat file names from documents/photos unless asked, or rerun `mo` with a different `HOME`.

## 3. If your shell is sandboxed

Agent sandboxes often block writes outside the workspace. Because Mole writes under the home directory and deletes files, sandbox denials look like: `Operation not permitted` / `No such file or directory` on `clean-list.txt` or `operations.log`, `audit log unavailable`, `Unable to create a safe cleanup preview file`, `top_processes: null` (`fork/exec /bin/ps: operation not permitted`), or on Windows `Access to the path ... is denied` on `.config`, `clean-list.txt` or `app_scan_cache`.

- **What still works:** `mo analyze --json`, `mo status --json`, `mo history --json`, and on macOS `mo uninstall --list`. Without `top_processes`, say the CPU owner is unknown and hand the user `mo status`.
- **What fails:** `mo clean --dry-run`, `mo optimize --dry-run`, and on Windows `mo uninstall --list` (writes `app_scan_cache`). Treat a failed preview as a sandbox block, never as an empty result or Mole bug.
- **Windows first run:** `mo --version` failing on `.config` means Mole has never initialized for this user; ask them to run `mo --version` once in their terminal.
- **Never run a removing command in a sandbox.** A denied delete can report `Cleanup complete` with exit 0 and nothing removed. Either request host approval for the exact command with the reason, or hand the command to the user's terminal. Rule 3 still applies.
```

</details>

**依据 2 · 作者声明**：[plugins/mole/skills/mole/references/macos.md:34-46](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/references/macos.md#L34-L46)

个人数据选取和 Trash 边界。

<details>
<summary>查看原文（13行）</summary>

```text
| `mo clean --external <volume>` | Removes `.DS_Store`, `._*`, `.TemporaryItems` on a mounted external volume (never its Trash); preview with `--dry-run` | Agent after consent |

- **Uninstall arguments:** pass `uninstall_name` from `--list`, one or more (`mo uninstall slack zoom`). Never suggest `--permanent` unless the user asks to bypass the Trash.
- **Admin access:** never run `sudo`. When a preview shows system items needing sudo, let the user choose before running: either they run `mo clean` / `mo optimize` in their terminal (covers both levels in one pass) or you run user-level only. Do not run both.
- **Purge:** takes no path argument (`mo purge --help` shows scanned roots; `mo purge --paths` edits them). `--yes` skips artifacts with file activity in the last 7 days, unverified activity, or cloud-synced roots. For selective cleanup, hand the user `mo purge`.
- **Uninstall personal data:** data under the app's own identifier starts selected and name-matched data stays kept (1.75.0 and older keep all personal data). `--with-data` selects all (except held-back browser/VM/game/App Group stores); `--keep-data` selects none. Show both "Personal data to remove" and "Personal data kept" lists from the dry run, and ask the user to quit running apps first.

## What can be undone

- `mo clean`, `mo purge`, `mo installer` and `mo optimize` delete permanently.
- `mo uninstall` moves apps and leftovers to the Trash unless `--permanent` is passed. `mo slim` moves the original app to the Trash after verifying code signing and Gatekeeper; an app update restores the Intel slice.
- `mo purge` removes offline-rebuildable build output (`target/`, `build/`, `dist/`, `.next/`) and redownloadable dependency directories (`node_modules/`, `Pods/`, `venv/`, `vendor/`). Say which kind each candidate is. Authored content is protected; unverified probes keep the target.
- `mo clean` empties `~/.Trash` unless protected in `mo clean --whitelist`. Mention this in every clean preview.
```

</details>

**依据 3 · 作者声明**：[plugins/mole/skills/mole/references/windows.md:31-43](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/references/windows.md#L31-L43)

厂商卸载器和回收站差异。

<details>
<summary>查看原文（13行）</summary>

```text
| `mo uninstall --dry-run` | 1.44.0+: prints app inventory and exits 0 off-console; opens list naming each uninstaller with one | Agent |
| `mo uninstall` | Selection list, then each app's uninstaller | User |
| `mo clean --whitelist` | Opens whitelist in Notepad and waits | User, or edit file below |
| `mo purge --paths` | Interactive editor | User |

- **Uninstall:** takes no app name. After `--list`, give the user the `name` to pick (list supports type-to-search) and suggest `mo uninstall --dry-run` first. Vendor uninstallers decide what they delete inside their install folder (warn about game libraries or local saves). There is no `--yes` and no `slim` command on Windows.
- **Elevation:** the user opens an elevated PowerShell ("Run as administrator"); the agent never elevates. A separate admin account has its own `%USERPROFILE%`, whitelist, logs and path list.

## What can be undone

- `mo clean`, `mo purge` and `mo optimize` delete permanently. `mo clean` never empties the Recycle Bin.
- `mo uninstall` runs the vendor uninstaller, then moves any verified leftover install folder to the Recycle Bin.
- Interactive `mo analyze` deletes and `mo installer` move chosen files to the Recycle Bin.
```

</details>

**依据 4 · 源码核查**：[plugins/mole/index.js:69-74](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/index.js#L69-L74)

Host 能力仅注册技能。

```text
export const name = 'dsh-mole'
export const inject = ['skills']

export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

**依据 5 · 作者声明**：[plugins/mole/skills/mole/references/macos.md:48-52](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/references/macos.md#L48-L52)

作者列明扫描状态、版本与逐路径失败格式。

```text
## JSON surfaces

**`mo analyze --json [path]`.** Put `--json` before the path (1.76.0 and older ignore a flag after it). Returns `{scan_status, path, overview, total_size, total_files, duration_ms, large_files[], entries[]}` (`duration_ms` from 1.77.0) where `large_files` has `{name, path, size}` and `entries` has `{scan_status, name, path, size, is_dir, insight, cleanable, last_access}` (bytes). `scan_status` is `complete`, `partial` (lower bound) or `unavailable` (unknown, not zero). Without a path it scans overview locations; `insight: true` marks heavy areas (e.g. iOS backups) and `cleanable: true` marks recognized caches. From 1.77.0 several paths print one JSON object per line, a failed path as `{path, error}`, and the run exits 1 if any failed.

**`mo status --json`.** Returns `{health_score, health_score_msg, cpu, memory (with pressure), disks[], disk_io, network[], batteries[], thermal, top_processes[], trash_size, trash_approx, zombie_count, zombie_parents[], ...}` (`trash_approx` is true when the 2s `~/.Trash` walk timed out or hit unreadable entries). Auto-switches to JSON off a TTY, but pass `--json` anyway. Bound `--watch` (e.g. `mo status --watch --interval 1s | head -n 10`; macOS lacks `timeout`).
```

#### 缺口

- 真实命令对旧版本、不同权限和卸载器的数据效果未验证。
  **影响**：不可依据说明或退出码承诺删除范围与可恢复性。
  **进一步探讨**：仅用可弃样本和历史回执先比较正确的报告和失败识别。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时比系统存储及 CLI 输出手审更值得使用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：按平台手册整理预览和未知项，可减少重复确认时间。首次核 CLI 版本、本机 shell 和受限环境；持续复核 CLI 更新后字段、候选和资料；预览失败回退系统存储界面或本人阅读输出。用合成告警和一次预览失败分别对照结论正确率、解释耗时与恢复过程。现金、人工、持续维护和实际节约均未实测。 试用仅比较同一组完整、部分、混合路径失败与预览写入受阻的合成输出，交替采用原手册和会话解释。若任一失败被报成零，或正确率不增且耗时未降，停止采用，移除技能并回到手工判读。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:45-52](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/SKILL.md#L45-L52)

预览失败与手工交接

```text
## 3. If your shell is sandboxed

Agent sandboxes often block writes outside the workspace. Because Mole writes under the home directory and deletes files, sandbox denials look like: `Operation not permitted` / `No such file or directory` on `clean-list.txt` or `operations.log`, `audit log unavailable`, `Unable to create a safe cleanup preview file`, `top_processes: null` (`fork/exec /bin/ps: operation not permitted`), or on Windows `Access to the path ... is denied` on `.config`, `clean-list.txt` or `app_scan_cache`.

- **What still works:** `mo analyze --json`, `mo status --json`, `mo history --json`, and on macOS `mo uninstall --list`. Without `top_processes`, say the CPU owner is unknown and hand the user `mo status`.
- **What fails:** `mo clean --dry-run`, `mo optimize --dry-run`, and on Windows `mo uninstall --list` (writes `app_scan_cache`). Treat a failed preview as a sandbox block, never as an empty result or Mole bug.
- **Windows first run:** `mo --version` failing on `.config` means Mole has never initialized for this user; ask them to run `mo --version` once in their terminal.
- **Never run a removing command in a sandbox.** A denied delete can report `Cleanup complete` with exit 0 and nothing removed. Either request host approval for the exact command with the reason, or hand the command to the user's terminal. Rule 3 still applies.
```

**依据 2 · 源码核查**：[plugins/mole/skills/mole/SKILL.md:72-85](https://github.com/tw93/Mole/blob/e6a4a372dd94582edebceab7997f96ce5dea38b2/plugins/mole/skills/mole/SKILL.md#L72-L85)

减少误读的具体规则。

<details>
<summary>查看原文（14行）</summary>

```text
- **Start from the goal.** If `status` shows plenty of free space, say cleanup is unnecessary. Given a target ("30 GB for an OS update"), suggest the smallest set of steps that reaches it.
- **Rank by regret, not size.** Offline-rebuildable logs/caches first; redownloadable package/container/model caches second; anything the user might miss last.
- **Separate reading from measurement.** You may identify what tool owns a folder, but label it as your inference, say "unknown" instead of guessing, and rely on `--dry-run` (not Mole's source) for coverage.
- **Check previews against context.** Flag items the user likely cares about (active projects, running tools, costly downloads, Trash contents) and offer the whitelist first.
- **Never sum overlapping `analyze` sizes.** Entries nest and include non-cleanable data; only a preview total answers how much can be freed.
- **Diagnose slowness carefully.** Compare 2-3 samples before blaming an app, consider indexing/backups/thermal throttling, and call causes likely unless sustained.
- **Point to native tools for uncovered data.** For Xcode archives, container images or photo libraries, name that app's own setting or command rather than `rm`.

## 6. Reporting

- Lead with the conclusion, then concise recommendations and reasons; keep Mole measurements distinct from your inferences.
- Quote Mole's own sizes, counts, and `partial`/`unavailable` markers (never substitute `du` or `Get-ChildItem`); a partial scan is a lower bound.
- After a real run, check the summary and `mo history --json --limit 1`, report removed/failed/skipped items, and never retry deliberate skips.

```

</details>

#### 缺口

- 缺少使用频率、同一告警的处理耗时及误判率。
  **影响**：当前材料只能说明指导和可核验候选，解释是否更快、实际误判率及维护成本均待测。
  **进一步探讨**：就四个合成回执与原生说明独立评估大小、失败标记及解释时间。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
