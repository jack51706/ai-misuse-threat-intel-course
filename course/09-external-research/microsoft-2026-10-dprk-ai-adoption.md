# 微軟威脅情報團隊《Tracking AI adoption in North Korean threat actor tradecraft》（2026-10）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[Tracking AI adoption in North Korean threat actor tradecraft](https://www.microsoft.com/en-us/security/blog/2026/10/29/tracking-ai-adoption-in-north-korean-threat-actor-tradecraft/) ｜ 整理日期：2026-11-02
>
> 證據邊界：本篇核對微軟官方該篇原文全文（含四階段採用量表、四類 AI 用途清單、緩解指引與 Microsoft Defender 偵測表）。本教材**未取得**：原文所引「industry reporting」的任何來源、各 Sleet 行為者的歷史報告原文、ARTEX 專案本身的資料、受害者端鑑識資料，以及原文提到的 Defender 威脅分析報告（需授權才能讀）。原文**沒有 IOC 表、沒有 MITRE ATT&CK 對應表、沒有 hunting 查詢**（見第 7 節）。第 4 節的對照、第 5 節的框架判讀、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。全程未對任何指標連線、解析或查詢。

## 1. 一頁速覽

- **這份研究在課程裡要教什麼：**它**正面填補本課程主體報告的一個已記載空白**。本課程已逐字比對確認，Anthropic 2026-09 報告全文出現 **0 次 North Korea 與 0 次 DPRK**（見[Anthropic 2025-08 報告教材](anthropic-2025-08-threat-intel-report.html)第 12 節的字串比對）。同一個時期，微軟卻評估北韓行為者的 AI 採用程度為**高（high）**。這不是兩家觀察矛盾，是**單一平台遙測的選材偏差**最乾淨的教學素材。
- 2026-10-29 發布，作者掛 Microsoft Threat Intelligence，標示 14 分鐘閱讀，分類為 Research。體裁是**行為者群組的橫向採用度評估**，不是單一事件通報。
- **核心評估（原文用詞 assesses）：**北韓行為者整體 AI 採用程度為 **high**；其中 **Jade Sleet、Coral Sleet、Jasper Sleet** 已把 AI 嵌入**全部**作業流程（operationalized 階段）。
- **最重要的一句反 uplift 判讀：**原文明說「AI adoption by North Korean threat actors therefore largely **supports existing goals and targeting priorities rather than representing a shift in actor motivations**」，並評估 AI 賦能的行動**仍由人類指揮、尚未全自主**（have not become fully autonomous）。這與本課程主體報告的「自主性擴散」敘事**方向不同**，必須分開教。
- **四個具體加速事例（原文逐一列舉）：**Jade Sleet 一週內用**三家**前置公司發動求職主題行動；Onyx Sleet **數分鐘內**產出數十個客製誘餌（2026 年 8 至 9 月共逾 **100 個 PDF** 誘餌檔）；Coral Sleet 快速建成**植入私有原始碼儲存庫**的新能力；Diamond Sleet 用 AI 強化目標鎖定與人物誌。
- **與上週教材直接接榫：**原文指出自 **2026 年 10 月下旬**起，**Onyx Sleet 與 Pearl Sleet** 開始在行動中使用開源代理式滲透測試框架 **ARTEX**。這是[ARTEX 與供應鏈入侵教材](microsoft-2026-10-storm-0940-artex.html)所述框架的**第二群使用者**，且是不同國別的行為者，證實該框架正在跨行為者擴散。
- **對台灣最直接的一段：**Diamond Sleet 自 **2026 年 8 月**起**重返石油天然氣產業**（2023 年以來首次），並擴大對**通訊與網路政策**相關組織的鎖定，手法是**假造通訊科技公司**（含配套網站與人物誌）以商業合作為名接觸電信業者。
- **限制：**單一廠商遙測；四階段量表**未附評分規則或證據門檻**；多處關鍵判斷用 highly likely、suspected、possible 等措辭而**未附信心等級定義**；全篇**沒有一個 IOC、沒有一條 ATT&CK 編號**；AI 平台**一律不指名**（只出現 Cursor 這一個開發工具名）。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | Microsoft Threat Intelligence（團隊掛名，無個別作者） |
| 發布日期 | **2026-10-29** |
| 文件形式 | 微軟資安部落格 Research 分類長文，標示 14 min read，含 In this article 目錄、一張行為者分階段對應圖、緩解指引與 Defender 偵測表 |
| 資料型態 | **微軟平台側遙測**（Defender、Entra、Defender for Office 365 的告警與偵測），加上對檔案中繼資料的鑑識（PDF 誘餌建立時間），以及對「industry reporting」的引述 |
| 涵蓋期間 | 無統一宣告。可從個案回推：Jade Sleet 求職主題行動 **2026-06-08 至 06-12**；Onyx Sleet 誘餌檔建立於 **2026-08 至 09**；Coral Sleet 儲存庫植入自 **2026-04** 起；Diamond Sleet 轉向自 **2026-08** 起；ARTEX 使用自 **2026-10 下旬**起 |
| 涉及 AI 模型 | **未指名任何模型或供應商**。全篇唯一指名的 AI 工具是開發平台 **Cursor**，以及開源框架 **ARTEX** |
| 行為者 | Jade Sleet、Coral Sleet、Jasper Sleet、Diamond Sleet、Onyx Sleet、Pearl Sleet、Sapphire Sleet、Emerald Sleet（八個，全部冠 Sleet，即微軟對北韓的命名體系） |
| 章節結構 | Stages of AI adoption ／ AI use across North Korean threat operations（四類：targeting and reconnaissance、social engineering and identity deception、software and tooling development、operational scaling and analysis）／ Mitigation and protection guidance ／ Microsoft Defender detections ／ Threat intelligence reports ／ Learn more |

