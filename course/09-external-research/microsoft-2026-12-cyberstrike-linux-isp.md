# 微軟安全研究團隊《Threat actors use AI-assisted framework to target Linux systems》（2026-12）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[Threat actors use AI-assisted framework to target Linux systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/) ｜ 整理日期：2026-12-07
>
> 證據邊界：本篇核對微軟官方該篇原文（含 ISP 錨點案例的分階段敘述、三張圖的圖說、七起相關入侵的清單、緩解與偵測指引、Defender 偵測清單、五段 Defender XDR 獵捕查詢的邏輯、Security Copilot promptbook 清單、IOC 表與完整 MITRE ATT&CK 技術清單）。本教材**未取得**：CyberStrikeAI 專案或其商業版的任何原始碼與文件、「Hounded」改造版 ARTEX 的任何樣本、受害 ISP 的身分與所在地、七起相關入侵的受害者身分、任何受害者端鑑識報告，以及任何可供獨立重現的遙測原始資料。本教材**不取得也不轉錄**可操作的攻擊內容：原文的五段獵捕查詢屬防禦用途，本教材只描述其偵測邏輯與前提，不逐字複製；原文對 Oracle listener 探測腳本的修改細節只作為「代理自行改程式」的證據引用，不重述可用於攻擊的參數組合。第 4 節的對照、第 5 節的框架判讀、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。全程未對任何指標連線、解析或查詢。

## 1. 一頁速覽

- **學習目標：**這是本課程「代理式攻擊框架」系列的第**七**個點，也是**第一個把 Linux 伺服器端當主場的個案**。前六篇（[ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)、[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)、[北韓行為者的 AI 採用分級](microsoft-2026-10-dprk-ai-adoption.html)、[ARTEX 擴散至東南亞金融業](microsoft-2026-11-artex-financial-sector.html)、[ARTEX 防禦者指引與來源揭露](microsoft-2026-11-artex-defender-guide.html)、[首見全自動漏洞利用管線](gtig-2026-11-agentic-threshold.html)）以 Windows 與雲端身分為主軸，本篇換成**應用程式執行環境（PHP、Java、Node.js）起點的 Linux 入侵**。
- 2026-12-01 發布，Research 分類，掛名作者 **Sumith Maniath、Jeremiah Jasmin** 與 Microsoft Security Research。**原文未指名任何行為者代號**，連 Storm-####（微軟對未定性行為者的暫用代號）都沒有給。
- **錨點案例是一家網際網路服務供應商（ISP）**。原文給出三個可引用的時間點：第一條還原指令只在建立主機脈絡（帳號、核心版本、PHP 限制、相關應用程式檔案）；**約第 7 分鐘查詢訂戶記錄**；**13 分鐘內在三台對等伺服器植入 PHP shell**。從第一次與主控台接觸到被控制，**全程數小時內**。
- **本篇最重要的方法論貢獻，是微軟把「AI 參與」逐階段拆成不同強度的推斷，而不是一句總評。**同一篇文章裡出現三種措辭：「could have reduced the time required」（工具開發）、「may have reduced the time required」（參數調整）、「**strongly suggests AI-assisted orchestration**」（診斷連線受阻並建出替代路徑）。這是本模組目前所見**對 AI 參與度分級最細緻的一份官方文件**，見第 3.3 與 9 節。
- **自主程度的否定陳述要逐字背下來：**「**the evidence does not establish complete autonomy or a continuous end-to-end command-and-control session**」。微軟只主張「**AI capabilities assisted portions of the operation**」。
- **基礎設施歸因只到工具層，不到行為者層。**微軟把行動用的基礎設施連到一個 CyberStrikeAI 實例（主控台 `2[.]26[.]80[.]51`、網域 `internet-money[.]xyz`）。**近一個月內，運用者在同一組基礎設施上把 CyberStrikeAI 主控台換成改造版 ARTEX，改名「Hounded」**。原文同時明說：「Because ARTEX has been used by multiple unrelated actors, this change does not by itself link the operation to previously reported ARTEX activity.」
- **另有七起入侵被列為「同一操作樣態、不同（或未知）歸屬」**：政府、零售、電信與支付、國家級鐵路運輸、商學院、大學、共享主機商。原文對這七起的定性極為克制：「**These similarities establish breadth of operating pattern, not common attribution, or a single campaign.**」
- **一個反直覺、也是本篇最適合課堂辯論的發現：這次行動「不經濟」。**原文觀察到重複的主機識別檢查、多台機器上近似的探索、以及**在可用路徑已建立後仍繼續探測**，並總結「The combination of rapid adaptation and duplicated effort produced a larger behavioural footprint.」速度換來的是**更大的行為足跡**，不是更隱匿。
- **對 SOC 最可操作的一句：**「**Detection and response should focus on suspicious behavior without waiting for proof of AI involvement.**」原文自己把「是否 AI 驅動」從偵測決策路徑上移除了。
- **這份研究在課程裡要教什麼：**（一）**怎麼寫、怎麼讀「AI 參與度」的分級措辭**，以及為什麼「我們無法證明全自主」與「這不是 AI」是兩件完全不同的事；（二）**速度與隱匿是可以互相抵銷的**，代理式行動在壓縮時間的同時放大足跡，這對偵測工程是好消息；（三）當同一組基礎設施上的**工具可以一個月換一套**時，以工具命名為核心的情報產品會多快失效。
- 限制：單一廠商遙測；**受害者身分、國別、產業規模全部未揭露**；七起相關入侵**無任何 IOC**；AI 參與在每一個階段都是推斷而非直接觀測（原文明說遙測看不出每次改動是人或模型決定）；**無任何行為者歸因**；Defender 偵測覆蓋率原文自承不齊（見第 8 節）。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | **Microsoft Security Research**（微軟資安部落格 Research 分類），掛名 **Sumith Maniath、Jeremiah Jasmin** 與 Microsoft Security Research |
| 發布日期 | **2026-12-01** |
| 文件形式 | 微軟資安部落格長文。含 **3 張圖**、**5 段 Defender XDR 獵捕查詢**、Defender for Endpoint 告警清單（原文 Table 3）、**IOC 表（原文 Table 5）**、Security Copilot promptbook 清單、完整 MITRE ATT&CK 技術清單 |
| 資料型態 | **微軟跨產品遙測**（含端點與網路證據）加上**對行動基礎設施的外部觀察**（主控台與網域） |
| 涵蓋期間 | 無統一宣告。可從敘述回推：錨點 ISP 案例為一次**數小時內**的行動；主控台換成「Hounded」發生在**發布前一個月內**；七起相關入侵未標時間 |
| 行為者 | **無。原文未指名任何行為者，亦未給暫用代號** |
| 涉及的 AI 工具 | **CyberStrikeAI**（原文定性：「an AI-native platform built for authorized penetration testing」，可自行託管，透過 web 主控台操作）；後續替換為**改造版 ARTEX，改名「Hounded」** |
| 涉及的模型 | **完全未揭露**。原文未指名任何 LLM 供應商或模型 |
| 受害者 | 錨點案例為一家 **ISP**（身分、國別未揭露）；另七起分屬政府、零售、電信與支付、國家級鐵路運輸、商學院、大學、共享主機商（全部未揭露身分與國別） |
| MITRE ATT&CK | **有完整技術清單**，26 個技術 ID，見第 5 節 |

