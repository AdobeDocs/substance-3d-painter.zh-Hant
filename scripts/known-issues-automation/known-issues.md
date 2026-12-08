---
helpx_url: "https://helpx.adobe.com/tw/substance-3d-painter/release-notes/know-issues.html"
breadcrumb-title: ""
description: 檢視 Substance 3D Painter 已知問題，以掌握最新版本的現有限制與解決方法。
helpx_creative_field: ""
helpx_description: Substance 3D Painter
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 已知問題
user-guide-description: ""
user-guide-title: ""
source-git-commit: b3f1628354631ca5297217cac7895b242f8b9392
workflow-type: tm+mt
source-wordcount: '1010'
ht-degree: 0%
---

# 已知問題

本頁列出 Substance 3D Painter v12.2.0 中所有活躍的已知問題：

* `[Baking]` 簡單方塊上的錯誤 AO
* `[Baking]` 以名字匹配後綴的詮釋是錯誤的
* `[Baking]` 重新進口後不會出現紫外線接縫
* `[Baking]` 帶有某些設定的網格狀偽影
* `[Baking]` 在單一 UV 島上繪製時出現籠狀幾何孔洞
* `[Baking]` 從「繪圖籠」模式切換到「自動」模式時，籠子會消失

* `[Engine]` 如果 Texture Set 沒有圖塊 1001，使用智慧材質時發生錯誤
* `[Engine]` 使用複製工具在正常通道中繪製時，顏色偏移錯誤
* `[Engine]` 幾何遮色片在 UV 邊界顯示帶有實例化圖層的偽影
* `[Engine]` 重新計算特定層疊時遺失的 GPU 裝置
* `[Engine]` 使用錨點自訂濾鏡時使用者通道的色彩問題

* `[Substance]` 資源中多次拼寫錯誤
* `[Substance]` 空白會破壞可見性條件
* `[Substance]` 某些材質的預設載入時間太長
* `[Substance]` 無法匯入混合用途的資源

* `[Color Management]` 與未用於遮罩的產生器不相容綁定
* `[Color Management]` 濾波器輸出未被妥善考量
* `[Color Management]` 在 Linux 上使用 ACE 進行 HDR 色彩空間轉換會產生壓縮色彩

* `[Mac]`&#x200B;`[OpenPBR]`視口中具有特定次表面半徑縮放值的貼圖瑕疵
* `[Mac]`&#x200B;`[Baking]`烘焙模式視窗搭配籠子繪製時的效能問題
* `[Mac]` 顯示設定中紋理過濾產生的 Mipmap 偏移不會產生任何影響

* `[Shelf]` 如果放在具有特定名稱的資料夾中，資源會被錯誤使用。
* `[Shelf]`&#x200B;`[Substance]`使用者資料未被納入架架縮圖生成

* `[Shader]` 「camera_vp_matrix_inverse」參數未被識別
* `[Shader]` user0 通道在特定著色器下永遠無法被讀取為 sRGB

* `[Scripting]`&#x200B;`[Javascript]` 在匯出函式中指定抖動參數時出現「Disbaled」字樣
* `[Scripting]`&#x200B;`[Python]` substance_painter.project 模組中的各種錯字

* `[Export]` GLTF 匯出時尺寸錯誤
* `[Export]` 從專案匯出的 Sbsar 使用 OpenPBR 最終包含 ASM 使用情況

* `[Path]` 高度混合多條路徑可能導致瑕疵
* `[Path]` 藍方格選擇的可行性問題

* `[Single Channel View]` 在 Painter 版本更新後，以基本色彩檢視儲存的專案看起來更暗
* `[Single Channel View]` 在 Painter 版本更新後，以基本色彩檢視儲存的專案看起來更暗

* `[Viewport]` 烘焙模式視窗底部的游標延遲
* `[Viewport]` 將多邊形填色選取從一個視窗拖曳到另一個視窗，可能會導致視窗延遲

* `[Python]` 部分已棄用函式會發出警告，但未說明其身份
* `[Python]`&#x200B;`[Documentation]` OpenPBR11 類別中列出的頻道名稱錯誤

