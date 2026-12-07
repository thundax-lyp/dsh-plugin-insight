# BrowserSkill for DeepSeek Harness

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7dece66](https://github.com/Tencent/BrowserSkill/tree/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill)

<!-- BEGIN META -->
[![GitHub ★ 10,949](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C949&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tencent/BrowserSkill) [![npm 30d 55,060](https://img.shields.io/static/v1?label=npm+30d&message=55%2C060&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/browser-skill-dsh-plugin) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/browser-skill-dsh-plugin)
<!-- END META -->

> **功能**：将 BrowserSkill 技能接入 DeepSeek Harness，并提供外部浏览器 CLI 与扩展的准备指引。

> **亮点**：在 DSH 宿主及 Agent 作用域按需提供同一套 BrowserSkill 指引，结合本机发现为新会话补充安装提示。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：技能可见、CLI 文件存在、扩展已连接和目标页正确是四个独立条件；已有会话还可能保存旧的准备提示。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · DSH 用户能复用什么，不必再手工做哪一步？](#detail-section-11)
  - [Q02 · 如何辨认缺 CLI 与浏览器扩展不可用？](#detail-section-12)
  - [Q03 · 浏览器运行目标如何与 DSH 会话关联？](#detail-section-13)
  - [Q04 · 哪种试用可控，什么改进值得验证？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 BrowserSkill 环境的开发者可在 DSH 会话中只读核对获准的测试页面。[Q01](#research-q01)

普通浏览器能完成同一核读，浏览器 CLI 可以独立使用；本包增加 DSH 原生技能接入和准备线索。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 统一技能 | 提示当前会话的 BrowserSkill 操作 | 宿主 skills 必需 |
| 准备分支 | 对缺失 CLI 提示本地准备 | 扩展及运行时仍需单独核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH skills | 是 | 显示会话技能 | 转普通浏览器 |
| 已有外部 CLI 和扩展连接 | 浏览任务必需 | 页面读取和显示 | 保留未准备状态 |
| 无登录测试页 | 采用边界 | 控制目标范围 | 暂停 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核对命令来源和扩展状态 | 两者可与 profile 配对 |
| 查看 | 在隔离会话读取获准页面 | 标题与内容相符 |
| 退出 | 结束外部任务 | 查会话和任务已退出 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地制品空间未计量 | 配 CLI、扩展和 host | 未运行 |
| 持续 | 模型与浏览进程消耗未知 | 复核实际目标 | 时长未知 |
| 恢复 | 进程清理时间未知 | 核对外部任务 | 不重复提交 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 技能接入 | 已注册 host 和 Agent | 实际客户端呈现 |
| 目标核对 | CLI 区分调用范围 | 浏览器环境隔离 |
| 退出 | 支持回到原生浏览器流程 | 运行进程退出完整性 |

> **思考**：技能可见、CLI 文件存在、扩展已连接和目标页正确是四个独立条件；已有会话还可能保存旧的准备提示。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 宿主及 Agent 作用域按需提供同一套 BrowserSkill 指引，结合本机发现为新会话补充安装提示。[Q01](#research-q01) [Q02](#research-q02)

子包运行时和统一技能分发分开，外部 CLI 的 PATH 处理及任务状态不能通过宿主技能卸载验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

技能可见、CLI 文件存在、扩展已连接和目标页正确是四个独立条件；已有会话还可能保存旧的准备提示。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在不含账号资料的测试实例读一页自有样稿，核对扩展、页面和外部任务。如果其中一项无法确认，用普通浏览器继续。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 DSH 技能挂载及本机探测，同仓 CLI 确有会话键解析；外部发布版本、真实扩展和宿主未运行。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin-browserskill/scripts/build-bundle.mjs、packages/dsh-plugin-browserskill/src/index.mts、packages/dsh-plugin-browserskill/src/skill.mts、packages/dsh-plugin-browserskill/README.md、packages/dsh-plugin-browserskill/src/env.mts、crates/bsk-cli/src/daemon/scopes.rs 及固定范围 inventory；组件：packages/dsh-plugin-browserskill。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包及同仓作用域解析；未安装或运行 CLI、扩展、宿主或任务，仓库其它更新不归为子包改动。
- 下一步：在两个低权限测试会话核对各自标题、工具发现和最终退出，比较有无回执时的目标错配。[Q04](#research-q04)

**分析版本**

- **仓库**：[Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill)
- **版本号**：0.6.0（[固定提交 7dece66](https://github.com/Tencent/BrowserSkill/tree/7dece6663da6ec7516ad2af7293d80b413b518ac)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验用任务标识、实际页面和关闭回执一起核对结果和退出，比较是否减少错页与未退出。尚未验证。[Q04](#research-q04)

在两个低权限测试会话核对各自标题、工具发现和最终退出，比较有无回执时的目标错配。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 2 | 181 | 150 | 11 | — |
| .md | source | 1 | 80 | — | — | 706 |
| .mts | source | 3 | 358 | 273 | 43 | — |
| .ts | test | 1 | 283 | 231 | 16 | — |
| .ts | source | 1 | 8 | 7 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 63](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=63&color=737b86&logo=github)](https://github.com/Tencent/BrowserSkill/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 74](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=74&color=737b86&logo=github)](https://github.com/Tencent/BrowserSkill/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 88](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=88&color=737b86&logo=github)](https://github.com/Tencent/BrowserSkill/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在普通 DSH 会话核读获准测试网页时，如何分别核对技能、CLI、扩展和任务的状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 用户能复用什么，不必再手工做哪一步？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

想在 DSH 核读本地测试页文字的开发者，原本可用独立浏览器和 CLI，或者手工安装 BrowserSkill 技能。子包的贡献是把项目标准技能和资源作为 DSH 原生 Skill 分发，宿主运行时与 Agent 生命周期分别登记，初次缺 CLI 时多一段准备提示；页面读取仍由原有 CLI、后台服务及浏览器扩展承担。已登记的两组作用域是技能提示分发范围，不能用于证明浏览器标签已隔离。合格结果是当前会话找到技能、验证目标是获准页面并交回页面真实标题或文本。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-browserskill/scripts/build-bundle.mjs:23-34](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/scripts/build-bundle.mjs#L23-L34)

从同仓统一技能生成嵌入内容。

<details>
<summary>查看原文（12行）</summary>

```text
  chmodSync(join(pkgRoot, "bin", "install-bsk.mjs"), 0o755);
}

mkdirSync(join(pkgRoot, "src"), { recursive: true });
const banner =
  "// GENERATED by scripts/build-bundle.mjs — do not edit.\n" +
  "// Source: crates/bsk-cli/skill/SKILL.md; references load on demand from resourceBase.\n";
writeFileSync(
  join(pkgRoot, "src", "skill-content.generated.mts"),
  `${banner}export const BSK_SKILL_NAME = ${JSON.stringify(name)};\n` +
    `export const BSK_SKILL_DESCRIPTION = ${JSON.stringify(description)};\n` +
    `export const BSK_SKILL_MARKDOWN = ${JSON.stringify(content)};\n`,
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-browserskill/src/index.mts:33-55](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/src/index.mts#L33-L55)

入口同时挂载 host 与 Agent 范围。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config: Partial<PluginConfig> = {}): void {
  const bskPath = config.bskPath ?? "bsk";
  const restorePath = ensureBskInPath(bskPath);
  const disposers: (() => void)[] = [restorePath];

  if (typeof (ctx as { effect?: unknown }).effect === "function") {
    ctx.effect(() => () => {
      for (const dispose of [...disposers].reverse()) {
        dispose();
      }
      disposers.length = 0;
    });
  }

  if (typeof (ctx as { inject?: unknown }).inject === "function") {
    ctx.inject(["skills"], (injected) => {
      injected.effect(() => registerBskSkill(injected, bskPath));
    });
  } else {
    disposers.push(registerBskSkill(ctx, bskPath));
  }

  disposers.push(armAgentScopedBskSkill(ctx, bskPath));
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-browserskill/src/skill.mts:65-82](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/src/skill.mts#L65-L82)

直接登记内容与资源路径。

<details>
<summary>查看原文（18行）</summary>

```text
export function registerBskSkill(ctx: Context, bskPath?: string): () => void {
  const skills = (ctx as { get?: (name: string) => unknown }).get?.("skills") as
    | SkillsLike
    | undefined
    | null;
  if (skills == null || typeof skills.register !== "function") {
    return () => {};
  }
  return skills.register({
    name: BSK_SKILL_NAME,
    description: BSK_SKILL_DESCRIPTION,
    content: buildDshSkillContent(bskPath),
    source: "bundled",
    resourceBase: {
      kind: "directory",
      path: SKILL_DIRECTORY,
    },
  });
```

</details>

**依据 4 · 作者声明**：[packages/dsh-plugin-browserskill/README.md:66-70](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/README.md#L66-L70)

作者描述外部 CLI、扩展及替代接法。

```text
## How it works

- **Unified CLI runtime:** Uses DSH's shell execution tool to run `bsk` commands (`bsk open`, `bsk click`, `bsk fill`, `bsk sync`, `bsk close`) with full support for shared control, full-page screenshots, structured extraction, file upload/download, task video recording, recipes, and website debugging.
- **Automatic session scoping:** The `bsk` daemon recognizes `DSH_SESSION_ID` automatically so concurrent conversations and subagents keep isolated browser scopes without manual `--session` flags.
- **MCP alternative:** For restricted profiles without shell execution, connect `bsk mcp` through `@deepseek-ai/dsh-mcp-client` instead (see [MCP setup](https://github.com/Tencent/BrowserSkill/blob/main/docs/mcp.md)).
```

#### 缺口

- 未在目标 DSH host 同时核对技能显示和页面内容。
  **影响**：实际跨工具切换与任务时长未知。
  **进一步探讨**：用两页内容可辨识的自有测试站核对标题和正文。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 如何辨认缺 CLI 与浏览器扩展不可用？

**研究主题**：工程质量与复用、依赖、兼容与流程

#### 完整回答

入口只用文件探测判断 CLI 路径是否存在，找不到才给本地安装器和扩展诊断提示；这一步没有自行运行 CLI。默认本地目录会追加到 PATH，默认模式返回空清理；显式目录则可前置且清理时过滤该目录，不能把这些动作笼统称为恢复原 PATH。Agent 注册内容在登记时按当时文件状态生成，新 Agent 可获得更新后的提示，但同一 Agent 重新显示旧准备提示时应单独查实际工具是否安装。即便 CLI 文件存在，扩展和后台服务仍可能未运行。Windows 图形宿主约束是作者给的运行边界，本轮没有运行或更改宿主管理。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-browserskill/src/env.mts:49-73](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/src/env.mts#L49-L73)

文件和执行位只作为存在性证据。

<details>
<summary>查看原文（25行）</summary>

```text
/**
 * Synchronously locate the `bsk` binary without spawning a child process or daemon.
 * Returns the resolved executable path when present, or `null` when missing.
 */
export function resolveBskExecutable(bskPath?: string): string | null {
  const env = process.env;
  const isWin = process.platform === "win32";
  const home = resolveHomeDir(env);
  const exeName = isWin ? "bsk.exe" : "bsk";

  if (!isDefaultBskCommand(bskPath)) {
    const target = resolve(expandHome(bskPath!.trim(), home));
    try {
      const stat = statSync(target);
      if (stat.isDirectory()) {
        const inDir = join(target, exeName);
        return isExecutableFile(inDir) ? inDir : null;
      }
      if (stat.isFile()) {
        return isExecutableFile(target) ? target : null;
      }
    } catch {
      if (isWin && !target.toLowerCase().endsWith(".exe")) {
        const withExe = `${target}.exe`;
        if (isExecutableFile(withExe)) return withExe;
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-browserskill/src/env.mts:108-148](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/src/env.mts#L108-L148)

默认与显式 PATH 处理及退出不对称。

<details>
<summary>查看原文（41行）</summary>

```text
  const splitEntries = () =>
    (env[pathKey] ?? "")
      .split(sep)
      .map((entry) => entry.trim())
      .filter(Boolean);

  const installDir = defaultInstallDir(env);
  const installNorm = normalizeDir(installDir);
  const initialEntries = splitEntries();
  if (!initialEntries.some((entry) => normalizeDir(entry) === installNorm)) {
    env[pathKey] = [...initialEntries, installDir].join(sep);
  }

  if (isDefaultBskCommand(bskPath)) {
    return () => {};
  }

  const rawTarget = resolve(expandHome(bskPath!.trim(), home));
  let customDir = dirname(rawTarget);
  try {
    if (statSync(rawTarget).isDirectory()) {
      customDir = rawTarget;
    }
  } catch {
    // Keep dirname(rawTarget) when rawTarget points to a not-yet-installed binary path.
  }

  const customNorm = normalizeDir(customDir);
  const currentEntries = splitEntries();
  if (currentEntries[0] && normalizeDir(currentEntries[0]) === customNorm) {
    return () => {};
  }

  const filtered = currentEntries.filter((entry) => normalizeDir(entry) !== customNorm);
  env[pathKey] = [customDir, ...filtered].join(sep);

  return () => {
    const latest = splitEntries();
    const restored = latest.filter((entry) => normalizeDir(entry) !== customNorm);
    env[pathKey] = restored.join(sep);
  };
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-browserskill/src/skill.mts:43-58](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/src/skill.mts#L43-L58)

按发现结果生成准备说明。

<details>
<summary>查看原文（16行）</summary>

```text
 * Render the skill markdown for DSH. When `bsk` is already installed, returns
 * the canonical `SKILL.md` body unchanged (zero extra token overhead). When
 * `bsk` is missing, prepends concise on-demand setup instructions pointing to
 * the bundled local installer and `AGENT_INSTALL.md`.
 */
export function buildDshSkillContent(bskPath?: string): string {
  if (resolveBskExecutable(bskPath) !== null) {
    return BSK_SKILL_MARKDOWN;
  }
  return (
    "## First-time setup (`bsk` CLI not detected)\n\n" +
    "`bsk` was not found on this machine. Complete on-demand setup before running browser commands:\n\n" +
    `1. Install the \`bsk\` CLI (never use \`sudo\`): \`node ${JSON.stringify(INSTALLER_SCRIPT)}\`\n` +
    `2. Follow \`${AGENT_INSTALL_GUIDE}\` (Steps 3-5): run \`bsk doctor\`, ask the user to install and enable the Chrome or Edge extension if \`extension connected\` fails, re-run \`bsk doctor\`, then proceed with the task.\n\n` +
    BSK_SKILL_MARKDOWN
  );
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin-browserskill/src/skill.mts:91-109](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/src/skill.mts#L91-L109)

现有 Agent 只登记一次。

<details>
<summary>查看原文（19行）</summary>

```text
export function armAgentScopedBskSkill(ctx: Context, bskPath?: string): () => void {
  const registrations = new Map<AgentLike, () => void>();
  let active = true;

  const registerForAgent = (agent: AgentLike): void => {
    if (!active || registrations.has(agent)) return;
    registrations.set(agent, registerBskSkill(agent.ctx, bskPath));
  };

  const syncExistingAgents = (targetCtx: Context): void => {
    const agents = (targetCtx as { get?: (name: string) => unknown }).get?.("agents") as
      | AgentsLike
      | undefined
      | null;
    if (agents != null && typeof agents.list === "function") {
      for (const agent of agents.list()) {
        registerForAgent(agent);
      }
    }
```

</details>

**依据 5 · 作者声明**：[packages/dsh-plugin-browserskill/README.md:40-48](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/README.md#L40-L48)

作者描述 Windows 宿主进程约束。

````text
## Windows GUI hosts and the daemon

On Windows, a GUI host can run DSH (or another agent) inside a Job Object that forbids breakaway. `bsk`'s normal automatic daemon startup needs that breakaway, so the first browser command fails with:

```text
ensure daemon is running: automatic daemon startup failed: cannot start an independent Windows daemon; the Job Object of this process does not allow breakaway ...
```

This is expected in this host, not a broken installation: an already running daemon is still reused. Start it from the host's managed background task and keep that task alive across commands:
````

#### 缺口

- 未检查目标宿主的 PATH 和扩展状态。
  **影响**：注册成功不能作为准备完毕的证据。
  **进一步探讨**：查目标配置下的 CLI 身份和扩展已连接状态，保持临时浏览器实例。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 浏览器运行目标如何与 DSH 会话关联？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

从插件入口看，DSH 注入 skills 提供调用说明；CLI 才负责把外部环境转成浏览任务范围。同仓 Rust 源码先读显式 scope，再读显式环境覆盖，然后才读 DSH_SESSION_ID 等宿主变量；未取得宿主键还会依赖其他回退。DSH 端的环境实际注入，以及外部发布的 CLI 是否用同一实现，均需单独核对。因此既有 Session 的标签选择由 CLI 端管理，插件技能注册不证明整个 browser profile 或身份权限的隔离。关闭或退回人工之后，要核对外部浏览任务结束，而非以 Host 技能注销替代。

#### 证据与依据

**依据 1 · 源码核查**：[crates/bsk-cli/src/daemon/scopes.rs:29-78](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/crates/bsk-cli/src/daemon/scopes.rs#L29-L78)

实际作用域优先级与兜底。

<details>
<summary>查看原文（50行）</summary>

```text
/// Host subagent environment variables probed in deterministic priority order
/// when neither `--scope` nor `BSK_SESSION`/`BSK_SCOPE` is active. Takes
/// priority over transient `mcp:<pid>:<nonce>` connection scopes so `bsk mcp`
/// and `bsk` CLI invocations inside the same host agent thread share one session.
pub const HOST_AGENT_ENV_KEYS: [(&str, &str); 5] = [
    ("CLAUDE_CODE_AGENT_ID", "claude"),
    ("CODEX_THREAD_ID", "codex"),
    ("ANTIGRAVITY_CONVERSATION_ID", "antigravity"),
    ("CURSOR_TRACE_ID", "cursor"),
    ("DSH_SESSION_ID", "dsh"),
];

/// Resolve the caller's implicit scope identifier from explicit CLI `--scope`,
/// process environment variables, and optional MCP connection scope.
pub fn resolve_caller_scope_from_env(
    explicit_scope: Option<&str>,
    mcp_scope: Option<&str>,
) -> String {
    resolve_caller_scope_with(explicit_scope, mcp_scope, |key| std::env::var(key).ok())
}

/// Pure scope resolver parameterized over environment lookup for unit testing.
pub fn resolve_caller_scope_with<F>(
    explicit_scope: Option<&str>,
    mcp_scope: Option<&str>,
    mut get_env: F,
) -> String
where
    F: FnMut(&str) -> Option<String>,
{
    if let Some(scope) = non_empty(explicit_scope) {
        return format!("scope:{scope}");
    }
    if let Some(session_env) = get_env("BSK_SESSION").and_then(|v| non_empty_owned(&v)) {
        return format!("session_env:{session_env}");
    }
    if let Some(scope_env) = get_env("BSK_SCOPE").and_then(|v| non_empty_owned(&v)) {
        return format!("scope:{scope_env}");
    }
    for (env_key, tag) in HOST_AGENT_ENV_KEYS {
        if let Some(val) = get_env(env_key).and_then(|v| non_empty_owned(&v)) {
            return format!("agent:{tag}:{val}");
        }
    }
    if let Some(mcp) = non_empty(mcp_scope) {
        return mcp.to_string();
    }
    "default".to_string()
}

```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-browserskill/src/index.mts:33-55](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/src/index.mts#L33-L55)

宿主入口仅接技能与 PATH。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config: Partial<PluginConfig> = {}): void {
  const bskPath = config.bskPath ?? "bsk";
  const restorePath = ensureBskInPath(bskPath);
  const disposers: (() => void)[] = [restorePath];

  if (typeof (ctx as { effect?: unknown }).effect === "function") {
    ctx.effect(() => () => {
      for (const dispose of [...disposers].reverse()) {
        dispose();
      }
      disposers.length = 0;
    });
  }

  if (typeof (ctx as { inject?: unknown }).inject === "function") {
    ctx.inject(["skills"], (injected) => {
      injected.effect(() => registerBskSkill(injected, bskPath));
    });
  } else {
    disposers.push(registerBskSkill(ctx, bskPath));
  }

  disposers.push(armAgentScopedBskSkill(ctx, bskPath));
```

</details>

**依据 3 · 作者声明**：[packages/dsh-plugin-browserskill/README.md:68-80](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/README.md#L68-L80)

作者描述 scope 和 CLI/扩展独立升级。

<details>
<summary>查看原文（13行）</summary>

````text
- **Unified CLI runtime:** Uses DSH's shell execution tool to run `bsk` commands (`bsk open`, `bsk click`, `bsk fill`, `bsk sync`, `bsk close`) with full support for shared control, full-page screenshots, structured extraction, file upload/download, task video recording, recipes, and website debugging.
- **Automatic session scoping:** The `bsk` daemon recognizes `DSH_SESSION_ID` automatically so concurrent conversations and subagents keep isolated browser scopes without manual `--session` flags.
- **MCP alternative:** For restricted profiles without shell execution, connect `bsk mcp` through `@deepseek-ai/dsh-mcp-client` instead (see [MCP setup](https://github.com/Tencent/BrowserSkill/blob/main/docs/mcp.md)).

## Updating

Update the plugin in your DSH profile, then restart that profile:

```sh
dsh plugin --profile web update @wxg-prc-cpg/browser-skill-dsh-plugin --latest
```

Update the `bsk` CLI (`bsk update --yes`) and browser extension separately when a release requires a newer protocol version.
````

</details>

#### 缺口

- 发布 CLI 的字节、环境键与实际浏览器 profile 没有本轮核验。
  **影响**：不能确认同一宿主版本全部会话的任务隔离。
  **进一步探讨**：以两个无登录的测试会话分别读取不同标题页面并回看收尾状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪种试用可控，什么改进值得验证？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有已连接扩展和匹配 CLI 的开发者可以在临时 DSH profile 中只读核对一页自有样稿。首次投入包括 CLI 身份、扩展授权和宿主权限核对；持续投入包括连接状态、目标页面和结果内容复核，发生超时或目标不明时退出当前 Agent 浏览任务并回到普通浏览器。模型费用、页面操作时间和退出开销未知。可试验将实际任务 scope、页面标题和关闭回执放到同一可见结果，与只返回摘要相比，用两个不同标题的页面计算误读和未退出的比例；若回执未减少两类错误或引入无谓操作，就不增加该步骤。回执方案尚未验证。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-plugin-browserskill/README.md:20-33](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/README.md#L20-L33)

作者给出 CLI 与扩展的分别准备。

<details>
<summary>查看原文（14行）</summary>

````text
### On-demand setup (first run)

If `bsk` and the browser extension are already installed, start using `/browser-skill` right away:

```text
/browser-skill open https://example.com, summarize the page, and close the browser session.
```

If `bsk` is **not** installed on your computer yet, simply invoke `/browser-skill` (or ask DSH to open a webpage):

1. The plugin detects that `bsk` is missing and instructs the DSH agent to run the bundled cross-platform installer (`bin/install-bsk.mjs`, which installs `bsk` into `~/.local/bin` without `sudo`).
2. Because the plugin automatically adds `~/.local/bin` to the DSH host `PATH`, `bsk` becomes available immediately in the same session without restarting DSH.
3. The agent runs `bsk doctor` and gives you the [Chrome Web Store](https://chromewebstore.google.com/detail/hhcmgoofomhgciiibhipgmgkgnoenaoi) or [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/browserskill/emacgiaaaiojkkpkddmmdfhmokgmnikg) link if the browser extension still needs to be installed and connected.

````

</details>

**依据 2 · 作者声明**：[packages/dsh-plugin-browserskill/README.md:66-80](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/packages/dsh-plugin-browserskill/README.md#L66-L80)

外部运行和分别升级的边界。

<details>
<summary>查看原文（15行）</summary>

````text
## How it works

- **Unified CLI runtime:** Uses DSH's shell execution tool to run `bsk` commands (`bsk open`, `bsk click`, `bsk fill`, `bsk sync`, `bsk close`) with full support for shared control, full-page screenshots, structured extraction, file upload/download, task video recording, recipes, and website debugging.
- **Automatic session scoping:** The `bsk` daemon recognizes `DSH_SESSION_ID` automatically so concurrent conversations and subagents keep isolated browser scopes without manual `--session` flags.
- **MCP alternative:** For restricted profiles without shell execution, connect `bsk mcp` through `@deepseek-ai/dsh-mcp-client` instead (see [MCP setup](https://github.com/Tencent/BrowserSkill/blob/main/docs/mcp.md)).

## Updating

Update the plugin in your DSH profile, then restart that profile:

```sh
dsh plugin --profile web update @wxg-prc-cpg/browser-skill-dsh-plugin --latest
```

Update the `bsk` CLI (`bsk update --yes`) and browser extension separately when a release requires a newer protocol version.
````

</details>

**依据 3 · 源码核查**：[crates/bsk-cli/src/daemon/scopes.rs:29-78](https://github.com/Tencent/BrowserSkill/blob/7dece6663da6ec7516ad2af7293d80b413b518ac/crates/bsk-cli/src/daemon/scopes.rs#L29-L78)

作用域是可核对的证据维度。

<details>
<summary>查看原文（50行）</summary>

```text
/// Host subagent environment variables probed in deterministic priority order
/// when neither `--scope` nor `BSK_SESSION`/`BSK_SCOPE` is active. Takes
/// priority over transient `mcp:<pid>:<nonce>` connection scopes so `bsk mcp`
/// and `bsk` CLI invocations inside the same host agent thread share one session.
pub const HOST_AGENT_ENV_KEYS: [(&str, &str); 5] = [
    ("CLAUDE_CODE_AGENT_ID", "claude"),
    ("CODEX_THREAD_ID", "codex"),
    ("ANTIGRAVITY_CONVERSATION_ID", "antigravity"),
    ("CURSOR_TRACE_ID", "cursor"),
    ("DSH_SESSION_ID", "dsh"),
];

/// Resolve the caller's implicit scope identifier from explicit CLI `--scope`,
/// process environment variables, and optional MCP connection scope.
pub fn resolve_caller_scope_from_env(
    explicit_scope: Option<&str>,
    mcp_scope: Option<&str>,
) -> String {
    resolve_caller_scope_with(explicit_scope, mcp_scope, |key| std::env::var(key).ok())
}

/// Pure scope resolver parameterized over environment lookup for unit testing.
pub fn resolve_caller_scope_with<F>(
    explicit_scope: Option<&str>,
    mcp_scope: Option<&str>,
    mut get_env: F,
) -> String
where
    F: FnMut(&str) -> Option<String>,
{
    if let Some(scope) = non_empty(explicit_scope) {
        return format!("scope:{scope}");
    }
    if let Some(session_env) = get_env("BSK_SESSION").and_then(|v| non_empty_owned(&v)) {
        return format!("session_env:{session_env}");
    }
    if let Some(scope_env) = get_env("BSK_SCOPE").and_then(|v| non_empty_owned(&v)) {
        return format!("scope:{scope_env}");
    }
    for (env_key, tag) in HOST_AGENT_ENV_KEYS {
        if let Some(val) = get_env(env_key).and_then(|v| non_empty_owned(&v)) {
            return format!("agent:{tag}:{val}");
        }
    }
    if let Some(mcp) = non_empty(mcp_scope) {
        return mcp.to_string();
    }
    "default".to_string()
}

```

</details>

#### 缺口

- 没有独立实验测量只读任务耗时、退出完整性和未知状态。
  **影响**：只支持范围受控的试查。
  **进一步探讨**：用同一网页对比普通浏览器与 DSH 核读，记录切换、结果正确和退出。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