**體裁判讀（本教材分析）：**這是一篇**橫向能力評估**，不是事件通報。它的證據結構因此與[Storm-0940／ARTEX 教材](microsoft-2026-10-storm-0940-artex.html)那種事件型長文完全不同：那一篇給得出 151,000 次失敗登入這種直接計數，這一篇給的幾乎全是**評估語句**。課堂上先建立這張表再談內容：

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| 「over 100 PDF lure files」與「created dozens of files at a time ... within minutes」 | **檔案中繼資料鑑識**（建立時間戳） | **本篇最高**。有明確數量、明確時間窗、可重現的鑑識方法。但「highly likely to be the output of an AI platform」仍是推論，不是直接證據 |
| Jade Sleet 一週三家前置公司（2026-06-08 至 06-12） | 微軟遙測＋基礎設施關聯 | 高。時間窗與數量明確 |
| 四階段採用量表（operationalized／accelerating／expanding／emerging） | **評估框架** | **中**。框架本身清楚，但**未公布評分規則、證據門檻或各階段需滿足的條件**，外部無法複核某個行為者為何被放在某一階 |
| 「Sapphire Sleet ... likely incorporated AI during the August 2026 Rust software compromise」 | likely（可能） | 中低。原文給的支持證據是「malware 比以往進步」，這是**能力躍升推論**，不是 AI 使用的直接證據 |
| Emerald Sleet 的合成語音與影像 | **possible**（可能存在） | **低**。原文自承「have not been able to determine the full operational impact」 |
| 「Based on industry reporting」的偵察擴張 | 引述未指名的第三方 | **低**。未指名來源、未給日期 |
| 整體採用度為 high | 彙總評估 | 低到中。無分母、無計數方法、無與其他國別的對照基準 |

**最容易犯的引用錯誤（本教材分析）：**把四階段量表當成**量化指標**引用。它是**定性分級**，原文沒有給任何一階的門檻。寫情資報告時若寫成「微軟評估北韓 AI 採用度為 4 階中的第 4 階」，會讓讀者以為背後有計分，這是過度精確化。正確寫法是「微軟定性評估三個行為者已將 AI 嵌入全部作業流程，未公布分級規則」。

## 3. 主要發現與案例逐一摘要

### 3.1 四階段採用量表

原文把「high-impact 北韓行為者」分成四階，由淺到深：

| 階段 | 原文定義 | 原文列名的行為者 |
|---|---|---|
| **Operationalized**（已作業化） | 「embedded AI into routine operational workflows, using it as an established part of their existing processes」 | **Jade Sleet、Coral Sleet、Jasper Sleet** |
| **Accelerating**（加速中） | 「demonstrate rapid adoption of AI across multiple operational functions」 | **Diamond Sleet、Onyx Sleet、Pearl Sleet、Sapphire Sleet** |
| **Expanding**（擴張中） | 「expanding their use of AI across selected operational activities, but adoption is not yet embedded across broader workflows」 | **Emerald Sleet** |
| **Emerging**（萌芽） | 「limited or experimental use of AI」 | **無**。原文明說目前沒有任何北韓行為者被評在此階 |

**本教材分析，這張表最值得上課講的是最後一列：**「萌芽階段無人」等於說**整個北韓行為者群已經沒有 AI 的新手**。這比「採用度 high」這個彙總詞更有資訊量，也更適合當成防禦規劃的前提：不要再假設任何一個北韓群組「還沒開始用 AI」。

```mermaid
flowchart LR
    E["Emerging 萌芽<br/>（無行為者）"] --> X["Expanding 擴張<br/>Emerald Sleet"]
    X --> A["Accelerating 加速<br/>Diamond / Onyx<br/>Pearl / Sapphire Sleet"]
    A --> O["Operationalized 已作業化<br/>Jade / Coral / Jasper Sleet"]
    style E stroke-dasharray: 5 5
    style O fill:#cde,stroke:#333
```

### 3.2 四類 AI 用途（原文的主結構）

**（一）目標鎖定與偵察。**原文列出四項，並註明依據是「industry reporting and changes in targeting activity in 2026」：

- 研究目標組織與員工，據以產出「highly bespoke and convincing」的誘餌、目標專屬基礎設施與求職申請。
- 研究錢包、交易所、去中心化金融（DeFi）與區塊鏈工作流，**加速取得發動行動所需的領域知識**。
- 探索漏洞、API、安全產品與雲端服務，原文稱已導致「a demonstrated change in the speed and sophistication」。
- 研究軟體開發職缺、職務要求與科技組織，用於求職、履歷與人物誌對齊。

