---
title: 版本 12.2
description: 版本 12.2 的發行說明
helpx_description: "Substance 3D Painter"
source-git-commit: e99584a9408ca079027ca196c7be434d3e73fc76
workflow-type: tm+mt
source-wordcount: '2330'
ht-degree: 0%
---

# 版本 12.2

**Substance 3D Painter 12.2** 帶來改良版的多邊形填充工具，支援循環選取、烘焙時可使用籠子繪製、視窗中的材質集高亮功能，以及可即時渲染的不依賴順序透明功能。

發行日期： **2026 年 10 月 21 日**

## 主要特色

### 改良的多邊形填色

![](../assets/v12-2/v12_banner_polygonfill.jpg)

**多邊形填滿**&#x200B;工具已重新設計，新增介面及多邊形迴圈的新選取模式。此工具現在也支援帶有不透明度控制的混合模式，並能同時處理多個通道。 選取範圍同時處理遮擋，這代表鏡頭隱藏的多邊形會被忽略。

* **改良介面**

  **屬性視窗中的****多邊形填色**&#x200B;設定已重新調整，以更易操作。選項現在以按鍵排的形式顯示，讓切換模式更為快速。 新的提示圖示說明了每種模式的運作方式。

  ![](../assets/v12-2/v12_polyfill_panel.png)

* **新增選取模式**

  選取模式&#x200B;**列新增**&#x200B;了兩個專門用於多邊形迴圈的模式：

  ![](../assets/v12-2/v12_polyfill_selection_mode.png)

  * **多邊形迴圈填滿**：此模式只需點擊一次即可填滿整個四邊形迴圈。 拖曳時按住 **Alt** 也會將選取範圍向相反方向延伸。

    ![](../assets/v12-2/v12_polygon_fill_loop_mode.gif)

  * **部分多邊形迴圈填色**：此模式僅填充迴圈的一部分，沿迴圈拖曳可延長選取範圍。 拖曳時，箭頭會顯示選取範圍兩側的拓撲流，以協助預測意外路徑變更。 游標旁的工具提示顯示兩個軸上已選取的多邊形數量。 拖曳時按住 **Alt** 也會將選取範圍向相反方向延伸。

    ![](../assets/v12-2/v12_polygon_fill_quad_mode.gif)

  按住 **Shift + A** 也會暫時切換到 **任何選取模式中的多邊形迴圈填充** 。 如果在滑鼠按鈕之前先放開快捷鍵，選取會持續到滑鼠按鈕放開為止。

* **填補模式切換選取模式**

  **填滿模式**&#x200B;選項不適用於&#x200B;**多邊形迴圈填滿**&#x200B;和&#x200B;**部分多邊形迴圈填色**&#x200B;模式。因此，選擇填補模式會自動將選取模式切換 **回主模式** 。

  ![](../assets/v12-2/v12_polygon_fill_selection_incompatible.gif)

* **新增 Hit-test 選項**

  新的 **「命中測試** 」選項會控制選取區域中包含哪些多邊形。 由於預設啟用「僅&#x200B;**可見多邊形」選項，現在丟棄非可見多邊形成為預設行為**。停用此選項會恢復先前透過網格填充的行為。

  可用的選項包括：

  * **交集**：（預設）若多邊形的任何部分位於選取區域內或與其邊緣相交，則該多邊形會被填滿。
  * **包含中心**：只有當多邊形的中心點位於選取區域內時，方會被填充。
  * **僅**&#x200B;可見多邊形：若啟用，此選項僅填充目前攝影機視圖中可見的多邊形。 因此，遮蔽與背向幾何體會被忽略。

  ![](../assets/v12-2/v12_polygonfill_hit.png)

