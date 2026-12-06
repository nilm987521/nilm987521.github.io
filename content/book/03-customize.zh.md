---
title: 把範本變成你的網站
description: 取代身分與範例內容，不需要重新建置主題。
book_kind: chapter
book_number: 3
weight: 30
---

大多數專案只需要修改內容，以及兩個設定值。

## 只修改一次身分 {#identity}

在 `hugo.yaml` 頂部取代 `Project Name` 與 `https://example.org/`。YAML 標題錨點會把名稱帶入三種語言。

只有在已有正式專案圖形時，才取代 `assets/icons/logo.svg` 與 `static/favicon.svg`。

## 取代首頁 {#home}

編輯 `data/home/en.yaml`、`zh.yaml` 與 `fr.yaml`。`sections` 清單控制順序，下面的同名資料區塊提供文案。

## 取代範例內容 {#content}

保留目錄結構，然後改寫或刪除範例葉節點頁面。要修改頂部欄目名稱，請編輯對應語言的 `_index` 檔案。

## 有意識地啟用整合 {#integrations}

`hugo.yaml` 中整齊地註解了儲存庫連結、Giscus、Google Analytics、顏色、字型、分享與回饋範例。只有當設定完整且你準備好維運它時，才取消註解。