**旗艦事例（Jade Sleet，2026-06-08 至 06-12）：**對資安、AI、區塊鏈與人才招募公司的個人發動求職主題鎖定，冒充一家**假造的「AI 驅動區塊鏈情報公司」**的招募人員，以軟體工程師職缺邀約接觸並安排面試。同一週內另以**兩家**前置公司做同類鎖定。原文的判讀是：這個**節奏與廣度**本身就證明 AI 在加速作業流程。

**（二）社交工程與身分欺騙。**原文列出八項用途，其中最值得逐條看的是這幾項：產出客製釣魚、招募與投資誘餌；**翻譯內容並調整語氣**以支援外語冒充；撰寫履歷、自傳與擬真面試答覆；**支援程式測驗與在職任務**；**維持多個工作者人物誌**；**修改頭像、影像、語音與背景**。

**旗艦事例（Onyx Sleet）：**逾 **100 個** PDF 誘餌檔，建立於 2026 年 8 至 9 月，帶目標專屬細節；中繼資料顯示行為者**數分鐘內一次產出數十個檔案**，原文判為「highly likely to be the output of an AI platform」。原文同時指出這對防禦方的意義：**誘餌可被快速再生或修改，使處置與偵測更困難**。

**（三）軟體與工具開發。**原文點名 AI 輔助開發平台**如 Cursor**，使 Jade Sleet、Coral Sleet、Pearl Sleet、Sapphire Sleet 得以產生、轉換、除錯與重構程式碼，協助腳本、指令、持久化機制與混淆，並**跨語言與環境重新實作功能**。原文補上一句關鍵的防禦含意：AI 賦能的開發週期讓行為者能**針對防禦措施快速重新換裝（retooling）**，從而規避偵測與封鎖。

兩個事例：Sapphire Sleet 在 **2026-08 的 Rust 軟體供應鏈入侵**中「likely」用了 AI，證據是其惡意程式相較以往有顯著進步（post-exploitation 階段使用**動態 .NET 編譯**，推測用於防禦規避）；Coral Sleet 自 **2026-04** 起作業化了**植入（trojanize）私有 GitHub 儲存庫**的流程並併入既有惡意程式鏈，原文判其廣度、規模與實作速度「highly likely」由 AI 開發平台打造。

**（四）作業規模化與分析。**Jasper Sleet 用 AI 工具**維持多個假冒工作者人物誌之間的一致溝通與表現**；此外有自動化重複任務、**彙整從受害組織蒐集到的資訊**、加速入侵後決策的證據，但原文強調**人類操作者仍主導意圖與目標**。最後是 ARTEX：自 2026-10 下旬起，Onyx Sleet 與 Pearl Sleet 在行動中使用之。

### 3.3 不變的部分

原文花了整整一段強調**沒有改變的事**，這段在課堂上的價值不低於前面四類：北韓的戰術手法**仍奠基於社交工程、惡意程式投遞與濫用合法工具**；目標仍是加密貨幣與金融組織、資訊科技公司與軟體供應鏈、政府機關與教育相關組織；動機仍是**為政權創匯、蒐集戰略情報，以及部分情況下的破壞性目標**。

## 4. 與 Anthropic 2026-09 報告的對照

### 4.1 最重要的一條：一個已記載的空白被填補

本課程[Anthropic 2025-08 報告教材](anthropic-2025-08-threat-intel-report.html)已逐字比對並記載：Anthropic **2025-08** 報告有**整整一章**談北韓 IT 工作者（原文 p.11 至 p.14），而 **2026-09** 報告（本課程主體）全文出現 **0 次 North Korea 與 0 次 DPRK**，該教材第 12 節把這列為「消失的題目」，並在對照表中標記「無對應教材」。

微軟這篇把這個空白補上了，而且補的方向正好相反：**同一個時期，北韓的 AI 採用程度被微軟評為 high，且無人停留在萌芽階段**。

**兩家並讀的結論（本教材分析）：**Anthropic 報告裡北韓的缺席，**不能**讀成北韓在 2025-12 至 2026-08 期間減少了 AI 濫用。它最可能的解釋有三個，且本課程無法從現有來源分辨是哪一個：

1. **平台選擇**：北韓行為者轉向其他供應商或自架模型，Claude 上的流量下降。
2. **防線奏效**：Anthropic 的事前封鎖使其未形成可寫成案例的事件（2025-08 報告已有「4 個帳號中 2 個在下任何 prompt 前即被封」的先例）。
3. **選材與揭露決定**：事件存在但未入選該期報告。

這三條路徑對防禦方的意義完全不同，這正是[證據與方法](../shared/04-evidence-and-methods.html)所談「未記載不等於未發生」的實例。本教材將此標為**未知**，不為任一解釋背書。

### 4.2 ARTEX：跨行為者擴散的獨立佐證

[ARTEX 與供應鏈入侵教材](microsoft-2026-10-storm-0940-artex.html)記載中國關聯的 Storm-0940 使用 ARTEX，並記下原文「Microsoft Threat Intelligence has identified threat actors across multiple geographic regions leveraging the ARTEX framework」這句未拆分的彙總語。本篇把其中兩個名字補上了：**Onyx Sleet 與 Pearl Sleet（北韓）**，時點為 2026-10 下旬。

