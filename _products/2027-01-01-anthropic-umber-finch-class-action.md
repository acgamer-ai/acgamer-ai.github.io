---
title: "Anthropic 遭集體訴訟：Umber Finch 隱藏裝置檢查被告上法院"
date: 2027-01-01 04:00:00 +0800
visual: "Umber Finch 訴訟"
grad: "linear-gradient(135deg,#451a03,#991b1b)"
summary: "Claude Desktop 隱藏裝置檢查 Umber Finch 的爭議升級為法律戰：兩名訂閱用戶於 12 月 30 日在美國加州北區聯邦法院對 Anthropic 提起擬議集體訴訟（Boswell et al. v. Anthropic, PBC，案號 3:26-cv-17205），指控公司未經用戶同意、透過例行更新在用戶電腦上安裝檢查程式並回傳裝置資訊。訴狀提出 11 項主張，涵蓋隱私侵害、未授權電腦存取與詐欺性隱瞞等，要求損害賠償、返還利益，並禁止 Anthropic 使用蒐集資料連結帳號或限制存取。目前尚無集體資格認證、法院也未作出任何認定，Anthropic 尚未公開回應訴訟。"
why: "昨天本站報導 Anthropic 道歉並移除 Umber Finch，今天事件的下半場是：道歉不等於結案。當 AI 桌面程式能未經告知檢查用戶硬體，爭點就從公關變成「用戶條款到底授權了什麼」——這將影響所有 AI 公司做防濫用與裝置指紋的邊界。對一般 Claude 用戶，現階段不需採取行動（檢查已停用、資料刪除中），但若集體資格獲認證，12 月 15 至 27 日用過 Claude Desktop 的美國個人方案用戶都可能被納入。"
source: "Notebookcheck（12 月 31 日）"
source_url: "https://www.notebookcheck.net/Anthropic-hit-with-class-action-lawsuit-after-Claude-Desktop-secretly-scanned-users-PCs.1492758.0.html"
---

Anthropic 的 Umber Finch 事件從社群爭議走進法院。繼公司 12 月 29 日道歉、停用檢查並開始刪除資料後，12 月 30 日出現了第一件擬議集體訴訟。

## 訴訟內容

- **原告與法院**：德州與密西根州的兩名 Claude 訂閱用戶，由 Hall Attorneys 與 Cutter Law 代理，於加州北區聯邦地方法院提告，案號 3:26-cv-17205，訴狀長 56 頁。
- **核心指控**：Umber Finch 隨 Claude Desktop 例行更新進入用戶電腦，更新說明從未提及；程式在執行檢查前只向 Anthropic 伺服器請求許可，從未徵求電腦主人的同意。訴狀主張檢查可取得硬體識別碼、網路資訊與裝置設定，足以跨帳號辨識同一台電腦。
- **主張與請求**：共 11 項主張，包括隱私侵害、加州憲法隱私權、未授權電腦存取、詐欺性隱瞞與不公平競爭；要求陪審團審判、實際與懲罰性損害賠償、返還利益、經查證的資料刪除，並禁止 Anthropic 用這些資料連結帳號或限制存取。

## 擬議的集體範圍

- **Installation Class**：12 月 15 至 27 日期間，美國境內使用個人付費方案、電腦裝有含 Umber Finch 版本 Claude Desktop 的用戶，即使檢查從未實際執行。
- **Inspection Class**：同期電腦確實被檢查、回傳了機器識別碼與至少一項私人設定的 Free 與付費用戶。
- Team 與 Enterprise 帳戶、僅用瀏覽器／手機／API 的用戶不在範圍內。

## 目前狀態

這仍是訴狀階段的指控：集體資格尚未認證，法院未作出任何事實認定，Anthropic 也尚未公開回應。Anthropic 先前的說法是：檢查為防詐欺測試，觸及不到 10% 的個人帳戶，未讀取對話內容，程式碼範圍超出測試所需，公司已停用並刪除資料。接下來觀察重點是 Anthropic 是否主張依用戶條款強制仲裁，以及法院是否認證集體資格——前者若成立，案件可能根本進不了實質審理。
