# Google Threat Intelligence Group／Mandiant《ARTEX and Friends: Enter Agentic Offensive Frameworks》（2026 年 10 月）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks ｜ 整理日期：2026-11-09

> **本教材的資料層次標示規則**（沿用本模組慣例）：
> - **［GTIG］**＝這篇部落格長文原文可直接追溯的內容。本文無頁碼，以章節標題定位。凡標示「逐字」者，表示已取回原文逐字句並比對。
> - **［Microsoft］**＝微軟 2026-10-21 的 ARTEX 報告，經本模組既有教材[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)轉引。
> - **［Anthropic］**＝Anthropic《Detecting and countering misuse of AI: September 2026》。本次執行環境取不到該 PDF（見第 12 節），一律**經本課程模組 01 既有教材轉引**，並沿用該教材標註的頁碼。
> - **［外部］**＝第三方研究或媒體，附 URL 與日期，並註明「獨立查證」或「僅引述原報告」。
> - **［分析］**＝本教材作者的推論或教學詮釋，原文沒有明說，學員應視為可被挑戰的假設。

> **安全邊界聲明**：本教材描述攻擊手法僅到**偵測與防禦所需的機制層級**，不提供可直接複製執行的攻擊內容。原文載有 MySQL 日誌污染寫出 JSP webshell 的完整 SQL 序列與 webshell 內容範本，本教材**只轉錄防禦者必須用來撰寫偵測規則的兩個設定變數**（見第 3.4 節），**不轉錄 webshell 本體內容**。全程未對任何指標進行連線、DNS 查詢或互動式查詢。

---

## 0. 為什麼這份報告在本模組的位置特別特殊

這是本模組**第一次出現「同一個攻擊框架、兩家廠商、兩份獨立報告」的情況**。

本模組已收錄微軟 2026-10-21 的[ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html)，講的是中國國家對齊行為者 Storm-0940 用 ARTEX 打出 ConnectWise 供應鏈入侵。九天之後，GTIG 與 Mandiant 從**完全不同的角度**發表了這一篇：它不以單一行為者為主軸，而是把 ARTEX 放進「agentic 攻擊框架」這整個**工具類別**來處理，並一併處理 PentAGI、CAIRN、Hexstrike 等同類專案。

兩份報告的互補關係很乾淨：

| | 微軟 2026-10-21 | 本篇 GTIG／Mandiant 2026-10-30 |
|---|---|---|
| 敘事主軸 | **一個行為者**（Storm-0940）的一次大型行動 | **一類工具**（agentic offensive frameworks）的擴散 |
| 資料來源 | 微軟平台側遙測（Entra、Graph API、Key Vault、Defender） | **Mandiant 事件回應現場**＋GTIG 研究遙測 |
| 最強的證據 | 登入事件的速率統計（每分鐘 2,900 次失敗） | **框架內部行為的毫秒級時序**（見第 3.3 節） |
| 對 ARTEX 架構的描述 | 「multi-agent LLM 系統」，未給數量 | **明確說「six specialized sub-agents」** |
| 行為者編號 | Storm-0940 | **UNC7228**，並給出與 Storm-0940 的對應關係 |
| 時間起點 | 「as early as September 2026」 | **「Since late August 2026」**（更早，見第 9.3 節的差異分析） |

> ［分析］這份報告對本課程最大的增量，不在於它講了 ARTEX（微軟已經講過），而在於它提供了**跨廠商編號對應**（UNC7228 對 Storm-0940）與**框架內部的時序細節**。前者讓學員第一次有機會實作「把兩家廠商的行為者編號接起來」這項 CTI 核心技能；後者讓「AI 讓攻擊變快」這個抽象說法第一次有了毫秒級的量化錨點。

---

## 1. 一頁速覽

1. **這是什麼**：GTIG 與 Mandiant 於 **2026-10-30** 發布的長文，署名八位分析師：**Aurora Blum、David Mainor、Rohit Nambiar、Omar ElAhdan、Matthew McWhirt、Will Silverstone、Bhavesh Dhake、Chris Busse**。標示閱讀時間約 35 分鐘，是本模組目前收錄的 GTIG 文章中最長的一篇。［GTIG］

2. **主題是一個工具類別，不是一個行為者**：原文逐字「Since late August 2026, we have observed threat actors actively operating popular open-source multi-agent pentesting platforms like ARTEX, PentAGI, CAIRN and other potentially custom harnesses within Mandiant incident response engagements; use of these platforms has been further corroborated by our research telemetry.」［GTIG，逐字］

3. **ARTEX 的架構，比微軟報告精確一級**：原文逐字「ARTEX is an autonomous, multi-agent LLM-driven pentesting and offensive command-and-control (C2) platform written in Go with an embedded Next.js web console.」以及「ARTEX abstracts the attack lifecycle across six specialized sub-agents. By leveraging APIs from frontier and open source models, the framework translates high-level tactical goals into actionable machine commands.」**原文給了「六個」這個數字，但沒有列出這六個子代理的名稱。**［GTIG，逐字］

4. **跨廠商編號對應（本篇最有實務價值的一句）**：原文記載 Wiz 追蹤一個與 ARTEX 相關的行動，**GTIG 將其追蹤為 UNC7228**，而該活動與**微軟追蹤為 PRC-nexus 行為者 STORM-0940** 的活動重疊。注意措辭層次：這個重疊是 Wiz 與微軟的評估，由 GTIG 在此轉述，**不是 GTIG 自己另外做的一次歸因**。［GTIG，逐字］

5. **使用者橫跨動機光譜**：原文逐字「Since late August 2026, ARTEX has been adopted by a diverse range of threat actors across the motivational spectrum, including both financially motivated extortion groups and suspected cyber espionage operators.」另有「multiple other threat actors」與「additional suspected PRC-nexus clusters」未具名。［GTIG，逐字］

6. **原始倉庫已被作者下架，但框架繼續擴散**：原文逐字「Although the original repository was taken down by its creator in October 2026 due to widespread threat actor abuse, the framework continues to proliferate globally via community forks.」已知分支包括本地化變體 **ScopeWeaver** 與商業版 **ARTEX PRO**。［GTIG，逐字］

7. **GTIG 的核心判斷，是一個對防禦方有利的判斷**：原文逐字「Frameworks such as ARTEX compress attack timelines to machine speed; however, they currently trade stealth for velocity.」並補充「Unrestricted autonomous execution generates forensic traffic, relies on recognizable identifiers, and leaves behind distinct code-level traces, increasing the likelihood of detection and mitigation.」結論是「These tools are therefore best suited to scenarios in which the cost of detection is low.」［GTIG，逐字］

8. **速度的量化錨點（本篇最值得上課講的數字）**：原文記載「individual ARTEX execution sequences ran in compressed bursts of roughly 2 to 25 seconds」，並舉例「we observed 27 events in 23 seconds of active burst time」。更極端的一筆：ARTEX 寫入並立即刪除一個測試 blob 的動作耗時 **約 330 至 400 毫秒**。［GTIG，逐字］

9. **自我修正能力有一個具體案例**：ARTEX 遇到「script too large」的錯誤時，「successfully adapting to errors ... by trimming the script and relaunching it to successfully deploy a 17-snapshot instance in approximately 10 seconds」。這是整篇中**最能證明「這不只是腳本自動化」的單一證據**，見第 3.5 節。［GTIG，逐字］

10. **這份研究在課程裡要教什麼**：教三件事。（一）**跨廠商行為者編號的對應與時間線差異的處理**（第 9.3 節）；（二）**「速度換隱蔽」這個權衡，如何把防禦策略從 IOC 導向推向速率與行為導向**；（三）**agentic 攻擊的鑑識痕跡其實變多了**，這與直覺相反，也是 GTIG 與微軟兩份報告最大的語氣差異所在（第 4.4 節）。

---

## 2. 報告基本資料

| 項目 | 內容 | 出處 |
|---|---|---|
| 完整標題 | ARTEX and Friends: Enter Agentic Offensive Frameworks | 頁面標題 |
| 機構 | Google Threat Intelligence Group（GTIG）與 Mandiant | 署名 |
| 署名 | **八位具名分析師**：Aurora Blum、David Mainor、Rohit Nambiar、Omar ElAhdan、Matthew McWhirt、Will Silverstone、Bhavesh Dhake、Chris Busse | 頁面 |
| 發布日期 | **2026-10-30** | 頁面 |
| 篇幅 | Google Cloud 部落格長文（HTML），標示約 35 分鐘閱讀 | 頁面 |
| 觀察期間 | **2026 年 8 月下旬起**（「Since late August 2026」）至發布日 | 全文 |
| 資料來源類型 | **Mandiant 事件回應案件**＋GTIG 研究遙測＋對第三方（Wiz、微軟、CrowdStrike）公開報告的引述 | 全文 |
| 涉及的框架 | **ARTEX**（主體）、**PentAGI**、**CAIRN**、**Hexstrike**；分支 **ScopeWeaver**、**ARTEX PRO**；另提及 **ZeroHollow** 推論服務與 **AgentZero** 框架 | 全文 |
| 涉及的雲端 | Azure（SAS token、Service Principal、Kudu、Storage Account key）、AWS（IAM、EC2、EBS） | 第 3 節 |
| 涉及 AI 模型 | **未指名任何供應商或模型**。原文只說「APIs from frontier and open source models」 | 全文 |
| 具名行為者 | **UNC7228**（並轉述其與 STORM-0940 的重疊）；其餘未具名 | 全文 |
| IOC | **無傳統 IOC 表**。無雜湊、無 IP、無惡意網域。可用指標為行為特徵與命名慣例（見第 7 節） | 全文檢查 |
| 偵測交付物 | **4 條 Google SecOps 規則名稱**＋五層防禦模型＋獵捕指引 | 偵測章節 |

