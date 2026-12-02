# DSH MuseAI Tavern

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[caec6f9](https://github.com/yejiming/dsh-museai-tavern/tree/caec6f9fc6e608e3c80befed1e81cfa15c9f910a)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yejiming/dsh-museai-tavern) [![npm 30d 743](https://img.shields.io/static/v1?label=npm+30d&message=743&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yejiming/dsh-museai-tavern) [![最新发布 2026-09-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yejiming/dsh-museai-tavern)
<!-- END META -->

> **功能**：在 DeepSeek Harness 的会话页管理角色卡和世界设定，并进行伴侣对话与文字冒险。

> **亮点**：在宿主复用模型和会话槽位组织角色互动，同时处理专用流输出及存储，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：存储域失败会继续用进程内存。模型选择和浏览器镜像各有数据边界，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 面向角色互动的会话怎样从 DSH 入口开始？](#detail-section-11)
  - [Q02 · 模型与流式结果如何选择并收尾？](#detail-section-12)
  - [Q03 · 启动成功是否保证角色、设置和会话在重启后仍在？](#detail-section-13)
  - [Q04 · 如何判断专用角色流水值得从手写提示迁移？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向常用 DSH 做角色写作、希望维护可复用世界及角色背景的用户。

普通会话把设定和素材直接编入提示，容易迁移，但需人工更新角色、背景和历史切片。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 角色界面 | 管理世界设定和对话 | 需要 DSH Web 会话 | 
 | 流式生成 | 读取文字和过程状态 | 取决于已批准模型 | 
 | 历史存储 | 持续写作时回读记录 | 需实际存储域，不把镜像视为完整回滚 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | Web server、LLM 与宿主默认模型服务 | Web 能力需要 | 专用路由与生成 | 入口或请求失败 | 
 | storageDomain | 持久化需要 | 保存角色和会话 | 应用可留在进程内存 | 
 | 会话槽和本地浏览器 | 界面需要 | 主题页与镜像 | 无法显示或本地镜像缺失 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 选获准模型与测试角色材料 | 在专用标签见到实际内容 | 
 | 生成 | 发起一次角色对话或冒险 | 对照输出及 done | 
 | 复核 | 重启、重新打开并导出 | 失败时不用导入重要素材 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主和模型 | 整理测试角色及背景 | 准备工时未知 | 
 | 持续 | 模型调用及存储 | 复核角色连续性 | 用量和费用未测 | 
 | 失败 | 文本和备份需保存 | 确认存储状态与导出 | 重启恢复未知 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 专用角色对话 | 能把请求交给配置模型 | 连续性和内容质量 | 
 | 存储 | 支持服务器存储域及部分浏览器镜像 | 真实重启回读 |

> **思考**：存储域失败会继续用进程内存。模型选择和浏览器镜像各有数据边界，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在宿主复用模型和会话槽位组织角色互动，同时处理专用流输出及存储，见 [Q01](#research-q01)、[Q02](#research-q02)。

将服务的暂时可用与长期可恢复状态分开，便于给界面添加明确反馈。现有部分错误分支只留日志。

<a id="detail-section-5"></a>

### 1.4 主要限制

存储域失败会继续用进程内存。模型选择和浏览器镜像各有数据边界，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在可丢弃会话中用非敏感角色卡做一次生成、重启与导出。若模型目标、文本或历史状态不能解释，就保留手工提示和外部文档，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持服务挂载、流、角色视图与存储回退。未验证真实宿主及内容持久结果。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、src/client/index.ts、src/client/pages/Chat.tsx、src/client/syncStorage.ts、src/domain.ts、src/index.ts、src/routes.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查宿主、样本聊天路径和存储层，未运行真实模型或检验跨设备迁移。
- 下一步：固定角色和同一宿主，对照普通会话与专用流程的生成、保存和重启回读。

**分析版本**

- **仓库**：[yejiming/dsh-museai-tavern](https://github.com/yejiming/dsh-museai-tavern)
- **版本号**：0.0.2（[固定提交 caec6f9](https://github.com/yejiming/dsh-museai-tavern/tree/caec6f9fc6e608e3c80befed1e81cfa15c9f910a)）
- **版本日期**：2026-09-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

向用户显示当前持久化可用状态和同步失败，验证能否减少重启后对已保存内容的误判，见 [Q04](#research-q04)。

固定角色和同一宿主，对照普通会话与专用流程的生成、保存和重启回读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 52 | 7980 | — | — | 62285 |
| .mjs | source | 18 | 5229 | 3518 | 1237 | — |
| .js | source | 6 | 210805 | 189912 | 29651 | — |
| .ts | source | 30 | 5539 | 4625 | 409 | — |
| .tsx | source | 14 | 8488 | 7839 | 180 | — |
| .ts | test | 12 | 1152 | 968 | 73 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/yejiming/dsh-museai-tavern/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)

暂未获取：Issue 未关闭、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样让角色对话在宿主生成并保存，如何证明继续写作所需历史确实可恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 面向角色互动的会话怎样从 DSH 入口开始？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

需要反复写角色对话或保持世界设定的人从会话里的 MuseAI 标签进入。作者描述角色卡、世界书、聊天及冒险；固定代码把这个视图注册到宿主槽位，分别以独立服务提供存储和模型接口。聊天客户端组装有效 system prompt 和模型消息，再向自己的流式 API 发送并更新对应消息。相比在普通会话手工粘贴角色卡，增量是把选材、生成和历史组织在同一专用面板；专用故事界面与宿主原生 Agent 会话能力不是同一执行语义。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:10-17](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/README.md#L10-L17)

作者对角色、世界、冒险和持久存储的范围。

```text

- **MuseAI 会话视图标签**：注册于 `conversation.view` 插槽（order 15，位于「轨迹」order 10 右侧），点击后整个会话面板渲染 MuseAI 视图；标签内五页导航（背景/聊天/冒险/羁绊/设置）。
- **背景页**（不含 AI 智能提取世界书/角色卡）：世界书 / 角色卡手动管理（自定义字段、按世界书分组的角色卡目录）、JSON 导入导出、MuseAI / SillyTavern 双格式导出与 SillyTavern 转换预览、文风预设、记忆 AI 浓缩、删除世界书（仅删/连带删）。
- **聊天页**：伴侣对谈。绑定世界书 + 角色卡，流式对话（Markdown + Thinking 折叠 + 停止生成）、会话历史/标题编辑、文风预设、封存记忆、上下文用量圆环。
- **冒险页**：文字冒险 / GM 跑团。世界书 + 多角色卡选择（勾选世界书自动带出角色卡）、动态角色加载、三种输入模式、流式故事 + `[[TOOL]]` 特殊气泡 + `<choices>` 候选选项、多角色卡封存记忆、会话保存。
- **羁绊页**：角色关系概览、羁绊时间线、关联的聊天/冒险会话展示。
- **设置页**：全部系统提示词（逐字复制 MuseAI 默认值，可编辑/重置）与 Agent 采样参数（temperature / maxOutputTokens / maxContextTokens / thinkingDepth 等）；**模型区域为「DSH 模型选择」**：跟随 DSH 默认模型，或从 DSH 已配置的 provider/model 目录中挑选，无任何 baseUrl / API Key / 连接测试。
- **持久化**：数据（世界书、角色卡、会话、设置、风格预设）经插件服务端存储域落盘 `$DSH_HOME/storages/museai.json`（storage-domain json backend），浏览器 localStorage 仅作离线镜像；重启不丢。
```

**依据 2 · 源码核查**：[src/client/index.ts:37-48](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/client/index.ts#L37-L48)

宿主会话槽位实际出现专有视图。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'museai: dictionaries')
  const t = ctx.locale.bind(NS)
  ctx.slots.inject('conversation.view', () => ctx.slots.register({
    name: 'conversation.view',
    // order 15 places the tab right of Trajectory (order 10) and left of
    // gomoku (order 20), matching the old data-agent database tab.
    id: 'museai',
    order: 15,
    label: () => t('tab.label'),
    locale: NS,
  }, MuseAIView))
```

</details>

**依据 3 · 源码核查**：[src/client/pages/Chat.tsx:531-554](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/client/pages/Chat.tsx#L531-L554)

客户端组装系统提示和模型消息，操作具体会话消息。

<details>
<summary>查看原文（24行）</summary>

```text
  /** Run one streaming generation against `messageId`; abortable via the ref. */
  const startStream = async (messageId: string, modelMessages: WireMessage[]) => {
    const controller = new AbortController();
    abortControllerRef.current = controller;

    const request = buildModelRequest({
      system: effectiveSystemPrompt,
      messages: modelMessages,
      temperature: settings.agentConfigs?.partnerChat?.temperature ?? 0.3,
      maxTokens: settings.agentConfigs?.partnerChat?.maxOutputTokens ?? 32000,
      thinkingDepth: settings.agentConfigs?.partnerChat?.thinkingDepth ?? 'off',
    });

    try {
      await streamChat(request, (event) => {
        handleStreamEvent(event, messageId);
      }, controller.signal);
    } catch (err) {
      if (!controller.signal.aborted) {
        setMessages((prev) => prev.map((msg) => (
          msg.id === messageId
            ? { ...msg, content: `请求模型失败：${String(err)}` }
            : msg
        )));
```

</details>

**依据 4 · 源码核查**：[src/routes.ts:588-608](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/routes.ts#L588-L608)

普通会话面板之外的独立服务路径。

<details>
<summary>查看原文（21行）</summary>

```text
  ctx.inject(['webServer', 'llm', 'agentDefaultModel', 'museaiStore'], (scope: Context) => {
    const dispose = scope.webServer.register({
      kind: 'prefix',
      path: MUSAI_PATH,
      handler: (req: IncomingMessage, res: ServerResponse): void => {
        void (async () => {
          try {
            const url = new URL(req.url ?? '/', 'http://museai.internal')
            const segments = url.pathname.slice(MUSAI_PATH.length).split('/').filter(Boolean)
            if (req.method === 'GET' && segments.length === 1 && segments[0] === 'models') {
              await handleModels(scope, res, config.modelsTimeoutMs)
              return
            }
            if (req.method === 'POST' && segments.length === 1 && segments[0] === 'chat') {
              await handleChat(scope, req, res, config.chatTimeoutMs)
              return
            }
            if (req.method === 'POST' && segments.length === 1 && segments[0] === 'complete') {
              await handleComplete(scope, req, res, config.completeTimeoutMs)
              return
            }
```

</details>

#### 缺口

- 导入规划、不同主题的面板和复杂故事连续性未实测
  **影响**：不能以面板存在推断生成质量
  **进一步探讨**：用无私密角色草稿完成同一回合的输入、输出、保存和再打开

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型与流式结果如何选择并收尾？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

若没有明确 provider 和 model 或用户选择跟随默认，就读取宿主默认模型；无可解析选择时发错。服务依超时或断开取消，使用宿主 llm.stream，分别输出普通增量和思考增量，只有成功完成后才发送 done。客户端可中止当前流，但不能据此确认上游费用、已输出消息或供应商留存撤销。角色与世界信息会进入该次请求，采用前要明确模型和数据目标。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:208-219](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/routes.ts#L208-L219)

默认与显式路由的选择。

<details>
<summary>查看原文（12行）</summary>

```text
export function resolveModelTarget(
  ctx: Context,
  target: ModelTarget,
): { provider: string; model: string } | null {
  const explicit = target.provider !== undefined && target.model !== undefined
  if (!explicit || target.followDefault === true) {
    const current = ctx.agentDefaultModel.currentSelection()
    if (current === undefined) return null
    return { provider: current.provider, model: current.model }
  }
  return { provider: target.provider as string, model: target.model as string }
}
```

</details>

**依据 2 · 源码核查**：[src/routes.ts:342-379](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/routes.ts#L342-L379)

输入验证、流、取消与实际委派。

<details>
<summary>查看原文（38行）</summary>

```text
export async function handleChat(ctx: Context, req: IncomingMessage, res: ServerResponse, timeoutMs: number): Promise<void> {
  let body: ChatRequestBody
  try {
    body = chatBodySchema.parse(await readJson(req)) as ChatRequestBody
  } catch (error) {
    writeJson(res, 400, { error: error instanceof Error ? error.message : String(error) })
    return
  }
  const runId = `museai-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 10)}`
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(new Error('museai: 生成超时')), timeoutMs)
  const detached = req.socket
  const onClose = (): void => controller.abort(new Error('client disconnected'))
  detached.on('close', onClose)

  res.writeHead(200, {
    'content-type': 'application/x-ndjson; charset=utf-8',
    'cache-control': 'no-cache',
    'x-accel-buffering': 'no',
  })
  const emit = (event: ChatStreamEventWire): void => {
    res.write(`${JSON.stringify(event)}\n`)
  }

  emit({ event: 'start', runId })
  try {
    const options = await buildGenerateOptions(ctx, body, controller.signal)
    if (options === null) {
      emit({ event: 'error', runId, message: 'museai: 无法解析模型（未指定 provider/model 且 DSH 无默认模型）' })
      return
    }
    const assembler = new BlockAssembler()
    for await (const chunk of ctx.llm.stream(options)) {
      controller.signal.throwIfAborted()
      if (chunk.type === 'text-delta' && chunk.text.length > 0) {
        emit({ event: 'delta', runId, delta: chunk.text })
      } else if (chunk.type === 'reasoning-delta' && chunk.text.length > 0) {
        emit({ event: 'thinking_delta', runId, delta: chunk.text })
```

</details>

**依据 3 · 源码核查**：[src/routes.ts:383-408](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/routes.ts#L383-L408)

成功及中止错误输出。

<details>
<summary>查看原文（26行）</summary>

```text
    assertSuccessfulFinish(assembler.finish)
    const blocks = assembler.blocks()
    const text = blocks
      .filter((block): block is Extract<typeof block, { type: 'text' }> => block.type === 'text')
      .map((block) => block.text)
      .join(' ')
      .trim()
    const reasoning = blocks
      .filter((block): block is Extract<typeof block, { type: 'reasoning' }> => block.type === 'reasoning')
      .map((block) => block.text)
      .join(' ')
      .trim()
    emit({
      event: 'done',
      runId,
      text,
      reasoning,
    })
  } catch (error) {
    if (controller.signal.aborted || (error instanceof Error && error.name === 'AbortError')) {
      emit({ event: 'aborted', runId })
    } else {
      emit({ event: 'error', runId, message: error instanceof Error ? error.message : String(error) })
    }
  } finally {
    clearTimeout(timer)
```

</details>

**依据 4 · 源码核查**：[src/client/pages/Chat.tsx:531-547](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/client/pages/Chat.tsx#L531-L547)

角色上下文随实际模型消息传入。

<details>
<summary>查看原文（17行）</summary>

```text
  /** Run one streaming generation against `messageId`; abortable via the ref. */
  const startStream = async (messageId: string, modelMessages: WireMessage[]) => {
    const controller = new AbortController();
    abortControllerRef.current = controller;

    const request = buildModelRequest({
      system: effectiveSystemPrompt,
      messages: modelMessages,
      temperature: settings.agentConfigs?.partnerChat?.temperature ?? 0.3,
      maxTokens: settings.agentConfigs?.partnerChat?.maxOutputTokens ?? 32000,
      thinkingDepth: settings.agentConfigs?.partnerChat?.thinkingDepth ?? 'off',
    });

    try {
      await streamChat(request, (event) => {
        handleStreamEvent(event, messageId);
      }, controller.signal);
```

</details>

#### 缺口

- 外部模型货币、用途、留存、取消响应不明
  **影响**：功能确认不能用敏感故事和真实身份
  **进一步探讨**：用测试默认模型、已批准显式模型及不可用模型比较回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 启动成功是否保证角色、设置和会话在重启后仍在？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

宿主先创建可用的内存 facade，storageDomain 存在或晚到时尝试打开正式域，再批量把已存在的内存状态写进正式表。缺服务或打开失败会保留内存数据，只能说插件能继续工作，不能保证重启保留。浏览器对带本地键的存储有 best-effort 镜像，服务端不可达时读本地并可尝试迁移，但正常返回空包会直接返回 null；不同终端、同时写与已删除项不能依靠该路径证明一致。导出和复位应单独验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/domain.ts:303-315](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/domain.ts#L303-L315)

切换域前迁移内存快照。

<details>
<summary>查看原文（13行）</summary>

```text
  async upgrade(domain: Domain<typeof museaiDomainSpec>): Promise<void> {
    if (this.domainStore !== null) return
    const next = new DomainMuseaiStore(domain)
    const { storeBlobs, sessions } = this.memory.snapshot()
    for (const [key, blob] of storeBlobs) {
      await next.putStore(key, blob)
    }
    for (const [key, record] of sessions) {
      const parsed = parseSessionKey(key)
      if (parsed !== null) await next.putSession(parsed.kind, record)
    }
    this.domainStore = next
    this.memory = new MemoryMuseaiStore()
```

</details>

**依据 2 · 源码核查**：[src/domain.ts:327-366](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/domain.ts#L327-L366)

延迟加载、不持久化的回退。

<details>
<summary>查看原文（40行）</summary>

```text
export function createMuseaiStore(ctx: Context): MuseaiStore {
  const facade = new StoreFacade()
  let warned = false
  const warnFallback = (): void => {
    if (warned) return
    warned = true
    ctx.logger.warn('museai: storage domain facility absent — keeping the in-memory store (data is not persisted)')
  }
  // Immediate attempt: the facility may already be mounted.
  const existing = ctx.get('storageDomain')
  if (existing !== undefined) {
    void openInto(ctx, facade, existing, warnFallback)
  } else {
    warnFallback()
  }
  // Upgrade fiber: fires the moment the facility mounts (or right away when
  // it was already mounted above and the open failed — it retries once).
  ctx.inject(['storageDomain'], (scope: Context) => {
    void openInto(scope, facade, scope.storageDomain, warnFallback)
  })
  return facade
}

/** Open the domain through one facility and upgrade the facade on success. */
async function openInto(
  ctx: Context,
  facade: StoreFacade,
  facility: DomainFacility,
  warnFallback: () => void,
): Promise<void> {
  try {
    const domain = await facility.open(museaiDomainSpec)
    ctx.effect(() => () => { void domain.close() }, 'museai: domain lifecycle')
    await facade.upgrade(domain)
    ctx.logger.info('museai: opened storage domain "museai" (durable)')
  } catch (error) {
    warnFallback()
    ctx.logger.warn(
      'museai: failed to open storage domain (%s) — keeping the in-memory store (data is not persisted)',
      error instanceof Error ? error.message : String(error),
```

</details>

**依据 3 · 源码核查**：[src/client/syncStorage.ts:26-75](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/client/syncStorage.ts#L26-L75)

读服务、回退本地和双写，部分错误被吞掉。

<details>
<summary>查看原文（50行）</summary>

```text
export function createSyncStorage(name: string, localStorageKey?: string): StateStorage {
  return {
    getItem: async () => {
      try {
        const blob = await getStore(name)
        if (isMeaningful(blob)) {
          // Server holds data: mirror it locally (cheap) and return it.
          if (localStorageKey !== undefined) {
            try {
              localStorage.setItem(localStorageKey, JSON.stringify(blob))
            } catch {
              // Mirror is best-effort.
            }
          }
          return JSON.stringify(blob)
        }
        // An empty envelope (`{state:{}, version:0}`) is an absent store —
        // returning it would trip zustand's persist migration warning.
        return null
      } catch {
        // Server unreachable — fall through to the local mirror.
      }
      if (localStorageKey !== undefined) {
        const oldData = localStorage.getItem(localStorageKey)
        if (oldData !== null) {
          // Legacy data: migrate it into the server best-effort.
          try {
            const parsed = JSON.parse(oldData) as StoreBlobWire
            void putStore(name, parsed).catch(() => {})
          } catch {
            // Keep the local copy; server hydration is best-effort.
          }
          return oldData
        }
      }
      return null
    },
    setItem: async (_name, value) => {
      if (localStorageKey !== undefined) {
        try {
          localStorage.setItem(localStorageKey, value)
        } catch {
          // Quota/availability — the server write below is the authority.
        }
      }
      try {
        await putStore(name, JSON.parse(value) as StoreBlobWire)
      } catch {
        // Server unreachable: the local mirror keeps the session usable.
      }
```

</details>

#### 缺口

- 真实重启、并发窗口和删除同步未运行
  **影响**：不能视一次保存提示为持久验收
  **进一步探讨**：用无隐私样例验证重启、断网恢复、角色卡导出和配置复位

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断专用角色流水值得从手写提示迁移？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先用可丢弃 profile 保存一份角色卡和一轮故事，确认生成使用认可模型，重启后能重新打开并独立导出。首次要整理角色素材、宿主与模型；持续有生成轮和可能的摘要用量、存储及人工调整，未知失败要核对服务端、浏览器镜像与数据版本。材料不敏感且失败可以回退时才值得试用。可加入可见的持久化状态和显式冲突提示，用重启与离线重连对照没有提示时的丢失判断；若无法降低误判或操作繁琐，则继续使用可导出的手工卡片。

#### 证据与依据

**依据 1 · 源码核查**：[src/domain.ts:327-366](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/domain.ts#L327-L366)

持久模式具有明确不同状态。

<details>
<summary>查看原文（40行）</summary>

```text
export function createMuseaiStore(ctx: Context): MuseaiStore {
  const facade = new StoreFacade()
  let warned = false
  const warnFallback = (): void => {
    if (warned) return
    warned = true
    ctx.logger.warn('museai: storage domain facility absent — keeping the in-memory store (data is not persisted)')
  }
  // Immediate attempt: the facility may already be mounted.
  const existing = ctx.get('storageDomain')
  if (existing !== undefined) {
    void openInto(ctx, facade, existing, warnFallback)
  } else {
    warnFallback()
  }
  // Upgrade fiber: fires the moment the facility mounts (or right away when
  // it was already mounted above and the open failed — it retries once).
  ctx.inject(['storageDomain'], (scope: Context) => {
    void openInto(scope, facade, scope.storageDomain, warnFallback)
  })
  return facade
}

/** Open the domain through one facility and upgrade the facade on success. */
async function openInto(
  ctx: Context,
  facade: StoreFacade,
  facility: DomainFacility,
  warnFallback: () => void,
): Promise<void> {
  try {
    const domain = await facility.open(museaiDomainSpec)
    ctx.effect(() => () => { void domain.close() }, 'museai: domain lifecycle')
    await facade.upgrade(domain)
    ctx.logger.info('museai: opened storage domain "museai" (durable)')
  } catch (error) {
    warnFallback()
    ctx.logger.warn(
      'museai: failed to open storage domain (%s) — keeping the in-memory store (data is not persisted)',
      error instanceof Error ? error.message : String(error),
```

</details>

**依据 2 · 源码核查**：[src/client/syncStorage.ts:26-75](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/src/client/syncStorage.ts#L26-L75)

浏览器与服务端数据的可观测边界。

<details>
<summary>查看原文（50行）</summary>

```text
export function createSyncStorage(name: string, localStorageKey?: string): StateStorage {
  return {
    getItem: async () => {
      try {
        const blob = await getStore(name)
        if (isMeaningful(blob)) {
          // Server holds data: mirror it locally (cheap) and return it.
          if (localStorageKey !== undefined) {
            try {
              localStorage.setItem(localStorageKey, JSON.stringify(blob))
            } catch {
              // Mirror is best-effort.
            }
          }
          return JSON.stringify(blob)
        }
        // An empty envelope (`{state:{}, version:0}`) is an absent store —
        // returning it would trip zustand's persist migration warning.
        return null
      } catch {
        // Server unreachable — fall through to the local mirror.
      }
      if (localStorageKey !== undefined) {
        const oldData = localStorage.getItem(localStorageKey)
        if (oldData !== null) {
          // Legacy data: migrate it into the server best-effort.
          try {
            const parsed = JSON.parse(oldData) as StoreBlobWire
            void putStore(name, parsed).catch(() => {})
          } catch {
            // Keep the local copy; server hydration is best-effort.
          }
          return oldData
        }
      }
      return null
    },
    setItem: async (_name, value) => {
      if (localStorageKey !== undefined) {
        try {
          localStorage.setItem(localStorageKey, value)
        } catch {
          // Quota/availability — the server write below is the authority.
        }
      }
      try {
        await putStore(name, JSON.parse(value) as StoreBlobWire)
      } catch {
        // Server unreachable: the local mirror keeps the session usable.
      }
```

</details>

**依据 3 · 作者声明**：[README.md:10-17](https://github.com/yejiming/dsh-museai-tavern/blob/caec6f9fc6e608e3c80befed1e81cfa15c9f910a/README.md#L10-L17)

作者描述导出及会话存放。

```text

- **MuseAI 会话视图标签**：注册于 `conversation.view` 插槽（order 15，位于「轨迹」order 10 右侧），点击后整个会话面板渲染 MuseAI 视图；标签内五页导航（背景/聊天/冒险/羁绊/设置）。
- **背景页**（不含 AI 智能提取世界书/角色卡）：世界书 / 角色卡手动管理（自定义字段、按世界书分组的角色卡目录）、JSON 导入导出、MuseAI / SillyTavern 双格式导出与 SillyTavern 转换预览、文风预设、记忆 AI 浓缩、删除世界书（仅删/连带删）。
- **聊天页**：伴侣对谈。绑定世界书 + 角色卡，流式对话（Markdown + Thinking 折叠 + 停止生成）、会话历史/标题编辑、文风预设、封存记忆、上下文用量圆环。
- **冒险页**：文字冒险 / GM 跑团。世界书 + 多角色卡选择（勾选世界书自动带出角色卡）、动态角色加载、三种输入模式、流式故事 + `[[TOOL]]` 特殊气泡 + `<choices>` 候选选项、多角色卡封存记忆、会话保存。
- **羁绊页**：角色关系概览、羁绊时间线、关联的聊天/冒险会话展示。
- **设置页**：全部系统提示词（逐字复制 MuseAI 默认值，可编辑/重置）与 Agent 采样参数（temperature / maxOutputTokens / maxContextTokens / thinkingDepth 等）；**模型区域为「DSH 模型选择」**：跟随 DSH 默认模型，或从 DSH 已配置的 provider/model 目录中挑选，无任何 baseUrl / API Key / 连接测试。
- **持久化**：数据（世界书、角色卡、会话、设置、风格预设）经插件服务端存储域落盘 `$DSH_HOME/storages/museai.json`（storage-domain json backend），浏览器 localStorage 仅作离线镜像；重启不丢。
```

#### 缺口

- 创作质量、模型用量与恢复成本未知
  **影响**：不能以工具声明替代创作收益
  **进一步探讨**：对照一段普通会话和同输入的 MuseAI 继续写作，再核对持久结果

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
