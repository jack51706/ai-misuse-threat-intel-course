# 微軟威脅情報團隊《Threat actors use agentic AI tooling to find and abuse exposed secrets》（2026-11）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[Threat actors use agentic AI tooling to find and abuse exposed secrets](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/) ｜ 整理日期：2026-11-16
>
> 證據邊界：本篇核對微軟官方該篇原文（含偵測對應表、IOC 清單、五段 advanced hunting 查詢名稱與處置建議清單）。本教材**未取得**：Todyl 的同期分析原文、ARTEX 專案本身的任何資料、受害租戶端的鑑識資料、被入侵的多租戶應用程式廠商公告，以及原文 Figure 1 的圖內文字（WebFetch 的 markdown 轉換未保留圖片內容，只取得圖說）。第 4 節的對照、第 5 節的框架判讀、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。全程未對任何 IOC 連線、解析或查詢。本篇不含任何可操作的攻擊內容。

## 1. 一頁速覽

- **學習目標：**這是本課程目前取得的材料中，**最接近「量測到 AI 代理自我修正速度」的一篇**。原文記下三次「API 呼叫失敗，接著換參數成功」的時間差：**約 28 秒、約 60 秒、約 80 秒**。這三個數字的教學價值高於全篇其他內容，因為它們是**可被獨立觀測、可寫成偵測規則、且不依賴行為者自述**的 agentic 行為指紋。
- 2026-11-05 發布，Microsoft Threat Intelligence 與 Microsoft Security Research 共同掛名，標示 **14 min read**，體裁是**處置導向的研究型通報**。
- **核心事件：**原文稱「**Starting in August 2026**」，威脅行為者用一套**代理式 AI 攻擊框架**大量查詢**公開 GitHub 儲存庫**，搜尋外洩的 secrets，包含「credentials, application credentials, and AI inference API keys」。查詢字串的組合方式是：目標組織名稱，加上 secret 類關鍵字，加上雲端服務關鍵字，或加上 **AI 供應商關鍵字**。
- **最值得上課講的一個數字：**原文逐字寫「**In one observed case, an AI agent progressed from searching for the client secrets in GitHub to exfiltrating data from Azure Key Vault in five minutes.**」從「在 GitHub 上搜尋」到「從 Key Vault 外傳資料」，**五分鐘**。
- **第二個關鍵事實：**本篇**不指名任何行為者**。原文明說 ARTEX 相關的網路指標是 **unattributed**（未歸因），只以連結指向另一篇 2026-10-21 的 Storm-0940 文章。這與本模組[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)形成對照：同一個框架，一篇有國家級歸因，一篇明說沒有。
- **AI 自己成為目標：**原文反覆指出代理鎖定的是**AI 服務本身的憑證**，包含主要 AI 供應商的 API 金鑰、以及可存取 **Foundry Tools**（前身 Azure Cognitive Services）的 OAuth 應用程式。被偷的 Azure AI 資源還被嘗試驗證有效性，由 Defender for Cloud 的 AI threat protection 攔到。
- **一條供應鏈路徑：**原文提到一個**多租戶應用程式**的憑證在**來源端**（廠商自有的應用程式）被入侵，然後用來存取**多個下游租戶**。原文**未說明**這個憑證最初是怎麼被取得的。
- **本篇對防禦方最刺耳的一句（本教材判讀）：**原文的處置建議明說，要「**Look for behavior as well as the IP**」，並具體給出行為門檻：同一個位址對**三個以上**服務主體進行驗證、成敗混雜；或同一個應用程式在**短時間內**跨 ARM、Key Vault、Storage 與 Graph 四個端點索取 token。這是一個承認：**IP 封鎖對換得比你快的對手無效**。
- **這份研究在課程裡要教什麼：**（一）**AI 代理的「重試延遲」是一個新的可觀測量**，以及它為什麼比 user agent 更難被攻擊者抹掉；（二）當 AI 推論金鑰本身成為贓物，**模型供應商的客戶與模型供應商的防線之間出現一條新的責任縫隙**；（三）未歸因的威脅情報怎麼讀。
- 限制：單一廠商遙測；無行為者歸因；無受害者數量與產業分布；無 MITRE ATT&CK 技術 ID；全篇**沒有任何 uplift 量化**（沒有對照組、沒有「若無 AI 需時多久」）；五分鐘那一案的分母（總共觀測到幾案、五分鐘是最快還是典型）未揭露。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | **Microsoft Threat Intelligence ＋ Microsoft Security Research**（共同掛名，無個別作者署名） |
| 發布日期 | **2026-11-05** |
| 文件形式 | 微軟資安部落格長文，標示 **14 min read**，含 1 張 TTP 流程圖（Figure 1）、1 張三欄偵測對應表、5 段具名 advanced hunting 查詢、處置與強化建議清單 |
| 分類標籤 | Research；Credential theft；AI threats |
| 資料型態 | **微軟平台側遙測**：Entra ID 登入事件（含服務主體與非互動式登入）、Microsoft Graph 稽核、Azure Resource Manager 控制平面日誌、Key Vault 與 Storage 診斷、Azure DevOps 稽核、Microsoft 365 統一稽核、Defender for Cloud 告警 |
| 涵蓋期間 | GitHub 查詢活動「**Starting in August 2026**」；後續雲端入侵「**As early as October 28, 2026**」 |
| 涉及 AI 模型 | **未指名**。原文只說「an agentic AI offensive framework」，並以 ARTEX 的預設工具清單間接指認框架 |
| 行為者 | **未指名**。原文明說 ARTEX 相關網路指標為 **unattributed** |
| 受影響第三方 | 一個未指名的**多租戶應用程式廠商**；受害產業與地理分布**全篇未描述** |
| 章節結構 | 標題 ／ From exposed secrets to cloud compromise ／ Follow-on actions（Credential abuse via Entra ID、Cloud API adjustments indicative of adaptive behavior、OAuth application abuse）／ Mitigating application credential abuse activity ／ Defending against agentic AI attacks ／ Microsoft detections ／ Advanced hunting queries ／ Microsoft Security Copilot ／ Threat intelligence reports ／ Learn more |
| MITRE ATT&CK | **無專節、無技術 ID**。偵測表只用戰術名稱（Initial access、Discovery、Credential access、Command and control） |

