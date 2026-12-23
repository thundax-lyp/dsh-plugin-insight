# OpenDirector

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[43a5948](https://github.com/ThinkFlowLab/OpenDirector/tree/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 1,076](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C076&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ThinkFlowLab/OpenDirector) [![npm 30d 1,932](https://img.shields.io/static/v1?label=npm+30d&message=1%2C932&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opendirector) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opendirector)
<!-- END META -->

> **功能**：在 DSH 中连接 OpenDirector，查询剪辑项目和可用命令。

> **亮点**：[Q02](#research-q02) 查询同时带回目标地址和匹配项目，读取期间发生切换时可以拒绝过期结果。

> **主要限制**：[Q02](#research-q02) 同名项目可能匹配多条，查询结束后又可能换服务。谁在实际写入前核对目标？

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
  - [Q01 · 面板连接和模型发现命令如何配合？](#detail-section-11)
  - [Q02 · 同名项目和切换服务时，搜索能保证唯一目标吗？](#detail-section-12)
  - [Q03 · 如何减少切换后误用旧地址？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在多个剪辑服务间切换的创作者需要让助手找到画布上正在修改的项目。

在编辑器查看项目 ID 并手填命令地址。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|面板|选择服务|断开保留任务|
|连接工具|查询命令和项目|不执行剪辑|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|DSH 连接服务和工具注册表|按功能需要|提供面板接口和查询|对应入口不可用|
|OpenDirector 服务|是|提供项目|离线无法获取|
|匹配的 CLI|查命令需要|读取能力|缺失或版本不符时返回状态|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|用户备份测试工程|记录项目 ID|
|加载|面板选择服务|核对地址|
|查询|让智能体按名称列出项目|逐项核对|
|验收|在画布检查副本|失配即中止|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|安装空间未知|核对服务版本|耗时未测|
|持续使用|媒体处理资源未知|核实项目|依素材而异|
|失败恢复|副本占用未测|核对旧任务和还原|断开不撤销任务|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|命令发现|返回能力目录|实际剪辑成功率|
|工程搜索|返回匹配列表|是否唯一|

> **思考**：[Q02](#research-q02) 同名项目可能匹配多条，查询结束后又可能换服务。谁在实际写入前核对目标？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q02](#research-q02) 查询同时带回目标地址和匹配项目，读取期间发生切换时可以拒绝过期结果。

查询结束检查操作版本，可缩小过期读取范围，不能覆盖随后执行的独立命令。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 同名项目可能匹配多条，查询结束后又可能换服务。谁在实际写入前核对目标？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先建立同名测试副本，切换后重新查询地址和 ID，无法区分就回到画布手改。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

连接发现有源码依据，防错效果待验证。

- 已检查：作者 README、包清单、源码路径 plugins/deepseek-harness/package.json、plugins/deepseek-harness/cordis.patch.yml、plugins/deepseek-harness/client.js、plugins/deepseek-harness/index.js、plugins/deepseek-harness/runtime.js 及固定范围 inventory；组件：plugins/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查连接、搜索和断开，不覆盖安装升级、渲染和实际剪辑。
- 下一步：切换两个测试服务并核对画布实际变化。

**分析版本**

- **仓库**：[ThinkFlowLab/OpenDirector](https://github.com/ThinkFlowLab/OpenDirector)
- **版本号**：0.2.5（[固定提交 43a5948](https://github.com/ThinkFlowLab/OpenDirector/tree/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可在执行前再次比较地址和完整项目 ID，记录能拦住多少次错误选择。

切换两个测试服务并核对画布实际变化。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 12 | 4436 | 4312 | 16 | — |
| .md | source | 3 | 291 | — | — | 4966 |
| .js | test | 4 | 1303 | 1256 | 49 | — |
| .mjs | test | 3 | 487 | 482 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 274](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=274&color=737b86&logo=github)](https://github.com/ThinkFlowLab/OpenDirector/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 313](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=313&color=737b86&logo=github)](https://github.com/ThinkFlowLab/OpenDirector/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 162](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=162&color=737b86&logo=github)](https://github.com/ThinkFlowLab/OpenDirector/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：有多个创作服务时如何确认 DSH 将操作哪一个项目？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 面板连接和模型发现命令如何配合？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

多套剪辑服务并存时，用户可在面板选择目标。客户端带当前随机值与版本提交操作，连接路由检查随机值后交给运行模块，探测通过才保存绑定。模型另用连接工具查命令，先确认服务，再找桌面或本地 CLI，回退到搜索路径时还要比对版本。服务可见也可能缺少 CLI。实际剪辑另走 shell，面板连接成功无法证明成片已更新。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness/package.json:15-18](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/package.json#L15-L18)

双端入口。

```text
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
```

**依据 2 · 源码核查**：[plugins/deepseek-harness/package.json:51-56](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/package.json#L51-L56)

挂载声明。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
```

**依据 3 · 源码核查**：[plugins/deepseek-harness/cordis.patch.yml:1-3](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/cordis.patch.yml#L1-L3)

加载适配包。

```text
- insert:
    - id: opendirector
      name: 'dsh-opendirector'
```

**依据 4 · 源码核查**：[plugins/deepseek-harness/client.js:1653-1657](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/client.js#L1653-L1657)

注册面板。

```text
        ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: 'opendirector' }, Panel))
        ctx.slots.inject('sidebar.panellist', () =>
          ctx.slots.register(
            { name: 'sidebar.panellist', id: 'opendirector', order: 6, label: () => t('title') },
            ({ size }) => h('img', { src: icon, width: size, height: size, alt: '' }),
```

**依据 5 · 源码核查**：[plugins/deepseek-harness/client.js:875-881](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/client.js#L875-L881)

请求携带版本和随机值。

```text
          const post = (snapshot, action, input) =>
            fetch('/api/dsh-opendirector/target', {
              method: 'POST',
              headers: { 'Content-Type': 'application/json', 'X-OD-Connector': snapshot.nonce },
              body: JSON.stringify({ action, input, revision: snapshot.revision }),
            })
          async function request(kind = '', action = '', input, opening = false) {
```

**依据 6 · 源码核查**：[plugins/deepseek-harness/index.js:5-24](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/index.js#L5-L24)

目标路由转交操作。

<details>
<summary>查看原文（20行）</summary>

```text
  const nonce = randomUUID()
  ctx.inject(['connection'], (scope) => {
    scope.effect(
      () =>
        scope.connection.fetch.register({
          path: '/api/dsh-opendirector/target',
          methods: ['GET', 'POST'],
          requestBody: 'buffered',
          async fetch(request) {
            const reply = (data, code = 200) =>
              Response.json(data, { status: code, headers: { 'Cache-Control': 'no-store' } })
            try {
              if (request.method === 'POST') {
                if (request.headers.get('x-od-connector') !== nonce) return reply({ error: 'denied' }, 403)
                const { action, input, revision } = await request.json()
                if (action === 'listProjects')
                  return reply({ projects: await listProjects(input, request.signal) })
                await change(action, input, revision)
              }
              return reply({ ...(await status(new URL(request.url).searchParams.has('refresh'))), nonce })
```

</details>

**依据 7 · 源码核查**：[plugins/deepseek-harness/runtime.js:899-913](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/runtime.js#L899-L913)

探测并保存。

<details>
<summary>查看原文（15行）</summary>

```text
    const checked =
      action === 'auto' ? await firstAvailable(saved, desktop) : openingDesktop ? target : await probe(target)
    if (
      action === 'auto' &&
      (!checked ||
        (checked.kind === saved?.kind && checked.url === saved.url && checked.workspace === saved.workspace))
    ) {
      phase = ''
      return
    }
    if (!checked) throw Error('offline')
    if (action === 'remote' || saved?.kind === 'remote')
      save('remote', { url: action === 'remote' ? checked.url : saved.url })
    save('connection', checked)
    phase = ''
```

</details>

**依据 8 · 源码核查**：[plugins/deepseek-harness/index.js:71-87](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/index.js#L71-L87)

工具调用分支。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.inject(['tools'], (scope) =>
    scope.tools.register({
      name: 'opendirector_connection',
      description:
        'Discover the connected OpenDirector CLI and its current commands. Call before using OpenDirector. Pass a command prefix to inspect its metadata. Alternatively pass projectQuery to search current workspace projects by name or ID without opening them. Use DSH shell with the returned absolute cli path and explicit --url URL before the command. Respect authorization and locks. If disconnected, ask the user to connect from the OpenDirector sidebar. Never guess another server.',
      parameters: {
        type: 'object',
        properties: { prefix: { type: 'string' }, projectQuery: { type: 'string', minLength: 1 } },
        additionalProperties: false,
      },
      output: { schema: { type: 'string' }, render: (_, text) => [{ type: 'text', text }] },
      async execute(args, exec) {
        if (args.projectQuery !== undefined) {
          if (args.prefix !== undefined) return JSON.stringify({ status: 'invalid' })
          return JSON.stringify(await searchProjects(args.projectQuery, exec.signal))
        }
        return JSON.stringify(await connectionInfo(args.prefix, exec.signal))
```

</details>

**依据 9 · 源码核查**：[plugins/deepseek-harness/runtime.js:948-975](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/runtime.js#L948-L975)

查找 CLI 并查询能力。

<details>
<summary>查看原文（28行）</summary>

```text
export async function connectionInfo(query, signal) {
  const before = operationState(journal)
  const t = await probe(await boundTarget(binding(), discover()))
  if (!t) return { status: 'not_connected' }
  const native = t.kind === 'desktop' ? await desktopCli(t) : undefined
  const installed =
    t.kind !== 'desktop' && existsSync(binary()) && installedVersion(runtimeRoot()) === t.version && binary()
  const cli =
    t.kind === 'desktop'
      ? native?.cli
      : installed ||
        env.PATH.split(delimiter)
          .filter(Boolean)
          .map((dir) => join(dir, process.platform === 'win32' ? 'opendirector.exe' : 'opendirector'))
          .find((path) => existsSync(path))
  if (!cli) return { status: 'cli_missing' }
  const invoke = (args) =>
    run(native?.executable || cli, [...(native?.args || []), ...args], {
      env: pythonEnv({ ...env, ...native?.env }),
      signal,
      timeout: 15000,
      maxBuffer: 8388608,
    })
  if (!native && cli !== installed) {
    const version = await invoke(['version', '--json'])
    if (JSON.parse(version.stdout).current !== t.version) return { status: 'cli_incompatible' }
  }
  const { stdout } = await invoke(['--url', t.url, 'capabilities'])
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同名项目和切换服务时，搜索能保证唯一目标吗？

**研究主题**：工程质量与复用、贡献与相对优势、缺陷与关键质疑

#### 完整回答

相比手工转贴工程名和服务地址，搜索返回绑定地址与匹配列表，读取项目时在响应后检查操作版本，切换期间可拒绝过期结果。但名称和 ID 都是子串匹配，同名工程可能同时出现。命令前缀查询还只取前十五项。两类查询都不能锁住后续 shell 调用的目标，因此必须核对完整项目 ID 和服务地址。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness/runtime.js:975-981](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/runtime.js#L975-L981)

能力目录截断。

```text
  const { stdout } = await invoke(['--url', t.url, 'capabilities'])
  if (before.revision !== operationState(journal).revision) return { status: 'changed' }
  const commands = JSON.parse(stdout).commands
  const catalog = query
    ? commands.filter((c) => c.command.startsWith(query)).slice(0, 15)
    : [...new Set(commands.map((c) => c.command.split(' ')[0]))]
  return { status: 'connected', ...info(t), cli, catalog }
```

**依据 2 · 源码核查**：[plugins/deepseek-harness/runtime.js:984-998](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/runtime.js#L984-L998)

查询规范化及筛选。

<details>
<summary>查看原文（15行）</summary>

```text
export async function searchProjects(query, signal) {
  if (typeof query !== 'string' || !query.trim()) return { status: 'invalid' }
  const target = await boundTarget(binding(), discover())
  if (!target) return { status: 'not_connected' }
  const term = query.trim().normalize('NFKC').toLowerCase()
  try {
    const rows = await readProjects(target, signal)
    const projects = rows.filter(
      (p) => p.name.normalize('NFKC').toLowerCase().includes(term) || p.id.toLowerCase().includes(term),
    )
    return { status: 'connected', url: target.url, projects }
  } catch (e) {
    if (signal.aborted) throw e
    return { status: e.message === 'changed' ? 'changed' : 'offline' }
  }
```

</details>

**依据 3 · 源码核查**：[plugins/deepseek-harness/runtime.js:1007-1023](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/runtime.js#L1007-L1023)

项目请求、超时和版本复查。

<details>
<summary>查看原文（17行）</summary>

```text
async function readProjects(target, signal) {
  const before = operationState(journal)
  const response = await fetch(
    address(target.url, target.kind === 'remote') + '/api/creation/projects?navigation=true',
    {
      redirect: 'error',
      signal: AbortSignal.any([signal, AbortSignal.timeout(10000)]),
      headers: { 'X-OpenDirector-Request': '1' },
    },
  )
  if (!response.ok) throw Error('offline')
  const links = await projectLinks(
    (await response.json()).projects,
    target.kind === 'remote' ? null : target.workspace,
  )
  if (before.revision !== operationState(journal).revision) throw Error('changed')
  return links
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何减少切换后误用旧地址？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

断开只清掉连接，还可能保留远端地址，不能当作撤销既有任务。建议用副本在切换后重新发现命令，对照工程 ID 与地址，再检查画布中的预期变更。可以试验在每次写入前比较上次选定的二元组与新查询；让两套服务各含同名工程，比较错写与额外确认次数。若仍错写或频繁拦下正确操作，应退回编辑器手动确认。每次正确修改的成本还含服务运行、素材处理和恢复副本的时间。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness/runtime.js:845-850](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/runtime.js#L845-L850)

断开不发停止命令。

```text
  if (action === 'disconnect') {
    if (saved?.kind === 'remote') save('remote', { url: saved.url })
    save('connection', null)
    phase = ''
    return
  }
```

**依据 2 · 源码核查**：[plugins/deepseek-harness/client.js:187-191](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/client.js#L187-L191)

界面说明切换不停止任务。

```text
      disconnect: ['断开 DSH 连接', 'Disconnect DSH'],
      disconnectInfo: [
        '切换或断开不会停止已有任务。切换服务后，请使用新会话。',
        'Switching or disconnecting keeps jobs running. Start a new chat after switching.',
      ],
```

**依据 3 · 源码核查**：[plugins/deepseek-harness/index.js:72-76](https://github.com/ThinkFlowLab/OpenDirector/blob/43a5948cdbec7f5b7d4f3bc4a88689cb691ff590/plugins/deepseek-harness/index.js#L72-L76)

工具提示另行调用命令。

```text
    scope.tools.register({
      name: 'opendirector_connection',
      description:
        'Discover the connected OpenDirector CLI and its current commands. Call before using OpenDirector. Pass a command prefix to inspect its metadata. Alternatively pass projectQuery to search current workspace projects by name or ID without opening them. Use DSH shell with the returned absolute cli path and explicit --url URL before the command. Respect authorization and locks. If disconnected, ask the user to connect from the OpenDirector sidebar. Never guess another server.',
      parameters: {
```

#### 缺口

- 缺少切换期间实际修改的同条件记录。
  **影响**：无法确认能降低错写成本。
  **进一步探讨**：用测试工程记录切换前后命令参数及画布差异。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
