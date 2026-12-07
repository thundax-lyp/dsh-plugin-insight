# 智能 UI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bf08a13](https://github.com/gulagala001/dsh-intelligent-ui/tree/bf08a1367860e1ae6b8e5baefe2f89ab90c59462)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gulagala001/dsh-intelligent-ui) [![npm 30d 1,294](https://img.shields.io/static/v1?label=npm+30d&message=1%2C294&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-intelligent-ui) [![最新发布 2026-10-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-intelligent-ui)
<!-- END META -->

> **功能**：Host 提供 Skill、文件存储与经会话校验的状态 API；Web 通过 DSH 助手输出槽渲染交互式回答。

> **亮点**：用户可在会话中重复调整数值，减少用普通文字重问相同公式。[Q01](#research-q01)

> **主要限制**：Host 请求经过 connection 拒绝判定，再以会话、轮、步骤与块序号验证助手当时的完整源文。[Q02](#research-q02)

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
  - [Q01 · 从一段模型回答到可修改的分摊界面，实际入口在哪里？](#detail-section-11)
  - [Q02 · 状态版本冲突或模型答案改变时，还能相信恢复的控件数据吗？](#detail-section-12)
  - [Q03 · 本地调参相比反复问模型，能否节约时间和调用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要重复调整分摊或模拟参数的工作区成员，以文字答复重问或自己改表作为原办法。

简单计算用文本说明或公式表即可，复杂交互需要检查结果和保存状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 对话内交互和展开 | 兼容 DSH 渲染器 |
| Host 路由 | 可验证的交互状态 | 会话源块完整 |
| Skill | 引导模型生成内容 | 语法与组件目录 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Host 提供 Skill、文件存储与经会话校验的状态 API；Web 通过 DSH 助手输出槽渲染交互式回答。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 简单计算用文本说明或公式表即可，复杂交互需要检查结果和保存状态。 | 确认原状态 |
| 检查代表路径 | 重复调整单一公式的 DSH 用户可用合成账单对照。 | 作者的分摊、局部交互与导出示例。 |
| 对照和恢复 | 以简短固定分账样本和一个改变后的源块测调用数与正确率。 | 没有证据承诺降低模型成本或适用于任意任务。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容 Host 与合成公式 | 核接口和版本 | 部署耗时未知 |
| 持续 | 交互状态及来源数据 | 核公式和写入 | 调用数和准确率未测 |
| 恢复 | 已核公式表或导出 | 确认会话状态 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 用户可在会话中重复调整数值，减少用普通文字重问相同公式。 | 没有证据承诺降低模型成本或适用于任意任务。 |
| 假设目标 | 未验证假设：相同公式重复输入时，本地交互可以减少重问次数。 | 未测试输入复杂度、交互速度或算式正确性。 |

> **思考**：Host 请求经过 connection 拒绝判定，再以会话、轮、步骤与块序号验证助手当时的完整源文。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用户可在会话中重复调整数值，减少用普通文字重问相同公式。[Q01](#research-q01)

定位与验证完成的助手块。 Host 请求经过 connection 拒绝判定，再以会话、轮、步骤与块序号验证助手当时的完整源文。

<a id="detail-section-5"></a>

### 1.4 主要限制

Host 请求经过 connection 拒绝判定，再以会话、轮、步骤与块序号验证助手当时的完整源文。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

重复调整单一公式的 DSH 用户可用合成账单对照。相比反复请求模型，界面可记录同一公式的局部参数。结果错或状态冲突时退回已核的公式表。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.mjs、scripts/build.mjs、src/client/index.jsx、README.md、src/host/service.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host/Web、源文绑定和交互范围。没有运行宿主、模型或真实会话。
- 下一步：以简短固定分账样本和一个改变后的源块测调用数与正确率。

**分析版本**

- **仓库**：[gulagala001/dsh-intelligent-ui](https://github.com/gulagala001/dsh-intelligent-ui)
- **版本号**：0.2.2-rc.3.iui.1.0.21（[固定提交 bf08a13](https://github.com/gulagala001/dsh-intelligent-ui/tree/bf08a1367860e1ae6b8e5baefe2f89ab90c59462)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：相同公式重复输入时，本地交互可以减少重问次数。[Q03](#research-q03)

以简短固定分账样本和一个改变后的源块测调用数与正确率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 20 | 4841 | — | — | 22957 |
| .mjs | source | 33 | 3176 | 2963 | 131 | — |
| .jsx | source | 11 | 1440 | 1329 | 78 | — |
| .mjs | test | 51 | 7673 | 7311 | 96 | — |
| .mjs | example | 5 | 590 | 552 | 27 | — |
| .jsx | example | 6 | 983 | 842 | 121 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/gulagala001/dsh-intelligent-ui/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/gulagala001/dsh-intelligent-ui/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/gulagala001/dsh-intelligent-ui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用户在 DSH 中反复调计算参数时，能否得到正确的本地结果，并在刷新后识别保存状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从一段模型回答到可修改的分摊界面，实际入口在哪里？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户可在会话中重复调整数值，减少用普通文字重问相同公式。DSH Assistant 适配器给完成的 UI 块呈现交互与展开入口，Host 校验源块后记录状态。合格验收是使用固定金额和人数，调参结果等于同公式独立计算，刷新时恢复原数据或明确提示未保存。计算示例来自作者，本轮未运行。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/cordis.patch.yml#L1-L3)

同名 DSH bundle 插入 Host。

```text
- insert:
    - id: intelligent-ui
      name: dsh-intelligent-ui
```

**依据 2 · 源码核查**：[src/index.mjs:7-17](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/src/index.mjs#L7-L17)

Host 注入会话服务、初始化存储和注册 Skill。

<details>
<summary>查看原文（11行）</summary>

```text
export const name = 'intelligent-ui';
export const inject = ['sessions', 'sessionPersistence', 'skills'];

export async function apply(ctx, config = {}) {
  const homeProvider = ctx.get('dshHomePath');
  const home = typeof homeProvider === 'function' ? homeProvider() : homeProvider;
  if (!home && !config.dataDir) throw new Error('intelligent-ui requires the native host data directory');
  const storage = new StateStorage(config.dataDir ?? join(home, 'intelligent-ui', 'state'));
  await storage.initialize();
  ctx.effect(() => () => storage.close(), 'intelligent-ui.storage');
  installSkill(ctx);
```

</details>

**依据 3 · 源码核查**：[src/index.mjs:30-32](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/src/index.mjs#L30-L32)

注入后实际挂载状态 API。

```text
  ctx.inject(['webServer', 'connection'], web => {
    web.effect(() => web.webServer.register({ kind: 'prefix', path: '/intelligent-ui/api', handler: createApiHandler(web, storage, { version: manifest.version, hostVersion, sdkVersion }) }), 'intelligent-ui.api');
  });
```

**依据 4 · 源码核查**：[scripts/build.mjs:42-50](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/scripts/build.mjs#L42-L50)

客户端构建映射及宿主前端依赖。

```text
await writeReferences();
await mkdir(new URL('../lib/',import.meta.url),{recursive:true});
await build({
  entryPoints:[fileURLToPath(new URL('../src/client/index.jsx',import.meta.url))],
  outfile:fileURLToPath(new URL('../lib/client.js',import.meta.url)),
  bundle:true,format:'cjs',platform:'browser',target:'es2022',jsx:'transform',minifySyntax:true,minifyWhitespace:true,keepNames:true,
  external:['react','react-dom','react/jsx-runtime','@deepseek-ai/*'],
  banner:{js:'window.__ModuleLoader__.load({id:"dsh-intelligent-ui",factory:(require)=>{var module={exports:{}};var exports=module.exports;'},
  footer:{js:'return module.exports;}});'},
```

**依据 5 · 源码核查**：[src/client/index.jsx:16-37](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/src/client/index.jsx#L16-L37)

真实会话适配器、展开页签、主入口。

<details>
<summary>查看原文（22行）</summary>

```text
export function apply(ctx) {
  ctx.inject(['remote.session', 'remote.subagents'], scope => applySessionTimeZone(scope));
  const bridge = createSessionBridge(ctx);
  ctx.effect(() => () => { bridge.dispose(); disposeDocuments(); }, 'intelligent-ui: native Session bridge');
  const pane = installArtifactPane(ctx, { Surface: IntelligentSurface, bridge, Button });
  function InlineSurface(props) {
    const { source, streaming, sessionId, blockId } = props;
    useEffect(() => { pane.update({ source, streaming, sessionId, blockId }); }, [source, streaming, sessionId, blockId]);
    return <IntelligentSurface {...props} />;
  }
  ctx.effect(() => () => pane.dispose(), 'intelligent-ui: artifact tab');
  ctx.effect(() => {
    const style = document.createElement('style'); style.dataset.plugin = 'dsh-intelligent-ui/entrance';
    style.textContent = surfaceStyles + entranceStyles + '.iui-artifact-pane{padding:16px;min-width:0}.iui-artifact-placeholder{padding:20px;font-size:14px;color:var(--dsw-alias-label-secondary)}';
    document.head.append(style); return () => style.remove();
  }, 'intelligent-ui: local entrance styles');
  ctx.slots.inject('shell.overlay', () => ctx.slots.register({ name: 'shell.overlay',
    id: 'dsh-intelligent-ui/entrance', order: 30 }, () => <IntelligentEntrance bridge={bridge} Button={Button} ChatIcon={IconNewChatOutlineRegular} />));
  ctx.slots.inject('conversation.chat.node', () => decorateAssistantSlot(ctx.slots, Native =>
    createAssistantAdapter(Native, { Surface: InlineSurface, bridge, MarkdownText,
      onUnsupported: info => console.warn('[intelligent-ui] Unsupported native presentation', info),
      expand: item => pane.expand(item) })));
```

</details>

**依据 6 · 作者声明**：[README.md:49-63](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/README.md#L49-L63)

作者的分摊、局部交互与导出示例。

<details>
<summary>查看原文（15行）</summary>

````text
### 2. 先试一件事

鼠标移到侧栏的 **新会话** 上，点右边出现的 **Chat**；或者在普通会话里输入 `/intelligent-ui`。然后问：

```text
做一个可调整的分账工具：账单387元，加8%服务费，5人均分。人数、金额和服务费都能修改。
```

回答里会出现一个分账工具，一开始每人 83.59 元。改人数或金额，结果当场更新，不会再调用模型。

## 能做什么

- **28 种组件**：文字、图片、卡片、指标、表格、图表、数字输入、下拉选择、滑块、清单和表单，可以和普通文字混排。
- **本地联动**：调金额、人数、筛选条件或者玩小游戏，都在本地算，不花模型用量。只有你点了提交，才会接着和模型对话。
- **保存和导出**：你调过的设置按会话保存，刷新、重开都还在。可以展开成单独页签，复制源文或导出数据。
````

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 状态版本冲突或模型答案改变时，还能相信恢复的控件数据吗？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

Host 请求经过 connection 拒绝判定，再以会话、轮、步骤与块序号验证助手当时的完整源文。GET 发现旧源不匹配会展示新源和空状态，旧记录等正常版本写入后替换；POST 接受限定字段并再次验块。客户端 SDK 构建钉住上游版本，与具体渲染器适配有关。固定源码不证明部署环境为多用户授权模型。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/service.mjs:6-25](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/src/host/service.mjs#L6-L25)

定位与验证完成的助手块。

<details>
<summary>查看原文（20行）</summary>

```text
export async function verifyBlock(ctx, sessionId, block, expectedSource) {
  const [turn, step, textIndex, ordinal] = identity(sessionId, block);
  const live = ctx.sessions.get(sessionId);
  let events, handle;
  try {
    if (live) events = live.snapshotEvents();
    else {
      if (!(await ctx.sessionPersistence.stat(sessionId))) throw new StateError(404, 'Session does not exist');
      handle = await ctx.sessionPersistence.open(sessionId, 'read');
      events = (await handle.read()).events;
    }
    const matching = events.filter(event => event.type === 'assistant/message' && event.data.turn === turn && event.data.step === step);
    if (matching.length !== 1) throw new StateError(404, 'Assistant block does not exist');
    const content = matching[0].data.message.content[textIndex];
    if (content?.type !== 'text' || typeof content.text !== 'string') throw new StateError(404, 'Assistant text does not exist');
    const ui = splitResponse(content.text, { streaming: false }).find(part => part.kind === 'ui' && part.ordinal === ordinal);
    if (!ui?.complete) throw new StateError(404, 'Completed UI block does not exist');
    if (expectedSource !== undefined && ui.text !== expectedSource) throw new StateError(409, 'Source does not match the assistant block');
    return { source: ui.text, sourceRevision: sourceHash(ui.text) };
  } finally { await handle?.close(); }
```

</details>

**依据 2 · 源码核查**：[src/host/service.mjs:48-81](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/src/host/service.mjs#L48-L81)

处理拒绝、源变化、状态写入与错误。

<details>
<summary>查看原文（34行）</summary>

```text
export function createApiHandler(ctx, storage, { version, hostVersion, sdkVersion }) {
  return async (req, res) => {
    try {
      const rejection = ctx.connection.requestRejection(req);
      if (rejection !== undefined) { sendJson(res, rejection, { error: rejection === 401 ? 'Authentication required' : 'Request forbidden' }); return; }
      const url = new URL(req.url, 'http://localhost');
      if (url.pathname === '/intelligent-ui/api/health') {
        if (req.method !== 'GET') throw new StateError(405, 'Method not allowed');
        sendJson(res, 200, { version, hostVersion, sdkVersion, protocolVersion, componentsVersion, features: { statePersistence: true, localInteractions: true, nativeLoop: true } }); return;
      }
      if (url.pathname !== '/intelligent-ui/api/state') throw new StateError(404, 'Unknown endpoint');
      if (req.method === 'GET') {
        const session = url.searchParams.get('session'), block = url.searchParams.get('block');
        const original = await verifyBlock(ctx, session, block);
        const record = await storage.get(session, block);
        if (record && record.source !== original.source) {
          // Project only the verified current source. Keep the previous record
          // on disk until a user edit replaces it through the normal CAS path.
          sendJson(res, 200, { revision: record.revision, ...original, state: {}, protocolVersion, componentsVersion, persisted: false }); return;
        }
        sendJson(res, 200, record ?? { revision: 0, sourceRevision: original.sourceRevision, source: original.source, state: {}, protocolVersion, componentsVersion }); return;
      }
      if (req.method === 'POST') {
        const input = await readBody(req);
        const allowed = new Set(['session', 'block', 'expectedRevision', 'sourceRevision', 'source', 'state']);
        if (Object.keys(input).some(key => !allowed.has(key))) throw new StateError(400, 'Unknown state field');
        const record = await storage.save(input, value => verifyBlock(ctx, value.session, value.block, value.source));
        sendJson(res, 200, record); return;
      }
      throw new StateError(405, 'Method not allowed');
    } catch (error) {
      // Never disclose filesystem paths, credentials, raw persistence errors, or unverified records.
      const known = error instanceof StateError;
      sendJson(res, known ? error.statusCode : 500, { error: known ? error.message : 'State service failed', ...(known && error.record ? { record: error.record } : {}) });
```

</details>

**依据 3 · 源码核查**：[scripts/build.mjs:11-17](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/scripts/build.mjs#L11-L17)

构建要求明确版本。

```text
const pkg=JSON.parse(await readFile(new URL('../package.json',import.meta.url),'utf8'));
const hostVersion=pkg.devDependencies['@deepseek-ai/dsh'],pins=hostPins(hostVersion),require=createRequire(import.meta.url);
const expected={'@deepseek-ai/dsh':hostVersion,'@deepseek-ai/cordis':pins.cordis,'@deepseek-ai/schemastery':pins.schema};
for(const [name,version] of Object.entries(expected)){
  const installed=JSON.parse(await readFile(require.resolve(name+'/package.json'),'utf8')).version;
  if(installed!==version||pkg.devDependencies[name]!==version||pkg.peerDependencies[name]!==version)throw Error(`Host build requires ${name}@${version}, installed ${installed}`);
}
```

#### 缺口

- 真实并发写入与宿主版本兼容未运行。
  **影响**：无法用单个界面示例确认冲突提示和高频修改均可靠。
  **进一步探讨**：两个临时会话窗口改同一合成块，再检查源更新后展示。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地调参相比反复问模型，能否节约时间和调用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：相同公式重复输入时，本地交互可以减少重问次数。首次需匹配宿主和准备固定公式，用合成样本比文本及插件两个方案；持续复核计算准确与状态写入，故障回已核的公式表或导出数据。记录首次准备时间、每次调用数、耗时与恢复结果，均未测。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:59-80](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/README.md#L59-L80)

作者声明含本地交互和导出，不能替代实测。

<details>
<summary>查看原文（22行）</summary>

```text
## 能做什么

- **28 种组件**：文字、图片、卡片、指标、表格、图表、数字输入、下拉选择、滑块、清单和表单，可以和普通文字混排。
- **本地联动**：调金额、人数、筛选条件或者玩小游戏，都在本地算，不花模型用量。只有你点了提交，才会接着和模型对话。
- **保存和导出**：你调过的设置按会话保存，刷新、重开都还在。可以展开成单独页签，复制源文或导出数据。

### 调参数，马上看结果

![分账工具](docs/images/iui-1.0-calculator.png)

还能做套餐对比、可勾选的清单、聚餐计划、图形模拟和小游戏。更多例子见[示例](docs/examples.md)。

## 使用范围

| 情况 | 说明 |
| --- | --- |
| 明暗主题、窄屏、键盘 | 跟随 DSH 的配色、字体和控件，都能用 |
| 刷新、重开、重启 DSH | 调过的设置会恢复；保存失败或冲突时会提示 |
| 导出 | 保存源文和 JSON 数据；要接着交互，仍需要装着本插件的 DSH |
| 安全 | 回答里只能用插件提供的组件和受限的计算表达式，不能运行任意 JavaScript，也拿不到你的文件、密钥或网络 |

作品设置存在 `DSH_HOME/intelligent-ui/state`。卸载后会话原文和作品设置都留着，重新安装就能接着用。
```

</details>

**依据 2 · 源码核查**：[src/host/service.mjs:58-75](https://github.com/gulagala001/dsh-intelligent-ui/blob/bf08a1367860e1ae6b8e5baefe2f89ab90c59462/src/host/service.mjs#L58-L75)

源变更返回非持久状态，支持模拟恢复。

<details>
<summary>查看原文（18行）</summary>

```text
      if (url.pathname !== '/intelligent-ui/api/state') throw new StateError(404, 'Unknown endpoint');
      if (req.method === 'GET') {
        const session = url.searchParams.get('session'), block = url.searchParams.get('block');
        const original = await verifyBlock(ctx, session, block);
        const record = await storage.get(session, block);
        if (record && record.source !== original.source) {
          // Project only the verified current source. Keep the previous record
          // on disk until a user edit replaces it through the normal CAS path.
          sendJson(res, 200, { revision: record.revision, ...original, state: {}, protocolVersion, componentsVersion, persisted: false }); return;
        }
        sendJson(res, 200, record ?? { revision: 0, sourceRevision: original.sourceRevision, source: original.source, state: {}, protocolVersion, componentsVersion }); return;
      }
      if (req.method === 'POST') {
        const input = await readBody(req);
        const allowed = new Set(['session', 'block', 'expectedRevision', 'sourceRevision', 'source', 'state']);
        if (Object.keys(input).some(key => !allowed.has(key))) throw new StateError(400, 'Unknown state field');
        const record = await storage.save(input, value => verifyBlock(ctx, value.session, value.block, value.source));
        sendJson(res, 200, record); return;
```

</details>

#### 缺口

- 未测试输入复杂度、交互速度或算式正确性。
  **影响**：没有证据承诺降低模型成本或适用于任意任务。
  **进一步探讨**：以简短固定分账样本和一个改变后的源块测调用数与正确率。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
