# DSH Qdrant

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[c444339](https://github.com/3546514206/dsh-qdrant/tree/c444339c9ff5433858e7a5179a69232c820b7f03)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/3546514206/dsh-qdrant) [![npm 30d 2,138](https://img.shields.io/static/v1?label=npm+30d&message=2%2C138&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@setsunayang/dsh-qdrant) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@setsunayang/dsh-qdrant)
<!-- END META -->

> **功能**：在 DSH 查看 Qdrant 集合，把会话提炼为要点并按向量检索，支持重试失败条目。

> **亮点**：把提炼、写入和逐项失败恢复放到会话中，可以单独处理未写入的要点。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：星云距离不代表语义相似；部分成功也会推进消息位置，完整性须看失败清单和实际记录。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 在 DSH 回找以前记录的方案时，星云中相邻的点表示语义相似吗？](#detail-section-11)
  - [Q02 · 提炼会话时，哪些内容经过模型，哪些进入数据库？](#detail-section-12)
  - [Q03 · 为什么显示没有新消息，也可能有要点没写进去？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护项目知识库的人希望从会话中保存方案依据，之后能找回原先记录的要点。

直接使用数据库控制台便于检查记录，但会话整理和嵌入需要另行安排。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 可视化与搜索 | 空间位置只供展示 |
| 宿主远程服务 | 摘要和合并 | 依赖模型与会话 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Qdrant | 必需 | 访问目标集合 | 无库可查 |
| 嵌入服务 | 文字搜索和写入需要 | 构造向量 | 需先配置 |
| 宿主模型服务 | 摘要需要 | 提炼会话 | 无法自动整理 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核对服务和目标集合 | 仅用授权资料 |
| 提炼 | 检查候选要点 | 遗漏则回原文 |
| 写入 | 检查各批结果 | 按失败项重试 |
| 回查 | 核对标识和正文 | 以数据库记录为准 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 部署 | 数据库资源费用未知 | 检查服务配置 | 耗时未测 |
| 提炼 | 摘要和逐条嵌入成本未知 | 审核候选 | 随消息量变化 |
| 恢复 | 再次嵌入费用未知 | 核查失败记录 | 取决于条数 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 检索 | 按查询向量取命中 | 实际召回率 |
| 恢复 | 可保留失败要点 | 服务端完整性 |

> **思考**：星云距离不代表语义相似；部分成功也会推进消息位置，完整性须看失败清单和实际记录。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把提炼、写入和逐项失败恢复放到会话中，可以单独处理未写入的要点。[Q02](#research-q02) [Q03](#research-q03)

嵌入逐条执行，数据库分批写入。进度按消息计，重试按失败点计。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

星云距离不代表语义相似；部分成功也会推进消息位置，完整性须看失败清单和实际记录。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用脱敏会话和独立集合试存，确认服务范围及正文。无法核实时回控制台查验。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对采样、摘要、检索和重试分支，未连接数据库或模型。

- 已检查：作者 README、包清单、源码路径 README.md、client.js、index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核查会话提炼、星云和查询，不评价模型准确度或数据库性能。
- 下一步：比对原始分段、确认要点、失败清单、数据库载荷和查询命中。

**分析版本**

- **仓库**：[3546514206/dsh-qdrant](https://github.com/3546514206/dsh-qdrant)
- **版本号**：0.4.8（[固定提交 c444339](https://github.com/3546514206/dsh-qdrant/tree/c444339c9ff5433858e7a5179a69232c820b7f03)）
- **版本日期**：2026-12-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同时显示成功、待重试和已回查数，验证能否降低部分失败时的遗漏率。[Q03](#research-q03)

比对原始分段、确认要点、失败清单、数据库载荷和查询命中。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 30 | 2457 | — | — | 54139 |
| .js | source | 4 | 6733 | 5018 | 1593 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/3546514206/dsh-qdrant/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/3546514206/dsh-qdrant/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)

暂未获取：近30天关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用 Qdrant 归档会话要点后，怎样判断哪些内容确实入库并能找回？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 回找以前记录的方案时，星云中相邻的点表示语义相似吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

用户可从右侧栏进入集合和会话视图。星云分页拉取标识时不取向量，坐标来自选定形状的采样器，不能用视觉远近判断内容关系。文字检索另将问题送给嵌入服务，再向所选 Qdrant 集合请求最多二十个命中标识。应打开记录核对正文，避免把画面当作聚类结果。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:15-25](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/README.md#L15-L25)

作者描述入口和搜索

<details>
<summary>查看原文（11行）</summary>

```text
### 右侧栏：集合管理

右侧栏 Guide 页有一张 Qdrant 卡片，点开进入独立页签，页签芯片带品牌红图标。

- **集合列表**：每个集合显示点数（按小并发批量拉取并缓存，点「刷新」重新统计）。
- **集合详情**：点数、维度、状态。
- **集合管理**：新建集合（名称 / 维度 / 距离度量）、删除集合（两次点击确认）。
- **样例数据**：紧凑列表（id + payload 摘要，摘要截断到 160 字，悬停看全文）。
- **向量查看**：「显示向量」开关，打开后随样例一起拉取点向量，超长时截断并显示维度。
- **payload 过滤**：`字段=值` 格式，多条件用 `&&` 连接，值自动识别数字 / 布尔 / 字符串；对样例与搜索同时生效。
- **向量搜索**：文字 → Embedding 服务生成向量 → Qdrant `points/search`，返回 Top-20（id + 相似度 + payload）。
```

</details>

**依据 2 · 源码核查**：[client.js:1299-1303](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L1299-L1303)

分页不取向量

```text
        const payload = { limit: PAGE, with_payload: false, with_vector: false };
        if (offset !== null) payload.offset = offset;
        const result = await apiPostTimeout(config, '/collections/' + encodeURIComponent(name) + '/points/scroll', payload, PAGE_TIMEOUT_MS);
        // The load may have been invalidated while the request was in flight;
        // drop this page instead of rendering it or overwriting newer progress.
```

**依据 3 · 源码核查**：[client.js:4191-4196](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L4191-L4196)

按外形选采样器

```text
          const galaxyRand = mulberry32((Date.now() ^ hashStr(names.join('|') + limit)) >>> 0);
          const pref = readConfig().nebulaShape || 'barred-sbb';
          const shape = GALAXY_SHAPES.find((s) => s.id === pref) || GALAXY_SHAPES[0];
          const sampler = GALAXY_KIND_SAMPLERS[shape.kind] || GALAXY_KIND_SAMPLERS.elliptical;
          const shapeOf = {};
          for (const cn of names) shapeOf[cn] = shape.zh;
```

**依据 4 · 源码核查**：[client.js:4248-4254](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L4248-L4254)

生成坐标

```text
              const m = pts.length - rawN;
              if (m <= 0) return;
              const pos = sampler(shape.params, m, galaxyRand);
              for (let r = 0; r < m; r++) {
                gRaw[(rawN + r) * 3] = pos[r * 3];
                gRaw[(rawN + r) * 3 + 1] = pos[r * 3 + 1];
                gRaw[(rawN + r) * 3 + 2] = pos[r * 3 + 2];
```

**依据 5 · 源码核查**：[client.js:4690-4707](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L4690-L4707)

查询嵌入和命中标识

<details>
<summary>查看原文（18行）</summary>

```text
        // No embedding service yet: open the wizard instead of searching.
        if (config.embUrl.trim() === '' || config.embModel.trim() === '') { setEmbWizardOpen(true); return; }
        setSearching(true); uSearchError(null); uHits(null);
        try {
          const vector = await embedText(config, query);
          // Search the selected collection (single-select; the loop stays
          // generic in case a multi-source view comes back).
          const ids = new Set();
          const rawHits = [];
          for (const cn of sel) {
            const result = await apiPost(config, '/collections/' + encodeURIComponent(cn) + '/points/search',
              { vector, limit: 20, with_payload: false });
            for (const r of (result || [])) {
              const key = String(r.id);
              if (!ids.has(key)) { ids.add(key); rawHits.push(r.id); }
            }
          }
          if (ids.size === 0) { uSearchError(t('noResults')); return; }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 提炼会话时，哪些内容经过模型，哪些进入数据库？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

客户端先按段调用宿主摘要方法，模型没有有效输出则报错。多段结果再合并，单段去重后交给对话框。写入环节给每条要点单独生成向量，按内容取标识，正文、来源和时间作为载荷批量提交。确认要点前原始分段已经送到摘要模型，入库前还需确认嵌入服务可接收要点。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:546-554](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/index.js#L546-L554)

摘要生成和空值处理

```text
  async summarize(sessionId, text, signal) {
    this.requireAssembly()
    requireText('sessionId', sessionId)
    const input = requireText('text', text)
    const lines = normalizeLlmLines(
      await this.generatePoints(sessionId, SUMMARIZE_SYSTEM, input, signal),
    )
    if (lines.length === 0) throw remoteError('模型没有返回有效要点', 'qdrant-extract/empty-output')
    return lines.join('\n')
```

**依据 2 · 源码核查**：[client.js:4868-4896](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L4868-L4896)

按段提炼和结果对话框

<details>
<summary>查看原文（29行）</summary>

```text
          const candidates = [];
          for (let i = 0; i < segments.length; i++) {
            const text = unwrapRemote(await remoteCall(() => remote.summarize(sessionId, segments[i])));
            const points = parsePoints(text);
            if (points.length === 0) throw new Error(t('extractEmpty'));
            for (let j = 0; j < points.length; j++) candidates.push(points[j]);
          }
          let points;
          if (segments.length > 1) {
            // Merging keeps the final list coherent, and the candidates are no
            // longer capped, so the merge is map-reduced over byte-sized
            // batches the Host will accept. An answered merge is authoritative
            // even when it is empty: falling back to the raw candidates would
            // resurrect exactly the duplicates the merge just rejected. Without
            // a usable Host merge a batch keeps its own points, de-duplicated
            // client-side; a real model failure stays a failure (BUGLIST B40).
            points = await mergePointsByBatches(remote, sessionId, candidates);
          } else {
            points = dedupePoints(candidates);
          }
          if (points.length === 0) { uExtract({ error: t('extractEmpty') }); return; }
          uExtract({
            dialog: {
              sessionId: sessionId,
              collection: collection,
              points: points,
              total: collected.total,
              head: collected.head,
              from: collected.from,
```

</details>

**依据 3 · 源码核查**：[client.js:4924-4953](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L4924-L4953)

逐条嵌入和分批写入

<details>
<summary>查看原文（30行）</summary>

```text
        // One PUT carries up to WRITE_BATCH points: a 20-point extract used to
        // cost 20 round-trips (each with its own 10s timeout window), and the
        // Qdrant upsert body takes an array anyway. Embedding stays per point —
        // that is where the time actually goes — but the write is batched.
        const batch = [];
        const flush = async () => {
          if (batch.length === 0) return;
          const pending = batch.slice();
          batch.length = 0;
          try {
            await apiRequest('PUT', writeCfg, '/collections/' + encodeURIComponent(collection) + '/points',
              { points: pending.map((p) => p.record) });
            ok += pending.length;
          } catch (e) {
            // A batch failure is reported per point: the user has to see which
            // contents did not land, and the retry path re-writes by content.
            const message = (e && e.message) || String(e);
            for (let k = 0; k < pending.length; k++) failed.push({ content: pending[k].content, message: message });
          }
        };
        let aborted = false;
        for (let i = 0; i < points.length && !aborted; i++) {
          const point = points[i];
          try {
            const vector = await embedText(writeCfg, point);
            const id = await extractPointId(point);
            const payload = { content: point, source: 'session-extract', timestamp: new Date().toISOString() };
            batch.push({ content: point, record: { id: id, vector: vector, payload: payload } });
            if (batch.length >= EXTRACT_WRITE_BATCH) await flush();
            ok += 0; // counted at flush time
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么显示没有新消息，也可能有要点没写进去？

**研究主题**：采用判断、贡献与相对优势、效果与总成本、缺陷与关键质疑、新假设与验证

#### 完整回答

只要部分写入成功就推进消息位置，总失败则不推进。失败批次按条列出，重试从当前配置重新嵌入失败文本，不必再做整段摘要。相比原生控制台手工整理，能少做转录和重跑，但要承担两类模型请求及数据库存储。重试前应核对目标服务和集合。可在进度旁列出成功、待重试与已回查数，对比只显示消息位置时遗漏的要点数。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:4933-4942](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L4933-L4942)

批次失败分解

<details>
<summary>查看原文（10行）</summary>

```text
          try {
            await apiRequest('PUT', writeCfg, '/collections/' + encodeURIComponent(collection) + '/points',
              { points: pending.map((p) => p.record) });
            ok += pending.length;
          } catch (e) {
            // A batch failure is reported per point: the user has to see which
            // contents did not land, and the retry path re-writes by content.
            const message = (e && e.message) || String(e);
            for (let k = 0; k < pending.length; k++) failed.push({ content: pending[k].content, message: message });
          }
```

</details>

**依据 2 · 源码核查**：[client.js:4991-4999](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L4991-L4999)

部分成功推进

```text
        // Spec: the position advances when the write flow ends, partial failure
        // included ("写入流程结束（含部分失败）"). Cancel and summarize failure
        // leave it untouched. A total failure (ok === 0) is the one corner the
        // spec does not name: nothing was written, so the position stays put and
        // a retry still sees the same text instead of stranding it behind a
        // "no new messages" answer. Failed points are not lost either way: the
        // result panel keeps them and offers a retry that re-writes them
        // without calling the model again.
        if (outcome.ok > 0) writeExtractPos(job.sessionId, job.total, job.head);
```

**依据 3 · 源码核查**：[client.js:5013-5027](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L5013-L5027)

记录失败摘要

<details>
<summary>查看原文（15行）</summary>

```text
        const summary = {
          ok: outcome.ok, failed: outcome.failed,
          collection: job.collection, total: job.points.length,
          // The message-side bookkeeping the retry path needs: `total` above
          // is the POINT count, and writing that as the position would rewind
          // it to <= 20 (BUGLIST B40).
          msgTotal: job.total, head: job.head,
          sessionId: job.sessionId,
        };
        rememberExtractFailures(job.sessionId, summary);
        uExtract({ progress: null, dialog: null, result: summary });
        // Only an actual write can add stars; a total failure wrote nothing.
        // keepToast keeps the result toast -- failed points included -- on
        // screen through the reload (see loadCollection's third parameter).
        if (outcome.ok > 0) reloadAfterWrite(job.collection, writeCfg.baseUrl);
```

</details>

**依据 4 · 源码核查**：[client.js:5030-5046](https://github.com/3546514206/dsh-qdrant/blob/c444339c9ff5433858e7a5179a69232c820b7f03/client.js#L5030-L5046)

当前配置重试并更新进度

<details>
<summary>查看原文（17行）</summary>

```text
      const retryExtract = async () => {
        const res = extractResult;
        if (!res || res.failed.length === 0 || extractProgress !== null) return;
        const writeCfg = readConfig();
        if (writeCfg.embUrl.trim() === '' || writeCfg.embModel.trim() === '') { setEmbWizardOpen(true); return; }
        const outcome = await writePoints(res.collection, res.failed.map((f) => f.content), writeCfg);
        // A retry can be the FIRST successful write: when the original attempt
        // failed on every point the position was deliberately left behind, so
        // a successful retry has to move it now — otherwise the next run
        // re-summarizes the same messages. Writing the same value twice is a
        // no-op, so the partial-failure case is covered by the same line.
        // `msgTotal`/`head` are the MESSAGE counts (job.total), never the point
        // count: mixing the two units rewinds the position (BUGLIST B40).
        if (outcome.ok > 0 && typeof res.sessionId === 'string'
          && typeof res.msgTotal === 'number') writeExtractPos(res.sessionId, res.msgTotal, res.head);
        if (outcome.ok > 0) {
          markCountsDirty(writeCfg.baseUrl, res.collection);
```

</details>

#### 缺口

- 没有实测实际持久化和召回率
  **影响**：不能把客户端计数当作完整性证明
  **进一步探讨**：以脱敏样例逐条核查服务端标识和正文

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
