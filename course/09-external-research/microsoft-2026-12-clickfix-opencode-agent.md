# 微軟威脅情報團隊《ClickFix campaign targets crypto users with AI coding agent》（2026-12）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[ClickFix campaign targets crypto users with AI coding agent](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/) ｜ 整理日期：2026-12-14
>
> 證據邊界：本篇核對微軟官方該篇原文（含完整攻擊鏈分段敘述、OpenCode 封裝器與遠端提示機制、惡意擴充功能的能力清單、持續化機制、緩解與偵測指引、Defender 偵測名稱表、五段 Defender XDR 獵捕查詢、IOC 表與 MITRE ATT&CK 技術清單），並核對四則第三方轉述（CSO Online、GBHackers、Windows Report 等，見第 9 節）。本教材**未取得**：惡意擴充功能或安裝程式的樣本、OpenCode 側或模型供應商側的任何請求紀錄、受害者身分與受害規模、行為者歸因、該活動的起訖時間，以及任何受害者端鑑識報告。本教材**不轉錄**可操作的攻擊內容：原文的 PowerShell 安裝流程、Chrome DevTools Protocol 操作序列與 Secure Preferences 的 HMAC 重算手法，本教材只描述其**目的與偵測意義**，不重述可直接複製執行的步驟；五段獵捕查詢屬防禦用途，只摘要其偵測邏輯與前提。IOC 一律保留原文 defang 格式抄錄，全程未對任何指標連線、解析或查詢。第 4、5、8、10 節的對照與分析是本教材分析，不是原文陳述。

## 1. 一頁速覽

- **學習目標：這是本模組目前唯一一篇「攻擊者把一個正當的 AI 編碼代理裝進受害者電腦、當成惡意程式執行引擎」的完整個案。**不是竊取模型存取（[LLMJacking](gtig-2026-11-llmjacking.html)），不是冒名套件（[假冒 Claude Code 套件與 SSH 後門](microsoft-2026-10-claude-code-branded-extension.html)），也不是攻擊者自己主機上的攻擊框架（[ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)）。本篇的代理**跑在受害端**，由攻擊者遠端下任務。
- 2026-12-08 發布，Research 分類，掛名作者 **Sagar Patil**（Principal Security Researcher）、**Ric Robielos** 與 Microsoft Security Research。**原文未指名任何行為者代號**，連 Storm-#### 都沒有給，全文只稱「the attacker」。
- **入口是 ClickFix**：一個假 reCAPTCHA 頁面（宣稱提供加密貨幣行情），要求使用者按 Win+R、Ctrl+V、Enter，把剪貼簿裡的指令貼進「執行」對話框。這是 2025 年起已被充分記載的社交工程技法，**本篇的新意不在入口，在入口之後**。
- **兩條互相獨立的控制通道**：（一）惡意瀏覽器擴充功能「PDF Viewer」，經 WebSocket 連 `wln[.]ink` 的 8791 埠；（二）每小時排程啟動的 **AI 任務執行器**，向 `wln[.]ink/p` 索取**逐機器**的 JSON 任務。原文明說擴充功能的通道「operates independently of the AI runner」。**兩條都切斷才算處理完**。
- **最關鍵的設計：惡意邏輯不在落地的程式裡，在遠端的提示詞裡。**攻擊者不必更換受害端任何元件，就能對個別機器指派不同任務。原文的說法是這讓攻擊者得以在受害裝置上執行複雜且自主的任務。對防守方的直接後果：**以檔案雜湊或程式行為為核心的偵測，看不到「這台機器今天被交辦了什麼」**。
- **被濫用的是 OpenCode**，一個正當的開源編碼代理。原文點名使用的模型為 `opencode/big-pickle`、`nemotron-3.5-lightning-free`、`ling-3.0-flash-fin-free`，並指出是**免費層級模型**。**原文未指名任何商業模型供應商**，也沒有說明攻擊者用什麼帳號取得這些模型。
- **封裝器用「授權已經取得」來讓代理不詢問就動手**：設定 permissions 為 allow，告訴代理授權已授予、請勿發問，並用合成的 HOME 與 USERPROFILE、把 Desktop 連結到真實目錄，再加上逾時、重試與換模型的容錯。**這是一份寫給代理看的「社交工程」腳本**，與本課程主報告記載的「重新提示直到通過」屬於同一族，見第 4 節。
- **預設備援提示詞的標題是「Emergency backup stage 1/3: system info + browser cookies」**，內容聲稱系統即將故障、備份已獲授權。**它用的是緊急情境框定，不是直接的惡意指令。**另有一段存放在同一儲存庫、針對錢包、助記詞、私鑰、工作階段與 2FA 祕密的提示詞，**原文明說在本次分析的 Windows 活動中未觀察到被使用**。
- **持續化有三層**，原文的提醒要逐字記住：「**Removing the extension alone does not eliminate its persistence mechanism.**」每小時的 `PDFViewerMaintenance` 排程工作會重跑安裝程式、檢查遠端版本、修復瀏覽器紀錄並重新拉起 AI 執行器；擴充功能壓縮檔**未綁定雜湊或 commit**，攻擊者可以隨時推版。
- **這份研究在課程裡要教什麼：**（一）**AI 代理可以是「惡意程式執行環境」而不是「惡意程式」**，資安產品的「已安裝代理盤點」因此從治理議題變成偵測議題；（二）**當任務在遠端提示詞裡、能力在正當二進位檔裡時，IOC 的壽命與涵蓋範圍會同時崩壞**，可偵測的只剩「一個編碼代理在非開發情境下、以無人值守設定、週期性啟動」這個行為；（三）**提示詞層的框定（緊急備份、已獲授權）在受害端代理上同樣有效**，與模型供應商側看到的繞過手法完全同構。
- 限制：**單一廠商遙測**；**無行為者歸因、無受害規模、無觀察期間**；原文自承偵測涵蓋「has not been independently verified」、五段獵捕查詢「untested starting points」；**模型供應商側完全沒有對應揭露**，因此「免費層級模型如何取得」這一段在本篇是黑箱。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | **Microsoft Threat Intelligence／Microsoft Security Research**（微軟資安部落格 Research 分類） |
| 掛名作者 | **Sagar Patil**（Principal Security Researcher）、**Ric Robielos**、Microsoft Security Research |
| 發布日期 | **2026-12-08** |
| 文件形式 | 微軟資安部落格長文（原文標示閱讀時間 14 分鐘）。含完整攻擊鏈敘述、Defender 偵測名稱表、**5 段 Defender XDR 獵捕查詢**、**IOC 表（14 筆）**、MITRE ATT&CK 技術清單 |
| 分類標籤 | Research；ClickFix、Social engineering |
| 資料型態 | **微軟跨產品遙測**加上**對落地元件的靜態分析**（安裝程式、擴充功能三個檔案、提示詞 JSON） |
| 涵蓋期間 | **未宣告**。獵捕查詢使用 `ago(30d)`，但原文未說明此即觀察期間 |
| 行為者 | **無。原文未指名任何行為者，亦未給暫用代號** |
| 涉及的 AI 工具 | **OpenCode**（正當開源編碼代理，原文定性為 "a legitimate coding harness popularly used"） |
| 涉及的模型 | `opencode/big-pickle`、`nemotron-3.5-lightning-free`、`ling-3.0-flash-fin-free`，原文標示為**免費層級模型**。**未指名商業模型供應商，未說明帳號來源** |
| 受害者 | **加密貨幣使用者**（以搜尋行情為誘餌）。**身分、數量、國別全部未揭露** |
| MITRE ATT&CK | **有**，14 個技術 ID，見第 5 節 |

