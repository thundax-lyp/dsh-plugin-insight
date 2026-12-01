# dsh-remote

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3a24fd5](https://github.com/flymysql/dsh-remote/tree/3a24fd51143ab6753952221bede226e9c9d0e8f5)

<!-- BEGIN META -->
[![GitHub ★ 377](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=377&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/flymysql/dsh-remote) [![npm 30d 399,784](https://img.shields.io/static/v1?label=npm+30d&message=399%2C784&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remote)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中管理 SSH 远程工作区、浏览编辑文件和查看 Git 差异，让 Agent 在绑定的远端目录执行开发任务。

> **亮点**：[Q01](#research-q01) 会话镜像把目标主机和目录交给工具，而 [Q03](#research-q03) 的本地记忆 hub 给重复任务提供按项目归属的上下文召回。两者组合可减少人工传递工作区和构建经验的步骤。

> **主要限制**：[Q02](#research-q02) 元数据同步、权限继承回退和命令中止都保留无法仅凭界面结果判断的边界。采用前要能用独立 SSH 确认目标文件和进程状态。[Q03](#research-q03) 的项目键和模式扫描仍需明确治理边界。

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
  - [Q01 · 会话如何为维护多台 SSH 主机的开发者保持目标一致？](#detail-section-11)
  - [Q02 · 镜像保护、宿主权限与取消分别能确认到哪一步？](#detail-section-12)
  - [Q03 · 共享记忆如何跨会话重复使用，同名项目与敏感内容如何治理？](#detail-section-13)
  - [Q04 · 怎样开始最低负担的试用，遇到兼容或状态不确定时如何退出？](#detail-section-14)
  - [Q05 · 哪些针对性回读可以减少错误同步或重复执行，何时应放弃？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 会话中维护多台授权 SSH 主机上的工程，按任务记录远端目录、文件修改和构建结果。

独立 SSH、文件工具和项目文档可以完成远端开发与经验传递，但需要操作者维护主机、目录和会话结果的对应关系。原生本地工具操作的是镜像路径，提交远端结果仍需确认文件实际落点。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 远端项目绑定 | 保留会话所属 SSH 主机和目录 | 在对应镜像中打开会话 |
| 命令执行 | 运行项目构建并返回状态 | 受远端账号、宿主策略与通道语义影响 |
| 三路镜像同步 | 比较本地、远端和同步状态 | 冲突需人工复核，元数据比对不保证字节一致 |
| 项目记忆 | 按项目与机器范围保存和召回经验 | 稳定项目键及内容治理是前提 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容的 DSH 宿主与 tools、systemPrompt | 必需 | 加载并注册工具 | 工具不可用，回独立 SSH |
| 远端账号、连接和期望的目录 | 远端操作必需 | 确定目标与用户权限 | 无法工作或权限受限 |
| DSH jobs 服务 | 显式后台必需 | 登记任务状态 | 回前台路径 |
| Web 渲染与 locale、可选 betterSidebar | 对应界面必需 | 提供设置与可选辅助标签 | 按宿主实际挂载能力使用 |
| 稳定项目键 | 项目召回必需 | 查同一项目记忆 | 可能跳过自动召回 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者核对宿主与授权测试账号 | 只在可丢弃目录试用 |
| 选择 | 开发者选择目录并在所建镜像打开任务 | 独立核对绑定主机及目录 |
| 执行 | Agent 先读后验证可撤销改动和前台构建 | 回读远端内容与状态 |
| 恢复 | 发生冲突、取消或绑定异常时切回独立 SSH | 确认状态后决定是否重试 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 远端主机和镜像占用 | 设置 SSH、镜像与兼容性 | 金额和耗时未实测 |
| 持续 | 连接、传输、存储 | 核对同步、记忆范围和策略 | 无任务频率或节时数据 |
| 失败恢复 | 回滚副本和额外核查 | 回读远端文件、进程与配置 | 恢复工作量未量化 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 工作区上下文 | 同一会话按镜像选择主机和目录 | 多端并发的错误率 |
| 镜像冲突提示 | 元数据比较并记录双改原因 | 未核对全部文件字节 |
| 项目经验召回 | 稳定键下自动提供有限条目 | 误召回率和任务收益 |

> **思考**：[Q02](#research-q02) 元数据同步、权限继承回退和命令中止都保留无法仅凭界面结果判断的边界。采用前要能用独立 SSH 确认目标文件和进程状态。[Q03](#research-q03) 的项目键和模式扫描仍需明确治理边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 会话镜像把目标主机和目录交给工具，而 [Q03](#research-q03) 的本地记忆 hub 给重复任务提供按项目归属的上下文召回。两者组合可减少人工传递工作区和构建经验的步骤。

会话工作区归属与全局活动选择分离，有助于多主机操作。以结构化返回值携带目标与状态，适合后续独立反馈。镜像写入状态与实际远端任务退出仍需要独立检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 元数据同步、权限继承回退和命令中止都保留无法仅凭界面结果判断的边界。采用前要能用独立 SSH 确认目标文件和进程状态。[Q03](#research-q03) 的项目键和模式扫描仍需明确治理边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 管理多台授权 SSH 主机的开发者可先在低权限测试目录核对会话归属，再验证一次可回滚修改和构建。比另开 SSH 和人工告诉 Agent 目标目录，这个路径可将目标与结果保留在同一会话中。遇到权限回退、内容冲突或进程状态不确定时应停下，用独立 SSH 检查后再继续。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持会话绑定、三路冲突识别、命令状态与记忆召回。降低误投递和人工耗时属于条件性推断。内容指纹和终态联合回读是未来设计假设。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/boot.js、lib/index.js、lib/main.js、lib/client.js、lib/sync.js、lib/pool.js、lib/memory-store.js、lib/memory-sync.js、package.json、lib/remote-skills.js、docs/release/1.6.5.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态核查包根挂载、工作区归属与典型同步、执行、召回链路。PowerShell、各 SSH 后端、端口转发与附加 Web 入口仅作范围背景。
- 下一步：在授权隔离环境复核两个镜像的归属，一次可逆文件改动、构建退出与取消后的进程状态，并记录重试判据。以不同项目键的试验数据比较召回覆盖及误召回。

**分析版本**

- **仓库**：[flymysql/dsh-remote](https://github.com/flymysql/dsh-remote)
- **版本号**：1.6.5（[固定提交 3a24fd5](https://github.com/flymysql/dsh-remote/tree/3a24fd51143ab6753952221bede226e9c9d0e8f5)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 可用选择性内容指纹和可验证的远端任务终态减少同步误判和重复执行，额外时延及判断准确率需同条件对照。

在授权隔离环境复核两个镜像的归属，一次可逆文件改动、构建退出与取消后的进程状态，并记录重试判据。以不同项目键的试验数据比较召回覆盖及误召回。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 45 | 7636 | — | — | 141481 |
| .mjs | source | 46 | 5410 | 4448 | 734 | — |
| .js | source | 70 | 34917 | 24883 | 9047 | — |
| .mjs | test | 3 | 205 | 142 | 43 | — |
| .cjs | source | 2 | 502 | 264 | 211 | — |
| .mjs | example | 7 | 295 | 284 | 9 | — |
| .js | example | 2 | 37 | 33 | 4 | — |
| .js | test | 221 | 44322 | 35548 | 5633 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/flymysql/dsh-remote/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 113](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=113&color=737b86&logo=github)](https://github.com/flymysql/dsh-remote/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 112](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=112&color=737b86&logo=github)](https://github.com/flymysql/dsh-remote/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断有授权 SSH 主机的 DSH 用户能否在明确的权限、镜像和恢复条件下完成一次可验收的远程开发任务，并检验新版记忆功能对该流程的增量。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话如何为维护多台 SSH 主机的开发者保持目标一致？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护多个远端工程的开发者经常要在指定主机查文件、改文件、运行该目录的构建并核对输出。独立 SSH 能完成同样的操作，但操作者要把主机、目录和结果单独交给 DSH。插件将宿主会话的 cwd 反查为镜像与远端主机，并由该主机取得连接池，再由远端工具使用绑定目录。若传入的是本地会话，要求绑定的工具拒绝借用全局正在使用的主机；无调用上下文的内部路径仍可按活动主机处理。选了新镜像也不改变旧会话的 cwd。Web 文件与布局入口把浏览和 Agent 会话放到同一个工作流，辅助标签可按独立服务条件挂载。一次任务的合格结果是目标身份、远端文件及构建退出状态均可独立回读；路径标签和页面切换本身不足以证明修改落在正确主机。

#### 证据与依据

**依据 1 · 源码核查**：[lib/main.js:1926-1979](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L1926-L1979)

cwd 命中镜像后按机器取连接池，本地会话进入拒绝分支。

<details>
<summary>查看原文（54行）</summary>

```text
  const bindingFor = (exec) => {
    const cwd = exec?.agent?.session?.header?.cwd
    if (cwd) {
      const { remotePath, machine, mirrorDir } = resolveMirrorForLocal(String(cwd))
      if (remotePath && machine) {
        return {
          pool: poolForMachine(machine),
          ws: remotePath,
          host: machine.host,
          username: machine.username,
          port: machine.port,
          alias: machine.alias || '',
          mirrorDir,
          bound: true,
          local: false,
        }
      }
    }
    const mirrorOrigin = activeMirrorOrigin()
    return {
      pool,
      ws: wsPath(),
      host: config.host,
      username: config.username,
      port: config.port,
      mirrorOrigin,
      mirrorDir: activeMirrorDir(mirrorOrigin) || null,
      bound: false,
      // A caller that identified itself with a cwd, yet resolved to no mirror,
      // is definitively a LOCAL session. Distinguish it from "no caller
      // context at all", where the active machine is still the right answer.
      local: !!cwd,
    }
  }

  /**
   * Binding for a tool that requires a remote workspace, with a diagnostic
   * refusal when none is resolvable. Failing loud here is the point: silently
   * falling back to the active machine is how a command reached the wrong host.
   * @param {object} exec - the tool's `ToolRunContext`.
   * @param {string} tool - tool name, used in the error message.
   * @returns {ReturnType<typeof bindingFor>} a binding with `bound: true`.
   */
  const requireBinding = (exec, tool) => {
    const b = bindingFor(exec)
    // A LOCAL session must be refused even when an active machine happens to
    // have a workspace: inheriting it is precisely how a command reaches a host
    // the caller never asked for. Checking only `!b.ws` missed this, because
    // the active machine's workspace is usually non-empty.
    if (b.local) {
      throw new Error(
        `${tool}: this session is LOCAL — its workspace is not a remote mirror, `
        + 'so there is no remote host to act on. Refusing rather than falling back to the active machine '
        + `(${config.username || '?'}@${config.host || '?'}), which belongs to a different session. `
```

</details>

**依据 2 · 源码核查**：[lib/main.js:3184-3202](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L3184-L3202)

远端命令从绑定取得工作目录，结果带 host 与 cwd。

<details>
<summary>查看原文（19行）</summary>

```text
        const b = requireBinding(exec, 'rw_exec')
        // Remote sandbox fence: commands change remote state.
        requireRemoteSandbox(exec, 'exec', { tool: 'rw_exec' })
        const cmd = String(args.command || '')
        if (!cmd) throw new Error('rw_exec: command is required')
        const ws = b.ws
        const cwd = args.cwd ? resolveRemoteArg(b, args.cwd) : (ws || '')
        const output = (text, result, jobId) => {
          const signal = result && result.signal
          const code = result && result.code
          const status = jobId ? 'background' : signal === 'ABORTED' ? 'stopped' : signal === 'TIMEOUT' ? 'timeout'
            : Number.isInteger(code) ? (code === 0 && !signal ? 'completed' : 'failed') : 'unknown'
          return { text, execution: {
            kind: 'dsh-remote.exec', version: 1, status, host: String(b.host || ''), cwd: String(cwd),
            durationMs: Math.max(0, Date.now() - startedAt),
            ...(Number.isInteger(code) ? { code } : {}), ...(signal ? { signal: String(signal) } : {}), ...(jobId ? { jobId: String(jobId) } : {}),
          } }
        }
        let full = cmd
```

</details>

**依据 3 · 源码核查**：[lib/client.js:6701-6716](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/client.js#L6701-L6716)

可选侧栏注册依赖 betterSidebar 能力。

<details>
<summary>查看原文（16行）</summary>

```text
    function registerSidebarIntegration(ctx) {
      const bs = (ctx && ctx.get && ctx.get('betterSidebar')) || null
      if (!bs || typeof bs.registerTab !== 'function') return
      // Issue #32 migration: drop the remote paths an older dsh-remote left in
      // PERSISTED sidebar state, BEFORE the built-in Files tree loads them
      // through its local fs guard. Runs once per activation; a failure is
      // harmless because the tab-level healing repeats it.
      try {
        migratePollutedSidebarState(typeof window !== 'undefined' ? window.localStorage : null)
      } catch { /* best-effort migration */ }
      const disposers = []
      try {
        disposers.push(bs.registerTab({
          id: SIDEBAR_EXPLORER_ID,
          title: () => tr('workspace.files'),
          icon: (size) => React.createElement('span', { style: { fontSize: (size || 14), lineHeight: 1 } }, '🌐'),
```

</details>

#### 缺口

- 缺少多主机、异后端的宿主并行验收。
  **影响**：无法量化误投递的实际减少幅度。
  **进一步探讨**：在两个已授权的隔离环境各建立独立镜像，以各自的只读标识核对工具结果和界面标签。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 镜像保护、宿主权限与取消分别能确认到哪一步？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

镜像同步将远端、本地与上次快照的大小和时间戳作为三方判断依据。非强制拉取发现两侧不同步修改时保留冲突，也阻止远端未变的拉取覆盖本地编辑。它可以帮助操作者定位冲突，但元数据不是内容校验，快照保存失败会被吞掉，不能仅凭成功消息代替目标文件回读。远端工具可继承会话沙箱策略或使用插件配置，当宿主未给出有效策略时，需要确认实际回退权限；两端权限还受远端 SSH 用户自身约束。命令结果能显示 stopped，但 SSH2 中止分支使用信号与通道清理，尚无远端子进程已退出的确认，因此中止后不应直接重试有副作用的操作。

#### 证据与依据

**依据 1 · 源码核查**：[lib/sync.js:181-206](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/sync.js#L181-L206)

三方差异以快照和元数据比较为依据，发现双改或本地改动时记录冲突。

<details>
<summary>查看原文（26行）</summary>

```text
      let r, lk
      try {
        r = await callSftp((s) => s.stat(rp))
        lk = localKey(downloadFileStat(localRoot, lp))
      } catch {
        stats.failed++
        return
      }
      if (isCancelled()) return
      if (maxFileBytes > 0 && r.size > maxFileBytes) { stats.skippedLarge++; return }
      const rk = remoteKey(r)
      const sk = state[rel] ? keyOf(state[rel].size, state[rel].mtime) : null
      if (sk && rk === sk && lk && lk === sk) { stats.skippedUnchanged++; return }
      if (!force && sk && rk !== sk && lk && lk !== sk && rk !== lk) {
        stats.conflicts.push({ path: rp, reason: 'both-modified（远端与本地都改过，跳过不覆盖）' })
        return
      }
      if (!force && sk && rk === sk && lk && lk !== sk) {
        // Pull would clobber a local edit; the remote never changed.
        stats.conflicts.push({ path: rp, reason: 'local-modified（本地改过而远端未变；如需覆盖请用 force / rw_push）' })
        return
      }
      if (dryRun) {
        stats.touched.push(rp)
        nextState[rel] = { size: r.size, mtime: r.mtime }
        return true
```

</details>

**依据 2 · 源码核查**：[lib/sync.js:354-374](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/sync.js#L354-L374)

状态文件读取和保存均以尽力而为方式处理错误。

<details>
<summary>查看原文（21行）</summary>

```text
export function loadSyncState(localDir) {
  try {
    const target = path.resolve(localDir, '.dsh-remote-sync-state.json')
    if (!downloadFileStat(localDir, target)) return {}
    const j = JSON.parse(readFileSync(target, 'utf8'))
    if (j && typeof j === 'object' && !Array.isArray(j)) return j
  } catch {}
  return {}
}

/** Persist the snapshot (atomic-ish: tmp + rename). */
export function saveSyncState(localDir, state) {
  try {
    const target = path.resolve(localDir, '.dsh-remote-sync-state.json')
    const tmp = `${target}.tmp`
    downloadFileStat(localDir, target)
    downloadFileStat(localDir, tmp)
    mkdirSync(localDir, { recursive: true })
    writeFileSync(tmp, JSON.stringify(state, null, 1))
    renameSync(tmp, target)
  } catch { /* best effort */ }
```

</details>

**依据 3 · 源码核查**：[lib/main.js:2025-2036](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L2025-L2036)

宿主策略无法提供合法模式时使用配置回退。

<details>
<summary>查看原文（12行）</summary>

```text
  const sandboxModeFor = (exec) => {
    if (!remoteSandboxEnabled()) return 'danger-full-access'
    try {
      const svc = ctx.get('sandboxPolicy')
      if (svc && typeof svc.resolve === 'function') {
        const session = exec && exec.agent ? exec.agent.session : undefined
        const resolved = svc.resolve(session ? { session } : {})
        if (resolved && REMOTE_SANDBOX_MODES.includes(resolved.mode)) return resolved.mode
      }
    } catch { /* fall through to the configured default */ }
    const fallback = String(config.remoteSandbox || 'inherit')
    return REMOTE_SANDBOX_MODES.includes(fallback) ? fallback : 'danger-full-access'
```

</details>

**依据 4 · 源码核查**：[lib/main.js:3190-3199](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L3190-L3199)

取消标记映射为 stopped，输出包括执行状态和位置。

<details>
<summary>查看原文（10行）</summary>

```text
        const cwd = args.cwd ? resolveRemoteArg(b, args.cwd) : (ws || '')
        const output = (text, result, jobId) => {
          const signal = result && result.signal
          const code = result && result.code
          const status = jobId ? 'background' : signal === 'ABORTED' ? 'stopped' : signal === 'TIMEOUT' ? 'timeout'
            : Number.isInteger(code) ? (code === 0 && !signal ? 'completed' : 'failed') : 'unknown'
          return { text, execution: {
            kind: 'dsh-remote.exec', version: 1, status, host: String(b.host || ''), cwd: String(cwd),
            durationMs: Math.max(0, Date.now() - startedAt),
            ...(Number.isInteger(code) ? { code } : {}), ...(signal ? { signal: String(signal) } : {}), ...(jobId ? { jobId: String(jobId) } : {}),
```

</details>

**依据 5 · 源码核查**：[lib/pool.js:710-738](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/pool.js#L710-L738)

SSH2 通道尝试请求终止，并记录中止原因。

<details>
<summary>查看原文（29行）</summary>

```text
                // channel, so a runaway process cannot keep running and holding
                // the SSH connection after we've given up on its output.
                try {
                  if (typeof stream.signal === 'function') stream.signal('SIGTERM')
                } catch {}
                const hardClose = setTimeout(() => {
                  try { stream.close() } catch {}
                }, 800)
                if (typeof hardClose.unref === 'function') hardClose.unref()
                settle()
              }, timeoutMs) : null
              if (signal) {
                if (signal.aborted) {
                  try { if (typeof stream.signal === 'function') stream.signal('SIGTERM') } catch {}
                  try { stream.close() } catch {}
                  exitCode = -1
                  exitSignal = 'ABORTED'
                  return settle()
                }
                onAbort = () => {
                  if (settled) return
                  exitCode = -1
                  exitSignal = 'ABORTED'
                  try { if (typeof stream.signal === 'function') stream.signal('SIGTERM') } catch {}
                  const hardClose = setTimeout(() => { try { stream.close() } catch {} }, 500)
                  if (typeof hardClose.unref === 'function') hardClose.unref()
                  settle()
                }
                signal.addEventListener('abort', onAbort, { once: true })
```

</details>

#### 缺口

- 未验证权限继承与 SSH 服务端子进程清理在不同组合下的实际表现。
  **影响**：误判既有命令已结束可能导致重复改动。
  **进一步探讨**：在低权限隔离环境用无副作用任务检查权限边界，并对照宿主状态与服务端进程状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 共享记忆如何跨会话重复使用，同名项目与敏感内容如何治理？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

在授权远端镜像内，工具解析项目身份并把构建经验等小条目写进本地 hub。它以新条目替代旧条目，项目、机器与全局分池，写入前扫描常见敏感模式。新 Agent 从镜像元数据或同步后的项目声明取得项目键，无需临时连接远端，随后按 Agent 与项目去重，将有限条目加入下一步上下文。没有稳定项目键或本地会话时自动召回可跳过，因而需要明确声明或让正常任务先建立项目缓存。对照普通项目文档，增量是会话内自动带回已归属的经验；人工文档仍更容易审阅。跨机器远端只在项目身份一致时复用同一项目池，独立 hub 之间还要另设可选同步。SFTP 推送会跳过清单中哈希一致的条目，对其他条目按名称写入；拉取可发现清单外文件并有本地碰撞处理。尚不能把单向覆盖语义当成两边严格同名并集。模式扫描和命名约定提供基础防线，不能推断为完整敏感信息审查或跨团队隔离。

#### 证据与依据

**依据 1 · 源码核查**：[lib/main.js:2237-2248](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L2237-L2248)

召回先看镜像项目缓存，再查镜像中的声明。

<details>
<summary>查看原文（12行）</summary>

```text
  const cachedMemoryProjectId = (mirrorDir) => {
    if (!mirrorDir) return ''
    try {
      const meta = readMirrorMeta(mirrorDir)
      if (meta && typeof meta.projectId === 'string' && declaredProjectSlug(meta.projectId)) return meta.projectId
    } catch { /* unreadable meta → try the declaration */ }
    try {
      const declared = JSON.parse(readFileSync(path.join(mirrorDir, '.dsh-memory', 'project.json'), 'utf8'))
      const slug = declaredProjectSlug(declared && declared.project)
      if (slug) { persistMemoryProjectId(mirrorDir, slug); return slug }
    } catch { /* no declaration */ }
    return ''
```

</details>

**依据 2 · 源码核查**：[lib/main.js:2301-2323](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L2301-L2323)

明确限于远端镜像，有项目键后按 Agent 与项目去重并前置消息。

<details>
<summary>查看原文（23行）</summary>

```text
  const memoryRecallDelivered = new Set()
  const injectMemoryRecall = (agent) => {
    try {
      const m = memoryConfig()
      if (m.enabled === false || m.autoRecall === false) return
      const cwd = agent && agent.session && agent.session.header && agent.session.header.cwd
      if (!cwd) return
      const { remotePath, machine, mirrorDir } = resolveMirrorForLocal(String(cwd))
      if (!remotePath || !machine) return // LOCAL session — the hub is reachable via tools, but recall stays remote-scoped
      const projectId = cachedMemoryProjectId(mirrorDir)
      if (!projectId) return // no stable identity yet; recall kicks in after the first write/declaration
      const sessionId = `${agent.id || (agent.session && agent.session.id) || 'unscoped'}\u0000${projectId}`
      if (memoryRecallDelivered.has(sessionId)) return
      memoryRecallDelivered.add(sessionId)
      const entries = memoryStore().recall({
        project: projectId,
        machine: memoryMachineId(machine),
        projectLimit: Number(m.recallLimit) || 5,
      })
      if (!entries.length) return
      const msg = buildMemoryRecallMessage(entries, { createUserMessage: userMessageFactory() })
      if (msg && agent.inbox && typeof agent.inbox.prepend === 'function') agent.inbox.prepend('next-step', msg)
    } catch { /* recall is advisory */ }
```

</details>

**依据 3 · 源码核查**：[lib/main.js:3622-3659](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L3622-L3659)

写入分池时检查内容和项目或机器的归属。

<details>
<summary>查看原文（38行）</summary>

```text
        if (m.enabled === false) throw new Error('rw_memory_write: the memory hub is disabled (memory.enabled=false).')
        const b = bindingFor(exec)
        const content = String(args.content || '').trim()
        if (!content) throw new Error('rw_memory_write: content is required')
        let scope = String(args.scope || '').trim()
        if (!scope) scope = b.bound ? 'project' : 'global'
        if (!MEMORY_SCOPES.includes(scope)) throw new Error(`rw_memory_write: scope must be one of ${MEMORY_SCOPES.join(' | ')}`)
        const tags = String(args.tags || '').split(',').map((t) => t.trim()).filter(Boolean)
        const supersedes = String(args.supersedes || '').trim()
        // Red line FIRST: entries are immutable and get synced — a credential
        // that lands here cannot be silently edited away later.
        const hits = scanSecrets(content, Array.isArray(m.denyPatterns) ? m.denyPatterns : [])
        if (hits.length) {
          throw new Error('rw_memory_write: refused — the content looks like it contains credentials (' + hits.map((h) => h.name).join(', ') + '). Memories are shared and synced; remove or redact the secrets and retry.')
        }
        let project = ''
        let machine = ''
        let projectSource = 'none'
        if (scope === 'project' || scope === 'machine') {
          if (!b.bound) {
            throw new Error(`rw_memory_write: scope=${scope} needs a remote workspace, but this session is LOCAL. Use scope=global, or open a session inside a remote workspace mirror first.`)
          }
          if (scope === 'project') {
            const resolved = await resolveMemoryProjectId(b)
            project = resolved.id
            projectSource = resolved.source
          } else {
            machine = memoryMachineId(b)
          }
        }
        const entry = memoryStore().write({
          content,
          scope,
          project,
          machine,
          tags,
          supersedes,
          origin: {
```

</details>

**依据 4 · 源码核查**：[lib/memory-store.js:279-297](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/memory-store.js#L279-L297)

条目和分池容量设有上限。

<details>
<summary>查看原文（19行）</summary>

```text
      const body = String(content || '').trim()
      if (!body) throw new Error('memory: content is required')
      if (Buffer.byteLength(body, 'utf8') > MEMORY_ENTRY_MAX_BYTES) {
        throw new Error(`memory: entry exceeds ${MEMORY_ENTRY_MAX_BYTES} bytes — split it into focused facts`)
      }
      if (!MEMORY_SCOPES.includes(scope)) throw new Error(`memory: scope must be one of ${MEMORY_SCOPES.join(' | ')}`)
      if (scope === 'project' && !sanitizeSegment(project)) throw new Error('memory: project scope needs a project identity (open a session in a remote workspace mirror, or declare one in .dsh-memory/project.json)')
      if (scope === 'machine' && !sanitizeSegment(machine)) throw new Error('memory: machine scope needs a machine identity (open a session in a remote workspace mirror)')
      const sel = { scope, project, machine }
      const dir = dirOf(sel)
      mkdirSync(dir, { recursive: true })
      let existing = 0
      try { existing = readdirSync(dir).filter(isEntryFile).length } catch { /* fresh */ }
      if (existing >= MEMORY_SCOPE_LIMIT) {
        throw new Error(`memory: pool ${scopeRelDir(sel)} is full (${existing} entries) — clean up with rw_memory_list + supersedes first`)
      }
      const entry = {
        id: newEntryId(now),
        scope,
```

</details>

**依据 5 · 源码核查**：[lib/memory-sync.js:163-189](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/memory-sync.js#L163-L189)

同伴推送跳过同哈希条目，对其他条目按远端名称执行写入。

<details>
<summary>查看原文（27行）</summary>

```text
export async function peerPush({ sftp, store, remoteDir, includeMachine = false }) {
  const result = { scopes: [], pushed: 0, skippedMachine: [] }
  for (const rel of store.scopeDirs()) {
    if (machineScope(rel) && !includeMachine) { result.skippedMachine.push(rel); continue }
    const files = store.entryFiles(rel)
    if (!files.length) continue
    const remoteBase = joinPosix(remoteDir, rel)
    await ensureRemoteDir(sftp, remoteBase)
    const remoteFiles = await readRemoteManifest(sftp, remoteBase)
    let pushed = 0
    const nextFiles = {}
    for (const { name, bytes } of files) {
      const h = contentHash(bytes)
      nextFiles[name] = { h, s: bytes.length }
      // The remote may hold entries the manifest does not know (first sync,
      // interrupted write): hash-compare via a direct stat only when cheap.
      if (remoteFiles[name] && remoteFiles[name].h === h) continue
      await sftp.writeFile(joinPosix(remoteBase, name), bytes)
      pushed++
    }
    await writeRemoteManifest(sftp, remoteBase, nextFiles)
    result.scopes.push({ scope: rel, pushed })
    result.pushed += pushed
  }
  return result
}

```

</details>

**依据 6 · 源码核查**：[lib/memory-sync.js:194-219](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/memory-sync.js#L194-L219)

拉取可列目录补清单、扫描敏感模式并记录本地归并碰撞。

<details>
<summary>查看原文（26行）</summary>

```text
export async function peerPull({ sftp, store, remoteDir, includeMachine = false }) {
  const result = { scopes: [], pulled: 0, collisions: 0, skippedMachine: [] }
  const visit = async (rel) => {
    const remoteBase = joinPosix(remoteDir, rel)
    const remoteFiles = await readRemoteManifest(sftp, remoteBase)
    // Entries beyond the manifest (peer wrote without updating it) are still
    // discovered by listing the directory.
    let names = Object.keys(remoteFiles)
    try {
      const listing = await sftp.readdir(remoteBase)
      for (const item of listing) if (/\.md$/i.test(String(item.filename || ''))) names.push(String(item.filename))
    } catch { /* unreadable → manifest only */ }
    names = [...new Set(names)]
    let pulled = 0
    let collisions = 0
    for (const name of names) {
      let bytes
      try { bytes = await sftp.readFile(joinPosix(remoteBase, name)) } catch { continue }
      // Red line on the way IN as well: a peer (or an attacker who reached the
      // peer dir) must not be able to plant credentials into the hub.
      if (scanSecrets(bytes.toString('utf8')).length) continue
      const h = contentHash(bytes)
      if (remoteFiles[name]) remoteFiles[name].h = h
      const adopted = store.adoptPeerFile(rel, name, bytes)
      if (adopted.collision) collisions++
      pulled++
```

</details>

#### 缺口

- 多个独立团队共用 hub 时的项目命名冲突与召回有效率未测。
  **影响**：同键内容归并可能降低上下文可信度。
  **进一步探讨**：在隔离库用两个模拟项目及重复条目，对照项目键、召回范围和用户确认记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样开始最低负担的试用，遇到兼容或状态不确定时如何退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

建议有固定 SSH 开发流程的人先在低权限测试账号与可丢弃目录试用。先核对宿主版本和包导出，检查 Web 客户端、远端账号与解释器条件，再选目录并在对应镜像打开会话。第一轮任务只读核对目标和文件，随后仅在有备份时验证一次可回滚编辑和构建。显式后台需要宿主 jobs 服务，前台路径单独可用。远端技能发现由可选宿主 skills 服务注册，限定在已绑定机器，配置有效远端 HOME 时才查用户目录；核心流程可在缺服务时保留本地技能。持久 PowerShell 和跳板变化尚未做异后端验收。首次需配置 SSH 或审核保存设置，持续需维护镜像、冲突与记忆同意，恢复需检查远端文件和进程。主机、传输、存储和人工费用均未实测。独立 SSH、版本控制和项目文档仍可作为退出办法。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:29-66](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/package.json#L29-L66)

声明包入口、宿主版本范围、Web 平台和相关 peer。

<details>
<summary>查看原文（38行）</summary>

```text
  "type": "module",
  "main": "lib/boot.js",
  "exports": {
    ".": "./lib/boot.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./deck-bridge": "./lib/deck-bridge.js"
  },
  "files": [
    "lib",
    "cordis.patch.yml"
  ],
  "dsh": {
    "engines": {
      "dsh": ">=0.1.0-rc.6 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-locale"
      ],
      "platform": "web"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.4",
    "@deepseek-ai/dsh-client-connection": ">=0.1.2-rc.1 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3",
    "@deepseek-ai/dsh-client-locale": ">=0.1.2-rc.1 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3",
    "@deepseek-ai/dsh-client-ui-renderer": ">=0.1.2-rc.1 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3",
    "@deepseek-ai/dsh-commands": ">=0.1.0-rc.6 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3",
    "@deepseek-ai/dsh-host-webserver": ">=0.1.0-rc.6 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3",
    "@deepseek-ai/dsh-system-prompt": ">=0.1.0-rc.6 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3",
    "@deepseek-ai/dsh-tools": ">=0.1.0-rc.6 <0.3.0 || >=0.1.5-0 <0.1.6 || >=0.1.7-0 <0.1.8 || >=0.2.0-0 <0.2.1 || >=0.2.1-0 <0.2.2 || >=0.2.2-0 <0.2.3"
  },
```

</details>

**依据 2 · 源码核查**：[lib/main.js:2684-2709](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L2684-L2709)

探测远端目录、建立镜像并返回对应会话入口。

<details>
<summary>查看原文（26行）</summary>

```text
        const b = bindingFor(exec)
        if (!b.host) throw new Error('rw_pick_workspace: no remote host — call rw_connect first')
        const ok = await isRemoteDir(p, b.pool)
        const shown = toDisplayPath(p, b.pool.platform)
        if (!ok) return { text: `not a directory (or missing) on ${shown}` }
        // A bound session's workspace lives in its own mirror meta, so the
        // shared active-machine workspace is only updated for the unbound flow.
        const local = ensureBoundMirror(p, b)
        if (!b.bound) persistWorkspace(p)
        startAutoPush(local)
        // Issue #68: discover the workspace's AGENTS.md / CLAUDE.md NOW — the
        // first prompt assembly can come before any rw_sync, and the mirror
        // copy must already be in place for the core instruction loader to
        // pick it up. Awaited (the scan is a handful of shallow readdirs) but
        // fully best-effort: a scan failure never fails the pick.
        try { await instructionIndex.refresh({ pool: b.pool, ws: p, mirrorDir: local, force: true }) } catch { /* best effort */ }
        // The closing hint depends on where THIS session stands (issue #63):
        // in a LOCAL session "Run rw_sync" is a dead instruction — rw_sync
        // refuses a local session — so say the mirror must be OPENED first.
        // Issue #205: a session that picks a workspace DIFFERENT from its own
        // binding must be told the pick does not rebind it — the old text
        // ("Remote workspace set to …" + "Run rw_sync") read as "paths now
        // resolve against the new pick", which is not what happens.
        const rebindNote = pickWorkspaceRebindNote(b.ws, p, (x) => toDisplayPath(x, b.pool.platform))
        return {
          text: `Remote workspace set to ${shown} on ${b.username}@${b.host}.\nLocal mirror (native workspace path): ${local}\n\n${rebindNote || pickWorkspaceNextStep(b.local)}`,
```

</details>

**依据 3 · 源码核查**：[lib/main.js:3219-3245](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L3219-L3245)

取 jobs 服务，后台在缺失服务时拒绝，其他分支可直接使用连接池。

<details>
<summary>查看原文（27行）</summary>

```text
        const timeoutMs = resolveExecTimeout(args.timeoutMs, config.commandTimeoutMs)
        const registry = jobRegistry()
        const owner = exec && exec.agent ? exec.agent.id : undefined
        const promote = registry !== null && args.promoteOnTimeout !== false
        try {
          if (args.run_in_background) {
            if (!registry) {
              throw new Error('rw_exec: run_in_background needs the DSH jobs service, which this composition does not provide')
            }
            // A background job needs its OWN deadline, or nothing would ever
            // stop a runaway command. `timeoutMs` becomes that deadline here
            // (unlike the promote path, where it only bounds the caller's wait).
            const job = startExecJob(registry, { pool: b.pool, command: full, label: cmd, owner, jobDeadlineMs: timeoutMs, pty: args.pty, env: args.env })
            audit('exec-background', cmd, 0, b)
            return output(`started in the background: jobId=${job.id}\n`
                + `Read its output with job_output (job_id="${job.id}"); stop it with job_kill.\n`
                + `(the job is killed if it outlives ${timeoutMs}ms)`, null, job.id)
          }
          if (promote) {
            const r = await execWithOptionalPromotion({
              registry, pool: b.pool, command: full, label: cmd, owner, timeoutMs,
              pty: args.pty, env: args.env, signal: exec && exec.signal, formatResult: formatExecResult,
            })
            audit('exec', cmd, r.result ? r.result.code : 0, b)
            return output(r.text, r.result, r.promoted ? r.jobId : undefined)
          }
          const res = await b.pool.exec(full, { timeoutMs, pty: !!args.pty, env: args.env, signal: exec && exec.signal })
```

</details>

**依据 4 · 源码核查**：[lib/remote-skills.js:317-353](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/remote-skills.js#L317-L353)

根据绑定目录与机器定位项目技能，HOME 用户目录为可选扩展。

<details>
<summary>查看原文（37行）</summary>

```text
  async function list(options = {}) {
    throwIfAborted(control && control.signal)
    throwIfAborted(options.signal)
    if (disposed) return []
    const binding = options.cwd ? resolveBinding(String(options.cwd)) : null
    if (!binding || !binding.remotePath || !binding.machine) return []
    armRefresh()
    const candidates = []
    let complete = true
    for (const spec of ROOTS) {
      throwIfAborted(control && control.signal)
      throwIfAborted(options.signal)
      try {
        const pool = poolForMachine(binding.machine)
        const result = await discoverRoot(pool, binding, spec, options.signal)
        candidates.push(...result.candidates)
        if (!result.complete) complete = false
      } catch (error) {
        throwIfAborted(control && control.signal)
        throwIfAborted(options.signal)
        complete = false
        warn(`remote skill discovery failed for ${spec.suffix}: ${(error && error.message) || error}`)
      }
    }
    // Optional HOME-level roots. `[]` disables them. A missing/invalid HOME
    // only skips this machine's user roots; it never scans `/` or an unrelated
    // directory, and it is not treated as an authoritative failure.
    if (remoteUserSkillDirs.length) {
      const pool = poolForMachine(binding.machine)
      const home = await resolveHome(pool, binding, options.signal)
      if (home) {
        for (const spec of userRoots(home, remoteUserSkillDirs)) {
          throwIfAborted(control && control.signal)
          throwIfAborted(options.signal)
          try {
            const result = await discoverRoot(pool, binding, spec, options.signal)
            candidates.push(...result.candidates)
```

</details>

**依据 5 · 源码核查**：[lib/remote-skills.js:396-408](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/remote-skills.js#L396-L408)

宿主无 skills 注册服务时跳过。

<details>
<summary>查看原文（13行）</summary>

```text
/** Register on hosts that support the skills service; older hosts stay as-is. */
export function registerRemoteSkills(ctx, dependencies) {
  const skills = typeof ctx.get === 'function' ? ctx.get('skills') : undefined
  if (!skills || typeof skills.registerProvider !== 'function') return null
  let provider
  const unregister = skills.registerProvider((control) => {
    provider = createRemoteSkillProvider(control, dependencies)
    return provider
  })
  return {
    provider,
    invalidate: () => { if (provider) provider.invalidate() },
    dispose: unregister,
```

</details>

**依据 6 · 作者声明**：[docs/release/1.6.5.md:31-54](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/docs/release/1.6.5.md#L31-L54)

作者说明新版 PowerShell 运行空间与配置属性。

<details>
<summary>查看原文（24行）</summary>

````text
Git 页签新增 checkout 下拉切换和 SVG 提交图：每个 commit 一个圆点，每个 parent 一条边，按 parents 计算 lane，合并提交也保留连接。

## Windows 持久 PowerShell（#352）

`persistentPowerShell: true` 时，每个 pool 保持一个 pwsh runspace：

- 跨 `rw_exec` 保留 cwd、环境变量和已加载模块；
- 任务用 JSON-lines 传递，结果用 Base64 帧返回，避免 PowerShell 输出被误认为协议；
- 超时、取消和 pool 关闭都会回收 worker，下一次调用获得干净 runspace；
- `sshBinary` 配置同样生效。

## CI 可靠性（#359）

- 高亮编辑器等待条件同时检查行数和新文本，失败时输出实际 overlay 状态，不再只有裸超时；
- coverage 单文件下限失败自动重跑一次，并保留 V8 实例证据，降低覆盖块偶发丢失造成的红 CI；
- fake-SSH 关闭时等待 raw socket 的 `close` 事件并清理延迟回复/未结束的 exec channel，coverage 串行模式不再因资源未释放而失败。

## 升级

```sh
npm install -g dsh-remote@1.6.5
```

或在插件内「立即更新」。已保存的机器、镜像和配置无需迁移；`remoteUserSkillDirs` 与 `persistentPowerShell` 为可选配置，默认行为不改变现有路径。
````

</details>

#### 缺口

- 没有实际工作负载和独立 SSH 的同条件时耗、故障次数、失败恢复成本。
  **影响**：当前能建议窄范围试用或观察，无法判断长期总成本优势。
  **进一步探讨**：记录两种流程完成同一个修改、构建和回退任务的时耗及差错。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪些针对性回读可以减少错误同步或重复执行，何时应放弃？

**研究主题**：新假设与验证、工程质量与复用

#### 完整回答

现有版本提供工作区归属、三路元数据比较和结构化执行状态，可以据此提出两个待证伪设计。仅对高风险修改文件在操作后做可选的内容摘要回读，减小额外传输；对中止动作增加能直接确认的远端任务终态，无法确认时维持待查。两项验证分别从同步和取消的剩余边界推出，均属于未来设计。对照现有流程，在一次可复现的双改与一次中止后记录远端内容、任务终态、误判和额外时延。若额外回读不足以提高判断精度，或时延导致操作者绕过它，就保留人工校验路径。

#### 证据与依据

**依据 1 · 源码核查**：[lib/sync.js:189-205](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/sync.js#L189-L205)

元数据比较和冲突跳过建立改进基线。

<details>
<summary>查看原文（17行）</summary>

```text
      if (isCancelled()) return
      if (maxFileBytes > 0 && r.size > maxFileBytes) { stats.skippedLarge++; return }
      const rk = remoteKey(r)
      const sk = state[rel] ? keyOf(state[rel].size, state[rel].mtime) : null
      if (sk && rk === sk && lk && lk === sk) { stats.skippedUnchanged++; return }
      if (!force && sk && rk !== sk && lk && lk !== sk && rk !== lk) {
        stats.conflicts.push({ path: rp, reason: 'both-modified（远端与本地都改过，跳过不覆盖）' })
        return
      }
      if (!force && sk && rk === sk && lk && lk !== sk) {
        // Pull would clobber a local edit; the remote never changed.
        stats.conflicts.push({ path: rp, reason: 'local-modified（本地改过而远端未变；如需覆盖请用 force / rw_push）' })
        return
      }
      if (dryRun) {
        stats.touched.push(rp)
        nextState[rel] = { size: r.size, mtime: r.mtime }
```

</details>

**依据 2 · 源码核查**：[lib/main.js:3191-3200](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/main.js#L3191-L3200)

命令状态记录现有信号、返回码和耗时。

<details>
<summary>查看原文（10行）</summary>

```text
        const output = (text, result, jobId) => {
          const signal = result && result.signal
          const code = result && result.code
          const status = jobId ? 'background' : signal === 'ABORTED' ? 'stopped' : signal === 'TIMEOUT' ? 'timeout'
            : Number.isInteger(code) ? (code === 0 && !signal ? 'completed' : 'failed') : 'unknown'
          return { text, execution: {
            kind: 'dsh-remote.exec', version: 1, status, host: String(b.host || ''), cwd: String(cwd),
            durationMs: Math.max(0, Date.now() - startedAt),
            ...(Number.isInteger(code) ? { code } : {}), ...(signal ? { signal: String(signal) } : {}), ...(jobId ? { jobId: String(jobId) } : {}),
          } }
```

</details>

**依据 3 · 源码核查**：[lib/pool.js:710-738](https://github.com/flymysql/dsh-remote/blob/3a24fd51143ab6753952221bede226e9c9d0e8f5/lib/pool.js#L710-L738)

取消分支的通道级终止尝试构成对照。

<details>
<summary>查看原文（29行）</summary>

```text
                // channel, so a runaway process cannot keep running and holding
                // the SSH connection after we've given up on its output.
                try {
                  if (typeof stream.signal === 'function') stream.signal('SIGTERM')
                } catch {}
                const hardClose = setTimeout(() => {
                  try { stream.close() } catch {}
                }, 800)
                if (typeof hardClose.unref === 'function') hardClose.unref()
                settle()
              }, timeoutMs) : null
              if (signal) {
                if (signal.aborted) {
                  try { if (typeof stream.signal === 'function') stream.signal('SIGTERM') } catch {}
                  try { stream.close() } catch {}
                  exitCode = -1
                  exitSignal = 'ABORTED'
                  return settle()
                }
                onAbort = () => {
                  if (settled) return
                  exitCode = -1
                  exitSignal = 'ABORTED'
                  try { if (typeof stream.signal === 'function') stream.signal('SIGTERM') } catch {}
                  const hardClose = setTimeout(() => { try { stream.close() } catch {} }, 500)
                  if (typeof hardClose.unref === 'function') hardClose.unref()
                  settle()
                }
                signal.addEventListener('abort', onAbort, { once: true })
```

</details>

#### 缺口

- 选择性摘要和远端终态确认未实现和对照。
  **影响**：收益、性能及兼容代价均未知。
  **进一步探讨**：在隔离主机用可重复的改动与中止任务比较误判和额外延迟。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
