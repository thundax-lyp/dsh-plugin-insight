# Cleverer DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[40bd216](https://github.com/Classicoke/cleverer-dsh/tree/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Classicoke/cleverer-dsh)
<!-- END META -->

> **功能**：用 DSH 宿主事件收集重复失败，合并提醒并提供独立记忆工具。

> **亮点**：[Q01](#research-q01) 把重复失败变成可见提醒及受控重试

> **主要限制**：[Q02](#research-q02) 合法重试可能被拦，记忆资料独立保留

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
  - [Q01 · 工具不断失败时，套件怎样改变当前执行？](#detail-section-11)
  - [Q02 · 短期提醒和跨会话记忆保存在哪里？](#detail-section-12)
  - [Q03 · 哪里值得一试并怎样退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 工具持续报错时缩短重复排查

靠 Agent 自行反思或人工打断

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件监听 | 控制重复失败 | 只覆盖固定代码和合规任务，收益未实测 |
| 模型工具 | 持久记忆 | 只覆盖固定代码和合规任务，收益未实测 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host 与事件 | 是 | 运行重试和提醒 | 原人工排查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用可恢复的公开开发错误比较重复次数和最终完成 | 与旧路径结果一致 |
| 退出 | 比较合法短时失败与重复失败的恢复表现 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 一份普通开发样例与隔离会话 | 环境核对和对照 | 实际投入未测 |
| 退出 | 停止控制，核本地记忆 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 把重复失败变成可见提醒及受控重试 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 合法重试可能被拦，记忆资料独立保留

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把重复失败变成可见提醒及受控重试

失败聚合、重试门与每步提醒

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 合法重试可能被拦，记忆资料独立保留

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 比较合法短时失败与重复失败的恢复表现

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 package.json、plugins/anti-stuck.mjs、plugins/discipline-hub.mjs、plugins/dsh-memory.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Classicoke/cleverer-dsh](https://github.com/Classicoke/cleverer-dsh)
- **版本号**：1.2.0（[固定提交 40bd216](https://github.com/Classicoke/cleverer-dsh/tree/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2)）
- **版本日期**：2026-08-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 如果常见失效能更快回到正确方案，会减少空转

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 10 | 837 | — | — | 8815 |
| .mjs | source | 14 | 2807 | 2046 | 575 | — |
| .mjs | test | 14 | 4130 | 3259 | 633 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Classicoke/cleverer-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Classicoke/cleverer-dsh/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Classicoke/cleverer-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 工具不断失败时，套件怎样改变当前执行？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

套件把失败登记在宿主中，由工具重试控制拦住一部分重复请求，并在后续步骤集中呈现提醒。对经常遇到相同工具失败的开发用户，模型或操作者可以更早检查前提，失败转向能否提高完成率仍需实测。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/discipline-hub.mjs:68-85](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/discipline-hub.mjs#L68-L85)

合并记录工具失败

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.on('tools/result', (exec, result) => {
    if (!exec?.agent) return
    const txt = extractText(result)
    const turn = currentTurn(exec.agent)
    const rec = {
      at: Date.now(),
      turn,
      tool: exec.name,
      fp: fingerprint(exec),
      errorClass: isFailure(result) ? classifyError(txt, cfg.errorClasses) : 'success',
      isFailure: isFailure(result),
      text: txt.slice(0, 200),
    }
    ctx.__errLog.push(rec)
    // 容量保护
    if (ctx.__errLog.length > cfg.errLogLimit) {
      ctx.__errLog.splice(0, ctx.__errLog.length - cfg.errLogLimit)
    }
```

</details>

**依据 2 · 源码核查**：[plugins/anti-stuck.mjs:187-198](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/anti-stuck.mjs#L187-L198)

工具重试的拒绝分支

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.on('tools/pre-execute', async (exec, next) => {
    if (!exec || !exec.agent) return next()
    const agentId = exec.agent.id
    const fp = fingerprint(exec)
    const rec = stateFor(agentId).get(fp)
    if (rec && rec.count >= cfg.maxSameFingerprintFails) {
      const reason = `${DENY_PREFIX} 你已连续 ${rec.count} 次以相同参数调用 ${exec.name} 失败（相同指纹）。禁止第 ${rec.count + 1} 次相同重试。现在必须换路：1) 先读取相关源码/配置/文档定位失败根因；2) 换一种方法或参数；3) 若定位不了，向用户如实报告卡点。`
      ctx.logger?.warn?.(`anti-stuck: denied duplicate ${exec.name} (fail x${rec.count})`)
      return { kind: 'deny', reason }
    }
    return next()
  })
```

</details>

**依据 3 · 源码核查**：[plugins/discipline-hub.mjs:121-140](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/discipline-hub.mjs#L121-L140)

每步合并提醒

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.on('agent/pre-step', async (payload, next) => {
    const decision = await next()
    if (!decision || decision.kind !== 'enter') return decision
    const agent = payload?.agent
    if (!agent) return decision

    const q = reminderQueues.get(agent.id)
    if (!q || q.length === 0) return decision

    // 按优先级排序，取前 maxRemindersPerStep 条
    q.sort((a, b) => a.priority - b.priority || a.ts - b.ts)
    const take = q.splice(0, cfg.maxRemindersPerStep)
    const msgs = take.map(p => ({
      id: p.id,
      role: 'user',
      content: [{ type: 'text', text: p.text }],
      source: PLUGIN_SOURCE,
    }))
    return { kind: 'enter', messages: [...decision.messages, ...msgs] }
  })
```

</details>

#### 缺口

- 合法重试误判率和任务完成率
  **影响**：限制自动部署范围
  **进一步探讨**：用可恢复的公开开发错误比较重复次数和最终完成

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 短期提醒和跨会话记忆保存在哪里？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

失败与提醒保存在宿主状态，合并后在 Agent 步骤消费。记忆工具另外写文件，并有删除和读取操作。两者的生命周期不同；退出插件要另行核持久笔记，提示在宿主出现也不能担保模型完成反思。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/discipline-hub.mjs:68-85](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/discipline-hub.mjs#L68-L85)

合并记录工具失败

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.on('tools/result', (exec, result) => {
    if (!exec?.agent) return
    const txt = extractText(result)
    const turn = currentTurn(exec.agent)
    const rec = {
      at: Date.now(),
      turn,
      tool: exec.name,
      fp: fingerprint(exec),
      errorClass: isFailure(result) ? classifyError(txt, cfg.errorClasses) : 'success',
      isFailure: isFailure(result),
      text: txt.slice(0, 200),
    }
    ctx.__errLog.push(rec)
    // 容量保护
    if (ctx.__errLog.length > cfg.errLogLimit) {
      ctx.__errLog.splice(0, ctx.__errLog.length - cfg.errLogLimit)
    }
```

</details>

**依据 2 · 源码核查**：[plugins/discipline-hub.mjs:121-140](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/discipline-hub.mjs#L121-L140)

每步合并提醒

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.on('agent/pre-step', async (payload, next) => {
    const decision = await next()
    if (!decision || decision.kind !== 'enter') return decision
    const agent = payload?.agent
    if (!agent) return decision

    const q = reminderQueues.get(agent.id)
    if (!q || q.length === 0) return decision

    // 按优先级排序，取前 maxRemindersPerStep 条
    q.sort((a, b) => a.priority - b.priority || a.ts - b.ts)
    const take = q.splice(0, cfg.maxRemindersPerStep)
    const msgs = take.map(p => ({
      id: p.id,
      role: 'user',
      content: [{ type: 'text', text: p.text }],
      source: PLUGIN_SOURCE,
    }))
    return { kind: 'enter', messages: [...decision.messages, ...msgs] }
  })
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-memory.mjs:72-91](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/dsh-memory.mjs#L72-L91)

记忆持久写入独立文件

<details>
<summary>查看原文（20行）</summary>

```text
async function loadStore(dir, file) {
  const p = path.join(dir, file)
  try {
    const raw = await readFile(p, 'utf8')
    return { raw, entries: parseEntries(raw) }
  } catch (e) {
    if (e.code === 'ENOENT') return { raw: '', entries: [] }
    return null // 存在但读不出
  }
}

/** 原子写入：临时文件 + rename；保持人类可读格式 */
async function saveStore(dir, file, entries, title) {
  await mkdir(dir, { recursive: true })
  const p = path.join(dir, file)
  const tmp = path.join(dir, `.${file}.${randomUUID()}.tmp`)
  const text = HEADER(title) + renderEntries(entries) + (entries.length ? '\n' : '')
  await writeFile(tmp, text, 'utf8')
  await rename(tmp, p)
}
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-memory.mjs:281-302](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/dsh-memory.mjs#L281-L302)

注册独立记忆工具

<details>
<summary>查看原文（22行）</summary>

```text
export function apply(ctx, config = {}) {
  const cfg = { ...DEFAULT_CONFIG, ...config }
  if (!cfg.memoryEnabled && !cfg.userEnabled) {
    throw new TypeError('dsh-memory: memoryEnabled and userEnabled cannot both be false')
  }
  const dir = resolveDir(cfg)
  const store = makeStore(cfg, dir)
  ctx.logger?.info?.('dsh-memory: plugin loaded (cross-session memory)')

  // ── 1. 注册 memory 工具（原始 JSON Schema，零依赖）────────────────────
  const toolName = 'memory'
  ctx.effect(() => ctx.tools.register({
    name: toolName,
    description: '管理跨会话持久记忆。目标 memory=Agent 自己的笔记（环境事实/项目约定/工具怪癖/教训），user=对用户的了解（偏好/风格/习惯）。add 前先 list 查重，重复或相似条目必须用 replace 合并而非新增。',
    parameters: {
      type: 'object',
      properties: {
        action: {
          type: 'string',
          enum: ['add', 'replace', 'remove', 'list'],
          description: 'add=新增条目; replace=按索引替换; remove=按索引删除; list=列出全部条目',
        },
```

</details>

#### 缺口

- 长会话负载及残留字段
  **影响**：影响日志与笔记的管理
  **进一步探讨**：在临时项目用公开记录核退出后文件与宿主提示

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪里值得一试并怎样退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议反复遇到工具重试失败的维护者先观察。相较手工中止重跑，它在宿主步骤合并提醒并拦截一部分重复请求。若合法恢复被压制或提醒增加干扰，停用相关组件、核对记忆文件并恢复手工排查。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/anti-stuck.mjs:187-198](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/anti-stuck.mjs#L187-L198)

工具重试的拒绝分支

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.on('tools/pre-execute', async (exec, next) => {
    if (!exec || !exec.agent) return next()
    const agentId = exec.agent.id
    const fp = fingerprint(exec)
    const rec = stateFor(agentId).get(fp)
    if (rec && rec.count >= cfg.maxSameFingerprintFails) {
      const reason = `${DENY_PREFIX} 你已连续 ${rec.count} 次以相同参数调用 ${exec.name} 失败（相同指纹）。禁止第 ${rec.count + 1} 次相同重试。现在必须换路：1) 先读取相关源码/配置/文档定位失败根因；2) 换一种方法或参数；3) 若定位不了，向用户如实报告卡点。`
      ctx.logger?.warn?.(`anti-stuck: denied duplicate ${exec.name} (fail x${rec.count})`)
      return { kind: 'deny', reason }
    }
    return next()
  })
```

</details>

**依据 2 · 源码核查**：[plugins/discipline-hub.mjs:121-140](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/discipline-hub.mjs#L121-L140)

每步合并提醒

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.on('agent/pre-step', async (payload, next) => {
    const decision = await next()
    if (!decision || decision.kind !== 'enter') return decision
    const agent = payload?.agent
    if (!agent) return decision

    const q = reminderQueues.get(agent.id)
    if (!q || q.length === 0) return decision

    // 按优先级排序，取前 maxRemindersPerStep 条
    q.sort((a, b) => a.priority - b.priority || a.ts - b.ts)
    const take = q.splice(0, cfg.maxRemindersPerStep)
    const msgs = take.map(p => ({
      id: p.id,
      role: 'user',
      content: [{ type: 'text', text: p.text }],
      source: PLUGIN_SOURCE,
    }))
    return { kind: 'enter', messages: [...decision.messages, ...msgs] }
  })
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-memory.mjs:72-91](https://github.com/Classicoke/cleverer-dsh/blob/40bd216ea9c7a95da887aa97fb661a0e8c7b1dd2/plugins/dsh-memory.mjs#L72-L91)

记忆持久写入独立文件

<details>
<summary>查看原文（20行）</summary>

```text
async function loadStore(dir, file) {
  const p = path.join(dir, file)
  try {
    const raw = await readFile(p, 'utf8')
    return { raw, entries: parseEntries(raw) }
  } catch (e) {
    if (e.code === 'ENOENT') return { raw: '', entries: [] }
    return null // 存在但读不出
  }
}

/** 原子写入：临时文件 + rename；保持人类可读格式 */
async function saveStore(dir, file, entries, title) {
  await mkdir(dir, { recursive: true })
  const p = path.join(dir, file)
  const tmp = path.join(dir, `.${file}.${randomUUID()}.tmp`)
  const text = HEADER(title) + renderEntries(entries) + (entries.length ? '\n' : '')
  await writeFile(tmp, text, 'utf8')
  await rename(tmp, p)
}
```

</details>

#### 缺口

- 重试恢复、提醒噪声和内容残留
  **影响**：影响采用投入
  **进一步探讨**：比较合法短时失败与重复失败的恢复表现

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