**體裁判讀（本教材分析）：**這篇的體裁是**單一錨點個案加樣態擴展**，與 11-25 的 ARTEX 防禦者指引（基準文件）、11-16 的 GTIG 門檻報告（趨勢宣告）都不同。它的結構特徵是：一個有完整時序與 IOC 的案例撐起全文，再用七個**刻意不歸因、刻意不給 IOC** 的案例證明「樣態有廣度」。這個設計有三個後果：

1. **可回溯獵捕的只有錨點案例。**IOC 表只涵蓋 ISP 這一起，七起相關入侵一個指標都沒有。要在自家環境找這七種樣態，只能靠行為式查詢。
2. **它是本課程目前唯一可以逐階段討論「AI 參與度推斷」的文本。**其他報告多在文首給一句總評，本篇把推斷強度攤在每個階段旁邊。
3. **它刻意不談歸因，所以不能被引用來支持任何國別主張。**七起入侵中有政府與國家級鐵路運輸這類高敏感受害者，但原文連「疑似國家級」都沒寫。

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| ISP 案例的指令序列、7 分鐘與 13 分鐘時間點 | **微軟遙測的直接觀測** | **最高**。有時間基準、有還原的指令層證據 |
| 基礎設施連到 CyberStrikeAI 實例（主控台 IP 與網域） | 微軟對外部基礎設施的觀察 | **高**。有具體 IP 與網域，但原文未說明如何確認該主控台即 CyberStrikeAI |
| 主控台換成改名「Hounded」的改造版 ARTEX | 微軟對同一組基礎設施的持續觀察 | **高**，且原文**主動否認**可據此連到既有 ARTEX 活動 |
| 「AI 協助了部分環節」 | **分析推論，非直接觀測** | **中**。原文明說遙測不顯示每次改動由人或模型決定 |
| 「診斷連線受阻並建出替代路徑的速度強烈指向 AI 編排」 | 分析推論（以速度為間接證據） | **中高**。這是全篇對 AI 參與最強的一句，但仍是以速度推斷機制 |
| 七起相關入侵「樣態相似」 | 微軟遙測的樣態比對 | **中**。有 task-ID 命名、shell 指令樣態、高節奏三項共通特徵，但原文明說**不構成共同歸因** |
| 行動「不經濟」、足跡更大 | 微軟遙測的直接觀測加分析 | **高**（觀測）＋**中**（原因）。原文明說遙測無法解釋為何重複 |
| Defender 偵測覆蓋 | 微軟自家產品的事後比對 | **中**，且原文**自承覆蓋不齊、部分首次告警晚於行動開始** |

> ［分析］這張表要在課堂上回答一個問題：**如果每一個「AI 參與」的主張都是推斷，這篇報告還剩下什麼？**答案是：剩下一組**可直接拿去做偵測工程的高強度行為觀測**，加上一組**明確標示為推斷的因果解釋**。這個區分正是本課程[證據與方法](../shared/04-evidence-and-methods.html)所要求的「逐項標註主張狀態」。本篇原文自己做到了這件事，因此它同時是一份情報，也是一份值得當範本的情報寫作教材。

## 3. 主要發現與逐段摘要

### 3.1 錨點案例：一家 ISP，數小時

原文還原的階段順序（圖 1 圖說：「Selected phases in observed order. Results and failures repeatedly informed the next action.」）：

```mermaid
flowchart TD
    A["應用程式起點取得執行能力<br/>（PHP／Java／Node.js 執行環境）"] --> B["主機脈絡建立<br/>帳號、核心版本、PHP 限制、相關應用程式檔案"]
    B --> C["資料庫存取<br/>登入失敗後改換帳號、服務名稱與路由"]
    C --> D["資料蒐集<br/>由讀 schema 進到串接訂戶、服務、裝置記錄"]
    D --> E["內部探索<br/>更換解析器，重用既有探索結果"]
    E --> F["工具開發<br/>修改探測封包處理、逾時與輸出上限"]
    F --> G["橫向擴張<br/>重用對等應用程式設定中的上傳處理程式"]
    G --> H["通訊路徑重組<br/>直接外連失敗後改建內部中繼"]
    C -.->|"失敗結果回饋下一步"| B
    F -.->|"失敗結果回饋下一步"| E
    style H fill:#fdd,stroke:#333
    style D fill:#ffd,stroke:#333
```

| 時間點 | 原文陳述 |
|---|---|
| 第一條還原指令 | 建立主機脈絡：帳號、核心版本、PHP 限制、相關應用程式檔案 |
| **約 7 分鐘** | **查詢訂戶記錄** |
| **13 分鐘內** | **在三台對等伺服器上傳 PHP shell** |
| 之後（直接外連失敗後） | 設定內部中繼，數分鐘內把受影響主機改走該中繼 |
| 全程 | 從第一次與主控台接觸到被控制，**數小時內** |

> ［分析］這組時間點的教學價值不在「快」，而在**快的位置**。7 分鐘就碰訂戶記錄，意味著**偵察與目標達成之間幾乎沒有間隔**：行動沒有先完整測繪環境再決定要什麼，而是一邊探索一邊取用。這對 SOC 的直接含意是：**以「偵察活動」為早期預警、再從容調查的傳統節奏在此失效**，因為資料外洩的時點可能早於偵察告警被人看到的時點。本課程主報告的[GTG-50014 ShinyHunters](../01-cyber/GTG-50014-shinyhunters.html)有最完整的六階段流程圖，但其階段間仍有可觀的人工間隔；本篇可以當作「同一條鏈被壓到數小時」的對照素材。
>
> 另一個容易被忽略的細節：**13 分鐘內植入三台對等伺服器的方式，是重用在對等應用程式設定中找到的上傳處理程式**。這不是新漏洞，是**同構環境的設定重用**。本課程[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)已指出 ARTEX 的工具清單「沒有一項是 2026 年的新工具」，本篇在 Linux 側給出同一結論的另一個樣本：**代理的優勢在於把一個已知事實立刻套用到 N 台機器，而不是找到新事實**。

### 3.2 一個被原文當成關鍵證據的細節：代理改自己的腳本

圖 2 的圖說描述一段探測 Oracle listener 版本資訊的腳本在**執行過程中被就地修改**：封包偏移量由 26 位元組改為 28，逾時由 6 秒改為 8，原文判斷用意是修正請求格式並提高回應可靠度。

> ［分析］本教材刻意不重述這組參數可用於何種操作，只取其**證據意義**：這是全篇**唯一一處把「修改內容」展示到位元組層級**的地方，也是「迭代由某個會讀錯誤訊息的東西驅動」最具體的物證。但要同時注意它**不能證明的事**：一個熟練的人在同一時間尺度內也可以做同樣的兩處調整。原文正是因為這個理由，在工具開發階段只用了最弱的措辭「**could have** reduced the time required」。
>
> 課堂上值得追問：**要什麼樣的證據才能把這一步從「could have」升級到「確證」？**可能的答案包括主控台側的提示與回應日誌、模型 API 的請求記錄、或是改動序列中出現人類不會犯的錯誤樣態。這三種證據**都不在端點遙測的可見範圍內**，這正是平台側（模型供應商）遙測與端點側遙測互補的理由，也是本課程主報告（純平台側）與本篇（純端點側）必須併讀的根本原因。

