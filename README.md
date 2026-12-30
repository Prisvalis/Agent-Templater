# Agent-Templater

為使用 AI Agent 協作開發的工程師，把空白 repo 變成已備妥專案規格表、開發守則與 Agent 行為準則的專案範本。

## 為什麼做這個

AI Agent 只知道 repo 裡寫了什麼。缺少規格與約束時，它只能猜測專案目標、目錄用途和允許的操作。每個新專案重寫一次規則，內容也容易彼此不一致。

這個範本把共用規則放進 repo，並要求在寫程式前先填完專案規格，讓工程師與 Agent 依照同一份文件工作。

## 快速開始

1. 開啟 [Use this template](https://github.com/Prisvalis/Agent-Templater/generate)，建立自己的 repo。
2. 取得程式碼：

   ```bash
   git clone https://github.com/<owner>/<project-name>.git
   cd <project-name>
   ```

3. 填寫 [`docs/rule/README.md`](docs/rule/README.md)，也可以請 Agent 逐項詢問並協助完成。

完成後，repo 會有一份寫明目標、技術棧、指令與約束的專案規格。

## 使用後要改哪些地方

| 檔案 | 要做的事 |
|---|---|
| `docs/rule/README.md` | 填寫專案規格，刪除沒有使用的工具與文件項目 |
| `README.md` | 依 [README 撰寫規範](docs/rule/readme-guide.md) 改寫成自己的專案首頁 |
| `LICENSE` | 確認授權方式，更新年份與著作權人 |
| `CLAUDE.md` | 檢查溝通語言與規則是否符合團隊習慣 |
| `.gitignore` | 補上專案語言與工具產生的檔案 |

## 架構

`CLAUDE.md` 是 Agent 的入口，只放溝通規則與連結；細節分別放在 `docs/rule/`。

```mermaid
flowchart LR
    A[CLAUDE.md] --> B[專案規格<br/>docs/rule/README.md]
    A --> C[開發守則<br/>development-guide.md]
    A --> D[文件製作與維護規範<br/>documentation-guide.md]
    A --> E[README 撰寫規範<br/>readme-guide.md]
    A --> F[AI 行為準則<br/>ai-conduct.md]
```

## 關鍵設計決策

- **規則拆檔，入口只放連結。** 全部寫在 `CLAUDE.md` 會讓不同主題混在一起，也容易重複。這裡讓每份文件只處理一個主題。代價是 Agent 必須另外開啟連結的檔案，才會讀到完整規則。
- **專案規格與通用規則分開。** 每個專案的目標和指令不同，通用規則則可以沿用。這裡把專案差異集中在 `docs/rule/README.md`。代價是開始寫程式前要先花時間填表。

## 限制

- 規則是文字約束，沒有 CI 或 hook 強制執行，Agent 仍可能沒有遵守。
- 範本只提供 `CLAUDE.md` 作為入口。使用讀取其他檔名的 Agent 時，需要自行建立對應的入口檔。
- 規格表提到的 Context7、markitdown、codebase-memory-mcp 和 ponytail 不會隨範本安裝。
- 已經由範本建立的 repo 不會自動取得後續的規則更新。

## 文件與授權

- [專案規格](docs/rule/README.md)
- [開發守則](docs/rule/development-guide.md)
- [文件製作與維護規範](docs/rule/documentation-guide.md)
- [README 撰寫規範](docs/rule/readme-guide.md)
- [AI 行為準則](docs/rule/ai-conduct.md)

本專案採用 [MIT](LICENSE) 授權。
