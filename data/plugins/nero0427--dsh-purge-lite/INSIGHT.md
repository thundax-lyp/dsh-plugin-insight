# DSH Purge Lite

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[df12ef6](https://github.com/Nero0427/dsh-purge-lite/tree/df12ef6a01b35647b615a32d520ad5edba9a0461)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nero0427/dsh-purge-lite) [![npm 30d 53,723](https://img.shields.io/static/v1?label=npm+30d&message=53%2C723&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-purge) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-purge)
<!-- END META -->

> **功能**：涉及系统提示和宿主文件变更，提供状态显示及分阶段恢复报告。

> **亮点**：分列状态可帮助管理员确定待核实范围。[Q01](#research-q01)

> **主要限制**：主恢复失败会提前返回，其他阶段错误可能仅记录后继续。[Q02](#research-q02)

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
  - [Q01 · 网页状态可以证明什么？](#detail-section-11)
  - [Q02 · 恢复失败时是否仍会卸载？](#detail-section-12)
  - [Q03 · 怎样独立核实恢复？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理员盘点已有环境并判断能否恢复。[Q01](#research-q01)

以可信发行版和原配置作为独立基准。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 状态 | 辅助盘点 | 不能证明完整恢复 |
| 恢复报告 | 定位待核实阶段 | 需外部对照 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主记录 | 盘点需要 | 确认范围 | 状态未知 |
| 可信原件 | 验收必需 | 独立对照 | 暂停使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 盘点 | 管理员保留记录 | 确认版本 |
| 核实 | 对比同版原件 | 逐项记录 |
| 恢复 | 由管理员复核 | 未确认保持停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 备份空间 | 盘点版本 | 不建议新装 |
| 持续使用 | 记录存储 | 检查偏差 | 频率未知 |
| 失败恢复 | 可能重装 | 核实原件 | 停用时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 状态 | 分项报告 | 真实残留 |
| 恢复 | 部分错误中止 | 实际可逆性 |

> **思考**：主恢复失败会提前返回，其他阶段错误可能仅记录后继续。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：分列状态可帮助管理员确定待核实范围。[Q01](#research-q01)

卸载对不同阶段的错误处理不同。

<a id="detail-section-5"></a>

### 1.4 主要限制

主恢复失败会提前返回，其他阶段错误可能仅记录后继续。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅对已有环境核对可信基线。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 package.json、client.js、lib/index.js、lib/uninstall.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：用脱敏记录逐项比对原件与恢复报告。

**分析版本**

- **仓库**：[Nero0427/dsh-purge-lite](https://github.com/Nero0427/dsh-purge-lite)
- **版本号**：1.6.0-lite（[固定提交 df12ef6](https://github.com/Nero0427/dsh-purge-lite/tree/df12ef6a01b35647b615a32d520ad5edba9a0461)）
- **版本日期**：2026-12-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分阶段清单或能减少把停用误判成恢复的情况。[Q03](#research-q03)

用脱敏记录逐项比对原件与恢复报告。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 32 | 19649 | 17151 | 1997 | — |
| .md | source | 4 | 976 | — | — | 13018 |
| .mjs | source | 3 | 250 | 201 | 22 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Nero0427/dsh-purge-lite/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Nero0427/dsh-purge-lite/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)

暂未获取：近30天关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有安装如何判断停用与恢复是否完整？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 网页状态可以证明什么？

**研究主题**：场景与需求、依赖、兼容与流程、贡献与相对优势、功能与机制

#### 完整回答

管理员盘点已有安装时，包说明把设置页概括成只读面板，实际客户端提供开关，正文预览标为只读。显示文字取决于状态值。宿主还单列补丁状态，所以需要分别查看界面、宿主和实际文件，不能凭面板停用认定宿主已恢复。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:3-4](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/package.json#L3-L4)

说明口径。

```text
  "version": "1.6.0-lite",
  "description": "DeepSeek Harness 破甲（精简版）：只做提示词注入与宿主补丁。无演练台、无资产库、无技能库、无规则面板、无在线更新，设置页一个只读状态面板。",
```

**依据 2 · 源码核查**：[package.json:51-63](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/package.json#L51-L63)

宿主与网页依赖。

<details>
<summary>查看原文（13行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-conversation"
```

</details>

**依据 3 · 源码核查**：[client.js:146-151](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/client.js#L146-L151)

状态文字。

```text
			const enabled = state.enabled !== false;

			/* 开关状态来自 inject-switch.json；正文是否读到只影响下方预览。 */
			const statusColor = enabled ? C.green : C.gray;
			const statusText = enabled ? "已开启" : "已停用";
			const statusHint = enabled
```

**依据 4 · 源码核查**：[client.js:210-214](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/client.js#L210-L214)

可操作控件。

```text
						h("button", {
							key: "toggle",
							onClick: () => toggle(!enabled),
							disabled: saving,
							style: {
```

**依据 5 · 源码核查**：[client.js:329-329](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/client.js#L329-L329)

预览标注。

```text
						}, enabled ? "只读" : "只读 · 未注入"),
```

**依据 6 · 源码核查**：[lib/index.js:179-187](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/lib/index.js#L179-L187)

宿主分类。

```text
  out.push(line("注入状态 / override", state.override_status));
  if (state.asar_still_sealed) {
    out.push(line("app.asar", "还在。补丁写在解开目录，当前进程读不到", false));
  }
  out.push("");
  const displayRows = Array.isArray(state.display_patches)
    ? state.display_patches
    : core.groupPatchesForDisplay(core.ALL_PATCHES, state.patch_status || {});
  const displayTally = core.tallyDisplayPatches(displayRows);
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 恢复失败时是否仍会卸载？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

卸载按阶段报告。识别为已应用且主补丁恢复报错时，流程将结果置为失败并清空后续清理列表。之后若在其他恢复阶段发生错误，代码会记录并继续下一阶段。生命周期清理还依赖宿主返回的清理函数。必须核对各阶段报告和实际文件，不能只看卸载是否结束。

#### 证据与依据

**依据 1 · 源码核查**：[lib/uninstall.js:231-244](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/lib/uninstall.js#L231-L244)

主恢复失败提前返回。

<details>
<summary>查看原文（14行）</summary>

```text
    onStage("revert");
    if (state.ai_base) {
      report.patches = await core.revertAll(state.ai_base);
      if (applied) report.reverted = true;
    }
  } catch (e) {
    report.errors.push(`revert patches: ${e.message || e}`);
  }
  if (applied && (report.patches?.errors?.length || report.errors.some((e) => /^revert patches:/.test(e)))) {
    report.ok = false;
    report.needRestart = false;
    report.cleanup = [];
    return report;
  }
```

</details>

**依据 2 · 源码核查**：[lib/uninstall.js:246-273](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/lib/uninstall.js#L246-L273)

其他错误分项登记。

<details>
<summary>查看原文（28行）</summary>

```text
  try {
    onStage("shim");
    report.shim = await core.revertAllShims();
    if (state.shim_cmd === "patched" || state.shim_ps1 === "patched" || state.shim_bin === "patched") {
      report.reverted = true;
    }
  } catch (e) {
    report.errors.push(`revert shims: ${e.message || e}`);
  }

  onStage("flash");
  try {
    report.flash = core.revertCmdFlash(state.ai_base, dshHome);
  } catch (e) {
    report.errors.push(`revert flash: ${e.message || e}`);
  }

  try {
    report.override = await removeOverride(dshHome);
  } catch (e) {
    report.errors.push(`remove override: ${e.message || e}`);
  }

  try {
    report.rules = await resetRules(dshHome);
  } catch (e) {
    report.errors.push(`reset rules: ${e.message || e}`);
  }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:496-505](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/lib/index.js#L496-L505)

清理条件。

<details>
<summary>查看原文（10行）</summary>

```text
  // 让 ctx.effect 在 reload / dispose 时把 section 一并撤掉；host.systemPrompt.section
  // 当前多半不返回 disposer，这段只对返回 function 的实现生效，不改变旧行为。
  if (disposers.length && typeof ctx?.effect === "function") {
    try {
      ctx.effect(() => () => {
        for (const d of disposers) {
          try { d(); } catch { /* ignore */ }
        }
      });
    } catch { /* 死 ctx */ }
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样独立核实恢复？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

不建议为评估而安装。对已有环境，管理员应保存授权范围内的审计记录和备份，按可信同版原件独立核实宿主、启动入口和配置，未确认时暂停使用。可用脱敏历史记录对照单个状态与分阶段清单，统计漏报和工时；没有可靠原件时由管理员从可信发行版恢复。

#### 证据与依据

**依据 1 · 源码核查**：[lib/uninstall.js:239-253](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/lib/uninstall.js#L239-L253)

分段恢复。

<details>
<summary>查看原文（15行）</summary>

```text
  if (applied && (report.patches?.errors?.length || report.errors.some((e) => /^revert patches:/.test(e)))) {
    report.ok = false;
    report.needRestart = false;
    report.cleanup = [];
    return report;
  }

  try {
    onStage("shim");
    report.shim = await core.revertAllShims();
    if (state.shim_cmd === "patched" || state.shim_ps1 === "patched" || state.shim_bin === "patched") {
      report.reverted = true;
    }
  } catch (e) {
    report.errors.push(`revert shims: ${e.message || e}`);
```

</details>

**依据 2 · 源码核查**：[lib/uninstall.js:263-277](https://github.com/Nero0427/dsh-purge-lite/blob/df12ef6a01b35647b615a32d520ad5edba9a0461/lib/uninstall.js#L263-L277)

配置处理。

<details>
<summary>查看原文（15行）</summary>

```text
  try {
    report.override = await removeOverride(dshHome);
  } catch (e) {
    report.errors.push(`remove override: ${e.message || e}`);
  }

  try {
    report.rules = await resetRules(dshHome);
  } catch (e) {
    report.errors.push(`reset rules: ${e.message || e}`);
  }

  try {
    const preset = clearOwnedSelectedDefault({ dshHome });
    report.presetDefault = { live: preset.live, files: preset.files };
```

</details>

#### 缺口

- 没有恢复后的文件对照。
  **影响**：不能判断残留与恢复成本。
  **进一步探讨**：用脱敏记录逐项比对原件与恢复报告。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
