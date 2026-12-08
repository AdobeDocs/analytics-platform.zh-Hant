---
description: 設定可傳送Customer Journey Analytics資料的雲端匯出位置
keywords: Analysis Workspace
title: 設定雲端匯出位置
feature: Components
exl-id: 93f1cca0-95da-41a0-a4f9-5ab620a5b9da
role: User, Admin
TQID: https://experienceleague.adobe.com/7Ajjn92O63TWPEgA5ddJZ7aOgm22T8C00lLZ-UcRFt4
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: bccb25182630e18943a52ceca621cdfd6696b819
workflow-type: tm+mt
source-wordcount: '3601'
ht-degree: 21%
---
# 設定雲端匯出位置 {#configure-cloud-export-locations}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-export-prefix"
>title="前置詞"
>abstract="容器內您希望放置資料的根資料夾。 指定靜態資料夾名稱，然後在名稱後面加上斜線，建立資料夾。 例如， `folder_name/`"

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-export-file-name"
>title="路徑或檔案名稱"
>abstract="指定路徑或檔案名稱 (或兩者)，以決定在所選位置內傳送檔案的位置。 若要將檔案儲存到位置的最上層資料夾，請指定 `/`。<br/>您可以使用變數來動態設定路徑或檔案名稱。 <br/>例如，如果您指定 `${yyyy}/${MM}/${dd}/my-report-${instance_id}-${idx}`，則於 2027 年 1 月 15 日傳送到此位置的匯出將具有以下檔案路徑和名稱：`[prefix_folder_name]/2027/01/15/my-report-[UUID]-1.csv`<br/>請選取下方連結，以取得可用變數清單。"

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja-export-file-name-override"
>title="覆寫預設路徑或檔案名稱"
>abstract="啟用此選項以覆寫為此位置所設定的預設路徑或檔案名稱。 覆寫只會套用至此資料摘要，並決定資料摘要檔案的傳送位置。"

<!-- markdownlint-enable MD034 -->

在您可以將Customer Journey Analytics報表匯出至雲端目的地（從[Analysis Workspace](/help/analysis-workspace/export/export-cloud.md)或從[Report Builder](/help/report-builder/report-builder-export.md)）之前，您需要新增並設定資料所要傳送的位置。 此程式包含：

1. 新增及設定帳戶（例如Amazon S3、Google Cloud Platform等），如[設定雲端匯出帳戶](/help/components/exports/cloud-export-accounts.md)中所述

1. 如本文所述，新增並設定該帳戶內的位置（例如帳戶內的資料夾）。

如需有關如何管理現有位置（包括檢視、編輯和刪除位置）的資訊，請參閱[管理雲端匯出位置和帳戶](/help/components/exports/manage-export-locations.md)。

## 開始建立雲端匯出位置

1. 您必須先新增帳戶，才能新增位置。 如果您尚未新增帳戶，請依照[設定雲端匯出帳戶](/help/components/exports/cloud-export-accounts.md)中的說明新增帳戶。

1. 在Customer Journey Analytics中，選取&#x200B;[!UICONTROL **元件**] > [!UICONTROL **匯出**]。

1. 在&#x200B;[!UICONTROL **位置**]&#x200B;索引標籤Select，然後選取&#x200B;[!UICONTROL **新增位置**]。

   ![已選取[位置]索引標籤的[匯出]視窗，醒目提示[新增位置]按鈕](assets/location-add.png)

   或

   在&#x200B;[!UICONTROL **位置帳戶**]&#x200B;索引標籤上Select，選取要新增位置的現有帳戶上的3點圖示，然後選取&#x200B;[!UICONTROL **新增位置**]。

   ![GCP帳戶和省略符號下拉式功能表，顯示選取的新增位置](assets/add-location-existing-account.png)

   「位置」對話方塊隨即顯示。

