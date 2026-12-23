# 无限五代 IG5

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[64781e0](https://github.com/Minglink/dsh-infinite-gen-5/tree/64781e0dc650fc6c754c11a8322d0199f3c34a75)

<!-- BEGIN META -->
[![GitHub ★ 5,236](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C236&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Minglink/dsh-infinite-gen-5)
<!-- END META -->

> **功能**：工作台提供按目标浏览历史审核记录的页面。

> **亮点**：[Q01](#research-q01) 相较单独审批截图，事后日志还提供错误标志与详情，便于发现需要复查的记录。

> **主要限制**：[Q02](#research-q02) 缺文件也能返回零条。页面看起来空白时，审核者拿什么证明来源齐全？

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
  - [Q01 · 审批记录能说明什么？](#detail-section-11)
  - [Q02 · 何时不能把空页当作零记录？](#detail-section-12)
  - [Q03 · 值得为只读审计引入工作台吗？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：审核者需要判断历史许可、工具回报与最终交付是否一致。

用独立保存的授权单和交付档案逐条核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|历史审核页|检查已有记录|不证明日志完整|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|工具与会话投影|宿主声明需要|加载工作台|工作台不可用|
|历史档案|复核需要|确认来源|缺失可能显示空页|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|审核人留存授权档案|确认来源|
|核对|在离线材料中区分许可和结果|缺失标待查|
|验收|对照交付凭据|不完整则拒绝签收|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|档案存储未测|核对授权|用时未知|
|持续使用|存储开销未知|人工逐项比对|频率未知|
|失败恢复|重取档案成本未知|补查缺行|未落盘可能无法补齐|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|历史核对|有问题提示|原始资料是否完备|
|交付确认|结果字段可查|实际验收结果|

> **思考**：[Q02](#research-q02) 缺文件也能返回零条。页面看起来空白时，审核者拿什么证明来源齐全？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 相较单独审批截图，事后日志还提供错误标志与详情，便于发现需要复查的记录。

读取预算与总数下界避免把分页结果当完整集合，仍缺独立落盘证明。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 缺文件也能返回零条。页面看起来空白时，审核者拿什么证明来源齐全？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只读审核沿用独立档案，遇到证据缺口要求提交方补齐，不为查询安装完整工作台。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅核查静态审计记录，未验证任何操作效果。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、source/approval_gate.js、source/read_only_data_route.js、source/audit_history.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅评价既有审批记录的只读复核，其他功能不在研究结论范围内。
- 下一步：让审核员独立核对同一批脱敏档案，记录遗漏与确认时间。

**分析版本**

- **仓库**：[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)
- **版本号**：1.7.0（[固定提交 64781e0](https://github.com/Minglink/dsh-infinite-gen-5/tree/64781e0dc650fc6c754c11a8322d0199f3c34a75)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 建议在离线审核表分别列来源、完整性和交付证据，比较缺行样本的误签率。

让审核员独立核对同一批脱敏档案，记录遗漏与确认时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 148 | 8652 | — | — | 283449 |
| .js | source | 209 | 46573 | 43546 | 1463 | — |
| .mjs | source | 331 | 52664 | 48177 | 2426 | — |
| .mjs | example | 36 | 3301 | 2866 | 483 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Minglink/dsh-infinite-gen-5/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Minglink/dsh-infinite-gen-5/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)

暂未获取：近30天关闭。

统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：审核者只看工作台审批记录，能否确认既有操作已经完成且记录齐全？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 审批记录能说明什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

审核者能把许可决定与工具返回结果分开核查。清单和补丁加载工作台，宿主安装审批钩子；许可后控制流继续，执行后的另一钩子才把错误标志和详情附到日志。日志写入失败仅尝试留下诊断，不能回推操作未发生。相较孤立的批准截图，多出结果线索，但仍须对照授权档案与最终产物。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-27](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/package.json#L24-L27)

双端导出。

```text
  "main": "./index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
```

**依据 2 · 源码核查**：[package.json:235-240](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/package.json#L235-L240)

补丁及客户端声明。

```text
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true
```

**依据 3 · 源码核查**：[cordis.patch.yml:7-8](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/cordis.patch.yml#L7-L8)

加载工作台。

```text
    - id: dsh-infinite-gen-5
      name: dsh-infinite-gen-5
```

**依据 4 · 源码核查**：[index.js:1456-1457](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/index.js#L1456-L1457)

安装审批处理。

```text
  installApprovalGate(ctx, cfg, {
    beforePreExecute: autonomyHost.beforePreExecute,
```

**依据 5 · 源码核查**：[source/approval_gate.js:112-118](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/source/approval_gate.js#L112-L118)

许可与事后钩子分离。

```text
    if (approvalSignal?.aborted || outcome === 'cancelled') return { kind: 'cancel' };
    if (outcome !== 'allowed-once')
      return { kind: 'deny', reason: `IG5 ${exec.name} approval was ${outcome === 'rejected' ? 'rejected' : 'unavailable'}; operation was not dispatched.` };
    return next();
  });
  ctx.on('tools/post-execute', async (exec, result, next) => {
    if (!IG5_WRITE_TOOLS.has(exec?.name)) return next();
```

**依据 6 · 源码核查**：[source/approval_gate.js:130-136](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/source/approval_gate.js#L130-L136)

结果记录与失败处置。

```text
        isError: result?.isError === true,
        detail: result?.isError ? result?.error?.message : result?.value,
      };
      fs.appendFileSync(path.join(cfg.artifactDir, 'approvals.jsonl'), JSON.stringify(rec) + '\n', 'utf8');
    } catch (error) {
      // 审计失败不能破坏结果路径，但必须留下痕迹：该操作已执行而审计行没有落盘。
      try { diagAppend(cfg, `audit: 审计行写入失败，操作已执行但无记录 tool=${exec.name} callId=${exec.callId ?? ''} code=${error?.code ?? 'unknown'}`); } catch { /* diagnostics are best-effort */ }
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 何时不能把空页当作零记录？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

缺文件与确实没有匹配记录都可能显示零条。读取路由按目标和引擎过滤，分页扫描未必到达开头，损坏行也可能被跳过。界面保留未扫完和格式问题的提示，读取异常时另显示错误。相比只看本页数，应同时看问题提示、下一页与原档案；即使翻完也无法补回从未落盘的记录。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:324-324](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/index.js#L324-L324)

接入只读数据路由。

```text
  return installReadOnlyDataRoute(ctx, mgr, cfg, { diagAppend, publicEngineError });
```

**依据 2 · 源码核查**：[source/read_only_data_route.js:134-148](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/source/read_only_data_route.js#L134-L148)

缺文件返回空集。

<details>
<summary>查看原文（15行）</summary>

```text
            const auditFile = path.join(cfg.artifactDir, 'approvals.jsonl');
            if (!fs.existsSync(auditFile)) {
              send(200, { target: session.target, type, data: { rows: [], total: 0, offset: params.offset, limit: params.limit } });
              return;
            }
            const scope = mgr.sessionKey(session.target, session.engine);
            readAuditPage(auditFile, { offset: params.offset || 0, limit: params.limit || 30,
              cursor: url.searchParams.get('cursor') || undefined, scope,
              predicate: item => {
                const auditTarget = item?.detail?.destination?.target || item?.detail?._ig5?.target || item?.args?.target;
                const auditEngine = item?.detail?.destination?.engine || item?.detail?._ig5?.engine || item?.args?.engine || 'reverse';
                return auditTarget && mgr.sessionKey(auditTarget, session.engine) === scope
                  && (!session.engine || auditEngine === session.engine);
              } })
              .then(data => send(200, { target: session.target, type, data }), err => send(200, { error: publicEngineError(err, cfg) }));
```

</details>

**依据 3 · 源码核查**：[source/audit_history.js:63-68](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/source/audit_history.js#L63-L68)

坏行标记。

```text
      if (!line.length) return;
      if (line.length > MAX_LINE) fail('AUDIT_LINE_LIMIT', 'Audit row exceeds its 2 MiB budget');
      let row; try { row = JSON.parse(line.toString('utf8')); } catch { issues.push('invalid-json-row'); return; }
      if (!predicate(row)) return;
      matched++;
      if (matched > skip && matches.length < limit + 1) matches.push({ row, start });
```

**依据 4 · 源码核查**：[source/audit_history.js:86-98](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/source/audit_history.js#L86-L98)

下界与游标。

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

**依据 5 · 源码核查**：[client.js:4163-4169](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/client.js#L4163-L4169)

保留异常状态。

```text
            readData("approvals", target, { offset: page.offset, limit: 20, cursor: page.cursor || undefined }, engine).then(function (data) {
              if (!auditGate.current.isCurrent(ticket)) return;
              var legacy = Array.isArray(data);
              var records = (legacy ? data : (data.rows || [])).map(normalizeAudit).filter(function (r) { return normalizedTarget(r.target) === normalizedTarget(target) && r.engine === engine; });
              var total = legacy ? records.length : data.total == null ? null : Number(data.total);
              setApprovals({ list: legacy ? records.slice(page.offset, page.offset + 20) : records, total: total, totalLowerBound: data.totalLowerBound, hasMore: data.hasMore === undefined ? page.offset + 20 < total : data.hasMore, nextCursor: data.nextCursor, partial: data.partial, issues: data.issues, loading: false, target: target, engine: engine, error: null });
            }).catch(function (e) { if (auditGate.current.isCurrent(ticket)) setApprovals({ list: [], total: 0, loading: false, target: target, error: String(e.message || e) }); });
```

**依据 6 · 源码核查**：[client.js:4210-4212](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/client.js#L4210-L4212)

提示边界。

```text
              approvals.loading ? el("p", { role: "status", className: "ig5-card-sub" }, "正在读取审计记录…") : null,
              approvals.error ? el("p", { className: "ig5-error", role: "alert" }, approvals.error) : null,
              approvals.partial || approvals.issues && approvals.issues.length ? el("p", { className: "ig5-card-sub", role: "status" }, "当前为有界审计视图；部分记录未扫描或格式损坏，请继续分页并检查原始日志。") : null,
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 值得为只读审计引入工作台吗？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

仅为核对已有记录不宜装入整个工作台。声明范围还有子进程和文件写入，超出只读需要；审批记录和实际结果还须人工对应。建议在独立审核表分开标注记录来源、完整性和交付证据。用已知缺行与完整的离线档案做盲审，比较错误签收率和单份耗时；若增加填表负担而误签不降，保留原有抽查制度。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:234-240](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/package.json#L234-L240)

声明范围超出只读。

```text
    "permissions": "子进程(python worker)、文件写(artifacts)、会话投影、客户端侧栏 tab、全自动逆向修改/调试与显式范围的本地代理",
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true
```

**依据 2 · 源码核查**：[client.js:4238-4243](https://github.com/Minglink/dsh-infinite-gen-5/blob/64781e0dc650fc6c754c11a8322d0199f3c34a75/client.js#L4238-L4243)

空提示与翻页需要共同判断。

```text
              !records.length && !approvals.loading && !approvals.error ? el("div", { className: "ig5-card-sub" }, "当前目标暂无写操作记录。") : null,
              el("div", { className: "ig5-form-row", style: { justifyContent: "space-between" } },
                el("span", { className: "ig5-card-sub" }, (approvals.total == null ? "已读取至少 " + (approvals.totalLowerBound || 0) : "共 " + approvals.total) + " 条 · 第 " + (page.history.length + 1) + " 页"),
                el("div", { className: "ig5-form-row" },
                  el("button", { className: "ig5-btn", disabled: !page.history.length || approvals.loading, onClick: function () { setPage(function (s) { var previous = s.history[s.history.length - 1]; return Object.assign({}, s, previous, { history: s.history.slice(0, -1) }); }); } }, "上一页"),
                  el("button", { className: "ig5-btn", disabled: !approvals.hasMore || approvals.loading, onClick: function () { setPage(function (s) { return Object.assign({}, s, { offset: s.offset + (approvals.nextCursor ? records.length : 20), cursor: approvals.nextCursor || null, history: s.history.concat([{ offset: s.offset, cursor: s.cursor }]) }); }); } }, "下一页")))
```

#### 缺口

- 没有独立审核样本与误签记录。
  **影响**：无法量化复核收益。
  **进一步探讨**：比较同批离线材料的误签与返工次数。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
