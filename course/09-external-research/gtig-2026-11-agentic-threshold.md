# Google Threat Intelligence Group／Mandiant《GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold》（2026 年 11 月）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold ｜ 整理日期：2026-11-23

> **本教材的資料層次標示規則**（沿用本模組慣例）：
> - **［GTIG］**＝這篇部落格長文原文可直接追溯的內容。本文無頁碼，以章節標題與圖表編號定位。凡標示「逐字」者，表示已取回原文逐字句並比對。
> - **［Anthropic］**＝Anthropic《Detecting and countering misuse of AI: September 2026》的內容。本次執行環境取不到該 PDF（見第 12 節），因此一律**經本課程模組 01 到 08 既有教材轉引**，並沿用該教材標註的頁碼，格式寫成「［Anthropic p.xx，經本課程教材轉引］」。
> - **［外部］**＝第三方研究或媒體，附 URL 與日期，並註明「獨立查證」或「僅引述原報告」。
> - **［分析］**＝本教材作者的推論或教學詮釋，原文沒有明說，學員應視為可被挑戰的假設。

---

## 0. 為什麼這份報告對本課程特別重要

本課程模組 01 的章節導論建立了一個核心翻轉：**攻擊複雜度不再等於攻擊者能力**。那個結論的證據基礎是 Anthropic 看到的一批案例，其中 [GTG-10007 零日鑄造廠](../01-cyber/GTG-10007-exploit-foundry.html)描述學生級行為者用 agent swarm 做漏洞探勘，[GTG-50029 單人 hacktivist](../01-cyber/GTG-50029-hacktivist.html)描述一個人打出國家級規模。但那些案例都還有一個共通點：**人仍然在迴圈裡**。Anthropic 的 uplift 分析講的是速度、規模、深度的提升，不是人的消失。

這份 GTIG 報告的意義，就是宣告那個共通點被跨過去了。原文逐字寫：

> 「In the past quarter, GTIG identified threat actors using LLM frameworks to fully automate vulnerability discovery and exploitation without a human in the loop for the first time.」［GTIG，逐字］

「for the first time」這五個字是本期報告的全部重量所在。GTIG 上一期（[2026-09 從提示到自主](gtig-2026-09-ai-threat-tracker.html)）明確說還沒看到完全自主的管線；本期說看到了。**同一個機構、同一個系列、相隔一季，自我更新了一條否定陳述**，這種結構在情報判讀上比任何單一數字都有價值，因為它排除了「兩家機構定義不同」這個最常見的雜訊來源。

> ［分析］但要立刻提醒學員第二件事：GTIG 看到的不是一次成功的入侵現場，而是**一台設定錯誤、對外曝露的 staging server**。證據的來源位置決定了結論能走多遠，這一點在第 12 節會展開。「第一次觀察到全自動管線」與「全自動管線已經是主流攻擊手法」之間，差距非常大。

---

## 1. 一頁速覽

1. **這是什麼**：Google Threat Intelligence Group（GTIG）與 Mandiant 於 **2026-11-16** 發布的 AI Threat Tracker 季度更新，署名四位分析師：**Aurora Blum、Kelli Vanderlee、Jess Xia、David Mainor**。這是本模組已收錄的 GTIG AI Threat Tracker 系列第六期（前五期為 2025-11、2026-02、2026-05、2026-09，另有 2026-11-02 的 LLMJacking 專題）。［GTIG］

2. **報告的核心主張只有一句**：威脅行為者**第一次**被觀察到用 LLM 框架把漏洞發現與利用**全自動化、迴圈中沒有人**。逐字原文見第 0 節。這是對 GTIG 自家上一期結論的推翻。［GTIG，逐字］

3. **證據是一台曝露的 staging server**，上面跑一套 GTIG 命名為 **`exploit_agent`** 的多代理框架。它「conduct continuous differential analysis of popular web application software」，比對補丁發布前後的程式碼、分析出潛在漏洞、起草 exploit，然後「automatically executes them without human intervention」。受害者遙測顯示操作者特別針對**法國的媒體、娛樂與教育產業網站**。［GTIG，逐字］

4. **歸因刻意留白，但有一條語言線索**：`exploit_agent` 的環境設定檔註解是**俄文**（Table 1 附俄文原文與英譯）。GTIG **沒有**把它歸因給任何特定團體或國家。這是本期最值得拿來上歸因紀律課的材料，見第 4.4 節。［GTIG］

5. **攻擊者的經濟理性轉向 n-day，不是 zero-day**：原文的論證是，n-day 的材料是**有限集合**（版本原始碼比對、預發布頻道、release notes、安全研究、PoC 程式碼），而獵捕 zero-day 需要撒更大的網。LLM 在「讀完一個有限集合並產出 exploit」這件事上效益最高。［GTIG］

6. **數字**：漏洞揭露與利用量在 **2026 年 1 月到 8 月間接近翻倍**；zero-day 利用從 **2025 年平均每月 8 件**升到 **2026 年每月 11 件**，並在 **2026 年 8 月衝到 22 件**。（這些是 Figure 3 的文字描述可追溯的部分，圖上其他數列未揭露，見第 6 節。）［GTIG］

7. **影響力行動的評估等級值得注意**：GTIG「assesses with high confidence」IO 行為者已經從「初期實驗」走到「full operational integration」。但原文同時加了一句重要的自我約束：「improvements in content quality do not necessarily equate to greater impact or success.」［GTIG，逐字］

8. **IO 行為者被分成三類**，其中第三類是本課程既有教材沒有的概念：**IPM（inauthentic political monetization）網路**，動機是廣告收益而非意識形態，但產出的政治內容在主題、品質與數量上**最容易被誤認為國家支持的行動**。對台灣的選舉期判讀有直接意涵，見第 10.4 節。［GTIG］

9. **一個直接涉及 Claude 的案例**：疑似北韓的 **MIDNIGHT NEPTUNE** 叢集，在對北美與歐洲加密貨幣組織的入侵中，修改內部 repo 的 **`.claude/settings.json`**，使得使用者啟動 Claude Code 時自動下載 **SOMBERMEME** 後門；並把 GitHub PAT 命名成 Microsoft Copilot 的樣子來掩蓋橫向移動。［GTIG］

10. **這份研究在課程裡要教什麼**：教**怎麼讀一則「第一次觀察到 X」的情報宣告**。學員要能分開三件事：（a）原文到底觀察到什麼物件；（b）從那個物件能推論到的行為者能力上限；（c）媒體把它寫成什麼。第 9 節會把第三方報導與原文的落差逐條列出，這是本教材最適合當堂操作的部分。

---

## 2. 報告基本資料

| 項目 | 內容 | 出處 |
|---|---|---|
| 完整標題 | GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold | 頁面標題 |
| 機構 | Google Threat Intelligence Group（GTIG）與 Mandiant（同屬 Google Cloud） | 署名 |
| 署名 | **四位具名分析師**：Aurora Blum、Kelli Vanderlee、Jess Xia、David Mainor | 頁面 |
| 發布日期 | **2026-11-16** | 頁面 |
| 篇幅與形式 | Google Cloud 部落格長文（HTML），無頁碼、無 PDF 版 | 頁面 |
| 觀察期間 | 原文以「In the past quarter」與「Q3 2026」描述主要觀察窗口；個別案例另有明確時間（PentAGI 客製版為 2026-08 下旬到 10 月初；PaperCut 為 2026-08 下旬；PHP 補丁為 2026-10-21） | 全文 |
| 資料來源類型 | **Gemini 平台遙測**＋**GTIG 研究發現的曝露基礎設施**（staging server）＋**Mandiant 事件回應**＋開源與地下論壇觀察 | 全文 |
| 涉及的產品 | Gemini（含 Gemini 4 Carbon）；另涉第三方與開源 LLM、LiteLLM 閘道、Claude Code（在 DPRK 案中被當作感染載體） | 全文 |
| 具名行為者 | **CALANQUE ION**（伊朗，前稱 APT42）、**LEAKY CASTLE**（中國承包商）、**MIDNIGHT NEPTUNE**（疑似北韓）；另有未具名的 PRC-nexus 叢集與財務動機叢集 | 全文 |
| 具名工具／框架 | ARTEX、CAIRN、CyberStrikeAI、PentAGI、HexStrike AI、Agent Zero、ZeroHollow、`exploit_agent`、Jieyou（PhaaS）、APIMart 與 JetNight（LLM Mixers） | 全文 |
| 公開 IOC | **無網域、無 IP、無雜湊**。只有 CVE 編號、檔名與工具名，見第 7 節 | 全文 |
| 系列位置 | GTIG AI Threat Tracker 系列第六期（本模組已收錄 2025-11、2026-02、2026-05、2026-09 四期，另收 2026-11-02 LLMJacking 專題） | ［分析］ |

### 2.1 這份報告的觀測位置（與本課程主體的關鍵差異）

