# wb-exec

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f02c7f2](https://github.com/Luminousyyh/skill-wb-exec/tree/f02c7f259bab490722dc2f2adc41481500cfd61d)

<!-- BEGIN META -->
[![GitHub ★ 103](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=103&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Luminousyyh/skill-wb-exec)
<!-- END META -->

> **功能**：将有明确范围的编码任务交给 WorkBuddy 等本机 CLI 执行，并返回结构化结论和可审阅的 Git 补丁。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 表明，路径声明、作业可观察性、执行体自报和真实 Git 证据被汇入同一交接流程，便于主控逐项决定能否验收。

> **主要限制**：[Q02](#research-q02) 与 [Q03](#research-q03) 显示，文件范围在任务输入和终态补丁中核对，不能约束 CLI 的全部本机访问。完成标记、自报结果和可审阅性会分开出现。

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
  - [Q01 · Skill 如何挂载，哪些交接任务比直接启动 CLI 更适合？](#detail-section-11)
  - [Q02 · 调度、结果与文件范围如何落到实现？](#detail-section-12)
  - [Q03 · 重叠任务、超时和执行器权力受到什么约束？](#detail-section-13)
  - [Q04 · 哪些依赖和成本决定能否采用？](#detail-section-14)
  - [Q05 · 哪种可以验证的改动能改善违例或调用不成立时的救援？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要把一项有明确文件范围和验收条件的局部开发交给另一 CLI 的工程师，可以用同一任务包追踪日志、Git 补丁和人审条件。

手工打开另一个 CLI 可完成同样的业务修改，需要另把任务说明、进程状态、范围和真实 Git 补丁串起来。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Skill 装载 | 向 DSH 发布 wb-exec 的正文和资源位置 | 宿主 skills 服务需支持相同 provider 契约 |
| 环境自检 | 检查 Python、Git 和本机 CLI | 不证明账号、配额及模型可用 |
| 任务派发 | 按 JSON 任务包选择前台或后台委派 | 需要许可的执行器和工作目录 |
| 工作区隔离及补丁 | 按 HEAD 建工作树并报告 Git 范围 | 工作树不是系统级沙箱，非 Git 无该验证 |
| 作业监督 | 观察状态、收集结果和请求取消 | 取消直接进程，不等于独立验证所有副作用 |
| 证据回收 | 输出执行体结论、补丁和人工决策原因 | 验收仍由主控按真实结果执行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH skills 服务 | DSH 装载必需 | 注册 Skill | 无 DSH 内发现入口 |
| Python 3.10+ | 执行必需 | 读任务包与监督进程 | 无任务运行 |
| 已安装的适配 CLI 及账号 | 执行必需 | 执行局部修改 | doctor 可以发现缺入口，登录权限仍在运行时检查 |
| Git、允许 worktree 及可用 HEAD | 补丁和隔离必需 | 保存独立修改证据 | 非 Git 或关闭隔离时没有独立 Git 补丁 |
| 人工可读的验收条件 | 验收必需 | 检查实际业务正确性 | 保留补丁待审 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定范围 | 主控写任务包及可执行验收 | 范围可枚举、引用能从固定基线读取 |
| 核对环境 | 主控检查执行器与允许的工作区 | 入口、权限及 worktree 条件满足 |
| 执行并收集 | 监督脚本记录作业、日志和补丁 | 未成功完成应保留实际回执与失败原因 |
| 审阅和退出 | 审阅者独立检查补丁及验收命令 | 检出违例或缺补丁时不进入集成 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本机 CLI 及账号，实际费用未知 | 安装、检查 profile 及本机权限 | 现有账号不一定能用默认模型 |
| 持续使用 | CLI 模型费用、工作树与日志容量 | 写任务包、看补丁和人工验收 | 没有单个合格任务费用 |
| 失败恢复 | 残余工作区和进程占用 | 查回执、锁和进程是否仍活跃 | 停止直接进程不证明所有子任务已退出 |
| 退出 | 尚需留存的补丁与日志占空间 | 按独立授权保留或移除工作区 | 脚本没有自动集成步骤 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可复核的变更 | Git 捕获二进制 diff 与文件状态 | 非 Git 的真实变更及外部副作用 |
| 并发协调 | 同状态根范围占用与锁损坏拒绝 | 崩溃、跨路径和真实并发结果 |
| 主控交接 | 执行自报、补丁、人审原因分字段输出 | 实际审阅效率和误放行率 |
| 多后端可选 | 对 CLI 构造不同参数和输入方式 | 各实际后端、版本账号及模型兼容性 |

> **思考**：[Q02](#research-q02) 与 [Q03](#research-q03) 显示，文件范围在任务输入和终态补丁中核对，不能约束 CLI 的全部本机访问。完成标记、自报结果和可审阅性会分开出现。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 表明，路径声明、作业可观察性、执行体自报和真实 Git 证据被汇入同一交接流程，便于主控逐项决定能否验收。

[Q02](#research-q02) 的同一记录保留了模型自报和真实文件差异。[Q03](#research-q03) 的失败关闭锁和可读状态利于追查。遇到后台中断时仍需区分作业回执、声明锁与实际进程生命周期。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 与 [Q03](#research-q03) 显示，文件范围在任务输入和终态补丁中核对，不能约束 CLI 的全部本机访问。完成标记、自报结果和可审阅性会分开出现。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议已安装执行器的团队先选允许 worktree 的测试仓和一条可复核任务。作业结束后确认隔离实际发生，检查补丁和范围，再在明确环境中独立验收。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 Skill provider、CLI 委派、Git 证据与范围检查。真实宿主、后端账户和端到端验收未运行。审阅资格改动是待验证假设。

- 已检查：作者 README、包清单、源码路径 package.json、dsh/cordis.patch.yml、dsh/index.js、skills/wb-exec/SKILL.md、skills/wb-exec/scripts/wb_exec.py、README.md、.github/workflows/tests.yml 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态抽查 DSH provider、Python 脚本、上游测试配置和协议。没有运行插件、第三方 CLI、模型、Git 写入或宿主验收，未全面验证账号、进程边界及各后端行为。
- 下一步：在另一个允许 worktree 的低风险测试仓选择已安装执行器，核对启动、隔离、补丁、取消、范围和独立验收条件，保留实际结果再评估是否应用到生产代码。

**分析版本**

- **仓库**：[Luminousyyh/skill-wb-exec](https://github.com/Luminousyyh/skill-wb-exec)
- **版本号**：1.4.0（[固定提交 f02c7f2](https://github.com/Luminousyyh/skill-wb-exec/tree/f02c7f259bab490722dc2f2adc41481500cfd61d)）
- **版本日期**：2026-11-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出为补丁缺失、违例及结论结构不足提供明确的待审资格。先检查现有调用方是否已按等价规则处理。

在另一个允许 worktree 的低风险测试仓选择已安装执行器，核对启动、隔离、补丁、取消、范围和独立验收条件，保留实际结果再评估是否应用到生产代码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 10 | 2063 | — | — | 18871 |
| .js | source | 1 | 121 | 69 | 44 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Luminousyyh/skill-wb-exec/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Luminousyyh/skill-wb-exec/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Luminousyyh/skill-wb-exec/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 wb-exec 是否能为有限开发任务生成可监督、可独立审阅的工作交接。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Skill 如何挂载，哪些交接任务比直接启动 CLI 更适合？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

它适合能列举修改文件和验收命令的局部实现，例如给维护者已定位的一段业务规则添加回归测试。操作者准备目标、范围与可执行验收，外部 CLI 执行，回收时审阅者对照 Git 补丁并独立运行验收。直接开一个终端 CLI 同样能改代码，但任务范围、日志、进程状态、真实改动和主控验收通常要由使用者整理；wb-exec 将其串成同一份可定位的执行记录。

根包通过 DSH bundle 加载普通 ESM，注入 skills，并以 list/get 发布名为 wb-exec 的可调用 Skill，资源路径指向包内脚本。实际部署由客户端模型遵循 Skill 文本发起 Python 命令，宿主并未因此新增一个原生运行工具。对需求未稳、跨模块重构或依赖本地未提交编辑的任务，切分和回贴成本较高，直接在真实上下文中处理可能更适合。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-19](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/package.json#L5-L19)

根入口、补丁和 Skill 都在包有效范围。

<details>
<summary>查看原文（15行）</summary>

```text
  "description": "Delegate bounded coding tasks to a headless WorkBuddy CLI agent and collect a structured result plus the real diff, packaged as a DeepSeek Harness skill bundle.",
  "main": "dsh/index.js",
  "files": [
    "dsh/index.js",
    "dsh/cordis.patch.yml",
    "skills",
    "docs",
    "screenshots.json",
    "README.md",
    "LICENSE"
  ],
  "dsh": {
    "bundle": {
      "patch": "./dsh/cordis.patch.yml"
    }
```

</details>

**依据 2 · 源码核查**：[dsh/cordis.patch.yml:12-14](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/dsh/cordis.patch.yml#L12-L14)

固定挂载目标是实体根插件。

```text
- insert:
    - id: wb-exec-skill
      name: wb-exec-dsh
```

**依据 3 · 源码核查**：[dsh/index.js:78-105](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/dsh/index.js#L78-L105)

发布目录位置及 Skill 正文。

<details>
<summary>查看原文（28行）</summary>

```text
const provider = {
  name: PROVIDER_NAME,
  async list(options = {}) {
    const skill = await loadSkill(options.signal)
    if (skill === undefined) return []
    return [{
      name: skill.name,
      description: skill.description,
      invocation: INVOCATION,
      provider: PROVIDER_NAME,
      source: 'bundled',
      resourceBase: RESOURCE_BASE,
      rank: BUNDLED_SKILL_RANK,
      locator: SKILL_BODY_URL,
    }]
  },
  async get(_candidate, options = {}) {
    const skill = await loadSkill(options.signal)
    if (skill === undefined) return undefined
    return {
      name: skill.name,
      description: skill.description,
      invocation: INVOCATION,
      provider: PROVIDER_NAME,
      source: 'bundled',
      resourceBase: RESOURCE_BASE,
      content: skill.content,
    }
```

</details>

**依据 4 · 源码核查**：[dsh/index.js:109-121](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/dsh/index.js#L109-L121)

向实际 DSH skills 服务登记 provider。

<details>
<summary>查看原文（13行）</summary>

```text
/** Cordis plugin name; must match the `id` in dsh/cordis.patch.yml. */
export const name = 'wb-exec-skill'
/** The registry this plugin contributes to. */
export const inject = ['skills']

/**
 * Register the packaged wb-exec skill on `ctx.skills`.
 *
 * @param {import('@deepseek-ai/cordis').Context} ctx - the plugin context.
 */
export function apply(ctx) {
  ctx.skills.registerProvider(() => provider)
}
```

</details>

**依据 5 · 作者声明**：[skills/wb-exec/SKILL.md:35-43](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/SKILL.md#L35-L43)

任务包要求明确文件及验收命令。

```text
## 1. Write the task package (this is your most important job)

The task package is JSON; field definitions are in `references/protocol.md` and an example is in `assets/task.example.json`. Three hard rules:

1. `goal` says in one sentence what changed once the work is done. No implementation steps.
2. `owned_paths` must be enumerable. For a directory write `src/auth/`; for a file write the full path. **An empty list means the executor may only create new files.**
3. `acceptance` is executable commands (`pytest -q tests/test_auth.py`), never "make sure it works".

Write the package to a file first (for example `.wb-exec/tasks/001.json`), then dispatch. Never stuff the package into command-line arguments.
```

**依据 6 · 作者声明**：[skills/wb-exec/SKILL.md:108-119](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/SKILL.md#L108-L119)

作者定义独立审阅与 HEAD 基线。

<details>
<summary>查看原文（12行）</summary>

```text
Review discipline:

1. **Read the patch yourself before judging.** `artifacts.patch` is the real diff; `summary` is only the executor's own account. When they disagree, the diff wins.
2. A non-empty `violations` means the executor wrote files outside its assignment. Do not quietly accept it and do not revert it yourself — report it to the user first.
3. A `pass` inside `tests` is not independent verification. After integrating, run the acceptance commands yourself in the main working tree.
4. Integration is yours: `git apply --check` → `git apply` → run acceptance → report. Do not run `git commit` or `git push`; that requires an explicit request from the user.

## 5. Boundaries (violating them causes incidents)

- **Never recurse**: the executor is already forbidden to dispatch, and you must not dispatch a second task over the same files while a worker is running.
- **Git isolation starts from `HEAD`**: it does not copy the user's uncommitted edits. If the task needs files that are not committed yet, commit or stage them first, because the worktree will not contain them and the run will fail on a missing input.
- **A failed isolation attempt stops the job**: the script aborts instead of falling back to editing the source tree in place. Never work around that by re-running with `--worktree off` unless in-place execution is what the user actually authorised.
```

</details>

#### 缺口

- 没有本版 DSH provider 装载、Skill 调用和真实 CLI 交接的端到端证据。
  **影响**：无法比较工作是否提速。
  **进一步探讨**：在允许隔离工作区的独立仓库对比手工委派与 Skill 交接的实际记录。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 调度、结果与文件范围如何落到实现？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

任务 JSON 先校验字段，声明范围在派发前按工作目录解析，越界路径或仓库根范围被拒绝。选择执行器并探测入口后才获取任务占用。Git 且选择自动隔离时为 HEAD 建独立 worktree，创建失败停止并回报，不改为原地执行。任务引用在隔离仓内重新定位，缺少输入会报错；明确引用的外部文件可以仍从原路径提供。非 Git 或显式关闭隔离时工作目录就是原目录。

外部进程输出和 Git 证据在监督结束后分别收集。真实补丁来自 worktree 的 Git 暂存差异，文件名保留分隔符以支持空格和换行，空范围只允许新增的规则按 Git 状态检查。结果解析提取有结构的执行器自报，未对每个最终字典再次做完整 schema 校验。违例或采集错误写入字段，状态仍可能为 done；collect 的顶层 ok 只组合完成状态与自报结果，不能当成已验收。无 worktree 分支不做独立 diff，空违例列表因此不支持干净判断。

#### 证据与依据

**依据 1 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:352-368](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L352-L368)

任务对象和字段读取。

<details>
<summary>查看原文（17行）</summary>

```text
def load_task(path: Path) -> dict:
    # Windows PowerShell's UTF8 encoding may prepend a BOM.
    task = json.loads(path.read_text(encoding="utf-8-sig"))
    if not isinstance(task, dict):
        raise ValueError("任务包必须是 JSON 对象")
    if not isinstance(task.get("goal"), str) or not task["goal"].strip():
        raise ValueError("任务包缺少非空 goal 字段")
    for key in ("owned_paths", "inputs", "acceptance"):
        task.setdefault(key, [])
        if not isinstance(task[key], list) or not all(
                isinstance(item, str) and item.strip() for item in task[key]):
            raise ValueError(f"{key} 必须是非空字符串组成的数组")
    for key in ("context", "notes"):
        task.setdefault(key, "")
        if not isinstance(task[key], str):
            raise ValueError(f"{key} 必须是字符串")
    return task
```

</details>

**依据 2 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:999-1025](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L999-L1025)

范围规范化与先探测 CLI 的顺序。

<details>
<summary>查看原文（27行）</summary>

```text
def _assemble(args) -> tuple[list[str], dict, Path]:
    task = load_task(Path(args.task))
    cwd = Path(args.cwd or os.getcwd()).resolve()
    if not cwd.is_dir():
        raise ValueError(f"工作目录不存在或不是目录: {cwd}")
    normalized = []
    for owned in task["owned_paths"]:
        candidate = Path(owned.replace("\\", "/"))
        candidate = (candidate if candidate.is_absolute() else cwd / candidate).resolve()
        try:
            relative = candidate.relative_to(cwd).as_posix()
        except ValueError as exc:
            raise ValueError(f"owned_paths 超出工作目录: {owned}") from exc
        if relative == ".":
            raise ValueError("owned_paths 必须列出具体文件或子目录，不能使用整个仓库根目录")
        normalized.append(relative)
    task["owned_paths"] = normalized
    backend = (getattr(args, "executor", None) or _backend_env()).strip().lower()
    if backend not in EXECUTOR_BACKENDS:
        raise CliNotFound(f"未知执行体后端：{backend}")
    # Probe before claiming any paths, so a missing CLI leaves no live lock.
    cli = find_cli(backend)
    schema = json.dumps(RESULT_SCHEMA, ensure_ascii=False, separators=(",", ":"))
    job_id = uuid.uuid4().hex[:12]
    jd = job_dir(job_id)
    worktree = None
    run_cwd = cwd
```

</details>

**依据 3 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:1027-1041](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L1027-L1041)

输入映射可以保留外部实际路径。

<details>
<summary>查看原文（15行）</summary>

```text
    def references(base):
        refs = []
        for value in task["inputs"]:
            source = Path(value)
            source = (source if source.is_absolute() else cwd / source).resolve()
            if not source.exists():
                raise ValueError(f"输入文件或目录不存在: {source}")
            try:
                target = base / source.relative_to(cwd)
            except ValueError:
                target = source
            if not target.exists():
                raise ValueError(f"隔离工作区缺少输入: {target}；worktree 从 HEAD 创建，请准备可用的基线")
            refs.append(str(target))
        return refs
```

</details>

**依据 4 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:1051-1060](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L1051-L1060)

占用后创建自动 worktree 并生成实际执行参数。

<details>
<summary>查看原文（10行）</summary>

```text
    _acquire_claim(task["owned_paths"], job_id)
    try:
        jd.mkdir(parents=True, exist_ok=True)
        if args.worktree == "auto" and is_git_repo(cwd):
            worktree = make_worktree(cwd, jd, job_id)
            if worktree is None:
                raise RuntimeError("无法创建隔离 worktree，本次任务未启动")
            run_cwd = worktree
        prompt = build_prompt(task, run_cwd)
        argv = build_executor_argv(backend, cli, prompt, run_cwd, schema, references(run_cwd))
```

</details>

**依据 5 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:470-509](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L470-L509)

HEAD 工作树、二进制 Git 补丁及范围差异。

<details>
<summary>查看原文（40行）</summary>

```text
def make_worktree(repo: Path, jd: Path, job_id: str) -> Path:
    wt = jd / "wt"
    branch = f"wb-exec/{job_id}"
    proc = git(["worktree", "add", "-b", branch, str(wt), "HEAD"], repo)
    if proc.returncode != 0:
        raise RuntimeError("无法创建隔离 worktree：" + (proc.stderr or proc.stdout).strip())
    return wt


def capture_diff(wt: Path, jd: Path) -> dict:
    staged = git(["add", "-A"], wt)
    if staged.returncode:
        raise RuntimeError("git add 失败：" + staged.stderr.strip())
    diff = subprocess.run(
        ["git", "diff", "--cached", "--binary", "--no-ext-diff", "--no-textconv"],
        cwd=str(wt), capture_output=True, check=True,
    )
    patch = jd / "change.patch"
    patch.write_bytes(diff.stdout)
    # NUL-delimited paths preserve Chinese names, spaces and literal newlines.
    names = git(["diff", "--cached", "--name-status", "--no-renames", "-z"], wt)
    if names.returncode:
        raise RuntimeError("git diff 失败：" + names.stderr.strip())
    fields = names.stdout.rstrip("\0").split("\0") if names.stdout else []
    changes = {fields[i + 1]: fields[i] for i in range(0, len(fields), 2)}
    return {"patch": str(patch), "patch_bytes": len(diff.stdout),
            "changed": list(changes), "changes": changes}


def violations(changed: list[str], owned: list[str], changes: dict | None = None) -> list[str]:
    if not owned:
        # An empty whitelist permits additions, never edits/deletions of existing files.
        return [name for name in changed if (changes or {}).get(name) != "A"]
    def normalize(value):
        value = value.strip().replace("\\", "/").rstrip("/")
        return value.casefold() if os.name == "nt" else value
    patterns = [normalize(entry) for entry in owned if entry.strip()]
    return [name for name in changed if not any(
        normalize(name) == pattern or normalize(name).startswith(pattern + "/")
        for pattern in patterns)]
```

</details>

**依据 6 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:943-976](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L943-L976)

兼容模型结构体和文本中的 JSON，但不完整复验字段。

<details>
<summary>查看原文（34行）</summary>

```text
    payload = None
    for obj in reversed(objs):
        if obj.get("type") == "result" and obj.get("is_error"):
            errors = obj.get("errors")
            if not isinstance(errors, list) or not errors:
                errors = [str(obj.get("result") or obj.get("message") or "执行体返回错误")]
            return {"ok": False, "blockers": [str(e) for e in errors],
                    "raw_tail": text[-2000:]}
        for key in ("structured_output", "structuredOutput"):
            if isinstance(obj.get(key), dict):
                payload = obj[key]
                break
        if payload:
            break
        if obj.get("type") == "result":
            for key in ("result", "message", "content"):
                val = obj.get(key)
                if isinstance(val, dict):
                    payload = val
                    break
                if isinstance(val, str) and val.strip():
                    payload = _maybe_json(val)
                    break
        if payload:
            break
        msg = obj.get("message")
        if isinstance(msg, dict) and isinstance(msg.get("content"), list):
            texts = [c.get("text", "") for c in msg["content"] if isinstance(c, dict)]
            joined = "".join(texts).strip()
            if joined:
                payload = _maybe_json(joined)

    if isinstance(payload, dict):
        return {"ok": True, **payload}
```

</details>

**依据 7 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:881-906](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L881-L906)

证据采集、违例及失败与状态可并存。

<details>
<summary>查看原文（26行）</summary>

```text
    wt = meta.get("worktree")
    if wt and Path(wt).exists():
        try:
            diff = capture_diff(Path(wt), jd)
            result["artifacts"]["patch"] = diff["patch"]
            result["artifacts"]["patch_bytes"] = diff["patch_bytes"]
            result["changed_files_git"] = diff["changed"]
            bad = violations(diff["changed"], meta.get("owned_paths", []), diff.get("changes"))
            if bad:
                status = "done" if status == "done" else status
        except Exception as exc:  # noqa: BLE001
            bad = []
            result.setdefault("blockers", []).append(f"diff 采集失败: {exc}")
    else:
        # No worktree means no diff was captured, so nothing can be out of scope.
        bad = []

    # Always present, even when empty: consumers read result["violations"]
    # without checking for the key, and protocol.md documents the field as a
    # list. Omitting it on a clean run made the documented shape a lie.
    result["violations"] = bad

    # "A person must decide something" is not the same as "the run failed", and
    # it cannot be inferred from the free-text summary. Record it structurally so
    # the host can route on it without parsing prose.
    result["needs_human"] = _needs_human(status, result, bad)
```

</details>

**依据 8 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:1163-1177](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L1163-L1177)

收集顶层判定及 isolated/worktree 输出。

<details>
<summary>查看原文（15行）</summary>

```text
    result = read_json(jd / "result.json") or {"ok": False}
    meta = read_json(jd / "job.json") or {}
    out = {"protocol": PROTOCOL_VERSION,
           "ok": st["status"] == "done" and bool(result.get("ok")),
           "job_id": job_id, "status": st["status"],
           "exit_code": st.get("exit_code"), "elapsed_s": st.get("elapsed_s"),
           # Whether isolation actually happened decides whether a diff exists at
           # all. Surfacing it here means a caller can tell "clean run" from
           # "ran in place, so no diff was captured" without opening job.json.
           "isolated": bool(meta.get("isolated")),
           "executor": meta.get("executor"),
           "worktree": meta.get("worktree"),
           "result": result, "job_dir": str(jd)}
    print(json.dumps(out, ensure_ascii=False, indent=2))
    return 0 if out["ok"] else 1
```

</details>

#### 缺口

- 未执行多个真实 CLI 的同任务验证。
  **影响**：不同输出格式、工作目录行为和补丁捕获不能视作一致通过。
  **进一步探讨**：对已安装的单个后端先用可丢弃仓库核对结果、补丁和独立验收。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 重叠任务、超时和执行器权力受到什么约束？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

同一个状态目录内，dispatch 和 run 都尝试领取声明路径；相等或目录前缀重叠会拒绝，空范围视为可能冲突。记录没有仓库字段，会按声明的相对路径比较，因此不同仓库的同名范围也可能阻塞；独立状态根则不共享锁。锁坏时拒绝派发。退出文件会使记录失效，心跳文件存在时认作活跃，缺心跳才使用记录 PID。记录初始派发者的 PID，不能把它当作独立 CLI 已退出的直接回执，后台进程还没写初始心跳时存在接力时序边界。

取消设置标记，监控每 0.5 秒检查，超时或日志上限会停止它直接启动的进程；代码没有在该路径证明整个派生进程树都终止。RECURSION_BLOCKED 约束遵守该环境标记的脚本调用。路径范围在任务输入和最后可见 Git 差异中校验，执行器仍使用本机用户进程权限，默认 WorkBuddy 模式会跳过交互审批并启用写和 shell 工具。worktree 是仓库文件视图的隔离，无法单独约束外部写入、账户调用或与系统配置的交互。

#### 证据与依据

**依据 1 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:519-537](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L519-L537)

路径重叠与空范围的锁语义。

<details>
<summary>查看原文（19行）</summary>

```text
def _overlaps(a: list[str], b: list[str]) -> bool:
    """两条 owned_paths 是否可能写到同一个文件。

    Absent whitelists are treated as "could touch anything", because an empty
    list means "new files only" — and a new file could land anywhere.
    """
    def norm(p: str) -> str:
        return p.replace("\\", "/").strip().rstrip("/")

    left = [norm(x) for x in a if x and x.strip()]
    right = [norm(x) for x in b if x and x.strip()]
    if not left or not right:
        return True

    for x in left:
        for y in right:
            if x == y or x.startswith(y + "/") or y.startswith(x + "/"):
                return True
    return False
```

</details>

**依据 2 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:596-619](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L596-L619)

实际活跃性先查退出和心跳存在，再看 PID。

<details>
<summary>查看原文（24行）</summary>

```text
def _claim_is_live(claim: dict) -> bool:
    """Whether a claim still belongs to a running job.

    A claim is dead when the job finished (exit.json) or when its process is
    provably gone. It is NOT dead merely because the heartbeat file is missing:
    a supervisor that crashed between taking the claim and writing its first
    heartbeat leaves no heartbeat, while the CLI it spawned may still be
    editing the very paths the claim protects. That window was the one real
    safety hole in the lock, so liveness is now decided by the pid whenever it
    can be probed, with the old heuristic only as a fallback.
    """
    job_id = claim.get("job_id", "")
    other_dir = STATE_ROOT / "jobs" / job_id
    if (other_dir / "exit.json").is_file():
        return False
    has_heartbeat = (other_dir / "heartbeat.json").is_file()
    if has_heartbeat:
        return True
    alive = _pid_alive(claim.get("pid"))
    if alive is None:
        # Cannot tell: keep the old behaviour (no heartbeat means prunable) so a
        # platform without a working probe does not wedge the lock forever.
        return False
    return alive
```

</details>

**依据 3 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:642-678](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L642-L678)

锁损坏拒绝，记录声明路径及派发者 PID。

<details>
<summary>查看原文（37行）</summary>

```text
    try:
        claims = []
        if path.is_file():
            try:
                claims = json.loads(path.read_text(encoding="utf-8"))
            except Exception as exc:  # noqa: BLE001
                # A lock that exists but cannot be read is a damaged lock, not
                # an empty one. Coercing it to [] admitted every job and then
                # rewrote the file with only the new claim, silently discarding
                # the live holds: the failure mode of the safety file was
                # "safety off, nothing said". Refusing is the safe direction.
                raise LockBusy([{
                    "job_id": "<corrupt-lock>",
                    "owned_paths": [f"{path}"],
                    "detail": f"dispatch.lock 无法解析，拒绝派发以免覆盖既有占用：{exc}",
                }]) from exc
        if not isinstance(claims, list):
            raise LockBusy([{
                "job_id": "<corrupt-lock>",
                "owned_paths": [f"{path}"],
                "detail": "dispatch.lock 顶层不是数组，拒绝派发以免覆盖既有占用",
            }])

        live, blocked = [], []
        for claim in claims:
            if not _claim_is_live(claim):
                continue
            live.append(claim)
            if _overlaps(owned_paths, claim.get("owned_paths") or []):
                blocked.append(claim)

        if blocked:
            raise LockBusy(blocked)

        live.append({"job_id": job_id, "owned_paths": [p for p in owned_paths if p],
                     "pid": os.getpid(), "since": time.time()})
        path.write_text(json.dumps(live, ensure_ascii=False, indent=2), encoding="utf-8")
```

</details>

**依据 4 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:1085-1098](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L1085-L1098)

禁止带子执行标记的再派发。

<details>
<summary>查看原文（14行）</summary>

```text
def cmd_dispatch(args) -> int:
    if os.environ.get("WB_SUBAGENT"):
        print(json.dumps({"ok": False, "error": "RECURSION_BLOCKED",
                          "message": "当前进程已是被派发的执行体，禁止再次派发。"},
                         ensure_ascii=False))
        return 3
    try:
        argv, meta, jd = _assemble(args)
    except LockBusy as exc:
        print(json.dumps({"ok": False, "error": "PATHS_LOCKED",
                          "message": "owned_paths 与正在运行的作业重叠，本次未派发。",
                          "holders": exc.holders},
                         ensure_ascii=False, indent=2))
        return 4
```

</details>

**依据 5 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:1109-1129](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L1109-L1129)

后台启动监控器即向调用方返回。

<details>
<summary>查看原文（21行）</summary>

```text
    monitor_argv = [sys.executable, str(Path(__file__).resolve()), "_monitor", "--job", meta["job_id"]]
    flags = 0
    if os.name == "nt":
        flags = getattr(subprocess, "CREATE_NEW_PROCESS_GROUP", 0) | getattr(subprocess, "DETACHED_PROCESS", 0)
    try:
        subprocess.Popen(
            monitor_argv, cwd=str(Path(__file__).resolve().parent),
            stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
            stdin=subprocess.DEVNULL, close_fds=True,
            creationflags=flags,
            start_new_session=(os.name != "nt"),
        )
    except OSError as exc:
        _record_failure(meta["job_id"], exc)
        _release_claim(meta["job_id"])
        print(json.dumps({"ok": False, "error": "DISPATCH_FAILED", "job_id": meta["job_id"],
                          "message": str(exc), "job_dir": str(jd)}, ensure_ascii=False))
        return 1

    print(json.dumps({"ok": True, "job_id": meta["job_id"], "status": "running",
                      "job_dir": str(jd), "worktree": meta["worktree"]},
```

</details>

**依据 6 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:257-270](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L257-L270)

默认后端采用非交互的本机工具权限。

<details>
<summary>查看原文（14行）</summary>

```text
    if backend == "workbuddy":
        # Multi-line prompts travel on stdin: codebuddy 2.174.0 truncates argv
        # prompts to their first line. Non-interactive tool writes need an
        # explicit permission mode as well as -y.
        argv = cli + [
            "-p", "--output-format", "stream-json", "--json-schema", schema,
            "-y", "--permission-mode", "bypassPermissions",
            "--allowedTools", "Read,Write,Edit,Glob,Grep,Bash",
            "--add-dir", str(run_cwd), "--session-id", session,
        ]
        for ref in _add_dir_paths(refs):
            argv.extend(["--add-dir", ref])
        argv.extend(["--model", EXECUTOR_MODEL, "--effort", EXECUTOR_EFFORT])
        return argv
```

</details>

**依据 7 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:789-806](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L789-L806)

继承进程环境并写初始心跳。

<details>
<summary>查看原文（18行）</summary>

```text
    meta = read_json(jd / "job.json") or {}
    argv = meta["argv"]
    env = {**os.environ, **meta.get("env", {})}
    env["WB_SUBAGENT"] = "1"
    env["CROSS_CLI_COLLAB_WORKER"] = "1"
    timeout = meta.get("timeout", DEFAULT_TIMEOUT)
    started = time.time()

    stop = threading.Event()

    def beat() -> None:
        while not stop.wait(5):
            write_json(jd / "heartbeat.json", {"ts": time.time()})

    write_json(jd / "heartbeat.json", {"ts": started})
    t = threading.Thread(target=beat, daemon=True)
    t.start()

```

</details>

**依据 8 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:834-857](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L834-L857)

取消、超时与容量保护终止直接启动的进程。

<details>
<summary>查看原文（24行）</summary>

```text
            while proc.poll() is None:
                if (jd / "cancel.request").exists():
                    proc.kill()
                    status = "cancelled"
                    break
                if time.time() - started > timeout:
                    proc.kill()
                    status = "timeout"
                    break
                try:
                    cap = int(meta.get("log_cap") or LOG_CAP_BYTES)
                    if out_path.stat().st_size + err_path.stat().st_size > cap:
                        proc.kill()
                        log_cap_hit = cap
                        break
                except (OSError, TypeError, ValueError):
                    pass
                time.sleep(0.5)
            code = proc.wait()
    finally:
        stop.set()
        if proc is not None and proc.poll() is None:
            proc.kill()
            proc.wait()
```

</details>

#### 缺口

- 未执行中断、后台接力或派生进程清理试验。
  **影响**：不能承诺失去心跳时资源、锁和进程均已一致回收。
  **进一步探讨**：在只读报告或隔离测试仓确认各状态证据与实际进程退出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些依赖和成本决定能否采用？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

宿主需能加载 Skill 并调用本机 Python。执行器由用户事先安装，WorkBuddy 模式固定 DeepSeek V4.1 Flash 和 max，其他后端使用其各自 CLI 配置；doctor 检查可发现性和版本，不验证账号、配额或模型访问。需要补丁和范围审阅时，Git 及适用的 HEAD 基线是前提；如果环境禁止创建 worktree 或有共享未提交改动，保留原流程更稳。

首次投入是环境和包边界准备，持续成本主要是任务拆分、CLI 模型消耗、磁盘保留和独立验收。出错要核对结果回执、实际进程和残留工作区。上游 CI 配置使用加入替身的离线后端，可支撑后续测试方法参考，不能证明线上后端实现或本轮通过。完整审批、退出及费用未核实时，将它限制在独立低风险项目，针对已有本地执行器做一次受控小任务。

#### 证据与依据

**依据 1 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:1258-1287](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L1258-L1287)