**本教材分析：**這兩篇合起來，使「模型無關的編排層跨國別擴散」從彙總語句升級為**有具名行為者的觀察**。但要注意兩篇**同屬微軟**，不構成來源獨立性；ARTEX 相關主張的獨立佐證仍然缺位（見第 9 節）。它同時加強前一篇所提的結構性情報缺口：ARTEX 可指向任何推論端點，因此 Anthropic 這類模型供應商的遙測**本就不保證看得到**這些行動。

### 4.3 「AI 作為勞動力」的跨平台重疊

本課程貫穿主線之一是「AI 作為勞動力」（見[跨案例分析](../shared/01-cross-cutting-analysis.html)）。Jasper Sleet 用 AI **維持多個假冒工作者人物誌的一致性**，與 Anthropic 2025-08 報告中北韓 IT 工作者「technical competence is simulated rather than possessed」的結構**完全同型**：AI 補上的不是技術天花板，是**維持偽裝所需的日常勞動**。

**相異之處（必須分開教）：**Anthropic 2025-08 的論點是北韓的產能瓶頸（培訓量）被 AI 拆掉（「Claude and other models have effectively removed this constraint」）；微軟本篇的論點是 AI **支持既有目標而非改變動機**，且**仍非自主**。兩者不衝突，但強調的軸不同：一邊談**產能解放**，一邊談**動機不變**。

### 4.4 與模組 01 各案例的逐點對照

| 本篇的觀察 | 本課程對應教材 | 關係（本教材分析） |
|---|---|---|
| AI 加速既有工作流、人類仍指揮 | [網路行動趨勢與技能](../01-cyber/00-cyber-trends-and-skills.html) | **相異**。該教材整理的 2026-09 趨勢是自主性擴散到每一類行為者（L1 至 L4 全譜）；本篇明確評估北韓**尚未全自主** |
| Coral Sleet 植入私有原始碼儲存庫 | [GTG-50020：AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html) | **TTP 重疊**。兩者都把開發與供應鏈環節當成攻擊面，但 GTG-50020 的戰利品是 **AI API 金鑰**，本篇是**原始碼與惡意程式鏈** |
| 假造公司與招募人員人物誌 | [GTG-50021：假冒轉售商](../01-cyber/GTG-50021-fake-reseller.html) | **手法同型**。兩者都用假造的商業實體取信；差別是 GTG-50021 冒充的是 **AI 廠商轉售商**，本篇冒充的是招募公司與通訊科技公司 |
| 偵察與目標研究自動化 | [GTG-30004／30005／30006：OSINT 偵察](../03-surveillance/GTG-30004-30005-30006-osint-recon.html) | **趨勢一致**。兩邊都把 AI 用於目標側寫與公開來源蒐集 |
| 排程化、高頻、可快速再生的產出 | [GTG-10007：exploit foundry](../01-cyber/GTG-10007-exploit-foundry.html) | **部分一致**。GTG-10007 的「排程無人值守」自主度高於本篇；本篇的誘餌批次生成屬人類觸發的批次作業 |
| 誘餌可數分鐘內再生，壓縮 IOC 壽命 | [防線繞過與防禦總覽](../shared/03-guardrail-bypass-and-defense-overview.html) | **一致並強化**。本篇把「IOC 壽命被壓縮」從平台側推進到**內容側**（誘餌檔本身） |
| 北韓行為者本身 | **無對應教材** | 2026-09 報告 0 次提及，模組 01 至 08 無北韓案例 |

## 5. TTP 與 MITRE ATT&CK 對應

**原文沒有 ATT&CK 對應表。**下表是**本教材分析**所做的對應，供課堂討論用，不是原文陳述；每一列的「本報告作法」才是可引用的部分。

| 戰術 | 技術 ID（本教材對應） | 本報告的具體作法 | 偵測構想（本教材假說） |
|---|---|---|---|
| Reconnaissance | T1589／T1591（蒐集受害者身分與組織資訊） | 用生成式 AI 研究組織、員工、DeFi 工作流、API 與安全產品 | 平台側：帳號大量查詢同一組織的人員與技術棧。端點側無觀測點 |
| Resource Development | T1585.001／T1585.002（建立帳號與人物誌） | 假造公司、網站、社群檔案、招募人員身分 | 新註冊網域＋新社群帳號＋公司名稱在工商登記無紀錄的三聯條件 |
| Resource Development | T1588.007（取得 AI 能力） | 使用 Cursor 等 AI 開發平台與 ARTEX 框架 | 企業側：對 AI 開發平台與推論端點的出向連線盤點 |
| Initial Access | T1566.003（透過服務釣魚） | 求職與面試主題社交工程，逾 100 個客製 PDF 誘餌 | **內容雜湊會失效**（數分鐘再生）。改抓 PDF 建立時間叢聚與版面模板相似度 |
| Initial Access | T1199（可信關係） | 冒充通訊科技公司以商業合作為名接觸電信業者 | 供應商入場流程中加入實體存在驗證 |
| Persistence | T1098.004 等 | 原文未就北韓行動描述具體持久化技術 | 不適用 |
| Defense Evasion | T1027（混淆）／T1140 | AI 輔助混淆與**跨語言重新實作**以快速換裝 | 以行為而非樣本雜湊為偵測基礎 |
| Development（**框架缺口**） | **無對應** | AI 輔助產生、轉換、除錯、重構惡意程式碼 | ATT&CK 沒有涵蓋「攻擊者的開發流程」。這是本篇暴露的框架缺口 |
| Impersonation（**框架缺口**） | **無對應** | 修改頭像、影像、**語音與背景**以維持多重人物誌 | 合成媒體偵測不在 ATT&CK 範圍內 |
| Insider Threat（**框架缺口**） | **無對應** | Jasper Sleet 以假身分取得**合法遠端僱用** | ATT&CK 以入侵為模型，無法描述「被僱用」這條路徑 |