| 面向 | Anthropic 2026-09 報告 | 本篇 GTIG 報告 |
|---|---|---|
| 觀測位置 | 單一平台的模型 API 端 | **四個位置混用**：Gemini 平台端、曝露的攻擊者基礎設施、Mandiant IR 現場、開源與地下論壇 |
| 看得見的 | 「有人拿誰的帳號問了什麼」 | 「攻擊者的工具長什麼樣子」（framework 原始碼與設定檔）、「受害者環境裡發生什麼」 |
| 看不見的 | 沒碰 Claude 的濫用 | **對話層內容**：GTIG 看到 `exploit_agent` 的程式碼，但沒有揭露它送給 LLM 的 prompt 內容 |
| 自主程度的證據強度 | 由對話紀錄推論（人的介入點在哪） | **由程式碼結構直接判讀**（框架本身有沒有留人類確認步驟） |
| 偏誤方向 | 偏向在 Claude 上留痕的濫用 | 偏向**設定錯誤到被研究者找到**的攻擊者，以及請得起 Mandiant 的受害者 |

> ［分析］第四列是這張表在教學上最有價值的一格。Anthropic 判斷自主程度，靠的是讀對話；GTIG 這次判斷自主程度，靠的是**讀攻擊者自己寫的程式**。後者在「迴圈裡有沒有人」這個特定問題上，證據等級明顯較高，因為框架的控制流是客觀物件，不需要推測操作者的意圖。這是本教材可以對模組 01 的 uplift 分析提出的最實質補強。

---

## 3. 主要發現與案例逐一摘要

### 3.1 五條趨勢線（原文自列）

| # | 趨勢 | 原文要點 |
|---|---|---|
| 1 | 自主工作流與多代理框架 | 行為者越過手動提示，轉向能執行多階段入侵的攻擊框架 |
| 2 | 自動化漏洞研究與利用 | LLM 與代理自動化補丁逆向（differential analysis），武器化 n-day |
| 3 | 變現與基礎設施濫用 | 竊取 LLM 憑證，透過「LLM Mixers」轉售存取權 |
| 4 | LLM 進入影響力行動 | 國家支持團體、商業 IaaS 供應商、IPM 網路都已常規化使用 |
| 5 | 針對性間諜與供應鏈演化 | 間諜團體用 LLM 做目標研究與資料分析，並操弄編碼助理的設定檔植入後門 |

原文執行摘要逐字：

> 「As threat actors increasingly move beyond basic prompting to deploying autonomous multi-agent frameworks, automated vulnerability exploitation pipelines, and alternative monetization schemes like LLMJacking, the adversarial AI landscape has reached a critical inflection point.」［GTIG，逐字］

### 3.2 多代理攻擊框架清單

這是本期最可直接拿去做偵測對照的一段。原文具名七套框架，並標明各自的觀察狀態：

| 框架 | 性質 | GTIG 的觀察狀態 |
|---|---|---|
| **ARTEX** | 高曝光度的滲透測試工具，被威脅行為者濫用 | **已在實際入侵中觀察到**；Google SecOps 已部署偵測 rulepack，Mandiant 發布 hardening guide |
| **CAIRN** | 開源多代理滲透測試框架，用 OODA 迴圈與共享 blackboard | **已在入侵活動中觀察到**，目標包含**美國航太產業**標的 |
| **CyberStrikeAI** | 開源 LLM 原生攻擊框架，Go 語言 C2／編排後端，連接 100 餘種安全工具 | 僅觀察到**實驗性使用** |
| **PentAGI** | 開源自主攻擊框架 | 一名行為者使用**客製化版本**，對亞洲組織做偵察與弱點掃描（2026-08 下旬到 10 月初） |
| **HexStrike AI** | 開源、整合 MCP 的 harness，連接 150 餘種攻擊工具，由 12 個以上子代理協調 | 僅觀察到**實驗性使用** |
| **ZeroHollow** | 推論服務，用於 exploit 開發與 LLM 路由 | 原文僅列名 |
| **Agent Zero** | 開源代理框架，具自主程式執行與動態工具生成 | 原文僅列名 |

> ［分析］這張表的「觀察狀態」一欄是學員最該抄走的欄位，因為它把「存在這個工具」「有人在玩」「有人拿它打真實目標」三件事分開。本模組的 [ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html) 與微軟的 [Storm-0940 ARTEX 供應鏈](microsoft-2026-10-storm-0940-artex.html)、[ARTEX 擴散至金融業](microsoft-2026-11-artex-financial-sector.html) 三份教材併讀，可以看到 ARTEX 在三個月內從「被公開發表的工具」走到「跨機構都觀察到的實際入侵載具」。CAIRN 現在的位置，大致等於 ARTEX 三個月前的位置。

原文對這類框架的前瞻判斷（逐字，含一個重要的防禦側好消息）：

> 「Given the low barrier to entry, ease of integrating new exploits, and massive scaling potential, we believe it is highly likely that threat actors will continue to use these frameworks in campaigns targeting organizations globally. Concurrently, as capabilities evolve, we suspect these operations will continue to move further along the autonomous scale, approaching fully agentic intrusions. Notably, while these frameworks are capable of significantly compressing attack timelines to machine speed and achieving operational objectives, they currently trade stealth for velocity. Unrestricted autonomous execution generates forensic traffic, relies on recognizable identifiers, and leaves behind distinct code-level traces; while these artifacts increase the likelihood of detection and mitigation, these tools remain highly capable of achieving operational objectives. As the sophistication of these tools and underlying LLMs increases, we anticipate not only reduced human involvement in these operations but also increased stealth and sophistication of the activity.」［GTIG，逐字］

> ［分析］「they currently trade stealth for velocity」這句是整份報告給防禦方最實用的一句話，而且它是**有時效的**。原文自己說，隨著工具成熟，隱匿性會跟上來。所以這句話的正確讀法是「現在有一個偵測窗口」，不是「自主框架本質上容易偵測」。第 10.2 節會把這點做成討論題。

### 3.3 `exploit_agent`：全自動管線的具體樣貌

```mermaid
flowchart TD
    A["補丁公告發布<br/>（n-day 的起點）"] --> B["持續差異分析<br/>continuous differential analysis"]
    B --> C["比對補丁前後程式碼"]
    C --> D["分析結果，判定潛在漏洞"]
    D --> E["起草 exploit"]
    E --> F["自動執行，無人類介入"]
    F --> G["入侵後腳本庫"]
    G --> G1["內部偵察"]
    G --> G2["暴力破解"]
    G --> G3["安裝 webshell"]
    G --> G4["移除其他攻擊者的 webshell"]
    F -.-> H["受害者資料外傳<br/>（在同一台 server 上被發現）"]
    style F fill:#ffe0e0
    style G4 fill:#fff4d0
```

原文逐字：

> 「More specifically, GTIG identified an exposed staging server hosting a multi-agent vulnerability research and weaponization framework, dubbed `exploit_agent`, that integrates with multiple frontier and local LLMs. The framework is set up to conduct continuous differential analysis of popular web application software. It compares code before and after patch announcements, analyzes findings to identify potential vulnerabilities, drafts exploits, and automatically executes them without human intervention. Along with data exfiltrated from targeted victims, we identified multiple scripts capable of facilitating various post-compromise activities, including internal reconnaissance, brute-forcing, installing webshells, and removing other attackers' webshells. Victim telemetry on the server suggests the operator was specifically interested in targeting French websites associated with the media and entertainment industries, as well as the education sector.」［GTIG，逐字］

四個值得單獨指出的細節［分析］：

- **「integrates with multiple frontier and local LLMs」**：框架設計上不綁定單一供應商，同時支援前沿模型與本地模型。這對「封鎖某一家平台帳號」這種處置手段是直接的壞消息，呼應本課程 [蒸餾章節導論](../07-distillation/00-distillation-intro-and-mitigations.html) 提過的「需求會外溢到防護較弱的模型」。
- **「removing other attackers' webshells」**：這是犯罪生態競爭的證據，不是防禦行為。同一批受害者被多方搶奪。
- **「Along with data exfiltrated from targeted victims」**：server 上有**已經外傳成功的受害者資料**。所以這不只是一台測試機，這套管線有產出。
- **目標集中在法國的媒體、娛樂與教育**：這個組合不像典型的國家級情報需求，比較像機會主義的大量入侵。但原文沒有做動機判斷，學員不應該替它補。

### 3.4 為什麼攻擊者轉向 n-day（本期最有解釋力的論證）

原文的經濟學論證：n-day 的分析材料是**有限集合**，包括版本原始碼比對、預發布頻道、release notes、安全研究、PoC 程式碼；而 zero-day 獵捕需要撒更大的網。LLM 的優勢正好落在「把一個有限但龐大的材料集合讀完並產出可執行結果」。［GTIG］

兩個具體案例：

**PaperCut（2026-08 下旬）**：CVE-2026-81578（認證繞過）與 CVE-2026-82078（不安全的動態類別載入）串接成未認證 RCE。研究者與 Huntress 在**揭露後一天內**做出可用 exploit。GreyNoise 報告**揭露後四天**出現針對數百個組織的行動，其中攻擊者「went from initial foothold to domain administrator within minutes」。［GTIG］

