# README 撰寫規範

本文件規範公開 repo 的 `README.md` 與 GitHub 頁面該寫什麼、怎麼寫，給撰寫 README 的開發者與 AI Agent 使用。文件位置、語言、圖片、授權與通用寫作規則見 [文件製作與維護規範](./documentation-guide.md)，README 同樣必須遵守。

## 1. README 的任務

README 不是使用手冊，而是專案的首頁。讀者在 30 秒內要能回答：

1. 這是什麼，解決什麼問題？
2. 真的能用嗎？證據在哪？
3. 作者做了哪些部分？
4. 我要怎麼跑起來？

回答不了這四題的內容，移到 `docs/` 或刪除。

## 2. 結構

依序撰寫。沒有內容的章節就省略，不要留空標題；「我的貢獻」在團隊專案不可省略。

| 順序 | 章節 | 內容 | 長度 |
|---|---|---|---|
| 1 | 標題與一句話說明 | 對象、功能、用在哪裡 | 1 到 2 句 |
| 2 | 成果畫面 | 截圖、GIF 或結果圖表 | 1 張主圖 |
| 3 | 為什麼做這個 | 真實的問題或限制 | 3 到 5 句 |
| 4 | 成果數據 | 可重現的數字與測試條件 | 3 到 5 項 |
| 5 | 快速開始 | 從 clone 到看到結果 | 5 個指令以內 |
| 6 | 架構 | 一張圖加短說明 | 半個畫面 |
| 7 | 關鍵設計決策 | 選了什麼、放棄什麼、為什麼 | 2 到 4 項 |
| 8 | 我的貢獻（團隊專案必寫） | 自己負責的部分與隊友 | 3 到 5 項 |
| 9 | 限制 | 尚未完成、尚未驗證、已知問題 | 視情況 |
| 10 | 文件連結與授權 | 連到 `docs/` 與 `LICENSE` | 數行 |

長度目標是 80 到 200 行。超過 250 行就要拆到 `docs/`。

### 一句話說明

格式：「為〔對象〕，把〔輸入〕變成〔結果〕的〔類型〕。」

- 差：「一個基於 Python 的高效能振動數據採集與可視化平台。」
- 好：「從 Modbus RTU 振動感測器讀取資料，在瀏覽器即時畫出波形，同時完整保存每一筆樣本。」

### 關鍵設計決策

這是面試官最可能追問的部分。每項寫三件事：問題、選擇、代價。

> 感測器每秒送出 7,812 筆，瀏覽器畫不完。伺服器保存全部資料，只把五十分之一送到前端。代價是畫面看不到極短的尖峰，需要從存檔檢視。

## 3. README 專屬寫作規則

- 先說結果，再說技術；不用框架清單當開頭。
- README 描述的功能必須存在。計畫中的功能放在「限制」或 Issue。
- 指令必須在乾淨環境實際執行過，而且可以直接複製。README 的快速開始不接受標示「未驗證」的指令。
- 徽章最多 4 個，只放會變動的狀態，例如 CI、版本、授權；不放技術棧徽章。
- 不列完整檔案樹，只說明 3 到 6 個重要目錄。
- 第一張圖要顯示專案正在運作，不放 logo 或登入頁。

## 4. 不同專案的重點

| 類型 | README 必須多說明 |
|---|---|
| 硬體採集 | 設備型號、接線或連線方式、沒有硬體時能做什麼、驗證狀態 |
| 網頁應用 | 主要流程的畫面、Demo 或上線狀態、使用者是誰 |
| 研究專案 | 研究問題、資料切分、評估方式、主要結果、限制、重現步驟 |
| Terraform | 會建立哪些資源、預估費用、如何刪除 |
| 腳本工具 | 會修改系統哪些地方、支援版本、如何復原 |
| 範本 | 適合誰、使用後要改哪些地方 |

研究專案若出現接近完美的數字，必須主動說明如何避免資料洩漏，以及這個結果不能證明什麼。

## 5. GitHub 頁面設定

- **Description**：一句英文，少於 120 字元，不重複 repo 名稱。
- **Topics**：5 到 8 個小寫關鍵字，例如 `vibration`、`modbus`、`data-acquisition`、`flask`。
- **Website**：有 Demo 或介紹文章才填。
- **Repo 名稱**：小寫英文與連字號，說明功能。

## 6. 範本

````markdown
# project-name

One sentence: who it is for, what goes in, what comes out.

[繁體中文](README.zh-TW.md)

![What the reader sees in this image](docs/images/main.png)

## Why

The real problem, in 3 to 5 sentences.

## Results

| Metric | Result | Conditions |
|---|---|---|
| | | |

## Quick start

```bash
git clone https://github.com/<owner>/<project-name>.git
cd <project-name>
docker compose up
```

Open <http://localhost:8080>. You should see ...

## Architecture

Mermaid diagram and a short description.

## Design decisions

- **Decision.** Problem, choice, and cost.

## My contribution

- Parts I designed and built. Teammates: ...

## Limitations

- What is not finished or not verified.

## Documentation

- [Configuration](docs/configuration.md)

## License

[MIT](LICENSE)
````

## 7. AI Agent 改寫 README 的流程

1. 先讀程式碼與現有文件，列出「保留、移到 `docs/`、刪除、需要作者回答」四類，等作者確認後再改。
2. 不可虛構功能、數字、使用者、貢獻或測試結果。缺少的資訊以 `TODO(作者)` 標示，並在回報中列出；發佈前必須清除所有 TODO。
3. 搬移內容時先保留原文，確認沒有遺漏再精簡。
4. 只改文件。發現程式問題時另外回報。
5. 一個 repo 一個 PR，不直接推到主分支。

## 8. 完成檢查

除了 [文件檢查清單](./documentation-guide.md#8-文件檢查清單開-pr-前)，再確認：

- [ ] 只看第一個畫面，就知道專案做什麼
- [ ] 有至少一張顯示實際成果的圖
- [ ] 快速開始在乾淨環境執行成功
- [ ] 沒有寫不存在的功能
- [ ] 清楚標示驗證狀態與限制
- [ ] 團隊專案列出自己的貢獻
- [ ] 所有 `TODO(作者)` 都已清除
- [ ] 有 `LICENSE`、Description 和 Topics
- [ ] 請一位沒看過專案的人讀 30 秒，他能說出這是什麼
