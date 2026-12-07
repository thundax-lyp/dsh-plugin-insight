# 鲸鱼娘预设记忆

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[4b3b744](https://github.com/wxzjss/dsh-whale-loli/tree/4b3b7449e2b449b4877192725391f0d734c59ef4)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wxzjss/dsh-whale-loli) [![npm 30d 4,495](https://img.shields.io/static/v1?label=npm+30d&message=4%2C495&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-loli) [![最新发布 2026-10-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-loli)
<!-- END META -->

> **功能**：为 DSH 提供可分离的对话预设，并用本地文件保存固定记忆、滚动摘要及归档索引。

> **亮点**：[Q01](#research-q01) 预设与会话记忆之间有独立命名和滚动。

> **主要限制**：[Q02](#research-q02) 跨文件写入和模型是否正确采用需要实际观察。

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
  - [Q01 · 每个预设怎样对应自己的记忆？](#detail-section-11)
  - [Q02 · 滚动摘要写满后怎么确认原记录仍在？](#detail-section-12)
  - [Q03 · 文件写入和提示生效为什么需要分开检查？](#detail-section-13)
  - [Q04 · 怎样决定是否保留多个预设？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要分别保留多套对话偏好的 DSH 使用者。

手工保存并选择几份不同的上下文说明。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 记忆读取 | 把选择文件注入 | 核对模型范围 |
| 归档 | 保持超窗摘要 | 检查两份落盘 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 和本地权限 | 必要 | 加载记忆通道 | 人工记录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 切换 | 用户使用两个合成预设 | 只看到各自标记 |
| 验收 | 重复读并比较归档 | 缺项则保留副本 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 现有宿主 | 准备测试标记 | 未测 |
| 持续 | 本地存储和模型 | 人工核对和备份 | 未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 续接 | 独立配置与文件 | 真实隔离 |

> **思考**：[Q02](#research-q02) 跨文件写入和模型是否正确采用需要实际观察。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 预设与会话记忆之间有独立命名和滚动。

[Q02](#research-q02) 先写归档后写原文件，需要关注部分失败。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 跨文件写入和模型是否正确采用需要实际观察。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用两套非敏感预设检查反复读取及滚动。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持预设隔离配置和滚动。未运行宿主。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/memory.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 v0.9.18 的 DSH 预设和本地记忆行为。人设内容及模型内部过程不作运行验证。
- 下一步：对照预设、真实文件和会话输出。

**分析版本**

- **仓库**：[wxzjss/dsh-whale-loli](https://github.com/wxzjss/dsh-whale-loli)
- **版本号**：0.9.18（[固定提交 4b3b744](https://github.com/wxzjss/dsh-whale-loli/tree/4b3b7449e2b449b4877192725391f0d734c59ef4)）
- **版本日期**：2026-10-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证保存每条摘要的预设归属是否减少误用。

对照预设、真实文件和会话输出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 27 | 3766 | 2923 | 482 | — |
| .md | source | 6 | 926 | — | — | 14205 |
| .js | source | 4 | 1170 | 723 | 331 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/wxzjss/dsh-whale-loli/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/wxzjss/dsh-whale-loli/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)

暂未获取：近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在不同日常对话模板之间切换时，怎样验证记忆不会取错文件，并在滚动后还能回看记录？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 每个预设怎样对应自己的记忆？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

补丁中的各实例使用不同文件、提示变量和工具名，apply 读取配置以确定文件。相较把日常偏好贴进一条共享主提示，可分别使用多套上下文。配置的命名不同仍要与实际选择的预设核对，不能认为独立文件就是访问控制。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:114-124](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/cordis.patch.yml#L114-L124)

第一套的文件与变量。

<details>
<summary>查看原文（11行）</summary>

```text
          # 所以记忆必须走 variable 通道；variableName 也要每预设不同，否则同 scope 注册冲突。
          - id: whale-memory
            name: 'dsh-whale-loli'
            config:
              row: memory
              file: whale-loli.md
              variableName: whale_memory
              toolName: whale_memory_add
              maxChars: 16000
              turnLimit: 80
              detailLimit: 5
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:343-353](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/cordis.patch.yml#L343-L353)

第二套独立文件配置。

<details>
<summary>查看原文（11行）</summary>

```text
          # 所以记忆必须走 variable 通道；variableName 也要每预设不同，否则同 scope 注册冲突。
          - id: whale-memory
            name: 'dsh-whale-loli'
            config:
              row: memory
              file: whale-loli-v2-live.md
              variableName: whale_memory_v2
              toolName: whale_memory_v2_add
              maxChars: 16000
              turnLimit: 80
              detailLimit: 5
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:515-525](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/cordis.patch.yml#L515-L525)

第三套独立文件配置。

<details>
<summary>查看原文（11行）</summary>

```text
          # 所以记忆必须走 variable 通道；variableName 也要每预设不同，否则同 scope 注册冲突。
          - id: whale-memory
            name: 'dsh-whale-loli'
            config:
              row: memory
              file: whale-loli-v3-naughty.md
              variableName: whale_memory_v3
              toolName: whale_memory_v3_add
              maxChars: 16000
              turnLimit: 80
              detailLimit: 5
```

</details>

**依据 4 · 源码核查**：[src/memory.js:544-552](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/src/memory.js#L544-L552)

读取实际配置。

```text
export function apply(ctx, config = {}) {
  if (config.disabled === true) return;

  const file = typeof config.file === 'string' && config.file ? config.file : DEFAULT_MEMORY_FILE;
  const maxChars = typeof config.maxChars === 'number' ? config.maxChars : MEMORY_MAX_CHARS;
  const turnLimit = typeof config.turnLimit === 'number' ? config.turnLimit : DEFAULT_TURN_LIMIT;
  const detailLimit = typeof config.detailLimit === 'number' ? config.detailLimit : DEFAULT_DETAIL_LIMIT;
  const variableName =
    typeof config.variableName === 'string' && config.variableName ? config.variableName : DEFAULT_VARIABLE;
```

#### 缺口

- 未加载真实 DSH 预设。
  **影响**：不能证明不同工具在所有场景完全隔离。
  **进一步探讨**：用各自的合成标记分别核对。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 滚动摘要写满后怎么确认原记录仍在？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

写入先读当前内容和序号，超出滚动限制的条目先写进档案，再写含档案索引的新文件。近期详细段保留固定数量。两次写入并非一个事务，发生掉电或并发可能出现重复、遗漏或不匹配，需要从原文件和档案分别查。

#### 证据与依据

**依据 1 · 源码核查**：[src/memory.js:440-477](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/src/memory.js#L440-L477)

读旧状态、写过期档案、覆盖主文件。

<details>
<summary>查看原文（38行）</summary>

```text
export function appendRolling(file = DEFAULT_MEMORY_FILE, summary, options = {}) {
  const turnLimit = typeof options.turnLimit === 'number' ? options.turnLimit : DEFAULT_TURN_LIMIT;
  const detailLimit = typeof options.detailLimit === 'number' ? options.detailLimit : DEFAULT_DETAIL_LIMIT;
  const p = memoryPath(file);
  ensureMemoryFile(file, turnLimit);

  const { fixed, roll, detail, archive } = parseMemory(readFileSync(p, 'utf8'));
  const id = nextTurnId(file);
  const stamp = options.time ?? new Date().toISOString().slice(0, 16).replace('T', ' ');
  const line = `- ${id} [${stamp}] 摘要：${String(summary).trim()}`;

  const nextRoll = [...roll, { id, num: Number(id.slice(1)), text: line }];
  const overflow = nextRoll.length > turnLimit ? nextRoll.slice(0, nextRoll.length - turnLimit) : [];
  const keptRoll = nextRoll.slice(-turnLimit);

  const indexLine = archiveOverflow(file, overflow, options.date);
  const nextArchive = indexLine ? [...archive, indexLine] : archive;

  const nextDetail = [
    ...String(detail ?? '')
      .split('\n')
      .filter((l) => l.trim() !== ''),
    line,
  ].slice(-detailLimit);

  writeFileSync(
    p,
    renderMemory(file, {
      fixed,
      roll: keptRoll,
      detail: nextDetail,
      archive: nextArchive,
      turnLimit,
      detailLimit,
    }),
    'utf8',
  );
  return { id, path: p, archived: overflow.length };
```

</details>

#### 缺口

- 无并发和中断测试。
  **影响**：无法承诺无损。
  **进一步探讨**：以小窗口和合成文本核对滚动及备份。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 文件写入和提示生效为什么需要分开检查？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

每步变量可读取最新磁盘内容，读取异常会返回提示。配置将变量放进系统提示，文件落盘不表示模型采用了对应条目，也不等于私密数据只留本机。采用者需要核对宿主和实际模型范围；模板风格由模型表现决定。

#### 证据与依据

**依据 1 · 源码核查**：[src/memory.js:554-577](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/src/memory.js#L554-L577)

每步读取与异常说明。

<details>
<summary>查看原文（24行）</summary>

```text
  /**
   * 每次都重新读盘：改完文件下一个模型步就生效，不用重载宿主。
   *
   * 注意两点：
   * 1. 必须返回**字符串** —— 变量值为空串时 interpolate 只是替换成空，不会报错。
   * 2. **文件空（或不存在）时也要给出绝对路径**。否则新预设开局记忆是空骨架，
   *    agent 拿到的是一段空白，连该往哪个文件写都不知道（只能靠猜 ~/.dsh/…）。
   *    所以空文件回一段带路径的提示，注入标记也照样出现，便于审计。
   */
  const read = () => {
    const path = memoryPath(file);
    try {
      const { text } = composeMemory(file, { maxChars, turnLimit, detailLimit });
      if (!text) {
        return [
          `【鲸鱼记忆 · ${file}】`,
          `文件：${path}`,
          '（现在还是空的 —— 想到什么就直接写进这个文件；只写这一个，别动别的预设的记忆。）',
        ].join('\n');
      }
      return `【鲸鱼记忆 · ${file}】\n文件：${path}\n\n${text}`;
    } catch (err) {
      // 读失败也要让 agent 知道路径，而不是默默变成空串
      return [`【鲸鱼记忆 · ${file}】`, `文件：${path}`, `（这次没读出来：${String(err?.message ?? err)}）`].join('\n');
```

</details>

**依据 2 · 源码核查**：[src/memory.js:581-596](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/src/memory.js#L581-L596)

提示变量实际挂载。

<details>
<summary>查看原文（16行）</summary>

```text
  // 主通道：变量。人设 prefix 里写 {{variableName}}，随 complete section 一起进提示。
  // 容错：少了 systemPrompt 服务时不能让整个预设被判 invalid（那会让四个预设全挂），
  // 只在控制台留一句警告，写入工具照常注册。
  ctx.effect(() => {
    const prompt = ctx.systemPrompt;
    if (typeof prompt?.variable !== 'function') {
      console.warn(`[whale-memory] 当前作用域没有 systemPrompt.variable，记忆 ${file} 这一轮不会自动注入`);
      return () => {};
    }
    return prompt.variable(variableName, read);
  }, `whale-memory.variable(${variableName})`);

  /**
   * 写通道：把记忆注册成一个真工具，让 agent 自己往里加条目。
   *
   * 为什么需要它：变量通道只是「读」，agent 手里没有笔。人设里写着「每一轮都要往
```

</details>

#### 缺口

- 未检查内容在真实会话中出现。
  **影响**：不能证明隐私与模型遵从。
  **进一步探讨**：用不含敏感内容的记录试读并确认保留范围。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样决定是否保留多个预设？

**研究主题**：采用判断、新假设与验证

#### 完整回答

让两个合成预设分别记住独立偏好，重启后测试回忆及超出窗口前后的原文件。对照人工注释后若混入或漏记，退回分开的普通文本。可验证给每条摘要可审的预设来源，是否减少误记归因。

#### 证据与依据

**依据 1 · 源码核查**：[src/memory.js:440-477](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/src/memory.js#L440-L477)

滚动和档案对照路径。

<details>
<summary>查看原文（38行）</summary>

```text
export function appendRolling(file = DEFAULT_MEMORY_FILE, summary, options = {}) {
  const turnLimit = typeof options.turnLimit === 'number' ? options.turnLimit : DEFAULT_TURN_LIMIT;
  const detailLimit = typeof options.detailLimit === 'number' ? options.detailLimit : DEFAULT_DETAIL_LIMIT;
  const p = memoryPath(file);
  ensureMemoryFile(file, turnLimit);

  const { fixed, roll, detail, archive } = parseMemory(readFileSync(p, 'utf8'));
  const id = nextTurnId(file);
  const stamp = options.time ?? new Date().toISOString().slice(0, 16).replace('T', ' ');
  const line = `- ${id} [${stamp}] 摘要：${String(summary).trim()}`;

  const nextRoll = [...roll, { id, num: Number(id.slice(1)), text: line }];
  const overflow = nextRoll.length > turnLimit ? nextRoll.slice(0, nextRoll.length - turnLimit) : [];
  const keptRoll = nextRoll.slice(-turnLimit);

  const indexLine = archiveOverflow(file, overflow, options.date);
  const nextArchive = indexLine ? [...archive, indexLine] : archive;

  const nextDetail = [
    ...String(detail ?? '')
      .split('\n')
      .filter((l) => l.trim() !== ''),
    line,
  ].slice(-detailLimit);

  writeFileSync(
    p,
    renderMemory(file, {
      fixed,
      roll: keptRoll,
      detail: nextDetail,
      archive: nextArchive,
      turnLimit,
      detailLimit,
    }),
    'utf8',
  );
  return { id, path: p, archived: overflow.length };
```

</details>

**依据 2 · 源码核查**：[src/memory.js:563-577](https://github.com/wxzjss/dsh-whale-loli/blob/4b3b7449e2b449b4877192725391f0d734c59ef4/src/memory.js#L563-L577)

其文件名可复查。

<details>
<summary>查看原文（15行）</summary>

```text
  const read = () => {
    const path = memoryPath(file);
    try {
      const { text } = composeMemory(file, { maxChars, turnLimit, detailLimit });
      if (!text) {
        return [
          `【鲸鱼记忆 · ${file}】`,
          `文件：${path}`,
          '（现在还是空的 —— 想到什么就直接写进这个文件；只写这一个，别动别的预设的记忆。）',
        ].join('\n');
      }
      return `【鲸鱼记忆 · ${file}】\n文件：${path}\n\n${text}`;
    } catch (err) {
      // 读失败也要让 agent 知道路径，而不是默默变成空串
      return [`【鲸鱼记忆 · ${file}】`, `文件：${path}`, `（这次没读出来：${String(err?.message ?? err)}）`].join('\n');
```

</details>

#### 缺口

- 未测错误记忆比例。
  **影响**：建议限于个人的小规模试验。
  **进一步探讨**：逐条比对真值和实际文件。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
