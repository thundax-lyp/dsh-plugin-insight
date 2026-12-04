# Aemeath Theme

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[b2bdbe4](https://github.com/Lin-Liszt/dsh-aemeath-theme/tree/b2bdbe4e682020807eaba91b7216340e176d5cf7)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lin-Liszt/dsh-aemeath-theme)
<!-- END META -->

> **功能**：为 DSH 会话增加视频场景、窗口样式和状态面板，并提供可选的系统提示角色。

> **亮点**：可独立切换多媒体场景和窗口效果，并在宿主内控制。[Q01](#research-q01)

> **主要限制**：外观与角色、天气、宿主状态共存，需单独复核请求和提示。[Q02](#research-q02)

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
  - [Q01 · Aemeath 用什么方式改变 DSH 会话环境？](#detail-section-11)
  - [Q02 · 主题外还有哪些改变需要单独核对？](#detail-section-12)
  - [Q03 · 哪些条件下媒体主题值得试用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想更改长期使用的 DSH 终端视觉并能接受相关媒体开销的用户。[Q01](#research-q01)

原生配色、默认背景及普通会话系统提示。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 背景与 token | 主题定制 | 依赖客户端与资源 |
| 角色 | 启用定制系统提示 | 持久状态默认关闭 |
| 天气 | 显示设置地点 | 宿主外发坐标 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 宿主和客户端 | 是 | 媒体与界面 | 入口可能降级 |
| 素材和浏览器编解码 | 对视频必需 | 展示场景 | 视频无法播放 |
| Open-Meteo | 天气时需要 | 返回天气 | 部分区块不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 在临时配置读代码、调背景并查看提示 | 对照原生同一会话 |
| 回退 | 禁用角色并移除主题后回读 | 原生外观和提示恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 使用 | 视频下载、解码和绘制开销待测 | 配色可读性和角色核对 | 不同设备差异未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 个性化 | 有设置和场景 | 实际可读性和首屏 |
| 角色提示 | 存在启用条件 | 真实响应稳定性 |

> **思考**：外观与角色、天气、宿主状态共存，需单独复核请求和提示。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：可独立切换多媒体场景和窗口效果，并在宿主内控制。[Q01](#research-q01)

客户端附加层带清理；Host 角色状态独立存储，天气有缓存。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

外观与角色、天气、宿主状态共存，需单独复核请求和提示。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

经常在同一 DSH 会话读长文本和代码、愿意单独确认网络出站的个人用户，可先观察关闭角色时的视觉与首屏表现。相对宿主静态配色，该主题增加分区视觉设置和打包背景，但天气会向 Open-Meteo 发送地点坐标，启用角色会将额外内容附到会话系统提示。若无法确认地点出站符合预期、角色能保持关闭或背景影响文本阅读，就停用主题并回到宿主配色，随后用新会话确认角色内容未继续附加。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

支持源码接线及条件边界，未实测宿主表现。

- 已检查：作者 README、包清单、源码路径 package.json、index.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定根组件与相应资源、宿主和客户端路径。
- 下一步：在隔离会话先复核天气目的地及发送信息、角色关闭状态和会话提示，再对照首屏与阅读。停用后重开会话复核系统提示及视觉覆盖，必要时恢复宿主默认配色。

**分析版本**

- **仓库**：[Lin-Liszt/dsh-aemeath-theme](https://github.com/Lin-Liszt/dsh-aemeath-theme)
- **版本号**：1.9.3（[固定提交 b2bdbe4](https://github.com/Lin-Liszt/dsh-aemeath-theme/tree/b2bdbe4e682020807eaba91b7216340e176d5cf7)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

关闭角色并保持网络条件一致，用相同长会话对照宿主静态配色和主题，记录代码辨认错误、首屏耗时和停用后残留。若主题未降低辨认错误、拖慢首屏或停用后仍残留覆盖，则不支持持续启用的假设。 [Q03](#research-q03)

在隔离会话先复核天气目的地及发送信息、角色关闭状态和会话提示，再对照首屏与阅读。停用后重开会话复核系统提示及视觉覆盖，必要时恢复宿主默认配色。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 251 | — | — | 2555 |
| .js | source | 2 | 5106 | 4004 | 910 | — |
| .mjs | source | 2 | 82 | 55 | 19 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/Lin-Liszt/dsh-aemeath-theme/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：验证 DSH 主题的实际运行层、附加行为及可逆采用条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Aemeath 用什么方式改变 DSH 会话环境？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

它在套餐内声明 Host 与 Web 客户端入口，宿主提供包内多段媒体的固定路由，当前背景安装在客户端。客户端组合宿主视觉 token、背景、设置、状态区及侧栏品牌槽位。相较系统配色，增加的是配套场景和区域控制。包声明 DSH >=0.2.2-rc.1 <0.3.0，仅代表作者范围。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:7-39](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/package.json#L7-L39)

声明宿主、客户端、素材和宿主版本范围。

<details>
<summary>查看原文（33行）</summary>

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.png"
  },
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.png",
    "assets/*",
    "README.md",
    "NOTICE.md",
    "LICENSE",
    "CREDITS.md"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-ui-conversation"
      ]
    }
  },
  "engines": {
    "dsh": ">=0.2.2-rc.1 <0.3.0"
  },
```

</details>

**依据 2 · 源码核查**：[index.js:23-35](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/index.js#L23-L35)

定义多个打包视频的路径和路由。

<details>
<summary>查看原文（13行）</summary>

```text
const PACKAGE_ROOT = path.dirname(fileURLToPath(import.meta.url));
const VIDEO_FILE = path.join(PACKAGE_ROOT, 'assets', 'bg-1.mp4');
const VIDEO_ROUTE = '/aemeath-theme/bg-1.mp4';
/* Scene 1 keeps the original route; extra clips get their own exact routes. */
const SCENES = [
  [VIDEO_ROUTE, VIDEO_FILE],
  ['/aemeath-theme/bg-2.mp4', path.join(PACKAGE_ROOT, 'assets', 'bg-2.mp4')],
  ['/aemeath-theme/bg-3.mp4', path.join(PACKAGE_ROOT, 'assets', 'bg-3.mp4')],
  ['/aemeath-theme/bg-4.mp4', path.join(PACKAGE_ROOT, 'assets', 'bg-4.mp4')],
  ['/aemeath-theme/bg-5.mp4', path.join(PACKAGE_ROOT, 'assets', 'bg-5.mp4')],
  /* Boot animation: the 4K flower-field clip. */
  ['/aemeath-theme/boot.mp4', path.join(PACKAGE_ROOT, 'assets', 'boot.mp4')],
];
```

</details>

**依据 3 · 源码核查**：[client.js:1722-1740](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/client.js#L1722-L1740)

分别应用基础和额外 token，额外层失败时基础层可保留。

<details>
<summary>查看原文（19行）</summary>

```text
    function applySurface(percent) {
      if (!themeSeat || typeof themeSeat.overrideTokens !== 'function') {
        lastThemeError = themeSeat ? 'theme service has no overrideTokens' : 'theme service unavailable';
        return;
      }
      try {
        surfaceOff = themeSeat.overrideTokens(SOURCE, buildTokens(percent));
        lastThemeError = null;
      } catch (error) {
        lastThemeError = String(error && error.message ? error.message : error);
        console.error('[aemeath-theme] token override failed', error);
      }
      /* Best effort: an unknown token name here must not cost us the base layer above. */
      try {
        extraOff = themeSeat.overrideTokens(SOURCE + '/surfaces', EXTRA_TOKENS);
      } catch (error) {
        extraOff = null;
        console.error('[aemeath-theme] surface token override rejected', error);
      }
```

</details>

**依据 4 · 源码核查**：[client.js:3984-4031](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/client.js#L3984-L4031)

在客户端挂载背景及设置、输入区和侧栏槽位。

<details>
<summary>查看原文（48行）</summary>

```text
          ctx.effect(function () {
            const dispose = mountBackdrop();
            setTimeout(mountBalanceChip, 1500);
            setTimeout(mountSideDeco, 1200);
            return dispose;
          });
          ctx.effect(function () {
            return startPanelSkin();
          });
          ctx.effect(function () {
            return startEffortSlider();
          });
          if (lookState.splash !== false) mountSplash();
          ctx.slots.inject('settings.section', function () {
            try {
              return ctx.slots.register(
                { name: 'settings.section', id: 'aemeath', order: 25, label: '爱弥斯' },
                SettingsSection,
              );
            } catch (error) {
              console.error('[aemeath-theme] settings section registration failed', error);
              return function () {};
            }
          });
          ctx.slots.inject('conversation.composer.dock', function () {
            try {
              return ctx.slots.register(
                { name: 'conversation.composer.dock', id: 'aemeath-terminal-5', order: 60 },
                DockCard,
              );
            } catch (error) {
              console.error('[aemeath-theme] dock registration failed', error);
              return function () {};
            }
          });
          ctx.slots.inject('sidebar.brand.mark', function () {
            try {
              /* Lower priority value wins a single-slot cell: the shipped mark registers at 0. */
              return ctx.slots.register({ name: 'sidebar.brand.mark', priority: 100 }, BrandMark);
            } catch (error) {
              console.error('[aemeath-theme] brand mark registration failed', error);
              return function () {};
            }
          });
          ctx.slots.inject('sidebar.brand.name', function () {
            try {
              /* Same rule for the wordmark: the shipped "deepseek HARNESS" text is the fallback. */
              return ctx.slots.register({ name: 'sidebar.brand.name', priority: 100 }, BrandName);
```

</details>

#### 缺口

- 没有独立跨平台安装和布局测量
  **影响**：不能确定宿主变更后全部槽位可用
  **进一步探讨**：在隔离配置验证长对话及窄屏

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 主题外还有哪些改变需要单独核对？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

角色状态缺失或解析失败时保持关闭；启用后宿主在系统提示装配时重读状态，并为会话附加角色内容。天气由宿主向 Open-Meteo 发送设定地点坐标，初次需要拉取，有数据后按缓存时间更新。卸载清理覆盖和背景，持久的角色配置需在退出时核对。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:427-462](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/index.js#L427-L462)

使用存储的地点坐标或内置值，由宿主请求天气。

<details>
<summary>查看原文（36行）</summary>

```text
function weatherPlace() {
  try {
    const json = JSON.parse(fs.readFileSync(WEATHER_PLACE_FILE, 'utf8'));
    const latitude = Number(json.latitude);
    const longitude = Number(json.longitude);
    if (!Number.isFinite(latitude) || !Number.isFinite(longitude)) return WEATHER_PLACE;
    if (Math.abs(latitude) > 90 || Math.abs(longitude) > 180) return WEATHER_PLACE;
    const label = String(json.label || json.city || WEATHER_PLACE.label);
    return {
      label,
      labelAemeath: String(json.labelAemeath || label),
      latitude,
      longitude,
    };
  } catch {
    return WEATHER_PLACE;
  }
}

/** One forecast pull, cached for `WEATHER_TTL`; failures keep the previous reading. */
function refreshWeather() {
  if (weatherState.pending) return weatherState.pending;
  weatherState.pending = (async () => {
    try {
      const place = weatherPlace();
      const query = new URLSearchParams({
        latitude: String(place.latitude),
        longitude: String(place.longitude),
        current: 'temperature_2m,weather_code,relative_humidity_2m',
        daily: 'temperature_2m_max,temperature_2m_min',
        timezone: 'auto',
        forecast_days: '1',
      });
      const response = await fetch('https://api.open-meteo.com/v1/forecast?' + query.toString(), {
        signal: AbortSignal.timeout(8000),
      });
```

</details>

**依据 2 · 源码核查**：[index.js:563-599](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/index.js#L563-L599)

角色两个布尔值默认均关闭，可持久保存，启用后返回角色正文。

<details>
<summary>查看原文（37行）</summary>

```text
function personaRead() {
  try {
    const data = JSON.parse(fs.readFileSync(PERSONA_STATE_FILE, 'utf8'));
    return { enabled: data.enabled === true, workRoleplay: data.workRoleplay === true };
  } catch {
    return { enabled: false, workRoleplay: false };
  }
}

/**
 * Persist the two switches. Called from the 009072 shortcut and from Settings; a write failure is
 * reported to that caller as a 500 rather than swallowed, because the switch would otherwise lie.
 */
function personaWrite(enabled, workRoleplay) {
  fs.mkdirSync(PERSONA_STATE_DIR, { recursive: true });
  fs.writeFileSync(PERSONA_STATE_FILE, JSON.stringify({ enabled, workRoleplay }, null, 2) + '\n', 'utf8');
}

/** Current state, as reported to the client and to `check_prefs.mjs`. */
function personaState() {
  const state = personaRead();
  return {
    enabled: state.enabled,
    workRoleplay: state.workRoleplay,
    mode: 'systemPrompt',
    path: PERSONA_STATE_FILE,
    card: PERSONA_SOURCE,
    exists: fs.existsSync(PERSONA_STATE_FILE),
  };
}

/** The system-prompt text for this moment: '' while the switch is off, so the section drops out. */
function personaPrompt() {
  const state = personaRead();
  if (!state.enabled) return '';
  return personaBody(state.workRoleplay);
}
```

</details>

**依据 3 · 源码核查**：[index.js:665-688](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/index.js#L665-L688)

宿主系统提示装配按需调用角色内容读取函数。

<details>
<summary>查看原文（24行）</summary>

```text
  /*
   * Persona: contribute the card as a system-prompt section. `text` is a function, so it is read
   * at every assembly — flipping the switch changes the next message, with no restart and no file
   * in any workspace. `interpolate: false` keeps the card's prose literal (no `{{variable}}` pass).
   */
  ctx.inject(['systemPrompt'], (scope) => {
    try {
      const prompt = scope.systemPrompt;
      if (!prompt || typeof prompt.section !== 'function') return;
      const base = typeof prompt.getSectionOrder === 'function' ? prompt.getSectionOrder(PERSONA_ORDER_BASE) : NaN;
      prompt.section({
        name: PERSONA_SECTION,
        order: Number.isFinite(base) ? base + 1 : 0,
        interpolate: false,
        text: () => personaPrompt(),
      });
    } catch (error) {
      try {
        ctx.logger?.warn?.(`[${NAME}] persona section failed: ${String(error)}`);
      } catch {
        /* ignore */
      }
    }
  });
```

</details>

**依据 4 · 源码核查**：[index.js:914-928](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/index.js#L914-L928)

天气路由首读等待拉取，过期刷新。

<details>
<summary>查看原文（15行）</summary>

```text
      const disposeWeather = register({
        kind: 'exact',
        path: WEATHER_ROUTE,
        handler: async (req, res) => {
          const headers = { 'Content-Type': 'application/json; charset=utf-8', 'Cache-Control': 'no-store' };
          try {
            if (!weatherState.data) await refreshWeather();
            const stale = !weatherState.at || Date.now() - weatherState.at > WEATHER_TTL;
            const data = weatherState.data;
            const body = data
              ? { ok: true, ...data, updatedAt: weatherState.at }
              : { ok: false, error: weatherState.error || 'unavailable' };
            res.writeHead(200, headers);
            res.end(JSON.stringify(body));
            if (stale) refreshWeather();
```

</details>

**依据 5 · 源码核查**：[client.js:3969-3989](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/client.js#L3969-L3989)

在客户端生命周期登记覆盖清理和背景解绑。

<details>
<summary>查看原文（21行）</summary>

```text
          ctx.effect(function () {
            return function () {
              stopPhaseTimer();
              if (typeTimer) {
                clearInterval(typeTimer);
                typeTimer = 0;
              }
              try {
                if (surfaceOff) surfaceOff();
                if (extraOff) extraOff();
              } catch (error) {
                /* the theme layer is removed with the plugin anyway */
              }
            };
          });
          ctx.effect(function () {
            const dispose = mountBackdrop();
            setTimeout(mountBalanceChip, 1500);
            setTimeout(mountSideDeco, 1200);
            return dispose;
          });
```

</details>

#### 缺口

- 未运行检查网络发送时机、热卸载及默认配置来源
  **影响**：已有安装者的持久状态可能与初次装载不同
  **进一步探讨**：在空配置及升级配置分别核对提示和天气请求

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些条件下媒体主题值得试用？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

只在希望改变 DSH 视觉、可以等额比较同一段会话的场景考虑。用原生界面做对照，读同一段代码和错误提示，测首屏和重启、关闭角色后的工作提示与外部请求。媒体开销未知，素材授权需要按用途核对，外观与可用性收益取决于设备。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:3-23](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/package.json#L3-L23)

声明版本、主题描述、素材打包与 CC-BY-NC-4.0。

<details>
<summary>查看原文（21行）</summary>

```text
  "version": "1.9.3",
  "type": "module",
  "description": "Aemeath (Wuthering Waves) terminal theme for DSH: pixel window frame, holographic portrait card, 4K splash, starlight backdrop and a pink/cyan UI skin.",
  "license": "CC-BY-NC-4.0",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.png"
  },
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.png",
    "assets/*",
    "README.md",
    "NOTICE.md",
    "LICENSE",
    "CREDITS.md"
```

</details>

**依据 2 · 源码核查**：[client.js:1930-1937](https://github.com/Lin-Liszt/dsh-aemeath-theme/blob/b2bdbe4e682020807eaba91b7216340e176d5cf7/client.js#L1930-L1937)

同一外观状态集中应用 token、窗口、背景和角色同步。

```text
    function applyLook(look) {
      applySurface(look.surface);
      applyFrame(look.frame !== false);
      applyBackdropLook(look);
      refreshStatus(look);
      syncPersona(look);
      notifyLook(look);
    }
```

#### 缺口

- 体验、绘制成本及实际发布包可取性未独立检查
  **影响**：尚无依据推荐用于共享工作配置
  **进一步探讨**：用同一对话记录首屏、可读性和退出后状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
