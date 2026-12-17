---
title: Analysis Workspace中的矩陣視覺效果概觀
description: 瞭解Customer Journey Analytics Analysis Workspace中的矩陣視覺效果，包括它顯示的內容、何時使用，以及與其他視覺效果相較之下的結果。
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
source-wordcount: '1816'
ht-degree: 1%
---

# 矩陣概述 {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="矩陣"
>abstract="根據您選擇的量度，顯示兩個維度的維度專案如何重疊或相互關聯。"

<!-- markdownlint-enable MD034 -->

Analysis Workspace中的矩陣視覺效果可讓您檢視兩個維度的維度專案如何重疊或相互關聯。

一個維度的Dimension專案會顯示為列（沿Y軸），而另一個維度的維度專案則會顯示為欄（沿X軸）。 每個交集儲存格會根據您選擇的量度，顯示重疊資料或相互關聯資料。

例如，下列矩陣視覺效果顯示依國家/地區代碼的裝置名稱事件重疊計數。

* Dimension 1 （列維度）：裝置名稱

* Dimension 2 （欄維度）：國家/地區代碼

* 量度：事件

![矩陣概述](assets/matrix-overview.png)

## 主要功能

* **比較兩個不同的維度**：瞭解一個維度中的維度專案如何與另一個維度中的維度專案相關。

* **比較維度與本身**：瞭解相同維度中的維度專案如何相互關聯。

* **選擇要比較的維度專案**：依照預設，量度值最高的維度專案會包含在Matrix中。 或者，您可以搜尋要比較的特定維度專案。 如需詳細資訊，請參閱[建立矩陣視覺效果](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)。

* **重疊**：針對同時包含列維度專案和欄維度專案的使用者、工作階段或事件，檢視您選擇的量度值。 如需詳細資訊，請參閱[瞭解重疊計數和關聯強度](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)。

* **關聯**：檢視維度專案的趨勢程度，範圍從–1 （永遠相反方向移動）到+1 （永遠一起移動）。 如需詳細資訊，請參閱[瞭解重疊計數和關聯強度](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)。

* **熱度圖色彩**：儲存格色彩顯示重疊是高還是低，或是相關是正還是負，以及它的強度。 重疊和相關性有不同的調色盤。 如需詳細資訊，請參閱[瞭解重疊計數和關聯強度](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)。

## 潛在的洞察

### 重疊

當您建置矩陣視覺效果時，請選擇&#x200B;[!UICONTROL **重疊計數**]&#x200B;以找出維度專案在選取的容器中同時出現的位置。

| 洞察 | 範例 | 矩陣設定 |
|---------|----------|---------|
| 分析一起購買或檢視哪些產品。 | <ul><li>哪些產品是以相同順序一起購買？</li><li>哪些產品是同一群人檢視、新增至購物車或購買的任何組合？</li></ul> | 例如，在[設定矩陣視覺效果](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)時，您可以使用下列元件和值來檢視哪些產品是同一順序一起購買的：<ul><li>[!UICONTROL **矩陣型別**]： [!UICONTROL **重疊計數**]</li><li>[!UICONTROL **資料列維度**]： _產品名稱_</li><li>[!UICONTROL **資料行維度**]： _產品名稱_</li><li>[!UICONTROL **量度**]： _訂單_</li><li>[!UICONTROL **容器**]： [!UICONTROL **事件**]</li></ul><p>每個儲存格會顯示包含兩個產品的訂單數。</p><p>若要檢視相同人員與哪些產品組互動，請使用&#x200B;_人員_&#x200B;作為量度，[!UICONTROL **人員**]&#x200B;作為容器。 每個儲存格顯示在其任何活動中同時擁有這兩種產品的人數，例如檢視一種產品並購買另一種產品。</p> |
| 分析跨管道行為。 | <ul><li>每種行銷管道組合有多少人？</li><li>有多少人在相同工作階段中使用裝置或資料來源（例如行動電話和平板電腦）的每種組合？</li></ul> | 例如，在[設定矩陣視覺效果](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)時，您可以使用下列元件和值來檢視每個行銷管道組合有多少人員：<ul><li>[!UICONTROL **矩陣型別**]： [!UICONTROL **重疊計數**]</li><li>[!UICONTROL **列維度**]： _行銷管道_</li><li>[!UICONTROL **欄維度**]： _行銷管道_</li><li>[!UICONTROL **量度**]： _人員_</li><li>[!UICONTROL **容器**]： [!UICONTROL **人員**]</li></ul><p>每個儲存格分別顯示來自兩個行銷管道的人數。</p><p>您可以使用下列元件和值來檢視有多少人在相同工作階段中使用每種裝置或資料來源（例如同時使用手機和平板電腦）的組合：</p> <ul><li>[!UICONTROL **矩陣型別**]： [!UICONTROL **重疊計數**]</li><li>[!UICONTROL **資料列維度**]： _裝置_</li><li>[!UICONTROL **資料行維度**]： _裝置_</li><li>[!UICONTROL **量度**]： _人員_</li><li>[!UICONTROL **容器**]： [!UICONTROL **工作階段**]</li></ul> <p>每個儲存格會顯示在同一工作階段中同時使用兩部裝置的人數。</p> |
| 尋找兩個維度間的陣列和間隙。 | <ul><li>哪些行銷活動在某些區域表現良好，但在其他區域則否？</li><li>哪些內容型別在每種裝置型別上執行時效果最佳？</li></ul> | 例如，在[設定矩陣視覺效果](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)時，您可以使用下列元件和值來檢視哪些行銷活動在某些區域執行良好，但在其他區域則否：<ul><li>[!UICONTROL **矩陣型別**]： [!UICONTROL **重疊計數**]</li><li>[!UICONTROL **資料列維度**]： _行銷活動_</li><li>[!UICONTROL **資料行維度**]： _地區_</li><li>[!UICONTROL **量度**]： _訂單_</li><li>[!UICONTROL **容器**]： [!UICONTROL **工作階段**]</li></ul><p>每個儲存格會顯示包含行銷活動及區域的工作階段訂單。 比較行銷活動列中的儲存格，以檢視行銷活動執行良好或不良的區域。</p> |

