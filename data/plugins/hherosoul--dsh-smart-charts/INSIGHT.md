# Smart Charts

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[0595787](https://github.com/hherosoul/dsh-smart-charts/tree/0595787f346e53c81d617ce3f86888ebbd58b5d8)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hherosoul/dsh-smart-charts) [![npm 30d 696](https://img.shields.io/static/v1?label=npm+30d&message=696&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-smart-charts) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-smart-charts)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中根据 CSV、Excel 或 JSON 生成互动 ECharts 图表。

> **亮点**：把选择图形前的数据画像和实际出图分开，并使用同一 CLI 保存逐图结果及回执。[Q01](#research-q01)

> **主要限制**：批量部分成功和视觉成品不足以证明聚合正确，变换执行仍有平台与权限边界。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 未知意图时怎样从画像走到可核对的 HTML？](#detail-section-11)
  - [Q02 · 实际绘图的依赖与执行边界是什么？](#detail-section-12)
  - [Q03 · 该如何试用，什么提示可能改善统计口径？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合反复从本地表格制作图表并核对统计口径的 DSH 用户。

在表格工具查看字段、透视分组，再自行生成和解释图。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 数据画像 | 查看粒度及质量 | 支持的本地表格，不自动决策选图 |
| HTML 出图 | 生成互动图 | Python 依赖，须复核统计 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 文件系统技能 | 宿主必需 | 注册技能 | 回独立表格工具 |
| Python、Pandas 和读取库 | 绘图必需 | 解析、更新、生成 | 先核环境或回人工 |
| 可写目录 | 出图必需 | 保存 HTML | 指定可用目录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 先核样表与意图 | 不确定时取画像 |
| 2 | Agent 生成并解释 | 核对各图与聚合 |
| 3 | 用户查看成品 | 失败时回看原表 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Python 环境 | 校对输入 | 环境耗时未知 |
| 持续 | 本地计算和文件 | 复核逐图统计 | 实际内存未测 |
| 恢复 | 必要时重生成 | 回看原表 | 重试开销未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 画像 | 解析后给摘要 | 选图对照准确度 |
| 交互成品 | 实际本地 HTML 写出 | 真实浏览器渲染 |

> **思考**：批量部分成功和视觉成品不足以证明聚合正确，变换执行仍有平台与权限边界。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把选择图形前的数据画像和实际出图分开，并使用同一 CLI 保存逐图结果及回执。[Q01](#research-q01)

画像和成品共享数据入口，但批量回执细分结果，不把一个成功映射成全批成功。[Q01](#research-q01)

<a id="detail-section-5"></a>

### 1.4 主要限制

批量部分成功和视觉成品不足以证明聚合正确，变换执行仍有平台与权限边界。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用非敏感样表对照已知总值、绘图结果及逐项警告；有歧义回人工透视。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码与发布路径。未执行绘图、运行环境检查或浏览器验收。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、skills/smart-charts/SKILL.md、skills/smart-charts/requirements.txt、skills/smart-charts/scripts/cli.py、skills/smart-charts/scripts/data_transformer.py、skills/smart-charts/scripts/template.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅检查固定技能代码、Python CLI、变换和模板，未执行目标。
- 下一步：对照重复实体、缺失行和变换后数据，确认图表口径与原件。[Q03](#research-q03)

**分析版本**

- **仓库**：[hherosoul/dsh-smart-charts](https://github.com/hherosoul/dsh-smart-charts)
- **版本号**：8.4.1（[固定提交 0595787](https://github.com/hherosoul/dsh-smart-charts/tree/0595787f346e53c81d617ce3f86888ebbd58b5d8)）
- **版本日期**：2026-09-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在成品回执固化分组、粒度和重复实体提示，可能减少统计口径误解。[Q03](#research-q03)

对照重复实体、缺失行和变换后数据，确认图表口径与原件。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 878 | — | — | 15034 |
| .md | example | 1 | 45 | — | — | 331 |
| .ts | source | 1 | 16 | 11 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/hherosoul/dsh-smart-charts/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/hherosoul/dsh-smart-charts/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/hherosoul/dsh-smart-charts/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从本地数据画像走到可核对的互动图表时，怎样验证选图与聚合口径？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 未知意图时怎样从画像走到可核对的 HTML？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常从 CSV 或复杂表头 Excel 制作图表的用户可以先取画像。画像阶段解析、按需变换并返回列统计、质量提醒与信号，不需要选图也不落 HTML。图形仍由 Agent 根据实际维度和口径确定，出图入口重新解析输入，向单图或批量引擎传入具体轴和选项，并继承解析警告。批量模式只要至少一项成功就可能整体返回成功，因此要逐项核对。比起手工透视表，交付直接包含互动 HTML 和可复核回执；不能把行数、图中点数和去重实体数相互替代。

#### 证据与依据

**依据 1 · 作者声明**：[skills/smart-charts/SKILL.md:42-56](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/SKILL.md#L42-L56)

作者描述何时先做画像。

<details>
<summary>查看原文（15行）</summary>

```text
## 工作流（先画像，后选型）

`chart_type` 是 CLI 必填参数，而选型的依据（基数、分布、粒度、实体 vs 明细）本来只在选完型之后的 `plot_stats` 里才有——先决策、后取证会让选型变成瞎猜。所以按用户有没有说清意图分两条路：

**A. 用户意图明确**（"对比各地区销售额""看月度趋势""占比构成"）
→ 直接按选型表挑图型 + 轴 + 聚合口径，出图。**不要**为了走流程去跑 profile。若数据撑不起该意图（要趋势却没有时间列、要占比却全是明细行），如实说明并给出可行替代（例如把"趋势"换成按类别对比），不要硬画。

**B. 用户只给了数据，没说想看什么**（最高频）→ 两条命令：

1. `python {skill_base}/scripts/cli.py <file> --profile`（一条命令；只读不渲染不落盘），拿到：每列的 dtype/基数/缺失率/样本/统计、实体粒度（`grain`）、候选洞察信号（`signals`）、疑似非数据行（`row_quality`）。
2. **由你决定**出哪 1~3 张图：读 `columns` 的 dtype/样本/基数自行判断哪列是 ID、哪列是维度、哪列是度量，结合 `signals` 挑出值得讲的发现，据此定图型 + 轴 + 聚合口径，直接出图（`--transform-code` 聚合/透视 + `--title` 结论 + `--annotation` 解读）。交付时说明"为什么是这几张"。

> `signals` 里最值得优先出图的是 `divergent_category`（某类别逆势变化）与 `trend`：它们最容易被整体均值掩盖，也正是"用户自己没想到但一看就懂"的发现。

> **MUST NOT** 把选型责任推回给用户（"你想看趋势、对比还是占比？"）——哪列是 ID、哪列是维度、出什么图，是 agent 从画像客观事实自行判断的活，不是菜单让用户挑。
```

</details>

**依据 2 · 源码核查**：[skills/smart-charts/scripts/cli.py:371-415](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/scripts/cli.py#L371-L415)

实际画像路径和支持参数边界。

<details>
<summary>查看原文（45行）</summary>

```text
def run_profile(argv) -> int:
    """数据画像：解析文件 → （可选 transform）→ build_profile → JSON。

    只读不写盘，不需要图表类型。解析期的可观测性提醒（数值列降级）一并透出，
    避免"改了数据却不告诉调用方"。

    --profile 模式下只认白名单参数；出图专用的参数（--x-axis/--title/...）在此
    阶段无意义，出现即报结构化错误，绝不静默忽略（否则 agent 传了参数却
    拿到与预期不符的画像，还以为参数生效了）。
    """
    invalid = _profile_invalid_flags(argv)
    if invalid:
        _emit_error(ChartError(
            f"--profile 模式下以下参数无效（出图阶段才生效）: {', '.join(invalid)}",
            ErrorCode.CHART_CONFIG_ERROR,
            details={
                'invalid_flags': invalid,
                'allowed': sorted(_PROFILE_WHITELIST),
                'suggestion': '画像阶段只支持 --skiprows / --header-row / --sheet / '
                              '--transform-code / --drop-rows；其余参数请留到出图命令',
            },
        ))
        return 1
    try:
        ns = build_parser().parse_args([a for a in argv if a != '--profile'])
    except SmartChartsError as e:
        _emit_error(e)
        return 1
    sheet_name = ns.sheet
    if sheet_name is not None and sheet_name.lstrip('-').isdigit():
        sheet_name = int(sheet_name)
    try:
        dp = DataParser()
        df = dp.parse_file(ns.file_path, skiprows=ns.skiprows,
                           header_row=ns.header_row, sheet_name=sheet_name,
                           drop_rows=_parse_drop_rows(ns.drop_rows))
        # 取证前先清洗：--transform-code 在画像阶段同样生效（与出图路径同款调用），
        # 否则 profile 看到的是脏帧，grain/signals 全被污染
        if ns.transform_code:
            df = DataTransformer().transform(df, ns.transform_code)
        prof = build_profile(df)
        # 合并而非覆盖：build_profile 若未来自己也产出 advisories，不能被解析层的清掉
        prof['advisories'] = list(prof.get('advisories', [])) + list(dp.advisories)
        print(json.dumps(prof, ensure_ascii=False, indent=2, default=str))
        return 0
```

</details>

**依据 3 · 源码核查**：[skills/smart-charts/scripts/cli.py:316-349](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/scripts/cli.py#L316-L349)

实际生成流程及批量部分失败。

<details>
<summary>查看原文（34行）</summary>

```text
        dp = DataParser()
        df = dp.parse_file(ns.file_path, skiprows=ns.skiprows, header_row=ns.header_row,
                           sheet_name=sheet_name, drop_rows=_parse_drop_rows(ns.drop_rows))
        gen = ChartGenerator(output_dir=ns.output_dir, theme=ns.theme)
        # 解析期产生的可观测性提醒（合计行排除、数值列降级等）透传给图表输出，
        # 避免"改了数据却不告诉调用方"
        parse_advisories = list(dp.advisories)

        if charts_json is not None:
            # 多图模式：一次解析，批量生成；全局 transform 先应用，再执行各图配置
            charts_cfg = _parse_charts_json(charts_json)
            if ns.transform_code:
                df = DataTransformer().transform(df, ns.transform_code)
            result = gen.generate_multi_charts(df, charts_cfg, width=ns.width, height=ns.height,
                                               lang=ns.lang, dry_run=ns.dry_run,
                                               target=ns.target,
                                               geo=ns.geo, geo_path=ns.geo_path,
                                               extra_advisories=parse_advisories)
            items = result['charts']
            succeeded = sum(1 for c in items if c.get('success'))
            summary = {'total': len(items), 'succeeded': succeeded, 'failed': len(items) - succeeded}
            print(json.dumps({'charts': items, 'summary': summary}, ensure_ascii=False))
            if succeeded == 0:
                sys.exit(1)
        else:
            result = gen.generate_chart(
                df, ns.chart_type, title=ns.title, x_axis=ns.x_axis, y_axis=y_axis_cols,
                transform_code=ns.transform_code, width=ns.width, height=ns.height,
                lang=ns.lang, label_col=ns.label_col, color_by=ns.color_by,
                annotation=ns.annotation, subtitle=ns.subtitle, sort=ns.sort,
                y_scale=ns.y_scale, label=ns.label, dry_run=ns.dry_run,
                target=ns.target, x_name=ns.x_name, y_names=y_names,
                series_names=series_names, geo=ns.geo, geo_path=ns.geo_path,
                extra_advisories=parse_advisories,
```

</details>

#### 缺口

- 无同条件表格透视对照
  **影响**：无法衡量选图或聚合正确性
  **进一步探讨**：以预先审定分组总值和重复行构造样例，分别核图、警告和数据

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 实际绘图的依赖与执行边界是什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

TS 宿主只负责让技能可见，实际读表及绘图由外部 Python 进程执行。Pandas、NumPy 及依格式所需 Excel 库需另行满足；图的 HTML 内联附带 ECharts 资源，在本地写出。数据变换受语法检查和进程内限制，信号时限只适用于支持的平台，不能视为独立权限隔离或普遍资源上界。多图的部分失败应读各项；HTML 作为导出仍可能含原始绘图数据，采纳时核对范围。实际计算和产物大小随数据变化，未测。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:9-15](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/src/index.ts#L9-L15)

宿主真正加载技能资源。

```text
export function apply(ctx: any) {
  return ctx.plugin(SkillFilesystem, {
    providerName: 'smart-charts',
    includeDefaultRoots: false,
    customSkillDirs: [fileURLToPath(new URL('../skills/', import.meta.url))],
    watch: false,
  })
```

**依据 2 · 源码核查**：[skills/smart-charts/requirements.txt:13-18](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/requirements.txt#L13-L18)

固定 Git blob 的 Python 依赖版本声明。

```text

# 核心依赖 (必需)
pandas>=3.0.1,<4.0.0
numpy>=2.4.3,<3.0.0
openpyxl>=3.1.5,<4.0.0
xlrd>=2.0.1,<3.0.0
```

**依据 3 · 源码核查**：[skills/smart-charts/scripts/data_transformer.py:342-375](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/scripts/data_transformer.py#L342-L375)

进程内执行和平台时限分支。

<details>
<summary>查看原文（34行）</summary>

```text
        # 限制递归深度，防止递归攻击导致栈溢出
        original_recursion_limit = sys.getrecursionlimit()
        sys.setrecursionlimit(self.SANDBOX_MAX_RECURSION)

        # 超时机制
        timed_out = [False]

        def _timeout_handler(signum, frame):
            timed_out[0] = True
            raise TimeoutError("转换代码执行超时")

        # 优先使用 signal（Unix），不支持时跳过（Windows 无 SIGALRM）
        use_signal = False
        old_handler = None
        try:
            if hasattr(signal, 'SIGALRM'):
                use_signal = True
                old_handler = signal.signal(signal.SIGALRM, _timeout_handler)
                signal.alarm(self.timeout)
        except (ImportError, ValueError, OSError):
            pass

        try:
            # P2-print 修复：把 transform 代码里的 print 重定向到 stderr，
            # 避免污染 cli.py 末尾输出到 stdout 的 JSON 契约。
            with contextlib.redirect_stdout(sys.stderr):
                exec(code, ns)
        except TimeoutError:
            raise TransformError(
                f"转换代码执行超时（超过 {self.timeout} 秒），可能存在无限循环",
                ErrorCode.TRANSFORM_EXEC_ERROR,
                details={'code': code, 'timeout': self.timeout,
                         'suggestion': '检查代码是否含死循环或过重计算；如需更复杂处理，请在本地用 pandas 完成后再导入'},
            )
```

</details>

**依据 4 · 源码核查**：[skills/smart-charts/scripts/template.py:88-93](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/scripts/template.py#L88-L93)

读取项目内 ECharts 资产。

```text
def _load_echarts_js() -> str:
    """读取并缓存 ECharts JS 内容，用于内联到 HTML。"""
    global _ECHARTS_JS_CACHE
    if _ECHARTS_JS_CACHE is None:
        _ECHARTS_JS_CACHE = ECHARTS_LOCAL.read_text(encoding='utf-8')
    return _ECHARTS_JS_CACHE
```

**依据 5 · 源码核查**：[skills/smart-charts/scripts/template.py:474-487](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/scripts/template.py#L474-L487)

写本地 HTML。

<details>
<summary>查看原文（14行）</summary>

```text
    chart.setOption({{ title: {{ text: newTitle }} }});
    currentDownloadName = newTitle.replace(/[\\\\/:*?"<>|]/g, '_').substring(0, 30);
    editHintEl.textContent = '{title_updated_msg}';
    editHintEl.style.color = '{th["accent"]}';
    setTimeout(function() {{ editHintEl.style.color = ''; }}, 3000);
  }} else {{
    titleEl.textContent = originalTitle;
  }}
}});
</script>
</body>
</html>"""
        path.write_text(html, encoding='utf-8')
        return path
```

</details>

#### 缺口

- 缺真实宿主的大表、版本及错误恢复观测
  **影响**：不能承诺读写兼容和资源占用
  **进一步探讨**：用受控样表及更大副本检查实际入口、逐图失败、耗时与文件大小

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 该如何试用，什么提示可能改善统计口径？

**研究主题**：采用判断、新假设与验证

#### 完整回答

用非敏感样表先确定重复实体及已知总值，再看报告与 HTML 能否还原分组聚合、缺失行和降级。聚合解释无法复查或份数不全时改回人工透视。进一步的假设是在现有回执中固定列出各图的分组列、聚合方法与受影响的重复实体，而非只显示点数。源行数、绘图行数、实体数和已有警告能组成对照组。若不能减少把行级平均误作组级平均的次数，保留现有回执。

#### 证据与依据

**依据 1 · 作者声明**：[skills/smart-charts/SKILL.md:64-69](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/SKILL.md#L64-L69)

作者说明回执及口径差异。

```text
3. pie/bar/treemap/funnel 等按「1 个分类列 + 1 个数值列」读数据（文档里的 `name`/`value` 指**角色**，不是要求列名叫这个——保留原列名可读性好，也不必多写一次 rename）；分类频次图先用 transform 聚合成这两列，再用 `--x-axis <分类列> --y-axis <数值列>` 指定
4. 成功时 stdout：`success`/`html_path`/`chart_type`/`title`/`source_rows`/`plotted_rows`/`unique_entities`/`data_rows`/`data_preview`（绘图数据前 10 行，口径校对用）/`annotation_source`/`plot_stats`（绘图数据完整统计摘要，写解读用；32 类全覆盖）；`assumptions`（CLI 代做的自动选择）与 `advisories`（口径提醒）仅在非空时出现——**没有该字段表示"本次无自动选择/无提醒"**，不是缺失
5. **校对口径直接读 stdout 的 `data_preview` + `data_rows`，不要打开 HTML 去搜数据**——`data_preview` 是渲染帧中 **x/y 列的前 10 行**（与渲染同源同帧，但不含未参与绘图的辅助列）；`data_rows` 是实际绘图行数。需要核对 transform 产出的辅助列时，用 transform 内 `print(df.columns)`/`print(df.head())`（走 stderr、不污染 stdout）或另行 `--dry-run`
6. **聚合口径对账读 `source_rows` / `plotted_rows` / `unique_entities`**：`source_rows`=transform 前原始行数，`plotted_rows`=实际绘图行数，`unique_entities`=去重实体数（有 `--label-col` 取该列，否则取 x 列）。**注意**：`plotted_rows == source_rows` 只说明"没有聚合"，而散点/箱线等以行为单位的图本来就不该聚合——判据要配合图型语义使用，别把它当通用错误信号。真正的机械判据是 `advisories` 里的「疑似未聚合」：x 轴取值数 < 行数且该图型要求"一个 x 对应一个 y"，此时 `plot_stats` 的 max/min/mean 是行级而非该维度整体
7. **意图不明确时 MUST 先跑 `--profile`**（`python {skill_base}/scripts/cli.py <file> --profile`，不需要图表类型）。它返回每列的 dtype/基数/缺失率/样本/统计、`grain`、`signals`、`row_quality`——这些是**客观事实**，是选型的依据；哪列是 ID、哪列是维度、出什么图，由你从这些事实自行判断，profile 不代笔（不产出 role 归类或图型建议）
8. **交付前 MUST 读 `assumptions` + `advisories`**：`assumptions` 是 CLI 替你做的自动选择（x/y 自动取值等），`advisories` 是"生成成功但你可能想要另一种口径"的提醒（疑似未聚合、饼图类别过多、数值列部分降级…）。两者都要在交付语里呼应——用户不同意的假设，一句话就能重生成
```

**依据 2 · 源码核查**：[skills/smart-charts/scripts/cli.py:320-339](https://github.com/hherosoul/dsh-smart-charts/blob/0595787f346e53c81d617ce3f86888ebbd58b5d8/skills/smart-charts/scripts/cli.py#L320-L339)

警告传递且报告有逐图结果。

<details>
<summary>查看原文（20行）</summary>

```text
        # 解析期产生的可观测性提醒（合计行排除、数值列降级等）透传给图表输出，
        # 避免"改了数据却不告诉调用方"
        parse_advisories = list(dp.advisories)

        if charts_json is not None:
            # 多图模式：一次解析，批量生成；全局 transform 先应用，再执行各图配置
            charts_cfg = _parse_charts_json(charts_json)
            if ns.transform_code:
                df = DataTransformer().transform(df, ns.transform_code)
            result = gen.generate_multi_charts(df, charts_cfg, width=ns.width, height=ns.height,
                                               lang=ns.lang, dry_run=ns.dry_run,
                                               target=ns.target,
                                               geo=ns.geo, geo_path=ns.geo_path,
                                               extra_advisories=parse_advisories)
            items = result['charts']
            succeeded = sum(1 for c in items if c.get('success'))
            summary = {'total': len(items), 'succeeded': succeeded, 'failed': len(items) - succeeded}
            print(json.dumps({'charts': items, 'summary': summary}, ensure_ascii=False))
            if succeeded == 0:
                sys.exit(1)
```

</details>

#### 缺口

- 追加提示的效果未经对照
  **影响**：不能计入当前能力
  **进一步探讨**：使用两类粒度不同的合成表，比较人工理解错误和核查时间

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
