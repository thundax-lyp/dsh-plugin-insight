# Ouroboros for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0a73acf](https://github.com/Q00/ouroboros/tree/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 6,416](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C416&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Q00/ouroboros)
<!-- END META -->

> **功能**：在 DeepSeek Harness 聊天中接入 Ouroboros 的规格访谈、任务执行和评审工具。

> **亮点**：它把反复维护的宿主接线收进一个可替换的配置层，已有 DSH 会话可以直接发起规格访谈。访谈逻辑仍来自 Ouroboros，协议适配来自宿主的 MCP 客户端。增量集中在工作流入口和可维护的连接配置。[Q01](#research-q01)

> **主要限制**：工具可见只能证明发现阶段有结果。若访谈模型选择 ACP 后端，需要独立可信配置和可用二进制。补丁会显式将两种已设置的模型凭据交给另外的 Python 进程，且运行分发未固定。若启用宿主执行，还要看到派工成功回写并独立验收结果。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 已有 Profile 的团队怎样从对话发起规格访谈，补丁相对 CLI 新增了什么？](#detail-section-11)
  - [Q02 · 工具可见以后，何种输入可以让访谈模型走 DSH，未满足条件时如何退出？](#detail-section-12)
  - [Q03 · 若执行也由当前宿主负责，任务什么时候算交付，停滞怎样辨识？](#detail-section-13)
  - [Q04 · 现阶段谁值得限量试访谈，哪类成本或退出难度会让直接用 CLI 更合适？](#detail-section-14)
  - [Q05 · 用三种彼此独立的回执验收访谈工作流能否更快定位故障？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH Profile 的开发团队在讨论模糊需求后要交付足够具体的规格。合格结果是执行者可以逐项核对的需求边界和验收条件。

直接使用 Ouroboros CLI，可以拿到相同引擎的规格，代价是额外切换会话。手工在 Profile 增加同一 MCP 服务可以取得类似接线，代价是按环境维持启动参数。原生聊天提示可以澄清要求，规格与可执行状态需要团队自己记录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| DSH 工具接线 | 在当前 Profile 暴露 Ouroboros MCP 服务 | 服务由 Python 进程运行，实际版本独立 |
| 规格访谈 | 把模糊任务整理成可复核的需求约束 | 需要单独配置可调用的模型后端 |
| 宿主执行交接 | 等待客户端执行或子助手返回结果 | 宿主须支持派工协议，看到心跳不等于交付完成 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH MCP 客户端 | 必需 | 载入配置并建立 stdio 连接 | 无法发现访谈工具 |
| uvx 与 Python | 必需 | 按补丁解析可调用的 Ouroboros 服务 | 其他组件可启动，但本项工具可能缺席 |
| 模型后端及凭据 | 访谈、规格或评审必需 | 生成对话和可复核规格 | 工具可见但首次实际调用失败 |
| ACP 进程与可信绝对配置 | 选 DSH 访谈后端才需 | 运行独立的 DSH 模型调用 | 配置不完整时报告 invalid_config |
| 兼容的宿主派工桥接 | host 执行路径必需 | 消费任务和提交运行结果 | 任务未完成或超期 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 挂载 | 维护者在独立 Profile 加入补丁 | 可看到计划中的服务配置 |
| 发现 | DSH 启动并列出工具 | 工具可见，仅完成第一阶段 |
| 规格 | 操作者对短合成需求发起访谈 | 可逐条核对范围、约束和验收条件 |
| 退出 | 保存文本并移除试用配置后重载 | 试用工具退出，直接 CLI 路径仍可用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | Python 下载环境、访谈模型调用 | 准备 Profile、确认实际服务和模型版本 | 金额和耗时未测 |
| 持续使用 | 模型调用和常驻服务进程 | 维护连接和后端权限，更新后复测 | 调用量取决于访谈与执行配置 |
| 失败恢复 | 失败重试可能重复模型调用 | 查启动、首次业务调用或执行回执并重载 | 宿主重连行为随版本变化 |
| 退出 | 旧执行如已启动可能持续消耗资源 | 撤补丁、重载，检查已委派任务和文件变化 | 配置退出不能撤销外部执行副作用 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 从会话进入规格访谈 | 补丁定义了真实工具接入 | 工具选择稳定性和每份规格节省时间 |
| 定位错误 | 软失败与 ACP 配置错误属于不同边界 | 值班人员能否更快定位 |
| 交付执行结果 | 服务实现接收宿主提交、到期及取消终态 | 目标 DSH 是否按该协议发回实际产物 |

> **思考**：工具可见只能证明发现阶段有结果。若访谈模型选择 ACP 后端，需要独立可信配置和可用二进制。补丁会显式将两种已设置的模型凭据交给另外的 Python 进程，且运行分发未固定。若启用宿主执行，还要看到派工成功回写并独立验收结果。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：它把反复维护的宿主接线收进一个可替换的配置层，已有 DSH 会话可以直接发起规格访谈。访谈逻辑仍来自 Ouroboros，协议适配来自宿主的 MCP 客户端。增量集中在工作流入口和可维护的连接配置。[Q01](#research-q01)

软失败启动避免把单一子服务接入故障变成整个 Profile 的启动要求。源码中有清楚的回执、取消和结束状态，但宿主派工能力由实际 DSH 版本和组件配置共同决定。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具可见只能证明发现阶段有结果。若访谈模型选择 ACP 后端，需要独立可信配置和可用二进制。补丁会显式将两种已设置的模型凭据交给另外的 Python 进程，且运行分发未固定。若启用宿主执行，还要看到派工成功回写并独立验收结果。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

固定 Python 分发版本，在可单独重载且能在宿主限制执行工具的 Profile 中，只注入选定后端的短期、最小权限凭据。用合成需求调用明确的访谈工具，检查调用记录没有进入执行。不能满足隔离条件时继续用已有可控 CLI 或人工记录。将工具发现、可审阅规格和实际执行视作不同结果。若无法拿到可核对的规格，保留文字后退出试用，把执行留待独立验证。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认补丁挂载和所选根源码中的 ACP 及执行回执边界。独立回执能否降低排障成本仍待验证。实际发布组合、宿主兼容和用户收益均未实测。

- 已检查：作者 README、包清单、源码路径 integrations/dsh-plugin/README.md、integrations/dsh-plugin/cordis.patch.yml、integrations/dsh-plugin/package.json、src/ouroboros/orchestrator/host_dispatch.py、src/ouroboros/providers/dsh_acp_client.py、src/ouroboros/providers/dsh_llm_adapter.py 及固定范围 inventory；组件：integrations/dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Git 版本核查 DSH 子包及实际影响采用的底层桥接与 ACP 代码。子包 inventory 的范围不含根 Python 服务，实际运行依赖版本、宿主兼容和现场效果仍待查。
- 下一步：在独立 Profile 用无业务数据的短规格，分别记录服务版本、发现列表、首个可审阅结果与移除后的状态。若再测执行，仅用临时样例并验收结果、超时及取消。

**分析版本**

- **仓库**：[Q00/ouroboros](https://github.com/Q00/ouroboros)
- **版本号**：0.1.0（[固定提交 0a73acf](https://github.com/Q00/ouroboros/tree/0a73acfb96435c7736d51ccd1001787252fc242d)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可以分别为工具发现、访谈产出和执行收尾记录回执，并给每种失败附独立退路。与仅检查工具列表相比，这可能降低首次接入的故障误判，仍需受控对照。[Q05](#research-q05)

在独立 Profile 用无业务数据的短规格，分别记录服务版本、发现列表、首个可审阅结果与移除后的状态。若再测执行，仅用临时样例并验收结果、超时及取消。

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

[![Issue 未关闭 97](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=97&color=737b86&logo=github)](https://github.com/Q00/ouroboros/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 64](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=64&color=737b86&logo=github)](https://github.com/Q00/ouroboros/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=33&color=737b86&logo=github)](https://github.com/Q00/ouroboros/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Ouroboros 的 DSH 补丁能否让已有 DSH Profile 完成可回收的规格访谈与任务交接？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有 Profile 的团队怎样从对话发起规格访谈，补丁相对 CLI 新增了什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已在 DSH 中讨论需求、反复要把已澄清的约束交给执行者的开发者，可以在当前 Profile 内发起 Ouroboros 访谈。合格结果是一份人能逐条核对的范围和约束，不能用工具名称出现或返回响应作为替代。

清单将补丁作为发布文件，显式声明用 patch 模式安装。补丁的实际增量是插入宿主内置 MCP 客户端，子进程通过标准输入输出连接到独立的规格服务。模型通过工具描述理解请求，规格生成仍是底层 Ouroboros 的能力。直接 CLI 也能做访谈，已有手工 MCP 配置的用户可以实现同样接线。预置组合降低的是每个 Profile 首次编写和重复维护连接行的成本。

补丁锁定了 MCP 协议库的请求版本，底层 Ouroboros 包本身仍是无版本范围的请求。Git 固定提交足以复查连接定义，运行时实际解析到的包版本、工具数量及能力仍应单独确认。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/package.json:19-29](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/package.json#L19-L29)

发布内容与补丁属性是宿主集成边界。

<details>
<summary>查看原文（11行）</summary>

```text
  "files": [
    "cordis.patch.yml",
    "README.md",
    "LICENSE",
    "SECURITY.md"
  ],
  "dsh": {
    "bundle": {
      "mode": "patch",
      "patch": "./cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:43-57](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/cordis.patch.yml#L43-L57)

补丁插入实际 MCP 客户端、传输配置和子进程命令；两项依赖的版本限定不同。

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

**依据 3 · 作者声明**：[integrations/dsh-plugin/README.md:118-124](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/README.md#L118-L124)

作者给出聊天发起访谈及运行的提示，工具数量属于该文档主张。

```text
## What you get

36 tools under the `ouroboros` namespace — `mcp__ouroboros__ouroboros_interview`,
`mcp__ouroboros__ouroboros_auto`, `mcp__ouroboros__ouroboros_evaluate`,
`mcp__ouroboros__ouroboros_ralph`, and more. Each carries its own description,
so a plain `ooo interview: <vague idea>` or `ooo auto: <goal>` in chat is
enough — no extra prompting required.
```

#### 缺口

- 未核实此补丁实际解析的 Python 分发版本和工具列表
  **影响**：不能保证预期工具在各次加载时一致
  **进一步探讨**：在受控 Profile 记录每次接入的发布版本和工具列表并比较

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具可见以后，何种输入可以让访谈模型走 DSH，未满足条件时如何退出？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

工具注册与模型后端调用是两阶段。外层 MCP 服务可以建立连接并向宿主列工具。若选择 DSH 作为访谈、规格生成或评审的语言模型后端，Ouroboros 的适配器仍会为调用构造一个 ACP 子客户端，显式传入 CLI、独立会话的工作目录、可信配置路径和超时。缺少配置或使用相对路径时，ACP 客户端在生成启动参数处报 invalid_config。另一个可导致相同任务失败的边界是被选用的宿主构建无法提供所需可执行入口。

补丁对首轮子服务启动使用软失败。首轮没有客户端工具时先查可执行程序；工具已出现但第一道访谈没有输出时核对实际后端和 ACP 配置。成功启动的 DSH Profile 不能为另一个子进程的成功背书。作者文档建议修复原因后重载或重启，是否自行重连随宿主版本而异，当前证据不支持让使用者仅等待重连。底层包按需解析也使同一 Git 配置的运行对象可能随时间变化。补丁 80–86 行把两个模型服务的凭据变量显式交给独立 Python 进程。选择一个后端并不会从配置层省略另一项，实际是否有值取决于 Profile 启动时的环境。补丁注释对宿主环境清理的描述属于作者主张，未独立审计相应宿主构建。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/dsh-plugin/README.md:59-82](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/README.md#L59-L82)

作者列出独立 ACP 进程、启动前提及首次业务调用失败边界。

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

**依据 2 · 源码核查**：[src/ouroboros/providers/dsh_llm_adapter.py:146-152](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/src/ouroboros/providers/dsh_llm_adapter.py#L146-L152)

实际在调用路径构造 ACP 客户端，超时与配置显式传入。

```text
        client = DshAcpClient(
            cli_path=self._cli_path,
            cwd=self._cwd,
            config_path=self._config_path,
            startup_timeout=self._startup_timeout,
            turn_timeout=self._timeout,
        )
```

**依据 3 · 源码核查**：[src/ouroboros/providers/dsh_acp_client.py:111-123](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/src/ouroboros/providers/dsh_acp_client.py#L111-L123)

缺失及不绝对配置路径均在组装命令前返回配置错误。

<details>
<summary>查看原文（13行）</summary>

```text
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

**依据 4 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:80-97](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/cordis.patch.yml#L80-L97)

实际 env 同时声明两个凭据变量，独立于所选后端；同时配置调用期限和启动软失败。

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

**依据 5 · 作者声明**：[integrations/dsh-plugin/cordis.patch.yml:58-72](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/cordis.patch.yml#L58-L72)

默认变量清理及合并顺序仅见补丁作者注释。

<details>
<summary>查看原文（15行）</summary>

```text
        # The child does NOT inherit the harness environment wholesale:
        # @deepseek-ai/dsh-subprocess hands mcp-client a scrubbed parent env
        # with every credential-shaped name (/KEY|PASSWORD|SECRET|TOKEN/i) and
        # every DSH_* name removed, precisely so harness credentials never leak
        # into a spawned process implicitly. This explicit layer merges *after*
        # that scrub, so any credential Ouroboros genuinely needs has to be
        # named here. It is deliberately a short allowlist covering the two
        # documented backends — not a wildcard passthrough. To forward another
        # (OPENAI_API_KEY, OPENROUTER_API_KEY, GOOGLE_API_KEY, ...), override
        # this row in your own profile's cordis.patch.yml with that one extra
        # name — restating the whole `config`, since a later layer replaces a
        # row's config rather than deep-merging it. Non-credential names
        # (PATH, HOME, the OUROBOROS_* selectors) survive the scrub on their
        # own; the OUROBOROS_* rows below are here to keep the contract
        # visible in one place.
```

</details>

#### 缺口

- 宿主版本的实际重连行为未核实
  **影响**：值班人员不能期待统一的自动恢复
  **进一步探讨**：记录该宿主构建，在受控 Profile 分别验证缺可执行程序、修复后自动或手工重载

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 若执行也由当前宿主负责，任务什么时候算交付，停滞怎样辨识？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

补丁默认请求 host 执行运行时。服务端运行时只有在桥接存在时才能派工，先尝试把带会话和执行身份的请求登记到桥接队列；登记失败会发出错误终态。登记成功会先出心跳，之后等待宿主结果。取消、过期、宿主明确报告失败分别走错误分支；被服务判定为成功的回执才产生结果。收尾释放队列记录与槽位。

因此在调用者界面里，已接请求、看到心跳和可验收的任务产物是三个阶段。服务的成功由宿主提交决定，用户仍须复核产物是否符合 Seed 里的条件。这里证明的是根服务具备宿主提交协议，不足以证明任意 DSH 版本会主动处理派工、运行正确权限的子助手并提交符合规范的结果。指定外部 CLI 又是不同执行器及权限责任，不能沿用宿主路径的判断。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:80-84](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/cordis.patch.yml#L80-L84)

补丁当前默认请求 host 执行，同时独立保留 LLM 后端选择。

```text
        env:
          OUROBOROS_LLM_BACKEND: !!js process.env.OUROBOROS_LLM_BACKEND ?? ''
          OUROBOROS_AGENT_RUNTIME: !!js process.env.OUROBOROS_AGENT_RUNTIME || 'host'
          OUROBOROS_DSH_CONFIG_PATH: !!js process.env.OUROBOROS_DSH_CONFIG_PATH ?? ''
          OUROBOROS_DSH_CLI_PATH: !!js process.env.OUROBOROS_DSH_CLI_PATH ?? ''
```

**依据 2 · 源码核查**：[src/ouroboros/orchestrator/host_dispatch.py:499-516](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/src/ouroboros/orchestrator/host_dispatch.py#L499-L516)

实际执行必须能找到服务端已经组合的桥接接口。

<details>
<summary>查看原文（18行）</summary>

```text
    async def execute_task(
        self,
        prompt: str,
        tools: list[str] | None = None,
        system_prompt: str | None = None,
        resume_handle: RuntimeHandle | None = None,
        resume_session_id: str | None = None,
        **_ignored: Any,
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
```

</details>

**依据 3 · 源码核查**：[src/ouroboros/orchestrator/host_dispatch.py:563-604](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/src/ouroboros/orchestrator/host_dispatch.py#L563-L604)

队列持久化失败、取消与期限分别返回，心跳存在不证明结果已提交。

<details>
<summary>查看原文（42行）</summary>

```text
        dispatch_id: str | None = None
        try:
            dispatch_id = bridge.park(
                session_id=self._session_id,
                execution_id=self._execution_id,
                payload=payload,
                deadline_at=deadline,
            )
            if dispatch_id is None:
                yield AgentMessage(
                    type="result",
                    content=(
                        "Host dispatch registration failed: the fan-out "
                        "registry could not persist the dispatch record."
                    ),
                    data={"subtype": "error", "error_code": "host_dispatch_register_failed"},
                )
                return

            yield self._heartbeat(f"dispatch {dispatch_id} published; awaiting host", dispatch_id)

            while True:
                # Re-read liveness every wake: ``discard`` (cancellation, a
                # retry superseding this attempt) pops the entry and wakes the
                # event, and a stale local reference would park until deadline.
                pending = bridge._pending.get(dispatch_id)
                if pending is None or pending.poisoned:
                    yield AgentMessage(
                        type="result",
                        content="Host dispatch was cancelled before a result arrived.",
                        data={"subtype": "error", "error_code": "host_dispatch_cancelled"},
                    )
                    return
                if pending.expired:
                    yield self._deadline_result(dispatch_id)
                    return
                if pending.submitted:
                    break
                if time.monotonic() >= deadline:
                    pending.expired = True
                    yield self._deadline_result(dispatch_id)
                    return
```

</details>

**依据 4 · 源码核查**：[src/ouroboros/orchestrator/host_dispatch.py:616-648](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/src/ouroboros/orchestrator/host_dispatch.py#L616-L648)

宿主回执影响成功终态，finally 清理登记和槽位。

<details>
<summary>查看原文（33行）</summary>

```text
            content, success = _read_submission(pending.result)
            if success:
                yield AgentMessage(type="assistant", content=content)
                yield AgentMessage(
                    type="result",
                    content=content,
                    data={"subtype": "success", "dispatch_id": dispatch_id},
                )
            else:
                # Host-reported failure: keep the host's own words OUT of the
                # terminal message content. Error results grow a runtime shape
                # downstream, and recovery classifiers pattern-match content —
                # a host string like "usage limit reached" must not be able to
                # steer the engine into its quota-pause path.
                yield AgentMessage(
                    type="assistant",
                    content=f"Host reported failure for dispatch {dispatch_id}.",
                    data={"host_report": content},
                )
                yield AgentMessage(
                    type="result",
                    content=f"Host reported failure for dispatch {dispatch_id}.",
                    data={
                        "subtype": "error",
                        "error_code": "host_dispatch_reported_failure",
                        "dispatch_id": dispatch_id,
                        "host_report": content,
                    },
                )
        finally:
            if dispatch_id is not None:
                bridge.discard(dispatch_id)
            bridge.slots.release()
```

</details>

#### 缺口

- 未确认目标 DSH 构建能按服务的宿主派工协议消费并回写任务
  **影响**：自动执行属于观察范围而不作为首次采用承诺
  **进一步探讨**：用无业务数据的最小 Seed 比对排队、提交、内容验收与取消

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 现阶段谁值得限量试访谈，哪类成本或退出难度会让直接用 CLI 更合适？

**研究主题**：效果与总成本、采用判断

#### 完整回答

适合已有独立 DSH Profile、能够确认 Python 工具链和模型接收范围的维护者。从不含仓库内容和账号信息的短规格访谈开始，在已验证能调用的访谈后端完成一份可人工复核的 Seed，只授权访谈工具和必要的规格材料读取，查看工具调用记录确认没有进入自动流程、执行派工或外部 CLI。当前补丁会挂载整套服务，使用访谈入口本身不会从 Profile 隐藏执行能力；若目标宿主无法将执行工具拦在授权范围之外，就不要连接含凭据的试用 Profile。直接 CLI 已经稳定且不在 DSH 聊天组织工作的团队，增益小于多维护一个宿主连接的代价。

首次开销包括核验并固定实际解析的 Ouroboros 分发版本，使用只含所选后端的短期、最小权限凭据启动隔离 Profile，随后才是 uvx 下载、独立服务配置和短访谈的模型调用。补丁显式转发 Anthropic 和 DeepSeek 两种凭据，不能让其他凭据继承自日常 Profile。若无法固定运行包、隔离变量或限制执行，取消集成试用并用已有可控 CLI 或人工记录。若选 ACP 后端还要维护兼容的宿主构建和可信配置。持续阶段需要记录实际 Python 服务版本及调用错误，服务端 API 与执行后端可能额外产生调用成本，金额和工时均缺实测。若工具不可见，或工具可见却回不出可审阅规格，把刚才澄清过的内容保存为文本，撤掉试用 Profile 的补丁并重载，退回直接使用 CLI 或人工记录。若此前已委派执行，还须独立处理已开始的任务和文件变化，撤掉补丁不能把任务副作用倒转。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:43-57](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/cordis.patch.yml#L43-L57)

运行路径依赖 Python 包下载解析与本地 stdio 进程，不是只渲染页面。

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

**依据 2 · 作者声明**：[integrations/dsh-plugin/README.md:59-82](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/README.md#L59-L82)

另一路访谈模型后端引入额外宿主构建责任。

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

**依据 3 · 源码核查**：[integrations/dsh-plugin/cordis.patch.yml:80-86](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/cordis.patch.yml#L80-L86)

凭据变量逐项注入独立 Python 子进程，不依赖实际选择哪一路模型。

```text
        env:
          OUROBOROS_LLM_BACKEND: !!js process.env.OUROBOROS_LLM_BACKEND ?? ''
          OUROBOROS_AGENT_RUNTIME: !!js process.env.OUROBOROS_AGENT_RUNTIME || 'host'
          OUROBOROS_DSH_CONFIG_PATH: !!js process.env.OUROBOROS_DSH_CONFIG_PATH ?? ''
          OUROBOROS_DSH_CLI_PATH: !!js process.env.OUROBOROS_DSH_CLI_PATH ?? ''
          ANTHROPIC_API_KEY: !!js process.env.ANTHROPIC_API_KEY ?? ''
          DEEPSEEK_API_KEY: !!js process.env.DEEPSEEK_API_KEY ?? ''
```

**依据 4 · 作者声明**：[integrations/dsh-plugin/README.md:118-124](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/README.md#L118-L124)

作者区分 interview 与会推进后续流程的 auto 入口，两者均挂载。

```text
## What you get

36 tools under the `ouroboros` namespace — `mcp__ouroboros__ouroboros_interview`,
`mcp__ouroboros__ouroboros_auto`, `mcp__ouroboros__ouroboros_evaluate`,
`mcp__ouroboros__ouroboros_ralph`, and more. Each carries its own description,
so a plain `ooo interview: <vague idea>` or `ooo auto: <goal>` in chat is
enough — no extra prompting required.
```

**依据 5 · 作者声明**：[integrations/dsh-plugin/README.md:105-116](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/README.md#L105-L116)

作者指出失败后人工重载的维护动作。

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

- 缺少相同规格的人工／CLI 和集成路线对照数据
  **影响**：无法判断减少切换是否抵消维护与模型开销
  **进一步探讨**：按份记录可验收规格的用时、模型调用、失败和人工返工

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 用三种彼此独立的回执验收访谈工作流能否更快定位故障？

**研究主题**：新假设与验证

#### 完整回答

可以构造待验证的诊断模式：在 Profile 上分别保留服务可发现、访谈返回可审阅规格、任务完成可验收的三种回执。三种回执对应不同所有者和失败动作，能避免团队在看见工具后就去猜模型质量，或在看见执行心跳后就误报完成。已有补丁和服务队列提供分阶段的材料，但没有证据表明当前集成已按三个回执自动验收。

最小比较使用同样的合成项目说明与三个独立故障条件，由两位不知故障位置的操作者分别只看工具列表或看三段回执。合格条件是准确辨认问题属于配置、访谈调用还是执行交接，并采取不会重复派工的恢复动作。记录定位时长、误分类与重复操作；若时长没有改善或新增回执使误分类变多，额外机制欠缺采用依据。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/dsh-plugin/README.md:80-82](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/integrations/dsh-plugin/README.md#L80-L82)

现有文档直接指出工具注册和首次业务调用可能分离。

```text
Without steps 1–2 the Ouroboros tools still register and list fine; the first
interview/Seed/QA call is what fails. Everything except the `dsh` backend works
without them.
```

**依据 2 · 源码核查**：[src/ouroboros/orchestrator/host_dispatch.py:582-605](https://github.com/Q00/ouroboros/blob/0a73acfb96435c7736d51ccd1001787252fc242d/src/ouroboros/orchestrator/host_dispatch.py#L582-L605)

等待宿主结果、取消和过期是可区分事件，是独立回执假设的根据。

<details>
<summary>查看原文（24行）</summary>

```text
            yield self._heartbeat(f"dispatch {dispatch_id} published; awaiting host", dispatch_id)

            while True:
                # Re-read liveness every wake: ``discard`` (cancellation, a
                # retry superseding this attempt) pops the entry and wakes the
                # event, and a stale local reference would park until deadline.
                pending = bridge._pending.get(dispatch_id)
                if pending is None or pending.poisoned:
                    yield AgentMessage(
                        type="result",
                        content="Host dispatch was cancelled before a result arrived.",
                        data={"subtype": "error", "error_code": "host_dispatch_cancelled"},
                    )
                    return
                if pending.expired:
                    yield self._deadline_result(dispatch_id)
                    return
                if pending.submitted:
                    break
                if time.monotonic() >= deadline:
                    pending.expired = True
                    yield self._deadline_result(dispatch_id)
                    return
                try:
```

</details>

#### 缺口

- 未执行分段回执的对照实验
  **影响**：当前仅是可证伪设计假设
  **进一步探讨**：用上述三个合成故障完成盲判，比较误分类、用时和重操作次数

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
