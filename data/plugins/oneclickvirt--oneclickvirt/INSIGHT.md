# OneClickVirt

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[3ea127e](https://github.com/oneclickvirt/oneclickvirt/tree/3ea127e3139c0ee5d0920ff638dd692658d685b7)

<!-- BEGIN META -->
[![GitHub ★ 392](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=392&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oneclickvirt/oneclickvirt) [![npm 30d 1,185](https://img.shields.io/static/v1?label=npm+30d&message=1%2C185&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-oneclickvirt) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-oneclickvirt)
<!-- END META -->

> **功能**：在 DSH 内查看和管理 OneClickVirt 虚拟机、容器、节点与任务。

> **亮点**：统一编号与查询入口，让面板选择和会话核查使用相同平台上下文。[Q01](#research-q01)

> **主要限制**：按实例筛任务可能截断，提交结果也不代表资源已经就绪。[Q02](#research-q02)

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
  - [Q01 · 怎样把面板上的虚拟机和会话查到的任务对应起来？](#detail-section-11)
  - [Q02 · 为什么任务已提交和任务列表为空都不能证明完成？](#detail-section-12)
  - [Q03 · 登录变更和退出后还要核实什么？](#detail-section-13)
  - [Q04 · 怎样先验证只读核查的收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者可把实例和任务信息带回 DSH 进行只读排查。[Q01](#research-q01)

控制台直接显示平台记录，需要人工搬运到会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 实例核查 | 核对编号和状态 | 依赖登录角色 |
| 任务查询 | 查看进度 | 实例过滤有分页上限 |
| 资源变更 | 提交平台任务 | 提交后仍要回读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容宿主 | 必需 | 工具及面板 | 对应入口缺失 |
| 平台和授权账号 | 必需 | 取得资源范围 | 请求被拒 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择 | 维护者使用独立只读身份 | 核对所属环境 |
| 对照 | 检查已存在任务及实例 | 记录扫描范围 |
| 退出 | 注销并复核远端状态 | 回控制台 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试平台费用未知 | 准备最小权限身份 | 平台需可达 |
| 持续 | 请求与实例支出待核 | 核对终态 | 日志不完整 |
| 恢复 | 平台任务可能继续计费 | 检查授权与资源 | 需独立核对 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查询 | 面板与工具共享服务 | 真实权限范围 |
| 定位 | 提供扫描数量 | 历史完整性 |

> **思考**：按实例筛任务可能截断，提交结果也不代表资源已经就绪。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：统一编号与查询入口，让面板选择和会话核查使用相同平台上下文。[Q01](#research-q01)

用修订号限制旧响应跨会话生效；分页完整性还依赖上游总数。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

按实例筛任务可能截断，提交结果也不代表资源已经就绪。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅观察。先以独立只读账号比较历史记录；若范围或终态不符应注销并回控制台，不在生产执行变更。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查宿主工具、面板、任务和退出路径，未访问真实平台。 显式列出扫描范围可能减少误判，若空集合仍被误读就放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 package.json、skills/dsh.patch.yml、skills/dsh-plugin.mjs、skills/dsh-client.js、skills/dsh-service.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查宿主工具、面板、任务和退出路径，未访问真实平台。
- 下一步：以同一任务编号比对控制台和插件。

**分析版本**

- **仓库**：[oneclickvirt/oneclickvirt](https://github.com/oneclickvirt/oneclickvirt)
- **版本号**：20261218.32950.0（[固定提交 3ea127e](https://github.com/oneclickvirt/oneclickvirt/tree/3ea127e3139c0ee5d0920ff638dd692658d685b7)）
- **版本日期**：2026-12-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

显式列出扫描范围可能减少误判，若空集合仍被误读就放弃。[Q04](#research-q04)

以同一任务编号比对控制台和插件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 3834 | — | — | 33813 |
| .mjs | source | 8 | 657 | 634 | 21 | — |
| .mjs | test | 3 | 294 | 288 | 15 | — |
| .md | test | 1 | 155 | — | — | 6020 |
| .js | source | 220 | 31021 | 27803 | 1257 | — |
| .js | test | 29 | 1645 | 1473 | 23 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/oneclickvirt/oneclickvirt/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/oneclickvirt/oneclickvirt/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/oneclickvirt/oneclickvirt/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何在 DSH 内确认虚拟机管理任务的真实结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样把面板上的虚拟机和会话查到的任务对应起来？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护者排查实例变更时，原本要在控制台查实例、再把任务状态粘回对话。补丁载入根模块，面板通过专用接口提交调用，模型工具经参数检查后进入同一服务。服务按登录角色选择用户或管理端路径，按实例编号取详情。用同一账户和编号核对实例与任务可以减少复制，但共享服务不代表不同操作者自动获得各自隔离的权限，也不能取代平台本身。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:10-18](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/package.json#L10-L18)

实际双端导出

```text
  "engines": { "node": ">=22.6.0", "dsh": ">=0.2.2-rc.1" },
  "exports": {
    ".": "./skills/dsh-plugin.mjs",
    "./client": "./skills/dsh-client.js",
    "./locale/en.json": "./skills/en.json",
    "./locale/zh.json": "./skills/zh.json",
    "./icon": "./skills/dsh-icon.svg"
  },
  "files": ["skills/dsh-plugin.mjs", "skills/dsh-service.mjs", "skills/dsh-store.mjs", "skills/dsh-client.js", "skills/dsh.patch.yml", "skills/dsh-icon.svg", "skills/en.json", "skills/zh.json", "skills/SKILL.md", "skills/SKILL_ZH.md", "README.md", "README_ZH.md", "LICENSE"],
```

**依据 2 · 源码核查**：[skills/dsh.patch.yml:1-4](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh.patch.yml#L1-L4)

根包挂载

```text
- insert:
    - id: oneclickvirt
      name: dsh-plugin-oneclickvirt
      config: {}
```

**依据 3 · 源码核查**：[skills/dsh-plugin.mjs:44-54](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-plugin.mjs#L44-L54)

服务创建和依赖注册

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx, config = {}) {
  if (typeof ctx?.inject !== 'function' || typeof ctx?.effect !== 'function') throw new VirtError('DSH_INCOMPATIBLE', 'Use a DSH version with the native plugin lifecycle API')
  const service = new OneClickVirtService(config)
  ctx.effect(() => () => service.dispose())
  ctx.inject(['credentials'], scope => {
    if (typeof scope.credentials?.readRecord === 'function' && typeof scope.credentials?.modifyRecord === 'function') service.store.attach(scope.credentials).catch(() => {})
  })
  ctx.inject(['connection'], scope => {
    if (typeof scope.connection?.fetch?.register !== 'function') return
    service.host.connection = true
    scope.connection.fetch.register({ path: '/api/oneclickvirt.plugin', methods: ['POST'], requestBody: 'buffered', async fetch(request) {
```

</details>

**依据 4 · 源码核查**：[skills/dsh-plugin.mjs:64-70](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-plugin.mjs#L64-L70)

面板调用处理

```text
        else if (input.action === 'call') {
          const operation = operations.find(item => item.name === input.name)
          if (!operation) throw new VirtError('UNKNOWN_OPERATION', 'Unknown operation')
          validateArguments(operation.parameters, input.args || {})
          data = await service.call(input.name, input.args || {}, request.signal)
        } else throw new VirtError('UNKNOWN_OPERATION', 'Unknown plugin operation')
        return Response.json({ data }, { headers: { 'Cache-Control': 'no-store' } })
```

**依据 5 · 源码核查**：[skills/dsh-plugin.mjs:76-89](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-plugin.mjs#L76-L89)

工具绑定同一服务

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.inject(['tools'], scope => {
    if (typeof scope.tools?.register !== 'function') return
    service.host.tools = true
    for (const operation of [...operations, spec('guide', 'Read the OneClickVirt workflow, account scope and creation examples before managing instances.')]) scope.tools.register({
      name: 'oneclickvirt_' + operation.name, description: operation.description,
      parameters: operation.parameters,
      output: { schema: {}, render: (_args, value) => [{ type: 'text', text: JSON.stringify(value) }] },
      isConcurrencySafe: () => operation.safe,
      execute: async (args, exec = {}) => {
        validateArguments(operation.parameters, args)
        if (exec.signal?.aborted) throw exec.signal.reason
        return operation.name === 'guide' ? guide() : service.call(operation.name, args, exec.signal)
      },
    })
```

</details>

**依据 6 · 源码核查**：[skills/dsh-client.js:106-112](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-client.js#L106-L112)

页面按标签加载实例和任务

```text
            const name = ({ overview: 'get_system_status', instances: 'list_instances', providers: 'list_providers', create: 'list_providers', tasks: 'tasks' })[tab]
            if (!name) return
            const data = await call(name, tab === 'overview' ? {} : tab === 'instances' ? { page, pageSize: 20, name: search, status: filter } : { page: tab === 'tasks' ? taskPage : providerPage, pageSize: 20 }, controller.signal)
            if (controller.signal.aborted || revision !== epoch.current) return
            if (tab === 'overview') setOverview(data)
            else if (tab === 'instances') setInstances({ list: rows(data), total: data?.total ?? rows(data).length })
            else if (tab === 'tasks') setTasks({ list: rows(data), total: data?.total ?? rows(data).length })
```

**依据 7 · 源码核查**：[skills/dsh-client.js:222-225](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-client.js#L222-L225)

主面板与侧栏

```text
        sidebarDispose = show ? ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({ name: 'sidebar.panellist', id: 'oneclickvirt', order: 26, label: () => t('panel'), locale: 'oneclickvirt' }, Icon)) : null
      }
      ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: 'oneclickvirt', locale: 'oneclickvirt' }, Seat))
      ctx.slots.inject('shell.overlay', () => ctx.slots.register({ name: 'shell.overlay', id: 'oneclickvirt-keeper', locale: 'oneclickvirt' }, Keeper))
```

**依据 8 · 源码核查**：[skills/dsh-service.mjs:219-228](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L219-L228)

按角色和编号取数

<details>
<summary>查看原文（10行）</summary>

```text
  async call(name, args = {}, signal) {
    await this.restore(signal)
    const area = this.admin ? 'admin' : 'user'
    const id = () => positive(args.instance_id, 'instance_id')
    const query = () => new URLSearchParams({ page: String(integer(args.page, 1, 100000)), pageSize: String(integer(args.pageSize, 20, 100)), ...(args.name ? { name: String(args.name).slice(0, 128) } : {}), ...(args.status ? { status: String(args.status).slice(0, 30) } : {}) }).toString()
    if (name === 'list_instances') return this.request('/' + area + '/instances?' + query(), 'GET', undefined, signal)
    if (name === 'get_instance_detail') return this.request('/' + area + '/instances/' + id(), 'GET', undefined, signal)
    if (name === 'list_providers') return this.request(this.admin ? '/admin/providers?' + query() : '/user/providers/available', 'GET', undefined, signal)
    if (name === 'get_system_status') return this.request('/' + area + '/dashboard', 'GET', undefined, signal)
    if (name === 'health_check') return this.request('/admin/providers/' + positive(args.provider_id, 'provider_id') + '/health-check', 'POST', {}, signal, true)
```

</details>

#### 缺口

- 未核对平台返回的资源范围。
  **影响**：不能假定可用于共享宿主。
  **进一步探讨**：用专用测试账户与控制台比对同一编号。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么任务已提交和任务列表为空都不能证明完成？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

前端依据角色提供不同创建参数，提交返回后转到任务页。实例操作会经过编号检查，删除另要求确认字段，该字段本身无法证明用户意愿。按实例筛任务最多查十页、每页请求一百条，再在本地过滤。返回扫描数量与覆盖标志，若服务不返总数，代码会以当页条数代替，可能首屏就标为完整。日志调用也明确返回无法取得客机日志。验收需查具体任务终态并回读实例，必要时由维护者查平台原始记录。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-client.js:171-183](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-client.js#L171-L183)

创建后展示提交而非成功

<details>
<summary>查看原文（13行）</summary>

```text
      const create = event => {
        event.preventDefault()
        execute(async () => {
          const images = rows(catalog?.images), image = images.find(row => String(row.id) === draft.image_id)
          if (!image) throw new Error(t('selectImage'))
          const args = { provider_id: Number(draft.provider_id), instance_type: draft.instance_type }
          if (draft.network_type) args.network_type = draft.network_type
          if (admin) Object.assign(args, { image: image.name, cpu: Number(draft.cpu), memory: Number(draft.memory), disk: Number(draft.disk), ...(draft.name ? { name: draft.name } : {}), ...(draft.user_id ? { user_id: Number(draft.user_id) } : {}), ...(draft.bandwidth ? { bandwidth: Number(draft.bandwidth) } : {}) })
          else Object.assign(args, { image_id: image.id, cpu_id: draft.cpu_id, memory_id: draft.memory_id, disk_id: draft.disk_id, bandwidth_id: draft.bandwidth_id, description: draft.description || '' })
          const revision = epoch.current
          await call('create_instance', args)
          if (revision === epoch.current) { setToast(t('submitted')); setTab('tasks'); setTaskPage(1) }
        })
```

</details>

**依据 2 · 源码核查**：[skills/dsh-service.mjs:229-243](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L229-L243)

确认和两套创建参数

<details>
<summary>查看原文（15行）</summary>

```text
    if (['start_instance', 'stop_instance', 'restart_instance', 'delete_instance'].includes(name)) {
      const action = name.split('_')[0], instance = id()
      if (action === 'delete' && args.confirm !== true) throw new VirtError('CONFIRM_REQUIRED', 'Confirm the exact instance before deleting it')
      if (this.admin) return this.request('/admin/instances/' + instance + (action === 'delete' ? '' : '/action'), action === 'delete' ? 'DELETE' : 'POST', action === 'delete' ? undefined : { action }, signal)
      return this.request('/user/instances/action', 'POST', { instanceId: instance, action }, signal)
    }
    if (name === 'create_instance') {
      const provider = positive(args.provider_id, 'provider_id')
      if (!['container', 'vm'].includes(args.instance_type)) throw new VirtError('INVALID_ARGUMENTS', 'Choose container or vm')
      if (this.admin) {
        if (typeof args.image !== 'string' || !args.image.trim()) throw new VirtError('INVALID_ARGUMENTS', 'Select an image from the provider catalog')
        return this.request('/admin/instances', 'POST', { provider_id: provider, instance_type: args.instance_type, image: args.image, cpu: positive(args.cpu, 'cpu'), memory: positive(args.memory, 'memory'), disk: positive(args.disk, 'disk'), ...(args.name ? { name: String(args.name).slice(0, 128) } : {}), ...(args.network_type ? { network_type: args.network_type } : {}), ...(args.bandwidth ? { bandwidth: positive(args.bandwidth, 'bandwidth') } : {}), ...(args.user_id ? { userId: positive(args.user_id, 'user_id') } : {}) }, signal)
      }
      for (const key of ['cpu_id', 'memory_id', 'disk_id', 'bandwidth_id']) if (typeof args[key] !== 'string' || !args[key]) throw new VirtError('INVALID_ARGUMENTS', 'Read the instance catalog and select ' + key)
      return this.request('/user/instances', 'POST', { providerId: provider, imageId: positive(args.image_id, 'image_id'), cpuId: args.cpu_id, memoryId: args.memory_id, diskId: args.disk_id, bandwidthId: args.bandwidth_id, description: String(args.description || ''), ...(args.network_type ? { networkType: args.network_type } : {}) }, signal)
```

</details>

**依据 3 · 源码核查**：[skills/dsh-service.mjs:254-257](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L254-L257)

客机日志不可取

```text
    if (name === 'get_instance_logs') {
      const detail = await this.call('get_instance_detail', { instance_id: id() }, signal)
      return { available: false, instance_id: args.instance_id, message: 'Guest log retrieval is not exposed by this OneClickVirt HTTP API. Instance state and task errors are available for troubleshooting.', instance: detail, tasks: await this.call('tasks', { instance_id: args.instance_id }, signal) }
    }
```

**依据 4 · 源码核查**：[skills/dsh-service.mjs:265-277](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L265-L277)

分页、缺总数与覆盖标志

<details>
<summary>查看原文（13行）</summary>

```text
    if (name === 'tasks') {
      if (args.instance_id === undefined) return this.request('/' + area + '/tasks?' + query(), 'GET', undefined, signal)
      // Filter a bounded set for compatibility with user task lists and older
      // controllers that do not support filtering by instance ID.
      const instanceId = id(), list = []; let scanned = 0, total = 0
      for (let page = 1; page <= 10; page++) {
        const result = await this.request('/' + area + '/tasks?page=' + page + '&pageSize=100', 'GET', undefined, signal)
        const rows = Array.isArray(result) ? result : result?.list || []
        total = result?.total ?? rows.length; scanned += rows.length
        list.push(...rows.filter(row => (row.instanceId ?? row.instance_id) === instanceId))
        if (!rows.length || scanned >= total) break
      }
      return { list, total: list.length, scanned, complete: scanned >= total }
```

</details>

#### 缺口

- 不同平台版本是否总提供总数未知。
  **影响**：空集合可能只是局部结果。
  **进一步探讨**：用已有多页任务的测试租户核对编号、总数与实例状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 登录变更和退出后还要核实什么？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

宿主生命周期和连接能力决定界面接口是否可用。服务支持令牌或密码方式，默认尝试记住登录。持久记录改变时清空当前会话，请求返回时也复核修订。退出会取消本地请求并标记退出，仅在有自管令牌编号时尝试远端撤销，网页会提示撤销异常。外部提供的令牌和已入队平台任务仍要由管理员核对，退出并不撤销云端操作。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-plugin.mjs:44-53](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-plugin.mjs#L44-L53)

宿主版本和连接条件

<details>
<summary>查看原文（10行）</summary>

```text
export function apply(ctx, config = {}) {
  if (typeof ctx?.inject !== 'function' || typeof ctx?.effect !== 'function') throw new VirtError('DSH_INCOMPATIBLE', 'Use a DSH version with the native plugin lifecycle API')
  const service = new OneClickVirtService(config)
  ctx.effect(() => () => service.dispose())
  ctx.inject(['credentials'], scope => {
    if (typeof scope.credentials?.readRecord === 'function' && typeof scope.credentials?.modifyRecord === 'function') service.store.attach(scope.credentials).catch(() => {})
  })
  ctx.inject(['connection'], scope => {
    if (typeof scope.connection?.fetch?.register !== 'function') return
    service.host.connection = true
```

</details>

**依据 2 · 源码核查**：[skills/dsh-service.mjs:123-135](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L123-L135)

登录方式与记忆选项

<details>
<summary>查看原文（13行）</summary>

```text
  async login(input, signal) {
    const baseUrl = baseAddress(input.baseUrl, input.allowHTTP === true), revision = ++this.revision
    if (!['password', 'token'].includes(input.mode)) throw new VirtError('INVALID_ARGUMENTS', 'Choose password or API token sign-in')
    const initial = await this.store.read(), previous = this.session || (initial?.kind === 'grant' && !initial.payload?.signedOut ? initial.payload : null)
    const candidate = { id: randomUUID(), baseUrl, allowHTTP: input.allowHTTP === true, token: '', persistent: input.remember !== false }
    this.pending = candidate
    let owned
    try {
      if (input.mode === 'token') {
        if (typeof input.token !== 'string' || !input.token.trim() || input.token.length > 8192 || /\s/.test(input.token.trim())) throw new VirtError('INVALID_ARGUMENTS', 'Enter an API token')
        candidate.token = input.token.trim()
      } else {
        if (typeof input.username !== 'string' || typeof input.password !== 'string' || !input.username || !input.password) throw new VirtError('INVALID_ARGUMENTS', 'Enter your username and password')
```

</details>

**依据 3 · 源码核查**：[skills/dsh-service.mjs:176-202](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L176-L202)

退出与会话竞争处理

<details>
<summary>查看原文（27行）</summary>

```text
  async logout(signal) {
    ++this.revision
    this.signedOut = true
    const current = this.session, pending = this.pending
    this.pending = null
    this.session = null; this.connectionError = ''
    for (const controller of this.controllers) controller.abort()
    const stored = await this.store.read()
    const saved = stored?.kind === 'grant' && !stored.payload?.signedOut ? stored.payload : null
    const previous = saved?.id === pending?.id ? saved : current || saved
    await this.store.modify(async record => !previous || matching(record, previous) ? { kind: 'grant', payload: { signedOut: true, id: previous?.id || randomUUID() } } : undefined)
    let revoked = true
    if (previous?.ownedTokenId) { try { await this.exchange(previous, '/user/api-tokens/' + previous.ownedTokenId, 'DELETE', undefined, signal) } catch { revoked = false } }
    return { ...this.snapshot(), remoteTokenRevoked: revoked }
  }
  async request(route, method, body, signal, requireAdmin = false) {
    await this.restore(signal)
    const session = this.session, revision = this.revision
    if (!session) throw new VirtError('LOGIN_REQUIRED', 'Sign in from the OneClickVirt page; never send passwords or tokens in chat', 401)
    if (session.persistent && !matching(await this.store.read(), session)) {
      this.session = null; ++this.revision
      throw new VirtError('SESSION_CHANGED', 'Login changed in another DSH process; reopen this page')
    }
    if (requireAdmin && !this.admin) throw new VirtError('FORBIDDEN', 'This operation requires an administrator account', 403)
    try {
      const result = await this.exchange(session, route, method, body, signal)
      if (revision !== this.revision || this.session?.id !== session.id) throw new VirtError('SESSION_CHANGED', 'Login changed while this request was running; refresh before continuing')
```

</details>

**依据 4 · 源码核查**：[skills/dsh-client.js:149-156](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-client.js#L149-L156)

显示退出警告

```text
      const signOut = () => execute(async () => {
        signingOut.current = true; ++epoch.current; ++catalogRevision.current
        try {
          const result = await api({ action: 'logout' }, lifetime.current.signal)
          adopt(result); setLogin(old => ({ ...old, password: '', token: '', captcha: '', captchaId: '' })); setCaptcha('')
          setError(result.remoteTokenRevoked ? '' : t('revokeWarning'))
        } catch (e) { setError(e.message) }
        finally { signingOut.current = false }
```

#### 缺口

- 未验证远端撤销结果和任务计费。
  **影响**：不能保证退出即停止资源占用。
  **进一步探讨**：在隔离测试租户中比对登录状态与已有资源，核查远端授权。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样先验证只读核查的收益？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

建议观察。可以把任务标识、实际扫描范围和实例终态放在同一份核对表内。以已有的历史任务比较原控制台、当前插件和显式列出覆盖范围的报告，计量正确定位一条任务的用时和误判数。若空列表仍被当成成功，或复查更慢，就放弃。仅用已有只读测试身份，避免为演练创建或更改资源。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-service.mjs:270-277](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L270-L277)

扫描范围可单列

```text
      for (let page = 1; page <= 10; page++) {
        const result = await this.request('/' + area + '/tasks?page=' + page + '&pageSize=100', 'GET', undefined, signal)
        const rows = Array.isArray(result) ? result : result?.list || []
        total = result?.total ?? rows.length; scanned += rows.length
        list.push(...rows.filter(row => (row.instanceId ?? row.instance_id) === instanceId))
        if (!rows.length || scanned >= total) break
      }
      return { list, total: list.length, scanned, complete: scanned >= total }
```

**依据 2 · 源码核查**：[skills/dsh-service.mjs:224-225](https://github.com/oneclickvirt/oneclickvirt/blob/3ea127e3139c0ee5d0920ff638dd692658d685b7/skills/dsh-service.mjs#L224-L225)

实例详情可独立查

```text
    if (name === 'list_instances') return this.request('/' + area + '/instances?' + query(), 'GET', undefined, signal)
    if (name === 'get_instance_detail') return this.request('/' + area + '/instances/' + id(), 'GET', undefined, signal)
```

#### 缺口

- 没有真实排障时长和误判率。
  **影响**：不能建议生产变更。
  **进一步探讨**：优先比对历史任务，不一致就退出并回到控制台。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
