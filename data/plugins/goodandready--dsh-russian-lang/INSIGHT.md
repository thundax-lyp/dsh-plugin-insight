# DSH 俄语界面与语言工具

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[ed8236e](https://github.com/GooDAnDReaDY/dsh-russian-lang/tree/ed8236e9eb056b6e4e0be1f448a434d87e261bef)

<!-- BEGIN META -->
[![GitHub ★ 80](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=80&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GooDAnDReaDY/dsh-russian-lang) [![npm 30d 16,301](https://img.shields.io/static/v1?label=npm+30d&message=16%2C301&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@goodandready/dsh-russian-lang) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@goodandready/dsh-russian-lang)
<!-- END META -->

> **功能**：为核心和部分社区插件装入俄语字典、覆盖设置、别名和可选翻译。

> **亮点**：用户可从 Profile 分发俄语界面资源，新版证据包括扩充的字典。[Q01](#research-q01)

> **主要限制**：词典换回与撤载后恢复需要实际核验，尤其重复命名空间被原位修改时。[Q02](#research-q02)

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
  - [Q01 · 俄语读者怎样获得核心和第三方界面翻译？](#detail-section-11)
  - [Q02 · 切换与卸载能恢复哪些 locale 状态？](#detail-section-12)
  - [Q03 · 代理周边的字典读取与翻译如何控制？](#detail-section-13)
  - [Q04 · 如何验证翻译有帮助且可退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要持续使用俄语 DSH 界面的用户。

使用原生界面语言或团队词典手工处理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 词典 | 翻译 DSH 核心和部分插件 | 动态覆盖需打开界面检查 |
| 别名 | 辅助输入原生指令 | 须核对应指令 |
| 翻译 | 辅助阅读内容 | 依赖所选引擎与部署边界 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 和 locale | 必需 | 加载词典与 UI | 回原语言 |
| 所选翻译服务 | 可选 | 补充翻译 | 仅用固定词典 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 加载 | 选临时 Profile | 核心与插件文字可读 |
| 验收 | 切换及重载 | 确认原路径复原 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 通常使用原宿主 | 核版本和覆盖 | 未实测 |
| 持续 | 模型或翻译服务可选 | 维护术语和核错误 | 按实际用量确认 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 覆盖 | 有静态词典 | 关键工作流效果未测 |
| 退出 | 有清理入口 | 原位合并结果需核 |

> **思考**：词典换回与撤载后恢复需要实际核验，尤其重复命名空间被原位修改时。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用户可从 Profile 分发俄语界面资源，新版证据包括扩充的字典。[Q01](#research-q01)

先用宿主 locale 接口，并适配重复词典和额外翻译功能。

<a id="detail-section-5"></a>

### 1.4 主要限制

词典换回与撤载后恢复需要实际核验，尤其重复命名空间被原位修改时。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先核关键设置与退出，再决定是否持续使用。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅固定源码，未运行 DSH 或代理。

- 已检查：作者 README、包清单、源码路径 package.json、lib/locales.js、lib/locales/plugins/97-usage-billing.json、lib/safe-locale-proxy.js、lib/client.js、lib/translator.js、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态核对客户端分发、词典和宿主配置。
- 下一步：以固定界面步骤比较可读性及恢复。

**分析版本**

- **仓库**：[GooDAnDReaDY/dsh-russian-lang](https://github.com/GooDAnDReaDY/dsh-russian-lang)
- **版本号**：0.4.41（[固定提交 ed8236e](https://github.com/GooDAnDReaDY/dsh-russian-lang/tree/ed8236e9eb056b6e4e0be1f448a434d87e261bef)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以关键设置和回执任务测俄语适配是否减少误操作。[Q04](#research-q04)

以固定界面步骤比较可读性及恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 520 | 462 | 12 | — |
| .md | source | 3 | 1073 | — | — | 11863 |
| .js | source | 22 | 5420 | 4837 | 315 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/GooDAnDReaDY/dsh-russian-lang/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=23&color=737b86&logo=github)](https://github.com/GooDAnDReaDY/dsh-russian-lang/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=23&color=737b86&logo=github)](https://github.com/GooDAnDReaDY/dsh-russian-lang/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对俄语语言包的页面覆盖、退出语义和代理边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 俄语读者怎样获得核心和第三方界面翻译？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

包提供核心字典及社区插件字典，前端还可访问翻译辅助。清单声明多个 Web 客户端依赖，新固定版本扩展字典范围。字典文件或条目数说明静态材料，不能证明每条动态标签覆盖。对比直接使用原界面，俄语使用者可先核设置、导航和错误回执，有既有 locale 支持时优先核重叠。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:48-75](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/package.json#L48-L75)

客户端依赖及声明兼容版本。

<details>
<summary>查看原文（28行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-slots"
      ]
    },
    "compatibility": {
      "dshReleases": {
        "0.2.0-rc.2": "compatible",
        "0.2.1-rc.2": "compatible",
        "0.2.1-rc.3": "compatible",
        "0.2.1-rc.4": "compatible",
        "0.2.1-rc.5": "compatible",
        "0.2.2-rc.1": "compatible",
        "0.2.2-rc.2": "compatible",
        "0.2.2-rc.3": "compatible",
        "0.2.2-rc.4": "compatible",
        "0.2.2-rc.5": "compatible",
        "0.2.3-alpha.2": "compatible"
      },
      "dsh": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0"
    }
```

</details>

**依据 2 · 源码核查**：[lib/locales.js:145-180](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/locales.js#L145-L180)

核心与插件词典分别取数。

<details>
<summary>查看原文（36行）</summary>

```text
export function getCoreDictionaries() {
  let merged = {}
  if (existsSync(CORE_BASE_FILE) && existsSync(CORE_EXTRA_FILE)) {
    Object.assign(merged, getCoreBaseDictionaries(), getCoreExtraDictionaries())
  } else if (existsSync(CORE_FILE)) {
    try {
      merged = JSON.parse(readFileSync(CORE_FILE, "utf8")) || {}
    } catch (_) {
      merged = {}
    }
    const userLocales = loadUserCustomLocales()
    for (const [ns, dict] of Object.entries(userLocales)) {
      if (!ns || ns === "__proto__" || ns === "constructor" || ns === "prototype") continue
      if (merged[ns]) {
        for (const [k, v] of Object.entries(dict)) {
          if (!k || k === "__proto__" || k === "constructor" || k === "prototype") continue
          if (typeof v === "string") {
            merged[ns][k] = v
          }
        }
      }
    }
  }
  return merged
}

export function getPluginDictionaries() {
  ensurePluginCache()
  return Object.assign(
    {},
    _pluginCache
  )
}

export function getPluginDictionariesByNames(names) {
  ensurePluginCache()
```

</details>

**依据 3 · 源码核查**：[lib/locales/plugins/97-usage-billing.json:1-1](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/locales/plugins/97-usage-billing.json#L1-L1)

本次新增的第三方字典条目。

```text
{"usageBilling":{"activeDays":"Активных дней","actual":"Фактически","adEngramDesc":"Долгосрочная память между сессиями: граф · гибридный поиск · самообучение","adEngramName":"DSH Engram · Чертоги памяти","adRainbowDesc":"Переливающаяся радужная рамка для поля ввода чата","adRainbowName":"RainbowSpeak","agentsChainTotal":"итого по цепочке","agentsCount":"агентов","agentsDelegations":"делегирований","agentsMostExpensive":"самая дорогая цепочка","agentsNoData":"Записей делегирования субагентам пока нет","agentsRoot":"диалог","agentsRoots":"диалогов","agentsSubagent":"субагент","agentsSummary":"Сеть агентов","anomaly":"Всплеск расходов","avgCost":"Средняя стоимость","avgRange7d":"7 дн","avgRangeAll":"Всё время","avgRangeCustom":"Свой","avgRangeMonth":"Месяц","avgRangeToday":"Сегодня","avgRangeWeek":"Неделя","balance":"Баланс","balanceDaily":"Расход в день","balanceDays":"хватит на ~{days} дн","balanceDaysLong":"~дней осталось","balanceDaysUnit":"дн","balanceGranted":"Бонусный","balanceLowBody":"Баланс {name}: {balance}, хватит примерно на ~{days} дн — пополните счёт","balanceStaleNotice":"Обновление баланса идёт медленно — показаны данные последнего успешного запроса","balanceTopped":"Пополненный","balanceUnauthorized":"Неверный ключ","balanceUnconfigured":"Не настроено","balanceUnreachable":"Недоступно","band":"Тарифная зона","bandPinHint":"нажмите, чтобы закрепить у поля ввода","budget":"Месячный бюджет","budgetAmount":"Сумма бюджета","budgetHint":"Задайте месячный лимит для прогнозов и оповещений","budgetRemain":"Остаток","budgetSummary":"Использовано {used} / {total} за месяц; предупреждение на 80%, красный сигнал на 100%","budgetTierBody":"В этом месяце {cost} достигло {pct}% от бюджета {budget}","cacheHit":"Попадание в кэш","cacheHitRate":"Попадание в кэш","calls":"Вызовы","cardDeltaBadge":"Бейдж динамики за день","cardDeltaHide":"Скрыть","cardDeltaShow":"Показать","cardDisplay":"Карточка биллинга","cardDisplayHint":"Выберите размер блока в боковой панели, метрику и период. Скрытый блок можно вернуть через Настройки или /usage. Учёт и оповещения продолжают работать.","cardMetric":"Основная метрика","cardMetricMoney":"Расходы","cardMetricTokens":"Токены","cardMode":"Блок в боковой панели","cardModeCompact":"Компактная иконка","cardModeFallback":"Этот хост не поддерживает встроенные настройки и /usage, поэтому режим «Скрыто» заменяется компактной иконкой.","cardModeFull":"Полная карточка","cardModeHidden":"Скрыто","cardModeHiddenHint":"Восстановление: откройте Настройки → Использование и биллинг → Полная карточка, либо откройте дашборд командой /usage или горячей клавишей.","cardSpan":"Период","cardSpanDay":"День","cardSpanMonth":"Месяц","cardSpanWeek":"Неделя","cellEstimateHint":"Прямое списание не зафиксировано (подписочные маршруты не тарифицируются за вызов); сумма оценена по каталогу","channelUnknown":"Неизвестные маршруты","channelVisibility":"Видимость каналов","channelVisibilityEmpty":"Данных по каналам пока нет","channelVisibilityHidden":"Скрыто каналов: {count} — их расход исключён из статистики","channelVisibilityHint":"Скрытые каналы исключаются из статистики: групп биллинга, сводки, трендов и расхода. Метрики сессий, инструментов и ролей остаются глобальными.","channelVisibilityShowAll":"Показать все","close":"Закрыть","collapseAll":"Свернуть все","commandUsageDescription":"Расходы за сегодня и месяц, разбивка использования и тарифы","commandUsageLabel":"Открыть дашборд биллинга","cost":"Расходы","costAbbr":"расход","currency":"Валюта","currencyCny":"CNY","currencyEur":"EUR","currencyUsd":"USD","customRangeEnd":"Дата окончания","customRangeStart":"Дата начала","densityComfortable":"Свободная","densityCompact":"Компактная","densityDefault":"Стандартная","densityHint":"Компактная уменьшает высоту строк и отступы, свободная добавляет пространство; применяется мгновенно","densityLabel":"Плотность интерфейса","directTag":"Прямой","emptyHint":"Проведите первый диалог, и здесь автоматически появится разбивка расхода и затрат по провайдерам","estimatedPricing":"Оценка","expandAll":"Развернуть все","export":"Экспорт","exportCsvDay":"CSV по дням","exportCsvSession":"CSV по сессиям","exportCsvSite":"CSV по сайтам","exportJson":"Полный JSON","flat":"Фикс.","floatMode":"Режим отображения","floatModeCombined":"Сводный","floatModeSubscription":"Карточка подписки","floatNoTargets":"Подписки не выбраны — выберите их в настройках.","floatNoTargetsHint":"Нет доступных каналов подписки.","floatPrimaryMonth":"Месяц","floatPrimaryToday":"Сегодня","floatPrimaryWeek":"Неделя","floatTargets":"Цели","floatWindow":"Всплывающая сводка расхода","floatWindowHint":"Всплывающая сводка на карточке внизу; Сводный — общий вид, Карточка подписки — по одной квоте с переключением.","footer":"Обновление каждые 30 с · только локальные сессии dsh","footerCredit":"dsh-ui-usage-billing {version} · MIT","free":"Бесплатно","healthDotFailed":"Проверка провайдера не удалась","healthDotLive":"Провайдер в сети","healthDotUnknown":"Статус провайдера неизвестен","healthModelsLive":"Активных моделей: {n}","healthVendorsDown":"Недоступно провайдеров: {n}","healthVendorsUnavailable":"Провайдеров без ответа: {n}","heatmap":"Тепловая карта использования","heatmapHalf":"Полгода","heatmapLess":"Меньше","heatmapMonth":"Месяц","heatmapMore":"Больше","heatmapTotal":"Всего","heatmapYear":"Год","input":"Вход","inputTokens":"Вход","kpiDescAvgCost":"Общие расходы ÷ число вызовов за выбранный период — средняя стоимость одного вызова.","kpiDescCacheHit":"Токены из кэша ÷ все входные токены. Чем выше показатель, тем ниже расходы на вход (чтение из кэша примерно в 10 раз дешевле промаха).","kpiDescCalls":"Вызовы LLM за выбранный период (без оценок веб-поиска).","kpiDescIo":"Входные токены ÷ выходные токены. Высокое соотношение обычно означает длинный контекст или многошаговый диалог.","kpiDescPeak":"День с наибольшим объёмом обработанных токенов (вход + выход) за период.","kpiDescReasoning":"Токены рассуждений ÷ выходные токены. Рассуждения модели тарифицируются и входят в выход.","kpiDescTokens":"Всего токенов = вход + выход. Чтение и запись кэша уже входят во вход и не учитываются дважды (issue #85).","kpiRange":"Период","language":"Язык интерфейса","lastActive":"Последняя активность","lastUpdated":"Обновлено","liveCostBar":"Капсула текущих расходов","liveCostBarHint":"Индикатор стоимости рядом с полем ввода; наведите для подробностей","liveCostBarPosAbove":"Над полем ввода","liveCostBarPosBelow":"Под полем ввода","liveCostBarPosToolbar":"Внутри поля ввода","liveCostBarPosition":"Расположение","liveSession":"Сессия","liveSessionSub":"вкл. субагентов {cost}","liveTurn":"Ход","metricCost":"Расходы","metricTokens":"Токены","model":"Модель","modelBudgetBody":"«{model}» израсходовала {cost} за этот месяц ({pct}% от {budget})","modelBudgetHint":"Задайте месячный лимит на модель (CNY); оповещения приходят при 80% и 100%. Пусто = без лимита.","modelBudgetPlaceholder":"Лимит","modelBudgetTitle":"Бюджет по моделям","models":"Биллинг моделей","monthCost":"За месяц","monthProjected":"Прогноз","monthProjectedHint":"Расход с начала месяца + темп за последние 7 дней × оставшиеся дни","moreWorksTitle":"Другие плагины","motionHint":"«Выкл» отключает все анимации появления и обновления данных, оставляя базовый отклик","motionLabel":"Интенсивность анимаций","motionOff":"Выкл","motionRich":"Насыщенная","motionSubtle":"Умеренная","nativeSettingsHiddenHint":"Блок в боковой панели скрыт. Выберите «Полная карточка» или «Компактная иконка», чтобы вернуть его; дашборд по-прежнему доступен по горячей клавише. Учёт и оповещения активны.","nativeSettingsIntro":"Выберите отображение блока биллинга в боковой панели. Изменения применяются мгновенно и синхронизируются с настройками дашборда.","nativeSettingsNav":"Использование и биллинг","noData":"Данных о расходах пока нет","noteBand":"Цены в пиковые и внепиковые часы различаются; вне пика примерно вдвое дешевле.","noteCache":"Попадания в кэш тарифицируются по льготной ставке, снижая расходы.","noteSource":"Цены берутся из актуального курса и каталога моделей; модели вне каталога считаются по 0 и помечаются.","offPeak":"Вне пика","offPeakSavings":"Перенос с пика на внепик: экономия ~{amount}","output":"Выход","outputTokens":"Выход","panelRelayQuota":"Квоты релеев","peak":"Пик","peakAlert":"Оповещение о пике / вне пика","peakAlertDescOff":"Скоро начнутся внепиковые часы — цена снизится вдвое, отлично для массовых задач","peakAlertDescOffZhipu":"Скоро внепиковые часы — кредиты Coding Plan будут списываться по 50% ставки","peakAlertDescPeak":"Скоро начнутся пиковые часы — цены вырастут, планируйте тяжёлые задачи заранее","peakAlertDescPeakZhipu":"Скоро пиковые часы (будни 14:00–18:00) — кредиты Coding Plan будут списываться по полной ставке","peakAlertHint":"Предупреждать перед сменой тарифной зоны, при желании — системным уведомлением","peakAlertLeadMin":"Предупреждать за (мин)","peakAlertMode":"Режим напоминания","peakAlertModeBoth":"Оба события","peakAlertModeOff":"Только перед внепиком","peakAlertModePeak":"Только перед пиком","peakAlertPos":"Позиция","peakAlertPosCenter":"По центру","peakAlertPosCorner":"Справа внизу","peakAlertPreview":"Проверить оповещение","peakAlertQueueOff":"Задачи в очереди ({count}) запустятся по порядку","peakAlertQueuePeak":"Задачи в очереди ({count}) дождутся следующего внепикового окна; запущенные задачи продолжат работу","peakAlertTitleOff":"Скоро внепиковый тариф","peakAlertTitlePeak":"Скоро пиковый тариф","peakAlertWebNotify":"Дублировать системным уведомлением","peakBand":"Пик / вне пика","peakShare":"Пик и вне пика","peakSharePerCall":"учёт по каждому вызову за всю историю","perfAll":"Все","perfChartEmpty":"Модель не выбрана или нет данных для метрики","perfEmpty":"Данных производительности пока нет","perfEstimated":"Оценка","perfHint":"По моделям и часам; оценочные замеры — шаги продолжения инструментов","perfLatency":"Общая задержка","perfMax":"Макс. TTFT","perfP50":"P50","perfP90":"P90","perfSamples":"Замеры","perfTitle":"Производительность","perfTps":"Скорость","perfTpsUnit":"ток/с","perfTtft":"TTFT","planCountUnit":"тариф(ов)","planTypeCode":"Подписка","planTypeToken":"По факту","pluginAuthor":"Автор","pluginLicense":"Лицензия","pluginNpm":"npm","pluginRepository":"Репозиторий","popDirectLead":"Прямой","popNoConsumption":"Расхода пока нет","popSubLead":"Подписка","popTitle":"Обзор расхода","popTodayModel":"Баланс основной модели","pricing":"Тарифы моделей","pricingNotes":"Примечания к тарифам","pricingSearch":"Поиск модели или провайдера","pricingSource":"Источник данных","pricingSyncNow":"Синхронизировать","pricingSyncedAt":"Синхронизировано","pricingSyncing":"Синхронизация…","pricingTip":"Тарифы DeepSeek: V4.1 Flash вне пика ¥1 промах / ¥0.02 кэш / ¥4 выход; V4 Pro вне пика ¥4.5 промах / ¥0.15 кэш / ¥13.5 выход; пик = 2× вне пика. Будни 9-12 / 14-18 — пик, остальное время (включая выходные) — вне пика.","pricingUnit":"Единица: CNY / за 1M токенов","promoBadge":"Промо","promoOpenEnded":"Дата окончания не объявлена; тарификация со скидкой до дальнейшего уведомления, затем стандартный тариф","promoUntil":"Промо-цена до {date}, далее автоматически действует стандартный тариф","providerBilling":"Биллинг провайдеров и подписки","queueActive":"Задачи и история","queueClearFinished":"Очистить завершённые","queueEmpty":"Очередь пуста. Добавьте несрочную задачу для запуска в ближайшее внепиковое окно.","queueEnqueue":"Поставить в очередь на внепик","queueFallbackReason":"Переключено на новую сессию: {reason}","queueImport":"Импорт JSON","queueImportFormat":"Импорт должен быть непустым JSON-массивом строк промптов или объектов задач","queueImportHint":"JSON-массив строк промптов или объектов { prompt, cwd?, provider?, model? }; пропущенные поля берутся из текущего выбора. Весь пакет проверяется перед атомарной постановкой в очередь.","queueImportTooLarge":"Размер импорта превышает 10 МиБ; задачи не загружены","queueImported":"Импортировано задач: {count}","queueLoading":"Загрузка очереди…","queueModel":"Официальная модель с зональной тарификацией","queueNoOptions":"Нет доступной рабочей области или встроенной официальной модели DeepSeek с зональной тарификацией. Релей-зеркала не подходят.","queueOpenSession":"Открыть сессию","queuePrivacy":"Файл очереди доступен только владельцу; выполненные промпты попадают в логи сессий хоста. Не вводите пароли и секреты.","queuePromptLabel":"Промпт задачи","queuePromptPlaceholder":"Опишите несрочную задачу для автономного запуска. Постановка в очередь разрешает хосту выполнить её в ближайшее внепиковое окно.","queueRemoveHistory":"Удалить запись","queueRemoveQueued":"Убрать","queueReuseDone":"Продолжено в сессии {session}","queueReuseModelNote":"Используется текущая модель исходной сессии","queueReusePlanned":"Продолжится в сессии {session} (при недоступности будет создана новая сессия)","queueSafety":"Безопасность: запущенная задача продолжает работу при наступлении пика и не прерывается. Сбои и неизвестные результаты не перезапускаются автоматически.","queueSafetyIsolated":"Текущий режим: каждая задача выполняется в отдельной сессии с действующими разрешениями инструментов хоста.","queueSafetyReuse":"Текущий режим: задачи продолжаются в исходной сессии (сохраняя контекст и рабочую область), а при её недоступности запускаются в новой сессии.","queueStatusCompleted":"Завершено","queueStatusFailed":"Требует проверки","queueStatusQueued":"В очереди","queueStatusRunning":"Выполняется","queueStatusStarting":"Запуск","queueSubtitle":"Несрочные задачи запускаются строго в официальные внепиковые часы DeepSeek по одной","queueUnsupportedBody":"Для очереди требуются создание сессий, отправка промптов и стриминг от более нового хоста. Сейчас активен режим чтения: биллинг и оповещения работают, фиктивные задачи не создаются.","queueUnsupportedTitle":"Этот хост не поддерживает очередь задач","queueUntilOffPeak":"До внепика","queueUntilPeak":"До пика","queueWorkspace":"Рабочая область","quickQueueAttachments":"Черновики с вложениями или ссылками нельзя поставить в очередь — используйте обычный текст","quickQueueBusy":"Черновик сейчас отправляется — попробуйте добавить позже","quickQueueClear":"Очистить после добавления","quickQueueContext":"Не удалось определить текущую рабочую область или модель — повторите на более новом хосте","quickQueueDraftChanged":"Добавлено в очередь; черновик изменился и не был очищен","quickQueueEmpty":"Черновик пуст — сначала введите текст задачи","quickQueueEnqueue":"В очередь","quickQueueEnqueued":"Добавлено во внепиковую очередь; запуск по расписанию очереди","quickQueueEnqueueing":"Добавление…","quickQueueEntry":"Кнопка внепиковой очереди","quickQueueEntryHint":"Показывать кнопку внепиковой очереди и постановки задач рядом с полем ввода","quickQueueFailed":"Не удалось добавить в очередь: {message}","quickQueueReuseEntry":"Продолжать задачи в исходной сессии","quickQueueReuseEntryHint":"Если включено, задача продолжится в исходной сессии в ближайшее внепиковое окно (с сохранением контекста и рабочей области). Если сессия удалена, занята или в архиве — создаётся новая. По умолчанию выключено.","quickQueueRoute":"Эта рабочая область или модель не подходит — выберите официальную модель с зональной тарификацией","quickQueueToggle":"Внепиковая очередь","quickQueueUnsupported":"Этот хост не поддерживает добавление черновиков в очередь — обновите хост","quickQueueWaiting":"Задач в ожидании: {count}","rateBuiltin":"Встроенный","rateLive":"Актуальный","recharge":"Пополнить","rechargeHint":"Открыть официальную страницу пополнения провайдера","reconcileDismiss":"Понятно","reconcileDrift":"Официальный баланс {provider} изменился на {spent}, а панель зафиксировала {today}; разница обычно вызвана расходами других инструментов или API","relayBalance":"Баланс","relayKindNewApi":"New API","relayKindSub2Api":"Sub2API","relayKindUnknown":"Неизвестно","relayNoQuota":"Нет квоты","relayTag":"Релей","relayWindowUsed":"использовано","roleAssistant":"Ответ ассистента","roleCost":"Разбивка расходов","roleHint":"Оценка: выход рассчитан точно, вход распределён по размеру сообщений","roleTool":"Результаты инструментов","roleUser":"Ввод пользователя","rounds":"Стоимость за ход","roundsHint":"Последние {count} ходов · сверху сумма · заливка = пик/вне пика","roundsUnit":"ходов","searchEstimateHint":"Включает оценку стоимости {count} запросов веб-поиска (~{each} за запрос; события не логируются, настраивается через searchCallEstimateCny)","sessionOpen":"Открыть сессию","sessionOpenFailed":"Не удалось открыть сессию (возможно, она удалена или отсутствует в списке)","sessionOpenUnavailable":"Этот хост не поддерживает переход к сессиям","sessionOverflow":"Топ-{limit} из {total} сессий по расходам","sessionStaleBadge":"архив","sessionSubCalls":"вкл. субагентов, вызовов: {calls}","sessionSubCost":"вкл. субагентов {cost}","sessionSubRow":"Субагент","sessionTitle":"Название","sessionUntitled":"Сессия без названия","sessionViewerSearch":"Поиск сессий… (название / проект / id)","sessions":"Сессии","sessionsViewAll":"Показать все сессии ({count})","sessionsViewTop":"Показать топ-{count} сессий по расходам","settingsNavAbout":"О плагине","settingsNavAdvanced":"Дополнительно","settingsNavAlert":"Оповещения","settingsNavBudget":"Бюджет","settingsNavDisplay":"Отображение","settingsNavDisplayPref":"Предпочтения","settingsSearchEmpty":"Настройки по запросу «{query}» не найдены","settingsSearchPlaceholder":"Поиск настроек… (напр. бюджет, пик, цена)","settingsSectionDisplay":"Настройки отображения","shortcutOpenDashboard":"Открыть дашборд расхода и биллинга","siteListDisplay":"Списки релеев","siteListDisplayHint":"Скрывать неопознанные строки-заглушки в списке квот релеев","staleLedgerNotice":"Сессий со старым форматом архива: {count} (логи удалены, стоимость пересчитана по каталогу); атрибуция может быть неточной","staleSnapshotNotice":"Статистика пересчитывается — показаны результаты последнего завершённого расчёта (названия сессий могут отставать)","statsLoadFailed":"Не удалось прочитать данные об использовании; показатели ниже могут быть неполными","streakDays":"Серия","subscriptionAutoDetect":"Авто","subscriptionBilling":"Биллинг","subscriptionExhausted":"Исчерпано","subscriptionFeePerMonth":"{amount}/мес","subscriptionInvalid":"Некорректный ответ","subscriptionMonthly":"За месяц","subscriptionNoApi":"Провайдер не предоставляет API расхода","subscriptionNotConfigured":"Ключ не задан","subscriptionRateLimited":"Лимит запросов","subscriptionRemaining":"осталось {pct}%","subscriptionReset":"Сброс {date}","subscriptionSession":"Текущая","subscriptionTag":"Тариф","subscriptionUnauthorized":"Неверный ключ","subscriptionUnavailable":"Недоступно","subscriptionWeekly":"За неделю","subscriptionsStale":"Не удалось обновить подписки — показаны кэшированные данные","tabAgents":"Агенты","tabOverview":"Обзор","tabPricing":"Тарифы","tabProviders":"Счета","tabQueue":"Очередь","tabSettings":"Настройки","tabToken":"Токены","tabTrends":"Тренды","thInputHit":"Вход (попадание в кэш)","thInputMiss":"Вход (промах кэша)","thModel":"Название модели","tierAlertEnterOff":"Внепиковый тариф (скидка 50%) начнётся через {minutes} мин","tierAlertEnterOffZhipu":"Внепиковые часы Zhipu через {minutes} мин — списание кредитов снизится до 50%","tierAlertEnterPeak":"Пиковый тариф (2×) начнётся через {minutes} мин — несрочные вызовы можно отложить","tierAlertEnterPeakZhipu":"Пиковые часы Zhipu через {minutes} мин — списание кредитов Coding Plan по полной ставке","tierOff":"Вне пика","tierPeak":"Пик","tierToOff":"до внепика","tierToPeak":"до пика","title":"Использование","todayCost":"Сегодня","todayNoConsumption":"Сегодня расхода не было","todayOnly":"Только за сегодня","todayRate":"Тариф сегодня","tokenByModel":"Токены по моделям","tokenCacheWrite":"запись в кэш","tokenDaily":"Токены по дням","tokenExport":"Экспорт токенов","tokenExportCsv":"CSV токенов по дням","tokenHit":"Вход (попадание в кэш)","tokenHitShort":"Кэш","tokenIo":"Вход / выход","tokenMiss":"Вход (промах кэша)","tokenMissShort":"Промах","tokenOutput":"Выход","tokenPeak":"Пиковый день","tokenReasoningShare":"Доля рассуждений","tokenReasoningShort":"рассуждения","tokenShare":"Доля","tokenTotal":"Всего токенов","tokenViewModel":"По моделям","tokenViewStructure":"Структура","tokens":"Токены","toolName":"Инструмент","toolRank":"Вызовы инструментов","trend":"Ежедневные расходы и вызовы","trend30d":"30Д","trend7d":"7Д","trendEmpty":"Данных для графика пока нет","trendMetric":"Метрика тренда","trendMetricCost":"Расходы","trendMetricTokens":"Токены","trendTotal":"Итого","triggerMonth":"Расходы за месяц","triggerMonthTokens":"Токены за месяц","triggerToday":"Расходы за сегодня","triggerTodayTokens":"Токены за сегодня","triggerWeekTokens":"Токены за неделю","ubOff":"Льгота","ubPeak":"Пик","ubStd":"Станд.","uncatalogued":"Нет в каталоге","unknownChannelHint":"Канал не зарегистрирован в конфигурации плагина; сторону оплаты невозможно подтвердить, поэтому расходы не включены в итоги, но статистика использования учитывается.","unknownTag":"Неизвестно","unpricedFix":"Задать цену","unpricedHint":"Модели без тарифа ({count}), их стоимость считается как 0: {models}","unpricedMore":"и ещё {count}","unreadableFormatNotice":"Из них в нечитаемом для хоста формате: {count} (новые форматы восстановятся после обновления хоста; устаревшие v0/v3 требуют разовой миграции)","unreadableNoLedgerNotice":"Из них без архивной истории (совсем не учтены): {count}","unreadableNotice":"Расход в {count} сессиях учтён не полностью (исходные логи не затронуты, данные не потеряны)","usageStatsTool":"Подключать инструмент статистики расхода","usageStatsToolHint":"Позволяет модели запрашивать расход и стоимость в чате; потребляет контекст при каждом запросе, поэтому для разработки лучше держать выключенным","userPriceAdd":"Добавить","userPriceCurrency":"Валюта","userPriceModel":"Модель","userPriceNormal":"Стандартная цена","userPriceOffPeak":"Внепиковая цена","userPriceRemoveSelected":"Удалить выбранные","userPriceSave":"Сохранить","userPriceSelect":"Выбрать эту строку","userPriceSource":"Источник (адрес релея)","userPriceSourceHint":"Пусто = по умолчанию; напр. https://api.relay.com","userPrices":"Свои цены","userPricesHint":"Укажите фактические цены за 1M токенов — основные представления будут пересчитаны. Выберите модель из списка. Оставьте источник пустым для цены по умолчанию или укажите адрес релея. Заполните все три поля внепиковых цен для расчёта пик/вне пика или оставьте пустыми для фиксированного тарифа.","weekCost":"Расходы за неделю","yearCost":"За год"}}
```

#### 缺口

- 动态加载插件的实际俄语覆盖未知
  **影响**：目录有词条仍可能漏掉异步文案、动态错误和新版界面
  **进一步探讨**：固定同一宿主版本，按设置、导航、错误回执检查动态路径并登记未翻译条目

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 切换与卸载能恢复哪些 locale 状态？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主正常登记走原注册器。遇重复 locale 时，包内适配器可能原位合并字典并发起刷新。新版可返回自己的清理回调，但这里只删除跟踪集合的记录，证据不支持把已合并词条恢复到注册前。浏览器观察者另有生命周期，不能由调用一个回调推断全部文本已还原。

#### 证据与依据

**依据 1 · 源码核查**：[lib/safe-locale-proxy.js:45-76](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/safe-locale-proxy.js#L45-L76)

重复词典合并与本轮清理回调。

<details>
<summary>查看原文（32行）</summary>

```text
  localeService.register = function safeRegister(ns, langOrLocales, dict) {
    try {
      return origRegister.call(localeService, ns, langOrLocales, dict)
    } catch (err) {
      const msg = String(err?.message || err)
      if (msg.includes('already has locale')) {
        const pairs = typeof langOrLocales === 'string'
          ? [[langOrLocales, dict]]
          : Object.entries(langOrLocales || {})
        const dicts = localeService.dicts
        if (dicts instanceof Map) {
          let nsMap = dicts.get(ns)
          if (!nsMap) {
            nsMap = new Map()
            dicts.set(ns, nsMap)
          }
          for (const [loc, d] of pairs) {
            if (nsMap.has(loc)) {
              const target = nsMap.get(loc)
              if (target && typeof target === 'object' && d && typeof d === 'object') {
                Object.assign(target, d)
              }
            } else {
              nsMap.set(loc, d)
            }
          }
          if (typeof localeService.publish === 'function' && localeService.snapshot) {
            try { localeService.publish(localeService.snapshot.active, false) } catch { /* bestEffort */ }
          }
          return () => {
            externalNamespaces.delete(ns)
          }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:438-447](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/client.js#L438-L447)

DOM 观察者可断开。

<details>
<summary>查看原文（10行）</summary>

```text
if (filteredNodes.length > 0){sub.callback(filteredNodes,records)}}else{sub.callback(allNodes,records)}} catch (err){if (typeof console !== 'undefined' && console.warn){console.warn('dsh-russian-lang: DomMutationMultiplexer handler error:',err)}}}}
flushSync(){if (this.rafId !== null){this._cancel(this.rafId)
this.rafId = null}
this._flush()}
disconnect(){if (this.observer){try {this.observer.disconnect()} catch (err){void err}
this.observer = null}
if (this.rafId !== null){this._cancel(this.rafId)
this.rafId = null}
this.queuedRecords = []
this.queuedNodes = []}}
```

</details>

#### 缺口

- 重复注册后旧词条能否还原未测
  **影响**：已有译文可能在停用和切回语言后仍残留
  **进一步探讨**：在两个虚构命名空间比较注册前、反复注册、停用与重载后的词条

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 代理周边的字典读取与翻译如何控制？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

固定版在已有本机请求校验上收紧了非回环来源的变更请求，并为翻译调用增加进程内按地址计数的节流。字典读与变更分别走不同判断。反向代理部署需经管理员独立核宿主身份校验、代理连接属性和真实限流边界，不能把插件的请求校验视为认证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/translator.js:197-213](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/translator.js#L197-L213)

先核明示可信的主机范围。

<details>
<summary>查看原文（17行）</summary>

```text
export function isTrustedLocalRequest(request, ctx) {
  const host = header(request, 'host')
  if (typeof host !== 'string' || host === '') return false
  let hostUrl
  try {
    hostUrl = new URL('http://' + host)
  } catch {
    return false
  }

  const extraHosts = trustedHostnames(ctx)

  // 1. Host hostname MUST be allowed loopback or LAN host (DNS Rebinding protection: #536)
  //    or a host this deployment explicitly declared trustworthy.
  if (!isAllowedLocalOrLanHost(hostUrl.hostname, extraHosts)) {
    return false
  }
```

</details>

**依据 2 · 源码核查**：[lib/translator.js:225-236](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/translator.js#L225-L236)

按方法和连接来源拒绝缺可信来源的非回环变更请求。

<details>
<summary>查看原文（12行）</summary>

```text
  const method = String(request?.method || '').toUpperCase()
  const isSafeRead = method === 'GET' || method === 'HEAD'

  // #639 / GH-53: Для мутирующих (POST и др.) запросов из LAN Origin обязателен.
  // Для read-only GET/HEAD браузеры по спецификации Fetch не шлют Origin на same-origin запросах:
  // проверяем Referer (если присутствует) и допускаем same-origin чтение словарей.
  const remoteAddr = request?.socket?.remoteAddress
  if (remoteAddr && !isLoopback(remoteAddr)) {
    if (origin === undefined || origin === 'null') {
      if (!isSafeRead) {
        return false
      }
```

</details>

**依据 3 · 源码核查**：[lib/translator.js:405-415](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/translator.js#L405-L415)

翻译滑动窗口按连接地址计数。

<details>
<summary>查看原文（11行）</summary>

```text
// #639: In-memory sliding-window rate limiting for /translate (60 req/min per IP)
const translateRateLimit = new Map()

export function checkTranslateRateLimit(ip, maxReqs = 60, windowMs = 60000) {
  const now = Date.now()
  let timestamps = translateRateLimit.get(ip) || []
  timestamps = timestamps.filter((t) => now - t < windowMs)
  if (timestamps.length >= maxReqs) return false
  timestamps.push(now)
  translateRateLimit.set(ip, timestamps)
  return true
```

</details>

#### 缺口

- 实际反向代理的账户鉴权和地址节流未验证
  **影响**：代理可能合并地址计数，页面能用也不能证明按用户隔离
  **进一步探讨**：通过管理员配置的正式入口观察合法会话和拒绝回执，记录多用户的限流统计

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证翻译有帮助且可退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先以同一 DSH 版本和临时 Profile 核常用设置、原生语言切换、社区插件提示和斜杠命令。个人词典可以改善不合习惯的词条，别名必须对照原指令。选择是否启用外部翻译，并把额外模型用量与失败次数记入成本。若错译影响关键操作，暂停补译并回到原语言，重载后再确认恢复。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:86-102](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/package.json#L86-L102)

Node、Cordis 与宿主依赖声明，固定 test 仅语法检查。

<details>
<summary>查看原文（17行）</summary>

```text
  "engines": {
    "node": ">=22",
    "dsh": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0"
  },
  "scripts": {
    "test": "node --check lib/index.js && node --check lib/client.js"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "~4.0.4 || ~4.0.5 || ~4.0.6-alpha.1 || ~4.1.0",
    "@deepseek-ai/dsh-client-locale": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0",
    "@deepseek-ai/dsh-client-ui-settings": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0",
    "@deepseek-ai/dsh-client-ui-slots": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0",
    "@deepseek-ai/dsh-commands": ">=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0",
    "@deepseek-ai/dsh-home-paths": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0",
    "@deepseek-ai/dsh-host-webserver": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0",
    "@deepseek-ai/dsh-settings": "0.2.0-rc.2 || >=0.2.1-rc.2 <0.2.2-0 || >=0.2.2-0 <0.3.0",
    "@deepseek-ai/schemastery": "~3.18.4 || ~3.18.5 || ~3.18.6-alpha.1 || ~3.19.0",
```

</details>

**依据 2 · 源码核查**：[lib/index.js:69-86](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/index.js#L69-L86)

个人覆盖、别名和翻译配置。

<details>
<summary>查看原文（18行）</summary>

```text
export const Config = z.object({
  enabled: vol(z.boolean().default(true)),
  overrides: vol(z.dict(z.string()).required(false)),
  typography: vol(z.object({
    enabled: z.boolean().required(false),
    yo: z.boolean().required(false),
    liveInput: z.boolean().required(false)
  }).required(false)),
  agentPrompt: vol(z.boolean().required(false)),
  agentPromptPreset: vol(z.string().required(false)),
  slashAliases: vol(z.boolean().required(false)),
  layoutConversion: vol(z.boolean().required(false)),
  layoutBadge: vol(z.boolean().required(false)),
  quickSwitch: vol(z.boolean().required(false)),
  complementOnly: vol(z.boolean().required(false)),
  domScanner: vol(z.boolean().required(false)),
  translateEngine: vol(z.string().required(false)),
  localApiUrl: vol(z.string().required(false))
```

</details>

**依据 3 · 源码核查**：[lib/index.js:180-192](https://github.com/GooDAnDReaDY/dsh-russian-lang/blob/ed8236e9eb056b6e4e0be1f448a434d87e261bef/lib/index.js#L180-L192)

宿主侧注册及清理别名。

<details>
<summary>查看原文（13行）</summary>

```text
  // Значения — через readSettings() (volatile-рефы на 0.1.7+, документ
  // провайдера на легаси). Пересинхронизация: loader/volatile-update
  // (свой ctx, 0.1.7) и settings/updated (старые ядра).
  // #548: нативные русские слэш-команды через Cordis-сервис commands (@deepseek-ai/dsh-commands)
  if (typeof ctx.inject === 'function') {
    ctx.inject(['commands'], (cmdCtx) => {
      const dispose = registerSlashAliases(cmdCtx, readSettings)
      if (typeof cmdCtx?.effect === 'function' && typeof dispose === 'function') {
        cmdCtx.effect(() => dispose, 'russian-lang: slash commands')
      }
    })
  } else {
    registerSlashAliases(ctx, readSettings)
```

</details>

#### 缺口

- 关键操作误译和退出后的恢复耗时未量化
  **影响**：返工、模型调用及切换可能抵消阅读收益
  **进一步探讨**：在临时配置比较常用操作时间和失误数，停用并重载核原界面，按供应商记录核翻译用量

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