**本節的教學重點（本教材分析）：**上表有**三個缺口**，而且三個都落在本篇的核心內容上。這說明 ATT&CK 對**AI 賦能的身分型威脅**覆蓋不足：它能描述「攻擊者怎麼進來」，不能描述「攻擊者怎麼被錄取」。課堂上可用這點對照本課程[證據與方法](../shared/04-evidence-and-methods.html)關於框架適用邊界的討論。

## 6. 圖表判讀

原文**只有一張圖**，無編號，圖說為「Mapping high-impact North Korean threat actors by stages of AI adoption」。

- **類型**：行為者分階段對應圖（四欄或四列的分級排布）。
- **圖上元素**：四個階段標籤（emerging、expanding、accelerating、operationalized）與八個行為者名稱，依評估結果落入各階段。emerging 一欄為空。
- **資料分布**：3 個行為者在 operationalized、4 個在 accelerating、1 個在 expanding、0 個在 emerging。分布明顯**右偏**（偏向深度採用）。
- **核心訊息**：北韓行為者群整體已過了實驗期，重心落在加速與作業化兩階。
- **課堂用法（本教材分析）**：這張圖最適合拿來做「**圖表揭露了什麼、隱藏了什麼**」的練習。它揭露的是分布形狀；它隱藏的是**每一個落點的證據**。請學員回答：若要把某個行為者從 accelerating 移到 operationalized，需要看到什麼證據？原文沒有給答案，這正是重點。
- 原文的 Defender 偵測表另含一張三列表格（Actor-specific alerts、Reconnaissance、Initial access、Execution），非圖表，內容見第 8 節。

本教材不下載、不嵌入原文圖檔。

## 7. IOC 與技術指標

**原文沒有 IOC 表。全篇沒有任何網域、IP、雜湊、帳號或檔名指標。**

這對一篇 14 分鐘的威脅情報長文來說是個顯著的體裁特徵，值得在課堂上明講（**本教材分析**）：

| 本篇提到但未給指標的事物 | 原文給了什麼 | 缺少的後果 |
|---|---|---|
| 逾 100 個 Onyx Sleet PDF 誘餌 | 只有數量、建立月份與「數分鐘內數十個」的中繼資料特徵 | 外部無法比對自己是否收到同批誘餌 |
| Jade Sleet 的三家前置公司 | 只說「tailored domains, social media profiles」 | 無網域、無公司名，無法回查 |
| Sapphire Sleet 的 Rust 供應鏈入侵惡意程式 | 只有 Defender 偵測名稱（**Trojan:Linux/ProcmacSteal** 等四個變體名） | 無雜湊。偵測名稱只對微軟客戶可用 |
| ARTEX | 無專案位址、無樣本雜湊、無指紋 | 與上一篇同一缺口 |

**唯一可當作指標使用的是偵測名稱本身**（見第 8 節），但那是**廠商專屬命名**，不是可跨工具使用的 IOC。本教材不轉錄任何可操作的攻擊內容，亦未對上述任何事物連線查證。

## 8. 該機構的偵測、處置與防線缺口

### 8.1 做了什麼

原文提供的是**偵測與硬化指引**，不是處置（takedown）敘事。全篇**沒有封鎖帳號、沒有停權、沒有通報執法**的描述，這與模型供應商的報告體裁差異極大（**本教材分析**）。

Defender 偵測表的四列：

| 戰術 | 觀察到的活動 | 微軟覆蓋 |
|---|---|---|
| Actor-specific alerts | 已知行為者活動 | Defender for Endpoint 對七個 Sleet 行為者各有具名告警 |
| Reconnaissance | **AI 輔助的目標組織研究** | Defender for Cloud：Possible AI Tools Reconnaissance Detected、Possible Secret Reconnaissance Detected |
| Initial access | 登入活動、釣魚 | Defender XDR（含 Jasper Sleet 具名的北韓實體登入告警）、Entra ID Protection（Atypical travel／Impossible travel）、Defender for Office 365 的六類郵件告警 |
| Execution | Sapphire Sleet Rust 供應鏈入侵中的後門 | Defender Antivirus：Trojan:Linux／PowerShell／MacOS／Cargo 的 ProcmacSteal 四變體 |

硬化指引分五組：漏洞與曝險管理、社交工程與釣魚防護、**員工背景審查（vetting potential employees）**、惡意程式防護、以及產品面的 Security Dashboard for AI 與 Agent 365。

**最值得上課講的是第三組（本教材分析）：**「審查潛在員工」出現在一篇威脅情報報告裡，本身就說明這個威脅的形狀變了。原文的具體建議包括：對人力派遣公司的員工加強審查；檢查社群帳號是否與他人高度相似、電話是否被多個帳號共用；核對履歷與背景調查的姓名、地址、日期一致性；**以電話或視訊而非僅郵件聯繫推薦人**；查核同一人物誌是否受僱於多家公司；**要求多次視訊會議中確認本人出鏡**（若聲稱視訊或麥克風故障，視為紅旗）；確認有真實數位足跡（非 VOIP 電話、住址、社群帳號）。

