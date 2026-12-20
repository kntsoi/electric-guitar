# Worship Electric Guitar Lab

教會敬拜隊電結他互動練習 PWA（支援離線安裝與點擊指板聽聲）。

- **正式網址**：<https://electric-guitar-lab.vercel.app/>
- **倉庫**：`kntsoi/electric-guitar`（純靜態站，零 build step）
- **AI／協作規範**：動手改動前請先讀 [AGENTS.md](AGENTS.md)。

## 功能一覽

共用頂部 **Key × Scale × CAGED Shape** 控制列，配四個指板練習分頁及 **More** 抽屜：

| 分頁／面板 | 功能重點 |
| --- | --- |
| **Scale** | 12 種音階全指板圖；支援 **CAGED**、七聲音階 **3NPS**（每弦三音、7 個位置）及五聲／藍調 **5-Box**，並標示手指位與 chord tones |
| **Triad** | 順階三和弦快速切換，點擊和弦即以 Web Audio 掃弦發聲，附敬拜 backup／lead voicing 提示 |
| **Riff** | 依實際八度計算把位並標記彈奏次序，點擊句子可按目前節拍器速度同步試聽與亮燈 |
| **Power** | 全指板 root + 5th 標記，附 6／5／4 弦可移動 power chord 指型與敬拜配器建議 |
| **More** | 內置音色切換（木結他／電 Clean／電 Distortion）、40–220 BPM 節拍器、CAGED 系統與 MainStage 音色鏈參考 |

## 檔案結構

```text
.
├── index.html            # 單頁結構與四個 Lab 視圖、三個 overlay
├── app.js                # 樂理計算（CAGED / 3NPS / 5-Box / Riff）、指板渲染、Web Audio 合成與節拍器
├── styles.css            # 深色舞台紅黑主題與 RWD 樣式（支援 prefers-reduced-motion）
├── manifest.webmanifest  # PWA 安裝資訊與快捷入口（使用 ./ 對齊 cleanUrls）
├── service-worker.js     # Network-first 快取策略與離線 fallback
├── vercel.json           # cleanUrls 與靜態資源 Cache-Control 設定
└── icons/                # PWA 192 / 512 / maskable / apple-touch 圖示
```

## 本機預覽與檢查

專案無需安裝套件或編譯，直接用靜態伺服器開啟即可：

```bash
python3 -m http.server 4178
```

開啟 `http://127.0.0.1:4178/`（亦已收錄於 `.claude/launch.json`）。提交前可先跑語法檢查：

```bash
node --check app.js && node --check service-worker.js
```

## 部署與排障

- **自動部署**：專案已連結 Vercel（`electric-guitar-lab`）。功能或設定改動請開 Feature Branch 發 GitHub PR，於 Preview 驗收後再合併至 `main`；推送／合併至 `main` 後由 Vercel Git Integration 自動發佈，毋須再手動跑 `vercel --prod`。
- **乾淨網址（`cleanUrls: true`）**：`vercel.json` 啟用了 `cleanUrls`，訪問 `/index.html` 會自動回傳 `308` 重定向至 `/`。驗收線上版本及設定 PWA 入口請一律以 `/` 為準。
- **快取更新**：`service-worker.js` 採 network-first，並由 `vercel.json` 對 `service-worker.js` 設 `no-cache, no-store, must-revalidate`、對 `app.js`／`styles.css`／`manifest.webmanifest` 設 `no-cache`。每次修改前端資源後請順手遞增 `service-worker.js` 頂部的 `CACHE_NAME`，確保已安裝離線 PWA 同步刷新預快取。
