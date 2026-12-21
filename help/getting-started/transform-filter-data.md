---
title: 轉換和篩選Customer Journey Analytics的資料
description: 比較在Experience Platform和Customer Journey Analytics中轉換及篩選資料的選項，並瞭解哪些變更適用於歷史資料。
feature: Basics
role: Admin
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '1185'
ht-degree: 8%
---
# 轉換和篩選資料

將資料收集到Adobe Experience Platform與Customer Journey Analytics中的報表檢視之間的數個時間點，您可以轉換及篩選資料。

**轉換**&#x200B;選項變更或新增值。 **篩選**&#x200B;選項路由、移除或隱藏列。

進行變更的位置會決定下列事項：

* **受影響的資料**：此變更是套用至您已收集的資料（歷史資料），還是僅套用至新資料（前進資料）
* **受影響的應用程式**：此變更是否可供其他Experience Platform應用程式使用，或僅供Customer Journey Analytics使用

## 了解轉換和篩選選項 {#compare}

下圖顯示在Experience Platform和Customer Journey Analytics中轉換及篩選資料的選項，以及每個選項的套用位置。 每個數字都對應到圖表後面的表格中的一列。

![轉換或篩選資料的12個編號選項圖表，分別套用至Experience Platform和Customer Journey Analytics。](assets/data-transform-filter-options.png){zoomable="yes"}

下表列出資料流程順序的每個選項，從收集到報告。

