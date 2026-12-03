# tango-cards

日文單字卡（單語カード）。每天從日本新聞挑 10 個 N2 以上的單字，例句取自新聞原文。

- 網頁：https://zx1004156.github.io/tango-cards/
- 單字資料：`data/words.json`（每天早上由排程自動新增）
- 「記住了」的紀錄存在各裝置的瀏覽器裡（localStorage）

## 資料格式

`data/words.json` 是一個陣列，每個單字：

| 欄位 | 說明 |
| --- | --- |
| `id` | `YYYYMMDD-NN` |
| `date` | 加入日期 `YYYYMMDD` |
| `jp` / `reading` / `accent` | 單字、讀音、重音數字 |
| `pos` / `level` | 詞性、JLPT 程度 |
| `zh` | 中文意思 |
| `ex` / `exZh` | 新聞原文例句、中文翻譯 |
| `exWords` | 例句難字 `[{w, r, z}]`（詞、讀音、中文） |
| `src` / `srcTitle` | 例句出處 |
