---
title: 指令參考
description: 列出每條指令的用途、語法與結束行為。
weight: 20
---

## `project start` {#start}

啟動本機服務。

```text
project start [--config FILE] [--listen ADDRESS]
```

## `project check` {#check}

只驗證設定，不啟動服務。結束狀態 `0` 表示有效；任何非零狀態都表示該設定不應部署。

```text
project check [--config FILE]
```

請用實際 CLI 說明輸出中的指令取代這些佔位內容。
