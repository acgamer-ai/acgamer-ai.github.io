---
title: "Google Gemini Live Duplex 1：邊看、邊聽、邊說，不再等你講完才回話"
date: 2026-12-18 10:00:00 +0800
visual: "Gemini Live Duplex 1"
grad: "linear-gradient(135deg,#173a7a,#3b82c4)"
summary: "Google 12 月 16 日發表 Gemini Live 1 與首款全雙工模型 Gemini Live Duplex 1。Duplex 1 能同時看畫面、聽聲音並說話，會用「嗯哼」等回應表示在聽，也能主動插話糾錯；Live 1 則支援 70 多種語言與 2,000 多種聲音，兩者已可在 Google AI Studio 與 Live Interactions API 使用，快取輸入 token 有 95% 折扣。"
why: "語音 AI 從「一問一答」走向真人式的即時對話，語音代理、即時翻譯與陪練型應用的體驗門檻被重新定義。"
source: "Google 官方部落格"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
---

Google 於 12 月 16 日發表兩款即時語音模型：Gemini Live 1 與 Gemini Live Duplex 1，兩者共用升級自 Gemini 4 Live 的基礎，具備即時影像與螢幕理解能力。

## Duplex 1：全雙工對話

Duplex 1 是 Google 首款全雙工（full-duplex）模型，能同時看、聽、說：

- 你說話時它會以簡短回應表示正在聆聽，不會因為你插一句「對」就中斷思路。
- 它能主動插話，例如指出你剛說錯的地方，或在辯論與腦力激盪中即時反駁。
- 即使正在說話，它仍持續看著你的相機或螢幕畫面，可即時回應畫面變化。

Google 表示，Duplex 1 在 Artificial Analysis 的 Speech-to-Speech Index 登場即拿下第一，Live 1 排名第三；Duplex 1 以英文最佳化為主，支援 2,000 多種聲音。

## Live 1：大規模語音代理

Live 1 定位為正式環境用的語音代理引擎，支援 70 多種語言與 2,000 多種聲音，強化多語言任務完成率與執行多步驟工具呼叫時的自然敘述；它同時驅動 Gemini app 中 Gemini Live 的更新，已在行動版推出。

## 開放方式與成本

兩款模型皆可在 Google AI Studio 試用，並透過 Live Interactions API 開發。兩者都支援隱含內容快取，快取輸入 token 享 95% 折扣，有助於降低長時間多輪語音工作階段的成本。Google 表示，所有音訊串流都帶有難以察覺的 SynthID 浮水印，以利辨識 AI 生成語音。
