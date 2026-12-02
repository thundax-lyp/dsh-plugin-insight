# DSH Connect Qoder

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[0676bd0](https://github.com/dingminhua/dsh-connect-qoder/tree/0676bd09daa974945a620d4a2f6a712b5c78daa8)

<!-- BEGIN META -->
[![GitHub ★ 111](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=111&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-qoder) [![npm 30d 14,422](https://img.shields.io/static/v1?label=npm+30d&message=14%2C422&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dmh2002/dsh-connect-qoder) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dmh2002/dsh-connect-qoder)
<!-- END META -->

> **功能**：在 DSH 按区域接入已授权 Qoder 账号和模型目录，并管理其本地状态。

> **亮点**：[Q01](#research-q01) 通过 DSH 查看区域目录及管理授权状态。

> **主要限制**：[Q02](#research-q02) 导出、后台任务和退出涉及哪些状态？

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
  - [Q01 · 模型目录和区域配置对授权使用者有何变化？](#detail-section-11)
  - [Q02 · 本地文件、导出和新自动任务有什么治理负担？](#detail-section-12)
  - [Q03 · 谁适合采用，如何判定区域隔离和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 常用 DSH 并需按授权区域管理模型。

官方客户端或手工配置每区模型。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型目录 | 选择授权来源 | 实际服务须验 |
| 本地状态 | 管理区域记录 | 导出与退出独立核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与授权模型服务 | 是 | 装配目录和调用 | 原客户端 |
| 可治理账号 | 是 | 确认区域与有效访问 | 停止接入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 核正常授权的一个区域 | 目录、真实身份及账目一致 |
| 退出 | 恢复原入口并复核各来源 | 无意外可用状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 接入 | 上游服务及模型资源 | 设置、授权和验证 | 实际费率未核 |
| 退出 | 本地、上游及导出 | 核状态和权限 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录 | 已实现区域化登记 | 实际可用率 |
| 治理 | 部分释放与本地清理 | 真实隔离 |

> **思考**：[Q02](#research-q02) 导出、后台任务和退出涉及哪些状态？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 通过 DSH 查看区域目录及管理授权状态。

按地区隔离、数据持久化及后台治理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 导出、后台任务和退出涉及哪些状态？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先观察已有授权主路径。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实服务、账目和退出未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/account-pool.ts、src/accounts.ts、src/bin.ts、src/index.ts、src/web-status.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，限正常授权和防护。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[dingminhua/dsh-connect-qoder](https://github.com/dingminhua/dsh-connect-qoder)
- **版本号**：1.27.1（[固定提交 0676bd0](https://github.com/dingminhua/dsh-connect-qoder/tree/0676bd09daa974945a620d4a2f6a712b5c78daa8)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 统一目录可减少跨区配置重复。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 23 | 10519 | — | — | 194925 |
| .tsx | source | 15 | 7451 | 4820 | 2483 | — |
| .mjs | source | 6 | 825 | 540 | 208 | — |
| .ts | source | 52 | 20863 | 10411 | 9425 | — |
| .ts | test | 46 | 17088 | 12293 | 3369 | — |
| .tsx | test | 23 | 9514 | 6974 | 1887 | — |
| .ts | example | 1 | 243 | 168 | 55 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-qoder/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式旧稿 a5a58238473b71c181943edb60fb317dc1448201 Q01–Q05 与固定 0676bd09daa974945a620d4a2f6a712b5c78daa8，保留区域、账户和退出边界，核对新增自动任务。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型目录和区域配置对授权使用者有何变化？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

DSH 中可按区域管理已获授权的 Qoder 模型。目录查询先确认来源和区域启用，再呈现模型的能力元数据；发现异常可表现为空。这说明宿主发现与实际服务方授权是独立条件。计量接口声明存在上游倍率字段。本次证据未跟到最终账目映射，目录条目和答复都不能确认最终计费。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:78-90](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/package.json#L78-L90)

固定 DSH bundle 和 client

<details>
<summary>查看原文（13行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings-plugins",
        "@deepseek-ai/dsh-client-locale"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:10-12](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/cordis.patch.yml#L10-L12)

装配 Qoder 根包

```text
- insert:
    - id: dsh-connect-qoder
      name: '@dmh2002/dsh-connect-qoder'
```

**依据 3 · 源码核查**：[src/index.ts:2607-2626](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/index.ts#L2607-L2626)

区域模型发现开关与错误返回

<details>
<summary>查看原文（20行）</summary>

```text
        syncRegionRegistration(config)

        ctx.llm.registerModelDiscovery(settingsNs, async (request, signal) => {
          const region = regionOfProvider(request.provider ?? '')
          if (region === undefined) return []
          if (!regionEnabled(config, region)) return []
          try {
            const models = await discoverModels(region, signal)
            const saved = new Set(enabledModelKeysOf(config, region))
            return deriveCatalog(models, saved.size > 0 ? saved : initialEnabledKeys(models)).map(model => ({
              id: model.key,
              name: modelDisplayName(model),
              contextWindow: model.contextWindow,
              maxTokens: model.maxOutputTokens,
              inputModalities: model.supportsImages ? ['text', 'image'] : ['text'],
            }))
          } catch {
            return []
          }
        })
```

</details>

**依据 4 · 源码核查**：[src/account-pool.ts:461-475](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/account-pool.ts#L461-L475)

模型计量字段来源标注

<details>
<summary>查看原文（15行）</summary>

```text
export interface QoderPoolModel {
  id: string
  name: string
  /** Present ONLY when the Host states a multiplier (folded from is_free). */
  creditMultiplier?: number
  /** Model context window, used to prefer the biggest free model. */
  contextWindow: number
  /**
   * 活动规则（issue #41）：只给目标下拉**显示**活动实际价用，绝不参与
   * 「免费即 0」判据。与 `creditMultiplier` 分开走，避免把活动价折叠成免费。
   */
  promotion?: QoderPromotion
}

/** The resolved target model, and where the choice came from. */
```

</details>

#### 缺口

- 无真实区域服务与账目比对
  **影响**：目录及账单可信度待验
  **进一步探讨**：使用获授权的账号核同一模型及实际计量

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地文件、导出和新自动任务有什么治理负担？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

本地库仍为具文件权限限制的 JSON，导出与只展示预览状态属于不同敏感程度。按声明地区导入不能证明远端已验证该账户的地区。新后台功能按区域选择启用，源码配置未启用时无对应定时操作；启用后可能改变上游账户状态，停用或卸载取消定时器并不撤销已发生的远端活动。试用主模型入口时应把自动任务成本与权限另验。 当前批次返回后会折算结果并先写内存、再持久化。处理异常时记录失败；停用时清除的是后续定时器，这条路径没有回滚已派发工作或移除此批次记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/accounts.ts:260-269](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/accounts.ts#L260-L269)

本地授权数据锁与原子写

<details>
<summary>查看原文（10行）</summary>

```text
    await withFileLock(path, async () => {
      const accounts = edit(await this.vaultAccounts())
      const document: VaultDocument = { version: VAULT_FORMAT_VERSION, accounts }
      await writeFileAtomic(path, `${JSON.stringify(document, null, 2)}\n`, {
        mode: 0o600,
        dirMode: 0o700,
      })
    })
  }
}
```

</details>

**依据 2 · 源码核查**：[src/web-status.ts:809-824](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/web-status.ts#L809-L824)

区别导出、预览、导入

<details>
<summary>查看原文（16行）</summary>

```text

    if (action === 'export') {
      const answer = await transfer.exportAccounts(region)
      return json(res, 200, answer)
    }
    if (action === 'preview') {
      const text = typeof parsed.text === 'string' ? parsed.text : ''
      const answer = await transfer.previewImport(region, text)
      return json(res, 200, answer)
    }
    // import
    const text = typeof parsed.text === 'string' ? parsed.text : ''
    const indexes = Array.isArray(parsed.indexes)
      ? (parsed.indexes as unknown[]).filter((i): i is number => typeof i === 'number' && Number.isFinite(i))
      : []
    const answer = await transfer.importAccounts(region, text, indexes)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1997-2001](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/index.ts#L1997-L2001)

自动任务按区域明示启用

```text
  /** 用户是否要求这个区域自己签到。 */
  function autoCheckinEnabled(region: QoderRegion): boolean {
    if (!autoCheckinRegions().includes(region)) return false
    return poolPreferencesOf(config, region).autoCheckin === true
  }
```

**依据 4 · 源码核查**：[src/index.ts:2081-2105](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/index.ts#L2081-L2105)

定时启动、关闭和释放

<details>
<summary>查看原文（25行）</summary>

```text
   */
  function syncAutoCheckin(): void {
    for (const region of autoCheckinRegions()) {
      if (autoCheckinEnabled(region)) {
        if (autoCheckinTimers[region] === undefined) scheduleAutoCheckin(region, 0)
        continue
      }
      const timer = autoCheckinTimers[region]
      if (timer !== undefined) {
        clearTimeout(timer)
        delete autoCheckinTimers[region]
      }
    }
  }

  /** 撤掉所有定时器；卸载时调用。 */
  function stopAutoCheckin(): void {
    for (const region of autoCheckinRegions()) {
      const timer = autoCheckinTimers[region]
      if (timer !== undefined) clearTimeout(timer)
      delete autoCheckinTimers[region]
    }
  }

  syncAutoCheckin()
```

</details>

**依据 5 · 源码核查**：[src/index.ts:2043-2061](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/index.ts#L2043-L2061)

批次返回、状态更新、写盘及异常

<details>
<summary>查看原文（19行）</summary>

```text
      const rows = await runCheckinBatch(region, targets)
      // 分母 = 这一拍的面 + 这一窗已经落定的那些：即使中途改过成员资格，这才是
      // 「N / M」诚实的那个 M。
      const folded = foldAttempt(state, rows, nowMs, targets.length + state.doneAccountIds.length)
      autoCheckinState[region] = folded
      await writeAutoCheckinState(region, folded)
      // 折完之后重新算一遍窗口：这一拍很可能刚刚拿到上游的 `endAt`，而那个时刻
      // 比开拍前按边界算出来的准得多 —— 用它决定下一次醒来是什么时候。
      const after = checkinWindowNow(region, Date.now())
      const pending = pendingTargets(await checkinTargetsOf(region), folded).length
      const delay = nextDelayMs(folded, pending) ?? idleDelayMs(after, Date.now())
      scheduleAutoCheckin(region, delay)
    } catch (error: unknown) {
      // 这里抛出来的是**我们自己的**问题（读文件、枚举池子），不是上游的。记一笔，
      // 然后按慢时钟重新挂上，别让一拍坏掉就把这个功能停到明天。
      log(`auto check-in tick failed (${region}): ${String((error as Error)?.message ?? error)}`)
      scheduleAutoCheckin(region, AUTO_CHECKIN_IDLE_MS)
    } finally {
      autoCheckinRunning[region] = false
```

</details>

#### 缺口

- 无文件 ACL、后台任务或数据恢复实测
  **影响**：无法估计运行中变化、实际计量和适用服务条款
  **进一步探讨**：只对照正常授权、默认关闭的测试环境及清理

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁适合采用，如何判定区域隔离和退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

拥有可治理授权且确实需要管理多个区域的人可先观察统一目录。相较分开维护客户端，插件在 DSH 按区域登记并可撤回。CLI 退出仅处理本区 vault 和测量记录，其他配置来源、导出副本和上游权限仍需核。错区、账目不能审计或退出后仍可见时及时停用并恢复原客户端。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2607-2626](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/index.ts#L2607-L2626)

区域模型发现开关与错误返回

<details>
<summary>查看原文（20行）</summary>

```text
        syncRegionRegistration(config)

        ctx.llm.registerModelDiscovery(settingsNs, async (request, signal) => {
          const region = regionOfProvider(request.provider ?? '')
          if (region === undefined) return []
          if (!regionEnabled(config, region)) return []
          try {
            const models = await discoverModels(region, signal)
            const saved = new Set(enabledModelKeysOf(config, region))
            return deriveCatalog(models, saved.size > 0 ? saved : initialEnabledKeys(models)).map(model => ({
              id: model.key,
              name: modelDisplayName(model),
              contextWindow: model.contextWindow,
              maxTokens: model.maxOutputTokens,
              inputModalities: model.supportsImages ? ['text', 'image'] : ['text'],
            }))
          } catch {
            return []
          }
        })
```

</details>

**依据 2 · 源码核查**：[src/web-status.ts:809-824](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/web-status.ts#L809-L824)

区别导出、预览、导入

<details>
<summary>查看原文（16行）</summary>

```text

    if (action === 'export') {
      const answer = await transfer.exportAccounts(region)
      return json(res, 200, answer)
    }
    if (action === 'preview') {
      const text = typeof parsed.text === 'string' ? parsed.text : ''
      const answer = await transfer.previewImport(region, text)
      return json(res, 200, answer)
    }
    // import
    const text = typeof parsed.text === 'string' ? parsed.text : ''
    const indexes = Array.isArray(parsed.indexes)
      ? (parsed.indexes as unknown[]).filter((i): i is number => typeof i === 'number' && Number.isFinite(i))
      : []
    const answer = await transfer.importAccounts(region, text, indexes)
```

</details>

**依据 3 · 源码核查**：[src/bin.ts:234-245](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/bin.ts#L234-L245)

退出只清本区两种本地状态

<details>
<summary>查看原文（12行）</summary>

```text
async function logout(): Promise<void> {
  const regions = regionArg()
  const cleared: string[] = []
  for (const region of regions) {
    for (const path of [qoderAccountsPath(region), qoderPoolStorePath(region)]) {
      try {
        await rm(path, { force: true })
        cleared.push(path)
      } catch {
        // 已删除或不可达：继续。
      }
    }
```

</details>

**依据 4 · 源码核查**：[src/index.ts:2532-2549](https://github.com/dingminhua/dsh-connect-qoder/blob/0676bd09daa974945a620d4a2f6a712b5c78daa8/src/index.ts#L2532-L2549)

释放 shim 及宿主心跳

<details>
<summary>查看原文（18行）</summary>

```text
  // 析构：关闭 shims + 清心跳（副作用一次执行）。
  let disposed = false
  ctx.effect(() => () => {
    if (disposed) return
    disposed = true
    stopped = true
    for (const region of QODER_REGIONS) void stacks[region].shim.close()
    void clearHostHeartbeat()
  })

  // -------------------------------------------------------------------------
  // 每区域 shim 就绪后注册 provider
  // -------------------------------------------------------------------------

  void Promise.all(QODER_REGIONS.map(region => stacks[region].shim.ready))
    .then(async () => {
      if (stopped) return

```

</details>

#### 缺口

- 无配置联动、账目和退出验收
  **影响**：不能把可用性外推到共享环境
  **进一步探讨**：隔离配置中分别核目录、来源和关闭后状态

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
