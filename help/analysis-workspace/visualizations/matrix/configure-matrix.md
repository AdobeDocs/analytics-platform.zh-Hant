---
title: 在Analysis Workspace中設定矩陣視覺效果
description: 瞭解如何在Customer Journey Analytics Analysis Workspace中設定矩陣視覺效果，包括其元件、顯示選項和設定。
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '2077'
ht-degree: 11%
---

# 設定矩陣視覺效果

矩陣視覺效果是值的網格，可顯示來自兩個維度的維度專案如何重疊或相互關聯。 每個儲存格會顯示列維度專案與欄維度專案的交集。

![矩陣視覺效果](assets/matrix-overview.png)

## 矩陣概觀

請參閱[矩陣概述](/help/analysis-workspace/visualizations/matrix/matrix.md)，以進一步瞭解矩陣視覺效果，包括：

* 主要功能

* 潛在的洞察

* 矩陣、自由表格、文氏圖表和散佈圖視覺效果之間的差異

## 建立矩陣視覺效果

1. 新增空白面板至您的專案，選取左側邊欄中的&#x200B;[!UICONTROL **視覺效果**]&#x200B;圖示，然後將&#x200B;[!UICONTROL **矩陣**]&#x200B;視覺效果拖曳至面板。<!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   或

   以[視覺效果概述](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)的[將視覺效果新增至面板](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel)區段中所述的任何方式新增矩陣視覺效果。

   <!-- add screenshot of the Matrix configuration fields -->

