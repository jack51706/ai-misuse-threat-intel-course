# Google Threat Intelligence Group／Mandiant《The Rise of LLMJacking: How Threat Actors Monetize Compromised Cloud and Model Resources》（2026 年 11 月）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models ｜ 整理日期：2026-11-09

> **本教材的資料層次標示規則**（沿用本模組慣例）：
> - **［GTIG］**＝這篇部落格長文原文可直接追溯的內容。本文無頁碼，以章節標題定位。凡標示「逐字」者，表示已取回原文逐字句並比對。
> - **［Anthropic］**＝Anthropic《Detecting and countering misuse of AI: September 2026》的內容。本次執行環境取不到該 PDF（見第 12 節），因此一律**經本課程模組 01 與 07 既有教材轉引**，並沿用該教材標註的頁碼，格式寫成「［Anthropic p.xx，經本課程教材轉引］」。
> - **［外部］**＝第三方研究或媒體，附 URL 與日期，並註明「獨立查證」或「僅引述原報告」。
> - **［分析］**＝本教材作者的推論或教學詮釋，原文沒有明說，學員應視為可被挑戰的假設。

---

## 0. 為什麼這份報告對本課程特別重要

本課程模組 01 有兩份教材，講的是同一件事的兩個面向：[GTG-50021 假冒 Claude 轉售商](../01-cyber/GTG-50021-fake-reseller.html)描述「偷來的 AI 憑證怎麼被賣掉」，[GTG-50020 AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html)描述「偷來的 AI 憑證怎麼被用掉」。那兩份教材從 Anthropic 報告裡抽出一個三字框架（Loot／Compute／Cover）與一條生態鏈（外洩金鑰到掮客到轉售商到惡意使用者），但有一個無法迴避的限制：**整條鏈的證據全部來自 Anthropic 單一平台的遙測**，而且 Anthropic 看得到的是「有人拿客戶金鑰來呼叫 Claude」，看不到金鑰在雲端環境裡是怎麼被偷走的，也看不到轉售市場的內部定價。

這份 GTIG／Mandiant 報告正好補上那兩段看不到的部分，而且是**完全獨立的資料來源**：它的證據是 Mandiant 事件回應（incident response）現場的雲端稽核日誌，不是模型端的對話遙測。因此本教材在課程裡的功能不是「再講一次 LLMjacking」，而是**讓學員第一次有機會對同一個現象做兩個獨立來源的交叉驗證**，並檢查 Anthropic 的框架在別人的資料上站不站得住。

> ［分析］這是本模組設立的原始理由在這一週得到最乾淨的一次體現。模組 09 導論說，要判斷一個趨勢是「AI 濫用的普遍現象」還是「某一家平台的觀察偏差」，就必須拿其他機構的同類研究來對照。LLMjacking 這個題目的特別之處在於：Anthropic 與 GTIG 的觀測位置幾乎沒有重疊（一個站在模型 API 端，一個站在受害者的雲端環境裡），所以兩邊的結論若一致，證據強度的提升是實質的，不是三家轉述同一份線索那種假獨立。

---

## 1. 一頁速覽

1. **這是什麼**：Google Threat Intelligence Group（GTIG）與 Mandiant 於 **2026-11-02** 發布的長文，署名九位分析師：**Christopher Romano、Codi Starks、Garrett Mahoney、John Wolfram、Josh Murchie、K Singh、Mathew Potaczek、Mike Lombardi、Rik Dolfing**。主題是「LLMJacking」，也就是**盜用他人的雲端大型語言模型存取權並將其變現**。［GTIG］

2. **最有衝擊力的數字是帳單，不是技術**：逐字原文記載「Fraudulent charges associated with resource consumption exceeding $100,000 USD in a single day」，以及「Cumulative charges at some organizations reaching $1 million USD before access was revoked」。受害者最先感受到的損害不是資料外洩，而是**雲端帳單**。［GTIG，逐字］

3. **本報告最重要的原創概念是「LLM Mixers」**：逐字定義為「LLM Mixers function as illicit routing gateways that proxy, aggregate, and resell unauthorized LLM access to underground subscribers.」這是一個**變現層**，把來自許多不同受害者的被竊金鑰匯聚起來，對地下客戶提供統一的 API 端點。「Mixer」這個命名刻意借用加密貨幣混幣器的語意：**混進來之後，就分不出哪一筆請求花的是哪個受害者的錢**。［GTIG，逐字］

4. **具名的 Mixer 有定價、有客服、有停機公告**：`jet-night[.]com` 推出「an unlimited token plan for approximately $60 USD per month」，對照「a consumer service level that would typically run between $100 and $250 per month」；它在**公開 Telegram 頻道**上公告多次服務中斷。同一個 Jet Night「passed nearly one million dollars in token costs to the victim organization」，並曾「more than 500,000 LLM API calls in less than eight hours」。［GTIG，逐字］

5. **分工已經專業化**：原文明寫「a division of labor between threat actors establishing initial access to compromised environments and operators managing downstream monetization infrastructure」。入侵的人與變現的人**不是同一批**。這一點在偵測上有直接後果，見第 8.2 節。［GTIG，逐字］

6. **具名行為者只有兩個**：**UNC6993**（透過設定錯誤的 Service Account key 進入雲端環境，架設工作階段劫持頁面，自行產生額外 API 金鑰，「quickly accumulating over $100,000 USD in billing charges」）與 **D1337-KAIROS**（一個把多家前沿模型重新包裝在代理端點後面轉賣的化名）。其餘叢集原文只寫「one threat actor」「another threat actor」「a follow-on cluster」，並總結為「GTIG has identified a diverse set of financially motivated threat clusters operating out of multiple regions globally.」［GTIG，逐字］

7. **主要入口是身分憑證，不是模型漏洞**：原文把「exposed or stolen cloud identity tokens」列為主導向量，明列「IAM credentials, Service Account keys, GitHub Personal Access Tokens (PATs), and active session tokens」。另有一條值得單獨記住的路徑：假應用程式入口誘使使用者貼上「their raw JSON payload containing an active access token」，從而「bypass[ing] password and multifactor authentication (MFA) controls」。**這條路徑完全繞過密碼與 MFA，因為它偷的是已經通過驗證的結果。**［GTIG，逐字］

8. **一個對本課程直接相關的 CVE**：一個後續叢集利用 **CVE-2026-40217**，攻擊 LiteLLM `/key/regenerate` 端點，把 Virtual Key 提權成 `PROXY_ADMIN`。LiteLLM 這個模型閘道在本模組另有一份教材（[模型閘道供應鏈入侵](microsoft-2026-10-litellm-supply-chain.html)），兩份併讀可看到**同一個中介層被兩種完全不同的手法打穿**。［GTIG，逐字］

9. **最可直接落地的偵測構想**：原文要求監看「anomalous, low-volume requests (such as `max_tokens=1` or zero-temperature pings)」，因為「Attackers frequently use these micro-transactions for stealthy credential validation sweeps prior to launching large-scale infrastructure abuse.」這是一條**在大規模盜用發生之前**就能觸發的訊號，而且分母很小、很好算。［GTIG，逐字］

10. **這份研究在課程裡要教什麼**：教**怎麼對一個既有框架做獨立來源的交叉驗證**。學員要能回答：Anthropic 的 Loot／Compute／Cover 三分法，在 GTIG 的雲端日誌資料上有沒有對應物？哪一項被強化、哪一項被修正、哪一項兩邊都沒看到？完整對照見第 4 節。

---

## 2. 報告基本資料

