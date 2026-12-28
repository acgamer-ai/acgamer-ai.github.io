---
title: "Vercel AI Gateway 推出 Auto Routing 公開 beta：傳 vercel/auto 就自動挑模型，還會顧 prompt cache"
date: 2026-12-28 04:00:00 +0800
visual: "vercel/auto"
grad: "linear-gradient(135deg,#111827,#6d28d9)"
summary: "Vercel 12 月 26 日在 AI Gateway 推出 Auto Routing 公開 beta：開發者只要把模型 ID 寫成 vercel/auto，背後的決策模型 vercel/decision 會先把請求分成 Light、Standard、Advanced、Frontier 四種難度，再路由到「剛好夠用」且價格較低的模型。無路由加價，付的是實際服務模型的標準 token 費率，外加決策呼叫本身的費用。關鍵設計是顧及 prompt cache：對話的 cache 還熱著時，不會為了省錢把對話搬到便宜模型、害上下文全部重算。"
why: "「每個請求都用最強模型」是 AI 應用最常見的浪費，自動路由想把選模型這件事從開發者手上拿走。Vercel 這版的賣點不在挑便宜，而在挑得不笨：它把 cache 成本算進價格——多輪對話與代理工作流程裡，一句「好，繼續」可能背著幾萬 token 的上下文，搬家重算反而更貴。限制也要看清：目前是 beta、不支援自帶金鑰（BYOK）、只支援 HTTP 文字請求，且決策呼叫本身要收費，省多少要看實際流量分布。"
source: "The AI Signal（12 月 27 日報導，Vercel 12 月 26 日 changelog）"
source_url: "https://theaisignal.dev/posts/vercel-auto-routing-beta"
---

Vercel 於 12 月 26 日在 AI Gateway 推出 Auto Routing 公開 beta。開發者不必再為每個請求指定模型，只要把模型 ID 寫成 `vercel/auto`，Gateway 就會自動挑選。

## 怎麼挑

- 決策模型 `vercel/decision` 先把請求評為四種難度：Light、Standard、Advanced、Frontier；它本身不回答問題。
- Gateway 會先剔除無法服務該請求的模型與供應商（例如上下文上限不夠、被團隊管控排除），再依能力優先、cache 調整後價格次之排序；便宜模型若能滿足該難度，就會勝出。
- 難度愈接近 Frontier，價格權重愈低；到 100% 時只看能力。工具呼叫之後的短回覆（例如「好，繼續」）會依它批准的工作內容評級，不會被當成簡單請求。
- 候選模型來自依基準分數精選的名單，會隨新模型推出更新，儀表板可看目前陣容。

## 為什麼顧 cache 是重點

Vercel 舉的例子是程式代理：一個簡單的後續請求，可能背著幾萬 token 已讀的檔案與對話歷史。若路由器把這種請求搬到沒有熱 cache 的便宜模型，新供應商就得把整段上下文重算一次，省下的單價可能被重算成本吃掉。

因此 `vercel/auto` 預設開啟自動 caching 並使用 session affinity，把對話釘在原本服務它的模型與供應商上；cache 還熱著時，即使有更便宜的模型能處理，也不搬家，只有當更強模型的能力收益大於失去 cache 的成本時才升級。cache 過期後，下一則用戶訊息會重新評級，可以改派給任何符合資格的模型，包括更便宜的。

## 費用與限制

- **無路由加價**：付實際服務模型的標準 token 費率，外加決策呼叫 `vercel/decision` 本身的費用（有跑才收）。
- 支援 AI SDK 6 以上，以及 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages API；AI SDK 5 的請求會被拒絕。
- **不支援 BYOK**（自帶金鑰），用的是 Vercel 的供應商憑證；只支援 HTTP 文字請求，批次工作與 WebSocket 不支援。
- 決策模型一律跑在零資料保留（ZDR）、不用於訓練的供應商上；實際服務的模型則依團隊的允許清單與保留設定。
- Vercel 自己也提醒：若每個請求必須用同一個模型（例如評測、要求可重現輸出），就直接指定模型，不要用自動路由。

用戶還可以用自然語言即時調整路由，例如說「Use your smartest model」切到最強的候選模型、「Switch to a lower intelligence model」降一階、「Go back to auto」回到自動；但不能直接指定某個模型名稱。
