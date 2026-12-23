# dsh-remote

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c62f209](https://github.com/flymysql/dsh-remote/tree/c62f2097258d236da789f07e13fb94b32dbaa88b)

<!-- BEGIN META -->
[![GitHub ★ 474](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=474&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/flymysql/dsh-remote) [![npm 30d 651,556](https://img.shields.io/static/v1?label=npm+30d&message=651%2C556&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote)
<!-- END META -->

> **功能**：在 DSH 中连接 SSH 工作区，浏览目录并编辑远程文件。

> **亮点**：[Q01](#research-q01) 判为远端时可在应用中浏览目录，缺少浏览能力就明确要求路径，避免等待另一台机器上的弹窗。

> **主要限制**：[Q03](#research-q03) 文件检查和更名分两步进行，写入前的核对能覆盖所有并发修改吗？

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
  - [Q01 · 远端浏览器能看到哪种目录选择器？](#detail-section-11)
  - [Q02 · 连接与超时能证明操作结果吗？](#detail-section-12)
  - [Q03 · 混合换行的文件适合直接替换吗？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多机维护者需要辨认宿主目录并保留文件原有换行。

通过现有 SSH 会话手工定位目录并用编辑器比较文件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|目录选择|查看宿主路径|依赖浏览服务|
|文本编辑|替换指定内容|仍需核对最终差异|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|DSH 工具和提示服务|是|注册工具|无法挂载|
|已授权 SSH 环境|远程维护必需|访问目标|无法核对内容|
|目录浏览服务|可选|网页选目录|需手填路径|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|维护者准备有版本记录的测试副本|核对目标|
|加载|检查目录选择器|无法识别时退出|
|执行|在副本比较单处替换|歧义则停|
|验收|独立核对差异|非预期修改回滚|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|测试环境费用未知|核实路径与授权|耗时未测|
|持续使用|远端读写量未知|审阅差异|文件大小影响等待|
|失败恢复|重读成本未知|核对版本并恢复|并发冲突需人工判断|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|目录选择|远端分支可回退|部署环境识别率|
|文本替换|保留局部换行|并发效果|

> **思考**：[Q03](#research-q03) 文件检查和更名分两步进行，写入前的核对能覆盖所有并发修改吗？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 判为远端时可在应用中浏览目录，缺少浏览能力就明确要求路径，避免等待另一台机器上的弹窗。

请求结束清除计时器，文件提交前另作冲突检查，分别控制本机等待与远端内容变更。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 文件检查和更名分两步进行，写入前的核对能覆盖所有并发修改吗？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q02](#research-q02) 先在隔离副本核对目录与只读内容，再审阅差异；结果不明时回到原有维护会话。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查选择器与写前检查，未执行远程连接。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/boot.js、lib/index.js、lib/main.js、lib/routes-workspace.js、lib/local-pick.js、lib/client.js、lib/backend-choice.js、lib/powershell-session.js、lib/text-edit.js、lib/remote-write.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核查目录选择、传输选择和文本替换，未测试远程环境或同步功能。
- 下一步：比较测试副本的路径、预期差异与最终文件，记录额外复核时间。

**分析版本**

- **仓库**：[flymysql/dsh-remote](https://github.com/flymysql/dsh-remote)
- **版本号**：2.1.1（[固定提交 c62f209](https://github.com/flymysql/dsh-remote/tree/c62f2097258d236da789f07e13fb94b32dbaa88b)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可并列显示路径、命中数与换行差异，比较误改和恢复时间。

比较测试副本的路径、预期差异与最终文件，记录额外复核时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 46 | 8119 | — | — | 156021 |
| .mjs | source | 47 | 5992 | 4992 | 767 | — |
| .js | source | 79 | 39161 | 28313 | 9785 | — |
| .mjs | test | 3 | 205 | 142 | 43 | — |
| .cjs | source | 2 | 663 | 386 | 246 | — |
| .mjs | example | 8 | 416 | 395 | 18 | — |
| .js | example | 2 | 37 | 33 | 4 | — |
| .js | test | 273 | 50691 | 41041 | 6050 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-23），可前往 [GitHub Issues](https://github.com/flymysql/dsh-remote/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：远程维护工作区时，怎样避免选择错误目录或误改文本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 远端浏览器能看到哪种目录选择器？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

维护者从浏览器选择的是宿主本地目录，不能把它当成浏览器所在机器的文件夹。补丁经 boot、index 转到主模块，工作区路由先判定请求是否来自远端。按默认策略判为远端时，有目录浏览服务就切到应用内列表，否则返回需要手填路径，避免等待看不到的系统对话框。判定受环境配置影响，不能仅据界面推断设备身份。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:30-33](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/package.json#L30-L33)

宿主与客户端导出。

```text
  "main": "lib/boot.js",
  "exports": {
    ".": "./lib/boot.js",
    "./client": "./lib/client.js",
```

**依据 2 · 源码核查**：[package.json:48-53](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/package.json#L48-L53)

补丁声明。

```text
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
```

**依据 3 · 源码核查**：[cordis.patch.yml:8-9](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/cordis.patch.yml#L8-L9)

挂载工作区。

```text
    - id: dsh-remote
      name: 'dsh-remote'
```

**依据 4 · 源码核查**：[lib/boot.js:3-4](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/boot.js#L3-L4)

进入 index。

```text
const indexUrl = new URL('./index.js' + new URL(import.meta.url).search, import.meta.url).href
const main = await import(indexUrl)
```

**依据 5 · 源码核查**：[lib/index.js:3-5](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/index.js#L3-L5)

加载主模块。

```text
const mainUrl = new URL('./main.js' + new URL(import.meta.url).search, import.meta.url).href
const retryUrl = mainUrl + (mainUrl.includes('?') ? '&' : '?') + 'dsh-heal=' + Date.now()
const { module: main, repaired } = await importWithSelfHeal(() => import(mainUrl), { retryImporter: () => import(retryUrl) })
```

**依据 6 · 源码核查**：[lib/main.js:5428-5431](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/main.js#L5428-L5431)

组装路由。

```text
    ...createWorkspaceRoutes({
      sendJson, readBody, parseJsonObject, config, pool, backendFor, status, isRemoteDir, persistWorkspace, ensureMirror,
      aliasOf, activeMachine, activeMirrorOrigin, startAutoPush, applyRequestedMachine, registerMirroredWorkspace, localPickCapability,
      pickLocalNative, listLocalDrives, probeMachineRecord, setCurrent, knownHostsFile, prepareMirrorTarget, machineForId: (id) => machines.find((m) => m.id === id),
```

**依据 7 · 源码核查**：[lib/routes-workspace.js:173-179](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/routes-workspace.js#L173-L179)

判定来源。

```text
          const remoteClient = pickRequestIsRemote(req)
          const fallback = localPickFallback({ remoteClient, capability: cap })
          // The host's own native capability (DSH Desktop's koffi dialog on
          // macOS/Linux) paints on the HOST's display too, so it is gated by the
          // same rule as our own OS dialog: a remote browser must never wait
          // for a panel it cannot see (follow-up to #384).
          if (!remoteClient && cap && cap.kind === 'native' && typeof cap.pick === 'function') {
```

**依据 8 · 源码核查**：[lib/local-pick.js:46-48](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/local-pick.js#L46-L48)

判定存在配置例外。

```text
export function pickRequestIsRemote(req, env = process.env) {
  if (String(env.DSH_REMOTE_ALLOW_REMOTE_DIALOG || '') && env.DSH_REMOTE_ALLOW_REMOTE_DIALOG !== '0') return false
  const headers = (req && req.headers) || {}
```

**依据 9 · 源码核查**：[lib/local-pick.js:70-74](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/local-pick.js#L70-L74)

远端分支。

```text
export function localPickFallback({ remoteClient, capability }) {
  if (!remoteClient) return 'dialog'
  if (capability && capability.kind === 'browse' && typeof capability.list === 'function') return 'browse'
  return 'path-required'
}
```

**依据 10 · 源码核查**：[lib/routes-workspace.js:200-203](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/routes-workspace.js#L200-L203)

回传浏览或错误。

```text
            if (fallback === 'browse') return sendJson(res, 200, { ok: true, kind: 'browse', via: 'browse' })
            if (fallback === 'path-required') {
              return sendJson(res, 409, { ok: false, code: 'remote-client-needs-path', error: REMOTE_PICK_UNREACHABLE })
            }
```

**依据 11 · 源码核查**：[lib/client.js:3999-4010](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/client.js#L3999-L4010)

客户端呈现。

<details>
<summary>查看原文（12行）</summary>

```text
      const chooseLocal = () => {
        setLoading(true); setErr('')
        api('POST', '/dsh-remote/local-pick')
          .then((r) => {
            if (r && r.path) { setLoading(false); onPicked(String(r.path)) }
            // browse 后端（DSH Desktop / 无显示的远程宿主）：没有 OS 对话框可开
            // → 打开内置本机目录浏览器。
            else if (r && r.kind === 'browse') loadLocal('')
            else if (r && r.cancelled) { setLoading(false); setErr(tr('picker.cancelled')) }
            else { setLoading(false); setErr((r && r.error) || tr('picker.noSysPicker')) }
          })
          .catch((e) => { setLoading(false); setErr(String((e && e.message) || e) + tr('picker.typePath')) })
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 连接与超时能证明操作结果吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

不能。连接池根据机器条件和全局选择决定使用系统还是原生传输，这只回答走哪条路径。PowerShell 请求在完成时删除本地待处理项并清理计时器，可防旧计时器干扰后续请求。两者都没有核对预期文件内容，维护者仍须通过已批准会话复核目标和差异。

#### 证据与依据

**依据 1 · 源码核查**：[lib/main.js:1020-1027](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/main.js#L1020-L1027)

逐机器选择。

```text
      // Issue #51: the transport backend is a per-machine choice — an
      // enterprise Kerberos host needs `openssh` while its neighbours stay on
      // the native backend.
      backend: backendFor(eff, config),
      sshBinary: (eff && typeof eff.sshBinary === 'string') ? eff.sshBinary : config.sshBinary,
      // Identity-pinned pools never carry the shared active workspace: a
      // session passes its own mirror-resolved remote path explicitly.
      workspace: '',
```

**依据 2 · 源码核查**：[lib/backend-choice.js:64-73](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/backend-choice.js#L64-L73)

传输选择逻辑。

<details>
<summary>查看原文（10行）</summary>

```text
export function backendFor(m, cfg) {
  // Issue #351: a ~/.ssh/config ProxyCommand is a LOCAL command. Native (ssh2)
  // cannot run it and would dial the final host itself — for a bastion-only
  // target that is a guaranteed handshake timeout. `ssh <alias>` executes the
  // user's own ProxyCommand, so this machine is pinned to the ssh backend.
  if (m && m.requiresSystemSsh) return 'openssh'
  const chosen = String((m && m.backend) || (cfg && cfg.backend) || 'native')
  if (chosen === 'openssh') return 'openssh'
  return nativeUsableCredential(m) ? 'native' : 'openssh'
}
```

</details>

**依据 3 · 源码核查**：[lib/powershell-session.js:54-59](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/powershell-session.js#L54-L59)

清理请求。

```text
  _settle(id, entry, result) {
    if (!this.pending.has(id)) return
    this.pending.delete(id)
    if (entry.timer) clearTimeout(entry.timer)
    entry.finish(result)
  }
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 混合换行的文件适合直接替换吗？

**研究主题**：贡献与相对优势、效果与总成本、新假设与验证、采用判断

#### 完整回答

适合在有版本控制的副本中试验。相较整文件统一换行，替换按命中位置恢复局部行尾，保留前导标记，未指定次数又有多处命中时拒绝。写入前比对原文件并更名，但检查与更名分开，不能承诺覆盖所有并发。可把路径、命中数和换行差异放入同一预览，对比手工维护副本时的误改与回滚时间。若仍出现非目标差异就停止自动写入。按一次审阅通过的变更计远程读写、模型调用和复查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/text-edit.js:103-116](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/text-edit.js#L103-L116)

局部换行和歧义。

<details>
<summary>查看原文（14行）</summary>

```text
  for (let at; (at = haystack.indexOf(needle, from)) !== -1;) {
    from = at + needle.length
    if (++hits > limit) continue // count all ambiguous matches for the error
    const start = originalOffset(at)
    const end = originalOffset(from)
    const eol = meta.eol === 'mixed' ? eolAtLine(body, start, fileEol) : fileEol
    parts.push(body.slice(last, start), eol === '\r\n' ? replacement.replace(/\n/g, '\r\n') : replacement)
    last = end
    if (count && hits >= limit) break
  }
  if (!hits) return { ok: false, reason: 'not-found', ...meta }
  if (!count && hits > 1) return { ok: false, reason: 'ambiguous', hits, ...meta }
  parts.push(body.slice(last))
  return { ok: true, out: (meta.bom ? '\ufeff' : '') + parts.join(''), replaced: hits, ...meta }
```

</details>

**依据 2 · 源码核查**：[lib/main.js:3223-3240](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/main.js#L3223-L3240)

检查后写入并报告。

<details>
<summary>查看原文（18行）</summary>

```text
        const buf = before.bytes
        const content = decodeBuf(buf, args.encoding || config.encoding)
        const count = args.count == null ? 0 : Math.max(Number(args.count) || 1, 1)
        const plan = planLiteralReplacement(content, oldS, newS, { count })
        if (!plan.ok) {
          // Issue #457: name the file's line-ending style instead of a bare
          // "old text not found". Matching no longer depends on CRLF vs LF, so
          // this really is a content mismatch — saying so stops the model from
          // re-probing the file with rw_exec to rediscover the newline style.
          if (plan.reason === 'ambiguous') {
            throw new Error(`rw_edit: "old" appears ${plan.hits} times in ${p} — pass count=<n> to pick how many to replace`)
          }
          throw new Error(`rw_edit: old text not found in ${p} — stored with ${describeTextMeta(plan)}; matching already ignores CRLF vs LF, so the text itself differs`)
        }
        const out = plan.out
        await atomicRemoteWrite(sftp, before, encodeText(out, args.encoding || config.encoding))
        audit('edit', `edit ${p} (${plan.replaced} occurrence(s))`, 0, b)
        return { ok: true, bytes: encodeText(out, args.encoding || config.encoding).byteLength, change: fileChange(p, 'edit', content, out), text: `edited ${p}: replaced ${plan.replaced} occurrence(s)` }
```

</details>

**依据 3 · 源码核查**：[lib/remote-write.js:37-47](https://github.com/flymysql/dsh-remote/blob/c62f2097258d236da789f07e13fb94b32dbaa88b/lib/remote-write.js#L37-L47)

更名前复核原件。

<details>
<summary>查看原文（11行）</summary>

```text
    const current = await statOrMissing(sftp, path)
    if (!!stat !== !!current || stat && (stat.size !== current.size || stat.mtime !== current.mtime)) throw conflict()
    if (stat && typeof sftp.realpath === 'function' && await sftp.realpath(path) !== target) throw conflict()
    if (stat && bytes) {
      const latest = typeof sftp.readPartial === 'function'
        ? await sftp.readPartial(target, 0, bytes.byteLength + 1)
        : await sftp.readFile(target)
      if (!Buffer.from(latest).equals(Buffer.from(bytes))) throw conflict()
    }
    if (stat) await sftp.renameOverwrite(temporary, target)
    else await sftp.rename(temporary, target)
```

</details>

#### 缺口

- 未测不同远端文件系统的竞争与延迟。
  **影响**：不能证明较手工编辑更可靠。
  **进一步探讨**：对照测试副本的最终字节和版本差异。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
