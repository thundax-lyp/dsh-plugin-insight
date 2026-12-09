# DSH Memory 灵枢

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[69fbc88](https://github.com/FuRongJun-1999/dsh-memory/tree/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595)

<!-- BEGIN META -->
[![GitHub ★ 784](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=784&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FuRongJun-1999/dsh-memory) [![npm 30d 28,654](https://img.shields.io/static/v1?label=npm+30d&message=28%2C654&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@furongjun1999/dsh-memory)
<!-- END META -->

> **功能**：将 DSH 会话接入认知图，支持记忆写入、主动检索与自动召回。

> **亮点**：同一认知图连接主动工具和会话自动召回。本版默认把带来源的原文证据包送回模型，并保留独立的本会话近期问答。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：检索可返回既有材料，事实是否仍有效需要独立核对。长期写入、近期窗口和跨会话共享各有访问边界，应分别验证。[Q01](#research-q01) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 哪些来源会进入图谱，关闭长期写入又会怎样？](#detail-section-11)
  - [Q02 · 原文证据包如何筛选、裁剪并进入上下文？](#detail-section-12)
  - [Q03 · 近期对话和身份怎么防止被误当成当前会话？](#detail-section-13)
  - [Q04 · 第一次写入、晋升、控制台访问和退出如何核对？](#detail-section-14)
  - [Q05 · 与手工项目笔记相比，什么情况下值得试用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多个 DSH 会话反复接手同一项目，需要复用有来源、可核对的项目事实。

人工核对项目笔记的来源和更新时间，再把适用内容带进当前会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 记忆图谱写入 | 保存可用于交接的事项 | 核对实际授权和数据根，来源须具备归属 |
| 原文召回 | 给提示装配送入证据摘录 | 受召回范围、条数和预算限制 |
| 近期会话窗口 | 提供本会话成对问答 | 与长期写入开关不同，降级全局时跳过 |
| 控制台 | 查看管理状态 | 需要 Web 服务和宿主准入 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Python 图谱后端 | 必需 | 宿主接线和读写 | 工具可能待注册或不可用 |
| 支持的会话身份 | 自动范围判断需要 | 约束默认召回 | 缺身份时不采用本会话召回 |
| 认知图凭据和数据根 | 写入需要 | 分隔并保存数据 | 只读或应停止写入 |
| Web 服务和访问准入 | 控制台需要 | 可视核对 | 回已授权工具链 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员为测试确定图谱根、权限和启动状态 | 只在干净数据根操作 |
| 核对 | 操作者写入合成事实并读回；在另一会话查来源 | 共享可见性符合预期且窗口不串 |
| 退出 | 停用相关钩子并检查已落盘数据 | 原笔记可继续，残留数据有清单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH、Python 和独立存储 | 核对权限、路径和对照事实 | 无计量 |
| 持续 | 检索与模型上下文 | 纠正旧事实，检查共享范围和备份 | 实际 token 和存储未知 |
| 失败恢复 | 旧数据及备份空间 | 追查来源，停用并回笔记 | 实际退出和恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 有来源的召回 | 有证据包、来源和不可信上下文 | 事实正确率和节时 |
| 本会话短期衔接 | 独立窗口及全局降级跳过 | 真实宿主的会话识别和成本 |
| 知识提级 | 维护链有资格判断及台账 | 人工确认质量和试用收益 |

> **思考**：检索可返回既有材料，事实是否仍有效需要独立核对。长期写入、近期窗口和跨会话共享各有访问边界，应分别验证。[Q01](#research-q01) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一认知图连接主动工具和会话自动召回。本版默认把带来源的原文证据包送回模型，并保留独立的本会话近期问答。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

宿主上下文、知识数据和近期窗口有单独入口。原文打包与展示分开，后端预算可以保全来源，前端补充不可信标记并处理失败回退。

<a id="detail-section-5"></a>

### 1.4 主要限制

检索可返回既有材料，事实是否仍有效需要独立核对。长期写入、近期窗口和跨会话共享各有访问边界，应分别验证。[Q01](#research-q01) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在独立数据根使用虚构项目事实，核对只读与写入权限、召回来源、窗口归属和退出。出现共享错位或未经确认的写入时，停用相应路径并回项目笔记。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定源码存在会话归属、默认原文证据包和独立近期窗口。真实权限、续用质量和端到端收益待同版验证。

- 已检查：作者 README、包清单、源码路径 package.json、dsh/cordis.patch.yml、tsconfig.json、src/tools.ts、src/hooks.ts、src/lib/mdcg_client.ts、md_cg/mdcos.py、src/index.ts、src/lib/console_mount.ts、src/lib/roleplay_web.ts、md_cg/sleep.py、md_cg/consolidate.py、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件的宿主挂载、图谱写入、证据包装配、近期窗口、控制台和后台维护。
- 下一步：用两个合成会话、独立数据根和人工笔记对照核对来源、回注、失效事实及回退。

**分析版本**

- **仓库**：[FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory)
- **版本号**：0.12.0（[固定提交 69fbc88](https://github.com/FuRongJun-1999/dsh-memory/tree/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

若把事实来源与过时反例一起验收，自动召回可能减少寻找和重贴。对照同一项目交接的来源正确率、人工回退和模型上下文总投入。[Q02](#research-q02) [Q05](#research-q05)

用两个合成会话、独立数据根和人工笔记对照核对来源、回注、失效事实及回退。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1812 | 220861 | — | — | 4046510 |
| .mjs | source | 4 | 433 | 367 | 61 | — |
| .ts | source | 18 | 7949 | 4933 | 2718 | — |
| .ts | test | 81 | 11569 | 8766 | 1866 | — |
| .md | test | 1 | 73 | — | — | 1065 |
| .js | source | 4 | 1002 | 934 | 69 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/FuRongJun-1999/dsh-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=61&color=737b86&logo=github)](https://github.com/FuRongJun-1999/dsh-memory/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 77](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=77&color=737b86&logo=github)](https://github.com/FuRongJun-1999/dsh-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：灵枢的 0.12.0 证据包怎样连接记忆写入、会话窗口和模型上下文？项目交接何时能获得可验收增量？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些来源会进入图谱，关闭长期写入又会怎样？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在多个 DSH 会话中反复交接项目约定的人，通常要重查笔记并手工复制。灵枢将宿主工具转成对同一认知图后端的请求，另订阅真实用户消息。消息筛选会排除中继、其他来源及不符合脱敏条件的内容，然后把文本和会话、接收时间写到认知图。会话身份缺失时标记为未分配，适用时可配置按会话标私密。去重参数用于减少重复写入。

长期知识面与运行态窗口分别受开关控制；停掉长期自动写入时，近期对话仍可能由独立窗口收集。部署如果希望完全不记录，应分别核对长期写入和窗口投递。写入成功仅说明图里留下带来源的记忆项。早期错误文字也可留在图中，是否为有效项目事实需要按原始来源人工复核。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:271-289](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/tools.ts#L271-L289)

宿主工具转发给认知图后端。

<details>
<summary>查看原文（19行）</summary>

```text
          // 判据单点在 lib/session_state.ts 的 attributeSession：只注入
          // mdcg_remember 与 cg(op=write) 两个写面；读面（视图过滤）/ op 特化语义
          // 一律不动。命中且未显式声明时返回新对象，否则原样透传。
          const forwarded = attributeSession(tool.name, args as Record<string, unknown>)
          const result = await bridge.callTool(tool.name, forwarded, exec.signal)
          if (exec.signal.aborted) throw new Error(`灵枢 ${tool.name} 已取消`)
          if (result.isError) {
            throw new Error(extractText(result.content) || `灵枢 ${tool.name} 执行失败`)
          }
          return { content: result.content } as never
        },
      })
      disposers.push(ctx.tools.register(makeDefinition(publicName, false)))
      registered.push(publicName)
      if (aliasName) {
        // 兼容别名：指向同一个 execute（makeDefinition 复用了同一份定义体），
        // 标记 deprecated；下一轮 minor 再评估是否移除。
        disposers.push(ctx.tools.register(makeDefinition(aliasName, true)))
        registered.push(aliasName)
```

</details>

**依据 2 · 源码核查**：[src/hooks.ts:1553-1578](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1553-L1578)

会话归属、可选私密、去重与长期排除。

<details>
<summary>查看原文（26行）</summary>

```text
    // 会话归属（P45）：记忆写入必须带会话身份，用来区分不同会话的记忆。
    // 空串 = 宿主未给出会话标识 → **显式标注 unassigned**（H2③：不落内核的进程级
    // 随机 sess_*，也不编造宿主会话 id——见 lib/session_state.ts 的常量注释）。
    const hostSid = sessionIdOf(session)
    const sid = hostSid ? (s5For(hostSid, '') || hostSid) : ''
    // 观测即记录（B 治本批）：注入单点在 lib/session_state.ts——工具面
    // （src/tools.ts 的写归因转发）读同一个状态；位置不动（H1 子代理闸之后）。
    if (sid) {
      noteSession(sid)
    }
    // 「有归属会话」判据单点（#730 复核）：`sid` 非空**且不等于占位哨兵**——
    // 宿主若把 `unassigned` 当 id 传进来，旧写法会「标 private + 归属=哨兵」⇒ 写丢。
    const sidOwned = !!sid && sid !== UNASSIGNED_SESSION
    const sessionTag = sidOwned ? { session: sid } : { session: UNASSIGNED_SESSION }
    // issue #730：会话记忆标 private（opt-in）——服务端 `_readable` 按 session 过滤；
    // 无归属时不加 private（private 无归属 ⇒ 仅设计者可见，等于写丢）。
    const sessionPrivacy = (opts.sessionPrivate && sidOwned) ? { sensitivity: 'private' } : {}
    // issue #677（@1）：自动记忆默认带 dedupe——超时重试幂等（#776 的服务端闸）。
    // 关掉即回逐位旧行为（同内容各写一条）；见 index.ts 的 memory.dedupe 注释。
    const dedupeWrite = (opts.dedupe === false) ? {} : { dedupe: true }
    // issue #695：**会话级排除**（opt-in）。外部桥接的控制提示与真人输入在事件形状上
    // 不可区分（同 kind=user、同带 rpcId），故按会话显式排除。**只门控知识面轨**
    // （三类 remember + 语义召回 + 逢十轮计数）；窗口写侧（windowEntry/noteRecent）
    // 照常——它是运行态、不进检索正排（见 docs/ops「自动记忆的会话级排除」）。
    const excludedSession = !!sid && Array.isArray(opts.excludeSessions)
      && isExcludedSession(sid, opts.excludeSessions)
```

</details>

**依据 3 · 源码核查**：[src/hooks.ts:1611-1649](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1611-L1649)

消息类型和中继过滤后脱敏并构造有来源的记忆写入。

<details>
<summary>查看原文（39行）</summary>

```text
    if (event.type === 'user/message' && opts.userMessage && !excludedSession) {
      // 落盘审计（issue #56）：source.kind 分布——先于两级判据记录**完整**输入分布
      // （含被滤与放行），「宿主到底给这条消息标了什么 kind」是排障第一问。
      audit.observeKind(kindOf(event.data.source))
      // issue #695 诊断面：记录 source 的**键名集合**（不含任何值）。
      // kind 只说「以什么形式提交」，键名集合才能回答「source 带哪些字段」——
      // 外部桥接经 sessions.prompt() 注入的控制提示同样走 kind="user"，
      // 靠这一维才有可核验的盘面读数（绝不记内容）。
      audit.observeSourceShape(event.data.source)
      // H1 **消息级**判据：委派/中继消息（`form: 'relay'` 语义＝「另一个 agent
      // 发给本 agent 的消息」）不写。先于 kind 判据，理由见 isRelayedMessage 注释。
      if (isRelayedMessage(event.data.source)) {
        ctx.logger.info('dsh-memory: 委派/中继消息的自动记忆被拦（H1：source.form=relay）')
        audit.filtered('relay', kindOf(event.data.source))
        return
      }
      // 只记真实用户输入（kind='user'），跳过插件注入/系统上下文
      if (event.data.source?.kind !== 'user') {
        // T4 诊断（2026-08-30）：dsh 端对话零写入排查——记录被滤事件的实际
        // source.kind（若 dsh 新版改了 kind 值，此处日志可定位）
        ctx.logger.info(`dsh-memory: user/message 事件被滤（source.kind=${event.data.source?.kind ?? 'undefined'}）`)
        audit.filtered('kind', kindOf(event.data.source))
        return
      }
      const text = extractText(event.data.content)
      if (!text) return
      const safe = sanitize(text)  // 脱敏：纯凭据消息 → null → 跳过写入
      if (safe === null) { audit.skipped('sanitized', 'user'); return }
      // issue #749：留一份最近用户文本，供 assemble 侧做查询式检索
      rememberUserText(String(sid || ''), safe)
      // issue #1005（2026-11-25）：知识面节点也带「收到时刻」——与短期窗口同口径。
      // 这个戳只说明「我们何时知道的」；要断言「他何时说的」，看原话里提到的时间。
      const _atUser = eventReceivedAt(event)
      memorize('user', 'user', (g) => g.remember(safe, {
        condition_space: condSpace('user'),
        role: 'user', tags: ['dsh', 'user'], importance: opts.importance,
        ...sessionTag, ...sessionPrivacy, ...dedupeWrite,
        ...(_atUser !== null ? { received_at: _atUser } : {}),
      }))
```

</details>

**依据 4 · 源码核查**：[src/hooks.ts:1688-1707](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1688-L1707)

窗口是另一轨，有独立的落入逻辑。

<details>
<summary>查看原文（20行）</summary>

```text
    // ── 短期窗口写侧（contextWindow）：与上方知识面写入**独立成轨** ──
    // 位置在既有分支链**之外**：不受 opts.userMessage / opts.assistantMessage
    // 门控（那两个开关管知识面；本机制由 contextWindow.enabled 管——两轨关系
    // 见文件头与 windowEntry 注释）。
    // 过滤面与知识面同源：H1 会话级（子代理整条会话）已在函数首拦回；此处经
    // windowEntry 复用同一组谓词（relay / kind），再经**同一个** sanitize 脱敏
    // ——纯凭据消息（sanitize 返回 null）同样不写（不把明文凭据引进窗口）。
    // 失败只记 warn（noteRecent），绝不冒泡进会话流。
    if (cwEnabled) {
      const entry = windowEntry(event)
      if (entry) {
        const safe = sanitize(entry.text)
        if (safe !== null) {
          // 收到时间随 meta 下发（服务端 setdefault 不覆盖调用方键）
          const _meta: Record<string, unknown> = { ...sessionTag }
          if (entry.receivedAt !== null) _meta.received_at = entry.receivedAt
          noteRecent(entry.role, safe, _meta)
        }
      }
    }
```

</details>

#### 缺口

- 未在当前宿主观测真实事件形状
  **影响**：桥接消息与人工消息在边界上的识别率未知
  **进一步探讨**：以获权的虚构材料分别核对两轨及过滤结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 原文证据包如何筛选、裁剪并进入上下文？

**研究主题**：功能与机制、工程质量与复用、贡献与相对优势

#### 完整回答

默认召回新增书架式证据包装配。提示装配从当次宿主会话取得身份，用该会话最近缓存的用户文本作为检索词。桥的 readEvidence 走同一个图谱 read，提交会话、条数及条数乘 2,000 的估计 token 预算，关闭 BM25 并排除文档。Python 在返回前裁长条目并标明摘录状态，同时生成来源日期元数据。前端最多取 20 条，优先会话桶，再用日桶；过滤不可用、不可信及拒绝类记录，其他会话只保留符合本次过滤的公开或内部知识。显示日期来自元数据，用原正文列明显来源，保留正文中的相对时间。

检索没有返回可用证据时，回到本会话时间线与兼容知识检索。最终脱敏并渲染为不可信历史上下文，再按块进行增量或占位。2,000 是后端估计的正文条目限制，模型看到的标题、来源前缀和窗口块还有额外开销。检索返回原文摘录并不证实模型正确理解日期、失效状态或指令边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks.ts:1272-1284](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1272-L1284)

装配会话来自本次宿主上下文，条数限制为 20。

<details>
<summary>查看原文（13行）</summary>

```text
    const recallLimit = Math.max(1, Math.min(20, opts.autoRecallLimit || 20))
    ctx.on('system-prompt/assemble', async (assembly, _ctx, next) => {
      try {
        // 异步取最近记忆节点（失败静默——不阻塞模型请求）
        // 会话标识只接受本次 assemble 的宿主 ctx；不得拿旧事件身份猜当前归属。
        const hostCtx = (_ctx as unknown) as { agent?: { session?: unknown } } | undefined
        const rawSid = sessionIdOf(hostCtx?.agent?.session)
        const sid = rawSid === '*' ? '' : (s5For(rawSid, '') || rawSid)
        // 会话 id 为空时，短期时间线 fail-closed；只告警一次，避免每步刷日志。
        if (!sid && !warnedEmptySid) {
          warnedEmptySid = true
          ctx.logger.warn('dsh-memory: 会话 id 为空，短期窗口可能退回全局滚动窗口（跨会话串台）；请检查 host.agent.session 或会话观测是否可用')
        }
```

</details>

**依据 2 · 源码核查**：[src/hooks.ts:1308-1337](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1308-L1337)

证据包优先及无包时的会话预览和知识回退。

<details>
<summary>查看原文（30行）</summary>

```text
          const identityOn = opts.autoRecallIdentity === true
          // #1099：缺少当前 session 时不得退回全库 timeline；工作记忆无归属即不注入。
          const query = sid ? lastUserText.get(sid) : undefined
          let evidenceText: string | undefined
          if (query && typeof graph.readEvidence === 'function') {
            try {
              const pack = await graph.readEvidence(truncateSafe(query, 200), sid, recallLimit)
              evidenceText = formatEvidencePack(pack, sid, recallLimit) || undefined
            } catch (err) {
              ctx.logger.info(`dsh-memory: 装包召回未生效（退回会话预览）: ${redactForLog(err)}`)
            }
          }
          const timelinePayload = sid && evidenceText === undefined
            ? await graph.timeline(recallLimit, { session: sid })
            : { count: 0, items: [] }
          // issue #749：**跨会话 knowledge 浮现**。
          // 病象：注入面只拉 timeline（按本会话过滤）⇒ knowledge 层永不自动浮现，跨会话等于「完全记不住」。
          // 实测 0.9.22：注入块 4/4 条 contextual、64 个 knowledge 零浮现；同一 query 显式 read 能 rank 命中
          // ⇒ 是**注入面未接线**，不是检索失效。
          // 取向：拿最近一条用户消息做一次查询式检索，且**不带 session 过滤**——不走会话过滤才可能跨会话；
          // private/secret 属会话绑定档，服务端 _readable 会挡住，故不带 session 等于「只取共享档 public/internal」。
          let knowItems: Array<Record<string, unknown>> = []
          try {
            const q749 = sid ? lastUserText.get(sid) : undefined
            if (sid && q749 && evidenceText === undefined) {
              const kr = await graph.read(q749.slice(0, 200), { k: recallLimit, layer: 'knowledge' })
              // issue #749 修复：主库形态是 `{meta, results:[{node}]}`、热层是 `{items}`，
              // 旧实现只认后者（而热层运行时从未构建）⇒ 本块恒空。归一后两条路径都能浮现。
              const unit749 = sessionUnitOf(sid)
              knowItems = normalizeReadItems(kr)
```

</details>

**依据 3 · 源码核查**：[src/lib/mdcg_client.ts:265-273](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/lib/mdcg_client.ts#L265-L273)

相同读面传入会话与估计预算。

```text
  /** 读取：按语义召回节点。 */
  read(query: string, extra: Record<string, unknown> = {}): Promise<unknown> {
    return this.cg({ op: 'read', query, ...extra })
  }

  /** DSH 自动注入：走经安全过滤的预算装包读面，不附全局近期事件。 */
  readEvidence(query: string, session: string, k: number): Promise<unknown> {
    return this.read(query, { session, k, budget_tokens: k * 2000, bm25: false, exclude_doc: true })
  }
```

**依据 4 · 源码核查**：[md_cg/mdcos.py:3982-4006](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/md_cg/mdcos.py#L3982-L4006)

后端裁剪并生成独立日期字段。

<details>
<summary>查看原文（25行）</summary>

```text
        # 辅助通路同样遵守单条上限，且扣回裁去的正文预算。
        if max_item_tokens and max_item_tokens > 0:
            for _entry in pack:
                if _entry["tokens"] <= max_item_tokens:
                    continue
                _clipped = excerpt_tokens(_entry["content"], max_item_tokens)
                _new_tokens = est_tokens(_clipped)
                used -= _entry["tokens"] - _new_tokens
                _entry.update(content=_clipped, tokens=_new_tokens, truncated=True)
        # 【2026-11-12 外测】对**终态 pack**（含主装包 / bucket_scope / slot_cards / raw_min）
        # 统一补 `created_at_date`（YYYY-MM-DD）与 `content_dated`（相对日期内联换算）。
        for _e in pack or []:
            _fm = _e.get("frontmatter") or {}
            _ts = self._entry_timestamp(_fm)
            _d = None
            if _ts is not None:
                try:
                    _d = time.strftime("%Y-%m-%d", time.localtime(_ts))
                except (TypeError, ValueError, OSError, OverflowError):
                    _d = None
            _e["created_at_date"] = _d
            try:
                _e["content_dated"] = reldate.annotate(_e.get("content") or "", _ts)
            except Exception:            # noqa: BLE001 —— 标注失败不拖崩装包，退化为原文
                _e["content_dated"] = _e.get("content")
```

</details>

**依据 5 · 源码核查**：[src/hooks.ts:1009-1034](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1009-L1034)

逐条过滤、桶优先与原文渲染。

<details>
<summary>查看原文（26行）</summary>

```text
  if (!session || session === '*' || !payload || typeof payload !== 'object') return undefined
  const pack = (payload as { pack?: unknown }).pack
  if (!Array.isArray(pack)) return undefined
  const lines: string[] = []
  const seen = new Set<string>()
  const unit = sessionUnitOf(session)
  const rank = (it: { metadata?: { bucket?: unknown } } | null): number => {
    const bucket = it?.metadata?.bucket
    return bucket === 'session' ? 0 : typeof bucket === 'string' && bucket.startsWith('day:') ? 1 : 2
  }
  for (const item of [...pack].sort((a, b) => rank(a) - rank(b))) {
    if (!item || typeof item !== 'object' || item.usable === false || item.untrusted) continue
    const fm = item.frontmatter ?? {}
    if (recallSkipItem(fm, unit) || item.state === 'REJECT' || item.state === 'BLINDSPOT') continue
    // 仅共享知识可跨会话，其他日桶记录仍须属于当前会话。
    if (fm.session !== session && (fm.layer !== 'knowledge'
      || !['public', 'internal'].includes(fm.sensitivity))) continue
    const id = typeof item.id === 'string' ? item.id : ''
    const content = typeof item.content === 'string' ? item.content.trim() : ''
    if (!id || seen.has(id) || !content) continue
    const date = item.created_at_date
    const prefix = typeof date === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(date) ? `[${date}] ` : ''
    seen.add(id)
    lines.push(`${prefix}- [${String(fm.layer ?? 'unknown')}] [来源 workspace=${String(fm.workspace ?? 'unknown')} harness=${String(fm.harness ?? 'unknown')} session=${String(fm.session ?? 'unknown')} via=${String(item.metadata?.bucket ?? 'recall')}] ${redactKeepPlaceholders(content)}`)
    if (lines.length >= limit) break
  }
```

</details>

**依据 6 · 源码核查**：[src/hooks.ts:1434-1444](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1434-L1444)

再次脱敏并做块增量和不可信边界包装。

<details>
<summary>查看原文（11行）</summary>

```text
            const recallBody = desensitize(evidenceText === undefined ? truncateSafe(text, RECALL_MAX_CHARS) : text)   // issue #762
            // issue #739：同一批记忆每轮原样重贴会诱发整段复述 => 块级去重/增量。
            const _rb = deltaBlock(prevInjected(sid, 'auto-recall'), recallBody || '', '【灵枢最近记忆】')
            if (_rb.mode !== 'stub') noteInjected(sid, 'auto-recall', recallBody || '')
            const recallOut = _rb.text
            if (recallOut) {
              assembly.contexts.push({
                name: 'lingshu:auto-recall',
                text: escapePromptBraces(renderUntrustedMemoryBlock(recallOut)),
              })
            }
```

</details>

#### 缺口

- 没有本版真实宿主上下文与答案
  **影响**：无法确认上下文实际 token 和记忆是否提升结果
  **进一步探讨**：用带出处和旧同名事实的合成会话比较对照答案及真实使用量

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 近期对话和身份怎么防止被误当成当前会话？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

旧稿的会话标识与窗口独立性仍成立。本次提示装配只用本次宿主会话的身份，不从上次事件猜。缺身份时不取主召回；近期窗口遇到后端标注为全局降级时明确跳过。默认 12 项近程窗口启用完整轮模式，前端在新到旧的结果里只选相邻助手回答与用户提问，最多形成六对。每条仍按文字预算裁剪并带归属，完整指问答成对，不能理解为全文保留。

长期知识允许部署授权内的共享层查询，另有显式可启用的身份锚点块。普通会话及共享知识应按数据根和访问范围测试，窗口过滤不能替代这层部署隔离。缺身份告警文字仍提到可能走全局统计，实际窗口遇到全局结果会拒绝注入。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks.ts:1273-1284](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1273-L1284)

身份只取当次上下文并记录缺失状态。

<details>
<summary>查看原文（12行）</summary>

```text
    ctx.on('system-prompt/assemble', async (assembly, _ctx, next) => {
      try {
        // 异步取最近记忆节点（失败静默——不阻塞模型请求）
        // 会话标识只接受本次 assemble 的宿主 ctx；不得拿旧事件身份猜当前归属。
        const hostCtx = (_ctx as unknown) as { agent?: { session?: unknown } } | undefined
        const rawSid = sessionIdOf(hostCtx?.agent?.session)
        const sid = rawSid === '*' ? '' : (s5For(rawSid, '') || rawSid)
        // 会话 id 为空时，短期时间线 fail-closed；只告警一次，避免每步刷日志。
        if (!sid && !warnedEmptySid) {
          warnedEmptySid = true
          ctx.logger.warn('dsh-memory: 会话 id 为空，短期窗口可能退回全局滚动窗口（跨会话串台）；请检查 host.agent.session 或会话观测是否可用')
        }
```

</details>

**依据 2 · 源码核查**：[src/hooks.ts:1296-1322](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1296-L1322)

缺身份时主召回不查询历史。

<details>
<summary>查看原文（27行）</summary>

```text
        if (opts.autoRecall && graph.isReady()) {
          // 会话隔离（P45）：自动召回只注入**本会话**的记忆；当前 assemble 没有明确
          // 会话标识时 fail-closed，不用旧 session/event 猜当前归属，防多会话串台。
          // 想读**所有**会话做了什么：别走自动召回（它会串台），显式调
          // `stg(op=timeline, session="*")`，返回项带 session 归属。
          // sid 已在门控外解析（提醒消费与召回共用同一份，避免两次口径漂移）。
          // 逢十轮提醒（纪律第 16 条；issue #645 修正）：计数挪到 session/event 的真实
          // 用户回合上，这里只消费一次待推文本。旧实现把 assemble 当轮次 + 段内永久重推
          // ⇒ 提醒几乎常驻、agent 反复空转归档；sid 缺失时还回落共用键 __no_sid__，
          // 并行会话互相污染频率。现改为：无 sid 不提醒；提醒只在本回合第一次 assemble 出现。
          // （提醒消费已在门控外做掉，见上；此处不再重复——重复块是 #657 修复的残留。）
          // 非永久层 → 既有「最近记忆」块；self/anchor → 独立「身份锚点」块（独立预算）。
          const identityOn = opts.autoRecallIdentity === true
          // #1099：缺少当前 session 时不得退回全库 timeline；工作记忆无归属即不注入。
          const query = sid ? lastUserText.get(sid) : undefined
          let evidenceText: string | undefined
          if (query && typeof graph.readEvidence === 'function') {
            try {
              const pack = await graph.readEvidence(truncateSafe(query, 200), sid, recallLimit)
              evidenceText = formatEvidencePack(pack, sid, recallLimit) || undefined
            } catch (err) {
              ctx.logger.info(`dsh-memory: 装包召回未生效（退回会话预览）: ${redactForLog(err)}`)
            }
          }
          const timelinePayload = sid && evidenceText === undefined
            ? await graph.timeline(recallLimit, { session: sid })
            : { count: 0, items: [] }
```

</details>

**依据 3 · 源码核查**：[src/hooks.ts:1482-1503](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1482-L1503)

默认完整轮读取及发现全局降级后省略块。

<details>
<summary>查看原文（22行）</summary>

```text
          if (cwEnabled) {
            try {
              const completeRounds = cwTurns === 12
              const win = await graph.sessionRecall(sid, completeRounds ? 13 : cwTurns,
                completeRounds ? 8000 : WINDOW_BUDGET_TOKENS)
              // issue #712：sid 交服务端**按会话取数**（真值时严格过滤）与行内归因；
              // 前端不再二次过滤（两份判据会分裂，本仓已多次栽在这上面）。
              // 2026-11-01 实测补充：服务端在**会话标识缺失**时会把 recent 段降级为
              // **全局窗口**，并在 payload.degraded 标注 'recent_global_window'
              // （md_cg/mdcos.py 的 session_recall）。本块语义是「本会话近期对话」——
              // 降级时原样注入等于用块标题误导模型（多窗口下会把其他会话/历史条目
              // 当成本会话输入；本仓 #65 同族事故的注入面残口）。fail-closed：降级时
              // 不注入本块（timeline 块不受影响），并显式留痕——宁可少注入，不错块。
              const winDegraded: unknown[] = Array.isArray((win as { degraded?: unknown })?.degraded)
                ? (win as { degraded: unknown[] }).degraded
                : []
              if (winDegraded.some((d) => String(d) === 'recent_global_window')) {
                ctx.logger.warn('dsh-memory: 会话窗口取数已降级为全局窗口（缺会话标识），'
                  + '为避免跨会话注入已跳过本会话窗口块')
              } else {
                const winText = formatSessionWindow(win, cwTurns, { session: sid, completeRounds })
                if (winText) {
```

</details>

**依据 4 · 源码核查**：[src/hooks.ts:769-790](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L769-L790)

只成对加入相邻问答，仍进行预算限制。

<details>
<summary>查看原文（22行）</summary>

```text
  let selected = items.slice(0, max)
  if (opts.completeRounds) {
    selected = []
    // 服务端返回新到旧：assistant 后紧邻 user 才是一轮。
    for (let i = 0; i + 1 < items.length && selected.length + 2 <= max; i++) {
      const answer = items[i]
      const question = items[i + 1]
      if (!answer || !question) continue
      if (answer.role !== 'assistant' || question.role !== 'user') continue
      if (![answer, question].every((it) => typeof it.text === 'string' && it.text.trim())) continue
      selected.push(answer, question)
      i++
    }
  }
  for (const it of selected) {
    // issue #354 [P1-12]：role 与 text 同受单条上限约束——只限 text 时一条超长
    // role 就能让首行突破整块预算并把后续历史全部挤出（首行 used===0 绕过了
    // 下方总预算判据）。role 截断后再判空，仍为空则回落 'user'。
    const role = truncateSafe(String(it['role'] ?? '').trim(), WINDOW_ROLE_CHARS) || 'user'   // issue #762
    const preview = String(it['text'] ?? '').replace(/\s+/g, ' ').trim()
    if (!preview) continue
    // issue #563 ①：同上——窗口块每行也**先脱敏、后截断**，否则截断残片绕过注入侧脱敏。
```

</details>

**依据 5 · 源码核查**：[src/hooks.ts:1513-1519](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1513-L1519)

近期窗口作为独立上下文处理。

```text
                  const _wb = deltaBlock(prevInjected(sid, 'window'), winSafe || '', '【本会话近期对话】')
                  if (_wb.mode !== 'stub') noteInjected(sid, 'window', winSafe || '')
                  if (_wb.text) {
                    assembly.contexts.push({
                      name: 'lingshu:session-window',
                      text: escapePromptBraces(renderUntrustedMemoryBlock(_wb.text)),
                    })
```

#### 缺口

- 未验收并行会话、全局降级及身份层同时启用
  **影响**：不能把源码支路视为真实环境数据隔离保证
  **进一步探讨**：以不同合成事实核对当前块、共享层及无身份时没有错贴

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 第一次写入、晋升、控制台访问和退出如何核对？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

DSH 挂载后配置认知图 Python 后端、数据根、租户及凭据。一部分旧包内数据会在启动前复制迁出并记录去向；使用者应检查新根及失败项目。后端未就绪时等待并有后台重试，写入凭据不可用则只读运行；配置也支持首启签发，因此隔离试用前要看实际写授权。卸载走清理函数及后端 dispose，已落盘的记忆仍需独立核对。

本次维护链让夜间归纳只形成情境候选，知识晋升仍要检查反思、独立核验、自用反馈与人工确认的字段。符合形式资格和已有热度后可变更层级路径并记演进事件。字段检查证明有阶段门槛，实际人工批准的来源和质量仍需审阅。控制台依旧是可选 Web 面。新版或兼容宿主由 webServer 负责挂载，访问时解析连接，缺认证服务或拒绝都须在请求期处理，挂载成功不等于用户获准。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:286-305](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/index.ts#L286-L305)

解析数据根和凭据及首启引导。

<details>
<summary>查看原文（20行）</summary>

```text
  /** 记忆真源解析结果（「新写入去哪」）——用户可改：env > paths.json > 配置 > 默认自身仓 data/。 */
  const resolvedRoot = mdcgRoot(config.mdcg.root)
  if (config.mdcg.enabled) {
    // ── 写入凭据解析（首启引导）：显式配置 → 密钥环 → 首启自动签发 ──
    // 为什么需要：md_cg 无令牌即降级只读 guest，自动记忆 / 转录 / 角色落图
    // **静默不落盘**——「装好了插件，但记忆永远是空的」是最难定位的失效形态。
    // 解析顺序与「自动签发不降低实际安全强度」的论证见 lib/token_store.ts 文件头。
    // legacy env 认证本就等价于「已显式授权」→ 不再签发，避免多签一枚无用令牌。
    const legacyAuth = config.env.MDCG_LEGACY_ENV_AUTH ?? process.env.MDCG_LEGACY_ENV_AUTH
    const resolution = resolveToken({
      python: config.python,
      configured: config.env.MDCG_TOKEN,
      actor: config.mdcg.actor,
      clearance: config.mdcg.clearance,
      autoIssue: !legacyAuth,
      // #224：签发/复核必须看见与 MCP 子进程**同一套** env 与租户——
      // 否则令牌记录写到 ~/.mdcg、子进程去 aux 下找（或租户不一致）⇒ rc=3 拒启。
      tenant: config.mdcg.tenant,
      env: config.env,
    })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:328-347](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/index.ts#L328-L347)

旧数据复制记录和认知图启动顺序。

<details>
<summary>查看原文（20行）</summary>

```text
    // 数据面迁出插件包（issue #18 相邻问题）：旧版把运行时数据与路径配置写在包内
    // `<pkg>/data`，pnpm 更新会连目录一起替换（实机实证：data/ 54 文件 → 0，
    // 46 条记忆节点靠人工备份回填）。首启把「旧位置仍有货」的数据**复制**到用户级
    // 数据根；必须在 mdcg.start() 之前——store 要在 Python 子进程接管前就位。
    const migrated = migrateLegacyData()
    if (migrated.ran) {
      ctx.logger.info(
        `dsh-memory: 数据面已迁出插件包（旧位置只复制未删除）：`
        + `${migrated.from} → ${migrated.to}（${migrated.copied} 项`
        + `${migrated.failed.length ? `，失败 ${migrated.failed.join(',')}` : ''}）`,
      )
    }
    mdcg.start()
    // 启动留痕：把「记忆真源在哪、由谁决定、路径是否存在」写进可审计日志，
    // 避免再次出现「以为在记忆、其实写到了别仓」的静默分裂（历史事故）。
    const dp = describeDataPaths(config.mdcg.root)
    ctx.logger.info(
      `dsh-memory: 记忆真源路径 = ${dp.mdcgRoot}（来源 ${dp.source}，`
      + `状态根=${dp.stateRoot}，dataRoot=${dp.dataRoot}，`
      + `存在=${dp.mdcgRootExists ? '是' : '否（首次写入将创建）'}，`
```

</details>

**依据 3 · 源码核查**：[src/index.ts:369-395](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/index.ts#L369-L395)

就绪处理及未获写授权时的只读分支。

<details>
<summary>查看原文（27行）</summary>

```text
    brainReady = await mdcg.waitReady()
    if (brainReady) {
      ctx.logger.info(`dsh-memory: 认知图已就绪（MDCG_ROOT=${resolvedRoot}）`)
    } else {
      ctx.logger.warn(
        `dsh-memory: 认知图未就绪（MDCG_ROOT=${resolvedRoot}），`
        + '核验按白箱纪律 fail-closed；桥将后台重连并在就绪后补注册工具。',
      )
    }
    // 写入凭据检查（fail-closed）：凭据来源已由 token_store 解析（见上）。
    // ① 显式配置 / 密钥环 / 首启自动签发 → 可写；② 都不行 → 只读 guest，必须告警。
    // 告警仍是硬要求：guest 下读 / 召回 / 时间线照常，但自动记忆、转录、
    // 角色落图**不落盘**——不吭声就是「看起来在记忆、其实没落盘」。
    const authEnv: Record<string, string | undefined> = { ...process.env, ...config.env }
    if (!cred.token && !authEnv.MDCG_LEGACY_ENV_AUTH) {
      ctx.logger.warn(
        'dsh-memory: 认知图写入凭据不可用，以只读 guest 运行——'
        + '读 / 召回 / 时间线可用，但自动记忆、转录、角色落图不会落盘。'
        + (cred.note ? `原因：${cred.note}。` : '')
        + '要打开：签发令牌 MDCG_TOKEN 经 config.env 注入（见 dsh/cordis.yml.example），'
        + '或删除密钥环后重启以重新自动签发。')
    } else if (cred.source === 'issued') {
      // 首启引导：自动签发是**改变用户可写权限**的动作，必须留痕（含关闭/吊销方式）。
      ctx.logger.info(`dsh-memory: ${cred.note}`)
    } else if (!brainReady) {
      // #224：认知图未就绪时不得打「已开启」——那会把「服务端拒启」伪装成
      // 「凭据没问题、写入已开」，与真因（透传的 python stderr）互相矛盾。
```

</details>

**依据 4 · 源码核查**：[src/index.ts:609-615](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/index.ts#L609-L615)

卸载注销及后端清理动作。

```text
  ctx.effect(() => {
    return () => {
      for (const dispose of disposers) dispose()
      mdcg?.dispose()
      capability?.dispose()
      ctx.logger.info('dsh-memory: 已卸载（工具已注销，md_cg 大脑 / 可选身体后端进程已退出）')
    }
```

**依据 5 · 源码核查**：[src/lib/console_mount.ts:30-37](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/lib/console_mount.ts#L30-L37)

请求期解析新版和兼容宿主认证上下文。

```text
export function connectionResolver(webCtx: Context, getAuthCtx: () => Context | undefined): () => unknown {
  return () => {
    const authCtx = getAuthCtx()
    if (authCtx) return authCtx.get('connection')
    // strict=false：只问「宿主是否注册过该服务」，不要求其 fiber 已就绪。
    if (webCtx.get('connection.authentication' as never, false) !== undefined) return undefined
    return webCtx.get('connection')
  }
```

**依据 6 · 源码核查**：[src/lib/console_mount.ts:52-75](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/lib/console_mount.ts#L52-L75)

Web 面与可选服务独立挂载。

<details>
<summary>查看原文（24行）</summary>

```text
export function mountConsoleWeb(
  ctx: Context,
  config: unknown,
  disposers: Disposer[],
  mdcg: unknown,
  install: WebInstaller = installConsoleWeb,
): void {
  ctx.inject(['webServer'], (webCtx: Context) => {
    let authCtx: Context | undefined
    webCtx.inject(['connection.authentication'], (innerCtx: Context) => {
      authCtx = innerCtx
      innerCtx.effect(() => () => { if (authCtx === innerCtx) authCtx = undefined }, 'dsh-memory: console auth context')
    })
    // installConsoleWeb 只用到 ctx.get(...) 与 ctx.logger：给它一个窄门面，把 get('connection')
    // 改道到 resolver；其余读取（get('webServer') / get('connection', false) 探针）照旧走 webCtx。
    const resolve = connectionResolver(webCtx, () => authCtx)
    const routed = {
      get: (name: string, strict?: boolean) => (
        name === 'connection' && strict !== false ? resolve() : webCtx.get(name as never, strict)
      ),
      get logger() { return webCtx.logger },
    }
    install(routed, config, disposers, mdcg)
  })
```

</details>

**依据 7 · 源码核查**：[src/lib/roleplay_web.ts:764-785](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/lib/roleplay_web.ts#L764-L785)

同源角色网页在缺认证或拒绝时的响应。

<details>
<summary>查看原文（22行）</summary>

```text
        const admitHost = async (req, res) => {
            const conn = getHostConnection();
            const mustAdmit = requireHostConnection || Boolean(conn) || hasHostConnectionService();
            if (!mustAdmit)
                return { subject: null };
            if (!conn || typeof conn.admit !== 'function') {
                denyJson(res, 503, 'host_auth_unavailable');
                return false;
            }
            let admission;
            try {
                admission = await conn.admit(req);
            }
            catch {
                denyJson(res, 503, 'host_auth_error');
                return false;
            }
            if (!admission || typeof admission !== 'object' || 'rejection' in admission) {
                const rawCode = admission && typeof admission === 'object' ? admission.rejection : 403;
                const code = (typeof rawCode === 'number' && rawCode >= 400 && rawCode < 600) ? rawCode : 403;
                denyJson(res, code, code === 401 ? 'host_unauthenticated' : 'host_admission_rejected');
                return false;
```

</details>

**依据 8 · 源码核查**：[md_cg/sleep.py:1498-1510](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/md_cg/sleep.py#L1498-L1510)

夜间归纳和正式提级先后执行。

<details>
<summary>查看原文（13行）</summary>

```text
    try:
        # #1106：归纳只可写入 contextual 候选；正式 knowledge 的 promote 内部
        # 逐项要求反思、独立验证、AI 自用反馈和人工确认，未完成者 fail-closed。
        r2 = _cd.induce_memories(cg, apply=True)
        out["induce"] = {"written": r2.get("written"),
                         "clusters": r2.get("clusters"),
                         "note": r2.get("note")}
        # 热度与重要度只作候选排序；资格链由 promote 的统一闸门裁决。
        r3 = _cd.promote_memories(sh_root, apply=True)
        out["promote"] = {"written": r3.get("written"),
                          "promoted": (r3.get("promoted") or [])[:8],
                          "targeted": r3.get("targeted"),
                          "note": r3.get("note")}
```

</details>

**依据 9 · 源码核查**：[md_cg/consolidate.py:1056-1067](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/md_cg/consolidate.py#L1056-L1067)

知识层四项资格。

<details>
<summary>查看原文（12行）</summary>

```text
def _knowledge_qualification(fm):
    """知识层四项资格链：反思、独立验证、AI 自用反馈、人类确认缺一不可。"""
    if not isinstance(fm, dict):
        return False, "missing_frontmatter"
    checks = {
        "reflection": fm.get("reflection_verified") is True or bool(fm.get("reflection_id")),
        "independent_verification": fm.get("independent_verified") is True,
        "ai_use_feedback": fm.get("ai_use_feedback") is True,
        "human_confirmation": fm.get("human_confirmed") is True,
    }
    missing = [name for name, ok in checks.items() if not ok]
    return not missing, ",".join(missing)
```

</details>

**依据 10 · 源码核查**：[md_cg/consolidate.py:1101-1116](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/md_cg/consolidate.py#L1101-L1116)

知识资格、条件及命中热度实际决定能否晋升。

<details>
<summary>查看原文（16行）</summary>

```text
        imp = float(fm.get("importance") or e.get("importance") or 0.0)
        complete = all(_has_ccg_line(content, f) for f in CCG_REQUIRED)
        qualified, missing_qualification = _knowledge_qualification(fm)
        if target_layer == "knowledge" and not qualified:
            rep["skipped_unqualified"] = rep.get("skipped_unqualified", 0) + 1
            if len(rep["samples"]) < 8:
                rep["samples"].append({"id": nid, "qualification_missing": missing_qualification})
            continue
        if require_conditions and not complete:
            rep["skipped_incomplete"] += 1  # 六要素不全 → 不可判定，不升格
            continue
        hot = hits >= int(min_merge)
        if not hot and imp < float(min_importance):
            rep["skipped_not_hot"] += 1
            continue
        rep["targeted"] += 1
```

</details>

#### 缺口

- 没有实际迁移、授权或回收记录
  **影响**：无法确认目标环境的写状态、维护资格和卸载时间
  **进一步探讨**：仅用独立数据根核对权限、节点、日志及恢复备份

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 与手工项目笔记相比，什么情况下值得试用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合已经在 DSH 中频繁跨会话交接项目事实的操作者。手工办法容易控制来源及更新时间，但每次需要主动寻找和重贴；插件可以在项目事实合规写入后按查询带着来源送入装配上下文。首次需要建立可销毁的数据根，核对是否支持 Python、图谱及宿主，长期要处理权限、遗留旧事实、共享层和备份。召回包装和近期窗口会扩大候选上下文，源码预算无法换算真实模型费用。作者说明新默认召回未等同于其评测端到端得分。

可以建两条会话，分别放可公开复用的项目决定和只属于另一会话的反例。对照手工复制与自动召回是否能指出当前事实、出处和日期，记录人工更正、上下文成本和回退步数。若出现不明写入、事实归属错误或使用过期信息，应关掉相关注入或停止测试，并回到受控项目笔记。待真实回执能稳定守住边界，再评估是否值得扩大。

#### 证据与依据

**依据 1 · 源码核查**：[src/hooks.ts:1019-1034](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1019-L1034)

证据包回注保留来源且受过滤。

<details>
<summary>查看原文（16行）</summary>

```text
  for (const item of [...pack].sort((a, b) => rank(a) - rank(b))) {
    if (!item || typeof item !== 'object' || item.usable === false || item.untrusted) continue
    const fm = item.frontmatter ?? {}
    if (recallSkipItem(fm, unit) || item.state === 'REJECT' || item.state === 'BLINDSPOT') continue
    // 仅共享知识可跨会话，其他日桶记录仍须属于当前会话。
    if (fm.session !== session && (fm.layer !== 'knowledge'
      || !['public', 'internal'].includes(fm.sensitivity))) continue
    const id = typeof item.id === 'string' ? item.id : ''
    const content = typeof item.content === 'string' ? item.content.trim() : ''
    if (!id || seen.has(id) || !content) continue
    const date = item.created_at_date
    const prefix = typeof date === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(date) ? `[${date}] ` : ''
    seen.add(id)
    lines.push(`${prefix}- [${String(fm.layer ?? 'unknown')}] [来源 workspace=${String(fm.workspace ?? 'unknown')} harness=${String(fm.harness ?? 'unknown')} session=${String(fm.session ?? 'unknown')} via=${String(item.metadata?.bucket ?? 'recall')}] ${redactKeepPlaceholders(content)}`)
    if (lines.length >= limit) break
  }
```

</details>

**依据 2 · 源码核查**：[src/hooks.ts:1434-1444](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/hooks.ts#L1434-L1444)

证据进入模型上下文并可能采用增量。

<details>
<summary>查看原文（11行）</summary>

```text
            const recallBody = desensitize(evidenceText === undefined ? truncateSafe(text, RECALL_MAX_CHARS) : text)   // issue #762
            // issue #739：同一批记忆每轮原样重贴会诱发整段复述 => 块级去重/增量。
            const _rb = deltaBlock(prevInjected(sid, 'auto-recall'), recallBody || '', '【灵枢最近记忆】')
            if (_rb.mode !== 'stub') noteInjected(sid, 'auto-recall', recallBody || '')
            const recallOut = _rb.text
            if (recallOut) {
              assembly.contexts.push({
                name: 'lingshu:auto-recall',
                text: escapePromptBraces(renderUntrustedMemoryBlock(recallOut)),
              })
            }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:378-395](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/src/index.ts#L378-L395)

写与只读取决于凭据和实际就绪。

<details>
<summary>查看原文（18行）</summary>

```text
    // 写入凭据检查（fail-closed）：凭据来源已由 token_store 解析（见上）。
    // ① 显式配置 / 密钥环 / 首启自动签发 → 可写；② 都不行 → 只读 guest，必须告警。
    // 告警仍是硬要求：guest 下读 / 召回 / 时间线照常，但自动记忆、转录、
    // 角色落图**不落盘**——不吭声就是「看起来在记忆、其实没落盘」。
    const authEnv: Record<string, string | undefined> = { ...process.env, ...config.env }
    if (!cred.token && !authEnv.MDCG_LEGACY_ENV_AUTH) {
      ctx.logger.warn(
        'dsh-memory: 认知图写入凭据不可用，以只读 guest 运行——'
        + '读 / 召回 / 时间线可用，但自动记忆、转录、角色落图不会落盘。'
        + (cred.note ? `原因：${cred.note}。` : '')
        + '要打开：签发令牌 MDCG_TOKEN 经 config.env 注入（见 dsh/cordis.yml.example），'
        + '或删除密钥环后重启以重新自动签发。')
    } else if (cred.source === 'issued') {
      // 首启引导：自动签发是**改变用户可写权限**的动作，必须留痕（含关闭/吊销方式）。
      ctx.logger.info(`dsh-memory: ${cred.note}`)
    } else if (!brainReady) {
      // #224：认知图未就绪时不得打「已开启」——那会把「服务端拒启」伪装成
      // 「凭据没问题、写入已开」，与真因（透传的 python stderr）互相矛盾。
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:11-17](https://github.com/FuRongJun-1999/dsh-memory/blob/69fbc8861f4ce021fe8e6c13b46b4bdaf9a67595/CHANGELOG.md#L11-L17)

作者区分源码版本和端到端评测。

```text
## [0.12.0] - 未发布

> #1097、#1105 不在本次范围；#1095 报告者环境根因仍待同参复现。

### 变更

- #1101：DSH 默认自动召回使用原文证据包，最多 20 条，每条最多 2,000 个估算 token；先会话桶、再日桶，日期前缀来自来源元数据，不改写正文中的相对日期。本会话近期对话独立保留最多六轮完整问答。此变更不等同于复现评测的端到端得分。
```

#### 缺口

- 缺少真实合格任务的对照
  **影响**：无法估计人工节时、模型费用及错误纠正量
  **进一步探讨**：以同一验收标准记录两种方法的重贴、错误和恢复成本

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
