# ReMe DSH

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[24e4b1f](https://github.com/agentscope-ai/ReMe/tree/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh)

<!-- BEGIN META -->
[![GitHub ★ 3,901](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C901&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/agentscope-ai/ReMe) [![npm 30d 4,145](https://img.shields.io/static/v1?label=npm+30d&message=4%2C145&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@agentscope-ai/reme-dsh-plugin) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@agentscope-ai/reme-dsh-plugin)
<!-- END META -->

> **功能**：为 DeepSeek Harness 接入 ReMe，提供按需检索、对话记忆写入、定时整理及服务状态管理。

> **亮点**：[Q01](#research-q01) 的按题检索把历史复用接入已有会话，[Q02](#research-q02) 的留盘与端点隔离让前台问答和后台提交可分别查看。

> **主要限制**：[Q02](#research-q02) 的本地出队条件比持久写入弱。[Q03](#research-q03) 的网关及服务版本决定实际数据去向，[Q04](#research-q04) 的有限打包导入覆盖不足以确认目标宿主流程。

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
  - [Q01 · 按题回忆如何补足人工维护笔记？](#detail-section-11)
  - [Q02 · 写入回执和重试能保证什么？](#detail-section-12)
  - [Q03 · 同仓新部署能否直接承接 DSH 的远程请求？](#detail-section-13)
  - [Q04 · 打包验证收缩改变了什么兼容性依据？](#detail-section-14)
  - [Q05 · 如何小范围观察及退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需在多个 DSH 会话里反复回查项目事实的个人，可将已核实笔记作为基线，观察按题检索能否减少手工翻找。

按同一组事实比较受版本管理的项目笔记和人工搜索。项目正式约定仍应回到经确认的资料核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 按题检索 | 将相关记忆带入当前 DSH 会话 | 需要可用 search 作业，返回事实仍需校验 |
| 自动记忆 | 捕获合条件轮次后落盘并分批提交 | 需允许对话出站，成功回执须与服务落盘核对 |
| 定时整理 | 处理记忆日志与长期摘要 | 依赖服务 auto_dream 和其模型配置 |
| 环境管理 | 检查宿主环境和受管服务 | 受管本机和远程状态可执行操作不同 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与 Cordis | 必需 | 加载工具、会话及浏览器挂载 | 包导入也无法单独证明可用 |
| 提供搜索、自动记忆和整理的 ReMe 服务 | 完整流程需要 | 查询及写入工作区 | 对应工具或后台失败 |
| 主机 Python 或受管远端服务 | 按部署必需 | 独立运行服务及模型 | 放弃自动化，保留手工记录 |
| 受管网关及凭据 | 按远端条件必需 | 映射服务入口与认证 | 暂停远端发送直至核对回执和数据去向 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 选工作区 | 用户确认服务版本及批准的身份边界 | 以虚构资料起步 |
| 检索 | Agent 按具体问题搜索 | 与受控笔记的预期事实核对 |
| 观察写入 | 检查批次、日记与独立服务状态 | 回执不明时停止自动收集 |
| 退出 | 停自动化，分别处理队列、服务和工作区 | 无未知等待批次或外围服务状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主和独立服务、可选网关 | 确认包和服务版本，准备测试工作区 | 耗时及账单未知 |
| 持续使用 | 模型调用、磁盘和远端服务 | 核对过时及错误记忆，查看待提交任务 | 单位合格任务用量未知 |
| 失败恢复 | 持久队列、工作区或快照占用 | 对照重试和服务事实，手工回填 | 故障延迟、退出时间及增量推理费用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 按题回忆 | 模型按范围获得服务检索结果 | 找对事实的比例和复核时间 |
| 后台提交 | 原端点批次可保留并以请求 ID 发出 | 各远端的完成回执与故障恢复 |
| 包兼容 | 代码定义三套消费者导入检查 | 实际发布包、目标宿主及其浏览器兼容 |

> **思考**：[Q02](#research-q02) 的本地出队条件比持久写入弱。[Q03](#research-q03) 的网关及服务版本决定实际数据去向，[Q04](#research-q04) 的有限打包导入覆盖不足以确认目标宿主流程。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的按题检索把历史复用接入已有会话，[Q02](#research-q02) 的留盘与端点隔离让前台问答和后台提交可分别查看。

单独保存端点归属和请求 ID，让队列能够跨进程恢复。插件、安装管理与服务进程的生命周期分开，有利于明确退出权责。集中运行源测试并缩小包验证矩阵，减少重复运行也收窄了兼容覆盖。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的本地出队条件比持久写入弱。[Q03](#research-q03) 的网关及服务版本决定实际数据去向，[Q04](#research-q04) 的有限打包导入覆盖不足以确认目标宿主流程。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 在受管服务及虚构工作区先比较几条已确认事实，再对照自动写入的回执和持久结果。信息去向或退出状态不清楚时停止自动化，继续用项目笔记。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码核查完成。没有运行插件、Python 服务、目标 Host 或测试。各部署的持久化和效果仍待验证。

- 已检查：作者 README、包清单、源码路径 .github/workflows/ci-dsh-plugin.yml、docs/en/cloud_reme.md、integrations/dsh/README.md、integrations/dsh/cordis.patch.yml、integrations/dsh/package.json、integrations/dsh/scripts/test-package.mjs、integrations/dsh/src/config.ts、integrations/dsh/src/environment/host/install.ts、integrations/dsh/src/index.ts、integrations/dsh/src/outbox.ts、integrations/dsh/src/reme/client.ts、integrations/dsh/src/runtime.ts、integrations/dsh/src/tools.ts、reme/components/service/http_service.py、reme/steps/evolve/auto_memory.py 及固定范围 inventory；组件：integrations/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：组件为 integrations/dsh，固定源码覆盖双端挂载、检索、写入与重试、环境控制、打包验证。另核对同仓服务响应和远端托管说明，不评价整个 Python 服务或托管平台。
- 下一步：先核对实际宿主和独立服务组合。使用虚构事实，分别验证检索、写入回执、重复和关停，记录能否回查和额外用量。

**分析版本**

- **仓库**：[agentscope-ai/ReMe](https://github.com/agentscope-ai/ReMe)
- **版本号**：0.1.3（[固定提交 24e4b1f](https://github.com/agentscope-ai/ReMe/tree/24e4b1f36b2f932d579a819d97a9334714ea466a)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 可检验一项假设。按问题调取已汇总的记忆会减少找旧事实和重贴的时间，前提是旧事实复核和后台治理没有抵消节省。

先核对实际宿主和独立服务组合。使用虚构事实，分别验证检索、写入回执、重复和关停，记录能否回查和额外用量。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1124 | — | — | 16879 |
| .mjs | source | 3 | 170 | 160 | 2 | — |
| .ts | source | 38 | 7533 | 5980 | 1163 | — |
| .tsx | source | 8 | 5011 | 4470 | 365 | — |
| .mjs | test | 25 | 10043 | 8983 | 764 | — |

</details>

**活跃度**

[![Issue 未关闭 39](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=39&color=737b86&logo=github)](https://github.com/agentscope-ai/ReMe/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 18](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=18&color=737b86&logo=github)](https://github.com/agentscope-ai/ReMe/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/agentscope-ai/ReMe/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：现有 DSH 会话按题找记忆和写回的边界是什么，打包验证收缩及同仓远程部署变化如何影响采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 按题回忆如何补足人工维护笔记？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

经常跨会话切换项目的人，可以在新的 DSH 会话里问一个具体事实，例如某模拟项目的旧接口限制。插件在符合条件的空闲 Agent 创建时注入使用指引，并避免重复注入；配置只处理根 Agent 时会跳过子 Agent。检索仍由 Agent 针对问题调用 reme_search，不会因为创建会话就自动将全部历史塞进提示。工具拒绝空查询，将结果数限制为 1 至 50 并带取消信号，由客户端调用服务 search。服务失败会显式返回错误，成功但结果为空会提示未找到。相较人工翻完整会话再复制，增量是让一个问题成为服务查询并保留在原会话工作流中。工具返回可读文本或序列化的答案，不能据此保证真实、尚未过时或可定位到业务真相。重要事实仍应对照受控的项目文档，错误或找不到时回到现行笔记。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/src/index.ts:65-92](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/index.ts#L65-L92)

注入指引的条件，以及会话捕获的独立分支。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.on("agent/created", ({ agent }): undefined => {
    const config = current();
    if (config.rootAgentsOnly && agent.session.header?.origin === "subagent")
      return;
    agent.ctx.effect(
      () => () => runtime.dispose(agent.session),
      "remeMemory.disposeSession()",
    );
    if (
      agent.status !== "idle" ||
      hasGuidance(agent.session, agent.inbox.nextStep)
    )
      return;
    agent.inject(
      createUserMessage({
        content: [{ type: "text", text: memoryGuidance(config.language) }],
        source: {
          kind: REME_PLUGIN_SOURCE,
          form: "instructions",
        },
      }),
    );
  });

  ctx.on("session/event", (session, event) => {
    const config = current();
    if (config.rootAgentsOnly && session.header?.origin === "subagent") return;
    runtime.capture(session, event);
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/src/tools.ts:40-60](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/tools.ts#L40-L60)

查询清理、限量、错误与空结果。

<details>
<summary>查看原文（21行）</summary>

```text
      async execute(args, exec) {
        const query = String(args.query || "").trim();
        if (!query) return "Error: query cannot be empty.";
        const current = typeof config === "function" ? config() : config;
        const result = await client.search(query, {
          limit: clamp(args.limit, 1, 50, current.searchLimit),
          minScore: Math.max(0, Number(args.min_score) || 0),
          signal: exec.signal,
        });
        if (!result.ok)
          return `ReMe search failed: ${result.error || "unknown error"}`;
        const answer =
          typeof result.answer === "string"
            ? result.answer.trim()
            : JSON.stringify(result.answer, null, 2);
        return answer || "No relevant memory found.";
      },
      output: {
        schema: { type: "string" },
        render: (_args, value) => [{ type: "text", text: value }],
      },
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/src/reme/client.ts:32-47](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/reme/client.ts#L32-L47)

search 请求参数及超时和取消接线。

<details>
<summary>查看原文（16行）</summary>

```text
  async search(
    query: string,
    options: SearchOptions = {},
  ): Promise<ReMeResult> {
    const config = this.configSource();
    return this.request(
      "search",
      {
        query,
        limit: options.limit,
        min_score: options.minScore,
      },
      config,
      config.requestTimeoutMs,
      options.signal,
    );
```

</details>

#### 缺口

- 未测真实查询召回和旧事实混入比例
  **影响**：尚不能判断是否能减少人工翻找和核对
  **进一步探讨**：用同一组虚构项目事实比较人工查找与两次独立会话检索

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写入回执和重试能保证什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

固定配置默认启用自动记忆与整理。符合结束条件且含用户和助手内容的轮次按原目标端点、会话及日期批量入队。后台按端点取批次，保留原目标与稳定请求 ID，不向旧端点发送现用配置的凭据；工作器按请求失败类型重试，并在客户端返回成功后确认并移除本地待提交记录。这里的成功只能表示请求在客户端规则下被接受。HTTP 成功且状态未显式失败就被视为成功，代理的空白或不可解析响应也可能通过该门槛。本仓固定同版默认服务的 auto_memory 支持按会话和 ID 读取成功记录，检查请求指纹后回放既有结果，避免再次运行记忆 Agent；未见成功记录会执行实际写入流程，结束后才持久化记录。进程在执行之后、完成记录落盘之前中断仍可能重跑，配置的远程实例也不一定使用同一实现。区分排队、HTTP 回执、可查日记、整理后的长期资料与后台远程快照，单看本地状态无法确认下游每层都完成。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/src/config.ts:48-74](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/config.ts#L48-L74)

自动记忆、自动整理和根 Agent 条件。

<details>
<summary>查看原文（27行）</summary>

```text
    .max(3600000)
    .default(3600000)
    .volatile(),
  shutdownTimeoutMs: z.natural().min(100).max(60000).default(5000).volatile(),
  autoMemoryEnabled: z.boolean().default(true).volatile(),
  autoMemoryInterval: z.natural().min(1).max(1000).default(5).volatile(),
  autoMemoryQueueDir: z
    .string()
    .default("")
    .description("Private persistent automatic-memory queue directory"),
  autoMemoryRetryMs: z.natural().min(1000).max(60000).default(1000).volatile(),
  autoMemoryRetryMaxMs: z
    .natural()
    .min(1000)
    .max(3600000)
    .default(60000)
    .volatile(),
  autoDreamEnabled: z.boolean().default(true).volatile(),
  dreamCron: checkedString(
    DEFAULT_DREAM_CRON,
    "Daily cron in the workspace timezone",
    validateDailyCron,
  ),
  dreamHint: z.string().default("").volatile(),
  dreamIntervalMs: z.natural().max(2147483647).default(0),
  rootAgentsOnly: z.boolean().default(true).volatile(),
  language: z.union(["en", "zh"]).default("en").volatile(),
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/src/runtime.ts:63-85](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/runtime.ts#L63-L85)

捕获完成控制范围以及入队维度。

<details>
<summary>查看原文（23行）</summary>

```text
    if (event.type !== "turn/end") return;
    const data = isRecord(event.data) ? event.data : undefined;
    const reason = isRecord(data?.reason) ? data.reason.kind : undefined;
    if (
      (reason === "completed" || reason === "max-tokens") &&
      messages.some((item) => item.role === "user") &&
      messages.some((item) => item.role === "assistant")
    ) {
      try {
        this.outbox.append(
          config.endpoint,
          remeSessionId(session.id),
          messagesDay(messages, config.timezone),
          messages,
          config.autoMemoryInterval,
        );
      } catch (error) {
        this.captureError = safeError(error);
        this.recordMemoryError(error);
      }
    }
    this.states.set(session.id, []);
    void this.drain();
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/src/outbox.ts:226-236](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/outbox.ts#L226-L236)

批次以本地临时 JSON 文件和改名写入。

<details>
<summary>查看原文（11行）</summary>

```text
  private write(name: string, batch: MemoryBatch): void {
    const temporary = join(this.directory, `${randomUUID()}.tmp`);
    const fd = openSync(temporary, "wx", 0o600);
    try {
      writeFileSync(fd, JSON.stringify(batch));
      fsyncSync(fd);
    } finally {
      closeSync(fd);
    }
    renameSync(temporary, join(this.directory, name));
  }
```

</details>

**依据 4 · 源码核查**：[integrations/dsh/src/runtime.ts:175-204](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/runtime.ts#L175-L204)

使用批次 ID 发送，根据客户端成功出队，失败留待重试。

<details>
<summary>查看原文（30行）</summary>

```text
      try {
        const result = await this.client.autoMemory(messages, batch.sessionId, {
          date: batch.date,
          endpoint,
          requestId: batch.id,
          signal,
        });
        if (signal.aborted) {
          task.phase = "cancelled";
          return;
        }
        if (!result.ok) {
          // Payload/job errors affect this session; network, auth and service errors affect the endpoint.
          if (requestFailure(result.status)) retryKey = sessionKey(batch);
          throw new Error(
            `ReMe automatic-memory request failed (HTTP ${result.status ?? 0})`,
          );
        }
        this.outbox.acknowledge(name);
        task.phase = "completed";
        // Reply text and file names can contain personal information.
        this.failures.delete(endpointKey(endpoint));
        this.failures.delete(sessionKey(batch));
        if (!this.retryTimers.size) this.memoryError = undefined;
      } catch (error) {
        task.phase = signal.aborted ? "cancelled" : "failed";
        task.error = safeError(error);
        this.recordMemoryError(error);
        if (this.stopping || signal.aborted) return;
        this.scheduleRetry(retryKey);
```

</details>

**依据 5 · 源码核查**：[integrations/dsh/src/reme/client.ts:55-76](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/reme/client.ts#L55-L76)

原端点保留及凭据不随旧批次转移。

<details>
<summary>查看原文（22行）</summary>

```text
    const base = this.configSource();
    const endpoint = options.endpoint || base.endpoint;
    // A recovered batch keeps the endpoint it was queued for. The token is
    // scoped to the *configured* endpoint, so it must not ride along when the
    // batch goes somewhere else.
    const config: ReMeClientConfig = {
      ...base,
      endpoint,
      ...(endpoint === base.endpoint ? {} : { authToken: "" }),
    };
    return this.request(
      "auto_memory",
      {
        messages,
        session_id: sessionId,
        memory_hint: options.memoryHint || "",
        date: options.date || "",
        ...(options.requestId ? { request_id: options.requestId } : {}),
      },
      config,
      config.backgroundTimeoutMs,
      options.signal,
```

</details>

**依据 6 · 源码核查**：[integrations/dsh/src/reme/client.ts:215-241](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/reme/client.ts#L215-L241)

HTTP 和响应体判定，以及异常返回。

<details>
<summary>查看原文（27行）</summary>

```text
      const response = await fetch(`${config.endpoint}/${job}`, {
        method: "POST",
        headers,
        body: JSON.stringify(payload),
        signal,
      });
      const body = (await response
        .json()
        .catch(() => ({}))) as ReMeResponseBody;
      const ok = response.ok && body.success !== false;
      return {
        ok,
        status: response.status,
        answer: body.answer ?? "",
        metadata: body.metadata ?? {},
        error: ok
          ? ""
          : safeError(body.answer || body.detail || `HTTP ${response.status}`),
      };
    } catch (error) {
      return {
        ok: false,
        status: 0,
        answer: "",
        metadata: {},
        error: safeError(error),
      };
```

</details>

**依据 7 · 源码核查**：[reme/steps/evolve/auto_memory.py:528-566](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/reme/steps/evolve/auto_memory.py#L528-L566)

同仓默认步骤检测已完成请求指纹并回放，记录在操作成功之后写入。

<details>
<summary>查看原文（39行）</summary>

```text
        fingerprint = hashlib.sha256(
            json.dumps(payload, sort_keys=True, ensure_ascii=False, separators=(",", ":")).encode(),
        ).hexdigest()
        session_key = hashlib.sha256(str(payload["session_id"]).encode()).hexdigest()
        request_key = hashlib.sha256(request_id.encode()).hexdigest()
        directory = f"{self.config_value('metadata_dir')}/auto_memory_requests/{session_key}"
        workspace = self.file_store.workspace_path
        allowed = self.context.get("_allowed_paths")
        lock_path = _checked_write_path(workspace, f"{directory}/.lock", allowed)
        async with await get_path_lock(lock_path):
            path = _checked_write_path(workspace, f"{directory}/{request_key}.json", allowed)
            if path.exists():
                record = json.loads(path.read_text(encoding="utf-8"))
                if record["fingerprint"] != fingerprint:
                    self.context.response.success = False
                    self.context.response.answer = "Error: request_id was already used for different input"
                    return
                response = Response.model_validate(record["response"])
                self.context.response.answer = response.answer
                self.context.response.success = response.success
                self.context.response.metadata.update(response.metadata)
                self.context["changes"] = record["changes"]
                return
            await self._execute()
            if self.context.response.success:
                path = _checked_write_path(workspace, f"{directory}/{request_key}.json", allowed)
                path.parent.mkdir(parents=True, exist_ok=True)
                temporary = _checked_write_path(workspace, f"{directory}/{request_key}.tmp", allowed)
                await write_file_safe(
                    temporary,
                    json.dumps(
                        {
                            "fingerprint": fingerprint,
                            "response": self.context.response.model_dump(mode="json"),
                            "changes": self.context.get("changes") or [],
                        },
                    ),
                )
                temporary.replace(path)
```

</details>

#### 缺口

- 实际端点的回执契约、崩溃恢复及已发布服务版本未验
  **影响**：不能宣称已持久化或每个批次只作用一次
  **进一步探讨**：用隔离工作区对照成功记录和日记，覆盖拒绝、超时与重试

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 同仓新部署能否直接承接 DSH 的远程请求？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

DSH 本地环境页由 Host 查 Python 并安装 reme-ai 的 core 扩展，安装命令没有固定 Python 包版本，因此 Git 子包和部署中的服务版本需要各自核对。对于远程接入，插件把配置的 token 用作单一 Bearer 头，向 endpoint 下按作业名发 JSON。固定 Python HTTP 服务继续给已启用的 JSON job 注册对应 POST，服务配置新增了资源上传与公开来源参数，但客户端未新增相应调用。子包文档要求同源网关，并由网关在需要时为服务补实例级请求头。新托管文档所描述的平台 Bearer 与可选的实例凭据是两层，现有 DSH 设置无法同时直接表达两层头；应由获准的网关处理后，验证所选远端确实暴露搜索、写入和整理三项。实例文档还将活跃盘与后台快照分开，收到前台响应后到存档之间可能存在空窗。不能从同一仓新增云部署推断 DSH 已适配所有平台或确认平台的真实费用、保留政策和可恢复性。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/dsh/README.md:26-35](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/README.md#L26-L35)

子包文档声明的服务作业、主机范围及同源网关。

<details>
<summary>查看原文（10行）</summary>

```text
## 2. Requirements

- ReMe is installed and its configuration exposes the `search`, `auto_memory`, and `auto_dream` jobs.
- DeepSeek Harness `0.1.7-rc.2`, `0.2.0-rc.2`, `0.2.1-alpha.2`, `0.2.1-alpha.4`, `0.2.1-rc.2`, or `0.2.2-alpha.2`.
- Node.js `^22.19.0` or `>=24.0.0`, matching the current DSH engine range (DSH `0.2.2` needs Node 24.9 or newer).
- Expose ReMe through the DSH browser’s origin using a reverse proxy. When ReMe requires an instance token, configure the gateway to supply `X-ReMe-API-Token` on the upstream request.

The default endpoint is `http://127.0.0.1:2333`. See the [HTTP service access settings](../../docs/en/services.md#security-boundary) for remote deployments.

Peer ranges cover the tested prerelease lines and compatible stable `0.1.x` / `0.2.x` releases. Other prerelease lines require validation before being added; `0.3.x` is excluded.
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/src/environment/host/install.ts:36-62](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/environment/host/install.ts#L36-L62)

Host 启动的 Python 安装没有绑定 ReMe 服务版本。

<details>
<summary>查看原文（27行）</summary>

```text
/** Compose the pip invocation for `reme-ai[core]`. */
export function pipArgs(request: InstallRequest): string[] {
  const args = [
    "-m",
    "pip",
    "install",
    "--disable-pip-version-check",
    "--no-input",
  ];
  if (request.upgrade) args.push("-U");
  // `pip install reme-ai[core]` reports "already satisfied" for a broken but
  // present install, so an explicit Reinstall must force it.
  if (request.forceReinstall) args.push("--force-reinstall");
  const indexUrl = (request.indexUrl ?? "").trim();
  if (indexUrl) {
    if (!/^https?:\/\/\S+$/i.test(indexUrl))
      throw new TypeError("Package index must be an http(s) URL");
    // Credentials embedded in the URL would be echoed in the job command, the
    // install log and the browser; pip's own config is the safe place for them.
    const parsed = new URL(indexUrl);
    if (parsed.username || parsed.password)
      throw new TypeError(
        "Package index must not embed credentials; configure them in pip.conf",
      );
    args.push("--index-url", indexUrl);
  }
  args.push("reme-ai[core]");
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/src/reme/client.ts:204-220](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/reme/client.ts#L204-L220)

固定客户端只有一个认证头，按作业名发 JSON。

<details>
<summary>查看原文（17行）</summary>

```text
      if (!validEndpoint(config.endpoint))
        throw new TypeError(
          "Invalid ReMe endpoint: credentials, query, and fragment are unsupported",
        );
      const headers: Record<string, string> = {
        "Content-Type": "application/json",
      };
      // The token belongs to the endpoint it was configured for, so it is sent
      // here and not on any other request this plugin makes.
      if (config.authToken)
        headers.Authorization = `Bearer ${config.authToken}`;
      const response = await fetch(`${config.endpoint}/${job}`, {
        method: "POST",
        headers,
        body: JSON.stringify(payload),
        signal,
      });
```

</details>

**依据 4 · 源码核查**：[reme/components/service/http_service.py:116-126](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/reme/components/service/http_service.py#L116-L126)

服务新配置与资源上传挂载的适用范围。

<details>
<summary>查看原文（11行）</summary>

```text
        self.service.add_middleware(
            ApiAccess,
            host=self.host,
            public_origins=self.public_origins,
            token=os.getenv(REME_API_TOKEN, "") if api_token is None else api_token,
            routes=self.service.routes,
            public_routes=self._public_routes,
            workspace=app.config.workspace_dir if self.accept_resource_uploads else None,
        )
        if self.accept_resource_uploads:
            register_resource_upload(self.service, Path(app.config.workspace_dir), app.config.resource_dir)
```

</details>

**依据 5 · 源码核查**：[reme/components/service/http_service.py:267-277](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/reme/components/service/http_service.py#L267-L277)

JSON 作业独立暴露为 POST 的实际接线。

<details>
<summary>查看原文（11行）</summary>

```text
    def _add_json_job(self, job: BaseJob) -> None:
        """Register a job as POST /{job.name} returning a JSON Response."""

        async def endpoint(request: Request) -> Response:
            return await job(**request.model_dump(exclude_unset=True))

        self.service.post(
            f"/{job.name}",
            response_model=Response,
            description=job.description,
        )(endpoint)
```

</details>

**依据 6 · 作者声明**：[docs/en/cloud_reme.md:10-10](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/docs/en/cloud_reme.md#L10-L10)

作者说明托管入口的双层认证条件。

```text
Scripts and native clients use a platform token with access to the copy. On Hugging Face, use the app's `https://<subdomain>.hf.space` address. On ModelScope, use the API endpoint supplied by the platform. If the owner sets the optional `REME_API_TOKEN`, also send it in `X-ReMe-API-Token`.
```

**依据 7 · 作者声明**：[docs/en/cloud_reme.md:17-23](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/docs/en/cloud_reme.md#L17-L23)

作者说明后台快照、运行时保留与可能的数据缺口。

```text
For a new Hugging Face copy, create a private Storage Bucket. Set the Variable `REME_HF_BUCKET` to its `owner/name` ID and add `REME_HF_BUCKET_TOKEN` as a Secret with read and write access. The backup process uses the Bucket API and verifies uploaded objects before publishing a manifest under `snapshots/`. The Studio worker runs without the bucket token.

Both platforms run the active workspace on local disk at `/tmp/reme-runtime/workspace`. A separate process scans for changes every 30 seconds and publishes incremental snapshots. ModelScope stores them at `/mnt/workspace/reme-data/snapshots`; back up that persistent directory before renaming or transferring the Studio. If ModelScope cannot identify a Docker copy automatically, set the Studio variable `STUDIO_ID` to that copy’s exact `owner/name` and restart. Requests complete after local writes. Background jobs pause during sleep. Model and storage providers may charge separately.

Before uploading, the writer freezes the candidate and checks it against a second scan of all included files. Any detected addition, deletion, rewrite, unreadable file, or incomplete Codex lineage defers the whole candidate and keeps the previous snapshot. Capture waits for Codex history recovery to finish. Continuous writes can delay publication beyond the scan interval.

An HTTP worker restart reuses the local workspace. When the container is replaced, the entry point restores the latest verified snapshot before starting ReMe. A new snapshot directory starts with an empty workspace. Abrupt container loss can discard changes made after the last restorable snapshot. Run one writer per Studio.
```

#### 缺口

- 目标平台与网关组合未在本轮配置或运行
  **影响**：不能判断是否能以当前设置发送任务及恢复工作区状态
  **进一步探讨**：只用合成会话核对网关认证、三条作业完整回执及服务重启前后记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 打包验证收缩改变了什么兼容性依据？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

子包保持 0.1.3，最后研究提交到本提交之间，该目录唯一差异是打包验证脚本。此前脚本给六套 DSH 组合分别安装 tarball、导入 Host，复制测试和构建材料，在每一套依赖下重跑源级测试和构建。当前脚本先检查 tarball 含 Host、浏览器文件、补丁和 README，再以 semver 计算最低依赖，并选开发依赖及显式列出的 0.2.2-alpha.2 建立三个消费者。各消费者只做独立依赖安装、Host 导入和 apply、inject、Config 形态检查。浏览器文件存在不代表运行，发行脚本也不再每套重跑测试。常规 CI 在锁定依赖环境集中构建、检查和运行一次源测试，随后执行三套打包导入。旧矩阵重复执行减少，预计检查成本较低，但实际计时未得。README 仍列六版，截图注明来自更早版本，不可拿文档声明或曾经的模拟覆盖代替本提交各宿主组合的实际验证。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/package.json:42-59](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/package.json#L42-L59)

prepare、普通测试、包测试与 peer 范围分别声明。

<details>
<summary>查看原文（18行）</summary>

```text
  "scripts": {
    "build": "npm run clean && tsc -p tsconfig.json && node scripts/build-client.mjs",
    "clean": "node -e \"require('node:fs').rmSync('dist', { force: true, recursive: true })\"",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "lint": "eslint .",
    "pretest": "npm run build",
    "test": "node --test tests/*.test.mjs",
    "test:package": "node scripts/test-package.mjs",
    "prepare": "npm run build",
    "typecheck": "tsc -p tsconfig.json --noEmit"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "~4.0.4 || ^4.0.5-alpha.1 || ~4.0.6-alpha.1",
    "@deepseek-ai/dsh-client-ui-primitives": "^0.1.7-rc.2 || ^0.2.0-rc.2 || ^0.2.1-alpha.2 || ^0.2.2-alpha.2",
    "@deepseek-ai/dsh-llm": "^0.1.7-rc.2 || ^0.2.0-rc.2 || ^0.2.1-alpha.2 || ^0.2.2-alpha.2",
    "@deepseek-ai/dsh-tools": "^0.1.7-rc.2 || ^0.2.0-rc.2 || ^0.2.1-alpha.2 || ^0.2.2-alpha.2",
    "@deepseek-ai/dsh-typert-protocol": "^0.1.7-rc.2 || ^0.2.0-rc.2 || ^0.2.1-alpha.2 || ^0.2.2-alpha.2",
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/scripts/test-package.mjs:34-76](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/scripts/test-package.mjs#L34-L76)

tarball 文件检查和三个依赖选择。

<details>
<summary>查看原文（43行）</summary>

```text
try {
  const { stdout } = await npm(
    [
      "pack",
      "--json",
      "--ignore-scripts",
      "--pack-destination",
      temporaryDirectory,
    ],
    root,
  );
  const [packed] = JSON.parse(stdout);
  const files = new Set(packed.files.map(({ path: file }) => file));
  for (const file of [
    "dist/index.js",
    "dist/client.js",
    "cordis.patch.yml",
    "README.md",
  ]) {
    assert.ok(files.has(file), `missing ${file}`);
  }
  assert.ok(![...files].some((file) => file.includes("openclaw")));

  // Exercise the supported floor, development host, and newest supported release.
  // Source tests and TypeScript compilation already run once in npm test/prepare.
  for (const host of ["minimum", "current", "0.2.2-alpha.2"]) {
    const consumer = path.join(temporaryDirectory, host);
    await mkdir(consumer);
    const dependencies = Object.fromEntries(
      Object.entries(manifest.peerDependencies).map(([name, range]) => [
        name,
        host === "minimum"
          ? semver.minVersion(range).version
          : manifest.devDependencies[name],
      ]),
    );
    if (host === "0.2.2-alpha.2") {
      for (const name of Object.keys(dependencies)) {
        if (name.startsWith("@deepseek-ai/dsh-")) dependencies[name] = host;
      }
      dependencies["@deepseek-ai/cordis"] = "4.0.6-alpha.1";
      dependencies["@deepseek-ai/schemastery"] = "3.18.6-alpha.1";
    }
```

</details>

**依据 3 · 源码核查**：[integrations/dsh/scripts/test-package.mjs:77-110](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/scripts/test-package.mjs#L77-L110)

消费者安装与 Host 导出检查，没有源测试重放或 HMR 验收。

<details>
<summary>查看原文（34行）</summary>

```text
    dependencies[manifest.name] = path.join(
      temporaryDirectory,
      packed.filename,
    );
    await writeFile(
      path.join(consumer, "package.json"),
      JSON.stringify({ private: true, type: "module", dependencies }),
    );
    await npm(
      [
        "install",
        "--ignore-scripts",
        "--no-audit",
        "--no-fund",
        "--fetch-retries=0",
        "--fetch-timeout=30000",
      ],
      consumer,
    );
    await execFileAsync(
      process.execPath,
      [
        "--input-type=module",
        "--eval",
        `const plugin = await import(${JSON.stringify(manifest.name)});
         if (typeof plugin.apply !== "function" || !Array.isArray(plugin.inject) || plugin.Config === undefined)
           throw new Error("missing host plugin exports");`,
      ],
      { cwd: consumer },
    );
    process.stdout.write(`DSH ${host}: packed import passed\n`);
  }
} finally {
  await rm(temporaryDirectory, { force: true, recursive: true });
```

</details>

**依据 4 · 源码核查**：[.github/workflows/ci-dsh-plugin.yml:27-52](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/.github/workflows/ci-dsh-plugin.yml#L27-L52)

固定 CI 在锁依赖环境跑源测试，然后运行打包检查。

<details>
<summary>查看原文（26行）</summary>

```text
jobs:
  package:
    name: Validate DSH plugin
    runs-on: ubuntu-latest
    timeout-minutes: 20
    defaults:
      run:
        working-directory: integrations/dsh

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: "24.16.0"
          cache: npm
          cache-dependency-path: integrations/dsh/package-lock.json

      - run: npm ci
      - run: npm run format:check
      - run: npm run lint
      # npm ci runs prepare, including the TypeScript build.
      - run: npm --ignore-scripts test
      - run: npm run test:package
```

</details>

**依据 5 · 作者声明**：[integrations/dsh/README.md:5-8](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/README.md#L5-L8)

截图与公开支持范围分开。

```text
This guide explains how to install, configure, and use `@agentscope-ai/reme-dsh-plugin` with DeepSeek Harness (DSH), including memory guidance injection, the `reme_search` tool, automatic memory, daily consolidation, and the ReMe Status page.

The screenshots record an earlier local integration test against DSH `0.1.5-rc.2`; the supported releases are `0.1.7-rc.2`, `0.2.0-rc.2`, `0.2.1-alpha.2`, `0.2.1-alpha.4`, `0.2.1-rc.2`, and `0.2.2-alpha.2`. Both the interface and ReMe guidance are set to English, and the isolated DSH and ReMe workspaces contain only fictional Project Aurora data. No `.env` values, API keys, access tokens, or personal memories appear in the screenshots.

```

#### 缺口

- 当前提交各 CI 组合结果及宿主加载未核
  **影响**：不能从矩阵配置推断所有公开声明版本兼容
  **进一步探讨**：在计划采用的一版 Host 上核对发行包、Web 模块和真实工具流程

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何小范围观察及退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

有受管 ReMe 并经常跨会话问项目事实的人，可先在仅含虚构数据的独立 DSH 和 ReMe 工作区观察。用同一份已核实项目笔记做人工和 Agent 两条路径，分别记录找对事实、附带旧事实、人工纠错和复核耗时。单独验证自动化，先看排队和持久文件是否相符，再观察重复请求和整理后的内容，不把状态页的成功当作唯一数据证据。卸载插件会清理运行期调度、关闭队列，退出过程会先尝试落盘与限时处理批次，达到预算可取消工作器。应先关闭自动化、确认队列状态再退出。Host 管理的分离服务可以继续运行，旧批次、服务进程与工作区数据需要分别依自己的留存规则管理。保留人工笔记作为退路。按题调用可能在不提高纠错工作量的条件下减少重贴和浏览历史的时间，但该假设需要按题测量。认证或回执含糊、事实无法回查或退出后仍有不明数据流时，不将真实项目资料交给这条链。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/src/index.ts:24-37](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/index.ts#L24-L37)

插件运行与环境安装操作的生命周期，分离服务保持独立。

<details>
<summary>查看原文（14行）</summary>

```text
  const runtime = new ReMeRuntime(client, current, ctx.logger);
  ctx.effect(() => {
    runtime.start();
    return () => runtime.disposeAll();
  }, "remeMemory.lifecycle()");
  ctx.provide("remeMemory", runtime);
  const envManager = new ReMeEnvManager();
  ctx.provide("remeEnv", envManager);
  // The manager owns the bounded operations it started (pip installs), so it
  // releases them when this plugin unloads. The detached ReMe service is not
  // part of that lifetime: it is meant to outlive DSH.
  ctx.effect(() => () => envManager.dispose(), "remeMemory.envLifetime()");
  void ctx.plugin(ReMeStatusGateway);
  void ctx.plugin(ReMeEnvGateway);
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/src/runtime.ts:357-383](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/src/runtime.ts#L357-L383)

退出先落盘及尝试限时 drain，再取消工作器和关闭队列。

<details>
<summary>查看原文（27行）</summary>

```text
  async disposeAll(): Promise<void> {
    if (this.stopping) return;
    this.stopping = true;
    this.started = false;
    this.states.clear();
    this.dreamScheduleGeneration += 1;
    if (this.dreamTimer) clearTimeout(this.dreamTimer);
    this.clearRetries();
    this.dreamTimer = null;
    this.nextDreamAt = undefined;
    this.dreamController?.abort();
    try {
      this.outbox.flush();
      await this.withinShutdownBudget(
        Promise.all([this.drain(), this.dreamTask]).then(() => undefined),
        () => {
          for (const worker of this.memoryWorkers.values())
            worker.controller.abort();
          this.dreamController?.abort();
        },
      );
    } finally {
      for (const worker of this.memoryWorkers.values())
        worker.controller.abort();
      this.outbox.close();
      this.closed = true;
    }
```

</details>

**依据 3 · 作者声明**：[integrations/dsh/README.md:215-225](https://github.com/agentscope-ai/ReMe/blob/24e4b1f36b2f932d579a819d97a9334714ea466a/integrations/dsh/README.md#L215-L225)

作者将状态诊断与持久工作区区分。

<details>
<summary>查看原文（11行）</summary>

```text
### 8.2 Auto Memory

![ReMe Status Auto Memory](./figures/reme-status-auto-memory.png)

This tab reports active sessions, queued turns, running tasks, queued tasks, and the pipeline from conversation turns through the submission queue to long-term memory. Activity states include **Queued**, **Running**, **Completed**, **Failed**, and **Cancelled**. Activity is process-local diagnostic history; ReMe workspace files remain the durable source of truth.

### 8.3 Memory Consolidation

![ReMe Status Memory Consolidation](./figures/reme-status-auto-dream.png)

This tab shows the next run, cron schedule, timezone, and current-process result. The flow is **Journal entries → Organize and connect → Personal knowledge base**. **Consolidate Memory Now** manually invokes `auto_dream`, which may call a model and modify workspace files. The completion banner in the screenshot was produced by a real call that added a source link to `digest/wiki/project-aurora.md`.
```

</details>

#### 缺口

- 未测业务记忆准确率、服务或模型成本以及退出时间
  **影响**：只支持有受管前提的观察判断
  **进一步探讨**：在不引入真实资料的条件下记录检索、复核、模型流量和退出三层状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
