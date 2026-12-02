# Last30Days 中文研究

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[f560345](https://github.com/Jesseovo/last30days-skill-cn/tree/f560345767af3ff89733d2c2b15714eac6a8f436)

<!-- BEGIN META -->
[![GitHub ★ 2,297](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C297&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jesseovo/last30days-skill-cn)
<!-- END META -->

> **功能**：让 DSH 汇总多个平台近期公开讨论及来源状态。

> **亮点**：模型工具接受主题、日期和来源配置，支持整理为多种格式。对照人工逐个平台记录，它可以把同一批任务陈列在一起，但并不证明抓取全量覆盖。 见 [Q01](#research-q01)。

> **主要限制**：每源并发，单源按期限区分超时、错误、空结果和有结果；超时只放弃该条返回，未证明后台线程立即结束。DSH 默认外层 300 秒还可能先结束整个请求，空结果不可等同无讨论。 见 [Q02](#research-q02)。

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
  - [Q01 · 什么研究任务得到新增输出？](#detail-section-11)
  - [Q02 · 单源失败和外层超时如何影响报告？](#detail-section-12)
  - [Q03 · 只读主目录时会写到哪里？](#detail-section-13)
  - [Q04 · 如何确认缺源时仍有研究价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要对照多个中文平台的研究者整理近期话题

逐平台手工查原始讨论并记录日期和结果

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 模型工具 | 近期研究和热榜。 | 实际隔离、临时数据留存未知 | 
 | Skill | 可安装的研究指引与脚本。 | 实际隔离、临时数据留存未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容 DSH、Python 3.8+、网络和可写工作目录 | 回逐平台手工查原始讨论并记录日期和结果 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 需要对照多个中文平台的研究者整理近期话题 | 固定插件载入 | 
 | 对照 | 比较同一话题原文及每源结果 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容 DSH、Python 3.8+、网络和可写工作目录 | 验收入口 | 实际时间未知 | 
 | 持续 | 每源并发，单源按期限区分超时、错误、空结果和有结果；超时只放弃该条返回，未证明后台线程立即结束。DSH 默认外层 300 秒还可能先结束整个请求，空结果不可等同无讨论。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 逐平台手工查原始讨论并记录日期和结果 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 模型工具调用 Python 研究管线，合并来源并提供报告 | 未实测可用平台及补查成本 |

> **思考**：每源并发，单源按期限区分超时、错误、空结果和有结果；超时只放弃该条返回，未证明后台线程立即结束。DSH 默认外层 300 秒还可能先结束整个请求，空结果不可等同无讨论。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：模型工具接受主题、日期和来源配置，支持整理为多种格式。对照人工逐个平台记录，它可以把同一批任务陈列在一起，但并不证明抓取全量覆盖。 见 [Q01](#research-q01)。

默认缓存与结果目录都会先做实际写入探测，探测失败转系统临时目录；临时目录也不可写会继续失败。显式保存目录还有独立的直接写入路径。安装随包 Skill 与日常研究不同，现有目录默认保留。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

每源并发，单源按期限区分超时、错误、空结果和有结果；超时只放弃该条返回，未证明后台线程立即结束。DSH 默认外层 300 秒还可能先结束整个请求，空结果不可等同无讨论。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

需要多平台近期公开资料的研究者可先观察同一话题的汇总。比逐平台手工查阅多一起安排查询、整理报告和保留来源状态。若关键来源缺失、日期不能解释或目录保留不可核对，回人工逐源查阅。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 index.js、skills/last30days/scripts/last30days.py、skills/last30days/scripts/lib/cache.py、skills/last30days/scripts/lib/pipeline.py、skills/last30days/scripts/lib/render.py、skills/last30days/scripts/lib/storage.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：比较同一话题原文及每源结果

**分析版本**

- **仓库**：[Jesseovo/last30days-skill-cn](https://github.com/Jesseovo/last30days-skill-cn)
- **版本号**：4.0.0（[固定提交 f560345](https://github.com/Jesseovo/last30days-skill-cn/tree/f560345767af3ff89733d2c2b15714eac6a8f436)）
- **版本日期**：2026-11-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较同一话题原文及每源结果 见 [Q04](#research-q04)。

比较同一话题原文及每源结果

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 12 | 1457 | — | — | 14967 |
| .js | source | 3 | 837 | 781 | 27 | — |
| .mjs | test | 1 | 150 | 147 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Jesseovo/last30days-skill-cn/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Jesseovo/last30days-skill-cn/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Jesseovo/last30days-skill-cn/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：需要对照多个中文平台的研究者整理近期话题能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么研究任务得到新增输出？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

模型工具接受主题、日期和来源配置，支持整理为多种格式。对照人工逐个平台记录，它可以把同一批任务陈列在一起，但并不证明抓取全量覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:130-166](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/index.js#L130-L166)

真实工具及输出选项。

<details>
<summary>查看原文（37行）</summary>

```text
function registerTools(ctx) {
  const tools = ctx.get ? ctx.get('tools') : ctx.tools
  if (!tools || typeof tools.register !== 'function') return []

  const disposers = []

  disposers.push(
    tools.register({
      name: 'last30days_research',
      description:
        '检索中国主流平台（微博、小红书、B站、知乎、抖音、微信公众号、百度、今日头条）最近 N 天关于某个主题的真实讨论，按相关度/时效/互动加权排序并跨平台聚类，返回附原始来源的报告。也可用 --global 追加 Hacker News / GitHub / Reddit 等海外来源。',
      parameters: {
        type: 'object',
        properties: {
          topic: { type: 'string', description: '要研究的主题，中文自然语言即可，例如「AI 编程助手」。' },
          days: { type: 'integer', description: '回溯天数，1–30，默认 30。' },
          mode: {
            type: 'string',
            enum: ['default', 'quick', 'deep'],
            description: 'quick 更快（按问题类型挑选平台），deep 每平台抓更多页，默认 default。',
          },
          sources: {
            type: 'string',
            description: '逗号分隔的平台子集，例如 "bilibili,zhihu,xhs"；留空表示默认 8 个平台。',
          },
          global: { type: 'boolean', description: '同时检索海外来源（Hacker News / GitHub / Reddit）。' },
          emit: {
            type: 'string',
            enum: ['json', 'compact', 'md', 'html-path'],
            description: '输出格式：json 结构化结果（默认）、compact 精简文本、md Markdown、html-path 离线 HTML 报告路径。',
          },
          timeoutMs: { type: 'number', description: '命令超时毫秒数，默认 300000。' },
        },
        required: ['topic'],
        additionalProperties: false,
      },
      output: outputSpec,
```

</details>

**依据 2 · 源码核查**：[index.js:181-198](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/index.js#L181-L198)

结构化结果与出错返回。

<details>
<summary>查看原文（18行）</summary>

```text
        const res = await runCli(argv, args.timeoutMs ?? DEFAULT_TIMEOUT, exec.signal)
        if (emit === 'json') {
          const data = extractJson(res.stdout)
          if (data) return { ...data, ok: res.ok, ...(res.ok ? {} : { stderr: tail(res.stderr) }) }
          return {
            ok: false,
            error: res.ok ? '未能解析 JSON 输出' : '研究命令执行失败',
            stderr: tail(res.stderr),
            stdout: tail(res.stdout, 4000),
          }
        }
        return {
          ok: res.ok,
          topic,
          emit,
          text: clip(res.stdout),
          stderr: res.ok ? '' : tail(res.stderr),
        }
```

</details>

#### 缺口

- 真实平台覆盖未知
  **影响**：逐平台核对原始条目
  **进一步探讨**：抽查同话题三条近期公开讨论

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 单源失败和外层超时如何影响报告？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

每源并发，单源按期限区分超时、错误、空结果和有结果；超时只放弃该条返回，未证明后台线程立即结束。DSH 默认外层 300 秒还可能先结束整个请求，空结果不可等同无讨论。

#### 证据与依据

**依据 1 · 源码核查**：[skills/last30days/scripts/lib/pipeline.py:268-298](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/skills/last30days/scripts/lib/pipeline.py#L268-L298)

并发汇总、期限与来源状态。

<details>
<summary>查看原文（31行）</summary>

```text
        thread = threading.Thread(target=worker, name=f"last30days-{sid}", daemon=True)
        thread.start()
        threads[sid] = thread

    results: Dict[str, Dict[str, Any]] = {}
    for sid, thread in threads.items():
        limit = timeouts.get(f"{sid}_future", timeouts.get("future", 60))
        if sid == "upstream":
            limit = max(limit, ctx.upstream_timeout + 15)
        remaining = limit - (time.monotonic() - started)
        thread.join(max(0.0, remaining))
        box = boxes[sid]
        if thread.is_alive():
            results[sid] = {
                "items": [],
                "error": f"{sources.label(sid)} 搜索超时（{limit}s），已跳过",
                "state": "timeout",
                "elapsed": float(limit),
            }
            if log:
                sys.stderr.write(f"[{sources.label(sid)}] 超时 ({limit}s)，已跳过\n")
            continue
        items = box.get("items") or []
        error = box.get("error")
        results[sid] = {
            "items": items,
            "error": error,
            "state": "error" if error and not items else ("ok" if items else "empty"),
            "elapsed": box.get("elapsed"),
            "via": dict(Counter(str(item.get("source") or "api") for item in items if isinstance(item, dict))),
        }
```

</details>

**依据 2 · 源码核查**：[index.js:26-28](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/index.js#L26-L28)

外层默认超时。

```text

const DEFAULT_TIMEOUT = 300000
let pythonCache = null
```

**依据 3 · 源码核查**：[index.js:78-104](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/index.js#L78-L104)

外层取消和失败边界。

<details>
<summary>查看原文（27行）</summary>

```text
async function runCli(args, timeoutMs, signal) {
  try {
    const { bin, prefix } = await resolvePython(signal)
    if (!fs.existsSync(SCRIPT)) {
      throw new Error(`技能脚本缺失：${SCRIPT}。请确认包完整（skills/last30days/scripts）。`)
    }
    const env = {
      ...process.env,
      PYTHONIOENCODING: 'utf-8',
      PYTHONUTF8: '1',
    }
    const { stdout, stderr } = await execFileAsync(bin, [...prefix, SCRIPT, ...args], {
      cwd: SKILL_DIR,
      encoding: 'utf8',
      timeout: timeoutMs,
      signal,
      maxBuffer: 64 * 1024 * 1024,
      env,
      windowsHide: true,
    })
    return { ok: true, stdout, stderr }
  } catch (error) {
    return {
      ok: false,
      stdout: String(error.stdout || ''),
      stderr: String(error.stderr || error.message || error),
    }
```

</details>

#### 缺口

- 真实接口可用性未知
  **影响**：手工逐源核对
  **进一步探讨**：先仅使用匿名公开来源

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 只读主目录时会写到哪里？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

默认缓存与结果目录都会先做实际写入探测，探测失败转系统临时目录；临时目录也不可写会继续失败。显式保存目录还有独立的直接写入路径。安装随包 Skill 与日常研究不同，现有目录默认保留。

#### 证据与依据

**依据 1 · 源码核查**：[skills/last30days/scripts/lib/storage.py:18-25](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/skills/last30days/scripts/lib/storage.py#L18-L25)

真实写入探测。

```text
def ensure_writable_directory(path: Path, create: bool = True, private: bool = False) -> None:
    """Probe writes too: mkdir(exist_ok=True) succeeds on existing read-only dirs."""
    if create:
        path.mkdir(mode=0o700 if private else 0o777, parents=True, exist_ok=True)
    if private:
        check_private_directory(path)
    with tempfile.TemporaryFile(dir=str(path)):
        pass
```

**依据 2 · 源码核查**：[skills/last30days/scripts/lib/cache.py:22-35](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/skills/last30days/scripts/lib/cache.py#L22-L35)

缓存备用目录。

<details>
<summary>查看原文（14行）</summary>

```text
def ensure_cache_dir():
    """Ensure cache directory exists. Supports env override and sandbox fallback."""
    global CACHE_DIR, MODEL_CACHE_FILE
    env_dir = os.environ.get("LAST30DAYS_CACHE_DIR")
    if env_dir:
        CACHE_DIR = Path(env_dir)
        MODEL_CACHE_FILE = CACHE_DIR / "model_selection.json"

    try:
        ensure_writable_directory(CACHE_DIR)
    except OSError:
        CACHE_DIR = Path(tempfile.gettempdir()) / "last30days-cn" / "cache"
        MODEL_CACHE_FILE = CACHE_DIR / "model_selection.json"
        ensure_writable_directory(CACHE_DIR)
```

</details>

**依据 3 · 源码核查**：[skills/last30days/scripts/lib/render.py:88-99](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/skills/last30days/scripts/lib/render.py#L88-L99)

报告备用目录。

<details>
<summary>查看原文（12行）</summary>

```text
def ensure_output_dir():
    """Ensure output directory exists. Supports env override and sandbox fallback."""
    global OUTPUT_DIR
    env_dir = os.environ.get("LAST30DAYS_OUTPUT_DIR")
    if env_dir:
        OUTPUT_DIR = Path(env_dir)

    try:
        ensure_writable_directory(OUTPUT_DIR)
    except OSError:
        OUTPUT_DIR = Path(tempfile.gettempdir()) / "last30days" / "out"
        ensure_writable_directory(OUTPUT_DIR)
```

</details>

**依据 4 · 源码核查**：[skills/last30days/scripts/last30days.py:165-175](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/skills/last30days/scripts/last30days.py#L165-L175)

显式保存。

<details>
<summary>查看原文（11行）</summary>

```text
        return
    import re as re_mod

    save_dir = Path(args.save_dir).expanduser()
    save_dir.mkdir(parents=True, exist_ok=True)
    slug = re_mod.sub(r"[^a-z0-9一-鿿]+", "-", report.topic.lower()).strip("-")[:60] or "report"
    save_path = save_dir / f"{slug}-raw.md"
    if save_path.exists():
        save_path = save_dir / f"{slug}-raw-{datetime.now().strftime('%Y-%m-%d-%H%M%S')}.md"
    content = render.render_compact(report) + "\n" + render.render_source_status(report)
    save_path.write_text(content, encoding="utf-8")
```

</details>

**依据 5 · 源码核查**：[index.js:271-282](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/index.js#L271-L282)

已有安装默认不覆盖。

<details>
<summary>查看原文（12行）</summary>

```text
      async execute(args = {}) {
        const base = path.resolve(process.env.DSH_SKILLS_DIR || path.join(os.homedir(), '.dsh', 'skills'))
        const dest = path.join(base, SKILL_NAME)
        let staging
        let backup
        try {
          if (args.force !== undefined && typeof args.force !== 'boolean') throw new Error('force 必须是布尔值')
          if (!fs.existsSync(path.join(SKILL_DIR, 'SKILL.md'))) throw new Error(`随包技能目录缺失：${SKILL_DIR}`)
          const existing = fs.lstatSync(dest, { throwIfNoEntry: false })
          if (existing && (!existing.isDirectory() || existing.isSymbolicLink())) throw new Error('安装目标必须是普通目录，不能是文件或符号链接')
          if (existing && !args.force) {
            return { ok: true, installed: false, path: dest, note: '已安装；需要覆盖请传 force=true' }
```

</details>

#### 缺口

- 实际隔离、临时数据留存未知
  **影响**：无需安装 Skill 也可用手工搜索
  **进一步探讨**：从现场合规的临时目录核对读写与保留

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何确认缺源时仍有研究价值？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先比较匿名公开话题的网页原始条目、日期和每个来源状态，再记录报告引用错误和人工补查成本。已有输出显示来源状态，可进一步测试把缺口紧邻结论是否减少误读。

#### 证据与依据

**依据 1 · 源码核查**：[skills/last30days/scripts/last30days.py:174-185](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/skills/last30days/scripts/last30days.py#L174-L185)

紧凑输出含来源状态。

<details>
<summary>查看原文（12行）</summary>

```text
    content = render.render_compact(report) + "\n" + render.render_source_status(report)
    save_path.write_text(content, encoding="utf-8")
    print(f"已保存: {save_path}", file=sys.stderr)


def _emit(args, report: schema.Report) -> None:
    if args.emit == "compact":
        print(render.render_compact(report))
        print(render.render_source_status(report))
    elif args.emit == "json":
        print(json.dumps(report.to_dict(), indent=2, ensure_ascii=False))
    elif args.emit == "md":
```

</details>

**依据 2 · 源码核查**：[skills/last30days/scripts/lib/pipeline.py:280-298](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/skills/last30days/scripts/lib/pipeline.py#L280-L298)

区分失败与空。

<details>
<summary>查看原文（19行）</summary>

```text
        if thread.is_alive():
            results[sid] = {
                "items": [],
                "error": f"{sources.label(sid)} 搜索超时（{limit}s），已跳过",
                "state": "timeout",
                "elapsed": float(limit),
            }
            if log:
                sys.stderr.write(f"[{sources.label(sid)}] 超时 ({limit}s)，已跳过\n")
            continue
        items = box.get("items") or []
        error = box.get("error")
        results[sid] = {
            "items": items,
            "error": error,
            "state": "error" if error and not items else ("ok" if items else "empty"),
            "elapsed": box.get("elapsed"),
            "via": dict(Counter(str(item.get("source") or "api") for item in items if isinstance(item, dict))),
        }
```

</details>

#### 缺口

- 未实测可用平台及补查成本
  **影响**：回逐源采集
  **进一步探讨**：比较同一话题原文及每源结果

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
