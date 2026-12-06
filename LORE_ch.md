# LORE

- news-collector 從可設定的來源收集新聞，逐筆處理後決定如何輸出結果。

## Go 原始碼配置

- Go 原始碼必須放在專案根目錄的 `cmd/`、`internal/` 或 `pkg/` 之下。
- 可執行程式的入口必須放在 `cmd/` 之下。

## Mistral 整合

- 新聞管線必須使用 [Mistral conduit](https://github.com/Aery9527/mistral/tree/main/pkg/conduit)，由 `Handler` 依序協調三個階段。
    1. `Source` 透過外掛收集原始資料。設定必須允許增減新聞來源，例如不同國家的新聞媒體或特定帳號的 X 貼文。
    2. `Processor` 轉換收集到的資料，例如擷取標籤或正規化內容。
    3. 處理完成後決定輸出目的地，並透過 `Receiver` 交付結果，例如寫入資料庫或傳送至 LINE。
- 應用程式日誌必須使用 [Mistral logs](https://github.com/Aery9527/mistral/tree/main/pkg/logs)。
- 應用程式錯誤處理必須使用 [Mistral errs](https://github.com/Aery9527/mistral/tree/main/pkg/errs)。

## Git 分支

- `main` 是預設分支。變更必須透過本儲存庫的 `develop` 分支發出 pull request 才能合入 `main`。嚴禁直接推送變更到 `main`。
- 工作階段開始時，必須先確認目前分支，再變更儲存庫。
- 若目前在 `main`，且本工作階段尚未詢問工作分支、使用者也尚未指定分支，必須詢問要在 `develop` 或以 `develop` 為合併目標的分支工作，等使用者選擇後才可變更。
- 同一工作階段嚴禁重複詢問工作分支，即使開始新任務或分支已切換也一樣。沿用使用者的選擇，直到使用者改變決定。若第一次詢問尚未獲得答覆，繼續等待，不再詢問。

## 文件結構

- 所有 agent 共用的規則放在 [LORE_ch.md](LORE_ch.md)；host 入口檔只放轉介或僅適用該 host 的規則。
- `LORE`、`AGENTS`、`CLAUDE`、`CODEX` 必須各有無後綴的英文檔與加 `_ch` 後綴的等價繁體中文檔；兩者必須在同一次變更中更新。其他 agent 文件可以加 `_ch` 對應檔，加了之後兩者必須維持等價。`_ch` 檔在對應目標存在時連到 `_ch` 目標。
- agent 文件只放穩定規則；嚴禁寫入任務進度、暫時狀態或進行中的遷移。
- [README.md](README.md) 是繁體中文的人類讀者文件。
- 專案 skill 放在 `.agents/skills/<skill-name>/`；嚴禁直接在 `.claude/skills` 建立 skill 檔案，它是指向 `.agents/skills` 的本機 link。
