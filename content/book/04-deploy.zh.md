---
title: 發布網站
description: 使用任一內建 workflow，並驗證實際部署路由。
book_kind: chapter
book_number: 4
weight: 40
---

產生的 `public/` 目錄是一份靜態網站。儲存庫內建兩條彼此獨立的部署路徑。

## GitHub Pages {#github-pages}

在儲存庫設定中選擇 **Pages → Source → GitHub Actions**。推送到 `main` 會執行 `.github/workflows/github-pages.yaml`，workflow 會自動計算正確的儲存庫子路徑。

## Cloudflare Pages {#cloudflare-pages}

建立一個 Direct Upload Pages 專案，然後將 `CLOUDFLARE_ACCOUNT_ID` 與 `CLOUDFLARE_API_TOKEN` 新增為儲存庫密鑰。把儲存庫變數 `CLOUDFLARE_PAGES_ENABLED` 設為 `true` 即可自動部署。專案名稱預設使用儲存庫名稱，也可以透過 `CLOUDFLARE_PROJECT_NAME` 覆寫。

## 驗證正式環境網站 {#verify-production}

開啟 `/`、`/zh/` 與 `/fr/`，再分別測試每種語言下的 Blog、Docs 與 Book 路由。確認搜尋、語言切換、深色模式以及窄螢幕行動版版面。

> [!TIP]
> 推送前建議先在本機執行 `make build`（或 `hugo --cleanDestinationDir --gc --minify --environment production --printPathWarnings`），提前排查失效連結或範本問題。
