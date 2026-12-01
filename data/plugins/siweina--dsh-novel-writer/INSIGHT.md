# dsh-novel-writer

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[2008ce4](https://github.com/siweina/dsh-novel-writer/tree/2008ce48508d7ae78e7e828106ee2c45033383d8)

<!-- BEGIN META -->
[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/siweina/dsh-novel-writer) [![npm 30d 8,366](https://img.shields.io/static/v1?label=npm+30d&message=8%2C366&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-writer) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-writer)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中整理小说设定与章节资料、追加草稿，并用风格量化和跨章检查辅助改稿。

> **亮点**：[Q01](#research-q01) 将参考章节、开写清单和草稿确认带入同一任务。[Q02](#research-q02) 提供可复看的指标、参照及结构候选。

> **主要限制**：[Q02](#research-q02) 测量和候选不能代理审美。[Q01](#research-q01) 模型实际提交和草稿账本仍需回读。[Q03](#research-q03) 回收不替代备份。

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
  - [Q01 · 连载作者怎样从上一章材料到本章草稿，并保持人工确认的机会？](#detail-section-11)
  - [Q02 · 量化和资料审计究竟判断什么，哪些仍由作者决定？](#detail-section-12)
  - [Q03 · 什么条件适合在副本里开始试用，发现稿件或资料异常如何退出？](#detail-section-13)
  - [Q04 · 按章固定证据和人工反馈，能否提升改稿收益而不压低风格变化？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要续写长篇并手工复核跨章设定、草稿和改稿建议的作者。

作者可用文本编辑器、版本控制和手工设定表完成任务；插件集中整理部分重复证据，但需要检查输出范围和写入边界。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 开写包 | 整理参考章节和约束 | 受预算和资料缺失影响 |
| 草稿镜像 | 记录段落和确认节点 | 依赖实际提交，回读镜像 |
| 风格与跨章检查 | 发现可复核候选 | 不替代审美及内容判断 |
| 书库回收 | 保存移除后的部分恢复依据 | 仍需独立备份 |

**流程与依赖**

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 声明范围的 DSH、Node 和工具 | 需要 | 装载章节工具 | 回普通编辑器 |
| 书稿副本与可写独立草稿目录 | 试用需要 | 对照、追加和防误写 | 暂停写入 |
| 随包模型及 WASM | 语义模式需要 | 语义匹配 | 报告不可用，使用其他已核对入口 |

| 步骤 | 执行者与动作 | 成功判据 |
| --- | --- | --- |
| 准备 | 作者备份两章并核对参照 | 可从原件恢复 |
| 写作 | 试开写包及少量草稿 | 只追加到镜像并手工确认 |
| 改稿与结束 | 用一条有依据的建议复测 | 对照并保留作者选择 |

| 阶段 | 现金和资源成本 | 人工投入 | 已知与未知 |
| --- | --- | --- | --- |
| 首次 | 磁盘和推理资源未测 | 备份并整理设定 | 需固定目录 |
| 持续 | 草稿、索引和宿主资源未知 | 排查候选及重复提示 | 作品效果无对照 |
| 退出 | 备份与回收占用未知 | 对照恢复内容 | 未执行维护场景 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 启写 | 带预算的材料和清单 | 设定覆盖及最终质量 |
| 草稿 | 镜像追加和程序阈值 | Agent 提交完整性与异常恢复 |
| 改稿 | 指标、参照与诊断候选 | 作者接受率和节时 |

> **思考**：[Q02](#research-q02) 测量和候选不能代理审美。[Q01](#research-q01) 模型实际提交和草稿账本仍需回读。[Q03](#research-q03) 回收不替代备份。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将参考章节、开写清单和草稿确认带入同一任务。[Q02](#research-q02) 提供可复看的指标、参照及结构候选。

章节材料输出披露截断与参照范围；草稿按工具追加并单独记录状态，仍需验证异常中断后的完整性。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 测量和候选不能代理审美。[Q01](#research-q01) 模型实际提交和草稿账本仍需回读。[Q03](#research-q03) 回收不替代备份。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 在小书稿副本观察资料和草稿，保持正文备份。[Q02](#research-q02) 不用量化分数替代判断，异常时停下并回编辑器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持按章聚合、镜像追加、参考测量及选定资料的回收处理。未测效果和运行一致性。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/brief.js、lib/tools/writing.js、lib/tools/style.js、lib/embedding.js、lib/tools/continuity.js、lib/bookdelete.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对宿主实际接线和代表性的写作、量化、语义与移除。未执行代码、真实书稿、宿主或 MCP 分发入口。
- 下一步：使用授权可弃副本比较人工整理与辅助流程，看提交内容、作者选择和回退后文件是否匹配。

**分析版本**

- **仓库**：[siweina/dsh-novel-writer](https://github.com/siweina/dsh-novel-writer)
- **版本号**：8.3.1（[固定提交 2008ce4](https://github.com/siweina/dsh-novel-writer/tree/2008ce48508d7ae78e7e828106ee2c45033383d8)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 把章节证据和作者选择纳入复测，检查是否减少重复查证又保留风格变化。

使用授权可弃副本比较人工整理与辅助流程，看提交内容、作者选择和回退后文件是否匹配。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 19 | 5040 | 4010 | 756 | — |
| .md | source | 16 | 6348 | — | — | 135463 |
| .js | source | 93 | 55707 | 44507 | 9951 | — |
| .mjs | test | 51 | 29384 | 23100 | 3885 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/siweina/dsh-novel-writer/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/siweina/dsh-novel-writer/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/siweina/dsh-novel-writer/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断连载作者能否在 DSH 中保存章节草稿、对照设定并复核改稿，同时保留正式正文与可恢复资料。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 连载作者怎样从上一章材料到本章草稿，并保持人工确认的机会？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

作者想续写仍有未回收伏笔和风格约束的作品，可让宿主注册的章节工具生成开写包。准备把上一章问题、处方、子句和参照分优先级排列，在预算不足时披露未装填项，再返回参考来源和可能缺失。实时草稿工具以调用传入的文本追加到专门镜像，按程序阈值累计并生成是否继续的询问文本。这里是工具提交后的保存与提示，不保证模型必每段执行或将问题及时展示。相比人工整理表和聊天复制，能合并章节资料、记录段落与控制点，结果仍须确认镜像完整及正式正文可区分。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:206-234](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/index.js#L206-L234)

宿主实际注册开写包、风格与草稿工具。

<details>
<summary>查看原文（29行）</summary>

```text
    registerNovelBooks(regCtx, config);
    registerNovelChapters(regCtx, config);
    registerNovelRead(regCtx, config);
    registerNovelKeywords(regCtx, config);
    registerNovelNewChapter(regCtx, config);
    // v5.0.0：开写包（动笔前装配材料）——紧跟新建章节，因为它的典型调用时机就是"要写下一章了"
    registerNovelChapterBrief(regCtx, config);
    // v6.2.0：必用词表——开写包的下游配套（开写包注入词表硬清单，词表负责登记与成稿审计）
    registerNovelLexicon(regCtx, config);
    registerNovelImport(regCtx, config);
    registerNovelSentenceAnalysis(regCtx, config);
    registerNovelSentenceConfig(regCtx, config);
    registerNovelStyleCheck(regCtx, config);
    // v5.0.0：改稿台（诊断转待办 + 复测）——紧跟风格自检，二者是"判定"与"行动"的关系
    registerNovelFixPlan(regCtx, config);
    registerNovelPlot(regCtx, config);
    registerNovelSettings(regCtx, config);
    registerNovelStyleReport(regCtx, config);
    registerNovelSummary(regCtx, config);
    registerNovelContinuityCheck(regCtx, config);
    registerNovelSemanticSearch(regCtx, config);
    registerNovelOutline(regCtx, config);
    // v6.6.0：诊断（读事件日志 + 体检，把"看不出来的错"讲成人话）
    registerNovelDiagnose(regCtx, config);
    // v6.8.0：按书删除（正文 + 创作资料 + 全部关联资料，移入回收站可恢复）
    registerNovelDeleteBook(regCtx, config);
    // v7.3.0：实时聊天写作的草稿镜像（逐段只追加，正式章节在确认前不动）
    registerNovelDraft(regCtx, config);
  } finally {
```

</details>

**依据 2 · 源码核查**：[lib/brief.js:1295-1309](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/brief.js#L1295-L1309)

章节材料按优先级装填并披露截断。

<details>
<summary>查看原文（15行）</summary>

```text
  // v7.0.0：增强包按总预算装填（上一章遗留/症状处方 > 子句框架 > 动作链），超预算截断并披露
  const enhanceState = { budget: budget.enhanceChars, used: 0, truncated: 0 };
  const enhanceLines = [];
  for (const it of prevIssues) enhanceLines.push({ group: "prevChapterIssues", text: "【上一章遗留】" + it.title + "：" + it.detail, payload: it });
  for (const it of symptomPrescriptions) enhanceLines.push({ group: "symptomPrescriptions", text: "【本章处方】" + it.text, payload: it });
  for (const it of clauseFrames) enhanceLines.push({ group: "clauseFrames", text: "【欠账·" + it.label + "】" + it.clause + " → " + it.format, payload: it });
  for (const it of chainPkg.chains) enhanceLines.push({ group: "actionChains", text: "【动作颗粒度·参照】" + it, payload: it });
  const keptEnhance = fitEnhance(enhanceLines, enhanceState);
  if (enhanceState.truncated > 0) {
    // v7.3.1 修（#42）：文案与 break 语义对齐——超预算即停，后面全是优先级更低的内容（不再有低优先项越位）。
    degraded.push("增强包超出本章预算（" + budget.enhanceChars + " 字），优先级靠后的 " + enhanceState.truncated + " 条未装填（按优先级顺序装填，超预算即停）");
  }
  const pickEnhance = function (group) {
    return keptEnhance.filter((k) => k.group === group).map((k) => k.payload);
  };
```

</details>

**依据 3 · 源码核查**：[lib/brief.js:1332-1346](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/brief.js#L1332-L1346)

附参照范围、清单和降级信息。

<details>
<summary>查看原文（15行）</summary>

```text
    baselineScope: baselineScope.scope,
    baselineMode: baselineScope.mode,
    anchors,
    skeletons,
    // v7.0.0（v2.1 模块 2/3/4/6）：动笔前的"近距护航"材料。全部可空数组，渲染时按需出段。
    actionChains: pickEnhance("actionChains"),
    clauseFrames: pickEnhance("clauseFrames"),
    prevChapterIssues: pickEnhance("prevChapterIssues"),
    symptomPrescriptions: pickEnhance("symptomPrescriptions"),
    // 参照集来源：custom = 用户勾了标杆章；all-unverified = 全书（可能含续写章，degraded 里另有一句披露）
    referenceProvenance,
    lastVerdict,
    avoid,
    plan: { previousState, goal, checklist },
    degraded: [...new Set(degraded)]
```

</details>

**依据 4 · 源码核查**：[lib/tools/writing.js:701-740](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/tools/writing.js#L701-L740)

追加镜像、处理待确认字数并保存账本。

<details>
<summary>查看原文（40行）</summary>

```text
      const root = resolveRoot(config, args, exec);
      const { key, dir, file, stateFile } = targetOf(root, book, args);
      const text = requiredString(args, "text");
      // v7.3.0：阈值由**用户配置**决定（状态里的 chatThreshold，未填则用默认 400），仍在程序侧判定
      const featState = await readSentenceState();
      const threshold = featState.chatThreshold ?? CHAT_PROMPT_THRESHOLD_CHARS;
      // v7.3.1 修（#14）：读账本 → 追加镜像 → 写回账本必须是一个事务（withFileTx，与 settings/summary
      // 等写工具同源）。旧版三步毫无保护：同章两个 commit 并发时各读同一份旧账本、后写覆盖先写，
      // 段号与字数计数丢失，pending 队列也会错位（正文虽都写进去了，账本却对不上）。
      return await withFileTx(stateFile, async function () {
        const meta = await loadMeta(stateFile, file);

        // ① 程序负责落盘：只 append，永不重写（重复段落也照写）
        await mkdir(dir, { recursive: true });
        const segmentIndex = meta.segments + 1;
        const stamp = new Date().toISOString().replace("T", " ").slice(0, 19);
        await appendFile(file, "## 第" + segmentIndex + "段 · " + stamp + "\n\n" + text + "\n\n", "utf8");

        // ② 程序负责计数与判定（AI 不参与）
        meta.segments = segmentIndex;
        meta.totalChars += text.length;
        meta.pending.push(text);
        meta.pendingChars += text.length;
        const reached = meta.pendingChars >= threshold;
        // v7.3.0 修正：本批真实累计字数（触发时会清零，不能拿清零后的值当"本批已累计"上报——
        // 那会把 162 字报成 150 字，看起来像"恰好等于阈值"，实际是略超）
        let batchChars = meta.pendingChars;
        let combinedText = "";
        let question = "";
        if (reached) {
          combinedText = meta.pending.join("\n\n");
          question = "这一段（本批合并 " + meta.pending.length + " 段 / 共 " + meta.pendingChars + " 字，程序阈值 " + threshold + " 字）写得对不对？\n\n"
            + combinedText
            + "\n\n对就继续写下一段；哪里不对请直接说，我按你说的改。";
          meta.prompts += 1;
          meta.pending = [];
          meta.pendingChars = 0;
        }
        meta.updatedAt = new Date().toISOString();
        await atomicWriteJson(stateFile, meta);
```

</details>

#### 缺口

- 未测真实 Agent 是否每段提交工具或正确展示等待。
  **影响**：不能用草稿工具存在这一点替代用户逐段确认。
  **进一步探讨**：用可弃短章走三段提交和人工拒绝，对照镜像、回复与正文。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 量化和资料审计究竟判断什么，哪些仍由作者决定？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

风格工具针对选定章节生成量化指标，将目标排除出比较集合，按相似场景选择参照，并带出使用范围和偏差。查无合适样本或语义失败会记录不可用状态；审计工具另从章节文本和契约核对，不必把数值当作质量本身。语义增强用随包本地模型及 WASM，会有初始化错误和冷却重试。跨章诊断产出候选，例如登记人物长期不出现，应由作者评估是否刻意安排。六维及相似性不能证明情节合理或表达更强。需要比较固定任务中人工同意的改动，而不是让阈值自动决定作品风格。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tools/style.js:691-725](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/tools/style.js#L691-L725)

排除目标并选场景基线，报告测量和判据。

<details>
<summary>查看原文（35行）</summary>

```text
        semantic = { enabled: false, note: "语义增强未启用（纯规则模式）" };
      }
      // v3.0.0：文笔六维基线对照（新章 vs 其他章 μ/σ，支持用户容差）
      let metric = null;
      if (metricErr) {
        metric = { enabled: false, note: "六维测量失败：" + String(metricErr).slice(0, 80) };
      } else {
        try {
          const otherFiles = new Set(others.map((ch) => ch.file));
          const excluding = (allPerCh ?? []).filter((pc) => pc.file !== target.file && otherFiles.has(pc.file));
          if (excluding.length > 0) {
            const enrichedExcluding = enrichPerChapterScenes(excluding, textByFile);
            const targetMetrics = measureStyleMetrics(targetText).metrics;
            const scenePick = selectSceneBaseline({ text: targetText, metrics: targetMetrics }, enrichedExcluding);
            // v6.2.0 修正（旧清单第 12 条）：容差改调 core.buildTolerance——**全插件唯一实现**
            // （fixplan.js / brief.js 均调用，含 sampleCount<3 时 max(recTol,25%) 的小样本下限，
            // 并承接侧边栏 styleTolerance）。旧版用「含本章的全书基线」的 recTol 自算且无下限，
            // 同一章会出现「style_check 出带 / fix_plan 0 项待办」的互相矛盾结论。
            const tol = buildTolerance(scenePick.baseline, scenePick.items.length, null, state.styleTolerance);
            const judge = judgeAgainstBaseline(targetMetrics, scenePick.baseline, tol);
            metric = {
              enabled: true,
              baseline: scenePick.baseline,
              metrics: targetMetrics,
              verdicts: judge.verdicts,
              outCount: judge.outCount,
              skippedDims: judge.skippedDims,
              summary: judge.summary,
              sceneBand: {
                band: scenePick.band,
                label: scenePick.label,
                dialogueRatio: scenePick.dialogueRatio,
                ...(typeof scenePick.conflictDensity === "number" ? { conflictDensity: scenePick.conflictDensity } : {}),
                usedSceneBand: scenePick.usedSceneBand,
                peerCount: scenePick.peerCount,
```

</details>

**依据 2 · 源码核查**：[lib/tools/style.js:1446-1466](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/tools/style.js#L1446-L1466)

对账分支读取实际章内容，支持语义开关。

<details>
<summary>查看原文（21行）</summary>

```text
    async execute(args, exec) {
      await assertToolEnabled(config, "novel_fix_plan");
      const book = sanitizeSegment(requiredString(args, "book"), "book");
      const chapterArg = requiredString(args, "chapter");
      const action = ["plan", "verify", "mark", "audit", "audit_brief", "audit_verify"].includes(args?.action) ? args.action : "plan";
      const root = resolveRoot(config, args, exec);
      // ── v7.2.0 对抗性审计：三条动作都**不依赖六维引擎**（对账是对契约，不是对文风），
      // 也就不该被「写作助手总开关」挡住——总开关关着时仍能对账，这是它的价值之一。
      if (action === "audit" || action === "audit_brief" || action === "audit_verify") {
        const chapters = await scanChapters(bookDir(root, book));
        if (chapters.length === 0) throw new Error("书库中没有《" + book + "》的章节文件（可用 novel_books 确认书名）");
        const target = findChapter(chapters, chapterArg);
        if (!target) throw new Error("找不到章节：" + chapterArg + "（可用 novel_chapters 查看清单）");
        const chapterPath = join(bookDir(root, book), target.file);
        const chapterText = await readTextFile(chapterPath, exec);
        const chapter = { file: target.file, number: target.number, title: target.title };
        if (action === "audit") {
          // v7.2.0：把「语义增强」开关透传下去——关掉它时审计也必须跳过 loop/outline，
          // 不能绕过用户设置去跑本地嵌入推理（与改稿台 plan/verify 同口径）。
          const auditState = await readSentenceState();
          const r = await runAuditContracts({ root, book, chapterFile: target.file, text: chapterText, exec, options: { semanticEnabled: semanticFeatureEnabled(auditState) } });
```

</details>

**依据 3 · 源码核查**：[lib/embedding.js:73-106](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/embedding.js#L73-L106)

从本地工件加载语义并记录失败。

<details>
<summary>查看原文（34行）</summary>

```text
  enginePromise = (async () => {
    try {
      const [tokMod, ort] = await Promise.all([
        import("@huggingface/tokenizers"),
        import("onnxruntime-web")
      ]);
      // v2.0.0 修复：wasm 目录用 require.resolve 动态定位（npm 安装时 onnxruntime-web 可能被 hoist 到顶层 node_modules）
      const ortMain = require.resolve("onnxruntime-web", { paths: [__dirname] });
      const dist = path.dirname(ortMain);
      // v4.0.0 修正：旧版把它同时存进 engine.wasmPaths（全项目只写不读），去掉该字段，直接用局部值
      ort.env.wasm.wasmPaths = pathToFileURL(dist + path.sep).href;
      ort.env.wasm.numThreads = 1;
      // v2.0.0 瘦身版：官方轻量 @huggingface/tokenizers（WASM，294KB，零依赖）替代 transformers.js
      // v4.0.1：tokenizer.json 以 gzip 随包分发（原文件 439KB 超出商店单文件上限），加载时解压
      const tjPath = path.join(MODEL_DIR, "tokenizer.json");
      const tj = JSON.parse(fs.existsSync(tjPath) ? fs.readFileSync(tjPath, "utf8") : gunzipSync(fs.readFileSync(tjPath + ".gz")).toString("utf8"));
      const tc = JSON.parse(fs.readFileSync(path.join(MODEL_DIR, "tokenizer_config.json"), "utf8"));
      const tokenizer = new tokMod.Tokenizer(tj, tc);
      const modelFile = fs.existsSync(path.join(MODEL_DIR, "onnx", "model_quantized.onnx")) ? "model_quantized.onnx" : "model.onnx";
      const session = await ort.InferenceSession.create(path.join(MODEL_DIR, "onnx", modelFile), { executionProviders: ["wasm"] });
      engine.tokenizer = tokenizer;
      engine.session = session;
      engine.ort = ort;
      engine.available = true;
      engine.error = null;
      engine.failedAt = null;
    } catch (e) {
      engine.available = false;
      engine.error = String(e).slice(0, 300);
      // v6.6.0：引擎加载失败是"语义功能整体不可用"的根因（模型缺失/WASM 初始化失败/内存不足）。
      // status().error 只在面板里一闪而过，跨会话无从查证——这里留一条可累计的证据。
      logEvent("engine", { level: "warn", detail: "语义引擎初始化失败（本进程内语义功能不可用）：" + (e?.message ?? e) });
      // v3.9.1：失败粘性修复——记录失败时刻，isAvailable() 冷却 30s 后自动重试
      engine.failedAt = Date.now();
```

</details>

**依据 4 · 源码核查**：[lib/tools/continuity.js:938-950](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/tools/continuity.js#L938-L950)

人物缺场等仅作为候选。

<details>
<summary>查看原文（13行）</summary>

```text
      // v4.0.0 修正：过滤脏条目（null/缺 name 时 character.name 抛 TypeError）
      for (const character of (Array.isArray(settings.characters) ? settings.characters : []).filter((c) => c && typeof c === "object" && typeof c.name === "string" && c.name !== "")) {
        const absent = chapterTexts.filter(({ file, text }) => !text.includes(character.name)).map(({ file }) => file);
        if (absent.length === chapterTexts.length) {
          // v4.0.0 修正：与"缺场"分支同口径截断（旧版把全书章节名全部塞进候选，几百章时输出/报告爆长）
          candidates.push({ type: "人物缺失", detail: `设定表人物「${character.name}」在全书章节中均未出现，请确认是否已出场`, chapters: absent.slice(0, 5) });
        } else if (absent.length > 0 && chapterTexts.length > 1) {
          candidates.push({ type: "人物缺场", detail: `设定表人物「${character.name}」未出现在 ${absent.length} 个章节中（如无出场必要可忽略）`, chapters: absent.slice(0, 5) });
        }
        if (Array.isArray(character.alias) && character.alias.length > 0) {
          const used = chapterTexts.filter(({ text }) => character.alias.some((al) => text.includes(al))).map(({ file }) => file);
          if (used.length === 0) {
            candidates.push({ type: "别名未用", detail: `人物「${character.name}」登记的别名 ${character.alias.join("、")} 在全书未出现`, chapters: [] });
```

</details>

#### 缺口

- 没有有标注的书稿结果和作者间一致性。
  **影响**：不能认为六维越接近基线稿件越好。
  **进一步探讨**：用同一短稿让作者盲评接受和拒绝候选，再对照统计。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么条件适合在副本里开始试用，发现稿件或资料异常如何退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

先核对包声明的 DSH 与 Node、宿主工具及工作目录，再用一份可独立备份的两章副本逐步开启，先只看开写包与少量量化。语义按配置依赖本地模型、WASM 和资源；Web 与技能服务为各自入口，不宜凭工具注册推断界面已可用。移除按书生成计划并移入回收站，可逐项跳过、报告失败，尚不能视为全目录原子操作或备份的替代。首次备份和整理设定，持续维护对照样本、草稿与账本，恢复还要核对实文件；人工、磁盘和模型相关成本没有实测。输出与正文不符时停止写入，回到版本化文稿。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-49](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/package.json#L24-L49)

清单声明 DSH、Web、模型组件和 Node。

<details>
<summary>查看原文（26行）</summary>

```text
    "dsh": {
        "engines": {
            "dsh": ">=0.1.1-rc.2"
        },
        "bundle": {
            "patch": "./cordis.patch.yml"
        },
        "client": {
            "inject": [
                "@deepseek-ai/dsh-client-runtime",
                "@deepseek-ai/dsh-client-connection",
                "@deepseek-ai/dsh-client-ui-settings"
            ],
            "platform": "web"
        }
    },
    "peerDependencies": {
        "react": "^18.2.0"
    },
    "dependencies": {
        "@huggingface/tokenizers": "^0.1.0",
        "onnxruntime-web": "^1.24.3"
    },
    "license": "MIT",
    "engines": {
        "node": ">=22.13"
```

</details>

**依据 2 · 源码核查**：[lib/index.js:234-255](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/index.js#L234-L255)

工具之外的 UI 与技能挂载有可选分支。

<details>
<summary>查看原文（22行）</summary>

```text
  } finally {
    restoreAudit();
  }
  // 注册 UI 开关状态路由（可选注入，headless 自动跳过）
  registerStyleConfigRoute(ctx, config);
  // v6.9.0：非净化模式的动笔兜底（llm/stream 钩子；宿主无该服务时安静跳过）
  installRawModeGuard(ctx);
  // v4.3.0：把包内 novel-writing 技能注册给宿主（可选注入——宿主无 skills 服务时静默跳过，不影响其余功能）
  // v7.3.3 修（#10）：与 installRawModeGuard 同款 typeof 守卫。最小宿主（只注入 tools+systemPrompt）
  // 没有 ctx.inject，旧版裸调会抛 TypeError，导致整个 apply 中断——22 个工具已注册，但 3 条
  // systemPrompt.section 一条都没注册（提示词层整块缺失，且用户只看到"插件好像没生效"）。
  if (ctx && typeof ctx.inject === "function") {
    ctx.inject(["skills"], (sctx) => {
      // 服务缺失是合法的宿主配置（headless / 裁剪版），不是错误——照 webServer 的写法静默跳过
      if (!sctx || !sctx.skills || typeof sctx.skills.registerProvider !== "function") return;
      try {
        sctx.skills.registerProvider(() => skillProvider);
      } catch (error) {
        console.warn("[dsh-novel-writer] skill provider registration failed:", error instanceof Error ? error.message : String(error));
        // v6.6.0：console.warn 只到 stderr（GUI 用户永远看不到）——skills 提供者没注册＝技能目录整块缺失，
        // 而"工具仍然能用"会让这件事一直不被发现
        logEvent("internal", { level: "warn", detail: "skills 提供者注册失败（技能列表可能为空）：" + (error instanceof Error ? error.message : String(error)) });
```

</details>

**依据 3 · 源码核查**：[lib/bookdelete.js:581-612](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/bookdelete.js#L581-L612)

计划阻止和逐项筛选后建立回收区。

<details>
<summary>查看原文（32行）</summary>

```text
export async function applyBookDelete({ root, book, plan: givenPlan, now, keys }) {
  const plan = givenPlan && givenPlan.folder ? givenPlan : await planBookDelete({ root, book });
  if (plan.blocked) throw new Error("无法删除《" + plan.book + "》：" + plan.blockedReason);
  if (!plan.found) {
    throw new Error("没找到《" + plan.book + "》的任何内容（正文目录、创作资料与数据目录里的按书文件都不存在）——请先用 novel_books 确认书名");
  }
  const selected = selectTargets(plan, keys);
  // v7.3.3 修（#9）：空目录也算「可清理的位置」，未选中时要出现在 skipped 里（与 selectTargets 同源）
  const skippedKeys = plan.targets.filter((t) => isDeletableTarget(t) && !selected.has(t.key)).map((t) => t.key);
  const partial = skippedKeys.length > 0;

  const trashBase = trashDirPath(root);
  const stamp = stampOf(now);
  // 先规整书名再拼条目名：`..` 会让 isValidTrashId 判非法，条目变成看不见的磁盘垃圾（#3）
  const prefix = trashIdPrefixFor(plan.safeBook);
  const { trashId, trashRoot } = await createUniqueTrashDir(trashBase, prefix, stamp);

  const failed = [];
  const items = [];
  let moved = 0;
  let files = 0;
  let bytes = 0;
  // v7.3.3 修（#9）：空目录没有内容可移入回收站，直接 rmdir；单独计数只用于文案/提示
  let removedEmptyDirs = 0;

  for (const target of plan.targets) {
    // 设定库条目不是文件，下面单独处理
    if (target.kind === "state") continue;
    if (!target.exists) continue;
    // v7.3.3 修（#9）：只有「空目录」能在 files===0 时继续往下走——它们是本缺陷里删不掉的残留
    const emptyDir = target.kind === "dir" && target.files === 0;
    if (target.files === 0 && !emptyDir) continue;
```

</details>

**依据 4 · 源码核查**：[lib/bookdelete.js:651-675](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/bookdelete.js#L651-L675)

实际文件搬运、失败收集及状态备份顺序。

<details>
<summary>查看原文（25行）</summary>

```text
          }
          // 目录整块搬走；体积沿用预览时的统计（移动不改变大小）
          await movePath(from, to);
          moved += 1;
          files += dirSize.files;
          bytes += dirSize.bytes;
          // `dir: true` 让恢复端知道"这是整目录搬的"，从而在目标目录已被重建时逐文件合并恢复
          items.push({ from, to, key: target.key, dir: true, files: dirSize.files, bytes: dirSize.bytes });
        } else {
          const s = await stat(from);
          await movePath(from, to);
          moved += 1;
          files += 1;
          bytes += s.size;
          items.push({ from, to, key: target.key, files: 1, bytes: s.size });
        }
      } catch (e) {
        failed.push({ path: from, code: String(e?.code ?? ""), error: shortError(e) });
      }
    }
  }

  // 设定库条目：先**只读**取到快照（此时还不改 state），把它一起写进清单——
  // 顺序很关键：清单若在摘除条目之后才写、又写失败，那份条目备份就永久丢了（文件还能手动移回，
  // 设定库条目没有别的副本）。所以：搬文件 → 写清单 → 才真正改 state。
```

</details>

#### 缺口

- 未执行打包、宿主、并发和回收恢复。
  **影响**：仅适合先在可丢弃副本核对。
  **进一步探讨**：将小副本与原正文分别保存后，观察草稿和恢复链。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 按章固定证据和人工反馈，能否提升改稿收益而不压低风格变化？

**研究主题**：新假设与验证

#### 完整回答

可提出待验证设计，为每条改稿建议记录触发片段、参考章节范围、作者选择和复测结果。以常规人工编辑和插件候选排序做对照，观察实际采纳、风格多样性及总时长。还要在草稿追加后中断以核对镜像和账本，避免将完整性问题混同审美质量。若建议重复、没有减少漏检或使作者错误追逐指标，就保留章节资料辅助与人工改稿。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tools/style.js:699-718](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/tools/style.js#L699-L718)

测量和参照可作为候选证据。

<details>
<summary>查看原文（20行）</summary>

```text
          const otherFiles = new Set(others.map((ch) => ch.file));
          const excluding = (allPerCh ?? []).filter((pc) => pc.file !== target.file && otherFiles.has(pc.file));
          if (excluding.length > 0) {
            const enrichedExcluding = enrichPerChapterScenes(excluding, textByFile);
            const targetMetrics = measureStyleMetrics(targetText).metrics;
            const scenePick = selectSceneBaseline({ text: targetText, metrics: targetMetrics }, enrichedExcluding);
            // v6.2.0 修正（旧清单第 12 条）：容差改调 core.buildTolerance——**全插件唯一实现**
            // （fixplan.js / brief.js 均调用，含 sampleCount<3 时 max(recTol,25%) 的小样本下限，
            // 并承接侧边栏 styleTolerance）。旧版用「含本章的全书基线」的 recTol 自算且无下限，
            // 同一章会出现「style_check 出带 / fix_plan 0 项待办」的互相矛盾结论。
            const tol = buildTolerance(scenePick.baseline, scenePick.items.length, null, state.styleTolerance);
            const judge = judgeAgainstBaseline(targetMetrics, scenePick.baseline, tol);
            metric = {
              enabled: true,
              baseline: scenePick.baseline,
              metrics: targetMetrics,
              verdicts: judge.verdicts,
              outCount: judge.outCount,
              skippedDims: judge.skippedDims,
              summary: judge.summary,
```

</details>

**依据 2 · 源码核查**：[lib/tools/writing.js:711-740](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/tools/writing.js#L711-L740)

文件与账本分别写入，构成恢复检查对象。

<details>
<summary>查看原文（30行）</summary>

```text
        const meta = await loadMeta(stateFile, file);

        // ① 程序负责落盘：只 append，永不重写（重复段落也照写）
        await mkdir(dir, { recursive: true });
        const segmentIndex = meta.segments + 1;
        const stamp = new Date().toISOString().replace("T", " ").slice(0, 19);
        await appendFile(file, "## 第" + segmentIndex + "段 · " + stamp + "\n\n" + text + "\n\n", "utf8");

        // ② 程序负责计数与判定（AI 不参与）
        meta.segments = segmentIndex;
        meta.totalChars += text.length;
        meta.pending.push(text);
        meta.pendingChars += text.length;
        const reached = meta.pendingChars >= threshold;
        // v7.3.0 修正：本批真实累计字数（触发时会清零，不能拿清零后的值当"本批已累计"上报——
        // 那会把 162 字报成 150 字，看起来像"恰好等于阈值"，实际是略超）
        let batchChars = meta.pendingChars;
        let combinedText = "";
        let question = "";
        if (reached) {
          combinedText = meta.pending.join("\n\n");
          question = "这一段（本批合并 " + meta.pending.length + " 段 / 共 " + meta.pendingChars + " 字，程序阈值 " + threshold + " 字）写得对不对？\n\n"
            + combinedText
            + "\n\n对就继续写下一段；哪里不对请直接说，我按你说的改。";
          meta.prompts += 1;
          meta.pending = [];
          meta.pendingChars = 0;
        }
        meta.updatedAt = new Date().toISOString();
        await atomicWriteJson(stateFile, meta);
```

</details>

**依据 3 · 源码核查**：[lib/brief.js:1332-1346](https://github.com/siweina/dsh-novel-writer/blob/2008ce48508d7ae78e7e828106ee2c45033383d8/lib/brief.js#L1332-L1346)

已有清单和参照范围可用于对照。

<details>
<summary>查看原文（15行）</summary>

```text
    baselineScope: baselineScope.scope,
    baselineMode: baselineScope.mode,
    anchors,
    skeletons,
    // v7.0.0（v2.1 模块 2/3/4/6）：动笔前的"近距护航"材料。全部可空数组，渲染时按需出段。
    actionChains: pickEnhance("actionChains"),
    clauseFrames: pickEnhance("clauseFrames"),
    prevChapterIssues: pickEnhance("prevChapterIssues"),
    symptomPrescriptions: pickEnhance("symptomPrescriptions"),
    // 参照集来源：custom = 用户勾了标杆章；all-unverified = 全书（可能含续写章，degraded 里另有一句披露）
    referenceProvenance,
    lastVerdict,
    avoid,
    plan: { previousState, goal, checklist },
    degraded: [...new Set(degraded)]
```

</details>

#### 缺口

- 未构建或执行对照验证。
  **影响**：未知实际收益和工作量变化。
  **进一步探讨**：用同一份短稿对照人工、辅助排序和回退，记录作者决策。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
