---
title: Customer Journey Analytics 資料攝取選項
description: 了解您能使用哪些方式將資料內嵌至 Customer Journey Analytics
exl-id: 4a47c587-f48e-4e29-b97f-00c7d7e6972c
solution: Customer Journey Analytics
feature: Use Cases
role: Admin
autotag-review: '2026-05-19T11:01:56.579Z'
TQID: 'https://experienceleague.adobe.com/Uqoyk9k3hEOB90hzLtXhoYtmfX18wmXPHp-AWxgNIwU'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b3197353-f189-4932-8378-3f3bc40e6071
    internal-label: Data management
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
subfeature_v2:
  - id: bfef374d-acfd-4c57-bf74-a2b36053c545
    internal-label: Data ingestion
  - id: bf2b169f-d8b2-488a-97b9-f3bc9532e35c
    internal-label: Use cases
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '841'
ht-degree: 80%
---
# Customer Journey Analytics 資料攝取選項

Customer Journey Analytics 提供多種資料內嵌選項： 有些選項能移動傳統 Adobe Analytics 資料，有些則能直接從 Adobe Experience Platform 內嵌資料。 此參考資料提供了高層級步驟以供遵循，並附帶連結，提供更詳細的資訊。

## 從傳統 Adobe Analytics 內嵌資料

此工作流程利用Analytics來源聯結器，視您使用DTM或Launch作為Tag Manager而會有所不同。

### 透過 Adobe Experience Platform (之前稱之為 [!UICONTROL Launch]) 中的標記

1. [建立資料層](https://experienceleague.adobe.com/zh-hant/docs/analytics/implementation/prepare/data-layer) （如果尚未建立）。 資料層是網站上的JavaScript結構，可公開實施中使用的資料。 可讓您在實作中更進一步精細控制，並讓維護工作更簡單輕鬆。 Adobe建議[Adobe使用者端資料層](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/collection/acdl/overview)。
1. 使用 [Adobe Experience Platform 標記](https://experienceleague.adobe.com/docs/analytics/implementation/launch/overview.html?lang=zh-Hant)在您的網站上實作程式碼，以彙集資料 (如尚未完成)。 此標記管理解決方案可讓您部署 Analytics 程式碼以及其他標記需求。 標記提供和其他解決方案及產品的整合，並讓您部署自訂程式碼。 您不需依賴組織內部的任何開發團隊更新網站上的程式碼，便可完成上述所有工作。
1. 在 Adobe Experience Platform 中建立 [Adobe Analytics 來源連接器](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=zh-Hant)。 此來源連接器會採用稱為[體驗資料模型 (XDM) 系統](https://experienceleague.adobe.com/docs/experience-platform/xdm/home.html?lang=zh-Hant)的標準化架構，將您的 Analytics 資料擷取至 Experience Platform。 請參閱[在 Customer Journey Analytics 中利用 Adobe Analytics 報告套裝資料](/help/getting-started/aa-vs-cja/aa-data-in-cja.md)。
1. 使用 [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=zh-Hant) 建立一個或多個連線和資料檢視，以利您掌握跨管道的報告內容。

## 透過 Adobe Experience Platform Web SDK 和 Edge Network 攝取資料

[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=zh-Hant)是使用者端的JavaScript資料庫，可讓Adobe CX Enterprise的客戶透過Adobe Experience Platform Edge Network與CX Enterprise中的各種服務互動。

1. [在標籤](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/sdk/overview.html?lang=zh-Hant)中設定Adobe Experience Platform Web SDK擴充功能，以透過Adobe Experience Platform Edge Network從網頁屬性傳送資料至CX Enterprise。
1. 使用 [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=zh-Hant) 建立一或多個[連線](/help/connections/create-connection.md)和[資料檢視](/help/data-views/data-views.md)，以利您掌握跨管道的報表內容。

## 使用批次攝取和串流攝取來攝取資料

Adobe Experience Platform 將來自多個來源的資料彙集在一起，以協助行銷人員進一步瞭解客戶的行為。 Adobe Experience Platform 資料擷取代表平台從這些來源擷取資料的多種方法，以及該資料如何保存在資料湖中，以供下游平台服務使用。

### 批次擷取

1. 設定[批次擷取](https://experienceleague.adobe.com/docs/experience-platform/ingestion/batch/overview.html?lang=zh-Hant#batch)，讓您將資料以批次檔案的形式擷取至 Adobe Experience Platform。 所擷取的資料可以是 CRM 系統中平面檔案 (例如 parquet 檔案) 的輪廓資料，或是符合 Experience Data Model (XDM) 登錄檔中已知結構的資料。
1. 使用 [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=zh-Hant) 建立一或多個[連線](/help/connections/create-connection.md)和[資料檢視](/help/data-views/data-views.md)，以利您掌握跨管道的報表內容。

### 串流擷取

1. 設定[串流擷取](https://experienceleague.adobe.com/docs/experience-platform/ingestion/streaming/overview.html?lang=zh-Hant#streaming)可讓您即時從用戶端和伺服器端裝置傳送資料至 Experience Platform。
1. 使用 [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=zh-Hant) 建立一或多個[連線](/help/connections/create-connection.md)和[資料檢視](/help/data-views/data-views.md)，以利您掌握跨管道的報表內容。

## 將 Google Analytics 資料匯入，在 Customer Journey Analytics 中進行分析

請參閱本教學課程，瞭解如何[使用 Customer Journey Analytics 分析 Google Analytics 資料](https://experienceleague.adobe.com/docs/platform-learn/comprehensive-technical-tutorial-v22/module12/ex5.html?lang=zh-Hant)，以取得詳細步驟。

## 使用大量資料插入API將資料匯入Analytics，然後透過Experience Platform中的Analytics來源聯結器擷取

1. [使用大量資料插入 API](https://www.adobe.io/apis/experiencecloud/analytics/docs.html#!AdobeDocs/analytics-2.0-apis/master/bdia.md) 將伺服器端集合資料提交至 Adobe Analytics。 它可讓您提交包含事件資料的 CSV 格式檔案。
1. [建立 Adobe Analytics 來源連接器](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=zh-Hant)，將此消費者資料匯入 Adobe Experience Platform。
1. 使用 [Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-getting-started.html?lang=zh-Hant) 建立一或多個[連線](/help/connections/create-connection.md)和[資料檢視](/help/data-views/data-views.md)，以利您掌握跨管道的報表內容。
