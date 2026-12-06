# news-collector

- 從可設定的來源收集新聞，逐筆處理後決定輸出方式。

## Table of Contents

- [開始使用](#開始使用)
- [專案概覽](#專案概覽)

## 開始使用

- 執行入口將放在 `cmd/`。目前尚無可執行入口。
- Go 原始碼必須放在 `cmd/`、`internal/` 或 `pkg/` 之下。

[Back to top](#table-of-contents)

---

## 專案概覽

- 新聞來源以外掛設定，可增減不同國家的新聞媒體或特定帳號的 X 貼文。收集後可擷取標籤、正規化內容，再決定將結果寫入資料庫、傳送至 LINE 或交給其他輸出。管線由 [Mistral conduit](https://github.com/Aery9527/mistral/tree/main/pkg/conduit) 協調。

```mermaid
sequenceDiagram
    accTitle: News item through the conduit pipeline
    accDescr: The Handler takes a raw item from the Source, passes it to the Processor, and delivers the processed item to the Receiver.
    participant Source
    participant Handler
    participant Processor
    participant Receiver
    Source->>Handler: Emit raw item
    Handler->>Processor: Pass raw item
    Processor->>Handler: Emit processed item
    Handler->>Receiver: Deliver processed item
```

- 日誌與錯誤處理分別使用 [Mistral logs](https://github.com/Aery9527/mistral/tree/main/pkg/logs) 和 [Mistral errs](https://github.com/Aery9527/mistral/tree/main/pkg/errs)。
- AI agent 的工作規則看 [LORE_ch.md](LORE_ch.md)（英文版 [LORE.md](LORE.md)）。
- 文件結構：
    - [LORE.md](LORE.md)：所有 AI agent 共用的規則與閱讀入口。
    - [AGENTS.md](AGENTS.md)：agent 通用入口，只負責轉介到 LORE；Codex 另外讀 CODEX。
    - [CLAUDE.md](CLAUDE.md)：Claude Code 入口，匯入 LORE 並放 Claude 專屬規則。
    - [CODEX.md](CODEX.md)：Codex 專屬規則。
    - `*_ch.md`：同名英文檔的等價繁體中文版本。
    - `.agents/skills`：專案 skill 的唯一位置；`.claude/skills` 是指向它的本機 link。

[Back to top](#table-of-contents)

---
