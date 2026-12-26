---
title: "螞蟻 inclusionAI 開放 Ling-3.3-flash 權重：560B 多模態 MoE、MIT 授權無營收門檻，567GB 下載"
date: 2026-12-26 04:00:00 +0800
visual: "Ling-3.3-flash Open Weights"
grad: "linear-gradient(135deg,#082f49,#0284c7)"
summary: "螞蟻集團的 inclusionAI 12 月 25 日在 Hugging Face 公開 Ling-3.3-flash 的開放權重，採 MIT 授權。模型 560B 總參數、每 token 約 25B 啟用、100 萬 token 上下文，支援文字、圖片與影片輸入；權重約 567GB，官方配方以 8 張 141GB 級 GPU 或 4 張 GB300 為主。inclusionAI 宣稱它在 Artificial Analysis 智慧指數達 41 分，比上一代 Ling-3.2-flash 高 11 分。"
why: "繼 GLM-5.4 與騰訊 Hy4.1 flash 之後，中國大廠聖誕週連續釋出旗艦級開放權重，Ling-3.3-flash 的差別在授權：MIT 授權沒有營收門檻、不用通過安全審查，商用條款比前兩款的自訂授權乾淨得多。代價是硬體——567GB 權重、多卡伺服器才跑得動，授權自由不代表部署便宜；基準數字也全是官方自測，且官方承認改過部分代理基準的題目與評分。"
source: "TSN（查核 Hugging Face 官方模型卡）"
source_url: "https://tsnmedia.org/inclusionai-ling-3-3-flash-open-weights/"
---

螞蟻集團的 inclusionAI 於 12 月 25 日在 Hugging Face 公開 Ling-3.3-flash 的開放權重（repo 12 月 24 日建立、模型卡 12 月 25 日上線），採 MIT 授權，沒有營收門檻、也不需通過額外安全審查即可商用。

## 規格

- **架構**：原生多模態 MoE，總參數 560B（架構表列 564B），每 token 約 25B 啟用；72 層混合線性架構，512 個路由專家、每 token 啟用 8 個加 1 個共享專家。
- **上下文與輸入**：100 萬 token（1,048,576），支援文字、圖片與影片輸入，輸出為文字。
- **下載與部署**：FP8 權重約 567GB、53 個分片；SGLang 已提供專用映像與部署配方，4 張 GB300 的配置經 SGLang 驗證，8 張 H200／B200 配方則尚未驗證。模型卡也提供 vLLM 啟動指令。多模態處理器需要 `--trust-remote-code`，部署者等於要執行 repo 附帶的程式碼。

## 表現（官方數字）

- inclusionAI 宣稱 Ling-3.3-flash 在 Artificial Analysis 智慧指數 v5.1.1 達 41 分，上一代 Ling-3.2-flash 為 30 分，同參數規模下高 11 分。
- 其他自測項目也全面上升，例如 Terminal-Bench-Science 從 19.1% 到 39.0%、AutomationBench-AA 從 64.4 到 78.7。
- **要注意的但書**：這些數字全是官方自測，尚無獨立複現；模型卡並承認改過部分代理基準——87 題 SkillsBench 中「改進」了 32 題（修評分標準、改題目說明與教材），108 題 Toolathlon 中改了 28 題（修執行環境、評分邏輯與參考答案）。改動對分數的影響，官方沒有說明。

## 定位

Ling-3.3-flash 是聖誕週第三款中國旗艦級開放權重，前面是 Z.ai 的 GLM-5.4 與騰訊的 Hy4.1 flash。它的賣點不在價格或體積，而在授權乾淨：MIT 授權讓企業可以直接下載、微調、販售建立在其上的產品。但 567GB 權重與多卡部署門檻擺在那裡，這是給有伺服器機隊的團隊的選項，不是單卡能跑的模型。