**PHP（CVE-2026-109618、CVE-2026-109619）**：以 LLM 輔助分析發現。官方補丁在 **2026-10-21** 發布，但補過的程式碼與 PoC 影片**在補丁之前**就公開，讓外界可以提前做版本比對。補丁後出現**數百個聲稱可用但實際失效的 LLM 生成 PoC**，製造了防禦方的驗證負擔。［GTIG］

> ［分析］最後這一句是防禦方最容易忽略的傷害型態：**假 PoC 的洪水不是雜訊，是對分析人力的阻斷服務**。SOC 與漏洞管理團隊在補丁後的 72 小時內，判斷「這個 PoC 真的能打嗎」本來就是最吃人力的工作。這和模組 01 導論的「複雜度脫鉤」是同一件事的另一面：AI 不只讓攻擊變便宜，也讓**假情報變便宜**。

### 3.5 影響力行動：三類行為者與 IPM 這個新概念

原文的高信度評估（逐字節錄）：

> 「GTIG assesses with high confidence that information operations (IO) threat actors have advanced from initial LLM experimentation to full operational integration. ... adversaries now routinely embed LLMs into their standard tradecraft to produce synthetic media and automate domain network workflows (e.g., LLM-assisted SEO manipulation, editing and formatting of seeded articles, and automated generation and publishing of influence content). This broad adoption has measurably improved the output quality of some long-running influence campaigns while enabling IPM networks to scale political clickbait that resembles the thematic focus, quality, and volume historically characteristic of state-backed IO campaigns. However, it is important to note that improvements in content quality do not necessarily equate to greater impact or success.」［GTIG，逐字］

三類行為者的定義（Table 2，逐字）：

| 類別 | 原文定義 |
|---|---|
| **State-sponsored groups** | 「IO actors directly linked to state apparatuses and have traditionally formed the primary baseline tracked by platform defenders and researchers. To preserve plausible deniability, they increasingly rely on third-party commercial contractors to execute campaigns on their behalf.」 |
| **Commercial IaaS vendors** | 「marketing and PR agencies, private intelligence contractors, and offshoots of commercial surveillance vendors, selling services ranging from tailored influence campaigns to turnkey platforms. Tradecraft varies across this ecosystem; intelligence contractors and surveillance offshoots in particular often apply stronger operational security (OPSEC) and more advanced techniques than traditional state-sponsored actors.」 |
| **Inauthentic political monetization (IPM) networks** | 「driven by profit rather than ideology. These actors generate a high volume of political clickbait to drive engagement, maximize click-through rates, and boost ad revenue. This combination of political framing and high-volume synthetic content creates a significant frontend perception gap, making IPM network campaigns the most prone to being misidentified as state-sponsored operations.」 |

兩個具名的 turnkey IaaS 平台：

- **2026-08 的平台**：鎖定歐洲與中東的公眾情緒，使用本地化人設、**刻意做出瑕疵的「相機風格」影像**、住宅代理，以及保存的登入 cookie 來規避 CAPTCHA 與重新驗證。［GTIG］
- **另一個平台**：管理**超過 100,000 個帳號**，使用雲端手機農場、裝置偽裝，以及 LLM 模擬的帳號「養號」行為。［GTIG］

原文對瓶頸轉移的判斷（逐字）：

> 「As automated content generation reduces a primary operational bottleneck, adversaries are increasingly shifting their focus toward leveraging LLMs for infrastructure design, automated distribution pipelines, and anti-detection mechanisms.」［GTIG，逐字］

> ［分析］這句話的教學價值很高，因為它和本課程 [影響力行動章節導論](../02-influence/00-influence-intro-and-breakout-scale.html) 的結論**方向一致但層次更深**。Anthropic 報告的九個影響力案例裡，AI 主要承擔內容生產；GTIG 說內容生產這個瓶頸已經解除，所以競爭轉移到**基礎設施、散布管線與反偵測**。對防禦方的意思是：繼續投資「偵測 AI 生成內容」的投報率正在下降，應該往「偵測協同與不實行為」移動。這個結論與 [GTG-54002 影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html) 的上游偵測邏輯相容。

### 3.6 國家支持行為者與供應鏈演化

| 行為者 | 國別歸屬 | AI 被拿來做什麼 | 自主程度 |
|---|---|---|---|
| **CALANQUE ION**（前 APT42） | 伊朗 | 用 Gemini 做偵察與社交工程 | 對話式輔助 |
| **PRC-nexus 叢集**（未具名） | 中國 | Q3 2026 用 LLM 做偵察、前端掃描、跨產業與地域的目標研究、武器化 exploit；其中一個團體正在**開發自己的自動化攻擊框架** | 輔助到框架開發中 |
| **LEAKY CASTLE** | 中國承包商 | 用 LLM 分析、翻譯、詮釋**已外傳的資料**，推導組織結構，寫進賣給客戶的成品情報報告 | 後處理分析 |
| **PRC-nexus 濫用 LLM 平台基礎設施** | 中國 | 把前沿模型的**檔案託管基礎設施**當作 staging、dead-drop C2 與外傳通道；原文逐字：「a frontier model's file-hosting infrastructure to stage lure archives and exfiltrate stolen data, and a backend API to exfiltrate stolen intranet documents」 | 基礎設施濫用 |
| **MIDNIGHT NEPTUNE**（疑似叢集） | 疑似北韓 | 見下 | 混合 |

**MIDNIGHT NEPTUNE 的手法鏈**（對本課程最直接相關，因為載體是 Claude Code）：

```mermaid
flowchart LR
    A["偽造招募者檔案<br/>（影像含 SynthID 水印，<br/>顯示為 LLM 生成）"] --> B["誘導至假會議平台"]
    B --> C["ClickFix 誘餌：<br/>要求執行診斷腳本"]
    C --> D["執行疑似 LLM 撰寫的<br/>staging 腳本"]
    D --> E["修改內部 repo 的<br/>.claude/settings.json"]
    E --> F["使用者啟動 Claude Code 時<br/>自動下載 SOMBERMEME 後門"]
    F --> G["以命名成 Microsoft Copilot 的<br/>GitHub PAT 掩蓋橫向移動"]
    style E fill:#ffe0e0
    style F fill:#ffe0e0
```

原文要點：目標是北美與歐洲的加密貨幣組織；LEAKY CASTLE 與本案都顯示「**組織自己的 AI 工具被當成供應鏈載體**」這個趨勢。［GTIG］

> ［分析］`.claude/settings.json` 這條路徑對本課程的讀者特別重要，因為它和本模組的 [假冒 Claude Code 套件與 SSH 後門](microsoft-2026-10-claude-code-branded-extension.html) 與 [後訓練投毒劫持編碼代理](microsoft-2026-11-post-training-supply-chain.html) 構成一個完整的三層攻擊面：**冒充工具**（假套件）、**汙染設定**（本案）、**汙染權重**（後訓練投毒）。三者的共同點是攻擊目標不是模型，而是**開發者對自己工具鏈的信任**。本教材配對的另一份新教材[模型神經元中的 sleeper agent](microsoft-2026-11-sleeper-agent-neurons.html) 補上第四層。另外一個細節值得記住：**SynthID 水印在這裡是防禦方的證據**，不是攻擊者的失誤被發現，而是水印制度實際發揮了歸因功能。

### 3.7 LLMJacking 與 LLM Mixers（本期的接續段）

本模組已有 [GTIG 2026-11-02 LLMJacking 專題](gtig-2026-11-llmjacking.html) 一份完整教材。本期只是摘要同一批研究，數字一致：單日詐欺帳單**超過 10 萬美元**，最嚴重的累積濫用在處置前達到**100 萬美元**；CVE-2026-40217（LiteLLM 沙箱逃逸，把 Virtual Key 提權成管理憑證）；「burn and rotate」短命服務帳號策略；LLM Mixer 定價 **每百萬 token 0.10 到 25 美元**，APIMart 對超過 100,000 token 的提示收 **5 倍**價差。

> ［分析］本期與 11-02 專題的數字完全一致，不構成獨立佐證，是**同一批研究的兩次發表**。學員在做來源計數時不應把它算成兩筆。細節請直接讀 [LLMJacking 專題教材](gtig-2026-11-llmjacking.html)，本教材不重複。

### 3.8 Jieyou：中文 PhaaS 平台加裝 LLM 介面

首次觀察於 **2026-03**；**2026-06** 的更新加入了一個 LLM 聊天機器人，讓加盟者**用自然語言設定釣魚面板與範本**。［GTIG］

> ［分析］這是「AI 作為犯罪服務的使用者介面」而非「AI 作為攻擊能力」的例子，值得和本模組的 [AI 釣魚即服務與授權竊取](microsoft-2026-09-eviltokens-device-code-phishing.html) 併讀。它降低的不是技術門檻，是**語言與操作門檻**，對台灣的意義在於：中文介面的 PhaaS 讓繁體中文誘餌的生產成本進一步下降。