### 3.3 AI 參與度的三級措辭

| 階段 | 原文對 AI 參與的措辭 | 本教材判讀的推斷強度 |
|---|---|---|
| 資料庫存取（失敗後換帳號、服務名、路由） | 「could have reduced the time required to perform this iteration」 | 最弱：僅表示相容 |
| 參數、憑證、工具、路徑的調整 | 「may have reduced the time required to adjust parameters, credentials, tools, and routes」 | 弱 |
| 工具開發（修改探測腳本） | 「could have」 | 最弱 |
| 資料蒐集（schema 到串接記錄） | **原文未歸因於 AI** | 無主張 |
| 內部探索（換解析器、重用結果） | **原文明說遙測不顯示是人或模型選擇每次改動** | 明確標為未知 |
| **通訊路徑重組（診斷受阻並建替代路徑）** | 「the speed at which the operation diagnosed it and built a workaround **strongly suggests** AI-assisted orchestration」 | **最強** |
| 全局 | 「Microsoft assesses that AI capabilities assisted portions of the operation」；「the evidence does not establish complete autonomy or a continuous end-to-end command-and-control session」；「although the sequence does not show that AI caused every timing pattern or selected every action」 | 總評：部分協助，非全自主 |

> ［分析］這張表是本教材認為**最值得單獨投影出來討論的一頁**。三點判讀紀律：
>
> **第一，「無法證明全自主」不等於「不是 AI」，也不等於「威脅較小」。**原文同時說了「AI 協助了部分環節」與「證據不足以證明全自主」。把後半句單獨引用會造成降級的錯覺；把前半句單獨引用會造成升級的錯覺。本課程[首見全自動漏洞利用管線](gtig-2026-11-agentic-threshold.html)那篇 GTIG 報告已宣告觀察到**無人介入**的漏洞發現到利用，本篇則明確**不**作此宣告。兩篇併讀的正確結論是：**跨越門檻的個案已存在，但不是每個高節奏個案都已跨越**，而混淆兩者會直接導致威脅評估失真。
>
> **第二，以速度推斷 AI 是一條有邊界的推論。**「speed strongly suggests」的前提是「人類在同樣時間內做不到」。這個前提在多數情況下沒有被量測過。課堂上應該要求學員指出這條推論的合法反例：一個預先寫好自動化腳本、或一組分工良好的多人團隊，也可能產生相近的時間特徵。
>
> **第三，原文的措辭梯度本身就是一種情報品質訊號。**一份把所有階段都寫成同一強度的報告，通常代表作者沒有分層檢驗過。願意在同一篇裡並列「could have」與「strongly suggests」，是可信度的正面指標。

### 3.4 工具層的歸因，與一個月內換一套工具

| 項目 | 原文陳述 |
|---|---|
| 工具定性 | CyberStrikeAI 是「an AI-native platform built for authorized penetration testing」，**可自行託管**，透過 web 主控台操作 |
| 基礎設施連結 | 行動所用基礎設施連到一個 CyberStrikeAI 實例：主控台 `2[.]26[.]80[.]51`，網域 `internet-money[.]xyz` |
| **工具更換** | **發布前一個月內**，運用者在**同一組基礎設施**上把 CyberStrikeAI 主控台換成**改造版 ARTEX，改名「Hounded」** |
| 歸因限制 | 「Because ARTEX has been used by multiple unrelated actors, this change does not by itself link the operation to previously reported ARTEX activity.」 |

```mermaid
timeline
    title 同一組基礎設施上的工具更替（依原文陳述）
    錨點行動期間 : CyberStrikeAI 主控台（2[.]26[.]80[.]51）
                 : 可自行託管的 AI 滲透測試平台
    發布前一個月內 : 同一基礎設施換成改造版 ARTEX
                   : 改名「Hounded」
                   : 原文明說不足以連到既有 ARTEX 活動
```

> ［分析］這是本篇對**情報產品壽命**最直接的一擊。本課程 09 模組已累積六篇以 ARTEX 或 CyberStrikeAI 為標題核心的教材，而本篇顯示：**同一個運用者可以在一個月內換掉工具，基礎設施不變。**兩個後果：
>
> 1. **以工具為中心的偵測（簽章、user agent、主控台特徵）壽命以週計。**這與[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)的結論一致（「The most reliable and durable signal of ARTEX activity is behavioral.」），但本篇提供的是**實證而非建議**。
> 2. **以基礎設施為中心的追蹤反而比工具更耐久。**微軟能看到更換，正是因為盯的是 IP 與網域，不是工具。這一點值得在 CTI 課堂上與「IOC 金字塔」併講。
>
> 另有一條需要外部查證的線：[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)記載中國資安公司 ThreatBook（微步在线）在 2026-11 主張擁有 ARTEX，並**同時販售 CyberStrikeAI Enterprise Edition**。本篇的運用者先用 CyberStrikeAI、再換改造版 ARTEX，兩套工具在商業上疑似同源。**但本篇原文完全沒有提到 ThreatBook，也未提及兩套工具的任何關聯**，本教材不替原文補位，只標示這是一條待查的線（見第 12 節）。

### 3.5 七起相關入侵：樣態有廣度，歸因沒有

原文列出七起具有相似 **task-ID 命名**、**shell 指令樣態**與**高節奏行為**的入侵，並明確定性：「Microsoft assesses that these intrusions were driven by AI-enabled offensive tooling; however, Microsoft could not link them to a known AI console.」以及「These are not confirmed CyberStrikeAI operations or one campaign.」

| # | 受害者類型 | 原文描述的行為特徵 |
|---|---|---|
| 1 | 政府組織 | WebLogic 起點的執行、遠端管理、朝網域控制站機器帳號的認證轉送 |
| 2 | 零售組織 | Talend 整合伺服器、禮物卡資料查詢、輸出到**公開 webhook 服務** |
| 3 | 電信與支付服務商 | Node.js 起點的執行、排程工作變更、反向 shell、憑證讀取 |
| 4 | **國家級鐵路運輸商** | 內容管理伺服器被入侵、索取雲端角色與目錄憑證 |
| 5 | 商學院 | PHP 起點的執行、憑證搜尋、管理員帳號變更 |
| 6 | 大學 | 憑證與金鑰存取、在上傳目錄植入 implant |
| 7 | 共享主機商 | 自備份取出憑證，並**經應用程式的回應路徑串流外送** |

