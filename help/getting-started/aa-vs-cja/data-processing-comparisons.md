---
title: 比較 Adobe Analytics 和 Customer Journey Analytics 報告功能的資料處理
description: 了解各種報告功能的資料處理差異
exl-id: e3deedb2-0171-4fc2-9127-b9543603d4f0
feature: Basics
role: User
TQID: 'https://experienceleague.adobe.com/Gr0XohCP1P57crLYW34oL-tr9kFuC6E-VxjWYtqEEdA'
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
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: c0173fff-a288-46f9-94aa-2b9ca0aa9ac1
    internal-label: Basics
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: d4dd3614d45f87aed10125d7119eb502ef979276
workflow-type: tm+mt
source-wordcount: '1373'
ht-degree: 58%
---
# 比較 Adobe Analytics 和 Customer Journey Analytics 之間的資料處理

您通常需要先處理資料，才能將其用於報告中。 從收集資料到產生報告或視覺化過程中，您可以在多個階段處理這些資料。

在Adobe Analytics中，大部分的資料處理作業會在收集資料後立即執行，且在資料傳送至報表套裝後為永久性。 VISTA規則、處理規則和行銷管道處理規則等功能可用於支援此&#x200B;**收集時間處理**。
在報表時間，您可以套用其他處理，例如劃分維度、套用細分或選取不同的歸因模型。 「**報告時間處理**」是動態進行的。

在 Adobe Analytics 中，報告時間處理通常代表處理量比收集時進行的要少。

![Adobe Analytics 收集時間處理](../assets/aa-processing.png)

相比之下，Customer Journey Analytics的設計可在組織和儲存資料之前，將收集時間的前端處理需求降到最低。 Customer Journey Analytics的底層架構可在報表時間處理儲存的資料。 Customer Journey Analytics不僅在Analysis Workspace中提供強大的報表時間處理功能。 透過資料檢視中[元件](/help/data-views/component-settings/overview.md)和[衍生欄位](/help/data-views/derived-fields/derived-fields.md)的定義，可提供額外的報告時間處理功能。

