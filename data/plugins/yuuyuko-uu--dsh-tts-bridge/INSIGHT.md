# DSH TTS Bridge

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[d0cbbd5](https://github.com/Yuuyuko-uu/dsh-tts-bridge/tree/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54)

<!-- BEGIN META -->
[![GitHub ★ 271](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=271&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yuuyuko-uu/dsh-tts-bridge) [![npm 30d 11,831](https://img.shields.io/static/v1?label=npm+30d&message=11%2C831&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tts-bridge) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-tts-bridge)
<!-- END META -->

> **功能**：从 DSH 控制浏览器朗读公开回复，更新时区分管理结果与实际加载。

> **亮点**：[Q01](#research-q01) 从回复直接进入受限播放队列。

> **主要限制**：[Q02](#research-q02) 文本出站、语音和更新回执如何确认？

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
  - [Q01 · 旧朗读链是否改变，适合听哪类回复？](#detail-section-11)
  - [Q02 · 回环保护和新版管理更新分别保护什么？](#detail-section-12)
  - [Q03 · 何时用公开内容观察，怎样退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 切出 DSH 窗口后听一段公开回复。

复制原文使用系统朗读。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 听读 | 播放公开回复 | 网页账户和出站须核 |
| 管理 | 检查插件更新 | 实际版本独立核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与 Chromium 扩展 | 是 | 队列和控制 | 原文 |
| 受信配置及网页账户 | 是 | 复述与听读 | 系统朗读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用公开回复核声与文字 | 不作为逐字交付 |
| 退出 | 关闭扩展并核网页历史 | 回原文 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本地与网页资源 | 核数据和播放 | 用时未知 |
| 退出 | 外部历史独立管理 | 检查扩展及版本 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 听读 | 宿主队列及回执 | 准确率 |
| 更新 | 回执有分类 | 真实加载状态 |

> **思考**：[Q02](#research-q02) 文本出站、语音和更新回执如何确认？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 从回复直接进入受限播放队列。

本机队列、网页出站和宿主管理分开。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 文本出站、语音和更新回执如何确认？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 公开内容手动观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，网页复述、声音与宿主更新实际结果未验。

- 已检查：作者 README、包清单、源码路径 extension/content.js、extension/playback.js、lib/client.js、lib/index.js、lib/selfupdate.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包及扩展正常听读。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Yuuyuko-uu/dsh-tts-bridge](https://github.com/Yuuyuko-uu/dsh-tts-bridge)
- **版本号**：1.3.4（[固定提交 d0cbbd5](https://github.com/Yuuyuko-uu/dsh-tts-bridge/tree/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54)）
- **版本日期**：2026-11-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 发送前预览可能降低误发成本。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 405 | — | — | 5255 |
| .js | source | 10 | 4270 | 3576 | 483 | — |
| .mjs | source | 1 | 298 | 238 | 49 | — |
| .mjs | test | 6 | 1325 | 1199 | 70 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yuuyuko-uu/dsh-tts-bridge/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式旧 02060a151ade616cbc69a89a8dd63728417408d8 Q01–Q05 与固定 d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54。实际变更只在发行文件及更新代码，核对耳读及新增管理边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 旧朗读链是否改变，适合听哪类回复？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

桥在宿主队列把回复转换为可交给浏览器扩展的文字；填满时会丢旧项且有预处理。扩展依赖 DeepSeek 网页复述和浏览器播放，音频活动只支持近似判断，不能证明逐字完整。适合可复查公开内容的手动听读观察。 固定扩展将待朗读文字作为用户输入提交到网页。回应后触发网页朗读；收到停止任务时取消本地等待并尝试停止网页，找不到停止控制则在回执中说明。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:386-395](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/client.js#L386-L395)

注册设置及回复朗读入口

<details>
<summary>查看原文（10行）</summary>

```text

      slots.inject('settings.section', () =>
        slots.register({ name: 'settings.section', id: 'tts-bridge', order: 60, label: '朗读桥' }, 朗读桥页),
      )

      slots.inject('conversation.chat.assistant-actions', () =>
        slots.register({ name: 'conversation.chat.assistant-actions', id: 'tts-bridge', order: 30 }, ReadAction),
      )
    }

```

</details>

**依据 2 · 源码核查**：[lib/index.js:294-310](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/index.js#L294-L310)

文本清洗与队列长度

<details>
<summary>查看原文（17行）</summary>

```text
    const enqueue = (text, force, messageId) => {
      // ⚠⚠ 2026-10-12：这里过一道「去颜文字」（念的时候跳过 ✗→✓）
      const clean = 去颜文字(text)
      if (!clean) return false
      if (state.queue.length >= 6) state.queue.shift()
      state.queue.push({
        id: state.nextId++,
        text: clean,
        force: !!force,
        messageId: messageId ? String(messageId) : null,
        at: Date.now(),
        claimedBy: null,
        claimedAt: 0,
      })
      say('排队 ' + state.queue.length + ' 条：' + clean.slice(0, 40).replace(/\s+/g, ' '))
      return true
    }
```

</details>

**依据 3 · 源码核查**：[extension/content.js:1-6](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L1-L6)

扩展文档给出外部网页复述路径

```text
// DSH 朗读桥 · 页面端（跑在 chat.deepseek.com 上）
// 流程：取到一句话 → 输进对话框发出去 → 等 DeepSeek 复述完 → 点「朗读」→ 回执。
// 判断「发出去了没有」以「有没有新的回复」为准，不看输入框清没清空（那玩意儿不准）。
// 左下角小面板：只显示一行状态（双击它可以把诊断信息回传给宿主，排错用）。

;(() => {
```

**依据 4 · 源码核查**：[extension/playback.js:69-88](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/playback.js#L69-L88)

音频活动判断

<details>
<summary>查看原文（20行）</summary>

```text
      waited++
      if (o.onTick) o.onTick(waited)
      const audible = await o.askAudible()
      if (settled) return
      if (audible) {
        quiet = 0
        if (!reported) {
          reported = true
          status('出声了')
          await o.onPlaying(true)
        } else if (waited % 25 === 0) {
          // 心跳：告诉宿主「我还在响」，免得页面刷新后那边永远以为在响
          await o.onPlaying(true)
        }
        if (settled) return
        // 一出声不回执、不结束 —— 继续往下排下一拍，等它真念完
      } else {
        quiet++
        if (reported && quiet >= 3) {
          status('念完了')
```

</details>

**依据 5 · 源码核查**：[extension/content.js:541-563](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L541-L563)

公开内容的网页提交路径

<details>
<summary>查看原文（23行）</summary>

```text
    const payload = PREFIX + text
    const 我方词 = countRefusal(payload)

    input.focus()
    setNativeValue(input, payload)
    await sleep(250)
    check()

    key(input, 'keydown')
    key(input, 'keypress')
    key(input, 'keyup')
    await sleep(900)
    check()
    const clearedByEnter = readInput(input) !== payload
    if (!clearedByEnter) {
      const btn = findSendButton(input)
      if (btn) {
        btn.click()
        await sleep(900)
        check()
      }
    }
    const cleared = readInput(input) !== payload
```

</details>

**依据 6 · 源码核查**：[extension/content.js:611-619](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L611-L619)

触发网页朗读

```text
    scrollToBottom()
    const btn = await findReadButton(check)
    check()
    btn.click()
    await sleep(800)
    check()
    // 页面上出现「限额」这类提示只当备注，不当结论 ——
    // 它可能是之前留下的、也可能弹一下又好了。真正的结论看有没有出声。
    lastWarning = readWarning()
```

**依据 7 · 源码核查**：[extension/content.js:846-853](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L846-L853)

取消、尝试停止和可区分回执

```text
          const item = res.data.item
          if (item && item.stop) {
            const stopBase = curBase // 停止是哪个窝发的，回执就写回哪个
            cancelWanted = true
            if (curWait) curWait.cancel('已取消')
            const stopped = await stopReading()
            await ack(0, true, null, stopped ? '已停止' : '没找到停止按钮', stopBase)
            status = stopped ? '停了' : '没找到停止按钮'
```

#### 缺口

- 未试听或核页面环境
  **影响**：不能保证完整交付
  **进一步探讨**：只对照公开文本与原文

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 回环保护和新版管理更新分别保护什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

回环进程和浏览器扩展间的限制不构成本机不可信进程隔离。网页复述会发送预处理会话文本，网页账户侧保留须另核。新版更新在配置的管理保护通过后才处理，并翻译应用、重启和拒绝；无结果还能返回成功字段，不能据此认定新代码加载。 固定网页提交代码证实会话文字确实离开本机桥接段，停止控制不回收已经提交给网页的内容。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:811-820](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/index.js#L811-L820)

独立回环监听

<details>
<summary>查看原文（10行）</summary>

```text
                res.end(JSON.stringify({ ok: false, error: '出错了' }))
              } catch (error) {}
            })
          })
          服务器.once('error', () => resolve(null))
          服务器.listen(端口, '127.0.0.1', () => {
            const 地址 = 服务器.address()
            门牌 = (地址 && 地址.port) || 端口
            开着的.push(服务器)
            resolve(服务器)
```

</details>

**依据 2 · 源码核查**：[extension/content.js:1-6](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L1-L6)

扩展文档给出外部网页复述路径

```text
// DSH 朗读桥 · 页面端（跑在 chat.deepseek.com 上）
// 流程：取到一句话 → 输进对话框发出去 → 等 DeepSeek 复述完 → 点「朗读」→ 回执。
// 判断「发出去了没有」以「有没有新的回复」为准，不看输入框清没清空（那玩意儿不准）。
// 左下角小面板：只显示一行状态（双击它可以把诊断信息回传给宿主，排错用）。

;(() => {
```

**依据 3 · 源码核查**：[lib/selfupdate.mjs:194-214](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/selfupdate.mjs#L194-L214)

更新回执映射状态

<details>
<summary>查看原文（21行）</summary>

```text
  function 看装的结果(r) {
    if (!r) return { ok: true, 说: '宿主没回结果，可能已经在装了 —— 重启（或重载）一次 dsh 后看版本' }
    const 状态 = String(r.application || '')
    if (状态 === 'applied' || 状态 === 'overridden') return { ok: true, 说: '装好了' }
    if (状态 === 'restart-required') {
      return { ok: true, 说: '装好了，重启（或重载）一次 dsh 才生效' + (r.restartReason ? '（' + String(r.restartReason) + '）' : '') }
    }
    if (状态 === 'cancelled') return { ok: false, 说: '安装被取消了（已恢复原来的文件）' }
    const 码 = String((r.error && r.error.code) || '')
    const 诊断 = r.error && r.error.diagnostic ? '：' + String(r.error.diagnostic) : ''
    if (码 === 'already-installed') {
      // 有 HMR 时 installBundle 会在 pnpm 之前就拒掉「已安装的包」，换个版本也算同一个包。
      // 宿主的说法：安装另一个版本本身就是「先卸再装」，Web 里官方插件的「更新」就是两步做的。
      return {
        ok: false,
        说: '宿主说这个包已经装了（already-installed —— 有 HMR 时 installBundle 会在 pnpm 之前就拒绝「已安装的包」）——'
          + '要换版本得先卸再装：`dsh plugin <profile> remove ' + String(meta.name || '') + '` 再 `dsh plugin <profile> add ' + String(meta.name || '') + '`，'
          + '或者用「设置 → 插件」里那个更新（它做的就是先卸再装）',
      }
    }
    return { ok: false, 说: '宿主没装成：' + (码 || 状态 || '不知道原因') + 诊断 }
```

</details>

**依据 4 · 源码核查**：[lib/selfupdate.mjs:248-260](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/selfupdate.mjs#L248-L260)

更新操作接入管理准入

<details>
<summary>查看原文（13行）</summary>

```text
    const 过 = (handler) => async (req, res) => {
      if (typeof 准入 === 'function') {
        const 结果 = 准入(req)
        if (结果) {
          try { log('管理接口拒了一次（' + 结果.码 + '，' + 结果.说 + '）：' + String((req && req.url) || '')) } catch (e) {}
          return send(res, 结果.码, {
            ok: false,
            error: 结果.码 === 401 ? 'authentication_required'
              : 结果.码 === 503 ? 'management_unavailable' : 'management_forbidden',
          })
        }
      }
      return handler(req, res)
```

</details>

**依据 5 · 源码核查**：[extension/content.js:541-563](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L541-L563)

网页接收为会话文本

<details>
<summary>查看原文（23行）</summary>

```text
    const payload = PREFIX + text
    const 我方词 = countRefusal(payload)

    input.focus()
    setNativeValue(input, payload)
    await sleep(250)
    check()

    key(input, 'keydown')
    key(input, 'keypress')
    key(input, 'keyup')
    await sleep(900)
    check()
    const clearedByEnter = readInput(input) !== payload
    if (!clearedByEnter) {
      const btn = findSendButton(input)
      if (btn) {
        btn.click()
        await sleep(900)
        check()
      }
    }
    const cleared = readInput(input) !== payload
```

</details>

**依据 6 · 源码核查**：[extension/content.js:846-853](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L846-L853)

停止只处理等待和网页播放

```text
          const item = res.data.item
          if (item && item.stop) {
            const stopBase = curBase // 停止是哪个窝发的，回执就写回哪个
            cancelWanted = true
            if (curWait) curWait.cancel('已取消')
            const stopped = await stopReading()
            await ack(0, true, null, stopped ? '已停止' : '没找到停止按钮', stopBase)
            status = stopped ? '停了' : '没找到停止按钮'
```

#### 缺口

- 无管理保护和真实回执验证
  **影响**：不能外推为运行态安全隔离
  **进一步探讨**：检查宿主管理设置与更新后实际加载版本

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时用公开内容观察，怎样退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

想在 DSH 外听一段公开回复的人可保持自动关闭，观察手动听读。相比复制给已有语音工具，插件在会话侧管理排队与停止，但浏览器页面帐号、传出文字和留存须核。遇复述错误、状态不明或更新回执与实际版本失配时停用，回到原文或系统朗读。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:386-395](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/client.js#L386-L395)

注册设置及回复朗读入口

<details>
<summary>查看原文（10行）</summary>

```text

      slots.inject('settings.section', () =>
        slots.register({ name: 'settings.section', id: 'tts-bridge', order: 60, label: '朗读桥' }, 朗读桥页),
      )

      slots.inject('conversation.chat.assistant-actions', () =>
        slots.register({ name: 'conversation.chat.assistant-actions', id: 'tts-bridge', order: 30 }, ReadAction),
      )
    }

```

</details>

**依据 2 · 源码核查**：[lib/index.js:294-310](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/index.js#L294-L310)

文本清洗与队列长度

<details>
<summary>查看原文（17行）</summary>

```text
    const enqueue = (text, force, messageId) => {
      // ⚠⚠ 2026-10-12：这里过一道「去颜文字」（念的时候跳过 ✗→✓）
      const clean = 去颜文字(text)
      if (!clean) return false
      if (state.queue.length >= 6) state.queue.shift()
      state.queue.push({
        id: state.nextId++,
        text: clean,
        force: !!force,
        messageId: messageId ? String(messageId) : null,
        at: Date.now(),
        claimedBy: null,
        claimedAt: 0,
      })
      say('排队 ' + state.queue.length + ' 条：' + clean.slice(0, 40).replace(/\s+/g, ' '))
      return true
    }
```

</details>

**依据 3 · 源码核查**：[extension/content.js:1-6](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/extension/content.js#L1-L6)

扩展文档给出外部网页复述路径

```text
// DSH 朗读桥 · 页面端（跑在 chat.deepseek.com 上）
// 流程：取到一句话 → 输进对话框发出去 → 等 DeepSeek 复述完 → 点「朗读」→ 回执。
// 判断「发出去了没有」以「有没有新的回复」为准，不看输入框清没清空（那玩意儿不准）。
// 左下角小面板：只显示一行状态（双击它可以把诊断信息回传给宿主，排错用）。

;(() => {
```

**依据 4 · 源码核查**：[lib/selfupdate.mjs:194-214](https://github.com/Yuuyuko-uu/dsh-tts-bridge/blob/d0cbbd5b69f8bcdc90a8a316e74d34a5fbb1da54/lib/selfupdate.mjs#L194-L214)

更新回执映射状态

<details>
<summary>查看原文（21行）</summary>

```text
  function 看装的结果(r) {
    if (!r) return { ok: true, 说: '宿主没回结果，可能已经在装了 —— 重启（或重载）一次 dsh 后看版本' }
    const 状态 = String(r.application || '')
    if (状态 === 'applied' || 状态 === 'overridden') return { ok: true, 说: '装好了' }
    if (状态 === 'restart-required') {
      return { ok: true, 说: '装好了，重启（或重载）一次 dsh 才生效' + (r.restartReason ? '（' + String(r.restartReason) + '）' : '') }
    }
    if (状态 === 'cancelled') return { ok: false, 说: '安装被取消了（已恢复原来的文件）' }
    const 码 = String((r.error && r.error.code) || '')
    const 诊断 = r.error && r.error.diagnostic ? '：' + String(r.error.diagnostic) : ''
    if (码 === 'already-installed') {
      // 有 HMR 时 installBundle 会在 pnpm 之前就拒掉「已安装的包」，换个版本也算同一个包。
      // 宿主的说法：安装另一个版本本身就是「先卸再装」，Web 里官方插件的「更新」就是两步做的。
      return {
        ok: false,
        说: '宿主说这个包已经装了（already-installed —— 有 HMR 时 installBundle 会在 pnpm 之前就拒绝「已安装的包」）——'
          + '要换版本得先卸再装：`dsh plugin <profile> remove ' + String(meta.name || '') + '` 再 `dsh plugin <profile> add ' + String(meta.name || '') + '`，'
          + '或者用「设置 → 插件」里那个更新（它做的就是先卸再装）',
      }
    }
    return { ok: false, 说: '宿主没装成：' + (码 || 状态 || '不知道原因') + 诊断 }
```

</details>

#### 缺口

- 缺真实耗时、授权及清除记录
  **影响**：不能估计日常净收益
  **进一步探讨**：用公开长文本核完整性、止播和服务出口

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