| 項目 | 內容 | 出處 |
|---|---|---|
| 完整標題 | The Rise of LLMJacking: How Threat Actors Monetize Compromised Cloud and Model Resources | 頁面標題 |
| 機構 | Google Threat Intelligence Group（GTIG）與 Mandiant（同屬 Google Cloud） | 署名 |
| 署名 | **九位具名分析師**：Christopher Romano、Codi Starks、Garrett Mahoney、John Wolfram、Josh Murchie、K Singh、Mathew Potaczek、Mike Lombardi、Rik Dolfing | 頁面 |
| 發布日期 | **2026-11-02** | 頁面 |
| 篇幅 | Google Cloud 部落格長文（HTML），閱讀時間標示約 16 分鐘，無頁碼、無 PDF 版 | 頁面 |
| 觀察期間 | 原文未給單一明確窗口。可追溯的時間錨點只有 UNC6993 的「mid-2026」與多起「in 2026」的 Mandiant 事件回應案件 | 全文；**未明確揭露，見第 12 節** |
| 資料來源類型 | **Mandiant 事件回應現場**（多起案件、跨多家雲端與 LLM 供應商）＋ GTIG 研究遙測＋地下論壇與 Telegram 觀察 | 全文 |
| 涉及的產品 | 跨供應商：AWS Bedrock、Azure Cognitive Services（含 Azure OpenAI）、GCP Vertex AI；另涉 Ollama 自架端點、LiteLLM 閘道 | 偵測章節 |
| 具名行為者 | **UNC6993**、**D1337-KAIROS**（化名） | 全文 |
| IOC | **僅 2 筆公開**（兩個 Mixer 網域）。原文說完整 IOC 集合放在 GTI Collection，需註冊帳號 | IOC 段 |
| 系列位置 | 非 AI Threat Tracker 系列。屬 GTIG／Mandiant 的專題事件回應綜合分析 | ［分析］ |

### 2.1 這份報告的證據型態（為什麼它和 Anthropic 報告不能用同一把尺讀）

本模組反覆強調要先問「這份報告的資料是從哪個位置看到的」。這一份與 Anthropic 2026-09 報告的差別特別大，值得做成一張對照表：

| 面向 | Anthropic 2026-09 報告 | 本篇 GTIG／Mandiant 報告 |
|---|---|---|
| 觀測位置 | 模型 API 端（Anthropic 自家平台） | **受害者的雲端環境內部**（Mandiant IR 現場） |
| 主要證據 | 對話內容、prompt、帳號 metadata、用量 | **雲端稽核日誌**（CloudTrail、Azure Activity／Diagnostic Logs、GCP Audit Logs） |
| 看得見的 | 「有人拿誰的金鑰呼叫了模型、問了什麼」 | 「金鑰是怎麼被偷的、攻擊者在環境裡還做了什麼」 |
| 看不見的 | 金鑰在客戶環境內的竊取過程 | **模型端的對話內容**（攻擊者用這些存取權實際生成了什麼） |
| 處置手段 | 封號、分類器、組織層級歸因 | 客戶端的 IAM 收束、日誌偵測、設定稽核 |
| 偏誤方向 | 偏向「在 Claude 上留下痕跡」的濫用 | 偏向「請得起 Mandiant 做事件回應」的大型組織 |

> ［分析］最後一列是這張表的重點，也是第 12 節會展開的核心限制。兩邊的偏誤方向**不同但都存在**，而且恰好互補：Anthropic 看不到沒碰 Claude 的案件，Mandiant 看不到沒請 IR 顧問的受害者。兩份報告的結論一致時，可信度確實上升；但「中小企業受害情況」這一塊，**兩邊都是盲區**，不能因為兩份報告都沒提就推論不嚴重。

---

## 3. 主要發現與案例逐一摘要

### 3.1 LLM Mixers：本報告的核心概念

原文對 Mixer 的逐字定義：

> 「LLM Mixers function as illicit routing gateways that proxy, aggregate, and resell unauthorized LLM access to underground subscribers.」

拆成四個動作來理解［分析］：

- **proxy（代理）**：對地下客戶提供一個看起來正常的 API 端點，客戶不需要知道背後是誰的金鑰。
- **aggregate（匯聚）**：把來自多個受害者的被竊金鑰放進同一個池子。這是「Mixer」命名的由來。
- **resell（轉售）**：以訂閱制定價對外販售。
- **underground subscribers（地下訂閱者）**：買方是其他犯罪行為者，不是一般消費者。

```mermaid
flowchart LR
    subgraph V["受害者側（成本承擔者）"]
        V1["企業 A 的<br/>IAM／Service Account 金鑰"]
        V2["企業 B 的<br/>GitHub PAT"]
        V3["企業 C 的<br/>作用中 session token"]
    end
    subgraph I["初始存取方（分工第一段）"]
        I1["入侵、竊取、驗證<br/>（max_tokens=1 掃描）"]
    end
    subgraph M["變現層：LLM Mixer（分工第二段）"]
        M1["金鑰池匯聚"]
        M2["代理路由端點<br/>new-api / gcli2api / ai-relay"]
        M3["地下商店與訂閱制<br/>約 60 美元／月無限用量"]
    end
    subgraph B["買方"]
        B1["其他犯罪行為者<br/>（不需知道金鑰來源）"]
    end
    V1 --> I1
    V2 --> I1
    V3 --> I1
    I1 --> M1
    M1 --> M2
    M2 --> M3
    M3 --> B1
    B1 -. "推論成本回到受害者帳單" .-> V
```

> ［分析］這張圖要讓學員看出一件事：**Mixer 的存在讓「誰在用」與「誰在付」徹底脫鉤**，而且中間還多了一層匯聚，使得受害者從自己的帳單上完全無法反推買方身分。這正是模組 01 教的 Cover 機制，但 GTIG 的資料顯示它已經從「副作用」變成**被刻意設計的產品特性**。

### 3.2 具名的 Mixer 與工具

| 名稱 | 性質 | 原文記載的細節 | 出處 |
|---|---|---|---|
| **Jet Night**（`jet-night[.]com`） | LLM Mixer | 「passed nearly one million dollars in token costs to the victim organization」；「more than 500,000 LLM API calls in less than eight hours」；「an unlimited token plan for approximately $60 USD per month」（對照消費級服務「between $100 and $250 per month」）；在公開 Telegram 頻道公告多次服務中斷 | ［GTIG，逐字］ |
| **`newapi[.]pro`** | LLM Mixer／轉售生態 | 原文稱為「illicit `newapi[.]pro` resale ecosystem」。自訂代理 `ai-relay` 架在仿冒網域上，把流量餵進這個生態 | ［GTIG，逐字］ |
| **new-api** | 開源工具 | 「centralized model hub and gateway」，UNC6993 使用 | ［GTIG，逐字］ |
| **gcli2api** | 開源工具 | 「API proxy tool converting command line interface (CLI) tools into standard frontier model endpoints」 | ［GTIG，逐字］ |
| **ai-relay** | 自訂基礎設施 | 自建代理中繼，架在仿冒網域（lookalike domains）上 | ［GTIG］ |

> ［分析］這張表的教學價值在於**工具鏈幾乎全是開源的**。new-api 與 gcli2api 都是正當的開發者工具（讓團隊統一管理多家模型），攻擊者沒有開發任何新東西，只是把它們指向偷來的金鑰。這對偵測的意義是：**不要指望靠工具指紋抓人**，因為同一支工具在合法團隊手上同樣常見。真正的訊號在身分與用量，不在軟體。

### 3.3 Jet Night 的定價是整篇最值得上課講的一段

把原文的三個數字並排，會得出一個很不舒服的結論：

| 數字 | 數值 | 出處 |
|---|---|---|
| Jet Night 售價 | 約 **60 美元／月**，無限 token | ［GTIG，逐字］ |
| 合法消費級服務 | 約 **100 到 250 美元／月** | ［GTIG，逐字］ |
| Jet Night 轉嫁給單一受害組織的成本 | **近 100 萬美元** | ［GTIG，逐字］ |

> ［分析］賣方用約四分之一的價格提供「無限用量」，是因為**它的邊際成本是零**：推論費用全部記在受害者帳上。這解釋了為什麼 GTIG 判斷行為者會把 LLMjacking 的優先序排在傳統資源竊取（例如挖礦劫持）之上。挖礦劫持要把偷來的算力換成加密貨幣，中間有匯率、手續費與洗錢折損；LLMjacking **直接賣訂閱收現金**，變現路徑短得多。這一層經濟學推論原文沒有明寫，但它是理解整個現象的關鍵，建議在課堂上留時間討論。

