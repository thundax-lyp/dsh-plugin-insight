# DSH 音乐播放器

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1dd467c](https://github.com/kendu76/dsh-music-player/tree/1dd467c4a449965272fac306d7fa655188a667f2)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kendu76/dsh-music-player) [![npm 30d 3,389](https://img.shields.io/static/v1?label=npm+30d&message=3%2C389&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-music-player) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-music-player)
<!-- END META -->

> **功能**：在 DSH Web 选择曲目和网络电台，并把播放意图交给浏览器。

> **亮点**：在 DSH Web 选择曲目和网络电台，并把播放意图交给浏览器。 [Q01](#research-q01)

> **主要限制**：目录条目不足以判断播放可用。[Q02](#research-q02)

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
  - [Q01 · 用户得到怎样的播放反馈？](#detail-section-11)
  - [Q02 · 宿主流路径怎样处理失败？](#detail-section-12)
  - [Q03 · 如何试用和退回？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在 DSH Web 保持轻量播放入口的用户

使用浏览器电台或系统播放器。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 播放器 | 设置播放意图 | 需浏览器实际确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与可播放音源 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH Web 与可播放音源 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH Web 选择曲目和网络电台，并把播放意图交给浏览器。 | 实际收益未测 |

> **思考**：目录条目不足以判断播放可用。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH Web 选择曲目和网络电台，并把播放意图交给浏览器。 [Q01](#research-q01)

Web 侧请求交给插件路由，远程音频获取失败可返回错误；已建立流还会有收尾和取消。工具返回结果与浏览器播放状态分开，私人曲库及电台获取涉及各自接入权限。

<a id="detail-section-5"></a>

### 1.4 主要限制

目录条目不足以判断播放可用。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在 DSH Web 听电台的用户可先观察一台。相比切到另一个播放器，可从会话发出播放意图，并在 Web 检视。若浏览器未出声或不能停止，就回系统播放器。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：先用一个公开站点或测试音频核 UI 能播放、停止、重开。若只有播放意图无声音，回系统播放器。持续使用前还需看流量与本地曲库权限。

**分析版本**

- **仓库**：[kendu76/dsh-music-player](https://github.com/kendu76/dsh-music-player)
- **版本号**：1.0.7（[固定提交 1dd467c](https://github.com/kendu76/dsh-music-player/tree/1dd467c4a449965272fac306d7fa655188a667f2)）
- **版本日期**：2026-11-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较同一台站在原浏览器及插件的错误回执。[Q03](#research-q03)

先用一个公开站点或测试音频核 UI 能播放、停止、重开。若只有播放意图无声音，回系统播放器。持续使用前还需看流量与本地曲库权限。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 4233 | — | — | 72187 |
| .js | source | 16 | 24610 | 19165 | 5445 | — |
| .js | test | 25 | 23447 | 20221 | 2778 | — |
| .ts | example | 1 | 318 | 315 | 2 | — |
| .mjs | test | 2 | 541 | 407 | 114 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/kendu76/dsh-music-player/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/kendu76/dsh-music-player/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/kendu76/dsh-music-player/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH Web 选择曲目和网络电台，并把播放意图交给浏览器。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户得到怎样的播放反馈？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

公开电台工具找到候选后先登记播放意图。Web 客户端读取该意图，宿主读取时就清掉槽；客户端按 radio 意图构造当前电台并进入浏览器播放函数。该函数配置音频流和电台状态再请求 play，因此工具 played 与界面状态都早于可闻声。浏览器拒绝自动播放则显示错误和待播放电台，需要用户在播放条确认。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:5820-5840](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/index.js#L5820-L5840)

目录候选及播放意图

<details>
<summary>查看原文（21行）</summary>

```text
      // source=radio: 播放网络电台（radio-browser 目录；query 匹配台名/国家/标签）。
      if (action === 'play' && source === 'radio' && query0 !== '') {
        try {
          await loadRadio()
          const { stations } = await Radio.search({ name: query0, limit: 8 })
          const okStations = stations.filter((s) => s.lastcheckok) // HLS 与纯流均可播（HLS 走转流）
          const pick = okStations[0] || stations[0]
          if (pick === undefined) {
            return { action, played: false, track: '', matches: 0, count: 0, notice: '网络电台未找到「' + query0 + '」（电台目录源不可达或无线索）' }
          }
          radioTouchRecent(pick)
          void saveRadio()
          pendingIntent = { action: 'play', kind: 'radio', id: pick.id, name: pick.name, radioUrl: pick.url, source: 'radio', hls: !!pick.hls, codec: pick.codec, bitrate: pick.bitrate }
          const quality = (pick.codec || '') + (pick.bitrate ? ' ' + pick.bitrate + 'k' : '')
          return {
            action, played: true, kind: 'radio', track: pick.name, matches: stations.length, count: stations.length,
            notice: '已请求播放网络电台「' + pick.name + '」（' + (pick.country || '未知地区') + (quality ? '，' + quality : '') + '）。若被拦截请点 ▶ 解锁。',
          }
        } catch (err) {
          return { action, played: false, track: '', matches: 0, count: 0, notice: '网络电台搜索失败：' + String((err && err.message) || err) }
        }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:4001-4003](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/index.js#L4001-L4003)

宿主读取并清掉单槽意图。

```text
      if (pathname === '/dsh-music/intent' && req.method === 'GET') {
        const it = pendingIntent
        pendingIntent = null
```

**依据 3 · 源码核查**：[lib/client.js:11239-11252](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/client.js#L11239-L11252)

浏览器消费以及停止分支。

<details>
<summary>查看原文（14行）</summary>

```text
        jsonGet('/dsh-music/intent').then((intent) => {
          if (intent === null || typeof intent !== 'object') return;
          const action = intent.action || 'play';
          // Transport commands operate on the current playback state (no track id).
          // 多标签页：镜像态下这些指令转给唯一出声页执行（本页元素是暂停的，
          // 直接本地执行会变成「本页起播」或者把本页显示状态改得和出声页不一致）。
          if (action === 'pause') { if (xtabForward('pause')) return; audio.pause(); set({ playing: false }); return; }
          if (action === 'resume') {
            if (xtabForward('resume')) return;
            const p = audio.play();
            if (p !== undefined && typeof p.catch === 'function') p.catch((err) => { if (!isPlayAborted(err)) set({ error: '播放失败' }); });
            return;
          }
          if (action === 'stop') { stop(); return; }
```

</details>

**依据 4 · 源码核查**：[lib/client.js:11300-11309](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/client.js#L11300-L11309)

电台意图转给播放函数。

<details>
<summary>查看原文（10行）</summary>

```text
          if (intent.kind === 'radio' && typeof intent.id === 'string' && typeof intent.radioUrl === 'string') {
            const st = {
              id: intent.id, stationuuid: intent.id,
              name: intent.name || '网络电台', url: intent.radioUrl,
              codec: intent.codec || '', bitrate: intent.bitrate || 0, hls: !!intent.hls,
              country: intent.country || '', countrycode: intent.countrycode || '',
              favicon: intent.favicon || '', tags: intent.tags || [],
            };
            startRadioPlayback(st);
            return;
```

</details>

**依据 5 · 源码核查**：[lib/client.js:6664-6669](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/client.js#L6664-L6669)

选台状态早于实际播放。

```text
      set({
        currentId: id, currentName: st.name || '网络电台', currentArtists: [],
        scope: { kind: 'radio' }, radioCurrent: st, radioPlaying: true,
        error: null, currentQuality: radioQualityTxt(st),
        position: 0, duration: 0, qqFaved: false, kgFaved: false,
      });
```

**依据 6 · 源码核查**：[lib/client.js:6678-6682](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/client.js#L6678-L6682)

浏览器音频请求与拒播提示。

```text
      savePlayback();
      const p = audio.play();
      if (p !== undefined && typeof p.catch === 'function') {
        p.catch((err) => { if (!isAutoplayBlocked(err)) return; set({ error: '浏览器拦截了自动播放，请在播放条点击▶解锁', pendingId: id, pendingName: st.name }); });
      }
```

#### 缺口

- 浏览器自动播放未测
  **影响**：界面可能静音而工具显示成功
  **进一步探讨**：按选台同时核可闻输出和播放器状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主流路径怎样处理失败？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

公开电台流由宿主 Web 路由提供，网络错误与浏览器拒绝自动播放分属不同回执。收到停止意图时客户端走 stop；多标签页镜像会把停止交给播放页，本地停止则暂停音频、移除来源并清播放状态。只有浏览器实际停止及流停止证据对上，才应把请求已读取判为停止完成。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:5588-5602](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/index.js#L5588-L5602)

流转发出错反馈

<details>
<summary>查看原文（15行）</summary>

```text
            }
          }
          if (!res.writableEnded) res.end()
        } catch (err) {
          if (res.headersSent) {
            // 200/206 已发后上游 body 中途断流（Icecast 偶发掐断等）：不能改状态码，
            // 结束响应即可（浏览器已收音频照常播，流断即止，由 client 断流重连兜底）。
            if (!res.writableEnded && !res.destroyed) {
              try { res.end() } catch { /* ignore */ }
            }
          } else if (!res.writableEnded && !res.destroyed) {
            // 客户端主动断开导致 abort 抛错（AbortError）不算播放失败，静默收尾即可。
            try { res.writeHead(502, { 'content-type': 'text/plain; charset=utf-8' }); res.end('电台流获取失败') } catch { /* ignore */ }
          }
        } finally {
```

</details>

**依据 2 · 源码核查**：[lib/index.js:5703-5706](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/index.js#L5703-L5706)

宿主路由接线

```text
      try { res.writeHead(500); res.end() } catch {}
    }
  }
  ctx.effect(() => ctx.webServer.register({ kind: 'prefix', path: '/dsh-music', handler: serve }), 'music-player: routes')
```

**依据 3 · 源码核查**：[lib/client.js:11239-11252](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/client.js#L11239-L11252)

消费并调用 stop。

<details>
<summary>查看原文（14行）</summary>

```text
        jsonGet('/dsh-music/intent').then((intent) => {
          if (intent === null || typeof intent !== 'object') return;
          const action = intent.action || 'play';
          // Transport commands operate on the current playback state (no track id).
          // 多标签页：镜像态下这些指令转给唯一出声页执行（本页元素是暂停的，
          // 直接本地执行会变成「本页起播」或者把本页显示状态改得和出声页不一致）。
          if (action === 'pause') { if (xtabForward('pause')) return; audio.pause(); set({ playing: false }); return; }
          if (action === 'resume') {
            if (xtabForward('resume')) return;
            const p = audio.play();
            if (p !== undefined && typeof p.catch === 'function') p.catch((err) => { if (!isPlayAborted(err)) set({ error: '播放失败' }); });
            return;
          }
          if (action === 'stop') { stop(); return; }
```

</details>

**依据 4 · 源码核查**：[lib/client.js:4080-4083](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/client.js#L4080-L4083)

镜像转交播放页。

```text
    function stop() {
      // 多标签页：镜像态下「停止」由出声页执行（本地 stop 只会清掉本页的显示状态，
      // 出声页会继续播，两边显示立刻不一致）。
      if (xtabForward('stop')) return;
```

**依据 5 · 源码核查**：[lib/client.js:4099-4105](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/client.js#L4099-L4105)

释放本地音频来源并清状态。

```text
      restoredMusicPos = null;
      audio.pause();
      audio.removeAttribute('src');
      audio.load();
      stopBookHelper();
      bookAutoRetried = false;
      set({ currentId: null, currentName: null, playing: false, position: 0, duration: 0, pendingId: null, pendingName: null, bookBuffering: false, bookError: '', bookBufferingSince: 0, bookBufferingSilent: false, tocOpen: false, currentSection: '', lyricText: '', voiceSwitching: false, bookProgress: 0, radioPlaying: false });
```

#### 缺口

- 外部流可达性和宿主限制未测
  **影响**：目录条目不足以判断播放可用
  **进一步探讨**：模拟断流与本地播放请求比较

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何试用和退回？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先用一个公开站点或测试音频核 UI 能播放、停止、重开。若只有播放意图无声音，回系统播放器。持续使用前还需看流量与本地曲库权限。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:5830-5840](https://github.com/kendu76/dsh-music-player/blob/1dd467c4a449965272fac306d7fa655188a667f2/lib/index.js#L5830-L5840)

意图回执提示浏览器限制

<details>
<summary>查看原文（11行）</summary>

```text
          radioTouchRecent(pick)
          void saveRadio()
          pendingIntent = { action: 'play', kind: 'radio', id: pick.id, name: pick.name, radioUrl: pick.url, source: 'radio', hls: !!pick.hls, codec: pick.codec, bitrate: pick.bitrate }
          const quality = (pick.codec || '') + (pick.bitrate ? ' ' + pick.bitrate + 'k' : '')
          return {
            action, played: true, kind: 'radio', track: pick.name, matches: stations.length, count: stations.length,
            notice: '已请求播放网络电台「' + pick.name + '」（' + (pick.country || '未知地区') + (quality ? '，' + quality : '') + '）。若被拦截请点 ▶ 解锁。',
          }
        } catch (err) {
          return { action, played: false, track: '', matches: 0, count: 0, notice: '网络电台搜索失败：' + String((err && err.message) || err) }
        }
```

</details>

#### 缺口

- 真实流量和停止状态未知
  **影响**：台源不可用会增加重试与手工确认
  **进一步探讨**：比较同一台站在原浏览器及插件的错误回执

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