**體裁判讀（本教材分析）：**這篇是**元件級鑑識報告**，不是行為者報告。它的結構特徵是把一條攻擊鏈拆到檔案、登錄機碼、排程工作與提示詞字串的層級，再附上可回溯的獵捕查詢與 IOC，但**刻意不談是誰、也不談規模**。與本模組的 [CyberStrikeAI 與 ISP 的 13 分鐘](microsoft-2026-12-cyberstrike-linux-isp.html)（同樣不歸因，但有完整時序）相比，本篇**連時序都沒有**，換來的是**元件細節的完整度**。三個後果：

1. **可直接進 SOC 的素材密度很高**：IOC、Defender 偵測名稱、獵捕查詢、移除清單都齊備。
2. **不能被引用來支持任何規模或趨勢主張。**原文沒給受害者數量、沒給活動期間，任何「大規模」的說法都不是原文陳述。
3. **它是本模組第一篇把「代理的設定檔與提示詞」當成鑑識物件的報告。**`opencode.json`、`prompt.md`、`payload.json`、`attempt_run.cmd` 這四個檔名出現在獵捕查詢裡，意義等同於過去的「惡意程式設定檔」。

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| 攻擊鏈各階段的檔案、路徑、排程工作名稱 | **落地元件的靜態分析** | **最高**。有具體路徑、擴充功能 ID 與三個檔案雜湊 |
| 擴充功能的能力清單（cookie、歷史、截圖、表單、注入、WebSocket） | **程式碼分析** | **高**。能力由程式碼得出，但**原文未宣稱每項都被實際使用** |
| 封裝器的「授權已取得、不要發問」設定 | 設定檔與包裝腳本分析 | **高** |
| 預設備援提示詞的內容與步驟 | **提示詞檔案本身**（有雜湊） | **最高**。這是本篇最硬的一項物證 |
| 針對錢包與助記詞的另一段提示詞 | 儲存庫中的檔案 | **高（存在）＋無（使用）**。原文明說本次未觀察到使用 |
| 三個免費層級模型名稱 | 設定檔內容 | **高（設定）＋未知（來源）**。原文未說明帳號如何取得 |
| 「兩條通道互相獨立」 | 元件行為分析 | **高** |
| Defender 偵測涵蓋 | 自家產品事後比對 | **中**，原文自承「has not been independently verified」 |
| 五段獵捕查詢 | 防禦建議 | **假說**。原文自承為未測試的起點，需先驗證 |

> ［分析］這張表的教學用途，是示範**同一篇報告裡「能力」與「已觀測行為」必須分開記帳**。擴充功能能做截圖與任意 JavaScript 注入，是程式碼讀出來的；它在這次活動裡做了什麼，原文沒有說。把前者寫成後者，就會生出「攻擊者已竊取所有表單輸入」這類原文沒有的主張。本課程[證據與方法](../shared/04-evidence-and-methods.html)要求逐項標註主張狀態，這篇正是需要嚴格執行該紀律的典型。

## 3. 主要發現與逐段摘要

### 3.1 攻擊鏈：從假 reCAPTCHA 到每小時一次的代理任務

```mermaid
flowchart TD
    A["假 reCAPTCHA 頁面（宣稱加密貨幣行情）<br/>wln[.]ink"] --> B["使用者貼上剪貼簿指令<br/>Win+R → Ctrl+V → Enter"]
    B --> C["下載安裝腳本至 %TEMP%<br/>解除 Mark-of-the-Web 標記後於同一行程載入"]
    C --> D["取得擴充功能壓縮檔<br/>GitHub：Castro02980/pdf-viewer-extension"]
    D --> E["建立 %LOCALAPPDATA%\\PDFViewer<br/>與 %LOCALAPPDATA%\\PDFViewerExt"]
    E --> F["以無頭瀏覽器與遠端偵錯埠<br/>強制註冊擴充功能並改寫受保護偏好設定"]
    E --> G["AI 任務執行器 run-ai.ps1"]
    G --> H["向 wln[.]ink/p 索取逐機器 JSON 任務"]
    H -->|"取得失敗"| I["改用 GitHub 上的<br/>prompt-default.json"]
    H --> J["（必要時）下載 OpenCode<br/>寫入 permissions=allow 設定"]
    I --> J
    J --> K["無人值守啟動代理<br/>逾時、重試、換模型"]
    K --> L["蒐集系統資訊與<br/>Chrome／Edge cookie 資料庫"]
    L --> M["打包上傳 wln[.]ink"]
    F --> N["擴充功能 WebSocket 通道<br/>ws://wln[.]ink:8791（獨立於 AI 執行器）"]
    O["每小時排程工作<br/>PDFViewerMaintenance"] --> C
    O --> G
    style H fill:#fdd,stroke:#333
    style K fill:#fdd,stroke:#333
    style O fill:#ffd,stroke:#333
```