**體裁判讀（本教材分析）：**這篇的重心在「客戶現在要做什麼」。敘事段落大約只占全文三分之一，其餘是處置、偵測與獵捕。這個體裁特徵決定它的證據分布，建議在課堂上先建立這張表再談內容：

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| 三次 API 版本自我修正的時間差（約 28／60／80 秒） | **控制平面日誌的直接時序計數** | **最高**。有明確的失敗碼（HTTP 400）、明確的成功碼（HTTP 200）、明確的參數變化（ARM API version 2023-07-01），且對微軟自身無宣傳利益 |
| 「五分鐘從 GitHub 到 Key Vault」 | 微軟遙測的單案描述 | **中**。數字具體，但**只有一案**、無分母、無時間戳、無法判斷是最快案例還是典型案例 |
| 服務主體登入來自兩個 IP、跨數十個應用程式與多個租戶 | 微軟遙測 | 高。有具體日期（10-28 起）與具體 IP |
| GitHub 查詢量「large volumes」、查詢字串的組合模式 | 微軟對外部平台活動的觀測 | **中低**。無次數、無時間分布，且微軟並非 GitHub 查詢日誌的主要持有者（原文未說明這段資料怎麼來的） |
| ARTEX 預設工具清單 | 微軟對一個外部框架的分析 | 中高。具體到工具層，但無樣本雜湊、無專案來源 |
| 被竊 AI 資源「might have attempted to abuse」 | **推測用語** | **低**。原文自己用了 might |
| 65.87.223[.]26 與 157.22.126[.]128 | 「**potentially associated**」 | **低**。原文自己標示為可能相關 |
| Todyl 報告同一組 IP | 第三方引述 | 中。見第 9 節，這是全篇**唯一**可能構成獨立佐證的一條 |

**最重要的一條體裁警告（本教材分析）：**原文標題用了「agentic AI tooling」，正文也多次強調 machine speed，但**全文沒有任何一處量化 AI 帶來多少能力提升**。它量化的是**活動的時間特徵**（28 秒、60 秒、80 秒、5 分鐘），不是 uplift。這兩者的差別，與本課程[證據與方法](../shared/04-evidence-and-methods.html)所談的「未配對時間不當加速倍數」是同一條紀律：**沒有對照組的時間數字，只能說明速度，不能推論能力**。

## 3. 主要發現與事件逐段摘要

### 3.1 階段一：公開儲存庫的 secret 搜捕（2026-08 起）

原文陳述：

> 「Microsoft Threat Intelligence has observed threat actors using an agentic AI offensive framework to search public GitHub repositories for exposed secrets, including credentials, application credentials, and AI inference API keys.」

查詢字串的組合模式，原文列出四類元素：

1. 目標組織的名稱
2. secret 相關關鍵字
3. 雲端服務關鍵字
4. **AI 供應商關鍵字**

原文同時指出，在公開程式碼儲存庫裡搜尋外洩憑證「is a well-documented technique」，也就是**手法本身不新**。新的是什麼，原文的框定是：ARTEX 讓行為者「scan multiple repositories faster」，而且**代理會自己分析結果並發動後續攻擊**，因此大幅減少整條攻擊鏈上的 hands-on-keyboard 需求。

> ［分析］第四類元素是本節最值得停下來講的一點。把「AI 供應商關鍵字」放進搜尋條件，意味著攻擊者**把 AI 推論金鑰當成一個獨立的贓物類別**在收，不是順手撿到。這與本模組[盜用雲端模型存取與轉售](gtig-2026-11-llmjacking.html)描述的 LLMjacking 經濟，以及本課程[GTG-50021 假轉售商](../01-cyber/GTG-50021-fake-reseller.html)的 Loot／Compute／Cover 框架，指向同一個市場。差別是：GTIG 看到的是**金鑰被匯聚轉售**，微軟看到的是**金鑰被誰、用什麼工具、在哪裡收**。兩份併讀才看得到完整的供需兩端。

### 3.2 階段二：雲端身分濫用（2026-10-28 起）

原文的時間錨點是「**As early as October 28, 2026, Microsoft began observing successful service principal sign-ins**」。攻擊鏈各段如下（依原文整理）：

| 階段 | 原文描述的行為 |
|---|---|
| 身分使用 | 代理框架用**外洩或竊得的應用程式憑證**，以**服務主體**身分登入 Entra ID 租戶，以及連帶的 Azure 與 Microsoft 365 資源。登入主要來自 `199.19.77[.]84` 與 `199.19.77[.]18`，在「dozens of associated applications」與多個租戶上成功 |
| 憑證收割 | 鎖定**會回傳憑證的操作**：storage account keys、App Service settings、connection strings、publishing credentials、AI／ML connections and datastores、AKS user credentials |
| 資料存取 | 被入侵的應用程式存取 **SharePoint 與 OneDrive**（檔案下載、信箱項目存取）；部分租戶出現 **Microsoft Graph 搜尋**，搜尋「content of interest」 |
| 環境測繪 | 列舉 subscriptions、resource groups、permissions、**AI model deployments**、service configurations |
| AI 資源驗證 | 嘗試**驗證竊得的 Azure AI 資源**是否有效，由 Defender for Cloud 的 AI threat protection 識別。原文用詞：行為者「**might have attempted to abuse**」這些資源以支援更廣泛的活動 |
| OAuth 濫用 | 多個案例中，代理取得**單一租戶 OAuth 應用程式**的 token，然後用它列舉資源、**外傳 Key Vault secrets**、在 **Azure DevOps** 中搜尋 secrets、並對 Azure VM 使用 **Run Command**。原文指出 Run Command 可暴露未受保護的憑證，並促成持久化或橫向移動 |
| AI 憑證專注 | 代理反覆鎖定 AI 服務憑證，包含主要 AI 供應商的 API 金鑰，以及可存取 **Foundry Tools**（前身 Azure Cognitive Services）的 OAuth 應用程式 |

一條供應鏈路徑，原文單獨交代：一個**多租戶應用程式**的憑證在**來源端**（廠商自有的應用程式）被入侵，然後被用來存取**多個下游租戶**。原文**未說明**這個憑證最初是如何被取得的。

```mermaid
flowchart TD
    A["公開 GitHub 儲存庫"] -->|"代理式查詢<br/>（組織名 + secret 關鍵字<br/>+ 雲端／AI 供應商關鍵字）"| B["外洩的應用程式憑證<br/>與 AI 推論 API 金鑰"]
    B --> C["以服務主體身分登入<br/>Entra ID 租戶"]
    C --> D["環境測繪<br/>（訂閱／權限／AI 模型部署）"]
    C --> E["憑證收割<br/>（storage keys、connection strings、<br/>AKS 憑證）"]
    C --> F["資料存取<br/>（SharePoint／OneDrive／Graph 搜尋）"]
    E --> G["Key Vault secrets 外傳"]
    E --> H["Azure DevOps 內再搜尋 secrets"]
    E --> I["Azure VM Run Command<br/>（持久化與橫向移動）"]
    B --> J["AI 資源有效性驗證<br/>（Defender for Cloud AI threat protection 攔到）"]
    K["廠商自有的<br/>多租戶應用程式"] -->|"憑證在來源端被入侵"| L["多個下游租戶"]
    style G fill:#fdd,stroke:#333
    style J fill:#dfd,stroke:#333
```