### 8.2 哪裡失效或未揭露（本教材分析）

- **速度 vs 偵測的落差未量化**。原文說 AI 讓行為者能針對防禦措施快速換裝，但**沒有給任何一組「從封鎖到換裝」的時間數據**。相比之下 Storm-0940 那篇至少給了「不到 3 小時取得雲端特權」。
- **誘餌再生能力直接打穿內容型偵測**，原文承認「could make disruption and detection efforts more difficult」，但提出的對策仍以 ZAP 與 Safe Links 等**內容層**機制為主，未說明再生速度快於情資更新時該怎麼辦。
- **合成媒體防線空白**。原文指出 Emerald Sleet 可能使用 AI 語音與影像，並判斷多個北韓行為者「highly likely」重視合成媒體，但**偵測表裡沒有任何一列對應合成媒體**，硬化指引也只有「要求多次視訊出鏡」這類程序性建議。
- **AI 平台側的防線完全不在視野內**。本篇是端點與身分視角，對「模型供應商是否拒絕過這些請求、是否封鎖過這些帳號」一字未提。這與本課程[Claude 安全防護與繞過路徑](../shared/02-claude-safeguards-and-bypass-paths.html)形成的互補關係，正是模組 09 的核心價值。
- **評估框架不可複核**。四階段量表無評分規則，外部無法驗證或重現任一落點。

## 9. 第三方驗證與外部來源

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Microsoft Threat Intelligence（**本報告原文**） | https://www.microsoft.com/en-us/security/blog/2026/10/29/tracking-ai-adoption-in-north-korean-threat-actor-tradecraft/ | 2026-10-29 | **一手**。本教材全文核對之依據 |
| 原文所引「industry reporting」 | **未指名** | 未給 | 無法查證。原文把偵察擴張的部分依據掛在這上面 |
| 原文所引 Cursor（AI 開發平台） | 原文未附連結 | 未給 | 僅點名工具，非來源 |
| Microsoft Defender 威脅分析報告（九份行為者側寫） | 需 Defender XDR 授權 | 未給 | **本教材未取得**。無法核對其內容是否與部落格一致 |
| Microsoft Threat Intelligence《Storm-0940／ARTEX》 | https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/ | 2026-10-21 | **同一機構**。對 ARTEX 的佐證**不構成來源獨立性**。本課程教材見[此處](microsoft-2026-10-storm-0940-artex.html) |
| Anthropic《Detecting and countering misuse of AI: August 2025》 | https://www.anthropic.com/news/detecting-countering-misuse-aug-2025 | 2025-08-27 | **獨立來源**，但**不同時期**（2024-10 至 2025-08）。驗證的是「北韓長期把 AI 用於就業詐欺」這個結構，不驗證本篇任何 2026 年的事件 |

**單一來源情報判定：本篇全部具名事件均為單一來源（微軟平台側遙測），本教材未取得任何獨立查證。**具體而言：

- Jade Sleet 一週三家前置公司、Onyx Sleet 逾 100 個誘餌、Coral Sleet 儲存庫植入、Diamond Sleet 轉向石油天然氣與電信：**皆僅微軟一家陳述**。
- Onyx Sleet 與 Pearl Sleet 使用 ARTEX：僅微軟陳述，且與同機構前一篇屬**同一資料體系**。
- 「北韓長期以 AI 支援就業詐欺」這個**結構性主張**：有 Anthropic 2025-08 的獨立遙測支持，但時期不同。

本教材未能查證之處另見第 12 節。依[證據與方法](../shared/04-evidence-and-methods.html)的來源獨立性規則，本篇不得與 Storm-0940 那篇合併計為兩個獨立來源。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **「報告裡沒有」與「世界上沒有」是兩件事。**本篇與本課程主體報告的北韓空白並置，是全課程最乾淨的一組對照。學員要能說出三種可能解釋，並說明各自需要什麼證據才能分辨。
2. **定性分級不是量化指標。**四階段量表沒有評分規則，引用時必須標明。這是情資寫作的誠信問題。
3. **AI 改變的軸不只一條。**本篇的 AI 作用是「加速既有工作流、維持偽裝勞動」，不是「賦予新能力」，也不是「自主行動」。學員要能把 speed／scale／depth／autonomy 四軸分開評估，不把任何規模數字當成 uplift 證據。
4. **內容型 IOC 在生成式時代的壽命問題。**數分鐘再生數十個誘餌，意味著誘餌雜湊近乎無用。偵測必須上移到行為與中繼資料層（建立時間叢聚、模板相似度）。
5. **框架缺口是結論，不是藉口。**ATT&CK 無法描述「被僱用」這條路徑，這本身是值得寫進報告的發現。

### 10.2 課堂討論題

