# 卓尔主题

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[c41b796](https://github.com/zuoyunlai/dsh-zhuoer-theme/tree/c41b796497a52c40bf9fbd4eb6617107909fcd90)

<!-- BEGIN META -->
[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zuoyunlai/dsh-zhuoer-theme) [![npm 30d 6,316](https://img.shields.io/static/v1?label=npm+30d&message=6%2C316&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zhuoer-theme) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zhuoer-theme)
<!-- END META -->

> **功能**：为 DSH 网页切换配色，支持宿主偏好镜像和可选模型生成。

> **亮点**：客户端接替旧样式，并把偏好读取与页面清理分开。[Q01](#research-q01)

> **主要限制**：镜像超限会被拒绝，模型生成还会发送提示词。[Q02](#research-q02)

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
  - [Q01 · 怎样切换与撤下主题？](#detail-section-11)
  - [Q02 · 偏好和生成请求各去哪里？](#detail-section-12)
  - [Q03 · 如何验证跨端可读性？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在不同窗口保持工作台配色的用户。[Q01](#research-q01)

逐端调整容易遗漏设置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 换色 | 应用样式 | 依赖主题接口 |
| 生成 | 模型拟定配色 | 需模型路由 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 网页宿主 | 必需 | 应用主题 | 无入口 |
| 模型 | 仅生成需要 | 拟定方案 | 使用预设 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 记录原色 | 保留偏好 |
| 应用 | 两端重开 | 核对可读性 |
| 恢复 | 选回原色 | 复核镜像 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本机存储 | 调色 | 时长未知 |
| 持续使用 | 可选模型费用 | 复查同步 | 按路由变化 |
| 失败恢复 | 偏好副本 | 逐端恢复 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 切换 | 新旧层交接 | 视觉质量 |
| 镜像 | 限制大小 | 跨端一致性 |

> **思考**：镜像超限会被拒绝，模型生成还会发送提示词。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：客户端接替旧样式，并把偏好读取与页面清理分开。[Q01](#research-q01)

缺少镜像与同步超限分开响应。

<a id="detail-section-5"></a>

### 1.4 主要限制

镜像超限会被拒绝，模型生成还会发送提示词。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先比对两端同一段文字。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、client.js、index.js、theme-gen.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：逐端记录重开后读错和重复调色次数。

**分析版本**

- **仓库**：[zuoyunlai/dsh-zhuoer-theme](https://github.com/zuoyunlai/dsh-zhuoer-theme)
- **版本号**：0.7.30（[固定提交 c41b796](https://github.com/zuoyunlai/dsh-zhuoer-theme/tree/c41b796497a52c40bf9fbd4eb6617107909fcd90)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

显示同步结果或能减少跨端反复调整。[Q03](#research-q03)

逐端记录重开后读错和重复调色次数。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 39 | 13154 | — | — | 248650 |
| .mjs | source | 151 | 25430 | 20137 | 3960 | — |
| .js | source | 27 | 29168 | 22688 | 4491 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zuoyunlai/dsh-zhuoer-theme/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/zuoyunlai/dsh-zhuoer-theme/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/zuoyunlai/dsh-zhuoer-theme/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：网页换色后哪些内容会保留或送往模型？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样切换与撤下主题？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

用户切换工作台配色时，补丁给出默认主题，客户端在主题与设置接口上工作。它读取偏好，应用新一层样式后再释放上一层，启动时也会尝试拉取偏好镜像。退出时清理样式、尺寸提示和快速切换入口。跨窗口是否同色还取决于各端读到的偏好。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:2-6](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/cordis.patch.yml#L2-L6)

默认主题。

```text
- insert:
    - id: dsh-zhuoer-theme
      name: 'dsh-zhuoer-theme'
      config:
        theme: zhuoer
```

**依据 2 · 源码核查**：[package.json:118-129](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/package.json#L118-L129)

网页接口。

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "manifestVersion": 1,
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-ui-theme",
        "@deepseek-ai/dsh-client-ui-settings"
      ]
```

</details>

**依据 3 · 源码核查**：[client.js:13405-13421](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/client.js#L13405-L13421)

应用顺序与拉取。

<details>
<summary>查看原文（17行）</summary>

```text
        let disposeLayer = function () {};
        const apply = function () {
          const pref = readPref();
          const prev = disposeLayer;





          disposeLayer = applyTokens(theme, pref);
          try { prev(); } catch (e) {              }
        };
        ctx.effect(function () {
          apply();


          try { zrPullPrefMirror(); } catch (e) {              }
```

</details>

**依据 4 · 源码核查**：[client.js:13499-13502](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/client.js#L13499-L13502)

清理入口。

```text
            try { disposeLayer(); } catch (e) {              }
            try { disposeResizeHint(); } catch (e) {              }
            try { disposeQuickPick(); } catch (e) {              }
            try { disposeLiveState(); } catch (e) {              }
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 偏好和生成请求各去哪里？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主用偏好文件保存镜像，缺失时返回空响应，超过 512 KiB 或对象无效时不会覆盖原文件。关闭样式也不能推断镜像已删除。另选生成主题时，提示词经宿主传给模型，超时和其他错误分别返回；若只想换色，可使用现成主题，避免产生这类模型请求。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:850-867](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/index.js#L850-L867)

上限和读取。

<details>
<summary>查看原文（18行）</summary>

```text
        const PREF_MAX_BYTES = 512 * 1024;
        register({
          kind: 'exact',
          path: '/dsh-zhuoer-theme/api/pref',
          handler: (req, res) => {
            if (!isOwnClient(req)) return rejectForeign(res);
            const file = path.join(dir(), 'pref.json');
            try {
              if (String(req.method || 'GET').toUpperCase() === 'GET') {
                let buf = null;
                try { buf = fs.readFileSync(file); } catch (e) { buf = null; }
                // 没有镜像时回 204：这是「还没有」，不是错误，客户端继续用本地。
                if (!buf) { sendEmpty(res, 204); return; }
                res.writeHead(200, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' });
                res.end(buf);
                return;
              }
              if (String(req.method || 'GET').toUpperCase() === 'DELETE') {
```

</details>

**依据 2 · 源码核查**：[index.js:882-898](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/index.js#L882-L898)

拒绝与写入。

<details>
<summary>查看原文（17行）</summary>

```text
              req.on('end', () => {
                const got = collector.result();
                // 超限与「坏体」分开报（2026-12-02）：原来两种都回 400，客户端分不清
                // 「偏大没同步」和「写坏了」，只能一起静默。413 让客户端能给出正确的说明。
                if (got.truncated) {
                  sendJson(res, 413, { error: 'too-big', limit: PREF_MAX_BYTES });
                  return;
                }
                let parsed = null;
                try { parsed = JSON.parse(got.body); } catch (e) { parsed = null; }
                // 只收普通对象：数组/null 是客户端写坏了，不该覆盖磁盘上那份好的。
                if (!parsed || typeof parsed !== 'object' || Array.isArray(parsed)) {
                  sendJson(res, 400, { error: 'bad-body' });
                  return;
                }
                try {
                  const wrote = writeJsonAtomic('pref.json', parsed);
```

</details>

**依据 3 · 源码核查**：[index.js:1038-1047](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/index.js#L1038-L1047)

生成异常。

<details>
<summary>查看原文（10行）</summary>

```text
            let built = null;
            try {
              built = await generateThemeSpec(ctx, prompt, { provider: payload.provider, model: payload.model });
              text = built.text || '';
              finish = built.finish || null;
            } catch (e) {
              const code = String((e && e.code) || 'gen-failed');
              // 硬超时回 504（网关语义），其余失败仍是 502。
              send(code === 'timeout' ? 504 : 502, { error: code, message: String((e && e.message) || e).slice(0, 300) });
              return;
```

</details>

**依据 4 · 源码核查**：[theme-gen.js:221-231](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/theme-gen.js#L221-L231)

提示词和路由。

<details>
<summary>查看原文（11行）</summary>

```text
export async function generateThemeSpec(ctx, prompt, opts) {
  const { provider, model } = opts || {};
  const text = String(prompt == null ? '' : prompt).trim().slice(0, 4000);
  if (!text) throw new Error('empty-prompt');
  let llm = null;
  try { llm = typeof ctx.get === 'function' ? ctx.get('llm') : null; } catch (e) { llm = null; }
  if (!llm || typeof llm.stream !== 'function') throw new Error('llm-unavailable');

  const route = {};
  if (typeof provider === 'string' && provider.trim()) route.provider = provider.trim();
  if (typeof model === 'string' && model.trim()) route.model = model.trim();
```

</details>

**依据 5 · 源码核查**：[theme-gen.js:244-253](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/theme-gen.js#L244-L253)

模型输入。

<details>
<summary>查看原文（10行）</summary>

```text
    }, budget);
  });
  const consume = async (r) => {
    const stream = llm.stream({
      ...r,
      system: THEME_SYSTEM_PROMPT,
      messages: [{ role: 'user', content: [{ type: 'text', text }] }],
      maxTokens: 1500,
      temperature: 0.7,
      signal: ac ? ac.signal : undefined,
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验证跨端可读性？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先记录原配色，在两个连接同一宿主的窗口里试换预设并重开，对照代码、链接和选中文字。将同步结果与当前配色并列，观察能否减少重复调整；若可读性下降或两端不一致，恢复原偏好并分别核实。选用生成时再计模型用量。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:13414-13421](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/client.js#L13414-L13421)

应用与拉取分开。

```text
          disposeLayer = applyTokens(theme, pref);
          try { prev(); } catch (e) {              }
        };
        ctx.effect(function () {
          apply();


          try { zrPullPrefMirror(); } catch (e) {              }
```

**依据 2 · 源码核查**：[index.js:886-889](https://github.com/zuoyunlai/dsh-zhuoer-theme/blob/c41b796497a52c40bf9fbd4eb6617107909fcd90/index.js#L886-L889)

超限拒绝。

```text
                if (got.truncated) {
                  sendJson(res, 413, { error: 'too-big', limit: PREF_MAX_BYTES });
                  return;
                }
```

#### 缺口

- 未做跨端视觉测试。
  **影响**：无法保证对比度及同步。
  **进一步探讨**：逐端记录重开后读错和重复调色次数。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