### 2.1 一個必須先講清楚的概念邊界：ARTEX 不是惡意程式

ARTEX 是一個**開源滲透測試框架**，由某位作者公開發布，後因濫用而被作者自行下架。這個性質決定了三件事［分析］：

1. **它沒有「樣本雜湊」可封鎖**，因為每個使用者編譯出來的二進位檔都可能不同，而且分支（ScopeWeaver、ARTEX PRO）持續衍生。這解釋了為什麼全篇沒有傳統 IOC。
2. **使用它不等於惡意**。合法紅隊同樣會用這類框架，因此任何偵測規則都必須能區分「授權的紅隊演練」與「真實入侵」。原文的獵捕指引明確要求「Baseline known-good automation first and alert on deviation, or expect false positives on routine activity.」［GTIG，逐字］
3. **下架無效**。原文直言框架「continues to proliferate globally via community forks」。這對治理政策是一個重要的負面教訓，見第 10.2 討論題。

> ［分析］第 2 點值得在課堂上特別強調，因為它是本篇與一般惡意程式報告最大的差別。本課程模組 01 的案例多數可以用「出現這個就是壞的」來思考，ARTEX 不行。這在偵測工程上是一次思維切換：**從判斷「是什麼」改為判斷「誰在用、用在哪、用多快」**。

---

## 3. 主要發現與案例逐一摘要

### 3.1 框架家族總覽

| 框架 | 原文記載 | 觀察到的使用情況 |
|---|---|---|
| **ARTEX** | 「autonomous, multi-agent LLM-driven pentesting and offensive command-and-control (C2) platform written in Go with an embedded Next.js web console」；「six specialized sub-agents」 | 本篇主體。自 2026 年 8 月下旬起被財務動機勒索集團與疑似網路間諜操作者採用 |
| **PentAGI** | 原文未給架構定義 | 一個客製化平台「likely used between at least late August and early October 2026」，針對**亞洲**的組織；另有與代理服務串接後針對**航太（Aerospace）**產業的案例。**原文未為這些案例指名任何行為者** |
| **CAIRN** | 原文未給架構定義 | 列於「threat actors actively operating」清單中，無個別案例細節 |
| **Hexstrike** | 原文未給架構定義 | 僅在引言的框架清單中出現 |
| **ScopeWeaver** | ARTEX 的「localized variations」之一 | 社群分支 |
| **ARTEX PRO** | 「a commercial version」 | 商業版分支 |
| **ZeroHollow** | 推論服務（inference service） | 「GTIG has observed evidence of threat-actor experimentation with tools like the ZeroHollow inference service」 |
| **AgentZero** | 「fully agentic framework」 | 同上，屬實驗階段 |

> **必須標示的不對稱**：原文對 ARTEX 的描述極為詳盡（架構、六個子代理、完整生命週期觀察、毫秒級時序），對 PentAGI、CAIRN、Hexstrike 則幾乎只有名字。**標題寫「and Friends」，但「Friends」的部分內容很薄。** 本教材第 12 節將此列為原文的主要限制之一。

### 3.2 ARTEX 的攻擊生命週期（依原文觀察逐階段）

```mermaid
flowchart TD
    A["偵察<br/>Reconnaissance"] --> B["建立據點<br/>Establish Foothold"]
    B --> C["提權<br/>Privilege Escalation"]
    C --> D["持續存取<br/>Persistence"]
    D --> E["任務達成<br/>Complete Mission"]
    A -. "權限自動測繪<br/>約 330 至 400 毫秒的測試寫入刪除<br/>8 秒內掃過 11 種 Azure 資源型別<br/>逾 500 次網頁請求 fuzz 端點" .-> A
    B -. "濫用 Kudu 管理 API<br/>native curl 拉取動態產生的腳本<br/>491 個輪替 webhook 端點回傳" .-> B
    C -. "Kerberoasting<br/>SQL injection 倒出 DB 憑證<br/>離線破解後 DCSync 竊 krbtgt<br/>數分鐘內建立 is_admin=true 帳號" .-> C
    D -. "重設既有使用者密碼<br/>建立含 ArtexProbe 命名的明文密碼帳號<br/>建立管理者帳號" .-> D
    E -. "逾 110000 個 AD 物件列舉<br/>約 20 次查詢取出約 400 KB 結果<br/>無金鑰 EC2 掛載 EBS 快照<br/>強制通知系統對逾 1300 名內部使用者群發" .-> E
```

#### 偵察

［GTIG，逐字］

- 「Automatically mapped the effective permissions of obtained Azure credentials (SAS tokens, Service Principals, Kudu credentials, and Storage Account keys) using sub-second capability checks, test blob writes/deletes, and ARM deployment validation dry-run sweeps. This activity included bursts of rapid activity, with ARTEX writing and immediately deleting a tiny test blob in ~330–400 ms and running an 8-second ARM `deployments/validate` dry-run sweep across 11 Azure resource types.」
- 「Tested compromised IAM user permissions using `DryRun` flags and placeholder IDs to evaluate EC2 compute, EBS volume, and snapshot capabilities.」
- 「Over a span of over 500 web requests, ARTEX probes various file names and extensions across various web directories, in a potential attempt to fuzz which URL endpoints the web-server would allow it to access based on HTTP response code (`200` or `403`).」

> ［分析］偵察階段是**整個生命週期中最容易偵測的一段**，原因有二：請求量極大（逾 500 次網頁請求、11 種資源型別掃描），而且使用了 `DryRun` 與 `deployments/validate` 這類**正常營運幾乎不會大量出現的唯讀驗證操作**。這與第 8 節 GTIG 的偵測建議完全對應：抓偵察，不要等到資料外傳。

#### 建立據點

［GTIG，逐字］

- 「Abused Kudu administrative APIs to execute arbitrary commands and stage custom Python, C#, and malicious PowerShell scripts.」
- 「Established command and control (C2) and execution on the victim's internal Windows database server by using native curl to pull down dynamically generated PowerShell and batch scripts and post back command results across 491 rotating `webhook[.]site` URLs.」

> ［分析］**491 個輪替的 webhook 端點**這個數字值得停下來想。使用公開的 webhook 測試服務當 C2 回傳通道，好處是流量看起來是正常的 HTTPS、網域有正當信譽；代價是**流量全部集中在一個可識別的服務網域**。這正是「速度換隱蔽」的具體樣貌：代理需要一個零設定、可立即輪替的回傳通道，於是選了最方便的，而最方便的也最好偵測。GTIG 的 SecOps 規則第一條就叫 Suspicious Webhook.Site Interaction，見第 8.2 節。

#### 提權

［GTIG，逐字］

- 「Escalated privileges by running Kerberoasting scripts to harvest service tickets across compromised domains; using SQL injection to dump database credentials; and, following an offline cracking pause, executing DCSync scripts to steal the domain krbtgt key, cloud AD-sync credentials, and domain Controller machine hashes.」
- 「Created accounts with `is_admin=true` within minutes, identifying and utilizing a writable admin flag.」

> ［分析］「following an offline cracking pause」這個片語在本篇裡很重要，而且容易被跳過。它意味著**自主迴圈中間有一段人類介入或離線處理的空檔**：代理拿到 Kerberos 票證後停下來，等破解完成，再繼續執行 DCSync。這證明目前的 agentic 攻擊**不是端到端全自主**，而是「高速自主片段」被若干阻斷點切開。對防禦方而言，**這些阻斷點就是反應時間窗口**，而微軟報告說「告警產生了也來不及」的悲觀判斷，在這裡被稍微修正了。這是兩份報告的一個實質差異，見第 4.4 節。

#### 持續存取

［GTIG，逐字］「Gained persistence through account takeover (e.g., resetting passwords for identified users), creating multiple accounts with plaintext passwords (which included `ArtexProbe` in the naming convention), and creating administrator accounts.」

> ［分析］`ArtexProbe` 這個命名慣例是全篇**唯一接近傳統 IOC 的東西**，也是最脆弱的一個指標：它是框架的預設值，攻擊者改一行設定就消失。本教材在第 7 節把它標為「壽命極短」。

#### 任務達成

［GTIG，逐字］

- 「Interrogating backend SQL databases (extracting ~400 KB of query results across ~20 queries) and performing mass blob reads.」
- 「Deployed custom boot scripts via ephemeral, keyless EC2 instances to potentially harvest data from multiple mounted EBS snapshots and volumes.」
- 「Enumerated over 110,000 Active Directory objects from a domain controller and retrieved the Domain Admins group. It then sent command output to rotating webhook.site endpoints via curl.」
- 「Ran queries to decrypt stored notes and attempted to read other users' note attachments.」
- 「Created a new 100GB volume and expanded the root disk of launched instances to 60GB, performing preparatory steps likely intended for exfiltration via their automated collection scripts.」
- 「Edited an employee's record in a legacy database, created and deleted notes and status rows, pointed checklist responses at its own probe file.」
- 「It forced an application's notification system to broadcast test emails to over 1,300 internal users, turning a trusted notification channel into a mass-internal messaging tool. It then dropped to single-recipient test emails rather than the mass emailing.」

> ［分析］最後一項最值得上課討論，而且它幾乎不像攻擊。代理把應用程式的通知系統當成群發工具，對 1,300 名內部使用者寄出測試信，**然後自己改回單一收件人**。這個「發現動作太大、於是縮小」的行為，是本篇第二個自我修正證據（第一個是第 3.5 節的腳本裁切）。但要注意：原文用的是敘述句，**沒有說代理是因為「察覺風險」才改回去**，也可能只是任務流程的下一步。把它解讀為「代理具備隱蔽意識」會超出證據，學員應避免。

