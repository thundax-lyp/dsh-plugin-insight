# PaperEcho for DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[9891fb1](https://github.com/Chip-G0202/PaperEcho/tree/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho)

<!-- BEGIN META -->
[![GitHub ★ 78](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=78&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Chip-G0202/PaperEcho)
<!-- END META -->

> **功能**：在 DSH 查询本机 PaperEcho 的可用性、运行状态与汇总计数。

> **亮点**：三个只读动作将服务状态和报告计数带入对话，适合先判断是否需要打开原报告。[Q02](#research-q02)

> **主要限制**：默认包只有只读入口，完整面板来自另外的构建模式。查询成功也无法证明论文符合筛选条件。[Q01](#research-q01)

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
  - [Q01 · 安装子包是否得到完整工作台？](#detail-section-11)
  - [Q02 · 授权后查询结果能证明哪些进度？](#detail-section-12)
  - [Q03 · 如何评估只读交接和恢复成本？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：研究者在整理文献前可先确认本机检索任务的状态。[Q03](#research-q03)

控制中心能直接查看原报告与细节，需要切换窗口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 可用性 | 核实本机服务 | 需读取授权和身份 |
| 状态 | 查看任务阶段 | 没有完整任务详情 |
| 计数 | 初步核对结果数量 | 不能代替论文筛选 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具服务 | 必需 | 装载只读工具 | 注册契约不符则报错 |
| 本机 PaperEcho 与授权 | 查询必需 | 核实目标工作区 | 不能读取 |
| 应用制品及网页服务 | 侧栏需要 | 打开工作台 | 默认入口无此能力 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核实制品类型 | 限样例工作区 |
| 加载 | 检查只读工具与授权 | 身份不符即停 |
| 查询 | 研究者对照状态和计数 | 空值保持未知 |
| 验收 | 抽读原始报告 | 异常时撤销读取并回查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本机服务资源 | 核对授权与版本 | 耗时未知 |
| 持续使用 | 会话模型与本地查询 | 抽查报告 | 费率未核实 |
| 失败恢复 | 服务重查 | 确认目标与状态 | 工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 状态查询 | 可返回运行标记 | 业务是否完整 |
| 计数汇总 | 限制返回字段 | 文献相关性 |

> **思考**：默认包只有只读入口，完整面板来自另外的构建模式。查询成功也无法证明论文符合筛选条件。[Q01](#research-q01)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：三个只读动作将服务状态和报告计数带入对话，适合先判断是否需要打开原报告。[Q02](#research-q02)

将工具动作和返回字段显式收窄，适合复用到只读看板；应用模式仍要单独验证加载契约。

<a id="detail-section-5"></a>

### 1.4 主要限制

默认包只有只读入口，完整面板来自另外的构建模式。查询成功也无法证明论文符合筛选条件。[Q01](#research-q01)

<a id="detail-section-6"></a>

### 1.5 使用建议

先确认默认只读入口和授权工作区，再用同一批报告逐项比对。无需完整面板时不扩大试用范围。[Q02](#research-q02)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认默认工具与应用模式的区别，未验证真实构建、计数和文献质量。

- 已检查：作者 README、包清单、源码路径 integrations/dsh-paperecho/package.json、integrations/dsh-paperecho/cordis.patch.yml、integrations/dsh-paperecho/index.js、integrations/dsh-paperecho/pack.mjs、integrations/dsh-paperecho/application.js、integrations/dsh-paperecho/client.js、integrations/dsh-paperecho/control-client.js 及固定范围 inventory；组件：integrations/dsh-paperecho。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查只读适配器与应用打包、打开路径，未运行工作台或检索论文。
- 下一步：用同批报告对照三个读取动作，分开记录未知值和真实零值。

**分析版本**

- **仓库**：[Chip-G0202/PaperEcho](https://github.com/Chip-G0202/PaperEcho)
- **版本号**：3.0.3（[固定提交 9891fb1](https://github.com/Chip-G0202/PaperEcho/tree/9891fb144affd688f3bc8eb481a896193bf8c016)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可将任务状态和人工抽检结果分列，验证是否少把流程结束当成文献合格。[Q03](#research-q03)

用同批报告对照三个读取动作，分开记录未知值和真实零值。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 680 | 655 | 16 | — |
| .mjs | source | 3 | 245 | 236 | 1 | — |
| .md | source | 1 | 53 | — | — | 1323 |

</details>

**活跃度**

[![Issue 未关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/Chip-G0202/PaperEcho/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=13&color=737b86&logo=github)](https://github.com/Chip-G0202/PaperEcho/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Chip-G0202/PaperEcho/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 中确认论文任务进度，需要何种安装形态和回执？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装子包是否得到完整工作台？

**研究主题**：功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

固定子包的清单指向只读工具模块，默认配置关闭读取。它会检查宿主工具注册和释放接口，注册 paperecho_inspect，参数限于可用性、运行状态和汇总。与手工打开控制中心相比，用户可以在会话内核对任务概况，但默认清单里没有侧栏工作台客户端。

构建脚本的应用模式另行打入核心载荷、重写导出并声明网页依赖。应用入口需要宿主认证与路由能力，网页选中面板后才发起打开请求。启动失败或面板已关闭时不能把入口图标当成已就绪。管理员应核查实际制品的入口和构建记录，不能仅凭同名包或版本推断安装形态。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-paperecho/package.json:8-15](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/package.json#L8-L15)

默认导出与文件。

```text
  "engines": { "node": ">=18", "dsh": ">=0.2.2-rc.5" },
  "exports": {
    ".": "./index.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": ["index.js", "control-client.js", "cordis.patch.yml", "locale/*.json", "icon.svg", "README.md"],
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
```

**依据 2 · 源码核查**：[integrations/dsh-paperecho/cordis.patch.yml:1-7](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/cordis.patch.yml#L1-L7)

默认读取关闭。

```text
- insert:
    - id: paperecho-readonly
      name: '@paperecho/dsh-paperecho'
      config:
        endpoint: http://127.0.0.1:8765
        allowReadAccess: false
        timeoutMs: 5000
```

**依据 3 · 源码核查**：[integrations/dsh-paperecho/index.js:25-49](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/index.js#L25-L49)

工具动作及清理。

<details>
<summary>查看原文（25行）</summary>

```text
export function apply(ctx, config = {}, discover) {
  if (!ctx || typeof ctx.effect !== 'function' || typeof ctx.tools?.register !== 'function') throw new Error('PAPERECHO_DSH_CONTRACT_UNSUPPORTED');
  if (mounted.has(ctx)) throw new Error('PAPERECHO_DSH_ALREADY_ACTIVE');
  const checked = validateConfig(config);
  ctx.effect(() => {
    const reader = createReader(checked, discover);
    let unregister;
    const cleanup = () => { reader.dispose();if (unregister) { const release=unregister;unregister=undefined;release(); }mounted.delete(ctx); };
    try {
      unregister = ctx.tools.register({
        name: 'paperecho_inspect',
        description: 'Read PaperEcho availability, current task status, or aggregate report counts. Requires local read authorization; never executes workflows or changes data.',
        parameters: { type:'object', properties:{ action:{type:'string',enum:['availability','status','summary']} }, required:['action'], additionalProperties:false },
        output: { schema:{type:'object',properties:{ok:{type:'boolean'},code:{type:'string'},message:{type:'string'},data:{type:'object'}},required:['ok'],additionalProperties:false},render:(_args,value)=>[{type:'text',text:JSON.stringify(value)}] },
        timeoutMs: checked.timeoutMs + 1000,
        isConcurrencySafe: () => true,
        async execute(args, exec) {
          try { return {ok:true,data:await reader.inspect(args, exec?.signal)}; }
          catch (error) { const code=Object.hasOwn(messages,error.code)?error.code:'UNAVAILABLE';return {ok:false,code,message:messages[code]}; }
        },
      });
      if (typeof unregister !== 'function') throw new Error('PAPERECHO_DSH_CONTRACT_UNSUPPORTED');
      mounted.set(ctx,cleanup);
      return cleanup;
    } catch (error) { cleanup();throw error; }
```

</details>

**依据 4 · 源码核查**：[integrations/dsh-paperecho/pack.mjs:32-32](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/pack.mjs#L32-L32)

应用模式标志。

```text
const application = flags.includes('--application');
```

**依据 5 · 源码核查**：[integrations/dsh-paperecho/pack.mjs:60-61](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/pack.mjs#L60-L61)

应用分支。

```text
if (application) {
  coreSourceCommit = commit;
```

**依据 6 · 源码核查**：[integrations/dsh-paperecho/pack.mjs:78-92](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/pack.mjs#L78-L92)

改写产物和网页声明。

<details>
<summary>查看原文（15行）</summary>

```text
  payload.set('core.payload.gz',core);
  manifest.files.push('core.payload.gz','core-payload.mjs');
  payload.set('core-payload.mjs',await fs.readFile(path.join(source,'core-payload.mjs')));
  for (const file of ['dsh_core_location.mjs','restore_filesystem.mjs']) {
    manifest.files.push(file);
    payload.set(file,await fs.readFile(path.join(repository,'workflow/tools/lib',file)));
  }
  for (const file of ['application.js','client.js']) {
    manifest.files.push(file);
    payload.set(file,await fs.readFile(path.join(source,file)));
  }
  manifest.exports['.']='./application.js';
  manifest.exports['./client']='./client.js';
  manifest.dsh.client={platform:'web',immediately:true,inject:['@deepseek-ai/dsh-client-ui-layout','@deepseek-ai/dsh-client-ui-sidebar']};
  manifest.paperecho = { coreSha256:digest(core) };
```

</details>

**依据 7 · 源码核查**：[integrations/dsh-paperecho/application.js:225-230](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/application.js#L225-L230)

应用所需宿主契约。

```text
export function apply(ctx, config={}) {
  const {connection,webServer}=ctx;
  if (typeof connection?.admit !== 'function' || !connection.browserPeer ||
      typeof webServer?.register !== 'function' || typeof webServer.getOrigin !== 'function') {
    throw new Error('PAPERECHO_DSH_CONTRACT_UNSUPPORTED: authenticated browser routing is required');
  }
```

**依据 8 · 源码核查**：[integrations/dsh-paperecho/client.js:151-154](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/client.js#L151-L154)

网页插槽。

```text
    return {inject:['slots'],apply(ctx){
      ctx.slots.inject('main',()=>ctx.slots.register({name:'main',key:id},Panel));
      ctx.slots.inject('sidebar.panellist',()=>ctx.slots.register({name:'sidebar.panellist',id,label:'PaperEcho'},Icon));
    }};
```

**依据 9 · 源码核查**：[integrations/dsh-paperecho/client.js:20-32](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/client.js#L20-L32)

选择和关闭面板。

<details>
<summary>查看原文（13行）</summary>

```text
      React.useEffect(()=>{
        const activation={tab:crypto.randomUUID(),pending:null,started:false};
        active.current=activation;
        // DSH mounts this keyed slot only when selected. Defer past effect replay.
        queueMicrotask(()=>{
          if (active.current===activation) open('open');
        });
        return ()=>{
          active.current=null;
          if (activation.started) {
            void Promise.resolve(activation.pending).then(()=>request(activation.tab,'close')).catch(()=>{});
          }
        };
```

</details>

**依据 10 · 源码核查**：[integrations/dsh-paperecho/application.js:298-308](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/application.js#L298-L308)

启动与结果返回。

<details>
<summary>查看原文（11行）</summary>

```text
        startup ||= openWorkbench(origins,operation,code && { origin,code },chooseDirectory).catch(error=>{startup=null;throw error;});
        const app=await startup;
        if (closed || res.destroyed) return send(503,{error:'PAPERECHO_UNAVAILABLE'});
        await revoke(tickets.get(tab));
        const ticket=await app.issueEmbed(origin);
        if (closed || res.destroyed) {
          await revoke(ticket);
          return send(503,{error:'PAPERECHO_UNAVAILABLE'});
        }
        tickets.set(tab,ticket);
        return send(200,{url:ticket.url});
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 授权后查询结果能证明哪些进度？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

查询只接受指定格式的本机端点。读取授权、工作区身份与服务就绪分别检查，允许读取本身无法代替工作区核实。独立工具没有完整绑定时需要补齐配置，应用入口则能提供已打开工作台的发现函数。协议不符、工作区不符或服务切换时应停止引用结果，先回到控制中心确认目标。

可用性返回版本和工作区信息，状态只给归一化状态与是否存在运行编号，汇总挑选固定计数和等级分布。非法计数会转成空值，不能填成零。即使任务标为已完成，也没有从这些返回字段取得论文原文、筛选理由或引用准确性。超过并发限制返回忙碌，卸载会中止在途查询。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-paperecho/control-client.js:13-23](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/control-client.js#L13-L23)

端点与超时限制。

<details>
<summary>查看原文（11行）</summary>

```text
export function validateConfig(config = {}) {
  if (!config || typeof config !== 'object' || Array.isArray(config)
    || Object.keys(config).some(key => !['endpoint', 'allowReadAccess', 'timeoutMs', 'workspace', 'publicKey'].includes(key))) throw failure('CONFIG_INVALID');
  const endpoint = config.endpoint ?? 'http://127.0.0.1:8765';
  // A literal IPv4 loopback origin only: no DNS, credentials, path, query, or fragment.
  if (typeof endpoint !== 'string' || !/^http:\/\/127\.0\.0\.1:[1-9]\d{0,4}$/.test(endpoint)) throw failure('CONFIG_INVALID');
  const port = Number(endpoint.split(':').at(-1));
  if (port > 65535) throw failure('CONFIG_INVALID');
  if (config.allowReadAccess !== undefined && typeof config.allowReadAccess !== 'boolean') throw failure('CONFIG_INVALID');
  const timeoutMs = config.timeoutMs ?? 5000;
  if (!Number.isInteger(timeoutMs) || timeoutMs < 100 || timeoutMs > 10000) throw failure('CONFIG_INVALID');
```

</details>

**依据 2 · 源码核查**：[integrations/dsh-paperecho/control-client.js:86-105](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/control-client.js#L86-L105)

授权、并发限制与身份发现。

<details>
<summary>查看原文（20行）</summary>

```text
  async function inspect(args, externalSignal) {
    if (!args || typeof args !== 'object' || Array.isArray(args)
      || Object.keys(args).length !== 1 || !ACTIONS.has(args.action)) throw failure('ARGUMENT_INVALID');
    if (disposed) throw failure('PLUGIN_DISABLED');
    if (!config.allowReadAccess) throw failure('READ_ACCESS_REQUIRED');
    if (externalSignal?.aborted) throw failure('CANCELED');
    if (active.size >= 4) throw failure('BUSY');
    const controller = new AbortController();active.add(controller);
    const cancel = () => controller.abort('CANCELED');
    externalSignal?.addEventListener('abort', cancel, { once: true });
    if (externalSignal?.aborted) cancel();
    const timer = setTimeout(() => controller.abort('TIMEOUT'), config.timeoutMs);
    try {
      let connection = config;
      let owner;
      if (!connection.workspace || !connection.verifiedKey) {
        if (connection.workspace || connection.verifiedKey || typeof discover !== 'function') throw failure('IDENTITY_REQUIRED');
        owner = await discover();
        if (controller.signal.aborted) throw failure('CANCELED');
        if (!owner) throw failure('IDENTITY_REQUIRED');
```

</details>

**依据 3 · 源码核查**：[integrations/dsh-paperecho/application.js:246-249](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/application.js#L246-L249)

应用提供发现函数。

```text
  installTool(ctx,config,async () => {
    const app = await startup;
    return closed ? null : app?.discoverReadOwner();
  });
```

**依据 4 · 源码核查**：[integrations/dsh-paperecho/control-client.js:112-118](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/control-client.js#L112-L118)

确认服务与工作区。

```text
      const { value: ready, signedGeneration } = await readJson(connection, '/api/ready', controller.signal);
      if (ready.product !== PRODUCT || ready.protocol !== 1 || ready.bridgeProtocol !== 1) throw failure('PROTOCOL_UNSUPPORTED');
      if (ready.workspace !== connection.workspace) throw failure('WORKSPACE_MISMATCH');
      const { coreBuild, generation } = ready;
      if (owner && (owner.pid !== ready.pid || owner.generation !== generation)) throw failure('SERVICE_CHANGED');
      if (ready.ready !== true || generation !== signedGeneration || !Number.isSafeInteger(ready.pid) || ready.pid <= 0
        || ![ready.instance, coreBuild, ready.apiBuild, ready.assetBuild].every(value => typeof value === 'string' && digest.test(value))) throw failure('RESPONSE_INVALID');
```

**依据 5 · 源码核查**：[integrations/dsh-paperecho/control-client.js:124-132](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/control-client.js#L124-L132)

三个动作输出范围。

```text
      if (args.action === 'availability') return { available: true, protocol: 1, workspace: ready.workspace, coreBuild, apiBuild: ready.apiBuild };
      const value = (await readJson(connection, args.action === 'status' ? '/api/run' : '/api/status', controller.signal, { ...identity, cookie })).value;
      if (args.action === 'status') return {
        state: STATES.has(value.status) ? value.status : 'unknown',
        hasRun: typeof value.runId === 'string' && value.runId.length > 0,
      };
      const totals = {};
      for (const key of ['retrieved', 'created', 'updated', 'deduped', 'feedback', 'translated']) totals[key] = count(value.counts?.[key]);
      return { counts: totals, grades: Object.fromEntries(['A','B','C','D'].map(grade => [grade, count(value.counts?.grades?.[grade])])) };
```

**依据 6 · 源码核查**：[integrations/dsh-paperecho/control-client.js:5-11](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/control-client.js#L5-L11)

状态及计数约束。

```text
const ACTIONS = new Set(['availability', 'status', 'summary']);
const STATES = new Set(['idle', 'running', 'completed', 'failed', 'interrupted', 'timed_out', 'blocked', 'unknown']);
const digest = /^[a-f0-9]{64}$/;
const generationId = /^[a-f0-9]{32}$/;
const MAX_BYTES = 65536;
const failure = code => Object.assign(new Error(code), { code });
const count = value => Number.isSafeInteger(value) && value >= 0 ? value : null;
```

**依据 7 · 源码核查**：[integrations/dsh-paperecho/control-client.js:133-142](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/control-client.js#L133-L142)

失败映射及清理。

<details>
<summary>查看原文（10行）</summary>

```text
    } catch (error) {
      if (controller.signal.aborted) throw failure(controller.signal.reason === 'TIMEOUT' ? 'TIMEOUT' : disposed ? 'PLUGIN_DISABLED' : 'CANCELED');
      // Never forward transport errors, server bodies, session data, paths or environment values.
      const allowed = ['IDENTITY_REQUIRED','SESSION_REJECTED','CONTROL_API_ERROR','RESPONSE_INVALID','RESPONSE_TOO_LARGE','PROTOCOL_UNSUPPORTED', 'IDENTITY_UNVERIFIED', 'WORKSPACE_MISMATCH', 'SERVICE_CHANGED', 'NOT_READY'];
      throw failure(allowed.includes(error.code) ? error.code : 'UNAVAILABLE');
    } finally {
      clearTimeout(timer);externalSignal?.removeEventListener('abort', cancel);active.delete(controller);
    }
  }
  return { inspect, dispose() { if (disposed) return;disposed = true;for (const controller of active) controller.abort('PLUGIN_DISABLED'); } };
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何评估只读交接和恢复成本？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

适合已在本机运行 PaperEcho 的研究者，在日常整理前确认上一批检索是否结束。只需偶尔查看一次报告时，直接打开控制中心更简单。只读试用应使用独立样例工作区，管理员确认读取范围，研究者同步核对状态、检索计数和原始报告。异常时先核对任务与工作区，不能根据空值重复启动作业。

可试验在交接记录里把工作区、任务状态、计数和人工抽检分列。用已完成却无有效文献、计数缺失和工作区切换的样例，对照只看完成标记时的误判率、复核时间和额外模型调用量。若错误没有减少且操作更慢，继续使用控制中心的原报告。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-paperecho/index.js:35-43](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/index.js#L35-L43)

只读动作与错误回执。

```text
        name: 'paperecho_inspect',
        description: 'Read PaperEcho availability, current task status, or aggregate report counts. Requires local read authorization; never executes workflows or changes data.',
        parameters: { type:'object', properties:{ action:{type:'string',enum:['availability','status','summary']} }, required:['action'], additionalProperties:false },
        output: { schema:{type:'object',properties:{ok:{type:'boolean'},code:{type:'string'},message:{type:'string'},data:{type:'object'}},required:['ok'],additionalProperties:false},render:(_args,value)=>[{type:'text',text:JSON.stringify(value)}] },
        timeoutMs: checked.timeoutMs + 1000,
        isConcurrencySafe: () => true,
        async execute(args, exec) {
          try { return {ok:true,data:await reader.inspect(args, exec?.signal)}; }
          catch (error) { const code=Object.hasOwn(messages,error.code)?error.code:'UNAVAILABLE';return {ok:false,code,message:messages[code]}; }
```

**依据 2 · 源码核查**：[integrations/dsh-paperecho/control-client.js:125-132](https://github.com/Chip-G0202/PaperEcho/blob/9891fb144affd688f3bc8eb481a896193bf8c016/integrations/dsh-paperecho/control-client.js#L125-L132)

状态和计数分开。

```text
      const value = (await readJson(connection, args.action === 'status' ? '/api/run' : '/api/status', controller.signal, { ...identity, cookie })).value;
      if (args.action === 'status') return {
        state: STATES.has(value.status) ? value.status : 'unknown',
        hasRun: typeof value.runId === 'string' && value.runId.length > 0,
      };
      const totals = {};
      for (const key of ['retrieved', 'created', 'updated', 'deduped', 'feedback', 'translated']) totals[key] = count(value.counts?.[key]);
      return { counts: totals, grades: Object.fromEntries(['A','B','C','D'].map(grade => [grade, count(value.counts?.grades?.[grade])])) };
```

#### 缺口

- 缺少与同批原始报告的实测比对。
  **影响**：无法认定计数可以替代人工复核。
  **进一步探讨**：按同一工作区和同一时间窗口核对来源报告与查询。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
