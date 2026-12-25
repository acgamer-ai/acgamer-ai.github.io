---
title: "騰訊開放 Hy4.1 flash 權重：220B 多模態 MoE、每 token 只啟用 12B，API 價格維持每百萬 0.07 美元起"
date: 2026-12-25 04:00:00 +0800
visual: "Hy4.1 flash Open Weights"
grad: "linear-gradient(135deg,#0f2a5c,#2563eb)"
summary: "騰訊混元團隊 12 月 24 日在 Hugging Face、ModelScope 與 AtomGit 公開 Hy4.1 flash 的開放權重，含 INT4 量化版。模型 220B 總參數、每 token 約 12B 啟用、100 萬 token 上下文，支援圖文輸入；API 價格維持上一代水準，每百萬 token 輸入約 0.07 美元、輸出約 0.281 美元。騰訊宣稱它在 OSWorld 2.1 電腦操作基準達 74.9%，比 Hy4 flash 高 6.8 個百分點。"
why: "繼前一天 GLM-5.4 之後，中國大廠連續兩天釋出旗艦級開放權重；Hy4.1 flash 走的是低價路線——總參數大、啟用參數小，INT4 版讓部署門檻明顯低於資料中心級模型。對想自架代理或電腦操作應用的團隊，這是少數價格與規格都攤在陽光下的選項；但授權是自訂的騰訊 Hy License，大型模型服務商要另行取得授權，基準數字也多為官方自測。"
source: "GPUJournal（查核騰訊 Hugging Face 官方模型卡）"
source_url: "https://gpujournal.ai/story/tencent-hy4-1-flash-open-weights-dec-24"
---

騰訊混元團隊於 12 月 24 日公開 Hy4.1 flash 的開放權重，同步釋出 INT4 量化版，上架 Hugging Face、ModelScope 與 AtomGit，並提供官方 vLLM、SGLang 部署映像。騰訊稱它是「迄今最具成本效益的 Hy 模型」。

## 規格

- **架構**：多模態 MoE，總參數 220B（其中 63.5B 是 Engram n-gram 嵌入表），每 token 約 12B 啟用（文字 11.3B＋視覺編碼器 0.43B），另內建 0.85B 的推測解碼草稿模型。
- **上下文**：100 萬 token（1,048,576），輸入支援文字與圖片，輸出為文字。
- **部署**：BF16 權重約 440GB，INT4 版約 110GB 量級；官方配方仍以 8 卡節點為主，Transformers 支援尚在合併中。

## 價格與表現（官方數字）

- **API 價格不變**：維持 Hy4 flash 水準，每百萬 token 輸入約 0.07 美元、輸出約 0.281 美元；已上架 OpenRouter 等平台與騰訊雲。
- **電腦操作**：騰訊宣稱 OSWorld 2.1 任務成功率 74.9%，比 Hy4 flash 高 6.8 個百分點；辦公、前端開發也被列為主要進步項目。這些多為官方自測數字，尚待獨立評測驗證。

## 授權要注意

權重採自訂的 Tencent Hy License 1.0，源自 Apache 2.0 但明文寫著「不是 Apache License 2.0」：一般自架使用寬鬆，但年營收超過 5,000 萬美元的模型即服務（MaaS）業者，或月活躍用戶超過 1 億的產品，必須另外取得騰訊書面授權。商用前請先讀授權第 10 條。
