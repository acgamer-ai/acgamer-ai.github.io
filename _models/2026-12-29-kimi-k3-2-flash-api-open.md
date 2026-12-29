---
title: "Kimi K3.2 Flash API 正式開放：五檔推理強度，輸入每百萬 token 0.30 美元"
date: 2026-12-29 05:00:00 +0800
visual: "Kimi API"
grad: "linear-gradient(135deg,#111827,#0f766e)"
summary: "Moonshot AI 12 月 28 日在 Kimi 開放平台正式開放 Kimi K3.2 Flash 的 API，兌現 12 月 22 日發表時「未來幾週開放」的承諾。價格維持公布數字：每百萬 token 輸入 0.30 美元、輸出 1.20 美元、快取輸入 0.006 美元，100 萬 token 上下文全程同價。API 提供 low、medium、high、xhigh、max 五檔推理強度，思考模式恆開，預設值是最高的 max。開放權重仍未釋出，參數規模與授權也尚未公布。"
why: "發表和能用是兩回事：12 月 23 日本站報導時，K3.2 Flash 的價格只是預告，API 還不能實際付費呼叫。現在開發者能直接把 100 萬上下文、多模態輸入的便宜模型接進自己的產品，平行子代理與大量文件處理的成本才算真的落地。要注意預設推理強度是 max，不調參數就可能比預期慢又貴；權重未開也代表目前只能依賴 Moonshot 的服務。"
source: "Times of AI（12 月 28 日更新，整理 Moonshot API 文件與 IT之家報導）"
source_url: "https://timesof.ai/2026/12/moonshot-launches-kimi-k3-2-flash"
---

Moonshot AI 於 12 月 28 日在 Kimi 開放平台正式開放 Kimi K3.2 Flash 的 API。這款家族首款 Flash 模型 12 月 22 日發表時只先進了 Kimi 自家網站、App、Kimi Work 與 Kimi Code，API 與開放權重都說要等未來幾週；如今 API 先到。

## 價格與規格

- **價格**：每百萬 token 輸入 0.30 美元、輸出 1.20 美元、快取輸入 0.006 美元（比未快取便宜 98%）；中國平台報價為輸入 2 元、輸出 8 元、快取輸入 0.04 元。
- **上下文**：100 萬 token，全長同價，不因拉長上下文加價。
- **輸入**：文字、圖片與影片。
- **推理強度**：low、medium、high、xhigh、max 五檔可調，思考模式恆開，預設為 max。
- **門檻**：帳戶需有可用餘額，最低儲值 1 美元。

## 還沒到的部分

開放權重仍未釋出，Moonshot 的 Hugging Face 頁面截至 12 月 28 日沒有這個模型的權重，參數規模與授權條款也未公布。換句話說，現在能做的是付費呼叫 API，還不能自己下載部署。