* **混合模式與透明度**

  **多邊形填滿**&#x200B;工具現在支援所有混合模式，且與圖層堆疊中可用的模式相同。例如， **線性閃避（加** ）會把數值加到現有的，而不是替換它們。 除了不透明度滑桿外，這些模式也可在屬性&#x200B;****&#x200B;視窗的新&#x200B;**混合**&#x200B;區段中使用。****&#x200B;在材質&#x200B;**模式中**，混合模式會套用於材料區段中啟用&#x200B;****&#x200B;的所有通道。

  ![](../assets/v12-2/v12_polyfill_blending.png)

* **一次填滿多個頻道**

  **多邊形填滿**&#x200B;工具不再侷限於單一通道。在材料&#x200B;**區段啟用**&#x200B;的所有通道屬性現在都能在一個動作中設定並填寫。

  ![](../assets/v12-2/v12_polygonfill_material.png)

* **與對稱相容**

  **多邊形迴圈填色** 和 **部分多邊形迴圈填色** 也適用於對稱性。 單點即可配合鏡像對稱（不過徑向對稱可能不太可靠）。

  ![](../assets/v12-2/v12_polygon_fill_symmetry.gif)

* **恢復上一筆劃**

  **「繼續前一筆劃**」快速鍵（保持 **A** 鍵）現在可搭配&#x200B;**多邊形填色**&#x200B;工具使用，涵蓋混合模式與透明度。

  ![](../assets/v12-2/v12_polygon_fill_resume_a_shortcut.gif)

* **在材質集之間提供更清晰的回饋**

  線框現在只會顯示在目前的材質集上，並在選取範圍變更時即時更新。 從另一個貼圖集懸停幾何體時，現在會顯示禁止的游標，表示相關幾何體無法被填滿。

  ![](../assets/v12-2/v12_polygonfill_wireframe.png)

>[!NOTE]
>
> 欲了解更多關於多邊形填滿工具的&#x200B;**資訊，請參閱[專門的文件頁面](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/painting/paint-tools/polygon-fill)。**

### 烘焙模式中的新籠子上色

![](../assets/v12-2/v12_banner_cagepaint.jpg)

新的 **籠子繪製模式** 是每個像素的籠子偏移，可以套在全域距離偏移之上。 這表示籠子現在可以透過直接在網格上繪色來調整。 高多邊形網格延伸到籠子外的區域，可以更容易在局部修正。

* **籠子偏移的新塗裝**

  烘焙模式中的新 **「繪畫籠** 」按鈕現在會切換到籠子繪畫模式。 在此模式下 **，可以使用「繪圖**」、「 **橡皮擦**」和 **「多邊形填滿** 」工具來調整與低多邊形網格之間的籠距。

  ![](../assets/v12-2/v12_cage_painting_button.png)

  這是透過繪製中間材質來完成的。 這個材質會在烘焙時作為籠子網格的偏移。 這與斜繪過程&#x200B;**類似**。

  頂端工具列中的 **Strength** 參數會設定描邊所套用的偏移值。 通常 **的大小**、 **流量**、 **筆劃不透明度**&#x200B;與 **間距** 控制項也可用，以及 **反轉數值** 按鈕。 同時也支援對稱性。

  ![](../assets/v12-2/v12_cage_toolbar.png)![](../assets/v12-2/v12_cage_painting_demo.gif)

* **使用多邊形填滿來選取並填滿整個網格部分**

  **多邊形填滿**&#x200B;工具可以一次調整部分或完整子物件的籠距。點擊元素會開啟一個浮動工具列，並配有 **籠子強度** 滑桿。 此滑桿會根據頂端工具列設定的值，即時調整籠子大小。 接著會在偏移上方加上塗裝的偏移。

  ![](../assets/v12-2/v12_cage_painting_polygon_fill.gif)

* **視覺化視窗中的籠位移量**

  進入籠子繪製模式會將視窗切換到新的檢視模式。 在此模式下，偏移會以綠色覆蓋顯示在籠子上方。 籠子也會被變形，以呈現烘焙過程中所使用的籠網。

  ![](../assets/v12-2/v12_cage_visualization.png)

  透過烘焙視覺化&#x200B;**面板可控制**&#x200B;部分設定：**籠**&#x200B;子區段控制&#x200B;**籠子表面**&#x200B;與&#x200B;**籠子線框**&#x200B;顯示器及其不透明度。它同時具備 **偏移格線透明度** 和 **偏移著色強度**。

  ![](../assets/v12-2/v12_cage_baking_panel.png)

