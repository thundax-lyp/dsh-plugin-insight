# ListForm

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[33b73a1](https://github.com/kobenfang/ListForm/tree/33b73a13d98e442220eb0e5420fe8b0916fab961)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kobenfang/ListForm)
<!-- END META -->

> **功能**：为 DSH 提供台账录入、筛选、汇总和附件登记的 Skill，数据由本地 Python 脚本保存。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，模型输入可落到带 ID 的本地索引，并从简单过滤得到汇总。

> **主要限制**：[Q02](#research-q02) 显示，没有整批事务、健全字段验证及完整附件生命周期。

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
  - [Q01 · 适合替代哪一段手工台账？](#detail-section-11)
  - [Q02 · 程序如何保存、汇总和删除，哪里会失真？](#detail-section-12)
  - [Q03 · 怎样验证可用录入边界与退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要记录个人示例物品或简单日志的人，可把描述整理到可回查的本地条目。

已有表格可直接保存、检查、纠错和算汇总。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 台账 Skill | 构造本地记录 | 依赖模型归类 |
| 查询和统计 | 按类型与日期查看 | 要人工核对数值 |
| 附件归档 | 保存引用材料 | 删除记录不等于附件消失 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Python 与独立数据目录 | 是 | 保存本地记录 | 回原表 |
| DSH Skills | 宿主挂载时 | 组织模型操作 | 可人工录入 |
| 附件可读 | 附带材料时 | 复制并关联 | 不假设自动恢复 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 固定可丢弃工作区 | 避免写正式账簿 |
| 录入 | 用合成记录做单人测试 | 读回 ID、日期及文件 |
| 退出 | 对照原表后停止写入 | 保留可查看原记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 持久目录 | 准备示例和字段 | 未测 |
| 持续 | 附件空间与模型调用 | 核对分类和数值 | 现金未知 |
| 恢复 | 备份副本 | 检查缺失或孤立附件 | 并发未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 结构化记录 | 带 ID 与本地时间 | 真实分类准确率 |
| 指定汇总 | 从 JSON 按字段聚合 | 非法数字对业务影响 |
| 附件 | 先复制再关联 | 完整清理和恢复 |

> **思考**：[Q02](#research-q02) 显示，没有整批事务、健全字段验证及完整附件生命周期。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，模型输入可落到带 ID 的本地索引，并从简单过滤得到汇总。

技能引导模型构造字段，脚本用按类型划分的 JSON 保存，并复制指定附件。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 显示，没有整批事务、健全字段验证及完整附件生命周期。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只用可丢弃数据，看到报表与原条目不符时回到表格。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对宿主技能注册和包内脚本路径。任务实际效果尚未运行验证。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、cordis.patch.yml、lib/index.js、SKILL.md、scripts/list.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码与技能原文核查，未安装或执行目标代码、服务或真实投递。
- 下一步：比较同一批输入的字段正确率、遗漏与复核时间。

**分析版本**

- **仓库**：[kobenfang/ListForm](https://github.com/kobenfang/ListForm)
- **版本号**：1.0.0（[固定提交 33b73a1](https://github.com/kobenfang/ListForm/tree/33b73a13d98e442220eb0e5420fe8b0916fab961)）
- **版本日期**：2026-08-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 提出，给类型写入、数值校验和附件分别保留确认。

比较同一批输入的字段正确率、遗漏与复核时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 18 | 14 | 3 | — |
| .md | source | 4 | 260 | — | — | 2019 |
| .js | source | 1 | 85 | 74 | 6 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/kobenfang/ListForm/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：个人台账从模型输入到本地记录，怎样确认输入、结果和附件都一致？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 适合替代哪一段手工台账？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

个人记录示例备品、活动或开支时，可口述项目、日期和类别，由技能引导模型构造本地记录。合格结果是能按 ID 找到原条目，查看附件，日期和数值保真。小规模人工表格已有编辑、核对和排序入口；这个组件增量是让模型按照清单流程组织录入，再由脚本产出可查询结构。本宿主仅注册 Skill；自动分类由模型读说明执行，程序接收结构化参数后保存。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:49-85](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/lib/index.js#L49-L85)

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
    const name = (fm.name || '').trim().replace(/^["']|["']$/g, '') || 'list';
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

**依据 2 · 作者声明**：[SKILL.md:64-101](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/SKILL.md#L64-L101)

指引描述模型构造字段和调用 Python。

<details>
<summary>查看原文（38行）</summary>

```text
## 脚本工具

所有数据操作通过 `scripts/list.py`，模型不直接改 JSON：

| 操作 | 命令 |
|------|------|
| 新增记录 | `python3 scripts/list.py add <type> --data '{"k":"v"}' [--image <path>]` |
| 查询记录 | `python3 scripts/list.py query <type> [--from DATE] [--to DATE] [--filter JSON]` |
| 周期汇总 | `python3 scripts/list.py summary <type> [--from DATE] [--to DATE] [--by category]` |
| 列出类型 | `python3 scripts/list.py types` |
| 新增类型 | `python3 scripts/list.py new-type <type> --fields '{"字段":"类型"}'` |
| 删除记录 | `python3 scripts/list.py delete <type> <id>` |

## 核心工作流程

### 1. 自动分类录入（最常用）

用户说「记一下 XXX」，自动判断类型并保存：

**判断逻辑**（由上到下匹配）：
1. 含金额数字 → **expenses**（支出），如"记一下今天吃饭200"
2. 含出货/发货/件数 → **shipments**（出货），如"记一下发了50件到广州"  
3. 含日志/运行/状态 → **logs**（运行日志），如"记一下服务器正常"
4. 含图片附件 → **photos**（图片归档），无文本时用"图片归档"类型
5. 其他 → 问用户确认类型，或创建新类型

**操作步骤**：
1. 判断属于哪个类型
2. 提取关键字段（金额/分类/数量/目的地等）
3. 如该类型 JSON 不存在 → `new-type` 自动创建，按内容推断字段
4. `python3 scripts/list.py add <type> --data 'JSON' [--image <path>]`
5. 回复确认"已记录"

**判断示例**：

| 用户说 | 自动识别 | 存入 |
|--------|---------|------|
| "记一下今天吃饭200" | expenses | `{category:"餐饮",amount:200,note:"今天吃饭"}` |
```

</details>

**依据 3 · 源码核查**：[scripts/list.py:49-68](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/scripts/list.py#L49-L68)

脚本用 ID 和本地时间生成记录。

<details>
<summary>查看原文（20行）</summary>

```text
def cmd_add(t,data,image=None):
    d=_load(t)
    rec={
        "id":uuid.uuid4().hex[:12],
        "timestamp":datetime.now().astimezone().isoformat(),
        "data":data,
        "tags":data.pop("tags",[]),
        "attachments":[]
    }
    if image:
        os.makedirs(os.path.join(DATA_DIR,"attachments"),exist_ok=True)
        ext=os.path.splitext(image)[1] or ".file"
        fname=f"{rec['id']}{ext}"
        dst=os.path.join(DATA_DIR,"attachments",fname)
        import shutil
        shutil.copy2(image,dst)
        rec["attachments"].append(fname)
    d["records"].append(rec)
    _save(t,d)
    print(json.dumps({"ok":True,"id":rec["id"],"timestamp":rec["timestamp"]},ensure_ascii=False))
```

</details>

#### 缺口

- 没有比对表格录入准确性和用户时间
  **影响**：不能为真实财务或业务账本背书
  **进一步探讨**：用合成条目对照表格的可追溯性、人工纠错和保存结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 程序如何保存、汇总和删除，哪里会失真？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

脚本按工作区内每种类型一个 JSON 保存。读取旧文件、复制附件和整文件覆盖是不同动作，源码没有锁、原子替换或联合事务，普通单操作者可以读回 ID，但多调用并发不适合视为可靠系统。新增记录接收结构化字段，没有按类型字段声明进行全面校验；查询逐条按日期和字段筛选。汇总把不能转换为数字的 amount 当零，无法从报表区分零值和转换失败。删除只移除记录并写 JSON，看不到附件同步清理。首次要固定指定的工作区并确认无其他调用写同类型，回退靠人工保留原表或文件备份。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/list.py:13-27](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/scripts/list.py#L13-L27)

工作区路径、读取和普通整文件写入。

<details>
<summary>查看原文（15行）</summary>

```text
DATA_DIR = os.path.join(os.environ.get('DSH_WORKSPACE') or os.environ.get('OPENCLAW_WORKSPACE') or _ws_fallback(), "memory", "list-data")

def _path(t):
    return os.path.join(DATA_DIR,f"{t}.json")

def _load(t):
    p=_path(t)
    if not os.path.exists(p):
        return {"config":{"fields":{}},"records":[]}
    with open(p) as f: return json.load(f)

def _save(t,data):
    os.makedirs(DATA_DIR,exist_ok=True)
    with open(_path(t),"w") as f: json.dump(data,f,ensure_ascii=False,indent=2)

```

</details>

**依据 2 · 源码核查**：[scripts/list.py:49-68](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/scripts/list.py#L49-L68)

先附件、再更新记录。

<details>
<summary>查看原文（20行）</summary>

```text
def cmd_add(t,data,image=None):
    d=_load(t)
    rec={
        "id":uuid.uuid4().hex[:12],
        "timestamp":datetime.now().astimezone().isoformat(),
        "data":data,
        "tags":data.pop("tags",[]),
        "attachments":[]
    }
    if image:
        os.makedirs(os.path.join(DATA_DIR,"attachments"),exist_ok=True)
        ext=os.path.splitext(image)[1] or ".file"
        fname=f"{rec['id']}{ext}"
        dst=os.path.join(DATA_DIR,"attachments",fname)
        import shutil
        shutil.copy2(image,dst)
        rec["attachments"].append(fname)
    d["records"].append(rec)
    _save(t,d)
    print(json.dumps({"ok":True,"id":rec["id"],"timestamp":rec["timestamp"]},ensure_ascii=False))
```

</details>

**依据 3 · 源码核查**：[scripts/list.py:70-106](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/scripts/list.py#L70-L106)

查询条件与转换失败的默认值。

<details>
<summary>查看原文（37行）</summary>

```text
def cmd_query(t,from_date,to_date,filter_json):
    d=_load(t)
    if from_date:
        d["records"]=[r for r in d["records"] if r["timestamp"][:10]>=from_date]
    if to_date:
        d["records"]=[r for r in d["records"] if r["timestamp"][:10]<=to_date]
    if filter_json:
        f=json.loads(filter_json)
        def match(r):
            for k,v in f.items():
                rv=r["data"].get(k)
                if isinstance(v,str) and isinstance(rv,str):
                    if v.lower() not in rv.lower(): return False
                elif rv!=v: return False
            return True
        d["records"]=[r for r in d["records"] if match(r)]
    d["count"]=len(d["records"])
    print(json.dumps(d,ensure_ascii=False))

def cmd_summary(t,from_date,to_date,group_by):
    d=_load(t)
    orig=len(d["records"])
    if from_date:
        d["records"]=[r for r in d["records"] if r["timestamp"][:10]>=from_date]
    if to_date:
        d["records"]=[r for r in d["records"] if r["timestamp"][:10]<=to_date]
    total=len(d["records"])
    gb=group_by or "category"
    groups={}
    for r in d["records"]:
        val=r["data"].get(gb,"未分类")
        amt=r["data"].get("amount",0)
        try: amt=float(amt)
        except: amt=0
        if val not in groups: groups[val]={"count":0,"total":0.0}
        groups[val]["count"]+=1
        groups[val]["total"]+=amt
```

</details>

**依据 4 · 源码核查**：[scripts/list.py:112-124](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/scripts/list.py#L112-L124)

汇总条件和删除只改记录。

<details>
<summary>查看原文（13行）</summary>

```text
    if "amount" in d["config"].get("fields",{}):
        out["grand_total"]=round(sum(v["total"] for v in groups.values()),2)
    print(json.dumps(out,ensure_ascii=False))

def cmd_delete(t,rid):
    d=_load(t)
    before=len(d["records"])
    d["records"]=[r for r in d["records"] if r["id"]!=rid]
    if len(d["records"])==before:
        print(json.dumps({"error":f"未找到id: {rid}"},ensure_ascii=False))
        sys.exit(1)
    _save(t,d)
    print(json.dumps({"ok":True,"deleted":rid},ensure_ascii=False))
```

</details>

#### 缺口

- 未执行崩溃和并发场景
  **影响**：只确认源码设计，无法给实际数据一致性保证
  **进一步探讨**：在合成数据中检查拒绝非法金额、附件对账与单写者条件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证可用录入边界与退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在独立工作区只录公开样例，按相同内容分别录进手工表和插件，只做一小批单写入者登记。确认有效记录数、索引、附件是否实际存在及人工纠错次数。初次依赖 Python 和正确工作区，持续要核对模型字段，恢复需要从备份重读；费用未测。将导入前字段验证、非数字诊断、只操作已确认 ID 及附件状态做成明确回执，可能让用户更早发现不完整。若回执不能降低漏账、误汇总或恢复负担，则用原表。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/list.py:49-68](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/scripts/list.py#L49-L68)

可核对记录写入阶段。

<details>
<summary>查看原文（20行）</summary>

```text
def cmd_add(t,data,image=None):
    d=_load(t)
    rec={
        "id":uuid.uuid4().hex[:12],
        "timestamp":datetime.now().astimezone().isoformat(),
        "data":data,
        "tags":data.pop("tags",[]),
        "attachments":[]
    }
    if image:
        os.makedirs(os.path.join(DATA_DIR,"attachments"),exist_ok=True)
        ext=os.path.splitext(image)[1] or ".file"
        fname=f"{rec['id']}{ext}"
        dst=os.path.join(DATA_DIR,"attachments",fname)
        import shutil
        shutil.copy2(image,dst)
        rec["attachments"].append(fname)
    d["records"].append(rec)
    _save(t,d)
    print(json.dumps({"ok":True,"id":rec["id"],"timestamp":rec["timestamp"]},ensure_ascii=False))
```

</details>

**依据 2 · 源码核查**：[scripts/list.py:97-114](https://github.com/kobenfang/ListForm/blob/33b73a13d98e442220eb0e5420fe8b0916fab961/scripts/list.py#L97-L114)

金额容错与汇总边界。

<details>
<summary>查看原文（18行）</summary>

```text
    gb=group_by or "category"
    groups={}
    for r in d["records"]:
        val=r["data"].get(gb,"未分类")
        amt=r["data"].get("amount",0)
        try: amt=float(amt)
        except: amt=0
        if val not in groups: groups[val]={"count":0,"total":0.0}
        groups[val]["count"]+=1
        groups[val]["total"]+=amt
    out={
        "type":t,"group_by":gb,"total_records":total,
        "total_records_before_filter":orig,
        "groups":{k:{"count":v["count"],"total":round(v["total"],2)} for k,v in sorted(groups.items(),key=lambda x:-x[1]["total"])}
    }
    if "amount" in d["config"].get("fields",{}):
        out["grand_total"]=round(sum(v["total"] for v in groups.values()),2)
    print(json.dumps(out,ensure_ascii=False))
```

</details>

#### 缺口

- 新回执未实现
  **影响**：没有正确率或成本收益实测
  **进一步探讨**：仅用合成 ID 和不会写生产数据的环境做对照

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