### 3.3 最重要的一段：代理的自我修正有可量測的延遲

原文在「Cloud API adjustments indicative of adaptive behavior」一節記下三組觀測。模式一致：**失敗的 API 呼叫，接著換掉參數，然後成功**。

| 目標 | 失敗 | 修正後 | 時間差（原文用 approximately） |
|---|---|---|---|
| **Key Vault** secret metadata 列舉 | 對 ARM 使用了**資料平面**的 API 版本，回 **HTTP 400** | 改用 **ARM API version 2023-07-01**，回 **HTTP 200** | **約 28 秒** |
| **SQL firewall rules** | GET 使用過期的 API 版本，回 **HTTP 400** | 同一請求改用支援的版本，回 **HTTP 200** | **約 60 秒** |
| **Application Insights** | POST 使用過期的 API 版本，回 **HTTP 400** | 改用支援的版本，回 **HTTP 200** | **約 80 秒** |

> ［分析］**這是本篇最高價值的三行，理由有三。**
>
> **第一，它是行為指紋，不是基礎設施指紋。**原文自己承認攻擊者「can change IPs, user agents, and other fingerprints」，所以網路層封鎖未必有效。但「失敗 400 → 換參數 → 成功 200，間隔數十秒」這個模式**是代理運作方式的直接後果**，不是可以隨手換掉的裝飾。要抹掉它，攻擊者得改掉代理的工作方式本身。
>
> **第二，它落在人類與腳本之間的縫隙。**純腳本不會「失敗後自己讀錯誤訊息、推論出正確的 API 版本、重組請求」，它只會重試或停下。人類工程師做這件事要查文件，典型耗時以分鐘到十分鐘計，而且重試間隔會呈現人類的不規則分布。**28 到 80 秒的、帶語意修正的重試**，正好是 LLM 代理的特徵區間。本課程[網路行動章節導論](../01-cyber/00-cyber-trends-and-skills.html)談 uplift 三軸（speed／scale／depth）時，這一段提供了 **speed 軸上一個可落地的量測單位**。
>
> **第三，它可以寫成假說型偵測規則。**見第 5 節與第 8.3 節。但必須寫成**假說**：原文沒有給誤報率，也沒有給正常維運情境下的基準分布。合法的反例很容易想到，例如 CI／CD 管線在 SDK 升級後踩到 API 版本不符、工程師照著錯誤訊息修正 Terraform provider 版本，兩者都會產生「400 後數十秒 200」的序列。

### 3.4 其他觀測到的活動

| 指標 | 原文描述 |
|---|---|
| `65.87.223[.]26` | 惡意操作，包含**在 user agent 裡嵌入 shell 命令**進行漏洞利用，以及嘗試取得 App Service 的認證 token |
| `157.22.126[.]128` | 對 Azure AI services 上的 **AI 工作負載**進行偵察 |

原文將這兩個位址標示為「**potentially associated with this campaign**」。另外 `199.19.77[.]18` 被註明是 **Tor exit node**，且「**might be associated with unrelated malicious activity**」。

ARTEX 的預設工具，原文列出：**Nmap、curl、wget、Python HTTP clients、Norma SDK WebFetch、以及透過 Playwright 的 headless Chromium**。

> ［分析］這份工具清單與本模組[ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)、[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)、以及本週同批的[ARTEX 擴散至金融業](microsoft-2026-11-artex-financial-sector.html)完全一致。四份教材併讀，可以看到同一個框架在三個月內被**國家級行為者**（Storm-0940）、**未歸因叢集**（本篇）與**財務動機犯罪叢集**（Storm-3358）同時使用。這個「同一套工具、三類行為者」的分布，是本課程[跨案例分析](../shared/01-cross-cutting-analysis.html)所談「複雜度脫鉤」最乾淨的外部證據：工具的能力門檻降到任何一類行為者都能用。

## 4. 與 Anthropic 2026-09 報告的對照

> 本節的 ［Anthropic］ 內容經本課程模組 01 與 07 既有教材轉引，屬二手引用；本次執行未直接核對 PDF 原文。要用於正式文件者請回頭核對頁碼。

### 4.1 重疊最強的一組：AI 產業自身成為標的

| 面向 | 本報告（微軟 2026-11-05） | Anthropic 2026-09 報告 |
|---|---|---|
| 贓物類別 | **AI inference API keys** 被列為獨立的搜尋目標；代理鎖定主要 AI 供應商 API 金鑰與 Foundry Tools OAuth 應用程式 | [GTG-50020](../01-cyber/GTG-50020-ai-supply-chain.html)：財務動機行為者**轉向 AI 產業**，在評測沙箱用 prompt injection 竊取金鑰 |
| 取得途徑 | 公開儲存庫搜捕，加上雲端身分濫用 | 評測沙箱的 prompt injection；[GTG-50021](../01-cyber/GTG-50021-fake-reseller.html) 的假轉售商與憑證收割 |
| 變現 | **原文未描述**。只說「might have attempted to abuse」 | GTG-50021 的 Loot／Compute／Cover 三分法明確描述變現 |

> ［分析］這一組是**趨勢一致、機制互補**。Anthropic 看到的是 AI 供應鏈的**內側**（沙箱、評測環境、轉售商），微軟看到的是**外側**（公開儲存庫、客戶雲端租戶）。兩邊指向同一個結論：**AI 基礎設施已經是一個獨立的攻擊面，不只是攻擊工具**。本課程[非法蒸餾章節導論](../07-distillation/00-distillation-intro-and-mitigations.html)談的是模型權重被偷，這裡談的是**存取權本身**被偷，兩者要分開教。

### 4.2 速度：同一個主題，兩種不同強度的證據

| 面向 | 本報告 | Anthropic 2026-09 報告 |
|---|---|---|
| 證據形式 | **控制平面日誌的時間差**（28／60／80 秒；5 分鐘） | **對話與工作流內容**（例如 [GTG-10007](../01-cyber/GTG-10007-exploit-foundry.html) 的 agent swarm、[GTG-20006](../01-cyber/GTG-20006-russian-espionage.html) 的自主逃避偵測閉環） |
| 可觀測者 | 受害者環境的平台廠商 | 模型供應商 |
| 能不能推論 uplift | **不能**。無對照組 | 部分可以。Anthropic 有同一行為者在不同時期的對比，以及 speed／scale／depth 三軸框架 |

> ［分析］這是本篇最重要的方法論對照。微軟的數字**精確但不可推論**：28 秒是事實，但「若無 AI 要多久」不存在於資料裡。Anthropic 的敘述**可推論但不精確**：它能說「這個行為者原本做不到這件事」，但給不出秒級時間戳。課堂上請明確告訴學員：**想引用「AI 讓攻擊快了 N 倍」這種句子時，這兩份報告都不支持**。

