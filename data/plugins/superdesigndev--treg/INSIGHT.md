# Treg DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[2821a9d](https://github.com/superdesigndev/treg/tree/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6)

<!-- BEGIN META -->
[![GitHub ★ 10,430](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C430&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/superdesigndev/treg)
<!-- END META -->

> **功能**：在 DSH 加载工具目录 Skill，并通过 MCP 按需调用托管工具服务。

> **亮点**：把目录和既有调用结果回读取到同一宿主操作里，并能标明空结果。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：默认组合没有最终用户字段；有账单或实际结果才可判断查询状态。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 什么能力随 DSH 根包开启？](#detail-section-11)
  - [Q02 · Managed Auth 是连接边界还是工具参数？](#detail-section-12)
  - [Q03 · 空结果和超时之后怎样确认费用与状态？](#detail-section-13)
  - [Q04 · 怎样判断值得用于公开信息检索？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：做公开数据研究的人希望在对话找工具、读条件和回查一次查询。[Q01](#research-q01)

直接连已有供应商，在表格或控制台人工对账。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| Skill | 工具选择 | 本机装配 |
| MCP | 运行目录工具 | 需要托管授权 |
| 回查 | 读已有结果和成本提示 | 以实际服务为准 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH Skills | 是 | 挂载规则 | 不可读取本机 Skill |
| 官方 MCP 与远端授权 | 请求需要 | 调用目录服务 | 仅有本机说明 |

| 阶段 | 动作 | 成功判据 |
| --- | --- | --- |
| 查询 | 只选一项公开数据 | 身份、价格和输入可查 |
| 对账 | 读取已有结果 | 是否命中和费用明确 |
| 退出 | 回原有提供商 | 不盲目二次调用 |

**效果与成本**

| 阶段 | 资源 | 人工 | 限制 |
| --- | --- | --- | --- |
| 接入 | 账号和网络 | 检查范围 | 耗时未知 |
| 持续 | 按实际服务结算 | 逐项核对 | 未实测 |
| 退出 | 保留原查询 | 记录历史 | 数据保留待查 |

| 效果 | 已有证据 | 待验 |
| --- | --- | --- |
| 工具发现 | 包可装配 | 真实工具目录 |
| 空答案 | 返回标记 | 与账单一致 |
| 恢复 | 读历史 | 实际保存情况 |

> **思考**：默认组合没有最终用户字段；有账单或实际结果才可判断查询状态。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把目录和既有调用结果回读取到同一宿主操作里，并能标明空结果。[Q01](#research-q01) [Q03](#research-q03)

将 DSH 装配、连接身份、提供者结果和计量分开。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

默认组合没有最终用户字段；有账单或实际结果才可判断查询状态。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

保持原查询路径，先以一项公开查询复核结果和账单。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定 DSH 接线、现有服务源码中的身份与结果语义，未运行或付费。

- 已检查：作者 README、包清单、源码路径 dsh/cordis.patch.yml、dsh/index.js、dsh/skills/treg/SKILL.md、package.json、src/treg/mcp.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：根 npm bundle 及同交付源码里的 MCP 路径。
- 下一步：定版源码、旧正式范围及差异已核查，未用真实服务。

**分析版本**

- **仓库**：[superdesigndev/treg](https://github.com/superdesigndev/treg)
- **版本号**：0.33.0（[固定提交 2821a9d](https://github.com/superdesigndev/treg/tree/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证对齐结果账单的连接能减少查价和错误复付，出现质量或费用退化即否决。[Q04](#research-q04)

定版源码、旧正式范围及差异已核查，未用真实服务。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 190 | 43075 | — | — | 474487 |
| .js | source | 76 | 8613 | 7390 | 1251 | — |
| .mjs | example | 1 | 342 | 289 | 21 | — |
| .md | example | 9 | 367 | — | — | 2798 |
| .ts | example | 2 | 344 | 304 | 13 | — |
| .js | example | 7 | 1072 | 852 | 172 | — |
| .ts | test | 35 | 2726 | 2430 | 107 | — |
| .ts | source | 22 | 1791 | 1356 | 270 | — |
| .mjs | source | 1 | 15 | 13 | 2 | — |
| .mjs | test | 1 | 258 | 234 | 15 | — |
| .md | test | 1 | 90 | — | — | 2000 |

</details>

**活跃度**

[![Issue 未关闭 65](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=65&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 30](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=30&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/superdesigndev/treg/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对只读目录工具，明确 DSH 组合包的身份作用域、空结果费用和超时核对路径。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么能力随 DSH 根包开启？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

需从多个合法公开信息源核对公开数据的用户，可以从 DSH 的目录 Skill 找工具、看条件。根 npm 装配本机 Skill provider，托管调用由另一个官方 MCP 客户端条目负责，缺 token 时禁用。Skill 存在只证明规则可读；实际服务的目录、账单、运行仍在远端。相对直接切换多家查询页，本地宿主有更短的入口，但输出按提供者检查。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-16](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/package.json#L2-L16)

根分发清单

<details>
<summary>查看原文（15行）</summary>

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
  },
```

</details>

**依据 2 · 源码核查**：[dsh/index.js:105-116](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/dsh/index.js#L105-L116)

Skill 的宿主登记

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

**依据 3 · 源码核查**：[dsh/cordis.patch.yml:19-34](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/dsh/cordis.patch.yml#L19-L34)

有条件的远端连接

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

#### 缺口

- 没有 DSH 固定版工具清单录屏或冷加载。
  **影响**：不能将本机 Skill 存在当成远端可用。
  **进一步探讨**：先在只读环境核实实际列出的工具。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Managed Auth 是连接边界还是工具参数？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

新文档描述产品可为最终用户取得批准的连接，MCP 服务代码从传输上下文读取最终用户标识并转发到内部 API，模型工具不应自行在参数里选择。默认 DSH 组合的固定补丁只设账号凭据头，因此不能据支持 Managed Auth 宣称默认 DSH 已隔离不同用户。直接使用前应由已获授权的集成方验证实际布置及读写范围；本轮不对真实用户连接做测验。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:1053-1064](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/src/treg/mcp.py#L1053-L1064)

读取连接头并拒绝部分用户范围工具

<details>
<summary>查看原文（12行）</summary>

```text
def _inbound_end_user(ctx: Context) -> str | None:
    """The end user the MCP connection names, blank included: the API refuses a blank one."""
    return next((str(v) for k, v in (ctx.headers or {}).items() if k.lower() == "x-treg-end-user"), None)


def _not_for_end_users(ctx: Context) -> dict | None:
    """The refusal of a tool that shows the team's own account to a session of one end user."""
    if _inbound_end_user(ctx) is None:
        return None
    return {"error": "end_user_unsupported",
            "detail": "this session acts for one end user, and this tool shows the team's own account"}

```

</details>

**依据 2 · 源码核查**：[src/treg/mcp.py:1139-1150](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/src/treg/mcp.py#L1139-L1150)

内部 API 转发身份边界

<details>
<summary>查看原文（12行）</summary>

```text
@asynccontextmanager
async def _api(token: str, *, client_name: str = "mcp", invites: bool = False):
    """An in-process client bound to treg's own ASGI app, carrying the caller's identity."""
    from .api import app  # deferred: bootstrap imports THIS module while assembling api:app

    host_name, host_user_agent = _caller_host.get()
    mcp_caller = _mcp_caller_id(token)
    host = {k: v for k, v in (("X-Treg-Mcp-Client", host_name),
                              ("X-Treg-Mcp-User-Agent", host_user_agent),
                              ("X-Treg-Mcp-Caller", mcp_caller)) if v}
    if (end_user := _caller_end_user.get()) is not None:
        host["X-Treg-End-User"] = end_user
```

</details>

**依据 3 · 源码核查**：[dsh/cordis.patch.yml:26-34](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/dsh/cordis.patch.yml#L26-L34)

默认 DSH 配置所含凭据范围

```text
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

#### 缺口

- 定版代码是否与托管部署一致，及集成是否使用受验证的身份边界。
  **影响**：不得按默认配置支持隔离最终用户。
  **进一步探讨**：以合成账号和无敏感资料做经授权的独立隔离验收。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 空结果和超时之后怎样确认费用与状态？

**研究主题**：功能与机制、效果与总成本、缺陷与关键质疑

#### 完整回答

空结果由上游返回的标记映射成 result_state，仍应看已结算费用且不能仅据 2xx 判断找到了结果。路由建议是一条可选指引，可能导致另一笔调用。超时后先根据已有调用标识或最近调用查阅结果；服务实现确实读取已有历史和分页结果，读取失败的回执不能证明上游没执行。处理需将空答案、请求失败、回执丢失和费用分别验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/treg/mcp.py:2831-2847](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/src/treg/mcp.py#L2831-L2847)

空结果映射、费用提示及路由建议

<details>
<summary>查看原文（17行）</summary>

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
    if routed := r.headers.get("X-Treg-Routed-Tool"):
        out["routed_tool"] = routed
        if empty:
```

</details>

**依据 2 · 源码核查**：[src/treg/mcp.py:3108-3139](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/src/treg/mcp.py#L3108-L3139)

历史读取与错误分支

<details>
<summary>查看原文（32行）</summary>

```text
        url = _segment_url("/calls", call_id) if call_id else None
        if call_id and url is None:
            outcome = "invalid_id"
            return {"error": "call_id must be the call_id a call returned, or a row id from this list"}
        async with _api(token) as client:
            _, slug, problem = await _resolve_org(client)
            if problem:
                outcome = "org_error"
                return problem
            headers = {"X-Treg-Org": slug or ""}
            if url is not None:
                r = await client.get(f"{url}/result", headers=headers, params={
                    "offset": max(0, offset), "limit": max(1, min(max_chars, RESULT_PAGE_MAX_CHARS))})
            else:
                r = await client.get("/calls", params={"limit": max(1, min(limit, 50))}, headers=headers)
        body = _body(r)
        if r.status_code != 200:
            if r.status_code == 404:
                outcome = "not_found"
            return {"error": "could not read the call" if call_id else "could not list recent calls",
                    "detail": body}
        if url is not None:
            page = _result_page(body, call_id)
            result = {"team": slug, "page": page, "result": _response_first(body)}
        else:
            rows = body if isinstance(body, list) else []
            result = {
                "team": slug,
                **({"note": END_USER_CALLS_NOTE} if _inbound_end_user(ctx) is not None else {}),
                "calls": [
                    {"call_id": c.get("call_ref"), **{k: c.get(k) for k in _RECENT_CALL_FIELDS if k != "call_ref"}}
                    for c in rows],
```

</details>

**依据 3 · 作者声明**：[dsh/skills/treg/SKILL.md:322-331](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/dsh/skills/treg/SKILL.md#L322-L331)

作者描述部分提供商会为无匹配计费

<details>
<summary>查看原文（10行）</summary>

```text
  each request on its own and does not add up across calls. Direct calls have no default; on a
  routed call it also bounds the whole waterfall, $1 by default, and each child receives the
  unspent remainder.
- A 4xx or 5xx relayed from the provider costs nothing. A metered answer classified as a valid
  request with no match carries `X-Treg-Result-State: empty` (`result_state: "empty"` over MCP).
  Some providers bill a 2xx miss. Read the actual charge and the provider's original body.
  `X-Treg-Upstream-Failed` (`upstream_failed` over MCP) flags a failure reported within a 2xx.
- **Repeat questions are cheaper.** An answer may come from treg's archive of the same question
  (`X-Treg-Cache: hit`): the team's first call on a question costs full price, later hits 10%, and
  hits on the team's own key nothing. `Cache-Control: no-cache` forces a live call.
```

</details>

#### 缺口

- 托管账户与固定源码费用规则及当前账单未对照。
  **影响**：不能给出零成本或当前 US 价格承诺。
  **进一步探讨**：先比较空结果与已有结果回执，再核对真实结算。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断值得用于公开信息检索？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

已有明确预算和公开数据查询需求的人，可用一个普通只读场景对照现有工具。记录真正回读的结果及价格，设定停止判据，不依靠自动跨供应商重试完成。假设目录与回执减少查价和人工核对时间，并限制意外复付。若账单无法解释、身份边界无法回读或搜索质量低于直接工具，则保留现在的查找。

#### 证据与依据

**依据 1 · 源码核查**：[dsh/cordis.patch.yml:19-34](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/dsh/cordis.patch.yml#L19-L34)

可独立使用 Skill 的退路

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

**依据 2 · 源码核查**：[src/treg/mcp.py:2831-2847](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/src/treg/mcp.py#L2831-L2847)

可回读空答案和费用提示

<details>
<summary>查看原文（17行）</summary>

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
    if routed := r.headers.get("X-Treg-Routed-Tool"):
        out["routed_tool"] = routed
        if empty:
```

</details>

**依据 3 · 源码核查**：[src/treg/mcp.py:3108-3128](https://github.com/superdesigndev/treg/blob/2821a9dd18e0c4c8f827653db240e8f2d7e3cbe6/src/treg/mcp.py#L3108-L3128)

按已有调用定位及读失败

<details>
<summary>查看原文（21行）</summary>

```text
        url = _segment_url("/calls", call_id) if call_id else None
        if call_id and url is None:
            outcome = "invalid_id"
            return {"error": "call_id must be the call_id a call returned, or a row id from this list"}
        async with _api(token) as client:
            _, slug, problem = await _resolve_org(client)
            if problem:
                outcome = "org_error"
                return problem
            headers = {"X-Treg-Org": slug or ""}
            if url is not None:
                r = await client.get(f"{url}/result", headers=headers, params={
                    "offset": max(0, offset), "limit": max(1, min(max_chars, RESULT_PAGE_MAX_CHARS))})
            else:
                r = await client.get("/calls", params={"limit": max(1, min(limit, 50))}, headers=headers)
        body = _body(r)
        if r.status_code != 200:
            if r.status_code == 404:
                outcome = "not_found"
            return {"error": "could not read the call" if call_id else "could not list recent calls",
                    "detail": body}
```

</details>

#### 缺口

- 实际质量、费用改善和授权开通负担未测。
  **影响**：当前仅能支持有限试用建议。
  **进一步探讨**：同一问题在现行工具与固定组合各一次，记录回执差异。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