### 3.4 初始存取：五條路徑

［GTIG］原文把入口分成幾類，以下依「對本課程學員的重要性」排序：

1. **外洩或被竊的雲端身分憑證（主導向量）**：逐字列出「IAM credentials, Service Account keys, GitHub Personal Access Tokens (PATs), and active session tokens」。
2. **工作階段劫持（最值得單獨教）**：一個假的應用程式入口頁誘使使用者貼上「their raw JSON payload containing an active access token」，藉此「bypass[ing] password and multifactor authentication (MFA) controls」。
3. **聯邦化 token 濫用**：用被竊的企業使用者 IAM 憑證與雲端聯邦 token「programmatically generate fresh access keys to circumvent MFA requirements」。
4. **公開 GitHub 倉庫的金鑰採收**：把公開倉庫裡的企業 LLM API 金鑰抓下來，再用 `max_tokens=1` 的請求逐一驗證。
5. **公開曝險的自架 LLM 端點**：對曝險的 Ollama 端點呼叫 `/api/create`，**註冊攻擊者自己的模型**。

> ［分析］第 2 與第 3 條要合起來看，因為它們指向同一個結論：**MFA 在這個威脅模型下不是充分保護**。MFA 保護的是「登入這個動作」，而這兩條路徑偷的都是**登入成功之後的產物**（access token、聯邦 token）。這就是為什麼 GTIG 的緩解清單裡特別寫「phishing-resistant multi-factor authentication」並補上一句「to ensure that stolen credentials or session tokens cannot be easily exploited」，見第 8.1 節。本課程模組 01 的 GTG-50021 教材已經指出 session token 與 API key 同等值錢，GTIG 的現場資料為這個判斷提供了獨立佐證。

### 3.5 入侵之後：攻擊者在環境裡還做了什麼

這一段是 Anthropic 報告完全看不到的部分，也是本教材最有增量價值的內容。原文記載的行為（逐項，［GTIG］）：

| 階段 | 觀察到的行為 |
|---|---|
| 偵察 | 跨多個雲端區域盤點服務與身分政策 |
| 憑證蒐集 | 複製程式碼庫搜尋硬編碼密鑰；掃描存取日誌找通往次級環境的憑證 |
| 憑證蒐集 | 查詢雲端資料倉儲的 metadata 表，尋找資料庫憑證、管理者密碼與敏感欄位 |
| 提權 | 濫用 token 建立權限，為高權限服務帳號產生臨時憑證 |
| 外傳 | 從密鑰管理服務（secret manager）帶走基礎設施憑證、資料庫密碼與第三方 API 金鑰 |
| 持續存取 | 建立具完整管理權限的未授權 IAM 帳號；對服務角色附加管理政策；在 VM 設定中植入未授權 SSH 金鑰 |
| 掩護 | 建立「disguised as internal billing optimization utilities」的服務帳號；在實例 metadata 注入全環境 SSH 金鑰 |
| 提權（工具層） | 後續叢集利用 **CVE-2026-40217** 攻擊 LiteLLM `/key/regenerate`，把 Virtual Key 提權為 `PROXY_ADMIN` |

> ［分析］「偽裝成內部帳務最佳化工具的服務帳號」這一項值得在課堂上停下來。攻擊者**預期受害者會先從帳單異常察覺**，所以預先在環境裡放一個名字聽起來就是在處理帳單問題的帳號。這是一種針對「受害者最可能的偵測路徑」所做的反偵測設計，層次高於一般的命名混淆。

### 3.6 D1337-KAIROS

原文對這個化名的記載較短，但三個元素都值得記下［GTIG］：

- 把多家前沿 LLM **重新品牌化**（rebranded）後擺在代理端點後面。
- 部署一個使用 **Manus agent framework** 的容器化後門。
- 在多個區域部署 **GPU 實例**。

> ［分析］GPU 實例這一項說明這個叢集不只轉賣 API 存取，還在自己跑模型，業務範圍比純 Mixer 更寬。用 agent 框架做後門則是一個新訊號：**攻擊者的持續存取機制本身也開始 agentic 化**。這條線索與本模組同週另一份教材[ARTEX 與 agentic 攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)直接相連，兩份併讀可以看到 GTIG 在一週內從兩個不同角度描述同一個轉變。

### 3.7 趨勢性結論

GTIG 的展望（［GTIG］）：威脅行為者將**越來越把 LLMjacking 的優先序排在傳統資源竊取（例如挖礦劫持）之上**，因為 Mixer 讓變現速度變快。

---

## 4. 與 Anthropic 2026-09 報告的對照

本節是本模組的核心。以下逐點對照，並連到課程對應教材。

> **重要前提**：本次執行環境無法取得 Anthropic 報告 PDF（見第 12 節），因此本節所有 ［Anthropic］ 內容均**經本課程模組 01 與 07 既有教材轉引**，頁碼沿用該教材標註。這是一層間接引用，學員若要引用到正式文件，請回頭核對 PDF 原文。

### 4.1 Loot／Compute／Cover 三分法在 GTIG 資料上的驗證結果

本課程 [GTG-50021 教材](../01-cyber/GTG-50021-fake-reseller.html)從 Anthropic 報告抽出三字框架，逐字原文為［Anthropic p.30，經本課程教材轉引］：

> 「• **Loot**: Stolen keys and accounts have resale value in established markets;
> • **Compute**: Having the credentials means that their attack workloads can run at someone else's expense;
> • **Cover**: The activity is attributed to the credential's legitimate owner.」

逐項檢查 GTIG 的資料：

| 框架項目 | Anthropic 的說法 | GTIG 資料的對應 | 驗證結果 |
|---|---|---|---|
| **Loot** | 「resale value in **established markets**」 | Jet Night 的訂閱定價（約 60 美元／月無限用量）、`newapi[.]pro` 轉售生態、公開 Telegram 客服頻道 | **強化，且具體化**。Anthropic 只說「市場已成形」，GTIG 給出了定價、商品形態與客服管道。這是本次對照中增量最大的一項。 |
| **Compute** | 「run at someone else's expense」 | 單日逾 10 萬美元、累計達 100 萬美元；Jet Night 單一受害組織近 100 萬美元 | **強化，並量化**。Anthropic 未給金額，GTIG 給了三個量級。 |
| **Cover** | 「attributed to the credential's legitimate owner」 | Mixer 的 **aggregate** 動作把多受害者金鑰混成一池 | **強化，且機制升級**。Anthropic 描述的 Cover 是竊用金鑰的**副作用**；GTIG 顯示匯聚層把它變成**刻意的產品設計**，受害者連買方是誰都無法從帳單反推。 |

> ［分析］三項全部獲得獨立來源支持，而且 GTIG 在每一項上都補了 Anthropic 沒有的量化或機制細節。這是一次成功的交叉驗證。但要提醒學員注意**驗證的是什麼**：兩份報告共同支持的是「這個生態存在、且具備這三種誘因」，**不是**「這個生態的規模有多大」。規模問題兩邊都沒有分母，見第 12 節。

### 4.2 Anthropic 已經先用了「LLMjacking」這個詞

本課程 [GTG-50021 教材](../01-cyber/GTG-50021-fake-reseller.html)第 1 節第 8 點已經把該案放進「LLMjacking 生態鏈」來理解，並描述鏈條為「外洩金鑰 → 掮客 → 轉售商 → 惡意使用者」。GTIG 的 Mixer 模型基本上就是這條鏈的中段，但把「掮客」與「轉售商」兩格合併成一個有技術實體的變現層，並給出了它的工具（new-api、gcli2api、ai-relay）。