### 4.3 歸因：一個明說沒有歸因的案例

| 面向 | 本報告 | Anthropic 2026-09 報告 |
|---|---|---|
| 行為者識別 | **無**。ARTEX 相關網路指標明示為 unattributed | 全部案例都有 **GTG 代號**，多數有國別與行為者類型 |
| 歸因方法 | 不適用 | 平台側帳號關聯、行為模式、語言、時區等 |

> ［分析］本篇與[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)（同一框架、有 Storm-0940 歸因）併讀，是教「**歸因不是二元**」的好材料。微軟在相隔兩週的兩篇文章裡，對同一個框架給出不同的歸因狀態。這不是矛盾，而是**證據門檻不同**：10-21 那篇用了基礎設施網段重疊（144.172.64.x）才敢寫 assesses，本篇沒有等價證據，所以明說 unattributed。學員要學會問：**這個代號背後的證據是什麼**。

### 4.4 無對應的部分

| 本報告有、本課程主體沒有 | 說明 |
|---|---|
| **代理自我修正的秒級時序** | Anthropic 報告不公開這種控制平面層級的時序資料（它看不到受害者環境） |
| **Azure 與 Entra ID 的具體技術面** | 服務主體、OAuth 應用程式憑證、Run Command、Foundry Tools 這些都不在 Anthropic 報告的視野內 |
| **受害者側的處置清單** | Anthropic 的 Disruption and mitigations 段講的是帳號停權與分類器，不是客戶端的憑證輪替 |

| 本課程主體有、本報告沒有 | 說明 |
|---|---|
| 提示內容與工作流意圖 | 微軟看不到代理的提示，因此無法判斷行為者的意圖敘事 |
| 行為者歸因與國別 | 本篇明說 unattributed |
| 模型身分 | 本篇**完全未指名任何模型或供應商** |
| 危害領域分類 | 本篇不做危害領域分類，只做戰術分類 |

### 4.5 結構性結論：兩個觀測者，兩個不重疊的盲區

這一點已在[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)第 3.3 節完整展開，此處不重複論證，只補一條本篇新增的證據：**本篇連模型都沒提**。10-21 那篇至少還說了 ARTEX「can use any AI model」，本篇對模型層完全沉默。這說明在平台廠商的視角裡，**模型身分已經不是必要的敘事元素**。對本課程是一個警訊：模組 01 到 08 的整套分析以「哪個模型被拿去做什麼」為軸，而外部世界的威脅情報正在往「不管哪個模型」的方向走。

## 5. TTP 與 MITRE ATT&CK 對應

原文**沒有** MITRE ATT&CK 專節，也沒有任何技術 ID。偵測表只用戰術名稱。以下對應是**本教材分析**，依原文描述的具體作法推出，請視為可被挑戰的判讀。

| 戰術 | 技術 ID（本教材判讀） | 本報告的具體作法 | 偵測構想（假說，未經實測） |
|---|---|---|---|
| Reconnaissance | T1593.003（Search Open Websites／Domains: Code Repositories） | 代理式查詢公開 GitHub，組合組織名 + secret 關鍵字 + 雲端／AI 供應商關鍵字 | GitHub secret scanning 含 public monitoring；對自家組織名 + 金鑰關鍵字的外部搜尋無遙測可用，屬**偵測缺口** |
| Initial Access | T1078.004（Valid Accounts: Cloud Accounts） | 以外洩應用程式憑證做服務主體登入 | 服務主體與非互動式登入日誌；`AADSTS7000215`（無效 secret）、`AADSTS7000222`（過期 secret）後緊接成功 |
| Credential Access | T1552.001（Unsecured Credentials: Credentials In Files）、T1555.006（Credentials from Password Stores: Cloud Secrets Management Stores） | 列舉並外傳 Key Vault secrets；取 storage account keys、connection strings、AKS 憑證；在 Azure DevOps 內搜尋 secrets | Key Vault 診斷日誌的 secret 列舉與讀取尖峰；單一應用程式在短窗內跨多個 secret 儲存體 |
| Discovery | T1526（Cloud Service Discovery）、T1087.004（Account Discovery: Cloud Account） | 列舉 subscriptions、resource groups、permissions、**AI model deployments**、service configurations | Azure Activity 控制平面的列舉型操作叢發；**對 AI model deployment 的列舉**是高價值低噪訊號 |
| Collection | T1530（Data from Cloud Storage）、T1114.002（Email Collection: Remote Email Collection） | SharePoint／OneDrive 檔案下載、信箱項目存取、Graph 搜尋 | Microsoft 365 統一稽核；`CloudStorageAggregatedEvents` 的異常外傳量 |
| Execution | T1651（Cloud Administration Command） | 對 Azure VM 使用 **Run Command** | Run Command 的使用本身在多數環境是罕見事件，適合做**低頻高價值**告警 |
| Persistence | T1098.001（Account Manipulation: Additional Cloud Credentials） | 在應用程式上新增 client secrets、certificates、federated credentials | Entra 稽核日誌的憑證新增事件；原文特別提醒處置時要移除**攻擊者新增的**憑證 |
| **Defense Evasion（部分）** | T1027（Obfuscated Files or Information）的鄰近行為 | **在 user agent 裡嵌入 shell 命令**（`65.87.223[.]26`） | Sentinel 的「Malformed user agent」偵測 |
| **（框架缺口）** | **無對應** | **代理式自我修正**：失敗 400 → 語意修正參數 → 成功 200，間隔約 28／60／80 秒 | 見下方 5.1 |
| **（框架缺口）** | **無對應** | **代理式編排**：單一代理在五分鐘內跨越偵察、憑證取得、資料外傳三個戰術 | ATT&CK 以戰術為階段的線性模型，無法表達「一個行為體在五分鐘內跨三階段」 |

### 5.1 兩個框架缺口的性質（本教材分析）

ATT&CK 的設計假設是**人類操作者在階段間移動**，所以它的技術粒度是「做了什麼動作」。代理式攻擊帶來兩個它表達不了的東西：

1. **修正行為本身是一個技術**。「讀錯誤訊息、推論正確參數、重組請求」在 ATT&CK 裡沒有編號，因為對人類來說這不是技術，是常識。但對偵測來說，它是**最穩定的 agentic 指紋**。
2. **階段壓縮**。五分鐘跨三個戰術，使得「偵測到 Discovery 就去阻斷」這個以階段為單位的防禦節奏失效。原文自己的處置建議已經反映了這一點：它建議看**行為組合**（一個 IP 對三個以上服務主體、一個應用程式短窗內跨四個端點），而不是看單一階段。

