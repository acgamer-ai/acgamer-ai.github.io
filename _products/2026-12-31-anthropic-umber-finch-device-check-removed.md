---
title: "Anthropic 移除 Claude 隱藏裝置檢查 Umber Finch：未告知用戶蒐集硬體序號，資料刪除中"
date: 2026-12-31 05:00:00 +0800
visual: "Umber Finch"
grad: "linear-gradient(135deg,#451a03,#b45309)"
summary: "Anthropic 承認 Claude Desktop 在 12 月 15 至 27 日對不到 10% 的 Free、Pro、Max 與 Ultra 帳戶進行未公開的裝置指紋檢查（代號 Umber Finch），蒐集機器 ID、硬體序號、安全晶片公鑰等識別碼（在裝置上雜湊後送出），報告還可能含硬體與安全狀態、地區設定、是否經 VPN／代理連線等資訊，目的是辨識批量製造假帳號轉售的行為。Anthropic 12 月 29 日公開道歉，稱檢查範圍超出原定測試，已對所有用戶停用、正在刪除蒐集的資料（法律要求保留者除外）；更新 Claude Desktop 至 20.3155.2（穩定通道）可移除殘留程式碼，iOS 與 Android 的類似檢查也已停用，待後續更新移除程式碼。"
why: "Anthropic 一向以安全與透明自居，這次卻在未告知用戶的情況下，讓桌面程式蒐集硬體層級的識別碼，被外部開發者逆向發現後才道歉下線。對一般用戶，現在要做的是更新 Claude Desktop，資料刪除不需自己申請；但刪除是否完成、自己是否在測試名單內，外界無從驗證。對整個產業，這顯示防濫用與帳號農場的壓力，已讓 AI 公司走到裝置指紋這一步，而「先做再說」的測試方式，代價是用戶信任。"
source: "CryptoSlate（12 月 30 日，整理 Anthropic 說明與 Addy Osmani 道歉文）"
source_url: "https://cryptoslate.com/claude-collected-hardware-serial-numbers-and-vpn-information-in-fraud-detection-tests/"
---

Anthropic 正在刪除一項為期 13 天的防詐欺測試所蒐集的裝置資料，並從 Claude 應用程式中移除相關程式碼。這項未公開的裝置指紋檢查代號 Umber Finch，是被外部開發者發現後才曝光。

## 測試做了什麼

- **時間與範圍**：12 月 15 至 27 日，觸及不到 10% 使用 Claude Desktop 的 Free、Pro、Max 與 Ultra 帳戶；Team、Enterprise、API 帳戶與終端機版 Claude Code 據稱不在範圍內，但若在公司電腦上登入個人帳戶，仍可能被納入。
- **蒐集內容**：機器 ID、硬體序號、安全晶片公鑰等識別碼，Anthropic 稱這些識別碼在裝置上先雜湊才送出；報告還可能包含硬體與安全細節、地區設定、是否經 VPN 或代理連線、是否遠端存取、裝置是否由雇主或學校管理等。
- **目的**：辨識批量製造假帳號、轉售給被停權者或不支援地區用戶的行為。
- **Anthropic 的界線說法**：檢查沒有讀取對話、文件或用戶輸入的任何內容，但公司承認程式碼能存取的資訊多於測試實際蒐集的範圍。

## 道歉與處置

Anthropic 的 Addy Osmani 12 月 29 日在 X 上道歉，稱裝置指紋程式碼超出了測試原定範圍，檢查已對所有用戶停用，團隊將加強上線前審查，未來防詐欺測試也會說得更清楚。

- **移除程式碼**：Claude Desktop 穩定通道更新至 20.3155.2 可移除已停用的程式碼；除 Linux 或組織管理更新的情況外，程式會自動更新。
- **資料刪除**：Anthropic 稱刪除進行中，不需用戶申請，法律要求保留者除外；但目前無法確認刪除是否已完成，也無法得知個別帳戶是否曾被納入。
- **手機版**：iOS 與 Android 的類似檢查也已停用，相關資料刪除中，程式碼將在後續更新移除。

另外 Anthropic 提醒，電腦上出現名為 Umber Finch 的檔案，本身不能證明檢查曾執行或資料曾被蒐集；依其說法，該檔案是在程式向伺服器詢問是否可執行檢查時建立的。
