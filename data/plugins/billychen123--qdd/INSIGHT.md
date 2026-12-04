# QDD DSH 插件

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[f5d2c93](https://github.com/BillyChen123/qdd/tree/f5d2c93c6c5067c0c71a3ce135234d594e64edbe)

<!-- BEGIN META -->
[![GitHub ★ 7](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/BillyChen123/qdd) [![npm 30d 107](https://img.shields.io/static/v1?label=npm+30d&message=107&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/qdd) [![最新发布 2018-11-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2018-11-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/qdd)
<!-- END META -->

> **功能**：将 QDD 的项目状态与本地工件索引接入 DSH 宿主面板。

> **亮点**：[Q01](#research-q01) 面板从 Host sessions 依会话 ID 找工作区，聚合 CLI 状态、工作区工件索引与运行记录。这样项目负责人可在 DSH 内查看进展，同时沿文件回溯。

> **主要限制**：[Q02](#research-q02) 面板以会话记录和本地文件为输入。QDD 状态、工件索引与作业活动提供不同层次的线索，面板错误和空值需要回到原始工件复核。预设还尝试向 DSH 主目录写入资源，目录不可写时有降级路径。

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
  - [Q01 · QDD 的 DSH 面板如何对应会话工作区？](#detail-section-11)
  - [Q02 · 面板显示的状态证明了什么？](#detail-section-12)
  - [Q03 · 如何评价这层面板能否节省人工核查？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：项目负责人需要在会话内快速核对阶段、活动及工件。

直接检查项目状态和受管文件可提供对照。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工作区面板 | 浏览项目线索 | 依赖宿主会话及本地记录 |
| 预设挂载 | 投放 DSH 资源 | 需目录相容与写入条件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与 sessions | 是 | 关联会话与面板 | 未知会话返回错误 |
| QDD CLI 与受管项目 | 是 | 聚合状态与索引 | 命令失败或元数据缺失 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 制作通用示例 | 维护者预置项目状态与工件 | 留下人工清单 |
| 核查状态 | 观察者比较本地文件与面板 | 确认异常态是否可识别 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 运行 | DSH 与本地节点环境 | 安装协调及版本维护 | 未实测现金与运行量 |
| 维护 | 本地文件和运行记录 | 纠正索引与状态 | 更新开销待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可查性 | 会话关联和工件聚合在源码可见 | 能否节省核查时间 |
| 完整性 | 可返回状态错误 | 缺失字段的可理解度 |

> **思考**：[Q02](#research-q02) 面板以会话记录和本地文件为输入。QDD 状态、工件索引与作业活动提供不同层次的线索，面板错误和空值需要回到原始工件复核。预设还尝试向 DSH 主目录写入资源，目录不可写时有降级路径。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 面板从 Host sessions 依会话 ID 找工作区，聚合 CLI 状态、工作区工件索引与运行记录。这样项目负责人可在 DSH 内查看进展，同时沿文件回溯。

面板聚合或可减少找文件的时间，其可信度依赖持续维护记录。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 面板以会话记录和本地文件为输入。QDD 状态、工件索引与作业活动提供不同层次的线索，面板错误和空值需要回到原始工件复核。预设还尝试向 DSH 主目录写入资源，目录不可写时有降级路径。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先观察无领域内容的合成项目状态及工件索引。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码。使用效果与兼容性尚需独立验证。

- 已检查：作者 README、包清单、源码路径 src/runtime/dsh-assets/qdd-panel/lib/index.js、src/runtime/dsh-assets/plugins/qdd-preset.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只评估固定源码中的宿主接入与通用工作流，未启动目标组件。
- 下一步：用无领域内容的合成项目对照状态、空索引和过期记录

**分析版本**

- **仓库**：[BillyChen123/qdd](https://github.com/BillyChen123/qdd)
- **版本号**：0.1.0-rc.1（[固定提交 f5d2c93](https://github.com/BillyChen123/qdd/tree/f5d2c93c6c5067c0c71a3ce135234d594e64edbe)）
- **版本日期**：2026-08-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 面板聚合或可减少找文件的时间，其可信度依赖持续维护记录。

用无领域内容的合成项目对照状态、空索引和过期记录

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 306 | 27466 | — | — | 168976 |
| .js | source | 3 | 1065 | 957 | 44 | — |
| .mjs | source | 13 | 1817 | 1580 | 119 | — |
| .ts | source | 84 | 14791 | 12870 | 401 | — |
| .ts | test | 9 | 2948 | 2678 | 5 | — |
| .md | example | 22 | 198 | — | — | 1255 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/BillyChen123/qdd/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/BillyChen123/qdd/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/BillyChen123/qdd/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认QDD DSH 插件的宿主行为、数据边界及成熟度。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · QDD 的 DSH 面板如何对应会话工作区？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面板从 Host sessions 依会话 ID 找工作区，聚合 CLI 状态、工作区工件索引与运行记录。这样项目负责人可在 DSH 内查看进展，同时沿文件回溯。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime/dsh-assets/qdd-panel/lib/index.js:86-128](https://github.com/BillyChen123/qdd/blob/f5d2c93c6c5067c0c71a3ce135234d594e64edbe/src/runtime/dsh-assets/qdd-panel/lib/index.js#L86-L128)

解析 sessions、运行状态命令和读取索引。

<details>
<summary>查看原文（43行）</summary>

```text
  const runQdd = async (dir, args, timeoutMs = 30000, sessionId = undefined) => {
    const shell = ctx.get('shell')
    if (shell === undefined) throw new Error('shell service unavailable')
    const session = sessionId === undefined ? undefined : ctx.get('sessions')?.get?.(sessionId)
    const policyService = ctx.get('sandboxPolicy') ?? ctx.sandboxPolicy
    const sandboxPolicy = policyService?.resolve(session === undefined ? {} : { session })
    const result = await shell.run(shell.resolve({ command: `${quoteShell(qddBin)} ${args}`, workdir: dir, timeoutMs, sandboxPolicy }))
    return { exitCode: result.exitCode, stdout: result.stdout.text, stderr: result.stderr.text }
  }

  const cwdFor = (sessionId) => {
    const session = ctx.get('sessions')?.get?.(sessionId)
    return session?.header?.cwd
  }

  const isRunning = (sessionId) => {
    const jobs = ctx.get('jobs')
    if (jobs === undefined) return false
    try {
      return jobs.list().some((job) => job.kind === 'qdd' && job.ownerSession === sessionId && job.status === 'running')
    } catch {
      return false
    }
  }

  const collectState = async (dir, sessionId) => {
    const out = await runQdd(dir, 'status --json', 30000, sessionId)
    let data = null
    if (out.exitCode === 0) {
      try {
        data = JSON.parse(out.stdout)
      } catch {}
    }
    return {
      qddProject: data !== null,
      data,
      evolution: readYamlFile(join(dir, 'evolution.yaml')),
      artifactsIndex: readYamlFile(join(dir, 'artifacts', 'index.yaml')),
      finalizeResearch: readJsonFile(join(dir, '.qdd', 'dsh', 'finalize-research.json')),
      auto: readJsonFile(join(dir, '.qdd', 'dsh', 'auto.json')),
      running: isRunning(sessionId),
      error: data === null ? (out.stderr || out.stdout || 'qdd status failed') : undefined,
    }
```

</details>

**依据 2 · 源码核查**：[src/runtime/dsh-assets/qdd-panel/lib/index.js:131-151](https://github.com/BillyChen123/qdd/blob/f5d2c93c6c5067c0c71a3ce135234d594e64edbe/src/runtime/dsh-assets/qdd-panel/lib/index.js#L131-L151)

注册状态路由并处理未知会话。

<details>
<summary>查看原文（21行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/qdd/api/status',
    handler: async (req, res) => {
      try {
        const url = new URL(req.url ?? '/', 'http://x')
        const sessionId = url.searchParams.get('session') ?? ''
        const dir = cwdFor(sessionId)
        if (dir === undefined) return sendJson(res, 404, { ok: false, error: 'unknown session' })
        const cached = cache.get(dir)
        if (cached !== undefined && Date.now() - cached.at < cacheMs) {
          return sendJson(res, 200, { ok: true, ...cached.value })
        }
        const value = await collectState(dir, sessionId)
        cache.set(dir, { at: Date.now(), value })
        sendJson(res, 200, { ok: true, ...value })
      } catch (error) {
        sendJson(res, 500, { ok: false, error: error?.message ?? String(error) })
      }
    },
  }), 'qdd-panel: status route')
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 面板显示的状态证明了什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

面板以会话记录和本地文件为输入。QDD 状态、工件索引与作业活动提供不同层次的线索，面板错误和空值需要回到原始工件复核。预设还尝试向 DSH 主目录写入资源，目录不可写时有降级路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime/dsh-assets/qdd-panel/lib/index.js:111-151](https://github.com/BillyChen123/qdd/blob/f5d2c93c6c5067c0c71a3ce135234d594e64edbe/src/runtime/dsh-assets/qdd-panel/lib/index.js#L111-L151)

聚合状态、文件与错误返回。

<details>
<summary>查看原文（41行）</summary>

```text
  const collectState = async (dir, sessionId) => {
    const out = await runQdd(dir, 'status --json', 30000, sessionId)
    let data = null
    if (out.exitCode === 0) {
      try {
        data = JSON.parse(out.stdout)
      } catch {}
    }
    return {
      qddProject: data !== null,
      data,
      evolution: readYamlFile(join(dir, 'evolution.yaml')),
      artifactsIndex: readYamlFile(join(dir, 'artifacts', 'index.yaml')),
      finalizeResearch: readJsonFile(join(dir, '.qdd', 'dsh', 'finalize-research.json')),
      auto: readJsonFile(join(dir, '.qdd', 'dsh', 'auto.json')),
      running: isRunning(sessionId),
      error: data === null ? (out.stderr || out.stdout || 'qdd status failed') : undefined,
    }
  }

  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/qdd/api/status',
    handler: async (req, res) => {
      try {
        const url = new URL(req.url ?? '/', 'http://x')
        const sessionId = url.searchParams.get('session') ?? ''
        const dir = cwdFor(sessionId)
        if (dir === undefined) return sendJson(res, 404, { ok: false, error: 'unknown session' })
        const cached = cache.get(dir)
        if (cached !== undefined && Date.now() - cached.at < cacheMs) {
          return sendJson(res, 200, { ok: true, ...cached.value })
        }
        const value = await collectState(dir, sessionId)
        cache.set(dir, { at: Date.now(), value })
        sendJson(res, 200, { ok: true, ...value })
      } catch (error) {
        sendJson(res, 500, { ok: false, error: error?.message ?? String(error) })
      }
    },
  }), 'qdd-panel: status route')
```

</details>

**依据 2 · 源码核查**：[src/runtime/dsh-assets/plugins/qdd-preset.mjs:18-47](https://github.com/BillyChen123/qdd/blob/f5d2c93c6c5067c0c71a3ce135234d594e64edbe/src/runtime/dsh-assets/plugins/qdd-preset.mjs#L18-L47)

解析宿主目录、比较既有内容及捕获写入异常。

<details>
<summary>查看原文（30行）</summary>

```text
  return path.resolve(process.env.DSH_HOME?.trim() || path.join(os.homedir(), '.dsh'))
}

async function syncFile(source, target) {
  const content = await readFile(source, 'utf8')
  let previous = ''
  try { previous = await readFile(target, 'utf8') } catch {}
  if (previous === content) return false
  await mkdir(path.dirname(target), { recursive: true })
  await writeFile(target, content, 'utf8')
  return true
}

async function syncPreset() {
  const targetDir = path.join(dshHome(), '.agent-presets', 'qdd')
  const changed = []
  for (const file of ['agent.cordis.yml', 'preset.yml']) {
    if (await syncFile(path.join(packageAssets, file), path.join(targetDir, file))) changed.push(file)
  }
  if (await syncFile(path.join(packageAssets, 'SKILL.md'), path.join(dshHome(), 'skills', 'qdd', 'SKILL.md'))) changed.push('skills/qdd/SKILL.md')
  return changed
}

function apply(ctx) {
  ctx.effect(() => {
    void syncPreset().catch((error) => {
      // A read-only or unavailable DSH home must not brick the whole bundle.
      // The preset service will surface the missing/broken preset explicitly.
      ctx.logger?.warn?.(`qdd-preset: could not synchronize Agent Preset: ${error?.message ?? String(error)}`)
    })
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何评价这层面板能否节省人工核查？

**研究主题**：新假设与验证、效果与总成本、采用判断

#### 完整回答

以空白和有少量通用项目记录的工作区，比较从面板和直接读取项目文件定位状态或缺失工件的时间。部署需匹配 CLI 和 Host 配置，仍要维护工件准确性。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime/dsh-assets/qdd-panel/lib/index.js:111-151](https://github.com/BillyChen123/qdd/blob/f5d2c93c6c5067c0c71a3ce135234d594e64edbe/src/runtime/dsh-assets/qdd-panel/lib/index.js#L111-L151)

可定位可观察状态和未知会话的分支。

<details>
<summary>查看原文（41行）</summary>

```text
  const collectState = async (dir, sessionId) => {
    const out = await runQdd(dir, 'status --json', 30000, sessionId)
    let data = null
    if (out.exitCode === 0) {
      try {
        data = JSON.parse(out.stdout)
      } catch {}
    }
    return {
      qddProject: data !== null,
      data,
      evolution: readYamlFile(join(dir, 'evolution.yaml')),
      artifactsIndex: readYamlFile(join(dir, 'artifacts', 'index.yaml')),
      finalizeResearch: readJsonFile(join(dir, '.qdd', 'dsh', 'finalize-research.json')),
      auto: readJsonFile(join(dir, '.qdd', 'dsh', 'auto.json')),
      running: isRunning(sessionId),
      error: data === null ? (out.stderr || out.stdout || 'qdd status failed') : undefined,
    }
  }

  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/qdd/api/status',
    handler: async (req, res) => {
      try {
        const url = new URL(req.url ?? '/', 'http://x')
        const sessionId = url.searchParams.get('session') ?? ''
        const dir = cwdFor(sessionId)
        if (dir === undefined) return sendJson(res, 404, { ok: false, error: 'unknown session' })
        const cached = cache.get(dir)
        if (cached !== undefined && Date.now() - cached.at < cacheMs) {
          return sendJson(res, 200, { ok: true, ...cached.value })
        }
        const value = await collectState(dir, sessionId)
        cache.set(dir, { at: Date.now(), value })
        sendJson(res, 200, { ok: true, ...value })
      } catch (error) {
        sendJson(res, 500, { ok: false, error: error?.message ?? String(error) })
      }
    },
  }), 'qdd-panel: status route')
```

</details>

**依据 2 · 源码核查**：[src/runtime/dsh-assets/plugins/qdd-preset.mjs:18-47](https://github.com/BillyChen123/qdd/blob/f5d2c93c6c5067c0c71a3ce135234d594e64edbe/src/runtime/dsh-assets/plugins/qdd-preset.mjs#L18-L47)

预设需要特定宿主目录并处理写入。

<details>
<summary>查看原文（30行）</summary>

```text
  return path.resolve(process.env.DSH_HOME?.trim() || path.join(os.homedir(), '.dsh'))
}

async function syncFile(source, target) {
  const content = await readFile(source, 'utf8')
  let previous = ''
  try { previous = await readFile(target, 'utf8') } catch {}
  if (previous === content) return false
  await mkdir(path.dirname(target), { recursive: true })
  await writeFile(target, content, 'utf8')
  return true
}

async function syncPreset() {
  const targetDir = path.join(dshHome(), '.agent-presets', 'qdd')
  const changed = []
  for (const file of ['agent.cordis.yml', 'preset.yml']) {
    if (await syncFile(path.join(packageAssets, file), path.join(targetDir, file))) changed.push(file)
  }
  if (await syncFile(path.join(packageAssets, 'SKILL.md'), path.join(dshHome(), 'skills', 'qdd', 'SKILL.md'))) changed.push('skills/qdd/SKILL.md')
  return changed
}

function apply(ctx) {
  ctx.effect(() => {
    void syncPreset().catch((error) => {
      // A read-only or unavailable DSH home must not brick the whole bundle.
      // The preset service will surface the missing/broken preset explicitly.
      ctx.logger?.warn?.(`qdd-preset: could not synchronize Agent Preset: ${error?.message ?? String(error)}`)
    })
```

</details>

#### 缺口

- 尚无独立宿主运行记录
  **影响**：面板首次可用率、文件时效及运维开销未测
  **进一步探讨**：用无领域内容的合成项目对照状态、空索引和过期记录

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
