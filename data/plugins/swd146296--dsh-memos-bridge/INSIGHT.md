# DSH MemOS Bridge

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[f16a0d6](https://github.com/Swd146296/dsh-memos-bridge/tree/f16a0d643d12d07fecb40f1bf240edf0eac05ba8)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Swd146296/dsh-memos-bridge)
<!-- END META -->

> **功能**：通过 DSH 的 MCP 客户端连已有 MemOS 服务，并提供启动前检查。

> **亮点**：[Q01](#research-q01) DSH 可以将记忆动作交给同一 MemOS 服务

> **主要限制**：[Q02](#research-q02) 连接、存储与模型网关各有独立失败和数据边界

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
  - [Q01 · 已经用 MemOS 的人通过 DSH 得到什么？](#detail-section-11)
  - [Q02 · 从本地连接到外部模型的可达与资料范围是什么？](#detail-section-12)
  - [Q03 · 如何判断连接收益及断开后的恢复？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 从 DSH 复用已有 MemOS 记忆库

在独立 MemOS 入口查询与写入

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 经宿主 MCP 暴露 MemOS 能力 | 授权 MemOS 实例、真实部署模型路由及数据治理 |
| 后台 | MemOS 独立子进程 | 授权 MemOS 实例、真实部署模型路由及数据治理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH MCP 客户端 | 是 | 管理 MemOS 子进程与工具 | 使用原 MemOS 入口 |
| MemOS Python 环境、数据库与所需模型网关 | 是 | 工具执行与记忆存储 | 恢复已授权的服务或停用桥接 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 以授权测试库做一次普通记忆写读 | 与旧路径结果一致 |
| 退出 | 在测试实例分开核对连接退出与数据库中的测试条目 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 已有后端加测试资料，增量模型成本未测 | 环境核对和对照 | 实际投入未测 |
| 退出 | 停宿主桥接并单独核对 MemOS 留存 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | DSH 可以将记忆动作交给同一 MemOS 服务 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 连接、存储与模型网关各有独立失败和数据边界

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) DSH 可以将记忆动作交给同一 MemOS 服务

桥接服务为 MCP stdio 提供独立运行器参数

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 连接、存储与模型网关各有独立失败和数据边界

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 在测试实例分开核对连接退出与数据库中的测试条目

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、package.json、scripts/memos_mcp_runner.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Swd146296/dsh-memos-bridge](https://github.com/Swd146296/dsh-memos-bridge)
- **版本号**：0.2.0（[固定提交 f16a0d6](https://github.com/Swd146296/dsh-memos-bridge/tree/f16a0d643d12d07fecb40f1bf240edf0eac05ba8)）
- **版本日期**：2026-11-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 已有后端的维护者可能减少切换界面

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 752 | — | — | 6687 |
| .js | source | 1 | 171 | 84 | 70 | — |
| .mjs | test | 1 | 111 | 86 | 10 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/Swd146296/dsh-memos-bridge/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 f16a0d643d12d07fecb40f1bf240edf0eac05ba8，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已经用 MemOS 的人通过 DSH 得到什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件提供 MemOS 环境和运行器配置。DSH MCP 客户端用 stdio 载入 MemOS 服务，将记忆操作交给 MemOS，而独立服务仍持有自己的存储和模型依赖。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:135-170](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/index.js#L135-L170)

Mount 解析运行器及工作目录并提供服务

<details>
<summary>查看原文（36行）</summary>

```text
export function apply(ctx) {
  const here = dirname(fileURLToPath(import.meta.url))
  const runner = join(here, RUNNER_RELATIVE_PATH)

  const home = resolvePath(envString('MEMOS_HOME'))
  const python = resolvePath(envString('MEMOS_PYTHON')) || 'python'
  const { cwd, note: cwdNote } = resolveCwd(home, process.cwd())
  const { serverName, note: nameNote } = resolveServerName(envString('MEMOS_MCP_SERVER'))

  const notes = [cwdNote, nameNote].filter(Boolean)

  if (!existsSync(runner)) {
    // Fail at mount time with an actionable message: otherwise the mcp-client
    // row dies with a bare ENOENT and the cause (a broken/partial install) is
    // invisible.
    throw new Error(
      `dsh-memos-bridge: the MCP runner is missing at ${runner}. ` +
        'The package install is incomplete — reinstall the bundle ' +
        '(`dsh plugin add <bundle>`) and check that scripts/ is present.',
    )
  }

  if (python === 'python') {
    notes.push(
      'MEMOS_PYTHON is unset; falling back to `python` on PATH. If that is not ' +
        'the MemOS virtualenv, start-up will report that MemOS cannot be imported.',
    )
  }

  const values = { python, runner, cwd, home, serverName }
  ctx.provide(MEMOS_BRIDGE_SERVICE, values)

  for (const note of notes) ctx.logger?.warn?.(`dsh-memos-bridge: ${note}`)
  ctx.logger?.debug?.(
    `dsh-memos-bridge: python=${python} cwd=${cwd} namespace=mcp__${serverName}__*`,
  )
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:33-57](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/cordis.patch.yml#L33-L57)

宿主 MCP 客户端以 stdio 管理子进程

<details>
<summary>查看原文（25行）</summary>

```text
    - id: memos-bridge
      name: dsh-memos-bridge
    - id: memos-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      inject: [memosBridge]
      config:
        transport: stdio
        serverName: !!js ctx.memosBridge.serverName
        command: !!js ctx.memosBridge.python
        args:
          - !!js ctx.memosBridge.runner
        cwd: !!js ctx.memosBridge.cwd
        # Memory writes and LLM-backed search/chat routinely exceed the 60 s
        # client default on a local gateway; MemOS itself has no per-call cap.
        toolCallTimeoutMs: 120000
        # UTF-8 for the child: a Windows console codepage (cp936/cp1252) turns
        # a non-ASCII log line into a UnicodeEncodeError inside the server.
        env:
          PYTHONUTF8: '1'
          PYTHONIOENCODING: 'utf-8'
        # Keep a downed MemOS from disabling the surrounding row set; the
        # reconnect policy brings the tools back once the stack is up.
        failOnStartupError: false
        reconnect:
          enabled: true
```

</details>

**依据 3 · 源码核查**：[scripts/memos_mcp_runner.py:478-507](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/scripts/memos_mcp_runner.py#L478-L507)

独立子进程先检查后启动

<details>
<summary>查看原文（30行）</summary>

```text
    timeout = _float_env("MEMOS_MCP_PREFLIGHT_TIMEOUT", 2.0)
    endpoints = resolve_endpoints(timeout)

    if _enabled("MEMOS_MCP_DEBUG", default=False):
        _log(f"python={sys.executable} cwd={os.getcwd()} memos={_memos_version()}")
        for key, value, source in endpoints:
            _log(f"{key}={value} [{source}]")

    MOSMCPServer = _import_server()

    if _enabled("MEMOS_MCP_PREFLIGHT", default=True):
        if not _preflight_neo4j(timeout):
            return 1
        _preflight_gateways(timeout)

    try:
        server = MOSMCPServer()
    except Exception:  # noqa: BLE001 - surface any init failure as one block
        _log(
            "ERROR: MemOS MOS failed to initialize. "
            "Check that Neo4j/Qdrant are up and .env is configured.\n"
            + traceback.format_exc()
        )
        return 1

    try:
        server.run(transport="stdio")
    except KeyboardInterrupt:
        return 130
    except Exception:  # noqa: BLE001 - a crash mid-session must be logged
```

</details>

#### 缺口

- 真实 DSH 和 MemOS 的工具列表与写读结果
  **影响**：决定连接是否能替代既有入口
  **进一步探讨**：以授权测试库做一次普通记忆写读

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 从本地连接到外部模型的可达与资料范围是什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

stdio 是宿主到 MemOS 进程的链路。运行器另行检查数据库和模型网关；数据库检查失败可阻止启动，网关诊断与工具成功是不同阶段。记忆存储、模型处理与留存取决于 MemOS 的后端配置；网关可达无法证明具体文本由谁保存。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:33-57](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/cordis.patch.yml#L33-L57)

宿主 MCP 客户端以 stdio 管理子进程

<details>
<summary>查看原文（25行）</summary>

```text
    - id: memos-bridge
      name: dsh-memos-bridge
    - id: memos-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      inject: [memosBridge]
      config:
        transport: stdio
        serverName: !!js ctx.memosBridge.serverName
        command: !!js ctx.memosBridge.python
        args:
          - !!js ctx.memosBridge.runner
        cwd: !!js ctx.memosBridge.cwd
        # Memory writes and LLM-backed search/chat routinely exceed the 60 s
        # client default on a local gateway; MemOS itself has no per-call cap.
        toolCallTimeoutMs: 120000
        # UTF-8 for the child: a Windows console codepage (cp936/cp1252) turns
        # a non-ASCII log line into a UnicodeEncodeError inside the server.
        env:
          PYTHONUTF8: '1'
          PYTHONIOENCODING: 'utf-8'
        # Keep a downed MemOS from disabling the surrounding row set; the
        # reconnect policy brings the tools back once the stack is up.
        failOnStartupError: false
        reconnect:
          enabled: true
```

</details>

**依据 2 · 源码核查**：[scripts/memos_mcp_runner.py:478-507](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/scripts/memos_mcp_runner.py#L478-L507)

独立子进程先检查后启动

<details>
<summary>查看原文（30行）</summary>

```text
    timeout = _float_env("MEMOS_MCP_PREFLIGHT_TIMEOUT", 2.0)
    endpoints = resolve_endpoints(timeout)

    if _enabled("MEMOS_MCP_DEBUG", default=False):
        _log(f"python={sys.executable} cwd={os.getcwd()} memos={_memos_version()}")
        for key, value, source in endpoints:
            _log(f"{key}={value} [{source}]")

    MOSMCPServer = _import_server()

    if _enabled("MEMOS_MCP_PREFLIGHT", default=True):
        if not _preflight_neo4j(timeout):
            return 1
        _preflight_gateways(timeout)

    try:
        server = MOSMCPServer()
    except Exception:  # noqa: BLE001 - surface any init failure as one block
        _log(
            "ERROR: MemOS MOS failed to initialize. "
            "Check that Neo4j/Qdrant are up and .env is configured.\n"
            + traceback.format_exc()
        )
        return 1

    try:
        server.run(transport="stdio")
    except KeyboardInterrupt:
        return 130
    except Exception:  # noqa: BLE001 - a crash mid-session must be logged
```

</details>

**依据 3 · 源码核查**：[scripts/memos_mcp_runner.py:338-383](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/scripts/memos_mcp_runner.py#L338-L383)

数据库和模型网关的检查

<details>
<summary>查看原文（46行）</summary>

```text
def _preflight_neo4j(timeout: float) -> bool:
    uri = os.getenv("NEO4J_URI", "bolt://localhost:7687")
    parsed = _host_port(uri, 7687)
    if parsed is None:
        _log(
            f"WARNING: cannot parse NEO4J_URI={uri!r}; skipping the Neo4j preflight "
            "and letting MemOS report the real error."
        )
        return True
    host, port = parsed
    if _reachable(host, port, timeout):
        return True
    if _enabled("MEMOS_MCP_ALLOW_NO_NEO4J", default=False):
        _log(
            f"WARNING: Neo4j is not reachable at {uri} (MEMOS_MCP_ALLOW_NO_NEO4J is "
            "set); starting anyway, graph-backed tools will fail."
        )
        return True
    _log(
        f"ERROR: Neo4j is not reachable at {uri}.\n"
        "  Start the MemOS docker stack first:\n"
        "    docker compose -f <MemOS>/docker/docker-compose.yml up -d\n"
        "  dsh keeps retrying; once the stack is up the memory tools appear "
        "without a restart."
    )
    return False


def _preflight_gateways(timeout: float) -> list[str]:
    """Probe the LLM/embedding gateways; return the labels that are down."""
    down: list[str] = []
    for key, label, default in _ENDPOINTS[:2]:
        uri = os.getenv(key, default)
        parsed = _host_port(uri, 443)
        if parsed is None:
            _log(f"WARNING: cannot parse {key}={uri!r}; skipping its preflight.")
            continue
        host, port = parsed
        if not _reachable(host, port, timeout):
            down.append(label)
            _log(
                f"WARNING: {label} not reachable at {uri}. "
                "add_memory (plain text) works; search_memories/chat need it up."
            )
    return down

```

</details>

#### 缺口

- 实际后端路由、留存和旧客户端重连兼容
  **影响**：关系到私有记忆是否适用
  **进一步探讨**：检查自有环境的依赖状态和数据去向

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何判断连接收益及断开后的恢复？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议已有 MemOS 服务、希望从 DSH 调用记忆的维护者先观察。相较独立 MemOS 入口，桥接让 DSH 通过宿主 MCP 使用同一服务，并提供启动检查。若反复断开或资料去向无法确认，停用宿主桥接，按既有 MemOS 运维保留授权数据。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:135-170](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/index.js#L135-L170)

Mount 解析运行器及工作目录并提供服务

<details>
<summary>查看原文（36行）</summary>

```text
export function apply(ctx) {
  const here = dirname(fileURLToPath(import.meta.url))
  const runner = join(here, RUNNER_RELATIVE_PATH)

  const home = resolvePath(envString('MEMOS_HOME'))
  const python = resolvePath(envString('MEMOS_PYTHON')) || 'python'
  const { cwd, note: cwdNote } = resolveCwd(home, process.cwd())
  const { serverName, note: nameNote } = resolveServerName(envString('MEMOS_MCP_SERVER'))

  const notes = [cwdNote, nameNote].filter(Boolean)

  if (!existsSync(runner)) {
    // Fail at mount time with an actionable message: otherwise the mcp-client
    // row dies with a bare ENOENT and the cause (a broken/partial install) is
    // invisible.
    throw new Error(
      `dsh-memos-bridge: the MCP runner is missing at ${runner}. ` +
        'The package install is incomplete — reinstall the bundle ' +
        '(`dsh plugin add <bundle>`) and check that scripts/ is present.',
    )
  }

  if (python === 'python') {
    notes.push(
      'MEMOS_PYTHON is unset; falling back to `python` on PATH. If that is not ' +
        'the MemOS virtualenv, start-up will report that MemOS cannot be imported.',
    )
  }

  const values = { python, runner, cwd, home, serverName }
  ctx.provide(MEMOS_BRIDGE_SERVICE, values)

  for (const note of notes) ctx.logger?.warn?.(`dsh-memos-bridge: ${note}`)
  ctx.logger?.debug?.(
    `dsh-memos-bridge: python=${python} cwd=${cwd} namespace=mcp__${serverName}__*`,
  )
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:33-57](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/cordis.patch.yml#L33-L57)

宿主 MCP 客户端以 stdio 管理子进程

<details>
<summary>查看原文（25行）</summary>

```text
    - id: memos-bridge
      name: dsh-memos-bridge
    - id: memos-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      inject: [memosBridge]
      config:
        transport: stdio
        serverName: !!js ctx.memosBridge.serverName
        command: !!js ctx.memosBridge.python
        args:
          - !!js ctx.memosBridge.runner
        cwd: !!js ctx.memosBridge.cwd
        # Memory writes and LLM-backed search/chat routinely exceed the 60 s
        # client default on a local gateway; MemOS itself has no per-call cap.
        toolCallTimeoutMs: 120000
        # UTF-8 for the child: a Windows console codepage (cp936/cp1252) turns
        # a non-ASCII log line into a UnicodeEncodeError inside the server.
        env:
          PYTHONUTF8: '1'
          PYTHONIOENCODING: 'utf-8'
        # Keep a downed MemOS from disabling the surrounding row set; the
        # reconnect policy brings the tools back once the stack is up.
        failOnStartupError: false
        reconnect:
          enabled: true
```

</details>

**依据 3 · 源码核查**：[scripts/memos_mcp_runner.py:478-507](https://github.com/Swd146296/dsh-memos-bridge/blob/f16a0d643d12d07fecb40f1bf240edf0eac05ba8/scripts/memos_mcp_runner.py#L478-L507)

独立子进程先检查后启动

<details>
<summary>查看原文（30行）</summary>

```text
    timeout = _float_env("MEMOS_MCP_PREFLIGHT_TIMEOUT", 2.0)
    endpoints = resolve_endpoints(timeout)

    if _enabled("MEMOS_MCP_DEBUG", default=False):
        _log(f"python={sys.executable} cwd={os.getcwd()} memos={_memos_version()}")
        for key, value, source in endpoints:
            _log(f"{key}={value} [{source}]")

    MOSMCPServer = _import_server()

    if _enabled("MEMOS_MCP_PREFLIGHT", default=True):
        if not _preflight_neo4j(timeout):
            return 1
        _preflight_gateways(timeout)

    try:
        server = MOSMCPServer()
    except Exception:  # noqa: BLE001 - surface any init failure as one block
        _log(
            "ERROR: MemOS MOS failed to initialize. "
            "Check that Neo4j/Qdrant are up and .env is configured.\n"
            + traceback.format_exc()
        )
        return 1

    try:
        server.run(transport="stdio")
    except KeyboardInterrupt:
        return 130
    except Exception:  # noqa: BLE001 - a crash mid-session must be logged
```

</details>

#### 缺口

- 退出后工具消失、子进程退出和数据库保留
  **影响**：影响清理责任和回退成本
  **进一步探讨**：在测试实例分开核对连接退出与数据库中的测试条目

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
