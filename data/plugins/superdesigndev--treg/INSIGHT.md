# treg-dsh

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[6b65d59](https://github.com/superdesigndev/treg/tree/6b65d59f64f4a5138d9859c17aa01e31fecf9e83)

<!-- BEGIN META -->
[![GitHub ★ 11,024](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=11%2C024&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/superdesigndev/treg)
<!-- END META -->

> **功能**：把 treg 使用说明和可选 MCP 连接接入 DSH，供用户搜索工具目录、查价和发起调用。

> **亮点**：本地说明可以独立加载。接通服务后，可沿目录标识查询详情，并在响应丢失时尝试用调用编号找回记录。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：团队连接不自动提供逐人归属。没有匹配结果也不能据此断言没有扣费，必须核对实际账单。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 为什么能读到使用说明，却没有目录工具？](#detail-section-11)
  - [Q02 · 目录信息足以决定某个用户能花多少钱吗？](#detail-section-12)
  - [Q03 · 调用没拿到内容时，怎么区分无匹配、未完成和查询失败？](#detail-section-13)
  - [Q04 · 怎样判断是否值得替代供应商控制台？](#detail-section-14)
  - [Q05 · 把结果状态和费用放进同一份重试提示会改变决策吗？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：偶尔需要外部数据的团队，可以在 DSH 中按任务选择接口，并在使用前核对计价方式。

已接入固定供应商的团队可以继续在原控制台查价、执行和核账。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 使用说明 | 在宿主读取 Skill | 需能读取随包文件 |
| 远端工具 | 搜索目录和调用 | 受连接及部署约束 |
| 回查 | 按调用标识查已有记录 | 依赖服务支持与权限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH skills | 本地说明必需 | 注册提供者 | 无本地入口 |
| 宿主 MCP 客户端与账户授权 | 远端必需 | 连接托管服务 | 无法发现工具 |
| 组织和预算 | 付费任务需要 | 确认归属和支出 | 停止调用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核对组织与权限 | 确认可用预算 |
| 加载 | 宿主分别加载两行配置 | 分别确认说明和工具 |
| 选择 | 使用者核对详情 | 按计价单位估算 |
| 验收 | 对照调用编号和账单 | 不明时先回查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 账户及网络费用未知 | 核对提供方和授权 | 时间未测 |
| 持续使用 | 按实际接口单位收费 | 检查可用记录 | 当前报价未知 |
| 失败恢复 | 重新调用可能另计费用 | 核对历史与账单 | 回读时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 工具选择 | 目录和详情接口分开 | 实际命中率 |
| 历史恢复 | 可按编号查询 | 线上保留范围 |

> **思考**：团队连接不自动提供逐人归属。没有匹配结果也不能据此断言没有扣费，必须核对实际账单。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：本地说明可以独立加载。接通服务后，可沿目录标识查询详情，并在响应丢失时尝试用调用编号找回记录。[Q01](#research-q01) [Q03](#research-q03)

将本地说明与外部连接分开可保留离线阅读能力。服务版本可能先于随包说明变化，工具清单仍需回读。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

团队连接不自动提供逐人归属。没有匹配结果也不能据此断言没有扣费，必须核对实际账单。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用已有记录核对工具和账单，再决定是否用获准预算试一小批公开数据。归属或收费无法核实时暂停调用，退回原供应商。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

接入和仓内服务逻辑有源码依据，线上工具、实际收费及节省效果未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、dsh/cordis.patch.yml、dsh/index.js、src/treg/mcp.py、dsh/skills/treg/SKILL.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：区分根包与同仓后端，未连接托管服务或发起付费请求。
- 下一步：核对托管工具列表、已有任务回执和同编号账单，分别对照空结果与未完成任务。

**分析版本**

- **仓库**：[superdesigndev/treg](https://github.com/superdesigndev/treg)
- **版本号**：0.33.0（[固定提交 6b65d59](https://github.com/superdesigndev/treg/tree/6b65d59f64f4a5138d9859c17aa01e31fecf9e83)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在重试前并列原调用状态和费用，检验是否减少误付且没有漏掉必要查询。[Q05](#research-q05)

核对托管工具列表、已有任务回执和同编号账单，分别对照空结果与未完成任务。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 196 | 45891 | — | — | 493568 |
| .js | source | 81 | 9679 | 8402 | 1285 | — |
| .mjs | example | 1 | 342 | 289 | 21 | — |
| .md | example | 10 | 694 | — | — | 5983 |
| .ts | example | 2 | 344 | 304 | 13 | — |
| .js | example | 7 | 1072 | 852 | 172 | — |
| .ts | test | 35 | 2744 | 2446 | 109 | — |
| .ts | source | 22 | 1796 | 1358 | 273 | — |
| .mjs | source | 1 | 15 | 13 | 2 | — |
| .mjs | test | 1 | 271 | 246 | 16 | — |
| .md | test | 1 | 89 | — | — | 1946 |

</details>

**活跃度**

[![Issue 未关闭 81](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=81&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 47](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=47&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：偶发数据任务能否先比价再回读结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 为什么能读到使用说明，却没有目录工具？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

偶尔需要一批外部数据的团队，希望在同一个 DSH 任务中先选接口、核对单价，再取得可验证的记录。固定供应商的用户也可以用原控制台，未必需要再引入一个目录。根包补丁把本地说明和联网能力拆成两行。前者通过 skills 服务读取随包文件，缺少说明字段会让列表为空。后者由宿主 MCP 客户端连接托管地址，启动环境未提供所需授权时禁用。说明可见不代表网络、账户和工具发现已经可用。包内只有接入文件与说明，同仓 Python 服务不随这份 npm 清单安装。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:12-13](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/README.md#L12-L13)

项目主张按任务搜索和查价

```text
**Ask for the task, not the tool.** You do not need to know which vendor sells backlink data, or to
hold an account with them. Search for what you want to do, read the price, call it.
```

**依据 2 · 源码核查**：[package.json:6-15](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/package.json#L6-L15)

发布范围及入口

<details>
<summary>查看原文（10行）</summary>

```text
  "main": "dsh/index.js",
  "files": [
    "dsh/index.js",
    "dsh/cordis.patch.yml",
    "dsh/skills"
  ],
  "dsh": {
    "bundle": {
      "patch": "./dsh/cordis.patch.yml"
    }
```

</details>

**依据 3 · 源码核查**：[dsh/cordis.patch.yml:19-34](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/cordis.patch.yml#L19-L34)

分别挂载说明和远端连接

<details>
<summary>查看原文（16行）</summary>

```text
- insert:
    - id: treg-skill
      name: treg-dsh

    # The expression may NOT begin with `!`: YAML reads a second `!` after the
    # `!!js` tag as another tag property and the whole file fails to parse
    # ("duplication of a tag property"), taking the profile down with it.
    - id: treg-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      disabled: !!js (process.env.TREG_TOKEN ?? '') === ''
      config:
        serverName: treg
        transport: streamable-http
        url: https://treg.to/mcp/
        headers:
          Authorization: !!js '`Bearer ${process.env.TREG_TOKEN}`'
```

</details>

**依据 4 · 源码核查**：[dsh/index.js:66-78](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/index.js#L66-L78)

读取说明并列出

<details>
<summary>查看原文（13行）</summary>

```text
async function loadSkill(signal) {
  const content = await readFile(SKILL_BODY_URL, { encoding: 'utf8', signal })
  const description = readDescription(content)
  if (description === undefined) return undefined
  return { description, content }
}

const provider = {
  name: PROVIDER_NAME,
  async list(options = {}) {
    const skill = await loadSkill(options.signal)
    if (skill === undefined) return []
    return [{
```

</details>

**依据 5 · 源码核查**：[dsh/index.js:89-100](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/index.js#L89-L100)

提供正文

<details>
<summary>查看原文（12行）</summary>

```text
  async get(_candidate, options = {}) {
    const skill = await loadSkill(options.signal)
    if (skill === undefined) return undefined
    return {
      name: SKILL_NAME,
      description: skill.description,
      invocation: INVOCATION,
      provider: PROVIDER_NAME,
      source: 'bundled',
      resourceBase: RESOURCE_BASE,
      content: skill.content,
    }
```

</details>

**依据 6 · 源码核查**：[dsh/index.js:105-116](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/index.js#L105-L116)

接入宿主注册表

<details>
<summary>查看原文（12行）</summary>

```text
export const name = 'treg-skill'
/** The registry this plugin contributes to. */
export const inject = ['skills']

/**
 * Register the packaged treg skill on `ctx.skills`.
 *
 * @param {import('@deepseek-ai/cordis').Context} ctx - the plugin context.
 */
export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目录信息足以决定某个用户能花多少钱吗？

**研究主题**：贡献与相对优势、功能与机制、缺陷与关键质疑

#### 完整回答

同仓服务将目录搜索和单项详情暴露为团队接口。与只给出供应商网页相比，用户能沿工具标识从候选转到参数和调用。随包说明区分按次、按行和按目标计价，列表示例价格不能直接外推到批量任务。调用接口接受可选金额上限并传给实现，非正或非有限数值会被拒绝，通过检查的值转为路由请求头。这里只证明传参，不能据此断言所有供应商都按预期结算。

服务另从独立请求头读取最终用户。默认补丁只给团队连接配置授权，不能推断已经区分每位终端用户的用量。若任务必须逐人分账，应先由管理员核实实际归属。目录、路由和计费能力属于后端，插件的增量在于把说明和连接接到同一宿主。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:2562-2565](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L2562-L2565)

团队目录搜索

```text
async def catalog_search(query: str, ctx: Context, limit: int = 8, added_within_days: int | None = None,
                         sort: str | None = None, free: bool = False) -> TeamSearchOut:
    return await _run_catalog_search(query, ctx, limit, surface=_TEAM_SURFACE,
                                     added_within_days=added_within_days, sort=sort, free=free)
```

**依据 2 · 源码核查**：[src/treg/mcp.py:3100-3105](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L3100-L3105)

按标识读取详情

```text
async def catalog_get(
    endpoint_id: str, ctx: Context,
    limit: Annotated[int | None, Field(ge=1, le=200, description=(
        "For a routed `treg.` tool: how many providers to list. Default: the first few."))] = None,
) -> TeamCatalogGetOut:
    return await _catalog_get_impl(endpoint_id, ctx, surface=_TEAM_SURFACE, limit=limit)
```

**依据 3 · 源码核查**：[dsh/skills/treg/SKILL.md:213-218](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/skills/treg/SKILL.md#L213-L218)

作者区分计价单位

```text
- **Read the `cost` block, not only the headline.** `per_call` is flat. `unit: row` is priced per
  returned row, and its `~$/call` assumes a 20-row page. `unit: target`, `domain` or `keyword` is
  priced per thing you ask about: a body listing ten domains pays for ten.
- **For variable pricing**, `usd_range` shows a price span when available, and `price` (a sentence) is
  the cost to plan with; `usd_per_call` stays the list quote.
- **A hard ceiling per call:** `X-Treg-Route-Max-Cost: <usd>` (`max_cost_usd` over MCP) refuses a call
```

**依据 4 · 源码核查**：[src/treg/mcp.py:3523-3530](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L3523-L3530)

单次调用接受可选上限

```text
async def call(endpoint_id: str, params: dict | list | None = None,
               method: str | None = None, idempotency_key: str | None = None,
               query: dict | None = None, body: dict | list | str | None = None,
               headers: dict | None = None, content_type: str | None = None,
               form: dict | None = None, uploads: list[dict] | None = None,
               authorization_method: str | None = None,
               max_cost_usd: Annotated[StrictFloat | None, Field(description=MAX_COST_USD_DESCRIPTION)] = None,
               prior: Annotated[Any, Field(description=PRIOR_DESCRIPTION)] = None,
```

**依据 5 · 源码核查**：[src/treg/mcp.py:3546-3552](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L3546-L3552)

交给团队调用实现

```text
    return await _call_impl(
        endpoint_id, params=params, method=method, idempotency_key=idempotency_key,
        query=query, body=body, headers=headers, content_type=content_type,
        form=form, uploads=uploads,
        authorization_method=authorization_method, max_cost_usd=max_cost_usd, ctx=ctx,
        catalog_only=False, surface=_TEAM_SURFACE, allowed_methods=None, response_fields=response_fields,
    )
```

**依据 6 · 源码核查**：[src/treg/mcp.py:3752-3761](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L3752-L3761)

输入有效性约束

<details>
<summary>查看原文（10行）</summary>

```text
    if max_cost_usd is not None:
        if isinstance(max_cost_usd, bool) or not math.isfinite(max_cost_usd) or max_cost_usd <= 0:
            refused("invalid_max_cost")
            out_err = {"error": "max_cost_usd must be a finite positive number", "endpoint_id": endpoint_id}
            if surface is _TEAM_SURFACE:
                out_err["hint"] = ("Omit `max_cost_usd` for no ceiling, or pass a positive USD amount "
                                   "such as 0.05. Nothing was sent.")
            return out_err
        ceiling = repr(float(max_cost_usd))
        ceiling_header = "X-Treg-Route-Max-Cost"
```

</details>

**依据 7 · 源码核查**：[src/treg/mcp.py:3769-3774](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L3769-L3774)

冲突拒绝与写入上限

```text
                refused("max_cost_conflict")
                return {"error": f"max_cost_usd conflicts with the {ceiling_header} header",
                        "endpoint_id": endpoint_id}
        extra_headers = {name: value for name, value in extra_headers.items()
                         if name.lower() != ceiling_header.lower()}
        extra_headers[ceiling_header] = ceiling
```

**依据 8 · 源码核查**：[src/treg/mcp.py:1629-1632](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L1629-L1632)

终端用户来源

```text
def _inbound_end_user(ctx: Context) -> str | None:
    """The end user the MCP connection names, blank included: the API refuses a blank one."""
    return next((str(v) for k, v in (ctx.headers or {}).items() if k.lower() == "x-treg-end-user"), None)

```

**依据 9 · 源码核查**：[dsh/cordis.patch.yml:29-34](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/cordis.patch.yml#L29-L34)

默认连接配置

```text
      config:
        serverName: treg
        transport: streamable-http
        url: https://treg.to/mcp/
        headers:
          Authorization: !!js '`Bearer ${process.env.TREG_TOKEN}`'
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 调用没拿到内容时，怎么区分无匹配、未完成和查询失败？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

服务在回复处理时读取结果标记。团队接口遇到明确空结果会单列状态，已有费用字段时还可能提示查看实付。空结果不能当作免费，也不能当作网络失败。另一个入口允许使用调用标识回读，省略标识则列近期调用。查询先解析组织和成员，无法找到记录时返回读取错误。

若响应尚未存储且记录指向可轮询的异步任务，服务会建议查询任务状态；只有已存储的响应才进入正文提取。把业务结果、任务状态和历史读取分开，是避免盲目重发的可借鉴设计。它要求客户端保留调用标识，并能访问对应组织的记录。托管地址实际部署版本和记录保留时间仍需另验。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:3913-3913](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L3913-L3913)

处理服务回执

```text
    _call_result_guidance(out, r, ep, surface)
```

**依据 2 · 源码核查**：[src/treg/mcp.py:4244-4257](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L4244-L4257)

空匹配与费用提示

<details>
<summary>查看原文（14行）</summary>

```text
def _call_result_guidance(out: dict[str, Any], r: httpx.Response, ep: dict | None,
                          surface: _SurfacePolicy) -> None:
    empty = r.headers.get("X-Treg-Result-State") == "empty"
    if empty:
        if surface is _TEAM_SURFACE:
            out["result_state"] = "empty"
        if not out.get("hint") and not out.get("replayed"):
            message = ("The provider accepted the request and found no match."
                       if r.status_code >= 400 else "The provider returned no match.")
            if r.status_code >= 400 and (means := ((ep or {}).get("miss") or {}).get("means")):
                message += f" {means.rstrip('.')}."
            if "cost_usd" in out:
                message += " cost_usd shows what was billed."
            out["hint"] = message
```

</details>

**依据 3 · 源码核查**：[src/treg/mcp.py:5598-5602](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L5598-L5602)

回读入口

```text
async def call_result(ctx: Context, call_id: str = "", limit: int = 10, offset: int = 0,
                      max_chars: int = MCP_RESULT_PAGE_CHARS, fields: list[str] | None = None,
                      max_items: Annotated[int | None, BeforeValidator(_coerce_max_items)] = None) -> CallResultOut:
    return await _call_result_impl(call_id, limit, ctx, offset=offset, max_chars=max_chars,
                                   fields=fields, max_items=max_items)
```

**依据 4 · 源码核查**：[src/treg/mcp.py:5425-5449](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L5425-L5449)

组织检查、历史查询与错误

<details>
<summary>查看原文（25行）</summary>

```text
        if call_id and not _plain_id(call_id):
            outcome = "invalid_id"
            return {"error": "call_id must be the call_id a call returned, or a row id from this list"}
        envelope_limit = _result_envelope_bytes(ctx)
        grant = await _grant(token)
        _, slug, problem = await _resolve_org(grant)
        if problem:
            outcome = "org_error"
            return _team_org_problem(problem, _TEAM_SURFACE)
        try:
            caller = await _member(grant, slug)
        except HTTPException as exc:
            return {"error": "could not read the call" if call_id else "could not list recent calls",
                    "detail": _refusal(exc)}
        end_user = _caller_end_user.get()
        if call_id:
            status, body = await _call_history(caller, end_user, call_id, offset=0 if projected else start,
                                               limit=RESULT_PAGE_MAX_CHARS if projected else max_chars)
        else:
            status, body = await _call_history(caller, end_user, None, limit=max(1, min(limit, 50)))
        if status != 200:
            if status == 404:
                outcome = "not_found"
            return {"error": "could not read the call" if call_id else "could not list recent calls",
                    "detail": body}
```

</details>

**依据 5 · 源码核查**：[src/treg/mcp.py:5454-5465](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L5454-L5465)

未完成时的状态提示

<details>
<summary>查看原文（12行）</summary>

```text
            matched_call_id = body.get("call_ref")
            missing, truncated = [], []
            stored = body.get("stored")
            if stored is False and body.get("note") == "not stored yet: the async task is still pending":
                candidate = _task_submission_id(body.get("call_ref") or call_id)
                if candidate:
                    task = await tasks_app.find(candidate, caller.org_id, caller.membership.pinned_tags, end_user)
                    if task is not None and tasks_app.pollable(task):
                        body["note"] += f". Call task_status(call_id={candidate!r}) to check it."
            response = (body.get("response") or {}) if stored else {}
            text = response.get("body_text")
            if projected and stored:
```

</details>

**依据 6 · 源码核查**：[src/treg/mcp.py:5858-5859](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L5858-L5859)

任务查询实现入口

```text
async def task_status(call_id: str, ctx: Context) -> Annotated[CallToolResult, TaskStatusOut]:
    out = jsontext.scrub_surrogates(await _task_status_impl(call_id, ctx))
```

#### 缺口

- 托管服务是否提供同版回读和轮询工具未知
  **影响**：不能以源码保证线上可恢复
  **进一步探讨**：由获准团队核对工具列表，并用已有调用编号回查状态和账单

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断是否值得替代供应商控制台？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

适合先拿有已知答案的公开数据任务做小范围比对。首次核对组织、目录工具和允许发送的参数，持续记录计价单位、实际到账记录与字段完整度。遇到响应丢失先查已有调用，查不到就暂停并让负责人确认账单。把接口费用、模型费用和人工核验时间分列，按去重后符合要求的记录衡量。若已有接口稳定、团队不能分账或结果需频繁返工，停用该配置的远端连接，保留原始调用编号并回到现有接口。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/skills/treg/SKILL.md:107-110](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/skills/treg/SKILL.md#L107-L110)

随包说明建议先回读

```text
- call it → `call` with the tool id, or `<tool-name>/<path>` for one of the team's own tools. Use
  `call_media` with `body` only for raw `audio/*` responses; JSON that carries audio is `call`.
- an answer you never received → `call_result` lists the team's latest calls and reads a finished
  one's answer; check it before calling again. For a long answer, follow `page.note`.
```

**依据 2 · 源码核查**：[dsh/skills/treg/SKILL.md:213-217](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/skills/treg/SKILL.md#L213-L217)

计价口径不同

```text
- **Read the `cost` block, not only the headline.** `per_call` is flat. `unit: row` is priced per
  returned row, and its `~$/call` assumes a 20-row page. `unit: target`, `domain` or `keyword` is
  priced per thing you ask about: a body listing ten domains pays for ten.
- **For variable pricing**, `usd_range` shows a price span when available, and `price` (a sentence) is
  the cost to plan with; `usd_per_call` stays the list quote.
```

**依据 3 · 源码核查**：[dsh/cordis.patch.yml:26-32](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/dsh/cordis.patch.yml#L26-L32)

远端行独立启用条件

```text
    - id: treg-mcp
      name: '@deepseek-ai/dsh-mcp-client'
      disabled: !!js (process.env.TREG_TOKEN ?? '') === ''
      config:
        serverName: treg
        transport: streamable-http
        url: https://treg.to/mcp/
```

#### 缺口

- 当前单价和合格记录比例未核实
  **影响**：没有证据证明替代原接口更省钱
  **进一步探讨**：比较同一批目标的实付金额、合格数量和人工核查时间

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 把结果状态和费用放进同一份重试提示会改变决策吗？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

空结果与仍在处理的任务需要不同动作。可以在准备再次调用前并列显示原编号、存储状态和已知费用，缺失费用保持未知。比起让人分开查历史与账单，这可能减少重复付费，也可能阻碍必要的第二次查询。以脱敏历史样例对照当前流程和提示原型，分别统计重复调用、漏掉必要重试和决策时间。重复调用不降或漏查增加时否决。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:4250-4257](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L4250-L4257)

空结果仍可能展示收费信息

```text
        if not out.get("hint") and not out.get("replayed"):
            message = ("The provider accepted the request and found no match."
                       if r.status_code >= 400 else "The provider returned no match.")
            if r.status_code >= 400 and (means := ((ep or {}).get("miss") or {}).get("means")):
                message += f" {means.rstrip('.')}."
            if "cost_usd" in out:
                message += " cost_usd shows what was billed."
            out["hint"] = message
```

**依据 2 · 源码核查**：[src/treg/mcp.py:5456-5463](https://github.com/superdesigndev/treg/blob/6b65d59f64f4a5138d9859c17aa01e31fecf9e83/src/treg/mcp.py#L5456-L5463)

待处理与已存储的差异

```text
            stored = body.get("stored")
            if stored is False and body.get("note") == "not stored yet: the async task is still pending":
                candidate = _task_submission_id(body.get("call_ref") or call_id)
                if candidate:
                    task = await tasks_app.find(candidate, caller.org_id, caller.membership.pinned_tags, end_user)
                    if task is not None and tasks_app.pollable(task):
                        body["note"] += f". Call task_status(call_id={candidate!r}) to check it."
            response = (body.get("response") or {}) if stored else {}
```

#### 缺口

- 缺少操作者对照数据
  **影响**：不能作为当前节省依据
  **进一步探讨**：按空结果、待完成和记录缺失分层比较

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