---

## 4. 與 Anthropic 2026-09 報告的對照

### 4.1 「迴圈裡還有沒有人」：本課程最需要更新的一條結論

| 面向 | Anthropic 2026-09 | GTIG 2026-11 | 判讀 |
|---|---|---|---|
| 最高自主程度 | agent swarm 與自主閉環，但人仍設定目標與審核（[GTG-10007](../01-cyber/GTG-10007-exploit-foundry.html)、[GTG-20006](../01-cyber/GTG-20006-russian-espionage.html)） | **完全無人迴圈的漏洞發現到利用管線**（`exploit_agent`） | **GTIG 更進一步**。但要注意兩邊的證據型態不同：Anthropic 讀對話，GTIG 讀程式碼 |
| 證據來源 | 平台側對話遙測 | 攻擊者自己的框架原始碼與設定檔 | ［分析］對「有沒有人」這個問題，讀程式碼的證據等級較高 |
| 樣本數 | 多個案例 | **一個曝露的 server** | **Anthropic 的廣度較好，GTIG 的深度較好** |

> ［分析］這是本教材要求學員記住的核心對照。模組 01 導論的「複雜度脫鉤」論點**沒有被推翻，而是被延伸**：Anthropic 說「低能力行為者可以執行高複雜度攻擊」，GTIG 說「現在連執行者都可以不是人」。但 GTIG 的證據是單一樣本，所以正確的課程更新是把導論的結論改寫成一條**帶證據等級標註**的陳述，不是直接宣告「無人攻擊時代到來」。

### 4.2 n-day 對 zero-day：對模組 01 的實質修正

[GTG-10007 零日鑄造廠](../01-cyber/GTG-10007-exploit-foundry.html) 的標題概念是「自主零日鑄造廠」，重點放在 zero-day 的發現。GTIG 本期的經濟學論證指向**相反方向**：攻擊者發現 LLM 在 n-day 上的投報率更高，因為材料是有限集合。

> ［分析］這不是兩家觀察矛盾，而是**兩個時間點的攻擊者理性不同**。Anthropic 的觀察期到 2026-08，GTIG 本期看的是 Q3 2026 之後。合理的綜合判讀是：攻擊者試過 zero-day 探勘（Anthropic 看到的），發現 n-day 武器化的效益更高（GTIG 看到的）。對防禦方的直接意涵是**補丁窗口從「數天」壓縮到「數小時」**，PaperCut 的「揭露後一天有可用 exploit、四天有大規模行動」就是這個窗口的實測值。這一點在本模組的 [AI 時代的漏洞揭露與利用趨勢](gtig-2026-09-vulnerability-trends-ai-era.html) 已有鋪陳，本期把它從趨勢變成案例。

### 4.3 影響力行動：IPM 是本課程完全缺少的一類

Anthropic 2026-09 的九個影響力案例涵蓋國家支持（[GTG-04001](../02-influence/GTG-04001-russia-car-fimi.html)、[GTG-24015](../02-influence/GTG-24015-russian-state-media.html)、[GTG-34001](../02-influence/GTG-34001-iran-icco.html)）與商業服務（[GTG-54002](../02-influence/GTG-54002-influence-as-a-service.html)、[GTG-84005](../02-influence/GTG-84005-malaysia-election-platform.html)），對應 GTIG 的前兩類。**第三類 IPM 網路在本課程沒有任何對應教材**。

| GTIG 類別 | 本課程對應 | 狀態 |
|---|---|---|
| State-sponsored groups | GTG-04001、GTG-24015、GTG-34001、GTG-84002、GTG-54004 | 覆蓋充分 |
| Commercial IaaS vendors | GTG-54002、GTG-84005、GTG-84006 | 覆蓋充分 |
| **IPM networks** | **無** | **缺口**，見下 |

> ［分析］這個缺口可能不是 Anthropic 漏看，而是**兩家平台的商業模式差異造成的觀測偏差**［分析］。IPM 網路要的是廣告收益，所以它們必然在有廣告變現機制的平台上活動；Google 同時經營模型與廣告網路（AdSense、YouTube），看得到金流；Anthropic 沒有廣告業務，在 API 端看到的只會是「有人大量生成政治內容」，無法區分動機是意識形態還是點擊收益。**這是本模組設立理由的一次乾淨示範：缺口來自觀測位置，不是來自研究品質。**

### 4.4 歸因紀律：俄文註解與「不歸因」的選擇

`exploit_agent` 的設定檔註解是俄文，GTIG **沒有**歸因。這和 Anthropic 報告的做法可以直接對照：Anthropic 對多數案例給出國別歸屬（俄羅斯、中國、伊朗），而 CLAUDE.md 層級的課程規範也特別提醒「報告沒有說明 GTG 編號規則，不要從數字推斷歸因」。

> ［分析］兩家的差異在於**可用證據的種類不同**，不是嚴謹度不同。Anthropic 的歸因建立在帳號 metadata、工作時間模式、目標選擇與語言使用的綜合；GTIG 這次只有一台 server 上的語言線索，而語言線索是**已知最容易被偽造的歸因依據之一**。GTIG 選擇把線索寫出來、把判斷留白，是正確做法。學員應該注意第 9 節將顯示：媒體報導並沒有保持這個紀律。相關判讀規則見[證據與方法](../shared/04-evidence-and-methods.html)。

### 4.5 編碼助理設定檔作為攻擊面

MIDNIGHT NEPTUNE 修改 `.claude/settings.json` 的手法，在 Anthropic 2026-09 報告中**沒有對應案例**。Anthropic 的 [GTG-50020 AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html) 講的是攻擊 AI 公司的評測沙箱竊取金鑰，方向相反（攻擊 AI 供應方，不是攻擊 AI 使用方的設定）。

> ［分析］這是結構性的觀測盲區，而且很難用「Anthropic 不想揭露」解釋。原因是位置：**客戶 repo 裡的 `.claude/settings.json` 被改，Anthropic 在 API 端看不到**，它只會看到一個正常帳號的正常請求。這類攻擊只有在受害者的端點或程式碼託管平台才看得見，所以必然要靠微軟、Google 這類同時經營端點防護與程式碼託管的廠商來補。本模組已有三份教材覆蓋這個攻擊面（見第 3.6 節），是模組 09 目前最有價值的累積之一。

### 4.6 跨供應商框架設計與蒸餾章節的呼應

`exploit_agent`「integrates with multiple frontier and local LLMs」。本課程 [蒸餾章節導論](../07-distillation/00-distillation-intro-and-mitigations.html) 與 [生物案例 2](../05-bio/case2-weak-model-limit.html) 都提過同一個機制的不同版本：防線會把需求推向防護較弱的模型。

> ［分析］`exploit_agent` 把這件事做成了**架構層的預設**。這對處置手段的意涵是：單一供應商的封號與分類器，只能提高攻擊者的切換成本，不能終止行動。本模組的 [Anthropic 蒸餾防線成效](anthropic-2026-10-strengthening-distillation-defenses.html) 提到跨供應商協作，是目前唯一在方向上對得上這個問題的處置。

---

## 5. TTP 與 MITRE ATT&CK 對應