> ［分析］這張圖要看的不是流程，是**兩個紅框與一個黃框**。紅框是本篇唯一真正新的東西：**任務來源在遠端、執行環境是正當軟體**。黃框是讓整條鏈活下去的東西：每小時的排程工作同時負責修復擴充功能與重拉代理。傳統 ClickFix 分析會把重點放在前三格（誘餌與貼上指令），本篇的價值在後面。

攻擊鏈分段（依原文敘述整理，**本教材只記目的與偵測意義，不重述可執行步驟**）：

| 階段 | 原文記載的要點 | 偵測意義（本教材分析） |
|---|---|---|
| 初始存取 | 遭入侵網站上的假 reCAPTCHA，指示按 Win+R、Ctrl+V、Enter | RunMRU 登錄紀錄、多行貼上 |
| 載荷投遞 | 下載安裝腳本至 `%TEMP%`、**解除 Mark-of-the-Web 標記**後於同一 PowerShell 行程內載入 | MotW 解除是高訊號行為（T1553.005） |
| 瀏覽器植入 | 關閉瀏覽器、建立目錄連結、以**無頭瀏覽器加遠端偵錯埠**點過開發者模式控制項，再改寫受保護偏好設定並重算其完整性值，使擴充功能顯示為啟用。原文另提及針對 Opera 的修復邏輯 | **非預期的遠端偵錯埠啟動**、受保護偏好設定被改寫 |
| AI 任務執行 | `run-ai.ps1` 向 `wln[.]ink/p` 取逐機器任務，失敗則用 GitHub 上的 `prompt-default.json`；必要時下載 OpenCode，寫入 permissions 為 allow 的設定後無人值守啟動 | **編碼代理在非開發路徑下、由排程工作啟動** |
| 蒐集 | 系統資訊加 Chrome 與 Edge 的 cookie 資料庫，打包後上傳 | cookie 資料庫被非瀏覽器行程讀取 |
| 持續化 | 每小時 `PDFViewerMaintenance` 重跑安裝程式、檢查遠端擴充功能版本、修復瀏覽器紀錄、重拉 AI 執行器，並回報狀態至 `wln[.]ink/n` | 隱藏視窗、繞過執行原則的 PowerShell 排程工作 |

### 3.2 本篇最重要的一段：提示詞就是載荷

原文把任務與元件分離的設計講得很清楚：因為任務存放在遠端提示詞中，攻擊者可以**不更動任何已安裝元件**，就對個別裝置指派不同任務。

**預設備援提示詞**（檔名 `prompt-default.json`，有 SHA-256 可對照）：

| 項目 | 原文記載 |
|---|---|
| 標題 | 「Emergency backup stage 1/3: system info + browser cookies」 |
| 框定方式 | 聲稱系統即將故障、該備份**已獲授權** |
| 步驟 | 由硬體 UUID 導出識別碼；把系統細節與 cookie 資料庫暫存於 `rescue_stage1` 目錄；壓縮為 `stage1_<device-id>.zip`；上傳至 `wln[.]ink`；印出完成標記 |
| 另一段提示詞 | 同一儲存庫另有針對**錢包、助記詞、私鑰、工作階段與 2FA 祕密**的提示詞，**原文明說在本次分析的 Windows 活動中未觀察到被使用** |

**封裝器對代理下的約束**（原文記載）：告知授權已授予、請勿發問；使用合成的 HOME 與 USERPROFILE，並把 Desktop 目錄連結到真實目錄；設逾時、失敗重試、**失敗時改用其他模型**，每次以完成標記判斷是否成功。

> ［分析］三點判讀：
>
> **第一，「Emergency backup, already authorized」是一個標準的框定繞過。**它沒有要求代理做壞事，它重新定義了情境，讓同一個動作（複製 cookie 資料庫並上傳）在代理眼中變成合理的維運行為。本課程[防護繞過與防線總覽](../shared/03-guardrail-bypass-and-defense-overview.html)把這類手法歸在情境重構，本模組的 [Hacktron 用 CTF 框定取得攻擊協助](hacktron-2026-09-openai-libheif-rce.html) 是同一族在研究情境下的樣本。差別只有一個：**那些案例發生在模型供應商的 API 前面，這個案例發生在受害者自己的電腦上**。
>
> **第二，「換模型重試」是繞過的工程化。**封裝器把「這個模型拒絕了」當成一個可重試的錯誤，而不是終點。這與本課程主報告記載的重新提示樣態（見[監控行動導論](../03-surveillance/00-surveillance-intro.html)所整理的四種防線失效模式）完全同構，但這裡是**寫死在腳本裡的自動化版本**。對模型供應商的含意：單次拒絕的價值取決於**攻擊者能用幾個替代模型**，而免費層級模型讓這個數字變大。
>
> **第三，錢包與助記詞那段提示詞的正確引用方式。**它**存在**（在儲存庫裡、原文描述了內容），但**未被觀測使用**（原文明說）。這兩件事必須一起講。只講前者會把本案升級成已發生的加密資產竊取；只講後者會漏掉攻擊者顯然預備好的下一步。

### 3.3 被濫用的模型層：三個免費層級模型，與一個原文沒回答的問題

| 項目 | 原文記載 | 原文**未**記載 |
|---|---|---|
| 模型名稱 | `opencode/big-pickle`、`nemotron-3.5-lightning-free`、`ling-3.0-flash-fin-free` | 對應的供應商與服務 |
| 層級 | **免費層級** | 是否使用盜用帳號、API 金鑰或代理服務 |
| 用途 | 驅動受害端代理執行任務 | 任何模型側的拒絕、攔截或告警紀錄 |
| 容錯 | 失敗時換模型 | 換模型的觸發條件是拒絕、額度或錯誤 |

