# AGENTS.md — Worship Electric Guitar Lab

> 本倉為**公開 GitHub 倉庫**（`kntsoi/electric-guitar`），嚴禁寫入私密本機路徑、帳號憑證或個人資料。功能與部署細節見 `README.md`。

## 1. 專案定位
教會敬拜電結他練習 PWA（`https://electric-guitar-lab.vercel.app/`），純 Vanilla HTML／CSS／JS 靜態站，零 build step，支援離線快取與 Web Audio 即時發聲。

## 2. 常用指令
- **本機預覽**：`python3 -m http.server 4178` → 開啟 `http://127.0.0.1:4178/`
- **語法檢查**：`node --check app.js && node --check service-worker.js`
- **線上驗證**：驗證公開根路徑 `/`（`vercel.json` 啟用 `cleanUrls: true`，`/index.html` 會回傳 308 轉往 `/`）

## 3. 技術棧與教學設計約定
- **結構**：單頁四分頁（`scale` / `triad` / `riff` / `power`）＋ `More` 抽屜（木結他／電 Clean／電 Distortion 音色、節拍器、CAGED 與 MainStage 指南）。
- **指法系統分工（2026-06-08 定案）**：
  - `Triad`、`Riff`、`Power` 維持 **CAGED** 作和弦連接骨幹。
  - `Scale` 提供切換：CAGED，以及七聲音階用 **3NPS**（`build3NPSBox`，每弦三音、7 個遞升位置）或五聲／藍調用 **5-Box**。
  - 跨系統一律高亮 chord tones（`1 / 3 / 5`）作共同落點。
- **音訊**：Web Audio API Karplus-Strong 撥弦合成＋共用 compressor；所有撥弦、和弦、riff 與節拍器皆無外部音檔依賴。

## 4. 改動紅線
- **維持零依賴**：不引入打包工具、前端框架或 `node_modules`。
- **PWA 與 `cleanUrls` 一致**：`manifest.webmanifest`（`start_url`／`shortcuts`）與 `service-worker.js`（`APP_SHELL`／離線 navigate fallback）一律使用 `./`，不可寫 `./index.html`，免觸發 308 重定向或快取 redirected response。
- **每次改動前端資源必升 SW 版本**：更新 `index.html`、`app.js`、`styles.css` 或 `icons/` 時，必須遞增 `service-worker.js` 的 `CACHE_NAME`（現為 `guitar-lab-v13`）。
- **分支與發佈**：功能或設定改動先開 Feature Branch 發 GitHub PR，檢查 Vercel Preview 後才併入 `main`；合併至 `main` 後由 Vercel Git Integration 自動發佈，毋須重複執行手動 CLI 部署。

## 5. 現況與已知留白（2026-12-20）
- 線上正式站運作正常，與 `main` 同步，維持公開存取（不設 `noindex`）。
- 12 個音階中，`lydian`、`phrygian`、`harmonic-minor`、`melodic-minor`、`major-blues` 尚未撰寫專屬 `TRIADS_BY_SCALE`／`RIFFS_BY_SCALE`，現依 `scaleFamily()` 回退至所屬大小調組別。
- 曾討論但尚未實作的方向：全指板把位連接橋（box overlap bridges）、測驗／練習模式。
