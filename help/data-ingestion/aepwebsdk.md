---
title: 透過Adobe Experience Platform Web SDK擷取資料
description: 說明如何透過 Adobe Experience Platform Web SDK 和 Edge Network 將資料擷取至 Customer Journey Analytics。
solution: Customer Journey Analytics
feature: Basics
exl-id: 0b595e9e-0dcf-4c70-ac6d-5a2322824328
role: Admin
TQID: 'https://experienceleague.adobe.com/BuizkumbeMPhg7dWvJrFta3CYfQnqivOlXd2RtX9gm4'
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
  - id: c38ed341-fab2-46df-9d72-88d8166edebb
    internal-label: Workspace projects
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: df28738e-9c71-4aa8-929e-edde22340cc6
    internal-label: Data Dictionary
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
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
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 15411e8ab3a6c728ee5788a7f8ded22dbc49c71e
workflow-type: tm+mt
source-wordcount: '3551'
ht-degree: 80%
---
# 透過網頁SDK擷取資料

本快速入門指南說明如何使用 Adobe Experience Platform Web SDK 和 Edge Network，將網站追蹤資料直接擷取至 Adobe Experience Platform，然後在 Customer Journey Analytics 中使用該資料。

若要完成此操作，您必須：

- 在 Adobe Experience Platform 中&#x200B;**設定結構和資料集**，定義您要收集的資料的模型 (結構)，以及實際收集資料的位置 (資料集)。

- **設定資料流**&#x200B;以設定 Adobe Experience Platform Edge Network，將收集的資料路由至您在 Adobe Experience Platform 中設定的資料集。

- **使用標籤**，輕鬆針對網站上資料層的資料設定規則和資料元素。 然後，確定資料已傳送至 Adobe Experience Platform Edge Network 上設定的資料流。

- **部署和驗證**。 擁有一個讓您可反覆進行標籤開發作業的環境，一旦所有內容均經過驗證，就可以在您的生產環境中實時發佈。

- 在 Customer Journey Analytics 中&#x200B;**設定連線**。 此連線應 (至少) 包含您的 Adobe Experience Platform 資料集。

- 在 Customer Journey Analytics 中&#x200B;**設定資料檢視**，定義您要在 Analysis Workspace 中使用的量度和維度。

- 在 Customer Journey Analytics 中&#x200B;**設定專案**，建立您的報告和視覺效果。

>[!NOTE]
>
> 本快速入門手冊是一份簡化的指南，說明如何將從網站收集的資料擷取到Adobe Experience Platform中，以及在Customer Journey Analytics中使用。 強烈建議在提及其他資訊時加以參閱。

## 設定結構描述和資料集

若要將資料內嵌至Adobe Experience Platform，您必須先定義要收集哪些資料。 所有擷取至 Adobe Experience Platform 的資料都必須符合標準的非正規化結構，才能由下游能力和功能識別並處理。 體驗資料模型 (XDM) 是以結構描述的形式提供此結構的標準框架。

定義結構描述後，您可以使用一個或多個資料集來儲存及管理資料收集。 資料集是資料集合（通常是表格）的儲存和管理結構，其中包含結構（欄）和欄位（列）。

擷取至 Adobe Experience Platform 的所有資料都必須符合預先定義的結構描述，才能以資料集形式持續保存。

### 設定結構

您想要追蹤來自造訪您網站之輪廓的一些最少量資料，例如頁面名稱、身分識別。
您必須先定義用來模型化此資料的結構描述。

若要設定您的結構描述：

1. 在 Adobe Experience Platform UI 的左側邊欄中，選取[!UICONTROL 「資料管理」]中的&#x200B;**[!UICONTROL 「結構」]**。

1. 選取&#x200B;**[!UICONTROL 「建立結構」]**。

1. 在Select中，「建立結構描述」精靈的類別步驟：

   1. 選取「**[!UICONTROL 體驗活動]**」。

      ![建立強調 Experience 事件的結構描述](./assets/create-ee-schema-wizard-step-1.png)

      >[!INFO]
      >
      >    體驗事件結構描述可用來建立設定檔&#x200B;_行為_ (例如場景名稱、推播按鈕至新增至購物車) 模型。 個體設定檔結構描述可用來建立設定檔&#x200B;_屬性_ (例如姓名、電子郵件、性別) 模型。

   1. 選取&#x200B;**[!UICONTROL 「下一步」]**。


