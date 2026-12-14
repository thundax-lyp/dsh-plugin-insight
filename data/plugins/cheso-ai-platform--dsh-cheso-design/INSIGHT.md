# Cheso Design

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[b2e3ea3](https://github.com/cheso-ai-platform/dsh-cheso-design/tree/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07)

<!-- BEGIN META -->
[![GitHub ★ 50](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=50&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/cheso-ai-platform/dsh-cheso-design) [![npm 30d 30,345](https://img.shields.io/static/v1?label=npm+30d&message=30%2C345&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cheso-design) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cheso-design)
<!-- END META -->

> **功能**：在 DSH 中提交 Cheso 创作任务、答复项目提问，并预览演示稿、海报和视频等产物。

> **亮点**：保留对话上下文中的提交、项目后续问答与可回看的预览，同时保留站点和任务身份。[Q01](#research-q01)[Q03](#research-q03)

> **主要限制**：本地授权之后附件仍进入外部服务，结束当前等待也不会自动停止外部任务。[Q02](#research-q02)[Q03](#research-q03)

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
  - [Q01 · 创作任务由谁执行，DSH 带回什么？](#detail-section-11)
  - [Q02 · 附件和账户条件如何划定实际服务边界？](#detail-section-12)
  - [Q03 · 追问或等待中断时如何避免将状态误报成停止？](#detail-section-13)
  - [Q04 · 用什么回执能在试用中决定继续或退回原方式？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 Cheso 工作流的内容制作人员，从 DSH 对话提交一项公开素材设计任务并验证产物。

直接在 Cheso 项目提交、答问、停止和验收，再把链接粘回 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 创作请求 | 从 DSH 向已授权的 Cheso 项目提交 | 服务可用、任务 ID 有回执 |
| 继续与停止 | 跟踪进度、答复和显式停止 | 中断等待不等于终止服务端 |
| 附件及产物 | 按授权上传及打开预览 | 外部数据保留未证实 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容的 DSH Web Host | 必需 | 工具、问答和预览插槽 | 仅能返回更有限的状态或无法挂载 |
| 必要 Cheso 权限和配额 | 必需 | 执行外部项目任务 | 登录、权限或额度阻断 |
| 附件授权及可信站点 | 上传时必需 | 把用户选择的文件交给目标服务 | 不应代替用户开启传输 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 连接 | 用户核对 Cheso 账号和站点 | 需要时从授权卡返回 |
| 创建与回看 | 提交公开需求并保存任务身份 | 无回执则按原项目核实 |
| 退出 | 要停止时查最终状态 | 请求中或未知不重发，回原项目 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 已有账号与运行环境 | 核对站点与权限 | 连接工时未知 |
| 持续 | 外部额度、传输和任务等待 | 追问和验收 | 同任务实际用量未知 |
| 退出 | 保留项目供回查 | 确认停止、权限撤销 | 远端数据保留待核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 问答与预览 | 可在原对话挂载 | 真实兼容与操作节省 |
| 终止 | 终态与等待中断独立 | 真实服务延迟和完成质量 |

> **思考**：本地授权之后附件仍进入外部服务，结束当前等待也不会自动停止外部任务。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：保留对话上下文中的提交、项目后续问答与可回看的预览，同时保留站点和任务身份。[Q01](#research-q01)[Q03](#research-q03)

附件确认后读取快照，任务状态按站点及项目身份跟踪。缺即时发送回执保留未知状态给人工回查。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地授权之后附件仍进入外部服务，结束当前等待也不会自动停止外部任务。[Q02](#research-q02)[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

以公开素材及短任务为限先看任务回执是否可回读，核对原项目的最终状态。涉及敏感文件或跨站点时使用原有已授权方式。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认外部协作接线和签发的状态路径。任务执行质量、兼容性、费用和真实停止未经验证。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、README.md、src/files.ts、src/auth.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host/Client 接线及外部项目、附件授权、停止和凭据边界。未运行目标、登录服务、上传和消费额度。
- 下一步：同一公开海报请求对照 DSH 和直接项目操作，并分别测试等待中断、停止请求与确认的终态。

**分析版本**

- **仓库**：[cheso-ai-platform/dsh-cheso-design](https://github.com/cheso-ai-platform/dsh-cheso-design)
- **版本号**：0.1.6（[固定提交 b2e3ea3](https://github.com/cheso-ai-platform/dsh-cheso-design/tree/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将等待结束、真正停止与已交付资产按同一任务身份呈现，可能减少误报或重复操作。[Q04](#research-q04)

同一公开海报请求对照 DSH 和直接项目操作，并分别测试等待中断、停止请求与确认的终态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 2 | 164 | 147 | 4 | — |
| .md | source | 11 | 262 | — | — | 3001 |
| .js | source | 2 | 4276 | 4181 | 203 | — |
| .ts | source | 10 | 2575 | 2270 | 175 | — |
| .tsx | source | 5 | 1777 | 1565 | 108 | — |
| .mjs | test | 2 | 1384 | 1310 | 15 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/cheso-ai-platform/dsh-cheso-design/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/cheso-ai-platform/dsh-cheso-design/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/cheso-ai-platform/dsh-cheso-design/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 Cheso 工作流的人能否在 DSH 内提交一张海报任务并可靠回看成品，又在什么条件下必须回 Cheso 确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 创作任务由谁执行，DSH 带回什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已经用 Cheso 接受海报或演示稿设计任务的人，可以从当前 DSH 对话提交需求，减少在两个界面复制请求及项目链接。挂载后的模型工具先选择合适站点，外部 API 创建任务。响应给出任务 ID、项目链接和阶段；缺任务 ID 的创建会报错，而已接收的补充请求可能进入项目队列并仅带回待查状态。资产列表及可预览卡片是已实现的 DSH 界面能力，具体设计执行属于 Cheso 服务。

原生办法是直接在 Cheso 项目提交并手动带回链接，仍能完成已有设计工作。新价值在于对话里保留提交上下文、等待阶段和交付引用；固定源码不证明生成质量或速度。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:6-17](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/package.json#L6-L17)

Host、Client 和补丁的导出。

<details>
<summary>查看原文（12行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": {
      "default": "./lib/index.js"
    },
    "./client": {
      "default": "./lib/client.js"
    },
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:665-689](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L665-L689)

读取项目上下文并调用外部创建接口。

<details>
<summary>查看原文（25行）</summary>

```text
          let projectId = project_id ? projectIdFromReference(project_id, config.baseUrl) : undefined;
          let sessionId: string | undefined;
          if (follow_up_task_id) {
            const task = await config.api.request<{ project_id?: string; session_id?: string }>(
              `/api/v1/plans/${chesoId(follow_up_task_id)}`, { signal },
            );
            if (!task.project_id || !task.session_id) throw new Error('Cheso 未返回原任务的项目或对话 ID。');
            if (projectId && task.project_id !== projectId) {
              throw new Error('补充消息必须发到原任务所属的 Cheso 项目。');
            }
            projectId = task.project_id;
            sessionId = task.session_id;
          }
          // 补充消息的附件先上传，Cheso 在消息出队时绑定到项目。
          const attachments = files?.length
            ? await uploadAttachments(ctx, config.api, files, sessionId ? undefined : projectId, exec, attachmentBlocks)
            : [];
          let created = await config.api.request<PlanSubmission>(
            '/api/v1/plans/create', {
              body: {
                prompt, project_id: projectId, agent_type: agentType,
                ...(sessionId ? { session_id: sessionId, on_running: 'queue' } : {}),
                contexts: attachments.length ? attachments.map(file_id => ({ file_id, category: 'attachment' })) : undefined,
              },
              signal, timeoutMs: 60_000,
```

</details>

**依据 3 · 源码核查**：[src/index.ts:692-723](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L692-L723)

将入队、未知和真实任务 ID 分开返回。

<details>
<summary>查看原文（32行）</summary>

```text
          if (created.queued && projectId) {
            const projectFields = { project_id: projectId, project_url: config.api.projectUrl(projectId) };
            const messageId = created.message?.message_id;
            if (!messageId) {
              return cardPayload({ ...projectFields, status: 'queued', message: 'Cheso 已接收补充消息，可在原项目查看队列。' }, config);
            }
            try {
              created = await config.api.request<PlanSubmission>('/api/v1/messages/send_now', { body: { message_id: messageId }, signal });
            } catch (error) {
              signal?.throwIfAborted();
              const code = error instanceof ChesoApiError ? error.code : undefined;
              // 这条消息已经入队。发送结果不明确时也不要再次提交原文。
              const queued = code !== undefined && [2410, 2614, 2620, 2624, 3203, 3204].includes(code);
              const message = code === 2410 ? '补充消息已排队。当前 Cheso 授权未开放立即发送，可在原项目处理。'
                : queued ? '补充消息已排队，可在原项目查看。'
                  : 'Cheso 已接收补充消息，暂未确认立即发送结果。请在原项目查看消息状态。';
              return cardPayload({ ...projectFields, status: queued ? 'queued' : 'unknown', message }, config);
            }
            if (!created.plan_id) {
              return cardPayload({ ...projectFields, status: 'unknown', message: 'Cheso 已接收补充消息，请在原项目查看消息状态。' }, config);
            }
          }
          if (!created.plan_id) throw new Error('Cheso 未返回任务 ID。');
          const project = created.project_id || projectId;
          const previousTaskId = created.plan_status === 'pending' ? followedTask?.previousTaskId ?? follow_up_task_id : undefined;
          const route = { config, projectId: project, agentType, previousTaskId };
          pendingTasks.set(routingKey(config, created.plan_id), route);
          rememberTask(created.plan_id, route);
          return cardPayload({
            task_id: created.plan_id, previous_task_id: previousTaskId, status: created.plan_status || 'in_progress',
            project_id: project, project_url: project ? config.api.projectUrl(project) : undefined,
          }, config);
```

</details>

**依据 4 · 源码核查**：[src/index.ts:921-951](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L921-L951)

原项目文件查询可以选择返回用户预览卡。

<details>
<summary>查看原文（31行）</summary>

```text
  ctx.tools.register(
    defineTool({
      name: 'cheso_project_files',
      description:
        '按项目 ID 或完整链接只读查询项目文件，返回给模型作为参考。' +
        '用户要求查看项目文件或产物时，将 show_card 设为 true，显示可预览的产物卡。内部查找文件时省略 show_card。' +
        '用户要求在指定项目中创建或修改产物时，直接调用 cheso_create 并传入 project_id。' +
        '显示产物卡后，用户点击「预览」或「打开」时，插件会按需申请文件地址。',
      parameters: {
        project: {
          type: 'string',
          required: true,
          description: '用户提供的原始 project_id 或 Cheso 项目链接。',
        },
        show_card: { type: 'boolean', description: '用户要求展示项目文件或产物时传 true。默认仅返回工具数据。' },
      },
      output: {
        schema: artifactCardSchema,
        render: ({ show_card }, value) => show_card === true
          ? renderCard(value, value.project_id ? `Cheso 项目产物：${value.project_id}` : 'Cheso 项目产物')
          : [{ type: 'text', text: JSON.stringify(value) }],
      },
      /** 验证项目引用并读取项目文件，整理为工具和产物卡共用的数据。 */
      async execute({ project }, exec) {
        const config = currentConfig();
        const projectId = projectIdFromReference(project, config.baseUrl);
        try {
          const files = await config.api.projectFiles(projectId, exec.signal);
          return cardPayload({
            files, project_id: projectId, project_url: config.api.projectUrl(projectId), status: 'completed',
          }, config);
```

</details>

**依据 5 · 作者声明**：[README.md:5-13](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/README.md#L5-L13)

作者提供设计任务与侧栏使用场景。

```text
Turn a chat request into a finished Cheso artifact — a deck, a slide, a presentation, a poster, an image or a motion video — then open it in the right sidebar without leaving the conversation.

This repository is the public home of the `dsh-cheso-design` plugin for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). The npm package is [`dsh-cheso-design`](https://www.npmjs.com/package/dsh-cheso-design).

## What it does

- Lets the agent start a task and show the finished files. If Cheso asks a question, DeepSeek Harness shows you the options and waits for you to answer or skip.
- Renders every result as an artifact card at the end of the turn; clicking a file opens it in the right sidebar.
- Keeps the whole task on Cheso: the DSH side only holds the conversation, the login grant and a short-lived preview URL.
```

#### 缺口

- 同任务的产物质量和交接时间没有实测。
  **影响**：当前可以判断接口操作链，不足以判断创作收益。
  **进一步探讨**：使用同一公开需求比较原项目与 DSH 路径。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 附件和账户条件如何划定实际服务边界？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

Host 通过账号能力和站点配置接入 Cheso；具体设计提交必须有可用服务权限。用户直接在消息附加的附件根据宿主给出的引用识别，同名冲突会被拒绝；其他本地文件在真实读取前请求用户针对目标站点的单次授权，无法完成确认就应直接附加用户已选文件，或放弃上传。已授权文件读取时检查是否仍是同一版本和普通文件，并从快照取上传字节。服务在必要时给出限制时间的存储传输地址，上传后确认附件版本，实际字节离开本机交给外部服务。

不能以本地许可流程代替组织对附件使用理由、目的地和保留的许可。账号退出有清理并请求远端撤销的实现，但结果单列 revoked，需要关注远端回执。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:411-424](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L411-L424)

分别为配置及全局站点设置服务对象。

<details>
<summary>查看原文（14行）</summary>

```text
export function apply(ctx: any, pluginConfig: PluginConfig): void {
  const configs = {
    configured: resolveSiteConfig(pluginConfig, 'configured', ctx.credentials),
    global: resolveSiteConfig(pluginConfig, 'global', ctx.credentials),
  };
  /** 在每次调用时读取当前站点配置，使站点切换即时生效。 */
  const currentConfig = () => configs[pluginConfig.site.get()];
  const previewConfigs = Object.values(configs);
  const configForSite = (baseUrl: unknown) => baseUrl === undefined
    ? currentConfig() : previewConfigs.find(config => config.baseUrl === baseUrl);
  const unknownSite = '该站点已不在插件配置中。请检查站点设置并重新发起请求。';
  const createRetries = new WeakMap<object, Map<string, CreateRetry>>();
  type TaskRoute = {
    config: ChesoConfig;
```

</details>

**依据 2 · 源码核查**：[src/files.ts:44-101](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/files.ts#L44-L101)

识别用户附加与其他文件的许可条件及失败。

<details>
<summary>查看原文（58行）</summary>

```text
/** 从宿主的最新用户消息捕获附件来源，以便授权后恢复同一次请求。 */
export function userAttachmentBlocks(agent: ToolDispatchExecution['agent']) {
  return (agent?.session?.deriveMessages?.() ?? []).reverse()
    .find(message => message.role === 'user' && message.source.kind === 'user')?.content
    .filter(block => block.type === 'file' || block.type === 'image') ?? [];
}

/** 只信任原请求用户消息中的附件引用。其它路径由 DSH 向用户确认后才读取。 */
async function authorizedSources(
  ctx: any, paths: string[], site: string, exec: ToolDispatchExecution,
  attachmentBlocks: ReturnType<typeof userAttachmentBlocks>,
): Promise<AttachmentSource[]> {
  const { agent, signal } = exec;
  const store = ctx.get('attachments');
  const attached = attachmentBlocks.flatMap(block => {
    if (!store || block.type !== 'file' && block.type !== 'image' || !('attachment' in block)) return [];
    const ref = block.attachment;
    const filename = block.type === 'file' ? store.fileHostPath?.(ref) : store.imageHostPath?.(ref);
    if (typeof filename !== 'string' || !path.isAbsolute(filename)) return [];
    const visiblePath = ctx.get('fs')?.processPathFromHostPath?.(filename);
    const mime = block.type === 'image' ? block.attachment.mediaType : undefined;
    const name = ref.name ?? `image.${mime?.split('/')[1] ?? 'png'}`;
    return [{ filename, name, mime, digest: String(ref.attachmentId), visiblePath }];
  });
  const approval = ctx.get('approval');
  let cwd: string | undefined;
  const needsApproval = new Set<string>();
  const sources: AttachmentSource[] = [];
  for (const requested of paths) {
    signal.throwIfAborted();
    const matches = attached.filter(file =>
      requested === file.digest || requested === file.filename || requested === file.visiblePath);
    const candidates = matches.length ? matches : attached.filter(file => requested === file.name);
    const selected = new Map(candidates.map(file => [file.digest, file]));
    if (selected.size > 1) throw new Error('有多个同名附件，请通过 DSH 提供的附件路径指定文件。');
    const attachment = selected.values().next().value;
    if (attachment) {
      sources.push(attachment);
      continue;
    }
    if (!agent || !approval) throw new Error('当前 DSH 无法确认本地文件上传，请将文件直接附加到消息中。');
    const workingDirectory = cwd ??= await ctx.workingDirectory.ensure(agent, signal);
    const requestedPath = path.resolve(workingDirectory, requested);
    const filename = await canonicalPath(requestedPath);
    const beforeApproval = await fs.stat(filename, { bigint: true }).catch(() => undefined);
    if (!beforeApproval?.isFile()) throw new Error(`无法读取附件 ${safeFilename(requestedPath)}，请选择普通文件。`);
    needsApproval.add(filename);
    sources.push({ filename, name: path.basename(requestedPath), beforeApproval });
  }
  if (needsApproval.size) {
    const files = [...needsApproval].map(file => JSON.stringify(file)).join(', ');
    const outcome = await approval.request({
      agent, toolName: exec.name, callId: exec.callId, signal,
      reason: `允许将这些本地文件上传到 ${site} 吗？\n${files}`,
      displayReason: { en: `Upload these local files to ${site}?\n${files}`, zh: `允许将这些本地文件上传到 ${site} 吗？\n${files}` },
    });
    signal.throwIfAborted();
    if (outcome !== 'allowed-once') throw new Error('本地文件上传未获授权。');
```

</details>

**依据 3 · 源码核查**：[src/files.ts:117-134](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/files.ts#L117-L134)

读取前确认普通文件与原本授权的文件身份。

<details>
<summary>查看原文（18行）</summary>

```text
/** 从已打开的源文件生成私有快照，校验和与上传都使用这份数据。 */
async function prepareAttachment(source: AttachmentSource, snapshot: string, signal: AbortSignal): Promise<PreparedAttachment> {
  const { filename } = source;
  const name = safeFilename(source.name);
  const mime = source.mime ?? MIME_TYPES[path.extname(name).toLowerCase()] ?? 'application/octet-stream';
  // 上传的附件存储目录可能通过宿主路径别名挂载。手动确认的路径则必须仍指向用户看到的位置。
  const canonical = source.digest ? await canonicalPath(filename) : filename;
  const handle = await fs.open(canonical, constants.O_RDONLY | constants.O_NOFOLLOW | constants.O_NONBLOCK)
    .catch(() => { throw new Error(`无法读取附件 ${name}，请选择普通文件。`); });
  try {
    const before = await handle.stat({ bigint: true });
    const actual = await fs.stat(canonical, { bigint: true });
    if (!before.isFile() || before.dev !== actual.dev || before.ino !== actual.ino || await canonicalPath(canonical) !== canonical) {
      throw new Error(`附件 ${name} 的路径已变化，或目标不是普通文件。`);
    }
    if (source.beforeApproval && !sameFileRevision(source.beforeApproval, before)) {
      throw new Error(`附件 ${name} 在等待审批期间已变化，请重新选择文件。`);
    }
```

</details>

**依据 4 · 源码核查**：[src/files.ts:201-213](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/files.ts#L201-L213)

按需实际传输并确认服务端版本。

<details>
<summary>查看原文（13行）</summary>

```text
  // instant 表示 Cheso 已有可用文件，可以直接用返回的 ID 创建任务。
  if (!upload.instant) {
    if (!upload.upload_url || !upload.version) throw new Error('Cheso 未返回完整的附件上传信息。');
    // 存储上传请求仅凭预签名地址授权。
    const response = await fetch(storageUrl(upload.upload_url), {
      method: 'PUT', body: file, headers: { 'content-type': mime, 'content-length': String(file.size) },
      redirect: 'error', signal: transferSignal(signal),
    });
    await response.body?.cancel();
    if (!response.ok) throw new Error(`Cheso 附件上传失败（HTTP ${response.status}）`);
    await api.request('/api/v1/files/confirm', { body: { file_id: upload.file_id, version: upload.version }, signal });
  }
  return upload.file_id;
```

</details>

**依据 5 · 源码核查**：[src/auth.ts:290-323](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/auth.ts#L290-L323)

远端撤销与本地退出分别记录。

<details>
<summary>查看原文（34行）</summary>

```text
  private async revoke(previous?: Authorization) {
    if (!previous?.revocationEndpoint) return false;
    try {
      const response = await fetch(sameOrigin(previous.revocationEndpoint, this.base), {
        method: 'POST',
        body: new URLSearchParams({
          client_id: previous.clientId,
          token: previous.refreshToken || previous.accessToken,
          token_type_hint: previous.refreshToken ? 'refresh_token' : 'access_token',
        }),
        redirect: 'error', cache: 'no-store', signal: AbortSignal.timeout(3000),
      });
      await response.body?.cancel().catch(() => {});
      return response.ok;
    } catch {
      return false;
    }
  }

  /** 清空站点的本地授权和待处理登录，再尝试撤销已保存的令牌。 */
  async logout(signal?: AbortSignal) {
    let previous: Authorization | undefined;
    let clearedPending = false;
    await this.store.modifyRecord(this.key, async current => {
      signal?.throwIfAborted();
      const grant = grantOf(current);
      if (!grant.authorization && !grant.pending && !grant.browser && !grant.loginError) return;
      previous = grant.authorization;
      clearedPending = Boolean(grant.pending || grant.browser);
      // 在令牌刷新使用的同一把锁内清除两种待处理登录，防止回调恢复已清除的授权。
      return grantRecord({ ...grant, authorization: undefined, pending: undefined, browser: undefined, loginError: undefined });
    });
    if (!previous) return { status: clearedPending ? 'signed_out' : 'already_signed_out' } as const;
    return { status: 'signed_out', revoked: await this.revoke(previous) } as const;
```

</details>

#### 缺口

- 未核实 Cheso 服务对上传数据的实际保留和企业授权。
  **影响**：敏感附件不适合作为本轮试用材料。
  **进一步探讨**：在获得相应组织授权后独立核对实际服务条件与撤销结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 追问或等待中断时如何避免将状态误报成停止？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

等待把服务任务的接续 ID、原项目和站点记下来；可用 DSH 问答服务且没有重复问题时在原对话展示选择，否则要求到 Cheso 项目处理。用户插话中断的是当前等待，工具明确回报任务仍 running。真正停止需调用停止工具；回复 stopping 只说明已请求，terminated 才进入停止终态并可返回成品。外部权限不够时会提示仅发起人或项目所有者有相应能力。

已有项目的补充消息可能先由平台排队；即时发送结果不明时保留旧项目查状态，避免重发。首次登录、外部额度、文件传输和待确认阶段都可能占用时间。只在非私密、不影响现有工作的一件短任务中观察，遗留状态无法确认时切回原项目查询。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:692-711](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L692-L711)

补充信息已排队与即时发送未确认分别处理。

<details>
<summary>查看原文（20行）</summary>

```text
          if (created.queued && projectId) {
            const projectFields = { project_id: projectId, project_url: config.api.projectUrl(projectId) };
            const messageId = created.message?.message_id;
            if (!messageId) {
              return cardPayload({ ...projectFields, status: 'queued', message: 'Cheso 已接收补充消息，可在原项目查看队列。' }, config);
            }
            try {
              created = await config.api.request<PlanSubmission>('/api/v1/messages/send_now', { body: { message_id: messageId }, signal });
            } catch (error) {
              signal?.throwIfAborted();
              const code = error instanceof ChesoApiError ? error.code : undefined;
              // 这条消息已经入队。发送结果不明确时也不要再次提交原文。
              const queued = code !== undefined && [2410, 2614, 2620, 2624, 3203, 3204].includes(code);
              const message = code === 2410 ? '补充消息已排队。当前 Cheso 授权未开放立即发送，可在原项目处理。'
                : queued ? '补充消息已排队，可在原项目查看。'
                  : 'Cheso 已接收补充消息，暂未确认立即发送结果。请在原项目查看消息状态。';
              return cardPayload({ ...projectFields, status: queued ? 'queued' : 'unknown', message }, config);
            }
            if (!created.plan_id) {
              return cardPayload({ ...projectFields, status: 'unknown', message: 'Cheso 已接收补充消息，请在原项目查看消息状态。' }, config);
```

</details>

**依据 2 · 源码核查**：[src/index.ts:798-856](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L798-L856)

更新路由身份、按条件处理问答并返回项目和阶段。

<details>
<summary>查看原文（59行）</summary>

```text
            const repliedQuestion = pending.repliedQuestion;
            const result = await waitForTask(config.api, current, timeout, pending.projectId, waitSignal, repliedQuestion, (id, activeId) => {
              current = id;
              pending = pendingTasks.get(routingKey(config, id)) ?? pending;
              if (activeId) pending.previousTaskId = activeId;
              rememberTask(id, pending);
            });
            if (result.status === 'terminated') exec.signal?.throwIfAborted();
            else waitSignal.throwIfAborted();
            current = result.task_id;
            const routedTask = pendingTasks.get(routingKey(config, current));
            if (routedTask) pending = routedTask;
            pending.projectId = result.project_id ?? pending.projectId;
            rememberTask(task_id, pending);
            rememberTask(current, pending);
            if (result.done) {
              for (const [key, task] of pendingTasks) {
                if (task === pending || key === routingKey(config, task_id) || key === routingKey(config, current)) pendingTasks.delete(key);
              }
            } else {
              // 保留接续链末端和初始 ID 对创建站点的绑定，切站后也能回复原任务。
              pendingTasks.set(routingKey(config, task_id), pending);
              pendingTasks.set(routingKey(config, current), pending);
              if (result.status === 'running' && pending.repliedQuestion === repliedQuestion) {
                pending.repliedQuestion = result.repliedQuestion;
              }
            }
            if (result.status === 'terminated') return await stoppedCard(result, config, exec.signal, receiptFields());
            const interaction = result.interaction;
            if (interaction && pending.repliedQuestion === interaction.key) continue;
            const userQuestions = interaction?.questions.length && !hasDuplicateQuestions(interaction.questions) && !pending.asking && exec.agent
              ? ctx.get('userQuestions') : undefined;
            if (interaction && userQuestions) {
              pending.asking = true;
              activity.previews = interaction.previews;
              try {
                const reply = await askWhileQuestionIsOpen(config.api, current, interaction,
                  (questions, signal) => userQuestions.ask({ agent: exec.agent, questions, signal }), waitSignal);
                waitSignal.throwIfAborted();
                if (reply === 'closed') continue;
                if (reply) {
                  const submission = await replyToTask(config.api, current, interaction, reply, waitSignal, exec.signal);
                  if (submission !== 'changed') pending.repliedQuestion = interaction.key;
                  if (typeof submission !== 'string') activity.receipts.push(submission);
                  continue;
                }
              } finally {
                activity.previews = null;
                pending.asking = false;
              }
            }
            const message = result.status === 'interact'
              ? [result.message, pending.asking ? 'Cheso 正在等待用户在 DSH 问答卡中操作。'
                : 'Cheso 正在等待你的回复。请打开 Cheso 项目，回答或跳过后回到这里继续。'].filter(Boolean).join('\n')
              : result.message;
            return cardPayload({
              ...result, message, previous_task_id: pending.previousTaskId,
              project_url: result.project_id ? config.api.projectUrl(result.project_id) : undefined,
            }, config, receiptFields());
```

</details>

**依据 3 · 源码核查**：[src/index.ts:858-869](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L858-L869)

插话结束等待但保留 running 和任务 ID。

<details>
<summary>查看原文（12行）</summary>

```text
        } catch (error) {
          exec.signal?.throwIfAborted();
          if (steering.signal.aborted) {
            pendingTasks.set(routingKey(config, task_id), pending);
            pendingTasks.set(routingKey(config, current), pending);
            return cardPayload({
              task_id: current, status: 'running', project_id: pending.projectId, previous_task_id: pending.previousTaskId,
              project_url: pending.projectId ? config.api.projectUrl(pending.projectId) : undefined,
              message: '已结束本次等待以处理用户插话。请先处理新消息。',
            }, config, receiptFields());
          }
          return { ...toolFailure(error, config, current), ...receiptFields() };
```

</details>

**依据 4 · 源码核查**：[src/index.ts:878-915](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L878-L915)

停止操作和终态、权限失败分开。

<details>
<summary>查看原文（38行）</summary>

```text
  ctx.tools.register(
    defineTool({
      name: 'cheso_stop',
      description: '用户要求停止 Cheso 任务时，终止该任务所在的执行链。确认终止后返回停止状态及任务结果中的成品。返回 stopping 表示已发出停止请求。',
      parameters: {
        task_id: { type: 'string', required: true, description: '要停止的 Cheso 任务 ID，来自 cheso_create 或 cheso_wait。' },
        task_site: { type: 'string', description: '原任务结果中的 base_url（如有）。' },
      },
      output: {
        schema: artifactCardSchema,
        render: (_args, value) => {
          const { task_id, status } = value;
          if (status === 'terminated') return renderCard(value, STOP_SUMMARY);
          if (status === 'login_required') return renderCard(value, DSH_LOGIN_REQUIRED);
          const messages: Record<string, string> = {
            stopping: 'Cheso 已收到停止请求，正在等待任务结束。',
            completed: 'Cheso 任务已完成。',
            failed: 'Cheso 任务已失败。',
            rolled_back: 'Cheso 任务已回滚。',
            pending: 'Cheso 正在交接任务，尚未确认停止。请稍后重试。',
          };
          return renderCard(value, `${messages[status ?? ''] ?? '请检查 Cheso 任务状态。'} 任务 ID：${task_id ?? ''}`);
        },
      },
      async execute({ task_id, task_site }, exec) {
        const task = routeTask(task_id, task_site, exec.agent);
        const { config } = task;
        try {
          const result = await stopTask(config.api, task_id, task.previousTaskId, exec.signal);
          rememberTask(result.task_id, task);
          if (result.status === 'terminated') return await stoppedCard({ ...result, project_id: task.projectId }, config, exec.signal);
          return { task_id: result.task_id, status: result.status, base_url: config.baseUrl };
        } catch (error) {
          if (error instanceof LoginRequired) return toolFailure(error, config, task_id);
          if (error instanceof ChesoApiError && error.code === 2313) {
            throw new Error('只有 Cheso 任务发起人或该项目的所有者可以停止任务。');
          }
          throw error;
```

</details>

#### 缺口

- 真实服务费用、队列可用性、停止延迟未知。
  **影响**：不能按设计使用频率推算单位交付成本。
  **进一步探讨**：用公开素材观察新建、答复、结束与撤销所需工时和账号用量。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 用什么回执能在试用中决定继续或退回原方式？

**研究主题**：新假设与验证、采用判断

#### 完整回答

已拥有账号且可以上传公开素材的人，可以在隔离 DSH profile 用同一份公开文案试做一张海报，从创建卡片拿到任务和项目 ID，验证是否能回开预览、在中断后区分等待结束与任务停止。队列状态含糊时不要重新提交；回原项目看已接收或终态。需要组织文件、无法在同一站点读取产物或无法确认授权时退回原项目。

一个可证伪的改进是把等待中断、远端停止和已交付资产合在一张按站点和任务 ID 归并的回执，同时分别展示未知。若这样的回执在同题的问答、排队和停止分支下不能减少返查或误报，保持现方案。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:714-723](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L714-L723)

创建成功后携带项目和任务身份。

<details>
<summary>查看原文（10行）</summary>

```text
          if (!created.plan_id) throw new Error('Cheso 未返回任务 ID。');
          const project = created.project_id || projectId;
          const previousTaskId = created.plan_status === 'pending' ? followedTask?.previousTaskId ?? follow_up_task_id : undefined;
          const route = { config, projectId: project, agentType, previousTaskId };
          pendingTasks.set(routingKey(config, created.plan_id), route);
          rememberTask(created.plan_id, route);
          return cardPayload({
            task_id: created.plan_id, previous_task_id: previousTaskId, status: created.plan_status || 'in_progress',
            project_id: project, project_url: project ? config.api.projectUrl(project) : undefined,
          }, config);
```

</details>

**依据 2 · 源码核查**：[src/index.ts:859-866](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L859-L866)

中断等待仍标任务运行。

```text
          exec.signal?.throwIfAborted();
          if (steering.signal.aborted) {
            pendingTasks.set(routingKey(config, task_id), pending);
            pendingTasks.set(routingKey(config, current), pending);
            return cardPayload({
              task_id: current, status: 'running', project_id: pending.projectId, previous_task_id: pending.previousTaskId,
              project_url: pending.projectId ? config.api.projectUrl(pending.projectId) : undefined,
              message: '已结束本次等待以处理用户插话。请先处理新消息。',
```

**依据 3 · 源码核查**：[src/index.ts:889-913](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L889-L913)

停止状态分列且只终态返回停止成品。

<details>
<summary>查看原文（25行）</summary>

```text
          const { task_id, status } = value;
          if (status === 'terminated') return renderCard(value, STOP_SUMMARY);
          if (status === 'login_required') return renderCard(value, DSH_LOGIN_REQUIRED);
          const messages: Record<string, string> = {
            stopping: 'Cheso 已收到停止请求，正在等待任务结束。',
            completed: 'Cheso 任务已完成。',
            failed: 'Cheso 任务已失败。',
            rolled_back: 'Cheso 任务已回滚。',
            pending: 'Cheso 正在交接任务，尚未确认停止。请稍后重试。',
          };
          return renderCard(value, `${messages[status ?? ''] ?? '请检查 Cheso 任务状态。'} 任务 ID：${task_id ?? ''}`);
        },
      },
      async execute({ task_id, task_site }, exec) {
        const task = routeTask(task_id, task_site, exec.agent);
        const { config } = task;
        try {
          const result = await stopTask(config.api, task_id, task.previousTaskId, exec.signal);
          rememberTask(result.task_id, task);
          if (result.status === 'terminated') return await stoppedCard({ ...result, project_id: task.projectId }, config, exec.signal);
          return { task_id: result.task_id, status: result.status, base_url: config.baseUrl };
        } catch (error) {
          if (error instanceof LoginRequired) return toolFailure(error, config, task_id);
          if (error instanceof ChesoApiError && error.code === 2313) {
            throw new Error('只有 Cheso 任务发起人或该项目的所有者可以停止任务。');
```

</details>

**依据 4 · 源码核查**：[src/index.ts:944-951](https://github.com/cheso-ai-platform/dsh-cheso-design/blob/b2e3ea3927d5be141f5dc12cdff1482f0bf6ef07/src/index.ts#L944-L951)

原项目仍可查询已生成资产。

```text
      async execute({ project }, exec) {
        const config = currentConfig();
        const projectId = projectIdFromReference(project, config.baseUrl);
        try {
          const files = await config.api.projectFiles(projectId, exec.signal);
          return cardPayload({
            files, project_id: projectId, project_url: config.api.projectUrl(projectId), status: 'completed',
          }, config);
```

#### 缺口

- 未观测当前界面误报频率或实际任务中的重复提交。
  **影响**：统一回执的收益待验证。
  **进一步探讨**：以同样的公开海报请求比较判断时间及误报率。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