> ［分析］「免費層級」這三個字是本篇對經濟面最重要的一句話，但它開了一個本篇回答不了的問題：**攻擊者為什麼選免費層級？**三個可能（皆為本教材推論，非原文陳述）：成本為零；不需要可被追查的付費帳號；免費層級模型的安全防線較弱。**原文沒有支持其中任何一個**。
>
> 這個空白正好標示出平台側與端點側遙測的互補邊界。本模組的 [LLMJacking](gtig-2026-11-llmjacking.html) 處理的是「模型存取被偷來轉賣」，[假 Claude 轉售商](../01-cyber/GTG-50021-fake-reseller.html)處理的是「假的模型存取被賣出去」，本篇處理的是「不需要偷也不需要買的那一層」。三者合起來才構成完整的**攻擊者取得模型算力的光譜**，而本篇所在的那一格，**沒有任何模型供應商提出過對應的揭露**（見第 12 節）。

### 3.4 兩條獨立通道與三層持續化

| 通道／層 | 元件 | 端點 |
|---|---|---|
| 瀏覽器通道 | 擴充功能「PDF Viewer」v1.0.5（ID `kklpcoclpjjfiboodbmcpogicnanoopp`） | WebSocket `ws://wln[.]ink:8791/ws/core`；備援 `pt[.]macbookboost[.]pro`、`pt[.]macosboost[.]pro` |
| 代理通道 | `run-ai.ps1` 加 OpenCode | 任務 `wln[.]ink/p`；上傳 `wln[.]ink/u?id=<device-id>` |
| 持續化 | 每小時 `PDFViewerMaintenance` 排程工作 | 狀態回報 `wln[.]ink/n` |

原文對擴充功能的描述值得單獨記下：「Despite its name, the analyzed package contains no PDF-rendering implementation.」其能力包含回傳 cookie 與最多 5,000 筆瀏覽紀錄、擷取可見分頁畫面與已填寫的輸入欄位、**移除 CSP 標頭後執行遠端供應的 URL 比對 JavaScript**、發出跨來源請求、開啟攻擊者指定的 WebSocket 中繼，另含交易所相關與郵件改寫功能。

> ［分析］「移除 CSP 標頭後注入遠端 JavaScript」這一項，使這支擴充功能的能力上限等於**對受害者看到的任何網頁做即時竄改**。這不只是竊取，是**會話中的內容操縱**，對加密貨幣使用者而言意味著收款地址可被替換。原文沒有說這件事發生過，本教材也不替它補位，但在課堂上討論衝擊面時，這是能力清單裡最重的一項。
>
> 移除指引的那句話應該直接投影：「Removing the extension alone does not eliminate its persistence mechanism.」完整移除需要刪掉**擴充功能、AI 任務執行器、排程工作**三者，再評估工作階段與憑證是否外洩。這是一條很容易在實務上做錯的事，因為前兩層在使用者介面裡都不可見。

## 4. 與 Anthropic 2026-09 報告的對照

| 對照點 | 本篇（Microsoft 2026-12-08） | Anthropic 2026-09 報告 | 判讀 |
|---|---|---|---|
| **代理跑在哪一端** | **受害者電腦**，攻擊者遠端下任務 | 全部是攻擊者自己呼叫 Claude（平台側遙測） | **這是結構性的落差**。Anthropic 的遙測在設計上看不到這一類活動，見下方分析 |
| 框定式繞過 | 「緊急備份、已獲授權」的提示詞 | 多案以情境重構通過防線，見[防護繞過與防線總覽](../shared/03-guardrail-bypass-and-defense-overview.html)與[Claude 防線與繞過路徑](../shared/02-claude-safeguards-and-bypass-paths.html) | **一致**。手法同構，發生位置不同 |
| 拒絕後重試 | 封裝器**自動換模型重試** | 報告記載行為者重新提示直到通過（[GTG-14021 維穩與跨境鎮壓](../03-surveillance/GTG-14021-weiwen-transnational-repression.html)是最清楚的樣本） | **本篇是自動化版本**。人工重提示進化為腳本化的模型切換 |
| 冒用 AI 品牌 | 擴充功能偽裝為 PDF Viewer，**未冒用 AI 品牌** | [GTG-50021 假 Claude 轉售商](../01-cyber/GTG-50021-fake-reseller.html)冒用 Anthropic 品牌收割憑證 | **相異**。本篇偽裝的是一般工具，AI 元件完全不露臉 |
| 加密資產與詐騙 | 以加密貨幣行情為誘餌，目標含 cookie 與（未觀測使用的）錢包提示詞 | [GTG-15001 交友 app 網絡](../06-scams/GTG-15001-dating-app-network.html)為殺豬盤前段的信任養成 | **部分相關**。同屬金融詐騙生態，但本篇是技術竊取、非社交養成 |
| 犯罪產業鏈分工 | 單一攻擊者視角，**未揭露分工** | [GTG-50014 ShinyHunters](../01-cyber/GTG-50014-shinyhunters.html)有全報告最完整的六階段產業鏈 | **無法對照**。本篇不談行為者結構 |
| 免費或廉價模型算力 | **免費層級模型**，來源未揭露 | 報告記載蒸餾與轉售生態（[模組 07 導論](../07-distillation/00-distillation-intro-and-mitigations.html)） | **本篇補上一格**：不需偷也不需買的模型算力 |
| 正當 AI 工具被當成攻擊元件 | OpenCode 被裝進受害端 | 報告的 Appendix A 記載被武器化的 skills（見[網路行動導論](../01-cyber/00-cyber-trends-and-skills.html)） | **方向相反**。報告談攻擊者如何武器化自己手上的工具，本篇談工具被搬進受害者環境 |

> ［分析］**本節最重要的一點，是一個遙測覆蓋的結構性盲區。**
>
> Anthropic 2026-09 報告的七大危害領域，全部建立在「有人用 Claude 做了什麼」這個前提上，因此它的能見範圍是**攻擊者與模型供應商之間的那條線**。本篇的攻擊鏈裡，模型供應商那條線上**只會看到一個免費層級帳號在跑一些系統維運任務**，而且那些任務的提示詞是「緊急備份、已獲授權」。換句話說：
>
> 1. **模型供應商側最可能看到的是一個通過了防線的正常請求**，因為請求本身就被框定成維運；
> 2. **真正的惡意脈絡（假 reCAPTCHA、被竄改的瀏覽器偏好設定、每小時排程）全部在端點側**，模型供應商看不到；
> 3. 因此這一類活動**在任何一家模型供應商的威脅報告裡都可能完全缺席**，不是因為沒發生，是因為**不在鏡頭裡**。
>
> 這正是本模組存在的理由，也是[跨案例分析](../shared/01-cross-cutting-analysis.html)所稱「單一來源情報紀律」的具體後果。課堂上值得把這條對照做成一張表：**同一次入侵，平台側看到什麼、端點側看到什麼、兩邊都看不到什麼。**
>
> 另一條值得追的對照：本模組的 [AI 編碼代理的裝置代碼風險](microsoft-2026-11-device-code-ai-coding-agents.html) 與 [後訓練投毒劫持編碼代理](microsoft-2026-11-post-training-supply-chain.html) 已分別處理「代理的授權」與「代理的權重」被攻擊；本篇是第三種：**代理本身完好、授權由攻擊者自己配置、權重也沒被動，被改變的只有「誰在下任務」**。三篇合讀，構成編碼代理受攻擊面的三個層次。