1. 在「[!UICONTROL 建立結構描述]」精靈的「[!UICONTROL 命名和審查步驟]」中：

   1. 輸入您結構描述的&#x200B;**[!UICONTROL 結構描述顯示名稱]**&#x200B;與 (選用) **[!UICONTROL 說明]**。

      ![建立結構描述視窗，會顯示結構描述欄位的名稱](./assets/create-ee-schema-wizard-step-2.png)

   1. 選取&#x200B;**[!UICONTROL 「完成」]**。

1. 在範例結構描述的結構標籤中：

   1. 在[!UICONTROL 「欄位群組」]中選取&#x200B;**[!UICONTROL 「+ 新增」]**。

      ![新增欄位群組](./assets/add-field-group-button.png)

      欄位群組是可重複使用的物件和屬性集合，可讓您輕鬆擴充結構。

   1. 在[!UICONTROL 「新增欄位群組」]對話框中，從清單中選取&#x200B;**[!UICONTROL 「AEP Web SDK ExperienceEvent」]**&#x200B;欄位群組。

      ![AEP Web SDK ExperienceEvent 欄位群組](./assets/select-aepwebsdk-experienceevent.png)

      您可以選取預覽按鈕，以查看屬於此欄位群組之欄位的預覽，例如 `web > webPageDetails > name`。

      ![AEP Web SDK ExperienceEvent 欄位群組預覽](./assets/aepwebsdk-experiencevent-preview.png)

      選取&#x200B;**[!UICONTROL 「返回」]**&#x200B;來關閉預覽。

   1. 選取&#x200B;**[!UICONTROL 「新增欄位群組」]**。

1. 在[!UICONTROL 「結構」]面板中，選取結構名稱旁的 **[!UICONTROL +]**。

   ![範例結構描述新增欄位按鈕](./assets/example-schema-plus.png)

