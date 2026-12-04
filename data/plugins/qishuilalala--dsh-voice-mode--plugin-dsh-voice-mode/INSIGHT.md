# dsh-voice-mode

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[9d25e56](https://github.com/qishuilalala/dsh-voice-mode/tree/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode)

<!-- BEGIN META -->
[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/qishuilalala/dsh-voice-mode) [![npm 30d 13,198](https://img.shields.io/static/v1?label=npm+30d&message=13%2C198&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-voice-mode) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-voice-mode)
<!-- END META -->

> **功能**：为 DSH 会话提供流式语音输入、可编辑转写、回复朗读和字幕，并支持按住说话及发声打断。

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示，插件把录音、会话草稿和回复朗读接在同一会话中。短暂停顿可暂存朗读帧，真正打断则作废旧音频并针对当前回合执行停止动作。

> **主要限制**：[Q02](#research-q02) 显示，忙时文本直发、宿主队列提交和输入框富文本回填分属不同路径。能看到草稿不等于最终发送相同内容，带附件或要求精确一次提交的工作需单独核对会话历史。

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
  - [Q01 · 重复的会话语音任务在哪一步获得额外价值？](#detail-section-11)
  - [Q02 · 麦克风分段如何成为草稿和提交，迟到文本、引用与自动发送如何处理？](#detail-section-12)
  - [Q03 · 如何令朗读让位与真正停止，并把发言限制在当前会话？](#detail-section-13)
  - [Q04 · 第一次启用依赖哪些条件，ASR、纠错和朗读分别在哪里处理？](#detail-section-14)
  - [Q05 · 如何通过小范围试用分辨误发送或错误打断，何时撤回？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常使用 DSH 口述多轮低风险任务的用户，可以在会话中形成转写草稿并直接听取回复。[Q01](#research-q01)

系统听写加人工提交可完成同样的文字问答，配合独立朗读亦可听回复。连续对话时，用户需要自行在三段动作间切换，并把当前回复与听取位置对应起来。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 麦克风口述 | 把语音转换成当前会话草稿 | 宿主识别模型可用，复杂输入需复核 |
| 逐句朗读 | 收听当前会话的模型答复 | 启用朗读且有可用合成引擎 |
| 短应答让位 | 暂停播报并保留待播帧 | 启用让位，声学条件会影响触发 |
| 打断与停播 | 停当前声音并清理待播音频 | 客户端停播和宿主确认需分别观察 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、Node.js、宿主设置和会话服务 | 是 | 加载宿主与 Web 客户端入口 | 检查声明区间和插件加载状态 |
| 麦克风权限与 Web Audio | 语音输入时 | 取样并送往当前宿主 | 按文字输入继续 |
| 本地识别模型与缓存路径 | 识别时 | 宿主流式识别 | 检查首次缓存下载、存储与防火墙设置 |
| 在线 TTS 或本地合成模型 | 开启朗读时 | 生成逐句音频 | 临时关闭朗读并以文字阅读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 加载 | 操作者按宿主 Profile 加载组合包并重启 | 进入测试会话，看见输入区麦克风和语音设置 |
| 输入 | 允许麦克风，选择持续聆听并关闭自动发送，避开强制发送快捷操作 | 草稿显示完整公开文本，核对后只点击发送按钮 |
| 听取与退出 | 先选可接受的合成路径，停播后退出语音 | 检查回复仍在会话、音频停止和录音权限释放 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 主机存储、网络下载与识别算力 | 选模式、麦克风授权、缓存预热 | 作者给出流式模型约 160 MB，选定稿时另约 228 MB，实际等待未知 |
| 持续 | 本地识别算力或线上合成与宿主模型费用 | 核对文字及会话，按需要修订 | 未读取服务价格，也未测每任务调用费用 |
| 失败恢复 | 合成切换可能重复使用请求和本地资源 | 检查状态后停语音，改用系统听写或键盘 | 无同任务恢复耗时记录 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 语音形成会话草稿 | 按会话和代次累积，识别尾部随定稿修订 | 真实口音环境准确率、复杂草稿的最终封包 |
| 会话定向回复朗读 | 当前会话、可见焦点和回合状态共同约束入队 | 外放误触发率、端到端语音时延 |
| 故障退路 | 有条件保留草稿、停播和本地合成回退 | 特定宿主下已执行动作是否真正停止 |

> **思考**：[Q02](#research-q02) 显示，忙时文本直发、宿主队列提交和输入框富文本回填分属不同路径。能看到草稿不等于最终发送相同内容，带附件或要求精确一次提交的工作需单独核对会话历史。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示，插件把录音、会话草稿和回复朗读接在同一会话中。短暂停顿可暂存朗读帧，真正打断则作废旧音频并针对当前回合执行停止动作。

宿主按会话和代次去重识别片段，客户端再按草稿版本和会话复核。朗读侧有独立音频代次以及宿主回合静音状态，便于将本地停播与宿主回合停止分别验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 显示，忙时文本直发、宿主队列提交和输入框富文本回填分属不同路径。能看到草稿不等于最终发送相同内容，带附件或要求精确一次提交的工作需单独核对会话历史。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 在独立测试会话启用持续聆听模式并关闭自动发送，口述公开文本，核对草稿后只点击发送按钮；避开强制发送快捷操作。看到误发或串会话时退出语音，回到手动输入。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主识别、会话草稿及定向朗读的工作链路；富文本提交结果、声学误判和同任务收益仍待观测。

- 已检查：作者 README、包清单、源码路径 plugin/dsh-voice-mode/package.json、plugin/dsh-voice-mode/README.md、plugin/dsh-voice-mode/cordis.patch.yml、plugin/dsh-voice-mode/src/client.tsx、plugin/dsh-voice-mode/src/asr-host.ts、plugin/dsh-voice-mode/src/index.ts、plugin/dsh-voice-mode/src/tts-queue.ts、plugin/dsh-voice-mode/src/tts-mimo.ts、plugin/dsh-voice-mode/src/settings-view.ts 及固定范围 inventory；组件：plugin/dsh-voice-mode。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：证据限固定提交的包接线、语音服务、草稿与引擎源码。作者宿主覆盖、外放质量与服务时延未独立复现。
- 下一步：用相同公开样例对比系统听写与插件，观察编辑时延、成功消息、播报与跨会话退出，并在耳机和外放下分别核对打断。

**分析版本**

- **仓库**：[qishuilalala/dsh-voice-mode](https://github.com/qishuilalala/dsh-voice-mode)
- **版本号**：0.7.52（[固定提交 9d25e56](https://github.com/qishuilalala/dsh-voice-mode/tree/9d25e56f18cf63210b5291de910ce162149f567c)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出在自动提交前展示草稿代次、目标会话及动作类型，并以宿主消息回执验证。该假设需用跨会话、引用和纠错延迟条件的实际对照检验。

用相同公开样例对比系统听写与插件，观察编辑时延、成功消息、播报与跨会话退出，并在耳机和外放下分别核对打断。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 25 | 4809 | 3758 | 813 | — |
| .js | source | 2 | 18021 | 17408 | 923 | — |
| .cjs | source | 4 | 23725 | 22558 | 1185 | — |
| .md | source | 4 | 1533 | — | — | 15800 |
| .cjs | example | 1 | 16 | 13 | 3 | — |
| .ts | source | 44 | 13435 | 9247 | 3790 | — |
| .tsx | source | 2 | 8882 | 7376 | 1430 | — |
| .mjs | test | 126 | 30912 | 25075 | 4466 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/qishuilalala/dsh-voice-mode/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/qishuilalala/dsh-voice-mode/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/qishuilalala/dsh-voice-mode/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 会话中用声音输入和听取回复时，插件如何决定哪些文本被提交、哪些会话被朗读以及音频和文本流向何处？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 重复的会话语音任务在哪一步获得额外价值？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

对已经在 DSH 中反复口述解释、提问并听取回复的用户，增量在同一会话内形成一轮完整的输入与输出。麦克风由会话界面的输入区启动，语音先进入识别和草稿路径，模型输出再沿当前会话的流进入可停播的逐句朗读。可用一项低风险任务作为验收单元，例如连续口述两条公开示例的格式修订要求，并确认两条要求都进入正确会话、各自只出现一次、回复开始可听且仍保留原文字。系统听写配合 DSH 文本输入原本就能提交同一任务，遇到复杂引用、附件和不宜外放的环境时，保留系统听写加人工发送更容易核对。本项目的额外价值是减少在输入、提交和朗读之间切换，以及在会话状态变化时处理朗读。作者列出的三种控制方式体现不同工作姿势；实际手势与提交条件见 [Q02](#research-q02)，尚无同任务计时或实际需求频率证据。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-voice-mode/package.json:81-98](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/package.json#L81-L98)

插件 manifest 声明宿主补丁和 Web 客户端，能力接入两个生命周期。

<details>
<summary>查看原文（18行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-cordis-client-runner",
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-settings-plugins"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:596-640](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L596-L640)

注册输入区域相关语音控件，使操作落在已有 DSH 会话界面。

<details>
<summary>查看原文（45行）</summary>

```text
  ctx.slots.inject('conversation.input.activity', () => {
    activity.declared = true
    activityChanged()
    const dispose = ctx.slots.register(
      {
        name: 'conversation.input.activity',
        id: 'voice-mode',
        inject: (): VoiceSlotActions => ({ bus, scope }),
      },
      ActivityMic,
    )
    return () => {
      activity.declared = false
      activityChanged()
      dispose?.()
    }
  })
  ctx.slots.inject('conversation.input.right', () =>
    ctx.slots.register(
      {
        name: 'conversation.input.right',
        id: 'voice-mode',
        order: 80,
        inject: (): VoiceSlotActions => ({ bus, scope }),
      },
      RightMic,
    ),
  )

  ctx.slots.inject('conversation.input.dock', () =>
    ctx.slots.register(
      {
        name: 'conversation.input.dock',
        id: 'voice-mode-status',
        order: 10,
        inject: (): VoiceSlotActions => ({ bus }),
      },
      VoiceStatusBar,
    ),
  )

  ctx.slots.inject('shell.overlay', () =>
    ctx.slots.register(
      {
        name: 'shell.overlay',
```

</details>

**依据 3 · 作者声明**：[plugin/dsh-voice-mode/README.md:55-66](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/README.md#L55-L66)

作者给出持续聆听、按住说话和单轮退出的操作口径。

<details>
<summary>查看原文（12行）</summary>

```text
## 操作手势与快捷键（Windows / Linux 与 macOS 对照）

| 操作场景 | Windows / Linux | macOS | 行为说明 |
| --- | --- | --- | --- |
| 进入 / 退出语音模式 | `Ctrl+Shift+V` | `⌃ Control + ⇧ Shift + V` | 应用内全局切换（注意 macOS 默认使用 `Control` 而非 `⌘ Command`）；可在设置「快捷键」中点「录制」改键或留空停用 |
| 输入框内快速切换 | `Alt+Enter` | `⌥ Option + Return` | 光标在聊天输入框内时切换语音模式，不插入换行，不占用 `Ctrl/⌘ + Enter` 发送键 |
| 持续聆听（`toggle`，默认） | 直接说话；说话中按住 `Ctrl` 立即发 | 直接说话；说话中按住 `⌃ Control` 立即发 | 停顿约 1500ms 断句进草稿、再静音约 1.2s 自动发送；说话时按住 `Ctrl` / `⌃ Control` ≥250ms 松开可立即发送 |
| 按住说话（`hold`）指针/触屏 | 按住麦克风按钮说话，松开发送 | 按住麦克风按钮说话，松开发送 | 未进入语音模式时**直接按住麦克风按钮即可开录**，松手发送并在本轮回复结束后自动退出；按住期间上滑或按 `Esc` 取消 |
| 按住说话（`hold`）键盘 | 进入后长按 `Ctrl`（≥220ms） | 进入后长按 `⌃ Control`（≥220ms） | 已进入语音模式时按住 `Ctrl` / `⌃ Control` 持续收音、松开即发；按 `Esc`、切走窗口或组合按其他键自动放弃本段 |
| 说完就关（`once`） | 说完一句自动停麦，播完自动退出 | 说完一句自动停麦，播完自动退出 | 适合单轮提问；朗读期长按麦克风或按 `Ctrl` / `⌃ Control` 打断后会恢复收音并留在语音模式 |
| 打断或停止朗读 | 开口说话 / 按住 `Ctrl` / `Esc` | 开口说话 / 按住 `⌃ Control` / `Esc` | 自动打断下开口即停；手动打断（`manual`）下朗读期按住麦克风或 `Ctrl` / `⌃ Control` 打断；按一次 `Esc` 停播，连按两次 `Esc` 退出 |
| 快捷菜单 | 右键点击麦克风按钮（或菜单键） | 右键 / 双指点按麦克风按钮 | 触屏端点击麦克风旁 `⋯` 按钮（或空闲非按住态长按 450ms），快速切换交互模式、朗读范围、字幕、状态条与自动发送，以及**重播上一句 / 上一轮** |
```

</details>

#### 缺口

- 缺少桌面和触屏用户的同任务对照
  **影响**：不能量化操作减少或需求频率
  **进一步探讨**：对同一日常口述任务记录两种流程的切换次数、人工纠错和有效提交

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 麦克风分段如何成为草稿和提交，迟到文本、引用与自动发送如何处理？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

宿主识别按会话和分段代次管理流。同代次定稿命中缓存可直接回原文本，仍在处理的定稿可沿已有任务返回；按 offset 从已消费边界切掉重叠部分，喂入宿主识别器，分批让出解码以复查释放状态。客户端把中间转写尾部替换为定稿，并把切换会话后迟到的结果按原会话暂存。标签页失焦收口和后台定稿会取消自动发送；持续聆听另设附加静默定时，到点仍会检查是否在说、是否有按键保持、是否正在播放或关闭自动发送。关闭自动发送时，固定源码明确让 hold 松手只定稿，但其他模式的强制分支仍可直接发出，作者说明中的手势文案不可代替这些分支。
 
选用宿主模型纠错时，等待期间可继续写草稿。纠错完成需重新核对周期令牌、已有提交、草稿一致和是否再次开口，避免迟到快照覆盖新文本。提交有两条路：运行中且符合条件的文本先尝试 steer，失败才回队列；队列调用宿主提交并有有界重试，依据草稿或提交阶段停止重试。识别回填遇引用或附件会跳过纯文本写回，保护非文本内容。源码不能据此推断本次发言和富文本元素在两条提交路径都同时传递，尤其是输入框看到的草稿与直接提交的文本来源不同。自动提交也未展示端到端消息幂等回执。试用应先避开附件与非预期忙态转向，检查真正落入会话历史的消息。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-voice-mode/src/asr-host.ts:597-631](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/asr-host.ts#L597-L631)

识别按代次去重并从已处理边界接收增量。

<details>
<summary>查看原文（35行）</summary>

```text
    return withSegLock(`${sessionId}\u0000${epoch}`, async () => {
      if (recognizerDisposed) return { text: '' }
      // 幂等守卫：该 epoch 已定稿（客户端对瞬时失败的 final 重试 / 定稿后迟到 partial）→
      // 返回缓存文本、不重建流。
      const finMap = finalized.get(sessionId)
      const myGen = resetGen.get(sessionId) ?? 0 // 定稿代际快照：会话 reset 时递增
      const cached = finMap?.get(epoch)
      if (cached !== undefined) return { text: cached }
      // 并发 final 守卫前置：同 epoch 已在定稿时立刻复用（避免再重建段或重复解码）。
      const existingInflight = finalizing.get(sessionId)?.get(epoch)
      if (final && existingInflight) return { text: await existingInflight }
      let sessSegs = segments.get(sessionId)
      if (!sessSegs) {
        sessSegs = new Map<number, Segment>()
        segments.set(sessionId, sessSegs)
      }
      let seg = sessSegs.get(epoch)
      if (!seg) {
        if (samples.length === 0 && final) return { text: '' }
        seg = { stream: rec.createStream(), fed: 0, vad: null, pendingEndpoint: null, lastText: '', allSamples: [], lastActivity: Date.now(), freed: false }
        sessSegs.set(epoch, seg)
      }
      seg.lastActivity = Date.now()
      // P1-4 增量上行：samples 为从 offset 开始的段内切片；只喂尚未喂过的部分
      // （兼容旧客户端 offset=0 全量上传；若 final 且无新数据，仅补尾垫）。
      let endpoint = false
      let text = ''
      // 打断根治阶段一：Silero VAD 帧级检测结果（仅非 final 时有意义，VAD 缺失时为 undefined）。
      let isSpeech: boolean | undefined
      if (offset + samples.length > seg.fed) {
        const skip = Math.max(seg.fed - offset, 0)
        const inc = samples.subarray(skip)
        if (seg.freed || recognizerDisposed) return { text: '' }
        seg.stream.acceptWaveform(rec.config.featConfig.sampleRate, inc)
        seg.fed = offset + samples.length
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:3832-3860](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L3832-L3860)

旧会话迟到结果暂存，并处理空定稿与按住模式退出。

<details>
<summary>查看原文（29行）</summary>

```text
        const actions = actionsRef.current
        const trimmed = text.trim()
        // 跨会话切换或卸载后迟到的收口定稿：绝不写进新会话输入框或触发提交，改为按原 sid 暂存。
        if (!mountedRef.current || sidRef.current !== sid) {
          if (trimmed) {
            stashSessionDraft(sid, trimmed)
            bus.setNotice(t('sessionSwitchFlushedNotice'))
          }
          return
        }
        // I17：空定稿不得进入 beginOnceWait（不会提交新回合，否则干等 30s noStart 兜底）；
        // hold 松手产生的空定稿直接清标记并短延迟退出。
        if (!trimmed) {
          if (holdReleaseExitRef.current && meta?.force) {
            clearHoldExit()
            setTimeout(() => {
              if (!holdPtrRef.current) void exitModeRef.current('manual')
            }, 300)
          }
          return
        }
        if (holdReleaseExitRef.current && meta?.force) {
          // hold 松手那一段（force；按住途中的 30s 滚段不算）：会发送 → 进 once 等待，回复结束再退
          // （不朗读也一样——立刻退会取消纠错 RTT 内的在途提交）；不发送（自动发送关）→ 没有回复可等，直接退。
          clearHoldExit()
          if (bootNow().autoSend === false) {
            setTimeout(() => {
              if (!holdPtrRef.current) void exitModeRef.current('manual')
            }, 300)
```

</details>

**依据 3 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:3865-3905](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L3865-L3905)

条件分支决定引文保护、后台禁止自动发送与强制发送。

<details>
<summary>查看原文（41行）</summary>

```text
        // Issue #15 批 3：定稿**替换** partial 尾（不是追加——追加会把刚写进草稿的
        // partial 重复计入，主会话预审定位的 double-append 风险）。草稿被提交清空时
        // 尾不匹配 → composeDraft 自愈从定稿新起。
        let nextDraft = composeDraft(draftRef.current, lastPartialRef.current, trimmed)
        lastPartialRef.current = ''
        // Issue #65：引用/附件非空时跳过定稿回填（同 onPartial 门控，防洗引用卡片）。
        if (!shouldSkipDraftWriteback(quoteRef.current, attachRef.current)) {
          try {
            // M9：删 else-if 死分支——与 if 条件字面重复，永不可达。
            if (typeof actions?.setDraft === 'function') actions.setDraft(nextDraft)
          } catch {
            try {
              actions?.setDraft?.(trimmed)
            } catch {
              // 提交失败：文字已留在草稿（Q16）
            }
          }
        }
        // 切标签页被动收口或当前页面处于后台：文字已稳妥进草稿并给出提示，绝不在后台自动发送半截句子。
        if (meta?.flushed || (typeof document !== 'undefined' && document.hidden)) {
          cancelAutoSend()
          bus.setNotice(t('tabSwitchFlushedNotice'))
          return
        }
        // 强制发送（按住 Ctrl / hold 松手）恒立即提交，绕过播放门与 autoSend 开关。
        if (meta?.force) {
          cancelAutoSend()
          // 按住说话 + 关闭自动发送：松手只定稿，不发送。
          if (bootNow().mode === 'hold' && bootNow().autoSend === false) return
          submitDraftNow(nextDraft)
          return
        }
        // hold 模式按住期间的非强制定稿（30s 滚段）：只累积进草稿，绝不自动发送（松手才发）。
        if (bootNow().mode === 'hold') return
        // AI 自聊修复：TTS 在播（bus.ui.playing）时不得自动发送非强制段——
        // 因 TTS 回声定稿后若无 gate 会经 onSegment 发出，进入 AI 回复→TTS→回声 → 自循环。
        if (bus.ui.playing) return
        // 自动提交门控：设置关闭时只留草稿，等待用户编辑/发送（once 照样走计时，到点收工）。
        if (bootNow().autoSend === false && bootNow().mode !== 'once') return
        // 累积模式：静音到点才发（期间再开口 → onState('speech') → cancelAutoSend 继续累积）。
        scheduleAutoSend()
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:3141-3204](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L3141-L3204)

比较提交重试、steer 回退和异步纠错的保护。

<details>
<summary>查看原文（64行）</summary>

```text
        doSubmit()
        let retryCount = 0
        submitTimerRef.current = setInterval(() => {
          retryCount++
          const phase = phaseRef.current
          // 已提交（草稿被清成空）/ 用户改写 / 进入提交态 → 停止重试
          if (retryCount > 3 || phase === 'submitting' || phase === 'adjudicating' || draftRef.current.trim() !== (wroteBack ? snapshot : draftSnapshot)) {
            cancelPendingSubmit()
            return
          }
          doSubmit()
        }, 500)
      }
      // Issue #15 批 2：运行中 steer 直提交。宿主 InputActions.submit 硬编码 queue
      // （语音提交恒排队，改宿主 busyEnter 也没用）→ 运行中且非命令草稿走
      // session.prompt(text,'steer') 直达；未显式失败（保守口径）才清草稿并跳过重试/submit（防双发），
      // 任何失败回退队列路径（不劣于现状）。
      const sid = sidRef.current
      if (sid && shouldSteerSubmit(runningRef.current, snapshot)) {
        void bus.steerSubmit(sid, snapshot).then((delivered) => {
          if (delivered) {
            // 用户改写守卫（与队列重试循环同口径，审查 M-1）：RPC 在途期间用户改写了
            // 草稿 → 不清（消息已直达，用户的改写留给用户）。基线按写回是否落地取
            // （审查 I2：写回失败时宿主草稿是原文而非纠错文）。
            if (draftRef.current.trim() === (wroteBack ? snapshot : draftSnapshot)) {
              try {
                actions?.setDraft?.('')
              } catch {
                // 清草稿失败不阻断——消息已直达
              }
            }
            return
          }
          submitViaQueue()
        }).catch(() => submitViaQueue()) // 审查 M-2：兜底 promise rejection（理论不可达）
        return
      }
      submitViaQueue()
    }
    // Issue #15 批 4：LLM 纠错预步（可选默认关）——发送前整条一次；命令草稿不纠错
    // （'/' 开头走宿主 adjudication）。R2 Important-2 起纠错 RTT 期间在途标记不置位
    // （partial 正常回填），放弃条件由周期令牌 + 草稿/语音态复核承担。
    if (bootNow().llmCorrect === true && !draftSnapshot.startsWith('/')) {
      // Issue #15 R2 Important-1：周期令牌。RTT（最坏 12s）内用户可再次开口 →
      // 新段定稿 → 新 submitDraftNow；旧周期 .then 若持「单布尔」会无条件
      // clear false，把新周期标记误清 → 新文本静默漏发（留草稿无提示）。
      // 计数器只增不减：旧周期 then 令牌失配即弃，不碰任何共享状态。
      const myCycle = ++correctCycleRef.current
      void correctDraft(draftSnapshot).then((finalText) => {
        // 旧周期迟到（新提交/退出/打断已 ++令牌）→ 直接弃，不清共享状态。
        if (correctCycleRef.current !== myCycle) return
        // R2 Important-2：在途标记置位点已后移至 runSubmit——RTT 内若别的提交
        // 已真正发出（submitInFlightRef=true），本周期弃（防双发）。
        if (submitInFlightRef.current) return
        // 有效性复核（审查 I1 + Issue #15 UX-I2）：纠错 RTT 内用户改写草稿/重新
        // 开口 → 放弃本次发送（文字留草稿可手动发）——不幽灵提交、不用旧
        // snapshot 覆盖用户文本。退出/打字/抢占/hardBreak 经令牌++废周期；
        // speech 态 = 用户打断后又在说话，这句留给用户说完一起发。
        if (draftRef.current.trim() !== draftSnapshot) return
        if (engineRef.current?.state === 'speech') return
        runSubmit(finalText)
      })
      return
    }
```

</details>

**依据 5 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:3208-3225](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L3208-L3225)

附加静默定时及到点时再次检查。

<details>
<summary>查看原文（18行）</summary>

```text
  /** 累积模式：断句（端点已等一个 silenceMs）后再等一个固定附加窗才发；
   *  期间再开口由 onState('speech') → cancelAutoSend 取消，继续累积。 */
  const scheduleAutoSend = (): void => {
    cancelAutoSend()
    autoSendTimerRef.current = setTimeout(() => {
      autoSendTimerRef.current = null
      const eng = engineRef.current
      // 用户仍在说话（30s 滚段后新段已开）→ 不发，文字留草稿，下一段定稿会重新调度。
      if (eng && (eng.state === 'speech' || eng.holding)) return
      // 到点前 AI 已开播 / 自动发送被关 → 不发（文字已留在草稿）。
      if (bus.ui.playing) return
      if (bootNow().autoSend === false) {
        // once + 不自动发送：说完这一段就收工，文字留在草稿里给用户改/发。
        if (bootNow().mode === 'once') void exitModeRef.current('manual')
        return
      }
      submitDraftNow()
    }, AUTO_SEND_EXTRA_MS)
```

</details>

#### 缺口

- 复杂输入下的宿主实际消息封包未运行
  **影响**：不能确认每种提交方式都保留附件与口述内容，也不能给出重复或漏发率
  **进一步探讨**：在独立无敏感会话观察引用、附件、运行中转向和切会话的消息历史及草稿

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何令朗读让位与真正停止，并把发言限制在当前会话？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主模式切换令活跃会话保持单个，进入会话前先复位该会话的识别与音频队列，并在切换时清理旧会话的回复状态。普通模型流 passthrough，内部生成有 purpose 时也直通；只有显式语音会话，或当前没有语音会话时设置为 always 的焦点会话，才能进入朗读链路。停止朗读后还记住被静音的回合，防止工具返回后的后续模型步把语音重新加进队列。短应答的让位窗口在客户端暂存少量帧，时间到后补播，显式打断则丢弃积压；帧缓存有上限，隐藏页定时和音频设备会影响时间表现。

真正打断先在客户端停音、恢复增益并取消待提交和纠错周期。客户端为活跃处理发出宿主停止及音频取消，宿主音频侧清积压并提升代次，已在途音频以代次作废。按住时可保留识别段，避免把已经上行的前半句与后半句割裂。只有相关会话正在合成且其他会话未忙，队列才调用引擎的 interrupt。即时静音在客户端先发生，即使宿主取消请求不返回也有本地 UI 效果，但宿主实际结束和外部工具副作用仍需独立核对。外放无可靠回声消除的条件下，以手动长按作对照更容易判明是用户发声还是设备自放。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-voice-mode/src/index.ts:1853-1887](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/index.ts#L1853-L1887)

预热完成后以切换代次排除陈旧进入，清理新旧语音状态。

<details>
<summary>查看原文（35行）</summary>

```text
            await asr.warmupSense()
            // I14：预热期间若发生更新的 /toggle（例如用户立即取消或切换他会话）或插件卸载，不再复活旧请求。
            const enterStale = pluginDisposed || myToggleGen !== toggleGen
            enteringToggles.delete(sessionId)
            if (enterStale) {
              respondJson(res, 200, { active: activeVoiceSession, stale: true })
              return
            }
            // B1：进入即清该会话可能残留的 host ASR 段（上次中途退出的旧 stream/旧文本），
            // 防重入后新句丢失/幽灵提交。
            asr.reset(sessionId)
            // 双重奏根治：进入即 cancel 本会话旧 TTS 回合（epoch++ 杀孤儿泵 + 清积压；
            // seq 保留递增 → client 拒绝线在重入/403 恢复后仍有效，旧帧 ≤ 线被拒）。
            queue.cancel(sessionId)
            // 全局单活：新会话进入即覆盖让出旧会话（Q11 切换会话自动让出）。
            // 让出用 cancel 而非 prune：保留 seq 递增，避免让出会话重入后 seq 归零
            // 撞上 client 残留拒绝线导致新句全被拒（静音）。
            const previous = activeVoiceSession
            activeVoiceSession = sessionId
            activeVoiceLang = normalizePromptLang(langRaw)
            // B2：记录 owner tab；新 tab 进入即接管探活归属。
            activeTabId = tabId ?? null
            if (ownerYieldTimer) {
              clearTimeout(ownerYieldTimer)
              ownerYieldTimer = null
            }
            if (previous && previous !== sessionId) {
              queue.cancel(previous)
              // 打断根治：让出旧会话时一并释放其检测 VAD（对抗审查 Important#4）。
              asr.reset(previous)
              // M4：显式复位旧会话回合状态 + 清 turnStates/turnGen 残留
              // （防 Map 增长 + 重入后首帧被去重）。
              clearTurnState(previous)
            }
            broadcast('mode', { active: activeVoiceSession, ownerTabId: activeTabId })
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-voice-mode/src/index.ts:1430-1450](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/index.ts#L1430-L1450)

限定朗读入口为主回复和有效会话。

<details>
<summary>查看原文（21行）</summary>

```text
  // --- llm/stream 无损 tap：仅活跃语音会话被观察，其余直达（验收点 7）。 ---
  ctx.on('llm/stream', (options: GenerateOptions, next): AsyncIterable<StreamChunk> => {
    const rawSessionId = options.sessionId
    // 只朗读主对话回合：compaction / session-title 等内部生成流带 purpose，
    // 若被 tap 会把「会话摘要/标题生成」播出来（官方 GenerateOptions.purpose 契约）。
    if (!config.enabled || rawSessionId === undefined || options.purpose !== undefined) return next()
    // dsh 0.1.2：sessionId 为 SessionId 品牌（Agent/Session 共用同一身份轴）。
    // 运行时是普通字符串，与 activeVoiceSession（来自 /toggle 的 sessionId）同源可比较，
    // 仅需消除品牌在 map 键/比较上的类型约束。
    const sessionId: string = rawSessionId as string
    // readAloud=always：客户端经 /focus 上报的当前可见会话，非语音模式的回复（含打字发送）也朗读；
    // 只认可见会话，后台子任务/其他会话的流不读。off：语音模式里也不朗读，但回合状态照常广播。
    // R15（Issue #15 Important-3）：语音模式会话与焦点会话是两个**不同**会话时必须二选一——
    // 两个条件各自独立成立会给两个会话各挂一个 tap，而它们在 TtsQueue 里是两个独立
    // SessionQueue（pump 按会话各自跑），即并发合成 + 同时广播 = 两个标签页叠播。
    // 故 alwaysRead 只在「当前没有语音模式会话」时生效：语音模式是显式用户动作（占用麦克风、
    // 带 barge-in 语义），优先级高于「当前可见」。
    const alwaysRead =
      vset.readAloud === 'always' && focusedSessionId === sessionId && activeVoiceSession === null
    if (activeVoiceSession !== sessionId && !alwaysRead) return next()
    const gen = (turnGen.get(sessionId) ?? 0) + 1
```

</details>

**依据 3 · 源码核查**：[plugin/dsh-voice-mode/src/index.ts:1467-1478](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/index.ts#L1467-L1478)

显示静音按回合信息解除，并有不支持回合信息时的兜底。

<details>
<summary>查看原文（12行）</summary>

```text
    const mute = readMuted.get(sessionId)
    const pos = turnOfSession.get(sessionId)
    if (mute !== undefined) {
      const atTurnBoundary = pos !== undefined && (mute.turn === null ? pos.step === 1 : pos.turn !== mute.turn)
      if (atTurnBoundary) {
        readMuted.delete(sessionId)
      } else if (pos === undefined || mute.turn === null) {
        // 回合位置不可知 → 继续压住，计数兜底解除（绝不永久化）。
        mute.streams += 1
        if (mute.streams > MUTED_STREAMS_WITHOUT_TURN) readMuted.delete(sessionId)
      }
      // 其余：同一回合的后续 step（位置可知、回合号相同、step>1）→ 保持静音，不计数。
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:1955-1987](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L1955-L1987)

短让位缓冲帧且恢复宿主排空状态。

<details>
<summary>查看原文（33行）</summary>

```text
   */
  let heldFrames: TtsChunkFrame[] = []
  let holdFlushTimer: ReturnType<typeof setTimeout> | null = null
  /** 上限：病理性积压保护（约 120 句）；超出丢最旧，与队列 overflow 口径一致。 */
  const MAX_HELD_FRAMES = 240
  const flushHeldFrames = (play: boolean): void => {
    if (holdFlushTimer !== null) {
      clearTimeout(holdFlushTimer)
      holdFlushTimer = null
    }
    const frames = heldFrames
    heldFrames = []
    if (!play) return
    // hold 期间 host 可能已发 tts-idle（队列空了，但音频还压在缓冲里）。processAudioFrame
    // 会把 drained 清成 false；补投完成后要恢复「宿主队列已空」的事实，否则 once 模式
    // 只能等 ONCE_STALL_MS 兜底才退出（用户感知为「说完不退出」）。
    const drainedBefore = ui.ttsDrained === true
    debugLog('backchannel-hold-flush', { frames: frames.length, play })
    for (const f of frames) processAudioFrame(f)
    if (drainedBefore && heldFrames.length === 0) {
      ui.ttsDrained = true
      notify()
    }
  }
  audioListeners.add((frame) => {
    if (backchannelHoldUntil && Date.now() < backchannelHoldUntil) {
      heldFrames.push(frame)
      if (heldFrames.length > MAX_HELD_FRAMES) heldFrames.shift()
      if (holdFlushTimer === null) {
        holdFlushTimer = setTimeout(() => flushHeldFrames(true), Math.max(0, backchannelHoldUntil - Date.now()) + 10)
        // 浏览器/Node 均不阻止事件循环；客户端没有 unref 语义，无需额外处理。
      }
      return
```

</details>

**依据 5 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:3492-3528](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L3492-L3528)

本地关音和异步宿主 cancel 顺序，以及按住保留 ASR 的参数。

<details>
<summary>查看原文（37行）</summary>

```text
      const hardBreak = async (): Promise<void> => {
        // 用户打断表示还要继续说：撤销这一轮的自然收尾及全部兜底计时（once 与 hold 等回复期间均支持）。
        // 必须早于 skipAudio 的同步通知；迟到/重复 tts-idle 不能重建 once 等待。
        const resumeOnce = (bootNow().mode === 'once' || bootNow().mode === 'hold') && onceRef.current !== null
        if (resumeOnce) { clearOnce(); resetIdle() }
        // 立即停播 + 恢复音量：不等待慢操作（discardSegment 最多 5s、cancel 最多 3s）。
        bus.skipAudio()
        bus.unduckAudio()
        // Issue #15 I1：打断即取消 pending 自动发送 + 清提交在途标记——否则纠错
        // RTT（最坏 12s）内打断后旧文本被发出（幽灵提交，复核三条件全过）。文字留草稿。
        cancelAutoSend()
        submitInFlightRef.current = false
        correctCycleRef.current++ // R2 I-1：打断废当前纠错周期（旧周期 then 令牌失配即弃）
        // 批 5：真打断优先——清 backchannel 让位窗口，避免 1.5s 丢帧阻塞用户新回合播放。
        bus.setBackchannelHold(0)
        // 立即取消当前回合（不等 cancelP/discardSegment）：否则其 3~5s 窗口内用户开口的
        // 新回合会被迟到的 cancelTurn 误取消（打断+说话竞态）。
        if (runningRef.current && sidRef.current) {
          bus.cancelTurn(sidRef.current!)
        }
        // 双重奏根治：cancel 立即发出（不等 discardSegment）→ host epoch++ 停推，
        // 缩短「skip 后旧回合帧继续到达」的窗口（在途旧帧由 client 拒绝线兜底丢弃）。
        const cancelP = fetch(`${location.origin}${BASE_PATH}/cancel`, {
          method: 'POST',
          headers: { 'content-type': 'application/json' },
          // hold 按压中保留 host ASR 段（松手定稿续传前半句，防吃句）。
          // reason=interrupt：host 据此可收口回合闸门（abandonTurn）——用户打断与
          // 「停止朗读」靠它区分（两者 keepAsr 都可能是 true，载荷本身区分不了）。
          body: cancelPayload({
            sessionId: sidRef.current!,
            keepAsr: engineRef.current?.holding === true,
            reason: 'interrupt',
          }),
          signal: AbortSignal.timeout(3000),
        }).catch(() => {
          // cancel 路由不可达：本地已静音
        })
```

</details>

**依据 6 · 源码核查**：[plugin/dsh-voice-mode/src/tts-queue.ts:630-646](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/tts-queue.ts#L630-L646)

队列取消条件与共享合成引擎的中断限制。

<details>
<summary>查看原文（17行）</summary>

```text
  cancel(sessionId: string): void {
    const q = this.queues.get(sessionId)
    const wasBusy = Boolean(q?.busy)
    if (q) {
      this.clearBackoff(q)
      q.epoch++
      q.pending.length = 0
    }
    // 立刻中止在途合成：本地引擎杀子进程释放 CPU（在途句已被作废；否则其
    // 满核合成会饿死主进程的 ASR 解码，打断后定稿等待可达分钟级——实测根因）。
    // 只有「本会话确实在合成」才转发 interrupt：
    // - 空闲 cancel（本会话没在合成）不该杀本地子进程，也不该误杀同引擎在途的 /preview；
    // - 他会话 busy 时要保护它们，同样不转发；
    // - 本会话在途时必须立刻中止（否则满核合成饿死 ASR 解码，打断后定稿等待可达分钟级）。
    const othersBusy = [...this.queues].some(([sid, other]) => sid !== sessionId && other.busy)
    if (wasBusy && !othersBusy) this.engine.interrupt?.()
  }
```

</details>

#### 缺口

- 未观测外放、耳机和后台标签页实测
  **影响**：回声误触发、音频重启及取消时差未知
  **进一步探讨**：记录同一句回复在不同音频设备下的停止点，并核对会话历史及工具是否真的停止

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 第一次启用依赖哪些条件，ASR、纠错和朗读分别在哪里处理？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑、工程质量与复用

#### 完整回答

包声明 Node.js 至少 18，DSH 范围从 0.1.1-rc.2 到 0.3.0-0 之前。组合包宿主需提供 Web 服务、会话和设置，浏览器需能取得麦克风。浏览器把 PCM 送给插件宿主，宿主流式识别读本地模型，首次缓存可能需要下载。若浏览器与宿主分离，局部识别含义是音频在宿主侧处理，录音仍经过二者间链路。自动发送或手动提交会进入所选 DSH 模型；可选纠错还可单独调用宿主的模型。客户端可在回环默认限制与同源检查下提交音频，修改设置另走更严格的回环路径。此处只核对代码的访问判断及数据去向。
 
逐句朗读独立选择引擎。默认 Edge 使用联网服务，本地 VITS 或 Kokoro 可改为宿主合成而仍需模型资产与适配环境。OpenAI 兼容预设会解析端点、模型和密钥，MiMo 用独立配置与凭据。设置 GET 仅返回密钥存在性的提示条件；启用在线引擎仍会传输需要合成的回复文字。代码只有在配置本地回退引擎时才建立回退工厂，远端报错进入回退期限可继续尝试本地引擎，本地依赖不可用时也会失败。作者给出缓存下载量和 Electron 使用独立 Node 的说明，不能据此确认某台机器的 CPU、时延或兼容性。成本需拆分首次缓存与配置、日常修稿和处理识别失败、以及在线模型、API 和资源投入，现金价格和操作分钟数本轮未知。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-voice-mode/package.json:22-32](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/package.json#L22-L32)

包的运行版本声明及宿主与客户端导出。

<details>
<summary>查看原文（11行）</summary>

```text
  "engines": {
    "node": ">=18.0.0",
    "dsh": ">=0.1.1-rc.2 <0.3.0-0"
  },
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
  },
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-voice-mode/src/index.ts:194-198](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/index.ts#L194-L198)

宿主服务注入。

```text
 */
type AgentCarriedContext = AssembleContext & { agent?: { id: string } }

export const inject = ['webServer', 'settings', 'sessions']

```

**依据 3 · 源码核查**：[plugin/dsh-voice-mode/src/index.ts:2144-2155](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/index.ts#L2144-L2155)

ASR 端点显式调用回环与来源检查。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'exact',
      path: `${base}/asr`,
      handler: (req: IncomingMessage, res: ServerResponse) => {
        if (denyNonLoopback(req, res)) return
        // M11（Issue #15 审查 Minor）：补跨源校验，与其它状态变更端点一致。
        // 缺它时 /asr 是唯一「只校验回环」的 POST 端点：跨站页面可用表单/ fetch
        // 打进来驱动 ASR（烧 CPU + 抢活跃会话识别结果）。同源客户端恒过——
        // sameOriginRequest 对无 Origin 的非浏览器请求放行，浏览器同源请求 host 相等。
        if (denyCrossOrigin(req, res)) return
        // 只接受同源 POST（形态同 /preview、/models/retry）：跨站 <img src> 的 GET **不带
```

</details>

**依据 4 · 源码核查**：[plugin/dsh-voice-mode/src/asr-host.ts:620-634](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/asr-host.ts#L620-L634)

宿主识别器接收 PCM 增量与本地转写段数据。

<details>
<summary>查看原文（15行）</summary>

```text
      // P1-4 增量上行：samples 为从 offset 开始的段内切片；只喂尚未喂过的部分
      // （兼容旧客户端 offset=0 全量上传；若 final 且无新数据，仅补尾垫）。
      let endpoint = false
      let text = ''
      // 打断根治阶段一：Silero VAD 帧级检测结果（仅非 final 时有意义，VAD 缺失时为 undefined）。
      let isSpeech: boolean | undefined
      if (offset + samples.length > seg.fed) {
        const skip = Math.max(seg.fed - offset, 0)
        const inc = samples.subarray(skip)
        if (seg.freed || recognizerDisposed) return { text: '' }
        seg.stream.acceptWaveform(rec.config.featConfig.sampleRate, inc)
        seg.fed = offset + samples.length
        // P4-1：累积本段全量（SenseVoice 定稿重译输入）；有界防御——异常客户端绕过
        // 前端 30s 段上限时，超 60s 不再累积（防无界内存；zipformer 流不受影响）。
        if (seg.fed <= rec.config.featConfig.sampleRate * 60) seg.allSamples.push(inc)
```

</details>

**依据 5 · 源码核查**：[plugin/dsh-voice-mode/src/index.ts:1174-1233](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/index.ts#L1174-L1233)

默认机制之外可选远端与本地引擎，且回退由配置建立。

<details>
<summary>查看原文（60行）</summary>

```text
  const makeEngine = (kind: TtsEngineKind): TtsEngine => {
    // 用 vset 而非 config：设置层覆盖过的音色/语速在构造期就正确（A3 审计 Minor）。
    if (kind === 'edge') return new EdgeTtsEngine(vset.voice, vset.rate)
    if (kind === 'mimo') {
      // A1 审计 Blocker：独立 mimoTts 配置（绝不复用 openaiTts.apiKey，避免跨厂商密钥外泄）。
      const m = config.mimoTts
      const fb = m.fallback
      return new MimoTtsEngine({
        // 设置卡片里填的 key 优先（留空则回落到配置文件 mimoTts.apiKey）；key 只在宿主侧。
        apiKey: (vset.mimoApiKey ?? '').trim() || m.apiKey,
        baseUrl: m.baseUrl,
        model: m.model,
        voice: m.voice,
        instructions: m.instructions,
        responseFormat: m.responseFormat,
        timeoutMs: m.timeoutMs,
        fallback:
          fb === 'none'
            ? undefined
            : () => {
                const engine = makeEngine(fb === 'vits' ? 'vits' : 'kokoro')
                if (m.fallbackVoice) engine.updateVoice(m.fallbackVoice, vset.rate)
                return engine
              },
      })
    }
    if (kind === 'openai') {
      const o = config.openaiTts
      const fallbackKind = o.fallback
      // 构造期只计算「预设 > 配置文件」基线音色（voice 传 ''）；设置层自定义音色由外层
      // queue.updateVoice(vset.voice, vset.rate) 统一叠加，确保清空自定义音色时能回落预设/默认而不残留旧值。
      const resolved = resolveOnlineTts(
        {
          presetId: vset.openaiPreset ?? '',
          baseUrl: vset.openaiBaseUrl ?? '',
          model: vset.openaiModel ?? '',
          apiKey: vset.openaiApiKey ?? '',
          apiKeys: (vset.openaiApiKeys ?? {}) as Record<string, string>,
          voice: '',
        },
        { baseUrl: o.baseUrl, model: o.model, voice: o.voice, apiKey: o.apiKey, apiKeys: o.apiKeys },
      )
      return new OpenAiTtsEngine({
        baseUrl: resolved.baseUrl,
        // E1 多 key：预设专属 key 优先（换服务商不必再手改单个 key）。key 始终只在宿主侧。
        apiKey: resolved.apiKey || undefined,
        model: resolved.model,
        voice: resolved.voice,
        instructions: o.instructions || undefined,
        responseFormat: o.responseFormat,
        timeoutMs: o.timeoutMs,
        fallback:
          fallbackKind === 'none'
            ? undefined
            : () => {
                const local = makeEngine(fallbackKind)
                if (o.fallbackVoice) local.updateVoice(o.fallbackVoice, vset.rate)
                return local
              },
      })
```

</details>

**依据 6 · 源码核查**：[plugin/dsh-voice-mode/src/tts-mimo.ts:215-235](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/tts-mimo.ts#L215-L235)

远端失败时带条件进入本地回退。

<details>
<summary>查看原文（21行）</summary>

```text
  async synthesizeWithMime(text: string, options: { voice?: string; rate?: number } = {}): Promise<{ buf: Buffer; mime: string }> {
    if (this.closed) throw new MimoTtsError('mimo_closed', 'remote TTS engine closed')
    const input = stripEmotionTags(text).replace(/\s+/g, ' ').trim()
    if (input === '') return { buf: Buffer.alloc(0), mime: this.lastMime }
    if (this.now() >= this.downUntil) {
      try {
        const res = await this.remote(input, options)
        this.lastError = undefined
        return res
      } catch (e) {
        if (this.closed) throw new MimoTtsError('mimo_closed', 'remote TTS engine closed')
        if ((e as Error).name === 'AbortError' && !(e instanceof MimoTtsError)) throw e
        const err = e instanceof MimoTtsError ? e : new MimoTtsError('mimo_unreachable', String(e))
        this.lastError = err
        this.downUntil = this.now() + this.cooldownMs
        if (!this.options.fallback) throw err
        console.warn(`[dsh-voice-mode] remote TTS failed, using the local fallback for ${this.cooldownMs} ms: ${redactSecrets(err)}`)
      }
    }
    if (this.closed) throw new MimoTtsError('mimo_closed', 'remote TTS engine closed')
    return this.viaFallback(text, options)
```

</details>

**依据 7 · 源码核查**：[plugin/dsh-voice-mode/src/settings-view.ts:151-166](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/settings-view.ts#L151-L166)

设置响应对密钥呈现存在性和来源状态。

<details>
<summary>查看原文（16行）</summary>

```text
export function buildSettingsGetView<T extends object>(
  vset: T,
  config: KeyFileConfig,
): { value: T & Record<SecretSettingKey, string>; keys: SecretPresence; keysFromConfig: SecretPresence } {
  const cfgKey = hasSecret(config.openaiTts?.apiKey)
  const cfgMimo = hasSecret(config.mimoTts?.apiKey)
  const presetKeys = buildPresetKeyPresence((vset as Record<string, unknown>).openaiApiKeys, config.openaiTts?.apiKeys)
  return publicSettingsView(
    vset,
    {
      openaiApiKey: hasSecret((vset as Record<string, unknown>).openaiApiKey, config.openaiTts?.apiKey),
      mimoApiKey: hasSecret((vset as Record<string, unknown>).mimoApiKey, config.mimoTts?.apiKey),
      openaiApiKeys: presetKeys.presence,
    },
    { openaiApiKey: cfgKey, mimoApiKey: cfgMimo, openaiApiKeys: presetKeys.fromConfig },
  )
```

</details>

**依据 8 · 作者声明**：[plugin/dsh-voice-mode/README.md:32-51](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/README.md#L32-L51)

作者声明浏览器能力、首次模型缓存及大致下载量。

<details>
<summary>查看原文（20行）</summary>

````text
## 安装与快速开始

**环境要求**：DeepSeek Harness `>=0.1.1-rc.2 <0.3.0-0`（已实测覆盖 `0.1.1-rc.2` 至 `0.2.3-alpha.3` 的客户端注入锚点、双端类型检查与隔离运行态冒烟），Node.js `>=18.0.0`，支持 `getUserMedia` 与 Web Audio 的现代浏览器（Chrome / Edge / Firefox / Safari 16+）或 DSH 官方桌面客户端。

```sh
# 方式一：从 npm 安装（推荐；按实际环境替换 web 等 profile 名称）
dsh plugin --profile web add dsh-voice-mode

# 未全局安装 dsh CLI 时等价写法：
npx -y @deepseek-ai/dsh plugin --profile web add dsh-voice-mode

# 方式二：源码构建安装（使用 Node.js 22.18+ 的 22.x 版本与 pnpm 11）
git clone https://github.com/qishuilalala/dsh-voice-mode.git
cd dsh-voice-mode/plugin/dsh-voice-mode
pnpm install --frozen-lockfile
pnpm run build
dsh plugin --profile web add .
```

组合包插件安装或升级后需**重启 DSH 宿主进程**生效。首次进入语音模式时会自动按需下载本地识别模型（约 160MB 流式模型 + 可选约 228MB SenseVoice 定稿模型，支持 `.part` 断点续传，状态条实时显示下载进度；中国大陆网络可在设置中将模型镜像填为 `https://hf-mirror.com`，也可提前在包目录执行 `npm run prefetch` 预热缓存）。
````

</details>

#### 缺口

- 语音端点、模型和运行时没有同版本联网与离线对照
  **影响**：无法量化各提供方成本或保证组合环境能正常运行
  **进一步探讨**：在本地受控 DSH 环境分别核对录音数据去向、断网回退、可读输出及支出

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何通过小范围试用分辨误发送或错误打断，何时撤回？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先让已有 DSH 与可用麦克风的目标用户在一个新建测试会话中试做两次公开信息问答。用相同样例同系统听写和手动朗读比较。第一次关闭自动发送且使用持续聆听，口述、停顿、修改后目视确认再发送，核对最终文本与历史只有一条；第二次用低风险长回复，比较短应答让位、显式中断后余句是否消失、切走会话时原段文本去处。若出现未经核对的上屏消息、不同会话的回复或本地停音后宿主继续执行不可接受的动作，应关闭语音模式并恢复人工提交，涉及含密文字时先确认朗读服务和宿主配置。不以关闭麦克风作为判断宿主停止的依据。

一种可检验但尚未实现的扩展，是在自动提交前展示会话身份、待发草稿代次和将采取的提交方式，只有对应代次仍有效时允许提交。它将已有的内部草稿复核变成用户可观察的提交边界，并补充宿主侧可核对的消息回执。若该提示相对当前草稿与计时没有减少重复、串会话或意外自动发送，或持续加重免手操作，则没有理由保留。优先用带引用、切标签、短纠错延迟的测试用例观察误发送次数，再分耳机/外放核对打断准确性。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:3180-3204](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L3180-L3204)

已有纠错与提交代际检查提供显示待提交快照的参照。

<details>
<summary>查看原文（25行）</summary>

```text
    // Issue #15 批 4：LLM 纠错预步（可选默认关）——发送前整条一次；命令草稿不纠错
    // （'/' 开头走宿主 adjudication）。R2 Important-2 起纠错 RTT 期间在途标记不置位
    // （partial 正常回填），放弃条件由周期令牌 + 草稿/语音态复核承担。
    if (bootNow().llmCorrect === true && !draftSnapshot.startsWith('/')) {
      // Issue #15 R2 Important-1：周期令牌。RTT（最坏 12s）内用户可再次开口 →
      // 新段定稿 → 新 submitDraftNow；旧周期 .then 若持「单布尔」会无条件
      // clear false，把新周期标记误清 → 新文本静默漏发（留草稿无提示）。
      // 计数器只增不减：旧周期 then 令牌失配即弃，不碰任何共享状态。
      const myCycle = ++correctCycleRef.current
      void correctDraft(draftSnapshot).then((finalText) => {
        // 旧周期迟到（新提交/退出/打断已 ++令牌）→ 直接弃，不清共享状态。
        if (correctCycleRef.current !== myCycle) return
        // R2 Important-2：在途标记置位点已后移至 runSubmit——RTT 内若别的提交
        // 已真正发出（submitInFlightRef=true），本周期弃（防双发）。
        if (submitInFlightRef.current) return
        // 有效性复核（审查 I1 + Issue #15 UX-I2）：纠错 RTT 内用户改写草稿/重新
        // 开口 → 放弃本次发送（文字留草稿可手动发）——不幽灵提交、不用旧
        // snapshot 覆盖用户文本。退出/打字/抢占/hardBreak 经令牌++废周期；
        // speech 态 = 用户打断后又在说话，这句留给用户说完一起发。
        if (draftRef.current.trim() !== draftSnapshot) return
        if (engineRef.current?.state === 'speech') return
        runSubmit(finalText)
      })
      return
    }
```

</details>

**依据 2 · 源码核查**：[plugin/dsh-voice-mode/src/client.tsx:3832-3841](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/src/client.tsx#L3832-L3841)

测试切会话可观察旧段留存行为。

<details>
<summary>查看原文（10行）</summary>

```text
        const actions = actionsRef.current
        const trimmed = text.trim()
        // 跨会话切换或卸载后迟到的收口定稿：绝不写进新会话输入框或触发提交，改为按原 sid 暂存。
        if (!mountedRef.current || sidRef.current !== sid) {
          if (trimmed) {
            stashSessionDraft(sid, trimmed)
            bus.setNotice(t('sessionSwitchFlushedNotice'))
          }
          return
        }
```

</details>

**依据 3 · 作者声明**：[plugin/dsh-voice-mode/README.md:57-66](https://github.com/qishuilalala/dsh-voice-mode/blob/9d25e56f18cf63210b5291de910ce162149f567c/plugin/dsh-voice-mode/README.md#L57-L66)

原作者的交互与退出动作可用于设计最小对照。

<details>
<summary>查看原文（10行）</summary>

```text
| 操作场景 | Windows / Linux | macOS | 行为说明 |
| --- | --- | --- | --- |
| 进入 / 退出语音模式 | `Ctrl+Shift+V` | `⌃ Control + ⇧ Shift + V` | 应用内全局切换（注意 macOS 默认使用 `Control` 而非 `⌘ Command`）；可在设置「快捷键」中点「录制」改键或留空停用 |
| 输入框内快速切换 | `Alt+Enter` | `⌥ Option + Return` | 光标在聊天输入框内时切换语音模式，不插入换行，不占用 `Ctrl/⌘ + Enter` 发送键 |
| 持续聆听（`toggle`，默认） | 直接说话；说话中按住 `Ctrl` 立即发 | 直接说话；说话中按住 `⌃ Control` 立即发 | 停顿约 1500ms 断句进草稿、再静音约 1.2s 自动发送；说话时按住 `Ctrl` / `⌃ Control` ≥250ms 松开可立即发送 |
| 按住说话（`hold`）指针/触屏 | 按住麦克风按钮说话，松开发送 | 按住麦克风按钮说话，松开发送 | 未进入语音模式时**直接按住麦克风按钮即可开录**，松手发送并在本轮回复结束后自动退出；按住期间上滑或按 `Esc` 取消 |
| 按住说话（`hold`）键盘 | 进入后长按 `Ctrl`（≥220ms） | 进入后长按 `⌃ Control`（≥220ms） | 已进入语音模式时按住 `Ctrl` / `⌃ Control` 持续收音、松开即发；按 `Esc`、切走窗口或组合按其他键自动放弃本段 |
| 说完就关（`once`） | 说完一句自动停麦，播完自动退出 | 说完一句自动停麦，播完自动退出 | 适合单轮提问；朗读期长按麦克风或按 `Ctrl` / `⌃ Control` 打断后会恢复收音并留在语音模式 |
| 打断或停止朗读 | 开口说话 / 按住 `Ctrl` / `Esc` | 开口说话 / 按住 `⌃ Control` / `Esc` | 自动打断下开口即停；手动打断（`manual`）下朗读期按住麦克风或 `Ctrl` / `⌃ Control` 打断；按一次 `Esc` 停播，连按两次 `Esc` 退出 |
| 快捷菜单 | 右键点击麦克风按钮（或菜单键） | 右键 / 双指点按麦克风按钮 | 触屏端点击麦克风旁 `⋯` 按钮（或空闲非按住态长按 450ms），快速切换交互模式、朗读范围、字幕、状态条与自动发送，以及**重播上一句 / 上一轮** |
```

</details>

#### 缺口

- 缺少对照试用数据
  **影响**：只能给出受控试用条件，无法认定长期采用收益
  **进一步探讨**：按相同任务记录成功消息、误发、停播、退出时间和人工复核次数

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