> ［分析］三點：
>
> **第一，受害者輪廓本身是情報。**政府、國家級鐵路運輸、電信與支付三者同時出現，在任何其他情境下都會觸發「疑似國家級」的定性，但原文一個字都沒寫。這是克制，不是疏漏：七起都無法連到已知主控台，連「是否同一群人」都未確定。課堂上應把這當**正面範例**，與「從受害者推歸因」的常見謬誤對照。
>
> **第二，兩種外送路徑值得單獨記下。**#2 的公開 webhook 服務（原文的獵捕查詢點名 `ntfy.sh` 這類服務）與 #7 的「經應用程式回應路徑串流」都是**不需要新建外連通道**的外送方式。這與 #8 的中繼建設合起來看，本篇的通訊面主題其實是：**出口封鎖會被繞過，而且繞過方式都在既有合法流量裡**。原文的緩解指引也直接寫了「Blocking direct egress is not enough on its own」。
>
> **第三，這七起是「樣態廣度」而非「規模」的證據。**不能用它們估算受影響組織數量，也不能用來論證某個框架的市占。原文的用語「breadth of operating pattern, not common attribution, or a single campaign」應該逐字引用。

### 3.6 反直覺發現：高節奏行動並不經濟

| 原文觀察 | 原文措辭 |
|---|---|
| 任務層適應有效，但整體行為不經濟 | 「The operation adapted effectively at the task level, but the observed activity was not consistently economical.」 |
| 重複的主機識別檢查 | 「We observed repeated host-identification checks, similar discovery across multiple machines」 |
| 可用路徑建立後仍繼續探測 | 「continued probing after workable paths had been established」 |
| 淨結果 | 「The combination of rapid adaptation and duplicated effort produced a larger behavioural footprint.」 |
| 原因未知 | 「the telemetry does not explain why some checks and infrastructure were duplicated.」 |

> ［分析］這是本篇最重要、也最容易被各種轉述忽略的發現，而且它直接反駁一個流行假設：「AI 讓攻擊更隱匿」。本篇的證據指向相反方向：**代理在局部最佳化（任務層適應良好），但在全局浪費（重複、冗餘、過度探測），淨效果是足跡變大。**
>
> 對防禦方有三個可操作含意：
>
> 1. **「異常高的指令多樣性與重複率」本身就是訊號。**原文的獵捕邏輯正是如此設計（見第 8.2 節）：每主機每分鐘至少 20 條不同指令、每 15 分鐘至少 5 批標記化的 shell 批次。這類門檻式偵測之所以可行，前提就是**代理不吝惜動作**。
> 2. **欺敵措施的投報率上升。**原文建議使用 honeytoken 與誘餌主機，理由正是代理會把每條可用路徑都試一遍。[ARTEX 擴散至東南亞金融業](microsoft-2026-11-artex-financial-sector.html)與[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)兩篇都提過欺敵有效但**都沒給數字**，本篇同樣沒給。這個缺口到第三篇仍未補上。
> 3. **但這個優勢是有時效的。**原文沒說重複是設計使然還是運用者未調校。若未來框架加入動作預算與去重，這個訊號會減弱。因此以「重複率」為基礎的偵測應被視為**當期有效的假說**，而非耐久基準。

## 4. 與 Anthropic 2026-09 報告的對照

### 4.1 主線一：複雜度脫鉤，但本篇補上「脫鉤也會留下更多痕跡」

| 本篇 | Anthropic 2026-09 報告對應案例 | 關係 |
|---|---|---|
| 應用程式起點到訂戶資料 7 分鐘、三台對等主機 13 分鐘，技術全為舊作法（設定重用、既有上傳處理程式） | [GTG-10007 零日鑄造廠](../01-cyber/GTG-10007-exploit-foundry.html)：中國學生級行為者以 agent swarm 打出自主零日能力 | **一致但有重要差異**。兩者都是編排層帶來能力。GTG-10007 的 depth 軸有實質提升（自主鑄造零日），本篇**depth 軸貢獻近乎為零**，壓縮全在 speed 軸 |
| 單一運用者在數小時內完成跨主機擴張 | [GTG-50029 hacktivist](../01-cyber/GTG-50029-hacktivist.html)：單一 hacktivist 打出國家級規模 | **一致**。本篇補上一個 GTG-50029 沒有的觀察：**規模是用冗餘換來的**，不是用效率換來的 |
| 「行動不經濟、足跡更大」 | [章節導論：三大趨勢與 uplift 三軸](../01-cyber/00-cyber-trends-and-skills.html) | **對 uplift 框架的外部修正**。主報告的 speed／scale／depth 三軸只衡量攻擊方獲益，**沒有一軸衡量攻擊方因此付出的可觀測性代價**。本篇建議在教學上補一個「足跡」維度 |

### 4.2 主線二：AI 作為勞動力，在 Linux 伺服器端的樣貌

本課程[跨案例分析](../shared/01-cross-cutting-analysis.html)的「AI 作為勞動力」主線，在主報告中最強的證據來自監控案（[GTG-54009 商業監控平台](../03-surveillance/GTG-54009-s2t-commercial-spyware.html)、[章節導論](../03-surveillance/00-surveillance-intro.html)的「AI 取代工程人力」）。本篇提供的是**同一主線在入侵作業上的版本**：

| 被取代的工作 | 本篇的證據 |
|---|---|
| 環境摸索與脈絡建立 | 第一條指令即建立帳號、核心、PHP 限制、相關檔案的完整脈絡 |
| 失敗後的重試設計 | 登入失敗後改換帳號、服務名稱與路由（原文：could have reduced iteration time） |
| 小工具的現場除錯 | 探測腳本就地修改偏移量與逾時 |
| 網路連通性的故障排除 | 診斷直接外連受阻並建出內部中繼（原文：strongly suggests） |

> ［分析］這四項全部是**中階滲透測試人員的日常工作**，不是高階能力。主報告的監控案談的是「16 名分析師縮為 1 人」這類**產出量**的取代；本篇談的是**工時的取代**：原本要數小時到數天的試錯被壓到分鐘級。兩者是同一主線的兩個面，建議課堂併講。

### 4.3 主線三：防線失效模式，本篇屬於「第五種樣態」

本課程[跨案例分析](../shared/01-cross-cutting-analysis.html)歸納主報告的四種防線失效模式，[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)已補上第五種：**防線沒有失效，只是被繞過到另一個供應商或自行託管**。本篇是這第五種樣態**最乾淨的一個樣本**：

- 工具**可自行託管**，主控台在運用者自己的基礎設施上（`2[.]26[.]80[.]51`）。
- 原文**完全未揭露使用了哪家供應商的模型**，連是否使用商業 API 都沒說。
- 因此 Anthropic 式的「封禁帳號」處置在本案**沒有任何施力點可供討論**，微軟的處置敘述也完全落在端點與網路側（控制、輪替憑證、阻擋目的地）。

> ［分析］這是本模組對主報告方法論最重要的一項外部補充，而且本篇把它推到極致：**當模型層完全不可見時，整份報告連「哪個模型被濫用」都無法回答。**主報告的每一個案例都能回答這個問題（Haiku／Sonnet／Opus），因為資料來自平台側。本篇一個都答不出來，因為資料來自端點側。這不是哪一方較差，而是**兩種遙測的可見範圍互補且不重疊**。課堂上應把這組對照當作「為什麼單一來源情報必然有結構性盲區」的標準教案。

### 4.4 沒有對應的部分