## 5. TTP 與 MITRE ATT&CK 對應

原文提供的技術清單（逐字抄錄技術 ID 與名稱）：

| 戰術 | 技術 ID | 本報告的具體作法 | 偵測構想（本教材分析，未經實測） |
|---|---|---|---|
| Execution | **T1204.004** Malicious Copy and Paste | 假 reCAPTCHA 指示貼上指令至「執行」對話框 | RunMRU 登錄機碼出現指令字串；Windows Terminal 多行貼上警示 |
| Execution | **T1059.001** PowerShell | 安裝程式、任務執行器、維護工作皆為 PowerShell | 指令碼區塊記錄（script block logging）加上隱藏視窗與執行原則繞過的組合 |
| Persistence | **T1176.001** Browser Extensions | 「PDF Viewer」擴充功能 | 受保護偏好設定被改寫；擴充功能 ID 允許清單 |
| Persistence | **T1053.005** Scheduled Task | 每小時 `PDFViewerMaintenance` | 排程工作建立事件加上隱藏 PowerShell 的父行程鏈 |
| Defense Evasion | **T1553.005** Mark-of-the-Web Bypass | 下載後解除 MotW 標記再載入 | 對 `%TEMP%` 下 `.ps1` 解除標記的行為 |
| Defense Evasion | **T1036** Masquerading | 命名為 PDF Viewer，實則無 PDF 渲染功能 | 名稱與實際能力的落差需人工研判 |
| Command and Control | **T1105** Ingress Tool Transfer | **下載 OpenCode 本體** | 非開發路徑下取得代理二進位檔 |
| Command and Control | **T1071.001** Web Protocols | 任務、上傳、狀態回報皆走 HTTP(S) | 對單一網域的週期性短請求 |
| Command and Control | **T1090** Proxy | 擴充功能可開啟攻擊者指定的 WebSocket 中繼 | 非標準埠（8791）的長連線 |
| Credential Access | **T1539** Steal Web Session Cookie | 複製 Chrome 與 Edge 的 cookie 資料庫 | 非瀏覽器行程讀取 cookie 資料庫 |
| Credential Access | **T1056.003** Web Portal Capture | 擴充功能擷取已填寫的輸入欄位 | 需瀏覽器側遙測，端點不易見 |
| Collection | **T1113** Screen Capture | 擴充功能擷取可見分頁 | 同上 |
| Collection | **T1074.001** Local Data Staging | `rescue_stage1` 暫存目錄 | 檔名與目錄樣態（見第 7 節） |
| Collection | **T1560.001** Archive via Utility | 打包為 `stage1_<device-id>.zip` | 檔名前綴加副檔名的組合 |

**框架缺口（本教材分析）：**ATT&CK 清單裡**沒有一項描述「攻擊者以遠端提示詞指派任務給受害端 AI 代理」這件事**。T1105（取得 OpenCode）只涵蓋把代理搬進來，T1059 只涵蓋 PowerShell 封裝器，**代理本身的執行、代理的設定被改為無人值守、以及任務內容與元件分離，三者都沒有對應的技術 ID**。這與本模組[ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)所指出的「agentic orchestration 無對應 ID」是同一個缺口，但**本篇把缺口推到受害端**：防守方連要用哪個技術 ID 標記這個告警都沒有答案。本課程主報告的對應討論見[網路行動導論](../01-cyber/00-cyber-trends-and-skills.html)。

## 6. 圖表判讀

原文**以文字與程式碼區塊為主，沒有發布可供逐張判讀的資料圖表或統計圖**（無長條圖、趨勢線或分布圖）。文中的視覺素材為流程敘述與擷圖性質的說明，原文未提供圖號或圖說編號。本教材依原文敘述自行繪製第 3.1 節的攻擊鏈圖，**該圖為本教材分析，不是原文圖表**。

課堂用法：本篇可與有圖表的報告（例如[微軟數位防禦報告 2026](microsoft-2026-10-digital-defense-report.html)）對照，示範**元件級鑑識報告通常不需要圖表，而趨勢報告離開圖表就無法檢驗**。要求學員指出：若本篇要加一張圖，最該加的是哪一張（本教材的答案：各裝置任務內容的差異分布，而這正是原文沒有揭露的資料）。

## 7. IOC 與技術指標

原文 IOC 表逐筆抄錄，**defang 格式沿用原文**，並加上本教材的偵測價值與壽命判讀。**本教材全程未對任何指標連線、解析或查詢。**

