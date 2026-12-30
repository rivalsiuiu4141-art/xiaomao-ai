# 小貓 AI 網站

## 檔案

- `index.html`：網站主頁與對話介面
- `icon.png`：小貓 AI 圖示
- `manifest.json`：手機「加入主畫面」設定

## 本機預覽

在這個資料夾執行：

```bash
python3 -m http.server 8000
```

然後用瀏覽器打開：

```text
http://localhost:8000
```

## 加入手機主畫面

1. 把整個資料夾上傳到網站托管服務，例如 GitHub Pages、Netlify 或 Vercel。
2. 用手機 Chrome 或 Safari 打開網址。
3. 選擇「加入主畫面」或「添加到主畫面」。
4. 主畫面會顯示 `icon.png` 圖示，名稱為「小貓 AI」。

## 目前功能

目前可以輸入訊息並顯示本地示範回覆。要讓小貓 AI 真正回答問題，需要接入 AI 服務 API，並建議由後端保存 API Key，不要直接寫在網頁原始碼中。
