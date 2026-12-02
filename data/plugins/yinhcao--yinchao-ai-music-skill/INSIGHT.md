# 音潮 AI 音乐

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[4f7b013](https://github.com/yinhcao/yinchao-ai-music-skill/tree/4f7b013d9ea07559a1875ad2db330c4f6de27b00)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yinhcao/yinchao-ai-music-skill)
<!-- END META -->

> **功能**：把授权文本或参考音频生成音乐的任务接入 DSH。

> **亮点**：固定宿主同时挂随包 Skill 和模型工具。模型工具有歌曲、纯音乐、歌词、参考音频和状态动作，提供在同一会话组织创作和查询的界面。 见 [Q01](#research-q01)。

> **主要限制**：工具通过受宿主管理的 Python 命令调用外部服务，参考模式可上传文件。局部异常输出做凭据字符串遮蔽以及容量和 JSON 校验。网页的任务和数据保留仍取决于服务。 见 [Q02](#research-q02)。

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
  - [Q01 · 哪些音乐任务有实际入口？](#detail-section-11)
  - [Q02 · 任务和结果如何离开宿主？](#detail-section-12)
  - [Q03 · 什么条件能形成完整创作回路？](#detail-section-13)
  - [Q04 · 怎样比较两条创作路径？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：创作者用有权使用的素材生成歌曲或配乐

在授权的音潮平台手工提交和检查任务

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 模型工具 | 提交音乐任务或查看状态。 | 计费、远端取消仍未知 | 
 | Skill | 随包提供操作指引。 | 计费、远端取消仍未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | DSH 工具、凭据服务、Python 和授权音潮账户 | 回在授权的音潮平台手工提交和检查任务 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 创作者用有权使用的素材生成歌曲或配乐 | 固定插件载入 | 
 | 对照 | 比较相同原创提示的操作次数、可见结果和授权检查 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | DSH 工具、凭据服务、Python 和授权音潮账户 | 验收入口 | 实际时间未知 | 
 | 持续 | 工具通过受宿主管理的 Python 命令调用外部服务，参考模式可上传文件。局部异常输出做凭据字符串遮蔽以及容量和 JSON 校验。网页的任务和数据保留仍取决于服务。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 在授权的音潮平台手工提交和检查任务 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 模型工具桥接 Python 脚本和外部创作服务 | 真实价格和许可需现场核对 |

> **思考**：工具通过受宿主管理的 Python 命令调用外部服务，参考模式可上传文件。局部异常输出做凭据字符串遮蔽以及容量和 JSON 校验。网页的任务和数据保留仍取决于服务。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：固定宿主同时挂随包 Skill 和模型工具。模型工具有歌曲、纯音乐、歌词、参考音频和状态动作，提供在同一会话组织创作和查询的界面。 见 [Q01](#research-q01)。

工具依赖宿主的凭据、Skill、进程和工具服务。任务等待在 Python 处理，服务响应、请求失败或限时都要回查远端状态。退出本地对话不能证明撤掉远端任务。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具通过受宿主管理的 Python 命令调用外部服务，参考模式可上传文件。局部异常输出做凭据字符串遮蔽以及容量和 JSON 校验。网页的任务和数据保留仍取决于服务。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

需要把原创配乐任务与对话连起来的创作者可观察该入口。比人工切到平台多在同一会话组织生成和查看状态。计费、素材权限或取消不可核对时沿用授权平台。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 index.mjs、skills/yinchao-ai-music/scripts/yinchao_music.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：比较相同原创提示的操作次数、可见结果和授权检查

**分析版本**

- **仓库**：[yinhcao/yinchao-ai-music-skill](https://github.com/yinhcao/yinchao-ai-music-skill)
- **版本号**：1.6.0（[固定提交 4f7b013](https://github.com/yinhcao/yinchao-ai-music-skill/tree/4f7b013d9ea07559a1875ad2db330c4f6de27b00)）
- **版本日期**：2026-10-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较相同原创提示的操作次数、可见结果和授权检查 见 [Q04](#research-q04)。

比较相同原创提示的操作次数、可见结果和授权检查

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 157 | 140 | 2 | — |
| .md | source | 7 | 393 | — | — | 5086 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/yinhcao/yinchao-ai-music-skill/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/yinhcao/yinchao-ai-music-skill/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)

暂未获取：近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：创作者用有权使用的素材生成歌曲或配乐能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些音乐任务有实际入口？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

固定宿主同时挂随包 Skill 和模型工具。模型工具有歌曲、纯音乐、歌词、参考音频和状态动作，提供在同一会话组织创作和查询的界面。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:44-74](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/index.mjs#L44-L74)

动作及返回格式。

<details>
<summary>查看原文（31行）</summary>

```text
function registerMusicTool(ctx) {
  ctx.tools.register(defineTool({
    name: 'yinchao_music',
    description:
      '通过音潮开放平台生成歌曲、纯音乐、歌词或参考音频作品。'
      + 'API Key 由 DeepSeek Harness 凭据系统提供，绝不能放入工具参数。',
    parameters: {
      action: {
        type: 'string',
        required: true,
        enum: ['song', 'instrumental', 'lyrics', 'reference', 'status'],
        description: '要执行的音潮操作。',
      },
      argv: {
        type: 'array',
        required: true,
        items: { type: 'string' },
        description:
          '传给音潮脚本的参数列表，不包含 action、API Key、--env-file、--json 或 --human。',
      },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          json: { type: 'string', required: true },
        },
      },
      render: (_args, value) => [{ type: 'text', text: value.json }],
    },
```

</details>

**依据 2 · 源码核查**：[index.mjs:144-157](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/index.mjs#L144-L157)

两个宿主入口。

<details>
<summary>查看原文（14行）</summary>

```text
export function apply(ctx) {
  const skillDir = fileURLToPath(new URL('./skills', import.meta.url))

  ctx.skills.registerProvider(
    (control) =>
      new FileSystemSkillProvider(ctx, control, {
        providerName: 'yinchao-ai-music',
        includeDefaultRoots: false,
        bundledSkillDir: skillDir,
      }),
  )

  registerMusicTool(ctx)
}
```

</details>

#### 缺口

- 输出质量未知
  **影响**：手工平台提交
  **进一步探讨**：仅比较原创短文本和自己拥有的样音

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 任务和结果如何离开宿主？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

工具通过受宿主管理的 Python 命令调用外部服务，参考模式可上传文件。局部异常输出做凭据字符串遮蔽以及容量和 JSON 校验。网页的任务和数据保留仍取决于服务。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:95-103](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/index.mjs#L95-L103)

Python 选择及进程边界。

```text
      if (argv.some((value) => value.includes(resolved.value))) {
        throw new Error('yinchao_music 的 argv 不能包含 API Key')
      }

      const python = await resolvePython(ctx, exec.signal)
      const child = ctx.subprocess.spawn({
        argv: [python, SCRIPT_PATH, action, ...argv, '--json'],
        cwd: SCRIPT_DIR,
        signal: exec.signal,
```

**依据 2 · 源码核查**：[index.mjs:120-139](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/index.mjs#L120-L139)

输出处理。

<details>
<summary>查看原文（20行）</summary>

```text
      const outcome = await child.done
      const stdout = collectedText(child.collected.stdout)
      const stderr = collectedText(child.collected.stderr)
      const safeStdout = redactCredential(stdout.text, resolved.value)
      const safeStderr = redactCredential(stderr.text, resolved.value)

      if (stdout.lossy) {
        throw new Error('音潮脚本输出超过 DSH 工具的安全上限')
      }
      if (outcome.exitCode !== 0) {
        throw new Error(safeStderr || safeStdout || '音潮脚本执行失败')
      }

      let payload
      try {
        payload = JSON.parse(safeStdout)
      } catch (error) {
        throw new Error('音潮脚本没有返回有效 JSON', { cause: error })
      }
      return { json: JSON.stringify(payload) }
```

</details>

**依据 3 · 源码核查**：[skills/yinchao-ai-music/scripts/yinchao_music.py:288-315](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/skills/yinchao-ai-music/scripts/yinchao_music.py#L288-L315)

参考音频上传。

<details>
<summary>查看原文（28行）</summary>

```text
def upload_audio_file(
    file_path: str,
    api_key: str,
    *,
    upload_type: str,
    base_url: str = DEFAULT_BASE_URL,
    progress: bool = True,
) -> str:
    if upload_type != "reference":
        raise ValueError("仅支持参考音频上传；歌曲扩写能力已下线")
    path = Path(file_path).expanduser()
    if not path.is_file():
        raise ValueError(f"找不到音频文件：{path}")

    suffix = path.suffix.lower()
    content_type = ALLOWED_AUDIO_TYPES.get(suffix)
    if not content_type:
        raise ValueError("本地音频仅支持 MP3 或 WAV 格式")
    try:
        file_size = path.stat().st_size
    except OSError as exc:
        raise ValueError(f"无法读取音频文件信息：{exc}") from None
    if file_size > MAX_UPLOAD_BYTES:
        raise ValueError("音频文件大小不能超过 10MB")
    boundary = f"----YinchaoSkill{uuid4().hex}"
    filename = f"audio{suffix}"
    try:
        audio_data = path.read_bytes()
```

</details>

#### 缺口

- 远端保留及条款未验
  **影响**：平台人工提交
  **进一步探讨**：先逐项确认素材使用权限及发送范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么条件能形成完整创作回路？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

工具依赖宿主的凭据、Skill、进程和工具服务。任务等待在 Python 处理，服务响应、请求失败或限时都要回查远端状态。退出本地对话不能证明撤掉远端任务。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:8-9](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/index.mjs#L8-L9)

声明宿主依赖。

```text
export const name = 'yinchao-ai-music'
export const inject = ['credentials', 'skills', 'subprocess', 'tools']
```

**依据 2 · 源码核查**：[index.mjs:120-139](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/index.mjs#L120-L139)

可见失败后果。

<details>
<summary>查看原文（20行）</summary>

```text
      const outcome = await child.done
      const stdout = collectedText(child.collected.stdout)
      const stderr = collectedText(child.collected.stderr)
      const safeStdout = redactCredential(stdout.text, resolved.value)
      const safeStderr = redactCredential(stderr.text, resolved.value)

      if (stdout.lossy) {
        throw new Error('音潮脚本输出超过 DSH 工具的安全上限')
      }
      if (outcome.exitCode !== 0) {
        throw new Error(safeStderr || safeStdout || '音潮脚本执行失败')
      }

      let payload
      try {
        payload = JSON.parse(safeStdout)
      } catch (error) {
        throw new Error('音潮脚本没有返回有效 JSON', { cause: error })
      }
      return { json: JSON.stringify(payload) }
```

</details>

**依据 3 · 源码核查**：[skills/yinchao-ai-music/scripts/yinchao_music.py:573-598](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/skills/yinchao-ai-music/scripts/yinchao_music.py#L573-L598)

任务等待与结束状态。

<details>
<summary>查看原文（26行）</summary>

```text
def wait_for_task(
    task: dict[str, Any],
    api_key: str,
    *,
    timeout: float,
    interval: float,
    progress: bool = True,
    progress_interval: float = 3,
    progress_label: str = "歌曲生成中",
    base_url: str = DEFAULT_BASE_URL,
    expected_count: int | None = None,
) -> dict[str, Any]:
    task_id = str(task.get("id") or "")
    if not task_id:
        raise YinchaoAPIError(None, "提交响应中缺少任务 ID")

    started_at = time.monotonic()
    deadline = started_at + timeout
    next_progress_at = started_at + progress_interval
    latest = task
    _start_progress(progress_label, enabled=progress)

    try:
        while time.monotonic() < deadline:
            now = time.monotonic()
            statuses = _task_statuses(latest)
```

</details>

#### 缺口

- 计费、远端取消仍未知
  **影响**：直接去授权服务看状态
  **进一步探讨**：对齐一次提交与服务端记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较两条创作路径？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用一段无敏感信息且有授权的原创文本做对照，记录计费、结果生成时间、作品许可与失败后人工核对成本。无法核对时停止新增任务并回授权平台。

#### 证据与依据

**依据 1 · 源码核查**：[index.mjs:44-74](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/index.mjs#L44-L74)

创作动作和状态入口。

<details>
<summary>查看原文（31行）</summary>

```text
function registerMusicTool(ctx) {
  ctx.tools.register(defineTool({
    name: 'yinchao_music',
    description:
      '通过音潮开放平台生成歌曲、纯音乐、歌词或参考音频作品。'
      + 'API Key 由 DeepSeek Harness 凭据系统提供，绝不能放入工具参数。',
    parameters: {
      action: {
        type: 'string',
        required: true,
        enum: ['song', 'instrumental', 'lyrics', 'reference', 'status'],
        description: '要执行的音潮操作。',
      },
      argv: {
        type: 'array',
        required: true,
        items: { type: 'string' },
        description:
          '传给音潮脚本的参数列表，不包含 action、API Key、--env-file、--json 或 --human。',
      },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          json: { type: 'string', required: true },
        },
      },
      render: (_args, value) => [{ type: 'text', text: value.json }],
    },
```

</details>

**依据 2 · 源码核查**：[skills/yinchao-ai-music/scripts/yinchao_music.py:573-598](https://github.com/yinhcao/yinchao-ai-music-skill/blob/4f7b013d9ea07559a1875ad2db330c4f6de27b00/skills/yinchao-ai-music/scripts/yinchao_music.py#L573-L598)

等待与可见结果。

<details>
<summary>查看原文（26行）</summary>

```text
def wait_for_task(
    task: dict[str, Any],
    api_key: str,
    *,
    timeout: float,
    interval: float,
    progress: bool = True,
    progress_interval: float = 3,
    progress_label: str = "歌曲生成中",
    base_url: str = DEFAULT_BASE_URL,
    expected_count: int | None = None,
) -> dict[str, Any]:
    task_id = str(task.get("id") or "")
    if not task_id:
        raise YinchaoAPIError(None, "提交响应中缺少任务 ID")

    started_at = time.monotonic()
    deadline = started_at + timeout
    next_progress_at = started_at + progress_interval
    latest = task
    _start_progress(progress_label, enabled=progress)

    try:
        while time.monotonic() < deadline:
            now = time.monotonic()
            statuses = _task_statuses(latest)
```

</details>

#### 缺口

- 真实价格和许可需现场核对
  **影响**：平台手工操作
  **进一步探讨**：比较相同原创提示的操作次数、可见结果和授权检查

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
