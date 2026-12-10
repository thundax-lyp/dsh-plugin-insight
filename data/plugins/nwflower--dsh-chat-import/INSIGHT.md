# DSH Chat Import

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c6ae54c](https://github.com/Nwflower/dsh-chat-import/tree/c6ae54cd2c4839e2044031050df07add8980eb08)

<!-- BEGIN META -->
[![GitHub ★ 341](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=341&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nwflower/dsh-chat-import) [![npm 30d 19,480](https://img.shields.io/static/v1?label=npm+30d&message=19%2C480&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chat-import) [![最新发布 2026-12-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chat-import)
<!-- END META -->

> **功能**：把其他编程 Agent 的转录导入 DSH，并提供格式预览、面板发现和重导状态。

> **亮点**：增加 Trae CN 来源，按块处理 Cherry Studio 快照，并修复删除后刷新与索引恢复。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：预览统计不能预测正式落盘，转录和工具结果的实际完整度须与源比对。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 哪些入口变了，怎样到达真实导入面板？](#detail-section-11)
  - [Q02 · 新来源与 Cherry 分片怎样影响保真？](#detail-section-12)
  - [Q03 · 删除、重导和缓存缺失后平台看到什么状态？](#detail-section-13)
  - [Q04 · 预览能回答什么，先迁移哪一条？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：从其他编程 Agent 迁入 DSH 的用户希望延续原会话和工具上下文。

保留源工具或将必要对话摘录粘入新会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 来源转换 | 恢复异构历史 | 依赖格式与资料权限 |
| 预览 | 核对结构及异常 | 无法预测写入决策 |
| 面板及搜索 | 寻找目标会话和资料 | 重扫及索引有自身边界 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH | 接入必需 | 会话与工具 | 使用原工具 |
| 可访问的转录及格式 | 必需 | 转换和续聊 | 换合适导出或手工摘录 |
| 合法的匹配密钥 | 加密 Trae CN 所需 | 读受保护的本地资料 | 该来源报告缺失密钥 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户备份并选样 | 确认来源与测试工作区 |
| 预览 | 核对结构、工具和异常 | 异常则不批量 |
| 验收 | 导入一条并核查会话 | 顺序、工具和续聊可复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 和备份空间 | 确认格式及权限 | 时长未知 |
| 运行 | 转录和索引存储 | 核查缺块及重导 | 未测真实耗时 |
| 恢复 | 保留源文档 | 比对目标和恢复 | 未演练 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 延续旧对话 | 统一导入与转换路径 | 真实目标保真 |
| 减少事后检查 | 预览和折叠计数 | 净时长 |
| 面板恢复 | 删除后重扫与索引恢复 | 真实并发和长期一致性 |

> **思考**：预览统计不能预测正式落盘，转录和工具结果的实际完整度须与源比对。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：增加 Trae CN 来源，按块处理 Cherry Studio 快照，并修复删除后刷新与索引恢复。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

字符折叠、预览和落盘分别保留不同信息；面板事件触发重读而非直接改变源。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

预览统计不能预测正式落盘，转录和工具结果的实际完整度须与源比对。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用单项独立会话看预览与实际结果，再决定是否扩大。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码经旧版树对照，确认登记、来源、分片、状态及预览边界，未执行迁移。

- 已检查：作者 README、包清单、源码路径 lib/index.mjs、src/client/entry.js、CHANGELOG.md、lib/sources/trae-cn.mjs、lib/convert/cherrystudio.mjs、src/client/discovery.js、lib/session-search.mjs、lib/import-core.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 0.26.10 的挂载、Trae CN 与 Cherry Studio、状态和预览。未运行且未核验其他来源或发行件。
- 下一步：用可处置来源逐条核查输入、丢弃统计、会话及重导行为。

**分析版本**

- **仓库**：[Nwflower/dsh-chat-import](https://github.com/Nwflower/dsh-chat-import)
- **版本号**：0.26.10（[固定提交 c6ae54c](https://github.com/Nwflower/dsh-chat-import/tree/c6ae54cd2c4839e2044031050df07add8980eb08)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

显示折叠与缺块、先作单记录验收，可能减少批量返工。[Q04](#research-q04)

用可处置来源逐条核查输入、丢弃统计、会话及重导行为。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 4520 | — | — | 117107 |
| .mjs | source | 177 | 39573 | 29125 | 8275 | — |
| .js | source | 16 | 9470 | 7623 | 1675 | — |
| .mjs | test | 179 | 42589 | 36123 | 3528 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Nwflower/dsh-chat-import/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=12&color=737b86&logo=github)](https://github.com/Nwflower/dsh-chat-import/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=15&color=737b86&logo=github)](https://github.com/Nwflower/dsh-chat-import/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查迁移更新、数据保真和重导边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些入口变了，怎样到达真实导入面板？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

换到 DSH 的用户可从会话面板继续历史工作，相比复制粘贴能组织多个转录与工作区。固定包入口仍统一挂工具、服务与 Web 路由。斜杠入口缩到导入、批量、诊断和忽略；Web 客户端在命令装饰器存在时把裸 import 转为打开导入面板，其余仍走宿主。脚本用户需要确认被移除命令是否使用。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.mjs:56-80](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/index.mjs#L56-L80)

根入口挂接工具及路由。

<details>
<summary>查看原文（25行）</summary>

```text
function apply(ctx, config) {
  // imports registry 目录：$DSH_HOME/dsh-chat-import（$DSH_HOME 缺省 ~/.dsh）
  const registryDir = resolveRegistryDir()
  // registerTools 先构建工具定义（makeImportChatTool 同时把 IMPORT_SPECS 落进
  // lib/toolkit.mjs，面板/命令依赖它），再默认全量注入并返回 reconcile——settings
  // 就绪 / injectTools 变化时由 registerImportPrefs 驱动按档位对账（'off' 不注入省
  // 上下文、'minimal' 仅注入 import_chat 入口、'full' 全量；GUI 面板任何档位都可转换）。
  const reconcileTools = registerTools(ctx, registryDir)
  // Public host service for third-party plugins. It delegates to the same specs
  // and state machine as import_chat.
  registerChatImportService(ctx)
  // 面板路由：webServer 是可选且晚挂载的 host 服务——web 组合的服务插件在本插件 apply 之后
  // 才发布它，apply 时 ctx.get('webServer') 为空。ctx.inject(['webServer'], …) 在服务可用时
  // 再注册路由（dsh 各包处理晚挂载依赖的标准姿势）：headless / CI 冒烟时回调永不执行，
  // 工具照常可用，apply 不因缺服务失败。
  ctx.inject(['webServer'], (webCtx) => {
    // 路由必须经 effect 登记：webServer.register 只**返回** disposer，不像 harness 注册表
    //（tools / commands / skills）那样自动附着到调用插件上。直接调用会在插件卸载后把这 11 条
    // 路由留在服务器上——而卸载是会发生的：inject 的服务（sessionPersistence / fs / tools）
    // 被重新提供时 Cordis 就卸载并重跑本回调（装了 dsh-hmr 时保存文件同理）。重跑时重复
    // (kind, path) 抛错、注册中断，面板从此由旧实例的已 dispose ctx 接管，每个请求都回
    // 「cannot get required service "fs" in inactive context」。与 import-prefs 里
    // settings.configure 的处置同一口径（见 lib/panel.mjs 的说明）。
    webCtx.effect(() => registerPanelRoutes(ctx, webCtx.webServer, registryDir))
  })
```

</details>

**依据 2 · 源码核查**：[src/client/entry.js:218-242](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/src/client/entry.js#L218-L242)

在客户端装饰导入命令。

<details>
<summary>查看原文（25行）</summary>

```text
      // 斜杠命令 /import 的裸触发装饰：不带参数执行 /import（菜单点击或直接回车）时
      // 直接打开右侧栏「导入会话」面板；带参数（/import <path>）仍走宿主导入命令。
      // commandUi 为可选服务，旧宿主未提供时不挂载、不影响插件激活。
      if (typeof ctx.inject === "function") {
        ctx.inject(["commandUi"], (cmdUiCtx) => {
          const commandUi = cmdUiCtx.get("commandUi");
          if (!commandUi || typeof commandUi.decorate !== "function") return;
          cmdUiCtx.effect(() => commandUi.decorate({
            name: "import",
            available: () => {
              try {
                const face = ctx.get("sidebarRight");
                return !!(face && typeof face.openTab === "function");
              } catch (_) {
                // sidebarRight 暂不可用（无挂载会话或正在重载）：退回宿主 /import 用法提示
                return false;
              }
            },
            ui: {
              kind: "action",
              run: () => { openNativeImportTab(); },
            },
          }), "dsh-chat-import: /import 裸触发打开侧栏导入面板");
        });
      }
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:13-18](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/CHANGELOG.md#L13-L18)

作者记录四条命令及面板刷新变化。

```text

### 体验优化

- **斜杠命令精简至 4 条并增强侧栏面板联动**：命令面收口为 `/import`、`/import-all`、`/import-doctor` 与 `/import-ignore`（移除 `/resume-claude`、`/resume-codex`、`/attach-workspaces`、`/mcp-status`、`/settings-suggest` 与 `/import-reset`）；Web GUI 中裸执行 `/import` 通过 `commandUi.decorate` 直接打开侧栏导入面板；面板手动刷新携带 `fresh: true` 绕过进程内扫描缓存。

### 问题修复
```

#### 缺口

- 未验不同宿主命令 UI。
  **影响**：客户端缺失时可见行为不同。
  **进一步探讨**：用新测试 profile 比较面板和单个文件导入入口。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新来源与 Cherry 分片怎样影响保真？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

固定版新增 Trae CN 本地转录读取；明文 SQLite 直接只读打开，加密库依赖用户对原资料有合法访问并提供匹配密钥，否则有明确失败。加密分支写本地明文临时快照并在 finally 尝试删除，删除错误仍会公开失败。Cherry Studio 不再仅取整个组最重快照，有索引时逐桶选择后按顺序合并，另保留部分无索引的独立块；结果显示折叠统计。格式已识别不等于回复、工具输入和结果都能完整映射，应人工比对源与目标。

#### 证据与依据

**依据 1 · 源码核查**：[lib/sources/trae-cn.mjs:78-104](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/sources/trae-cn.mjs#L78-L104)

明文与加密分支、依赖及清理错误。

<details>
<summary>查看原文（27行）</summary>

```text
export async function readTraeCnDb(dbPath, { keys, includeMessages = true } = {}) {
  const read = (path) => withReadOnlyDb(path, (db) => sessionRows(db, includeMessages))
  if (await hasSqliteHeader(dbPath)) return read(dbPath)
  const effectiveKeys = keys ?? await resolveTraeCnKeys(dbPath)
  if (!effectiveKeys) {
    throw Object.assign(
      new Error('Trae CN database.db 已加密，请通过 trae-keys.json 或 TRAE_CN_ENC_KEY 提供密钥'),
      { code: TRAE_CN_NO_KEY },
    )
  }
  const tempDir = await mkdtemp(join(tmpdir(), 'dci-trae-cn-'))
  let readError
  try {
    const plainPath = join(tempDir, 'decrypted.db')
    await writeTraeCnSnapshot(dbPath, plainPath, effectiveKeys)
    return read(plainPath)
  } catch (error) {
    readError = error
    throw error
  } finally {
    try {
      await rm(tempDir, { recursive: true, force: true, maxRetries: 3 })
    } catch (error) {
      const errors = readError ? [readError, error] : [error]
      throw new AggregateError(errors, `无法清理 Trae CN 明文快照目录 ${tempDir}`, { cause: error })
    }
  }
```

</details>

**依据 2 · 源码核查**：[lib/convert/cherrystudio.mjs:158-193](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/convert/cherrystudio.mjs#L158-L193)

按索引分桶及混合分片保留。

<details>
<summary>查看原文（36行）</summary>

```text
      droppedCount += 1
      droppedChars += d.weight
    }
  }

  // 形态 B：组内带 apiBlockIndex → 按索引分桶，桶内留最长，再按索引升序拼回 content。
  if (indexed.length > 0) {
    const buckets = new Map()
    for (const e of indexed) {
      const idx = blockIndexOf(e.rec)
      if (!buckets.has(idx)) buckets.set(idx, [])
      buckets.get(idx).push(e)
    }
    const sortedKeys = [...buckets.keys()].sort((a, b) => a - b)
    const mergedContent = []
    for (const k of sortedKeys) {
      const { best, dropped } = pickBest(buckets.get(k))
      drop(dropped)
      mergedContent.push(...toContentBlocks(best.rec.message?.content))
    }
    // 混合组兜底：同组若夹杂不带 apiBlockIndex 的记录，未被桶覆盖的块保留，已覆盖或空壳计作折叠。
    if (unindexed.length > 0) {
      const { best, dropped } = pickBest(unindexed)
      drop(dropped)
      const extra = toContentBlocks(best.rec.message?.content).filter((b) => !isBlockCovered(b, mergedContent))
      if (extra.length > 0) {
        mergedContent.push(...extra)
      } else {
        droppedCount += 1
        droppedChars += best.weight
      }
    }
    // 放在组的首条位置：流式工具执行可能把早期 tool_use 的 tool_result 写在后续分片之前，
    // 放首条位置保证全部 tool_use 仍先于其 tool_result 出现。
    const record = mergeGroupRecord(entries, mergedContent, sortedKeys.length > 1 || unindexed.length > 0)
    return { emitIdx: entries[0].idx, record, droppedCount, droppedChars }
```

</details>

**依据 3 · 源码核查**：[lib/convert/cherrystudio.mjs:297-308](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/convert/cherrystudio.mjs#L297-L308)

转换结果开放折叠统计。

<details>
<summary>查看原文（12行）</summary>

```text
export function convertCherrystudioJsonl(raw, args = {}) {
  const collapsed = collapseCherryStudio(raw)
  const out = convertClaudeJsonl(collapsed.jsonl, args)
  // 还原原始输入的畸形行与疑似 secrets（折叠层重序列化后会把畸形行吞成 0、把行号偏掉）。
  if (collapsed.skipped > 0) {
    out.skipped = (out.skipped || 0) + collapsed.skipped
    out.skippedLines = collapsed.skippedLines
  }
  if (collapsed.secrets.length > 0) out.secrets = collapsed.secrets
  if (collapsed.collapsedSnapshots > 0) out.collapsedSnapshots = collapsed.collapsedSnapshots
  if (collapsed.collapsedChars > 0) out.collapsedChars = collapsed.collapsedChars
  return out
```

</details>

#### 缺口

- 未验真实账号库与多形态转录。
  **影响**：缺块或清理异常仍可能影响迁移。
  **进一步探讨**：使用可公开的合成记录核对输入、结果和清理提示。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 删除、重导和缓存缺失后平台看到什么状态？

**研究主题**：工程质量与复用、缺陷与关键质疑、贡献与相对优势

#### 完整回答

宿主会话移除事件引发重新扫描，重读持久状态之后决定显示，事件本身不等同于导入源删除。搜索文本缓存丢失且原文件增长时，增量写入捕获 ENOENT 后移除旧偏移并从源首重建。正式落盘仍由已有会话、注册表和转换结果决定，所以缓存和面板可恢复不能保证原地覆写或保留目标的后续对话。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/discovery.js:616-625](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/src/client/discovery.js#L616-L625)

会话删除触发重扫。

<details>
<summary>查看原文（10行）</summary>

```text
      useEffect(() => {
        const remote = clientHostCtx?.get("remote");
        if (typeof remote?.$on === "function") {
          // A removal from the live session list is only a signal to reread persistence.
          return remote.$on("api-session/removed", () => setEpoch(nextSessionScanEpoch));
        }
      }, []);

      const { items, setItems, stream, error, warnings } = useSessionScan({
        source, query, epoch, freshRef, t,
```

</details>

**依据 2 · 源码核查**：[lib/session-search.mjs:196-225](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/session-search.mjs#L196-L225)

缓存缺失时从头重建。

<details>
<summary>查看原文（30行）</summary>

```text
      } catch {
        // cache file lost: rebuild below
      }
    }
    const grew = jsonl && prev && info.size > prev.size && info.mtimeMs >= prev.mtimeMs && Number.isFinite(prev.offset)
    if (grew) {
      const { text, end } = await extractJsonlFrom(path, prev.offset)
      try {
        // The text cache can disappear while its saved offset is still present.
        if (text) await appendFile(cache, text, { encoding: 'utf8', flag: constants.O_WRONLY | constants.O_APPEND })
        this.entries[path] = { size: info.size, mtimeMs: info.mtimeMs, offset: end }
        this.dirty = true
        return await readFile(cache, 'utf8')
      } catch (err) {
        if (err?.code !== 'ENOENT') throw err
        // Rebuild the missing cache from the complete transcript below.
        delete this.entries[path]
        this.dirty = true
      }
    }
    if (jsonl) {
      const { text, end } = await extractJsonlFrom(path, 0)
      await writeFile(cache, text, 'utf8')
      this.entries[path] = { size: info.size, mtimeMs: info.mtimeMs, offset: end }
    } else {
      await writeFile(cache, await extractWholeJson(path), 'utf8')
      this.entries[path] = { size: info.size, mtimeMs: info.mtimeMs }
    }
    this.dirty = true
    return readFile(cache, 'utf8')
```

</details>

**依据 3 · 源码核查**：[lib/import-core.mjs:490-524](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/import-core.mjs#L490-L524)

正式导入分离决策、执行与结果。

<details>
<summary>查看原文（35行）</summary>

```text
 * 单会话源的决策落盘（decideSingle → runDecision），不附加转换明细。state 为
 * loadKnownRecord 的结果加 { stat, args, fingerprint, sourcePath, importFormat, registryDir }。
 */
export async function decideAndRunSingle(ctx, out, { known, stat, args, fingerprint, persisted, archivedIds, sourcePath, importFormat, registryDir }) {
  const decision = await decideSingle(ctx, { known, converted: out, stat, args, fingerprint, persisted, sourcePath, budget: args.budget, archivedIds, importFormat })
  return runDecision(ctx, decision, registryDir, sourcePath, persisted, decisionOptions(args))
}

/**
 * 单会话源的决策落盘：无可导入内容 → skipped（不落盘空会话）；否则决策 + 落盘。转换层
 * 明细（畸形行 / secrets / 降级计数）一并附加到公开结果。
 */
export async function commitSingle(ctx, out, state) {
  if (isEmptyConversion(out)) {
    const res = { sessionId: 'none', turns: 0, messages: 0, toolCalls: 0, skipped: 1, alreadyImported: false, status: 'skipped' }
    if (out.skipReason) res.skipReason = out.skipReason
    return attachConversionDetails(out, res)
  }
  return attachConversionDetails(out, await decideAndRunSingle(ctx, out, state))
}

// 整读转换器接收一个完整字符串。按 V8 MAX_STRING_LENGTH 对源文件字节数设保守上限，
// 在 IO 前拒绝可能超长的输入，不把 V8 的内部错误直接暴露给用户。多字节 UTF-8 文件
// 解码后的 UTF-16 code unit 数可能低于字节数，因此这是有意的整读限制，不是精确预测。
export function assertTextReadLimit(stat, sourcePath) {
  if (!stat || stat.type !== 'file' || !Number.isFinite(stat.size) || stat.size <= bufferConstants.MAX_STRING_LENGTH) return
  const actualMiB = (stat.size / 1024 / 1024).toFixed(1)
  const limitMiB = Math.round(bufferConstants.MAX_STRING_LENGTH / 1024 / 1024)
  throw Object.assign(new Error(
    '文件过大，无法导入：' + sourcePath + '（' + actualMiB + ' MiB）超过整读安全上限（约 '
      + limitMiB + ' MiB，按 Node.js 单字符串上限设置）。请按完整记录拆分源文件后重试。',
  ), { code: 'TRANSCRIPT_TOO_LARGE', sizeBytes: stat.size, limitBytes: bufferConstants.MAX_STRING_LENGTH })
}

// 解析单个 transcript（状态机入口）：stat → registry 短路径判定 → 读取转换 →
```

</details>

#### 缺口

- 未复跑并发删除、已有续聊和实际缓存恢复。
  **影响**：源、目标会话和索引可能暂时显示不同状态。
  **进一步探讨**：对孤立旧会话分开检查已导状态、源文件和继续会话。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 预览能回答什么，先迁移哪一条？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

选一份可处置转录，先预览格式、消息、工具调用、字符折叠与丢弃项。标准预览绕开已导登记与正式写入决策，不能预测重导会覆盖、追加或另建；而含加密来源的读取可能仍写临时快照。备份源记录并在空的测试宿主导入一条，检查工作区、顺序、可续聊及重复导入后的目标。有缺块、错误识别或已有会话偏移时停止批量并沿用来源或手工摘录。

#### 证据与依据

**依据 1 · 源码核查**：[lib/import-core.mjs:671-699](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/import-core.mjs#L671-L699)

预览绕过持久决策、保留分析统计。

<details>
<summary>查看原文（29行）</summary>

```text
// ── 导入 dry-run 预览（preview / dryRun 别名）────────────────────────
// preview=true 时照常 resolve / readText / convert（拿到 meta/turns/title/messages/
// toolCalls/skipped 等统计），但绝不 create/append、绝不写 imports registry、绝不
// attachToWorkspace（零副作用）；也不触发增量续写 / 幂等 registry 读写——预览分支
// 完全绕开 loadImports / listPersistedIds / decideSingle / decideMulti / runDecision，
// 只做只读转换 + 统计。返回结构与正式导入同源（同 mode/total/results 骨架），只加
// preview:true 标记、去掉写入态字段（sessionId/status/alreadyImported 等）。
export function isPreview(args) {
  return !!(args && (args.preview === true || args.dryRun === true))
}

// 把转换输出压成预览条目：标题 / cwd / 时间 / 规模 / 跳过明细。与正式结果同口径
//（turns/messages/toolCalls/skipped 同 decideItem base 的来源），无值字段不占键。
// 跳过语义对齐 importTranscript：无可导入内容时该文件计 1 次跳过（正式 skipped 结果
// 即 hardcode skipped:1，不看转换层的畸形行计数）。
export function previewEntry(out, args) {
  const noContent = !out.meta || (Array.isArray(out.turns) && out.turns.length === 0 && Array.isArray(out.events) && out.events.length === 0)
  const entry = {
    turns: Array.isArray(out.turns) ? out.turns.length : 0,
    messages: out.messages || 0,
    toolCalls: out.toolCalls || 0,
    skipped: noContent ? 1 : (out.skipped || 0),
  }
  if (out.title) entry.title = out.title
  if (out.meta && typeof out.meta.cwd === 'string' && out.meta.cwd) entry.cwd = out.meta.cwd
  if (out.meta && typeof out.meta.createdAt === 'number') entry.createdAt = out.meta.createdAt
  if (out.skipReason) entry.skipReason = out.skipReason
  for (const key of ['missingToolInputs', 'missingToolOutputs', 'droppedToolResultBlocks', 'collapsedSnapshots', 'collapsedChars']) {
    if (out[key] > 0) entry[key] = out[key]
```

</details>

**依据 2 · 源码核查**：[lib/import-core.mjs:715-726](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/import-core.mjs#L715-L726)

同源读与转换的预览流程。

<details>
<summary>查看原文（12行）</summary>

```text
// 预览与落盘同口径：预算来源标注 + cwd 重映射（预览显示的 cwd 必须是最终落盘值）。
// 不钉来源标题、不 restamp（预览报告的是源里的话题与时间）。
export function previewConverted(out, args) {
  return previewEntry(applyCwdRemap(markTrimmedSource(out, args), args), args)
}

// 标准单文件预览：readText + convert（与 importTranscript 同源），零副作用。
export async function previewTranscript(ctx, target, args, convert, { readText } = {}) {
  const sourcePath = target.displayPath || ctx.fs.processPath(target)
  assertTextReadLimit(await ctx.fs.stat(target), sourcePath)
  const raw = readText ? await readText(ctx, target) : await ctx.fs.readText(target)
  return previewConverted(convert(raw, { ...args, sourcePath }), args)
```

</details>

**依据 3 · 源码核查**：[lib/sources/trae-cn.mjs:88-104](https://github.com/Nwflower/dsh-chat-import/blob/c6ae54cd2c4839e2044031050df07add8980eb08/lib/sources/trae-cn.mjs#L88-L104)

特定读取路径含临时明文。

<details>
<summary>查看原文（17行）</summary>

```text
  const tempDir = await mkdtemp(join(tmpdir(), 'dci-trae-cn-'))
  let readError
  try {
    const plainPath = join(tempDir, 'decrypted.db')
    await writeTraeCnSnapshot(dbPath, plainPath, effectiveKeys)
    return read(plainPath)
  } catch (error) {
    readError = error
    throw error
  } finally {
    try {
      await rm(tempDir, { recursive: true, force: true, maxRetries: 3 })
    } catch (error) {
      const errors = readError ? [readError, error] : [error]
      throw new AggregateError(errors, `无法清理 Trae CN 明文快照目录 ${tempDir}`, { cause: error })
    }
  }
```

</details>

#### 缺口

- 没有测真实数据迁移、耗时和整体费效。
  **影响**：批量应用可能放大事后核对。
  **进一步探讨**：用一份含并行工具调用的虚构台账单项比对。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
