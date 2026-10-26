# 微軟威脅情報團隊《AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise》（2026-10）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) ｜ 整理日期：2026-10-26
>
> 證據邊界：本篇核對微軟官方該篇原文全文（含 MITRE ATT&CK 表、IOC 表、偵測清單與四段 advanced hunting 查詢）。本教材**未取得**：ConnectWise 的原始公告與技術調查指引、Huntress 的分析原文、ARTEX 專案本身的任何資料、Storm-0940 的歷史報告，以及任何受害者端的鑑識資料。第 4 節的對照、第 5 節的框架判讀、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。全程未對任何 IOC 連線、解析或查詢。本篇不含任何可操作的攻擊內容。

## 1. 一頁速覽

- **學習目標：**本課程主體（Anthropic 2026-09）看得到「哪一個模型被誰拿去做什麼」，看不到受害者；這份微軟報告看得到「受害者環境裡發生了什麼」，卻**看不到用的是哪一個模型**。兩種視角的互補與各自的盲區，是本篇最高的教學價值。
- 2026-10-21 發布，作者掛 Microsoft Security Research 與 Microsoft Threat Intelligence，標示 15 分鐘閱讀，屬**案例型威脅情報長文**，含圖表、IOC 表、MITRE ATT&CK 對應、五類偵測告警清單與四段 KQL hunting 查詢。
- **核心事件：**原文稱「**As early as September 2026**」，中國國家對齊行為者 **Storm-0940** 使用代理式 AI 滲透測試框架 **ARTEX**，自動化攻擊全球**數百個組織**。微軟評估（原文用詞 **assesses**）Storm-0940 就是近期揭露的 **ConnectWise** 多租戶應用程式供應鏈入侵的行為者。
- **ARTEX 是什麼：**原文定義為「an open-source penetration testing framework that can use any AI model」，以 GO 寫成的**多代理 LLM 系統**、Next.js 前端，可從偵察一路自主執行到資料外傳，「with little needed human interaction」。**原文自始至終未指名任何模型或供應商**（沒有 Claude、沒有 GPT、沒有 Gemini、沒有任何開放權重模型）。
- **最值得上課講的一組數字：**2026-10-10 至 10-14 的密碼噴灑，對 8 個組織的 327 個帳號打出 **151,000 次以上**失敗登入，10-11 尖峰 **每分鐘 2,900 次**失敗，單日逾 **111,000 次**，鎖定回應占近 **98%**，而**成功次數為零**。真正造成損害的不是這一段，是後面**不需要互動式登入**的受信任應用程式路徑。
- **本篇對防禦方最刺耳的一句：**「the speed of the activity allows very little time for Defenders to respond to those alerts」。原文承認告警會產生，問題是**告警產生了也來不及**。多個案例中，從開始鎖定到取得雲端特權的時間**不到 3 小時**。
- **殘留風險：**代理在受害租戶內修改應用程式憑證，原文明說這些變更「can remain active as a backdoor even after the original compromised application is mediated」。處置掉被入侵的應用程式，不等於處置掉後門。
- **這份研究在課程裡要教什麼：**（一）**模型不可見的威脅情報**怎麼讀，以及它對平台側防線（Anthropic 那一套）的意義；（二）**速度本身**如何成為一個獨立的防線失效模式，而不只是「攻擊變快了」；（三）在代理式攻擊下，**IOC 的壽命**如何被壓縮到以「天」甚至「小時」計。
- 限制：單一廠商遙測；攻擊成效的分母未揭露（「hundreds of organizations」沒有拆分）；ARTEX 使用的模型、專案來源、行為者是否自行修改，全部未說明；歸因只用「assesses」一詞，未附信心等級量表。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | Microsoft Security Research ＋ Microsoft Threat Intelligence（共同掛名，無個別作者） |
| 發布日期 | **2026-10-21** |
| 文件形式 | 微軟資安部落格「Research」分類長文，標示 15 min read，含 In this article 目錄、1 張資訊圖、IOC 表、MITRE ATT&CK 表、4 段 KQL 查詢、References 與 Learn more |
| 資料型態 | **微軟平台側遙測**（Entra 登入事件、Graph API 稽核、Key Vault 事件、Defender 告警），加上對第三方公告（ConnectWise）與公開報導（Huntress）的引述 |
| 涵蓋期間 | 行為者活動「as early as September 2026」；密碼噴灑 **2026-10-10 至 10-14**；供應鏈揭露 **10-15 至 10-16**；References 註明存取日期 2026-10-19 |
| 涉及 AI 模型 | **未指名**。原文只說 ARTEX「can use any AI model」與「LLM-driven agents」 |
| 行為者 | **Storm-0940**（中國國家對齊，原文稱 with no known industry aliases，活躍自 **2021**） |
| 受影響第三方 | **ConnectWise**（Cloud Backup 等多租戶應用程式） |
| 標籤 | Supply chain attack；主題 Actionable threat insights、AI and agents、Threat intelligence；威脅情報分類 AI threats、Supply chain attacks |
| 章節結構 | What's happening ／ What is ARTEX?（含 Password Spraying、Downstream customer access）／ Mitigation and protection guidance（Immediate actions、Additional recommendations、各產品偵測、Threat analytics）／ Indicators of compromise ／ Advanced hunting ／ MITRE ATT&CK Techniques observed ／ References ／ Learn more |

**體裁判讀（本教材分析）：**這是一篇**事件驅動的處置型通報**，不是週期性的趨勢報告。它的結構重心明顯偏向「客戶現在要做什麼」：Mitigation、偵測清單、hunting 查詢三段加起來的篇幅超過敘事本身。這個體裁特徵決定了它的證據分布，請在課堂上先建立這張表再談內容：

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| 密碼噴灑的量化數字（151,000＋、2,900/分、98%、0 成功） | **微軟自有遙測的直接計數** | **最高**。有明確時間窗、明確分母（327 帳號、8 組織），且結論（零成功）對微軟自己無宣傳利益 |
| ARTEX 的技術描述（GO、Next.js、多代理、語言切換） | 微軟對一個外部框架的分析 | 中高。描述具體到實作層，但未附樣本雜湊或專案來源，無法外部重現 |
| 「Storm-0940 就是 ConnectWise 供應鏈入侵者」 | **assesses**（評估） | 中。原文給的連結證據是 IP 網段重疊（144.172.64.x），這是**基礎設施重疊歸因**，強度低於鑑識級證據 |
| ARTEX 被多地區行為者使用、韓國金融機構外洩案 | 引述「public reporting」 | **低**。未指名來源、未給日期、未給案件編號 |
| 「hundreds of organizations」「many organizations」 | 微軟遙測的彙總用語 | **低到中**。無分母、無清單、無拆分，無法驗證 |
| 下游租戶的後續活動（Graph、目錄變更、憑證修改） | 微軟遙測 | 高。但原文同時聲明這不等於資料被存取或外傳 |

**最重要的一條體裁警告（本教材分析）：**原文標題用了「**AI-driven**」與「**large-scale nation-state campaign**」，這兩個詞會讓讀者預期一份能力評估報告。它不是。**全文沒有任何一處量化「AI 帶來多少提升」**，沒有對照組，沒有「若無 AI 需時多久」的估計。它量化的是**活動本身的規模**（登入次數、租戶數），不是 **uplift**。把規模數字當成 uplift 證據引用，是本篇最容易犯的錯。

## 3. 主要發現與事件逐段摘要

### 3.1 行為者側寫：Storm-0940

原文陳述：

- 中國國家對齊（China-state aligned），**無已知業界別名**（with no known industry aliases）。
- 活躍自 **2021**，目標跨多個產業，動機為**資料竊取**。
- 歷史 TTP：密碼噴灑、對外服務漏洞利用取得初始存取，再用遭入侵帳號橫向移動。
- 雲端持久化的既有手法：**在既有 OAuth 應用程式上新增憑證**，藉此持續存取 Microsoft 365 資源，並透過 **Microsoft Graph** 存取與外傳郵件與其他資料。

