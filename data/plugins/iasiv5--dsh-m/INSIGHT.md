# dsh-m

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7614ccb](https://github.com/iasiv5/dsh-m/tree/7614ccb4df05bf7a1df88a3494736e7987eb34e0)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iasiv5/dsh-m) [![npm 30d 39,107](https://img.shields.io/static/v1?label=npm+30d&message=39%2C107&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-m) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-m)
<!-- END META -->

> **功能**：DSH Host 管理工具和 Market Web 界面通过受保护路由衔接，有条件处理包变更和配置。

> **亮点**：维护者用独立 profile 开关插件时，市场面板需要对应当前实例。[Q01](#research-q01)

> **主要限制**：宿主拒绝和信任服务不可用都停止数据访问，面板依据服务端消息分流辅助定位，不能把缺服务当访问配置错误。[Q02](#research-q02)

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
  - [Q01 · 面板停用再打开为何能单独验证，合格结果是什么？](#detail-section-11)
  - [Q02 · 两个 403 与已有包安装条件分别怎么诊断？](#detail-section-12)
  - [Q03 · 何时值得用市场面板排查而不是手工查看 profile？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：重复维护 DSH profile 的开发者在插件市场加载失败、升级或暂时禁用后需要判断目录或 Host 是否正常。

通过官方插件管理和本地 profile 清单核对已装版本，通过宿主状态判断是否有插件路由。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 目录及错误诊断 | 兼容 Web profile |
| Host 路由 | 受保护管理 | 宿主信任服务 |
| 模型工具 | 查询与受批准管理 | 目标包及权限已核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 管理工具和 Market Web 界面通过受保护路由衔接，有条件处理包变更和配置。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 通过官方插件管理和本地 profile 清单核对已装版本，通过宿主状态判断是否有插件路由。 | 确认原状态 |
| 检查代表路径 | 重复管理 DSH profile 的开发者可在临时配置对照市场目录。 | Host 注册独立模型工具。 |
| 对照和恢复 | 合成路由重挂和两类错误，逐项计时官方与插件操作。 | 无法证明当前改变减少日常运维成本。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 DSH profile | 设置合成目录回执 | 耗时未知 |
| 持续 | 版本和诊断消息变动 | 核状态和信任服务 | 工时未测 |
| 恢复 | 官方插件页和清单 | 停用及核路由归属 | 恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 维护者用独立 profile 开关插件时，市场面板需要对应当前实例。 | 无法证明当前改变减少日常运维成本。 |
| 假设目标 | 未验证假设：菜单里直接分流错误，结合路由清理，可减少误改配置或重启的时间。 | 没有真实诊断耗时、重启次数及安装恢复量。 |

> **思考**：宿主拒绝和信任服务不可用都停止数据访问，面板依据服务端消息分流辅助定位，不能把缺服务当访问配置错误。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：维护者用独立 profile 开关插件时，市场面板需要对应当前实例。[Q01](#research-q01)

匹配当前文案而非完整结构化契约。 宿主拒绝和信任服务不可用都停止数据访问，面板依据服务端消息分流辅助定位，不能把缺服务当访问配置错误。

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主拒绝和信任服务不可用都停止数据访问，面板依据服务端消息分流辅助定位，不能把缺服务当访问配置错误。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

重复管理 DSH profile 的开发者可在临时配置对照市场目录。相比只看插件状态，面板给路由失败分流。错误无法归因或要安装未知包时，回官方设置只核清单。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/host.ts、src/client/market-tab.jsx、src/client/market-state.js、src/core/host-api.ts、src/core/npm-integrity.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，仅研究宿主可信诊断、卸载和包审批；无安装、目标执行或访问配置改动。
- 下一步：合成路由重挂和两类错误，逐项计时官方与插件操作。

**分析版本**

- **仓库**：[iasiv5/dsh-m](https://github.com/iasiv5/dsh-m)
- **版本号**：0.12.30（[固定提交 7614ccb](https://github.com/iasiv5/dsh-m/tree/7614ccb4df05bf7a1df88a3494736e7987eb34e0)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：菜单里直接分流错误，结合路由清理，可减少误改配置或重启的时间。[Q03](#research-q03)

合成路由重挂和两类错误，逐项计时官方与插件操作。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 139 | 27124 | — | — | 666278 |
| .mjs | source | 27 | 3630 | 2738 | 729 | — |
| .js | source | 32 | 4432 | 2953 | 1294 | — |
| .ts | source | 56 | 20475 | 15732 | 3488 | — |
| .jsx | source | 12 | 4130 | 3331 | 703 | — |
| .mjs | test | 139 | 37654 | 32663 | 2479 | — |
| .mjs | example | 5 | 306 | 207 | 70 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/iasiv5/dsh-m/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=17&color=737b86&logo=github)](https://github.com/iasiv5/dsh-m/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/iasiv5/dsh-m/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多 profile 管理员能否在市场加载失败时调对层级，并确认停用和再启用后路由归属？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 面板停用再打开为何能单独验证，合格结果是什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护者用独立 profile 开关插件时，市场面板需要对应当前实例。固定路由 effect 保留注册返回的清理函数，注销时一并清当前服务上下文，异常注册记录并继续抛出。相比只看插件状态，合格结果应为同一临时 profile 停用后旧路由不应答，再启用只出现一个新注册，路径冲突明报失败。仍需实际宿主验证。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/cordis.patch.yml#L1-L3)

插入市场插件 Host。

```text
- insert:
    - id: dshm
      name: 'dsh-m'
```

**依据 2 · 源码核查**：[src/host.ts:170-193](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/host.ts#L170-L193)

实际受保护路由、注册失败和卸载。

<details>
<summary>查看原文（24行）</summary>

```text
    const route: Parameters<typeof server.register>[0] = {
      kind: 'exact',
      path: '/dshm',
      auth: 'required',
      handler: (req, res, peer) => {
        void handleApi(req, res, peer)
      },
    }
    // issue #93：webServer.register 返回裸 disposer、不挂调用方 fiber——丢弃即停用后旧实例照常应答、再启用撞
    // duplicate exact route。经子 fiber 的 effect 挂接，卸载即撤路由。
    // 两枚 effect 先 ctx 后路由：逆序释放先撤路由再清 ctx；`=== c` 守卫使顺序不构成正确性依赖。
    c.effect(() => () => { if (serviceCtx === c) serviceCtx = undefined }, 'dshm: serviceCtx')
    // 注册失败不再静默：duplicate 的 throw 落在 inject 子 fiber，宿主默认日志不打印（#93 无头复现实录：父 fiber
    // ACTIVE、宿主日志零行，只有 GUI 插件管理器能看见 FAILED）。先记 error 再原样抛出——子 fiber 仍按宿主语义
    // 进入失败态，但日志里能直接看到原因（路径被其他插件占用＝组合级配置错误，宿主 register 的既定契约）。
    const registerRoute = (): (() => void) => {
      try {
        return server.register(route)
      } catch (err) {
        ctx.logger?.error?.('dsh-m: /dshm 路由注册失败（路径已被其他插件占用或 webServer 异常），市场面板将由他人应答或不可用：%s', err)
        throw err
      }
    }
    c.effect(registerRoute, 'dshm: /dshm route')
```

</details>

**依据 3 · 源码核查**：[src/client/market-tab.jsx:504-520](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/client/market-tab.jsx#L504-L520)

市场面板呈现拒绝类型和重试。

<details>
<summary>查看原文（17行）</summary>

```text
    loading && !data
      ? h("div", { className: "dshm-empty" }, lookup("market.loading"), Spin())
      : error
        ? h(
            "div",
            { className: "dshm-err" },
            lookup("failed.load", { err: error }), " ",
            // 0.9.45 U9：错误就地恢复出口（此前只能关开面板或绕道设置页）
            h("button", { className: "dshm-btn sm", onClick: () => reload(false) }, lookup("market.retry")),
            // issue #86：宿主信任检查 403 两分支就地分流指引（真拒绝＝修访问配置；委派不可用＝修宿主版本），
            // 服务端 wire 格式不变（ADR-0005），判据在 market-state.js 按文案子串分流
            isHostTrustRejection(error)
              ? h("div", { className: "dshm-hint" }, lookup("err.trust.rejected"))
              : isHostTrustDelegationUnavailable(error)
                ? h("div", { className: "dshm-hint" }, lookup("err.trust.unavailable"))
                : null,
          )
```

</details>

**依据 4 · 源码核查**：[src/host.ts:100-110](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/host.ts#L100-L110)

Host 注册独立模型工具。

<details>
<summary>查看原文（11行）</summary>

```text
        resolve(getService())
      }
      const timer = setTimeout(finish, timeoutMs)
      try {
        ;(ctx as unknown as { inject?: (deps: string[], cb: (c: unknown) => void) => unknown }).inject?.(['pluginManager'], () => finish())
      } catch {
        finish()
      }
    })
  registerTools(ctx, controller.config, { restart, getService, ensureService }, profile)

```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 两个 403 与已有包安装条件分别怎么诊断？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主拒绝和信任服务不可用都停止数据访问，面板依据服务端消息分流辅助定位，不能把缺服务当访问配置错误。字段基于消息匹配，文案改变可能只留通用错误。市场目录恢复与包变更处理是两层：支持版本与构建审批的路径还会核范围和返回审批缺口。即使市场恢复，也需独立对照包锁定、审批和后续 Host 状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/market-state.js:384-396](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/client/market-state.js#L384-L396)

匹配当前文案而非完整结构化契约。

<details>
<summary>查看原文（13行）</summary>

```text
// ---------- issue #86：宿主信任检查 403 的客户端分流 ----------
// 服务端两分支共用「请求未通过宿主信任检查（…）」前缀文案（ADR-0005：wire 格式逐字不变，
// 0.12.27 只对委派 fail-closed 加了专用 code，真拒绝分支无结构化键）。客户端只能按文案子串
// 分流：判据锚在 /dshm dispatcher 的两条 throw（core/host-api.ts），改文案须同步本函数与测试。
/** 宿主真拒绝：不可信 Host/Origin/跨站——修访问配置。 */
export function isHostTrustRejection(errorText) {
  return typeof errorText === 'string' && errorText.includes('不可信 Host/Origin')
}

/** 委派 fail-closed：宿主信任检查服务不可用——修宿主版本，不是访问配置。 */
export function isHostTrustDelegationUnavailable(errorText) {
  return typeof errorText === 'string' && errorText.includes('宿主信任检查服务不可用')
}
```

</details>

**依据 2 · 源码核查**：[src/client/market-tab.jsx:504-520](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/client/market-tab.jsx#L504-L520)

两类状态仅影响诊断文案。

<details>
<summary>查看原文（17行）</summary>

```text
    loading && !data
      ? h("div", { className: "dshm-empty" }, lookup("market.loading"), Spin())
      : error
        ? h(
            "div",
            { className: "dshm-err" },
            lookup("failed.load", { err: error }), " ",
            // 0.9.45 U9：错误就地恢复出口（此前只能关开面板或绕道设置页）
            h("button", { className: "dshm-btn sm", onClick: () => reload(false) }, lookup("market.retry")),
            // issue #86：宿主信任检查 403 两分支就地分流指引（真拒绝＝修访问配置；委派不可用＝修宿主版本），
            // 服务端 wire 格式不变（ADR-0005），判据在 market-state.js 按文案子串分流
            isHostTrustRejection(error)
              ? h("div", { className: "dshm-hint" }, lookup("err.trust.rejected"))
              : isHostTrustDelegationUnavailable(error)
                ? h("div", { className: "dshm-hint" }, lookup("err.trust.unavailable"))
                : null,
          )
```

</details>

**依据 3 · 源码核查**：[src/core/host-api.ts:505-530](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/core/host-api.ts#L505-L530)

Host 安装交回审批和结果。

<details>
<summary>查看原文（26行）</summary>

```text
              npmTarballUrl: d.npmTarballUrl,
              writeUpgradeIntent: d.writeUpgradeIntent,
              resolveUpgradeIntent: d.resolveUpgradeIntent,
              listInstalled: d.listInstalled,
            })
            if ('needsBuildApproval' in managed) {
              // build-blocked（自升级罕见）：结构化透出，不冒充成功
              payload = { ...managed }
              break
            }
            payload = {
              pkg: managed.pkg,
              version: managed.version,
              buildApprovals: managed.buildApprovals ?? [],
              fallbackAllBuilds: false,
              // R10：忠实透传宿主 application——applied/overridden → false；restart-required → true
              needsRestart: managed.needsRestart,
            }
            break
          }
          // M2 Task 3：self-upgrade 收编 market.selfUpgrade（统一 mutation session + 守卫，直调事务旁路封死）
          // ADR-0030：web 分支补 profileDir/profileName（自定义 profile 与 web 名同权，读写同一 dir 权威）
          const result = await d.selfUpgrade(ctx.pkg.name, ctx.pkg.version, cfg(), { signal, channel: 'panel', ...(Array.isArray(body.approvedBuilds) && body.approvedBuilds.length > 0 ? { approvedBuilds: body.approvedBuilds.map(String) } : {}) }, { profileDir: profile.dir, profileName: profile.name })
          if ('needsBuildApproval' in result) {
            // 构建审批未遂（自升级同样可能被拦）：结构化透出，不冒充成功
            payload = { ...result }
```

</details>

**依据 4 · 源码核查**：[src/core/npm-integrity.ts:19-41](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/core/npm-integrity.ts#L19-L41)

读取精确锁档且冲突时关闭。

<details>
<summary>查看原文（23行）</summary>

```text
 * 定位 lockfile 中 pkg@version 的 resolution.integrity（锁档观测之上的薄政策层，ADR-0037 T4）。
 * 门序冻结：① v9 硬门（字面 '9.0'，值剥一层引号；缺失/空值按「缺失」入文案）→ ② 重复键拒绝
 * （归一后首键入文案）→ ③ 多候选歧义 fail-closed。找不到返回 null；单候选 integrity 缺失
 * 返回 null（非 throw）；peer 后缀仅 `(` 起始容忍 + 余部为空。
 */
export function readPnpmLockIntegrity(lockText: string, pkg: string, version: string): string | null {
  const view = parseLockfile(lockText)
  const raw = view.lockfileVersion
  if ((raw ?? '') !== '9.0') {
    throw new Error(`pnpm lockfile 版本不是 9.0（实际 ${raw || '缺失'}），拒绝解析`)
  }
  if (view.anomalies.duplicateKeys.length > 0) {
    throw new Error(`pnpm lockfile packages 键重复: ${view.anomalies.duplicateKeys[0]}`)
  }
  const target = `${pkg}@${version}`
  const candidates = view.candidatesOf(pkg, version)
  if (candidates.length === 0) return null
  const integrities = new Set(candidates.map((m) => m.integrity))
  if (integrities.size > 1 || (candidates.length > 1 && integrities.has(undefined))) {
    throw new Error(`无法唯一定位 ${target} 的 integrity（${candidates.length} 个候选解析结果不一致），fail closed`)
  }
  return candidates[0]!.integrity ?? null
}
```

</details>

#### 缺口

- 未核市场两个错误在实际 Host 及 release 产物中是否正确呈现。
  **影响**：不能从客户端判断已修复 Host 或包实际可用。
  **进一步探讨**：用两个失败回执和一个成功目录的合成状态核面板，同时记录实际路由生命周期。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得用市场面板排查而不是手工查看 profile？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：菜单里直接分流错误，结合路由清理，可减少误改配置或重启的时间。首次核宿主版本，准备只读目录和隔离 profile；持续维护版本、文案和信任服务；故障回官方管理，只比对清单不操作未知包。记录首次布置、每次诊断和安全退回的耗时，尚无实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.ts:170-193](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/host.ts#L170-L193)

路由错误及退出步骤。

<details>
<summary>查看原文（24行）</summary>

```text
    const route: Parameters<typeof server.register>[0] = {
      kind: 'exact',
      path: '/dshm',
      auth: 'required',
      handler: (req, res, peer) => {
        void handleApi(req, res, peer)
      },
    }
    // issue #93：webServer.register 返回裸 disposer、不挂调用方 fiber——丢弃即停用后旧实例照常应答、再启用撞
    // duplicate exact route。经子 fiber 的 effect 挂接，卸载即撤路由。
    // 两枚 effect 先 ctx 后路由：逆序释放先撤路由再清 ctx；`=== c` 守卫使顺序不构成正确性依赖。
    c.effect(() => () => { if (serviceCtx === c) serviceCtx = undefined }, 'dshm: serviceCtx')
    // 注册失败不再静默：duplicate 的 throw 落在 inject 子 fiber，宿主默认日志不打印（#93 无头复现实录：父 fiber
    // ACTIVE、宿主日志零行，只有 GUI 插件管理器能看见 FAILED）。先记 error 再原样抛出——子 fiber 仍按宿主语义
    // 进入失败态，但日志里能直接看到原因（路径被其他插件占用＝组合级配置错误，宿主 register 的既定契约）。
    const registerRoute = (): (() => void) => {
      try {
        return server.register(route)
      } catch (err) {
        ctx.logger?.error?.('dsh-m: /dshm 路由注册失败（路径已被其他插件占用或 webServer 异常），市场面板将由他人应答或不可用：%s', err)
        throw err
      }
    }
    c.effect(registerRoute, 'dshm: /dshm route')
```

</details>

**依据 2 · 源码核查**：[src/client/market-tab.jsx:504-520](https://github.com/iasiv5/dsh-m/blob/7614ccb4df05bf7a1df88a3494736e7987eb34e0/src/client/market-tab.jsx#L504-L520)

目录就地提示和重试。

<details>
<summary>查看原文（17行）</summary>

```text
    loading && !data
      ? h("div", { className: "dshm-empty" }, lookup("market.loading"), Spin())
      : error
        ? h(
            "div",
            { className: "dshm-err" },
            lookup("failed.load", { err: error }), " ",
            // 0.9.45 U9：错误就地恢复出口（此前只能关开面板或绕道设置页）
            h("button", { className: "dshm-btn sm", onClick: () => reload(false) }, lookup("market.retry")),
            // issue #86：宿主信任检查 403 两分支就地分流指引（真拒绝＝修访问配置；委派不可用＝修宿主版本），
            // 服务端 wire 格式不变（ADR-0005），判据在 market-state.js 按文案子串分流
            isHostTrustRejection(error)
              ? h("div", { className: "dshm-hint" }, lookup("err.trust.rejected"))
              : isHostTrustDelegationUnavailable(error)
                ? h("div", { className: "dshm-hint" }, lookup("err.trust.unavailable"))
                : null,
          )
```

</details>

#### 缺口

- 没有真实诊断耗时、重启次数及安装恢复量。
  **影响**：无法证明当前改变减少日常运维成本。
  **进一步探讨**：合成路由重挂和两类错误，逐项计时官方与插件操作。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
