# DSH 文件资源管理器

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4b3a609](https://github.com/joejojoking-cloud/dsh-file-explorer/tree/4b3a609649af9d81b75e91dc194a74bf6b026811)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/joejojoking-cloud/dsh-file-explorer) [![npm 30d 276](https://img.shields.io/static/v1?label=npm+30d&message=276&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-explorer) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-file-explorer)
<!-- END META -->

> **功能**：在 DSH Web 会话中查看文件树和文本，并提供编辑入口。

> **亮点**：会话标题开关和覆盖面板装载文件浏览，用户可以读取并查看文本内容与提示。另有编辑界面。评价只覆盖维护者获准的附属测试项目。 见 [Q01](#research-q01)。

> **主要限制**：宿主文本预览设置大小上限，客户端保存回执区分成功及错误。回执适合提示结果，但前后版本确认和多人协作恢复仍须独立核对。 见 [Q02](#research-q02)。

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
  - [Q01 · 从当前会话能看到哪些文件动作？](#detail-section-11)
  - [Q02 · 能否用界面反馈验收保存？](#detail-section-12)
  - [Q03 · 什么决定部署后的文件访问范围？](#detail-section-13)
  - [Q04 · 什么时候相对独立编辑器有收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：授权用户在项目会话中反复检查相关文本文件

用已有本机文件管理器和编辑器查阅

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 界面 | 列表、查找、文本与编辑提示。 | 身份、授权和审计未经验证 | 
 | Host 路由 | 宿主文件服务接线。 | 身份、授权和审计未经验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容的 DSH Web slots、宿主 fs 及经独立验证的文件权限 | 回用已有本机文件管理器和编辑器查阅 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 授权用户在项目会话中反复检查相关文本文件 | 固定插件载入 | 
 | 对照 | 先验证只读查看和权限诊断 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容的 DSH Web slots、宿主 fs 及经独立验证的文件权限 | 验收入口 | 实际时间未知 | 
 | 持续 | 宿主文本预览设置大小上限，客户端保存回执区分成功及错误。回执适合提示结果，但前后版本确认和多人协作恢复仍须独立核对。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 用已有本机文件管理器和编辑器查阅 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 会话面板接入宿主文件服务并展示处理反馈 | 时长和退出状态未知 |

> **思考**：宿主文本预览设置大小上限，客户端保存回执区分成功及错误。回执适合提示结果，但前后版本确认和多人协作恢复仍须独立核对。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：会话标题开关和覆盖面板装载文件浏览，用户可以读取并查看文本内容与提示。另有编辑界面。评价只覆盖维护者获准的附属测试项目。 见 [Q01](#research-q01)。

面板通过宿主文件和 Web 服务处理请求。树展示与选中项目提供任务语境，实际授权、文件范围和审计需要由现场宿主独立核验。本轮只看防御边界。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主文本预览设置大小上限，客户端保存回执区分成功及错误。回执适合提示结果，但前后版本确认和多人协作恢复仍须独立核对。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

常在 DSH 会话中核对项目文本的获准用户可以观察面板预览。比独立切换编辑器多会话内文件定位和读数回执。若实际文件范围或授权不清，沿用宿主已认可的编辑器。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 src/client/index.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：先验证只读查看和权限诊断

**分析版本**

- **仓库**：[joejojoking-cloud/dsh-file-explorer](https://github.com/joejojoking-cloud/dsh-file-explorer)
- **版本号**：0.1.7（[固定提交 4b3a609](https://github.com/joejojoking-cloud/dsh-file-explorer/tree/4b3a609649af9d81b75e91dc194a74bf6b026811)）
- **版本日期**：2026-08-31（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

先验证只读查看和权限诊断 见 [Q04](#research-q04)。

先验证只读查看和权限诊断

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 84 | — | — | 1591 |
| .js | source | 3 | 3861 | 3666 | 226 | — |
| .ts | source | 3 | 1865 | 1649 | 167 | — |
| .mjs | test | 1 | 190 | 161 | 12 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/joejojoking-cloud/dsh-file-explorer/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：授权用户在项目会话中反复检查相关文本文件能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从当前会话能看到哪些文件动作？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

会话标题开关和覆盖面板装载文件浏览，用户可以读取并查看文本内容与提示。另有编辑界面。评价只覆盖维护者获准的附属测试项目。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:1482-1491](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/client/index.ts#L1482-L1491)

会话面板和入口。

<details>
<summary>查看原文（10行）</summary>

```text
			const slots = ctx.get('slots');
			if (slots === undefined) return;
			slots.inject('shell.overlay', () => slots.register(
				{ name: 'shell.overlay', id: 'file-explorer', order: 90, label: '文件资源管理器' },
				(props) => react.createElement(ExplorerPanel, props),
			));
			slots.inject('conversation.session.header.actions', () => slots.register(
				{ name: 'conversation.session.header.actions', id: 'file-explorer-toggle', order: 30, label: '文件资源管理器' },
				(props) => react.createElement(ToggleButton, props),
			));
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:1110-1123](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/client/index.ts#L1110-L1123)

文本读数与呈现。

<details>
<summary>查看原文（14行）</summary>

```text
				api.read(entry.path).then((res) => {
					updateTab(entry.path, (t) => {
						if (res && res.error) return { ...t, state: 'error', message: res.error, editing: false, preview: false };
						if (res && res.tooLarge) return { ...t, state: 'too-large', size: res.size, editing: false, preview: false };
						return { ...t, state: 'ready', content: res.content, size: res.size };
					});
				}).catch((err) => {
					updateTab(entry.path, (t) => ({ ...t, state: 'error', message: String((err && err.message) || err), editing: false, preview: false }));
				});
			};

			const findEntry = (t, path) => {
				const walk = (dir) => {
					const children = t.cache.get(dir);
```

</details>

#### 缺口

- 真实宿主范围未知
  **影响**：继续用授权编辑器
  **进一步探讨**：从无敏测试项目找一个已知文本

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 能否用界面反馈验收保存？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

宿主文本预览设置大小上限，客户端保存回执区分成功及错误。回执适合提示结果，但前后版本确认和多人协作恢复仍须独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:141-151](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/index.ts#L141-L151)

文本大小保护及读取。

<details>
<summary>查看原文（11行）</summary>

```text
          return
        }
        const size = typeof info.size === 'number' ? info.size : 0
        if (size > MAX_READ) {
          send(res, 200, { tooLarge: true, size })
          return
        }
        const content = await fs.readText(target)
        send(res, 200, { content, size })
      } catch (err) {
        send(res, 500, { error: message(err) })
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:1150-1166](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/client/index.ts#L1150-L1166)

保存反馈。

<details>
<summary>查看原文（17行）</summary>

```text
				api.write(path, content).then((res) => {
					if (res && res.error) showStatus({ ok: false, text: '保存失败：' + res.error });
					else {
						updateTab(path, (t) => ({ ...t, editing: false }));
						showStatus({ ok: true, text: '已保存' });
					}
				}).catch((err) => showStatus({ ok: false, text: '保存失败：' + String((err && err.message) || err) }));
			};

			const refresh = () => {
				if (!tree || !tree.rootPath) return;
				const root = tree.rootPath;
				const name = tree.rootName;
				setTree({ rootPath: root, rootName: name, expanded: new Set([root]), cache: new Map(), loading: new Set([root]), selected: null, errors: {} });
				loadChildren(root);
			};

```

</details>

#### 缺口

- 文件并发及持久性未验
  **影响**：批准的编辑器及版本控制
  **进一步探讨**：先只对照预览与原文

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么决定部署后的文件访问范围？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

面板通过宿主文件和 Web 服务处理请求。树展示与选中项目提供任务语境，实际授权、文件范围和审计需要由现场宿主独立核验。本轮只看防御边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:18-25](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/index.ts#L18-L25)

宿主文件服务。

```text
export const name = 'file-explorer'
export const inject = ['fs']

const MAX_READ = 1_000_000

export function apply(ctx) {
  const fs = ctx.fs
  const message = (err) => String((err && err.message) || err)
```

**依据 2 · 源码核查**：[src/index.ts:55-64](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/index.ts#L55-L64)

宿主 Web 注册。

<details>
<summary>查看原文（10行）</summary>

```text
  let registered = false
  const registerWeb = () => {
    if (registered) return
    const webServer = ctx.get('webServer') ?? ctx.get('httpServer')
    if (webServer === undefined) return
    registered = true

    const route = (path, handler) => {
      ctx.effect(() => webServer.register({ kind: 'exact', path, handler }), 'file-explorer: ' + path)
    }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:341-345](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/index.ts#L341-L345)

宿主服务就绪时接线。

```text
  registerWeb()
  ctx.on('internal/service', (name) => {
    if (name === 'webServer' || name === 'httpServer' || name === 'shell') registerWeb()
  })
}
```

#### 缺口

- 身份、授权和审计未经验证
  **影响**：保持原宿主已授权的人工流程
  **进一步探讨**：部署者查访问策略及报告

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候相对独立编辑器有收益？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

比较同一无敏文本在会话面板与独立编辑器的查找及阅读，记录看到的项目归属、权限诊断及回原编辑器状态。试用基线是只读，权限和文件范围无法证明则继续独立工具。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:1110-1123](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/client/index.ts#L1110-L1123)

正常读取结果。

<details>
<summary>查看原文（14行）</summary>

```text
				api.read(entry.path).then((res) => {
					updateTab(entry.path, (t) => {
						if (res && res.error) return { ...t, state: 'error', message: res.error, editing: false, preview: false };
						if (res && res.tooLarge) return { ...t, state: 'too-large', size: res.size, editing: false, preview: false };
						return { ...t, state: 'ready', content: res.content, size: res.size };
					});
				}).catch((err) => {
					updateTab(entry.path, (t) => ({ ...t, state: 'error', message: String((err && err.message) || err), editing: false, preview: false }));
				});
			};

			const findEntry = (t, path) => {
				const walk = (dir) => {
					const children = t.cache.get(dir);
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:1482-1491](https://github.com/joejojoking-cloud/dsh-file-explorer/blob/4b3a609649af9d81b75e91dc194a74bf6b026811/src/client/index.ts#L1482-L1491)

可见入口。

<details>
<summary>查看原文（10行）</summary>

```text
			const slots = ctx.get('slots');
			if (slots === undefined) return;
			slots.inject('shell.overlay', () => slots.register(
				{ name: 'shell.overlay', id: 'file-explorer', order: 90, label: '文件资源管理器' },
				(props) => react.createElement(ExplorerPanel, props),
			));
			slots.inject('conversation.session.header.actions', () => slots.register(
				{ name: 'conversation.session.header.actions', id: 'file-explorer-toggle', order: 30, label: '文件资源管理器' },
				(props) => react.createElement(ToggleButton, props),
			));
```

</details>

#### 缺口

- 时长和退出状态未知
  **影响**：回独立编辑器
  **进一步探讨**：先验证只读查看和权限诊断

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
