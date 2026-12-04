# 深瞳 DSH 入口

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[351ff59](https://github.com/leecyno1/Deepsee/tree/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/leecyno1/Deepsee)
<!-- END META -->

> **功能**：在 DeepSeek Harness 侧栏检查同机深瞳服务，并从四个入口打开独立工作区。

> **亮点**：通过宿主侧受限健康探测和客户端同机链接，提供从 DSH 去独立工作区的入口。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：宿主的本机探测与操作者浏览器的本机访问并非在远程部署时指向同一机器，且探测通过不证明任何资讯或账户状态。 见 [Q03](#research-q03)。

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
  - [Q01 · 何时会用会话里的深瞳入口？](#detail-section-11)
  - [Q02 · 检查请求如何得到端口和标签页？](#detail-section-12)
  - [Q03 · 正常健康检查能否代表浏览页和业务可用？](#detail-section-13)
  - [Q04 · 同时展示浏览端可达回执是否能避免误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经运行本机深瞳并在 DSH 查阅公开信息的人，可在侧栏确认服务状态并跳转。 见 [Q01](#research-q01)。

直接访问深瞳的本机网页或书签也能进入各分析入口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 侧栏深瞳工作区入口 | 依赖目标宿主和相应外部环境 |
| Host 路由 | 只读探测已配置的本机深瞳服务 | 依赖目标宿主和相应外部环境 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配版本的 DSH Web | 是 | 宿主入口和调用链 | 不加载或只保留原始工具 |
| 同机深瞳进程 | 按实际任务 | 外部主体接入 | 按失败状态回到原方案 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离 profile 和固定源码 | 核对目标环境与范围 |
| 小样 | 只试最低权限路径 | 记录外部工具真实结果 |
| 退出 | 停用桥接并回原工具 | 核对宿主无附带执行 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主与外部工具环境 | 校对边界 | 耗时未测 |
| 持续使用 | 外部主体的资源或账号 | 检查环境和结果 | 真实费用未测 |
| 失败恢复 | 已知原环境 | 对照状态并恢复 | 用时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主内入口 | 固定源码可追实际接线 | 兼容范围和长期开销 |
| 外部操作 | 基础调用分支可查 | 实际效果和生产可用性 |

> **思考**：宿主的本机探测与操作者浏览器的本机访问并非在远程部署时指向同一机器，且探测通过不证明任何资讯或账户状态。 见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：通过宿主侧受限健康探测和客户端同机链接，提供从 DSH 去独立工作区的入口。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

适配器与目标工具职责分开，宿主侧路径和失败处理见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主的本机探测与操作者浏览器的本机访问并非在远程部署时指向同一机器，且探测通过不证明任何资讯或账户状态。 见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

若宿主和浏览器处于不同机器、入口显示的实例不符或工作区没有打开，就停用入口并直接访问已确认的服务。见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持固定子包的宿主接线与边界，目标运行时及实际效果本轮未验。

- 已检查：作者 README、包清单、源码路径 hosts/dsh/package.json、hosts/dsh/README.md、hosts/dsh/src/client.js、hosts/dsh/src/main.js 及固定范围 inventory；组件：hosts/dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对固定 DSH 子包及直接调用边界，不把上游业务或目标服务交付作为已验收。
- 下一步：在隔离宿主对照原入口，执行最小公开样件并核对真实状态，禁止将测试计划作为本轮已执行证据。

**分析版本**

- **仓库**：[leecyno1/Deepsee](https://github.com/leecyno1/Deepsee)
- **版本号**：0.1.0-rc.1（[固定提交 351ff59](https://github.com/leecyno1/Deepsee/tree/351ff5908c5665100ba9e94fb997c34daac5d5f0)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较能否将探测、当前浏览器可达与业务页加载分开展示，以减少远程误读。 见 [Q04](#research-q04)。

在隔离宿主对照原入口，执行最小公开样件并核对真实状态，禁止将测试计划作为本轮已执行证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 12 | — | — | 324 |
| .js | source | 2 | 134 | 122 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/leecyno1/Deepsee/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/leecyno1/Deepsee/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/leecyno1/Deepsee/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 客户端怎样判断同机深瞳可打开，什么状态仍需要到独立工作区确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 何时会用会话里的深瞳入口？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

服务已在本机运行的 DSH 用户要查看多个公开信息入口时，可以在当前窗口检查本机服务，再切到独立标签页。对比直接书签主要新增集成快捷入口和一次探测。期望结果是打开正确的工作区，实际账号、业务数据和信息质量由外部应用负责。

#### 证据与依据

**依据 1 · 源码核查**：[hosts/dsh/README.md:1-12](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/README.md#L1-L12)

作者写明同机部署、DSH Web 版本及服务归属。

<details>
<summary>查看原文（12行）</summary>

```text
# 深瞳 · DSH Web 插件候选

`newma-deepsee-dsh@0.1.0-rc.1` 面向同一台机器上的 DSH Web `0.2.2-rc.5` 和深瞳独立服务 `0.8.0`。深瞳侧栏提供信息总览、新闻舆情、公众号和自媒体入口。页面在新标签页直接连接深瞳，身份和业务数据由深瞳管理。

## 安装与首开

1. 从 `hosts/dsh` 运行 `npm pack`，生成 `newma-deepsee-dsh-0.1.0-rc.1.tgz`。
2. 在 DSH Web 打开「插件」→「添加插件」，粘贴归档的本机绝对路径，点击「安装」和「立即启用」。在侧栏打开「深瞳」。
3. 确认深瞳独立服务正监听 `127.0.0.1:8001`。点击「检查连接」，看到「深瞳服务已响应」后选择工作区。连接检查只读取本机深瞳健康接口，内容及上游状态以工作区为准。
4. 可在 DSH Web「已安装插件」中打开 `newma-deepsee-dsh`，再卸载。

用隔离实例验收时，可在启动 DSH Web 进程前设置 `NEWMA_DEEPSEE_DSH_PORT` 为隔离实例的监听端口。插件只连接 `127.0.0.1`，且只向 DSH 页面返回用于打开工作区的端口。插件包包含宿主声明和插件源码。深瞳服务、业务库和账号凭据由各自的本地安装管理。
```

</details>

**依据 2 · 源码核查**：[hosts/dsh/src/client.js:6-12](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/client.js#L6-L12)

列出四个真实路径。

```text
    const panelId = 'newma-deepsee'
    const views = [
      ['/embed/dashboard', '信息总览'],
      ['/embed/news-agg', '新闻舆情'],
      ['/embed/mp-agg', '公众号'],
      ['/embed/folo-agg', '自媒体'],
    ]
```

**依据 3 · 源码核查**：[hosts/dsh/src/client.js:39-56](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/client.js#L39-L56)

打开独立浏览器链接。

<details>
<summary>查看原文（18行）</summary>

```text
      const origin = port ? `http://127.0.0.1:${port}` : ''
      return h('section', {
        'aria-labelledby': panelId + '-title',
        style: { padding: '24px', overflow: 'auto', color: 'var(--dsw-alias-label-primary)' },
      },
      h('h1', { id: panelId + '-title' }, '深瞳'),
      h('p', null, '连接本机深瞳服务后，在新标签页打开工作区。'),
      h('button', { type: 'button', onClick: checkConnection, disabled: status === checking }, '检查连接'),
      h('p', { role: 'status' }, status),
      origin && h('nav', { 'aria-label': '深瞳工作区' },
        h('ul', { style: { display: 'grid', gap: '12px', paddingInline: '24px' } },
          views.map(([path, label]) => h('li', { key: path },
            h('a', {
              href: origin + path,
              target: '_blank',
              rel: 'noopener noreferrer',
              style: { color: 'var(--dsw-alias-label-primary)', textDecoration: 'underline' },
            }, label))))))
```

</details>

#### 缺口

- 没有用户点击或间歇可用数据
  **影响**：无法证明状态检查能普遍省时
  **进一步探讨**：用同机隔离体验比较书签和 DSH 入口

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检查请求如何得到端口和标签页？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

宿主 apply 先校验配置端口，再将健康请求限定到回环。健康调用要求固定请求路径、预期方法和来源标志，超时短，不跟随重定向。响应必须为成功 JSON 且有预期健康字段；返回浏览器仅端口，失败统一 503。浏览端先清掉上一次端口，通过新的成功回执恢复链接。返回的导航终点由客户端生成，设置独立标签页并防止新页取得原标签引用。侧栏和主面板由宿主插槽注册，随卸载移除。

#### 证据与依据

**依据 1 · 源码核查**：[hosts/dsh/src/main.js:4-34](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/main.js#L4-L34)

校验端口、固定目标、核查响应并只回端口。

<details>
<summary>查看原文（31行）</summary>

```text
export function apply(ctx) {
  const port = Number(process.env.NEWMA_DEEPSEE_DSH_PORT ?? '8001')
  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error('NEWMA_DEEPSEE_DSH_PORT must be a port between 1 and 65535')
  }
  const upstream = `http://127.0.0.1:${port}/api/health`

  async function checkConnection(req, res) {
    if (req.url !== route) {
      res.writeHead(404).end()
      return
    }
    if (req.method !== 'POST') {
      res.writeHead(405, { allow: 'POST' }).end()
      return
    }
    if (req.headers['sec-fetch-site'] !== 'same-origin' || req.headers['x-newma-connection-check'] !== '1') {
      res.writeHead(403).end()
      return
    }

    try {
      const response = await fetch(upstream, {
        redirect: 'error',
        signal: AbortSignal.timeout(2000),
      })
      if (response.ok && response.headers.get('content-type')?.startsWith('application/json')) {
        const health = await response.json()
        if (health?.status === 'ok' && Object.hasOwn(health, 'chatlog_http_base') && Object.hasOwn(health, 'chatlog_dir')) {
          res.writeHead(200, { 'content-type': 'application/json', 'cache-control': 'no-store' })
            .end(JSON.stringify({ port }))
```

</details>

**依据 2 · 源码核查**：[hosts/dsh/src/main.js:37-52](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/main.js#L37-L52)

失败与真实路由注册。

<details>
<summary>查看原文（16行）</summary>

```text
      } else {
        await response.body?.cancel()
      }
    } catch {
      // An unavailable upstream or invalid health response uses the same browser status.
    }
    res.writeHead(503, { 'cache-control': 'no-store' }).end()
  }

  ctx.inject(['webServer'], child => {
    child.effect(() => child.webServer.register({
      kind: 'prefix',
      path: route,
      handler: checkConnection,
    }), 'newma-deepsee connection check')
  })
```

</details>

**依据 3 · 源码核查**：[hosts/dsh/src/client.js:19-36](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/client.js#L19-L36)

客户端发起探测、清旧状态、区分错误。

<details>
<summary>查看原文（18行）</summary>

```text
      async function checkConnection() {
        setPort(null)
        setStatus(checking)
        try {
          const response = await fetch('/newma-deepsee/health', {
            method: 'POST',
            headers: { 'X-Newma-Connection-Check': '1' },
            cache: 'no-store',
            signal: AbortSignal.timeout(3000),
          })
          if (!response.ok) throw new Error('Service unavailable')
          const { port } = await response.json()
          if (!Number.isInteger(port) || port < 1 || port > 65535) throw new Error('Invalid port')
          setPort(port)
          setStatus('深瞳服务已响应。')
        } catch {
          setStatus('无法连接深瞳。请确认本机服务已启动，再检查连接。')
        }
```

</details>

**依据 4 · 源码核查**：[hosts/dsh/src/client.js:63-74](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/client.js#L63-L74)

挂载两类宿主插槽并关闭时解除。

<details>
<summary>查看原文（12行）</summary>

```text
    function apply(ctx) {
      const removeSidebar = ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
        name: 'sidebar.panellist', id: panelId, order: 18, label: '深瞳',
      }, SidebarIcon))
      const removePanel = ctx.slots.inject('main', () => ctx.slots.register({
        name: 'main', key: panelId,
      }, WorkspacePanel))

      return () => {
        if (typeof removePanel === 'function') removePanel()
        if (typeof removeSidebar === 'function') removeSidebar()
      }
```

</details>

#### 缺口

- 未验证这组 client slot 在目标 DSH 环境可注册
  **影响**：固定接线不代替真实页面查看
  **进一步探讨**：实际检查两类槽及卸载后残留

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 正常健康检查能否代表浏览页和业务可用？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

探测从 DSH 宿主发出，但标签页使用浏览器所在机器的回环地址；因此只在同一机器的明确范围试用。服务状态页面显示有响应并不证明所有业务路由、权限、内容更新时间已可用。初次需要匹配 Web 宿主和自己的本地深瞳进程，持续要维护本机服务。找不到入口、页面与预期不是同一实例、深瞳服务失败时停用插件，从已确认的原服务进入。

#### 证据与依据

**依据 1 · 源码核查**：[hosts/dsh/package.json:4-17](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/package.json#L4-L17)

私有本地包和固定 DSH 版本。

<details>
<summary>查看原文（14行）</summary>

```text
  "private": true,
  "description": "Open Deepsee from the DeepSeek Harness sidebar.",
  "license": "UNLICENSED",
  "keywords": ["dsh", "dsh-plugin"],
  "type": "module",
  "files": ["src", "cordis.patch.yml"],
  "main": "src/main.js",
  "exports": {
    ".": "./src/main.js",
    "./client": "./src/client.js",
    "./package.json": "./package.json"
  },
  "engines": {
    "dsh": "0.2.2-rc.5"
```

</details>

**依据 2 · 源码核查**：[hosts/dsh/src/main.js:25-43](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/main.js#L25-L43)

健康结果只判固定响应，不确认全部工作区。

<details>
<summary>查看原文（19行）</summary>

```text
    try {
      const response = await fetch(upstream, {
        redirect: 'error',
        signal: AbortSignal.timeout(2000),
      })
      if (response.ok && response.headers.get('content-type')?.startsWith('application/json')) {
        const health = await response.json()
        if (health?.status === 'ok' && Object.hasOwn(health, 'chatlog_http_base') && Object.hasOwn(health, 'chatlog_dir')) {
          res.writeHead(200, { 'content-type': 'application/json', 'cache-control': 'no-store' })
            .end(JSON.stringify({ port }))
          return
        }
      } else {
        await response.body?.cancel()
      }
    } catch {
      // An unavailable upstream or invalid health response uses the same browser status.
    }
    res.writeHead(503, { 'cache-control': 'no-store' }).end()
```

</details>

**依据 3 · 源码核查**：[hosts/dsh/src/client.js:39-56](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/client.js#L39-L56)

实际浏览端回环进入。

<details>
<summary>查看原文（18行）</summary>

```text
      const origin = port ? `http://127.0.0.1:${port}` : ''
      return h('section', {
        'aria-labelledby': panelId + '-title',
        style: { padding: '24px', overflow: 'auto', color: 'var(--dsw-alias-label-primary)' },
      },
      h('h1', { id: panelId + '-title' }, '深瞳'),
      h('p', null, '连接本机深瞳服务后，在新标签页打开工作区。'),
      h('button', { type: 'button', onClick: checkConnection, disabled: status === checking }, '检查连接'),
      h('p', { role: 'status' }, status),
      origin && h('nav', { 'aria-label': '深瞳工作区' },
        h('ul', { style: { display: 'grid', gap: '12px', paddingInline: '24px' } },
          views.map(([path, label]) => h('li', { key: path },
            h('a', {
              href: origin + path,
              target: '_blank',
              rel: 'noopener noreferrer',
              style: { color: 'var(--dsw-alias-label-primary)', textDecoration: 'underline' },
            }, label))))))
```

</details>

#### 缺口

- 未执行实际宿主、工作区登录或离线故障
  **影响**：不能推定真实同机业务可用性
  **进一步探讨**：隔离实例验证健康成功、服务退出与正常卸载三态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 同时展示浏览端可达回执是否能避免误读？

**研究主题**：新假设与验证

#### 完整回答

可比较现有单一的健康成功与明确分开宿主可达、浏览器可达、业务身份是否就绪的文字状态。主动保持只读，不新增业务代理。若提示过多或无法可靠判断浏览器可达而用户仍同样误读，则移除该提示。

#### 证据与依据

**依据 1 · 源码核查**：[hosts/dsh/src/main.js:25-35](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/main.js#L25-L35)

宿主成功只返回端口。

<details>
<summary>查看原文（11行）</summary>

```text
    try {
      const response = await fetch(upstream, {
        redirect: 'error',
        signal: AbortSignal.timeout(2000),
      })
      if (response.ok && response.headers.get('content-type')?.startsWith('application/json')) {
        const health = await response.json()
        if (health?.status === 'ok' && Object.hasOwn(health, 'chatlog_http_base') && Object.hasOwn(health, 'chatlog_dir')) {
          res.writeHead(200, { 'content-type': 'application/json', 'cache-control': 'no-store' })
            .end(JSON.stringify({ port }))
          return
```

</details>

**依据 2 · 源码核查**：[hosts/dsh/src/client.js:48-56](https://github.com/leecyno1/Deepsee/blob/351ff5908c5665100ba9e94fb997c34daac5d5f0/hosts/dsh/src/client.js#L48-L56)

实际打开独立服务在下一阶段。

```text
      origin && h('nav', { 'aria-label': '深瞳工作区' },
        h('ul', { style: { display: 'grid', gap: '12px', paddingInline: '24px' } },
          views.map(([path, label]) => h('li', { key: path },
            h('a', {
              href: origin + path,
              target: '_blank',
              rel: 'noopener noreferrer',
              style: { color: 'var(--dsw-alias-label-primary)', textDecoration: 'underline' },
            }, label))))))
```

#### 缺口

- 新回执尚未实现
  **影响**：不计入插件已有贡献
  **进一步探讨**：对照本地和远程访问模式的正确判读比例

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