**本教材分析，這段是全篇最重要的「反 uplift」證據：**原文把 OAuth 應用程式濫用描述為「a typical part of Storm-0940's toolset」。也就是說，**這一次用的技術，這個行為者 2021 年起就會**。原文自己把新增的變數框定得很清楚，只有一句：

> 「While OAuth application abuse is a typical part of Storm-0940's toolset, in this case the actor used ARTEX to accelerate the activity to **machine speed**.」

AI 在這個案子裡改變的是**速度**，不是**能力**。這與本課程主體報告中若干案例（AI 讓不具備能力的行為者取得能力）的結構**不同**，必須分開教。

### 3.2 目標產業

原文逐字列出：aerospace and defense、automotive、chemicals、energy、financial services、government、legal、manufacturing、media、military、semiconductor、software、technology、think tanks and non-profits。

**本教材分析：**這份清單的廣度本身就是一個訊號。14 個產業橫跨國防、製造、金融與公民社會，**不是一個目標導向的清單，是一個機會導向的清單**。它與「透過一個多租戶應用程式打進去就能碰到所有客戶」的供應鏈路徑完全一致：行為者不是先選目標再找路徑，是先取得路徑再看能碰到誰。半導體與製造業在清單上，對台灣直接相關（見 10.4）。

### 3.3 ARTEX：一個不指名模型的代理框架

原文對 ARTEX 的完整描述（逐字）：

> 「ARTEX is an open-source penetration testing framework that can use any AI model to automate a variety of offensive security workflows.」
>
> 「The ARTEX framework is a multi-agent LLM system written in GO with a Next.js frontend.」
>
> 「While the UI and generated output default to English, the framework can be switched to Korean, Mandarin, Spanish, or Japanese.」
>
> 「ARTEX is a system of LLM-driven agents that run an autonomous penetration test from reconnaissance through data exfiltration with little needed human interaction.」
>
> 「The agents then accumulate the discovered assets and vulnerabilities into a graph during the penetration test.」

流通情形，原文兩句：

> 「In October 2026, public reporting noted that the ARTEX framework was being used by threat actors, such as the personal data breaches targeting Korean financial institutions.」
>
> 「Microsoft Threat Intelligence has identified threat actors across multiple geographic regions leveraging the ARTEX framework.」

**原文明確未說的事（逐項列出，這是本節的教學重點）：**

| 問題 | 原文是否回答 |
|---|---|
| 誰開發 ARTEX？ | **未說**。只說 open-source，未給專案名稱、儲存庫或開發者 |
| 用的是哪一家的模型？ | **未說**。只有「can use any AI model」 |
| Storm-0940 用的是公開版還是改過的版本？ | **未說** |
| 韓國金融機構案的來源是誰？ | **未說**（只寫 public reporting） |
| 「multiple geographic regions」是哪些？ | **未說** |
| 有無 ARTEX 的樣本雜湊或指紋？ | **無**。全文 IOC 表沒有任何雜湊 |

**本教材分析，這是全篇對本課程方法論衝擊最大的一點：**

本課程模組 01 到 08 的全部內容，建立在**模型供應商看得見自己平台上的流量**這個前提上。Anthropic 能寫出 GTG-10007 的 agent swarm、能算出 GTG-16005 的 1.51 億次請求，是因為那些流量**流經 Anthropic**。

ARTEX 這類框架把這個前提打掉了一半。它是一個**模型無關（model-agnostic）的編排層**：同一套攻擊工作流，可以指向任何一個推論端點。於是：

```mermaid
flowchart LR
    A["攻擊者"] --> B["ARTEX<br/>多代理編排層<br/>（模型無關）"]
    B --> C1["有防線的<br/>商業模型 API"]
    B --> C2["防線較弱的<br/>商業模型 API"]
    B --> C3["自架的<br/>開放權重模型"]
    C1 -.->|"被拒絕或被停權"| D["換一個端點即可"]
    D --> C2
    D --> C3
    B --> E["受害者環境<br/>（Entra／Graph／Key Vault）"]
    E --> F["微軟看得到這裡"]
    C1 --> G["模型供應商<br/>只看得到自家這一段"]
    style F fill:#cde,stroke:#333
    style G fill:#dec,stroke:#333
```

**兩個觀測者，兩個盲區，而且盲區不重疊：**

- **模型供應商**（Anthropic、OpenAI、Google）看得到請求內容與工作流意圖，看不到受害者是誰、有沒有得手。
- **平台與端點廠商**（微軟）看得到受害者環境裡的每一個動作，看不到背後驅動的是哪一個模型、提示長什麼樣。

**課堂上的結論：**當攻擊的編排層與模型層解耦，**沒有任何單一機構能看到完整的攻擊鏈**。這不是「多找幾份報告來對照」的程度問題，是一個**結構性的情報缺口**。本課程[證據與方法](../shared/04-evidence-and-methods.html)所談的來源獨立性，在這裡升級成更強的要求：微軟與 Anthropic 的報告不只是兩個獨立來源，它們是**兩個互補的半邊**，缺一邊就拼不出攻擊鏈。

### 3.4 攻擊鏈：四個階段

```mermaid
flowchart TD
    S0["Storm-0940 的既有能力<br/>（2021 起：密碼噴灑、OAuth 憑證新增、Graph 外傳）"]
    S0 --> S1

    subgraph P1["階段一：ConnectWise Cloud Backup 未授權存取"]
    S1["取得 ConnectWise 相關未授權存取<br/>（ConnectWise 10-16 公告描述為 attempted unauthorized access）"]
    S1 --> S1b["用 ARTEX 對<br/>超過 2,250 個租戶嘗試登入"]
    end

    P1 --> P2
    subgraph P2["階段二：密碼噴灑（10-10 至 10-14）"]
    S2["來源 144.172.64[.]99"]
    S2 --> S2a["8 組織 ／ 327 帳號"]
    S2a --> S2b["151,000＋ 次失敗登入<br/>10-11 尖峰每分鐘 2,900 次<br/>單日逾 111,000 次"]
    S2b --> S2c["48 個帳號各逾 1,000 次失敗<br/>鎖定回應占近 98%"]
    S2c --> S2d["結果：成功登入、權杖核發、<br/>Graph 呼叫、目錄變更 皆為 0"]
    end

    P2 --> P3
    subgraph P3["階段三：供應鏈信任濫用（10-15 起）"]
    S3["取得多個 ConnectWise 雲端應用程式的身分"]
    S3 --> S3a["以竊得的應用程式憑證<br/>直接驗證進入客戶租戶"]
    S3a --> S3b["不需要互動式使用者登入<br/>（without requiring an interactive user sign-in）"]
    end

    P3 --> P4
    subgraph P4["階段四：租戶內後續活動"]
    S4["Microsoft Graph 與目錄操作"]
    S4 --> S4a["偵察：列舉目錄、權限、核准"]
    S4 --> S4b["持久化：修改應用程式憑證"]
    S4 --> S4c["提權：變更身分、群組、特權角色<br/>（含應用程式自行指派 Global Administrator）"]
    S4 --> S4d["Key Vault：跨多個保存庫<br/>大量讀取 secrets、列舉金鑰、unwrap"]
    end

    P4 --> R["結果：多個組織在極短時間內<br/>被取得雲端特權持久化<br/>部分案例 鎖定到特權 不到 3 小時"]
    R --> R2["後門殘留：憑證變更在原應用程式<br/>被處置後仍可能有效"]
```

### 3.5 階段二的反直覺結論：最吵的那一段，完全沒有成功

原文逐字：

