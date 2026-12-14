# DSH Auth Cookie Guard

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[d60962a](https://github.com/jitianjiyan/dsh-auth-cookie-guard/tree/d60962a7fac4ab47c67bec515d5510de7374f8e8)

<!-- BEGIN META -->
[![GitHub ★ 47](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=47&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jitianjiyan/dsh-auth-cookie-guard) [![npm 30d 4,333](https://img.shields.io/static/v1?label=npm+30d&message=4%2C333&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-cookie-guard) [![最新发布 2026-10-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-cookie-guard)
<!-- END META -->

> **功能**：在本机 DSH 监听器上放宽请求头预算并清理历史启动 Cookie，帮助桌面欢迎页保留当前登录。

> **亮点**：在原 Profile 的本机监听器加了临时恢复与渐进清理入口，当前访问对应的启动 Cookie 保留。[Q01](#research-q01)[Q02](#research-q02)

> **主要限制**：依赖浏览器的旧启动 Cookie 顺序和命名；同站点较早窗口可能要重新登录，装载时还须已有监听器。[Q02](#research-q02)[Q03](#research-q03)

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
  - [Q01 · 旧桌面配置的维护者为何会考虑这个守护插件？](#detail-section-11)
  - [Q02 · 历史条目如何清理，什么时候会影响其他本机窗口？](#detail-section-12)
  - [Q03 · 启用或退出这个兼容层会改变什么？](#detail-section-13)
  - [Q04 · 能否先判断宿主是否已有修复，减少迁移后的兼容层负担？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：仍在维护旧版 DSH 桌面 profile 的管理员，需要恢复或保持欢迎页登录，同时保留原有配置。

优先使用已确认修复的宿主版本，或通过正常站点数据恢复与重新授权流程处理旧 profile。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本机请求恢复 | 为已有监听器调整临时接收预算 | 仅用于确认受影响的宿主环境 |
| 历史状态清理 | 将过期任务随当前响应返回 | 同站点其他窗口需单独观察 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的旧 DSH 与 Node 监听器 | 必需 | 挂载恢复层 | 无监听器直接告警退出 |
| 兼容命名及浏览器支持 Cookie 过期 | 清理必需 | 保留当前状态并清理历史条目 | 可能只提高预算或无实际清理 |
| 隔离本机配置 | 试用必要 | 验收和保留可回退状态 | 无法区分其他窗口受影响原因 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认 | 维护者查实际故障与宿主修复状态 | 已有修复先确认无需兼容层 |
| 观察 | 本机隔离配置检查正常欢迎页和现用窗口 | 异常时不要扩展到其他配置 |
| 退出 | 停用并回查普通登录 | 仍失败按原站点恢复或升级路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机进程和临时隔离 Profile | 核对宿主版本并观察 | 恢复时长未知 |
| 持续 | 请求预算可能增加资源占用 | 宿主升级后重核是否需要 | 资源开销未测 |
| 退出 | 保留原配置 | 核对预算及现用窗口 | 可能要重新授权 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 本机预算 | 监听器被有条件调整 | 不同宿主版本兼容 |
| 旧启动状态收敛 | 响应合并过期指令 | 浏览器实际采用及旧窗口续期 |

> **思考**：依赖浏览器的旧启动 Cookie 顺序和命名；同站点较早窗口可能要重新登录，装载时还须已有监听器。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在原 Profile 的本机监听器加了临时恢复与渐进清理入口，当前访问对应的启动 Cookie 保留。[Q01](#research-q01)[Q02](#research-q02)

过期操作限制响应体量，并延迟合并响应头以防后来响应覆盖清理。条件恢复避免完全覆盖后续其他组件设定。

<a id="detail-section-5"></a>

### 1.4 主要限制

依赖浏览器的旧启动 Cookie 顺序和命名；同站点较早窗口可能要重新登录，装载时还须已有监听器。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先核实已安装宿主是否有启动状态修复。对仍受影响的配置仅保持本机隔离观察，始终保留正常登录途径。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认监听器安装、响应合并和卸载动作。实际受影响宿主和浏览器兼容矩阵待验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定包的 DSH 挂载、监听器、按请求清理和停用。没有构造或重放异常流量，亦没有运行目标组件。
- 下一步：核对已知宿主版本的普通登录与退出是否保持，联看同站点正常窗口。

**分析版本**

- **仓库**：[jitianjiyan/dsh-auth-cookie-guard](https://github.com/jitianjiyan/dsh-auth-cookie-guard)
- **版本号**：1.0.6（[固定提交 d60962a](https://github.com/jitianjiyan/dsh-auth-cookie-guard/tree/d60962a7fac4ab47c67bec515d5510de7374f8e8)）
- **版本日期**：2026-11-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

固定宿主版本核对与只读兼容检测可用于决定何时退出这个恢复层。[Q04](#research-q04)

核对已知宿主版本的普通登录与退出是否保持，联看同站点正常窗口。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 337 | 162 | 145 | — |
| .md | source | 1 | 69 | — | — | 1801 |
| .js | test | 1 | 378 | 339 | 17 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-11），可前往 [GitHub Issues](https://github.com/jitianjiyan/dsh-auth-cookie-guard/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：仍受旧启动会话积累影响的本机 DSH profile，能否通过固定守护插件恢复登录，并安全回到正常配置？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 旧桌面配置的维护者为何会考虑这个守护插件？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

仍在用旧版桌面的本机管理员，希望欢迎页能恢复进入原 profile，同时保留工作区和原有配置。常规替代是升级到已确认修复的宿主，或者在能恢复原设置的前提下通过浏览器正常清理站点状态。作者表示较新的发行候选已内置修复，本轮未外部核实该发布声明。插件的增量是在已有 Profile 内挂载到正在运行的宿主监听器，再持续收敛历史启动 Cookie。目录名称或安装成功本身无法保证监听器已经存在。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:1-10](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/README.md#L1-L10)

作者描述本机登录恢复场景及其版本声明。

<details>
<summary>查看原文（10行）</summary>

```text
# 启动 Cookie 守护（dsh-auth-cookie-guard）

修复 DSH 桌面版「固定 profile 连续启动约 71 次后，第 72 次握手永久报 `desktop welcome: Web authentication failed`」的问题。

**兼容性**：DSH 0.2.2-rc2 起宿主已内置修复本问题（上游说明），已修复版本不再需要它；插件保持向后兼容，支持所有仍使用 `dsh-auth-<43 位 base64url>` 命名规则的 DSH 版本（含旧版与已修复版本），命名规则变化时退化为「只提升预算、不再清理」。在已修复版本上，若 jar 里还有旧版遗留的 cookie 会顺手清理，没有可删项时不碰 `writeHead`；预算只抬高，不会把宿主已有的更大值降回来。

## 症状

- 固定 profile（固定 `userData`）连续启动约 72 次之后，桌面端再也进不去，日志里是 `desktop welcome: Web authentication failed`（`app.asar/lib/main.js:8886` 的 `connectDesktopWelcome`）。
- 重启、撤销授权、重装都无效，只有换掉整个 profile（也就是换掉 Chromium 的 cookie 库）才能恢复。
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-6](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/cordis.patch.yml#L1-L6)

宿主 Bundle 依赖已启动的 Web 监听器。

```text
# Contribute one Host entry. It is inserted after the shipped bundles, so
# `webServer` is already listening when this row applies (its `Service.init`
# owns `listen`), and the row is dropped as a whole when the bundle is removed.
- insert:
    - id: auth-cookie-guard
      name: dsh-auth-cookie-guard
```

**依据 3 · 源码核查**：[index.js:112-129](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L112-L129)

无监听器只告警，有监听器时设置其预算。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx, config = {}) {
  const webServer = ctx.webServer
  const server = webServer?.server

  if (server === void 0) {
    ctx.logger?.warn('auth-cookie-guard: webServer has no listener yet, nothing to guard')
    return
  }

  const maxHeaderBytes = bounded(config.maxHeaderBytes, DEFAULTS.maxHeaderBytes, LIMITS.maxHeaderBytes)
  const keep = bounded(config.keep, DEFAULTS.keep, LIMITS.keep)

  // Node reads this per connection, so the value applies to connections that
  // have not been accepted yet — the handshake we are trying to rescue.
  const previous = server.maxHeaderSize
  // Only raise: a Host that already allows a larger budget keeps it.
  const applied = Math.max(previous ?? 0, maxHeaderBytes)
  server.maxHeaderSize = applied
```

</details>

#### 缺口

- 作者所指宿主修复版本及受影响版本矩阵未独立查证。
  **影响**：使用者应先以自有发行镜像确认是否仍有需求。
  **进一步探讨**：对照安装版本的官方变更说明与本地正常恢复结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 历史条目如何清理，什么时候会影响其他本机窗口？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

固定实现只扫描当前请求所携带的 Cookie 名称，收集符合启动命名约定的条目，保留尾部一小组及与当前访问地址一致的名字。删除通过当前响应的过期指令下发，单次响应设置固定上限。包装响应写入时合并宿主原有 Set-Cookie，减少提前写入后被欢迎页覆盖的情况。插件没有把 Cookie 值用于发起认证，认证主体仍是宿主。

当前请求被宿主交给监听器之后才能清理，浏览器如果不接受删除或命名约定改变，条目可能保留。用请求顺序近似最近启动依赖客户端行为。同一站点共享历史状态的其他较早活跃窗口可能需要重新登录，保留当前窗口名字并不能保证同站点所有实例继续有效。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:149-187](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L149-L187)

仅从当前报头切分并筛选名字，按请求顺序维护尾部。

<details>
<summary>查看原文（39行）</summary>

```text
  /**
   * Delete the launch cookies this instance will never authenticate on the
   * response that answers the current request.
   *
   * @param req - incoming request carrying the browser jar.
   * @param res - response being prepared; deletions are merged when it writes
   *   its headers, so an object-form `writeHead` cannot replace them.
   */
  function retire(req, res) {
    const header = req.headers.cookie
    if (typeof header !== 'string' || !header.includes(PREFIX)) return

    // One pass over the header: `seen` holds each minted name once in browser
    // order, `newest` the raw tail, which is what "newest keep" means.
    const seen = new Set()
    const newest = []
    let start = 0
    do {
      let stop = header.indexOf(';', start)
      if (stop === -1) stop = header.length
      // Scan this segment only: searching from `start` to the end of the header
      // for every empty segment would make a `;`-heavy header quadratic.
      let at = -1
      for (let index = start; index < stop; index += 1) {
        if (header.charCodeAt(index) === 61) {
          at = index
          break
        }
      }
      if (at !== -1) {
        const name = header.slice(start, at).trim()
        if (name.length === MINTED_LENGTH && MINTED.test(name)) {
          seen.add(name)
          newest.push(name)
          if (newest.length > keep) newest.shift()
        }
      }
      start = stop + 1
    } while (start < header.length)
```

</details>

**依据 2 · 源码核查**：[index.js:190-208](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L190-L208)

保留当前名字并限制单响应删除。

<details>
<summary>查看原文（19行）</summary>

```text
    // Browsers emit the jar oldest first (RFC 6265 section 5.4), so the tail
    // holds the newest launches; the current authority is kept by name even
    // when it is not in that tail.
    const retained = new Set(newest)
    const current = currentCookie(req.headers.host) ?? bound
    if (current !== undefined) retained.add(current)

    const lines = []
    for (const name of seen) {
      if (retained.has(name)) continue
      lines.push(`${name}=; ${EXPIRATION}`)
      if (lines.length === MAX_RETIRE_PER_RESPONSE) break
    }
    if (lines.length === 0) return

    armCookies(res, lines)
    ctx.logger?.info?.(
      `auth-cookie-guard: retired ${String(lines.length)} launch cookie(s), kept ${String(retained.size)}`,
    )
```

</details>

**依据 3 · 源码核查**：[index.js:279-307](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L279-L307)

在响应提交时合并宿主已有 Set-Cookie。

<details>
<summary>查看原文（29行）</summary>

```text
function armCookies(res, lines) {
  const state = res[COOKIES] ?? (res[COOKIES] = { lines: [], armed: false })
  for (const line of lines) state.lines.push(line)
  if (state.armed) return
  state.armed = true

  const writeHead = res.writeHead
  res.writeHead = function (statusCode, statusMessage, headers) {
    let message
    if (typeof statusMessage === 'string') message = statusMessage
    else headers = statusMessage

    const pending = state.lines
    if (Array.isArray(headers)) {
      const merged = headers.slice()
      for (const line of pending) merged.push('set-cookie', line)
      headers = merged
    } else if (headers !== undefined && headers !== null) {
      const copy = {}
      const cookies = []
      for (const key of Object.keys(headers)) {
        const value = headers[key]
        if (key.toLowerCase() !== 'set-cookie') copy[key] = value
        else if (Array.isArray(value)) for (const item of value) cookies.push(item)
        else if (value !== undefined) cookies.push(value)
      }
      for (const line of pending) cookies.push(line)
      copy['set-cookie'] = cookies
      headers = copy
```

</details>

**依据 4 · 作者声明**：[README.md:42-46](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/README.md#L42-L46)

作者写明不参与认证并指出同站点多实例影响。

```text
- **只看请求自己的 cookie**：插件在 Host 进程内只能看到发往本监听的请求所携带的 Cookie，也就是请求者自己浏览器的那一份；不跨用户、不读取磁盘上的其他 cookie 库。
- **只读名字与顺序**：从 1.0.4 起不解码 cookie 值、不记录任何 cookie 名字或值；整个包只 import `node:crypto`，没有网络、文件、子进程调用。回归测试里有一例专门守着「名字和值不进日志」。
- **不参与认证**：它从不改写、重签或保留认证凭据，也不做登录判断；删除指令只是把请求者自己 jar 里本次实例不再用的启动 cookie 清掉，认证仍由 DSH 自己的签名校验负责。
- **头部预算的副作用**：默认把监听器的 `maxHeaderSize` 提到 64 KiB。默认回环监听下这只影响本机；如果把 DSH 绑到回环之外，远端请求可以多占每连接头部内存——对外暴露时应加反向代理/访问控制，或把 `maxHeaderBytes` 调低。
- **同 host 多实例**：浏览器 cookie 按 host 共享，插件会退休「最新 `keep` 条 + 当前端口」之外的启动 cookie；同一份 profile 同时跑多个实例时，较旧实例的登录可能被清理，需要重新走一次欢迎页握手。当前实例自己的 cookie 始终保留。
```

#### 缺口

- 当前桌面浏览器组合对顺序和删除响应的处理未运行确认。
  **影响**：多窗口环境中兼容及退出成本无法确认。
  **进一步探讨**：仅在授权隔离的本机配置记录普通登录、停用和多窗口状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 启用或退出这个兼容层会改变什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

注入依赖 Node 的可变监听器及加载顺序。守护只提高预算，停用监听器前移除并在值仍匹配时恢复旧预算，保留期间其他组件可能作出的变化。响应已发给浏览器的删除无法靠卸载回写，登录旧窗口可能需要正常重新授权。对已经升级至确认包含宿主修复的团队，维护兼容层没有额外使用必要。

首次应先确认实际宿主版本与登录故障符合场景，只在隔离的本机配置观察当前登录是否保留。持续成本来自更新宿主时核对兼容、允许更大头部的资源影响以及帮助旧实例重新授权，现无定量。实际登录和常用窗口正常即可保留，仍出现拒绝或正常窗口退出就返回原启动方案和正常站点恢复流程。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:72-97](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L72-L97)

默认参数和响应上限设了界限。

<details>
<summary>查看原文（26行）</summary>

```text
/** Defaults, overridable from the profile patch row. */
const DEFAULTS = {
  maxHeaderBytes: 64 * 1024,
  keep: 4,
}

/** Bounds that keep a misconfiguration from disabling either guard. */
const LIMITS = {
  maxHeaderBytes: [16 * 1024, 1024 * 1024],
  keep: [1, 64],
}

/** Attributes that delete a cookie for its exact host and path. */
const EXPIRATION = 'Max-Age=0; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT'

/**
 * Cap per response so a huge jar cannot produce an unbounded reply.
 *
 * `dsh-auth-` plus 43 digest characters is the only name shape accepted, so
 * one deletion line is ~125 bytes on the wire; 96 of them stay near 12 KiB.
 * That clears the 16 KiB default response-header budget of Node HTTP clients
 * (a 128-line reply made `fetch` fail to decode the handshake) and is far
 * below what browsers accept. A jar larger than this drains across later
 * requests instead of risking one oversized response.
 */
const MAX_RETIRE_PER_RESPONSE = 96
```

</details>

**依据 2 · 源码核查**：[index.js:112-129](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L112-L129)

依赖已启动的 Node 监听器。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx, config = {}) {
  const webServer = ctx.webServer
  const server = webServer?.server

  if (server === void 0) {
    ctx.logger?.warn('auth-cookie-guard: webServer has no listener yet, nothing to guard')
    return
  }

  const maxHeaderBytes = bounded(config.maxHeaderBytes, DEFAULTS.maxHeaderBytes, LIMITS.maxHeaderBytes)
  const keep = bounded(config.keep, DEFAULTS.keep, LIMITS.keep)

  // Node reads this per connection, so the value applies to connections that
  // have not been accepted yet — the handshake we are trying to rescue.
  const previous = server.maxHeaderSize
  // Only raise: a Host that already allows a larger budget keeps it.
  const applied = Math.max(previous ?? 0, maxHeaderBytes)
  server.maxHeaderSize = applied
```

</details>

**依据 3 · 源码核查**：[index.js:211-217](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L211-L217)

停用撤掉监听并有条件恢复预算。

```text
  ctx.effect(() => {
    server.prependListener('request', retire)
    return () => {
      server.removeListener('request', retire)
      if (server.maxHeaderSize === applied) server.maxHeaderSize = previous
    }
  })
```

**依据 4 · 作者声明**：[README.md:4-6](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/README.md#L4-L6)

作者将宿主内置修复列为升级替代。

```text

**兼容性**：DSH 0.2.2-rc2 起宿主已内置修复本问题（上游说明），已修复版本不再需要它；插件保持向后兼容，支持所有仍使用 `dsh-auth-<43 位 base64url>` 命名规则的 DSH 版本（含旧版与已修复版本），命名规则变化时退化为「只提升预算、不再清理」。在已修复版本上，若 jar 里还有旧版遗留的 cookie 会顺手清理，没有可删项时不碰 `writeHead`；预算只抬高，不会把宿主已有的更大值降回来。

```

#### 缺口

- 没有连接资源占用或不同恢复路径所用工时。
  **影响**：不能判断长期提高预算的运维净收益。
  **进一步探讨**：比较升级、正常站点清理与临时兼容层的恢复时间和确认成本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 能否先判断宿主是否已有修复，减少迁移后的兼容层负担？

**研究主题**：新假设与验证

#### 完整回答

固定安装主要靠作者兼容说明以及监听器是否存在判断。可以验证一个只读的兼容检测流程，将实际宿主版本、正常登录状态和插件是否有必要呈现给本机管理员，然后明确要求退出旧兼容层。这个提议服务于变更决策，现有守护没有检测已修复宿主版本的入口。

在授权本机稳定环境对照已核版本的正常登录和停用之后的常用窗口，观察误保留率与恢复时间；如果只读检测无法准确区分旧配置和正确升级状态，或新提示没有减少误操作，应保留人工版本核对。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:112-129](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L112-L129)

当前 apply 判断监听器并按预算执行，未读宿主发布版本。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx, config = {}) {
  const webServer = ctx.webServer
  const server = webServer?.server

  if (server === void 0) {
    ctx.logger?.warn('auth-cookie-guard: webServer has no listener yet, nothing to guard')
    return
  }

  const maxHeaderBytes = bounded(config.maxHeaderBytes, DEFAULTS.maxHeaderBytes, LIMITS.maxHeaderBytes)
  const keep = bounded(config.keep, DEFAULTS.keep, LIMITS.keep)

  // Node reads this per connection, so the value applies to connections that
  // have not been accepted yet — the handshake we are trying to rescue.
  const previous = server.maxHeaderSize
  // Only raise: a Host that already allows a larger budget keeps it.
  const applied = Math.max(previous ?? 0, maxHeaderBytes)
  server.maxHeaderSize = applied
```

</details>

**依据 2 · 源码核查**：[index.js:211-217](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/index.js#L211-L217)

卸载清理让检测后的退出具有本地观测点。

```text
  ctx.effect(() => {
    server.prependListener('request', retire)
    return () => {
      server.removeListener('request', retire)
      if (server.maxHeaderSize === applied) server.maxHeaderSize = previous
    }
  })
```

**依据 3 · 作者声明**：[README.md:4-6](https://github.com/jitianjiyan/dsh-auth-cookie-guard/blob/d60962a7fac4ab47c67bec515d5510de7374f8e8/README.md#L4-L6)

作者提供版本声明供后续核验。

```text

**兼容性**：DSH 0.2.2-rc2 起宿主已内置修复本问题（上游说明），已修复版本不再需要它；插件保持向后兼容，支持所有仍使用 `dsh-auth-<43 位 base64url>` 命名规则的 DSH 版本（含旧版与已修复版本），命名规则变化时退化为「只提升预算、不再清理」。在已修复版本上，若 jar 里还有旧版遗留的 cookie 会顺手清理，没有可删项时不碰 `writeHead`；预算只抬高，不会把宿主已有的更大值降回来。

```

#### 缺口

- 缺乏覆盖不同发行载体的权威版本矩阵和用户决策记录。
  **影响**：检测能否稳健缩小使用范围仍属假设。
  **进一步探讨**：对照固定发行材料和隔离登录验收记录。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
