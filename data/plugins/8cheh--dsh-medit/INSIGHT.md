# dsh-medit

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[46c89c5](https://github.com/8cheh/dsh-medit/tree/46c89c56e872233d0dc6f194b7e5125c01c59529)

<!-- BEGIN META -->
[![GitHub ★ 178](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=178&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/8cheh/dsh-medit) [![npm 30d 300](https://img.shields.io/static/v1?label=npm+30d&message=300&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-medit) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-medit)
<!-- END META -->

> **功能**：在 DSH 内打开 medit 音乐编辑器，配置 MCP 工具及助手模型连接。

> **亮点**：[Q02](#research-q02) 编辑器可把对话请求交给 DSH 模型，减少在两个程序里维护供应商连接的工作。

> **主要限制**：[Q01](#research-q01) 已有编辑器能显示时，独立的工具进程仍可能因为解释器路径为空而启动失败。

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
  - [Q01 · 打开编辑器后为何仍可能没有音乐工具？](#detail-section-11)
  - [Q02 · 助手如何沿用 DSH 模型？](#detail-section-12)
  - [Q03 · 复用现有编辑器前该确认什么？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：音乐制作人希望边编辑工程边向现有模型提问。

单独打开编辑器，分别维护模型设置和工具连接。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|编辑器面板|加载本机音乐编辑器|依赖外部服务|
|助手代理|转发模型请求|需宿主模型|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|webServer 和客户端插槽|面板必需|管理编辑器|路由或面板不可用|
|安装 medit-mcp 的 Python|新启动与工具必需|分别启动 UI 和工具|默认路径为空|
|llm 服务及模型选择|助手必需|处理生成请求|可能返回 503|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|用户核对两处解释器与数据目录|对照工程副本|
|加载|从面板启动|检查对应工程和工具列表|
|执行|保存原配置再应用助手|用无敏感内容提问|
|验收|重开编辑器核对状态|异常手工还原|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|Python 环境空间未知|部署双入口|耗时未测|
|持续使用|模型计费和本机资源未知|核实调用与工程状态|依模型而异|
|失败恢复|重试费用未知|还原代理配置|外部持久化待查|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|内嵌编辑|面板装入页面|具体工程兼容性|
|助手|代理收集模型输出|实际音乐质量|

> **思考**：[Q01](#research-q01) 已有编辑器能显示时，独立的工具进程仍可能因为解释器路径为空而启动失败。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q02](#research-q02) 编辑器可把对话请求交给 DSH 模型，减少在两个程序里维护供应商连接的工作。

并发启动可共享进行中的请求，服务复用与进程所有权仍需分清。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 已有编辑器能显示时，独立的工具进程仍可能因为解释器路径为空而启动失败。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先用副本分别测试助手和工具，原连接无法恢复时回到独立编辑器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查启动与模型代理，配置恢复方案未经验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、client.js、src/index.js、src/llm-proxy.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未验证外部 Python 工具、分轨引擎及第三方模型。
- 下一步：比较已运行和新启动两种情况，记录助手配置及工具列表变化。

**分析版本**

- **仓库**：[8cheh/dsh-medit](https://github.com/8cheh/dsh-medit)
- **版本号**：1.0.0（[固定提交 46c89c5](https://github.com/8cheh/dsh-medit/tree/46c89c56e872233d0dc6f194b7e5125c01c59529)）
- **版本日期**：2026-12-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可在变更助手设置时展示实例和原地址，用副本测试退出后能否恢复且不覆盖手工修改。

比较已运行和新启动两种情况，记录助手配置及工具列表变化。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 2722 | 2152 | 421 | — |
| .md | source | 2 | 464 | — | — | 8566 |
| .mjs | test | 19 | 4250 | 3408 | 566 | — |
| .md | test | 1 | 82 | — | — | 1398 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/8cheh/dsh-medit/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/8cheh/dsh-medit/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/8cheh/dsh-medit/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能否在同一 DSH 会话中打开音乐编辑器并复用现有模型？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 打开编辑器后为何仍可能没有音乐工具？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

音乐创作者可以在面板发起编辑器启动并通过内嵌页面操作。宿主先探测已有服务，找不到才检查 Python 并启动 medit.cli。模型工具却由另一个 MCP 客户端通过独立命令加载，默认两个路径都为空。即使复用已有编辑器，工具进程仍可能找不到解释器。需分别核对编辑器画面和实际工具列表，不能从作者列出的工具数判断可用范围。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:5-7](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/README.md#L5-L7)

项目承诺双端功能。

```text
把 [medit-mcp](https://pypi.org/project/medit-mcp/) 变成 [DSH](https://github.com/deepseek-ai) 插件：
左栏一个入口，点开是完整的音乐编辑器（DAW）；同时把 medit 的 95 个 MCP 工具交给智能体；
编辑器自带的「音乐生成助理」改用**你已经在 DSH 里配好的模型**，不用另外填 API key。
```

**依据 2 · 源码核查**：[package.json:31-33](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/package.json#L31-L33)

双端导出。

```text
  "exports": {
    ".": "./src/index.js",
    "./client": "./client.js",
```

**依据 3 · 源码核查**：[package.json:53-59](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/package.json#L53-L59)

声明补丁和客户端。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
```

**依据 4 · 源码核查**：[cordis.patch.yml:15-23](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/cordis.patch.yml#L15-L23)

启动解释器为空。

```text
    - id: dsh-medit
      name: 'dsh-medit'
      config:
        # 装了 medit-mcp 的 Python 解释器（必填）。
        # 例：C:\path\to\venv\Scripts\python.exe  或  /home/you/venv/bin/python
        pythonPath: ''
        # medit 的数据目录（预设 / 记忆 / 云配置）。留空 = medit 自己的默认值 ~/.medit。
        # 例：C:\path\to\medit-home
        meditHome: ''
```

**依据 5 · 源码核查**：[cordis.patch.yml:37-49](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/cordis.patch.yml#L37-L49)

独立 MCP 命令。

<details>
<summary>查看原文（13行）</summary>

```text
    - id: medit-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: medit
        transport: stdio
        # 改成和上面 pythonPath 同一个解释器
        command: ''
        args:
          - '-m'
          - 'medit.mcp_server'
        env:
          PYTHONIOENCODING: 'utf-8'
          # 与上面 meditHome 保持一致（两边共享同一份记忆/预设）；留空可删掉这行
```

</details>

**依据 6 · 源码核查**：[client.js:1264-1276](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/client.js#L1264-L1276)

面板挂载。

<details>
<summary>查看原文（13行）</summary>

```text
      apply(ctx) {
        ctx.effect(() => ctx.locale.register(NS, { en, zh }), 'dsh-medit: dictionaries')
        const t = ctx.locale.bind(NS)

        // 主面板：key 必须与侧栏 id 一致，侧栏按钮靠它切到本页
        ctx.slots.inject('sidebar.panellist', () =>
          ctx.slots.register(
            { name: 'sidebar.panellist', id: PANEL_ID, order: 40, label: () => t('sidebar.label') },
            MeditGlyph
          )
        )
        ctx.slots.inject('main', () =>
          ctx.slots.register({ name: 'main', key: PANEL_ID, locale: NS }, MeditPanel)
```

</details>

**依据 7 · 源码核查**：[client.js:756-761](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/client.js#L756-L761)

请求启动。

```text
        setError('')
        try {
          const data = await apiPost('/start', {})
          setStatus(data)
          if (data && !data.running) setError(data.lastError || tr('error.generic'))
        } catch (err) {
```

**依据 8 · 源码核查**：[src/index.js:1006-1022](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L1006-L1022)

注册前缀路由。

<details>
<summary>查看原文（17行）</summary>

```text
  if (!ctx?.webServer || typeof ctx.webServer.register !== 'function') {
    console.warn('[dsh-medit] webServer service unavailable; /medit/api not registered')
    return
  }

  // MEDIT_HOME 必须在起进程前就存在，否则 medit 自己 mkdir 也可能失败。
  // 留空 = 用户没配，跳过（childEnv 里也不会设这个变量，medit 用自己的默认值）。
  if (config.meditHome) {
    try {
      mkdirSync(config.meditHome, { recursive: true })
    } catch (err) {
      console.warn('[dsh-medit] could not create meditHome:', errText(err))
    }
  }

  ctx.effect(() => {
    const dispose = ctx.webServer.register({ kind: 'prefix', path: PREFIX, handler })
```

</details>

**依据 9 · 源码核查**：[src/index.js:332-369](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L332-L369)

探测或启动。

<details>
<summary>查看原文（38行）</summary>

```text
  async function start() {
    if (state.starting) return state.starting

    state.starting = (async () => {
      state.lastError = ''

      // 1. 已经活着？
      const alive = await probe(config.uiPort)
      if (alive) {
        state.url = targetUrl(config.uiPort)
        state.port = config.uiPort
        state.managed = false
        if (!state.startedAt) state.startedAt = Date.now()
        return { reused: true, state: alive }
      }

      // 2. 解释器在不在（留空表示用户还没配）
      if (!config.pythonPath) {
        state.lastError = 'pythonPath 未配置：请在 bundle 配置里填装了 medit-mcp 的 Python 解释器路径（见 README「安装」）'
        return { reused: false, state: null }
      }
      if (!existsSync(config.pythonPath)) {
        state.lastError = `Python 解释器不存在：${config.pythonPath}`
        return { reused: false, state: null }
      }

      // 3. 起进程
      const args = ['-m', 'medit.cli', 'ui', '--port', String(config.uiPort), '--host', config.uiHost, '--no-browser']
      if (config.projectPath) args.push(config.projectPath)

      let child
      try {
        child = spawn(config.pythonPath, args, {
          cwd: path.dirname(config.pythonPath),
          env: childEnv(),
          windowsHide: true,
          stdio: ['ignore', 'pipe', 'pipe'],
        })
```

</details>

**依据 10 · 源码核查**：[client.js:940-947](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/client.js#L940-L947)

内嵌编辑器。

```text
              h('iframe', {
                key: 'medit-frame-' + iframeKey,
                className: 'medit-frame' + (iframeReady ? ' is-ready' : ''),
                src: url,
                title: tr('panel.title'),
                // medit 的编辑器要跑 WebAudio + WebSocket，这几项都必须给
                allow: 'autoplay; microphone; clipboard-read; clipboard-write; fullscreen',
                referrerPolicy: 'no-referrer',
```

#### 缺口

- 外部 Python 发行包的工具列表未核实。
  **影响**：无法确认目标音频操作。
  **进一步探讨**：对照桌面工程所需操作逐项查工具列表。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 助手如何沿用 DSH 模型？

**研究主题**：工程质量与复用、贡献与相对优势

#### 完整回答

复用的是模型调用。面板提交助手设置，宿主确认编辑器在线，优先取配置并从当前选择补齐模型，缺服务或缺选择会失败。若自定义地址相同则跳过写入，否则向编辑器写入代理地址。后续对话会再解析模型，通过宿主流接口收集文本和工具调用。相较手填供应商连接，减少一套凭据配置，但不提供独立音频生成引擎。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:794-800](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/client.js#L794-L800)

面板提交设置。

```text
        setApplyResult(null)
        try {
          const data = await apiPost('/assistant/apply', {})
          if (data && data.ok) {
            setApplyResult({
              ok: true,
              text: data.alreadyConfigured ? tr('assistant.already') : tr('assistant.applied'),
```

**依据 2 · 源码核查**：[src/index.js:947-949](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L947-L949)

路由调用配置函数。

```text
    if (sub === '/assistant/apply' && method === 'POST') {
      return sendJson(res, 200, await configureAssistant())
    }
```

**依据 3 · 源码核查**：[src/index.js:580-606](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L580-L606)

解析模型并处理缺失。

<details>
<summary>查看原文（27行）</summary>

```text
  async function resolveAssistantModel() {
    const llm = optionalService('llm')
    if (!llm || typeof llm.stream !== 'function') {
      return { ok: false, message: 'the Host llm service is unavailable; cannot serve model calls' }
    }

    let provider = config.assistantProvider
    let model = config.assistantModel

    if (!provider || !model) {
      // 跟随 DSH 当前选择
      let selection = null
      try {
        const defaults = optionalService('agentDefaultModel')
        selection = defaults && typeof defaults.currentSelection === 'function' ? defaults.currentSelection() : null
      } catch {
        selection = null
      }
      if (!selection || !selection.provider || !selection.model) {
        return {
          ok: false,
          message:
            'no model selected: pick one in the Harness model menu, or set assistantProvider/assistantModel in this bundle\'s config',
        }
      }
      provider = provider || selection.provider
      model = model || selection.model
```

</details>

**依据 4 · 源码核查**：[src/index.js:655-695](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L655-L695)

读回比较再写入。

<details>
<summary>查看原文（41行）</summary>

```text
  async function configureAssistant() {
    const live = await probe(config.uiPort)
    if (!live) return { ok: false, message: 'the editor is not running; start it first' }

    const target = await resolveAssistantModel()
    if (!target.ok) return { ok: false, message: target.message }

    const base = `${targetUrl(config.uiPort)}/api/llm`
    const wantUrl = absoluteLlmEndpoint()

    // 先看现状，避免无谓的写入（每次写都会让 medit 重建助手状态）
    let current = null
    try {
      current = await httpJson('GET', base)
    } catch (err) {
      return { ok: false, message: `cannot read the editor's assistant settings: ${errText(err)}` }
    }
    if (current && current.provider === 'custom') {
      const provider = (current.providers || []).find((p) => p && p.id === 'custom') || null
      if (provider && provider.indirizzo === wantUrl) {
        return {
          ok: true,
          alreadyConfigured: true,
          url: wantUrl,
          model: target.model,
          provider: target.provider,
        }
      }
    }

    try {
      await httpJson('POST', base, {
        provider: 'custom',
        url: wantUrl,
        // 端点只接受 loopback，不校验这个 key；填非空值是因为 medit 要求它有值
        key: 'dsh-local',
        // 模型名传 DSH 的模型 id，medit 会把它原样回传；我们实际用的是配置里的模型
        model: target.model,
      })
    } catch (err) {
      return { ok: false, message: `cannot write the editor's assistant settings: ${errText(err)}` }
```

</details>

**依据 5 · 源码核查**：[src/index.js:974-985](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L974-L985)

转交聊天请求。

<details>
<summary>查看原文（12行）</summary>

```text
      if ((sub === '/llm/v1/chat/completions' || sub === '/llm/chat/completions') && method === 'POST') {
        const target = await resolveAssistantModel()
        if (!target.ok) {
          return sendJson(res, 503, { error: { message: target.message, type: 'no_model' } })
        }
        let body
        try {
          body = await readJsonBody(req)
        } catch (err) {
          return sendJson(res, 400, { error: { message: errText(err), type: 'invalid_request_error' } })
        }
        return chatCompletions({ llm: optionalService('llm'), provider: target.provider, model: target.model }, body, res)
```

</details>

**依据 6 · 源码核查**：[src/llm-proxy.js:254-268](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/llm-proxy.js#L254-L268)

收集响应片段。

<details>
<summary>查看原文（15行）</summary>

```text
  if (!wantsStream) {
    // 非流式：攒完再回一个完整 JSON
    let text = ''
    const toolCalls = []
    try {
      for await (const chunk of llm.stream(options)) {
        if (chunk.type === 'text-delta' && chunk.text) text += chunk.text
        else if (chunk.type === 'tool-call-delta') {
          const slot = (toolCalls[chunk.index ?? 0] ||= { id: '', name: '', arguments: '' })
          if (chunk.id) slot.id = chunk.id
          if (chunk.name) slot.name += chunk.name
          if (chunk.argumentsDelta) slot.arguments += chunk.argumentsDelta
        } else if (chunk.type === 'usage') usage = chunk
        else if (chunk.type === 'finish') finish = finishReason(chunk)
      }
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 复用现有编辑器前该确认什么？

**研究主题**：缺陷与关键质疑、效果与总成本、新假设与验证、采用判断

#### 完整回答

先辨认编辑器实例并保存旧助手配置。复用分支只记录服务地址，停止逻辑围绕子进程和缓存，没有在此还原编辑器自定义地址。原有实例继续工作时，代理退出可能留下不可用配置。可在变更前显示旧地址和所属实例，退出时仅在地址未被用户再改动时提示还原。对照复用、新建和手工改写三种情况，若覆盖后续修改或恢复时间没有下降，就保留人工恢复。按一次可继续编辑的工程计入 Python 维护、模型费用和复查时间。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:338-345](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L338-L345)

复用分支标为非托管。

```text
      // 1. 已经活着？
      const alive = await probe(config.uiPort)
      if (alive) {
        state.url = targetUrl(config.uiPort)
        state.port = config.uiPort
        state.managed = false
        if (!state.startedAt) state.startedAt = Date.now()
        return { reused: true, state: alive }
```

**依据 2 · 源码核查**：[src/index.js:685-697](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L685-L697)

写入自定义设置。

<details>
<summary>查看原文（13行）</summary>

```text
    try {
      await httpJson('POST', base, {
        provider: 'custom',
        url: wantUrl,
        // 端点只接受 loopback，不校验这个 key；填非空值是因为 medit 要求它有值
        key: 'dsh-local',
        // 模型名传 DSH 的模型 id，medit 会把它原样回传；我们实际用的是配置里的模型
        model: target.model,
      })
    } catch (err) {
      return { ok: false, message: `cannot write the editor's assistant settings: ${errText(err)}` }
    }
    return { ok: true, alreadyConfigured: false, url: wantUrl, model: target.model, provider: target.provider }
```

</details>

**依据 3 · 源码核查**：[src/index.js:416-426](https://github.com/8cheh/dsh-medit/blob/46c89c56e872233d0dc6f194b7e5125c01c59529/src/index.js#L416-L426)

终止子进程和清缓存。

<details>
<summary>查看原文（11行）</summary>

```text
  function stop() {
    const child = state.child
    killTree(child)
    state.child = null
    state.managed = false
    state.startedAt = 0
    state.url = ''
    state.port = 0
    // 刚杀掉的实例不能让缓存继续报"活着"
    probeCache = { at: 0, port: 0, data: null, pending: null, pendingPort: 0 }
    return Boolean(child)
```

</details>

#### 缺口

- 外部编辑器如何持久化配置未实测。
  **影响**：无法确认重启后恢复工作量。
  **进一步探讨**：用副本在退出后重开并对照助手设置。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