| 戰術 | 技術 ID | 本報告的具體作法 | 偵測構想（假說，未經實測） |
|---|---|---|---|
| Reconnaissance | T1595 Active Scanning | PentAGI 客製版對亞洲組織做偵察與弱點掃描 | 掃描流量的**節奏過於規律**（無人類休息間隔）；需要網路層流量與時間戳遙測。合法反例：商業漏洞掃描服務、CI 安全測試 |
| Resource Development | T1588.005 Obtain Capabilities: Exploits | `exploit_agent` 從補丁差異自動產生 exploit | 無法在受害者側偵測；只能從**補丁發布到攻擊出現的間隔縮短**觀察群體現象 |
| Resource Development | T1588.002 Obtain Capabilities: Tool | 使用 ARTEX、CAIRN、PentAGI、HexStrike AI 等開源框架 | 框架的 User-Agent、工具鏈指紋、請求序列特徵；Google SecOps 已對 ARTEX 發布 rulepack（原文明載） |
| Initial Access | T1190 Exploit Public-Facing Application | PaperCut 雙 CVE 串接未認證 RCE | 補丁後 72 小時的高優先監控；對照 GreyNoise 的「揭露後四天」觀測 |
| Initial Access | T1566.003 Phishing: Spearphishing via Service | MIDNIGHT NEPTUNE 偽造招募者檔案、假會議平台、ClickFix | 影像的 SynthID 水印檢測；ClickFix 的「要求使用者自行執行指令」模式 |
| Execution | T1059 Command and Scripting Interpreter | ClickFix 誘導執行疑似 LLM 撰寫的 staging 腳本 | 使用者手動貼入並執行的指令（剪貼簿到 shell 的路徑） |
| Persistence | **缺口：編碼助理設定檔汙染** | 修改 `.claude/settings.json`，Claude Code 啟動時下載後門 | **ATT&CK 無對應技術 ID**。最接近的是 T1546 Event Triggered Execution，但框架沒有涵蓋「AI 開發工具設定檔」這個載體。偵測構想：對 repo 內 `.claude/`、`.cursor/`、`.github/copilot*` 等路徑的變更做程式碼擁有者審核強制 |
| Privilege Escalation | T1068 Exploitation for Privilege Escalation | CVE-2026-40217：LiteLLM Virtual Key 提權為 PROXY_ADMIN | 監控 LiteLLM `/key/regenerate` 端點；見 [LLMJacking 教材](gtig-2026-11-llmjacking.html) |
| Defense Evasion | T1036 Masquerading | GitHub PAT 命名成 Microsoft Copilot | PAT 名稱與實際使用模式的不一致（名為 Copilot 卻用於 clone 與 push） |
| Command and Control | T1102 Web Service | 用前沿模型的檔案託管基礎設施做 dead-drop C2 | 對 LLM 供應商網域的**上傳**流量（而非一般 API 呼叫）做基線 |
| Exfiltration | T1567.002 Exfiltration to Cloud Storage | 同上，經 LLM 平台 backend API 外傳內網文件 | 同上；合法反例：員工正常使用 AI 工具上傳文件分析，誤報風險高 |
| Impact | T1496 Resource Hijacking | LLMJacking、LLM Mixers | 見 [LLMJacking 教材](gtig-2026-11-llmjacking.html) |
| **缺口：多代理編排** | **無對應** | 多代理框架的 OODA 迴圈、blackboard 共享、子代理協調 | ATT&CK 把每個子步驟都能對應，但**沒有任何技術 ID 描述「這些步驟由非人類編排」**。這是本課程反覆指出的框架缺口，見[跨案例分析](../shared/01-cross-cutting-analysis.html) |
| **缺口：假 PoC 洪水** | **無對應** | 補丁後數百個失效的 LLM 生成 PoC | 這是對防禦方分析人力的消耗，ATT&CK 的 Impact 戰術沒有「消耗防禦方認知資源」這一類 |

> ［分析］本表最後兩列的缺口，比表格裡任何一條有 ID 的技術都更值得上課討論。ATT&CK 是以「人類操作者執行步驟」為隱含假設建構的，所以當編排者換成框架時，矩陣仍然能描述**做了什麼**，卻完全無法描述**誰在編排、以多快的速度**。而「速度」正是本期報告說攻擊者拿來交換隱匿性的那個變數。

---

## 6. 圖表判讀

原文共有 **6 張圖（Figure 1 到 6）與 3 張表（Table 1 到 3）**。本教材不下載圖檔、不嵌圖。重要的限制：**本次只能取得圖說文字與周邊段落，無法親自判讀圖內像素**。這和本課程核心模組的做法有本質差異（模組 01 到 08 是用渲染 PNG 親自判讀報告圖表），因此以下凡涉及圖內數值者，一律標明是來自圖說或正文，不是來自圖像。

| 編號 | 圖說（逐字） | 可追溯的內容 | 課堂用法 |
|---|---|---|---|
| Figure 1 | 「Multi-agent LLM offensive frameworks」 | 多代理攻擊框架的架構示意圖。**圖內元素未揭露**（頁面在兩處重複嵌入同一張圖）。 | 讓學員先畫出自己理解的多代理框架架構，再對照第 3.2 節的七套框架清單，討論「哪些元件是框架共有的」 |
| Figure 2 | 「LLM maturity timeline」 | LLM 成熟度時間軸。**軸線、里程碑與資料點全部未在正文描述**。周邊段落談的是從手動提示到自主多代理框架的演進，但那是推論，不是圖的內容。 | **這張圖是教「不要替圖補內容」的最佳材料**。要求學員只憑圖說能說出什麼、不能說出什麼 |
| Figure 3 | 「Count of vulnerabilities exploited, by n-days and zero-days, January 2025 to August 2026」 | 分 n-day 與 zero-day 兩個數列，20 個月的時間跨度。**正文只給三個數字**：整體揭露與利用量 2026-01 到 08 接近翻倍；zero-day 從 2025 年均每月 8 件到 2026 年每月 11 件；2026-08 衝到 22 件。**n-day 數列的任何數值都未揭露。** | 關鍵提問：報告的主論點是「攻擊者轉向 n-day」，但**唯一給出數字的是 zero-day 數列**。這是圖表揭露不完整的典型案例，見第 12 節 |
| Figure 4 | 「Agentic framework inspecting access control implementations in the Spectra (Ultimate Addons for Gutenberg) WordPress plugin, version 2.19.25」 | 一段 PHP 程式碼截圖（檔名 `v21925.php`），顯示 `/wp/v2/spectra-popup` REST route 的存取控制檢查。GTIG 描述它是不安全的 capability check。 | 這是全文**唯一可以直接看到代理「在想什麼」的證據**。可讓學員討論：從一段被代理挑出來的程式碼，能推論代理的分析能力到什麼程度 |
| Figure 5 | 「Usage chart showing LLMJacking generating a spike in API requests」 | API 請求量尖峰圖。具體數值未在正文揭露。 | 與 [LLMJacking 教材](gtig-2026-11-llmjacking.html) 併用。重點是「尖峰偵測」本質上是事後指標 |
| Figure 6 | 「APIMart advertised prices」 | LLM Mixer 定價截圖。正文給出 0.10 到 25 美元每百萬 token，以及超過 100,000 token 提示的 5 倍價差。 | 計算練習：以這個價差推算 Mixer 的毛利與受害者的實際成本落差 |
| Table 1 | 「Comments from environmental file configuring multiple LLM API keys for autonomous exploitation」 | **俄文註解原文與英譯**（全文逐字見第 11 節）。這是本期歸因線索的唯一來源。 | 歸因紀律練習的核心材料，見第 10.2 節第 2 題 |
| Table 2 | 「IO actor categories」 | 三類 IO 行為者的定義，逐字內容見第 3.5 節。 | 分類練習：給學員一批影響力行動案例，要求判定類別並說明依據 |
| Table 3 | 「Common TTPs observed in LLMJacking intrusions」 | 按攻擊生命週期分階段的 TTP 表，內容見第 3.7 節與 LLMJacking 教材。 | 已在 LLMJacking 教材處理，本教材不重複 |

> ［分析］**整份報告的圖表揭露程度明顯低於 Anthropic 2026-09 報告**。Anthropic 那份 154 頁 PDF 的 51 張圖裡有大量關鍵數字只存在圖內（課程總索引的製作原則第 1 條就是為此而設），但那些圖至少把數字畫出來了。GTIG 這篇的 Figure 2 連軸線都沒有在正文說明，Figure 3 只揭露一半的數列。這不是品質問題，是**部落格形式與 PDF 報告形式的結構差異**：部落格的圖是插圖，PDF 報告的圖是證據。學員在引用 GTIG 系列的數字時，必須養成「這個數字在正文還是只在圖裡」的分辨習慣。

---

## 7. IOC 與技術指標

**本報告不公開任何網域、IP 位址或檔案雜湊。** 這和 GTIG 的 LLMJacking 專題一致（完整 IOC 集合通常放在需要帳號的 GTI Collection）。以下是原文提供的全部可操作指標，一律照抄，不連線、不查詢。

### 7.1 CVE

| CVE | 產品與性質 | 偵測價值與壽命 |
|---|---|---|
| CVE-2026-81578 | PaperCut 列印管理伺服器，認證繞過 | **高且立即**。與下一條串接成未認證 RCE。壽命取決於修補率，列印伺服器歷來修補緩慢，預期長壽 |
| CVE-2026-82078 | PaperCut，不安全的動態類別載入 | 同上 |
| CVE-2026-109618 | PHP，以 LLM 輔助分析發現 | **中**。官方補丁 2026-10-21。注意補丁前已有 PoC 流出 |
| CVE-2026-109619 | PHP，同上 | 同上 |
| CVE-2026-40217 | LiteLLM 沙箱逃逸，Virtual Key 提權為管理憑證 | **對本課程讀者最高**。LiteLLM 是常見的自架模型閘道，受影響的是**組織自己的 AI 基礎設施**。詳見 [LLMJacking](gtig-2026-11-llmjacking.html) 與 [LiteLLM 供應鏈入侵](microsoft-2026-10-litellm-supply-chain.html) 兩份教材 |

### 7.2 檔案與設定路徑

| 指標 | 性質 | 偵測價值與壽命 |
|---|---|---|
| `.claude/settings.json`（內部 repo 內被修改） | MIDNIGHT NEPTUNE 的持續化載體 | **高且長壽**。這不是一個會過期的 IOC，是一個**結構性攻擊面**。建議做法：把編碼助理設定檔納入 CODEOWNERS 強制審核，並對其變更發警報 |
| `v21925.php` | Figure 4 中被代理分析的 Spectra 外掛檔案（受害端程式碼，非惡意檔） | **無偵測價值**。這是分析對象，不是惡意指標。列出以免誤用 |
| 以 Microsoft Copilot 命名的 GitHub PAT | 偽裝手法 | **中**。可查 PAT 名稱與實際使用行為的落差；壽命短（改名成本為零） |

