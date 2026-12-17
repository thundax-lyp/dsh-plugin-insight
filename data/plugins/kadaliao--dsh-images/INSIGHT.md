# DSH Images

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[fa2720c](https://github.com/kadaliao/dsh-images/tree/fa2720c1a65ed0f53b1523115816e1444b747420)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kadaliao/dsh-images) [![npm 30d 8,100](https://img.shields.io/static/v1?label=npm+30d&message=8%2C100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kadaliao/dsh-images) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kadaliao/dsh-images)
<!-- END META -->

> **功能**：让对话调用图像服务修改参考图，并将结果写入图库和会话附件。

> **亮点**：编辑失败时保留错误，避免悄悄丢弃参考图重新生成。[Q01](#research-q01)

> **主要限制**：图库出现新图后，下一轮能否直接引用？[Q02](#research-q02)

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
  - [Q01 · 参考图如何参与改稿？](#detail-section-11)
  - [Q02 · 图库有图是否等于对话可见？](#detail-section-12)
  - [Q03 · 调用如何计价？](#detail-section-13)
  - [Q04 · 怎样验证减少搬运？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：创作者在同一会话连续修改获准素材。[Q01](#research-q01)

外部编辑后手动上传每版图片。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 图像改稿 | 使用参考图 | 服务须支持输入 |
| 会话附件 | 传回改稿 | 依赖附件保存成功 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 图像模型和授权服务 | 是 | 生成或编辑 | 请求不可用 |
| 附件服务 | 对话回传需要 | 次轮引用 | 可能仅保留本地文件 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选定服务并确认素材可外发 | 核准价格与编辑支持 |
| 改稿 | 用户引用样图发起修改 | 超时先查账单 |
| 复查 | 对比图库与对话引用 | 缺引用则手工回传 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 模型额度 | 确认输入协议 | 价格依服务 |
| 持续使用 | 图像请求和磁盘 | 逐版检查 | 估价有偏差 |
| 失败恢复 | 已生成文件 | 核查账单和附件 | 重试成本不定 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 参考图传递 | 按输入选择请求 | 细节保留程度 |
| 会话回传 | 条件附加图片 | 附件失败率 |

> **思考**：图库出现新图后，下一轮能否直接引用？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：编辑失败时保留错误，避免悄悄丢弃参考图重新生成。[Q01](#research-q01)

超时会报错，附件异常可继续保存文件。

<a id="detail-section-5"></a>

### 1.4 主要限制

图库出现新图后，下一轮能否直接引用？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用可公开样图验证二次引用并核算单张支出。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认请求与结果分支。

- 已检查：作者 README、包清单、源码路径 index.js、cordis.patch.yml、lib/pricing.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：参考图编辑和回传
- 下一步：未调用图像服务

**分析版本**

- **仓库**：[kadaliao/dsh-images](https://github.com/kadaliao/dsh-images)
- **版本号**：0.13.0（[固定提交 fa2720c](https://github.com/kadaliao/dsh-images/tree/fa2720c1a65ed0f53b1523115816e1444b747420)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

连续两轮的上传次数可以检验素材搬运是否减少。[Q04](#research-q04)

未调用图像服务

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 6809 | 6047 | 523 | — |
| .mjs | source | 7 | 2409 | 1788 | 489 | — |
| .md | source | 4 | 948 | — | — | 15257 |
| .mjs | test | 8 | 4096 | 3637 | 264 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/kadaliao/dsh-images/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/kadaliao/dsh-images/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)

暂未获取：近30天关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断对话内带参考图改稿是否能减少素材搬运。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 参考图如何参与改稿？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

创作者可引用会话附件作修改素材，工具根据输入和服务配置选择编辑表单或内嵌图片请求。编辑失败不会再次发起可能丢掉参考图的纯文字生成，相比外部制图再上传，更容易保持改稿意图。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:428-451](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L428-L451)

读取输入附件

<details>
<summary>查看原文（24行）</summary>

```text
 * The input images one call names, as bytes: an attachment id from the
 * conversation (`sha256:…`), the id of an image this tool made earlier, or a
 * file path (absolute, `~/…`, or relative to the session's directory). An
 * earlier GIF stands in as its sprite sheet.
 * @returns {{bytes: Uint8Array, mediaType: string, name: string}[]}
 */
export function resolveInputs(ctx, store, list, exec) {
  const asked = (Array.isArray(list) ? list : typeof list === 'string' && list.trim() !== '' ? [list] : []).map((v) => String(v ?? '').trim()).filter(Boolean);
  if (asked.length > MAX_INPUT_IMAGES) throw new Error(`at most ${MAX_INPUT_IMAGES} input images can be sent; ${asked.length} were given`);
  return asked.map((ref, i) => {
    let bytes;
    let name;
    const sha = /^(?:sha256:)?([a-f0-9]{64})$/i.exec(ref);
    const earlier = sha ? undefined : store.get(ref.replace(/\.[a-z0-9]+$/i, ''));
    if (sha) {
      const hash = sha[1].toLowerCase();
      let path;
      try {
        path = ctx.get('attachments')?.imageHostPath?.({ attachmentId: `sha256:${hash}` });
      } catch {
        path = undefined;
      }
      bytes = readInput(path || join(homeDir(), 'attachments', 'v1', 'objects', hash.slice(0, 2), hash), ref);
      name = `input-${i + 1}`;
```

</details>

**依据 2 · 源码核查**：[index.js:510-527](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L510-L527)

单次选择传输形式并处理超时

<details>
<summary>查看原文（18行）</summary>

```text
  // Input images go to the multipart edit, or inside the generation body. The request is
  // sent one way only: a failed edit repeated as a generation could come back as a picture
  // made without the input images.
  const transport = inputs.length > 0 ? editTransportOf(settings, target.baseURL) : 'none';
  // A multipart body sets its own content type, boundary included.
  const headers = { ...(transport === 'edits' ? {} : { 'content-type': 'application/json' }), ...target.headers };
  if (target.apiKey !== '') headers.authorization = `Bearer ${target.apiKey}`;
  const endpoint = transport === 'edits' ? editsEndpoint(target.baseURL) : imagesEndpoint(target.baseURL);
  const payload = transport === 'edits' ? buildEditForm(body, inputs) : JSON.stringify(transport === 'inline' ? buildInlineImageBody(body, inputs) : body);

  let res;
  try {
    res = await fetch(endpoint, { method: 'POST', headers, body: payload, signal });
  } catch (error) {
    if (exec?.signal?.aborted) throw new Error('the image request was cancelled');
    if (timer.aborted) throw new Error(`the provider did not answer within ${Math.round(settings.timeoutMs / 1000)}s`);
    throw new Error(`could not reach ${target.provider || target.baseURL}: ${error?.message ?? error}`);
  }
```

</details>

**依据 3 · 源码核查**：[index.js:938-942](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L938-L942)

宿主挂载工具

```text
  function mountTool() {
    if (disposeTool !== null || !runtime.enabled || typeof ctx.tools?.register !== 'function') return;
    const disposers = [ctx.tools.register(buildTool(ctx, runtime, store, keys, priceOf, catalog, library)), ctx.tools.register(buildRecipesTool(library, store))];
    disposeTool = () => {
      for (const dispose of disposers) if (typeof dispose === 'function') dispose();
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 图库有图是否等于对话可见？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

附件保存异常时清空引用，后续仍处理文件和元数据。只有存在图像引用才加入会话图片块。动画还要区分图库 GIF 和交给模型的帧表。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:565-589](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L565-L589)

附件保存可失败并另做动画

<details>
<summary>查看原文（25行）</summary>

```text
    // The attachment is what the model sees: the picture, or for a GIF its sprite
    // sheet (the Harness keeps attachments single-frame, so the sheet shows more).
    let ref;
    if (attachments?.saveImage) {
      try {
        ref = await attachments.saveImage({ data: drawn, mediaType: drawnType, name: `${id}${layout ? '-sheet' : ''}.${extensionOf(drawnType)}` });
      } catch {
        ref = undefined;
      }
    }
    let bytes = drawn;
    let mediaType = drawnType;
    let animation;
    let sheetFile;
    if (layout) {
      sheetFile = store.pathFor(`${id}-sheet`, extensionOf(drawnType));
      writeFileSync(sheetFile, drawn);
      let gif;
      try {
        gif = await sheetToGif(drawn, drawnType, layout, { delayMs });
      } catch (error) {
        throw new Error(`the sprite sheet was drawn (saved at ${sheetFile}) but could not be turned into a GIF: ${error?.message ?? error}`);
      }
      bytes = gif.bytes;
      mediaType = 'image/gif';
```

</details>

**依据 2 · 源码核查**：[index.js:595-614](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L595-L614)

引用按条件记录

<details>
<summary>查看原文（20行）</summary>

```text
    const item = {
      id,
      file,
      mediaType,
      bytes: bytes.length,
      width: (layout ? dims.width : ref?.width) || dims.width,
      height: (layout ? dims.height : ref?.height) || dims.height,
      ...(animation ? { animation, sheetFile } : {}),
      ...(inputs.length > 0 ? { inputs: inputs.length } : {}),
      prompt,
      ...(reply.revisedPrompt ? { revisedPrompt: reply.revisedPrompt } : {}),
      ...(recipe ? { recipe: { ref: recipe.ref, title: recipe.title } } : {}),
      model: target.model,
      provider: target.provider,
      size: body.size ?? 'auto',
      ...(body.quality ? { quality: body.quality } : {}),
      sessionId,
      createdAt: Date.now(),
      ...(ref ? { attachmentId: ref.attachmentId } : {}),
      ...(perImageCost ? { cost: perImageCost } : {}),
```

</details>

**依据 3 · 源码核查**：[index.js:697-702](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L697-L702)

有图片才加入结果块

```text
    : '';
  const blocks = [{ type: 'text', text: [head, ...lines].join('\n') + revised + unverified }];
  for (const img of images) {
    if (img.image) blocks.push({ type: 'image', attachment: img.image });
  }
  return blocks;
```

#### 缺口

- 无附件时后续改稿能否顺利引用未知
  **影响**：可能需手动重新上传
  **进一步探讨**：模拟附件不可用分别检查图库与次轮引用

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 调用如何计价？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

补丁默认模型为空，需选定支持所需输入形式的服务。估价依赖服务记录、模型族和目录信息，缓存与图文令牌分开计算，不能承诺与账单一致。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-10](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/cordis.patch.yml#L5-L10)

模型与路由默认值

```text
        enabled: true
        # The image model your provider serves, e.g. gpt-image-1. Required.
        model: ''
        # The provider route to send it to; empty means the session's own.
        provider: ''
        size: 1024x1024
```

**依据 2 · 源码核查**：[index.js:541-556](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L541-L556)

向估价器传入价格来源

<details>
<summary>查看原文（16行）</summary>

```text
  // The catalog is only asked for a model nothing closer can price.
  const catalogMatch =
    catalog && !knownFamily(familyOf(target.model)) && !providerPerImage(providerRecord)
      ? lookupCatalog(await catalog.ensure(CATALOG_WAIT_MS), target.model)
      : undefined;
  const cost = estimateCost({
    model: target.model,
    size: body.size ?? 'auto',
    quality: body.quality ?? '',
    n: replies.length,
    usage,
    providerRecord,
    catalog: catalogMatch,
    manual: settings.pricePerImage > 0 ? { amount: settings.pricePerImage, currency: settings.currency } : undefined,
  });
  const perImageCost = cost ? { amount: cost.perImage, currency: cost.currency, source: cost.source } : undefined;
```

</details>

**依据 3 · 源码核查**：[lib/pricing.mjs:81-96](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/lib/pricing.mjs#L81-L96)

令牌和缓存成本计算

<details>
<summary>查看原文（16行）</summary>

```text
export function costFromUsage(family, usage) {
  const prices = typeof family === 'string' ? TOKEN_PRICES[family] : family;
  if (!prices || !usage || typeof usage !== 'object') return undefined;
  const inDetails = usage.input_tokens_details ?? {};
  const outDetails = usage.output_tokens_details ?? {};
  // Without a breakdown, the input is the prompt: text.
  const textIn = num(inDetails.text_tokens) ?? num(usage.input_tokens) ?? 0;
  const cachedIn = num(inDetails.cached_tokens) ?? 0;
  const imageIn = num(inDetails.image_tokens) ?? 0;
  const outputTokens = num(usage.output_tokens) ?? 0;
  const textOut = num(outDetails.text_tokens) ?? 0;
  const imageOut = num(outDetails.image_tokens) ?? Math.max(0, outputTokens - textOut);
  if (textIn + imageIn + imageOut + textOut === 0) return undefined;
  const amount =
    (Math.max(0, textIn - cachedIn) * prices.textIn + cachedIn * prices.textCached + imageIn * prices.imageIn + imageOut * prices.imageOut + textOut * prices.textOut) / 1e6;
  return { amount, currency: 'USD', tokens: { textIn, imageIn, imageOut, textOut } };
```

</details>

#### 缺口

- 实际扣费和超时计费未知
  **影响**：重复请求可能增加开销
  **进一步探讨**：按相同尺寸质量核对服务账单

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证减少搬运？

**研究主题**：新假设与验证

#### 完整回答

固定参考图和两轮修改指令，分别通过外部工具回传和会话工具完成。若手动上传次数未下降或次轮未保留关键细节，不能认定省去搬运。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:600-613](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L600-L613)

记录输入数和改写提示

<details>
<summary>查看原文（14行）</summary>

```text
      width: (layout ? dims.width : ref?.width) || dims.width,
      height: (layout ? dims.height : ref?.height) || dims.height,
      ...(animation ? { animation, sheetFile } : {}),
      ...(inputs.length > 0 ? { inputs: inputs.length } : {}),
      prompt,
      ...(reply.revisedPrompt ? { revisedPrompt: reply.revisedPrompt } : {}),
      ...(recipe ? { recipe: { ref: recipe.ref, title: recipe.title } } : {}),
      model: target.model,
      provider: target.provider,
      size: body.size ?? 'auto',
      ...(body.quality ? { quality: body.quality } : {}),
      sessionId,
      createdAt: Date.now(),
      ...(ref ? { attachmentId: ref.attachmentId } : {}),
```

</details>

**依据 2 · 源码核查**：[index.js:697-702](https://github.com/kadaliao/dsh-images/blob/fa2720c1a65ed0f53b1523115816e1444b747420/index.js#L697-L702)

返回图片有前提

```text
    : '';
  const blocks = [{ type: 'text', text: [head, ...lines].join('\n') + revised + unverified }];
  for (const img of images) {
    if (img.image) blocks.push({ type: 'image', attachment: img.image });
  }
  return blocks;
```

#### 缺口

- 缺少连续改稿样本
  **影响**：无法判断复用成功率
  **进一步探讨**：逐轮记录人工上传及细节保留率

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
