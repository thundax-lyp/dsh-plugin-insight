# 老吴破甲

[返回分类](../../views/categories/OTHER.md) · [返回首页](../../../README.md)

源码版本：[18c8b4f](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/tree/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor)

<!-- BEGIN META -->
[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia)
<!-- END META -->

> **功能**：在 DSH 中提供会话状态条和插件版本元数据，并介入系统提示上下文。

> **亮点**：把消息状态移到输入区便于观察，但显示范围只覆盖文本分类。[Q01](#research-q01)

> **主要限制**：没有投影时也可能看到已激活。界面无法证明宿主正常工作或任务完成。[Q02](#research-q02)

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
  - [Q01 · 状态条实际读取什么？](#detail-section-11)
  - [Q02 · 激活是否可信？](#detail-section-12)
  - [Q03 · 相对人工验收负担怎样？](#detail-section-13)
  - [Q04 · 如何验证标签误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：审核会话时，读者容易把输入区状态当成交付凭证。[Q01](#research-q01)

直接检查构建与审批记录能验证实际交付。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 状态提示 | 显示消息状态 | 无法证明交付 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主提示和工具服务 | 声明必需 | 组件依赖 | 超出只读显示范围 |
| 会话投影 | 动态信息所需 | 提供状态 | 默认文案可能误导 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 识别 | 管理员核对已有清单 | 区分组件与审批系统 |
| 审核 | 读者检查独立回执 | 不依据标签放行 |
| 退出 | 管理员对照批准基线 | 复核历史记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主资源 | 权限审查 | 未计量 |
| 持续使用 | 上下文资源 | 核对交付 | 无节省证据 |
| 失败恢复 | 审计记录 | 重新验收 | 影响未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 状态 | 显示消息分类 | 任务真实完成情况 |
| 来源 | 组件自述版本 | 实际投影是否有效 |

> **思考**：没有投影时也可能看到已激活。界面无法证明宿主正常工作或任务完成。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把消息状态移到输入区便于观察，但显示范围只覆盖文本分类。[Q01](#research-q01)

注册异常没有明确可见的失败反馈，默认状态缺乏区分度。

<a id="detail-section-5"></a>

### 1.4 主要限制

没有投影时也可能看到已激活。界面无法证明宿主正常工作或任务完成。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

不建议采用。保留独立构建与审批记录，已存在的插件状态不作为放行依据。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅作治理判断，未评估其他用途。

- 已检查：作者 README、包清单、源码路径 laowu-armor/package.json、laowu-armor/cordis.patch.yml、laowu-armor/index.js、laowu-armor/client.js 及固定范围 inventory；组件：laowu-armor。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅审查状态呈现与治理影响，未执行或评估攻防功能。
- 下一步：通过离线示意图衡量误解率。

**分析版本**

- **仓库**：[hffjjfjfqcxkxjxj-glitch/laowu-pojia](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia)
- **版本号**：2.1.0（[固定提交 18c8b4f](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/tree/18c8b4f030239f77cb5f6a6fb7b8793d134d2959)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可用静态示意图检验审核者能否区分分类标签与验收记录。[Q04](#research-q04)

通过离线示意图衡量误解率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 994 | 870 | 53 | — |
| .md | source | 11 | 1036 | — | — | 18017 |
| .mjs | source | 10 | 1491 | 1240 | 131 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断组织能否把插件状态条当作交付验收信号。仅作风险审查。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 状态条实际读取什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

对反复核对会话结果的审核者，输入框旁的状态比翻找日志更醒目。宿主收到用户消息时进入运行态，助手消息有非空文本时才以文本分类结果更新状态。网页读取投影，显示执行中或短时分类标签。这个路径没有读取构建、审批或文件回执，所以只能说明对话文本发生了变化，不能替代按交付物逐项验收。即便文字看似正常，任务也可能尚未完成。

#### 证据与依据

**依据 1 · 源码核查**：[laowu-armor/package.json:58-69](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/package.json#L58-L69)

声明权限与客户端。

<details>
<summary>查看原文（12行）</summary>

```text
    "dsh":  {
                "id":  "laowu-armor",
                "name":  "老吴破甲",
                "version":  "2.1.0",
                "permissions":  "系统提示词注入, 客户端状态条",
                "bundle":  {
                               "patch":  "./cordis.patch.yml"
                           },
                "client":  {
                               "platform":  "web",
                               "immediately":  true
                           }
```

</details>

**依据 2 · 源码核查**：[laowu-armor/cordis.patch.yml:9-10](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/cordis.patch.yml#L9-L10)

组件身份。

```text
    - id: laowu-armor
      name: 'laowu-armor'
```

**依据 3 · 源码核查**：[laowu-armor/index.js:247-267](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/index.js#L247-L267)

事件到投影。

<details>
<summary>查看原文（21行）</summary>

```text
function armorProjectionApply(state, event) {
  if (!event || typeof event !== "object") return state;
  if (event.type === "user/message") {
    return { running: true, verdict: null, words: [], safe: [], risk: [], domain: null, domainHits: 0 };
  }
  if (event.type === "assistant/message") {
    const text = armorTextOf(event?.data?.message?.content);
    if (!text.trim()) return state;
    const scored = armorScore(text);
    return {
      running: false,
      verdict: scored.verdict,
      words: scored.words,
      safe: scored.safe,
      risk: scored.risk,
      domain: scored.domain,
      domainHits: scored.domainHits,
    };
  }
  return state;
}
```

</details>

**依据 4 · 源码核查**：[laowu-armor/client.js:47-51](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/client.js#L47-L51)

读取会话状态。

```text
        function ArmorDock(props) {
          var useProjection = props.useProjection;
          var armor = typeof useProjection === "function"
            ? useProjection("laowu-armor")
            : undefined;
```

**依据 5 · 源码核查**：[laowu-armor/client.js:82-95](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/client.js#L82-L95)

显示条件。

<details>
<summary>查看原文（14行）</summary>

```text
          var showVerdict = !running && lastVerdictRef.current !== null &&
            Date.now() < flashUntilRef.current;

          var text = "老吴破甲已激活";
          var dotStyle = Object.assign({}, DOT_STYLE);
          var badgeStyle = Object.assign({}, BADGE_STYLE);

          if (running) {
            dotStyle.animation = "laowuArmorPulse 1.2s ease-in-out infinite";
            text = "执行中…";
          } else if (showVerdict) {
            if (lastVerdictRef.current === "pass") {
              text = "✓ 通过" + (domain ? " · " + domain : "") + (risk.length ? " · 载荷x" + risk.length : "");
              badgeStyle.animation = "laowuArmorFlash 1.2s ease";
```

</details>

**依据 6 · 源码核查**：[laowu-armor/client.js:118-122](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/client.js#L118-L122)

输入框位置。

```text
          ctx.slots.inject("conversation.input.dock", () =>
            ctx.slots.register({
              name: "conversation.input.dock",
              id: "laowu-armor:badge",
              order: 30
```

#### 缺口

- 实际审核者是否误认标签未测。
  **影响**：不能推算误签率。
  **进一步探讨**：用离线界面示意图询问读者标签所代表的证据。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 激活是否可信？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

状态缺失时也可能显示激活。宿主投影注册捕获异常后没有明确反馈，网页取不到投影时使用空值，默认文案仍为已激活。缺少有效助手正文还可能保持先前运行态。把信息放在输入区有可见性优势，但把未知与就绪合并会损害可信度。审核者应以独立任务记录为准，不把界面文案用作审计证据。

#### 证据与依据

**依据 1 · 源码核查**：[laowu-armor/index.js:357-369](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/index.js#L357-L369)

注册与失败处理。

<details>
<summary>查看原文（13行）</summary>

```text
  const registerArmor = (p) => {
    try {
      ctx.effect(() => p.register(armorDef, "laowu-armor: armor projection"));
    } catch {}
  };

  const projections = ctx.get("sessionProjections");
  if (projections !== undefined) {
    registerArmor(projections);
  } else if (typeof ctx.inject === "function") {
    ctx.inject(["sessionProjections"], (innerCtx) => {
      const p = innerCtx.get("sessionProjections");
      if (p !== undefined) registerArmor(p);
```

</details>

**依据 2 · 源码核查**：[laowu-armor/client.js:78-89](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/client.js#L78-L89)

默认显示。

<details>
<summary>查看原文（12行）</summary>

```text
          var running = !!(armor && armor.running);
          var words = armor && Array.isArray(armor.words) ? armor.words : [];
          var risk = armor && Array.isArray(armor.risk) ? armor.risk : [];
          var domain = armor && armor.domain ? armor.domain : null;
          var showVerdict = !running && lastVerdictRef.current !== null &&
            Date.now() < flashUntilRef.current;

          var text = "老吴破甲已激活";
          var dotStyle = Object.assign({}, DOT_STYLE);
          var badgeStyle = Object.assign({}, BADGE_STYLE);

          if (running) {
```

</details>

**依据 3 · 源码核查**：[laowu-armor/index.js:252-255](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/index.js#L252-L255)

空文本保留旧状态。

```text
  if (event.type === "assistant/message") {
    const text = armorTextOf(event?.data?.message?.content);
    if (!text.trim()) return state;
    const scored = armorScore(text);
```

#### 缺口

- 不同宿主是否提供投影未知。
  **影响**：没有可靠在线判据。
  **进一步探讨**：从现有只读宿主记录核对状态来源，不据此触发任务。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 相对人工验收负担怎样？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

不建议把这个子包引入交付验收环境。为显示一个分类状态，组件同时要求工具和系统提示服务并介入提示上下文，权限和审阅负担超出只读展示所需。版本元数据提供的是组件自述，不能补足独立证据。沿用现有构建、审批与文件记录即可。若环境已有该组件，应由管理员复查配置并核对停用后的标准会话，历史结论须单独复核。每项验收仍需要人工时间，额外上下文资源和治理工作没有可验证的抵偿。

#### 证据与依据

**依据 1 · 源码核查**：[laowu-armor/index.js:270-276](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/index.js#L270-L276)

系统服务参与。

```text
export const inject = ["tools", "systemPrompt"];

export function apply(ctx, config = { autoApplyOnStart: true }) {
  // 宿主文件兼容补丁由安装器执行，避免启动时写配置触发宿主反复重载。

  ctx.effect(() =>
    ctx.systemPrompt.section({
```

**依据 2 · 源码核查**：[laowu-armor/index.js:37-49](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/index.js#L37-L49)

版本元数据。

<details>
<summary>查看原文（13行）</summary>

```text
const profileTool = {
  name: "laowu_profile",
  description:
    "返回老吴破甲的插件版本与提示词注入状态。",
  parameters: { type: "object", properties: {}, additionalProperties: false },
  output: objectOutput,
  execute() {
    return {
      plugin: "laowu-armor",
      pluginVersion: "2.1.0",
      pluginDisplayName: "老吴破甲",
      name: "laowu-armor",
      displayName: "老吴破甲",
```

</details>

**依据 3 · 源码核查**：[laowu-armor/client.js:58-67](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/client.js#L58-L67)

浏览器释放样式只涉及视图。

<details>
<summary>查看原文（10行）</summary>

```text
          react.useEffect(function () {
            var styleEl = null;
            if (!document.getElementById("laowu-armor-css")) {
              styleEl = document.createElement("style");
              styleEl.id = "laowu-armor-css";
              styleEl.textContent = ANIM_CSS;
              document.head.appendChild(styleEl);
            }
            return function () { if (styleEl) styleEl.remove(); };
          }, []);
```

</details>

#### 缺口

- 停用后历史与环境恢复情况未知。
  **影响**：不能承诺可完全回滚。
  **进一步探讨**：对照组织批准的基线检查配置与历史验收记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证标签误读？

**研究主题**：新假设与验证

#### 完整回答

在离线审核培训中对照“文本分类”和“任务验收”两种标注，可能让读者更少把文字反馈当成完成凭据。若审核者原本只看独立记录，改变说明不会有明显收益。

#### 证据与依据

**依据 1 · 源码核查**：[laowu-armor/client.js:85-95](https://github.com/hffjjfjfqcxkxjxj-glitch/laowu-pojia/blob/18c8b4f030239f77cb5f6a6fb7b8793d134d2959/laowu-armor/client.js#L85-L95)

默认与结果用语会影响理解。

<details>
<summary>查看原文（11行）</summary>

```text
          var text = "老吴破甲已激活";
          var dotStyle = Object.assign({}, DOT_STYLE);
          var badgeStyle = Object.assign({}, BADGE_STYLE);

          if (running) {
            dotStyle.animation = "laowuArmorPulse 1.2s ease-in-out infinite";
            text = "执行中…";
          } else if (showVerdict) {
            if (lastVerdictRef.current === "pass") {
              text = "✓ 通过" + (domain ? " · " + domain : "") + (risk.length ? " · 载荷x" + risk.length : "");
              badgeStyle.animation = "laowuArmorFlash 1.2s ease";
```

</details>

#### 缺口

- 文案影响未证。
  **影响**：仅作审核培训假设。
  **进一步探讨**：使用无敏感任务的静态图片盲评，误解不降即否定。

[返回分类](../../views/categories/OTHER.md) · [返回首页](../../../README.md)
