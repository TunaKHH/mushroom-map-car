# 地圖車大作戰：香菇上路

單檔 HTML 網頁小遊戲：扮演傳聞中的「移動式地圖車」收集地圖碎片到 100%，同時避開熱心民眾錄影檢舉。手機用觸控搖桿，桌機用 WASD／方向鍵。

**▶ 直接玩：https://mapcar.tuna-hub.com**

![桌機遊戲畫面：民眾圍著正規街景車搞混「到底哪台才是香菇車？」，香菇車趁機從左邊溜走](docs/screenshots/desktop-gameplay.png)

| 開始畫面（手機） | 遊戲中（手機） |
|:---:|:---:|
| <img src="docs/screenshots/mobile-start.png" width="300" alt="手機開始畫面：背景即時演示遊戲世界"> | <img src="docs/screenshots/mobile-gameplay.png" width="300" alt="手機遊戲中：民眾認出香菇車，檢舉值上升"> |

貼著正規街景車開，民眾會搞混跑去錄錯台；被錄影時檢舉值上升，滿了就被檢舉成功。

- 正式網址：https://mapcar.tuna-hub.com（Pages 預設網址 https://mushroom-map-car.pages.dev 也能開）
- 遊戲本體：[public/index.html](public/index.html)（沒有建置步驟，直接用瀏覽器開也能玩）
- 改版驗收：[驗收清單-game-ui-ux-feel.md](驗收清單-game-ui-ux-feel.md)

## 本機預覽

```bash
pnpm install
pnpm run dev
```

## 部署（Cloudflare Pages）

```bash
pnpm run deploy
```

- 上傳 `public/` 到 Pages 專案 `mushroom-map-car`（設定在 [wrangler.jsonc](wrangler.jsonc)）。
- 在 `main` 分支執行會更新正式網址；在其他分支執行會產生該分支的預覽網址，正式網址維持原樣。
- 部署用 `wrangler pages deploy`：`cf` CLI（v1.0.0-beta.12）只支援部署到 Workers，對 Pages 專案會回報 `Legacy Pages is not supported`。
- 自訂網域 `mapcar.tuna-hub.com`：掛在 Pages 專案的 Custom domains，DNS 是 tuna-hub.com 區域的 proxied CNAME，指向 `mushroom-map-car.pages.dev`。
- 第一次在新機器部署前先跑 `pnpm exec wrangler whoami` 確認已登入 Cloudflare 帳號。

## 授權

程式碼採 [MIT License](LICENSE)。字型使用 Google Fonts 的 Noto Sans TC（SIL Open Font License）。
