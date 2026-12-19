---
title: "Google Gemini Helium 上線：同價接替 Hydrogen，輸出 token 少逾四成"
date: 2026-12-19 06:00:00 +0800
visual: "Gemini Helium"
grad: "linear-gradient(135deg,#173a7a,#3b82c4)"
summary: "Google 12 月 18 日推出 Gemini Helium，接替五週前才上線的 Gemini Hydrogen，主打高吞吐量、平行子代理與複雜日常任務。定價與 Hydrogen 相同：每百萬輸入／輸出 token 為 1.50／7.50 美元，100 萬 token 上下文；Google 稱預設設定下輸出 token 減少逾 40%，Artificial Analysis Intelligence Index v5.1 在 xhigh 檔得到 55 分，高於 Hydrogen 的 50 分。已在 Gemini API、AI Studio、Antigravity、Gemini app 等全面推出，API 與 AI Studio 有免費層。"
why: "主力工作模型五週就換代、同價但實際任務成本再降，代表代理時代的競爭焦點從「最聰明」轉向「每塊錢能跑多少子代理」；用 Hydrogen 的開發者幾乎是無痛升級。"
source: "Google 官方部落格"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/?utm_source=deepmind.google&utm_medium=referral&utm_campaign=gdm&utm_content="
---

Google 於 12 月 18 日推出 Gemini Helium，定位為高速、高效率的主力模型，專為高吞吐量工作負載、平行子代理（subagents）與複雜日常任務設計，接替 11 月 12 日才推出的 Gemini Hydrogen。

## 重點

- **價格不變，成本更低**：每百萬輸入 token 1.50 美元、輸出 token 7.50 美元（含思考 token），與 Hydrogen 相同，上下文視窗 100 萬 token。Google 表示預設推理設定下輸出 token 減少逾 40%，實際任務成本因此下降。
- **效能提升**：Artificial Analysis Intelligence Index v5.1 在最高 xhigh 思考檔得到 55 分，高於 Hydrogen 的 50 分；Google 稱其在程式、代理任務與長文件上都優於 Hydrogen，延遲也更低。
- **子代理定位**：Helium 被設計成在更大模型（如 Gemini 4 Neon）之下平行執行的小任務執行者，處理 scoped edits、修 bug、後端 PR、UI 迭代與 codebase 調查等高頻工具呼叫。
- **全面上線**：Gemini API、Google AI Studio、Google Antigravity、Gemini for business、Gemini app，以及 Google AI Pro／Ultra 訂戶在搜尋 AI Mode 中都可使用；API 與 AI Studio 提供免費層，模型 ID 為 `gemini-helium`。

## 為什麼重要

旗艦模型之外，「便宜、快、能大量平行跑」的主力模型正在成為代理架構的成本關鍵。Helium 同價換代、五週更新一次的節奏，也顯示 Google 把這條產品線的迭代速度拉到極快；仍在用 Hydrogen 的工作流，值得直接切換測試實際 token 消耗。
