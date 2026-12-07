# DSH Tieba Dive

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[06e1657](https://github.com/Nekomeow114/dsh-tieba-dive/tree/06e1657eb5262d3d2337466debf0a7ca1c165fbf)

<!-- BEGIN META -->
[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nekomeow114/dsh-tieba-dive) [![npm 30d 4,653](https://img.shields.io/static/v1?label=npm+30d&message=4%2C653&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tieba-dive) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tieba-dive)
<!-- END META -->

> **功能**：将公开论坛材料整理为本地 Markdown 日报，可按日期查询并查看近期留档。

> **亮点**：[Q01](#research-q01) 把社区帖子线索交给 DSH 摘要工具并按日期归档。

> **主要限制**：[Q02](#research-q02) 同日日报会覆盖，默认回读可能只含尾部，需保留可验证的来源和副本。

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
  - [Q01 · 帖子提要到本地日报怎么形成？](#detail-section-11)
  - [Q02 · 同一天反复整理和读取时，怎么避免覆盖误解？](#detail-section-12)
  - [Q03 · 只读采用还需核查哪些宿主和数据边界？](#detail-section-13)
  - [Q04 · 怎样判断摘要是否比手工社区日报更可用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：公开社区材料需保存日报并人工复核出处的使用者。

由人阅读、摘录并以日期命名本地笔记。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 帖子解析 | 清洗出标题和主键 | 平台更新会影响 |
| 日报工具 | 按日期归档和回读 | 同日覆盖 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 可用的 DSH 工具 | 宿主必要 | 组织日报 | 人工摘要 |
| 授权公开材料 | 必要 | 使用离线样本 | 不读取受限材料 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 整理 | 编辑选取公开主题 | 保留出处 |
| 核对 | 人工阅读完整日报 | 及时备份同日旧版 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 本地配置与材料 | 检查读取范围 | 无需在线交互 |
| 持续 | 报告存储及模型资源 | 处理遗漏与覆盖 | 人工成本未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 本地留档 | 日期文件和列表 | 内容准确性 |

> **思考**：[Q02](#research-q02) 同日日报会覆盖，默认回读可能只含尾部，需保留可验证的来源和副本。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把社区帖子线索交给 DSH 摘要工具并按日期归档。

[Q02](#research-q02) 同日覆写和尾部显示意味着长报表需另保留完整本。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 同日日报会覆盖，默认回读可能只含尾部，需保留可验证的来源和副本。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅用已获准的离线公开材料比较摘要。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已证本地日报路径与解析形状，未实测平台读取或摘要。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、index.js、lib/reports.mjs、lib/tieba.js、mcp-server.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v1.36.1 的公开文本解析、本地日报和只读 MCP 入口。未连接平台、增用登录信息或验证任何发帖、签到、身份模拟及自动交互。
- 下一步：核对原材料、日报全文和只读工具范围。

**分析版本**

- **仓库**：[Nekomeow114/dsh-tieba-dive](https://github.com/Nekomeow114/dsh-tieba-dive)
- **版本号**：1.36.1（[固定提交 06e1657](https://github.com/Nekomeow114/dsh-tieba-dive/tree/06e1657eb5262d3d2337466debf0a7ca1c165fbf)）
- **版本日期**：2026-11-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证在每条摘要保留线程 ID 能否减少出处追查时间。

核对原材料、日报全文和只读工具范围。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1108 | — | — | 12540 |
| .js | source | 3 | 4423 | 4017 | 239 | — |
| .mjs | source | 25 | 2256 | 1761 | 394 | — |
| .mjs | test | 5 | 585 | 474 | 67 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/Nekomeow114/dsh-tieba-dive/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=7&color=737b86&logo=github)](https://github.com/Nekomeow114/dsh-tieba-dive/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Nekomeow114/dsh-tieba-dive/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：只做社区公开内容的离线阅读复盘时，如何检查可查出处的本地日报及文件覆盖？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 帖子提要到本地日报怎么形成？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护者的普通阅读任务是从公开材料挑出有代表性的讨论，并在本机留存 Markdown。列表解析按帖子 ID 去重并提取标题及计数字段，工具把模型写好的摘要送到日报目录。和手工打开论坛并复制到笔记相比，能以同一天的文件归集结果，但解析和摘要均可能遗漏，须用来源复核。应只使用平台允许查看、摘要的数据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tieba.js:179-195](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/lib/tieba.js#L179-L195)

纯解析将 HTML 提取为帖子列表并去重。

<details>
<summary>查看原文（17行）</summary>

```text
export function parseList(text) {
  const fid = /fid=(\d+)/.exec(text)?.[1] || ''
  const out = []
  const seen = new Set()
  const re = /<a[^>]+href="\/p\/(\d+)[^"]*"[^>]*>(.*?)<\/a>/gs
  let m
  while ((m = re.exec(text))) {
    const id = m[1]
    const title = decode(m[2]).replace(/\s+/g, ' ').trim()
    if (!title || seen.has(id)) continue
    seen.add(id)
    const tail = text.slice(m.index + m[0].length, m.index + m[0].length + 400)
    const num = /ti_num[^>]*>\s*(\d+)/.exec(tail)?.[1] || ''
    out.push({ id, title, reply: num })
  }
  const name = /<title>([^<]+)/.exec(text)?.[1]?.replace(/吧_百度贴吧.*/, '') || ''
  return { kw: name, fid, threads: out }
```

</details>

**依据 2 · 源码核查**：[index.js:239-265](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/index.js#L239-L265)

模型工具登记日报读写和列表。

<details>
<summary>查看原文（27行）</summary>

```text
  tool({
    name: 'tieba_report_write',
    description: '写今天的日报（会覆盖同一天的文件）。路径：$DSH_HOME/tieba-duty/reports/YYYY-MM-DD.md',
    parameters: {
      content: { type: 'string', description: '整份日报的 markdown' },
      date: { type: 'string', description: 'YYYY-MM-DD（默认今天）' },
    },
    execute: async (args) => json(writeReport(String(args.content || ''), { date: args.date })),
  })

  tool({
    name: 'tieba_report_read',
    description: '读日报。默认读今天的；latest:true 读最近一份；也可以指定 date。',
    parameters: {
      date: { type: 'string', description: 'YYYY-MM-DD' },
      latest: { type: 'boolean', description: '读最近一份' },
      lines: { type: 'number', description: '读最后多少行（默认 400）' },
    },
    execute: async (args) => json(readReport({ date: args.date, latest: args.latest === true, lines: Number(args.lines) || 400 })),
  })

  tool({
    name: 'tieba_reports',
    description: '列出已有的日报（日期 / 大小）。',
    parameters: {},
    execute: async () => json(listReports()),
  })
```

</details>

#### 缺口

- 未访问平台或跑离线夹具。
  **影响**：解析规则可能不匹配当前页面。
  **进一步探讨**：用已保存且授权使用的公开页面比较标题和 ID。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同一天反复整理和读取时，怎么避免覆盖误解？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

本地报告按日期直接写文件，每次同日写入覆盖上次，输入为空或太长会被拒绝。可读指定或最新日报，缺文件明确提示，回复默认返回尾部，长文件可能不能从一次回读看到全文。要比较日内变化应另留独立副本，人工查阅完整报告及其出处。

#### 证据与依据

**依据 1 · 源码核查**：[lib/reports.mjs:15-46](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/lib/reports.mjs#L15-L46)

日期文件、写入覆盖和尾部读取。

<details>
<summary>查看原文（32行）</summary>

```text
const safeDate = (d) => (/^\d{4}-\d{2}-\d{2}$/.test(String(d || '')) ? String(d) : today())

export function reportFile(date) {
  return path.join(reportsDir(), `${safeDate(date)}.md`)
}

export function writeReport(content, { date } = {}) {
  const body = String(content || '').trim()
  if (!body) throw new Error('日报内容空着')
  if (body.length > 60000) throw new Error('日报太长了（60000 字上限）')
  fs.mkdirSync(reportsDir(), { recursive: true })
  const file = reportFile(date)
  fs.writeFileSync(file, body.endsWith('\n') ? body : body + '\n')
  return { ok: true, file, date: safeDate(date), bytes: Buffer.byteLength(body) }
}

export function readReport({ date, latest = false, lines = 400 } = {}) {
  let file
  if (latest) {
    const all = listReports()
    file = all.length ? path.join(reportsDir(), all[0].file) : ''
  } else {
    file = reportFile(date)
  }
  if (!file || !fs.existsSync(file)) return { ok: false, error: '还没有日报', date: safeDate(date) }
  const raw = fs.readFileSync(file, 'utf8')
  return {
    ok: true,
    file,
    date: path.basename(file, '.md'),
    text: raw.split('\n').slice(-Math.max(20, lines)).join('\n').trim(),
  }
```

</details>

**依据 2 · 源码核查**：[lib/reports.mjs:49-60](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/lib/reports.mjs#L49-L60)

按文件名排序列出最近记录。

<details>
<summary>查看原文（12行）</summary>

```text
export function listReports({ limit = 30 } = {}) {
  try {
    return fs.readdirSync(reportsDir())
      .filter((f) => /^\d{4}-\d{2}-\d{2}\.md$/.test(f))
      .sort()
      .reverse()
      .slice(0, limit)
      .map((f) => {
        const st = fs.statSync(path.join(reportsDir(), f))
        return { file: f, date: f.replace(/\.md$/, ''), bytes: st.size, mtime: st.mtimeMs }
      })
  } catch { return [] }
```

</details>

#### 缺口

- 未查工作区多并发写入。
  **影响**：不能把当前文件当不可变审计记录。
  **进一步探讨**：用两个版本验证人工副本可恢复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 只读采用还需核查哪些宿主和数据边界？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

源代码提供独立 MCP stdio，按工具映射调用，便于隔离读取工作。完整 DSH 包还含会产生对外动作的能力，因此选择本地样本和最小明示权限，避免将现成设置继承进试验。作者说明卸载后本地报告仍保留，团队需明确资料保存范围和清理方式。实际平台访问、自动互动和持续应用不在本研究中验收。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:22-36](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/package.json#L22-L36)

独立 MCP 是发布文件之一。

<details>
<summary>查看原文（15行）</summary>

```text
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml",
    "lib",
    "prompts",
    "README.md",
    "LICENSE",
    "CHANGELOG.md",
    "mcp-server.mjs",
    "scripts"
  ],
  "engines": {
    "dsh": ">=0.1.7-rc.1",
    "node": ">=22"
```

</details>

**依据 2 · 源码核查**：[mcp-server.mjs:104-126](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/mcp-server.mjs#L104-L126)

工具映射和只读入口的输出。

<details>
<summary>查看原文（23行）</summary>

```text
    if (method === 'tools/list') {
      return send({ jsonrpc: '2.0', id, result: { tools: tools.map(({ name, description, inputSchema }) => ({ name, description, inputSchema })) } })
    }
    if (method === 'tools/call') {
      const name = params && params.name
      const t = toolMap.get(name)
      if (!t) return send({ jsonrpc: '2.0', id, error: { code: -32601, message: `unknown tool: ${name}` } })
      try {
        const r = await t.run((params && params.arguments) || {})
        return send({ jsonrpc: '2.0', id, result: r })
      } catch (e) {
        return send({ jsonrpc: '2.0', id, result: fail(e.message) })
      }
    }
    if (id !== undefined) send({ jsonrpc: '2.0', id, error: { code: -32601, message: `method not found: ${method}` } })
  } catch (e) {
    if (id !== undefined) send({ jsonrpc: '2.0', id, error: { code: -32603, message: e.message } })
  }
}

const rl = readline.createInterface({ input: process.stdin })
rl.on('line', (line) => { if (line.trim()) { try { handle(JSON.parse(line)) } catch (e) { process.stderr.write(`bad message: ${e.message}\n`) } } })
process.stderr.write(`dsh-tieba-dive MCP (read-only) ready · ${tools.length} tools\n`)
```

</details>

**依据 3 · 作者声明**：[README.md:269-274](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/README.md#L269-L274)

作者说明报告、日记和卸载后的留存。

````text
├─ reports/       # 日报与原始采集数据
├─ diary/         # public.md / private.md
└─ logs/          # 定时运行日志
```

卸载插件不会删除这些文件。
````

#### 缺口

- 未运行客户端及文件清理。
  **影响**：无法确认宿主读写边界实际生效。
  **进一步探讨**：先以离线公开材料核对所需权限和残留文件。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断摘要是否比手工社区日报更可用？

**研究主题**：采用判断、新假设与验证

#### 完整回答

用同一份保存的公开样本由人工和插件分别整理，检查标题、来源、主张是否准确及全文回读是否足够。保留原 HTML 或出处和比较后的副本，结论存疑则按手工阅读校正。待验证的是给摘要每条直接保存可回读的来源 ID 能否减少追查时间。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tieba.js:183-195](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/lib/tieba.js#L183-L195)

解析结果包含线程标识与标题。

<details>
<summary>查看原文（13行）</summary>

```text
  const re = /<a[^>]+href="\/p\/(\d+)[^"]*"[^>]*>(.*?)<\/a>/gs
  let m
  while ((m = re.exec(text))) {
    const id = m[1]
    const title = decode(m[2]).replace(/\s+/g, ' ').trim()
    if (!title || seen.has(id)) continue
    seen.add(id)
    const tail = text.slice(m.index + m[0].length, m.index + m[0].length + 400)
    const num = /ti_num[^>]*>\s*(\d+)/.exec(tail)?.[1] || ''
    out.push({ id, title, reply: num })
  }
  const name = /<title>([^<]+)/.exec(text)?.[1]?.replace(/吧_百度贴吧.*/, '') || ''
  return { kw: name, fid, threads: out }
```

</details>

**依据 2 · 源码核查**：[lib/reports.mjs:31-46](https://github.com/Nekomeow114/dsh-tieba-dive/blob/06e1657eb5262d3d2337466debf0a7ca1c165fbf/lib/reports.mjs#L31-L46)

读取已有日报供复盘。

<details>
<summary>查看原文（16行）</summary>

```text
export function readReport({ date, latest = false, lines = 400 } = {}) {
  let file
  if (latest) {
    const all = listReports()
    file = all.length ? path.join(reportsDir(), all[0].file) : ''
  } else {
    file = reportFile(date)
  }
  if (!file || !fs.existsSync(file)) return { ok: false, error: '还没有日报', date: safeDate(date) }
  const raw = fs.readFileSync(file, 'utf8')
  return {
    ok: true,
    file,
    date: path.basename(file, '.md'),
    text: raw.split('\n').slice(-Math.max(20, lines)).join('\n').trim(),
  }
```

</details>

#### 缺口

- 无准确率或编辑耗时实测。
  **影响**：建议限于阅读流程观察。
  **进一步探讨**：记录出处命中率、漏项与重查时间。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
