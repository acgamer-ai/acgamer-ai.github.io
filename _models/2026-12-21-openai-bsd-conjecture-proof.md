---
title: "OpenAI 宣稱攻克千禧年大獎難題 BSD 猜想：896 頁證明、Lean 形式化檢查通過，但尚未同行評審"
date: 2026-12-21 05:00:00 +0800
visual: "BSD Conjecture"
grad: "linear-gradient(135deg,#101828,#0e7490)"
summary: "OpenAI 12 月 19 日在公開數學倉庫放出四份由未公開內部模型產生的手稿，其中主論文長達 896 頁，宣稱證明了千禧年大獎難題之一的 Birch and Swinnerton-Dyer 猜想（秩的形式）：每個有理數上的橢圓曲線，其秩等於 L 函數在 s=1 的零點階數。附帶的 Lean 形式化證明已被 MIT 數學家 Andrew Sutherland 獨立重跑、檢查全數通過；但手稿尚未同行評審，Clay 數學研究所仍把此題列為未解。"
why: "千禧年大獎難題是數學界懸賞百萬美元的七道題目，過去 25 年只解出一道。如果這份證明站得住，AI 就不只是輔助研究，而是第一次獨立攻下人類頂級難題；Lean 形式化讓「檢查」可以由程式完成，也改變了證明被驗證的方式。不過在同行評審與 Clay 認定之前，它仍是「宣稱」，不是定論。"
source: "Papex（整理 OpenAI 公開手稿與驗證紀錄）"
source_url: "https://papex.org/blog/birch-swinnerton-dyer-conjecture-openai-proof-claim"
---

OpenAI 於 12 月 19 日把四份數學手稿放進公開倉庫，宣稱由未公開的內部模型產生，其中主論文「On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ」長達 896 頁。

## 重點

- **宣稱證明的是秩的形式**：對每個有理數上的橢圓曲線，曲線的秩等於其 L 函數在 s=1 的零點階數——這正是 Clay 數學研究所千禧年大獎題目的表述。更強的完整公式（首項係數的精確值）一般情況仍未解，OpenAI 自己的手稿也明說這點。
- **附 Lean 形式化證明**：手稿同時附上 Lean 4 形式化版本，每一步邏輯都可由程式檢查；要證明的命題陳述取自 Google DeepMind 的 Formal Conjectures 開源專案，不是 OpenAI 自己寫的版本。
- **已有獨立檢查通過**：MIT 橢圓曲線專家 Andrew Sutherland 已在隔離機器上獨立重跑形式化證明，報告檢查全數通過。
- **但還不是定論**：手稿尚未同行評審，OpenAI 把倉庫內容定位為「原始研究資料」而非定稿論文；Clay 數學研究所目前仍把 BSD 猜想列為未解，百萬美元獎金也未頒出。

## 為什麼重要

這是 AI 宣稱攻克的第二道千禧年難題級別的題目，也是第一次附上可由程式逐行驗證的形式化證明——驗證不再需要人類讀完 896 頁。接下來數學界對手稿論證與形式化定義的審查，將決定這是歷史性突破，還是又一次「宣稱證明」；在那之前，正確的說法是：OpenAI 宣稱證明，檢查初步通過，定論未定。
