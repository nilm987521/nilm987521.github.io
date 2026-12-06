---
title: 理解目錄結構
description: 了解哪些少量檔案分別負責設定、內容與部署。
book_kind: chapter
book_number: 2
weight: 20
---

這個範本把每項職責放在一個明顯的位置。

## 目錄一覽 {#map}

```text
hugo.yaml          網站身分、語言與選用整合
data/home/         每種語言一份精簡首頁資料
content/blog/      文章、設計記錄與版本發布
content/docs/      經典四部曲文件樹
content/book/      這份連續教學
.github/workflows/ GitHub Pages 與 Cloudflare Pages 部署
```

## 導覽跟隨內容 {#navigation}

每個欄目首頁 front matter 中的 `menus.main` 會建立頂部導覽及其下拉選單。Docs 與 Book 底下的目錄樹則建立各自的側欄。

## 譯文放在一起 {#translations}

英文使用 `.md`，中文與法語對照頁分別使用 `.zh.md` 與 `.fr.md`。把它們並排存放，並使用一致的明確標題 ID。
