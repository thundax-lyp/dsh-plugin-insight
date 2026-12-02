# DSH Flowglass

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[71492a4](https://github.com/Iwctwbh/dsh-flowglass/tree/71492a4556e355504993ad9d2ed6133c92f9ad2e)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Iwctwbh/dsh-flowglass) [![npm 30d 2,340](https://img.shields.io/static/v1?label=npm+30d&message=2%2C340&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flowglass) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-flowglass)
<!-- END META -->

> **功能**：在 DSH 侧栏复盘会话事件并对照并发分支，保留草稿与实际发送区别。

> **亮点**：[Q01](#research-q01) 会话内复盘、并发回执和草稿对照。

> **主要限制**：[Q02](#research-q02) 回放、导出和执行中的状态是否会混淆？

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
  - [Q01 · 怎样定位长会话流程和跨会话结论？](#detail-section-11)
  - [Q02 · 回放、活动执行和数据导出边界如何？](#detail-section-12)
  - [Q03 · 何时值得在保持原宿主路径时观察？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 查找长会话工具失败和多个分支的结果。

人工开多个 DSH 会话查看和复制。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话回放 | 定位过去事件 | 授权、时点及可见范围 |
| 分支对照 | 分析并发结论 | 检查真实回执和草稿 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 右栏、会话及远程服务 | 是 | 显示与对照 | 回独立会话 |
| 可访问的授权会话 | 是 | 回放、搜索和核结果 | 仅可见数据 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 在目标宿主看同一分支和事件 | 事件归属准确 |
| 退出 | 停用并核已经发出的请求 | 宿主可独立继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 事件及 UI 资源 | 检查来源、回执与导出 | 真实耗时未知 |
| 退出 | 可能有活动分支 | 核状态和草稿 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 事件定位 | 按时点投影 | 真实占用 |
| 回执 | 未知保留并可核验 | 实际可恢复性 |

> **思考**：[Q02](#research-q02) 回放、导出和执行中的状态是否会混淆？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 会话内复盘、并发回执和草稿对照。

按固定包入口、源码映射、事件、草稿和退出拆出证据。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 回放、导出和执行中的状态是否会混淆？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先观察已有会话回放，再审核并发采用。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及高负载未验。

- 已检查：作者 README、包清单、源码路径 flowglass/BUILDINFO.json、flowglass/lib/client.js、package.json、plugins/flow/tool.js、plugins/toolbox/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 Flowglass，其他工具分发单元不归本报告。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Iwctwbh/dsh-flowglass](https://github.com/Iwctwbh/dsh-flowglass)
- **版本号**：0.7.4（[固定提交 71492a4](https://github.com/Iwctwbh/dsh-flowglass/tree/71492a4556e355504993ad9d2ed6133c92f9ad2e)）
- **版本日期**：2026-11-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可减少比对并发结论的上下文切换。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 2199 | — | — | 46276 |
| .js | source | 54 | 56038 | 49440 | 5718 | — |
| .mjs | source | 13 | 1130 | 1030 | 63 | — |
| .mjs | example | 1 | 96 | 91 | 2 | — |
| .cjs | source | 27 | 5369 | 4592 | 497 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/Iwctwbh/dsh-flowglass/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：首次研究固定 71492a4556e355504993ad9d2ed6133c92f9ad2e 的 DSH 会话观察、并发回执与退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样定位长会话流程和跨会话结论？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Flowglass 折叠会话事件，用原生侧栏查看时间线；按时点过滤回放。同一界面的结论可先预览再追加目标草稿，追加路径没有提交消息。相较手工翻多个对话，它可在原会话附近比对执行过程。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-41](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/package.json#L24-L41)

根清单装配静态产物与 Web 服务

<details>
<summary>查看原文（18行）</summary>

```text
  ],
  "dsh": {
    "bundle": {
      "patch": "./flowglass/cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-session",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-api-workspace-controller",
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-sidebar-right"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[flowglass/lib/client.js:6810-6828](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/flowglass/lib/client.js#L6810-L6828)

客户端注册原生右栏

<details>
<summary>查看原文（19行）</summary>

```text
        const applyNative = () => {
          {
            if (!disposeType) {
              try { disposeType = tabs.register(definition) } catch (e) { retract(); return }
              disposeBody = nativeSlots && typeof nativeSlots.inject === 'function'
                ? nativeCtx.effect(() => nativeSlots.inject('sidebar.right.pane.tab', () => nativeSlots.register(
                  { name: 'sidebar.right.pane.tab', key: nativeId },
                  (tabProps) => React.createElement(nativeToolbox ? ToolboxNativeTabBody : FlowglassNativeTabBody, tabProps),
                )))
                : null
              // 自有入口 → openTab：自动展开右侧栏；同 pane 重复打开聚焦既有 Tab（Harness 单例语义）
              nativeOpenTab = () => {
                if (controller && typeof controller.openTab === 'function') controller.openTab(nativeKind)
              }
              integration.setNative(true)
            }
          }
        }
        applyNative()
```

</details>

**依据 3 · 源码核查**：[flowglass/BUILDINFO.json:19-28](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/flowglass/BUILDINFO.json#L19-L28)

固定产物对应源码哈希

<details>
<summary>查看原文（10行）</summary>

```text
  "fingerprint": "bb0919b2348984b2",
  "builderVersion": "2",
  "sourceHashes": {
    "plugins/flow/tool.js": "81276ac1591c681815081c8fe3c6fc8ba116b6b3adb5843f77e5d404ac12a33f",
    "plugins/toolbox/client.js": "0d001adac76f9874c80245e144ec1d5cb4080dbdb9ac80ae09b42c2c470c18be",
    "plugins/toolbox/flow-launch.js": "25f0a73b39cd4abb01327c35a71fa8debc63efe55cb55b12117782f472193f1b",
    "plugins/toolbox/flow-stable.js": "6f2b82e482708bf89937cfa3e993e29521d36e716568aabf927b3b86af6946d7",
    "plugins/toolbox/host.js": "680c4b64db304643310affbb073104d46212a26a680df5a0650b56a96079fc23",
    "shared/host.js": "61ddba10a0f27f5706d5ef0e5b6f6b303c31234fef00f52ab9e6fbbdb2f9b63a",
    "shared/runtime.js": "75a6fc739f9e2e018d61c4ace46b24fbe9af8648ec24b549f4e84d2c68f375a5"
```

</details>

**依据 4 · 源码核查**：[plugins/flow/tool.js:591-608](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/flow/tool.js#L591-L608)

会话事件折叠及按时点前缀过滤

<details>
<summary>查看原文（18行）</summary>

```text
    const projectFlowItems = (sid, log, live, replaySeq) => {
      const events = log.events || []
      const prefix = () => replaySeq == null ? events : events.filter((event) => Number(event.seq) <= replaySeq)
      if (live || log.unavailable || events.some((event) => event.type === 'assistant/live-chunk')) return parseItems(prefix(), live)
      // Some adapters mutate a returned events array without changing its count.
      // Exact source comparison prevents a same-count edit from reusing old nodes.
      let sourceJson
      try { sourceJson = JSON.stringify(events) } catch (e) { return parseItems(prefix(), live) }
      if (sourceJson.length > 2000000) return parseItems(prefix(), live)
      const count = log.count == null ? events.length : log.count
      const tailSeq = events.length ? events[events.length - 1].seq : null
      const cached = durableProjectionCache.get(sid)
      let items
      if (log.changed !== true && cached && cached.events === events && cached.length === events.length && cached.count === count && cached.tailSeq === tailSeq && cached.replaySeq === replaySeq && cached.sourceJson === sourceJson) items = cached.items
      else {
        items = parseItems(prefix())
        durableProjectionCache.delete(sid)
        durableProjectionCache.set(sid, { events, length: events.length, count, tailSeq, replaySeq, sourceJson, items })
```

</details>

**依据 5 · 源码核查**：[plugins/toolbox/client.js:3602-3615](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/toolbox/client.js#L3602-L3615)

读取并追加到目标会话草稿

<details>
<summary>查看原文（14行）</summary>

```text
      const putFlowContextIntoDraft = async (sessionId, text, append) => {
        await withSessionProvideInfo(sessionId, (info) => {
          const actions = info && info.props && info.props.inputActions
          const input = info && info.hooks && info.hooks.input
          if (!actions || typeof actions.setDraft !== 'function') throw new Error('目标会话的输入区不可用')
          let next = text
          if (append && input && typeof input.getSnapshot === 'function') {
            const snap = input.getSnapshot()
            const previous = snap && typeof snap.draft === 'string' ? snap.draft : ''
            if (previous.trim()) next = previous.replace(/\s+$/, '') + '\n\n' + text
          }
          actions.setDraft(next)
        })
      }
```

</details>

#### 缺口

- 无真实高负载或多分支任务验收
  **影响**：不能保证投影齐全或完成时间降低
  **进一步探讨**：以已授权的测试会话比对同一事件和结论

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 回放、活动执行和数据导出边界如何？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

回放只读地筛所选时点之前的事件，实时结论转入路径明确拒绝回放中的请求。发送阶段结果不清时通过持久事件匹配核对；缺证据则保持未知，不能凭界面判到底执行几次。诊断导出限于当前可见节点，默认省略摘要，可显式含文字。活动并发任务与只读回放采用不同权限及成本判断。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/flow/tool.js:591-608](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/flow/tool.js#L591-L608)

会话事件折叠及按时点前缀过滤

<details>
<summary>查看原文（18行）</summary>

```text
    const projectFlowItems = (sid, log, live, replaySeq) => {
      const events = log.events || []
      const prefix = () => replaySeq == null ? events : events.filter((event) => Number(event.seq) <= replaySeq)
      if (live || log.unavailable || events.some((event) => event.type === 'assistant/live-chunk')) return parseItems(prefix(), live)
      // Some adapters mutate a returned events array without changing its count.
      // Exact source comparison prevents a same-count edit from reusing old nodes.
      let sourceJson
      try { sourceJson = JSON.stringify(events) } catch (e) { return parseItems(prefix(), live) }
      if (sourceJson.length > 2000000) return parseItems(prefix(), live)
      const count = log.count == null ? events.length : log.count
      const tailSeq = events.length ? events[events.length - 1].seq : null
      const cached = durableProjectionCache.get(sid)
      let items
      if (log.changed !== true && cached && cached.events === events && cached.length === events.length && cached.count === count && cached.tailSeq === tailSeq && cached.replaySeq === replaySeq && cached.sourceJson === sourceJson) items = cached.items
      else {
        items = parseItems(prefix())
        durableProjectionCache.delete(sid)
        durableProjectionCache.set(sid, { events, length: events.length, count, tailSeq, replaySeq, sourceJson, items })
```

</details>

**依据 2 · 源码核查**：[plugins/flow/tool.js:2467-2472](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/flow/tool.js#L2467-L2472)

回放时拒绝导入实时结论

```text
      else if (action === 'fzoom-relay' && typeof el.sid === 'string' && el.sid) {
        if (st.replaySeq != null) return { ok: false, error: '只读回放中不能带入实时结论，请先返回最新。', html: '', state: wireState() }
        // 会话互通：取源会话最近一条助手结论全文，交 Client 带入/发送到目标会话（沿用「带入会话」机制）
        const r = await readLog(el.sid)
        const items = parseItems(r.events || [])
        let lastAi = null
```

**依据 3 · 源码核查**：[plugins/toolbox/client.js:3912-3942](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/toolbox/client.js#L3912-L3942)

用持久事件核对未知回执且不重发

<details>
<summary>查看原文（31行）</summary>

```text
      const reconcileFlowLaunch = async () => {
        if (!flowLaunchBatch || flowLaunchBusyRef.current) return
        flowLaunchBusyRef.current = true; setFlowUiBusy(true)
        try {
        for (const item of flowLaunchBatch.items) {
          if (item.status !== 'unknown' || item.stage !== 'send' || !item.sid || item.beforeSeq == null) continue
          try {
            await withZoomBinding(item.sid, (binding) => {
              const snapshot = binding.eventSource && binding.eventSource.getSnapshot()
              const events = flowDurableEvents(snapshot)
              const found = events && events.some((entry) =>
                entry.seq > item.beforeSeq && entry.type === 'user/message' && entry.data && Array.isArray(entry.data.content)
                  && entry.data.content.filter((part) => part.type === 'text').map((part) => part.text).join('') === flowLaunchBatch.prompt)
              if (found) { item.status = 'success'; item.error = '' }
            })
          } catch (e) {}
        }
        saveFlowLaunchBatch(flowLaunchBatch)
        await registerFlowLaunch(flowLaunchBatch)
        setFlowUiNotice('已核对可用事件；未找到可靠回执的分支保留未知状态，不会重复发送。')
        } finally { flowLaunchBusyRef.current = false; setFlowUiBusy(false) }
      }
      React.useEffect(() => {
        try {
          const batch = JSON.parse(localStorage.getItem(RT.storageKey('flow.launch.' + encodeURIComponent(currentCwd || ''))) || 'null')
          if (batch && Array.isArray(batch.items)) {
            batch.items = batch.items.slice(0, 4).map((item) => ({ ...item, status: item.status === 'pending' ? 'unknown' : item.status }))
            setFlowLaunchBatch(batch)
          } else setFlowLaunchBatch(null)
        } catch (e) { setFlowLaunchBatch(null) }
      }, [currentCwd])
```

</details>

**依据 4 · 源码核查**：[plugins/toolbox/client.js:5200-5222](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/toolbox/client.js#L5200-L5222)

可见节点导出及默认不附摘要

<details>
<summary>查看原文（23行）</summary>

```text
        if (!flow) return
        const bounds = flow.getBoundingClientRect()
        const cards = [...flow.querySelectorAll('[data-flow-main-card],.fl-iocard,[data-map-node],.fl-overview-card')]
          .filter((node) => node.getClientRects().length && !node.closest('.fl-rail'))
          .map((node) => {
            const rect = node.getBoundingClientRect()
            return { kind: node.getAttribute('data-flow-role') || (node.hasAttribute('data-map-node') ? '关系节点' : '工具'),
              status: node.getAttribute('data-flow-status') || node.getAttribute('data-flow-state') || (node.closest('[data-flow-status]') && node.closest('[data-flow-status]').getAttribute('data-flow-status')) || (node.closest('.fl-tool-row') && node.closest('.fl-tool-row').querySelector('[data-flow-status]') && node.closest('.fl-tool-row').querySelector('[data-flow-status]').getAttribute('data-flow-status')) || 'unknown',
              x: Math.round(rect.left - bounds.left), y: Math.round(rect.top - bounds.top), width: Math.round(rect.width), height: Math.round(rect.height),
              visible: rect.bottom > bounds.top && rect.top < bounds.bottom && rect.right > bounds.left && rect.left < bounds.right,
              summary: String(node.textContent || '').replace(/\s+/g, ' ').trim().slice(0, 180) }
          }).filter((node) => node.visible)
        setFlowWorkbench({ mode: 'export', format: 'json', includeText: false, width: Math.round(bounds.width), height: Math.round(bounds.height), cards,
          counts: { loaded: Number(flow.getAttribute('data-flow-visible')) || 0, total: Number(flow.getAttribute('data-flow-total')) || 0 }, view: flow.getAttribute('data-flow-view') || 'session' })
      }
      const flowExportText = (workbench) => {
        const cards = workbench.cards.map(({ summary, visible, ...card }) => ({ ...card, ...(workbench.includeText ? { summary } : {}) }))
        if (workbench.format === 'svg') {
          const escape = (value) => String(value).replace(/[&<>\"]/g, (char) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[char]))
          return '<svg xmlns="http://www.w3.org/2000/svg" width="' + workbench.width + '" height="' + workbench.height + '" viewBox="0 0 ' + workbench.width + ' ' + workbench.height + '"><rect width="100%" height="100%" fill="#f6f7f9"/><title>Flowglass 当前可见节点快照</title>' + cards.map((card) => '<g><rect x="' + card.x + '" y="' + card.y + '" width="' + card.width + '" height="' + Math.max(card.height, 32) + '" rx="8" fill="white" stroke="#758195"/><text x="' + (card.x + 8) + '" y="' + (card.y + 20) + '" font-family="sans-serif" font-size="12" fill="#263244">' + escape(card.kind + ' · ' + card.status) + '</text>' + (card.summary ? '<text x="' + (card.x + 8) + '" y="' + (card.y + 38) + '" font-family="sans-serif" font-size="11" fill="#465366">' + escape(card.summary.slice(0, Math.max(4, Math.floor(card.width / 12)))) + '</text>' : '') + '</g>').join('') + '</svg>'
        }
        return JSON.stringify({ schema: 'flowglass-diagnostic/1', version: '0.6.1', view: workbench.view, counts: workbench.counts, scope: '当前视口中的可见节点', includesSummaries: workbench.includeText, nodes: cards }, null, 2)
      }
```

</details>

#### 缺口

- 无中断恢复、权限或导出脱敏验收
  **影响**：跨会话归属和资料分享仍需核查
  **进一步探讨**：仅在自有样本检查未知回执、摘要范围及退出

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得在保持原宿主路径时观察？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

频繁查工具失败及分支结果的 DSH 用户可用一组测试会话观察。相比手工开多个会话复制结论，流镜按时点呈现事件并可把来源内容追加目标草稿。错关联、发送回执长期未知、导出超预期或撤退时未核已启动任务时，先停止操作，回宿主会话确认。

#### 证据与依据

**依据 1 · 源码核查**：[flowglass/lib/client.js:6810-6828](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/flowglass/lib/client.js#L6810-L6828)

客户端注册原生右栏

<details>
<summary>查看原文（19行）</summary>

```text
        const applyNative = () => {
          {
            if (!disposeType) {
              try { disposeType = tabs.register(definition) } catch (e) { retract(); return }
              disposeBody = nativeSlots && typeof nativeSlots.inject === 'function'
                ? nativeCtx.effect(() => nativeSlots.inject('sidebar.right.pane.tab', () => nativeSlots.register(
                  { name: 'sidebar.right.pane.tab', key: nativeId },
                  (tabProps) => React.createElement(nativeToolbox ? ToolboxNativeTabBody : FlowglassNativeTabBody, tabProps),
                )))
                : null
              // 自有入口 → openTab：自动展开右侧栏；同 pane 重复打开聚焦既有 Tab（Harness 单例语义）
              nativeOpenTab = () => {
                if (controller && typeof controller.openTab === 'function') controller.openTab(nativeKind)
              }
              integration.setNative(true)
            }
          }
        }
        applyNative()
```

</details>

**依据 2 · 源码核查**：[plugins/flow/tool.js:591-608](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/flow/tool.js#L591-L608)

会话事件折叠及按时点前缀过滤

<details>
<summary>查看原文（18行）</summary>

```text
    const projectFlowItems = (sid, log, live, replaySeq) => {
      const events = log.events || []
      const prefix = () => replaySeq == null ? events : events.filter((event) => Number(event.seq) <= replaySeq)
      if (live || log.unavailable || events.some((event) => event.type === 'assistant/live-chunk')) return parseItems(prefix(), live)
      // Some adapters mutate a returned events array without changing its count.
      // Exact source comparison prevents a same-count edit from reusing old nodes.
      let sourceJson
      try { sourceJson = JSON.stringify(events) } catch (e) { return parseItems(prefix(), live) }
      if (sourceJson.length > 2000000) return parseItems(prefix(), live)
      const count = log.count == null ? events.length : log.count
      const tailSeq = events.length ? events[events.length - 1].seq : null
      const cached = durableProjectionCache.get(sid)
      let items
      if (log.changed !== true && cached && cached.events === events && cached.length === events.length && cached.count === count && cached.tailSeq === tailSeq && cached.replaySeq === replaySeq && cached.sourceJson === sourceJson) items = cached.items
      else {
        items = parseItems(prefix())
        durableProjectionCache.delete(sid)
        durableProjectionCache.set(sid, { events, length: events.length, count, tailSeq, replaySeq, sourceJson, items })
```

</details>

**依据 3 · 源码核查**：[plugins/toolbox/client.js:3602-3615](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/toolbox/client.js#L3602-L3615)

读取并追加到目标会话草稿

<details>
<summary>查看原文（14行）</summary>

```text
      const putFlowContextIntoDraft = async (sessionId, text, append) => {
        await withSessionProvideInfo(sessionId, (info) => {
          const actions = info && info.props && info.props.inputActions
          const input = info && info.hooks && info.hooks.input
          if (!actions || typeof actions.setDraft !== 'function') throw new Error('目标会话的输入区不可用')
          let next = text
          if (append && input && typeof input.getSnapshot === 'function') {
            const snap = input.getSnapshot()
            const previous = snap && typeof snap.draft === 'string' ? snap.draft : ''
            if (previous.trim()) next = previous.replace(/\s+$/, '') + '\n\n' + text
          }
          actions.setDraft(next)
        })
      }
```

</details>

**依据 4 · 源码核查**：[plugins/toolbox/client.js:3912-3942](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/toolbox/client.js#L3912-L3942)

用持久事件核对未知回执且不重发

<details>
<summary>查看原文（31行）</summary>

```text
      const reconcileFlowLaunch = async () => {
        if (!flowLaunchBatch || flowLaunchBusyRef.current) return
        flowLaunchBusyRef.current = true; setFlowUiBusy(true)
        try {
        for (const item of flowLaunchBatch.items) {
          if (item.status !== 'unknown' || item.stage !== 'send' || !item.sid || item.beforeSeq == null) continue
          try {
            await withZoomBinding(item.sid, (binding) => {
              const snapshot = binding.eventSource && binding.eventSource.getSnapshot()
              const events = flowDurableEvents(snapshot)
              const found = events && events.some((entry) =>
                entry.seq > item.beforeSeq && entry.type === 'user/message' && entry.data && Array.isArray(entry.data.content)
                  && entry.data.content.filter((part) => part.type === 'text').map((part) => part.text).join('') === flowLaunchBatch.prompt)
              if (found) { item.status = 'success'; item.error = '' }
            })
          } catch (e) {}
        }
        saveFlowLaunchBatch(flowLaunchBatch)
        await registerFlowLaunch(flowLaunchBatch)
        setFlowUiNotice('已核对可用事件；未找到可靠回执的分支保留未知状态，不会重复发送。')
        } finally { flowLaunchBusyRef.current = false; setFlowUiBusy(false) }
      }
      React.useEffect(() => {
        try {
          const batch = JSON.parse(localStorage.getItem(RT.storageKey('flow.launch.' + encodeURIComponent(currentCwd || ''))) || 'null')
          if (batch && Array.isArray(batch.items)) {
            batch.items = batch.items.slice(0, 4).map((item) => ({ ...item, status: item.status === 'pending' ? 'unknown' : item.status }))
            setFlowLaunchBatch(batch)
          } else setFlowLaunchBatch(null)
        } catch (e) { setFlowLaunchBatch(null) }
      }, [currentCwd])
```

</details>

**依据 5 · 源码核查**：[plugins/toolbox/client.js:5200-5222](https://github.com/Iwctwbh/dsh-flowglass/blob/71492a4556e355504993ad9d2ed6133c92f9ad2e/plugins/toolbox/client.js#L5200-L5222)

可见节点导出及默认不附摘要

<details>
<summary>查看原文（23行）</summary>

```text
        if (!flow) return
        const bounds = flow.getBoundingClientRect()
        const cards = [...flow.querySelectorAll('[data-flow-main-card],.fl-iocard,[data-map-node],.fl-overview-card')]
          .filter((node) => node.getClientRects().length && !node.closest('.fl-rail'))
          .map((node) => {
            const rect = node.getBoundingClientRect()
            return { kind: node.getAttribute('data-flow-role') || (node.hasAttribute('data-map-node') ? '关系节点' : '工具'),
              status: node.getAttribute('data-flow-status') || node.getAttribute('data-flow-state') || (node.closest('[data-flow-status]') && node.closest('[data-flow-status]').getAttribute('data-flow-status')) || (node.closest('.fl-tool-row') && node.closest('.fl-tool-row').querySelector('[data-flow-status]') && node.closest('.fl-tool-row').querySelector('[data-flow-status]').getAttribute('data-flow-status')) || 'unknown',
              x: Math.round(rect.left - bounds.left), y: Math.round(rect.top - bounds.top), width: Math.round(rect.width), height: Math.round(rect.height),
              visible: rect.bottom > bounds.top && rect.top < bounds.bottom && rect.right > bounds.left && rect.left < bounds.right,
              summary: String(node.textContent || '').replace(/\s+/g, ' ').trim().slice(0, 180) }
          }).filter((node) => node.visible)
        setFlowWorkbench({ mode: 'export', format: 'json', includeText: false, width: Math.round(bounds.width), height: Math.round(bounds.height), cards,
          counts: { loaded: Number(flow.getAttribute('data-flow-visible')) || 0, total: Number(flow.getAttribute('data-flow-total')) || 0 }, view: flow.getAttribute('data-flow-view') || 'session' })
      }
      const flowExportText = (workbench) => {
        const cards = workbench.cards.map(({ summary, visible, ...card }) => ({ ...card, ...(workbench.includeText ? { summary } : {}) }))
        if (workbench.format === 'svg') {
          const escape = (value) => String(value).replace(/[&<>\"]/g, (char) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[char]))
          return '<svg xmlns="http://www.w3.org/2000/svg" width="' + workbench.width + '" height="' + workbench.height + '" viewBox="0 0 ' + workbench.width + ' ' + workbench.height + '"><rect width="100%" height="100%" fill="#f6f7f9"/><title>Flowglass 当前可见节点快照</title>' + cards.map((card) => '<g><rect x="' + card.x + '" y="' + card.y + '" width="' + card.width + '" height="' + Math.max(card.height, 32) + '" rx="8" fill="white" stroke="#758195"/><text x="' + (card.x + 8) + '" y="' + (card.y + 20) + '" font-family="sans-serif" font-size="12" fill="#263244">' + escape(card.kind + ' · ' + card.status) + '</text>' + (card.summary ? '<text x="' + (card.x + 8) + '" y="' + (card.y + 38) + '" font-family="sans-serif" font-size="11" fill="#465366">' + escape(card.summary.slice(0, Math.max(4, Math.floor(card.width / 12)))) + '</text>' : '') + '</g>').join('') + '</svg>'
        }
        return JSON.stringify({ schema: 'flowglass-diagnostic/1', version: '0.6.1', view: workbench.view, counts: workbench.counts, scope: '当前视口中的可见节点', includesSummaries: workbench.includeText, nodes: cards }, null, 2)
      }
```

</details>

#### 缺口

- 没有验证性能、真实回执和退出
  **影响**：无法判断多任务收益及长期维护
  **进一步探讨**：记录定位时间、来源核对和残留

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