{style="table-layout:auto"}

### 關聯

當您建置矩陣視覺效果時，選擇&#x200B;[!UICONTROL **關聯強度**]&#x200B;以尋找趨勢線一起移動或方向相反的維度專案。 您可以在視覺效果中的任何儲存格上按一下右鍵，以[檢視趨勢資料](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data)。

| 洞察 | 範例 | 矩陣設定 |
|---------|----------|---------|
| 依管道比較行銷支出，例如您在[Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/zh-hant/docs/marketing-campaign-analytics/using/overview)中使用的支出資料。 | <ul><li>哪些行銷管道的支出金額會一起呈現趨勢？ 這可協助您瞭解假期行銷活動期間，電視和付費社交支出是否同時增加？</li><li>哪些色版具有獨立於其他色版移動或反向移動的花費？ 這可協助您瞭解以下問題：當您將預算從電視轉移到付費社交時，電視支出是否隨著付費社交支出增加而下降？</li></ul> | 例如，在[設定矩陣視覺效果](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)時，您可以使用下列元件和值來檢視哪些行銷管道的支出金額具有共同趨勢：<ul><li>[!UICONTROL **矩陣型別**]： [!UICONTROL **相互關聯強度**]</li><li>[!UICONTROL **列維度**]： _行銷管道_</li><li>[!UICONTROL **欄維度**]： _行銷管道_</li><li>[!UICONTROL **量度**]： _支出_</li></ul><p>每個儲存格會顯示這兩個行銷管道從–1到+1趨勢的支出緊密程度。</p> |
| 比較頁面或產品的趨勢。 | <ul><li>哪些頁面的頁面檢視呈共同趨勢？ 這可協助您瞭解以下問題，例如，當新產品頁面的頁面檢視在啟動後上升，該產品常見問答集的頁面檢視是否也會上升？</li><li>哪些產品的銷售量有相同的趨勢，而哪些產品的銷售量有相反的趨勢？ 這能協助您瞭解新款手機銷量何時上升、舊款手機銷量是否下降等問題？</li></ul> | 例如，在[設定矩陣視覺效果](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)時，您可以使用下列元件和值來檢視哪些頁面的頁面檢視具有共同趨勢：<ul><li>[!UICONTROL **矩陣型別**]： [!UICONTROL **相互關聯強度**]</li><li>[!UICONTROL **資料列維度**]： _頁面_</li><li>[!UICONTROL **資料行維度**]： _頁面_</li><li>[!UICONTROL **量度**]： _頁面檢視次數_</li></ul><p>每個儲存格會顯示兩個頁面的頁面檢視趨勢（從–1到+1）的緊密程度。</p> |
| 尋找共用的外部影響，例如季節性或行銷活動。 Dimension專案可以一起趨勢，即使它們很少一起發生。 | <ul><li>哪些產品的銷售額會同時上升和下降，即使它們很少一起購買？ 這能協助您瞭解夏季防曬霜和泳衣的銷售是否均有所上升等問題？</li></ul> | 例如，在[設定矩陣視覺效果](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)時，您可以使用下列元件和值來檢視哪些產品的銷售額會同時上升和下降：<ul><li>[!UICONTROL **矩陣型別**]： [!UICONTROL **相互關聯強度**]</li><li>[!UICONTROL **資料列維度**]： _產品名稱_</li><li>[!UICONTROL **資料行維度**]： _產品名稱_</li><li>[!UICONTROL **量度**]： _收入_</li></ul><p>每個儲存格會顯示這兩種產品的收入在–1到+1之間的趨勢程度。 很少一起購買的產品之間的強烈關聯性可能表示共同的外部影響，例如季節性。</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## 在「矩陣」、「自由表格」、「文氏圖表」或「散佈圖」視覺效果之間選擇

