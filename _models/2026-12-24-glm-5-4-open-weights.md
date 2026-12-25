---
title: "Z.ai 開放 GLM-5.4 權重：754B 迴圈 Transformer，780GB 下載、100 萬上下文"
date: 2026-12-24 06:00:00 +0800
visual: "GLM-5.4 Open Weights"
grad: "linear-gradient(135deg,#111827,#7c3aed)"
summary: "Z.ai 12 月 23 日在 Hugging Face 公開旗艦模型 GLM-5.4 的開放權重。模型約 754B 參數、每 token 約 32B 啟用、100 萬 token 上下文，是 Z.ai 首款 Loop Transformer 旗艦：78 層實體層中間的 28 層跑兩遍，等效 106 層計算。權重約 780GB，屬資料中心級下載；API 價格維持每百萬 token 輸入 1.40 美元、輸出 4.40 美元。"
why: "中國旗艦模型又一款從「只能用官方服務」變成「可以自己下載部署」，而且用的是少見的迴圈層架構——用重複跑中間層換更深的計算，不必把權重做得更大。對想自架或租 GPU 的團隊，可選的前沿級開放模型再多一款；但授權不是 MIT，年營收超過 10 億美元的模型服務商要先通過 Z.ai 安全審查，商用前必須看清楚。"
source: "GPUJournal（查核 Hugging Face 官方 repo）"
source_url: "https://gpujournal.ai/story/z-ai-glm-5-4-open-weights-dec-23"
---

Z.ai 於 12 月 23 日公開 GLM-5.4 的開放權重，距離它 11 月下旬先在自家產品上線約一個月。官方先前表示權重要等安全強化完成才釋出，如今 Hugging Face 上的 repo 已公開、無需申請即可下載。

## 重點

- **規模**：約 754B 參數（含視覺編碼器），MoE 架構每 token 約 32B 參數啟用；上下文 100 萬 token，輸出上限 128K。
- **迴圈架構**：GLM-5.4 是 Z.ai 首款 Loop Transformer 旗艦——存下來的 78 層裡，中間 28 層會跑兩遍，每個 token 實際經過 106 層計算。Z.ai 宣稱這樣能達到 2T–3T 參數級模型的智慧水準，但這是官方說法，模型卡上沒有基準表，尚無獨立評測驗證。
- **下載門檻**：預設權重約 780GB（MXFP8），BF16 版約 1.5TB；vLLM 首日支援的最小配置是 4 張 GB300，這是資料中心等級，不是單卡能跑的模型。支援 SGLang、vLLM、TokenSpeed 與 Transformers 部署。
- **授權要注意**：採自訂 GLM-5.4 License，允許使用、修改、再散布與販售；但年營收（含關係企業）超過 10 億美元、經營模型即服務（MaaS）的業者，商用前須通過 Z.ai 安全審查。這個門檻在釋出當天還從 100 億美元下修到 10 億美元。
- **API 價格不變**：每百萬 token 輸入 1.40 美元、快取輸入 0.26 美元、輸出 4.40 美元，與上一代 GLM-5.3 相同；不想自架的人可以直接用 API。
