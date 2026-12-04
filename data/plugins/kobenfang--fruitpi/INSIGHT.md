# Fruit Pi

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[631f06e](https://github.com/kobenfang/FruitPi/tree/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079)

<!-- BEGIN META -->
[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kobenfang/FruitPi)
<!-- END META -->

> **功能**：为 DSH 提供收集水果公开报价的 Skill，带可配置来源、单位与币种换算脚本。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，把候选来源、原始金额与搜索提示放到一个输出。

> **主要限制**：[Q02](#research-q02) 显示，未知单位的值可能仍写为每千克，汇率出处与实际商品也未充分核实。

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
  - [Q01 · 什么样的价格整理可以使用该技能？](#detail-section-11)
  - [Q02 · 程序把哪些不明确的数字当作统一价格？](#detail-section-12)
  - [Q03 · 什么是更可验证的试用和改进？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要整理少量公开水果挂牌线索的用户，可以把来自多个渠道的数据放到同一清单核对。

手工从公开报价抄取来源、日期、规格和币种，可避免自动归一掩盖未知。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 来源清单 | 汇总公开网页候选 | 不保证每页找到正确商品 |
| 货币和单位换算 | 形成比较候选 | 汇率和原始单位都需核验 |
| 缺失提示 | 帮助人工补证 | 没有报价时保留未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Skills 与 Python | 是 | 发现和调用辅助脚本 | 用人工报价表 |
| 公开网页 | 自动获取时 | 提取候选价格 | 标明未取得 |
| 汇率数据 | 跨货币比较时 | 换算 | 需核实真实口径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 定范围 | 选择明确市场和品类 | 保留原始材料 |
| 审核 | 检查原始单位和时点 | 不自动采信未知 |
| 退出 | 无可验证来源时停用 | 回人工报价 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 脚本和主题列表 | 准备来源 | 未测工时 |
| 持续 | 网页访问、模型和汇率服务 | 维护来源和人工核价 | 费用未知 |
| 失败恢复 | 重找公开记录 | 拆分原值与估计 | 退出可回手工表 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 候选线索 | 记录源及原始字段 | 挂牌和成交一致性 |
| 单位归一 | 明确单位可换算 | 未知单位混入风险 |
| 无报价 | 可给搜索提示 | 来源是否真实可用 |

> **思考**：[Q02](#research-q02) 显示，未知单位的值可能仍写为每千克，汇率出处与实际商品也未充分核实。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，把候选来源、原始金额与搜索提示放到一个输出。

宿主挂载 Skill，脚本遍历公开页并从文字抽取价格，用配置或外部服务转换。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 显示，未知单位的值可能仍写为每千克，汇率出处与实际商品也未充分核实。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只观察原始挂牌线索，无法核验单位或币种时使用人工表格。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对宿主技能注册和包内脚本路径。任务实际效果尚未运行验证。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、cordis.patch.yml、lib/index.js、SKILL.md、fruit-pi.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码与技能原文核查，未安装或执行目标代码、服务或真实投递。
- 下一步：将明确规格、未知规格和多商品样例做逐条标注并观察错误。

**分析版本**

- **仓库**：[kobenfang/FruitPi](https://github.com/kobenfang/FruitPi)
- **版本号**：1.0.0（[固定提交 631f06e](https://github.com/kobenfang/FruitPi/tree/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079)）
- **版本日期**：2026-08-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 提出，对品类、计量、日期及汇率出处符合条件后再比较。

将明确规格、未知规格和多商品样例做逐条标注并观察错误。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 18 | 14 | 3 | — |
| .md | source | 4 | 315 | — | — | 2234 |
| .js | source | 1 | 85 | 74 | 6 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/kobenfang/FruitPi/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从公开报价到可核对的采购线索，哪些转换不应被当成确定数据？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么样的价格整理可以使用该技能？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

关注某几类水果的采购记录维护者可以使用它收集公开挂牌线索，再人工核验品种、日期、市场级别和单位。合格结果要求能回到原报价，未确认项目必须标明未知。手工抄报价和按明示单位换算已足够。这个包把可重复采集流程注册为技能，Python 读取用户配置来源、获取文本、抽取候选并在无匹配时给搜索提示。插件注册本身不运行抓取或定时推送，实际来源能否访问由部署决定。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:49-85](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/lib/index.js#L49-L85)

注册 Skill Provider，读取包内 SKILL.md 并向宿主公开目录和内容。

<details>
<summary>查看原文（37行）</summary>

```text
const provider = {
  name: PKG.name,
  list() {
    if (!fs.existsSync(SKILL_FILE)) return Promise.resolve([]);
    const raw = fs.readFileSync(SKILL_FILE, 'utf8');
    const fm = parseFrontmatter(raw);
    const name = (fm.name || '').trim().replace(/^["']|["']$/g, '') || 'fruit-pi';
    const cand = {
      name,
      description: (fm.description || '').trim(),
      invocation: { modelInvocable: true, userInvocable: true },
      provider: PKG.name,
      source: 'bundled',
      resourceBase: { kind: 'directory', path: SKILL_DIR },
      rank: 0,
      locator: pathToFileURL(SKILL_FILE),
      metadata: fm,
    };
    return Promise.resolve([cand]);
  },
  async get(candidate) {
    const raw = fs.readFileSync(SKILL_FILE, 'utf8');
    return {
      name: candidate.name,
      description: candidate.description,
      body: raw,
      invocation: { modelInvocable: true, userInvocable: true },
      source: 'bundled',
      resourceBase: { kind: 'directory', path: SKILL_DIR },
      metadata: candidate.metadata,
    };
  },
};

export function apply(ctx) {
  return ctx.skills.registerProvider(() => provider);
}
```

</details>

**依据 2 · 作者声明**：[SKILL.md:100-116](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/SKILL.md#L100-L116)

作者描述配置抓取和后续搜索。

<details>
<summary>查看原文（17行）</summary>

````text
### 2. 价格收集流程

#### 2a. 脚本自动收集
```bash
python3 skills/fruit-pi/fruit-pi.py
```
脚本依次尝试每个水果的配置来源URL：
- 成功提取价格 → 输出结构化价格
- 失败 → 输出 search_hints（建议在哪个平台搜索）

#### 2b. 手动触发收集
```bash
python3 skills/fruit-pi/fruit-pi.py --collect "金枕头榴莲"
```

#### 2c. 搜索补充（脚本无法获取时）

````

</details>

**依据 3 · 源码核查**：[fruit-pi.py:278-310](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/fruit-pi.py#L278-L310)

每种水果分别遍历来源并报告无法访问。

<details>
<summary>查看原文（33行）</summary>

```text
def collect_price(fruit_name, fruit_data):
    """
    Collect price for a specific fruit from its configured sources.
    Returns dict with price info or error message.
    """
    sources = fruit_data.get("sources", [])
    results = {
        "name": fruit_name,
        "en_name": fruit_data.get("en_name", ""),
        "prices": [],
        "errors": [],
        "sources_used": [],
        "search_hints": [],
        "status": "ok",
    }

    for src in sources:
        url = src.get("url", "")
        source_name = src.get("name", "")
        currency = src.get("currency", "CNY")

        if not url:
            results["errors"].append(f"{source_name}: 未配置URL")
            continue

        html = fetch_url(url)
        if not html:
            results["errors"].append(f"{source_name}: 无法访问")
            results["search_hints"].append(f"{fruit_name} {currency.lower()} price 2026")
            continue

        # Try to extract price
        extracted = extract_price_from_text(html, fruit_name)
```

</details>

#### 缺口

- 无同一市场的挂牌和成交原始对照
  **影响**：不能将能力写成正式可采购价
  **进一步探讨**：用固定公开样例核对来源、单位、品类与日期

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 程序把哪些不明确的数字当作统一价格？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

抽取函数接受水果名但在当前正则匹配里不利用它逐项判断对应商品，因此同页其它数字也可能成为候选。能识别斤、磅等明确单位的分支按比例换算，未知单位在基础函数保留；最终记录却统一写 kg，且数值照样进入换算。这使某些无重量证据的价格被显示为每千克。汇率先取缓存，再请求外部服务，失败时用默认表，无默认返回 1；返回只记录 rate 数值，看不到该值是行情、固定估计还是假设。因此报告应把原始值与明确单位、换算出处分开，未核实前不能用于价格比较或采购。

#### 证据与依据

**依据 1 · 源码核查**：[fruit-pi.py:213-249](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/fruit-pi.py#L213-L249)

正则仅按形式取页面数字，水果名未参与匹配。

<details>
<summary>查看原文（37行）</summary>

```text
def extract_price_from_text(text, fruit_name=""):
    """
    Try to extract price info from text.
    Returns list of (price, unit, currency) tuples.
    """
    results = []

    # Common patterns: 价格: 12.5元/kg, ￥15/斤, $5.99/kg, ฿120/kg
    patterns = [
        # RMB patterns - 元/公斤, 元/kg etc (already per kg)
        (r"(\d+\.?\d*)\s*元\s*[/每]?\s*(公斤|kg|千克)", "CNY", "kg"),
        (r"[¥￥]\s*(\d+\.?\d*)\s*[/每]?\s*(公斤|kg|千克)", "CNY", "kg"),
        (r"均价\s*(\d+\.?\d*)\s*元", "CNY", "kg"),
        # RMB patterns - 元/斤 (need ×2 to kg)
        (r"(\d+\.?\d*)\s*元\s*[/每]?\s*斤", "CNY", "jin"),
        (r"[¥￥]\s*(\d+\.?\d*)\s*[/每]?\s*斤", "CNY", "jin"),
        # USD patterns - only with explicit $ + unit
        (r"\$\s*(\d+\.?\d*)\s*[/每]?\s*(公斤|kg|千克|kilogram)", "USD", "kg"),
        (r"\$\s*(\d+\.?\d*)\s*[/每]?\s*(lb|pound|磅)", "USD", "lb"),
        # THB patterns - only with explicit ฿ + unit
        (r"[฿₮]\s*(\d+\.?\d*)\s*[/每]?\s*(公斤|kg|千克)", "THB", "kg"),
        (r"(\d+\.?\d*)\s*[฿₮]\s*[/每]?\s*(公斤|kg|千克)", "THB", "kg"),
        # Generic CNY price declarations (must be preceded by 价格/售价/批发价/行情/报价)
        (r"(?:价格|售价|批发价|行情|报价)[：:]\s*(\d+\.?\d*)\s*[¥￥元]", "CNY", "unit"),
    ]

    for pattern, currency, unit in patterns:
        matches = re.findall(pattern, text, re.IGNORECASE)
        for m in matches:
            try:
                price_val = float(m[0]) if isinstance(m, tuple) else float(m)
                if price_val > 0.5 and price_val < 2000:  # Reasonable fruit price range
                    results.append((price_val, unit, currency))
            except ValueError:
                continue

    return results
```

</details>

**依据 2 · 源码核查**：[fruit-pi.py:252-269](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/fruit-pi.py#L252-L269)

单位不清楚时保留原值和未知单位。

<details>
<summary>查看原文（18行）</summary>

```text
def normalise_to_kg(price, unit, currency, from_unit="unit"):
    """
    Normalise price to per-kg.
    unit: kg, jin, lb, or 'unit' (unknown, keep as-is)
    """
    if unit == "kg" or unit == "千克" or unit == "公斤":
        return price, unit, currency, 1.0
    elif unit == "jin" or unit == "斤":
        # 1 斤 = 0.5 kg
        return price / 0.5, "kg", currency, 0.5
    elif unit == "lb" or unit == "pound" or unit == "磅":
        # 1 lb = 0.4536 kg
        return price / 0.4536, "kg", currency, 0.4536
    elif unit == "unit":
        # Unknown unit, keep as-is
        return price, unit, currency, 1.0
    else:
        return price, "kg", currency, 1.0
```

</details>

**依据 3 · 源码核查**：[fruit-pi.py:309-331](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/fruit-pi.py#L309-L331)

结果统一标注 kg 并写汇率。

<details>
<summary>查看原文（23行）</summary>

```text
        # Try to extract price
        extracted = extract_price_from_text(html, fruit_name)
        if extracted:
            for price_val, unit, found_currency in extracted:
                # Normalize unit to kg
                price_per_kg, norm_unit, norm_currency, _ = normalise_to_kg(
                    price_val, unit, found_currency
                )
                # Convert to RMB
                price_cny, rate = convert_price(price_per_kg, norm_currency, "CNY")

                results["prices"].append({
                    "source": source_name,
                    "original_price": price_val,
                    "original_currency": norm_currency,
                    "original_unit": unit,
                    "price_per_kg": round(price_per_kg, 2),
                    "currency_per_kg": norm_currency,
                    "price_rmb": round(price_cny, 2),
                    "exchange_rate": round(rate, 4),
                    "unit": "kg",
                    "fetched_at": utcnow().isoformat(),
                })
```

</details>

**依据 4 · 源码核查**：[fruit-pi.py:114-151](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/fruit-pi.py#L114-L151)

分开实时查询、缓存及回退，记录中未保来源。

<details>
<summary>查看原文（38行）</summary>

```text
def get_exchange_rate(from_currency, to_currency="CNY"):
    """Get exchange rate, uses cache for 1h."""
    if from_currency == to_currency:
        return 1.0
    rate = get_cached_rate(from_currency, to_currency)
    if rate:
        return rate
    # Try API
    try:
        url = f"https://api.frankfurter.app/latest?from={from_currency}&to={to_currency}"
        req = urllib.request.Request(url, headers={"User-Agent": "FruitPi/1.0"})
        with urllib.request.urlopen(req, timeout=5) as resp:
            data = json.loads(resp.read().decode())
            rate = data["rates"][to_currency]
            cache_rate(from_currency, to_currency, rate)
            return rate
    except Exception as e:
        log(f"Exchange rate API failed for {from_currency}→{to_currency}: {e}")
        # Fallback to default
        rate = get_fallback_rate(from_currency, to_currency)
        if rate:
            return rate
        log(f"No fallback rate for {from_currency}→{to_currency}, assuming 1.0")
        return 1.0


def get_fallback_rate(from_curr, to_curr):
    """Use DEFAULT_EXCHANGE_RATES for fallback."""
    if from_curr in DEFAULT_EXCHANGE_RATES and to_curr in DEFAULT_EXCHANGE_RATES:
        # from_curr to CNY, then CNY to to_curr... actually we just want from_curr to to_curr
        # Rate: 1 from_curr = ? to_curr
        # 1 from_curr = X CNY, 1 to_curr = Y CNY
        # So: 1 from_curr = X/Y to_curr
        rate_to_cny_from = DEFAULT_EXCHANGE_RATES.get(from_curr, 1.0)
        rate_to_cny_to = DEFAULT_EXCHANGE_RATES.get(to_curr, 1.0)
        if rate_to_cny_to > 0:
            return round(rate_to_cny_from / rate_to_cny_to, 6)
    return None
```

</details>

#### 缺口

- 未核实实时报价、货币和采购规模
  **影响**：不能生成可直接操作的价格判断
  **进一步探讨**：用固定包含明确与未知单位和多个商品的公开样本逐条做人审

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么是更可验证的试用和改进？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先在隔离目录用固定公开价格说明或样例观察抽取，逐行复核商品、规格、币种和计量。若只有搜索词、未知单位被强行归一或无法回查报价，停止用作比较，回供应商公开报价和人工几行表格。首次要整理来源和 Python，持续需处理站点变动、汇率及人工核验，恢复要保留原始数据，不确定现金与时间。假设对产品、原始单位、价格时点和换算出处分别建字段，只有确认四元组齐全才允许排序，可以减少假同口径。尚未验证，若与人工录入相比无节约或误匹配未降，应停用自动归一。

#### 证据与依据

**依据 1 · 源码核查**：[fruit-pi.py:309-348](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/fruit-pi.py#L309-L348)

匹配和无结果路径并存，可评估来源和未知字段。

<details>
<summary>查看原文（40行）</summary>

```text
        # Try to extract price
        extracted = extract_price_from_text(html, fruit_name)
        if extracted:
            for price_val, unit, found_currency in extracted:
                # Normalize unit to kg
                price_per_kg, norm_unit, norm_currency, _ = normalise_to_kg(
                    price_val, unit, found_currency
                )
                # Convert to RMB
                price_cny, rate = convert_price(price_per_kg, norm_currency, "CNY")

                results["prices"].append({
                    "source": source_name,
                    "original_price": price_val,
                    "original_currency": norm_currency,
                    "original_unit": unit,
                    "price_per_kg": round(price_per_kg, 2),
                    "currency_per_kg": norm_currency,
                    "price_rmb": round(price_cny, 2),
                    "exchange_rate": round(rate, 4),
                    "unit": "kg",
                    "fetched_at": utcnow().isoformat(),
                })
                results["sources_used"].append(source_name)
        else:
            # Try alternative source
            results["errors"].append(f"{source_name}: 无法从页面提取价格")
            results["search_hints"].append(f"{fruit_name} {currency.lower()} wholesale price 2026 {source_name}")

    # If no prices found, provide search hint for agent
    if not results["prices"]:
        results["status"] = "no_price"
        if not results["search_hints"]:
            # Season-based search
            month = utcnow().month
            results["search_hints"].append(
                f"{fruit_name} fruit wholesale price {month} 2026"
            )

    return results
```

</details>

**依据 2 · 源码核查**：[fruit-pi.py:114-137](https://github.com/kobenfang/FruitPi/blob/631f06e0ff9dadfb8baf7b1b05eef8b6a88ff079/fruit-pi.py#L114-L137)

有回退路径，适合对照汇率来源。

<details>
<summary>查看原文（24行）</summary>

```text
def get_exchange_rate(from_currency, to_currency="CNY"):
    """Get exchange rate, uses cache for 1h."""
    if from_currency == to_currency:
        return 1.0
    rate = get_cached_rate(from_currency, to_currency)
    if rate:
        return rate
    # Try API
    try:
        url = f"https://api.frankfurter.app/latest?from={from_currency}&to={to_currency}"
        req = urllib.request.Request(url, headers={"User-Agent": "FruitPi/1.0"})
        with urllib.request.urlopen(req, timeout=5) as resp:
            data = json.loads(resp.read().decode())
            rate = data["rates"][to_currency]
            cache_rate(from_currency, to_currency, rate)
            return rate
    except Exception as e:
        log(f"Exchange rate API failed for {from_currency}→{to_currency}: {e}")
        # Fallback to default
        rate = get_fallback_rate(from_currency, to_currency)
        if rate:
            return rate
        log(f"No fallback rate for {from_currency}→{to_currency}, assuming 1.0")
        return 1.0
```

</details>

#### 缺口

- 未实施约束性转换改进
  **影响**：不能评估实际采购或复核收益
  **进一步探讨**：构造公开合成的报价标注，比较错误数字和未确认项比例

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
