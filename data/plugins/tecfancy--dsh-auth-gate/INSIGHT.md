# DSH Auth Gate

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[625a694](https://github.com/TecFancy/dsh-auth-gate/tree/625a694e15a5eed213cc152eee878f9b34abad06)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TecFancy/dsh-auth-gate) [![npm 30d 6,055](https://img.shields.io/static/v1?label=npm+30d&message=6%2C055&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gate) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gate)
<!-- END META -->

> **功能**：为受管 DSH Web 部署挂载认证守卫和会话状态。

> **亮点**：为受管 DSH Web 部署挂载认证守卫和会话状态。 [Q01](#research-q01)

> **主要限制**：已经建立的连接状态需要另查。[Q02](#research-q02)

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
  - [Q01 · 独立认证守卫服务哪类部署？](#detail-section-11)
  - [Q02 · 会话域异常和撤销怎样影响请求？](#detail-section-12)
  - [Q03 · 怎样验收试用并安全退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要加强 DSH Web 访问授权的部署管理员

沿现有提供方或已验证的受管网关。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 访问控制 | 在受管宿主上检查访问 | 须核全部正式入口 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Web 与受控部署 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 兼容 DSH Web 与受控部署 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 为受管 DSH Web 部署挂载认证守卫和会话状态。 | 实际收益未测 |

> **思考**：已经建立的连接状态需要另查。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：为受管 DSH Web 部署挂载认证守卫和会话状态。 [Q01](#research-q01)

持久会话域完成设置后才发布 store，初始化错误单独记录，相关请求拒绝。口令模式可挂禁用用户会话巡检，实际撤销延迟由巡检与当前会话状态决定。仍须核宿主、代理和正常客户端兼容。

<a id="detail-section-5"></a>

### 1.4 主要限制

已经建立的连接状态需要另查。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

管理 DSH Web 的部署人员可在隔离服务观察。相比只依赖已有宿主入口，插件增加守卫自检和会话失效机制。若代理、拒绝行为或退出恢复不符，就回已验收的原入口。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：在隔离管理员环境核 Web 登录、退出、失效和路由自检，保持原部署认证仍可用。停用后核守卫撤回而原入口未意外变化，实际授权和身份记录分别复查。

**分析版本**

- **仓库**：[TecFancy/dsh-auth-gate](https://github.com/TecFancy/dsh-auth-gate)
- **版本号**：0.25.1（[固定提交 625a694](https://github.com/TecFancy/dsh-auth-gate/tree/625a694e15a5eed213cc152eee878f9b34abad06)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照启停前的部署入口和审计记录。[Q03](#research-q03)

在隔离管理员环境核 Web 登录、退出、失效和路由自检，保持原部署认证仍可用。停用后核守卫撤回而原入口未意外变化，实际授权和身份记录分别复查。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 185 | 26898 | — | — | 332843 |
| .js | source | 145 | 19359 | 15806 | 3837 | — |
| .mjs | source | 26 | 11627 | 7789 | 3191 | — |
| .ts | source | 178 | 19132 | 13660 | 4269 | — |
| .ts | test | 217 | 33031 | 28746 | 1725 | — |
| .tsx | test | 27 | 5043 | 4219 | 308 | — |
| .tsx | source | 18 | 2801 | 2220 | 446 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/TecFancy/dsh-auth-gate/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/TecFancy/dsh-auth-gate/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/TecFancy/dsh-auth-gate/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：为受管 DSH Web 部署挂载认证守卫和会话状态。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 独立认证守卫服务哪类部署？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件在 DSH Web 的服务端挂载认证守卫，管理员可按部署核已授权会话。启动会执行包裹一致性检查，发现入口未包裹会失败。页面出现不证明所有路径已纳入访问控制。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:285-293](https://github.com/TecFancy/dsh-auth-gate/blob/625a694e15a5eed213cc152eee878f9b34abad06/src/index.ts#L285-L293)

宿主守卫真正装入。

```text
  const unwrap = guard.wrapServer(
    server,
    () => auth.gate,
    log,
    wireTelemetry(ctx, config),
    makeRebridge(ctx, config, log),
    fallbackAuth,
  );
  ctx.effect(() => unwrap, "dsh-auth-gate: guard unwrap");
```

**依据 2 · 源码核查**：[src/index.ts:317-321](https://github.com/TecFancy/dsh-auth-gate/blob/625a694e15a5eed213cc152eee878f9b34abad06/src/index.ts#L317-L321)

自检失败中止。

```text
  const failures = guard.assertGuarded(server);
  if (failures.length > 0) {
    for (const failure of failures) log.error(`unwrapped entry: ${failure}`);
    throw new Error(`dsh-auth-gate: guard self-check failed: ${failures.join(", ")}`);
  }
```

#### 缺口

- 实际端点和代理覆盖未测
  **影响**：入口状态可能与服务部署不同
  **进一步探讨**：在受控拓扑核批准和拒绝两类请求日志

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话域异常和撤销怎样影响请求？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

持久会话域完成设置后才发布 store，初始化错误单独记录，相关请求拒绝。口令模式可挂禁用用户会话巡检，实际撤销延迟由巡检与当前会话状态决定。仍须核宿主、代理和正常客户端兼容。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:156-177](https://github.com/TecFancy/dsh-auth-gate/blob/625a694e15a5eed213cc152eee878f9b34abad06/src/index.ts#L156-L177)

实际会话域发布及失败处理。

<details>
<summary>查看原文（22行）</summary>

```text
        if (closed) {
          void Promise.resolve(domain.close()).catch(() => undefined);
          return;
        }
        try {
          const store = new SessionStore(domain.table("sessions"));
          published = store;
          auth.sessions = store;
          onReady?.(store);
          log.info("session domain opened: dsh_auth_sessions");
        } catch (error) {
          log.error(
            `session domain setup failed: ${reasonOf(error)} (every session-gated request is denied)`,
          );
          void Promise.resolve(domain.close()).catch(() => undefined);
        }
      },
      (error: unknown) => {
        log.error(
          `session domain open failed: ${reasonOf(error)} (every session-gated request is denied until the plugin restarts)`,
        );
      },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:267-275](https://github.com/TecFancy/dsh-auth-gate/blob/625a694e15a5eed213cc152eee878f9b34abad06/src/index.ts#L267-L275)

周期撤销配置。

```text
  if (config.mode === "password" && config.revokeSweepMs > 0) {
    const sweeper = new DisabledSessionSweeper({
      sessions: () => auth.sessions,
      loadUsers: () => loadUsersFile(usersPath),
      intervalMs: config.revokeSweepMs,
      log,
    });
    ctx.effect(() => sweeper.start(), "dsh-auth-gate: disabled session sweeper");
  }
```

#### 缺口

- 会话撤销延迟和旧版兼容未执行
  **影响**：已经建立的连接状态需要另查
  **进一步探讨**：以已授权测试账户核失效提示、断开和重启后的状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验收试用并安全退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

在隔离管理员环境核 Web 登录、退出、失效和路由自检，保持原部署认证仍可用。停用后核守卫撤回而原入口未意外变化，实际授权和身份记录分别复查。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:285-293](https://github.com/TecFancy/dsh-auth-gate/blob/625a694e15a5eed213cc152eee878f9b34abad06/src/index.ts#L285-L293)

守卫卸载回调。

```text
  const unwrap = guard.wrapServer(
    server,
    () => auth.gate,
    log,
    wireTelemetry(ctx, config),
    makeRebridge(ctx, config, log),
    fallbackAuth,
  );
  ctx.effect(() => unwrap, "dsh-auth-gate: guard unwrap");
```

**依据 2 · 源码核查**：[src/index.ts:317-321](https://github.com/TecFancy/dsh-auth-gate/blob/625a694e15a5eed213cc152eee878f9b34abad06/src/index.ts#L317-L321)

启动自检边界。

```text
  const failures = guard.assertGuarded(server);
  if (failures.length > 0) {
    for (const failure of failures) log.error(`unwrapped entry: ${failure}`);
    throw new Error(`dsh-auth-gate: guard self-check failed: ${failures.join(", ")}`);
  }
```

#### 缺口

- 实际代理、TLS 和退出未运行
  **影响**：缺少原入口对照会增加排障风险
  **进一步探讨**：对照启停前的部署入口和审计记录

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
