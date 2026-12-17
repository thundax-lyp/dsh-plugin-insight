# Ouroboros for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[962a8cc](https://github.com/Q00/ouroboros/tree/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 6,450](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C450&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Q00/ouroboros)
<!-- END META -->

> **功能**：通过 DSH 配置补丁接入 Ouroboros，让团队在会话中发起需求访谈与规格验收。

> **亮点**：将启动参数和超时设置收进 DSH 补丁，减少重复配置。[Q01](#research-q01)

> **主要限制**：工具发现不能确认访谈后端可用，工作流版本未锁定也影响验收错误的解释。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 需要把模糊目标写成可验收规格时，插件替团队做了哪些准备？](#detail-section-11)
  - [Q02 · 为什么工具可见，第一轮访谈仍可能失败？](#detail-section-12)
  - [Q03 · 某条标准没通过，与整次评估失败怎么区分？](#detail-section-13)
  - [Q04 · 和手工接入同一个 MCP 服务相比，收益在哪里？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发团队希望把目标整理为明确的验收条目，再逐条核查结果。

手工配置同一服务也能运行访谈，需要自己维护启动参数。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| MCP 客户端配置 | 挂载外部工作流 | 工具由外部服务提供 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 MCP 客户端 | 必需 | 加载补丁 | 无工具 |
| uvx 与工作流包 | 必需 | 启动进程 | 检查环境后重载 |
| ACP 程序及可信配置 | 选择 DSH 后端时 | 处理访谈 | 首次调用可能失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 加载 | 管理员检查版本 | 核对服务发现 |
| 访谈 | 团队提供目标 | 验证追问关联性 |
| 验收 | 按标准回查证据 | 区分工具错误与未通过 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 接入 | 下载及空间未知 | 核对环境 | 首次耗时未知 |
| 访谈 | 模型费用未知 | 澄清目标 | 轮次不定 |
| 恢复 | 重试费用未知 | 核对版本与错误原因 | 排查耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 配置 | 提供启动参数 | 服务能否启动 |
| 验收 | 同仓有逐条清单 | 实际版本表现 |

> **思考**：工具发现不能确认访谈后端可用，工作流版本未锁定也影响验收错误的解释。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将启动参数和超时设置收进 DSH 补丁，减少重复配置。[Q01](#research-q01)

宿主可在服务启动失败时继续工作，评估工具错误应与单项未达标分开处理。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

工具发现不能确认访谈后端可用，工作流版本未锁定也影响验收错误的解释。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先核对版本与子进程授权，再以小目标检查追问及清单，无法控制时保留手工配置。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实补丁和同仓评估分支，实际分发版本及模型输出未测。

- 已检查：作者 README、包清单、源码路径 integrations/dsh-plugin/cordis.patch.yml、integrations/dsh-plugin/README.md、src/ouroboros/mcp/tools/evaluation_handlers.py 及固定范围 inventory；组件：integrations/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：限 DSH 补丁和同仓多条件评估代码，未执行自动开发任务。
- 下一步：检查工具可见性、追问内容和每项标准的证据。

**分析版本**

- **仓库**：[Q00/ouroboros](https://github.com/Q00/ouroboros)
- **版本号**：0.1.0（[固定提交 962a8cc](https://github.com/Q00/ouroboros/tree/962a8cc9c9609209d8835726d32cb0c23ee53a6f)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按工具发现、访谈追问和清单产出分阶段记录结果，比较首次排障耗时。[Q04](#research-q04)

检查工具可见性、追问内容和每项标准的证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 152 | — | — | 1064 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-17），可前往 [GitHub Issues](https://github.com/Q00/ouroboros/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 看到 Ouroboros 工具后，如何验证访谈和多条件验收分别可用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 需要把模糊目标写成可验收规格时，插件替团队做了哪些准备？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

补丁为 DSH 配置一个标准输入输出方式通信的 MCP 客户端，通过 uvx 启动 Ouroboros。协议依赖指定了版本，工作流包却没有锁定。单次工具调用超时为三十分钟，启动错误允许宿主继续工作。应先查工具列表，缺失时检查环境并重新加载，不能凭宿主正常打开就开始访谈。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:43-57](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/cordis.patch.yml#L43-L57)

客户端及版本选择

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

**依据 2 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:87-97](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/cordis.patch.yml#L87-L97)

超时和启动处理

<details>
<summary>查看原文（11行）</summary>

```text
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

**依据 3 · 作者声明**：[integrations/dsh-plugin/README.md:16-22](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/README.md#L16-L22)

作者列出 uv 环境

```text
- [`uv`](https://astral.sh/uv) on `PATH`. Nothing else — `uvx` fetches and
  runs Ouroboros in an isolated environment on first launch, no `pip install`
  step.
- Python >= 3.12 (whatever `uv` resolves).
- Nothing else for execution: this bundle defaults `OUROBOROS_AGENT_RUNTIME`
  to `host`, so dsh's own model does `ooo run`/`ooo auto`'s execution step —
  no CLI to install. Set `OUROBOROS_AGENT_RUNTIME` (see below) to an
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么工具可见，第一轮访谈仍可能失败？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

补丁将执行运行时默认设为 host，访谈模型另选。选择 DSH 作为模型后端时，作者要求单独的 ACP 程序和可信的绝对配置路径。补丁还显式向子进程传递两类模型凭据的环境配置，部署者须先确认该进程获准接收。验收应看是否返回与目标相关的追问，不能只检查工具注册。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:80-86](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/cordis.patch.yml#L80-L86)

独立选择和环境传递

```text
        env:
          OUROBOROS_LLM_BACKEND: !!js process.env.OUROBOROS_LLM_BACKEND ?? ''
          OUROBOROS_AGENT_RUNTIME: !!js process.env.OUROBOROS_AGENT_RUNTIME || 'host'
          OUROBOROS_DSH_CONFIG_PATH: !!js process.env.OUROBOROS_DSH_CONFIG_PATH ?? ''
          OUROBOROS_DSH_CLI_PATH: !!js process.env.OUROBOROS_DSH_CLI_PATH ?? ''
          ANTHROPIC_API_KEY: !!js process.env.ANTHROPIC_API_KEY ?? ''
          DEEPSEEK_API_KEY: !!js process.env.DEEPSEEK_API_KEY ?? ''
```

**依据 2 · 作者声明**：[integrations/dsh-plugin/README.md:61-82](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/README.md#L61-L82)

作者说明 ACP 前提及失败阶段

<details>
<summary>查看原文（22行）</summary>

```text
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

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 某条标准没通过，与整次评估失败怎么区分？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

同仓多条件评估收集各条结果。遇到异常或错误结果就返回带原因信息的工具错误，避免按不完整清单计算通过率。正常清单则逐条记录标准、是否通过、证据和失败原因。前者先恢复评估环境，后者检查未达标的工作。实际 uvx 解析出的版本需单独确认，不能直接承诺包含这次上游修订。

#### 证据与依据

**依据 1 · 源码核查**：[src/ouroboros/mcp/tools/evaluation_handlers.py:1137-1184](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/src/ouroboros/mcp/tools/evaluation_handlers.py#L1137-L1184)

异常和错误附带原因

<details>
<summary>查看原文（48行）</summary>

```text
            *(_run_one(index, ac) for index, ac in enumerate(acceptance_criteria) if index),
            return_exceptions=True,
        )
        gathered = (first_result, *remaining_gathered)

        # Any exception or err-Result aborts the whole checklist —
        # otherwise we'd aggregate over a half-evaluated set.
        for entry in gathered:
            if isinstance(entry, BaseException):
                log.exception(
                    "mcp.tool.evaluate.multi_ac_exception",
                    session_id=session_id,
                )
                if emit_terminal_telemetry:
                    record_direct_evaluation_outcome(
                        final_approved=None,
                        failed=True,
                        failure_reason_code=_direct_evaluation_failure_reason(entry),
                    )
                return Result.err(
                    MCPToolError(
                        f"Evaluation failed during multi-AC run: {entry}",
                        tool_name="ouroboros_evaluate",
                        failure_meta=_failure_reason_details(entry),
                    )
                )
            if entry.is_err:  # type: ignore[union-attr]
                err = entry.error  # type: ignore[union-attr]
                rendered = err.format_details() if hasattr(err, "format_details") else str(err)
                log.warning(
                    "mcp.tool.evaluate.multi_ac_pipeline_failed",
                    session_id=session_id,
                    error=rendered,
                )
                if emit_terminal_telemetry:
                    record_direct_evaluation_outcome(
                        final_approved=None,
                        failed=True,
                        failure_reason_code=_direct_evaluation_failure_reason(err),
                    )
                return Result.err(
                    MCPToolError(
                        f"Evaluation failed: {rendered}",
                        tool_name="ouroboros_evaluate",
                        failure_meta=_failure_reason_details(err),
                    )
                )

```

</details>

**依据 2 · 源码核查**：[src/ouroboros/mcp/tools/evaluation_handlers.py:1232-1245](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/src/ouroboros/mcp/tools/evaluation_handlers.py#L1232-L1245)

逐条清单字段

<details>
<summary>查看原文（14行）</summary>

```text
            "ac_count": checklist.total,
            "passed_count": checklist.passed_count,
            "pass_rate": checklist.pass_rate,
            "checklist": [
                {
                    "ac_text": item.ac_text,
                    "passed": item.passed,
                    "reasoning": item.reasoning,
                    "evidence": list(item.evidence),
                    "questions_used": list(item.questions_used),
                    "failure_reason": item.failure_reason,
                }
                for item in checklist.items
            ],
```

</details>

**依据 3 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:49-54](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/cordis.patch.yml#L49-L54)

工作流版本未固定

```text
        command: uvx
        args:
          - --from
          - 'ouroboros-ai[mcp]'
          - --with
          - 'mcp==2.3.0'
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 和手工接入同一个 MCP 服务相比，收益在哪里？

**研究主题**：效果与总成本、采用判断、贡献与相对优势、新假设与验证

#### 完整回答

已有 DSH 团队可复用补丁，少维护一份启动参数。下载、模型调用、访谈复核与失败恢复仍由团队承担。用同一小目标分开记录工具发现、追问和清单结果，对照只查工具列表的排障时间。若无改善或版本不可控，继续用已固定的手工配置。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:41-56](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/cordis.patch.yml#L41-L56)

配置可覆盖

<details>
<summary>查看原文（16行）</summary>

```text
# "Package and install a plugin" tutorial) — e.g. to pin a specific Ouroboros
# version, add local MCP servers back, or tighten toolCallTimeoutMs.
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
```

</details>

**依据 2 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:90-97](https://github.com/Q00/ouroboros/blob/962a8cc9c9609209d8835726d32cb0c23ee53a6f/integrations/dsh-plugin/cordis.patch.yml#L90-L97)

启动失败需处理

```text
        toolCallTimeoutMs: 1800000
        # Soft-fail: a machine without `uv`/Ouroboros configured yet should
        # still boot dsh with every other plugin working, not crash outright.
        # Recovery is not guaranteed to be automatic — whether mcp-client
        # retries at all depends on the dsh build (the published rc has no
        # reconnect loop), and where it exists the attempt budget is bounded.
        # After fixing the cause, reload the plugin or restart dsh.
        failOnStartupError: false
```

#### 缺口

- 未验证实际分发和模型消耗
  **影响**：不能承诺端到端可用
  **进一步探讨**：比对部署版本和各阶段输出

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