![&#x200B; Customer Journey Analytics 報告時間處理](../assets/cja-processing.png)

<!--For a comparison of all the options to transform and filter data on its way from Experience Platform to your reports, see [Transform and filter data](/help/getting-started/transform-filter-data.md).-->

瞭解各種報告功能的資料處理差異，有助於瞭解哪些量度可用於哪裡，以及其不同的原因。

例如，*次造訪*&#x200B;在資料處理時定義為Adobe Analytics中的量度。 而且&#x200B;*個工作階段*&#x200B;在報告時會計算為Customer Journey Analytics中的量度。 因此，根據Customer Journey Analytics資料檢視中工作階段定義的規則，這兩個量度可能會有所不同。

此外，Analytics會在資料收集時，透過可用的[識別方法](https://experienceleague.adobe.com/zh-hant/docs/analytics/implementation/id/overview)來識別&#x200B;*不重複訪客*。 Customer Journey Analytics透過在連線的事件[資料集設定](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-connections/create-connection#dataset-settings)中設定為人員ID的欄位，識別&#x200B;*人員*。



## 術語 {#terms}

下表定義套用至 Adobe Analytics 和 Customer Journey Analytics 之不同處理邏輯類型的術語：

| 詞語 | 定義 | 附註 |
| --- | --- | --- |
| 收集時間處理 | 在儲存資料供報告和分析之前，收集和處理資料時執行的邏輯。 | 這個邏輯被「寫入」歷史資料，通常不容易改變。 |
| 報告時間處理 | 執行報告時執行的邏輯。 | 此邏輯可以在報告執行階段，以非破壞性方式套用至未來和歷史資料。 |
| 點擊層級的邏輯 | 在逐列層級套用的邏輯。 | 範例：處理規則、VISTA、某些行銷管道規則。 |
| 造訪層級邏輯 | 在造訪層級套用的邏輯。 | 範例：造訪和工作階段定義。 |
| 訪客層級邏輯 | 在人員層級套用的邏輯。 | 範例：跨裝置/跨管道人員拼接。 |
| 區段邏輯 | 評估事件/造訪/個人 (事件/工作階段/個人) 區段規則。 | 範例：買紅鞋子的人。 |
| 計算量度 | 評估客戶建立的自訂量度。 計算量度可以根據複雜的公式，包括區段。 | 例如，購買紅色鞋子的人數。 |
| 歸因邏輯 | 計算歸因的邏輯。 | 範例：eVar 持續性。 |
| 元件設定 | 將自訂套用至量度或維度，例如歸因、行為、格式等 | 範例：依據範圍組合數值的值分組 |
| 衍生欄位 | 在資料檢視中定義元件時套用至結構描述或標準欄位的邏輯。 | 範例：建立新的行銷管道維度 |

{style="table-layout:auto"}

長期下來，Adobe Analytics 和現在的 Customer Journey Analytics 允許在報告執行階段執行造訪和個人層級的資料邏輯，因此提高了靈活性。

## 資料處理的類型 {#types}

Adobe Analytics和Customer Journey Analytics執行的資料處理步驟以及這些步驟的使用時機，因功能而異。 下表摘要列出每個功能的資料處理型別，以及套用資料處理的時機。

| 功能 | 在處理時套用 | 在報告時套用 | 未提供 | 附註 |
| --- | --- | --- | --- | --- |
| [Adobe Analytics](https://experienceleague.adobe.com/zh-hant/docs/analytics)報告<br/> （不包括進階歸因功能或具有報告時間處理功能的虛擬報告套裝） | <ul><li>[處理規則](https://experienceleague.adobe.com/zh-hant/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)</li><li>[VISTA 規則](https://experienceleague.adobe.com/zh-hant/docs/analytics/technotes/terms)</li><li>點擊層級的[行銷管道規則](https://experienceleague.adobe.com/zh-hant/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/marketing-channels/c-rules)</li><li>造訪層級的行銷管道規則 (請見附註)</li><li>造訪定義</li><li>歸因邏輯</li></ul> | <ul><li>區段邏輯</li><li>計算量度</li></ul> | <ul><li>跨裝置分析 (請見附註)</li></ul> | <ul><li>跨裝置分析需要使用具有報表時間處理功能的虛擬報表套裝。</li><li>「造訪層級的行銷管道規則」包括以下項目：**是第一個造訪的頁面**、**覆寫最近一次接觸頻道**&#x200B;和&#x200B;**行銷管道期限**。 (請參閱[文件](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-usecases/aa-data/marketing-channels))。</li></ul> |
| Adobe Analytics [Data Warehouse](https://experienceleague.adobe.com/zh-hant/docs/analytics/export/data-warehouse/data-warehouse) | <ul><li>處理規則</li><li>VISTA 規則</li><li>點擊層級的行銷管道規則</li><li>造訪層級的行銷管道規則</li><li>造訪定義</li><li>歸因邏輯</li></ul> | <ul><li>區段邏輯</li></ul> | <ul><li>計算量度</li><li>跨裝置分析</li></ul> |     |
| Adobe Analytics [資料摘要](https://experienceleague.adobe.com/zh-hant/docs/analytics/export/analytics-data-feed/data-feed-overview) | <ul><li>處理規則</li><li>VISTA 規則</li><li>點擊層級的行銷管道規則</li><li>造訪層級的行銷管道規則</li><li>造訪定義 (visitnum 欄位)</li><li>歸因邏輯 (在後置欄中)</li></ul> |   | <ul><li>區段邏輯</li><li>計算量度</li><li>跨裝置分析</li></ul> | <ul><li>資料摘要中某些與行銷管道相關欄位的 ID 對應不包含在資料摘要中。 (請參閱[資料摘要文件](https://experienceleague.adobe.com/zh-hant/docs/analytics/export/analytics-data-feed/data-feed-contents/datafeeds-reference))。</li></ul> |
| Adobe Analytics [Livestream](https://github.com/AdobeDocs/analytics-1.4-apis/blob/master/docs/live-stream-api/getting_started.md) | <ul><li> 處理規則</li><li>VISTA 規則</li><ul> |   | <ul><li>點擊層級的行銷管道規則</li><li>造訪層級的行銷管道規則</li><li>造訪邏輯</li><li>歸因邏輯</li><li>區段邏輯</li><li>計算量度</li><li>跨裝置分析</li></ul> |  |
| Adobe Analytics [進階歸因功能](https://experienceleague.adobe.com/zh-hant/docs/analytics/analyze/analysis-workspace/attribution/overview) | <ul><li>處理規則</li><li>VISTA 規則</li><li>造訪定義 (請見附註)</li><li>跨裝置分析 (請見附註)</li></ul> | <ul><li>點擊層級的行銷管道規則 (請見附註)</li><li>造訪層級的行銷管道規則 (請見附註) 歸因邏輯</li><li>區段邏輯</li><li>計算量度</li></ul> |  | <ul><li>跨裝置分析需要使用具有報表時間處理功能的虛擬報表套裝。</li><li>核心Analytics中的進階歸因功能使用在報告時完全衍生的行銷管道（即衍生的中間值）。</li><li>進階歸因功能使用處理時間造訪定義，除非用於報表時間處理虛擬報表套裝中。</li></ul> |
| 具有[報告時間處理](https://experienceleague.adobe.com/zh-hant/docs/analytics/components/virtual-report-suites/vrs-report-time-processing)功能的 Adobe Analytics 虛擬報告套裝 (VRS RTP) | <ul><li>處理規則</li><li>VISTA 規則</li><li>[跨裝置分析](https://experienceleague.adobe.com/zh-hant/docs/analytics/components/cda/overview)</li></ul> | <ul><li>造訪定義</li><li>歸因邏輯</li><li>區段邏輯</li><li>計算量度</li><li>其他虛擬報告套裝報表時間處理設定</li></ul> | <ul><li>點擊層級的行銷管道規則</li><li>造訪層級的行銷管道規則</li></ul> | <ul><li>請參閱「虛擬報告套裝報告時間處理」[文件](https://experienceleague.adobe.com/zh-hant/docs/analytics/components/virtual-report-suites/vrs-report-time-processing)。</li></ul> |
| Adobe Experience Platform 資料湖中基於 [Analytics 來源連接器](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/sources/connectors/adobe-applications/analytics)的資料集 | <ul><li>處理規則</li><li>VISTA 規則</li><li>點擊層級的行銷管道規則</li><li>欄位式拼接 (請見附註)</li></ul> |   | <ul><li>[造訪層級的行銷管道規則](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-usecases/aa-data/marketing-channels)</li><li>造訪邏輯</li><li>歸因邏輯</li><li>區段邏輯</li></ul> | <ul><li>套用您自己的區段邏輯和計算量度</li><li>除了由 Analytics 來源連接器建立的資料集之外，欄位式拼接還會建立一個單獨的拼接資料集。</li></ul> |
| [Customer Journey Analytics](https://experienceleague.adobe.com/tw/en/docs/analytics-platform/using/cja-landing) 報告 | <ul><li>做為 Adobe Experience Platform 資料彙集的一部分實施</li></ul> | <ul><li>工作階段定義</li><li>[資料檢視](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-dataviews/data-views)設定<li>歸因邏輯</li><li>計算量度</li><li>區段邏輯</li></ul> | <ul><li>造訪層級的行銷管道規則</li></ul> | <ul><li>使用拼接資料集以利用跨管道分析。</li></ul> |

{style="table-layout:auto"}