| 本課程教材的鏈條 | GTIG 的對應 | 差異 |
|---|---|---|
| 外洩金鑰 | 五條初始存取路徑（第 3.4 節） | **GTIG 大幅細化**。Anthropic 只說金鑰「最常來自合法客戶不慎外洩」並列舉 GitHub、行動 App、Docker、網站、聊天機器人［Anthropic p.30，經本課程教材轉引］；GTIG 補上雲端身分 token、聯邦 token 與 session 劫持三條 Anthropic 未提的路徑 |
| 掮客 | （合併進 Mixer） | GTIG 未單獨描述掮客角色，但「division of labor」的陳述暗示它存在 |
| 轉售商 | LLM Mixer | **GTIG 給出技術實體與定價**，Anthropic 只有行為描述 |
| 惡意使用者 | underground subscribers | 兩邊都未揭露買方做了什麼。**共同盲區**，見第 12 節 |

### 4.3 GTG-50020 與 GTIG 的「分工」判斷互相印證

本課程 [GTG-50020 教材](../01-cyber/GTG-50020-ai-supply-chain.html)記載：該行為者對某 AI 廠商的自動化評測沙箱注入惡意指令，騙出沙箱持有的、**來自多家供應商的生產 AI API 金鑰**；取得後「自動切換成使用受害者的金鑰而非自己的」，並在約四天內攻擊約三十家 AI 公司［Anthropic，經本課程教材轉引］。

對照 GTIG 的「division of labor between threat actors establishing initial access ... and operators managing downstream monetization infrastructure」：

- **一致之處**：兩邊都顯示「取得金鑰」與「使用金鑰」是可以分離的動作，而且取得方有強烈動機大規模化（三十家、四天）。
- **相異之處**：GTG-50020 的案例裡，**同一個行為者既偷也用**（它自己切換成受害者金鑰繼續攻擊）；GTIG 強調的是**跨行為者的分工**。
- ［分析］這個差異不必然矛盾，更可能是**同一個生態的兩個發展階段**：早期行為者自己偷自己用，成熟後出現專業變現層。但這是推論，兩份報告都沒有時序證據支持這個演化敘事，學員不應把它當結論。

### 4.4 「Anthropic 自己的系統沒有被入侵」這句話，在 GTIG 資料上得到印證

本課程教材記載 Anthropic 在報告中兩度澄清歸因邊界［經本課程教材轉引］：「In every instance, the API keys involved were stolen from Anthropic customers' environments. Anthropic's own systems were not compromised」（p.14–15，對 GTG-50014）與「the keys involved were customers' keys stolen from customers' environments. The actor never compromised Anthropic's own systems」（p.31，對 GTG-50020）。

GTIG 的整篇報告**完全支持這個方向**：所有初始存取路徑都位於**客戶的雲端環境**（設定錯誤的 Service Account、公開倉庫的金鑰、被劫持的 session、曝險的自架端點），沒有任何一條是模型供應商自身被入侵。

> ［分析］這是本次對照中少見的「由完全獨立的第三方、在不同觀測位置上，證實了當事平台的自我澄清」。在情報判讀上值得特別標記：平台的自我澄清通常應該打折（它有利益衝突），但當一個沒有利益關係的 IR 廠商從受害者環境內部看到同樣的圖像時，這個折扣可以收回。這個案例適合用來教「什麼情況下可以提高對當事方陳述的信賴」。

### 4.5 非法蒸餾的對照：轉售 vs 蒸餾是兩種不同的竊取

本課程 [GTG-16002 Moonshot 教材](../07-distillation/GTG-16002-moonshot.html)描述的是「掛 Kimi 賣 Claude」：用 5,380 個詐欺帳號組成的 proxy service network，把 Kimi 前端的請求改導到 Claude API［Anthropic p.148–149，經本課程教材轉引］。

這與 GTIG 的 Mixer **表面上很像（都是代理轉售），本質上不同**：

| 面向 | GTG-16002（Moonshot） | GTIG 的 LLM Mixer |
|---|---|---|
| 誰付錢 | **行為者自己付**（假帳號、盜刷卡） | **受害者付**（被竊的企業金鑰） |
| 目的 | 取得**訓練資料**（思維鏈）用於蒸餾 | 取得**推論服務**轉售獲利 |
| 買方知情程度 | Kimi 的終端使用者**不知道**背後是 Claude | 地下訂閱者**知道**這是盜用存取 |
| 對平台的損害 | 模型能力被複製 | 客戶被盜刷、歸因被污染 |
| 本課程模組 | [07 非法蒸餾](../07-distillation/00-distillation-intro-and-mitigations.html) | 01 網路行動 |

> ［分析］這張表是本教材給課堂的一個重要釐清。學員很容易把「代理轉售 Claude」一律歸成同一類，但**付費者是誰**這一欄把兩者徹底分開：Moonshot 是在買（用詐欺手段買），Mixer 是在偷。前者的防線是身分驗證與地理管制，後者的防線是客戶端的 IAM 與日誌。兩者需要完全不同的對策，混為一談會導致防禦資源配錯位置。

### 4.6 沒有對應的部分（明確說明）

以下 GTIG 的內容在 Anthropic 2026-09 報告中**找不到對應**（依本課程既有教材判斷）：

- **雲端稽核日誌層級的偵測構想**（AWS／Azure／GCP 的具體 API 操作名稱）。Anthropic 的處置手段在模型端，不涉及客戶雲端日誌。
- **Mixer 的定價與商品形態**。Anthropic 報告只說市場已成形。
- **CVE-2026-40217（LiteLLM 提權）**。Anthropic 報告未提及模型閘道軟體的漏洞。
- **日誌規避行為**（停用 Bedrock 模型呼叫日誌、刪除 Azure diagnostic settings）。這一類在模型供應商端不可見。

反向來說，Anthropic 報告有而 GTIG **沒有**的：

- **攻擊者用這些存取權實際生成了什麼內容**。GTIG 完全看不到模型端的對話，這是它最大的結構性盲區。
- **組織層級歸因與執法處置**。
- 其他相關教材：[GTG-50014 ShinyHunters](../01-cyber/GTG-50014-shinyhunters.html)（犯罪產業鏈的六階段流程）、[模組 01 章節導論](../01-cyber/00-cyber-trends-and-skills.html)（uplift 三軸）、[跨案例分析](../shared/01-cross-cutting-analysis.html)（AI 作為勞動力、防線四種失效模式）、[證據與方法](../shared/04-evidence-and-methods.html)（來源獨立性判準）。

---

## 5. TTP 與 MITRE ATT&CK 對應

技術 ID 以 ATT&CK v16 至 v17 為準。LLMjacking 橫跨「雲端入侵」與「AI 系統濫用」兩個領域，因此同時對照 ATT&CK Enterprise 與 MITRE ATLAS，並標示框架缺口。

