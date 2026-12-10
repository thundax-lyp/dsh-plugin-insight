# 古法编程

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[e7f6a33](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/tree/e7f6a332fee033f0018955e847a1a1fe65f739d3)

<!-- BEGIN META -->
[![GitHub ★ 51](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=51&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liujiangnanchenjbguo/dsh-gufa-code) [![npm 30d 23,562](https://img.shields.io/static/v1?label=npm+30d&message=23%2C562&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gufa-code) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-gufa-code)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中提供带 Monaco 编辑器、文件树、Git 与终端的工作台，并停靠原生会话。

> **亮点**：[Q01](#research-q01) 同屏结合已有会话与项目编辑。[Q02](#research-q02) 文件读取、保存和冲突有真实 Host 接线。

> **主要限制**：[Q02](#research-q02) 版本检查是有条件的，热替换可能保留旧实现。[Q03](#research-q03) 终端和外部 SSH 权限要另外核对。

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
  - [Q01 · 开发者能否在同一个工作区手改代码并继续原 DSH 会话？](#detail-section-11)
  - [Q02 · 手改与 Agent 同时写文件时，冲突和更新如何处理？](#detail-section-12)
  - [Q03 · 工作区权限、真实终端和 SSH 需要什么？](#detail-section-13)
  - [Q04 · 什么时候值得试用，如何判断少切工具有实际收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者亲手编辑项目文件，并让 DSH 在同一工作区核阅和解释修改。

用原编辑器处理工作区，手工在 DSH 与 Git 之间切换。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 代码编辑 | 读写项目文件和查看差异 | 仅登记目录 |
| 原生会话 | 继续宿主会话 | Web 合适槽位 |
| 终端 | 管理本地 PTY | 宿主服务与连接要求 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、Host 和连接 | 是 | 注册与读取项目 | 退回原生会话 |
| 项目目录及权限 | 编辑时 | 文件和 Git | 检查路径 |
| 宿主 PTY 与远程配置 | 按操作 | 终端与 SSH | 只编辑文件 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 进入 | 由会话打开工作区 | 路径和会话一致 |
| 编辑 | 保存后核对 diff | 错误时重新确认版本 |
| 退出 | 返回经典模式 | 查看进程与磁盘 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 前端加载 | 检查版本与目录 | 耗时未测 |
| 持续 | 编辑器与模型或 PTY | 核对冲突和状态 | 内存未测 |
| 恢复 | 必要时重新加载 | 回原编辑器 | 完整清理未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 少切工具 | 界面与原会话联动 | 时间节省 |
| 便于核对文件 | 真实版本和保存接口 | 并发冲突表现 |

> **思考**：[Q02](#research-q02) 版本检查是有条件的，热替换可能保留旧实现。[Q03](#research-q03) 终端和外部 SSH 权限要另外核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 同屏结合已有会话与项目编辑。[Q02](#research-q02) 文件读取、保存和冲突有真实 Host 接线。

[Q02](#research-q02) 临时文件替换与版本比对边界不同。[Q03](#research-q03) 长连接有额外宿主要求。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 版本检查是有条件的，热替换可能保留旧实现。[Q03](#research-q03) 终端和外部 SSH 权限要另外核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 以合成工程试编辑，先核对文件和宿主会话再考虑大项目。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码验证了 IDE 覆盖层、工作区接口及代表性的保存和 PTY。未运行固定插件。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、client.js、README.md、host/fs.js、host/context.js、host/terminal.js、host/ssh.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Host、Web、代表性文件与终端。未运行、不做远程连接。
- 下一步：[Q04](#research-q04) 检查保存、差异、会话和退出后的状态。

**分析版本**

- **仓库**：[liujiangnanchenjbguo/dsh-gufa-code](https://github.com/liujiangnanchenjbguo/dsh-gufa-code)
- **版本号**：1.3.237（[固定提交 e7f6a33](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/tree/e7f6a332fee033f0018955e847a1a1fe65f739d3)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同任务比较实际保存、冲突和切换次数，判断是否节约交付时间。

[Q04](#research-q04) 检查保存、差异、会话和退出后的状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 36 | 43583 | 37568 | 4465 | — |
| .md | source | 12 | 1573 | — | — | 27832 |
| .mjs | source | 12 | 4445 | 3907 | 254 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：使用 DSH 的开发者如何在同窗口编辑代码并保留原有会话与文件权限？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 开发者能否在同一个工作区手改代码并继续原 DSH 会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合主要亲手编辑、用 DSH 查证或复核的开发者。原流程是外部编辑器打开目录，DSH 通过其工作区或终端沟通，再回 Git 查看差异。合格结果要求编辑到了正确目录，真实差异与用户意图一致，原有会话继续可用。

固定根包 Cordis 挂载 Host 模块和立即加载的 Web。浏览器从会话头部注册进入 IDE 的入口，再用覆盖层组合编辑和官方会话；README 明确可以返回经典视图。Host 用项目白名单与一组真实文件、终端和 Git 接口支持它。增加的是一组与 DSH 同屏且可复核的编辑路径，原生会话的模型、审批和记录仍属于宿主。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:19-26](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/package.json#L19-L26)

根 Host 和 Web 出口。

```text
  "main": "./index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": [
```

**依据 2 · 源码核查**：[cordis.patch.yml:6-8](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/cordis.patch.yml#L6-L8)

挂载根组件。

```text
- insert:
    - id: dsh-gufa-code
      name: 'dsh-gufa-code'
```

**依据 3 · 源码核查**：[index.js:40-63](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/index.js#L40-L63)

实际 Host 模块注册。

<details>
<summary>查看原文（24行）</summary>

```text
export const name = 'dsh-gufa-code'
export const inject = ['webServer', 'connection']

/** @param {import('@deepseek-ai/cordis').Context} ctx */
export function apply(ctx) {
  const router = createRouter(ctx)
  const env = { ctx, projects: new ProjectRegistry() }
  let generation = 0

  const load = async () => {
    const current = ++generation
    const { scope, registrar } = router.createScope()
    for (const file of existingModuleFiles()) {
      const url = new URL(`./host/${file}`, import.meta.url)
      url.searchParams.set('gufa', String(current))
      const module = await import(url.href)
      if (typeof module.register === 'function') module.register(registrar, env)
    }
    router.installScope(scope)
  }

  router.setReloader(load, hostSignature)
  router.mount()
}
```

</details>

**依据 4 · 源码核查**：[client.js:18209-18236](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/client.js#L18209-L18236)

会话头部和覆盖层。

<details>
<summary>查看原文（28行）</summary>

```text
    try {
      ctx.inject(['slots'], (scope) => {
        scope.slots.inject('conversation.session.header.utilities', () => scope.slots.register({
          name: 'conversation.session.header.utilities',
          id: 'gufa-code-entry',
          order: -100,
        }, G.GufaHeaderEntry))
      })
    } catch (error) {
      console.error('[gufa-code] 聊天头部入口注册失败', error)
    }

    // 面板注册：入口注入到工作区行的「...」菜单里（DSH 未提供该菜单的 slot）。
    ctx.inject(['slots'], (scope) => {
      // main key 仅作安全网：若侧边栏把主面板切到 gufa-code（点击拦截失效时），
      // MainRedirect 会立刻进入覆盖层并把主视图还原成官方会话。
      scope.slots.inject('main', () => scope.slots.register({
        name: 'main',
        key: G.PANEL_ID,
      }, G.MainRedirect))
      // 全屏 IDE 覆盖层：官方会话面板在底下保持挂载，右侧 AI 栏由 60-dock 停靠复用。
      scope.slots.inject('shell.overlay', () => scope.slots.register({
        name: 'shell.overlay',
        id: 'gufa-code-overlay',
        order: 100,
      }, G.OverlayHost))
    })
  },
```

</details>

**依据 5 · 作者声明**：[README.md:6-14](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/README.md#L6-L14)

作者描述工作台面板及宿主关系。

```text
## 这是什么

一个 DSH 插件。点工作区行「…」菜单里的 **古法编程** 后，主面板切换成一个三栏 IDE：

- **左**：活动栏 + 资源管理器 / 全局搜索 / 源代码管理 / SSH / 终端；
- **中**：Monaco 编辑器（标签页、面包屑、状态栏、两文件对比、Git diff、⌘+点击/F12 跳转定义；系统内置 API 如 `parseInt` 会打开 TypeScript lib 的只读标签；会话里的文件引用 chip 点击直接跳到古法编辑器对应行）；
- **右**：**官方 DSH 会话面板原样停靠** —— 工具调用、自动读写文件、审批弹窗、斜杠命令、上下文引用、会话历史都还在。

从哪个工作区点进来，IDE 就打开哪个工作区，右侧也自动是你在这个工作区正在聊的那个会话。
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 手改与 Agent 同时写文件时，冲突和更新如何处理？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

文件读取从已登记项目解析目标，普通文本才返回正文；大文件或二进制有标识。保存会先读取当前文件并计算 revision，带预期版本且不一致时回冲突。写入使用临时文件加 rename，使目标替换需要完整新文件。预期版本字段为可选且检查到交换间有等待，源码不能证明所有调用者以及并发写作都受原子版本条件保护。正常编辑仍要按 UI 的真实调用和文件状态核对，不能以 README 里有刷新声称推断所有时序。

Host 热加载以模块 mtime 作为签名，先组建完整 scope 后替换并清理旧 scope。已有工作路由时新一代失败仍可提供旧作用域，此失败签名会被记住。界面打开不能确认实际加载新世代。插件不是用这个机制无损迁移所有长连接和未保存草稿。

#### 证据与依据

**依据 1 · 源码核查**：[host/fs.js:535-559](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/fs.js#L535-L559)

文本、二进制、大小和版本读取。

<details>
<summary>查看原文（25行）</summary>

```text
  router.method('fs.read', async (body) => {
    const root = await projectOf(env, body)
    const absolute = await resolveProjectPath(root, body.path)
    const info = await stat(absolute)
    if (!info.isFile()) throw new ApiError('not-file', '不是文件', 400)
    const tooLarge = info.size > TEXT_LIMIT
    const handle = await open(absolute, 'r')
    try {
      const buffer = Buffer.alloc(Math.min(info.size, tooLarge ? 4096 : TEXT_LIMIT))
      const { bytesRead } = await handle.read(buffer, 0, buffer.length, 0)
      const bytes = buffer.subarray(0, bytesRead)
      const binary = bytes.includes(0)
      return {
        path: relativePath(root, absolute),
        content: binary || tooLarge ? '' : bytes.toString('utf8'),
        revision: revisionOf(bytes, info.mtimeMs),
        size: info.size,
        mtimeMs: info.mtimeMs,
        binary,
        tooLarge,
        language: languageOf(body.path),
      }
    } finally {
      await handle.close()
    }
```

</details>

**依据 2 · 源码核查**：[host/fs.js:562-590](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/fs.js#L562-L590)

可选版本比对与临时文件替换。

<details>
<summary>查看原文（29行）</summary>

```text
  router.method('fs.write', async (body) => {
    const root = await projectOf(env, body)
    if (typeof body.content !== 'string') throw badRequest('content must be a string')
    const absolute = await resolveProjectPath(root, body.path)
    const current = await stat(absolute).catch(() => undefined)
    if (current === undefined) throw new ApiError('not-found', '文件不存在', 404)
    const handle = await open(absolute, 'r')
    let buffer
    try {
      buffer = Buffer.alloc(Math.min(current.size, TEXT_LIMIT))
      const { bytesRead } = await handle.read(buffer, 0, buffer.length, 0)
      buffer = buffer.subarray(0, bytesRead)
    } finally {
      await handle.close()
    }
    const revision = revisionOf(buffer, current.mtimeMs)
    if (typeof body.expectedRevision === 'string' && body.expectedRevision !== revision) {
      throw new ApiError('revision-conflict', '文件已在磁盘上被修改，请重新打开后再保存', 409)
    }
    const temp = join(dirname(absolute), `.${randomUUID()}.gufa.tmp`)
    await writeFile(temp, body.content, { encoding: 'utf8', flag: 'wx' })
    try {
      await rename(temp, absolute)
    } catch (error) {
      await rm(temp, { force: true })
      throw error
    }
    const saved = await stat(absolute)
    return { revision: revisionOf(Buffer.from(body.content, 'utf8'), saved.mtimeMs), size: saved.size }
```

</details>

**依据 3 · 源码核查**：[index.js:29-63](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/index.js#L29-L63)

签名和组装新作用域。

<details>
<summary>查看原文（35行）</summary>

```text
/** host 目录内容签名：文件 mtimeMs 变化即触发重载。 */
function hostSignature() {
  try {
    return existingModuleFiles()
      .map((name) => `${name}:${statSync(join(HOST_DIR, name)).mtimeMs}`)
      .join('|')
  } catch {
    return 'unknown'
  }
}

export const name = 'dsh-gufa-code'
export const inject = ['webServer', 'connection']

/** @param {import('@deepseek-ai/cordis').Context} ctx */
export function apply(ctx) {
  const router = createRouter(ctx)
  const env = { ctx, projects: new ProjectRegistry() }
  let generation = 0

  const load = async () => {
    const current = ++generation
    const { scope, registrar } = router.createScope()
    for (const file of existingModuleFiles()) {
      const url = new URL(`./host/${file}`, import.meta.url)
      url.searchParams.set('gufa', String(current))
      const module = await import(url.href)
      if (typeof module.register === 'function') module.register(registrar, env)
    }
    router.installScope(scope)
  }

  router.setReloader(load, hostSignature)
  router.mount()
}
```

</details>

**依据 4 · 源码核查**：[host/context.js:215-249](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/context.js#L215-L249)

切换、清理与失败保留旧 scope。

<details>
<summary>查看原文（35行）</summary>

```text
  /** 安装新一代 scope：切换后执行上一代清理。 */
  function installScope(next) {
    const previous = scope
    scope = next
    for (const dispose of previous.disposers.splice(0)) {
      try {
        dispose()
      } catch (error) {
        console.error('[gufa-code] scope dispose failed', error)
      }
    }
  }

  async function ensureFresh() {
    if (reloader === undefined) return
    const signature = typeof signatureFn === 'function' ? signatureFn() : ''
    if (loadedSignature === signature || failedSignature === signature) return
    if (reloading !== undefined) {
      await reloading
      return
    }
    reloading = (async () => {
      try {
        await reloader()
        loadedSignature = signature
        failedSignature = undefined
      } catch (error) {
        failedSignature = signature
        console.error('[gufa-code] host 模块加载失败', error)
        if (scope.methods.size === 0) throw new ApiError('module-load-failed', `host 模块加载失败：${error instanceof Error ? error.message : String(error)}`, 500)
      } finally {
        reloading = undefined
      }
    })()
    await reloading
```

</details>

**依据 5 · 作者声明**：[README.md:50-63](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/README.md#L50-L63)

作者说明工作区和变化刷新。

<details>
<summary>查看原文（14行）</summary>

```text
- **经典界面聊天右上角工具区多了「古法编程」文本入口**（在头像菜单左侧的空位，和「智能体团队」同款 link 样式）：点击直接进入 IDE，并打开当前聊天所在的工作区，不用先打开工作区菜单；
- 从哪个工作区点进来，就打开哪个工作区的古法编程；
- IDE 左上角可切换工作区 / 新建工作区；退出只有一个入口：标题栏右上角 **「返回经典模式」**。

### 编辑器

- Monaco 编辑器（离线随包分发，无需联网下载）；Monaco 自带 81 种语言全部映射（ABAP、Apex、Clojure、Elixir、F#、GraphQL、HCL/Terraform、Julia、Objective-C、Pascal、Perl、Protobuf、R、RST、Scheme、Solidity、SystemVerilog/Verilog、Tcl、TypeSpec、VB、WGSL、Bicep、Batch、CoffeeScript、Cypher、DAX、Logstash/ECL、MIPS、Power Query、Q#、Redis、SPARQL、Structured Text、Modula-3、ATS、Pony 系列等）；
- **HTML 模板语法高亮**：EJS / Eta、ERB、Nunjucks / Jinja2（`.njk/.nunjucks/.jinja/.jinja2/.j2`）、Blade（`.blade.php`）、Haml、Slim，以及 Monaco 内置的 Handlebars / Mustache / Pug / Twig / Liquid / Razor / FreeMarker；扩展名自动识别；
- 多标签、按扩展名语法高亮、面包屑、状态栏（分支 / 行列 / 保存状态）；
- **JS/TS 实时诊断**：JS 用项目自己的 **ESLint**（自动读取 `.eslintrc.*` / `eslint.config.js` / package.json 的 eslintConfig，`globals` 里声明的全局变量不会误报；没有配置时用内置默认规则 `no-undef`）；TS 用 Host TypeScript 编译器兜底；Monaco 的自动缩进/括号引号自动闭合保持开启；
- **AI Tab 行内补全已移除**（结果质量不稳定且增加输入延迟）；基础代码联想（Monaco 建议列表 / 当前文档单词）保持开启；
- **AI/外部修改自动刷新**：已打开的标签每 1.6s 检查一次磁盘 mtime/size，AI 在会话里改完代码后编辑器自动换成新内容（保留光标位置），不需要关闭重开；点击文件树里的已打开文件也会重新对齐磁盘；有未保存修改时不会覆盖用户内容；
- 保存走磁盘版本冲突检测 + 原子写；未保存标记；
- **⌘/Ctrl + 点击 / F12 跳转定义**：Python 走 Pyright 语言服务（LSP），JS/TS 走 Monaco 内置 TypeScript 语言服务（点击前按需把 import 依赖加载进 Monaco），PHP 走项目级定义搜索（解析 `use` 导入与 `composer.json` 的 PSR-4 映射，支持 `Class::method()` 静态调用；`throw new X(...)` 这类调用不会被误判成方法定义）；其它语言回退项目级声明搜索（函数/类/方法/const/type，解析 import，跳过压缩产物/大文件）。目标文件未打开时，会等标签页和 Monaco 模型真正切过去后再落光标/滚动，`⌘+点击`、F12 和搜索结果都定位准确；多个真正同名的声明才弹「跳转到定义」列表；按住 ⌘/Ctrl 悬停可跳转符号显示下划线 + 手型光标。
```

</details>

#### 缺口

- 未用固定版浏览器做并发保存和热替换。
  **影响**：不能确定草稿、实际文件和长连接在重载中保持一致。
  **进一步探讨**：用两份合成文件并行编辑，回读真正磁盘与会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工作区权限、真实终端和 SSH 需要什么？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

Host 标准 HTTP 路由交给宿主连接判定，WebSocket 还限制本机请求。项目注册前需要真实存在的目录，后续操作走登记根。工作台与终端的授权要分别看；终端从宿主的 spawnTerminal 创建真实 PTY，配置工作目录、环境和生命周期，后端不存在时无法运行。SSH 配置读取用户主文件，别名快捷入口使用终端；不代表完整支持所有配置目录或远程文件编辑。真正远程权限属于用户的 SSH 环境，研究不连接任何主机。

可选的桌面悬浮是另外的 helper，作者分平台宣称兼容但条件不一。工作台自身只为了编辑项目，启动可先只针对临时目录，避免引入真实终端、远程写入和平台 helper。退出覆盖层和终止开发命令的验收也不同。

#### 证据与依据

**依据 1 · 源码核查**：[host/context.js:75-99](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/context.js#L75-L99)

连接与本机规则。

<details>
<summary>查看原文（25行）</summary>

```text
/** 复用 Harness 鉴权与 Host/Origin 围栏。返回 true 表示放行。 */
export function authorize(req, res, connection) {
  const rejection = connection.requestRejection(req)
  if (rejection === undefined) return true
  send(res, rejection, { ok: false, error: { code: rejection === 401 ? 'unauthorized' : 'forbidden', message: 'unauthorized' } })
  return false
}

/** 仅允许本机来源（终端等敏感长连接额外收紧）。 */
export function localRequestAllowed(req) {
  const host = req.headers.host
  if (host === undefined || req.headers['sec-fetch-site'] === 'cross-site') return false
  let hostname
  try {
    hostname = new URL(`http://${host}`).hostname
  } catch {
    return false
  }
  if (hostname !== 'localhost' && hostname !== '[::1]' && !hostname.startsWith('127.')) return false
  const origin = req.headers.origin
  try {
    return origin === undefined || new URL(origin).host === host
  } catch {
    return false
  }
```

</details>

**依据 2 · 源码核查**：[host/context.js:119-149](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/context.js#L119-L149)

项目目录登记与拒绝。

<details>
<summary>查看原文（31行）</summary>

```text
  /** 登记一个已存在的目录为项目根；返回项目描述。 */
  async open(rawPath) {
    if (typeof rawPath !== 'string' || rawPath.trim() === '') throw badRequest('path is required')
    if (!isAbsolute(rawPath)) throw badRequest('path must be absolute')
    const absolute = resolve(normalize(rawPath))
    let canonical
    try {
      canonical = await realpath(absolute)
    } catch {
      throw new ApiError('not-found', `目录不存在：${absolute}`, 404)
    }
    const info = await stat(canonical)
    if (!info.isDirectory()) throw new ApiError('not-directory', `不是目录：${canonical}`, 400)
    const isGit = await stat(resolve(canonical, '.git')).then(() => true, () => false)
    const name = canonical.split(sep).filter(Boolean).at(-1) ?? canonical
    if (!this.#projects.has(canonical)) this.#order.push(canonical)
    this.#projects.set(canonical, { root: canonical, name, isGit, openedAt: Date.now() })
    return { root: canonical, name, isGit }
  }

  forget(root) {
    this.#projects.delete(root)
    this.#order = this.#order.filter((item) => item !== root)
  }

  /** 校验并返回项目根；root 必须是白名单内目录。 */
  ensure(root) {
    if (typeof root !== 'string' || root === '') throw badRequest('root is required')
    const found = this.#projects.get(root)
    if (found === undefined) throw new ApiError('project-not-open', '项目未打开，请先打开项目', 403)
    return found
```

</details>

**依据 3 · 源码核查**：[host/context.js:359-377](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/context.js#L359-L377)

真实长连接的额外限制。

<details>
<summary>查看原文（19行）</summary>

```text
      ctx.effect(() => ctx.webServer.registerUpgrade({
        path: '/gufa-code/ws',
        handler: async (req, socket, head) => {
          if (ctx.connection.requestRejection(req) !== undefined || !localRequestAllowed(req)) {
            socket.destroy()
            return
          }
          await ensureFresh()
          const url = new URL(req.url ?? '/', 'http://dsh.local')
          const channel = url.searchParams.get('channel')
          const route = scope.sockets.find((item) => item.channel === channel)
          if (route === undefined) {
            socket.destroy()
            return
          }
          wss.handleUpgrade(req, socket, head, (connection) => {
            let cleanup
            try {
              cleanup = route.handler(connection, url, req)
```

</details>

**依据 4 · 源码核查**：[host/terminal.js:390-423](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/terminal.js#L390-L423)

PTY 的宿主托管和失败路径。

<details>
<summary>查看原文（34行）</summary>

```text
      throw new ApiError('terminal-limit', `单个项目最多同时打开 ${MAX_TERMINALS_PER_ROOT} 个终端，请先关闭已有终端`, 409)
    }
    const cols = clampInteger(body?.cols, DEFAULT_COLS, MIN_COLS, MAX_COLS)
    const rows = clampInteger(body?.rows, DEFAULT_ROWS, MIN_ROWS, MAX_ROWS)
    const signal = context.signal
    const preferred = await detectPreferredShell(subprocess, signal)
    const shellPath = await resolveShellPath({
      explicit: typeof body?.shell === 'string' ? body.shell : undefined,
      preferred,
      env: process.env,
    })
    let handle
    try {
      handle = await subprocess.spawnTerminal({
        argv: [shellPath, ...terminalShellArgs()],
        cwd: project.root,
        env: (() => {
          const env = filteredEnvironment(process.env)
          // zsh 的 PROMPT_SP 会在首屏打印反显 % 的 PROMPT_EOL_MARK（提示上一行没换行）；
          // 集成终端里这是纯噪音，默认清空（用户自己设置过则尊重用户配置）。
          if (env.PROMPT_EOL_MARK === undefined) env.PROMPT_EOL_MARK = ''
          return env
        })(),
        rows,
        cols,
        terminalType: TERMINAL_TYPE,
        graceMs: TERMINAL_GRACE_MS,
        ...(signal === undefined ? {} : { signal }),
      })
    } catch (error) {
      debugLog('terminal-create-failed', { shellPath, message: error instanceof Error ? error.message : String(error) })
      if (signal?.aborted === true) throw new ApiError('aborted', '终端创建已取消', 499)
      const message = error instanceof Error ? error.message : String(error)
      throw new ApiError('terminal-spawn-failed', `无法启动终端（${shellPath}）：${message.slice(0, 2000)}`, 500)
```

</details>

**依据 5 · 源码核查**：[host/ssh.js:43-53](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/ssh.js#L43-L53)

实际读取主 SSH 配置。

<details>
<summary>查看原文（11行）</summary>

```text
export function register(router) {
  router.method('ssh.hosts', async () => {
    const candidates = [join(homedir(), '.ssh', 'config'), join(homedir(), '.ssh', 'config.d')]
    let text = ''
    try {
      text = await readFile(candidates[0], 'utf8')
    } catch {
      text = ''
    }
    return { hosts: parseSshConfig(text), configPath: candidates[0] }
  })
```

</details>

**依据 6 · 作者声明**：[README.md:119-135](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/README.md#L119-L135)

作者的终端、SSH 和 helper 边界。

<details>
<summary>查看原文（17行）</summary>

```text
- **SSH**：解析 `~/.ssh/config`，点一下就在终端里 `ssh <alias>`；
- **终端**：真实 PTY + xterm，多标签、新建/关闭、自动 resize、明暗主题，SSH 与任意命令都行。

### 右侧 AI

- 右侧停靠的就是 **官方 DSH 会话本体**：工具调用、自动读写文件、审批、斜杠命令、上下文引用、会话历史全部可用；
- 工具条：新建会话 / 会话列表 / 打开完整对话 / 收起；
- **会话弹窗里可以直接切换工作区**：点弹窗右上角的工作区名，选任意工作区后下方会话列表随之切换，点会话即打开（IDE 项目同时切到该工作区），不用再先切左侧工作区；
- **切换会话弹窗**：按工作区列出会话，并显示与经典侧边栏一致的状态——运行中（spinner）、待审批 / 计划待审 / 待回答（黄色点 + 紧凑文案）、已完成（绿点）、空闲（留空）；点工作区名可切换工作区会话。
- 会话里的文件链接、diff 标签页属于 DSH 右侧栏，被覆盖层挡住时点「打开完整对话」即可查看。

### 摸鱼模式 / 桌面悬浮层（macOS / Windows / Linux，实验功能）

> 安装本插件后「摸鱼」模式即可用（npm 包内已带三平台 helper 二进制），不需要再单独装别的插件。

- **进入摸鱼**：IDE 标题栏点「**摸鱼**」按钮（带框的两个字）→ 弹出 **运行中 App 列表**（图标 + App 名，和投屏列表类似）→ 选中一个 App，古法编程会：
  - 把该 App 切到前台（主窗口自动被盖住，等于「隐藏主窗口 / ⌘H」）；
```

</details>

#### 缺口

- 未在固定 Host 启动终端、SSH 或平台 helper。
  **影响**：不能保证特定平台隔离、目录权限和停止。
  **进一步探讨**：仅在临时工程先验文件路径和真实保存。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得试用，如何判断少切工具有实际收益？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先在有一个小改动、已确认可回滚的工程试工作台，保留原编辑器和经典 DSH。首次准备兼容宿主、正确项目与编辑操作。日常资源来自浏览器编辑器、文件刷新、终端和可选模型请求；没有固定版的时间、内存和费用实测。若发现旧文件版本或外部进程仍运行，退出覆盖层后要分别复核工作区和终端。

以同一非敏感工程和任务对照外部编辑器加 DSH 与覆盖层。检查实际保存、当前会话、差异审核和窗口切换次数，模拟两个修改者时观察冲突。如果少切换但文件定位、未保存或恢复不稳定，就回原流程。随仓测试入口可用于后续核查，未在本研究执行。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:67-77](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/package.json#L67-L77)

宿主版本及测试脚本。

<details>
<summary>查看原文（11行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.1-rc.1"
  },
  "publishConfig": {
    "access": "public"
  },
  "scripts": {
    "test": "node scripts/selftest-client.mjs && node scripts/selftest-host.mjs && node scripts/test-editor.mjs",
    "build:client": "node scripts/build-client.mjs",
    "build:float:macos": "./scripts/build-float-macos.sh",
    "build:float:linux": "./scripts/build-float-linux.sh"
```

</details>

**依据 2 · 作者声明**：[README.md:34-52](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/README.md#L34-L52)

作者说明安装、入口和退出。

<details>
<summary>查看原文（19行）</summary>

````text
## 安装

```sh
dsh plugin add dsh-gufa-code
```

或在 DSH 桌面端 / `dsh web` 的 **插件 → 插件市场** 里搜索「古法编程 / dsh-gufa-code」安装。

要求：DeepSeek Harness **0.2.1** 及以上；支持桌面端与浏览器里的 `dsh web`。

## 功能

### 入口与工作区

- **系统「打开方式」（macOS，安装插件自动注册）**：插件首次加载会在 `~/Applications` 生成并注册一个「古法编程」打开器（Host 监听打开请求并通过 SSE 推送，不做文件轮询）；之后右键 `.md` / `.php` / `.html` / `.txt` / 常见代码文件 →「打开方式」会出现「古法编程」，点击自动唤起 DSH、进入经典古法 IDE，并把工作区设为文件所在目录、打开该文件。系统默认打开方式仍需你在 Finder 里手动确认一次；Windows/Linux 版本后续补。
- 工作区行的 **「…」菜单** 里有「古法编程」（第二项），点它进入 IDE；
- **经典界面聊天右上角工具区多了「古法编程」文本入口**（在头像菜单左侧的空位，和「智能体团队」同款 link 样式）：点击直接进入 IDE，并打开当前聊天所在的工作区，不用先打开工作区菜单；
- 从哪个工作区点进来，就打开哪个工作区的古法编程；
- IDE 左上角可切换工作区 / 新建工作区；退出只有一个入口：标题栏右上角 **「返回经典模式」**。
````

</details>

**依据 3 · 作者声明**：[README.md:122-128](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/README.md#L122-L128)

原会话复用与恢复。

```text
### 右侧 AI

- 右侧停靠的就是 **官方 DSH 会话本体**：工具调用、自动读写文件、审批、斜杠命令、上下文引用、会话历史全部可用；
- 工具条：新建会话 / 会话列表 / 打开完整对话 / 收起；
- **会话弹窗里可以直接切换工作区**：点弹窗右上角的工作区名，选任意工作区后下方会话列表随之切换，点会话即打开（IDE 项目同时切到该工作区），不用再先切左侧工作区；
- **切换会话弹窗**：按工作区列出会话，并显示与经典侧边栏一致的状态——运行中（spinner）、待审批 / 计划待审 / 待回答（黄色点 + 紧凑文案）、已完成（绿点）、空闲（留空）；点工作区名可切换工作区会话。
- 会话里的文件链接、diff 标签页属于 DSH 右侧栏，被覆盖层挡住时点「打开完整对话」即可查看。
```

**依据 4 · 源码核查**：[host/fs.js:574-590](https://github.com/liujiangnanchenjbguo/dsh-gufa-code/blob/e7f6a332fee033f0018955e847a1a1fe65f739d3/host/fs.js#L574-L590)

保存冲突作为验收点。

<details>
<summary>查看原文（17行）</summary>

```text
    } finally {
      await handle.close()
    }
    const revision = revisionOf(buffer, current.mtimeMs)
    if (typeof body.expectedRevision === 'string' && body.expectedRevision !== revision) {
      throw new ApiError('revision-conflict', '文件已在磁盘上被修改，请重新打开后再保存', 409)
    }
    const temp = join(dirname(absolute), `.${randomUUID()}.gufa.tmp`)
    await writeFile(temp, body.content, { encoding: 'utf8', flag: 'wx' })
    try {
      await rename(temp, absolute)
    } catch (error) {
      await rm(temp, { force: true })
      throw error
    }
    const saved = await stat(absolute)
    return { revision: revisionOf(Buffer.from(body.content, 'utf8'), saved.mtimeMs), size: saved.size }
```

</details>

#### 缺口

- 没有固定版真实兼容性、成本和成功率测量。
  **影响**：只能提出小范围可逆试用。
  **进一步探讨**：同任务对照文件、会话和工作区回读。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