本課程[防線繞過與防禦總覽](../shared/03-guardrail-bypass-and-defense-overview.html)把防線失效分成四種模式。本篇對應的是**第三種（速度型失效）**：偵測成立、告警產生、但反應視窗不足。這與[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)原文那句「the speed of the activity allows very little time for Defenders to respond to those alerts」是同一個主題，本篇則提供了**秒級的量化版本**。

## 6. 圖表判讀

原文圖表數量很少，且本次執行**未能取得圖內文字**（WebFetch 的 markdown 轉換只保留圖說與 alt text）。逐項交代：

| 編號 | 類型 | 取得狀況 | 原文圖說 | 可判讀的內容 |
|---|---|---|---|---|
| 首圖 | 情境插圖 | 僅 alt text | 一個人指著程式碼，疊加 AI threats 圖示 | **無內容價值**，純版面裝飾 |
| **Figure 1** | **流程圖／TTP 對應圖** | **僅圖說，圖內標籤未取得** | 「Tactics, techniques, and procedures (TTPs) observed across the credential abuse attack chain」 | 依圖說可知它呈現**憑證濫用攻擊鏈各階段的 TTP**。圖內各階段標籤**未能取得**，因此本教材第 3.2 節的攻擊鏈表是依**正文**重建，不是依圖 |
| 偵測對應表 | 三欄表格 | **已取得欄位與列標題** | 無圖說（正文表格） | 欄位：**Tactic ／ Observed activity ／ Microsoft Defender and Sentinel coverage**。六列：Initial access（匿名或高風險 IP 登入）、Initial access（OAuth 應用程式入侵）、Initial access and discovery（ARTEX 相關網路指標）、Credential access（password spray）、Credential access（Azure Key Vault 存取）、Command and control（可疑 Microsoft Graph API 使用） |
| 五段 hunting 查詢 | KQL 程式碼區塊 | 已取得查詢名稱與目標資料表 | 無 | 見第 8.3 節 |

**課堂用法（本教材分析）：**偵測對應表那六列本身就是一份**教學素材**，因為它揭露了微軟的偵測邏輯分布：**三列落在 Initial access**（匿名 IP、OAuth 入侵、ARTEX 網路指標），**兩列落在 Credential access**，**一列落在 Command and control**。中間的 Discovery 與 Collection **沒有獨立列**。可以讓學員據此討論：為什麼偵測能力集中在入口與憑證兩端，中段為什麼薄。一個可能的答案（本教材推論）是：中段動作與正常維運的區分度最低。

**要特別提醒學員的一點：**原文 Figure 1 是全篇**唯一**的攻擊鏈全貌圖，而本教材無法判讀它。這本身是一個誠實的研究限制，不要用正文重建的流程假裝等同於原圖。見第 12 節。

## 7. IOC 與技術指標

原文公開的指標**僅限 IP 位址與一組 Entra 錯誤碼**，無網域、無雜湊、無帳號名稱。全部 defang 抄錄，**本教材全程未對任何指標連線、解析或查詢**。

| 指標 | 類型 | 原文描述 | 偵測價值與壽命（本教材判讀） |
|---|---|---|---|
| `199.19.77[.]84` | IPv4 | 服務主體登入主要來源。原文建議以 **/32** 加入 Conditional Access 的 named location 封鎖（需 Workload ID Premium），並另加使用者範圍的封鎖以涵蓋重放的工作階段 | **短**。原文自己說攻擊者 regularly 換 IP。價值在**回溯獵捕**（翻 10-28 之後的日誌），不在前瞻阻擋 |
| `199.19.77[.]18` | IPv4 | 服務主體登入來源。**Tor exit node**，且「might be associated with unrelated malicious activity」 | **極低，且有誤報風險**。Tor 出口節點封鎖會波及無關流量。**不建議直接封鎖**，只適合當回溯查詢條件 |
| `65.87.223[.]26` | IPv4 | 「potentially associated」。在 user agent 嵌 shell 命令做漏洞利用；嘗試取得 App Service 認證 token | **低**。原文自標為可能相關 |
| `157.22.126[.]128` | IPv4 | 「potentially associated」。對 Azure AI services 的 AI 工作負載偵察 | **低**。同上 |
| `AADSTS7000215` | Entra 錯誤碼 | **invalid secret** | **高且壽命長**。這不是 IOC，是**行為訊號**。原文明說它意味「someone holds a credential for your app」。錯誤碼不會因攻擊者換基礎設施而改變 |
| `AADSTS7000222` | Entra 錯誤碼 | **expired secret** | **高且壽命長**。同上。原文特別強調：**失敗之後緊接成功，是緊急事件** |

**ARTEX 預設工具指紋**（原文列出，不是 IOC 但常被當指標用）：Nmap、curl、wget、Python HTTP clients、Norma SDK WebFetch、透過 Playwright 的 headless Chromium。

> ［分析］原文對這組工具指紋的態度要原文照引，因為它直接否定了一種常見的誤用：攻擊者「can change IPs, user agents, and other fingerprints」，所以**基於網路特徵的封鎖未必能阻止 AI 代理**。把 ARTEX 的預設 user agent 寫成封鎖清單，是一個**只擋住預設設定的措施**，壽命以天計。
>
> 本節真正的教學點是那兩個 **AADSTS 錯誤碼**。它們的壽命遠高於任何 IP，因為它們不是攻擊者的資產，而是**防禦方自己系統的回應**。這是本課程[證據與方法](../shared/04-evidence-and-methods.html)談 IOC 壽命時值得固定引用的一組對照：**攻擊者可以換掉自己的東西，換不掉你的錯誤碼**。

## 8. 微軟的偵測、處置與防線缺口

### 8.1 原文列出的處置（依原文分組）

**立即圍堵：**封鎖 `199.19.77[.]84/32`；撤銷 Entra 工作階段、Azure DevOps PAT 與 SSH 金鑰；移除受影響應用程式上**所有** client secrets、certificates、federated credentials（**包含攻擊者新增的**），必要時停用服務主體；輪替受影響應用程式可讀取的**任何** Key Vault 內的全部內容，以及在被存取文件中找到的任何憑證；MSP 應檢視 Partner Center 存取、GDAP 關係與客戶租戶。

**強化：**secrets 不進原始碼、設定檔與公開儲存庫；啟用 GitHub secret scanning（含 public monitoring）與 push protection；OAuth 應用程式從 secret 認證**遷移到 managed identities**；外洩憑證立即輪替，且**即使內容已被移除也視為已遭入侵**；以 app management policies 限制應用程式密碼建立並設定 secret 最長壽命；服務主體與 RBAC 最小權限；啟用相關 Defender for Cloud 方案；保護備份與復原資源；盤點應用程式、使用 Defender for Cloud Apps Cloud Discovery、套用 Conditional Access 與 workload identity risk protection、限制應用程式註冊權限。

