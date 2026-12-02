# DSH Teamflow

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a187cfa](https://github.com/MichaelShii/dsh-plugin-teamflow/tree/a187cfa7f526f8282a718433d6bd22ca23ed8785)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichaelShii/dsh-plugin-teamflow) [![npm 30d 2,899](https://img.shields.io/static/v1?label=npm+30d&message=2%2C899&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-teamflow) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-teamflow)
<!-- END META -->

> **功能**：在 DSH 建立团队流水线并返回运行标识。

> **亮点**：在 DSH 建立团队流水线并返回运行标识。 [Q01](#research-q01)

> **主要限制**：复杂模式可能额外占用模型用量。[Q02](#research-q02)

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
  - [Q01 · 团队入口提供什么可见状态？](#detail-section-11)
  - [Q02 · 从需求到运行 ID 如何验证？](#detail-section-12)
  - [Q03 · 怎样在明确的项目权限内试用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望按角色组织需求、计划和执行的项目维护者

在同一普通会话手工分配步骤和追踪进度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 团队运行 | 发起工作流、查询状态 | 依赖 Agent、子代理和模型 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Agent 与已允许的项目环境 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH Agent 与已允许的项目环境 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 建立团队流水线并返回运行标识。 | 实际收益未测 |

> **思考**：复杂模式可能额外占用模型用量。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 建立团队流水线并返回运行标识。 [Q01](#research-q01)

启动需找到当前 Agent，预检可提升执行模式或记录预检异常，再发起流水线。返回 ok 和 runId 标记启动动作已交接，不能把它作最终交付或全部子环节成功。

<a id="detail-section-5"></a>

### 1.4 主要限制

复杂模式可能额外占用模型用量。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

希望把需求分阶段的 DSH 团队可先试一个小任务。相比人工跟踪多会话，入口能返回流水线身份并显式看到中断记录。若身份与任务交付对不上，就回原流程。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、host/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用小型无敏感任务，保留原工作流。跟踪一个 runId、阶段成本、实际产物和中断是否可见。若 runId 无对应结果或额外角色只增重，就停止并回原流程。

**分析版本**

- **仓库**：[MichaelShii/dsh-plugin-teamflow](https://github.com/MichaelShii/dsh-plugin-teamflow)
- **版本号**：0.3.5（[固定提交 a187cfa](https://github.com/MichaelShii/dsh-plugin-teamflow/tree/a187cfa7f526f8282a718433d6bd22ca23ed8785)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按同一需求比较回执、耗时和失败处理。[Q03](#research-q03)

用小型无敏感任务，保留原工作流。跟踪一个 runId、阶段成本、实际产物和中断是否可见。若 runId 无对应结果或额外角色只增重，就停止并回原流程。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 111 | 10522 | — | — | 296233 |
| .ts | source | 43 | 18161 | 11950 | 5553 | — |
| .tsx | source | 4 | 2972 | 2404 | 499 | — |
| .mjs | source | 8 | 2251 | 1717 | 426 | — |
| .js | test | 47 | 11436 | 8129 | 2695 | — |
| .mjs | test | 1 | 235 | 199 | 16 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichaelShii/dsh-plugin-teamflow/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/MichaelShii/dsh-plugin-teamflow/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/MichaelShii/dsh-plugin-teamflow/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 建立团队流水线并返回运行标识。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队入口提供什么可见状态？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

模型工具和 Web Remote 同时挂载，启动会读取已有 journal，并报告发现的中断流水线。比逐条会话找执行记录，用户可拿运行标识对照任务。但中断发现或新运行 ID 仍要另核实际产物。

#### 证据与依据

**依据 1 · 源码核查**：[host/index.ts:875-897](https://github.com/MichaelShii/dsh-plugin-teamflow/blob/a187cfa7f526f8282a718433d6bd22ca23ed8785/host/index.ts#L875-L897)

加载记录并注册远端和工具。

<details>
<summary>查看原文（23行）</summary>

```text
    // 断点续跑基座：加载磁盘 journal；running/pending 残留 → 标记 interrupted
    let interruptedCount = 0
    try {
      for (const { journal, wasInterrupted } of loadJournals()) {
        runs.set(journal.id, journal)
        if (wasInterrupted) interruptedCount++
      }
    } catch (e) {
      console.error('[teamflow] 启动加载 journal 失败', e?.message)
    }
    // 团队选择已通过 UI "+" 按钮驱动，不再需要 prompt 注入引导模型
    ctx.typert.register({
      package: 'dsh-plugin-teamflow',
      face: 'host',
      schemas: [],
      model: { services: [], events: [], objects: [] },
      invocations: TEAMFLOW_DESCRIPTORS,
    })
    const modelTools = registerTools(ctx)
    console.log(
      `[teamflow] host 就绪：backlog 根 ${teamflowRoot()}，Remote ${TEAMFLOW_DESCRIPTORS.length} 个，`
      + `工具 ${modelTools} 个${interruptedCount > 0 ? `，⚠ 发现 ${interruptedCount} 条中断的流水线（可用 teamflow_resume 从断点重跑）` : ''}`,
    )
```

</details>

#### 缺口

- Web 状态和落盘一致性未验证
  **影响**：中断提示不代表可继续
  **进一步探讨**：在隔离项目对照主动暂停和重载

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 从需求到运行 ID 如何验证？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

启动需找到当前 Agent，预检可提升执行模式或记录预检异常，再发起流水线。返回 ok 和 runId 标记启动动作已交接，不能把它作最终交付或全部子环节成功。

#### 证据与依据

**依据 1 · 源码核查**：[host/index.ts:1240-1258](https://github.com/MichaelShii/dsh-plugin-teamflow/blob/a187cfa7f526f8282a718433d6bd22ca23ed8785/host/index.ts#L1240-L1258)

模式选择与启动回执。

<details>
<summary>查看原文（19行）</summary>

```text
        const needDesign = (opts as Record<string, unknown>).needDesign === true
        const up = guardrailUpgrade(explicit, !!(opts as Record<string, unknown>).lite, pre.verdict.mode, { needDesign })
        if (up) {
          const fromMode = (explicit !== undefined || (opts as Record<string, unknown>).lite) ? (explicit || 'lite') : pre.verdict.mode
          if (MODE_RANK[fromMode] < MODE_RANK[up]) (pre.verdict as unknown as Record<string, unknown>).__upgradedFrom = fromMode
          opts.mode = up
          if (up !== 'lite' && up !== 'tech' && up !== 'patch') (opts as Record<string, unknown>).lite = false
        }
        if (pre.verdict.needDesign) opts.needDesign = true
        ;(opts as Record<string, unknown>).__triage = pre.verdict
      } else if (pre.error) {
        ;(opts as Record<string, unknown>).__triageError = pre.error
      }
      triageCacheSettle(pre.cacheKey) // 决策已用完 → 清除「待决策」
      const runId = startPipeline(agent, req, opts, undefined)
      const sc = workspaceScopeOf(agent)
      return { ok: true, runId, workspace: sc, product: opts.productRoot ? normalizeRoot(opts.productRoot) : null }
    } catch (e) {
      return { ok: false, error: String((e && e.message) || e) }
```

</details>

#### 缺口

- 预检建议和实际子任务完成未测
  **影响**：复杂模式可能额外占用模型用量
  **进一步探讨**：对照小需求、预检失败和实际产物

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样在明确的项目权限内试用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用小型无敏感任务，保留原工作流。跟踪一个 runId、阶段成本、实际产物和中断是否可见。若 runId 无对应结果或额外角色只增重，就停止并回原流程。

#### 证据与依据

**依据 1 · 源码核查**：[host/index.ts:880-897](https://github.com/MichaelShii/dsh-plugin-teamflow/blob/a187cfa7f526f8282a718433d6bd22ca23ed8785/host/index.ts#L880-L897)

中断和状态诊断。

<details>
<summary>查看原文（18行）</summary>

```text
        if (wasInterrupted) interruptedCount++
      }
    } catch (e) {
      console.error('[teamflow] 启动加载 journal 失败', e?.message)
    }
    // 团队选择已通过 UI "+" 按钮驱动，不再需要 prompt 注入引导模型
    ctx.typert.register({
      package: 'dsh-plugin-teamflow',
      face: 'host',
      schemas: [],
      model: { services: [], events: [], objects: [] },
      invocations: TEAMFLOW_DESCRIPTORS,
    })
    const modelTools = registerTools(ctx)
    console.log(
      `[teamflow] host 就绪：backlog 根 ${teamflowRoot()}，Remote ${TEAMFLOW_DESCRIPTORS.length} 个，`
      + `工具 ${modelTools} 个${interruptedCount > 0 ? `，⚠ 发现 ${interruptedCount} 条中断的流水线（可用 teamflow_resume 从断点重跑）` : ''}`,
    )
```

</details>

**依据 2 · 源码核查**：[host/index.ts:1253-1258](https://github.com/MichaelShii/dsh-plugin-teamflow/blob/a187cfa7f526f8282a718433d6bd22ca23ed8785/host/index.ts#L1253-L1258)

启动回执与异常。

```text
      triageCacheSettle(pre.cacheKey) // 决策已用完 → 清除「待决策」
      const runId = startPipeline(agent, req, opts, undefined)
      const sc = workspaceScopeOf(agent)
      return { ok: true, runId, workspace: sc, product: opts.productRoot ? normalizeRoot(opts.productRoot) : null }
    } catch (e) {
      return { ok: false, error: String((e && e.message) || e) }
```

#### 缺口

- 状态、模型用量和退出留存不明
  **影响**：同一项任务可能因模式不同多跑角色
  **进一步探讨**：按同一需求比较回执、耗时和失败处理

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