* **情境工具列中的混合模式**

  為了方便使用，幾種混合模式直接在情境工具列內可用。 它們可以用來更輕鬆地調整籠子的偏移量，特別是用來增加或減掉偏移量。

  可用的模式包括：

  * **正常**：將現有的偏移量替換為描邊值。
  * **「Lighten （Max）**」：保留筆劃的較高值與現有偏移值。
  * **線性迴避（新增）：**（預設）將描邊值加到現有的偏移量上。

  ![](../assets/v12-2/v12_cage_blending.png)

  透過多邊形填色&#x200B;**，可透過視窗中的右鍵選單使用**&#x200B;更多混合模式。

* **新增籠子與斜角繪畫的重設選單**

  斜度和籠子塗裝模式現在都有新選單可以重置設定。 可用的選項包括：

  * **重設籠狀/傾斜參數**：將 UI 參數重設為其預設值。
  * **清除所有籠狀/斜線塗色筆劃**：擦除籠狀或斜線繪製所用的紋理。
  * **重置並清除全部**：結合重置介面和擦除籠狀/斜紋理。

  ![](../assets/v12-2/v12_cage_reset_menu.png)

>[!NOTE]
>
> 想了解更多烘焙相關資訊，請參閱 [專門的說明文件頁面](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/baking/baking)。

### 視窗中的新材質集高亮顯示

![](../assets/v12-2/v12_banner_texturesets.jpg)

新的高亮行為現在可以幫助辨識 3D 視窗中哪些幾何體與材質集或 **UV 圖塊**&#x200B;相關聯&#x200B;**。**

* **從材質集清單中選取**

  在「貼圖集」 **清單** 中將某個項目移標時，現在會在視口中標示其幾何體，無論是貼圖集還是 UV 圖塊。 這讓您很容易辨識網格中哪一部分屬於每個貼圖集。

  ![](../assets/v12-2/v12_texture_set_hover.gif)

* **從視窗高亮**

  按住 **Ctrl/Cmd + Alt** 在模型上方，會在游標下方高亮顯示紋理集的幾何形狀。 當按下滑鼠左鍵或平移時，高亮會被隱藏，放開修飾鍵後又會回復。

* **提供繪畫與烘焙模式**

  高光在繪畫和烘焙模式中都能使用。 在烘焙模式中，已停用的材質集在高亮時會以灰色顯示。

### 新秩序無關透明度

![](../assets/v12-2/v12_banner_oit.jpg)

即時視窗現已支援不依賴順序的透明度。 它能消除當多個透明或半透明表面重疊時可能出現的排序瑕疵與閃爍現象。

* **顯示設定中的新增選項**

  **「順序無關透明度**」選項可在「顯示設定&#x200B;**」的**「渲染設定&#x200B;**」區段中啟用**。預設為停用此功能，以避免影響效能。

  ![](../assets/v12-2/v12_oit_settings.png)

  啟用新設定前與啟用後：

  ![](../assets/v12-2/v12_oit_comparison.gif)

* **效能控制**

  **排序容量**&#x200B;參數控制每個像素可排序透明圖層的平均數量。較高的數值能提升複雜場景中的透明度品質，但會佔用更多記憶體並降低效能。 可用的選項包括：

  * **低（1倍）。**
  * **中等（2倍）。**
  * **高（4倍）（** 預設）
  * **非常高（8次）**
  * **Ultra（16x）**

### 其他改進

![](../assets/v12-2/v12_banner_misc.jpg)

本版本新增了更多功能與改進：