- **行為者歸因：**主報告每案都有 GTG 代號與國別判讀；本篇**無任何行為者**，故無法作行為者層對照。
- **影響力行動、監控、生物、武器、蒸餾：**本篇完全不涉及，與模組 02 到 08 無對照點。
- **受害者清單：**主報告多案列出受害者產業與國別（含台灣）；本篇全部未揭露，**無法做對台威脅的直接對照**，第 10.4 節只能作結構性推論。

## 5. TTP 與 MITRE ATT&CK 對應

原文自帶完整技術清單（26 個 ID）。下表為原文列出的技術，加上本教材的偵測構想（偵測構想為**本教材分析**，未經實測，屬假說）。

| 戰術 | 技術 ID | 本報告的具體作法（原文陳述） | 偵測構想（本教材假說） |
|---|---|---|---|
| Initial Access | T1190 Exploit Public-Facing Application | 應用程式起點取得執行能力（PHP／Java／Node.js 執行環境） | 應用程式執行環境產生 shell 子程序，即視為高優先訊號 |
| Execution | T1059.004 Unix Shell | 大量 shell 指令，含標記化批次 | 單主機單位時間內**不同指令行數**的門檻式偵測 |
| Persistence | T1505.003 Web Shell | 三台對等伺服器植入 PHP shell | 上傳目錄出現可執行的腳本檔，比對部署基準 |
| Persistence | T1098.004 SSH Authorized Keys | 原文的復原檢查清單點名 authorized keys | authorized_keys 變更事件，對照變更管理紀錄 |
| Persistence | T1053.003 Cron | 原文的復原檢查清單點名排程工作 | cron 項目新增，且建立者為應用程式服務帳號 |
| Privilege Escalation | T1548.003 Sudo and Sudo Caching | 列於原文技術清單 | 服務帳號的 sudo 使用，白名單外即告警 |
| Privilege Escalation | T1068 Exploitation for Privilege Escalation | 列於原文技術清單 | 已知本機提權漏洞的利用徵兆 |
| Defense Evasion | T1070.004 File Deletion | 列於原文技術清單 | 可疑路徑刪除（原文 Defender 告警亦含此項） |
| Discovery | T1518.001 Security Software Discovery | 列於原文技術清單 | 自應用程式脈絡查詢安全產品 |
| Credential Access | T1552.001 Credentials In Files | 自應用程式脈絡搜尋憑證與設定檔 | 讀取或搜尋工具引用憑證、設定、金鑰檔，且父程序為應用程式 |
| Credential Access | T1552.004 Private Keys | 同上 | 同上 |
| Credential Access | T1003.008 /etc/passwd and /etc/shadow | 列於原文技術清單 | shadow 檔讀取事件 |
| Credential Access | T1187 Forced Authentication | #1 政府案的認證轉送 | 朝網域控制站機器帳號的異常認證 |
| Credential Access | T1557.001 LLMNR/NBT-NS Poisoning and SMB Relay | 同上 | Linux 主機上出現轉送與誘發認證工具的指令特徵 |
| Credential Access | T1649 Steal or Forge Authentication Certificates | 列於原文技術清單 | 憑證簽發請求的異常來源 |
| Discovery | T1082 System Information Discovery | 第一條指令即建立主機脈絡 | **重複**的主機識別檢查（本篇特有訊號） |
| Discovery | T1083 File and Directory Discovery | 相關應用程式檔案列舉 | 自應用程式脈絡的大範圍檔案列舉 |
| Discovery | T1046 Network Service Discovery | 內部探索、探測腳本 | 內部水平掃描，來源為應用程式伺服器 |
| Lateral Movement | T1021.004 SSH | 對等伺服器擴張 | 應用程式伺服器之間的新 SSH 關係 |
| Lateral Movement | T1570 Lateral Tool Transfer | 上傳處理程式重用 | 跨主機的相同檔案雜湊出現 |
| Collection | T1005 Data from Local System | 自備份取出憑證（#7） | 備份檔的異常讀取 |
| Collection | T1213 Data from Information Repositories | 訂戶、服務、裝置記錄串接 | 資料庫查詢型態由 schema 讀取轉為跨表串接 |
| Command and Control | T1090.001 Internal Proxy | **直接外連失敗後改建內部中繼** | 連線失敗後**數分鐘內**出現新的內部轉送關係（本篇最具特色的訊號） |
| Command and Control | T1105 Ingress Tool Transfer | 可執行檔下載請求 | 應用程式伺服器發起的執行檔下載 |
| Exfiltration | T1041 Exfiltration Over C2 Channel | 經應用程式回應路徑串流（#7） | 應用程式回應位元組數的異常分布 |
| Exfiltration | T1567.004 Exfiltration Over Webhook | 輸出到公開 webhook 服務（#2） | 伺服器對公開通知服務的 POST |

**框架缺口（本教材分析）：**

1. **「代理式編排」本身仍無技術 ID。**本篇的核心現象是**跨階段的快速迭代與失敗回饋**，ATT&CK 只能描述每個單點動作，無法描述「失敗後在數分鐘內重新規劃」這件事。這與[ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)、[首見全自動漏洞利用管線](gtig-2026-11-agentic-threshold.html)兩篇所標示的同一缺口一致，**三篇報告過後框架仍未補上**。
2. **「冗餘動作」是本篇最有價值的訊號，但不是任何技術的子項。**ATT&CK 描述「做了什麼」，不描述「做了幾次、重複了幾次」。本篇顯示節奏與重複率可能比技術組合更具鑑別力。
3. **階段重疊無法表達。**原文明確建議「Treat discovery, credential access, movement, collection, and communications as potentially overlapping.」ATT&CK 的戰術序列預設線性，無法表達並行。

## 6. 圖表判讀

原文含三張圖，本教材不下載、不嵌圖，以文字描述。

| 圖 | 類型與內容 | 圖說（原文） | 核心訊息 | 課堂用法 |
|---|---|---|---|---|
| **圖 1** | 階段流程圖，依觀察順序排列所選階段 | 「Selected phases in observed order. Results and failures repeatedly informed the next action.」 | 關鍵詞是 **repeatedly informed**：這不是線性殺傷鏈，是**回饋迴圈** | 與主報告[GTG-50014](../01-cyber/GTG-50014-shinyhunters.html)的六階段流程圖並排投影，請學員指出兩張圖在**箭頭方向**上的差異 |
| **圖 2** | 腳本程式碼的前後對照，顯示探測 Oracle listener 的腳本就地修改（偏移量 26 到 28、逾時 6 到 8 秒） | 原文圖說描述該修改意在修正請求格式並提高回應可靠度 | 全篇**唯一**把迭代展示到位元組層級的物證 | 用來討論「這能證明什麼、不能證明什麼」（見第 3.2 節）。本教材建議**不要**在課堂上重現該腳本 |
| **圖 3** | 網路證據圖，區分不同傳輸狀態 | 「Network evidence with distinct transport states. Requests, failures, accepted transport, configured forwarding.」 | 四種狀態並列（請求、失敗、接受的傳輸、已設定的轉送）是**出口封鎖被繞過**的完整證據鏈 | 教「失敗的連線也是證據」：多數 SOC 只看成功連線，本圖顯示**失敗序列後緊接的轉送設定**才是關鍵樣態 |

