---
title: "Anthropic 下一代 Opus 將封鎖 LLM 預訓練研究，公開模型刻意放慢進步"
date: 2026-12-20 06:00:00 +0800
visual: "Claude Opus"
grad: "linear-gradient(135deg,#7a2e12,#d97757)"
summary: "Anthropic 12 月 18 日宣布，自下一代 Opus 模型起，Claude 將封鎖所有規模的 LLM 預訓練研究，包括預訓練資料、tokenizer、模型架構、optimizer 與 scaling；被封鎖的工作會明顯提示並退回較舊的 Claude 模型。自 Claude Fable 5.2 起，Anthropic 也已調整公開模型的訓練方式，讓它們在 LLM 研發上進步得更慢，目標是不大幅超越 Claude Opus 5.5 在這方面的能力。"
why: "這是前沿實驗室第一次公開承諾「不讓公開模型幫忙造下一代模型」：一邊封鎖請求、一邊在訓練裡刻意放慢。對做模型研究的人，下一代 Opus 在預訓練問題上會直接退回舊模型；對整個產業，這把「遞迴自我改進要不要踩煞車」從口號變成產品政策。"
source: "Anthropic 官方公告"
source_url: "https://www.anthropic.com/news/expanding-safeguards-ai-research"
---

Anthropic 共同創辦人兼 Responsible Scaling Officer Sam McCandlish 於 12 月 18 日發表「Expanding our safeguards on AI research」，宣布擴大 Claude 用於 AI 研究的防護措施。

## 重點

- **下一代 Opus 封鎖預訓練研究**：封鎖範圍包括預訓練資料、tokenizer、模型架構、optimizer 與 scaling，且不分模型規模。封鎖會明顯提示使用者，在 Anthropic 的 app 中自動退回較舊的 Claude 模型繼續工作，API 開發者可選擇啟用同樣的退回機制。
- **訓練層面也放慢**：自 Claude Fable 5.2 上線以來，Anthropic 已針對公開模型調整訓練，限制每一代新模型在預訓練方法、AI 架構與 kernel 上的進步幅度；兩項措施共同目標，是讓公開模型在 LLM 研發上不大幅超越 Claude Opus 5.5。
- **不是封鎖所有 AI 研究**：一般程式寫作與非 LLM 的機器學習（例如金融模型、推薦系統、詐騙防制）不在封鎖目標內；大多數強化學習與 kernel 工作在下一代 Opus 上也不封鎖，但 Anthropic 預告未來模型會擴大封鎖範圍，可能包括強化學習。
- **承認不完美**：Anthropic 明說封鎖可能誤傷合法或無關的工作，正在改善準確度；措施預設套用到所有使用者，理由是難以判斷請求背後是誰，且演算法改進（compute multiplier）擴散極快。
- **自家也踩煞車**：Anthropic 的內部研究模型不受這些限制，但公司表示已將下一次大型預訓練延後至少六週，並測試新前沿模型用於能力研究前先等待 14 天；同時表態支持適用於所有前沿開發者的法律。

## 為什麼重要

過去模型廠商競爭的是「誰的模型最能幫忙寫程式、做研究」；Anthropic 這次反過來，公開把「幫忙造更強模型」列為要封鎖的能力，並承認這會不受歡迎、已經讓部分客戶不滿。下一代 Opus 的實際封鎖範圍與誤傷率，將是觀察這條路線能否成立的第一個實測點。