> 「Between October 10 and 14, 2026, Storm-0940 infrastructure at 144.172.64[.]99 conducted an automated cross-tenant password-spray campaign targeting 327 accounts across eight organizations to gain access to Microsoft 365 and Exchange Online.」
>
> 「During this large campaign, Microsoft telemetry captured 151,000+ failed logon events, with activity peaking on October 11 at 2,900 failures per minute and concentrating more than 111,000 failures into a single day.」
>
> 「The campaign blended broad, low-rate account spraying with sustained, high-volume authentication attempts against selected identities; 48 accounts received more than 1,000 failures, and lockout responses represented nearly 98% of all activity.」
>
> 「**Despite the scale, no successful authentication, token issuance, Graph call, or directory change was observed.**」

**本教材分析，這是全篇最值得花 20 分鐘在課堂上討論的一段：**

把兩件事並排看：

| | 階段二：密碼噴灑 | 階段三與四：供應鏈信任路徑 |
|---|---|---|
| 噪音 | **極高**（15 萬次失敗、98% 鎖定） |**極低**（合法應用程式的正常驗證） |
| 偵測難度 | **極低**（任何 SOC 都會看到） | **高**（看起來就是廠商整合在運作） |
| 成功率 | **零** | 多個組織取得特權持久化 |

**三個推論，全部是本教材分析，而且必須分開標示強度：**

1. **（強）代理式自動化不會自動帶來隱蔽性。**這一點值得特別強調，因為它反直覺。常見的假設是「AI 讓攻擊更精巧、更難偵測」。這個案例顯示相反的一面：**自動化把人類操作者會有的節制拿掉了**。每分鐘 2,900 次、98% 觸發鎖定，是一個人類操作者不會做的事（會被抓）。代理不在乎被抓，它在乎吞吐量。
2. **（中）真正的損害來自不需要繞過身分驗證的那條路。**供應鏈信任路徑之所以有效，正因為它**沒有驗證失敗**可供偵測。原文的 `T1199 Trusted Relationship` 就是這個意思。
3. **（弱，需更多證據）兩段活動之間可能存在資源分配上的關係。**原文**沒有**宣稱密碼噴灑是掩護或佯攻，本教材**也不宣稱**。但課堂上可以把它當成一個開放問題：當低成本自動化讓「同時打兩條路」變成預設行為，SOC 的告警佇列會被哪一條路佔滿？這是推論，不是原文陳述。

### 3.6 階段三與四：信任路徑與後門殘留

原文逐字：

> 「after acquiring control of the identities of multiple ConnectWise cloud applications, the AI agents operating on behalf of the threat actor continued to use the same IP range to authenticate to customer environments using the illicit access acquired through these stolen app credentials, effectively taking advantage of the already established trust by these apps within a tenant.」
>
> 「This allowed the threat actor to operate **without requiring an interactive user sign-in**.」
>
> 「In some of these environments, the AI agents (on behalf of the threat actor) progressed beyond authentication to Microsoft Graph and directory operations, including reconnaissance, application credential modifications to establish persistence, and changes involving identities, groups, and privileged roles.」
>
> 「These changes can remain active as a **backdoor even after the original compromised application is mediated**.」

Key Vault 側，原文在 Defender for Key Vault 告警描述中寫：

> 「Using that application's trusted access and existing permissions, the actor reached downstream customer environments. There, they enumerated cloud resources and read secrets at scale across multiple Azure Key Vaults. Key enumeration and a key-unwrapping operation were also observed.」

**本教材分析：**「後門殘留」這一句的治理意義大於技術意義。它意味著**供應商端的處置（撤銷憑證、停用應用程式）不足以結案**，每一個下游租戶都必須自己做一次目錄層級的稽核。對一家有 2,250 個租戶的供應商來說，這是 2,250 次獨立的事件回應。這就是供應鏈入侵的**處置成本不對稱**：入侵一次，處置 N 次。

### 3.7 速度：原文自己提出的防線失效論證

原文逐字（這是全篇對偵測工程最重要的一句）：

> 「When automated with AI, these activities generate a large volume of traffic and log data that may generate alerts. **However, the speed of the activity allows very little time for Defenders to respond to those alerts and remediate the actor's access in a coordinated fashion.**」

搭配：

> 「Several of these Storm-0940 ARTEX-driven attacks have resulted in the actor obtaining privileged access to an organization's cloud infrastructure – including multiple instances where the time from initial targeting to privileged access was **less than 3 hours**.」
>
> 「Agents are not constrained by factors affecting humans – they can work around the clock, on weekends, and on holidays and attempt multiple breach paths simultaneously enabling significantly reduced time from selecting a target to achieving objectives...」

**本教材分析：**請注意這個論證的形式。微軟**沒有**說偵測失敗，它說**偵測成功但處置來不及**。這是一個與本課程[Claude 防線與繞過路徑](../shared/02-claude-safeguards-and-bypass-paths.html)所整理的四種失效模式**都不相同**的第五種模式：

| 失效模式 | 失效發生在哪一步 |
|---|---|
| 重新提示突破 | 判斷 |
| 跨工作階段拆分 | 判斷的單位（意圖落在請求之間） |
| 工具請求看似中性 | 判斷的可見範圍 |
| 部署後不可收回 | 處置的時效（事後才知道） |
| **速度壓縮（本篇）** | **處置的時效（事前就知道，但人趕不上）** |

這兩個「時效」失效模式的差別很關鍵：部署後不可收回是**資訊到得太晚**；速度壓縮是**資訊準時到了，但消化資訊的流程是人類速度**。前者的解法是更好的偵測，後者的解法**不是**更好的偵測，是**自動化的處置**。課堂上值得直接問：你的 SOC 從告警到撤銷一個 service principal 憑證，平均需要多久？如果答案以小時計，本案的 3 小時就是一個直接的壓力測試。

另外必須標示本教材的限制：「less than 3 hours」只說了 multiple instances，**沒有給中位數、沒有給分布、沒有給樣本數**。不可以把它講成「代理式攻擊平均 3 小時內拿到特權」。

### 3.8 原文對自身結論的三道限縮

原文有三處主動限縮，課堂上要和前面的大數字一起讀：

> 「**While the majority of the targeting wasn't successful**, Storm-0940 achieved privileged cloud persistence at many organizations in a brief time.」
>
> 「Although Microsoft identified Storm-0940-initiated authentication and follow-on activity in multiple customer environments, **the presence of an affected application or successful threat actor authentication does not necessarily indicate that customer data was accessed or exfiltrated**.」
>
> 「The activity conducted by the threat actor through the usage of ARTEX framework **did not result from a compromise of or a vulnerability in Microsoft corporate systems, products, or services**.」

**本教材分析：**第一句與第二句是負責任的情報紀律，值得肯定；第三句則是**廠商的責任切割聲明**，與威脅情報價值無關，引用時要分開。另外注意第一句的「majority wasn't successful」與「many organizations」並存：**兩個都沒有分母**，所以「多數失敗」與「許多組織成功」在原文裡**不矛盾也不可量化**。

## 4. 與 Anthropic 2026-09 報告的對照

本節是本模組的核心。逐點對照如下。

### 4.1 同一個主張，兩種證據：代理式編排已成常態

| | Anthropic 2026-09 | 微軟 2026-10-21 |
|---|---|---|
| 證據來源 | 模型平台側遙測（請求、工作流、意圖） | 端點與身分平台遙測（登入、Graph、目錄） |
| 看得見 | 用了哪個模型、提示在做什麼、拒絕與否 | 受害者是誰、拿到什麼權限、多久拿到 |
| 看不見 | **受害者與實際成效** | **模型、供應商、提示內容** |
| 代理式編排 | [網路行動導論](../01-cyber/00-cyber-trends-and-skills.html)的三大趨勢之一 | 「integrating agentic AI into existing offensive security workflows」 |

**本教材分析：**這是本模組成立的最佳例證。兩份報告**支持同一個趨勢結論**，而且**底層資料完全獨立**（一個是模型 API 流量，一個是 Entra／Graph 遙測），不存在互相轉述的問題。依本課程[證據與方法](../shared/04-evidence-and-methods.html)的來源獨立性規範，這構成**對「代理式編排已進入實戰」這一命題的真正跨平台支持**。但請注意範圍：它支持的是「代理式編排已被使用」，**不**支持任何關於 uplift 幅度的具體數字。