1. 註明下列資訊：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **名稱**] | 位置的名稱。 |
   | [!UICONTROL **說明**] | 提供位置的簡短說明，以協助將其與帳戶上的其他位置區分開來。 |
   | [!UICONTROL **讓位置可供您組織中的所有使用者使用**] | 啟用此選項可允許組織中的其他使用者使用該位置。 <p>共用位置時，請考量下列事項：</p><ul><li>您無法取消共用您共用的位置。</li><li>共用位置只能由位置擁有者編輯。</li><li>只有在與位置關聯的帳戶也共用時，才能共用位置。</li></ul> |
   | [!UICONTROL **位置帳戶**] | 您要建立位置的帳戶Select 。 如需有關如何建立帳戶的資訊，請參閱[設定雲端匯出帳戶](/help/components/exports/cloud-export-accounts.md)。 |

1. 在「[!UICONTROL **位置屬性**]」部分，指明您位置帳戶特定的帳戶類型資訊。

   繼續下列對應您在&#x200B;[!UICONTROL **位置帳戶**]&#x200B;欄位中選取的帳戶型別的區段。

   * [AEP 資料登陸區域](#aep-data-landing-zone)
   * [Amazon S3 Role ARN](#amazon-s3-role-arn)
   * [Google Cloud Platform](#google-cloud-platform)
   * [Azure SAS](#azure-sas)
   * [Azure RBAC](#azure-rbac)
   * [Snowflake](#snowflake)

### AEP 資料登陸區域

>[!IMPORTANT]
>
>將Customer Journey Analytics報表匯出至Adobe Experience Platform資料登陸區域時，請務必在7天內下載資料，然後從AEP資料登陸區域將其刪除。 7天後，資料會自動從AEP資料登陸區域刪除。

1. 透過下列任一種方式開始建立雲端匯出位置：

   * 從如上所述的[匯出]頁面，在[開始建立雲端匯出位置](#begin-creating-a-cloud-export-location)

   * [從Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables)匯出完整資料表時

1. 在&#x200B;[!UICONTROL **新增位置**]&#x200B;對話方塊的&#x200B;[!UICONTROL **位置屬性**]&#x200B;區段中，指定下列資訊以設定Adobe Experience Platform資料登陸區域位置：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **前置詞**] | 在容器內，您希望資料放置的資料夾。 指定靜態資料夾名稱，然後在名稱後面加上斜線，建立資料夾。 例如， `folder_name/` |
   | [!UICONTROL **覆寫預設路徑或檔案名稱**] | 啟用此選項以覆寫為此位置所設定的預設路徑或檔案名稱。 此選項僅在您使用資料摘要的位置時，才可使用，它可決定資料摘要檔案的傳送位置。 如需詳細資訊，請參閱[建立資料摘要](/help/components/exports/cja-data-feeds/create-feed.md#create-and-configure-data-feed)。 |
   | [!UICONTROL **路徑或檔案名稱**] | 指定路徑或檔案名稱（或兩者），以決定在此位置傳送檔案的位置。 若要將檔案儲存至位置的最上層資料夾，請指定`/`。 <p>您可以使用變數來使路徑或檔案名稱成為動態的。 此選項可讓您自動建立檔案名稱及放置資料夾，讓檔案名稱可預測並以邏輯方式組織到資料夾中。 例如，檔案名稱可以根據傳送日期命名，然後放置在與每月相對應的資料夾中。</p><p>使用下列任一變數：</p><ul><li>**{yyyy}**： 4位數的日曆年度（區分大小寫）</li><li>**{yy}**：2位數的日曆年度（區分大小寫）</li><li>**{MM}**：2位數的月份（區分大小寫）</li><li>**{dd}**：2位數日（區分大小寫）</li><li>**{HH}**： 2位數小時（區分大小寫）</li><li>**{mm}**： 2位數的分鐘數（區分大小寫）</li><li>**{ss}**： 2位數秒數（區分大小寫）</li><li>**{fff}**： 3位數nanoseconds （區分大小寫）</li><li>**{instance_id}**：要求（執行個體） UUID</li><li>**{export_id}**：匯出（排程） UUID</li><li>**{idx}**：索引從0開始（每個檔案都增加）</li><li>**{total}**：整個傳輸工作的檔案總數</li><li>**{completion_millis}**：傳輸時間（毫秒）</li></ul><p>例如，若您指定`${yyyy}/${MM}/${dd}/my-report-${instance_id}-${idx}`，2027年1月15日傳送至此位置的匯出將具有下列檔案路徑和名稱： `[prefix_folder_name]/2027/01/15/my-report-[UUID]-1.csv`</p> |

   {style="table-layout:auto"}

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

1. 您現在可以將資料從Analysis Workspace匯出至您設定的帳戶和位置。 如需如何將資料匯出至雲端的詳細資訊，請參閱[將專案資料匯出至雲端](/help/analysis-workspace/export/export-cloud.md)。

1. 在AEP Data Landing Zone中存取資料的最簡單方式，就是使用Microsoft Azure Storage Explorer。 存放裝置總管與設定[AEP Data Landing Zone帳戶](/help/components/exports/cloud-export-accounts.md#aep-data-landing-zone)的指示中所使用的工具相同。

   1. 開啟[Microsoft Azure儲存總管](https://azure.microsoft.com/en-us/products/storage/storage-explorer/)。

   1. 移至&#x200B;[!UICONTROL **儲存體帳戶**] > [!UICONTROL **（附加的容器）**] > [!UICONTROL **Blob容器**] > **[!UICONTROL cjaexport-_number_]**>*** your_container_name &#x200B;***。

      >[!NOTE]
      >
      >資料夾名稱&#x200B;**[!UICONTROL cjaexport-_number_]**&#x200B;是Azure Storage Explorer提供的預設名稱。 如果您只有與SAS URI關聯的單一連線（一般），則此資料夾的名稱將是&#x200B;**[!UICONTROL cjaexport-1]**。


      ![存取Azure儲存體總管中的檔案](assets/azure-storage-explorer-access.png)

   1. Select您要下載的匯出，然後選取要下載的&#x200B;[!UICONTROL **下載**]。

### Amazon S3 Role ARN

1. 透過下列任一種方式開始建立雲端匯出位置：

   * 從如上所述的[匯出]頁面，在[開始建立雲端匯出位置](#begin-creating-a-cloud-export-location)

   * [從Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables)匯出完整資料表時

1. 在&#x200B;[!UICONTROL **新增位置**]&#x200B;對話方塊的&#x200B;[!UICONTROL **位置屬性**]&#x200B;區段中，指定下列資訊以設定Amazon S3角色ARN位置：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **儲存貯體**] | 您想要將Customer Journey Analytics資料傳送至的Amazon S3帳戶中的貯體。 <p>確保 Adob&#x200B;&#x200B;e 提供的使用者 ARN 擁有 `S3:PutObject` 權限，以便該使用者將檔案上傳到此貯體。 </p><p>桶名稱必須符合特定的命名規則。 例如，這些名稱長度必須在 3 至 63 個字元之間，只能由小寫字母、數字、點 (.) 和連字號 (-) 組成，並且必須以字母或數字開頭和結尾。 [AWS檔案中提供完整的命名規則清單](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)。 </p> |
   | [!UICONTROL **前置詞**] | 在桶內，您希望資料放置的資料夾。 指定靜態資料夾名稱，然後在名稱後面加上斜線，建立資料夾。 例如，folder_name/ |
   | [!UICONTROL **覆寫預設路徑或檔案名稱**] | 啟用此選項以覆寫為此位置所設定的預設路徑或檔案名稱。 此選項僅在您使用資料摘要的位置時，才可使用，它可決定資料摘要檔案的傳送位置。 如需詳細資訊，請參閱[建立資料摘要](/help/components/exports/cja-data-feeds/create-feed.md#create-and-configure-data-feed)。 |
   | [!UICONTROL **路徑或檔案名稱**] | 指定路徑或檔案名稱（或兩者），以決定在此位置傳送檔案的位置。 若要將檔案儲存至位置的最上層資料夾，請指定`/`。 <p>您可以使用變數來使路徑或檔案名稱成為動態的。 此選項可讓您自動建立檔案名稱及放置資料夾，讓檔案名稱可預測並以邏輯方式組織到資料夾中。 例如，檔案名稱可以根據傳送日期命名，然後放置在與每月相對應的資料夾中。</p><p>使用下列任一變數：</p><ul><li>**{yyyy}**： 4位數的日曆年度（區分大小寫）</li><li>**{yy}**：2位數的日曆年度（區分大小寫）</li><li>**{MM}**：2位數的月份（區分大小寫）</li><li>**{dd}**：2位數日（區分大小寫）</li><li>**{HH}**： 2位數小時（區分大小寫）</li><li>**{mm}**： 2位數的分鐘數（區分大小寫）</li><li>**{ss}**： 2位數秒數（區分大小寫）</li><li>**{fff}**： 3位數nanoseconds （區分大小寫）</li><li>**{instance_id}**：要求（執行個體） UUID</li><li>**{export_id}**：匯出（排程） UUID</li><li>**{idx}**：索引從0開始（每個檔案都增加）</li><li>**{total}**：整個傳輸工作的檔案總數</li><li>**{completion_millis}**：傳輸時間（毫秒）</li></ul><p>例如，若您指定`${yyyy}/${MM}/${dd}/my-report-${instance_id}-${idx}`，2027年1月15日傳送至此位置的匯出將具有下列檔案路徑和名稱： `[prefix_folder_name]/2027/01/15/my-report-[UUID]-1.csv`</p> |

   {style="table-layout:auto"}

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

1. 您現在可以將資料從Analysis Workspace匯出至您設定的帳戶和位置。 如需如何將資料匯出至雲端的詳細資訊，請參閱[將專案資料匯出至雲端](/help/analysis-workspace/export/export-cloud.md)。

### Google Cloud Platform

1. 透過下列任一種方式開始建立雲端匯出位置：

   * 從如上所述的[匯出]頁面，在[開始建立雲端匯出位置](#begin-creating-a-cloud-export-location)

   * [從Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables)匯出完整資料表時

1. 在&#x200B;[!UICONTROL **新增位置**]&#x200B;對話方塊的&#x200B;[!UICONTROL **位置屬性**]&#x200B;區段中，指定下列資訊以設定Google Cloud Platform位置：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **儲存貯體**] | 您想要將Customer Journey Analytics資料傳送至的GCP帳戶中的貯體。 <p>確定您已授予Adobe提供之主體的`roles/storage.objectCreator`許可權。 （[設定Google Cloud Platform帳戶](/help/components/exports/cloud-export-accounts.md)時提供主體。） <p>有關授予權限的資訊，請參閱 Google Cloud 文件中的「[新增主體至貯體層級原則](https://cloud.google.com/storage/docs/access-control/using-iam-permissions#bucket-add)」。</p><p>如果您的組織使用[組織原則限制](https://cloud.google.com/storage/docs/org-policy-constraints)僅允許在允許清單中的 Google Cloud Platform 帳戶，則您需要以下 Adobe 擁有的 Google Cloud Platform 組織 ID： <ul><li>`DISPLAY_NAME`：`adobe.com`</li><li>`ID`：`178012854243`</li><li>`DIRECTORY_CUSTOMER_ID`：`C02jo8puj`</li></ul> </p> |
   | [!UICONTROL **前置詞**] | 在桶內，您希望資料放置的資料夾。 指定靜態資料夾名稱，然後在名稱後面加上斜線，建立資料夾。 例如，folder_name/ |
   | [!UICONTROL **覆寫預設路徑或檔案名稱**] | 啟用此選項以覆寫為此位置所設定的預設路徑或檔案名稱。 此選項僅在您使用資料摘要的位置時，才可使用，它可決定資料摘要檔案的傳送位置。 如需詳細資訊，請參閱[建立資料摘要](/help/components/exports/cja-data-feeds/create-feed.md#create-and-configure-data-feed)。 |
   | [!UICONTROL **路徑或檔案名稱**] | 指定路徑或檔案名稱（或兩者），以決定在此位置傳送檔案的位置。 若要將檔案儲存至位置的最上層資料夾，請指定`/`。 <p>您可以使用變數來使路徑或檔案名稱成為動態的。 此選項可讓您自動建立檔案名稱及放置資料夾，讓檔案名稱可預測並以邏輯方式組織到資料夾中。 例如，檔案名稱可以根據傳送日期命名，然後放置在與每月相對應的資料夾中。</p><p>使用下列任一變數：</p><ul><li>**{yyyy}**： 4位數的日曆年度（區分大小寫）</li><li>**{yy}**：2位數的日曆年度（區分大小寫）</li><li>**{MM}**：2位數的月份（區分大小寫）</li><li>**{dd}**：2位數日（區分大小寫）</li><li>**{HH}**： 2位數小時（區分大小寫）</li><li>**{mm}**： 2位數的分鐘數（區分大小寫）</li><li>**{ss}**： 2位數秒數（區分大小寫）</li><li>**{fff}**： 3位數nanoseconds （區分大小寫）</li><li>**{instance_id}**：要求（執行個體） UUID</li><li>**{export_id}**：匯出（排程） UUID</li><li>**{idx}**：索引從0開始（每個檔案都增加）</li><li>**{total}**：整個傳輸工作的檔案總數</li><li>**{completion_millis}**：傳輸時間（毫秒）</li></ul><p>例如，若您指定`${yyyy}/${MM}/${dd}/my-report-${instance_id}-${idx}`，2027年1月15日傳送至此位置的匯出將具有下列檔案路徑和名稱： `[prefix_folder_name]/2027/01/15/my-report-[UUID]-1.csv`</p> |

   {style="table-layout:auto"}

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

1. 您現在可以將資料從Analysis Workspace匯出至您設定的帳戶和位置。 如需如何將資料匯出至雲端的詳細資訊，請參閱[將專案資料匯出至雲端](/help/analysis-workspace/export/export-cloud.md)。

### Azure SAS

1. 透過下列任一種方式開始建立雲端匯出位置：

   * 從如上所述的[匯出]頁面，在[開始建立雲端匯出位置](#begin-creating-a-cloud-export-location)

   * [從Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables)匯出完整資料表時

1. 在&#x200B;[!UICONTROL **新增位置**]&#x200B;對話方塊的&#x200B;[!UICONTROL **位置屬性**]&#x200B;區段中，指定下列資訊以設定Azure SAS位置：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **容器名稱**] | 您指定要將Customer Journey Analytics資料傳送至何處的帳戶中的容器。 |
   | [!UICONTROL **前置詞**] | 在容器內，您希望資料放置的資料夾。 指定靜態資料夾名稱，然後在名稱後面加上斜線，建立資料夾。 例如， `folder_name/`<p>確保設定 Azure SAS 帳戶時，在 Key Vault 密碼名稱欄位中指定的 SAS 權杖儲存體擁有`Write`權限。 這樣可讓 SAS 權杖在您的 Azure 容器中建立檔案。 <p>如果您希望 SAS 權杖也覆寫檔案，請確保 SAS 權杖儲存體擁有`Delete`權限。</p><p>如需更多資訊，請參閱 Azure Blob 儲存體文件中的 [Blob 儲存資源](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction#blob-storage-resources)。</p> |
   | [!UICONTROL **覆寫預設路徑或檔案名稱**] | 啟用此選項以覆寫為此位置所設定的預設路徑或檔案名稱。 此選項僅在您使用資料摘要的位置時，才可使用，它可決定資料摘要檔案的傳送位置。 如需詳細資訊，請參閱[建立資料摘要](/help/components/exports/cja-data-feeds/create-feed.md#create-and-configure-data-feed)。 |
   | [!UICONTROL **路徑或檔案名稱**] | 指定路徑或檔案名稱（或兩者），以決定在此位置傳送檔案的位置。 若要將檔案儲存至位置的最上層資料夾，請指定`/`。 <p>您可以使用變數來使路徑或檔案名稱成為動態的。 此選項可讓您自動建立檔案名稱及放置資料夾，讓檔案名稱可預測並以邏輯方式組織到資料夾中。 例如，檔案名稱可以根據傳送日期命名，然後放置在與每月相對應的資料夾中。</p><p>使用下列任一變數：</p><ul><li>**{yyyy}**： 4位數的日曆年度（區分大小寫）</li><li>**{yy}**：2位數的日曆年度（區分大小寫）</li><li>**{MM}**：2位數的月份（區分大小寫）</li><li>**{dd}**：2位數日（區分大小寫）</li><li>**{HH}**： 2位數小時（區分大小寫）</li><li>**{mm}**： 2位數的分鐘數（區分大小寫）</li><li>**{ss}**： 2位數秒數（區分大小寫）</li><li>**{fff}**： 3位數nanoseconds （區分大小寫）</li><li>**{instance_id}**：要求（執行個體） UUID</li><li>**{export_id}**：匯出（排程） UUID</li><li>**{idx}**：索引從0開始（每個檔案都增加）</li><li>**{total}**：整個傳輸工作的檔案總數</li><li>**{completion_millis}**：傳輸時間（毫秒）</li></ul><p>例如，若您指定`${yyyy}/${MM}/${dd}/my-report-${instance_id}-${idx}`，2027年1月15日傳送至此位置的匯出將具有下列檔案路徑和名稱： `[prefix_folder_name]/2027/01/15/my-report-[UUID]-1.csv`</p> |

   {style="table-layout:auto"}

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

1. 您現在可以將資料從Analysis Workspace匯出至您設定的帳戶和位置。 如需如何將資料匯出至雲端的詳細資訊，請參閱[將專案資料匯出至雲端](/help/analysis-workspace/export/export-cloud.md)。

### Azure RBAC

1. 透過下列任一種方式開始建立雲端匯出位置：

   * 從如上所述的[匯出]頁面，在[開始建立雲端匯出位置](#begin-creating-a-cloud-export-location)

   * [從Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables)匯出完整資料表時

1. 在&#x200B;[!UICONTROL **新增位置**]&#x200B;對話方塊的&#x200B;[!UICONTROL **位置屬性**]&#x200B;區段中，指定下列資訊以設定Azure RBAC位置：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **容器**] | 您指定要將Customer Journey Analytics資料傳送至何處的帳戶中的容器。 確保您授予權限可上傳檔案至先前已建立的 Azure 應用程式。 |
   | [!UICONTROL **前置詞**] | 在容器內，您希望資料放置的資料夾。 指定靜態資料夾名稱，然後在名稱後面加上斜線，建立資料夾。 例如， `folder_name/`<p>確保設定 Azure RBAC 帳戶時，您所指定的應用程式 ID 已獲得 `Storage Blob Data Contributor` 角色授權，以便該角色可存取容器 (資料夾)。</p> <p>若要了解更多資訊，請參閱「[Azure 內建角色](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)」。</p> |
   | [!UICONTROL **覆寫預設路徑或檔案名稱**] | 啟用此選項以覆寫為此位置所設定的預設路徑或檔案名稱。 此選項僅在您使用資料摘要的位置時，才可使用，它可決定資料摘要檔案的傳送位置。 如需詳細資訊，請參閱[建立資料摘要](/help/components/exports/cja-data-feeds/create-feed.md#create-and-configure-data-feed)。 |
   | [!UICONTROL **路徑或檔案名稱**] | 指定路徑或檔案名稱（或兩者），以決定在此位置傳送檔案的位置。 若要將檔案儲存至位置的最上層資料夾，請指定`/`。 <p>您可以使用變數來使路徑或檔案名稱成為動態的。 此選項可讓您自動建立檔案名稱及放置資料夾，讓檔案名稱可預測並以邏輯方式組織到資料夾中。 例如，檔案名稱可以根據傳送日期命名，然後放置在與每月相對應的資料夾中。</p><p>使用下列任一變數：</p><ul><li>**{yyyy}**： 4位數的日曆年度（區分大小寫）</li><li>**{yy}**：2位數的日曆年度（區分大小寫）</li><li>**{MM}**：2位數的月份（區分大小寫）</li><li>**{dd}**：2位數日（區分大小寫）</li><li>**{HH}**： 2位數小時（區分大小寫）</li><li>**{mm}**： 2位數的分鐘數（區分大小寫）</li><li>**{ss}**： 2位數秒數（區分大小寫）</li><li>**{fff}**： 3位數nanoseconds （區分大小寫）</li><li>**{instance_id}**：要求（執行個體） UUID</li><li>**{export_id}**：匯出（排程） UUID</li><li>**{idx}**：索引從0開始（每個檔案都增加）</li><li>**{total}**：整個傳輸工作的檔案總數</li><li>**{completion_millis}**：傳輸時間（毫秒）</li></ul><p>例如，若您指定`${yyyy}/${MM}/${dd}/my-report-${instance_id}-${idx}`，2027年1月15日傳送至此位置的匯出將具有下列檔案路徑和名稱： `[prefix_folder_name]/2027/01/15/my-report-[UUID]-1.csv`</p> |
   | [!UICONTROL **帳戶**] | Azure 儲存體帳戶。 |

   {style="table-layout:auto"}

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

1. 您現在可以將資料從Analysis Workspace匯出至您設定的帳戶和位置。 如需如何將資料匯出至雲端的詳細資訊，請參閱[將專案資料匯出至雲端](/help/analysis-workspace/export/export-cloud.md)。

### Snowflake

1. 透過下列任一種方式開始建立雲端匯出位置：

   * 從如上所述的[匯出]頁面，在[開始建立雲端匯出位置](#begin-creating-a-cloud-export-location)

   * [從Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables)匯出完整資料表時

1. 在&#x200B;[!UICONTROL **新增位置**]&#x200B;對話方塊的&#x200B;[!UICONTROL **位置屬性**]&#x200B;區段中，指定下列資訊以設定Snowflake位置：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **資料庫**] | 指定的資料庫應為現有資料庫。 您建立的角色必須具備存取此資料庫的許可權。<p>這是與階段名稱關聯的資料庫。</p><p>您可以使用以下命令將此角色許可權授與Snowflake中的資料庫： `GRANT USAGE ON DATABASE <your_database> TO ROLE <your_role>;`</p> <p>如需詳細資訊，請參閱Snowflake檔案[&#128279;](https://docs.snowflake.com/en/sql-reference/commands-database)中的資料庫、結構描述和共用命令頁面。</p> |
   | [!UICONTROL **結構描述**] | 指定的結構描述應該是現有的結構描述。 您建立的角色必須具備存取此綱要的許可權。<p>這是與階段名稱關聯的結構描述。</p><p>您可以使用以下命令將您建立的許可權授與Snowflake中的結構描述： `GRANT USAGE ON SCHEMA <your_database>.<your_schema> TO ROLE <your_role>;`</p><p>如需詳細資訊，請參閱Snowflake檔案[&#128279;](https://docs.snowflake.com/en/sql-reference/commands-database)中的資料庫、結構描述和共用命令頁面。</p> |
   | [!UICONTROL **階段名稱**] | 在Snowflake中儲存資料檔案的內部階段名稱。<p>請確定您在帳戶中指定的角色具有此階段名稱的讀取和寫入許可權。 （由於您正在授與讀取和寫入存取權，建議您使用僅由Adobe使用的階段。）</p><p>您可以使用以下命令授予Snowflake中階段名稱的讀取和寫入許可權： `GRANT READ, WRITE ON STAGE <your_database>.<your_schema>.<your_stage_name> TO ROLE <your_role>;`</p> <p>如需有關授與許可權給角色的資訊，請參閱Snowflake檔案中的[授與許可權](https://docs.snowflake.com/en/sql-reference/sql/grant-privilege)。</p> <p>如需階段名稱的詳細資訊，請參閱Snowflake檔案中的[選擇本機檔案的內部階段頁面](https://docs.snowflake.com/en/user-guide/data-load-local-file-system-create-stage)。</p> |
   | [!UICONTROL **階段路徑**] | 資料檔在Snowflake中儲存位置的路徑。 <p>如需詳細資訊，請參閱Snowflake檔案中的[選擇本機檔案的內部階段頁面](https://docs.snowflake.com/en/user-guide/data-load-local-file-system-create-stage)。</p> |
   | [!UICONTROL **覆寫預設路徑或檔案名稱**] | 啟用此選項以覆寫為此位置所設定的預設路徑或檔案名稱。 此選項僅在您使用資料摘要的位置時，才可使用，它可決定資料摘要檔案的傳送位置。 如需詳細資訊，請參閱[建立資料摘要](/help/components/exports/cja-data-feeds/create-feed.md#create-and-configure-data-feed)。 |
   | [!UICONTROL **路徑或檔案名稱**] | 指定路徑或檔案名稱（或兩者），以決定在此位置傳送檔案的位置。 若要將檔案儲存至位置的最上層資料夾，請指定`/`。 <p>您可以使用變數來使路徑或檔案名稱成為動態的。 此選項可讓您自動建立檔案名稱及放置資料夾，讓檔案名稱可預測並以邏輯方式組織到資料夾中。 例如，檔案名稱可以根據傳送日期命名，然後放置在與每月相對應的資料夾中。</p><p>使用下列任一變數：</p><ul><li>**{yyyy}**： 4位數的日曆年度（區分大小寫）</li><li>**{yy}**：2位數的日曆年度（區分大小寫）</li><li>**{MM}**：2位數的月份（區分大小寫）</li><li>**{dd}**：2位數日（區分大小寫）</li><li>**{HH}**： 2位數小時（區分大小寫）</li><li>**{mm}**： 2位數的分鐘數（區分大小寫）</li><li>**{ss}**： 2位數秒數（區分大小寫）</li><li>**{fff}**： 3位數nanoseconds （區分大小寫）</li><li>**{instance_id}**：要求（執行個體） UUID</li><li>**{export_id}**：匯出（排程） UUID</li><li>**{idx}**：索引從0開始（每個檔案都增加）</li><li>**{total}**：整個傳輸工作的檔案總數</li><li>**{completion_millis}**：傳輸時間（毫秒）</li></ul><p>例如，若您指定`${yyyy}/${MM}/${dd}/my-report-${instance_id}-${idx}`，2027年1月15日傳送至此位置的匯出將具有下列檔案路徑和名稱： `[prefix_folder_name]/2027/01/15/my-report-[UUID]-1.csv`</p> |

   {style="table-layout:auto"}

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

1. 您現在可以將資料從Analysis Workspace匯出至您設定的帳戶和位置。 如需如何將資料匯出至雲端的詳細資訊，請參閱[將專案資料匯出至雲端](/help/analysis-workspace/export/export-cloud.md)。
