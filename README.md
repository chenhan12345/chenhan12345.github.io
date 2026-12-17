# Hank 老師數位資源與應用總入口 (`chenhan12345.github.io`)

🌐 **總入口網址**：https://chenhan12345.github.io/

Hank 老師的個人數位空間，集中收錄教學工具、互動教材、數位網站、學習資源與各類應用，目前已收錄：
- **📝 課堂白板**：https://chenhan12345.github.io/note/
- **📡 AirPlay 上課投影整合包 (AirClass)**：https://chenhan12345.github.io/airclass/

---

## ➕ 未來如何擴充新項目（工具、教材、網站、資源皆可）

只需要編輯根目錄的 [`tools.json`](./tools.json)，在陣列中多加一筆物件並 Commit 即可自動上架（`category` 可自由填寫，例如 `上課板書`、`無線投影`、`互動教材`、`學習資源`、`AI 應用` 等）：

```json
{
  "id": "my-new-item",
  "category": "互動教材",
  "icon": "🧪",
  "title": "項目名稱",
  "badge": "線上互動 / 資源",
  "desc": "一句話介紹這個工具、教材或網站資源的用途。",
  "url": "https://chenhan12345.github.io/my-new-item/",
  "btnText": "立即前往",
  "repoUrl": "https://github.com/chenhan12345/my-new-item"
}
```

- 分類按鈕與搜尋功能會自動讀取 `tools.json` 生成，無需修改 `index.html`。
- 若該項目有提供檔案直接下載，可選填 `"downloadUrl"` 與 `"downloadText"`。