| 戰術 | 技術 ID | 本報告的具體作法 | 偵測構想 |
|---|---|---|---|
| Reconnaissance | T1593.003 Search Open Websites/Domains: Code Repositories | 從公開 GitHub 倉庫採收企業 LLM API 金鑰 | 自家組織的公開倉庫密鑰掃描（GitHub／GitLab secret scanning） |
| Initial Access | T1078.004 Valid Accounts: Cloud Accounts | 被竊 IAM 憑證、Service Account key、GitHub PAT | 身分來源異常：管理存取來自未見過的 ASN、託管商或地理位置 |
| Initial Access | T1550.001 Use Alternate Authentication Material: Application Access Token | 工作階段劫持頁面誘使使用者貼出含作用中 token 的 raw JSON payload | 同一 token 出現於多個不相關來源 IP；token 使用模式與擁有者基線不符 |
| Initial Access | T1190 Exploit Public-Facing Application | 曝險 Ollama 端點呼叫 `/api/create` 註冊攻擊者自有模型 | 自架推論端點的對外曝險稽核；非預期的模型註冊事件 |
| Defense Evasion | T1621 Multi-Factor Authentication Request Generation（相鄰）／聯邦 token 濫用 | 用聯邦 token 程式化產生新存取金鑰以繞過 MFA | 短期內大量 `AssumeRole`／token 交換；新金鑰產生與既有 session 不匹配 |
| Discovery | T1526 Cloud Service Discovery | `ListFoundationModels`、`ListInferenceProfiles`、`GetFoundationModelAvailability`（AWS）；`ListModels`、`ListEndpoints`、`ListPublisherModels`（GCP） | **本報告最可直接落地的一組偵測**，見第 8.2 節 |
| Discovery | T1580 Cloud Infrastructure Discovery | 跨多區域盤點服務與身分政策 | 單一身分短時間內跨多區域列舉 |
| Credential Access | T1552.001 Unsecured Credentials: Credentials In Files | 複製程式碼庫搜尋硬編碼密鑰；查詢資料倉儲 metadata 表 | 資料倉儲 metadata 表的異常查詢；大量 repo clone |
| Credential Access | T1555.006 Credentials from Password Stores: Cloud Secrets Management Stores | 從 secret manager 取出基礎設施憑證、DB 密碼、第三方 API 金鑰 | secret manager 讀取量異常；單一身分讀取多個不相關密鑰 |
| Privilege Escalation | T1068 Exploitation for Privilege Escalation | **CVE-2026-40217**：LiteLLM `/key/regenerate` 把 Virtual Key 提權為 `PROXY_ADMIN` | 模型閘道的版本盤點與修補；`/key/regenerate` 呼叫稽核 |
| Persistence | T1136.003 Create Account: Cloud Account | 建立具完整管理權限的未授權 IAM 帳號；偽裝成「internal billing optimization utilities」 | 新服務帳號的命名與用途稽核；**特別注意名稱與帳務／成本相關者**（反偵測設計） |
| Persistence | T1098.001 Account Manipulation: Additional Cloud Credentials／T1098.003 Additional Cloud Roles | 對服務角色附加管理政策；自行產生額外 API 金鑰 | 政策附加事件告警；金鑰產生速率 |
| Persistence | T1098.004 Account Manipulation: SSH Authorized Keys | 在 VM 設定與實例 metadata 注入未授權 SSH 金鑰 | 實例 metadata 變更稽核 |
| Defense Evasion | T1562.008 Impair Defenses: Disable or Modify Cloud Logs | `DeleteModelInvocationLoggingConfiguration`（AWS）；`Microsoft.Insights/diagnosticSettings/delete`（Azure）；`ListSinks`／`GetSink`（GCP） | 原文明言非 IaC 來源的停用日誌呼叫「should be treated as high severity」 |
| Command and Control | T1071.001 Application Layer Protocol: Web Protocols | 代理端點（new-api、gcli2api、ai-relay）架在仿冒網域上 | 對未見過的外部端點的持續連線 |
| **Impact（核心）** | **T1496.004 Resource Hijacking: Cloud Service Hijacking** | `Converse`、`InvokeModel`、`InvokeModelWithResponseStream`（AWS）等推論呼叫；單日逾 10 萬美元 | 用量與帳單告警；granular API quota；spending cap |
| Impact | T1657 Financial Theft（相鄰） | 推論成本轉嫁受害者 | 預算告警 |
| ATLAS | AML.T0040 ML Model Inference API Access | 透過被竊憑證取得模型推論服務 | 平台側：同一金鑰跨多個不相關 ASN |

### 5.1 框架缺口（本報告暴露出的三個）

| 缺口 | 說明 | 為什麼 ATT&CK 接不住 |
|---|---|---|
| **被竊推論存取權的轉售市場** | LLM Mixer 的 aggregate 與 resell 動作 | ATT&CK 描述攻擊者在受害者網路裡的行為，不描述**戰利品的下游市場結構**。T1496.004 只蓋到「劫持」，蓋不到「轉售」 |
| **憑證驗證掃描（credential validation sweep）** | `max_tokens=1`、zero-temperature ping | 這是一個**偵察性質的、極低訊號的動作**，發生在受害者的 API 端而非網路內。ATT&CK 沒有「驗證被竊憑證是否仍有效」的技術條目 |
| **模型閘道中介層** | LiteLLM、new-api、gcli2api 這一層 | 這是 AI 時代新增的基礎設施層。ATT&CK 有 T1068 可對應其漏洞，但沒有描述**這一層本身作為攻擊面**的結構 |

> ［分析］第二項是本報告對偵測工程最實際的貢獻，也是框架缺口最明顯的一處。建議 CTI 團隊自行在內部知識庫建立這個條目，不要等框架更新。

---

## 6. 圖表判讀

**本節有一個誠實的限制必須先講**：本次取用原文的方式是 WebFetch 的 markdown 轉換，**圖片與圖說（figure caption）在轉換過程中未被保留**。因此本教材**無法逐張描述本報告的圖表**，也無法確認原文共有幾張圖。這一點列入第 12 節。

可以確認的是，原文有幾組**以表格或清單形式呈現的結構化內容**，它們在教學上的功能等同圖表，以下逐組判讀：

### 6.1 三家雲端供應商的稽核日誌操作對照（本報告最有價值的結構化內容）

原文按 AWS／Azure／GCP 分組，列出應監看的具體 API 操作名稱，並且**每組都用同一套四個分類**：資源濫用（resource exploitation）、偵察（reconnaissance）、模型解鎖／啟用、日誌規避（logging evasion）。

| 分類 | AWS（CloudTrail，`bedrock.amazonaws.com`） | Azure（`Microsoft.CognitiveServices`） | GCP（`aiplatform.googleapis.com`） |
|---|---|---|---|
| 資源濫用 | `Converse`、`InvokeModel`、`InvokeModelWithResponseStream` | 對 Completions／Chat Completions 端點的高量 POST（Diagnostic Logs）；`accounts/deployments/write`（Activity Logs） | `PredictionService.Predict`、`.GenerateContent`、`.StreamGenerateContent`（Data Access logs，**預設關閉**） |
| 節流與錯誤尖峰 | `ThrottlingException`、`ValidationException`、`ResourceNotFoundException` | （原文未列對應項） | （原文未列對應項） |
| 偵察 | `ListFoundationModels`、`ListInferenceProfiles`、`GetFoundationModelAvailability` | `accounts/read`、`accounts/deployments/read` | `ModelService.ListModels`、`EndpointService.ListEndpoints`、`PublisherModelService.ListPublisherModels` |
| 模型解鎖／服務啟用 | `PutUseCaseForModelAccess`、`CreateFoundationModelAgreement` | （原文未列對應項） | `ServiceUsage.EnableService` |
| 日誌規避 | `GetModelInvocationLoggingConfiguration`、`PutModelInvocationLoggingConfiguration`、`DeleteModelInvocationLoggingConfiguration` | `diagnosticSettings/read`、`/write`、`/delete` | `IAMPolicy.GetIamPolicy`、`ConfigServiceV2.ListSinks`、`GetSink` |

- **核心訊息**：三家的操作名稱不同，但**攻擊者的行為序列完全一樣**：先偵察有哪些模型、再解鎖／啟用服務、然後大量呼叫、同時處理日誌。
- **課堂用法**：把這張表投影出來，遮住操作名稱，只留下左欄的分類，讓學員先推論「如果你是攻擊者，進到一個雲端環境想盜用 LLM，你會依序做哪四件事」，再揭露答案。這比直接給表格有效得多。
- ［分析］**GCP 那一列有一個陷阱必須講**：`Predict` 與 `GenerateContent` 屬 Data Access logs，而**這類日誌預設是關閉的**。也就是說，在預設設定下，GCP 環境裡最關鍵的「模型被呼叫了多少次」這個證據**根本不存在**。這不是 GTIG 的疏漏，原文自己標註了「disabled by default」。對台灣的雲端使用者，這是一個可以立刻去檢查的設定項，見第 10.4 節。

### 6.2 緩解措施清單（17 項）

原文的緩解章節以「Mitigation and Remediation」為標題，開頭逐字寫：

