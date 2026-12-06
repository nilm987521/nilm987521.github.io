---
title: 新增文件頁面
description: 建立頁面，把它放進側欄，並建立連結。
weight: 20
---

在 OINK 中，內容樹就是文件側欄。新增一個 Markdown 檔案，就會新增一個頁面。

## 建立檔案 {#create}

```markdown
---
title: 新能力
description: 這項能力做什麼。
weight: 30
---

在這裡說明這項能力。
```

將它存成 `content/docs/reference/new-capability.md`。

## 新增翻譯 {#translations}

在旁邊建立 `new-capability.zh.md` 與 `new-capability.fr.md`。各語言的明確標題 ID 應該保持一致。

## 預覽 {#preview}

執行 `hugo server`，開啟新頁面，再透過語言切換器檢查每個譯文。