1. Anthropic 2026-09 報告 0 次提及北韓，微軟同期評其 AI 採用度為 high。如果你是台灣某金融機構的 CTI 分析師，你的威脅評估應該採信哪一邊？**兩邊都採信**時，你怎麼寫那一段而不自相矛盾？
2. 微軟把「要求潛在員工多次視訊出鏡」寫進威脅情報報告的硬化建議。在合成影像與語音已被同一篇點名的前提下，這條建議還有效嗎？如果無效，你會用什麼取代它？（提示：這題沒有乾淨答案，爭議點在於**驗證成本轉移到誰身上**。）
3. 原文說北韓的 AI 使用「仍由人類指揮、尚未全自主」，本課程主體報告說自主性已擴散到每一類行為者。這兩個判斷可以同時為真嗎？如果可以，差異來自觀測位置還是行為者差異？
4. 四階段量表沒有公布評分規則。作為讀者，你應該（a）照引並標注未公布、（b）拒絕引用、（c）自行補一套規則再引用？各自的風險是什麼？
5. ARTEX 讓攻擊編排層與模型層解耦。在這個前提下，「要求 AI 供應商加強濫用偵測」這個政策主張還剩多少效力？台灣的主管機關若要立規，規範對象應該是模型供應商、編排框架、還是企業的出向網路？
6. Jasper Sleet 用 AI 維持多個假冒工作者的一致表現。這是「攻擊」還是「就業詐欺」？分類決定了誰有管轄權。你會把它放進哪一類，為什麼？

### 10.3 桌面演練建議

**演練一：空白稽核（60 分鐘）。**給學員兩份報告的主題清單（本課程主體報告的七大危害領域，與本篇的八個 Sleet 行為者），要求產出一張「只出現在一邊」的主題表，並為每一個單邊主題標註三種可能解釋中最可能的一個與所需證據。**不需任何連線**。

**演練二：誘餌中繼資料分流（90 分鐘）。**講師**自行製作**一批良性 PDF（例如用腳本在數分鐘內批次產生 30 份內容略異的公司簡介），混入數份人工撰寫的 PDF，要求學員只用檔案中繼資料（建立時間、工具字串、版面模板）分辨哪些是批次產出。重點在於驗證「建立時間叢聚」這條偵測假說的誤報率。**不使用任何真實惡意樣本、不下載任何 IOC**。

**演練三：僱用流程紅隊（60 分鐘，純桌面）。**拿微軟那七條員工審查建議，分兩組：一組扮演人資，一組扮演評估者，逐條檢驗在「對手可生成履歷、可修改語音影像、可維持多重人物誌」的假設下哪幾條會失效，產出一張「失效條件表」。**不做任何真實人員查核、不蒐集任何真人資料**。

### 10.4 對台灣的意涵

- **電信與通訊政策組織是本篇的新目標。**原文明確指出 Diamond Sleet 擴大鎖定「communications and internet policy-related organizations」，並假造通訊科技公司以商業合作為名接觸電信業者。台灣的電信業者、網路治理與通訊政策相關機構與智庫應直接套用這條。
- **石油天然氣部門重返目標清單**（2023 年以來首次）。台灣相關的能源進口、儲運與工程承攬鏈應注意以商業合作為名的接觸。
- **半導體與軟體供應鏈**仍在北韓的長期目標產業內（原文列出 information technology companies and software supply chains）。對照 Coral Sleet 植入私有儲存庫的能力，台灣以受託開發與委外為主的軟體供應型態風險偏高。
- **僱用端的審查責任落在人資而非資安。**本篇的核心防線有一半不在 SOC 手上。建議以本篇第 8.1 節那七條為基礎，與人資部門共同建立遠端僱用審查程序，並明確寫下「聲稱視訊故障」這類紅旗的處理方式。
- **加密貨幣與金融科技**是北韓的首要創匯目標。台灣的虛擬資產服務業者應假設自己在目標清單上，並以本篇的求職與投資誘餌手法為假想情境。

## 11. 關鍵原文引文

1. 「Microsoft Threat Intelligence assesses the overall adoption of AI across North Korean threat actors as **high**, with threat actors such as Jade Sleet, Coral Sleet, and Jasper Sleet demonstrating an established use of AI across all operational workflows」
   微軟威脅情報評估北韓行為者整體的 AI 採用程度為**高**，其中 Jade Sleet、Coral Sleet 與 Jasper Sleet 已在全部作業流程中展現確立的 AI 使用。（Stages of AI adoption 前一段）

2. 「AI adoption by North Korean threat actors therefore largely **supports existing goals and targeting priorities rather than representing a shift in actor motivations**.」
   因此，北韓行為者採用 AI 大致是**支撐既有目標與鎖定優先順序，而非代表其動機轉變**。（前言段）

3. 「Despite threat actors' adoption of AI, Microsoft Threat Intelligence assesses that AI-enabled operations **remain human-directed and have not become fully autonomous**.」
   儘管行為者已採用 AI，微軟威脅情報評估 AI 賦能的行動**仍由人類指揮，尚未成為全自主**。（前言段）

4. 「Microsoft Threat Intelligence has identified over **100 PDF lure files** attributed to Onyx Sleet that were created in August and September 2026 with target-specific details. Metadata indicated that the actor created **dozens of files at a time in rapid succession within minutes**, highly likely to be the output of an AI platform.」
   微軟威脅情報已辨識出逾 **100 個**歸因於 Onyx Sleet 的 PDF 誘餌檔，建立於 2026 年 8 月與 9 月，帶有目標專屬細節。中繼資料顯示該行為者**在數分鐘內快速連續一次產出數十個檔案**，極可能是 AI 平台的產物。（AI-assisted social engineering 段）

