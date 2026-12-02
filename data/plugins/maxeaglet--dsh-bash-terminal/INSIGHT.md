# DSH Bash Terminal

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1b339c2](https://github.com/MAXeaglet/dsh-bash-terminal/tree/1b339c277fefaae18794623a07c051c3fc76fd5b)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MAXeaglet/dsh-bash-terminal) [![npm 30d 1,003](https://img.shields.io/static/v1?label=npm+30d&message=1%2C003&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bash-terminal) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bash-terminal)
<!-- END META -->

> **功能**：为 Windows 上的 DSH 提供可选的一次性终端命令和持久交互会话。

> **亮点**：[Q01](#research-q01) 保持交互状态并让宿主看到输出。

> **主要限制**：[Q02](#research-q02) 不同执行入口的宿主约束及退出范围能否验证？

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
  - [Q01 · 对 Windows 用户，工具怎样连接常用本机终端？](#detail-section-11)
  - [Q02 · 权限与交互退出边界如何核实？](#detail-section-12)
  - [Q03 · 何时有价值，在哪些结果下停止？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) Windows 用户经常在 DSH 与本机终端之间切换。

独立系统终端及宿主官方受限工具。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 一次性命令 | 短任务 | 后端决定限制 |
| 交互终端 | 保存会话状态 | 需复核宿主保护及关闭 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Windows 与对应后端 | 是 | 执行终端 | 宿主跳过或工具不可用 |
| DSH 工具、设置与执行服务 | 是 | 注册及策略关联 | 回官方工具 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 用自有无副作用项目比较终端 | 输出及工作目录相符 |
| 退出 | 停用并核进程树 | 回宿主原终端 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本机终端与进程 | 权限和任务对照 | 无性能实测 |
| 退出 | 可能有后台进程 | 检查实际释放 | 无实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 连贯性 | 有交互状态 | 真实维修收益 |
| 权限 | 不同保护边界 | 部署强隔离效果 |

> **思考**：[Q02](#research-q02) 不同执行入口的宿主约束及退出范围能否验证？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保持交互状态并让宿主看到输出。

区别一次性、交互会话、宿主策略和进程树。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 不同执行入口的宿主约束及退出范围能否验证？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 仅在授权测试环境观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，Windows、防护和实测退出未验。

- 已检查：作者 README、包清单、源码路径 README.md、lib/index.js、lib/terminal.js、package.json、src/client.jsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅普通授权本机开发与防护。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[MAXeaglet/dsh-bash-terminal](https://github.com/MAXeaglet/dsh-bash-terminal)
- **版本号**：0.3.15（[固定提交 1b339c2](https://github.com/MAXeaglet/dsh-bash-terminal/tree/1b339c277fefaae18794623a07c051c3fc76fd5b)）
- **版本日期**：2026-09-11（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 授权的重复任务可减少终端与会话往返。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 654 | — | — | 7223 |
| .js | source | 3 | 1259 | 1081 | 124 | — |
| .mjs | source | 1 | 40 | 31 | 5 | — |
| .jsx | source | 1 | 131 | 114 | 10 | — |
| .mjs | test | 4 | 632 | 484 | 86 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/MAXeaglet/dsh-bash-terminal/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MAXeaglet/dsh-bash-terminal/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：首次研究固定 1b339c277fefaae18794623a07c051c3fc76fd5b 的 Windows 终端任务、执行保护与关闭。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对 Windows 用户，工具怎样连接常用本机终端？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件只在 Windows 安装宿主执行工具，Web 设置选择默认终端。一次性路径每次新进程，交互 PTY 维持会话状态。相较在独立终端操作和回传输出，插件把授权的本机开发操作和输出带到当前 DSH 会话。可用 shell 和交互兼容取决于本机依赖。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:433-446](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/index.js#L433-L446)

仅 Windows 注册及默认终端设置

<details>
<summary>查看原文（14行）</summary>

```text
export function apply(ctx, config = {}) {
  if (process.platform !== "win32") {
    ctx.logger?.info?.("dsh-bash-terminal: only meaningful on win32; skipping tool registration");
    return;
  }
  const backgroundEnabled = true;
  const paths = resolveAllPaths(config);
  const defaultShell = config.defaultShell ?? DEFAULT_SHELL;
  if (!SHELLS.includes(defaultShell)) throw new Error(`dsh-bash-terminal: invalid defaultShell ${JSON.stringify(defaultShell)}`);
  const settingsScope = ctx.settings.register(
    SETTINGS_NAMESPACE,
    z.object({ defaultShell: z.union(SHELLS.map((s) => z.const(s))).default(defaultShell) }),
    { base: { defaultShell } }
  );
```

</details>

**依据 2 · 源码核查**：[lib/index.js:471-495](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/index.js#L471-L495)

宿主向模型分别注册一次性和 PTY 工具

<details>
<summary>查看原文（25行）</summary>

```text
  const toolName = "shell";
  const terminalRegistry = createTerminalRegistry(ctx);
  ctx.tools.register(terminalTool(ctx, terminalRegistry, paths, () => settingsScope.get().defaultShell));

  // The model-facing description must track the user's chosen default
  // terminal: a static description listing every backend leaves the model
  // guessing which syntax applies. Re-render it on every prompt assembly —
  // settings are hot-reloaded, so a change shows up on the next request
  // without a restart.
  ctx.on("system-prompt/assemble", async (_assembly, _context, next) => {
    const assembled = await next();
    const description = toolDescription(backgroundEnabled, settingsScope.get().defaultShell);
    const tools = Array.isArray(assembled.tools)
      ? assembled.tools.map((tool) => (tool.name === toolName ? { ...tool, description } : tool))
      : assembled.tools;
    return { ...assembled, tools };
  });

  ctx.tools.register(defineTool({
    name: toolName,
    description: toolDescription(backgroundEnabled, settingsScope.get().defaultShell),
    parameters: {
      command: {
        type: "string",
        required: true,
```

</details>

**依据 3 · 源码核查**：[src/client.jsx:94-126](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/src/client.jsx#L94-L126)

宿主设置中的终端选择

<details>
<summary>查看原文（33行）</summary>

```text
export function apply(ctx) {
  ctx.effect(() => ctx.locale.register(SETTINGS_NS, { zh, en }), "bash-terminal: settings dictionaries");
  const scope = ctx.settingsScope.bind({ namespace: SETTINGS_NAMESPACE });
  const store = defineStore({
    init: () => ({ shell: "powershell", revision: -1, writable: false }),
    actions: {
      sync: (d, shell, revision, writable) => {
        if (revision !== undefined && revision <= d.revision) return;
        if (shell !== undefined) d.shell = shell;
        if (revision !== undefined) d.revision = revision;
        if (writable !== undefined) d.writable = writable;
      }
    }
  });
  let bound;
  const push = (snap) => bound?.sync(snap.value?.defaultShell, snap.revision, snap.writable);
  ctx.slots.inject(
    "settings.general.item",
    () =>
      ctx.slots.register(
        {
          name: "settings.general.item",
          id: "bash-terminal-shell",
          order: 20,
          store,
          locale: SETTINGS_NS,
          inject: (actions) => {
            bound = actions;
            push(scope.getSnapshot());
            return { setShell: (value) => void scope.set("defaultShell", value) };
          }
        },
        ShellPreferenceRow
```

</details>

**依据 4 · 源码核查**：[lib/terminal.js:129-146](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/terminal.js#L129-L146)

子进程与卸载清理注册

<details>
<summary>查看原文（18行）</summary>

```text
export function createTerminalRegistry(ctx) {
  const sessions = new Map();
  ctx.effect(() => () => {
    for (const session of sessions.values()) {
      void session.handle.terminate().catch(() => {});
    }
    sessions.clear();
  }, "bash-terminal: terminal sessions teardown");

  async function open({ argv, shell, cwd, env, rows, cols, distro, initial, idleMs }) {
    if (sessions.size >= MAX_SESSIONS) {
      throw new Error("terminal: too many open sessions (" + MAX_SESSIONS + "); close one before opening another");
    }
    const handle = process.platform === "win32"
      ? await spawnPtyHandle({ argv, cwd, env, rows, cols })
      : await ctx.subprocess.spawnTerminal({ argv, cwd, env, rows, cols, graceMs: 3000 });
    const buffer = createBuffer();
    handle.output.on("data", (chunk) => buffer.append(typeof chunk === "string" ? chunk : chunk.toString("utf8")));
```

</details>

#### 缺口

- 未运行 Windows 环境
  **影响**：不同终端是否可用及输出质量未知
  **进一步探讨**：在自有测试环境比较只读本机开发任务

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 权限与交互退出边界如何核实？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

一次性 PowerShell 在受限模式交宿主限制。不同后端的限制覆盖各异，交互 PTY 也没有复用同一限制路径，不能依据同一设置标签假设全终端共享隔离。源码卸载尝试终止会话，显式关闭等待终止；遗留子进程、输出和会话隔离应由真实环境验收。要求强隔离的环境先保留已验收的宿主工具。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:374-396](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/index.js#L374-L396)

一次性执行的不同平台限制能力

<details>
<summary>查看原文（23行）</summary>

```text
 * Official sandbox seam (mirrors dsh-tool-bash / dsh-pwsh-sandbox): resolve the
 * per-call policy from ctx.sandboxPolicy, and — unless the call runs
 * danger-full-access — confine the spawn argv through ctx.sandbox. WSL is a
 * self-contained Linux VM and is not confined (its isolation IS the sandbox).
 * Git Bash is also not confined: DSH's Windows ACL restricted-token runner
 * cannot start Cygwin/MSYS2 (CreateFileMapping Win32 error 5), so attempting
 * to wrap it would abort every Git Bash command. A requested confined mode
 * with no usable backend throws the fail-closed SandboxUnavailableError,
 * exactly like the shipped executors.
 */
function confineSpawn(ctx, argv, policy, shell) {
  if (policy.mode === "danger-full-access" || shell === "wsl" || shell === "gitbash") {
    const sandbox = shell === "wsl"
      ? { mode: policy.mode, enforcement: "wsl-isolation" }
      : shell === "gitbash"
        ? { mode: policy.mode, enforcement: "gitbash-unconfined" }
        : undefined;
    return { argv, sandbox };
  }
  const confined = ctx.sandbox.confine(argv, policy);
  return {
    argv: confined.argv,
    sandbox: { mode: policy.mode, enforcement: confined.enforcement, denialSignatures: confined.denialSignatures }
```

</details>

**依据 2 · 源码核查**：[lib/terminal.js:357-370](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/terminal.js#L357-L370)

交互会话走独立执行路径

<details>
<summary>查看原文（14行）</summary>

```text
      const headerCwd = exec.agent?.session.header.cwd;
      switch (args.action) {
        case "open": {
          const shell = defaultShell();
          const argv = terminalArgv(shell, paths, args.distro);
          if (argv[0] === undefined) throw new Error("terminal: " + shell + " backend unavailable - executable not found");
          const cwd = args.workdir !== undefined ? (headerCwd !== undefined && !isAbsolute(args.workdir) ? resolve(headerCwd, args.workdir) : args.workdir) : (headerCwd ?? process.cwd());
          const dshEnv = ctx.shellEnv.collect(exec);
          const env = { NO_COLOR: "1", TERM: "dumb", PAGER: "cat", GIT_PAGER: "cat", ...dshEnv };
          if (shell === "wsl" && dshEnv !== undefined) {
            const keys = Object.keys(dshEnv);
            if (keys.length > 0) env.WSLENV = [env.WSLENV, keys.join(":")].filter(Boolean).join(":");
          }
          const session = await registry.open({ argv, shell, cwd, env, rows: DEFAULT_ROWS, cols: DEFAULT_COLS, distro: args.distro, initial: args.command !== undefined ? args.command + "\r" : undefined, idleMs: args.idleMs });
```

</details>

**依据 3 · 源码核查**：[lib/terminal.js:129-146](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/terminal.js#L129-L146)

子进程与卸载清理注册

<details>
<summary>查看原文（18行）</summary>

```text
export function createTerminalRegistry(ctx) {
  const sessions = new Map();
  ctx.effect(() => () => {
    for (const session of sessions.values()) {
      void session.handle.terminate().catch(() => {});
    }
    sessions.clear();
  }, "bash-terminal: terminal sessions teardown");

  async function open({ argv, shell, cwd, env, rows, cols, distro, initial, idleMs }) {
    if (sessions.size >= MAX_SESSIONS) {
      throw new Error("terminal: too many open sessions (" + MAX_SESSIONS + "); close one before opening another");
    }
    const handle = process.platform === "win32"
      ? await spawnPtyHandle({ argv, cwd, env, rows, cols })
      : await ctx.subprocess.spawnTerminal({ argv, cwd, env, rows, cols, graceMs: 3000 });
    const buffer = createBuffer();
    handle.output.on("data", (chunk) => buffer.append(typeof chunk === "string" ? chunk : chunk.toString("utf8")));
```

</details>

**依据 4 · 源码核查**：[lib/terminal.js:206-212](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/terminal.js#L206-L212)

终止会话的实际过程

```text
  async function close(id) {
    const session = get(id);
    session.closed = true;
    clearTimeout(session.idleTimer);
    sessions.delete(id);
    await session.handle.terminate();
    return true;
```

**依据 5 · 源码核查**：[README.md:157-172](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/README.md#L157-L172)

作者描述 ConPTY、环境及残留限制

<details>
<summary>查看原文（16行）</summary>

```text
## ⚠️ 安全说明

`shell` 工具在受限模式下：PowerShell 会经 `ctx.sandbox.confine` 包装（fail-closed）；Git Bash 因 Cygwin/MSYS2 与 Windows ACL 受限令牌不兼容而**不包装**（与 dsh 进程同权限）；WSL 因独立 Linux VM 不包装。它是**额外的多终端入口**，不享受官方 `pwsh` 工具的 ConstrainedLanguage 限制。DSH 的文件操作工具（read/write/edit）仍受文件沙箱约束。仅在你信任的会话中使用；需要受沙箱保护的 PowerShell 时请继续使用官方 `pwsh` 工具。

## 交互终端已知限制（ConPTY）

- **PowerShell 5.1 无法在 ConPTY 启动**（0x8009001d）—— 交互式 PowerShell 需要安装 [PowerShell 7](https://github.com/PowerShell/PowerShell/releases)（一次性命令不受影响）。
- **wsl.exe 交互模式在 ConPTY 下可能触发 WSL 服务 RPC 错误**（0x8007072c，偶发）—— 一次性 `wsl -e bash -lc ...` 命令正常；交互会话建议直接用 Windows Terminal / WSL 终端，或重试。
- **Windows 上 node-pty 不接受命名信号**：`signal` 的 `SIGINT` 映射为 Ctrl+C（`\x03`），其他信号（`SIGTERM` / `SIGKILL` / `SIGTSTP` / `SIGHUP`）退化为终止会话。
- Git Bash 交互会话完全正常。

## 已知限制

- WSL 后台进程在超时/中断后可能在发行版内短暂残留（WSL 实例在最后一个进程退出后自动关闭）。
- Git Bash 是 msys2 环境，与 WSL 的 Linux 行为存在差异（路径映射、包可用性）。
- 本插件仅在 `win32` 平台注册工具。
```

</details>

#### 缺口

- 无 Windows 权限边界和进程树验收
  **影响**：可导致比用户预期更大的本机授权范围
  **进一步探讨**：核宿主执行策略，验证停用后受控进程状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时有价值，在哪些结果下停止？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

有重复本机开发操作且能确认执行策略的 Windows 操作者可观察双入口。相较手工切到终端，交互会话延续本地 shell 状态并向 DSH 返回输出。若宿主隔离依赖未满足、进程未按预期释放或输出被截断影响判断，停用并回原生或官方受限终端。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:471-495](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/index.js#L471-L495)

宿主向模型分别注册一次性和 PTY 工具

<details>
<summary>查看原文（25行）</summary>

```text
  const toolName = "shell";
  const terminalRegistry = createTerminalRegistry(ctx);
  ctx.tools.register(terminalTool(ctx, terminalRegistry, paths, () => settingsScope.get().defaultShell));

  // The model-facing description must track the user's chosen default
  // terminal: a static description listing every backend leaves the model
  // guessing which syntax applies. Re-render it on every prompt assembly —
  // settings are hot-reloaded, so a change shows up on the next request
  // without a restart.
  ctx.on("system-prompt/assemble", async (_assembly, _context, next) => {
    const assembled = await next();
    const description = toolDescription(backgroundEnabled, settingsScope.get().defaultShell);
    const tools = Array.isArray(assembled.tools)
      ? assembled.tools.map((tool) => (tool.name === toolName ? { ...tool, description } : tool))
      : assembled.tools;
    return { ...assembled, tools };
  });

  ctx.tools.register(defineTool({
    name: toolName,
    description: toolDescription(backgroundEnabled, settingsScope.get().defaultShell),
    parameters: {
      command: {
        type: "string",
        required: true,
```

</details>

**依据 2 · 源码核查**：[lib/terminal.js:129-146](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/terminal.js#L129-L146)

子进程与卸载清理注册

<details>
<summary>查看原文（18行）</summary>

```text
export function createTerminalRegistry(ctx) {
  const sessions = new Map();
  ctx.effect(() => () => {
    for (const session of sessions.values()) {
      void session.handle.terminate().catch(() => {});
    }
    sessions.clear();
  }, "bash-terminal: terminal sessions teardown");

  async function open({ argv, shell, cwd, env, rows, cols, distro, initial, idleMs }) {
    if (sessions.size >= MAX_SESSIONS) {
      throw new Error("terminal: too many open sessions (" + MAX_SESSIONS + "); close one before opening another");
    }
    const handle = process.platform === "win32"
      ? await spawnPtyHandle({ argv, cwd, env, rows, cols })
      : await ctx.subprocess.spawnTerminal({ argv, cwd, env, rows, cols, graceMs: 3000 });
    const buffer = createBuffer();
    handle.output.on("data", (chunk) => buffer.append(typeof chunk === "string" ? chunk : chunk.toString("utf8")));
```

</details>

**依据 3 · 源码核查**：[lib/terminal.js:206-212](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/terminal.js#L206-L212)

终止会话的实际过程

```text
  async function close(id) {
    const session = get(id);
    session.closed = true;
    clearTimeout(session.idleTimer);
    sessions.delete(id);
    await session.handle.terminate();
    return true;
```

**依据 4 · 源码核查**：[lib/index.js:374-396](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/lib/index.js#L374-L396)

一次性执行的不同平台限制能力

<details>
<summary>查看原文（23行）</summary>

```text
 * Official sandbox seam (mirrors dsh-tool-bash / dsh-pwsh-sandbox): resolve the
 * per-call policy from ctx.sandboxPolicy, and — unless the call runs
 * danger-full-access — confine the spawn argv through ctx.sandbox. WSL is a
 * self-contained Linux VM and is not confined (its isolation IS the sandbox).
 * Git Bash is also not confined: DSH's Windows ACL restricted-token runner
 * cannot start Cygwin/MSYS2 (CreateFileMapping Win32 error 5), so attempting
 * to wrap it would abort every Git Bash command. A requested confined mode
 * with no usable backend throws the fail-closed SandboxUnavailableError,
 * exactly like the shipped executors.
 */
function confineSpawn(ctx, argv, policy, shell) {
  if (policy.mode === "danger-full-access" || shell === "wsl" || shell === "gitbash") {
    const sandbox = shell === "wsl"
      ? { mode: policy.mode, enforcement: "wsl-isolation" }
      : shell === "gitbash"
        ? { mode: policy.mode, enforcement: "gitbash-unconfined" }
        : undefined;
    return { argv, sandbox };
  }
  const confined = ctx.sandbox.confine(argv, policy);
  return {
    argv: confined.argv,
    sandbox: { mode: policy.mode, enforcement: confined.enforcement, denialSignatures: confined.denialSignatures }
```

</details>

**依据 5 · 源码核查**：[README.md:157-172](https://github.com/MAXeaglet/dsh-bash-terminal/blob/1b339c277fefaae18794623a07c051c3fc76fd5b/README.md#L157-L172)

作者描述 ConPTY、环境及残留限制

<details>
<summary>查看原文（16行）</summary>

```text
## ⚠️ 安全说明

`shell` 工具在受限模式下：PowerShell 会经 `ctx.sandbox.confine` 包装（fail-closed）；Git Bash 因 Cygwin/MSYS2 与 Windows ACL 受限令牌不兼容而**不包装**（与 dsh 进程同权限）；WSL 因独立 Linux VM 不包装。它是**额外的多终端入口**，不享受官方 `pwsh` 工具的 ConstrainedLanguage 限制。DSH 的文件操作工具（read/write/edit）仍受文件沙箱约束。仅在你信任的会话中使用；需要受沙箱保护的 PowerShell 时请继续使用官方 `pwsh` 工具。

## 交互终端已知限制（ConPTY）

- **PowerShell 5.1 无法在 ConPTY 启动**（0x8009001d）—— 交互式 PowerShell 需要安装 [PowerShell 7](https://github.com/PowerShell/PowerShell/releases)（一次性命令不受影响）。
- **wsl.exe 交互模式在 ConPTY 下可能触发 WSL 服务 RPC 错误**（0x8007072c，偶发）—— 一次性 `wsl -e bash -lc ...` 命令正常；交互会话建议直接用 Windows Terminal / WSL 终端，或重试。
- **Windows 上 node-pty 不接受命名信号**：`signal` 的 `SIGINT` 映射为 Ctrl+C（`\x03`），其他信号（`SIGTERM` / `SIGKILL` / `SIGTSTP` / `SIGHUP`）退化为终止会话。
- Git Bash 交互会话完全正常。

## 已知限制

- WSL 后台进程在超时/中断后可能在发行版内短暂残留（WSL 实例在最后一个进程退出后自动关闭）。
- Git Bash 是 msys2 环境，与 WSL 的 Linux 行为存在差异（路径映射、包可用性）。
- 本插件仅在 `win32` 平台注册工具。
```

</details>

#### 缺口

- 没有实际完成率、延迟和残留数据
  **影响**：日常维护成本未测
  **进一步探讨**：用专用样本验证操作、终止、环境及回退

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