> 「To prevent attackers from abusing Cloud LLM services, defenders should prioritize Identity and Access Management (IAM) and supply chain security, two of the most common pathways for gaining access to and abusing Cloud services.」

- **類型**：粗體小標＋說明句的條列，共 17 項。
- **核心訊息**：開場句就把 17 項收束成兩個優先序：**IAM 與供應鏈安全**。
- **課堂用法**：讓學員把 17 項分類到「我們組織已經做了／做了但沒涵蓋 LLM／完全沒做」三格。多數組織會發現第二格最滿，因為既有的 IAM 與密鑰管理流程通常沒有把 LLM 端點納入範圍。

---

## 7. IOC 與技術指標

### 7.1 原文公開的 IOC

原文的 IOC 表**只有兩筆**，並說明完整集合放在 GTI Collection（需註冊帳號取用）。

| 指標（已 defang） | 類型 | 原文描述 | 偵測價值與壽命 |
|---|---|---|---|
| `jet-night[.]com` | 網域 | LLM Mixer | **價值中、壽命短**。這是一個對外營運的商業服務，網域容易更換；但它有公開 Telegram 頻道，**該頻道的持續追蹤價值高於網域本身**。可用於回溯既有日誌 |
| `newapi[.]pro` | 網域 | LLM Mixer | **價值中、壽命短**。原文稱其為「resale ecosystem」，暗示不只單一網域。自訂代理 `ai-relay` 架在仿冒網域上餵入此生態，**仿冒網域未公開** |

> **安全紅線提醒**：以上兩個網域僅供日誌回溯比對，**本教材與讀者均不得對其進行連線、DNS 查詢或任何互動式查詢**。

### 7.2 原文的一處內部不一致（必須記錄）

原文正文使用 defang 寫法 `newapi[.]pro`，但 IOC 表中寫成未 defang 的 `newapi.pro`。這是**原文的內部不一致**，不是本教材的轉錄錯誤。本教材一律採 defang 形式。

> ［分析］這個小瑕疵本身有教學價值：即使是頂級威脅情報廠商的公開報告，defang 處理也可能在不同區塊不一致。任何自動化 IOC 擷取管線都必須同時處理 defang 與未 defang 兩種形式，否則會漏掉或誤連。

### 7.3 比 IOC 更有用的行為指標

原文的設計明顯是**行為導向而非 IOC 導向**。以下三類指標的偵測價值與壽命都遠高於上面兩個網域：

| 指標類型 | 具體內容 | 壽命 |
|---|---|---|
| 憑證驗證掃描 | `max_tokens=1`、zero-temperature ping | **長**。這是手法的結構特徵，難以規避（攻擊者必須驗證金鑰） |
| 服務啟用事件 | 未授權的 LLM 服務啟用（AWS `PutUseCaseForModelAccess`、GCP `EnableService`） | **長**。原文要求「treat any unauthorized enablement as a critical security event」 |
| 日誌設定變更 | 非 IaC 來源的日誌停用呼叫 | **長**。原文標為 high severity |
| 命名慣例 | 聽起來像帳務／成本最佳化工具的新服務帳號 | **中**。容易被攻擊者改名，但反映一種穩定的反偵測思路 |

---

## 8. 該機構的偵測、處置與防線缺口

### 8.1 GTIG／Mandiant 做了什麼

- **資料來源**：多起 2026 年的 Mandiant 事件回應案件，跨多家雲端與 LLM 供應商，加上 GTIG 研究遙測與地下論壇／Telegram 觀察。
- **處置角色**：與 Anthropic 根本不同。Anthropic 是**平台方**，能封號、能做組織層級歸因、能部署分類器。GTIG／Mandiant 是**顧問與情報方**，它的「處置」是協助個別受害者收束環境、並把偵測內容交付給產品（Google SecOps 規則、GTI Collection）。
- **交付物**：17 項緩解措施、三家雲端的稽核日誌監看清單、完整 IOC 集合（GTI Collection，需註冊）。
- **逐字的核心偵測主張**：「Defenders should prioritize detection of modifications to LLM accounts and services and treat any unauthorized enablement as a critical security event.」

### 8.2 最值得學習的三條偵測設計

1. **先抓驗證，不要只抓濫用**。原文逐字：「Monitor model gateway and API access logs for anomalous, low-volume requests (such as `max_tokens=1` or zero-temperature pings). Attackers frequently use these micro-transactions for stealthy credential validation sweeps prior to launching large-scale infrastructure abuse.」
   ［分析］這條規則的優越之處在**時序**：它觸發於大規模盜用**之前**。而且它的分母極小（正常應用幾乎不會發出 `max_tokens=1` 的請求），所以不需要複雜的基線建模。本模組要求未經實測的規則寫成假說，因此這裡明確標示：**這是一條有良好理論基礎的假說，但本教材未在任何真實環境實測其誤報率**。合法反例確實存在，例如健康檢查探針（health check probe）與金鑰輪替後的連通性測試，都可能產生極短回應的請求；部署前必須先把這類已知良性來源列入白名單。

2. **把「未授權的服務啟用」當關鍵事件，而非設定變更**。多數組織把「啟用一個新的雲端服務」視為日常營運事件，但在 LLMjacking 的威脅模型下，這是攻擊者**必須**做的一步（因為他們需要的模型通常尚未在受害者帳戶中啟用）。把它從「資訊」升級為「關鍵」是一個低成本、高效益的分類調整。

3. **針對分工做偵測分層**。既然初始存取方與變現方是不同人，偵測也應分兩層：身分層（誰進來了）與用量層（誰在花錢）。只做其中一層會漏掉另一半。
   ［分析］這一點原文沒有明說，是從它的「division of labor」陳述推出的。但它有實務意義：如果你的告警只綁在帳單異常上，你抓到的永遠是變現階段，而那時損害已經發生。

### 8.3 防線缺口與未揭露之處

| 缺口 | 說明 |
|---|---|
| **GCP Data Access logs 預設關閉** | 最關鍵的推論呼叫證據，在預設設定下不存在。原文標註了這個事實，但**沒有說明在這些 IR 案件中有多少比例的受害者實際開啟了這類日誌**。這直接影響「GTIG 看到的規模是否被系統性低估」 |
| **Azure 分類不完整** | 第 6.1 節的表中，Azure 欄在「節流與錯誤尖峰」及「模型解鎖」兩列沒有對應項。原文未說明是 Azure 無對應操作，或僅是未列出 |
| **完整 IOC 需註冊帳號** | 公開的只有兩個網域。這降低了報告的可重現性，也使獨立研究者難以驗證規模主張 |
| **觀察期間未明確界定** | 全文沒有給出統一的監測窗口，只有零散的「mid-2026」「in 2026」「late August 2026」等錨點。這使得任何「成長趨勢」的推論都缺乏基準 |
| **買方行為完全未揭露** | 地下訂閱者買到存取權之後做了什麼，原文沒有任何資料。這與 Anthropic 報告形成**共同盲區**：Anthropic 看得到對話但看不到市場，GTIG 看得到市場但看不到對話 |
| **未說明受害者樣本的選取方式** | 這些 IR 案件如何被納入本報告、是否為全部案件或選取樣本，原文未說明 |

---

## 9. 第三方驗證與外部來源

> **本節的執行限制**：本次執行環境的網路僅能連通 `cloud.google.com` 與 `www.anthropic.com`（見第 12 節），因此以下第三方來源**均未逐篇取回原文**，僅依搜尋結果摘要層級記錄。所有條目的驗證狀態一律標為「僅引述原報告（未取回原文核對）」，**不可視為獨立查證**。

