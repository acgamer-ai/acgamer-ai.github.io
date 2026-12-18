---
title: "Mistral 5 Nano 與 Flash 開放權重預覽：小模型單卡可跑，API 價格壓到每百萬 token 0.105 美元起"
date: 2026-12-18 12:00:00 +0800
visual: "Mistral 5"
grad: "linear-gradient(135deg,#7a2a06,#e07b1f)"
summary: "Mistral 與 NVIDIA 合作推出開放權重的 Mistral 5 Nano（95B 總參數、7B 啟用）與 Flash（422B 總參數、24B 啟用）預覽版。Nano 可在單張 NVIDIA Hopper GPU 上運行；API 預覽價 Nano 每百萬輸入／輸出 token 為 0.105／0.30 美元，Flash 為 0.21／0.60 美元，採修改版 MIT 授權。"
why: "開放權重模型同時把效能、體積與價格往下壓，自架與私有部署的門檻再降一截；大型模型託管商與大企業則需注意授權限制。"
source: "Mistral AI 官方公告"
source_url: "https://mistral.ai/news/mistral-5/"
---

Mistral AI 於 12 月 17 日宣布 Mistral 5 家族的預覽版，包含 Mistral 5 Nano 與 Mistral 5 Flash，兩者皆為開放權重模型，並與 NVIDIA 及 Nemotron Coalition 合作預訓練、由 Mistral 後訓練。

## 兩款模型的定位

- **Mistral 5 Nano**：95B 總參數、每次啟用約 7B，官方稱其體積約為一般前沿模型的十分之一，可在單張 NVIDIA Hopper GPU 上運行。
- **Mistral 5 Flash**：422B 總參數、每次啟用約 24B，官方稱效能可與 DeepSeek、GLM、Qwen 的最新模型相比，體積則小得多；在 Artificial Analysis Intelligence Index 得到 40.4 分，兩款模型合計佔開放權重模型前五名中的兩個位置。

## 價格與授權

API 預覽價格（每百萬 token）：

- Nano：輸入 0.105 美元、快取輸入 0.0125 美元、輸出 0.30 美元。
- Flash：輸入 0.21 美元、快取輸入 0.025 美元、輸出 0.60 美元。

權重可在 Hugging Face 下載，也可透過 Mistral 平台與 OpenRouter 使用，付費版 Mistral Vibe 用戶亦可試用。授權為 Mistral Ecosystem Open-Weight 5（修改版 MIT）：一般使用免費，但靠模型託管獲利的業者與大型企業需另行取得授權；測試與基準評測則明確允許。

## 其他重點

Mistral 表示，Flash 在其內部以 200 個已合併 PR 構成的程式任務評測中解出 77%，高於 Mistral Large 4 的 60%。Nano 在資安防禦任務上表現突出，同時對惡意任務的拒絕率很高；合法的紅隊與滲透測試則需透過需身分審核的 Cyber Program 申請。兩款目前皆為預覽版，官方表示後續還會改進。
