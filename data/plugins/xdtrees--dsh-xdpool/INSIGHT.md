# DSH XD Pool

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[783cc7b](https://github.com/XDTrees/dsh-xdpool/tree/783cc7bc26c968f774d1ddc2f96c007e7b567e42)

<!-- BEGIN META -->
[![GitHub ★ 690](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=690&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XDTrees/dsh-xdpool) [![npm 30d 20,139](https://img.shields.io/static/v1?label=npm+30d&message=20%2C139&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xdpool) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xdpool)
<!-- END META -->

> **功能**：在 DSH 中汇总已配置的模型与账户状态，提供额度视图、路线管理、本地或 Magpie 后端。

> **亮点**：宿主模型与设置实际连通，并分开保留积分、Token、请求和自定义单位。切换 Magpie 前有配对与健康状态检查。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：模式切换返回值不能证明异步模型目录就绪。源账号与实际费用仍须核对，活动账号记录与密码备份是不同保护边界。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 本地池接进宿主之后如何理解模型及结果？](#detail-section-11)
  - [Q02 · Magpie 模式切换与本地回退怎样发生？](#detail-section-12)
  - [Q03 · 统一额度是否代表总价格？](#detail-section-13)
  - [Q04 · 损坏持久记录能否恢复，哪些仍是敏感材料？](#detail-section-14)
  - [Q05 · 怎样试查单项管理价值而不扩大授权？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有获准使用的模型账号的 DSH 操作者，可在当前设置页查看渠道、选路并核对用量状态。

原办法是在供应商运行入口分别核对模型、授权与费用。统一入口能集中查看，真实额度和账单仍由对应服务方决定。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 宿主模型适配器 | 在 DSH 选用已配置模型 | 需明确授权 |
| 模式切换 | 管理本地和配对后端 | 模式成功后仍查目录 |
| 额度中心 | 分类核对不同资源单元 | 不等价于账单总额 |
| 备份 | 准备可携带的加密文件 | 活动记录和备份分开保护 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- |
| 匹配 DSH 与 Node | 必需 | 加载模型与设置 | 回原服务入口 |
| 已授权且当前可用的模型账户 | 线路必需 | 核实请求及账单 | 不扩大授权 |
| 已配对、健康的 Magpie 服务 | 相应模式必需 | 加载对应后端 | 检查模式和目录详情 |
| 受控工作区与账号目录 | 保存必需 | 保留记录与备份 | 修复前避免覆盖原件 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 操作者核对当前宿主、账户和授权 | 单一线路范围明确 |
| 观察 | 对照额度单位和当前模型 | 状态可解释并能查原服务 |
| 比较 | 执行一个低成本文本任务并检查账单 | 项目用量与原服务一致 |
| 退出 | 恢复原入口并单独核对持久状态 | 仍能确认凭据归属与账单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地环境和已有账号 | 校验权限、兼容和后端 | 配置时长未测 |
| 持续 | 模型消费和状态存储 | 核对余额计量与账单 | 账单未测 |
| 恢复 | 保存旧代与恢复原入口 | 对账和撤权 | 无实际恢复时长 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查看渠道 | 模型和设置可注册 | 实际可用率 |
| 分类额度 | 按单位与到期证据聚合 | 可支付金额或真实账单 |
| 恢复账号 | 保护坏代及有效备份条件 | 跨平台实际恢复 |

> **思考**：模式切换返回值不能证明异步模型目录就绪。源账号与实际费用仍须核对，活动账号记录与密码备份是不同保护边界。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：宿主模型与设置实际连通，并分开保留积分、Token、请求和自定义单位。切换 Magpie 前有配对与健康状态检查。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

公共设置入口包容模式和渠道变化，安装根包与切换后端是两步。坏代保护、验证上一代与加密导出各自解决不同问题。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

模式切换返回值不能证明异步模型目录就绪。源账号与实际费用仍须核对，活动账号记录与密码备份是不同保护边界。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察一个已获授权的模型账号，核对单位、目录就绪及原服务账单。信息不一致时恢复原入口。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核实代表性模型接线和额度分类，现场可用性、成本及回退效果未独立验证。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/client/index.tsx、src/shim.ts、src/backend/mode-controller.ts、CHANGELOG.md、src/client/quota-aggregate.ts、src/account-store.ts、src/client/backup-crypto.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码的宿主、账户与额度代表性路径。无实际账号调度、服务验证、宿主运行或供应商政策判定。
- 下一步：使用单一明确授权账号，在匹配宿主验证普通请求、额度时效和退出，不扩展账号权限或自动任务。

**分析版本**

- **仓库**：[XDTrees/dsh-xdpool](https://github.com/XDTrees/dsh-xdpool)
- **版本号**：3.3.1（[固定提交 783cc7b](https://github.com/XDTrees/dsh-xdpool/tree/783cc7bc26c968f774d1ddc2f96c007e7b567e42)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把单位、更新时间、账号归属和就绪状态同时可见，可能减少使用者将不同渠道余额误认成实际可花金额。就同一授权任务核对误判和真实账单。[Q05](#research-q05)

使用单一明确授权账号，在匹配宿主验证普通请求、额度时效和退出，不扩展账号权限或自动任务。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | test | 224 | 36571 | 26090 | 7572 | — |
| .tsx | source | 38 | 28890 | 21676 | 6688 | — |
| .ts | source | 195 | 81374 | 49844 | 28684 | — |
| .mjs | source | 75 | 8823 | 5972 | 2551 | — |
| .md | source | 22 | 6395 | — | — | 133079 |
| .js | source | 3 | 83340 | 66111 | 18263 | — |

</details>

**活跃度**

[![Issue 未关闭 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=22&color=737b86&logo=github)](https://github.com/XDTrees/dsh-xdpool/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 76](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=76&color=737b86&logo=github)](https://github.com/XDTrees/dsh-xdpool/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 126](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=126&color=737b86&logo=github)](https://github.com/XDTrees/dsh-xdpool/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有受支持账号并获准直接使用其 API 的 DSH 操作者，何时能从同一入口核对模型路线、额度和恢复状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 本地池接进宿主之后如何理解模型及结果？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

它将符合条件的现有模型服务通过 DSH 适配器展示，并在宿主设置里提供账号和渠道视图。原本按供应商在各自客户端或适配器核对模型与身份的操作者，可在 DSH 当前会话保留一处选择入口。多个地区以及聚合线路有各自注册，不应仅看菜单名称推断实际身份和服务能力。对配置了模型组的渠道，有一条复用宿主单模型路径的分支，会缓冲候选的输出并在终态后提交，以免一个失败模型的部分响应与别的模型拼成一条内容。正常空回答也可能是合法响应，程序不会仅因没有肉眼可见文字就换一个模型。对这种渠道，宿主记录可以有模型与通道，但未必报告实际账号。因此本次能核实的是模型目录、部分输出边界和渠道记录，无法确认所有显示项上游均可用。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2929-2940](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/index.ts#L2929-L2940)

地区与聚合模型分别注册。

<details>
<summary>查看原文（12行）</summary>

```text
          releaseAdapterCn = ctx.llm.registerAdapter(
            [POOL_PROVIDER_BY_REGION.cn],
            adaptersByRegion.cn.adapter,
          )
          releaseAdapterGlobal = ctx.llm.registerAdapter(
            [POOL_PROVIDER_BY_REGION.global],
            adaptersByRegion.global.adapter,
          )
          releaseAdapterAggregate = ctx.llm.registerAdapter(
            [XDPOOL_AGGREGATE_PROVIDER],
            adaptersByRegion.aggregate.adapter,
          )
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:143-157](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/client/index.tsx#L143-L157)

账号池设置实际挂入宿主插槽。

<details>
<summary>查看原文（15行）</summary>

```text
    ctx.slots.inject('settings.section', () => ctx.slots.register({
      name: 'settings.section',
      id: 'xdpool',
      // Sorted after the built-in pages (General 0 / Models 10 / Plugins 15 /
      // presets 20 / market 40) so the pool sits with the other community
      // pages rather than pushing a first-party one down.
      order: 440,
      // A thunk, not the resolved string: the shell re-reads it on every
      // projection, so the nav row follows a locale change without this entry
      // re-registering.
      label: () => t('row.navLabel'),
      inject: (): Partial<PoolCardInjected> => settingsScope === undefined
        ? { t }
        : { t, settingsScope },
    }, MagpieAwareCard))
```

</details>

**依据 3 · 源码核查**：[src/shim.ts:1310-1334](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/shim.ts#L1310-L1334)

组合中登录渠道沿用宿主适配器，先缓冲结果。

<details>
<summary>查看原文（25行）</summary>

```text
       * A 扫码登录 channel member, served by the HOST's adapter registry.
       *
       * This is the branch that makes a chain able to name TRAE / Qoder /
       * CodeBuddy at all. It goes through `channels.turn`, the same seam the
       * single-model path uses, so the credential, endpoint and wire dialect are
       * the host's problem rather than ours — and the model a chain reaches is
       * literally the one the picker shows.
       *
       * Frames are BUFFERED like every other member (`frames.push`, written only on
       * success): "retry only before any visible content" is what the chain
       * promises, and streaming straight to the socket here would leave two models'
       * text spliced together on screen when a later member answered.
       */
      if (member.host === true) {
        if (channels === undefined) {
          last = { kind: 'combo_config', status: 503, message: `member ${member.modelId} needs the login-channel lane, which this build does not mount` }
          noteSwitch(member.modelId, 'combo_config', 503)
          continue
        }
        const channelTarget = channels.resolve(member.modelId)
        if (channelTarget === undefined) {
          last = { kind: 'combo_config', status: 400, message: `member ${member.modelId} is not a resolvable channel model id` }
          noteSwitch(member.modelId, 'combo_config', 400)
          continue
        }
```

</details>

**依据 4 · 源码核查**：[src/shim.ts:1394-1424](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/shim.ts#L1394-L1424)

空响应不自动改道，保留渠道但账号字段可能为空。

<details>
<summary>查看原文（31行）</summary>

```text
          /**
           * An empty answer is still an ANSWER.
           *
           * The reference router settled this and it is right: a model that replied
           * with nothing visible has responded, so falling through to the next
           * member would silently substitute a different model over a legitimate
           * (if unhelpful) result. The terminal frame is therefore always emitted,
           * whether or not anything preceded it.
           */
          hostFrames.push(frameOf({}, finishReason))
        } catch (error: unknown) {
          const message = error instanceof Error ? error.message : String(error)
          const kind = error instanceof ChannelRequestError ? 'client' : 'server'
          last = {
            kind,
            status: kind === 'client' ? 400 : 502,
            message: `channel ${channelTarget.channel}: ${message}`,
          }
          noteSwitch(member.modelId, kind, last.status)
          continue
        }
        // Buffered payloads become the response, exactly as the aggregate branch
        // does below.
        // A sign-in channel member answered. The account stays empty: its adapter
        // picked one from the vendor account pool and does not report which.
        noteSessionRoute(sessionId, {
          channel: channelTarget.channel,
          region: '',
          model: member.modelId,
          account: '',
        })
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Magpie 模式切换与本地回退怎样发生？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

根包用模式控制器选择本地实现或 Magpie 子实例。同一活动模式的重复切换直接返回，已有切换未完成则返回忙。切换到 Magpie 前，通过控制接口核对此配置已经配对且后端在线，前置检查失败会保留本地。正式切换时先卸载旧子实例、再尝试挂载新实例；同步挂载失败会尝试恢复旧实例，但旧实例恢复也可能失败。宿主入口里的 Magpie 初始化本身是异步执行，错误在回调内部记录。因此界面收到模式切换成功，仍应单独检查模型目录和数据面请求真正就绪。依据是实际宿主挂载方式，而不是把控制器注释中的原子性承诺当作现场结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:921-958](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/index.ts#L921-L958)

真实入口创建控制器，异步挂载 Magpie 并单独记录初始化异常。

<details>
<summary>查看原文（38行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  /*
   * Volatile settings fields arrive as `{ get(): T }` on newer hosts. The
   * branch below runs before `current()` exists, so peel the references here;
   * otherwise a saved `magpieMode: true` would read as an object and silently
   * boot the Local lane instead.
   */
  const earlyConfig = unwrapVolatileDeep(config)
  const rootFiber = ctx.fiber
  const controller = createModeController({
    initialMode: earlyConfig.magpieMode === true ? 'magpie' : 'local',
    getControlUrl: () => unwrapVolatileDeep(config).magpieControlUrl,
    mountLane: (mode) => {
      if (mode === 'magpie') {
        return ctx.plugin((childCtx) => {
          void applyMagpieMode(childCtx, { ...unwrapVolatileDeep(config), magpieMode: true }).catch((error: unknown) => {
            childCtx.logger.warn(`dsh-xdpool: Magpie 模式异常退出：${error instanceof Error ? error.message : String(error)}`)
          })
        })
      }
      return ctx.plugin((childCtx) => {
        applyLocalLane(childCtx, config, rootFiber)
      })
    },
    onModeChanged: (mode) => {
      ctx.logger.info(`dsh-xdpool: 运行模式已切换为 ${mode === 'magpie' ? 'Magpie 模式' : 'Local 模式'}`)
    },
  })
  controller.start()
  ctx.effect(() => () => { controller.dispose() })
  ctx.inject(['webServer'], (webCtx) => {
    const disposeRoute = webCtx.webServer.register({
      kind: 'exact',
      path: POOL_MODE_PATH,
      handler: createModeRouteHandler(controller),
    })
    webCtx.effect(() => disposeRoute)
  })
```

</details>

**依据 2 · 源码核查**：[src/backend/mode-controller.ts:118-154](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/backend/mode-controller.ts#L118-L154)

当前模式、并发切换、后端健康和配对判断。

<details>
<summary>查看原文（37行）</summary>

```text
    if (target === activeMode) {
      return { ok: true, mode: activeMode, unchanged: true }
    }
    if (switching) {
      return {
        ok: false,
        mode: activeMode,
        error: { code: 'busy', message: '正在切换运行模式，请稍候。' },
      }
    }
    switching = true
    const prevMode = activeMode
    try {
      if (target === 'magpie') {
        const { controlUrl, token } = resolveControlUrl()
        const probe = await (options.probeMagpie ?? defaultProbeMagpie)(controlUrl, token)
        if (!probe.online) {
          return {
            ok: false,
            mode: activeMode,
            error: {
              code: 'magpie_offline',
              message: probe.reason ?? 'Magpie Gateway 或 XDPool Bridge 当前离线，已保留 Local 模式。',
            },
          }
        }
        if (!probe.paired) {
          return {
            ok: false,
            mode: activeMode,
            error: {
              code: 'not_paired',
              message: probe.reason ?? '尚未完成配对，已保留 Local 模式。',
            },
          }
        }
      }
```

</details>

**依据 3 · 源码核查**：[src/backend/mode-controller.ts:156-182](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/backend/mode-controller.ts#L156-L182)

卸载/挂载顺序、同步错误回退及忙状态复位。

<details>
<summary>查看原文（27行）</summary>

```text
      // Tear down old lane and mount target lane atomically; roll back on error.
      const prevLane = activeLane
      activeLane = undefined
      try { prevLane?.dispose() } catch {}

      try {
        activeLane = options.mountLane(target)
        activeMode = target
        options.onModeChanged?.(target)
        return { ok: true, mode: activeMode, prevMode }
      } catch (mountError) {
        const message = mountError instanceof Error ? mountError.message : String(mountError)
        try {
          activeLane = options.mountLane(prevMode)
          activeMode = prevMode
        } catch {}
        return {
          ok: false,
          mode: activeMode,
          error: {
            code: 'switch_failed',
            message: `切换到 ${target === 'magpie' ? 'Magpie' : 'Local'} 模式失败，已回滚至原模式：${message}`,
          },
        }
      }
    } finally {
      switching = false
```

</details>

#### 缺口

- Magpie 实例切换、并发和回退未做同版本运行
  **影响**：不能用返回状态证明数据面就绪
  **进一步探讨**：在已获授权的测试环境单独核对模式、目录和一个小请求

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 统一额度是否代表总价格？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

统一中心的输入是各渠道和账户上报的资源窗口。客户端首先按结构化单位与资源类型区分积分、Token、请求和自定义单位，旧数据才借助显示名识别，估算 Token 有单独保护以免被并进积分。积分窗口若没有可核验的到期时间和明确长期标记，会留在到期未知项；渠道汇总仍按单位各自汇加，自定义单位按稳定标识分桶。这个设计让用户少做多面板的人工单位分辨。各供应商的积分换算比例、有效期与真实结算可能不同；即使单位显示相同，也不能把跨渠道积分总数直接当成可互换的钱或可继续执行的共同额度。

#### 证据与依据

**依据 1 · 作者声明**：[CHANGELOG.md:11-16](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/CHANGELOG.md#L11-L16)

作者将新模式和额度中心列为本次变化。

```text
## [3.3.0](https://github.com/XDTrees/dsh-xdpool/compare/dsh-xdpool-v3.2.0...dsh-xdpool-v3.3.0) (2026-12-07)


### Features

* **magpie:** Magpie mode + unified quota center on 3.2.0, with per-unit credit isolation ([#265](https://github.com/XDTrees/dsh-xdpool/issues/265)) ([ab33172](https://github.com/XDTrees/dsh-xdpool/commit/ab33172639e236bb3d626fda6db852aaf75715ec))
```

**依据 2 · 源码核查**：[src/client/quota-aggregate.ts:231-263](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/client/quota-aggregate.ts#L231-L263)

确定单位的证据优先级与估算识别。

<details>
<summary>查看原文（33行）</summary>

```text
/**
 * Resolve one window to exactly one unit.
 *
 * Evidence order:
 * 1. an explicit estimated-token resource (safety rule, see invariant 0);
 * 2. the structured `unit` field Magpie forwards;
 * 3. `kind` / `resourceType` metadata;
 * 4. the display name (legacy fallback; the WorkBuddy token pack has no `unit`);
 * 5. an unrecognised `unit` string stays a vendor custom unit, never credits.
 */
export function classifyResourceUnit(
  w: Pick<RawQuotaWindow, 'unit' | 'name' | 'display' | 'kind' | 'resourceType' | 'estimated' | 'estimate'>,
): ResourceUnitInfo {
  const rawUnit = typeof w.unit === 'string' ? w.unit.trim() : ''
  const name = typeof w.name === 'string' ? w.name : ''
  const display = typeof w.display === 'string' ? w.display : ''
  const estimated = w.estimated === true || w.estimate === true
    || ESTIMATE_RE.test(name) || ESTIMATE_RE.test(display)
  const nameLooksToken = TOKEN_NAME_RE.test(name)
  const displayLooksToken = TOKEN_NAME_RE.test(display)

  // Safety rule 0: an explicitly estimated token resource is never credits.
  if (estimated && (nameLooksToken || displayLooksToken)) {
    return makeUnit('tokens', rawUnit, true, nameLooksToken ? 'name' : 'display')
  }

  const fromUnit = unitKindFromKey(normalizeUnitKey(rawUnit))
  if (fromUnit !== null) return makeUnit(fromUnit, rawUnit, estimated, 'unit')

  const fromMetadata = unitKindFromMetadata(w)
  if (fromMetadata !== null) return makeUnit(fromMetadata, rawUnit, estimated, 'metadata')

  if (nameLooksToken) return makeUnit('tokens', rawUnit, estimated, 'name')
```

</details>

**依据 3 · 源码核查**：[src/client/quota-aggregate.ts:322-350](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/client/quota-aggregate.ts#L322-L350)

长期与未知到期分开处理。

<details>
<summary>查看原文（29行）</summary>

```text
  const { total, used, remaining } = resolveAmounts(w)
  const expiresAt = w.runsOutAt ?? w.resetsAt ?? null
  const expiresMs = parseTimestamp(expiresAt)
  const isExpiringSoon = expiresMs !== null && expiresMs >= nowMs && expiresMs <= nowMs + horizonMs

  let expiringSoonAmount = 0
  let permanentAmount = 0
  let unknownExpiryAmount = 0

  if (unit.kind === 'credits' && remaining !== null) {
    const explicitRunsOut = typeof w.runsOut === 'number' && Number.isFinite(w.runsOut) && w.runsOut > 0 ? w.runsOut : null
    const explicitOutlasts = typeof w.outlasts === 'number' && Number.isFinite(w.outlasts) && w.outlasts > 0 ? w.outlasts : null

    if (explicitRunsOut !== null && isExpiringSoon) {
      expiringSoonAmount = Math.min(remaining, explicitRunsOut)
    } else if (isExpiringSoon) {
      expiringSoonAmount = remaining
    }

    if (explicitOutlasts !== null) {
      permanentAmount = Math.min(Math.max(0, remaining - expiringSoonAmount), explicitOutlasts)
    } else if (w.unlimited === true) {
      permanentAmount = Math.max(0, remaining - expiringSoonAmount)
    }

    // Any remaining credits neither timed to expire nor explicitly marked permanent -> unknownExpiry
    if (expiresMs === null && explicitOutlasts === null && w.unlimited !== true) {
      unknownExpiryAmount = Math.max(0, remaining - expiringSoonAmount - permanentAmount)
    }
```

</details>

**依据 4 · 源码核查**：[src/client/quota-aggregate.ts:745-776](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/client/quota-aggregate.ts#L745-L776)

用量按单位分别收集及自定义分组。

<details>
<summary>查看原文（32行）</summary>

```text
  for (const ch of channels) {
    if (ch.credits !== null) {
      hasCredits = true
      cTotal += ch.credits.total
      cUsed += ch.credits.used
      cRem += ch.credits.remaining
      cExp += ch.credits.expiringSoon
      cPerm += ch.credits.permanent
      cUnk += ch.credits.unknownExpiry
    }
    if (ch.tokens !== null) {
      hasTokens = true
      tTotal += ch.tokens.total
      tUsed += ch.tokens.used
      tRem += ch.tokens.remaining
      if (ch.tokens.includesEstimate) tokensIncludeEstimate = true
    }
    if (ch.requests !== null) {
      hasRequests = true
      rTotal += ch.requests.total
      rUsed += ch.requests.used
      rRem += ch.requests.remaining
    }
    for (const entry of ch.others) {
      const group = otherAgg.get(entry.unit.id)
        ?? { unit: entry.unit, total: 0, used: 0, remaining: 0, hasAny: false }
      group.hasAny = true
      group.total += entry.total
      group.used += entry.used
      group.remaining += entry.remaining
      otherAgg.set(entry.unit.id, group)
    }
```

</details>

#### 缺口

- 供应商上报时效及报价未对账
  **影响**：不能以中心余额替代服务商账单或执行准入
  **进一步探讨**：抽查已授权账户的中心读数和提供商账单

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 损坏持久记录能否恢复，哪些仍是敏感材料？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

活跃账号持久记录与用户导出的密码备份是两个流程。本地读取发现主文件无效时会尝试从经过校验的上一代补齐有效对象，主代保持原样。写侧只有上一代实体实际存在、有效且非空才允许隔离损坏代，再写新数据；否则拒绝替换，要求人工恢复。成功写入使用所有者访问边界，平台实际设置仍需验证。这不意味着活动账号文件的内容已经加密。另有浏览器密码备份实现，在导出生成随机盐和随机向量，以密码派生密钥用认证加密封装。导出因此可以对可携带文件做独立保护，活动状态、旧记录与坏代保留文件仍应按敏感资料处理。撤销账号时也要核对原服务端授权，不能把删除客户端记录等同撤销上游授权。

#### 证据与依据

**依据 1 · 源码核查**：[src/account-store.ts:226-237](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/account-store.ts#L226-L237)

读取损坏主代时只采用已校验上一代的有效补充。

<details>
<summary>查看原文（12行）</summary>

```text
 * Read valid records with diagnostics. A damaged primary is never rewritten;
 * a validated previous generation can supply missing records in memory.
 */
export async function loadStoredAccounts(path: string, warn: (message: string) => void = message => process.emitWarning(message)): Promise<StoredAccount[]> {
  const primary = await inspectStore(path)
  if (primary.safe) return primary.accounts
  warn('Account store has invalid entries or structure; preserving the original and blocking replacement')
  const backup = await inspectStore(`${path}.bak`)
  if (!backup.safe) throw new Error('Account store and backup are invalid; manual recovery required')
  const merged = new Map(primary.accounts.map(account => [account.id, account]))
  for (const account of backup.accounts) if (!merged.has(account.id)) merged.set(account.id, account)
  return [...merged.values()]
```

</details>

**依据 2 · 源码核查**：[src/account-store.ts:261-296](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/account-store.ts#L261-L296)

备份门槛、隔离坏代、所有者访问边界及新记录。

<details>
<summary>查看原文（36行）</summary>

```text
  let quarantined: string | undefined
  if (!previous.safe) {
    const backup = await inspectStore(`${path}.bak`)
    /**
     * Rebuilding needs a backup that actually holds something.
     *
     * An absent or empty backup would turn "repair" into "replace the user's list with whatever
     * is in memory", and a damaged file may still be hand-recoverable. Those cases keep refusing.
     */
    if (backup.text === undefined || !backup.safe || backup.accounts.length === 0) {
      throw new Error('Refusing to overwrite an invalid account store; original preserved for recovery')
    }
    quarantined = `${path}.corrupt-${new Date().toISOString().replaceAll(':', '-').replaceAll('.', '-')}`
    await rename(path, quarantined)
  }
  const stored: StoredAccount[] = accounts.map(account => ({
    id: account.id,
    label: account.label,
    credential: account.credential,
    savedAtMs: Date.now(),
  }))
  const document = JSON.stringify({ version: 1, accounts: stored }, null, 2) + '\n'
  // Owner-only: this file carries `accessToken` / `refreshToken` verbatim, and a
  // plain writeFile leaves it at the process umask (typically 0644, readable by
  // every other user on the host). The mode is applied when the TEMP file is
  // created, so the rename carries it to the destination — no window where the
  // real path exists with the old permissions.
  await ensureSecretDir(join(path, '..'))
  if (quarantined === undefined && previous.text !== undefined) await replaceSecret(`${path}.bak`, previous.text)
  await replaceSecret(path, document)
  if (quarantined !== undefined) {
    process.emitWarning(
      `dsh-xdpool: account store was invalid and has been preserved at ${quarantined}; `
      + 'the list was rebuilt from the last good backup',
    )
  }
```

</details>

**依据 3 · 源码核查**：[src/client/backup-crypto.ts:94-110](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/client/backup-crypto.ts#L94-L110)

便携备份的密码派生和认证加密封装。

<details>
<summary>查看原文（17行）</summary>

```text
export async function encryptBackup(plaintext: string, password: string): Promise<EncryptedEnvelope> {
  const salt = crypto.getRandomValues(new Uint8Array(16))
  const iv = crypto.getRandomValues(new Uint8Array(12))
  const key = await deriveKey(password, salt, ITERATIONS)
  const cipher = await crypto.subtle.encrypt(
    { name: 'AES-GCM', iv: iv as unknown as never },
    key,
    new TextEncoder().encode(plaintext),
  )
  return {
    format: ENCRYPTED_FORMAT,
    version: 1,
    salt: toBase64(salt),
    iv: toBase64(iv),
    iterations: ITERATIONS,
    data: toBase64(new Uint8Array(cipher)),
  }
```

</details>

#### 缺口

- 跨系统文件权限、备份恢复与实际授权撤销未运行
  **影响**：不能以源码保证所有旧代同样受保护
  **进一步探讨**：仅在隔离用户数据上核对最小权限、可恢复材料和上游授权状态

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样试查单项管理价值而不扩大授权？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已有一条明确支持且本人获准使用的模型接口时，可先观察一项低成本、非敏感的固定文本任务。用原服务客户端做同等任务，再用 DSH 中明确选择的这条线路执行一次。比较选路识别、用量单位、操作次数、账单与失败退出。若模式切换报告当前状态但目录或实际请求不可用，若账号归属无法确认，或者中心读数与账单不能对齐，停止扩展配置，退出该试用入口并回原服务。本文不据目录数量把其他渠道的权益或自动任务视为默认授权。

一个可验的假设是把单位、更新时间、计费账号以及当前模式就绪状态一并列出，会降低用户误判可用额度的概率。对照当前 UI 做几次无敏任务比较误判、核对时间和真实账单。若仍需频繁跳回账单页或清晰显示后误判未降低，则集中界面未获得采用收益支持。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:143-157](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/client/index.tsx#L143-L157)

统一设置在宿主界面的查阅入口。

<details>
<summary>查看原文（15行）</summary>

```text
    ctx.slots.inject('settings.section', () => ctx.slots.register({
      name: 'settings.section',
      id: 'xdpool',
      // Sorted after the built-in pages (General 0 / Models 10 / Plugins 15 /
      // presets 20 / market 40) so the pool sits with the other community
      // pages rather than pushing a first-party one down.
      order: 440,
      // A thunk, not the resolved string: the shell re-reads it on every
      // projection, so the nav row follows a locale change without this entry
      // re-registering.
      label: () => t('row.navLabel'),
      inject: (): Partial<PoolCardInjected> => settingsScope === undefined
        ? { t }
        : { t, settingsScope },
    }, MagpieAwareCard))
```

</details>

**依据 2 · 源码核查**：[src/backend/mode-controller.ts:156-182](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/backend/mode-controller.ts#L156-L182)

状态切换与挂载错误有可观察分支。

<details>
<summary>查看原文（27行）</summary>

```text
      // Tear down old lane and mount target lane atomically; roll back on error.
      const prevLane = activeLane
      activeLane = undefined
      try { prevLane?.dispose() } catch {}

      try {
        activeLane = options.mountLane(target)
        activeMode = target
        options.onModeChanged?.(target)
        return { ok: true, mode: activeMode, prevMode }
      } catch (mountError) {
        const message = mountError instanceof Error ? mountError.message : String(mountError)
        try {
          activeLane = options.mountLane(prevMode)
          activeMode = prevMode
        } catch {}
        return {
          ok: false,
          mode: activeMode,
          error: {
            code: 'switch_failed',
            message: `切换到 ${target === 'magpie' ? 'Magpie' : 'Local'} 模式失败，已回滚至原模式：${message}`,
          },
        }
      }
    } finally {
      switching = false
```

</details>

**依据 3 · 源码核查**：[src/client/quota-aggregate.ts:745-776](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/client/quota-aggregate.ts#L745-L776)

比较任务要针对同一实际单位。

<details>
<summary>查看原文（32行）</summary>

```text
  for (const ch of channels) {
    if (ch.credits !== null) {
      hasCredits = true
      cTotal += ch.credits.total
      cUsed += ch.credits.used
      cRem += ch.credits.remaining
      cExp += ch.credits.expiringSoon
      cPerm += ch.credits.permanent
      cUnk += ch.credits.unknownExpiry
    }
    if (ch.tokens !== null) {
      hasTokens = true
      tTotal += ch.tokens.total
      tUsed += ch.tokens.used
      tRem += ch.tokens.remaining
      if (ch.tokens.includesEstimate) tokensIncludeEstimate = true
    }
    if (ch.requests !== null) {
      hasRequests = true
      rTotal += ch.requests.total
      rUsed += ch.requests.used
      rRem += ch.requests.remaining
    }
    for (const entry of ch.others) {
      const group = otherAgg.get(entry.unit.id)
        ?? { unit: entry.unit, total: 0, used: 0, remaining: 0, hasAny: false }
      group.hasAny = true
      group.total += entry.total
      group.used += entry.used
      group.remaining += entry.remaining
      otherAgg.set(entry.unit.id, group)
    }
```

</details>

**依据 4 · 源码核查**：[src/shim.ts:1415-1424](https://github.com/XDTrees/dsh-xdpool/blob/783cc7bc26c968f774d1ddc2f96c007e7b567e42/src/shim.ts#L1415-L1424)

所用渠道与账号字段可能不同时可得。

<details>
<summary>查看原文（10行）</summary>

```text
        // Buffered payloads become the response, exactly as the aggregate branch
        // does below.
        // A sign-in channel member answered. The account stays empty: its adapter
        // picked one from the vendor account pool and does not report which.
        noteSessionRoute(sessionId, {
          channel: channelTarget.channel,
          region: '',
          model: member.modelId,
          account: '',
        })
```

</details>

#### 缺口

- 同一授权任务的总成本、误判率和切换收益未测
  **影响**：不能宣称长期可节省用量或正常完成率提升
  **进一步探讨**：在单一测试账户用真实服务商用量做小规模对照

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
