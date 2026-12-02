# Joi Channel Theme

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[343fd7c](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/tree/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tpmoonchefryan/dsh-joi-channel-theme) [![npm 30d 2,466](https://img.shields.io/static/v1?label=npm+30d&message=2%2C466&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-joi-channel-theme) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-joi-channel-theme)
<!-- END META -->

> **功能**：在 DSH 外观设置切换两个主题样式，支持宿主默认样式恢复。

> **亮点**：[Q01](#research-q01) 在外观行切换专用主题与装饰。

> **主要限制**：[Q02](#research-q02) 主题恢复和素材使用范围如何界定？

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
  - [Q01 · 主题对个人界面提供什么？](#detail-section-11)
  - [Q02 · 偏好、装饰、许可及退出如何处理？](#detail-section-12)
  - [Q03 · 什么人适合观察，如何回默认？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 个性化 DSH 私人界面。

宿主默认主题。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 个人主题和设置 | 宿主主题与素材用途 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 主题和设置槽 | 是 | 应用主题 | 回原界面 |
| 素材许可 | 分享时需要 | 核是否可使用或再分发 | 保持原素材边界 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 对照同一会话的可读性和焦点 | 与旧路径结果一致 |
| 退出 | 验证暗色、窄屏和禁用的同一任务 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 静态主题素材 | 环境核对和对照 | 实际投入未测 |
| 退出 | 浏览器偏好与视觉状态 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 在外观行切换专用主题与装饰。 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 主题恢复和素材使用范围如何界定？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在外观行切换专用主题与装饰。

浏览器主题令牌与装饰层独立装配，明暗交宿主。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 主题恢复和素材使用范围如何界定？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 验证暗色、窄屏和禁用的同一任务

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 LICENSE-ASSETS.md、cordis.patch.yml、package.json、src/client/index.tsx、src/client/suit.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[tpmoonchefryan/dsh-joi-channel-theme](https://github.com/tpmoonchefryan/dsh-joi-channel-theme)
- **版本号**：0.2.1（[固定提交 343fd7c](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/tree/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611)）
- **版本日期**：2026-11-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 主题偏好可改善个人视觉体验。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 2015 | — | — | 16247 |
| .mjs | source | 5 | 668 | 448 | 165 | — |
| .ts | source | 14 | 2990 | 1550 | 1211 | — |
| .tsx | source | 2 | 436 | 268 | 145 | — |
| .mjs | test | 3 | 1213 | 1076 | 4 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 343fd7c02c37ef9a6c1fc20ddcb417fd35d75611，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 主题对个人界面提供什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户可在 DSH 外观行选择两套服装视觉或恢复默认配色。主题叠层和装饰订阅单独挂载，明暗仍交宿主主题服务。增量是个人视觉偏好和单处选择。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:42-52](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/package.json#L42-L52)

bundle 和主题、设置、语言服务

<details>
<summary>查看原文（11行）</summary>

```text
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-theme",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-locale"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/cordis.patch.yml#L4-L6)

挂载根主题包

```text
- insert:
    - id: joi-channel-theme
      name: dsh-joi-channel-theme
```

**依据 3 · 源码核查**：[src/client/index.tsx:57-81](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/index.tsx#L57-L81)

主题叠层与图标恢复

<details>
<summary>查看原文（25行）</summary>

```text
  const scope = ctx.configForms.get<JoiSettings>(SETTINGS_NAMESPACE)

  const suits = new SuitRuntime(ctx.theme, scope)
  suits.start()
  const surfaces = new Surfaces(suits.skin, () => suits.persistence)
  surfaces.setSettings(suits.flags)

  ctx.effect(() => suits.subscribe((skin, flags) => {
    surfaces.setSuit(skin)
    surfaces.setSettings(flags)
  }), 'joi-theme: 皮肤与设置 → 装饰层')

  // 🍊 favicon 也归主题：原生态下要把原图标还回去，否则标签页还挂着橘子。
  ctx.effect(() => {
    let undo: (() => void) | undefined = suits.isNative ? undefined : installFavicon()
    const off = suits.subscribe(() => {
      undo?.()
      undo = suits.isNative ? undefined : installFavicon()
    })
    return () => { off(); undo?.() }
  }, 'joi-theme: 🍊 favicon')
  ctx.effect(() => () => { surfaces.dispose() }, 'joi-theme: 装饰层')
  ctx.effect(() => () => { suits.dispose() }, 'joi-theme: token 覆盖层')

  installSuitRow(ctx, suits)
```

</details>

**依据 4 · 源码核查**：[src/client/index.tsx:111-126](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/index.tsx#L111-L126)

外观槽和明暗交宿主

<details>
<summary>查看原文（16行）</summary>

```text
      setSuit: (skin: Skin) => { suits.setSuit(skin) },
      // 明暗转交给 theme 服务。插件不碰 body 属性——那是 presenter 的私产。
      setTheme: (id: Preference) => { ctx.theme.setTheme(id) },
      setMinimalMode: (on: boolean) => { suits.setMinimalMode(on) },
      setAntiOcclusion: (on: boolean) => { suits.setAntiOcclusion(on) },
    }
  }

  ctx.slots.inject('settings.general.item', () => ctx.slots.register({
    name: 'settings.general.item',
    id: 'appearance',
    priority: -1,
    order: 10,
    store,
    inject: injected,
  }, SuitRow))
```

</details>

#### 缺口

- 无真实视觉或输入对照
  **影响**：不能推断可读性提升
  **进一步探讨**：对照同一会话的可读性和焦点

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 偏好、装饰、许可及退出如何处理？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

有宿主表单时读取其设置，否则浏览器偏好兜底。退出按作用域释放主题令牌、装饰及图标；持久偏好需另核。原创新素材受非商业同方式共享许可，第三方角色及素材授权不由源码许可证覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:57-81](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/index.tsx#L57-L81)

主题叠层与图标恢复

<details>
<summary>查看原文（25行）</summary>

```text
  const scope = ctx.configForms.get<JoiSettings>(SETTINGS_NAMESPACE)

  const suits = new SuitRuntime(ctx.theme, scope)
  suits.start()
  const surfaces = new Surfaces(suits.skin, () => suits.persistence)
  surfaces.setSettings(suits.flags)

  ctx.effect(() => suits.subscribe((skin, flags) => {
    surfaces.setSuit(skin)
    surfaces.setSettings(flags)
  }), 'joi-theme: 皮肤与设置 → 装饰层')

  // 🍊 favicon 也归主题：原生态下要把原图标还回去，否则标签页还挂着橘子。
  ctx.effect(() => {
    let undo: (() => void) | undefined = suits.isNative ? undefined : installFavicon()
    const off = suits.subscribe(() => {
      undo?.()
      undo = suits.isNative ? undefined : installFavicon()
    })
    return () => { off(); undo?.() }
  }, 'joi-theme: 🍊 favicon')
  ctx.effect(() => () => { surfaces.dispose() }, 'joi-theme: 装饰层')
  ctx.effect(() => () => { suits.dispose() }, 'joi-theme: token 覆盖层')

  installSuitRow(ctx, suits)
```

</details>

**依据 2 · 源码核查**：[src/client/suit.ts:157-173](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/suit.ts#L157-L173)

宿主设置优先与旧本地状态

<details>
<summary>查看原文（17行）</summary>

```text
   */
  get persistence(): { channel: string, hostStatus: string, stored: unknown } {
    const snap = this.scope?.getSnapshot()
    return {
      // Host 表单 ready 时以宿主设置文档为主；否则使用 localStorage 兜底。
      channel: snap?.status === 'ready' && snap.writable ? 'host' : 'local',
      hostStatus: snap?.status ?? 'unbound',
      stored: this.read(),
    }
  }

  /**
   * 读回持久偏好：宿主原始用户层优先，其次旧 localStorage 键。
   * ConfigForm.value 已应用 schema 默认值，不能用它判断用户是否明确选择。
   * @returns 存着的衣装，没有则 undefined。
   */
  private read(): Skin | undefined {
```

</details>

**依据 3 · 源码核查**：[src/client/suit.ts:378-392](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/suit.ts#L378-L392)

撤销令牌层

<details>
<summary>查看原文（15行）</summary>

```text
  /** 卸载 token 层并清空订阅。disposer 幂等（HMR 下会被重复调用）。 */
  dispose(): void {
    this.disposed = true
    this.stopWatchingScope?.()
    this.stopWatchingScope = undefined
    this.detach?.()
    this.detach = undefined
    this.listeners.clear()
  }

  /**
   * 卸掉旧层再挂新层。原生态只卸不挂。
   *
   * 只卸就够了：overrideTokens 的 disposer 精确回收它自己那一层，
   * 而内置 light/dark 的 tokens 是空对象，层没了就落回 app 原生取值。
```

</details>

**依据 4 · 源码核查**：[LICENSE-ASSETS.md:5-23](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/LICENSE-ASSETS.md#L5-L23)

原创素材许可及第三方权利边界

<details>
<summary>查看原文（19行）</summary>

```text
Unless otherwise noted, the project-authored original visual contributions
embodied in `stuff/` and `docs/` — the two-suit chibi sprite sheets, the
portrait and whale-girl compositions, and the preview imagery — are licensed
under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0
International License](https://creativecommons.org/licenses/by-nc-sa/4.0/)
(`CC BY-NC-SA 4.0`).

When sharing or adapting covered contributions, provide reasonable attribution
to "Joi channel theme for DeepSeek Harness by tpmoonchefryan," link to this
repository and the license, and indicate whether changes were made.
Adaptations must be shared under the same license, and covered contributions
may not be used for commercial purposes.

This license applies only to original contributions that the project author or
contributors are legally entitled to license. It does not grant any rights in
Joi's name, character design, identity or settings; the names, trademarks or
materials of VirtuaReal, Bilibili, DeepSeek or any other third party; or
source and reference materials owned by others. See
[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) for details.
```

</details>

#### 缺口

- 无真实卸载或共有素材权利验证
  **影响**：不能保证其他环境视觉恢复或允许转用素材
  **进一步探讨**：测试环境检查卸载，并按原素材授权判断

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么人适合观察，如何回默认？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

偏好这一主题的 DSH 用户可用独立配置观察。相较默认主题，外观行切换专用配色和装饰并保留宿主明暗设置。出现遮挡、焦点异常或禁用残留时恢复宿主默认主题。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:57-81](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/index.tsx#L57-L81)

主题叠层与图标恢复

<details>
<summary>查看原文（25行）</summary>

```text
  const scope = ctx.configForms.get<JoiSettings>(SETTINGS_NAMESPACE)

  const suits = new SuitRuntime(ctx.theme, scope)
  suits.start()
  const surfaces = new Surfaces(suits.skin, () => suits.persistence)
  surfaces.setSettings(suits.flags)

  ctx.effect(() => suits.subscribe((skin, flags) => {
    surfaces.setSuit(skin)
    surfaces.setSettings(flags)
  }), 'joi-theme: 皮肤与设置 → 装饰层')

  // 🍊 favicon 也归主题：原生态下要把原图标还回去，否则标签页还挂着橘子。
  ctx.effect(() => {
    let undo: (() => void) | undefined = suits.isNative ? undefined : installFavicon()
    const off = suits.subscribe(() => {
      undo?.()
      undo = suits.isNative ? undefined : installFavicon()
    })
    return () => { off(); undo?.() }
  }, 'joi-theme: 🍊 favicon')
  ctx.effect(() => () => { surfaces.dispose() }, 'joi-theme: 装饰层')
  ctx.effect(() => () => { suits.dispose() }, 'joi-theme: token 覆盖层')

  installSuitRow(ctx, suits)
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:111-126](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/index.tsx#L111-L126)

外观槽和明暗交宿主

<details>
<summary>查看原文（16行）</summary>

```text
      setSuit: (skin: Skin) => { suits.setSuit(skin) },
      // 明暗转交给 theme 服务。插件不碰 body 属性——那是 presenter 的私产。
      setTheme: (id: Preference) => { ctx.theme.setTheme(id) },
      setMinimalMode: (on: boolean) => { suits.setMinimalMode(on) },
      setAntiOcclusion: (on: boolean) => { suits.setAntiOcclusion(on) },
    }
  }

  ctx.slots.inject('settings.general.item', () => ctx.slots.register({
    name: 'settings.general.item',
    id: 'appearance',
    priority: -1,
    order: 10,
    store,
    inject: injected,
  }, SuitRow))
```

</details>

**依据 3 · 源码核查**：[src/client/suit.ts:157-173](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/suit.ts#L157-L173)

宿主设置优先与旧本地状态

<details>
<summary>查看原文（17行）</summary>

```text
   */
  get persistence(): { channel: string, hostStatus: string, stored: unknown } {
    const snap = this.scope?.getSnapshot()
    return {
      // Host 表单 ready 时以宿主设置文档为主；否则使用 localStorage 兜底。
      channel: snap?.status === 'ready' && snap.writable ? 'host' : 'local',
      hostStatus: snap?.status ?? 'unbound',
      stored: this.read(),
    }
  }

  /**
   * 读回持久偏好：宿主原始用户层优先，其次旧 localStorage 键。
   * ConfigForm.value 已应用 schema 默认值，不能用它判断用户是否明确选择。
   * @returns 存着的衣装，没有则 undefined。
   */
  private read(): Skin | undefined {
```

</details>

**依据 4 · 源码核查**：[src/client/suit.ts:378-392](https://github.com/tpmoonchefryan/dsh-joi-channel-theme/blob/343fd7c02c37ef9a6c1fc20ddcb417fd35d75611/src/client/suit.ts#L378-L392)

撤销令牌层

<details>
<summary>查看原文（15行）</summary>

```text
  /** 卸载 token 层并清空订阅。disposer 幂等（HMR 下会被重复调用）。 */
  dispose(): void {
    this.disposed = true
    this.stopWatchingScope?.()
    this.stopWatchingScope = undefined
    this.detach?.()
    this.detach = undefined
    this.listeners.clear()
  }

  /**
   * 卸掉旧层再挂新层。原生态只卸不挂。
   *
   * 只卸就够了：overrideTokens 的 disposer 精确回收它自己那一层，
   * 而内置 light/dark 的 tokens 是空对象，层没了就落回 app 原生取值。
```

</details>

#### 缺口

- 没有耗时、对比度或长期使用记录
  **影响**：团队推广价值不明确
  **进一步探讨**：验证暗色、窄屏和禁用的同一任务

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
