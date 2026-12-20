---
title: "Thinking Machines 開放 Inkling Interaction 試用：邊聊邊分身做事的即時模型"
date: 2026-12-20 05:00:00 +0800
visual: "Inkling Interaction"
grad: "linear-gradient(135deg,#10243e,#2f7f8f)"
summary: "Mira Murati 創辦的 Thinking Machines Lab 12 月 17 日開放 Inkling Interaction 試用：Inkling 2 家族的即時多模態模型，約 4,100 億總參數、116 億啟用參數，能同時聽、看鏡頭與螢幕、說話，並把工具呼叫與較長的代理任務分叉到背景平行執行，對話不中斷。美國 18 歲以上用戶可在免費 playground 試用，Interaction API 先開放給設計夥伴並開放候補名單，尚未公布價格。"
why: "即時語音模型這一週連續登場，Inkling Interaction 的差異點是「邊聊邊做事」：對話主線不停，背景同時跑多個代理任務。對做語音代理與即時協作產品的人，這是目前少數能直接試到的完整形態。"
source: "Thinking Machines Lab 官方公告"
source_url: "https://thinkingmachines.ai/news/inkling-interaction/"
---

Thinking Machines Lab 於 12 月 17 日宣布開放 Inkling Interaction 試用，把今年 5 月的 interaction model 研究預覽推進到公眾可試的版本。

## 重點

- **邊聊邊分身**：模型以 200 毫秒為單位持續感知與回應，並用 fork-based parallel decoding 把工具呼叫或較長的後端工作分叉出去平行執行，完成後再併回主對話；官方形容它同時是即時介面與代理的 harness。
- **規格**：Inkling 2 家族，約 4,100 億總參數、116 億啟用參數；全雙工預訓練資料擴大到 4,000 億 token，之後再以 5,000 億 token 做長上下文 mid-training，涵蓋影片對話、STEM、代理與多語對話。
- **知道何時插話、何時安靜**：官方示範包括家教即時糾正學生、醫療助理在醫病對話時保持安靜只做筆記、分享螢幕時一步步帶操作、走錯步驟時主動提醒。
- **開放方式有限**：免費 playground 目前僅限美國 18 歲以上用戶（需驗證付款方式、不收費），據報導每天上限 15 次、每次 6 分鐘，playground 後端用的是 Inkling 2 Small；Interaction API 先開放給一小群設計夥伴，開發者可加入候補名單，價格尚未公布。MCP 工具存取基於安全考量只在 API 提供，不在 playground。
- **跑分**：官方引用 Artificial Analysis 的 Speech to Speech Index，Inkling Interaction 單獨 86.9 分、搭配 Inkling 2 後端 87.4 分；官方也承認最難的多步驟任務上，後端模型的加分最明顯。

## 為什麼重要

Google Gemini Live、OpenAI GPT-Live 之後，即時全雙工正在變成各家標配。Inkling Interaction 把競爭點推到「對話進行中能同時完成多少工作」，但美國限定、API 候補與未定價也代表它離一般開發者能正式串接還有一段距離。
