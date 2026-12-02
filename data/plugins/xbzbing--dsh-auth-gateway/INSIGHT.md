# DSH Web 登录网关

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[93a1ff0](https://github.com/xbzbing/dsh-auth-gateway/tree/93a1ff06ed8abb795e53002dca47fa658afc0017)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xbzbing/dsh-auth-gateway) [![npm 30d 2,327](https://img.shields.io/static/v1?label=npm+30d&message=2%2C327&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gateway) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auth-gateway)
<!-- END META -->

> **功能**：组件为 DSH Web 增加登录和部署端的认证入口。

> **亮点**：组件为 DSH Web 增加登录和部署端的认证入口。 [Q01](#research-q01)

> **主要限制**：撤权对活动访问与重启后的影响未知。[Q02](#research-q02)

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
  - [Q01 · 何时需考虑独立前置登录？](#detail-section-11)
  - [Q02 · 启动失败和会话边界怎样区分？](#detail-section-12)
  - [Q03 · 如何验收和退出部署？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：负责 DSH Web 部署的管理员

依靠原宿主和外层代理防护。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 部署边界 | 代理与登录 | 需验证所有正式入口和版本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 受控代理和 DSH Web | 必需 | 接入能力 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 检查认证、退出和原边界 | 核实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 宿主已有资源 | 配置、运行和复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用途 | 源码有对应链路 | 实际收益未测 |

> **思考**：撤权对活动访问与重启后的影响未知。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：组件为 DSH Web 增加登录和部署端的认证入口。 [Q01](#research-q01)

当官方认证 Provider 无法注册时，新版宿主接线明确拒绝开始监听。旧宿主使用独立兼容面，需另核现有认证和网关布置。网关会话为内存状态，有单独到期与清理。生产采用应先明确版本、日志权限、代理及 TLS，而后观察现有连接是否受影响。

<a id="detail-section-5"></a>

### 1.4 主要限制

撤权对活动访问与重启后的影响未知。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

若保护路径或代理边界无法复核，就回已验证的原宿主入口。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、lib/auth.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：先在隔离 Web 配置检查登录、退出、用户可撤权限和外层代理可访问性，记录原生服务基线。卸载后核网关停止、原边界仍有效及审计正常收尾。若意外暴露或认证链不确定，就停止试用。

**分析版本**

- **仓库**：[xbzbing/dsh-auth-gateway](https://github.com/xbzbing/dsh-auth-gateway)
- **版本号**：0.9.0（[固定提交 93a1ff0](https://github.com/xbzbing/dsh-auth-gateway/tree/93a1ff06ed8abb795e53002dca47fa658afc0017)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比正式部署基线，检查端口、认证与审计状态。[Q03](#research-q03)

先在隔离 Web 配置检查登录、退出、用户可撤权限和外层代理可访问性，记录原生服务基线。卸载后核网关停止、原边界仍有效及审计正常收尾。若意外暴露或认证链不确定，就停止试用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 24 | 3498 | — | — | 58033 |
| .mjs | source | 7 | 1152 | 594 | 495 | — |
| .js | source | 32 | 8679 | 5654 | 2728 | — |
| .jsx | source | 8 | 1105 | 822 | 252 | — |
| .mjs | test | 23 | 6958 | 5375 | 943 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/xbzbing/dsh-auth-gateway/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH Web 登录网关的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 何时需考虑独立前置登录？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要在管理范围内对 DSH Web 增加部署端登录的管理员，可以试验其首次设置和 OTP 支持。入口覆盖取决于外部地址、内部侦听和所有代理路径，不能用登录页面出现替代保护验收。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-10](https://github.com/xbzbing/dsh-auth-gateway/blob/93a1ff06ed8abb795e53002dca47fa658afc0017/cordis.patch.yml#L3-L10)

补丁声明两层职责。

```text
# Mounted as a bundle layer (package.json "dsh.bundle"), applied after
# dsh-base / dsh-web-app. Two effects:
#
#   1. Move the real webserver to a loopback-only internal port. This is the
#      security-critical half of the design: with host 127.0.0.1 the internal
#      port is unreachable from other machines, so the login gateway (which
#      owns the external port) is the only way in.
#   2. Insert the login gateway plugin itself.
```

**依据 2 · 源码核查**：[index.js:294-304](https://github.com/xbzbing/dsh-auth-gateway/blob/93a1ff06ed8abb795e53002dca47fa658afc0017/index.js#L294-L304)

OTP 审计类别和网关启动。

<details>
<summary>查看原文（11行）</summary>

```text
      'otp-enabled': '启用 OTP 成功',
      'otp-enable-failed': '启用 OTP 失败',
      'otp-disabled': '禁用 OTP 成功',
      'otp-disable-failed': '禁用 OTP 失败',
    }[kind] ?? kind
    ctx.logger.info('[dsh-auth-gateway] %s ip=%s%s', label, ip, detail)
    auditLog.append(payload)
  }

  // Fail loud on a taken port (misconfiguration), like the webserver does.
  await gateway.start()
```

</details>

#### 缺口

- 外部入口的实际覆盖未知
  **影响**：可能存在仍未纳入保护的部署流量
  **进一步探讨**：从授权管理网段核各正式入口未认证与已认证行为

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动失败和会话边界怎样区分？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

当官方认证 Provider 无法注册时，新版宿主接线明确拒绝开始监听。旧宿主使用独立兼容面，需另核现有认证和网关布置。网关会话为内存状态，有单独到期与清理。生产采用应先明确版本、日志权限、代理及 TLS，而后观察现有连接是否受影响。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:132-140](https://github.com/xbzbing/dsh-auth-gateway/blob/93a1ff06ed8abb795e53002dca47fa658afc0017/index.js#L132-L140)

Provider 未注册会明确停止。

```text
  if (upstreamCredential !== undefined) {
    const registered = await registerGatewayProvider(ctx, upstreamCredential)
    if (!registered) {
      throw new Error(
        'dsh-auth-gateway: connection.authentication provider registration timed out (10s) — on dsh >= 0.2.3 '
        + 'every forwarded request would be rejected 401 by the upstream, so the gateway refuses to start in '
        + 'that state. Check that Connection is loaded and healthy, then restart.',
      )
    }
```

**依据 2 · 源码核查**：[lib/auth.js:47-67](https://github.com/xbzbing/dsh-auth-gateway/blob/93a1ff06ed8abb795e53002dca47fa658afc0017/lib/auth.js#L47-L67)

按到期删除和清理会话。

<details>
<summary>查看原文（21行）</summary>

```text
  /** True when the token exists and has not expired; lazy-expires. */
  isValid(token) {
    if (token === undefined) return false
    const session = this.sessions.get(token)
    if (session === undefined) return false
    if (session.expiresAt <= Date.now()) {
      this.sessions.delete(token)
      return false
    }
    return true
  }

  /** Drop one token (logout). */
  revoke(token) {
    this.sessions.delete(token)
  }

  /** Drop every token (password change). */
  revokeAll() {
    this.sessions.clear()
  }
```

</details>

#### 缺口

- 撤权对活动访问与重启后的影响未知
  **影响**：登录成功只证明一条路径
  **进一步探讨**：核到期、退出、重启与未授权尝试的正常回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验收和退出部署？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先在隔离 Web 配置检查登录、退出、用户可撤权限和外层代理可访问性，记录原生服务基线。卸载后核网关停止、原边界仍有效及审计正常收尾。若意外暴露或认证链不确定，就停止试用。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:335-340](https://github.com/xbzbing/dsh-auth-gateway/blob/93a1ff06ed8abb795e53002dca47fa658afc0017/index.js#L335-L340)

停止网关并刷新审计写入。

```text
  ctx.effect(() => async () => {
    await gateway.close()
    // Graceful shutdown drains in-flight audit writes; a hard crash can
    // still lose the single line that was being written.
    await auditLog.flush()
  }, 'dsh-auth-gateway: gateway listen')
```

**依据 2 · 源码核查**：[cordis.patch.yml:3-10](https://github.com/xbzbing/dsh-auth-gateway/blob/93a1ff06ed8abb795e53002dca47fa658afc0017/cordis.patch.yml#L3-L10)

设计依赖两层入口。

```text
# Mounted as a bundle layer (package.json "dsh.bundle"), applied after
# dsh-base / dsh-web-app. Two effects:
#
#   1. Move the real webserver to a loopback-only internal port. This is the
#      security-critical half of the design: with host 127.0.0.1 the internal
#      port is unreachable from other machines, so the login gateway (which
#      owns the external port) is the only way in.
#   2. Insert the login gateway plugin itself.
```

#### 缺口

- 现场外部流量和日志完整性未查
  **影响**：退出可能影响访问而非授权本身
  **进一步探讨**：比正式部署基线，检查端口、认证与审计状态

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
