# 更好的右键

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[ab40cce](https://github.com/baihejiangnan/dsh-session-context-menu/tree/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/baihejiangnan/dsh-session-context-menu)
<!-- END META -->

> **功能**：为 DeepSeek Harness 桌面封装增加会话、工作区、链接、选区和输入框的上下文菜单。

> **亮点**：同一右键菜单聚合上下文操作并优先复用宿主已有管理能力。[Q01](#research-q01)

> **主要限制**：永久删除先处理磁盘再清其余状态，客户端不读回全部结果。删除处理器的请求检查与宿主的实际鉴权需要分别核对。[Q02](#research-q02)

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
  - [Q01 · 右键如何判定对象并派发到对应宿主操作？](#detail-section-11)
  - [Q02 · 永久删除的状态变化和失败边界在哪里？](#detail-section-12)
  - [Q03 · 在什么情况下值得试用，哪些回执能降低误操作？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在桌面封装中经常管理会话或处理正文选区的用户，希望在对象附近直接完成操作。

使用宿主行尾菜单、工作区 UI 和原有编辑快捷键。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 右键上下文 | 重命名归档与文本操作 | 宿主 DOM 或服务必须可用 |
| 永久删除 | 删除匹配 JSONL 会话 | 需要用户确认，异常状态应回读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容桌面壳和宿主 UI | 必需 | 监听上下文及取行信息 | 使用原宿主菜单 |
| JSONL 持久化与宿主服务 | 按操作 | 永久删除会话 | 拒绝无法确认的会话 |
| 宿主系统默认浏览器与打开程序 | 打开外链时 | 由运行宿主打开 HTTP/S 页面 | 返回处理失败或改用客户端手工打开 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户准备隔离会话 | 标记不同 ID |
| 试用 | 重复执行非破坏操作 | 对照实际会话 |
| 退出 | 用户停用后回查 | 官方菜单可操作 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 桌面壳环境 | 选择两个样例 | 耗时未测 |
| 持续 | 宿主处理事件 | 复核目标操作 | 操作差异依宿主 |
| 恢复 | 原件或备份 | 回查目录和界面 | 删除恢复未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 菜单聚合 | 覆盖多类 DOM 上下文 | 节省的实际操作 |
| 持久删除 | 尝试磁盘及投影清理 | 竞态和残留实测 |

> **思考**：永久删除先处理磁盘再清其余状态，客户端不读回全部结果。删除处理器的请求检查与宿主的实际鉴权需要分别核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一右键菜单聚合上下文操作并优先复用宿主已有管理能力。[Q01](#research-q01)

宿主和客户端双入口都提供清理，路径检查与编排逻辑独立于菜单。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

永久删除先处理磁盘再清其余状态，客户端不读回全部结果。删除处理器的请求检查与宿主的实际鉴权需要分别核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先试非破坏性的归档、重命名和复制，明确核对会话 ID。与原操作冲突就停用。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定代码确认菜单及会话持久路径；未执行宿主、删除或兼容验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/client.js、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定代码核对菜单、外链和删除路由。没有运行任何目标程序、外链、请求或删除，也未核实宿主 Web server 的默认鉴权政策。
- 下一步：用同名会话与失败回执对比宿主按钮、上下文菜单和退出。[Q03](#research-q03)

**分析版本**

- **仓库**：[baihejiangnan/dsh-session-context-menu](https://github.com/baihejiangnan/dsh-session-context-menu)
- **版本号**：0.2.14（[固定提交 ab40cce](https://github.com/baihejiangnan/dsh-session-context-menu/tree/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f)）
- **版本日期**：2026-09-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别回显磁盘删除和视图清理，可能降低错误理解和重复操作。[Q03](#research-q03)

用同名会话与失败回执对比宿主按钮、上下文菜单和退出。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1017 | 893 | 52 | — |
| .md | source | 2 | 335 | — | — | 3779 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/baihejiangnan/dsh-session-context-menu/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/baihejiangnan/dsh-session-context-menu/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/baihejiangnan/dsh-session-context-menu/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：桌面封装用户可否在同一右键菜单完成会话操作，同时保留宿主原始处理与可预期退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 右键如何判定对象并派发到对应宿主操作？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在桌面封装里经常在多个会话重命名、归档或复制路径的人，可从当前对象右键访问原本位于行按钮或工作区入口的动作。客户端优先尊重已经处理的 contextmenu，识别会话、工作区、编辑器、选区或链接后才阻止原菜单，并按上下文展示。会话重命名和归档分别以官方按钮及菜单标签为第一路径，否则用已识别记录调用宿主服务。两路均依赖宿主。官方按钮改名或 DOM 结构改变时可能失效，选择器使用标题和可访问性标签也意味着同名行需要重点检查。相较宿主原有按钮，它聚合入口和选区操作，官方 rename 与 archive 的业务能力仍来自宿主。

链接菜单经客户端筛选并送到宿主外链路由，客户端会读回响应并提示失败。客户端和后端都仅允许 HTTP/S，其它协议在这条菜单操作不受支持；后端以当前操作系统打开默认浏览器。进程已发起只表示系统接到了指令，不保证页面完成装载。该路由依赖实际宿主系统的图形会话和可用打开程序，不能让运行在另一台机器的宿主启动用户本机浏览器。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:147-175](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L147-L175)

定位官方按钮和菜单文本。

<details>
<summary>查看原文（29行）</summary>

```text
    function officialAction(row) {
      const direct = [...row.querySelectorAll('button[aria-label]')].find(isAction)
      if (direct) return direct
      const title = [...row.querySelectorAll("span")].find((node) => node.children.length === 0 && node.textContent?.trim())?.textContent?.trim()
      return [...document.querySelectorAll('button[aria-label]')].find((button) => {
        if (!isAction(button)) return false
        return !title || (button.getAttribute("aria-label") || "").includes(title)
      })
    }

    async function officialSelect(row, labels, failureMessage) {
      let action = officialAction(row)
      if (!action) {
        row.dispatchEvent(new MouseEvent("mouseover", { bubbles: true, clientX: row.getBoundingClientRect().left + 8, clientY: row.getBoundingClientRect().top + 8 }))
        await new Promise((resolve) => requestAnimationFrame(() => requestAnimationFrame(resolve)))
        action = officialAction(row)
      }
      if (!action) throw new Error(t("officialSessionActionUnavailable"))
      action.click()
      setTimeout(() => {
        const item = [...document.querySelectorAll('[role="menuitem"]')].find((node) =>
          labels.some((label) => label.test(node.textContent?.trim() || "")),
        )
        if (!item) {
          toast(failureMessage)
          return
        }
        item.click()
      }, 0)
```

</details>

**依据 2 · 源码核查**：[lib/client.js:410-433](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L410-L433)

重命名与归档的宿主服务回退。

<details>
<summary>查看原文（24行）</summary>

```text
    async function renameSession(sessions, row, session) {
      if (officialAction(row)) {
        await officialSelect(row, [/^重命名$/i, /^rename$/i], t("officialRenameUnavailable"))
        return
      }
      if (!session) throw new Error(t("sessionUnknown"))
      const title = globalThis.prompt(t("renameSession"), session.displayTitle || session.title || "")
      if (title === null || title.trim() === (session.title || session.displayTitle)) return
      if (!title.trim()) throw new Error(t("sessionNameEmpty"))
      const binding = sessions.binding(session.id)
      if (!binding) throw new Error(t("sessionServiceUnavailable"))
      const result = await binding.session.rename(title.trim())
      if (!result.ok) throw new Error(result.error?.message || t("renameFailed"))
      toast(t("sessionRenamed"))
    }

    async function archiveSession(workspaces, row, session) {
      if (officialAction(row)) {
        await officialSelect(row, [/^归档会话$/i, /^archive( session)?$/i], t("officialArchiveUnavailable"))
        return
      }
      if (!session) throw new Error(t("sessionUnknown"))
      await workspaces.archiveSession(session.id)
      toast(t("sessionArchived"))
```

</details>

**依据 3 · 源码核查**：[lib/client.js:607-622](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L607-L622)

只对可识别上下文捕获。

<details>
<summary>查看原文（16行）</summary>

```text
      const onContextMenu = (event) => {
        if (event.defaultPrevented) return
        const row = rowFrom(event.target)
        const domSessionWorkspace = row && workspaceFrom(event.target, workspaces)
        const session = row && resolveSession(sessions, row, domSessionWorkspace?.workspace)
        const resolvedWorkspace = domSessionWorkspace?.workspace || workspaceForSession(workspaces, session)
        const sessionWorkspace = resolvedWorkspace ? { workspace: resolvedWorkspace } : null
        const workspaceTarget = !row && workspaceFrom(event.target, workspaces)
        const editable = editableFrom(event.target)
        const selection = selectedText(editable).trim()
        const link = event.target instanceof Element ? event.target.closest("a[href]") : null
        const surface = selectionSurface(event.target)
        if (!row && !workspaceTarget && !editable && !selection && !link && !surface) return
        event.preventDefault()
        event.stopPropagation()
        close()
```

</details>

**依据 4 · 源码核查**：[lib/client.js:653-678](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L653-L678)

工作区、会话和扩展动作的具体入口。

<details>
<summary>查看原文（26行）</summary>

```text
          }
          if (session) add(root, t("copySessionId"), () => copy(session.id, t("copiedSessionId")))

          split(root)
          add(root, t("forkSession"), () => forkSession(sessions, row, session))

          const extensions = session
            ? registeredExtensions.filter((entry) => entry.visible?.({ session, row }) !== false)
            : []
          if (extensions.length) {
            split(root)
            for (const entry of extensions) add(root, entry.label || entry.id, () => entry.run({ session, row, sessions, workspaces, close }))
          }
          split(root)
          add(root, t("refresh"), () => globalThis.location.reload(), "Ctrl+R")
        } else if (workspaceTarget) {
          const workspace = workspaceTarget.workspace
          add(root, t("newSession"), () => uiWorkspace.startSession(workspace.workspaceId))
          add(root, t("openInExplorer"), () => openInExplorer(workspace.path))
          split(root)
          add(root, t("renameWorkspace"), () => officialWorkspaceSelect(
            workspaceTarget.row,
            [/^重命名$/i, /^rename$/i],
            t("officialWorkspaceRenameUnavailable"),
          ))
          add(root, t("copyWorkspacePath"), () => copy(workspace.path, t("copiedWorkspacePath")))
```

</details>

**依据 5 · 源码核查**：[lib/client.js:350-371](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L350-L371)

筛选链接、调用后端、处理结果。

<details>
<summary>查看原文（22行）</summary>

```text
    function externalUrl(value) {
      try {
        const url = new URL(value)
        return url.protocol === "http:" || url.protocol === "https:" ? url.href : null
      } catch {
        return null
      }
    }

    async function openExternalUrl(value) {
      const url = externalUrl(value)
      if (!url) throw new Error(t("openFailed", { reason: t("invalidLink") }))
      const response = await fetch("/dsh-session-context-menu/open-url", {
        method: "POST",
        headers: { "content-type": "application/json" },
        body: JSON.stringify({ url }),
      })
      let result = null
      try { result = await response.json() } catch {}
      if (!response.ok || !result?.ok) {
        throw new Error(t("openFailed", { reason: result?.error || `HTTP ${response.status}` }))
      }
```

</details>

**依据 6 · 源码核查**：[lib/index.js:52-82](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L52-L82)

后端筛选和操作系统进程语义。

<details>
<summary>查看原文（31行）</summary>

```text
function safeWebUrl(value) {
  if (typeof value !== "string") return null
  try {
    const url = new URL(value)
    return url.protocol === "http:" || url.protocol === "https:" ? url.href : null
  } catch {
    return null
  }
}

function spawnDetached(command, args) {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, { detached: true, stdio: "ignore", windowsHide: true })
    child.once("error", reject)
    child.once("spawn", () => {
      child.unref()
      resolve()
    })
  })
}

async function openUrl(url) {
  if (process.platform === "win32") {
    await spawnDetached("rundll32.exe", ["url.dll,FileProtocolHandler", url])
    return
  }
  if (process.platform === "darwin") {
    await spawnDetached("open", [url])
    return
  }
  await spawnDetached("xdg-open", [url])
```

</details>

**依据 7 · 源码核查**：[lib/index.js:245-262](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L245-L262)

实际路由分流和失败处理。

<details>
<summary>查看原文（18行）</summary>

```text
  const disposeOpenUrlRoute = ctx.webServer.register({
    kind: "exact",
    path: OPEN_URL_ROUTE,
    handler: async (request, response) => {
      if (request.method !== "POST") return respond(response, 405, { ok: false, error: "method-not-allowed" })
      const validation = isSameOriginJsonRequest(request)
      if (!validation.ok) return respond(response, validation.status, { ok: false, error: validation.error })
      let body
      try { body = await readJsonBody(request) } catch { return respond(response, 400, { ok: false, error: "bad-request" }) }
      const url = safeWebUrl(body?.url)
      if (!url) return respond(response, 400, { ok: false, error: "invalid-url" })
      try {
        await openUrl(url)
        respond(response, 200, { ok: true })
      } catch (error) {
        ctx.logger.warn(`[dsh-session-context-menu] failed to open URL ${url}:`, error)
        respond(response, 500, { ok: false, error: "open-url-failed" })
      }
```

</details>

#### 缺口

- 未在不同桌面壳或同名会话中执行
  **影响**：无法确认选择器跨 UI 版本准确
  **进一步探讨**：构造两条不同 ID 同标题会话并在支持的桌面壳验证只改目标

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 永久删除的状态变化和失败边界在哪里？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

客户端以标题发确认，在确认后发起宿主删除请求。服务端只处理能从持久列表定位的非子代理 JSONL 会话，并做 ID、根路径和会话目录名核查。随后请求取消 Agent，等待空闲或 15 秒上限，退出当前运行态，才多次删除目录并检查是否仍存在。这个上限不能代替事务性的停止证明。磁盘删除后再清理投影、归档过渡和工作区关系，这些后续失败作为 warning，所以成功也可能有 UI 残留。客户端发送后未结构化处理响应警告，出现空白或残留需要单独读回。普通管理优先用宿主归档，避免将确认当作撤销能力。

删除由宿主精确路由处理，要求 POST、JSON 内容类型、同源头比对和符合规则的会话 ID；Origin 与 Host 均存在时执行相等核对。这只说明请求形状，不能据此声称应用层鉴权。注册后的 mutationTail 将本插件同一实例的删除操作串行，前一项拒绝不阻塞下一个；它无法涵盖插件外部并发编辑。客户端确认对话框没有在此处形成服务端预览令牌或调用主体的绑定，入口也未显示单独声明的路由授权参数。宿主 Web server 的默认鉴权或部署政策尚未核实，本轮不下远端可访问结论。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:436-452](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L436-L452)

确认与请求，错误由客户端吞掉。

<details>
<summary>查看原文（17行）</summary>

```text
    async function deleteSession(session) {
      if (!session) throw new Error(t("sessionUnknown"))
      const title = session.displayTitle || session.title || session.id
      const confirmed = await confirmDialog({
        title: t("deleteSessionDialogTitle"),
        message: t("deleteSessionConfirm", { title }),
        confirmLabel: t("confirmDelete"),
        cancelLabel: t("cancel"),
      })
      if (!confirmed) return
      try {
        await fetch("/dsh-session-context-menu/delete", {
          method: "POST",
          headers: { "content-type": "application/json" },
          body: JSON.stringify({ sessionId: session.id }),
        })
      } catch {}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:85-111](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L85-L111)

有限等待与活动会话脱离。

<details>
<summary>查看原文（27行）</summary>

```text
async function stopAgent(agent) {
  if (!agent) return
  if (typeof agent.cancel === "function") {
    try { agent.cancel({ kind: "user" }, { keepInbox: true }) } catch {}
  }
  if (typeof agent.whenIdle === "function") {
    await new Promise((resolve) => {
      const timer = setTimeout(resolve, 15_000)
      Promise.resolve(agent.whenIdle()).then(
        () => { clearTimeout(timer); resolve() },
        () => { clearTimeout(timer); resolve() },
      )
    })
  }
}

async function detachLiveSession(ctx, sessionId) {
  const sessions = ctx.get("sessions")
  const session = sessions?.get?.(sessionId)
  if (!session) return false
  if (typeof sessions.flush === "function") {
    try { await sessions.flush(session) } catch {}
  }
  const entry = sessions.store?.get?.(sessionId)
  if (!entry) return false
  if (typeof sessions.detachEntered === "function") sessions.detachEntered(entry)
  else sessions.store.delete(sessionId)
```

</details>

**依据 3 · 源码核查**：[lib/index.js:141-152](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L141-L152)

路径和目标名检查。

<details>
<summary>查看原文（12行）</summary>

```text
function safeSessionDirectory(location, sessionId) {
  const dshHome = process.env.DSH_HOME
  if (!dshHome) throw new Error("DSH_HOME is unavailable")
  const sessionsRoot = resolve(dshHome, "sessions")
  const sessionDir = resolve(dirname(location.path))
  const fromRoot = relative(sessionsRoot, sessionDir)
  const outsideRoot = !fromRoot || fromRoot === ".." || fromRoot.startsWith(`..${sep}`) || isAbsolute(fromRoot)
  if (outsideRoot || basename(sessionDir) !== sessionId) {
    throw new Error(`refusing unsafe session directory: ${sessionDir}`)
  }
  return sessionDir
}
```

</details>

**依据 4 · 源码核查**：[lib/index.js:170-210](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L170-L210)

持久删除及后续带警告的处理。

<details>
<summary>查看原文（41行）</summary>

```text
async function removeAndVerify(sessionDir) {
  for (let attempt = 0; attempt < 3; attempt += 1) {
    await rm(sessionDir, { recursive: true, force: true })
    await new Promise((resolve) => setImmediate(resolve))
  }
  if (existsSync(sessionDir)) throw new Error(`session directory still exists: ${sessionDir}`)
}

async function deleteSession(ctx, sessionId) {
  const header = (await ctx.sessionPersistence.list()).find((item) => item.id === sessionId)
  if (!header) throw new Error("session not found")
  if (header.origin === "subagent") throw new Error("subagent session cannot be deleted directly")
  const location = ctx.sessionPersistence.locate(header)
  if (location?.kind !== "jsonl" || typeof location.path !== "string") {
    throw new Error("session does not use deletable JSONL persistence")
  }
  const sessionDir = safeSessionDirectory(location, sessionId)
  await stopAgent(ctx.agents.get(sessionId))
  const detached = await detachLiveSession(ctx, sessionId)

  await removeAndVerify(sessionDir)
  const warnings = []
  try { await removeProjection(ctx, sessionId) } catch (error) {
    warnings.push("projection-cleanup-failed")
    ctx.logger.warn(`[dsh-session-context-menu] failed to clean projection ${sessionId}:`, error)
  }
  await removeAndVerify(sessionDir)

  // Preserve the official UI transition only after durable deletion succeeds:
  // another selected session stays open; deleting the current one clears into
  // the default New Session view.
  try { await archiveForTransition(ctx, sessionId) } catch (error) {
    warnings.push("archive-transition-failed")
    ctx.logger.warn(`[dsh-session-context-menu] failed to transition deleted session ${sessionId}:`, error)
  }
  try { await removeWorkspaceAccounting(ctx, sessionId) } catch (error) {
    warnings.push("workspace-cleanup-failed")
    ctx.logger.warn(`[dsh-session-context-menu] failed to clean workspace accounting ${sessionId}:`, error)
  }

  return { ok: true, removed: true, detached, warnings }
```

</details>

**依据 5 · 源码核查**：[lib/index.js:39-50](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L39-L50)

同源 JSON 判断实现。

<details>
<summary>查看原文（12行）</summary>

```text
function isSameOriginJsonRequest(request) {
  const contentType = request.headers?.["content-type"] || ""
  if (!/^application\/json(?:\s*;|$)/i.test(contentType)) return { ok: false, status: 415, error: "unsupported-media-type" }
  const origin = request.headers?.origin
  const host = request.headers?.host
  if (origin && host) {
    let sameOrigin = false
    try { sameOrigin = new URL(origin).host === host } catch {}
    if (!sameOrigin) return { ok: false, status: 403, error: "cross-origin-request" }
  }
  return { ok: true }
}
```

</details>

**依据 6 · 源码核查**：[lib/index.js:213-243](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L213-L243)

精确路由、会话参数检查和串行队列范围。

<details>
<summary>查看原文（31行）</summary>

```text
export function apply(ctx) {
  let mutationTail = Promise.resolve()
  const withMutationLock = (operation) => {
    const result = mutationTail.then(operation, operation)
    mutationTail = result.then(() => undefined, () => undefined)
    return result
  }

  const disposeDeleteRoute = ctx.webServer.register({
    kind: "exact",
    path: DELETE_ROUTE,
    handler: async (request, response) => {
      if (request.method !== "POST") return respond(response, 405, { ok: false, error: "method-not-allowed" })
      const validation = isSameOriginJsonRequest(request)
      if (!validation.ok) return respond(response, validation.status, { ok: false, error: validation.error })
      let body
      try { body = await readJsonBody(request) } catch { return respond(response, 400, { ok: false, error: "bad-request" }) }
      const sessionId = body?.sessionId
      if (typeof sessionId !== "string" || !SESSION_ID_RE.test(sessionId)) {
        return respond(response, 400, { ok: false, error: "invalid-session-id" })
      }
      return withMutationLock(async () => {
        try {
          respond(response, 200, await deleteSession(ctx, sessionId))
        } catch (error) {
          ctx.logger.warn(`[dsh-session-context-menu] failed to delete session ${sessionId}:`, error)
          respond(response, 500, { ok: false, error: "delete-failed" })
        }
      })
    },
  })
```

</details>

#### 缺口

- 未在真实运行中测删除与后台写入的竞态
  **影响**：不能保证某个失败时目录、投影和 UI 同步
  **进一步探讨**：只在获授权的隔离副本核查停机、残留和恢复，避免触及真实会话

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 在什么情况下值得试用，哪些回执能降低误操作？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

只想减少桌面封装的重命名或归档点击，可以先在隔离配置用同名会话测试一次，核对操作落点和关闭后官方菜单能恢复。普通浏览器不属于作者的支持范围。源代码清理全局事件和样式，但宿主/客户端都需分别回读退出。误选会话、样式冲突或菜单事件吞掉原操作时解除加载，沿用官方按钮；永久删除只在明确授权且有可检查副本时验证。现有宿主响应含 removed、detached 和 warnings，前端却不读。若前端能分别展示持久状态、仍有警告的清理和可回官方归档的选项，可能减少把刷新后的消失当完整删除。测试两种失败状态下用户能否准确解释磁盘和投影，若没有降低误判就不推广。

外链另在桌面壳支持范围中使用公开测试页，客户端应能报告不受支持的协议或服务失败；验证后端默认浏览器确实启动和打开目标页，需要观察运行宿主的桌面，而不能只读 HTTP 成功。若不同用途的用户与宿主不在同一台机器，不开外链委托。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:190-210](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L190-L210)

区分磁盘效果与后续各警告。

<details>
<summary>查看原文（21行）</summary>

```text
  await removeAndVerify(sessionDir)
  const warnings = []
  try { await removeProjection(ctx, sessionId) } catch (error) {
    warnings.push("projection-cleanup-failed")
    ctx.logger.warn(`[dsh-session-context-menu] failed to clean projection ${sessionId}:`, error)
  }
  await removeAndVerify(sessionDir)

  // Preserve the official UI transition only after durable deletion succeeds:
  // another selected session stays open; deleting the current one clears into
  // the default New Session view.
  try { await archiveForTransition(ctx, sessionId) } catch (error) {
    warnings.push("archive-transition-failed")
    ctx.logger.warn(`[dsh-session-context-menu] failed to transition deleted session ${sessionId}:`, error)
  }
  try { await removeWorkspaceAccounting(ctx, sessionId) } catch (error) {
    warnings.push("workspace-cleanup-failed")
    ctx.logger.warn(`[dsh-session-context-menu] failed to clean workspace accounting ${sessionId}:`, error)
  }

  return { ok: true, removed: true, detached, warnings }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:446-452](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L446-L452)

客户端未显示状态。

```text
      try {
        await fetch("/dsh-session-context-menu/delete", {
          method: "POST",
          headers: { "content-type": "application/json" },
          body: JSON.stringify({ sessionId: session.id }),
        })
      } catch {}
```

**依据 3 · 源码核查**：[lib/client.js:726-739](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/client.js#L726-L739)

卸载移除监听、样式和菜单。

<details>
<summary>查看原文（14行）</summary>

```text
      document.addEventListener("contextmenu", onContextMenu, true)
      document.addEventListener("pointerdown", outside, true)
      document.addEventListener("keydown", keyboard, true)
      let disposed = false
      return () => {
        if (disposed) return
        disposed = true
        close(); document.querySelector(".dshcm-dialog-backdrop")?.querySelector("[data-cancel]")?.click(); style.remove()
        document.removeEventListener("contextmenu", onContextMenu, true)
        document.removeEventListener("pointerdown", outside, true)
        document.removeEventListener("keydown", keyboard, true)
        if (extensionsRegistry[LEASE]) extensionsRegistry[LEASE](-1)
        else if (globalThis[KEY] === extensionsRegistry && !extensionsRegistry.list().length) delete globalThis[KEY]
      }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:62-82](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L62-L82)

只保证收到 spawn 事件，载体是系统打开程序。

<details>
<summary>查看原文（21行）</summary>

```text
function spawnDetached(command, args) {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, { detached: true, stdio: "ignore", windowsHide: true })
    child.once("error", reject)
    child.once("spawn", () => {
      child.unref()
      resolve()
    })
  })
}

async function openUrl(url) {
  if (process.platform === "win32") {
    await spawnDetached("rundll32.exe", ["url.dll,FileProtocolHandler", url])
    return
  }
  if (process.platform === "darwin") {
    await spawnDetached("open", [url])
    return
  }
  await spawnDetached("xdg-open", [url])
```

</details>

**依据 5 · 源码核查**：[lib/index.js:245-262](https://github.com/baihejiangnan/dsh-session-context-menu/blob/ab40ccedd79f36961fddfe5adf0a99cbe489ab6f/lib/index.js#L245-L262)

外链拒绝和系统调用失败被区分。

<details>
<summary>查看原文（18行）</summary>

```text
  const disposeOpenUrlRoute = ctx.webServer.register({
    kind: "exact",
    path: OPEN_URL_ROUTE,
    handler: async (request, response) => {
      if (request.method !== "POST") return respond(response, 405, { ok: false, error: "method-not-allowed" })
      const validation = isSameOriginJsonRequest(request)
      if (!validation.ok) return respond(response, validation.status, { ok: false, error: validation.error })
      let body
      try { body = await readJsonBody(request) } catch { return respond(response, 400, { ok: false, error: "bad-request" }) }
      const url = safeWebUrl(body?.url)
      if (!url) return respond(response, 400, { ok: false, error: "invalid-url" })
      try {
        await openUrl(url)
        respond(response, 200, { ok: true })
      } catch (error) {
        ctx.logger.warn(`[dsh-session-context-menu] failed to open URL ${url}:`, error)
        respond(response, 500, { ok: false, error: "open-url-failed" })
      }
```

</details>

#### 缺口

- 缺真实界面验收及回执实验
  **影响**：无法量化点击和误操作的变化
  **进一步探讨**：在合成会话比较原菜单、当前信息与改进回执

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
