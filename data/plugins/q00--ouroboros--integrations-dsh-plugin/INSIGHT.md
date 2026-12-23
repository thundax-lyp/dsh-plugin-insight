# DSH Ouroboros

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8bc53cc](https://github.com/Q00/ouroboros/tree/8bc53cc6bb75f17e545a09f41b979038586c7874/integrations/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 6,452](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C452&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Q00/ouroboros)
<!-- END META -->

> **功能**：将 Ouroboros 的需求访谈、规格生成和评估工具接入 DSH。

> **亮点**：[Q01](#research-q01) 服务启动参数与超时策略随补丁分发，团队少维护一份手写配置。

> **主要限制**：[Q02](#research-q02) 列出工具时还没证明模型能追问。DSH 后端还需要独立程序和可信的绝对配置路径。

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
  - [Q01 · 补丁替代了哪些手工启动参数？](#detail-section-11)
  - [Q02 · 为何访谈失败仍能看到工具？](#detail-section-12)
  - [Q03 · 怎样验收一次可用的访谈？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发团队希望通过追问明确模糊需求的验收条件。

直接整理人工验收表或手配相同 MCP 服务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|访谈接入|调用外部工作流|需要可用模型|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|宿主 MCP 客户端及 uvx|是|启动服务|宿主可能继续但工具缺失|
|模型授权|访谈必需|生成追问|后端调用失败|
|独立 ACP 与配置|DSH 后端需要|加载模型环境|路径不符即拒绝|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|团队核对版本和子进程授权|缺授权不启动|
|加载|检查工具列表|缺失先排查环境|
|执行|提出含歧义的小目标|核查追问内容|
|验收|逐条检查规格|无法验证则改手写|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|依赖下载未知|核对解析版本|耗时未测|
|持续使用|模型费用未知|回应追问|轮数不定|
|失败恢复|重复请求可能计费|定位后端错误|重试次数未知|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|启动|统一参数|外部程序可用性|
|访谈|有开场处理逻辑|可检验条目比例|

> **思考**：[Q02](#research-q02) 列出工具时还没证明模型能追问。DSH 后端还需要独立程序和可信的绝对配置路径。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 服务启动参数与超时策略随补丁分发，团队少维护一份手写配置。

启动失败与宿主运行解耦，容易让用户忽略服务不可用。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 列出工具时还没证明模型能追问。DSH 后端还需要独立程序和可信的绝对配置路径。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先拿一条可人工判定的需求做对照，不允许转交模型凭据时保留人工访谈。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实启动配置，下载版本与访谈质量待查。

- 已检查：作者 README、包清单、源码路径 integrations/dsh-plugin/package.json、integrations/dsh-plugin/cordis.patch.yml、src/ouroboros/cli/commands/mcp.py、integrations/dsh-plugin/README.md、src/ouroboros/providers/dsh_acp_client.py、src/ouroboros/mcp/tools/interview_opening.py、src/ouroboros/mcp/tools/evaluation_handlers.py 及固定范围 inventory；组件：integrations/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：同仓 Python 实现仅作参照，不代表实际解析的发布包。
- 下一步：比较同一需求下两组清单及模型账单，按合格条目统计时间。

**分析版本**

- **仓库**：[Q00/ouroboros](https://github.com/Q00/ouroboros)
- **版本号**：0.1.0（[固定提交 8bc53cc](https://github.com/Q00/ouroboros/tree/8bc53cc6bb75f17e545a09f41b979038586c7874)）
- **版本日期**：2026-12-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可把工具发现、有效追问和可检验清单分开记录，比较排障耗时和重复调用。

比较同一需求下两组清单及模型账单，按合格条目统计时间。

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

[![Issue 未关闭 104](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=104&color=737b86&logo=github)](https://github.com/Q00/ouroboros/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/Q00/ouroboros/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Q00/ouroboros/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 中看到 Ouroboros 工具后能否把模糊目标转成可核查的验收清单？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 补丁替代了哪些手工启动参数？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常把目标写成验收规格的团队，可把手填服务名、标准流命令和等待时限换成一条补丁。宿主 MCP 客户端调用 uvx 启动 Ouroboros，给工具留出半小时，启动失败允许宿主继续工作。访谈和评估属于主程序，已有等价手配时增量有限。补丁限定 MCP 依赖版本，未限定 ouroboros-ai，不能把同仓实现等同于下载版本。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/package.json:25-29](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/integrations/dsh-plugin/package.json#L25-L29)

补丁模式。

```text
  "dsh": {
    "bundle": {
      "mode": "patch",
      "patch": "./cordis.patch.yml"
    }
```

**依据 2 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:44-57](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/integrations/dsh-plugin/cordis.patch.yml#L44-L57)

启动参数及版本。

<details>
<summary>查看原文（14行）</summary>

```text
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

**依据 3 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:90-97](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/integrations/dsh-plugin/cordis.patch.yml#L90-L97)

超时与失败策略。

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

**依据 4 · 源码核查**：[src/ouroboros/cli/commands/mcp.py:1378-1382](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/src/ouroboros/cli/commands/mcp.py#L1378-L1382)

同仓默认传输。

```text
            "--transport",
            "-t",
            help="Transport type: stdio, sse, or streamable-http.",
        ),
    ] = "stdio",
```

**依据 5 · 源码核查**：[src/ouroboros/cli/commands/mcp.py:1083-1092](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/src/ouroboros/cli/commands/mcp.py#L1083-L1092)

启动服务。

<details>
<summary>查看原文（10行）</summary>

```text
        serve_task = asyncio.create_task(
            server.serve(
                transport=transport,
                host=host,
                port=port,
                allowed_hosts=allowed_hosts,
                allowed_origins=allowed_origins,
            ),
            name="ouroboros-mcp-serve",
        )
```

</details>

#### 缺口

- 实际解析的引擎版本未固定。
  **影响**：不同部署的工具行为可能不同。
  **进一步探讨**：记录安装解析结果与主程序版本。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为何访谈失败仍能看到工具？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

工具发现走 MCP，生成追问还需要可调用的模型。补丁配置运行时和后端环境，显式向子进程传递两类模型凭据，需核对使用权限。选择 DSH 后端时，同仓 ACP 客户端要求绝对配置路径，缺失即拒绝，无法凭已有宿主会话补齐。开场生成遇错直接返回，未给出开场方案才回到逐题提问。其他后端不宜套用这一配置限制。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:80-86](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/integrations/dsh-plugin/cordis.patch.yml#L80-L86)

传递参数。

```text
        env:
          OUROBOROS_LLM_BACKEND: !!js process.env.OUROBOROS_LLM_BACKEND ?? ''
          OUROBOROS_AGENT_RUNTIME: !!js process.env.OUROBOROS_AGENT_RUNTIME || 'host'
          OUROBOROS_DSH_CONFIG_PATH: !!js process.env.OUROBOROS_DSH_CONFIG_PATH ?? ''
          OUROBOROS_DSH_CLI_PATH: !!js process.env.OUROBOROS_DSH_CLI_PATH ?? ''
          ANTHROPIC_API_KEY: !!js process.env.ANTHROPIC_API_KEY ?? ''
          DEEPSEEK_API_KEY: !!js process.env.DEEPSEEK_API_KEY ?? ''
```

**依据 2 · 作者声明**：[integrations/dsh-plugin/README.md:61-64](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/integrations/dsh-plugin/README.md#L61-L64)

作者说明独立子进程。

```text
`OUROBOROS_LLM_BACKEND=dsh` is not a one-variable switch, and it does not reuse
the dsh process you're already running. Ouroboros spawns **its own**
`dsh-acp-demo` ACP child, and that child fails closed with `invalid_config`
unless it is given a composition to load. To use it:
```

**依据 3 · 源码核查**：[src/ouroboros/providers/dsh_acp_client.py:110-123](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/src/ouroboros/providers/dsh_acp_client.py#L110-L123)

配置检查。

<details>
<summary>查看原文（14行）</summary>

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
        return [self._cli_path, "--config", self._config_path]
```

</details>

**依据 4 · 源码核查**：[src/ouroboros/mcp/tools/interview_opening.py:169-175](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/src/ouroboros/mcp/tools/interview_opening.py#L169-L175)

开场分支。

```text
    result = await generate_opening(engine, state, calibration)
    if result.is_err:
        return Result.err(result.error)
    if result.value is None:
        return await _ask_next_question(engine, state, calibration)
    state.proposed_opening = result.value
    return Result.ok(OPENING_QUESTION)
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验收一次可用的访谈？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

以可核对的验收条目作为交付单位，先记录工具发现，再检查追问是否暴露约束，最后人工对照清单是否可执行。评估代码区分配置、鉴权、超时和模型错误，技术失败不能当需求不合格。可比较逐阶段记录与直接重试的诊断时间、重复调用成本和条目遗漏率；若多记步骤仍未缩短定位时间，退回手工清单。短小明确的目标不值得承担额外访谈负担。

#### 证据与依据

**依据 1 · 源码核查**：[src/ouroboros/mcp/tools/evaluation_handlers.py:102-114](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/src/ouroboros/mcp/tools/evaluation_handlers.py#L102-L114)

受信异常分类仅反映故障来源。

<details>
<summary>查看原文（13行）</summary>

```text
def _direct_evaluation_failure_reason(error: object) -> str | None:
    """Map only trusted exception types to the telemetry reason vocabulary."""
    if isinstance(error, (ConfigError,)):
        return "config"
    if isinstance(error, (ValidationError, PydanticValidationError)):
        return "validation"
    if isinstance(error, (MCPAuthError,)):
        return "auth"
    if isinstance(error, (MCPTimeoutError, TimeoutError)):
        return "timeout"
    if isinstance(error, ProviderError):
        return "model"
    return None
```

</details>

**依据 2 · 作者声明**：[integrations/dsh-plugin/README.md:3-7](https://github.com/Q00/ouroboros/blob/8bc53cc6bb75f17e545a09f41b979038586c7874/integrations/dsh-plugin/README.md#L3-L7)

作者描述的目标流程。

```text
Mount [Ouroboros](https://github.com/Q00/ouroboros) — a spec-first AI dev
workflow engine (Socratic interview → Seed spec → execute → evaluate → evolve)
— into [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) as
native tools. Once installed, type `ooo interview <goal>` or `ooo auto <goal>`
directly in the dsh chat — the model finds and calls the matching
```

#### 缺口

- 无同一需求的人工与自动清单对照。
  **影响**：无法估算净收益。
  **进一步探讨**：由独立评审盲查两份清单的可检验性。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
