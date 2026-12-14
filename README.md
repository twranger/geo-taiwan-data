# geo-taiwan-data

海佃地圖（geo.twranger.com）用的公開資料，由 GitHub Actions 定時更新。資料來源都是政府開放資料。

| 資料 | 位置 | 更新 | 來源 |
|---|---|---|---|
| 地震目錄 | `data/eq/eq.bin`、`eq.json` | 每月 6 日 | 中央氣象署（data.gov.tw 97095） |
| 水庫蓄水 | `data/reservoirs/` | 每兩小時 | 經濟部水利署 |
| 台電即時發電 | `power-data` 分支 | 每 10 分鐘 | 台灣電力公司開放資料 |

`data/eq/` 裡的 `geo.json`、`terrain.bin`、`tex.webp`、`faults.json`、`shelters.json` 是地震頁用的固定資料，不會自動更新。

網站用 `https://raw.githubusercontent.com/twranger/geo-taiwan-data/<分支>/<路徑>` 讀取。**這些檔案是程式產生的，不要手動改**，要改就改 `scripts/`。
