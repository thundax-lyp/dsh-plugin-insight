# dsh-meme

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[65de1a2](https://github.com/yyh-001/dsh-meme/tree/65de1a2433616aabfe4b7a6b9788876e6ec018ee)

<!-- BEGIN META -->
[![GitHub ★ 620](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=620&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yyh-001/dsh-meme) [![npm 30d 42,202](https://img.shields.io/static/v1?label=npm+30d&message=42%2C202&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-meme) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-meme)
<!-- END META -->

> **功能**：在 DSH 输入框选择并发送表情，支持图库筛选、多库检索、学习图片与 ZIP 图库管理。

> **亮点**：[Q01](#research-q01) 最近项和收藏使常用图片能在当前输入区重新选取。[Q02](#research-q02) 检索从词法、图库及曝光信号形成候选，并可把可选语义排名独立融合，出错后保留词法。[Q03](#research-q03) 独立的数据库迁移和健康处理使维护边界可复核。

> **主要限制**：[Q01](#research-q01) 默认选图会提交，图片附件需显式开启。文字标记的可见结果和目标会话仍依赖宿主。[Q02](#research-q02) 候选、附件或工具成功状态不能证明对端收图。[Q03](#research-q03) 索引事务不会覆盖先前写入的图片文件。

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
  - [Q01 · 最近、收藏和新版附件行为怎样影响正在写的草稿？](#detail-section-11)
  - [Q02 · 检索的排序改动和通道差异分别影响什么？](#detail-section-12)
  - [Q03 · 数据库迁移、学习图像和维护是否解决半写入问题？](#detail-section-13)
  - [Q04 · 哪个范围适合试用，在什么现象出现时退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH Web 且反复使用相同素材的人，希望在写消息时直接找到合适的图片，再保留文字草稿并核对发送结果。

原生上传能明确看到附件，素材查找通常发生在文件选择器。上一成功版本已有草稿回退、按通道登记工具和先写盘再写索引，本版增加选择历史、分层排序、向量融合、事务迁移与图库健康处理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话选择器 | 复用常用图片到草稿 | Web 插槽及附件能力，默认点选可提交 |
| 多图库查询 | 在启用图库内按词法搜索并可选融合语义排名 | 向量服务失败可回退，结果仅为候选 |
| 发图与收录 | 交付图片或写入自有图库 | 通道分开，收录需核对文件和索引 |
| 图库维护 | 更新元数据及处理失效索引 | 管理授权、索引写权限和恢复副本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 插槽与会话接口 | 本地选图必需 | 展示图库及建立当前草稿 | 用原生上传 |
| 可读取的图库和 SQLite 索引 | 检索必需 | 查找和映射图片 | 启动失败或缺候选 |
| 宿主附件服务 | 真正附件所需 | 创建图片附件 | 回退到标记或文字 |
| 视觉模型和输入权限 | 自动识图可选 | 生成描述 | 保留手动描述 |
| 向量服务 | 混合排序可选 | 计算描述与查询向量 | 回退词法 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户在本机 Web 配置非敏感图库，关闭点击即发 | 空白测试会话保留原草稿 |
| 选图 | 从最近或收藏挑选一张，核对输出类型及目标 | 显示预期附件或受当前端支持的标记 |
| 检查 | 确认草稿完整后手工提交 | 裸标记或错会话时改原生上传 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 图库占用磁盘，视觉和向量服务按配置 | 配置会话与试图，旧库先备份 | 未测存储增量、安装耗时和服务金额 |
| 持续 | 本地索引和可能的向量网络请求 | 审核标签及确认投递 | 费用与使用频率未知 |
| 失败恢复 | 备份占额外空间 | 对照图像文件、索引及草稿，必要时改用原生上传 | 未量化恢复时间 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 复用图片 | 最近项、固定收藏与输入槽接线 | 是否明显缩短重复任务 |
| 检索可用性 | 向量无命中后返回词法 | 混合更相关或更快 |
| 图库维护 | 事务迁移及可选补录 | 实际升级一致性和跨平台效果 |

> **思考**：[Q01](#research-q01) 默认选图会提交，图片附件需显式开启。文字标记的可见结果和目标会话仍依赖宿主。[Q02](#research-q02) 候选、附件或工具成功状态不能证明对端收图。[Q03](#research-q03) 索引事务不会覆盖先前写入的图片文件。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 最近项和收藏使常用图片能在当前输入区重新选取。[Q02](#research-q02) 检索从词法、图库及曝光信号形成候选，并可把可选语义排名独立融合，出错后保留词法。[Q03](#research-q03) 独立的数据库迁移和健康处理使维护边界可复核。

保留根包接口，将客户端、通道路由、库和排序拆开。迁移快检后按需要开启数据库事务，健康操作结束释放句柄。可独立回退的向量增强有复用价值。浏览器构建一致性与 Node 矩阵写在 CI；本轮只核定义。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 默认选图会提交，图片附件需显式开启。文字标记的可见结果和目标会话仍依赖宿主。[Q02](#research-q02) 候选、附件或工具成功状态不能证明对端收图。[Q03](#research-q03) 索引事务不会覆盖先前写入的图片文件。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用自有素材和两个空白会话，关闭点击即发与外部嵌入，先核草稿和会话，再确认图片类型。看不到附件或草稿变化不符就回到原生上传。其他渠道需独立核对接收结果。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码已核对选择器、检索、通道和维护关键链。兼容、效果、成本与假设待验证。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、CHANGELOG.md、cordis.patch.yml、index.js、src/client/entry.js、.github/workflows/ci.yml、src/server/http/api-router.js、src/client/picker/history.js、src/client/picker/MemeBoard.js、src/client/picker/attach.js、src/server/search/search.js、src/server/search/multi-pack.js、src/server/search/embedding.js、src/server/tools/register.js、src/server/tools/send-meme.js、src/server/storage/migrations.js、src/server/tools/learn-meme.js、src/server/tools/maintain.js、src/server/storage/health.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版清单、接线、选择器、检索、图库、发送与回退路径。基线为最后成功研究 b80b6e6381306ec004304e823c860861460f145a。
- 下一步：源码级。未安装、启动、执行测试、向实际联系人发图或请求外部模型，未核实 CI 结果、实际收益或 npm 发版与提交对应。

**分析版本**

- **仓库**：[yyh-001/dsh-meme](https://github.com/yyh-001/dsh-meme)
- **版本号**：0.2.0（[固定提交 65de1a2](https://github.com/yyh-001/dsh-meme/tree/65de1a2433616aabfe4b7a6b9788876e6ec018ee)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 在提交前可见地显示图像和目标会话，或能降低误发。应对照当前草稿路径、原生上传和显式确认，若未降低错目标或错误识别，则不支持新增确认。

源码级。未安装、启动、执行测试、向实际联系人发图或请求外部模型，未核实 CI 结果、实际收益或 npm 发版与提交对应。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 1194 | — | — | 22049 |
| .js | source | 84 | 26402 | 23404 | 1895 | — |
| .cjs | source | 1 | 10 | 10 | 1 | — |
| .tsx | source | 2 | 412 | 334 | 81 | — |
| .mjs | source | 2 | 504 | 438 | 32 | — |
| .mjs | test | 75 | 20508 | 16940 | 1916 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/yyh-001/dsh-meme/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=16&color=737b86&logo=github)](https://github.com/yyh-001/dsh-meme/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=16&color=737b86&logo=github)](https://github.com/yyh-001/dsh-meme/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定版本的选图、检索、发送和图库维护怎样改变 DSH 用户的重复配图任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 最近、收藏和新版附件行为怎样影响正在写的草稿？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

经常在 DSH Web 会话复用同一批自有图片的人，可在输入区打开选择器，从最近项或固定收藏中回到常用图。最近列表在选图时更新，最多保存 24 项，包含提交尚未确认的选择。收藏和最近使用浏览器存储，不能当作跨设备同步或投递回执。相对手工找文件上传，增量是从会话内直接选图并复用选择历史。

选图触发时捕获当前输入内容、动作和会话参数。仅明确启用附件并具备会话、文件及宿主草稿能力时，才抓取位图、创建草稿并绑定附件。绑定失败时尝试释放半成品，释放本身若失败不阻止回退。关闭点击即发后，成功附件保留为草稿。附件未建成则优先在光标处插标记，宿主不支持时追加到原草稿尾部。默认附件关闭而点击即发开启，默认选图可能提交已有文字加标记，因而有草稿时不能将一次点击视作预览。异步取图期间切换会话是否始终保持预期目标，需要宿主验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/http/api-router.js:145-149](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/http/api-router.js#L145-L149)

默认点击即提交而图片附件需显式开启。

```text
        layoutMode: normalizeLayoutMode(s.layoutMode),
        locale: normalizeLocale(s.locale),
        pickerSendOnClick: s.pickerSendOnClick !== false,
        pickerAttachImage: s.pickerAttachImage === true,
        ...recognizeSettingsPayload(s),
```

**依据 2 · 源码核查**：[src/client/picker/history.js:90-126](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/client/picker/history.js#L90-L126)

最近去重限额、收藏独立保存。

<details>
<summary>查看原文（37行）</summary>

```text
export function getRecentKeys() {
  return ensureRecent().list.slice()
}

export function recordRecentMeme(memeOrKey) {
  const key = memeHistoryKey(memeOrKey)
  const { storage, list } = ensureRecent()
  if (!key) return list.slice()
  const next = [key, ...list.filter((k) => k !== key)].slice(0, RECENT_MAX)
  memRecent = next
  writeListToStorage(storage, RECENT_STORAGE_KEY, next)
  return next.slice()
}

export function getPinnedKeys() {
  return [...ensurePinned().set]
}

export function isPinnedMeme(memeOrKey) {
  const key = memeHistoryKey(memeOrKey)
  if (!key) return false
  return ensurePinned().set.has(key)
}

export function togglePinnedMeme(memeOrKey) {
  const key = memeHistoryKey(memeOrKey)
  if (!key) return false
  const { storage, set } = ensurePinned()
  let pinned
  if (set.has(key)) {
    set.delete(key)
    pinned = false
  } else {
    set.add(key)
    pinned = true
  }
  writeListToStorage(storage, PINNED_STORAGE_KEY, [...set])
```

</details>

**依据 3 · 源码核查**：[src/client/picker/MemeBoard.js:408-465](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/client/picker/MemeBoard.js#L408-L465)

选择捕获会话、附件和标记回退，按设置决定提交。

<details>
<summary>查看原文（58行）</summary>

```text
  const onPick = React.useCallback(async (m) => {
    if (!m || pickingRef.current) return
    pickingRef.current = true
    const { data: curData, actions: curActions, inputState: curInput, props: curProps, store: curStore } = latestRef.current
    const setText = (text) => { try { if (curActions && curActions.setDraft) curActions.setDraft(text) } catch (e) {} }
    const descOf = (item) => (item.caption || item.keywords || item.tag || '表情包').slice(0, 80)
    const markerOf = (item) => '[表情: ' + descOf(item) + ']'
    const draftOf = () => (curInput && typeof curInput.draft === 'string' ? curInput.draft : '')
    const attachMeme = async (item) => {
      if (!item || curData.pickerAttachImage !== true) return false
      try {
        if (!curProps.sessionId) return false
        const conversation = typeof curProps.getConversation === 'function' ? curProps.getConversation() : null
        if (!conversation || typeof conversation.createDrafts !== 'function') return false
        const file = await fetchMemeAttachment(item)
        if (!file) return false
        return attachMemeDraft(conversation, curProps.sessionId, curActions, file)
      } catch (e) { return false }
    }
    const focusEditor = () => {
      try {
        const editor = document.querySelector('[data-composer-card] [contenteditable="true"]')
        if (editor && typeof editor.focus === 'function') editor.focus()
      } catch (e) { /* 纯增强 */ }
    }
    try {
      setRecentKeys(recordRecentMeme(m))
      if (curData.pickerSendOnClick !== false) {
        const cur = draftOf()
        const attached = await attachMeme(m)
        if (!attached) {
          recordRecentCaption(descOf(m), absMemeUrl(m.url, m.path))
          setText(cur.trim() ? cur + '\n' + markerOf(m) : markerOf(m))
        }
        try { if (curActions && curActions.submit) curActions.submit() } catch (e) {}
        curStore.set(false)
      } else {
        const attached = await attachMeme(m)
        if (attached) {
          setAttachedCount((n) => n + 1)
          return
        }
        const desc = descOf(m)
        const marker = '[表情: ' + desc + ']'
        recordRecentCaption(desc, absMemeUrl(m.url, m.path))
        let inserted = false
        try {
          if (curActions && typeof curActions.captureInsertion === 'function' && typeof curActions.insertText === 'function') {
            inserted = curActions.insertText(marker, curActions.captureInsertion()) === true
          }
        } catch (e) { inserted = false }
        if (!inserted) {
          const cur = draftOf()
          setText(cur.trim() ? cur + '\n' + marker : marker)
        }
        curStore.set(false)
        focusEditor()
      }
```

</details>

**依据 4 · 源码核查**：[src/client/picker/attach.js:34-69](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/client/picker/attach.js#L34-L69)

宿主草稿建立、动作绑定、条件清理与取图失败。

<details>
<summary>查看原文（36行）</summary>

```text
export function attachMemeDraft(conversation, sessionId, actions, file) {
  if (!conversation || !sessionId || !actions || !file) return false
  if (typeof conversation.createDrafts !== 'function' || typeof actions.addAttachments !== 'function') return false
  let drafts = null
  try {
    drafts = conversation.createDrafts(sessionId, [file], false)
  } catch (e) {
    return false
  }
  const id = drafts && drafts[0] && drafts[0].id
  if (!id) return false
  let added = false
  try {
    added = actions.addAttachments([id]) === true
  } catch (e) {
    added = false
  }
  if (!added) {
    try {
      if (typeof conversation.releaseDraftAttachment === 'function') conversation.releaseDraftAttachment(id)
    } catch (e) { /* 半成品释放失败不影响回退 */ }
    return false
  }
  return true
}

/** 取图并包成 File；跨域/404/非位图都返回 null。 */
export async function fetchMemeAttachment(m) {
  if (!m || !m.url || typeof fetch !== 'function' || typeof File !== 'function') return null
  try {
    const res = await fetch(absAppPath(m.url), { credentials: 'same-origin' })
    if (!res || !res.ok || typeof res.blob !== 'function') return null
    return memeAttachmentFile(m, await res.blob())
  } catch (e) {
    return null
  }
```

</details>

#### 缺口

- 未在真实宿主核验切换会话及异步附件绑定
  **影响**：无法确认实际目标、旧草稿完整性和附件显示
  **进一步探讨**：使用两个空测试会话，在其中一个保留辨识文字，分别测试选图前和取图期间切换并核对双方草稿

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检索的排序改动和通道差异分别影响什么？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

模型调用工具使用关键词时会调用异步搜索（若可用），把结果列为候选并附上通道提示。新版词法按描述、识别文字、文件名、用途、关键词和类别分别给权重，并按语料词频和曝光再调整。图库禁用或指定库缺失会得到空候选或明确原因。用户可维持默认关闭向量，此时走词法。启用后，已有向量的图库可将向量与词法排名按名次融合，失败或无语义候选又返回词法。融合改变排序，不能证明对新图库更相关；曝光可能让较少见的候选优先，连续相同查询也未必按同一顺序。

发送分两步。Web 注册依赖宿主 Web 服务（或有 QQ 发送设施），本地 Web 用正文标记交给前端配图；调用远程发送则尝试把图片转成宿主工具结果附件，不成功时返回改用文字的提示。直接 QQ 分支调用发送设施并返回工具状态，实际对端收图仍需独立核对。向量功能启用后，查询词及以描述、识别文字和文件名等组装的索引文本可发给所配服务；词法回退保持功能边界，无法撤回此前请求或消除已等待的响应时间。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/search/search.js:342-363](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/search/search.js#L342-L363)

字段分别计分。

<details>
<summary>查看原文（22行）</summary>

```text
 * `caption(3.0) > ocr_text(2.6) > file_name(2.5) > use_when(2.2) > denoised keywords(1.5) > tag(0.8)`。
 * 采用 best-field + 0.25 其余字段印证（dis_max tie-breaker），既奖励多字段一致印证，
 * 又防止同词在 4-6 个字段重复出现把最高分抬得过高、误杀仅命中单个字段的合法候选。
 */
function scoreFieldMatch(f, term) {
  let best = 0
  let sum = 0
  const add = (w) => {
    if (w > best) best = w
    sum += w
  }
  const isPureDigits = PURE_DIGITS_RE.test(term)
  const cleanFile = f.fileNameClean !== undefined ? f.fileNameClean : cleanFileNameForSearch(f.fileName)
  if (f.caption && fieldContains(f.caption, term)) add(FIELD_WEIGHTS.caption)
  if (f.ocrText && fieldContains(f.ocrText, term)) add(FIELD_WEIGHTS.ocrText)
  if (!isPureDigits && cleanFile && fieldContains(cleanFile, term)) add(FIELD_WEIGHTS.fileName)
  if (f.useWhen && fieldContains(f.useWhen, term)) add(FIELD_WEIGHTS.useWhen)
  if (f.denoisedKeywords && fieldContains(f.denoisedKeywords, term)) {
    add(f.keywordTokenSet.has(term) ? FIELD_WEIGHTS.keywords : FIELD_WEIGHTS.keywords * 0.78)
  }
  if (f.tag && fieldContains(f.tag, term)) add(FIELD_WEIGHTS.tag)
  if (best === 0) return 0
```

</details>

**依据 2 · 源码核查**：[src/server/search/search.js:623-648](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/search/search.js#L623-L648)

词频与曝光进入评分。

<details>
<summary>查看原文（26行）</summary>

```text
  const idfWeights = evalTokens.map((t, i) => {
    const localDf = directDf[i] > 0 ? directDf[i] : expandedDf[i]
    const globalDf = corpusStats ? corpusStats.getDf(t) : 0
    const df = Math.max(localDf, globalDf)
    return Math.log(1 + N / (df + 1))
  })

  const tracker = options.exposureTracker || null
  for (const hit of rawHits) {
    let sum = 0
    for (let i = 0; i < evalTokens.length; i++) {
      if (hit.perToken[i] > 0) sum += hit.perToken[i] * idfWeights[i]
    }
    if (evalTokens.length > 1) {
      const effectiveCov = (hit.directHits + 0.6 * (hit.expandedHits - hit.directHits)) / evalTokens.length
      sum *= (0.45 + 0.55 * effectiveCov)
      if (hit.directHits === evalTokens.length) sum *= 1.5
      else if (hit.expandedHits === evalTokens.length) sum *= 1.2
    }
    if (tracker) {
      sum *= tracker.multiplier(hit.row)
    }
    hit.score = sum
  }

  rawHits.sort((a, b) => b.score - a.score)
```

</details>

**依据 3 · 源码核查**：[src/server/search/multi-pack.js:299-324](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/search/multi-pack.js#L299-L324)

禁用语义搜索走词法，分别报告图库缺失和全部禁用。

<details>
<summary>查看原文（26行）</summary>

```text
    async searchAsync(query, n = 8, tag = null, opts = {}) {
      const q = String(query || '').trim()
      if (
        !q ||
        !embeddingManager ||
        typeof embeddingManager.semanticRank !== 'function' ||
        (typeof embeddingManager.isEnabled === 'function' && !embeddingManager.isEnabled()) ||
        (opts && opts.useEmbedding === false)
      ) {
        return sampler.search(query, n, tag, opts)
      }

      const target = collectTarget(opts && opts.packId)
      const tags = moodNames()
      if (target.missingPack) {
        return { query: q.toLowerCase(), tokens: [], memes: [], tags, reason: '图库不存在: ' + target.missingPack }
      }
      if (target.emptyEnabled) {
        return {
          query: q.toLowerCase(),
          tokens: [],
          memes: [],
          tags,
          reason: '当前没有打开任何图库，去设置页把要用的图库开关打开',
        }
      }
```

</details>

**依据 4 · 源码核查**：[src/server/search/multi-pack.js:339-376](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/search/multi-pack.js#L339-L376)

语义候选异常、空结果回退，成功后融合。

<details>
<summary>查看原文（38行）</summary>

```text
      let semanticHits = null
      try {
        semanticHits = await embeddingManager.semanticRank(q, scoped, {
          packsById,
          minScore: opts && opts.semanticMinScore,
          topK: Math.max(n * 8, 64),
        })
      } catch {
        semanticHits = null
      }

      const tracker = opts && opts.useExposure === false ? null : exposureTracker
      const recordExposure = opts && opts.recordExposure !== undefined ? opts.recordExposure : true

      // L4 不可用/无缓存向量/无命中：无缝回退纯 L1–L3
      if (!Array.isArray(semanticHits) || semanticHits.length === 0) {
        const res = searchRows(scoped, query, n, {
          corpusStats,
          exposureTracker: tracker,
          recordExposure,
          ...opts,
        })
        return { ...res, tags }
      }

      // L1–L2 纯词法排序（先不乘曝光系数，RRF 融合后再统一施加 L3 曝光与 L2 跨库多样性）
      const lexical = rankRowsLexical(scoped, query, Math.max(n * 4, 32), {
        corpusStats,
        ...opts,
        exposureTracker: null,
        recordExposure: false,
      })

      const fused = reciprocalRankFusion(lexical.pool, semanticHits, {
        k: opts && opts.rrfK !== undefined ? opts.rrfK : 60,
        semanticWeight: opts && opts.semanticWeight !== undefined ? opts.semanticWeight : 1.0,
        lexicalWeight: opts && opts.lexicalWeight !== undefined ? opts.lexicalWeight : 1.0,
      })
```

</details>

**依据 5 · 源码核查**：[src/server/search/embedding.js:173-190](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/search/embedding.js#L173-L190)

索引文本所含内容。

<details>
<summary>查看原文（18行）</summary>

```text
export function embeddingTextFor(row) {
  if (!row || typeof row !== 'object') return ''
  const parts = []
  const caption = String(row.caption || '').trim()
  const useWhen = String(row.use_when || '').trim()
  const ocrText = String(row.ocr_text || '').trim()
  const rawKeywords = row._fields && typeof row._fields.denoisedKeywords === 'string'
    ? row._fields.denoisedKeywords
    : (Array.isArray(row.keywords) ? row.keywords.join(' ') : String(row.keywords || ''))
  const keywords = rawKeywords.trim()
  const fileName = String(row.file_name || '').trim()

  if (caption) parts.push(caption)
  if (useWhen) parts.push('适用场景: ' + useWhen)
  if (ocrText) parts.push('配文: ' + ocrText)
  if (keywords) parts.push(keywords)
  if (fileName) parts.push(fileName)
  return parts.join('\n').trim()
```

</details>

**依据 6 · 源码核查**：[src/server/search/embedding.js:404-413](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/search/embedding.js#L404-L413)

图像元数据文本分批送给向量服务。

<details>
<summary>查看原文（10行）</summary>

```text
    try {
      const res = await requestEmbeddings({
        baseUrl,
        apiKey,
        model: modelName,
        input: batch.map((b) => b.text),
        timeoutMs,
        fetcher,
      })
      dim = res.dim
```

</details>

**依据 7 · 源码核查**：[src/server/search/embedding.js:647-654](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/search/embedding.js#L647-L654)

查询词送往配置的服务。

```text
    const res = await requestEmbeddings({
      baseUrl: cfg.embeddingBaseUrl,
      apiKey: cfg.embeddingApiKey,
      model: cfg.embeddingModel,
      input: q,
      timeoutMs: searchTimeoutMs,
      fetcher,
    })
```

**依据 8 · 源码核查**：[src/server/tools/register.js:114-132](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/tools/register.js#L114-L132)

工具按通道路由或相应服务登记。

<details>
<summary>查看原文（19行）</summary>

```text
  const qq = ctx.get && ctx.get('companionQq')
  const sendImage = qq !== undefined && typeof qq.sendImage === 'function' ? (p, c) => qq.sendImage(p, c) : null
  if (sendImage || urlPrefix) {
    registerToolWhenReady(ctx, 'send_meme', () => {
      registerSendMemeTool(ctx, sampler, sendImage, urlPrefix, sendToolOptions())
      console.log(`[dsh-expression] send_meme 已注册(${sendImage ? 'QQ' : 'Web'}通道${!sendImage && channels.hasImDelivery() ? '+IM' : ''}${!sendImage && channels.onebotDelivery !== 'off' ? '+OneBot' : ''},${urlPrefix || '无路由'},远程出图=${channels.remoteImageMode})`)
    })
  } else {
    console.log('[dsh-expression] 无可用发送通道(需要 dsh-companion 的 QQ 或 webServer),未注册 send_meme')
  }
  ctx.on('companionQq/available', () => {
    if (sendImage || urlPrefix) return
    const qqNow = ctx.get && ctx.get('companionQq')
    if (qqNow !== undefined && typeof qqNow.sendImage === 'function') {
      registerToolWhenReady(ctx, 'send_meme', () => {
        registerSendMemeTool(ctx, sampler, (p, c) => qqNow.sendImage(p, c), urlPrefix, sendToolOptions())
      })
    }
  })
```

</details>

**依据 9 · 源码核查**：[src/server/tools/send-meme.js:196-229](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/tools/send-meme.js#L196-L229)

直接发送、工具附件和本地 Web 标记的分支不同。

<details>
<summary>查看原文（34行）</summary>

```text
        if (sendImage) {
          try {
            sendImage(absolute)
            if (exposureTracker) exposureTracker.recordSent(path)
            return { ok: true, message: '已发送表情包', path }
          } catch (error) {
            return { ok: false, message: '发送失败: ' + (error instanceof Error ? error.message : String(error)) }
          }
        }
        if (remoteDelivery) {
          let image = null
          try { image = await toolImageOf(absolute) } catch { image = null }
          if (image) {
            if (exposureTracker) exposureTracker.recordSent(path)
            return {
              ok: true,
              mode: 'image',
              path,
              image,
              message: '表情包已经作为图片随这次工具结果发给用户了(附件形式,不依赖 [表情: 描述] 配图)。' +
                '回复正文只写普通文字:不要写 [表情: ...] 或 [任何描述] 方括号标记、不要贴本地路径、不要写 markdown 图片;一两句接梗即可。',
            }
          }
          return {
            ok: false,
            message: '这张图没能转成附件(宿主附件服务不可用,或图片格式/大小不合规):这一轮改用文字接梗。' +
              '当前回复由远程客户端渲染,不要写 [表情: ...] 标记——它在那一边不会变成图片。',
          }
        }
        if (webMode) {
          return {
            ok: false,
            message: '当前是本机 Web 聊天,不需要 send:把候选的 [表情: 描述] 原样写进回复即可,前端会配图。',
          }
```

</details>

**依据 10 · 源码核查**：[src/server/tools/send-meme.js:309-334](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/tools/send-meme.js#L309-L334)

检索返回候选及发送提示。

<details>
<summary>查看原文（26行）</summary>

```text
      const searchOpts = packId ? { packId } : {}
      const pathMode = (imMode || remoteMode) ? 'im' : (webMode ? 'web' : 'direct')

      let keywordMiss = ''
      if (query) {
        const found = typeof memes.searchAsync === 'function'
          ? await memes.searchAsync(query, limit, tag, searchOpts)
          : memes.search(query, limit, tag, searchOpts)
        if (found.memes.length > 0) {
          recordRecentUrls(found.memes)
          const paths = await preparePaths(found.memes, pathMode, imChannel)
          // message 排在 hits 之前(issue #80):模型先读到「发图」说明再去读候选 JSON
          return {
            ok: true,
            mode: 'keyword',
            query: found.query,
            message: '关键词「' + found.query + '」命中 ' + found.memes.length + ' 张' +
              (tag ? '(限在情绪 ' + tag + ' 里)' : '') +
              (packId ? '(限在图库 ' + packId + ' 里)' : '') +
              '。看 caption 贴就发;不满意再 search(换词或加大 limit)。' +
              howToSend + '\n' + lines(found.memes, paths).join('\n'),
            hits: hits(found.memes, paths),
            tags: found.tags,
          }
        }
        if (found.reason) return { ok: false, message: found.reason }
```

</details>

#### 缺口

- 没有同条件的人工相关度标注、渠道接收回执或向量请求成本
  **影响**：无法判断排序准确、私有语料的使用成本和目标渠道的实际收图
  **进一步探讨**：先对合成图库跑人工标注的词法对照，并分别以受控宿主查询和消息回执验证向量与渠道

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 数据库迁移、学习图像和维护是否解决半写入问题？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程、效果与总成本

#### 完整回答

v2 把用途、识别文字、感知哈希和向量扩展到既有数据库。迁移先检查当前表，必要时把结构变化放进 SQLite 事务；异常时回滚数据库变更。健康工具另可移除死索引、清洗模板词，并选择把未索引图片补入数据库。其批处理和句柄回收降低维护风险，补索引依据现有文件路径生成基础条目，不能替代对描述准确性的人工复核。

收录链的跨文件边界仍和旧版相近。取得图片后先写图库目录，再走当前库写句柄或临时索引写入，关闭临时连接并刷新缓存。索引写入出错仍可在磁盘留有图片。维护工具可以单独改索引的分类、描述和关键词，不会重写原图。新版本给管理请求增加本机／局域网的操作门槛，与索引原子性是两回事。升级或批量识别前先备份图库并在副本核对文件、索引行及预览；保持本机访问，含敏感素材时不用识别或外部向量。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/storage/migrations.js:138-176](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/storage/migrations.js#L138-L176)

数据库事务及增加字段的范围。

<details>
<summary>查看原文（39行）</summary>

```text
function runTx(db, fn) {
  if (db && typeof db.transaction === 'function') {
    return db.transaction(fn)
  }
  db.exec('BEGIN IMMEDIATE')
  try {
    const out = fn(db)
    db.exec('COMMIT')
    return out
  } catch (error) {
    try { db.exec('ROLLBACK') } catch { /* 已回滚或不在事务中 */ }
    throw error
  }
}

function needsMigration(db) {
  const version = readSchemaVersion(db)
  const cols = readTableColumns(db, 'memes')
  const embeddingsExists = hasTable(db, 'meme_embeddings')
  const missingCols = cols.size === 0
    ? V2_MEME_COLUMNS.map((c) => c.name)
    : V2_MEME_COLUMNS.filter((c) => !cols.has(c.name)).map((c) => c.name)
  return {
    version,
    cols,
    embeddingsExists,
    missingCols,
    needed: version < SCHEMA_VERSION || cols.size === 0 || missingCols.length > 0 || !embeddingsExists,
  }
}

/**
 * 非破坏性升级数据库到 Schema v2：
 * - 在单个事务中为 `memes` 补齐缺失的 `use_when` / `ocr_text` / `phash` 列（默认空串）；
 * - 创建 `meme_embeddings` 表与 `model` 索引；
 * - 设置 `PRAGMA user_version = 2`。
 *
 * 切勿在只读连接或只读检索路径上调用；仅在需要写入 v2 列或向量表时由写路径显式调用。
 *
```

</details>

**依据 2 · 源码核查**：[src/server/storage/migrations.js:180-212](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/storage/migrations.js#L180-L212)

检查实际结构后选择事务迁移。

<details>
<summary>查看原文（33行）</summary>

```text
export function ensureSchemaV2(db) {
  // 对裸 DatabaseSync 或长连接 writer 先只读快检：已满足 v2 且表结构完整时零写事务
  if (db && !db.isBundled && typeof db.prepare === 'function') {
    const check = needsMigration(db)
    if (!check.needed) {
      return {
        migrated: false,
        fromVersion: check.version,
        toVersion: check.version,
        addedColumns: [],
      }
    }
  }

  return runTx(db, (tx) => {
    const check = needsMigration(tx)
    if (!check.needed) {
      return {
        migrated: false,
        fromVersion: check.version,
        toVersion: check.version,
        addedColumns: [],
      }
    }

    const addedColumns = []
    if (check.cols.size === 0) {
      tx.exec(CREATE_MEMES_V2_SQL)
      for (const col of V2_MEME_COLUMNS) addedColumns.push(col.name)
    } else {
      for (const col of V2_MEME_COLUMNS) {
        if (!check.cols.has(col.name)) {
          tx.exec(col.sql)
```

</details>

**依据 3 · 源码核查**：[src/server/tools/learn-meme.js:168-192](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/tools/learn-meme.js#L168-L192)

文件写入早于索引，成功后才刷新缓存。

<details>
<summary>查看原文（25行）</summary>

```text
        const targetRoot = ensureUserPack()
        const redirected = resolve(targetRoot) !== resolve(activeStore.root)
        const gifFlattened = !imageUrl && /\.gif$/i.test(refName) && mime !== 'image/gif'
        const name = Date.now() + '_' + Math.floor(Math.random() * 1000) + ext
        const rel = 'memes/' + tag + '/' + name
        mkdirSync(join(targetRoot, 'memes', tag), { recursive: true })
        writeFileSync(join(targetRoot, rel), buf)

        const adminDb = !redirected && typeof getAdminDb === 'function' ? getAdminDb() : null
        if (adminDb) {
          adminDb.prepare('INSERT INTO memes (path, tag, file_name, caption, keywords, mtime, captioned_at) VALUES (?, ?, ?, ?, ?, ?, ?)')
            .run(rel, tag, name, caption, keywords, Date.now(), Date.now())
        } else {
          const w = openIndexWriter(targetRoot)
          try {
            w.prepare('INSERT INTO memes (path, tag, file_name, caption, keywords, mtime, captioned_at) VALUES (?, ?, ?, ?, ?, ?, ?)')
              .run(rel, tag, name, caption, keywords, Date.now(), Date.now())
          } finally {
            try { w.close() } catch { /* 已关闭 */ }
          }
        }

        if (registry) registry.invalidate(USER_PACK_ID)
        if (!redirected && registry) registry.invalidate(activeStore.root)
        if (typeof activeStore.refresh === 'function') activeStore.refresh()
```

</details>

**依据 4 · 源码核查**：[src/server/tools/maintain.js:145-162](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/tools/maintain.js#L145-L162)

维护工具更新索引描述类字段。

<details>
<summary>查看原文（18行）</summary>

```text
      const snap = registry.getSnapshot(located.pack.path, { id: located.pack.id, source: located.pack.source, includeSize: false })
      const row = snap && snap.byPath.get(located.rel)
      if (!row) return { ok: false, message: '索引里没有这张图: ' + path }

      const nextTag = tag ?? row.tag
      const nextCaption = caption ?? (row.caption || '')
      const nextKeywords = keywords ?? (row.keywords || '')
      const w = openIndexWriter(located.pack.path)
      try {
        w.prepare('UPDATE memes SET tag = ?, caption = ?, keywords = ? WHERE path = ?')
          .run(nextTag, nextCaption, nextKeywords, located.rel)
      } finally {
        try { w.close() } catch { /* 已关闭 */ }
      }

      registry.invalidate(located.pack.id)
      if (resolve(located.pack.path) === resolve(activeStore.root) && typeof activeStore.refresh === 'function') {
        activeStore.refresh()
```

</details>

**依据 5 · 源码核查**：[src/server/storage/health.js:271-283](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/storage/health.js#L271-L283)

删失效索引和对应向量。

<details>
<summary>查看原文（13行）</summary>

```text
        for (const row of allRows) {
          const full = resolveInsidePack(absRoot, row.path)
          let exists = false
          if (full) {
            try { exists = statSync(full).isFile() } catch { exists = false }
          }
          if (!exists) {
            const info = delMeme.run(row.path)
            if (delEmb) delEmb.run(row.path)
            if (Number(info && info.changes) > 0) removedDead++
          } else {
            surviving.push(row)
          }
```

</details>

**依据 6 · 源码核查**：[src/server/storage/health.js:305-328](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/storage/health.js#L305-L328)

可选补索引、释放连接和返回处理计数。

<details>
<summary>查看原文（24行）</summary>

```text
      // 3) 可选补录磁盘未入库图片
      if (indexNewFiles) {
        const existingSet = new Set(surviving.map((r) => normalizeRelPath(r.path)))
        const diskFiles = walkPackImages(absRoot)
        const ins = tx.prepare(
          "INSERT OR IGNORE INTO memes (path, tag, file_name, caption, keywords, mtime, captioned_at) VALUES (?, ?, ?, ?, '', ?, ?)",
        )
        const now = Date.now()
        for (const rel of diskFiles) {
          const norm = normalizeRelPath(rel)
          if (existingSet.has(norm)) continue
          const entry = scanRowFor(rel)
          const info = ins.run(entry.path, entry.tag, entry.file_name, entry.caption, now, now)
          if (Number(info && info.changes) > 0) {
            indexedNew++
            existingSet.add(norm)
          }
        }
      }
    })
  } finally {
    try { db.close() } catch { /* 立即释放句柄 #43 */ }
  }

```

</details>

**依据 7 · 源码核查**：[src/server/http/api-router.js:228-238](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/http/api-router.js#L228-L238)

管理动作在处理前经过访问范围判定。

<details>
<summary>查看原文（11行）</summary>

```text
    const op = String((body && body.op) || '')
    // ADR-003：高危管理 op 默认仅限本机回环或显式可信反代域名（拦截局域网越权）
    if (hostGuard.denyAdminNonLoopback(req, res, op, { allowLanAdmin: allowLanAdmin() })) return

    const handler = opMap.get(op)
    if (!handler) {
      sendJson(res, { ok: false, error: '未知操作: ' + op }, 400)
      return
    }
    try {
      const result = await handler(body, req, res)
```

</details>

#### 缺口

- 未验证旧图库经过升级、写失败再修复时的实际差异
  **影响**：不能承诺 Windows 无锁或图库自动恢复完整
  **进一步探讨**：对一份可丢弃的旧图库副本比较升级前后文件清单、索引内容与失败恢复记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪个范围适合试用，在什么现象出现时退出？

**研究主题**：采用判断、新假设与验证、效果与总成本、场景与需求

#### 完整回答

适合已有 DSH Web 的高频配图用户先验证本地选择器。关闭点击即发、保留默认关闭的向量设置，只用自有非敏感图片。先测选熟悉图片并可见地进入当前草稿，区分图像附件与会话内可被前端装饰的文字标记。若只看到裸标记、原草稿或目标会话不一致，停止并改用原生上传。QQ／IM、自动陪伴和模型调用需各自验收，与先测的手动操作分开。

可验证的设计假设是选图后先展示将要提交的图像和目标会话，可压低切错会话或把文字标记当附件的情况。用两份相同任务对比原生上传、现有关闭即发选择器和假设的显式确认，交替顺序，记录正确目标、草稿保留、图像可见、人工操作和误发。若现有选择器在重复找图可省去文件查找，但确认交互未降低错误或带来更多中断，则不支持新增确认。现在能核对的是 UI 分支及默认开关，现金支出、时间节省、云端处理价格和兼容范围没有实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/picker/MemeBoard.js:433-465](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/client/picker/MemeBoard.js#L433-L465)

实际提供立即提交或先写草稿两条路径，可用作对照。

<details>
<summary>查看原文（33行）</summary>

```text
    try {
      setRecentKeys(recordRecentMeme(m))
      if (curData.pickerSendOnClick !== false) {
        const cur = draftOf()
        const attached = await attachMeme(m)
        if (!attached) {
          recordRecentCaption(descOf(m), absMemeUrl(m.url, m.path))
          setText(cur.trim() ? cur + '\n' + markerOf(m) : markerOf(m))
        }
        try { if (curActions && curActions.submit) curActions.submit() } catch (e) {}
        curStore.set(false)
      } else {
        const attached = await attachMeme(m)
        if (attached) {
          setAttachedCount((n) => n + 1)
          return
        }
        const desc = descOf(m)
        const marker = '[表情: ' + desc + ']'
        recordRecentCaption(desc, absMemeUrl(m.url, m.path))
        let inserted = false
        try {
          if (curActions && typeof curActions.captureInsertion === 'function' && typeof curActions.insertText === 'function') {
            inserted = curActions.insertText(marker, curActions.captureInsertion()) === true
          }
        } catch (e) { inserted = false }
        if (!inserted) {
          const cur = draftOf()
          setText(cur.trim() ? cur + '\n' + marker : marker)
        }
        curStore.set(false)
        focusEditor()
      }
```

</details>

**依据 2 · 源码核查**：[src/server/http/api-router.js:145-149](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/server/http/api-router.js#L145-L149)

先识别初始默认值再比较。

```text
        layoutMode: normalizeLayoutMode(s.layoutMode),
        locale: normalizeLocale(s.locale),
        pickerSendOnClick: s.pickerSendOnClick !== false,
        pickerAttachImage: s.pickerAttachImage === true,
        ...recognizeSettingsPayload(s),
```

**依据 3 · 源码核查**：[src/client/picker/MemeBoard.js:516-526](https://github.com/yyh-001/dsh-meme/blob/65de1a2433616aabfe4b7a6b9788876e6ec018ee/src/client/picker/MemeBoard.js#L516-L526)

已登记图像才会出现在收藏或最近筛选，是复用场景的直接材料。

<details>
<summary>查看原文（11行）</summary>

```text
  const pinnedMemes = React.useMemo(() => {
    const out = []
    for (const k of pinnedKeys) {
      const hit = memeByKey.get(k)
      if (hit) out.push(hit)
    }
    return out
  }, [pinnedKeys, memeByKey])

  const pinnedSet = React.useMemo(() => new Set(pinnedKeys), [pinnedKeys])
  const modeBase = mode === 'recent' ? recentMemes : (mode === 'pinned' ? pinnedMemes : data.memes)
```

</details>

#### 缺口

- 没有重复配图用户的同任务可用性记录
  **影响**：无法量化节省或判定确认提示必要性
  **进一步探讨**：对照同会话、同素材和同验收要求的完成时间、错误数和恢复动作

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
