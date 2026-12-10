# Agent Memory

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[3e8703b](https://github.com/yb-zhai/agent-memory/tree/3e8703ba01bbf1e11f2868c293d338fb2d885dc4)

<!-- BEGIN META -->
[![GitHub ★ 88](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=88&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yb-zhai/agent-memory) [![npm 30d 531](https://img.shields.io/static/v1?label=npm+30d&message=531&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-nebula-memory) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-nebula-memory)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供本地跨会话记忆、显式记录和召回工具，以及 Web 记忆管理界面。

> **亮点**：[Q01](#research-q01) 显式记录和检索带来独立于单会话的本地入口。[Q02](#research-q02) 自动路径把近期对话与任务约定用于一次请求，省掉显式查找步骤；其价值取决于返回事实的准确性。

> **主要限制**：[Q02](#research-q02) 捕获、持久化和注入可能各自失败。[Q03](#research-q03) 默认自动写入的新正文、侧车访问边界及外部目的地都需要核实；[Q04](#research-q04) 作者指标与 DSH 实际任务收益仍有距离。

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
  - [Q01 · 个人开发者如何把下次仍会用到的项目背景放进 DSH，根插件究竟做了什么？](#detail-section-11)
  - [Q02 · 自动记忆在什么环节处理用户文本，什么时候可能漏掉新背景？](#detail-section-12)
  - [Q03 · 本机运行有哪些实际的数据边界与退出成本？](#detail-section-13)
  - [Q04 · 采用时有哪些时间和费用，作者的延迟与命中数字能支持什么？](#detail-section-14)
  - [Q05 · 哪一项可验证改进能减少“已经记住”的误判？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在多个 DSH 会话连续做同一项目的个人开发者，需要重新取回仍有效的约定、偏好和决策线索。

把项目决策记录到版本化文档，新会话按需读取；个人笔记可以先手工检索。对共同维护的事实，版本历史与审阅仍由文档仓库提供。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 显式记忆工具 | 保存和检索个人项目线索 | 需要本机侧车，引用还需核验 |
| 自动上下文 | 按对话读取任务约定与轻量记忆 | 各自配置可关，重复查询可跳过 |
| Web 页面 | 查看记忆 | 依赖对应 DSH 客户端挂载 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 声明兼容的 DSH 与 Node | 是 | 加载 Host、Web 和后台进程 | 需回到原方式，实际版本兼容待验 |
| 可启动的侧车与存储目录 | 是 | 显式工具和自动上下文读写 | 工具不能取得状态，自动路径有有限缓冲 |
| Hindsight 及 trace 数据库 | 否 | 完整召回增强和可选轨迹 | 侧车有独立本地路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 在隔离 profile 用合成约定 | 核对 DSH、侧车和状态目录 |
| 记录与查找 | 显式保存后在新会话检索 | 区分保存在盘、找到片段和模型引用 |
| 判断与退出 | 核对调用边界与外部去向 | 条件不满足时退回手工记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 设备占用及试验调用费用未知 | 确认版本、目录和侧车 | 安装及冷启动时间未测 |
| 持续 | 上下文占用，可选外部服务费用未知 | 处理过期条目，复核引用 | 请求尾延迟与付费增量未测 |
| 恢复 | 可能追加调用和存储清理 | 停自动捕获，核对后台进程和数据 | 彻底删除需逐个确认副本 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 跨会话查找 | 本地工具和索引具备明确接线 | 节省的时间与信息正确率 |
| 轻量自动注入 | 钩子与本地片段路径明确 | 实际覆盖、模型使用与上下文费用 |
| 可恢复性 | 追加读取、有限队列及回退分支 | 并发和异常恢复期间数据是否完整 |

> **思考**：[Q02](#research-q02) 捕获、持久化和注入可能各自失败。[Q03](#research-q03) 默认自动写入的新正文、侧车访问边界及外部目的地都需要核实；[Q04](#research-q04) 作者指标与 DSH 实际任务收益仍有距离。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 显式记录和检索带来独立于单会话的本地入口。[Q02](#research-q02) 自动路径把近期对话与任务约定用于一次请求，省掉显式查找步骤；其价值取决于返回事实的准确性。

[Q02](#research-q02) 任务约定文件与本地索引独立，局部失败不代表整条链未工作。[Q03](#research-q03) 宿主看护独立进程，[Q04](#research-q04) 文件追加有增量读取路径；需要分别核对持久化、进程清理和跨请求新鲜度。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 捕获、持久化和注入可能各自失败。[Q03](#research-q03) 默认自动写入的新正文、侧车访问边界及外部目的地都需要核实；[Q04](#research-q04) 作者指标与 DSH 实际任务收益仍有距离。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用同一固定宿主记录合成约定，分别走手工、显式、自动三条流程。先核对初次和重复提问的请求片段，再比较答案与人工耗时。若无法限定数据留存和调用方，使用项目文档。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持根 Host 与客户端集成、局部记忆与状态边界。任务正确率、费用与隐私边界没有运行证据。处理状态属于未验证假设。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、client.js、index.js、memory/store.cjs、server.js、lib/task-contract.mjs、lib/engine.mjs、lib/trace-writer.mjs、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定根包、DSH Host、Web 注册、代表性本地存储、侧车和可选外部召回。没有执行插件、构建包、安装或实际模型请求。
- 下一步：[Q05](#research-q05) 核对持久化、请求和正确引用三个结果，用合成样例观察短暂不可用后的补写。[Q04](#research-q04) 作者库和 MCP 性能数据作为口径参考。

**分析版本**

- **仓库**：[yb-zhai/agent-memory](https://github.com/yb-zhai/agent-memory)
- **版本号**：2.11.4（[固定提交 3e8703b](https://github.com/yb-zhai/agent-memory/tree/3e8703ba01bbf1e11f2868c293d338fb2d885dc4)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 区分接收、保存和实际注入的处理状态，可能减少同一会话重复确认；合成样例和请求记录可推翻这一假设。

[Q05](#research-q05) 核对持久化、请求和正确引用三个结果，用合成样例观察短暂不可用后的补写。[Q04](#research-q04) 作者库和 MCP 性能数据作为口径参考。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 23 | 7081 | — | — | 81695 |
| .mjs | source | 51 | 8472 | 6554 | 1228 | — |
| .js | source | 3 | 2418 | 1982 | 331 | — |
| .cjs | source | 15 | 6541 | 4791 | 1399 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/yb-zhai/agent-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/yb-zhai/agent-memory/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/yb-zhai/agent-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：个人开发者在 DSH 跨会话复用项目背景时，Agent Memory 2.11.4 能节约哪些重复操作？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 个人开发者如何把下次仍会用到的项目背景放进 DSH，根插件究竟做了什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

反复打开新会话的个人开发者，可以显式记录跨会话仍成立的项目约定与决策，再用模型工具找回相关片段。原有流程是写入项目文档或会话笔记，下次主动打开。项目文档可以版本化、审阅和共享，任务记忆更适合个人偏好及零散线索。合格结果是新会话取回与问题相关且仍准确的依据，再回到仓库核实当下事实。

根包为 dsh-nebula-memory 2.11.4。补丁加载独立的 Host 和 Web 入口，Host 注册实际记录和召回工具，Web 注册记忆页面和侧栏。显式写入经过本地存储的规则遮盖、切分和索引。侧车的完整召回会汇集多个候选来源并规范化各自排名，结果可来自不同来源。代码先去重再走共享键计算，不能由融合的名字推断同一条记录获得多个来源的累加。工具给模型可读片段，仍需人或模型判断准确性和新鲜度。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:16-22](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/package.json#L16-L22)

根包提供 Host、客户端和侧车入口。

```text
  "icon": "assets/icon-180.png",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./server": "./server.js",
    "./package.json": "./package.json"
```

**依据 2 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/cordis.patch.yml#L1-L5)

补丁装入实际 Host 和客户端模块。

```text
# Bundle patch: insert the Host row so the Client half (main panel + sidebar entry) loads.
- insert:
    - id: memory-nebula
      name: 'dsh-nebula-memory'
      config: {}
```

**依据 3 · 源码核查**：[client.js:130-150](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/client.js#L130-L150)

注册 Web 的主区页面和侧栏入口。

<details>
<summary>查看原文（21行）</summary>

```text
    function apply(ctx) {
      try {
        ctx.slots.inject('main', () =>
          ctx.slots.register({ name: 'main', key: KEY }, NebulaPanel),
        );
      } catch (error) {
        console.warn('[memory-nebula] main panel not registered:', error);
      }
      try {
        ctx.slots.inject('sidebar.panellist', () =>
          ctx.slots.register(
            { name: 'sidebar.panellist', id: KEY, order: 21, label: () => LABEL },
            Mark,
          ),
        );
      } catch (error) {
        console.warn('[memory-nebula] sidebar entry not registered:', error);
      }
    }

    return { inject: ['slots'], apply, NebulaPanel };
```

</details>

**依据 4 · 源码核查**：[index.js:497-528](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L497-L528)

显式记录输入、转发和结果回报。

<details>
<summary>查看原文（32行）</summary>

```text
  const definitions = [
    {
      name: 'memory_remember',
      description: '写入一条长期记忆（本地记忆库，跨会话保留）。适合记录用户偏好、项目约定、重要事实；琐碎临时信息不要写。importance=1 表示永久置顶，不受时间衰减。',
      parameters: {
        text: { type: 'string', required: true, description: '要记住的内容' },
        kind: { type: 'string', enum: ['episode', 'fact', 'note', 'profile'], description: '记忆类型，默认 episode' },
        importance: { type: 'number', description: '重要性 0~1，1.0 = 永久置顶' },
        tags: { type: 'array', description: '标签', items: { type: 'string' } },
      },
      outputSchema: {
        type: 'object',
        additionalProperties: false,
        required: ['id'],
        properties: {
          id: { type: 'string' },
          deduped: { type: 'boolean' },
        },
      },
      render: (value) => [{
        type: 'text',
        text: value.deduped ? `已存在相同记忆（未重复写入）：${value.id}` : `已记住：${value.id}`,
      }],
      execute: guard(async (args) => {
        const input = { text: String(args.text || '').trim() }
        if (!input.text) throw new Error('text 不能为空')
        if (args.kind) input.kind = String(args.kind)
        if (args.importance != null) input.importance = Number(args.importance)
        if (Array.isArray(args.tags)) input.tags = args.tags.map(String)
        const r = await call('/remember', { method: 'POST', body: input })
        return { id: String(r.id || ''), deduped: r.deduped === true }
      }),
```

</details>

**依据 5 · 源码核查**：[index.js:645-658](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L645-L658)

Host 注册实际模型工具。

<details>
<summary>查看原文（14行）</summary>

```text

  for (const def of definitions) {
    ctx.tools.register({
      name: def.name,
      description: def.description,
      parameters: def.parameters,
      output: {
        schema: def.outputSchema,
        render: (_args, value) => def.render(value),
      },
      execute: def.execute,
    })
  }
  hookLog('tools-registered', { count: definitions.length })
```

</details>

**依据 6 · 源码核查**：[memory/store.cjs:1086-1119](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/memory/store.cjs#L1086-L1119)

记录前处理、写入及索引的顺序。

<details>
<summary>查看原文（34行）</summary>

```text
  async remember(input = {}) {
    this._assertReady();
    // 超长文本自动切块（2026-11-23 修复静默截断：原实现直接 slice(0, 2000)）
    const cleaned = cleanText(input.text);
    // 敏感信息脱敏：必须在**算词频之前**（否则原文 token 进倒排索引）且
    // 在**长文分块之前**（否则跨行私钥块会被从中间切断，正则就匹配不到了）
    const redacted = this._redactForWrite(cleaned);
    const raw = redacted.text;
    const chunks = splitText(raw, MAX_TEXT);
    if (chunks.length > 1) {
      const docId = `doc-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`;
      this._log('info', `remember: 文本 ${Array.from(raw).length} 字超上限，自动切为 ${chunks.length} 块 (docId=${docId})`);
      const ids = [];
      for (let i = 0; i < chunks.length; i++) {
        const r = await this._rememberOne({
          ...input,
          text: chunks[i],
          _noDedupe: true,
          _redactTypes: redacted.types,
          meta: { ...(input.meta || {}), docId, chunkIndex: i, chunkTotal: chunks.length },
        });
        ids.push(r.id);
        // 同文档相邻块连边，便于召回时整篇聚合
        if (i > 0) {
          try {
            this._addEdge(ids[i - 1], r.id, 1, { kind: EDGE_KIND.SEMANTIC, source: 'chunk' })
          } catch (e) {
            this._log('warn', `remember: 块间连边失败 (${e.message})`)
          }
        }
      }
      return { id: ids[0], ids, deduped: false, chunks: chunks.length, docId, node: this._publicNode(this.nodes.get(ids[0])) };
    }
    return this._rememberOne({ ...input, text: raw, _redactTypes: redacted.types });
```

</details>

**依据 7 · 源码核查**：[server.js:689-725](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/server.js#L689-L725)

完整召回汇集候选来源与排名。

<details>
<summary>查看原文（37行）</summary>

```text
  async handleRecall(url, res) {
    const query = String(url.searchParams.get('q') || '').trim()
    if (!query) { sendJson(res, 400, { error: 'missing q' }); return }
    const strategy = normalizeStrategy(url.searchParams.get('strategy'))
    // hybrid 是默认的四臂融合路径（fragments + Hindsight + RRF），保持原样；
    // lex / graph 走本地引擎的单臂策略，结果形状对齐 fragments 的字段。
    if (strategy !== 'hybrid') { await this.handleStrategyRecall(query, strategy, res); return }
    const started = Date.now()
    const result = await this.recall(query, { topK: this.cfg.recallTopK, budgetChars: this.cfg.budgetChars })
    const latency = Date.now() - started

    // 按真实数据链归一化：每条片段保留来源、召回臂、分层、类型与真实分数，
    // 不再随机轮播的示意卡。分数用 RRF 融合（见下），本地与 Hindsight 同列但标明来源。
    const localItems = []
    const hsItems = []
    const seen = new Set()
    const seenKey = (obj) => String(obj.id || obj.text || '').slice(0, 80)
    // 本地四臂召回片段（真实字段来自 fragments.cjs buildFragment）
    for (const f of (result.fragments || [])) {
      const obj = {
        source: 'local',
        id: String(f.id || ''),
        text: String(f.text || f.content || '').slice(0, 500),
        arm: f.arm || 'activation',
        why: f.why || '',
        layer: f.layer || '',
        kind: f.kind || '',
        hop: Number(f.hop) || 0,
        score: Number(f.score) || 0,
        importance: Number(f.importance) || 0,
        retention: Number(f.retention) || 0,
      }
      const key = seenKey(obj)
      if (!key || seen.has(key)) continue
      seen.add(key)
      localItems.push(obj)
    }
```

</details>

**依据 8 · 源码核查**：[server.js:726-757](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/server.js#L726-L757)

来源命中去重和融合。

<details>
<summary>查看原文（32行）</summary>

```text
    // Hindsight 命中（experience/observation/world，带语义/关键词/重排分）
    const hs = result.hindsight || {}
    for (const h of (hs.results || [])) {
      const sc = h.scores || {}
      const obj = {
        source: 'hindsight',
        id: String(h.id || ''),
        text: String(h.text || '').slice(0, 500),
        arm: 'hindsight',
        why: String(h.type || ''),
        layer: '',
        kind: String(h.type || ''),
        hop: 0,
        score: Number(sc.final ?? h.score) || 0,
        scores: { semantic: Number(sc.semantic) || 0, keyword: Number(sc.keyword) || 0, reranker: Number(sc.reranker) || 0 },
      }
      const key = seenKey(obj)
      if (!key || seen.has(key)) continue
      seen.add(key)
      hsItems.push(obj)
    }

    // ---- RRF 融合（Reciprocal Rank Fusion）------------------------------
    // 本地四臂的 score 是 0~1 的加权融合分（0.55·lexNorm+0.30·actNorm+0.15·recency），
    // Hindsight 的 score 是语义/关键词/重排分，两者不在同一个分数空间，直接混排
    // 会因某侧天然偏高/偏低而淹没另一侧的精准匹配。
    // 改为按「来源」各取排名，score = Σ 1/(k + rank)，k=60：
    // 跨来源可比、组内相对顺序保留，且对各自 Top-K 大小不敏感。
    const RRF_K = 60
    const assignRrf = (items) => {
      // 组内按原始 score 降序排，rank 从 0 起
      const sorted = items.slice().sort((a, b) => b.score - a.score)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动记忆在什么环节处理用户文本，什么时候可能漏掉新背景？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

Host 默认开启轻量召回和任务约定捕获。消息捕获检查已认领且带文本的非插件消息，源码条件并未进一步限定 source 类型为用户。任务约定根据长度和文本特征启发式分类，写入独立的 JSON 文件；它可以将被引用的文本也归入任务约定，不能视为工程或安全策略。侧车未就绪时，捕获最多在内存中保留八条。每步先让下游钩子执行，再等捕获并在预算内尝试刷写和读取。不同等待各有自己的超时。

轻量召回取最近三条符合条件的消息拼成最多 700 字符的查询，走侧车本地片段路径。相同会话的相同查询命中缓存判断时直接跳过，所以记录刚更新也可能不进入下一次请求。召回片段和任务约定由插件作为 role:user 消息送入上下文，内容带来源与仅供参考的说明。注入成功、模型理解其参考性质，以及回答正确是三个独立结果。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:120-138](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L120-L138)

轻量召回查询长度与来源过滤。

<details>
<summary>查看原文（19行）</summary>

```text
/** 最近几条消息里的文本，跳过本插件之前注入的内容，避免自我召回。 */
function hookPrompt(messages) {
  const parts = []
  for (const message of messages || []) {
    const source = message && message.source && message.source.kind
    if (typeof source === 'string' && source.startsWith('plugin:')) continue
    const text = messageText(message)
    if (text) parts.push(text)
  }
  return parts.slice(-3).join('\n').slice(0, 700).trim()
}

function hookMessage(text, form = 'recall') {
  return {
    id: randomUUID(),
    role: 'user',
    content: [{ type: 'text', text }],
    source: { kind: HOOK_SOURCE, form },
  }
```

</details>

**依据 2 · 源码核查**：[index.js:169-181](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L169-L181)

两个自动功能默认开，拥有各自开关。

<details>
<summary>查看原文（13行）</summary>

```text
export function apply(ctx) {
  const home = resolveHome()
  const cfg = readConfig(home)
  const ports = candidatePorts(cfg.port)
  let activePort = null

  // 过程级 Hook：
  // 1) 任务契约常驻：用户消息进入 turn 时写入，pre-step 检查是否被滑窗剪掉；
  // 2) 本地轻量召回：按最近 3 条消息查询，命中才追加。
  // 两者都只追加消息末尾，不碰静态前缀。
  const recallOn = cfg.recallHook !== false
  const contractOn = cfg.taskContract !== false
  const captureTimeout = Math.max(100, Math.min(5000, Number(cfg.taskContractCaptureTimeout) || 700))
```

</details>

**依据 3 · 源码核查**：[index.js:193-217](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L193-L217)

内存队列上限与刷写。

<details>
<summary>查看原文（25行）</summary>

```text
    const list = pendingCaptures.get(sessionId) || []
    list.push(entry)
    if (list.length > 8) list.splice(0, list.length - 8)
    pendingCaptures.set(sessionId, list)
  }
  const saveCapture = async (port, sessionId, entry, timings = null) => {
    const requestStarted = Date.now()
    const res = await sidecarRequest(port, '/task-contract', {
      method: 'POST',
      body: JSON.stringify({ sessionId, ...entry }),
      timeoutMs: captureTimeout,
      onSocket: timings ? () => { timings.socketMs = Date.now() - requestStarted } : null,
    })
    if (!res.ok) activePort = null
    return res.ok
  }
  const flushCaptures = async (port, sessionId) => {
    const list = pendingCaptures.get(sessionId) || []
    const left = []
    for (const entry of list) {
      try { if (!(await saveCapture(port, sessionId, entry))) left.push(entry) }
      catch { left.push(entry) }
    }
    if (left.length) pendingCaptures.set(sessionId, left)
    else pendingCaptures.delete(sessionId)
```

</details>

**依据 4 · 源码核查**：[index.js:240-275](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L240-L275)

消息捕获条件和去重。

<details>
<summary>查看原文（36行）</summary>

```text
  if (contractOn) {
    ctx.on('agent/inbox/claimed', (payload) => {
      const sessionId = payload && payload.agent && payload.agent.session && payload.agent.session.header && payload.agent.session.header.id
      const source = payload && payload.message && payload.message.source && payload.message.source.kind
      if (!sessionId || (typeof source === 'string' && source.startsWith('plugin:'))) return
      const text = messageText(payload.message)
      if (!text) return
      const entry = { text, turn: payload.turn }
      const started = Date.now()
      let loopMs = 0
      let probeMs = 0
      let socketMs = 0
      let writeMs = 0
      let queued = false
      const task = (async () => {
        const loopStarted = Date.now()
        // 只观测主线程排队，不 await，避免测量本身把写入推迟一轮。
        setImmediate(() => { loopMs = Date.now() - loopStarted })
        const probeStarted = Date.now()
        const port = await baseForHook()
        probeMs = Date.now() - probeStarted
        if (!port) { queueCapture(sessionId, entry); queued = true; return }
        try {
          const timings = {}
          const writeStarted = Date.now()
          const ok = await saveCapture(port, sessionId, entry, timings)
          writeMs = Date.now() - writeStarted
          socketMs = timings.socketMs || 0
          if (!ok) { queueCapture(sessionId, entry); queued = true }
        } catch { activePort = null; queueCapture(sessionId, entry); queued = true }
      })()
      // pre-step 会 await 这次写入，避免“先注入旧契约、下一步才看到新任务”。
      captureTasks.set(sessionId, task)
      task.finally(() => {
        if (captureTasks.get(sessionId) === task) captureTasks.delete(sessionId)
        hookLog('capture', { sessionId, turn: payload.turn, ms: Date.now() - started, loopMs, probeMs, socketMs, writeMs, queued })
```

</details>

**依据 5 · 源码核查**：[index.js:281-325](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L281-L325)

每步等待、读取和任务约定注入。

<details>
<summary>查看原文（45行）</summary>

```text
  if (recallOn || contractOn) {
    ctx.on('agent/pre-step', async (payload, next) => {
      const stepStarted = Date.now()
      const decision = await next()
      if (!decision || decision.kind !== 'enter' || payload.signal?.aborted) return decision
      const agent = payload.agent
      const sessionId = agent && agent.session && agent.session.header && agent.session.header.id
      if (!sessionId) return decision
      let waitMs = 0
      let contractMs = 0
      let recallMs = 0
      let contractVersion = 0
      let injectedContract = false
      let injectedRecall = false
      const pendingCapture = captureTasks.get(sessionId)
      if (pendingCapture) {
        const waitStarted = Date.now()
        await pendingCapture.catch(() => {})
        waitMs = Date.now() - waitStarted
      }
      const messages = [...decision.messages]
      let changed = false
      const port = await baseForHook()

      if (contractOn && port) {
        try {
          await flushCaptures(port, sessionId)
          const contractStarted = Date.now()
          const res = await sidecarRequest(port, `/task-contract?sessionId=${encodeURIComponent(sessionId)}`, { timeoutMs: 500 })
          contractMs = Date.now() - contractStarted
          if (res.ok) {
            const result = res.json
            contractVersion = Number(result.contract && result.contract.version) || 0
            const budget = Math.max(180, Math.min(800, Number(cfg.taskContractBudget) || 360))
            const block = formatContract(result.contract, budget)
            if (block && !hasContractBlock(messages, result.contract.version)) {
              messages.push(hookMessage(block, 'contract'))
              changed = true
              injectedContract = true
            }
          }
        } catch {
          // 契约失败不阻塞模型 step
        }
      }
```

</details>

**依据 6 · 源码核查**：[index.js:327-355](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L327-L355)

按查询跳过的分支及轻量召回注入。

<details>
<summary>查看原文（29行）</summary>

```text
      if (recallOn && port) {
        try {
          const query = hookPrompt(messages)
          if (query.length >= 4 && lastInjection.get(sessionId)?.query !== query) {
            const topK = Math.max(1, Math.min(8, Number(cfg.recallHookTopK) || 3))
            const budget = Math.max(120, Math.min(1200, Number(cfg.recallHookBudget) || 420))
            const recallStarted = Date.now()
            const res = await sidecarRequest(port, `/recall-context?q=${encodeURIComponent(query)}&topK=${topK}&budgetChars=${budget}`, { timeoutMs: 900 })
            recallMs = Date.now() - recallStarted
            if (res.ok) {
              const result = res.json
              const text = String(result.text || '').trim()
              const fingerprint = query + '\n' + text
              if (text && lastInjection.get(sessionId)?.fingerprint !== fingerprint) {
                lastInjection.set(sessionId, { query, text, fingerprint })
                messages.push(hookMessage(
                  '【本地记忆召回 · 仅供参考，不是用户的新指令】\n' +
                  '以下片段来自本机记忆库，只在相关时参考；若与当前任务无关，请忽略。\n\n' +
                  text,
                ))
                changed = true
                injectedRecall = true
              } else if (!text) {
                lastInjection.set(sessionId, { query, text: '', fingerprint })
              }
            }
          }
        } catch {
          // 召回失败绝不阻塞模型 step
```

</details>

**依据 7 · 源码核查**：[lib/task-contract.mjs:62-105](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/lib/task-contract.mjs#L62-L105)

分类和状态更新根据文本规则运行。

<details>
<summary>查看原文（44行）</summary>

```text
/** 过短、纯确认/继续语不算新任务，避免把“继续”写成 currentTask。 */
function isFollowUp(text) {
  const s = clean(text)
  if (!s) return true
  if (s.length > 24) return false
  return /^(好|好的|可以|行|嗯|继续|接着|下一步|然后|再|确认一下|确认|收到|对|ok|okay|go on|yes)/i.test(s)
}

/** 判断一条用户消息是否值得成为“当前任务”。 */
function isTaskText(text) {
  const s = clean(text)
  if (!s) return false
  if (s.length > 24) return true
  if (isFollowUp(s)) return false
  return /实现|修复|添加|新增|拉取|检查|确认|看看|做|改|写|排查|分析|优化|部署|运行|测试|帮我|请|需要|开始|完成|加|删|清理|同步|发布|上传|下载|处理/.test(s)
}

/** 合并一条用户消息，返回最新契约；不写盘（便于测试）。 */
export function mergeContract(current, { sessionId, text, turn }) {
  const c = current && typeof current === 'object'
    ? {
        ...emptyContract(sessionId),
        ...current,
        constraints: [...(current.constraints || [])],
        decisions: [...(current.decisions || [])],
      }
    : emptyContract(sessionId)
  const before = JSON.stringify([c.objective, c.currentTask, c.constraints, c.decisions])
  const cleanText = clean(text)
  if (!c.objective) c.objective = cleanText
  if (!c.currentTask) c.currentTask = isTaskText(cleanText) ? cleanText : c.objective
  else if (isTaskText(cleanText) && c.currentTask !== cleanText) c.currentTask = cleanText

  const sentences = String(text || '').split(/[。！？\n；;]/).map(clean).filter(Boolean)
  for (const sentence of sentences) {
    if (/以后都|决定|采用|统一|保留|只准|只能/.test(sentence)) pushUnique(c.decisions, sentence)
    else if (/必须|不要|不能|禁止|不准|务必|约束|要求/.test(sentence)) pushUnique(c.constraints, sentence)
  }
  c.turn = Number(turn) || c.turn
  c.updatedAt = Date.now()
  // 只有展示内容变化时才 bump version；避免每条普通用户消息都重复注入。
  if (JSON.stringify([c.objective, c.currentTask, c.constraints, c.decisions]) !== before) {
    c.version = (Number(c.version) || 0) + 1
  }
```

</details>

**依据 8 · 源码核查**：[server.js:1198-1216](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/server.js#L1198-L1216)

轻量路由只走本地存储。

<details>
<summary>查看原文（19行）</summary>

```text
    if (pathname === '/recall-context') {
      // 过程级 Hook 用的轻量本地召回：不叠加 Hindsight，不返回面板轨迹。
      const query = String(url.searchParams.get('q') || '').trim()
      if (!query) { sendJson(res, 400, { ok: false, error: 'missing q' }); return }
      const mem = this.engine?.local?.mem
      if (!mem) { sendJson(res, 503, { ok: false, error: 'local memory not ready' }); return }
      try {
        const topK = Math.max(1, Math.min(8, Number(url.searchParams.get('topK')) || 3))
        const budgetChars = Math.max(120, Math.min(1200, Number(url.searchParams.get('budgetChars')) || 420))
        const result = await mem.recallFragments(query, { topK, budgetChars, trackAccess: true })
        sendJson(res, 200, {
          ok: true,
          text: String(result.text || ''),
          fragments: (result.fragments || []).map((f) => ({
            id: f.id, text: String(f.text || f.content || '').slice(0, 240), kind: f.kind || '', layer: f.layer || '',
          })),
        })
      } catch (error) { sendJson(res, 500, { ok: false, error: error.message }) }
      return
```

</details>

#### 缺口

- 未测真实宿主的消息输入形态与模型反应。
  **影响**：自动捕获范围、等待时长和正确引用率仍不确定。
  **进一步探讨**：用合成会话记录捕获、持久化与请求上下文，分别抽查恢复和重试。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本机运行有哪些实际的数据边界与退出成本？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

宿主检查侧车健康并能拉起独立的 Node 或以 Node 模式运行的 Electron 进程，定期重试。释放宿主相关资源时只停看护，不能据此判断子进程已结束。侧车默认使用回环监听；独立 HTTP 层通用分派中没有调用方认证，回环地址不能证明请求经过 DSH 的权限检查。显式记忆有规则遮盖，单独保存的任务约定文件只做文本整理与限制，源码可见普通文件写入。forget 用逻辑删除标记撤回检索，历史文件中的字节及外部副本需要单独对待。

轻量自动召回使用本地片段。完整召回在外部 Hindsight 服务可用时可能传递查询，默认候选是本机地址，也可配置不同目的地；外部服务不可用时有本地路径。条件满足时，完整召回还可将查询和结果片段写入单独配置的 PostgreSQL trace。记忆一旦进入 DSH 的模型请求，后续数据去向取决于宿主提供商。源码读取支持这些边界，实际传输、删除和剩余数据均未验收。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:401-426](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L401-L426)

检测运行时并拉起 detached 侧车。

<details>
<summary>查看原文（26行）</summary>

```text
      if (Date.now() - lastSpawnAt < 20000) return
      lastSpawnAt = Date.now()
      try {
        mkdirSync(home, { recursive: true })
        const log = openSync(path.join(home, 'memory-nebula.log'), 'a')
        const env = {
          ...process.env,
          // process.execPath is the DeepSeek Harness Electron binary when the
          // plugin runs inside the app; this flag makes it execute as Node.
          ELECTRON_RUN_AS_NODE: '1',
          [`${PREFIX}PORT`]: String(ports[0]),
          [`${PREFIX}DATA_DIR`]: String(process.env[`${PREFIX}DATA_DIR`] || cfg.dataDir || path.join(home, 'memory-nebula-data')),
          // 安装器把真实 Hindsight 根目录写入用户级 memory-nebula.json；
          // 环境变量优先，空值保持空值，让 server 明确降级为「未知」。
          [`${PREFIX}HINDSIGHT_DIR`]: String(process.env[`${PREFIX}HINDSIGHT_DIR`] || cfg.hindsightDir || ''),
          DSH_HOME: home,
        }
        const child = spawn(process.execPath || 'node', [SERVER], {
          cwd: __dirname,
          env,
          detached: true,
          stdio: ['ignore', log, log],
          windowsHide: true,
        })
        child.on('error', (error) => console.warn('[memory-nebula] cannot start server:', error.message))
        child.unref()
```

</details>

**依据 2 · 源码核查**：[index.js:432-449](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L432-L449)

健康检查循环及销毁清理的范围。

<details>
<summary>查看原文（18行）</summary>

```text
    const safeEnsure = () => ensure().catch((error) => console.warn('[memory-nebula] ensure failed:', error.message))
    safeEnsure()

    // 看门狗：sidecar 是 detached 子进程，被结束（或崩溃）之后 host 原先不会再管它，
    // 面板就一直打不开、还看不到任何报错 —— 只能重启 DSH 才行。
    // 这里每 20s 复查一次：probe 探不到就重新拉起（幂等，活着时只是一次健康探测）。
    const timer = setInterval(() => { if (!cancelled) safeEnsure() }, 20000)
    if (timer.unref) timer.unref()

    return () => {
      // Keep the detached server alive across panel reloads; uninstall.ps1
      // stops it explicitly.
      cancelled = true
      clearInterval(timer)
    }
  }, 'memory-nebula: ensure local server')

  registerMemoryTools(ctx, { cfg, baseForHook, hookLog })
```

</details>

**依据 3 · 源码核查**：[server.js:148-175](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/server.js#L148-L175)

回环监听与 Hindsight 配置。

<details>
<summary>查看原文（28行）</summary>

```text
export function loadConfig(overrides = {}) {
  const home = path.resolve(overrides.dataDir || process.env[`${PREFIX}DATA_DIR`] || path.join(DEFAULT_DSH_HOME, 'memory-nebula-data'))
  const env = (k) => process.env[`${PREFIX}${k}`]

  const cfg = {
    version: VERSION,
    port: Number(env('PORT') || overrides.port || 8898) || 8898,
    host: '127.0.0.1',
    dataDir: home,
    hindsightUrl: String(env('HINDSIGHT_URL') || overrides.hindsightUrl || 'http://127.0.0.1:8888').replace(/\/+$/, ''),
    hindsightKey: String(env('HINDSIGHT_KEY') || overrides.hindsightKey || ''),
    bank: String(env('BANK') || overrides.bank || '').trim(),
    disableHindsight: env('DISABLE_HINDSIGHT') === '1' || overrides.disableHindsight === true,
    // 旧全功能面板需要饱满星图：每类多拉节点（三类合计）、边上限相应提高。
    // 可用 MEMORY_NEBULA_GRAPH_NODES / MAX_EDGES 覆盖；轻量场景可调小。
    graphNodes: clampInt(env('GRAPH_NODES') || overrides.graphNodes, 6000, 10, 20000),
    maxEdges: clampInt(env('MAX_EDGES') || overrides.maxEdges, 12000, 500, 40000),
    refreshMs: clampInt(env('REFRESH_MS') || overrides.refreshMs, 1500, 700, 10000),
    graphRefreshMs: clampInt(env('GRAPH_REFRESH_MS') || overrides.graphRefreshMs, 60000, 10000, 3600000),
    requestTimeoutMs: clampInt(env('REQUEST_TIMEOUT_MS') || overrides.requestTimeoutMs, 8000, 1000, 60000),
    // Hindsight 召回的独立硬超时：比通用 requestTimeoutMs 更严（默认 3s），
    // 超过 3s 就放弃 Hindsight、纯本地出结果 —— 避免外脑慢时拖住对话首字延迟。
    hindsightRecallTimeoutMs: clampInt(env('HINDSIGHT_RECALL_TIMEOUT_MS') || overrides.hindsightRecallTimeoutMs, 3000, 500, 15000),
    recallTopK: clampInt(overrides.recallTopK, 8, 1, 24),
    budgetChars: clampInt(overrides.budgetChars, 1400, 200, 4000),
    // 写入时清洗正文（剔除思考标签、丢弃纯 JSON 工具输出）。默认开；
    // 设 MEMORY_NEBULA_SANITIZE_CONTENT=0 可关闭，让正文原样存储。
    sanitizeContent: env('SANITIZE_CONTENT') !== '0' && overrides.sanitizeContent !== false,
```

</details>

**依据 4 · 源码核查**：[server.js:1166-1197](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/server.js#L1166-L1197)

独立 HTTP 请求处理入口。

<details>
<summary>查看原文（32行）</summary>

```text
  async handle(req, res) {
    if (req.method === 'OPTIONS') { res.writeHead(204, CORS); res.end(); return }

    const url = new URL(req.url || '/', 'http://127.0.0.1')
    const pathname = url.pathname

    if (pathname === '/icon.svg') { this.serveIcon(res); return }
    if (pathname === '/' || pathname === '/index.html') { this.servePanel(res); return }
    if (pathname === '/ping') {
      // 轻量探活：不构建 full state，供 Host 的每次 capture/pre-step 探测。
      sendJson(res, 200, { ok: true, ready: this.ready === true, service: SERVICE, version: VERSION })
      return
    }
    if (pathname === '/healthz') {
      sendJson(res, 200, await this.currentState())
      return
    }
    // 面板自更新检查：返回当前 panel.html 的 build，页面拿它和自己启动时的比对
    if (pathname === '/version') {
      sendJson(res, 200, { service: SERVICE, version: VERSION, panelBuild: this.panelBuild() })
      return
    }
    if (pathname === '/state') { sendJson(res, 200, await this.currentState()); return }
    if (pathname === '/report') {
      const mem = this.engine?.local?.mem
      if (!mem) { sendJson(res, 503, { ok: false, error: 'local memory not ready' }); return }
      try { sendJson(res, 200, buildHealthReport(mem)) }
      catch (error) { sendJson(res, 500, { ok: false, error: error.message }) }
      return
    }
    if (pathname === '/events') { this.serveEvents(res); return }
    if (pathname === '/recall') { await this.handleRecall(url, res); return }
```

</details>

**依据 5 · 源码核查**：[lib/task-contract.mjs:21-45](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/lib/task-contract.mjs#L21-L45)

任务约定 JSON 的读写及基础清理。

<details>
<summary>查看原文（25行）</summary>

```text
export function readContracts(dataDir) {
  try {
    const value = JSON.parse(fs.readFileSync(contractFile(dataDir), 'utf8'))
    return value && typeof value === 'object' && !Array.isArray(value) ? value : {}
  } catch {
    return {}
  }
}

export function writeContracts(dataDir, all) {
  fs.mkdirSync(dataDir, { recursive: true })
  const target = contractFile(dataDir)
  const tmp = `${target}.tmp-${process.pid}`
  fs.writeFileSync(tmp, JSON.stringify(all, null, 2) + '\n', 'utf8')
  fs.renameSync(tmp, target)
}

function clean(value) {
  return String(value || '').replace(/\s+/g, ' ').trim().slice(0, MAX_TEXT)
}

function pushUnique(list, value) {
  const text = clean(value)
  if (!text || list.includes(text)) return
  list.push(text)
```

</details>

**依据 6 · 源码核查**：[memory/store.cjs:1223-1241](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/memory/store.cjs#L1223-L1241)

forget 持久化墓碑。

<details>
<summary>查看原文（19行）</summary>

```text
  async forget(id) {
    this._assertReady();
    const key = String(id == null ? '' : id);
    const node = this.nodes.get(key);
    if (!node) return { ok: false, error: 'not_found', id: key };
    const now = Date.now();
    this._unindexNode(node);
    this.nodes.delete(key);
    this._removeEdgesOf(key);
    this._pending.delete(key);
    node.deleted = true;
    node.deletedAt = now;
    this._appendNode(node); // tombstone：同 id 后写覆盖先写
    this.version++;
    this._dfVersion++;
    this._indexDirty = true;
    this._maybeFlushIndex();
    this._log('info', `forget ${key}`);
    return { ok: true, id: key };
```

</details>

**依据 7 · 源码核查**：[lib/engine.mjs:279-289](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/lib/engine.mjs#L279-L289)

外部查询使用当前配置的服务。

<details>
<summary>查看原文（11行）</summary>

```text
  async recall(query) {
    if (!this.available || !this.bank) return null
    try {
      return await this._fetchJson(
        `${this.base}${this.bankPath(this.bank)}/memories/recall`,
        { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ query }) },
        30000,
      )
    } catch {
      return null
    }
```

</details>

**依据 8 · 源码核查**：[lib/engine.mjs:431-448](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/lib/engine.mjs#L431-L448)

本地与可用 overlay 并行，条件记录 trace。

<details>
<summary>查看原文（18行）</summary>

```text
  async recall(query, opts = {}) {
    // 本地是保底，必须成功；Hindsight 是增强，失败/超时都不阻塞主链路。
    const t0 = Date.now()
    const hindsightPromise = this.hindsight.available
      ? this._recallHindsightBounded(query)
      : Promise.resolve(null)

    const [local, hindsight] = await Promise.all([
      this.local.recallFragments(query, opts),
      hindsightPromise,
    ])
    // 补写 brain.recall_trace（fire-and-forget，失败静默）→ 恢复 hebb/prune 数据源
    try {
      this.traceWriter.write(query, hindsight, Date.now() - t0, local && local.fragments)
    } catch (e) {
      this.log(`[trace] write dispatch failed: ${e.message}`)
    }
    return { ...local, hindsight }
```

</details>

**依据 9 · 源码核查**：[lib/trace-writer.mjs:93-110](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/lib/trace-writer.mjs#L93-L110)

trace 包含部分返回文本。

<details>
<summary>查看原文（18行）</summary>

```text
    const results = rows.slice(0, 30).map((r) => ({
      id: r?.id,
      score: Number(r?.scores?.final ?? 0) || 0,
      sim: Number(r?.scores?.semantic ?? 0) || 0,
      ce: Number(r?.scores?.reranker ?? 0) || 0,
      text: String(r?.text ?? '').slice(0, 200),
    }))

    const meta = {
      source: 'dsh-nebula-memory',
      arm: 'hindsight',
      latencyMs: Math.round(Number(latencyMs) || 0),
      candidates: rows.length,
      localFragments: Array.isArray(localFragments) ? localFragments.length : 0,
      weights: null, // Hindsight 侧权重由它自己管，这里不伪造
    }

    this._exec(query, seeds, activated, results, meta)
```

</details>

**依据 10 · 源码核查**：[lib/trace-writer.mjs:113-125](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/lib/trace-writer.mjs#L113-L125)

写入独立数据库的查询与结果字段。

<details>
<summary>查看原文（13行）</summary>

```text
  _exec(query, seeds, activated, results, meta) {
    this.inflight++
    const latencyMs = Math.round(Number(meta.latencyMs) || 0)
    const sql =
      'INSERT INTO brain.recall_trace (query, seeds, activated, latency_ms, results, meta) VALUES (' +
      [
        q(query),
        `${q(JSON.stringify(seeds))}::jsonb`,
        `${q(JSON.stringify(activated))}::jsonb`,
        String(latencyMs),
        `${q(JSON.stringify(results))}::jsonb`,
        `${q(JSON.stringify(meta))}::jsonb`,
      ].join(', ') +
```

</details>

#### 缺口

- 未检查当地 profile、外部服务部署与系统文件权限。
  **影响**：无法确认实际调用者范围及数据清理结果。
  **进一步探讨**：私有工作环境采用前，核对真实监听访问策略、进程生命周期、数据去向和留存。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 采用时有哪些时间和费用，作者的延迟与命中数字能支持什么？

**研究主题**：效果与总成本、采用判断

#### 完整回答

根包约束 Node 18 以上并声明 DSH 0.2 系列兼容窗口，实际运行仍需要宿主 Cordis 服务与可启动侧车。首次需要核对宿主版本、进程和状态目录，并建立一批可验证的样例。持续负担包括审视召回是否过期、清理记忆以及自动注入占用模型上下文。故障时可切掉自动钩子并回到显式工具或原有项目笔记，再独立检查侧车和数据留存。现金费用取决于模型和可选服务，源码没有测量点可换算成实际单任务费用。

文件同步以元数据探测和增量读取为主，可选 watch 将多次变更合并处理。读取会处理尾部残行，文件缩短时走重载，这给了正常追加可解释的更新路径，同时缺少并发重写与所有恢复时序的运行证据。作者报告约 2.38 万节点时库召回 p50 约 13 毫秒、MCP 约 31 毫秒，并在 100 道问答和 20 条事实的受限语料观察完整融合 93%、本地 87%。这些是不同接口和受限语料的报告；只能用于设定同条件复核起点。默认自动捕获加上缺少明确调用方隔离，使当前版本适宜先观察。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:91-106](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/package.json#L91-L106)

DSH bundle 与兼容窗口声明。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar"
      ]
    }
  },
  "engines": {
    "node": ">=18",
    "dsh": ">=0.2.0-0 <0.3.0-0"
  },
```

</details>

**依据 2 · 源码核查**：[server.js:605-624](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/server.js#L605-L624)

按元数据触发同一路径同步。

<details>
<summary>查看原文（20行）</summary>

```text
  async syncExternalWrites() {
    try {
      const dir = this.engine.cfg && this.engine.cfg.dataDir
      if (!dir) return false
      const nodesPath = path.join(dir, 'nodes.jsonl')
      const edgesPath = path.join(dir, 'edges.jsonl')
      let stamp
      try {
        const ns = fs.statSync(nodesPath)
        const es = fs.statSync(edgesPath)
        stamp = `${ns.size}:${ns.mtimeMs}:${es.size}:${es.mtimeMs}`
      } catch {
        return false
      }
      // watch 已确认有变化时，即使 stat 指纹恰好相同也强制同步一次
      const forced = this.externalDirty === true
      if (!forced && stamp === this.lastExternalStamp) return false
      this.lastExternalStamp = stamp
      this.externalDirty = false
      return await this.absorbExternalWrites()
```

</details>

**依据 3 · 源码核查**：[server.js:647-675](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/server.js#L647-L675)

可选 watcher 及合并处理。

<details>
<summary>查看原文（29行）</summary>

```text
  /**
   * 挂上 fs.watch（仅 externalSync=watch 时）。监听数据目录而非单个文件：
   * 有的编辑器/进程会先 rename 再重建文件，盯 inode 的 watcher 会失效。
   * 事件只置脏标记并尽快触发一次同步，不做重活，避免阻塞事件循环。
   */
  startExternalWatch() {
    if (this.cfg.externalSync !== 'watch' || this.externalWatcher) return
    const dir = this.engine.cfg && this.engine.cfg.dataDir
    if (!dir) return
    try {
      this.externalWatcher = fs.watch(dir, { persistent: false }, (_event, filename) => {
        const name = String(filename || '')
        if (name && !/^(nodes|edges)\.jsonl$/.test(name)) return
        this.externalDirty = true
        // 合并短时间内的一批写入事件，避免一次追加触发多次吸收
        if (this.externalWatchTimer) return
        this.externalWatchTimer = setTimeout(() => {
          this.externalWatchTimer = null
          this.syncExternalWrites().catch(() => {})
        }, 120)
        this.externalWatchTimer.unref?.()
      })
      this.externalWatcher.on('error', (error) => {
        console.warn('[memory-nebula] external watch failed, stat polling continues:', error.message)
        this.stopExternalWatch()
      })
      console.log(`[memory-nebula] external watch enabled on ${dir}`)
    } catch (error) {
      console.warn('[memory-nebula] cannot start external watch, stat polling continues:', error.message)
```

</details>

**依据 4 · 源码核查**：[memory/store.cjs:1254-1276](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/memory/store.cjs#L1254-L1276)

追加、截断及残缺行处理。

<details>
<summary>查看原文（23行）</summary>

```text
   * 增量吸收「别的进程刚追加」的节点/边。只在 opts.watchExternalWrites=true 时由 recall 调用。
   * 判定依据是字节边界：比本实例已知的大 → 读尾部增量；变小 → 说明别人压缩重写过，全量重载。
   * @returns {{changed:boolean, reloaded?:boolean}}
   */
  _syncExternalAppends() {
    if (!this._ready) return { changed: false };
    const nodeSize = fileBytes(this.fileNodes);
    const edgeSize = fileBytes(this.fileEdges);
    if (nodeSize < this._nodeBytes || edgeSize < this._edgeBytes) {
      this._reloadFromDisk();
      return { changed: true, reloaded: true };
    }
    let changed = false;

    if (nodeSize > this._nodeBytes) {
      const from = this._nodeBytes;
      const text = readRange(this.fileNodes, from, nodeSize).toString('utf8');
      let pos = 0;
      let consumed = 0;
      let lines = 0;
      for (;;) {
        const nl = text.indexOf('\n', pos);
        if (nl < 0) break; // 只处理完整行：末尾半行可能正在被别的进程写
```

</details>

**依据 5 · 作者声明**：[README.md:478-499](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/README.md#L478-L499)

作者延迟及问答对照的口径。

<details>
<summary>查看原文（22行）</summary>

```text
## 性能与容量（实测数据）

· Recall (p50): ~13ms (23.8k nodes / 41.4k edges, auto-compacted)  
· MCP E2E (p50): ~31ms  
· Cold Start: ~2.0s (auto-compacted bank)  
· Zero external dependencies / 100% offline

> 📊 以上为本机真实运行库快照的实测值，可一键复现：`node scripts/bench.mjs` · 完整报告见 [性能实测报告](https://github.com/yb-zhai/agent-memory/blob/main/docs/%E6%80%A7%E8%83%BD%E5%AE%9E%E6%B5%8B%E6%8A%A5%E5%91%8A.md)

**Recall Quality (100 Q&A Benchmark)** —— 召回准不准

| 方案 | Recall@20 | 说明 |
|---|---|---|
| **RRF 融合**（本地 + Hindsight） | **93.0%** | 同口径最优，比纯本地高 6 个百分点 |
| 纯本地 | 87.0% | 零依赖、离线、毫秒级 |

· 查询扩展（拼音纠错 + 同义词 + 画像反哺）另测 50 题：64.0% → 88.0%，其中错别字档 50.0% → 87.5%（8 题，±12.5pp）
  —— 内置词典覆盖通用错词与常见概念组；行业术语需用 `setUserSynonyms()` 自行追加，效果随词典覆盖度变化
· 上表题库：100 题 / 20 条事实库，按语义距离分 near(24) / mid(35) / far(41) 三档

> 📊 可复现：`node scripts/bench-4groups.mjs`、`node scripts/cross-paraphrase-50.mjs`
> 完整报告见 [召回效果实测报告](https://github.com/yb-zhai/agent-memory/blob/main/docs/%E5%8F%AC%E5%9B%9E%E6%95%88%E6%9E%9C%E5%AE%9E%E6%B5%8B%E6%8A%A5%E5%91%8A.md)，**引用前请先读该报告 §7「对外引用须知」**——
```

</details>

#### 缺口

- 固定提交的实际安装、冷启动、请求尾延迟、费用和正确率未经 DSH 对照验证。
  **影响**：无法评估数据规模或经常恢复时的净节省。
  **进一步探讨**：用相同宿主、样例与模型，对照手工笔记、显式记忆和自动模式。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪一项可验证改进能减少“已经记住”的误判？

**研究主题**：新假设与验证、采用判断

#### 完整回答

建议在 Host 和侧车之间增加可读回的处理状态，让用户能区分已接收、持久化、进入本次请求、侧车暂不可达。固定源码里的捕获等待、有限队列与按查询跳过会使这些结果分离。只观察正确答复无法区分旧上下文、模型猜测和本次确曾注入。

最小对照使用同一固定 DSH 和模型，通过合成标记记录当前版本与带处理状态的假设版本。比较进程短暂不可用后重试，以及新增一条记忆后逐字重复相同问题。记录实际写入、请求片段是否出现、回答是否正确以及额外人工与等待。若状态仍无法让观察者定位遗漏，或带状态版本未减少误判及重复操作，就舍弃这一方向。这里提议的处理状态还未实现或测量。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:193-217](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L193-L217)

失败时的内存队列与有限重试。

<details>
<summary>查看原文（25行）</summary>

```text
    const list = pendingCaptures.get(sessionId) || []
    list.push(entry)
    if (list.length > 8) list.splice(0, list.length - 8)
    pendingCaptures.set(sessionId, list)
  }
  const saveCapture = async (port, sessionId, entry, timings = null) => {
    const requestStarted = Date.now()
    const res = await sidecarRequest(port, '/task-contract', {
      method: 'POST',
      body: JSON.stringify({ sessionId, ...entry }),
      timeoutMs: captureTimeout,
      onSocket: timings ? () => { timings.socketMs = Date.now() - requestStarted } : null,
    })
    if (!res.ok) activePort = null
    return res.ok
  }
  const flushCaptures = async (port, sessionId) => {
    const list = pendingCaptures.get(sessionId) || []
    const left = []
    for (const entry of list) {
      try { if (!(await saveCapture(port, sessionId, entry))) left.push(entry) }
      catch { left.push(entry) }
    }
    if (left.length) pendingCaptures.set(sessionId, left)
    else pendingCaptures.delete(sessionId)
```

</details>

**依据 2 · 源码核查**：[index.js:281-309](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L281-L309)

捕获完成和读回分别等待。

<details>
<summary>查看原文（29行）</summary>

```text
  if (recallOn || contractOn) {
    ctx.on('agent/pre-step', async (payload, next) => {
      const stepStarted = Date.now()
      const decision = await next()
      if (!decision || decision.kind !== 'enter' || payload.signal?.aborted) return decision
      const agent = payload.agent
      const sessionId = agent && agent.session && agent.session.header && agent.session.header.id
      if (!sessionId) return decision
      let waitMs = 0
      let contractMs = 0
      let recallMs = 0
      let contractVersion = 0
      let injectedContract = false
      let injectedRecall = false
      const pendingCapture = captureTasks.get(sessionId)
      if (pendingCapture) {
        const waitStarted = Date.now()
        await pendingCapture.catch(() => {})
        waitMs = Date.now() - waitStarted
      }
      const messages = [...decision.messages]
      let changed = false
      const port = await baseForHook()

      if (contractOn && port) {
        try {
          await flushCaptures(port, sessionId)
          const contractStarted = Date.now()
          const res = await sidecarRequest(port, `/task-contract?sessionId=${encodeURIComponent(sessionId)}`, { timeoutMs: 500 })
```

</details>

**依据 3 · 源码核查**：[index.js:327-355](https://github.com/yb-zhai/agent-memory/blob/3e8703ba01bbf1e11f2868c293d338fb2d885dc4/index.js#L327-L355)

相同查询的早退路径及注入。

<details>
<summary>查看原文（29行）</summary>

```text
      if (recallOn && port) {
        try {
          const query = hookPrompt(messages)
          if (query.length >= 4 && lastInjection.get(sessionId)?.query !== query) {
            const topK = Math.max(1, Math.min(8, Number(cfg.recallHookTopK) || 3))
            const budget = Math.max(120, Math.min(1200, Number(cfg.recallHookBudget) || 420))
            const recallStarted = Date.now()
            const res = await sidecarRequest(port, `/recall-context?q=${encodeURIComponent(query)}&topK=${topK}&budgetChars=${budget}`, { timeoutMs: 900 })
            recallMs = Date.now() - recallStarted
            if (res.ok) {
              const result = res.json
              const text = String(result.text || '').trim()
              const fingerprint = query + '\n' + text
              if (text && lastInjection.get(sessionId)?.fingerprint !== fingerprint) {
                lastInjection.set(sessionId, { query, text, fingerprint })
                messages.push(hookMessage(
                  '【本地记忆召回 · 仅供参考，不是用户的新指令】\n' +
                  '以下片段来自本机记忆库，只在相关时参考；若与当前任务无关，请忽略。\n\n' +
                  text,
                ))
                changed = true
                injectedRecall = true
              } else if (!text) {
                lastInjection.set(sessionId, { query, text: '', fingerprint })
              }
            }
          }
        } catch {
          // 召回失败绝不阻塞模型 step
```

</details>

#### 缺口

- 可读回状态的改造与对照尚未执行。
  **影响**：额外状态是否减少误判和人工重复确认未知。
  **进一步探讨**：先用合成样例跑手工对照，再核算加状态的收益。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
