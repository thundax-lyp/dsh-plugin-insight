# EduWork 编辑消息

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[112117d](https://github.com/ECNU/EduWork/tree/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit)

<!-- BEGIN META -->
[![GitHub ★ 485](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=485&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ECNU/EduWork) [![npm 30d 473](https://img.shields.io/static/v1?label=npm+30d&message=473&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-message-edit) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eduwork/dsh-message-edit)
<!-- END META -->

> **功能**：在 DSH 中编辑并重发已发送消息，通过原生会话分叉接续，并把旧会话移入归档。

> **亮点**：把分叉切点、附件重暂存与归档接在原消息的编辑入口，且旧历史仍可查。[Q01](#research-q01)

> **主要限制**：连接中断时分支可能已执行，旧轮次的文件或外部修改仍存在。应查看真实新分支和旧工具状态再决定是否继续。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 改正已经发出的需求时，如何更正聊天历史而保留旧会话？](#detail-section-11)
  - [Q02 · 附件与连接故障如何影响重发和旧会话，能否盲目再发？](#detail-section-12)
  - [Q03 · 什么情况下它比手工开新会话更划算，又如何避免旧动作被执行两次？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合需要更正刚发出的任务说明，并从指定回合前缀继续的 DSH 用户。

人工选择分叉点，复制新内容和附件到新会话，手动调整视图与归档。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分叉重发 | 更正已发的任务输入 | 需空闲宿主并具备权限 |
| 附件重暂存 | 让旧附件可进入新分叉 | 两侧会话与源引用须有访问权限 |
| 归档旧会话 | 保留旧历史又减少侧栏混淆 | 归档失败不会撤销重发 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话、UI 与分叉能力 | 是 | 接入原消息并发出新轮 | 不能显示按钮或重发 |
| 附件读写服务 | 携带附件时 | 转换为分叉的上传回执 | 缺失会阻止发送 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 编辑 | 用户选择未运行的原消息 | 核对文字、附件与引用 |
| 重发 | 插件分叉并尝试提交 | 核对新分支及实际发送 |
| 退出 | 用户查侧栏与归档 | 断线不盲目再发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 可能需匹配宿主模块 | 检查权限和测试会话 | 搭建耗时未知 |
| 持续使用 | 新会话及新模型回合 | 检查交接和归档 | 未核实实际账单 |
| 失败恢复 | 附件与额外分支可能留存 | 查状态后再清理 | 完整清理未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话更正 | 切点分叉及后置归档 | 真实宿主断线恢复 |
| 引用附件 | 同一宿主重新登记回执 | 不同附件来源的可用率 |

> **思考**：连接中断时分支可能已执行，旧轮次的文件或外部修改仍存在。应查看真实新分支和旧工具状态再决定是否继续。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把分叉切点、附件重暂存与归档接在原消息的编辑入口，且旧历史仍可查。[Q01](#research-q01)

区分明确拒绝和连接未知，保留人工判定空间。旧会话归档放在发送成功后，以免发送失败时两边均不可见。

<a id="detail-section-5"></a>

### 1.4 主要限制

连接中断时分支可能已执行，旧轮次的文件或外部修改仍存在。应查看真实新分支和旧工具状态再决定是否继续。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在无外部副作用的会话试用。原会话工具已修改环境时先手工查看，断线时核对分支实际状态。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持原生分叉与失败分流，未证实跨运行时兼容、断线后恢复或总成本。

- 已检查：作者 README、包清单、源码路径 packages/dsh-message-edit/package.json、packages/dsh-message-edit/cordis.patch.yml、packages/dsh-message-edit/scripts/build.mjs、packages/dsh-message-edit/src/index.js、packages/dsh-message-edit/src/client/fork-boundary.js、packages/dsh-message-edit/src/client/index.jsx 及固定范围 inventory；组件：packages/dsh-message-edit。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查事件切点、客户端发送和宿主附件路由。未安装或重现实验。
- 下一步：在只读测试会话覆盖无附件、有附件、断线和旧轮仍在生成，逐次检查会话与动作。

**分析版本**

- **仓库**：[ECNU/EduWork](https://github.com/ECNU/EduWork)
- **版本号**：0.1.0（[固定提交 112117d](https://github.com/ECNU/EduWork/tree/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

重发确认时显示切点与能确认的旧轮外部动作，可能减少把会话改变误认作环境回滚的情况。[Q03](#research-q03)

在只读测试会话覆盖无附件、有附件、断线和旧轮仍在生成，逐次检查会话与动作。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 162 | — | — | 2759 |
| .mjs | source | 2 | 368 | 320 | 34 | — |
| .js | source | 6 | 411 | 273 | 99 | — |
| .jsx | source | 3 | 619 | 506 | 84 | — |
| .mjs | test | 4 | 185 | 158 | 6 | — |

</details>

**活跃度**

[![Issue 未关闭 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=29&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 31](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=31&color=737b86&logo=github)](https://github.com/ECNU/EduWork/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)

暂未获取：近30天关闭。

统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：编辑已发送消息如何用原生分叉实现可恢复重发，原对话与真实副作用分别怎样处理？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 改正已经发出的需求时，如何更正聊天历史而保留旧会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合发现用户消息里给错条件、想从该轮重来的人。手工分叉要找历史切点、重新录入附件和文字并处理旧会话。插件在前一轮结束后保留适当的非回合事件，遇到排队输入或目标轮之前停止，分叉完成后、清理继承的排队输入及重发之前，先尝试恢复发生在切点以后的用户手工标题。重命名失败会进入发送前失败分支。切点之前的标题按原生前缀继承，切点以后的自动标题留给宿主重新生成。发送成功后才迁移仍适用的编辑草稿，尽力保留置顶、切换当前视图和归档旧会话。旧历史仍可查看。任务合格的判断是新分叉从正确前缀继续、旧会话可恢复，并且模型真的接收了新文字。旧工具对磁盘或外部系统的改变独立存在。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-message-edit/README.md:5-22](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/README.md#L5-L22)

作者说明分叉代替重写和运行中的编辑限制。

<details>
<summary>查看原文（18行）</summary>

```text
`@eduwork/dsh-message-edit` 让用户修改已经发出的消息，再从这条消息重新发送。用法和 Codex App 的“编辑消息”一样：改完发送后，对话从这条消息起换成新的内容，后面的旧消息和回复不再显示。

DSH 的会话记录只能追加，不能原地修改，所以插件用 DSH 原生的分叉实现：从这条消息之前分出一个新对话，把改过的消息作为新对话的下一轮发出，再让新对话接替原对话。原对话不做任何改动，移进归档，随时可以恢复。插件不修改 DSH 的 Runtime 或界面 bundle。

## 使用

在用户消息下方的按钮行，复制按钮旁边多了一个铅笔按钮。点击后，消息气泡换成编辑框：

- 文字可以直接修改。Enter 发送，Shift+Enter 换行，Esc 取消。输入法正在选词时，Enter 和 Esc 交给输入法。
- 原消息带的图片和文件列在编辑框上方，可以逐个移除。也可以选择、粘贴或拖入新的文件和图片：它们先上传到当前对话，和原生输入框一样先校验，校验失败时还没有创建新对话。文字、附件都删空时不能发送。
- 消息里引用的其他对话（`@对话`）会保留，编辑框下方显示“引用会话 · …”，和发出的消息一致。改动、删除或覆盖了引用文字时，这个引用就去掉；拿不准的情况一律去掉，不会留下用户已经删掉的引用。
- 发送后，新对话接替原对话：用户自己改过的标题会带过去，置顶的对话仍然置顶，正在看原对话的会跳到新对话，原对话移进归档。

几种情况的处理：

- 对话生成中，铅笔不可点，已经打开的编辑框也不能发送；生成结束或停止后再编辑、发送。
- 回复生成中插入的消息（插话）不能单独编辑：它是在一轮进行到一半时加入的，那时可能已经执行了工具，没法从中间重来。插话下方显示一个不可点的铅笔，提示去编辑这一轮开头的消息；编辑开头那条消息时，编辑框会提示“这一轮还有 N 条插话，发送后会一起替换”。
- 同一个对话可以同时打开多条消息的编辑框。一条发出后，新对话里仍有的消息，它的草稿（包括还在上传的附件）跟着搬过去；新对话里已经没有的消息，草稿关闭。同一个对话一次只能发一条编辑，其余编辑框提示等待。
```

</details>

**依据 2 · 源码核查**：[packages/dsh-message-edit/src/client/fork-boundary.js:1-17](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/fork-boundary.js#L1-L17)

计算包含旧轮前缀且跳过排队输入的分叉点。

<details>
<summary>查看原文（17行）</summary>

```text
/**
 * Choose the inclusive fork cut for a Turn: the previous Turn's end plus the
 * standalone events after it, stopping before queued input or the Turn itself.
 * This is the host's own rule for an omitted fork boundary, applied to an
 * earlier Turn, so the branch inherits neither the edited message nor its
 * queue entry.
 */
export function forkBoundary(events, turnStart) {
  const before = events.filter(event => event.seq < turnStart)
  let boundary = before.findLast(event => event.type === 'turn/end')?.seq ?? -1
  for (const event of before) {
    if (event.seq <= boundary) continue
    if (event.type === 'turn/start' || event.type === 'agent/inbox/spliced' || event.type === 'user/message' && event.surfaceOp === 'append') break
    boundary = event.seq
  }
  return boundary
}
```

</details>

**依据 3 · 源码核查**：[packages/dsh-message-edit/src/client/index.jsx:185-218](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/index.jsx#L185-L218)

按前缀分叉，先恢复切点之后的手工标题，再清理排队与组装提交。自动标题留给宿主重新生成。

<details>
<summary>查看原文（34行）</summary>

```text
    // is archived, unchanged and recoverable from the archive.
    async function resend({ sessionId, turnStart, previousEnd, kept, added, text, mentions }) {
      // Every attachment is a stored reference by now: the message's own, or
      // one the edit uploaded to this Session. Like the native composer, the
      // message carries its attachments first and the text after them.
      const attachments = [...kept, ...added.map(item => ({ type: item.kind, attachment: item.upload.ref }))]
      let childId
      let userTitle
      try {
        // Hold the source throughout: the user may leave it meanwhile.
        await using(sessionId, async source => {
          const events = await historyFrom(source, previousEnd ?? 0)
          const atSeq = forkBoundary(events, turnStart)
          if (atSeq < 0) throw failure('historyFailed')
          // The branch inherits every title set before the cut. A title the user
          // set after it is carried over; a generated one is left to regenerate,
          // since renaming would pin it and stop automatic titles.
          const title = events.findLast(event => event.type === 'session/title')
          if (title?.seq > atSeq && title.data.source.kind === 'user') userTitle = title.data.title
          // `onCreated` names the child before the title rename that may still fail.
          await surface.sessions.fork({ sessionId, atSeq, increaseTitle: false, onCreated: id => { childId = id } })
          await using(childId, async child => {
            if (userTitle !== undefined) await unwrap(child.rename(userTitle))
            // Input queued while an earlier Turn ran is part of the inherited prefix;
            // the edited message replaces it, so drop it before anything wakes the
            // branch. Removal alone does not start a Turn.
            const inbox = child.projections.get('inbox')
            for (const item of [...inbox?.['next-turn'] ?? [], ...inbox?.['next-step'] ?? []]) await unwrap(child.updateQueue(item.id, { kind: 'remove' }))
            const receipts = attachments.length === 0 ? [] : await unwrap(surface.remote.eduworkMessageEdit.stageAttachments(sessionId, childId, attachments))
            const content = receipts.map(receiptId => ({ type: 'file', receiptId }))
            if (text.trim() !== '') content.push({ type: 'text', text: restoreMentions(text, mentions) })
            // A Turn the source started since Send was pressed would keep running
            // beside its replacement.
            if (source.getSnapshot().running) throw failure('runningHold')
```

</details>

**依据 4 · 源码核查**：[packages/dsh-message-edit/src/client/index.jsx:247-263](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/index.jsx#L247-L263)

成功后才迁移草稿、切换并尽力归档旧会话。

<details>
<summary>查看原文（17行）</summary>

```text
      const stopFollowing = view.subscribe(follow)
      try {
        if (surface.workspaces.list.getSnapshot().pinnedSessionIds.includes(sessionId)) await surface.uiWorkspace.pinSession(childId).catch(() => {})
        drafts.moveSession(sessionId, childId, turnStart)
        if (asked) {
          asked = false
          // Leave the original only once it has finished opening: a Session
          // left before it renders is dropped mid-opening.
          await using(sessionId, () => {}).catch(() => {})
          surface.uiWorkspace.openSession(childId)
        }
        await surface.uiWorkspace.archiveSession(sessionId).catch(() => {})
      } finally {
        stopFollowing()
      }
      // Opened while being archived: the original is gone, so show its replacement.
      if (asked) surface.uiWorkspace.openSession(childId)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 附件与连接故障如何影响重发和旧会话，能否盲目再发？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

客户端先完成新图片和文件上传，再发起分叉。保留的附件在宿主内从存储重新入新会话文件上传服务，客户端使用新回执；远程操作声明同时检查来源和目标会话。旧附件不存在或读取被拒收可能使整次编辑失败。已知发送被拒的空子会话会尝试归档；连接丢失时发送可能已发生，界面保留分支线索，要求用户核对侧栏，不应自动再发。旧会话运行时会在提交前止住。即使成功，归档或置顶失败也不会反向撤销新消息，因此可能同时看到两条会话。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-message-edit/README.md:11-21](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/README.md#L11-L21)

上传、进行中和插话边界为作者说明。

<details>
<summary>查看原文（11行）</summary>

```text
在用户消息下方的按钮行，复制按钮旁边多了一个铅笔按钮。点击后，消息气泡换成编辑框：

- 文字可以直接修改。Enter 发送，Shift+Enter 换行，Esc 取消。输入法正在选词时，Enter 和 Esc 交给输入法。
- 原消息带的图片和文件列在编辑框上方，可以逐个移除。也可以选择、粘贴或拖入新的文件和图片：它们先上传到当前对话，和原生输入框一样先校验，校验失败时还没有创建新对话。文字、附件都删空时不能发送。
- 消息里引用的其他对话（`@对话`）会保留，编辑框下方显示“引用会话 · …”，和发出的消息一致。改动、删除或覆盖了引用文字时，这个引用就去掉；拿不准的情况一律去掉，不会留下用户已经删掉的引用。
- 发送后，新对话接替原对话：用户自己改过的标题会带过去，置顶的对话仍然置顶，正在看原对话的会跳到新对话，原对话移进归档。

几种情况的处理：

- 对话生成中，铅笔不可点，已经打开的编辑框也不能发送；生成结束或停止后再编辑、发送。
- 回复生成中插入的消息（插话）不能单独编辑：它是在一轮进行到一半时加入的，那时可能已经执行了工具，没法从中间重来。插话下方显示一个不可点的铅笔，提示去编辑这一轮开头的消息；编辑开头那条消息时，编辑框会提示“这一轮还有 N 条插话，发送后会一起替换”。
```

</details>

**依据 2 · 源码核查**：[packages/dsh-message-edit/src/index.js:13-46](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/index.js#L13-L46)

重暂存走宿主附件服务，远程声明绑定两个会话资源。

<details>
<summary>查看原文（34行）</summary>

```text
export default class MessageEditService extends TypertRemoteService {
  static inject = ['attachments', 'fileUploads']

  constructor(ctx) {
    super(ctx, 'eduworkMessageEdit')
  }

  /** `sourceSessionId` names the conversation the attachments come from; `sessionId` the branch. */
  async stageAttachments(sourceSessionId, sessionId, attachments) {
    const { attachments: store, fileUploads } = this.ctx
    const receipts = []
    try {
      for (const { type, attachment } of attachments) {
        const staged = type === 'file'
          ? await fileUploads.uploadStream({ sessionId, name: attachment.name, data: store.readFileStream(attachment) })
          : await fileUploads.uploadImageStream({
            sessionId, mediaType: attachment.mediaType, name: attachment.name,
            data: [(await store.readImage(attachment)).data],
          })
        receipts.push(staged.receiptId)
      }
    } catch (error) {
      // Reading an image happens out here, not inside the upload service, so
      // its storage failure needs the same Remote shape the service gives.
      if (!store.isAttachmentError(error)) throw error
      throw new RemoteError('session/attachment-invalid', error.message, { reason: error.code })
    }
    return receipts
  }
}

// Plain JavaScript has no decorator syntax: apply it by hand, marking the prototype once.
Remote({ name: 'stageAttachments', resources: { session: (sourceSessionId, sessionId) => [sourceSessionId, sessionId] } })(
  MessageEditService.prototype.stageAttachments,
```

</details>

**依据 3 · 源码核查**：[packages/dsh-message-edit/src/client/index.jsx:215-237](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/index.jsx#L215-L237)

发送前检查旧会话，拒绝与无法确认有不同保留策略。

<details>
<summary>查看原文（23行）</summary>

```text
            if (text.trim() !== '') content.push({ type: 'text', text: restoreMentions(text, mentions) })
            // A Turn the source started since Send was pressed would keep running
            // beside its replacement.
            if (source.getSnapshot().running) throw failure('runningHold')
            // Only a Host reply proves the prompt was refused; a throw or a lost
            // connection leaves it unknown, and that branch may already be running.
            const result = await child.prompt(content, 'queue').catch(() => ({ ok: false, error: { code: 'connection/unknown' } }))
            if (!result.ok) throw result.error.code.startsWith('connection/') ? failure('unconfirmed', { branch: childId }) : refusal(result.error)
          })
        })
      } catch (cause) {
        childId ??= strandedChild(cause)
        const error = cause instanceof Error ? cause : new Error(String(cause))
        // A refused send leaves the branch holding only copied history: archive
        // it rather than leave an empty conversation behind, and say so if that
        // fails too.
        if (childId !== undefined && error.branch === undefined) await surface.uiWorkspace.archiveSession(childId).catch(() => { error.branch = childId })
        throw error
      }
      // Whoever opens the original until it is archived lands on its
      // replacement instead: archiving clears the selection, which would leave
      // them on an empty page. The send already succeeded, so a failed pin or
      // archive only leaves the original listed.
```

</details>

**依据 4 · 源码核查**：[packages/dsh-message-edit/src/client/index.jsx:247-263](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/index.jsx#L247-L263)

归档和置顶错误是成功后的单独边界。

<details>
<summary>查看原文（17行）</summary>

```text
      const stopFollowing = view.subscribe(follow)
      try {
        if (surface.workspaces.list.getSnapshot().pinnedSessionIds.includes(sessionId)) await surface.uiWorkspace.pinSession(childId).catch(() => {})
        drafts.moveSession(sessionId, childId, turnStart)
        if (asked) {
          asked = false
          // Leave the original only once it has finished opening: a Session
          // left before it renders is dropped mid-opening.
          await using(sessionId, () => {}).catch(() => {})
          surface.uiWorkspace.openSession(childId)
        }
        await surface.uiWorkspace.archiveSession(sessionId).catch(() => {})
      } finally {
        stopFollowing()
      }
      // Opened while being archived: the original is gone, so show its replacement.
      if (asked) surface.uiWorkspace.openSession(childId)
```

</details>

#### 缺口

- 未核对真实宿主上断线时新回合与临时附件的完整生命周期。
  **影响**：不能宣称重试幂等或自动清理所有中间内容。
  **进一步探讨**：在测试会话辨认侧栏分支、实际原生回合和附件残留。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么情况下它比手工开新会话更划算，又如何避免旧动作被执行两次？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

频繁更正带附件的独立对话时，分叉、重暂存附件和归档合在一个界面，减少反复打开记录。测试可用一轮只读合成任务，检查两条会话的继承前缀、附件、结果以及归档状态。任何旧轮次已经修改文件或外部状态时，先核对执行结果再决定是否重发，插件不会撤销这些动作。可检验设计是重发前同时列出切点和旧回合已发生的外部影响，比较是否减少误认为回滚的人数。若工具副作用无法可靠识别，继续人工确认，避免自动给出可回滚保证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-message-edit/src/client/index.jsx:13-18](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/index.jsx#L13-L18)

界面提示已做的文件操作不会撤销。

```text
    cancel: '取消', send: '发送', attach: '添加文件或图片',
    remove: '移除 {name}', retry: '重试上传 {name}', image: '图片', file: '文件',
    hint: '发送后用改过的对话替换当前对话，原对话移入归档；已做的文件修改不会撤销',
    uploading: '上传中…', uploadFailed: '上传失败，点击重试',
    uploadingHold: '附件还在上传，上传完成后才能发送',
    othersSending: '这个对话里另一条编辑正在发送，发送完成后再发',
```

**依据 2 · 源码核查**：[packages/dsh-message-edit/src/client/index.jsx:218-237](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/index.jsx#L218-L237)

连接异常需核对新分支，避免重复发送。

<details>
<summary>查看原文（20行）</summary>

```text
            if (source.getSnapshot().running) throw failure('runningHold')
            // Only a Host reply proves the prompt was refused; a throw or a lost
            // connection leaves it unknown, and that branch may already be running.
            const result = await child.prompt(content, 'queue').catch(() => ({ ok: false, error: { code: 'connection/unknown' } }))
            if (!result.ok) throw result.error.code.startsWith('connection/') ? failure('unconfirmed', { branch: childId }) : refusal(result.error)
          })
        })
      } catch (cause) {
        childId ??= strandedChild(cause)
        const error = cause instanceof Error ? cause : new Error(String(cause))
        // A refused send leaves the branch holding only copied history: archive
        // it rather than leave an empty conversation behind, and say so if that
        // fails too.
        if (childId !== undefined && error.branch === undefined) await surface.uiWorkspace.archiveSession(childId).catch(() => { error.branch = childId })
        throw error
      }
      // Whoever opens the original until it is archived lands on its
      // replacement instead: archiving clears the selection, which would leave
      // them on an empty page. The send already succeeded, so a failed pin or
      // archive only leaves the original listed.
```

</details>

**依据 3 · 源码核查**：[packages/dsh-message-edit/src/client/index.jsx:247-263](https://github.com/ECNU/EduWork/blob/112117d8ebeb4f3b3f9fcffb35d0482b6cbb580b/packages/dsh-message-edit/src/client/index.jsx#L247-L263)

新分支成功后仍需单独查归档结果。

<details>
<summary>查看原文（17行）</summary>

```text
      const stopFollowing = view.subscribe(follow)
      try {
        if (surface.workspaces.list.getSnapshot().pinnedSessionIds.includes(sessionId)) await surface.uiWorkspace.pinSession(childId).catch(() => {})
        drafts.moveSession(sessionId, childId, turnStart)
        if (asked) {
          asked = false
          // Leave the original only once it has finished opening: a Session
          // left before it renders is dropped mid-opening.
          await using(sessionId, () => {}).catch(() => {})
          surface.uiWorkspace.openSession(childId)
        }
        await surface.uiWorkspace.archiveSession(sessionId).catch(() => {})
      } finally {
        stopFollowing()
      }
      // Opened while being archived: the original is gone, so show its replacement.
      if (asked) surface.uiWorkspace.openSession(childId)
```

</details>

#### 缺口

- 缺少手工分叉和编辑流程的成本与误重发对照。
  **影响**：不能承诺每类消息都降低处理成本。
  **进一步探讨**：用同一组纯文本、带附件、已执行只读工具的会话记录步骤、结果和恢复时间。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