矩陣視覺效果與[使用自由格式表格](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md)中的多個維度欄、[Venn視覺效果](/help/analysis-workspace/visualizations/venn.md)和[散佈視覺效果](/help/analysis-workspace/visualizations/scatterplot.md)具有相似性。 所有這些視覺效果都會顯示元件間的關聯性，但它們使用的元件及顯示結果的方式有所不同。

### 何時使用每個視覺效果

選擇最適合您分析的視覺效果：

| 視覺效果 | 何時使用 |
| --- | --- |
| **矩陣** | 對於指定的量度，檢視一個維度中的每個維度專案與另一個維度中的每個維度專案之間的關聯性，包括差距和一起走向的維度專案。<p>![顯示來自2個維度之維度專案格線的矩陣視覺效果](assets/matrix-overview.png){width="600"}</p> |
| **具有多個維度資料行的自由表格** | 您最多可以新增5個維度做為自由表格中的個別欄。 顯示在表格同一列中的Dimension專案會串連。 將任意數量的量度新增至表格，以檢視每個串連維度專案的量度資料。 篩選、排序及新增劃分至串連的維度專案。<p>![具有多個維度欄的自由格式表格，其中每一列會合併每個維度中的一個維度專案](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **文氏圖表** | 若為單一量度，最多可檢視3個區段的重疊。<p>顯示3個區段重疊的![文氏圖表視覺效果](../assets/venn.png){width="600"}</p> |
| **散佈圖** | 比較兩個或三個量度的維度專案，以找出模式和離群值。<p>按2個量度繪製維度專案的![散佈圖視覺效果](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### 了解差異性

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| 函數 | 矩陣 | 自由表格中的多個維度欄 | 文氏圖表 | 散佈圖 |
| --- | --- | --- | --- | --- |
| **使用的元件** | 2個維度；1個量度<p>比較2個維度或1個維度的維度專案。</p> | 最多5個維度；任何量度數量<p>出現在相同列中的Dimension專案會串連，且行為類似於單一維度專案。 串連的列會依據其量度值進行比較。</p> | 最多3個區段；1個量度<p>比較區段之間的重疊。</p> | 1個維度；最多3個量度<p>比較各量度的維度專案。</p> |
| **容器** | 在視覺效果中設定：「人員」（預設）、「工作階段」或「事件」<p>Dimension專案重疊時，僅限相同人員、相同工作階段或相同事件中出現兩個專案時。 對於「人員」和「工作階段」，維度專案可以任何順序發生。 每個儲存格的運作方式都像是包含容器內兩個維度專案的區段。</p><p>僅適用於重疊計數。</p> | 無容器設定<p>每一列會結合套用至相同事件的維度專案。 您選擇的量度（例如「人員」或「工作階段」）會決定要計算哪些專案。</p> | 在每個區段中設定<p>每個區段都使用自己的[容器](/help/components/segments/seg-overview.md#containers) （人員、工作階段或事件）。 此量度會決定每個重疊中會計入哪些專案。</p> | 無容器設定<p>您選擇的量度會決定要計算哪些專案。</p> |
| **配置** | 格線，類似樞紐分析表<p>一個維度的Dimension專案是列，另一個維度的維度專案是欄。</p> | 清單<p>每一列會結合每個維度欄中的一個維度專案。</p> | 重疊的圓形 | X軸和Y軸上的點 |
| **顯示重疊** | 是<p>顯示列中每個維度專案與欄中每個維度專案之間的重疊。</p><p>建立矩陣時選擇&#x200B;**[!UICONTROL 重疊計數]**。</p> | 是<p>顯示每個維度專案組合的量度，每一列顯示一個組合。</p> | 是<p>顯示區段之間的重疊。</p> | 否 |
| **顯示相互關聯** | 是，在維度專案之間<p>以從–1 （相反方向）到+1 （一起）的縮放顯示維度專案在一段時間內的趨勢程度。</p><p>建立矩陣時選擇&#x200B;**[!UICONTROL 關聯強度]**。</p> | 否 | 否 | 是，在量度之間<p>顯示量度彼此的關係。 每個點都是由最多3個量度繪製的維度專案。</p> |

{style="table-layout:auto"}

