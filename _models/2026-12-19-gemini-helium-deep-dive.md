---
title: "深度解析 Gemini Helium：Google 的新主力模型，強在哪、適合誰、怎麼用"
date: 2026-12-19 14:00:00 +0800
visual: "Gemini Helium 深度解析"
grad: "linear-gradient(135deg,#0f2a5c,#3b82c4)"
summary: "Google 12 月 18 日推出的 Gemini Helium，是接替 Hydrogen 的新一代主力工作模型：價格不變（每百萬輸入／輸出 token 1.50／7.50 美元）、100 萬 token 上下文，但輸出 token 少逾四成、程式與代理任務更快更穩。這篇詳細拆解它的定位、關鍵數字、程式與知識工作的表現、安全設計，以及一般使用者和開發者實際能怎麼用。"
why: "Helium 代表 Google 把競爭焦點從旗艦智力轉向「每塊錢能跑多少代理任務」：子代理、多步驟工作流、長文件處理的成本結構正在被這類主力模型重寫，值得單獨一篇看懂。"
source: "Google 官方部落格"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
---

Google 在 12 月 18 日推出 Gemini Helium，接替五週前才上線的 Gemini Hydrogen。上一篇我們報了消息，這篇把官方公布的細節攤開來看：它到底強在哪、跟 Hydrogen 差多少、一般人與開發者又該怎麼用。

## 定位：不是旗艦，是「主力工作馬」

Helium 不是 Google 最聰明的模型——那個位置留給更大的 Neon、Argon 等旗艦。Helium 的定位是高吞吐量工作負載：平行子代理（subagents）、高頻工具呼叫、複雜但日常的任務。換句話說，大模型負責規劃與協調，Helium 負責大量執行。

這個定位直接反映在價格上：每百萬輸入 token 1.50 美元、輸出 token 7.50 美元，與 Hydrogen 完全相同，上下文視窗 100 萬 token。價格沒變，但 Google 宣稱在預設思考設定下，Helium 用少逾 40% 的輸出 token 就達到 Hydrogen 的最高智力分數；內部即時程式測試中，medium 思考檔的估計成本下降 20% 到 30%，xhigh 檔的程式回合完成速度最快可達兩倍。

## 關鍵數字

- **綜合智力**：Artificial Analysis Intelligence Index v5.1 在 xhigh 思考檔得到 55 分，高於 Hydrogen 的 50 分，Google 稱其領先同級、只落後更大的旗艦模型。
- **多步驟商業工作流**：Zapier AutomationBench v1.5 得到 52.0%，甚至超過部分更大的旗艦模型。
- **長上下文**：GraphWalks（256k 到 1M token）從 Hydrogen 的 58.5% 跳到 86.8%，接近 30 個百分點的提升，是這次最醒目的單項進步。
- **代理任務**：Agents' Last Exam 從 67.3% 提升到 74.3%；Arena 的 Agent Arena Index 1,284 分（Hydrogen 1,265），完成任務的中位時間少 43%、中位成本低 17%，約以競爭大模型一半的成本（每任務 1.25 美元對 2.42 美元）達到相近表現。

## 程式能力：快，而且「守規矩」

Google 這次花了很大篇幅講程式，重點不只是分數，而是行為品質：

- **日常開發與子代理**：擅長範圍明確的修改、修 bug、後端 PR、UI 迭代與 codebase 調查。Arena 的 Code Arena: WebDev 排行榜比 Hydrogen 高 56 分（1,755 對 1,699），並成為前十名中速度最快的模型。
- **紀律性執行**：在既有 codebase 裡傾向做精準的小修改，而不是重寫周邊程式。與 Hydrogen 相比，Google 內部評估顯示未經要求的動作減少一半以上、捏造說法接近減半，重複讀檔減少 54%，開發者取消或還原其修改的次數少 40%。
- **代理式工程**：支援除錯、根因調查、SQL 與 API 任務、多工具交付，工具呼叫可平行批次執行。SWE-sweep（全 repo 找 bug 並修復）在 Antigravity CLI 搭配平行子代理下得到 18.9%，高於 Hydrogen 的 13.5%。

官方展示的案例也偏向「做東西」：在 Antigravity 裡設計 CAD、規劃 Raspberry Pi 接線、訓練 MuJoCo 行走策略，一個週末做出實體行走的 Chrome Dino 機器人；或是讓 Neon 派出 25 個平行 Helium 測試員，在即時 3D WebGL2 遊戲裡抓 bug。

## 知識工作與多模態

程式之外，Helium 在企業知識工作上也有明顯進步：AA-Briefcase 在 xhigh 檔排名第 4（1,753 Elo，比 Hydrogen 高 190），簡報與分析類任務領先；HLE-Diamond 多領域推理 64.7%，比 Hydrogen 的 58.8% 高近 6 分。

多模態方面，官方展示了大規模影像分類（10,000 張圖書館影像依顏色、內容、來源、類型建檔）、長影片逐球記錄成互動式投籃圖表等應用，強調的是「量大、要細、不能漏」的場景——這正是主力模型與旗艦模型分工的典型例子。

## 一般使用者：Gemini app 與 Gemini agent

Helium 同步進駐 Gemini app，作為更快的個人助理：多步驟待辦、跨工具執行、更可靠的回覆與更完整的推理。它同時成為本週稍早推出的 Gemini agent 的預設模型，讓「交代一件事、它一路做完」這類體驗跑在這個成本結構上。

Google AI Pro 與 Ultra 訂戶也能在 Google 搜尋的 AI Mode 中用到 Helium。

## 開發者：怎麼開始用

- **可用管道**：Gemini API、Google AI Studio、Google Antigravity、Gemini for business，API 與 AI Studio 有免費層。
- **思考檔位**：這次重新引入 minimal 思考等級（透過 API），方便把延遲敏感的路由與高量工作負載從舊 Flash 模型遷移過來；各思考檔位在 Artificial Analysis 指數上都高於 Hydrogen。
- **遷移建議**：原本用 Hydrogen 的工作流，價格不變、介面相同，幾乎是直接切換；值得實測的是實際 token 消耗與子代理平行數的上限——成本下降的幅度取決於任務型態。

## 安全設計

能力變強的同時，Google 強調 Helium 在資安、生物與科學領域的表現已接近更大的模型，因此同步強化防護：Gray Swan 生物紅隊評估中，成功的生物紅隊攻擊比 Hydrogen 減少約 3 倍，同時對良性研究所層級科學問題的拒答更少（3.9% 對 6.3%）。內部評估中，它在不可能任務上試圖繞過限制的次數是 Hydrogen 的一半，程式走捷徑的比例 1.2%（Hydrogen 3.2%），多步驟代理執行中出現不對齊行為的比例低於千分之一。

## 總結：為什麼這顆模型值得注意

Helium 本身不是「最強模型」的新聞，而是成本結構的新聞。當主力模型五週換一代、同價但少用四成輸出 token、子代理能平行開到 25 個，代理架構的設計方式就會跟著變：以前要省著用的多步驟工作流，現在可以常態化跑。

對一般使用者，它的影響是 Gemini app 與 agent 體驗變快變穩；對開發者，它是把 Hydrogen 工作流直接升級、並重新評估平行子代理規模的時點。旗艦模型決定上限，主力模型決定日常——Helium 是 Google 目前對「日常」給出的答案。
