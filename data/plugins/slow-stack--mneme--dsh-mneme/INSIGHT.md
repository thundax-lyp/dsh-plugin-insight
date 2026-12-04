# dsh-mneme

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1e0a44a](https://github.com/slow-stack/mneme/tree/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme)

<!-- BEGIN META -->
[![GitHub ★ 268](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=268&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/slow-stack/mneme) [![npm 30d 13,709](https://img.shields.io/static/v1?label=npm+30d&message=13%2C709&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@modusensus/dsh-mneme) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@modusensus/dsh-mneme)
<!-- END META -->

> **功能**：为 DSH 提供本地跨会话记忆、可编辑 Markdown 镜像、自动提炼及多路检索，并提供可选知识库。

> **亮点**：[Q02](#research-q02) 和 [Q04](#research-q04) 表明，数据库与镜像、注入步骤各有独立状态，反思候选还显式保留成熟条目。

> **主要限制**：[Q03](#research-q03) 表明，默认不会启动作用域硬过滤，应用层检索选择无法代替独立隔离。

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
  - [Q01 · 什么时候值得加跨会话记忆层？](#detail-section-11)
  - [Q02 · 写入、镜像和注入的状态能否相互证明？](#detail-section-12)
  - [Q03 · 作用域与可选知识库能不能当隔离边界？](#detail-section-13)
  - [Q04 · 长期维护如何对待新旧记忆冲突？](#detail-section-14)
  - [Q05 · 如何先确定有效增量并撤回？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长期维护同一项目的开发者，可基于一个可丢弃样例库核对跨会话约束。

维护项目源文档并显式读取已有约束，仍是口径简单、可人工核验的基线。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆写入和查询 | 保存并寻找项目约束 | 受配置和作用域限制 |
| Markdown 镜像 | 便于人工核对 | 同步阶段可失败 |
| 可选知识库 | 上层按配置提供查询 | 当前试用聚焦默认记忆 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| SQLite 和宿主 | 是 | 写入及注入 | 保持源文档 |
| 嵌入和模型 | 相应模式需要 | 检索及可选提炼 | 核对实际降级 |
| 独立 Profile | 试用时 | 限制样例作用域 | 不混生产库 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 固定 | 开发者确认空样例库及公开材料 | 记录当前工作区与模型去向 |
| 对照 | 从第二个会话核对一项历史约束 | 能定位当前原文 |
| 退出 | 关自动注入并回手工文件 | 验证任务恢复正常 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 持久库与模型环境 | 可丢弃 Profile 和配置 | 费用未知 |
| 持续 | 推理和存储资源 | 对照历史约束 | 无实测时长 |
| 失败恢复 | 可能重索引或手工维护 | 核对库与镜像 | 回滚未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 跨会话召回 | 宿主注入已挂载 | 任务质量的提升 |
| 成熟记忆 | 候选留额度 | 矛盾判断准确率 |
| 分层配置 | 开关与路径可查 | 数据隔离与总成本 |

> **思考**：[Q03](#research-q03) 表明，默认不会启动作用域硬过滤，应用层检索选择无法代替独立隔离。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q02](#research-q02) 和 [Q04](#research-q04) 表明，数据库与镜像、注入步骤各有独立状态，反思候选还显式保留成熟条目。

区分数据库事务、镜像同步、缓存过滤和人工冲突决策，便于各自确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 表明，默认不会启动作用域硬过滤，应用层检索选择无法代替独立隔离。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 仅以公开样例核对跨会话一致性，发现混域或陈旧记录抢占时退出自动注入并恢复手工文档。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持记忆读写、镜像和可选注入；长期任务效果与跨范围数据边界未运行验证。

- 已检查：作者 README、包清单、源码路径 dsh-mneme/README.md、dsh-mneme/package.json、dsh-mneme/cordis.patch.yml、dsh-mneme/src/index.js、dsh-mneme/src/service.js、dsh-mneme/src/inject.js、dsh-mneme/src/config.js、dsh-mneme/src/tools.js、dsh-mneme/src/dream.js、dsh-mneme/src/diary/compose.js 及固定范围 inventory；组件：dsh-mneme。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码和旧档案；未执行数据导入、模型调用、进程或目标插件。
- 下一步：同一公开约束以手工文档和插件对照，核对来源、版本、工作区和退出成本。

**分析版本**

- **仓库**：[slow-stack/mneme](https://github.com/slow-stack/mneme)
- **版本号**：0.18.0（[固定提交 1e0a44a](https://github.com/slow-stack/mneme/tree/1e0a44aa9c2532ae3909edc2df6c771ed580ff80)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提议为每条可见约束保留来源、时间与作用域回执，用同一任务的事实错误率检验。

同一公开约束以手工文档和插件对照，核对来源、版本、工作区和退出成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 13 | 3272 | 2425 | 609 | — |
| .md | source | 19 | 6812 | — | — | 297198 |
| .js | source | 280 | 138436 | 91169 | 41999 | — |
| .js | test | 289 | 89522 | 70516 | 11875 | — |
| .mjs | test | 1 | 25 | 15 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=15&color=737b86&logo=github)](https://github.com/slow-stack/mneme/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 77](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=77&color=737b86&logo=github)](https://github.com/slow-stack/mneme/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 72](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=72&color=737b86&logo=github)](https://github.com/slow-stack/mneme/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：历史项目约束如何进入新 DSH 会话，新增写入和反思机制怎样改变可靠性与负担？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么时候值得加跨会话记忆层？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

维护持续数周的项目时，上一会话确认的约束、关键决定和被排除方案往往需要在新会话复用。合格结果是模型在正确项目找到现行依据并能回到原文验证，且不把过时或他项目建议当当前事实。原本可维护项目 Markdown 并在每轮手工附上。插件让宿主可自动选择候选、保留正式库和可编辑镜像，并提供可选知识库。意义是减少不确定的人工搜索，而不保证自动总结正确；若内容规模小或很敏感，人工明确读原文件更容易控制。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-mneme/src/index.js:738-762](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/index.js#L738-L762)

自动注入与工具接入分别挂载。

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.inject(["systemPrompt"], (promptCtx) => {
    if (cfg.autoInject) {
      disposers.push(createInjector(promptCtx, service, settings, cfg, preInjectGate, sessionGate, choroInject, profileFacts.factsProvider));
    }
  });

  // #249 N3：压缩边缘双落点。触发靠宿主自己落的压缩事件（订阅 + pre-step 追加），
  // 不需要 systemPrompt / tools 的任何能力，所以不塞进上面的 inject 回调；父／子
  // 闸门在挂载点判一次，与 inject.js 共用同一个 injectChildEnabled 判据。
  if (cfg.autoInject && injectChildEnabled(cfg, "continuityRescueEnabled")) {
    disposers.push(createContinuityRescue(ctx, store, sessionGate));
  }

  // 知识库第二层（契约 §3.4）：装配与开关无关（createKb 只建对象，读侧零 IO），闸在
  // 路由与工具两层——这样「没开」（409）与「没装配」（503）在对外两面都是可区分的。
  // 位置必须在 tools/api 两处消费点之前：cordis 的 inject 回调可能在任一之后才触发，
  // 在消费点里现建就会造出第二份实例（两份缓存、两套 dispose）。
  const kb = createKb({ store, embedder, cfg });
  disposers.push(() => kb.dispose?.());

  ctx.inject(["tools"], (toolsCtx) => {
    // choro（M1）：只读查询对象，chorographyEnabled 关着时工具压根不注册（闸在
    // createTools 的 hiddenTools，与 organizeEnabled 同款反向语义）。
    disposers.push(createTools(toolsCtx, service, cfg, embedder, sessionGate, createChoroQueries({ store }), kb));
  });
```

</details>

**依据 2 · 源码核查**：[dsh-mneme/src/service.js:1425-1457](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/service.js#L1425-L1457)

事务提交之后存在镜像与通知步骤。

<details>
<summary>查看原文（33行）</summary>

```text
  function transaction(fn) {
    store.db.exec("BEGIN");
    txDepth++;
    // #372: 记住本层事务开始时的队列深度——回滚时截断回这里。本层（及更深的
    // 嵌套层）入队的抽取随回滚一并丢弃，外层已提交未 drain 的条目不受牵连。
    const baseline = pendingEntity.length;
    // distill-tx-embed-gap: 嵌入队列用同一套基线机制，与实体抽取保持一致。
    const embedBaseline = pendingEmbed.length;
    let committed = false;
    try {
      const result = fn();
      store.db.exec("COMMIT");
      committed = true;
      return result;
    } catch (error) {
      try { store.db.exec("ROLLBACK"); } catch { /* store may be closed */ }
      // 回滚：丢弃本层入队的抽取请求，绝不对已回滚的行抽实体（CodeRabbit
      // 复审抓出：仅靠 committed 门挡 drain 时，回滚条目会滞留队列、被下一个
      // 成功事务误抽）。外层未提交的条目在 baseline 之前，原样保留。
      pendingEntity.length = baseline;
      // distill-tx-embed-gap: 同理，绝不给已回滚的行嵌向量。
      pendingEmbed.length = embedBaseline;
      throw error;
    } finally {
      txDepth--;
      // Sync failures are surfaced, not swallowed (peer blocker 2): the mirror
      // debt was already recorded by markMirrorDirty inside syncMirror, so a
      // restart recovers — but the operator must see it now, not after restart.
      const syncResult = syncMirror();
      if (!syncResult?.success && !syncResult?.deferred) {
        logger?.warn?.("mirror sync failed after transaction:", syncResult?.error);
      }
      notifyWrite();
```

</details>

#### 缺口

- 缺少合格任务对照
  **影响**：不能量化搜寻与复核节约
  **进一步探讨**：用同一历史项目约束，分别以人工文件与插件做对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写入、镜像和注入的状态能否相互证明？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

写入批次由 SQLite 事务包围；回滚丢弃本批排队的实体抽取和嵌入，镜像则在事务之后尝试同步，失败留下诊断而不是将 Markdown 当作已经一致。注入从当前模型步骤读取输入，按会话查作用域、轮换窗口和候选预算，读取已缓存向量和可选的注入前门控状态，然后才生成本轮结果。冷缓存可能沿原始候选线继续，不能把附带审核管线视作每次都完成审核。需分别检查库内记录、Markdown 和真实提示是否命中。自动写入及目视检查之间存在额外运行成本。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-mneme/src/service.js:1425-1459](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/service.js#L1425-L1459)

数据库回滚、外置镜像及任务清理的边界。

<details>
<summary>查看原文（35行）</summary>

```text
  function transaction(fn) {
    store.db.exec("BEGIN");
    txDepth++;
    // #372: 记住本层事务开始时的队列深度——回滚时截断回这里。本层（及更深的
    // 嵌套层）入队的抽取随回滚一并丢弃，外层已提交未 drain 的条目不受牵连。
    const baseline = pendingEntity.length;
    // distill-tx-embed-gap: 嵌入队列用同一套基线机制，与实体抽取保持一致。
    const embedBaseline = pendingEmbed.length;
    let committed = false;
    try {
      const result = fn();
      store.db.exec("COMMIT");
      committed = true;
      return result;
    } catch (error) {
      try { store.db.exec("ROLLBACK"); } catch { /* store may be closed */ }
      // 回滚：丢弃本层入队的抽取请求，绝不对已回滚的行抽实体（CodeRabbit
      // 复审抓出：仅靠 committed 门挡 drain 时，回滚条目会滞留队列、被下一个
      // 成功事务误抽）。外层未提交的条目在 baseline 之前，原样保留。
      pendingEntity.length = baseline;
      // distill-tx-embed-gap: 同理，绝不给已回滚的行嵌向量。
      pendingEmbed.length = embedBaseline;
      throw error;
    } finally {
      txDepth--;
      // Sync failures are surfaced, not swallowed (peer blocker 2): the mirror
      // debt was already recorded by markMirrorDirty inside syncMirror, so a
      // restart recovers — but the operator must see it now, not after restart.
      const syncResult = syncMirror();
      if (!syncResult?.success && !syncResult?.deferred) {
        logger?.warn?.("mirror sync failed after transaction:", syncResult?.error);
      }
      notifyWrite();
      // #372: 补跑事务内排队的实体抽取——只在 COMMIT 成功后（此时 txDepth 已归零，
      // scheduleEntityExtraction 走正常触发路径）。嵌套事务的内层提交不 drain
```

</details>

**依据 2 · 源码核查**：[dsh-mneme/src/inject.js:601-637](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/inject.js#L601-L637)

实际步骤查询与注入门控在同步渲染阶段使用缓存。

<details>
<summary>查看原文（37行）</summary>

```text
        // #617：liveStepQuery 而不是 lastUserQuery——宿主在 step 末尾才 append
        // user/message，而注入在这之前求值，只看事件流会拿到上一轮的输入。
        const stepQuery = resolveStepQuery(ctx);
        const query = stepQuery.text;
        if (query) prefetchQueryVector(query);
        const queryVector = queryVectorCache.get(query);
        // v0.8.0 A3：scope 随请求解析（解析器恒返回对象，身份取不到时两维为
        // null）；硬过滤与软加权的门控都在 injectCandidates 内——strict 看
        // strictScope，软加权看 scopeEnabled 且至少一维可解析（issue #339）。
        const scope = resolveSessionScope(ctx);
        // Issue #205：跨轮轮换——最近 N 个查询轮次注入过的 id 本轮不再优先。
        const sessionId = ctx?.agent?.session?.id ?? "_";
        const rotate = recentInjectedIds(sessionId, query);
        // rotateWindow 随集合一起传入：候选池按 maxItems×(N+1) 扩容——窗口要的
        // 牌比既有 maxItems×2 池多时，轮换才有新鲜牌可换（#205 补测）。
        // Issue #239（第 5 项）：注入条数的查询自适应（默认关）。确定性强的话题收缩
        // 条数、模糊话题维持上限——单向收缩，绝不越过 maxInjectedItems；判据只看查询
        // 本身，不做额外检索（先探针检索等于白付一次 fuseRecall）。
        const maxItems = config.injectUncertaintyAdaptive === true
          ? adaptiveInjectBudget(query, baseMaxItems)
          : baseMaxItems;
        // #249 第一批：pin 池统计走可选出参，不动 injectCandidates 的数组契约。
        const pinnedStats = {};
        // Issue #380：注入前判定（preInjectGate）由 injectCandidates **内部**消费——
        // 判定与滤除必须发生在它的 touchRecalled / recall 记账之前（#380 评审：与
        // strictScope 同纪律，见 service.js 的「闸门还必须在 touchRecalled 之前」）。
        // pin 池（#249 逐字保真）与 graphHint 线索行豁免由 service 侧按同口径切出。
        // 渲染同步约束 → 闸门是 async prefetch + cache、同步消费：缓存命中当帧生效
        // （enforce 滤除 / observe 记账），冷缓存首帧降级为原样注入、下一轮同 key
        // 渲染生效——防线故障永不阻塞注入。帧状态经 gateStats 出参带回（同 pinnedStats
        // 的出参口径），这里只读它做面板快照。
        const gateStats = {};
        const candidates = service.injectCandidates({ query, queryVector, maxItems, threshold, scope, rotate, rotateWindow: rotationTurns, pinnedStats, gate, gateStats });
        const pinnedShown = Math.max(0, pinnedStats.shown ?? 0);
        const gateFrame = gateStats.frame ?? null;
        // #249：pin 条目不进轮换历史——它们每轮固定前置，记进去只会占满轮换
        // 窗口、挤掉情景候选的新鲜度（验收：pin 不参与跨轮轮换）。
```

</details>

#### 缺口

- 未验证落盘异常、热重启与提示输出
  **影响**：未证实三者在每个时刻一致
  **进一步探讨**：用短文本分别检查记录、重启后的镜像和真实注入内容

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 作用域与可选知识库能不能当隔离边界？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

默认不自动标注作用域，也不启用严格过滤。启用后仍要核对行是否有标注以及当前会话能否正确解析，其中全局内容可见。对保密或多租户部署，不能把搜索排序和应用层作用域当成独立数据隔离。记忆工具对已提供会话作用域施加可见性；知识库和仓库知识地图是不同可选模块，按配置挂载后有各自的 API 和操作成本。例如知识地图可继续保留工具而关闭文字注入，面板主动更新可能改动工作区。新增配置合并时，路由键的非空持久值优先，同时明确空值回落组合配置；仍要核对实际有效的嵌入或模型去向。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-mneme/src/config.js:1183-1207](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/config.js#L1183-L1207)

默认行为、全局行与显式硬过滤限制。

<details>
<summary>查看原文（25行）</summary>

```text
  // --- scope: v0.8.0 A1 存储层（issue #17）--------------------------------
  // 总开关默认关：关闭时写入不标注 scope、去重维持 (type, title) 现状，行为
  // 逐字节不变。开启后**两条写入路径都自动盖章**（*_scope_source='auto'）：
  // ① 工具调用（tools.js：memory_save / memory_update，显式参数改标 'explicit'）
  // ② 机器提炼（summarize.js：会话蒸馏；合并进既有行时不盖章，作用域属于那一行
  //    原来被提炼出来的语境——v0.9.0 补，此前只有工具路径盖章，于是「项目记忆」
  //    在库里几乎不存在）。
  // 两路的值同源：agent 维取 session header 的 agentPreset，workspace 维取
  // registry 反查的 canonical path（header.cwd 兜底，取不到 NULL——解析绝不阻塞
  // 写入），去重键扩展为 (type, title, agent_scope, workspace_scope, sensitivity)。
  // 检索侧加权/过滤在 A2/A3 落地。
  // 也走 feature_flags（FEATURE_FLAG_BOOLEANS 白名单），面板可启停=线上回滚开关。
  scopeEnabled: z.boolean().default(false),
  // strictScope（A3）：硬过滤模式。关闭=A2 软隔离（他 scope 降权保留可见，
  // 检索与注入排序同权重，issue #339 补齐注入通道）；
  // 开启后检索/注入/list/get 按 issue #17 四象限可见性公式硬过滤——带他 scope
  // 的记忆完全不可见，未标注（NULL）恒可见；当前会话某维度解析不到时该维度
  // 带标注的记忆一律不可见（fail-closed：身份不明只见全局）。依赖 scopeEnabled
  // 打开才有意义（没有写入标注就无可过滤维度），但独立成键：可先开标注积累
  // 数据、观察 A2 加权质量后再切硬过滤。
  strictScope: z.boolean().default(false),
  // 硬墙名单（2026-11-15）：列在这里的工作区，写入时直接把 workspace_scope_source
  // 落成 explicit，而不是 auto。
  //
  // 为什么需要它：strictScope 的硬墙只对 explicit 来源生效（见 service.js 的
```

</details>

**依据 2 · 源码核查**：[dsh-mneme/src/tools.js:80-85](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/tools.js#L80-L85)

工具侧严格规则只在提供 scope 时附加可见性。

```text
// flag 关或会话 scope 未解析出（flag 关时解析器返回 null）→ 空对象不过滤；
// scope 为 {null,null}（匿名会话）时照传——store 侧 fail-closed 只放行未标注行。
function strictVisibility(config, scope) {
  if (config?.strictScope !== true || !scope) return {};
  return { visibility: { agentScope: scope.agent_scope, workspaceScope: scope.workspace_scope } };
}
```

**依据 3 · 源码核查**：[dsh-mneme/src/config.js:1165-1181](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/config.js#L1165-L1181)

知识地图功能与文字注入分档单独设置。

<details>
<summary>查看原文（17行）</summary>

```text
  // 本键仍**不进 LIGHT_MODE_OFF**，但理由收窄成一句：它是「是否启用这个子系统」，
  // 不是「每轮付多少」。轻量档要付的是下面那条 chorographyInject（把档位压成
  // off）——两层分开，用户才能在轻量档里保留工具、只关掉每轮那块文本。
  chorographyEnabled: z.boolean().default(false),

  // 开局注入档位（M3，spec §7）：off / light / full，默认 light。
  // light ≤8 行（模块名 + 文件数 + 页状态 + 页路径，按「还有 N 个」明说截断）；
  // full 列全部模块；off 不注入但工具照旧可用。
  // 为什么是枚举而不是布尔：spec 原文就是三档，「开了但只给 6 行」与「全给」是两种
  // 用法，布尔键表达不了；跟随 chorographyEnabled 隐式开又会丢掉「留工具、去文本」
  // 这个组合。
  // 为什么写作 z.union([z.const(...)]) 而不是 z.enum：与 summarizeDedupeMode 同款，
  // 全仓枚举键统一这一种写法（z.enum 的报错文案与既有键不一致）。
  // 轻量档**不进 LIGHT_MODE_OFF**：那张表对平铺键一律赋 false，枚举键进去会得到与
  // schema 不符的 false，而 false !== "off" 时注入照样渲染——静默失效比不关更糟。
  // 轻量档的压制改在消费侧（src/wiki/inject.js 的 resolveInjectTier 判 lightMode）。
  chorographyInject: z.union([z.const("off"), z.const("light"), z.const("full")]).default("light"),
```

</details>

**依据 4 · 源码核查**：[dsh-mneme/src/config.js:1338-1352](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/config.js#L1338-L1352)

知识库、面板更新和会话无痕存在各自开关。

<details>
<summary>查看原文（15行）</summary>

```text
  // 过期的仓库在面板上直接刷新（POST /choro/run 的 refresh）。默认关：一次 T0 重跑
  // 会扫整个仓库并重写 .chorography/ 下的页面，属于「改动工作区」的动作，不该在
  // 没人要求时被面板顺手触发。
  chorographyAutoRefresh: z.boolean().default(false),
  // 面板发起 T1（POST /choro/t1）。默认**开**：这是面板闭环的主路径，关掉等于面板
  // 上那个按钮永远是死的；真花钱的那一步仍由用户点按钮触发，且有
  // chorographyEnabled 总闸在前面。需要「只读面板」的部署可以单独关它。
  chorographyT1FromPanel: z.boolean().default(true),
  // kb 子系统（知识库问答，B 线实现）的总闸。本车道只登记键与白名单，接线由后续
  // 车道做——先有键才能让 /features 稳定暴露 false，客户端不至于静默少键。
  kbEnabled: z.boolean().default(false),

  // #539 逐会话无痕：总开关默认关，保持旧用户行为；子代理选择器默认开，但总开关
  // 未开时不生效。手动名单是精确的 session id 匹配。
  sessionGateEnabled: z.boolean().default(false),
```

</details>

**依据 5 · 源码核查**：[dsh-mneme/src/index.js:264-280](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/index.js#L264-L280)

路由配置合并及空持久键回落。

<details>
<summary>查看原文（17行）</summary>

```text
  const routeOverrides = routeKeyOverrides(rawCfg, flags);
  const flatFlags = {};
  const nestedFlags = {};
  for (const [key, value] of Object.entries(flags)) {
    const dot = key.indexOf(".");
    if (dot > 0) {
      const objKey = key.slice(0, dot);
      const subKey = key.slice(dot + 1);
      nestedFlags[objKey] = { ...(nestedFlags[objKey] ?? {}), [subKey]: value };
    } else {
      if (value === "" && FEATURE_FLAG_ROUTE_STRINGS.includes(key)) continue;
      flatFlags[key] = value;
    }
  }
  const cfg = { ...applyLightModePreset({ ...rawCfg, lightMode }), ...flatFlags };
  for (const [objKey, sub] of Object.entries(nestedFlags)) {
    cfg[objKey] = { ...(cfg[objKey] ?? {}), ...sub };
```

</details>

#### 缺口

- 未逐路验证私密数据与外部服务去向
  **影响**：不能保证不同插件入口都受相同隔离
  **进一步探讨**：以可丢弃数据逐个查看召回、自动注入与模型路由

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 长期维护如何对待新旧记忆冲突？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

反思环节为够老的记忆预留候选容量，混合候选在有向量时仍先保留成熟组，防止更新判断完全落在刚写入的条目。该机制改善的是待评估对象的覆盖，而非证实模型会作出正确判断。模型生成判断后仍需用户核对；手动处理冲突会按胜方是否活跃决定能否更新，取代链与冲突账本状态同事务写入。日记生成没有素材时不冒充当天已完成，能否再次执行仍取决于素材和对应触发。知识库、重算、反思和日记组合越多，复核成本越高。现阶段不能从候选记忆量或通过一次冲突操作推断最终建议质量。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-mneme/src/dream.js:1268-1297](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/dream.js#L1268-L1297)

按创建时间保留成熟条目。

<details>
<summary>查看原文（30行）</summary>

```text
    } else if (matureShare > 0) {
      const minAgeHours = Number.isFinite(config.reflectionUpdateMinAgeHours)
        ? config.reflectionUpdateMinAgeHours
        : 24;
      const nowMs = Date.now();
      const recentIds = new Set(recentWindow.map((m) => m.id));
      const keepRecent = Math.max(1, maxSize) - matureShare;
      const recentPart = recentWindow.slice(0, keepRecent);
      const maturePart = memories
        .filter((m) => !recentIds.has(m.id))
        .map((m) => ({ m, age: memoryAgeHours(m, nowMs) }))
        .filter((x) => typeof x.age === "number" && x.age >= minAgeHours)
        // 成熟的里面优先挑「最近还被动过」的：同样是老记忆，刚被更新的那条更可能
        // 还重要。age 只用来过闸，不参与排序。
        .sort((a, b) => windowSort(a.m, b.m))
        .slice(0, matureShare)
        .map((x) => x.m);
      windowMemories = [...recentPart, ...maturePart];
      matureIdsForWindow = new Set(maturePart.map((m) => m.id));
      // 成熟名额没填满时，空出来的位置**还给近期记忆**：窗口的承诺是「取满
      // maxSize 条」（除非库本身不够），不能因为「今天库里没有够老的记忆」就把
      // 窗口从 200 缩到 180——那会让「最近发生了什么」莫名其妙地少看 20 条。
      if (maturePart.length < matureShare) {
        const shortfall = matureShare - maturePart.length;
        const taken = new Set(windowMemories.map((m) => m.id));
        for (const m of recentWindow) {
          if (shortfall <= 0 || windowMemories.length >= Math.max(1, maxSize)) break;
          if (taken.has(m.id)) continue;
          windowMemories.push(m);
        }
```

</details>

**依据 2 · 源码核查**：[dsh-mneme/src/dream.js:1322-1345](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/dream.js#L1322-L1345)

混合选择保留成熟组并汇入相似候选。

<details>
<summary>查看原文（24行）</summary>

```text
    let selected = windowMemories;
    if ((config.dreamCandidateMode ?? "window") === "hybrid" && semantic?.embedder && semantic?.vectorIndex) {
      const extra = await hybridCandidateMembers(memories, config, semantic, logger);
      if (extra.length > 0) {
        const cap = Math.max(
          Math.max(1, maxSize),
          Number.isInteger(config.dreamCandidateMax) && config.dreamCandidateMax > 0 ? config.dreamCandidateMax : 0
        );
        const merged = [];
        const seen = new Set();
        const take = (m) => {
          if (seen.has(m.id)) return;
          seen.add(m.id);
          merged.push(m);
        };
        // ① 成熟记忆先落座：它们只占 maxSize/4 以内的名额，且是 update 的唯一目标。
        const matureIds = new Set(matureIdsForWindow);
        for (const m of windowMemories) {
          if (merged.length >= cap) break;
          if (matureIds.has(m.id)) take(m);
        }
        // ② 向量组按原优先级占位（成组进来才凑得成对）。
        for (const m of extra) {
          if (merged.length >= cap) break;
```

</details>

**依据 3 · 源码核查**：[dsh-mneme/src/service.js:3445-3462](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/service.js#L3445-L3462)

手工确认先检查胜方，相关写入同事务。

<details>
<summary>查看原文（18行）</summary>

```text
        //    要么两条都成，要么都不成。
        const keepRow = store.getById(keep);
        if (!keepRow || keepRow.archived === true) {
          return { ok: false, error: "winner-missing" };
        }
        let chained = false;
        try {
          store.runAtomically(() => {
            chained = store.supersedeChain(drop, keep);
            store.setConflictLedgerStatus(a, b, "superseded");
          });
        } catch (error) {
          // 事务回滚后两条都没写，状态仍是 open——如实报错，不假装成功。
          return { ok: false, error: "write-failed", detail: String(error && error.message ? error.message : error) };
        }
        return { ok: true, status: "superseded", chained };
      }
      // "both" / null：两条都成立。不落链，只把这一对从 open 摘出来——注入侧
```

</details>

**依据 4 · 源码核查**：[dsh-mneme/src/diary/compose.js:383-406](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/diary/compose.js#L383-L406)

无素材不推进当日完成状态。

<details>
<summary>查看原文（24行）</summary>

```text
      // 必须是两个 reason，不能都写成 no-material。
      //
      // #795 复审（CodeRabbit）：**没写成就不推进 lastDate**。
      //
      // 原来这里无条件写 `lastDate: today`，于是自动轮当天再也不会重试——
      // 第 284 行的 `if (!manual && !roll.roll) return skip("already-written")`
      // 会把它挡在门外。手动轮不受影响（`manual` 绕过那个闸门），所以这个 bug
      // 只在自动轮上现形，而且症状是「今天没日记」而不是报错。
      //
      // 真实场景：inbox 目录暂时不可读（QQ 桥接没起、盘符没挂），自动轮跑一次
      // 记下「今天写过了」，下午 inbox 恢复了也不会再试。用户只会看到今天空着。
      //
      // 推进 lastDate 是「这一天已经被处理过」的承诺，只有真的写出正文才能给
      // （见下面第 523 行的成功路径）。这里只记原因，不动 lastDate。
      if (inboxProblem && !gatedBy) {
        return skip(inboxProblem.reason, {
          inboxDir: inboxProblem.inboxDir,
          scanned: collected.scanned,
          ignored: collected.ignored,
          source: source.kind,
          hasSession: !!session
        });
      }
      return skip(gatedBy ?? "no-material", { scanned: collected.scanned, ignored: collected.ignored, source: source.kind });
```

</details>

#### 缺口

- 缺少长期对实际任务的对照
  **影响**：无法量化反思、日记及检索各自收益和支出
  **进一步探讨**：用可预知的过时约束覆盖新旧冲突，核对决策与产物

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何先确定有效增量并撤回？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

适合在独立 Profile 的可丢弃样例库做小范围研究：同一公开任务用手工文件和插件各完成数次，核对引用正确、决策未串项目、人工修改次数和现行约束遵循情况。首次要备份数据并确定 Node、供给模型与持久配置；持续要验证输出及影响数据路径，自动提炼、巩固和镜像维护均可能引入额外成本。若另一项目的记录进入输出、历史陈旧提示压过当前文档，或关掉插件后任务结果反而更确定，则暂停自动注入，使用原文件。可检验的改进是为纳入的约束显示原文哈希、时间版本和作用域，实际任务对照它是否降低过期事实错误，而不是提高命中数。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-mneme/src/inject.js:610-637](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/inject.js#L610-L637)

注入已可识别作用域和候选诊断，是增量回执的接入点。

<details>
<summary>查看原文（28行）</summary>

```text
        const scope = resolveSessionScope(ctx);
        // Issue #205：跨轮轮换——最近 N 个查询轮次注入过的 id 本轮不再优先。
        const sessionId = ctx?.agent?.session?.id ?? "_";
        const rotate = recentInjectedIds(sessionId, query);
        // rotateWindow 随集合一起传入：候选池按 maxItems×(N+1) 扩容——窗口要的
        // 牌比既有 maxItems×2 池多时，轮换才有新鲜牌可换（#205 补测）。
        // Issue #239（第 5 项）：注入条数的查询自适应（默认关）。确定性强的话题收缩
        // 条数、模糊话题维持上限——单向收缩，绝不越过 maxInjectedItems；判据只看查询
        // 本身，不做额外检索（先探针检索等于白付一次 fuseRecall）。
        const maxItems = config.injectUncertaintyAdaptive === true
          ? adaptiveInjectBudget(query, baseMaxItems)
          : baseMaxItems;
        // #249 第一批：pin 池统计走可选出参，不动 injectCandidates 的数组契约。
        const pinnedStats = {};
        // Issue #380：注入前判定（preInjectGate）由 injectCandidates **内部**消费——
        // 判定与滤除必须发生在它的 touchRecalled / recall 记账之前（#380 评审：与
        // strictScope 同纪律，见 service.js 的「闸门还必须在 touchRecalled 之前」）。
        // pin 池（#249 逐字保真）与 graphHint 线索行豁免由 service 侧按同口径切出。
        // 渲染同步约束 → 闸门是 async prefetch + cache、同步消费：缓存命中当帧生效
        // （enforce 滤除 / observe 记账），冷缓存首帧降级为原样注入、下一轮同 key
        // 渲染生效——防线故障永不阻塞注入。帧状态经 gateStats 出参带回（同 pinnedStats
        // 的出参口径），这里只读它做面板快照。
        const gateStats = {};
        const candidates = service.injectCandidates({ query, queryVector, maxItems, threshold, scope, rotate, rotateWindow: rotationTurns, pinnedStats, gate, gateStats });
        const pinnedShown = Math.max(0, pinnedStats.shown ?? 0);
        const gateFrame = gateStats.frame ?? null;
        // #249：pin 条目不进轮换历史——它们每轮固定前置，记进去只会占满轮换
        // 窗口、挤掉情景候选的新鲜度（验收：pin 不参与跨轮轮换）。
```

</details>

**依据 2 · 源码核查**：[dsh-mneme/src/service.js:1448-1457](https://github.com/slow-stack/mneme/blob/1e0a44aa9c2532ae3909edc2df6c771ed580ff80/dsh-mneme/src/service.js#L1448-L1457)

镜像同步有明确失败诊断，支持回退时逐项观察。

<details>
<summary>查看原文（10行）</summary>

```text
    } finally {
      txDepth--;
      // Sync failures are surfaced, not swallowed (peer blocker 2): the mirror
      // debt was already recorded by markMirrorDirty inside syncMirror, so a
      // restart recovers — but the operator must see it now, not after restart.
      const syncResult = syncMirror();
      if (!syncResult?.success && !syncResult?.deferred) {
        logger?.warn?.("mirror sync failed after transaction:", syncResult?.error);
      }
      notifyWrite();
```

</details>

#### 缺口

- 未实施可追踪事实回执
  **影响**：不能确认减少错误且维护成本可接受
  **进一步探讨**：比较同一项目约束变更前后的模型结果、人工核对和错误引用次数

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
