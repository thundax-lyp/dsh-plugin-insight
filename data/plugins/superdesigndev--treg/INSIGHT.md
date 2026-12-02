# Treg DSH 工具接入

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[f02d71b](https://github.com/superdesigndev/treg/tree/f02d71bb174b2c6cbb352b4fd0c247860286e055)

<!-- BEGIN META -->
[![GitHub ★ 9,992](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C992&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/superdesigndev/treg)
<!-- END META -->

> **功能**：在 DSH 注册 Treg 指南与可选 MCP 连接，查询团队工具目录、调用服务并查看调用结果。

> **亮点**：把目录和团队调用的操作路径接进 DSH。新版结果读取能把超时后的对账放在第二次调用前。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：挂载成功、提供者实际执行、费用已记录与回复可读是多种状态。超时后的二次调用需要独立核对。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 哪些跨供应商任务适合先用 DSH 组合包，接线在何处？](#detail-section-11)
  - [Q02 · 经过目录选择后，工具请求和费用受哪一层控制？](#detail-section-12)
  - [Q03 · 调用超时后，为什么应先读同一调用的结果？](#detail-section-13)
  - [Q04 · 什么时候值得只读试用，如何比较自动提醒与人工对账？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多供应商和团队接口的维护者需要获授权地找到合适查询，并在断线后核对已有结果。

直接调用一个经过审核的供应商 API，人工维护接入说明和对账。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 团队目录 | 找到可使用的接口及参数 | 需要明确团队授权 |
| 主机连接 | 让模型访问托管工具 | 依赖宿主和供应方 |
| 结果恢复 | 按团队和调用号查询已有结果 | 可能无存档或未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Skill 和 MCP 服务 | 必需 | 加载本地指南和连接 | 只读文档或回直连 |
| 已授权团队与可信服务 | 工具必需 | 执行和查结果 | 停止调用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核准 | 管理员先确定账号、工具、预算 | 允许范围明确 |
| 查询 | 用户核对只读结果 | 能关联业务与费用 |
| 复核 | 发生超时先查已有结果 | 未知时人工处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 服务和供应商资源 | 核账户及许可 | 金额未测 |
| 持续 | 实际用量与留存 | 对账和读取结果 | 单耗无对照 |
| 失败恢复 | 保留原服务路径 | 人工核对终态和退出 | 取消和追回需按服务核证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 请求恢复 | 有按团队查询与分页 | 存留和托管部署内容 |
| 统一目录入口 | 可安装独立 Skill 和 MCP 行 | 效率及真实供应量 |

> **思考**：挂载成功、提供者实际执行、费用已记录与回复可读是多种状态。超时后的二次调用需要独立核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把目录和团队调用的操作路径接进 DSH。新版结果读取能把超时后的对账放在第二次调用前。[Q01](#research-q01) [Q03](#research-q03)

插件的两行独立生效。服务端将组织限流、执行和对账分别处理，重放受有效窗口约束。

<a id="detail-section-5"></a>

### 1.4 主要限制

挂载成功、提供者实际执行、费用已记录与回复可读是多种状态。超时后的二次调用需要独立核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在已授权项目试一次只读调用。发生异常时将已知结果和费用分别核对，按许可和服务回执决定是否继续。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认 DSH 接线与服务参考实现。真实托管部署、账单和团队边界未执行。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、dsh/cordis.patch.yml、dsh/index.js、docs/DSH-PLUGIN.md、src/treg/mcp.py、src/treg/routers/call.py、src/treg/application/call/idempotency.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态核查，不调用 SaaS、真实账号或付费接口。
- 下一步：用模拟服务回收相同调用与中断响应，观察是否提供确定的读回和独立账务。

**分析版本**

- **仓库**：[superdesigndev/treg](https://github.com/superdesigndev/treg)
- **版本号**：0.33.0（[固定提交 f02d71b](https://github.com/superdesigndev/treg/tree/f02d71bb174b2c6cbb352b4fd0c247860286e055)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将调用号、已知终态和存档可读性一并显示，比较能否减少超时后的错误重试。[Q04](#research-q04)

用模拟服务回收相同调用与中断响应，观察是否提供确定的读回和独立账务。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 179 | 40539 | — | — | 430729 |
| .js | source | 75 | 8563 | 7187 | 1424 | — |
| .mjs | example | 1 | 342 | 289 | 21 | — |
| .md | example | 9 | 367 | — | — | 2798 |
| .ts | example | 2 | 344 | 304 | 13 | — |
| .js | example | 7 | 1072 | 852 | 172 | — |
| .ts | test | 35 | 2591 | 2306 | 105 | — |
| .ts | source | 19 | 1233 | 947 | 186 | — |
| .mjs | source | 1 | 15 | 13 | 2 | — |
| .md | test | 1 | 90 | — | — | 2000 |

</details>

**活跃度**

[![Issue 未关闭 58](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=58&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 32](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=32&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Treg DSH 组合包怎样衔接托管权限、工具调用和超时后的结果对账，如何区分插件与服务行为？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些跨供应商任务适合先用 DSH 组合包，接线在何处？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要在同一团队挑选多个已授权的查询接口，并核对参数、价格和结果的维护者，可用包里的技能代替手工分散读文档。根 package.json 的实际 npm 单元是 treg-dsh；技能入口直接注册 provider。另一个由宿主管理的 MCP 客户端行仅在已有团队访问配置时打开，指到托管服务。没有团队授权时仍可阅读技能，但不能由此判断工具可调用。Python 后台是不同运行面，本地启动库或摘录一段提示都不自动建立 DSH 服务连接。显著增量应归属于组合，不把后台供应商能力算成本包实现。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-15](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/package.json#L2-L15)

根 npm 单元及 DSH 发布路径。

<details>
<summary>查看原文（14行）</summary>

```text
  "name": "treg-dsh",
  "version": "0.33.0",
  "type": "module",
  "description": "OpenRouter for tools - 4,000+ agent-friendly tools, pay for the usage, not subscription",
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

**依据 2 · 源码核查**：[dsh/index.js:104-116](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/dsh/index.js#L104-L116)

真实 Skill 注册。

<details>
<summary>查看原文（13行）</summary>

```text
/** Cordis plugin name. */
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

**依据 3 · 源码核查**：[dsh/cordis.patch.yml:19-34](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/dsh/cordis.patch.yml#L19-L34)

技能行与可选托管 MCP 行。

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

**依据 4 · 作者声明**：[docs/DSH-PLUGIN.md:14-28](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/docs/DSH-PLUGIN.md#L14-L28)

作者说明宿主装载和授权边界。

<details>
<summary>查看原文（15行）</summary>

```text
## Why there is no manifest

dsh reads no `plugin.json`. It installs an **npm package whose `package.json` declares
`dsh.bundle`**, pointing at a `cordis.patch.yml` config layer, and appends that bundle to the
profile's `dsh.profile.bundles` list. Layers compose in list order, so a user can override any row
we ship from their own profile patch without touching this package
([publish.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.md)).

`dsh/skills/treg/SKILL.md` is generated by `scripts/build_plugin.py`; never edit it.

## The MCP row is disabled until there is a token

`@deepseek-ai/dsh-mcp-client` builds its Streamable HTTP transport with
`requestInit.headers` and no `authProvider`, so it runs no OAuth even though its MCP SDK can. So a
row registered before there is a token would be always-on tools that 401 on every call. A dsh row
```

</details>

#### 缺口

- 实际托管目录条目、账号授权与宿主能力差异未知
  **影响**：包挂载不能替代权限测试
  **进一步探讨**：仅用模拟服务核对有无授权配置时的宿主工具面。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 经过目录选择后，工具请求和费用受哪一层控制？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

模型面先把工具标识、表面限制和团队授权交给服务。在固定服务器参考实现，MCP 没有有效请求身份时返回连接提示，也会拒绝不符合工具目录规则的项目。有效请求通过目录或团队调用路由提交到同一服务器流程，归到调用者的组织调度、执行和结果记录。插件不直接控制远端供应方调用、价格、预留资金或后台数据治理。可减少不同连接的工作入口，实际授权、服务路由和商业结果需逐个查证。使用自托管服务时还需明确指向哪个服务以及本地数据、更新与保留责任，包里的默认连接不因此自动改变。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:1897-1929](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/mcp.py#L1897-L1929)

MCP 服务端身份、目录与适用入口。

<details>
<summary>查看原文（33行）</summary>

```text
async def _call_impl(endpoint_id: str, params: dict | list | None = None,
                     method: str | None = None, idempotency_key: str | None = None,
                     query: dict | None = None, body: dict | list | str | None = None,
                     headers: dict | None = None, content_type: str | None = None,
                     form: dict | None = None, uploads: list[dict] | None = None,
                     authorization_method: str | None = None,
                     max_cost_usd: float | None = None,
                     ctx: Context = None, *, catalog_only: bool,
                     allowed_methods: frozenset[str] | None,
                     surface: _SurfacePolicy) -> CallOut:
    token = _bearer(ctx) if ctx else ""
    if not token:
        return _need_token()
    if _leaves_route(endpoint_id):
        return _UNSAFE_ID_ERROR | {"endpoint_id": endpoint_id}

    # BOTH halves answer here, exactly as `treg call` does: `/call/{rest}` resolves a team's own tool
    # first and falls back to a catalog id, so an org tool always wins over the catalog. Refusing
    # anything absent from the catalog would make `my_tools` a list the agent could see and never call.
    cat = catalog_store.load()
    ep = cat.by_id.get(endpoint_id)
    if surface.hides(ep):
        return {"error": f"{endpoint_id} is not available here: {_DIRECTORY_HIDDEN_NOTE}",
                "endpoint_id": endpoint_id}
    # A hub tool (a maker's tool made of tools, `<team-slug>.<name>[@N]`) is neither a catalog id
    # nor `<tool>/<path>`; the server resolves it last on /call/. Let it through as a POST with
    # the inputs as the JSON body.
    from .application import hub as hub_app
    is_hub = (ep is None and not catalog_only and hub_app.enabled()
              and hub_app.is_hub_id_shape(endpoint_id))
    if ep is None and not is_hub and (catalog_only or "/" not in endpoint_id):
        near = catalog_store.near_ids(endpoint_id, cat)
        return {"error": f"unknown endpoint {endpoint_id!r}",
```

</details>

**依据 2 · 源码核查**：[src/treg/mcp.py:2111-2122](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/mcp.py#L2111-L2122)

代理路由、回执标识与重放状态。

<details>
<summary>查看原文（12行）</summary>

```text
        route = "/catalog/call" if catalog_only else "/call"
        r = await client.request(method, _call_url(route, endpoint_id), **kw)

    out: dict[str, Any] = {"status": r.status_code, "endpoint_id": endpoint_id, "body": _body(r)}
    if retry_after := r.headers.get("Retry-After"):
        out["retry_after"] = retry_after
    if call_id := r.headers.get("X-Treg-Call-Id"):
        out["call_id"] = call_id
    if r.headers.get("X-Treg-Idempotent-Replay") == "true":
        out["replayed"] = True
        out["hint"] = ("this is the stored answer from the earlier call with the same "
                       "idempotency_key — nothing was charged for it")
```

</details>

**依据 3 · 源码核查**：[src/treg/routers/call.py:587-610](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/routers/call.py#L587-L610)

可信调用者进入组织限流及执行。

<details>
<summary>查看原文（24行）</summary>

```text
    request.state.call_ref = context.call_ref
    request.state.call_context = context
    slot = None
    upstream = None
    streaming = False
    try:
        # Caller is trusted; every root HTTP/MCP call enters here, routing children do not.
        snapshot = await org_flow_control.check(caller.org_id, context.call_ref)
        slot = await org_concurrency.acquire(
            caller.org_id, limit=snapshot.max_in_flight if snapshot else None,
            version=snapshot.version if snapshot else 0,
            rate_limit=snapshot.rate_limit if snapshot else None)
        upstream = await execute_call(context, request.app.state.http)
        if slot is not None:
            upstream.close = org_concurrency.cleanup_once(upstream.close)
        response = await finish(request, context, upstream, rest)
        if slot is not None and isinstance(response, StreamingResponse):
            response = _LeasedStreamingResponse(response, slot, upstream.close)
            streaming = True  # The ASGI response now owns cleanup and slot release.
        return response
    except (org_concurrency.AdmissionRejected, org_flow_control.PauseRejected) as exc:
        request.state.call_failure = exc
        raise HTTPException(status_code=exc.status_code, detail=exc.detail,
                            headers={"Retry-After": str(exc.retry_after_s)}) from exc
```

</details>

**依据 4 · 作者声明**：[README.md:342-365](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/README.md#L342-L365)

作者区分自托管开发环境。

<details>
<summary>查看原文（24行）</summary>

````text
# Part 2 · Self-hosting & development

## Run it locally

One command (needs `tmux` + [`uv`](https://docs.astral.sh/uv/); it syncs the venv itself):

```bash
scripts/dev-local.sh up        # server on http://localhost:18790, dev-safe settings
```

That runs the server in tmux with hot-reload, its own sqlite DB (`treg-dev.db`), and email OTP dev
mode (sign-in codes shown on the page — no mail sender needed). Day-to-day:

```bash
scripts/dev-local.sh cli login   # sandboxed CLI: never touches your real ~/.treg/config.json
scripts/dev-local.sh logs        # server output          · status / restart / down
scripts/dev-local.sh reset       # wipe the dev DB + CLI sandbox for a fresh start
```

Or run the server directly, without tmux:

```bash
bash scripts/build-dashboard.sh # Node 22.12+ and npm; build the Dashboard
uv sync                        # create the venv from uv.lock (pulls the server deps for dev)
````

</details>

#### 缺口

- 未检查托管运行版本与列出的授权、价格或日志
  **影响**：源码中的机制不能视为现网收费依据
  **进一步探讨**：以固定成本沙盒合同和服务方独立账单分别验证。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 调用超时后，为什么应先读同一调用的结果？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

与上一成功记录相比，技能明确加入按团队查询近期调用或分页读回复，当前服务器的 call_result 根据已认证组织读记录及保留结果。客户端超时不表示服务端从未执行。相同调用者标签在有效窗口可读取已完成记录，仍执行时报告在途。长期停留的记录会依据后台账务和已知状态区分已扣款但答复缺失或结果未知，归档读取失败也不会自行重发。窗口到期后标签可能回收；因此这种机制只约束有限时段和身份，不保证全局恰好一次。供应方副作用、实际账单与已存回复需要分别核对。新调用应有独立的人为决定。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:2358-2387](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/mcp.py#L2358-L2387)

调用对账的团队范围和分页。

<details>
<summary>查看原文（30行）</summary>

```text
async def _call_result_impl(call_id: str, limit: int, ctx: Context, *, offset: int = 0,
                            max_chars: int = MCP_RESULT_PAGE_CHARS) -> CallResultOut:
    token = _bearer(ctx)
    if not token:
        return _need_token()
    from .api import RESULT_PAGE_MAX_CHARS  # deferred, as in `_api`

    url = _segment_url("/calls", call_id) if call_id else None
    if call_id and url is None:
        return {"error": "call_id must be the call_id a call returned, or a row id from this list"}
    async with _api(token) as client:
        org_id, slug, problem = await _resolve_org(client)
        if problem:
            return problem
        headers = {"X-Treg-Org": slug or ""}
        if url is not None:
            r = await client.get(f"{url}/result", headers=headers, params={
                "offset": max(0, offset), "limit": max(1, min(max_chars, RESULT_PAGE_MAX_CHARS))})
        else:
            r = await client.get("/calls", params={"limit": max(1, min(limit, 50))}, headers=headers)
    body = _body(r)
    if r.status_code != 200:
        return {"error": "could not read the call" if call_id else "could not list recent calls",
                "detail": body}
    if url is not None:
        return {"team": slug, "page": _result_page(body, call_id), "result": _response_first(body)}
    rows = body if isinstance(body, list) else []
    return {"team": slug, "calls": [
        {"call_id": c.get("call_ref"), **{k: c.get(k) for k in _RECENT_CALL_FIELDS if k != "call_ref"}}
        for c in rows]}
```

</details>

**依据 2 · 源码核查**：[src/treg/application/call/idempotency.py:228-258](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/application/call/idempotency.py#L228-L258)

有效窗口、重放与在途。

<details>
<summary>查看原文（31行）</summary>

```text
                             surface: str | None = None) -> IdempotentReplay | None:
    """The stored answer for this caller's label, or None if there is nothing to replay.

    Returns a real response, so the provider is never reached and no money moves. That is the whole
    point: merely skipping the second CHARGE would still make the second upstream call, which means
    still paying the provider and simply absorbing the double cost ourselves.
    """
    row = (await db.execute(select(IdempotentCall).where(
        IdempotentCall.membership_id == caller.membership.id,
        IdempotentCall.key == key))).scalar_one_or_none()
    if row is None:
        return None
    if row.expires_at < datetime.now(timezone.utc).replace(tzinfo=None):
        # Past its window: the label is free again, and the call proceeds normally.
        await db.delete(row)
        await db.commit()
        return None
    _check_same_request(row, key, fingerprint, raw_fingerprint, surface)
    if (row.status != "done" and row.call_ref
            and row.created_at < _utcnow() - timedelta(seconds=IDEMPOTENCY_STALE_PENDING_S)):
        resolved = await _resolve_stale_claim(row, caller, db)
        if resolved is not None:
            return resolved
    if row.status != "done" or row.response_status is None:
        # Still in flight. The first call is talking to the provider right now; telling the caller to
        # retry is honest and cheap, and it is what stops the second one duplicating the spend.
        raise _in_progress(key, row.call_ref)
    # A trimmed row names its archive entry instead of carrying bytes. Not read here: this runs
    # inside the request's session, and the read can go to object storage.
    trimmed = row.response_body is None and bool(row.archive_content_hash)
    return IdempotentReplay(
```

</details>

**依据 3 · 源码核查**：[src/treg/application/call/idempotency.py:373-410](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/application/call/idempotency.py#L373-L410)

未知结果和失去回复的分支。

<details>
<summary>查看原文（38行）</summary>

```text
async def _resolve_stale_claim(row: IdempotentCall, caller: Caller, db: AsyncSession):
    """Close an abandoned lease with a stored terminal answer; never run the key again.

    An open hold or a pending async task means the owner or its worker is not done: 409 (None
    here). Otherwise the answer is a stored 410, so every later retry gets the same reply:
    `idempotency_response_lost` with the charge when the owner's money shows one (the answer was
    paid for but not kept), else `idempotency_outcome_unknown`. The claim is never handed to a new
    call: a lease that stopped renewing does not prove its owner stopped, and a second run under
    the same key is exactly the double charge this table exists to prevent. A new key calls again.

    The write is a compare-and-swap on the lease as read (owner AND `created_at`): a renewal or
    another retry in between wins, and this one answers 409 on the fresh state.
    """
    started = row.expires_at - timedelta(seconds=IDEMPOTENCY_WINDOW_S)
    lifetime_end = row.created_at + timedelta(seconds=IDEMPOTENCY_LEASE_RENEW_S + 60)
    money = await _money_of(db, caller.org_id, row.call_ref, started, lifetime_end)
    if money["in_flight"]:
        return None
    label, owner, charged = _idem_display(row.key), row.call_ref, max(0, money["charged"])
    if charged:
        detail = {"error": "idempotency_response_lost", "call_id": owner, "charged_micro": charged,
                  "message": (f"the call with Idempotency-Key {label!r} completed and was charged, but "
                              f"its response was not retained. GET /calls/{owner}/result may still "
                              "have it; send a new key to call again.")}
    else:
        detail = {"error": "idempotency_outcome_unknown", "call_id": owner,
                  "message": (f"the call with Idempotency-Key {label!r} stopped before its outcome was "
                              f"recorded and may have reached the provider. GET /calls/{owner} shows "
                              "what it cost; send a new key to call again.")}
    body = json.dumps({"detail": detail}, separators=(",", ":")).encode()
    won = (await db.execute(update(IdempotentCall).where(
        IdempotentCall.id == row.id, IdempotentCall.status == "pending",
        IdempotentCall.call_ref == owner, IdempotentCall.created_at == row.created_at,
    ).values(status="done", response_status=410, response_body=body,
             response_media_type="application/json", charged_micro=charged,
    # A lost swap must not paint the loaded row as done: the caller re-reads it as a 409.
    ).execution_options(synchronize_session=False))).rowcount == 1
    await db.commit()
```

</details>

**依据 4 · 源码核查**：[src/treg/application/call/idempotency.py:478-501](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/application/call/idempotency.py#L478-L501)

从历史归档读回，失败保留终态。

<details>
<summary>查看原文（24行）</summary>

```text
async def resolve_archived_replay(replay: IdempotentReplay, key: str) -> IdempotentReplay:
    """A trimmed row's answer, read back from the archive (hash-checked there). Call it with NO
    session held: `archive.answer_bytes` takes its own short session, then reads object storage.
    When the bytes are gone the answer is the same 410 as an answer never kept; the key is not run
    again, which would be a second charge. Never raises."""
    if replay.archive is None:
        return replay
    try:
        body = await archive.answer_bytes(*replay.archive)
    except Exception:  # a failed read is the 410 below, never a 500
        logging.getLogger("treg.idempotency").warning(
            "idempotency %s: archived answer unreadable", _idem_display(key), exc_info=True)
        body = None
    if body is not None:
        return IdempotentReplay(body=body, status_code=replay.status_code, media_type=replay.media_type,
                                charged_micro=replay.charged_micro, call_ref=replay.call_ref)
    detail = {"error": "idempotency_response_lost", "call_id": replay.call_ref,
              "charged_micro": replay.charged_micro,
              "message": (f"the call with Idempotency-Key {_idem_display(key)!r} completed and was charged, "
                          f"but its response could not be read back. GET /calls/{replay.call_ref}/result may "
                          "still have it; send a new key to call again.")}
    return IdempotentReplay(body=json.dumps({"detail": detail}, separators=(",", ":")).encode(),
                            status_code=410, media_type="application/json",
                            charged_micro=replay.charged_micro, call_ref=replay.call_ref)
```

</details>

#### 缺口

- 托管版本、保留期及故障后供应方结果未核
  **影响**：合格结果无法仅由某一条状态证明
  **进一步探讨**：在模拟服务尝试完成、仍执行和丢失存档三类正常对账。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得只读试用，如何比较自动提醒与人工对账？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

已经获团队授权、反复维护接口的开发者可以从结果可独立复核的一次只读查询入手，先记录调用身份和价目，再对照服务商的实物结果或测试数据。这比马上重试更容易排查重复账务。投入包括配置服务及数据授权、供应商实际费用、维护目录和错账复核。托管或自托管均应核停用后能否撤掉访问、读取遗留结果和管理留存。可比较在断线时向操作者同时显示调用号、已知终态与可用回复的设计，观察误重试是否减少。其效果若不如人工核对，就保持直接调用或原生工具。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:2390-2405](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/mcp.py#L2390-L2405)

新工具明确表达恢复结果语义。

<details>
<summary>查看原文（16行）</summary>

```text
@mcp.tool(
    description=(
        "Recover a call you already made, typically one whose answer never reached you (your client "
        "timed out or the connection dropped while treg finished it). Without `call_id`: this team's "
        "latest calls, newest first, each with its call_id, endpoint, status, charge and whether an "
        "answer is stored (`has_result`). With `call_id`: what that call asked and what came back. "
        "A long answer comes in pages of `max_chars` characters: `page` says how long it is and "
        "which `offset` reads the next page. "
        "Reading costs nothing; check here before calling again, so a finished call is not paid twice."
    ),
    annotations=_READS,
    structured_output=True
)
async def call_result(ctx: Context, call_id: str = "", limit: int = 10, offset: int = 0,
                      max_chars: int = MCP_RESULT_PAGE_CHARS) -> CallResultOut:
    return await _call_result_impl(call_id, limit, ctx, offset=offset, max_chars=max_chars)
```

</details>

**依据 2 · 源码核查**：[src/treg/application/call/idempotency.py:373-399](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/src/treg/application/call/idempotency.py#L373-L399)

对账所需不同终态。

<details>
<summary>查看原文（27行）</summary>

```text
async def _resolve_stale_claim(row: IdempotentCall, caller: Caller, db: AsyncSession):
    """Close an abandoned lease with a stored terminal answer; never run the key again.

    An open hold or a pending async task means the owner or its worker is not done: 409 (None
    here). Otherwise the answer is a stored 410, so every later retry gets the same reply:
    `idempotency_response_lost` with the charge when the owner's money shows one (the answer was
    paid for but not kept), else `idempotency_outcome_unknown`. The claim is never handed to a new
    call: a lease that stopped renewing does not prove its owner stopped, and a second run under
    the same key is exactly the double charge this table exists to prevent. A new key calls again.

    The write is a compare-and-swap on the lease as read (owner AND `created_at`): a renewal or
    another retry in between wins, and this one answers 409 on the fresh state.
    """
    started = row.expires_at - timedelta(seconds=IDEMPOTENCY_WINDOW_S)
    lifetime_end = row.created_at + timedelta(seconds=IDEMPOTENCY_LEASE_RENEW_S + 60)
    money = await _money_of(db, caller.org_id, row.call_ref, started, lifetime_end)
    if money["in_flight"]:
        return None
    label, owner, charged = _idem_display(row.key), row.call_ref, max(0, money["charged"])
    if charged:
        detail = {"error": "idempotency_response_lost", "call_id": owner, "charged_micro": charged,
                  "message": (f"the call with Idempotency-Key {label!r} completed and was charged, but "
                              f"its response was not retained. GET /calls/{owner}/result may still "
                              "have it; send a new key to call again.")}
    else:
        detail = {"error": "idempotency_outcome_unknown", "call_id": owner,
                  "message": (f"the call with Idempotency-Key {label!r} stopped before its outcome was "
```

</details>

**依据 3 · 作者声明**：[docs/DSH-PLUGIN.md:24-28](https://github.com/superdesigndev/treg/blob/f02d71bb174b2c6cbb352b4fd0c247860286e055/docs/DSH-PLUGIN.md#L24-L28)

授权与工具挂载分开。

```text
## The MCP row is disabled until there is a token

`@deepseek-ai/dsh-mcp-client` builds its Streamable HTTP transport with
`requestInit.headers` and no `authProvider`, so it runs no OAuth even though its MCP SDK can. So a
row registered before there is a token would be always-on tools that 401 on every call. A dsh row
```

#### 缺口

- 接口服务业绩、实际成本及试用节时无独立测量
  **影响**：建议仅限具授权的可复核低影响使用
  **进一步探讨**：比较同一批模拟错误的重复率和人工核对时间。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
