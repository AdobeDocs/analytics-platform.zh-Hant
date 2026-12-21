---
title: 在Customer Journey Analytics中管理資料摘要
description: 瞭解如何在Customer Journey Analytics中篩選、編輯、複製、停止、暫停、啟用、標籤和封存資料摘要，以及檢視其工作歷史記錄。
hide: true
feature: Components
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
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '1780'
ht-degree: 2%
---
# 管理資料摘要

{{release-limited-testing}}

在您[建立資料摘要](create-feed.md)後，您可以尋找、編輯、複製、停止、暫停、啟動、標籤和封存該摘要，以及檢視其工作歷史記錄。

管理員可檢視組織內所有使用者建立的資料摘要。<!-- SME CHECK: Do non-admins see only the data feeds they create? Unlike the Full-table exports and Logs tabs, the Data feeds tab has no "View ... for all users" option. Is the Created by filter available to non-admins? -->

<!-- FOLLOW-UP: Add a screenshot of the Data feeds tab. -->

## 篩選和搜尋資料摘要

若要尋找所需的資訊，您可以篩選資料摘要清單或搜尋資料摘要。

### 篩選資料摘要清單

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. Select [!UICONTROL **資料摘要**]&#x200B;索引標籤。

1. Select **篩選器**&#x200B;圖示![篩選器圖示](/help/assets/icons/Filter.svg)。

   您可以依下列條件篩選：

   | 篩選器 | 說明 |
   | --- | --- |
   | [!UICONTROL **狀態**] | 資料摘要的狀態。 可使用下列狀態： <ul><li>[!UICONTROL **作用中**]：資料摘要正在執行，且工作已排程。</li><li>[!UICONTROL **已停止**]：已停止的即時摘要。 當您[啟用](#activate-a-data-feed)已停止的資料摘要時，它不會傳送其停止時間的資料。 若要取得該資料，請為缺少的日期建立回填摘要。</li><li>[!UICONTROL **已暫停**]：已暫停的回填摘要。 當您[啟動](#activate-a-data-feed)暫停的資料摘要時，它會從中斷的地方繼續。</li><li>[!UICONTROL **錯誤**]：資料摘要的最後5個作業在列中失敗。 在您[啟動](#activate-a-data-feed)資料摘要之前，不會再排程工作。 系統已傳送電子郵件通知您資料摘要已停用。</li><li>[!UICONTROL **已完成**]：資料摘要的排程已結束。 回填摘要已傳送其所有日期的資料，或即時摘要已達到其到期日。</li><li>[!UICONTROL **已封存**]：資料摘要為[已封存](#archive-a-data-feed)。 封存的資料摘要無法變更或還原。</li></ul> <!-- SME CHECK (Error): Who receives the "feed deactivated" email: the users in the Notify field, the creator, or both? FOLLOW-UP: Planned statuses not yet in the UI: Error complete (shows as an error but behaves like Completed), Draft (save as draft), and Pending. Add them when they ship. --> |
   | [!UICONTROL **帳戶類型**] | 資料摘要傳送資料的目的地雲端帳戶型別。 可用的帳戶型別如下： <ul><li>[!UICONTROL **AEP Data Landing Zone**]</li><li>[!UICONTROL **Amazon S3 Role ARN**]</li><li>[!UICONTROL **Google雲端儲存空間**]</li><li>[!UICONTROL **Azure RBAC**]</li><li>[!UICONTROL **Azure SAS**]</li><li>[!UICONTROL **Snowflake**]</li></ul><p>如需有關如何設定帳戶及其中的位置的資訊，請參閱[設定雲端匯出帳戶](/help/components/exports/cloud-export-accounts.md)和[設定雲端匯出位置](/help/components/exports/cloud-export-locations.md)。</p> |
   | [!UICONTROL **Type**] | 資料摘要的型別。 可使用下列型別： <ul><li>[!UICONTROL **回填**]：回填摘要，會傳送歷史資料。</li><li>[!UICONTROL **每日**]：每日傳送資料的即時摘要。</li><li>[!UICONTROL **小時**]：即時摘要，每小時傳送資料。</li></ul><p>如需詳細資訊，請參閱[建立和設定資料摘要](create-feed.md#create-and-configure-data-feed)中的&#x200B;[!UICONTROL **摘要型別**]&#x200B;和&#x200B;[!UICONTROL **頻率**]&#x200B;欄位。</p> |
   | [!UICONTROL **建立者**] | 建立資料摘要的使用者。 |

   {style="table-layout:auto"}

### 搜尋資料摘要

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. Select [!UICONTROL **資料摘要**]&#x200B;索引標籤。

1. 在右上角的搜尋欄位中，開始輸入您要搜尋的資料摘要名稱。 搜尋只會比對資料摘要名稱。

## 檢視資料摘要詳細資料

您可以檢視資料摘要的詳細資訊，而無需開啟它。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. Select [!UICONTROL **資料摘要**]&#x200B;索引標籤。

1. Select資料摘要名稱旁的&#x200B;**資訊**&#x200B;圖示![資訊](/help/assets/icons/InfoOutline.svg)。

   會顯示下列詳細資料：

   * [!UICONTROL **描述**]：資料摘要的描述。
   * [!UICONTROL **ID**]：資料摘要建立時指派給它的識別碼。
   * [!UICONTROL **建立者**]：建立資料摘要的使用者。
   * [!UICONTROL **帳戶**]：資料摘要傳送資料的目的地雲端帳戶。
   * [!UICONTROL **上次傳送時間**]：資料摘要上次傳送資料的日期和時間。

## 編輯資料摘要

您可以編輯資料摘要的詳細資料、資料結構和傳送設定。 建立資料摘要後，您無法變更資料檢視、摘要型別或開始日期。 若要使用不同的資料檢視、摘要型別或開始日期，[請建立新的資料摘要](create-feed.md)。

此選項適用於除&#x200B;[!UICONTROL **已封存**]&#x200B;之外的所有[狀態](#filter-the-list-of-data-feeds)。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;標籤上，選取您要編輯之資料摘要旁的核取方塊。

   選取多個資料摘要時，此選項無法使用。

1. 選取「[!UICONTROL **編輯**]」。

   顯示編輯頁面，包含下列索引標籤： [!UICONTROL **詳細資料**]、[!UICONTROL **資料結構**]&#x200B;以及&#x200B;[!UICONTROL **傳遞**]。

1. 更新任何可用選項。 如需各個選項的相關資訊，請參閱[建立資料摘要](create-feed.md)中的[建立並設定資料摘要](create-feed.md#create-and-configure-data-feed)。

1. Select [!UICONTROL **下一步**]&#x200B;移至下一個標籤，然後在&#x200B;[!UICONTROL **傳遞**]&#x200B;標籤上選取&#x200B;[!UICONTROL **儲存**]。

<!--
SME CHECK:
- Is the final button on the Delivery tab Save, as when you create a data feed?
- Do changes apply starting with the next job? What happens to jobs that are in progress?
- For a Completed backfill feed, does changing the End date restart the data feed?
- Can you change the start date of a live feed that hasn't started yet?
- Does selecting the data feed name in the Feed name column also open the edit page?
-->

## 複製資料摘要

您可以複製現有的資料摘要。 此選項適用於所有狀態。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;標籤上，選取您要複製的資料摘要旁的核取方塊。

   選取多個資料摘要時，此選項無法使用。

1. 選取「[!UICONTROL **複製**]」。

   會建立資料摘要的重複專案。 新資料摘要的名稱與原始資料摘要的名稱相符，開頭新增&#x200B;_[!UICONTROL 份]_。

1. （選擇性） [編輯新的資料摘要](#edit-a-data-feed)，包括名稱以及您要變更的任何其他設定。

<!--
SME CHECK:
- What is the status of a new duplicate? The test data feed "Copy of test" shows Completed with a Last send date, so duplicates might start sending data right away.
- create-feed.md says that data feeds that use the same data view must have different column definitions. A duplicate has the same columns as the original. Does that rule still apply? If so, add a note here.
- The "Copy of" prefix appears translated in some test data feeds (for example, "Copie de" or "のコピー"). Is the prefix based on the language of the user who duplicates the data feed?
-->

## 停止或暫停資料摘要

您可以停止即時摘要或暫停回填摘要：

* **停止即時摘要：**&#x200B;資料摘要停止傳送資料。 當您[再次啟動](#activate-a-data-feed)資料摘要時，它不會傳送停止時的資料。 若要取得該資料，請為缺少的日期建立回填摘要。

* **暫停回填摘要：**&#x200B;資料摘要停止傳送資料。 當您[再次啟動](#activate-a-data-feed)資料摘要時，它會從中斷的地方繼續。

此選項僅適用於具有[狀態](#filter-the-list-of-data-feeds) （共&#x200B;[!UICONTROL **活動**]&#x200B;或&#x200B;[!UICONTROL **錯誤**]）的資料摘要。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;索引標籤上，選取您要停止或暫停的資料摘要旁的核取方塊。

   選取多個資料摘要時，此選項無法使用。

1. Select [!UICONTROL **停止**] （即時摘要）或&#x200B;[!UICONTROL **暫停**] （回填摘要）。

   資料摘要的狀態變更為&#x200B;[!UICONTROL **已停止**]&#x200B;或&#x200B;[!UICONTROL **已暫停**]。

<!--
SME CHECK:
- Is there a confirmation dialog?
- What happens to a job that's in progress when you stop or pause the data feed? (The PRD mentions jobs stuck in Pending after a feed was stopped.)
-->

## 啟用資料摘要

您可以啟用因錯誤而停止、暫停或停用的資料摘要。 啟用資料摘要會將其狀態變更為&#x200B;[!UICONTROL **作用中**]，且工作會再次排程：

* **已停止即時摘要：**&#x200B;資料摘要會恢復傳送資料，但不會傳送其停止時間的資料。 若要取得該資料，請為缺少的日期建立回填摘要。

* **暫停的回填摘要：**&#x200B;資料摘要會從中斷的地方繼續。

* **含有錯誤的資料摘要：**&#x200B;啟動資料摘要之前，請先尋找並修正工作失敗的原因。 若要檢視哪些工作失敗，[請檢視工作歷史記錄](#view-job-history-for-a-data-feed)。

  <!-- SME CHECK: When you activate a live feed that has a status of Error, does it send the data for the time that it was in Error, or does it skip that time, like a stopped feed? -->

此選項僅適用於具有&#x200B;[!UICONTROL **已停止**]、[!UICONTROL **已暫停**]&#x200B;或&#x200B;[!UICONTROL **錯誤**]&#x200B;的[狀態](#filter-the-list-of-data-feeds)的資料摘要。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;標籤上，選取您要啟用的資料摘要旁的核取方塊。

   選取多個資料摘要時，此選項無法使用。

1. Select [!UICONTROL **啟動**]。

## 檢視資料摘要的工作記錄

每個資料摘要都會建立作業，將資料傳送至您的雲端目的地。 您可以檢視資料摘要的工作，包括其狀態。

此選項適用於所有狀態。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;標籤上，選取您要檢視其工作記錄的資料摘要旁的核取方塊。

   選取多個資料摘要時，此選項無法使用。

1. Select [!UICONTROL **工作歷史記錄**]。

   [!UICONTROL **記錄檔**]&#x200B;索引標籤會顯示資料摘要的工作。 如需&#x200B;[!UICONTROL **記錄檔**]&#x200B;標籤的詳細資訊，請參閱[管理匯出記錄檔](/help/components/exports/manage-export-logs.md)。

<!-- SME CHECK: Does the Logs tab open filtered to the selected data feed (for example, with the Export ID filter filled in)? Is each log one job (one delivery)? -->

## 標籤資料摘要

將標籤套用至資料摘要時，您可以在&#x200B;[!UICONTROL **標籤**]&#x200B;欄中檢視這些標籤。 您也可以在您[建立資料摘要](create-feed.md)時新增標籤。

此選項適用於除&#x200B;[!UICONTROL **已封存**]&#x200B;之外的所有[狀態](#filter-the-list-of-data-feeds)。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;標籤上，選取一或多個要標籤的資料摘要旁的核取方塊。

1. Select [!UICONTROL **編輯標籤**]。

1. 在&#x200B;[!UICONTROL **標籤摘要**]&#x200B;對話方塊中，輸入標簽名稱以建立新標籤，或從下拉式選單中選擇現有標籤。

1. Select [!UICONTROL **套用標籤**]。

<!-- SME CHECK: When you select multiple data feeds, does the dialog show the tags that the data feeds have in common (as it does for full table exports)? Do the new tags replace or add to existing tags? -->

## 封存資料摘要

封存資料摘要時，它會停止傳送資料且無法變更。 您無法復原此動作。 已封存的資料摘要會保留在&#x200B;[!UICONTROL **資料摘要**]&#x200B;索引標籤上，其狀態為&#x200B;[!UICONTROL **已封存**]。 您仍可以[複製](#duplicate-a-data-feed)封存的資料摘要或[檢視其工作歷史記錄](#view-job-history-for-a-data-feed)。

此選項僅適用於具有&#x200B;[!UICONTROL **已停止**]、[!UICONTROL **已暫停**]、[!UICONTROL **錯誤**]&#x200B;或&#x200B;[!UICONTROL **已完成**]&#x200B;的[狀態](#filter-the-list-of-data-feeds)的資料摘要。 若要封存使用中的資料摘要，請先停止[或暫停](#stop-or-pause-a-data-feed)。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;標籤上，選取您要封存之資料摘要旁的核取方塊。

   選取多個資料摘要時，此選項無法使用。

1. Select [!UICONTROL **封存**]，然後在您看到確認訊息時選取&#x200B;[!UICONTROL **封存**]。

<!--
SME CHECK:
- The PRD says that archived data feeds are hidden by default and shown through the filter, but the Data feeds tab currently shows archived data feeds by default. Which is correct?
- Does archiving affect files that were already delivered?
-->

## 在[!UICONTROL 資料摘要]標籤上設定欄

您可以新增或移除欄，以設定要顯示的資訊。

Select欄標題，可依該欄排序資料摘要。 依預設，資料摘要會依上次修改的日期和時間排序。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;標籤上，選取表格上方的&#x200B;**自訂表格**&#x200B;圖示![自訂表格圖示](/help/assets/icons/ColumnSetting.svg)。

1. 在&#x200B;[!UICONTROL **自訂資料表**]&#x200B;對話方塊中，選取您要顯示的資料行。 [!UICONTROL **摘要名稱**]&#x200B;資料行一律會顯示。

   可使用下列欄：

   | 欄 | 說明 |
   | --- | --- |
   | [!UICONTROL **ID**] | 建立資料摘要時指派給資料摘要的ID。 |
   | [!UICONTROL **狀態**] | 資料摘要的狀態。 如需每個狀態的說明，請參閱[篩選資料摘要清單](#filter-the-list-of-data-feeds)中的&#x200B;[!UICONTROL **狀態**]&#x200B;篩選器。 |
   | [!UICONTROL **標記**] | 套用至資料摘要的任何標籤。 如需如何將標籤套用至資料摘要的詳細資訊，請參閱[標籤資料摘要](#tag-a-data-feed)。 |
   | [!UICONTROL **Type**] | 資料摘要型別： [!UICONTROL **回填**]、[!UICONTROL **每日**]&#x200B;或&#x200B;[!UICONTROL **每小時**]。 |
   | [!UICONTROL **帳戶類型**] | 資料摘要傳送資料的目的地雲端帳戶型別。 |
   | [!UICONTROL **帳戶**] | 資料摘要傳送資料的目的地雲端帳戶。 |
   | [!UICONTROL **位置**] | 帳戶上資料摘要傳送資料的位置。 |
   | [!UICONTROL **建立者**] | 建立資料摘要的使用者。 |
   | [!UICONTROL **建立日期**] | 資料摘要的建立日期和時間。 |
   | [!UICONTROL **上次修改日期**] | 上次修改資料摘要的日期和時間。 資料摘要預設會依此欄排序。 |
   | [!UICONTROL **上次傳送日期**] | 資料摘要上次傳送資料的日期和時間。 |
   | [!UICONTROL **開始日期**] | 資料摘要開始的日期。 |
   | [!UICONTROL **結束/到期日**] | 回填摘要的結束日期，或即時摘要的到期日。 |

   {style="table-layout:auto"}

   預設會顯示下列資料行： [!UICONTROL **狀態**]、[!UICONTROL **標籤**]、[!UICONTROL **型別**]、[!UICONTROL **帳戶型別**]、[!UICONTROL **上次修改時間**]&#x200B;以及&#x200B;[!UICONTROL **上次傳送日期**]。

1. 選取&#x200B;[!UICONTROL **「套用」**]。

## 從匯出頁面建立資料摘要

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **資料摘要**]&#x200B;索引標籤上，選取&#x200B;[!UICONTROL **建立**]。

1. 填妥可用欄位，以建立您的資料摘要。 如需每個欄位的相關資訊，請參閱[建立資料摘要](create-feed.md)。