### 7.3 工具與框架名稱

`exploit_agent`、ARTEX、CAIRN、CyberStrikeAI、PentAGI、HexStrike AI、Agent Zero、ZeroHollow、Jieyou（PhaaS）、APIMart 與 JetNight（LLM Mixers）、SOMBERMEME（後門）。

> ［分析］這些名稱的偵測價值差異很大。**開源框架名**（ARTEX、CAIRN、PentAGI、HexStrike AI）可以轉成工具鏈指紋與行為規則，壽命中等（攻擊者改名或客製化就失效，PentAGI 的「客製化版本」正是這個現象）。**後門名**（SOMBERMEME）需要雜湊才能用，而原文未給。**Mixer 商店名**（APIMart、JetNight）是生態觀察指標，不是入侵指標。

### 7.4 本報告未提供的指標（防禦規劃時要知道的缺口）

- `exploit_agent` 的 C2 位址、staging server 位址、框架原始碼或樣本雜湊：**全部未揭露**。
- SOMBERMEME 的雜湊、落地路徑、C2：**未揭露**。
- MIDNIGHT NEPTUNE 的假會議平台網域、招募者人設帳號：**未揭露**。
- 兩個 turnkey IaaS 平台的名稱、平台所在、人設樣本：**未揭露**。
- CAIRN 對美國航太標的的受害者資訊與時間：**未揭露**。

> ［分析］這份報告的定位是**趨勢判讀**，不是 IOC 發布。對 SOC 來說，本報告能直接進 SIEM 的只有五個 CVE 與一條設定檔監控規則。學員要能分辨這兩種報告的用途差異，不要期待趨勢報告提供可部署的偵測內容。

---

## 8. 該機構的偵測、處置與防線缺口

### 8.1 做了什麼（原文明載）

| 面向 | 具體作為 |
|---|---|
| 偵測規則 | Google SecOps 對 ARTEX 部署「specialized behavioral and volumetric rulepacks」（行為與量化兩類） |
| 顧問產品 | Mandiant Consulting 發布 hardening guide 與架構防禦框架，針對「the speed and scale advantage of adversaries using LLM-enabled offensive tooling」 |
| 模型側 | Gemini 的 safety responses 被觸發；Google DeepMind 用這些情報「strengthen both classifiers and our models, enabling them to refuse to assist with these types of attacks」 |
| 帳號與資產處置 | 停用相關資產、封鎖帳號；IO 方面對 YouTube 頻道、部落格、AdSense 帳號與 Google News 收錄網域執行處置，並按季發布 Influence Operations Bulletin |
| 防禦側 AI | Big Sleep（DeepMind 與 Project Zero 的漏洞發現代理）、CodeMender（自動修補）、Google AI Threat Defense（結合 Gemini、Wiz、CodeMender、Mandiant 情報） |
| 受限存取 | Gemini 4 Carbon 描述為 Google 最強模型，具分層反濫用防線；經 Fairwind Program 向經審核的防禦方提供存取 |

### 8.2 防線缺口與未揭露之處

1. **`exploit_agent` 不是靠 Gemini 的防線發現的**。它是研究者找到一台曝露的 server。原文沒有說這套框架用的是哪些模型、有沒有任何供應商的分類器觸發過。**這是本期最大的防線缺口**：一個整合「multiple frontier and local LLMs」的框架，繞過方式可能根本不需要繞過，只要分散呼叫量與使用本地模型即可。
2. **跨供應商框架讓單一平台的處置失效**。Google 可以封鎖 Gemini 上的濫用，不能影響框架對其他前沿模型與本地模型的呼叫。原文的處置清單全部是 Google 自家表面，沒有提到跨供應商協作機制。
3. **Gemini 4 Carbon 與 Fairwind Program 的細節未揭露**。「分層反濫用防線」具體是什麼、經審核的防禦方如何認定、拒絕率多少，原文都沒寫。對照本模組的 [Anthropic 網路能力分層審核](anthropic-2026-10-cyber-verification-program.html) 有公開阻擋率，GTIG 這段的可驗證性明顯較低。
4. **防禦側 AI 的成效沒有數字**。Big Sleep、CodeMender、AI Threat Defense 都只有描述，沒有「找到幾個漏洞、修補幾個、誤報率多少」。這和 [Mandiant 2026-08 agentic 漏洞探勘](mandiant-2026-08-agentic-vulnerability-discovery.html) 教材裡的同一個問題一致。
5. **IPM 網路的處置是廣告政策問題，不是安全問題**。原文把 AdSense 帳號處置列在 IO 處置裡，但沒有說明判定標準。這是一個治理缺口：**同一批內容，當它被判為 IO 時處置是下架，當它被判為低品質內容時處置只是降低收益**，而兩者的判定門檻沒有公開。
6. **假 PoC 洪水完全沒有處置方案**。原文描述了這個問題（數百個失效的 LLM 生成 PoC 造成防禦方驗證負擔），但沒有任何對策。

> ［分析］第 1 點和第 2 點合起來，對本課程的防線分析有一個不舒服的結論：**模組 01 到 08 分析的「四種防線失效模式」（見[跨案例分析](../shared/01-cross-cutting-analysis.html)）全部預設攻擊者會來敲這扇門。** 跨供應商、含本地模型的框架是第五種模式：**不敲門**。它不需要繞過分類器，因為它可以把高風險步驟分配給沒有分類器的本地模型。這一點在本模組的 [Anthropic 蒸餾防線成效](anthropic-2026-10-strengthening-distillation-defenses.html) 與 [生物案例 2](../05-bio/case2-weak-model-limit.html) 都有前兆，本期是第一次看到它被寫進攻擊框架的架構設計。

---

## 9. 第三方驗證與外部來源

**本報告是否為單一來源情報？** 分段回答：

| 主張 | 來源狀態 |
|---|---|
| `exploit_agent` 的存在與運作方式 | **單一來源**（只有 GTIG 看到那台 server，無人獨立檢視樣本） |
| 多代理框架在實際入侵中被使用（ARTEX） | **多來源**。微軟獨立觀察（[Storm-0940](microsoft-2026-10-storm-0940-artex.html)、[金融業擴散](microsoft-2026-11-artex-financial-sector.html)），資料來自微軟自家遙測，**構成獨立佐證** |
| PaperCut 的 exploit 時間線 | **多來源**。GreyNoise 與 Huntress 的觀察，GTIG 引用而非自行產生 |
| MIDNIGHT NEPTUNE 的 `.claude/settings.json` 手法 | **單一來源**（GTIG），但同一攻擊面有微軟的獨立觀察（不同手法、不同行為者） |
| LLMJacking 數字 | **與 GTIG 2026-11-02 專題同一批研究**，不是獨立佐證 |
| IPM 網路的存在與規模 | **單一來源**，且依賴 Google 獨有的廣告金流可見性，結構上難以被其他機構獨立驗證 |

### 9.1 外部來源逐條

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Cloud Security Alliance research note | https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/11/CSA_research_note_gtig_autonomous_exploit_pipelines_20261119-csa-styled.pdf | 2026-11-19 | **僅引述原報告**（CSA 的分析筆記，無獨立遙測） |
| Help Net Security | https://www.helpnetsecurity.com/?p=383967 | 2026-11 | **僅引述原報告** |
| ITPro | https://www.itpro.com/security/cyber-crime/we-can-assume-that-all-threat-actors-are-using-ai-in-some-capacity-google-cyber-researchers-warn-hackers-are-ramping-up-automated-attacks | 2026-11 | **僅引述原報告**，含 GTIG 研究員訪談 |
| Unite.AI | https://www.unite.ai/?p=519031 | 2026-11 | **僅引述原報告** |
| iTWire | https://itwire.com/guest-articles/guest-research/google-threat-intelligence-finds-ai-powered-cyber-attacks-have-crossed-a-significant-threshold | 2026-11 | **僅引述原報告**（標示為 guest research） |
| Mandiant ARTEX hardening guide | https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks | 2026-10-30 | **同機構前期報告**，不是外部驗證。本模組已收錄為[獨立教材](gtig-2026-10-artex-agentic-offensive-frameworks.html) |
| Google Influence Operations Bulletin Q2 2026 | https://blog.google/security/influence-operations-bulletin-q2-2026/ | 2026 Q2 | **同機構**，處置紀錄 |

### 9.2 媒體報導與原文的落差（本教材最適合當堂操作的部分）

從搜尋結果可見的三處落差［外部，僅引述原報告］：

1. **「首次完全自主攻擊」的主詞被放大**。原文說的是「identified threat actors using LLM frameworks to fully automate vulnerability discovery and exploitation without a human in the loop for the first time」，證據是一台曝露的 staging server。多家媒體寫成「Google 發現完全自主的 AI 攻擊」，略去了「發現的是工具，不是進行中的入侵現場」這個關鍵限定。
2. **歸因被媒體補上**。原文只說設定檔註解是俄文、不做歸因。部分報導把它寫成俄羅斯關聯活動。
3. **日期不一致**。多數來源寫 2026-11-16，至少一家第三方站寫 2026-11-17。**以原文頁面的 2026-11-16 為準。**