| 來源 | URL | 日期 | 驗證狀態 |
|---|---|---|---|
| The Hacker News | `https://thehackernews.com/2026/11/google-warns-llmjacking-attacks-are.html` | 2026-11 | **僅引述原報告（未取回原文核對）**。標題聚焦 100 萬美元雲端帳單 |
| SiliconANGLE | `https://siliconangle.com/2026/11/02/google-finds-llmjacking-attackers-running-up-100k-a-day-in-fraudulent-cloud-charges/` | 2026-11-02 | **僅引述原報告（未取回原文核對）** |
| Dark Reading | `https://www.darkreading.com/cloud-security/llmjacking-thriving-cybercriminal-enterprise` | 2026-11 | **僅引述原報告（未取回原文核對）** |
| eWeek | `https://www.eweek.com/news/llmjacking-stolen-ai-credentials-enterprise-bills/` | 2026-11 | **僅引述原報告（未取回原文核對）** |
| iTWire | `https://itwire.com/business-it-news/security/google-warns-of-llmjacking-as-cybercriminals-hijack-enterprise-ai-access` | 2026-11 | **僅引述原報告（未取回原文核對）** |

### 9.1 本報告是不是單一來源情報？

**是。** 關於 LLMjacking 生態的**所有具體數字與具名實體**（Jet Night 的定價與金額、UNC6993 的行為、500,000 次呼叫、CVE-2026-40217 的利用）都只有 GTIG／Mandiant 一個來源。上表五家媒體全部是對同一份報告的轉述，**不構成獨立佐證**。本模組導論的規則在此適用：三家轉述同一線索仍可能是單一資料。

### 9.2 但「LLMjacking 這個現象存在」有獨立佐證

必須把兩個層次分開：

| 主張層次 | 證據狀態 |
|---|---|
| 「盜用他人 AI 憑證並轉售的生態存在，且具 Loot／Compute／Cover 三種誘因」 | **有兩個獨立來源**：Anthropic 2026-09 報告（模型端遙測）與本報告（受害者雲端環境）。觀測位置不重疊，屬實質獨立 |
| 「Jet Night 收費 60 美元／月」「單日 10 萬美元」「500,000 次呼叫／8 小時」 | **單一來源**（GTIG）。無法獨立驗證 |
| 「LLMjacking 的規模正在超越挖礦劫持」 | **單一來源的前瞻判斷**，且原文未給分母。應視為 GTIG 的評估，不是已驗證事實 |

> ［分析］這個三層切分是本教材要學員帶走的方法論。同一份報告裡的不同主張，證據強度可以差很多；把整份報告當成一個「已驗證／未驗證」的二元判斷，是 CTI 工作最常見的錯誤之一。

---

## 10. 課程教學設計

### 10.1 核心教學要點

1. **交叉驗證的正確做法是先問觀測位置**。兩份報告的結論一致，只有在它們的資料來源實質獨立時才提升可信度。本案的 Anthropic 與 GTIG 恰好是一個好例子（模型端 vs 受害者環境端），而第 9 節的五家媒體則是一個反例（全部轉述同一份報告）。
2. **AI 憑證必須與正式環境憑證同級管理**。本報告的所有初始存取路徑都是傳統的雲端身分問題，沒有一條是「AI 特有的新漏洞」。這個發現對組織的意義是：**不需要新買一套 AI 安全產品，但必須把 LLM 端點納入既有的 IAM、密鑰管理與日誌範圍**。
3. **MFA 不是這個威脅模型下的充分保護**。session token 劫持與聯邦 token 濫用都繞過 MFA，因為它們偷的是驗證之後的產物。
4. **偵測要抓在變現之前**。`max_tokens=1` 驗證掃描是整篇最有價值的偵測構想，因為它觸發於損害發生前。
5. **「代理轉售」不是單一現象**。第 4.5 節的表把「偷用（Mixer）」與「詐購（Moonshot）」分開，兩者防線完全不同。
6. **預設關閉的日誌等於沒有證據**。GCP Data Access logs 的預設狀態，決定了事後能不能回答「被呼叫了幾次」。

### 10.2 課堂討論題

1. GTIG 判斷 LLMjacking 將超越挖礦劫持成為優先選項，但全文沒有給出任何一個分母（受害組織總數、佔雲端入侵案件比例）。在沒有分母的情況下，一個 CTI 團隊應不應該把這個判斷寫進自己的年度風險評估？如果要寫，該怎麼標註？
2. Anthropic 說「我們自己的系統沒有被入侵」，GTIG 的資料支持這個說法。但 Anthropic 是利益相關方。**在什麼條件下，第三方的印證足以讓我們收回對當事方陳述的折扣？** 如果印證方是 Google（同為模型供應商，有競爭關係），這個條件變不變？
3. Jet Night 用約 60 美元／月賣「無限用量」，而合法服務要 100 到 250 美元。如果一個組織的員工自行訂閱了這種服務來工作，該組織在法律上與資安上各自面臨什麼？這是採購治理問題、資安問題，還是人力資源問題？
4. 本報告的完整 IOC 必須註冊 Google 帳號才能取得。威脅情報廠商把關鍵指標放在需註冊的平台後面，**對整體防禦生態是淨正面還是淨負面**？小型組織與公部門的立場是否不同？
5. 第 8.2 節第一條偵測規則（`max_tokens=1`）在理論上很漂亮，但本教材明確標示未經實測。請設計一個**最小可行的驗證計畫**：需要哪些遙測、多長的觀察期、如何估算誤報率、以及要先把哪些合法來源列入白名單？
6. 攻擊者建立「偽裝成內部帳務最佳化工具」的服務帳號，是針對受害者最可能的偵測路徑（帳單異常）所做的反制。這種「攻擊者預判防禦者的偵測邏輯」的現象，對我們設計偵測規則時的**保密程度**有什麼啟示？公開發表偵測規則（像 GTIG 這樣）是不是在幫攻擊者？

### 10.3 桌面演練建議

**演練名稱**：「帳單來了才發現」（90 分鐘，不涉及任何攻擊操作）

- **情境設定**（講師提供合成資料，不使用真實環境）：某台灣中型金融科技公司，月中收到雲端供應商的預算告警，顯示 LLM 推論費用較上月成長 40 倍。學員分成三組：雲端團隊、SOC、法遵與採購。
- **第一回合（25 分鐘）**：只給帳單資料。各組列出「我接下來要調的三個日誌」。講師此時揭露一個關鍵事實：**該公司的 GCP Data Access logs 從未開啟**。讓學員面對「最想看的證據不存在」這個現實，並重新規劃調查路徑。
- **第二回合（25 分鐘）**：提供合成的 IAM 事件日誌，其中包含一個名為 `billing-cost-optimizer-sa` 的服務帳號（對應第 3.5 節的反偵測設計）。觀察有多少組會把它當成正常的成本管理工具而跳過。這是本演練的核心教學時刻。
- **第三回合（25 分鐘）**：法遵與採購組報告。議題：被盜用的金鑰產生的推論成本，責任歸屬如何認定？若該金鑰是外洩在公開 GitHub 倉庫，對保險理賠與供應商合約有什麼影響？
- **收束（15 分鐘）**：對照第 6.1 節的表，檢查各組的調查路徑漏了哪一類操作。產出一份該公司的「LLM 端點日誌開啟清單」。
- **安全紅線**：全程使用合成日誌；不連線第 7 節的任何網域；不實際操作任何雲端環境。

### 10.4 對台灣的意涵

