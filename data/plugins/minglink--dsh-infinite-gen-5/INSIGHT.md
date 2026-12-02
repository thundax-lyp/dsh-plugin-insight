# 无限五代（IG5）

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[793f4b8](https://github.com/Minglink/dsh-infinite-gen-5/tree/793f4b8965fcd269a6af56cbef3026bed9c03bbb)

<!-- BEGIN META -->
[![GitHub ★ 4,869](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C869&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Minglink/dsh-infinite-gen-5)
<!-- END META -->

> **功能**：将本地分析结果和经批准的双数据库标注交接呈现在 DSH 会话。

> **亮点**：能把人工对照转为有两端身份、前后值和摘要的交接计划，见 [Q01](#research-q01)。

> **主要限制**：两库更新不原子，发生中断时要再核对目的库。新版托管调用的回执不能证明每条变更持久化，见 [Q03](#research-q03)。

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
  - [Q01 · 什么授权标注任务值得使用配对审阅？](#detail-section-11)
  - [Q02 · 宿主怎样要求批准并发现计划过期？](#detail-section-12)
  - [Q03 · 出现中断或回执失败以后能确认哪些状态？](#detail-section-13)
  - [Q04 · 什么证据能让维护者从人工转向有限采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者在两个本地授权数据库重复复核同一自有样本的函数标签和解释注释。

在两套已有本地分析工具中对照源和目的数据库，独立保存快照，手工复核并作交接记录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 交接审阅 | 核对数据库标签或注释 | 两端同源、需批准和快照 | 
 | 有条件的回执 | 验证操作状态 | 与目的库耐久性分别核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 相容 DSH、工具与投影接口 | 启动 | 挂载工具 | 会话入口不可用 | 
 | 审批服务 | 需批准操作 | 确认一次授权 | 拒绝发起 | 
 | 两端匹配的本地分析环境与副本 | 交接 | 提供相同样本的证据 | 身份无法核对或引擎失败 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 维护者保留两套独立快照 | 以自有测试材料约束范围 | 
 | 审阅 | 在本地核对同源和标注计划 | 目标身份、前后记录一致 | 
 | 异常 | 停止继续更新，由维护者重查目的库 | 状态尚未确认时保留旧快照 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主与引擎、本地副本 | 核对版本和范围 | 实际环境准备未知 | 
 | 持续 | 计划与会话文件 | 审阅差异与批准范围 | 重复频率未知 | 
 | 失败 | 快照与审计文件 | 分条复核可能已提交数据 | 没有证明自动回滚 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 交接计划 | 列出变更证据 | 业务节时 | 
 | 审批 | 一次批准与拒绝支路 | 实际客户端覆盖与运行隔离 | 
 | 恢复 | 失败回执提示状态 | 逐条耐久和跨引擎原子性 |

> **思考**：两库更新不原子，发生中断时要再核对目的库。新版托管调用的回执不能证明每条变更持久化，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：能把人工对照转为有两端身份、前后值和摘要的交接计划，见 [Q01](#research-q01)。

计划、一次审批、目的库执行和托管回执是不同边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

两库更新不原子，发生中断时要再核对目的库。新版托管调用的回执不能证明每条变更持久化，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察批准、会话和回执在真实受限宿主的行为。[Q04](#research-q04) 后续仅考虑有独立快照的内部注释交接，任何不确定状态都改由维护者手工复核。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查当前版本的宿主接线、审批及非原子边界，未核实实际隔离、引擎和失败恢复。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、integration_tools.js、package.json、source/approval_gate.js、source/delegation_execution.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只读固定挂载、计划状态、保护分支和审计，限授权注释交接。
- 下一步：在获授权的隔离环境以自有样本比较人工核对与计划证据。

**分析版本**

- **仓库**：[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)
- **版本号**：1.4.0（[固定提交 793f4b8](https://github.com/Minglink/dsh-infinite-gen-5/tree/793f4b8965fcd269a6af56cbef3026bed9c03bbb)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较仅有批结果和逐条持久化回执时，故障后需重新人工核对的条目数，见 [Q04](#research-q04)。

在获授权的隔离环境以自有样本比较人工核对与计划证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 134 | 8005 | — | — | 266283 |
| .js | source | 186 | 36818 | 34578 | 1134 | — |
| .mjs | source | 311 | 47478 | 43668 | 2029 | — |
| .mjs | example | 36 | 3301 | 2866 | 483 | — |

</details>

**活跃度**

[![Issue 未关闭 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=33&color=737b86&logo=github)](https://github.com/Minglink/dsh-infinite-gen-5/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/Minglink/dsh-infinite-gen-5/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Minglink/dsh-infinite-gen-5/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：获授权的内部维护者何时可凭可核对的计划交接少量项目注释？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么授权标注任务值得使用配对审阅？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

限重复复核同一自有样本的少量标签与注释。传统交接需人工确认两端位置并抄写前后值。当前计划仅列变化行，保留两端证据和计划摘要，让维护者可审阅目标库是否符合预期。不同样本、类型系统差异或证据不足的匹配应继续人工处理。这里只考察内部标注交接。

#### 证据与依据

**依据 1 · 源码核查**：[integration_tools.js:149-175](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/integration_tools.js#L149-L175)

计划构建与可回看双端差异。

<details>
<summary>查看原文（27行）</summary>

```text
          const rows = [], selected = new Set();
          for (const selection of args.selections) {
            if (!Object.hasOwn(fields, selection.kind)) throw new Error('Unsupported change kind');
            const size = selection.kind === 'patch' ? selection.size : 1;
            if (!Number.isSafeInteger(size) || size < 1 || size > 4096) throw new Error('Patch size must be 1..4096 bytes');
            const sourceEA = mapped(source, selection.rva, size), destinationEA = mapped(destination, selection.rva, size);
            const key = selection.kind + ':' + destinationEA;
            if (selected.has(key)) throw new Error('Duplicate changeset selection');
            if (selection.kind === 'patch' && rows.some((row) => row.kind === 'patch'
              && BigInt(destinationEA) < BigInt(row.destinationEA) + BigInt(row.size)
              && BigInt(row.destinationEA) < BigInt(destinationEA) + BigInt(size))) throw new Error('Overlapping patch selections are not supported');
            selected.add(key);
            const [left, right] = await Promise.all([
              mgr.rpc(source, 'inspect', { ea: sourceEA, size }), mgr.rpc(destination, 'inspect', { ea: destinationEA, size }),
            ]);
            const field = fields[selection.kind];
            const before = right[field] || '', after = left[field] || '';
            if (selection.kind === 'rename' && !after) throw new Error('Source address has no name to copy');
            if (selection.kind === 'patch' && (before.length !== size * 2 || after.length !== size * 2)) throw new Error('Incomplete byte evidence');
            if (before !== after) rows.push({ kind: selection.kind, rva: selection.rva, sourceEA, destinationEA, size, before, after });
          }
          verify(source, context.source); verify(destination, context.destination);
          const plan = { schema: 1, id: randomUUID(), target: path.resolve(args.target), createdAt: new Date().toISOString(), ...context, rows };
          const planDigest = digest(plan);
          fs.mkdirSync(directory, { recursive: true });
          fs.writeFileSync(filename(plan.id), JSON.stringify({ plan, digest: planDigest }, null, 2), { flag: 'wx' });
          return { action: 'preview', plan_id: plan.id, plan_digest: planDigest, ...plan, _ig5: context.destination, note: 'Review all rows before applying. Names and comments do not imply matching data types.' };
```

</details>

**依据 2 · 源码核查**：[package.json:196-214](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/package.json#L196-L214)

宿主版本与 Web 声明。

<details>
<summary>查看原文（19行）</summary>

```text
  "dsh": {
    "id": "dsh-infinite-gen-5",
    "name": "无限五代",
    "version": "1.4.0",
    "repo": "Minglink/dsh-infinite-gen-5",
    "permissions": "子进程(python worker)、文件写(artifacts)、会话投影、客户端侧栏 tab、显式范围的本地代理与网络请求（审批）",
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true
    }
  },
  "engines": {
    "dsh": ">=0.2.0-rc.1 <0.3.0-0"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.0-rc.1 <0.3.0-0"
```

</details>

#### 缺口

- 真实重复交接频率未知
  **影响**：无法证明节时
  **进一步探讨**：拿内部同一玩具样本比较人工交接

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主怎样要求批准并发现计划过期？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

宿主挂载投影和工具定义并装审批钩子。审批门对受管操作要求活跃 Agent 和宿主服务，不能确认一次批准时拒绝，取消单独返回。两端进入锁后重查参与身份、计划状态和当前内容，任一不一致先停止，使预览不能作为以后任意写入的许可。约束范围是这一宿主及其数据库会话，其他程序如何持有数据库需要独立核查。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1254-1279](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/index.js#L1254-L1279)

宿主服务及管理器。

<details>
<summary>查看原文（26行）</summary>

```text
export const name = PLUGIN_ID;
export const inject = ['tools', 'sessionProjections'];

export function apply(ctx, config = {}) {
  const cfg = resolveConfig(config);
  diagAppend(cfg, `host: implementation=${IMPLEMENTATION_REVISION} module=${fileURLToPath(import.meta.url)}`);
  const mgr = new WorkerManager(cfg);
  // AnalysisArtifacts is installed by defineAnalysisTools later in registration.
  let failureRecords, capabilityAcceptance, rootInvestigations;
  Object.defineProperties(mgr, {
    failures: { get: () => failureRecords ||= new FailureRecords({ root: cfg.projectRoot, artifacts: mgr.analysis.artifacts }) },
    capabilityAcceptance: { get: () => capabilityAcceptance ||= new CapabilityAcceptance({ root: cfg.projectRoot, artifacts: mgr.analysis.artifacts, cfg }) },
    rootInvestigations: {
      get: () => rootInvestigations ||= new RootInvestigationStore({ projectRoot: cfg.projectRoot }),
      set: (value) => { rootInvestigations = value; },
      configurable: true,
    },
  });
  mgr.coordination = installDelegationControl(ctx, cfg);
  mgr.memory = installLcmBridge(ctx, cfg);
  const autonomyHost = installAutonomyHost(ctx, { cfg, getManager: () => mgr });
  mgr.autonomyHost = autonomyHost;
  ctx.effect(() => () => {
    autonomyHost.dispose();
    mgr.memory.dispose();
  });
```

</details>

**依据 2 · 源码核查**：[index.js:1280-1294](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/index.js#L1280-L1294)

审批、路由和工具定义入口。

<details>
<summary>查看原文（15行）</summary>

```text
  installDiagRoute(ctx, cfg);
  installJobsRoute(ctx, mgr, cfg);
  installDataRoute(ctx, mgr, cfg);
  installApprovalGate(ctx, cfg, {
    beforePreExecute: autonomyHost.beforePreExecute,
    isAuthorizedOwnerCleanup: (exec) => {
      const { cleanArgs } = parseAndStripResearch(exec?.arguments);
      return mgr.coordination.hasActiveOwnerCleanup(exec?.agent, exec?.name, cleanArgs, {
        allowLocalFallback: exec?.agent?.session === undefined,
      });
    },
  });

  ctx.effect(() => {
    const definitions = defineIg5Tools(ctx, mgr, cfg).map((definition) => {
```

</details>

**依据 3 · 源码核查**：[source/approval_gate.js:90-105](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/source/approval_gate.js#L90-L105)

审批服务缺失、取消、非一次批准均不继续。

<details>
<summary>查看原文（16行）</summary>

```text
    let approval;
    try { approval = ctx.get('approval'); } catch { /* uncomposed host */ }
    if (!exec?.agent || typeof approval?.request !== 'function')
      return { kind: 'deny', reason: `IG5 ${exec.name} requires an active agent and an available approval service.` };
    let outcome;
    try {
      outcome = await approval.request({ agent: exec.agent, toolName: exec.name,
        callId: exec.callId, ...request, signal: approvalSignal });
    } catch {
      if (approvalSignal?.aborted) return { kind: 'cancel' };
      return { kind: 'deny', reason: `IG5 ${exec.name} approval could not be confirmed; operation was not dispatched.` };
    }
    if (approvalSignal?.aborted || outcome === 'cancelled') return { kind: 'cancel' };
    if (outcome !== 'allowed-once')
      return { kind: 'deny', reason: `IG5 ${exec.name} approval was ${outcome === 'rejected' ? 'rejected' : 'unavailable'}; operation was not dispatched.` };
    return next();
```

</details>

**依据 4 · 源码核查**：[integration_tools.js:177-201](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/integration_tools.js#L177-L201)

计划摘要及锁内内容检查。

<details>
<summary>查看原文（25行）</summary>

```text
        if (args.action !== 'apply') throw new Error('action must be preview or apply');
        const file = filename(args.plan_id);
        const record = JSON.parse(fs.readFileSync(file, 'utf8'));
        const { plan } = record;
        if (record.applied || record.attempted) throw new Error('This changeset has already been attempted; create a fresh preview');
        if (digest(plan) !== record.digest || args.plan_digest !== record.digest) throw new Error('Changeset digest does not match the reviewed preview');
        if (path.resolve(args.target).toLowerCase() !== plan.target.toLowerCase()) throw new Error('Changeset target mismatch');
        const source = opened(mgr, args.target, plan.source.engine);
        const destination = opened(mgr, args.target, plan.destination.engine);
        const apply = async () => {
          mgr.checkCancelled?.();
          // Another call may have consumed this file while this request waited.
          const latest = JSON.parse(fs.readFileSync(file, 'utf8'));
          if (latest.attempted || latest.applied) throw new Error('This changeset has already been attempted; create a fresh preview');
          verify(source, plan.source); verify(destination, plan.destination);
          // Recheck every row before the first mutation, including overlapping byte ranges.
          for (const row of plan.rows) {
            const [left, right] = await Promise.all([mgr.rpc(source, 'inspect', { ea: row.sourceEA, size: row.size }),
              mgr.rpc(destination, 'inspect', { ea: row.destinationEA, size: row.size })]);
            if ((left[fields[row.kind]] || '') !== row.after || (right[fields[row.kind]] || '') !== row.before) throw new Error('Changeset before/after evidence changed');
          }
          mgr.checkCancelled?.();
          verify(source, plan.source); verify(destination, plan.destination);
          record.attempted = new Date().toISOString();
          fs.writeFileSync(file, JSON.stringify(record, null, 2));
```

</details>

**依据 5 · 源码核查**：[integration_tools.js:224-229](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/integration_tools.js#L224-L229)

两库会话锁。

```text
          return { ok: !error, action: 'apply', plan_id: plan.id, applied, remaining: plan.rows.slice(applied.length),
            error, failed, destination: mgr.evidence(destination), _ig5: mgr.evidence(destination), atomic: false,
            note: 'Remaining rows are unconfirmed, not necessarily unchanged. A failed primitive may have committed; inspect failed.committed/saved/recoveryRequired and recover the destination before generating another plan.' };
        };
        // Both participating databases are locked, so another approved tool cannot mutate a source halfway through the plan.
        return mgr.withSessions([source, destination], apply);
```

#### 缺口

- 真实画面与宿主服务组合未验收
  **影响**：不能只看插件设置断言授权有效
  **进一步探讨**：在隔离自有库确认拒绝和取消均不写入

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 出现中断或回执失败以后能确认哪些状态？

**研究主题**：缺陷与关键质疑、效果与总成本

#### 完整回答

计划执行前记一次 attempted，逐条结果到末尾再结成整批报告。错误可留下部分变更，失败回执也可提示执行前后状态不明。新版托管执行组件在绑定研究时另存操作回执；回执写失败时明确提示已有执行，属于操作级记录，不能据此证明数据库逐条原子提交。保留副本，由有授权的维护者重查目的库已确认及待确认行，恢复预算取决于实际环境。

#### 证据与依据

**依据 1 · 源码核查**：[integration_tools.js:198-229](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/integration_tools.js#L198-L229)

标记尝试，返回部分结果及非原子边界。

<details>
<summary>查看原文（32行）</summary>

```text
          mgr.checkCancelled?.();
          verify(source, plan.source); verify(destination, plan.destination);
          record.attempted = new Date().toISOString();
          fs.writeFileSync(file, JSON.stringify(record, null, 2));
          const applied = [];
          let error, failed;
          for (const row of plan.rows) {
            try {
              mgr.checkCancelled?.();
              const params = row.kind === 'rename' ? { ea: row.destinationEA, new_name: row.after }
                : row.kind === 'comment' ? { ea: row.destinationEA, text: row.after }
                  : { ea: row.destinationEA, hex: row.after, expected: row.before };
              const result = await mgr.rpc(destination, row.kind, params);
              if (result?.ok === false) throw new Error(result.error || 'Engine rejected the change');
              applied.push({ ...row, result });
            } catch (failure) {
              error = failure.message;
              failed = { row };
              for (const field of ['code', 'committed', 'saved', 'recoveryRequired', 'stage', 'journalId', 'revision', 'durableRevision']) {
                if (failure[field] !== undefined) failed[field] = failure[field];
              }
              break;
            }
          }
          record.applied = applied; record.error = error; record.failed = failed; record.finishedAt = new Date().toISOString();
          fs.writeFileSync(file, JSON.stringify(record, null, 2));
          return { ok: !error, action: 'apply', plan_id: plan.id, applied, remaining: plan.rows.slice(applied.length),
            error, failed, destination: mgr.evidence(destination), _ig5: mgr.evidence(destination), atomic: false,
            note: 'Remaining rows are unconfirmed, not necessarily unchanged. A failed primitive may have committed; inspect failed.committed/saved/recoveryRequired and recover the destination before generating another plan.' };
        };
        // Both participating databases are locked, so another approved tool cannot mutate a source halfway through the plan.
        return mgr.withSessions([source, destination], apply);
```

</details>

**依据 2 · 源码核查**：[source/delegation_execution.js:333-347](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/source/delegation_execution.js#L333-L347)

托管调用入口与分支。

<details>
<summary>查看原文（15行）</summary>

```text
export async function runManagedToolExecution({ mgr, toolName, rawArgs, execution, runCore }) {
  const { research, cleanArgs } = parseAndStripResearch(rawArgs);
  if (toolName === 'ig5_doctor' && cleanArgs?.operation === 'session' && !research) {
    return jsonToolOutput(mgr.coordination.diagnose(execution?.agent, cleanArgs));
  }
  const classification = classifyManagedResourceCall(toolName, cleanArgs);
  assertResearchModeAllowed(toolName, cleanArgs, research, classification);

  const hasHostSession = execution?.agent?.session !== undefined;
  const shouldManage = Boolean(hasHostSession || research);
  const coordOptions = { allowLocalFallback: !hasHostSession && Boolean(research) };

  if (!shouldManage) {
    if (execution?.signal?.aborted) throw new Error('IG5 operation cancelled');
    return runCore(cleanArgs, execution?.signal);
```

</details>

**依据 3 · 源码核查**：[source/delegation_execution.js:461-491](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/source/delegation_execution.js#L461-L491)

研究绑定的实际回执条件与执行后保存失败。

<details>
<summary>查看原文（31行）</summary>

```text
  // Persist receipt artifact whenever research is bound OR requestKey deduplication was requested.
  const persistReceipt = Boolean(research);
  let savedReport = null;
  let linkStatus = research ? 'receipt-pending' : 'not-applicable';
  if (persistReceipt) {
    try {
      savedReport = saveOperationReceipt(mgr, {
        operation: dispatched,
        toolName,
        cleanArgs,
        argsDigest,
        research,
        outcome,
        output,
        error: execError,
        runtimeIdentity,
        observedMetrics,
        dispatchBinding,
      });
    } catch (receiptError) {
      mgr.coordination.completeOperation(execution?.agent, dispatched.slotKey, {
        outcome,
        errorCode: execError?.code || receiptError.code || 'RECEIPT_PERSISTENCE_FAILED',
        reportRef: null,
        runtimeIdentity,
        researchLinkStatus: 'receipt-save-failed',
      }, coordOptions);
      fail('RECEIPT_PERSISTENCE_FAILED', `Tool executed (${outcome}), but receipt artifact persistence failed: ${receiptError.message}`, {
        operationId: dispatched.operationId,
        executedBeforeFailure: true,
      });
```

</details>

#### 缺口

- 实际宿主中断时的文件和库状态未知
  **影响**：可能必须人工重查或恢复快照
  **进一步探讨**：在获授权测试环境记录安全的中断验收条件

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么证据能让维护者从人工转向有限采用？

**研究主题**：新假设与验证、采用判断

#### 完整回答

先确认授权样本的两个快照、相容的本地引擎、审批界面和可复核证据。比较手工标签交接与计划核对的时间、错漏和需重查范围。假设逐条耐久结果比现有整批信息更好缩小未知范围，当前操作级记录和整批结果仅给对照基础。用途局限在注释及审查，出现疑义保留原件并走人工复核。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:133-155](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/package.json#L133-L155)

声明包含审批与本地引擎相关检查，未运行。

<details>
<summary>查看原文（23行）</summary>

```text
    "test:attachment-leases": "node scripts/test_attachment_leases.mjs",
    "test:audit-history": "node scripts/test_audit_history.mjs",
    "test:patch-export-scope": "node scripts/test_patch_export_scope.mjs",
    "test:history-maintenance": "node scripts/test_history_maintenance.mjs",
    "test:x64dbg-features": "node scripts/test_x64dbg_features.mjs",
    "test:semantic-diff": "node scripts/test_semantic_diff.mjs",
    "test:host-reliability": "node scripts/test_host_reliability.mjs",
    "test:debug-reliability": "node scripts/test_debug_host_queue.mjs && node scripts/test_debug_reliability.mjs",
    "test:patch-runtime": "node scripts/test_patch_runtime.mjs",
    "test:projects": "node scripts/test_project_store.mjs && node scripts/test_address_ref.mjs",
    "test:engines": "node scripts/test_engine_integration.mjs",
    "test:runtime-bundle": "node scripts/test_runtime_bundle.mjs",
    "test:reverse-runtime": "node scripts/test_reverse_runtime.mjs",
    "test:reverse-provider": "node scripts/test_reverse_provider.mjs",
    "test:script-api": "python -B scripts/test_ghidra_script_api.py",
    "test:bundled-microcode": "python -B scripts/test_ghidra_microcode_analysis.py",
    "test:self-contained": "node scripts/test_self_contained.mjs",
    "test:public-tools": "node scripts/test_public_tool_catalog.mjs",
    "test:host-sdk": "node scripts/test_host_sdk.mjs",
    "test:kernel": "node scripts/test_kernel_runtime.mjs",
    "test:kernel-jobs": "node scripts/test_kernel_jobs.mjs",
    "test:json-output": "node scripts/test_json_output.mjs",
    "test:approval-gate": "node scripts/test_approval_gate.mjs",
```

</details>

**依据 2 · 源码核查**：[integration_tools.js:212-229](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/integration_tools.js#L212-L229)

已知失败边界与人工核对动机。

<details>
<summary>查看原文（18行）</summary>

```text
              applied.push({ ...row, result });
            } catch (failure) {
              error = failure.message;
              failed = { row };
              for (const field of ['code', 'committed', 'saved', 'recoveryRequired', 'stage', 'journalId', 'revision', 'durableRevision']) {
                if (failure[field] !== undefined) failed[field] = failure[field];
              }
              break;
            }
          }
          record.applied = applied; record.error = error; record.failed = failed; record.finishedAt = new Date().toISOString();
          fs.writeFileSync(file, JSON.stringify(record, null, 2));
          return { ok: !error, action: 'apply', plan_id: plan.id, applied, remaining: plan.rows.slice(applied.length),
            error, failed, destination: mgr.evidence(destination), _ig5: mgr.evidence(destination), atomic: false,
            note: 'Remaining rows are unconfirmed, not necessarily unchanged. A failed primitive may have committed; inspect failed.committed/saved/recoveryRequired and recover the destination before generating another plan.' };
        };
        // Both participating databases are locked, so another approved tool cannot mutate a source halfway through the plan.
        return mgr.withSessions([source, destination], apply);
```

</details>

**依据 3 · 源码核查**：[source/delegation_execution.js:480-491](https://github.com/Minglink/dsh-infinite-gen-5/blob/793f4b8965fcd269a6af56cbef3026bed9c03bbb/source/delegation_execution.js#L480-L491)

回执落盘失败明确区分实际执行。

<details>
<summary>查看原文（12行）</summary>

```text
    } catch (receiptError) {
      mgr.coordination.completeOperation(execution?.agent, dispatched.slotKey, {
        outcome,
        errorCode: execError?.code || receiptError.code || 'RECEIPT_PERSISTENCE_FAILED',
        reportRef: null,
        runtimeIdentity,
        researchLinkStatus: 'receipt-save-failed',
      }, coordOptions);
      fail('RECEIPT_PERSISTENCE_FAILED', `Tool executed (${outcome}), but receipt artifact persistence failed: ${receiptError.message}`, {
        operationId: dispatched.operationId,
        executedBeforeFailure: true,
      });
```

</details>

#### 缺口

- 真实宿主未执行
  **影响**：目前只观察
  **进一步探讨**：验证已批准与拒绝两路，按人为允许的范围记录错漏

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