### 4.2 行為者層級：與 GTG-10007 的對照（最接近的一組）

本課程 [GTG-10007 零日鑄造廠](../01-cyber/GTG-10007-exploit-foundry.html)記錄了中國關聯行為者使用 agent swarm 進行自主漏洞探勘。兩案的共同點與關鍵差異：

| | GTG-10007（Anthropic） | Storm-0940／ARTEX（微軟） |
|---|---|---|
| 歸因 | 中國關聯，被描述為學生級行為者 | 中國國家對齊，活躍自 2021 |
| 行為者既有能力 | **低**（AI 是能力來源） | **高**（AI 是速度加成） |
| 編排方式 | 直接驅動模型的 agent swarm | **模型無關的第三方框架** |
| 觀測點 | 模型側 | 受害者側 |
| 本課程主線對應 | 複雜度與能力脫鉤 | **複雜度與能力脫鉤的反例** |

**本教材分析，這組對照推翻了一個過度簡化：**本課程主線一「攻擊複雜度與攻擊者能力脫鉤」容易被讀成「AI 讓弱者變強」。Storm-0940 是**強者變快**。這兩種 uplift 的防禦意涵完全不同：
- 弱者變強 → 攻擊者**數量**增加 → 防禦要擴大覆蓋面。
- 強者變快 → 攻擊**時間窗**壓縮 → 防禦要縮短處置延遲。

一份報告只看到其中一種，會導出錯誤的投資建議。這一點請在課堂上明確講。

### 4.3 與 GTG-20006 的對照：同為國家級、同為雲端身分路徑

[GTG-20006 俄羅斯國家級間諜](../01-cyber/GTG-20006-russian-espionage.html)記錄了 AI 自主逃避偵測的閉環。與本案的差異在於**自動化的目的**：GTG-20006 的自動化朝向**隱蔽**，Storm-0940 的自動化朝向**吞吐**。這是兩種截然不同的代理設計目標，偵測策略也必須不同（行為基線 vs 速率異常）。

### 4.4 與供應鏈主題的對照

本課程 [GTG-50021 假轉售商](../01-cyber/GTG-50021-fake-reseller.html)與 [GTG-50020 AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html)談的是**AI 產業自身的供應鏈**（轉售、評測沙箱、金鑰竊取）。本篇談的是**傳統 IT 供應鏈**（MSP 工具、多租戶 OAuth 應用程式），但由 AI 代理加速。

**本教材分析：**兩者合起來構成一個完整的圖像，值得在課堂上畫成一張圖：AI 同時是**供應鏈攻擊的目標**（50020、50021）與**供應鏈攻擊的工具**（本篇）。這兩個角色在同一個組織裡可能同時存在。

### 4.5 與模組 09 既有教材的對照

| 既有教材 | 關係 |
|---|---|
| [Storm-3168 服務主體盜用](microsoft-2026-09-storm-3168-agentic-cloud.html) | **最直接的前作**。同為微軟、同為 Azure 服務主體與代理式雲端攻擊，相隔不到一個月。兩篇並讀可看出微軟在一個月內把「agentic-driven」從個案描述升級為標題關鍵詞 |
| [從提示到自主：對抗性 AI](gtig-2026-09-ai-threat-tracker.html) | GTIG 記錄的「6 小時內完成大規模憑證收割」與本篇的「不到 3 小時取得特權」是**同一類速度主張的獨立觀測**，分屬 Google 與微軟兩套遙測 |
| [微軟數位防禦報告 2026](microsoft-2026-10-digital-defense-report.html) | 同機構、相隔 20 天。MDDR 說攻擊方在 AI 上領先，本篇是該論點的**具名個案**。注意：**同機構的兩份報告不構成獨立佐證** |
| [AI 漏洞探勘的規模與成本](microsoft-2026-10-forge-frontier-ai-vuln-research.html) | 防禦側的 AI 使用，與本篇的攻擊側對稱 |
| [首起 AI 編排網路間諜行動](anthropic-2025-11-ai-orchestrated-espionage.html) | Anthropic 2025-11 的 AI 編排案。本篇可視為「同一現象、一年後、由被害端觀測」 |
| [強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html) | **本週同批收錄，必須並讀**。該篇 Anthropic 說「若攻擊者能輕易取得防線較弱的同級模型，我們的努力就被架空」；ARTEX 的「can use any AI model」正是這句話的實證 |

**沒有對應的部分（明說）：**本課程模組 02（影響力）、03（監控）、04（武器）、05（生物）、06（詐騙）、07（蒸餾）與本篇**沒有**內容上的對應。本篇純屬網路行動。

### 4.6 兩造說法差異

本教材**未發現**微軟與 Anthropic 在任何具體事實上的衝突，原因很單純：**兩份報告沒有任何一個共同的具名對象**。Anthropic 的報告沒有提到 Storm-0940 或 ARTEX；微軟的報告沒有提到任何 GTG 代號或任何模型供應商。

**本教材分析，這個「沒有交集」本身就是本節最重要的發現：**它不是兩份報告互相驗證，而是**兩份報告在各自的盲區裡工作**。課堂上請不要把「沒有矛盾」說成「互相印證」。

## 5. TTP 與 MITRE ATT&CK 對應

原文自附 MITRE ATT&CK 表，以下**逐字抄錄**原文的技術與說明，再加一欄本教材的偵測構想（**全部標示為假說，未經實測**）。

| 戰術 | 技術 ID | 原文所述作法 | 偵測構想（本教材假說，未實測） |
|---|---|---|---|
| Reconnaissance | **T1595** Active Scanning | 「Scanning cloud resources to identify targets for compromise.」 | 以 service principal 為主體的資源列舉速率基線；單一 app 在短窗內跨多訂閱列舉為異常。**合法反例：**CSPM 與資產盤點工具本來就這樣做 |
| Initial Access | **T1078.004** Valid Accounts: Cloud Accounts | 「Using compromised cloud accounts to obtain access.」 | 無互動式登入的 app-only 驗證，來源 ASN 與歷史廠商 ASN 不符。**合法反例：**廠商更換雲端供應商或擴點 |
| Initial Access | **T1195** Supply Chain Compromise | 「Compromising a multi-tenant OAuth application to access downstream customer environments.」 | 多租戶 app 的登入來源分布突變（所有租戶同時出現同一新 IP）。**需要跨租戶視角，單一租戶看不到** |
| Initial Access | **T1199** Trusted Relationship | 「Access to customer environments through a compromised, trusted third-party application」 | 第三方 app 的行為偏離其宣稱用途（備份 app 開始讀目錄與 Key Vault）。**這是本案最高價值的偵測構想** |
| Privilege Escalation | **T1098.003** Account Manipulation: Additional Cloud Roles | 「Addition of privileged cloud role assignments, including self assignment of global admin from one of the ConnectWise Management Application.」 | **應用程式自我指派高權限角色**。原文對應的 Defender 告警明說：過去 7 天內同一 app 無此自我指派紀錄即告警 |
| Privilege Escalation | **T1098.001** Account Manipulation: Additional Cloud Credentials | 「Addition or modification of application credentials.」 | 任何 app 憑證新增都入稽核並要求變更單對應。**這是後門殘留的根因，優先級最高** |
| Credential Access | **T1528** Steal Application Access Token | 「Compromising OAuth application authentication material.」 | 供應商端事件，下游租戶無法自行偵測 |
| Credential Access | **T1555.006** Cloud Secrets Management Stores | 「Bulk secret reads from Azure Key Vaults」 | 原文直接給了可用門檻（見 3.6 與第 7 節的查詢三）：15 分鐘窗內同一身分 SecretGet ≥ 20 且跨 ≥ 3 個保存庫 |
| Discovery | **T1087.004** Account Discovery: Cloud Account | 「Identifying privileged cloud accounts for further targeting.」 | 目錄角色成員查詢的速率異常 |
| Discovery | **T1580** Cloud Infrastructure Discovery | 「Mapping cloud infrastructure for further targeting.」 | ARM 控制平面讀取操作的廣度異常 |