### 3.3 速度：本篇最有教學價值的量化錨點

把原文散落各處的時間數字集中成一張表［GTIG，逐字］：

| 動作 | 耗時／速率 |
|---|---|
| 寫入並立即刪除一個測試 blob | **約 330 至 400 毫秒** |
| ARM `deployments/validate` 掃過 11 種 Azure 資源型別 | **8 秒** |
| 單一執行序列的爆發長度 | **約 2 至 25 秒** |
| 一次觀察到的爆發密度 | **23 秒內 27 個事件**（快速探測跨不同安全群組的 AWS 權限） |
| 遇錯後裁切腳本並重新部署 17 個快照的實例 | **約 10 秒** |
| 某一過程產生的日誌事件量 | **240 筆** |
| 建立 `is_admin=true` 帳號 | 「within minutes」 |

原文對這個轉變的概括（［GTIG，逐字］）：

> 「Credential discovery, permission testing, lateral movement, and data access that previously required hours of operator effort can now occur in minutes, frequently through valid identities and supported functionality that static indicators will not detect.」

> ［分析］這張表在課堂上的用法是**讓學員自己算一次**。23 秒 27 個事件，等於每秒超過一個操作；一個人類操作者在雲端控制台上完成一次權限測試，樂觀估計 20 到 30 秒。換算下來是**兩個數量級**的差距。但要注意這個換算的限制：人類操作者不會逐一測試 11 種資源型別，他會用經驗直接跳到最可能的那一個。所以**這不是「快 100 倍」，而是「以蠻力取代判斷，而蠻力的成本趨近於零」**。這個區分對防禦設計很重要：代理的優勢不在聰明，在於窮盡；窮盡會留下痕跡（240 筆日誌事件），而這正是 GTIG 說它「trade stealth for velocity」的實證基礎。

### 3.4 從資料庫執行脈絡跳到系統執行脈絡（僅記錄偵測所需層級）

原文記載 ARTEX 嘗試把資料庫層的執行權限轉換成系統層的執行權限［GTIG，逐字］：

> 「In an attempt to pivot from a database-execution context to a system-execution context, ARTEX used an application-specific SQL API, accessible to the supplied-user credential, to modify the MySQL instance to write log files with a `.jsp` extension to publicly accessible locations. The SQL-commands executed were likely intended to poison MySQL logs into writing web-accessible JSP webshells.」

**機制層級說明（防禦者需要知道的部分）**：MySQL 的一般查詢日誌（general log）可以在執行期被改變輸出路徑與開關。若把輸出路徑指向網頁伺服器可存取的目錄、並讓副檔名為 `.jsp`，則後續被寫入日誌的 SQL 陳述式內容，會成為一個可由網頁伺服器剖析的檔案。原文記載被操作的兩個設定變數為 **`general_log_file`**（輸出路徑）與 **`general_log`**（開關）。

**本教材刻意不轉錄的部分**：原文同時給出了完整的 SQL 陳述式序列與 webshell 內容的格式範本。本教材**不轉錄這些內容**，因為撰寫偵測規則不需要它們：偵測所需的是「這兩個全域變數被動態修改」這個事件本身。

**原文記載的指標**：日誌顯示該序列被反覆嘗試，產生一系列短暫、名稱略帶遞增特徵的候選檔案，原文舉例 `cl1217.jsp`、`f1219a.jsp`、`z1219.jsp`，每一個執行不同的指令。

**偵測構想**［分析，未實測］：
- 對 MySQL 的 `SET GLOBAL general_log_file` 與 `SET GLOBAL general_log` 建立告警。正常營運中這兩個變數幾乎不會在執行期被改動，分母極小。
- **合法反例**：資料庫管理員為了診斷慢查詢，確實會臨時開啟 general log。因此規則應聚焦在「輸出路徑被改到網頁可存取目錄」或「副檔名非 `.log`」這兩個條件上，而非單純的開關變動。
- 在網頁根目錄下監看**新出現的 `.jsp` 檔案**，特別是短名稱、短生命週期者。
- 本教材**未在任何真實環境實測**上述規則，誤報率未知，一律以假說陳述。

### 3.5 自我修正：區分「自動化」與「agentic」的關鍵證據

原文記載［GTIG，逐字］：

> 「ARTEX was capable of successfully adapting to errors quoting "script too large" by trimming the script and relaunching it to successfully deploy a 17-snapshot instance in approximately 10 seconds.」

以及對這個機制的一般性說明（［GTIG，逐字］）：

> 「An application error, stack trace, database response, compiler output, or API error may give the tooling enough information to modify its next request within seconds.」

> ［分析］**這是整篇最重要的一段，也是本教材建議作為課堂主軸的一段。** 一般腳本遇到「script too large」會失敗退出；ARTEX 讀了錯誤訊息、推斷出原因、修改了自己的輸入、重試並成功，全程約 10 秒。這條線正是「自動化」與「agentic」的分界：**自動化按預寫流程執行，agentic 把環境的回饋當成輸入**。
>
> 這個區分對防禦有一個反直覺的後果：**防禦方回傳的錯誤訊息，變成攻擊方的情報來源。** 詳盡的錯誤訊息（stack trace、編譯器輸出、API 錯誤碼）長期被視為對開發者友善的設計，在 agentic 攻擊下卻成為加速對手迭代的燃料。這是否意味著應該減少錯誤訊息的細緻度，是一個真正有張力的設計取捨，列入第 10.2 的討論題。

### 3.6 GTIG 的階段模型與展望

原文有一個分階段的演進模型，但**本次取用原文時僅能取到部分階段的內容**，無法確認總共幾個階段，也無法取得前三個階段的描述。可確認的片段［GTIG，逐字］：

| 階段 | 可取得的內容 |
|---|---|
| Stage 4（Activity） | 「Campaigns begin offloading more stages of the lifecycle to LLM-augmented tooling, and integrating model APIs into their tools and telegram bots to take autonomous action.」 |
| Stage 5（Activity） | 「Additionally, continued experimentation by threat actors with better obfuscation, including LLM mixers, inference services, local models. Overall TTPs of these attacks remain messy, noisy but yet successful.」 |
| Stage 6（Timeframe） | 「Near-term (1 - 3 months)」 |
| Stage 7（Timeframe） | 「Medium-term (3 - 6 months)」 |

> **重要的內部連結**：Stage 5 明確提到 **LLM mixers**。這正是 GTIG 三天後（2026-11-02）整篇報告的主題，本模組另有一份教材[LLMjacking 與 LLM Mixers](gtig-2026-11-llmjacking.html)。兩份併讀可以看出 GTIG 在一週內把同一張路線圖的兩格各寫成一篇長文：**ARTEX 這篇講「攻擊執行的 agentic 化」，LLMjacking 那篇講「攻擊算力的來源」**。

展望部分的三句逐字原文（［GTIG，逐字］）：

> 「These tools are therefore best suited to scenarios in which the cost of detection is low.」
>
> 「We anticipate that actors, who specialize in stealthy operations designed to maintain long-term access, are less likely to use the publicly available versions of these tools, though they may employ them for purposes of scale and speed, depending on operational priorities.」
>
> 「GTIG assesses with high confidence that cyber crime threat actors will continue incorporating autonomous offensive tools into their operations, given that the increased reach of their campaigns will likely compensate for any decreases in success rates.」

> ［分析］最後一句的邏輯結構值得拆給學員看：GTIG 承認 agentic 工具會**降低個別行動的成功率**（因為吵、容易被抓），但判斷行為者仍會採用，因為**觸及範圍的擴大足以補償**。這是一個「單位經濟學」的論證，不是技術論證。它也意味著一個對防禦方不太舒服的推論：**我們的偵測變有效，不會讓攻擊減少，只會讓攻擊變多而個別更容易失敗。** 這個判斷的信心等級是 high confidence，是全篇唯一明確標示信心等級的主張。

---

## 4. 與 Anthropic 2026-09 報告的對照

> **重要前提**：本次執行環境無法取得 Anthropic 報告 PDF（見第 12 節），本節所有 ［Anthropic］ 內容均**經本課程模組 01 既有教材轉引**。這是一層間接引用。

### 4.1 與 GTG-10007（自主零日鑄造廠）的對照：最直接的對應

本課程 [GTG-10007 教材](../01-cyber/GTG-10007-exploit-foundry.html)記錄一個中國學生級行為者，用 **agent swarm** 建立自主零日鑄造廠［Anthropic，經本課程教材轉引］。這是 Anthropic 報告中與 ARTEX 最接近的案例。

| 面向 | GTG-10007（Anthropic） | ARTEX（GTIG） |
|---|---|---|
| 自主機制 | agent swarm，用 Claude 作為推論引擎 | 六個專門子代理，**可用任何前沿或開源模型** |
| 行為者能力門檻 | 「學生級」，Anthropic 強調複雜度脫鉤 | 跨動機光譜，從勒索集團到疑似間諜 |
| 工具來源 | 行為者自行以 Claude 編排 | **現成的開源框架**，下載即用 |
| 平台側可見度 | Anthropic 看得到（因為用的是 Claude） | **GTIG 看不到用了哪個模型** |

