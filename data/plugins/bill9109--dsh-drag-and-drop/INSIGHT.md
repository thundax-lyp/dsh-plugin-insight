# DSH 拖放定位

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6119a2c](https://github.com/bill9109/dsh-drag-and-drop/tree/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bill9109/dsh-drag-and-drop) [![npm 30d 558](https://img.shields.io/static/v1?label=npm+30d&message=558&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drag-and-drop) [![最新发布 2026-08-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drag-and-drop)
<!-- END META -->

> **功能**：在 DSH Web 拖放文件时解析原路径，并提示需用户选择的候选。

> **亮点**：在 DSH Web 拖放文件时解析原路径，并提示需用户选择的候选。 [Q01](#research-q01)

> **主要限制**：同名/内容相近时需人工核选择。[Q02](#research-q02)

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
  - [Q01 · 拖入文件时如何得到可用引用？](#detail-section-11)
  - [Q02 · 同名与指纹不匹配怎么回执？](#detail-section-12)
  - [Q03 · 怎样验证退出与正确率？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 输入框引用已有本地文件的用户

在平台文件管理器复制路径。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 文件定位 | 得到当前输入引用 | 需要 Web 和已授权本地文件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与允许的文件工作区 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH Web 与允许的文件工作区 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH Web 拖放文件时解析原路径，并提示需用户选择的候选。 | 实际收益未测 |

> **思考**：同名/内容相近时需人工核选择。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH Web 拖放文件时解析原路径，并提示需用户选择的候选。 [Q01](#research-q01)

元信息唯一时可直接返回，多个候选再用内容摘要比对；一次样本不足可要求全量值，匹配仍多会交用户选择。目录同样有结构和内容确认。宿主区分方法错误、请求解析错误和正常未找到。

<a id="detail-section-5"></a>

### 1.4 主要限制

同名/内容相近时需人工核选择。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在 DSH 引用本地文件的用户可先试普通文件。相比手工复制路径，拖放定位可对同名候选作提示。若歧义无法核对或出现范围错误，就回手工复制。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/client.js、src/locator.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：临时 Profile 拖一普通文件、一对同名文件和一空目录，记录实际路径和是否出现选择。撤载后核全局监听清理，回手工拷贝。结果无法定位原文件或范围过宽时暂停。

**分析版本**

- **仓库**：[bill9109/dsh-drag-and-drop](https://github.com/bill9109/dsh-drag-and-drop)
- **版本号**：0.1.7（[固定提交 6119a2c](https://github.com/bill9109/dsh-drag-and-drop/tree/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db)）
- **版本日期**：2026-10-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较启停后单次动作及确认路径。[Q03](#research-q03)

临时 Profile 拖一普通文件、一对同名文件和一空目录，记录实际路径和是否出现选择。撤载后核全局监听清理，回手工拷贝。结果无法定位原文件或范围过宽时暂停。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 593 | — | — | 5774 |
| .js | source | 21 | 2571 | 2424 | 153 | — |
| .mjs | source | 3 | 214 | 153 | 43 | — |
| .ts | source | 19 | 1284 | 1106 | 64 | — |
| .ts | test | 9 | 465 | 415 | 14 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/bill9109/dsh-drag-and-drop/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH Web 拖放文件时解析原路径，并提示需用户选择的候选。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 拖入文件时如何得到可用引用？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

浏览器分别处理文件和目录，传宿主定位请求；结果未唯一时交用户选择。相对切文件管理器取得路径，可在原输入框把不同文件候选联系到当前任务。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:647-665](https://github.com/bill9109/dsh-drag-and-drop/blob/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db/lib/client.js#L647-L665)

分文件类型调用实际定位。

<details>
<summary>查看原文（19行）</summary>

```text
			const { directories, files } = droppedItems(dataTransfer);
			const entries = [...directories.map((directory) => ({
				name: directory.name,
				locate: () => locateDroppedDirectory(directory, ctx.workspaces, currentWorkspacePath(ctx))
			})), ...files.map((file) => ({
				name: file.name,
				locate: () => locateDroppedFile(file, ctx.workspaces, currentWorkspacePath(ctx))
			}))];
			const found = [];
			const failures = [];
			for (const entry of entries) try {
				const result = await entry.locate();
				if (result.status === "found") found.push(result.path);
				else if (result.status === "choose") {
					const selected = await choosePath(entry.name, result.candidates);
					if (selected === void 0) failures.push(entry.name);
					else found.push(selected);
				} else if (result.status === "error") failures.push(`${entry.name}（${result.message}）`);
				else failures.push(entry.name);
```

</details>

**依据 2 · 源码核查**：[src/locator.ts:194-207](https://github.com/bill9109/dsh-drag-and-drop/blob/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db/src/locator.ts#L194-L207)

文件候选和选择分支。

<details>
<summary>查看原文（14行）</summary>

```text
    const candidates = await metadataCandidates(request.file, request)
    if (candidates.length === 0) return { status: 'not-found' }
    if (candidates.length === 1) return { status: 'found', path: candidates[0].path }
    return { status: 'sample-required', candidates: candidates.map(candidate => candidate.path) }
  }
  if ((request.phase !== 'sample' && request.phase !== 'full') || request.digest === undefined || request.candidates === undefined) {
    return { status: 'error', message: 'digest phase requires candidates and digest' }
  }
  const matched = await matchingFileDigest(request.candidates, request.digest, request.phase, request.file)
  if (matched.length === 0) return { status: 'not-found' }
  if (matched.length === 1) return { status: 'found', path: matched[0] }
  if (request.phase === 'sample' && request.file.size <= SMALL_FILE_BYTES) return { status: 'choose', candidates: matched }
  if (request.phase === 'sample') return { status: 'full-required', candidates: matched }
  return { status: 'choose', candidates: matched }
```

</details>

#### 缺口

- 真实浏览器拖放和权限未测
  **影响**：本机目录位置变化可能错配
  **进一步探讨**：用两个普通同名文件查用户选择

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同名与指纹不匹配怎么回执？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

元信息唯一时可直接返回，多个候选再用内容摘要比对；一次样本不足可要求全量值，匹配仍多会交用户选择。目录同样有结构和内容确认。宿主区分方法错误、请求解析错误和正常未找到。

#### 证据与依据

**依据 1 · 源码核查**：[src/locator.ts:171-207](https://github.com/bill9109/dsh-drag-and-drop/blob/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db/src/locator.ts#L171-L207)

目录及文件逐阶段分支。

<details>
<summary>查看原文（37行）</summary>

```text
    if (request.phase === 'metadata') {
      const candidates = await metadataCandidates(request.file, request)
      if (candidates.length === 0) return { status: 'not-found' }
      if (candidates.length === 1) return { status: 'found', path: candidates[0].path }
      return { status: 'directory-structure-required', candidates: candidates.map(candidate => candidate.path) }
    }
    if (request.phase === 'directory-structure') return locateDirectoryStructure(request)
    if (request.phase !== 'directory-content' || request.candidates === undefined || request.directorySamples === undefined) {
      return { status: 'error', message: 'invalid directory phase' }
    }
    const expected = directoryContentDigest(request.directorySamples)
    const paths = request.directorySamples.map(sample => sample.path)
    const matched: string[] = []
    for (const path of request.candidates.slice(0, MAX_CANDIDATES)) {
      try { if (await nodeDirectoryContentDigest(path, paths) === expected) matched.push(path) } catch { /* Ignore unreadable directories. */ }
    }
    if (matched.length === 0) return { status: 'not-found' }
    if (matched.length === 1) return { status: 'found', path: matched[0] }
    return { status: 'choose', candidates: matched }
  }

  if (!Number.isSafeInteger(request.file.size) || request.file.size < 0) return { status: 'error', message: 'invalid dropped-file metadata' }
  if (request.phase === 'metadata') {
    const candidates = await metadataCandidates(request.file, request)
    if (candidates.length === 0) return { status: 'not-found' }
    if (candidates.length === 1) return { status: 'found', path: candidates[0].path }
    return { status: 'sample-required', candidates: candidates.map(candidate => candidate.path) }
  }
  if ((request.phase !== 'sample' && request.phase !== 'full') || request.digest === undefined || request.candidates === undefined) {
    return { status: 'error', message: 'digest phase requires candidates and digest' }
  }
  const matched = await matchingFileDigest(request.candidates, request.digest, request.phase, request.file)
  if (matched.length === 0) return { status: 'not-found' }
  if (matched.length === 1) return { status: 'found', path: matched[0] }
  if (request.phase === 'sample' && request.file.size <= SMALL_FILE_BYTES) return { status: 'choose', candidates: matched }
  if (request.phase === 'sample') return { status: 'full-required', candidates: matched }
  return { status: 'choose', candidates: matched }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:31-47](https://github.com/bill9109/dsh-drag-and-drop/blob/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db/src/index.ts#L31-L47)

请求及错误回执。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context): void {
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: FILE_DROP_ROUTE,
    handler: async (req, res) => {
      if (req.method !== 'POST') {
        sendJson(res, 405, { status: 'error', message: 'method not allowed' })
        return
      }
      try {
        sendJson(res, 200, await locate(await readJson(req)))
      } catch (error) {
        const message = error instanceof Error ? error.message : String(error)
        sendJson(res, 400, { status: 'error', message })
      }
    },
  }), 'file-drop: locator route')
```

</details>

#### 缺口

- 搜索范围、隐私及大文件性能未测
  **影响**：同名/内容相近时需人工核选择
  **进一步探讨**：对照不足、多个和不同项目的普通文件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证退出与正确率？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

临时 Profile 拖一普通文件、一对同名文件和一空目录，记录实际路径和是否出现选择。撤载后核全局监听清理，回手工拷贝。结果无法定位原文件或范围过宽时暂停。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:701-712](https://github.com/bill9109/dsh-drag-and-drop/blob/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db/lib/client.js#L701-L712)

监听和卸载。

<details>
<summary>查看原文（12行）</summary>

```text
			window.addEventListener("dragover", onDragOver);
			window.addEventListener("dragleave", onDragLeave);
			window.addEventListener("drop", onDrop);
			ctx.effect(() => () => {
				window.removeEventListener("dragenter", onDragEnter);
				window.removeEventListener("dragover", onDragOver);
				window.removeEventListener("dragleave", onDragLeave);
				window.removeEventListener("drop", onDrop);
				overlay.dispose();
				toast.dispose();
				suppressToast.dispose();
			}, "file-drop: global drag listeners");
```

</details>

**依据 2 · 源码核查**：[src/locator.ts:194-207](https://github.com/bill9109/dsh-drag-and-drop/blob/6119a2cbe3cc4267b9d0ef56df54e0c416f7a3db/src/locator.ts#L194-L207)

同名选择边界。

<details>
<summary>查看原文（14行）</summary>

```text
    const candidates = await metadataCandidates(request.file, request)
    if (candidates.length === 0) return { status: 'not-found' }
    if (candidates.length === 1) return { status: 'found', path: candidates[0].path }
    return { status: 'sample-required', candidates: candidates.map(candidate => candidate.path) }
  }
  if ((request.phase !== 'sample' && request.phase !== 'full') || request.digest === undefined || request.candidates === undefined) {
    return { status: 'error', message: 'digest phase requires candidates and digest' }
  }
  const matched = await matchingFileDigest(request.candidates, request.digest, request.phase, request.file)
  if (matched.length === 0) return { status: 'not-found' }
  if (matched.length === 1) return { status: 'found', path: matched[0] }
  if (request.phase === 'sample' && request.file.size <= SMALL_FILE_BYTES) return { status: 'choose', candidates: matched }
  if (request.phase === 'sample') return { status: 'full-required', candidates: matched }
  return { status: 'choose', candidates: matched }
```

</details>

#### 缺口

- 热重载和多工作区未执行
  **影响**：重复监听可能重复填入
  **进一步探讨**：比较启停后单次动作及确认路径

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