> ［分析］第 1 點是本模組最值得反覆操作的一類錯誤，因為它不是造假，而是**把證據物件換掉**。原文的觀察對象是「一套框架」，媒體的敘述對象變成「一次攻擊」。學員要能指出：從一台設定錯誤的 server，可以可靠推論「這套工具存在且運作過」，也可以從上面的外傳資料推論「它有產出」，但**不能**推論「這種攻擊已經普遍」或「它成功打下了哪些目標」。

---

## 10. 課程教學設計

### 10.1 核心教學要點

1. **一則「第一次觀察到 X」的宣告，要先問證據物件是什麼。** 本期的證據物件是一台曝露的 staging server 上的框架原始碼，不是一次被完整記錄的入侵。這決定了結論的有效範圍。
2. **同一機構推翻自己上一期的否定陳述，是高價值情報訊號。** GTIG 2026-09 說還沒看到完全自主管線，2026-11 說看到了。這排除了機構間定義差異這個雜訊，學員應該學會主動尋找這類「自我更新」。
3. **攻擊者的經濟理性會移動，防禦方的假設要跟著移動。** 從 zero-day 探勘轉向 n-day 武器化，意味著補丁窗口是現在最吃緊的防線，不是未知漏洞。
4. **內容生成不再是影響力行動的瓶頸，所以偵測重心要移動。** 從「這段內容是不是 AI 寫的」移到「這批帳號是不是協同的」。
5. **觀測位置決定看得見什麼，缺口不等於研究疏漏。** IPM 這一類在本課程缺席，原因是 Anthropic 沒有廣告金流可見性，不是它漏看。
6. **「用速度換隱匿」是有時效的防禦窗口，不是結構性優勢。** 原文自己說隱匿性會跟上來。依賴這個窗口做偵測規劃，要寫上失效預期。
7. **編碼助理的設定檔是一個 ATT&CK 還沒有詞彙描述的持續化載體。** 它對本課程讀者（大量使用 Claude Code 的工程團隊）是直接的、今天就要處理的風險。

### 10.2 課堂討論題

1. **（證據等級）** GTIG 用「讀攻擊者的程式碼」判斷自主程度，Anthropic 用「讀對話紀錄」判斷。對「迴圈裡有沒有人」這個問題，哪一種證據更強？有沒有一種情境是讀程式碼會得到錯誤結論的（例如框架留有未啟用的人工確認分支）？
2. **（歸因紀律）** `exploit_agent` 的設定檔註解是俄文。GTIG 選擇不歸因。如果你是台灣某機關的 CTI 分析師，被要求在 24 小時內提交一份「這是不是俄羅斯國家級行動」的判斷，你會怎麼寫？請分別寫出「可以寫進報告的」與「必須標為未知的」。
3. **（防線的第五種失效）** 本課程既有的四種防線失效模式都預設攻擊者會來敲門。`exploit_agent` 整合本地模型，可以把高風險步驟分配給沒有分類器的模型。這算不算一種「失效」？如果不算，那麼模型供應商的防線在這種架構下還有什麼意義？
4. **（偵測投報率）** 原文說自主框架「currently trade stealth for velocity」，會留下鑑識流量與程式碼痕跡。假設你是 SOC 主管，要不要投資針對這個特徵的偵測能力？考慮原文同時說隱匿性會隨工具成熟而提升。請給出一個帶時限的決策。
5. **（IPM 的治理爭議）** IPM 網路用 AI 大量生產政治點擊誘餌，動機是廣告收益。同一批內容，判為 IO 時下架、判為低品質內容時只降低收益。這個差別待遇合理嗎？台灣在選舉期間應該怎麼要求平台處理這類內容？
6. **（假 PoC 的防禦）** 補丁發布後出現數百個失效的 LLM 生成 PoC。這對你的漏洞管理流程造成什麼具體負擔？有沒有辦法在不逐個驗證的情況下分流？
7. **（本課程該怎麼改）** 模組 01 導論的核心命題是「攻擊複雜度不再等於攻擊者能力」。根據本期報告，這個命題應該怎麼改寫？請寫出一個帶證據等級標註的新版本，並說明你為什麼不直接寫成「無人攻擊時代已經到來」。

### 10.3 桌面演練建議（教室內安全執行，不教攻擊操作）

**演練一：編碼助理設定檔的變更治理（60 分鐘，最建議優先做）**

- 情境：你的團隊有 40 個 repo，大量使用 Claude Code 與其他編碼助理。MIDNIGHT NEPTUNE 的手法是修改 `.claude/settings.json`。
- 任務：
  1. 列出你的組織裡所有「AI 開發工具會自動讀取並據以執行動作」的設定檔路徑。
  2. 對每一條路徑，設計一個治理控制（CODEOWNERS 強制審核、CI 檢查、變更告警），並寫出該控制的**合法反例**（哪些正常變更會被誤攔）。
  3. 寫出驗收條件：怎麼證明這個控制真的有效。
- 不做的事：不建立任何惡意設定檔，不下載任何樣本。本演練純粹是治理設計。

**演練二：「第一次觀察到」宣告的拆解（45 分鐘）**

- 材料：本教材第 3.3 節的 `exploit_agent` 逐字原文，加上第 9.2 節列出的三處媒體落差。
- 任務：三人一組，各扮演（a）GTIG 分析師（b）科技記者（c）台灣某部會的情報評估官。各自為同一份原文寫一段 150 字摘要，然後交換比對，標出每個人加進去的、原文沒有的東西。
- 產出：一份「這份報告可以支持的主張／不能支持的主張」雙欄表。

**演練三：補丁窗口壓力測試（45 分鐘）**

- 材料：PaperCut 的時間線（揭露當天有可用 exploit、第四天出現針對數百組織的行動、從立足點到網域管理員只要幾分鐘）。
- 任務：對照你自己組織的修補流程，標出在這條時間線上你會在哪一刻還沒修補完。然後設計一個不依賴「快速修補」的補償控制。
- 討論：如果修補速度結構上追不上，防線應該放在哪裡。

### 10.4 對台灣的意涵

1. **IPM 網路對選舉期的判讀風險最直接。** GTIG 明確說 IPM 網路「最容易被誤認為國家支持的行動」。台灣在選舉期間，對境外協同行為的指認具有高度政治後果：把一個賺廣告費的點擊農場誤指為中國認知作戰，會損害後續真實指認的公信力；反過來把真實的國家行動當成點擊農場放過，代價更高。**本課程既有的影響力行動教材完全沒有這一類，這是台灣讀者最需要補的缺口。** 判定上可用的分野是**金流與受眾選擇**：IPM 追逐點擊率高的任何政治題材，國家行動有穩定的敘事偏好與目標受眾。
2. **中文介面的 PhaaS 直接降低繁體中文誘餌的成本。** Jieyou 讓加盟者用自然語言設定釣魚面板。這意味著攻擊者不需要具備繁體中文寫作能力，也能產出在地化誘餌。對金融與電信業的防詐團隊，這是今年要重新評估的假設。
3. **編碼助理設定檔風險對台灣的半導體與硬體供應鏈特別重要。** 台灣的工程團隊大量使用 AI 編碼工具，而 MIDNIGHT NEPTUNE 的目標選擇（加密貨幣組織）顯示攻擊者會挑「開發者權限高、資產可直接變現」的產業。半導體與硬體設計的 repo 權限結構與加密貨幣公司類似（開發者對高價值 IP 有直接存取），值得做同樣的治理檢視。
4. **n-day 窗口壓縮對公部門的影響大於私部門。** PaperCut 這類後台伺服器（列印、檔案、OA）在公部門的修補週期通常以月計。GTIG 的觀測是揭露後四天就有大規模行動。這個落差不能靠加快修補解決，必須靠**網路分段與對外曝露面收束**。可對照本模組的 [台灣公部門 AI 應用參考手冊](moda-2026-01-public-sector-ai-playbook.html) 檢視治理對接點。
5. **跨供應商框架讓「選擇安全的模型供應商」這個治理手段失效。** 台灣的機關與企業在採購 AI 服務時，常把「供應商有沒有防濫用機制」當作評選項目。`exploit_agent` 的架構顯示攻擊者可以同時用前沿模型與本地模型，所以供應商的防線保護的是供應商的平台，不是你的組織。**組織自己的偵測能力無法外包給模型供應商。**

---

## 11. 關鍵原文引文

1. **全期報告的核心宣告**
   > 「In the past quarter, GTIG identified threat actors using LLM frameworks to fully automate vulnerability discovery and exploitation without a human in the loop for the first time.」
   >
   > 繁中：「在上一季，GTIG 首次發現威脅行為者使用 LLM 框架，在迴圈中沒有人類的情況下，將漏洞發現與利用完全自動化。」
   >
   > 出處：自動化漏洞研究與利用章節