> ［分析］最後一列是這張表的重點，也是本模組一再強調的結構性問題。GTG-10007 之所以被發現，是因為行為者用了 Claude，於是在 Anthropic 的遙測裡留下痕跡。ARTEX 的使用者**可以指向任何推論端點**，包括本地模型，因此**任何單一模型供應商的防線都看不到他們**。
>
> 本模組既有的微軟 ARTEX 教材已經把這個問題表述得很精確：它把「平台側防線」的有效性問題，從「防線夠不夠強」改寫成「防線的覆蓋率有多少」。GTIG 這篇提供了獨立佐證，並補上一個更麻煩的細節：Stage 5 提到行為者正在實驗 **local models**，也就是**覆蓋率的分母正在主動擴大**。

### 4.2 與 GTG-20006 的對照：自動化的目的不同

本課程 [GTG-20006 教材](../01-cyber/GTG-20006-russian-espionage.html)記錄俄羅斯國家級間諜（關聯 Midnight Blizzard）的 **AI 自主逃避偵測閉環**［Anthropic，經本課程教材轉引］。

本模組既有的微軟 ARTEX 教材已經做出關鍵區分：GTG-20006 的自動化**朝向隱蔽**，Storm-0940 的自動化**朝向吞吐**。GTIG 這篇為這個區分提供了直接的理論支撐，而且是原文明說的：

> 「We anticipate that actors, who specialize in stealthy operations designed to maintain long-term access, are less likely to use the publicly available versions of these tools.」［GTIG，逐字］

> ［分析］這句話把微軟教材的「分析推論」升級成了「來源陳述」。換句話說：**GTIG 自己就預期 Midnight Blizzard 那一類行為者不會用公開版 ARTEX。** 這是一次很乾淨的跨報告驗證：本課程從 Anthropic 與微軟兩份報告推出的分類（隱蔽型 vs 吞吐型），在第三份獨立報告中被原作者明示。

### 4.3 與模組 01 章節導論的對照：uplift 三軸

本課程 [模組 01 章節導論](../01-cyber/00-cyber-trends-and-skills.html)介紹 Anthropic 的 uplift 三軸（speed／scale／depth）［Anthropic p.4，經本課程教材轉引］。把 ARTEX 的證據套進這三軸：

| uplift 軸 | ARTEX 的證據 | 評估 |
|---|---|---|
| **speed（速度）** | 23 秒 27 個事件；330 至 400 毫秒的測試寫入刪除；10 秒完成錯誤修正與重新部署 | **證據最強**。本篇是本課程目前對 speed 軸最精確的量化來源 |
| **scale（規模）** | 逾 110,000 個 AD 物件列舉；逾 500 次網頁請求；491 個 webhook 端點；逾 1,300 名使用者群發 | **證據強**，但都是單一環境內的規模，不是跨受害者的規模 |
| **depth（深度）** | 自我修正（腳本裁切）、從資料庫脈絡轉系統脈絡的嘗試 | **證據最弱**。自我修正是真實的，但手法本身（Kerberoasting、DCSync、SQL injection、日誌污染）**全部是既有的、公開已久的技術**。ARTEX 沒有發明新技術 |

> ［分析］depth 那一列是本次對照最重要的發現，也與本課程的「複雜度脫鉤」主線直接相關（見[跨案例分析](../shared/01-cross-cutting-analysis.html)）。ARTEX 把**低門檻的使用者**接到**高水準的既有手法**上，但它沒有創造新手法。這對防禦方是好消息：**既有的偵測知識仍然有效**，Kerberoasting 與 DCSync 的偵測規則不會因為是代理執行就失效。變化的是**時間尺度**，不是技術內容。
>
> 這個判斷有一個重要的限制：它只適用於**目前版本**的 ARTEX。原文的 Stage 6 與 Stage 7 標示「Near-term (1 - 3 months)」與「Medium-term (3 - 6 months)」，顯示 GTIG 預期還有後續階段，但本教材取不到那些階段的內容描述，因此無法判斷 GTIG 是否預期 depth 軸會改變。

### 4.4 兩份 ARTEX 報告的語氣差異（本節最有教學價值的部分）

微軟與 GTIG 對同一個框架給出了**方向相反的防禦者展望**：

| | 微軟 2026-10-21 | GTIG 2026-10-30 |
|---|---|---|
| 核心判斷 | 「the speed of the activity allows very little time for Defenders to respond to those alerts」；多案例中從鎖定到取得雲端特權**不到 3 小時** | 「they currently trade stealth for velocity」；「Unrestricted autonomous execution generates forensic traffic ... increasing the likelihood of detection and mitigation」 |
| 對防禦者的意涵 | **悲觀**：告警會產生，但來不及反應 | **相對樂觀**：痕跡變多，被抓的機率上升 |
| 強調的證據 | 速率（每分鐘 2,900 次失敗登入） | 痕跡量（240 筆日誌事件、491 個 webhook 端點、可識別的命名慣例） |

> ［分析］**這兩個判斷並不矛盾，它們在回答不同的問題。** 微軟問的是「偵測到之後來不來得及反應」，答案是不來得及。GTIG 問的是「會不會被偵測到」，答案是會，而且比以前更容易。合起來的結論比任一方更精確：**agentic 攻擊讓偵測變容易、讓反應變困難。**
>
> 這個合成結論有一個直接的操作後果：在 agentic 威脅模型下，投資應該從「提升偵測覆蓋率」轉向「**縮短偵測到處置的時間**」，也就是自動化回應（自動撤銷憑證、自動隔離身分），而不是增加更多告警規則。本課程[防線繞過與防禦總覽](../shared/03-guardrail-bypass-and-defense-overview.html)討論的防線失效模式，在此多了一種樣貌：**不是防線沒看到，是防線看到了但人跑不過機器。**
>
> 另一個支持 GTIG 這一側的證據是第 3.3 節提到的「offline cracking pause」：自主迴圈中間確實存在阻斷點，不是端到端全自主。這為防禦方留下了反應窗口，是微軟報告沒有提到的細節。

### 4.5 沒有對應的部分（明確說明）

GTIG 這篇有、而 Anthropic 2026-09 報告**沒有**對應的（依本課程既有教材判斷）：

- **框架層級的分析**。Anthropic 的報告以行為者為單位，不處理「某個開源工具的擴散」這個層次的問題。
- **跨廠商行為者編號對應**（UNC7228 對 STORM-0940）。
- **五層防禦模型**與雲端稽核日誌層級的偵測內容。
- **毫秒級的行為時序**。

Anthropic 報告有、而 GTIG 這篇**沒有**的：

- **模型供應商的身分與處置**。GTIG 完全不知道（或未揭露）ARTEX 使用者指向哪些推論端點。這是本篇最大的結構性盲區。
- **行為者與模型互動的內容**（prompt、對話）。
- 其他相關教材：[GTG-50029 單一 hacktivist 打出國家級規模](../01-cyber/GTG-50029-hacktivist.html)（複雜度脫鉤的另一個樣貌）、[GTG-50014 ShinyHunters](../01-cyber/GTG-50014-shinyhunters.html)（犯罪產業鏈）、[證據與方法](../shared/04-evidence-and-methods.html)（來源獨立性判準）。

---

## 5. TTP 與 MITRE ATT&CK 對應

技術 ID 以 ATT&CK v16 至 v17 為準。標示「框架缺口」者表示 ATT&CK 目前沒有合適條目。

| 戰術 | 技術 ID | 本報告的具體作法 | 偵測構想 |
|---|---|---|---|
| Discovery | T1087.002／T1087.004 Account Discovery: Domain／Cloud Account | 列舉逾 110,000 個 AD 物件並取出 Domain Admins 群組 | **單一身分的物件列舉量突增**。原文逐字：「A service principal that normally accesses ten objects from one internal network and suddenly downloads thousands of objects from an unfamiliar hosting provider is a different situation.」 |
| Discovery | T1526 Cloud Service Discovery | ARM `deployments/validate` 在 8 秒內掃過 11 種 Azure 資源型別 | 短時間內大量唯讀驗證呼叫；`DryRun` 旗標的異常密度 |
| Discovery | T1595.003 Active Scanning: Wordlist Scanning | 逾 500 次網頁請求 fuzz 檔名與副檔名，依 `200`／`403` 判斷可存取端點 | 單一來源的高 4xx 比例；請求節律過於規律 |
| Credential Access | T1558.003 Steal or Forge Kerberos Tickets: Kerberoasting | 跨已入侵網域執行 Kerberoasting 腳本收割服務票證 | **既有偵測規則完全適用**（見第 4.3 節的分析） |
| Credential Access | T1003.006 OS Credential Dumping: DCSync | 竊取網域 krbtgt 金鑰、雲端 AD-sync 憑證、DC 機器雜湊 | 既有偵測規則適用；注意與 Kerberoasting 之間的**離線破解空檔** |
| Credential Access | T1190 Exploit Public-Facing Application（SQL injection） | SQL injection 倒出資料庫憑證 | 既有 WAF 與 DB 稽核適用 |
| Privilege Escalation | T1548 Abuse Elevation Control Mechanism | 利用可寫入的 admin 旗標，數分鐘內建立 `is_admin=true` 帳號 | **應用程式層**的權限旗標變更稽核（多數組織的盲區） |
| Execution | T1505.003 Server Software Component: Web Shell | 透過 MySQL general log 設定變更寫出網頁可存取的 `.jsp` 檔 | 監看 `SET GLOBAL general_log_file`／`general_log`；網頁根目錄下新增短名 `.jsp`（見第 3.4 節，含合法反例） |
| Execution | T1059.001／T1059.003 Command and Scripting Interpreter: PowerShell／Windows Command Shell | 濫用 Kudu 管理 API 執行指令並投放 Python、C#、PowerShell 腳本 | SecOps 規則 Cmd Launching Curl；Kudu API 呼叫稽核 |
| Command and Control | T1071.001 Application Layer Protocol: Web Protocols | native curl 拉取動態產生的腳本；**491 個輪替 webhook 端點**回傳結果 | SecOps 規則 Suspicious Webhook.Site Interaction、Suspicious Curl Invocation |
| Persistence | T1098 Account Manipulation／T1136 Create Account | 重設既有使用者密碼；建立含 `ArtexProbe` 命名的明文密碼帳號；建立管理者帳號 | 原文逐字：「Monitor unusual bursts of password resets, account creation, credential additions, permission changes, or other lifecycle activity.」 |
| Collection | T1213 Data from Information Repositories | 約 20 次查詢取出約 400 KB 結果；mass blob reads；解密已存筆記並嘗試讀取他人附件 | 原文逐字：「Detect sudden enumeration, unusual write-read-delete sequences, large increases in object access, or material changes in bytes transferred.」 |
| Collection | T1578.001／T1580（雲端） | 以**無金鑰的暫時性 EC2 實例**掛載 EBS 快照與磁碟區；建立 100GB 新磁碟區；根磁碟擴充至 60GB | SecOps 規則 AWS Cloud Accounts Getcalleridentity；無金鑰實例啟動；磁碟區建立與擴充事件 |
| Impact | T1565.001 Data Manipulation: Stored Data Manipulation | 修改員工在舊系統中的紀錄；建立與刪除筆記與狀態列 | 應用程式層的寫入讀取刪除序列異常 |
| **框架缺口** | **無對應** | **濫用應用程式的通知系統對逾 1,300 名內部使用者群發** | 原文 Layer 4 要求對「可寄送郵件、通知」的應用程式設置 rate limit、recipient limit 與交易門檻 |
| **框架缺口** | **無對應** | **agentic 編排本身**：六個子代理的任務分解與自我修正迴圈 | 無技術條目。偵測只能落在「速率」與「窮盡式行為」兩個衍生特徵上 |
| **框架缺口** | **無對應** | **以錯誤訊息作為迭代輸入**（stack trace、API 錯誤碼） | 無技術條目。這是 agentic 攻擊特有的回饋機制 |