* `[gltf]` 無法開啟透過 Babylon Exporter 匯出的檔案
* `[Displacement]` 上色時出現故障
* `[Polygon Fill Tool]` 對稱性選擇錯誤
* `[2D view]` 繪畫時筆觸有時不會出現
* `[Console]` 無法寫入與捷徑相關的符號
* `[LOG]` 匯出失敗時出現錯誤訊息
* `[3D View]` 模板對複製物件無法使用
* `[Resource updater]` 書架中同名的不同資源會被當作一個資源讀取
* `[Sample]` 預覽範例中的相機損壞
* `[Instancing]`&#x200B;`[Projection]`在平面專案中選取一個實例時，會在另一個貼圖集上選取另一個平面專案
* `[Slider]` 當游標離開視窗時，數值輸入會被取消選取
* `[Anchor point]` 複製貼上遮罩內容時的參照損壞
* `[Mesh export]` 不要考慮新的材質集名稱
* `[Anchor Points]` 在產生器中使用時顏色錯誤
* `[Bakers]` ID Map 烘焙器不考慮 3ds Max 2021 實體材質
* `[UV Tiles]` 在與特定網格重疊的 UV 空間上沒有錯誤訊息
* `[GLTF]`&#x200B;`[Crash]`建立壓縮 gltf 檔案的專案會導致當機
* `[UV Tile sequence]` 位置圖匯入不正確
* `[UVTiles]` UV Tile 遮色片不會重新整理高度組合遮色片
* `[Import]` 無法匯入具有「nan」值的 obj 檔案
* `[Texture Set]` 名稱可以為空
* `[Layer stack]` 複製到遮罩後切換到材質模式
* `[UI]` 筆刷製作器設定中的錯字
* `[Texture Set Settings]` 重新命名後出現錯誤的著色器實例名稱
* `[Blending]` 色彩與飽和度混合模式也會改變亮度
* `[Librairies]` 已儲存搜尋的寬度，以及依未被儲存視窗變更時路徑篩選
* `[Geometry mask]` 重新匯入網格與實例圖層時的問題
* `[Color management]` 當圖塊 1001 遺失時找不到色彩空間
* `[Export mesh]` 位移未匯出特定 UV 圖塊時
* `[RedHat]` 色彩選擇器問題
* `[Regression]`&#x200B;`[UI]`在 HD 螢幕上，右鍵選單太小
* `[Resources]` 匯入的網格地圖會被自動更新忽略
* `[User Channels]` 色彩混合空間預覽錯誤
* `[Mask]` 切換到烘焙模式後，幾何選取功能仍然有效
* `[Sonoma]` 圖示不會出現在選單中
* `[USD]` 有些情況下是錯誤的 USDA 分配
* `[Polygon Fill]` 變更基色的色彩空間不會更新色彩選擇器
* `[UV Padding]` 匯出時將貼圖從 4k 放大到 8k 時出現的雜訊
* `[FBX]` 比例問題
* `[Texture set list]` UV 磚塊可以與紋理集同時選取
* `[Paint Properties]` 在繪圖屬性視窗中按右鍵無法開啟預設的快顯選單
* `[Project]` 即使專案未被修改，關閉時仍會出現儲存彈出視窗
* `[Library]` Painter 有時會卡在生成環境地圖的縮圖上
* `[Windows]`&#x200B;`[Nvidia]`產生畫筆與材質預覽可產生 TDR
* `[Mesh import]` 無法辨識錯誤的雙切線
* 非方形資源在刷槽中使用時會被拉伸
* 未能解碼內容
* 不完美疊加的 UV 可能會產生瑕疵
* 有些 FBX 的網格法線無效
* 變更受某層級影響的頻道時，檢視不會更新
* 只有一個材質集的專案會在「基礎色彩」單機模式下重新開啟
* 材質/繪製屬性中通道按鈕的介面可能會壞掉
* 屬性中通道的順序可能會被打亂
* 以 L16F 和 RBG16F 製作的筆劃可能會顯示瑕疵
* 還原按鈕的行為不會與相機設定中的鎖匙互動
* Photoshop 匯出會忽略幾何遮色片選取
* 模糊斜率與變形濾鏡取決於材質集解析度
* 沒有名稱的地圖會在匯出資料夾之外建立
* 更改筆刷預設時，模板不會更新
* PSD 檔案透明度問題
* 從情境工具列修改的筆刷參數不會出現在歷史紀錄中
* 若本次工作階段已刪除並重新建立匯出預設，則無法重新命名或刪除該預設
* 在某些情況下，投影工具預覽無法使用通道映射
* 在重度專案中將材質集解析度從 2k 升頻到 4k，會導致通道資訊遺失

## 穩定性

* `[Crash]` 在建立專案失敗後點擊貼圖集清單會導致當機
* `[Crash]` 同一專案開啟兩次時發生嚴重錯誤當機
* `[Crash]` 當網格載入失敗時，選擇「匯出網格」
* `[Crash]` 嘗試開啟舊專案後點選「開始繪畫」
* `[Crash]` 在功能區中建立非常長的文字可能會當機
* `[Crash]` 裝置在烘焙過程中遺失後返回繪製模式
* `[Crash]` 取消地圖匯出後退出 Painter
* `[Crash]` 匯出帶有相機名稱特殊符號的網格可能會導致當機
* `[Crash]` 複製內容後重新匯入網格
