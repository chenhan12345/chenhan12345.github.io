# Hank 老師教學工具總入口 (`chenhan12345.github.io`)

🌐 **總入口網址**：https://chenhan12345.github.io/

集中整合大墩國中 Hank 老師的課堂數位工具，目前已收錄：
- **📝 課堂白板**：https://chenhan12345.github.io/note/
- **📡 AirPlay 上課投影整合包 (AirClass)**：https://chenhan12345.github.io/airclass/

---

## ➕ 未來如何新增新工具（免改網頁排版）

只需要編輯根目錄的 [`tools.json`](./tools.json)，在陣列中多加一筆物件並 Commit 即可自動出現在首頁：

```json
{
  "id": "my-new-tool",
  "category": "自然教學",
  "icon": "🧪",
  "title": "新工具名稱",
  "badge": "網頁版",
  "desc": "一句話介紹這個工具的功能。",
  "url": "https://chenhan12345.github.io/my-new-tool/",
  "btnText": "開啟工具",
  "repoUrl": "https://github.com/chenhan12345/my-new-tool"
}
```

- 分類按鈕與搜尋功能會自動讀取 `tools.json` 生成，無需修改 `index.html`。
- 若該工具有提供壓縮檔直接下載，可選填 `"downloadUrl"` 與 `"downloadText"`。