1. **立刻可檢查的一件事**：如果組織使用 GCP Vertex AI，去確認 **Data Access logs 是否已開啟**。這是本報告最可操作、成本最低的一個行動項。AWS Bedrock 與 Azure 的對應項見第 6.1 節。
2. **公開倉庫的金鑰外洩是台灣的高風險面**。本報告記載攻擊者系統性採收 GitHub 公開倉庫的企業 LLM 金鑰。台灣有大量中小型軟體團隊與外包開發，且公部門專案常有承包商在公開平台協作。建議把「LLM API 金鑰」明確列入既有的密鑰掃描規則，而不是假設現有規則已涵蓋（多數 secret scanning 的規則集對新興模型供應商的金鑰格式覆蓋不完整）。
3. **與本課程既有的台灣相關教材的關係**。本模組已收錄[數位發展部《公部門人工智慧應用參考手冊》](moda-2026-01-public-sector-ai-playbook.html)。該手冊處理的是「導入 AI 時的資安驗收」，本報告補上的是**導入之後的持續監控**，特別是金鑰生命週期與用量稽核。兩者併讀可以形成一份較完整的公部門 AI 治理檢查表。
4. **轉售商風險的在地版本**。本課程 [GTG-50021 教材](../01-cyber/GTG-50021-fake-reseller.html)已指出「折扣轉售」的結構性風險。台灣市場對「代購／代理 AI 服務」有實際需求（部分供應商的付款或地區限制），這使得組織更容易接觸到不明中介。本報告的 Jet Night 定價資料（約四分之一價格）提供了一個具體的識別線索：**當報價明顯低於供應商的官方成本結構時，差額必然來自某處**。
5. **帳單告警是台灣中小企業唯一可能有的偵測能力**。多數台灣中小企業沒有 SOC、沒有 SIEM，也不會開啟 Data Access logs。對這類組織，現實的建議不是部署第 8.2 節的規則，而是**設定雲端預算上限（spending cap）與 API quota**，這是原文 17 項緩解措施中成本最低、且不需要任何安全人力的兩項。

---

## 11. 關鍵原文引文

1. > 「LLM Mixers function as illicit routing gateways that proxy, aggregate, and resell unauthorized LLM access to underground subscribers.」
   > **譯**：LLM Mixer 作為非法的路由閘道運作，負責代理、匯聚並轉售未經授權的 LLM 存取權給地下訂閱者。
   > （出處：LLM Mixers 段）

2. > 「Fraudulent charges associated with resource consumption exceeding $100,000 USD in a single day.」
   > **譯**：與資源消耗相關的詐欺性費用，單日超過 10 萬美元。
   > （出處：概述段）

3. > 「Cumulative charges at some organizations reaching $1 million USD before access was revoked.」
   > **譯**：部分組織在存取權被撤銷之前，累計費用達到 100 萬美元。
   > （出處：概述段）

4. > 「Jet Night passed nearly one million dollars in token costs to the victim organization.」
   > **譯**：Jet Night 把將近一百萬美元的 token 成本轉嫁給受害組織。
   > （出處：Jet Night 段）

5. > 「a division of labor between threat actors establishing initial access to compromised environments and operators managing downstream monetization infrastructure」
   > **譯**：在「建立對受害環境初始存取」的威脅行為者與「管理下游變現基礎設施」的操作者之間，存在分工。
   > （出處：LLM Mixers 段）

6. > 「GTIG has identified a diverse set of financially motivated threat clusters operating out of multiple regions globally.」
   > **譯**：GTIG 已識別出一組多樣的、財務動機的威脅叢集，分布於全球多個地區運作。
   > （出處：行為者段）

7. > 「Monitor model gateway and API access logs for anomalous, low-volume requests (such as `max_tokens=1` or zero-temperature pings). Attackers frequently use these micro-transactions for stealthy credential validation sweeps prior to launching large-scale infrastructure abuse.」
   > **譯**：監看模型閘道與 API 存取日誌中異常的低量請求（例如 `max_tokens=1` 或零溫度的 ping）。攻擊者經常在發動大規模基礎設施濫用之前，用這些微型交易進行隱密的憑證驗證掃描。
   > （出處：緩解措施段，Validation Sweep Monitoring）

8. > 「Defenders should prioritize detection of modifications to LLM accounts and services and treat any unauthorized enablement as a critical security event.」
   > **譯**：防禦者應優先偵測對 LLM 帳號與服務的修改，並把任何未經授權的啟用視為關鍵安全事件。
   > （出處：偵測與獵捕段）

9. > 「To prevent attackers from abusing Cloud LLM services, defenders should prioritize Identity and Access Management (IAM) and supply chain security, two of the most common pathways for gaining access to and abusing Cloud services.」
   > **譯**：為防止攻擊者濫用雲端 LLM 服務，防禦者應優先處理身分與存取管理（IAM）以及供應鏈安全，這是取得並濫用雲端服務最常見的兩條途徑。
   > （出處：緩解與修復段開頭）

---

## 12. 未能驗證之處與研究限制

### 12.1 本教材自身的執行限制（必須最先交代）

| 限制 | 影響 |
|---|---|
| **無法取得 Anthropic 報告 PDF** | 本次執行環境中，`Anthropic-Detecting-and-countering-091026.pdf` 不在版控內（repo 未收錄該檔），因此第 4 節所有 ［Anthropic］ 內容均**經本課程模組 01 與 07 既有教材轉引**，屬二手引用。頁碼沿用既有教材標註，**本教材未直接核對 PDF 原文**。要用於正式文件者請回頭核對 |
| **網路僅能連通兩個網域** | 本次執行只有 `cloud.google.com` 與 `www.anthropic.com` 可連。`openai.com`、`www.ncsc.gov.uk`、`www.enisa.europa.eu`、`www.microsoft.com`、`arxiv.org` 等固定掃描來源全部 DNS 解析失敗。因此第 9 節的第三方來源**全部未取回原文**，僅達搜尋結果摘要層級 |
| **圖表未能取得** | WebFetch 的 markdown 轉換未保留圖片與圖說，因此第 6 節**無法逐張描述原文圖表**，也無法確認原文共有幾張圖。第 6 節改以可取得的結構化表格內容替代 |

### 12.2 原文本身的限制

| 限制 | 說明 |
|---|---|
| **觀察期間未界定** | 全文無統一監測窗口，只有「mid-2026」「in 2026」「late August 2026」等零散錨點。任何趨勢推論缺乏基準期 |
| **全篇沒有分母** | 受害組織總數、佔 Mandiant IR 案件比例、佔雲端入侵比例，一概未給。因此「LLMjacking 正在興起」是**方向性判斷**，不是可量化的趨勢。「將超越挖礦劫持」更是前瞻評估 |
| **樣本選取方式未說明** | 這些 IR 案件如何被納入本報告、是否為全部案件，原文未說明。IR 客戶本身是高度偏誤的樣本（有能力聘請顧問的大型組織） |
| **完整 IOC 需註冊** | 公開僅兩個網域，降低可重現性與獨立驗證可能 |
| **買方行為完全未知** | 地下訂閱者取得存取權後做什麼，無任何資料 |
| **具名行為者僅兩個** | UNC6993 與 D1337-KAIROS 之外，其餘叢集均未命名，無法與其他機構的追蹤編號對應 |
| **`newapi[.]pro` 的 defang 不一致** | 正文 defang、IOC 表未 defang（見第 7.2 節） |
| **PentAGI／D1337-KAIROS 細節有限** | D1337-KAIROS 的三項行為（重新品牌化、Manus 框架後門、多區域 GPU 實例）原文僅簡述，無時序、無受害者、無規模 |

### 12.3 本教材明確標示為「分析推論」而非來源陳述的部分

依本模組的主張狀態規則，以下內容為本教材作者的推論，原文沒有明說，學員應視為可被挑戰的假設：

- 第 3.3 節關於「LLMjacking 變現路徑短於挖礦劫持」的經濟學解釋。
- 第 4.3 節關於「自偷自用與專業分工可能是同一生態的兩個發展階段」的演化敘事。**原文無時序證據**。
- 第 8.2 節第三條「偵測應分身分層與用量層」的分層建議。
- 第 3.2 節關於「不應靠工具指紋抓人」的推論。
- 第 7.2 節關於 defang 不一致對自動化管線的啟示。

### 12.4 本教材未做的事

- **未對第 7 節的任何網域進行連線、DNS 查詢或互動式查詢**（本模組安全紅線）。
- **未實測第 8.2 節的任何偵測規則**，其誤報率與可部署性均未驗證，一律以假說形式陳述並附合法反例。
- **未取回 GTI Collection 的完整 IOC 集合**（需註冊帳號）。
- **未核對第 9 節五篇媒體報導的原文**，因此無法判斷其是否有超出原報告的獨立資訊，也無法判斷其轉述是否準確。