* **重新整理的顯示設定**

  顯示設定&#x200B;**視窗的**&#x200B;參數已重新組合並重新排序，因此面板更易瀏覽。設定現在 **分為環境設定**、 **相機設定**、 **後期效果**、 **渲染設定**&#x200B;和 **視覺化設定**。 視窗頂端有一排按鈕，讓你可以直接跳到每個群組。

  ![](../assets/v12-2/v12_display_settings_groups.png)

* **使用筆觸進行加法混合**

  筆刷設定現在新增了加法混合模式。 在此模式下，筆劃會在同一圖層中相加，而非互相取代。 這不僅限於印章內的筆劃。 使用此新模式，可以加色，或透過新增或移除數值來雕塑高度通道。

  ![](../assets/v12-2/v12_stamps_blending.png)

* **新的 UV 鄰居引擎地圖**

  `mesh_uv_neighbor`新增了 Substance 材質與濾波器的引擎地圖輸入。它作為 UV 平流紋理，用來尋找 UV 島接縫的另一側。 它的紅通道和綠色通道儲存用來穿越 UV 縫隙到達鄰近像素的紫外線平流。

  如需更多關於這些引擎貼圖的資訊，請參閱 [專門的文件頁面](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/content/creating-custom-effects/mesh-based-input)。

## 發行說明

### 12.2.1

發行日期： **2026/12/08**

摘要： **小規模發行**

**補充：**

* &amp;lbrack;烘焙&amp;rbrack; 高多邊形匹配錯誤視覺化使用 Match-by-Name
* &amp;lbrack;效能&amp;rbrack; 當 Painter 閒置或失焦時重組 GPU 記憶體

**已修正：**

* &amp;lbrack;Crash&amp;rbrack; 匯出帶有相機名稱特殊符號的網格可能會導致當機
* &amp;lbrack;當機&amp;rbrack;&amp;lbrack;已儲存搜尋&amp;rbrack;在選取已儲存查詢時展開函式庫清單
* &amp;lbrack;Crash&amp;rbrack; 刪除包含特定圖層堆疊的圖層
* 在單一 UV 島上繪製時的烘焙與籠子幾何孔洞
* &amp;lbrack;烘焙&amp;rbrack;從繪圖籠模式切換到自動模式時籠子會消失
* &amp;lbrack;Mac&amp;rbrack;&amp;lbrack;烘焙&amp;rbrack; 烘焙模式視窗中帶有籠子塗色的效能問題
* &amp;lbrack;專案&amp;rbrack;即使專案未被修改，關閉時仍會出現「儲存」彈出視窗
* &amp;lbrack;視窗&amp;rbrack;烘焙模式視窗底部的游標延遲
* &amp;lbrack;引擎&amp;rbrack; GPU 裝置在重新計算特定層堆疊時遺失
* &amp;lbrack;Mac&amp;rbrack;&amp;lbrack;OpenPBR&amp;rbrack; 視圖口中具有特定次表面半徑縮放值的紋理瑕疵
* &amp;lbrack;Library&amp;rbrack; Painter 可能會卡在產生環境地圖的縮圖時
* &amp;lbrack;Windows&amp;rbrack;&amp;lbrack;Nvidia&amp;rbrack; 產生筆刷與材質預覽可導致 TDR
* &amp;lbrack;匯出&amp;rbrack; &amp;lbrack;USD&amp;rbrack; 在匯出 OpenPBR 專案/設定時，薄牆設定總是被停用
* &amp;lbrack;匯出&amp;rbrack; 從使用 OpenPBR 從專案匯出的 Sbsar 最終包含 ASM 使用情況
* &amp;lbrack;Python&amp;rbrack; 在 OpenPBR 變更後，會重複處理頻道清單
* &amp;lbrack;Python&amp;rbrack;部分已棄用函式會發出警告，但不會說明其是誰

### 12.2.0

發行日期： **2026/10/21**

摘要： **這次更新是重大釋出，新增了烘焙時的籠子繪製功能，並改進了多邊形填充功能。 更多細節請參閱完整發行說明。**

**補充：**

