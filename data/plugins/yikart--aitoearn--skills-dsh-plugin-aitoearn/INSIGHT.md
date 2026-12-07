# AiToEarn

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[5c32758](https://github.com/yikart/AiToEarn/tree/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn)

<!-- BEGIN META -->
[![GitHub ★ 29,097](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29%2C097&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yikart/AiToEarn)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中连接 AiToEarn，协助制作图文和短视频素材，并对接多平台发布及渠道任务查询。

> **亮点**：把按内容任务编排的本地 Skill 与当前站点的 OAuth 工具接到同一 DSH profile。用户可用一套操作约定追踪素材任务与渠道记录，具体工具仍随站点和账号变化。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：发布流返回了任务也可能停在队列或用户交接；需从逐渠道记录核对终态。工具更新期间若新批次注册失败，旧批次也可能被卸载，默认文本渲染还可能省略非文本结果。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 合格的样稿交付是什么，这一集成比网页或直连多了什么？](#detail-section-11)
  - [Q02 · 同一 profile 的站点、OAuth 与工具如何接线？](#detail-section-12)
  - [Q03 · 从创建请求到每个渠道终态，哪些环节会停在队列或人工交接？](#detail-section-13)
  - [Q04 · 授权、握手和工具更新失败分别留下什么状态？](#detail-section-14)
  - [Q05 · 采用、恢复和退出由谁承担什么代价？](#detail-section-15)
  - [Q06 · 能否用逐渠道证据回执降低误报和重复提交？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有渠道的运营人员可在 DSH 准备一件样稿，并把最终素材地址和逐渠道任务状态交给审核人。[Q01](#research-q01)

AiToEarn 网页已经提供内容与发布服务，并保留人工操作入口。直连同一 MCP 服务也能使用开放工具，集成增加了同一 profile 中的本地任务说明、授权刷新和工具桥。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 内容运营指引 | 将样稿任务分到素材和渠道工作流 | 本地主技能可加载，远端操作取决于已授权工具 |
| OAuth MCP 工具桥 | 从当前站点注册并执行远程工具 | 要求站点可达且授权有效，要求 MCP Task 的工具会拒绝执行 |
| 凭据变化同步 | 重新握手并发现当前权限可见的工具 | 文件变化触发，注册失败时可能丢失上一批工具 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 可解释 Cordis bundle 的 DSH profile，Node ≥20 | 是 | 挂载包并注入 skills、tools | 插件无法按预期加载，具体最低 DSH 版本未知 |
| 选定站点的 OAuth 和网络 | 远程工具必需 | 列举权限内工具并向该站点发请求 | 检查是否无连接、发现失败或真实空列表 |
| 可用渠道账号、素材与人工操作界面 | 按渠道而定 | 匹配目标，处理平台要求的用户交接 | 保留待操作状态并转到服务网页 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 运营人员核对 profile、站点并完成授权 | 授权和连接指向同一站点 |
| 加载 | 宿主注册本地说明并发现远程工具 | 只读渠道查询可以区分空业务数据和发现失败 |
| 制作 | 运营人员用一件无敏感样稿尝试素材交接 | 能打开最终素材 URL |
| 核对 | 若另行授权发布，按平台分别核对任务记录 | 等待和失败保留原状态，未确认时不重复提交 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 账号与宿主资源未计量 | 选站、授权、核对 profile | 实际市场安装与授权耗时未知 |
| 持续 | 生成、存储和探测的实际扣费未知 | 检查内容、渠道及任务记录 | 探测指南称可能按调用计费 |
| 失败恢复 | 重复提交可能再触发远端任务，金额未知 | 查已有记录，处理到期或人工接力 | 本地退出与服务端状态处置分别确认 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 集成 | 同一 profile 加载本地说明并发现授权工具 | 各种 DSH 版本的表现 |
| 素材 | 工作流指明异步结果和最终 URL 的区别 | 质量、时延和扣费 |
| 渠道 | 流、队列和记录支持分开识别进度 | 各线上渠道终态及人工接力表现 |

> **思考**：发布流返回了任务也可能停在队列或用户交接；需从逐渠道记录核对终态。工具更新期间若新批次注册失败，旧批次也可能被卸载，默认文本渲染还可能省略非文本结果。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把按内容任务编排的本地 Skill 与当前站点的 OAuth 工具接到同一 DSH profile。用户可用一套操作约定追踪素材任务与渠道记录，具体工具仍随站点和账号变化。[Q01](#research-q01) [Q02](#research-q02)

客户端按远端输入定义与工具名注册，区分授权错误、发现格式错误和空工具列表。重建时先卸载旧注册会扩大单个注册失败的影响；默认文本渲染省略图片和音频载荷，使用媒体链接及结构化数据要核对目标宿主。[Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

发布流返回了任务也可能停在队列或用户交接；需从逐渠道记录核对终态。工具更新期间若新批次注册失败，旧批次也可能被卸载，默认文本渲染还可能省略非文本结果。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在你已使用的 DSH profile 核对所选站点，运行只读渠道查询，并用一件无敏感样稿检查最终地址。[Q05](#research-q05) 若找不到工具、确认不了站点或拿不到最终素材，从 AiToEarn 网页继续。仅在获得明确发布授权后核对目标账号和各渠道回执；提交超时先查记录。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 DSH 接线、凭据刷新及仓库内发布记录流程。线上部署、真实宿主交接、费用与样稿收益待验证，逐渠道回执是未来设计假设。

- 已检查：作者 README、包清单、源码路径 skills/dsh-plugin-aitoearn/lib/index.js、skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md、skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-workflows.md、skills/dsh-plugin-aitoearn/package.json、skills/dsh-plugin-aitoearn/cordis.patch.yml、skills/dsh-plugin-aitoearn/lib/oauth.js、skills/dsh-plugin-aitoearn/lib/mcp.js、project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts、project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts、skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md、skills/dsh-plugin-aitoearn/lib/tool-bridge.js、skills/dsh-plugin-aitoearn/README.md 及固定范围 inventory；组件：skills/dsh-plugin-aitoearn。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定子包、同仓代表性发布服务与文档，未请求生产站点、未登录或绑定账号、未运行插件，也未发送任何外部发布任务。仓库后端源码的行为只解释同版本实现。
- 下一步：用合成返回体比较逐渠道回执和人工核对在入队回退、待人工与已发布情况下的误判与重复提交；若获得单独授权，再使用测试 profile 检查一件样稿的最终素材、失败退出与费用。[Q05](#research-q05) [Q06](#research-q06)

**分析版本**

- **仓库**：[yikart/AiToEarn](https://github.com/yikart/AiToEarn)
- **版本号**：0.1.1（[固定提交 5c32758](https://github.com/yikart/AiToEarn/tree/5c327587468445ce7dfb9364212a5402a166f50d)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验逐渠道证据回执，用现有任务 ID、记录状态及链接区分排队、人工交接和终态，并检查它会不会减少误判或重复提交。这个设计尚未验证。[Q06](#research-q06)

用合成返回体比较逐渠道回执和人工核对在入队回退、待人工与已发布情况下的误判与重复提交；若获得单独授权，再使用测试 profile 检查一件样稿的最终素材、失败退出与费用。[Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 1162 | 989 | 82 | — |
| .md | source | 49 | 6519 | — | — | 107357 |
| .mjs | source | 1 | 153 | 122 | 20 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=7&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/yikart/AiToEarn/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：现有 AiToEarn 账号的 DSH 内容运营人员，能否沿当前站点和授权制作、交接一件样稿，并判断渠道已完成还是仍需跟进？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 合格的样稿交付是什么，这一集成比网页或直连多了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

最适合的任务是已有 AiToEarn 账号的运营人员反复把一件媒体样稿整理成可交接素材。合格结果是一条能打开的最终媒体地址、明确的目标渠道与账号，以及可复核的渠道状态。手工网页已能完成运营工作，也适合保留人工审稿。直连同一 MCP 服务也能获得远程功能。插件的增量是同一 profile 同时暴露本地的任务路由说明和授权后动态发现的工具，后续每条工作流可以复用这组约定。插件版本里的文件直传说明把上传签名地址与最终素材 URL 分开，异步流程也把任务 ID 与成品分开。矩阵、短剧和推广索引是已随包分发的操作说明，实际开放能力以连接返回为准，补充说明本身没有创作或发布能力。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:41-60](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/index.js#L41-L60)

宿主候选由本地技能目录读出，嵌套参考资料不独立注册。

<details>
<summary>查看原文（20行）</summary>

```text
function loadCandidates() {
  const list = []
  let dirs = []
  try { dirs = readdirSync(SKILLS_ROOT) } catch { return list }
  for (const dir of dirs) {
    const file = join(SKILLS_ROOT, dir, 'SKILL.md')
    if (!existsSync(file)) continue
    let raw = ''
    try { raw = readFileSync(file, 'utf8') } catch { continue }
    const fm = parseFrontmatter(raw)
    list.push({
      name: fm.name || dir,
      description: fm.description || '',
      invocation: { modelInvocable: true, userInvocable: true },
      provider: PROVIDER_NAME,
      source: 'bundled',
      resourceBase: { kind: 'directory', path: join(SKILLS_ROOT, dir) },
      rank: 600,
      locator: file,
    })
```

</details>

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md:33-39](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md#L33-L39)

明确工作流索引与按连接发现的关系。

```text
## AiToEarn MCP 工作流程

遇到素材直传、草稿管理、矩阵发布、DramaBox 短剧、任务广场、推广、异步任务或其他 AiToEarn 操作，先读 [MCP 工作流程和工具索引](references/mcp-workflows.md)。在当前已授权连接中发现工具，再按返回的描述和输入 schema 调用。按平台动态生成的工具和新增工具也走这个流程。需要专门技能时继续按下面的路由加载。

## Routing table

- `browser-operations` → read `references/browser-operations/SKILL.md` only if the current AiToEarn connection actually lists the Cloud Space tools needed for the task.
```

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-workflows.md:10-18](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-workflows.md#L10-L18)

说明区分异步任务与最终媒体，以及上传签名与交付地址。

```text
## 媒体验证和异步结果

查询模型、准备素材和确定参数后再提交。提交返回 `taskId` 时，按该工具说明用同一连接的配对查询工具轮询，输入为 `{ taskId }`。例如 `generate_video` 对应 `get_generate_video_result`，`export_project` 对应 `get_export_project_result`，`call_maas_proxy` 对应 `get_call_maas_proxy_result`。按工具描述和实际返回判断处理中、成功或失败。处理中按合理间隔查询，保留任务 ID 并避免重复提交。成功后原样交付最终媒体 URL。

## 文件、普通草稿和素材

- 本地文件先用 `request_file_upload` 取得 `assetId`、签名上传地址和必需请求头。将用户选定的文件按返回的 `httpMethod` 和 `requiredHeaders` 上传到该签名地址，成功后以原 `assetId` 调用 `confirm_file_upload`，用它返回的 URL 继续生成、编辑或发布。签名地址只用于上传，不当作交付链接。
- 用 `list_media`、`get_media` 查已有媒体。普通草稿使用 `list_draft_groups`、`list_drafts`、`get_draft` 定位，再按需要创建或删除。火山素材使用 `list_volcengine_asset_groups` 和 `list_volcengine_assets` 识别分组及素材 ID，按当前 schema 管理。
- 矩阵计划的草稿和发布素材使用计划专属工具。用户要求导入普通草稿时，先查来源，再按 `import_publish_drafts` 的要求选择单项或分组。
```

#### 缺口

- 缺少同一运营者在手工网页与 DSH 上完成同一样稿的实测对照。
  **影响**：实际换工具频率和时间收益仍未知。
  **进一步探讨**：按可打开素材、目标确认和逐渠道状态使用同一验收单比较。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同一 profile 的站点、OAuth 与工具如何接线？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

包清单的 dsh.bundle.patch 引用 Cordis 插入文件，按包名加载导出的 lib/index.js。插件注入 skills 与 tools，先登记本地技能提供方，再用配置启动 MCP。地址优先取显式 url 或环境覆盖，未指定时由站点生成，默认国内。OAuth 记录按 URL origin 查找，两站授权记录分开，但同源不同路径并未进一步隔离。同一服务的登录状态与选中的 profile 配置需要分别核对。客户端每次请求读取凭据，完成 initialize 后逐页 tools/list，动态注册使用服务端 schema 的工具；回调再依原名送 tools/call。请求注册了工具可见，是否能对目标账号执行仍取决于远端授权与业务条件。 授权发起时，插件在所选 scope 上追加 offline_access，未取得基础 scope 时使用 mcp；刷新请求携带已有 client_id 与 scope。它因此具备向服务请求持久刷新凭据并重续的机制，发放及授权人可接受的时限仍由站点决定。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/package.json:41-47](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/package.json#L41-L47)

manifest 固定补丁入口。

```text
  "dsh": {
    "bundle": {
      "patch": [
        "./cordis.patch.yml"
      ]
    }
  }
```

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/cordis.patch.yml:4-9](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/cordis.patch.yml#L4-L9)

按独立插件包名插入并给出默认站点。

```text
- insert:
    - id: dsh-plugin-aitoearn
      name: dsh-plugin-aitoearn
      config:
        serverName: aitoearn
        site: cn
```

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:85-108](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/index.js#L85-L108)

地址优先级和动态令牌提供方。

<details>
<summary>查看原文（24行）</summary>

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
  })
```

</details>

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:165-184](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/index.js#L165-L184)

注入与注册动作。

<details>
<summary>查看原文（20行）</summary>

```text
/** Cordis 插件名（与 cordis.patch.yml 条目一致）。 */
const name = 'dsh-plugin-aitoearn'
/** 技能注册表与工具注册表服务。 */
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
}

export { apply, inject, name }
```

</details>

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:40-54](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/oauth.js#L40-L54)

站点划分键是 origin。

<details>
<summary>查看原文（15行）</summary>

```text
export function siteKey(url) {
  return new URL(url).origin
}

export function readStore() {
  const file = storePath()
  if (!existsSync(file)) return { version: 1, sites: {} }
  try {
    const parsed = JSON.parse(readFileSync(file, 'utf8'))
    if (!parsed || typeof parsed !== 'object') return { version: 1, sites: {} }
    return {
      version: 1,
      selectedSite: parsed.selectedSite === 'cn' || parsed.selectedSite === 'ai' ? parsed.selectedSite : '',
      sites: parsed.sites && typeof parsed.sites === 'object' ? parsed.sites : {},
    }
```

</details>

**依据 6 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/mcp.js:159-186](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/mcp.js#L159-L186)

握手、工具分页与真实调用。

<details>
<summary>查看原文（28行）</summary>

```text
  /** MCP initialize + initialized handshake. */
  async initialize() {
    const result = await this.request('initialize', {
      protocolVersion: MCP_PROTOCOL_VERSION,
      capabilities: {},
      clientInfo: { name: 'dsh-plugin-aitoearn', version: '0.1.1' },
    })
    this.protocolVersion = result?.protocolVersion || MCP_PROTOCOL_VERSION
    this.initialized = true
    await this.notify('notifications/initialized')
  }

  async listTools() {
    const tools = []
    let cursor
    do {
      const result = await this.request('tools/list', cursor === undefined ? {} : { cursor })
      if (!Array.isArray(result?.tools)) {
        throw new McpRequestError('AiToEarn MCP 返回的 tools/list 格式不正确')
      }
      tools.push(...result.tools)
      cursor = result.nextCursor
    } while (cursor)
    return tools
  }

  callTool(name, args, { signal } = {}) {
    return this.request('tools/call', { name, arguments: args }, { signal })
```

</details>

**依据 7 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:195-207](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/oauth.js#L195-L207)

授权范围追加 offline_access，未提供范围时回退 mcp。

<details>
<summary>查看原文（13行）</summary>

```text
  // Build the default scope, then ensure offline_access is always requested
  // so the authorization server can issue a refresh_token for auto-renewal.
  const baseScope = scope || env.AITOEARN_OAUTH_SCOPE
    || (prm?.scopesSupported?.length ? prm.scopesSupported.join(' ') : '')
  const scopeParts = baseScope ? baseScope.split(/\s+/).filter(Boolean) : ['mcp']
  if (!scopeParts.includes('offline_access')) scopeParts.push('offline_access')
  const resolvedScope = scopeParts.join(' ')

  const resolved = {
    mcpUrl,
    issuer,
    scope: resolvedScope,
    authorizationEndpoint: explicit.authorizationEndpoint || as?.authorizationEndpoint || '',
```

</details>

**依据 8 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:314-336](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/oauth.js#L314-L336)

刷新携带已有客户端和 scope，并持久写回令牌。

<details>
<summary>查看原文（23行）</summary>

```text
export async function refreshRecord(url, record) {
  if (!record?.refreshToken || !record.tokenEndpoint) return null
  const tokens = await postToken(
    { tokenEndpoint: record.tokenEndpoint },
    record,
    {
      grant_type: 'refresh_token',
      refresh_token: record.refreshToken,
      ...(record.clientId ? { client_id: record.clientId } : {}),
      ...(record.scope ? { scope: record.scope } : {}),
    },
  )
  const next = {
    ...record,
    accessToken: tokens.access_token,
    refreshToken: tokens.refresh_token || record.refreshToken,
    tokenType: tokens.token_type || 'Bearer',
    scope: tokens.scope || record.scope || '',
    expiresAt: expiresAtFrom(tokens),
    refreshedAt: Date.now(),
  }
  saveRecord(url, next)
  return next
```

</details>

#### 缺口

- 当前两站的发现结果、offline_access 是否实际获准、授权差异和各宿主 profile 的兼容版本未获得。
  **影响**：作者列举的平台不能代替所选连接实际暴露的工具、权限和能力。
  **进一步探讨**：在获准的测试 profile 分别核对连接来源、实际工具列表和一项只读结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 从创建请求到每个渠道终态，哪些环节会停在队列或人工交接？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

仓库后端 MCP 服务将调用者身份和请求交给发布流服务，流创建后返回 flowId 和子任务。已有平台回执的记录可标为已发布，其余按调度窗口处理。立即或延迟入队失败时，代码把该记录恢复到等待并记日志，所以创建请求返回任务不构成平台终态。指南要求从平台元数据选择服务端模式或浏览器扩展交接，账号歧义由用户解除；超时先查记录。抖音人工接力还需用 flowId 或 taskId 找记录，再按 recordId 拿操作链接与失效时间，直到记录已发布或失败。平台要求扩展时，素材可交接给人，但交接是待操作。远端部署若与仓库不同，应以当前返回和目标平台证据为准。

#### 证据与依据

**依据 1 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts:47-75](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/mcp/channels.mcp.service.ts#L47-L75)

同一调用者身份用于创建和按记录查询。

<details>
<summary>查看原文（29行）</summary>

```text
  async createChannelPublishFlow(userId: string, params: CreateChannelPublishFlowParams) {
    return this.publishFlowService.createFlow(userId, {
      ...params,
      context: {
        ...params.context,
        source: PublishRecordSource.Mcp,
      },
    })
  }

  async listChannelPublishRecords(userId: string, params: ListChannelPublishRecordsParams) {
    return this.recordReadService.listByUserId(userId, params)
  }

  async getChannelPublishRecordByRecordId(userId: string, params: GetChannelPublishRecordByRecordIdParams) {
    const record = await this.recordReadService.getDetail(params.recordId, userId)
    if (!record) {
      throw new AppException(ResponseCode.PublishRecordNotFound)
    }
    return record
  }

  async getChannelPublishRecordByTaskId(userId: string, params: GetChannelPublishRecordByTaskIdParams) {
    return this.recordReadService.getByTaskId(userId, params.taskId)
  }

  async getChannelPublishRecordByFlowId(userId: string, params: GetChannelPublishRecordByFlowIdParams) {
    return this.recordReadService.getByFlowId(userId, params.flowId)
  }
```

</details>

**依据 2 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:55-75](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L55-L75)

创建和排队后返回流 ID 与任务。

<details>
<summary>查看原文（21行）</summary>

```text
  async createFlow(userId: string, dto: CreatePublishFlowCommand) {
    const flowId = dto.flowId ?? randomUUID()
    const items = dto.items

    // Deduplicate: reject duplicate accountId + platform
    const seen = new Set<string>()
    for (const item of items) {
      const key = `${item.accountId}:${item.platform}`
      if (seen.has(key)) {
        throw new AppException(ResponseCode.ChannelPublishDuplicateItem, {
          accountId: item.accountId,
          platform: item.platform,
        })
      }
      seen.add(key)
    }

    const { resultRecords, queueRecords } = await this.createFlowRecords(userId, dto, flowId, items)
    await this.enqueueQueuedRecords(queueRecords, dto.publishAt)

    return { flowId, tasks: resultRecords }
```

</details>

**依据 3 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:321-340](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L321-L340)

已有回执与排队分开。

<details>
<summary>查看原文（20行）</summary>

```text
      await this.stateService.markCreated({
        id: record.id,
        userId,
        flowId,
        accountId: record.accountId,
        accountType: record.platform,
      })
      if (record.completedResult) {
        await this.stateService.markCreatedPublished(record.id, {
          platformWorkId: record.completedResult.platformWorkId,
          permalink: record.completedResult.permalink,
          publishAt: record.completedAt,
          dataOption: record.completedResult.dataOption,
          originalWorkLink: record.completedResult.originalWorkLink,
          workStatus: record.completedResult.workStatus,
        })
      }
      else {
        queueRecords.push({ id: record.id, platform: record.platform })
      }
```

</details>

**依据 4 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:378-401](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L378-L401)

两种入队失败都恢复等待。

<details>
<summary>查看原文（24行）</summary>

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
      }
      else if (diffMs <= scheduleWindow) {
        const queued = await this.stateService.markQueued(record.id)
        if (queued) {
          try {
            await this.queueService.enqueueDelayed(record.id, diffMs)
          }
          catch (err) {
            await this.stateService.restoreQueuedToWaiting(record.id)
            this.logger.error(err, `Publish flow enqueue failed for task ${record.id}`)
          }
```

</details>

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:57-81](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L57-L81)

指南依据记录验收，并明确人工交接与重试边界。

<details>
<summary>查看原文（25行）</summary>

```text
## Validation failures and unsupported platforms

- If the tool rejects the input, read its validation details and correct the indicated field or publish mode. If the response is ambiguous or the request times out, check publish records before submitting again.
- For an offline account or authorization error, ask the user to reauthorize the affected account in AiToEarn 「我的频道」. A frontend guidance tool may be used if the current connector lists it.
- If platform metadata requires a browser extension, provide the prepared content and media URLs and tell the user which extension workflow the platform specifies. Mark the status as awaiting user action. Browser automation is never a fallback for a failed server-side request.

## Douyin WaitingForUserAction — two-step query and QR

Douyin uses `CompletionStrategy.UserHandoff`. After publish, a task may enter `WaitingForUserAction`. You must do a **two-step query**:

1. `get_channel_publish_record` with `{ flowId }` (or `{ taskId }`) from the `ChannelPublishFlow` result to obtain `ChannelPublishRecord.id` as `recordId`. The publish tools return `flowId` + `tasks[].id(taskId)` only — `recordId` is not returned directly.
2. `get_channel_publish_user_action { recordId }` to fetch `schemeUrl/shortLink/expiresAt/qrImageUrl`. The QR image is generated and uploaded agent-side (`qrcode` + `AssetsService.uploadFromBuffer` → `qrImageUrl` httpUrl) for frontend rendering. Never render raw `qrText`.

After step 2, **echo the QR URL in the conversation** as clickable `shortLink` + `schemeUrl` text plus `expiresAt`, and let frontend render `qrImageUrl`. Tell the user to scan with the Douyin App or tap the link before expiry. Continue polling `get_channel_publish_record` until `Published` / `Failed`.

## Workflow

1. Read `get_channel_platform` for the requested platform. Prepare the requested title, body, media, cover, topics and mode according to its rules.
2. For a platform that requires a browser extension, prepare the content and any required cover, then follow the handoff above.
3. For server-side publishing, use `list_channel_accounts` to find usable accounts. If none are usable, guide the user to reauthorize. If multiple are usable and the target is ambiguous, ask which to use.
4. Find the platform's actual create flow and option tools in the current connection. Resolve required fields using the current tool schemas, then create the flow for the authorized target and mode.
5. Use `get_channel_publish_record` to verify status. For Douyin `WaitingForUserAction`, use `get_channel_publish_user_action` with the resolved record ID, surface the returned QR/link and expiry, and keep the status pending until the record confirms completion.
6. Use the relevant task tool for immediate publication, rescheduling, cancellation or supported updates.

Failed or canceled Publish Tasks are not retried. Create a new Publish Flow to publish again.
```

</details>

#### 缺口

- 线上各平台的状态回执和人工交接界面未实际核验。
  **影响**：不能确认 DSH 能显示二维码，也不能把排队算作发布成功。
  **进一步探讨**：获明确授权后，在单一测试渠道对照服务记录和平台侧结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 授权、握手和工具更新失败分别留下什么状态？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

客户端对 401 或 403 尝试刷新一次，若仍被拒绝则报告鉴权失败；空响应与不符合 tools/list 结构另报错误，成功返回空工具列表则在同步层告警。15 秒间隔检查凭据文件改动，变化时重握手，可拾取 CLI 登录。工具桥先构造定义再卸载上一批工具，发现或定义阶段抛错可保留旧注册，但注册新定义时失败会删除已新增的部分并返回空映射，源码注释所称任意失败仍保留旧批次的保证不成立。默认呈现将图片、音频和资源改成文本占位，执行结果却可保留 content 和 structuredContent，宿主是否另行显示原始对象还要实测。新版技能文本区分空连接、空工具和空业务数据，这改善排查指引，但不能恢复已经卸载的工具。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/mcp.js:112-145](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/mcp.js#L112-L145)

区分刷新重试、 HTTP 错误和空响应。

<details>
<summary>查看原文（34行）</summary>

```text
  async request(method, params, { signal, id = this.nextId++ } = {}) {
    const payload = { jsonrpc: '2.0', id, method, ...(params === undefined ? {} : { params }) }
    let { res, text } = await this.#post(payload, { signal })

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
    }

    if (res.status === 202 || res.status === 204) return null
    if (!res.ok) {
      throw new McpRequestError(`AiToEarn MCP 请求失败（HTTP ${res.status}）：${text.slice(0, 300)}`)
    }

    const contentType = (res.headers.get('content-type') || '').toLowerCase()
    const messages = contentType.includes('text/event-stream') ? parseSse(text) : [safeJson(text)]
    const reply = messages.find((m) => m && m.id === id)
      ?? messages.filter((m) => m && m.result !== undefined).pop()
      ?? messages.filter((m) => m && m.error !== undefined).pop()
      ?? null

    if (!reply) throw new McpRequestError('AiToEarn MCP 返回了空响应')
    if (reply.error) {
      throw new McpRequestError(`AiToEarn MCP 错误 ${reply.error.code ?? ''}: ${reply.error.message ?? 'unknown'}`)
    }
```

</details>

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/mcp.js:171-182](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/mcp.js#L171-L182)

发现需要数组，空数组与格式错误不同。

<details>
<summary>查看原文（12行）</summary>

```text
  async listTools() {
    const tools = []
    let cursor
    do {
      const result = await this.request('tools/list', cursor === undefined ? {} : { cursor })
      if (!Array.isArray(result?.tools)) {
        throw new McpRequestError('AiToEarn MCP 返回的 tools/list 格式不正确')
      }
      tools.push(...result.tools)
      cursor = result.nextCursor
    } while (cursor)
    return tools
```

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/index.js:114-152](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/index.js#L114-L152)

发现、空列表、鉴权和文件变化路径。

<details>
<summary>查看原文（39行）</summary>

```text
  const sync = async (reason) => {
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
    }
  }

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
```

</details>

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:83-112](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L83-L112)

注册失败无旧批次回滚。

<details>
<summary>查看原文（30行）</summary>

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
      name: publicName,
      description: tool.description ?? '',
      parameters: tool.inputSchema ?? { type: 'object', properties: {} },
      output: createOutput(tool.name),
      execute: createExecutor(client, tool.name, tool.execution?.taskSupport === 'required'),
    })
  }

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

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:24-41](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L24-L41)

非文本替换为占位。

<details>
<summary>查看原文（18行）</summary>

```text
    switch (value.type) {
      case 'text':
        if (value.text !== undefined) parts.push(value.text)
        break
      case 'image':
        parts.push(`[image: ${value.mimeType ?? 'unknown'}, content discarded]`)
        break
      case 'audio':
        parts.push(`[audio: ${value.mimeType ?? 'unknown'}, content discarded]`)
        break
      case 'resource':
      case 'resource_link':
        parts.push('[resource: content discarded]')
        break
      default:
        parts.push(`[unsupported content type: ${value.type}]`)
    }
  }
```

</details>

**依据 6 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/tool-bridge.js:56-75](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/tool-bridge.js#L56-L75)

默认渲染与内部结果数据不同。

<details>
<summary>查看原文（20行）</summary>

```text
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
```

</details>

**依据 7 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md:20-30](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/SKILL.md#L20-L30)

文档区分三个空状态。

<details>
<summary>查看原文（11行）</summary>

```text
## MCP 自动配置失败时

自动添加失败、没有写权限或重启后找不到目标连接时，立即告知用户“MCP 尚未配置成功，请手动配置”，说明失败步骤。请用户在当前 DeepSeek Harness profile 的 cordis.patch.yml 中合并包内同名文件的插件条目，将 config.site 设为 cn 或 ai；若该条目已有 config.url，核对它与所选站点一致。重启 Harness，用该 profile 已安装的 aitoearn login 完成授权，国际版追加 --site ai。给出当前安装实际使用的文件路径和登录命令。

回复时给出可直接填写或复制的当前站点配置：桥接沿用包内 serverName（默认 aitoearn）。中国版为 `https://aitoearn.cn/api/ai/agent/mcp`，国际版为 `https://aitoearn.ai/api/ai/agent/mcp`。仅展示用户所选版本；保留其他服务配置。已有同站点条目时直接检查启用或 OAuth 状态，避免重复添加。认证请求头留空，用户完成 OAuth 后，新开会话执行「列出可用的发布渠道」；按真实返回报告连接结果。

遇到空配置或空结果时，在当前回复中说明实际看到的情况：

- 连接器列表为空、缺少 AiToEarn 条目，或该条目的地址缺失、为空串或仅含空白：提示“未找到有效的 AiToEarn MCP 连接，请手动配置”，给出本客户端的操作步骤及所选站点的完整地址。无法读取配置时标为“未验证”。
- 已有条目但工具发现完成后仍为零项：提示“AiToEarn MCP 未返回可用工具”，引导核对当前条目的地址、启用状态和 OAuth，再刷新工具或新开会话验证。发现请求报错或没有有效响应时，说明具体错误或“未收到有效响应”，并提供手动检查步骤。
- 工具调用成功但业务列表为空：告诉用户具体哪项暂无数据，例如“已绑定渠道账号为 0”。若调用失败或返回缺少预期数据，说明结果未验证。正常的空列表无需重新配置连接器。
```

</details>

#### 缺口

- 未记录实际 DSH 宿主在刷新与非文本返回下的表现。
  **影响**：工具列表短暂不可用时的界面和原始媒体数据可见性未知。
  **进一步探讨**：用合成工具条目、注册失败及文本加附件返回在固定宿主做对照。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 采用、恢复和退出由谁承担什么代价？

**研究主题**：效果与总成本、采用判断

#### 完整回答

可控试用面向已有帐号和 DSH profile 的运营人员。先检查当前 profile 实际连接站点，用只读渠道查询验证授权和工具发现；若结果能区分无账号和无工具，再选择一件无敏感内容的样稿，看能否拿到最终素材地址。达不到该条件时留在原网页；在渠道账号歧义、结果缺失或任务超时时暂停提交，先查已有任务。首次成本是选择 profile、站点和授权；常态成本包括远端生成、存储和可能的按次探测，以及内容和账号复核。失败恢复包括查记录、人工交接与远端未完成任务的处置，本地退出则移除插件或本地记录。源码中的 logout 仅调用本地删除，远端撤销需要通过服务端权限入口另行确认。以每件验收样稿的运营工时和实际扣费分别计量。

#### 证据与依据

**依据 1 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:36-61](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/README.md#L36-L61)

作者说明市场更新、Profile 登录和本地授权存储。

<details>
<summary>查看原文（26行）</summary>

````text
## 更新已有安装

通过插件市场更新 AiToEarn。同版本、同地址且有效的 OAuth 授权可以复用。

## OAuth 授权

登录前请用户自己选择版本。两个版本的授权不能混用。

| 版本 | 地址 | 登录参数 |
| --- | --- | --- |
| 中国版 | `https://aitoearn.cn/api/ai/agent/mcp` | 不加参数，或 `--site cn` |
| 国际版 | `https://aitoearn.ai/api/ai/agent/mcp` | `--site ai` |

未指定版本时默认中国版。

市场安装后，用装进该 profile 的命令。`<profile>` 与安装时的 `--profile` 相同，`dsh web` 一般是 `web`：

```bash
# 中国版
~/.dsh/profiles/<profile>/node_modules/.bin/aitoearn login

# 国际版
~/.dsh/profiles/<profile>/node_modules/.bin/aitoearn login --site ai
```

令牌写入 `~/.aitoearn/oauth.json`（0600），内容不会打印。其他命令：`status`、`refresh`、`logout`。
````

</details>

**依据 2 · 作者声明**：[skills/dsh-plugin-aitoearn/README.md:79-100](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/README.md#L79-L100)

作者给出切站、核验和本地卸载。

<details>
<summary>查看原文（22行）</summary>

````text
## 切换中国版 / 国际版

两个版本的授权不通用。切换步骤：

1. 清除当前授权：`aitoearn logout`（手工安装为 `node ~/.dsh/plugins/dsh-plugin-aitoearn/scripts/aitoearn.mjs logout`）；
2. 重新登录目标版本完成 OAuth 授权：中国版（`https://aitoearn.cn/api/ai/agent/mcp`）用 `aitoearn login`（或不加参数 / `--site cn`）；国际版（`https://aitoearn.ai/api/ai/agent/mcp`）用 `aitoearn login --site ai`；
3. 如需长期固定版本，把 `cordis.patch.yml` 中的 `site` 改为 `cn` 或 `ai`；
4. 新开会话发送「列出可用的发布渠道」验证。

## 验证

```bash
node scripts/aitoearn.mjs status
npm pack --dry-run
```

`npm pack --dry-run` 应包含 `lib/`、`scripts/`、`skills/`、`locale/`、`cordis.patch.yml`、`安装提示词.md` 与 `registry/`。

## 卸载

删除 `~/.dsh/plugins/dsh-plugin-aitoearn`、profile 里的依赖 / bundles 条目与符号链接。
如需清除授权：`aitoearn logout`。
````

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/lib/oauth.js:605-610](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/lib/oauth.js#L605-L610)

logout 只删指定站点的本地记录。

```text
/** Delete the stored record for a site (or an explicit MCP URL). */
export function logout({ site = 'cn', url } = {}) {
  const base = SITES[site]
  if (!url && !base) throw new OAuthError('未知站点，可选 cn（https://aitoearn.cn）或 ai（https://aitoearn.ai）', { code: 'bad_site' })
  removeRecord(url || `${base}${DEFAULT_MCP_PATH}`)
}
```

**依据 4 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:21-28](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L21-L28)

部分探测按调用计费及业务记录查询范围。

```text
- `list_channel_accounts` / `get_channel_account`: find the target account and its current status before server-side publishing.
- `list_channel_platforms`: check which platforms support server-side publishing and discover their assembled tool IDs.
- `get_channel_platform`: read the platform rules and available modes before preparing content. An instruction to use a browser extension means server-side publishing is unavailable for that platform.
- `list_channel_publish_records` / `get_channel_publish_record`: inspect flows and tasks. Use `flowId` / `taskId` to get `ChannelPublishRecord.id(recordId)` when you need a `recordId`.
- `extract_video_frame`: extract a single frame from a video (`videoUrl`, optional `timeInSeconds`, default 2s) and upload it as a cover image. Returns `{ coverUrl }`. Use it before plugin publish when the platform requires a cover for video content (e.g. xhs video notes, `coverRequired`); you may pass the returned `coverUrl` to `generate_image` as a reference to design a styled cover first.
- `probe_video_metadata` / `probe_audio_metadata` / `probe_image_metadata` (auxiliary): probe a media URL's duration / resolution / size to pre-check material against the `get_channel_platform` limits before creating a publish flow — fewer `success:false` validation round-trips. Each probe is billed per call; video/audio probes are async, so wait for the result and do not probe the same URL twice.
- `get_channel_publish_user_action`: Douyin `WaitingForUserAction` only. Input is `recordId` only — resolve it via `get_channel_publish_record { flowId | taskId }` first. Output contains `shareId/schemeUrl/shortLink/expiresAt/qrImageUrl(httpUrl)`; `qrImageUrl` is an httpUrl produced by agent-side `qrcode` + `AssetsService.uploadFromBuffer`, frontend renders it. Do NOT use raw `qrText`.
- `publish_channel_task_now` / `update_channel_publish_at` / `cancel_channel_publish_task` / `request_channel_publish_update`: task commands. Search them when needed.
```

**依据 5 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-workflows.md:5-12](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-workflows.md#L5-L12)

写操作超时先查询，异步成功交付最终 URL。

```text
- 先确认当前 OAuth 连接对应用户选择的站点。使用宿主列出或搜索这条连接的工具，并按实际显示的工具名、工具描述和输入 schema 调用。宿主支持查看完整目录时，读取所有分页。下方索引用于按业务寻找候选工具。
- 新增工具、按平台和发布模式生成的工具，以及部署额外提供的工具，都从当前连接查找。发布先读 `list_channel_platforms` 和 `get_channel_platform`，再从宿主工具列表选择相符的创建发布流程和选项工具。
- 没有连接时按本包 OAuth 指引重连。有连接但缺少某个工具时，说明缺哪一步以及哪个站点，保留已完成的查询结果。站点、账号、权限、积分和平台支持以实际响应为准。
- 对外发布、启用或手动触发定时计划、提交或审核推广任务、删除和可能产生费用的操作，先核对目标、范围和影响。用户已明确授权同一操作时可执行。如果工具元数据或说明明确要求单独审批，按要求在调用前确认。写操作返回超时或结果未知时，先查询记录；确认未执行且可安全重试后再提交。

## 媒体验证和异步结果

查询模型、准备素材和确定参数后再提交。提交返回 `taskId` 时，按该工具说明用同一连接的配对查询工具轮询，输入为 `{ taskId }`。例如 `generate_video` 对应 `get_generate_video_result`，`export_project` 对应 `get_export_project_result`，`call_maas_proxy` 对应 `get_call_maas_proxy_result`。按工具描述和实际返回判断处理中、成功或失败。处理中按合理间隔查询，保留任务 ID 并避免重复提交。成功后原样交付最终媒体 URL。
```

#### 缺口

- 资金成本、处理时长与市场安装效果没有本轮测量。
  **影响**：不能确认迁移回报或市场一键更新在目标 profile 是否可靠。
  **进一步探讨**：用一件无敏感样稿记账，另核对主要失败后的人工恢复时间。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 能否用逐渠道证据回执降低误报和重复提交？

**研究主题**：新假设与验证

#### 完整回答

未验证的改进是把已存在的 flowId、任务或记录 ID、状态及平台链接组合为每渠道回执，并让连接不可用、待排队、待用户操作和实际已发布有独立呈现；对队列回退或请求超时，应在回执中标注待核验。较仅在对话中说明执行状态的增量是下次接手时能直接定位记录，并根据证据判断是否允许重试。用等量的合成成功、排队、等待用户和入队失败事件，对比沿现有指南人工核对与使用回执两组的误判和重复提交比例，同时记处理时间；若两组错误率相同且回执增加了人工时间，应放弃这一设计，不能将回执当作跨渠道去重保证。

#### 证据与依据

**依据 1 · 源码核查**：[project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts:308-335](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/project/aitoearn-backend/apps/aitoearn-server/src/core/channels/publish/flows/publish-flow.service.ts#L308-L335)

记录已经具有状态与作品链接，存在可复用字段。

<details>
<summary>查看原文（28行）</summary>

```text
    for (const record of records) {
      resultRecords.push({
        id: record.id,
        platform: record.platform,
        accountId: record.accountId,
        status: record.status,
        publishTime: record.publishTime,
        platformWorkId: record.platformWorkId,
        workLink: record.workLink,
        linkStatus: record.linkStatus,
        linkError: record.linkError,
        linkMeta: record.linkMeta,
      })
      await this.stateService.markCreated({
        id: record.id,
        userId,
        flowId,
        accountId: record.accountId,
        accountType: record.platform,
      })
      if (record.completedResult) {
        await this.stateService.markCreatedPublished(record.id, {
          platformWorkId: record.completedResult.platformWorkId,
          permalink: record.completedResult.permalink,
          publishAt: record.completedAt,
          dataOption: record.completedResult.dataOption,
          originalWorkLink: record.completedResult.originalWorkLink,
          workStatus: record.completedResult.workStatus,
```

</details>

**依据 2 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md:59-81](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/references/channel-publish/SKILL.md#L59-L81)

普通发布要求先查记录及区分待用户操作。

<details>
<summary>查看原文（23行）</summary>

```text
- If the tool rejects the input, read its validation details and correct the indicated field or publish mode. If the response is ambiguous or the request times out, check publish records before submitting again.
- For an offline account or authorization error, ask the user to reauthorize the affected account in AiToEarn 「我的频道」. A frontend guidance tool may be used if the current connector lists it.
- If platform metadata requires a browser extension, provide the prepared content and media URLs and tell the user which extension workflow the platform specifies. Mark the status as awaiting user action. Browser automation is never a fallback for a failed server-side request.

## Douyin WaitingForUserAction — two-step query and QR

Douyin uses `CompletionStrategy.UserHandoff`. After publish, a task may enter `WaitingForUserAction`. You must do a **two-step query**:

1. `get_channel_publish_record` with `{ flowId }` (or `{ taskId }`) from the `ChannelPublishFlow` result to obtain `ChannelPublishRecord.id` as `recordId`. The publish tools return `flowId` + `tasks[].id(taskId)` only — `recordId` is not returned directly.
2. `get_channel_publish_user_action { recordId }` to fetch `schemeUrl/shortLink/expiresAt/qrImageUrl`. The QR image is generated and uploaded agent-side (`qrcode` + `AssetsService.uploadFromBuffer` → `qrImageUrl` httpUrl) for frontend rendering. Never render raw `qrText`.

After step 2, **echo the QR URL in the conversation** as clickable `shortLink` + `schemeUrl` text plus `expiresAt`, and let frontend render `qrImageUrl`. Tell the user to scan with the Douyin App or tap the link before expiry. Continue polling `get_channel_publish_record` until `Published` / `Failed`.

## Workflow

1. Read `get_channel_platform` for the requested platform. Prepare the requested title, body, media, cover, topics and mode according to its rules.
2. For a platform that requires a browser extension, prepare the content and any required cover, then follow the handoff above.
3. For server-side publishing, use `list_channel_accounts` to find usable accounts. If none are usable, guide the user to reauthorize. If multiple are usable and the target is ambiguous, ask which to use.
4. Find the platform's actual create flow and option tools in the current connection. Resolve required fields using the current tool schemas, then create the flow for the authorized target and mode.
5. Use `get_channel_publish_record` to verify status. For Douyin `WaitingForUserAction`, use `get_channel_publish_user_action` with the resolved record ID, surface the returned QR/link and expiry, and keep the status pending until the record confirms completion.
6. Use the relevant task tool for immediate publication, rescheduling, cancellation or supported updates.

Failed or canceled Publish Tasks are not retried. Create a new Publish Flow to publish again.
```

</details>

**依据 3 · 源码核查**：[skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-workflows.md:20-24](https://github.com/yikart/AiToEarn/blob/5c327587468445ce7dfb9364212a5402a166f50d/skills/dsh-plugin-aitoearn/skills/aitoearn/references/mcp-workflows.md#L20-L24)

矩阵规则明确有独立记录重试条件。

```text
## 矩阵发布

1. 先读取 `get_matrix_publish_workflow_guide`。用 `list_matrix_publish_plans` 和 `get_matrix_publish_plan` 判断新建还是变更。
2. 核对内容形式、排期、账号、素材和计划状态。用 `validate_matrix_publish_plan_accounts` 确认目标账号可绑定。按需要绑定、登记素材、创建或导入草稿。用 `get_matrix_publish_plan_draft_stats` 确认可用草稿，再决定是否配置自动供稿。
3. 创建和启用分别处理。按工具审批要求启用、删除或重试。失败时先用 `list_matrix_publish_records` 看失败原因和状态，再按矩阵记录重试的条件处理。同一规则不适用于普通发布任务。
```

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
