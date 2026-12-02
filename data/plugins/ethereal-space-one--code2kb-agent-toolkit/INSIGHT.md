# Code2KB for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[28edc19](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/tree/28edc19dc324bf98a74d473e08ca2b0250020c04)

<!-- BEGIN META -->
[![GitHub ★ 86](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=86&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit)
<!-- END META -->

> **功能**：在 DSH 注册代码知识提取工作流，提供独立审核与发布校验。

> **亮点**：[Q01](#research-q01) 保留固定源码和审核记录，限制可发布条目。

> **主要限制**：[Q02](#research-q02) 审核元数据和事实、权限之间有什么区别？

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
  - [Q01 · 插件给代码知识整理提供什么？](#detail-section-11)
  - [Q02 · 发布规则核对什么，缺少什么？](#detail-section-12)
  - [Q03 · 谁适合试，何时退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 把代码中的可验证业务规则整理为团队知识。

人工读代码、写稿和复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Skill | 代码知识工作流 | 授权来源与人工审核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 技能与 Python CLI | 是 | 注册和验证 | 回手工 |
| 已授权的固定源码 | 是 | 建立来源 | 停止发布 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用小模块对照手工整理与可追依据 | 与旧路径结果一致 |
| 退出 | 检查草稿、来源和发布清单后决定 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 源码、模型及本地内容 | 环境核对和对照 | 实际投入未测 |
| 退出 | 草稿和发布视图 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 保留固定源码和审核记录，限制可发布条目。 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 审核元数据和事实、权限之间有什么区别？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留固定源码和审核记录，限制可发布条目。

Skill 负责工作流，Python CLI 校验审核状态和可发布视图。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 审核元数据和事实、权限之间有什么区别？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 检查草稿、来源和发布清单后决定

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、dsh/skill.md、index.mjs、package.json、validation/knowledge.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Ethereal-Space-one/code2kb-agent-toolkit](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit)
- **版本号**：2.5.1（[固定提交 28edc19](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/tree/28edc19dc324bf98a74d473e08ca2b0250020c04)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 一套固定证据格式可减少后续查证。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 191 | 7639 | — | — | 159763 |
| .ts | source | 3 | 119 | 62 | 42 | — |
| .md | example | 1 | 19 | — | — | 248 |
| .mjs | source | 1 | 33 | 23 | 7 | — |
| .md | test | 10 | 397 | — | — | 7899 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 28edc19dc324bf98a74d473e08ca2b0250020c04，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件给代码知识整理提供什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

根 Host 将工作流注册为 Skill，驱动模型从固定源码整理业务知识。对照手工笔记，文档要求另建知识项目并留提交与审核记录，验证由随包 Python CLI 执行，不是仅靠 DSH 注册完成。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/cordis.patch.yml#L1-L4)

根挂载

```text
- insert:
    - id: code2kb
      # Must be the published package name — the loader imports this specifier.
      name: 'code2kb-dsh'
```

**依据 2 · 源码核查**：[index.mjs:20-32](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/index.mjs#L20-L32)

实际注册发布工作流 Skill

<details>
<summary>查看原文（13行）</summary>

```text
export function apply(ctx) {
  const content = readFileSync(SKILL_BODY_URL, "utf8").replaceAll(
    "__TOOLKIT_DIR__",
    () => TOOLKIT_DIR,
  );
  ctx.skills.register({
    name: "code2kb",
    description:
      "Extract evidence-checked business and engineering knowledge from pinned source revisions into a searchable knowledge base. Guides an agent through the Code2KB workflow (inventory, evidence, drafting, review) and runs the bundled code2kb CLI to check, approve, and publish governed knowledge views.",
    source: `code2kb-dsh@${pkg.version} (bundled Code2KB Agent Toolkit ${pkg.version})`,
    content,
  });
  ctx.logger.info('[code2kb] registered skill "code2kb"');
```

</details>

**依据 3 · 源码核查**：[dsh/skill.md:30-49](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/dsh/skill.md#L30-L49)

作者工作流区分源码固定、审核及发布

<details>
<summary>查看原文（20行）</summary>

```text
## Workflow

1. **Route first.** Read `skills/extract-app-knowledge/SKILL.md` from the
   bundled root. It selects exactly one workflow by the conversation language:
   the Chinese workflow (`contracts/chinese-workflow.md`) or the English
   workflow (`contracts/english-workflow.md`). Follow that one workflow; do not
   merge both.
2. **Set up the knowledge project.** Follow the workflow to create the
   knowledge project (separate from the source repo), copy the config template
   from `templates/`, and pin each source repository to an exact commit
   (`git rev-parse HEAD`). Prefer a small, well-defined module for the first
   extraction.
3. **Extract, then check.** After the AI writes the knowledge files, run the
   bundled CLI (see below) — `check` first, then follow the workflow's review
   path (`impact → confirm-claims → prepare`, then human `approve` or
   `policy-review`).
4. **Publish is separate from approval.** `check` passing does not mean the
   content is approved or that natural-language conclusions are correct. Only
   publish after the review the workflow requires and after confirming the
   user's authorization for this run.
```

</details>

#### 缺口

- 没有实际知识项目
  **影响**：无法判断结论准确性
  **进一步探讨**：用小模块对照手工整理与可追依据

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 发布规则核对什么，缺少什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

发布候选须当前适用、已有人工或策略审核，内部和提纲类型会排除。已人工审核记录校验审核人和日期。字段满足不验证自然语言事实或授权真实性，发布动作仍需独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/skill.md:30-49](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/dsh/skill.md#L30-L49)

作者工作流区分源码固定、审核及发布

<details>
<summary>查看原文（20行）</summary>

```text
## Workflow

1. **Route first.** Read `skills/extract-app-knowledge/SKILL.md` from the
   bundled root. It selects exactly one workflow by the conversation language:
   the Chinese workflow (`contracts/chinese-workflow.md`) or the English
   workflow (`contracts/english-workflow.md`). Follow that one workflow; do not
   merge both.
2. **Set up the knowledge project.** Follow the workflow to create the
   knowledge project (separate from the source repo), copy the config template
   from `templates/`, and pin each source repository to an exact commit
   (`git rev-parse HEAD`). Prefer a small, well-defined module for the first
   extraction.
3. **Extract, then check.** After the AI writes the knowledge files, run the
   bundled CLI (see below) — `check` first, then follow the workflow's review
   path (`impact → confirm-claims → prepare`, then human `approve` or
   `policy-review`).
4. **Publish is separate from approval.** `check` passing does not mean the
   content is approved or that natural-language conclusions are correct. Only
   publish after the review the workflow requires and after confirming the
   user's authorization for this run.
```

</details>

**依据 2 · 源码核查**：[validation/knowledge.py:143-145](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/validation/knowledge.py#L143-L145)

发布筛当前且获审核的条目

```text
    @property
    def publishable(self) -> bool:
        return self.meta["review_status"] in {"reviewed", "policy_reviewed"} and self.meta["applicability"] == "current" and self.doc_type not in INTERNAL | {"outline"}
```

**依据 3 · 源码核查**：[validation/knowledge.py:417-435](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/validation/knowledge.py#L417-L435)

校验审阅状态和人工审核元数据

<details>
<summary>查看原文（19行）</summary>

```text
        if meta.get("review_status") not in {"draft", "reviewed", "policy_reviewed"} or meta.get("applicability") not in {"current", "superseded"}:
            raise KnowledgeError(f"{relative}: review_status/applicability 无效")
        if not re.search(r"(?m)^# \S", body):
            raise KnowledgeError(f"{relative}: 缺少一级标题")
        module_id = meta.get("module_id") if domain else None
        if domain and (not module_id or not re.fullmatch(r"[a-z][a-z0-9_.-]*", module_id)):
            raise KnowledgeError(f"{relative}: 缺少稳定 module_id")
        if requested_module is not None and domain and module_id != requested_module:
            raise KnowledgeError(f"{relative}: module_id 须与预检模块一致：{requested_module}")
        if len(parts) == 4 and not meta.get("scene_id"):
            raise KnowledgeError(f"{relative}: 场景文件需要 scene_id")
        if meta["review_status"] == "reviewed":
            reviewer, reviewed_at = meta.get("reviewed_by"), meta.get("reviewed_at")
            if not reviewer or not reviewed_at:
                raise KnowledgeError(f"{relative}: reviewed 文件须填真实审核人和日期")
            try:
                date.fromisoformat(reviewed_at)
            except ValueError as exc:
                raise KnowledgeError(f"{relative}: reviewed_at 须为 YYYY-MM-DD") from exc
```

</details>

#### 缺口

- 无一份真实发布验收
  **影响**：下游搜索与外部许可另查
  **进一步探讨**：保留证据抽查，并由操作者审阅

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁适合试，何时退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

维护代码业务知识的操作者可先给一个已授权模块试做草稿。相较手工笔记，Skill 和 CLI 保留固定证据及审核状态。若来源不明、结论不能回查或发布范围不符合授权，停止发布并回原手工档案。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:20-32](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/index.mjs#L20-L32)

实际注册发布工作流 Skill

<details>
<summary>查看原文（13行）</summary>

```text
export function apply(ctx) {
  const content = readFileSync(SKILL_BODY_URL, "utf8").replaceAll(
    "__TOOLKIT_DIR__",
    () => TOOLKIT_DIR,
  );
  ctx.skills.register({
    name: "code2kb",
    description:
      "Extract evidence-checked business and engineering knowledge from pinned source revisions into a searchable knowledge base. Guides an agent through the Code2KB workflow (inventory, evidence, drafting, review) and runs the bundled code2kb CLI to check, approve, and publish governed knowledge views.",
    source: `code2kb-dsh@${pkg.version} (bundled Code2KB Agent Toolkit ${pkg.version})`,
    content,
  });
  ctx.logger.info('[code2kb] registered skill "code2kb"');
```

</details>

**依据 2 · 源码核查**：[dsh/skill.md:30-49](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/dsh/skill.md#L30-L49)

作者工作流区分源码固定、审核及发布

<details>
<summary>查看原文（20行）</summary>

```text
## Workflow

1. **Route first.** Read `skills/extract-app-knowledge/SKILL.md` from the
   bundled root. It selects exactly one workflow by the conversation language:
   the Chinese workflow (`contracts/chinese-workflow.md`) or the English
   workflow (`contracts/english-workflow.md`). Follow that one workflow; do not
   merge both.
2. **Set up the knowledge project.** Follow the workflow to create the
   knowledge project (separate from the source repo), copy the config template
   from `templates/`, and pin each source repository to an exact commit
   (`git rev-parse HEAD`). Prefer a small, well-defined module for the first
   extraction.
3. **Extract, then check.** After the AI writes the knowledge files, run the
   bundled CLI (see below) — `check` first, then follow the workflow's review
   path (`impact → confirm-claims → prepare`, then human `approve` or
   `policy-review`).
4. **Publish is separate from approval.** `check` passing does not mean the
   content is approved or that natural-language conclusions are correct. Only
   publish after the review the workflow requires and after confirming the
   user's authorization for this run.
```

</details>

**依据 3 · 源码核查**：[validation/knowledge.py:143-145](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/validation/knowledge.py#L143-L145)

发布筛当前且获审核的条目

```text
    @property
    def publishable(self) -> bool:
        return self.meta["review_status"] in {"reviewed", "policy_reviewed"} and self.meta["applicability"] == "current" and self.doc_type not in INTERNAL | {"outline"}
```

**依据 4 · 源码核查**：[validation/knowledge.py:417-435](https://github.com/Ethereal-Space-one/code2kb-agent-toolkit/blob/28edc19dc324bf98a74d473e08ca2b0250020c04/validation/knowledge.py#L417-L435)

校验审阅状态和人工审核元数据

<details>
<summary>查看原文（19行）</summary>

```text
        if meta.get("review_status") not in {"draft", "reviewed", "policy_reviewed"} or meta.get("applicability") not in {"current", "superseded"}:
            raise KnowledgeError(f"{relative}: review_status/applicability 无效")
        if not re.search(r"(?m)^# \S", body):
            raise KnowledgeError(f"{relative}: 缺少一级标题")
        module_id = meta.get("module_id") if domain else None
        if domain and (not module_id or not re.fullmatch(r"[a-z][a-z0-9_.-]*", module_id)):
            raise KnowledgeError(f"{relative}: 缺少稳定 module_id")
        if requested_module is not None and domain and module_id != requested_module:
            raise KnowledgeError(f"{relative}: module_id 须与预检模块一致：{requested_module}")
        if len(parts) == 4 and not meta.get("scene_id"):
            raise KnowledgeError(f"{relative}: 场景文件需要 scene_id")
        if meta["review_status"] == "reviewed":
            reviewer, reviewed_at = meta.get("reviewed_by"), meta.get("reviewed_at")
            if not reviewer or not reviewed_at:
                raise KnowledgeError(f"{relative}: reviewed 文件须填真实审核人和日期")
            try:
                date.fromisoformat(reviewed_at)
            except ValueError as exc:
                raise KnowledgeError(f"{relative}: reviewed_at 须为 YYYY-MM-DD") from exc
```

</details>

#### 缺口

- 无工时、命中率和退出数据
  **影响**：不能估算大规模治理成本
  **进一步探讨**：检查草稿、来源和发布清单后决定

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
