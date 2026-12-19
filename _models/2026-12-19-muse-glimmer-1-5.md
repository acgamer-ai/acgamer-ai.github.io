---
title: "Meta 開源 Muse Glimmer 1.5：30B 本地代理模型，單張消費級 GPU 就能跑"
date: 2026-12-19 04:00:00 +0800
visual: "Muse Glimmer 1.5"
grad: "linear-gradient(135deg,#1b2a6b,#4a6cf7)"
summary: "Meta 12 月 18 日以 Apache 2.0 授權開源 Muse Glimmer 1.5：30B 參數的密集多模態模型，主打在 Mac 或單張消費級 GPU 的 PC 上本地執行代理與程式任務，支援文字、影像、影片輸入與約 100 萬 token 上下文。同步釋出 INT4／NVFP4 量化版與開源本地推理引擎 muse-inference；Artificial Analysis 給出 Intelligence Index v5.1 的 31 分，稱其為 40B 以下開放權重模型的最高分。"
why: "Apache 2.0＋單卡可跑＋代理能力大幅躍升，讓「本地常駐代理」從玩家玩具變成可商用的選項；不想把螢幕與文件送上雲端的人，第一次有夠強的本地大腦可用。"
source: "Meta Research 官方公告"
source_url: "https://research.meta.ai/blog/muse-glimmer-1-5"
---

Meta 於 12 月 18 日推出 Muse Glimmer 1.5，一款 300 億參數（30B）的密集多模態語言模型，採 Apache 2.0 授權開放權重，定位為「本地代理模型」：在 Mac 或配備單張消費級 GPU 的 PC 上，就能處理複雜程式任務、多步驟代理工作流與知識工作，不需要網路連線。

## 重點

- **本地優先的完整配套**：全精度權重已上 dev.meta.ai 與 Hugging Face，另有 INT4、NVFP4 兩種量化版與 DFlash-2 草稿模型；Meta 同步開源本地推理引擎 `muse-inference`（支援 Apple Silicon、NVIDIA、AMD GPU），並支援 llama.cpp、ExecuTorch、vLLM、SGLang 與 TorchTitan 微調。
- **多模態＋長上下文**：接受文字、影像與影片輸入，輸出文字，上下文約 100 萬 token；量化權重加上 4-bit KV cache 量化後，32GB 記憶體即可容納百萬 token 上下文，足以塞下大型 codebase 與長對話歷史。
- **效率宣稱**：Meta 表示 Glimmer 1.5 以更短的推理軌跡、更少的工具呼叫完成任務；Artificial Analysis 在 Intelligence Index v5.1 給出 31 分，稱其為 40B 參數以下開放權重模型的最高分，高於 Qwen4 35B A3B 的 24 分，甚至超越部分約 1 兆參數的開放模型。
- **授權寬鬆**：Apache 2.0 允許商用、微調與修改，無營收門檻；但 Meta 也提醒，開放權重意味著內建防護可被微調移除，修改版的評測結果不保證與原版相同。Meta 目前未在自家 API 上架此模型，託管價格由第三方決定。

## 為什麼重要

過去本地模型常在「跑得動但不夠聰明」與「夠聰明但跑不動」之間二選一。Glimmer 1.5 把代理級能力壓進單卡可跑的體積，又用最寬鬆的授權釋出，等於把常駐桌面代理、私有文件處理與離線程式助手的主戰場，正式搬到用戶自己的機器上。
