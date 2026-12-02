# Ouroboros 的 DSH MCP 接入

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[179cf49](https://github.com/Q00/ouroboros/tree/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 6,397](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C397&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Q00/ouroboros)
<!-- END META -->

> **功能**：把规格访谈和运行入口装入 DSH，会话退路仍可保留 CLI。

> **亮点**：已有 Profile 复用可恢复的服务接线。[Q01](#research-q01)

> **主要限制**：发现工具、首次后端调用与执行完成需要不同验收。[Q02](#research-q02)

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
  - [Q01 · 安装子包为 DSH 用户省掉哪些接线？](#detail-section-11)
  - [Q02 · 启动成功和首调成功如何区分？](#detail-section-12)
  - [Q03 · 宿主执行、DSH 模型后端和上游工作流升级分别改变什么？](#detail-section-13)
  - [Q04 · 如何控制试用、退出和首调诊断成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合标准化访谈、规格评审和执行阶段的 DSH 团队。

沿用独立 Ouroboros CLI 或自配 MCP。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 访谈与规格 | 将约束沉淀为待评审规格 | 必须有已配置后端 |
| 宿主执行 | 把执行发回宿主会话 | 要求任务范围与桥 |
| 恢复 | 安装失效时可重载 | 须确认工具与首调 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 uv/Python | 必需 | 挂载和启动 stdio | 工具缺席 |
| 模型后端 | 访谈必需 | 调用约束和规格 | 首调失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 发现 | 检查独立宿主工具列表 | 确认服务来源 |
| 试用 | 提交无副作用需求 | 检查可读规格 |
| 退出 | 撤试用连接 | 原 CLI 可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 启动 | 解析缓存与模型连接 | 确认版本 | 未实测 |
| 持续 | 模型调用 | 评审规格 | 取决于实际后端 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 接线 | 单 Profile 使用访谈工具 | 任务收益未测 |
| 失败识别 | 有可区分的连接与运行阶段 | 恢复效果未测 |

> **思考**：发现工具、首次后端调用与执行完成需要不同验收。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：已有 Profile 复用可恢复的服务接线。[Q01](#research-q01)

Patch 声明宿主客户端、有限环境配置及软失败。

<a id="detail-section-5"></a>

### 1.4 主要限制

发现工具、首次后端调用与执行完成需要不同验收。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

允许固定版本和已配置模型的团队小范围试验。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码，未运行 DSH 或子进程。

- 已检查：作者 README、包清单、源码路径 integrations/dsh-plugin/package.json、integrations/dsh-plugin/cordis.patch.yml、integrations/dsh-plugin/README.md、src/ouroboros/orchestrator/host_dispatch.py、src/ouroboros/providers/dsh_acp_client.py、src/ouroboros/auto/execution_acceptance.py 及固定范围 inventory；组件：integrations/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定子包和直接调用路径。
- 下一步：在独立 Profile 对比发现、访谈和执行终态。

**分析版本**

- **仓库**：[Q00/ouroboros](https://github.com/Q00/ouroboros)
- **版本号**：0.1.0（[固定提交 179cf49](https://github.com/Q00/ouroboros/tree/179cf493c0151d15b1b9a6b80e5fb076836ccc49)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

钉服务版本并标识首次失败阶段，可量化减少排错成本。[Q04](#research-q04)

在独立 Profile 对比发现、访谈和执行终态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 128 | — | — | 954 |

</details>

**活跃度**

[![Issue 未关闭 97](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=97&color=737b86&logo=github)](https://github.com/Q00/ouroboros/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：复核已有 Ouroboros DSH 子组件的稳定边界，以及浮动运行时对升级试用的影响。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装子包为 DSH 用户省掉哪些接线？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有 DSH Profile 的团队可以把规格访谈加入原有会话。该包只提供现成的 MCP 接线，工作流和模型调用由 Python 服务完成。与手写配置相比节省服务端命令、超时和宿主参数设置。已有单一 CLI 流程的团队未必需要双入口。新版清单和 Patch 与上次成功版本逐字节一致。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/package.json:19-27](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/package.json#L19-L27)

安装包没有业务实现。

```text
  "files": [
    "cordis.patch.yml",
    "README.md"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
```

**依据 2 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:43-57](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/cordis.patch.yml#L43-L57)

声明既有 MCP 客户端连接。

<details>
<summary>查看原文（15行）</summary>

```text
- insert:
    - id: mcp-ouroboros
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: ouroboros
        transport: stdio
        command: uvx
        args:
          - --from
          - 'ouroboros-ai[mcp]'
          - --with
          - 'mcp==2.3.0'
          - ouroboros
          - mcp
          - serve
```

</details>

#### 缺口

- 工具列表
  **影响**：取决于现场解析的服务版本
  **进一步探讨**：在可信试验配置下比较工具目录

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动成功和首调成功如何区分？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

stdio 命令固定 MCP 依赖版本，未钉 Ouroboros 主包版本。连接启动错误由宿主容忍，工具可能缺席。源码只声明显式传递预定配置与必要的提供者环境字段。工具列表已出现也可能遇到后端首调失败。已修好原因后重新加载并确认列表和一条普通任务，比等待自行恢复更可靠。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:43-57](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/cordis.patch.yml#L43-L57)

传输依赖钉住，业务包解析仍开放。

<details>
<summary>查看原文（15行）</summary>

```text
- insert:
    - id: mcp-ouroboros
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: ouroboros
        transport: stdio
        command: uvx
        args:
          - --from
          - 'ouroboros-ai[mcp]'
          - --with
          - 'mcp==2.3.0'
          - ouroboros
          - mcp
          - serve
```

</details>

**依据 2 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:80-97](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/cordis.patch.yml#L80-L97)

显式环境列表、长超时和启动软失败。

<details>
<summary>查看原文（18行）</summary>

```text
        env:
          OUROBOROS_LLM_BACKEND: !!js process.env.OUROBOROS_LLM_BACKEND ?? ''
          OUROBOROS_AGENT_RUNTIME: !!js process.env.OUROBOROS_AGENT_RUNTIME || 'host'
          OUROBOROS_DSH_CONFIG_PATH: !!js process.env.OUROBOROS_DSH_CONFIG_PATH ?? ''
          OUROBOROS_DSH_CLI_PATH: !!js process.env.OUROBOROS_DSH_CLI_PATH ?? ''
          ANTHROPIC_API_KEY: !!js process.env.ANTHROPIC_API_KEY ?? ''
          DEEPSEEK_API_KEY: !!js process.env.DEEPSEEK_API_KEY ?? ''
        # ouroboros_auto runs a full interview -> Seed -> execute -> grade
        # pipeline synchronously when called without polling; give it real
        # headroom instead of dsh's 60s mcp-client default.
        toolCallTimeoutMs: 1800000
        # Soft-fail: a machine without `uv`/Ouroboros configured yet should
        # still boot dsh with every other plugin working, not crash outright.
        # Recovery is not guaranteed to be automatic — whether mcp-client
        # retries at all depends on the dsh build (the published rc has no
        # reconnect loop), and where it exists the attempt budget is bounded.
        # After fixing the cause, reload the plugin or restart dsh.
        failOnStartupError: false
```

</details>

**依据 3 · 源码核查**：[integrations/dsh-plugin/README.md:105-116](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/README.md#L105-L116)

作者区分宿主不同版本的恢复。

<details>
<summary>查看原文（12行）</summary>

```text
## Startup failures and recovery

Connection failures are non-fatal (`failOnStartupError: false`): a machine
without `uv` on `PATH` yet still boots dsh normally, just without the Ouroboros
tools, and every other plugin keeps working.

Recovery is not automatic in general. Whether `mcp-client` retries at all
depends on your dsh build — the published `0.0.1-rc.1` has no reconnect loop,
current `main` has one with bounded exponential backoff that gives up after a
capped number of consecutive failures. Either way, after fixing the cause
(installing `uv`, setting a runtime), reload the plugin or restart dsh rather
than waiting for a reconnect.
```

</details>

#### 缺口

- 发布解析和重连未复现
  **影响**：同提交的插件可以装出不同服务
  **进一步探讨**：记录解析版本，分别核工具发现及首调返回

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 宿主执行、DSH 模型后端和上游工作流升级分别改变什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

默认 host 负责执行阶段，要求 MCP 桥及绑定会话，缺失时明确失败。若把访谈和规格生成模型也切到 DSH，ACP 是另一子进程，必须有绝对可信组合路径。两段接线在旧新固定 Git 提交间无差异。本次上游工作流实际新增了执行验收规范化，区分 MCP 渠道观察与产物验收候选。浮动包未必装出此固定提交的代码。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:80-86](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/cordis.patch.yml#L80-L86)

默认 host 并允许选择模型后端。

```text
        env:
          OUROBOROS_LLM_BACKEND: !!js process.env.OUROBOROS_LLM_BACKEND ?? ''
          OUROBOROS_AGENT_RUNTIME: !!js process.env.OUROBOROS_AGENT_RUNTIME || 'host'
          OUROBOROS_DSH_CONFIG_PATH: !!js process.env.OUROBOROS_DSH_CONFIG_PATH ?? ''
          OUROBOROS_DSH_CLI_PATH: !!js process.env.OUROBOROS_DSH_CLI_PATH ?? ''
          ANTHROPIC_API_KEY: !!js process.env.ANTHROPIC_API_KEY ?? ''
          DEEPSEEK_API_KEY: !!js process.env.DEEPSEEK_API_KEY ?? ''
```

**依据 2 · 源码核查**：[src/ouroboros/orchestrator/host_dispatch.py:507-530](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/src/ouroboros/orchestrator/host_dispatch.py#L507-L530)

桥或会话缺失的明确失败。

<details>
<summary>查看原文（24行）</summary>

```text
    ) -> AsyncIterator[AgentMessage]:
        """Publish one dispatch and stream heartbeats until the host submits."""
        bridge = self._bridge
        if bridge is None:
            raise HostDispatchNotBoundError(
                "The 'host' agent runtime dispatches execution to the calling "
                "MCP host and requires a composed HostDispatchBridge. It is "
                "only usable through the Ouroboros MCP server "
                "(ouroboros_start_execute_seed from a host chat session)."
            )

        if not self._session_id:
            # A sessionless dispatch would bind no submit guard and surface in
            # no job poll; fail the attempt instead of parking it invisibly.
            yield AgentMessage(
                type="result",
                content=(
                    "Host dispatch requires a bound session scope "
                    "(bind_dispatch_scope was never called with a session_id); "
                    "this composition path cannot dispatch to a host yet."
                ),
                data={"subtype": "error", "error_code": "host_dispatch_scope_missing"},
            )
            return
```

</details>

**依据 3 · 源码核查**：[src/ouroboros/providers/dsh_acp_client.py:110-122](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/src/ouroboros/providers/dsh_acp_client.py#L110-L122)

ACP 检查配置和绝对路径。

<details>
<summary>查看原文（13行）</summary>

```text
    def _spawn_argv(self) -> list[str]:
        if self._config_path is None:
            raise AcpClientError(
                "dsh requires an explicit trusted Cordis composition path; "
                "set OUROBOROS_DSH_CONFIG_PATH",
                error_type="invalid_config",
            )
        if not Path(self._config_path).is_absolute():
            raise AcpClientError(
                "dsh config_path must be an absolute trusted path; relative paths "
                "could resolve against the untrusted project cwd",
                error_type="invalid_config",
            )
```

</details>

**依据 4 · 源码核查**：[src/ouroboros/auto/execution_acceptance.py:15-55](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/src/ouroboros/auto/execution_acceptance.py#L15-L55)

上游新增对 wrapper 和报告观察条件的区分。

<details>
<summary>查看原文（41行）</summary>

```text
_AUTO_WRAPPER_CRITERIA = frozenset(
    {
        "`ooo auto` is dispatched to the mcp tool `ouroboros_auto`",
        "`ooo auto` is handled by ouroboros auto/mcp, not plain text",
        "final report includes auto session id, seed id, seed path, and test result",
        "final report includes auto session id, seed id, files changed, exact test command, and test result",
        "manual fallback is not used",
        "manual fallback was not used",
        "manual fallback used: no",
        "manual fallback used: false",
        "previous blocker recurrence is reported",
        "previous blocker recurrence: no",
        "previous last_question blocker did not recur",
        "previous seed grade c blocker did not recur",
        "previous interview closure blocker did not recur",
        "recursive auto invocation did not occur",
        "recursive auto invocation occurred: no",
        "report whether recursive auto invocation occurred",
    }
)

_OBSERVATION_REPORT_ONLY_CRITERIA = frozenset(
    {
        "`ooo auto` is dispatched through the installed ouroboros mcp tool, not interpreted as plain text",
        "`ooo auto` is dispatched to the mcp tool `ouroboros_auto`",
        "`ooo auto` is handled by ouroboros auto/mcp, not plain text",
        "whether mcp dispatch succeeded",
        "seed reaches grade a",
        "execution is handed off to the background execution job",
        "the execution job reaches a terminal status without manual cancellation",
        "whether progress accounting stalled at ac 0/n is reported",
        "execution job id",
        "final execution job terminal status",
        "whether manual fallback was used",
        "whether previous blockers recurred",
        "auto session id",
        "seed id and seed path",
        "files changed",
        "exact test command",
        "test result",
    }
```

</details>

#### 缺口

- 独立 ACP 与默认 host 的现场组合
  **影响**：是否能在同一任务分别完成访谈和执行未知
  **进一步探讨**：在独立 Profile 先验证访谈、再验证显式执行

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何控制试用、退出和首调诊断成本？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已有 uv 和可信模型配置时，先以无副作用的需求访谈比较原 CLI 和 DSH。分项记录冷启动、发现工具、首调、本地状态和模型耗时，真实有产物的任务再看终态证据。停止试用时撤回试用 Profile 的连接，保留原 CLI 工作流。固定 Python 服务和友好首调诊断能否降低失败率仍需对照。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/README.md:14-24](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/README.md#L14-L24)

Python 和 uv 是显式依赖。

<details>
<summary>查看原文（11行）</summary>

```text
## Requirements

- [`uv`](https://astral.sh/uv) on `PATH`. Nothing else — `uvx` fetches and
  runs Ouroboros in an isolated environment on first launch, no `pip install`
  step.
- Python >= 3.12 (whatever `uv` resolves).
- Nothing else for execution: this bundle defaults `OUROBOROS_AGENT_RUNTIME`
  to `host`, so dsh's own model does `ooo run`/`ooo auto`'s execution step —
  no CLI to install. Set `OUROBOROS_AGENT_RUNTIME` (see below) to an
  executable runtime (`claude-cli`, `codex`, `opencode`, ...) if you'd rather
  have that CLI do the work instead.
```

</details>

**依据 2 · 源码核查**：[integrations/dsh-plugin/README.md:59-82](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/README.md#L59-L82)

模型后端失败可能晚于工具发现。

<details>
<summary>查看原文（24行）</summary>

```text
### Routing interview/Seed/QA back through DeepSeek Harness

`OUROBOROS_LLM_BACKEND=dsh` is not a one-variable switch, and it does not reuse
the dsh process you're already running. Ouroboros spawns **its own**
`dsh-acp-demo` ACP child, and that child fails closed with `invalid_config`
unless it is given a composition to load. To use it:

1. Build DeepSeek Harness from source (`pnpm install && pnpm run build`,
   Node.js >= 22) and make its `dsh-acp-demo` bin reachable — on `PATH`, or
   named by `OUROBOROS_DSH_CLI_PATH`. A source build is the working path today:
   installing the published `@deepseek-ai/dsh-acp-demo` still fails on a
   peer-dependency conflict inside its own `dsh-tool-bash` chain.
2. Point `OUROBOROS_DSH_CONFIG_PATH` at an **absolute** composition file.
   Relative paths are rejected on purpose (they would resolve against the
   untrusted project cwd). The file must sit where dsh's `node_modules` (or
   workspace) is reachable: plugin package names in a composition resolve
   relative to the composition file's own directory.
3. Provide whatever credential that composition names — `DEEPSEEK_API_KEY` for
   DeepSeek's own models. See the credentials note below: it must be present in
   the dsh host environment, and this bundle forwards it explicitly.

Without steps 1–2 the Ouroboros tools still register and list fine; the first
interview/Seed/QA call is what fails. Everything except the `dsh` backend works
without them.
```

</details>

**依据 3 · 源码核查**：[integrations/dsh-plugin/README.md:105-116](https://github.com/Q00/ouroboros/blob/179cf493c0151d15b1b9a6b80e5fb076836ccc49/integrations/dsh-plugin/README.md#L105-L116)

重新加载属于恢复路径。

<details>
<summary>查看原文（12行）</summary>

```text
## Startup failures and recovery

Connection failures are non-fatal (`failOnStartupError: false`): a machine
without `uv` on `PATH` yet still boots dsh normally, just without the Ouroboros
tools, and every other plugin keeps working.

Recovery is not automatic in general. Whether `mcp-client` retries at all
depends on your dsh build — the published `0.0.1-rc.1` has no reconnect loop,
current `main` has one with bounded exponential backoff that gives up after a
capped number of consecutive failures. Either way, after fixing the cause
(installing `uv`, setting a runtime), reload the plugin or restart dsh rather
than waiting for a reconnect.
```

</details>

#### 缺口

- 首次解析、调用费用与退出留存
  **影响**：源码不提供干净环境实测
  **进一步探讨**：用相同任务对比启动和恢复耗时，并观察删除连接后的残留

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
