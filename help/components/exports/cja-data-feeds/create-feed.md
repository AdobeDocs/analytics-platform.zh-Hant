---
title: 建立資料摘要
description: 了解如何建立資料摘要，以及需提供給 Adobe 的檔案資訊。
hide: true
feature: Components
autotag-review: '2026-05-19T08:45:44.870Z'
TQID: 'https://experienceleague.adobe.com/QgBD7vCkw4YA568XOLlwTnw8eZVZybXr3DFbM1ZKYDw'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '4403'
ht-degree: 14%
---
# 建立資料摘要

{{release-limited-testing}}

建立資料摘要時，您需要向 Adobe 提供：

* 關於原始資料檔案傳送目標的相關資訊

* 您要在每個檔案中包含的資料

* 傳送資料的頻率（包括擷取延遲抵達事件的處理延遲）

在建立資料摘要之前，務必先對資料摘要有基本的了解，並確認您已滿足所有先決條件。 如需詳細資訊，請參閱[資料摘要概觀](data-feed-overview.md)。

>[!VIDEO](https://video.tv.adobe.com/v/3510461/?captions=chi_hant&quality=12&learn=on)

## 建立並設定資料摘要 {#create-and-configure-data-feed}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_export_file"
>title="manifest"
>abstract="選擇是否在每次傳送資料摘要時包含資訊清單檔案。 資訊清單檔案包含資料摘要中所包含之每個檔案的相關資訊。 在以單一封裝傳送資料摘要的資料時，您也可以選擇包含完成檔案，但建議包含資訊清單檔案。 "

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_notify"
>title="通知問題、完成時間和到期時間"
>abstract="指定一個或多個電子郵件地址，在資料摘要完成、即將到期或遇到問題時，應向這些地址傳送通知。 請使用逗號分隔多個電子郵件地址。"

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_frequency_granularity"
>title="頻率"
>abstract="**傳遞頻率** (即時摘要)：資料摘要的傳遞頻率。 每小時傳遞包含一個小時的資料；每日傳遞包含一天的資料。<p>每次傳送也會回顧滾動的 30 天處理期間，以限定區段、計算工作階段及保留維度值。 處理期間和處理延遲都會影響要包含哪些事件。"

<!-- markdownlint-enable MD034 -->

1. 使用您的 Adobe ID 認證登入 [experiencecloud.adobe.com](https://experiencecloud.adobe.com)。

1. 在介面右上方選取 [!UICONTROL **Customer Journey Analytics**] (透過應用程式切換器![應用程式](/help/assets/icons/Apps.svg))。

1. 在頂端導覽列中，前往&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. Select [!UICONTROL **資料摘要**]&#x200B;索引標籤。

1. Select [!UICONTROL **在熒幕右上角建立**]。

   或者，如果先前未建立任何資料摘要，請選取空白表格中的&#x200B;[!UICONTROL **建立資料摘要**]。

   會顯示包含以下索引標籤的頁面： [!UICONTROL **詳細資料**]、[!UICONTROL **資料結構**]&#x200B;和&#x200B;[!UICONTROL **傳遞**]。

   ![新資料摘要頁面](assets/data-feed-new.png)

1. 在&#x200B;[!UICONTROL **詳細資料**]&#x200B;標籤上，完成下列欄位：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **名稱**] | 資料摘要的名稱 名稱在選取的資料檢視中必須是唯一的，而且長度最多可為255個字元。<!--[Learn more](/help/export/analytics-data-feed/df-faq.md#must-feed-names-be-unique)--> |
   | [!UICONTROL **標記**] | 將任何標籤套用到資料摘要以方便分類。 您也可以稍後新增標籤，如[標籤資料摘要](/help/components/exports/cja-data-feeds/df-manage-feeds.md#tag-a-data-feed)中所述。 |
   | [!UICONTROL **說明**] | 指定資料摘要的說明（最多500個字元）。 當您[檢視資料摘要詳細資料](/help/components/exports/cja-data-feeds/df-manage-feeds.md#view-data-feed-details)或[編輯資料摘要](/help/components/exports/cja-data-feeds/df-manage-feeds.md#edit-a-data-feed)時，您新增的說明會顯示。 |
   | [!UICONTROL **資料檢視**] | Select包含您要匯出之資料的資料檢視。<p>選取資料檢視時，請考量下列事項：</p> <ul><li>如果相同資料檢視建立了多個資料摘要，則每個資料摘要都必須有不同的欄定義。</li><li>可用欄的清單取決於所選資料檢視所屬的登入公司。 如果您變更資料檢視，可用欄的清單可能會變更。 </li></ul> |

1. 選取&#x200B;[!UICONTROL **「下一步」**]。

1. 在&#x200B;[!UICONTROL **資料結構**]&#x200B;索引標籤上，確定在&#x200B;**[!UICONTROL 資料檢視]**&#x200B;欄位中選取了正確的資料檢視。

   <!--add screenshot-->

1. 在&#x200B;[!UICONTROL **區段**]&#x200B;下拉式功能表中，搜尋並選取任何區段以篩選摘要中包含的資料。

   套用多個區段時，它們會與AND運運算元連結。 若要使用OR運運算元聯結區段，您必須先在區段產生器中建立新區段，然後將新區段套用至資料摘要。

   您在此處套用的區段，是可能已在資料檢視中套用的任何區段以外的區段。

1. （選擇性）在左側邊欄中，使用&#x200B;**搜尋**&#x200B;欄位來找出特定元件。 或者，選取&#x200B;**排序**&#x200B;圖示![排序元件圖示](/help/assets/icons/SortOrderDown.svg)以套用下列任何排序選項：

   | 選項 | 函數 |
   | --------- | ---------- |
   | [!UICONTROL **建議**] | 以建議置於清單頂端的元件來對元件進行排序。 您或貴組織中其他人近期最頻繁使用的元件會顯示在清單的較高位置。 |
   | [!UICONTROL **字母順序**] | 依字母順序對元件進行排序。 |
   | [!UICONTROL **分類**] | 排序元件類似&#x200B;[!UICONTROL **建議**]，只是元件會單獨分組，而非混合在一起。 |

1. 將元件新增至資料摘要設定。 左側欄僅顯示對資料摘要有效的元件。

   * **拖放**：將元件從左側邊欄拖曳至畫布。 按住&#x200B;**[!UICONTROL Shift]**，或按住&#x200B;**[!UICONTROL Command]** (macOS)或&#x200B;**[!UICONTROL Ctrl]** (Windows)，一次選取和拖曳多個元件。
   * **加號按鈕**： Select左側邊欄中任何元件旁的加號![新增](/help/assets/icons/Add.svg)圖示，可將其新增至畫布。
   * **[!UICONTROL 全部顯示]**： Select **[!UICONTROL 全部顯示]**&#x200B;在元件清單底部，開啟顯示所有可用元件的對話方塊。 Select勾選您要新增的每個元件旁的核取方塊，然後選取「**[!UICONTROL 新增選取的專案]**」。 當搜尋字詞或篩選器標籤在左側邊欄中作用中時，也會出現「**[!UICONTROL 新增全部]**」按鈕，讓您一次新增所有篩選結果。

   新增欄位時，請考量下列事項：

   * 某些元件為必要、不支援的元件，或資料摘要中有限制。 如需詳細資訊，請參閱資料摘要[&#128279;](/help/components/exports/cja-data-feeds/df-components.md)中的元件可用性。

   * 當您新增屬於XDM陣列欄位（例如，Adobe Journey Optimizer主張欄位）或對應欄位的元件時，對話方塊會提示您從相同子事件新增任何其他元件。 在資料摘要輸出中，所有這些元件都會顯示在單一欄中。 如需詳細資訊，請參閱資料摘要中的[子事件元件](/help/components/exports/cja-data-feeds/df-sub-event.md)

1. （選用）拖曳畫布上的元件以重新排序元件。 您定義的順序會保留為匯出的資料摘要檔案中的欄順序。

1. （選用）拖曳欄框線，調整畫布上的欄大小。

   欄寬會儲存在Cookie中，並在您下次在相同瀏覽器上返回此資料摘要時保留。

1. （選用）變更元件的輸出ID。 輸出ID是資料摘要輸出中的欄名稱。

   依預設，輸出ID是snake_case中的元件ID。 變更輸出ID只會影響此資料摘要。 它不會變更資料檢視中的元件ID。 在結構描述預覽中，`id`值是輸出識別碼。

   輸出ID必須：

   * 在資料摘要中不得重複。
   * 僅包含字母、數字和底線(`_`)。 不允許使用空格、句號(`.`)、連字型大小(`-`)、正斜線(`/`)和其他特殊字元。
   * 以字母或底線開頭。
   * 不可超過255個字元。

   輸出ID不能以`_cja`開頭，這是保留給Adobe使用的。

   您可以一次變更一個輸出ID或大量變更輸出ID：

   +++ 變更單一元件的輸出ID

   1. 將滑鼠懸停在畫布上的元件上，然後選取資訊圖示![資訊](/help/assets/icons/InfoOutline.svg)。

   1. Select在ID旁邊編輯圖示![編輯](/help/assets/icons/Edit.svg)，然後指定新的輸出ID。

      <!--add screenshot-->

   +++

   +++ 若要一次變更多個輸出ID

   1. 在&#x200B;**[!UICONTROL 結構描述預覽]**&#x200B;面板下方，選取&#x200B;**[!UICONTROL 大量編輯輸出ID]**。

   1. Select **[!UICONTROL 複製]**，然後將JSON貼到文字編輯器或其他工具中。

   1. 更新`id`值（輸出ID）。 您無法變更元件名稱(`name`)或型別（`type`和`dataType`）。

   1. 將編輯的JSON貼回對話方塊，取代現有的JSON，然後選取&#x200B;**[!UICONTROL 驗證]**。

   1. 檢閱變更的ID數、未變更的ID數和錯誤。 如果發生錯誤，請選取&#x200B;**[!UICONTROL 上一步]**&#x200B;加以修正。

   1. Select **[!UICONTROL 套用變更]**。

   <!--SME CHECK: How are JSON entries matched to components (order or name)? What happens if entries are reordered, removed, or added? Where are error details shown?-->

   +++

1. （選擇性）在繼續之前，請使用頁面右側的&#x200B;**[!UICONTROL 摘要摘要]**&#x200B;和&#x200B;**[!UICONTROL 結構描述預覽]**&#x200B;面板來檢閱您的資料結構：

   * **[!UICONTROL 摘要摘要]**&#x200B;會顯示您所新增的元件、欄、維度和量度總計即時計數。
   * **[!UICONTROL 結構描述預覽]**&#x200B;會顯示資料摘要結構描述的JSON表示法，此結構描述會隨著您新增或重新排序元件而更新。
   * **[!UICONTROL 範例列]**&#x200B;按鈕會開啟顯示範例輸出列的對話方塊，以便您驗證結構看起來是否正確。 此對話方塊只會顯示範例資料，不會反映您的實際資料。

   <!--add screenshot-->

1. 在&#x200B;[!UICONTROL **傳遞**]&#x200B;索引標籤的&#x200B;[!UICONTROL **排程**]&#x200B;區段中，選擇要建立的摘要型別（即時或回填），然後指定頻率、處理延遲和其他設定選項：

   <!--add screenshot-->

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **摘要型別**] | Select您要建立的摘要型別：<ul><li>[!UICONTROL **即時摘要**]：根據您的頻率視窗，每小時匯出目前和未來的資料，或每天匯出每日摘要。</li><li>[!UICONTROL **回填摘要**]：匯出歷史資料。 使用回填摘要時，歷史資料會分成多個區塊，每個區塊會包含一整天的資料，從資料檢視時區的午夜到午夜。 資料會依日分組，不會每天傳送一次。 系統會儘快提供回填資料。</p></li></ul> |
   | [!UICONTROL **開始日期**] | 資料摘要開始的日期。 對於即時摘要，這必須是今天或未來的日期。 對於回填摘要，這必須是資料檢視資料保留期間內的過去日期。 開始日期取決於資料檢視的時區。 |
   | [!UICONTROL **到期日**] <br/>僅供即時摘要使用 | 資料摘要到期且不再執行的日期。 日期取決於資料檢視的時區。 |
   | [!UICONTROL **結束日期**]<br/>&#x200B;僅供回填摘要使用 | 資料摘要結束的日期。 結束日期不能為未來日期。 日期取決於資料檢視的時區。 |
   | [!UICONTROL **頻率**]<br/>&#x200B;僅適用於即時摘要 | Select資料摘要的傳送頻率。 時間戳記屬於頻率視窗的事件會包含在資料摘要傳送中。 <p>Select中加入1小時資料或1天資料。</p><ul><li>**每日**：摘要包含一整天的資料，從資料檢視時區的午夜到午夜。</li><li>**小時**：摘要包含一個小時的資料量。</li></ul> <p>每個傳送也會使用滾動式30天處理期間（前導並包括頻率期間），來限定區段、計算工作階段及保留維度值。 處理期間和&#x200B;[!UICONTROL **處理延遲**]&#x200B;設定都會影響包含哪些事件。 如需詳細資訊，請參閱[瞭解處理期間](#data-feed-processing-window)和[瞭解處理延遲](#data-feed-processing-delay)。</p> |
   | [!UICONTROL **處理延遲**] | Customer Journey Analytics 在處理資料摘要檔案前的等待時間。 在處理延遲期間延遲送達的任何事件，都會納入資料摘要。 <p>選擇夠長的延遲，讓連線中最慢的資料完成處理。 如果延遲時間太短，仍在處理中的資料就不會納入資料摘要檔案。</p><p>處理延遲下限為2小時。 預設值取決於您的連線是否包含Analytics來源聯結器資料集，以及拼接是否已啟用。 有些型別的資料需要較長的延遲。 您選擇的延遲取決於連線中的資料型別，例如串流、批次、拼接、查詢或設定檔資料。</p><p>在設定此選項之前，請參閱以下章節中說明的詳細資訊和範例，[瞭解處理延遲](#data-feed-processing-delay)。</p> |
   | [!UICONTROL **壓縮格式**] | Select為傳送到雲端目的地的Parquet輸出檔案提供的壓縮格式。 從下列格式中選擇：<ul><li>[!UICONTROL **快取**]：檔案大小適中，可快速壓縮與解壓縮。 受到現代化資料平台（例如BigQuery、Snowflake和Apache Spark）的廣泛支援。</li><li>[!UICONTROL **GZip**]：廣泛相容，包括本機不支援Snappy的工具。 如果您的下游管道需要廣泛認可的壓縮標準，則建議使用。</li><li>[!UICONTROL **Z標準(Zstd)**]：快速解壓縮的高壓縮效率。 如果優先考慮檔案大小最小化，且您的工具支援Zstd，則適合使用。</li></ul><p>所有格式都會壓縮每個Parquet檔案中的資料，一次壓縮一欄，因此您的資料倉儲仍可讀取查詢所需的欄。</p><p>如需有關Parquet的優點以及如何在傳送檔案後查詢或載入檔案的資訊，請參閱[在資料摘要中使用Parquet檔案](/help/components/exports/cja-data-feeds/df-parquet.md)。</p> |

1. 在&#x200B;[!UICONTROL **傳遞**]&#x200B;標籤的&#x200B;[!UICONTROL **目的地**]&#x200B;區段中，設定您要傳送資料的目的地。

   >[!NOTE]
   >
   >設定報告目標時，請考慮以下事項：
   >
   ><!--* Adobe recommends using a cloud account for your report destination. [Legacy FTP and SFTP accounts](/help/components/locations/configure-import-accounts.md) are available, but are not recommended.-->
   >* 您先前設定的任何雲端帳戶都可用於資料摘要。 您可以從「位置」管理員的[元件>匯出>位置帳戶](/help/components/exports/cloud-export-accounts.md)中設定雲端帳戶。
   >
   >* 雲端帳戶與您的Customer Journey Analytics使用者帳戶相關聯。 其他使用者無法使用或檢視您設定的雲端帳戶，除非您提供這些帳戶給組織中的所有使用者。
   >
   >* 您可以在[元件>匯出>位置](/help/components/exports/cloud-export-locations.md)中，編輯從「位置」管理員建立的任何位置。

   填入下列欄位：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **檢視所有使用者的目的地**] | 如果您是系統管理員，則可以啟用此選項以檢視組織中所有使用者建立的目的地。 停用此選項時，只會顯示您建立的目的地。 |
   | [!UICONTROL **帳戶**] | 進行下列一項：<ul><li>**在**&#x200B;[!UICONTROL &#x200B;帳戶&#x200B;]&#x200B;**欄位旁的下拉式功能表中，使用現有的帳戶：** Select。 或者，開始輸入帳戶名稱，然後從下拉式選單中選取。 <p>只有在您已設定帳戶，或帳戶與您所屬的某個組織共用時，您才可使用帳戶。</p></li><li>**建立新帳戶：** Select **[!UICONTROL 在**&#x200B;[!UICONTROL &#x200B;帳戶&#x200B;]&#x200B;**下拉式功能表中新增帳戶]**。 如需有關如何設定帳戶的資訊，請參閱[設定雲端匯出帳戶](/help/components/exports/cloud-export-accounts.md)。</li></ul> |
   | [!UICONTROL **位置**] | 進行下列一項：<ul><li>**使用現有位置：** Select **[!UICONTROL 位置]**&#x200B;欄位旁的下拉式功能表。 或者，開始輸入位置名稱，然後從下拉式選單中選取它。</li><li>**建立新位置：** Select **[!UICONTROL 在**&#x200B;[!UICONTROL &#x200B;位置&#x200B;]&#x200B;**下拉式功能表中新增位置]**。 如需有關如何設定位置的資訊，請參閱[設定雲端匯出位置](/help/components/exports/cloud-export-locations.md)。</li></ul> |
   | [!UICONTROL **覆寫預設路徑或檔案名稱**] | 啟用此選項以覆寫針對所選位置設定的預設路徑或檔案名稱。 覆寫只會套用至此資料摘要，並決定資料摘要檔案的傳送位置。<p>啟用此選項時，會顯示&#x200B;[!UICONTROL **路徑或檔案名稱**]&#x200B;欄位。</p> |
   | [!UICONTROL **路徑或檔案名稱**]<br/>&#x200B;只有啟用&#x200B;[!UICONTROL **覆寫預設路徑或檔案名稱**]&#x200B;時才能使用 | 指定路徑或檔案名稱 (或兩者)，以決定在所選位置內傳送檔案的位置。 若要將檔案儲存至位置的最上層資料夾，請指定`/`。<p>對於即時摘要，您可以使用下列任何變數來使路徑或檔案名稱動態：</p><ul><li>**{yyyy}**： 4位數的日曆年度（區分大小寫）</li><li>**{yy}**：2位數的日曆年度（區分大小寫）</li><li>**{MM}**：2位數的月份（區分大小寫）</li><li>**{dd}**：2位數日（區分大小寫）</li><li>**{HH}**： 2位數小時（區分大小寫）</li><li>**{mm}**： 2位數的分鐘數（區分大小寫）</li><li>**{ss}**： 2位數秒數（區分大小寫）</li><li>**{fff}**： 3位數nanoseconds （區分大小寫）</li><li>**{instance_id}**：要求（執行個體） UUID</li><li>**{export_id}**：匯出（排程） UUID</li><li>**{idx}**：索引從0開始（每個檔案都增加）</li><li>**{total}**：整個傳輸工作的檔案總數</li><li>**{completion_millis}**：傳輸時間（毫秒）</li></ul><p>例如，若您指定`${yyyy}/${MM}/${dd}/my-feed-${instance_id}-${idx}`，2027年1月15日傳遞的即時摘要將具有下列檔案路徑和名稱： `[prefix_folder_name]/2027/01/15/my-feed-[UUID]-1.parquet`</p> |
   | [!UICONTROL **完成時和到期時通知問題**] | 指定一個或多個電子郵件地址，在資料摘要完成、即將到期或遇到問題時，應向這些地址傳送通知。 請使用逗號分隔多個電子郵件地址。 |
   | [!UICONTROL **啟用資訊清單**] | 選擇是否在每次傳送資料摘要時包含資訊清單檔案。 資訊清單檔案包含資料摘要中所包含每個檔案的資訊。 |

1. 選取&#x200B;**[!UICONTROL 「儲存」]**。

   資料摘要已新增至[!UICONTROL 匯出]頁面的[!UICONTROL 資料摘要]標籤。 如需如何編輯、停止、暫停、啟動、標籤和封存資料摘要，以及檢視其工作歷程記錄的資訊，請參閱[管理資料摘要](/help/components/exports/cja-data-feeds/df-manage-feeds.md)。

## 瞭解處理時段 {#data-feed-processing-window}

**處理期間**&#x200B;是往前推及包含所選頻率期間（小時或天）的30天滾動期間。 Customer Journey Analytics會使用處理視窗中的資料來處理每個資料摘要傳送。 處理期間一律為30天，且無法變更。

頻率視窗會決定傳遞中包含哪些事件。 處理視窗會提供正確分類這些事件所需的歷史內容，例如這些事件符合哪些區段、它們屬於哪個工作階段，以及哪些維度值會持續存在。

處理視窗與頻率視窗的功能與Analysis Workspace報表視窗類似。 不過，有[主要差異](/help/components/exports/cja-data-feeds/df-comparison-workspace.md#processing-window)。 這些差異可能會導致Workspace報表與資料摘要傳送之間的資料差異。

在處理視窗中處理資料時，會分別考慮區段資格、工作階段計算、維度持續性以及衍生欄位轉換：

### 細分資格篩選

將區段套用至您的資料摘要定義時，處理視窗中的資料會決定哪些事件、工作階段或人員符合該區段的資格。 區段的容器設定會決定範圍。 (可能的容器包括：「人員」、「工作階段」或「事件」。 B2B包括下列額外的容器：全域帳戶、帳戶、商機、購買群組。)

>[!BEGINSHADEBOX]

**範例：**

假設您要建立資料摘要，以瞭解屬於特定行銷活動（行銷活動B）之使用者行為。

若要完成此操作，請將區段套用至促銷活動B _中名為_&#x200B;使用者的資料摘要，以表示資料摘要中只應包含繫結至此區段中使用者的事件。

在此情況下，使用者必須同時符合&#x200B;**兩者**&#x200B;以下條件，才能納入資料摘要中：

* 使用者的事件時間戳記在資料摘要頻率視窗（資料摘要的指定小時或日期）內。
* 使用者可在處理期間&#x200B;**內符合促銷活動B _區段**&#x200B;的資格。_

  例如，符合&#x200B;**9天前區段資格的使用者包含在資料摘要中**。 上次在&#x200B;**前符合資格的使用者不包括在內**，因為該事件在30天處理期間之外。

>[!ENDSHADEBOX]

### 工作階段計算

工作階段邊界是使用處理視窗中的所有事件計算，而不只是頻率視窗中的事件。 在頻率視窗之前啟動的工作階段仍會被識別為相同的工作階段。

工作階段ID是以您的資料檢視中的人員、工作階段開始時間和工作階段設定為基礎。 工作階段可跨傳遞保留相同的工作階段ID，因此您可以從跨越每小時或每日傳遞的工作階段加入事件。

在資料摘要中使用工作階段時，請考量下列事項：

* 如果工作階段在處理期間之前啟動，則無法使用其先前的事件，因此工作階段值可以與Analysis Workspace不同。 如需詳細資訊，請參閱[瞭解資料摘要和Analysis Workspace之間的資料差異](/help/components/exports/cja-data-feeds/df-comparison-workspace.md)。
* 變更資料檢視中的工作階段設定會變更工作階段ID。 在後續的傳遞中，工作階段ID將不會符合在先前傳遞中的工作階段ID。

### Dimension持續性

當您在維度上設定持續性時，您也會設定一個有效期，以決定維度專案在其設定的事件之後持續多長時間。

處理視窗會限制每個到期設定的持續性。 除了具有&#x200B;[!UICONTROL **自訂時間**]&#x200B;過期時間外，不會考慮在處理期間之前設定的值：

* [!UICONTROL **工作階段**]：值會持續存在到工作階段結束為止。 如果在處理期間之前啟動工作階段，則不會考慮在處理期間之前設定的值。
* [!UICONTROL **人員報告期間**]： 30天處理期間會作為到期日使用。 只有在處理視窗中設定的值才會保留。
* [!UICONTROL **自訂時間**]：維度上設定的自訂時間值會持續存在。 如果自訂時間超過30天處理期間，資料摘要會在處理期間開始前回溯（在B2B edition中最多為90天或13個月），這樣在處理期間前設定的維度值就可以儲存至傳送中的事件。

  <!--FOLLOW-UP: Remove this note when the persistence back-end change (AN-495620) ships. Also remove the matching sentence in df-comparison-workspace.md (Dimension persistence bullet).-->

  >[!NOTE]
  >
  >目前，「自訂時間有效期」限製為30天處理期間。 如果自訂時間超過30天，則會改用處理期間作為有效期，並且不會考慮在處理期間之前設定的值。 即將支援超出處理期間的自訂時間。

* [!UICONTROL **量度**]：值會持續存在，直到選取的量度發生為止。 處理期間之前設定的值不會列入考量。

如需有關在資料檢視中設定維度的持續性的詳細資訊，請參閱[持續性元件設定](/help/data-views/component-settings/persistence.md)。 如需資料摘要中的持續性與Analysis Workspace有何差異的相關資訊，請參閱[瞭解資料摘要與Analysis Workspace之間的資料差異](/help/components/exports/cja-data-feeds/df-comparison-workspace.md#processing-window)。

>[!BEGINSHADEBOX]

**範例：**

假設您想要在您的資料摘要中，知道使用者在造訪您的網站前最初看到了哪些行銷活動。

若要完成此操作，請在「促銷活動」維度上設定持續性，將「原始」作為配置模式，[!UICONTROL **人員報告期間**]&#x200B;作為有效期。

在此情況下，只有當使用者同時符合&#x200B;**兩個**&#x200B;的下列條件時，原始行銷活動才會顯示在資料摘要輸出中：

* 使用者的事件時間戳記在資料摘要頻率視窗（資料摘要的指定小時或日期）內。

* 在處理期間&#x200B;**內，使用者有時符合原始行銷活動**&#x200B;的資格。

  如果使用者在9天前符合原始行銷活動的資格，則資料摘要中會包含&#x200B;**原始行銷活動。**&#x200B;若使用者在45天前符合資格，則不會包含原始行銷活動&#x200B;**&#x200B;**，因為它在30天處理期間之外。

>[!ENDSHADEBOX]

### 衍生欄位轉換

任何參照容器的衍生欄位函式都會使用資料摘要匯出中的處理視窗。 衍生欄位中有哪些日期功能？<!--Not sure how this applies.-->

## 了解處理延遲 {#data-feed-processing-delay}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_processing_delay"
>title="處理延遲"
>abstract="系統在處理資料摘要檔案之前所等待的時間量。 任何在延遲期間抵達的遲到事件都會包含在摘要中。<p>處理延遲最短為 2 小時，但部分類型的資料需要更長的時間。 請選擇足夠長的延遲時間，以等待連線中最慢抵達的資料。 如果處理延遲時間太短，部分資料可能不會包含在摘要中。</p>"

<!-- markdownlint-enable MD034 -->

### 處理延遲的運作方式

處理延遲是Customer Journey Analytics在處理資料摘要檔案之前等待的時間量。 在處理延遲期間延遲送達的任何事件，都會納入資料摘要。

由於各種原因，需要處理延遲，例如為了說明管道延遲、讓行動實施有機會讓離線裝置上線並傳送資料，或在管理先前處理的檔案時容納組織的伺服器端程式。

最低處理延遲為 2 小時，但部分類型的資料需要更長的延遲時間。

>[!BEGINSHADEBOX]

**範例：**

假設每小時的資料摘要包含從中午1:00到下午2:00的資料，且處理延遲為2小時。 該資料摘要檔案的處理於下午4:00開始，並包含處理開始前抵達的任何資料。

>[!ENDSHADEBOX]

### 根據您的資料選擇處理延遲

不同型別的資料需要經過不同的時間，才能在Customer Journey Analytics中使用。 資料會經過兩個處理階段，每個階段的時間會增加總和。

選擇足夠長的處理延遲，讓連線中最慢的資料完成兩個階段。 如果延遲時間太短，仍在處理中的資料就不會納入資料摘要檔案。

當您建立資料摘要時，處理延遲會根據連線中的資料集預設為建議值。 基本延遲為2小時。 加入Analytics來源聯結器資料集將新增2小時，且為任何資料集啟用拼接功能將新增4小時：

| 您連線中的資料集 | 預設處理延遲 |
|---|---|
| 至少一個Analytics來源聯結器資料集和至少一個拼接資料集 | 8 小時 |
| 至少一個拼接資料集，沒有Analytics來源聯結器資料集 | 6 小時 |
| 至少有一個Analytics來源聯結器資料集，沒有拼接的資料集 | 4 小時 |
| 沒有拼接資料集，也沒有Analytics來源聯結器資料集 | 2 小時 |

您可以選擇更短的延遲，最少2小時，但會出現警告，因為某些資料可能未包含在資料摘要中。

#### 階段1：資料到達Experience Platform資料湖

抵達時間會依您收集的資料型別而有所不同。 選擇符合您要收集之資料型別的延遲。

* **來自Edge Network或串流擷取的事件資料集**：資料通常會在60分鐘內到達資料湖（請參閱[延遲](/help/technotes/guardrails.md#latencies)）。

* **Analytics來源聯結器資料集**：資料通常會在2.25小時內到達資料湖（請參閱[延遲](/help/technotes/guardrails.md#latencies)）。

* **來自其他來源聯結器的資料集**：延遲因來源聯結器和批次傳送時間而異。 Experience Platform中的上游處理（例如「資料準備」）可以新增更多時間。

* **查詢資料集**：資料到達資料湖的時間取決於資料的上傳頻率。 查詢資料通常會以資料庫完整副本的形式上傳，其中只有一小部分的記錄有所變更。 以較小的批次上傳查閱資料，以縮短處理時間。

  小型上傳通常會在最小延遲內處理。

  大型上傳（例如，每週上傳數百萬筆記錄）的處理優先順序較低，而且可能需要3至4小時的時間。 在大量上傳的情況下，事件資料不會延遲，但查閱值可能不會反映最新的更新。

* **設定檔資料集**：資料到達資料湖的時間取決於資料的上傳頻率。 設定檔資料通常會以大型批次擷取，例如完整設定檔表格的每日快照。 以較小的批次上傳設定檔資料，以縮短處理時間。

  小型上傳通常會在最小延遲內處理。

  大型上傳（例如，每週上傳數百萬筆記錄）的處理優先順序較低，而且可能需要3至4小時的時間。 在大量上傳的情況下，事件資料不會延遲，但設定檔值可能不會反映最新的更新。

#### 階段2：從資料湖擷取資料至Customer Journey Analytics

資料擷取時間會因資料集是否已啟用銜接而異。

* **非拼接資料集**：這最多可能需要90分鐘（請參閱[延遲](/help/technotes/guardrails.md#latencies)）。

* **拼接資料集**：在非拼接資料集所需的90分鐘基礎上，拼接最多可新增4小時（請參閱[延遲](/help/technotes/guardrails.md#latencies)）。 拼接重播更新的資料通常不包含在已處理的資料摘要檔案中。

>[!BEGINSHADEBOX]

**範例：**

如果您的連線包含多種型別的資料，請選擇可容納最慢資料的延遲。 在以下範例中，大約為8小時。

拼接最多可新增4小時以擷取至Customer Journey Analytics。 若要解決此問題，針對需要拼接的資料，請將處理延遲增加 4 小時。

| 資料來源 | 階段1：抵達資料湖 | 階段2：擷取至Customer Journey Analytics | 總計 |
| --- | --- | --- | --- |
| Edge Network或串流擷取 | 60分鐘 | 90分鐘 <p>不彙整</p> | 2.5小時 |
| Analytics 來源連接器 | 2.25小時 | 90分鐘+ 4小時的彙整時間 <p>使用拼接</p> | 7.75小時 |

>[!ENDSHADEBOX]