> ［分析］圖 1 的圖說值得單獨作為一道考題。主報告 51 張圖表中的攻擊生命週期圖幾乎都是**單向流程**，本篇的圖說明寫「結果與失敗反覆影響下一個動作」。這個差異不是繪圖風格，而是**威脅模型的差異**：線性圖隱含「每階段可獨立阻斷」，迴圈圖隱含「阻斷一個階段只會觸發重新規劃」。後者對防禦投資的含意完全不同，見第 8.3 節。

## 7. IOC 與技術指標

原文 Table 5，僅涵蓋錨點 ISP 案例。**七起相關入侵無任何指標**。以下完整抄錄並保留 defang，**本教材全程未對任何指標連線、解析或查詢**。

| 指標 | 類型 | 原文描述 | 偵測價值與壽命（本教材分析） |
|---|---|---|---|
| `2[.]26[.]80[.]51` | IP | 事件主控台接觸點；微軟定性為**活躍的 CyberStrikeAI 基礎設施** | **中期（數週到數月）**。這是微軟能觀察到工具更替的那組基礎設施，故相對耐久；但主控台 IP 可隨時遷移。**此為攻擊方基礎設施，不是受害端指標**，用於出站封鎖與回溯比對 |
| `internet-money[.]xyz` | 網域 | 微軟將其與主控台 IP 關聯 | **中期**。`.xyz` 低成本網域可快速更換；DNS 查詢紀錄的回溯價值高於即時封鎖價值 |
| `78[.]47[.]123[.]137` | IP | 可執行檔下載請求、連通性測試，並為**設定的中繼目的地** | **短到中期**。同時出現在下載與中繼兩種用途，單一指標可對應多個階段，回溯價值高 |
| `9c70b61a4c0da2dd6d8c998a52c7b60c9d4005e2e36e658e94af9f18fb4f13f1` | SHA-256 | PHP web shell | **短期**。web shell 內容極易變異，雜湊比對只能抓到同一份檔案；**但在本案的三台對等伺服器之間具高價值**，因為原文顯示同一份被重用 |

**原文明確說明沒有的東西：**無 user agent 指標。原文只在獵捕提示中提到 curl、wget 與 Python HTTP client 的**預設** user agent 可作為線索，未列為指標。

> ［分析］這張表只有四列，但結構上值得討論：**三個網路指標全屬攻擊方基礎設施，只有一個檔案指標屬受害端。**這是端點遙測報告的典型分布，也意味著對多數組織而言，**可立即執行的動作是查 DNS 與連線紀錄，而不是掃檔案雜湊**。另外要提醒：`2[.]26[.]80[.]51` 原文標為「active」，但那是 2026-12-01 的狀態；雲端位址會重新配置，封鎖前應比對當期遙測，不要把它當長期黑名單項目。

## 8. 該機構的偵測、處置與防線缺口

### 8.1 微軟的偵測與產品覆蓋

- **Defender for Endpoint 告警（原文 Table 3）：**Suspicious shell execution from PHP application、Suspicious process executed by a network service、Possible Web Server compromise activity、Suspicious processes indicative of a web shell、Suspicious piped command launched、Obfuscated command line was launched、Potential human-operated malicious activity、Enumeration of files with sensitive data、Suspicious access of sensitive files、Elevation of privilege exploit of known vulnerability、SSH key addition、Executable permission added to file or directory、Possible reverse shell、Suspicious file or content ingress、Remote exfiltration activity、Suspicious path deletion。
- **Security Copilot：**Microsoft Defender XDR 或 Microsoft Sentinel 事件調查 promptbook、Microsoft User analysis（僅使用者帳號）。
- **Microsoft Sentinel：**原文引用 **Sentinel Deception（honeytoken）**作為欺敵選項，**未列出 Sentinel 專屬偵測**。

**原文自承的覆蓋缺口，這是本節最重要的一句：**原文指出偵測覆蓋**不一致**，且**數個首次告警在行動已經開始之後才出現**。

> ［分析］一家廠商在自家部落格承認自家產品的首次告警晚於行動開始，是值得記下的誠實。但更該記下的是它的含意：**在一次全程數小時、第 7 分鐘就碰到訂戶資料的行動中，「告警晚於開始」幾乎等於「告警晚於資料外洩」。**這把問題從偵測準確度轉向**偵測到處置的端到端時間**。原文自己的緩解建議也呼應這點：第一條就是「Contain suspicious application-origin shell activity promptly」，並明說「Removing a shell does not invalidate access material that was already exposed.」
>
> 一個值得注意的告警名稱：**Potential human-operated malicious activity**。在一篇主張 AI 協助的報告裡，命中的告警之一名為「疑似人為操作」。這不是矛盾，而是說明既有偵測分類學**尚未區分人為與代理式操作**，也間接支持原文「不要等 AI 參與的證據才行動」的立場。

### 8.2 原文獵捕查詢的邏輯（本教材只述邏輯，不轉錄查詢）

原文提供五段 Defender XDR 獵捕查詢，偵測邏輯如下：

| # | 偵測邏輯 | 門檻 | 前提與誤報風險（本教材分析） |
|---|---|---|---|
| 1 | 應用程式執行環境（PHP、Java、Node、web 伺服器）產生標記化的 shell 批次 | 每主機 15 分鐘內 **至少 5 批** | 前提是框架會對批次加標記（task ID）。**改造版可移除標記，此訊號即失效** |
| 2 | 應用程式執行環境產生**高多樣性指令** | 每主機 1 分鐘內 **至少 20 條不同指令行** | 本篇「行動不經濟」發現的直接應用。合法反例：部署腳本、CI 工作、備份作業 |
| 3 | 自應用程式或 shell 脈絡啟動的讀取／搜尋工具引用憑證、設定或金鑰檔 | 無數量門檻 | 誤報風險中等：設定管理與健康檢查會讀設定檔，需白名單 |
| 4 | Linux 伺服器以 `curl --data-binary @` 上傳至公開通知服務（原文點名 `ntfy.sh`） | 無 | 誤報低，但**覆蓋極窄**：換一個服務即失效 |
| 5 | 指令行引用認證轉送與誘發工具（ntlmrelayx、printerbug、petitpotam、certipy 等） | 無 | 誤報低。**但這是工具名比對，屬最易規避的一層** |

> ［分析］這五段查詢分成兩類，而且課堂上應該讓學員自己分出來：**第 1、2 段是行為式（節奏與多樣性），第 3、4、5 段是特徵式（檔案類型、服務名稱、工具名稱）。**依本篇自身的發現（工具一個月可換、標記可移除），**只有第 2 段的壽命是以行為為基礎的**，其餘四段都有明確的規避路徑。這與[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)「最可靠耐久的訊號是行為」的結論一致。
>
> 必須強調：這五段查詢**原文未提供誤報率、未提供部署驗證資料**，上表的誤報評估是本教材的假說。任何部署前都應在自家環境以歷史資料做基準測試，並準備合法反例清單（CI、部署、備份、健康檢查）。不要以「低誤報」或「可直接部署」描述這些規則。

### 8.3 防線缺口（本教材分析）