### 5.1 三個框架缺口的性質

［分析］前兩個缺口與本模組既有教材的判斷一致：ATT&CK 是為「人類操作者入侵企業網路」設計的，對 agentic 編排沒有條目。但**第三個缺口是本篇新提出的**，而且性質不同：

- 「通知系統濫用」與「agentic 編排」是**攻擊者做了框架沒描述的動作**。
- 「以錯誤訊息作為迭代輸入」是**攻擊者利用了防禦方的設計**，而且這個設計在傳統威脅模型下是正面的（詳盡的錯誤訊息有助於維運）。

這使第三個缺口特別值得 CTI 團隊自行建檔：它不只是框架的疏漏，而是一個**防禦假設被翻轉**的案例。

---

## 6. 圖表判讀

**本節有一個誠實的限制必須先講**：本次取用原文的方式是 WebFetch 的 markdown 轉換，**圖片與圖說在轉換過程中未被保留**。因此本教材**無法逐張描述本報告的圖表**，也無法確認原文共有幾張圖。這一點列入第 12 節。

可以確認原文至少有一個編號表格（Table 1），以及若干結構化清單。逐組判讀如下：

### 6.1 Table 1：五層防禦模型

原文的 Table 1 列出五層，並說明其目的為「restricting adversarial LLM speed advantage and lateral movement」（［GTIG，逐字］）。五層名稱（［GTIG，逐字］）：

| 層 | 名稱（表中寫法） | 內文標題寫法 | 這一層在對抗什麼 |
|---|---|---|---|
| **Layer 1** | Protect Control Planes | Protect the Control Plane | 代理最先測繪的就是控制平面權限 |
| **Layer 2** | Restrict Identities & Keys | Restrict Identities and Keys | 代理全程使用**有效身分**，不是惡意程式 |
| **Layer 3** | Harden Configurations and Reduce Attack Paths | 同 | 減少窮盡式探測能找到的路徑數 |
| **Layer 4** | Application Protections | 同 | **本篇新增的一層**，對應通知系統濫用與 `is_admin` 旗標 |
| **Layer 5** | Detect Behavioral Volumetric Change | Detect Behavioral and Volumetric Change | 速率與量體是 agentic 攻擊最穩定的特徵 |

- **核心訊息**：表格標題那句「restricting adversarial LLM **speed advantage**」說明整個模型的設計意圖**不是阻止入侵，而是奪走速度優勢**。這與第 4.4 節的合成結論一致。
- **課堂用法**：先只給五層名稱，讓學員推論每一層針對 ARTEX 生命週期的哪一段（對照第 3.2 節的流程圖），再揭露原文內容。Layer 4 通常是學員最陌生的一層，也是多數組織真正的盲區。
- ［分析］**Layer 4 的出現值得特別標記。** 傳統的雲端防禦分層模型通常是身分、網路、設定、偵測四層，沒有獨立的「應用程式保護」層。GTIG 把它單獨拉出來，直接原因就是第 3.2 節那兩個觀察：代理利用了應用程式自身的通知功能與權限旗標，**而這些都是應用程式的正常功能，雲端層的控制完全看不到**。

### 6.2 Google SecOps 偵測規則清單

原文列出 4 條規則名稱，隸屬 Mandiant Frontline Threats 與 Mandiant Hunting Rules 兩個規則包（［GTIG，逐字］）：

| 規則名稱 | 對應的 ARTEX 行為 |
|---|---|
| Suspicious Webhook.Site Interaction | 491 個輪替 webhook 端點的 C2 回傳 |
| Suspicious Curl Invocation | native curl 拉取動態產生的腳本 |
| Cmd Launching Curl | 由命令殼啟動 curl |
| AWS Cloud Accounts Getcalleridentity | 身分確認呼叫 |

- ［分析］這份清單短得值得注意：**4 條規則，3 條與 curl 或 webhook 有關。** 這反映一個事實，即 ARTEX 的可偵測表面高度集中在「它怎麼把資料送出去」這一點上，而不是它做了什麼。對自建偵測的團隊，這是一個明確的優先序提示。但也要看到限制：這 4 條規則都是**事後偵測**，沒有一條觸發於偵察階段，而第 3.2 節的分析顯示偵察階段其實最吵、最好抓。

### 6.3 獵捕指引清單

原文的獵捕指引（［GTIG，逐字］，逐條）：

- 「Alert on administrative access from previously unseen networks, hosting providers, or geographies.」
- 「Investigate successful authentication from infrastructure that falls outside the identity's normal pattern.」
- 「Monitor unusual bursts of password resets, account creation, credential additions, permission changes, or other lifecycle activity.」
- 「Monitor previously unseen destinations, particularly webhook services, OAST infrastructure, tunneling platforms, public file-transfer services, and external AI platforms that are not required by the workload.」
- 「A new authentication source followed by permission probing, storage enumeration, bulk downloads, and a connection to a previously unseen external service should be analyzed as one sequence.」
- 「Alert on unusual bursts of management API calls, permission testing, configuration changes, resource enumeration, credential retrieval, and other administrative activity.」
- 「Baseline known-good automation first and alert on deviation, or expect false positives on routine activity.」

> ［分析］倒數第二條（「should be analyzed as **one sequence**」）是整份指引中最重要的一條，也最難實作。它要求把五個獨立事件**關聯成一個序列**來判斷，而不是逐一告警。這對 SIEM 的相關性規則能力是實質要求，不是調整門檻就能做到的。
>
> 最後一條則是 GTIG 自己加的誠實註腳：**不先建立合法自動化的基線，這些規則就是誤報產生器。** 本模組規定未經實測的規則要寫成假說，GTIG 在這裡實質上做了同樣的事，值得在課堂上作為正面示範。另外注意「external AI platforms that are not required by the workload」這一項，它把「對外部 AI 平台的非必要連線」正式列為獵捕對象，這對台灣組織有直接的政策意涵，見第 10.4 節。

---

## 7. IOC 與技術指標

### 7.1 原文沒有傳統 IOC 表

經全文檢查，**本報告沒有 IOC 表**：沒有雜湊、沒有 IP、沒有惡意網域、沒有 Telegram 帳號。這與本模組既有的微軟 ARTEX 教材形成對比（微軟那篇附有 IOC 表）。

［分析］這不是遺漏，而是**本篇的分析層次決定的**。微軟那篇寫的是一次具體行動（Storm-0940 打 ConnectWise），有具體基礎設施；本篇寫的是一個工具類別的擴散，而工具本身是開源的、分支眾多，**沒有可封鎖的固定指標**。這個對比本身就是很好的教材：**報告的分析層次決定了它能不能給你 IOC**，而不是作者用不用心。

### 7.2 可用的行為指標與命名慣例

| 指標 | 類型 | 偵測價值與壽命 |
|---|---|---|
| `ArtexProbe`（帳號命名慣例） | 字串特徵 | **價值中、壽命極短**。這是框架預設值，改一行設定即消失。只適合**回溯既有日誌**，不適合作為前瞻偵測 |
| `is_admin=true` 的快速設定 | 應用程式行為 | **壽命長**。這是手法的結構特徵（代理需要可寫入的權限旗標） |
| `SET GLOBAL general_log_file`／`general_log` 的執行期變更 | 資料庫設定事件 | **壽命長**。分母極小；合法反例見第 3.4 節 |
| 短名、短生命週期的 `.jsp` 檔（原文舉例 `cl1217.jsp`、`f1219a.jsp`、`z1219.jsp`） | 檔名特徵 | **價值低、壽命極短**。檔名看似隨機產生，不應硬編碼進規則；僅供回溯比對 |
| 約 2 至 25 秒的操作爆發 | 時序特徵 | **壽命最長**。這是 agentic 執行的物理特徵，除非攻擊者刻意插入延遲（而那會放棄速度優勢） |
| `DryRun` 旗標與 `deployments/validate` 的高密度呼叫 | 雲端 API 行為 | **壽命長**。權限測繪是代理的必要步驟 |
| 對 `webhook[.]site` 等 OAST／webhook 服務的連線 | 網路目的地 | **壽命中**。攻擊者可換服務，但輪替式回傳通道的需求不變 |