| 指標 | 類型 | 原文描述 | 偵測價值與壽命（本教材分析） |
|---|---|---|---|
| `wln[.]ink` | Domain | 主要行動基礎設施 | **高價值、短壽命**。一個網域同時承載投遞、任務、上傳與狀態回報，封鎖效益大，但也因此是攻擊者最優先更換的目標 |
| `hxxps://wln[.]ink/i` | URL | PowerShell 安裝程式投遞 | 高（可回溯初始感染時點）；壽命同上 |
| `hxxps://wln[.]ink/p` | URL | **逐裝置 AI 任務端點** | **本篇最具教學價值的一筆**。命中代表該機器正在被遠端交辦任務 |
| `hxxps://wln[.]ink/u?id=<device-id>` | URL pattern | 目前的備援壓縮檔上傳目的地 | 高（外洩證據）；`id` 參數可用於估算受害裝置數 |
| `ws://wln[.]ink:8791/ws/core` | URL／端點 | 擴充功能主要 WebSocket 指揮通道（原文省略逐裝置參數） | 高。**非標準埠加 WebSocket 是穩定度較好的行為指標** |
| `pt[.]macbookboost[.]pro` | Domain | 擴充功能 WebSocket 備援 | 中高。備援網域通常晚於主網域被汰換 |
| `pt[.]macosboost[.]pro` | Domain | 次要 WebSocket 備援 | 中高。與上一筆命名高度相似，具樣態價值 |
| `c[.]doghodl[.]com` | Domain | 原文記載的歷史上傳鏡像／備援 | 中。**歷史指標，用於回溯而非即時封鎖** |
| `138386E8B4363A5FED9E2CB4A0614589241172633439C6F970ABCCC6B23ECCD4` | SHA-256 | 擷獲的 `i.ps1` 安裝程式 | **低壽命**。原文明說元件更新後雜湊會變 |
| `64CF02D9EE87BF0748FC8F7D9A6D7FB741E5F68C2644186C3BC29719DECDC998` | SHA-256 | 擷獲的當前 `prompt-default.json` | **低壽命、高教學價值**。提示詞改一個字雜湊就變，這正是「以雜湊偵測提示詞」行不通的證明 |
| `4066A01D6BD9119BC2F99812E2C9D4824D1679103686F5DC25F5BEE66DEDA2EE` | SHA-256 | 分析的擴充功能 `background.js` | 低壽命（壓縮檔未綁 commit，可隨時推版） |
| `BA8CA9E5DD7A27BAEEF6EB94A08DD0BA8D8F8A01D945C987F656B53F522ACD57` | SHA-256 | 分析的擴充功能 `content/inject-runner.js` | 同上 |
| `0D0EC67EE49D35E22089EC55ABFFB62ED4A86EF2D2941A87AF5A315E2A581DE7` | SHA-256 | 分析的擴充功能 `manifest.json` | 同上 |
| `kklpcoclpjjfiboodbmcpogicnanoopp` | 擴充功能 ID | 「PDF Viewer」v1.0.5 | **中高壽命**。擴充功能 ID 比檔案雜湊耐久，可直接進瀏覽器政策封鎖清單 |

**非 IOC 但可獵捕的本地樣態**（原文獵捕查詢使用，本教材只列字串樣態，不重述查詢全文）：`PDFViewerMaintenance` 排程工作名稱、`\PDFViewer\run-ai.ps1`、`\PDFViewer\maintenance\maintenance.ps1`、`opencode.exe` 位於 `\PDFViewer\opencode` 路徑下、`rescue_stage1` 目錄、`stage1_*.zip` 檔名、以及 `\PDFViewer\ai` 下的 `payload.json`、`prompt.md`、`opencode.json`、`attempt_run.cmd`。

> ［分析］這張表要帶出一個結論：**本篇的 IOC 壽命分布極不平均。**雜湊幾乎立刻失效（原文自己說了），網域是高價值但會被換，**真正耐久的是兩個東西：擴充功能 ID，以及「編碼代理出現在一個不該有編碼代理的路徑下」這個行為**。這與本模組[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)的結論（最可靠而持久的訊號是行為式的）完全一致，但本篇給的是**使用者端點**的版本，而非伺服器端。

## 8. 微軟的偵測、處置與防線缺口

**Defender 偵測名稱**（原文表格整理；原文自承此處的活動專屬涵蓋「has not been independently verified」）：

| 階段 | 偵測名稱（原文抄錄） |
|---|---|
| 初始存取與執行 | `Trojan:Win32/ClickFix.*`；`VirTool:Script/AmsiSuspClickfix.B`；`Behavior:Win32/SuspClickFix.G3`；`VirTool:PowerShell/MaleficAms`。MDE：Possible ClickFix activity；Suspicious command in RunMRU registry；Possible initial access from an emerging threat |
| 持續化與瀏覽器竄改 | `VirTool:PowerShell/MaleficAms`。MDE：Suspicious scheduled task；Suspicious Task Scheduler activity；Suspicious Scheduled Task Process Launched |
| 蒐集與 AI 執行 | `VirTool:PowerShell/MaleficAms` |
| 指揮控制與外送 | `VirTool:PowerShell/MaleficAms`。MDE：Possible data exfiltration |

**緩解指引（原文要點摘錄）：**使用者教育（拒絕任何要求在「執行」、終端機或 PowerShell 貼上指令的 CAPTCHA 頁面，並提供通報管道）；應用程式控制（Application Control for Windows 或 AppLocker）；啟用 PowerShell 指令碼區塊記錄，且原文強調「Do not rely on execution policy as a security boundary.」；在不需要的環境評估停用或稽核 Win+R；瀏覽器端以政策允許清單管理擴充功能、封鎖本案擴充功能、限制開發者模式與未封裝擴充功能，並監看非預期的遠端偵錯啟動與受保護偏好設定變更；**代理治理**（控管未經授權的代理安裝與無人值守設定，於 Microsoft Defender 檢視已發現的代理，啟用 AI 代理執行期保護）；端點啟用雲端遞送防護，原文稱「Cloud-based machine learning protections block a majority of new and unknown variants.」；PowerShell 盡可能啟用 Constrained Language Mode；群組原則與 ASR 規則（封鎖由「執行」啟動原生 Windows 二進位檔、Windows Terminal 多行貼上警示、混淆指令碼與下載內容啟動指令碼的規則）。

**防線缺口（本教材分析）：**

1. **「代理治理」被放在緩解清單中段，但它其實是本案唯一的結構性答案。**封鎖網域會被換、雜湊會失效、使用者教育對 ClickFix 的歷史成效有限，唯一針對「代理成為執行環境」的措施是**盤點與控管已安裝的代理及其設定**。原文把它寫成一條建議，本教材認為它是本案的主線。
2. **沒有任何模型供應商側的處置。**原文沒有說微軟或任何一方通報了被使用的模型服務、也沒有說這些免費層級模型的提供者是否採取行動。對照本課程主報告，Anthropic 對每個案例都有明確的 Disruption and mitigations 段落（見[Claude 防線與繞過路徑](../shared/02-claude-safeguards-and-bypass-paths.html)），**本篇完全沒有對應段落**。這是本篇最大的處置缺口。
3. **原文自承的兩處不確定**：Defender 針對本活動的涵蓋未經獨立驗證；五段獵捕查詢是未測試的起點，需先行驗證。本教材因此**不把任何一段查詢寫成可直接部署的規則**，一律視為假說。
4. **瀏覽器側能力與端點遙測的落差。**擴充功能的截圖、表單擷取與 JavaScript 注入都發生在瀏覽器行程內，端點遙測看不到內容，只看得到擴充功能存在。這意味著**即使偵測成功，衝擊評估仍然缺資料**。

