# DSH Portable Tavern

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[b1b319b](https://github.com/XCNXNXNX/dsh-portable-tavern/tree/b1b319b60680f8d16acd3499775b57ded8096304)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XCNXNXNX/dsh-portable-tavern) [![npm 30d 791](https://img.shields.io/static/v1?label=npm+30d&message=791&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-portable-tavern) [![最新发布 2026-10-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-portable-tavern)
<!-- END META -->

> **功能**：同一 Web 入口组合角色卡、世界书和模型聊天。

> **亮点**：同一 Web 入口组合角色卡、世界书和模型聊天。 [Q01](#research-q01)

> **主要限制**：代理身份边界及失败回执未测。[Q02](#research-q02)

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
  - [Q01 · 角色卡和试聊接入什么能力？](#detail-section-11)
  - [Q02 · 模型输出、主机限定和错误怎样处理？](#detail-section-12)
  - [Q03 · 如何判断是否值得把制作和试聊放一起？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 中制作虚构角色卡和试聊的创作者

用独立角色卡编辑器和模型聊天。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 创作空间 | 生成和试用人物设定 | 需 Web 与允许的模型路径 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 和可用模型 | 必需 | 接入能力 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 以同一张虚构角色卡对照 | 核实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 宿主已有资源 | 配置、运行和复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用途 | 源码有对应链路 | 实际收益未测 |

> **思考**：代理身份边界及失败回执未测。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一 Web 入口组合角色卡、世界书和模型聊天。 [Q01](#research-q01)

角色生成入口先通过信任与方法检查再读请求体。检查使用 socket 来源、HTTP Host 和浏览器同源标记，拦截返回 403，方法不符返回 405。网关或代理部署仍需验证实际用户身份边界。角色生成校验设定结构；提供可用的自定义模型配置时，宿主向所选 HTTP(S) 服务发送系统提示和角色上下文。出网超时、网络失败、上游非成功响应与空回复形成不同错误，生成路由以 500 返回可读原因。没有走自定义分支时使用宿主模型。卸载逐个撤掉插件路由。

<a id="detail-section-5"></a>

### 1.4 主要限制

代理身份边界及失败回执未测。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

遇模型接入、内容外发或角色卡往返不符合预期，就回原编辑器。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、src/llm.ts、src/routes.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：对照同一角色设定的编辑、试聊和导入导出，记录格式丢失、人工修改和实际请求数。先用虚构无敏感资料。发现文件、渲染或模型范围不清晰时撤掉临时 Web 扩展。

**分析版本**

- **仓库**：[XCNXNXNX/dsh-portable-tavern](https://github.com/XCNXNXNX/dsh-portable-tavern)
- **版本号**：0.4.1（[固定提交 b1b319b](https://github.com/XCNXNXNX/dsh-portable-tavern/tree/b1b319b60680f8d16acd3499775b57ded8096304)）
- **版本日期**：2026-10-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较两种工作流的实际模型用量及返工。[Q03](#research-q03)

对照同一角色设定的编辑、试聊和导入导出，记录格式丢失、人工修改和实际请求数。先用虚构无敏感资料。发现文件、渲染或模型范围不清晰时撤掉临时 Web 扩展。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 5 | 1070 | 887 | 125 | — |
| .md | source | 4 | 324 | — | — | 4322 |
| .js | source | 2 | 13138 | 12477 | 1310 | — |
| .mts | source | 4 | 483 | 399 | 39 | — |
| .ts | source | 27 | 12795 | 9939 | 2208 | — |
| .tsx | source | 7 | 4783 | 3592 | 908 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/XCNXNXNX/dsh-portable-tavern/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH Portable Tavern的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 角色卡和试聊接入什么能力？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Web 插件将角色卡、世界书和试聊组织到同一宿主界面，生成调用宿主模型或用户显式选择的服务。角色创作者可减少切换编辑器和会话，但模型创作内容仍须核对角色设定。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1-17](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/index.ts#L1-L17)

路由家族和宿主模型接口。

<details>
<summary>查看原文（17行）</summary>

```text
/**
 * dsh-portable-tavern - host half. Registers the /api/dsh-portable-tavern
 * route family (generate / worldbook / models / chat), each backed by the
 * official `llm` service. The browser half (./client) renders the portable
 * tavern panel and calls these routes. Built on the official NPM SDK only.
 */

import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-host-webserver'
import type {} from '@deepseek-ai/dsh-llm'
import { makeRoutes } from './routes.ts'

/** Stable cordis plugin name. */
export const name = 'portable-tavern'

/** Services required before the routes can mount. */
export const inject = ['webServer', 'llm']
```

</details>

**依据 2 · 源码核查**：[src/llm.ts:334-358](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/llm.ts#L334-L358)

规格和世界书的提示构造。

<details>
<summary>查看原文（25行）</summary>

```text
export function buildPrompt(spec: TavernSpec): string {
  const person = spec.dialogue.person === 'third' ? '第三人称' : '第一人称'
  const scene = (spec.scenario.scene || spec.scenario.sceneTemplate) || '由你根据角色背景设计一个自然的开场场景'
  return [
    '请根据下面的角色设定，撰写一张完整的 SillyTavern 角色卡。',
    '',
    '【角色设定】',
    describeSpec(spec),
    '',
    '【输出方式】',
    '请调用 emit_card 工具，把完整的角色卡数据作为该工具的 JSON 参数返回，不要输出任何其他文字。',
    '若无法调用工具，则只输出一个合法的 JSON 对象（不要 Markdown 代码块、不要任何解释），字段如下：',
    'name（角色名称）、description（角色描述，整合外貌/出身/经历/世界观，使用 {{char}} 指代角色、{{user}} 指代用户）、personality（性格描述）、scenario（初始场景，设定为：' + scene + '）、first_mes（首条问候语，用' + person + '）、mes_example（2-3 段示例对话，每段用单独一行 <START> 分隔）、creator_notes（创作者备注）、system_prompt（系统级行为指令，使用 {{char}}/{{user}} 占位符）、alternate_greetings（2 条替代问候语的字符串数组）、tags（3-6 个标签的字符串数组）。',
    '',
    '要求：内容精炼，description 控制在 600-1000 token 量级。全部用中文撰写（角色名与专有名词可保留原文）。',
  ].join('\n')
}

export function buildWorldbookPrompt(spec: TavernSpec, card: CharCard | null): string {
  const d = card?.data
  let source: string
  if (d && (d.name || d.description || d.personality || d.scenario)) {
    const L: string[] = []
    if (d.name) L.push('角色名称：' + d.name)
    if (d.description) L.push('角色描述：' + d.description)
```

</details>

#### 缺口

- 导入导出兼容与内容准确率未知
  **影响**：角色卡下游可能丢字段
  **进一步探讨**：用已有虚构样本做生成和导出导入往返

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型输出、主机限定和错误怎样处理？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

角色生成入口先通过信任与方法检查再读请求体。检查使用 socket 来源、HTTP Host 和浏览器同源标记，拦截返回 403，方法不符返回 405。网关或代理部署仍需验证实际用户身份边界。角色生成校验设定结构；提供可用的自定义模型配置时，宿主向所选 HTTP(S) 服务发送系统提示和角色上下文。出网超时、网络失败、上游非成功响应与空回复形成不同错误，生成路由以 500 返回可读原因。没有走自定义分支时使用宿主模型。卸载逐个撤掉插件路由。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:270-285](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/routes.ts#L270-L285)

请求体大小和解析检查。

<details>
<summary>查看原文（16行）</summary>

```text
/** Read a JSON request body (undefined when too large or unparseable). */
async function readJsonBody(req: IncomingMessage, maxBytes = MAX_JSON_BODY_BYTES): Promise<Record<string, unknown> | undefined> {
  const chunks: Buffer[] = []
  let size = 0
  for await (const chunk of req) {
    const buffer = chunk as Buffer
    size += buffer.length
    if (size > maxBytes) return undefined
    chunks.push(buffer)
  }
  try {
    const parsed: unknown = JSON.parse(Buffer.concat(chunks).toString('utf8'))
    return typeof parsed === 'object' && parsed !== null ? parsed as Record<string, unknown> : undefined
  } catch {
    return undefined
  }
```

</details>

**依据 2 · 源码核查**：[src/llm.ts:216-239](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/llm.ts#L216-L239)

宿主模型流及结果收集。

<details>
<summary>查看原文（24行）</summary>

```text
export async function streamCompletion(
  ctx: Context,
  options: GenerateOptions,
): Promise<{ text: string; toolCalls: { name: string; arguments: string }[]; finishKind?: string }> {
  let text = ''
  let finishKind: string | undefined
  const toolCalls: { name: string; arguments: string }[] = []
  const chunks = ctx.llm.stream(options)
  for await (const c of chunks) {
    if (c.type === 'text-delta') text += c.text
    else if (c.type === 'block-end' && c.block.type === 'tool-call') {
      toolCalls.push({ name: c.block.name, arguments: c.block.arguments })
    } else if (c.type === 'finish') {
      const r = c.reason
      finishKind = r.kind
      if (r.kind === 'error' || r.kind === 'aborted') {
        throw new Error(r.failure?.message ?? 'generation interrupted')
      }
    }
  }
  return { text: text.trim(), toolCalls, finishKind }
}

/** Stream one call and return only the visible text. */
```

</details>

**依据 3 · 源码核查**：[src/index.ts:23-29](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/index.ts#L23-L29)

注册并逐个卸载路由。

```text
export function apply(ctx: Context): void {
  const routes = makeRoutes(ctx)
  ctx.effect(
    () => {
      const disposers = routes.map((route) => ctx.webServer.register(route))
      return () => { for (const dispose of disposers) dispose() }
    },
```

**依据 4 · 源码核查**：[src/routes.ts:244-256](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/routes.ts#L244-L256)

入口检查连接来源、Host 与同源标记。

<details>
<summary>查看原文（13行）</summary>

```text
/** Loopback literal check plus browser same-origin markers. */
function isLoopbackRequest(request: IncomingMessage): boolean {
  const address = request.socket.remoteAddress
  if (address !== '127.0.0.1' && address !== '::1' && address !== '::ffff:127.0.0.1') return false
  const host = request.headers.host
  if (typeof host !== 'string') return false
  let hostUrl: URL
  try { hostUrl = new URL('http://' + host) } catch { return false }
  if (hostUrl.hostname !== '127.0.0.1' && hostUrl.hostname !== 'localhost' && hostUrl.hostname !== '[::1]') return false
  if (request.headers['sec-fetch-site'] === 'cross-site') return false
  const origin = request.headers.origin
  if (origin === undefined) return true
  try { return new URL(origin).host === hostUrl.host } catch { return false }
```

</details>

**依据 5 · 源码核查**：[src/routes.ts:311-346](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/routes.ts#L311-L346)

生成路由先调用 guard，再校验和调用模型，异常走 HTTP 错误回执。

<details>
<summary>查看原文（36行）</summary>

```text
export function makeRoutes(ctx: Context): WebRoute[] {
  /** Guard helper: fence + method check. */
  const guard = (req: IncomingMessage, res: ServerResponse, method: string): boolean => {
    if (!isLoopbackRequest(req)) {
      writeError(res, 403, 'forbidden: loopback-only')
      return false
    }
    if (req.method !== method) {
      writeError(res, 405, 'method not allowed: ' + (req.method ?? ''))
      return false
    }
    return true
  }

  const routes: WebRoute[] = [
    {
      kind: 'exact',
      path: TAVERN_API.generate,
      handler: async (req, res) => {
        if (!guard(req, res, 'POST')) return
        const body = await readJsonBody(req)
        if (body === undefined) {
          writeError(res, 400, 'invalid JSON body')
          return
        }
        if (!looksLikeSpec(body.spec)) {
          writeError(res, 400, 'spec 缺少必需的设定分组（basic/appearance/personality/background/dialogue/scenario）')
          return
        }
        const spec = body.spec as TavernSpec
        const version = body.version === 'v3' ? 'v3' : 'v2'
        try {
          const { card, rawText, fallback } = await generateCard(ctx, spec, version, readCustom(body), readSampling(body))
          writeJson(res, 200, { card, rawText, fallback })
        } catch (error) {
          writeError(res, 500, error instanceof Error ? error.message : String(error))
```

</details>

**依据 6 · 源码核查**：[src/llm.ts:521-532](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/llm.ts#L521-L532)

生成选择自定义模型并构造发送内容。

<details>
<summary>查看原文（12行）</summary>

```text
export async function generateCard(ctx: Context, spec: TavernSpec, version: string, custom?: LlmCustom, sampling?: TemperaturePolicy): Promise<{ card: CharCard; rawText: string; fallback: boolean }> {
  const prompt = buildPrompt(spec)
  let result: CompletionResult
  if (customReady(custom)) {
    // Custom endpoint: plain-JSON contract (buildPrompt already instructs it).
    result = await customWithPolicy(custom, { system: SYSTEM, messages: [{ role: 'user', content: prompt }], temperature: 0.85, maxTokens: 3200 }, sampling)
    let data = parseResult(result)
    if (data === null) {
      const retryPrompt = prompt + '\n\n【再次强调】请只输出一个合法的 JSON 对象本身，不要任何解释、不要 Markdown 代码块；字符串里的换行必须用 \\n 转义。'
      result = await customWithPolicy(custom, { system: SYSTEM, messages: [{ role: 'user', content: retryPrompt }], temperature: 0.3, maxTokens: 3200 }, sampling)
      data = parseResult(result)
    }
```

</details>

**依据 7 · 源码核查**：[src/llm.ts:59-90](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/llm.ts#L59-L90)

自定义模型有实际网络请求、超时和上游失败分支。

<details>
<summary>查看原文（32行）</summary>

```text
  if (options.temperature !== undefined) body.temperature = options.temperature
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(), 180_000)
  let response: Response
  try {
    response = await fetch(url, {
      method: 'POST',
      headers: { 'content-type': 'application/json', authorization: `Bearer ${custom.apiKey}` },
      body: JSON.stringify(body),
      signal: controller.signal,
    })
  } catch (error) {
    const reason = error instanceof Error && error.name === 'AbortError' ? '请求超时' : '网络错误或接口不可达'
    throw new Error('自定义模型调用失败：' + reason)
  } finally {
    clearTimeout(timer)
  }
  if (!response.ok) {
    // Redact: never echo the request body (it contains no key, but stay strict)
    // and cap the upstream text so a chatty gateway can't spam the UI.
    let detail = ''
    try {
      const errBody = await response.text()
      detail = errBody.slice(0, 300)
    } catch { /* ignore */ }
    throw new Error(`自定义模型返回 HTTP ${response.status}${detail ? '：' + detail : ''}`)
  }
  const data = (await response.json()) as {
    choices?: { message?: { content?: string } }[]
  }
  const text = (data.choices?.[0]?.message?.content ?? '').trim()
  if (text === '') throw new Error('自定义模型返回了空回复')
```

</details>

#### 缺口

- 部署中的代理认证与外部模型实际发送未验证
  **影响**：入口限制与所选模型的数据处理分别约束结果
  **进一步探讨**：在本地授权演练核拒绝回执，并用模拟模型记录发送字段、超时及空响应

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何判断是否值得把制作和试聊放一起？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

对照同一角色设定的编辑、试聊和导入导出，记录格式丢失、人工修改和实际请求数。先用虚构无敏感资料。发现文件、渲染或模型范围不清晰时撤掉临时 Web 扩展。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:23-29](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/index.ts#L23-L29)

独立路由挂载和撤回。

```text
export function apply(ctx: Context): void {
  const routes = makeRoutes(ctx)
  ctx.effect(
    () => {
      const disposers = routes.map((route) => ctx.webServer.register(route))
      return () => { for (const dispose of disposers) dispose() }
    },
```

**依据 2 · 源码核查**：[src/llm.ts:352-371](https://github.com/XCNXNXNX/dsh-portable-tavern/blob/b1b319b60680f8d16acd3499775b57ded8096304/src/llm.ts#L352-L371)

世界书所使用的设定。

<details>
<summary>查看原文（20行）</summary>

```text
export function buildWorldbookPrompt(spec: TavernSpec, card: CharCard | null): string {
  const d = card?.data
  let source: string
  if (d && (d.name || d.description || d.personality || d.scenario)) {
    const L: string[] = []
    if (d.name) L.push('角色名称：' + d.name)
    if (d.description) L.push('角色描述：' + d.description)
    if (d.personality) L.push('性格：' + d.personality)
    if (d.scenario) L.push('场景：' + d.scenario)
    source = L.join('\n')
  } else {
    source = describeSpec(spec)
  }
  return [
    '请根据下面的角色信息，为 SillyTavern 生成一组配套的 World Book（世界书）条目。',
    '',
    '【角色信息】',
    source,
    '',
    '【输出格式】',
```

</details>

#### 缺口

- 生成成本和复用质量未知
  **影响**：重复生成可能增加编辑人时
  **进一步探讨**：比较两种工作流的实际模型用量及返工

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
