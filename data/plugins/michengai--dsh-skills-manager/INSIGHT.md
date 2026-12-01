# DSH Skills Manager

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3c1ad13](https://github.com/MichengAI/dsh-skills-manager/tree/3c1ad1317ca542c76155ada085cadbc6d1708f2b)

<!-- BEGIN META -->
[![GitHub ★ 633](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=633&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-skills-manager) [![npm 30d 143,229](https://img.shields.io/static/v1?label=npm+30d&message=143%2C229&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-skills-manager)
<!-- END META -->

> **功能**：在 DeepSeek Harness 设置中查看并管理本机 Agent 技能、配置来源与作用范围，预览仓库技能的安装、更新和回退。

> **亮点**：[Q01](#research-q01) 同时连接实际预设与技能内容，[Q03](#research-q03) 为仓库更新增加内容签名与恢复信息，配置不同的宿主入口通过 [Q02](#research-q02) 接到同一管理模型。

> **主要限制**：[Q03](#research-q03) 写入、来源更新和回滚可能在不同步骤失败。[Q01](#research-q01) 最终可见性仍由宿主 provider 决定，[Q02](#research-q02) 反代回退应按真实部署核实。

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
  - [Q01 · 一个维护多个预设的用户如何避免把同名技能当作同一个实际调用？](#detail-section-11)
  - [Q02 · 轻量宿主回退和反代前缀如何改变管理接口的采用条件？](#detail-section-12)
  - [Q03 · 批量更新出错后，如何判定复制、来源记录和实际恢复？](#detail-section-13)
  - [Q04 · 怎样以一次可撤回的更新验收宿主版本、审批与管理成本？](#detail-section-14)
  - [Q05 · 能否把更新预览、来源记录和实际 Agent 可见性组成可验证验收？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要为多个项目和 Agent 预设维护可追溯技能的开发者。

手工维护技能目录与来源也可完成更新；宿主最终可见性、同名优先级与来源追溯需要用户自己逐项核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Agent 预设过滤 | 查看给定 Agent 的候选技能 | 依宿主生效参数及优先级 |
| 仓库预览和换入 | 比较并更新已有来源 | 同一摘要且签名匹配，备份需保留 |
| 管理界面 | 设置启停和来源 | 固定 Web 依赖，轻量回退仅受限适用 |
| 创建技能 | 用授权工具写本机技能 | 受宿主审批和文件范围限制 |

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 兼容的 DSH 技能及 Web 服务 | 是 | provider 和设置 | 核对分版本通道或退回手工 |
| 已登记且可写的对应目录 | 对写入必需 | 固定改动目的地 | 保留只读或取消变更 |
| 可访问仓库及文件系统 | 仓库更新必需 | 验归档、留备份 | 停止批量任务并检查已有结果 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户在隔离预设审阅技能和来源 | 目标与权限明确 |
| 更新 | 管理员逐项检查预览及本地改动 | 应答与文件可互核 |
| 验收 | 目标 Agent 查候选与正文 | 未生效或范围不清则停用 |
| 退出 | 用户回滚并查实际内容 | 未能恢复时保留备份 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 缓存和磁盘占用未知 | 找项目和审阅来源 | 实际耗时未测 |
| 持续 | 仓库读取和备份规模未知 | 对照差异与实际作用域 | 依技能数量变化 |
| 恢复 | 备份留存 | 核对来源、文件和缓存 | 异常写入恢复未执行 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 预设和界面 | 宿主 provider 作用域内读取 | 宿主兼容和同名时序 |
| 更新可追溯 | 差异摘要、版本和目标复核 | 节时及跨进程成功率 |
| 恢复 | 文件和记录失败分支、备份 | 真实中断与回退结果 |

> **思考**：[Q03](#research-q03) 写入、来源更新和回滚可能在不同步骤失败。[Q01](#research-q01) 最终可见性仍由宿主 provider 决定，[Q02](#research-q02) 反代回退应按真实部署核实。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 同时连接实际预设与技能内容，[Q03](#research-q03) 为仓库更新增加内容签名与恢复信息，配置不同的宿主入口通过 [Q02](#research-q02) 接到同一管理模型。

仓库更新以内容签名绑定预览，换入前再检查，失败走尽力恢复。官方通道到位时回退让位，二者适用范围不同。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 写入、来源更新和回滚可能在不同步骤失败。[Q01](#research-q01) 最终可见性仍由宿主 provider 决定，[Q02](#research-q02) 反代回退应按真实部署核实。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先更新临时预设的一份已审阅技能，核对内容和 Agent 可见状态。[Q03](#research-q03) 出现冲突时保留备份，停止批量写入。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持多作用域管理、预览及回退，并为轻量宿主提供受限回退。客户端和真实宿主没有执行。验收记录属于待验证设计。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、scripts/build.mjs、src/index.ts、src/client.ts、src/core.ts、src/api-base.ts、src/repository-updates.ts、src/repositories.ts、package.json、CHANGELOG.zh-CN.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核对加载、预设、代表性仓库更新、恢复、管理接口和审批。未执行代码、测试、真实宿主或第三方目录。
- 下一步：使用同名但正文不同的两份测试技能，同一版本与三个更新结果对照；记录精确候选、文件摘要、来源提交及真实恢复。

**分析版本**

- **仓库**：[MichengAI/dsh-skills-manager](https://github.com/MichengAI/dsh-skills-manager)
- **版本号**：1.5.6（[固定提交 3c1ad13](https://github.com/MichengAI/dsh-skills-manager/tree/3c1ad1317ca542c76155ada085cadbc6d1708f2b)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 将预览摘要、文件提交、恢复收据和目标 Agent 读取合并为验收记录，通过同名、故障和恢复负对照判断是否有增量。

使用同名但正文不同的两份测试技能，同一版本与三个更新结果对照；记录精确候选、文件摘要、来源提交及真实恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3064 | — | — | 42566 |
| .js | source | 14 | 8576 | 8550 | 119 | — |
| .mjs | source | 9 | 995 | 937 | 29 | — |
| .ts | source | 26 | 14587 | 13336 | 722 | — |
| .mjs | test | 59 | 19698 | 18009 | 713 | — |
| .mjs | example | 2 | 141 | 137 | 2 | — |
| .ts | test | 2 | 89 | 76 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/MichengAI/dsh-skills-manager/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=23&color=737b86&logo=github)](https://github.com/MichengAI/dsh-skills-manager/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=23&color=737b86&logo=github)](https://github.com/MichengAI/dsh-skills-manager/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：为维护多个 DSH 项目技能的人核对宿主生效、来源可追溯、更新恢复及新版部署前提。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一个维护多个预设的用户如何避免把同名技能当作同一个实际调用？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

管理多个项目技能的开发者需要知道宿主在当前 Agent 选择哪份技能，而手工查看目录只能看到文件存在。管理器在全局及活跃 Agent 注册 provider，列表与正文读取都依实际预设 scope 计算，并尝试在 Agent 层覆盖共享技能的禁用策略。浏览器设置页可查看技能。固定版本的 frontmatter 对顶层分隔符和缩进分隔文本区分处理，避免用多行描述遮断后续字段；这是宽松解析的特定改进，未证明可处理全部 YAML。相对手工目录，按实际宿主作用域解释候选有价值，但合格结果仍要在目标 Agent 核查正文和禁用后不可调用。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:331-367](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L331-L367)

列表和正文共用预设作用域，按活跃 Agent 注册覆盖层。

<details>
<summary>查看原文（37行）</summary>

```text
function externalSkillProvider(
  control: ProviderControl,
  invalidators: Set<() => void>,
  hostCtx?: HostContext,
  agentCtx?: unknown,
) {
  invalidators.add(control.invalidate);
  if (control.signal && typeof control.signal.addEventListener === "function") {
    control.signal.addEventListener("abort", () => {
      invalidators.delete(control.invalidate);
    }, { once: true });
  }
  return {
    name: "dsh-skills-manager-external",
    list: async (options?: ScopeOptions) => listProviderCandidates(await resolveAgentPresetScope(hostCtx, agentCtx, options)),
    get: async (candidate: ProviderCandidate, options?: ScopeOptions) => getProviderSkill(candidate, await resolveAgentPresetScope(hostCtx, agentCtx, options)),
  };
}

/**
 * Agent presets register their filesystem provider in a nearer, preset-scoped
 * skill layer. Register the manager policy once more in each live agent's own
 * layer so disabled shared skills cannot fall through to that native provider.
 */
function registerAgentSkillProviders(ctx: HostContext, invalidators: Set<() => void>) {
  if (typeof ctx.on !== "function") return () => {};
  const registrations = new Map<string, () => void>();

  const install = (agent: Agent) => {
    if (!agent || registrations.has(agent.id)) return;
    const agentCtx = agent.ctx;
    const skills = agentCtx && typeof agentCtx.get === "function"
      ? agentCtx.get("skills")
      : agentCtx && agentCtx.skills;
    if (!skills || typeof skills.registerProvider !== "function") return;
    const dispose = skills.registerProvider((control) => externalSkillProvider(control, invalidators, ctx, agentCtx));
    registrations.set(agent.id, dispose);
```

</details>

**依据 2 · 源码核查**：[src/index.ts:497-505](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L497-L505)

全局和 Agent 生命周期都装载 provider。

```text
  let mutationQueue: Promise<unknown> = Promise.resolve();
  const enqueueMutation: Serialize = (task) => {
    const queued = mutationQueue.then(task, task);
    mutationQueue = queued.catch(() => undefined);
    return queued;
  };
  ctx.effect(() => ctx.skills.registerProvider((control) => externalSkillProvider(control, providerInvalidators)), "skills-manager global external skills provider");
  ctx.effect(() => registerAgentSkillProviders(ctx, providerInvalidators), "skills-manager agent-scoped external skills providers");

```

**依据 3 · 源码核查**：[src/client.ts:1768-1776](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/client.ts#L1768-L1776)

设置 section 交给宿主槽位。

```text

      const mountSettingsSection = () => {
        if (!settingsSectionSupported || offSettingsSection) return;
        if (sidebarController && !sidebarController.isSettingsSectionEnabled()) return;
        try {
          const unreg = ctx.slots.register({ name: "settings.section", id: "skills-manager", order: 25, label: function () { return ctx.locale.bind(NS)("title"); }, icon: "skill", locale: NS }, SkillManagerSection);
          offSettingsSection = typeof unreg === "function" ? (unreg as () => void) : () => {};
        } catch (reason) {
          console.warn("skills-manager: register settings.section failed:", reason);
```

**依据 4 · 源码核查**：[src/core.ts:1799-1835](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/core.ts#L1799-L1835)

保留缩进分隔符作为描述正文。

<details>
<summary>查看原文（37行）</summary>

```text
export function parseSkillDoc(text: string): ParsedSkill {
  const src = stripBom(String(text));
  const lines = src.split(/\r?\n/);
  const map: Record<string, string> = Object.create(null);
  const fields = [];
  let body = src;
  let hasFrontmatter = false;
  if (lines.length > 0 && lines[0].trim() === "---") {
    let end = -1;
    for (let i = 1; i < lines.length; i++) {
      // 缩进的 --- 可以是 YAML 块标量内容。
      if (/^---[ \t]*$/.test(lines[i])) {
        end = i;
        break;
      }
    }
    if (end >= 0) {
      hasFrontmatter = true;
      for (let i = 1; i < end; i++) {
        const m = /^([A-Za-z0-9_-]+)\s*:\s*(.*)$/.exec(lines[i]);
        if (m) {
          fields.push({ key: m[1], raw: m[2] });
          const block = /^([>|])(?:([1-9])[-+]?|[-+]([1-9])?)?\s*$/.exec(m[2]);
          if (block) {
            const content = [];
            while (
              i + 1 < end &&
              (/^\s/.test(lines[i + 1]) || lines[i + 1] === "")
            ) {
              i++;
              content.push(lines[i]);
            }
            const explicitIndentation = block[2] || block[3];
            const indentation = explicitIndentation
              ? Number(explicitIndentation)
              : content
                  .filter((line) => line.trim() !== "")
```

</details>

#### 缺口

- 实际宿主在多个 provider 之间的优先级、同名与缓存未复跑。
  **影响**：无法仅凭文件存在判断最终候选。
  **进一步探讨**：在两个临时预设建同名已审阅样本并逐个核对候选正文。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 轻量宿主回退和反代前缀如何改变管理接口的采用条件？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

常规宿主优先由 connection.fetch 注册管理路由，晚到时撤销此前临时 Web server 路由，避免两个通道持续争夺同一个前缀。轻量回退是受限本机通道，源码检查连接来源、请求来源及已知方法，并给请求大小和迟到的宿主通道保留显式响应。客户端基于页面 base 解析根绝对接口，使反代前缀可能保留，但仍依赖页面给出正确 base、代理传递正确路径，且不能把本机回退解释为经过认证的远程管理。采用优先核对官方通道和退出后的注册状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/api-base.ts:32-43](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/api-base.ts#L32-L43)

相对页面 base 构造插件 URL。

<details>
<summary>查看原文（12行）</summary>

```text
 * @returns 基于页面 base 的绝对 URL；相对路径、完整 URL、协议相对 URL、无 document
 *          或 base 非法时原样返回，保证非浏览器环境与测试夹具行为不变。
 */
export function resolveApiUrl(path: string): string {
  if (typeof path !== "string" || path.charAt(0) !== "/" || path.charAt(1) === "/") return path;
  const base = pageBaseHref();
  if (base === undefined) return path;
  try {
    return new URL(path.slice(1), base).href;
  } catch {
    return path;
  }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1030-1054](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L1030-L1054)

官方连接可用时撤销回退并注册受宿主管理的路由。

<details>
<summary>查看原文（25行）</summary>

```text
    if (!hasConnectionFetch(connCtx)) return () => {};
    const connection = safeGetService<HostContext["connection"]>(connCtx, "connection")!;

    // 官方 connection 服务一旦就绪，立即彻底注销 webServer 回退路由，消除 longest-prefix 压制
    unregisterFallback();

    const doRegister = () => {
      const disposers = routes.map((route) =>
        connection.fetch!.register({
          path: route.path,
          methods: route.methods,
          requestBody: route.requestBody ?? "buffered",
          fetch: route.fetch,
        })
      );
      return () => {
        for (const disposer of disposers) {
          try {
            disposer();
          } catch {
            /* ignore */
          }
        }
      };
    };
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1084-1115](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L1084-L1115)

回退让位及本机、同源条件检查。

<details>
<summary>查看原文（32行）</summary>

```text
            // 惰性让位：若 connection 此时已就绪，立即注销自身回退路由并让位
            if (hasConnectionFetch(ctx)) {
              unregisterFallback();
              sendJsonResponse(res, 503, {
                ok: false,
                code: "error.proto.serviceUnavailable",
                error: "service transitioned to authenticated connection, please retry",
              });
              return;
            }

            // 安全守卫 1：校验 HTTP Host 头（防御 DNS Rebinding 攻击）
            const host = extractHostName(req.headers?.host as string | undefined);
            if (!host || !isLoopbackHost(host)) {
              sendJsonResponse(res, 403, { ok: false, code: "error.proto.forbidden", error: "forbidden host header" });
              return;
            }

            // 安全守卫 2：限制仅允许本机回环（Loopback）访问，彻底阻断远程外部调用
            const remote = extractHostName(req.socket?.remoteAddress);
            if (!remote || !isLoopbackHost(remote)) {
              sendJsonResponse(res, 403, { ok: false, code: "error.proto.forbidden", error: "forbidden remote access" });
              return;
            }

            // 安全守卫 3：如果存在 sec-fetch-site 且不为同源/无来源，拦截跨站调用
            const site = req.headers?.["sec-fetch-site"];
            const siteStr = Array.isArray(site) ? site[0] : site;
            if (siteStr !== undefined && siteStr !== "same-origin" && siteStr !== "none") {
              sendJsonResponse(res, 403, { ok: false, code: "error.proto.forbidden", error: "forbidden cross-origin request" });
              return;
            }
```

</details>

**依据 4 · 源码核查**：[src/index.ts:1142-1157](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L1142-L1157)

回退校验路由、方法及正文体量。

<details>
<summary>查看原文（16行）</summary>

```text
            const route = routeMap.get(candidatePath);
            if (!route) {
              sendJsonResponse(res, 404, { ok: false, code: "error.proto.notFound", error: `unknown action: ${path}` });
              return;
            }
            if (!route.methods.includes(req.method!)) {
              sendJsonResponse(res, 405, { ok: false, code: "error.proto.methodNotAllowed", error: `method not allowed: ${req.method}` });
              return;
            }

            // 请求体体量限制与中断监听
            const contentLength = req.headers?.["content-length"];
            if (contentLength && Number(contentLength) > MAX_BRIDGE_BODY_BYTES) {
              sendJsonResponse(res, 413, { ok: false, code: "error.proto.bodyTooLarge", error: "request body too large" });
              return;
            }
```

</details>

**依据 5 · 源码核查**：[src/index.ts:1303-1332](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L1303-L1332)

在服务就绪与退出时切换并清理。

<details>
<summary>查看原文（30行）</summary>

```text
  if (hasConnectionFetch(ctx)) {
    // 官方 connection 服务已就绪：同步在当前上下文注册，错误立即向当前 plugin fiber 冒泡
    connectionDisposer = registerConnectionRoutes(ctx);
  } else {
    // connection 尚不可用：挂载轻量宿主（dsh-go 等）webServer 回退路由
    const hostInject = safeGetMethod(ctx, "inject");
    if (hostInject) {
      hostInject(["webServer"], (webScope: HostContext) => {
        webServerDisposer = registerWebServerFallback(webScope);
      });
      // 监听晚到的 connection 服务（消除启动顺序竞态）：一旦就绪立即注销 webServer 回退并接管
      hostInject(["connection"], (connScope: HostContext) => {
        if (hasConnectionFetch(connScope)) {
          connectionDisposer = registerConnectionRoutes(connScope);
        }
      });
    } else {
      if (safeGetService(ctx, "webServer")) {
        webServerDisposer = registerWebServerFallback(ctx);
      } else {
        ctx.logger?.warn?.("Skills Manager routes require authenticated connection.fetch or webServer");
      }
    }
  }

  return () => {
    try { connectionDisposer?.(); } catch {}
    try { webServerDisposer?.(); } catch {}
    unregisterFallback();
  };
```

</details>

#### 缺口

- 真实反代、轻量宿主的时序及授权等价边界尚无独立证据。
  **影响**：不能假定任一公开访问形态均受本地配置保护。
  **进一步探讨**：在私有隔离部署核对路由归属、受保护操作和停用后的响应。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 批量更新出错后，如何判定复制、来源记录和实际恢复？

**研究主题**：贡献与相对优势、功能与机制、工程质量与复用

#### 完整回答

预览把来源固定提交、目标根、现有内容、拟更新内容与回退意图绑定摘要。应用重新取得目标和归档，校验下载与预览一致，拒绝未确认的本地覆盖，并在换入前再核本地内容。换入通过暂存和备份目录的改名完成，来源记录写失败时尝试恢复原文件，连恢复也失败则保留备份并报错。有未完成安装时，恢复分支须核实目标和内容；回收站恢复要有收据和匹配文件，意图本身不能代表通过。这使重复核对可机械化，但批量结果按项目保存，不能推断全部成功或跨进程事务。对照手工复制，差异预览和保留来源有价值，仍需实际调用确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/repository-updates.ts:125-151](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/repository-updates.ts#L125-L151)

版本、内容与目标摘要在预览、下载及换入前多次校验。

<details>
<summary>查看原文（27行）</summary>

```text
      next = skill.files; commit = repo.commit;
      if (includeArchive) {
        const archive = await download(repo, path), prefix = path ? path + "/" : "";
        entries = Object.fromEntries(Object.entries(archive).filter(([p]) => p.startsWith(prefix)).map(([p, bytes]) => [p.slice(prefix.length), bytes]));
        if (signature(fileIndex(entries)) !== signature(next)) throw failure("下载内容与预览版本不同，请重新检查更新");
      }
    }
    const token = hash(JSON.stringify({ id, path, root: record.root || "dsh", workspace: record.workspace ?? null, commit, current, next, rollback: input.rollback === true }));
    return { data, record, target, entries, next, current, token, commit, localModified: signature(current) !== signature(record.files), changes: changesBetween(current, next) };
  }
  async function replace(input: SkillRequest, rollback = false, sharedData?: Awaited<ReturnType<typeof read>>) {
    const plan = await prepare({ ...input, rollback }, true, sharedData);
    if (typeof input.token !== "string" || input.token !== plan.token) throw failure("文件或版本已变化，请重新预览");
    if (plan.localModified && input.overwrite !== true) throw failure("存在本地修改，请确认备份后替换", "error.repo.modified");
    const { data, record, target, entries } = plan;
    const backupRoot = join(managerHomePath(), "repository-backups");
    await fs.mkdir(backupRoot, { recursive: true }); await safeDirectory(backupRoot);
    const key = randomUUID(), backup = join(backupRoot, key), stage = join(backupRoot, randomUUID());
    await fs.mkdir(stage);
    let moved = false, replaced = false, recoveryFailed = false;
    try {
      for (const [path, bytes] of Object.entries(entries!)) {
        safePath(path); const file = join(stage, ...path.split("/"));
        await fs.mkdir(dirname(file), { recursive: true }); await fs.writeFile(file, bytes, { flag: "wx" });
      }
      // 下载期间仍可能编辑文件，替换前复验，避免覆盖预览之后的修改。
      if (signature(fileIndex(await readSkillTree(target))) !== signature(plan.current)) throw failure("本地文件已变化，请重新预览");
```

</details>

**依据 2 · 源码核查**：[src/repository-updates.ts:152-170](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/repository-updates.ts#L152-L170)

换入和来源失败会触发备份恢复。

<details>
<summary>查看原文（19行）</summary>

```text
      const previous = { ...record }; delete previous.backup;
      const nextRecord = rollback ? { ...record.backup!.record } : { ...previous, commit: plan.commit, files: plan.next };
      nextRecord.backup = { key, fingerprint: signature(plan.current), record: previous };
      // 跨卷或文件锁导致重命名失败时直接终止，不降级为覆盖复制。
      await renameWithRetry(target, backup); moved = true;
      await renameWithRetry(stage, target); replaced = true;
      data.installs[data.installs.indexOf(record)] = nextRecord;
      await write(data);
    } catch (caught) { const error = caught as CodedError;
      const index = data.installs.findIndex(item => item === record || (item.id === record.id && item.path === record.path && item.name === record.name && item.root === record.root && item.workspace === record.workspace));
      if (index !== -1) data.installs[index] = record;
      if (moved) {
        try {
          if (replaced) await renameWithRetry(target, stage);
          await renameWithRetry(backup, target);
        } catch { recoveryFailed = true; throw failure("自动恢复失败，原文件保留在备份目录，请勿重复操作", "error.repo.state"); }
      }
      throw error;
    } finally { if (!recoveryFailed) await fs.rm(stage, { recursive: true, force: true }); }
```

</details>

**依据 3 · 源码核查**：[src/repositories.ts:394-416](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/repositories.ts#L394-L416)

需按当前目标核对未完成记录或恢复收据。

<details>
<summary>查看原文（23行）</summary>

```text
  async function recoverPending(loaded?: RepositoryState) {
    catalogWarnings = [];
    const data = loaded ?? await read(); let recovered = false;
    const recoveredCatalogIds: string[] = [];
    const recoveredInstallIds: string[] = [];
    const restoredIds: string[] = [];
    const registered = requestIndex().registered;
    for (const record of data.installs.filter(item => item.trashId && item.uninstallFingerprint && !item.restoreFingerprint)) {
      const id = record.trashId!;
      const occupied = data.installs.some(other => other !== record && !other.trashId && (other.root || "dsh") === (record.root || "dsh") && (other.workspace ?? null) === (record.workspace ?? null) && other.name.toLowerCase() === record.name.toLowerCase());
      if (!occupied && await absentTrashPath(join(trashRootPath(), id)) && await absentTrashPath(join(trashRootPath(), `.stage-${id}`)) && await matches(record, record.uninstallFingerprint, registered, await indexedFor(record))) {
        delete record.trashId; delete record.uninstallFingerprint;
        for (const item of catalogRecords(data).filter(item => item.trashId === id)) delete item.trashId;
        recovered = true; recoveredInstallIds.push(`${record.id}:${record.path}`);
      }
    }
    for (const record of data.installs.filter(record => !record.complete && !record.trashId)) {
      if (await matches(record, signature(record.files), registered, await indexedFor(record))) { record.complete = true; recovered = true; recoveredInstallIds.push(`${record.id}:${record.path}`); }
    }
    for (const record of data.installs.filter(record => record.trashId && record.restoreFingerprint)) {
      // Intent or Trash absence alone cannot authorize a same-name replacement.
      // Require the atomic successful-restore receipt and exact restored files.
      if (await hasRestoreReceipt(record) && await matches(record, record.restoreFingerprint, registered, await indexedFor(record))) {
```

</details>

**依据 4 · 源码核查**：[src/repository-updates.ts:227-248](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/repository-updates.ts#L227-L248)

批量逐项执行和回报，各项可失败。

<details>
<summary>查看原文（22行）</summary>

```text
    updateMany: (input: { items?: BulkUpdateItem[] }) => serialize(async () => {
      const rawItems = bulkItems(input, "批量更新");
      const data = await read();
      const results: BulkReplaceResult[] = new Array(rawItems.length);
      const seen = new Set<string>();
      for (const [slot, raw] of rawItems.entries()) {
        const id = typeof raw.id === "string" ? raw.id : "";
        const path = typeof raw.path === "string" ? raw.path : "";
        const rollback = raw.rollback === true;
        const duplicate = JSON.stringify([id, path, raw.root ?? null, typeof raw.workspace === "string" ? raw.workspace : null, rollback]);
        if (seen.has(duplicate)) { results[slot] = { id, path, rollback, ok: false, error: "重复的更新项", code: "error.repo.duplicate" }; continue; }
        seen.add(duplicate);
        try {
          const outcome = await replace({ ...(raw as unknown as SkillRequest), rollback }, rollback, data);
          results[slot] = { id, path, rollback, ok: true, name: outcome.name, commit: outcome.commit };
        } catch (caught) { const error = caught as CodedError;
          results[slot] = { id, path, rollback, ok: false, error: error.message, code: String(error.code || "error.repo.invalid"), params: error.params };
        }
      }
      return { results };
    }),
  };
```

</details>

#### 缺口

- 未验证断电、两个宿主并写及跨卷恢复。
  **影响**：大范围更新可能需要人工比对未完成记录。
  **进一步探讨**：在临时预设用可丢弃的两项更新和模拟写入失败核对应答与备份。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样以一次可撤回的更新验收宿主版本、审批与管理成本？

**研究主题**：效果与总成本、采用判断、缺陷与关键质疑

#### 完整回答

先核对包声明的宿主服务版本和官方说明，再在隔离预设导入一份已审阅文本。将来源提交、目标目录、安装结果和 Agent 实际 list/get 结果对照，再尝试停用和回退。包内 create_skill 是面向用户明确请求的工具，受宿主 pre-execute 与沙箱策略约束，管理员点击管理操作需要另按连接通道核对权限。与直接手工复制相比，登记和预览可减少重复核对，但配置托管、审阅内容及更新失败的恢复仍由用户承担。网络、缓存、备份资源和人工时间均未实测。来源内容或工作区落点不明时暂停写入，使用本机备份并回原有目录流程。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:74-85](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/package.json#L74-L85)

声明本版 DSH 主依赖范围。

<details>
<summary>查看原文（12行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/cordis": ">=4.0.1 <5.0.0",
    "@deepseek-ai/dsh-client-locale": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-client-ui-primitives": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-client-ui-slots": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-host-webserver": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-session": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-skill": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-tools": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-web-app": ">=0.2.2-rc.1 <0.3.0-0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
```

</details>

**依据 2 · 源码核查**：[src/index.ts:506-529](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L506-L529)

仅有宿主 tools 服务时注册创建工具并更新状态。

<details>
<summary>查看原文（24行）</summary>

```text
  if (ctx.tools && typeof ctx.tools.register === "function") {
    ctx.effect(() => ctx.tools!.register({
      name: "create_skill",
      description: "Create a new local DSH skill in DSH_HOME/skills. Use only when the user explicitly asks to create or save a reusable skill.",
      parameters: {
        type: "object",
        properties: {
          name: { type: "string", description: "Skill name; it will be normalized to kebab-case." },
          description: { type: "string", description: "A concise routing description for when to use the skill." },
          body: { type: "string", description: "Markdown instructions that form the skill body." },
        },
        required: ["name", "description", "body"],
        additionalProperties: false,
      },
      output: {
        schema: { type: "object" },
        render: (_args, value) => [{ type: "text", text: value && value.ok === false ? `Skill creation failed${typeof value.code === "string" ? ` (${value.code})` : ""}.` : `Created DSH skill ${value.name} at ${value.path}` }],
      },
      async execute(args) {
        return enqueueMutation(async () => {
          const result = await createSkill(args, log);
          if (!result || result.ok !== false) afterWrite();
          return result;
        });
```

</details>

**依据 3 · 源码核查**：[src/index.ts:535-549](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L535-L549)

在相应宿主工具拦截存在时请求审批。

<details>
<summary>查看原文（15行）</summary>

```text
    if (typeof ctx.on === "function") {
      const registerPreExecute = () => ctx.on!("tools/pre-execute", (exec, next) => {
        if (exec && exec.name === "create_skill") {
          if (isDangerFullAccess(ctx, exec)) return next();
          return Promise.resolve({
            kind: "ask",
            reason: "Create a new skill under DSH_HOME/skills",
            displayReason: {
              en: "Create a new skill under DSH_HOME/skills",
              zh: "在 DSH_HOME/skills 目录下创建新技能",
            },
          });
        }
        return next();
      });
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.zh-CN.md:3-8](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/CHANGELOG.zh-CN.md#L3-L8)

作者记录 0.2.3-alpha.3 支持。

```text
## [1.5.6] - 2026-11-29

### DeepSeek Harness 0.2.3-alpha.3 官方宿主兼容

- **支持 DeepSeek Harness 0.2.3-alpha.3 官方宿主**：完成对最新官方宿主 `0.2.3-alpha.3` 的适配与兼容性验证（兼容 `0.2.2-rc.1` 至 `0.2.3-alpha.3`），确保在最新 Web 与桌面端宿主下稳定管理技能。
- **支持矩阵文档与运行环境验证完善**：同步更新随包发布的宿主兼容说明，并强化多宿主兼容检查与新版 Node.js 运行环境下的自动化验证可靠性。
```

#### 缺口

- 未取得实际宿主版本矩阵、审批策略与项目更新完整结果。
  **影响**：暂只建议最小规模试用。
  **进一步探讨**：以固定技能、宿主与预设对照人工和插件路径，保留权限与回退日志。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否把更新预览、来源记录和实际 Agent 可见性组成可验证验收？

**研究主题**：新假设与验证

#### 完整回答

现有更新摘要只绑定目标及文件，provider 有单独的解析和缓存生命周期。可提出待验证的按项目验收记录，把来源提交、已写摘要、恢复收据和目标 Agent 的最终读取并列。用成功更新、同名冲突和故障回退三类固定样本，比较错误调用及人工复核时间；若汇报与 Agent 实际读取不一致或成本始终超过手工，应仅保留来源记录而不自动将调用状态标记生效。

#### 证据与依据

**依据 1 · 源码核查**：[src/repository-updates.ts:128-138](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/repository-updates.ts#L128-L138)

预览基线覆盖摘要和本地修改。

<details>
<summary>查看原文（11行）</summary>

```text
        entries = Object.fromEntries(Object.entries(archive).filter(([p]) => p.startsWith(prefix)).map(([p, bytes]) => [p.slice(prefix.length), bytes]));
        if (signature(fileIndex(entries)) !== signature(next)) throw failure("下载内容与预览版本不同，请重新检查更新");
      }
    }
    const token = hash(JSON.stringify({ id, path, root: record.root || "dsh", workspace: record.workspace ?? null, commit, current, next, rollback: input.rollback === true }));
    return { data, record, target, entries, next, current, token, commit, localModified: signature(current) !== signature(record.files), changes: changesBetween(current, next) };
  }
  async function replace(input: SkillRequest, rollback = false, sharedData?: Awaited<ReturnType<typeof read>>) {
    const plan = await prepare({ ...input, rollback }, true, sharedData);
    if (typeof input.token !== "string" || input.token !== plan.token) throw failure("文件或版本已变化，请重新预览");
    if (plan.localModified && input.overwrite !== true) throw failure("存在本地修改，请确认备份后替换", "error.repo.modified");
```

</details>

**依据 2 · 源码核查**：[src/index.ts:331-346](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/index.ts#L331-L346)

候选和正文的实际结果由 provider 独立解释。

<details>
<summary>查看原文（16行）</summary>

```text
function externalSkillProvider(
  control: ProviderControl,
  invalidators: Set<() => void>,
  hostCtx?: HostContext,
  agentCtx?: unknown,
) {
  invalidators.add(control.invalidate);
  if (control.signal && typeof control.signal.addEventListener === "function") {
    control.signal.addEventListener("abort", () => {
      invalidators.delete(control.invalidate);
    }, { once: true });
  }
  return {
    name: "dsh-skills-manager-external",
    list: async (options?: ScopeOptions) => listProviderCandidates(await resolveAgentPresetScope(hostCtx, agentCtx, options)),
    get: async (candidate: ProviderCandidate, options?: ScopeOptions) => getProviderSkill(candidate, await resolveAgentPresetScope(hostCtx, agentCtx, options)),
```

</details>

**依据 3 · 源码核查**：[src/repositories.ts:410-416](https://github.com/MichengAI/dsh-skills-manager/blob/3c1ad1317ca542c76155ada085cadbc6d1708f2b/src/repositories.ts#L410-L416)

恢复要比较记录与磁盘内容。

```text
    for (const record of data.installs.filter(record => !record.complete && !record.trashId)) {
      if (await matches(record, signature(record.files), registered, await indexedFor(record))) { record.complete = true; recovered = true; recoveredInstallIds.push(`${record.id}:${record.path}`); }
    }
    for (const record of data.installs.filter(record => record.trashId && record.restoreFingerprint)) {
      // Intent or Trash absence alone cannot authorize a same-name replacement.
      // Require the atomic successful-restore receipt and exact restored files.
      if (await hasRestoreReceipt(record) && await matches(record, record.restoreFingerprint, registered, await indexedFor(record))) {
```

#### 缺口

- 端到端同一验收对象没有实现或测量。
  **影响**：改善是否超过人工记录未知。
  **进一步探讨**：在相同可回退技能和两个预设上重复对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
