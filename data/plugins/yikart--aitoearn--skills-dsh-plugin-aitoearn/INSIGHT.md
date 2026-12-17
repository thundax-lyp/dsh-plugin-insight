# AiToEarn

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[86c5dbc](https://github.com/yikart/AiToEarn/tree/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn)

<!-- BEGIN META -->
[![GitHub ★ 29,685](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29%2C685&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yikart/AiToEarn)
<!-- END META -->

> **功能**：在 DSH 中提供图文和短视频创作指引，连接 AiToEarn 查询发布渠道并发起分发。

> **亮点**：把内容操作指南和动态发现的工具放进同一会话，编辑可以边起草边查渠道。与手工维护工具清单相比，登录变化后可重新获取站点提供的工具和参数，实际分发仍依赖服务端。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：工具显示就绪时，编辑究竟能确认什么？任务模式可能阻止执行，平台列表也只证明站点列出这些平台。即使拿到发布流程编号，入队失败的记录仍可能退回等待。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 谁需要在 DSH 核对渠道，相比网页和直接连接多了什么？](#detail-section-11)
  - [Q02 · 从选站到工具执行如何传递授权和结果？](#detail-section-12)
  - [Q03 · 工具换代能否保证可用，如何改进？](#detail-section-13)
  - [Q04 · 从平台列表到逐渠道发布终态还差什么？](#detail-section-14)
  - [Q05 · 一次合格核对的成本与退出条件是什么？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：编辑在起草跨平台内容前，可以先在 DSH 核对所选站点列出的发布渠道。[Q01](#research-q01)

偶尔查一次平台可直接打开网页。已有支持授权续期和工具发现的客户端，也能绕开该子包完成远程请求。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 内容技能 | 引导编辑核对平台与任务状态 | 指引本身不能确认发布结果 |
| 远程工具 | 在会话内调用站点能力 | 依赖授权和工具发现，不支持强制任务模式 |
| 登录同步 | 更新可见工具 | 凭据文件时间变化触发，替换可能失败 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node.js ≥20 和提供 skills、tools 的 DSH | 启动必需 | 加载子包并注入服务 | 版本兼容性无保证 |
| 站点连接和对应 OAuth 授权 | 业务查询必需 | 获取可调用工具 | 可能只见连接提示 |
| 平台匹配的渠道账号 | 实际发布必需 | 通过服务端校验 | 创建任务可能失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员按市场说明启用插件并选择站点 | 检查实际地址与目标一致 |
| 加载 | 编辑完成对应站点授权并新开会话 | 检查是否发现渠道查询工具 |
| 查询 | 编辑请求列出可用发布渠道 | 区分空列表、调用失败和字段缺失 |
| 验收 | 编辑对照站点页面检查平台与能力 | 不一致时停止，不推断账号状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主和站点资源 | 安装、选站及授权 | 费率和耗时未知 |
| 持续使用 | 模型与接口调用 | 复核平台字段 | 未测每次消耗，媒体探测另计 |
| 失败恢复 | 重连和重复查询 | 核查授权及工具清单 | 恢复频率未知 |
| 退出 | 站点服务费用需另核 | 清理本地依赖并检查授权 | 远端撤权未验收 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 渠道预检 | 后端列举注册平台 | 在线返回与页面一致性 |
| 分发跟踪 | 任务记录可按流程查找 | 平台最终送达及总耗时 |

> **思考**：工具显示就绪时，编辑究竟能确认什么？任务模式可能阻止执行，平台列表也只证明站点列出这些平台。即使拿到发布流程编号，入队失败的记录仍可能退回等待。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把内容操作指南和动态发现的工具放进同一会话，编辑可以边起草边查渠道。与手工维护工具清单相比，登录变化后可重新获取站点提供的工具和参数，实际分发仍依赖服务端。[Q01](#research-q01) [Q02](#research-q02)

列表先检查重名再替换，能避免直接装入重复定义。但旧注册在新批次完成前已撤销，单个工具注册异常会影响整组，恢复时应区分发现失败和替换失败。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具显示就绪时，编辑究竟能确认什么？任务模式可能阻止执行，平台列表也只证明站点列出这些平台。即使拿到发布流程编号，入队失败的记录仍可能退回等待。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅试用只读查询。新开会话后分别记录站点、授权和查询结果，再与页面逐项比对。空列表不作账号判断，失败时停在查询阶段。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持技能注册、远端查询接线和失败分支判断。限次恢复方案属于待验证设想。

- 已检查：作者 README、包清单、源码路径 skills/dsh-plugin-aitoearn/README.md、skills/dsh-plugin-aitoearn/package.json、skills/dsh-plugin-aitoearn/cordis.patch.yml、skills/dsh-plugin-aitoearn/lib/index.js、skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-connector.md、skills/dsh-plugin-aitoearn/lib/oauth.js、skills/dsh-plugin-aitoearn/lib/mcp.js、skills/dsh-plugin-aitoearn/lib/tool-bridge.js、project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts、project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts、skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md 及固定范围 inventory；组件：skills/dsh-plugin-aitoearn。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽查子包和同仓渠道服务，未核实线上部署与市场安装包是否一致，未发起登录、查询或发布。
- 下一步：在隔离宿主模拟一次性注册失败，对比当前行为和一次重试的恢复时间，检查是否残留旧权限或新增重复工具。

**分析版本**

- **仓库**：[yikart/AiToEarn](https://github.com/yikart/AiToEarn)
- **版本号**：0.1.1（[固定提交 86c5dbc](https://github.com/yikart/AiToEarn/tree/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b)）
- **版本日期**：2026-12-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验在注册中断时重新发现工具并限次重试，减少编辑反复登录的需要。若服务持续拒绝或旧权限残留，应停止重试并显式提示人工核对。[Q03](#research-q03)

在隔离宿主模拟一次性注册失败，对比当前行为和一次重试的恢复时间，检查是否残留旧权限或新增重复工具。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 1130 | 961 | 81 | — |
| .md | source | 49 | 6414 | — | — | 105517 |
| .mjs | source | 1 | 168 | 135 | 21 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：运营人员能否凭当前站点的查询结果决定是否继续发布？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁需要在 DSH 核对渠道，相比网页和直接连接多了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

在 DSH 反复准备跨平台样稿的编辑，需要先知道当前站点支持哪些平台，以免按无法使用的渠道制作素材。合格的预检应能指出所选站点、返回的平台和发布能力，分开说明查询失败与有效空列表。单次查看用网页即可，已有能续期并列工具的客户端也能直接查询。子包把同一套操作指引和按授权发现的工具放进宿主，让编辑能在起草时发起核对。内容生成与分发仍由上游提供，技能加载成功只说明读得到指引。

#### 证据与依据

**依据 1 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:1-7](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/README.md#L1-L7)

作者定位为跨平台内容运营，要求选站和授权。

```text
# Aitoearn — DeepSeek Harness 插件

自媒体运营增长变现专家。帮你生成文案/图文/短视频，一键分发抖音、快手、小红书、公众号、bilibili、Facebook、TikTok 等海内外平台，覆盖从内容创作、内容发布到内容变现全链路。

## 从 dsh-market 安装

在 [dsh-market](https://dshmarket.com/browse/) 搜索 `aitoearn` 并安装。若客户端尚未显示插件市场，先在「插件 → 添加插件」搜索、安装并启用 `dshmarket`。安装后选择中国版或国际版，完成下方的 OAuth 授权。
```

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/package.json:41-47](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/package.json#L41-L47)

包声明加载补丁。

```text
  "dsh": {
    "bundle": {
      "patch": [
        "./cordis.patch.yml"
      ]
    }
  }
```

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/cordis.patch.yml:4-9](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/cordis.patch.yml#L4-L9)

补丁将插件和默认站点交给宿主。

```text
- insert:
    - id: dsh-plugin-aitoearn
      name: dsh-plugin-aitoearn
      config:
        serverName: aitoearn
        site: cn
```

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:170-183](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/index.js#L170-L183)

技能提供方在建立连接前注册。

<details>
<summary>查看原文（14行）</summary>

```text
const inject = ['skills', 'tools']

/** 注册技能提供方，并建立 OAuth 鉴权的 MCP 连接。 */
async function apply(ctx, config) {
  ctx.skills.registerProvider(() => provider)
  const resolved = resolveConfig(config)
  if (!resolved.url) {
    const log = ctx.logger?.warn
    if (typeof log === 'function') {
      log.call(ctx.logger, `aitoearn: 尚未连接国内站。运行 ${LOGIN_COMMAND} ，在 https://aitoearn.cn 完成授权。`)
    }
    return
  }
  await startMcp(ctx, resolved)
```

</details>

**依据 5 · 作者声明**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-connector.md:106-109](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-connector.md#L106-L109)

指南明确列出查询标准和空列表含义。

```text
- 完成授权后，在新会话通过所选站点的连接发现并调用只读工具 `list_channel_platforms`，按返回结果列出平台及发布能力。分别报告安装、连接、授权和查询状态。
- 若连接列表为空、找不到条目、URL 为空或全为空白，提示用户按上文手动配置，给出所选站点的名称和完整地址。配置不可读时标为未验证。
- 工具发现返回零项时说明“AiToEarn MCP 未返回可用工具”；只缺渠道查询工具时指出缺少的工具。核对站点、启用状态和授权后刷新。查询报错、无响应或缺少预期数据时标明“发布渠道未验证”。
- 渠道查询成功但列表为空，说明该站点本次未返回平台。其他业务查询成功返回空列表时说明具体哪项为空；平台列表不能用于推断已绑定账号数量。
```

#### 缺口

- 缺少同一编辑反复切换页面的耗时记录。
  **影响**：无法判断单次查询以外的需求强度。
  **进一步探讨**：对比同一批选题在网页和对话内完成预检的操作次数。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 从选站到工具执行如何传递授权和结果？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

先核对实际地址。配置或环境提供的 URL 优先于站点推导值，而登录提示沿用站点名，两者可能不一致。客户端按地址读授权记录，接近过期会尝试续期。遇到 401 或 403 仅在强制刷新取到令牌后重发一次，仍拒绝就报错，换站不能沿用原站授权。工具列表按游标收集，重复游标中止。注册后的执行器对要求任务模式的工具直接拒绝，其余将参数发往远端并把业务错误转成异常。即便得到结构化字段，输出渲染仍提取 content 文本，若只见占位提示，应查原始结果，不能按空平台列表验收。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:85-107](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/index.js#L85-L107)

实际连接和令牌提供器共用地址，提示另取站点。

<details>
<summary>查看原文（23行）</summary>

```text
function resolveConfig(config) {
  const raw = config && typeof config === 'object' ? config : {}
  const explicitUrl = String(raw.url || process.env.AITOEARN_MCP_URL || '').trim()
  const configuredSite = String(raw.site || process.env.AITOEARN_SITE || 'cn').trim().toLowerCase()
  const site = SITES[configuredSite] ? configuredSite : 'cn'
  return {
    url: explicitUrl || `${SITES[site]}${DEFAULT_MCP_PATH}`,
    serverName: String(raw.serverName || 'aitoearn'),
    site,
  }
}

async function startMcp(ctx, { url, serverName, site }) {
  const log = (level, message) => {
    const fn = ctx.logger?.[level]
    if (typeof fn === 'function') fn.call(ctx.logger, message)
  }
  const loginHint = `${LOGIN_COMMAND} --site ${site}`

  const client = new McpHttpClient({
    url,
    serverName,
    tokenProvider: createTokenProvider(url),
```

</details>

**依据 2 · 作者声明**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-connector.md:88-88](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-connector.md#L88-L88)

两站授权独立。

```text
- 缺少个别工具时先核对站点和已发现的工具；401 时按状态重新授权，403 时检查权限。中国版用 aitoearn.cn 账号，国际版加 `--site ai` 后用 aitoearn.ai 账号。两个版本的授权不能混用。
```

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:343-357](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/oauth.js#L343-L357)

按地址查找记录，非强制续期异常可退回原值。

<details>
<summary>查看原文（15行）</summary>

```text
export async function getAccessToken(url, { forceRefresh = false } = {}) {
  const record = readRecord(url)
  if (!record?.accessToken && !record?.refreshToken) return null

  const expiring = forceRefresh
    || !record.accessToken
    || (record.expiresAt > 0 && record.expiresAt - REFRESH_SKEW_MS <= Date.now())
  if (!expiring) return record.accessToken

  try {
    const refreshed = await refreshRecord(url, record)
    if (refreshed) return refreshed.accessToken
  } catch {
    if (!forceRefresh) return record.accessToken
  }
```

</details>

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/mcp.js:117-128](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/mcp.js#L117-L128)

鉴权重发有次数及令牌条件。

<details>
<summary>查看原文（12行）</summary>

```text
    if (res.status === 401 || res.status === 403) {
      const refreshed = await this.tokenProvider.get(true)
      if (refreshed.token) {
        ;({ res, text } = await this.#post(payload, { signal }))
      }
      if (res.status === 401 || res.status === 403) {
        throw new McpAuthError(
          'AiToEarn 拒绝了鉴权（HTTP ' + res.status + '）。请完成 OAuth 授权：' +
            `node "${LOGIN_SCRIPT}" login`,
          { cause: new Error(text.slice(0, 300)) },
        )
      }
```

</details>

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/mcp.js:172-195](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/mcp.js#L172-L195)

列表分页和调用请求分别实现。

<details>
<summary>查看原文（24行）</summary>

```text
  async listTools() {
    const tools = []
    const cursors = new Set()
    let cursor
    do {
      const result = await this.request('tools/list', cursor === undefined ? {} : { cursor })
      if (!Array.isArray(result?.tools)) {
        throw new McpRequestError('AiToEarn MCP 返回的 tools/list 格式不正确')
      }
      tools.push(...result.tools)
      cursor = result.nextCursor
      if (cursor) {
        if (typeof cursor !== 'string' || cursors.has(cursor)) {
          throw new McpRequestError('AiToEarn MCP 返回的分页游标无效或重复')
        }
        cursors.add(cursor)
      }
    } while (cursor)
    return tools
  }

  callTool(name, args, { signal } = {}) {
    return this.request('tools/call', { name, arguments: args }, { signal })
  }
```

</details>

**依据 6 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:55-76](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L55-L76)

渲染取文本，执行保留结构化字段，任务模式有限制。

<details>
<summary>查看原文（22行）</summary>

```text
    },
    render(_args, value) {
      return [{ type: 'text', text: extractText(value?.content, rawName) }]
    },
  }
}

function createExecutor(client, rawName, taskRequired) {
  return async (args, exec) => {
    if (taskRequired) {
      throw new Error(`Tool "${rawName}" requires task-based execution, which this plugin does not support`)
    }
    const argsObject = typeof args === 'object' && args !== null ? args : {}
    const result = await client.callTool(rawName, argsObject, { signal: exec?.signal })
    const content = Array.isArray(result?.content) ? result.content : []
    const text = extractText(content, rawName)
    if (result?.isError === true) throw new Error(text)
    return {
      content: content.length ? content : [{ type: 'text', text }],
      ...(result?.structuredContent === undefined ? {} : { structuredContent: result.structuredContent }),
    }
  }
```

</details>

#### 缺口

- 当前服务返回的平台字段是否同时进入文本尚不清楚。
  **影响**：编辑可能看不到完整平台能力。
  **进一步探讨**：在只读调用中对照返回字段和会话展示。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工具换代能否保证可用，如何改进？

**研究主题**：工程质量与复用、缺陷与关键质疑、新假设与验证

#### 完整回答

凭据更新会触发重连，但恢复过程有两个截然不同的结果。同步先列工具并检查重名，此时抛错尚未撤销旧注册，旧名称仍可见却可能已无权限。进入替换阶段后先移除旧工具，再逐个注册，新批次中途失败会清掉已注册部分并返回空表。定时器在重连前记下修改时间，相同时间直接跳过，因此仅等待并不保证恢复。清理函数能撤销工具和定时器，这种生命周期管理可移植，但依赖宿主提供注销函数。可以试验只对注册失败增加一次受限重试，重新列举并检查当前权限，不恢复旧权限清单。若根因是持久重名或站点拒绝，重试只会增加请求。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:115-140](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/index.js#L115-L140)

同步异常与收到空表走不同日志分支。

<details>
<summary>查看原文（26行）</summary>

```text
    if (closed) return
    try {
      if (!client.initialized) await client.initialize()
      const next = await syncTools(client, ctx, serverName, disposers)
      if (closed) {
        for (const dispose of next.values()) dispose()
        return
      }
      disposers = next
      if (disposers.size === 0) {
        log('warn', `aitoearn(${serverName}): 未发现可用工具，请手动核对连接地址、插件启用状态和 OAuth 授权后重试（${loginHint}）`)
      } else if (disposers.size === 1 && disposers.has(publicToolName(serverName, CONNECTION_HELP_TOOL))) {
        log('warn', `aitoearn(${serverName}): 仅发现连接诊断工具，请核对所选站点和 OAuth 授权后重试（${loginHint}）`)
      } else {
        log('info', `aitoearn(${serverName}): ${disposers.size} 个工具已就绪（${reason}）`)
      }
      warnedAboutLogin = false
    } catch (error) {
      if (error instanceof McpAuthError) {
        if (!warnedAboutLogin) {
          warnedAboutLogin = true
          log('warn', `aitoearn(${serverName}): OAuth 尚未授权或已过期。运行 ${loginHint}`)
        }
      } else {
        log('error', `aitoearn(${serverName}): 连接 MCP 失败：${String(error?.message || error)}`)
      }
```

</details>

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:144-164](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/index.js#L144-L164)

比较修改时间后重连，退出时清理。

<details>
<summary>查看原文（21行）</summary>

```text
  ctx.effect(() => {
    sync('startup')

    const timer = setInterval(() => {
      if (closed) return
      const mtime = storeMtimeMs()
      if (mtime === lastStoreMtime) return
      lastStoreMtime = mtime
      // A new login (or a refresh) changed the credential file: handshake
      // again so an auth-scoped tool list replaces the anonymous one.
      client.close().then(() => sync('oauth credentials updated'))
    }, RESYNC_INTERVAL_MS)

    return async () => {
      closed = true
      clearInterval(timer)
      for (const dispose of disposers.values()) dispose()
      disposers = new Map()
      await client.close()
    }
  }, 'dsh-plugin-aitoearn.mcp')
```

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:83-92](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L83-L92)

枚举和重名检查在撤销前。

<details>
<summary>查看原文（10行）</summary>

```text
export async function syncTools(client, ctx, serverName, previous) {
  const tools = await client.listTools()
  const definitions = new Map()
  for (const tool of tools) {
    if (!tool || typeof tool.name !== 'string' || !tool.name) continue
    const publicName = publicToolName(serverName, tool.name)
    if (definitions.has(publicName)) {
      throw new Error(`aitoearn(${serverName}): server listed tool "${tool.name}" more than once`)
    }
    definitions.set(publicName, {
```

</details>

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:101-112](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L101-L112)

失败后清理部分注册并返回空映射。

<details>
<summary>查看原文（12行）</summary>

```text
  for (const dispose of previous.values()) dispose()
  const disposers = new Map()
  try {
    for (const [publicName, definition] of definitions) {
      disposers.set(publicName, ctx.tools.register(definition))
    }
  } catch (error) {
    for (const dispose of disposers.values()) dispose()
    ctx.logger?.error?.(`aitoearn(${serverName}): tool registration failed: ${String(error)}`)
    return new Map()
  }
  return disposers
```

</details>

#### 缺口

- 短暂注册失败在实际使用中占比未知。
  **影响**：额外请求可能没有恢复收益。
  **进一步探讨**：用相同工具集分别模拟一次性注册拒绝、持续重名和权限撤回。比较恢复时间、重复注册数及过期工具残留，若无加速或出现越权残留则放弃。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 从平台列表到逐渠道发布终态还差什么？

**研究主题**：缺陷与关键质疑、功能与机制

#### 完整回答

平台列表只返回注册表元数据。即便平台在列，创建发布流程时仍可能因找不到匹配账号而中断。MCP 服务把创建请求交给发布服务，后者先生成记录再处理入队，返回流程标识和任务集合。即时入队抛错后，若恢复等待和记录日志成功，该分支没有继续抛错，所以收到流程标识也不能证明已进入队列。应按流程追踪各条记录，出现抖音待用户操作时保持待定，需要扩展的渠道另交用户。未核对终态前重复创建可能产生多份任务。

#### 证据与依据

**依据 1 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts:97-99](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts#L97-L99)

列表方法直接返回元数据。

```text
  async listChannelPlatforms() {
    return this.registry.listMetadata()
  }
```

**依据 2 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts:47-52](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts#L47-L52)

创建调用进入发布服务。

```text
  async createChannelPublishFlow(userId: string, params: CreateChannelPublishFlowParams) {
    return this.publishFlowService.createFlow(userId, {
      ...params,
      context: {
        ...params.context,
        source: PublishRecordSource.Mcp,
```

**依据 3 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:97-100](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L97-L100)

校验账号与平台关系。

```text
      if (!account || account.type !== platform) {
        throw new AppException(ResponseCode.ChannelAccountNotFound)
      }
      accounts.set(`${item.accountId}:${platform}`, account)
```

**依据 4 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:72-75](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L72-L75)

返回任务记录而非逐渠道完结证明。

```text
    const { resultRecords, queueRecords } = await this.createFlowRecords(userId, dto, flowId, items)
    await this.enqueueQueuedRecords(queueRecords, dto.publishAt)

    return { flowId, tasks: resultRecords }
```

**依据 5 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:378-390](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L378-L390)

立即入队失败会尝试恢复等待。

<details>
<summary>查看原文（13行）</summary>

```text
    for (const record of queueRecords) {
      const scheduleWindow = this.getScheduleWindow(record.platform)
      if (diffMs <= 0) {
        const queued = await this.stateService.markQueued(record.id)
        if (queued) {
          try {
            await this.queueService.enqueueImmediate(record.id)
          }
          catch (err) {
            await this.stateService.restoreQueuedToWaiting(record.id)
            this.logger.error(err, `Publish flow enqueue failed for task ${record.id}`)
          }
        }
```

</details>

**依据 6 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts:73-75](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts#L73-L75)

提供按流程查询记录的方法。

```text
  async getChannelPublishRecordByFlowId(userId: string, params: GetChannelPublishRecordByFlowIdParams) {
    return this.recordReadService.getByFlowId(userId, params.flowId)
  }
```

**依据 7 · 作者声明**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:61-61](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L61-L61)

扩展渠道要求人工操作。

```text
- If platform metadata requires a browser extension, provide the prepared content and media URLs and tell the user which extension workflow the platform specifies. Mark the status as awaiting user action. Browser automation is never a fallback for a failed server-side request.
```

**依据 8 · 作者声明**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:78-78](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L78-L78)

指南要求以记录确认完成。

```text
5. Use `get_channel_publish_record` to verify status. For Douyin `WaitingForUserAction`, use `get_channel_publish_user_action` with the resolved record ID, surface the returned QR/link and expiry, and keep the status pending until the record confirms completion.
```

#### 缺口

- 生产服务部署版本和等待任务的后续处理未知。
  **影响**：无法承诺最终送达或恢复时限。
  **进一步探讨**：在获准的测试站点核对失败后每个任务的时间线和平台回执。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 一次合格核对的成本与退出条件是什么？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

只建议已在使用该站点的编辑做一轮只读核对。管理员先在隔离配置安装并检查 Node 版本，编辑自行在对应站点授权。每次按同一站点同一批平台与页面对照，记录完整且一致的结果才计作一次合格查询。持续成本包括会话资源、权限核对和失败后的重新登录时间。只读试验不调用另行计费的素材探测，也不创建发布任务。出现仅诊断工具、缺失结果或异常授权提示时停止，改用站点页面。退出先禁用，再按安装方式清理依赖与链接，并单独核对站点授权，卸载指引没有证明远端权限自动撤销。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/package.json:24-26](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/package.json#L24-L26)

运行环境声明 Node 版本。

```text
  "engines": {
    "node": ">=20"
  },
```

**依据 2 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:5-7](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/README.md#L5-L7)

市场安装与站点选择。

```text
## 从 dsh-market 安装

在 [dsh-market](https://dshmarket.com/browse/) 搜索 `aitoearn` 并安装。若客户端尚未显示插件市场，先在「插件 → 添加插件」搜索、安装并启用 `dshmarket`。安装后选择中国版或国际版，完成下方的 OAuth 授权。
```

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:124-128](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/lib/index.js#L124-L128)

零工具与单诊断工具分别提示。

```text
      if (disposers.size === 0) {
        log('warn', `aitoearn(${serverName}): 未发现可用工具，请手动核对连接地址、插件启用状态和 OAuth 授权后重试（${loginHint}）`)
      } else if (disposers.size === 1 && disposers.has(publicToolName(serverName, CONNECTION_HELP_TOOL))) {
        log('warn', `aitoearn(${serverName}): 仅发现连接诊断工具，请核对所选站点和 OAuth 授权后重试（${loginHint}）`)
      } else {
```

**依据 4 · 作者声明**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:26-26](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L26-L26)

指南说明媒体探测另行计费。

```text
- `probe_video_metadata` / `probe_audio_metadata` / `probe_image_metadata` (auxiliary): probe a media URL's duration / resolution / size to pre-check material against the `get_channel_platform` limits before creating a publish flow — fewer `success:false` validation round-trips. Each probe is billed per call; video/audio probes are async, so wait for the result and do not probe the same URL twice.
```

**依据 5 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:53-55](https://github.com/yikart/AiToEarn/blob/86c5dbc1e422fcc2f71e72cbc52f77192c468c6b/skills/dsh-plugin-aitoearn/README.md#L53-L55)

卸载说明覆盖本地配置。

```text
## 卸载

删除 `~/.dsh/plugins/dsh-plugin-aitoearn`、profile 里的依赖 / bundles 条目与符号链接。
```

#### 缺口

- 缺少站点费率、模型消耗与故障处理时长。
  **影响**：无法证明每次核对比网页便宜。
  **进一步探讨**：分别统计两条路径合格次数、人工分钟和账单金额，计入失败重做。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