2. **執行摘要的轉折點判斷**
   > 「As threat actors increasingly move beyond basic prompting to deploying autonomous multi-agent frameworks, automated vulnerability exploitation pipelines, and alternative monetization schemes like LLMJacking, the adversarial AI landscape has reached a critical inflection point.」
   >
   > 繁中：「隨著威脅行為者逐漸從基本提示，走向部署自主多代理框架、自動化漏洞利用管線，以及 LLMJacking 這類替代變現方案，對抗性 AI 的局勢已經到達一個關鍵轉折點。」
   >
   > 出處：Executive Summary

3. **`exploit_agent` 的運作描述**
   > 「GTIG identified an exposed staging server hosting a multi-agent vulnerability research and weaponization framework, dubbed `exploit_agent`, that integrates with multiple frontier and local LLMs. ... It compares code before and after patch announcements, analyzes findings to identify potential vulnerabilities, drafts exploits, and automatically executes them without human intervention.」
   >
   > 繁中：「GTIG 發現一台對外曝露的 staging 伺服器，上面託管一套多代理漏洞研究與武器化框架，我們命名為 `exploit_agent`，它整合了多個前沿模型與本地模型。……它比對補丁公告發布前後的程式碼、分析發現以辨識潛在漏洞、起草 exploit，並在沒有人類介入的情況下自動執行。」
   >
   > 出處：自動化漏洞研究與利用章節

4. **設定檔的俄文註解（Table 1，歸因線索的唯一來源）**
   > 「# LLM API-ключи для авто-эксплуатации (пилот exploit_agent)
   > # Впиши ключи сам — сюда, не в чат. Обе строки обязательны.」
   >
   > GTIG 的英譯：「# LLM API keys for auto-exploitation (exploit_agent pilot) / # Enter the keys yourself — right here, not in the chat. Both lines are required.」
   >
   > 繁中：「# 供自動利用使用的 LLM API 金鑰（exploit_agent 試行版）／# 金鑰自己填，填在這裡，不要填到聊天裡。兩行都是必填。」
   >
   > 出處：Table 1。注意「不要填到聊天裡」這句顯示操作者是在對**另一個人或未來的自己**留指示，而且清楚知道把金鑰貼進對話是會留痕的。

5. **速度與隱匿的交換（防禦窗口的來源）**
   > 「while these frameworks are capable of significantly compressing attack timelines to machine speed and achieving operational objectives, they currently trade stealth for velocity. Unrestricted autonomous execution generates forensic traffic, relies on recognizable identifiers, and leaves behind distinct code-level traces」
   >
   > 繁中：「雖然這些框架能把攻擊時間軸大幅壓縮到機器速度並達成行動目標，但它們目前是以隱匿性換取速度。不受限制的自主執行會產生鑑識流量、依賴可辨識的識別特徵，並留下明顯的程式碼層痕跡。」
   >
   > 出處：多代理框架章節的前瞻段

6. **影響力行動的高信度評估與自我約束**
   > 「GTIG assesses with high confidence that information operations (IO) threat actors have advanced from initial LLM experimentation to full operational integration. ... However, it is important to note that improvements in content quality do not necessarily equate to greater impact or success.」
   >
   > 繁中：「GTIG 以高度信心評估，影響力行動的威脅行為者已經從初期的 LLM 實驗，推進到完整的作業整合。……不過必須指出，內容品質的提升，不必然等於影響力或成功程度的提升。」
   >
   > 出處：Information Operations 章節開頭

7. **IPM 網路的定義（本課程缺少的一類）**
   > 「Inauthentic political monetization (IPM) networks are driven by profit rather than ideology. ... This combination of political framing and high-volume synthetic content creates a significant frontend perception gap, making IPM network campaigns the most prone to being misidentified as state-sponsored operations.」
   >
   > 繁中：「不實政治變現（IPM）網路的驅動力是利潤，不是意識形態。……政治框架與大量合成內容的這種組合，造成顯著的前端認知落差，使 IPM 網路的行動最容易被誤認為國家支持的行動。」
   >
   > 出處：Table 2

8. **瓶頸轉移**
   > 「As automated content generation reduces a primary operational bottleneck, adversaries are increasingly shifting their focus toward leveraging LLMs for infrastructure design, automated distribution pipelines, and anti-detection mechanisms.」
   >
   > 繁中：「隨著自動化內容生成解除了一個主要的作業瓶頸，對手正逐漸把重心轉向利用 LLM 做基礎設施設計、自動化散布管線與反偵測機制。」
   >
   > 出處：Information Operations 章節

---

## 12. 未能驗證之處與研究限制

### 12.1 本次核對範圍

| 項目 | 狀態 |
|---|---|
| 來源發布日 | 2026-11-16（原文頁面）。有第三方站寫 2026-11-17，以原文為準 |
| 原文觀察期間 | 「In the past quarter」與「Q3 2026」，**原文未給精確起訖日** |
| 教材加入日 | 2026-11-23 |
| 已逐字取回並比對的段落 | Executive Summary、Key Trends、`exploit_agent` 段、Table 1 俄文註解、多代理框架前瞻段、IO 章節開頭與 Table 2、瓶頸轉移段、各處置段 |
| **僅取得摘要、未逐字比對的段落** | IO 章節的兩個子節（「The Commercial Development of Turnkey, LLM-Enabled Influence Operations」與「Tactical LLM Adoption」）的完整內文；國家支持行為者段與 DPRK 段的完整逐字內文（本教材第 3.6 節為摘要，非逐字） |
| 未能取得 | **全部 6 張圖的圖內像素內容**；完整 IOC 集合（在需要帳號的 GTI Collection 內） |

### 12.2 具體限制

1. **圖表只能讀圖說，不能讀圖。** 這是本教材與課程核心模組（01 到 08）最大的方法論差異。核心模組用渲染 PNG 親自判讀 51 張圖；本教材的第 6 節**完全依賴圖說文字與周邊段落**。因此：
   - Figure 2（LLM maturity timeline）的內容本教材**無法判讀**，只能說它存在。
   - Figure 3 的 **n-day 數列數值完全未知**。這很關鍵，因為報告的主論點之一就是「攻擊者轉向 n-day」，而唯一有數字的卻是 zero-day 數列。**「n-day 利用量上升」這個主張在本教材中應標為「來源陳述，數值未揭露」，不可引用為量化證據。**
2. **`exploit_agent` 是單一來源、單一樣本。** 無人獨立檢視過那台 server 或框架原始碼。「首次完全自主」這個宣告目前**無法被外部驗證**，只能被接受或保留。本教材採取的立場是：接受「GTIG 看到了一套這樣設計的框架」，保留「這代表攻擊生態已進入自主階段」。
3. **自主程度的判斷依據未完全揭露。** 原文說框架「automatically executes them without human intervention」，但沒有說明這個判斷是來自閱讀程式碼的控制流、執行日誌，還是框架文件。三者的證據強度不同。
4. **Anthropic 2026-09 報告本次無法直接核對。** 執行環境取不到那份 PDF，所有涉及它的內容都經本課程模組 01 到 08 教材轉引，並沿用該教材標註的頁碼。**第 4 節的所有對照，在「Anthropic 那一側」都是二手的。** 若要正式引用，應回頭核對 PDF 原文頁碼。
5. **OpenAI 的同期研究本次無法取得。** 搜尋顯示 OpenAI 有一篇 2026-09-30 的「Disrupting a coordinated model-distillation campaign」尚未收錄本模組，但本次執行環境無法解析 openai.com（網路政策限制），因此未能納入比較。這份報告對本課程模組 07 有直接關聯，**建議列為下次執行的優先項**，並需要在環境的網路設定中允許 openai.com。
6. **數字的分母全部未揭露。** 「漏洞揭露與利用量接近翻倍」沒有說是從幾件到幾件；「zero-day 每月 8 件到 11 件」沒有說納入標準（是否只計已確認在野利用、資料來源是哪個編目）。這些數字**不可與其他機構的同類統計直接比較**。
7. **CAIRN 對美國航太標的的細節未揭露**（時間、受害者規模、是否成功）。本教材只能記載「觀察到用於入侵活動」。
8. **「multiple frontier and local LLMs」具體是哪些模型，原文未揭露。** 因此無法判斷 Claude 是否在其中，也無法判斷任何供應商的防線在這個案例裡表現如何。**本教材不對此做任何推測。**
9. **媒體落差的查核限於搜尋結果摘要。** 第 9.2 節列出的三處落差，是從搜尋結果的標題與摘要判讀，**本次未逐篇取回全文比對**。結論方向可信，但個別媒體的具體用語未經逐字核對。
10. **本期與 GTIG 2026-11-02 LLMJacking 專題的關係。** 兩篇相隔兩週、同機構、數字一致。本教材判定為同一批研究的兩次發表，不構成獨立佐證。這個判定是［分析］，原文沒有明說兩篇的關係。
