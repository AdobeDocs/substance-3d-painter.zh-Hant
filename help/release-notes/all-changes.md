---
breadcrumb-title: ''
description: 檢視 Substance 3D Painter 各版本的所有變更與更新，以追蹤功能隨時間的演進與改進。
title: 所有變更
user-guide-description: ''
user-guide-title: ''
source-git-commit: b3f1628354631ca5297217cac7895b242f8b9392
workflow-type: tm+mt
source-wordcount: '40961'
ht-degree: 0%
---

# 所有變更

本頁包含 Substance 3D Painter 所有先前版本的發行說明，依最新至舊排序。

>[!NOTE]
>
> 若要檢視可能影響 Painter 的已知問題，請參閱 [專門的文件頁面](known-issues.md)。

## 版本 12

### 12.2.1

發行日期： **2026/12/08**

摘要： **小規模發行**

**補充：**

* &amp;lbrack;烘焙&amp;rbrack; 高多邊形匹配錯誤視覺化使用 Match-by-Name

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

### 12.1.5

發行日期： **2026/09/15**

摘要： **小規模發行**

**已修正：**

* 從書架匯出映像到網路的功能已無法運作
* &amp;lbrack;Generator&amp;rbrack; 將「use texture」設為 false 並不會停用紋理輸入的使用。
* 編輯 3D 投影時儲存視窗凍結
* 材質分層解析度過低

### 12.1.4

發行日期： **2026/09/04**

摘要： **小規模發行**

**已修正：**

* &amp;lbrack;當檔名包含非 ASCII 字元的檔案匯入或匯出時當機

### 12.1.3

發行日期： **2026/08/26**

摘要： **小規模發行**

**補充：**

* 將 Substance 引擎更新至版本 9.4.6

**已修正：**

* &amp;lbrack;灰階選取器&amp;rbrack; 更換工具後選擇器仍保持開啟
* &amp;lbrack;傾斜烘焙&amp;rbrack;上色與復原時傾斜修正中斷
* &amp;lbrack;投影工具&amp;rbrack;視窗互動被投影工具阻擋
* &amp;lbrack;動態描邊&amp;rbrack; 筆刷屬性中缺少動態描邊參數
* 匯出至網路功能已無法正常運作

### 12.1.2

發行日期： **2026/08/03**

摘要： **小規模發行**

**已修正：**

* &amp;lbrack;Crash&amp;rbrack; 某些物質在渲染時可能導致當機
* &amp;lbrack;當機&amp;rbrack;在烘焙模式中重新匯入網格
* &amp;lbrack;當機&amp;rbrack; 未能初始化顯示可能導致當機
* &amp;lbrack;當機&amp;rbrack; 匯出貼圖在某些情況下，更新日誌時可能會當機
* &amp;lbrack;當機&amp;rbrack;在載入/更新環境地圖時，烘焙模式中在某些情況下會當機
* &amp;lbrack;烘焙&amp;rbrack;修改高多邊形檔案後重新啟動烘焙，可能會導致凍結
* &amp;lbrack;傳送至 Photoshop&amp;rbrack; 匯出圖層遮色片失敗
* &amp;lbrack;引擎&amp;rbrack; 錨點結果無法在遮色片與色彩通道之間渲染

### 12.1.1

發行日期： **2026/07/09**

摘要：小規模發行

補充：

* &amp;lbrack;傾斜烘焙&amp;rbrack; 顯示傾斜基底標準模式：網格或每個三角形
* &amp;lbrack;屬性&amp;rbrack; 讓統一的顏色總是重設為其頻道的預設值
* &amp;lbrack;OpenPBR&amp;rbrack; 在匯出材質視窗中依類別重新群組頻道以建立輸出範本
* 將 Substance 引擎更新至 9.4.5 版本

已修正：

* &amp;lbrack;專案&amp;rbrack; 開啟與儲存某些專案可能比平常花費更長時間
* &amp;lbrack;Crash&amp;rbrack; 重新載入多個網格可能導致當機
* &amp;lbrack;當機&amp;rbrack; 在遮罩檢視模式下刪除頻道會導致當機
* &amp;lbrack;Crash&amp;rbrack; 某些物質在渲染時可能導致當機
* &amp;lbrack;Paint Skew&amp;rbrack; 在切換到繪畫模式後，已選取的塗裝傾斜工具仍保持選取狀態
* &amp;lbrack;烘焙共用設定&amp;rbrack;籠距設定不會更新籠線框與著色器的視覺化
* &amp;lbrack;引擎&amp;rbrack; UV 填充「3D Space Neighbor」模式在細三角形上效果不佳
* &amp;lbrack;引擎&amp;rbrack; 錨點結果無法在遮色片與色彩通道之間渲染

### 12.1.0

發行日期： **2026/06/23**

摘要： **這次更新是重大更新，包含烘焙師的改進，包括新的烘焙預設介面狀態、繪製傾斜貼圖、自動重新烘焙、硬表面網格的自動 UV 展開選項，以及 OpenPBR。 更多細節請參閱完整發行說明。**

**補充**：

* &amp;lbrack;Schow 烘焙&amp;rbrack; Schow Painting Tools
* &amp;lbrack;傾斜烘焙&amp;rbrack; 在繪製斜斜貼圖時新增傾斜預覽著色器和傾斜方向向量視覺效果
* &amp;lbrack;Skew Baking&amp;rbrack; 新增邊緣保護選項
* &amp;lbrack;Schow baking&amp;rbrack; 自動重新烘焙
* &amp;lbrack;Skew Baking&amp;rbrack; Rework Mesh 地圖列表 UI
* &amp;lbrack;傾斜烘焙&amp;rbrack; 分割網格貼圖/常用烘焙設定 + 將常用設定移出網格貼圖列表的基底色或僅遮罩
* &amp;lbrack;傾斜烘焙&amp;rbrack; 變更視窗工具列按鈕
* &amp;lbrack;傾斜烘焙&amp;rbrack;在頂方工具列顯示筆刷對稱切換
* &amp;lbrack;傾斜烘焙&amp;rbrack; 網格地圖中的重新命名選項 列表同步選單
* &amp;lbrack;Skew Baking&amp;rbrack; Update Sync and Checked 狀態對話框
* &amp;lbrack;Schew Baking&amp;rbrack; 建立灰階色彩選擇器變體
* &amp;lbrack;Squew Baking&amp;rbrack; 更新烘焙模式圖示
* &amp;lbrack;自動展開&amp;rbrack;整合硬表面選項
* &amp;lbrack;OpenPBR&amp;rbrack; 新增對 OpenPBR 1.1 的支援
* &amp;lbrack;OpenPBR&amp;rbrack; 將 OpenPBR 設為預設工作流程與著色器
* &amp;lbrack;OpenPBR&amp;rbrack; 透過 USD 匯入 OpenPBR 材質與材質
* &amp;lbrack;OpenPBR&amp;rbrack; 透過 USD 匯出 OpenPBR 材質與材質
* &amp;lbrack;OpenPBR&amp;rbrack; 更新匯出材質視窗以顯示 OpenPBR 命名慣例
* &amp;lbrack;OpenPBR&amp;rbrack; 新增有關支援 OpenPBR 變更的文件
* &amp;lbrack;OpenPBR&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; 新增 MDL 以支援 Iray 中的 OpenPBR 1.1
* 對美元出口進行若干小幅改善
* &amp;lbrack;UI&amp;rbrack; 嘗試在其他材質集上繪製時，於視窗中新增警告
* &amp;lbrack;Flatten&amp;rbrack; 允許將所有實例化圖層跨材質集合併
* &amp;lbrack;紋理設定&amp;rbrack; 允許透過新視窗一次選取多個通道
* &amp;lbrack;歷史&amp;rbrack; 更新「值」 復原條目文字以反映參數名稱
* &amp;lbrack;圖層堆疊&amp;rbrack; 將遮色片中的填色效果預設為白色（1.0）
* &amp;lbrack;Substance&amp;rbrack; 新增新的「mesh_hard_edges_triangle」引擎映射輸入
* &amp;lbrack;Substance&amp;rbrack; 新增新的「mesh_hard_edges」引擎映射輸入
* &amp;lbrack;Shader&amp;rbrack; 防止著色器實例共用相同名稱
* &amp;lbrack;Shader&amp;rbrack; 匯入 USD 或 GLTF 檔案時，請使用專案範本中的著色器
* 將 Adobe Color Engine 更新至 7.0 版本
* 將最低 MacOSX 版本升級至 13.0（Ventura）
* &amp;lbrack;內容&amp;rbrack;OpenPBR 的新專案範本
* &amp;lbrack;內容&amp;rbrack; 更新範例專案以使用新的 OpenPBR 著色器
* &amp;lbrack;Python&amp;rbrack; 擴展幾何遮罩 API，允許像 UI 一樣的包含與排除模式

**已修正**：

* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;網格映射設定&amp;rbrack; 套用設定至其他材質集
* &amp;lbrack;當 Crash&amp;rbrack; 在沒有世界空間法線的情況下，從地圖烘焙曲率時
* &amp;lbrack;當機&amp;rbrack;&amp;lbrack;烘焙&amp;rbrack; 啟用自訂籠但未選擇檔案時烘焙會當機
* &amp;lbrack;Crash&amp;rbrack; 取消 AO 烘焙
* &amp;lbrack;自動籠式&amp;rbrack;高多邊形檔案路徑無效時無限載入
* &amp;lbrack;Linux&amp;rbrack;&amp;lbrack;Windows&amp;rbrack; 色彩選擇器有時會完全呈現黑色或不顯示
* &amp;lbrack;多邊形填滿工具&amp;rbrack; 此工具無法支援非 PBR
* &amp;lbrack;&amp;lbrack;Paint&amp;rbrack; 刪除基底色彩通道不會刪除先前已繪製的顏色
* &amp;lbrack;USD&amp;rbrack; 著色器實例並非全部正確偵測
* &amp;lbrack;Substance&amp;rbrack; 僅考慮輸入/輸出節點的首次使用情況
* &amp;lbrack;著色器&amp;rbrack; 環境遮蔽會以不同混合方式套用兩次貼圖集
* &amp;lbrack;引擎&amp;rbrack; 具有空白藍色通道（黑色）的普通紋理可能導致錯誤的混合結果
* &amp;lbrack;GLTF 匯入&amp;rbrack; Alpha 混合已在每個材質集上啟用
* &amp;lbrack;GLTF 匯出&amp;rbrack; 匯出時始終啟用 Alpha 混合
* &amp;lbrack;匯出&amp;rbrack;匯入 GLTF 檔案時，雙面幾何結構總是被停用
* &amp;lbrack;Javascript&amp;rbrack; 修改著色器設定不會影響復原歷史
* &amp;lbrack;樣本&amp;rbrack; Meet Mat 的顯示設定中未啟用次表面散射

### 12.0.3

發行日期： **2026/05/05**

摘要： **小規模發行**

**補充：**

* 將 Baker 更新至 3.22.2 版本
* 將 Substance 引擎更新至版本 9.4.3
* &amp;lbrack;Python&amp;rbrack; 將智慧材質儲存到特定位置

**已修正：**

* &amp;lbrack;Ubuntu&amp;rbrack; 選取材料時當機
* &amp;lbrack;Mac&amp;rbrack; 反覆彈出視窗會詢問是否存取其他應用程式資料
* &amp;lbrack;烘焙&amp;rbrack; 工件可能會出現在曲率地圖上
* &amp;lbrack;烘焙&amp;rbrack;在某些情況下烘焙速度較慢
* &amp;lbrack;warp to geometry&amp;rbrack; warp to geometry 在某些情況下會被停用
* &amp;lbrack;UV Tile&amp;rbrack; 錨點擷取的 alpha 被其他 tile 忽略
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;Mac&amp;rbrack; 在使用 SSL 的 Python 主控台中的例外情況
* &amp;lbrack;Python&amp;rbrack; Painter 在離開時當機，且有剩餘的 Qt 小工具

### 12.0.2

發行日期： **2026/04/07**

摘要： **小規模發行**

**補充：**

* &amp;lbrack;色彩管理&amp;rbrack; 新增 OCIO 以指定色彩選擇器的預設色彩空間
* &amp;lbrack;Python&amp;rbrack; 在 Python API 中公開自動展開設定

**已修正：**

* &amp;lbrack;當機&amp;rbrack; 磁碟空間不足時儲存可能導致專案當機或損壞
* &amp;lbrack;Crash&amp;rbrack; &amp;lbrack;Ribbon&amp;rbrack; 使用功能區可能會導致某些專案的當機
* &amp;lbrack;當 .assbin 檔案無法寫入資料夾時，&amp;lbrack;烘焙&amp;rbrack; 當機
* &amp;lbrack;匯入&amp;rbrack; Stager 的 OBJ 網格在建立專案時可能會失敗
* &amp;lbrack;Import&amp;rbrack; OBJ 在某些情況下會缺少面孔
* &amp;lbrack;匯入&amp;rbrack;未指派材質的 USD 網格在匯入時可能會當機
* &amp;lbrack;填充路徑&amp;rbrack;不受對稱性影響
* &amp;lbrack;模板&amp;rbrack;預覽解析度低於繪製結果
* &amp;lbrack;UI&amp;rbrack;「UV Island」仍會在 ID 地圖顏色來源工具提示中被提及
* &amp;lbrack;顯示&amp;rbrack;陰影呈現反轉
* &amp;lbrack;Viewport&amp;rbrack; 切換至烘焙模式後，Warp 投影轉換仍會保留
* &amp;lbrack;Warp&amp;rbrack; 當 Z 軸縮放為 0 且啟用 Warp to geomety 時，網格會消失
* &amp;lbrack;Python&amp;rbrack; 新增具有範圍修改的頻道時出現意外錯誤

### 12.0.1

發行日期： **2026/03/18**

摘要： **小規模發行**

**已修正：**

* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Freeze&amp;rbrack; 從特定專案匯出

### 12.0.0

發行日期： **2026/03/09**&#x200B;摘要： **這是一個重大發行。 此版本包含平面化圖層、幾何扭曲、新增後期效果、新專案視窗改進及其他改進的功能。**

**補充**：

* &amp;lbrack;扁平化圖層&amp;rbrack;將圖層堆疊內的圖層壓平化
* &amp;lbrack;平坦化圖層&amp;rbrack; 將平坦圖層匯出至磁碟
* &amp;lbrack;扭曲至幾何形狀&amp;rbrack;為扭曲投影新增自動扭曲功能
* &amp;lbrack;Post-effects&amp;rbrack; 以新增後效取代後製效果
* &amp;lbrack;Post-effects&amp;rbrack; 更新音色映射器
* &amp;lbrack;Post-effects&amp;rbrack; 新增後效素材的新用法
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;後期效果&amp;rbrack; 將預設後期效果資產整合到資料庫中
* &amp;lbrack;新專案&amp;rbrack; 改善專案建立的使用者介面
* &amp;lbrack;新專案&amp;rbrack;重新匯入網格功能的變更
* &amp;lbrack;新專案&amp;rbrack; 允許開啟 \*.geo.usd 檔案
* &amp;lbrack;專案設定&amp;rbrack; 改善專案設定的使用者介面
* 將 USD 函式庫更新至 25.05 版本
* 將 Substance Engine 更新至 9.3.4 版本
* 將 AMD GPU 的最低驅動程式提升至 25.3.1/25.Q2
* 更新Qt至6.8.6
* &amp;lbrack;Scripting&amp;rbrack; 將 JavaScript API 更新至 1.1.20 版本
* 將 Python 更新至 3.13

**已修正：**

* &amp;lbrack;Crash&amp;rbrack; 在遮色片中變更材質通道輸出可能會當機
* 匯入&amp;rbrack; EXR 材質在匯入 USD 檔案時會被強制轉為 sRGB 而非線性
* &amp;lbrack;UV Tiles&amp;rbrack; 單一影像的影像序列也會填滿其他 UV Tiles
* &amp;lbrack;烘焙&amp;rbrack; AO 在 CPU 與 GPU 烘焙之間是不同的
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;MacOS&amp;rbrack; Viewport BaseColor 與 colorpicker 不匹配
* &amp;lbrack;USD&amp;rbrack; 在某些情況下不會匯入統一數值

## 版本 11

### 11.1.3

發行日期： **2026/02/12**&#x200B;摘要： **小型發行**

**已修正**：

* 在某些情況下，模板與對稱性不適用
* &amp;lbrack;路徑&amp;rbrack;變更污漬描邊不透明度滑桿時不會更新
* &amp;lbrack;Project&amp;rbrack; 無法在某些幾何上繪製
* &amp;lbrack;Ribbon&amp;rbrack;變更材質集解析度時，實例化路徑會消失
* &amp;lbrack;UI&amp;rbrack; 色彩選擇器在某些情況下可能會縮小甚至消失

### 11.1.2

發行日期： **2026/01/13**&#x200B;摘要： **小規模發行**

**補充**：

* &amp;lbrack;烘焙&amp;rbrack; 透過非同步儲存改善 UV Tiles 專案的烘焙時間
* &amp;lbrack;Shaders&amp;rbrack; 在 Shader API 變更紀錄中提及 Vulkan 遷移後的變更
* 將 OpenEXR 更新至 3.4.4 版本

**已修正**：

* &amp;lbrack;Crash&amp;rbrack; 在 Nvidia GTX 10xx 系列啟動時當機
* &amp;lbrack;Crash&amp;rbrack; 在不同的材質集上使用色彩選擇器可能會導致關閉應用程式時當機
* &amp;lbrack;在多圖層專案中繪製時的效能問題
* &amp;amprack;效能&amp;rbrack; 使用繪圖板筆上色時延遲
* &amp;lbrack;UI&amp;rbrack; 在渲染模式（Iray）中相機設定保持停用狀態
* &amp;lbrack;Ribbon&amp;rbrack; 路徑在某些情況下會在轉角後意外重疊
* &amp;lbrack;Ribbon&amp;rbrack; UV 磚的效能問題
* &amp;lbrack;Substance&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 圖片輸入在摺疊時消失
* &amp;lbrack;Substance&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 巢狀群組即使隱藏 Visible If 仍可保留
* &amp;lbrack;烘焙&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 無法將曲率取樣半徑設定超過 0.01
* &amp;lbrack;烘焙&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 無法設定最大範圍距離超過 1
* &amp;lbrack;Baking&amp;rbrack; AO 設定「Self Occlusion」在多個 Texture Set 和 Low 變高烘焙時會被忽略
* &amp;lbrack;烘焙&amp;rbrack; ID 映射在低與高模式下不會烘焙 FBX 的頂點顏色
* &amp;lbrack;內容&amp;rbrack;高通濾鏡導致色彩管理通道的顏色變淡

### 11.1.1

發行日期： **2025/12/09**&#x200B;摘要： **小規模發行**

**補充**：

* &amp;lbrack;效能&amp;rbrack; 在計算部分紋理時提升 UV Tiles 的效能
* &amp;lbrack;Bakers&amp;rbrack; 更新至 3.15.4 版本

**已修正**：

* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;MacOS&amp;rbrack; 從舊版本儲存專案總是當機
* &amp;lbrack;Crash&amp;rbrack; 關閉專案有時會導致當機
* &amp;lbrack;Project&amp;rbrack; 開啟先前版本製作的專案時出現錯誤「成員計數不符」
* 若存在，且 UV 圖塊不會與先前烘焙結果合併
* &amp;lbrack;烘焙&amp;rbrack; 裝置在 Nvidia GTX 10XX 系列中即使關閉光線追蹤也遺失
* &amp;lbrack;Baking&amp;rbrack; AO 在 Normal 模式下邊緣會出現雜訊，因為沒有填充
* &amp;lbrack;Baking&amp;rbrack; AO 設定「Self Occlusion」在多個材質集及「依名稱匹配」時會被忽略
* &amp;lbrack;Baking&amp;rbrack; ID Map 若有任何高多邊形網格缺少頂點顏色，則全黑
* &amp;lbrack;Ribbon&amp;rbrack;Alpha 混合模式工具提示中提到的是螢幕混合模式，而非線性迴避
* &amp;lbrack;路徑&amp;rbrack;當點靠近路徑端點時，切線會產生意外迴圈
* &amp;lbrack;工具&amp;rbrack; 在遮色片中使用投影時，材質預覽無法運作
* &amp;lbrack;引擎&amp;rbrack; 繪製細小筆觸可能導致方塊狀的瑕疵
* &amp;lbrack;Shader&amp;rbrack;取消建立著色器實例時，無法正確移除它
* &amp;lbrack;Export&amp;rbrack; GLTF 匯出的 Alpha 模式始終設定為 MASK
* &amp;lbrack;Python&amp;rbrack; 在超出範圍修改區塊編輯圖層堆疊時發生意外錯誤

**已知問題**：

* &amp;lbrack;Ribbon&amp;rbrack; UV 磚的效能問題
* &amp;lbrack;Ribbon&amp;rbrack; 路徑在某些情況下會在轉角後意外重疊
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Ribbon&amp;rbrack; 在 Ribbon 中建立非常長的文字可能會當機
* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作

### 11.1.0

發佈日期：**2025/11/18**&#x200B;摘要：**本次更新為重大版本，包含全新功能區工具，包含專屬新內容、填充層對稱性支援、位移物理尺寸參數、透過更新的烘焙工具提升效能、完整支援 Windows 與 Linux 的 Vulkan 及其他改進。**

**補充**：

* 全新功能區工具
* &amp;lbrack;工具&amp;rbrack; 新增功能區工具以建立無縫路徑
* &amp;lbrack;功能區&amp;rbrack;在屬性視窗中新增功能區預設快捷鍵
* &amp;lbrack;Ribbon&amp;rbrack; 允許變更路徑上每個頂點的色帶不透明度
* &amp;lbrack;Ribbon&amp;rbrack; 允許變更路徑上每個頂點的色帶大小
* &amp;lbrack;功能區&amp;rbrack;移除路徑關閉時，Substance 中定義的開始/結束
* &amp;lbrack;功能區&amp;rbrack; 在繪圖/橡皮擦/污漬路徑工具的屬性視窗中移除路徑/材質預覽
* &amp;lbrack;Ribbon&amp;rbrack;在自我重疊時為 alpha 及部分通道新增混合模式
* 填充對稱性
* &amp;lbrack;Fill&amp;rbrack; 新增對填色圖層與效果對稱性的支援
* &amp;lbrack;Fill&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在屬性視窗中顯示填色層與效果的對稱設定
* &amp;lbrack;填充&amp;rbrack;在視窗選單與屬性視窗中重做對稱設定介面
* &amp;lbrack;Fill&amp;rbrack; 在扭曲模式下投影時正確重新定位一般材質
* 物理尺寸位移
* &amp;lbrack;排量&amp;rbrack; 使用物理尺寸作為排量單位
* 效能提升
* &amp;lbrack;效能&amp;rbrack; 改善大三角形上細小筆刷筆觸的渲染效果
* &amp;lbrack;效能&amp;rbrack; 改善著色器編譯時間
* &amp;lbrack;效能&amp;rbrack; 對 Windows 與 Linux 的完整 Vulkan 支援
* &amp;lbrack;效能&amp;rbrack; 更新的烘焙器，提供更快的 GPU 渲染速度並支援 AMD 光線追蹤
* &amp;lbrack;UI&amp;rbrack; 將工具屬性重新組織成群組，並預設將部分屬性摺疊
* &amp;lbrack;Engine&amp;rbrack; 更新 Substance Engine 至 9.2.5 版本
* &amp;lbrack;Substance&amp;rbrack; 在工具與填充中對 Substance 資源進行解析度覆寫
* &amp;lbrack;匯出&amp;rbrack; 更新網格地圖匯出預設以匯出灰階紋理
* Python
* &amp;lbrack;Baking&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 在變更日誌中標示 Baker 更新後的破壞性變更
* &amp;lbrack;Python&amp;rbrack; 在 Python 中公開填滿對稱設定
* 內容與新內容
* &amp;lbrack;內容&amp;rbrack; 新增 75 種功能區工具預設
* &amp;lbrack;內容&amp;rbrack; 更新漸層建構資源以與功能區相容

**已修正**：

* &amp;lbrack;當機&amp;rbrack; 在啟用路徑吸附時載入另一個專案可能會當機
* &amp;lbrack;當機&amp;rbrack;在路徑面板中右鍵點擊剪貼簿中另一個工作階段的資訊時，可能會當機
* &amp;lbrack;UI&amp;rbrack; 建立路徑時，介面會在工具屬性中向上捲動
* &amp;lbrack;UI&amp;rbrack; 當路徑視窗視覺化隱藏時，滑鼠游標消失
* &amp;lbrack;路徑&amp;rbrack; 在路徑面板中複製/貼上不同的工具屬性會導致不穩定的屬性
* &amp;lbrack;工具&amp;rbrack;橡皮擦與污漬工具預設不一定更新通道選擇
* &amp;lbrack;工具&amp;rbrack; 繪製值為灰色，但載入遮色工具預設後，介面顯示白色
* &amp;lbrack;工具&amp;rbrack;由遮色片建立的預設會保留從其他預設載入的通道值
* &amp;lbrack;Substance&amp;rbrack;圖表中定義的正常色彩空間覆寫不予考慮
* &amp;lbrack;內容&amp;rbrack; 預設筆刷形狀資源使用過時的 Substance

**已知問題**：

* 著色器實例歷史未被正確追蹤
* &amp;lbrack;Ribbon&amp;rbrack; UV 磚的效能問題
* &amp;lbrack;Ribbon&amp;rbrack; 路徑在某些情況下會在轉角後意外重疊
* &amp;lbrack;Ribbon&amp;rbrack; 當點靠近路徑端點時，切線會產生不想要的迴圈
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Ribbon&amp;rbrack; 在 Ribbon 中建立非常長的文字可能會當機
* &amp;lbrack;工具&amp;rbrack; 在遮色片中使用投影時，材質預覽無法運作
* &amp;lbrack;Baking&amp;rbrack; AO 設定「Self Occlusion」在多個紋理組且啟用「依名稱匹配」時會被忽略
* &amp;lbrack;Baking&amp;rbrack; AO 在 Normal 模式下，邊緣出現瑕疵，因為缺少內距
* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作

### 11.0.3

發行日期：**2025/08/05**&#x200B;摘要：**小型發行**

**補充**：

* &amp;lbrack;Substance 3D 資產&amp;rbrack; 在 3D 資產面板中新增通知點
* &amp;lbrack;VFX 平台 2025&amp;rbrack; 在色彩管理設定中新增 ACES 2.0 設定
* &amp;lbrack;VFX 平台 2025&amp;rbrack; 更新 OCIO 至 2.4.2 版本
* 更新 Iray 至 2024.10 版本
* &amp;lbrack;引擎&amp;rbrack; 更新至 Substance Engine v.9.2.3
* &amp;lbrack;Nvidia&amp;rbrack; 將 Nvidia 最低驅動程式版本提高至 572.60（Win）及 570.169（Linux）

**已修正**：

* &amp;lbrack;Python&amp;rbrack; 範圍修改不會出現在歷史記錄視窗中

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作

### 11.0.2

發行日期：**2025/06/10**&#x200B;摘要：**小規模發行**

**補充**：

* &amp;lbrack;Mac&amp;rbrack; 新增關於特定作業系統版本的警告，導致雜訊出現
* &amp;lbrack;自動更新&amp;rbrack;資產錯誤日誌的輕微使用者體驗改進
* &amp;lbrack;自動展開&amp;rbrack;更新至 1.3.2 版並改善接縫功能
* &amp;lbrack;USD&amp;rbrack;&amp;lbrack;FBX&amp;rbrack; 新增對稀疏資料的多個 UV 集的支援
* 匯出&amp;rbrack;匯出為 FBX 的網格，如果匯入時有額外 UV 集，則會缺少額外 UV 集

**已修正**：

* &amp;lbrack;MacOS&amp;rbrack;&amp;lbrack;Linux&amp;rbrack; 在網路磁碟儲存時當機
* &amp;lbrack;Win&amp;rbrack;&amp;lbrack;平板&amp;rbrack;平移時閃爍
* &amp;lbrack;SpaceMouse&amp;rbrack; 使用路徑工具時的問題
* &amp;lbrack;自動籠式&amp;rbrack;網格重新載入後無法烘焙
* &amp;lbrack;自動更新&amp;rbrack;當第一個磁貼遺失時，影像序列不會重新載入
* &amp;lbrack;路徑&amp;rbrack;自訂切線可影響其他切線
* &amp;lbrack;Path&amp;rbrack; 如果第一個點位於另一個材質集上，路徑不會顯示在材質集上
* &amp;lbrack;UI&amp;rbrack; 開啟專案後，某些選單總是被停用（例如：對稱）
* &amp;lbrack;屬性&amp;rbrack; 無法使用/載入填滿路徑工具的預設值
* &amp;lbrack;USD&amp;rbrack; 在使用 USD 檔案時，自訂著色器中無法辨識多個 UV 集合
* &amp;lbrack;USD&amp;rbrack; 同名攝影機會被覆寫
* &amp;lbrack;匯出&amp;rbrack;傳送至 Photoshop 的結果會顯示色彩空間不正確，無論是色彩還是灰階效果
* &amp;lbrack;匯出&amp;rbrack; 帶有 alpha 的灰階通道會以彩色匯出，而非以 PNG 格式的灰階格式匯出
* &amp;lbrack;匯出&amp;rbrack;將灰階通道匯出為 PSD 會導致檔案無效/截斷
* &amp;lbrack;內容&amp;rbrack; 多向模式中的扭曲濾鏡無法運作
* &amp;lbrack;Python&amp;rbrack; 爬行圖層堆疊節點時無法分配清單錯誤

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作

### 11.0.1

發行日期：**2025/04/10**&#x200B;摘要：**小型發行**

注意： **Linux CCD 版本將延後至 4 月 29 日**

**補充：**

* 更新至 Qt 6.5.8
* &amp;lbrack;Substance&amp;rbrack; 當多個影像輸入共享相同使用時，新增濾鏡日誌訊息
* &amp;lbrack;Nvidia&amp;rbrack; 新增關於最新 Nvidia 驅動程式（572.47）的警告

**已修正：**

* &amp;lbrack;當拖放一個只在單一通道插槽中使用的 sbsar 時
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;路徑&amp;rbrack;變更路徑類型選項在未點擊特定路徑時不會顯示灰色無法使用。
* &amp;lbrack;填充路徑&amp;rbrack;不應能選擇物質材料
* &amp;lbrack;引擎&amp;rbrack; 筆刷筆觸上的雜物
* &amp;lbrack;引擎&amp;rbrack; 路徑可透過特定設定被中斷
* 吸管色域下拉選單的問題
* &amp;lbrack;自動更新&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 在使用未提供版本的 ResourceID 時出現錯誤訊息
* &amp;lbrack;Shader&amp;rbrack; 開啟某些專案時當機

**已知問題：**

* &amp;lbrack;SpaceMouse&amp;rbrack; 使用路徑工具時的問題
* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作

### 11.0.0

發佈日期：**2025/03/11**&#x200B;摘要：**重大版本、新增自動更新功能、填充路徑工具及其他路徑改進，以及新增篩選器與實驗性自動烘焙產生**

**補充**：

* 自動更新
* &amp;lbrack;自動更新&amp;rbrack;在資產面板中自動更新已修改的資產
* &amp;lbrack;自動更新&amp;rbrack; 自動更新專案中已修改的資產
* &amp;lbrack;自動更新&amp;rbrack; 預設關閉自動更新
* &amp;lbrack;自動更新&amp;rbrack;若資源參數不符（.sbsar、.glsl、.ai、.svg），請將更新設為選擇性
* &amp;lbrack;自動更新&amp;rbrack; 新增環境變數以停用自動更新功能
* &amp;lbrack;自動更新&amp;rbrack;&amp;lbrack;SBSAR&amp;rbrack; 若資源參數不符，請將更新設為可選
* 已填滿路徑
* &amp;lbrack;Path&amp;rbrack;&amp;lbrack;Fill&amp;rbrack; 新增工具以建立填滿路徑
* 路徑改善
* &amp;lbrack;路徑&amp;rbrack; 建立可吸附至多邊形的路徑
* &amp;lbrack;路徑&amp;rbrack; 允許切換路徑類型
* &amp;lbrack;Path&amp;rbrack; 允許在內容與遮色片之間複製貼上路徑頂點資料
* &amp;lbrack;路徑&amp;rbrack;允許在建立新點時限制角度
* &amp;lbrack;路徑&amp;rbrack; 允許將限制點建立到一條線
* &amp;lbrack;路徑&amp;rbrack; 單擊即可關閉形狀
* &amp;lbrack;路徑&amp;rbrack; 顯示路徑資訊
* &amp;lbrack;路徑&amp;rbrack; 允許縮放與旋轉路徑頂點
* &amp;lbrack;Path&amp;rbrack;&amp;lbrack;UX&amp;rbrack; 讓轉換工具更容易存取
* &amp;lbrack;路徑&amp;rbrack; 新增路徑預覽
* &amp;lbrack;路徑&amp;rbrack; 以 Shift + P 停用路徑預覽
* &amp;lbrack;路徑&amp;rbrack; 從側面視圖改善切線編輯
* &amp;lbrack;路徑&amp;rbrack; 允許聚焦在 3D 路徑上
* &amp;lbrack;路徑&amp;rbrack;頂點在切換 UI 開關時應保持選取狀態
* &amp;lbrack;路徑&amp;rbrack; 允許使用 Backspace 鍵刪除路徑
* &amp;lbrack;路徑&amp;rbrack; 若使用者展開路徑清單，仍保持開啟
* &amp;lbrack;Path&amp;rbrack;&amp;lbrack;Layer Stack&amp;rbrack; 正確重新命名複製/貼上時重複的物件
* &amp;lbrack;路徑&amp;rbrack;介面與工具提示改進
* 性能
* &amp;lbrack;效能&amp;rbrack; 在使用高平移層級時改善視窗效能
* &amp;lbrack;效能&amp;rbrack; 僅啟用新填充圖層/效果的第一個通道
* &amp;lbrack;效能&amp;rbrack; 平行化筆觸計算
* 烘焙
* &amp;lbrack;烘焙&amp;rbrack; 新增全自動籠子生成選項，用於高多邊形網格烘焙（實驗性）
* 內容
* &amp;lbrack;內容&amp;rbrack; 新增 6 種濾鏡：風格化、量化、各向異性桑原、斜角平滑、方向距離、灰階轉換
* &amp;lbrack;內容&amp;rbrack; 將噪音與粗糙感更新至最新版（包含全新 2D Voronoi）
* &amp;lbrack;Content&amp;rbrack; 新增 3 個貼圖產生器（Tile Random、三角形格線、刮痕產生器）
* &amp;lbrack;內容&amp;rbrack; 重新命名 Unreal Engine 範本及匯出預設
* Python
* &amp;lbrack;Shelf&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 從 Python 儲存智慧素材或智慧遮罩至磁碟
* &amp;lbrack;Python&amp;rbrack; 將烘焙自動籠功能新增至 Python API
* &amp;lbrack;Python&amp;rbrack; 允許編輯紋理集/UV 磚塊名稱與描述
* &amp;lbrack;Python&amp;rbrack; 分享向量與字型來源的解析度設定
* &amp;lbrack;Auto-update&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 在 Python 中公開專案自動更新功能
* 雜項
* &amp;lbrack;匯出&amp;rbrack; 讓「傳送至」選項更容易使用新面板
* &amp;lbrack;Nvidia&amp;rbrack; 新增關於最新 Nvidia 驅動程式（572.16）的警告
* 角度吸附應該會受到物件/世界空間選取的影響
* &amp;lbrack;紋理組清單&amp;rbrack; 允許為 UV 磚新增自訂名稱並在匯出時使用
* Mac
* &amp;lbrack;Mac&amp;rbrack; 使用金屬工具取代 OpenGL 進行圖形渲染
* &amp;lbrack;Mac&amp;rbrack; 取消 Mac Intel 支援

**已修正**：

* &amp;lbrack;Crash&amp;rbrack; 刪除影像輸入
* 無法透過圖層堆疊按鈕新增智慧墊
* &amp;lbrack;Python&amp;rbrack; 無法找到對 GroupLayerNode 的影響

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;MacOS Intel&amp;rbrack; 匯入某些預設時當機
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作
* &amp;lbrack;RedHat&amp;rbrack; 色彩選擇器問題

## 版本 10

### 10.1.2

發佈日期：**2024/12/3**&#x200B;摘要：**小規模版本，錯誤修正**

**已修正**：

* &amp;lbrack;Crash&amp;rbrack; 刪除影像輸入
* 無法透過圖層堆疊按鈕新增智慧墊
* &amp;lbrack;Python&amp;rbrack; 無法找到對 GroupLayerNode 的影響

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;MacOS Intel&amp;rbrack; 匯入某些預設時當機
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作
* &amp;lbrack;RedHat&amp;rbrack; 色彩選擇器問題

### 10.1.1

發佈日期：**2024/11/5**&#x200B;摘要：**小規模版本，錯誤修正**

**補充**：

* &amp;lbrack;專案&amp;rbrack; 保持目前專案開啟，直到新專案選擇驗證完成
* &amp;lbrack;自動展開&amp;rbrack;紋素密度讓 UV 島更能被分割成 UDIM
* &amp;lbrack;烘焙&amp;rbrack; 修正網格地圖內容選單中的模糊文字
* &amp;lbrack;Warp&amp;rbrack; 移除視窗中 Z（深度）軸的縮放
* &amp;lbrack;匯入/匯出&amp;rbrack; 移除未使用的影像檔案格式支援
* 將 Substance 引擎更新至 9.1.4

**已修正**：

* &amp;lbrack;Crash&amp;rbrack; 在資產中重新定位資源並儲存專案後
* &amp;lbrack;當機&amp;rbrack;aiserver 函式庫問題
* &amp;lbrack;當機&amp;rbrack; Illustrator 伺服器在某些罕見情況下當機
* &amp;lbrack;在某些罕見情況下退出應用程式時崩潰&amp;rbrack
* 部分機器無法傳送當機報告
* &amp;lbrack;烘焙中&amp;rbrack;頂點顏色未正確讀取
* &amp;lbrack;UI&amp;rbrack; 視窗的位置與啟動時的新功能會被移位
* &amp;lbrack;Assimp&amp;rbrack; Maya 的 StandardSurface 在 ID 烘焙中無法辨識
* &amp;lbrack;Python&amp;rbrack; 缺少 SSL 函式庫會輸出錯誤
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;Win&amp;rbrack; 呼叫 QColorConstants.Transparent 時發生錯誤
* &amp;lbrack;Python&amp;rbrack; 透過 Python 建立的圖層縮圖，只有在點擊圖層堆疊內部時才會重新整理
* &amp;lbrack;Shader &amp;rbrack; Shader API 變更記錄中的斷裂連結
* &amp;lbrack;3D 資產&amp;rbrack; 存取 3D 資產時使用 OS 代理設定

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上的右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;MacOS Intel&amp;rbrack; 匯入某些預設時當機
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 小工具似乎已透過腳本刪除，但仍然運作中
* &amp;lbrack;RedHat&amp;rbrack; 色彩選擇器問題

### 10.1.0

發佈日期：**2024/09/17**&#x200B;摘要：**重大版本，新增內容：填充區域遮色片/色彩濾鏡、刺繡貼紙濾鏡及六種通用 Substance 濾鏡、匯入含材質與著色器的 USD、效能提升、符合 VFX 平台 2024 標準及遷移至 Linux RedHat**

**補充**：

* &amp;lbrack;內容&amp;rbrack; 新增填充區域遮罩/色彩濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增刺繡貼紙濾鏡
* &amp;lbrack;內容&amp;rbrack; 新增 6 個通用 Substance 濾鏡（FXAA、pixelate、highpass、posterize、smoothstep、threshold）
* &amp;lbrack;USD&amp;rbrack; 匯出 USD 層，包含定義的 ASM 材料
* &amp;lbrack;USD&amp;rbrack; 匯入帶有材質與著色器屬性的 USD
* &amp;lbrack;效能&amp;rbrack; 預設啟用最佳化圖層堆疊縮圖
* &amp;lbrack;效能&amp;rbrack; 縮短專案檔案開啟時間與記憶體消耗（資料解碼）
* 符合 2024 年視覺特效平台標準
* &amp;lbrack;VFX 平台 2024&amp;rbrack; 更新至 Python 3.11
* &amp;lbrack;VFX 平台 2024&amp;rbrack; 更新至 OpenEXR 3.2
* &amp;lbrack;VFX 平台 2024&amp;rbrack; &amp;lbrack;USD&amp;rbrack; 更新 OpenSubdiv 3.6.0
* &amp;lbrack;VFX 平台 2024&amp;rbrack;&amp;lbrack;色彩管理&amp;rbrack; 更新至 OCIO 2.3.2
* &amp;lbrack;Linux&amp;rbrack; 遷移至 Linux RedHat
* &amp;lbrack;Linux&amp;rbrack; 更新 Nvidia 驅動程式最低版本至 535.171.04
* &amp;lbrack;匯入&amp;rbrack; 新增一個在匯入 GLTF 網格時翻轉法線貼圖的選項
* &amp;lbrack;UI&amp;rbrack; 使用作業系統預設值作為拖曳事件偵測距離
* &amp;lbrack;Substance 引擎&amp;rbrack; 新增呼叫條功能以從執行檔中移除符號
* &amp;lbrack;啟動畫面&amp;rbrack;更新至新的啟動畫面格式
* 將 Substance Engine 更新至版本 9.1.3
* &amp;lbrack;Python&amp;rbrack; 在圖層堆疊文件選單中顯示範例連結
* &amp;lbrack;JavaScript&amp;rbrack; 將 Javascript 外掛移至 javascript/plugins 子資料夾

**已修正**：

* &amp;lbrack;Illustrator&amp;rbrack; 在特定情況下匯出帶有 .ai 圖形的 UV 圖塊時當機
* &amp;lbrack;動態筆劃&amp;rbrack;&amp;lbrack;路徑&amp;rbrack; 每筆劃隨機設定在路徑上不適用
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;屬性&amp;rbrack; 當平鋪不均勻時，鎖定功能會啟用
* 在 Painter 專案上雙擊時會建立除錯 TXT 檔案
* &amp;lbrack;USD&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 可能缺少部分紋理
* &amp;lbrack;ASM&amp;rbrack; 散射色彩通道忽略金屬色
* &amp;lbrack;內容&amp;rbrack;模糊濾鏡在「正常」色彩空間中無法運作
* &amp;lbrack;內容&amp;rbrack; 高度調整濾鏡也會修改圖層的 alpha

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;Win&amp;rbrack;&amp;lbrack;Crash&amp;rbrack; &amp;lbrack;ACE&amp;rbrack; 未使用 sRGB ICE 色彩空間進行顯示轉換
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;MacOS Intel&amp;rbrack; 匯入某些預設時當機
* &amp;lbrack;當機&amp;rbrack; 重新定位資源並儲存專案
* &amp;lbrack;引擎&amp;rbrack; 使用 Clone 工具在正常通道中繪製時，顏色移位錯誤
* &amp;lbrack;Python&amp;rbrack; 幽靈小工具似乎已被腳本刪除，仍能正常運作
* &amp;lbrack;RedHat&amp;rbrack; 色彩選擇器問題

### 10.0.1

發佈日期： **2024/06/11**&#x200B;摘要： **小規模版本，錯誤修正**

**補充：**

* &amp;lbrack;Library&amp;rbrack; 將 Substance 字型轉換為一般字型檔案
* &amp;lbrack;Illustrator&amp;rbrack;&amp;lbrack;SVG&amp;rbrack; 將範圍選取中的縮圖設定為淺灰色背景
* &amp;lbrack;Python&amp;rbrack; 在點陣圖來源上新增功能以列出可用色彩空間

**已修正**：

* &amp;lbrack;圖層堆疊&amp;rbrack;資料夾在移動至其他資料夾時總是關閉
* &amp;lbrack;儲存&amp;rbrack;專案檔案在「另存為副本」或自動儲存失敗時會遺失
* &amp;lbrack;匯入&amp;rbrack;同名但副檔名不同的資產會被覆寫
* &amp;lbrack;屬性&amp;rbrack; 在影像輸入中使用錨點時缺少設定
* &amp;lbrack;Illustrator&amp;rbrack; 伺服器當機後無法匯入 Illustrator 檔案，除非重新啟動 Painter
* &amp;lbrack;Python&amp;rbrack; 實例父項無法設定為「properties」類型
* &amp;lbrack;Python&amp;rbrack; 將高多邊形設定為烘焙參數時，不會載入高多邊形
* &amp;lbrack;Python&amp;rbrack;set_color_space（） 的錯誤訊息過於通用
* &amp;lbrack;Python&amp;rbrack; 參考來源允許建立循環

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上滑鼠右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;MacOS Intel&amp;rbrack; 匯入某些預設時當機
* &amp;lbrack;Illustrator&amp;rbrack; 在特定情況下匯出帶有 .ai 圖形的 UV 圖塊時當機
* &amp;lbrack;動態筆劃&amp;rbrack;&amp;lbrack;路徑&amp;rbrack; 每筆劃隨機設定在路徑上不適用

### 10.0.0

發佈日期： **2024/05/16**&#x200B;摘要： **重大版本，包含 Python API 的圖層堆疊版本、原生 Illustrator 檔案讀取、3D 資產整合及新增文字資源**

**補充**：

* &amp;lbrack;Illustrator&amp;rbrack; 在 Painter 中使用 Illustrator 檔案搭配畫板
* &amp;lbrack;Illustrator&amp;rbrack;&amp;lbrack;SVG&amp;rbrack; 在範圍選擇中新增預覽
* &amp;lbrack;Substance 3D 資產&amp;rbrack; 直接在 Painter 中瀏覽、選取並下載 3D 資產
* &amp;lbrack;Substance 3D 資產&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新面板
* &amp;lbrack;Substance 3D 資產&amp;rbrack;支援環境地圖與材質
* &amp;lbrack;Substance 3D 資產&amp;rbrack; 允許重新載入、導覽及開啟 Substance 3D 資產面板中的位置資料夾
* &amp;lbrack;Substance 3D 資產&amp;rbrack; 新增下載管理器
* &amp;lbrack;文字資源&amp;rbrack; 允許使用可嵌入字型
* &amp;lbrack;文字資源&amp;rbrack; 允許在網格上渲染字型/文字
* &amp;lbrack;Text Resource&amp;rbrack; 在資產面板中以新增類別顯示使用者及其他共用路徑的字型
* &amp;lbrack;Text Resource&amp;rbrack;&amp;lbrack;Properties&amp;rbrack; 新增對進階字型屬性的支援
* &amp;lbrack;文字資源&amp;rbrack; 允許在迷你書架中搜尋/檢視字型
* &amp;lbrack;文字資源&amp;rbrack; 匯入不相容字型時新增錯誤訊息/對話框
* 其他
* &amp;lbrack;填充投影&amp;rbrack; 改善使用小數值時的縮放操作手行為
* &amp;lbrack;操作手&amp;rbrack; 按下 CTRL 快速鍵時新增精確模式
* &amp;lbrack;操作手&amp;rbrack;在翻譯時提升表面操作手的穩定性
* &amp;lbrack;匯出&amp;rbrack; 在 SBSAR 輸出中新增色彩空間名稱
* &amp;lbrack;效能&amp;rbrack; 改善磁碟上資產的資料庫發現時間
* &amp;lbrack;Substance&amp;rbrack; 更新至 Substance 引擎版本 9.1.2
* &amp;lbrack;拖放&amp;rbrack;在視窗中放置時，將貼紙旋轉對齊至攝影機
* &amp;lbrack;Python&amp;rbrack; 圖層堆疊的版本
* &amp;lbrack;Python&amp;rbrack; 允許在使用者介面中選取圖層、效果、遮色片、幾何遮色片
* &amp;lbrack;Python&amp;rbrack; 允許取得/設定圖層混合模式
* &amp;lbrack;Python&amp;rbrack; 允許取得/設定填色層投影設定
* &amp;lbrack;Python&amp;rbrack; 允許從填色圖層查詢 Substance 材質顏色
* &amp;lbrack;Python&amp;rbrack; 允許查詢並設定圖層與效果中的統一色彩與資源
* &amp;lbrack;Python&amp;rbrack; 允許在圖層堆疊中建立與編輯文字資源
* &amp;lbrack;Python&amp;rbrack; 允許編輯圖層與效果上的活動中通道
* &amp;lbrack;Python&amp;rbrack; 允許批次操作進行單一復原/重做
* &amp;lbrack;Python&amp;rbrack; 允許載入/編輯向量來源參數
* &amp;lbrack;Python&amp;rbrack; 允許透過色彩管理編輯圖層與效果色彩屬性
* &amp;lbrack;Python&amp;rbrack; 允許查詢並建立實例化圖層
* &amp;lbrack;Python&amp;rbrack; 允許新增色彩選擇效果
* &amp;lbrack;Python&amp;rbrack; 允許控制點陣圖影像色彩管理
* &amp;lbrack;Python&amp;rbrack; 允許暫停/解除暫停引擎
* &amp;lbrack;Python&amp;rbrack; 允許導覽至兄弟節點與父節點
* &amp;lbrack;Python&amp;rbrack; 允許建立濾鏡/產生器效果
* &amp;lbrack;Python&amp;rbrack; 允許加入關卡效果
* &amp;lbrack;Python&amp;rbrack; 允許在圖層上新增智慧遮色片
* &amp;lbrack;Python&amp;rbrack; 允許建立/編輯錨點
* &amp;lbrack;Python&amp;rbrack; 允許在圖層上取得/設定遮色片
* &amp;lbrack;Python&amp;rbrack; 允許建立比較遮罩效果
* &amp;lbrack;Python&amp;rbrack; 允許查詢並使用 Substance 資源中的預設值
* &amp;lbrack;Python&amp;rbrack; 允許透過 Substance 資源的 internal_properties 函式列出預設值及其值
* &amp;lbrack;Python&amp;rbrack; 允許列出預先定義的匯出預設值
* &amp;lbrack;Python&amp;rbrack; 允許列出函式庫中可用的匯出預設
* &amp;lbrack;Python&amp;rbrack; 允許擷取匯出預設值的內容

**已修正**：

* &amp;lbrack;Crash&amp;rbrack; 用 Ctrl-Z 還原「移除著色器實例」
* &amp;lbrack;Crash&amp;rbrack; 如果最後選取是效果，請在空堆疊上建立圖層
* &amp;lbrack;SVG&amp;rbrack; 自訂裁切區域值的問題
* &amp;lbrack;自動展開&amp;rbrack;僅重新計算包裝且不改變 UV 方向會導致當機
* &amp;lbrack;拖放&amp;rbrack;外部資源造成的延遲會預載多次
* &amp;lbrack;UI&amp;rbrack; 拖放資源縮圖可隱藏圖層堆疊中的警告訊息
* &amp;lbrack;效能&amp;rbrack; 蒙蔽 UV 圖塊仍會被計算
* &amp;lbrack;USD&amp;rbrack; 在範圍選擇時標示錯誤
* &amp;lbrack;資源&amp;rbrack; 點陣圖影像在正常通道繪製並儲存專案後損壞
* &amp;lbrack;USD&amp;rbrack; 支援左手頂點網格排序
* &amp;lbrack;Substance&amp;rbrack; 重設為預設，角度元件總是回到零
* &amp;lbrack;引擎&amp;rbrack; 在模板中使用 SVG 繪製無法正常工作
* &amp;lbrack;引擎&amp;rbrack;法線貼圖筆刷筆觸在復原後會中斷
* &amp;lbrack;內容&amp;rbrack; 圖像與材質篩選器的 alpha 混合與色彩空間不正確
* &amp;lbrack;內容&amp;rbrack;瓦片產生器上的混合模式無法運作
* &amp;lbrack;內容&amp;rbrack; 直方圖掃描濾鏡在某些情況下會產生條紋
* &amp;lbrack;內容&amp;rbrack; 風格化的烘焙燈光不考慮繪製高度
* &amp;lbrack;Python&amp;rbrack; 在著色器變更後擷取實例化圖層資訊時發生意外錯誤
* &amp;lbrack;儲存&amp;rbrack;專案檔案在特定情況下「另存新檔」失敗時會遺失

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Linux&amp;rbrack;&amp;lbrack;AMD&amp;rbrack; 在 Wayland OS 的層堆疊中拖放資源
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上的右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發
* &amp;lbrack;儲存&amp;rbrack; Spp 專案檔案在特定情況下「另存為副本」失敗時遺失
* &amp;lbrack;MacOS Intel&amp;rbrack; 匯入某些預設時當機
* &amp;lbrack;Illustrator&amp;rbrack; 伺服器當機後無法匯入 AI 檔案，除非重新啟動 Painter
* &amp;lbrack;匯入&amp;rbrack;同名但副檔名不同的資產會被覆寫

## 版本 9

### 9.1.2

發布日期：**2024/01/30**&#x200B;摘要：**小規模版本，錯誤修正**

**補充**：

* &amp;lbrack;效能&amp;rbrack; 改善新專案中首次建立填充層的時間
* &amp;lbrack;效能&amp;rbrack; 縮短繁重環境地圖的載入時間
* &amp;lbrack;Substance&amp;rbrack; 允許在縮圖生成時儲存/關閉專案

**已修正**：

* 當檢視埠被修改時，先前版本專案的儲存失敗
* &amp;lbrack;當機&amp;rbrack; 使用自訂 AO 與色彩管理時重新匯入網格
* &amp;lbrack;填充投影&amp;rbrack;點擊縮放操作器會顯示「無法上色」訊息
* &amp;lbrack;筆刷&amp;rbrack; 使用 UV 對齊的繪畫會產生瑕疵
* &amp;lbrack;層堆疊&amp;rbrack;當堆疊非常長時，重新命名圖層會變慢
* &amp;lbrack;Layer Stack&amp;rbrack; 在遮罩中使用不相容濾鏡時出現錯誤訊息
* &amp;lbrack;圖層堆疊&amp;rbrack;刪除後選取範圍會切換回頂層
* &amp;lbrack;匯出&amp;rbrack; 產生的法線貼圖始終處於 3D 空間鄰居內距模式
* &amp;lbrack;匯出&amp;rbrack; 紋理 alpha 不會以 2D 檢視匯出預設產生
* &amp;lbrack;匯出&amp;rbrack; SBSAR 匯出在轉換地圖時使用方式不正確
* &amp;lbrack;Shader&amp;rbrack; Shader API 變更記錄未更新至最新 ASM 變更

**已知問題**：

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Linux&amp;rbrack;&amp;lbrack;AMD&amp;rbrack; 在 Wayland OS 的層堆疊中拖放資源
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上的右鍵選單太小
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Python&amp;rbrack; USD 匯出由 TextureStateEvent 觸發

### 9.1.1

發佈日期：**2023/12/05**&#x200B;摘要：**小規模版本、錯誤修正及傳送至 After Effects 功能**

**補充：**

* &amp;lbrack;Interop&amp;rbrack; 允許將紋理網格傳送至 After Effects（Ae 24.1）

**已修正：**

* &amp;lbrack;Fill&amp;rbrack; UV 設定為 UV 集投影不會讀取超過 2 組 UV 集
* &amp;lbrack;Crash&amp;rbrack; 使用 16K 環境地圖
* &amp;lbrack;Crash&amp;rbrack; Exr 用作影像輸入
* &amp;lbrack;Crash&amp;rbrack; 複製並貼上跨專案的路徑
* &amp;lbrack;QoL&amp;rbrack; 在貼紙模式下拖放 Alpha 資源，會在遮色片中建立 UV 投影
* &amp;lbrack;路徑&amp;rbrack; 複製路徑頂點在重新開啟專案時也會重新命名目標路徑
* &amp;lbrack;Linux&amp;rbrack; 色彩選擇可能因多個畫面而被破壞
* &amp;lbrack;自動展開&amp;rbrack;紋素密度控制的使用者介面問題
* &amp;amprack;色彩管理&amp;rbrack;UI 回饋是合理的，但引擎卻不然
* &amp;lbrack;色彩管理&amp;rbrack; 遮色片中使用者資料覆寫時色域選擇錯誤

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;在 AMD 上的 Linux Wayland 在 Layer Stack 中拖放資源時，Crash&amp;rbrack;&amp;lbrack;Linux&amp;rbrack;
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Mac&amp;rbrack; 變更 Monterey OS 上的各向異性過濾值
* &amp;lbrack;Returnration&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上的右鍵選單太小
* &amp;lbrack;Python&amp;rbrack; 由 TextureStateEvent 觸發匯出 USD 當機

### 9.1.0

發佈日期： **2023/11/07**&#x200B;摘要： **重大版本，新增 SVG 與透明度支援，以及拖放與路徑工具的改進**

**補充：**

* &amp;lbrack;SVG&amp;rbrack; 允許匯入向量檔案（SVG）
* &amp;lbrack;SVG&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新增對 SVG 專屬屬性的支援
* &amp;lbrack;SVG&amp;rbrack; 新增選項以輕鬆保留原始影像比例
* &amp;lbrack;SVG&amp;rbrack; 允許自動使用 SVG 透明透明度的 alpha 效果
* &amp;lbrack;Interop&amp;rbrack; 允許將紋理網格傳送至 After Effects（Ae 24.1 beta）
* &amp;lbrack;Interop&amp;rbrack; 新增傳送至 After Effects 的設定
* &amp;lbrack;QoL&amp;rbrack;&amp;lbrack;Assets&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 拖放至介面槽時自動匯入資產
* &amp;lbrack;QoL&amp;rbrack; 允許將外部資產拖放到圖層堆疊中
* &amp;lbrack;QoL&amp;rbrack;&amp;lbrack;圖層堆疊&amp;rbrack; 將材質從資產面板拖放到圖層堆疊中
* &amp;lbrack;QoL&amp;rbrack;&amp;lbrack;視窗&amp;rbrack; 允許拖放產生器、網格上的篩選器
* &amp;lbrack;QoL&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack; 允許將外部資產丟放到網格上
* &amp;lbrack;QoL&amp;rbrack;&amp;lbrack;投影&amp;rbrack; 新增 UV 組至 UV 組投影模式
* &amp;lbrack;QoL&amp;rbrack; 將智慧遮色片拖放為視窗與圖層堆疊中的新圖層
* &amp;lbrack;QoL&amp;rbrack; 在遮罩中使用時，為具有多輸出的產生器新增選擇器
* &amp;lbrack;QoL&amp;rbrack; 允許將單一通道影像拖放到填色效果上
* &amp;lbrack;QoL&amp;rbrack;&amp;lbrack;圖層堆疊&amp;rbrack; 使用拖放的 CTRL/ALT 修飾鍵指定在哪裡/如何建立效果/圖層
* &amp;lbrack;路徑&amp;rbrack;在路徑面板中分別切換路徑可見性
* &amp;lbrack;路徑&amp;rbrack; 允許對路徑點使用轉換操作器
* &amp;lbrack;路徑&amp;rbrack; 允許手動控制每個頂點的切線
* &amp;lbrack;路徑&amp;rbrack; 複製/貼上路徑屬性
* &amp;lbrack;路徑&amp;rbrack; 為斷線按鈕引入空白捷徑
* &amp;lbrack;Shader&amp;rbrack; 在 ASM shader 中新增對不透明度與半透明性的支援
* &amp;lbrack;Shader&amp;rbrack; 新增對 ASM 著色器吸收色彩通道的支援
* &amp;lbrack;著色器&amp;rbrack; 改善 ASM 著色器參數工具提示
* &amp;lbrack;著色器&amp;rbrack; 將半透明通道預設顏色變更為黑色
* &amp;lbrack;顯示設定&amp;rbrack; 預設啟用時間抗鋸齒
* &amp;lbrack;顯示設定&amp;rbrack; 預設啟用地下散射設定
* &amp;lbrack;Substance&amp;rbrack; 從圖形輸入/輸出新增對 ColorSpace 屬性的支援
* &amp;lbrack;Substance&amp;rbrack; 將 Substance 引擎更新至 9.0.3 版本
* &amp;lbrack;UI&amp;rbrack; 即使應用程式視窗很小，也讓情境工具列按鈕可使用。
* &amp;lbrack;自動展開&amp;rbrack;控制 UV 磚塊數值與紋素密度
* &amp;lbrack;烘焙&amp;rbrack; 預設停用 AMD GPU 的 GPU 光線追蹤
* &amp;lbrack;效能&amp;rbrack; 對 16 位元影像套用無損壓縮以減少專案佔用
* &amp;lbrack;Python&amp;rbrack; 允許在 3D 檢視中操作預設攝影機
* &amp;lbrack;Python&amp;rbrack; 透過腳本開啟匯出網格的功能
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;範例&amp;rbrack; 新增範例專案「法式餐廳餐桌」
* &amp;lbrack;內容&amp;rbrack; 更新 Substance 標誌 alpha 至新版本
* &amp;lbrack;內容&amp;rbrack; 新增三種以 SVG 為核心的材質篩選器（自訂貼紙、自訂噴塗及材質圖形）

**已修正：**

* &amp;lbrack;Crash&amp;rbrack; 在未使用對稱工具時變更操作手尺寸
* &amp;lbrack;Crash&amp;rbrack; &amp;lbrack;堆疊圖層&amp;rbrack;在未選取任何物件時建立圖層
* &amp;lbrack;Project&amp;rbrack; 網格地圖在移除未使用資源後可能會損壞
* &amp;lbrack;Project&amp;rbrack; 重新匯入或重新烘焙映像檔後的資源損毀
* &amp;lbrack;資產&amp;rbrack; 重新載入資產會將其從我的最愛中移除
* &amp;lbrack;匯入&amp;rbrack; 當資產面板出現「找不到結果」時，無法匯入資源
* &amp;lbrack;UI&amp;rbrack; 在某些情況下，情境工具列箭頭不會出現
* &amp;lbrack;Substance&amp;rbrack; 不支援布林值的並排按鈕
* &amp;lbrack;Level&amp;rbrack; 在遮罩中使用時出現錯誤的頻道標籤
* &amp;lbrack;匯出&amp;rbrack♬_lbrack;glTF&amp;rbrack; 從 Painter 匯出的 glTF/GLB 檔案沒有實體大小單位
* &amp;lbrack;內容&amp;rbrack;模糊濾鏡強度被限制為 16
* &amp;lbrack;內容&amp;rbrack; 色彩匹配濾鏡「目標顏色」影像輸入無法顯示

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;在 AMD 上的 Linux Wayland 在 Layer Stack 中拖放資源時，Crash&amp;rbrack;&amp;lbrack;Linux&amp;rbrack;
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Mac&amp;rbrack; 變更 Monterey OS 上的各向異性過濾值
* &amp;lbrack;Crash&amp;rbrack; Exr 用作影像輸入
* &amp;lbrack;Crash&amp;rbrack; 使用 16K 環境地圖
* &amp;lbrack;自動展開&amp;rbrack;紋素密度控制的使用者介面問題
* &amp;lbrack;Returnration&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 HD 螢幕上的右鍵選單太小
* &amp;lbrack;Python&amp;rbrack; 由 TextureStateEvent 觸發匯出 USD 當機
* &amp;lbrack;QoL&amp;rbrack; 在貼紙模式下拖放 Alpha 資源，會在遮色片中建立 UV 投影

### 9.0.1

發布日期： **2023/09/19**&#x200B;摘要： **小規模錯誤修正釋出，並附有多項改進**

**補充：**

* &amp;lbrack;Import&amp;rbrack; 在匯入視窗中設定預設匯入位置
* &amp;lbrack;烘焙模式&amp;rbrack; 允許將參數重設為預設值
* &amp;lbrack;烘焙&amp;rbrack;在建立專案時將烘焙設定為繪製解析度
* &amp;lbrack;對稱&amp;rbrack;從快捷鍵 Q 中解綁特定對稱操作手
* &amp;lbrack;選單&amp;rbrack; 在說明選單中新增「顯示日誌」選項
* &amp;lbrack;Viewport&amp;rbrack; 改善陰影渲染速度
* &amp;lbrack;Substance&amp;rbrack; 將引擎更新至版本 9.0.1
* &amp;lbrack;色彩管理&amp;rbrack; OCIO 設定檔可以具有任何副檔名類型
* &amp;lbrack;資產&amp;rbrack;具有「貼花」使用量的 Sbsar 資源應自動設定為 warp 投影
* &amp;lbrack;Path&amp;rbrack; 在 UI 與 Gizmos 隱藏時嘗試與路徑工具互動時顯示訊息

**已修正：**

* &amp;lbrack;Crash&amp;rbrack; Alt + 拖曳於路徑面板
* &amp;lbrack;匯入資源&amp;rbrack;移除匯入資源時隨機當機
* 匯入壓縮 GLB 檔案時當機
* 在共用 UV 的網格上繪製時出現的問題
* 重新計算或載入快取時，網格閃黑
* &amp;lbrack;內容&amp;rbrack;下拉選單中不會顯示重設參數的滑鼠右鍵選單
* &amp;lbrack;Level&amp;rbrack; 輸入滑桿依先前層級鎖定
* &amp;lbrack;AMD&amp;rbrack;&amp;lbrack;Sparse&amp;rbrack; SVT 選項若啟用會產生偽影
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 雙擊頂點時當機
* &amp;lbrack;路徑&amp;rbrack;在烘焙模式下顯示的 UI 與路徑
* &amp;lbrack;AMD&amp;rbrack; 調整可見性時紋理遺失
* &amp;lbrack;稀疏&amp;rbrack;轉動網格時解析度過低

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩

### 9.0.0

發佈日期：**2023/06/20**&#x200B;摘要：**重大發行，Paint Along 允許 3D 曲線、新基材、舊材質清理，以及 3D 曲線的新預設**

**補充：**

* &amp;lbrack;路徑&amp;rbrack; 新增沿路徑繪圖工具
* &amp;lbrack;路徑&amp;rbrack; 為路徑工具新增空白捷徑
* &amp;lbrack;路徑&amp;rbrack; 允許在現有路徑上新增點
* &amp;lbrack;路徑&amp;rbrack; 新增捷徑以退出目前建立的路徑
* &amp;lbrack;Path&amp;rbrack; 允許編輯路徑的筆刷屬性
* &amp;lbrack;路徑&amp;rbrack; 放置點時自動調整切線
* &amp;lbrack;路徑&amp;rbrack;當點移動時重新計算切線
* &amp;lbrack;路徑&amp;rbrack; 將新建立的點吸附到網格表面
* &amp;lbrack;路徑&amp;rbrack; 允許編輯每個頂點的壓力
* &amp;lbrack;路徑&amp;rbrack; 調整新建立點從鄰近點的壓力
* &amp;lbrack;路徑&amp;rbrack; 允許將點轉換為平滑/角角（切線斷點）
* &amp;lbrack;路徑&amp;rbrack; 允許立即移動新新增的點
* &amp;lbrack;路徑&amp;rbrack; 允許從現有路徑移除點
* &amp;lbrack;路徑&amp;rbrack; 允許反轉路徑方向
* &amp;lbrack;路徑&amp;rbrack; 允許在視窗中選擇路徑
* &amp;lbrack;路徑&amp;rbrack; 允許選取選取選框的路徑點
* &amp;lbrack;路徑&amp;rbrack; 引入 CTRL-A 快速鍵以選取路徑上的所有點
* &amp;lbrack;路徑&amp;rbrack; 允許關閉路徑
* &amp;lbrack;路徑&amp;rbrack; 允許在屬性中指定路徑上軸
* &amp;lbrack;路徑&amp;rbrack; 將頂點控制選單新增至情境工具列
* &amp;lbrack;路徑&amp;rbrack; 為路徑工具引入繪圖/擦除/暈染模式
* &amp;lbrack;路徑&amp;rbrack; 為視窗中的路徑建立視覺回饋
* &amp;lbrack;路徑&amp;rbrack; 新增路徑方向的視覺指示器
* &amp;lbrack;路徑&amp;rbrack; 為路徑顯示設定新增線條粗細
* &amp;lbrack;路徑&amp;rbrack; 允許隱藏路徑的使用者介面
* &amp;lbrack;路徑&amp;rbrack; 新增路徑面板以列出目前選取圖層的路徑
* &amp;lbrack;路徑&amp;rbrack; 在路徑面板中滑鼠移至路徑上時新增視覺回饋
* &amp;lbrack;路徑&amp;rbrack;每當選取路徑工具時顯示路徑面板
* &amp;lbrack;路徑&amp;rbrack; 允許在路徑面板中重新命名、刪除、複製、剪下、複製路徑
* &amp;lbrack;路徑&amp;rbrack;嘗試在 2D 視口中使用路徑工具互動時顯示訊息
* &amp;lbrack;Library&amp;rbrack; 整合新內容（路徑工具與基礎材質）
* &amp;lbrack;動態描邊&amp;rbrack; 為動態描邊新增距離屬性
* &amp;lbrack;動態描邊&amp;rbrack; 為動態描邊新增大小與間距屬性
* &amp;lbrack;動態描邊&amp;rbrack; 新增動態描邊的起始/中段/結束屬性
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 公開 USD 格式的專案設定參數
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 公開 USD 格式的專案建立參數
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 在匯出的 USD 檔案中新增專案路徑資訊
* &amp;lbrack;GLTF&amp;rbrack; 重新載入 GLTF 檔案時更新函式庫中的材質
* &amp;lbrack;Shader&amp;rbrack; 減少不同方向 UV 島的接縫偽影
* &amp;lbrack;Engine&amp;rbrack; 更新至 Substance 引擎版本 9.0

**已修正：**

* &amp;lbrack;Import&amp;rbrack; 某些帶有材質的 GLB 在 Painter 中無法取得材質
* &amp;lbrack;AMD&amp;rbrack; 所有 3D 投影填色邊框上的工影
* &amp;lbrack;引擎&amp;rbrack;切換圖層可見性時貼圖會中斷
* &amp;lbrack;引擎&amp;rbrack; 在切換混合模式時，某些地方的貼圖會顯示空白
* &amp;lbrack;引擎&amp;rbrack; 紋理/投影在某些情況下是空的扭曲模式
* &amp;lbrack;Iray&amp;rbrack; 儲存渲染時，迭代次數重設為 0
* &amp;lbrack;記錄&amp;rbrack; 執行檔案>新檔時的 USD 錯誤訊息

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;層堆疊&amp;rbrack;輸入來源未按層儲存

## 版本 8

### 8.3.1

發行日期： **2023/04/27**

**補充：**

* &amp;lbrack;烘焙模式&amp;rbrack; 新增（空白）快速鍵以顯示或隱藏視窗視覺化
* &amp;lbrack;烘焙模式&amp;rbrack; 使用「隱藏烘焙網格」按鈕時總是顯示低多邊形
* &amp;lbrack;烘焙模式&amp;rbrack;根據目前材質集顯示名稱匹配的後綴
* &amp;lbrack;匯入&amp;rbrack; 新增對 GLTF 二進位檔案（glb）的支援
* &amp;lbrack;紋理集清單&amp;rbrack; 新增選單以選取或建立著色器實例
* &amp;lbrack;紋理集清單&amp;rbrack; 允許快速變更紋理集與 UV 圖塊解析度
* &amp;lbrack;物理尺寸&amp;rbrack; 在 UV 投影中使用物理尺寸時改善操作手的行為
* &amp;lbrack;UI&amp;rbrack; 將「另存新檔」重新帶回主檔案選單
* &amp;lbrack;UI&amp;rbrack; 在 UI 版面中儲存檢視選擇（僅 2D、僅 3D、兩者皆有）
* &amp;lbrack;USD&amp;rbrack;在專案建立時出現不支援的 USD 圖形時出現較模糊的錯誤訊息
* &amp;lbrack;Python&amp;rbrack; 新增烘焙事件以追蹤烘焙進度
* &amp;lbrack;Python&amp;rbrack; 允許取消烘焙
* &amp;lbrack;Python&amp;rbrack; 在匯出時為檔案類型與位元深度揭露「基於輸出範本」
* &amp;lbrack;Python&amp;rbrack; 揭露 TextureStateEvent.Update 的刷新時間

**已修正：**

* &amp;lbrack;當機&amp;rbrack; 關閉專案時罕見當機
* &amp;lbrack;Crash&amp;rbrack; &amp;lbrack;Baking&amp;rbrack; 在特定專案上啟用網格地圖同步，並使用高度或曲率
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Scripting&amp;rbrack; 在建立著色器實例後新增材質時當機
* &amp;lbrack;烘焙模式&amp;brack;中性材料中的AO強度不會影響
* &amp;lbrack;烘焙模式&amp;rbrack;在模型載入前切換至烘焙模式時當機
* &amp;lbrack;烘焙模式&amp;rbrack;烘焙流程標籤中缺少錯誤訊息
* &amp;lbrack;烘焙模式&amp;rbrack;中性材質設定在重新匯入網格後不會生效
* &amp;lbrack;烘焙模式&amp;rbrack;視窗分隔符會全域儲存，而非單一模式
* &amp;lbrack;烘焙模式&amp;rbrack;視覺化問題：平均法線不會改變籠子表面
* &amp;lbrack;色彩管理&amp;rbrack; 當存在 OCIO env var 時，自動偵測色彩空間設定會被停用
* &amp;lbrack;內容&amp;rbrack; 遮罩輪廓濾鏡在高度輸入時出現瑕疵
* &amp;lbrack;內容&amp;rbrack; 斜率模糊濾鏡強度滑桿鎖定在 1.0
* &amp;lbrack;Interop&amp;rbrack; 無法從 Sampler 建立使用 GLTF 的專案
* &amp;lbrack;圖層堆疊&amp;rbrack;投影平鋪值未正確更新於操作手中
* &amp;lbrack;Linux&amp;rbrack; 在 HDPI 超過 100% 時，繪圖板筆與游標之間的偏移
* &amp;lbrack;Python&amp;rbrack; 建立專案後重新匯入網格時當機
* &amp;lbrack;Substance&amp;rbrack; 在重新匯入網格後，3D 噪音會中斷
* &amp;lbrack;UV 磚塊&amp;rbrack; UV 投影的偏移量被夾為 1
* &amp;lbrack;視窗&amp;rbrack;直線視覺回饋不再可見
* &amp;lbrack;WhatsNew&amp;rbrack; 功能標題的行回碼錯誤

**已知問題：**

* &amp;lbrack;Import&amp;rbrack; 某些帶有材質的 GLB 在 Painter 中無法取得材質

### 8.3.0

*（發布日期：2023* 年 1 月 10 日）摘要： **重大釋出，新增烘焙模式、新增 USD 檔案匯入與匯出功能，並支援 UV 投影的實體尺寸**

**補充：**

* &amp;lbrack;烘焙模式&amp;rbrack;全新烘焙模式，專為烘焙流程設計

* &amp;lbrack;烘焙模式&amp;rbrack; 將快速鍵切換至烘焙模式至 F8

* &amp;lbrack;烘焙模式&amp;rbrack;在視窗中新增開始與取消烘焙按鈕

* &amp;lbrack;烘焙模式&amp;rbrack; 在材質組合清單中新增烘焙選項

* &amp;lbrack;烘焙模式&amp;rbrack; 新增網格地圖烘焙器視窗以選取烘焙器

* &amp;lbrack;烘焙模式&amp;rbrack; 新增網格地圖設定視窗以編輯烘焙設定

* &amp;lbrack;烘焙模式&amp;rbrack; 新增新的烘焙記錄視窗以追蹤烘焙過程

* &amp;lbrack;烘焙模式&amp;rbrack;將烘焙參數與復原動作新增至歷史視窗

* &amp;lbrack;烘焙模式&amp;rbrack; 在網格地圖設定中新增麵包屑

* &amp;lbrack;烘焙模式&amp;rbrack; 在網格貼圖烘焙工具視窗中新增網格地圖縮圖

* &amp;lbrack;烘焙模式&amp;rbrack; 在 3D 視口中新增可摺疊視覺化設定選單

* &amp;lbrack;烘焙模式&amp;rbrack; 新增視覺化設定以顯示或隱藏高多邊形網格

* &amp;lbrack;烘焙模式&amp;rbrack; 新增視覺化設定以顯示或隱藏籠狀網格與線框

* &amp;lbrack;烘焙模式&amp;rbrack; 新增視覺化設定以顯示或隱藏低多邊形網格

* &amp;lbrack;烘焙模式&amp;rbrack; 新增視覺化設定，將無 UV 接縫的硬邊顯示為錯誤

* &amp;lbrack;烘焙模式&amp;rbrack;在視窗中通知若烘焙日誌未顯示，則發生網格與烘焙錯誤

* &amp;lbrack;烘焙模式&amp;rbrack; 新增動作以同步所有材質集的烘焙設定

  在 Mesh Map Baker 視窗中，每個 baker（以及共用設定）可以透過點擊其名稱旁的連結圖示，在 Texture Sets 之間同步。 此操作會開啟視窗，允許選擇哪些材質集將共享相同參數。

* &amp;lbrack;烘焙模式&amp;rbrack;新增動作以複製並貼上烘焙器設定

  在網格貼圖烘焙器視窗中，有可複製並套貼每個烘焙器設定的動作，可透過視窗頂端的專用選單或右鍵右鍵選單，將每個烘焙器設定複製並套入貼圖集。

* &amp;lbrack;烘焙模式&amp;rbrack; 在烘焙記錄中新增按鈕，從錯誤跳到正確設定

  當烘焙器失敗或網格無法正確載入時，烘焙日誌中會出現錯誤訊息。 訊息旁的按鈕可切換網格地圖烘焙器與網格地圖設定視窗，以顯示相關設定。 這有助於更容易找出問題根源，進而修復它。

* &amp;lbrack;烘焙模式&amp;rbrack; 新增選單以管理材質集與烘焙者選擇

  在「材質集清單」和「網格貼圖烘焙器」視窗中，新增了一個小動作選單，幫助複製、反轉選取範圍。

* &amp;lbrack;烘焙模式&amp;rbrack;依材質集分割烘焙器選取清單

* &amp;lbrack;烘焙模式&amp;rbrack; 依材質集分割常用設定

* &amp;lbrack;烘焙模式&amp;rbrack;載入高多邊形與籠狀網格，且介面不會凍結

* &amp;lbrack;烘焙模式&amp;rbrack; 使用視窗進度條顯示網格載入

* &amp;lbrack;烘焙模式&amp;rbrack; 在烘焙記錄中新增網格載入狀態

* &amp;lbrack;烘焙模式&amp;rbrack;允許在烘焙期間於視窗中旋轉網格

* &amp;lbrack;烘焙模式&amp;rbrack; 根據目前網格視窗可見度設定烘焙順序

* &amp;lbrack;烘焙模式&amp;rbrack;在視窗中顯示隱含烘焙籠

  當不使用自訂籠狀網格檔案時，系統會自動產生籠狀網格並在視窗中顯示。 它的大小將根據烘焙共用設定中的最大正面距離參數來決定。 籠狀網格用來表示低多邊形與高多邊形之間的匹配距離。

* &amp;lbrack;烘焙模式&amp;rbrack; 在烘焙記錄中顯示「依名稱匹配」網格名稱的匹配清單

* &amp;lbrack;烘焙模式&amp;rbrack; 使用中性材質在視窗中顯示 3D 模型

* &amp;lbrack;烘焙模式&amp;rbrack;在烘焙模式下停用引擎計算

* &amp;lbrack;烘焙模式&amp;rbrack;在烘焙進行中退出應用程式時顯示警告

* &amp;lbrack;Bakers&amp;rbrack; 更新抗鋸齒設定標籤

  抗鋸齒設定值已重新命名為「超取樣」，並明確設定了乘數值以說明其行為。

* &amp;lbrack;Bakers&amp;rbrack; 更新 bakers 至 2.5.7 版本。

* &amp;lbrack;USD&amp;rbrack; 匯入與匯出通用場景描述（USD）檔案

* &amp;lbrack;USD&amp;rbrack; 在選擇 USD 檔案時，將 USD 選項新增至「新專案」視窗

* &amp;lbrack;USD&amp;rbrack; 新增範圍與變體選擇視窗

  匯入 USD 檔案時，在「新增專案」或「專案設定」視窗中點擊變更按鈕，可選擇要匯入 USD 檔案的哪一部分及其變體。

* &amp;lbrack;USD&amp;rbrack; 新增細分層級選項

  當建立包含細分的 USD 網格檔案的新專案時，可以使用滑桿選擇細分的層級。 專案將使用細分網格建立。 等級可以透過專案設定來修改。

* &amp;lbrack;USD&amp;rbrack; 匯入特定框架下的 USD 蒙皮網格

  當建立包含動畫的 USD 網格檔的新專案時，可以使用反映嵌入時間軸序列的滑桿選取影格。 框架可透過專案設定進行修改。

* &amp;lbrack;USD&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 新增匯出 USD 檔案的選項

  在匯出材質視窗新增匯出美元核取方塊。 勾選後，允許匯出 USD 檔案以及使用任何範本的貼圖。

* &amp;lbrack;USD&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 新增 USD 檔案格式至 mesh 匯出

* &amp;lbrack;USD&amp;rbrack; 將現有的「USD PBR Metal Roughness」匯出預設重新命名為更明確的設定

  先前稱為「USD PBR Metal Roughness」的 USD 匯出範本，仍可透過 USDz （Apple AR）>匯出紋理>輸出範本存取。

* &amp;lbrack;自動展開&amp;rbrack;新增鎖定方向以進行包裝

  新增自動展開設定選項，允許在使用包裝功能時保留現有 UV 島的方向。 可透過「新專案」>「自動展開」選項> UV 島嶼方向存取。

* &amp;lbrack;實體尺寸&amp;rbrack; 新增設定以自動在填色效果/圖層中使用實體尺寸

  新增選項，可在使用具有嵌入物理尺寸的材質時自動切換至物理尺寸比例。 可透過「新建專案」或透過「編輯>專案設定」啟用，>實體尺寸>切換器填充層縮放至實體尺寸，以指定材料。

* &amp;lbrack;實體尺寸&amp;rbrack; 顯示實體尺寸以供 UV 投影

  現在 UV 投影支援實體尺寸縮放——它能根據網格的物理尺寸自動調整材質大小。 可透過填色圖層或效果屬性視窗中的「縮放」>「實體尺寸」來選取。

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許查詢應用程式版本

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;JavaScript&amp;rbrack; 更新 API 以匹配新的烘焙參數

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 烘焙模組：編輯烘焙參數

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 烘焙模組：啟動/取消烘焙

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 烘焙模組：選擇曲率方法

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 烘焙模組：烘焙師/UV 圖塊的選擇

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 烘焙模組：同步所有材質集的烘焙設定

* &amp;lbrack;SVT&amp;rbrack; 啟用 AMD GPU 的稀疏硬體支援

  Sparse Virtual Textures 系統的硬體加速現在可以透過 AMD GPU 啟用。 此設定會在一般偏好設定中自動啟用。

* &amp;lbrack;投影&amp;rbrack; 重新命名圓柱投影參數

  參數「汽缸蓋剔除」已改名為「背面剔除」，以更準確呈現其動作。 相關工具提示已相應調整。

* &amp;lbrack;Project&amp;rbrack; 將應用程式版本儲存在專案中，並透過腳本擷取

  自 8.2 版本起，應用程式版本現在儲存時會儲存在 spp 檔案中。 此版本號可透過 Python API 專案模組中的函式 last_saved_substance_painter_version（） 取得。 對於 8.2 之前建立的專案，回傳的值將為空。

* &amp;lbrack;匯入&amp;rbrack; 改善 3D 模型的整體匯入時間

  我們改善了網格的整體匯入時間。 例如，減少載入高多邊形網格以進行烘焙的等待時間。 此優化特別適用於 OBJ 檔案的載入。

**已修正：**

* &amp;lbrack;Crash&amp;rbrack; 在特定堆疊中切換濾波器頻道

* &amp;lbrack;Mac&amp;rbrack;&amp;lbrack;M1&amp;rbrack; 建立填色圖層並離開圖層堆疊時當機

  此問題可透過升級至 Mac OS 13（Ventura）來解決。

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 使用 ui.add_dock_widget（） 類型錯誤時當機

* &amp;lbrack;烘焙&amp;rbrack;烘焙失敗時日誌中出現不完整錯誤訊息

* &amp;lbrack;烘焙&amp;rbrack;烘焙完成時記憶體不會釋放

* &amp;lbrack;引擎&amp;rbrack; 變更效果可見性時，貼圖快取不會更新

* &amp;lbrack;匯出&amp;rbrack; 2D 檢視隨機匯出均勻地圖

* &amp;lbrack;Project&amp;rbrack; 儲存大網格專案時記憶體分配錯誤

* &amp;lbrack;Viewport&amp;rbrack; TAA 在某些情況下會造成繪製瑕疵

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;層堆疊&amp;rbrack;輸入來源未按層儲存

### 8.2.0

*（發布日期：2022* 年 10 月 6 日）摘要： **重大釋出，新增入門面板（新增歡迎面板與新功能面板）、匯出至SBSAR、資料夾效果、多項生活品質改善及錯誤修正。**

**補充：**

* &amp;lbrack;Onboarding&amp;rbrack; Onboardpanel（歡迎新使用者）

  新增歡迎畫面，當新 CC 用戶首次開啟 Painter 時。

* &amp;lbrack;Onboarding&amp;rbrack; 新增面板提升新功能可探索性

  新增了一個「新功能介紹」畫面，顯示主要新功能。 在重大更新後首次開啟 Painter 時會自動顯示，並可透過說明>新功能功能再次存取。

* &amp;lbrack;Onboarding&amp;rbrack; 重新命名舊版 歡迎使用「主畫面」

  舊的歡迎畫面改名為主畫面，以避免與新歡迎畫面混淆。

* &amp;lbrack;UI&amp;rbrack; 解決高 DPI 螢幕縮放問題

  提升 Painter UI 在高畫質螢幕上的適配，並支援自訂顯示縮放。

* &amp;lbrack;UI&amp;rbrack; 避免在使用者介面中出現持續錯誤訊息

  先前專案的錯誤訊息現在已從底部狀態列移除。

* &amp;lbrack;UI&amp;rbrack; 重製儲存選單

  額外的存檔選項現在會被分組在子選單中，有些則會重新命名以保持一致性。

* &amp;lbrack;UI&amp;rbrack; 儲存與匯出/分享 UI 版面配置

  在視窗選單中新增了將 UI 版面儲存為檔案並重新載入的動作。 繪製與渲染版面會分別儲存。 「substance_painter.ui」新增了各種功能，用來儲存、重置和載入 UI 版面配置。

* 新增複製/貼上動作以調整混合模式/圖層不透明度

  在圖層右鍵選單中新增了「混合選項」新項目。 它允許將所有通道的混合模式與透明度從一個圖層複製貼到另一個圖層。

* 將混合模式/不透明度套用到圖層的所有通道

  新增了圖層混合模式與不透明度的右鍵功能，允許將目前點擊的設定套用到所有通道。

* 使用鍵盤快速鍵（CTRL+SHIFT+R）重新載入網格

  新增可編輯的捷徑，可重新載入網格檔案並保留最後可用的設定。 也可以透過「編輯」>「重新匯入網格」來存取。

* 將 Substance 參數重設為預設值

  在 .sbsar 資源底部的「內容」中新增一個按鈕，可將資源重設為預設值。

* 將畫筆重設為預設

  在屬性的畫筆區段新增了一個新選單，可將畫筆重設為預設的基本畫筆。

* 按右鍵將個別物質參數重設為預設值

  新增可透過右鍵點擊重設 .sbsar 資源內個別參數的功能。

* &amp;lbrack;資產面板&amp;rbrack;「釘選」最愛資產，顯示在資產面板頂端

  新增了一個右鍵點擊功能，可將資產置於面板頂端作為最愛。 你也可以透過「已儲存搜尋」查看所有喜愛的資產。

* &amp;lbrack;資產面板&amp;rbrack; 刪除、重新載入及重新命名資產

  新增了右鍵選單選項，可刪除、重新載入及重新命名使用者資料庫中的資產。 它們會直接從磁碟庫位置刪除，然後從原始位置重新載入。 像 .abr 或 .sbsar 這類套件中的資產無法單獨編輯。

* &amp;lbrack;色彩選取&amp;rbrack; 為色彩選取效果新增混合模式

* &amp;lbrack;堆疊層&amp;rbrack; 在濾鏡上新增混合模式與透明度

* &amp;lbrack;Layer stack&amp;rbrack; 允許填色圖層/效果的平鋪值大於 128

* &amp;lbrack;層疊&amp;rbrack;用於填充圖層/效果中圓柱形投影的圓柱蓋

  填充圖層屬性中的圓柱投影現在可選擇移除圓柱蓋。

* &amp;lbrack;Log&amp;rbrack; 在嘗試建立 UV Tile 專案時，如果網格零件處於負空間，則顯示錯誤訊息

  新增更清晰的錯誤訊息：當建立 UV Tile 專案失敗時，因為 UV 零件位於負空間中。

* &amp;lbrack;專案&amp;rbrack; 開啟專案時，在錯誤訊息「資料過於近期」中標示版本

  當開啟對應用程式來說過於新的專案時，錯誤訊息現在會顯示專案版本，以便更容易辨識正確的應用程式版本。

* &amp;lbrack;Viewport&amp;rbrack; 允許從下方點亮網格

  在「相機>環境設定>顯示設定中新增環境對齊參數，設定為「本地」時，將環境映射光照與相機對齊。

* &amp;lbrack;Viewport&amp;rbrack; 在視窗中檢視 R、G、B 和 Alpha（單顯示模式）

  在「顯示設定」>「視窗設定」>通道顯示中，有一個新的「色彩通道」設定，允許在單一顯示模式下只顯示通道的 R、G、B 或 Alpha 部分。

* &amp;lbrack;著色器&amp;rbrack; 允許在材質分層著色器中將使用者通道設定為 RGBA

  在著色器中設定材質分層的「貼圖集通道」設定時，現在可以指定通道格式以偏離預設值。 這特別允許請求彩色使用者通道，而非僅灰階。

* &amp;lbrack;匯出&amp;rbrack; 允許將材質匯出為 SBSAR

  透過「檔案>匯出貼圖」視窗匯出貼圖時，可選擇 SBSAR（Substance Archive）檔案格式，將材質重新組合在一起。 SBSAR 的內容由所使用的輸出範本所驅動。 SBSAR 檔案格式也可以在匯出預設中設定。 使用混合配置（SBSAR + 其他格式）時，針對某個 SBSAR 的貼圖會被分組，其餘則與之一併匯出。

* &amp;lbrack;匯出&amp;rbrack; EXR 檔案格式的 Expose 16bit 選項

  匯出 EXR 材質檔案時，現在可以在匯出材質視窗中選擇 16f 位元（Half-Float）或 32f 位元（Float）（無論是匯出設定還是匯出預設）。 舊專案和舊匯出預設會預設為 16f 位元，以反映舊有的行為。

* &amp;lbrack;Python&amp;rbrack; 新增事件以知道紋理集何時被修改

  新的「substance_painter.event.TextureStateEvent」可讓使用者知道紋理集是否因塗色筆觸、新增通道或移除通道而被修改。

* &amp;lbrack;Python&amp;rbrack; 允許在材質設定中取得並設定網格映射資源

  「substance_painter.project」模組新增了取用與設定網格地圖資源的功能。 這些函數可用來更新由貼圖集設定所參考的網格貼圖。

* &amp;lbrack;Plugins&amp;rbrack; 移除取得其他 JS 外掛的選項

  移除了取得 JavaScript 外掛的選項，因為它們是託管在已棄用的 Share 網站上的。

* &amp;lbrack;內容&amp;rbrack; 新增 Roblox 範本並匯出預設

  新增了 Roblox「材質變體」與「表面外觀」專案範本與匯出預設，讓匯出 PBR 材質貼圖至 Roblox 更簡單。 可透過「檔案>新增專案」視窗存取該範本。

* 更新 Substance 引擎至最新版本（8.6.3）

* &amp;lbrack;Steam&amp;rbrack; 為 Apple Silicon 晶片組（Apple M1 / M2）優化建置

**已修正：**

* 使用 16k exr 時當機

* &amp;lbrack;Crash&amp;rbrack; Ctrl Z 刪除著色器實例後

* &amp;lbrack;Iray&amp;rbrack; 對某些著色器來說，IoR 被封鎖為 1

* &amp;lbrack;Win&amp;rbrack;&amp;lbrack;Baking&amp;rbrack; 某些高多邊形無法載入

* &amp;lbrack;色彩管理&amp;rbrack; 使用濾鏡的 UI 色彩空間名稱錯誤

* &amp;lbrack;Python&amp;rbrack; 由匯入函數回傳的資源物件沒有型別

  在 Python 匯入 Substance 套件時，函式會回傳套件本身，而不是其圖形。 資源模組現在提供函數與參數，用以擷取 Substance 套件的圖形。

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;層堆疊&amp;rbrack;輸入來源未按層儲存
* &amp;lbrack;繪畫&amp;rbrack; 時間抗鋸齒在某些情況下會造成繪畫時出現偽影
* &amp;lbrack;匯出&amp;rbrack; 2D 檢視隨機匯出均勻地圖

### 8.1.3

*（發布日期：2022* 年 8 月 25 日）摘要： **小規模錯誤修正釋出**

**補充：**

* 更新至 Iray SDK 1.6

**已修正：**

* &amp;lbrack;Shader&amp;rbrack; 因舊有故障著色器而當機
* &amp;lbrack;材料分層&amp;rbrack; 在重新開啟專案時，材料可能會消失

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;層堆疊&amp;rbrack;輸入來源未按層儲存
* &amp;lbrack;Crash&amp;rbrack; Ctrl Z 刪除著色器實例後
* &amp;lbrack;Iray&amp;rbrack; 對某些著色器來說，IoR 被封鎖為 1

### 8.1.2

*（發布日期：2022* 年 7 月 19 日）摘要： **小規模錯誤修正釋出**

**補充：**

* &amp;lbrack;自動展開&amp;rbrack;新增選項「為有機網格優化」以選擇分割演算法
* &amp;lbrack;實體尺寸&amp;rbrack; 在新專案與專案設定中顯示單位選項
* &amp;lbrack;色彩管理&amp;rbrack; 使用 ACE 時預設使用顯示器顯示
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 建立專案時請考慮 ACE env-var 預設檔
* &amp;lbrack;色彩管理&amp;rbrack; 在設定變更時，於新專案視窗中重設色彩管理設定
* &amp;lbrack;色彩管理&amp;rbrack; 在存在 env-var 時停用 OCIO 設定存取
* &amp;lbrack;色彩管理&amp;rbrack; 當參數不再存在時，安全更新 ACE 設定
* 將 Substance Engine 更新至 8.6.0 版本
* &amp;lbrack;匯出&amp;rbrack; 新增具位移支援的 GLTF 匯出預設
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 擷取資源資訊（包括自訂元資料）
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 將函數新增至每個材質集的網格名稱查詢清單
* &amp;lbrack;內容&amp;rbrack; 新增新的 Blender 範本並匯出預設

**已修正：**

* &amp;lbrack;MacOS&amp;rbrack; 在某些情況下啟動 Iray 時會當機
* &amp;lbrack;縮圖&amp;rbrack;架架縮圖無法正確載入
* 多個 UV 通道會被忽略
* &amp;lbrack;自動展開&amp;rbrack;分割長島時不必要的計算
* &amp;lbrack;自動展開&amp;rbrack;選項避免未考慮的長島
* &amp;lbrack;自動展開&amp;rbrack;重新封裝 UV 時額外資料（頂點顏色）遺失
* &amp;lbrack;UI&amp;rbrack; 在啟用色彩管理時，屬性視窗中的水平捲軸
* &amp;lbrack;色彩管理&amp;rbrack; OCIO 設定缺少substance_3d_painter_standard_srgb角色
* &amp;lbrack;Generator&amp;rbrack; 使用者資料的錯誤使用「已停用」
* &amp;lbrack;色彩管理&amp;rbrack; 色彩空間「不相容」下拉選單不應可點擊
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Shader&amp;rbrack; sRGB override define 不再有效
* &amp;lbrack;Generator&amp;rbrack; 使用者資料的錯誤使用「停用」
* &amp;lbrack;圖層堆疊&amp;rbrack; UV Tiles 專案的破損預覽
* &amp;lbrack;Shader&amp;rbrack; API 文件尚未完全更新 Bent Normals
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;互通性&amp;rbrack; 無法以特殊字元傳送至 Stager
* &amp;lbrack;內容&amp;rbrack; 部分筆刷預設縮圖為空白或過暗

**已知問題：**

* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩
* &amp;lbrack;層堆疊&amp;rbrack;輸入來源不會按層儲存
* &amp;lbrack;Crash&amp;rbrack; Ctrl Z 刪除著色器實例後
* &amp;lbrack;Iray&amp;rbrack; 對某些著色器來說，IoR 被封鎖為 1
* &amp;lbrack;Shader&amp;rbrack; 因舊有故障著色器而當機

### 8.1.1

*（發布日期：2022* 年 6 月 28 日）摘要： **小版本熱修補**

**補充：**

* &amp;lbrack;圖層堆疊&amp;rbrack;按住 Alt 點擊遮色片不會再取消選取效果

**已修正：**

* &amp;lbrack;Crash&amp;rbrack; 以單人檢視模式開啟已儲存的舊專案
* &amp;lbrack;Crash&amp;rbrack; 在屬性中刪除產生器
* &amp;lbrack;貼圖集設定&amp;rbrack; Normal/Ambient Occlusion 混合與高度調整為法線的方法都壞掉了
* &amp;lbrack;匯出&amp;rbrack; 使用擴散內距匯出材質會呈現黑色貼圖

**已知問題：**

* &amp;lbrack;MacOS&amp;rbrack; 在 Monterey 上啟動 Iray 時當機
* &amp;lbrack;預覽縮圖&amp;rbrack;使用錨點時，簡化縮圖不會更新
* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩

### 8.1.0

*（發布日期：2022* 年 6 月 7 日）摘要： **重大版本，支援 ICC，根據實體尺寸資料調整材料比例，新增烘焙師，彩色吸管改良，以及一系列額外內容**

**補充：**

* &amp;lbrack;色彩管理&amp;rbrack; 新增對 Adobe 色彩引擎（ACE）ICC 設定檔的支援
* &amp;lbrack;色彩管理&amp;rbrack; 新增對「Adobe 98 RGB」作為 ICC 工作色彩空間的支援
* &amp;lbrack;色彩管理&amp;rbrack; 允許透過設定檔設定 ACE/ICC 設定
* &amp;lbrack;色彩管理&amp;rbrack; 允許在 Colour Picker 中以 Legacy 模式輸入線性色彩值
* &amp;lbrack;色彩管理&amp;rbrack; 允許指定用於在 UI 外部選取顏色的色彩設定檔
* &amp;lbrack;色彩管理&amp;rbrack; 記住視窗中最後選擇的顯示值
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Substance&amp;rbrack; 讓產生器/濾鏡在色彩管理中正常運作
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Substance&amp;rbrack; 新增新的色彩空間覆寫關鍵字 $working 和 $standardsrgb
* &amp;lbrack;實體尺寸&amp;rbrack;&amp;lbrack;引擎&amp;rbrack; 從網格擷取實體尺寸資訊
* &amp;lbrack;物理尺寸&amp;rbrack;&amp;lbrack;引擎&amp;rbrack; 物理尺寸計算
* &amp;lbrack;實體尺寸&amp;rbrack;在使用者介面中公開使用實體尺寸的選項
* &amp;lbrack;實體尺寸&amp;rbrack; 在視窗中新增視覺輔助工具
* &amp;lbrack;烘焙&amp;rbrack; 新增高度烘焙器
* &amp;lbrack;烘焙&amp;rbrack; 新增彎曲法線烘焙器
* &amp;lbrack;烘焙&amp;rbrack; 新增不透明度烘焙器
* &amp;lbrack;吸管→滑鼠旁新增的彩色吸管預覽及色彩管理
* &amp;lbrack;吸管&amp;rbrack; 重新開啟時，色彩選擇面板會重新出現在最後的位置
* &amp;lbrack;吸管&amp;rbrack;材質選擇器的新圖示
* &amp;lbrack;吸管&amp;rbrack; 色彩管理色彩選擇器的通道預覽
* &amp;lbrack;滴管&amp;rbrack; 為吸管新增點擊選取功能
* &amp;lbrack;吸管&amp;rbrack; 材質選擇器不再啟動非啟用通道
* &amp;lbrack;吸管器&amp;rbrack; 允許使用吸管並使用快捷鍵
* &amp;amprack;吸管&amp;rbrack; 吸管會擷取相關頻道（如適用）
* &amp;lbrack;吸管器&amp;rbrack;進入色彩選擇模式會停用所有捷徑
* &amp;lbrack;吸管&amp;rbrack; 移除六角欄位的自動選取
* &amp;lbrack;吸管&amp;rbrack;使用材質選擇器時不要關閉面板
* &amp;lbrack;吸管器&amp;rbrack;當無法選取頻道時，新的停用狀態
* &amp;lbrack;匯出&amp;rbrack; 為 glTF 匯出新增切線屬性
* 將 Substance Engine 更新至 v8.4
* 更新自動展開至0.9.0
* 更新至Qt 5.15.8
* 更新至 Python 3.9
* &amp;lbrack;著色器&amp;rbrack; 新增對彎曲法線著色的支援
* &amp;lbrack;MacOS&amp;rbrack; 支援 3DConnexion SpaceMouse
* &amp;lbrack;Python&amp;rbrack; 記錄 API 中使用的 Python 版本
* &amp;lbrack;內容&amp;rbrack; 新增 6 種 3D 音效，包含 105 種預設
* &amp;lbrack;內容&amp;rbrack; 20張全新 grunge 地圖與 2 種布料摺疊圖樣
* &amp;lbrack;內容&amp;rbrack; 更新「Mesh maps」匯出預設以使用新的烘焙工具
* &amp;lbrack;內容&amp;rbrack;模糊、斜率與變形濾鏡取決於材質集解析度
* &amp;lbrack;內容&amp;rbrack; 更新範例專案以使用這 3 個新烘焙工具

**已修正：**

* &amp;lbrack;glTF&amp;rbrack; 無法開啟帶有特殊字元的 glTF
* &amp;lbrack;引擎&amp;rbrack; 具各向異性與 SVT 停用的雜件
* &amp;lbrack;MacOS&amp;rbrack;&amp;lbrack;M1&amp;rbrack; 智慧材質無法正確顯示
* &amp;lbrack;網格處理&amp;rbrack; 無法從 Modeler 匯入網格
* &amp;lbrack;UI&amp;rbrack; 啟用色彩管理的新專案視窗中的水平捲軸
* &amp;lbrack;色彩管理&amp;rbrack; 部分 OCIO 設定時，色彩選擇器缺少工作空間值
* &amp;lbrack;色彩管理&amp;rbrack; 視窗中的筆刷預覽未進行色彩管理
* &amp;lbrack;SpaceMouse&amp;rbrack; Pivot 不會因焦點變更而立即更新，有時甚至會從模型中移除
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 匯出的美元檔案結構錯誤
* 匯出時的環境遮蔽問題
* &amp;lbrack;內容&amp;rbrack; 更新縮圖網格以符合預覽球體範例專案

**已知問題：**

* 使用擴散內距匯出貼圖會渲染黑色貼圖
* 正常/環境遮蔽混音出問題
* &amp;lbrack;MacOS&amp;rbrack; 在某些罕見情況下啟動 Iray 時當機
* &amp;lbrack;預覽縮圖&amp;rbrack;使用錨點時簡化縮圖不會更新
* &amp;lbrack;色彩管理&amp;rbrack; 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩

## 版本 7

### 7.4.3

*（發布日期：2022* 年 4 月 11 日）摘要： **在 2D 視窗中支援 3Dconnexion SpaceMouse 的錯誤修正**

**補充：**

* &amp;lbrack;SpaceMouse&amp;rbrack; 支援 3DConnexion SpaceMouse 於 2D 視窗中

**已修正：**

* &amp;lbrack;色彩選擇器&amp;rbrack;無法在十六進位欄位中書寫
* &amp;lbrack;色彩管理&amp;rbrack;投影模式下使用的資源不會在覆蓋層中進行色彩管理
* &amp;lbrack;色彩管理&amp;rbrack;錯誤不會在日誌中回報
* &amp;lbrack;SpaceMouse&amp;rbrack; 如果使用者沒有 SpaceMouse，請移除通用錯誤訊息
* &amp;lbrack;SpaceMouse&amp;rbrack; 載入專案時，樞軸點始終隱藏
* &amp;lbrack;Bakers&amp;rbrack;「平均法線」設定在 UV Tile 專案中無效
* &amp;lbrack;UV Tile&amp;rbrack; 在重新載入不同圖塊的網格時，非啟用的 UV 圖塊覆蓋層會消失
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 遠端腳本故障
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 無法從 API 查詢多個通道，且會產生錯誤
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 使用 ProjectEditionEntered 事件時當機
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 呼叫 get_active_stack（） 時當機

**已知問題：**

* 3Dconnexion SpaceMouse 不支援 MacOS
* &amp;lbrack;UI&amp;rbrack; 在某些情況下，新專案視窗中會出現帶有色彩管理功能的水平捲軸
* &amp;lbrack;Mac M1&amp;rbrack; 智慧材質無法正確顯示

### 7.4.2

*（發布日期：2022* 年 3 月 8 日）摘要： **修正支援 3Dconnexion SpaceMouse 及色彩管理（OCIO）改進的錯誤**

**補充：**

* &amp;lbrack;SpaceMouse&amp;rbrack;&amp;lbrack;Windows&amp;rbrack; 在 3D Viewport 中支援 3Dconnexion SpaceMouse 以進行導覽
* &amp;lbrack;SpaceMouse&amp;rbrack;&amp;lbrack;Windows&amp;rbrack; 3D Viewport 中 Pro 與 Enterprise SpaceMouse 模型的基本快捷鍵/快捷鍵
* &amp;lbrack;SpaceMouse&amp;rbrack;&amp;lbrack;Windows&amp;rbrack; 3D Viewport 中的專用旋轉中心圖示
* &amp;lbrack;色彩管理&amp;rbrack; 使用 OCIO 設定中的角色變更預設設定
* &amp;lbrack;色彩管理&amp;rbrack; 色彩小工具的屬性視窗進行色彩管理
* &amp;lbrack;色彩管理&amp;rbrack; 材質預覽屬性視窗的色彩管理
* &amp;lbrack;色彩管理&amp;rbrack; 在色彩選擇器中管理色票
* &amp;lbrack;色彩管理&amp;rbrack; 新增設定以定義標準 sRGB 色彩空間
* &amp;lbrack;色彩管理&amp;rbrack; 從 OCIO 設定在色彩選擇器中新增標準 sRGB 色彩空間 顯示選擇器清單
* &amp;lbrack;色彩管理&amp;rbrack;色彩空間覆寫選單的改進
* &amp;lbrack;色彩管理&amp;rbrack; 允許在顯示設定中覆寫環境地圖色彩空間
* &amp;lbrack;色彩管理&amp;rbrack; 根據目前顯示繪製色彩選擇器漸層
* &amp;lbrack;色彩管理&amp;rbrack; 預設在色彩編輯器中夾緊 HDR 數值
* &amp;lbrack;色彩管理&amp;rbrack; 在舊版模式下使用直通（無色彩空間）來使用濾鏡
* &amp;lbrack;色彩管理&amp;rbrack; 限制色彩編輯器中的漸層顯示以符合 &amp;lbrack;0-1&amp;rbrack; 範圍
* &amp;lbrack;色彩管理&amp;rbrack; 在舊版模式中隱藏色彩選擇器的顯示選擇器
* &amp;lbrack;色彩管理&amp;rbrack; 讓顏色選擇器十六進位欄位始終在 sRGB 色彩空間中
* &amp;lbrack;色彩管理&amp;rbrack; 停用資料通道的色彩選擇器顯示下拉選單
* &amp;lbrack;最佳化&amp;rbrack; Warp grid 僅重新計算覆蓋的 UV 圖塊
* &amp;lbrack;Export&amp;rbrack; 允許匯出 Sketchfab、USD 與 glTF 的 UV Tile 專案
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許變更音色映射函數

**已修正：**

* &amp;lbrack;Sketchfab&amp;rbrack; 更新現有模型最終會產生新模型
* &amp;lbrack;Sketchfab&amp;rbrack; 搜尋先前更新模型時當機
* 匯出成美元時當機
* 在 Geometry Mask 中建立新著色器實例或幾何體被隱藏時當機
* &amp;lbrack;匯入資產視窗&amp;rbrack;變更匯入資源類型時當機
* 法線網格貼圖在圖層堆疊中使用時會被反轉
* &amp;lbrack;Substance&amp;rbrack; 使用者資料混合模式不被考慮
* &amp;lbrack;色彩管理&amp;rbrack; 檔名中帶有色彩空間的點陣圖會匯入為 UV 磁貼序列
* &amp;lbrack;色彩管理&amp;rbrack; Substance 圖表的色彩管理輸出位於錯誤的色彩空間
* &amp;lbrack;色彩管理&amp;rbrack;多邊形填色工具顯示錯誤的顏色
* &amp;lbrack;色彩管理&amp;rbrack; ACES tonemapper 會套用於單機模式下的聲道
* &amp;lbrack;色彩管理&amp;rbrack; 工具預覽球體光照未被色彩管理
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 轉換後的地圖套用錯誤的轉換
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack;&amp;lbrack;色彩管理&amp;rbrack; 使用範本與 OCIO 環境變數建立的專案皆為舊有模式
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 啟動時無法使用 JavaScript 評估函數
* &amp;lbrack;3D Adobe Offer&amp;rbrack; 使用預設不支援語言的區域設定時無法啟動 Painter

**已知問題：**

* 3Dconnexion SpaceMouse 不支援 MacOS
* &amp;lbrack;UI&amp;rbrack; 在某些情況下，新專案視窗中會出現帶有色彩管理功能的水平捲軸
* &amp;lbrack;Bakers&amp;rbrack;「平均法線」設定在 UV Tile 專案中無效
* &amp;lbrack;Mac M1&amp;rbrack; 智慧材質無法正確顯示
* &amp;lbrack;色彩管理&amp;rbrack;投影模式下使用的資源不會在覆蓋層中進行色彩管理
* &amp;lbrack;色彩選擇器&amp;rbrack;無法在十六進位欄位中書寫

### 7.4.1

*（發布日期：2021* 年 12 月 14 日）摘要： **修正錯誤並改善色彩管理**

**補充：**

* &amp;lbrack;色彩管理&amp;rbrack; 在匯出檔名稱中使用資料角色
* &amp;lbrack;色彩管理&amp;rbrack; 在新專案與專案設定視窗中選取 OCIO 時，預設展開「色彩管理」區段
* &amp;lbrack;色彩管理&amp;rbrack; 在舊版模式下新增 ACES tonemapper
* &amp;lbrack;色彩管理&amp;rbrack; 調整預設設定
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 在資料通道檔名中填寫$colorSpace
* &amp;lbrack;匯出&amp;rbrack; 將 UV 圖塊專案匯出至 Stager
* &amp;lbrack;互通性&amp;rbrack;不適用於 Steam 和 Substance 版本
* &amp;lbrack;互通性&amp;rbrack; 允許將 UV Tile 專案傳送至 Stager

**已修正：**

* &amp;lbrack;MacOS&amp;rbrack;&amp;lbrack;Crash&amp;rbrack; Painter 無法以 Catalina 啟動
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Crash&amp;rbrack; 在使用者通道上使用資料類型/色彩管理時隨機當機
* &amp;lbrack;色彩管理&amp;rbrack;用於遮罩顯示色彩空間的灰階資源 新增選單
* &amp;lbrack;色彩管理&amp;rbrack; 使用者通道在舊版模式 + 單獨檢視中，視窗中顏色較暗
* &amp;lbrack;色彩管理&amp;rbrack; 環境映射在 iRay 中使用時始終為線性
* &amp;lbrack;色彩管理&amp;rbrack; 色彩選擇器在舊版模式下無法為資料通道選擇正確值
* &amp;lbrack;色彩管理&amp;rbrack; 在舊版模式下，色選器在 Substance 內部故障
* &amp;lbrack;色彩管理&amp;rbrack; 在視窗中切換單獨通道視圖時，使用下拉選單時會顯示正確的色彩空間
* &amp;lbrack;色彩管理&amp;rbrack; 匯出會在舊版模式下對色彩管理的使用者通道套用錯誤的轉換
* 切換回材質檢視時，在單人視圖遮色片中所繪的筆劃不會顯示
* &amp;lbrack;匯出&amp;rbrack;轉換後的地圖不會匯出為色彩管理通道
* &amp;lbrack;紋理組&amp;rbrack; 在重新命名的使用者通道中缺少原始名稱的工具提示
* &amp;lbrack;Steam&amp;rbrack; 在使用 Steam 檢查檔案完整性時遺失檔案

**已知問題：**

* &amp;lbrack;Mac M1&amp;rbrack; 智慧材質無法正確顯示

### 7.4.0

*（發布日期：2021*&#x200B;年11月24日）摘要： **重大發行。 引入第一版色彩管理、解鎖 2D 或 3D 視圖、新增自動 UV 展開選項以避免拉長島狀結構、從 Python API 呼叫 JavaScript 函數及新增內容**

**補充：**

* &amp;lbrack;色彩管理&amp;rbrack; 支援 OpenColorIO 版本 2 的色彩管理
* &amp;lbrack;色彩管理&amp;rbrack; 將色彩管理設定新增至專案設定
* &amp;lbrack;色彩管理&amp;rbrack;開啟專案時色彩管理設定變更的警告視窗
* &amp;lbrack;色彩管理&amp;rbrack; 若選取無效的 OCIO 設定檔，則顯示錯誤訊息
* &amp;lbrack;色彩管理&amp;rbrack; 允許使用 OCIO 環境變數覆寫設定
* &amp;lbrack;色彩管理&amp;rbrack;多種 OCIO 配置預設整合於應用程式中
* &amp;lbrack;色彩管理&amp;rbrack; 從匯入的點陣圖檔名中擷取色彩空間名稱
* &amp;lbrack;色彩管理&amp;rbrack; 允許在屬性視窗中以單一色彩空間覆蓋色彩空間
* &amp;lbrack;色彩管理&amp;rbrack; 在材質集設定中新增色彩管理選項
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;視窗&amp;rbrack; 允許分別管理 2D 與 3D 視圖的色彩管理
* &amp;lbrack;色彩管理&amp;rbrack; 載入並轉換環境映射至工作色彩空間
* &amp;lbrack;色彩管理&amp;rbrack; 調整目前色彩空間的色彩選擇器與編輯器
* &amp;lbrack;色彩管理&amp;rbrack; 允許在視窗中使用新的下拉選單選擇顯示變換色彩空間
* &amp;lbrack;色彩管理&amp;rbrack; 使用 Iray 渲染結果套用顯示變換
* &amp;lbrack;色彩管理&amp;rbrack; 匯出具有不同色彩空間的材質
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 將環境變數（OCIO）的色彩管理設定套用到新專案
* &amp;lbrack;Viewport&amp;rbrack; 允許將 2D 或 3D 視窗脫離停靠
* &amp;lbrack;自動展開&amp;rbrack;新增避免拉長島嶼的選項
* &amp;lbrack;Python腳本&amp;rbrack; 從 Python API 呼叫 JavaScript 函式
* &amp;lbrack;新專案視窗&amp;rbrack; 將匯入的地圖區段設為可摺疊
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 允許在變形設定中隱藏法線作為選項
* &amp;lbrack;內容&amp;rbrack; 11張全新垃圾搖滾地圖
* &amp;lbrack;內容&amp;rbrack; 8 種全新工具預設（拉鍊、緊固繩、亮片）
* &amp;lbrack;內容物&amp;rbrack; 8 種新材質（疤痕、口袋等）
* &amp;lbrack;內容&amp;rbrack; 1個新產生器（充氣縮小曲速）

**已知問題：**

* &amp;lbrack;Mac M1&amp;rbrack; 智慧材質無法正確顯示
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Crash&amp;rbrack; 在使用者通道上使用資料類型/色彩管理時隨機當機
* &amp;lbrack;色彩管理&amp;rbrack; 色彩選擇器在舊版模式下無法為資料通道選擇正確值
* &amp;lbrack;色彩管理&amp;rbrack♬□;Iray&amp;rbrack; 在視窗啟用色彩管理時，將渲染儲存為 EXR 或 TIFF，將永遠以線性儲存
* &amp;lbrack;色彩管理&amp;rbrack; 在遮色片中用作灰階的資源顯示錯誤的色彩空間選單
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; Env Map 在 Iray 中使用時始終是線性的
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 轉換後的地圖不會匯出為色彩管理通道
* &amp;lbrack;色彩管理&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 在舊版模式下，匯出會忽略使用者通道是否為色彩管理

### 7.3.1

*（發布日期：2021* 年 11 月 24 日）摘要： **錯誤修正**

**補充：**

* &amp;lbrack;投影&amp;rbrack;縮放功能應僅在物件空間中運作

**已修正：**

* &amp;lbrack;Mac M1&amp;rbrack; 材質分層無法運作
* &amp;lbrack;Mac M1&amp;rbrack;&amp;lbrack;投影&amp;rbrack; 變速無法正常運作
* 微觀細節顯示不正確
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Crash&amp;rbrack; 切換至扭曲模式，使用先前版本建立的圖層
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack;當變換設定為世界空間時，翻轉功能無法運作
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 分割選項在分割完成後仍保持選取
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;UV&amp;rbrack; 翻轉投影時樞軸點會被重置
* &amp;lbrack;篩選器&amp;rbrack;烘焙燈光環境在重新載入或變更參數時正在變更
* &amp;lbrack;互通性&amp;rbrack;不適用於 Steam 和 Substance 版本
* &amp;lbrack;互通性&amp;rbrack;「在 Marketplace 中瀏覽 3D 資產」按鈕應始終在「庫存與 Marketplace 3D」標籤中開啟 CCD。

**已知問題：**

* &amp;lbrack;Mac M1&amp;rbrack; 智慧材質無法正確顯示

### 7.3.0

*（發布日期：2021*&#x200B;年10月13日）摘要： **重大發行。 它包含新的 3D 扭曲投影、新的圓柱投影、色彩選擇器的改進、Python API 的新功能以及修正的錯誤**

**補充：**

* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 將 3D 扭曲暴露為新投影模式
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 允許在視窗拖放時使用Alpha、材質與程序化的貼花模式
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 使用貼花快速鍵（ALT）使用扭曲投影
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack;&amp;lbrack;工具列&amp;rbrack; 將扭曲轉換為整體或每個頂點
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack;&amp;lbrack;工具列&amp;rbrack; 新增格線點，並可選擇橫向、水平或垂直分割扭曲選項
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack;&amp;lbrack;工具列&amp;rbrack;專用重設動作選單
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack;&amp;lbrack;工具列&amp;rbrack;移動點時自動調整切線的選項
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack;&amp;lbrack;工具列&amp;rbrack;專用格線編輯選單（尺寸、重設、顏色及把手大小）
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 新增鍵盤快速鍵切換整頂點扭曲版模式（SHIFT+V）
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 點擊+Ctrl 可切換曲面工具與其他工具
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;圓柱投影&amp;rbrack; 顯示圓柱投影模式
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;工具列&amp;rbrack; 群組操作手設定（大小、格線步數、角度步數）
* &amp;lbrack;色彩選擇器&amp;rbrack;全新色彩選擇器使用者介面
* &amp;lbrack;色彩選擇器&amp;rbrack; 在色彩選擇器元件中使用 sRGB 值
* &amp;lbrack;色彩選擇器&amp;rbrack; 允許儲存與刪除色彩色票
* &amp;lbrack;色彩選擇器&amp;rbrack;吸管可從彩色及一般插槽存取
* &amp;lbrack;色彩選擇器&amp;rbrack; 允許編輯 0 到 255 個值之間的動態色彩
* &amp;lbrack;色彩選擇器&amp;rbrack; 讓 HSV/RGB 狀態在整個應用程式中通用
* &amp;lbrack;色彩選擇器&amp;rbrack; 色彩選擇器視窗為半持久式
* 按 Esc 鍵會關閉色彩選擇器視窗
* 提升 UI 互動及繪畫時的效能
* &amp;lbrack;引擎&amp;rbrack; 更新至新的 Substance 引擎版本（8.3.0）
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許重新載入目前專案的網格
* &amp;lbrack;腳本設計&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許更新專案中的資源
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許設定並查詢 UV 平板的解析度
* &amp;lbrack;互通性&amp;rbrack;不適用於 Steam 和 Substance 版本
* &amp;lbrack;互通性&amp;rbrack; 從 Bridge 接收多重資源

**已修正：**

* 色彩選擇器未顯示正確顏色
* &amp;lbrack;烘焙&amp;rbrack;材質組合清單排序不正確
* &amp;lbrack;FBX 匯入&amp;rbrack; 3ds Max 群組樞軸轉換不予考慮
* &amp;lbrack;Substance Engine&amp;rbrack; 因匯入損壞的 SBSAR 而當機
* &amp;lbrack;MacOS&amp;rbrack; 不同語言的專案設定選項不存在
* 自動存檔可能會在長時間的過程中凍結 Painter

**已知問題：**

* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 分割選項在分割完成後仍保持選取
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack;當變換設定為世界空間時，翻轉功能無法運作
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;Warp&amp;rbrack; 在某些罕見情況下，補丁間的工件線
* &amp;lbrack;投影&amp;rbrack;&amp;lbrack;UV&amp;rbrack; 翻轉投影時樞軸點會被重置
* &amp;lbrack;Mac M1&amp;rbrack; 智慧材質無法正確顯示
* &amp;lbrack;M1&amp;rbrack;&amp;lbrack;回歸&amp;rbrack; 材料分層不起作用

### 7.2.3

*（發布日期：2021* 年 8 月 24 日）摘要： **小規模釋出，修正錯誤**

**補充：**

* &amp;lbrack;Libraries&amp;rbrack; 新增一種方法，以排除不想要的檔案被爬取

**已修正：**

* &amp;lbrack;Win&amp;rbrack; 多螢幕與睡眠問題
* &amp;lbrack;MacOS&amp;rbrack;&amp;lbrack;Crash&amp;rbrack; 在使用效果時切換著色器
* &amp;lbrack;視窗&amp;rbrack;完整預覽模式不再顯示沒有 alpha 的筆刷游標
* &amp;lbrack;UI&amp;rbrack; 角度小工具轉錯方向
* &amp;lbrack;Layer Stack&amp;rbrack; 許多子資料夾會造成非常長的凍結
* &amp;lbrack;Iray&amp;rbrack; 在 Iray 與 OpenGL 中的不同檢視：若無法運作則可見
* &amp;lbrack;Iray&amp;rbrack; 未考慮折射率，且不會出現在 mdl 屬性中
* &amp;lbrack;JavaScript&amp;rbrack; ShowExportDialog（） 從不回傳 true
* 無法從 Adobe Stock 讀取 MTL 訊息

### 7.2.2

*（發布日期：2021* 年 7 月 27 日）摘要： **小規模釋出，修正錯誤**

**補充：**

* 升級 AMD 驅動程式需求版本

**已修正：**

* &amp;lbrack;Mac M1&amp;rbrack; 錯誤記憶體偵測
* &amp;lbrack;匯出&amp;rbrack;非常長的路徑無法正確顯示

**已知問題：**

* &amp;lbrack;內容&amp;rbrack;範例的過時著色器

### 7.2.1

*（發布日期：2021* 年 7 月 2 日）摘要： **小版本，修補**

**補充：**

* &amp;lbrack;Interop&amp;rbrack; 新增提示，告知尚未支援將 UV Tile 專案傳送至 Stager
* &amp;lbrack;外掛&amp;rbrack;&amp;lbrack;UI&amp;rbrack; Livelink 圖示更新

**已修正：**

* &amp;lbrack;Nvidia&amp;rbrack; 以 30 開頭的驅動版本被視為過時
* &amp;lbrack;Libraries&amp;rbrack; 資產面板狀態不會被儲存，除非專案已開啟
* &amp;lbrack;Libraries&amp;rbrack; 新儲存的搜尋保留舊儲存搜尋的關鍵字
* &amp;lbrack;Bakers&amp;rbrack;&amp;lbrack;UVTiles&amp;rbrack; 每個網格的 ID 映射 ID 也會將 UV Tiles 納入考量
* &amp;lbrack;匯出&amp;rbrack; gLTF 檔案不會匯入頂點顏色
* &amp;lbrack;Iray&amp;rbrack; 缺少一些提示
* &amp;lbrack;Interop&amp;rbrack; 當未偵測到 Stager 時，傳送至 Stager 並不總是被停用
* &amp;lbrack;資源更新程式&amp;rbrack; Photoshop 畫筆製作器無法更新
* &amp;lbrack;內容物&amp;rbrack; 玻璃纖維邊緣磨損發生器損壞

### 7.2.0

*（發布日期：2021* 年 6 月 23 日）摘要： **重大版本，帶來資產面板更新、新增著色器（可存取新通道與參數）、整體介面刷新、期待已久的效能提升、語言支援擴展，以及更多內容！**

**補充：**

* &amp;lbrack;Libraries&amp;rbrack; 新資產面板以取代架子
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新資產面板版面配置
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 變更預設資產面板方向與使用者介面
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 為函式庫引入清單檢視選項
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 資產面板中的新增麵包屑導覽功能
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在選取已儲存搜尋時選擇「所有資料庫」
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 當所有資料夾皆取消選取時，請選擇「所有資料庫」
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新顆粒筆刷標籤
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在整個應用程式中被「shelf」替換為「所有圖書館」
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 允許隱藏空白資料夾
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 預設使用者函式庫即使為空也應顯示
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 透過資產類型圖示進行全新篩選方法
* &amp;lbrack;Libraries&amp;rbrack; 快速鍵「CTRL」以選取多個資產類型
* &amp;lbrack;Libraries&amp;rbrack; 新增環境變數以控制資產預覽記憶體預算
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;內容&amp;rbrack; 新環境地圖
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;Content&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在預設材質上渲染位移
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;內容&amp;rbrack; 將 Adobe 標準材質（ASM）著色器設為預覽產生的預設
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;Content&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 新 ASM 著色器的全新專案範本
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;Thumbnail&amp;rbrack; 使用新的 Studio 6 環境地圖
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;縮圖&amp;rbrack; 在資源中讀取縮圖，而非產生縮圖
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;縮圖&amp;rbrack; 為縮圖生成新增位移
* &amp;lbrack;紋理集設定&amp;rbrack;
* &amp;lbrack;紋理集設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 向一般轉換方法顯示新高度
* &amp;lbrack;紋理集設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 頻道介面組織的重製
* &amp;lbrack;紋理設定&amp;rbrack;使用者通道限制提升至 16 個通道
* &amp;lbrack;紋理集設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 指示哪些通道與目前選取的著色器相容
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 全新 Adobe 標準材質著色器
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 新增各向異性、透明塗層、次表面散射、鏡面邊緣色彩及光澤的支援
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 變更預設通道的顏色值
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 已更新匯出範本 Adobe Dimension 至 Adobe Substance 3D Stager
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 新增著色器與 MDL 參數的標籤與工具提示
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 即使不支援 SSS，也讓散佈色在 2D 檢視中可見
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; 支援 Iray 中的 ASM shader 搭配新的 MDL
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; 更新的舊式 PBR 規格光澤與塗層下的次表面散射
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack;&amp;lbrack;Content&amp;rbrack; 變更了範例的預設 SSS 類型
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 新增了 ASM API 的文件
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;ASM&amp;rbrack; 最佳化著色器以忽略未使用的通道
* &amp;lbrack;Shader&amp;rbrack; 顯示新的紋理集通道
* &amp;lbrack;著色器&amp;rbrack; 改良的次表面散射
* &amp;lbrack;Shader&amp;rbrack; 隱藏了部分著色器的新著色器參數
* &amp;lbrack;Shader&amp;rbrack;若為著色器參數則可見
* &amp;lbrack;效能&amp;rbrack;
* &amp;lbrack;函式庫&amp;rbrack; 資源預覽載入時間與計算效能改進
* &amp;amprack;引擎&amp;rbrack; 噴漆性能改進
* &amp;lbrack;自動展開&amp;rbrack;
* &amp;lbrack;自動展開&amp;rbrack;包裝效能提升
* &amp;lbrack;自動展開&amp;rbrack;自動展開，與 UV Tile 工作流程相容
* &amp;lbrack;自動展開&amp;rbrack;新增依網格方向定位 UV 的選項
* &amp;lbrack;其他&amp;rbrack;
* &amp;lbrack;設定&amp;rbrack; 已變更預設縮放方向
* &amp;lbrack;UI&amp;rbrack; 整體介面刷新
* &amp;lbrack;UI&amp;rbrack; 說明選單的重製
* &amp;lbrack;UI&amp;rbrack; 替換反轉圖示
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;Plugin&amp;rbrack; 外掛 DCC 連結的替換圖示
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;AMD&amp;rbrack; 更新最低所需版本及彈出訊息
* &amp;lbrack;圖層堆疊&amp;rbrack; 在選取的空白資料夾內建立新圖層
* 更新 Python 文件
* &amp;lbrack;品牌&amp;rbrack;
* &amp;lbrack;Branding&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 應用程式名稱已更新至 Adobe Substance 3D Painter
* &amp;lbrack;品牌&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 獨立版本更新為「Substance edition」
* &amp;lbrack;品牌&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 更新應用程式執行檔名稱、安裝路徑、套件與圖示
* &amp;lbrack;Branding&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 已重新命名預設函式庫與路徑
* &amp;lbrack;Branding&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 更新視窗資訊
* &amp;lbrack;品牌&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 更新的歡迎畫面
* &amp;lbrack;品牌&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 移除基於年份的版本號碼
* &amp;lbrack;本地化&amp;rbrack;新增德文、法文及簡體中文翻譯
* &amp;lbrack;互通性&amp;rbrack;不適用於 Steam 和 Substance 版本
* &amp;lbrack;互通性&amp;rbrack; 與 Adobe 生態系統的互通性：設計師、取樣器、Stager 與 Bridge
* &amp;lbrack;互通性&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 從 Designer 接收並更新資產
* &amp;lbrack;互通性&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 從 Sampler 接收資產
* &amp;lbrack;互通性&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 將資產傳送至 Stager
* &amp;lbrack;互通性&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在 Adobe Bridge 中顯示
* &amp;lbrack;互通性&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 允許快速存取 Adobe 3D 資產
* &amp;lbrack;互通性&amp;rbrack;sbsar 的新使用標籤
* &amp;lbrack;互通性&amp;rbrack; 處理接收到的資產類型
* &amp;lbrack;互通性&amp;rbrack; 從 Adobe Substance 3D Designer 或 Adobe Substance 3D Sampler 接收的資產會儲存在使用者預設選擇的資料庫中
* &amp;lbrack;互通性&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 左側工具列新增圖示，可傳送至 Stager 或 Photoshop

**已修正：**

* &amp;lbrack;Tablet&amp;rbrack; 在加壓噴漆時效能低
* &amp;lbrack;平板&amp;rbrack;在具有滑桿控制的平板上出現問題
* &amp;lbrack;Crash&amp;rbrack; Texture Set 清單與匯出器名稱不符
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Libraries&amp;rbrack; 雙擊子函式庫
* &amp;lbrack;Libraries&amp;rbrack; 爬取資料庫目錄時的問題
* &amp;lbrack;Libraries&amp;rbrack; 強制預覽產生命令列無法如預期運作
* &amp;lbrack;Libraries&amp;rbrack;&amp;lbrack;內容&amp;rbrack; 烘焙光環境篩選器預設為黑色
* &amp;lbrack;Linux&amp;rbrack;&amp;lbrack;MacOS&amp;rbrack;&amp;lbrack;匯出網狀結構&amp;rbrack; 無法匯入在 Linux/MacOS 上建立的 glTF
* &amp;lbrack;Linux&amp;rbrack; 將檔案拖放到資產面板可能導致當機
* &amp;lbrack;自動展開&amp;rbrack;即使未選擇網格重新載入，自動展開功能仍可用
* &amp;lbrack;粒子&amp;rbrack; 與重力關係的錯誤粒子行為
* &amp;lbrack;Layer Stack&amp;rbrack; Level 直方圖只能在某些通道使用亮度
* &amp;lbrack;幾何遮色片&amp;rbrack;編輯幾何遮色片時，資料夾上的滑鼠右鍵選單無法運作
* &amp; 球面投影與雙線性濾波
* &amp;lbrack;UV Tiles&amp;rbrack; 匯出遮色片至檔案僅匯出圖塊 0， 0
* &amp;lbrack;匯出網格&amp;rbrack;FBX 網格匯出為空
* &amp;lbrack;Iray&amp;rbrack; 在新專案渲染時不會考慮法線貼圖
* &amp;lbrack;儲存&amp;rbrack; 儲存共用磁碟的問題
* &amp;lbrack;烘焙&amp;rbrack;重新烘焙並修改參數時會顯示警告
* &amp;lbrack;烘焙&amp;rbrack;&amp;lbrack;回歸&amp;rbrack;當高多邊形網格的全域邊界框未包含場景原點時，結果錯誤
* &amp;lbrack;Python&amp;rbrack; 自訂使用者函式庫不被納入考量

**已知問題：**

* &amp;lbrack;Libraries&amp;rbrack; 若未開啟專案，則儲存的搜尋不會被儲存
* &amp;lbrack;NVIDIA&amp;rbrack;即使驅動程式已更新，仍顯示過時驅動程式的訊息

### 7.1.1 (2021.1.1)

*（發布日期：2021* 年 3 月 23 日）摘要： **小規模釋出，修正錯誤，可於色彩選擇器中輸入十六進位數值**

**補充：**

* &amp;lbrack;Log&amp;rbrack; 警告使用者不相容的 AMD GPU 驅動程式
* &amp;lbrack;顏色選擇器&amp;rbrack; 允許輸入十六進位數值

**已修正：**

* &amp;lbrack;Baker&amp;rbrack; 績效下降
* &amp;lbrack;幾何遮罩&amp;rbrack; Alt 點擊網格名稱可能會導致當機
* &amp;lbrack;引擎&amp;rbrack; 繪製不會在必要時刷新整個檢視
* &amp;lbrack;圖層堆疊&amp;rbrack;變更著色器後選取範圍卡住
* &amp;lbrack;MacOS&amp;rbrack;&amp;lbrack;顏色選擇器&amp;rbrack; 顏色與所選略有不同
* &amp;lbrack;匯出&amp;rbrack; 使用 PSD 檔案格式不會為每個 UV 圖塊產生一個檔案
* &amp;lbrack;Scripting&amp;rbrack;&amp;lbrack;Javascript&amp;rbrack; alg.mapexport.getPathsExportDocumentMaps（） 不會回傳所有值
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 重新開啟 Painter 時，已停用的外掛程式會再次啟用

### 7.1.0 (2021.1.0)

*（發布日期：2021* 年 1 月 28 日）摘要： **重大版本，新增 Geometry Mask，可選取並繪製幾何體的部分，圖層堆疊中加入複製貼上效果，UV Tile 工作流程改進，Iray、Bakers、Substance Engine 更新及新增內容**

**補充：**

* 新增幾何遮罩並繪製選取的幾何部分
* &amp;lbrack;幾何遮罩&amp;rbrack; 允許依網格名稱繪製幾何體的選定部分
* &amp;lbrack;幾何遮罩&amp;rbrack;兩個視窗中的矩形選取
* &amp;lbrack;幾何遮罩&amp;rbrack; 允許隱藏/忽略任意圖層上被排除的幾何體
* &amp;lbrack;幾何遮罩&amp;rbrack;&amp;lbrack;屬性&amp;rbrack; 快速選取核取方塊，點擊並拖曳即可
* &amp;lbrack;幾何遮罩&amp;rbrack;&amp;lbrack;屬性&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在屬性視窗中使用下拉選單包含/排除所有
* &amp;lbrack;幾何遮罩&amp;rbrack;&amp;lbrack;屬性&amp;rbrack; 允許使用 ALT+左鍵點擊快速選取清單中的一個項目
* &amp;lbrack;幾何遮罩&amp;rbrack;&amp;lbrack;屬性&amp;rbrack; 在視口中滑鼠懸停時的覆蓋 屬性視窗中的網格名稱/UV 圖塊
* &amp;lbrack;幾何遮色片&amp;rbrack;&amp;lbrack;圖層堆疊&amp;rbrack; 新增複製/貼上選項至幾何遮色片
* &amp;lbrack;幾何遮罩&amp;rbrack;隱藏/忽略排除幾何按鈕的新圖示
* &amp;lbrack;幾何遮罩&amp;rbrack;新增隱藏/忽略排除幾何圖形的工具提示
* &amp;lbrack;幾何遮罩&amp;rbrack;鍵盤快速鍵 ALT+H 切換「隱藏忽略排除的幾何」按鈕
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;圖層堆疊&amp;rbrack;UV圖塊與簡化模式的新填色圖層球體預覽縮圖
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Layer Stack&amp;rbrack; 允許輕鬆退出 UV Tile 遮色片
* &amp;lbrack;UV 圖塊&amp;rbrack;&amp;lbrack;紋理組合清單&amp;rbrack; 允許為每個 UV 圖塊提供描述
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Texture Set Settings&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 下拉選單中新增兩個區段標題以變更 UV 圖塊解析度
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack; 拖曳材質進入視窗時退出 UV Tile Mask
* &amp;lbrack;圖層堆疊&amp;rbrack; 新增複製/貼上效果選項
* &amp;lbrack;圖層堆疊&amp;rbrack; 允許將效果從一個材質集複製/貼上到另一個
* &amp;lbrack;圖層堆疊&amp;rbrack; 允許多重選取效果
* &amp;lbrack;圖層堆疊&amp;rbrack; 新增複製/貼上選項作為圖層效果的捷徑
* &amp;lbrack;圖層堆疊&amp;rbrack; 在拖曳效果至另一個圖層時，自動切換遮色片與內容
* &amp;lbrack;圖層堆疊&amp;rbrack; 從另一個圖層貼上遮色片時自動建立遮色片
* &amp;lbrack;圖層堆疊&amp;rbrack; 在效果的情境式右鍵選單中新增移動效果動作
* &amp;lbrack;圖層堆疊&amp;rbrack; 允許將效果從一個圖層拖曳到另一個圖層
* &amp;lbrack;堆疊圖層&amp;rbrack;將項目拖曳到資料夾上方，會將它們置於資料夾頂端
* 更新 Iray 至 2020.1.0 版本
* &amp;lbrack;Bakers&amp;rbrack; 更新 Bakers 至 2.5.4 版本
* &amp;lbrack;Bakers&amp;rbrack; 在烘焙進度視窗中顯示個別 UV 圖塊
* &amp;lbrack;Bakers&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 允許使用新按鈕快速烘焙目前的材質集
* &amp;lbrack;Bakers&amp;rbrack; 允許使用者使用 Alt+左鍵點擊快速選取其中一位 Baker
* 將 Substance Engine 更新至 8.0.8 版本
* &amp;lbrack;Substance 引擎&amp;rbrack; 支援新 .sbsar 檔案中的預設顏色
* &amp;amprack;自動展開&amp;rbrack;效能提升
* &amp;lbrack;匯出&amp;rbrack; 新增視覺回饋以指示哪個 UV 磚塊的解析度與專案預設不同
* &amp;lbrack;匯出&amp;rbrack; 將場景大小因子新增至匯出的著色器 json 檔案中
* &amp;lbrack;語言&amp;rbrack; 新增日文翻譯
* &amp;lbrack;UI&amp;rbrack; 更新關於視窗，包含內部相依關係的版本控制
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許管理架櫃資源
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許知道專案何時準備好烘焙與匯出
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許知道 Shelf 何時完成磁碟資源爬取
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許查詢每個材質集的 UV 圖塊清單
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許將自訂預覽指派給 Shelf 資源
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許管理自訂書架
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 在文件中的每個子模組中新增方法索引
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 文件新樣式
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 資源與架上文件的改進
* &amp;lbrack;內容&amp;rbrack;新增三種用於針法的工具預設
* &amp;lbrack;Shelf&amp;rbrack; 在轉換至新 Substance Share 平台時暫時移除「匯出至 Substance Share」

**已修正：**

* 使用不同解析度的顯示器時會當機
* 在 Substance Engine 裡遇到一些罕見專案的崩潰
* 切換圖層時隱藏/忽略排除幾何體時，視窗重新整理失敗
* &amp;lbrack;2D View&amp;rbrack; 某些專案可能缺少 2D Viewport
* &amp;lbrack;Baking&amp;rbrack;「依網格名稱匹配」會忽略物件的部分
* &amp;lbrack;圖層堆疊&amp;rbrack;點擊圖層效果會開啟資料夾
* &amp;lbrack;幾何遮罩&amp;rbrack; UV 圖塊即使在沒有遮罩的情況下重新匯入網格時，仍然會計入遮罩中
* &amp;lbrack;幾何遮罩&amp;rbrack;視窗中的右鍵選單未提供正確工具
* &amp;lbrack;引擎&amp;rbrack; 在特定專案上存在嚴重滯後
* &amp;lbrack;腳本設計&amp;rbrack; 在 Windows 上遠端 JSON POST 請求時的高延遲
* &amp;lbrack;Linux&amp;rbrack; 特定整合顯示卡的 Vram 容量無法正確偵測
* &amp;lbrack;自動展開&amp;rbrack;某些專案會當機或展開時間過長

## 版本 6

### 6.2.2 (2020.2.2)

*（發布日期：2020* 年 9 月 28 日）摘要： **小版本，修正了部分 Python API 函式的錯誤**

**補充：**

* &amp;lbrack;效能&amp;rbrack; 在使用色彩 ID 選擇時，不會計算所有 UV 磚塊
* &amp;lbrack;Bakers&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 顯示材質集說明
* &amp;lbrack;Bakers&amp;rbrack; 允許儲存烘焙設定
* &amp;lbrack;Bakers&amp;rbrack; 在選取標籤中新增全部摺疊/展開所有選項
* &amp;lbrack;紋理集清單&amp;rbrack; 空白時隱藏描述
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Texture Set List&amp;rbrack; 點擊 UV Tile 應該會展開/收合清單
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 允許水平調整紋理集清單面板大小
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;UI&amp;rbrack; UV Tiles 與 Texture Set 工作流程中，未選取材質時的一致提示文字
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許使用匯出預設來匯出材質
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 在文件中新增變更記錄
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許查詢指定堆疊中所有可用通道
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 主控台介面改進

**已修正：**

* &amp;lbrack;AMD&amp;rbrack; 對過舊驅動程式版本的偵測不正確
* 在某些情況下，重新匯入具有不同 UV 磚塊佈局的網格時會當機
* 在非常重的網格上使用帶有 UDIM 的粒子時會當機
* &amp;lbrack;UV Tiles&amp;rbrack; 在某些情況下匯出帶有位移資訊的網格時當機
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;當機&amp;rbrack; 以 psd 格式匯出 2D 檢視可能導致當機
* 在建立專案時將影像匯入為序列無法運作
* 引擎陷入無盡迴圈
* &amp;lbrack;Shortcut&amp;rbrack; 切換快照模式捷徑時，相機始終以 snap 模式旋轉
* 即使選項關閉，重新匯入網格時都會自動展開
* &amp;lbrack;紋理組清單&amp;rbrack;描述文字欄位在編輯期間有時不會完全顯示
* &amp;lbrack;紋理集清單&amp;rbrack; 隱藏/解除隱藏紋理集的下拉選單並非完全可見
* &amp;lbrack;紋理集清單&amp;rbrack; 點擊眼睛圖示不應輸入「編輯紋理集名稱」
* &amp;lbrack;紋理集設定&amp;rbrack; 移除通道也會移除下方的通道
* &amp;lbrack;匯出&amp;rbrack; 包含全部與重設全部不考慮 UV 磚塊
* &amp;lbrack;烘焙師&amp;rbrack;取消選取的烘焙師會在烘焙過程中出現
* 對於用作輸入的烘焙地圖，解析度更新不會被納入考量
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack; 在選取 UV Tile 遮色片後新增 Smart Material After 資料夾時，3D Viewport 凍結
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack; 線框對於隱藏的圖塊仍可見，且使用繪圖模式
* &amp;lbrack;Export&amp;rbrack;&amp;lbrack;Sketchfab&amp;rbrack; 「plus」訂閱類型的問題
* &amp;lbrack;Sketchfab&amp;rbrack;切換帳戶後「此資產為私人」核取方塊未顯示
* &amp;lbrack;Export&amp;rbrack;&amp;lbrack;內容&amp;rbrack; 「Wiggly」筆刷預設可能導致效能問題
* &amp;lbrack;外掛 Photoshop&amp;rbrack;日誌訊息：與 UV Tile 工作流程不相容
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; PYTHONPATH env var 會阻止應用程式啟動
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python 文件中的錯字

### 6.2.1 (2020.2.1)

*（發布日期：2020* 年 7 月 29 日）摘要： **小版本，熱修補**

**補充：**

* 新增環境變數「SUBSTANCE_PAINTER_VRAM_BUDGET」以覆蓋 GPU VRam 數量
* &amp;lbrack;UV 磚塊&amp;rbrack;&amp;lbrack;效能&amp;rbrack; 使用多邊形填充工具時，不會計算所有 UV 磚塊

**已修正：**

* &amp;lbrack;Iray&amp;rbrack; 儲存渲染會回傳錯誤，結果是黑色影像
* &amp;lbrack;Linux&amp;rbrack; CentOS 7.3 啟動畫面後當機
* &amp;lbrack;Linux&amp;rbrack; Vram 容量在特定設定下無法正確偵測
* &amp;lbrack;Crash&amp;rbrack; 開啟具有複製材質集名稱的專案
* &amp;lbrack;引擎&amp;rbrack; 修改遮罩時快取失效問題
* &amp;lbrack;Texture Set 清單&amp;rbrack; 停用 Texture Set 時出現錯誤字型效果

**已知問題：**

* &amp;lbrack;紋理集清單&amp;rbrack; 無法隱藏描述
* &amp;lbrack;紋理集清單&amp;rbrack; UI 問題
* &amp;lbrack;Iray&amp;rbrack; PSD 渲染無法開啟
* &amp;lbrack;Plugin Photoshop&amp;rbrack; 不相容於 UV Tiles 工作流程

### 6.2.0 (2020.2.0)

*（發布日期：2020* 年 7 月 23 日）摘要： **重大釋出，新增 UV 磚塊工作流程、跨 UV 磚塊繪圖及效能提升**

**補充：**

* UV 磚塊（UDIMs）
* &amp;lbrack;UV 磚塊&amp;rbrack; 跨 UV 磚塊繪製
* &amp;lbrack;UV Tiles&amp;rbrack; 允許在 UV Tiles 的新工作流程與舊有工作流程之間選擇
* &amp;lbrack;UV Tiles&amp;rbrack; 匯入 UDIMs/UV Tile 影像序列作為資源
* &amp;lbrack;UV Tiles&amp;rbrack; 在「貼圖集清單」視窗中新增每個貼圖集的 UV 圖塊清單
* &amp;lbrack;UV Tiles&amp;rbrack; 允許在貼圖集設定中同時編輯多個 UV Tiles 的解析度
* &amp;lbrack;UV 磚塊&amp;rbrack;&amp;lbrack;2D 檢視&amp;rbrack; 以網格形式顯示 UV 磚塊
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;2D View&amp;rbrack; 新增視窗按鈕以顯示或隱藏 UV Tiles 資訊
* &amp;lbrack;UV Tiles&amp;rbrack; 預設將繪圖工具切換為單一通道，適用於 UV Tile 專案
* &amp;lbrack;UV Tiles&amp;rbrack; 在情境工具列新增按鈕，在繪製時忽略已遮罩的 UV Tiles
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;圖層堆疊&amp;rbrack; 新增圖層堆疊圖示以提升效能
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Layer Stack&amp;rbrack; 改善工具列中的繪製與填充圖示
* &amp;lbrack;UV 磁磚遮色片&amp;rbrack;&amp;lbrack;2D 檢視&amp;rbrack; 允許一次包含或排除多個 UV 磁磚（左鍵點擊，CTRL+左鍵）
* &amp;lbrack;UV 磁磚遮色片&amp;rbrack; 新增 UV 磁磚遮色片，並以新圖示排除每個圖層的磁磚
* &amp;lbrack;UV 磁磚遮色片&amp;rbrack;&amp;lbrack;圖層堆疊&amp;rbrack; 當未包含所有 UV 磁磚遮色片圖示時，顯示 UV 磁磚圖示中的 UV 磁磚數量
* &amp;lbrack;UV 磁磚遮色片&amp;rbrack;&amp;lbrack;2D/3D 檢視&amp;rbrack; 新增懸停效果以視覺化游標下方的 UV 圖塊
* &amp;lbrack;UV 圖塊&amp;rbrack;&amp;lbrack;Bakers&amp;rbrack; 允許選擇並烘焙特定的 UV 圖塊
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Bakers&amp;rbrack; 新增紋理集/UV 圖塊的選擇選項
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Bakers&amp;rbrack; 右鍵選單選項，在材質集中選取 UV Tiles
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Bakers&amp;rbrack; 透過拖曳在紋理集/UV Tiles 中快速選取
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Bakers&amp;rbrack; 以更明確的選擇選項取代網格地圖中的「全部」與「無」按鈕
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Bakers&amp;rbrack; 顯示待烘焙的紋理數量
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 允許選取並匯出特定的 UV Tiles
* &amp;lbrack;UV 磚塊&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 透過拖曳快速選取 UV 磚塊
* &amp;lbrack;UV 磚塊&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 新增 UV 磚塊下拉選單選項
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 若某些匯出預設不適用於 UV Tiles（Adobe Dimension、Sketchfab、glTF、USD），則將之不可用
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Content&amp;rbrack; 更新匯出預設以使用新的 $udim 標籤
* &amp;lbrack;UV Tiles&amp;rbrack; 在匯入具有重疊 UV 島嶼的網格時，改善錯誤回報
* &amp;lbrack;UV Tiles&amp;rbrack;在 Iray 中相容的 UV Tiles
* &amp;lbrack;UV Tiles&amp;rbrack;&amp;lbrack;Scripting&amp;rbrack; 將 UV Tile 匯出文件新增至 Python 文件
* 性能
* &amp;lbrack;效能&amp;rbrack;情境工具列新增按鈕，可在工作時暫停引擎計算（SHIFT+ESC）
* &amp;lbrack;效能&amp;rbrack; 透過延遲紋理集快取計算，加快專案開啟速度
* &amp;lbrack;效能&amp;rbrack; 開啟專案時不要等網格地圖載入
* &amp;lbrack;效能&amp;rbrack;&amp;lbrack;2D/3D 檢視&amp;rbrack; 未使用遮罩通道時，不計算視窗中的遮罩通道
* &amp;lbrack;效能&amp;rbrack; 載入視窗中顯示的網格地圖時，不阻擋該應用程式
* &amp;lbrack;效能&amp;rbrack; 提升儲存專案時的增量儲存速度
* &amp;lbrack;Performance&amp;rbrack;&amp;lbrack;Bakers&amp;rbrack; 變更預設膨脹設定以節省時間與專案規模
* &amp;lbrack;效能&amp;rbrack;&amp;lbrack;烘焙師&amp;rbrack; 在特定烘焙機上切換至灰階，以節省時間與專案規模
* &amp;lbrack;效能&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 提升引擎效能以更快匯出材質
* &amp;lbrack;效能&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 在開啟包含大量材質集的匯出對話框時，提升反應速度
* &amp;lbrack;效能&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 切換至「匯出清單」分頁時提升效能
* &amp;lbrack;效能&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; 縮短 Iray 啟動時間
* 其他
* &amp;lbrack;Bakers&amp;rbrack; 為材質集新增選取選項
* 將著色器實例管理移至貼圖集設定
* &amp;lbrack;2D/3D 檢視圖→在視窗底部新增訊息，以指示已編輯的遮罩類型
* &amp;lbrack;堆疊層&amp;rbrack;設定中的新增選項，可在舊版與新縮圖間切換
* &amp;lbrack;層疊&amp;rbrack; 新增視覺回饋以指示縮圖載入狀態
* &amp;lbrack;Proj&amp;rbrack; 新增投影模式「Fill （Match Per UV-Tile）」以載入影像序列
* &amp;lbrack;Proj&amp;rbrack; 在特定情況下將填色圖層投影模式更改為「填滿（逐 UV 圖塊匹配）」
* &amp;lbrack;內容&amp;rbrack; 優化 Charcoal 筆刷預設以提升效能
* 更新 Iray 至 2020.0.0 版本
* &amp;lbrack;匯出&amp;rbrack;當未選取任何選項時，停用匯出清單標籤
* 自動展開
* &amp;lbrack;自動展開&amp;rbrack;提升自動展開流程的成功率
* &amp;lbrack;自動展開&amp;rbrack;改進參數化以提升速度與穩定性

**已修正：**

* &amp;lbrack;Alembic&amp;rbrack; 匯入檔案時會忽略面板
* &amp;lbrack;Alembic&amp;rbrack; 對特定檔案提供無限載入時間
* &amp;lbrack;匯入&amp;rbrack;當僅副檔名不同時，匯入錯誤的 UDIM 影像序列
* &amp;lbrack;Crash&amp;rbrack; 嘗試開啟被其他程序鎖定的專案會導致當機
* &amp;lbrack;投影&amp;rbrack; 在使用三平面投影時複製網格上的瑕疵
* &amp;lbrack;匯出&amp;rbrack;發射通道未以美元格式匯出
* &amp;lbrack;內容&amp;rbrack; 智慧材質「炭筆」包含上色筆觸

**已知問題：**

* &amp;lbrack;紋理集清單&amp;rbrack; 無法隱藏描述
* &amp;lbrack;紋理集清單&amp;rbrack; UI 問題

### 6.1.3 (2020.1.3)

*（發布日期：2020* 年 6 月 16 日）摘要： **錯誤修正**

**補充：**

* &amp;lbrack;匯出&amp;rbrack; 在著色器參數 json 檔案中新增位移設定

**已修正：**

* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Engine&amp;rbrack; 嘗試抹除並替換現有通道時當機
* &amp;lbrack;Crash&amp;rbrack; 在材質分層中繪製遮罩後變更著色器
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;引擎&amp;rbrack; 在一些重大工程中墜毀
* &amp;lbrack;Bakers&amp;rbrack; 以名稱匹配無法與從 zBrush 匯出的 OBJ 相符
* &amp;lbrack;Displacement&amp;rbrack;&amp;lbrack;SVT&amp;rbrack; 當置換開啟時，專案開啟時不會顯示紋理
* &amp;lbrack;匯出&amp;rbrack;部分材質匯出為均勻灰色
* &amp;lbrack;匯出&amp;rbrack; 停用的貼圖集不應匯出用於 Dimension 和 Sketchfab 匯出預設
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;JavaScript&amp;rbrack; 在 onProjectOpened 事件中使用 JavaScript API 存取匯出設定時當機
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Javascript&amp;rbrack; onExportFinished（） 在匯出後不會被呼叫

### 6.1.2 (2020.1.2)

*（發布日期：2020* 年 5 月 28 日）摘要： **Substance Engine 與 Bakers 更新的錯誤修正**

**補充：**

* &amp;lbrack;Bakers&amp;rbrack; 更新至最新版本
* &amp;lbrack;烘焙師&amp;rbrack; 環境遮蔽、曲率、厚度烘焙機的新取樣方法
* 更新至最新版本的 Substance Engine
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許為專案資源建立 ResourceID
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 允許查詢通道資訊
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;Python&amp;rbrack; 新增試演與回調函數以模擬材質匯出

**已修正：**

* &amp;lbrack;Bakers&amp;rbrack; 世界空間法線中錯誤法線 Baker 使用切線法線貼圖 特定情況下
* &amp;lbrack;Bakers&amp;rbrack; 在沒有高多邊形時，使用 Optix 烘焙環境遮蔽時發生錯誤
* &amp;lbrack;動態描邊&amp;rbrack;載入特定材質集時延遲
* &amp;lbrack;匯出&amp;rbrack;不應匯出已停用的美金紋理集，glTF
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;JavaScript&amp;rbrack; 無法編輯新的 Curvature Baker 設定
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;JavaScript&amp;rbrack; alg.texturesets.addChannel（） 在某些情況下不會回傳錯誤
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;JavaScript&amp;rbrack; setProjectExportOptions（） JavaScript API 文件中的錯字
* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;JavaScript&amp;rbrack; 永遠匯出所有材質集
* &amp;lbrack;Scripting&amp;rbrack;&amp;lbrack;Python&amp;rbrack;sys.executable 會回傳 python.exe 路徑，而非 Substance Painter
* 紋理快取在 Mac OS 與 Windows/Linux 之間不相容
* &amp;lbrack;Livelink UE4&amp;rbrack; 僅最後一個材質用於合併網格中的所有材質集

**已知問題：**

* &amp;lbrack;Export&amp;rbrack;&amp;lbrack;Dimension&amp;rbrack;&amp;lbrack;Skecthfab&amp;rbrack;不應匯出已停用的材質集
* &amp;lbrack;Crash&amp;rbrack; 在材質分層中繪製遮色片後變更著色器

### 6.1.1 (2020.1.1)

*（發布日期：2020* 年 5 月 5 日）摘要： **修補程式**

**補充：**

* &amp;lbrack;匯出&amp;rbrack;覆寫的狀態視覺回饋

**已修正：**

* &amp;lbrack;匯出&amp;rbrack; 匯出器視窗在特殊解析度顯示器上過大，無法調整大小
* &amp;lbrack;匯出&amp;rbrack;匯出後選項不會儲存
* &amp;lbrack;匯出&amp;rbrack;使用「從快取」匯出預設時當機或無法匯出
* &amp;lbrack;匯出&amp;rbrack;取消匯出會產生一個意外的額外空白地圖
* &amp;lbrack;匯出&amp;rbrack;修正虛擬匯出預設設定
* &amp;lbrack;Python&amp;rbrack; PYTHONPATH env var 不被考慮
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 取消透過 Python 匯出會回傳例外錯誤
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;Export&amp;rbrack; export_project_textures PSD 檔案格式的結果錯誤
* &amp;lbrack;Bakers&amp;rbrack; 在使用 GPU 光線追蹤的 Linux 上當機

**已知問題：**

* &amp;lbrack;JavaScript&amp;rbrack; 無法編輯新的 Curvature Baker 設定
* &amp;lbrack;JavaScript&amp;rbrack;&amp;lbrack;Export&amp;rbrack; 永遠匯出所有紋理集
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 不應匯出已停用的紋理集
* &amp;lbrack;Crash&amp;rbrack; 在材質分層中繪製遮色片後變更著色器

### 6.1.0 (2020.1.0)

*（發布日期：2020* 年 4 月 22 日）摘要： **重大釋出，新增材質與網格匯出器（包含位移與鑲嵌）、更新的 UV 展開功能並加入更多控制項、新增烘焙工具、新的腳本 Python API、更佳的貼花投影用戶體驗以及新增內容**

**補充：**

* 新增材質與網格匯出器
* &amp;lbrack;匯出&amp;rbrack;全新匯出器介面
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 允許選擇每個貼圖集匯出哪些地圖通道
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 允許一次操作修改所有紋理集的紋理集大小
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 允許每個材質集使用不同的範本（USD、glTF、Sketchfab 和 Dimension 除外）
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 快速啟用與停用地圖與材質集
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 匯出解析度 8192x8192 不再是實驗性
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 允許修改每個對陣圖的檔案格式與位元深度
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 允許重設為預設參數值
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出標籤&amp;rbrack; 允許設定儲存而不匯出
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;輸出範本標籤&amp;rbrack; 將「設定」標籤重新命名為「輸出範本」標籤
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;輸出範本標籤&amp;rbrack; 允許每個預設映射定義檔案格式與位元深度
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;匯出清單標籤&amp;rbrack;新增預覽標籤，用以摘要並檢視匯出流程
* &amp;lbrack;匯入/匯出網格&amp;rbrack;匯入/匯出時間效能最佳化
* &amp;lbrack;匯出網格&amp;rbrack; 匯出網格於 FBX 中
* &amp;lbrack;匯出網格&amp;rbrack; 匯出帶有位移與分區的網格
* &amp;lbrack;匯出網格&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 重新計算正常頂點的新設定，並套用三角定位
* &amp;lbrack;匯出網格&amp;rbrack; 匯出原始網格拓撲，並由自動展開產生新的 UV
* 更新了自動 UV 展開功能，新增更多控制項
* &amp;lbrack;UV 展開&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新增設定以在新專案視窗中啟用自動 UV 展開
* &amp;lbrack;UV 展開&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新增選項以控制展開步驟（接縫、展開、包裝）
* &amp;lbrack;UV 展開&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 允許保留現有展開接縫/展開/包裝
* &amp;lbrack;UV 展開&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 全新選項可完全重新計算展開展開步驟
* &amp;lbrack;UV 展開&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新增控制邊界大小（無、小、中、大）的選項
* 新來的烘焙師
* &amp;lbrack;Bakers&amp;rbrack; 以新的網格曲率取代舊曲率
* &amp;lbrack;Bakers&amp;rbrack; 在「環境遮蔽」烘焙器中新增名稱匹配選項以忽略背面
* &amp;lbrack;烘焙器&amp;rbrack; 在「環境遮蔽」烘焙器中新增地面平面選項
* 全新腳本 Python API（3.7.6）
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;UI&amp;rbrack; Python 新指令碼選單
* &amp;lbrack;Python&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 說明選單中的新 Python 文件
* &amp;lbrack;Python&amp;rbrack; 公開 Substance Painter Python 模組：substance_painter、alg、display、project.setting、project、texturesets、ui
* &amp;lbrack;Python&amp;rbrack; 公開新的「substance_painter」Python 模組
* &amp;lbrack;Python&amp;rbrack; 公開新的 Python 子模組：alg、display、log、project、resource、texturesets、ui
* &amp;lbrack;Python&amp;rbrack; 專案變更監聽器
* &amp;lbrack;Python&amp;rbrack; Python 文件中的新範例
* &amp;lbrack;JavaScript&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 外掛選單已被 JavaScript 取代
* &amp;lbrack;Viewport&amp;rbrack; 允許透過「拖放 + ALT」從書架上建立水花投影
* 新內容
* &amp;lbrack;內容&amp;rbrack; 來自 Substance Source 的 5 款全新貼紙材質
* &amp;lbrack;內容&amp;rbrack; 新增 Maxwell 渲染器的新專案範本與匯出預設
* &amp;lbrack;內容&amp;rbrack; 新增 Keyshot 9 匯出專案範本
* &amp;lbrack;內容&amp;rbrack; 更新 Keyshot 9 匯出預設以支援位移與發射
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;匯出器&amp;rbrack; 更新所有匯出預設，以符合遊戲引擎與渲染器的最新版本
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;匯出器&amp;rbrack; 更新匯出預設檔以使用新的格式與抖動設定
* &amp;lbrack;內容&amp;rbrack; 新增模板與著色器以支援 VRay 材質（VRayMtl）
* &amp;lbrack;圖層堆疊&amp;rbrack; 允許使用垃圾桶圖示或鍵盤快速鍵刪除圖層效果
* 移除 Substance Source 插件（使用具備「傳送至」功能的啟動器）
* &amp;lbrack;Windows&amp;rbrack; 不在高階 GPU 上顯示 TDR 警告

**已修正：**

* 新專案檔案對話框中的翻譯問題
* &amp;lbrack;Bakers&amp;rbrack; 設定「儲存預處理場景檔案」已無法正常運作
* &amp;lbrack;平面投影&amp;rbrack; 投影不適用於具有重複 UV 的網格
* &amp;lbrack;Decal&amp;rbrack; 使用不同填色層投影模式時，正常通道行為的差異
* &amp;lbrack;Smudge&amp;rbrack;&amp;lbrack;Clone&amp;rbrack; 在遮罩中繪製時可能出現
* &amp;lbrack;引擎&amp;rbrack;特定圖層內容當機
* &amp;lbrack;Engine&amp;rbrack; 在某些情況下繪製時隨機當機
* &amp;lbrack;錨點&amp;rbrack;參考空遮罩時總是回傳白色
* &amp;lbrack;匯出&amp;rbrack;圖層在某些特定堆疊配置中未被考慮
* &amp;lbrack;匯出網格&amp;rbrack;無法匯出包含特殊字元的路徑
* &amp;lbrack;匯出網格&amp;rbrack;從 Linux 或 MacOS 匯出時無法讀取 glTF 檔案
* &amp;lbrack;匯入網格&amp;rbrack; 重新匯入 DAE、PLY 或 glTF 無法如預期運作

**已知問題：**

* &amp;lbrack;腳本&amp;rbrack;&amp;lbrack;JavaScript&amp;rbrack; 無法編輯新的 Curvature Baker 設定
* &amp;lbrack;Bakers&amp;rbrack; 在使用 GPU 光線追蹤的 Linux 上當機
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 不應匯出已停用的紋理集
* &amp;lbrack;Crash&amp;rbrack; 在材質分層中繪製遮色片後變更著色器

## 版本 5

### 5.3.3 (2019.3.3)

*（發布日期：2020* 年 2 月 6 日）摘要： **修正錯誤並升級至 Iray 2019.3**

**補充：**

* 升級至 Iray 2019.3
* &amp;lbrack;Log&amp;rbrack; 顯示 Ryzen CPU BIOS 過舊，導致烘焙時當機
* 擷取 ABR α 至貨架

**已修正：**

* &amp;lbrack;Baker&amp;rbrack; 若高多邊形網格沒有 UV，烘焙失敗
* &amp;lbrack;Linux&amp;rbrack; 自訂滑鼠捷徑不會被儲存
* &amp;lbrack;筆刷&amp;rbrack;大綱在某些 alpha 形狀時消失
* &amp;lbrack;平板&amp;rbrack;移動滑桿時偵測不良
* &amp;lbrack;捷徑&amp;rbrack; 無法設定任何捷徑，使用「Ctrl+Alt+滑鼠點擊」
* &amp;lbrack;Shelf&amp;rbrack; 使用繪圖板時無法看到資源提示
* &amp;lbrack;2D 檢視&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 2D 檢視預設不考慮一般資訊
* 使用特定筆刷進行 UV 對齊時會凍結
* 在濾鏡下作畫會在持續筆觸上產生瑕疵
* &amp;lbrack;Viewport&amp;rbrack; 重新匯入網格後視圖埠中的材質快取錯誤
* &amp;lbrack;匯出至 Photoshop 後儲存時發生錯誤
* &amp;lbrack;Crash&amp;rbrack; 匯入資源時在前綴中寫入特殊符號
* &amp;lbrack;Crash&amp;rbrack; 在錨點屬性中點擊該參考
* &amp;lbrack;錨點&amp;rbrack; 當錨點與參考之間存在篩選條件時，通道不會更新
* 說明選單中的 Iray 網址連結無法使用

**已知問題：**

* &amp;amprack;UV 展開&amp;rbrack; 處理高多邊形網格可能需要很長時間
* &amp;lbrack;UV 展開&amp;rbrack;在完全相同座標的頂點會合併
* &amp;lbrack;UV 展開&amp;rbrack; UV 生成在某些網格部分，在某些罕見情況下可能會失敗
* &amp;lbrack;UV 展開&amp;rbrack; 在某些情況下，單一 UV 島內的紋素比例不均勻或高度扭曲
* &amp;lbrack;UV 展開&amp;rbrack; 材質集間的紋素比例不均
* UV 展開 產生的 UV 島可能非常拉長，在某些情況下無法完全塞進 UV 空間
* &amp;lbrack;UV 展開&amp;rbrack; 退化面或非三角形網格面且邊緣較小或重疊時，可能無法進行 UV 展開

### 5.3.2 (2019.3.2)

*（發布日期：2020* 年 1 月 21 日）摘要： **錯誤修正**

**已修正：**

* 開啟以單通道模式儲存的專案時，不會顯示該網格
* 使用複製工具在圖層下方繪製時，視窗並不總是更新

**已知問題：**

* &amp;lbrack;Bakers&amp;rbrack; 與 Ryzen CPU 多執行緒相關的當機
* &amp;amprack;UV 展開&amp;rbrack; 處理高多邊形網格可能需要很長時間
* &amp;lbrack;UV 展開&amp;rbrack;在完全相同座標的頂點會合併
* &amp;lbrack;UV 展開&amp;rbrack; UV 生成在某些網格部分，在某些罕見情況下可能會失敗
* &amp;lbrack;UV 展開&amp;rbrack; 在某些情況下，單一 UV 島內的紋素比例不均勻或高度扭曲
* &amp;lbrack;UV 展開&amp;rbrack; 材質集間的紋素比例不均
* UV 展開 產生的 UV 島可能非常拉長，在某些情況下無法完全塞進 UV 空間
* &amp;lbrack;UV 展開&amp;rbrack; 退化面或非三角形網格面且邊緣較小或重疊時，可能無法進行 UV 展開

### 5.3.1 (2019.3.1)

*（發布日期：2019* 年 12 月 20 日）摘要： **修補**

**已修正：**

* 在處理具有特定 UV 投影的網格時會當機
* &amp;lbrack;ABR&amp;rbrack; 切換 Photoshop 預設時當機
* &amp;lbrack;Linux&amp;rbrack; 因 libGLX 相依性問題，無法在 CentOS 7.4 上啟動 Substance Painter
* &amp;lbrack;Bakers&amp;rbrack; 使用檔案>清理後烘焙時當機
* &amp;lbrack;烘焙程式&amp;rbrack;烘焙進度對話框取消後凍結
* &amp;lbrack;Bakers&amp;rbrack;匯出材質後烘焙網格無法運作
* &amp;lbrack;Bakers&amp;rbrack; 使用「依名稱匹配」搭配黑色網格地圖的結果
* &amp;lbrack;烘焙師&amp;brack;籠子不予考慮
* &amp;lbrack;Shelf&amp;rbrack; 匯入 PSD 檔案會導致影像損壞
* &amp;lbrack;Sample&amp;rbrack;「Mat」範例專案相機損壞且匯出預設錯誤

**已知問題：**

* &amp;lbrack;Bakers&amp;rbrack; 與 Ryzen CPU 多執行緒相關的當機
* &amp;amprack;UV 展開&amp;rbrack; 處理高多邊形網格可能需要很長時間
* &amp;lbrack;UV 展開&amp;rbrack;在完全相同座標的頂點會合併
* &amp;lbrack;UV 展開&amp;rbrack; UV 生成在某些網格部分，在某些罕見情況下可能會失敗
* &amp;lbrack;UV 展開&amp;rbrack; 在某些情況下，單一 UV 島內的紋素比例不均勻或高度扭曲
* &amp;lbrack;UV 展開&amp;rbrack; 材質集間的紋素比例不均
* UV 展開 產生的 UV 島可能非常拉長，在某些情況下無法完全塞進 UV 空間
* &amp;lbrack;UV 展開&amp;rbrack; 退化面或非三角形網格面且邊緣較小或重疊時，可能無法進行 UV 展開

### 5.3.0 (2019.3.0)

*（發布日期：2019* 年 12 月 17 日）摘要： **重大版本更新，提升手繪使用者體驗、與平板的操作、自動 UV 展開包（測試版 0.3.0）以及多元的新手繪內容**

**補充：**

* 在 Substance Painter 中整合自動 UV 展開 0.3.0 版本
* &amp;lbrack;UV 展開&amp;rbrack; Substance Painter 中無 UV 存在或部分 UV 時的自動 UV 展開
* &amp;lbrack;UV 展開&amp;rbrack;一個全域設定可啟用或停用
* &amp;lbrack;UV 展開&amp;rbrack;記錄檔中回報的版本
* &amp;lbrack;UV 展開&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 指示 UV 展開的進度
* &amp;lbrack;UI&amp;rbrack; 在情境工具列新增設定以選取筆刷預覽：完整預覽、筆刷輪廓與準星
* &amp;lbrack;工具&amp;rbrack;在 alpha 區段新增進階混合模式：除一般外，還要「最大」亮度
* &amp;lbrack;圖層堆疊&amp;rbrack; 每圖層的 Gamma 校正選項，用於 alpha 或遮色片（右鍵選單）
* &amp;lbrack;Layer Stack&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 當圖層 alpha 經過伽瑪校正時，新增「i」圖示
* &amp;lbrack;Tablet&amp;rbrack;&amp;lbrack;工具&amp;rbrack; 以最小壓力對尺寸與流量
* &amp;lbrack;Tablet&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在情境工具列新增設定，可選擇曲線壓力：線性、易入、易入出
* &amp;lbrack;Tablet&amp;rbrack;&amp;lbrack;UX&amp;rbrack; 新增 Ctrl+Alt+點擊以捲動
* 匯入 Photoshop 筆刷預設（ABR 格式）
* &amp;lbrack;ABR&amp;rbrack; 支援形狀參數
* &amp;lbrack;ABR&amp;rbrack; 支援形狀動態參數
* &amp;lbrack;ABR&amp;rbrack; 支援傳輸參數
* &amp;lbrack;ABR&amp;rbrack; 支援散射參數
* &amp;lbrack;ABR&amp;rbrack;&amp;lbrack;動態筆劃&amp;rbrack;支援圓度與翻轉
* &amp;lbrack;ABR&amp;rbrack;&amp;lbrack;Shelf&amp;rbrack; 在篩選器編輯器中顯示筆刷資料夾結構
* &amp;lbrack;ABR&amp;rbrack;&amp;lbrack;Shelf&amp;rbrack; 在縮圖中新增 Photoshop 圖示
* &amp;lbrack;ABR&amp;rbrack;&amp;lbrack;Shelf&amp;rbrack; 在 ABR 詳細縮圖中新增不支援的參數清單
* &amp;lbrack;工具&amp;rbrack;&amp;lbrack;動態筆劃&amp;rbrack; 新增動態筆劃設定，可控制產生多少隨機種子
* &amp;lbrack;工具&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新增散射抖動的分布與軸設定
* &amp;lbrack;Shortcut&amp;rbrack; 新增 Ctrl+Shift+B 以開啟烘焙視窗
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;Menu&amp;rbrack; 在「編輯」選單中新增條目以開啟烘焙視窗
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;設定&amp;rbrack; 快速鍵清單的對齊性改善
* &amp;lbrack;UI&amp;rbrack; 將壓力控制（大小與流量）圖示替換為開關按鈕
* &amp;lbrack;Viewport&amp;rbrack; 允許分別聚焦 2D 與 3D 視窗
* 更新至 QT 5.12.5
* &amp;lbrack;UI&amp;rbrack; 表示網格載入進度
* &amp;lbrack;Substance&amp;rbrack; 新增對非夾持及軟範圍的滑桿支援
* &amp;lbrack;Substance&amp;rbrack; 將 Substance 參數精度提升至 6 位小數點
* &amp;lbrack;Substance&amp;rbrack; 考慮由參數定義的步驟
* &amp;lbrack;Substance&amp;rbrack; 在使用者資料中支援條件優化動態筆劃產生
* &amp;lbrack;Substance&amp;rbrack; 允許透過使用者資料將圖形輸出指定為所有通道的遮罩
* &amp;lbrack;內容&amp;rbrack; 更新「Mat」範例專案，加入位移友善拓撲、新 ID 地圖及新攝影機
* &amp;lbrack;內容&amp;rbrack; 整合三種新濾鏡（MatFx）：漫畫書、水彩、油畫（靈感來自 Emrecan Cubukcu 的作品）
* &amp;lbrack;內容&amp;rbrack; 整合 Kyle T. Webster 套件中的 102 個 Photoshop 筆刷預設
* &amp;lbrack;內容&amp;rbrack; 整合 18 種全新筆刷預設：Paint Roller Arrow、Paint Roller Warning 文字、Charcoal Fine 等
* &amp;lbrack;內容&amp;rbrack; 整合 9 個全新 alpha：Brush Maker Paint Roller、Brush Maker Photoshop、Brush Patterns 等
* &amp;lbrack;內容&amp;rbrack; 整合兩個全新工具預設：Gouache Dense 與 Gouache Faded
* &amp;lbrack;內容&amp;rbrack; 整合 1 個新產生器：UV 檢查器（標示 UV 島嶼與接縫）
* &amp;lbrack;內容&amp;rbrack; 整合兩個全新匯出預設：Keyshot 9+ 與 Spark AR Studio
* &amp;lbrack;內容&amp;rbrack; 整合 1 個新專案範本：Spark AR Studio（Facebook）

**已修正：**

* &amp;lbrack;Tablet&amp;rbrack; 復原觸控筆筆劃（Ctrl+Z）比復原滑鼠筆劃更延遲
* &amp;lbrack;平板&amp;rbrack;繪製直線時未考慮起始與結束壓力
* &amp;lbrack;Tablet&amp;rbrack; 使用直線時，第一枚郵票會畫兩次
* &amp;lbrack;Tablet&amp;rbrack; 改善對 Huion 平板快捷鍵的支援
* &amp;lbrack;Tablet&amp;rbrack; 提升對 Huion 筆按鈕的支援
* &amp;lbrack;Tablet&amp;rbrack; 筆刷預覽與繪圖章之間的偏移
* &amp;lbrack;Tablet&amp;rbrack; 用筆修改筆刷的捷徑在罕見情況下會導致效能下降
* &amp;lbrack;繪圖板&amp;rbrack;在特定圖層上繪製時延遲
* 切換視窗時，偶爾會出現模糊的貼圖
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;Substance&amp;rbrack; 影像輸入並不總是顯示
* 「清理」不會移除已匯入專案的預設值從架上移除
* &amp;lbrack;工具&amp;rbrack;&amp;lbrack;動態筆劃&amp;rbrack;調整印章循環次數時的效能問題
* 在罕見情況下，3D/2D 視窗模式下繪製時出現刷新問題
* 畫一筆非常長的筆觸可能會導致凍結
* &amp;lbrack;工具&amp;rbrack; 使用特定動態筆觸繪製時的效能問題
* &amp;lbrack;UI&amp;rbrack; 情境工具列在選擇資料夾時仍會顯示筆刷屬性
* 對稱軸數值不會重置
* 匯入帶有浮點數值的 EXR 材質時會全黑
* Alt+點擊聲道以隔離，對濾波器和產生器都無效
* &amp;lbrack;匯出&amp;rbrack; 特定專案在匯出時當機
* &amp;lbrack;Substance&amp;rbrack;若參數被 Visible 隱藏，下拉選單預設值不正確
* &amp;lbrack;Shader&amp;rbrack; 透過材質分層定義的通道在使用者介面中不會以相同方式排序
* &amp;lbrack;Shelf&amp;rbrack; 預設值的中繼資料不會儲存在磁碟上

**已知問題：**

* &amp;amprack;UV 展開&amp;rbrack; 處理高多邊形網格可能需要很長時間
* &amp;lbrack;UV 展開&amp;rbrack;在完全相同座標的頂點會合併
* &amp;lbrack;UV 展開&amp;rbrack; UV 生成在某些網格部分，在某些罕見情況下可能會失敗
* &amp;lbrack;UV 展開&amp;rbrack; 在某些情況下，單一 UV 島內的紋素比例不均勻或高度扭曲
* &amp;lbrack;UV 展開&amp;rbrack; 材質集間的紋素比例不均
* UV 展開 產生的 UV 島可能非常拉長，在某些情況下無法完全塞進 UV 空間
* &amp;lbrack;UV 展開&amp;rbrack; 退化面或非三角形網格面且邊緣較小或重疊時，可能無法進行 UV 展開
* Meetmat 範例在導入攝影機時有一些問題

### 5.2.3 (2019.2.3)

*（發布日期：2019* 年 10 月 23 日）摘要： **錯誤修正釋出**

**補充：**

* &amp;lbrack;材質集清單&amp;rbrack; 新增按鈕以快速啟用/停用對焦模式
* &amp;lbrack;記錄&amp;rbrack; 在日誌檔中新增 Windows 10 版本號
* 更新至最新版本的 Substance Engine
* &amp;lbrack;MacOS&amp;rbrack; 對軟體進行公證，以符合新的 MacOS Catalina 發行需求

**已修正：**

* &amp;lbrack;Plugin&amp;rbrack; Plugin Source 無法運作
* &amp;lbrack;MacOS&amp;rbrack;&amp;lbrack;Shader&amp;rbrack; Mac OS 10.14.5 與 AMD：材質分層無法如預期運作

**已知問題：**

* 帶有細分的 Alembic 檔案無法匯入
* 匯入某些 Alembic 檔案時罕見當機
* 在 Pascal GPU 上用 DXR 烘焙時，介面暫時無反應

### 5.2.2 (2019.2.2)

*（發布日期：2019* 年 9 月 20 日）摘要： **錯誤修正釋出**

**已修正：**

* 透過腳本匯入資源可能導致當機
* &amp;lbrack;Plugin&amp;rbrack; 從原始碼下載素材可能導致當機

**已知問題：**

* 帶有細分的 Alembic 檔案無法匯入
* 匯入某些 Alembic 檔案時罕見當機
* 在 Pascal GPU 上用 DXR 烘焙時，介面暫時無反應

### 5.2.1 (2019.2.1)

*（發布日期：2019* 年 9 月 17 日）摘要： **錯誤修正釋出**

**已修正：**

* &amp;lbrack;Mac&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 從 MacOS 匯出的 USDZ 檔案無法開啟
* &amp;lbrack;Texture Set&amp;rbrack; 無法使用 ALT 修飾鍵隔離紋理集
* &amp;lbrack;Shelf&amp;rbrack; 預設、智慧材質與智慧遮色片在退出應用程式時都會被修改
* &amp;lbrack;圖層堆疊&amp;rbrack;刪除其他效果後無法選擇效果
* 在工具屬性面板中使用滑桿時出現閃爍現象
* 將預設匯出到架子時當機
* 匯出預設值時空間不足時當機
* 建立預設時空間不足時當機

**已知問題：**

* 帶有細分的 Alembic 檔案無法匯入
* 匯入某些 Alembic 檔案時罕見當機
* 在 Pascal GPU 上用 DXR 烘焙時，介面暫時無反應

### 5.2.0 (2019.2.0)

*（發布日期：2019* 年 7 月 25 日）摘要： **重大發行，包含烘焙師效能更新及全新預視模式+新內容**

**補充：**

* &amp;lbrack;Bakers&amp;rbrack; 新增對 DXR 與 OptiX 的 GPU 光線追蹤支援（環境遮蔽、厚度）
* &amp;lbrack;Bakers&amp;rbrack; CPU 光線追蹤的優化與加速
* &amp;lbrack;Bakers&amp;rbrack;&amp;lbrack;Vis 模式&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 視視窗中的全新烘焙視覺化模式
* &amp;lbrack;Bakers&amp;rbrack;&amp;lbrack;偏好設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新增用於啟用與停用 GPU 光線追蹤的烘焙選項
* &amp;lbrack;Bakers&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 進度條對話框的重製
* &amp;lbrack;Bakers&amp;rbrack; 改善警告與錯誤訊息
* &amp;lbrack;烘焙師&amp;rbrack; 允許更靈敏的烘焙取消
* &amp;lbrack;烘焙師&amp;rbrack;點擊取消後重新開啟烘焙視窗
* &amp;lbrack;Proj&amp;rbrack;&amp;lbrack;UX&amp;rbrack; 旋轉操作手的可用性提升
* &amp;lbrack;設定&amp;rbrack; 透過降低 HDPI 螢幕視埠解析度來提升效能的選項
* &amp;lbrack;腳本&amp;rbrack; 變更材質集解析度
* &amp;lbrack;腳本&amp;rbrack; 取得選取的材質集
* &amp;lbrack;腳本&amp;rbrack; 允許使用者選擇材質集
* &amp;lbrack;腳本&amp;rbrack;用來判斷紋理集選擇是否已變更
* &amp;lbrack;Shelf&amp;rbrack; 新增 40 種智慧材質
* &amp;lbrack;Shelf&amp;rbrack; 新增 20 款智慧口罩

**已修正：**

* &amp;lbrack;圖層堆疊&amp;rbrack;多重選取圖層時 UI 凍結
* &amp;lbrack;堆疊堆疊&amp;rbrack;將大量圖層分組會讓使用者介面凍結比平常更久
* &amp;lbrack;圖層堆疊&amp;rbrack;在某些情況下，圖層與效果可同時選取
* 繪製工具中使用的實體圖並非以正確解析度產生
* &amp;lbrack;Baker&amp;rbrack;「烘焙所有材質集」按鈕在未選取烘焙工具時未被停用
* &amp;lbrack;MacOS&amp;rbrack; 停用有關鑲嵌的警告訊息
* 投影工具搭配遮色片使用時沒有預覽功能
* 在磁碟空間不足的情況下嘗試儲存時，專案當機或損壞
* &amp;lbrack;Shelf&amp;rbrack; 在空間不足的情況下透過 shelf 匯入磁碟資源時當機
* &amp;lbrack;Shelf&amp;rbrack; 還原工作階段預設時當機
* &amp;lbrack;Shelf&amp;rbrack; 匯入以空格結尾的預設會導致當機
* &amp;lbrack;Shelf&amp;rbrack; 匯入以空白區塊結尾的前綴資源會導致當機

**已知問題：**

* 帶有細分的 Alembic 檔案無法匯入
* 匯入某些 Alembic 檔案時罕見當機
* 在 Pascal GPU 上用 DXR 烘焙時，介面暫時無反應

### 5.1.3 (2019.1.3)

*（發布日期：2019* 年 7 月 1 日）摘要： **錯誤修正並新增兩項新功能**

**補充：**

* 允許透過命令列指定 VRam 預算（例如 --vram-budget 4096）
* &amp;lbrack;QML&amp;rbrack; 揭露 QML 按鈕與核取方塊的 wrapMode 與 elide 屬性

**已修正：**

* 「跟著路徑」並非每次都有效
* 在單頻道插槽中使用的 SBSAR 無法使用頻道映射
* &amp;lbrack;圖層堆疊&amp;rbrack;在隱藏圖層時捲動時效能低
* &amp;lbrack;TextureSet&amp;rbrack; 在遮色片間點擊時當機
* &amp;lbrack;SVT&amp;rbrack; 位移顯示不正確，且在某些情況下會出現閃爍
* &amp;lbrack;Alembic&amp;rbrack; 使用點法線而非頂點法線與網格碰撞
* &amp;lbrack;Alembic&amp;rbrack;&amp;lbrack;日誌&amp;rbrack; 若匯入過程中不支援 Alembic 檔案，則在日誌中回報錯誤

**已知問題：**

* 帶有細分的 Alembic 檔案無法匯入
* 匯入某些 Alembic 檔案時罕見當機

### 5.1.2 (2019.1.2)

*（發布日期：2019* 年 5 月 21 日）摘要： **熱修補**

**已修正：**

* 選取兩個包含影像輸入的資源時當機

### 5.1.1 (2019.1.1)

*（發布日期：2019* 年 5 月 20 日）摘要： **修補程式**

**補充：**

* 更新至 Substance Engine 最新版本，並以 Substance Designer 2019.1 最新版本更新

**已修正：**

* &amp;lbrack;Substance&amp;rbrack; 若未在輸入影像中考慮「可見」
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;引擎&amp;rbrack; 變更材質集解析度在某些情況下會導致當機
* &amp;lbrack;引擎&amp;rbrack;在某些情況下會出現隨機的黑色材質
* &amp;lbrack;圖層堆疊&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 使用 SHIFT 切換遮罩可同時選取多個圖層
* &amp;lbrack;圖層堆疊&amp;rbrack;不透明度對使用穿透混合模式的繪圖效果無影響
* &amp;lbrack;圖層堆疊&amp;rbrack; 高度至正常濾鏡輸入在橡皮擦筆刷筆觸下無法正確更新
* &amp;lbrack;LayersStack&amp;rbrack; 在取消移除智慧遮罩時發生當機
* 線框閃爍陰影及時間抗鋸齒功能已啟用
* &amp;lbrack;Displacement&amp;rbrack; 在 AMD 上對某些重網格時會出現延遲
* &amp;lbrack;Windows&amp;rbrack; 透過檔案總管開啟某些專案時當機
* &amp;lbrack;直方圖&amp;rbrack;在某些情況下移除含錨點遮罩時當機
* 在某些罕見情況下，預覽產生時會當機
* &amp;lbrack;Crash&amp;rbrack; 使用過多複本與暈染工具無法重新開啟專案
* 在某些情況下，儲存後材質模式中不會顯示網格
* &amp;lbrack;Scripting&amp;rbrack; alg.mapexport.documentStructure（） 會傳回資料夾的錯誤值

**已知問題：**

* 雙擊材質集名稱會在進入重新命名模式前選取該名稱

### 5.1.0 (2019.1.0)

*（發布日期：2019* 年 4 月 23 日）摘要： **動態描邊（Dynamic Stroke）搭配專屬新內容、即時位移與鑲嵌、Iray 效果、比較遮罩效果、徑向對稱性、平面與球面投影**

**補充：**

* &amp;lbrack;工具&amp;rbrack; 動態筆觸：與筆刷筆觸並行的材質變化
* &amp;lbrack;動態描邊&amp;rbrack; 以選項顯示新的印章索引參數
* &amp;lbrack;動態筆劃&amp;rbrack; 考慮$time參數
* &amp;lbrack;動態描邊&amp;rbrack; 為每一描邊及每印章產生新的$randomseed參數
* &amp;lbrack;動態描邊&amp;rbrack; 從隨機數字開始動態描邊索引
* &amp;lbrack;動態筆劃&amp;rbrack;&amp;lbrack;Shelf&amp;rbrack; 協助尋找具有專用新圖示的動態筆劃資源
* 即時視口中的位移與平鋪
* Iray 的位移與鑲嵌
* &amp;lbrack;著色器設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 新增分頁用於控制位移與分片
* &amp;lbrack;圖層堆疊&amp;rbrack; 新增 CompareMask 效果：透過比較兩個通道產生遮色片
* &amp;lbrack;圖層堆疊&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 在右鍵選單新增條目「新增帶有高度組合的遮色片」以插入 CompareMask 效果
* &amp;lbrack;對稱&amp;rbrack;全新對稱模式：徑向塗裝
* &amp;lbrack;對稱設定&amp;rbrack;展開「設定」與「顯示」兩個區段
* &amp;lbrack;對稱設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 徑向塗裝預覽
* 顯示兩種新的投影模式：平面投影與球面投影
* &amp;lbrack;Proj&amp;rbrack; 所有投影新增形狀裁切模式
* &amp;lbrack;Proj&amp;rbrack; 平面模式搭配新操作手：表面工具
* &amp;lbrack;Proj&amp;rbrack;&amp;lbrack;Shortcut&amp;rbrack; Surface工具快捷鍵 SHIFT+W
* 具深度剔除與背面剔除的平面投影遮罩
* &amp;lbrack;三軸旋轉操縱器改良
* &amp;lbrack;工具&amp;rbrack;&amp;lbrack;UX&amp;rbrack; 按住 Alt 鍵點擊某個通道，聚焦該通道（啟用或停用其他所有通道）
* &amp;lbrack;引擎&amp;rbrack; 更新至最新版本的 Substance Engine
* &amp;lbrack;紋理集&amp;rbrack;多重選取與變更解析度
* &amp;lbrack;紋理集&amp;rbrack; 快速啟用與停用紋理集
* &amp;lbrack;紋理集&amp;rbrack; 將單獨選項與所有選項合併到新選單中
* &amp;lbrack;紋理集&amp;rbrack;&amp;lbrack;層疊&amp;rbrack; 啟用與停用新增圖示
* &amp;lbrack;堆疊層&amp;rbrack;&amp;lbrack;UX&amp;rbrack; 將效果插入已選取效果之上
* &amp;lbrack;圖層堆疊&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 重做圖層堆疊檢視選取風格
* &amp;lbrack;圖層堆疊&amp;rbrack;實例化圖層的混合模式預設為「直通」模式
* &amp;lbrack;匯出&amp;rbrack;啟用與停用抖動的選項
* &amp;lbrack;Plugin&amp;rbrack; 支援滑桿的精確修飾鍵（SHIFT）
* &amp;lbrack;Plugin&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 自動儲存新增圖示
* &amp;lbrack;腳本&amp;rbrack; 列出資料夾內容
* &amp;lbrack;腳本&amp;rbrack; 允許刪除檔案
* &amp;lbrack;腳本&amp;rbrack; 讀取所有堆疊資訊，包括已使用資源
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;動態筆觸&amp;rbrack; 新增工具與筆刷預設
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;動態筆劃&amp;rbrack; 兩種全新程序化漸層：漸層色調與漸層建構器
* &amp;lbrack;內容&amp;rbrack; 11款全新濾芯：MatFx 剝落漆、MatFx 水滴劑等
* &amp;lbrack;內容&amp;rbrack; 7個新產生器：自動縫紉機、UV 隨機色彩、UV 紋素密度等
* &amp;lbrack;內容&amp;rbrack; 93 個新 alpha：新增文字、箭頭及各種其他形狀
* &amp;lbrack;內容&amp;rbrack; 2 個全新程序化：漸層色調、漸層建構器及更多
* &amp;lbrack;內容&amp;rbrack; 21 種全新工具與筆刷預設，適用於動態筆觸：卵石、腳印、噴塗等
* &amp;lbrack;內容&amp;rbrack; 2 全新 HDRis：Canopus Ground 與 Autumn Forest
* &amp;lbrack;內容&amp;rbrack; 在書架中以隨機種子整理更新內容
* &amp;lbrack;內容&amp;rbrack;新圖示顯示顯示在架上顯示的隨機種子參數

**已修正：**

* &amp;lbrack;圖層堆疊&amp;rbrack;圖層堆疊一直拖拉不停
* &amp;lbrack;Mac&amp;rbrack;「在 Finder 中顯示」可能導致凍結
* &amp;lbrack;腳本&amp;rbrack;透過自訂使用者介面儲存的設定，若著色器檔案被移動，將會遺失
* &amp;lbrack;腳本&amp;rbrack; API 版本號碼錯誤且未更新
* &amp;lbrack;效果&amp;rbrack; 直方圖內容顯示不正確
* &amp;lbrack;效果&amp;rbrack;直方圖效果在某些情況下不會更新
* 「塑膠布料金字塔」的針腳未正確對齊。

**已知問題：**

* 雙擊材質集名稱會在進入重新命名模式前選取該名稱
* &amp;lbrack;圖層堆疊&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 使用 SHIFT 切換遮罩可同時選取多個圖層

## 版本 4

### 4.3.3 (2018.3.3)

*（發布日期：2019* 年 3 月 7 日）摘要： **錯誤修正**

**補充：**

* &amp;lbrack;內容&amp;rbrack; 整合新專案範本：「PBR - 金屬粗糙度 Alpha-blend」
* Linux 動態函式庫搜尋順序變更為優先於安裝目錄中的函式庫，優先於系統已安裝的函式庫

**已修正：**

* 網格有時會從 3D 視窗中消失（按 F 鍵重置相機）
* 更新 Substance Painter Sketchfab 上傳器，使用新的 Sketchfab 授權類型
* &amp;lbrack;Import&amp;rbrack;&amp;lbrack;glTF&amp;rbrack; glTF 檔案中定義的輸入紋理調變處理錯誤
* &amp;lbrack;Import&amp;rbrack;&amp;lbrack;glTF&amp;rbrack; glTF&amp;rbrack; 在某些情況下glTF匯入時，地面平面顯示錯誤
* &amp;lbrack;Export&amp;rbrack;&amp;lbrack;USD&amp;rbrack; Opacity 在 Arkit 中無法運作
* &amp;lbrack;出口&amp;rbrack;&amp;lbrack;USD&amp;rbrack;USDz 出口在某些情況下暴跌
* &amp;lbrack;出口&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 不節省成本匯入美元會導致崩盤
* &amp;lbrack;Export&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 貼圖平鋪模式錯誤、網格細分模式及著色器輸出類型錯誤
* &amp;lbrack;匯出&amp;rbrack;&amp;lbrack;USD&amp;rbrack; 僅對部分材質集包含所有幾何體的稀疏匯出
* &amp;lbrack;實例&amp;rbrack;嘗試刪除損壞實例圖層時當機
* &amp;lbrack;回歸&amp;rbrack;&amp;lbrack;匯出&amp;rbrack; 部分地圖未匯出至所選位元深度
* &amp;lbrack;Linux&amp;rbrack; 函式庫 libtbb.so.2 的問題

**已知問題：**

* AMD VEGA GPU 在某些情況下會出現計算凍結的情況
* Huion 平板在 Windows 作業系統上的捷徑問題

### 4.3.2 (2018.3.2)

*（發布日期：2019* 年 1 月 24 日）摘要： **新增功能（USDZ 匯出與視口材質過濾）的熱修補**

**補充：**

* &amp;lbrack;Export&amp;rbrack; 允許匯出至 USDZ
* &amp;lbrack;Viewport&amp;rbrack; 允許在顯示設定中控制紋理品質
* &amp;lbrack;Viewport&amp;rbrack; 在顯示設定中新增 mip 偏壓設定
* &amp;lbrack;Viewport&amp;rbrack; 在顯示設定中新增各向異性濾波
* &amp;lbrack;plugins&amp;rbrack; 更新官方外掛以使用 Substance Painter 2018 的樣式
* &amp;lbrack;License&amp;rbrack; 預設安裝授權於使用者資料夾

**已修正：**

* 與減壓有關的當機
* 在獨奏素材上加入 TAA
* 帶有陰影的雜訊、TAA 與帶有抖動的 alpha 測試著色器
* 移除所有經典 PBR 著色器的鏡面抖動
* 在某些情況下，著色器設定會當機
* 散射啟動在 OpenGL 與 Iray 渲染之間不會同步
* 暈染與複製工具已無法在特定網格上使用。
* 某些材質集無法在 Iray 渲染中出現
* 重新命名的材質集在關閉專案後不會被儲存
* 在 ID 地圖上拖放材質時的線框偽影
* &amp;lbrack;腳本&amp;rbrack;儲存專案時不會強制建立檔案路徑
* &amp;lbrack;腳本&amp;rbrack;回呼「onProjectAboutToSave（）」不再有效
* 論壇連結在回報錯誤視窗中失效

**已知問題：**

* AMD VEGA GPU 在某些情況下會出現計算凍結的情況
* Huion 平板在 Windows 作業系統上的捷徑問題

### 4.3.1 (2018.3.1)

*（發布日期：2018* 年 12 月 6 日）摘要： **修補**

**補充：**

* &amp;lbrack;對稱&amp;rbrack;&amp;lbrack;視窗&amp;rbrack; 2D 視圖中的對稱繪製功能回歸，並新增克隆筆刷預覽功能已修正

**已修正：**

* &amp;lbrack;匯出&amp;rbrack; 2D 檢視匯出在某些情況下輸出黑色紋理
* &amp;lbrack;Iray&amp;rbrack; 在實例化材料層後，Iray 中的正常資訊變得不正確
* 非方形材質集在某些情況下會導致當機
* &amp;lbrack;復原&amp;rbrack;多次按 Ctrl+Z 有時會隨機導致當機
* &amp;lbrack;QML&amp;rbrack; AlgScrollView 在某些情況下可以在日誌中建立警告（綁定迴圈）

**已知問題：**

* AMD VEGA GPU 在某些情況下會出現計算凍結的情況
* Huion 平板在 Windows 作業系統上的捷徑問題
* 抗鋸齒與陰影同時啟用時，可能會產生意想不到的結果

### 4.3.0 (2018.3.0)

*（發布日期：2018* 年 11 月 20 日）摘要： **視窗升級、正確的 2D 視圖匯出、新的 UI 輔助工具、強化的對稱性工具、新內容以及大幅提升效能**

**補充：**

* &amp;lbrack;抗鋸齒&amp;rbrack;&amp;lbrack;視窗&amp;rbrack; 新增 3D 視窗的時間抗鋸齒過濾（透過顯示設定）
* &amp;lbrack;匯出&amp;rbrack; 將 2D 視圖視窗的內容匯出為單一材質
* &amp;lbrack;出口&amp;rbrack;&amp;lbrack;抖動&amp;rbrack; 在出口時暴露抖動
* &amp;lbrack;圖層堆疊&amp;rbrack;圖層與資料夾上的顏色
* &amp;lbrack;圖層堆疊&amp;rbrack; 快速啟用與停用多層與效果
* &amp;lbrack;層疊&amp;rbrack;使用上下鍵與滑鼠捲動，更輕鬆地導覽混合模式
* &amp;lbrack;Proj&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 三軸額外旋轉操作手，適用於三平面
* &amp;lbrack;Proj&amp;rbrack;&amp;lbrack;Shorcuts&amp;rbrack; - 以及 + 以變更 UV 投影操作手的大小
* &amp;lbrack;著色器&amp;rbrack; 控制 PBR 塗層著色器中通道的塗層參數
* &amp;lbrack;Substance&amp;rbrack; 為濾鏡與產生器公開新的網格材質輸入
* &amp;lbrack;對稱&amp;rbrack;&amp;lbrack;視窗&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 使用操作手控制對稱偏移
* &amp;lbrack;對稱&amp;rbrack;&amp;lbrack;情境工具列&amp;rbrack;&amp;lbrack;UI&amp;rbrack;新增具有選項的對稱面板
* &amp;lbrack;對稱性&amp;rbrack; 新增對稱線交集模式
* &amp;lbrack;對稱性&amp;rbrack; 新的對稱複製游標
* &amp;lbrack;對稱&amp;rbrack;&amp;lbrack;捷徑&amp;rbrack; Q 可隱藏，-， + 可變更大小，Shift 可卡住
* &amp;lbrack;記錄&amp;rbrack; 改善無法匯出材質時的錯誤訊息
* &amp;lbrack;腳本&amp;rbrack; 允許變更或更新顯示設定中的資源
* &amp;lbrack;腳本&amp;rbrack; 允許在材質集中建立或移除通道
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;著色器&amp;rbrack; 新增各向異性支援，並使用專用著色器（pbr-metal-rough-anisotropy-angle）
* &amp;lbrack;內容&amp;rbrack;更新預覽球體，包含各向異性與修改角度
* &amp;lbrack;內容&amp;rbrack; 更新 matFx shutline
* &amp;lbrack;內容&amp;rbrack; 全新 Texturing.XYZ 無縫人臉掃描
* &amp;lbrack;內容&amp;rbrack; 新的各向異性程序式
* &amp;lbrack;內容&amp;rbrack; 新濾鏡：烘焙燈光環境
* &amp;lbrack;內容&amp;rbrack;新環境地圖：studio automotive neutral
* &amp;lbrack;內容&amp;rbrack; 新專案範本：PBR - 金屬粗糙度各向異性角（含各向異性通道）
* &amp;lbrack;內容&amp;rbrack; 新專案範本：PBR - 金屬粗糙度塗層
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;引擎&amp;rbrack; 稀疏虛擬材質（SVT）
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;偏好設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; SVT 硬體支援加速選項
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;Log&amp;rbrack; 稀疏虛擬貼圖功能（例如磁碟大小）的額外資訊
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 如果磁碟容量過低，將顯示訊息視窗以容納快取
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;偏好設定&amp;rbrack;&amp;lbrack;UI&amp;rbrack; Substance Painter 全域快取位置
* &amp;lbrack;SVT&amp;rbrack; 新增環境變數以指定 Substance Painter 快取路徑
* &amp;lbrack;SVT&amp;rbrack; 新增環境變數以啟用 SVT 硬體支援加速
* &amp;lbrack;SVT&amp;rbrack; 偵測硬體稀疏支援
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;硬體稀疏&amp;rbrack; 提高 Nvidia GPU 的最低驅動程式版本
* &amp;lbrack;SVT&amp;rbrack;&amp;lbrack;Shader&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack;&amp;lbrack;UI&amp;rbrack; 若專案啟動時出現稀疏虛擬貼圖的雜訊，提醒使用者

**已修正：**

* &amp;lbrack;色彩選擇器&amp;rbrack;嘗試選取顏色時出現的繪畫游標
* 依特定順序選取或取消選取圖層可能導致當機
* 貼上帶有遮色片的圖層實例時當機
* &amp;lbrack;使用者通道&amp;rbrack;&amp;lbrack;回歸&amp;rbrack; 重新命名使用者通道時當機
* &amp;lbrack;使用者通道&amp;rbrack;灰色筆刷預覽
* &amp;lbrack;Alembic&amp;rbrack;匯入後僅需從多個材質中取得一套材質的材質組合
* &amp;lbrack;引擎&amp;rbrack;匯出的材質與筆刷印記的視窗不同
* &amp;lbrack;引擎&amp;rbrack; 帶有水平效果的反轉不會完全影響材質
* 材質選擇器在挑選時會套用筆觸
* 將解析度切換到 128x128px 會導致當機
* 重新烘焙或實例化圖層時，網格地圖連結未正確更新
* &amp;lbrack;Substance&amp;rbrack; UserData ColorSpace 在被要求輸入的烘焙網格 Normal 上無法運作
* 使用多個著色器實例時的 MDL 關聯不匹配
* &amp;lbrack;對稱&amp;rbrack;&amp;lbrack;填充層&amp;rbrack; 對稱平面及其操作器在填色層中啟用
* &amp;lbrack;視窗&amp;rbrack;點擊後翻譯樞紐不一定更新
* &amp;lbrack;UI&amp;rbrack; 修正 HDPI 顯示器的圖示及移除佔位符

**已知問題：**

* AMD VEGA GPU 在某些情況下會出現計算凍結的情況
* Huion 平板在 Windows 作業系統上的捷徑問題
* 抗鋸齒與陰影同時啟用時，可能會產生意想不到的結果

### 4.2.3 (2018.2.3)

*（發布日期：2018年9月25日）*

**已修正：**

* &amp;lbrack;2D 檢視→建立新專案時，某些網格的 2D 檢視出現故障
* &amp;lbrack;Crash&amp;rbrack; 從 UV 投影切換到三平面投影會導致當機
* &amp;lbrack;RayCollider&amp;rbrack;因「RayCollider」多次當機
* &amp;lbrack;工具&amp;rbrack; 切換圖層會失去修改過的筆刷屬性
* 切換到橡皮擦時，筆刷設定會被重置

**已知問題：**

* AMD VEGA GPU 的運算凍結
* Huion 平板在 Windows 作業系統上的捷徑問題

### 4.2.2 (2018.2.2)

*（發布日期：2018* 年 9 月 11 日）摘要： **包含內容更新、新增腳本功能及可停用自動更新的熱修補程式**

**補充：**

* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;架架&amp;rbrack; 新增外觀架預設
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;架&amp;rbrack; 將 19 個皮膚法線轉換為用於次表面散射的材料
* &amp;lbrack;腳本&amp;rbrack; 從已開啟的專案建立專案範本
* &amp;lbrack;腳本&amp;rbrack; 取得/設定開啟專案的匯出設定
* &amp;lbrack;更新&amp;rbrack; 能夠從設定與環境變數中停用自動更新彈出視窗
* &amp;lbrack;更新&amp;rbrack;在維護過時彈出視窗中顯示「直到下一個版本」

**已修正：**

* &amp;lbrack;相機&amp;rbrack; 從正字法切換到透視時縮放錯誤
* &amp;lbrack;顯示&amp;rbrack; 有些地圖以線性格式顯示，而非 sRGB
* &amp;lbrack;Viewports&amp;rbrack;網格焦點表現不正常
* &amp;lbrack;2D 檢視&amp;rbrack; 相機損壞的專案出現消失的 UV 殼
* &amp;lbrack;SSS&amp;rbrack;&amp;lbrack;工具提示&amp;rbrack;次表面散射工具提示會顯示在日誌中
* 某些專案無法在 2018.2 中開啟，且錯誤訊息無法儲存 null substance 套件
* &amp;lbrack;遮色片&amp;rbrack; 在使用遮色片時，繪圖工具的顏色在某些情況下可能會卡住
* &amp;lbrack;材質&amp;rbrack; 地圖在特定情況下未顯示
* &amp;lbrack;Proj&amp;rbrack;&amp;lbrack;工具&amp;rbrack; 操作手與發電機同時啟動
* &amp;lbrack;Substance&amp;rbrack; 缺少的參數群組
* &amp;lbrack;腳本&amp;rbrack; 文件中的軟體名稱錯誤
* &amp;lbrack;UDIMs&amp;rbrack; 日誌中沒有關於多個 UV 磚塊上 UV 殼的資訊

**已知問題：**

* AMD VEGA GPU 的運算凍結
* Huion 平板在 Windows 作業系統上的捷徑問題

### 4.2.1 (2018.2.1)

*（發布日期：2018年8月3日）*

**已修正：**

* 升級專案時缺少的次表面散射著色器參數

**已知問題：**

* AMD VEGA GPU 的運算凍結
* Huion 平板在 Windows 作業系統上的捷徑問題

### 4.2.0 (2018.2.0)

*（發布日期：2018* 年 8 月 2 日）摘要： **夏季發行、次表面散射支援、投影與填色改進、攝影機匯入與選取、Alembic 與 glTF 支援、ID 地圖拖放、改良的 Substance 格式支援及新增內容**

**補充：**

* &amp;lbrack;SSS&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; 通用地下散射
* &amp;lbrack;SSS&amp;rbrack; 同步 MDL 與地下散射參數
* &amp;lbrack;SSS&amp;rbrack; 新增一個名為 Scattering 的灰階通道
* &amp;lbrack;SSS&amp;rbrack;&amp;lbrack;著色器設定&amp;rbrack;次表面散射（皮膚或半透明）的散射類型參數
* &amp;lbrack;SSS&amp;rbrack;&amp;lbrack;著色器設定&amp;rbrack; 次表面散射的散射縮放參數
* &amp;lbrack;SSS&amp;rbrack;&amp;lbrack;著色器設定&amp;rbrack; 次表面散射的散射色彩參數
* &amp;lbrack;SSS&amp;rbrack;&amp;lbrack;顯示設定&amp;rbrack; 次表面散射的散射樣本數量
* &amp;lbrack;Shader&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; 整合 Iray 的地下散射 MDL
* &amp;lbrack;Shader&amp;rbrack; 透過資源更新器更新 shader
* &amp;lbrack;Shader&amp;rbrack; 更新變更日誌 API 與文件
* &amp;lbrack;工具屬性&amp;rbrack;&amp;lbrack;Proj&amp;rbrack; 三平面投影的新參數
* &amp;lbrack;Viewport&amp;rbrack;&amp;lbrack;Proj&amp;rbrack; 直接使用操作手在 3D 視圖中控制填充層屬性（三平面投影）
* &amp;lbrack;捷徑&amp;rbrack;&amp;lbrack;Proj&amp;rbrack; 新增三平面投影操作手快捷鍵 Q、W、E、R、T
* &amp;lbrack;Viewport&amp;rbrack;&amp;lbrack;Pro&amp;rbrack; 直接使用操作手控制 2D 視圖中填充層屬性（UV 投影）
* &amp;lbrack;捷徑&amp;rbrack;&amp;lbrack;Proj&amp;rbrack; UV投影操控器新捷徑Q
* &amp;lbrack;情境工具列&amp;rbrack;&amp;lbrack;Proj&amp;rbrack; 控制三平面投影操作器
* &amp;lbrack;情境工具列&amp;rbrack;&amp;lbrack;Proj&amp;rbrack; 控制紫外線投影操作手
* &amp;lbrack;工具屬性&amp;rbrack; 停用投影與模板工具的貼圖平鋪
* &amp;lbrack;Stencil&amp;rbrack; 使用投影工具/模板使用非方形影像
* &amp;lbrack;Stencil&amp;rbrack; 允許在屬性視窗中控制平鋪模式
* &amp;lbrack;Stencil&amp;rbrack; 縮放不會置中於非平鋪式的範本上
* &amp;lbrack;攝影機&amp;rbrack; 從 Maya、Max、Blender、Modo、DAE 匯入攝影機
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;視窗&amp;rbrack; 選取並控制在視窗中匯入的攝影機
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;Iray&amp;rbrack; 選取並控制 Iray 中匯入的攝影機
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;UI&amp;rbrack;&amp;lbrack;新專案&amp;rbrack;&amp;lbrack;專案設定&amp;rbrack; 匯入攝影機預設為勾選
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;捷徑&amp;rbrack; 新增快速鍵以切換攝影機
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;視窗&amp;rbrack; 在視窗中新增框架
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;視窗設定&amp;rbrack; 控制畫面不透明度
* &amp;lbrack;相機&amp;rbrack;&amp;lbrack;相機設定&amp;rbrack; 最大焦距為500mm。
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;攝影機設定&amp;rbrack; 曝光比例
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;攝影機設定&amp;rbrack; 新增鎖定選項
* &amp;lbrack;攝影機&amp;rbrack;&amp;lbrack;攝影機設定&amp;rbrack; 新增還原選項
* &amp;lbrack;相機&amp;rbrack;&amp;lbrack;相機設定&amp;rbrack; 新增對焦距離屬性
* &amp;lbrack;glTF&amp;rbrack; 匯入 glTF 檔案
* &amp;lbrack;glTF&amp;rbrack; 匯入環境遮蔽地圖
* &amp;lbrack;Alembic&amp;rbrack; 匯入具靜態幾何形狀的 Alembic 1 框架
* &amp;lbrack;Shelf&amp;rbrack; 使用 ID 映射搭配修飾鍵（CTRL/Command）直接將材質拖放到網格上
* &amp;lbrack;Layer Stack&amp;rbrack; 透過拖放材料在帶有 ID 映射的網格上自動建立 ID 遮罩
* &amp;lbrack;圖層堆疊&amp;rbrack;透過拖放自動捲動圖層堆疊
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;工具屬性&amp;rbrack; 顯示 Substance 預設
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;說明選單&amp;rbrack; 說明選單的改進
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;新專案&amp;rbrack;&amp;lbrack;專案設定&amp;rbrack; 視窗重組
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;新專案&amp;rbrack;&amp;lbrack;專案設定&amp;rbrack; 以檔案取代網格術語
* &amp;lbrack;UI&amp;rbrack;&amp;lbrack;Substance&amp;rbrack; 在 UI 中顯示 Substance 屬性
* &amp;lbrack;快捷鍵&amp;rbrack; F4 可在 2D 與 3D 視圖間切換
* &amp;lbrack;捷徑&amp;rbrack;切換模板 N 與快速遮色片 U 的新捷徑
* &amp;lbrack;Substance 整合&amp;rbrack; 考慮 Substance 參數中的「可見 if」陳述
* &amp;lbrack;視窗&amp;rbrack;攝影機移動後不強制計算陰影
* &amp;lbrack;內容&amp;rbrack; 更新匯入攝影機的 MeetMat
* &amp;lbrack;Content&amp;rbrack; 新增啟用次表面散射的樣本 - JadeToad
* &amp;lbrack;內容&amp;rbrack; 新增啟用次表面散射的新 PBR 專案範本
* &amp;lbrack;內容&amp;rbrack; 已更新匯出預設以新增新的散射通道
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;架式&amp;rbrack;新增以下次表面散射支援：pbr-metal-rough-rough-alpha-test、pbr-coatated、pbr-spec-gloss
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;架&amp;rbrack;為5種智慧材質（彈珠與皮膚）新增散射通道
* &amp;lbrack;內容&amp;rbrack;&amp;lbrack;架子&amp;rbrack; 1顆新玉材
* &amp;lbrack;內容物&amp;rbrack;&amp;lbrack;架上&amp;rbrack; 1 種新蠟材質

**已修正：**

* &amp;lbrack;CMD&amp;rbrack; 使用相同命令列但版本不同，結果不同
* &amp;lbrack;TDR&amp;rbrack;如果已設定 TdrLevel 您的日誌中沒有任何錯誤
* &amp;lbrack;Baker&amp;rbrack; 環境遮蔽貼圖翻轉
* &amp;lbrack;ID Map&amp;rbrack; 在 0-1 範圍外挑貨時當機
* &amp;lbrack;Iray&amp;rbrack; 切換材質集並返回繪圖模式時當機
* &amp;lbrack;Viewport&amp;rbrack; 同步拖放視窗間的放置區域
* &amp;lbrack;引擎&amp;rbrack; 在填色圖層鋪磚或繪製小筆刷時出現 Moire 瑕疵
* &amp;lbrack;授權&amp;rbrack; 授權服務錯誤軟體版本檢查
* &amp;lbrack;授權&amp;rbrack; 重新設計我們處理驗證的方式
* &amp;lbrack;API&amp;rbrack; 即使使用範本建立，也呼叫 onNewProjectCreated 腳本 API 事件
* &amp;lbrack;Shader&amp;rbrack; 當著色器檔案未編譯時，編譯後的著色器不會從快取載入
* &amp;lbrack;Shelf&amp;rbrack; 從架子匯出 HDR 檔案會輸出一個具有壓縮值的檔案
* &amp;lbrack;匯出&amp;rbrack; EXR 匯出會將 RGB 色彩值夾在 0-1 之間
* &amp;lbrack;內容&amp;rbrack; 程序噪音 3D Perlin 噪聲分形被像素化

**已知問題：**

* AMD VEGA GPU 的運算凍結
* Huion 平板在 Windows 作業系統上的捷徑問題

### 4.1.3 (2018.1.3)

*（發布日期：2018年6月28日）*

**補充：**

* &amp;lbrack;偏好設定&amp;rbrack; 建議在 Painter 重新啟動時儲存專案

**已修正：**

* &amp;lbrack;Plugin&amp;rbrack; 搜尋 Substance Source 無法運作
* &amp;lbrack;Smart Materials&amp;rbrack; 匯入 Smart Materials 在某些情況下會導致當機
* &amp;lbrack;Smart Materials&amp;rbrack; 刪除 Smart Materials 在某些情況下會導致當機
* &amp;lbrack;儲存&amp;rbrack;在某些罕見情況下，儲存會導致當機
* &amp;lbrack;Shelf&amp;rbrack; Invert 在儲存格 2 與儲存格 3 上無法運作
* &amp;lbrack;Shelf&amp;rbrack; 部分 Alpha 中的錯字
* &amp;lbrack;Shelf&amp;rbrack; 某些材質無法正確呈現

**已知問題：**

* AMD VEGA GPU 的運算凍結

### 4.1.2 (2018.1.2)

*（發布日期：2018* 年 6 月 12 日）摘要： **改進烘焙速度、改良存檔系統、更新滑桿、更新外掛 API、中文翻譯、改良填充功能為可選**

**補充：**

* &amp;lbrack;Bakers&amp;rbrack; 以新烘焙版本提升效能
* 強制顯示對話框與不相容的 GPU
* &amp;lbrack;儲存&amp;rbrack; 顯示新的緊湊專案功能（完整/精簡儲存模式）
* &amp;lbrack;儲存&amp;rbrack; 在儲存錯誤時通知使用者
* &amp;lbrack;Clean&amp;rbrack;下一次儲存為完整/精簡模式
* &amp;lbrack;滑桿&amp;rbrack; 提升色彩/灰階條與滑桿的精度
* &amp;lbrack;滑桿&amp;rbrack;新增上/下箭頭控制
* &amp;lbrack;滑桿&amp;rbrack;顏色與灰階條滑桿的偵測區域相同
* &amp;lbrack;Plugin&amp;rbrack; 自動儲存始終以增量模式
* &amp;lbrack;Plugin&amp;rbrack; 切換外掛至新介面風格的選項
* &amp;lbrack;語言&amp;rbrack; 新增中文翻譯
* &amp;lbrack;內傾&amp;rbrack;在貼圖集設定中切換 UV 與 3D 空間鄰居內距的選項
* &amp;lbrack;腳本&amp;rbrack; 顯示儲存模式：完整/精簡或增量
* &amp;lbrack;腳本&amp;rbrack; 更新腳本/QML 文件
* &amp;lbrack;Log&amp;rbrack; 在記錄中指定儲存模式（完整/精簡或增量）

**已修正：**

* &amp;lbrack;工具&amp;rbrack; 通道槽在單通道填充時會變形為材料槽
* 載入網格（FBX）時，某些面未由材質指派時當機
* 在虛擬機上使用 NVIDIA GRID 5.2 在 Iray 中當機
* 撤銷材質預設刪除時當機
* 載入某些專案時當機
* &amp;lbrack;命令列&amp;rbrack;新增 UDIM 網格指令列 split-by-udim
* &amp;lbrack;工具列&amp;rbrack;工具列縮小
* &amp;lbrack;實例化&amp;rbrack;無法跨多個紋理集實例化點陣圖
* &amp;lbrack;Viewport&amp;rbrack; 在帶有平鋪 UV 的網格上繪製時，重新整理未完成
* &amp;lbrack;Iray&amp;rbrack; 法線貼圖會套用兩次用於介電層
* &amp;lbrack;Shelf&amp;rbrack; 部分 Substance 參數（alpha、procedural 和 matfx）中的錯字
* &amp;lbrack;Shelf&amp;rbrack; 點陣圖「僅限授權人員」的錯字
* &amp;lbrack;Script&amp;rbrack; 函式 alg.shaders.materials（） 已無法運作

**已知問題：**

* AMD VEGA GPU 的運算凍結

### 4.1.1 (2018.1.1)

*（發布日期：2018年4月3日）*

**已修正：**

* &amp;lbrack;Tablet&amp;rbrack; 變更預設互動選項時出現的問題
* &amp;lbrack;Bakers&amp;rbrack; 使用 Assimp 函式庫當機
* &amp;lbrack;Bakers&amp;rbrack; 與 A.O. 地圖的效能迴歸
* &amp;lbrack;Iray&amp;rbrack; 鏡頭變形不會套用到 Alpha 通道
* &amp;lbrack;驅動程式&amp;rbrack; 最低驅動程式需求更新
* &amp;lbrack;3Dview&amp;rbrack; 在沒有法線資訊的情況下，UDIM 網格無法正確產生法線
* &amp;lbrack;Intel&amp;rbrack; 使用 Substance Painter 2018.1.0 當機
* &amp;lbrack;Intel&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack; 內頁填充問題（黑色雜訊）

**已知問題：**

* AMD VEGA GPU 的運算凍結

### 4.1.0 (2018.1.0)

*（發布日期：2018年3月15日）*

**補充：**

* 全新整體樣式（圖示、顏色、行為）
* 新的預設版面配置
* &amp;lbrack;繪圖板&amp;rbrack;在上色時提升使用者體驗
* &amp;lbrack;主選單&amp;rbrack; 先在檢視與工具列中排序原生項目
* &amp;lbrack;主選單&amp;rbrack; 在視窗區段移動快速遮罩動作
* &amp;lbrack;主選單&amp;rbrack;將滑鼠右鍵操作移至視窗區段
* &amp;lbrack;主選單&amp;rbrack; 將「檢視」選單重新命名為「視窗」
* &amp;lbrack;快速選單&amp;rbrack;在視窗中右鍵點擊新增工具屬性
* &amp;lbrack;Dock 小工具&amp;rbrack;新增擴充基座工具列，方便快速縮減/調回
* &amp;lbrack;顯示設定&amp;rbrack; 攝影機與檢視器設定視窗合併
* &amp;lbrack;層疊&amp;rbrack;情境式右鍵選單
* &amp;lbrack;圖層堆疊&amp;rbrack;拖放以移動同一圖層內的任何效果
* &amp;lbrack;工具列&amp;rbrack;工具列與新情境工具列的重組
* &amp;lbrack;工具工具列&amp;rbrack; 將複製工具拆分成兩個獨立工具
* &amp;lbrack;工具屬性&amp;rbrack; 預覽中較淺的背景灰階值
* &amp;lbrack;工具屬性&amp;rbrack;分頁中的組織（填充與工具）
* &amp;lbrack;工具&amp;rbrack; 上色結果與模板相符
* &amp;lbrack;視窗&amp;rbrack;填充圖層新增游標
* &amp;lbrack;視窗&amp;rbrack;更流暢的導航與繪製（更高的幀率）
* &amp;lbrack;Viewport&amp;rbrack;Viewport 中的材質/通道/地圖選擇組合框
* &amp;lbrack;視窗&amp;rbrack;減少旋轉時的閃爍（陰影開啟）
* &amp;lbrack;Shelf&amp;rbrack; 開啟 Painter 時預設顯示材質
* &amp;amprack;架層&amp;brack;物質材質與材質的載入時間提升（速度提升 2 至 6 倍）
* &amp;lbrack;Shelf&amp;rbrack; 重新組織材料資料夾以符合 Substance Source 結構
* &amp;lbrack;Shelf&amp;rbrack; 將材質直接拖放到視圖的網格上
* &amp;lbrack;Shelf&amp;rbrack; 新 3D 噪音（Perlin、Perlin Fractal、Simplex 與 Worley）
* &amp;lbrack;Shelf&amp;rbrack; 全新 3D 線性漸層遮罩產生器，利用網格位置
* &amp;lbrack;Shelf&amp;rbrack; 更新基座噪音以支援非方形展開
* &amp;lbrack;Shelf&amp;rbrack; 新增了 Lens Studio（Snap 應用程式）的新範本與匯出預設
* &amp;lbrack;Shelf&amp;rbrack; 更新智慧材質與智慧遮色片以使用最新版本的遮罩編輯器（微觀細節）
* &amp;lbrack;架架&amp;rbrack; 全新範例專案「TilingMaterial」，用以打造無縫的拼貼材質
* &amp;lbrack;書架&amp;rbrack;新增筆刷預設（書法、濕式、陰影等）
* &amp;lbrack;滑桿&amp;rbrack;新增滑桿與灰階/色條樣式與行為
* &amp;lbrack;Bakers&amp;rbrack; 允許使用完整場景邊界框來計算位置圖
* &amp;lbrack;Shader&amp;rbrack; 從預設著色器參數中移除高度力參數
* &amp;lbrack;引擎&amp;rbrack; Substance 引擎已更新
* &amp;lbrack;引擎&amp;rbrack; UV 區塊間無或較少間斷
* &amp;lbrack;外掛&amp;rbrack; 更快速匯入從 Substance Source 下載的素材
* &amp;lbrack;Plugins&amp;rbrack; 更新所有外掛以符合新的整體風格
* &amp;lbrack;偏好設定&amp;rbrack; 自動預覽背景顏色變更
* &amp;lbrack;清潔&amp;rbrack; 降低專案損毀風險
* &amp;lbrack;Open&amp;rbrack; 開啟專案時間改善
* &amp;lbrack;新專案&amp;rbrack; 新專案 - 網格更新時間改善
* 節省時間 改善專案時間
* &amp;lbrack;記錄&amp;rbrack; 記錄中報告的授權類型
* &amp;lbrack;TextureSet&amp;rbrack; 將「烘焙貼圖」按鈕重新命名為「Bake Mesh Maps」
* 將「額外地圖」重新命名為「網格地圖」

**已修正：**

* &amp;lbrack;Viewport&amp;rbrack; 包含大量子物件的網格表現不佳
* &amp;lbrack;工具屬性&amp;rbrack; 拖曳影像到材質槽時通道被停用
* &amp;lbrack;工具屬性&amp;rbrack; 畫筆預覽因塗抹與複製工具而失效
* &amp;lbrack;紋理集&amp;rbrack; 使用範本時通道順序錯誤
* &amp;lbrack;Shelf&amp;rbrack; 缺少灰階轉換產生器的圖示
* &amp;lbrack;Shelf&amp;rbrack; 符號圓圈編號 alpha 已壞（缺少字型）
* 上市時對整合式 GPU 的錯誤偵測
* &amp;lbrack;當機&amp;rbrack;拖放一個以 # 字元命名的匯入資源
* &amp;lbrack;引擎&amp;rbrack; 整合式 GPU 的 VRAM 偵測問題
* &amp;lbrack;引擎&amp;rbrack; 修正了 Substance Engine Linker 中多次當機問題
* &amp;lbrack;引擎&amp;rbrack; 變更解析度時出現方形雜訊
* &amp;lbrack;後製效果&amp;rbrack;開啟後製效果時介面調整大小較慢
* &amp;lbrack;Bakers&amp;rbrack; 場景單位未正確尊重光線距離值
* &amp;lbrack;Bakers&amp;rbrack; AO 從網格遮蔽器距離被夾定為 1，無論輸入值為何
* &amp;lbrack;Bakers&amp;rbrack; 以名稱匹配會忽略某些具有特定名稱的網格
* &amp;lbrack;Bakers&amp;rbrack; 從網格多元組與子網格 ID 設定中取得的顏色總是回傳黑色影像
* &amp;lbrack;Bakers&amp;rbrack; ID 烘焙在 Blender 的二進位 FBX 網格中失敗
* &amp;lbrack;Shader&amp;rbrack; 使用 dota-2 與非 pbr-spec-gloss 的 2D 視圖噪音
* &amp;lbrack;Linux&amp;rbrack; 烘焙時僅使用一個 CPU 執行緒
* &amp;lbrack;MacOS&amp;rbrack; 當筆刷游標移至視窗時當機

**已知問題：**

* AMD VEGA GPU 的運算凍結
* 在 IRay（alpha）匯出時，未考慮扭曲後處理

## 版本 3

### 3.4.2 (2017.4.2)

*（發布日期：2018年1月24日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack; 取得匯出狀態及步驟進度
* &amp;lbrack;匯出&amp;rbrack; 允許取消匯出
* &amp;lbrack;匯出&amp;rbrack;將貼圖匯出到 Sketchfab，且不損失法線貼圖品質
* &amp;lbrack;Export&amp;rbrack; 以 glTF 二進位格式匯出 （glb）
* &amp;lbrack;匯出&amp;rbrack; 允許在匯出視窗的設定標籤中調整欄位大小
* &amp;lbrack;Shader&amp;rbrack; 新增 shader API 的變更日誌
* &amp;lbrack;腳本&amp;rbrack; 匯出貼圖時新增前回調與後回調函數
* &amp;lbrack;Iray&amp;rbrack; 升級至 SDK 2017.1（支援 Volta GPU）

**已修正：**

* 在主視窗顯示前退出應用程式時會當機
* &amp;lbrack;MAC&amp;rbrack; 載入使用 IRAY 的灰階地圖時當機
* &amp;lbrack;MAC&amp;rbrack; 在新的 High Sierra OS 中，VRAM 偵測不正確
* &amp;lbrack;Plugin&amp;rbrack; 從 Substance Source 下載資產已無法運作
* &amp;lbrack;腳本&amp;rbrack; 錯誤的最小外掛版本偵測
* &amp;lbrack;匯出&amp;rbrack; 匯出材質後儲存匯出預設失敗
* &amp;lbrack;實例化&amp;rbrack; 在無額外貼圖的貼圖中實例化的產生元問題
* &amp;lbrack;視窗&amp;rbrack;抖動在超過 4k 解析度下無法運作
* &amp;lbrack;Viewport&amp;rbrack;2D 視圖材質顯示被雜訊覆蓋
* &amp;lbrack;Shelf&amp;rbrack; 改善架上預設的載入時間
* &amp;lbrack;引擎&amp;rbrack;在色彩選擇下繪製時混合不正確

### 3.4.1 (2017.4.1)

*（發行日期：2017年12月15日）*

**補充：**

* &amp;lbrack;腳本&amp;rbrack; 透過腳本 API 匯出網格
* &amp;lbrack;Import&amp;rbrack; 停用不支援的網格檔案格式匯入（僅允許 obj、fbx、dae、ply）
* &amp;lbrack;記錄&amp;rbrack; 更精確地在日誌檔中標示 TDR 問題

**已修正：**

* 若應用程式在資源爬行完成前關閉，則當機
* 使用暈染/複製工具開啟專案時當機
* 在檢視器設定中復原著色器變更後使用重做時當機
* &amp;lbrack;引擎&amp;rbrack; 貼圖在 Painter 2017.2 與 2017.4 之間有所不同
* &amp;lbrack;Viewport&amp;rbrack; 從實例選取 ID 映射會取樣錯誤的顏色
* &amp;lbrack;匯出&amp;rbrack;匯出無效法線或遮蔽紋理時當機
* &amp;lbrack;匯出&amp;rbrack; PSD 檔案在 Photoshop CS6 中開啟時其群組會被鎖定
* &amp;lbrack;Plugin&amp;rbrack; Photoshop 外掛會忽略頻道選擇，並且總是匯出所有內容
* &amp;lbrack;圖層&amp;rbrack; 在材質集間複製/貼上錨點時會斷裂
* &amp;lbrack;圖層&amp;rbrack;若損壞，部分錨點的參考無法恢復
* &amp;lbrack;著色器&amp;rbrack;pbr塗層次級粗糙度參數被破壞
* &amp;lbrack;Steam&amp;rbrack; 版本檢查器彈出視窗在啟動時不應顯示

**已知問題：**

* &amp;lbrack;AMD&amp;rbrack; 在嘗試在網格上繪製時會當機/凍結。 可以透過更新顯示卡驅動程式來修復。

### 3.4.0 (2017.4.0)

*（發行日期：2017年11月23日）*

**補充：**

* &amp;lbrack;實例化&amp;rbrack; 允許跨層實例化參數
* &amp;lbrack;實例化&amp;rbrack;允許在來源層與實例間跳轉
* &amp;lbrack;實例化&amp;rbrack;新增「跨材質集實例化」動作
* &amp;lbrack;實例化&amp;rbrack;在層堆疊中標示重入實例（循環）
* &amp;lbrack;實例化&amp;rbrack;當來源被移除時刪除實例
* &amp;lbrack;實例化&amp;rbrack;不允許從實例資料夾外部的 Anchor 參照
* &amp;lbrack;UI&amp;rbrack; 將復原堆疊移入名為「歷史」的獨立視窗
* &amp;lbrack;Plugin&amp;rbrack; 整合 DCC Live-Link 外掛
* &amp; 引擎&amp;rbrack; 以稀疏塗裝提升繪畫效能
* &amp;lbrack;匯出&amp;rbrack; 為 Sketchfab 匯出器新增草稿與重新匯出選項
* &amp;lbrack;Shelf&amp;rbrack; 新增字型材質的「翻轉」控制項
* &amp;lbrack;Shelf&amp;rbrack; 新增 20 種程序化資料
* &amp;lbrack;Shelf&amp;rbrack; 新增 40 張 grunges 地圖（基於點陣圖與程序化）
* &amp;lbrack;Viewport&amp;rbrack; 啟用其他可見材質集的筆刷預覽碰撞
* 更新 AMD GPU 驅動程式的最低需求

**已修正：**

* 在以過高解析度計算物質時當機
* 大量使用粒子上色時會當機
* &amp;lbrack;Viewport&amp;rbrack; 在 2D 視圖中特定網格的鏡面反射錯誤
* &amp;lbrack;UI&amp;rbrack; 部分不想要的動作會出現在歷史視窗中

**已知問題：**

* &amp;lbrack;圖層&amp;rbrack;若損壞，部分錨點的參考無法恢復
* 在檢視器設定中復原著色器變更後使用重做時當機

### 3.3.3 (2017.3.3)

*（發行日期：2017年12月1日）*

**已修正：**

* &amp;lbrack;Steam&amp;rbrack; 版本檢查器彈出視窗在啟動時不應顯示
* &amp;lbrack;匯出&amp;rbrack; PSD 檔案在 Photoshop CS6 中開啟時其群組會被鎖定

### 3.3.2 (2017.3.2)

*（發布日期：2017年11月20日）*

**補充：**

* &amp;lbrack;UI&amp;rbrack; 改善新版本對話框並新增更新記錄
* &amp;lbrack;UI&amp;rbrack; 在新版本對話框中指示維護是否已過期
* &amp;lbrack;授權&amp;rbrack; 更新授權系統以處理維護日期
* &amp;lbrack;匯出&amp;rbrack; 將 Adobe 標準材質重新命名為 Adobe 尺寸

**已修正：**

* &amp;lbrack;Mac&amp;rbrack; 上色會導致黑色方格與材質損壞
* &amp;lbrack;引擎&amp;rbrack; 快取有時會在 Viewport 中消失
* &amp;lbrack;引擎&amp;rbrack; 在記憶體壓縮觸發時會出現方塊狀的雜訊
* &amp;lbrack;烘焙&amp;rbrack;烘焙特定網格時出現奇怪錯誤訊息
* &amp;lbrack;匯出&amp;rbrack; PSD 寫入錯誤，且 Photoshop 無法正確辨識
* &amp;lbrack;圖層&amp;rbrack; 不應能在多個專案間複製/貼上圖層
* &amp;lbrack;Substance&amp;rbrack; UserData 用於 Normal 輸入的色彩空間在某些情況下會反轉
* 產生器中微正規輸出反曲率
* &amp;lbrack;Shelf&amp;rbrack; HSL 濾波器也會影響 alpha 通道
* &amp;lbrack;Linux&amp;rbrack; 因缺少相依關係而在 Centos 上安裝失敗
* 安裝程式在某些情況下不會移除先前安裝中的所有資源

### 3.3.1 (2017.3.1)

*（發布日期：2017年10月26日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack; 允許從專案匯出網格
* &amp;lbrack;Shelf&amp;rbrack; 從分頁標題中移除「Sub-Shelf」
* 將後製程設定儲存在範本中
* 讓 TDR 訊息更易理解
* 改善設定視窗以回報錯誤

**已修正：**

* 刪除多個子架時會當機
* 在引擎計算過程中從關卡切換到其他關卡時會當機
* &amp;lbrack;Mac&amp;rbrack; Intel GPU 在引擎計算期間當機
* &amp;lbrack;Mac&amp;rbrack;&amp;lbrack;Viewport&amp;rbrack; 啟用抖動時效能不佳
* &amp;lbrack;Mac&amp;rbrack; MacOS 10.13 在日誌檔中被識別為「未知版本」
* 用籠子烘焙已經不行了
* &amp;lbrack;圖層&amp;rbrack; Ctrl + C 快速鍵（複製動作）不再有效
* &amp;lbrack;圖層&amp;rbrack;貼上圖層不會刷新包含錨點參考的介面
* &amp;lbrack;Anchor&amp;rbrack; 複製或複製/貼上帶有參考的圖層會中斷連結
* &amp;lbrack;匯出&amp;rbrack; 8K 匯出在某些情況下可能導致應用程式當機或死鎖
* &amp;lbrack;匯出&amp;rbrack;產生的glTF檔案格式出現多項問題
* &amp;lbrack;匯入&amp;rbrack;重新匯入相同檔名的網格已無法正常運作
* &amp;lbrack;Plugin&amp;rbrack;自動儲存視窗總是顯示在所有內容的最上方
* &amp;lbrack;UI&amp;rbrack; 在 TDR 對話框按下「Esc」時的無限迴圈
* &amp;lbrack;UI&amp;rbrack; 重設 UI 在書架視窗上顯示第二個標題列

### 3.3.0 (2017.3.0)

*（發布日期：2017年9月28日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack; 允許匯出 Adobe Project Felix 的網格與材質
* &amp;lbrack;匯出&amp;rbrack; 允許匯出為 glTF 檔案格式
* &amp;lbrack;引擎&amp;rbrack; 透過區塊壓縮優化 VRAM 中的貼圖大小
* &amp;lbrack;Viewport&amp;rbrack; 能夠在視窗中拖放網格或專案
* &amp;lbrack;UI&amp;rbrack; 改善關於 TDR 的警告訊息
* &amp;lbrack;UI&amp;rbrack; 日誌應僅在需求時顯示
* &amp;lbrack;UI&amp;rbrack; 允許清除記錄視窗的內容
* &amp;lbrack;UI&amp;rbrack; 在狀態列中顯示警告與錯誤
* &amp;lbrack;UI&amp;rbrack; 在頂部顯示分頁，與網頁瀏覽器相同
* &amp;lbrack;UI&amp;rbrack; 改善「無法繪色」的上下文與訊息
* &amp;lbrack;UI&amp;rbrack; 在檔案選單中新增「另存為複本」動作
* &amp;lbrack;Layer&amp;rbrack; 預設將平鋪設定設為 1
* &amp;lbrack;Shelf&amp;rbrack; 改良漸層濾鏡，支援 10 種動態色彩
* &amp;lbrack;Shelf&amp;rbrack; 在迷你書架的預設查詢中新增一個空格
* &amp;lbrack;Shelf&amp;rbrack; 為架上本地資源新增「在瀏覽器中開啟」動作
* &amp;lbrack;Shelf&amp;rbrack; 為 Adobe Material Standard（Project Felix）新增範本與著色器
* &amp;lbrack;Shelf&amp;rbrack; 將最大平鋪增加至 128 吋材質分層著色器
* 為面罩產生器的微觀細節新增了微曲率
* &amp;lbrack;Plugin&amp;rbrack; 新增具有可自訂時間間隔的自動儲存外掛
* &amp;lbrack;腳本&amp;rbrack; 新增「另存為複本」功能

**已修正：**

* &amp;lbrack;UI&amp;rbrack; 配置在首次啟動時就出了問題
* &amp;lbrack;匯出&amp;rbrack; 匯出時產生的 PSD 有格式錯誤
* &amp;lbrack;匯出&amp;rbrack;EXR 總是匯出 8 位元高度映射
* &amp;lbrack;匯出&amp;rbrack;匯出損毀的附加地圖時當機
* 在某些情況下，硬邊在低多邊形網格上不會被保留
* &amp;lbrack;匯入&amp;rbrack; 改善匯入有問題網格時的錯誤訊息
* &amp;lbrack;Bakers&amp;rbrack; ID Map 烘焙失敗，啟用「依名稱匹配」
* &amp;lbrack;視窗&amp;rbrack;切線空間不會與烘焙器同步
* &amp;lbrack;效果&amp;rbrack;往後移圖層不會還原錨點的參考
* &amp;lbrack;效果&amp;rbrack; 在兩個帶有錨點的遮罩之間建立連結時的重新整理問題
* &amp;lbrack;效果&amp;rbrack; 遮色片錨點不應列在遮色片上方
* &amp;lbrack;效果&amp;rbrack;從錨點擷取 Alpha 設定無法運作
* &amp;lbrack;引擎&amp;rbrack; 遮色片在第一次筆刷後會自行反轉
* &amp;lbrack;引擎&amp;rbrack; 在特定專案切換材質組時當機
* &amp;lbrack;Shelf&amp;rbrack; 刪除專案中的預設時當機
* &amp;lbrack;Shelf&amp;rbrack; 進階三平面濾鏡中的錯字
* &amp;lbrack;架架&amp;rbrack; MG Mask Builder AO 噪音評分器無法正常運作
* &amp;lbrack;Shelf&amp;rbrack; MG Mask Builder 的曲率參數反轉
* &amp;lbrack;Shelf&amp;rbrack; 匯入的 alpha 會產生材料球體預覽，而非平面預覽

### 3.2.0 (2017.2.0)

*（發布日期：2017年7月27日）*

**補充：**

* 錨點 - 圖層與遮色片參照系統
* &amp;lbrack;圖層&amp;rbrack;重新命名填色與繪製效果的功能
* &amp;lbrack;Plugin&amp;rbrack; 更新後的 Substance Source 外掛
* &amp;lbrack;腳本&amp;rbrack; 允許查詢紋理集解析度
* &amp;lbrack;腳本&amp;rbrack; 允許取得繪圖引擎的狀態
* &amp;lbrack;效能&amp;rbrack; 改善專案載入與刷印優化

**已修正：**

* &amp;lbrack;工具&amp;rbrack;調整材料參數時的效能問題
* &amp;lbrack;引擎&amp;rbrack;變更解析度時筆刷筆觸消失（4K>2K）
* &amp;lbrack;3D 檢視&amp;rbrack; 切線空間不會與烘焙器同步
* &amp;lbrack;Shelf&amp;rbrack; 使用者文件中的書架路徑不會自動建立
* &amp;lbrack;Shelf&amp;rbrack; 在更新後讓預設值與先前版本相容
* &amp;lbrack;著色器&amp;rbrack;非 PBR 著色器不再運作
* &amp;lbrack;Bakers&amp;rbrack; ID Map 烘焙失敗，啟用「依名稱匹配」
* &amp;lbrack;範例&amp;rbrack; 認識墊範例專案材質組名稱不正確
* 在建立範本前儲存專案會回傳寫入權限錯誤

### 3.1.0 (2017.1.0)

*（發布日期：2017年6月20日）*

**補充：**

* &amp;lbrack;Plugin&amp;rbrack; 新增 Substance Source 外掛（允許在架上下載資產）
* &amp;lbrack;Shelf&amp;rbrack; 4 種新字型（日文 + 簡體中文、打字機、分段）
* &amp;lbrack;書架&amp;rbrack; 230 個新 Alpha（圖案、畫筆與指紋掃描混合）
* &amp;lbrack;書架&amp;brack; 50 新程序化作品（中世紀與當代服飾的布料圖案）
* &amp;lbrack;書架&amp;rbrack; 2 張新環境地圖（Mondarrain 與 Villa Nova 街）
* &amp;lbrack;Shelf&amp;brack; 9 全新濾芯（MatFx Detail Edge Wear、Clamp、HBAO 等）
* &amp;lbrack;Shelf&amp;rbrack; 改良的預設全景環境地圖
* &amp;lbrack;Shelf&amp;rbrack; New Arnold 5 匯出預設
* &amp;lbrack;腳本&amp;rbrack; 允許將資源匯入書架

**已知問題：**

* &amp;lbrack;匯出&amp;rbrack; 編輯匯出預設非常緩慢

## 版本 2

### 2.6.2

*（發行日期：2017年10月20日）*

**補充：**

* &amp;lbrack;紋理集&amp;rbrack; 允許刪除已停用的紋理集
* &amp;lbrack;Shelf&amp;rbrack; 允許多個使用者在同一個 shelf 資料夾內寫入
* &amp;lbrack;腳本&amp;rbrack; 能夠重新載入外掛資料夾
* &amp;lbrack;腳本&amp;rbrack; 在外掛元資料中加入所需的最低 API 版本以確保相容性
* &amp;lbrack;IRay&amp;rbrack; 匯出影像對話框的改進

**已修正：**

* &amp;lbrack;引擎&amp;rbrack;變更解析度時筆劃消失的問題（4K>2K）
* &amp;lbrack;Bakers&amp;rbrack; ID Map 烘焙失敗，啟用「依名稱匹配」
* &amp;lbrack;Bakers&amp;rbrack; 錯誤訊息不夠明確
* &amp;lbrack;3D 檢視&amp;rbrack; 切線空間不會與烘焙器同步
* &amp;lbrack;工具&amp;rbrack; 使用污漬工具時出現黑色雜訊
* &amp;lbrack;著色器&amp;rbrack;非 PBR 著色器不再運作
* &amp;lbrack;Shader&amp;rbrack;「PBR塗層」已破解
* &amp;lbrack;著色器&amp;rbrack; 塗層 「pbr 塗層」著色器的粗糙度不再影響
* &amp;lbrack;Shader&amp;rbrack; Spec gloss shader 與 Iray 和 SD 不匹配
* &amp;lbrack;Shelf&amp;rbrack; 載入兩個同名但副檔名不同的檔案時當機
* &amp;lbrack;Shelf&amp;rbrack; 已無法在書架中編輯預設
* &amp;lbrack;Shelf&amp;rbrack; 無法為匯入在架子中的資產設定自訂預覽
* 從快取載入的資源會失去其使用量
* 在建立範本前儲存專案會回傳寫入權限錯誤
* 若檔名包含兩個句點，則專案儲存錯誤
* 匯入多點點的檔案 （.） 在檔名中造成問題

### 2.6.1

*（發布日期：2017年5月12日）*

**補充：**

* &amp;lbrack;TextureSet&amp;rbrack; 不允許將網格材質重新指派到任何物件

**已修正：**

* 替換烘焙貼圖後切換貼圖集時當機
* 變更圖層混合模式後執行「復原與重做」時當機
* 使用帶有大 ID 映射的「色彩選擇」效果時會當機或凍結
* &amp;lbrack;匯出&amp;rbrack; 重新命名的材質集在匯出視窗中不會按字母順序排序
* &amp;lbrack;TextureSet&amp;rbrack; 重設為預設名稱不會檢查統一性
* &amp;lbrack;TextureSet&amp;rbrack; 重新開啟專案後，已命名的材質集將被停用
* &amp;lbrack;Shelf&amp;rbrack; 缺少預設範本內容
* &amp;lbrack;Shelf&amp;rbrack; 非正方形材質會以正方形方式顯示
* &amp;lbrack;著色器&amp;rbrack;一旦紋理集被停用，相關聯的著色器就會被銷毀
* &amp;lbrack;腳本&amp;rbrack;alg.baking.setTextureSetBakingParameters（） 不再運作
* &amp;lbrack;腳本&amp;rbrack; websocket 教學中的錯字
* &amp;lbrack;腳本&amp;rbrack; AlgWidgets 中的各種問題
* &amp;lbrack;記錄&amp;rbrack; 在某些情況下無法正確偵測可用虛擬記憶體

### 2.6.0

*（發布日期：2017年4月27日）*

**補充：**

* 新增範例專案「Meet Mat」
* &amp;lbrack;Plugin&amp;rbrack; 新增「Resources Updater」外掛
* &amp;lbrack;TextureSet&amp;rbrack; 允許重新命名並為材質集新增描述
* &amp;lbrack;TextureSet&amp;rbrack; 允許重新指派材質
* &amp;lbrack;TextureSet&amp;rbrack; 在材質集清單視窗中新增設定按鈕
* &amp;lbrack;TextureSet&amp;rbrack; 在清單底部顯示「停用」的材質集
* &amp;lbrack;Substance&amp;rbrack; 使用目前材質集解析度的額外貼圖來提升效能
* &amp;lbrack;腳本&amp;rbrack; 允許更新專案中使用的資源（材質、產生器等）
* &amp;lbrack;腳本&amp;rbrack; 新增或移除書架的方法
* &amp;lbrack;腳本&amp;rbrack; 允許在專案中查詢資源資訊
* &amp;lbrack;腳本&amp;rbrack; 允許擷取可用書架清單
* &amp;lbrack;腳本&amp;rbrack; 改善 AlgWidget 縮圖教學
* &amp;lbrack;匯出&amp;rbrack; 根據檔案格式支援停用/啟用位元深度
* &amp;lbrack;記錄&amp;rbrack; 在主控台中新增外掛名稱以列印
* &amp;lbrack;記錄&amp;rbrack; 移除有關隱藏材質集的錯誤
* 更新「歡迎畫面」，新增圖示與範例文字

**已修正：**

* 在特定專案更新網格時當機
* &amp;lbrack;視窗&amp;rbrack;對稱平面內色不再可見
* &amp;lbrack;Viewport&amp;rbrack; 在使用獨立檢視時會啟用部分後製效果
* &amp;lbrack;著色器&amp;rbrack;「over_premult」混合無法正常運作
* &amp;lbrack;著色器&amp;rbrack;關於使用預設著色器進行 alpha-test 的警告
* &amp;lbrack;Shelf&amp;rbrack; 物質標籤解析錯誤
* &amp;lbrack;Shelf&amp;rbrack; MatFX 防鏽老化功能無法正常運作
* &amp;lbrack;Shelf&amp;rbrack; HSL 濾波器預設在錯誤頻道上啟用
* &amp;lbrack;Shelf&amp;rbrack; Sharpen 預設在高度/標準通道上啟用
* &amp;lbrack;匯出&amp;rbrack; Vray 匯出預設不會使用 OpenGL 法線貼圖
* &amp;lbrack;工具&amp;rbrack;複製/暈染工具產生瑕疵時的精度問題

### 2.5.3

*（發布日期：2017年3月15日）*

**已修正：**

* &amp;lbrack;Baker&amp;rbrack; 在使用特定網格烘焙時當機

**已知問題：**

* 在某些情況下，粒子可能會造成材質損壞

### 2.5.2

*（發布日期：2017年3月14日）*

**已修正：**

* &amp;lbrack;工具&amp;rbrack; Wacom 繪圖板在 Linux 上無法運作
* &amp;lbrack;工具&amp;rbrack; 使用污漬工具時出現黑色雜訊
* &amp;lbrack;Bakers&amp;rbrack; 若在籠子中使用「依名稱配對」，烘焙失敗
* &amp;lbrack;烘焙器&amp;rbrack;環境遮蔽在僅使用法線貼圖烘焙時出了問題
* &amp;lbrack;Shelf&amp;rbrack; 通用濾波器無法正確處理 alpha（Contrast/Luminosity、Highpass 等）
* &amp;lbrack;Viewport&amp;rbrack; 啟用陰影時載入專案時的效能問題
* &amp;lbrack;視窗&amp;rbrack; 在 macOS 3D 檢視中出現抖動問題
* &amp;lbrack;視窗&amp;rbrack;啟用色彩設定檔時，粒子預覽顯示錯誤
* &amp;lbrack;Iray&amp;rbrack;若 Iray 初始化失敗，將專案切換回 OpenGL 時當機
* &amp;lbrack;IRay&amp;rbrack; 在渲染 SpecGloss shader/mdl 時，光澤度會被忽略
* &amp;lbrack;Shader&amp;rbrack;Spec/Gloss shader 與 Iray 和 SD 不匹配
* &amp;lbrack;Shader&amp;rbrack; sRGB 轉換與線性轉 sRGB LUT 轉換不同
* &amp;lbrack;著色器&amp;rbrack; 載入專案時使用過時著色器呈現錯誤
* &amp;lbrack;著色器&amp;rbrack;「PBR塗層」著色器不再運作
* &amp;lbrack;匯出&amp;rbrack;即使不存在於材質集中，部分通道仍會被匯出
* &amp;lbrack;圖層&amp;rbrack; 混合模式「法線貼圖反向細節」在灰階通道上無法運作
* &amp;lbrack;UI&amp;rbrack; 在 HDPI 螢幕與顯示縮放為 150% 時，「色彩選擇視窗」的問題

**已知問題：**

* 在某些情況下，粒子可能會造成材質損壞

### 2.5.1

*（發布日期：2017年2月27日）*

**已修正：**

* &amp;lbrack;Mac&amp;rbrack; Wacom 繪圖板輸入在 3D 與 2D 視圖中都壞掉
* &amp;lbrack;Bakers&amp;rbrack; 以名稱匹配已無法正常
* &amp;lbrack;Bakers&amp;rbrack;「平均法線值」設定不再有效
* &amp;lbrack;Iray&amp;rbrack; 因缺少烘焙法線貼圖而呈現錯誤
* &amp;lbrack;Iray&amp;rbrack; 色彩設定檔與 OpenGL 渲染器相比的行為不同
* &amp;lbrack;Iray&amp;rbrack; 匯出為點陣圖渲染不包含色彩設定檔校正
* &amp;lbrack;Substance&amp;rbrack; Material filters 已失效
* &amp;lbrack;工具&amp;rbrack;筆觸不透明度不會儲存在筆刷預設中
* &amp;lbrack;工具&amp;rbrack; 複製筆刷 UV 對齊功能不再正常運作
* 匯出時，位移通道應置中為 0.5 以 0.5 為中心
* &amp;lbrack;範本&amp;rbrack; 絕對路徑儲存在範本中
* &amp;lbrack;TextureSet&amp;rbrack; 移除通道後通道紋理仍持續存在

**已知問題：**

* &amp;lbrack;Linux&amp;rbrack; Wacom 平板輸入在 3D 與 2D 檢視中無法使用
* 在某些情況下，粒子可能會造成材質損壞
* &amp;lbrack;Export&amp;rbrack; 在極少數情況下，AMD GPU 上會出現黑色矩形

### 2.5.0

*（發布日期：2017年2月21日）*

**補充：**

* 新增對 AMD Radeon Pro 與 AMD FirePro GPU 的支援
* &amp;lbrack;工具&amp;rbrack; 新增筆劃不透明度的支援
* &amp;lbrack;工具&amp;rbrack; 新增一個修飾符，允許繼續上一次筆刷筆觸
* &amp;lbrack;Iray&amp;rbrack; 更新以支援 Pascal GPU
* &amp;lbrack;Viewport&amp;rbrack; 新增對色彩設定檔（LUT）的支援
* &amp;lbrack;Substance&amp;rbrack; 整合新框架（SD6 引擎）
* &amp;lbrack;UI&amp;rbrack; 在檔案選單中增加「最近檔案」清單大小
* &amp;lbrack;Import&amp;rbrack; 使用「從物質的類別」在匯入對話框中填入前綴
* &amp;lbrack;Bakers&amp;rbrack; 允許烘焙 8K 材質
* &amp;lbrack;Bakers&amp;rbrack; 允許烘焙非方形解析度
* 烘焙重型高多邊形網格時提升記憶體消耗
* &amp;lbrack;Shelf&amp;rbrack; 鎖定書架（及專案），禁止同時編輯並避免損壞
* &amp;lbrack;Shelf&amp;rbrack; 讀取物質的類別與關鍵字，以便用於過濾
* &amp;lbrack;Shelf&amp;rbrack; 允許將資源排除於搜尋查詢結果之外
* &amp;lbrack;Shelf&amp;rbrack; 改進縮圖時間計算
* &amp;lbrack;Shelf&amp;rbrack; 允許將預設嵌入專案中
* &amp;lbrack;Shelf&amp;rbrack; 允許使用 SHIFT 快速摺疊/展開樹狀視圖
* &amp;lbrack;Shelf&amp;rbrack; 允許在資產為唯讀時儲存縮圖（本機快取）
* &amp;lbrack;Shelf&amp;rbrack;新增內容：新增濾鏡（變形、鏡像、三平面等）
* &amp;lbrack;Shelf&amp;rbrack; 新內容：全新 LUT 設定檔（經典與藝術風格，如 Film Noir、Vintage 等）
* &amp;lbrack;Shelf&amp;rbrack; 新增內容：10 種全新字型材質，可快速產生自訂文字
* &amp;lbrack;Shelf&amp;rbrack; 新範本：Unity 5 與 Unreal Engine 4
* &amp;lbrack;Shelf&amp;rbrack; 改良的 HSL 濾波器，讓藝術家更友善
* &amp;lbrack;著色器&amp;rbrack; 在 PBR 著色器中新增對高光層通道的支援
* &amp;lbrack;著色器&amp;rbrack; 新增 Alpha 測試著色器中抖動的支援
* &amp;lbrack;著色器&amp;rbrack; 新增對 PBR 著色器視差遮蔽映射的支援
* &amp;lbrack;Shader&amp;rbrack; 允許為著色器參數定義自訂 UI
* &amp;lbrack;MatLayering&amp;rbrack; 為材料分層工作流程建立新的遮罩通道
* &amp;lbrack;腳本&amp;rbrack; 允許在 SP 專案中寫入元資料
* &amp;lbrack;腳本&amp;rbrack; 允許以特定匯出預設格式匯出
* &amp;lbrack;腳本&amp;rbrack; 允許以 JSON 格式擷取著色器參數
* &amp;lbrack;腳本&amp;rbrack; 新增對 WebSocket 連線的支援
* &amp;lbrack;腳本&amp;rbrack; 新增載入著色器實例的功能
* &amp;lbrack;腳本&amp;rbrack; 新增建立新專案的可能性
* &amp;lbrack;腳本&amp;rbrack; 允許擷取專案中匯入網格的 URL
* &amp;lbrack;腳本&amp;rbrack; 允許非方形烘焙
* &amp;lbrack;腳本&amp;rbrack; 透過腳本 API 設定資料時回報錯誤
* &amp;lbrack;Substances&amp;rbrack; 新增使用者資料標籤以指定法線貼圖格式

**已修正：**

* 用物質挑色時崩潰
* 將非 RGBA32f 影像載入為環境地圖時當機
* AMD GPU 上繪製相關的當機
* &amp;lbrack;Mesh&amp;rbrack; OBJ 匯入無法辨識沒有 mtl 檔案的材質
* &amp;lbrack;Mesh&amp;rbrack; UDIM 紋理集名稱在某些網格上可能產生錯誤
* &amp;lbrack;UI&amp;rbrack; 檢視器設定中的復原/重做按鈕 偷取焦點並停止滑鼠捲動
* &amp;lbrack;UI&amp;rbrack; 部分標籤在 High-DPI 中裁切錯誤
* &amp;lbrack;圖層&amp;rbrack;「替換」繪圖效果模式在遮色片上行為不正確
* &amp;lbrack;圖層&amp;rbrack; 減法混合模式在 alpha 時的行為不正確
* &amp;lbrack;工具&amp;rbrack; 在 2D 視圖中，在 UV 邊框上繪製時筆刷尺寸會變大
* &amp;lbrack;工具&amp;rbrack; 吸附直線在高 DPI 下行為不穩定
* &amp;lbrack;工具&amp;rbrack;模板解析度有時不正確
* &amp;lbrack;Bakers&amp;rbrack; 「最大遮蔽距離」值會被夾緊，若「相對於邊界框」為「關閉」
* &amp;lbrack;Shader&amp;rbrack; 堆疊與自動參數通道定義不一致
* &amp;lbrack;3D 檢視&amp;rbrack;根據專案設定，正常通道顯示不一致
* &amp;lbrack;Viewport&amp;rbrack; 有些法線貼圖的數值會以壓縮形式呈現為偽影
* &amp;lbrack;Viewport&amp;rbrack; 預設為永久停用的後續效果
* &amp;lbrack;匯出&amp;rbrack;若缺少正常頻道，則正常混音設定不正確
* &amp;lbrack;匯出&amp;rbrack; AMD GPU 上在某些情況下產生不正確的貼圖
* &amp;lbrack;匯出&amp;rbrack;若位於群組內，著色器參數無法正確匯出
* &amp;lbrack;匯出&amp;rbrack;在自訂架中編輯匯出預設會輸出日誌錯誤
* &amp;lbrack;Shelf&amp;rbrack; 樹狀檢視篩選與資料夾名稱不完全相符
* &amp;lbrack;Shelf&amp;rbrack; 重新命名架子預設值很難讀取
* &amp;lbrack;Shelf&amp;rbrack; 匯入 Shelf 的著色器資源在重新啟動後不會被保留
* &amp;lbrack;Shelf&amp;rbrack; 內容：缺少焊接工具預設
* &amp;lbrack;Shelf&amp;rbrack; 內容：Tile Generator 無法正常運作
* &amp;amprack;架子&amp;rbrack; 內容：修正橡膠輪胎上錯誤的遮罩問題 骯髒的智慧材質
* &amp;lbrack;Shelf&amp;rbrack; 內容：修正皮革包材上錯誤的分組名稱
* &amp;lbrack;Iray&amp;rbrack; 有一半的網格在 Iray 中遺失
* &amp;lbrack;Linux&amp;rbrack; 在將資源拖曳至3D檢視上方時當機
* &amp;lbrack;Mac&amp;rbrack; 偏好設定會在 Sierra 的每次啟動時重置

**已知問題：**

* &amp;lbrack;Export&amp;rbrack; 在極少數情況下，AMD GPU 上會出現黑色矩形
* &amp;lbrack;Iray&amp;rbrack; 色彩設定檔有時會表現得異常

### 2.4.1

*（發布日期：2016年10月28日）*

**已修正：**

* 使用範本建立專案時當機
* 匯出過程中關閉匯出對話框時當機
* &amp;lbrack;Mac&amp;rbrack; 儲存專案時出現錯誤（儲存匯出預設失敗）
* &amp;lbrack;Shelf&amp;rbrack; 建立新預設會顯示兩次
* &amp;lbrack;Shelf&amp;rbrack; 沒有管理員權限，預設值無法以唯讀模式載入

### 2.4.0

*（發行日期：2016年10月27日）*

**補充：**

* &amp;lbrack;Shelf&amp;rbrack; 新增瀏覽資源介面（樹狀檢視、篩選器等）
* &amp;lbrack;Shelf&amp;rbrack; 允許將搜尋儲存為預設
* &amp;lbrack;Shelf&amp;rbrack; 允許從預設建立新視窗
* &amp;lbrack;Shelf&amp;rbrack; 匯入資源的新介面
* &amp;lbrack;Shelf&amp;rbrack; 不要在 Documents 資料夾中複製預設的寓意書架
* &amp;lbrack;架架&amp;rbrack; 新粒子預設：電路、電線、洛可可、脈絡 小
* &amp;lbrack;Shelf&amp;rbrack; 改良了舊有粒子預設，使其更易於使用（例如「Rain」）
* &amp;lbrack;Shelf&amp;rbrack; 在資源情境選單中新增資訊
* &amp;lbrack;Viewport&amp;rbrack; 在載入環境地圖時提升效能
* &amp;lbrack;Viewport&amp;rbrack; 新增非二之冪次方的環境地圖支援

**已修正：**

* 移除遮罩時當機
* 儲存預設後上色時當機
* 部分 GPU 出現環境模糊當機
* 在迷你架上指派錯誤資源時會當機
* &amp;lbrack;Shelf&amp;rbrack; Clean + 儲存 移除專案中資源的標籤與元資料
* &amp;lbrack;Shelf&amp;rbrack; 匯入預設會在書架中顯示其資源
* &amp;lbrack;匯出&amp;rbrack;由高度通道產生的法線貼圖強度較低
* &amp;lbrack;匯出&amp;rbrack;從網格生成的法線並不總是出現在最終法線貼圖中
* &amp;lbrack;匯出&amp;rbrack; 含透明的放大有時會導致完全沒有透明度
* &amp;lbrack;腳本&amp;rbrack;「alg.plugin_root_directory」可以回傳截斷的網路路徑
* &amp;lbrack;TextureSet&amp;rbrack; 在重新開啟非方形專案時，鎖定按鈕已啟用

### 2.3.1

*（發布日期：2016年10月7日）*

**補充：**

* &amp;lbrack;外掛&amp;rbrack;&amp;lbrack;Photoshop&amp;rbrack; 允許指定要匯出哪些材質/堆疊/通道
* &amp;lbrack;腳本&amp;rbrack; 函式名稱存在一些不一致之處

**已修正：**

* &amp;lbrack;匯出&amp;rbrack;在自訂匯出預設中可捨棄 Alpha
* &amp;lbrack;Export&amp;rbrack; Alpha 在 sRGB 通道上產生錯誤的伽瑪轉換
* &amp;lbrack;匯出&amp;rbrack;非方形文件會匯出為正方形
* &amp;lbrack;匯出&amp;rbrack;若缺少一張地圖，無法匯出額外地圖
* &amp;lbrack;Iray&amp;rbrack;某些參數（例如發射強度）無影響
* &amp;lbrack;NVIDIA&amp;rbrack; 使用 NVIDIA Quadro K2200/GTX 750/760 啟動時當機
* &amp;lbrack;AMD&amp;rbrack; 縮圖與預覽的顏色組合錯誤
* &amp;lbrack;AMD&amp;rbrack; 在新檔案與開啟檔案時凍結並驅動程式失效
* &amp;lbrack;Log&amp;rbrack;「software-version」在日誌檔中遺失

### 2.3.0

*（發行日期：2016年9月15日）*

**補充：**

* &amp;lbrack;Plugin&amp;rbrack; 新增「匯出至 Photoshop」外掛（匯出完整圖層堆疊）
* &amp;lbrack;匯出&amp;rbrack; 允許指定內邊距的寬度（以像素或無限為單位）
* &amp;lbrack;匯出&amp;rbrack; 允許設定 UV 外的背景類型
* &amp;lbrack;架式&amp;rbrack; 新增材質分層著色器，可混合 10 種材質
* &amp;lbrack;架式&amp;rbrack; 新增黏土著色器，可透過高度/法線通道檢視細節
* &amp;lbrack;架式&amp;rbrack;全新烘焙燈光濾鏡，具環境輸入
* &amp;lbrack;Shelf&amp;rbrack; 更新了一些遮罩產生器，以新增非正方形變換
* &amp;lbrack;Viewport&amp;rbrack; 將合成法線貼圖（normal+height+bake）新增至單人模式
* &amp;lbrack;腳本&amp;rbrack; 允許匯出額外地圖
* &amp;lbrack;腳本&amp;rbrack; 允許查詢可用的 每個材質集的額外貼圖
* &amp;lbrack;腳本&amp;rbrack; 允許擷取通道格式
* &amp;lbrack;腳本&amp;rbrack; 在烘焙文件中新增範例
* &amp;lbrack;腳本&amp;rbrack; 允許查詢圖層的可見性
* &amp;lbrack;腳本&amp;rbrack; 允許查詢圖層的混合模式與透明度
* &amp;lbrack;腳本&amp;rbrack; 允許匯出轉換後的貼圖（最終法線貼圖、混合 AO 等）
* &amp;lbrack;Substance&amp;rbrack; 讀取並連接自訂使用方式
* &amp;lbrack;捷徑&amp;rbrack; 新增修飾鍵 （SHIFT） 以循環單人模式向後循環
* &amp;lbrack;匯出&amp;rbrack; 更新預設匯出預設以停用 alpha
* &amp;lbrack;UI&amp;rbrack; 縮圖現在僅在引擎可用時才會計算
* &amp;lbrack;UI&amp;rbrack; 在縮圖計算時顯示提及

**已修正：**

* 開啟舊專案時會當機
* 當機時材質通道快取損壞
* 使用材質分層工作流程混合超過 4 種材質時會當機
* &amp;lbrack;UI&amp;rbrack; 如果工具列隱藏，工具捷徑就無法使用
* &amp;lbrack;UI&amp;rbrack; Iray 工具列在檢視選單中標示為「未命名」
* &amp;lbrack;UI&amp;rbrack; 外掛工具列在檢視選單中命名為「Untilted」
* &amp;lbrack;Baker&amp;rbrack; 在編輯烘焙設定時按下 Enter 鍵，會啟動烘焙程序
* &amp;lbrack;Baker&amp;rbrack; 某些參數的範圍不正確
* &amp;lbrack;Import&amp;rbrack; 因為數量過大無法匯入 OBJ 網格
* &amp;lbrack;匯入&amp;rbrack; 有些 OBJ 檔案匯入時子物件過多
* 匯出時，通道背景以黑色填滿，而非預設顏色
* &amp;lbrack;工具&amp;rbrack; 若 FOV 太低，粒子無法正常運作
* &amp;lbrack;工具&amp;rbrack; 子堆疊中的遮色片時，筆刷預覽顏色不正確
* 當畫筆進入 2D 視圖中的空白區域時，它會變得巨大無比
* &amp;lbrack;視窗&amp;rbrack;繪製時空白筆刷預覽 正常紋理
* &amp;lbrack;腳本&amp;rbrack; 文件錯誤：將「ambientocclusion」列為「ao」
* &amp;lbrack;腳本&amp;rbrack;以 subprocess（） 啟動的程序在關閉 Painter 時會被終止
* &amp;lbrack;架式&amp;rbrack;烘焙燈光濾鏡使用錯誤的AO輸入
* &amp;lbrack;MacOS&amp;rbrack; 已移除消防栓專案（不相容）
* 當載入 \*.spt 檔案（而非 \*.spp）時，預設專案會開啟

**已知問題：**

* &amp;lbrack;Plugin&amp;rbrack; 由於 Photoshop 的關係，高度與法線通道無法直接轉換

### 2.2.0

*（發布日期：2016年7月22日）*

**補充：**

* &amp;lbrack;Shelf&amp;rbrack; 改善搜尋系統與查詢
* &amp;lbrack;Shelf&amp;rbrack; 新增迷你書架搜尋欄位
* &amp;lbrack;著色器&amp;rbrack;允許定義滑桿的步進精度
* &amp;lbrack;Shader&amp;rbrack; 新增復原/重做按鈕以設定著色器參數
* &amp;lbrack;Shader&amp;rbrack;重新載入著色器不應重設其參數
* &amp;lbrack;MatLayering&amp;rbrack; 新增對動態材質分層與子堆疊的支援
* &amp;lbrack;MatLayering&amp;rbrack; 允許匯入 json 檔案以設定著色器設定
* &amp;lbrack;MatLayering&amp;rbrack; 解鎖材質取樣器限制（切換為無綁定材質）
* &amp;lbrack;腳本&amp;rbrack; 允許設定烘焙器設定並啟動其計算
* &amp;lbrack;Substance&amp;rbrack;除了識別碼外，請使用「usage」表示輸入/輸出連線
* &amp;lbrack;工具&amp;rbrack; 允許在投影工具的視窗中選擇預覽通道

**已修正：**

* 若物質位於錯誤資料夾，啟動時當機
* 當機報告有時無法運作，是因為日誌檔錯誤
* &amp;lbrack;Iray&amp;rbrack; 當 Iray 暫停時，後製效果不會刷新
* &amp;lbrack;Iray&amp;rbrack; 自動對焦快速鍵不再有效
* &amp;lbrack;Iray&amp;rbrack; 光圈滑桿行為會因資產大小而改變
* &amp;lbrack;圖層&amp;rbrack;第一個材質通道若全部停用，預設不會啟用
* &amp;lbrack;Shader&amp;rbrack;若「param auto」不正確，則不會列印錯誤

**已知問題：**

* &amp;lbrack;Mac&amp;rbrack; 紋理取樣數限制鎖定在 16（GPU 驅動程式問題）

### 2.1.1

*（發布日期：2016年7月1日）*

**補充：**

* &amp;lbrack;授權&amp;rbrack; 能夠變更授權檔案的位置
* &amp;lbrack;Viewport&amp;rbrack; 新增「B」快速鍵以在其他地圖間循環切換
* &amp;lbrack;匯入&amp;rbrack; 允許正確匯入 FBX 2016/2017
* &amp;lbrack;工具&amp;rbrack; 使用快速遮色片時移除檢查符號
* &amp;lbrack;Iray&amp;rbrack; 新增場景尺寸資訊
* &amp;lbrack;Iray&amp;rbrack; 允許增加最大取樣數與渲染時間
* &amp;lbrack;UI&amp;rbrack; 在滑桿上使用 +/- 按鈕時立即更新結果
* &amp;lbrack;UI&amp;rbrack; 允許灰階滑桿更精確的使用。
* &amp;lbrack;匯出&amp;rbrack;不要匯出僅為 RGB 材質的 alpha 通道
* &amp;lbrack;匯出&amp;rbrack; 更新 Dota 2 匯出預設
* &amp;lbrack;Shelf&amp;rbrack; 全新「六角形瓷磚」圖案
* &amp;lbrack;架子&amp;rbrack; 全新「焊接」工具
* &amp;lbrack;Shelf&amp;rbrack; 更新完成濾鏡以提供方向控制

**已修正：**

* &amp;lbrack;匯出&amp;rbrack;無法以 8bit 格式匯出 PSD 檔案
* &amp;lbrack;匯出&amp;rbrack; 8K 匯出在某些硬體配置上不支援
* &amp;lbrack;Export&amp;rbrack; Sketchfab 視窗被裁切
* &amp;lbrack;匯出&amp;rbrack;在 Spec/Gloss 匯出預設中粗糙度貼圖錯誤
* &amp;lbrack;UI&amp;rbrack; 在灰階滑桿中輸入已無法正常使用
* &amp;lbrack;UI&amp;rbrack; 無法在物質輸入（像是產生器）中加入過濾器
* &amp;lbrack;UI&amp;rbrack; 某些滑桿行為異常
* &amp;lbrack;UI&amp;rbrack; DeltaTime +/-對粒子的步進太大
* &amp;lbrack;Iray&amp;rbrack; 某些專案在切換到 Iray 時會阻擋該應用程式
* &amp;lbrack;Iray&amp;rbrack; 偵測硬體時當機
* &amp;lbrack;工具&amp;rbrack; 在遮色片模式下筆刷預覽顏色不正確
* &amp;lbrack;工具&amp;rbrack; 材料選擇器可用於不相容的工具
* &amp;lbrack;工具&amp;rbrack; 投影預覽不會切換為帶有 Spec/Gloss 的漫反射工作流程
* &amp;lbrack;Shelf&amp;rbrack; 變更預設著色器會破壞智慧墊/智慧遮色片預覽
* &amp;lbrack;Shelf&amp;rbrack; 有些智慧材料名稱不正確
* &amp;lbrack;Shelf&amp;rbrack;額外的 alpha 圖形已損毀且無法載入
* &amp;lbrack;視窗&amp;rbrack;切換至「額外地圖」模式，先顯示「其他」
* &amp;lbrack;Viewport&amp;rbrack; 當沒有額外地圖時，視埠切換回「其他」
* &amp;lbrack;當機&amp;rbrack;&amp;lbrack;Linux&amp;rbrack; 當機報告在 Ubuntu（Steam）上無法運作
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Linux&amp;rbrack; 網頁網址連結在 Ubuntu（Steam）上無法使用
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Windows&amp;rbrack; 當 Substance painter 不再執行時移除「crashwatcher」
* &amp;lbrack;Crash&amp;rbrack;&amp;lbrack;Mac&amp;rbrack; 當機報告系統無法正常運作
* &amp;lbrack;當機&amp;rbrack; 匯入網格時已匯入網格會導致當機
* 重啟後，紋理集選擇捷徑會重置成無

### 2.1.0

*（發行日期：2016年6月2日）*

**補充：**

* &amp;lbrack;UDIM&amp;rbrack; 從網格匯入 UDIM 平板作為貼圖集
* &amp;lbrack;Linux&amp;rbrack; 新增對 CentOS 6.6 與 Ubuntu 12.4 的支援
* &amp;lbrack;匯出&amp;rbrack; 新增 8K 解析度（實驗性）
* &amp;lbrack;匯出&amp;rbrack; 允許在匯出時選擇位元深度
* &amp;lbrack;Baker&amp;rbrack; 允許一次烘焙多個材質集
* 支援高解析度顯示器（高 DPI 縮放）
* &amp;lbrack;腳本&amp;rbrack; 在匯出時設定每個材質的自訂解析度與內距
* &amp;lbrack;Viewport&amp;rbrack; 允許透過點擊網格（透過 Ctrl+Alt+Click）切換貼圖組
* &amp;lbrack;視窗&amp;rbrack;使用滑鼠滾輪縮放時，移動滑鼠游標所在的位置
* &amp;lbrack;UI&amp;rbrack; 更新預設背景顏色與環境地圖顯示
* &amp;lbrack;UI&amp;rbrack; 為使用者頻道新增原始名稱的提示
* &amp;lbrack;UI&amp;rbrack; 變更無法重新命名頻道的背景顏色
* &amp;lbrack;工具&amp;rbrack; 使用快速遮色片時移除檢查符號
* &amp;lbrack;Shader&amp;rbrack; 允許為著色器參數及材質/遮色片定義群組
* &amp;lbrack;引擎&amp;rbrack; 小尺寸沖壓的優化
* &amp;lbrack;Stencil&amp;rbrack; 新增「W」作為捷徑以暫時切換遮色片
* &amp;lbrack;Shelf&amp;rbrack; 新增叉號按鈕以清除搜尋欄位
* &amp;lbrack;Shelf&amp;rbrack; 一鍵載入 Alpha
* &amp;lbrack;Shelf&amp;rbrack;全新匯出預設：Vray UDIM、Arnold UDIM、Spec/Gloss from Metal/Rough
* &amp;lbrack;Shelf&amp;rbrack; 新 alpha：幾何形狀、脈紋與符號
* 在 Substance Painter 執行檔的屬性中新增名稱與版本

**已修正：**

* &amp;lbrack;Substance&amp;rbrack; 無法同時使用普通通道與附加地圖
* &amp;lbrack;Iray&amp;rbrack; MDL 折射與吸收設定無法運作
* &amp;lbrack;Iray&amp;rbrack; 原始場景比例未被保存
* &amp;lbrack;Shelf&amp;rbrack; Specular/Glossiness 範本使用了錯誤的著色器
* &amp;lbrack;匯出&amp;rbrack;預設匯出預設不會匯出某些地圖（像是AO）
* &amp;lbrack;Viewport&amp;rbrack; 在 2D 檢視中點擊 UV 外部時，樞軸點不會更新
* &amp;lbrack;UI&amp;rbrack; 滑桿值已四捨五入
* &amp;lbrack;UI&amp;rbrack; 有時編輯滑桿數值時，空閒空間非常小
* &amp;lbrack;新專案&amp;rbrack;範本下拉選單未正確更新（從 1.x 更新到 2.x）
* &amp;lbrack;腳本&amp;rbrack; 修正自訂按鈕上的「懸停」行為
* &amp;lbrack;Mac&amp;rbrack;在空白專案上復原會鎖定相機

**已知問題：**

* Ubuntu 上無法提供當機報告
* 有些網址按鈕可能無法使用，請參考我們的常見問題集作為解決方法

### 2.0.5

*（發布日期：2016年4月29日）*

**補充：**

* &amp;lbrack;Shelf&amp;rbrack; 新增/更新非 PBR 範本、著色器與匯出預設
* &amp;lbrack;Shelf&amp;rbrack; 更新 UE4 匯出預設，加入環境遮蔽

**已修正：**

* 開啟並儲存某些資源損毀的專案時當機
* &amp;lbrack;Viewport&amp;rbrack; 線框在 2D 視圖中看起來壞掉了
* &amp;lbrack;Shelf&amp;rbrack; 部分工作室環境地圖的效能提升
* &amp;lbrack;Shelf&amp;rbrack; 部分工作室環境地圖會被複製
* &amp;amprack;架子&amp;rbrack; 缺少「烘焙燈光材質」
* &amp;lbrack;Shelf&amp;rbrack; 缺少「灰階轉換」產生器

### 2.0.4

*（發布日期：2016年4月26日）*

**補充：**

* 改善網格碰撞並優化線框渲染
* 在大型專案中提升效能與記憶體管理
* 提升滑桿精準度與步進
* &amp;lbrack;UI&amp;rbrack; 僅在驗證滑桿時更新引擎（輸入值時不行）
* &amp;lbrack;UI&amp;rbrack; 將 Iray 開關移至主工具列中的專用按鈕（並更改其快捷鍵）
* &amp;lbrack;工具&amp;rbrack; 新增複製工具來源位置行為設定
* &amp;lbrack;著色器&amp;rbrack; 允許在自訂著色器中讀取網格頂點顏色
* &amp;lbrack;腳本&amp;rbrack; 允許擷取紋理集、通道與圖層清單
* &amp;lbrack;腳本&amp;rbrack; 新增輔助函數（URL 到路徑，從專案取得匯出路徑）
* &amp;lbrack;Mac&amp;rbrack; 在日誌檔中偵測 Mac Os「El Capitan」版本

**已修正：**

* 第二次匯出至 Substance Share 後當機
* 在使用快速遮色片資料在材質集之間複製圖層時會當機。
* 有些專案的更新器非常長，會消耗大量記憶體
* &amp;lbrack;工具&amp;rbrack;使用複製/暈染工具選取粒子預設時當機
* &amp;lbrack;Baker&amp;rbrack; 載入 FBX 檔案對重型網格來說太耗時
* &amp;lbrack;Viewport&amp;rbrack; 部分電腦上的拉伸環境地圖
* &amp;lbrack;Viewport&amp;rbrack; 筆刷 alpha 轉換錯誤
* &amp;lbrack;匯出&amp;rbrack; Alpha 會以透明片形式儲存，而非與 Tiff 檔案分開的通道。
* &amp;lbrack;匯出&amp;rbrack; 一般通道總是匯出為 OpenGL
* &amp;lbrack;Iray&amp;rbrack; 缺少 Iray 設定的滑桿名稱
* &amp;lbrack;Iray&amp;rbrack; 在 Retina/高 DPI 上渲染解析度錯誤
* &amp;lbrack;Iray&amp;rbrack; 在 Iray 模式下調整介面大小時當機
* &amp;lbrack;Iray&amp;rbrack; 在某些低解析度下渲染時，效能大幅下降
* &amp;lbrack;Iray&amp;rbrack; 暫停功能無法運作（Iray 仍在背景進行運算）
* 正常通道有時會出現黑色方形的雜訊
* 法線通道會被灰階濾鏡反轉
* 如果堆疊裡有 alpha，正常通道就無法正常混合
* 即使專案尚未儲存，開啟專案時也會在磁碟上編輯專案
* 在某些專案中重新匯入網格會導致 GPU 效能非常差
* 當未接觸網格時，筆刷方向不正確
* 歡迎畫面中缺少 Substance Share 標誌

### 2.0.2

*（發布日期：2016年3月25日）*

**補充：**

* &amp;lbrack;Iray&amp;rbrack; 更新規格/光澤範本與著色器以與 Iray 相容
* &amp;lbrack;匯出&amp;rbrack; 能夠將截圖匯出至 ArtStation
* &amp;lbrack;腳本&amp;rbrack; 支援從外掛目錄執行
* &amp;lbrack;腳本&amp;rbrack; 允許「另存新檔」
* &amp;lbrack;UI&amp;rbrack; 允許雙擊滑桿以編輯其值
* 將 Vela 樣本移至 Substance 分享
* 全新範例專案：Sphere 預覽
* 提醒使用者有關 shell 擴充功能衝突

**已修正：**

* Substance Painter 1.x 安裝程式覆寫安裝程式
* &amp;lbrack;UI&amp;rbrack; 頻道清單配置因篩選器而失效
* &amp;lbrack;UI&amp;rbrack; 著色器參數不會顯示
* &amp;lbrack;UI&amp;rbrack; 調整圖層大小視窗會錯誤裁剪內容
* &amp;lbrack;工具&amp;rbrack; 不透明度通道並非總是正確使用
* &amp;lbrack;工具&amp;rbrack; 暈染/複製不適用於對稱
* &amp;lbrack;工具&amp;rbrack;部分通道的筆刷預覽透明度不正確
* &amp;lbrack;Iray&amp;rbrack; 在尚未建立 Iray 時當機
* &amp;lbrack;Iray&amp;rbrack; 無法從專案載入 iray 設定資料
* &amp;lbrack;Iray&amp;rbrack; Iray 在暫停後不會處理設定修改
* &amp;lbrack;Shelf&amp;rbrack; 將材料匯入到架櫃無法運作
* 模板無法在普通通道上使用
* 在某些專案上繪製時當機
* 在某些專案中使用粒子上色時會當機
* 在某些運算過程中與 Pixel 處理器當機

### 2.0.0

*（發布日期：2016年3月16日）*

**補充：**

* 主工具列中的 Substance Store 捷徑
* 具備檢視模式與截圖匯出功能的 Iray 渲染器
* 支援「智慧遮罩」的建立與使用
* 支援 Specular/Glossines PBR 工作流程（新增擴散通道）
* 鏈化物質（將物質插入物質影像輸入）
* 支援自訂外掛程式腳本
* 使用 Sobel 濾波器提升高度轉換為正常值的轉換率
* 將模板/投影預覽解析度切換至 2K
* 預設新增新專案的正常頻道
* 從輸出節點讀取使用者資料標籤，以預設啟用或停用某物質的通道
* 在 TextureSet 設定中顯示法線/AO 混合
* &amp;lbrack;工具&amp;rbrack; 新增用於混合與擴散色彩的暈染工具
* &amp;lbrack;工具&amp;rbrack;新增複製工具，用於複製材質部分
* &amp;lbrack;工具&amp;rbrack; 允許選擇污漬、複製及橡皮擦工具的通道
* &amp;lbrack;圖層&amp;rbrack; 為填充效果名稱新增實體名稱
* &amp;lbrack;圖層&amp;rbrack; 允許將遮色片匯出到剪貼簿
* &amp;lbrack;視窗&amp;rbrack; 切換透視與正投影模式
* &amp;lbrack;視窗&amp;rbrack; 允許在透視模式下控制視野
* &amp;lbrack;視窗&amp;rbrack; 允許使用 CTRL+中鍵點擊設定景深距離
* &amp;lbrack;Viewport&amp;rbrack; 允許在 3D 檢視中拖放環境地圖。
* &amp;lbrack;視窗&amp;rbrack;引擎進行強運算時的反饋效果改善
* &amp;lbrack;匯出&amp;rbrack; 允許將著色器參數匯出為 json 檔案
* &amp;lbrack;UI&amp;rbrack; 更新介面，新增圖示、顏色與版面配置
* &amp;lbrack;UI&amp;rbrack; 將資產名稱新增至迷你書架
* &amp;lbrack;UI&amp;rbrack; 預設摺疊「通道映射」
* &amp;lbrack;Shader&amp;rbrack; 為著色器材質參數選擇自訂顏色
* &amp;lbrack;Shelf&amp;rbrack; 在拖放資源時詢問要匯入檔案的位置
* &amp;lbrack;Shelf&amp;rbrack; 智慧材質與產生器全新預覽球體
* &amp;lbrack;Shelf&amp;rbrack; 新增鏡面光澤著色器
* &amp;lbrack;架&amp;rbrack;全新硬質表面形狀
* &amp;lbrack;Shelf&amp;rbrack; 新增 Alpha 材質與形狀
* &amp;lbrack;書架&amp;rbrack;全新皮膚材質
* &amp;lbrack;架上&amp;rbrack; 全新掃描型材料與智慧型材料
* &amp;amprack;架櫃&amp;brack; 新智慧材質與舊材質的規格/光澤支援
* &amp;lbrack;架子&amp;rbrack;全新金屬表面模擬用的 Finish 濾網
* &amp;amprack;Shelf&amp;rbrack; 全新強大的遮罩產生器「遮罩編輯器」
* &amp;lbrack;架子&amp;brack;重新加工並清理舊材料
* 全新「Vela」樣本專案

**已修正：**

* &amp;lbrack;設定&amp;rbrack; 攝影機旋轉與縮放速度會被專案覆蓋
* &amp;lbrack;Viewport&amp;rbrack; 預設法線紋理的精度問題導致反射不正確
* &amp;lbrack;Viewport&amp;rbrack; Vignette 預設為啟用
* &amp;lbrack;Viewport&amp;rbrack; 產物會出現在環境地圖邊界（Nvidia GPU）
* &amp;lbrack;Viewport&amp;rbrack; 投影/模板模式下的縮圖載入時間非常長
* &amp;lbrack;Baker&amp;rbrack; 將烘焙的材質以 16 位元整數儲存，而非 32 位元。
* &amp;lbrack;層數&amp;rbrack;堆疊中顯示過時物質
* 某些通道的預設顏色與位元深度不正確（例如：高光、光澤）
* 修正了橡皮擦行為，導致在直通模式下停用混合

**已知問題：**

* 對稱無法與塗抹與複製工具搭配使用
* ArtStation 匯出功能遺失

## 版本 1

### 1.7.3

*（發布日期：2016年3月1日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack;新增停用內距的選項
* &amp;lbrack;Shelf&amp;rbrack; 支援架子層級結構於架上資料夾內

**已修正：**

* 在覆蓋先前唯讀檔案時當機
* 開啟第二個專案時當機
* 載入某些縮圖（書架、圖層或工具提示）時當機
* 停用「保留網格上描邊位置」無法正常運作
* &amp;lbrack;匯出&amp;rbrack;點陣圖的放大會以最近篩選方式完成
* 資源的發現非常緩慢
* &amp;lbrack;Shelf&amp;rbrack; Blur 濾鏡不相容 16 位元
* &amp;lbrack;工具&amp;rbrack;若載入舊工具預設，對稱功能無法運作
* 鏡面通道的色彩對話框不會進行色彩空間轉換

### 1.7.2

*（發行日期：2016年1月13日）*

**補充：**

* &amp;lbrack;圖層&amp;rbrack; 允許為填色圖層指定預設傾斜

**已修正：**

* &amp;lbrack;Export&amp;rbrack; Sketchfab 匯出功能不再運作
* &amp;lbrack;圖層&amp;rbrack;即使在填色時，雙線性過濾也會套用，無需任何轉換
* &amp;lbrack;工具&amp;rbrack; 在投影模式下使用帶有影像輸入的物質表現不佳
* &amp;lbrack;工具&amp;rbrack; 材料選擇器壞了

### 1.7.1

*（發行日期：2015年12月18日）*

**已修正：**

* 切換材質集時當機
* 繪畫時表現緩慢

### 1.7.0

*（發行日期：2015年12月17日）*

**補充：**

* &amp;lbrack;效能&amp;rbrack; 同時計算圖層內容及其縮圖
* &amp;lbrack;匯出&amp;rbrack;在專案旁儲存匯出路徑為相對
* &amp;lbrack;Layers&amp;rbrack; 新增混合模式：減法與加/加
* &amp;lbrack;圖層&amp;rbrack; 全新雙線性 HQ 填充層篩選功能
* &amp;lbrack;Shader&amp;rbrack; 在偏好設定中設定縮圖生成的預設著色器。
* &amp;lbrack;著色器&amp;rbrack; 允許為每個貼圖集指定著色器
* &amp;lbrack;Shader&amp;rbrack; 允許從架上取樣紋理
* &amp;lbrack;工具&amp;rbrack;新的「包裹」筆刷行為用於繪畫
* &amp;lbrack;工具&amp;rbrack; 改善濾鏡效果並減少繪畫時的鋸齒現象
* &amp;lbrack;工具&amp;rbrack; 改善次像素繪製品質
* &amp;lbrack;工具&amp;rbrack; 移除筆刷設定的「基本」顯示，並改善框架開啟/關閉圖示
* &amp;lbrack;選單&amp;rbrack; 在右鍵選單中新增效果圖示
* 從專案建立範本
* &amp;lbrack;Shelf&amp;rbrack; 新模板：PBR、Dota 2
* &amp;lbrack;Shelf&amp;rbrack; 全新匯出預設：Dota 2
* &amp;amprack;架架&amp;rbrack; 新增著色器：Dota 2、PBR 車漆、PBR 塗層、PBR 天鵝絨
* &amp;lbrack;架子&amp;brack; 新材質：鋼鐵鏽蝕與磨損，風格化燈光
* &amp;lbrack;架子&amp;rbrack; 全新濾鏡：模糊方向、風格化光影
* &amp;lbrack;Shelf&amp;rbrack; 新筆刷：預設軟筆刷與預設硬刷，並新增 alpha 以改善硬度控制
* &amp;lbrack;Shelf&amp;rbrack; 新產生器：3D Distance 與 Light
* &amp;lbrack;Shelf&amp;rbrack; 更新了帶有包覆投影與背面剔除功能的筆刷（預設啟用）
* &amp;lbrack;Shelf&amp;rbrack; 更新白噪音，採用像素處理器版本以加快計算速度

**已修正：**

* &amp;lbrack;歡迎畫面&amp;rbrack;教學連結 傳送至舊影片
* &amp;lbrack;Channels&amp;rbrack; 即使說「no」以填補 AO 圖層，仍會建立該圖層
* &amp;lbrack;Channels&amp;rbrack; UserX 頻道名稱不會在介面中傳播
* &amp;lbrack;Viewport&amp;rbrack; 遮罩條目在單獨通道清單中為空
* &amp;lbrack;Share&amp;rbrack; 從 SP 匯出 alpha 檔到 Share，會產生無法讀取的 .image 檔案
* &amp;lbrack;License&amp;rbrack; 修正非 ASCII 字元使用者名稱啟用問題
* &amp;lbrack;著色器&amp;rbrack;選取顏色時，顏色參數對話框會消失
* &amp;lbrack;Shelf&amp;rbrack; 縮圖在未使用時不會從記憶體卸載
* &amp;lbrack;架式&amp;rbrack;固定漸層濾鏡
* &amp;lbrack;工具&amp;rbrack; 對稱不適用於模板/投影
* &amp;lbrack;工具&amp;rbrack; 建立新筆刷預設時名稱錯誤
* 即使重新匯入網格，保留描邊設定仍會保持停用
* 計算粒子大小較大時的驅動重設（TDR）。

### 1.6.1

*（發布日期：2015年11月9日）*

**已修正：**

* 若可見 2D 視圖，開啟專案時會當機
* 如果目前的架子不存在，建立新的匯出預設時會當機
* &amp;lbrack;工具&amp;rbrack; 材料選擇器圖示可持續顯示
* &amp;lbrack;工具&amp;rbrack; 材質選擇器在同時繪製時隱藏滑鼠游標
* &amp;lbrack;Shelf&amp;rbrack; 每次退出後，都會寫入磁碟上的中繼資料

### 1.6.0

*（發行日期：2015年10月29日）*

**補充：**

* Windows 10 官方支援
* &amp;lbrack;Substance&amp;rbrack;預設摺疊物質參數群組
* &amp;lbrack;Substance&amp;rbrack; 新增框架（提升像素處理器效能）
* &amp;lbrack;Viewport&amp;rbrack; 允許在對稱模式下停用對稱平面顯示。
* &amp;lbrack;Viewport&amp;rbrack; 改善陰影的渲染與效能
* &amp;lbrack;Viewport&amp;rbrack;在繪製時暫停陰影計算
* &amp;lbrack;Viewport&amp;rbrack; 改善線框渲染效能
* &amp;lbrack;引擎&amp;rbrack; 改善 VRAM 記憶體管理以減少其佔用空間
* &amp;lbrack;引擎&amp;rbrack; 提升 AMD GPU 的材質刷新率以提升效能
* &amp;lbrack;引擎&amp;rbrack; 停用 NVIDIA GPU 的執行緒優化設定以提升效能
* &amp;lbrack;Effect&amp;rbrack; 新增標籤以請求「填充」影像輸入
* &amp;lbrack;圖層&amp;rbrack; 提高填色中 UV 偏移/縮放的精度
* &amp;lbrack;Layer&amp;rbrack; 在填滿時將縮放滑桿設為指數
* &amp;lbrack;圖層&amp;rbrack; 允許將材質直接拖放到圖層堆疊中。
* &amp;lbrack;圖層&amp;rbrack; 允許將濾鏡直接拖放到圖層堆疊中
* &amp;lbrack;圖層&amp;rbrack; 調整遮色片筆刷顏色至新建立的遮色片顏色
* &amp;lbrack;Shader&amp;rbrack;公開多個 tex座標
* &amp;lbrack;Shader&amp;rbrack; 公開伽瑪/色調映射函數以允許自訂函數
* &amp;lbrack;Bakers&amp;rbrack; 變更預設位置 Baker 設定以用於 TriPlanar
* &amp;lbrack;工具&amp;rbrack; 將「Geometry Decal」重新命名為「Polygon Fill」
* &amp;amprack;Shelf&amp;rbrack; 更新產生器以支援三平面：MG 金屬邊緣磨損、MG Mask Builder、MG 玻璃纖維、MG Dirt
* &amp;lbrack;Shelf&amp;rbrack; 更新材質並使用新設定並移除未使用材質
* &amp;lbrack;Shelf&amp;brack; 22 全新智慧材料（塑膠、鐵、布料、鋼材等）
* &amp;lbrack;Shelf&amp;rbrack; 更新銳化、模糊與變形濾鏡，加入有填充影像輸入以避免接縫
* &amp;lbrack;Shelf&amp;rbrack; 改善扭曲設定以更方便使用。
* &amp;lbrack;架架&amp;rbrack; 2 全新程序化噪音：3D Perlin 噪音與 3D Worley 噪音

**已修正：**

* &amp;lbrack;引擎&amp;rbrack; 在 Mac 上對獨立顯示卡的 Vram 數量偵測不正確
* &amp;lbrack;引擎&amp;rbrack;視圖視窗中的材質會變暗
* &amp;lbrack;引擎&amp;rbrack; 在多層下方繪製時表現不佳
* &amp;lbrack;引擎&amp;rbrack; 開啟專案時的計算層與快取版本不同
* &amp;lbrack;Substance&amp;rbrack; 在 Mac 上 4K 顯示錯誤結果
* &amp;lbrack;Substance&amp;rbrack;參數順序錯誤
* &amp;lbrack;Shader&amp;rbrack;Toon 與 Pixelated 著色器完全為黑色
* &amp;lbrack;Shader&amp;rbrack; 參數在更改 env-map 後消失
* &amp;lbrack;Shelf&amp;rbrack; 在將 png 檔案放入產生器資料夾時當機
* &amp;lbrack;架式&amp;rbrack;縮圖以低粗糙度產生
* &amp;lbrack;工具&amp;rbrack;在 Windows 筆刷 alpha 中使用點陣圖時當機
* &amp;lbrack;匯出&amp;rbrack; 額外地圖匯出預設現在會匯出 RGB 地圖以用於位置

### 1.5.7

*（發行日期：2015年9月24日）*

**已修正：**

* 當機報告不再有效了

### 1.5.6

*（發行日期：2015年9月21日）*

**補充：**

* &amp;lbrack;Shelf&amp;rbrack; 提升縮圖渲染品質（使用 1K 材質）

**已修正：**

* &amp;lbrack;Share&amp;rbrack;無法使用其他帳戶簽署
* &amp;lbrack;Shelf&amp;rbrack; 縮圖在磁碟上過重
* &amp;lbrack;架子&amp;brack; 智慧材料裝載速度非常慢
* &amp;lbrack;Windows&amp;rbrack; 修正授權服務安裝問題
* &amp;lbrack;通道&amp;rbrack;傳輸映射預設為 G8

### 1.5.5

*（發行日期：2015年9月15日）*

**補充：**

* &amp;lbrack;Shelf&amp;rbrack; 將資產匯出至 Substance Share
* &amp;lbrack;Shelf&amp;rbrack; 新增材質球體預覽
* &amp;lbrack;Shelf&amp;rbrack; 使用環境地圖「Glazed Patio」來產生縮圖
* &amp;lbrack;Shelf&amp;rbrack; 將縮圖大小解析度提高至 512x512 像素
* &amp;lbrack;3D 檢視&amp;rbrack;顯示環境旋轉值
* &amp;lbrack;Windows&amp;rbrack; 簽署應用程式

**已修正：**

* &amp;lbrack;Bakers&amp;rbrack; 同時烘焙地圖時出現錯誤結果
* &amp;lbrack;3D 檢視&amp;rbrack; 當未開啟專案時會顯示環境地圖
* &amp;lbrack;圖層&amp;rbrack; 遮色片產生器無法在圖層內容上運作
* &amp;lbrack;圖層&amp;rbrack; 你可以在隱藏圖層上繪製
* &amp;lbrack;架子&amp;rbrack;Dirt_5與Dirt_6噪音完全相同
* 部分遮罩產生器像素化或品質低劣
* &amp;lbrack;工具&amp;rbrack;某些角度的裝置旋轉不正確。
* &amp;lbrack;工具&amp;rbrack; 通道過多會導致通道按鈕被裁切
* &amp;lbrack;工具&amp;rbrack; 快速遮色片的反轉遮色片捷徑無法使用。
* &amp;lbrack;Export&amp;rbrack; Sketchfab：取消按鈕未正確計算
* &amp;lbrack;授權&amp;rbrack;當授權無法複製時啟用失敗
* 幀率限制器在 UI 上已經不管用了

### 1.5.0

*（發布日期：2015年8月20日）*

**補充：**

* &amp;lbrack;Shader&amp;rbrack; 在 Shader 編譯錯誤訊息中新增行號
* &amp;lbrack;Shelf&amp;rbrack; 改善縮圖預覽品質
* &amp;lbrack;Shelf&amp;rbrack; 自動化智慧材質縮圖生成
* &amp;lbrack;工具&amp;rbrack;控制物質硬度設定的捷徑
* &amp;lbrack;工具&amp;rbrack; 在遮色片上使用灰階小工具作為幾何貼紙
* &amp;lbrack;工具&amp;rbrack;在灰階地圖上繪製時反轉繪色的捷徑
* &amp;lbrack;Viewport&amp;rbrack; 允許顯示線框並變更其顏色
* &amp;lbrack;視窗&amp;rbrack;模糊環境背景
* &amp;lbrack;控制項&amp;rbrack; 為筆刷滑鼠剪輯新增旋轉
* &amp;lbrack;匯出&amp;rbrack; 匯出至 Sketchfab
* &amp;lbrack;匯出&amp;rbrack; 為渲染器建立匯出預設
* &amp;lbrack;匯出&amp;rbrack; 新增轉換後的地圖反射、F0 與 1/IOR
* &amp;lbrack;UI&amp;rbrack; 新增歡迎畫面
* &amp;lbrack;UI&amp;rbrack; 更新預設版面配置
* &amp;lbrack;UI&amp;rbrack; 新增缺少的工具提示並重新命名部分選單項目
* &amp;lbrack;圖層&amp;rbrack; 將目前選取的遮色片匯出為點陣圖
* &amp;lbrack;圖層&amp;rbrack; 在右鍵選單中新增「反轉遮色片」動作

**已修正：**

* &amp;lbrack;Project&amp;rbrack; 如果 FBX 中的網格樞軸不同，匯入時網格會被炸毀
* &amp;lbrack;物質&amp;rbrack; 投影工具所用物質被鎖定於 256\*256
* &amp;lbrack;圖層&amp;rbrack; 使用透明遮色片時當機
* &amp;lbrack;匯出&amp;rbrack; 在非常暗的材質上進行錯誤的伽瑪轉換
* &amp;lbrack;匯出&amp;rbrack; 位置圖只能在匯出預設中作為灰階地圖使用
* &amp;lbrack;工具&amp;rbrack; 幾何貼紙起始顏色在遮色片上使用時為黑色
* &amp;lbrack;工具&amp;rbrack;若 alpha 中沒有硬度，旋轉快捷鍵無法使用。

### 1.4.2

*（發布日期：2015年7月15日）*

**已修正：**

* &amp;lbrack;工具&amp;rbrack; 使用幾何貼紙搭配快速遮罩時當機
* 將專案從 1.4.0 更新到 1.4.1 會佔用全部電腦記憶體
* 舊專案格式匯入錯誤
* 自訂書架解析整個階層結構，並在各處複製資產

### 1.4.1

*（發行日期：2015年6月23日）*

**補充：**

* &amp;lbrack;Viewport&amp;rbrack; 允許將面板並排停靠
* &amp;lbrack;效果&amp;rbrack; 為等級效果新增背景與尺規
* &amp;lbrack;效果&amp;rbrack; 新增一個可疊加其他效果的繪圖效果

**已修正：**

* &amp;lbrack;Shelf&amp;rbrack; 若未開啟專案，縮圖生成將失效
* &amp;lbrack;Shelf&amp;rbrack; 材料預設預覽無法產生
* &amp;lbrack;Shelf&amp;rbrack; 材質預覽會在具有反法線的網格上產生
* &amp;lbrack;Shelf&amp;rbrack; 縮圖總是會重新計算，因為雜湊函數不正確
* &amp;lbrack;Shelf&amp;rbrack; 點擊某個物質材料不會連接其他地圖
* &amp;lbrack;工具&amp;rbrack; 使用材料選擇器取樣的值錯誤
* &amp;lbrack;工具&amp;rbrack; 顏色選擇器 選擇視窗游標顏色
* &amp;lbrack;2D 視圖&amp;rbrack;幀率/效能極低
* &amp;lbrack;Export&amp;rbrack; 在開啟匯出視窗時匯出預設值過於近期時當機。
* &amp;lbrack;匯出&amp;rbrack;高度通道轉為法線貼圖時被轉換到錯誤的空間
* &amp;lbrack;Mac&amp;rbrack; 來自物質效果的 Base Color 會顯示為線性
* &amp;lbrack;Mac&amp;rbrack; 直線小工具在 Retina 上繪製錯誤
* 即使釋放捷徑，直線仍可保持啟用。
* 旋轉環境貼圖後，直線 guizmo 會消失
* 物質的環境遮蔽輸出不會自動接入 AO 通道
* 修正 Windows 上使用者名稱中特殊字元的授權複製問題

### 1.4.0

*（發布日期：2015年6月10日）*

**補充：**

* &amp;lbrack;匯出&amp;rbrack; 在可用輸入地圖清單中新增更多地圖
* &amp;lbrack;Shelf&amp;rbrack; 使用 sbsar 材質作為材質預設
* &amp;lbrack;Shelf&amp;rbrack; 允許使用自訂函式庫路徑
* &amp;lbrack;Shelf&amp;rbrack; 變更最小尺寸
* &amp;lbrack;架&amp;rbrack;新內容：20 種全新智慧材料
* &amp;lbrack;架&amp;rbrack; 新內容：新的程序性物質（織布、網布）
* &amp;lbrack;Shelf&amp;rbrack; 更新的模糊濾鏡
* 使用修飾鍵繪製直線
* 新增環境遮蔽通道並重新調整圖層堆疊中的 AO/Normal 行為
* 從 Substance 使用者資料中定義的影像輸入讀取預設顏色
* 允許從說明選單匯出日誌

**已修正：**

* &amp;lbrack;Baker&amp;rbrack;&amp;lbrack;Mac&amp;rbrack; 從 mesh baker 中與 Normal 連線當機
* &amp;lbrack;Baker&amp;rbrack;若籠子檔案中沒有 UV，則當機
* &amp;lbrack;Baker&amp;rbrack; 以名稱匹配無法與從 zBrush 匯出的 OBJ 相符
* &amp;lbrack;Baker&amp;rbrack; 使用籠子烘焙時，若使用多個材質集且重疊的 UV，烘焙會覆蓋烘焙
* &amp;lbrack;Baker&amp;rbrack; 特定 OBJ 檔案會導致黑色紋理
* &amp;lbrack;Shelf&amp;rbrack;若設定為唯讀，無法讀取資源
* &amp;lbrack;Shelf&amp;rbrack; 若資產檔案已在專案中使用，則會以 Painter 方式寫入。
* &amp;lbrack;架子&amp;rbrack;重新裝載物質也會更新該層
* &amp;lbrack;匯出&amp;rbrack; Tiff 匯出 Photoshop 或遊戲引擎無法正確讀取的 32 位元影像
* &amp;lbrack;匯出&amp;rbrack;預設頻道預設永遠匯出為 RGB
* &amp;lbrack;Material&amp;rbrack; Diffuse channel覆寫 BaseColor mapping with substances
* &amp;lbrack;3D 視圖&amp;rbrack; 特定環境地圖下漫射光線錯誤
* &amp;lbrack;工具&amp;rbrack; 無法將筆刷旋轉至特定角度
* 在輸入文字欄位時，將滑鼠移標顯示視窗會獲得焦點
* 預設值過於近期，導致目前版本的書架當機
* 更換網格後當機
* 在輸入數量不同的情況下重新裝填物質時會當機
* 從 Cinema4D 匯入的 FBX 網格帶有錯誤的材質名稱

### 1.3.5

*（發布日期：2015年5月29日）*

**補充：**

* &amp;lbrack;授權&amp;rbrack;在已有授權檔案時啟用問題
* &amp;lbrack;Mac&amp;rbrack; 載入特定 FBX 檔案時當機
* &amp;lbrack;Mac&amp;rbrack;&amp;lbrack;3D 檢視&amp;rbrack; 整合式 GPU 的錯誤反射
* &amp;lbrack;3D 檢視&amp;rbrack; 快速遮色片字型壞掉
* &amp;lbrack;3D 檢視器&amp;rbrack; 材質選擇器會讓視窗完全變黑
* 開啟 1.3.3 建立的專案後當機
* 使用 Alpha 著色器時，材質預覽為空白
* 特定網格的繪製停止運作
* 使用特定 OBJ 網格時，效能大幅下降
* 使用效果時，使用者通道不會被映射
* 啟動時暫存資料夾不會被清除

**已修正：**

* 專案計算時間改善 載入時間極長
* 將「GPU 疑難排解」視窗調整為更易理解
* &amp;lbrack;圖層&amp;rbrack; 儲存填充圖層的比例鎖定狀態，並預設設為「開啟」
* &amp;lbrack;Bakers&amp;rbrack; 現在以名稱匹配時，會用後綴作為分隔符

### 1.3.4

*（發行日期：2015年4月27日）*

**補充：**

* &amp;lbrack;Mac&amp;rbrack; Mac OS X Yosemite （10.10） 當機
* &amp;lbrack;Mac&amp;rbrack; 無法退出全螢幕模式
* &amp;lbrack;Bakers&amp;rbrack; 以名稱進行烘焙匹配選項無法運作
* &amp;lbrack;Bakers&amp;rbrack; SP 中使用的 Mikk 切線空間在 UE4 上無法運作
* &amp;lbrack;烘焙師&amp;brack; ID 烘焙師無法烘焙材料 ID 顏色
* &amp;lbrack;2D 檢視&amp;rbrack; 使用幾何貼紙工具時不會顯示線框圖
* &amp;lbrack;工具&amp;rbrack; 在材質時，筆刷 alpha 通道會以檢查器顯示，而非透明度
* &amp;lbrack;工具&amp;rbrack;幾何貼花當機
* &amp;lbrack;圖層&amp;rbrack;填充圖層的材料槽預設為摺疊狀態
* &amp;lbrack;匯出&amp;rbrack;匯出時，檔案大小超過貼圖集解析度時會當機
* 鏡面通道在濾鏡中無法被識別。
* 清除 + 儲存無法正確從 spp 壓縮檔中剝除資源
* 不要將低多邊形轉換儲存在高多邊形 assbin 檔案中
* FBX 檔案匯入時材質集過多

**已修正：**

* 效果：預設應該開啟等級夾鉗，以模擬「經典」關卡
* 圖層：在填色動作中變更最小與最大傾斜
* 圖層：儲存與還原堆疊狀態
* 烘焙師：AO Baker 如果沒有指定 HP ，會考慮法線貼圖
* 烘焙師：在烘焙視窗中新增工具提示及額外資訊
* 儲存專案時建立備份檔案

### 1.3.3

*（發行日期：2015年4月1日）*

**補充：**

* 在標題列中新增軟體版本和專案名稱
* 淨化材質集名稱與智慧材質名稱
* 將 Substance 引擎更新至 V5
* &amp;lbrack;Shelf&amp;rbrack; 新增環境地圖：科西嘉海灘、Studio 05、Tornoco 工作室等
* &amp;lbrack;Shelf&amp;rbrack; 更新 MG Mask Builder 並加入新參數
* &amp;lbrack;Shelf&amp;rbrack; 更新與校準舊環境地圖

**已修正：**

* 開啟匯出視窗時當機
* 在未停靠時無法拖放到 UI 小工具裡
* 「檢查更新」無法運作
* &amp;lbrack;圖層&amp;rbrack; 在執行 ALT+點擊時不要選取遮色片
* &amp;lbrack;工具&amp;rbrack;三平面無法與 Normal 通道相容
* &amp;lbrack;3D 檢視&amp;rbrack; 環境地圖的漫射光線不正確
* &amp;lbrack;3D 檢視&amp;rbrack; 曝光計算與 Designer 不同
* &amp;lbrack;3D 檢視&amp;rbrack; 陰影不應在 100% 金屬表面上可見
* &amp;brack;3D 視圖&amp;rbrack;具有鏡像 UV 的網格具有翻轉切線/二項式
* &amp;lbrack;3D 檢視&amp;rbrack; 陰影會在某些網格上產生錯誤結果
* &amp;lbrack;Bakers&amp;rbrack; 移除由 assbin 檔案建立的「.alg_meta」資料夾
* &amp;lbrack;Bakers&amp;rbrack;若 Painter 同時重新計算 TextureSet 烘焙時會當機
* &amp;lbrack;Mac&amp;rbrack; 啟動應用程式時的白色方塊介面故障

### 1.3.2

*（發布日期：2015年3月6日）*

**已修正：**

* &amp;lbrack;3D 檢視&amp;rbrack;無法重新載入隨專案儲存的環境地圖

### 1.3.1

*（發行日期：2015年3月5日）*

**補充：**

* &amp;lbrack;Bakers&amp;rbrack; 新增快取版本的高多邊形網格以加速計算
* &amp;lbrack;Bakers&amp;rbrack; 若未載入高多邊形網格，請新增警告圖示
* &amp;lbrack;Bakers&amp;rbrack;如果未載入高多邊形網格，請改用專案網格

**已修正：**

* &amp;lbrack;Bakers&amp;rbrack; 編輯滑桿數值時按下「Enter」關閉視窗
* &amp;lbrack;Bakers&amp;rbrack; 啟用/停用 Baker 也會觸發該按鈕
* &amp;lbrack;Bakers&amp;rbrack; 如果使用「全部/無」按鈕，無法烘焙
* &amp;lbrack;Bakers&amp;rbrack; 烘焙按鈕的排序順序不正確
* &amp;brack;Bakers&amp;rbrack; 核取方塊會被忽略，所有烘焙師都會被處理
* &amp;lbrack;Bakers&amp;rbrack; 修正進度條進度

### 1.3.0

*（發布日期：2015年3月4日）*

**補充：**

* &amp;lbrack;Bakers&amp;rbrack;&amp;lbrack;3D 視圖&amp;rbrack; 若未找到切線/雙法則，則使用 Mikkt 切線空間計算
* &amp;lbrack;Bakers&amp;rbrack; 新增烘焙器：Normal、ID、Occlusion、Curvature、Thickness、Position
* &amp;lbrack;效果&amp;rbrack;效果堆疊現在會反轉，並從上到下顯示（就像圖層一樣）
* &amp;lbrack;效果&amp;rbrack; 在效果堆疊上新增圖示
* &amp;lbrack;效果&amp;rbrack; 在效果堆疊中加入填色動作之間的混合模式
* &amp;lbrack;效果&amp;rbrack; 重新命名效果（substance effect = filter，等等）
* 在存檔過程中新增「鎖定」檔案
* &amp;lbrack;效果&amp;rbrack; 在效果堆疊中新增填滿動作
* 新增資源：智慧材質
* &amp;lbrack;圖層&amp;rbrack; 允許重新排序圖層效果
* &amp;lbrack;工具&amp;rbrack; 新增三平面投影
* &amp;lbrack;3D 檢視&amp;rbrack; 新增陰影支援
* &amp;lbrack;3D View&amp;rbrack; 可將所需的 OpenGL 狀態設定為自訂著色器
* &amp;lbrack;3D 檢視&amp;rbrack; 透過新著色器支援 alpha
* &amp;lbrack;3D 檢視&amp;rbrack; 著色器現在已版本化並完整儲存到專案中
* &amp;lbrack;3D 檢視&amp;rbrack;如果著色器不再編譯，會提醒使用者

**已修正：**

* &amp;lbrack;圖層&amp;rbrack; 修正摺疊資料夾下方的掉落問題
* &amp;lbrack;Shelf&amp;rbrack; 修正迷你書架內容篩選問題
* &amp;lbrack;Shelf&amp;rbrack; 重新命名類別並重新整理分頁

### 1.2.1

*（發布日期：2015年2月12日）*

**補充：**

* \*.spp 檔案現在可以在檔案總管中雙擊開啟
* &amp;lbrack;匯出&amp;rbrack;新增匯出預設的「$project」標籤
* &amp;lbrack;匯出&amp;rbrack; 在每個材質集下方新增地圖清單（含命名法）
* &amp;lbrack;匯出&amp;rbrack; 新增按鈕 全部/無以選取紋理集
* &amp;lbrack;匯出&amp;rbrack;空地圖在匯出時會被丟棄

**已修正：**

* &amp;lbrack;匯出&amp;rbrack; Unity5預設包含反轉映射
* &amp;lbrack;匯出&amp;rbrack;在預設名稱中加入斜線會造成資料夾損壞
* &amp;lbrack;匯出&amp;rbrack;以 32 位元格式匯出的高度通道夾持錯誤
* &amp;lbrack;匯出&amp;rbrack;材質組合清單不像專案中那樣排序
* &amp;lbrack;工具&amp;rbrack; 背面剔除功能不再有效
* 路徑中有特殊字元時，儲存功能無法運作

### 1.2.0

*（發布日期：2015年1月28日）*

**補充：**

* 新增法線通道，允許繪製法線貼圖資料並合併結果
* &amp;lbrack;匯出&amp;rbrack;新增匯出視窗，可建立自訂包裝及設定自訂名稱
* 專案檔案格式現在由資料夾改為單一檔案
* &amp;lbrack;Export&amp;rbrack; 支援不同的 Normal 格式（DirectX、OpenGL）
* &amp;lbrack;匯出&amp;rbrack; 在匯出時建立臨時「鎖定」檔案
* &amp;lbrack;圖層&amp;rbrack;Shift+滑鼠左鍵點擊可用來切換遮色片
* &amp;lbrack;參數&amp;rbrack; 在影像輸入底部顯示色彩空間
* &amp;lbrack;Shelf&amp;rbrack; 效果「MG Mask Builder」現在新增設定
* ›3D 視圖→環境遮蔽貼圖現在遮蔽的是漫反射的貢獻，而非鏡面

**已修正：**

* 投影材質/模板預覽在視窗中無法正確顯示
* &amp;lbrack;3D 檢視&amp;rbrack;使用「S」（模板）快速鍵時，捷徑工具提示未顯示
* &amp;lbrack;Shelf&amp;rbrack; 效果「MatFx Skin Scale」現在在低解析度下表現更佳
* &amp;lbrack;匯出&amp;rbrack;在指定較大文件尺寸時，匯出的材質僅會被放大

### 1.1.2

*（發布日期：2015年1月15日）*

**補充：**

* 新增：填色圖層中的「平移」、「旋轉與縮放」設定
* 筆刷與填充圖層的強化濾鏡
* 試用版現在功能齊全（可匯出），但時間有限。

**已修正：**

* 無法以極低精度匯入 OBJ 網格
* 在 Windows 7 和 8 上啟用授權時的問題
* 專案「另存新檔」期間當機
* 刪除材質集最後一個通道時當機
* 在特定情境中刪除圖層時會當機

### 1.1.1

*（發行日期：2014年12月25日）*

**補充：**

* &amp;lbrack;圖層&amp;rbrack; 開啟專案/切換材質集時選取最上方的圖層
* 透過全新壓縮演算法提升「儲存」與「另存新檔」速度
* 開啟對 Painter 來說太近期的專案時顯示 en 錯誤

**已修正：**

* &amp;lbrack;工具&amp;rbrack; 幾何貼紙會導致記憶體損壞
* &amp;lbrack;畫筆&amp;rbrack;無法手動輸入筆刷大小低於 1 的浮點值
* &amp;lbrack;圖層&amp;rbrack;建立色彩選取效果不會將其加入圖層堆疊中
* &amp;lbrack;Layer&amp;rbrack;將滑鼠移到圖層上方，Painter 會讓 Painter 在工作列中滑動
* &amp;lbrack;Layer&amp;rbrack; 將點陣圖加入遮罩可能會導致當機
* 單人模式中帶有高度通道的圖形介面不正確
* 「儲存專案」可能會失敗並導致專案損壞
* 載入另一個過時著色器的專案後開啟專案時當機

### 1.1.0

*（發布日期：2014年12月16日）*

**補充：**

* &amp;lbrack;效果&amp;rbrack; 全新材質 ID 遮罩建立器
* 筆刷裝置新增白黑相間點線
* 新增角度跟隨參數
* 新的背面剔除參數
* 新增懶惰滑鼠參數
* &amp;lbrack;圖層&amp;rbrack;支援多重選取與管理
* &amp;lbrack;圖層&amp;rbrack; 從一個材質組複製並貼上到另一個
* &amp;lbrack;匯出&amp;rbrack; Adobe Photoshop 的 PSD 格式
* &amp;lbrack;架子&amp;rbrack;新工具：毛皮、金屬縫線與拉鍊
* &amp;lbrack;書架&amp;brack;新刷子：模具、鉛筆、銳線與針法
* &amp;lbrack;Shelf&amp;rbrack; 新 alpha 版本：高斯噪音、銳線、模具、筆、濺水、針法、拉鍊
* 僅更新部分材質，提升了上色效能

**已修正：**

* &amp;lbrack;架上&amp;rbrack;無法將具有相同標籤的圖表載入物質
* &amp;lbrack;圖層&amp;rbrack; 透過混合模式無法與遮色片一起使用
* &amp;lbrack;Stencil&amp;rbrack; 在 2D 檢視中縮放失效
* Mac OS Yosemite 的問題與當機

### 1.0.2

*（發行日期：2014年11月9日）*

**補充：**

* 在物質預覽中提升表現
* 更新文件時，筆觸預覽功能提升效能
* 在非工作區域降低更新率的情況下，Viewport 效能有所提升
* &amp;lbrack;Post Effects&amp;rbrack; 改良的設定管理介面
* &amp;lbrack;Post Effects&amp;rbrack; 重設為預設值
* 在右鍵選單中的實體效果與圖層操作
* 支持物質中預先乘法的輸入/輸出

**已修正：**

* &amp;lbrack;3D 檢視&amp;rbrack; 自訂著色器參數之間會被隔開一個大空間
* &amp;lbrack;匯出&amp;rbrack;缺少 Unity 4 預設的 sRGB 轉換
* 載入 fbx 網格時可能當機
* 載入簡單 obj 網格時有時會當機
* 載入時計算條會保持阻塞至 100%
* 重新裝填物質會讓它歸入所有類別
* DirectX/OpenGL 交換器故障

### 1.0.1

*（發行日期：2014年10月27日）*

**補充：**

* &amp;lbrack;工具&amp;rbrack;改良材料參數使用率
* 在說明選單中新增 uservoice 網站的捷徑
* 引擎性能與多項改進

**已修正：**

* 參數值限制為粒子的兩位小數
* 從快取載入的 Substance 不會在介面中顯示為過時
* 從網路 URL 載入網狀網路時當機
* Painter 現在被識別為已簽署於 Mac OS X 上

### 1.0.0

*（發行日期：2014年10月15日）*

**補充：**

* 自訂著色器支援
* 支援 4k 解析度
* 角色專案範例
* 顯示進度條以應付長時間計算
* &amp;lbrack;匯出&amp;rbrack; 在擴散後處理前新增膨脹通道
* SP 中用於簡單操作的命令列參數
* 新材質與效果
* 工具預覽（分離的即時材質預覽與筆觸測試區域）
* 在 Painter 啟動時不要建立預設文件
* &amp;lbrack;工具&amp;rbrack; 新增手動編輯灰階值的功能
* 模板的多項改進（吸附、重置）
* 粒子現在是繪畫筆刷、橡皮擦和投影工具的子工具
* &amp;lbrack;3D 檢視→在視窗渲染中使用烘焙的 AO
* 將模板控制項在 2D 與 3D 視圖間分割
* 在函式庫中微調拇指大小
* 搜尋欄位是針對每個視窗所專屬的
* UI 調整

**已修正：**

* &amp;lbrack;Susbtance&amp;rbrack; Switch 無法運作
* &amp;lbrack;色彩對話框&amp;rbrack;色相漸層未重新整理
* 如果檔名相同，就無法更新網格
* 當工具太小時，在檢視中無法顯示
* Retina 顯示器上的貼花工具無法正常運作
* &amp;lbrack;Substance&amp;rbrack; Int1 會以 float1 顯示
* &amp;lbrack;Substance&amp;rbrack; 基色輸入/輸出無法辨識
* &amp;lbrack;Substance&amp;rbrack; 濾波器無法重新載入
* &amp;lbrack;工具&amp;rbrack;灰階小工具總是摺疊

## Beta

### 0.12.1-beta

*（發布日期：2014年9月18日）*

**補充：**

* Unity 5 匯出預設

**已修正：**

* PBR Shader 渲染品質應該會大幅提升
* 焦點功能失效，且模型預設被裁切

### 0.12.0-beta

*（發行日期：2014年9月17日）*

**補充：**

* 吸管工具
* 在網格重新匯入時新增「保留描邊位置」選項，以備邊界框變更時使用。
* Cymourai 預設網格的法線貼圖
* 改善工具檢視介面（色彩尚未完成）
* 將選單「說明->設定」移至「編輯->設定」
* 將匯出路徑儲存在「匯出所有頻道」視窗中
* 新增層級圖形介面，並支援直方圖顯示
* 更佳的資產管理（拖放、重新載入資源、刪除未使用的資源）
* 從「漫反射」切換到「底色」
* 滑桿、編輯調整——除了逗號外，允許點數
* 填充圖層：提高最大平鋪值
* 預設環境地圖

**已修正：**

* 極端角度下出現不良反射瑕疵
* 破損的鏡片/光澤輸出
* Painter 的「關於」視窗中的連結無法使用
* OSX Yosemite 當機
* 網格是用三角測量方式儲存的
* 工具視窗的色彩捷徑是將訊號傳送到發射器，而非灰階
* 從圖層切換到遮色片時，顏色選擇器會保持開啟
* 無法從填色圖層儲存材質
* 啟用書架三個區域的調整大小

### 0.11.0-beta

*（發行日期：2014年9月4日）*

**補充：**

* 在 3D 與 2D 視圖之間新增分割器
* 在 2D/3D 視圖中使用漸層背景
* 層級直方圖介面
* 合併書架與資料庫
* 建立或更新預設時不需要儲存動作
* 透過拖放匯入貨架中的資產

**已修正：**

* 按鈕名稱會顯示在主工具列上方

### 0.10.2-beta

*（發行日期：2014年8月28日）*

**已修正：**

* 匯出所有通道會產生錯誤結果

### 0.10.1-beta

*（發布日期：2014年8月26日）*

**已修正：**

* 著色器呈現黑色且粗糙度低的結果
* GPU 檢查：處理「Quadro」卡，偵測所有裝置並相應調整使用者訊息
* 大多數物質材料在 Beta 9 中上限為 256
* 匯出為點陣圖時高度會被壓縮
* 筆刷預覽與 Mac 上的投影疊加不同
* 使用 Geometry 工具建立遮罩時，視窗中不會顯示
* Quick mask 壞了
* 修正舊款 Mac Pro 的混合問題

### 0.10.0-beta

*（發布日期：2014年8月7日）*

**補充：**

* 模板遮罩

**已修正：**

* 支援 Quadro 卡
* 著色器呈現黑色且粗糙度低的結果
* 物質材料上限為 256
* 法線貼圖匯出會刪除綠色通道

### 0.9.0-beta

*（發布日期：2014年7月17日）*

**補充：**

* Yebis 2 後製
* 新專案精靈允許您匯入輸入地圖（AO、曲率等）。
* 自動插入輸入映射（AO、曲率等） 至物質效應
* 對套用於填色圖層的材質進行縮放控制

### 0.8.2-beta

*（發布日期：2014年7月11日）*

**已修正：**

* 色相滑桿預設為白色
* 若材質名稱包含特殊字元，專案會重設
* 單一材質物件的材質名稱變更不應使專案失效。
* 儲存專案後重新開啟 UV 會出問題

### 0.8.1-beta

*（發布日期：2014年7月4日）*

**已修正：**

* 多重 GPU 當機
* 匯出頻道時當機

### 0.8.0-beta

*（發布日期：2014年6月28日）*

**補充：**

* 多材質 - 您現在可以在同一份文件中同時在多種材質上繪製
* 對稱繪畫
* 所有混合模式現已開放

**已修正：**

* 多重 GPU 當機
* 若材質名稱包含特殊字元，專案會重設
* 儲存專案後 UV 會亂七八糟，重新開啟時會有多個 UV

### 0.7.0-beta

*（發行日期：2014年6月18日）*

**補充：**

* 圖層效果
* 新材質模板材料
* 透明遮罩
* 允許複製/貼上圖層/遮色片
* Allwo 到 Duplicate 圖層
* 編輯圖層遮色片時更換工具
* 物質現在由 GPU 驅動

**已修正：**

* 高度圖繪製不會繪製負值。
* Material Picker 的顯示不應考慮取樣的法線貼圖
* 粒子決定論被打破
* 二維視圖中的模板矩陣
* obj 檔案中的 ngons
* 各種墜機事件

### 0.6.0-beta

*（發行日期：2014年6月4日）*

**補充：**

* 新增匯出選項，可從粗糙度與金屬通道合成中匯出鏡面貼圖

**已修正：**

* Windows Vista 相容性
* 高度貼圖不會繪製負值

### 0.5.0-beta

*（發布日期：2014年5月7日）*

**補充：**

* 3D/2D 視圖切換器
* UV 區塊選取工具
* 在遮色片上繪製時，工具會自動更換。
* 物質的解決取決於文件的

**已修正：**

* 發射時墜毀
* ASCII 網格當機
* 2D 視圖中的固定模板矩陣
* 與橡皮擦撞車

### 0.4.0-beta

*（發布日期：2014年4月17日）*

**補充：**

* 無縫 2D 視圖
* 點陣圖層遮色片
* 環境暴露控制
* 填色圖層現在會使用工具視窗來設定其屬性
* 材質可以套用到填色圖層
* 在模板庫中新增更多模板
* 粒子預設值已更新以加快計算速度
* 針對較低品質設定的 PBR 著色器優化與品質改善

**已修正：**

* 圖層縮圖會連結到目前選取的通道
* 經常當機

### 0.3.0-beta

*（發布日期：2014年4月4日）*

**補充：**

* 允許在高度地圖繪製時的顏色選擇器設定負值
* 顯示所選材質/顏色的預覽
* 在工具列中為工具新增捷徑（1,2,3,4）
* 在專案中全域切換標準格式（OpenGL vs DirectX）
* 新專案精靈
* 間距滑桿不再夾緊
* 更新的滑桿樣式
* 讓色彩選擇器非模態
* 選取材料到資料庫時，會相應地設定工具類型

**已修正：**

* 修正：匯入網格路徑未被保留
* 修正：材質生成錯誤
* 修正：啟動時當機

### 0.2.0-beta

*（發行日期：2014年3月17日）*

**補充：**

* 材質吸管（P 快速鍵）
* 3D 工具預覽下方的縮圖
* 獨立版本的授權制度
* &amp;lbrack; 與 &amp;rbrack; 筆刷大小的快捷鍵
* 匯出地圖上的內距
* 更新工具視窗樣式
* 更新的滑桿樣式
* 更新的預設 HDR 環境

**已修正：**

* 模板：在 3D 檢視中變更流程值會停止於 52
* 在行程中加入 0 壓力鍵時，引擎出現無限迴圈問題已修正
* 工具：角度抖動無法回傳超過 +/- 90% 的數值
* 選取圖層遮色片時 3D 檢視圖顯示的變化
* 反向縮放

### 0.1.0-beta

*（發布日期：2014年3月2日）*

**補充：**

* 全新圖書館管理
* 新增筆刷與粒子內容
* 3D 筆刷預覽
* 更新工具視窗樣式
* 更新的滑桿樣式
* 更新快取效能

**已修正：**

* 相機控制
* 筆刷旋轉