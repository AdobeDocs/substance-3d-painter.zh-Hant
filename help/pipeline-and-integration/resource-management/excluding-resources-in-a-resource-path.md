---
breadcrumb-title: ""
description: 了解如何在 Substance 3D Painter 中將特定資源排除於資源路徑之外，以改善書架組織。
title: 排除資源路徑中的資源
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6b6d52207ca1d043aaa1b2b14145b6b49d4c1942
workflow-type: tm+mt
source-wordcount: '451'
ht-degree: 0%
---

# 排除資源路徑中的資源

本頁說明如何設定忽略檔案，以指定在資產[&#128279;](../../interface/assets/assets.md)視窗爬取過程中將忽略的資源與資料夾。它能避免不想要的資源被顯示。

>[!NOTE]
>
> 此功能自 7.2.3 版本起提供。

## 建立忽略檔案

導覽至您想要隱藏資源的資源資料夾位置。 接著建立一個名為下列的檔案：

```
.ignore_assets_pt
```


>[!NOTE]
>
> 請注意，檔名必須以點開頭。

創建後應該會長這樣：

![](../../assets/ignore-file-location.png)

## 範例

以下檔案內容將丟棄除預設文件庫資料夾以外的任何資源與資料夾：

```
## exclude all

* 

 

## re-include library directories

!alphas 

!colorluts 

!effects 

!emitters 

!environments 

!export-presets 

!generators 

!materials 

!presets 

!procedurals 

!receivers 

!shaders 

!smart-masks 

!smart-materials 

!templates 

!textures
```


## 規則與指引

下表顯示適用於忽略檔案的一般規則。

>[!NOTE]
>
> ignore 檔案的模式匹配是區分大小寫的，與作業系統行為無關。

| 統治 | 說明 | 範例 |
| --- | --- | --- |
| **空白行** | 空行且與任何項目不符。 可用作可讀性分隔符。 |  |
| **目錄分隔符** | 斜線用作目錄分隔符。 分隔符可能出現在搜尋模式的開始、中間或結束處。如果在模式的開頭或中間（或兩者）有分隔符，則該模式相對於忽略檔案本身的目錄層級而言。 否則，該模式也可能在忽略檔案層級以下的任何層級匹配。 如果模式結尾有分隔符號，則會忽略它，但模式仍會匹配檔案和目錄。 | `folder/filename.extension   folder/sub-folder` |
| **留言區** | 以數字符號（或雜湊值）開頭的一行作為註解。 | `# This is a comment` |
| **星號** | 星號對應除前斬以外的任何動作。 | `# Match anything starting with Alpha   alpha*   # Match any file with given extension   *.jpg` |
| **角色範圍** | 可指定括號內的字元範圍，以匹配資料夾與檔名。<ul data-preserve-html="true"> <li data-preserve-html="true"><b>[abc]</b>：在指定清單中匹配一個角色</li> <li data-preserve-html="true"><b>[a-c]</b>：匹配指定範圍內的一個字元</li> <li data-preserve-html="true"><b>[！abc]</b>：匹配一個不在指定清單中的角色</li> <li data-preserve-html="true"><b>[！a-c]</b>：匹配一個不在指定範圍內的字元</li> </ul>範圍與清單也可以是數字，格式為 <b>[0-9]。</b> | `# Exclude any UDIM image in PNG   *_[0-9][0-9][0-9][0-9].png` |
| **逃脫角色** | 標示那些原本會被忽略或用作規則的字元。 | `# This is a comment   [#]This/Is/A/Path` |
| **尾部空格** | 尾隨空格會被忽略，除非它們被跳脫。 | `# Match a subfolder with trailing space   folder/subfolder[ ]` |
| **感嘆號前綴** | 在模式前加上驚嘆號可以抵消它。任何先前模式排除的匹配檔案都會再次被包含。 如果檔案的父目錄被排除，則無法重新包含該檔案。 爬行不會列出已排除的目錄，以降低效能，因此包含檔案上的任何模式都不會生效，不論它們被定義在哪裡。 | `# Re-include specific file   !my_file_name.png` |
