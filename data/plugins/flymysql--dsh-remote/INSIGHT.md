# DSH Remote

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bc5bfb9](https://github.com/flymysql/dsh-remote/tree/bc5bfb91cc424e7151d07f7eff19203fa3bd7858)

<!-- BEGIN META -->
[![GitHub ★ 401](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=401&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/flymysql/dsh-remote) [![npm 30d 513,718](https://img.shields.io/static/v1?label=npm+30d&message=513%2C718&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote)
<!-- END META -->

> **功能**：Host 以插件工具与 Web 路由连接获准 SSH 工作区，并管理本机镜像、选择和命令状态。

> **亮点**：远程浏览器场景不会直接使用宿主系统对话框。[Q01](#research-q01)

> **主要限制**：连接策略按系统 SSH 能力选择同一目标的实际传输，可用系统原工具核对；独立 PowerShell 请求统一清除超时定时器。[Q02](#research-q02)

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
  - [Q01 · 远程浏览器选择本机路径时会有什么可见结果？](#detail-section-11)
  - [Q02 · 连接回退、命令超时和本地落盘各有什么边界？](#detail-section-12)
  - [Q03 · 什么情况下用它减少重复路径交接？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经远程浏览器反复维护测试工作区的团队，选错宿主路径或等待不可见对话框会打断检查。

直接 SSH 核对目标机、工作目录和只读文件，再人工把结果传回 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Host 路由 | 工作区连接与选择 | 需授权 |
| 模型工具 | 工作区操作 | 只读验证范围 |
| 界面 | 选择交互与退路 | 兼容客户端 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Host 以插件工具与 Web 路由连接获准 SSH 工作区，并管理本机镜像、选择和命令状态。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 直接 SSH 核对目标机、工作目录和只读文件，再人工把结果传回 DSH。 | 确认原状态 |
| 检查代表路径 | 有多机测试环境的维护者可用独立假机检查只读路径。 | 远程浏览器的对话框门控和失败提示。 |
| 对照和恢复 | 以同一份临时只读工程测试交接路径与手工核对。 | 不足以扩大采用到敏感文件或自动化变更。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容 DSH 与合成主机 | 核授权和目标路径 | 工时未测 |
| 持续 | 本地镜像与日志 | 核权限和退路 | 压力未测 |
| 恢复 | 原生 SSH | 校验目标和结束状态 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 远程浏览器场景不会直接使用宿主系统对话框。 | 不足以扩大采用到敏感文件或自动化变更。 |
| 假设目标 | 未验证假设：有明确的应用内选择和错误结果，可减少重复询问宿主目录的时间。 | 无明显迁移前后处理耗时及真实浏览兼容样本。 |

> **思考**：连接策略按系统 SSH 能力选择同一目标的实际传输，可用系统原工具核对；独立 PowerShell 请求统一清除超时定时器。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：远程浏览器场景不会直接使用宿主系统对话框。[Q01](#research-q01)

系统后端决策。 连接策略按系统 SSH 能力选择同一目标的实际传输，可用系统原工具核对；独立 PowerShell 请求统一清除超时定时器。

<a id="detail-section-5"></a>

### 1.4 主要限制

连接策略按系统 SSH 能力选择同一目标的实际传输，可用系统原工具核对；独立 PowerShell 请求统一清除超时定时器。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

有多机测试环境的维护者可用独立假机检查只读路径。相比把目录手工传进 DSH，插件有可核的路径选择和状态。目标身份或处置状态不符就回已有批准的 SSH 会话。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/main.js、lib/routes-workspace.js、lib/backend-choice.js、lib/powershell-session.js、lib/mirror-paths.js、lib/audit.js、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，仅聚焦授权环境的路径、权限与终态；未连接服务器、操作凭据或运行命令。
- 下一步：以同一份临时只读工程测试交接路径与手工核对。

**分析版本**

- **仓库**：[flymysql/dsh-remote](https://github.com/flymysql/dsh-remote)
- **版本号**：1.6.7（[固定提交 bc5bfb9](https://github.com/flymysql/dsh-remote/tree/bc5bfb91cc424e7151d07f7eff19203fa3bd7858)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：有明确的应用内选择和错误结果，可减少重复询问宿主目录的时间。[Q03](#research-q03)

以同一份临时只读工程测试交接路径与手工核对。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 45 | 7693 | — | — | 143543 |
| .mjs | source | 46 | 5424 | 4455 | 741 | — |
| .js | source | 73 | 35338 | 25007 | 9333 | — |
| .mjs | test | 3 | 205 | 142 | 43 | — |
| .cjs | source | 2 | 630 | 360 | 242 | — |
| .mjs | example | 7 | 295 | 284 | 9 | — |
| .js | example | 2 | 37 | 33 | 4 | — |
| .js | test | 228 | 45231 | 36255 | 5768 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/flymysql/dsh-remote/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 120](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=120&color=737b86&logo=github)](https://github.com/flymysql/dsh-remote/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 118](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=118&color=737b86&logo=github)](https://github.com/flymysql/dsh-remote/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：获准维护多机器工程时，是否能辨认文件选择发生在哪里、目标工作区是否正确及连接失败后如何回退？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 远程浏览器选择本机路径时会有什么可见结果？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

远程浏览器场景不会直接使用宿主系统对话框。路由先得到可用选择能力，远程用户可走应用内浏览；缺该能力时立即得到路径提示。合格结果是合成工作区选择能看到实际路径及对应提示，Host 文件和远端授权仍各有范围。与直接 SSH 对照目标身份和结果，不使用真实凭据。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-9](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/cordis.patch.yml#L7-L9)

挂载真实 DSH Remote 包。

```text
- insert:
    - id: dsh-remote
      name: 'dsh-remote'
```

**依据 2 · 源码核查**：[lib/main.js:3763-3773](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/main.js#L3763-L3773)

Host 注册模型工具。

<details>
<summary>查看原文（11行）</summary>

```text
        }
      },
    }),

  ]

  for (const t of tools) {
    ctx.tools.register(t)
  }

  // ── system-prompt injection: session-aware remote workspace ──────────────
```

</details>

**依据 3 · 源码核查**：[lib/main.js:5085-5094](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/main.js#L5085-L5094)

Host 接入远程工作区 HTTP transport。

<details>
<summary>查看原文（10行）</summary>

```text
    ...createMiscRoutes({
      sendJson, readBody, config, dshBase, ctx, termSecretFile, writeTermSecretPayload, termSecretOk, machines, machinePassword,
      getHostApi: () => hostApi,
    }),
  ]

  registerHttpTransports(ctx, routes)

  // Publish the credential-bridge payload as soon as the loopback origin is
  // known (the listener may still be binding at apply time — retry once).
```

</details>

**依据 4 · 源码核查**：[lib/routes-workspace.js:185-210](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/routes-workspace.js#L185-L210)

远程浏览器的对话框门控和失败提示。

<details>
<summary>查看原文（26行）</summary>

```text
            } catch (err) {
              outcome = null
            }
          }
          // Prefer a REAL OS dialog over the browse backend: operators expect
          // an Explorer-style chooser, and the own spawn (PowerShell
          // FolderBrowserDialog / osascript / zenity-kdialog) works even where
          // the host mounted browse — DSH Desktop (Electron) deliberately
          // mounts browse on win32 because the native backend's koffi dialog
          // worker cannot run under Electron, but a plain child process can.
          if (!outcome) {
            // A remote browser must never reach pickLocalNative(): the dialog
            // would be painted on this host and the request would hang until
            // PICK_TIMEOUT_MS. Serve the in-app browser when the host has one;
            // otherwise fail fast with the "type the path" hint.
            if (fallback === 'browse') return sendJson(res, 200, { ok: true, kind: 'browse', via: 'browse' })
            if (fallback === 'path-required') {
              return sendJson(res, 409, { ok: false, code: 'remote-client-needs-path', error: REMOTE_PICK_UNREACHABLE })
            }
            via = 'own'
            try {
              outcome = await pickLocalNative()
            } catch (err) {
              // No usable OS dialog (headless host, missing chooser binary):
              // fall back to the host's browse capability — fs-only, works
              // display-less — served as an in-app browser by the client
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 连接回退、命令超时和本地落盘各有什么边界？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

连接策略按系统 SSH 能力选择同一目标的实际传输，可用系统原工具核对；独立 PowerShell 请求统一清除超时定时器。审计日志和镜像使用更窄的本机权限，但 Windows 权限仍靠系统。旧镜像和记忆为本地数据，文件读写、审计和记忆需独立验证，不能从连接成功推断其他操作完整。

#### 证据与依据

**依据 1 · 源码核查**：[lib/backend-choice.js:55-78](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/backend-choice.js#L55-L78)

系统后端决策。

<details>
<summary>查看原文（24行）</summary>

```text
/**
 * The backend a machine must dial with.
 *
 * @param {object} m - machine record, resolved connect identity, or request body.
 *   `requiresSystemSsh` (set by lib/sshconfig.js when ~/.ssh/config carries a
 *   ProxyCommand for the host) forces the system-`ssh` backend.
 * @param {object} cfg - the plugin Config (its `backend` is the fallback).
 * @returns {'openssh'|'native'}
 */
export function backendFor(m, cfg) {
  // Issue #351: a ~/.ssh/config ProxyCommand is a LOCAL command. Native (ssh2)
  // cannot run it and would dial the final host itself — for a bastion-only
  // target that is a guaranteed handshake timeout. `ssh <alias>` executes the
  // user's own ProxyCommand, so this machine is pinned to the ssh backend.
  if (m && m.requiresSystemSsh) return 'openssh'
  const chosen = String((m && m.backend) || (cfg && cfg.backend) || 'native')
  if (chosen === 'openssh') return 'openssh'
  return nativeUsableCredential(m) ? 'native' : 'openssh'
}

/**
 * The backend the settings "test connection" probe must dial with.
 *
 * The probe has to dial exactly like the real connect — including the hosts
```

</details>

**依据 2 · 源码核查**：[lib/powershell-session.js:45-62](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/powershell-session.js#L45-L62)

完成、超时等结算清理。

<details>
<summary>查看原文（18行）</summary>

```text

  _failPending(reason) {
    for (const [id, entry] of this.pending) this._settle(id, entry, closedResult(reason))
  }

  /** Settle a command exactly once AND disarm its deadline. #373: an aborted,
   *  timed-out or crashed command must never leave a live timer that later
   *  fires into the NEXT command's worker (closing it and its promoted
   *  background jobs) — every settle path funnels through this cleanup. */
  _settle(id, entry, result) {
    if (!this.pending.has(id)) return
    this.pending.delete(id)
    if (entry.timer) clearTimeout(entry.timer)
    entry.finish(result)
  }

  _ensureChild() {
    if (this.child) return this.child
```

</details>

**依据 3 · 源码核查**：[lib/mirror-paths.js:11-23](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/mirror-paths.js#L11-L23)

镜像目录请求私有权限。

<details>
<summary>查看原文（13行）</summary>

```text
// existing tree created by an older build (0755 under a 0755 DSH_HOME) is
// tightened when the mirror is next opened. Windows ignores the mode; there the
// user profile already restricts access, and the ACL is inherited.
const PRIVATE_DIR_MODE = 0o700
const ensurePrivateDir = (dir) => {
  try { chmodSync(dir, PRIVATE_DIR_MODE) } catch { /* Windows / filesystem without POSIX modes */ }
}
const lstat = (p) => lstatSync(p, { throwIfNoEntry: false })

function childDirectories(dir) {
  try {
    return readdirSync(dir, { withFileTypes: true })
      .filter(entry => entry.isDirectory())
```

</details>

**依据 4 · 源码核查**：[lib/audit.js:183-198](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/audit.js#L183-L198)

落盘审计权限。

<details>
<summary>查看原文（16行）</summary>

```text
 *
 * The log records the COMMAND TEXT of every remote operation, and that text
 * routinely carries credentials typed inline (`export TOKEN=…`, `curl -u
 * user:password`). A plain appendFileSync creates the file with the process
 * umask — 0644 on a typical host — while every other secret-bearing file this
 * plugin writes (machines.json, memory entries, the terminal bridge) is 0600.
 * `mode` only applies at creation, so an install that already has a
 * world-readable log is tightened by the chmod.
 *
 * @param {string} file - absolute path of the audit log.
 * @param {string} line - one formatted audit line (formatAuditLine output).
 */
export function appendAuditLine(file, line) {
  appendFileSync(file, line, { encoding: 'utf8', mode: 0o600 })
  try { chmodSync(file, 0o600) } catch { /* Windows: the parent dir is already user-private */ }
}
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:14-26](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/CHANGELOG.md#L14-L26)

作者关于存储和凭据桥回退说明。

<details>
<summary>查看原文（13行）</summary>

```text
## 1.6.7 — 2026-12-03
### 安全：凭据红线与文件权限收紧（#375 / #376）

- **`rw_memory_write` 红线覆盖各 shell 拼写（#375 / PR #377）**：`` 边界无法命中 `AWS_SECRET_ACCESS_KEY`、`DB_PASSWORD`、`GITHUB_TOKEN` 这类前缀式变量名（`_` 是单词字符），现已支持标识符前后缀；新增 `uri-credential`（`scheme://user:pass@host`）、`session-header`（`Cookie: session=…`、`Authorization: Basic …`）、`shell-set-assignment`（fish `set -gx`）、`powershell-env-setter`（`[Environment]::SetEnvironmentVariable`）、`windows-credential-cli`（`cmdkey /pass:`、`net use … /user:`）五组模式。占位符与普通散文放行规则不变。
- **插件数据树私有权限（#376 / PR #378）**：审计日志（含远端命令原文）改为创建即 0600 并对既有文件 chmod；镜像根与镜像目录创建 0700、再次打开时收紧。轮转经 rename 权限保留；Windows 上 chmod 为 no-op，由用户配置文件 ACL 决定。

### 修复：终端凭据桥失效时回退交互式密码输入（#380 / PR #381）

- 保存密码的凭据桥返回 401 / 超时 / 坏响应时，不再被强制 askpass 卡死：先探测桥，失败则复用 plain-login 语义（移除本次启动的 cd-and-exec 远程命令，保留 `-tt` / 目标用户 / 端口），用户手动输入密码；200 且返回有效密码时保留原自动 cd 与强制 askpass。带回退提示（中英文）。

### 设置页：IDE 按钮开关与自动展开统一控件（PR #379）

- 「显示「IDE 模式」按钮」原先独立复选框，与紧邻的宿主 Switch 不一致；现统一为宿主 Switch（无 Switch 时回落 RwCheckbox，行为不变）。
```

</details>

#### 缺口

- 实际权限、镜像状态同步和异常退出未验证。
  **影响**：远程操作开始、中止和成功都需要独立证据，不能凭界面推断。
  **进一步探讨**：隔离 Host 只模拟选择/连接和超时，复核目标路径与遗留进程。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么情况下用它减少重复路径交接？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：有明确的应用内选择和错误结果，可减少重复询问宿主目录的时间。首次需要兼容 DSH 和本地假机；持续复核路径、镜像权限和日志保留；失败用独立批准的 SSH 路径只读核对。首次、重复和恢复耗时及失败率均未测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/routes-workspace.js:185-210](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/routes-workspace.js#L185-L210)

应用浏览与立即报错。

<details>
<summary>查看原文（26行）</summary>

```text
            } catch (err) {
              outcome = null
            }
          }
          // Prefer a REAL OS dialog over the browse backend: operators expect
          // an Explorer-style chooser, and the own spawn (PowerShell
          // FolderBrowserDialog / osascript / zenity-kdialog) works even where
          // the host mounted browse — DSH Desktop (Electron) deliberately
          // mounts browse on win32 because the native backend's koffi dialog
          // worker cannot run under Electron, but a plain child process can.
          if (!outcome) {
            // A remote browser must never reach pickLocalNative(): the dialog
            // would be painted on this host and the request would hang until
            // PICK_TIMEOUT_MS. Serve the in-app browser when the host has one;
            // otherwise fail fast with the "type the path" hint.
            if (fallback === 'browse') return sendJson(res, 200, { ok: true, kind: 'browse', via: 'browse' })
            if (fallback === 'path-required') {
              return sendJson(res, 409, { ok: false, code: 'remote-client-needs-path', error: REMOTE_PICK_UNREACHABLE })
            }
            via = 'own'
            try {
              outcome = await pickLocalNative()
            } catch (err) {
              // No usable OS dialog (headless host, missing chooser binary):
              // fall back to the host's browse capability — fs-only, works
              // display-less — served as an in-app browser by the client
```

</details>

**依据 2 · 源码核查**：[lib/powershell-session.js:45-62](https://github.com/flymysql/dsh-remote/blob/bc5bfb91cc424e7151d07f7eff19203fa3bd7858/lib/powershell-session.js#L45-L62)

异常清理观察。

<details>
<summary>查看原文（18行）</summary>

```text

  _failPending(reason) {
    for (const [id, entry] of this.pending) this._settle(id, entry, closedResult(reason))
  }

  /** Settle a command exactly once AND disarm its deadline. #373: an aborted,
   *  timed-out or crashed command must never leave a live timer that later
   *  fires into the NEXT command's worker (closing it and its promoted
   *  background jobs) — every settle path funnels through this cleanup. */
  _settle(id, entry, result) {
    if (!this.pending.has(id)) return
    this.pending.delete(id)
    if (entry.timer) clearTimeout(entry.timer)
    entry.finish(result)
  }

  _ensureChild() {
    if (this.child) return this.child
```

</details>

#### 缺口

- 无明显迁移前后处理耗时及真实浏览兼容样本。
  **影响**：不足以扩大采用到敏感文件或自动化变更。
  **进一步探讨**：以同一份临时只读工程测试交接路径与手工核对。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