| 缺口 | 說明 |
|---|---|
| **偵測到處置的時間預算** | 行動全程數小時、第 7 分鐘觸及資料。原文自承部分首次告警晚於行動開始。這意味著**人工審核式的告警處理流程在此結構下無法達標**，但原文**未提供任何自動化控制的成效數字** |
| **出口封鎖的不完整性** | 直接外連失敗後改建內部中繼；另有兩種不新建通道的外送方式（公開 webhook、應用程式回應路徑）。原文明說「Blocking direct egress is not enough on its own」，但**未說明該如何完整覆蓋** |
| **模型層完全不可見** | 未揭露任何模型供應商、API 使用情形或提示內容。因此**無法評估平台側處置對本案是否有效**，也無法估計成本或規模 |
| **七起入侵無指標** | 無法回溯獵捕，只能靠行為式查詢，而行為式查詢的門檻**未經公開驗證** |
| **欺敵成效仍無數字** | 本篇與前兩篇一致建議 honeytoken 與誘餌主機，**三篇皆未給任何成效量測** |
| **冗餘訊號的耐久性未評估** | 「重複率高」是當期有效的訊號，原文未討論框架加入去重後會如何 |
| **歸因完全空白** | 無行為者、無國別、無時間跨度宣告。這限制了任何戰略層的運用 |

## 9. 第三方驗證與外部來源

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Microsoft Security Blog（原文） | https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/ | 2026-12-01 | **一手來源**。微軟自家遙測與基礎設施觀察 |
| 微軟《What defenders need to know about ARTEX》 | https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/ | 2026-11-25 | **同機構前作**，非獨立。提供 ARTEX 與 CyberStrikeAI 商業化的背景（本篇原文未引用該關聯），見[本課程教材](microsoft-2026-11-artex-defender-guide.html) |
| GTIG《Agentic Threat Activity Crosses a Significant Threshold》 | https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold | 2026-11-16 | **不同機構、獨立遙測**。對「是否已達全自主」作出**相反方向**的宣告，可作為對照而非佐證，見[本課程教材](gtig-2026-11-agentic-threshold.html) |

**單一來源情報判定：本篇是單一來源情報。**錨點 ISP 案例、七起相關入侵、所有時間量測與基礎設施關聯，**全部只有微軟一家的遙測**，本教材未取得任何獨立鑑識、受害者自述或第三方重現。GTIG 與微軟前作在**趨勢層面**提供同向的背景（代理式框架在擴散、節奏在壓縮），但**沒有任何外部來源驗證本篇的任何具體事件**。

> ［分析］本次整理期間另有兩份相關的政府文件在公開報導中被提及（美國 CISA 2026-11-30 的 agentic offensive frameworks 警訊、FBI IC3 於 2026-12 初的公告），本教材**因無法取得官方原文而不予採用**，詳見第 12 節。**不以媒體轉述替代原文**是本模組的硬性規範：三家媒體轉述同一份未取得的原文，仍然是零個可驗證來源。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **AI 參與度是分級的，不是二元的。**本篇在同一篇文章裡使用「could have」、「may have」、「strongly suggests」三級措辭，並明確否認全自主。要求學員能把任何一篇 AI 威脅報告的主張按此梯度分類。
2. **速度與隱匿可以互相抵銷。**代理在局部適應良好、在全局浪費，淨結果是足跡變大。這推翻「AI 讓攻擊更難偵測」的直覺，並直接指出偵測工程的著力點（節奏與多樣性門檻）。
3. **工具層歸因的壽命以週計，基礎設施層較耐久。**同一組基礎設施一個月內換掉整套工具，是以工具為核心的情報產品失效的實證。
4. **兩種遙測的盲區不重疊。**平台側（主報告）看得到模型與提示、看不到受害端；端點側（本篇）看得到指令與時序、看不到模型。單靠任一側都無法回答完整問題。
5. **偵測不應等待 AI 參與的證明。**原文自己把這個判斷從偵測決策路徑上移除，這是本篇最具操作價值的一句方針。

### 10.2 課堂討論題

1. 原文說「證據不足以證明完全自主」，GTIG 11-16 的報告則宣告觀察到**無人介入**的漏洞發現到利用。**兩份報告矛盾嗎？**如果不矛盾，一個組織在威脅評估中該採用哪一個基準，為什麼？
2. 「診斷連線受阻並在數分鐘內建出替代路徑，其速度強烈指向 AI 編排」。請為這條推論**設計一個反例**：什麼樣的非 AI 作業方式會產生相同的時間特徵？如果反例成立，這條推論該降到哪一級？
3. 本篇觀察到行動「不經濟」、足跡更大。假設你是攻擊方的工程師，要在不犧牲速度的前提下縮小足跡，你會改什麼？**你的改法會讓原文第 1、2 段獵捕查詢各失效到什麼程度？**
4. 七起相關入侵的受害者包含政府與國家級鐵路運輸，但原文未作任何歸因，連「疑似國家級」都沒寫。這是**過度保守還是恰當**？如果你是撰稿分析師，在什麼條件下你會願意寫出定性？
5. 微軟承認「部分首次告警晚於行動開始」。在一個 7 分鐘就觸及訂戶資料的時間結構下，**自動化控制（自動隔離、自動撤銷憑證）的誤殺風險與延遲處置的風險該如何權衡**？誰有權做這個決定？
6. 本篇的運用者先用 CyberStrikeAI、後換改造版 ARTEX，而[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)記載同一家中國公司同時販售這兩套工具的商業版。**在原文沒有提到這個關聯的情況下，分析師可以在自己的報告裡提出這條線嗎？**要標註成什麼狀態？

### 10.3 桌面演練建議

**演練一：措辭分級（60 分鐘，不需任何工具）**
發給學員本篇第 3.3 節的七段原文措辭，**移除階段標籤**，要求依推斷強度排序並說明理由。再發[首見全自動漏洞利用管線](gtig-2026-11-agentic-threshold.html)與[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)的對應段落，請學員把三篇的主張放進同一個梯度。產出：一頁「AI 參與度主張分級表」，可直接用於本單位的情報審稿。

**演練二：時間預算推演（90 分鐘，桌面推演，不執行任何攻擊操作）**
給定本篇的時間結構（第 7 分鐘觸及資料、13 分鐘跨三台主機、全程數小時），要求小組回答：我們的告警在第幾分鐘會出現？誰在幾分鐘內會看到？誰有權隔離？憑證輪替需要幾分鐘？產出：一張自家環境的端到端時間表，並標出**無法在資料外洩前完成的環節**。此演練不涉及任何攻擊技術，只盤點自家流程。

**演練三：獵捕查詢的合法反例清單（60 分鐘）**
以本篇第 8.2 節的第 1、2 段偵測邏輯為題，要求學員**不寫查詢**，只列出自家環境中會自然產生「應用程式執行環境大量不同指令」的合法作業（CI、部署、備份、健康檢查、排程報表）。產出：部署前必須先白名單化的清單。這個演練的目的是讓學員親身體會**為什麼不能宣稱一條未實測的規則低誤報**。

### 10.4 對台灣的意涵

本篇**未揭露任何受害者的國別**，因此**不能據此主張任何針對台灣的活動**。以下為結構性推論（本教材分析），不是原文陳述：

