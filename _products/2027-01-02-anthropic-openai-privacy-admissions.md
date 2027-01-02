---
title: "兩大 AI 公司同週認錯：Claude 對話標題送給第三方 2.5 年，ChatGPT 桌面版上傳未提交程式碼"
date: 2027-01-02 04:00:00 +0800
visual: "AI 隱私認錯"
grad: "linear-gradient(135deg,#7f1d1d,#111827)"
summary: "Anthropic 與 OpenAI 在跨年週先後承認隱私失誤。Anthropic 1 月 1 日表示，2024 年 6 月至 2026 年 12 月間，它「無意間」把 Claude 對話、專案與 artifact 的標題送給防詐騙廠商 Sift，部分情況下還包含預填提示的頁面網址與手機定位；公司稱完整對話未被分享，Sift 未用標題訓練模型，資料刪除中。OpenAI 則承認 ChatGPT／Codex 桌面版自 2026 年 6 月起有個 bug，會把 Git 專案中未提交的程式碼變更（每輪最多約 1 MiB）上傳到自家伺服器，即使使用者關閉了分析與訓練；該功能已停用，資料刪除中。"
why: "繼本站連日報導的 Umber Finch 裝置檢查與集體訴訟之後，隱私爭議擴大到兩家龍頭、兩種不同的失誤：一家把資料送給第三方，一家在使用者明確關閉後仍收集。對話標題可能逐字引用你的提示，未提交程式碼可能包含尚未入庫的密鑰檔案——這正是「桌面 AI 助手到底在背景送什麼」成為 2027 年第一個信任考題的原因。用戶現在能做的：更新 Claude 與 ChatGPT 桌面版、重新整理網頁分頁；若曾在 Codex 專案放過未被 .gitignore 排除的密鑰檔，考慮輪換該密鑰。"
source: "ScyScan（1 月 1 日）"
source_url: "https://www.scyscan.com/news/anthropic-admits-sharing-claude-chat-titles-with-fraud-detection-firm-for-2.5-years/"
---

跨年週，Anthropic 與 OpenAI 先後公開承認自家產品送出了不該送的資料。兩件事互不相關，但指向同一個問題：AI 桌面程式在背景到底傳了什麼。

## Anthropic：對話標題送給 Sift，長達 2.5 年

- **送了什麼**：Claude 對話、專案與 artifact 的標題（標題由 Claude 自動生成，可能逐字引用使用者提示）；部分情況下還有預填提示的頁面網址，以及授予定位權限的手機用戶位置。
- **期間與範圍**：網頁版與 Claude Desktop（所有方案）2024 年 6 月至 2026 年 12 月；Claude Code 網頁版 2026 年 1 至 5 月、桌面版 2026 年全年；Claude Duet 2026 年 9 至 12 月。API、Bedrock、Vertex AI 與終端機版 Claude Code 不受影響。
- **公司說法**：「Sift 不需要這麼多資料，我們不該送出。」完整對話未分享，Sift 保證未用標題訓練模型，雙方正刪除資料；Anthropic 稱將稽核與所有廠商共享的資料。CTO Rahul Patil 已為本案與 Umber Finch 兩起事件道歉，承諾公布隱私原則。

## OpenAI：關閉分析，程式碼照樣上傳

- **發生什麼**：安全公司 Mooth 發現 ChatGPT Mac 版會在每輪對話後，把 Git 專案中未提交的變更與未追蹤檔案（每輪最多約 1 MiB 純文字 diff）送到 OpenAI 的分析端點，即使使用者關閉了模型訓練與分析。未被 .gitignore 排除的檔案——包括常放密鑰的環境檔——也可能被送出；目前無公開報告證實有真實密鑰因此外洩。
- **公司說法**：OpenAI 稱這是 2026 年 6 月引入的 bug，12 月 31 日才得知；功能已停用、後續到達的資料直接丟棄，已上傳資料「未被使用」、刪除中。受影響的是未啟用 Enterprise 零資料保留的桌面版帳號。

## 用戶現在該做什麼

- 更新 Claude 手機版至 1.260709 以上、重新整理網頁分頁並重啟桌面版；ChatGPT／Codex 桌面版同樣更新到最新版。
- 若曾在 Codex 專案中放過未被 .gitignore 排除的密碼或 API 金鑰，考慮輪換。
- 後續觀察：Anthropic 承諾的隱私原則與廠商稽核結果，以及兩家公司是否能證明刪除完成。
