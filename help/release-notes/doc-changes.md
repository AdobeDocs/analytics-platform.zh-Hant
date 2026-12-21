---
title: Customer Journey Analytics 文件更新
description: 列出 2019 年 12 月以來 Customer Journey Analytics 文件集的內容更新。
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '7634'
ht-degree: 90%
---

# Customer Journey Analytics - 文件更新

自 Customer Journey Analytics 文件建立以來，已進行以下更新。

## 2026

| 功能 | 說明 |
|---|---|
| **2026年12月** | |
| 轉換和篩選資料 | 新增[轉換和篩選資料](/help/getting-started/transform-filter-data.md)，比較在Experience Platform和Customer Journey Analytics中轉換和篩選資料的選項。 針對各個選項，本文會說明其適用於資料流程的位置、是否會影響歷史資料和其他Experience Platform應用程式，以及其優點和限制。 |
| B2B個人帳戶拼接的護欄 | 已針對每個帳戶的可報告列新增[護欄](/help/technotes/guardrails.md)，並針對B2B人員新增帳戶銜接回顧期間和重新顯示頻率。 也移除了重複列並釐清資料檢視護欄的名稱。 |
| 每年每個連線的列護欄 | 以某些資料中心的較高限制，更新每年[&#128279;](/help/technotes/guardrails.md#data-transfer-limits)每個連線列的護欄。 |
| **2026年11月** | |
| 升級至Customer Journey Analytics時使用同事 | 更新[從Adobe Analytics升級至Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md)，其中包含新Adobe CX Enterprise Coworker功能的連結，例如產生升級步驟及驗證您的資料。 |
| 量度重複資料刪除範圍 | 移除[量度的重複資料刪除範圍設定為「人員](/help/data-views/component-settings/metric-deduplication.md)」時所套用的警告，該警告指出該量度是由完整的日曆月份所評估。 對於重複資料刪除範圍設定為「人員」的量度，重複資料刪除現在僅適用於選取的報表期間。 |
| **2026年10月** | |
| 資料檢視的護欄 | 已更新組織資料檢視最大數量的[護欄](/help/technotes/guardrails.md) （從2,000到5,000）。 |
| 使用網頁資料加入付費媒體資料 | [使用案例指南](/help/use-cases/cross-channel/paid-media-web.md)如何將付費媒體資料與Web資料聯結。 |
| 鎖定視覺效果的選取範圍 | 已重新建構[管理資料來源](/help/analysis-workspace/visualizations/t-sync-visualization.md)，以將設定資料來源設定與鎖定選取專案分開。 也澄清當視覺效果鎖定至自由表格中的列時，[鎖定選取範圍](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection)的運作方式，包括當鎖定的劃分列不再位於表格中時會發生什麼情況。 |
| 區段運運算元區分大小寫 | 澄清當您使用[標準運運算元](/help/components/segments/seg-operators.md#standard-operators)時，除了&#x200B;**[!UICONTROL 符合]**&#x200B;且&#x200B;**[!UICONTROL 不符合]**&#x200B;外，結果不區分大小寫。 |
| 表格欄的鍵盤導覽 | 記錄如何使用鍵盤，在Analysis Workspace中[調整大小](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns)和[重新排列](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns)資料表資料行，包括熒幕助讀程式意見反應。 也將[資料表資料行動作](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions)區段新增至快速鍵。 |
| AI助理和Data Insights Agent已由同事取代 | 已移除AI助理和Data Insights Agent文章。 Adobe CX Enterprise Coworker同時取代這兩項功能。 如需詳細資訊，請參閱[使用同事聊天分析資料](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/data-insights/analytics-overview)。 也更新了[Customer Journey Analytics功能支援](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa)以反映此變更。 |
| Content Analytics付費媒體頻道 | 使用付費媒體來源聯結器（例如Google Ads或Meta Ads），以及設定和啟用Content Analytics付費媒體頻道，所導致的資料集和資料檢視元件的自動設定，詳細[相關檔案](/help/content-analytics/config/paid-media.md)。 |
| 對話洞察 | [檔案](/help/conversation-insights/overview.md)，用於交談深入分析。 |
| Brand Visibility | 已更新[品牌可見度傳入整合](/help/integrations/bv/bv.md#inbound-integration)的檔案，其中包含更多詳細資料。 |
| **2026年9月** | |
| 箭頭和流失的歷程畫布比較 | 更新[設定歷程畫布視覺效果](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)中的&#39;[!UICONTROL 與]&#39;比較設定，以顯示歷程中每個節點、箭頭和流失現在顯示的日期範圍之間的百分比變更。 |
| 已整合的部落格 | 納入下列部落格：<ul><li>[在Adobe CJA中處理「無值」的完整教戰手冊](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=zh_tw#M598)</li><li>[Adobe Experience Platform與Customer Journey Analytics資料輸出使用案例深入探討](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=zh_tw)</li></ul>在我們的[資料匯出](/help/use-cases/data-export/overview.md)使用案例和新的[無值](/help/use-cases/data-views/no-value.md)使用案例文章中。 |
| 新的調整大小捷徑動作 | Analysis Workspace中新的鍵盤快速鍵現在可讓您[調整面板或視覺效果](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization)的寬度、寬度、高度或寬度。 |
| **2026年8月** | |
| 澄清有關重新整理對象的資訊 | 當[發佈對象](/help/components/audiences/publish.md#audience-builder)時，澄清可排程重新整理的對象數量取決於您的Customer Journey Analytics權益，介於75到150之間。 |
| **2026年7月** | |
| Brand Visibility | [品牌可見度傳入整合](/help/integrations/bv/bv.md#inbound-integration)的檔案。 |
| 使用情況介面 | 更新連線的[使用介面](/help/connections/manage-connections.md#usage)檔案。 |
| 子事件分析 | [子事件分析](/help/components/segments/sub-event.md)和[自訂容器](/help/data-views/create-dataview.md#custom-containers)的檔案。 |
| 內嵌分類 | [內嵌分類](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications)的檔案。 |
| **2026年6月** | |
| 全新GA4指南 | 新增從Google Analytics 4轉換到Customer Journey Analytics[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home)的。 |
| **2026 年 5 月** | |
| Content Analytics 的 JavaScript 程式庫 | 有關如何在不需要 Experience Platform 資料彙集標記的情況下，使用 [Content Analytics Javascript 程式庫](/help/content-analytics/config/tags-agnostic.md)對網頁管道實施 Content Analytics 的說明文件。 |
| Data Mirror 考量事項 | 說明設定 [Data Mirror 資料集](/help/data-mirror/data-mirror.md)時應考量哪些因素的[說明文件](/help/data-mirror/considerations.md)。 |
| Content Analytics 行動管道 | [Content Analytics 文件](/help/content-analytics/content-analytics.md)更新，說明 Content Analytics 行動管道的功能和設定。 |
| **2026 年 4 月** | |
| 衍生欄位指南 | 新增有關使用衍生欄位的[準則 &#x200B;](/help/use-cases/data-views/derived-fields/guidelines.md) (最佳做法、護欄和常見陷阱) 文章。 |
| 新增缺少的文件，說明整合 Journey Optimizer 時可包含的兩個資料集 | 您的 IMS 組織啟用高輸送量交易型訊息附加元件時，連線中會包含[額外兩個非輪廓、系統產生的資料集](/help/integrations/ajo.md#high-throughput-add-on-datasets)。 |
| 更新同類群組分析使用案例 | 根據同類群組分析使用案例中新增Analysis Workspace範例的意見回饋。 |
| **2026 年 3 月** | |
| 劃分面板 | 已重新編排[面板放置區](/help/analysis-workspace/c-panels/panels.md#drop-zone)的說明文件，以支援新增的[劃分](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel)功能。 |
| 異常 ID (BAVID) 技術說明 | 新的[異常 ID 技術說明](/help/technotes/badids.md)。 此技術說明解釋異常 ID 的定義，在 Customer Journey Analytics 介面中哪些地方使用異常 ID，以及如何調查連線中的資料是否有異常 ID。 |
| 重新設計連線中的資料集預覽 | 更新文件內容，說明在以人為基礎的連線中[新增](/help/connections/create-connection.md#add-datasets)或[編輯](/help/connections/create-connection.md#edit-a-dataset)資料集時，資料預覽體驗已獲得改善，包括有關啟用拼接功能之資料集的其他[拼接預覽資訊](/help/stitching/use-stitching-ui.md#datasets-preview)的文件。 |
| Content Analytics 縮圖與預覽 | 有關 Content Analytics 中其他視覺化圖表的[縮圖](/help/content-analytics/report/report.md#thumbnails)和[預覽](/help/content-analytics/report/report.md#previews)的文件。 |
| **2026 年 2 月** | |
| 標頭覆寫 | 有關 Content Analytics 的其他[標頭覆寫設定](/help/content-analytics/config/guided.md#header-overrides)的文件。 |
| 計算量度護欄 | 已更新[組織計算量度最大數量的護欄限制](/help/technotes/guardrails.md#segments-and-calculated-metrics)。 目前最大數量為 50,000。 |
| 獨立 Content Analytics | 新增文件，說明 [Content Analytics 的獨立設定](/help/content-analytics/config/standalone.md)。 |
| **2026 年 1 月** | |
| 建立結構描述 | 為[建立用於 Customer Journey Analytic 的結構描述](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md)已增加大量資訊和背景資料。 |


## 2025

| 功能 | 說明 |
| --- | --- |
| **2025 年 12 月** | |
| 沙箱變更的影響 | 於「[刪除和重設的影響](/help/technotes/deletion.md)」文章中新增沙箱刪除或重設的影響。 |
| **2025 年 11 月** | |
| 每個連線每日列數的護欄 | 已新增[資料傳輸限制的護欄資訊](/help/technotes/guardrails.md)，說明每個連線的每日平均最大列數。 |
| **2025 年 10 月** | |
| 管理 Data Insights 代理的存取權 | [啟用資料釋圖的權限需求和流程](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai)已更新。 |
| 歸因設定 | 反映模型、容器及回顧期間新歸因設定選項的其他更新。 |
| 收錄並使用 Experience Platform 客群 | 更新如何[收錄並使用 Experience Platform 客群](/help/use-cases/data-ingestion/ingest-aep-segments.md)的使用案例文章。 |
| 為您的組織做好升級至 Customer Journey Analytics 的準備 | 新增如何[為組織做好升級至 Customer Journey Analytics 之準備](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md)的相關資訊。 |
| 關於 LLM 和 AI 產生流量的報告 | 新增[使用案例文章](/help/use-cases/data-views/derived-fields/ai-traffic.md)，說明如何以衍生欄位為基礎來報告 LLM 和 AI 產生的流量。 該文章是根據部落格文章[在 Adobe Customer Journey Analytics 中追蹤和分析 LLM 與 AI 產生的流量](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=zh-Hant)所撰寫。 |
| **2025 年 9 月** | |
| 1900 年之前的日期 | 已新增[註釋](/help/connections/create-connection.md#datasets)，說明 Customer Journey Analytics 處理 1900 年之前日期的方式。 |
| 即時報告 | 新增關於 Customer Journey Analytics 中[即時報告](/help/components/real-time/real-time.md)功能的文件。 |
| 使用情況介面 | 已新增文件，說明連線中已更新的[使用情況介面](/help/connections/manage-connections.md#usage)。 |
| 拼接 Journey Optimizer 資料集 | 以檔案說明可用於拼接的自動產生Journey Optimizer資料集[&#128279;](/help/stitching/overview.md#journey-optimizer-datasets)的清單。 |
| 環境標籤 | 已新增有關資料視圖元件中[環境標籤](/help/data-views/component-settings/overview.md#context-labels)的使用方法和用途的更多背景資訊。 |
| **2025 年 8 月** | |
| Adobe Advertising 的新整合 | 已新增[與 Adobe Advertising 整合](/help/integrations/advertising.md)的資訊。 |
| 新衍生欄位函數 | 新衍生欄位函數的文件：[日期數學](/help/data-views/derived-fields/derived-fields.md#date-math)、[深度](/help/data-views/derived-fields/derived-fields.md#depth)和[類型轉換](/help/data-views/derived-fields/derived-fields.md#typecast)。 |
| **2025 年 7 月** | |
| 偵錯工具 | 有關如何在 Analysis Workspace 中啟用、使用和停用專案偵錯工具的新文章。 |
| 流程視覺化效能建議 | 新增了資訊，說明在單一流程視覺化中展開超過 10 個節點可能會影響報告時間。 |
| 授予 Adobe Azure 應用程式存取金鑰的替代方法 | 新增了以下資訊：在 Azure 上為 Customer Journey Analytics [設定客戶自控金鑰](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure)時可透過授權同意來授予權限。 |
| **2025 年 6 月** | |
| 新的快速鍵動作 | 現在，您可以使用 Analysis Workspace 新的鍵盤快速鍵，在專案中上下[移動 Workspace 面板](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions)。 |
| **2025 年 5 月** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | 即將發佈的 Customer Journey Analytics B2B Edition 的草稿文件，包括： <ul><li>新的[概觀](/help/getting-started/cja-b2b-edition.md)、[概念和功能](/help/getting-started/cja-b2b-concepts-features.md)、[快速入門指南](/help/getting-started/cja-b2b-quick-start-guide.md)、[轉變指南](/help/getting-started/cja-b2b-transition.md)和[使用案例](/help/use-cases/b2b/b2b-edition/use-cases-overview.md)文章，以及</li><li>對現有文件的大量更新。</li></ul>Customer Journey B2B Edition 文件、文章和功能均附有 [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} 徽章。 |
| 驗證拼接 | 新增文件以[驗證](/help/stitching/validate.md)辨識拼接如何影響身分驗證成功率和整體人員辨識效能。 |
| 事件深度維度 | 新的事件深度維度的文件，而事件深度屬於資料視圖之[標準維度](/help/components/dimensions/overview.md#standard-dimensions)。 |
| **2025 年 4 月** | |
| 已提高全表格匯出限制 | 已變更[欄位數](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics)，客戶進行全表格匯出時，可以使用 5 個維度和 5 個量度至 10 個維度和 10 個量度。 |
| 連線 | 已針對即將推出的 Customer Journey B2B Edition 重新撰寫並更新 Customer Journey Connections 文件。 |
| 產品分析使用案例 | 已新增 [Customer Journey Analytics 產品分析](/help/use-cases/product-analysis.md)。 |
| 共用的量度和維度 | 已針對[共用的量度和維度](/help/data-views/shared-metrics-dimensions/smd-overview.md)功能新增文件。 |
| Report Builder | 已檢閱並更新 [Report Builder](/help/report-builder/rb-overview.md) 文件。 |
| 檢視和管理使用情況 | 已重新編寫有關如何[檢視](/help/connections/manage-connections.md#usage)和[管理](/help/technotes/estimate-usage.md) Customer Journey Analytics 使用情況的文件 |
| Adobe Content Analytics | 透過 [Content Analytics](/help/content-analytics/content-analytics.md)，您可以快速且輕鬆地調查大量內容資料，從中發現趨勢、找出異常處、識別內容疲勞，並從內容曝光中獲取洞察。 |
| 已更新 XDM 欄位，可將串流媒體資料收集到 Adobe Experience Platform | 將串流媒體資料收集至 Adobe Experience Platform 時，不應再使用串流媒體參數文件中「XDM 欄位路徑」標題下顯示的 XDM 欄位路徑。 這些欄位路徑位於以下頁面，並標記為「不推薦使用」：[音訊和視訊參數](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/implementation/variables/audio-video-parameters)、[廣告參數](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/implementation/variables/ad-parameters)、[章節參數](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/implementation/variables/chapter-parameters)、[播放器狀態參數](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/implementation/variables/player-state-parameters)，以及[品質參數](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/implementation/variables/quality-parameters)。 |
| 媒體集合：全新媒體報告 XDM 的 Adobe 來源連接器更新內容 | Analytics 來源連接器會自動將 Adobe Analytics 中的串流媒體資料對應至 Web SDK 所使用的相同欄位。 過去，資料會對應到舊位置和新位置，但將來只會使用新位置。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| 術語變更：將「篩選器」更改為「區段」 | 先前，Adobe Customer Journey Analytics 將區段稱為「篩選器」。 該術語現已與 Adobe Analytics 維持一致。 「篩選器」現稱為「區段」。 (顯然，搜尋篩選器仍稱為「篩選器」。) 已更新 UI 和文件。 |
| **2025 年 3 月** | |
| Quantum Metric 使用案例 | 新增了從 [Quantum Metric](/help/use-cases/third-party/quantum-metric/qm-overview.md) 收集資料的使用案例。 |
| 產品使用情況範本 | 新的 Workspace 範本可讓您查看 Customer Journey Analytics 產品在您組織內的使用情況。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/templates/use-templates)。 |
| Customer Journey Analytics 升級指南 | 讓您產生從 Adobe Analytics 升級到 Customer Journey Analytics 的逐步指南。 若要開始產生自訂指南，請先登入 [!DNL Customer Journey Analytics]，然後在「**[!UICONTROL 工作區]**」標籤上選取「**[!UICONTROL 升級至 Customer Journey Analytics]**」。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| 更新了數值維度中的「無值」條列項目 | 針對數值維度，此更新可讓您在區段中使用「無值」維度項目，並在報告中對「無值」條列項目進行劃分。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| 媒體集合：全新媒體報告 XDM 的 Adobe 來源連接器更新內容 | Analytics 來源連接器會自動將 Adobe Analytics 中的串流媒體資料對應至 Web SDK 所使用的相同欄位。 過去，資料會對應到舊位置和新位置，但將來只會使用新位置。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **2025 年 2 月** |  |
| 媒體集合：全新媒體報告 XDM 的 Adobe 來源連接器更新內容 | Analytics 來源連接器會自動[將 Adobe Analytics 中的串流媒體資料對應至](https://experienceleague.adobe.com/zh-hant/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=en) Web SDK 所使用的相同欄位。 過去，資料會對應到舊位置和新位置，但將來只會使用新位置。 |
| BI 擴充功能：擴充支援 | Customer Journey Analytics BI 擴充功能現在支援 [Looker、Jupyter Notebook 和 R Studio](/help/use-cases/data-views/bi-extension-usecases.md)。 |
| **2025 年 1 月** |  |
| 更新連線使用體驗 | 連線中的[使用](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage)索引標籤現在能為以下這些類型的可報告列數提供增強的視覺效果：核心資料、擷取資料和歷史資料。 您也可以依據連線、資料集、沙箱或標記來檢視和細分使用情況資料。 |
| 使用情況量度 | 有關已改善的[使用情況量度](/help/connections/manage-connections.md#usage)介面的更新文件。 |
| 產品使用情況 | [產品使用情況](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/tools/product-usage/usage-overview)呈現您組織使用 Customer Journey Analytics 的情形。 |
| 引導式分析 | 已將文件更新為可從引導示分析內部使用[引導式分析](/help/guided-analysis/overview.md)。 |
| 於 Journey Optimizer 報表頁面上使用來自 Customer Journey Analytics 的自訂範本文件 | 您現在可以在 Adobe Journey Optimizer 中自訂新的報告介面，只要[在 Customer Journey Analytics 中建立或編輯範本](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=tw)，然後將要在 Journey Optimizer 報告頁面上使用的範本儲存起來即可。 過去，Adobe Journey Optimizer 中的新報告介面無法自訂。 |
| Analysis Workspace 中的範本 | [預先建立範本](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/templates/use-templates)和[公司範本](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/templates/create-templates)現已可在 Customer Journey Analytics 中使用。 |
| 智慧型註解 (第 2 版) | [智慧型註解](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=en)現在可使用以下視覺效果：折線圖、長條圖、水平長條圖、甜甜圈圖、區域圖、流程圖和流失存活圖。 您可以選取在展開視圖中一次顯示所有智慧型註解，也可以在逐一視圖中顯示單一智慧型註解。 |

## 2024

| 功能 | 說明 |
| --- | --- |
| **2024 年 11 月** | |
| BI 擴充功能使用案例 | Power BI Desktop 和 Tableau Desktop 等 BI 工具的多個 [BI 擴充功能使用案例](/help/use-cases/data-views/bi-extension-usecases.md)的文件。 |
| 彙整和隱私權要求 | 新增通知，說明因為隱私權要求而造成[彙整過程中即將發生的變更](/help/stitching/faq.md#frequently-asked-questions)。 |
| **2024 年 10 月** | |
| 歷程版面視覺效果 | [歷程畫布](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=tw)為 Analysis Workspace 的視覺效果，讓您能夠分析人們如何完成或退出已定義的歷程。 |
| 資產轉移 | 讓您可以將專案、區段和計算量度等元件的[所有權轉移](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/tools/asset-transfer/transfer-assets)給其他使用者，以確保連續性和適當的存取權限。 |
| 已改善的使用情況介面 | 已更新有關已改善的介面之文章，顯示您在[所有連線中已擷取和可報告列的使用情況](/help/connections/manage-connections.md#usage) |
| 共用裝置 | 新增了[使用案例文章](/help/use-cases/stitching/shared-devices.md)，提供有關共用裝置的背景、如何使用彙整處理和緩解來自共用裝置的資料，以及使用查詢服務了解資料中的共用裝置暴露情況。 |
| 有關 Analysis Workspace Performance 請求因素的新資訊 | [Analysis Workspace 效能最佳化](/help/technotes/optimizing-performance.md)文章中的新[請求因素](/help/technotes/optimizing-performance.md#request-factors)部分介紹了如何處理請求以及影響處理時間的各種因素。 |
| Workspace 和元件 | 重新整理了有關 Analysis Workspace 專案 (專案、視覺效果和面板) 與元件 (註解、維度、(經計算的) 量度、區段、日期範圍、警報、已排程專案和客群) 的文件。 |
| 引導式分析 | 已將文件更新為可從 Analysis Workspace 內部使用[引導式分析](/help/guided-analysis/overview.md)。 |
| 更新客群文件 | 自 Analysis Workspace 中的視覺效果[建立客群](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-components/audiences/publish?lang=en)時，面板區段和欄位區段已做為附加條件納入其中。 |
| **2024 年 9 月** | |
| 摘要資料更新 | 已更新摘要資料文章，其中包含有關在報告摘要資料時如何正確使用[查詢資料](/help/data-views/summary-data.md#lookup-data)的資訊。 |
| BI 擴充功能更新 | 在 BI 擴充功能文件中新增[預設和限制](/help/data-views/bi-extension.md#defaults-and-limitations)區段。 |
| 警報 | 將 Customer Journey Analytics 中現已提供的[警報](/help/components/c-intelligent-alerts/intelligent-alerts.md)功能新增到文件。 |
| 計算量度管理器和區段管理器的「使用於」欄中的額外資訊 | [計算量度管理器](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=en)和[區段管理器](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=en)之「使用於」欄包含以下新報告區域：Report Builder 和 Ad-hoc 元件 |
| **2024 年 8 月** | |
| B2B 專案範例 | 新增[使用案例](/help/use-cases/b2b/example.md)，記錄如何使用新的[轉換資料集以進行 B2B 查詢](/help/connections/transform-datasets-b2b-lookups.md)功能，在 Customer Journey Analytics 中設定、配置和報告基於設定檔 (個人) 層級的 B2B 資料。 |
| 更新了資料匯出使用案例 | 新增更多詳細的查詢範例到[查詢服務 (資料蒸餾器) 和匯出資料集](/help/use-cases/data-export/queryservice-export-datasets.md)，以說明如何使用回顧期間將歸因正確套用至工作階段。 |
| 摘要資料 | 新增有關[摘要資料](/help/data-views/summary-data.md)、[摘要資料群組元件設定](/help/data-views/component-settings/summary-data-group.md)和[摘要資料使用案例](/help/use-cases/data-views/summary-data.md)的文件。 |
| **2024 年 7 月** | |
| 已新增快速計算量度的相關資訊。 | 已更新[量度](/help/components/apply-create-metrics.md)中的資訊，以釐清這兩者之間的差異：[在計算量度產生器中建立的計算量度](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects)，[在單一專案中作為快速計算量度建立的計算量度](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project)。 也新增更多有關如何建立快速計算量度的詳細資料。<p>在計算量度產生器中建立的計算量度可在元件清單中使用，並可套用到整個組織的專案，而作為快速計算量度建立的計算量度只能在建立它們的專案中使用。</p><p>也更新[建立量度](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md)中的資訊以做出類似的釐清。</p> |
| 衍生欄位移除重複資料功能 | 新增有關衍生欄位[移除重複資料](/help/data-views/derived-fields/derived-fields.md#deduplicate)功能的文件。 |
| 已更新常見錯誤訊息 | 對[常見錯誤訊息](/help/analysis-workspace/workspace-faq/error-messages.md)進行了小幅更新。 |
| **2024 年 6 月** | |
| 已更新提及串流媒體功能的產品名稱 | 當提及用於收集串流媒體資料並將其顯示在 Analysis Workspace 的串流媒體功能集時，出現「媒體分析」和「串流媒體」的地方將替換為名稱「串流媒體收集附加元件」和「串流媒體收集」。 <p>這些更新可在 Customer Journey Analytics 文件以及[串流媒體收集文件](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/media-overview)中取得。</p> |
| 圖表型拼接 | 以圖表式彙整簡介更新和重組[彙整文件](/help/stitching/overview.md)。 |
| AI 助理 | 新增有關 Customer Journey Analytics 之 AI 助理的[文件](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant)。 |
| 轉換資料集以進行 B2B 查詢 | 新增有關如何使用 B2B 查詢資料集的轉換來支援[在 B2B 資料上進行人員型查詢](/help/connections//transform-datasets-b2b-lookups.md) (包括帳戶、機會、行銷清單和行銷活動)。 |
| 衍生欄位函數和函數範本 | 新增有關其他衍生欄位函數 ([數學](/help/data-views/derived-fields/derived-fields.md#math)、[下一個或上一個](/help/data-views/derived-fields/derived-fields.md#next-or-previous)和[總結](/help/data-views/derived-fields/derived-fields.md#summarize)) 及 [函數範本](/help/data-views/derived-fields/derived-fields.md#function-templates)的文件。 |
| **2024 年 5 月** | |
| Target 整合 | 在有關如何整合 Target 和 Customer Journey Analytics 的 [Adobe 整合區段中新增文章](/help/integrations/at.md)。 |
| 使用組織原則限制時，將 Customer Journey Analytics 報告匯出到 Google 雲端平台時的所需資訊 | 將 Adobe 擁有的 Google 雲端平台組織 ID 新增至[設定雲端匯出位置](/help/components/exports/cloud-export-locations.md)文件，以便將 Customer Journey Analytics 報告匯出至 Google 雲端平台。 <p>只有當組織在 Google Cloud Platform 中使用[組織原則限制](https://cloud.google.com/storage/docs/org-policy-constraints)時才需要此資訊。</p> |
| 有關將元件新增至專案的文件 | 新增了有關如何[將各種類型的元件新增至 Analysis Workspace 中的專案](/help/components/use-components-in-workspace.md)的一般資訊。 |
| 資料匯出使用案例 | 一組新文章，說明[資料匯出使用案例](/help/use-cases/data-export/overview.md)以及如何使用 Experience Platform 和 Customer Journey Analytics 功能來實作這些使用案例 |
| 關於從 Adobe Analytics 升級到 Customer Journey Analytics 的新文件 | 對於從 Adobe Analytics 升級到 Customer Journey Analytics 的組織來說，根據組織目前的 Adobe Analytics 實施和長期目標，有多種升級選項和許多需要牢記的考量事項。<p>現在提供新的文件資源來協助您更加瞭解：</p><ul><li>存在的各種升級路徑</li><li>根據組織目前的 Adobe Analytics 實施可以使用哪些升級路徑</li><li>每種升級路徑的優點和缺點</li><li>每個升級路徑的逐步操作指導</li><li>處理歷史資料的考量事項</li><li>及更多內容！</li></ul><p>[開始升級到 Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md)。</p> |
| 關於自訂日期範圍的更新文件 | 更新螢幕擷圖以及與[範例日期範圍](/help/components/date-ranges/custom-date-ranges.md)相關的程序，以符合目前的產品特色和設計。 |
| 有關維度的概觀資訊 | 新增有關[維度](/help/components/dimensions/overview.md)的資訊。 |
| 來源連接器範例 | 說明如何[使用來源連接器](/help/data-ingestion/sources.md#use-a-source-connector)擷取資料時，新增可用的來源連接器範例。 |
| **2024 年 4 月** | |
| 預測統計技術 | 新增文章以說明[用於預測服務的統計技術](../analysis-workspace/c-forecast/statistics-forecasting.md)。 |
| 新增建議完整表格匯出以用於高基數維度的資訊 | 在[高基數維度的最佳做法](/help/components/dimensions/high-cardinality.md)中新增項目符號，以建議對高基數維度使用完整表格匯出。 |
| 在行動計分卡中新增有關智慧型註解的文件 | [智慧型註解](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions)可協助非分析師在沒有分析師協助下更了解他們的資料。 |
| Adobe Product Analytics 功能的新文件 | <ul><li>[功能矩陣](/help/guided-analysis/types/funnel.md)</li><li>強化[保留](/help/guided-analysis/types/retention.md)</li><li>[強化漏斗中的洞察](/help/guided-analysis/types/funnel.md)</li><li>比較單一漏斗步驟中的事件</li></ul> |
| **2024 年 3 月** | |
| 關於「用於」欄的使用情況資訊，僅從 2023 年 9 月開始提供。 | 澄清[專案登陸頁面](/help/getting-started/landing.md)上的「**使用於**」欄的使用情況資訊只能追溯到 2023 年 9 月。 |
| 新增有關針對僅限專案的工作區元件之權限強化的文件 | 如果您與其他使用者共用專案，這些使用者可以編輯[快速區段](/help/components/segments/seg-quick.md)以及共用專案中嵌入的其他僅限專案的元件。 |
| **2024 年 2 月** | |
| 專案共用文件更新 | 新增有關如何[檢視與您共用之專案](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you)的資訊。<p>同時也簡化有關[共用個別或多個專案](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role)的資訊。</p> |
| 新增設定雲端匯出位置時將檔案上傳到 Azure SAS 和 Azure RBAC 的權限要求 | 新增在[設定雲端匯出帳戶](/help/components/exports/cloud-export-accounts.md)和[設定雲端匯出位置](/help/components/exports/cloud-export-locations.md)時，將檔案上傳到 Azure SAS 和 Azure RBAC 的確切權限要求。 |
| 新增設定雲端匯出位置時，將檔案上傳到 Amazon S3 角色 ARN 和 GCP 貯體的權限要求 | 新增[設定雲端匯出位置](/help/components/exports/cloud-export-locations.md)時，將檔案上傳到 Amazon S3 角色 ARN 和 Google Cloud Platform 貯體時的確切權限要求。 |
| 澄清產品管理員始終有權限將完整表格匯出 | 進行以下變更，以釐清獲指派產品管理員角色的使用者預設擁有從 Analysis Workspace 匯出完整表格的存取權： <ul><li>新增一個新項目符號至[產品管理員預設權限](/help/technotes/access-control.md#product-admin-default-permissions)。</li><li>在[將完整表格匯出至雲端的最低要求](/help/analysis-workspace/export/export-cloud.md#minimum-requirements)下方新增註釋。</li></ul> |
| 釐清從 Adobe Analytics 移轉元件期間會重新建立區段 | 在 [Adobe Analytics 使用者的使用手冊](/help/getting-started/aa-to-cja-user.md)中，釐清在元件移轉過程中會在 Adobe Analytics 中自動重新建立區段，因此無需手動重新建立。 |
| 略過記錄詳細資料 | 新增有關在連線中略過記錄詳細資料功能的文件。 請參閱[連線詳細資料](../connections/manage-connections.md#connection-details)以了解更多資訊。 |
| **2024 年 1 月** | |
| 預測 | 新增有關[預測](../analysis-workspace/c-forecast/forecasting.md) (Analysis Workspace 的新功能) 的文件，用於使用任何支援的時間顆粒度 (每小時、每天、每週、每月和每年) 為自由格式表格和折線圖預測標準或計算量度。 |
| 更新有關匯出完整表格時新增帳戶和位置的文件 | 更新文件，以反映[從 Analysis Workspace 匯出完整表格](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace)時，在設定新帳戶或位置時的小幅度介面更新。<p>新的&#x200B;[!UICONTROL **新增帳戶**]&#x200B;選項現在可以在&#x200B;[!UICONTROL **帳戶**]&#x200B;下拉式選單中使用。 [!UICONTROL **新增位置**]&#x200B;選項 (先前作為&#x200B;[!UICONTROL **位置名稱**]&#x200B;下拉式選單旁邊的按鈕提供) 現在可在選單內使用。 |
| 從 Adobe Analytics 移轉時的新元件移轉資訊 | 新增資訊至[從 Adobe Analytics 發展而來](/help/getting-started/aa-to-cja.md)，以參考新的[元件移轉](https://experienceleague.adobe.com/zh-hant/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration.html)功能 (記錄在 Adobe Analytics 管理員指南中)。 |
| 釐清部分資訊僅供管理員使用 | 新增資訊，說明[計算量度管理員](/help/components/calc-metrics/cm-workflow/cm-manager.md)和[區段管理員](/help/components/segments/seg-manage.md)內所述的「上次使用」和「使用於」欄位僅供系統管理員使用。 |
| 匯出資料集所需的權限 | 新增資訊，說明將資料集匯出至雲端目標[所需的權限](/help/technotes/access-control.md)。 |
| 管理連線 | 根據客戶意見回饋更新[管理連線](../connections/manage-connections.md)文章。 |
| 衍生欄位 | 新增功能[限制](/help/data-views/derived-fields/derived-fields.md#limitations)摘要，以及說明如何決定[運算子](/help/data-views/derived-fields/derived-fields.md#operators) (用於函數) 的數量。 |

{style="table-layout:auto"}


## 2023

| 功能 | 說明 |
| --- | --- |
| **2023 年 12 月** | |
| 資料中心 | 新增有關 Customer Journey Analytics [託管位置](../technotes/data-centers.md)的文章。 |
| 護欄 | 新增列出 Customer Journey Analytics [護欄](../technotes/guardrails.md)的文章。 |
| 貨幣轉換更新 | 釐清有關如何[設定貨幣轉換](/help/data-views/component-settings/format.md)的文件。 |
| 異常偵測文件的更新 | 異常偵測的文件先前位於有關虛擬分析人員的區段中。 以下是所做的變更： <ul><li>術語 Virtual Analyst 已從文件中刪除。</li><li>「[異常偵測](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md)」的區段直接移至 Analysis Workspace 區段下方。</li></ul> |
| **2023 年 10 月** | |
| 使用衍生欄位來設定目標 | 新增[使用案例](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md)文章，說明如何使用衍生欄位來設定目標並加以報告。 |
| 將完整表格匯出至雲端 | 新增有關將包含數百萬 Workspace 列的完整表格匯出到雲端目標的文件。 <p>匯出完整表格可提供在 Workspace 中設計之資料表格的一次性或排程傳送，最多可支援五個劃分、五個量度、區段和計算量度，且全部都可以在串連表格中完成。 這是 Adobe Analytics 中 Data Warehouse 報告的演化，其中包含許多經常要求且目前在 Data Warehouse 中尚未提供的新功能。</p><p>如需更多資訊，請參閱[將 Customer Journey Analytics 報告匯出至雲端](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=zh-Hant)。 |
| 報告活動管理器 | 新增報告活動管理器的文件。 <p>報告活動管理器可讓您查看組織中每個連線的報告容量。 它為管理員提供報告使用量的詳細可見度，以便在尖峰報告時段輕鬆診斷和修正容量問題。</p> <p>已新增下列新文章：<ul><li>[報告活動管理器概觀](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[在報告活動管理器中檢視報告活動](/help/reporting-activity-manager/reporting-activity.md)</li><li>[在報告活動管理器中取消請求](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| 在管理頁面上新增欄 | 記錄現在可在[計算量度管理員](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=zh-Hant)和[區段管理員](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=zh-Hant)中使用的新欄位。 |
| 與 Adobe Analytics 比較 | 新增[概觀頁面](../getting-started/aa-vs-cja/overview.md)作為比較和理解 Customer Journey Analytics 和 Adobe Analytics 之間差異的簡介。 |
| 其他衍生欄位功能 | 更新有關新 [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup) 函數的文件。 |
| **2023 年 9 月** | |
| 已更新「媒體播放時間」面板的文章結構 | 已移除名為「媒體播放時間」的資料夾，並將該資料夾的內容合併為一篇文章：[「媒體播放時間」面板](/help/analysis-workspace/c-panels/media-playback-time-spent.md)。 <p>此變更會更符合其他面板的文件。</p> |
| 附加衍生欄位功能 | 已更新新的 [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) 和 [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) 功能，以及新增到 [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify) 功能的附加 CSV 功能的文件。 |
| 地區資料收集 | 已更新的[常見問題](../getting-started/cja-faq.md#12-regional-data-collection)，含有使用 Customer Journey Analytics 時關於區域資料收集的資訊。 |
| **2023 年 8 月** | |
| 「媒體播放時間」面板 | 已更新[媒體播放時間面板](/help/analysis-workspace/c-panels/media-playback-time-spent.md)的內容以提高可讀性。 |
| Report Builder 改良功能 | 已更新[排程活頁簿](/help/report-builder/schedule-reportbuilder.md)的內容，提供關於下載已排程任務的資訊。 已更新[建立資料區塊](/help/report-builder/create-a-data-block.md)的內容，提供關於使用開始日期作為維度的資訊。 |
| 已移動關於管理已排程專案的內容 | 在「Analytics 元件指南」中建立了一篇新文章，名為[已排程專案](/help/components/scheduled-projects-manager.md)。 此內容之前位於「Analytics 工具指南」的[已排程專案](/help/analysis-workspace/export/t-schedule-report.md)文章。 |
| Adobe Customer Journey Analytics 功能支援 | 相較於 Adobe Analytics，Customer Journey Analytics 已在工作階段化功能的&#x200B;*以新方式支援*&#x200B;表格中新增更多資訊。 [了解更多](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| 從 Adobe Analytics 發展而來 | 已更新 *(重新) 設定行銷管道*&#x200B;區段，並引用衍生欄位行銷管道功能範本。 [了解更多](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| 行動應用程式和其他平台的資料攝取快速入門指南 | 新增額外的資料攝取快速入門指南，旨在概述如何在 Customer Journey Analytics 中攝取和使用來自行動應用程式或其他平台 (例如桌面應用程式、遊戲主機上的遊戲、機上盒和 IoT 裝置上的應用程式) 的資料。 [了解更多](../data-ingestion/data-ingestion.md) |
| **2023 年 7 月** | |
| 工作階段設定 | 新增此資料檢視設定的主題。 [了解更多](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics 是一種與 Customer Journey Analytics 跨管道資料和洞察進行互動的新方式。 這些新功能使產品團隊能夠透過[引導式分析](/help/guided-analysis/overview.md)工作流程取得有關其產品體驗的自助資料和洞察。 |
| 衍生欄位 | [衍生欄位](/help/data-views/derived-fields/derived-fields.md)可讓您透過可自訂的規則產生器，迅速定義 (通常是複雜的) 資料操作。 |
| 已擴大對輪廓和查找資料的支援 | 提供將資料集新增為輪廓或查找資料集內欄位之查找的功能。 之前僅支援事件資料集。 [了解更多](/help/connections/create-connection.md) |
| Report Builder 改良功能 | <ul><li>[從儲存格篩選多個資料區塊](/help/report-builder/select-data-view.md)</li><li>[顯示和隱藏行與欄標題](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block.html?lang=zh-Hant#build-the-data-block)</li></ul> |
| Edge Network 地理位置查詢 | [資料流設定](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=zh-Hant)現已具備地理位置查詢服務，提供統一的地理位置資料。 |
| **2023 年 6 月** | |
| 跨管道分析與彙整 | 因為預期即將進行的變更會啟用彙整並進一步釐清如何使用彙整來提升跨管道分析，我們編輯了與跨管道分析功能相關的文件，以便參照[跨管道分析](../use-cases/cross-channel/cross-channel.md)做為 Customer Journey Analytics 功能和使用案例，並參照[彙整](../stitching/overview.md)做為完成此目標的重要功能。 |
| PowerBI 和 Tableau 可存取 Customer Journey Analytics 資料檢視 | Customer Journey Analytics BI 擴充功能可讓 SQL 存取您在 Customer Journey Analytics 中定義的資料視圖。 [了解更多](/help/data-views/bi-extension.md) |
| Adobe Journey Optimizer 資料檢視 | Customer Journey Analytics 管理員可以存取 Customer Journey Analytics 中一些額外的資料釋圖，標題為「AJO 資料釋圖 (沙箱名稱)」。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration)。 |
| 貨幣轉換 | 已更新[貨幣轉換](../data-views/component-settings/format.md#currency)支援的文件。 |
| 計算量度更新 | 已針對計算量度文件進行以下更新，使其與目前的 Customer Journey Analytics 功能維持一致： <ul><li>已更新 Customer Journey Analytics 中可用的[預設計算量度](/help/components/calc-metrics/default-calcmetrics.md)清單</li><li>已更新各種計算量度文章中的螢幕擷取畫面和程序 </li></ul> |
| **2023 年 5 月** | |
| 深度連結 (行動應用程式) 文件 | 可讓使用者傳送計分卡連結，這些連結會直接導向應用程式中的計分卡專案。 [了解更多](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=zh-Hant#share-scorecards-using-a-shareable-link) |
| Report Builder 中關於「從儲存格中選取資料檢視」的文件 | 此功能可讓使用者從儲存格中選取資料區塊的資料檢視。 [了解更多](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=zh-Hant) |
| Analytics 儀表板應用程式 (行動應用程式) 更新首頁的文件 | 更新的首頁可讓您在一個綜合計分卡清單中檢視所有計分卡。 [了解更多](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=zh-Hant#use-dashboards) |
| 最佳化更新 | 已更新關於[最佳化 Customer Journey Analytics 效能](/help/technotes/optimizing-performance.md)的文章 |
| Analysis Workspace 概觀 | 更新 [Analysis Workspace 概觀](/help/analysis-workspace/home.md)以包含更多一般概觀資訊和相關內容的連結。 |
| 建立專案 | 建立新文章，其中詳細說明如何在 Analysis Workspace [建立專案](/help/analysis-workspace/build-workspace-project/create-projects.md)。 |
| 排序左側邊欄中的元件 | 左側邊欄內新增關於元件清單排序的資訊。請參閱[元件概觀](/help/components/overview.md)中的「搜尋、篩選和排序元件清單」一節。 |
| 從自由格式表格中刪除包含動態維度的列 | 已新增如何使用 x 圖示快速刪除包含動態維度的特定列的資訊。 請參閱[篩選和排序表格](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md)中的「從表格中快速排除特定列」一節。 |
| 在面板中新增視覺效果的按鈕 | 已在 Analysis Workspace 中每個面板底部新增有關新按鈕的資訊，讓您可快速新增視覺效果。 請參閱[視覺效果概觀](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)中的「將視覺效果新增到面板」一節。 |
| 智慧標題文件 | 使用台詞視覺效果[自然語言摘要](/help/analysis-workspace/visualizations/intelligent-captions.md)來增強使用者的故事講述效果。 |
| 衍生欄位 | 已新增[衍生欄位](../data-views/derived-fields/derived-fields.md)功能的文章。 |
| **2023 年 4 月** |  |
| 關於使用區段做為維度的影片 | 更新關於使用區段做為維度的影片 <p>該影片連結自「[建立區段](/help/components/segments/seg-create.md)」頁面。</p> <p>以下是影片的直接連結：[在 Analysis Workspace 中使用區段做為維度](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=zh-Hant)。</p> |
| 區段文件 | 新增說明如何使用[區段產生器](/help/components/segments/seg-builder.md)的文章。 <p>簡化了[建立區段](/help/components/segments/seg-create.md)和[區段概觀](/help/components/segments/seg-overview.md)文件。</p> |
| 實驗面板文件更新 | 新增有關[解釋非隨機維度](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/experimentation.html?lang=zh-Hant#non-randomized)的章節。 |
| 專案區段 (臨時和快速區段) | 簡化了專案區段的文件，並刪除重複資訊。 建立臨時區段的步驟現在已經和下列步驟相結合，用於[建立快速區段](/help/components/segments/seg-quick.md)。 |
| **2023 年 3 月** | |
| 整合決策管理資料 | 已新增內容來說明如何[在 Customer Journey Analytics 中整合 Adobe Journey Optimizer 決策管理資料](/help/integrations/ajo-od.md)。 |
| 在行動計分卡中建立資料故事 | [資料故事](/help/mobile-app/create-scorecard.md#create-data-stories)是圍繞中心主題或量度建置的支援資料點、業務內容和相關量度的集合。 |
| 更新功能支援 | 已透過 Customer Journey Analytics 中提供、但在 AA 中無法使用或不支援的功能表來更新 [Customer Journey Analytics 功能支援](/help/getting-started/aa-vs-cja/cja-aa.md)。 |
| 預設計算量度 | 已新增說明 [Adobe 提供的預設計算量度](/help/components/calc-metrics/default-calcmetrics.md)的內容。 |
| 資料字母排序 | <p>為資料字典新增了新文件，包括[概觀](/help/components/data-dictionary/data-dictionary-overview.md)、[檢視](/help/components/data-dictionary/view-data-dictionary.md)、[編輯 &#x200B;](/help/components/data-dictionary/edit-entries-data-dictionary.md)，以及[監視](/help/components/data-dictionary/monitor-data-dictionary-health.md)資料字典。</p><p>已更新[新增元件說明](/help/components/add-component-descriptions.md)中的資訊，以說明資料字典功能。</p> |
| 專案連結共用 (不需登入) | <p>已更新現有文件，說明如何與無權存取 Analysis Workspace 的人員共用專案的唯讀連結。</p> <p>已更新使用者文件，包括[共用專案](/help/analysis-workspace/curate-share/share-projects.md)和[建立可共用連結](/help/analysis-workspace/curate-share/shareable-links.md)。</p> <p>已將管理員選項新增至[偏好設定](/help/analysis-workspace/user-preferences.md)。</p> |
| **2023 年 2 月** | |
| 比較 Customer Journey Analytics 和 BI 解決方案 | Customer Journey Analytics 與典型 BI 解決方案[比較](../getting-started/cja-vs-bi.md)的新文件。 |
| Audiences 文件更新 | 有關[延遲的注意事項](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=zh-Hant#latency)的新章節。 |
| Audiences 文件的更新 | 建立客群之後，Adobe 會[為每個新的 Customer Journey Analytics 客群建立一個 Experience Platform 串流細分群體](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=zh-hant#after-audience-created)。 |
| 工作區行事曆和日期範圍 | 更新內容以說明相對日期範圍、公式計算更新和行事曆 UI 變更。 查看[關於相對面板日期範圍](/help/components/date-ranges/overview.md#custom-date-ranges)。 |
| Mobile 計分卡 | 新增文件區段，說明如何顯示和隱藏比較日期範圍。 請參閱 Customer Journey Analytics 中的「[顯示比較日期範圍](/help/mobile-app/create-scorecard.md#show-comparison-dates)」。 |
| **2023 年 1 月** | |
| 篩選和排序表格 | 已更新[篩選和排序表格](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md)中的內容 (包括新增過程和說明可用選項)。 重新命名本文的「分頁、篩選和排序表格」。 |
| 資料攝取快速入門指南 | 新增有關如何在 Customer Journey Analytics 中[擷取和使用資料](/help/data-ingestion/data-ingestion.md)的文件內容。 |
| 工作區資料夾 | [資料夾管理](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md)的專用頁面。 |
| 工作區使用者偏好設定 | [偏好設定](/help/analysis-workspace/user-preferences.md)現在提供許多其他使用者偏好設定。 |
| 自動儲存工作區專案 | 已更新內容，在[儲存專案](/help/analysis-workspace/build-workspace-project/save-projects.md)中加入自動儲存功能。 |
| 登陸頁面 | 新的登陸頁面更新[登陸頁面](/help/getting-started/landing.md)。 |
| 排程活頁簿 | 說明如何在 Report Builder 中[排程活頁簿](/help/report-builder/schedule-reportbuilder.md)的專用頁面。 |
| 針對輪廓及查閱資料集提供物件陣列支援 | 已更新[使用物件陣列](/help/use-cases/object-arrays.md)和[攝取 Adobe Experience Platform 客群](/help/use-cases/data-ingestion/ingest-aep-segments.md)，以反映針對輪廓及查閱資料集的物件陣列支援。 |

{style="table-layout:auto"}

## 2022

| 日期 | 更新說明 |
| --- | --- |
| **2022 年 12 月** |  |
| 2022 年 12 月 16 日 | 新增有關[管理 Customer Journey Analytics 資料使用情況](/help/technotes/estimate-usage.md)的主題。 |
| **2022 年 10 月** | |
| 2022 年 10 月 | 有關[排程專案的密碼保護](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=zh-Hant#password)的新主題。 此功能支援 [HIPAA 整備程度](https://www.adobe.com/tw/trust/compliance/hipaa-ready.html)。 |
| 2022 年 10 月 | 有關[客戶自控金鑰](/help/privacy/cmk.md)的新主題。 此功能支援 [HIPAA 整備程度](https://www.adobe.com/tw/trust/compliance/hipaa-ready.html)。 |
| 2022 年 10 月 | 新增有關 [Customer Journey Analytics 稽核記錄](/help/privacy/audit-log.md)的主題。 |
| 2022 年 10 月 | 新主題：[關鍵量度摘要](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=zh-Hant)視覺化。 |
| 2022 年 10 月 | 新章節：[資料檢視中的日期和日期-時間功能](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=zh-Hant#date) |
| 2022 年 10 月 | 行動應用程式：新主題：[自訂詳細檢視](https://experienceleague.adobe.com/docs/analytics/analyze/mobapp/create-scorecard.html?lang=zh-Hant#view-detail-slides)。 |
| 2022 年 10 月 | [Customer Journey Analytics 功能支援](/help/getting-started/aa-vs-cja/cja-aa.md)主題的更新。 |
| **2022 年 9 月** | |
| 2022 年 9 月 | 新增有關[將 Google Analytics 資料移轉到 Customer Journey Analytics](/help/use-cases/third-party/ga/overview.md) 的使用案例。 |
| 2022 年 9 月 | Workspace [組合圖表](/help/analysis-workspace/visualizations/combo-charts.md)的新主題。 |
| 2022 年 9 月 | Workspace [實驗面板](/help/analysis-workspace/c-panels/experimentation.md)的新主題。 |
| **2022 年 8 月** | |
| 2022 年 8 月 | 有關 [Analytics 來源連接器的跨區域支援](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=zh-Hant)的 Adobe Experience Platform 文章 |
| 2022 年 8 月 | 大幅更新有關 [Customer Journey Analytics 存取控制](/help/technotes/access-control.md)的文章。 |
| 2022 年 8 月 | 新增有關 [Customer Journey Analytics 支援資料控管標籤和原則](/help/data-views/data-governance.md)的文章。 |
| 2022 年 8 月 | 新增[比較透過 Analytics 來源連接器傳遞的 Analytics 資料的術語](/help/getting-started/aa-vs-cja/terminology.md)的文章 |
| 2022 年 8 月 | 新增有關[將對象發佈到即時客戶輪廓](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=zh-hant)的文件。 |
| **2022 年 7 月** | |
| 2022 年 7 月 | [「媒體播放時間」面板](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=zh-hant)文件。 |
| 2022 年 7 月 | [「媒體同時檢閱者」面板](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=zh-hant)文件。 |
| 2022 年 7 月 | [第一個工作階段](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=zh-Hant#new-repeat)報告文件。 |
| **2022 年 6 月** | |
| 2022 年 6 月 | 關於 [AAID、ECID、AACUSTOMID 和 Analytics 來源連接器](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=zh-hant)的新文章 |
| 2022 年 6 月 | 新增 [Adobe Analytics 處理規則、VISTA 和分類與 Analytics 來源連接器的「資料準備」的比較](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md)的文章 |
| 2022 年 6 月 | 新增有關[虛擬報告環境和沙箱環境](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md)的文章。 |
| 2022 年 6 月 | 新增有關[比較在 Adobe Analytics 和 Customer Journey Analytics 報告功能的資料處理](/help/getting-started/aa-vs-cja/data-processing-comparisons.md)文章。 |
| 2022 年 6 月 | 新增有關[結合報告套裝與不同的結構描述](/help/use-cases/aa-data/combine-report-suites.md)的文章。 |
| 2022 年 6 月 | 新增有關[以行動計分卡共用註解](/help/components/annotations/mobile-annotations.md)的文章。 |
| 2022 年 6 月 | 新增有關 [Customer Journey Analytics 中 Analytics Labs](/help/labs/labs.md) 的文章。 |
| 2022 年 6 月 | 新增有關[支援數值欄位做為查閱鍵和查閱值](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=zh-hant#numeric)的區段。 |
| 2022 年 6 月 | 更新[流量視覺效果工作流程](/help/analysis-workspace/visualizations/c-flow/create-flow.md)。 |
| **2022 年 5 月** | |
| 2022 年 5 月 | 大幅更新有關在 Customer Journey Analytics 中[建立連線](/help/connections/create-connection.md)的文章。 |
| 2022 年 5 月 | 新增有關如何[在 Customer Journey Analytics Report Builder 中管理資料區塊](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=zh-hant)的文章。 |
| 2022 年 5 月 | 新增有關[將 Adobe Experience Platform 客群帶進 Customer Journey Analytics](/help/use-cases/data-ingestion/ingest-aep-segments.md) 的文章。 |
| **2022 年 4 月** | |
| 2022 年 4 月 | [維度子字串](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=zh-hant)文件。 |
| 2022 年 4 月 | 新增 [Adobe Analytics 使用者適用的 Customer Journey Analytics 使用指南](/help/getting-started/aa-to-cja-user.md)。 |
| **2022 年 3 月** | |
| 2022 年 3 月 | 新增 [Customer Journey Analytics 註解 API 文件](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/)。 |
| 2022 年 3 月 | 有關[工作區中註解](/help/components/annotations/overview.md)的新文件。 |
| 2022 年 3 月 | 有關[估算連線規模](/help/getting-started/cja-faq.md)的重大更新內容。 |
| **2022 年 2 月** | |
| 2022 年 2 月 | 新增適用於從 Adobe Analytics 移至 Customer Journey Analytics 的管理員指南：[Adobe Analytics 至 Customer Journey Analytics 的發展進程](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=zh-Hant) |
| **2022 年 1 月** | |
| 1 月 2022 日 | 新增[在 Customer Journey Analytics 中使用繫結維度和量度](/help/use-cases/data-views/binding-dimensions-metrics.md)的使用案例 |
| 1 月 2022 日 | 新增關於[繫結維度和量度](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=zh-Hant#binding-dimension)，以及新的[[!UICONTROL 最先已知]和[!UICONTROL 最後已知]配置設定](/help/data-views/component-settings/persistence.md#allocation-settings)的新功能文件 |
| 1 月 2022 日 | 新增有關[比較 Adobe Analytics 資料與 Customer Journey Analytics 中的 Analytics 資料](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=zh-Hant)的文章 |

{style="table-layout:auto"}

## 2021

| 日期 | 更新說明 |
| --- | --- |
| **2021 年 11 月** | |
| 2021 年 11 月 | 已更新「連線詳細資料」頁面上「[[!UICONTROL 略過的記錄]](/help/connections/manage-connections.md)」文件。 |
| **2021 年 10 月** | |
| 2021 年 10 月 | 適用於 Customer Journey Analytics 之 [Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html?lang=zh-Hant#) 的文件。 |
| 2021 年 10 月 | Customer Journey Analytics [稽核紀錄](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) API 文件 |
| 2021 年 10 月 | [Analytics 儀表板視覺效果](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=zh-hant#apply-visualizations)的紀錄 |
| 2021 年 10 月 | [!UICONTROL 連線]&#x200B;[資料保留](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=zh-hant#set-rolling-window-for-connection-data-retention)滾動時段的文件。 |
| **2021 年 9 月** | |
| 2021 年 9 月 | [量度重複資料刪除](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=zh-hant)文件 |
| 2021 年 9 月 | [報表中的「日光節約時間」支援](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=zh-hant#calendar) |
| 2021 年 9 月 | [客戶行事曆](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=zh-hant#calendar)文件 |
| 2021 年 9 月 | [布林值欄位](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=zh-hant)文件 |
| 2021 年 9 月 | 將資料檢視中的元件設定拆解成個別檔案：<ul><li>[[!UICONTROL 元件]設定概觀](/help/data-views/component-settings/overview.md)</li><li>[[!UICONTROL 歸因]元件設定](/help/data-views/component-settings/attribution.md)</li><li>[[!UICONTROL 行為]元件設定](/help/data-views/component-settings/behavior.md)</li><li>[[!UICONTROL 格式]元件設定](/help/data-views/component-settings/format.md)</li><li>[[!UICONTROL 包含/排除]元件設定](/help/data-views/component-settings/include-exclude-values.md)</li><li>[[!UICONTROL 量度重複資料刪除]元件設定](/help/data-views/component-settings/metric-deduplication.md)</li><li>[[!UICONTROL 無值]元件設定](/help/data-views/component-settings/no-value-options.md)</li><li>[[!UICONTROL 持續性]元件設定](/help/data-views/component-settings/persistence.md)</li><li>[[!UICONTROL 值分組]元件設定](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| 2021 年 9 月 | 新增有關在 Customer Journey Analytics 中[合併報告套裝的影響](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-faq.html?lang=zh-Hant#6.-considerations-when-merging-report-suites-in-cja)的章節。 |
| **2021 年 8 月** | |
| 2021 年 8 月 | 新增有關增強 Customer Journey Analytics 之[連線](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=zh-hant)體驗的章節。 |
| 2021 年 8 月 | 有關[「資料檢視」維度中區分大小寫](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=zh-hant#configure-behavior-settings)的新章節。 |
| **2021 年 6 月** | |
| 2021 年 6 月 | 有關「工作區」中[之前專案版本](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=zh-hant#previous-version)的新文件。 |
| **2021 年 4 月** | |
| 2021 年 4 月 | 有關[持續性](/help/data-views/component-settings/persistence.md)的新主題。 |
| 2021 年 4 月 | 有關「工作區」中支援排定專案的新文件。 |
| 2021 年 4 月 | 有關[強化「資料檢視」體驗](/help/data-views/data-views.md)的新主題。 |
| 2021 年 4 月 | 有關[擷取 Google Analytics 資料](/help/use-cases/third-party/ga/overview.md)和[分析該資料](/help/use-cases/third-party/ga/report.md)的新主題。 |
| 2021 年 4 月 | 有關「工作區」中[排程報告](/help/analysis-workspace/export/t-schedule-report.md)的新增主題。 |
| 2021 年 4 月 | 新增有關 [Customer Journey Analytics 中高基數維度](/help/components/dimensions/high-cardinality.md)的主題。 |
| **2021 年 3 月** | |
| 2021 年 3 月 | 有關支援 [Analytics 儀表板](/help/mobile-app/home.md) (行動應用程式) 的新增主題。 |
| 2021 年 3 月 | 有關「工作區」中[使用者偏好](/help/analysis-workspace/user-preferences.md)的新主題。 |
| **2021 年 2 月** | |
| 2021 年 2 月 | 有關使用 [Adobe Experience Platform 中的「行銷管道」維度](/help/use-cases/aa-data/marketing-channels.md)的新主題。 |
| 2021 年 2 月 | 發佈新的 [Customer Journey Analytics API](https://www.adobe.io/cja-apis/docs/) 文件。 |
| **2021 年 1 月** | |
| 1 月 2021 日 | 有關[將標準查詢新增至您的資料集](/help/connections/standard-lookups.md)的新主題。 |

{style="table-layout:auto"}

## 2020

| 日期 | 更新說明 |
| --- | --- |
| 2020 年 11 月 13 日 | 新增有關[跨管道分析](/help/stitching/overview.md)的主題，可讓您為資料集的人員 ID 重設金鑰，並啟用多個資料集的無縫結合。 |
| 2020 年 11 月 13 日 | 新增有關[匯入客服中心和 Web 資料](/help/use-cases/cross-channel/call-center.md)的新使用案例。 |
| 2020 年 11 月 10 日 | 新增有關刪除資料元件對[常見問題集](/help/getting-started/cja-faq.md)之影響的區段。 |
| 2020 年 11 月 2 日 | [Customer Journey Analytics 功能支援](/help/getting-started/aa-vs-cja/cja-aa.md)頁面的更新。 |
| 2020 年 11 月 | 新增有關[移除回填限制](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=zh-hant#backfill-historical-data)以完成連線的內容。 |
| 2020 年 10 月 7 日 | 新增有關[合併事件資料集](/help/connections/combined-dataset.md)的主題。 |
| 2020 年 9 月 15 日 | 新增有關[資料擷取](/help/data-ingestion/data-ingestion.md)的主題。 |
| 2020 年 9 月 2 日 | 更新有關[使用者權限](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=zh-hant)的區段。 |
| 2020 年 7 月 | 新增有關[使用者 ID 恆等映射選項](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=zh-hant)的資訊。 |
| 2020 年 7 月 | 有關[物件陣列](/help/use-cases/object-arrays.md)或「資料階層」的新主題已新增。 |
| 2020 年 4 月 14 日 | 對[建立連線](/help/connections/create-connection.md)主題中最新 UI 的更新。 |
| 2020 年 2 月 27 日 | 更新 [Customer Journey Analytics 功能支援](/help/getting-started/aa-vs-cja/cja-aa.md) |
| 2019 年 12 月 | Customer Journey Analytics 文件的第一份草稿 |

{style="table-layout:auto"}
