# 无限五代 IG5

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[4cacb4f](https://github.com/Minglink/dsh-infinite-gen-5/tree/4cacb4f4b127d3b754609c9b78ed7e913eaf97de)

<!-- BEGIN META -->
[![GitHub ★ 5,065](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C065&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Minglink/dsh-infinite-gen-5)
<!-- END META -->

> **功能**：在 DSH 中提供工作台、会话状态与审批记录视图。

> **亮点**：页面能把审核线索集中起来，并提示部分记录未扫描的情况。[Q02](#research-q02)

> **主要限制**：批准结果不代表交付已完成，空页也可能来自读取失败。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 审批请求是否等于完成？](#detail-section-11)
  - [Q02 · 空列表是否排除历史？](#detail-section-12)
  - [Q03 · 有哪些治理成本？](#detail-section-13)
  - [Q04 · 怎样减少误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：审阅既有记录时需要分清批准、执行和日志完整性。[Q01](#research-q01)

组织只读档案可用于逐项核验。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 历史视图 | 查看审批线索 | 有分页和范围限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主工具和投影服务 | 组件要求 | 呈现状态 | 不足以形成完整凭证 |
| 独立档案 | 审核必需 | 核对结果 | 不作结论 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 保管人确认授权范围 | 只读现有材料 |
| 审核 | 区分错误和缺页 | 逐项核实 |
| 退出 | 审查留存 | 按批准政策归档 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 记录存储 | 权限审查 | 未计量 |
| 持续使用 | 审计归档 | 对照凭证 | 金额未知 |
| 失败恢复 | 独立副本 | 核实缺页 | 工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 历史 | 提示部分读取 | 覆盖完整性 |

> **思考**：批准结果不代表交付已完成，空页也可能来自读取失败。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：页面能把审核线索集中起来，并提示部分记录未扫描的情况。[Q02](#research-q02)

边界标志使不完整结果可辨认，仍需独立复核。

<a id="detail-section-5"></a>

### 1.4 主要限制

批准结果不代表交付已完成，空页也可能来自读取失败。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

不为只读审核安装完整组件，继续使用批准的独立档案。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅核实审计边界，不评估其他能力。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、source/approval_gate.js、client.js、source/audit_history.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅限防御性审计说明。
- 下一步：用静态记录检查误签率。

**分析版本**

- **仓库**：[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)
- **版本号**：1.6.3（[固定提交 4cacb4f](https://github.com/Minglink/dsh-infinite-gen-5/tree/4cacb4f4b127d3b754609c9b78ed7e913eaf97de)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可在审核表单独列出证据完整性，检验错误签收是否减少。[Q04](#research-q04)

用静态记录检查误签率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 145 | 8479 | — | — | 279387 |
| .js | source | 200 | 45132 | 42234 | 1409 | — |
| .mjs | source | 329 | 51826 | 47453 | 2329 | — |
| .mjs | example | 36 | 3301 | 2866 | 483 | — |

</details>

**活跃度**

[![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/Minglink/dsh-infinite-gen-5/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Minglink/dsh-infinite-gen-5/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查组织能否用既有审批记录代替独立审计。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 审批请求是否等于完成？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

审核人员梳理已有内部记录时，需要区分提出申请、用户批准和操作完成。宿主安装审批处理并登记会话投影。进入审批请求分支后，缺少所需服务会拒绝，取消与无法确认也有各自响应。网页可读会话投影，但活动统计没有代替独立交付凭证的依据。相比翻阅零散对话，集中查看能帮助定位记录，不能仅凭页面状态签发完成结论。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-8](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/cordis.patch.yml#L7-L8)

挂载身份。

```text
    - id: dsh-infinite-gen-5
      name: dsh-infinite-gen-5
```

**依据 2 · 源码核查**：[index.js:1443-1444](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/index.js#L1443-L1444)

审批接线。

```text
  installApprovalGate(ctx, cfg, {
    beforePreExecute: autonomyHost.beforePreExecute,
```

**依据 3 · 源码核查**：[source/approval_gate.js:103-115](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/source/approval_gate.js#L103-L115)

授权异常处理。

<details>
<summary>查看原文（13行）</summary>

```text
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

**依据 4 · 源码核查**：[index.js:1590-1592](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/index.js#L1590-L1592)

登记投影。

```text
  const projections = ctx.get('sessionProjections');
  if (projections !== undefined && typeof projections.register === 'function') {
    ctx.effect(() => projections.register(ig5DashDefinition(), `${PLUGIN_ID}: ig5dash projection`));
```

**依据 5 · 源码核查**：[client.js:956-957](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/client.js#L956-L957)

读取视图。

```text
            if (props && typeof props.useProjection === "function") {
              return props.useProjection("ig5dash");
```

#### 缺口

- 不同宿主提供的审批记录是否完整未知。
  **影响**：无法确认全链覆盖。
  **进一步探讨**：由记录保管人将既有批准与独立交付单对应。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 空列表是否排除历史？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

审计读取器默认限制扫描字节和分页条数，只有满足计数条件才提供精确总数。未到文件起始位置时可能还需继续阅读，记录变化还会触发一致性检查。网页按目标和引擎筛选结果，请求失败会清空显示并附带错误，遇到部分结果或格式异常会提示。因此空页、失败和确无记录必须分开。两端有对应字段，但本次未证实所有历史来源都使用同一读取器。

#### 证据与依据

**依据 1 · 源码核查**：[source/audit_history.js:34-41](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/source/audit_history.js#L34-L41)

默认范围。

```text
export async function readAuditPage(filename, { predicate = () => true, scope = '', cursor,
  offset = 0, limit = 20, maxScanBytes = 4 * 1024 * 1024 } = {}) {
  if (!Number.isSafeInteger(offset) || offset < 0 || !Number.isSafeInteger(limit) || limit < 1 || limit > 200
      || !Number.isSafeInteger(maxScanBytes) || maxScanBytes < 1 || maxScanBytes > 64 * 1024 * 1024)
    fail('INVALID_INPUT', 'Invalid audit pagination');
  if (cursor !== undefined && (typeof cursor !== 'string' || cursor.length > 2048)) fail('INVALID_INPUT', 'Invalid audit cursor');
  const opened = await openJournal(filename);
  if (!opened) return { rows: [], total: 0, totalExact: true, offset, limit, hasMore: false, scannedBytes: 0 };
```

**依据 2 · 源码核查**：[source/audit_history.js:86-98](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/source/audit_history.js#L86-L98)

部分结果与计数。

<details>
<summary>查看原文（13行）</summary>

```text
    await verifyJournal(filename, opened);
    const selected = matches.slice(0, limit), partial = !reachedStart && !stopped;
    const hasMore = matches.length > limit || !reachedStart;
    const nextEnd = selected.length ? selected.at(-1).start : Math.max(0, position + carry.length);
    if (partial && hasMore && nextEnd >= end) fail('AUDIT_SCAN_LIMIT', 'Scan budget cannot complete one audit row; increase maxScanBytes');
    const total = cursorTotal ?? (reachedStart && !cursor ? matched : null);
    const nextCursor = hasMore ? Buffer.from(JSON.stringify({ v: 2, identity: identity(opened.before), scope: scopeHash,
      snapshotSize: opened.size, generation: String(opened.before.mtimeNs),
      seenMatches: seenMatches + (selected.length ? skip + selected.length : matched), remainingSkip: Math.max(0, skip - matched),
      end: nextEnd, ...(total !== null ? { total } : {}) })).toString('base64url') : undefined;
    return { rows: selected.map(value => value.row), total, totalExact: total !== null, totalLowerBound: seenMatches + matched,
      offset, limit, hasMore, nextCursor, scannedBytes, partial, issues: [...new Set(issues)],
      ...(partial ? { note: 'Scan budget reached; continue with nextCursor to inspect older records' } : {}) };
```

</details>

**依据 3 · 源码核查**：[client.js:4080-4084](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/client.js#L4080-L4084)

显示状态和错误。

```text
              setApprovals({ list: legacy ? records.slice(page.offset, page.offset + 20) : records, total: total, totalLowerBound: data.totalLowerBound, hasMore: data.hasMore === undefined ? page.offset + 20 < total : data.hasMore, nextCursor: data.nextCursor, partial: data.partial, issues: data.issues, loading: false, target: target, engine: engine, error: null });
            }).catch(function (e) { if (auditGate.current.isCurrent(ticket)) setApprovals({ list: [], total: 0, loading: false, target: target, error: String(e.message || e) }); });
            return function () { auditGate.current.next(); };
          }, [target, engine, page.offset, page.cursor, page.refresh]);
          var records = approvals.target === target && approvals.engine === engine ? approvals.list : [];
```

**依据 4 · 源码核查**：[client.js:4122-4125](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/client.js#L4122-L4125)

覆盖提示。

```text
              approvals.loading ? el("p", { role: "status", className: "ig5-card-sub" }, "正在读取审计记录…") : null,
              approvals.error ? el("p", { className: "ig5-error", role: "alert" }, approvals.error) : null,
              approvals.partial || approvals.issues && approvals.issues.length ? el("p", { className: "ig5-card-sub", role: "status" }, "当前为有界审计视图；部分记录未扫描或格式损坏，请继续分页并检查原始日志。") : null,
              records.map(function (item, idx) {
```

#### 缺口

- 端到端日志来源和完整性尚未独立核实。
  **影响**：不能凭页面证明无历史。
  **进一步探讨**：以合规留存的脱敏原件和导出摘要逐页核对。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 有哪些治理成本？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

不建议为查看历史单独引入该完整组件。清单涉及宿主子进程和文件写入，超出读取已批准记录所需。治理人员仍需审核权限、保管独立凭证并复查读取缺口。以一件完成审计的交付为单位，分别记录存储和审核工时；已有只读档案时直接查档更可控。退出后还要按组织政策保留证据，停用界面不证明历史被清除。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:229-238](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/package.json#L229-L238)

权限声明与宿主接线。

<details>
<summary>查看原文（10行）</summary>

```text
    "version": "1.6.3",
    "repo": "Minglink/dsh-infinite-gen-5",
    "permissions": "子进程(python worker)、文件写(artifacts)、会话投影、客户端侧栏 tab、全自动逆向修改/调试与显式范围的本地代理",
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true
    }
```

</details>

**依据 2 · 源码核查**：[index.js:1414-1414](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/index.js#L1414-L1414)

宿主服务。

```text
export const inject = ['tools', 'sessionProjections'];
```

#### 缺口

- 退出后的留存边界不明。
  **影响**：不能给出低负担结论。
  **进一步探讨**：复核既有组织审计与保留记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样减少误读？

**研究主题**：新假设与验证

#### 完整回答

审核表若把审批结果和日志完整性放在两列，可能减少把批准当成执行完毕的误判。已有独立复核流程时增量可能很小。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:4122-4125](https://github.com/Minglink/dsh-infinite-gen-5/blob/4cacb4f4b127d3b754609c9b78ed7e913eaf97de/client.js#L4122-L4125)

可见错误和部分提示。

```text
              approvals.loading ? el("p", { role: "status", className: "ig5-card-sub" }, "正在读取审计记录…") : null,
              approvals.error ? el("p", { className: "ig5-error", role: "alert" }, approvals.error) : null,
              approvals.partial || approvals.issues && approvals.issues.length ? el("p", { className: "ig5-card-sub", role: "status" }, "当前为有界审计视图；部分记录未扫描或格式损坏，请继续分页并检查原始日志。") : null,
              records.map(function (item, idx) {
```

#### 缺口

- 审核效果未知。
  **影响**：只作治理设想。
  **进一步探讨**：以静态缺页和已批准未完成案例盲评，错误率不降则舍弃。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