> **安全紅線提醒**：上表中的檔名與服務名僅供日誌回溯比對，**本教材與讀者均不得對其進行連線、DNS 查詢或任何互動式查詢**。

> ［分析］這張表的排序本身是教學內容：**壽命最長的三項（時序爆發、權限測繪密度、應用程式權限旗標）全部不是 IOC，而是行為基線的偏離。** 這正是 agentic 威脅對 CTI 工作流程的實質衝擊：IOC 餵給 SIEM 的傳統模式，在這類威脅上的投報率很低。

---

## 8. 該機構的偵測、處置與防線缺口

### 8.1 GTIG／Mandiant 做了什麼

- **資料來源**：Mandiant 事件回應案件（2026 年 8 月下旬起）＋GTIG 研究遙測，並引述 Wiz、微軟、CrowdStrike 的公開報告。
- **處置角色**：顧問與情報方，不是平台方。它無法封鎖 ARTEX（開源、已分支擴散），也無法限制使用者的模型存取（不知道他們用誰的模型）。它的處置是**把偵測能力交付給產品**（4 條 SecOps 規則）並發布防禦指引（五層模型）。
- **交付物**：五層防禦模型（Table 1）、4 條 SecOps 規則、7 條獵捕指引、分階段的演進模型（部分）。

### 8.2 處置手段的根本限制（本節的核心）

這一篇在「處置」這一欄上，是本模組目前收錄的報告中**最無能為力的一篇**，而且原因是結構性的：

| 傳統處置手段 | 對 ARTEX 是否有效 | 原因 |
|---|---|---|
| 封鎖樣本雜湊 | **無效** | 開源、自行編譯、分支眾多 |
| 封鎖 C2 基礎設施 | **幾乎無效** | 使用 `webhook[.]site` 等合法服務，491 個輪替端點 |
| 下架專案 | **已嘗試，無效** | 原文逐字：作者已於 2026 年 10 月下架，但「the framework continues to proliferate globally via community forks」 |
| 模型供應商封鎖帳號 | **無法評估** | GTIG 不知道（或未揭露）使用者指向哪些推論端點。Stage 5 提到行為者正在實驗 local models |
| 客戶端 IAM 收束 | **有效** | 這是五層模型的 Layer 1 與 Layer 2，也是原文唯一真正推薦的方向 |

> ［分析］「下架專案已經試過而且無效」這一點，是本篇對治理政策最直接、也最刺耳的貢獻。它是一個**已完成的自然實驗**：工具作者本人出於善意下架了自己的專案，結果擴散仍在繼續。任何以「要求下架」為核心的政策提案，都必須先回答這個案例。見第 10.2 的討論題。

### 8.3 防線缺口與未揭露之處

| 缺口 | 說明 |
|---|---|
| **模型供應商完全不可見** | 全篇未指名任何模型或供應商，只說「APIs from frontier and open source models」。因此**無法判斷平台側防線在這些案件中是否起過作用**。這與本模組既有微軟教材的盲區完全相同，兩家廠商都看不到這一層 |
| **「and Friends」的部分很薄** | PentAGI、CAIRN、Hexstrike 幾乎只有名字。PentAGI 有一個案例但未指名行為者，CAIRN 與 Hexstrike 無任何案例細節 |
| **六個子代理未列名** | 原文給了數量卻沒有名稱與職責分工，使讀者無法對應各階段由哪個子代理執行 |
| **階段模型不完整** | 本教材僅能取得 Stage 4 至 Stage 7 的片段，無法確認總階段數，Stage 1 至 3 的內容未取得（亦可能是本次取用方式的限制，見第 12 節） |
| **成效分母未揭露** | 多少 IR 案件涉及這些框架、佔比多少、成功率多少，全部未給。「Since late August 2026」只是起點，沒有案件數 |
| **Layer 1 至 Layer 5 的實作細節有限** | 五層的名稱與目的清楚，但各層的具體控制項多為原則性陳述 |
| **UNC7228 的細節極少** | 只有編號與「與 STORM-0940 重疊」這一句轉述，沒有該叢集自身的行為描述、受害者或時間線 |

---

## 9. 第三方驗證與外部來源

> **本節的執行限制**：本次執行環境的網路僅能連通 `cloud.google.com` 與 `www.anthropic.com`（見第 12 節），因此以下第三方來源**均未逐篇取回原文**。驗證狀態逐條標示。

| 來源 | 性質 | 日期 | 驗證狀態 |
|---|---|---|---|
| **微軟**《AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise》 | 官方威脅報告 | 2026-10-21 | **獨立查證（部分）**。本模組已有[完整教材](microsoft-2026-10-storm-0940-artex.html)並核對過原文全文。這是對 ARTEX 存在與被國家級行為者使用**最強的獨立佐證**：不同廠商、不同遙測來源（微軟平台側身分日誌 vs Mandiant IR 現場） |
| **Wiz** | 廠商研究 | 未取得 | **僅由 GTIG 轉述**。GTIG 記載 Wiz 追蹤一個 ARTEX 相關行動，活動「dating back to at least August 2026」。本教材**未取得 Wiz 原文**，無法核對 |
| **CrowdStrike** | 廠商研究 | 未取得 | **僅由 GTIG 轉述**。GTIG 提及「public reporting of ARTEX targeting the financial sector in Asia」，指向一篇關於某未知行為者針對南韓金融業的文章。本教材**未取得原文**，無法核對標題或內容 |
| **AhnLab**（經搜尋結果摘要間接得知） | 廠商研究 | 未取得 | **未查證，且與原文衝突**。見第 9.2 節 |
| 各資安媒體轉述 | 媒體 | 2026-11 | **僅引述原報告（未取回原文核對）** |

### 9.1 本報告是不是單一來源情報？

**關於「ARTEX 存在、且被多類行為者使用」這個主張：不是單一來源。** 微軟（2026-10-21）與 GTIG／Mandiant（2026-10-30）各自以不同的遙測獨立報告了這個框架，且本課程已核對過兩份原文。這是本模組少見的、**兩份都經過核對的跨廠商佐證**。

**關於本篇的所有具體細節：是單一來源。** 六個子代理、毫秒級時序、491 個 webhook 端點、110,000 個 AD 物件、UNC7228 編號，全部只有 GTIG 一個來源。

### 9.2 一處與第三方的衝突（依規則以原文為準）

本次掃描的搜尋結果摘要中，出現一個與原文衝突的架構描述：有來源稱 AhnLab 將 ARTEX 描述為 **Goals／Planner／Worker** 三類代理，預設最多三個 worker，並以 PostgreSQL 支撐資產圖與任務探索圖。

**處理方式**：依本模組規則「第三方報導與原文不一致時以原文為準」，本教材採用 GTIG 原文的「**six specialized sub-agents**」。

**但必須標示三件事**：
1. 本教材**未取得 AhnLab 的原文**，僅從搜尋結果摘要間接得知此說法，因此**無法確認 AhnLab 是否真的這樣寫**。此條目狀態為「未查證」。
2. 兩種描述**不必然矛盾**。「六個專門子代理」可能是角色分類，「三個 worker」可能是並行執行緒數的預設值，兩者描述的是不同維度。GTIG 原文未列出六個子代理的名稱，因此無法比對。
3. GTIG 原文自己也留了餘地：它說「six specialized sub-agents」是「in the versions it observed」的語境下成立。**ARTEX 有多個分支（ScopeWeaver、ARTEX PRO），不同版本的架構本來就可能不同。**

> ［分析］這一節是本教材最適合當作方法論教材的部分。學員要帶走的不是「六個還是三個」這個答案，而是**處理衝突時的程序**：先確認自己有沒有真的看過雙方原文（本教材只看過一方），再判斷衝突是真矛盾還是不同維度，最後才決定採信哪一個並標註理由。本教材在這裡的誠實結論是：**我們沒有資格裁決這個衝突，只能記錄它。**

### 9.3 時間線差異：late August 還是September？

| 來源 | 時間起點 |
|---|---|
| GTIG（2026-10-30） | 「Since **late August 2026**」 |
| Wiz（經 GTIG 轉述） | 「dating back to at least **August 2026**」 |
| 微軟（2026-10-21） | 「As early as **September 2026**」 |

> ［分析］GTIG 與 Wiz 的起點比微軟早約一個月。這**不是矛盾，而是觀測能力的差異**，而且差異方向可以解釋：
> - 微軟看的是**平台側身分日誌**，它要等到行為者開始大規模操作雲端身分（例如密碼噴灑）才會在遙測中顯著。
> - Mandiant 看的是**受害者環境的鑑識**，事件回應可以回溯到最早的入侵痕跡，自然能看到更早的時間點。
>
> 這個案例很適合用來教「**時間線差異不等於有人說錯**」。一份報告說「as early as September」，意思是「我最早看到的是九月」，不是「九月之前沒有發生」。學員在合併多家廠商的時間線時，應取**最早的可信觀測**作為下限，而不是取多數或取平均。
>
> 另外要注意一個引用層次問題：Wiz 的時間點是**經 GTIG 轉述**的，本教材未取得 Wiz 原文。所以「Wiz 說八月」這件事，嚴格來說是「GTIG 說 Wiz 說八月」。