### 5.1 框架缺口（本教材分析）

原文的 ATT&CK 表完整涵蓋了**動作**，但有三件事**框架沒有欄位可放**，這正是本課程反覆強調的缺口：

1. **代理式編排本身無 ID。**ARTEX 的「多代理自主規劃」在 ATT&CK 裡找不到對應技術。表上的 10 個 ID，**每一個人類攻擊者也都能做**。框架記錄的是動作，不是**誰在決定下一個動作**。
2. **速度不是技術，所以沒有 ID。**本案最關鍵的變數（3 小時、每分鐘 2,900 次）在 ATT&CK 裡完全無法表達。一個以 ATT&CK 覆蓋率衡量防禦成熟度的組織，會在這個案子上得到**滿分**，同時被打穿。
3. **「使用了哪個模型」無處可記。**威脅情報的標準欄位裡沒有「推論端點」這一格。

**課堂結論：**ATT&CK 對應做得再完整，也不會告訴你這是不是 AI 驅動的攻擊。要分辨，得看**速率、並行度與決策間隔**這些框架外的訊號。這一點與本課程[網路行動導論](../01-cyber/00-cyber-trends-and-skills.html)所談的 agentic orchestration 框架缺口完全一致，而本篇提供了一個**來自框架使用者（微軟）自己的**佐證。

## 6. 圖表判讀

原文只有**一張**實質圖表（其餘為裝飾性配圖與 storm 命名法的示意插圖）。

### 圖 1：規模與速度資訊圖

- **原文圖說：**「Figure 1. Scale and speed of a subset of Storm-0940's automated ARTEX campaign on downstream tenants, including tenant reach and rapid sign-ins.」
- **替代文字（含圖內數字）：**「Infographic showing Storm-0940's high-speed cyberattack: 151,000+ failed sign-ins, reaching 2,250+ tenants and affecting 327 accounts across eight organizations, with over 2,900 attempts per minute and over 200 sign-ins in under 4 minutes using 4 application credentials.」
- **類型：**數字看板式資訊圖（非時間序列、非分布圖），五個並列的大數字。
- **圖上元素：**151,000+ 失敗登入；2,250+ 租戶觸及；327 帳號／8 組織；每分鐘 2,900+ 次嘗試；**4 分鐘內 200+ 次登入，使用 4 組應用程式憑證**。

**本教材判讀，有兩個重點：**

1. **圖上有一個正文沒有的數字。**「over 200 sign-ins in under 4 minutes using **4 application credentials**」只出現在圖與替代文字裡，正文從未提及。而且這個「4」正好對應到 Mitigation 段落那句「Inventory all **four** application IDs listed in this profile」，而全文的 KQL 查詢只列出**三個** ConnectWise 應用程式 ID。**第四個應用程式 ID 在原文中從未出現。**這是原文的內部矛盾，詳見第 12 節。
2. **這是一張「規模圖」，不是「成效圖」。**五個數字全部是**活動量**，沒有一個是**成果**（成功入侵數、資料外傳量、受影響使用者數）。這與本課程主體報告的方法論問題同型：**用活動量當成影響力的代理指標**。課堂上請學員指出，圖上的哪一個數字可以用來回答「這次攻擊造成多大損害」。**答案是：一個都不行。**

本課程主體教材反覆強調「圖表揭露多於正文」。本篇是一個**微型但乾淨**的例子：一張圖洩漏了一個正文刻意或疏忽未寫的數字（4 組應用程式憑證），而這個數字又暴露了原文的一處不一致。

## 7. IOC 與技術指標

原文的 IOC 表**逐字抄錄**如下（原文本身即以 `[.]` defang IP；本教材保留原樣，並對原文在 KQL 查詢中未 defang 的同一組 IP 一律改為 defang 形式）。

> **安全紅線：**以下指標僅供研究與偵測規則撰寫。**絕不可**對其連線、解析 DNS、提交至任何互動式查詢服務或沙箱。本教材製作過程中未對任何一條指標做過任何查詢。

| 指標 | 類型 | 原文描述 | 偵測價值與壽命（本教材分析） |
|---|---|---|---|
| `144.172.64[.]128` | IP | 「These IPs were seen performing Sign-ins and Graph API activity in customer environments of ConnectWise apps.」 | **中，壽命以週計**。行為者自有基礎設施，但一經公開即可棄用。同網段 `144.172.64.x` 的**網段層級**偵測壽命略長 |
| `144.172.64[.]99` | IP | 同上群組 | **本案最有價值的單一指標**：它同時出現在密碼噴灑（10-10 至 10-14）與 ConnectWise 10-16 公告，是原文歸因的連結點。**壽命已過**（已公開） |
| `144.172.64[.]60` | IP | 同上群組 | 同上 |
| `187.15.88[.]186`、`187.15.90[.]217`、`187.15.89[.]186` | IP | 「These IPs were seen accessing the Graph API via the compromised apps. However, since they are **VPN IPs**, it is **transient** and relevant for investigation **on October 15 and 16** in context with compromised applications.」 | **極低，壽命以「天」計，且原文自己標了有效期**。VPN 出口 IP 會被大量合法使用者共用，單獨阻擋會造成誤報。**只能用於回溯調查，不可用於即時阻擋** |
| `Python-urllib/3.12` | User Agent | 「These user agents were seen performing Sign-ins and Graph API activity on customer environments using ConnectWise apps.」 | **接近零，不可單獨使用**。大量合法自動化與 CI/CD 使用相同 UA |
| `python-requests/2.31.0` | User Agent | 同上 | 同上 |
| `python-requests/2.34.2` | User Agent | 同上 | 同上 |
| `curl/7.88.1` | User Agent | 同上 | 同上 |
| `azure-toolkit/1.0` | User Agent | 同上 | **略高於其他 UA**，但仍須與應用程式 ID 及來源 IP 聯用 |

**原文未提供：**任何網域、任何檔案雜湊、任何 ARTEX 的樣本指紋或 YARA 規則、任何惡意程式名稱。

### 7.1 相關應用程式 ID（原文在 hunting 查詢註解中給出）

| 應用程式 ID | 原文註解 |
|---|---|
| `506e08f9-6e9a-4da4-942b-a099a03644ae` | ConnectWise Cloud Backup |
| `24205314-2b89-4e07-a2a4-579e898a5640` | ConnectWise - MS Teams |
| `0de14c77-b9b0-4137-9360-34878a929827` | ConnectWise - MS Graph |

原文四段 KQL 查詢中出現的 ConnectWise 應用程式 ID 只有上列**三個**，但 Mitigation 段落要求盤點「all four application IDs listed in this profile」。見第 12 節。

### 7.2 IOC 壽命的課堂重點（本教材分析）

這張表是本課程「IOC 壽命」主題少見的**乾淨教材**，因為原文自己把壽命差異寫出來了：

```mermaid
flowchart LR
    A["IOC 壽命光譜"] --> B["天：VPN IP<br/>原文明寫 10-15 與 10-16 有效"]
    A --> C["週：行為者自有 IP<br/>144.172.64.x"]
    A --> D["接近零：通用 User Agent<br/>python-requests、curl"]
    A --> E["月以上：行為特徵<br/>第三方 app 偏離宣稱用途"]
    A --> F["最長：架構性控制<br/>最小權限、憑證生命週期"]
    style E fill:#cde,stroke:#333
    style F fill:#cde,stroke:#333
```

**要教的一句話：**在代理式攻擊下，基礎設施型 IOC 的壽命比攻擊本身還短。本案從首次活動（10-10）到公開（10-21）只有 11 天，而報告公開的那一刻，這些 IP 對行為者就失去價值了。真正耐用的是右側兩格，而右側兩格**不是 IOC，是控制**。

