---
title: "OpenAI 發表 GPT-6.2 Cyber：能串漏洞鏈、直接修韌體，只給受審核的安全團隊"
date: 2026-12-22 04:00:00 +0800
visual: "GPT-6.2 Cyber"
grad: "linear-gradient(135deg,#111827,#7f1d1d)"
summary: "OpenAI 12 月 21 日發表資安專用模型 GPT-6.2 Cyber，稱它是自家找漏洞、修漏洞、再紅隊測試自己修補的最強模型。在 ExploitBench Plus 測試中，它在 82.7% 的案例達成 Chrome renderer 任意程式碼執行，高於 Gemini Titanium 的 63.5% 與 Claude Mythos 5.2 的 36.5%。模型只開放給部分 Daybreak Red 客戶（含 Amazon Bedrock），一般使用者用不到。"
why: "這款模型能在沒有原始碼的情況下分析編譯好的軟體與韌體、串起多個漏洞拿到 root 權限，還能直接修 binary 並自己測試——攻防兩端同時被 AI 拉高。對軟體與裝置廠商，出貨前用 AI 掃最終成品變成可行；但同樣的能力若落入攻擊者手中，修補窗口會被壓縮，所以 OpenAI 只給受審核的防禦方。"
source: "The Register"
source_url: "https://www.theregister.com/security/2026/12/21/gpt-62-cyber-is-really-good-at-make-me-root-exploit-chains/"
---

OpenAI 於 12 月 21 日發表 GPT-6.2 Cyber，一款資安專用模型。OpenAI 稱它是自家「找漏洞、修相關 bug、再紅隊測試自己修補穩健性」的最強模型。

## 重點

- **測試成績**：在 ExploitBench Plus 上，GPT-6.2 Cyber 在 82.7% 的案例達成 Chrome renderer 任意程式碼執行；對照組 Gemini Titanium 為 63.5%、Claude Mythos 5.2 為 36.5%，而且 GPT-6.2 Cyber 用的輸出 token 不到 Gemini 模型的五分之一（數字為 OpenAI 公布）。
- **能串漏洞鏈**：OpenAI 表示，模型分析了一家未具名廠商的網路安全設備韌體，串起核心與使用者空間共六個漏洞，讓遠端攻擊者不需憑證就拿到 root 權限；許多任務幾乎不需要人類介入，也常沒有原始碼或可用的開發環境。
- **能直接修**：模型能找出編譯好軟體與韌體中的漏洞、直接修補 binary，甚至在實體裝置或自己建的模擬器上測試修補；有時還會自己建模擬器來跑韌體、重現漏洞。
- **只給受審核團隊**：GPT-6.2 Cyber 只開放給部分 Daybreak Red 客戶（含透過 Amazon Bedrock）——Daybreak Red 是給獲授權做攻擊性安全工作的客戶的早期存取計畫。所有 Daybreak Red 客戶同時能用拒答較少的 GPT-6.3 Astra；更多 Daybreak Blue 個人與公司則可測試拒答較少的 GPT-6 Astra 與 GPT-6.1 Sol 做防禦工作。
- **密碼學防護**：因模型密碼學能力大幅進步，OpenAI 在各模型加上防護，限制被濫用來破解廣泛使用的密碼學；公司也承認這可能妨礙正當數學研究。

## 為什麼重要

過去找漏洞靠人力、修漏洞靠原始碼；GPT-6.2 Cyber 展示的是「只給成品 binary 也能攻、也能修」的 AI。對開發者，這代表出貨前掃描含第三方函式庫與專有韌體的最終成品成為可能；對整個產業，攻防能力同時跳升，誰先拿到這種模型、修補速度多快，將直接決定安全差距——而這正是 OpenAI 把它鎖在受審核防禦方手中的原因。