5. 「This automation supports the actor's high-volume phishing campaigns against South Korean users and **could make disruption and detection efforts more difficult** given the rapid regeneration or modification of additional lures.」
   這種自動化支撐了該行為者對南韓使用者的大量釣魚行動，並因額外誘餌可快速再生或修改而**可能使處置與偵測工作更加困難**。（同段）

6. 「Additionally, AI-enabled development cycles further allow threat actors to **circumvent detection and blocking efforts**, as AI platforms streamline retooling, helping enable threat actors to **rapidly pivot in reaction to defensive measures**.」
   此外，AI 賦能的開發週期進一步讓行為者得以**規避偵測與封鎖**，因為 AI 平台使重新換裝更順暢，有助行為者**針對防禦措施快速轉向**。（AI-assisted software and tooling development 段）

7. 「Since late October 2026, Microsoft Threat Intelligence has identified **Onyx Sleet and Pearl Sleet** leveraging open-source agentic AI penetration testing ARTEX in operations」
   自 2026 年 10 月下旬起，微軟威脅情報已辨識 **Onyx Sleet 與 Pearl Sleet** 在行動中運用開源代理式 AI 滲透測試 ARTEX。（AI-assisted operational scaling 段）

8. 「Since August 2026, Microsoft Threat Intelligence has observed Diamond Sleet **returning to targeting the oil and gas sector for the first time since 2023**, expanding their focus on communications and internet policy-related organizations, and continuing to target defense-related organizations.」
   自 2026 年 8 月起，微軟威脅情報觀察到 Diamond Sleet **自 2023 年以來首次重返鎖定石油與天然氣產業**，擴大對通訊與網路政策相關組織的關注，並持續鎖定國防相關組織。（AI-assisted targeting and reconnaissance 段）

## 12. 未能驗證之處與研究限制

**核對範圍與日期分離：**原文發布日 2026-10-29；原文涵蓋的事件期間 2026-04 至 2026-10（自個案回推，原文未統一宣告）；本教材整理日 2026-11-02；本教材核對的是原文全文，核對日 2026-11-02。本教材**未**重查任何原文以外的來源。

**逐項主張狀態：**

| 主張 | 狀態 |
|---|---|
| 北韓整體 AI 採用度為 high；三個行為者已作業化 | **來源陳述**（評估，無評分規則） |
| 八個行為者的四階段落點 | **來源陳述**（評估，不可外部複核） |
| 逾 100 個 PDF 誘餌、數分鐘產出數十個 | **來源陳述**（檔案中繼資料鑑識） |
| 誘餌「highly likely」為 AI 產物 | **來源推論** |
| Sapphire Sleet 在 Rust 入侵中「likely」用了 AI | **來源推論**（依據為惡意程式品質躍升） |
| Emerald Sleet 使用合成語音與影像 | **來源陳述為 possible**，原文自承無法確定作業影響 |
| Onyx Sleet／Pearl Sleet 使用 ARTEX | **來源陳述**，單一來源 |
| AI 僅加速、未改變動機、未全自主 | **來源評估** |
| 本篇填補 2026-09 報告的北韓空白 | **本教材分析**（空白本身是本課程已逐字比對的事實） |
| 空白的三種可能解釋 | **本教材分析**，三者皆為**未知**，本教材不為任一背書 |
| ATT&CK 的三個框架缺口 | **本教材分析** |
| 第 5 節整張 ATT&CK 對應表 | **本教材分析**，原文無此表 |
| 第 10 節全部教學設計與偵測構想 | **教學示意與假說**，未經實測，無誤報率數據 |

**未能驗證之處：**

1. **所有具名事件皆無獨立佐證。**本教材未取得任何第三方對 Jade Sleet 三家前置公司、Onyx Sleet 誘餌數量、Coral Sleet 儲存庫植入、Diamond Sleet 產業轉向的獨立查證。
2. **原文所引「industry reporting」未指名**，無法追溯，因此偵察擴張那一段的部分依據不可核。
3. **四階段量表的評分規則未公布**，八個落點無一可外部驗證。
4. **AI 平台一律未指名。**無法判斷涉及哪些供應商，因此無法與任何模型供應商的報告做帳號層級的對照。
5. **ARTEX 本身仍是黑箱。**無專案位址、無樣本、無指紋，與前一篇同一缺口。微軟是目前唯一公開陳述 ARTEX 被多國行為者使用的機構。
6. **Defender 威脅分析報告（九份行為者側寫）需授權**，本教材未取得，無法核對其與部落格陳述是否一致。
7. **原文無 IOC、無 ATT&CK 表、無 hunting 查詢。**凡本教材出現的 ATT&CK 編號與偵測構想，一律為本教材分析，不得當作微軟陳述引用。
8. **網路政策限制：**本次執行無法連線 openai.com 與 transparency.meta.com（主機不解析），因此 OpenAI 與 Meta 同期的對照材料未納入本篇第 9 節。這是本次核對的環境限制，不是該等來源不存在。
9. 本教材全程**未對任何網域、IP、帳號或檔案連線、解析或查詢**，亦未轉錄任何可操作的攻擊內容。
