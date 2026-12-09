---
title: Customer Journey Analytics護欄
description: 瞭解Customer Journey Analytics的護欄
solution: Customer Journey Analytics
feature: Administration
role: Admin
exl-id: f093ac54-7d31-449b-a441-a65856a1d535
TQID: 'https://experienceleague.adobe.com/vNCqAk1-4e34AJrXqzHJgrTDtly-FZTqOGRISjkX5Q8'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: c793e65dbd291209fa2c5382f32ae58c40aae6db
workflow-type: tm+mt
source-wordcount: '2491'
ht-degree: 9%
---
# Customer Journey Analytics護欄

本檔案提供Customer Journey Analytics各種元件的限制。 如需護欄、範圍設定引數和權益，請參閱[Customer Journey Analytics的產品說明](https://helpx.adobe.com/tw/legal/product-descriptions/customer-journey-analytics.html)、[Adobe Analytics附加元件的產品說明： Customer Journey Analytics](https://helpx.adobe.com/tw/legal/product-descriptions/adobe-analytics-addon-customer-journey-analytics.html)，或[Customer Journey Analytics B2B edition的產品說明](https://helpx.adobe.com/tw/legal/product-descriptions/customer-journey-analytics-b2b.html)。

## 限制型別

本檔案有兩種預設限制：

| 護欄型別 | 說明 |
|----------|---------|
| **效能護欄（軟性限制）** | 效能護欄是與使用案例範圍相關的使用限制。 超過效能護欄時，您可能會遇到效能降低和延遲的問題。 Adobe對這類效能降低不負任何責任。 客戶若持續超過效能護欄，可選擇授權額外的容量，以避免效能降低。 |
| **系統強制的護欄（硬限制）** | Customer Journey Analytics UI或API會強制執行系統強制的護欄。 這些限制不得超過，因為UI和API會封鎖您這樣做或傳回錯誤。 |

{style="table-layout:auto"}

限制的某些功能及其相關值取決於您有權使用的Customer Journey Analytics套件。

>[!NOTE]
>
>本檔案概述的值可能會因產品持續改善而有所變更。 請定期回訪以取得更新消息。 如果您有興趣瞭解自訂限制，請聯絡客戶服務代表。

## 臨機SQL查詢

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 重試逾時 | 90 | 系統強制的護欄 | 報表引擎回應要求所花時間太長而傳回結果（可能是因為其他同時發出的要求）前的秒數上限，因此可再次要求。 |
| 請勿重試逾時 | 600 | 系統強制的護欄 | 臨機SQL查詢逾時前的秒數上限。 若無其他規定，報告引擎報告請求傳回結果所花時間過長，且不應重試之前的最大秒數。 此請求極有可能因為背景處理序中的問題而無法傳回結果。 |
| 量度 | 150 | 系統強制的護欄 | 請求中的最大量度數。 |
| 互動式查詢輸出列 | 50,000 | 系統強制的護欄 | 除非另有指定，否則傳回的預設列數。 |

{style="table-layout:auto"}

## Analysis Workspace專案

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 每個表格的可見列數 | 400 | 系統強制的護欄 | Analysis Workspace專案中任何自由表格的可見列數上限。 |
| 每個資料表的可匯出資料列 | 50,000 | 系統強制的護欄 | 每個單一維度可匯出的最大列數。 |
| 每個專案的面板 | 15 | 系統強制的護欄 | 每個專案最多[個面板](../analysis-workspace/home.md#panels)個。 |
| 每個面板的視覺效果 | 25 | 系統強制的護欄 | 每個面板最多[個視覺效果](../analysis-workspace/home.md#visualizations)個。 |
| 每個自由表格的衍生欄位 | 5 | 系統強制的護欄 | 單一自由表格中不同衍生欄位的最大數量。 |
| 每個專案的註解 | 1,000 | 系統強制的護欄 | 每個專案的最大評論數量。 |
| 每個評論的回覆 | 100 | 系統強制的護欄 | 每個評論的最大回複數。 |
| 每個註解的影像 | 5 | 系統強制的護欄 | 每個註解的最大影像數量。 |
| 影像大小 | 2 | 系統強制的護欄 | 每個影像的最大上傳大小(MB)。 |

{style="table-layout:auto"}


<!-- at flatview GA, add: - Dimension columns per freeform table - 5 - System-enforced guardrail - Maximum number of dimensions per freeform table. -->

<!--

## Attribution AI

| Name |  Value | Description | PD? |
|---|--:|---|:---:|
| Attribution AI models | 35 | Maximum number of Attribution AI Model per year to analyze the impact of up to an average of 60 independent touchpoints on a specified conversion event.  | ![check](/help/assets/icons/Checkmark.svg)  |
| Region based iterations | 10 | Maximum number of region-based iterations of each Attribution AI model. | ![check](/help/assets/icons/Checkmark.svg)  |
| Export Insights batches | 12 | Maximum number of export batches times the number of authorized Attribution AI Insights per year. | ![check](/help/assets/icons/Checkmark.svg) |

-->

## 客群

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 對象區段 | 20 | 系統強制的護欄 | 每個對象最多[個區段](../components/segments/seg-overview.md)個。 |
| 對象身分的數量 | 2000萬 | 系統強制的護欄 | 每個對象的最大身分數量。 |
| 對象重新整理頻率 | 4 | 系統強制的護欄 | 可以重新整理[對象](../components/audiences/audiences-overview.md)的頻率上限（小時）。 |
| 對象重新整理回顧期間 | 90 | 系統強制的護欄 | 重新整理回顧期間的最大天數。 |
| 重新整理對象到期日 | 13 | 系統強制的護欄 | 對象從建立日期起停止重新整理的最大月數。 客戶可再延長13個月。 |
| 重新整理對象的數量 | 75 - 150 | 系統強制的護欄 | 設定為以排定的頻率重新整理[&#128279;](/help/components/audiences/publish.md#audience-builder)的個對象數上限（一次性重新整理不計入此限制）。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |

{style="table-layout:auto"}

另請參閱Experience Platform [Real-time Customer Data Platform護欄](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/rtcdp/guardrails/overview)。


## 自動化資料集有效期

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|:---:|
| 工單 | 20 | 系統強制的護欄 | 每月自動資料集到期工作單的最大數量。 |

{style="table-layout:auto"}



## 連線、資料檢視、專案

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 專案 | 50,000 | 系統強制的護欄 | 組織的最大專案數量。 |
| 每個組織的資料檢視數 | 5,000 | 系統強制的護欄 | 組織最多[個資料檢視](../data-views/data-views.md)個。 |
| 每個連線的資料檢視次數 | 500-1000 | 系統強制的護欄 | 連線的最大資料檢視數量。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |
| 資料集 | 100 | 系統強制的護欄 | 每個連線最多[個資料集](https://experienceleague.adobe.com/docs/experience-platform/catalog/datasets/overview.html?lang=zh-Hant)個。 |
| 連線 | 1000 | 系統強制的護欄 | 組織的[連線](../connections/overview.md)數目上限。 |
| 連線標題 | 500 | 系統強制的護欄 | 連線標題的最大字元數。 |
| 量度 | 5,000 | 系統強制的護欄 | 資料檢視中的最大量度數量。 |
| 維度 | 5,000 | 系統強制的護欄 | 資料檢視中的最大維度數量。 |
| 附註標題 | 100 | 系統強制的護欄 | 附註標題的最大字元數。 |
| 附註說明 | 250 | 系統強制的護欄 | 附註說明的最大字元數。 |
| 結構描述欄位 | 10 | 系統強制的護欄 | 定義[衍生欄位](../data-views/derived-fields/derived-fields.md)的規則時，結構描述欄位的最大數量（不包括標準欄位）。 |
| 查詢/設定檔欄位 | 3 | 系統強制的護欄 | 為衍生欄位定義規則時，結構描述欄位（不包括標準欄位）數量上限內的查閱或設定檔結構描述欄位數量上限。 |
| 衍生欄位 | 100 - 500 | 系統強制的護欄 | 每個連線的最大衍生欄位數。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |

{style="table-layout:auto"}


## 資料傳輸限制

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 欄位 | 10,000 | 系統強制的護欄 | 資料集中每列的屬性或欄位數上限。 |
| 唯一字串 | 1000萬 — 10億 | 系統強制的護欄 | 每個查詢資料集的最大唯一索引鍵數。 取決於Customer Journey Analytics套件（請參閱產品說明）。<ul><li>Foundation：1000萬。</li><li>Select：1億。</li><li>Prime：2.5億。</li><li>Ultimate：10億</li><ul> |
| 每人列數 | 100萬 | 系統強制的護欄 | 連線中指定月份每個不重複人員ID的最大列數。 |
| 每日列數 | 25億 | 效能護欄 | 連線中每天的最大平均列數。 |
| 每年每個連線的列數 | 因指定的資料中心而異（如需詳細資訊，請參閱說明） | 效能護欄 | 連線中每年的列數限制。 以下所列出的限制可能會隨著時間而增加，以允許每個連線有更多的列。 <p>列數限制會依您指定的資料中心而有所不同，如下所示：</p><ul><li>**美國Azure （美國客戶的預設值）**：約5,000億（約每月420億）</li><li>**美國AWS （美國客戶可索取）**：約2,500億（約每月210億）</li><li>**阿姆斯特丹**：約2,500億（約每月210億）</li><li>**加拿大**：約2,500億（約每月210億）</li><li>**所有其他資料中心**：250億（約每月20億）</li></ul><p>如果您希望超出這些限制且想要避免效能降低問題，請聯絡您的Adobe客戶團隊以討論替代設定。</p><p>組織可在最初實作AEP+應用程式時選擇資料中心。 這項決定通常是根據每位客戶自己的資料駐留要求而定。 選擇資料中心時，應考量所有AEP+應用程式使用案例（不只是Customer Journey Analytics中的列磁碟區）。</p><p>如需如何檢視指派給哪個資料中心的詳細資訊，請參閱[Customer Journey Analytics託管位置](/help/technotes/data-centers.md)。</p> |
| 列大小 | 2 | 效能護欄/系統強制的護欄 | 擷取到Customer Journey Analytics的每列資料的平均大小(KB) （軟性限制）。 列大小的靜態限制取決於Experience Platform中資料擷取的護欄。 |

{style="table-layout:auto"}

另請參閱Experience Platform [資料擷取的護欄](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=zh-Hant)。


## 目的地資料匯出

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 資料匯出 | 授權的資料湖儲存空間總數 | 效能護欄 | 客戶可使用目的地資料集匯出，將資料湖中的客戶資料匯出至授權的資料湖儲存空間總數。 |
| 可用的資料集 | 設定檔和事件 | 系統強制的護欄 | 透過來源、Web SDK、Mobile SDK、Analytics Data Connector和Audience Manager擷取或收集資料後，在Experience Platform UI中建立事件、設定檔或查詢資料集。 |

{style="table-layout:auto"}

另請參閱Experience Platform [資料集匯出護欄](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/destinations/guardrails#dataset-exports)


## 資料登陸區域

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 每個沙箱的資料登陸區域 | 1 | 系統強制的護欄 | 每個沙箱的最大資料登陸區域數量。 |
| 資料儲存 | 7 | 系統強制的護欄 | 資料在刪除前會先儲存在資料登陸區域的最大天數。 |

{style="table-layout:auto"}


## 欄位型拼接

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 拼接資料集 | 5 - 50 | 系統強制的護欄 | 每個客戶的最大拼接資料集數量。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |
| 回填長度 | 6 - 25 | 系統強制的護欄 | 回填資料的最大月數。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |
| 重播時段/重播頻率 | 1/1 - 30/7 | 系統強制的護欄 | 最大回顧期間（以天為單位）/重播頻率。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |

{style="table-layout:auto"}


## 圖表型拼接

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 拼接資料集 | 15 - 50 | 系統強制的護欄 | 每個客戶的最大拼接資料集數量。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |
| 回填長度 | 6 - 25 | 系統強制的護欄 | 回填資料的最大月數。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |
| 重播時段/重播頻率 | 1/1 - 30/7 | 系統強制的護欄 | 最大回顧期間（以天為單位）/重播頻率。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |


## B2B個人與帳戶拼接

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 短期回顧期間/重播頻率 | 7/7 | 系統強制的護欄 | 以天為單位的回顧期間/以天為單位的重播頻率。 每週[B2B帳戶拼接人員](../stitching/b2b/b2b-person-to-account-stitching.md#data-update-schedule)都會更新過去7天的資料。 |
| 長期重播視窗/重播頻率 | 3至6個月/每月 | 系統強制的護欄 | 每個月，帳戶拼接的B2B人員都會更新過去3個月(Prime)或6個月(Ultimate)的資料。 |

{style="table-layout:auto"}


## 區段和計算量度

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 每個區段的容器 | 50 | 系統強制的護欄 | 每個區段的容器數上限。 |
| 每個計算量度的量度 | 25 | 系統強制的護欄 | 每個計算量度的最大量度數。 |
| 每個區段的量度和維度 | 25 | 系統強制的護欄 | 每個區段的最大不重複量度和維度數量。 |
| 每個區段的巢狀容器 | 10 | 系統強制的護欄 | 每個區段的巢狀容器數上限。 |
| 每個區段的規則 | 100 | 系統強制的護欄 | 每個區段的最大規則數。 |
| 每個區段每個Dimension的字串比較 | 100 | 系統強制的護欄 | 每個區段每個維度的最大字串比較數量。 |
| 計算量度 | 50,000 | 系統強制的護欄 | 組織的計算量度數上限。 |
| 區段 | 50,000 | 系統強制的護欄 | 可為組織定義的最大區段數。 |
| API 呼叫 | 120 | 系統強制的護欄 | 每分鐘API要求數（每6秒12個要求）。 |

{style="table-layout:auto"}


## 行動應用程式

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 圖磚 | 16 | 系統強制的護欄 | 每個計分卡的最大圖磚數。 |
| 區段 | 10 | 系統強制的護欄 | 每個計分卡的最大區段數。 |
| 維度 | 10 | 系統強制的護欄 | 每個計分卡的最大維度數量。 |

{style="table-layout:auto"}

## Report Builder

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 活頁簿檔案大小 | 5 | 系統強制的護欄 | 排程活頁簿的檔案大小上限（以MB為單位）。 |
| 資料區塊 | 1000 | 系統強制的護欄 | 每個活頁簿最多[個資料區塊](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=zh-hant)個。 |
| 量度 | 20 | 系統強制的護欄 | 每個資料區塊的最大量度數。 |
| 日期範圍範圍 | 13 | 系統強制的護欄 | 每個資料區塊可跨越之日期範圍的最大月數。 |
| 資料列 | 50,000 | 系統強制的護欄 | 每個資料區塊的最大列數。 |

{style="table-layout:auto"}


## 完整表格匯出

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 每份報告的列數 | 300萬 — 3億 | 系統強制的護欄 | 每個報表的最大報表列數。 值會因Customer Journey Analytics套件而異（請參閱產品說明）。 |
| 每個表格的維度 | 10 | 系統強制的護欄 | 每個表格的最大維度數。 |
| 每個表格的量度 | 10 | 系統強制的護欄 | 每個資料表的量度數上限。 |
| 排程頻率 | 1 | 系統強制的護欄 | 匯出作業可以每天排程一次(1)，或以較長的排程進行（例如：每2天或每週排程一次）。 |

{style="table-layout:auto"}


## 共用的量度和共用的維度

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 共用程式庫 | 1 | 系統強制的護欄 | 連線的共用程式庫數上限。 |
| 共用的量度 | 10,000 | 系統強制的護欄 | 每個共用程式庫的共用量度數上限。 |
| 共用維度 | 10,000 | 系統強制的護欄 | 每個共用程式庫的共用維度數上限。 |

{style="table-layout:auto"}


## Data Insights 代理

<!-- FOLLOW-UP: Data Insights Agent has been replaced by Coworker, but the data view setting is still in the UI. Confirm with the SME whether this guardrail still applies. -->

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 資料檢視 | 50 | 系統強制的護欄 | 可為Data Insights Agent啟用的資料檢視最大數量。 啟用更多資料檢視時，Data Insights Agent只能使用最常用的資料檢視。 此護欄不會影響定義您可為連線或組織內定義的最大資料檢視數的[護欄](#connections-data-views-projects)。 |


## Customer Journey Analytics B2B Edition

| 名稱 | 值 | 限制型別 | 說明 |
|---|--:|---|---|
| 可報告商務人士設定檔(BPP)可報告列 | 100萬 | 效能護欄 | 每1000個可報告企業人員設定檔的平均可報告列。 |
| 每個帳戶的可報告資料列 | 1百萬 — 3百萬 | 效能護欄 | 指定月份中每個帳戶的最大可報告列數（軟性限制）。 |


## 延遲

>[!NOTE]
>
>以下處理時間是護欄，而不是合約服務等級協定(SLA)。 延遲會依客戶組態、資料磁碟區和消費者應用程式而有所不同。 實際的處理速度通常更快。 請參閱您的Customer Journey Analytics合約，以瞭解特定合約條款及SLA。 如需詳細資訊，請參閱Experience Platform [資料擷取的護欄](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=zh-Hant)。

| 資料流程 | 預期延遲 |
|---|---|
| Adobe Analytics到Adobe Analytics Source聯結器（啟用A4T） | &lt; 30分鐘 |
| Adobe Analytics Source Connector到即時客戶個人檔案（A4T未啟用） | &lt; 2分鐘 |
| Adobe Analytics Source Connector到即時客戶個人檔案（A4T已啟用） | &lt; 30分鐘 |
| 資料從Edge Network擷取至Data Lake或串流擷取 | &lt; 60分鐘 |
| 資料從Adobe Analytics Source Connector擷取至Data Lake | &lt; 2.25小時 |
| 將資料從資料湖擷取至Customer Journey Analytics | &lt; 90分鐘 |
| 彙整（選擇性功能；如需詳細資訊，請參閱[彙整概觀](../stitching/overview.md)） | &lt; 4小時 |
| Adobe Analytics Source Connector回填少於100億個事件（最多13個月的歷史資料） | &lt; 4週 |
| 將對象發佈到即時客戶個人檔案，包括自動建立串流區段，並允許區段準備好接收資料。 | ≈ 60分鐘 |
| 重新整理對象的頻率 | 每4小時、每天、每週、每月重新整理一次。 |

| 即時報表延遲 | 預期延遲 |
|---|---|
| Edge Network SDK / API移入Edge Network | &lt; 7分鐘 |
| 串流聯結器 | &lt; 17分鐘 |
| Adobe Analytics來源聯結器 | &lt; 17分鐘 |
| 其他來源聯結器（包括批次資料） | &lt; 25小時 |

{style="table-layout:auto"}
