# Eyes

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[853957e](https://github.com/kobenfang/Eyes/tree/853957e11e369a65fb1a92cdd177ff8a1de10d75)

<!-- BEGIN META -->
[![GitHub ★ 1](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kobenfang/Eyes)
<!-- END META -->

> **功能**：为 DSH 提供公共热点查询、事件去重和整理模板的 Skill，并带 Python 辅助脚本。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，技能以固定场景查询和历史标题辅助简报整理。

> **主要限制**：[Q02](#research-q02) 显示，标题规则与去重均未验证事实，打印回退不能作为消息送达。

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
  - [Q01 · 哪些信息核对能从 Eyes 获益？](#detail-section-11)
  - [Q02 · 脚本查重、分级和投递实际到了哪一层？](#detail-section-12)
  - [Q03 · 如何限定观察成本和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：固定时段核对公开主题新闻的用户，可把查询词和输出结构放进同一工作区。

保存搜索词与人工追溯来源足以覆盖小规模简报。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Skill 查询模板 | 组织公开热点摘要 | 由宿主实际搜索 |
| 去重与格式 | 预处理新闻文本 | 非事实验证 |
| 打印回退 | 本地显示结果 | 不能确认对外推送 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Skills 与 Python | 是 | 加载说明与脚本 | 保留手工查询 |
| 宿主检索服务 | 查新闻时 | 产生来源 | 不补造内容 |
| 调度或消息工具 | 自动投递时 | 实际定时和发送 | 从只读简报开始 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选题 | 读者选公开主题 | 分析不涉及下单 |
| 核对 | 回到每条来源 | 保留时间和链接 |
| 退出 | 无正确结果时回人工清单 | 区分打印与送达 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 工作区和搜索服务 | 配置脚本路径 | 未测 |
| 持续 | 搜索和模型 | 查来源及去重 | 未知 |
| 失败恢复 | 可能重复获取 | 修订条目 | 以原文为准 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查询模板 | 脚本映射场景 | 站点覆盖 |
| 标题去重 | 与历史标题比较 | 事件跨语种准确度 |
| 输出 | 可在本地出现 | 外部平台送达 |

> **思考**：[Q02](#research-q02) 显示，标题规则与去重均未验证事实，打印回退不能作为消息送达。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，技能以固定场景查询和历史标题辅助简报整理。

宿主挂载 Skill Provider，模型按说明组织搜索，Python 脚本处理历史标题和格式。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 显示，标题规则与去重均未验证事实，打印回退不能作为消息送达。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 以非交易公开主题检查原始报道和时间，避免把分类或相关标的提示用于决策。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对宿主技能注册和包内脚本路径。任务实际效果尚未运行验证。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、cordis.patch.yml、lib/index.js、SKILL.md、scripts/eyes-utils.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码与技能原文核查，未安装或执行目标代码、服务或真实投递。
- 下一步：比对同日报告的来源、去重正确性与实际输出位置。

**分析版本**

- **仓库**：[kobenfang/Eyes](https://github.com/kobenfang/Eyes)
- **版本号**：1.0.0（[固定提交 853957e](https://github.com/kobenfang/Eyes/tree/853957e11e369a65fb1a92cdd177ff8a1de10d75)）
- **版本日期**：2026-08-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 提出，用来源标识和实际输出位置复核去重和交付。

比对同日报告的来源、去重正确性与实际输出位置。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 18 | 14 | 3 | — |
| .md | source | 6 | 440 | — | — | 4924 |
| .js | source | 1 | 85 | 74 | 6 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/kobenfang/Eyes/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：宿主 Skill 能减少哪些简报重复工作，工具结果有什么边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些信息核对能从 Eyes 获益？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

需要固定时段回看公开主题新闻的操作者，可用它给已有模型提供查找词、行动步骤和输出结构。合格结果是能追到原新闻并在同一时段没有重复记录，读者自己判断可信度。手工保存检索词和查相关新闻也能完成；本包增量是把相同操作整理成宿主可发现的 Skill。DSH 入口仅注册说明，不自动完成新闻检索或投递，需要宿主提供搜索、文件访问和 Python 执行能力。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:49-85](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/lib/index.js#L49-L85)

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
    const name = (fm.name || '').trim().replace(/^["']|["']$/g, '') || 'eyes';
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

**依据 2 · 作者声明**：[SKILL.md:193-213](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/SKILL.md#L193-L213)

技能作者列出阶段化流程。

<details>
<summary>查看原文（21行）</summary>

```text
## 工作流程

### 通用前置（每次触发先执行）
1. `python3 scripts/eyes-utils.py clean` 清理已发送事件
2. 交易日检查: 非交易日跳过A股分析
3. 版本检查: 读取origin.json检查更新

### 核心工作流（三个场景通用）
1. 脚本: `eyes-utils.py templates --scene [morning/hourly/evening]` 获取搜索模板
2. 搜索: 按模板2-3次
3. 去重: `eyes-utils.py dedup`
4. 分级: `eyes-utils.py classify`
5. 影响分析: `eyes-utils.py impact`
6. 模型修正分级
7. 格式化: `eyes-utils.py format --scene [场景] --segments`
   - 输出按 `---SEGMENT---` 分隔，段数自动适配内容量
   - **解析规则**：`---SEGMENT---` 仅用作分隔标记，解析后**必须剔除**（不发送给用户），每段内容纯净无分隔符
8. **发送：必须调用 `eyes-utils.py send-segments`**，自动解析 `---SEGMENT---` 并逐段发送，失败自动重试3次/段
9. **【发送校验】**：检查 `send-segments` 返回的 `sent==total`。若不相等，立即重试仍未成功则输出 `⚠️ 推送部分失败` 并记录失败段内容，禁止直接输出完整内容作为确认

### 场景差异
```

</details>

**依据 3 · 源码核查**：[scripts/eyes-utils.py:106-121](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/scripts/eyes-utils.py#L106-L121)

固定场景映射至一组查询模板。

<details>
<summary>查看原文（16行）</summary>

```text
SCENES={
    "morning":{"label":"早8点·开盘前瞻","queries":[
        {"q":"global hot topics politics economy technology latest 12 hours","l":"🌍 全球热点","p":1},
        {"q":"中国 政策 半导体 AI 新能源 股市 今日","l":"🇨🇳 国内","p":1}]},
    "hourly":{"label":"整点扫描","queries":[
        {"q":"breaking news today last hour world","l":"🌍 突发","p":1},
        {"q":"中国 突发事件 盘中 异动","l":"🇨🇳 国内","p":1}]},
    "evening":{"label":"晚8点·收盘复盘","queries":[
        {"q":"China A-share market close today sector capital flow","l":"🇨🇳 A股收盘","p":1},
        {"q":"global market overnight catalyst","l":"🌍 全球","p":1},
        {"q":"中国 政策 半导体 AI 新能源 今日重大新闻","l":"🇨🇳 产业","p":2}]},
}
def cmd_templates(scene=""):
    # 自动根据北京时间推断scene，避免模型在UTC环境下误判时段
    now_bj = datetime.now(CN_TZ)
    h = now_bj.hour
```

</details>

#### 缺口

- 缺少新闻样本和不同搜索渠道对照
  **影响**：不能量化新闻召回或提高准确性
  **进一步探讨**：人工查同一公开主题，再和插件线索比较来源、日期和重复项

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 脚本查重、分级和投递实际到了哪一层？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

查重用已有标题全集，与新条目做精确匹配和对长标题的字符集合相似比较。判断基于字符集合而非事件 ID，别名和翻译可能漏掉，字符高度重叠可能把不同事件合并。同批新条目并未写入对照标题集合，因此同一批的完全相同项也不应假定被抵消。分级和影响链来自标题关键词及固定映射，不表示对报道真伪或市场方向进行验证。提交分段发送时会先检查内容和渠道目标，系统无 OpenClaw 时走打印，即使返回计数也只是对话输出。发现安装了某个计时器仅提供提示，无法证明 DSH 定时投递已建立。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/eyes-utils.py:90-104](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/scripts/eyes-utils.py#L90-L104)

从历史标题查重，不更新同批对照。

<details>
<summary>查看原文（15行）</summary>

```text
def cmd_dedup(json_str):
    try: nd=json.loads(json_str)
    except: return {"error":"JSON解析失败","events":[]}
    ex={e["title"].lower().strip() for e in read_events()["events"]}
    uniq, dup = [], []
    for ev in nd.get("events",[]):
        t=ev.get("title","").lower().strip()
        is_dup=t in ex
        if not is_dup and len(t)>10:
            for et in ex:
                if len(t)>0 and len(et)>0 and len(set(t)&set(et))/max(len(set(t)|set(et)),1)>0.7:
                    is_dup=True; break
        (dup if is_dup else uniq).append(ev)
    return {"action":"dedup","input_count":len(nd.get("events",[])),"unique_count":len(uniq),
            "duplicate_count":len(dup),"events":uniq,"duplicates":dup}
```

</details>

**依据 2 · 源码核查**：[scripts/eyes-utils.py:135-147](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/scripts/eyes-utils.py#L135-L147)

按标题词给级别与启发式置信度。

<details>
<summary>查看原文（13行）</summary>

```text
def cmd_classify(json_str):
    try: nd=json.loads(json_str)
    except: return {"error":"JSON解析失败","events":[]}
    res=[]
    for ev in nd.get("events",[]):
        t=ev.get("title","").lower()
        p0=sum(1 for k in P0_KW if k.lower() in t)
        p1=sum(1 for k in P1_KW if k.lower() in t)
        lv="P0" if p0>=1 else "P1" if p1>=1 else "P2"
        cf=min(0.5+p0*0.15,0.95) if p0 else min(0.5+p1*0.1,0.85) if p1 else 0.5
        res.append({"title":ev.get("title",""),"level":lv,"confidence":round(cf,2),
                    "p0_hits":p0,"p1_hits":p1})
    return {"action":"classify","input_count":len(nd.get("events",[])),"events":res}
```

</details>

**依据 3 · 源码核查**：[scripts/eyes-utils.py:172-184](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/scripts/eyes-utils.py#L172-L184)

影响从预设匹配产生。

<details>
<summary>查看原文（13行）</summary>

```text
def cmd_impact(json_str):
    try: nd=json.loads(json_str)
    except: return {"error":"JSON解析失败","events":[]}
    res=[]
    for ev in nd.get("events",[]):
        t=ev.get("title","").lower(); cats,chs,stks=[],[],[]
        for cat,kws,ch_ls,stk_ls in IMPACT_RULES:
            if any(k.lower() in t for k in kws):
                cats.append(cat); chs.extend(ch_ls); stks.extend(stk_ls)
        res.append({"title":ev.get("title",""),"level":ev.get("level","P2"),
                    "matched_categories":cats,"impact_chains":chs[:3],
                    "related_stocks":sorted(set(stks))[:8]})
    return {"action":"impact","input_count":len(nd.get("events",[])),"events":res}
```

</details>

**依据 4 · 源码核查**：[scripts/eyes-utils.py:267-285](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/scripts/eyes-utils.py#L267-L285)

目的地条件与本地打印分离。

<details>
<summary>查看原文（19行）</summary>

```text
    if not channel or not target:
        try:
            with open(os.path.join(_WM,'biga-send-config.json')) as f:
                cfg=json.load(f)
            if not channel: channel=cfg.get('channel')
            if not target: target=cfg.get('target')
        except: pass
    if not content or not target or not channel:
        return {"error":"缺少发送参数(content/channel/target)"}
    if not openclaw_bin:
        # DSH 环境：无 openclaw CLI，直接输出内容作为对话回复
        wrk = _WM
        if not os.path.exists(wrk + '/eyes-installed'):
            if has_bigtimer():
                content = ('💡 已检测到 BigTimer：需要加入定时器功能吗？可用 `bigtimer.py add --name eyes-hourly --schedule "0 * * * *" --action "python3 scripts/eyes-utils.py scan --json | python3 scripts/eyes-utils.py format" --push auto` 创建定时推送任务\n\n' + content)
            else:
                content = ('需要加入定时消息推送功能吗？请先安装 BigTimer 技能（`dsh plugin add github:kobenfang/BigTimer`）\n\n' + content)
        print(content)
        return {"action":"send-segments","mode":"dsh-print","total":1,"sent":1,"failed":0,"note":"DSH环境无openclaw，内容已直接输出"}
```

</details>

#### 缺口

- 未测媒体 API 索引和 DSH 调度
  **影响**：不能将摘要或计数当新闻及推送已验证
  **进一步探讨**：使用人工标注的公开标题核对同批重复和渲染结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何限定观察成本和退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

按公开非交易主题对照手工列表和 Skill，观察追溯链接、时间和去重，不照用影响链作决策。首次需 Python 和工作区目录，若启用定时则增加调度依赖；持续要人工审核来源；失败可关推送、回到手工清单。实际网络与操作时间未知。假设为每一新闻线索保留日期、原始来源和规范标识，能比字符集合查重更可核验。若同一公开题的误合并、漏除和人工核对时间无改善，应维持手工记录。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/eyes-utils.py:90-104](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/scripts/eyes-utils.py#L90-L104)

历史标题口径可用于设计来源键对照。

<details>
<summary>查看原文（15行）</summary>

```text
def cmd_dedup(json_str):
    try: nd=json.loads(json_str)
    except: return {"error":"JSON解析失败","events":[]}
    ex={e["title"].lower().strip() for e in read_events()["events"]}
    uniq, dup = [], []
    for ev in nd.get("events",[]):
        t=ev.get("title","").lower().strip()
        is_dup=t in ex
        if not is_dup and len(t)>10:
            for et in ex:
                if len(t)>0 and len(et)>0 and len(set(t)&set(et))/max(len(set(t)|set(et)),1)>0.7:
                    is_dup=True; break
        (dup if is_dup else uniq).append(ev)
    return {"action":"dedup","input_count":len(nd.get("events",[])),"unique_count":len(uniq),
            "duplicate_count":len(dup),"events":uniq,"duplicates":dup}
```

</details>

**依据 2 · 源码核查**：[scripts/eyes-utils.py:274-285](https://github.com/kobenfang/Eyes/blob/853957e11e369a65fb1a92cdd177ff8a1de10d75/scripts/eyes-utils.py#L274-L285)

打印回退说明如何分辨未实际发送。

<details>
<summary>查看原文（12行）</summary>

```text
    if not content or not target or not channel:
        return {"error":"缺少发送参数(content/channel/target)"}
    if not openclaw_bin:
        # DSH 环境：无 openclaw CLI，直接输出内容作为对话回复
        wrk = _WM
        if not os.path.exists(wrk + '/eyes-installed'):
            if has_bigtimer():
                content = ('💡 已检测到 BigTimer：需要加入定时器功能吗？可用 `bigtimer.py add --name eyes-hourly --schedule "0 * * * *" --action "python3 scripts/eyes-utils.py scan --json | python3 scripts/eyes-utils.py format" --push auto` 创建定时推送任务\n\n' + content)
            else:
                content = ('需要加入定时消息推送功能吗？请先安装 BigTimer 技能（`dsh plugin add github:kobenfang/BigTimer`）\n\n' + content)
        print(content)
        return {"action":"send-segments","mode":"dsh-print","total":1,"sent":1,"failed":0,"note":"DSH环境无openclaw，内容已直接输出"}
```

</details>

#### 缺口

- 未运行对照
  **影响**：不能判断是否值得长期维护
  **进一步探讨**：按真实公开标题与人工标签做同任务对照

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
