---
title: 預覽網站
description: 用三條指令複製儲存庫並開啟本機首頁。
book_kind: chapter
book_number: 1
weight: 10
---

OINK Starter 是一個 Hugo Module 網站。Git 下載原始碼，Go 解析鎖定版本的主題，Hugo 負責完成全部建置。

## 前置條件 {#prerequisites}

安裝 Git、Go 1.27.4 或更新版本，以及 Hugo 0.169.0 或更新版本（不限 edition，不需要 Sass 編譯器）。

## 三條指令 {#three-commands}

```bash
git clone https://github.com/pgsty/oink-starter.git
cd oink-starter
hugo server
```

開啟 <http://localhost:1313/>。中文位於 `/zh/`，法語位於 `/fr/`。

## 確認即時預覽 {#first-proof}

修改 `data/home/en.yaml` 中的一句話，並確認瀏覽器自動重新整理。現在你已經有一個可以運作的編輯循環。
