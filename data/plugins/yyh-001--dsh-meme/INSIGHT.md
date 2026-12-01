# dsh-meme

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[b80b6e6](https://github.com/yyh-001/dsh-meme/tree/b80b6e6381306ec004304e823c860861460f145a)

<!-- BEGIN META -->
[![GitHub ★ 614](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=614&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yyh-001/dsh-meme) [![npm 30d 57,412](https://img.shields.io/static/v1?label=npm+30d&message=57%2C412&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-meme) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-meme)
<!-- END META -->

> **功能**：在 DSH 会话中选择或发送表情图，并管理本地图库。

> **亮点**：[Q01](#research-q01) 将图库和当前草稿相连。[Q03](#research-q03) 维护元数据有独立入口。

> **主要限制**：[Q02](#research-q02) 候选和实际投递需分别验证。[Q03](#research-q03) 文件与索引写入可部分完成。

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
  - [Q01 · 用户如何把选定的表情带进现有草稿？](#detail-section-11)
  - [Q02 · 候选选择与真正投递有什么区别？](#detail-section-12)
  - [Q03 · 本地图库的索引更新和收录失败如何表现？](#detail-section-13)
  - [Q04 · 如何判断比手工上传更省操作？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：会话用户想不离开输入框选图并保留原草稿。

在原生会话手工选文件上传。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 浏览器选图 | 放入当前草稿 | 需要宿主附件能力 |
| 元数据维护 | 修改索引 | 核对文件与索引 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主会话和输入 | 必要 | 组装消息 | 手工上传 |
| 图像库 | 选图所需 | 候选 | 无候选 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 开始 | 关闭立即发送 | 保留草稿 |
| 回查 | 确认结果和图 | 不符手工上传 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 图与宿主 | 核对权限 | 耗时未知 |
| 持续 | 文件存储 | 复核图和目标 | 未测 |
| 恢复 | 原生上传 | 查残留与索引 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 草稿 | 有正常和回退 | 真实界面结果 |
| 图库 | 可独立改索引 | 一致性待测 |

> **思考**：[Q02](#research-q02) 候选和实际投递需分别验证。[Q03](#research-q03) 文件与索引写入可部分完成。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将图库和当前草稿相连。[Q03](#research-q03) 维护元数据有独立入口。

依赖宿主附件接口，输入锚点不兼容时追加标记。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 候选和实际投递需分别验证。[Q03](#research-q03) 文件与索引写入可部分完成。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 暂关立即发送，在非敏感会话对比原生上传。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持接线与失败分支，实际发送及效果未验证。

- 已检查：作者 README、包清单、源码路径 client.js、index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host 和 Web，正常授权图片使用，不运行其他渠道。
- 下一步：未发送图片、执行工具或使用第三方素材。

**分析版本**

- **仓库**：[yyh-001/dsh-meme](https://github.com/yyh-001/dsh-meme)
- **版本号**：0.1.86（[固定提交 b80b6e6](https://github.com/yyh-001/dsh-meme/tree/b80b6e6381306ec004304e823c860861460f145a)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较带目标会话确认的选择器能否减少错发送。

未发送图片、执行工具或使用第三方素材。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 9 | 891 | — | — | 12779 |
| .js | source | 9 | 9963 | 7328 | 2501 | — |
| .cjs | source | 1 | 10 | 10 | 1 | — |
| .tsx | source | 2 | 412 | 334 | 81 | — |
| .mjs | test | 56 | 11336 | 9236 | 1230 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/yyh-001/dsh-meme/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查会话配图、选图与发送边界及图库维护对真实用户的影响。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户如何把选定的表情带进现有草稿？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

偏好在会话中配图的人可在当前会话选择图片。启用附件模式且宿主有会话与对应方法时获取文件并建草稿；失败时尝试光标处插入文字标记，再退回在现有草稿末尾追加。设置为立即发送才走提交分支，附件已成功也不会叠加第二份标记。相比手工找文件上传，这能把选图和草稿放在同一动作，前提是不会丢失原文或误发。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:3121-3133](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/client.js#L3121-L3133)

宿主能力及附件入口。

<details>
<summary>查看原文（13行）</summary>

```text
      const draftOf = () => (inputState && typeof inputState.draft === 'string' ? inputState.draft : '')
      // 取图 + 挂附件。任何一步失败都返回 false,调用方照旧写文字标记。
      const attachMeme = async (m) => {
        if (!m || data.pickerAttachImage !== true) return false
        try {
          // 宿主没给会话 id / conversation 服务时没必要取图,直接走文字标记
          if (!props.sessionId) return false
          const conversation = typeof props.getConversation === 'function' ? props.getConversation() : null
          if (!conversation || typeof conversation.createDrafts !== 'function') return false
          const file = await fetchMemeAttachment(m)
          if (!file) return false
          return attachMemeDraft(conversation, props.sessionId, actions, file)
        } catch (e) { return false }
```

</details>

**依据 2 · 源码核查**：[client.js:3143-3177](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/client.js#L3143-L3177)

原草稿保留和提交区分。

<details>
<summary>查看原文（35行）</summary>

```text
      const insert = async (m) => {
        if (!m) return
        const attached = await attachMeme(m)
        if (attached) {
          // 只插入模式:挂上附件后不关面板,可以连续点下一张;关闭面板后按回车一起发。
          setAttachedCount((n) => n + 1)
          return
        }
        const marker = markerOf(m)
        let inserted = false
        // 光标处插入优先:宿主公开的 insertText 需要同一轮拿到的插入锚点(captureInsertion),
        // 不会覆盖草稿,也不会把已有的 quote chip 清掉。拿不到这套 API、或者当前 phase 冻结
        // (模型还在输出)时插入会失败,退回 setDraft 追加 —— 与旧版拼法一致,至少不丢草稿。
        try {
          if (actions && typeof actions.captureInsertion === 'function' && typeof actions.insertText === 'function') {
            inserted = actions.insertText(marker, actions.captureInsertion()) === true
          }
        } catch (e) { inserted = false }
        if (!inserted) {
          const cur = draftOf()
          setText(cur.trim() ? cur + '\n' + marker : marker)
        }
        store.set(false)
        focusEditor()
      }
      // 设置开启时:立即发送。附图成功时消息里只有附件、不再拼标记 —— 否则前端配图器
      // 会把同一张图再画一遍(附件一张 + 标记配图一张)。
      const sendNow = async (m) => {
        if (!m) return
        const cur = draftOf()
        const attached = await attachMeme(m)
        if (!attached) setText(cur.trim() ? cur + '\n' + markerOf(m) : markerOf(m))
        try { if (actions && actions.submit) actions.submit() } catch (e) {}
        store.set(false)
      }
```

</details>

#### 缺口

- 宿主接入与发送后画面未验证
  **影响**：不能保证所有宿主的实际发送结果
  **进一步探讨**：用非敏感图片对照附件、文字标记与原草稿

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 候选选择与真正投递有什么区别？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

Host 在有适当通道时登记候选工具，缺通道时不登记。Web 组合依赖当前宿主渲染及工具输出，其他消息渠道可能使用自己的图片接口。工具存在或生成候选不能证明对端收到图。本文只核正常授权链，不向实际联系人发图。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1297-1302](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/index.js#L1297-L1302)

可用通道才注册模型工具。

```text
    registerToolWhenReady(ctx, 'send_meme', () => {
      registerSendMemeTool(ctx, sampler, sendImage, urlPrefix, imToolOptions())
      console.log(`[dsh-expression] send_meme 已注册(${sendImage ? 'QQ' : 'Web'}通道${!sendImage && hasImDelivery() ? '+IM' : ''}${!sendImage && onebotDelivery !== 'off' ? '+OneBot' : ''},${urlPrefix || '无路由'})`)
    })
  } else {
    console.log('[dsh-expression] 无可用发送通道(需要 dsh-companion 的 QQ 或 webServer),未注册 send_meme')
```

**依据 2 · 源码核查**：[client.js:3168-3177](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/client.js#L3168-L3177)

客户端立即提交条件。

<details>
<summary>查看原文（10行）</summary>

```text
      // 设置开启时:立即发送。附图成功时消息里只有附件、不再拼标记 —— 否则前端配图器
      // 会把同一张图再画一遍(附件一张 + 标记配图一张)。
      const sendNow = async (m) => {
        if (!m) return
        const cur = draftOf()
        const attached = await attachMeme(m)
        if (!attached) setText(cur.trim() ? cur + '\n' + markerOf(m) : markerOf(m))
        try { if (actions && actions.submit) actions.submit() } catch (e) {}
        store.set(false)
      }
```

</details>

#### 缺口

- IM 对端与预期会话未运行核查
  **影响**：不能保证无错目标
  **进一步探讨**：单独由用户授权的回环场景核对接收状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地图库的索引更新和收录失败如何表现？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

收录先写实际文件，再插入对应索引并刷新，出错返回失败，不能据此断言先写入的文件已被回收。当前维护工具把列表和只改索引的元数据调整分开，变更不改原始图片。用户应核对路径、索引和图片内容是否一致后再继续。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1606-1629](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/index.js#L1606-L1629)

文件先于索引，整体异常报告。

<details>
<summary>查看原文（24行）</summary>

```text
          const targetRoot = ensureUserPack()
          const redirected = resolve(targetRoot) !== resolve(memes.root)
          const gifFlattened = !imageUrl && /\.gif$/i.test(refName) && mime !== 'image/gif'
          const name = Date.now() + '_' + Math.floor(Math.random() * 1000) + ext
          const rel = 'memes/' + tag + '/' + name
          mkdirSync(join(targetRoot, 'memes', tag), { recursive: true })
          writeFileSync(join(targetRoot, rel), buf)
          if (redirected) {
            const w = openIndexWriter(targetRoot)
            try {
              w.prepare('INSERT INTO memes (path, tag, file_name, caption, keywords, mtime, captioned_at) VALUES (?, ?, ?, ?, ?, ?, ?)')
                .run(rel, tag, name, caption, keywords, Date.now(), Date.now())
            } finally { try { w.close() } catch { /* 已关闭 */ } }
          } else {
            adminDb.prepare('INSERT INTO memes (path, tag, file_name, caption, keywords, mtime, captioned_at) VALUES (?, ?, ?, ?, ?, ?, ?)')
              .run(rel, tag, name, caption, keywords, Date.now(), Date.now())
          }
          memes.refresh()
          return { ok: true, path: rel, tag, url: ROUTE + '/' + (redirected ? USER_PACK_ID + '/' : '') + rel, message: '已收录: [' + tag + '] ' + (caption || name) + (auto ? ' (AI 自动识别' + (animInfo ? ',动图 ' + animInfo.frameCount + ' 帧' + (animInfo.filmstrip ? ',已抽帧给模型' : '') : '') + ')' : '') + ' → ' + rel
            + ';已存入「' + USER_PACK_NAME + '」图库'
            + (gifFlattened ? ';注意:这张 GIF 在聊天上传时已被压成单帧,想保留动画请用设置面板上传,或把 GIF 文件放进图库目录后点「扫描新增」' : '') }
        } catch (error) {
          return { ok: false, message: '收录失败: ' + (error instanceof Error ? error.message : String(error)) }
        }
```

</details>

**依据 2 · 源码核查**：[index.js:1737-1747](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/index.js#L1737-L1747)

只改元数据索引。

<details>
<summary>查看原文（11行）</summary>

```text
        const row = withStore(located.pack.path, (store) => store.list().memes.find((m) => m.path === located.rel))
        if (!row) return { ok: false, message: '索引里没有这张图: ' + path }
        const nextTag = tag ?? row.tag
        const nextCaption = caption ?? (row.caption || '')
        const nextKeywords = keywords ?? (row.keywords || '')
        const w = openIndexWriter(located.pack.path)
        try {
          w.prepare('UPDATE memes SET tag = ?, caption = ?, keywords = ? WHERE path = ?')
            .run(nextTag, nextCaption, nextKeywords, located.rel)
        } finally { try { w.close() } catch { /* 已关闭 */ } }
        if (resolve(located.pack.path) === resolve(memes.root)) memes.refresh()
```

</details>

#### 缺口

- 无中断与重试后的实测
  **影响**：重复收录和残留成本未知
  **进一步探讨**：合成图库核对列表、文件和失败结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断比手工上传更省操作？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

在空白 DSH 会话对照用非敏感图片手工上传和选择器，记录草稿完整、正确目标、显示附件、工时和误发。假设把当前选择和目标会话显示在确认前能减少错发送。出现文字被覆盖或图无法在同会话核对时，停止立即发送并用原生上传。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:3143-3177](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/client.js#L3143-L3177)

可对照的草稿与发送支路。

<details>
<summary>查看原文（35行）</summary>

```text
      const insert = async (m) => {
        if (!m) return
        const attached = await attachMeme(m)
        if (attached) {
          // 只插入模式:挂上附件后不关面板,可以连续点下一张;关闭面板后按回车一起发。
          setAttachedCount((n) => n + 1)
          return
        }
        const marker = markerOf(m)
        let inserted = false
        // 光标处插入优先:宿主公开的 insertText 需要同一轮拿到的插入锚点(captureInsertion),
        // 不会覆盖草稿,也不会把已有的 quote chip 清掉。拿不到这套 API、或者当前 phase 冻结
        // (模型还在输出)时插入会失败,退回 setDraft 追加 —— 与旧版拼法一致,至少不丢草稿。
        try {
          if (actions && typeof actions.captureInsertion === 'function' && typeof actions.insertText === 'function') {
            inserted = actions.insertText(marker, actions.captureInsertion()) === true
          }
        } catch (e) { inserted = false }
        if (!inserted) {
          const cur = draftOf()
          setText(cur.trim() ? cur + '\n' + marker : marker)
        }
        store.set(false)
        focusEditor()
      }
      // 设置开启时:立即发送。附图成功时消息里只有附件、不再拼标记 —— 否则前端配图器
      // 会把同一张图再画一遍(附件一张 + 标记配图一张)。
      const sendNow = async (m) => {
        if (!m) return
        const cur = draftOf()
        const attached = await attachMeme(m)
        if (!attached) setText(cur.trim() ? cur + '\n' + markerOf(m) : markerOf(m))
        try { if (actions && actions.submit) actions.submit() } catch (e) {}
        store.set(false)
      }
```

</details>

**依据 2 · 源码核查**：[index.js:1609-1629](https://github.com/yyh-001/dsh-meme/blob/b80b6e6381306ec004304e823c860861460f145a/index.js#L1609-L1629)

图库状态需要独立核对。

<details>
<summary>查看原文（21行）</summary>

```text
          const name = Date.now() + '_' + Math.floor(Math.random() * 1000) + ext
          const rel = 'memes/' + tag + '/' + name
          mkdirSync(join(targetRoot, 'memes', tag), { recursive: true })
          writeFileSync(join(targetRoot, rel), buf)
          if (redirected) {
            const w = openIndexWriter(targetRoot)
            try {
              w.prepare('INSERT INTO memes (path, tag, file_name, caption, keywords, mtime, captioned_at) VALUES (?, ?, ?, ?, ?, ?, ?)')
                .run(rel, tag, name, caption, keywords, Date.now(), Date.now())
            } finally { try { w.close() } catch { /* 已关闭 */ } }
          } else {
            adminDb.prepare('INSERT INTO memes (path, tag, file_name, caption, keywords, mtime, captioned_at) VALUES (?, ?, ?, ?, ?, ?, ?)')
              .run(rel, tag, name, caption, keywords, Date.now(), Date.now())
          }
          memes.refresh()
          return { ok: true, path: rel, tag, url: ROUTE + '/' + (redirected ? USER_PACK_ID + '/' : '') + rel, message: '已收录: [' + tag + '] ' + (caption || name) + (auto ? ' (AI 自动识别' + (animInfo ? ',动图 ' + animInfo.frameCount + ' 帧' + (animInfo.filmstrip ? ',已抽帧给模型' : '') : '') + ')' : '') + ' → ' + rel
            + ';已存入「' + USER_PACK_NAME + '」图库'
            + (gifFlattened ? ';注意:这张 GIF 在聊天上传时已被压成单帧,想保留动画请用设置面板上传,或把 GIF 文件放进图库目录后点「扫描新增」' : '') }
        } catch (error) {
          return { ok: false, message: '收录失败: ' + (error instanceof Error ? error.message : String(error)) }
        }
```

</details>

#### 缺口

- 没有同场对照数据
  **影响**：不能声称普遍节时
  **进一步探讨**：以关闭立即发送为起点查界面

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