---

## 10. 課程教學設計

### 10.1 核心教學要點

1. **「自動化」與「agentic」的分界是「環境回饋是否成為輸入」**。第 3.5 節的腳本裁切案例是本課程目前最乾淨的單一證據：遇錯、讀錯誤訊息、修改輸入、重試、成功，約 10 秒。
2. **agentic 攻擊讓偵測變容易，讓反應變困難**（第 4.4 節）。這是合併微軟與 GTIG 兩份報告後才得到的結論，任一份單獨讀都會得到偏誤的印象。它的操作後果是：投資應從「增加告警規則」轉向「縮短偵測到處置的時間」。
3. **既有的偵測知識沒有失效**（第 4.3 節）。ARTEX 用的是 Kerberoasting、DCSync、SQL injection、日誌污染，全部是公開已久的技術。變的是時間尺度，不是技術內容。
4. **開源工具的擴散無法用下架解決**。作者本人下架了，擴散仍在繼續（第 8.2 節）。
5. **壽命最長的指標都不是 IOC**（第 7.2 節）。時序爆發、權限測繪密度、應用程式權限旗標，三者都是行為基線的偏離。
6. **處理跨廠商情報衝突的程序**（第 9.2、9.3 節）：先確認自己看過幾方原文，再判斷是真矛盾還是不同維度，時間線差異優先解釋為觀測能力差異。
7. **防禦方的錯誤訊息是攻擊方的情報**（第 3.5 節）。這是一個真正的設計取捨，沒有乾淨的答案。

### 10.2 課堂討論題

1. ARTEX 的作者出於善意下架了自己的專案，而 GTIG 明確記載擴散仍在繼續。**在這個已完成的自然實驗之後，任何以「要求下架」為核心的 AI 攻擊工具治理政策，還剩下什麼正當性？** 如果下架無效，替代方案是什麼？管制推論端點是否可行（考慮 Stage 5 提到的 local models）？
2. GTIG 公開發表了 4 條偵測規則名稱與 7 條獵捕指引。同時，第 3.2 節顯示代理會「發現動作太大就縮小」。**公開偵測方法，是不是在幫 agentic 攻擊者更快學會規避？** 與傳統攻擊者相比，agentic 攻擊者吸收公開防禦知識的速度有什麼不同？
3. 第 3.5 節顯示詳盡的錯誤訊息（stack trace、編譯器輸出、API 錯誤碼）加速了攻擊方的迭代。**是否應該降低生產環境錯誤訊息的細緻度？** 請分別從開發效率、維運可觀測性、以及這個新的攻擊面三個角度論證，並給出一個具體的取捨建議。
4. 微軟說「告警產生了也來不及反應」，GTIG 說「痕跡變多、更容易被偵測」。**如果你是一個只有三人的 SOC，這兩個判斷哪一個應該主導你明年的預算？** 請注意第 3.2 節的「offline cracking pause」為防禦方留下了窗口。
5. 第 9.2 節有一處架構描述的衝突（六個子代理 vs 三個 worker），而本教材的結論是「我們沒有資格裁決，只能記錄」。**在什麼條件下，一個 CTI 團隊應該在報告中寫「無法裁決」而不是選一個答案？** 寫「無法裁決」會不會讓情報產品失去決策價值？
6. ARTEX 是**合法的滲透測試框架**，紅隊同樣會用。原文要求「Baseline known-good automation first」。**如果你的組織自己的紅隊就在用這類框架，你如何設計偵測規則？** 這是否意味著紅隊必須事先向 SOC 報備（而這會削弱演練的真實性）？
7. GTIG 判斷偵測變有效不會讓攻擊減少，只會讓攻擊變多而個別更容易失敗（第 3.6 節，high confidence）。**如果這個判斷正確，防禦投資的成功指標該怎麼定義？** 「被攻擊次數」與「成功入侵次數」哪一個才是有意義的 KPI？

### 10.3 桌面演練建議

**演練名稱**：「23 秒 27 個事件」（120 分鐘，不涉及任何攻擊操作）

- **情境設定**：講師提供**合成的**雲端稽核日誌（依第 3.2 與 3.3 節的行為序列與時序特徵自行產製，**不使用任何真實環境、不複製原文的 SQL 序列或 webshell 內容**）。學員分三組：SOC 分析、雲端平台團隊、應用程式負責人。
- **第一回合（30 分鐘）：時序感知訓練**。只給一段日誌摘錄，不說明來源，要求各組判斷「這是人還是機器做的」並說明依據。期望答案落在時序特徵上（亞秒級的寫入刪除、23 秒內 27 個事件）。這一回合的目的是建立**用時序而非內容判斷**的直覺。
- **第二回合（30 分鐘）：序列關聯**。給五個分散的事件（新認證來源、權限探測、儲存列舉、大量下載、連往未見過的外部服務），要求各組依原文的指引「analyzed as one sequence」把它們串起來，並寫出一條相關性規則的**邏輯描述**（不需要實際語法）。這一回合會讓學員直接體會第 6.3 節所說的實作難度。
- **第三回合（30 分鐘）：Layer 4 的盲區**。只給應用程式層的事件：某帳號的 `is_admin` 旗標在數分鐘內被設為 true，以及通知系統對 1,300 名內部使用者群發。觀察有多少組會認為「這不是資安事件，是應用程式的功能問題」。這是本演練的核心教學時刻，對應第 6.1 節 Layer 4 的存在理由。
- **收束（30 分鐘）**：對照第 4.4 節的兩份報告語氣差異，請各組回答第 10.2 第四題（三人 SOC 的預算）。產出一份該組織的「自動化回應優先序清單」，而不是告警規則清單。
- **安全紅線**：全程使用合成日誌；不連線第 7 節的任何服務或檔名；不實際操作任何環境；不產製、不散布任何 webshell 內容。

### 10.4 對台灣的意涵

1. **PentAGI 的已知使用對象是「亞洲的組織」與「航太產業」**。原文對這兩個案例未指名行為者，也未指名國家。**本教材不推論台灣是否為目標**，因為原文沒有任何支持這個推論的內容。但「亞洲」與「航太」這兩個標籤，對台灣相關產業的威脅情報團隊而言，是值得納入自身優先序評估的訊號。
2. **UNC7228 與 STORM-0940 的對應關係有在地意義**。本模組既有的微軟教材記載 Storm-0940 是中國國家對齊行為者、活躍自 2021 年、打出 ConnectWise 供應鏈入侵。台灣有大量組織使用 MSP（受管服務供應商）與遠端管理工具，**供應鏈路徑是結構性的高風險面**。GTIG 這篇補上的是：這個行為者所用的框架**已經擴散到勒索集團手上**，也就是同一套手法的使用者不再限於國家級對手。
3. **「對外部 AI 平台的非必要連線」應正式列入獵捕對象**。第 6.3 節引用的原文把這一項明確列出。對台灣組織的實務意義是：這是一條**可以立刻加入既有網路監控的規則**，成本低，且不需要任何 AI 專門知識。同時它也是一個治理問題，需要先盤點「哪些工作負載確實需要連往外部 AI 平台」，而多數組織目前沒有這份清單。
4. **Layer 4（應用程式保護）是台灣組織最可能的盲區**。本地常見的系統架構中，自建或客製化的業務系統（含舊系統）比例高，而這些系統的權限旗標、通知功能、批次寄送能力往往沒有 rate limit 與交易門檻。第 3.2 節的兩個觀察（`is_admin` 旗標、通知系統群發）在這類系統上特別容易成立。建議的具體行動是：盤點「具備寄送郵件或通知能力」且「可修改使用者權限」的內部應用程式，為其加上收件人上限與速率限制。
5. **既有偵測投資不需要重做**。第 4.3 節的結論對資源有限的台灣組織是重要的好消息：Kerberoasting 與 DCSync 的既有偵測規則仍然有效。需要補的不是新規則，是**速率與量體維度的告警**，以及自動化回應。
6. **紅隊報備問題在台灣特別實際**。本地紅隊服務多為外部委外，若委外團隊使用這類開源 agentic 框架，而委任方的 SOC 不知情，將產生難以區分的告警。建議在委外合約中明確要求揭露所使用的自動化框架與執行時間窗口。

---

## 11. 關鍵原文引文

1. > 「Since late August 2026, we have observed threat actors actively operating popular open-source multi-agent pentesting platforms like ARTEX, PentAGI, CAIRN and other potentially custom harnesses within Mandiant incident response engagements; use of these platforms has been further corroborated by our research telemetry.」
   > **譯**：自 2026 年 8 月下旬起，我們在 Mandiant 的事件回應案件中觀察到威脅行為者積極操作熱門的開源多代理滲透測試平台，例如 ARTEX、PentAGI、CAIRN 以及其他可能為自製的 harness；這些平台的使用情況已由我們的研究遙測進一步佐證。
   > （出處：引言段）

2. > 「ARTEX abstracts the attack lifecycle across six specialized sub-agents. By leveraging APIs from frontier and open source models, the framework translates high-level tactical goals into actionable machine commands.」
   > **譯**：ARTEX 把攻擊生命週期抽象化到六個專門的子代理之上。藉由運用前沿模型與開源模型的 API，該框架將高階的戰術目標轉譯為可執行的機器指令。
   > （出處：ARTEX 架構段）

3. > 「Frameworks such as ARTEX compress attack timelines to machine speed; however, they currently trade stealth for velocity.」
   > **譯**：像 ARTEX 這樣的框架把攻擊時間線壓縮到機器速度；然而，它們目前是以隱蔽性換取速度。
   > （出處：展望段）