doctor 明确自检及实际权限缺口，其他后端不绑定模型。

<details>
<summary>查看原文（30行）</summary>

```text
def cmd_doctor(args) -> int:
    backend = getattr(args, "executor", None) or os.environ.get("WB_EXECUTOR") or DEFAULT_EXECUTOR
    info = {"ok": True, "schema_version": SCHEMA_VERSION, "python": sys.version.split()[0],
            "state_root": str(STATE_ROOT), "git": shutil.which("git") or None,
            "subagent_env": bool(os.environ.get("WB_SUBAGENT")), "executor": backend,
            "controller": {"model": "current_session", "effort": "current_session"}}
    # Only the workbuddy backend pins a model and an effort. Reporting a pinned
    # model for the others would claim a setting this script never injects.
    info["executor_settings"] = (
        {"model": EXECUTOR_MODEL, "effort": EXECUTOR_EFFORT, "note": "固定，不自动降级"}
        if backend == DEFAULT_EXECUTOR
        else {"note": f"后端 {backend}：参数由该 CLI 决定，不注入 model/effort"}
    )
    try:
        cli = find_cli(backend)
        info.update(cli=cli, cli_version=cli_version(cli),
                    cli_source="WB_CLI" if os.environ.get("WB_CLI") else "auto")
    except CliNotFound as exc:
        info.update(ok=False, cli_error=str(exc))
    cwd = Path(args.cwd or os.getcwd()).resolve()
    info.update(cwd=str(cwd), is_git_repo=is_git_repo(cwd),
                available_executors=list(EXECUTOR_BACKENDS),
                defaults={"worktree": "auto", "timeout_s": DEFAULT_TIMEOUT,
                          "executor": DEFAULT_EXECUTOR},
                notes=["主控沿用用户当前会话的模型与思考强度，不读取或修改 Codex 模型配置",
                       "执行体固定 WorkBuddy / deepseek-v4.1-flash / max，不切换后端或降级",
                       "doctor 只检查本机 CLI；账号权限与模型可用性以实际执行结果为准",
                       "不要从 WorkBuddy 会话内部递归派发"])
    print(json.dumps(info, ensure_ascii=False, indent=2))
    return 0 if info["ok"] else 1
```