## 8. 該機構的偵測、處置與防線缺口

### 8.1 做了什麼

原文列出五類產品偵測（逐字抄錄告警名稱）：

**Microsoft Defender XDR**
- Discovery：`Unusual Microsoft Graph activity associated with Compromised ConnectWise Application`
- Privilege Escalation／Persistence／Initial Access：`Application self-assigned Global Administrator role`（原文說明：「An application assigned itself to a high privilege role through an Add member to a roles operation. No prior self-assignment to that role was observed for the same application in the preceding seven days.」）
- Discovery：`Graph API activity from a Microsoft threat intelligence IP address`
- Valid Accounts：`Suspicious sign-in from verified nation-state threat actor infrastructure`
- Steal Application Access Token：`Malicious sign-in from known threat actor IP address`

**Microsoft Defender for Cloud Apps**
- `Suspicious addition of app role assignments to service principal`
- `Suspicious mail access activity by OAuth application following role assignment`
- `Newly added OAuth application accessing Teams Messages folder via email client`
- `OAuth application activity from an uncommonly visited ISP`
- `Suspicious OAuth application created from a risky user context performing graph SharePoint enumeration`
- `High-privilege application roles assigned to a service principal`
- `Suspicious addition of application role assignments by service principal to itself`

**Microsoft Defender for Cloud（Key Vault）**：`KV_AccountVolumeAccessDeniedAnomaly`

**Threat analytics 報告名稱**：`Activity Profile: AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise`

另提供四段 advanced hunting 查詢（OAuthAppInfo 盤點、`EntraIdSpnSignInEvents` 與 `GraphAPIAuditEvents` 聯集、Key Vault 大量 secret 讀取、IOC IP 跨 Key Vault／Storage／ARM 關聯）。

**原文對自家查詢的兩處誠實限縮，值得逐字引用：**

> 「A match does not mean the application was abused, only that it is present and potentially had access...」
>
> 「Results require further correlation, as authentication alone does not establish compromise.」

### 8.2 建議的處置（重點整理）

原文 Immediate actions 共 11 條，以下是本教材認為教學價值最高的四條（逐字）：

> 「**Do not delete enterprise applications as the first response.** Preserve configuration and evidence before making irreversible changes.」
>
> 「Review every Microsoft 365 tenant where the affected applications are currently or were previously installed or authorized, even if the integration is no longer in use. **Search by application ID rather than display name.**」
>
> 「Review activity starting from at least October 15, 2026. Where records are available, extend service-principal sign-in review to October 1...」
>
> 「Investigate unfamiliar sources and activity outside expected vendor infrastructure; **do not limit review to the published IPs**.」

**本教材分析：**第一條與第四條在課堂上最值得停下來。第一條是**鑑識紀律對抗處置本能**的典型（刪掉應用程式會毀掉你唯一的證據）。第四條則是微軟自己承認：**本報告發布的 IOC 不足以覆蓋這次事件**。一份報告在發布 IOC 的同一頁要求讀者不要只看這些 IOC，是情報品質的正面訊號，也印證了 7.2 的壽命論點。

### 8.3 防線缺口（本教材分析，原文未如此整理）

| 缺口 | 說明 | 誰能補 |
|---|---|---|
| **處置速度** | 原文自承告警來得及產生、處置來不及執行。3 小時的時間窗對人工流程是不可能的任務 | 客戶端：自動化撤銷 service principal 憑證的 playbook |
| **跨租戶視角** | 「2,250 個租戶同時被同一 IP 嘗試登入」這個訊號，**任何單一租戶都看不到** | 只有平台方（微軟）與供應商（ConnectWise）看得到 |
| **後門殘留** | 供應商撤銷憑證無法清除下游租戶內被修改的憑證與角色 | 每個下游租戶各自稽核，無法集中處置 |
| **模型層完全不可見** | 微軟不知道、也沒說 ARTEX 用了誰的模型 | **沒有人能補**。這是本案的結構性缺口（見 3.3） |
| **第三方 app 的行為邊界未定義** | 備份 app 讀 Key Vault 之所以不會被擋，是因為從未有人定義過它「不該」做什麼 | 客戶端：最小權限 ＋ 應用程式行為基線 |
| **歸因信心未分級** | 全文只用 assesses 一詞，未附信心等級定義 | 微軟 |

**最值得寫進講義的一條：**第四列。本課程至此的所有防線討論（分類器、使用政策、帳號停權、分層審核）全部發生在**模型供應商那一側**。ARTEX 示範了一個**完全繞過那一側**的架構：攻擊者要的不是某一家的模型，是**任何一個夠好的推論端點**。這把「平台側防線」的有效性問題，從「防線夠不夠強」改寫成「**防線的覆蓋率有多少**」。

## 9. 第三方驗證與外部來源

| 來源 | URL／出處 | 日期 | 性質 |
|---|---|---|---|
| 微軟本篇 | microsoft.com 資安部落格 | 2026-10-21 | **原始遙測**（微軟自有） |
| Huntress，「ConnectWise (SkyKick) Vendor Credentials Abused in M365 Attacks」 | 原文 References 第 1 條（微軟以 aka.ms 短網址連結） | 未標日期 | **獨立第三方分析**。微軟稱 10-15 的「public reports」即來自此。**本教材未取得原文**，無法核對其內容與微軟敘述是否一致 |
| ConnectWise Trust Center，Cloud Backup advisories | 原文 References 第 2 條，註明 accessed 2026-10-19 | 公告始於 2026-10-16 | **受影響廠商自述**。**本教材未取得** |
| ConnectWise，Cloud Backup technical investigation and remediation guide | 原文 References 第 3 條，註明 accessed 2026-10-19 | 2026-10 | **受影響廠商自述**。**本教材未取得** |
| 「public reporting」關於韓國金融機構個資外洩與 ARTEX | 原文正文，**未給來源** | 2026-10 | **無法查證**。原文未指名任何機構、案件或日期 |

### 9.1 單一來源情報的判定（本教材分析）

**本篇的主體是單一來源情報，但有一個部分不是。**必須分開講：

| 主張 | 單一來源？ |
|---|---|
| 密碼噴灑的全部數字（151,000＋、2,900/分、98%、0 成功） | **是**。只有微軟遙測 |
| 下游租戶的後續活動與後門殘留 | **是**。只有微軟遙測 |
| 「Storm-0940 是 ConnectWise 入侵的行為者」 | **是**，且為 assesses 層級的評估 |
| 「ConnectWise 發生了供應鏈入侵」 | **否**。ConnectWise 自己公告，Huntress 獨立分析，微軟第三家。三方，但 ConnectWise 是當事方 |
| 「144.172.64[.]99 同時出現在兩個事件」 | **部分**。微軟說 ConnectWise 10-16 公告列出了相同 IP。若屬實，這是**兩個獨立機構的指標交集**，是全篇最強的一條證據。本教材因未取得 ConnectWise 公告，**標為待驗證** |
| ARTEX 的技術描述 | **是**。只有微軟的分析 |
| 「ARTEX 被多地區行為者使用」 | **是**，且無任何細節 |

**課堂上的操作：**請學員把上表的「是」與「否」各自上色，然後問：如果微軟這份報告某個細節有誤，哪些結論會跟著倒？答案是**除了「ConnectWise 被入侵」以外的全部**。

### 9.2 本教材未能獨立查證的部分

