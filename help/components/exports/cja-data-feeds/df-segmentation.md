---
title: 資料摘要中的細分
description: 瞭解如何將區段套用至Customer Journey Analytics資料摘要，以及日期範圍和30天處理期間如何影響區段資格。
keywords: 點按資料流；資料摘要；資料摘要；分段；區段；日期範圍
feature: Components
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# 資料摘要中的細分

{{release-limited-testing}}

Customer Journey Analytics中的資料摘要支援分段，可讓您篩選每個摘要傳送中包含的列。 您可以在資料檢視層級、摘要層級或兩者套用區段。

## 區段的套用位置

您可以在兩個位置將區段套用至資料摘要：

- **資料檢視**：在資料檢視中設定的區段，適用於使用該資料檢視的所有摘要。
- **資料摘要**：除了任何資料檢視區段外，還直接套用至個別摘要的區段。

兩者皆已設定後，Customer Journey Analytics會將其合併，只有符合兩個區段的列才會納入摘要輸出中。

## 包含日期範圍的區段

您可以在資料摘要中使用包含日期範圍的區段。 不過，每個傳送一律會包含摘要頻率視窗（一小時或一天）中的事件。 如果區段包含日期範圍，則它會篩選頻率視窗中的列，而不會移動或展開視窗本身。

這與Analysis Workspace不同，套用包含日期範圍的區段會變更作用中報告期間，以符合區段的日期範圍。

## 區段資格和處理視窗

對於使用「人員」或「工作階段」容器的區段，資格取決於處理視窗中的事件，而不只是頻率視窗。 處理期間是往前推及包含頻率期間的30天滾動期間。 無法變更。 不會考量處理期間之前的事件。

容器設定會決定範圍：

- **事件容器**：僅包含符合頻率視窗內區段准則的事件。
- **工作階段容器**：已包含頻率視窗內符合條件工作階段中的所有事件，這些事件會透過處理視窗評估工作階段資格。
- **人員容器**：在處理期間符合資格的任何人員，都會包含頻率期間內的所有事件。

如需有關處理期間以及它如何影響區段資格的相關資訊，請參閱[瞭解處理期間](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window)。

