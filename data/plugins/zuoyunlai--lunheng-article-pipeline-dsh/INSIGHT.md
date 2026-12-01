# 论衡长文流水线

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[d07c5c6](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/tree/d07c5c6850f30b684c09f91f4879dabde1655f9a)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh) [![npm 30d 12,427](https://img.shields.io/static/v1?label=npm+30d&message=12%2C427&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/lunheng-article-pipeline) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/lunheng-article-pipeline)
<!-- END META -->

> **功能**：DSH 长文生产技能，以角色分工、证据包和机器检查组织交付。

> **亮点**：[Q01](#research-q01) 长文编辑可以在 DSH 中装载随包的论衡技能。 可能减少产物漏查，真实断言是否支持及审核总耗时仍依赖人工对照。

> **主要限制**：[Q02](#research-q02) 未按相同主题测过流程花费、引用质量和写入完整。 [Q03](#research-q03) 必须以当次外部状态或真实产物单独回查。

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
  - [Q01 · 根包如何进入宿主技能和工具？](#detail-section-11)
  - [Q02 · 不同写作档交付哪些制品？](#detail-section-12)
  - [Q03 · 哪些失败应保留到人工审查？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要留下逐条来源、局限性和检查报告的长文作者。

独立会话起草后人工管理引文和版本。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 角色执行 | 组织检索写作审计 | 需要可用模型路线 |
| 机器检查 | 检查结构和证据包状态 | 事实核验仍由作者负责 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH | 必要 | 加载入口 | 入口不可用 |
| 角色模型和来源 | 完成流程必要 | 检索撰写审计 | 按档说明处理降级 |
| 作者 | 必要 | 确认来源与用途 | 缺少事实验收 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 开题 | 作者确认交付档 | 给定素材及标准 |
| 写作 | 角色按职责交接 | 记录缺证据 |
| 验证 | 检查机器门和文稿事实 | 不满足时返修 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与模型 | 确认权限和来源 | 未测 |
| 持续 | 推理、检索、储存 | 交接和审批 | 各档费用未测 |
| 恢复 | 已保存材料 | 核查失败项目 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可追溯 | 要求交付证据包和局限性 | 来源准确率需抽查 |
| 文档交付 | 有快轨及完整要求 | 实际工时未测 |

> **思考**：[Q02](#research-q02) 未按相同主题测过流程花费、引用质量和写入完整。 [Q03](#research-q03) 必须以当次外部状态或真实产物单独回查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 长文编辑可以在 DSH 中装载随包的论衡技能。 可能减少产物漏查，真实断言是否支持及审核总耗时仍依赖人工对照。

[Q01](#research-q01) [Q03](#research-q03) 运行期间若入口、来源或报告不全，优先诊断可见状态与实际证明的差别。未运行 gate、人工引用抽查或异常恢复对照。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 未按相同主题测过流程花费、引用质量和写入完整。 [Q03](#research-q03) 必须以当次外部状态或真实产物单独回查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 限定公开主题、独立项目和人工核对，所有服务使用前明确同意；快轨只作为内部稿的辅助，不能按学术投稿承诺采用。报告冲突或证据缺少时回手工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

[Q01](#research-q01) 宿主技能加载自带资源，[Q02](#research-q02) 区分轻量交付和完整写作审计。 静态核查，未执行长文、模型或门脚本。

- 已检查：作者 README、包清单、源码路径 lib/index.js、skills/lunheng-article-pipeline/SKILL.md、skills/lunheng-article-pipeline/scripts/m-gate-check.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根入口、角色约定与机械门。
- 下一步：未运行目标代码、真实宿主或外部服务。对当前文件、报告时间和判定分别回读，并抽查事实来源及退出。

**分析版本**

- **仓库**：[zuoyunlai/lunheng-article-pipeline-dsh](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh)
- **版本号**：19.27.24（[固定提交 d07c5c6](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/tree/d07c5c6850f30b684c09f91f4879dabde1655f9a)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 待验证假设是把 gate 时间、模式和本次输入摘要与人工证据抽查同时呈现，能比手工清单更容易识别缺产物或误引用。用一个公开主题准备完整、缺证据和旧报告三组样本，比对退出码、报告与实际文件，同时比较审核工时和未查出的关键误引。若路径或外部授权不可核对、机械报告与当前文件不一致，或者人工纠正成本更高，则保存原材料并回手工编辑。

未运行目标代码、真实宿主或外部服务。对当前文件、报告时间和判定分别回读，并抽查事实来源及退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 391 | 79175 | — | — | 1857865 |
| .md | example | 2 | 109 | — | — | 1534 |
| .js | source | 7 | 5884 | 3781 | 2016 | — |
| .mjs | source | 139 | 36561 | 22731 | 13081 | — |
| .mjs | test | 185 | 32706 | 24528 | 5934 | — |
| .md | test | 1 | 25 | — | — | 307 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：追踪 DSH 入口至长文技能和机器门，判断状态报告能支持什么交付。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 根包如何进入宿主技能和工具？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

长文编辑可以在 DSH 中装载随包的论衡技能。宿主以固定目录资源基址注册正文，工具由单独生命周期异步加载，工具安装失败仅报告警告，宿主销毁时则释放已装上的工具。与在单轮对话里粘贴人工模板相比，增量是有固定的角色、检查和交付入口，但技能名称出现不证明原生校验工具已经可用，更不证明工作流中的模型遵守所有步骤。采用前先在空白项目辨别技能、检查工具、人工步骤三部分实际状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:395-407](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/d07c5c6850f30b684c09f91f4879dabde1655f9a/lib/index.js#L395-L407)

实际技能登记。

<details>
<summary>查看原文（13行）</summary>

```text
      ctx.effect(() => {
      const skillDisposers = []
      // 主技能：论衡
      skillDisposers.push(ctx.skills.register({
        name: skillName,
        source: 'runtime',
        description:
          fields.description ??
          '论衡：多 Agent 深度长文流水线（学术论文 / 商业评论 / 行业分析 / 公众号）。',
        ...(fields.whenToUse ? { whenToUse: fields.whenToUse } : {}),
        content: body,
        resourceBase: { kind: 'directory', path: skillDir },
      }))
```

</details>

**依据 2 · 源码核查**：[lib/index.js:479-496](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/d07c5c6850f30b684c09f91f4879dabde1655f9a/lib/index.js#L479-L496)

可选工具单独初始化。

<details>
<summary>查看原文（18行）</summary>

```text
    const disposers = []
    let alive = true
    ;(async () => {
      try {
        const { installLunhengTools } = await import('./tools.js')
        const d = await installLunhengTools(ctx, {
          skillRoot: skillDir,
          report: say,
          scriptTimeoutMs: cfg.scriptTimeoutMs,
          scriptMaxOutputBytes: cfg.scriptMaxOutputBytes,
          handoffLevel: cfg.handoffLevel,
        })
        if (!alive) { for (const x of d) try { x?.() } catch { /* 已卸载 */ } return }
        disposers.push(...d)
        if (d.length) say('info', `· 论衡原生工具已注册：${d.length} 个（lunheng_m_gate / lunheng_char_count / lunheng_handoff_check / lunheng_ethics_sanitize；读取与校验只读，m_gate 传 report 时写门报告）`)
      } catch (e) {
        say('warn', `· 论衡原生工具安装失败（不影响技能与流水线）：${String(e?.message || e).slice(0, 120)}`)
      }
```

</details>

#### 缺口

- 未运行实际宿主，无法确认技能与可选校验在各种 profile 都出现。
  **影响**：不能将源码观察升级为实际运行或收益。
  **进一步探讨**：在只含公开材料的空白项目核对技能入口与校验工具是否分别出现。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 不同写作档交付哪些制品？

**研究主题**：贡献与相对优势、效果与总成本

#### 完整回答

随包说明将检索、分析写作、批判审计和主控终检分档，候选模型只是说明提供的候选，若没找到要按描述另行确认降级。快轨压缩确认和角色范围、只采用 lite 检查，却仍要求定稿、证据包、交付说明、局限及运行报告，声明不能当作学术投稿。学术入口和快轨的最低终点不同，不能从文章已写出就推出证据、引用和伦理审查合格。初次需确定主题、外部授权、模型与产物目录，持续有人工作者审核主张及来源，也可能有外部检索与模型费用。说明中的写盘规模或预算不是实测成本。涉及真实一手材料或无法核查的外发时不要使用快轨来替代授权。

#### 证据与依据

**依据 1 · 作者声明**：[skills/lunheng-article-pipeline/SKILL.md:148-152](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/d07c5c6850f30b684c09f91f4879dabde1655f9a/skills/lunheng-article-pipeline/SKILL.md#L148-L152)

角色模型路由为随包流程声明。

```text
**模型分档（能力档 + 候选池，不硬编码）**：五个档位 = **检索** T1/T2/T3（便宜快）→ `subagent_retrieval`｜**分析写作** T4/T5（强推理）→ `subagent_strong`｜**批判审计** T6/T7/**T9**/**G14**（顶配防漏判）→ `subagent_audit`｜**主控** T0（稳定路由，**不参与分档**）｜**终检** T8（主控亲执行，不 spawn）。

**真源**：[`references/_shared/模型路由.md`](references/_shared/模型路由.md) —— 能力需求 / 候选池 / 实战选型建议 / 探测方法 / 兜底链全在该文件；**本卡不写候选池与模型名**（真源唯一，防写死厂商默认值）。

**映射规则**：候选池为示例非硬编码（不存在即跳过）；Phase 0 自检按档选第一个可用模型写入 status.md；**顶配档全不可用 → 先请示再降级**（见 `06-批判-critical-companion.md`），禁止静默降级；预算 <$0.1 走下一档并告知。
```

**依据 2 · 作者声明**：[skills/lunheng-article-pipeline/SKILL.md:160-173](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/d07c5c6850f30b684c09f91f4879dabde1655f9a/skills/lunheng-article-pipeline/SKILL.md#L160-L173)

快轨价差和敏感来源需独立核对。

<details>
<summary>查看原文（14行）</summary>

```text
**判断口诀**：证据是「已发布」→ 主动采集；不是（一手/自算/自拍）→ 主人投喂后再用。

**轻量档（2000-3000 字）**：主控+写手直写；T1/T2 必跑，T3 空卡协议，T6 跳，T4 大纲可省（**省略时见上方连带规则**）；1000 字短评直接调 T5；纯观点/即时问答/朋友圈/邮件用 LLM 直接答。

**⚡ 三入口**：Phase 0 先定**入口**（快写 / 写一篇 / 学术投稿）再定**文类**——入口定机检档，文类定体例；候选集与两问推断见 [`references/_shared/文类档案.md`](references/_shared/文类档案.md) §三入口与文类候选集。**≥20000 字不做一个项目**：人工拆章（一章一个 `course` 项目）+ 证据池复用，跨章一致性/文献总表/交叉引用归人工（L2/L3 未立项，2026-10-18 裁定）。

**⚡ 轻量快轨（第四入口，独立于上述三档）**：主人一句「快写 <主题>」触发——① Phase 0 压缩为**单次确认**（主题 + 字数 + 三段式授权串一行内回复）；**门数不减**——四份确认单照落，后三门降为通知单（主控自决、§6 仍回填；A7 核，漏落硬 21）；② 角色仅 **T1 检索（T2 空卡协议）+ T5 写作 + 主控终检**；③ 机检只跑 `m-gate-check.mjs --lite-profile`（**M-Form-1/3/5/7 + M-Exist-2 五道**，结构 + 证据包在盘即可，全文审计链全跳）；④ 产物 = **A1 最小交付集**（缺一 hard 20）：`定稿.md`/`证据包/`/`交付说明.md`/`局限性.md`/`运行报告.html`＋AI 披露双通道；**「快轨交付说明.md」是旧名，A1 只认 `交付说明.md`**；⑤ `QUICKSTART.md` 首屏即快轨，全量档作「学术模式」二级入口。**快轨不是学术交付**：无 T6-T9/G14/期刊匹配，交付说明须标「快轨模式·非学术投稿」。

## ⚠️ 执行前安全须知

- **会写盘**：主控/子代理写入 `status.md` 与 `run/<项目名>/`（约 15-25 文件）；**仅写当前 workspace 根**；`<项目名>` 由主人 Phase 0 显式确认（`[\w\-一-鿿]{1,32}`，禁路径分隔/`..`/绝对路径）；Phase 0 先列文件清单让主人确认。
- **审计反哺不自动 commit**：T7 只产出 `audits/反哺报告-vN.md`，角色卡改动须主人 review 后手动 merge。
- **失败回滚**：失败产物保留在 `run/` 供人工清理，不自动删除。
- **隐私**：项目名/主题/纲要可能含敏感信息会发外部服务——敏感请脱敏 + SVG 封面 + 本地推理；主人投喂一手材料须已取得知情同意并脱敏（**主人是数据处理责任方**）；文生图外发仅在主人勾选并配 MCP 时发生，否则 SVG 本地零外发。
```

</details>

#### 缺口

- 未按相同主题测过流程花费、引用质量和写入完整。
  **影响**：不能将源码观察升级为实际运行或收益。
  **进一步探讨**：相同主题按手工清单和明示快轨观察实际产物、外部来源和人工审核。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些失败应保留到人工审查？

**研究主题**：缺陷与关键质疑、新假设与验证、采用判断

#### 完整回答

机械 gate 在硬红线时写本次报告、标记旧裁定失效并退出；落盘出错也明确退出，因此旧的通过报告不能作为新结果，报告本身也不证明引文或事实正确。异常后需分辨 gate 本身失败、材料不全和内容真的被拒三类，再用原材料做人工复核。待验证假设是把 gate 时间、模式和本次输入摘要与人工证据抽查同时呈现，能比手工清单更容易识别缺产物或误引用。用一个公开主题准备完整、缺证据和旧报告三组样本，比对退出码、报告与实际文件，同时比较审核工时和未查出的关键误引。若路径或外部授权不可核对、机械报告与当前文件不一致，或者人工纠正成本更高，则保存原材料并回手工编辑。

#### 证据与依据

**依据 1 · 源码核查**：[skills/lunheng-article-pipeline/scripts/m-gate-check.mjs:1058-1077](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/d07c5c6850f30b684c09f91f4879dabde1655f9a/skills/lunheng-article-pipeline/scripts/m-gate-check.mjs#L1058-L1077)

硬红线进入明确报告分支。

<details>
<summary>查看原文（20行）</summary>

```text
      const rejectAdjudication = (reason, detail) => {
        const rejected = {
          ...report,
          script_exit_raw: report.exit,
          verdict_stale: true,
          verdict_stale_reason: reason,
        };
        // The rejected verdict must not leave an older passing report on disk.
        writeReport(reportPath, JSON.stringify(rejected, null, 2), { protect: [draftPath] });
        console.error(`⛔ 拒绝裁定：${detail}；本次机械值 exit=${report.exit} 已写入 ${reportPath}。`);
        console.error('→ 退出码 30（裁定被拒；磁盘报告已更新为本次机械值）');
        process.exit(30);
      };
      if (hardRedLineHits.length > 0) {
        rejectAdjudication(
          `本次机械运行命中硬 P0 红线（${hardRedLineHits.join(' / ')}）`,
          `本次机械运行命中**硬 P0 红线**（${hardRedLineHits.join(' / ')}）——红线项不允许 LLM 兜底（v18.11.0 F-1 契约，v18.12.0 L-44 实装）`,
        );
      }
      // v18.80.4（全量审计-v18.80.3 P1-4）：门内 ERROR 一律拒绝裁定。
```

</details>

**依据 2 · 源码核查**：[skills/lunheng-article-pipeline/scripts/m-gate-check.mjs:1184-1189](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/d07c5c6850f30b684c09f91f4879dabde1655f9a/skills/lunheng-article-pipeline/scripts/m-gate-check.mjs#L1184-L1189)

脚本用最终状态退出。

```text
    //   归为 70（内部错误）：stdout 的机械值仍可读，但主控必须先解决落盘问题才能引用本次判定。
    console.error(`⚠️ M-Gate 报告落盘失败（${e.message}）——闸门机械证据缺失，本次退出码改为 70（内部错误）；请检查磁盘/权限后重跑`);
    process.exit(70);
  }
}
process.exit(finalExit);
```

#### 缺口

- 未运行 gate、人工引用抽查或异常恢复对照。
  **影响**：不能将源码观察升级为实际运行或收益。
  **进一步探讨**：对当前文件、报告时间和判定分别回读，并抽查事实来源及退出。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
