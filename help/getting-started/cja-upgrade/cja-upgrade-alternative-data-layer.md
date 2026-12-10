---
title: 升級替代方案：將資料層傳送至 Customer Journey Analytics
description: 瞭解如何將整個資料層傳送至Customer Journey Analytics，而非使用XDM物件收集資料。
role: Admin
solution: Customer Journey Analytics
feature: Basics
exl-id: 3a0d03d1-def0-45e6-8eb2-115b88497e6d
autotag-review: '2026-05-19T08:09:26.880Z'
TQID: 'https://experienceleague.adobe.com/IsYrCVRcY1cd2xSYV7A-iJ2jx8Ku-oZ-BtHu8If-55Y'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: eed59de6-f140-4dd2-beca-afcbb0f6a2c5
    internal-label: Upgrade
  - id: c0173fff-a288-46f9-94aa-2b9ca0aa9ac1
    internal-label: Basics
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '744'
ht-degree: 52%
---
# 升級替代方案：將資料層傳送至 Customer Journey Analytics {#data-collection-data-layer}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer"
>title="將資料層傳送至 Adobe"
>abstract="您可以透過資料物件將整個資料層傳送至 Adobe，而非透過 XDM 物件傳送資料。<br><br>此選項可讓您將資料層對應至 XDM，無須從頭開始填入 XDM 物件，進而省下實作時間。 然而，這種對應會帶來繁重的工作量，因為其中有大量 Adobe 無法快速理解的資料。 此一選項也會隨時間變得更加複雜，因為您將來新增到資料中的任何欄位都必須對應至資料流中的 XDM。"

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-send-data-layer"
>title="將您的資料層傳送至 Adobe"
>abstract="設定您的實作，以在預計時間將資料傳送至 Adobe，並將 JSON 承載設定為您的完整資料層。"

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-upgrade-data-layer-map"
>title="將各個資料層元素指派給 XDM"
>abstract="將每個資料層元素對應至所需的 XDM 欄位。 任何未對應至 XDM 欄位的資料層元素都將被永久刪除，因為 Adobe 無法確定該資料儲存的位置或方式。"

<!-- markdownlint-enable MD034 -->

{{upgrade-note}}

升級到 Customer Journey Analytics 時，Adobe [建議對 Experience Platform Web SDK 進行新實施](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md)。 但是，根據時間軸和資源限制等多種因素，建議的升級步驟可能不適合您的組織。

您可以將整個資料層傳送至Customer Journey Analytics，而非使用XDM物件來收集資料。 然而，這種替代方案會隨著時間推移而增加複雜性。

## 優點和缺點

此方法與[使用您的AppMeasurement資料收集邏輯搭配Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-alternative-appmeasurement.md)互斥，因為兩種方法都完成相同的工作。

以下是使用此升級替代方案的優缺點：

| 優點 | 缺點 |
|----------|---------|
| <ul><li>**提供在 Experience Edge Network**&#x200B;中託管資料的所有優點： <p>這些優點包括：</p><ul><li>Adobe Experience Platform 是為支援 [即時個人化使用案例而建立，因此具有高效能報告和資料可用性](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=zh-Hant)</li><li>在其他Adobe CX Enterprise產品（AJO、RTCDP等）之間整合CX Enterprise資料收集實作</li><li>不依賴 Adobe Analytics 命名法 (prop、eVar 和 event 等)</li></ul><li>**使用您目前的資料層邏輯**：此方法會使用您目前的資料層邏輯，取代傳統的Web SDK實作。 雖然此方法需要一些設定，但並不需要從頭開始的全新實作，也不需要填入資料元素或標籤規則。 它可讓您將資料層中的資料對應至XDM，而不是從頭開始填入XDM物件。</li></ul> | <ul><li>**需要對應才能將資料傳送到 Platform**：當您的組織準備好使用 Customer Journey Analytics 時，您必須將資料傳送至 Adob&#x200B;&#x200B;e Experience Platform 中的資料集。 <p>因為此選項可讓您將整個使用者端資料層放入資料物件中，並將其傳送到Adobe，這會導致Adobe無法輕鬆解譯的大量資料。 若要允許Adobe解譯資料，您必須使用資料流對應將每個個別欄位對應到所需的XDM欄位。</p></li><li>**硬式實作**：實作受限於傳送點選時資料層提供的內容。 對於具有基本資料需求的組織而言，這可能是一種可接受的作法，但大多陣列織應避免這種僵化的實作，而採用更具彈性的實作，以便填入資料元素。</li><li>**未來的變更更難實作**：您日後新增至資料的任何欄位都必須對應至資料流中的XDM。</li></ul> |

{style="table-layout:auto"}

## 基本步驟

將整個資料層傳送至Customer Journey Analytics的基本步驟如下：

1. 設定您的實作，以在預計時間將資料傳送至 Adobe，並將 JSON 承載設定為您的完整資料層。

   如果您的網站使用Adobe使用者端資料層，請在`data`物件中傳送其計算狀態。 請參閱[在資料串流](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/collection/acdl/web-sdk#data)中傳送資料層以進行對應。

1. 將每個資料層元素對應至所需的 XDM 欄位。

   任何未對應至 XDM 欄位的資料層元素都將被永久刪除，因為 Adobe 無法確定該資料儲存的位置或方式。