| # | 選項 | 它有什麼作用？ | 執行 | 類型 | 套用至 |
| --- | --- | --- | --- | --- | --- |
| 1 | [資料流機器人偵測](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/datastreams/bot-detection) | 為您透過Edge Network收集的每個事件新增機器人分數。 | Edge Network | 轉換 | 僅限前進資料 |
| 2 | [動態資料流設定](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/datastreams/configure-dynamic-datastream) | 根據規則捨棄事件，或將事件路由至其他資料集或服務。 | Edge Network | 篩選器 | 僅限前進資料 |
| 3 | [資料準備](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/data-prep/home) | 在欄位值寫入資料集之前，先對應及轉換欄位值。 | Edge Network或來源聯結器 | 轉換 | 僅限前進資料 |
| 4 | [資料Distiller](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/query/data-distiller/overview) | 使用SQL將轉換後的資料寫入新的資料集。 需要Data Distiller附加元件。 | 資料湖 | 轉換 | 寫入新資料集的歷史和前進資料 |
| 5 | [在連線中篩選](/help/connections/create-connection.md#enable-row-filtering) (Beta) | 排除不符合您條件的事件列，再擷取這些事件列。 | 連線 | 篩選器 | 僅限前進資料，除非Adobe執行回填 |
| 6 | [同意篩選](/help/connections/consent-reporting-filtering/consent-overview.md#consent-filtering) | 排除資料內嵌前不符合適用同意原則的人。 需要Adobe Healthcare Shield或Privacy &amp; Security Shield。 | 連線 | 篩選器 | 僅限前進資料 |
| 7 | [查詢資料](/help/getting-started/cja-upgrade/cja-upgrade-dataset-lookup.md) | 比對索引鍵欄位與查詢資料集，以新增欄位至事件。 | 連線 | 轉換 | 歷史資料和未來資料 |
| 8 | [衍生欄位](/help/data-views/derived-fields/derived-fields.md) | 使用規則重寫、組合或分類欄位值。 | 資料視圖 | 轉換 | 歷史資料和未來資料 |
| 9 | [元件設定](/help/data-views/component-settings/overview.md) | 格式化或儲存值，並設定持續性和歸因。 | 資料視圖 | 轉換 | 歷史資料和未來資料 |
| 10 | [包含/排除值](/help/data-views/component-settings/include-exclude-values.md) | 將維度或量度限製為符合條件的值。 | 資料視圖 | 篩選器 | 歷史資料和未來資料 |
| 11 | [資料檢視區段](/help/data-views/create-dataview.md#segment-settings) | 在使用資料檢視的每個報表中包含或排除資料。 | 資料視圖 | 篩選器 | 歷史資料和未來資料 |
| 12 | [區段](/help/components/segments/seg-overview.md) | 篩選面板、視覺效果或API請求。 | Workspace與API | 篩選器 | 歷史資料和未來資料 |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm "Applies to" for Data Distiller, Lookup data, and Component settings. -->

## 決定何時使用每個轉換和篩選選項 {#choose}

在決定使用哪些選項進行資料轉換和篩選時，請考量下列優點和限制。

>[!TIP]
>
>資料檢視層級的選項在轉換和篩選資料時最為靈活，因為您在資料檢視中選取或變更的任何設定都具有可回溯性和非破壞性。 換言之，變更您的資料檢視不會永久變更您的基礎資料。
>
>不過，每個選項各有其優點和限制。

| 執行 | 使用時機 | 優點 | 限制 |
| --- | --- | --- | --- |
| 資料視圖<ul><li>衍生欄位</li><li>元件設定</li><li>包含/排除值</li><li>資料檢視段</li></ul> | 您想要將變更套用至使用該資料檢視的每個報表，包括歷史資料。 | <ul><li>套用至歷史資料和後續資料，而不變更現有資料集。</li><li>您可以隨時變更或移除選項，而不需重新處理資料。</li></ul> | <ul><li>只有使用資料檢視的報表才會看到變更。</li><li>複雜的衍生欄位可能會拖慢報表速度。 如果有，請將邏輯移至「資料準備」或查詢資料集。 如需指引，請參閱[衍生欄位指引](/help/use-cases/data-views/derived-fields/guidelines.md)。</li></ul> |
| 連線（篩選）<ul><li>在連線中篩選</li><li>同意篩選</li></ul> | 您想要將資料保留在Customer Journey Analytics之外。 | <ul><li>減少擷取至Customer Journey Analytics的資料量。</li><li>協助您符合約意要求。</li></ul> | <ul><li>僅適用於前進資料（新的列篩選器僅在Adobe執行回填時套用至歷史資料）。</li><li>您無法透過移除篩選器來復原已排除的資料。</li></ul> |
| 連線（查詢資料）<ul><li>查詢資料</li></ul> | 您想要將個別資料集的屬性（例如產品或促銷活動詳細資料）新增至事件。 | <ul><li>套用至歷史和後續資料，而不變更您的事件資料集。</li><li>可以取代拖慢報表速度的複雜衍生欄位。</li></ul> | <ul><li>需要與事件資料集中的欄位相符的關鍵欄位。</li><li>查閱值不是以時間為基礎。 查閱記錄的變更會套用至所有歷史資料。</li></ul> |
| Edge Network或來源聯結器<ul><li>資料流機器人偵測</li><li>動態資料流設定</li><li>資料準備</li></ul> | 您希望其他Experience Platform應用程式看到這項變更。 | 在資料寫入資料集之前即會變更資料，因此使用資料集的每個應用程式都會看到這項變更。 | <ul><li>僅適用於前進資料。</li><li>資料流機器人偵測和動態資料流設定僅適用於透過Edge Network收集的資料。</li></ul> |
| 資料湖<ul><li>資料蒸餾器</li></ul> | 您想要在歷史資料到達Customer Journey Analytics之前先轉換資料。 | 套用至歷史資料和後續資料，而不變更現有資料集。 | <ul><li>將結果寫入新資料集，您必須將其新增到連線。</li><li>如果您的連線也包含原始資料集，請將其移除，這樣事件就不會計算兩次。</li><li>需要Data Distiller附加元件。</li></ul> |
| Workspace與API<ul><li>區段</li></ul> | 您想要將變更僅套用至特定面板、視覺效果或API請求。 | <ul><li>套用至歷史和後續資料，而不變更現有的資料集或資料檢視。</li><li>僅影響您套用它的報表。</li></ul> | <ul><li>您必須將區段套用至所需的每個面板、視覺效果或請求。</li><li>使用資料檢視的其他報表看不到變更。</li></ul> |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm that keeping both the original dataset and the Data Distiller output dataset in a connection counts events twice. Confirm that lookup values aren't time-based, so a change to a lookup record applies to all historical data. -->

## 範例：排除機器人流量 {#bot-example}

下列選項顯示相同目標在流量中不同點的運作方式：

| 選項 | How | 結果 |
| --- | --- | --- |
| 動態資料流設定 | 建立一個規則，用於從[資料流機器人偵測](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/datastreams/bot-detection)中捨棄具有高機器人分數的事件。 | 機器人事件絕不會觸及您的資料集。 沒有任何Experience Platform應用程式可以使用它們。 |
| 資料檢視段 | 建立排除高機器人分數事件的區段，然後[將其新增到您的資料檢視](/help/data-views/create-dataview.md#segment-settings)。 | 機器人事件會保留在您的資料集中，但會從使用資料檢視（包括歷史資料）的每個報表中排除。 |
| 衍生欄位 | 使用[簡易機器人偵測](/help/data-views/derived-fields/derived-fields.md#botdetection)函式範本標幟機器人流量。 | 機器人事件會保留在您的報表中，您可以利用標幟進行分段或劃分。 |

{style="table-layout:auto"}

如需Customer Journey Analytics資料處理與Adobe Analytics有何不同，請參閱[比較資料處理](/help/getting-started/aa-vs-cja/data-processing-comparisons.md)。