**欺敵：**honeypots、decoys（Microsoft Sentinel Deception）、tarpits、fake wins。原文陳述這些在微軟的測試中**減少了到達真實資產的攻擊流量**（無數字）。

### 8.2 哪裡失效或未揭露（本教材分析）

| 缺口 | 說明 |
|---|---|
| **初始入侵途徑未說明** | 多租戶應用程式憑證「在來源端被入侵」，但**怎麼被入侵的，原文不說**。這是整條供應鏈的起點，缺了它，下游所有處置都是症狀處理 |
| **GitHub 查詢資料的來源未說明** | 原文說觀測到「large volumes of GitHub queries」，但微軟不是 GitHub 查詢日誌的自然持有者（GitHub 屬微軟集團，但原文未交代資料從哪來）。這條觀測的**可驗證性最低** |
| **成效分母全缺** | 受害租戶數「multiple」、應用程式數「dozens」，無清單、無產業、無地理分布、無資料外傳量 |
| **「五分鐘」是孤例** | 只有一案，無法判斷是最快、中位數還是極端值 |
| **AI 資源濫用結果未知** | 原文只說「might have attempted to abuse」，被竊的 AI 資源實際被用來做什麼，完全空白 |
| **欺敵成效無數字** | 「reduced attack traffic reaching real assets」沒有基準、沒有百分比、沒有測試設計描述 |
| **無 MITRE 對應** | 使跨報告比對成本升高，也讓「哪些技術是新的」無法機械化判斷 |
| **封鎖建議與自身結論衝突** | 原文一方面建議封鎖 `/32`，一方面承認攻擊者 regularly 換 IP。這不是錯誤，但課堂上要把這個張力講出來：**處置建議的壽命與偵測邏輯的壽命是兩件事** |

### 8.3 偵測假說（本教材分析，未經實測，請勿直接部署）

以下三條是本教材依原文描述推出的**假說**。每一條都附上所需遙測與**合法反例**，必須在自家環境量測基準分布後才能調成告警。原文沒有提供任何誤報率資料。

**假說 A：帶語意修正的控制平面重試**
- 邏輯：同一身分、同一端點，HTTP 400 之後在 **15 到 180 秒**內出現**參數已變更**（特別是 api-version 變更）的同一操作，且回 HTTP 200。
- 所需遙測：Azure Activity／`CloudAuditEvents` 的控制平面日誌，需保留請求的 api-version 參數。
- **合法反例**：CI／CD 管線在 SDK 或 Terraform provider 升級後踩到版本不符並自動重試；工程師照錯誤訊息手動修正；藍綠部署期間的版本混用。這些在成熟的雲端環境裡**不罕見**，因此此假說在高自動化環境可能大量誤報。
- 可能的收斂條件：限定在**非 CI／CD 身分**（排除已知管線的服務主體），且**同一身分在短窗內對三個以上不同資源型別**做過這種修正。

**假說 B：單一身分短窗跨端點取 token**
- 邏輯：同一應用程式在短時間內跨 **ARM、Key Vault、Storage、Graph** 索取 token。原文自己建議了這一條。
- 所需遙測：Entra 服務主體登入日誌與 token 索取記錄。
- **合法反例**：備份工具、CSPM 掃描器、資料治理工具與 SIEM 連接器天生就會跨這四個端點。**這類身分必須先建立白名單**，否則此規則的誤報會集中在你最重要的維運工具上。

**假說 C：對 AI model deployment 的列舉**
- 邏輯：對 AI 模型部署與 Foundry Tools 設定的列舉操作，在多數組織是**罕見事件**。
- 所需遙測：Azure Activity 的 AI 服務相關資源操作。
- **合法反例**：MLOps 管線、成本盤點工具、新進工程師探索環境。
- 判讀：這條的**訊噪比可能最好**，因為它的合法使用者集合小且可列舉。但前提是你的組織**還沒有**大量 AI 工作負載，一旦 AI 部署成為常態維運，這條會迅速失效。

原文具名的五段 advanced hunting 查詢（僅列名稱與目標資料表，供自行取用）：

| 編號 | 目的 | 目標資料表 |
|---|---|---|
| 1 | 找出來自可疑 IP 的成功與失敗應用程式登入 | `EntraIdSpnSignInEvents` |
| 2 | 找出來自兩個 IP 的 Microsoft Graph API 請求，含搜尋與回應狀態 | `GraphAPIAuditEvents` |
| 3 | 取得可疑 IP 的 Microsoft 365 與 Azure 雲端活動細節 | `CloudAppEvents` |
| 4 | 識別可疑的控制平面操作 | `CloudAuditEvents` |
| 5 | 識別可能的 Storage Account 外傳 | `CloudStorageAggregatedEvents` |

原文並註明：這些查詢是針對 **10-28 的 Entra ID 服務主體登入活動**。也就是說它們是**事件專用**的，不是通用的 agentic 偵測。

## 9. 第三方驗證與外部來源

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| **微軟原文（本篇一手來源）** | [microsoft.com/.../2026/11/05/...](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/) | 2026-11-05 | **一手**。本教材全文核對此篇 |
| **Todyl** | 原文以超連結指向，本教材**未取回原文** | 未知 | **原文稱 Todyl 報告了涉及相同 IP 位址的類似活動**。這是全篇唯一可能構成**獨立佐證**的一條，但本次執行未能核對，因此**只能記為「原文聲稱存在獨立佐證」，不能記為已驗證** |
| 微軟 Storm-0940／ARTEX 供應鏈文（同機構前作） | [microsoft.com/.../2026/10/21/...](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) | 2026-10-21 | **同機構，非獨立**。本模組已有教材 |
| 微軟 ARTEX 金融業文（同機構同期） | [microsoft.com/.../2026/11/06/...](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/) | 2026-11-06 | **同機構，非獨立**。本週同批教材 |
| VulnCheck（關於同一 IP 的公開討論） | 本次執行僅見於搜尋結果摘要，**未取回原文** | 2026-11 | **未驗證**。搜尋摘要稱 VulnCheck 將相關活動連結到 `199.19.77[.]84`，但其框定（指向微軟自家的 agentic secret hunter）與微軟的框定**可能不同**。**不可當作佐證使用**，見第 12 節 |

**單一來源判定：本篇在本教材的核對範圍內，是單一來源情報。**原文自己引用的 Todyl 可能提供獨立佐證，但本次執行無法核對。請在教材與任何引用中維持這個狀態標記。