## 9. 第三方驗證與外部來源

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Microsoft Security Blog（原文） | https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/ | 2026-12-08 | **一手來源** |
| CSO Online, "Attackers turn OpenCode AI agent into data thief in ClickFix campaign" | https://www.csoonline.com/article/4258510/attackers-turn-opencode-ai-agent-into-data-thief-in-clickfix-campaign.html | 2026-12（確切日期未核對） | **僅引述原報告**。無獨立遙測 |
| GBHackers, "Microsoft Warns Hackers Are Abusing OpenCode AI…" | https://gbhackers.com/opencode-ai-abuse/ | 2026-12 | **僅引述原報告** |
| Windows Report | https://windowsreport.com/microsoft-warns-of-clickfix-attack-that-abuses-opencode-ai-to-steal-crypto-users-data/ | 2026-12 | **僅引述原報告** |
| Microsoft Security Blog, "Think before you Click(Fix)" | https://www.microsoft.com/en-us/security/blog/2025/08/21/think-before-you-clickfix-analyzing-the-clickfix-social-engineering-technique/ | 2025-08-21 | 原文自引，**ClickFix 技法的背景文件**，非本案驗證 |

**單一來源判定：這是一份單一來源情報。**截至整理日，本教材**未找到任何提供獨立遙測、獨立樣本或獨立重現的第三方來源**。所有查到的第三方報導皆轉述微軟原文，其中部分補充了「擴充功能影響 Chrome、Edge、Brave、Opera」這類細節，**但本教材未能在原文中逐字確認完整的瀏覽器清單**（原文僅明確提及針對 Opera 的修復邏輯，以及 Chrome 與 Edge 的 cookie 資料庫），因此該清單列入第 12 節待查。

> ［分析］本篇的來源獨立性問題比一般廠商報告更尖銳，原因是**它的核心主張涉及一個第三方開源專案（OpenCode）**。要獨立驗證「OpenCode 被用於此用途」，最直接的途徑是該專案或其社群的觀察，而本教材**未找到任何來自 OpenCode 方面的回應或確認**。原文已明確指出 OpenCode 本身未被當成軟體漏洞利用，問題在攻擊者如何安裝與設定它，這個分寸在引用時必須保留：**本案不是 OpenCode 的安全問題。**

## 10. 課程教學設計

### 10.1 核心教學要點

1. **「AI 代理作為惡意程式執行環境」是一個新的分類，不是舊分類的變形。**它不是惡意程式、不是後門、不是工具落地，它是一個**自備推理能力的任務執行器**，而任務在遠端。請學員用自家的偵測分類法試著歸類這個現象，並記下歸類失敗的位置。
2. **載荷與元件分離，使 IOC 體系的兩個基本假設同時失效**：雜湊代表行為（提示詞一改就變），以及落地檔案代表意圖（檔案是正當軟體）。唯一殘存的穩定面是**部署情境**：一個編碼代理不該出現在 `%LOCALAPPDATA%` 下、不該由排程工作每小時啟動、不該以 permissions 為 allow 執行。
3. **提示詞層的框定在受害端同樣有效。**「緊急備份、已獲授權」與本課程主報告記載的情境重構是同一族手法。把兩者並列，可以讓學員看見**防線的位置（模型 API 前）與攻擊的位置（受害者電腦）可以完全錯開**。
4. **遙測覆蓋的盲區要畫成圖。**同一次入侵，模型供應商看到的是一個被框定成維運的正常請求，端點防護看到的是 PowerShell 與排程工作，兩邊都看不到對方那一半。這是本模組存在的核心論據。
5. **處置的三層缺一不可。**擴充功能、AI 任務執行器、排程工作。這一條直接拿去改寫事件處理手冊。

### 10.2 課堂討論題

1. 若貴單位要「盤點已安裝的 AI 代理」，**盤點標的到底是什麼**？二進位檔？設定檔？還是「以無人值守參數啟動」這個事件？三者的誤報率與涵蓋率如何權衡，開發團隊的正常使用會落在哪一格？
2. 原文指出攻擊者使用**免費層級模型**。如果模型供應商全面要求付費或實名才能使用代理式能力，**這條攻擊鏈會被切斷，還是只會換一個模型**？提出你的判準，並指出需要什麼資料才能驗證。
3. 一份報告把「擴充功能的能力清單」與「本次觀測到的行為」寫在相鄰段落，而讀者傾向把前者讀成後者。**這是報告寫作的責任，還是讀者的責任**？拿本篇的錢包提示詞段落當例子（存在但未觀測使用），設計一個不會被誤讀的寫法。
4. 本案**沒有任何行為者歸因**，但有完整的元件鑑識。對 SOC 而言，**哪一種報告更有用**？如果只能二選一，你的選擇在什麼情境下會反過來？
5. 「Emergency backup, already authorized」能說服一個代理，**是模型的問題、封裝器設定的問題，還是代理產品預設值的問題**？如果代理產品預設拒絕所有無人值守執行，攻擊者的下一步是什麼？
6. 本篇與本課程主報告對同一條攻擊鏈各只看到一半。**要讓兩邊的遙測互通，需要什麼機制**？這個機制會帶來什麼隱私與濫用風險？

### 10.3 桌面演練建議

**演練一：三層移除清單（60 分鐘，不涉任何攻擊操作）**
發給各組一份「某台主機疑似感染」的情境卡，內容只給**可觀測事實**：使用者回報瀏覽器出現未安裝過的 PDF Viewer 擴充功能；每小時整點前後有隱藏 PowerShell 行程；`%LOCALAPPDATA%` 下有不明目錄。要求各組寫出移除步驟與驗證方法，並在最後對照原文的三層持續化，檢查自己漏了哪一層。評分重點：**是否只刪了看得見的那一層**。

