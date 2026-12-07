# DSH Preset Workshop

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e912f88](https://github.com/Zai-G/dsh-preset-workshop/tree/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Zai-G/dsh-preset-workshop) [![npm 30d 2,835](https://img.shields.io/static/v1?label=npm+30d&message=2%2C835&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-workshop) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-preset-workshop)
<!-- END META -->

> **功能**：在 DSH 创建、预览和迁移 Agent 预设，并为导入项匹配目标环境中的可用工具。

> **亮点**：[Q01](#research-q01) 归档重新匹配真实来源，提交失败有定义恢复。

> **主要限制**：[Q02](#research-q02) 回滚仍可能失败，目标工具与旧预设需独立确认。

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
  - [Q01 · 导入预设时目标环境需要重新对齐什么？](#detail-section-11)
  - [Q02 · 注册新预设后保存失败会留下什么？](#detail-section-12)
  - [Q03 · 迁移依赖与人工成本在哪里？](#detail-section-13)
  - [Q04 · 如何验收是否节省手工配置时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在两个 DSH 环境复用同一审稿配置的维护者。

从原配置逐项复制和手工核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 导入 | 对照目标工具 | 预览后独立确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与目标目录 | 必要 | 重新匹配工具 | 手工重建 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 试导入 | 核对目标工具 | 缺项则先保留旧版本 |
| 回读 | 验证真实对话 | 失败回滚或手工恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 两个配置 | 核对依赖和备份 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 迁移 | 来源匹配与回滚路径 | 真实配置保真 |

> **思考**：[Q02](#research-q02) 回滚仍可能失败，目标工具与旧预设需独立确认。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 归档重新匹配真实来源，提交失败有定义恢复。

[Q02](#research-q02) 存储和注册是两个恢复面。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 回滚仍可能失败，目标工具与旧预设需独立确认。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 挑一个小预设做双端对照。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持导入和恢复，未实测。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/service/index.ts、src/transfer/transfer.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 e912f88 的归档导入、工具匹配和预设提交。未运行插件或导入任何真实预设。
- 下一步：确认工具来源、预览内容和用户样例。

**分析版本**

- **仓库**：[Zai-G/dsh-preset-workshop](https://github.com/Zai-G/dsh-preset-workshop)
- **版本号**：0.4.0（[固定提交 e912f88](https://github.com/Zai-G/dsh-preset-workshop/tree/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6)）
- **版本日期**：2026-11-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较直接显示来源变化与缺项能否减少错误。

确认工具来源、预览内容和用户样例。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 765 | — | — | 16568 |
| .js | source | 24 | 5481 | 5401 | 73 | — |
| .ts | source | 15 | 2896 | 2798 | 56 | — |
| .mjs | source | 1 | 12 | 10 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Zai-G/dsh-preset-workshop/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Zai-G/dsh-preset-workshop/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Zai-G/dsh-preset-workshop/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：把一套用于审稿的 DSH 预设移到另一个宿主时，怎样检查实际工具、预览和失败恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 导入预设时目标环境需要重新对齐什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

归档写版本、预设描述并标记宿主提示来自目标环境。导入把工具名和目标可用实现重新比对，多个候选时尝试从说明识别，匹配失效可阻断选中的工具。不同于直接复制配置，导入计划可先看哪些是实际来源，但必须核对目标宿主最终选择。

#### 证据与依据

**依据 1 · 源码核查**：[src/transfer/transfer.ts:80-88](https://github.com/Zai-G/dsh-preset-workshop/blob/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6/src/transfer/transfer.ts#L80-L88)

归档携带版本和目标提示语义。

```text
export function writePresetArchive(presets: PortablePreset[]) {
  const bytes = strToU8(JSON.stringify({ format: ARCHIVE_MARKER, version: 2, hostPrompts: 'target-environment', presets }));
  if (bytes.length > ARCHIVE_LIMIT) fail('payload-too-large', 'Export exceeds 8 MiB');
  const zip = zipSync({ [MANIFEST]: bytes }, { level: 6 });
  let binary = ''; for (let start = 0; start < zip.length; start += 8192) binary += String.fromCharCode(...zip.subarray(start, start + 8192));
  return { format: 'zip', data: btoa(binary) };
}
export function readPresetArchive(data: string): PortablePreset[] {
  if (typeof data !== 'string' || data.length > Math.ceil(ARCHIVE_LIMIT * 4 / 3) + 4 || !/^[A-Za-z0-9+/]*={0,2}$/.test(data)) fail('invalid-import', 'Expected one ZIP file up to 8 MiB');
```

**依据 2 · 源码核查**：[src/transfer/transfer.ts:121-132](https://github.com/Zai-G/dsh-preset-workshop/blob/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6/src/transfer/transfer.ts#L121-L132)

依据目录重新匹配和检查选择。

<details>
<summary>查看原文（12行）</summary>

```text
export function importPlan(item: PortablePreset, catalog: TransferTool[], edit: ImportEdits = {}) {
  record(edit, 'import edits');
  const choices = item.tools.map(row => {
    const canonical = catalog.find(tool => tool.name === row.name && tool.kind !== 'mcp');
    const candidates = canonical ? [canonical, ...(canonical.alternates ?? [])].filter(tool => tool.available) : [];
    const matches = candidates.filter(tool => toolExcerpt(tool.schema?.function?.description) === row.description);
    const matched = matches.length === 1 ? matches[0] : matches.length === 0 && candidates.length === 1 ? candidates[0] : undefined;
    return { name: row.name, available: Boolean(matched), source: matched?.package ?? '', canonical: canonical?.package ?? '' };
  });
  for (const key of ['tools', 'skills'] as const) if (edit[key] !== undefined && (!Array.isArray(edit[key]) || edit[key].some(name => !item[key].some(row => row.name === name)) || new Set(edit[key]).size !== edit[key].length)) fail('invalid-import', `Invalid ${key} selection`);
  const selected = edit.tools ?? choices.filter(row => row.available).map(row => row.name);
  if (selected.some(name => !choices.find(row => row.name === name)?.available)) fail('tool-unavailable', 'An imported tool is unavailable in this environment');
```

</details>

#### 缺口

- 未导入两个实际宿主。
  **影响**：不能确认可用工具的行为等价。
  **进一步探讨**：用两套明确来源测试。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 注册新预设后保存失败会留下什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

提交中的变化先注册或更新对应预设并做预览，随后持久化状态。遇错误时尝试重新安装先前定义，恢复失败另留警告。成功后更新作用域并尝试刷新未使用的会话，不能据此认定进行中会话已经改变。

#### 证据与依据

**依据 1 · 源码核查**：[src/service/index.ts:677-702](https://github.com/Zai-G/dsh-preset-workshop/blob/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6/src/service/index.ts#L677-L702)

提交顺序、注册和存储恢复。

<details>
<summary>查看原文（26行）</summary>

```text
  async commitState(next, changed, snapshotWrites = []) {
    const before = structuredClone(this.store.state);
    const definitions = new Map(this.definitions);
    const composition = p => JSON.stringify({ name: p.name, description: p.description, prompt: p.prompt, skills: p.skills, mcp: p.mcp, mcpEnabled: p.mcpEnabled, packages: p.tools.packages, sources: p.tools.sources, overrides: p.tools.overrides });
    try {
      for (const preset of changed) {
        const previous = before.presets.find(p => p.id === preset.id);
        if (preset.enabled && (!previous || !this.registrations.has(preset.id) || composition(previous) !== composition(preset))) await this.register(preset);
        if (preset.enabled) await this.preview({ id: preset.id }, preset);
      }
      await this.store.save(next, false, snapshotWrites);
    } catch (error) {
      for (const preset of changed) {
        const previous = definitions.get(preset.id);
        if (this.definitions.get(preset.id) === previous) continue;
        try { await this.unregister(preset.id); if (previous) await this.installDefinition(previous); }
        catch (recovery) { this.warnings.push({ code: 'registration-recovery-failed', id: preset.id, detail: recovery.message }); }
      }
      if (error.recoveryError) this.warnings.push({ code: 'storage-recovery-failed', detail: error.recoveryError });
      throw error;
    }
    for (const preset of changed) {
      const source = this.scopes.get(this.currentScopes.get(preset.id));
      if (source) source.preset = structuredClone(preset);
    }
    await this.refreshBlankAgents(changed.map(p => p.id));
```

</details>

#### 缺口

- 未测试写盘失败和宿主重启。
  **影响**：不能承诺每个失败都是原子回退。
  **进一步探讨**：核对目标配置、宿主定义和现有会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 迁移依赖与人工成本在哪里？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

归档必须是规定版本及单一清单，文件大小受限；异常数据在预览前拒绝。宿主本地的工具与提示须另核对。操作者应确认 MCP、技能和预设可见配置，迁移时需要保留旧配置及权限判断。

#### 证据与依据

**依据 1 · 源码核查**：[src/transfer/transfer.ts:87-104](https://github.com/Zai-G/dsh-preset-workshop/blob/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6/src/transfer/transfer.ts#L87-L104)

归档输入和大小校验。

<details>
<summary>查看原文（18行）</summary>

```text
export function readPresetArchive(data: string): PortablePreset[] {
  if (typeof data !== 'string' || data.length > Math.ceil(ARCHIVE_LIMIT * 4 / 3) + 4 || !/^[A-Za-z0-9+/]*={0,2}$/.test(data)) fail('invalid-import', 'Expected one ZIP file up to 8 MiB');
  let document: { format: string; version: number; hostPrompts: string; presets: PortablePreset[] };
  try {
    const zip = Uint8Array.from(atob(data), c => c.charCodeAt(0));
    if (zip.length > ARCHIVE_LIMIT) throw Error('ZIP exceeds 8 MiB');
    let count = 0;
    const files = unzipSync(zip, { filter: file => {
      if (++count !== 1 || file.name !== MANIFEST || file.originalSize > ARCHIVE_LIMIT) throw Error('Expected one Preset Workshop manifest up to 8 MiB');
      return true;
    } });
    if (!files[MANIFEST] || files[MANIFEST].length > ARCHIVE_LIMIT) throw Error('Missing Preset Workshop manifest');
    document = JSON.parse(strFromU8(files[MANIFEST]), (key, value) => {
      if (['__proto__', 'prototype', 'constructor', '__jsExpr'].includes(key)) throw Error('Executable expressions and unsafe keys are not allowed');
      return value;
    });
  } catch (error) { fail('invalid-import', 'Invalid Preset Workshop ZIP: ' + error.message); }
  if (document?.format !== ARCHIVE_MARKER || document.version !== 2 || document.hostPrompts !== 'target-environment' || !Array.isArray(document.presets) || !document.presets.length) fail('invalid-import', 'ZIP is missing the dsh-preset-workshop marker or uses an unsupported format');
```

</details>

**依据 2 · 源码核查**：[src/service/index.ts:680-687](https://github.com/Zai-G/dsh-preset-workshop/blob/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6/src/service/index.ts#L680-L687)

实际注册后才保存。

```text
    const composition = p => JSON.stringify({ name: p.name, description: p.description, prompt: p.prompt, skills: p.skills, mcp: p.mcp, mcpEnabled: p.mcpEnabled, packages: p.tools.packages, sources: p.tools.sources, overrides: p.tools.overrides });
    try {
      for (const preset of changed) {
        const previous = before.presets.find(p => p.id === preset.id);
        if (preset.enabled && (!previous || !this.registrations.has(preset.id) || composition(previous) !== composition(preset))) await this.register(preset);
        if (preset.enabled) await this.preview({ id: preset.id }, preset);
      }
      await this.store.save(next, false, snapshotWrites);
```

#### 缺口

- 无实际兼容和长期升级耗时。
  **影响**：无法估算团队推广成本。
  **进一步探讨**：先测一个最小工具集并保留旧预设。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验收是否节省手工配置时间？

**研究主题**：采用判断、新假设与验证

#### 完整回答

对照手工重建同一审稿预设和导入版本，核查提示、匹配工具及一个正常任务。缺失或歧义时不替换旧配置。可验证显示来源变化与未匹配项，会不会降低同名工具被误用。

#### 证据与依据

**依据 1 · 源码核查**：[src/transfer/transfer.ts:123-149](https://github.com/Zai-G/dsh-preset-workshop/blob/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6/src/transfer/transfer.ts#L123-L149)

重新匹配工具及描述覆盖。

<details>
<summary>查看原文（27行）</summary>

```text
  const choices = item.tools.map(row => {
    const canonical = catalog.find(tool => tool.name === row.name && tool.kind !== 'mcp');
    const candidates = canonical ? [canonical, ...(canonical.alternates ?? [])].filter(tool => tool.available) : [];
    const matches = candidates.filter(tool => toolExcerpt(tool.schema?.function?.description) === row.description);
    const matched = matches.length === 1 ? matches[0] : matches.length === 0 && candidates.length === 1 ? candidates[0] : undefined;
    return { name: row.name, available: Boolean(matched), source: matched?.package ?? '', canonical: canonical?.package ?? '' };
  });
  for (const key of ['tools', 'skills'] as const) if (edit[key] !== undefined && (!Array.isArray(edit[key]) || edit[key].some(name => !item[key].some(row => row.name === name)) || new Set(edit[key]).size !== edit[key].length)) fail('invalid-import', `Invalid ${key} selection`);
  const selected = edit.tools ?? choices.filter(row => row.available).map(row => row.name);
  if (selected.some(name => !choices.find(row => row.name === name)?.available)) fail('tool-unavailable', 'An imported tool is unavailable in this environment');
  const prompt = structuredClone(item.prompt);
  if (edit.persona !== undefined) prompt.persona = edit.persona;
  if (edit.custom !== undefined) {
    record(edit.custom, 'custom sections');
    for (const [name, text] of Object.entries(edit.custom)) {
      if (!prompt.sections[name]?.custom || prompt.sections[name].role === 'user' || typeof text !== 'string') fail('invalid-import', 'Only custom System sections are editable during import');
      prompt.sections[name].text = text;
    }
  }
  const overrides = Object.fromEntries(item.tools.flatMap(row => {
    if (!selected.includes(row.name) || !row.override) return [];
    const { description, prompt, promptEnabled } = row.override, override: ToolOverride = {};
    if (description !== undefined) {
      const tool = catalog.find(candidate => candidate.name === row.name);
      const matched = tool && [tool, ...(tool.alternates ?? [])].find(candidate => candidate.package === choices.find(choice => choice.name === row.name)?.source);
      if (!matched?.schema) fail('tool-unavailable', `Cannot restore the schema override for ${row.name}`);
      override.schema = structuredClone(matched.schema);
```

</details>

**依据 2 · 源码核查**：[src/service/index.ts:688-696](https://github.com/Zai-G/dsh-preset-workshop/blob/e912f88f29e9f85c6054cd5fa55fa7bea925f0e6/src/service/index.ts#L688-L696)

恢复结果有单独异常。

```text
    } catch (error) {
      for (const preset of changed) {
        const previous = definitions.get(preset.id);
        if (this.definitions.get(preset.id) === previous) continue;
        try { await this.unregister(preset.id); if (previous) await this.installDefinition(previous); }
        catch (recovery) { this.warnings.push({ code: 'registration-recovery-failed', id: preset.id, detail: recovery.message }); }
      }
      if (error.recoveryError) this.warnings.push({ code: 'storage-recovery-failed', detail: error.recoveryError });
      throw error;
```

#### 缺口

- 无跨项目实际配置对照。
  **影响**：仅建议隔离试用。
  **进一步探讨**：用合成审稿任务及回执行验证。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
