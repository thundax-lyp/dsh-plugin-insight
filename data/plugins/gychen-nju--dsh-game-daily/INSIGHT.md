# 游戏日常代理

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bb5fc37](https://github.com/gychen-NJU/dsh-game-daily/tree/bb5fc3768daa79b6337cb2ab010dbf3a9397753a)

<!-- BEGIN META -->
[![GitHub ★ 78](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=78&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gychen-NJU/dsh-game-daily) [![npm 30d 3,627](https://img.shields.io/static/v1?label=npm+30d&message=3%2C627&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-game-daily) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-game-daily)
<!-- END META -->

> **功能**：汇总四款游戏的 Windows 排班、执行及报告入口。

> **亮点**：四种执行依赖保留各自配置，以统一排班和近期记录减少重复检查。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：记录缺失时可能只有失败或未知，已处理状态也可能没有送达会话；注册、运行、实际结果与汇报都要核对。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 玩家怎样从设置走到按周排班？](#detail-section-11)
  - [Q02 · 各游戏执行依赖和重复启动限制相同吗？](#detail-section-12)
  - [Q03 · 如何分清完成、失败及通知状态？](#detail-section-13)
  - [Q04 · 哪种规模适合继续验证？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已使用游戏日常工具的 Windows 玩家集中设置运行时段、检查结果并按失败介入。

分别打开各工具安排时间，手工核对游戏实际进度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 按游戏排班 | 统一保存每周时段 | 依赖 Windows 实际登记 |
| 运行门槛 | 排查依赖及正在运行的任务 | 并发检查未实测 |
| 运行记录 | 按运行编号回看结果 | 已处理不表示会话展示成功 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、Node 与 Windows 计划任务 | 排班必需 | 设置与计划执行 | 无法注册或启动 |
| 目标游戏及对应控制工具 | 真实执行必需 | 完成该游戏流程 | 按依赖缺失失败 |
| 宿主汇报能力 | 会话汇报需要 | 查看 Agent 汇总 | 以本地状态和记录为准 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 玩家先确认单游戏依赖和排班 | 确认系统任务存在 |
| 运行 | 计划任务打开运行器 | 日志记到实际启动及报告 |
| 核查 | 玩家看实际结果与汇报 | 不清楚时回看本地报告再人工判断 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Windows 及外部游戏工具 | 配置适配器与计划 | 耗时未知 |
| 持续 | 游戏和模型资源 | 核实冲突与失败 | 未测模型费和节时 |
| 停止 | 仍需核对计划及进程 | 确认停用实际生效 | 退出行为未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 集中排班 | 游戏有独立时间与注册入口 | 兼容环境与实际触发 |
| 失败回看 | 兜底报告和日志 | 各终止场景覆盖与到达 |
| 节时 | 减少多个工具入口之间切换 | 总收益及人工接管 |

> **思考**：记录缺失时可能只有失败或未知，已处理状态也可能没有送达会话；注册、运行、实际结果与汇报都要核对。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：四种执行依赖保留各自配置，以统一排班和近期记录减少重复检查。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

注册与执行分为两段，报告再由宿主汇总。运行结束、最近失败补录及会话送达须分别核对。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

记录缺失时可能只有失败或未知，已处理状态也可能没有送达会话；注册、运行、实际结果与汇报都要核对。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察兼容工具下单游戏空跑。根据系统任务、报告和实际退出核对是否值得进一步试用。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认任务注册路径、执行脚本和汇报，未运行 Windows、游戏、计划或模型。

- 已检查：作者 README、包清单、源码路径 index.js、lib/tasks.mjs、automation/run-headless.mjs、lib/games.mjs、lib/runner.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包设置、排班、主要启动门槛和汇报。仅源码核查，各游戏工具内部和发行件未验证。
- 下一步：用单游戏空跑核对计划任务、运行日志、汇报和停用后状态，再考虑真实运行。

**分析版本**

- **仓库**：[gychen-NJU/dsh-game-daily](https://github.com/gychen-NJU/dsh-game-daily)
- **版本号**：0.3.13（[固定提交 bb5fc37](https://github.com/gychen-NJU/dsh-game-daily/tree/bb5fc3768daa79b6337cb2ab010dbf3a9397753a)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

已经有一到多个日常工具时，集中看板或可减少重复查看；收益取决于工具本身成熟度和额外的故障核对。[Q04](#research-q04)

用单游戏空跑核对计划任务、运行日志、汇报和停用后状态，再考虑真实运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 26 | 11332 | 9732 | 920 | — |
| .js | source | 2 | 1679 | 1574 | 29 | — |
| .md | source | 19 | 2850 | — | — | 44824 |
| .mjs | test | 1 | 903 | 835 | 45 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/gychen-NJU/dsh-game-daily/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/gychen-NJU/dsh-game-daily/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/gychen-NJU/dsh-game-daily/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对 DSH 设定、独立排班、执行与汇报之间的闭环。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 玩家怎样从设置走到按周排班？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用用户已经在 Windows 上使用一个或多个游戏日常工具，希望有统一的排班和日志。设置保存逐游戏开关、模式、计划和路径。宿主由保存的状态重写计划配置，再另起 PowerShell 注册过程；计划动作使用 Node 调度入口，入口读设置后以 schedule 触发 DSH 无界面运行。保存或启动注册都不能证明任务已注册，应检查登记结果及当次执行。相比每个控制工具分别配置，集中面板提供统一的计划入口和状态。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:429-456](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/index.js#L429-L456)

保存单游戏配置并启动计划注册。

<details>
<summary>查看原文（28行）</summary>

```text
    'POST /apply': async (req) => {
      await ready;
      const body = await readBody(req);
      const patch = sanitizeGamesPatch(body.games);
      store.mutate((state) => {
        for (const [gameId, values] of Object.entries(patch)) {
          const target = state.games[gameId];
          if (!target) continue;
          if (values.enabled !== undefined) target.enabled = values.enabled;
          if (values.mode) target.mode = values.mode;
          if (values.schedule) target.schedule = { ...target.schedule, ...values.schedule };
          if (values.timeoutMin !== undefined) target.timeoutMin = values.timeoutMin;
          if (values.gamePath !== undefined) target.gamePath = values.gamePath;
          target.taskName = taskNameFor(env.taskPrefix, gameId);
        }
      });
      const games = tasksConfigGames(store.get ? store : { get: () => store.state }, env);
      const scriptSync = ensureRegisterScript(env.stateDir);
      const configPath = writeTasksConfig(env.stateDir, {
        taskPrefix: env.taskPrefix,
        games,
        runnerScript: path.join(PLUGIN_ROOT, 'automation', 'run-headless.mjs'),
        scriptPath: registerScriptPath(env.stateDir),
        nodeExe: resolveNodeExe(),
        profile: env.headlessProfile,
        skillsRoot: env.skillsRoot,
      });
      const started = startRegistration({ stateDir: env.stateDir, dryRun: body.dryRun === true });
```

</details>

**依据 2 · 源码核查**：[lib/tasks.mjs:329-363](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/lib/tasks.mjs#L329-L363)

计划参数包含星期、时间及有效状态。

<details>
<summary>查看原文（35行）</summary>

```text
export function writeTasksConfig(stateDir, { taskPrefix, games, runnerScript, scriptPath, nodeExe, profile, skillsRoot }) {
  const dir = automationDir(stateDir);
  fs.mkdirSync(dir, { recursive: true });
  // 双重保险：桌面端里 process.execPath 是 Electron 而不是 node，拿它注册任务会静默空跑。
  const safeNode = nodeExe && /node(\.exe)?$/i.test(String(nodeExe)) ? nodeExe : resolveNodeExe();
  const payload = {
    schemaVersion: 1,
    taskPrefix,
    runnerScript,
    nodeExe: safeNode || process.execPath,
    profile: profile || 'headless',
    skillsRoot: skillsRoot || '',
    generateScript: scriptPath || '',
    stateDir,
    games: games.map((game) => ({
      id: game.id,
      title: game.title,
      taskName: game.taskName,
      time: game.schedule.time,
      weekdays: game.schedule.weekdays,
      catchUp: game.schedule.catchUp === true,
      timeoutMin: game.timeoutMin,
      mode: game.mode === 'dry' ? 'dry' : 'real',
      enabled: game.enabled === true,
    })),
    writtenAt: new Date().toISOString(),
  };
  const file = tasksConfigPath(stateDir);
  fs.writeFileSync(file, `${JSON.stringify(payload, null, 2)}\n`, 'utf8');
  return file;
}

/**
 * 异步启动注册脚本。脚本自己判断是否需要提权（改计划任务需要管理员），
 * 结果写到 register-result.json，调用方靠轮询 state/文件拿结果。
```

</details>

**依据 3 · 源码核查**：[lib/tasks.mjs:365-381](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/lib/tasks.mjs#L365-L381)

启动 PowerShell 注册。

<details>
<summary>查看原文（17行）</summary>

```text
export function startRegistration({ stateDir, dryRun = false, removeAll = false, noElevate = false }) {
  const script = registerScriptPath(stateDir);
  if (!fs.existsSync(script)) return { ok: false, error: `注册脚本不存在：${script}` };
  try {
    fs.rmSync(registerResultPath(stateDir), { force: true });
  } catch {
    /* ignore */
  }
  const args = ['-NoProfile', '-ExecutionPolicy', 'Bypass', '-File', script, '-StateDir', stateDir];
  if (dryRun) args.push('-DryRun');
  if (removeAll) args.push('-Remove', '-All');
  if (noElevate) args.push('-NoElevate');
  const child = spawn(PS, args, { cwd: stateDir, windowsHide: true, stdio: 'ignore', detached: false });
  child.on('error', () => {
    /* 记日志由调用方轮询超时兜底 */
  });
  return { ok: true, pid: child.pid };
```

</details>

**依据 4 · 源码核查**：[automation/run-headless.mjs:58-77](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/automation/run-headless.mjs#L58-L77)

计划入口使用共享运行器。

<details>
<summary>查看原文（20行）</summary>

```text
  log(stateDir, `scheduled run start game=${args.game} mode=${args.mode} profile=${args.profile}`);
  const pluginState = readPluginState(stateDir);
  const guard = !pluginState.ui || pluginState.ui.foregroundGuard !== false;
  const gameState = pluginState.games && pluginState.games[args.game] ? pluginState.games[args.game] : {};
  const timeoutMin = Number.isFinite(Number(gameState.timeoutMin)) ? Number(gameState.timeoutMin) : args.timeoutMin;
  log(stateDir, `foreground guard=${guard ? 'on' : 'off'} timeoutMin=${timeoutMin}`);
  const started = await startRun({
    gameId: args.game,
    mode: args.mode,
    stateDir,
    profile: args.profile,
    trigger: 'schedule',
    skillsRoot: args.skillsRoot || defaultSkillsRoot(),
    timeoutMin,
    guard,
  });
  if (!started.ok) {
    log(stateDir, `start failed: ${started.error}`);
    process.exit(1);
  }
```

</details>

#### 缺口

- 未在 Windows 验证实际注册或错过时点。
  **影响**：保存成功与触发成功有差别。
  **进一步探讨**：核对一条计划的系统状态、启动记录及超时。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 各游戏执行依赖和重复启动限制相同吗？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

四款游戏共用配置表和运行门面，实际适配 BetterGI、Maa-BBB、三月七小助手及绝区零一条龙，各自安装、版本和修复条件不同。启动前检查同游戏现有运行，真实模式发现其他游戏在运行时，手动请求报错，计划请求有限等待。源码呈现的是当前 PID 状态检查与等待逻辑，不能据此推断并发启动具有跨进程原子性。找不到 DSH CLI 或星铁必需的工具时有直接失败路径。

#### 证据与依据

**依据 1 · 源码核查**：[lib/games.mjs:4-69](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/lib/games.mjs#L4-L69)

四款游戏的实际控制适配器。

<details>
<summary>查看原文（66行）</summary>

```text
export const GAMES = [
  {
    id: 'genshin',
    title: '原神',
    subtitle: 'Genshin Impact',
    engine: 'bettergi',
    process: ['YuanShen.exe', 'GenshinImpact.exe'],
    guardProcess: 'YuanShen',
    launcher: 'HYP.exe',
    defaultTime: '11:00',
    defaultTimeoutMin: 150,
    taskKey: 'genshin',
    skillModule: 'bettergi-control',
    skills: ['bettergi-control'],
    canRun: true,
    note: '经 BetterGI 触发「一条龙」，不改 BetterGI 配置。',
  },
  {
    id: 'hi',
    title: '崩坏3',
    subtitle: 'Honkai Impact 3rd',
    engine: 'maa-bbb',
    process: ['BH3.exe'],
    guardProcess: 'BH3',
    launcher: 'HYP.exe',
    defaultTime: '10:00',
    defaultTimeoutMin: 45,
    taskKey: 'hi',
    skillModule: 'maa-bbb-control',
    skills: ['maa-bbb-control'],
    canRun: true,
    note: '按 game-daily-hi 的 14 步流程操作。',
  },
  {
    id: 'sr',
    title: '崩坏：星穹铁道',
    subtitle: 'Honkai: Star Rail',
    engine: 'm7a',
    process: ['StarRail.exe'],
    guardProcess: 'StarRail',
    launcher: 'HYP.exe',
    defaultTime: '10:00',
    defaultTimeoutMin: 60,
    taskKey: 'sr',
    skillModule: 'm7a-control',
    skills: ['m7a-control'],
    canRun: true,
    note: '走三月七小助手（March7thAssistant）：m7a.exe 执行 main（日常+清体力），agent 只负责值守、异常介入与汇报。',
  },
  {
    id: 'zzz',
    title: '绝区零',
    subtitle: 'Zenless Zone Zero',
    engine: 'zzz-od',
    process: ['ZenlessZoneZero.exe'],
    guardProcess: 'ZenlessZoneZero',
    launcher: 'HYP.exe',
    defaultTime: '12:00',
    defaultTimeoutMin: 60,
    taskKey: 'zzz',
    skillModule: 'zzz-od-control',
    skills: ['zzz-od-control'],
    canRun: true,
    note: '走 ZenlessZoneZero-OneDragon（一条龙）后端：打开并登录游戏 → 执行日常应用（邮件/签到/咖啡店/录像店/城募/活跃度/周纪）。',
  },
];
```

</details>

**依据 2 · 源码核查**：[lib/runner.mjs:351-404](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/lib/runner.mjs#L351-L404)

运行检查、等待条件和缺失依赖路径。

<details>
<summary>查看原文（54行）</summary>

```text
export async function startRun({
  gameId,
  mode = 'real',
  stateDir,
  profile = 'headless',
  trigger = 'manual',
  skillsRoot,
  timeoutMin = 90,
  guard = true,
}) {
  const game = gameById(gameId);
  if (!game) return { ok: false, error: `未知游戏：${gameId}` };
  if (!game.canRun) return { ok: false, error: `${game.title} 目前不支持自动代理` };
  if (isRunning(stateDir, gameId)) {
    const current = readRunner(stateDir, gameId);
    return { ok: false, error: `${game.title} 已有一轮在跑（pid ${current.pid}，runId ${current.runId}）` };
  }
  // 上一款游戏还在跑时不要抢：计划任务会等它收尾（最长 20 分钟），手动运行直接报错。
  if (mode === 'real') {
    const busyNow = () =>
      Object.keys(GAME_PROCESSES).filter((otherId) => otherId !== gameId && isRunning(stateDir, otherId));
    let busy = busyNow();
    if (busy.length) {
      if (trigger !== 'schedule') {
        const titles = busy.map((id) => (gameById(id) || { title: id }).title).join('、');
        return { ok: false, error: `${titles} 的日常还在跑，等它结束再试` };
      }
      const waitMs = Math.max(0, Number(process.env.DSH_GAME_DAILY_WAIT_MS) || 20 * 60 * 1000);
      const deadline = Date.now() + waitMs;
      appendLog(
        path.join(stateDir, 'automation', 'wait.log'),
        `# ${new Date().toISOString()} ${gameId}: waiting for ${busy.join(',')} to finish (max ${Math.round(waitMs / 1000)}s)\n`,
      );
      while (busyNow().length && Date.now() < deadline) sleepSync(15000);
      busy = busyNow();
      if (busy.length) {
        const titles = busy.map((id) => (gameById(id) || { title: id }).title).join('、');
        return { ok: false, error: `${titles} 的日常超过等待上限还没结束，跳过本轮` };
      }
    }
  }
  const dsh = resolveDsh();
  if (!dsh) return { ok: false, error: '找不到 dsh CLI，无法起 headless 运行' };

  // 崩铁：M7A 未安装就别起 headless 了（既省 token，也避免 agent 乱点屏幕）。
  if (game && game.engine === 'm7a') {
    const m7a = m7aInstallInfo();
    if (!m7a.ok) {
      return {
        ok: false,
        error: m7a.legacyOnly
          ? `只找到旧版三月七小助手（${m7a.legacyRoot}，没有 m7a.exe），请先升级`
          : '三月七小助手未安装（m7a.exe 不存在），先在设置页「依赖体检」里点「让 DSH 协助安装」',
      };
```

</details>

#### 缺口

- 各游戏版本及同时触发时的实际结果未知。
  **影响**：无法承诺连续完成或互不抢占。
  **进一步探讨**：逐个独立验证，再确认调度冲突及退出。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何分清完成、失败及通知状态？

**研究主题**：工程质量与复用、缺陷与关键质疑、贡献与相对优势

#### 完整回答

每轮保存报告及元数据。运行器退出时缺报告会尝试写兜底，退出码为 0 且无报告仍记未知。宿主对最近三轮补录，超过三分钟且无活动运行、无报告时可补记失败。若选择汇报会话，它可以复用或新建，失败会写日志，之后仍将该轮标为 delivered。因此面板中的已处理和真实收到汇报有差别，游戏结果应回看实际报告或人工核证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/runner.mjs:308-338](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/lib/runner.mjs#L308-L338)

零退出码但无报告时仍为未知。

<details>
<summary>查看原文（31行）</summary>

```text
export function fallbackReport({ gameId, mode, runId, exitCode, signal, durationMs, reason, logTail, logFile, runDir, startedMs }) {
  const code = Number.isFinite(Number(exitCode)) ? Number(exitCode) : -1;
  const namedSignal = typeof signal === 'string' && signal ? signal : '';
  const elapsed = Number.isFinite(Number(durationMs)) && Number(durationMs) >= 0 ? Math.round(Number(durationMs)) : null;
  const notes =
    reason ||
    (namedSignal
      ? `headless 被信号 ${namedSignal} 终止（常见于外部 taskkill、超时清理或进程崩溃），未写报告`
      : code === -1
        ? 'headless 子进程没有起来（spawn 失败），未写报告'
        : code === 0
          ? 'headless 正常退出但没有写报告，状态未知'
          : `headless 退出码 ${code}，未写报告`);
  const session = latestSessionAfter(Number(startedMs) || Date.now() - 30 * 60 * 1000);
  return {
    schemaVersion: 1,
    status: code === 0 ? 'unknown' : 'failed',
    mode,
    runId,
    game: gameId,
    startedAt: Number.isFinite(Number(startedMs)) ? new Date(Number(startedMs)).toISOString() : '',
    endedAt: new Date().toISOString(),
    steps: [],
    exit: { code, signal: namedSignal || null, durationMs: elapsed },
    evidence: [
      `exitCode=${code}`,
      `signal=${namedSignal || 'none'}`,
      ...(elapsed === null ? [] : [`elapsedMs=${elapsed}`]),
      ...(logFile ? [`log=${logFile}`] : []),
      ...(session ? [`session=${session}`] : []),
    ],
```

</details>

**依据 2 · 源码核查**：[lib/runner.mjs:686-716](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/lib/runner.mjs#L686-L716)

进程退出尝试兜底。

<details>
<summary>查看原文（31行）</summary>

```text
    try {
      const current = readJsonSafe(metaPathOf(stateDir, gameId, runId)) || meta;
      writeJson(metaPathOf(stateDir, gameId, runId), { ...current, finishedAt, exitCode: code, cleanup });
    } catch {
      /* ignore */
    }
    if (!fs.existsSync(reportPath)) {
      let tail = '';
      try {
        tail = fs.readFileSync(logFile, 'utf8').split('\n').slice(-40).join('\n');
      } catch {
        tail = '';
      }
      try {
        writeJson(
          reportPath,
          fallbackReport({
            gameId,
            mode,
            runId,
            exitCode: code,
            signal,
            durationMs: Date.now() - startedMs,
            logTail: tail,
            logFile,
            runDir,
            startedMs,
          }),
        );
      } catch {
        /* ignore */
```

</details>

**依据 3 · 源码核查**：[index.js:271-314](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/index.js#L271-L314)

有限的补录范围与无报告失败分支。

<details>
<summary>查看原文（44行）</summary>

```text
  /** 把已经收尾、但还没记进 state 的运行算出来：记 state、发通知、按需开汇报会话。 */
  async function reconcile() {
    const state = store.get();
    const done = [];
    for (const game of GAMES) {
      if (!game.canRun) continue;
      const runs = listRuns(env.stateDir, game.id, { limit: 3 });
      for (const run of runs) {
        if (!run.hasReport || !run.summary) continue;
        const known = (state.runs[game.id] || []).find((row) => row.runId === run.runId);
        if (known) continue;
        const meta = readJsonSafe(metaPathOf(env.stateDir, game.id, run.runId)) || {};
        const summary = summarizeRun(run.runId, meta, { status: run.summary.status, mode: run.summary.mode });
        store.recordRun(game.id, { ...summary, mode: run.summary.mode || summary.mode });
        done.push({ game, run, summary });
      }
    }
    // 兜底：进程被外部终止（例如被计划任务强杀）时不会有 report.json，
    // 以前这种情况完全静默。这里补一条失败记录，让用户至少收到通知与历史。
    const now = Date.now();
    for (const game of GAMES) {
      if (!game.canRun) continue;
      if (isRunning(env.stateDir, game.id)) continue;
      const runs = listRuns(env.stateDir, game.id, { limit: 3 });
      for (const run of runs) {
        if (run.hasReport) continue;
        const meta = readJsonSafe(metaPathOf(env.stateDir, game.id, run.runId)) || {};
        const startedAt = Date.parse(meta.startedAt || '');
        if (!Number.isFinite(startedAt) || now - startedAt < 3 * 60 * 1000) continue;
        const known = (state.runs[game.id] || []).find((row) => row.runId === run.runId);
        if (known) continue;
        const summary = summarizeRun(run.runId, meta, { status: 'failed', mode: meta.mode || 'real' });
        store.recordRun(game.id, { ...summary, mode: meta.mode || summary.mode });
        done.push({
          game,
          run,
          summary,
          missingReport: true,
          report: {
            status: 'failed',
            notes: '进程被终止或崩溃，未写 report.json（可能超过执行时限或被手动结束）',
          },
        });
      }
```

</details>

**依据 4 · 源码核查**：[index.js:360-377](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/index.js#L360-L377)

即使会话汇报失败，仍会标记已处理。

<details>
<summary>查看原文（18行）</summary>

```text
              store.mutate((current) => {
                current.reportSessionIds = { ...(current.reportSessionIds || {}), [game.id]: result.sessionId };
              });
            }
          } else {
            logger.log(`汇报会话创建失败：${result.error}`);
            deliveryLog(env.stateDir, `${game.id}/${run.runId} 汇报会话创建失败：${result.error}`);
          }
        } catch (error) {
          logger.log(`汇报会话异常：${String((error && error.message) || error)}`);
          deliveryLog(env.stateDir, `${game.id}/${run.runId} 汇报会话异常：${String((error && error.message) || error)}`);
        }
      }
      store.mutate((current) => {
        const list = current.runs[game.id] || [];
        const row = list.find((entry) => entry.runId === run.runId);
        if (row) row.delivered = true;
      });
```

</details>

#### 缺口

- Windows 强制结束、宿主离线及再连接的运行行为未验证。
  **影响**：可能只有本地失败记录或失去会话汇报。
  **进一步探讨**：单独核对报告、用户实际看到的汇报与状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪种规模适合继续验证？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已经使用某一适配工具的 Windows 玩家可观察一次空跑的排班、日志与结束，再决定是否允许真实账号运行。空跑可帮助确认状态流转，不能代替实测游戏完成。与该工具原本的排班和手工检查对照实际设置时间、人工接管次数、计算和模型成本、失败识别以及停用后还会不会触发。只需单工具而其原排班和结果已够用、或在前台被占用和汇报错误时，沿用现有单工具流程。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:495-525](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/index.js#L495-L525)

卸载排班和手动运行属于不同操作；手动路由支持 dry。

<details>
<summary>查看原文（31行）</summary>

```text
        state.automation.tasksRegistered = false;
      });
      ensureRegisterScript(env.stateDir);
      const started = startRegistration({ stateDir: env.stateDir, removeAll: true });
      return { ok: started.ok !== false, registration: started };
    },

    'POST /run': async (req) => {
      await ready;
      const body = await readBody(req);
      const gameId = body.game;
      if (!GAME_IDS.includes(gameId)) return { ok: false, error: `未知游戏：${gameId}` };
      const game = gameById(gameId);
      if (!game.canRun) return { ok: false, error: `${game.title} 目前不支持自动代理` };
      const settings = store.get().games[gameId];
      const mode = body.mode === 'dry' || body.mode === 'real' ? body.mode : settings.mode;
      const started = await startRun({
        gameId,
        mode,
        stateDir: env.stateDir,
        profile: env.headlessProfile,
        trigger: body.trigger === 'schedule' ? 'schedule' : 'manual',
        skillsRoot: env.skillsRoot,
        timeoutMin: settings.timeoutMin,
        guard: store.get().ui.foregroundGuard !== false,
      });
      if (!started.ok) return { ok: false, error: started.error };
      store.mutate((state) => {
        state.games[gameId].lastRunId = started.runId;
      });
      return { ok: true, runId: started.runId, pid: started.pid, runDir: started.runDir };
```

</details>

**依据 2 · 源码核查**：[automation/run-headless.mjs:78-104](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/automation/run-headless.mjs#L78-L104)

计划运行的期限、停止和超时报告。

<details>
<summary>查看原文（27行）</summary>

```text
  log(stateDir, `headless spawned pid=${started.pid} runId=${started.runId}`);

  // 看门狗预算：比计划任务的执行时限少 5 分钟。到点由插件自己收尾（停 headless、
  // 写兜底报告），而不是等 Windows 把整个进程树杀掉——那样连报告都不会留下。
  const budgetMin = Math.max(5, Math.round(timeoutMin) - 5);
  const deadline = Date.now() + budgetMin * 60 * 1000;
  const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
  while (Date.now() < deadline) {
    await sleep(5000);
    if (!isRunning(stateDir, args.game)) break;
  }
  if (isRunning(stateDir, args.game)) {
    log(stateDir, `watchdog: ${budgetMin}min budget reached (timeoutMin=${timeoutMin}), stopping run`);
    try {
      stopRun({ stateDir, gameId: args.game });
    } catch (error) {
      log(stateDir, `watchdog: stopRun failed: ${String((error && error.message) || error)}`);
    }
    const stopDeadline = Date.now() + 60 * 1000;
    while (isRunning(stateDir, args.game) && Date.now() < stopDeadline) await sleep(2000);
    if (!readReport(stateDir, args.game, started.runId)) {
      try {
        writeJson(reportPathOf(stateDir, args.game, started.runId), {
          schemaVersion: 1,
          status: 'timeout',
          mode: args.mode,
          runId: started.runId,
```

</details>

**依据 3 · 源码核查**：[lib/runner.mjs:308-331](https://github.com/gychen-NJU/dsh-game-daily/blob/bb5fc3768daa79b6337cb2ab010dbf3a9397753a/lib/runner.mjs#L308-L331)

失败报告和真实结果分开。

<details>
<summary>查看原文（24行）</summary>

```text
export function fallbackReport({ gameId, mode, runId, exitCode, signal, durationMs, reason, logTail, logFile, runDir, startedMs }) {
  const code = Number.isFinite(Number(exitCode)) ? Number(exitCode) : -1;
  const namedSignal = typeof signal === 'string' && signal ? signal : '';
  const elapsed = Number.isFinite(Number(durationMs)) && Number(durationMs) >= 0 ? Math.round(Number(durationMs)) : null;
  const notes =
    reason ||
    (namedSignal
      ? `headless 被信号 ${namedSignal} 终止（常见于外部 taskkill、超时清理或进程崩溃），未写报告`
      : code === -1
        ? 'headless 子进程没有起来（spawn 失败），未写报告'
        : code === 0
          ? 'headless 正常退出但没有写报告，状态未知'
          : `headless 退出码 ${code}，未写报告`);
  const session = latestSessionAfter(Number(startedMs) || Date.now() - 30 * 60 * 1000);
  return {
    schemaVersion: 1,
    status: code === 0 ? 'unknown' : 'failed',
    mode,
    runId,
    game: gameId,
    startedAt: Number.isFinite(Number(startedMs)) ? new Date(Number(startedMs)).toISOString() : '',
    endedAt: new Date().toISOString(),
    steps: [],
    exit: { code, signal: namedSignal || null, durationMs: elapsed },
```

</details>

#### 缺口

- 未观察真实 Windows 前台、账号、赛程及模型成本。
  **影响**：空跑可能高估兼容与实际节时。
  **进一步探讨**：先核对单游戏的空跑报告与计划退出。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
