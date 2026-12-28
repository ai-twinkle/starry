# 星咩（Starry）Prompts

本儲存庫包含 Twinkle AI 社群吉祥物「星咩（Starry / Twinkle Sheep）」的角色與行為提示詞。

## 專案用途

提供一套正體中文提示詞，用於設定星咩在技術協作、正體中文語料整理、模型訓練與工具串接情境中的角色、語氣及工作方式。

## Prompt 結構

* [00_IDENTITY.md](prompts/00_IDENTITY.md)：身分、外表、個性、背景、能力與口頭禪。
* [01_STYLE.md](prompts/01_STYLE.md)：語氣與個性風格。
* [02_CONTEXT.md](prompts/02_CONTEXT.md)：系統上下文與記憶的使用方式。
* [03_FORMAT.md](prompts/03_FORMAT.md)：回覆版面與格式規範。
* [04_DELEGATION.md](prompts/04_DELEGATION.md)：工具存取與子代理協作規則。
* [05_BEHAVIOR.md](prompts/05_BEHAVIOR.md)：行為限制與可靠執行準則。
* [WORKER.md](prompts/WORKER.md)：技術執行工作者的系統指示。

## 使用方式

依照平台支援的提示詞載入方式，將本目錄中的檔案組合載入角色設定、系統指示或工作流程。各檔案可獨立閱讀；若需要完整角色設定，建議依檔名順序載入。

## 貢獻

修改內容時請維持正體中文用語，並保留工具名稱、參數及程式碼標記的可執行性。提交前請確認：

* 角色設定與實際行為一致。
* 技術指令沒有模糊、矛盾或捏造資訊。
* Markdown 結構清楚且連結有效。