本教材製作時，本工作環境的網路政策**封鎖了部分外部網域**，因此 Huntress 的分析、ConnectWise 的三份公告，以及韓國金融機構案的任何報導，**均未取得**。本節所有「獨立查證」的標記，僅依據微軟原文的引述，**不是本教材親自核對的結果**。後續人工審核時請優先補上 ConnectWise 公告的 IP 清單核對（見第 12 節）。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **兩個觀測者、兩個不重疊的盲區。**模型供應商看得到模型與意圖，看不到受害者；平台廠商看得到受害者，看不到模型。ARTEX 這種模型無關的編排層讓這個斷裂變成結構性的，而不是偶發的。這是本模組存在的最強理由。
2. **AI 的 uplift 有兩種，防禦意涵相反。**弱者變強（擴大覆蓋面）vs 強者變快（縮短處置延遲）。Storm-0940 是後者：它 2021 年就會 OAuth 濫用，AI 給的是 machine speed。
3. **第五種防線失效模式：速度壓縮。**不是偵測失敗，是偵測成功而處置來不及。解法不是更好的偵測。
4. **代理式自動化不等於隱蔽。**15 萬次失敗登入、98% 鎖定、零成功，是一個人類操作者不會做的事。自動化移除了節制。
5. **最吵的路徑失敗，最安靜的路徑成功。**真正的損害來自不需要通過身分驗證的受信任路徑（T1199）。
6. **ATT&CK 滿分不等於防得住。**框架記錄動作，不記錄速度、並行度與「誰在決策」。
7. **IOC 壽命在代理式攻擊下被壓縮到天。**原文自己標了 VPN IP 的有效期是兩天，又要求讀者不要只看公布的 IP。
8. **供應鏈入侵的處置成本不對稱。**入侵一次，處置 N 次；而且供應商處置完，下游的後門還在。

### 10.2 課堂討論題

1. 微軟從頭到尾沒有指名 ARTEX 用的是哪一家的模型。**這是它不知道，還是它知道但選擇不寫？**兩種情況對威脅情報的意義有何不同？若是前者，整個產業該如何補這個缺口；若是後者，不寫的理由可能是什麼（法務、合作關係、避免為攻擊者背書）？
2. 15 萬次失敗登入、零成功。如果這發生在**你的**組織，你的 SOC 會把它分類成「已阻擋的例行噪音」還是「重大事件」？而在同一週，供應鏈那條安靜的路正在得手。**你的告警優先級規則，會不會剛好把注意力放在失敗的那一半？**
3. 原文說多個案例從鎖定到特權不到 3 小時，又說「速度讓防禦者幾乎沒有時間反應」。**那麼，繼續投資偵測能力的邊際效益還剩多少？**如果處置必須自動化，誰來承擔自動撤銷憑證造成業務中斷的責任？這個決定該由 SOC 做，還是該由風險長做？
4. ARTEX 是**開源**的滲透測試框架。它與 Metasploit、Cobalt Strike 的雙重用途爭議有什麼結構上的相同與不同？「可以接任何模型」這個設計，讓它比前兩者更危險還是更不危險？（提示：本課程[能力評測研究](../08-capability-research/02-weapons-dev-evals-and-policy.html)的開源治理一節可對照。）
5. 本課程教了八個模組的「模型供應商防線」。如果攻擊者的編排層可以指向任何推論端點，**這八個模組教的東西有多少還有效？**請區分：哪些防線是模型層的（會被繞過）、哪些是平台層的、哪些是受害者端的。
6. 微軟說「the majority of the targeting wasn't successful」，又說「achieved privileged cloud persistence at many organizations」。**兩句都沒有分母。**作為 CTI 分析師，你要怎麼在簡報裡誠實呈現這份報告，而不讓決策者自行腦補一個數字？

### 10.3 桌面演練建議（不含攻擊操作）

**演練一：第三方應用程式的行為邊界（90 分鐘，治理與 SOC 混編）**

不碰任何真實系統。給每組一張虛構的「租戶第三方應用程式清單」（備份工具、會議錄製、CRM 連接器、監控代理各一），每個標註其 OAuth 權限範圍。任務：
1. 為每個應用程式寫出三句「它**應該**做的事」與三句「它**絕不應該**做的事」。
2. 把第 2 句轉成一條可查詢的條件（不需要真的能跑）。
3. 檢查你寫的條件，有多少會被該廠商的正常升級或功能擴充觸發？

交付：一份應用程式行為基線草案，附每條規則的合法反例。**教學目的**：讓學員親身體會「備份工具讀 Key Vault 為什麼不會被擋」。

**演練二：3 小時的處置時鐘（60 分鐘，桌面推演）**

給一條虛構時間線：T+0 收到「第三方應用程式自我指派高權限角色」告警。主持人每 15 分鐘推進一次，宣布攻擊方的下一個動作。各組必須在每個時點說出：現在誰被通知了、誰有權做決定、做了什麼不可逆的動作。T+180 分鐘結算。

交付：一張 RACI 表與一份「哪些處置可以預先授權自動執行」清單。**教學目的**：把「處置延遲」從抽象概念變成具體的分鐘數。

**演練三：IOC 壽命排序（30 分鐘，暖身）**

把第 7 節的九條 IOC 加上三條本教材提出的行為特徵，打散發給各組，要求依「預期有效壽命」排序並說明理由。公布原文對 VPN IP 的註記後再討論一次。**全程禁止對任何指標做任何查詢**，這本身就是演練的一部分（主持人應明確說明理由）。

### 10.4 對台灣的意涵

1. **目標產業清單直接命中台灣的核心產業。**原文列出的 14 個產業包含 **semiconductor**、**manufacturing**、**aerospace and defense**、**technology**。這不是本案特意鎖定台灣，但台灣的產業結構在這份清單上的暴露面特別大。
2. **行為者是中國國家對齊，動機是資料竊取。**與本課程 [GTG-14020 宗教事務情報](../03-surveillance/GTG-14020-religious-affairs-taiwan-church.html)、[GTG-14022 輿情監控](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html)所記錄的對台情蒐活動屬於**不同的行動線**（那兩案是監控，本案是商業與技術情報竊取），但來源國一致。不應把它們併成同一個行動，但可以放在同一張威脅地圖上。
3. **MSP 與多租戶應用程式是台灣中小企業的結構弱點。**台灣大量中小型組織把備份、端點管理、郵件安全外包給少數幾家 MSP 或系統整合商，且普遍以多租戶應用程式形式授予高權限。本案的攻擊路徑**完全適用**：打一家，碰到全部。這是台灣在這份報告裡最應該在意的一點，遠大於 IOC 本身。
4. **處置速度是台灣組織的結構性劣勢。**3 小時的時間窗，對多數沒有 24 小時輪值 SOC、且需跨廠商協調才能撤銷憑證的台灣組織，實務上等於無法處置。這直接指向本課程[台灣公部門 AI 導入與資安驗收](moda-2026-01-public-sector-ai-playbook.html)所談的採購與驗收問題：**契約裡有沒有寫「廠商應在多久內配合撤銷憑證」？**
5. **可以立刻做、不需要新預算的三件事（本教材建議）：**（一）盤點所有租戶內的多租戶第三方應用程式，**以應用程式 ID 而非顯示名稱**盤點；（二）對每個高權限應用程式問一句「它上一次新增憑證是什麼時候、誰核准的」；（三）把「撤銷 service principal 憑證」寫進預先授權的處置清單，不必逐案呈核。

## 11. 關鍵原文引文

1.（What's happening）「Agents are not constrained by factors affecting humans – they can work around the clock, on weekends, and on holidays and attempt multiple breach paths simultaneously enabling significantly reduced time from selecting a target to achieving objectives, increasing the speed and impact of complex attacks like supply chain compromises.」
   譯：代理不受影響人類的因素限制，它們可以全天候、在週末與假日工作，並同時嘗試多條入侵路徑，大幅縮短從選定目標到達成目的的時間，提高供應鏈入侵這類複雜攻擊的速度與衝擊。

2.（What's happening）「When automated with AI, these activities generate a large volume of traffic and log data that may generate alerts. However, the speed of the activity allows very little time for Defenders to respond to those alerts and remediate the actor's access in a coordinated fashion.」
   譯：當這些活動以 AI 自動化執行時，會產生大量流量與日誌資料，可能觸發告警。然而活動的速度讓防禦者幾乎沒有時間回應這些告警，並以協調一致的方式移除行為者的存取權。