1. **受害者輪廓與台灣的高暴露面高度重合。**ISP、電信與支付、國家級鐵路運輸、共享主機商、大學，這五類在台灣都屬於**對外服務介面多、應用程式老舊比例高、且集中度高**的領域。本篇的入侵起點全部是**對外應用程式**，不是釣魚或供應鏈，這對台灣的含意很直接：**對外應用程式與其相依套件的清點與修補，優先度高於多數 AI 專屬防護措施**（原文第一條緩解建議亦然）。
2. **「數小時」的時間結構對台灣多數 SOC 是結構性挑戰。**委外監控、分層通報、跨機關協調的流程設計多以「小時到天」為單位。本篇的時間結構要求**分鐘級的自動化控制授權**，這是流程與權責問題，不是工具採購問題。
3. **本篇的受害者類型與主報告的台灣相關案例互補。**主報告中直接點名台灣的是監控與武器模擬類案例（[GTG-14020 宗教事務情報](../03-surveillance/GTG-14020-religious-affairs-taiwan-church.html)、[GTG-14022 輿情監控](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html)、[GTG-17002 電子戰／防空壓制](../04-weapons/GTG-17002-ew-sead-taiwan.html)），關注的是**資料與情報的取得**；本篇關注的是**基礎服務的入侵路徑**。兩者在威脅模型上是上下游關係：訂戶記錄、通聯資料與運輸系統正是監控與鎖定所需的上游資料源。建議在台灣場次中把這兩層併講。
4. **可立即執行的動作有三項，且都不需採購：**（一）盤點對外應用程式與其執行身分權限（原文：least-privileged service accounts）；（二）建立「應用程式執行環境產生 shell」的告警並**預先決定誰能在分鐘級隔離**；（三）盤點出口路徑，把公開通知服務與 webhook 服務納入出站監控範圍。

## 11. 關鍵原文引文

1. 「Microsoft assesses that AI capabilities assisted portions of the operation.」
   （微軟評估 AI 能力協助了本次行動的部分環節。）
2. 「the evidence does not establish complete autonomy or a continuous end-to-end command-and-control session」
   （證據不足以證明完全自主，也不足以證明存在一條連續的端到端命令與控制工作階段。）
3. 「the speed at which the operation diagnosed it and built a workaround strongly suggests AI-assisted orchestration」
   （該行動診斷此問題並建出替代方案的速度，強烈指向 AI 輔助的編排。）
4. 「although the sequence does not show that AI caused every timing pattern or selected every action」
   （雖然該序列並未顯示 AI 造成了每一個時間特徵，或選擇了每一個動作。）
5. 「CyberStrikeAI is an AI-native platform built for authorized penetration testing.」「It can be self-hosted, and an operator interacts with it through a web console.」
   （CyberStrikeAI 是一個為授權滲透測試而建的 AI 原生平台。它可自行託管，運用者透過 web 主控台與之互動。）
6. 「Because ARTEX has been used by multiple unrelated actors, this change does not by itself link the operation to previously reported ARTEX activity.」
   （由於 ARTEX 已被多個互不相關的行為者使用，此一更換本身並不足以把本行動連結到先前通報的 ARTEX 活動。）
7. 「The operation adapted effectively at the task level, but the observed activity was not consistently economical.」「The combination of rapid adaptation and duplicated effort produced a larger behavioural footprint.」
   （該行動在任務層面有效地適應，但所觀察到的活動並非一貫地經濟。快速適應與重複工作的結合，產生了更大的行為足跡。）
8. 「These similarities establish breadth of operating pattern, not common attribution, or a single campaign.」
   （這些相似性建立的是操作樣態的廣度，而非共同歸因，也不是單一行動。）
9. 「Detection and response should focus on suspicious behavior without waiting for proof of AI involvement.」
   （偵測與應變應聚焦於可疑行為，不必等待 AI 參與的證明。）
10. 「Removing a shell does not invalidate access material that was already exposed.」「Blocking direct egress is not enough on its own」
    （移除一個 shell 不會使已經外洩的存取素材失效。單靠阻擋直接出口並不足夠。）

> 出處說明：以上十條均出自原文正文；該部落格無頁碼，第 5 條出自 CyberStrikeAI 的定性段落，第 6 條出自工具更換段落，第 7 條出自作業效率段落，第 8 條出自七起相關入侵段落，第 9 與第 10 條出自偵測與緩解指引。

## 12. 未能驗證之處與研究限制

1. **本篇是單一來源情報。**所有事件、時間量測與基礎設施關聯只有微軟一家遙測。本教材未取得任何獨立鑑識、受害者自述或第三方重現。
2. **AI 參與在每一個階段都是推斷。**原文自己明說遙測不顯示每次改動由人或模型決定。本教材不把任何階段升級為確證。
3. **模型層完全未知。**未揭露供應商、模型、API 使用方式、提示內容、成本或請求量。因此無法與主報告的平台側證據做任何量化對照。
4. **受害者資訊全部未揭露。**ISP 與七起入侵的身分、國別、規模、受影響資料量皆無。第 10.4 節的台灣相關推論因此只能是結構性推論。
5. **七起相關入侵無指標、無時間、無歸因。**不能用於回溯獵捕，也不能用於估算規模或市占。
6. **CyberStrikeAI 與 ARTEX 的商業關聯未在本篇原文出現。**[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)記載 ThreatBook（微步在线）在 2026-11 主張擁有 ARTEX 並販售 CyberStrikeAI Enterprise Edition；本篇的運用者先後使用這兩套工具。**此關聯為兩篇併讀所生的疑問，本篇原文未提及，亦未經任何來源確認**，標為待查。本教材未取得 CyberStrikeAI 或 ThreatBook 的任何原始文件。
7. **「Hounded」無任何樣本資料。**改名、改造的程度、是否公開流通，全部未知。
8. **兩份相關政府文件未能取得原文。**本次整理期間，公開報導提及美國 CISA 於 2026-11-30 發布 agentic offensive frameworks 警訊（報導指其點名 ARTEX、Cairn、PentAGI、HexStrike、CyberStrikeAI），以及 FBI IC3 於 2026-12 初發布相關公告。**本教材執行環境的網路政策不允許連線 cisa.gov 與 ic3.gov，無法取得官方原文，故一律不予採用、不予引用**，僅在此記錄為後續補做的候選。媒體轉述不能替代原文。
9. **第 5 節的偵測構想、第 8.2 節的誤報評估、第 8.3 節的缺口分析、第 10 節的教學設計均為本教材分析**，未經實測，屬假說。部署前須在自家環境以歷史資料建立基準並準備合法反例清單。
10. **核對範圍與日期：**來源發布日 2026-12-01；本教材核對日 2026-12-07，核對對象為該篇官方原文全文（含三張圖的圖說、IOC 表、ATT&CK 清單、獵捕查詢邏輯、緩解指引）。**未逐項複核**：微軟前作與 GTIG 報告的細節（僅引用本課程既有教材的記載）、本篇發布後是否有更新或勘誤。原文的獵捕查詢全文本教材只閱讀其邏輯，未逐字保存。
