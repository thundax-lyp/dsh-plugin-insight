# DSH Connect WorkBuddy

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[320a25e](https://github.com/dingminhua/dsh-connect-workbuddy/tree/320a25ea4ed96e4f041dab52ac8741223a577197)

<!-- BEGIN META -->
[![GitHub ★ 2,851](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C851&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-workbuddy) [![npm 30d 188,497](https://img.shields.io/static/v1?label=npm+30d&message=188%2C497&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy)
<!-- END META -->

> **功能**：提供 WorkBuddy 模型适配和账户积分显示。

> **亮点**：会话内保留上报的积分，方便把部分费用变化对应到具体轮次。[Q01](#research-q01)

> **主要限制**：辅助调用不在此列，零值提示还可能先于部分缺报说明显示。[Q02](#research-q02)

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
  - [Q01 · 读数来自哪里？](#detail-section-11)
  - [Q02 · 哪些费用会漏掉？](#detail-section-12)
  - [Q03 · 能否用于预算？](#detail-section-13)
  - [Q04 · 怎样减少误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：审核既有对话费用时，需要区分单轮读数和账户总额。[Q01](#research-q01)

上游账单能确认结算，单独看余额难以对应消息。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 积分提示 | 回看单轮成本 | 不代表账户总额 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^22.19.0 或 ≥24 与 DSH ≥0.1.7-rc.1 且 <0.4.0-0 | 必需 | 加载 | 兼容未知 |
| 已有授权与账单 | 核账必需 | 独立比对 | 停止核账 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 负责人确认授权 | 只用既有记录 |
| 核对 | 比较轮次和上游金额 | 区分缺报 |
| 退出 | 发现差异停止采信 | 以上游明细为准 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 账单记录 | 审批 | 成本未知 |
| 持续使用 | 模型积分 | 逐轮核对 | 现金换算未知 |
| 失败恢复 | 对账资源 | 查漏项 | 工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 积分 | 上报后按轮聚合 | 全量结算金额 |

> **思考**：辅助调用不在此列，零值提示还可能先于部分缺报说明显示。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：会话内保留上报的积分，方便把部分费用变化对应到具体轮次。[Q01](#research-q01)

延迟发出用量可等待结算信息，但无法补齐未上报请求。

<a id="detail-section-5"></a>

### 1.4 主要限制

辅助调用不在此列，零值提示还可能先于部分缺报说明显示。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只观察已有授权记录，缺凭据或账单时停止判断。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对读数处理，未验证实际计费。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/adapter.ts、src/shim.ts、src/turn-credit-capture.ts、src/client/index.tsx、src/client/WorkBuddyTurnCredits.tsx、package.json、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未访问账户或发起计费调用。
- 下一步：用既有脱敏账单比较误读率。

**分析版本**

- **仓库**：[dingminhua/dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy)
- **版本号**：5.43.1（[固定提交 320a25e](https://github.com/dingminhua/dsh-connect-workbuddy/tree/320a25ea4ed96e4f041dab52ac8741223a577197)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把未覆盖类型与缺报数并列，检验读者是否更少误判。[Q04](#research-q04)

用既有脱敏账单比较误读率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 90 | 28326 | — | — | 636237 |
| .mjs | source | 24 | 5817 | 4115 | 1311 | — |
| .cjs | source | 1 | 140 | 95 | 34 | — |
| .ts | source | 117 | 68614 | 31979 | 33905 | — |
| .tsx | source | 20 | 15382 | 8432 | 6649 | — |
| .ts | test | 257 | 72838 | 50742 | 16484 | — |
| .tsx | test | 58 | 15987 | 10347 | 4551 | — |
| .mjs | example | 1 | 15 | 14 | 0 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-23），可前往 [GitHub Issues](https://github.com/dingminhua/dsh-connect-workbuddy/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：评估能否用每轮积分显示复核现有 WorkBuddy 账单。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 读数来自哪里？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

有权限查阅既有 WorkBuddy 账单的维护者需要把费用变化归到具体对话。相比只看账户余额，两区适配器所在的插件增加普通聊天流的积分记录。服务接收用量后在有积分字段时通知采集器，采集器按请求累加有效读数，等流结束再把结果附在此前收到的用量中，缺报时写入空值。客户端把信息呈现在会话页脚。这提供了候选归因，只有与上游同一时段明细相符才可用于复核。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-6](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/cordis.patch.yml#L5-L6)

根挂载。

```text
    - id: dsh-connect-workbuddy
      name: dsh-connect-workbuddy
```

**依据 2 · 源码核查**：[src/index.ts:6523-6526](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/index.ts#L6523-L6526)

注册模型。

```text
          releaseAdapterCn = registration.cn.adapter = ctx.llm.registerAdapter([WORKBUDDY_PROVIDER], adapters.cn.adapter)
          releaseAdapterGlobal = registration.global.adapter = ctx.llm.registerAdapter([WORKBUDDY_GLOBAL_PROVIDER], adapters.global.adapter)
          releaseDirectory = registration.cn.directory = ctx.llm.registerConfigurableProviders([
            {
```

**依据 3 · 源码核查**：[src/adapter.ts:1748-1761](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/adapter.ts#L1748-L1761)

包装流。

<details>
<summary>查看原文（14行）</summary>

```text
        this.withCredits(options, pinned => call.stream(pinned)),
    }
  }

  override stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    return this.withCredits(options, pinned => super.stream(pinned))
  }

  private withCredits(options: GenerateOptions, stream: (options: GenerateOptions) => AsyncIterable<StreamChunk>): AsyncIterable<StreamChunk> {
    const pinned = this.pinEffort(options)
    // Auxiliary calls and callers without a chat session have no turn footer.
    return options.sessionId === undefined || options.purpose !== undefined
      ? stream(pinned)
      : captureWorkBuddyCredits(() => stream(pinned))
```

</details>

**依据 4 · 源码核查**：[src/shim.ts:886-892](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/shim.ts#L886-L892)

消费积分字段。

```text
    if ((this.usageReported || this.onUsage === undefined) && (this.creditReported || this.onCredit === undefined)) return
    const usage = usageOfChunk(chunk)
    if (usage === undefined) return
    if (!this.creditReported && this.onCredit !== undefined && usage.credit !== undefined) {
      this.creditReported = true
      this.onCredit(usage.credit)
    }
```

**依据 5 · 源码核查**：[src/shim.ts:2772-2773](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/shim.ts#L2772-L2773)

关联采集器。

```text
    const onCredit = creditRequest === undefined ? undefined : (credit: number) => recordWorkBuddyCredit(creditRequest, credit)
    const writer = new RecoveryStream(res, gate, logger, notice, onUpstreamUsage, onStreamSummary, onCredit)
```

**依据 6 · 源码核查**：[src/turn-credit-capture.ts:22-27](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/turn-credit-capture.ts#L22-L27)

有效性判断。

```text
export function recordWorkBuddyCredit(id: string | string[] | undefined, credit: number): void {
  const capture = typeof id === 'string' ? pending.get(id) : undefined
  if (capture === undefined || !Number.isFinite(credit) || credit < 0) return
  const total = (capture.credits ?? 0) + credit
  if (Number.isFinite(total)) capture.credits = total
}
```

**依据 7 · 源码核查**：[src/turn-credit-capture.ts:43-55](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/turn-credit-capture.ts#L43-L55)

延迟输出用量。

<details>
<summary>查看原文（13行）</summary>

```text
    for (;;) {
      const result = await current.run(capture, () => iterator.next())
      done = result.done === true
      if (done || result.value.type === 'finish') {
        if (usage !== undefined) {
          const accountedUsage = { ...usage.usage, workbuddyCredits: capture.credits ?? null }
          yield { ...usage, usage: accountedUsage }
          usage = undefined
        }
        if (done) break
      }
      if (result.value.type === 'usage') usage = result.value
      else yield result.value
```

</details>

**依据 8 · 源码核查**：[src/client/index.tsx:932-938](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/client/index.tsx#L932-L938)

挂载视图。

```text
      }).register({
        name: 'conversation.chat.assistant-actions',
        id: 'dsh-connect-workbuddy-turn-credits',
        order: 35,
        locale: namespace,
        inject: () => ({ t }),
      }, WorkBuddyTurnCredits))
```

#### 缺口

- 没有独立账单逐笔对照。
  **影响**：不能承诺精确计费。
  **进一步探讨**：由授权方用已有脱敏结算记录按时间和会话核查。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些费用会漏掉？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

没有会话或带辅助目的的流不进入这个包装。未得到用量块时不会凭空产生读数，异常退出也会清理关联。网页按轮次聚合助手节点，对重复消息编号去重。字段缺失直接略过，空值和中断可造成不完整标记。显示时无金额就不画标签，金额为零则先返回零值文案，可能遮住同轮存在的不完整标志。因此空白、明确零值与全账单无扣费是三种不同判断。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.ts:1756-1762](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/adapter.ts#L1756-L1762)

辅助调用边界。

```text
  private withCredits(options: GenerateOptions, stream: (options: GenerateOptions) => AsyncIterable<StreamChunk>): AsyncIterable<StreamChunk> {
    const pinned = this.pinEffort(options)
    // Auxiliary calls and callers without a chat session have no turn footer.
    return options.sessionId === undefined || options.purpose !== undefined
      ? stream(pinned)
      : captureWorkBuddyCredits(() => stream(pinned))
  }
```

**依据 2 · 源码核查**：[src/turn-credit-capture.ts:46-59](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/turn-credit-capture.ts#L46-L59)

输出条件和清理。

<details>
<summary>查看原文（14行）</summary>

```text
      if (done || result.value.type === 'finish') {
        if (usage !== undefined) {
          const accountedUsage = { ...usage.usage, workbuddyCredits: capture.credits ?? null }
          yield { ...usage, usage: accountedUsage }
          usage = undefined
        }
        if (done) break
      }
      if (result.value.type === 'usage') usage = result.value
      else yield result.value
    }
  } finally {
    pending.delete(capture.id)
    if (!done) await current.run(capture, () => iterator.return?.())
```

</details>

**依据 3 · 源码核查**：[src/client/WorkBuddyTurnCredits.tsx:33-52](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/client/WorkBuddyTurnCredits.tsx#L33-L52)

聚合及中断。

<details>
<summary>查看原文（20行）</summary>

```text
      if (kind !== 'assistant' || typeof turn !== 'number') continue
      let credits = turns.get(turn)
      if (credits === undefined) {
        credits = { incomplete: false }
        turns.set(turn, credits)
      }
      if (typeof messageId === 'string') {
        if (index.has(messageId)) continue
        index.set(messageId, credits)
      }
      const amount = usage?.workbuddyCredits
      if (amount === undefined) continue
      if (typeof amount === 'number' && Number.isFinite(amount) && amount >= 0) {
        const total = (credits.amount ?? 0) + amount
        if (Number.isFinite(total)) credits.amount = total
        else credits.incomplete = true
      } else {
        credits.incomplete = true
      }
      if (interrupted === true) credits.incomplete = true
```

</details>

**依据 4 · 源码核查**：[src/client/WorkBuddyTurnCredits.tsx:70-80](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/client/WorkBuddyTurnCredits.tsx#L70-L80)

零值先于部分提示。

<details>
<summary>查看原文（11行）</summary>

```text
function TurnCreditReading({ messageId, useChat, t }: FooterProps & Required<Pick<FooterProps, 'useChat'>>) {
  const label = useChat(snapshot => {
    const nodes = snapshot.legacy?.nodes
    if (nodes === undefined) return undefined
    const credits = turnCreditsForMessage(nodes, messageId)
    if (credits?.amount === undefined) return undefined
    if (credits.amount === 0) return t('row.footerCreditsZeroReported')
    const amount = credits.amount > 0 && credits.amount < 0.001 ? '<0.001' : creditFormat.format(credits.amount)
    return t(credits.incomplete ? 'row.footerCreditsPartial' : 'row.footerCredits', { amount })
  })
  return label === undefined ? null : <span className="dsm-workbuddy-turn-footer-credits">{label}</span>
```

</details>

#### 缺口

- 零值与缺报混合的真实频率未知。
  **影响**：不可把局部读数用作额度承诺。
  **进一步探讨**：用脱敏记录对照有值、零值、空值和中断的组合。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能否用于预算？

**研究主题**：效果与总成本、依赖、兼容与流程、采用判断

#### 完整回答

仅观察现有记录，不建议为核账新增第三方连接。作者说明第三方接入有账号受限风险，正常扣费也不代表获得授权。模型调用和另行计费的媒体能力不能仅靠聊天页脚估算。管理员应先核对宿主范围和组织批准状态，保留上游账单为准；缺授权就停止，缺数据由账户负责人对账。以一轮可归因记录为单位，分别登记积分、现金换算依据和复核人工时间。批量兑换成长权益时，插件取得目标账号凭据后再次检查归属，只读来源会触发错误。普通聊天能显示积分并不能证明该账号可执行兑换。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:18-21](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/package.json#L18-L21)

宿主版本范围。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.1.7-rc.1 <0.4.0-0"
  },
```

**依据 2 · 作者声明**：[README.md:68-68](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/README.md#L68-L68)

媒体另有消费。

```text
| 生图 / 生视频 | `workbuddy_draw_image` / `workbuddy_draw_video`，默认关闭、逐区授权，**会真实扣费** | [功能特性](docs/README/02-功能特性.md) |
```

**依据 3 · 作者声明**：[README.md:122-122](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/README.md#L122-L122)

作者披露第三方接入风险。

```text
本项目**仅供个人学习和研究使用**，第三方接入存在账号或功能受限、**账号封禁**等风险；能够正常调用、正常扣费不代表获得官方授权。因使用本项目产生的后果由使用者自行承担，作者不对任何直接或间接损失负责。
```

**依据 4 · 源码核查**：[src/index.ts:6040-6056](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/index.ts#L6040-L6056)

检查兑换凭据归属

<details>
<summary>查看原文（17行）</summary>

```text
  async function runGrowthBatch(
    cap: GrowthCapability,
    region: WorkBuddyRegion,
    targets: readonly GrowthTarget[],
  ): Promise<ReturnType<typeof redeemGrowthAll>> {
    const store = stacks[region].store
    if (cap === 'growth-redeem') {
      return redeemGrowthAll(targets, {
        credentialFor: async id => {
          const credential = await store.credentialForUse(id)
          if (credential !== undefined && !isRenewableCredentialOwner(credentialOwnerOf(credential))) {
            throw new WorkBuddyReadOnlyCredentialError(credentialOwnerOf(credential) === 'desktop' ? 'desktop' : 'import')
          }
          return credential
        },
        readStreak: credential => client.fetchGrowthStreak(credential as WorkBuddyCredential),
        redeem: (credential, tier) => client.redeemGrowthTier(credential as WorkBuddyCredential, tier),
```

</details>

#### 缺口

- 缺少独立授权与兑换依据。
  **影响**：不支持给出现金成本。
  **进一步探讨**：核实组织许可和现有账单，不发起新请求。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样减少误读？

**研究主题**：新假设与验证

#### 完整回答

把本轮缺报数和未覆盖请求类型与金额并列，可能比单独显示零值更有助于识别漏算。若读者只关心已结算总额，新增字段反而会分散注意力。用同一批已经脱敏的历史账单比较两种显示下错把缺报当零的次数和每轮核对时间。若错误未降或成本过高，仍保留原账单核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/WorkBuddyTurnCredits.tsx:75-78](https://github.com/dingminhua/dsh-connect-workbuddy/blob/320a25ea4ed96e4f041dab52ac8741223a577197/src/client/WorkBuddyTurnCredits.tsx#L75-L78)

零值分支顺序。

```text
    if (credits?.amount === undefined) return undefined
    if (credits.amount === 0) return t('row.footerCreditsZeroReported')
    const amount = credits.amount > 0 && credits.amount < 0.001 ? '<0.001' : creditFormat.format(credits.amount)
    return t(credits.incomplete ? 'row.footerCreditsPartial' : 'row.footerCredits', { amount })
```

#### 缺口

- 核账改善未知。
  **影响**：不计现有贡献。
  **进一步探讨**：比较静态样例下的误判率，若没有下降则维持账单优先。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