**本次執行的網路限制（必須向學員交代）：**本次執行的環境只有部分網域可連。`www.ncsc.gov.uk` 與 `openai.com` 均 DNS 解析失敗，因此英國 NCSC 2026-11-03 的 AI 威脅評估與 OpenAI 的 2026-06 期濫用處置報告**本週無法收錄**，不是因為不符收錄標準。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **agentic 行為指紋優於基礎設施指紋。**28／60／80 秒的語意修正重試，是攻擊者**改不掉**的東西；IP 與 user agent 是攻擊者**隨手就換**的東西。偵測工程的投資應該往前者傾斜。這一條是本篇對 SOC 最直接的可操作結論。
2. **「快」不等於「強」。**本篇有精確的秒級數字，卻**完全無法支持任何 uplift 主張**。要讓學員練到看到時間數字就自動問：**對照組在哪裡**。
3. **AI 推論金鑰是一個獨立的贓物類別。**從 GTG-50020、GTG-50021 到 LLMjacking 到本篇，四份材料指向同一個市場。AI 治理的資產盤點必須把「推論存取權」列為一級資產。
4. **未歸因的情報仍然有用，但要標清楚。**同一機構對同一框架在兩週內給出兩種歸因狀態，是教「歸因是證據門檻問題，不是能力問題」的最好案例。
5. **處置建議與偵測邏輯的壽命不同。**封 `/32` 是為了今天，看 AADSTS 錯誤碼是為了明年。兩者都要做，但不要混為一談。

### 10.2 課堂討論題

1. 原文一邊建議封鎖 `199.19.77[.]84/32`，一邊承認攻擊者會換 IP。**這是自相矛盾，還是合理的分層處置？**如果你是 SOC 負責人，你會把這條封鎖規則的到期日設在幾天後？你用什麼依據決定這個日期？
2. 本篇**完全沒有提到任何模型或供應商**。對 Anthropic、OpenAI 這類模型供應商來說，這是**好消息**（我們沒被點名）還是**壞消息**（我們已經看不到攻擊鏈了）？請分別從公關、法遵與防禦工程三個角度論證。
3. 假說 A（帶語意修正的控制平面重試）在一個高度自動化的 DevOps 環境裡，可能會**大量誤報在最重要的 CI／CD 身分上**。這是否意味著「成熟的雲端環境反而更難偵測 agentic 攻擊」？如果是，這對「自動化是好事」的通說有什麼影響？
4. 原文說欺敵措施在微軟測試中減少了到達真實資產的攻擊流量，但**沒給任何數字**。在什麼條件下你願意採信一個沒有數字的廠商測試結論？如果這個結論是來自學術論文而不是廠商，你的門檻會不同嗎？為什麼？
5. 「五分鐘從 GitHub 到 Key Vault」這個數字，在資安媒體上幾乎一定會成為標題。**請為這個數字寫一段 50 字的、不誤導的改寫**，要同時保留衝擊力與證據邊界。
6. 如果 AI 代理的自我修正延遲是可偵測的，攻擊者的合理反制是什麼？**刻意加入隨機延遲**，使其看起來像人類？如果攻擊者這麼做，他們放棄的是什麼？這場攻防的均衡點在哪裡？

### 10.3 桌面演練建議

**演練主題：為「代理式自我修正」設計一條偵測規則，並自己把它打掉。**

不涉及任何攻擊操作，全程在紙上或試算表進行。

- **第一階段（30 分鐘，分組）：**發給各組一份**合成的**控制平面日誌片段（講師自製，欄位為時間戳、身分、操作、api-version、HTTP 狀態碼），其中混入三種序列：（一）本篇描述的 400 → 修正 → 200；（二）CI／CD 升級造成的同形序列；（三）工程師手動除錯造成的同形序列。要求各組寫出一條能抓到（一）而漏掉（二）（三）的規則。
- **第二階段（20 分鐘，交換）：**各組交換規則，扮演攻擊者，**寫出三種繞過方式**。預期會出現：加入隨機延遲、把修正拆到不同身分、先在自己的租戶試出正確 api-version 再用。
- **第三階段（20 分鐘，全班）：**彙整所有繞過方式，討論一個問題：**當偵測規則依賴的是攻擊者的「效率」，而攻擊者願意犧牲效率來規避時，這條規則還值得寫嗎？**引導學員得到一個分層結論：這類規則的價值在於**提高成本**與**縮窄行為空間**，不在於絕對阻擋。
- **第四階段（10 分鐘）：**每組交出一張紙：這條規則所需的遙測，我們組織現在有沒有？如果沒有，要誰、花多久、多少錢才能有？

**講師注意事項：**不要讓學員去查任何 IOC，也不要連線 `199.19.77[.]84` 等位址。本演練的日誌全部由講師合成。

### 10.4 對台灣的意涵

1. **公開儲存庫外洩是台灣的高風險面。**本篇的入口是「組織名稱 + secret 關鍵字」的組合查詢。台灣許多中小型軟體供應商與系統整合商，對 GitHub secret scanning 與 push protection 的部署率未知且可能偏低。**本教材無法取得台灣的部署率數據**，但這是一個可以立刻自查、成本極低的項目：啟用 push protection 與 public monitoring。
2. **多租戶應用程式的供應鏈路徑，對台灣的 MSP 生態直接相關。**原文特別點出 MSP 要檢視 Partner Center 存取與 **GDAP 關係**。台灣中小企業大量依賴系統整合商代管 Microsoft 365 與 Azure，一個 MSP 的憑證外洩等於它所有客戶的租戶暴露。這與本模組[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)的 ConnectWise 路徑是同一結構。
3. **AI 推論金鑰的資產盤點尚未進入多數台灣組織的視野。**本課程對照[台灣公部門 AI 導入與資安驗收](moda-2026-01-public-sector-ai-playbook.html)：該手冊處理的是「導入 AI 時的資安要求」，本篇揭露的是「**AI 存取權本身被偷**」。這兩者的落差，是台灣公部門 AI 治理文件可以補的一塊。建議的具體動作：在資訊資產清冊中把「AI 服務 API 金鑰」列為獨立項目，指定保管人與輪替週期。
4. **速度型失效對台灣的影響被人力結構放大。**原文的處置建議預設組織有能力在數十分鐘內撤銷工作階段、輪替金鑰並盤點受影響 Key Vault。台灣多數組織的資安人力配置（本教材無確切統計，但以常見的一到三人團隊規模推估）在非上班時間難以達到這個反應速度。**因此台灣的重點應該放在事前的結構性措施**（managed identities 取代 secret、最小權限、secret 最長壽命政策），而不是事後的反應速度競賽。這一條是本教材分析，不是原文陳述。

## 11. 關鍵原文引文

1. > 「Microsoft Threat Intelligence has observed threat actors using an agentic AI offensive framework to search public GitHub repositories for exposed secrets, including credentials, application credentials, and AI inference API keys.」
   > **譯**：微軟威脅情報團隊已觀測到威脅行為者使用一套代理式 AI 攻擊框架，搜尋公開的 GitHub 儲存庫中外洩的 secrets，包含憑證、應用程式憑證，以及 AI 推論 API 金鑰。
   > （出處：開篇第一段）

