# BrowserSkill DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[84e3a24](https://github.com/Tencent/BrowserSkill/tree/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill)

<!-- BEGIN META -->
[![GitHub ★ 10,838](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C838&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tencent/BrowserSkill) [![npm 30d 58,280](https://img.shields.io/static/v1?label=npm+30d&message=58%2C280&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/browser-skill-dsh-plugin) [![最新发布 2026-11-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/browser-skill-dsh-plugin)
<!-- END META -->

> **功能**：在 DeepSeek Harness 登记 BrowserSkill，借助 bsk CLI 和浏览器扩展操作页面。

> **亮点**：[Q01](#research-q01) 给宿主及 Agent 提供统一技能，[Q02](#research-q02) 按是否存在 CLI 调整入口。

> **主要限制**：[Q03](#research-q03) 注册范围与真正浏览器目标应分别核查。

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
  - [Q01 · 相对手动安装共享 Skill，这个 DSH 子包新增什么？](#detail-section-11)
  - [Q02 · 运行宿主前后，CLI 选取和 PATH 有哪些影响？](#detail-section-12)
  - [Q03 · 多会话的命令落点要以哪个状态核对？](#detail-section-13)
  - [Q04 · 如何与人工浏览器操作比较，什么情况下退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者希望从已有会话查看指定测试网页并核对内容。

手工浏览和直接装共享 Skill 可用，DSH 集成增加宿主发现和初始化提示。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 浏览器技能 | 引导测试站点操作 | 依赖外部组件 |
| 按需发现 | 辨别是否有 CLI | 主体制品非宿主安装 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH skills、bsk 与扩展 | 必需 | 发现和操作浏览器 | 使用人工浏览 |
| 独立测试会话 | 采用边界 | 验证页面和退出 | 不继续 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核版本及站点 | 目标公开 |
| 核对 | 检查实际窗口与正文 | 能对照原页面 |
| 退出 | 目标不明回人工 | 核过程状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 制品和浏览器未测 | 核宿主权限 | 未运行 |
| 持续 | 请求和模型未测 | 核实际目标 | 节时未知 |
| 恢复 | 进程退出未测 | 查会话并人工回读 | 不盲重跑 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 技能发现 | 宿主与 Agent 挂载 | 各版本兼容 |
| 浏览器目标 | 由明确上下文确定 | 真实隔离 |

> **思考**：[Q03](#research-q03) 注册范围与真正浏览器目标应分别核查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 给宿主及 Agent 提供统一技能，[Q02](#research-q02) 按是否存在 CLI 调整入口。

把技能注册和外部 CLI 检查分开；退出时仍核过程状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 注册范围与真正浏览器目标应分别核查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在独立的公开测试站点核读，不核账户。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已看子包宿主技能和 PATH 接线，真实浏览器、远端制品和隔离未验。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin-browserskill/README.md、packages/dsh-plugin-browserskill/cordis.patch.yml、packages/dsh-plugin-browserskill/src/env.mts、packages/dsh-plugin-browserskill/src/index.mts、packages/dsh-plugin-browserskill/src/skill.mts 及固定范围 inventory；组件：packages/dsh-plugin-browserskill。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读 DSH 子包与作者兼容声明，未运行外部组件。
- 下一步：与手工浏览对照已知页面，验证当前作用域和退出。未执行。

**分析版本**

- **仓库**：[Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill)
- **版本号**：0.6.0（[固定提交 84e3a24](https://github.com/Tencent/BrowserSkill/tree/84e3a245ad27e0482ec2763d623ac6e0fd885f92)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 建议把实际会话、页面和复查状态并列，待检验是否减少误读。

与手工浏览对照已知页面，验证当前作用域和退出。未执行。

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

[![Issue 未关闭 57](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=57&color=737b86&logo=github)](https://github.com/Tencent/BrowserSkill/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 96](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=96&color=737b86&logo=github)](https://github.com/Tencent/BrowserSkill/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 97](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=97&color=737b86&logo=github)](https://github.com/Tencent/BrowserSkill/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 共享浏览器技能注册、外部组件和会话边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对手动安装共享 Skill，这个 DSH 子包新增什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

负责测试站点的 DSH 用户可以在宿主注册清单中使用共享浏览器 Skill。Cordis 子包在技能服务上登记，缺技能服务时退化为空；另给已有 Agent 和后来创建的 Agent 登记同一资源，卸载释放监听和当前登记。它负责技能发现而实际操作依赖 CLI、daemon 和浏览器扩展。相对于手工装共享 Skill，增量在生命周期与默认发现，不宜把注册成功等同于浏览器可用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-browserskill/cordis.patch.yml:1-5](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/cordis.patch.yml#L1-L5)

子包实际挂载。

```text
- insert:
    - id: browserskill
      # Must be the published package name — the loader imports this specifier.
      # Quoted because YAML reserves a leading '@' in plain scalars.
      name: "@wxg-prc-cpg/browser-skill-dsh-plugin"
```

**依据 2 · 源码核查**：[packages/dsh-plugin-browserskill/src/index.mts:33-55](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/index.mts#L33-L55)

Host 及 Agent 接线。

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

**依据 3 · 源码核查**：[packages/dsh-plugin-browserskill/src/skill.mts:65-82](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/skill.mts#L65-L82)

技能登记。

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

**依据 4 · 源码核查**：[packages/dsh-plugin-browserskill/src/skill.mts:91-144](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/skill.mts#L91-L144)

独立会话注册与释放。

<details>
<summary>查看原文（54行）</summary>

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
  };

  let stopCreated = () => {};
  let stopDisposed = () => {};
  const eventCtx = ctx as unknown as {
    on?: (event: string, listener: (payload: { agent: AgentLike }) => undefined) => () => void;
  };
  if (typeof eventCtx.on === "function") {
    stopCreated = eventCtx.on("agent/created", ({ agent }) => {
      registerForAgent(agent);
      return undefined;
    });
    stopDisposed = eventCtx.on("agent/disposed", ({ agent }) => {
      registrations.delete(agent);
      return undefined;
    });
  }

  syncExistingAgents(ctx);
  if (typeof (ctx as { inject?: unknown }).inject === "function") {
    ctx.inject(["agents"], (injected) => {
      syncExistingAgents(injected);
    });
  }

  return () => {
    if (!active) return;
    active = false;
    stopDisposed();
    stopCreated();
    for (const unregister of [...registrations.values()].reverse()) {
      unregister();
    }
    registrations.clear();
  };
```

</details>

#### 缺口

- 未实际加载扩展或宿主。
  **影响**：本次确认技能入口存在。
  **进一步探讨**：在个人获准测试站点核对技能可见和打开指定网页。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 运行宿主前后，CLI 选取和 PATH 有哪些影响？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

插件同步查找现有 CLI，先用显式指定的可执行文件或目录，默认从 PATH 及安装目录读取。找不到后只是把按需安装的说明添加到 Skill，宿主 apply 本身并未直接执行安装。apply 可添加默认目录；默认指定时返回空清理，因此卸载不能假定 PATH 字节完全复原。显式目录清理删除其插入项，仍应核查原 CLI 是否关联到当前宿主。新版 README 增加 Windows GUI 运行的启动限制，反映需分别检查 CLI、管理进程和扩展。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-browserskill/src/env.mts:53-93](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/env.mts#L53-L93)

可执行文件解析顺序。

<details>
<summary>查看原文（41行）</summary>

```text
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
      }
      return null;
    }
    return null;
  }

  const sep = isWin ? ";" : ":";
  const pathKey = findPathKey(env);
  const pathEntries = (env[pathKey] ?? "")
    .split(sep)
    .map((entry) => entry.trim())
    .filter(Boolean);

  for (const dir of [...pathEntries, defaultInstallDir(env)]) {
    const candidate = join(dir, exeName);
    if (isExecutableFile(candidate)) {
      return candidate;
    }
  }
  return null;
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-browserskill/src/env.mts:114-149](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/env.mts#L114-L149)

PATH 改动与卸载处置。

<details>
<summary>查看原文（36行）</summary>

```text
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
}
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-browserskill/src/skill.mts:48-58](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/skill.mts#L48-L58)

不存在时注入安装提示。

<details>
<summary>查看原文（11行）</summary>

```text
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

**依据 4 · 源码核查**：[packages/dsh-plugin-browserskill/README.md:40-48](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/README.md#L40-L48)

作者描述 Windows 运行限制。

````text
## Windows GUI hosts and the daemon

On Windows, a GUI host can run DSH (or another agent) inside a Job Object that forbids breakaway. `bsk`'s normal automatic daemon startup needs that breakaway, so the first browser command fails with:

```text
ensure daemon is running: automatic daemon startup failed: cannot start an independent Windows daemon; the Job Object of this process does not allow breakaway ...
```

This is expected in this host, not a broken installation: an already running daemon is still reused. Start it from the host's managed background task and keep that task alive across commands:
````

#### 缺口

- 未检查远端安装制品及 Windows 宿主。
  **影响**：不能保证全部环境开箱即用，也不能用卸载说明推断所有外部进程退出。
  **进一步探讨**：只在允许的隔离环境核安装来源、CLI 和进程状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 多会话的命令落点要以哪个状态核对？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

插件按 Agent scope 注册 Skill，本身没有实现浏览器标签页之间的访问隔离。README 描述 CLI daemon 能利用宿主会话环境选择隐式范围；这一契约仍取决于 shell 是否传递真实上下文及外部组件版本。显式浏览器目标和当前工作区均应从实际会话读取，不以注册技能的 Agent 数量推断已隔离。收到不明结果先查看当前目标，不向其他会话重做。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-browserskill/src/skill.mts:91-132](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/skill.mts#L91-L132)

宿主 Agent scope 实际只登记技能。

<details>
<summary>查看原文（42行）</summary>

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
  };

  let stopCreated = () => {};
  let stopDisposed = () => {};
  const eventCtx = ctx as unknown as {
    on?: (event: string, listener: (payload: { agent: AgentLike }) => undefined) => () => void;
  };
  if (typeof eventCtx.on === "function") {
    stopCreated = eventCtx.on("agent/created", ({ agent }) => {
      registerForAgent(agent);
      return undefined;
    });
    stopDisposed = eventCtx.on("agent/disposed", ({ agent }) => {
      registrations.delete(agent);
      return undefined;
    });
  }

  syncExistingAgents(ctx);
  if (typeof (ctx as { inject?: unknown }).inject === "function") {
    ctx.inject(["agents"], (injected) => {
      syncExistingAgents(injected);
    });
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-browserskill/README.md:66-80](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/README.md#L66-L80)

作者说明 shell、daemon、会话和独立版本。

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

#### 缺口

- 未运行宿主到外部组件的环境传递及隔离。
  **影响**：不宜在包含真实账户会话的浏览器验证。
  **进一步探讨**：用两个无敏感内容的测试上下文各读一个显著不同的公开页面。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何与人工浏览器操作比较，什么情况下退出？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先用指定测试浏览器和公开有预期正文的测试页面，对照手工打开及通过 DSH 摘要。首次涉及额外组件与权限，持续要核目标和内容，异常后要核会话及后台状态，均未测。可证伪假设是报告同时显示当前 browser scope、所读页面与复查结果，会减少误读其他页面。若不能核实际会话，或退回手工更快，就保留原有浏览器。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-browserskill/src/index.mts:33-55](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/src/index.mts#L33-L55)

宿主集成边界。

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

**依据 2 · 源码核查**：[packages/dsh-plugin-browserskill/README.md:58-80](https://github.com/Tencent/BrowserSkill/blob/84e3a245ad27e0482ec2763d623ac6e0fd885f92/packages/dsh-plugin-browserskill/README.md#L58-L80)

外部 CLI 和扩展依赖。

<details>
<summary>查看原文（23行）</summary>

````text
## Configuration

The plugin exposes one optional setting in `cordis.patch.yml` and the DSH Web UI settings form:

| Option | Default | Description |
| --- | --- | --- |
| `bskPath` | `"bsk"` | Path to the `bsk` executable or its directory. Defaults to resolving `bsk` from `PATH` or `~/.local/bin` (`$BSK_INSTALL_DIR`). |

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

#### 缺口

- 没有同任务成功率、时间与资源对照。
  **影响**：仅建议指定测试站点试用。
  **进一步探讨**：比对实际 URL、正文、会话与关闭状态。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
