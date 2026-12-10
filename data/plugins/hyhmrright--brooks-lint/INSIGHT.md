# Brooks Lint

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4785c58](https://github.com/hyhmrright/brooks-lint/tree/4785c582127c704cba95c3fd58d3e98306ec0998)

<!-- BEGIN META -->
[![npm 30d 4,838](https://img.shields.io/static/v1?label=npm+30d&message=4%2C838&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/brooks-lint) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/brooks-lint)
<!-- END META -->

> **功能**：在 DSH 注册代码审阅与独立 Lean 合约核查技能，提供报告与交付校验。

> **亮点**：固定更新新增合约验证，并把 Health 与 CI 的缺评、跳过和交付状态明确化。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：Lean 结论只约束识别的模型，交付回执只核对产物一致，冻结盲样本全部弃判。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · DSH 可从哪里发现评审和验证能力？](#detail-section-11)
  - [Q02 · 评分、交付、CI 升级改变哪些消费者？](#detail-section-12)
  - [Q03 · Lean 验证可证明什么，遇到未知如何退出？](#detail-section-13)
  - [Q04 · 现有评估支持什么？](#detail-section-14)
  - [Q05 · 何时继续采用，怎样对照人工评审？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有重复代码审阅需求的维护者可复用检查框架，并为特定合约增加可复核证据。

人工按项目清单评审，以原生测试复核，手工汇总报告。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| DSH 审阅技能 | 重复评审使用同一规范 | 模型发现仍需复核 |
| Health 和 CI | 产物及缺评状态 | 回执只绑定交付 |
| Lean 合约核查 | 输出证明、反例或弃判 | 仅已识别范围 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 技能宿主 | 交互接入所需 | 发现包内技能 | 使用人工清单 |
| Python、Lean 4、可写临时目录 | 形式验证需要 | 生成与核查证书 | 判未验证 |
| CI 及现有模型后端 | 自动审阅需要 | 运行 Review | 保留手工审阅 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者冻结小改动、合约与预算 | 原生结果可验证 |
| 审阅 | 以交互技能查问题，以验证技能检查独立合约 | 记录原文、合约形态和弃判 |
| 退出 | 用人工复核有效性和消费端状态 | 成本不合适时回人工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 和验证工具链 | 准备消费端与样例 | 实际时间未知 |
| 运行 | 模型、内核和测试 | 独立复核和维护合约 | 净收益未验证 |
| 回退 | 保留原测试与报告流程 | 恢复旧规则或留人工 | 退回步骤未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 体验 | 交互评审与独立合约 | 广泛准确率 |
| 交付 | 空分、回执和失败状态 | 全部消费者兼容 |
| 验证 | 模型限定的证书或弃判 | 新项目覆盖 |

> **思考**：Lean 结论只约束识别的模型，交付回执只核对产物一致，冻结盲样本全部弃判。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：固定更新新增合约验证，并把 Health 与 CI 的缺评、跳过和交付状态明确化。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

提供器仍按资源根加载；评分缺项、交付回执和证明各约束不同对象。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

Lean 结论只约束识别的模型，交付回执只核对产物一致，冻结盲样本全部弃判。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先试只读小改动评审，再以原生测试核对一条受支持合约。检查空分或弃判的分支。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认 1.9.1 到 2.1.0 的实际源码变化。宿主、合约证书和评审比较未运行。

- 已检查：作者 README、包清单、源码路径 lib/index.js、skills/brooks-verify/SKILL.md、docs/dsh/index.json、CHANGELOG.md、.github/actions/brooks-lint/action.yml、skills/brooks-health/scripts/score-dashboard.mjs、skills/brooks-health/scripts/deliver-dashboard.mjs、docs/migration-v2.md、skills/brooks-verify/scripts/lean_review.py、docs/research/001-evidence.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：对照 1.9.1 和固定 2.1.0 源码，重核技能入口及两类报告能力，未运行上游实验。
- 下一步：独立对照本地同一小改动、一个已知合约和下游三类状态。

**分析版本**

- **仓库**：[hyhmrright/brooks-lint](https://github.com/hyhmrright/brooks-lint)
- **版本号**：2.1.0（[固定提交 4785c58](https://github.com/hyhmrright/brooks-lint/tree/4785c582127c704cba95c3fd58d3e98306ec0998)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

仅在可识别合约或重复审阅中，独立证据可能降低复核成本，须记录覆盖与弃判。[Q05](#research-q05)

独立对照本地同一小改动、一个已知合约和下游三类状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 177 | 20658 | — | — | 166938 |
| .mjs | source | 34 | 4406 | 3102 | 921 | — |
| .js | source | 4 | 213 | 138 | 60 | — |
| .cjs | source | 1 | 33 | 28 | 4 | — |
| .mjs | test | 13 | 4273 | 3638 | 219 | — |
| .md | example | 1 | 11 | — | — | 85 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-10），可前往 [GitHub Issues](https://github.com/hyhmrright/brooks-lint/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：识别更新后的审阅、交付和合约边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 可从哪里发现评审和验证能力？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

此前六个评审技能已能通过 DSH 原生注册发现；更新仍以包内技能目录为入口，返回技能自己的资源根。2.1.0 新增独立 brooks-verify，适合知道具体合约的维护者，普通 PR 仍用审阅技能。相较向模型临时说明相同规则，技能给出稳定的检查和交付形态。市场索引在当前树已指向 2.1.0，与 CHANGELOG 中仍称锁 2.0.0 的文字不同；索引声明未独立验证发行件或官方市场。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:91-107](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/lib/index.js#L91-L107)

技能摘要、调用方式与资源根。

<details>
<summary>查看原文（17行）</summary>

```text
		const { description } = parseSkill(raw, locator);
		found.push({
			name: entry.name,
			description,
			invocation: {
				modelInvocable: true,
				userInvocable: true
			},
			provider: PROVIDER,
			source: "bundled",
			rank: RANK,
			resourceBase: {
				kind: "directory",
				path: directory.split(sep).join("/")
			},
			locator
		});
```

</details>

**依据 2 · 源码核查**：[lib/index.js:117-134](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/lib/index.js#L117-L134)

实际注册提供器并加载技能。

<details>
<summary>查看原文（18行）</summary>

```text
function apply(ctx, config = {}) {
	const assetRoot = config.assetRoot ?? fileURLToPath(new URL("../skills/", import.meta.url));
	const provider = {
		name: PROVIDER,
		list: () => scan(assetRoot),
		async get(candidate) {
			const { rank: _rank, locator, ...summary } = candidate;
			const { content } = parseSkill(await readFile(locator, "utf8"), locator);
			return {
				...summary,
				content
			};
		}
	};
	ctx.skills.registerProvider(() => provider);
}

export { apply, inject, name };
```

</details>

**依据 3 · 源码核查**：[skills/brooks-verify/SKILL.md:2-16](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/skills/brooks-verify/SKILL.md#L2-L16)

独立合约验证技能的适用范围。

<details>
<summary>查看原文（15行）</summary>

```text
name: brooks-verify
description: >
  Verify a supported Python integer predicate, stable deduplication cost,
  validate-before-write batch update, Bash/xargs worker exit propagation,
  Go file handle lifetimes, Go 1.22 loop capture and callback completion,
  Python cross-call Fibonacci cache correctness, Java date formatter concurrency,
  or JavaScript comma-separated word-list acceptance
  against an explicit contract with Lean 4.
  Trigger for requests for formal verification, proof of order or failure
  behavior, or a certified counterexample to a stated obligation.
  Explain confirmed defects using the project's finding convention drawn from
  twelve classic engineering books.
  Do NOT trigger for: general PR reviews, architecture audits, debt assessments,
  test-suite reviews, health dashboards, automated fixes, or Lean tutorials.
metadata:
```

</details>

**依据 4 · 源码核查**：[docs/dsh/index.json:29-37](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/docs/dsh/index.json#L29-L37)

当前固定树声明的索引版本。

```text
      "versions": [
        {
          "version": "2.1.0",
          "publishTimestamp": 1796142715,
          "source": {
            "type": "npm",
            "registry": "https://registry.npmjs.org/"
          }
        }
```

**依据 5 · 作者声明**：[CHANGELOG.md:15-20](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/CHANGELOG.md#L15-L20)

历史文字保留了较早的索引状态。

```text
- Diagnose the six skills' limited comparative evidence and add bounded causal checks for change attribution, graph edge types, test witnesses, debt priority uncertainty, capped dashboard completeness and sweep repair verification. These offline improvements do not establish new model efficacy (#50).
- Pin the DSH market entry to the published 2.0.0 artifact. The next index refresh follows registry publication and verification.
- Align GitHub About, topics, labels and Pages previews with the supported contract families. The six-language site distinguishes source and registry installations and links the underlying experiments, including adverse results.
- Document the writable temporary directory used for certificate checking and the original checker's exit status when the kernel cannot run.

### Fixed
```

#### 缺口

- 未在当前 DSH 加载或核对 npm 成品。
  **影响**：存在版本或资源层差异。
  **进一步探讨**：同版本宿主检验目录、共享材料与新版技能。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 评分、交付、CI 升级改变哪些消费者？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

1.9.1 的消费者需处理新状态。Action 为空 diff 输出 skipped 和空分数，并跳过后续分数门槛；迁移说明限定 CI 仅 Review，结构不合格应显式失败。交互式 Health 在必要维度未评估时留空总分；交付脚本校验账本、稿件及对外文本字节，不能证明发现准确。Sweep 所有轮次计入上限，修复行为仍依赖既有权限。消费者应分别识别跳过、未评和正常分数。

#### 证据与依据

**依据 1 · 源码核查**：[.github/actions/brooks-lint/action.yml:142-161](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/.github/actions/brooks-lint/action.yml#L142-L161)

输出有没有审阅以及空分分支。

<details>
<summary>查看原文（20行）</summary>

```text
      shell: bash
      id: score
      run: |
        score=$(node --input-type=module -e "
          import { readFileSync } from 'fs';
          const r = JSON.parse(readFileSync('brooks-lint-report.json', 'utf8'));
          if (r.status === 'skipped') console.log('');
          else if (r.status !== 'complete' || !Number.isInteger(r.score) || r.score < 0 || r.score > 100) process.exit(1);
          else console.log(r.score);
        ")
        echo "score=$score" >> "$GITHUB_OUTPUT"
        if [ -z "$score" ]; then
          echo "skipped=true" >> "$GITHUB_OUTPUT"
          echo "No diff to review — skipped without a score or quality verdict."
        else
          echo "skipped=false" >> "$GITHUB_OUTPUT"
        fi

    - name: Post PR Comment
      if: github.event_name == 'pull_request' && steps.score.outputs.skipped != 'true'
```

</details>

**依据 2 · 源码核查**：[skills/brooks-health/scripts/score-dashboard.mjs:87-108](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/skills/brooks-health/scripts/score-dashboard.mjs#L87-L108)

必要维度缺评时抑制总分。

<details>
<summary>查看原文（22行）</summary>

```text
        throw new Error(`${at}: invalid severity`);
      }
      return { ...finding };
    });
    const deduction = findings.reduce((sum, finding) => sum + DEDUCTIONS[strictness][finding.severity], 0);
    return { key, label, weight, status: 'assessed', findings, deduction, score: Math.max(0, 100 - deduction) };
  });
  const incomplete = dimensions.filter(dimension => dimension.status === 'unassessed');
  const denominator = dimensions.reduce((sum, dimension) => sum + dimension.weight, 0);
  const numerator = incomplete.length ? null : dimensions.reduce((sum, dimension) =>
    sum + (dimension.status === 'skipped' ? 0 : dimension.weight * dimension.score), 0);
  const composite = numerator === null ? null : Math.floor((2 * numerator + denominator) / (2 * denominator));
  const debtDimension = dimensions.find(dimension => dimension.key === 'debt');
  const debtRiskCapVerified = debtDimension.status === 'assessed'
    ? debtDimension.findings.every(finding => own(finding, 'risk')) : null;
  return { strictness, hasDiff: ledger.hasDiff, suppliedCappedLedger: ledger.suppliedCappedLedger === true,
    debtRiskCapVerified, dimensions, numerator, denominator, composite };
}

/** Render the sole score-bearing block; never accepts model-proposed totals. */
export function renderScoreBlock(ledger) {
  const result = calculateDashboard(ledger);
```

</details>

**依据 3 · 源码核查**：[skills/brooks-health/scripts/deliver-dashboard.mjs:8-26](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/skills/brooks-health/scripts/deliver-dashboard.mjs#L8-L26)

校验交付和回执对应。

<details>
<summary>查看原文（19行）</summary>

```text
/** Check the actual delivery against an independently retained finalizer receipt. */
export function verifyDelivery(ledger, finalReport, receipt, delivered) {
  const checked = verifyDashboard(ledger, finalReport);
  if (!receipt || receipt.valid !== true || receipt.ledgerSha256 !== checked.ledgerSha256 ||
      receipt.reportSha256 !== checked.reportSha256) throw Error('finalizer receipt does not bind this ledger and report');
  if (typeof delivered !== 'string' || delivered !== finalReport) throw Error('delivered report differs from finalized report (including whitespace)');
  return { valid: true, scope: 'exact supplied delivery bytes', ledgerSha256: checked.ledgerSha256,
    reportSha256: hash(delivered), limitation: 'Checks supplied bytes, not a subsequent UI rendering, diagnosis or transport.' };
}

/** Assemble structured output without having a model retype the report string. */
export function assembleDelivery(ledger, finalReport, receipt, fields) {
  verifyDelivery(ledger, finalReport, receipt, finalReport);
  if (!fields || typeof fields !== 'object' || Array.isArray(fields) || Object.hasOwn(fields, 'report'))
    throw Error('fields must be an object without a report property');
  const output = JSON.stringify({ ...fields, report: finalReport });
  verifyDelivery(ledger, finalReport, receipt, JSON.parse(output).report);
  return output;
}
```

</details>

**依据 4 · 作者声明**：[docs/migration-v2.md:15-24](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/docs/migration-v2.md#L15-L24)

版本迁移时用户可见的契约。

<details>
<summary>查看原文（10行）</summary>

```text
| Contract | v1.9.1 | Merged main | Upgrade action |
| --- | --- | --- | --- |
| Action score output | Missing score fell back to numeric 0 | Empty diff yields empty `score` plus `skipped=true`; comment, SARIF, thresholds and gates are skipped | Branch on `skipped` before parsing score; absence is neither a clean verdict nor zero |
| Action mode input | Described all six modes | Only `review` admitted; unsupported modes fail before a request | Move architecture/debt/test/health/sweep workflows to interactive agents; do not expect API tools or edits |
| Report admission | Previously permissive parsing paths | Invalid, truncated or ambiguous reports fail closed | Handle errors explicitly; do not map failed reports to passing scores |
| Health evidence status | A dimension without findings receives 100; only PR without a diff is omitted | A required dimension with decisive missing evidence is unassessed; numeric composite is withheld. PR without a diff alone is skipped | Consumers must accept an absent numeric composite, preserve the missing-evidence reason and not convert absence to zero or 100 |
| Health delivery | Markdown dashboard and manually derived weighted score | One capped ledger; bundled Node finalization/receipt/delivery tools when execution is available; exact supplied delivery bytes are checked | Preserve ledger and report correspondence, avoid retyping finalized text, declare non-executed fallback limits. A receipt does not prove the diagnosis |
| Sweep max_iterations | Non-critical re-scan rounds capped; Critical findings exempt from that cap | All repair rounds count, including initial and Critical-only rounds | Revisit configured budgets; expect unresolved findings at the stop boundary instead of assuming Critical work continues outside the cap |
| Sweep authorization | A separate fixed pre-flight consent interaction | Existing explicit authorization is reused; missing edit authority still requires approval | Automation must not depend on a mandatory repeated Y/n prompt; state scope and edit authority clearly |
| Sweep report | Fix log and Health Score Delta/After layout | Final health dashboard contract plus supported stop reason and residuals | Custom consumers of the old layout need updating. The shipped parser preserves legacy After-score recognition; that does not make every custom consumer compatible |
```

</details>

#### 缺口

- 未测试真实流水线、客户端渲染和旧消费端。
  **影响**：下游可能把空值误判为成功。
  **进一步探讨**：用空 diff、不可评和明确失败三例比对下游。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · Lean 验证可证明什么，遇到未知如何退出？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

新技能要求先明确独立合约，再使用识别受限源码形态的前端交给 Lean。样例支持整数谓词、工作进程退出和批量更新等具体族。以 Python 主检查器为代表，找到可信 Lean 可执行文件，在可写临时目录中核验证书，并对不合格程序、环境或超时用 unverified 退出。证书约束识别模型和指定性质，未识别程序、其他副作用及运行环境仍需原生测试。

#### 证据与依据

**依据 1 · 源码核查**：[skills/brooks-verify/SKILL.md:2-15](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/skills/brooks-verify/SKILL.md#L2-L15)

合约和源码族的白名单。

<details>
<summary>查看原文（14行）</summary>

```text
name: brooks-verify
description: >
  Verify a supported Python integer predicate, stable deduplication cost,
  validate-before-write batch update, Bash/xargs worker exit propagation,
  Go file handle lifetimes, Go 1.22 loop capture and callback completion,
  Python cross-call Fibonacci cache correctness, Java date formatter concurrency,
  or JavaScript comma-separated word-list acceptance
  against an explicit contract with Lean 4.
  Trigger for requests for formal verification, proof of order or failure
  behavior, or a certified counterexample to a stated obligation.
  Explain confirmed defects using the project's finding convention drawn from
  twelve classic engineering books.
  Do NOT trigger for: general PR reviews, architecture audits, debt assessments,
  test-suite reviews, health dashboards, automated fixes, or Lean tutorials.
```

</details>

**依据 2 · 源码核查**：[skills/brooks-verify/SKILL.md:22-34](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/skills/brooks-verify/SKILL.md#L22-L34)

依赖与独立合约工作流。

<details>
<summary>查看原文（13行）</summary>

```text
## Setup

Read `verify-guide.md` in this directory and the Iron Law in
`../_shared/common.md`. Use the verification result format in the guide.
Python 3, a trusted Lean 4 executable on PATH and a writable temporary directory are required to run the checker.

## Process

1. Identify the exact source file and its governing contract (Step 1 of the guide).
2. Encode the independent contract and run the bundled checker (Steps 2–3).
3. Report the kernel result, its scope and any reachable witness (Step 4).

**Mode line in report:** `Contract Verification`
```

</details>

**依据 3 · 源码核查**：[skills/brooks-verify/scripts/lean_review.py:225-250](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/skills/brooks-verify/scripts/lean_review.py#L225-L250)

内核调用、时限及三类退出码。

<details>
<summary>查看原文（26行）</summary>

```text
def certify(program):
    # Resolve the trusted installed binary outside the reviewed project's environment.
    binary = shutil.which("lean")
    if not binary:
        raise ValueError("Lean 4 executable is unavailable")
    binary = os.path.abspath(binary)
    with tempfile.TemporaryDirectory() as work:
        path = Path(work, "Review.lean")
        path.write_text(program, encoding="utf-8")
        env = {k: v for k, v in os.environ.items() if k not in ("LEAN_PATH", "LEAN_SRC_PATH")}
        result = subprocess.run([binary, str(path)], cwd=work, env=env,
                                capture_output=True, text=True, timeout=20)
        if result.returncode or result.stderr.strip() or result.stdout.strip():
            raise ValueError("Lean did not certify the obligation: " +
                             (result.stdout + result.stderr).strip()[:1000])


if __name__ == "__main__":
    try:
        if len(sys.argv) != 3:
            raise ValueError("Usage: lean_review.py SOURCE.py CONTRACT.json")
        output = check(*sys.argv[1:])
    except (ValueError, SyntaxError, OSError, subprocess.TimeoutExpired, RecursionError) as error:
        output = {"status": "unverified", "reason": str(error)}
    print(json.dumps(output))
    sys.exit({"verified": 0, "counterexample": 1, "unverified": 2}[output["status"]])
```

</details>

#### 缺口

- 本次未重放任何证书或原生用例。
  **影响**：无法把工具流程认作复现实验。
  **进一步探讨**：对同一合约比较固定程序、已知错误和未知形状。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 现有评估支持什么？

**研究主题**：贡献与相对优势、工程质量与复用、缺陷与关键质疑

#### 完整回答

作者固定文档区分既有案例、代码修复后的确认和冻结检查器的较新迁移测试。冻结版本对 13 个未见 CLI 全部弃判，因此该批样本没有正向准确率可估。后来源码绑定的策略或重放记录只能提供相应版本和场景的证据，不填补盲测缺口。规则和报告结构可从固定源核查，评审本身还需要对同一模型、输入、成本和真实问题做对照。

#### 证据与依据

**依据 1 · 作者声明**：[docs/research/001-evidence.md:12-33](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/docs/research/001-evidence.md#L12-L33)

分母、零结论及独立对照。

<details>
<summary>查看原文（22行）</summary>

```text
## Transfer to previously untested tools

Coverage counts projects that received a proof or certified counterexample
from the checker frozen for each round. The two contracts have separate
denominators. Follow-ups on known tools use the original blind results
as controls and do not contribute fresh blind successes.

| Frozen CLI round | Version mismatch conclusive / tested | Missing input conclusive / tested | Verified tools with observed mutations / verified tools |
|---|---:|---:|---:|
| [Three releases](001-blind-cli/) | 0/2 | 0/1 | 0/0 |
| [Four releases](001-blind-four/) | 0/2 | 0/2 | 0/0 |
| [Four further releases](001-blind-next/) | 0/2 | 0/2 | 0/0 |
| [Integration holdout](001-blind-integration/) | 0/1 | 0/1 | 0/0 |

Across these successive checker revisions, all 13 held-out CLI projects
received an abstention. These purposive trials supply no positive-verdict
precision estimate. The integration holdout records a failed success control
and a separately identified exploratory rerun. Earlier independent evidence
includes the [seven-source comparison](001-independent/) and the
[three-source holdout](001-independent/holdout/). The seven-source comparison
found zero approvals in 18 failure runs with target writes. Its two approved
samples preserved the targets in all 16 observed failure runs.
```

</details>

**依据 2 · 作者声明**：[docs/research/001-evidence.md:35-48](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/docs/research/001-evidence.md#L35-L48)

基于源码绑定的后续证据。

<details>
<summary>查看原文（14行）</summary>

```text
## Source-bound evidence and replay

Each study links the original sources or distribution, contract, checked
results, assumptions and reproduction command. Use a full Git checkout;
frozen revisions must be reachable. The [nine-case replay](verify-evidence.md)
covers the other capabilities of the skill.

| Contract or profile | Evidence |
|---|---|
| Staged multi-file updates and equivalent loops | [Original case](logic-lens-001/), [independent comparison](001-independent/) |
| Patch context mismatch | [OpenAI Cookbook](001-cookbook/), [patch-ng original and repair](001-patch-ng/) |
| Required version field | [Hermes original and repair](001-hermes/) |
| Required version match in a release CLI | [bump2version and mutant](001-bump2version/), [tbump and bumpver](001-version-clis/), [staged bumpver](001-bumpver-staged/), [Punch](001-punch/), [rpl](001-rpl/), [sedeuce](001-sedeuce/) |
| Required input exists | [pyupgrade](001-pyupgrade/), [isort](001-isort/), [autoflake](001-autoflake/), [reorder-python-imports](001-reorder-python-imports/), [ssort](001-ssort/) |
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:5-16](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/CHANGELOG.md#L5-L16)

作者区分新功能与未建立的模型增益。

<details>
<summary>查看原文（12行）</summary>

```text
## [2.1.0] - 2026-12-02

### Added

- Add the independent `brooks-verify` Agent Skill. Its Python frontends recognize bounded Python, Bash, Go, Java and JavaScript source forms and submit explicit contract obligations to Lean 4. Reports include a proof or counterexample for the recognized model, or explain why verification stopped. The skill has a separate entry point from PR review, paired evals, and a [shipping-policy walkthrough](docs/lean-review.md) (#51).
- Include original logic-lens inputs, contracts, certificate evidence, native runtime comparisons and Linux CI replays for update ordering, exit propagation, resource lifetimes, concurrency, predicate boundaries, cache invariants, word-list acceptance and deduplication costs. An independent Node.js updater exercises transfer beyond the original cases. The [current evidence table](docs/research/verify-evidence.md) distinguishes the original defects from narrower properties, fixed-only controls and an independent transfer experiment.
- Extend the multi-file updater checker to pinned CLI releases and repaired implementations. The [001 evidence index](docs/research/001-evidence.md) links frozen blind predictions, Lean certificates and native traces for version mismatches and missing inputs. The frozen checkers abstained on all 13 previously unseen CLI tools. Later source-bound profiles cover specific tools and repairs. Keep the check optional for new implementations (#52).

### Changed

- Diagnose the six skills' limited comparative evidence and add bounded causal checks for change attribution, graph edge types, test witnesses, debt priority uncertainty, capped dashboard completeness and sweep repair verification. These offline improvements do not establish new model efficacy (#50).
- Pin the DSH market entry to the published 2.0.0 artifact. The next index refresh follows registry publication and verification.
```

</details>

#### 缺口

- 未重放记录，泛化证据有限。
  **影响**：发布前描述可能被误读为普遍可靠。
  **进一步探讨**：对未见样本记录弃判率、误报和验证耗时。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时继续采用，怎样对照人工评审？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

试用场景是维护者需要审阅同类小改动，手工流程用项目清单和测试。先比较固定模型、相同 diff 与独立人工裁判下的有效发现、无效发现和复核时间。单独选择一个已知的合约用原生测试对照 Lean，设置不可评即回人工。若额外环境、维护合约或归因开销超过节省，沿用人工清单和原生测试。升级前检查 CI 消费状态、Health 权重和缺评。

#### 证据与依据

**依据 1 · 源码核查**：[skills/brooks-verify/SKILL.md:22-34](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/skills/brooks-verify/SKILL.md#L22-L34)

验证独立工作流需要工具链。

<details>
<summary>查看原文（13行）</summary>

```text
## Setup

Read `verify-guide.md` in this directory and the Iron Law in
`../_shared/common.md`. Use the verification result format in the guide.
Python 3, a trusted Lean 4 executable on PATH and a writable temporary directory are required to run the checker.

## Process

1. Identify the exact source file and its governing contract (Step 1 of the guide).
2. Encode the independent contract and run the bundled checker (Steps 2–3).
3. Report the kernel result, its scope and any reachable witness (Step 4).

**Mode line in report:** `Contract Verification`
```

</details>

**依据 2 · 作者声明**：[docs/migration-v2.md:15-24](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/docs/migration-v2.md#L15-L24)

迁移会影响消费端。

<details>
<summary>查看原文（10行）</summary>

```text
| Contract | v1.9.1 | Merged main | Upgrade action |
| --- | --- | --- | --- |
| Action score output | Missing score fell back to numeric 0 | Empty diff yields empty `score` plus `skipped=true`; comment, SARIF, thresholds and gates are skipped | Branch on `skipped` before parsing score; absence is neither a clean verdict nor zero |
| Action mode input | Described all six modes | Only `review` admitted; unsupported modes fail before a request | Move architecture/debt/test/health/sweep workflows to interactive agents; do not expect API tools or edits |
| Report admission | Previously permissive parsing paths | Invalid, truncated or ambiguous reports fail closed | Handle errors explicitly; do not map failed reports to passing scores |
| Health evidence status | A dimension without findings receives 100; only PR without a diff is omitted | A required dimension with decisive missing evidence is unassessed; numeric composite is withheld. PR without a diff alone is skipped | Consumers must accept an absent numeric composite, preserve the missing-evidence reason and not convert absence to zero or 100 |
| Health delivery | Markdown dashboard and manually derived weighted score | One capped ledger; bundled Node finalization/receipt/delivery tools when execution is available; exact supplied delivery bytes are checked | Preserve ledger and report correspondence, avoid retyping finalized text, declare non-executed fallback limits. A receipt does not prove the diagnosis |
| Sweep max_iterations | Non-critical re-scan rounds capped; Critical findings exempt from that cap | All repair rounds count, including initial and Critical-only rounds | Revisit configured budgets; expect unresolved findings at the stop boundary instead of assuming Critical work continues outside the cap |
| Sweep authorization | A separate fixed pre-flight consent interaction | Existing explicit authorization is reused; missing edit authority still requires approval | Automation must not depend on a mandatory repeated Y/n prompt; state scope and edit authority clearly |
| Sweep report | Fix log and Health Score Delta/After layout | Final health dashboard contract plus supported stop reason and residuals | Custom consumers of the old layout need updating. The shipped parser preserves legacy After-score recognition; that does not make every custom consumer compatible |
```

</details>

**依据 3 · 作者声明**：[docs/research/001-evidence.md:3-10](https://github.com/hyhmrright/brooks-lint/blob/4785c582127c704cba95c3fd58d3e98306ec0998/docs/research/001-evidence.md#L3-L10)

作者对陌生项目建议可选。

```text
For a pinned integration with an explicit failure policy, require the source
binding, Lean certificate and native replay together. Inspect the exact
command, target set (including config or version records), modeled failure,
and filesystem assumptions in the profile. A certified violating witness
can block that invocation. Recheck after source, release, arguments or
environment changes. For unfamiliar projects keep verification optional and
route an abstention to native tests or review. Crash recovery, concurrent
file replacement and commit-time I/O errors require separate contracts.
```

#### 缺口

- 实际付费、耗时和减少返工程度未知。
  **影响**：不能预先承诺替代人工评审。
  **进一步探讨**：用一对小 PR 和一条已知合约执行盲评。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
