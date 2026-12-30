---
title: "Google 公開聖誕入侵：攻擊者複製 Gemini 4 Hydrogen 與 Carbon 程式碼，Alphabet 向 SEC 申報"
date: 2026-12-30 06:00:00 +0800
visual: "Gemini 程式碼遭竊"
grad: "linear-gradient(135deg,#450a0a,#b91c1c)"
summary: "Google 12 月 29 日公開，12 月 24 至 25 日有攻擊者利用涉及員工憑證的漏洞，進入一個獨立的雲端測試環境，複製了 Gemini 4 Hydrogen 與 Gemini 4 Carbon 某些版本的程式碼。Google 稱已封鎖存取，沒有模型遭竄改、內部人員涉入，或客戶、用戶、訓練資料遭未授權存取的跡象，也未發現攻擊者觸及未發布模型；母公司 Alphabet 同日向美國證券交易委員會（SEC）申報重大資安事件，Google 正與執法機關調查。"
why: "這是前沿 AI 實驗室罕見公開承認模型程式碼被複製走，而且不是傳聞：Google 自己發文、Alphabet 還向 SEC 申報。被拿走的是已廣泛提供版本的程式碼，Google 也未說權重是否包含在內，嚴重程度的關鍵正卡在這個未說清的範圍。對一般用戶，產品照常運作、資料據稱未受影響；對整個產業，這等於證實模型本身已是國家級與組織級攻擊者的主要目標，憑證與測試環境的隔離不再是後勤問題。"
source: "The Hindu 轉 Reuters（12 月 29 日，整理 Google 官方部落格）"
source_url: "https://www.thehindu.com/sci-tech/technology/google-reports-cyber-intrusion-says-attacker-copied-code-from-two-gemini-ai-models/article71870178.ece"
---

Google 於 12 月 29 日公開一起發生在聖誕假期的入侵：12 月 24 至 25 日，攻擊者利用涉及員工憑證的漏洞，進入一個獨立的雲端測試環境，取得 Gemini 4 Hydrogen 與 Gemini 4 Carbon 某些版本的程式碼副本。母公司 Alphabet 同日向美國證券交易委員會（SEC）申報，列為重大資安事件。

## Google 說了什麼

- **被拿走的**：兩個已廣泛提供之模型的某些版本程式碼。Google 全文只說「程式碼」，沒有說明是否包含模型權重。
- **沒被碰的**：Google 稱沒有模型遭竄改、內部人員涉入，或客戶、用戶、訓練資料遭未授權存取的跡象；也未發現攻擊者觸及其他模型，包括未發布的下一代產品。
- **處置**：安全團隊已封鎖攻擊者對該測試環境的存取，產品與營運照常，Google 正與執法機關合作調查並追查攻擊者身分。

## 還不知道的

Google 沒有公布入侵何時被發現、財務影響、攻擊者來源，也沒有交代漏洞的具體形式。換句話說，外界目前能確認的是「程式碼被複製」這件事本身，以及 Google 對影響範圍的說法；被複製的程式碼到底能讓攻擊者做到什麼程度，仍取決於未公開的細節。

Google 同時表示，近來已看到多起試圖存取、蒸餾或外洩 Google 與其他 AI 公司模型程式碼的嘗試，並稱其以自動偵測、反蒸餾抽樣與快速封帳等方式反制。