</details>

**依据 2 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:39-40](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L39-L40)

默认 WorkBuddy 模型和 effort 固定。

```text
EXECUTOR_MODEL = "deepseek-v4.1-flash"
EXECUTOR_EFFORT = "max"
```

**依据 3 · 作者声明**：[README.md:55-72](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/README.md#L55-L72)

作者声明依赖、Git 原地退化和执行入口。

<details>
<summary>查看原文（18行）</summary>

````text
## Requirements

- **Python 3.10+** (standard library only, no `pip install`)
- **One supported CLI executor** — pick with `--executor` or `WB_EXECUTOR`:
  - `workbuddy` (default): the script probes for a `codebuddy` executable and for the CLI embedded in a local WorkBuddy install; set `WB_CLI` to point at one explicitly
  - `codex`, `claude`, `aider`: found on `PATH`, or via `WB_CLI`
  - `custom`: `WB_CLI` (the executable) plus `WB_CLI_ARGV` (a JSON array argument template, see below)
- **Git** — optional. Used for worktree isolation and diff capture; a non-Git directory degrades to in-place execution
- On the `workbuddy` backend, an account or plan that is allowed to use `deepseek-v4.1-flash`

Check the environment first:

```bash
python <SKILL_DIR>/scripts/wb_exec.py doctor
python <SKILL_DIR>/scripts/wb_exec.py doctor --executor codex   # check another backend
```

It returns JSON with `ok` / `cli` (the resolved entry point) / `cli_version` / `executor` / `available_executors` / `git` / `is_git_repo` / `state_root`. When `ok=false` or `cli_error` is non-empty, stop and hand the raw output to the user — do not install anything or change configuration.
````

</details>

**依据 4 · 源码核查**：[.github/workflows/tests.yml:1-4](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/.github/workflows/tests.yml#L1-L4)

作者 CI 用替身测试，不需要真实模型。

```text
name: tests

# The suite stubs the executor CLI, so it needs neither WorkBuddy nor a model
# call. That is the whole reason it can run here on every push.
```

**依据 5 · 作者声明**：[skills/wb-exec/SKILL.md:108-124](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/SKILL.md#L108-L124)

审阅与验收由主控负责，工作区保留。

<details>
<summary>查看原文（17行）</summary>

```text
Review discipline:

1. **Read the patch yourself before judging.** `artifacts.patch` is the real diff; `summary` is only the executor's own account. When they disagree, the diff wins.
2. A non-empty `violations` means the executor wrote files outside its assignment. Do not quietly accept it and do not revert it yourself — report it to the user first.
3. A `pass` inside `tests` is not independent verification. After integrating, run the acceptance commands yourself in the main working tree.
4. Integration is yours: `git apply --check` → `git apply` → run acceptance → report. Do not run `git commit` or `git push`; that requires an explicit request from the user.

## 5. Boundaries (violating them causes incidents)

- **Never recurse**: the executor is already forbidden to dispatch, and you must not dispatch a second task over the same files while a worker is running.
- **Git isolation starts from `HEAD`**: it does not copy the user's uncommitted edits. If the task needs files that are not committed yet, commit or stage them first, because the worktree will not contain them and the run will fail on a missing input.
- **A failed isolation attempt stops the job**: the script aborts instead of falling back to editing the source tree in place. Never work around that by re-running with `--worktree off` unless in-place execution is what the user actually authorised.
- **Never trigger `dispatch` from inside a WorkBuddy / CodeBuddy session**: the child process collides with that session's daemon and hangs with zero output — measured at 45–300 seconds with no stdout or stderr at all. Call this script from the host agent or a normal terminal.
- **Never modify the same file in parallel**: the `owned_paths` of concurrent jobs must not overlap; overlapping work is serialised.
- **Never return full logs to the user**: give `summary`, the relevant `tests` and `violations`. The logs stay in the `artifacts` paths for on-demand reading.
- **Never re-run by hand with `-y`**: the script already handles the permission flags; bypassing the script bypasses isolation and the out-of-scope check.
- **Never clean up the user's worktree**: after `collect` the directory stays in place for review, and removal is the user's decision.
```

</details>

#### 缺口

- 没有一个真实后端同版执行记录，也无单任务成本或合格结果对照。
  **影响**：无法量化节省的主控工时或模型差价。
  **进一步探讨**：对照一件同等难度小任务的拆分、人审、模型调用与失败处理实际投入。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪种可以验证的改动能改善违例或调用不成立时的救援？

**研究主题**：新假设与验证

#### 完整回答

可验证的候选是将捕获完成、需要人工和可审阅资格作为各自有理由的结果，默认让未捕获补丁、违例或仍存疑的任务停在待审。现有 needs_human 已能表示多种原因，缺口是消费方可只读顶层 ok，结果中也不能由空违例确定采集执行过。改善应复用现有补丁与结果，新增的是供主控可靠路由的明确资格。

以替身构造正常补丁、捕获失败、有范围违例、自报缺少签名字段四类结果，比较现版消费规则与候选改动是否都准确停在待审。若现有调用方已逐项核对等价字段，或新资格仍会被当成集成许可而造成误用，则没有足够增益。

#### 证据与依据

**依据 1 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:702-725](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L702-L725)

已有结构化人工介入条件。

<details>
<summary>查看原文（24行）</summary>

```text
def _needs_human(status: str, result: dict, bad: list[str]) -> dict:
    """Whether a person has to act, and why.

    Deliberately derived from structured fields only. Guessing from the summary's
    wording would make the answer depend on how the executor happened to phrase
    things, which is exactly the failure mode this field exists to avoid.
    """
    reasons = []
    if status == "timeout":
        reasons.append("timeout")
    elif status == "cancelled":
        reasons.append("cancelled")
    elif status == "failed":
        reasons.append("failed")
    if bad:
        reasons.append("out_of_scope_writes")
    if result.get("blockers"):
        reasons.append("blocked")
    failed_tests = [t for t in (result.get("tests") or [])
                    if isinstance(t, dict) and t.get("status") == "fail"]
    if failed_tests:
        reasons.append("failing_tests")

    return {"required": bool(reasons), "reasons": reasons}
```

</details>

**依据 2 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:881-906](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L881-L906)

缺补丁时可出现空违例，采集异常只加 blocker。

<details>
<summary>查看原文（26行）</summary>

```text
    wt = meta.get("worktree")
    if wt and Path(wt).exists():
        try:
            diff = capture_diff(Path(wt), jd)
            result["artifacts"]["patch"] = diff["patch"]
            result["artifacts"]["patch_bytes"] = diff["patch_bytes"]
            result["changed_files_git"] = diff["changed"]
            bad = violations(diff["changed"], meta.get("owned_paths", []), diff.get("changes"))
            if bad:
                status = "done" if status == "done" else status
        except Exception as exc:  # noqa: BLE001
            bad = []
            result.setdefault("blockers", []).append(f"diff 采集失败: {exc}")
    else:
        # No worktree means no diff was captured, so nothing can be out of scope.
        bad = []

    # Always present, even when empty: consumers read result["violations"]
    # without checking for the key, and protocol.md documents the field as a
    # list. Omitting it on a clean run made the documented shape a lie.
    result["violations"] = bad

    # "A person must decide something" is not the same as "the run failed", and
    # it cannot be inferred from the free-text summary. Record it structurally so
    # the host can route on it without parsing prose.
    result["needs_human"] = _needs_human(status, result, bad)
```

</details>

**依据 3 · 源码核查**：[skills/wb-exec/scripts/wb_exec.py:1163-1177](https://github.com/Luminousyyh/skill-wb-exec/blob/f02c7f259bab490722dc2f2adc41481500cfd61d/skills/wb-exec/scripts/wb_exec.py#L1163-L1177)

顶层 ok 并不直接消费人工介入字段。

<details>
<summary>查看原文（15行）</summary>

```text
    result = read_json(jd / "result.json") or {"ok": False}
    meta = read_json(jd / "job.json") or {}
    out = {"protocol": PROTOCOL_VERSION,
           "ok": st["status"] == "done" and bool(result.get("ok")),
           "job_id": job_id, "status": st["status"],
           "exit_code": st.get("exit_code"), "elapsed_s": st.get("elapsed_s"),
           # Whether isolation actually happened decides whether a diff exists at
           # all. Surfacing it here means a caller can tell "clean run" from
           # "ran in place, so no diff was captured" without opening job.json.
           "isolated": bool(meta.get("isolated")),
           "executor": meta.get("executor"),
           "worktree": meta.get("worktree"),
           "result": result, "job_dir": str(jd)}
    print(json.dumps(out, ensure_ascii=False, indent=2))
    return 0 if out["ok"] else 1
```

</details>

#### 缺口

- 未验证已有真实宿主调用方如何消费结果。
  **影响**：新字段收益不能预设。
  **进一步探讨**：先对现有调用实践做静态排查，再以离线替身做对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