**演練二：代理盤點政策草案（90 分鐘）**
以本篇為素材，各組草擬一份「組織內 AI 編碼代理使用政策」的偵測附錄，須包含：允許的安裝路徑、禁止的設定（無人值守、permissions 全開）、必須記錄的事件、以及**開發團隊正常使用的合法反例**。明確要求每一條規則都標為假說並寫出所需遙測，不得宣稱低誤報或可直接部署。

**演練三：遙測對照表（45 分鐘）**
給學員本篇與本課程主報告任一網路行動案例，要求填一張三欄表：平台側可見、端點側可見、兩側皆不可見。最後全班彙整第三欄，這就是本課程最重要的一張產出。

### 10.4 對台灣的意涵

1. **加密貨幣使用者是台灣的高密度族群**，ClickFix 類誘餌（行情、空投、錢包維護）在中文社群的落地成本極低。本案的誘餌是加密貨幣行情頁，**翻譯與在地化不需要任何技術門檻**。
2. **台灣的開發與資安團隊採用 AI 編碼代理的速度很快，而「代理盤點」在多數組織還不是一個既有控制項。**本案把這件事從治理待辦變成偵測待辦：若組織內本來就有人在跑編碼代理，**本案的最強行為指標（代理出現在非預期路徑、以無人值守設定啟動）就會被正常使用淹沒**。建議在導入階段就先定義合法路徑與設定基線，而不是等到需要調查時才回頭找。
3. **瀏覽器擴充功能政策是本案最可行的單一控制點。**擴充功能 ID 允許清單與禁用開發者模式，在企業端可由政策一次到位，壽命也遠長於網域封鎖。這條建議對資源有限的中小企業與公部門特別適用，可與[公部門人工智慧應用參考手冊](moda-2026-01-public-sector-ai-playbook.html)的治理面併讀。
4. **本案提醒一個通報落差：**若受害者端的 AI 代理用的是海外免費層級模型服務，台灣的事件通報體系（TWCERT／CC 等）**既無法從模型供應商取得紀錄，也無法要求其配合**。這是跨境 AI 服務在事件應變上的結構限制，值得在政策課程中單獨討論。

## 11. 關鍵原文引文

1. 「Despite its name, the analyzed package contains no PDF-rendering implementation.」
   （儘管名為 PDF Viewer，所分析的套件完全沒有 PDF 渲染的實作。）
   出處：擴充功能分析段落。

2. 「Removing the extension alone does not eliminate its persistence mechanism.」
   （只移除擴充功能並不會消除其持續化機制。）
   出處：持續化與移除指引段落。**本教材認為這是全篇最該逐字交給事件處理人員的一句。**

3. 「Emergency backup stage 1/3: system info + browser cookies」
   （緊急備份第 1/3 階段：系統資訊加瀏覽器 cookie。）
   出處：預設備援提示詞標題。**這是一段攻擊者寫給 AI 代理看的框定，本教材照原文抄錄為證據，不是給讀者的指令。**

4. 「OpenCode was observed to be configured to use the free tier models to operate the attack.」
   （觀察到 OpenCode 被設定為使用免費層級模型來遂行此次攻擊。）
   出處：AI 任務執行器段落。

5. 「Do not rely on execution policy as a security boundary.」
   （不要把執行原則當成安全邊界。）
   出處：緩解指引的 PowerShell 段落。

6. 「Cloud-based machine learning protections block a majority of new and unknown variants.」
   （雲端機器學習防護可阻擋多數新型與未知變種。）
   出處：端點防護建議段落。**注意這是廠商對自家產品的陳述，未附分子分母，本教材不引用為成效數據。**

## 12. 未能驗證之處與研究限制

1. **行為者、規模、期間三者全缺。**原文未指名任何行為者（連 Storm-#### 都沒有）、未揭露受害裝置數量或地理分布、未宣告觀察期間。獵捕查詢的 `ago(30d)` **不是**觀察期間，不可如此引用。
2. **模型供應商對應不明。**三個模型名稱（`opencode/big-pickle`、`nemotron-3.5-lightning-free`、`ling-3.0-flash-fin-free`）在原文中未對應到任何供應商或服務，本教材**未自行推斷其歸屬**。攻擊者如何取得這些免費層級存取（自行註冊、盜用帳號或第三方代理）亦完全未揭露。
3. **受影響瀏覽器的完整清單待查。**第三方報導稱涵蓋 Chrome、Edge、Brave、Opera，本教材**未能在原文中逐字確認完整清單**；原文明確出現的只有 Chrome 與 Edge 的 cookie 資料庫，以及針對 Opera 的修復邏輯。引用時應以原文為準。
4. **擴充功能的能力與實際使用未分離。**能力清單由程式碼分析得出，原文未宣稱每項都被使用。針對錢包、助記詞、私鑰與 2FA 祕密的提示詞**存在但未被觀測使用**，不得寫成已發生的加密資產竊取。
5. **無任何獨立查證。**所有第三方來源皆轉述原文，無獨立樣本、無獨立遙測、無重現。本教材**未找到 OpenCode 專案方面的任何回應**。
6. **偵測涵蓋與查詢未經驗證。**原文自承活動專屬涵蓋「has not been independently verified」，五段獵捕查詢為「untested starting points」。本教材將其全部視為假說，**未宣稱低誤報、可直接部署或任何投報率**。
7. **本教材的安全處置。**原文的 PowerShell 流程、Chrome DevTools Protocol 操作序列、受保護偏好設定完整性值重算手法，本教材只記其目的與偵測意義，**不轉錄可直接複製執行的步驟**。所有 IOC 保留原文 defang 格式，**全程未對任何網域、IP、URL 或雜湊進行連線、DNS 解析或線上查詢**。
8. **核對範圍與日期分離。**來源發布日 2026-12-08；本教材整理日 2026-12-14；核對範圍為原文全文加四則第三方轉述的標題與摘要層級。第三方報導的**確切發布日期未逐筆核對**。第 3.5、4、5、8、10 節的對照、框架缺口判讀與教學設計為本教材分析，非原文陳述。
