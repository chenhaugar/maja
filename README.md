# 麻將小聚

這是獨立的 Cloudflare Worker 靜態網站專案，和「遠行手帖」分開部署。

## 遊戲方式

- **單機練習**：在本機瀏覽器執行，能選台灣麻將、日本四人麻將或日本三人麻將，並由 AI 補滿座位。這個模式不載入 Firebase SDK，也不需要登入。
- **連線對戰**：建立或加入朋友房間時才載入 Firebase SDK。Google 登入和訪客登入使用 `firebase-config.js` 的 Firebase 專案設定。

## Cloudflare

此資料夾有自己的 `wrangler.jsonc` 和 `worker.js`。在 Cloudflare Workers 建立新專案並以此資料夾部署；不要改用「遠行手帖」的 wrangler 設定。部署到新網域後，連線登入需在 Firebase Authentication → Settings → Authorized domains 加入該網域。Firestore 規則仍需發佈 `firestore.rules`。

Firebase Web config 是瀏覽器公開設定。房間權限由 Firestore Rules 控制。
