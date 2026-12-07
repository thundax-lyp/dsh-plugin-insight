# Coach Mode

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8227752](https://github.com/slimeball2026/DSH-Coach-mode/tree/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/slimeball2026/DSH-Coach-mode)
<!-- END META -->

> **功能**：DSH 新增限定在教练 preset 的工具、核查状态与客户端原有会话入口。

> **亮点**：辅导者从每一步的清单与逐条确认，切换到由 preset 内工具记录状态。[Q01](#research-q01)

> **主要限制**：守卫只检查已列出的工具名，并单独处理读完整笔记；其他操作仍依赖宿主权限与提示习惯，不能将它作为隔离沙箱。[Q02](#research-q02)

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
  - [Q01 · 和普通提示词的操作指导相比，教练任务如何核查？](#detail-section-11)
  - [Q02 · 不代做和笔记保存各自有何硬约束？](#detail-section-12)
  - [Q03 · 结构化教练是否值得替代纸面检查表？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：重复负责团队工具入门练习的辅导者需要记住每人完成到了哪里，即使重新打开会话也要看到正确步骤。

给初学者检查表，由人工确认操作，保存结果并告知下一步。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 计划、核查和可选笔记 | 仅教练 preset |
| 事件监听 | 每轮状态 | 宿主上下文 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH 新增限定在教练 preset 的工具、核查状态与客户端原有会话入口。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 给初学者检查表，由人工确认操作，保存结果并告知下一步。 | 确认原状态 |
| 检查代表路径 | 反复做工具上手练习的辅导者可先测一个三步骤合成练习。 | 核查执行与回执。 |
| 对照和恢复 | 用同一三步骤合成练习对照纸面检查表与教练，仅观察。 | 未知会否减轻辅导成本或造成额外操作。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容 DSH 与合成练习 | 准备标准证据 | 耗时未知 |
| 持续 | 状态和人工指导 | 复核错误推进 | 成本未测 |
| 恢复 | 人工清单 | 恢复已完成步骤 | 时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 辅导者从每一步的清单与逐条确认，切换到由 preset 内工具记录状态。 | 未知会否减轻辅导成本或造成额外操作。 |
| 假设目标 | 未验证假设：遇到需重复纠正的步骤，结构化核查可减少辅导者手记时间。 | 没有初学者体验、停滞率和完成标准一致性实测。 |

> **思考**：守卫只检查已列出的工具名，并单独处理读完整笔记；其他操作仍依赖宿主权限与提示习惯，不能将它作为隔离沙箱。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：辅导者从每一步的清单与逐条确认，切换到由 preset 内工具记录状态。[Q01](#research-q01)

守卫作用范围和默认继续。 守卫只检查已列出的工具名，并单独处理读完整笔记；其他操作仍依赖宿主权限与提示习惯，不能将它作为隔离沙箱。

<a id="detail-section-5"></a>

### 1.4 主要限制

守卫只检查已列出的工具名，并单独处理读完整笔记；其他操作仍依赖宿主权限与提示习惯，不能将它作为隔离沙箱。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

反复做工具上手练习的辅导者可先测一个三步骤合成练习。相比手记，状态工具把核查结果带回下一轮。出现错误推进或笔记内容不宜保存时回人工清单。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 coach-mode-bundle/cordis.patch.yml、coach-mode-bundle/index.js、coach-mode-bundle/tools/coach-verify.js、coach-mode-bundle/guard.js、coach-mode-bundle/tools/coach-note.js、coach-mode-bundle/README.md 及固定范围 inventory；组件：coach-mode-bundle。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包源码，无宿主、模型和实际写入。
- 下一步：用同一三步骤合成练习对照纸面检查表与教练，仅观察。

**分析版本**

- **仓库**：[slimeball2026/DSH-Coach-mode](https://github.com/slimeball2026/DSH-Coach-mode)
- **版本号**：0.5.0（[固定提交 8227752](https://github.com/slimeball2026/DSH-Coach-mode/tree/822775277d1c150c048b50d5dbf8f0dc4e21ebb4)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：遇到需重复纠正的步骤，结构化核查可减少辅导者手记时间。[Q03](#research-q03)

用同一三步骤合成练习对照纸面检查表与教练，仅观察。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 28 | 6446 | 4782 | 1207 | — |
| .md | source | 1 | 677 | — | — | 11614 |
| .js | test | 20 | 4652 | 4007 | 229 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/slimeball2026/DSH-Coach-mode/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/slimeball2026/DSH-Coach-mode/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/slimeball2026/DSH-Coach-mode/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初学者走一遍工具上手练习时，能否由自己做操作、由 DSH 记录核查并在不合格时暂停或重试？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 和普通提示词的操作指导相比，教练任务如何核查？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

辅导者从每一步的清单与逐条确认，切换到由 preset 内工具记录状态。正文描述完成不能直接改变状态；规则通过核查工具记录结果，再允许下一步。合格场景用无敏感文件的本地假练习，从缺证到有证验证推进，最后看得到通过、跳过或暂停。

#### 证据与依据

**依据 1 · 源码核查**：[coach-mode-bundle/cordis.patch.yml:16-26](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/cordis.patch.yml#L16-L26)

新增 coach Agent preset。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
    - id: preset-coach
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: coach
        name: 教练模式
        description: 引导用户自己动手学会一个工具，而不是替他完成。
        order: 5
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
```

</details>

**依据 2 · 源码核查**：[coach-mode-bundle/cordis.patch.yml:229-237](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/cordis.patch.yml#L229-L237)

将自己的工具引擎挂在该 preset。

```text
                用户只回「不行」「还是不行」这类零信息的话，插件会自己记进失败次数；到阈值后状态块里
                会出现【强制出口】，那时必须三选一给用户出口：跳过继续 / 暂停 / 换目标。
                不要无限期重复追问同一件事，也不要用「我不再回应」停摆。
                **判定必须落盘**：核查结论只能通过 coach_verify 记录。只在正文里写一段【核查结果】
                等于没判——插件不认、状态不会变、你也推进不了下一步。
                **不要声称自己保存了进度或记录了跳过原因**——真正写进状态的是工具调用，你说的话不算。
          - id: coach-engine
            name: '@local/coach-mode'
            config:
```

**依据 3 · 源码核查**：[coach-mode-bundle/index.js:55-73](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/index.js#L55-L73)

状态提示、名义工具守卫和实际工具注册。

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(ctx, config) {
  const resolved = resolveCoachConfig(config)
  const projection = createProjection(resolved)
  const facts = { platform: process.platform, cwd: process.cwd() }
  const deps = { config: resolved, projection, facts, ctx }

  // 每轮状态块（systemPrompt.context，见 inject.js 的取舍说明）。
  registerStateBlock(ctx, deps)

  // 不代做：write / edit 确定性拒绝。
  ctx.tools.guard(createCoachGuard(resolved))

  // 九个教练工具。
  for (const [, create] of TOOL_FACTORIES) {
    ctx.tools.register(create(deps))
  }

  ctx.logger?.debug?.('coach-mode 引擎已挂载：9 个工具 + 状态块 + 写守卫')
}
```

</details>

**依据 4 · 源码核查**：[coach-mode-bundle/tools/coach-verify.js:68-87](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/tools/coach-verify.js#L68-L87)

核查执行与回执。

<details>
<summary>查看原文（20行）</summary>

```text
            text: `${head}\n`
              + '仍在原步骤：不要替用户改，也不要猜。指出最可能的出错处，让用户自己改，然后等新反馈。\n'
              + '回复用户时用固定格式：【核查结果】【原因】【建议】【下一步】。',
          }]
        }
        return [{
          type: 'text',
          text: `${head}\n`
            + '无法判断时不要假装通过：让用户做一个小自检并把结果发回来，或先用 coach_check 采集新证据再重新判定。\n'
            + '回复用户时用固定格式：【核查结果】【原因】【建议】【下一步】。',
        }]
      },
      presentationMeta: (_args, value) => ({
        coachTool: 'coach_verify',
        verdict: value.verdict,
        evidenceRef: value.evidenceRef,
        reason: value.reason,
      }),
    },
    execute: async (args, exec) => {
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 不代做和笔记保存各自有何硬约束？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

守卫只检查已列出的工具名，并单独处理读完整笔记；其他操作仍依赖宿主权限与提示习惯，不能将它作为隔离沙箱。笔记预览生成文字占位，不写图片；实际保存先校验阶段、复用已保存记录并检查 fs 和附件服务。初学者数据着重核对输出是否包含不应保存的信息后再继续。

#### 证据与依据

**依据 1 · 源码核查**：[coach-mode-bundle/guard.js:74-87](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/guard.js#L74-L87)

守卫作用范围和默认继续。

<details>
<summary>查看原文（14行）</summary>

```text
export function createCoachGuard(config = {}) {
  const notesDir = typeof config?.notesDir === 'string' && config.notesDir.trim() !== ''
    ? config.notesDir.trim()
    : DEFAULT_NOTES_DIR
  return (execution) => {
    const name = execution?.name
    if (typeof name !== 'string') return undefined
    if (GUARDED_TOOLS.includes(name)) {
      return `教练模式不代做：${name} 已被拒绝。`
        + '请把操作步骤指示给用户，由用户自己动手；可以帮用户核对结果，但不能替他改文件。'
    }
    if (name === 'read') return checkRead(execution, notesDir)
    return undefined
  }
```

</details>

**依据 2 · 源码核查**：[coach-mode-bundle/tools/coach-note.js:234-255](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/tools/coach-note.js#L234-L255)

不读图片的预览。

<details>
<summary>查看原文（22行）</summary>

```text
      if (payload.mode === 'preview') {
        // 预览不读图片字节，只留占位——否则 base64 会把预览撑爆。
        const rendered = renderNote(state, payload, {
          now: new Date(),
          generator: NOTE_GENERATOR,
          sessionId: sessionIdOf(exec),
          preview: true,
          images: selected.map((item) => ({
            source: item.source,
            at: item.at,
            window: item.window,
            method: item.method,
            mediaType: item.ref?.mediaType ?? 'image/png',
          })),
          skippedImages: [],
        })
        const previewLimit = Number.isInteger(config.notePreviewMaxChars) && config.notePreviewMaxChars > 0
          ? config.notePreviewMaxChars
          : 16000
        const markdown = rendered.markdown.length <= previewLimit
          ? rendered.markdown
          : `${rendered.markdown.slice(0, previewLimit - 1)}…`
```

</details>

**依据 3 · 源码核查**：[coach-mode-bundle/tools/coach-note.js:274-308](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/tools/coach-note.js#L274-L308)

已保存回执及依赖失败。

<details>
<summary>查看原文（35行）</summary>

```text
      const existing = findAlreadySaved(state, payload.title)
      if (existing !== undefined) {
        return {
          mode: 'save',
          status: 'already-saved',
          title: payload.title,
          path: existing.path ?? '',
          textPath: existing.textPath ?? '',
          bytes: existing.bytes ?? 0,
          textBytes: existing.textBytes ?? 0,
          facts: {
            total: 0,
            passed: 0,
            skipped: 0,
            remaining: 0,
            images: { included: existing.images ?? 0, skipped: 0 },
            redactions: existing.redactions ?? 0,
          },
        }
      }

      assertNoteSaveable(state, payload.title, config)

      const fs = ctx.get('fs')
      const attachments = ctx.get('attachments')
      if (fs === undefined) {
        throw new CoachError('宿主的 fs 服务不可用，无法写记录。', 'COACH_NOTE_NO_FS')
      }
      if (selected.length > 0 && attachments === undefined) {
        throw new CoachError(
          '宿主没有挂载附件服务（ctx.attachments），无法把截图读进记录。'
            + '可以不加 includeCoachShots 重试，或把截图的文字描述写进复盘。',
          'COACH_NOTE_NO_ATTACH',
        )
      }
```

</details>

**依据 4 · 作者声明**：[coach-mode-bundle/README.md:559-574](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/README.md#L559-L574)

作者说明守卫范围和会话状态性质。

<details>
<summary>查看原文（16行）</summary>

```text
## 十、已知限制（诚实写在这里）

1. **`pwsh` / `bash` 本切片不加守卫。**"不代做"在命令行这一项上仍靠提示词
   （v0.4.5 起人设明确禁止用 shell 替用户写文件）。文件编辑（`write` / `edit` / `apply_patch`）
   已经物理拒绝；但按名字守卫是 fail-open 的，宿主新增写工具不会自动覆盖。
2. **命令核查默认只读白名单。** 默认允许 8 条只读命令（`git --version` / `git status` /
   `git config --global --list` / `git log --oneline -5` / `node -v` / `npm -v` /
   `python --version` / `python3 --version`）；
   白名单外的命令仍会失败。显式写 `allowCommands: []` 可以关闭命令核查、只留文件系统。
3. **配置没有 schema 校验。** 见第八节：字段只能手改 YAML，写错会静默回落默认值，
   Plugin Manager 里也没有表单。这是"不许 import 宿主包"的直接代价。
4. **状态是"按需折叠 + 进程内缓存"。** 没有跨进程持久化；但状态本身完全可从会话日志重算，
   所以重启、恢复、fork 之后仍然正确（只是重算一次）。
5. **`coach_check` 的读取走宿主 `fs` 服务，但读不受沙箱限制**——DSH 的 fs 沙箱
   "所有模式都允许读"，所以 `read_file` 能读工作区外的路径（回传前 `readFileMaxChars` 截断，
   v0.4.5 又加了 `readFileMaxBytes` 上限）。它不会绕过写策略；但"读"本身不构成边界，
```

</details>

#### 缺口

- 实际 DSH 版本、状态恢复与附件保存均未执行。
  **影响**：不能把名称过滤当工具安全隔离或把预览等同最终笔记。
  **进一步探讨**：只在临时内容先验核查、暂停和文字预览，宿主权限保持独立。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 结构化教练是否值得替代纸面检查表？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：遇到需重复纠正的步骤，结构化核查可减少辅导者手记时间。首次需兼容 preset 并准备标准样例；持续复核工具行为、可读性和错误推进；失败回人工清单，根据已完成证据继续。比较每次相同练习的人工确认次数、错误推进与恢复耗时，没有实际数据。

#### 证据与依据

**依据 1 · 源码核查**：[coach-mode-bundle/index.js:55-73](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/index.js#L55-L73)

独立 preset 的注册。

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(ctx, config) {
  const resolved = resolveCoachConfig(config)
  const projection = createProjection(resolved)
  const facts = { platform: process.platform, cwd: process.cwd() }
  const deps = { config: resolved, projection, facts, ctx }

  // 每轮状态块（systemPrompt.context，见 inject.js 的取舍说明）。
  registerStateBlock(ctx, deps)

  // 不代做：write / edit 确定性拒绝。
  ctx.tools.guard(createCoachGuard(resolved))

  // 九个教练工具。
  for (const [, create] of TOOL_FACTORIES) {
    ctx.tools.register(create(deps))
  }

  ctx.logger?.debug?.('coach-mode 引擎已挂载：9 个工具 + 状态块 + 写守卫')
}
```

</details>

**依据 2 · 源码核查**：[coach-mode-bundle/tools/coach-note.js:234-255](https://github.com/slimeball2026/DSH-Coach-mode/blob/822775277d1c150c048b50d5dbf8f0dc4e21ebb4/coach-mode-bundle/tools/coach-note.js#L234-L255)

不写文件的观察入口。

<details>
<summary>查看原文（22行）</summary>

```text
      if (payload.mode === 'preview') {
        // 预览不读图片字节，只留占位——否则 base64 会把预览撑爆。
        const rendered = renderNote(state, payload, {
          now: new Date(),
          generator: NOTE_GENERATOR,
          sessionId: sessionIdOf(exec),
          preview: true,
          images: selected.map((item) => ({
            source: item.source,
            at: item.at,
            window: item.window,
            method: item.method,
            mediaType: item.ref?.mediaType ?? 'image/png',
          })),
          skippedImages: [],
        })
        const previewLimit = Number.isInteger(config.notePreviewMaxChars) && config.notePreviewMaxChars > 0
          ? config.notePreviewMaxChars
          : 16000
        const markdown = rendered.markdown.length <= previewLimit
          ? rendered.markdown
          : `${rendered.markdown.slice(0, previewLimit - 1)}…`
```

</details>

#### 缺口

- 没有初学者体验、停滞率和完成标准一致性实测。
  **影响**：未知会否减轻辅导成本或造成额外操作。
  **进一步探讨**：用同一三步骤合成练习对照纸面检查表与教练，仅观察。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