1. 在[!UICONTROL 「欄位屬性」]面板中，輸入 `Identification` 作為名稱，**[!UICONTROL 「識別」]**&#x200B;作為[!UICONTROL 顯示名稱]，選取&#x200B;**[!UICONTROL 「物件」]**&#x200B;作為[!UICONTROL 類型]，並選取&#x200B;**[!UICONTROL 「ExperienceEvent 核心 v2.1」]**&#x200B;作為[!UICONTROL 欄位群組]。

   >[!NOTE]
   >
   >如果該欄位群組無法使用，請尋找另一個包含身分識別欄位的欄位群組。 或[建立一個新欄位群組](https://experienceleague.adobe.com/docs/experience-platform/xdm/ui/resources/field-groups.html?lang=zh-Hant)，並[新增身分識別欄位](https://experienceleague.adobe.com/docs/experience-platform/xdm/ui/fields/identity.html?lang=zh-Hant#define-a-identity-field) (如 `ecid`、`crmId` 以及您需要的其他欄位) 至該欄位群組並選取該欄位群組。

   ![識別物件](./assets/identification-field.png)

   識別物件新增識別功能至您的結構描述。 對於您的情況，您想要使用ECID和電子郵件地址來識別造訪您網站的設定檔。 還有許多其他屬性可用於追蹤此人的身分識別資訊 (例如客戶 ID、忠誠度 ID)。

   選取&#x200B;**[!UICONTROL 「套用」]**&#x200B;將此物件加入您的結構描述。

1. 在剛剛新增的身分識別物件中選取 **[!UICONTROL ecid]** 欄位，然後在右側面板的[!UICONTROL 「身分識別命名空間」]清單中，選取&#x200B;**[!UICONTROL 「身分識別」]**&#x200B;和&#x200B;**[!UICONTROL 「主要身分識別」]**&#x200B;和 **[!UICONTROL ECID]**。

   ![將ECID指定為身分](./assets/specify-identity.png)

   您指定ECID作為主要身分，Adobe Experience Platform Identity服務可使用該身分組合（拼接）具有相同ECID之設定檔的行為。

   選取&#x200B;**[!UICONTROL 「套用」]**。 您會看到指紋圖示出現在 ecid 屬性中。

1. 在剛剛新增的身分識別物件中選取&#x200B;**[!UICONTROL 「電子郵件」]**&#x200B;欄位，然後在[!UICONTROL 「欄位屬性」]面板的[!UICONTROL 「身分識別命名空間」]清單中選取&#x200B;**[!UICONTROL 「身分識別」]**&#x200B;和&#x200B;**[!UICONTROL 「電子郵件」]**。

   ![將電子郵件指定為身分](./assets/specify-email-identity.png)

   您將電子郵件地址指定為 Adobe Experience Platform 身分識別服務可用於結合 (拼接) 設定檔行為的另一個身分。

   選取&#x200B;**[!UICONTROL 「套用」]**。 您會看到指紋圖示出現在電子郵件屬性中。

   選取&#x200B;**[!UICONTROL 「儲存」]**。

1. 選取顯示結構名稱之結構的根元素，然後選取&#x200B;**[!UICONTROL 「輪廓」]**&#x200B;切換。

   系統會提示您啟用輪廓的結構。 啟用後，根據此結構將資料攝取至資料集時，該資料就會合併至即時客戶設定檔中。

   如需詳細資訊，請參閱[啟用結構以用於即時客戶輪廓](https://experienceleague.adobe.com/docs/experience-platform/xdm/tutorials/create-schema-ui.html?lang=zh-Hant#profile)。

   >[!IMPORTANT]
   >
   >    儲存啟用輪廓的結構後，便無法再為輪廓停用該結構。

   ![啟用輪廓結構](./assets/enable-for-profile.png)

1. 選取&#x200B;**[!UICONTROL 「儲存」]**，即可儲存您的結構。

您已建立最小結構描述，為可從您網站擷取的資料建立模型。 此結構允許使用ECID和電子郵件地址來識別設定檔。 透過啟用設定檔的結構，即可確保將從您網站擷取的資料新增至即時客戶設定檔。

除了行為資料之外，您也可以從您的網站擷取輪廓屬性資料 (例如訂閱電子報的輪廓詳細資訊)。

若要擷取此設定檔資料，您可以：

- 根據 XDM 個體輪廓類別建立結構描述。

- 將「輪廓核心 v2」欄位群組新增至結構描述。

- 根據「設定檔核心 v2」欄位群組新增識別物件。

- 將ECID定義為主要識別碼，並將電子郵件定義為識別碼。

- 啟用該設定檔結構描述

請參閱[在 UI 中建立和編輯結構](https://experienceleague.adobe.com/docs/experience-platform/xdm/ui/resources/schemas.html?lang=zh-Hant)，了解有關向結構添加和刪除欄位群組和個別欄位的詳細資訊。

### 設定資料集

您已使用您的結構描述定義資料模型。 您現在必須定義建構以儲存和管理該資料，這會透過資料集完成。

若要設定您的資料集：

1. 在 Adobe Experience Platform UI 的左側邊欄中，選取[!UICONTROL 「資料管理」]中的&#x200B;**[!UICONTROL 「資料集」]**。

2. 選取&#x200B;**[!UICONTROL 「建立資料集」]**。

   ![建立資料集](./assets/create-dataset.png)

3. 選取&#x200B;**[!UICONTROL 「從結構建立資料集」]**。

   ![從結構建立資料集](./assets/create-dataset-from-schema.png)

4. 選取您先前建立的結構並選取&#x200B;**[!UICONTROL 「下一個」]**。

5. 為資料集命名，並 (可選) 提供說明。

   ![命名資料集](./assets/name-your-datatest.png)

6. 選取&#x200B;**[!UICONTROL 「完成」]**。

7. 選取&#x200B;**[!UICONTROL 「設定檔」]**&#x200B;切換。

   系統會提示您為輪廓啟用資料集。 資料集一經啟用，即可透過攝取的資料豐富即時客戶輪廓。

   >[!IMPORTANT]
   >
   >    只有當資料集所遵循的結構同樣啟用設定檔時，您才能啟用設定檔的資料集。

   ![啟用輪廓結構](./assets/aepwebsdk-dataset-profile.png)

請參閱[資料集 UI 指南](https://experienceleague.adobe.com/docs/experience-platform/catalog/datasets/user-guide.html?lang=zh-Hant)，了解如何檢視、預覽、建立、刪除資料集的詳細資訊。 以及為即時客戶輪廓啟用資料集的方法。

## 設定資料流

資料流代表實作 Adobe Experience Platform Web 和 Mobile SDK 時的伺服器端設定。 使用 Adobe Experience Platform SDK 收集資料時，資料會傳送至 Adobe Experience Platform Edge Network。 此資料流決定資料要轉送到哪些服務。

在設定中，您想要將從網站收集的資料傳送至 Adobe Experience Platform 中的資料集。

若要設定您的資料流：

1. 在 Adobe Experience Platform UI 中，從左側邊欄的[!UICONTROL 「資料收集」]中選取&#x200B;**[!UICONTROL 「資料流」]**。

2. 選取「**[!UICONTROL 新資料流]**」。

3. 命名並描述您的資料流。 從[!UICONTROL 「事件結構描述」]清單中選取您的結構描述。

   ![新資料流](./assets/new-datastream.png)

4. 選取&#x200B;**[!UICONTROL 「儲存」]**。

5. 選取&#x200B;**[!UICONTROL 「新增服務」]**。

6. 在[!UICONTROL 「新增服務畫面」]中：

   1. 從[!UICONTROL 「服務」]清單中選取&#x200B;**[!UICONTROL 「Adobe Experience Platform」]**。

   2. 確保已選取&#x200B;**[!UICONTROL 「啟用」]**。

   3. 從[!UICONTROL 「事件資料集」]清單中選取您的資料集。

      ![資料流 AEP 服務](./assets/datastream-aep-service.png)

   4. 保留其他設定並選取&#x200B;**[!UICONTROL 「儲存」]**&#x200B;以儲存資料流。

您的資料流現在已設定為將從您網站收集的資料轉送至 Adobe Experience Platform 中的資料集。

請參閱[資料流概觀](https://experienceleague.adobe.com/docs/experience-platform/datastreams/overview.html?lang=zh-Hant)，了解如何設定資料流以及如何處理敏感資料的詳細資訊。



## 使用標籤

若要在您的網站上實作程式碼以實際收集資料，請使用Adobe Experience Platform中的標籤功能。 此標記管理解決方案可讓您部署程式碼，以配合其他標記需求。 標記可使用 Adobe Experience Platform Web SDK 擴充功能與 Adobe Experience Platform 緊密整合。

### 建立標籤

1. 在 Adobe Experience Platform UI 的左側邊欄中，選取[!UICONTROL 「資料收集」]中的&#x200B;**[!UICONTROL 「標籤」]**。

2. 選取&#x200B;**[!UICONTROL 「新屬性」]**。

   為標籤命名，選取 **[!UICONTROL Web]** 並輸入域名。 選取&#x200B;**[!UICONTROL 「儲存」]**&#x200B;以繼續。

   ![建立屬性](./assets/create-property.png)

### 設定您的標籤

建立標籤後，您必須使用正確的擴充功能加以設定，並根據您要追蹤網站及傳送資料至Adobe Experience Platform的方式，設定資料元素和規則。

從[!UICONTROL 「標籤屬性」]清單中選擇您新建立的標籤，並將其打開。


#### **擴充功能**

為確保您能傳送資料至Adobe Experience Platform （透過資料流），請將Adobe Platform Web SDK擴充功能新增至您的標籤。

若要建立及設定 Adobe Experience Platform Web SDK 擴充功能：

1. 選取左側邊欄中的&#x200B;**[!UICONTROL 「擴充功能」]**。

2. 在頂端列中選取 **[!UICONTROL 「目錄」]**。

3. 搜尋或捲動至 Adobe Experience Platform Web SDK 擴充功能，然後選取&#x200B;**[!UICONTROL 「安裝」]**&#x200B;以進行安裝。

   <img src="./assets/aepwebsdk-extension.png" width="35%"/>

4. 為您的[!UICONTROL 生產環境]和 (可選) [!UICONTROL 中繼環境]以及[!UICONTROL 開發環境]選取您的沙箱和先前建立的資料流。

   ![AEP Web SDK 擴充功能設定](./assets/aepwebsk-extension-datastreams.png)

   選取&#x200B;**[!UICONTROL 「儲存」]**。

如需詳細資訊，請參閱[設定 Adobe Experience Platform Web SDK 擴充功能](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/client/web-sdk/web-sdk-extension-configuration.html?lang=zh-Hant)。

Web SDK會從Edge Network取得ECID，因此您不需要將[!UICONTROL Experience Cloud ID服務]標籤擴充功能新增至您的屬性。

#### **資料元素**

資料元素是資料字典 (或資料地圖) 的建置組塊。 使用資料元素，在行銷和廣告技術之間收集、組織和傳遞資料。 您可在標籤中設定從資料層讀取的資料元素，可用來將資料傳送至 Adobe Experience Platform。

資料元素的類型不同。 您先設定資料元素，擷取訪客在您的網站上檢視的頁面名稱。

若要定義頁面名稱資料元素：

1. 選取左側邊欄中的&#x200B;**[!UICONTROL 「資料元素」]**。

2. 選取&#x200B;**[!UICONTROL 「新增資料元素」]**。

3. 在[!UICONTROL 「新增資料元素」]對話框中：

   - 為您的資料元素命名，例如 `Page Name`。

   - 從&#x200B;**[!UICONTROL 「擴充功能」]**&#x200B;清單中選取[!UICONTROL 「核心」]。

   - 從[!UICONTROL 「資料元素類型」]清單中選取&#x200B;**[!UICONTROL 「頁面資訊」]**。

   - 從[!UICONTROL 「屬性」]清單中選取&#x200B;**[!UICONTROL 「標題」]**。

     ![使用頁面資訊建立資料元素](./assets/create-dataelement-1.png)

     或者，如果您的網站使用[Adobe使用者端資料層](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/collection/acdl/overview)，您可以改用資料層的值。 安裝Adobe Client Data Layer延伸模組，然後搭配路徑（例如`page.name`）使用其[資料層運算狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/tags/extensions/client/client-data-layer/data-element-types#computed-state)資料元素型別。

   - 選取&#x200B;**[!UICONTROL 「儲存」]**。

接下來，您現在想要將任何特定資料元素對應至您先前定義的結構描述。 您可以定義另一個資料元素，以呈現您的 XDM 結構描述。

若要定義 XDM 物件資料元素：

1. 選取左側邊欄中的&#x200B;**[!UICONTROL 「資料元素」]**。

2. 選取&#x200B;**[!UICONTROL 「新增資料元素」]**。

3. 在[!UICONTROL 「新增資料元素」]對話框中：

   - 為您的資料元素命名，例如 `XDM - Page View`。

   - 從[!UICONTROL 「擴充功能」]清單中選取&#x200B;**[!UICONTROL 「Adobe Experience Platform Web SDK」]**。

   - 從[!UICONTROL 「資料元素類型」]清單中選取&#x200B;**[!UICONTROL 「XDM 物件」]**。

   - 從[!UICONTROL 「沙箱」]清單中選取您的沙箱。

   - 從[!UICONTROL 「結構」]清單中選取您的結構。

   - 將您的結構中定義的 `web > webPageDetails > name`屬性對應至頁面名稱資料元素。

     ![對應頁面名稱元素](./assets/map-pagename.png)

   - 選取&#x200B;**[!UICONTROL 「儲存」]**。


#### **規則**

Adobe Experience Platform 中的標籤會遵循規則型系統。 它們會尋找使用者互動與相關資料。 當符合列於您規則中的準則時，規則會觸發您識別的擴充功能、指令碼或用戶端代碼。 您可以使用規則，透過 Adobe Experience Platform Web SDK 擴充功能將資料 (例如 XDM 物件) 傳送至 Adobe Experience Platform。

定義規則：

1. 選取左側邊欄中的&#x200B;**[!UICONTROL 「規則」]**。

2. 選取&#x200B;**[!UICONTROL 「建立新規則」]**。

3. 在[!UICONTROL 「建立規則」]對話框：

   - 為規則命名，例如 `Page View`。

   - 在[!UICONTROL 「事件」]下選取&#x200B;**[!UICONTROL 「+ 新增」]**。

   - 在[!UICONTROL 「事件設定」]對話框：

     - 從&#x200B;**[!UICONTROL 「擴充功能」]**&#x200B;清單中選取[!UICONTROL 「核心」]。

     - 從[!UICONTROL 「事件類型」]清單中選取&#x200B;**[!UICONTROL 「視窗已載入」]**。

       ![規則 – 事件設定](./assets/event-windowloaded-pageview.png)

     - 選取&#x200B;**[!UICONTROL 「保留變更」]**。



   - 在[!UICONTROL 「動作」]下方選取&#x200B;**[!UICONTROL 「+ 新增」]**。

   - 在[!UICONTROL 動作設定] 對話框：

     - 從[!UICONTROL 「擴充功能」]清單中選取&#x200B;**[!UICONTROL 「Adobe Experience Platform Web SDK」]**。

     - 從[!UICONTROL 「動作類型」]清單中選取&#x200B;**[!UICONTROL 「傳送事件」]**。

     - 從[!UICONTROL 「類型」]清單中選取&#x200B;**[!UICONTROL 「web.webpagedetails.pageViews」]**。

     - 選取[!UICONTROL 「XDM 資料」]旁的圓柱體圖示，然後從資料元素清單中選擇&#x200B;**[!UICONTROL 「XDM – 頁面檢視」]**。

     ![規則 – 動作設定](./assets/action-pageview-xdm.png)

     - 選取&#x200B;**[!UICONTROL 「保留變更」]**。

   - 您的規則應如下所示：

     ![建立規則](assets/rule-pageview.png)

   - 選取&#x200B;**[!UICONTROL 「儲存」]**。

以上只是定義規則的範例，此規則會將XDM資料（包含來自其他資料元素的值）傳送至Adobe Experience Platform。

您可以在標籤中以各種方式使用規則來操控變數 (使用您的資料元素)。

如需詳細資訊，請參閱[規則](https://experienceleague.adobe.com/docs/experience-platform/tags/ui/rules.html?lang=zh-Hant)。

### 建置並發佈您的標籤

定義資料元素和規則後，您必須建置並發佈標籤。 建立程式庫建置時，必須將其指派至一個環境。 隨後建置的擴充功能、規則和資料元素會經過編譯，並放入指派的環境中。 每個環境都會提供唯一的嵌入程式碼，可讓您將指派的建置整合至您的網站。

若要建置並發佈您的標籤：

1. 從左側邊欄中選取&#x200B;**[!UICONTROL 「發佈流程」]**。

2. 選取&#x200B;**[!UICONTROL 「選擇工作程式庫」]**，然後選取&#x200B;**[!UICONTROL 「新增程式庫…」]**。

3. 在[!UICONTROL 「建立程式庫」]對話框：

   - 為程式庫命名。

   - 從&#x200B;**[!UICONTROL 「環境」]**&#x200B;清單中選取[!UICONTROL 「開發 (開發)」]。

   - 選取&#x200B;**[!UICONTROL 「+ 新增所有變更的資源」]**。

     ![發佈–建立程式庫](./assets/create-library-aep.png)

   - 選取&#x200B;**[!UICONTROL 「儲存並建置至開發」]**。

   您的標記已儲存並已針對您的開發環境建立。 綠色圓點表示在開發環境中成功建置標籤。

4. 您可以選取&#x200B;**[!UICONTROL 「...」]**&#x200B;來重建程式庫或將程式庫移至中繼環境或生產環境。

   ![發佈 – 建置資料庫](./assets/build-library.png)

Adobe Experience Platform 標籤支援簡單到複雜的發佈工作流程，以配合您部署 Adobe Experience Platform Web SDK。

如需詳細資訊，請參閱[發佈概觀](https://experienceleague.adobe.com/docs/experience-platform/tags/publish/overview.html?lang=zh-Hant)。


### 擷取您的標籤程式碼

最後，您必須在要追蹤的網站上安裝標籤，這表示會將程式碼放置在網站範本的標頭標籤中。

若要取得參考標籤的程式碼：

1. 選取左側邊欄中的&#x200B;**[!UICONTROL 「環境」]**。

2. 從環境清單中，選取正確的安裝 (框) 按鈕。

   在[!UICONTROL 「Web 安裝指示」]對話框中，選取指令碼旁的複製按鈕，如下所示：

   ```
   <script src="https://assets.adobedtm.com/2a518741ab24/.../launch-...-development.min.js" async></script>>
   ```

   ![環境](./assets/environment.png)

3. 選取&#x200B;**[!UICONTROL 「關閉」]**。

您可以根據您部署 Adobe Experience Platform Web SDK 的流程，選取其他環境 (中繼、生產)，而非開發環境的程式碼。

如需詳細資訊，請參閱[環境](https://experienceleague.adobe.com/docs/experience-platform/tags/publish/environments/environments.html?lang=zh-Hant&)。

## 部署和驗證。

您現在可以將程式碼部署在 `<head>`標籤內的網站開發版本上。 部署後，您的網站就會開始將資料收集至 Adobe Experience Platform。

驗證您的實作、視需要更正實作，並在更正後，使用「標籤」的發佈工作流程功能，將其部署至中繼和生產環境。

## 設定連線

若要在 Customer Journey Analytics 中使用 Adobe Experience Platform 資料，您可以建立連線，其中包含設定結構、資料集和工作流程所產生的資料。

連線可讓您將資料集從 Adobe Experience Platform 整合到工作區。 若要針對這些資料集製作報表，必須先為Adobe Experience Platform和Workspace中的資料集建立連線。

若要建立連線，請執行以下操作：

1. 在Customer Journey Analytics UI中，選取頂端功能表中的&#x200B;**[!UICONTROL 連線]** （選擇性的從&#x200B;**[!UICONTROL 資料管理]**）。

2. 選取「**[!UICONTROL 建立新連線]**」。

3. 在[!UICONTROL 「無標題連線」]畫面中：

   在[!UICONTROL 「連線設定」]中為連線命名並提供說明。

   從[!UICONTROL 「資料設定」]的[!UICONTROL 「沙箱」]清單中選取正確沙箱，並從[!UICONTROL 「每日事件平均數」]清單中選取每日事件數。

   ![連線設定](./assets/cja-connections-1.png)

   選取&#x200B;**[!UICONTROL 「新增資料集」]**。

   在[!UICONTROL 新增資料集]的[!UICONTROL 選取資料集]步驟：

   - 選取您先前建立的資料集 (`Example dataset`) 和您要加入連線的任何其他資料集。

     ![新增資料集](./assets/cja-connections-2b.png)

   - 選取&#x200B;**[!UICONTROL 「下一步」]**。

   在[!UICONTROL 新增資料集]的[!UICONTROL 資料集設定]步驟：

   - 對於每個資料集：

     - 在 Adobe Experience Platform 中，從資料集結構描述中所定義的可用身分識別中選取[!UICONTROL 人員 ID]。

     - 從[!UICONTROL 「資料來源類型」]清單中選取正確的資料來源。 如果您指定&#x200B;**[!UICONTROL 「其他」]**，請為您的資料來源新增說明。

     - 根據您的偏好設定，設定&#x200B;**[!UICONTROL 匯入所有新資料]**&#x200B;和&#x200B;**[!UICONTROL 資料集回填現有資料]**。

     ![設定資料集](./assets/cja-connections-3b.png)

   - 選取&#x200B;**[!UICONTROL 「新增資料集」]**。

   選取&#x200B;**[!UICONTROL 「儲存」]**。

如需如何建立和管理連線，以及如何選取和合併資料集的詳細資訊，請參閱[連線概觀](../connections/overview.md)。

## 設定資料釋圖

資料檢視是特定於 Customer Journey Analytics 的容器，可讓您決定如何詮釋來自連線的資料。 它指定 Analysis Workspace 中可用的所有維度和量度，以及這些維度和量度從哪些欄取得資料。 資料檢視是為了在 Analysis Workspace 中報告資料而定義的。

若要建立資料釋圖，請執行以下操作：

1. 在Customer Journey Analytics UI中，選取頂端功能表中的&#x200B;**[!UICONTROL 資料檢視]** （可選擇從&#x200B;**[!UICONTROL 資料管理]**&#x200B;進行）。

2. 選取&#x200B;**[!UICONTROL 「建立新的資料檢視」]**。

3. 在[!UICONTROL 設定]步驟：

   從[!UICONTROL 「連線」]清單中選取您的連線。

   為連線命名，並 (可選) 提供說明。

   ![資料檢視設定](./assets/cja-dataview-1.png)

   選取&#x200B;**[!UICONTROL 「儲存並繼續」]**。

4. 在[!UICONTROL 元件]步驟：

   將您要納入的任何結構欄位和/或標準元件新增至[!UICONTROL 量度]或[!UICONTROL 維度]元件框。

   ![資料檢視元件](./assets/cja-dataview-2.png)

   選取&#x200B;**[!UICONTROL 「儲存並繼續」]**。

5. 在[!UICONTROL 設定]步驟：

   ![資料視圖設定](./assets/cja-dataview-3.png)

   保留設定原樣並選取&#x200B;**[!UICONTROL 「儲存並完成」]**。

請參閱[資料檢視總覽](../data-views/data-views.md)，以取得如何建立和編輯資料檢視、資料檢視中有哪些元件可供使用，以及如何使用區段和工作階段設定的詳細資訊。


## 設定專案

Analysis Workspace 是彈性的瀏覽器工具，可讓您根據資料快速建立分析及分享洞察。 您可以使用工作區專案合併資料元件、表格和視覺效果，進行分析並與貴組織的任何人分享。

若要建立專案，請執行以下操作：

1. 在Customer Journey Analytics UI中，選取頂端功能表中的&#x200B;**[!UICONTROL 專案]**。

2. 在左側導覽中選取&#x200B;**[!UICONTROL 「專案」]**。

3. 選取&#x200B;**[!UICONTROL 「建立專案」]**。

   ![工作區專案](./assets/cja-projects-1.png)

   選取&#x200B;**[!UICONTROL 「空白專案」]**。

   ![工作區 – 空白專案](./assets/cja-projects-2.png)

4. 從清單中選取您的資料釋圖。

   ![工作區選取資料檢視](./assets/cja-projects-3.png)。

5. 若要建立您的第一個報表，請在[!UICONTROL 面板]的[!UICONTROL 自由表格]上開始拖放維度和量度。 例如，拖曳 `Program Points Balance`和 `Page View` 做為量度 而 `email` 作為維度，快速概觀已造訪過您網站且屬於收集忠誠點數之忠誠計劃一部分的輪廓。

   ![工作區 – 第一份報告](./assets/cja-projects-5.png)

如需如何使用元件、視覺效果和面板建立專案和建立分析的詳細資訊，請參閱 [Analysis Workspace 概觀](../analysis-workspace/home.md)。

>[!SUCCESS]
>
>您已完成所有步驟。 首先定義您要收集哪些資料（結構描述），以及要將資料儲存在Adobe Experience Platform中的何處（資料集）。 接著，您在Edge Network上設定資料串流，確保可將資料轉送至該資料集。 接著，您定義並部署包含Adobe Experience Platform Web SDK擴充功能、資料元素和規則的標籤，從網站擷取資料，並將該資料傳送至資料流。 您已在 Customer Journey Analytics 中定義連線，以使用您的網站追蹤資料和其他資料。 您的資料釋圖定義可讓您指定要使用的維度和量度，最後，您建立了第一個可視覺化和分析資料的專案。