2. > 「In one observed case, an AI agent progressed from searching for the client secrets in GitHub to exfiltrating data from Azure Key Vault in five minutes.」
   > **譯**：在一個觀測到的案例中，一個 AI 代理從在 GitHub 搜尋 client secrets，到從 Azure Key Vault 外傳資料，歷時五分鐘。
   > （出處：From exposed secrets to cloud compromise 段）

3. > 「Searching open code repositories for exposed credentials, secrets, keys, and other authentication material is a well-documented technique」
   > **譯**：在開放的程式碼儲存庫中搜尋外洩的憑證、secrets、金鑰與其他認證素材，是一項有充分記載的技術。
   > （出處：第二段。**這句是全篇最重要的自我限縮：手法不新**）

4. > 「As early as October 28, 2026, Microsoft began observing successful service principal sign-ins」
   > **譯**：最早在 2026 年 10 月 28 日，微軟開始觀測到成功的服務主體登入。
   > （出處：Credential abuse via Entra ID 段）

5. > 「Approximately 28 seconds after the first failed response, a batch rerun began」
   > **譯**：在第一次失敗回應之後約 28 秒，一次批次重跑開始。
   > （出處：Cloud API adjustments indicative of adaptive behavior 段）

6. > 「Sign-in errors AADSTS7000215 (invalid secret) or AADSTS7000222 (expired secret) indicate someone holds a credential for your app」
   > **譯**：登入錯誤 AADSTS7000215（無效的 secret）或 AADSTS7000222（過期的 secret），表示有人持有你的應用程式的憑證。
   > （出處：Mitigating application credential abuse activity 段）

7. > 「Look for behavior as well as the IP: one address authenticating to three or more service principals」
   > **譯**：除了 IP 之外也要看行為：一個位址對三個或更多服務主體進行驗證。
   > （出處：Mitigating application credential abuse activity 段）

8. > 「The latter IP address is a Tor exit node」
   > **譯**：後者這個 IP 位址是一個 Tor 出口節點。
   > （出處：IOC 說明。**這句決定了該指標不可直接封鎖**）

## 12. 未能驗證之處與研究限制

### 12.1 本教材自身的執行限制（必須最先交代）

| 限制 | 影響 |
|---|---|
| **未取得 Figure 1 的圖內文字** | WebFetch 的 markdown 轉換只保留圖說與 alt text，未保留圖片內容。原文唯一的攻擊鏈全貌圖**無法逐項判讀**，第 6 節已明確標示。第 3.2 節的攻擊鏈表是依**正文**重建，不等同原圖，可能遺漏圖中獨有的階段或標籤 |
| **未取得 Anthropic 報告 PDF** | `Anthropic-Detecting-and-countering-091026.pdf` 不在本次執行的版控範圍內，因此第 4 節所有 ［Anthropic］ 內容均**經本課程模組 01 與 07 既有教材轉引**，屬二手引用。頁碼沿用既有教材標註，**本教材未直接核對 PDF 原文** |
| **網路僅能連通部分網域** | 本次執行 `www.microsoft.com` 與 `www.anthropic.com` 可連，`openai.com`、`www.ncsc.gov.uk` DNS 解析失敗。因此第 9 節的 Todyl 與 VulnCheck **均未取回原文**，僅達搜尋結果摘要層級 |
| **未核對 Todyl 原文** | 這是全篇唯一可能的獨立佐證來源。本教材只能記載「原文聲稱 Todyl 報告了相同 IP」，**不能記為已驗證** |
| **VulnCheck 的框定可能與微軟不同** | 搜尋結果摘要顯示 VulnCheck 的一篇文章將 `199.19.77[.]84` 與**微軟自家的 agentic secret hunter**（即微軟自己的掃描行為）相連，框定與微軟的「威脅行為者」框定**可能相反**。本教材**未取回該文**，無法判斷這是同一組活動的兩種解讀，還是兩組不同活動。**在未核對前，不可用作佐證，也不可用作反駁**。這一條建議列為下次執行的優先複核項目 |

### 12.2 原文本身的限制

| 限制 | 說明 |
|---|---|
| **無行為者歸因** | 原文明說 ARTEX 相關網路指標為 unattributed。因此本篇無法回答「誰在做」 |
| **未指名任何模型** | 全篇對模型層完全沉默，連 10-21 那篇的「can use any AI model」都沒有 |
| **初始入侵途徑未說明** | 多租戶應用程式憑證在來源端被入侵，手法完全空白 |
| **GitHub 查詢資料來源未說明** | 「large volumes of GitHub queries」的遙測從何而來，原文未交代 |
| **分母全缺** | 受害租戶、應用程式、產業、地理分布、資料外傳量，一概未給。「dozens」與「multiple」無法驗證 |
| **「五分鐘」是孤例** | 單一案例，無法判斷代表性 |
| **AI 資源濫用結果未知** | 原文只用 might have attempted，實際結果空白 |
| **欺敵成效無數字** | 無基準、無百分比、無測試設計 |
| **無 MITRE ATT&CK 對應** | 第 5 節的全部技術 ID 均為**本教材判讀**，不是原文陳述 |
| **無誤報率資料** | 原文未提供任何偵測的誤報率或基準分布，因此第 8.3 節的三條規則只能是假說 |
| **時序資料僅三組** | 28／60／80 秒只有三個樣本點，不足以建立分布。不可據此宣稱「agentic 重試延遲為 30 到 80 秒」 |

### 12.3 本教材明確標示為「分析推論」而非來源陳述的部分

依本模組的主張狀態規則，以下內容為本教材作者的推論，原文沒有明說，學員應視為可被挑戰的假設：

- 第 3.3 節關於「28 到 80 秒落在人類與腳本之間的縫隙」的判讀。**原文沒有提供人類基準或腳本基準的對照資料**，這個「縫隙」是本教材依一般工程常識推論的，不是量測結果。
- 第 3.1 節關於「AI 供應商關鍵字意味著金鑰被當成獨立贓物類別」的推論。
- 第 4.5 節關於「平台廠商視角中模型身分已非必要敘事元素」的判斷。這是從兩篇文章的差異推出的，樣本極小。
- 第 5.1 節關於「ATT&CK 無法表達代理式修正與階段壓縮」的框架批評。
- 第 6 節關於「偵測能力集中在入口與憑證兩端、中段較薄的原因是與正常維運區分度最低」的解釋。
- 第 8.3 節的三條偵測假說及其收斂條件。**全部未經實測**，不宣稱低誤報、不宣稱可直接部署。
- 第 10.4 節第 1、3、4 條關於台灣的推估。台灣的 secret scanning 部署率、資安人力配置規模，本教材**無確切統計**。