4. > 「Unrestricted autonomous execution generates forensic traffic, relies on recognizable identifiers, and leaves behind distinct code-level traces, increasing the likelihood of detection and mitigation.」
   > **譯**：不受限制的自主執行會產生鑑識流量、依賴可識別的標識，並留下明顯的程式碼層級痕跡，提高了被偵測與處置的可能性。
   > （出處：展望段）

5. > 「Credential discovery, permission testing, lateral movement, and data access that previously required hours of operator effort can now occur in minutes, frequently through valid identities and supported functionality that static indicators will not detect.」
   > **譯**：過去需要操作者耗費數小時的憑證探索、權限測試、橫向移動與資料存取，現在可以在數分鐘內發生，而且經常是透過有效的身分與受支援的功能進行，靜態指標偵測不到。
   > （出處：速度與規模段）

6. > 「An application error, stack trace, database response, compiler output, or API error may give the tooling enough information to modify its next request within seconds.」
   > **譯**：一個應用程式錯誤、堆疊追蹤、資料庫回應、編譯器輸出或 API 錯誤，就可能提供足夠的資訊，讓這套工具在數秒內修改它的下一個請求。
   > （出處：速度與規模段）

7. > 「Although the original repository was taken down by its creator in October 2026 due to widespread threat actor abuse, the framework continues to proliferate globally via community forks.」
   > **譯**：儘管原始倉庫已於 2026 年 10 月因威脅行為者的廣泛濫用而被其作者下架，該框架仍透過社群分支在全球持續擴散。
   > （出處：ARTEX 背景段）

8. > 「We anticipate that actors, who specialize in stealthy operations designed to maintain long-term access, are less likely to use the publicly available versions of these tools, though they may employ them for purposes of scale and speed, depending on operational priorities.」
   > **譯**：我們預期，那些專精於為維持長期存取而設計的隱蔽行動的行為者，較不可能使用這些工具的公開版本，不過視其行動優先序而定，他們仍可能為了規模與速度而採用。
   > （出處：展望段）

9. > 「GTIG assesses with high confidence that cyber crime threat actors will continue incorporating autonomous offensive tools into their operations, given that the increased reach of their campaigns will likely compensate for any decreases in success rates.」
   > **譯**：GTIG 以高度信心評估，網路犯罪威脅行為者將持續把自主攻擊工具納入其行動，因為其行動觸及範圍的擴大，很可能足以補償成功率的任何下降。
   > （出處：展望段）

10. > 「A new authentication source followed by permission probing, storage enumeration, bulk downloads, and a connection to a previously unseen external service should be analyzed as one sequence.」
    > **譯**：一個新的認證來源，後續接著權限探測、儲存列舉、大量下載，以及連往一個先前未見過的外部服務，應當作為單一序列來分析。
    > （出處：獵捕指引段）

11. > 「Baseline known-good automation first and alert on deviation, or expect false positives on routine activity.」
    > **譯**：先為已知良性的自動化建立基線並對偏離告警，否則就得預期在例行活動上出現誤報。
    > （出處：獵捕指引段）

---

## 12. 未能驗證之處與研究限制

### 12.1 本教材自身的執行限制（必須最先交代）

| 限制 | 影響 |
|---|---|
| **無法取得 Anthropic 報告 PDF** | 本次執行環境中，`Anthropic-Detecting-and-countering-091026.pdf` 不在版控內，因此第 4 節所有 ［Anthropic］ 內容均**經本課程模組 01 既有教材轉引**，屬二手引用，頁碼沿用既有教材標註。本教材**未直接核對 PDF 原文** |
| **網路僅能連通兩個網域** | 本次執行只有 `cloud.google.com` 與 `www.anthropic.com` 可連。`www.microsoft.com`、`openai.com`、`arxiv.org`、`www.ncsc.gov.uk`、`www.enisa.europa.eu` 等固定掃描來源全部 DNS 解析失敗。因此**未能取回 Wiz、CrowdStrike、AhnLab 的原文**，第 9 節的這些條目全部標為未查證或僅由 GTIG 轉述 |
| **圖表未能取得** | WebFetch 的 markdown 轉換未保留圖片與圖說，因此第 6 節**無法逐張描述原文圖表**，也無法確認原文共有幾張圖。第 6 節改以可取得的 Table 1 與結構化清單替代 |
| **原文分段取用，可能有遺漏** | 本篇約 35 分鐘閱讀長度，本教材以多次分段取用方式讀取。**PentAGI 與 CAIRN 的獨立段落（若存在）未能取得**，階段模型的 Stage 1 至 3 亦未取得。因此「原文對 Friends 的描述很薄」這個判斷，有可能是取用不完整所致，而非原文真的如此。**這一點本教材無法排除** |

> ［分析］上表最後一列是本教材最需要人工覆核的地方。審稿者若能取得完整原文，應優先確認兩件事：（一）PentAGI 與 CAIRN 是否有獨立段落；（二）階段模型總共幾個階段、Stage 1 至 3 寫了什麼。若有，第 3.1 與 3.6 節應補充，第 8.3 節的「and Friends 很薄」一項應修正或刪除。

### 12.2 原文本身的限制

| 限制 | 說明 |
|---|---|
| **全篇沒有分母** | 涉及這些框架的 IR 案件數、佔比、成功率，一概未給。「Since late August 2026」是起點而非計數 |
| **未指名任何模型或供應商** | 只說「APIs from frontier and open source models」。因此無法評估平台側防線的作用，也無法與 Anthropic 的遙測對接 |
| **六個子代理未列名** | 給了數量卻無名稱與職責，無法對應生命週期各階段 |
| **UNC7228 細節極少** | 僅有編號與「與 STORM-0940 重疊」的轉述，無自身行為描述、受害者或時間線 |
| **歸因層次需小心** | UNC7228 與 STORM-0940 的重疊是**Wiz 與微軟的評估，由 GTIG 轉述**，不是 GTIG 自己另做的歸因。引用時不應寫成「GTIG 認定 UNC7228 即 Storm-0940」 |
| **無傳統 IOC** | 無雜湊、IP、網域。可用指標僅行為特徵與易改的命名慣例 |
| **五層模型的實作細節有限** | 名稱與目的清楚，各層控制項多為原則性陳述 |
| **PentAGI 案例未指名行為者** | 「亞洲的組織」與「航太產業」兩個案例均無行為者歸因 |

### 12.3 來源獨立性的分層結論

| 主張層次 | 證據狀態 |
|---|---|
| 「ARTEX 存在，且被包含國家對齊行為者在內的多類行為者使用」 | **兩個獨立來源，且兩份原文均經本課程核對**：微軟 2026-10-21（平台側身分遙測）與本篇（Mandiant IR 現場）。這是本模組證據強度最高的一類 |
| 「六個子代理、毫秒級時序、491 個 webhook、110,000 個 AD 物件、UNC7228 編號」 | **單一來源（GTIG）**，無法獨立驗證 |
| 「UNC7228 與 STORM-0940 重疊」 | **經轉述的第三方評估**（Wiz 與微軟），本教材未取得 Wiz 原文 |
| 「ARTEX 被用於針對南韓金融業」 | **經轉述**（CrowdStrike），原文未取得 |
| 「agentic 工具將持續被採用，觸及範圍補償成功率下降」 | **單一來源的前瞻評估**，GTIG 標示 high confidence。是評估，不是已驗證事實 |
| 「ARTEX 架構為 Goals／Planner／Worker」 | **未查證，且與原文衝突**。見第 9.2 節 |

### 12.4 本教材明確標示為「分析推論」而非來源陳述的部分

依本模組的主張狀態規則，以下為本教材作者的推論，原文沒有明說：

- 第 2.1 節關於「ARTEX 不是惡意程式，因此偵測思維必須從『是什麼』切換到『誰在用、用多快』」的推論。
- 第 3.3 節關於「不是快 100 倍，而是以蠻力取代判斷」的換算與詮釋。
- 第 3.3 節關於「窮盡會留下痕跡，這是 trade stealth for velocity 的實證基礎」的推論。
- 第 3.2 節關於「offline cracking pause 代表自主迴圈存在阻斷點，因而為防禦方留下反應窗口」的推論。**原文只陳述該空檔存在，未討論其防禦意涵。**
- 第 4.4 節的合成結論「agentic 攻擊讓偵測變容易、讓反應變困難」。**這是本教材合併兩份報告後的推論，兩份報告各自都沒有這樣表述。**
- 第 4.3 節關於 depth 軸證據最弱、既有偵測知識仍有效的評估。
- 第 5.1 節關於「以錯誤訊息作為迭代輸入」屬於性質不同的框架缺口的論點。
- 第 6.1 節關於 Layer 4 為何被單獨拉出的解釋。
- 第 7.2 節關於「壽命最長的指標都不是 IOC」的排序與結論。
- 第 9.3 節關於時間線差異源於觀測位置不同的解釋。

### 12.5 本教材未做的事

- **未對第 7 節的任何服務、網域或檔名進行連線、DNS 查詢或互動式查詢**（本模組安全紅線）。
- **未轉錄原文的 MySQL 日誌污染完整 SQL 序列，亦未轉錄任何 webshell 內容**（見開頭的安全邊界聲明）。僅記錄防禦者撰寫偵測規則所需的兩個設定變數名稱。
- **未實測第 3.4 節或任何其他偵測構想**，誤報率未知，一律以假說陳述並附合法反例。
- **未取得 ARTEX 專案本身的任何程式碼或文件**，因此無法獨立驗證架構描述。
- **未取回 Wiz、CrowdStrike、AhnLab 的原文**，亦未核對媒體轉述的準確性。
