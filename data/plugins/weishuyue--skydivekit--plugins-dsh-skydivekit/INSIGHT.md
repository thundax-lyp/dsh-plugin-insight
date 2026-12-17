# SkydiveKit

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[58350cb](https://github.com/weishuyue/SkydiveKit/tree/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/weishuyue/SkydiveKit)
<!-- END META -->

> **功能**：从 DSH 启动 Mac 桌面语音，使用本机普通话转写和模型读屏辅助窗口操作。

> **亮点**：把语音启动、状态和问答回查带到 DSH，本地识别与模型读屏可分别核验。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：本地转写不等于屏幕留在本机，清空问答不会同步删除模型附件。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 想用普通话滚动窗口，安装插件后还缺什么？](#detail-section-11)
  - [Q02 · 声音在本机处理，屏幕内容也只在本机吗？](#detail-section-12)
  - [Q03 · 从侧栏清空对话后，还需检查什么？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望减少手动切窗的 Mac 用户，可用简单语音指令操作非敏感界面。

手动切窗不需要持续语音与读屏授权，也不产生这类模型请求。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 用户命令 | 控制语音 | 需运行时 |
| 后台 | 跟踪聆听 | 依赖子进程 |
| 界面 | 控制及回查 | 需宿主服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Apple 芯片 Mac 与运行时 | 语音需要 | 转写和操作 | 插件无法独立完成 |
| 系统授权 | 必需 | 麦克风与屏幕 | 未就绪须停止 |
| 附件与模型服务 | 托管读屏需要 | 分析画面 | 无法读屏 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 收起敏感内容 | 核实授权 |
| 启动 | 等待正在聆听 | 失败查运行时 |
| 执行 | 逐次核对窗口 | 目标不明即停止 |
| 退出 | 查问答与附件 | 分别管理留存 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 安装 | 硬件和空间成本未知 | 配置运行时 | 耗时未测 |
| 使用 | 连续模型费用未知 | 确认目标 | 取决于操作次数 |
| 恢复 | 历史存储开销未知 | 核查已执行动作 | 不能依赖自动撤销 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 语音 | 有中文转写实现 | 实际准确度 |
| 历史 | 清空和关闭保存分开 | 附件保留时间 |

> **思考**：本地转写不等于屏幕留在本机，清空问答不会同步删除模型附件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把语音启动、状态和问答回查带到 DSH，本地识别与模型读屏可分别核验。[Q01](#research-q01) [Q02](#research-q02)

启动依赖聆听事件，历史有独立文件与内存状态，写盘故障需要查看错误提示。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

本地转写不等于屏幕留在本机，清空问答不会同步删除模型附件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在获准发送画面的测试环境逐次确认，不能确认窗口或留存范围时退出并人工操作。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查托管桥接和历史处理，未启动桌面进程或调用模型。

- 已检查：作者 README、包清单、源码路径 plugins/dsh-skydivekit/README.md、plugins/dsh-skydivekit/index.js、plugins/dsh-skydivekit/desktop.js、plugins/dsh-skydivekit/voice.py、plugins/dsh-skydivekit/desktop-model.js、plugins/dsh-skydivekit/history.js 及固定范围 inventory；组件：plugins/dsh-skydivekit。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：针对 DSH 子包、托管读屏和本地历史，未验证外部运行时的动作准确度。
- 下一步：选空白页面核查聆听、暂停、窗口目标和历史开关，分别检查附件。

**分析版本**

- **仓库**：[weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit)
- **版本号**：0.49.0（[固定提交 58350cb](https://github.com/weishuyue/SkydiveKit/tree/58350cba375755b53e9370b70bf24ffbcbc31939)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别提示转写、发送和留存状态，检验能否减少对数据去向的误判。[Q03](#research-q03)

选空白页面核查聆听、暂停、窗口目标和历史开关，分别检查附件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 20 | 5432 | 5141 | 132 | — |
| .md | source | 1 | 438 | — | — | 14923 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/weishuyue/SkydiveKit/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/weishuyue/SkydiveKit/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/weishuyue/SkydiveKit/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Mac 用户从 DSH 启动语音后，哪些资料在本地处理，哪些进入模型或历史？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 想用普通话滚动窗口，安装插件后还缺什么？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

作者要求 Apple 芯片 Mac、桌面运行时、本机语音识别以及麦克风、屏幕录制和辅助功能授权。宿主提供启动和停止命令，创建子进程后需等到 listening 事件才表示正在聆听。随包识别脚本把样本交给本地中文转写模型。应先用空白测试窗口和无敏感口令确认状态，不能只看进程已启动。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/dsh-skydivekit/README.md:5-7](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/README.md#L5-L7)

作者说明运行时

```text
**从插件市场安装后，还需在 Apple 芯片 Mac 上安装桌面运行时和本机语音识别。** 请按[安装指南](https://github.com/weishuyue/SkydiveKit/tree/main/scripts/dsh-preview#从源码构建)构建完整安装包，解压后按指南运行 `Install.command`，再重开 DSH。新版界面需要配套的插件和[桌面运行时](../../desktop/README.md)。此前发布的 [0.47.0 预览版](https://github.com/weishuyue/SkydiveKit/releases/tag/dsh-v0.47.0) 不含这些改动。

手动安装时，在 Mac 上安装[桌面运行时](../../desktop/README.md)和本插件后，从左侧“新会话”和“插件”之间打开 **SkydiveKit**，再点 **启动**。0.47.0 预览版入口仍在右侧栏。看到“正在聆听”后直接说“向下滚动”。同一个按钮变为 **停止**。语音在本机转写，复杂指令使用 DSH 的 DeepSeek Flash，文字和画面会交给模型，提交的截图会保留在本机 DSH 附件库。也可按[桌面说明](../../desktop/README.md#直连-deepseek-官方-api)在 macOS 钥匙串配置官方密钥。此时桌面语音不经过 DSH 的模型连接和附件库，普通聊天配置不变。
```

**依据 2 · 作者声明**：[plugins/dsh-skydivekit/README.md:31-31](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/README.md#L31-L31)

权限要求

```text
升级后如果仍然看到多个按钮，或启动时出现“请用 /skydive 定位”，请保存工作并按 ⌘Q 完全退出 DSH，再重新打开。首次使用需要辅助功能、屏幕录制和麦克风权限。请为 **DeepSeek Harness** 开启系统提示的权限。侧栏显示正在等待的权限，每项最多等待两分钟。点 **取消启动** 会结束本次请求，后来允许权限也不会自动开始监听。若 macOS 要求重启，请先保存工作并按 ⌘Q 退出 DSH，重新打开后再点启动。
```

**依据 3 · 源码核查**：[plugins/dsh-skydivekit/index.js:157-162](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/index.js#L157-L162)

命令

```text
  ctx.commands.register({
    name: 'skydive',
    description: 'SkydiveKit 桌面语音控制、截图定位与读屏',
    input: { hint: '桌面 启动 / 状态 / 停止，或附图定位、读屏', attachments: true },
    handler: dispatch,
  });
```

**依据 4 · 源码核查**：[plugins/dsh-skydivekit/desktop.js:137-158](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/desktop.js#L137-L158)

启动与退出

<details>
<summary>查看原文（22行）</summary>

```text
    const keychain = listen && direct;
    if (managed && !keychain && !ctx?.attachments?.saveImages) return error('DSH 附件服务未就绪。');
    if (!managed && command !== '启动') return error('请使用 /skydive 桌面 启动、状态或停止。');
    if (active) {
      if (active.stopping) return error('正在停止，请稍后再试。');
      if (active.managed !== managed || active.listen !== listen) return error('请先退出浮动栏再切换连接。');
      if (active.ready && !listen) active.pipe.write('show\n');
      if (active.permission || active.listening) return ok(active.status);
      return active.opened.promise;
    }
    lastFailure = null;
    let child;
    try { child = start(managed, listen, keychain); } catch { return error(failed); }
    const pipe = child.stdio[3];
    const run = active = { child, pipe, managed, listen, model: managed && !keychain ? modelPipe(ctx, pipe) : null, status: '正在启动…', opened: Promise.withResolvers(),
      closed: Promise.withResolvers() };
    const finish = () => {
      clearTimeout(run.timer);
      clearTimeout(run.kill);
      run.model?.cancel();
      if (active === run) {
        if (!run.stopping && listen) lastFailure = error(run.listening ? '桌面语音意外退出，请重新启动。' : failed);
```

</details>

**依据 5 · 源码核查**：[plugins/dsh-skydivekit/desktop.js:207-213](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/desktop.js#L207-L213)

聆听信号

```text
        if (line === 'listening') {
          clearTimeout(run.timer);
          run.permission = null;
          run.listening = true;
          run.status = '正在聆听';
          run.opened.resolve(ok(run.status));
          return;
```

**依据 6 · 源码核查**：[plugins/dsh-skydivekit/voice.py:27-36](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/voice.py#L27-L36)

中文转写

<details>
<summary>查看原文（10行）</summary>

```text
def recognize(model, body, prompt=None):
    import numpy as np
    samples = np.frombuffer(body, dtype="<i2").astype(np.float32) / 32768
    # Ignore short clicks and silence before invoking the recognizer.
    frames = samples[:len(samples) // 320 * 320].reshape(-1, 320)
    if np.count_nonzero(np.mean(frames ** 2, axis=1) > 0.008 ** 2) < 8:
        return ""
    segments, _ = model.transcribe(samples, language="zh", beam_size=3, initial_prompt=prompt,
                                   condition_on_previous_text=False)
    return "".join(s.text for s in segments if s.no_speech_prob < 0.65).strip()
```

</details>

**依据 7 · 源码核查**：[plugins/dsh-skydivekit/voice.py:111-113](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/voice.py#L111-L113)

本机模型

```text
        recognizer = WhisperModel(args.model, device="cpu", compute_type="int8",
                                  local_files_only=True, cpu_threads=4)
        serve(args.origin, recognizer)
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 声音在本机处理，屏幕内容也只在本机吗？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

托管且非直连路径需要附件服务。模型桥接代码保存 JPEG 附件、把引用放进消息，再交给 DeepSeek 模型流。窗口内可见资料可能进入模型，开启前应收起敏感内容并保留每次确认。结束会取消本地模型请求，已发生的动作仍应人工核查。识别出正确口令也不代表窗口和输入焦点正确。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-skydivekit/desktop.js:137-156](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/desktop.js#L137-L156)

托管条件与取消

<details>
<summary>查看原文（20行）</summary>

```text
    const keychain = listen && direct;
    if (managed && !keychain && !ctx?.attachments?.saveImages) return error('DSH 附件服务未就绪。');
    if (!managed && command !== '启动') return error('请使用 /skydive 桌面 启动、状态或停止。');
    if (active) {
      if (active.stopping) return error('正在停止，请稍后再试。');
      if (active.managed !== managed || active.listen !== listen) return error('请先退出浮动栏再切换连接。');
      if (active.ready && !listen) active.pipe.write('show\n');
      if (active.permission || active.listening) return ok(active.status);
      return active.opened.promise;
    }
    lastFailure = null;
    let child;
    try { child = start(managed, listen, keychain); } catch { return error(failed); }
    const pipe = child.stdio[3];
    const run = active = { child, pipe, managed, listen, model: managed && !keychain ? modelPipe(ctx, pipe) : null, status: '正在启动…', opened: Promise.withResolvers(),
      closed: Promise.withResolvers() };
    const finish = () => {
      clearTimeout(run.timer);
      clearTimeout(run.kill);
      run.model?.cancel();
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-skydivekit/desktop-model.js:52-61](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/desktop-model.js#L52-L61)

附件和模型流

<details>
<summary>查看原文（10行）</summary>

```text
  if (images.length < (compare ? 2 : 1) || pending) invalid();
  const refs = await ctx.attachments.saveImages(images.map(image => ({ mediaType: 'image/jpeg', data: image.bytes })));
  signal.throwIfAborted();
  if (refs.length !== images.length || refs.some(ref => !ref)) invalid();
  images.forEach((image, i) => { image.block.attachment = refs[i]; });
  const stream = ctx.llm.stream({ provider: 'deepseek-official', model: 'deepseek-flash',
    reasoningEffort: 'off', maxTokens: 2048, system: first.content, messages, tools: compare ? [] : [tool], signal });
  let finish, call;
  for await (const part of stream) {
    signal.throwIfAborted();
```

</details>

**依据 3 · 作者声明**：[plugins/dsh-skydivekit/README.md:21-25](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/README.md#L21-L25)

作者说明焦点和撤销边界

```text
跨应用填写时，先把光标放在目标输入框，可以说“打开文本编辑，记住文档里的城市名，然后切回原来的窗口，把城市名输入当前文本框”。请核对待输入的文字和光标位置，再选择“仅允许一次”。Mac 确认框会说明能核对窗口、输入框还是选区。Chrome 可按常规方式启动。若确认框提示只能检查窗口，切换同一窗口内的输入框可能无法识别。输入中途停止时，已输入的部分会保留。

在 Mac 上需要跨应用往返时，可以说“打开文本编辑，读出文档里的城市名，然后切回原来的窗口”。请在同一条指令中明确说出“切回原来的窗口”。程序只在本次任务中保留当前屏幕上起始窗口的系统引用，返回后会核对窗口身份。返回窗口不会自动还原浏览器标签页，需要时可接着说“切换到第一个标签页”。

DeepSeek 思考和逐段回答时，浮动栏会显示停止按钮。可以直接开口改指令，例如“切换到标题包含城市计划杭州的窗口，然后全选当前文档内容”。新语音触发后，本地取消旧请求并丢弃未完成的回答。已经执行的动作不会自动撤销。遇到待确认操作时，说话只能撤回申请。
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 从侧栏清空对话后，还需检查什么？

**研究主题**：效果与总成本、采用判断、贡献与相对优势、新假设与验证、缺陷与关键质疑

#### 完整回答

桌面回传的问答进入最多一百轮的独立历史，问题和回答按长度裁剪。开启保存会把已有内容写成明文 JSON，后续写入失败可能仅留内存。关闭保存删文件但保留内存，清空则保留保存偏好，均不处理独立的模型附件。相比手动切窗，语音能减少手部操作，却增加授权和模型调用成本。可将本机转写、画面发送与历史留存分开提示，比较使用者对数据去向的判断正确率。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-skydivekit/desktop.js:196-201](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/desktop.js#L196-L201)

对话记录入口

```text
      if (run.ready && listen) {
        if (run.listening && line.startsWith('dialogue ')) {
          try {
            log.record(JSON.parse(line.slice(9)));
          } catch { /* Ignore malformed dialogue without stopping voice input. */ }
          return;
```

**依据 2 · 源码核查**：[plugins/dsh-skydivekit/history.js:5-20](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/history.js#L5-L20)

限制和启动读取

<details>
<summary>查看原文（16行）</summary>

```text
const limit = 100;
function entry({question, answer, time}) {
  if (typeof question !== 'string' || !question.trim() || typeof answer !== 'string' ||
      !Number.isSafeInteger(time) || time < 0 || time > 8640000000000000) throw Error('Invalid turn');
  return { question: question.slice(0,1000), answer: answer.slice(0,3000), time };
}

// A separate, owner-only file exists only after explicit opt-in. Never copy
// model context, screenshots, credentials or arbitrary fields from the pipe.
export function createHistory(dir) {
  const file = join(dir, 'voice-history.json');
  let turns = [], saved = false, error = '', unreadable = false;
  try {
    turns = JSON.parse(readFileSync(file, 'utf8')).slice(-limit).map(entry);
    saved = true;
  } catch (err) {
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-skydivekit/history.js:26-40](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/history.js#L26-L40)

文件写入与错误

<details>
<summary>查看原文（15行）</summary>

```text
  function write(items) {
    mkdirSync(dir, { recursive:true, mode:0o700 });
    const tmp = file + '.' + randomUUID();
    try {
      writeFileSync(tmp, JSON.stringify(items), {flag:'wx', mode:0o600});
      renameSync(tmp,file);
    } finally { rmSync(tmp,{force:true}); }
  }
  function record(data) {
    turns.push(entry({...data,time:Date.now()}));
    if (turns.length > limit) turns.shift();
    if (!saved) return;
    try { write(turns); error = ''; }
    catch { error = '最新对话仅保存在内存中，请检查磁盘权限或空间。'; }
  }
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-skydivekit/history.js:44-59](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/history.js#L44-L59)

关闭保存与清空

<details>
<summary>查看原文（16行）</summary>

```text
  function change(action) {
    try {
      if (action === 'clear') {
        if (saved) write([]);
        else if (unreadable) rmSync(file,{force:true});
        unreadable = false;
        turns = [];
      } else if (action === 'save' && !unreadable) {
        write(turns);
        saved = true;
      } else if (action === 'forget' && saved) {
        rmSync(file,{force:true});
        saved = false;
      } else return snapshot();
      error = '';
    } catch { error = '历史记录未修改，请检查本机文件权限后重试。'; }
```

</details>

**依据 5 · 作者声明**：[plugins/dsh-skydivekit/README.md:11-15](https://github.com/weishuyue/SkydiveKit/blob/58350cba375755b53e9370b70bf24ffbcbc31939/plugins/dsh-skydivekit/README.md#L11-L15)

作者说明留存和费用

```text
**历史对话**　可搜索指令和回答、展开长回复、复制整轮对话。最近 100 轮默认只在内存中保留，退出 DSH 后清除。选择“保存到本机”并确认后，已有和后续记录将以明文写入 `~/Library/Application Support/SkydiveKit Desktop/voice-history.json`。每轮只记录时间、指令（最多 1000 个字符）和回复（最多 3000 个字符），不保存音频或截图。

“关闭保存”会删除本机历史文件并保留本次内存记录。“清空历史”会清除全部记录，包括搜索结果之外的内容，保留保存偏好。这两项都需要确认。清空列表不会清除当前模型上下文或 DSH 附件。

**纯语音浮动栏**　说出目标，例如“玩 2048，直到合成 512 方块”。点“暂停”停用音频和屏幕轨道，点“开始”恢复。点“关闭”或按 Esc 结束。目标执行可能连续调用 API 并产生费用。详见[持续目标、确认和暂停](../../desktop/README.md#语音浮动栏和操作确认)。
```

#### 缺口

- 未验证转写准确率和数据留存实况
  **影响**：不能推断隐私或效率收益
  **进一步探讨**：用无敏感样例核对历史与附件状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
