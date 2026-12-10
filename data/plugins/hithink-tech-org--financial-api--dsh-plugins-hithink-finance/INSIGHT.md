# 同花顺金融数据工作台

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[a195b9e](https://github.com/Hithink-Tech-Org/Financial-API/tree/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance)

<!-- BEGIN META -->
[![GitHub ★ 4,858](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C858&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Hithink-Tech-Org/Financial-API) [![npm 30d 1,322](https://img.shields.io/static/v1?label=npm+30d&message=1%2C322&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hithink-tech/dsh-finance) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@hithink-tech/dsh-finance)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中连接同花顺数据账号，展示查询图表、管理本地数据并保存可刷新的专题看板。

> **亮点**：[Q01](#research-q01) 将受控结果文件、对话卡片和保留修订的工作台放进同一会话。[Q03](#research-q03) 目录迁移结束前重核来源清单，可把中途修改与成功切换分开。

> **主要限制**：[Q02](#research-q02) 自动选源可以转远端，刷新时间也不代表记录日。普通页面查询没有传递底层独立的截断标志，使用者应对照原表和实际来源。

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
  - [Q01 · 对于已获资料权限的研究员，如何从历史数据文件得到可核对的卡片和专题？](#detail-section-11)
  - [Q02 · 动态刷新如何选择本地与远端，返回时间或成功状态能支持什么判断？](#detail-section-12)
  - [Q03 · 账号、数据同步和看板目录改变时，哪些状态是共享的，哪些需要独立复核？](#detail-section-13)
  - [Q04 · 已有许可的用户如何限制试用范围，哪些资源和退路仍要由使用者承担？](#detail-section-14)
  - [Q05 · 怎样验证把记录区间、真实选源和查询时间分别呈现会减少误读？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：具备数据权限、需要核对历史记录的研究人员，把同一范围内的表格转进 DSH 后，可对照原表读取卡片和保存后的专题页面。

人工可以用同一 CLI 导出后在表格软件查看。已有成熟独立表格或严格网络边界的团队可继续沿用原工作流。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 卡片投影 | 把 JSON 表格与图形接入会话 | 数据已取得且可核；投影有行与字节上限 |
| 保存和重开看板 | 保留专题页面与当前修订 | 依赖正确目录与版本，不能据指针恢复旧内容 |
| 适用页面查询 | 刷新绑定允许的有限参数 | Host 验证声明及实取来源，自动可走远端 |
| 账号与本地维护 | 处理凭据、数据库和同步 | 凭据与 CLI 共用；维护动作与成功时间分别读回 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 Node | 是 | 加载 Host、模型工具和工作台 | 加载失败或入口不可用 |
| 与插件对应的金融 CLI | 是 | 提供数据、账号与数据库操作 | 实际能力按 CLI schema 及版本核对 |
| 供应商授权及远端可达 | 仅需远端时 | 接入已获许可的数据源 | 查询失败或改用已有许可资料 |
| 完整的工作区路径与沙箱策略 | 文件输入时需要 | 读取会话允许的 JSON/HTML | 没有有效工作区或文件状态不符拒绝读取 |
| 本地库与同步维护 | 仅本地动态数据需要 | 提供可验证日期的本地数据 | 显式本地日线无法核覆盖即拒绝 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者核对宿主、CLI 和已许可数据 | 隔离测试资料，不复用敏感真实账号 |
| 对照 | 研究人员用样表生成卡片并重开看板 | 逐项核来源、日期范围、筛选和修订 |
| 退出 | 若来源或版本不匹配停止刷新 | 回原表；凭据与本地维护分别处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 账户额度及安装资源未知 | 核版本、许可、数据库与工作台 | 真实接入耗时未测 |
| 持续 | 模型、数据和渲染预算未知 | 对照日期、来源、数据质量 | 未做合格记录的成本比较 |
| 失败恢复 | 重复查询或恢复目录费用未知 | 核对回执和修订，保留原本文件 | 迁移可能保留已复制内容 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 对话展示 | 受控内容投影并报告自身截断 | 真实市场数据完整性和研究速度 |
| 动态来源 | 源码核实际选源，并限制参数范围 | 网络、账号和数据协议的真实覆盖 |
| 目录修订 | 当前修订与迁移来源摘要上下文可核 | 跨平台并发与部分失败的实际表现 |

> **思考**：[Q02](#research-q02) 自动选源可以转远端，刷新时间也不代表记录日。普通页面查询没有传递底层独立的截断标志，使用者应对照原表和实际来源。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将受控结果文件、对话卡片和保留修订的工作台放进同一会话。[Q03](#research-q03) 目录迁移结束前重核来源清单，可把中途修改与成功切换分开。

[Q03](#research-q03) 来源摘要、现有目录锁和修订指针分别约束切换与变更。已经复制的页可能留在目标，后续相同版可跳过；不同内容仍应当作冲突。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 自动选源可以转远端，刷新时间也不代表记录日。普通页面查询没有传递底层独立的截断标志，使用者应对照原表和实际来源。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用脱敏样表跑卡片和当前修订回读，确认来源、日期区间及缺项。遇来源切换不符合要求或看板版本冲突，就回原数据表核对。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持工具挂载、数据投影、受约束的工作台查询与本地存储。本轮没有服务、宿主或独立用户的运行验收，显示方案未验证。

- 已检查：作者 README、包清单、源码路径 dsh-plugins/hithink-finance/package.json、dsh-plugins/hithink-finance/cordis.patch.yml、dsh-plugins/hithink-finance/src/host/index.js、dsh-plugins/hithink-finance/src/host/render.js、dsh-plugins/hithink-finance/src/host/workspace-file.js、dsh-plugins/hithink-finance/src/client/index.js、dsh-plugins/hithink-finance/src/host/workbench.js、dsh-plugins/hithink-finance/src/host/workbench-data.js、dsh-plugins/hithink-finance/src/client/workbench.js、dsh-plugins/hithink-finance/README.md、dsh-plugins/hithink-finance/src/host/account.js、dsh-plugins/hithink-finance/src/host/data-management.js、dsh-plugins/hithink-finance/src/host/workbench-store.js、dsh-plugins/hithink-finance/src/host/workbench-storage.js、dsh-plugins/hithink-finance/src/client/workbench-frame.js、dsh-plugins/hithink-finance/package-lock.json 及固定范围 inventory；组件：dsh-plugins/hithink-finance。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定 DSH 子包、渲染、工作台与账号/维护入口。旧对照来自正式嵌入源码。未执行金融服务、宿主与远端账号，未判断具体交易或投资问题。
- 下一步：[Q05](#research-q05) 合成两组相同样表，在当前界面和标注界面对比来源、时间、完整性与修订冲突；只记录核对结果。

**分析版本**

- **仓库**：[Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API)
- **版本号**：0.1.3（[固定提交 a195b9e](https://github.com/Hithink-Tech-Org/Financial-API/tree/a195b9e376c0ef47641e04ea0a480ed5710929df)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 分别呈现日期区间、实际来源、查询时间和完整性，可能减少把旧记录当作新数据的误判。

[Q05](#research-q05) 合成两组相同样表，在当前界面和标注界面对比来源、时间、完整性与修订冲突；只记录核对结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 499 | — | — | 8496 |
| .mjs | source | 4 | 556 | 541 | 1 | — |
| .js | source | 48 | 8053 | 7506 | 48 | — |
| .js | test | 16 | 3530 | 3325 | 38 | — |

</details>

**活跃度**

[![Issue 未关闭 46](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=46&color=737b86&logo=github)](https://github.com/Hithink-Tech-Org/Financial-API/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 32](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=32&color=737b86&logo=github)](https://github.com/Hithink-Tech-Org/Financial-API/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 35](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=35&color=737b86&logo=github)](https://github.com/Hithink-Tech-Org/Financial-API/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在已有数据使用权限的 DSH 会话中，怎样完成一次可复核的历史数据卡片或工作台查询，并区分来源、凭据、页面版本与查询回执？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对于已获资料权限的研究员，如何从历史数据文件得到可核对的卡片和专题？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

合格的小任务是把固定范围的历史记录转为可回查的图表或表格，明确原始字段、数据来源和日期。人工也可用同一 CLI 导出并在表格中绘图，插件的增量在于把生成、对话展示、看板保存与重新打开接到同一个 DSH 会话。只需要一次导出的人不一定值得维护额外界面。市场、交易与投资决策不属于本次源码核查。

Host 通过子包补丁加载，先解析外部 CLI，挂 Skill 和 shell，然后独立注册渲染与看板导入。渲染器在内联 JSON 与授权文件之间二选一，按行和列投影并限制行数、单元格和总体字节。文件读取受 DSH 会话沙箱、实际根目录和文件读前后身份一致的约束。渲染可从输入字段或 CLI 包装读取时间与来源，显式输入优先；展示字段因此不自动成为供应商事实。Web 客户端注册对话卡片和工作台，保存一个自带数据的 HTML 可以作为样本，动态看板需额外声明查询。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/hithink-finance/package.json:8-25](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/package.json#L8-L25)

独立 Host 和 Web 构建出口。

<details>
<summary>查看原文（18行）</summary>

```text
  "main": "./src/host/index.js",
  "exports": {
    ".": "./src/host/index.js",
    "./client": "./dist/client.js",
    "./package.json": "./package.json",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json"
  },
  "files": [
    "assets/icon.png",
    "cordis.patch.yml",
    "dist/client.js",
    "dist/third-party/",
    "dist/workbench-samples/",
    "locale/",
    "skills/",
    "src/host/",
    "src/presentation/"
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/cordis.patch.yml:1-3](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/cordis.patch.yml#L1-L3)

按子包名装配。

```text
- insert:
    - id: hithink-finance
      name: '@hithink-tech/dsh-finance'
```

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/index.js:18-47](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/index.js#L18-L47)

CLI、Skill、工具和 Typert 桥挂载。

<details>
<summary>查看原文（30行）</summary>

```text
export async function apply(ctx) {
  const cliPackage = resolveCliPackage();
  await mountFinanceSkills(ctx, cliPackage.directory);
  mountFinanceShell(ctx, cliPackage.entry);

  const lifetime = new AbortController();
  const cli = createCliRunner({ resolvePackage: () => cliPackage });
  const account = createAccount(cli, lifetime.signal);
  const data = createDataManagement({ cli, signal: lifetime.signal });
  const workbench = createWorkbench({
    cli, profileDirectory: ctx.get('profileContext')?.dir, signal: lifetime.signal,
    templates: workbenchTemplates, getTemplateHtml, getTemplateSample,
  });
  function getWorkspacePolicy(exec) {
    const session = exec.agent?.session;
    return session ? ctx.get('sandboxPolicy')?.resolve({ session }) : undefined;
  }
  const execute = createRender({ signal: lifetime.signal, getWorkspacePolicy });
  const pending = new Set();
  ctx.tools.register(defineTool({
    ...renderTool((args, exec) => {
      const operation = execute(args, exec);
      pending.add(operation);
      return operation.finally(() => pending.delete(operation));
    }),
    timeoutMs: 10_000,
  }));
  ctx.tools.register(workbenchImportTool(workbench, getWorkspacePolicy));

  mountFinanceBridge(ctx, account, workbench, data);
```

</details>

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/render.js:76-115](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/render.js#L76-L115)

时点来源投影和本地显示截断。

<details>
<summary>查看原文（40行）</summary>

```text
function displayContext(input, source) {
  const envelope = cliEnvelope(source) && source.ok ? source : undefined;
  const result = {};
  const timing = (value) => typeof value === 'string' ? Boolean(value.trim() && value.length <= 64)
    : Number.isSafeInteger(value) && Number.isFinite(new Date(value).getTime());
  if (input.asOf !== undefined && !timing(input.asOf)) throw invalid('asOf 应为 Unix 毫秒值或不超过 64 字符的时点。');
  const asOf = input.asOf ?? knownCliTime(envelope?.data?.timestamp) ?? knownCliTime(envelope?.data?.as_of);
  if (asOf !== undefined) result.asOf = asOf;
  if (input.subtitle !== undefined) result.subtitle = shortText(input.subtitle, 'subtitle');
  const properties = {
    adjust: envelope?.data?.adjust ?? envelope?.meta?.adjust,
    interval: envelope?.data?.interval,
    origin: envelope?.data?.source ?? envelope?.meta?.source,
  };
  for (const [key, value] of Object.entries(properties)) {
    if (input[key] !== undefined) result[key] = shortText(input[key], key, 40);
    else if (typeof value === 'string' && value.trim() && value.length <= 40) result[key] = value;
  }
  return result;
}

function projectRows(view, fields, rows) {
  let bytes = Buffer.byteLength(JSON.stringify({ ...view, truncated: false })) + 1;
  let clippedCells = false;
  for (const row of rows.slice(0, MAX_ROWS)) {
    if (!record(row)) throw invalid('展示数据的每一行都应为 JSON 对象。');
    const projected = Object.fromEntries(fields.map(({ key, path = [key] }) => {
      const value = readPath(row, path);
      if (typeof value === 'string' && value.length > MAX_CELL_CHARS) {
        clippedCells = true;
        return [key, `${value.slice(0, MAX_CELL_CHARS)}…`];
      }
      if (value !== undefined && !scalar(value)) throw invalid('展示字段应指向文本、数字、布尔值或空值。');
      return [key, value ?? null];
    }));
    bytes += Buffer.byteLength(JSON.stringify(projected)) + 1;
    if (bytes > MAX_VIEW_BYTES) break;
    view.rows.push(projected);
  }
  view.truncated = view.rows.length < rows.length || clippedCells;
```

</details>

**依据 5 · 源码核查**：[dsh-plugins/hithink-finance/src/host/render.js:182-196](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/render.js#L182-L196)

受控文件和内联内容二选一。

<details>
<summary>查看原文（15行）</summary>

```text
export function createRender({ signal, getWorkspacePolicy }) {
  return async (input, exec) => {
    const callSignal = AbortSignal.any([signal, exec.signal]);
    try {
      if (callSignal.aborted) throw cancelled();
      if (Object.hasOwn(input, 'data') === Object.hasOwn(input, 'file')) {
        throw invalid('请从 data 和 file 中选择一种数据来源。');
      }
      const source = input.file === undefined ? input.data
        : await readResultFile(input.file, exec.agent?.session, getWorkspacePolicy(exec), callSignal);
      if (callSignal.aborted) throw cancelled();
      return { ok: true, view: normalizeView(input, source) };
    } catch (error) {
      return { ok: false, error: publicError(error) };
    }
```

</details>

**依据 6 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workspace-file.js:28-54](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workspace-file.js#L28-L54)

文件大小与读取过程中的身份核对。

<details>
<summary>查看原文（27行）</summary>

```text
export async function readSingleLinkText(path, root, signal, { maxBytes, sizeError, preserveBom = false }) {
  let handle;
  try {
    const target = await realpath(path);
    if (!inDirectory(root, target)) throw new Error('Resolved file is outside the workspace');
    const before = await pathIdentity(target);
    if (!before.isFile() || before.nlink !== 1n) throw new Error('Expected a regular file with one link');
    if (before.size > maxBytes) throw sizeError ?? new Error('File exceeds its size limit');
    handle = await open(target, constants.O_RDONLY | (constants.O_NOFOLLOW ?? 0) | (constants.O_NONBLOCK ?? 0));
    const sameFile = (info) => info.dev === before.dev && info.ino === before.ino &&
      info.size === before.size && info.mtimeNs === before.mtimeNs && info.nlink === 1n && info.isFile();
    if (!sameFile(await handle.stat({ bigint: true })) || await realpath(path) !== target) throw new Error('File identity changed before reading');
    const buffer = Buffer.alloc(Number(before.size) + 1);
    let offset = 0;
    while (offset < buffer.length) {
      signal?.throwIfAborted();
      const { bytesRead } = await handle.read(buffer, offset, buffer.length - offset, offset);
      if (bytesRead === 0) break;
      offset += bytesRead;
    }
    const after = await handle.stat({ bigint: true });
    if (offset !== Number(before.size) ||
        !sameFile(after) || await realpath(path) !== target ||
        !sameFile(await pathIdentity(target))) throw new Error('File identity changed during reading');
    return new TextDecoder('utf-8', { fatal: true, ignoreBOM: preserveBom }).decode(buffer.subarray(0, offset));
  } finally {
    await handle?.close();
```

</details>

**依据 7 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workspace-file.js:58-74](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workspace-file.js#L58-L74)

会话与允许读取根目录参与检查。

<details>
<summary>查看原文（17行）</summary>

```text
export async function readWorkspaceText(file, session, policy, signal, options) {
  const cwd = session?.header?.cwd;
  if (!isAbsolute(cwd ?? '') || !isAbsolute(policy?.workspaceRoot ?? '')) throw options.workspaceError;
  if (typeof file !== 'string' || file.length > 2048 || file.includes('\0') ||
      !options.extensions.includes(extname(file).toLowerCase())) throw options.pathError;
  try {
    const root = await realpath(policy.workspaceRoot);
    const working = await realpath(cwd);
    const path = resolve(working, file);
    if (!inDirectory(root, working) || !inDirectory(root, path) ||
        (sep === '\\' && relative(root, path).includes(':'))) throw new Error('Invalid workspace path');
    return await readSingleLinkText(path, root, signal, options);
  } catch (error) {
    if (signal.aborted) throw cancelled();
    if (error instanceof FinanceError) throw error;
    throw options.readError;
  }
```

</details>

**依据 8 · 源码核查**：[dsh-plugins/hithink-finance/src/client/index.js:63-79](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/client/index.js#L63-L79)

对话卡片与消息呈现接入。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.effect(() => {
    const style = document.createElement('style');
    style.textContent = css + workbenchCss;
    document.head.append(style);
    return () => style.remove();
  }, 'hithink-finance: styles');
  for (const key of ['hithink_finance', renderToolName]) {
    ctx.slots.inject('tool.call.toolview', () => ctx.slots.register({ name: 'tool.call.toolview', key }, FinanceToolView));
  }
  ctx.inject(['uiConversation', 'slots'], (conversation) => {
    conversation.uiConversation.events.register(financeTurnResults);
    conversation.slots.inject('conversation.chat.turnTail', () => conversation.slots.register({
      name: 'conversation.chat.turnTail', id: financeTurnKey,
    }, function TurnFinanceResults({ turn, seq, ...props }) {
      const results = turn.data.get(financeTurnKey)?.filter((result) => result.seq <= seq);
      const board = results?.findLast((result) => result.board)?.board;
      useEffect(() => { if (board) boards.changed(board); }, [board]);
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 动态刷新如何选择本地与远端，返回时间或成功状态能支持什么判断？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

宿主先加载已有页面，核对修订与存储，按命名寻找声明过的查询。仅允许修改声明可输入的参数和来源，再用 CLI schema 核对参数；同一页面修订与 argv 可共享在途请求，超并发上限要退出而非叠加。对显式本地日线，CLI 没有交易日历覆盖能力时直接报升级错误；auto 遇同样情况会转远端执行。回包必须给出匹配选源，自动模式允许 local、remote、mixed。数据使用者若要求离线，应验证实际来源，不能从偏好或图形上猜测。

fetchedAt 是宿主封装查询结果的时间，记录区间与交易日仍需看数据本身。runWorkbenchQuery 从 CLI 包装提取单独的 truncated 标志，但普通页面 runPageQuery 只回传 data 和 meta；在这条链上不能依赖「已更新」提醒上游结果被截断。卡片渲染独立记录本地投影截断，和供应商或 CLI 的查询完整性是不同检查。查询获许可也不会保证数据新鲜或者完整。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench.js:105-129](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench.js#L105-L129)

按页面修订、绑定与请求重合并和限制刷新。

<details>
<summary>查看原文（25行）</summary>

```text
  async function query({ pageId, revision, name, params, source, expectedDirectory }) {
    const page = library.has(pageId) ? await templateDocument(pageId) : await store.get(pageId, signal, expectedDirectory);
    if (page.revision !== undefined && (!isRevision(revision) || revision !== page.revision)) {
      throw pageError('CONFLICT', '页面已更新，请重新打开后再刷新。');
    }
    const binding = page.queries.find((entry) => entry.name === name);
    if (!binding) throw invalidQuery('当前页面未声明此查询。');
    const request = queryArguments(binding, params, source);
    const key = JSON.stringify([pageId, page.revision, request.argv]);
    const active = inFlight.get(key);
    if (active) return active;
    if (inFlight.size >= maxConcurrentQueries) throw pageError('BUSY', '正在刷新其他数据，请稍后重试。');
    const operation = (async () => {
      await validateBinding(binding, request.params, []);
      if (request.source === 'remote' ||
        !['market.history', 'market.history-batch', 'market.adjustment-factors'].includes(binding.command)) {
        await checkRemoteAccount();
      }
      return runPageQuery(cli, binding, request, signal);
    })();
    inFlight.set(key, operation);
    try {
      return await operation;
    } finally {
      inFlight.delete(key);
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:121-130](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-data.js#L121-L130)

页面可变参数和数据来源范围。

<details>
<summary>查看原文（10行）</summary>

```text
export function queryArguments(binding, params = {}, source = binding.source) {
  if (!isRecord(params) || Object.keys(params).some((key) => !binding.inputs.includes(key))) {
    throw invalidQuery('只能修改页面声明允许的查询参数。');
  }
  if (!binding.sources.includes(source)) throw invalidQuery('页面未声明此数据源。');
  const rule = commands.get(binding.command);
  const args = { ...binding.params, ...params };
  validateArgs(rule, args);
  return { source, params: args, argv: ['--source', source, ...binding.command.split('.'),
    ...Object.entries(args).flatMap(([key, value]) => [`--${key}`, String(value)])] };
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:158-176](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-data.js#L158-L176)

以当前 CLI schema 严格核查参数。

<details>
<summary>查看原文（19行）</summary>

```text
export function createSchemaValidator(cli, signal) {
  return async function validate(binding, params = binding.params, inputs = binding.inputs) {
    const { options } = await schema(cli, binding.command, signal);
    for (const name of [...Object.keys(params), ...inputs]) {
      const spec = options.get(name);
      const value = params[name];
      if (!spec || (value !== undefined &&
          ((spec.type === 'string' && typeof value !== 'string') ||
           (spec.type === 'integer' && !Number.isSafeInteger(value)) ||
           (Array.isArray(spec.choices) && !spec.choices.includes(value))))) {
        throw invalidQuery('查询参数不符合当前 CLI 契约。');
      }
    }
    for (const [name, spec] of options) {
      if (spec.required === true && !Object.hasOwn(params, name) && !inputs.includes(name)) {
        throw invalidQuery('查询缺少当前 CLI 契约要求的参数。');
      }
    }
  };
```

</details>

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:210-215](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-data.js#L210-L215)

普通页面桥返回 data/meta，未采用底层的独立截断标记。

```text
export async function runPageQuery(cli, binding, query, signal) {
  if (binding.command === 'market.adjustment-factors') {
    await requireLocalDatabase(cli, signal).catch((error) => { throw safeQueryError(error); });
  }
  const { data, meta } = await runWorkbenchQuery(cli, binding.command, query, signal);
  return { data, meta };
```

**依据 5 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:227-257](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-data.js#L227-L257)

交易日覆盖、自动回退、实际来源与回执封装。

<details>
<summary>查看原文（31行）</summary>

```text
async function workbenchRequest(cli, command, source, argv, signal) {
  let args = command === 'db.query' ? ['--db', await requireLocalDatabase(cli, signal), ...argv] : argv;
  if (source !== 'remote' && ['market.history', 'market.history-batch'].includes(command) &&
      (await schema(cli, command, signal)).coverage !== 'trading-calendar') {
    if (source === 'local')
      throw new FinanceError('FINANCE_WORKBENCH_CLI_UPGRADE', '当前 CLI 版本无法验证本地日线覆盖。请更新金融数据插件。');
    source = 'remote';
    args = ['--source', source, ...argv.slice(2)];
  }
  return { args, source };
}

export async function runWorkbenchQuery(cli, command, { source, argv }, signal, maxCaptureBytes = 512 * 1024) {
  const localPanel = command === 'db.query';
  try {
    const request = await workbenchRequest(cli, command, source, argv, signal);
    source = request.source;
    const envelope = checkedEnvelope(await cli.run(request.args, {
      signal, timeoutMs: 25_000, maxCaptureBytes,
    }), command);
    const actual = envelope.meta?.source ?? (localPanel ? 'local' : undefined);
    if (!['local', 'remote', 'mixed'].includes(actual) || (source !== 'auto' && actual !== source)) {
      throw new FinanceError('FINANCE_WORKBENCH_SOURCE_MISMATCH', 'CLI 返回的数据来源与页面要求不一致。');
    }
    const id = requestId(envelope.meta?.request_id ?? envelope.meta?.requestId);
    let data = envelope.data;
    if (localPanel) data = { item: data };
    if (command === 'market.history' && actual === 'local' && Array.isArray(data))
      data = localHistoryPayload(data);
    return { data, meta: { source: actual, fetchedAt: new Date().toISOString(), ...(id ? { requestId: id } : {}) },
      truncated: envelope.meta?.truncated === true };
```

</details>

**依据 6 · 源码核查**：[dsh-plugins/hithink-finance/src/client/workbench.js:160-171](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/client/workbench.js#L160-L171)

工作台标签使用查询时点，只显示此链已有结果。

<details>
<summary>查看原文（12行）</summary>

```text
function formatDate(value) {
  if (!value || Number.isNaN(new Date(value).getTime())) return '';
  return new Intl.DateTimeFormat('zh-CN', { dateStyle: 'medium', timeStyle: 'short' }).format(new Date(value));
}

function pageQueryState(results) {
  const failures = results.filter(([, result]) => !result?.ok);
  const success = results.find(([, result]) => result?.ok)?.[1];
  let label = '页面未声明数据查询。';
  if (failures.length) label = failures[0][1]?.error?.message ?? '有数据未能刷新。';
  else if (success) label = `已更新 · ${formatDate(success.meta?.fetchedAt ?? Date.now())}`;
  return { label, failed: Boolean(failures.length) };
```

</details>

**依据 7 · 源码核查**：[dsh-plugins/hithink-finance/src/host/render.js:97-115](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/render.js#L97-L115)

渲染投影另行标示本端截断。

<details>
<summary>查看原文（19行）</summary>

```text
function projectRows(view, fields, rows) {
  let bytes = Buffer.byteLength(JSON.stringify({ ...view, truncated: false })) + 1;
  let clippedCells = false;
  for (const row of rows.slice(0, MAX_ROWS)) {
    if (!record(row)) throw invalid('展示数据的每一行都应为 JSON 对象。');
    const projected = Object.fromEntries(fields.map(({ key, path = [key] }) => {
      const value = readPath(row, path);
      if (typeof value === 'string' && value.length > MAX_CELL_CHARS) {
        clippedCells = true;
        return [key, `${value.slice(0, MAX_CELL_CHARS)}…`];
      }
      if (value !== undefined && !scalar(value)) throw invalid('展示字段应指向文本、数字、布尔值或空值。');
      return [key, value ?? null];
    }));
    bytes += Buffer.byteLength(JSON.stringify(projected)) + 1;
    if (bytes > MAX_VIEW_BYTES) break;
    view.rows.push(projected);
  }
  view.truncated = view.rows.length < rows.length || clippedCells;
```

</details>

#### 缺口

- 未运行真实数据源、离线环境或当前公开 CLI。
  **影响**：不能把源码检查换算为可用范围、数据完整性或限额。
  **进一步探讨**：用合成或已获准资料对照行数、交易日、真实来源、上游和显示截断。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账号、数据同步和看板目录改变时，哪些状态是共享的，哪些需要独立复核？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

作者说明 OAuth 和 API Key 与同一系统用户的 CLI 共用。Host 针对账号动作要求连接 peer，登录尝试和切换串行，API Key 经子进程 stdin 传递；错误处理检查所提交的字符串会不会出现在公开错误中。退出需要 UI 明确确认。源码只能确定这些入口的状态和约束，不能推断服务端撤销和所有设备的凭据状态。同步另有默认关闭的调度，根据实际数据库维护状态，输出最近动作、最近同步与最近成功同步。成功判定要求当前动作成功且质量标志未明确失败。关闭宿主会停止定时并中止本组件任务，不能由此判断此前维护都成功。

修改看板前校验当前目录与页面修订。新内容文件先写，再写修订指针；成功后尝试退休前一版内容。保留修订指针不会使旧 HTML 成为可任意回滚的历史。0.1.3 的迁移先保存来源清单及摘要，复制逐页检查，结束后再次核对来源，发生变化会拒绝切换。目录配置在复制成功后才更新；失败可能留已复制页，内容相同的页可在重试跳过，不能宣称跨目录都撤回。看板在宿主隔离的 iframe 中，用策略和带标识的端口接入允许的声明式刷新。它降低页面接线的交叉，但不能据这段源码认定所有宿主版本的安全策略、部件和 Web 内容都已完整验证。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugins/hithink-finance/README.md:17-31](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/README.md#L17-L31)

作者明确共享凭据与数据库及宿主内调度。

<details>
<summary>查看原文（15行）</summary>

```text
### 用 OAuth 或 API Key 连接账号

在「设置 → 账号连接」点击「连接账号」，即可打开同花顺官方 OAuth 授权窗口，扫码并确认。等待授权时，侧栏会显示状态，可以点「打开授权窗口」继续，或点「取消授权」。

![侧栏等待同花顺 OAuth 授权，提供继续打开和取消入口](assets/docs/oauth-authorization.png)

也可以在设置中输入 API Key，验证通过后即可取数。两种方式都保存时，可以从设置切换当前连接。凭据与同一系统用户下的同花顺金融数据 CLI 共用，切换或断开会同步影响该用户的其他 CLI 会话。

![账号已通过 OAuth 连接，旁边显示已保存的 API Key 和切换按钮](assets/docs/account-connection.png)

### 管理和自动同步本地数据

打开「设置 → 本地数据」，可查看 CLI 当前使用的 DuckDB、行情截至日期和同步记录。首次使用可初始化数据库，之后可以立即同步、校验数据或重建复权因子。同步使用「账号连接」中启用的凭据。已经在同一台电脑配置好 CLI 的用户可以复用原有数据库。

「启用每日定时同步」可设置北京时间的运行时刻，预填为 08:00。同步在 DSH 宿主运行时执行。关机或退出后错过的任务可以用「立即同步」补做。Desktop 和 Web 使用同一数据库时共用该时段的同步记录。
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/src/host/account.js:161-207](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/account.js#L161-L207)

串行凭据动作，stdin 和退出确认。

<details>
<summary>查看原文（47行）</summary>

```text
  function changeCredential(peer, argv, operation, stdin) {
    if (!peer) return failure(new FinanceError('FINANCE_UI_REQUIRED', '请从插件账号页操作。'), snapshot);
    if (attempt || change) return failure(new FinanceError('AUTH_CHANGE_PENDING', '已有账号操作正在进行。请稍后重试。'), snapshot);
    revision += 1;
    outcome = undefined;
    change = (async () => {
      let problem;
      try {
        checkedEnvelope(await cli.run(argv, { signal, stdin }), operation);
      } catch (error) {
        // Preserve the public message only for operations that received a credential.
        problem = stdin === undefined ? error : safeKeyFailure(error, stdin);
      }
      try {
        snapshot = await readStatus(cli, signal);
        if (problem) return failure(problem, snapshot);
        return reply(snapshot, snapshot.connected ? 'connected' : 'idle');
      } catch (error) {
        return failure(problem ?? (stdin === undefined ? error : safeKeyFailure(error, stdin)), snapshot);
      } finally {
        revision += 1;
        change = undefined;
      }
    })();
    return change;
  }

  function loginApiKey(peer, value) {
    const key = typeof value === 'string' ? value.trim() : '';
    if (!key || Buffer.byteLength(key, 'utf8') > 16 * 1024 || /[\u0000-\u001f\u007f]/.test(key)) {
      return failure(new FinanceError('FINANCE_INVALID_API_KEY_INPUT', '请输入单行 API Key。'), snapshot);
    }
    return changeCredential(peer, ['auth', 'login', '--method', 'api-key', '--api-key-stdin'], 'auth.login', key);
  }

  function selectMethod(peer, method) {
    if (method !== 'oauth' && method !== 'api-key') {
      return failure(new FinanceError('FINANCE_INVALID_AUTH_METHOD', '请选择账号授权或 API Key。'), snapshot);
    }
    return changeCredential(peer, ['auth', 'use', method], 'auth.use');
  }

  function signOut(peer, confirm) {
    if (!peer || confirm !== true) {
      return failure(new FinanceError('AUTH_CONFIRM_REQUIRED', '请在插件账号页确认退出共享的本机凭证。'), snapshot);
    }
    return changeCredential(peer, ['auth', 'logout'], 'auth.logout');
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/account.js:34-40](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/account.js#L34-L40)

公开错误的提交值检查。

```text
function safeKeyFailure(error, submittedKey) {
  const { code, message } = publicError(error);
  if (code.includes(submittedKey) || message.includes(submittedKey)) {
    return new FinanceError('FINANCE_KEY_VERIFICATION_FAILED', 'API Key 验证未完成。请检查凭证后重试。');
  }
  return new FinanceError(code, message);
}
```

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/data-management.js:158-180](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/data-management.js#L158-L180)

同步回执区分动作、成功与时段去重。

<details>
<summary>查看原文（23行）</summary>

```text
  async function flushReceipt(filename) {
    const receipt = completed.get(filename);
    if (!receipt) return;
    const { root, jobId, finished } = receipt;
    await writeLocked(root, undefined, async () => {
      const state = await readJson(filename, {});
      if (state.active?.id !== jobId) return;
      delete state.active;
      state.lastAction = finished;
      if (finished.action === 'sync') {
        state.lastSync = finished;
        if (finished.ok && finished.quality?.passed !== false) state.lastSuccessfulSync = finished;
      }
      await writeAtomic(filename, JSON.stringify(state), { replace: true });
    });
    if (completed.get(filename) === receipt) completed.delete(filename);
  }

  async function skipScheduledSlot(state, slot) {
    const settings = await schedule();
    const alreadySynced = [state.lastSync?.startedAt, state.lastSync?.finishedAt].some((time) =>
      Number.isFinite(time) && dayFormat.format(time) + ' ' + timeFormat.format(time) === slot);
    return state.scheduledSlot === slot || alreadySynced || !settings.enabled || settings.time !== slot.slice(-5);
```

</details>

**依据 5 · 源码核查**：[dsh-plugins/hithink-finance/src/host/data-management.js:223-235](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/data-management.js#L223-L235)

只在开关启用且当前宿主 tick 命中时启动。

<details>
<summary>查看原文（13行）</summary>

```text
  async function runClock() {
    if (signal.aborted || clockBusy) return;
    const timestamp = now();
    const time = timeFormat.format(timestamp);
    const slot = dayFormat.format(timestamp) + ' ' + time;
    clockBusy = true;
    try {
      await Promise.allSettled([...completed.keys()].map(flushReceipt));
      if (slot === lastTimerSlot) return;
      const settings = await schedule();
      if (settings.enabled && settings.time === time && await startJob('sync', slot)) lastTimerSlot = slot;
    } finally {
      clockBusy = false;
```

</details>

**依据 6 · 源码核查**：[dsh-plugins/hithink-finance/src/host/index.js:47-55](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/index.js#L47-L55)

卸载停止计时并等待后台操作。

```text
  mountFinanceBridge(ctx, account, workbench, data);
  const syncClock = setInterval(() => { void data.tick().catch(() => {}); }, 15_000);
  syncClock.unref();
  void data.tick().catch(() => {});
  ctx.effect(() => async () => {
    clearInterval(syncClock);
    lifetime.abort();
    await Promise.allSettled([account.close(), workbench.close(), data.close(), ...pending]);
  });
```

**依据 7 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-store.js:113-145](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-store.js#L113-L145)

版本指针提交和退休旧文档。

<details>
<summary>查看原文（33行）</summary>

```text
async function publish(path, page, signal) {
  if (!(await isManagedDirectory(path))) throw notFound();
  const blob = randomUUID();
  const { html, revision, ...summary } = page;
  const filename = htmlName(revision, blob);
  const staged = [];
  try {
    if (!page.deleted) {
      const document = join(path, filename);
      await writeExclusive(document, html, signal);
      staged.push(document);
      const metadata = join(path, `${blob}.page`);
      await writeExclusive(metadata, JSON.stringify({ ...summary, revision }), signal);
      staged.push(metadata);
    }
    // The revision claim is immutable even after its previous document is retired.
    await writeAtomic(join(path, `${revision}.json`), page.deleted ? '-' : blob, { signal });
    return filename;
  } catch (error) {
    await Promise.allSettled(staged.map((file) => rm(file, { force: true })));
    if (error.code === 'EEXIST') throw conflict();
    throw error;
  }
}

async function retireVersion(path, revision) {
  const claim = await regularFile(path, `${revision}.json`, 36);
  const blob = claim && await readFile(claim, 'utf8');
  if (!isPageId(blob) || !(await isManagedDirectory(path))) return;
  await Promise.allSettled([
    rm(join(path, `${blob}.page`), { force: true }),
    rm(join(path, htmlName(revision, blob)), { force: true }),
  ]);
```

</details>

**依据 8 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-store.js:245-255](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-store.js#L245-L255)

核对完整来源清单避免中途新增或变更。

<details>
<summary>查看原文（11行）</summary>

```text
async function verifySourceSnapshot(source, snapshot, signal) {
  // Catch external file changes as well as guarding plugin writes with the storage lock.
  let unchanged = 0;
  for (const id of await managedBoardIds(source)) {
    signal?.throwIfAborted();
    const page = await savedBoard(source, id, signal);
    if (!page || page.deleted) continue;
    if (pageDigest(page) !== snapshot.get(id)) throw migrationSourceChanged();
    unchanged += 1;
  }
  if (unchanged !== snapshot.size) throw migrationSourceChanged();
```

</details>

**依据 9 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-store.js:281-299](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-store.js#L281-L299)

迁移复制、收尾与可复用页边界。

<details>
<summary>查看原文（19行）</summary>

```text
async function migrateBoards(source, target, signal) {
  try {
    const { plan, snapshot, skipped } = await planMigration(source, target, signal);
    for (const id of plan) {
      signal?.throwIfAborted();
      const page = await savedBoard(source, id, signal);
      if (!page || page.deleted || pageDigest(page) !== snapshot.get(id)) throw migrationSourceChanged();
      const path = boardPath(target, id);
      if (await statIfPresent(path)) throw migrationConflict(page);
      await installPage(target, path, page, signal);
    }
    if (source !== target) {
      await verifySourceSnapshot(source, snapshot, signal);
    }
    return { copied: plan.length, skipped, count: snapshot.size };
  } catch (error) {
    if (error instanceof FinanceError) throw error;
    throw pageError('MIGRATION_FAILED', '看板迁移未完成。请检查目录或重试。已经复制的相同看板会在重试时跳过。');
  }
```

</details>

**依据 10 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-storage.js:81-105](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-storage.js#L81-L105)

迁移完成后才更新选用目录。

<details>
<summary>查看原文（25行）</summary>

```text
    return write(signal, async () => {
      const state = await settings();
      const { config, defaultDirectory, directory: previousDirectory } = state;
      confirmDirectory(input.expectedDirectory, previousDirectory);
      const directory = await directoryPath(requested === null ? defaultDirectory : resolve(requested), true);
      if (requested === null && directory !== defaultDirectory) throw unavailable();
      const child = relative(config, directory);
      if (!child || (!isAbsolute(child) && child !== '..' && !child.startsWith(`..${sep}`))) throw unavailable();
      const probe = join(directory, `.dsh-write-${randomUUID()}.tmp`);
      try {
        await writeAtomic(probe, '', { signal });
        await rm(probe);
      } catch {
        throw unavailable();
      }
      const counts = input.migrateExisting ? await migrate(await checkLocation(state), directory) : noMigration;
      if (directory !== previousDirectory) {
        try {
          await writeAtomic(join(config, settingsFile), JSON.stringify({ directory: directory === defaultDirectory ? null : directory }),
            { signal, replace: true });
        } catch {
          throw unavailable();
        }
      }
      return { directory, defaultDirectory, previousDirectory, ...counts };
```

</details>

**依据 11 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-store.js:362-379](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-store.js#L362-L379)

锁内校验修订且对旧内容尽力退休。

<details>
<summary>查看原文（18行）</summary>

```text
  async function mutate(input, remove, signal) {
    const { id, revision } = input;
    if (!isRevision(revision)) throw conflict();
    if (!isPageId(id)) throw notFound();
    return storage.write(signal, async () => {
      const directory = await location(signal, input.expectedDirectory, true);
      const path = boardPath(directory, id);
      const original = await requirePage(path, id, false, signal);
      if (revision !== original.revision) throw conflict();
      let updated = { id, revision: revision + 1, deleted: true };
      if (!remove) {
        const content = pageContent(input.title, input.html);
        await validateBindings(content.queries);
        updated = { ...original, ...content, revision: revision + 1, updatedAt: new Date().toISOString() };
      }
      const filename = await publish(path, updated, signal);
      await retireVersion(path, revision).catch(() => {});
      return remove ? { id } : { ...updated, directory, file: join(path, filename) };
```

</details>

**依据 12 · 源码核查**：[dsh-plugins/hithink-finance/src/client/workbench-frame.js:58-85](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/client/workbench-frame.js#L58-L85)

框架策略和通信身份校验。

<details>
<summary>查看原文（28行）</summary>

```text
  const bindingScript = token
    ? `<script nonce="${token}">(${bindDocument})(${JSON.stringify(token)},${JSON.stringify(channel)},${JSON.stringify(frameParentOrigin())});</script>`
    : '';
  return {
    scriptsRemoved,
    srcDoc: `${documentStart}<meta http-equiv="Content-Security-Policy" content="${pagePolicy}; script-src ${scriptSource}">
<style>:root{color-scheme:light dark;font:14px/1.55 system-ui,sans-serif}body{margin:0;padding:16px}table{border-collapse:collapse;width:100%;font-variant-numeric:tabular-nums}th,td{padding:6px 9px;text-align:start;border-bottom:1px solid color-mix(in srgb,currentColor 20%,transparent)}th{white-space:nowrap}pre{white-space:pre-wrap;overflow-wrap:anywhere}canvas.hf-page-line{display:block;width:100%;height:180px}.hf-page-table{overflow:auto}</style>
<body>${html}${bindingScript}</body></html>`,
  };
}

export function buildInteractiveDocument(source) {
  const { html } = cleanHtml(source, true);
  return `${documentStart}<meta http-equiv="Content-Security-Policy" content="${pagePolicy}; script-src 'unsafe-inline'">
<body>${html}</body></html>`;
}

export function buildOfficialSample(source) {
  const policy = `<meta http-equiv="Content-Security-Policy" content="${pagePolicy}; script-src 'unsafe-inline'">`;
  return /<head(?:\s[^>]*)?>/i.test(source)
    ? source.replace(/<head(?:\s[^>]*)?>/i, (head) => head + policy)
    : `${documentStart}${policy}${source}</html>`;
}

export function acceptsFramePort(event, frame, token) {
  if (event.origin !== 'null' || !frame || event.source !== frame) return false;
  return event.data?.type === channel && event.data?.token === token && event.ports.length === 1;
}
```

</details>

**依据 13 · 源码核查**：[dsh-plugins/hithink-finance/src/client/workbench.js:343-357](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/client/workbench.js#L343-L357)

分别挂起声明式与显式交互预览。

<details>
<summary>查看原文（15行）</summary>

```text
    (dynamic || scriptsRemoved > 0) && h('div', { className: 'hf-wb-runbar' },
      h('div', null,
        dynamic && h('p', { role: state.failed ? 'alert' : 'status', className: state.failed ? 'hf-wb-error' : 'hf-wb-quiet' },
          state.label || '正在连接页面…'),
        scriptsRemoved > 0 && h('p', { className: 'hf-wb-quiet' }, previewDescription)),
      dynamic && h(Button, { icon: 'refresh', disabled: state.busy || !port.current, onClick: refresh }, '刷新数据'),
      supportsInteractive && h(Button, { 'aria-pressed': interactive, onClick: turnOnInteractive }, interactive ? '返回静态预览' : '运行内联脚本')),
    h('iframe', {
      key: interactiveDocument ? 'interactive' : 'declarative', ref: frame, title: page.title, className: 'hf-wb-frame',
      sandbox: 'allow-scripts', referrerPolicy: 'no-referrer', credentialless: '',
      srcDoc: interactiveDocument ?? srcDoc,
      onLoad: interactiveDocument ? () => {
        if (loadedInteractive.current) setInteractive(false);
        loadedInteractive.current = true;
      } : undefined,
```

</details>

#### 缺口

- 未运行真实用户凭据、目录并发或不同 DSH Host 的 iframe 策略。
  **影响**：不能声明账户退出和跨进程目录切换已完成端到端验收。
  **进一步探讨**：用合成页面与假凭据场景观察配置写失败、迁移部分复制、旧页冲突和普通退出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 已有许可的用户如何限制试用范围，哪些资源和退路仍要由使用者承担？

**研究主题**：效果与总成本、采用判断

#### 完整回答

可控用例是已获得历史数据权限且经常需复核同一口径的研究人员，在单独的测试环境验证一份样本表的日期、缺失项和来源，再比较手工表格。先用合成表或既有许可下的脱敏资料，创建独立看板，核对同一修订的回读和冲突提示。若需要严格不出网，仅观察带已有数据的页面或已明确验证为本地的查询。没有作者以外的使用任务和收益数据，因此不能从界面做得便捷推断研究质量或投入回报。

Node 和 DSH 要求由清单声明，CLI 作为边界依赖记录 latest，开发锁文件不能充当使用时的运行清单。首次要核对插件与最终 CLI 版本、账号、更新目录和本地数据；持续要计模型和渲染、数据访问/维护及人工复核成本。未测实际费用、等待或合格率。若数据来源与要求不符、截断不清、目录冲突或共享系统账号不适合测试，回到原有数据表。停定时同步、移除 DSH 插件和从共享 CLI 退出是不同动作，应按真实选择逐项确认。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/hithink-finance/package.json:27-52](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/package.json#L27-L52)

宿主要求、打包和 CLI 浮动依赖。

<details>
<summary>查看原文（26行）</summary>

```text
  "scripts": {
    "build": "node scripts/sync-workbench-samples.mjs && node scripts/build-client.mjs",
    "pretest": "node scripts/sync-workbench-samples.mjs",
    "test": "node --test",
    "verify:release-package": "node scripts/verify-release-package.mjs",
    "prepack": "npm run build"
  },
  "engines": {
    "node": "^22.13.0 || >=24.0.0",
    "dsh": ">=0.2.0-rc.1"
  },
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    }
  },
  "dependencies": {
    "@hithink-tech/hithink-finance-cli": "latest"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-tools": ">=0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.2-alpha.2 || ^0.2.3-alpha.1",
    "@deepseek-ai/dsh-typert-protocol": ">=0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.2-alpha.2 || ^0.2.3-alpha.1"
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/package-lock.json:722-726](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/package-lock.json#L722-L726)

开发快照记录当时解析的 CLI。

```text
    "node_modules/@hithink-tech/hithink-finance-cli": {
      "version": "0.2.6",
      "resolved": "https://registry.npmmirror.com/@hithink-tech/hithink-finance-cli/-/hithink-finance-cli-0.2.6.tgz",
      "integrity": "sha512-lpFQwzVYlYHUSW/nG/ls+04fUUNbdWFXfFXuRu2S8UpdWrw6A2SqWvqlIuKcm+RM6QgLqjbN/uGhnCiPAZSFeA==",
      "hasInstallScript": true,
```

**依据 3 · 作者声明**：[dsh-plugins/hithink-finance/README.md:164-185](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/README.md#L164-L185)

作者说明更新、卸载及运行前提。

<details>
<summary>查看原文（22行）</summary>

````text
## 更新与卸载

更新或恢复指定版本时，按[安装步骤](#安装)使用带目标版本号的 npm 包名或该版本的 `.tgz`，再重启 DSH。

卸载可在「插件 → 已安装」操作。也可以从终端执行下面的命令。Desktop 使用自带的 `dsh.cmd`，将 `web` 换成 `desktop`，并在操作前完全退出应用。

```sh
dsh plugin --profile web remove @hithink-tech/dsh-finance
```

使用问题可通过项目 Issues 反馈。 [Financial-API Issues](https://github.com/Hithink-Tech-Org/Financial-API/issues)

## 从源码构建

在仓库根目录执行以下命令，使用 Node.js 22.13 或更高的 22.x 版本，或 Node.js 24 及以上版本。`npm pack` 会在子目录生成安装包，文件名中的版本号取自插件的 `package.json`。

```sh
cd dsh-plugins/hithink-finance
npm ci --ignore-scripts
npm test
npm pack
```
````

</details>

**依据 4 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:227-257](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-data.js#L227-L257)

查询选源必须和实际结果匹配。

<details>
<summary>查看原文（31行）</summary>

```text
async function workbenchRequest(cli, command, source, argv, signal) {
  let args = command === 'db.query' ? ['--db', await requireLocalDatabase(cli, signal), ...argv] : argv;
  if (source !== 'remote' && ['market.history', 'market.history-batch'].includes(command) &&
      (await schema(cli, command, signal)).coverage !== 'trading-calendar') {
    if (source === 'local')
      throw new FinanceError('FINANCE_WORKBENCH_CLI_UPGRADE', '当前 CLI 版本无法验证本地日线覆盖。请更新金融数据插件。');
    source = 'remote';
    args = ['--source', source, ...argv.slice(2)];
  }
  return { args, source };
}

export async function runWorkbenchQuery(cli, command, { source, argv }, signal, maxCaptureBytes = 512 * 1024) {
  const localPanel = command === 'db.query';
  try {
    const request = await workbenchRequest(cli, command, source, argv, signal);
    source = request.source;
    const envelope = checkedEnvelope(await cli.run(request.args, {
      signal, timeoutMs: 25_000, maxCaptureBytes,
    }), command);
    const actual = envelope.meta?.source ?? (localPanel ? 'local' : undefined);
    if (!['local', 'remote', 'mixed'].includes(actual) || (source !== 'auto' && actual !== source)) {
      throw new FinanceError('FINANCE_WORKBENCH_SOURCE_MISMATCH', 'CLI 返回的数据来源与页面要求不一致。');
    }
    const id = requestId(envelope.meta?.request_id ?? envelope.meta?.requestId);
    let data = envelope.data;
    if (localPanel) data = { item: data };
    if (command === 'market.history' && actual === 'local' && Array.isArray(data))
      data = localHistoryPayload(data);
    return { data, meta: { source: actual, fetchedAt: new Date().toISOString(), ...(id ? { requestId: id } : {}) },
      truncated: envelope.meta?.truncated === true };
```

</details>

**依据 5 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-store.js:362-379](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-store.js#L362-L379)

回读修订冲突守卫及可见退出边界。

<details>
<summary>查看原文（18行）</summary>

```text
  async function mutate(input, remove, signal) {
    const { id, revision } = input;
    if (!isRevision(revision)) throw conflict();
    if (!isPageId(id)) throw notFound();
    return storage.write(signal, async () => {
      const directory = await location(signal, input.expectedDirectory, true);
      const path = boardPath(directory, id);
      const original = await requirePage(path, id, false, signal);
      if (revision !== original.revision) throw conflict();
      let updated = { id, revision: revision + 1, deleted: true };
      if (!remove) {
        const content = pageContent(input.title, input.html);
        await validateBindings(content.queries);
        updated = { ...original, ...content, revision: revision + 1, updatedAt: new Date().toISOString() };
      }
      const filename = await publish(path, updated, signal);
      await retireVersion(path, revision).catch(() => {});
      return remove ? { id } : { ...updated, directory, file: join(path, filename) };
```

</details>

#### 缺口

- 没有实际查询额度、运行时长和用户迭代记录。
  **影响**：不能报告投资或生产使用效益。
  **进一步探讨**：在同一已许可样表上测来源核对、重新打开、等待和失败恢复所需步骤。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证把记录区间、真实选源和查询时间分别呈现会减少误读？

**研究主题**：新假设与验证、采用判断

#### 完整回答

拟在页面每次查询的摘要里分别列出记录区间、实际选源、查询结束时间和数据完整性，关联当前看板版本。现有桥接可给实际来源和 fetchedAt，但 UI 当前醒目标注「已更新」。如果上一次结果仍保留或服务只返回部分内容，应显式展示结果状态，不能单靠查询时间暗示新数据。对照用不含任何真实标的的样本，分别设置本地数据截止较早、auto 转远端、返回部分数据及旧页面修订四组。

同一用户在现有面板和试验版分别回答最新记录日、是否联网、结果是否完整及是否属于当前页面。用实际回执与保留的样表核对，不使用用户投资结果作为指标。若这些区分仍被误读，或新增显示让核对更慢，应简化信息，而非增加标签。方案未经本次执行。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench-data.js:244-257](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench-data.js#L244-L257)

可用的实际来源、时点和截断字段。

<details>
<summary>查看原文（14行）</summary>

```text
    const envelope = checkedEnvelope(await cli.run(request.args, {
      signal, timeoutMs: 25_000, maxCaptureBytes,
    }), command);
    const actual = envelope.meta?.source ?? (localPanel ? 'local' : undefined);
    if (!['local', 'remote', 'mixed'].includes(actual) || (source !== 'auto' && actual !== source)) {
      throw new FinanceError('FINANCE_WORKBENCH_SOURCE_MISMATCH', 'CLI 返回的数据来源与页面要求不一致。');
    }
    const id = requestId(envelope.meta?.request_id ?? envelope.meta?.requestId);
    let data = envelope.data;
    if (localPanel) data = { item: data };
    if (command === 'market.history' && actual === 'local' && Array.isArray(data))
      data = localHistoryPayload(data);
    return { data, meta: { source: actual, fetchedAt: new Date().toISOString(), ...(id ? { requestId: id } : {}) },
      truncated: envelope.meta?.truncated === true };
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/hithink-finance/src/client/workbench.js:165-171](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/client/workbench.js#L165-L171)

已更新标签可作为现有界面基线。

```text
function pageQueryState(results) {
  const failures = results.filter(([, result]) => !result?.ok);
  const success = results.find(([, result]) => result?.ok)?.[1];
  let label = '页面未声明数据查询。';
  if (failures.length) label = failures[0][1]?.error?.message ?? '有数据未能刷新。';
  else if (success) label = `已更新 · ${formatDate(success.meta?.fetchedAt ?? Date.now())}`;
  return { label, failed: Boolean(failures.length) };
```

**依据 3 · 源码核查**：[dsh-plugins/hithink-finance/src/host/workbench.js:105-112](https://github.com/Hithink-Tech-Org/Financial-API/blob/a195b9e376c0ef47641e04ea0a480ed5710929df/dsh-plugins/hithink-finance/src/host/workbench.js#L105-L112)

看板修订冲突可作为独立验证样例。

```text
  async function query({ pageId, revision, name, params, source, expectedDirectory }) {
    const page = library.has(pageId) ? await templateDocument(pageId) : await store.get(pageId, signal, expectedDirectory);
    if (page.revision !== undefined && (!isRevision(revision) || revision !== page.revision)) {
      throw pageError('CONFLICT', '页面已更新，请重新打开后再刷新。');
    }
    const binding = page.queries.find((entry) => entry.name === name);
    if (!binding) throw invalidQuery('当前页面未声明此查询。');
    const request = queryArguments(binding, params, source);
```

#### 缺口

- 未形成动态 UI 对照及受试操作结果。
  **影响**：不能将方案当作已交付能力或证实减少误读。
  **进一步探讨**：用同一人工样表及固定回执做双布局盲核。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
