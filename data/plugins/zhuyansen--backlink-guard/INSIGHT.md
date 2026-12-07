# backlink-guard

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5ed6810](https://github.com/zhuyansen/backlink-guard/tree/5ed68106c8bc6bbcaef4cb732edf527c626679cb)

<!-- BEGIN META -->
[![GitHub ★ 78](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=78&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhuyansen/backlink-guard)
<!-- END META -->

> **功能**：通过 DSH 的 MCP 组合调用外链核验、政策风险报告及本机登记。

> **亮点**：将复核、风险意见与失败回执放进 DSH 的 MCP 工具流程。[Q01](#research-q01)

> **主要限制**：候选评估默认可以使用已配置付费源；缺数据和账本写入需要独立控制。[Q02](#research-q02)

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
  - [Q01 · DSH 用户如何把外链候选判定引入发布前检查？](#detail-section-11)
  - [Q02 · 免费核验、付费筛选和本地登记分别需要什么授权？](#detail-section-12)
  - [Q03 · 人工发布检查能否因页面核验报告更快完成？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：网站维护者希望确认已获准页面是否仍链接自有站点，并核对链接属性。

原流程以人工打开页面和看源确认已获准链接，熟悉 CLI 的运营可运行同项目核验。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 直接核验链接属性与位置 | 需页面访问许可 |
| Skill | 提供工作流说明 | 按资料安装，集成未运行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH MCP 客户端与 Python 分发工具 | 是 | profile 连接 stdio | 改人工核验 |
| 受权页面 | 是 | 读取 HTML | 记录失败 |
| 第三方付费来源 | 否 | 丰富候选风险数据 | 只用基础回执 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 网站维护者选已有授权与预期的页面 | 避免发送内部域名给付费源 |
| 核查 | 取链接位置和属性 | 与人工源码结果对照 |
| 收束 | 人工决定是否复核 | 疑难页面回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 临时 DSH、Python 及自有样本 | 校验发布包版本 | 初始化时间未测 |
| 持续 | 基础页面请求、可选计次外部源 | 处理动态页与漏项 | 费用及人工时间未测 |
| 恢复 | 回人工核对并记录请求失败 | 检查报告后再决策 | 失败率与恢复耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 核验回执 | 工具给位置与属性 | 复杂页面准确率未知 |
| 筛选建议 | 可看到风险与缺失 | 无排名提升证据 |

> **思考**：候选评估默认可以使用已配置付费源；缺数据和账本写入需要独立控制。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将复核、风险意见与失败回执放进 DSH 的 MCP 工具流程。[Q01](#research-q01)

把缺失、付费成本和判定显式放入回执，登记动作留给独立工具。

<a id="detail-section-5"></a>

### 1.4 主要限制

候选评估默认可以使用已配置付费源；缺数据和账本写入需要独立控制。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

优先无 key 的自有页面核验，报告不作为自动发布或合规承诺。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 DSH 配置、stdio 和实际工具。无安装、外网访问与付费测试。

- 已检查：作者 README、包清单、源码路径 README.zh-CN.md、backlink_guard/__main__.py、backlink_guard/mcp_server.py、backlink_guard/vet.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根仓库；只读固定源码检查。未验证搜索平台政策变化、第三方付费源、真实效果或作者运行声明。
- 下一步：对照临时自有页面和人工看源，分析耗时及错误。

**分析版本**

- **仓库**：[zhuyansen/backlink-guard](https://github.com/zhuyansen/backlink-guard)
- **版本号**：未声明（[固定提交 5ed6810](https://github.com/zhuyansen/backlink-guard/tree/5ed68106c8bc6bbcaef4cb732edf527c626679cb)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：统一回执可缩短重复核验时间。[Q03](#research-q03)

对照临时自有页面和人工看源，分析耗时及错误。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1651 | — | — | 36096 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhuyansen/backlink-guard/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/zhuyansen/backlink-guard/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhuyansen/backlink-guard/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：网站维护者怎样在 DSH 内检查真实外链、理解风险报告并控制查询支出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 用户如何把外链候选判定引入发布前检查？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

持续维护自己站点的运营人员，在上架确认、周期抽检和页面改动后要重复核对已获准页的目标链接、属性和所在区域。过去需在人工作业里打开页面看源，或单独运行项目 CLI。DSH 配置将 MCP 结果放在同一复核会话；核验工具返回报告和判定，另有候选风险审查，两者都不直接代表搜索平台判定。合格结果是对有链接、nofollow 和无链接三个自有页面人工核对时，与 MCP 回执的目标域名和属性一致，并显式记录请求缺失。配置示例引用发布包，实际装配版本需核实。本轮未执行。

#### 证据与依据

**依据 1 · 源码核查**：[README.zh-CN.md:469-482](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/README.zh-CN.md#L469-L482)

固定版提供可放入 DSH profile 的 Cordis MCP 客户端组合。

<details>
<summary>查看原文（14行）</summary>

````text
```yaml
- insert:
    - id: backlink-guard
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: backlink-guard
        transport: stdio
        command: uvx
        args: ['--with', 'mcp', 'backlink-guard', 'mcp']
        env:
          GLASSER_API_KEY: !!js process.env.GLASSER_API_KEY ?? ''
          AISA_API_KEY: !!js process.env.AISA_API_KEY ?? ''
          GOANYAPI_API_KEY: !!js process.env.GOANYAPI_API_KEY ?? ''
        toolCallTimeoutMs: 600000
````

</details>

**依据 2 · 源码核查**：[backlink_guard/__main__.py:295-301](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/__main__.py#L295-L301)

命令回查 Python MCP 模块。

```text
    PyPI name can start it (`uvx --with mcp backlink-guard mcp`)."""
    try:
        from . import mcp_server
    except ImportError:
        print('The MCP server needs the `mcp` package: pip install "backlink-guard[mcp]"', file=sys.stderr)
        return 1
    mcp_server.main()
```

**依据 3 · 源码核查**：[backlink_guard/mcp_server.py:269-274](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/mcp_server.py#L269-L274)

实际从 stdio 启动。

```text
def main() -> None:
    server.run("stdio")


if __name__ == "__main__":
    main()
```

**依据 4 · 源码核查**：[backlink_guard/mcp_server.py:74-86](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/mcp_server.py#L74-L86)

核验输出包含 Markdown、支出、错误、判定。

<details>
<summary>查看原文（13行）</summary>

```text
def _answer(result: dict, text: str, **extra) -> dict:
    """The report, what it cost in USD and the first failures; the full result stays on the command line (--json)."""
    return {"report_markdown": text, "cost_usd": round((result.get("cost") or 0) / 1e6, 4),
            "errors": list(result.get("errors") or [])[:SHOWN_ERRORS], **extra}


@server.tool()
async def verify(page_url: str, domain: str) -> dict:
    """Whether page_url links to domain, whether the link passes ranking credit (followed; or nofollow, sponsored,
    ugc; or only a redirect through the site's own page) and where on the page it sits: body text, header,
    navigation, sidebar, footer, comments. Free: one request to the page."""
    result = await asyncio.to_thread(_quiet, verification.verify, page_url, domain)
    return _answer(result, report.verify(result), verdict=result.get("verdict"))
```

</details>

**依据 5 · 源码核查**：[backlink_guard/mcp_server.py:130-146](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/mcp_server.py#L130-L146)

评分输出与限制。

<details>
<summary>查看原文（17行）</summary>

```text


def _vet(sites: list[str], deep: bool, free: bool, topics: list[str], newcomers: bool = False) -> dict:
    sites = list(dict.fromkeys(sites))
    result = _quiet(vetting.vet, sites[:LIMIT], paid_sources=not free, deep=deep and not free, topics=tuple(topics),
                    newcomers=newcomers)
    rows = [{"site": r["domain"], "action": r.get("action"), "verdict": r.get("grade"), "reach": r.get("reach"),
             "risk": r.get("risk")} for r in result["rows"]]
    return _answer(result, report.vet(result), sites=rows, checked=len(rows), left_out=sites[LIMIT:])


@server.tool()
async def vet(sites: list[str], deep: bool = False, free: bool = False, topics: list[str] | None = None,
              newcomers: bool = False) -> dict:
    """Check link sources (directories, lists, guest-post sites) before submitting to them: each gets an action (skip,
    look first, free only, low value, submit), a verdict (avoid, caution, ok) and the evidence for each finding.

```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 免费核验、付费筛选和本地登记分别需要什么授权？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

核验工具描述一次页面请求，可选择只读测试自有页面；候选评分默认允许已配置的付费来源，free 标志同时关闭 paid_sources 和 deep。缺数据仍会出独立缺失项，风险分数由已收集的迹象派生，不能当作收录或政策判定保证。log_add 是本机记账工具，真实采用前须确定账本路径和是否允许模型写入。

#### 证据与依据

**依据 1 · 源码核查**：[backlink_guard/mcp_server.py:130-153](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/mcp_server.py#L130-L153)

付费分支、免费参数及作者成本估算。

<details>
<summary>查看原文（24行）</summary>

```text


def _vet(sites: list[str], deep: bool, free: bool, topics: list[str], newcomers: bool = False) -> dict:
    sites = list(dict.fromkeys(sites))
    result = _quiet(vetting.vet, sites[:LIMIT], paid_sources=not free, deep=deep and not free, topics=tuple(topics),
                    newcomers=newcomers)
    rows = [{"site": r["domain"], "action": r.get("action"), "verdict": r.get("grade"), "reach": r.get("reach"),
             "risk": r.get("risk")} for r in result["rows"]]
    return _answer(result, report.vet(result), sites=rows, checked=len(rows), left_out=sites[LIMIT:])


@server.tool()
async def vet(sites: list[str], deep: bool = False, free: bool = False, topics: list[str] | None = None,
              newcomers: bool = False) -> dict:
    """Check link sources (directories, lists, guest-post sites) before submitting to them: each gets an action (skip,
    look first, free only, low value, submit), a verdict (avoid, caution, ok) and the evidence for each finding.

    sites: domains or URLs, 30 at most a call; put every site being considered in one call. free=True reads the
    sites' own pages only: free. Otherwise paid: about 0.01 USD a site plus about 0.16 USD for the batch (spam
    scores and search history), the same for one site or thirty. deep adds about 0.19 USD a site (0.27 with an
    AIsa key). topics: keywords to see where each site ranks for them (about 0.005 USD a keyword). newcomers: also
    read each site's newest sitemap pages and date the sites they link to, to answer whether it still takes new
    sites; free, but 20 to 60 seconds a site."""
    return await asyncio.to_thread(_vet, sites, deep, free, topics or [], newcomers)
```

</details>

**依据 2 · 源码核查**：[backlink_guard/vet.py:657-681](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/vet.py#L657-L681)

记录缺失并计算不同结论字段。

<details>
<summary>查看原文（25行）</summary>

```text
def missing(r: dict, batch_failed: tuple[str, ...] = ()) -> list[str]:
    """The checks that could have found something against the site and failed."""
    return [k for k in KEY_CHECKS if any(e.startswith(k) for e in r.get("errors", []))] + \
        [b for b in BATCH_CHECKS if b in batch_failed]


def finalize(r: dict, batch_failed: tuple[str, ...] = ()) -> dict:
    """The verdict from what was found: findings weighed against the site's numbers, then grade, reach and risk.
    It reads only the row, so a saved row can be graded again when a rule changes (scripts/regress.py)."""
    m, visits = r["metrics"], r["metrics"].get("visits") or 0
    flags = [f for f in r["flags"] if f["flag"] != "spam_score"]
    if visits >= NO_AUDIENCE:           # people visit it: a failed request was ours, and it is not unproven
        flags = [flag("blocked", f["evidence"]) if f["flag"] == "dead" else f for f in flags if f["flag"] != "unproven"]
    if visits >= REACH_HIGH:            # github.com and pypi.org have the badge profile: every project links them
        flags = [f for f in flags if f["flag"] != "badge_network"]
    if (m.get("spam_score") or 0) >= SPAM_SCORE_HIGH:
        flags.append(flag("spam_score", f"{m['spam_score']} of 100 ({m.get('spam_by') or 'AIsa'})"))
    r["flags"], r["reach"], r["missing"] = ranked(flags), reach(m), missing(r, batch_failed)
    r["grade"], r["risk"] = grade(r["flags"]), risk(r["flags"])
    r["policy"], r["value"] = policy_risk(r["flags"]), value(r["flags"], r["reach"])
    if r["grade"] == "ok" and r["missing"]:
        r["grade"] = "incomplete"       # an ok it could not finish checking is not an ok
    r["action"], r["action_reason"] = action(r)
    return r

```

</details>

**依据 3 · 源码核查**：[backlink_guard/mcp_server.py:89-107](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/mcp_server.py#L89-L107)

读取和写入账本分属不同工具。

<details>
<summary>查看原文（19行）</summary>

```text
@server.tool()
def submissions() -> dict:
    """The user's submission log on this machine (ledger.jsonl), with its warnings: more than five a week, one anchor
    used over and over. Free and instant."""
    rows = _quiet(ledger.entries)
    flags = ledger.checks(rows)
    return {"report_markdown": report.ledger(rows, flags), "entries": len(rows), "warnings": flags}


@server.tool()
def log_add(site: str, kind: str, anchor: str = "", paid: float = 0.0, url: str = "", note: str = "") -> dict:
    """Record a submission in the local ledger (ledger.jsonl) and return the updated submission log and pace/anchor
    warnings. Free and instant."""
    if kind not in ledger.KINDS:
        raise ToolError(f"Unknown kind {kind!r}; choose from {', '.join(ledger.KINDS)}")
    _quiet(ledger.add, site, kind, anchor=anchor, paid=paid, url=url, note=note)
    rows = _quiet(ledger.entries)
    flags = ledger.checks(rows)
    return {"report_markdown": report.ledger(rows, flags), "entries": len(rows), "warnings": flags}
```

</details>

#### 缺口

- 付费数据供应商的实际用量与请求可见性没有运行测量。
  **影响**：默认工具参数在带 key 的 profile 可能引入支出与额外数据暴露。
  **进一步探讨**：用无 key 的独立 profile 比较回执，只在授权后独立验证账单与数据范围。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 人工发布检查能否因页面核验报告更快完成？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：同一次会话得到结构化核验回执可降低周期复核时间。首次投入包括准备 DSH profile、Python 包版本及自有样本；持续开销是页面请求、人工处理动态页面和冲突、以及临时环境升级。有 key 的候选检查可能付费，价格与频率均未知，选择无 key 的专用 profile。失败恢复成本包括逐页看源并记录无法访问的页面，账本写入保持独立。比较人工看源与 DSH MCP，从开始到完成相同三页记录的耗时、误判和缺失率；尚无部署时间、维护工时和真实账单。

#### 证据与依据

**依据 1 · 源码核查**：[backlink_guard/mcp_server.py:74-86](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/mcp_server.py#L74-L86)

核验工具定义可对照的属性与位置字段。

<details>
<summary>查看原文（13行）</summary>

```text
def _answer(result: dict, text: str, **extra) -> dict:
    """The report, what it cost in USD and the first failures; the full result stays on the command line (--json)."""
    return {"report_markdown": text, "cost_usd": round((result.get("cost") or 0) / 1e6, 4),
            "errors": list(result.get("errors") or [])[:SHOWN_ERRORS], **extra}


@server.tool()
async def verify(page_url: str, domain: str) -> dict:
    """Whether page_url links to domain, whether the link passes ranking credit (followed; or nofollow, sponsored,
    ugc; or only a redirect through the site's own page) and where on the page it sits: body text, header,
    navigation, sidebar, footer, comments. Free: one request to the page."""
    result = await asyncio.to_thread(_quiet, verification.verify, page_url, domain)
    return _answer(result, report.verify(result), verdict=result.get("verdict"))
```

</details>

**依据 2 · 源码核查**：[backlink_guard/mcp_server.py:132-138](https://github.com/zhuyansen/backlink-guard/blob/5ed68106c8bc6bbcaef4cb732edf527c626679cb/backlink_guard/mcp_server.py#L132-L138)

批量结果显式回传遗漏项。

```text
def _vet(sites: list[str], deep: bool, free: bool, topics: list[str], newcomers: bool = False) -> dict:
    sites = list(dict.fromkeys(sites))
    result = _quiet(vetting.vet, sites[:LIMIT], paid_sources=not free, deep=deep and not free, topics=tuple(topics),
                    newcomers=newcomers)
    rows = [{"site": r["domain"], "action": r.get("action"), "verdict": r.get("grade"), "reach": r.get("reach"),
             "risk": r.get("risk")} for r in result["rows"]]
    return _answer(result, report.vet(result), sites=rows, checked=len(rows), left_out=sites[LIMIT:])
```

#### 缺口

- 未测真实站点的误判率及节省时间。
  **影响**：样本覆盖不了动态页面、反爬和重定向的变异。
  **进一步探讨**：在自有临时站点先对照可复现样本，再决定是否加其他获准页面。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
