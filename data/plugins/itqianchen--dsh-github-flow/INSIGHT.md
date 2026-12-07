# GitHub Flow

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[cbdebe4](https://github.com/ItQianChen/dsh-github-flow/tree/cbdebe45380517718486ee704b475f889613f552)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ItQianChen/dsh-github-flow) [![npm 30d 2,966](https://img.shields.io/static/v1?label=npm+30d&message=2%2C966&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github-flow) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-github-flow)
<!-- END META -->

> **功能**：Host 组合 GitHub 查询、工具档位与 Web 侧栏，让会话获得结构化资料。

> **亮点**：维护者原先切到 PR 页面、检查与规则页面汇总。[Q01](#research-q01)

> **主要限制**：Host 在注册前按 toolset 和 read_only 筛选；Web 路由按需注入，CLI 也能有工具。[Q02](#research-q02)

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
  - [Q01 · 只读 PR 审阅包可代替哪些手工步骤？](#detail-section-11)
  - [Q02 · 没有图形审核能力或工具被过滤时怎样保持只读边界？](#detail-section-12)
  - [Q03 · 合并查询是否值得日常采用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复审 PR 的工程人员要汇集差异、检查和仓库规则，遗漏文件会使审阅结论失真。

在 GitHub 页面或原生 gh 逐项查看状态、差异与仓库规则，再写本地草稿。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 只读汇集审阅资料 | 对应工具档位与授权 |
| 界面 | 展示状态 | 兼容 Host |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Host 组合 GitHub 查询、工具档位与 Web 侧栏，让会话获得结构化资料。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 在 GitHub 页面或原生 gh 逐项查看状态、差异与仓库规则，再写本地草稿。 | 确认原状态 |
| 检查代表路径 | 频繁审 PR 的开发者可用合成资料核统一回执。 | 实际读取 PR 资料。 |
| 对照和恢复 | 对两个合成 PR 比对每个文件范围和人工基线。 | 不能承诺全面审阅或节省时间。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 只读 fixture 和兼容 DSH | 核证据来源 | 时间未知 |
| 持续 | 差异预算和权限 | 补人工漏项 | 用量未知 |
| 恢复 | 官方页面及草稿 | 逐项复查 | 时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 维护者原先切到 PR 页面、检查与规则页面汇总。 | 不能承诺全面审阅或节省时间。 |
| 假设目标 | 未验证假设：统一资料包能减少反复切页面。 | 没有不同体积 PR 的耗时和遗漏误差。 |

> **思考**：Host 在注册前按 toolset 和 read_only 筛选；Web 路由按需注入，CLI 也能有工具。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：维护者原先切到 PR 页面、检查与规则页面汇总。[Q01](#research-q01)

工具档位与 Web 依赖。 Host 在注册前按 toolset 和 read_only 筛选；Web 路由按需注入，CLI 也能有工具。

<a id="detail-section-5"></a>

### 1.4 主要限制

Host 在注册前按 toolset 和 read_only 筛选；Web 路由按需注入，CLI 也能有工具。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

频繁审 PR 的开发者可用合成资料核统一回执。相比逐项打开页面，它集中差异、检查和限制。材料被裁剪或权限不清时回原生只读流程。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/main.ts、src/client.ts、src/tools/task.ts、src/approval-gate.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源，未读实际 GitHub 数据，未执行网络、审核或写回。
- 下一步：对两个合成 PR 比对每个文件范围和人工基线。

**分析版本**

- **仓库**：[ItQianChen/dsh-github-flow](https://github.com/ItQianChen/dsh-github-flow)
- **版本号**：0.8.0（[固定提交 cbdebe4](https://github.com/ItQianChen/dsh-github-flow/tree/cbdebe45380517718486ee704b475f889613f552)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：统一资料包能减少反复切页面。[Q03](#research-q03)

对两个合成 PR 比对每个文件范围和人工基线。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 1884 | — | — | 42713 |
| .js | source | 102 | 43140 | 35609 | 7502 | — |
| .mjs | source | 8 | 1824 | 1395 | 233 | — |
| .ts | source | 102 | 38880 | 29531 | 7161 | — |
| .mjs | test | 60 | 19456 | 14913 | 2907 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ItQianChen/dsh-github-flow/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/ItQianChen/dsh-github-flow/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/ItQianChen/dsh-github-flow/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护人员能否在 DSH 完成一份只读 PR 审阅材料，明确被裁剪内容和人工发布边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 只读 PR 审阅包可代替哪些手工步骤？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护者原先切到 PR 页面、检查与规则页面汇总。实际 review_pr 入口提供 PR、差异、检查和判据资料，工具按预算裁剪。合格结果是在假 PR 给出正确的检查状态与可追溯文件，并明确标出未纳入的文件。资料完整度仍要人工检查。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/cordis.patch.yml#L1-L3)

挂载 Host 插件。

```text
- insert:
    - id: github-flow
      name: dsh-github-flow
```

**依据 2 · 源码核查**：[src/main.ts:388-415](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/main.ts#L388-L415)

过滤后的工具注册和 Web 路由。

<details>
<summary>查看原文（28行）</summary>

```text
    createTaskTool(executor),
  ];
  const tier = applyTier(allTools as any, { toolsets: plain.toolsets, read_only: plain.read_only });
  if (tier.dropped.length > 0) {
    // 不静默：档位/只读模式剪掉的工具要能从日志里看到，否则"模型看不见某工具"无法排查
    console.log(`[dsh-github-flow] 按档位配置未注册 ${tier.dropped.length} 个工具：${tier.dropped.join(', ')}`);
  }
  // 闸门已在各工具工厂内部经 wrapWithGate 生效，这里只做档位过滤后的注册。
  for (const tool of tier.kept) tools.register(tool as any);

  // 5. 注册面向 Client 端的 WebServer HTTP 路由
  // 同样用 ctx.inject 等待 webServer（理由同第 3 步）。
  // 关键：绝不能在外层 `ctx.get('webServer')` 之后又让 routes 内部去读 `ctx.webServer`——
  // 未 inject 时那个属性读会抛 `cannot get property "webServer" without inject`，
  // 让 CLI/TUI profile 从「PENDING」变成「加载失败」。
  // 这里把 webServer 显式作为末位参数传下去，routes 内部不再做属性读回退。
  ctx.inject(['webServer'], (c) => {
    registerApiRoutes(
      c,
      executor,
      plain.cacheTtlMs || 15_000,
      updateChecker,
      upgradeManager,
      proxyManager,
      c.get('webServer'),
      // 操作记录存储：与上方 tools/result 切面是**同一个实例**
      auditStore
    );
```

</details>

**依据 3 · 源码核查**：[src/client.ts:2243-2256](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/client.ts#L2243-L2256)

实际右侧栏按钮和面板。

<details>
<summary>查看原文（14行）</summary>

```text
      if (ctx.sidebarRightTabs && typeof ctx.sidebarRightTabs.register === "function") {
        ctx.effect(() => {
          return ctx.sidebarRightTabs.register({
            id: "dsh-github-flow",
            kind: "github",
            priority: "plugin",
            title: () => "GitHub 仓库",
            guide: [
              {
                id: "workspace.github",
                commandId: "workspace.github",
                order: 40,
                title: () => "GitHub 仓库",
                description: () => "查看与操作当前工作区目录下的 GitHub 仓库（由 dsh-github-flow 插件提供）",
```

</details>

**依据 4 · 源码核查**：[src/tools/task.ts:75-109](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/tools/task.ts#L75-L109)

只读动作与裁剪合同。

<details>
<summary>查看原文（35行）</summary>

```text
      '任务级原语：一次调用完成「审一个 PR」「诊断一次 CI 失败」「准备一次发版」三件事，返回已裁剪、可直接执行的结构化结论（summary + facts + nextActions + cost）。默认只读；只有 review_pr 在 write:true 且 confirm:true 时才写回行级评注。需要细粒度控制时请改用对应的原子工具（github_pr / github_run / github_release）。',
    parameters: {
      type: 'object',
      properties: {
        action: {
          type: 'string',
          enum: ['review_pr', 'diagnose_ci', 'prepare_release'],
          description:
            '任务类型。review_pr=读 PR 元数据/diff/CI/仓库规则并给出审阅上下文包（可选写回行级评注）；diagnose_ci=定位失败 job/step 并萃取日志锚点；prepare_release=按 Conventional Commits 推导版本并生成 notes 草稿（只准备，不发版）。',
        },
        pr_number: {
          type: 'number',
          description: 'PR 编号（review_pr 必填；diagnose_ci 可选，给了就取该 PR 的失败 run）。',
        },
        run_id: {
          type: 'number',
          description: 'Actions run id（diagnose_ci 使用；与 pr_number 二选一，同时给时以 run_id 为准）。',
        },
        repo: {
          type: 'string',
          description: '目标仓库 [owner/repo]，留空自动识别当前本地 Git 仓库。',
        },
        focus: {
          type: 'string',
          enum: ['security', 'correctness', 'perf', 'style'],
          description: 'review_pr 的审阅侧重，仅影响 summary 的提示语与 nextActions，不改变取数。',
        },
        budget_chars: {
          type: 'number',
          description: 'review_pr 的 diff 预算（字符，默认 24000）。超出预算的文件只保留元信息并计入 truncated。',
        },
        write: {
          type: 'boolean',
          description: 'review_pr：是否真的写回 review（默认 false=只读）。为 true 时必须同时传 confirm: true。',
        },
```

</details>

**依据 5 · 源码核查**：[src/tools/task.ts:183-225](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/tools/task.ts#L183-L225)

实际读取 PR 资料。

<details>
<summary>查看原文（43行）</summary>

```text
      // ---------------------------------------------------------------- review_pr
      if (args.action === 'review_pr') {
        const prNumber = Number(args.pr_number);
        if (!prNumber || !Number.isInteger(prNumber) || prNumber <= 0) {
          throw new Error('review_pr 需要有效的 pr_number（正整数）');
        }
        const budget = typeof args.budget_chars === 'number' && args.budget_chars > 0 ? args.budget_chars : 24_000;

        // 一次拿齐元数据 + diff + 既有行级评论（getPrDetail 内部 3 路并发）
        const detail = await executor.getPrDetail(cwd, prNumber, repoTarget);
        if (!detail.ok || !detail.data) throw new Error(detail.error || `读取 PR #${prNumber} 失败`);
        const d = detail.data;

        const checksRes = await executor.run<any[]>(
          ['pr', 'checks', String(prNumber), ...repoArgs, '--json', 'name,state,bucket,link'],
          { ...runOpts, timeoutMs: 15_000 }
        );
        // checks 失败不算致命：有的仓库没有 check，或 token 无 checks 读权限
        const checks = summarizeChecks(checksRes.ok && Array.isArray(checksRes.data) ? checksRes.data : []);

        const rules = readReviewRules(cwd, d.files.map((f) => f.path));
        const allFiles = d.files.map((f) => ({
          path: f.path,
          additions: f.additions,
          deletions: f.deletions,
          patch: d.fileDiffs?.[f.path],
        }));

        /*
         * 预算口径 = **整包**，不是「只算 diff」。
         *
         * 为什么：原语的存在意义是「别把上下文撑爆」，如果只约束 diff 而让
         * summary/facts/nextActions 的固定开销把总量顶到预算之上，那这条约束就是假的
         * （实测 61 文件 PR：diff 按 24K 选完，整包 28.8K，反而超了 4.8K）。
         * 所以先按预算选一次，量出整包体积；超了就按超出量回缩再选一次（一次收敛即可）。
         */
        const buildEnvelope = (budgetUsed: number) => {
          const budgeted = selectFilesByBudget(allFiles, budgetUsed);
          const truncatedFields: string[] = [];
          if (budgeted.omitted > 0) truncatedFields.push('files[].patch');
          if (d.filesTruncated) truncatedFields.push('files（gh 100 条上限）');
          if (d.diffTruncated) truncatedFields.push('fileDiffs（输出阈值）');

```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 没有图形审核能力或工具被过滤时怎样保持只读边界？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

Host 在注册前按 toolset 和 read_only 筛选；Web 路由按需注入，CLI 也能有工具。默认 review_pr 只读，写是独立能力，受审批和实际 GitHub 授权；界面是否显示不能当权限依据。采用范围固定只读、合成数据和本地草稿，不连接外部仓库。

#### 证据与依据

**依据 1 · 源码核查**：[src/main.ts:390-415](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/main.ts#L390-L415)

工具档位与 Web 依赖。

<details>
<summary>查看原文（26行）</summary>

```text
  const tier = applyTier(allTools as any, { toolsets: plain.toolsets, read_only: plain.read_only });
  if (tier.dropped.length > 0) {
    // 不静默：档位/只读模式剪掉的工具要能从日志里看到，否则"模型看不见某工具"无法排查
    console.log(`[dsh-github-flow] 按档位配置未注册 ${tier.dropped.length} 个工具：${tier.dropped.join(', ')}`);
  }
  // 闸门已在各工具工厂内部经 wrapWithGate 生效，这里只做档位过滤后的注册。
  for (const tool of tier.kept) tools.register(tool as any);

  // 5. 注册面向 Client 端的 WebServer HTTP 路由
  // 同样用 ctx.inject 等待 webServer（理由同第 3 步）。
  // 关键：绝不能在外层 `ctx.get('webServer')` 之后又让 routes 内部去读 `ctx.webServer`——
  // 未 inject 时那个属性读会抛 `cannot get property "webServer" without inject`，
  // 让 CLI/TUI profile 从「PENDING」变成「加载失败」。
  // 这里把 webServer 显式作为末位参数传下去，routes 内部不再做属性读回退。
  ctx.inject(['webServer'], (c) => {
    registerApiRoutes(
      c,
      executor,
      plain.cacheTtlMs || 15_000,
      updateChecker,
      upgradeManager,
      proxyManager,
      c.get('webServer'),
      // 操作记录存储：与上方 tools/result 切面是**同一个实例**
      auditStore
    );
```

</details>

**依据 2 · 源码核查**：[src/tools/task.ts:100-109](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/tools/task.ts#L100-L109)

裁剪和只读默认。

<details>
<summary>查看原文（10行）</summary>

```text
          description: 'review_pr 的审阅侧重，仅影响 summary 的提示语与 nextActions，不改变取数。',
        },
        budget_chars: {
          type: 'number',
          description: 'review_pr 的 diff 预算（字符，默认 24000）。超出预算的文件只保留元信息并计入 truncated。',
        },
        write: {
          type: 'boolean',
          description: 'review_pr：是否真的写回 review（默认 false=只读）。为 true 时必须同时传 confirm: true。',
        },
```

</details>

**依据 3 · 源码核查**：[src/approval-gate.ts:429-448](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/approval-gate.ts#L429-L448)

宿主审批缺失时回工具层。

<details>
<summary>查看原文（20行）</summary>

```text
       *
       * s3 起 `getMode(exec)` 要按调用解析仓库（`resolveExecScope` + 读 `.git/config`），
       * 而 `github_pr list` / `view` 这类**读**调用在任何档位下都不会被问
       * （`destructive` 用闸门表、`all-writes` 用 `classifyWrite`，两者对读 action 都为假）。
       * 先判写再算策略，等于把这份同步 I/O 从"每次 audited 调用"缩小到"每次写调用"。
       */
      if (!isWriteCall(exec)) return forward();
      if (!shouldAsk(exec, deps.getMode(exec))) return forward();

      const approval = deps.getApproval();
      // 没有 approval 服务（纯 CLI / TUI profile）：让工具体的 confirm 闸门接管
      if (!approval || typeof approval.request !== 'function') return forward();

      const policy = resolveEffectivePolicy(approval, exec?.agent);
      if (policy === 'never') return forward();
      if (policy === undefined) {
        // 读不出有效策略时的降级：不判、照常问（绝不把"读不到"当 never，见 resolveEffectivePolicy）
        deps.warn('读不出 approval 策略（会话覆盖与 config.policy 都不可用），本次直接发起审核请求');
      }

```

</details>

#### 缺口

- 没有核对实际 gh 版本、授权作用域和大型差异对资料的完整度。
  **影响**：裁剪的总结可能漏重要文件，不能自动给出审阅通过。
  **进一步探讨**：用只读替身额度很小的验收 PR 核对裁剪和拒绝。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 合并查询是否值得日常采用？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：统一资料包能减少反复切页面。首次准备只读批准的环境与 fixture；持续核调用兼容、批量和截断率；失败回原页面读原档。测每项材料准确率、人工补漏、准备与恢复耗时，无实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/task.ts:75-109](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/tools/task.ts#L75-L109)

工具合同可设计基准。

<details>
<summary>查看原文（35行）</summary>

```text
      '任务级原语：一次调用完成「审一个 PR」「诊断一次 CI 失败」「准备一次发版」三件事，返回已裁剪、可直接执行的结构化结论（summary + facts + nextActions + cost）。默认只读；只有 review_pr 在 write:true 且 confirm:true 时才写回行级评注。需要细粒度控制时请改用对应的原子工具（github_pr / github_run / github_release）。',
    parameters: {
      type: 'object',
      properties: {
        action: {
          type: 'string',
          enum: ['review_pr', 'diagnose_ci', 'prepare_release'],
          description:
            '任务类型。review_pr=读 PR 元数据/diff/CI/仓库规则并给出审阅上下文包（可选写回行级评注）；diagnose_ci=定位失败 job/step 并萃取日志锚点；prepare_release=按 Conventional Commits 推导版本并生成 notes 草稿（只准备，不发版）。',
        },
        pr_number: {
          type: 'number',
          description: 'PR 编号（review_pr 必填；diagnose_ci 可选，给了就取该 PR 的失败 run）。',
        },
        run_id: {
          type: 'number',
          description: 'Actions run id（diagnose_ci 使用；与 pr_number 二选一，同时给时以 run_id 为准）。',
        },
        repo: {
          type: 'string',
          description: '目标仓库 [owner/repo]，留空自动识别当前本地 Git 仓库。',
        },
        focus: {
          type: 'string',
          enum: ['security', 'correctness', 'perf', 'style'],
          description: 'review_pr 的审阅侧重，仅影响 summary 的提示语与 nextActions，不改变取数。',
        },
        budget_chars: {
          type: 'number',
          description: 'review_pr 的 diff 预算（字符，默认 24000）。超出预算的文件只保留元信息并计入 truncated。',
        },
        write: {
          type: 'boolean',
          description: 'review_pr：是否真的写回 review（默认 false=只读）。为 true 时必须同时传 confirm: true。',
        },
```

</details>

**依据 2 · 源码核查**：[src/main.ts:390-405](https://github.com/ItQianChen/dsh-github-flow/blob/cbdebe45380517718486ee704b475f889613f552/src/main.ts#L390-L405)

可以观察配置导致缺能力。

<details>
<summary>查看原文（16行）</summary>

```text
  const tier = applyTier(allTools as any, { toolsets: plain.toolsets, read_only: plain.read_only });
  if (tier.dropped.length > 0) {
    // 不静默：档位/只读模式剪掉的工具要能从日志里看到，否则"模型看不见某工具"无法排查
    console.log(`[dsh-github-flow] 按档位配置未注册 ${tier.dropped.length} 个工具：${tier.dropped.join(', ')}`);
  }
  // 闸门已在各工具工厂内部经 wrapWithGate 生效，这里只做档位过滤后的注册。
  for (const tool of tier.kept) tools.register(tool as any);

  // 5. 注册面向 Client 端的 WebServer HTTP 路由
  // 同样用 ctx.inject 等待 webServer（理由同第 3 步）。
  // 关键：绝不能在外层 `ctx.get('webServer')` 之后又让 routes 内部去读 `ctx.webServer`——
  // 未 inject 时那个属性读会抛 `cannot get property "webServer" without inject`，
  // 让 CLI/TUI profile 从「PENDING」变成「加载失败」。
  // 这里把 webServer 显式作为末位参数传下去，routes 内部不再做属性读回退。
  ctx.inject(['webServer'], (c) => {
    registerApiRoutes(
```

</details>

#### 缺口

- 没有不同体积 PR 的耗时和遗漏误差。
  **影响**：不能承诺全面审阅或节省时间。
  **进一步探讨**：对两个合成 PR 比对每个文件范围和人工基线。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