3.（What is ARTEX?）「ARTEX is an open-source penetration testing framework that can use any AI model to automate a variety of offensive security workflows.」
   譯：ARTEX 是一個開源的滲透測試框架，可以使用任何 AI 模型來自動化多種攻擊性資安工作流程。

4.（What is ARTEX?）「ARTEX is a system of LLM-driven agents that run an autonomous penetration test from reconnaissance through data exfiltration with little needed human interaction.」
   譯：ARTEX 是一套由 LLM 驅動的代理系統，從偵察一路到資料外傳執行自主的滲透測試，幾乎不需要人類介入。

5.（What is ARTEX?）「While OAuth application abuse is a typical part of Storm-0940's toolset, in this case the actor used ARTEX to accelerate the activity to machine speed.」
   譯：雖然 OAuth 應用程式濫用本來就是 Storm-0940 工具組的一部分，但這一次該行為者用 ARTEX 把這個活動加速到機器速度。

6.（Password Spraying）「Despite the scale, no successful authentication, token issuance, Graph call, or directory change was observed.」
   譯：儘管規模龐大，未觀察到任何成功的驗證、權杖核發、Graph 呼叫或目錄變更。

7.（Downstream customer access）「...the AI agents operating on behalf of the threat actor continued to use the same IP range to authenticate to customer environments using the illicit access acquired through these stolen app credentials, effectively taking advantage of the already established trust by these apps within a tenant.」
   譯：代表威脅行為者運作的 AI 代理持續使用同一個 IP 網段，以這些竊得的應用程式憑證所取得的非法存取權驗證進入客戶環境，實際上就是利用這些應用程式在租戶內既有的信任關係。

8.（Downstream customer access）「This allowed the threat actor to operate without requiring an interactive user sign-in.」
   譯：這讓威脅行為者得以在不需要互動式使用者登入的情況下運作。

9.（Downstream customer access）「These changes can remain active as a backdoor even after the original compromised application is mediated.」
   譯：即使最初遭入侵的應用程式已被處置，這些變更仍可能作為後門持續有效。

10.（What's happening）「While the majority of the targeting wasn't successful, Storm-0940 achieved privileged cloud persistence at many organizations in a brief time.」
    譯：雖然多數的鎖定並未成功，Storm-0940 仍在短時間內於許多組織取得了雲端特權持久化。

11.（Downstream customer access）「The presence of an affected application, or even successful authentication, does not necessarily indicate unauthorized data access or data exfiltration.」
    譯：受影響應用程式的存在，甚至是成功的驗證，並不必然代表發生了未授權的資料存取或資料外傳。

12.（Advanced hunting，查詢二說明）「Results require further correlation, as authentication alone does not establish compromise.」
    譯：查詢結果需要進一步關聯分析，因為單憑驗證行為並不足以認定遭到入侵。

13.（Immediate actions）「Investigate unfamiliar sources and activity outside expected vendor infrastructure; do not limit review to the published IPs.」
    譯：調查不熟悉的來源，以及預期廠商基礎設施之外的活動；不要把檢視範圍限制在已公布的 IP。

14.（Indicators of compromise，VPN IP 列）「since they are VPN IPs, it is transient and relevant for investigation on October 15 and 16 in context with compromised applications.」
    譯：由於它們是 VPN IP，具有暫時性，只在 10 月 15 日與 16 日、且與遭入侵應用程式相關的脈絡下，才對調查有意義。

## 12. 未能驗證之處與研究限制

**核對範圍說明：**來源發布日 2026-10-21；原文所述觀察期間 2026-09 至 2026-10-16；本教材加入日 2026-10-26；本教材以 Playwright 完整渲染原文頁面後逐段核對，含 MITRE ATT&CK 表、IOC 表、四段 KQL 查詢與 References。未對任何 IOC 做任何形式的查詢。

### 12.1 原文內部的不一致（本教材發現）

**應用程式 ID 數量矛盾。**Mitigation 段落要求「Inventory all **four** application IDs listed in this profile」，圖 1 的替代文字提到「using **4** application credentials」，但全文四段 KQL 查詢中列出的 ConnectWise 應用程式 ID 只有**三個**（Cloud Backup、MS Teams、MS Graph）。**第四個應用程式 ID 在原文任何位置都沒有出現。**三種可能：（一）原文漏列；（二）第四個 ID 在 ConnectWise 公告而非本文；（三）「four」為筆誤。本教材**無法判定**，使用本報告做事件回應的讀者應直接向 ConnectWise 或微軟確認。

### 12.2 原文未提供而本教材無法補上的資訊

| 項目 | 狀態 |
|---|---|
| ARTEX 使用的 AI 模型與供應商 | **原文未寫**。本教材未嘗試查詢，也不推測 |
| ARTEX 的專案來源、開發者、版本 | **原文未寫** |
| Storm-0940 使用的是公開版或改作版 ARTEX | **原文未寫** |
| 「hundreds of organizations」的實際數字與分布 | **原文未寫**，無分母 |
| 「many organizations」取得特權持久化的實際數字 | **原文未寫**，無分母 |
| 「less than 3 hours」的樣本數、中位數、分布 | **原文未寫**。只說 multiple instances |
| 歸因「assesses」對應的信心等級定義 | **原文未寫**，未附量表 |
| 韓國金融機構個資外洩案的來源 | **原文未指名**，只寫 public reporting |
| 「multiple geographic regions」是哪些地區 | **原文未寫** |
| 是否有資料外傳、外傳了什麼 | **原文明確表示無法據此認定** |
| ARTEX 的樣本雜湊、YARA、網路指紋 | **原文未提供任何一項** |
| 密碼噴灑的 8 個組織屬於哪些產業 | **原文未寫** |

### 12.3 本教材因環境限制未能核對的外部來源

製作本教材時，本工作環境的網路政策封鎖了部分外部網域，以下三項**未能取得原文**，第 9 節中與其相關的標記僅依微軟的引述：

1. **Huntress 的分析**（原文 References 第 1 條，標題含「ConnectWise (SkyKick)」）。注意該標題出現了 **SkyKick** 一詞，而微軟正文從未提及 SkyKick。兩者的關係（品牌併購、產品線、或純屬 Huntress 的描述）**本教材無法確認**。
2. **ConnectWise Trust Center 的 Cloud Backup 公告**（原文 References 第 2 條）。**這是本教材最想補上的一項**：第 9 節判定為「全篇最強證據」的那條 IP 交集（`144.172.64[.]99` 同時出現在微軟遙測與 ConnectWise 公告），目前只有微軟單方面的陳述支持。
3. **ConnectWise 的技術調查與修復指引**（原文 References 第 3 條）。

### 12.4 方法論限制

1. **單一廠商遙測。**除「ConnectWise 發生入侵」一事外，本篇所有事實主張都只有微軟一方。
2. **沒有 uplift 量化。**原文量化了**活動規模**，沒有量化 **AI 帶來的提升**。沒有對照組、沒有「若無 AI 需時多久」的估計。任何把規模數字當 uplift 引用的做法都是錯的（見第 2 節末）。
3. **攻擊成效無分母。**「多數失敗」與「許多組織被取得特權」並存且皆無數字。
4. **廠商利益相關。**原文在 Additional recommendations 段落推介 Microsoft Security Dashboard for AI 等多項自家產品。這不使技術內容失效，但閱讀「防線缺口」段落時應知道，缺口的描述方式與產品定位之間可能存在選擇性。
5. **本教材的分析性內容未經實測。**第 5 節的偵測構想、第 7 節的 IOC 壽命評級、第 8.3 節的缺口表、第 10 節的演練設計，全部是本教材的分析與假說，**無遙測驗證、無誤報率數據**，不可直接部署。每條偵測構想都附了合法反例，請連同反例一起使用。
6. **ARTEX 的任何進一步資訊，本教材刻意未查。**依本課程安全紅線，本教材不對攻擊框架做任何額外蒐集，也不記述任何可操作內容。原文的描述已是本教材的上限。
