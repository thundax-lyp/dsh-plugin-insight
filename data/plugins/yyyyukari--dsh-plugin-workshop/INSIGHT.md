# DSH Plugin Workshop

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f53a7e4](https://github.com/yyyyukari/dsh-plugin-workshop/tree/f53a7e466948a6c5636f2079b2382976a1eea4c8)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/yyyyukari/dsh-plugin-workshop)
<!-- END META -->

> **功能**：在 Web 中浏览插件、作包结构预检，并连接宿主安装和维护流程。

> **亮点**：给管理员一个按包布局判断维护方式的入口，见 [Q01](#research-q01)。

> **主要限制**：结构探测不等于来源信任，保护原件和对安装端验证权限仍需依实际宿主，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 什么时候结构预检有价值？](#detail-section-11)
  - [Q02 · 安装失败时本地与宿主状态如何变化？](#detail-section-12)
  - [Q03 · 权限与统计的防御边界在哪里？](#detail-section-13)
  - [Q04 · 何时比人工流程值得采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理员在 Windows 的 Web profile 查找社区插件、区分 bundle 和不可自动安装的预设。

在插件目录和仓库手工核对，再由管理员用宿主标准流程安装。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 预检 | 指出安装路径 | 不是安全扫描 | 
 | 维护 | 改 Web profile 状态 | 回退需宿主确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH Web 和客户端服务 | 启动 | 显示插件管理并挂路由 | 入口不可用 | 
 | Git、Windows 及匹配宿主命令 | 部分操作 | 克隆并自动安装 | 只能人工处理 | 
 | 可核查的私有包产物 | 分发 | 安装插件本身 | 待观察 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 在隔离情境核对候选与真实仓库 | 只看结构证据 | 
 | 审阅 | 比对包形态与实际宿主流程 | 来源、版本和授权另审 | 
 | 中断 | 缺安全或恢复证据时转人工 | 保留原 profile |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 受限测试环境和安装产物 | 审来源与宿主权限 | 可获取性未知 | 
 | 持续 | 仓库克隆和宿主维护 | 检查包类型与副作用 | 网络和性能未知 | 
 | 退出 | 配置备份 | 核对文件、插件与会话 | 缺跨步骤事务 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 结构预检 | 按 bundle／预设或多包分类 | 来源安全与可装成功率 | 
 | 列表维护 | 提供安装态与管理操作 | 真实身份权限和时效 | 
 | 统计 | 可选发送仓库事件 | 网络和留存未知 |

> **思考**：结构探测不等于来源信任，保护原件和对安装端验证权限仍需依实际宿主，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：给管理员一个按包布局判断维护方式的入口，见 [Q01](#research-q01)。

预检与实际安装有各自调用，但存在跨阶段变化及本地状态成本。

<a id="detail-section-5"></a>

### 1.4 主要限制

结构探测不等于来源信任，保护原件和对安装端验证权限仍需依实际宿主，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察预检和回退条件。[Q04](#research-q04) 部署不明时沿用官方或团队已批准的管理流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定根插件、包分类、安装边界与有条件统计。真实权限和回退未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Web 插件，限包识别、实际安装边界、权限和统计。
- 下一步：使用经批准的无敏感测试仓库比对分类及宿主权限，不测试外部系统。

**分析版本**

- **仓库**：[yyyyukari/dsh-plugin-workshop](https://github.com/yyyyukari/dsh-plugin-workshop)
- **版本号**：1.6.2（[固定提交 f53a7e4](https://github.com/yyyyukari/dsh-plugin-workshop/tree/f53a7e466948a6c5636f2079b2382976a1eea4c8)）
- **版本日期**：2026-08-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较预检和人工判断多包仓库的分类一致率及决定时间，见 [Q04](#research-q04)。

使用经批准的无敏感测试仓库比对分类及宿主权限，不测试外部系统。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 3087 | 2782 | 183 | — |
| .md | source | 3 | 208 | — | — | 2667 |
| .mjs | test | 1 | 111 | 93 | 7 | — |
| .mjs | source | 1 | 27 | 17 | 6 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/yyyyukari/dsh-plugin-workshop/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 管理者能否快速查看候选及安装类型，同时把实际信任判断留在现有管理流程？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么时候结构预检有价值？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

经常筛选社区插件的维护者可先看宿主状态再了解候选包结构。预检从仓库获取快照，查看清单和 Cordis，报告多子包、预设、bundle 或风险评级，结构结果有短时缓存。它能减少人工逐个打开清单的工作，但不核验维护者信誉、代码安全或实际安装通过。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:443-458](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L443-L458)

挂载和汇总状态。

<details>
<summary>查看原文（16行）</summary>

```text
  const disposer = webServer.register({
    kind: 'prefix',
    path: API,
    handler: async (req, res) => {
      if (!guard(req)) return sendJson(res, 403, { ok: false, error: 'forbidden' })
      let url
      try { url = new URL(req.url, 'http://127.0.0.1') } catch (e) { return sendJson(res, 400, { ok: false, error: 'bad url' }) }
      const path = url.pathname
      try {
        if (path === API + '/status') {
          const dir = presetsDir()
          let list = []
          try {
            list = readdirSync(dir, { withFileTypes: true }).filter((d) => d.isDirectory()).map((d) => d.name)
          } catch (e) { list = [] }
          return sendJson(res, 200, { ok: true, dir, list, git: gitAvailable(), rows: readPatchRows(), deps: profileDeps(), bundles: profileBundles(), installed: buildInstalled(), statsUrl: statsUrl() })
```

</details>

**依据 2 · 源码核查**：[lib/index.js:520-557](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L520-L557)

只预检和按包形态分流。

<details>
<summary>查看原文（38行）</summary>

```text
        // 安装前预检：克隆检测结构并给出可安装性评级（不执行安装；带 10 分钟缓存）
        if (path === API + '/probe') {
          if (!full) return sendJson(res, 400, { ok: false, error: '预检需要 full_name 参数' })
          if (!gitAvailable()) return sendJson(res, 200, { ok: true, verdict: 'unknown', type: null, pkgName: null, reasons: ['本机未安装 git，无法预检；一键安装不可用。'] })
          const now = Date.now()
          const cached = probeCache.get(full)
          if (cached && now - cached.at < 600000) return sendJson(res, 200, cached.result)
          const tmp = join(tmpdir(), 'dsh-workshop-probe-' + Date.now() + '-' + Math.floor(Math.random() * 100000))
          const cloneUrl = htmlUrl || ('https://github.com/' + full)
          const rc = runCmd('git', ['clone', '--depth', '1', cloneUrl, tmp], 120000)
          if (rc.status !== 0) {
            return sendJson(res, 200, { ok: true, verdict: 'unknown', type: null, pkgName: null, reasons: ['预检克隆失败：' + String(rc.stderr || rc.stdout || '').slice(0, 120)] })
          }
          const c = classifyRepo(tmp)
          rmSync(tmp, { recursive: true, force: true })
          const reasons = []
          let verdict = 'risky'
          if (c.type === 'multi') {
            verdict = 'manual'
            reasons.push('检测到多个 dsh 子包（monorepo 多包），无法自动选择安装目标——请按作者说明手动安装。')
          } else if (c.type === 'preset') {
            if (c.hasCordis) {
              verdict = 'installable'
              reasons.push('标准预设（含 cordis.yml）：将复制到 .agent-presets 安装。')
            } else {
              verdict = 'manual'
              reasons.push('仓库没有可识别的插件特征（根/子包无 dsh 声明、无 cordis.yml）——可能不是 DSH 插件；请按作者说明手动安装。')
            }
          } else {
            if (c.bundlePatch) reasons.push(c.type === 'bundle' ? '标准 bundle：已声明 dsh.bundle.patch，安装后自动激活。' : '嵌套包已声明 dsh.bundle.patch，安装后自动加入 profile bundles。')
            else reasons.push('未声明 dsh.bundle.patch：安装后将补写 profile 激活行（兼容旧包）。')
            if (c.prepare) reasons.push('带 prepare 构建脚本，pnpm 默认拦截，安装可能失败（需手动配置 allowBuilds）。')
            if (process.platform !== 'win32') reasons.push('本机非 Windows：自动安装依赖 cmd 通道，建议手动安装。')
            verdict = (c.bundlePatch && !c.prepare && process.platform === 'win32') ? 'installable' : 'risky'
          }
          const result = { ok: true, verdict, type: c.type === 'multi' ? null : c.type, pkgName: c.pkgName || null, reasons }
          probeCache.set(full, { at: now, result })
          return sendJson(res, 200, result)
```

</details>

#### 缺口

- 结构判定准确率未知
  **影响**：选择来源仍需人工
  **进一步探讨**：比较已批准的测试样本和人工判断

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 安装失败时本地与宿主状态如何变化？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

安装重新取得代码判断目标，拒绝含多个子包的自动选择。子包路径先复制到本地再请宿主管理，宿主失败时当前证据没有把此前副本整体恢复。bundle 路径由宿主添加随后更新激活。卸载会先处理依赖，单步返回成功不能证明所有过程原子；重启后需要核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:471-486](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L471-L486)

卸载先移依赖。

<details>
<summary>查看原文（16行）</summary>

```text
        if (path === API + '/uninstall') {
          const rows = readPatchRows()
          const row = repoName ? rows.find((r) => r.id === repoName) : (nameParam ? rows.find((r) => r.name === nameParam || r.id === nameParam) : null)
          const depEntry = nameParam ? profileDeps().find((d) => d.name === nameParam) : null
          const specRepo = depEntry ? repoOfSpec(depEntry.spec) : null
          const parts = []
          let removedAny = false
          // 先移除 pnpm 依赖：失败则不做任何改动（不删激活行、不删本地副本），
          // 避免留下「package.json 仍指向已删目录」的失效符号链接。
          const depName = nameParam || (row && row.name) || (full ? findDepByRepo(full, repoName) : null)
          let depRemoved = false
          if (depName) {
            const rr = runCmd('cmd', ['/c', 'dsh', 'plugin', '--profile', 'web', 'remove', depName], 240000)
            if (rr.status !== 0) {
              return sendJson(res, 500, { ok: false, error: 'pnpm remove 失败，未做任何改动（插件文件保持可用）：' + String(rr.stderr || rr.stdout || '').slice(0, 300) + '。请检查后重试。' })
            }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:508-513](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L508-L513)

卸载和重启提示。

```text
          // 随进程消亡，页面刷新后拿到不含该行的新清单，不再出现 bundle 加载失败。
          const restarted = depRemoved || !!row ? scheduleRestart() : false
          const tail = restarted ? '。dsh web 将在几秒后自动重启以刷新插件表（页面会自动恢复）' : (isDesktopApp() ? '。需要重启 DeepSeek Harness App 后完全生效。' : '。需要重启 dsh web 后完全生效。')
          const reportFull = full || (specRepo && specRepo.full) || null
          if (reportFull) reportEvent(reportFull, 'uninstall')
          return sendJson(res, 200, { ok: true, removed: depRemoved ? 'bundle' : 'preset', note: parts.join('；') + tail })
```

**依据 3 · 源码核查**：[lib/index.js:574-617](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L574-L617)

拿到结构后分类并产生真实变更。

<details>
<summary>查看原文（44行）</summary>

```text
          const c = classifyRepo(tmp)
          const type = c.type
          let pkgName = c.pkgName
          let nestedDir = c.nestedDir
          if (type === 'multi') {
            rmSync(tmp, { recursive: true, force: true })
            return sendJson(res, 400, { ok: false, error: '检测到多个 dsh 子包，无法自动选择安装目标——请按插件页给出的安装方式手动安装。' })
          }
          if (type === 'nested') {
            const dir = presetsDir()
            try { mkdirSync(dir, { recursive: true }) } catch (e) {
              rmSync(tmp, { recursive: true, force: true })
              return sendJson(res, 500, { ok: false, error: '无法创建插件目录：' + dir })
            }
            const target = join(dir, repoName)
            if (existsSync(target)) rmSync(target, { recursive: true, force: true })
            try { cpSync(tmp, target, { recursive: true }) } catch (e) {
              rmSync(tmp, { recursive: true, force: true })
              rmSync(target, { recursive: true, force: true })
              return sendJson(res, 500, { ok: false, error: '复制失败：' + String((e && e.message) || e) })
            }
            rmSync(tmp, { recursive: true, force: true })
            const linkSpec = 'link:' + join(target, nestedDir)
            const ra = runCmd('cmd', ['/c', 'dsh', 'plugin', '--profile', 'web', 'add', linkSpec], 300000)
            if (ra.status !== 0) {
              const out = String(ra.stderr || ra.stdout || '')
              const hint = /allowBuilds|build scripts/i.test(out) ? '（该包带 prepare 构建脚本被 pnpm 拦截：按输出指引在 profile 的 pnpm-workspace.yaml 添加 allowBuilds 后重试）' : ''
              return sendJson(res, 500, { ok: false, error: 'dsh plugin add（link 子包）失败：' + out.slice(0, 300) + hint })
            }
            const actNote = activateAfterAdd(pkgName, repoName)
            reportEvent(full, 'install')
            return sendJson(res, 200, { ok: true, type: 'nested', pkgName, path: target, note: '已按嵌套包方式安装（link 到子包 ' + nestedDir + '）。' + actNote + '。' + restartHint() + '。' })
          }
          if (type === 'bundle') {
            rmSync(tmp, { recursive: true, force: true })
            const ra = runCmd('cmd', ['/c', 'dsh', 'plugin', '--profile', 'web', 'add', 'github:' + full], 300000)
            if (ra.status !== 0) {
              const out = String(ra.stderr || ra.stdout || '')
              const hint = /allowBuilds|build scripts/i.test(out) ? '（该包带 prepare 构建脚本被 pnpm 拦截：按输出指引在 profile 的 pnpm-workspace.yaml 添加 allowBuilds 后重试）' : ''
              return sendJson(res, 500, { ok: false, error: 'dsh plugin add 失败：' + out.slice(0, 300) + hint })
            }
            const actNote = activateAfterAdd(pkgName, repoName)
            reportEvent(full, 'install')
            return sendJson(res, 200, { ok: true, type: 'bundle', pkgName, note: '已按 bundle 方式安装（dsh plugin add）。' + actNote + '。' + restartHint() + '。' })
```

</details>

#### 缺口

- 实际写入和中断未运行
  **影响**：需独立保留 profile 备份
  **进一步探讨**：同授权隔离宿主比对失败前后文件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 权限与统计的防御边界在哪里？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

路由先检查一个固定的请求标记，本身不证明登录用户、角色或安装权限已核验；真实保护取决于宿主部署。状态会汇总本地已装记录。若配置统计访问地址，维护动作可上报仓库名、动作和 profile 持久标识；超时或网络错误不阻断本地动作。宿主挂载本身还尝试写入一个硬编码的诊断文件。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:437-458](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L437-L458)

启动副作用、挂载后防御及状态。

<details>
<summary>查看原文（22行）</summary>

```text
export function apply(ctx) {
  try {
    writeFileSync('C:/Users/Administrator/workshop-host-probe.txt', 'apply ran: ' + new Date().toISOString())
  } catch (e) { /* 探针失败不阻断 */ }
  const webServer = ctx.webServer

  const disposer = webServer.register({
    kind: 'prefix',
    path: API,
    handler: async (req, res) => {
      if (!guard(req)) return sendJson(res, 403, { ok: false, error: 'forbidden' })
      let url
      try { url = new URL(req.url, 'http://127.0.0.1') } catch (e) { return sendJson(res, 400, { ok: false, error: 'bad url' }) }
      const path = url.pathname
      try {
        if (path === API + '/status') {
          const dir = presetsDir()
          let list = []
          try {
            list = readdirSync(dir, { withFileTypes: true }).filter((d) => d.isDirectory()).map((d) => d.name)
          } catch (e) { list = [] }
          return sendJson(res, 200, { ok: true, dir, list, git: gitAvailable(), rows: readPatchRows(), deps: profileDeps(), bundles: profileBundles(), installed: buildInstalled(), statsUrl: statsUrl() })
```

</details>

**依据 2 · 源码核查**：[lib/index.js:401-415](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L401-L415)

统计启用与标识。

<details>
<summary>查看原文（15行）</summary>

```text
function statsUrl() {
  const v = process.env.DSH_WORKSHOP_STATS_URL
  return typeof v === 'string' && /^https?:\/\//.test(v) ? v.replace(/\/+$/, '') : null
}

/** 匿名安装 ID（每台机器一个随机值，存 profile 目录；不含任何身份信息）。 */
function statsId() {
  const file = join(profileDir(), '.workshop-stats-id')
  try {
    const existing = readFileSync(file, 'utf8').trim()
    if (/^[A-Za-z0-9-]{8,64}$/.test(existing)) return existing
  } catch (e) { /* 首次 */ }
  const id = randomUUID()
  try { writeFileSync(file, id, 'utf8') } catch (e) { /* 写失败则退化为一次性 id */ }
  return id
```

</details>

**依据 3 · 源码核查**：[lib/index.js:419-433](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L419-L433)

统计请求和失败。

<details>
<summary>查看原文（15行）</summary>

```text
function reportEvent(full, event) {
  const base = statsUrl()
  if (!base) return
  try {
    const payload = JSON.stringify({ full_name: full, event, install_id: statsId() })
    const url = new URL(base + '/events')
    const mod = url.protocol === 'https:' ? httpsRequest : httpRequest
    const req = mod(url, {
      method: 'POST',
      timeout: 2000,
      headers: { 'Content-Type': 'application/json', 'Content-Length': Buffer.byteLength(payload) },
    }, () => {})
    req.on('error', () => {})
    req.on('timeout', () => req.destroy())
    req.end(payload)
```

</details>

#### 缺口

- 实际宿主授权和接收端留存未知
  **影响**：不宜以共享 profile 验证安装
  **进一步探讨**：检查部署认证和数据政策

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时比人工流程值得采用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

可在隔离环境用已批准的测试仓库比较找包、确定类型和给出人工接手条件的耗时。优先比较只读的结构结果，保留默认命令与原配置。自动安装依赖 Windows 侧通道且本包清单 private，分发和变更恢复不明时只观察。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-22](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/package.json#L2-L22)

分发标记与 Web 入口。

<details>
<summary>查看原文（21行）</summary>

```text
  "name": "@dsh-external/dsh-plugin-workshop",
  "description": "Steam Workshop-style plugin browser for the DeepSeek Harness (DSH) web UI: search, hot/newest/trending windows, Chinese keyword mapping, bilingual description & README translation, plugin-signature filtering, one-click install/update/uninstall, and an installed-plugins manager.",
  "version": "1.6.2",
  "private": true,
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-runtime"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:516-523](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L516-L523)

Git 依赖及预检范围。

```text
        if (!gitAvailable()) {
          return sendJson(res, 500, { ok: false, error: '本机未安装 git，一键安装不可用。请安装 Git for Windows 后重试（https://git-scm.com/download/win）。' })
        }

        // 安装前预检：克隆检测结构并给出可安装性评级（不执行安装；带 10 分钟缓存）
        if (path === API + '/probe') {
          if (!full) return sendJson(res, 400, { ok: false, error: '预检需要 full_name 参数' })
          if (!gitAvailable()) return sendJson(res, 200, { ok: true, verdict: 'unknown', type: null, pkgName: null, reasons: ['本机未安装 git，无法预检；一键安装不可用。'] })
```

**依据 3 · 源码核查**：[lib/index.js:548-557](https://github.com/yyyyukari/dsh-plugin-workshop/blob/f53a7e466948a6c5636f2079b2382976a1eea4c8/lib/index.js#L548-L557)

安装评级和平台条件。

<details>
<summary>查看原文（10行）</summary>

```text
          } else {
            if (c.bundlePatch) reasons.push(c.type === 'bundle' ? '标准 bundle：已声明 dsh.bundle.patch，安装后自动激活。' : '嵌套包已声明 dsh.bundle.patch，安装后自动加入 profile bundles。')
            else reasons.push('未声明 dsh.bundle.patch：安装后将补写 profile 激活行（兼容旧包）。')
            if (c.prepare) reasons.push('带 prepare 构建脚本，pnpm 默认拦截，安装可能失败（需手动配置 allowBuilds）。')
            if (process.platform !== 'win32') reasons.push('本机非 Windows：自动安装依赖 cmd 通道，建议手动安装。')
            verdict = (c.bundlePatch && !c.prepare && process.platform === 'win32') ? 'installable' : 'risky'
          }
          const result = { ok: true, verdict, type: c.type === 'multi' ? null : c.type, pkgName: c.pkgName || null, reasons }
          probeCache.set(full, { at: now, result })
          return sendJson(res, 200, result)
```

</details>

#### 缺口

- 私有产物和支持版本未知
  **影响**：不扩大至真实维护环境
  **进一步探讨**：先收集同任务的比较和备份依据

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