1. 指定下列資訊以設定矩陣視覺效果。 如需設定範例，請參閱[矩陣概述](/help/analysis-workspace/visualizations/matrix/matrix.md)中的[潛在見解](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)。

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **矩陣型別**] | 矩陣視覺效果顯示重疊計數或關聯強度。 部分設定僅適用於一種型別。<ul><li>[!UICONTROL **重疊計數**]：每個儲存格會顯示列維度專案與欄維度專案重疊的程度，做為所選量度的值。</li><li>[!UICONTROL **相互關聯強度**]：每個儲存格會顯示列維度專案與欄維度專案在所選量度內隨時間趨勢變化的緊密程度。</li></ul><p>如需詳細資訊，請參閱[瞭解重疊計數和關聯強度](#understand-overlap-count-and-correlation-strength)。</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **列維度**] | 其專案在矩陣中顯示為列的維度。 |
   | [!UICONTROL **資料行維度**] | 其專案在矩陣中顯示為欄的維度。 <p>如果您為列維度和欄維度選取相同的維度，矩陣視覺效果會將維度專案相互比較。 例如，如果兩個維度都是&#x200B;_裝置型別_，則每個儲存格會顯示兩個裝置型別之間的重疊或相互關聯，例如&#x200B;_行動電話_&#x200B;和&#x200B;_平板電腦_。 對角線上方和下方的值會彼此映象。</p> |
   | [!UICONTROL **量度**] | 每個儲存格為其列維度專案和欄維度專案的組合顯示的量度。<ul><li>**重疊計數：**&#x200B;針對同時具有列維度專案和欄維度專案的人員、工作階段或事件（視容器而定）計算量度。 若使用「人員」或「工作階段」容器，這會包括這些人員或工作階段的所有事件，包括含有其他維度專案的事件。 若要計算人員或工作階段本身，請選擇&#x200B;_人員_&#x200B;或&#x200B;_工作階段_。</li><li>**關聯強度：**&#x200B;每個維度專案的量度會隨著時間而改變。</li></ul><p>如需詳細資訊，請參閱[瞭解重疊計數和關聯強度](#understand-overlap-count-and-correlation-strength)。</p> |
   | [!UICONTROL **容器**]<p>僅適用於重疊計數</p> | 此容器可決定列維度專案與欄維度專案之間的重疊範圍。 每個儲存格的運作方式均類似同時具有維度專案的人員、工作階段或事件區段，且顯示該區段選定量度的值。 (如果您的容器名稱與下方顯示的預設名稱不同，則這些是在您的資料釋圖中自訂的名稱。)<ul><li>**人員：** （預設）同一位人員以任意順序並跨任意數量工作階段時，列維度專案和欄維度專案會重疊。 例如，同一人檢視或購買的產品。</li><li>**工作階段：**&#x200B;列維度專案與欄維度專案在同一工作階段中，依任何順序發生重疊時。 例如，在相同工作階段中檢視的產品。</li><li>**事件：**&#x200B;當列維度專案與欄維度專案都發生在相同事件時，兩者會重疊。 例如，以相同順序購買的產品。</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. （選用）選擇以列或欄顯示的維度專案。 依預設，矩陣視覺效果會顯示所選量度具有最高值的維度專案。 若要改為顯示特定維度專案，或僅顯示符合搜尋的維度專案，請執行下列動作：

   1. Select [!UICONTROL **列維度**]&#x200B;欄位或&#x200B;[!UICONTROL **欄維度**]&#x200B;欄位旁的&#x200B;**篩選器**&#x200B;圖示![篩選器](/help/assets/icons/Filter.svg)。 選取維度後，圖示隨即顯示。 時間維度無法使用，例如&#x200B;_天_&#x200B;或&#x200B;_周_。

   1. 在&#x200B;[!UICONTROL **搜尋**]&#x200B;對話方塊中，在&#x200B;[!UICONTROL **搜尋字詞或片語**]&#x200B;中輸入字詞或片語。

      若要依多個條件搜尋，或一律排除特定維度專案，請選取&#x200B;[!UICONTROL **顯示進階**]。 進階選項與您篩選自由表格時的選項相同。 如需詳細資訊，請參閱[將簡單或進階篩選套用至資料表](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table)。

      若要顯示特定維度專案，請為每個維度專案新增一個&#x200B;[!UICONTROL **等於**]&#x200B;條件，然後選取&#x200B;[!UICONTROL **如果符合[!UICONTROL **&#x200B;符合&#x200B;**]的任何條件**]。

   1. 選取&#x200B;[!UICONTROL **「套用」**]。

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. （選用）變更下列任一設定：

   | 欄位 | 函數 |
   |---------|----------|
   | [!UICONTROL **列限制**] | 矩陣視覺效果顯示的最大列數。 預設值為10，最大值為25。 |
   | [!UICONTROL **重疊調色盤**]<p>僅適用於重疊計數</p> | 顯示[重疊計數](#understand-overlap-count-and-correlation-strength)之儲存格的色階。 |
   | [!UICONTROL **相互關聯調色盤**]<p>僅適用於關聯強度</p> | 顯示[關聯強度](#understand-overlap-count-and-correlation-strength)之儲存格的色階。 負關聯和正關聯使用不同的顏色。 |
   | [!UICONTROL **相互關聯粒度**]<p>僅適用於關聯強度</p> | 用於計算[關聯強度](#understand-overlap-count-and-correlation-strength)的時間粒度。 依預設，會選取最符合面板日期範圍的粒度。 您可以選取不同的詳細程度。 <p>可以使用下列粒度：</p><ul><li>[!UICONTROL **小時**]：日期範圍的預設值為7天或更少</li><li>[!UICONTROL **天**]：超過7天（最長3個月）的日期範圍的預設值</li><li>[!UICONTROL **周**]：超過3個月的日期範圍預設值，最多1年</li><li>[!UICONTROL **月**]：超過1年的日期範圍預設值</li></ul><p>如需詳細程度如何影響相互關聯的詳細資訊，請參閱[瞭解重疊計數和相互關聯強度](#understand-overlap-count-and-correlation-strength)。</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **對角儲存格值**] | 矩陣視覺效果如何顯示維度專案與其自身相遇的儲存格。 此設定僅在列維度和欄維度相同時可用。<ul><li>**[!UICONTROL 顯示]：**&#x200B;顯示值。</li><li>**[!UICONTROL 虛線]：**&#x200B;顯示虛線而非值。</li><li>**[!UICONTROL 空白]：**&#x200B;將儲存格保留空白。</li></ul> |

1. 選取「[!UICONTROL **建置**]」。

   <!-- add screenshot -->

1. 繼續下列章節，[瞭解重疊計數與關聯強度](#understand-overlap-count-and-correlation-strength)。

## 瞭解重疊計數和關聯強度

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="重疊計數與關聯強度"
>abstract="<p>**重疊計數**&#x200B;是同時具有列維度項目和欄維度項目之人員、工作階段或事件 (視容器而定) 的選取量度值。 針對人員和工作階段，這包括其所有事件，而不僅僅是具有這兩個維度項目的事件。</p><p>**相互關聯強度**&#x200B;是線性相互關聯，介於–1到+1之間，表示兩個維度專案在量度上隨著時間一起移動的緊密程度。 值為 +1 表示它們一起上升和下降，0 表示沒有關係，而 –1 表示它們向相反方向移動。 關聯強度與重疊分開計算，因此重疊較少的維度項目仍可具有強大的關聯。</p>"

<!-- markdownlint-enable MD034 -->

當您[建置矩陣視覺效果](#build-a-matrix-visualization)時，您可以選擇它在&#x200B;[!UICONTROL **矩陣型別**]&#x200B;欄位中顯示重疊計數或關聯強度。

* [!UICONTROL **重疊計數**]：顯示所選容器內每個資料列維度專案與每個資料行維度專案的重疊程度。 每個儲存格會顯示同時具有列維度專案和欄維度專案的人員、工作階段或事件（視容器而定）的所選量度值。 若使用「人員」或「工作階段」容器，這會包括這些人員或工作階段的所有事件，包括含有其他維度專案的事件。 若要變更哪些人員、工作階段或事件會計為重疊，請變更&#x200B;[!UICONTROL **容器**]&#x200B;設定。 如需詳細資訊，請參閱[建立矩陣視覺效果](#build-a-matrix-visualization)。

* [!UICONTROL **關聯強度**]：顯示每個列維度專案與每個欄維度專案在所選量度的面板日期範圍內一起移動的緊密程度，為從–1到+1的線性關聯。 值為+1表示兩個維度專案總是一起上升和下降，0表示沒有關係，而–1表示它們總是以相反的方向移動。 關聯強度與重疊分開計算，因此重疊較少的維度專案仍可具有強大的關聯。<!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  相互關聯是使用在&#x200B;[!UICONTROL **相互關聯粒度**]&#x200B;設定中選取的時間詳細程度來計算，這會影響結果。 例如，每日資料的波動通常會高於每月的資料，因此相同的兩個維度專案可能會顯示與日詳細程度的相關性較弱，而與月詳細程度的相關性較強。 依預設，詳細程度是以面板日期範圍為基礎，因此變更日期範圍也可以變更相互關聯強度。 若要檢視不同詳細程度的相互關聯，請變更&#x200B;[!UICONTROL **相互關聯詳細程度**]&#x200B;設定。 如需詳細資訊，請參閱[編輯矩陣設定](#edit-the-matrix-settings)。

矩陣視覺效果右上角的圖例會顯示色彩比例：低到高表示重疊計數，或負(-1)到正(+1)表示關聯強度。

如需設定範例，請參閱[矩陣概述](/help/analysis-workspace/visualizations/matrix/matrix.md)中的[潛在見解](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)。

## 檢視深入分析

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

矩陣視覺效果底部的insight卡片會說明矩陣資料中的顯著模式。

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

若要檢視深入分析：

1. 在矩陣視覺效果中，檢視視覺效果底部的insight卡。

1. 使用insight卡上的箭頭，逐頁瀏覽可用的深入分析。

## 編輯矩陣設定

建置矩陣視覺效果後，您可以變更其設定，例如矩陣型別、維度、量度或容器。

若要編輯矩陣設定：

1. 在矩陣視覺效果中，選取視覺效果頂端子標題旁的&#x200B;**編輯**&#x200B;圖示![編輯](/help/assets/icons/Edit.svg)。 副標題會摘要目前設定，例如量度和維度。

1. 變更[建置矩陣視覺效果](#build-a-matrix-visualization)中說明的任何設定。

1. 選取「[!UICONTROL **建置**]」。

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## 檢視趨勢資料

您可以在[線條視覺效果](/help/analysis-workspace/visualizations/line.md)中檢視儲存格的趨勢資料。 折線圖視覺效果會顯示所選量度在面板日期範圍內的變化。 顯示的行視矩陣是否顯示[重疊計數或關聯強度](#understand-overlap-count-and-correlation-strength)而定。

若要檢視趨勢資料：

1. 在矩陣視覺效果中，以滑鼠右鍵按一下您要檢視趨勢資料的儲存格。

1. 選取「[!UICONTROL **趨勢**]」。

   在面板中，在矩陣視覺效果的上方新增線條視覺效果：

   * [!UICONTROL **重疊計數**]：單行顯示選取的量度，此量度是同時依列維度專案和欄維度專案篩選。

   * [!UICONTROL **關聯強度**]：兩行顯示選取的量度，一行用於列維度專案，另一行用於欄維度專案。 比較這兩條線以瞭解兩個維度專案的趨勢結合程度。

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## 在「文氏圖」視覺效果中檢視重疊

您可以在[Venn視覺效果](/help/analysis-workspace/visualizations/venn.md)中檢視儲存格的列維度專案與欄維度專案之間的重疊。

如需關於何時使用矩陣視覺效果或文氏圖表視覺效果的詳細資訊，請參閱[矩陣概觀](/help/analysis-workspace/visualizations/matrix/matrix.md)中的[選擇矩陣、自由表格、文氏圖表或散佈圖視覺效果](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations)。

若要在「文氏圖」視覺效果中檢視重疊：

1. 在矩陣視覺效果中，用滑鼠右鍵按一下要檢視重疊的儲存格。

1. Select [!UICONTROL **以Venn**]&#x200B;顯示。

   「文氏圖」視覺效果會新增至面板。 一個圓代表列尺寸專案，另一個圓代表欄尺寸專案。 文氏圖表視覺效果使用與矩陣視覺效果相同的量度。<!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## 套用劃分

您可以依其他維度劃分儲存格的資料，以檢視哪些維度專案對儲存格值有貢獻。

若要套用劃分，請執行下列動作：

1. 在矩陣視覺效果中，以滑鼠右鍵按一下您要套用劃分的儲存格。

1. 選取「[!UICONTROL **劃分**]」。

1. 選取要用於劃分的維度。

   劃分維度的排名最前維度專案會顯示在新的自由表格中。<!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## 建立區段

您可以建立以儲存格的列維度專案和欄維度專案為基礎的區段。 區段建立後，您就可以在 Analysis Workspace 的任何位置使用。

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

若要建立區段：

1. 在矩陣視覺效果中，以滑鼠右鍵按一下您要用來建立區段的儲存格。

1. Select [!UICONTROL **建立區段**]。

   「區段產生器」隨即開啟。 在&#x200B;[!UICONTROL **Definition**]&#x200B;區段中，區段定義是根據您所選取儲存格的列維度專案和欄維度專案所建立。

1. 指定區段的標題，並進行任何其他變更。 如需建立區段的更多資訊，請參閱[區段產生器](/help/components/segments/seg-builder.md)。

1. 選取「[!UICONTROL **儲存**]」，儲存區段。

## 建立客群

您可以根據儲存格的列維度專案和欄維度專案，建立儲存格中包含之人員的對象。

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

若要建立客群：

1. 在矩陣視覺效果中，以滑鼠右鍵按一下您要建立對象的儲存格。

1. Select [!UICONTROL **建立對象**]。

1. 繼續建立和發佈客群，如[建立和發佈客群](/help/components/audiences/publish.md)中所述。