* 烘焙、籠子繪畫
* &amp;lbrack;籠子繪製&amp;rbrack; 建立基本籠子繪圖介面
* &amp;lbrack;籠子塗裝&amp;rbrack;新的籠子視覺化選項
* &amp;lbrack;籠子塗裝&amp;rbrack;可編輯選取/填充工具
* &amp;lbrack;籠子繪製&amp;rbrack;在工具列中顯示混合模式
* &amp;lbrack;籠子塗裝&amp;rbrack;HDR滑桿使用者介面變更
* &amp;lbrack;籠子塗裝&amp;rbrack;視覺化著色器
* &amp;lbrack;籠子塗裝&amp;rbrack;重設堆疊選項
* 多邊形填色工具的改進
* &amp;lbrack;多邊形填充&amp;rbrack; 新增多邊形補丁
* &amp;lbrack;多邊形填充&amp;rbrack; 新增多邊形迴圈
* &amp;lbrack;多邊形填充&amp;rbrack;對稱性支援，包含迴圈/補丁
* &amp;lbrack;多邊形填充&amp;rbrack;對稱邊緣預覽
* &amp;lbrack;多邊形填色&amp;rbrack; 移除帶有迴圈與部分迴圈的三角形
* &amp;lbrack;多邊形填色&amp;rbrack;線框僅在啟用的貼圖集中可見
* &amp;lbrack;多邊形填滿&amp;rbrack;不可點擊三角形上的紅色邊緣高亮
* &amp;lbrack;多邊形填充&amp;rbrack;不要停用填色模式選項
* &amp;lbrack;多邊形填充&amp;rbrack; 允許使用多邊形填充設定所有通道屬性
* &amp;lbrack;多邊形填色&amp;rbrack;恢復先前描邊與多邊形填色相關的操作
* &amp;lbrack;多邊形填充&amp;rbrack;在非啟用材質集上顯示禁止的游標
* &amp;lbrack;多邊形填色&amp;rbrack; ALT 即時預覽
* &amp;lbrack;多邊形填充&amp;rbrack;臨時切換至Polyloop的捷徑（SHIFT+A）
* &amp;lbrack;Viewport&amp;rbrack; 顯示紋理組 / UV Tile 選取高亮
* &amp;lbrack;Viewport&amp;rbrack; 在即時視窗中新增對「訂單無關透明度」的支援
* &amp;lbrack;顯示設定&amp;rbrack; 重新組織顯示設定為新群組
* &amp;lbrack;工具&amp;rbrack; 新增筆刷筆觸加法混合的支援
* &amp;lbrack;工具&amp;rbrack; 新增多邊形填色的加法混合支援
* &amp;lbrack;USD&amp;rbrack;匯出的美元與不透明度地圖在 Arnold 中全部呈現透明
* &amp;lbrack;Nvidia&amp;rbrack; 新增關於最新 Nvidia 驅動程式（616.56 至 617.14）的警告
* 新增新的「mesh_uv_neighbor」引擎地圖輸入
* 將烘焙工具更新至 3.23.0 版本
* 將 Substance 引擎更新至版本 9.6.1

**已修正：**

* &amp;lbrack;烘焙&amp;rbrack; 環境遮蔽 忽略網格名稱的背面無法正常運作
* &amp;lbrack;烘焙&amp;rbrack; &amp;lbrack;AMD&amp;rbrack; 在使用高多邊形網格烘焙時裝置遺失
* &amp;lbrack;Performances&amp;rbrack; Painter 會搶走 VRAM 的使用
* &amp;lbrack;視窗&amp;rbrack; 在 HDPI 螢幕上開啟專案時缺少紋理
* &amp;lbrack;工具&amp;rbrack;在遮色片中繪製時，混合模式會呈灰色顯示
* 匯出網路後未刪除的暫存資料夾
* &amp;lbrack;USD&amp;rbrack; 匯出的 USD 幾何體沿著 UV 邊界分割
* &amp;lbrack;USD&amp;rbrack; 在載入畸形 USDz 時凍結