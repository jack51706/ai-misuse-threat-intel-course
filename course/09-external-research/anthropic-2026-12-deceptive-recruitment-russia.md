# Anthropic《Disrupting the use of Claude in a deceptive recruitment operation for Russia's war in Ukraine》（2026-12）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[Disrupting the use of Claude in a deceptive recruitment operation for Russia's war in Ukraine](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia) ｜ 整理日期：2026-12-21
>
> 證據邊界：本教材核對 Anthropic 官方該篇原文（含十六個章節標題、GTG-23003 定性、Skala Technologies LLC 歸因段落、Claude 各階段用途、拒絕事例、招募漏斗與腳本重建表、OneClickVisa 應用程式靜態分析結論、金流與費用數字、跨境路線、FSB 與 DOSAAF 接觸、規避偵測手法、附隨影響力行動、公司背景、處置與後續，以及 Meta 撰寫的平台段落）。本教材**未取得**：Anthropic 隨報告發布的 IoC 下載檔與 YARA 規則原始檔本身（原文列出的指標已逐一抄錄於第 7 節，但下載檔未取得）、OneClickVisa／ReloCare 應用程式的任何樣本、Skala CRM 的任何原始碼、受害者端的任何證詞或鑑識、INPACT 的調查產出，以及 OpenAI 與 Meta 各自完整報告的原文全文（見第 9 節與第 12 節的取得限制）。本教材**不取得也不轉錄**可操作內容：原文的規避手法（對 Facebook 爬蟲 IP 回傳錯誤頁）與「Export to FSB」模組只描述其治理與偵測意義，不重述實作；應用程式的指令集只取總數與行為類別，不列舉指令。第 4 節的對照、第 5 節的 ATT&CK 映射、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。全程未對任何指標連線、解析或查詢。

## 1. 一頁速覽

- **學習目標：**這是模組 09 收錄的第一份**與課程主體同一編號體系、但主報告沒有收錄**的 Anthropic 威脅情報案例。原文明白給出代號 **GTG-23003**，並重申定義：「Generative Threat Groups, or GTGs, are our internal designators for actors we've observed misusing our models.」換句話說，2026-09-10 那份 154 頁報告不是終點，**GTG 序列在持續增長**，而本案是其後第一個獨立成篇的新案例。
- 2026-12-15 發布，分類 Security，主題標記 Threat Intelligence 與 National security，由 Anthropic 的 Threat Intelligence 與 Safeguards 團隊撰寫，**未掛個人作者**。報告內含 **Meta 自行撰寫的一整節**，且原文指出 OpenAI 另行發布了自己的報告。這是本課程目前所見**第一份三家 AI 供應商同日就同一行動協同揭露**的案例。
- **行動性質是「欺騙式招募」（deceptive recruitment），不是傳統網路入侵。**以不實的一年期俄羅斯武裝部隊「非戰鬥」職缺契約，誘使低所得國家的求職者前往俄羅斯。原文對欺騙的定性極為直接：「the operation never intended to make the one-time payment in full」。
- **歸因到一家掛牌公司。**Anthropic 以 high confidence 認定行動由莫斯科軟體公司 **Skala Technologies LLC** 執行，並稱：「Our investigation found that this business was a front for the military recruitment operation.」公司登記日為 **2026-07-23**，但原文同時指出：「The recruitment operation is older than the company itself.」
- **本篇最重要的方法論句子，要逐字背下來：**「**most of the operation's activity on Claude would have seemed routine for a small software company**」，以及結論節的「**When a deceptive operation is broken into small tasks, each one can seem innocuous on its own.**」這把課程主報告一再出現的「分解式繞過」從推論升級為**供應商自承的偵測難題**。
- **AI 在這裡扮演的是整間公司的後勤，不是攻擊工具。**Claude 被用來建置並維護自架 CRM（含以「travel readiness」為標的的評分）、產出 52 人規模的薪資表與每日報表與績效儀表板、撰寫英法西三語招募腳本、建置 OneClickVisa Android 應用程式（含一個名為「Export to FSB」的篩查模組與 USDT 錢包與虛擬卡）、規劃「recruits were less likely to be stopped or turned back」的中轉路線、演練邊境問答、以及搭建一組假新聞網站。原文明說 **Claude 沒有被觀察到撰寫那些文章本身**。
- **應用程式同時是監控工具。**原文：「Our investigation found that OneClickVisa also functions as a surveillance tool.」靜態分析結論為「The app responds to 35 commands, which trigger 26 different actions.」含最長五分鐘的錄音，以及「lost mode」下約每 30 秒回報位置。**Claude 被指示建置其中的「Export to FSB」篩查模組**，該模組比對姓名、出生日期與護照資料。
- **可引用的量化錨點（全部來自原文）：**至少 52 人受僱、約 30 人為莫斯科五處辦公室的支薪員工；2026 年 9 月約 **190 人進入漏斗**，至少 **61 人**辦理簽證，至少 **15 人**被記錄抵達俄羅斯，**1 人**被記錄入伍；2026-08-27 以 **390 美元**廣告換得 **1,153 個 leads**，約**每個 0.34 美元**；每位經理每日配額 **30 個 leads**、每月至少送 **3 人**到俄羅斯；公司每名成功入伍者收取約 **240 萬至 340 萬盧布**（約 29,000 至 41,500 美元），另有與入伍者綁定的 DOSAAF 款項約 **50 萬盧布**（約 6,100 美元）；推薦獎金每人 **1,000 美元**。
- **偵測與處置：**2026 年 9 月由自動化系統標記一個帳號，該帳號**已活躍約三個半月**；Anthropic 辨識並封禁至少 **12 個**相關帳號，並發布 IoC 與一條 **YARA 規則**。原文自承：「individual account bans aren't enough to stop these networks」。
- **這份研究在課程裡要教什麼：**（一）**當濫用被拆解成一間正常公司的日常工程需求時，平台側遙測看到的是什麼**，以及為什麼帳號層級封禁註定不足；（二）**一個案例可以同時落在詐騙、影響力行動與監控三個危害領域**，課程的七族分類在這裡會同時觸發三格，這本身就是分類法的壓力測試；（三）**三家供應商同日協同揭露**改變了「單一來源情報」的判讀前提，但要分清楚哪些主張真的有兩套獨立遙測支撐。
- 限制：平台側遙測為主，受害者端無任何直接證詞；原文自承無法確認薪資是否發放、DOSAAF 款項是否真的支付、軍方信函是否為真實政府文件、中轉樞紐是否行賄、俄方帳戶的初始入金者是誰；Anthropic **未直接接觸任何受害者**；本教材亦**未能取得** OpenAI companion 報告原文（網路政策阻擋，見第 12 節）。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | **Anthropic**，Threat Intelligence 與 Safeguards 團隊；**未掛個人作者**。內含 **Meta 撰寫的一節**（原文章節標題「How Meta platforms were used in the operation」） |
| 發布日期 | **2026-12-15** |
| 分類與主題 | Security；主題標記 Threat Intelligence、National security |
| 文件形式 | Anthropic 官網長篇報告，章節編號自 `01 Overview of the operation` 起，**共 16 個章節標題**（清單見第 3.1 節）。含**約 21 項圖像與圖說**（見第 6 節），另隨報告提供 **IoC 下載檔與 YARA 規則** |
| 行為者代號 | **GTG-23003**。原文重申 GTG 定義：「our internal designators for actors we've observed misusing our models」 |
| 歸因 | **Skala Technologies LLC**（莫斯科軟體公司），**high confidence**，定性為 front |
| 涵蓋期間 | 無統一宣告。可回推：被封禁帳號**活躍約三個半月**至 2026 年 9 月；量化漏斗數字取自 **2026 年 9 月**；廣告成本錨點為 **2026-08-27**；公司登記 **2026-07-23**，但行動早於公司 |
| 涉及的模型 | 原文未指名具體模型版本，僅稱 Claude |
| 受害者 | 低所得國家的經濟弱勢求職者：原文點名 **Zimbabwe、Eswatini、DRC、Botswana、Ecuador**，另稱「at least 10 others」。Meta 的一節另述重心在 Southern Africa，並嘗試擴及 Asia、Eastern Europe、Latin America、Middle East |
| MITRE ATT&CK | **原文未提供任何 ATT&CK 映射**。第 5 節為本教材映射 |
| IOC | **有**，原文正文列出網域、IP 與社群帳號 ID，另隨報告提供 IoC 檔與 YARA 規則 |

**體裁判讀（本教材分析）：**這篇的體裁與課程主報告的單案例段落**不同**，更接近一份**獨立的調查報告**：它不只記錄「Claude 被拿來做什麼」，還重建了整個組織（組織圖、五處辦公室、52 人編制、薪資與配額）、金流（每名入伍者的費用區間、DOSAAF 款項、推薦獎金）、跨境動線（多跳路線與機場）與附隨的資訊環境操作（假新聞站台）。主報告的案例多半止於「攻擊生命週期與 AI 用途」加「處置」。

這個體裁差異有三個後果：

1. **平台遙測不是唯一證據來源。**公司登記資料、組織圖、路線圖與金流數字不可能只從 Claude 對話取得，原文也未宣稱如此。這意味著本案的證據基礎是**平台遙測加上開源與第三方調查的混合體**，而原文沒有逐項標示哪個數字來自哪一側。這是第 9 節與第 12 節的核心待查點。
2. **它示範了「協同揭露」的報告結構。**把 Meta 的敘述原樣納入同一篇，而非只引用，等於在文本層面做了跨平台對照。這正是模組 09 導論所要求的橫向比較，只是這次由供應商自己先做了一次。
3. **它把一個非網路攻擊的案例，放進了網路威脅情報的格式裡。**受害者是人，不是系統；「入侵」是一份契約，不是一台主機。課程若只用網路作戰的框架讀它，會漏掉最關鍵的傷害。

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| Claude 各階段用途與拒絕事例 | **Anthropic 平台遙測的直接觀測** | **最高**。這是 Anthropic 唯一有原生可見性的一側 |
| 帳號數（至少 12 個）、活躍三個半月、自動化系統標記 | Anthropic 自家系統記錄 | **最高** |
| 2026 年 9 月漏斗數字（190／61／15／1） | 原文未說明取自何處，措辭為「recorded」 | **中高**。數字具體且用「至少」設下界，但**來源側未揭露**，可能來自行動自己的 CRM 內容 |
| 廣告成本（390 美元換 1,153 leads） | 同上，具體到單日 | **中高**，來源側未揭露 |
| Skala Technologies LLC 的登記資料與組織圖 | **公開登記資料與開源材料** | **高**（登記事實）＋**中**（組織圖的來源未揭露） |
| 「this business was a front」 | **分析判斷**，標為 high confidence | **中高**。原文標了信心等級，但未列出據以判斷的證據清單 |
| 費用區間、DOSAAF 款項、推薦獎金 | 原文稱依據其檢視的文件 | **中**。文件本身未公開，且原文自承無法確認是否真的支付 |
| OneClickVisa 的 35 指令／26 動作 | **應用程式靜態分析** | **高**。有可複驗的方法，且隨報告發布 YARA 規則 |
| 「Export to FSB」模組與 FSB 連結 | 模組命名與功能描述 | **中高**（模組存在）＋**中**（與 FSB 資料庫的實際連結，原文的措辭是功能上指向，未宣稱已驗證對接） |
| 假新聞站台由本行動協調 | 「The evidence we reviewed showed that all of this activity was coordinated by the OneClickVisa operation.」 | **中高**。有明確斷言，但所謂 evidence 未列舉 |
| 軍方信函真偽、薪資是否發放、中轉行賄 | **原文明確標示未能確認** | **無主張**。原文自己標為限制 |

> ［分析］這張表要在課堂上回答的問題是：**一份看起來資訊極密的報告，哪些部分其實是供應商看不到的？**答案很清楚：Anthropic 對「Claude 上發生什麼」有最高強度的證據，對「這間公司實際上有沒有付錢、信函是不是真的」則明確標示未知。中間那一大段（漏斗數字、金流、組織圖）強度最模糊，因為**原文沒有說這些是從 Claude 的使用內容裡看到的，還是從別處取得的**。本課程[證據與方法](../shared/04-evidence-and-methods.html)要求逐項標註主張狀態，本篇原文在首尾兩端做到了，中段沒有。

## 3. 主要發現與逐段摘要

### 3.1 原文章節結構

原文十六個章節標題依序如下，本身就是一份行動解剖的目錄：

| # | 章節標題 |
|---|---|
| 1 | Disrupting a deceptive recruitment operation |
| 2 | 01 Overview of the operation |
| 2a | └ How the operation used AI and social media |
| 2b | └ How we're responding |
| 3 | GTG-23003: Deceptive recruitment as a service |
| 4 | Details of the operation |
| 5 | How Claude was used in the operation |
| 6 | How Meta platforms were used in the operation |
| 7 | Recruitment pipeline and tactics |
| 8 | The OneClickVisa app |
| 9 | The operation's payment flows |
| 10 | How recruits travel to Russia |
| 11 | Contact with the FSB and the Russian military recruitment apparatus |
| 12 | How the operation attempted to evade detection |
| 13 | An accompanying influence operations campaign |
| 14 | The company behind the operation |
| 15 | Mitigations and next steps |

> ［分析］注意第 3 節的標題用了「**as a service**」。課程主報告在影響力行動章用過同一個詞（[影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html)），在網路行動章也有假轉售商的商業化案例（[GTG-50021](../01-cyber/GTG-50021-fake-reseller.html)）。Anthropic 把 deceptive recruitment 也掛上 as a service，等於宣告**這是一種可被外包、可被複製的服務型態**，不是一次性事件。課堂上值得追問：**服務化的判準是什麼？**本案可舉出的判準包括固定費率（每名入伍者的費用區間）、配額制（每日 30 leads、每月 3 人）、推薦獎金制，以及一個可重複使用的技術堆疊（CRM 加 App 加站台）。

### 3.2 招募漏斗：從付費廣告到入伍

```mermaid
flowchart TD
    A["付費廣告投放<br/>Facebook / WhatsApp / Telegram<br/>ReloCare（前身 OneClickVisa）品牌"] --> B["導流至 Messenger、WhatsApp Business<br/>與行動自有網站"]
    B --> C["Skala bot 首次接觸<br/>自稱真人招募員<br/>蒐集聯絡方式與護照資料"]
    C --> D["人類招募員接手<br/>英／法／西三語腳本<br/>每人每日配額 30 leads"]
    D --> E["下載 OneClickVisa Android 應用程式<br/>（Google Play 以外管道）"]
    E --> F["Export to FSB 篩查模組<br/>比對姓名、生日、護照資料"]
    F --> G["多跳跨境路線<br/>選擇較不易被攔阻或遣返的中轉點"]
    G --> H["抵達莫斯科<br/>款項於抵俄後才給付"]
    H --> I["簽署一年期武裝部隊契約<br/>原文：從未打算全額給付"]
    C -.->|"CRM 以 travel readiness 評分"| D
    D -.->|"CRM 追蹤至抵俄"| H
    style F fill:#fdd,stroke:#333
    style I fill:#fdd,stroke:#333
```

原文對各階段的關鍵陳述：

| 階段 | 原文陳述 |
|---|---|
| 廣告導流 | 「The ads led to interactions on Facebook Messenger, WhatsApp Business, and the operation's website.」 |
| 自動化首接 | 「The Skala bot presented itself as a human recruiter and collected contact and passport details.」 |
| 轉入應用程式 | 「The recruiters direct targets to download an Android application called OneClickVisa to complete the process.」 |
| 人力配額 | 「Each manager's quota was 30 leads per day.」（另需每月至少送 3 人到俄羅斯） |
| 給付時點 | 「Payment is withheld until recruits arrive in Russia.」 |
| 欺騙本質 | 「the operation never intended to make the one-time payment in full」 |

> ［分析］這條漏斗的設計有一個**偵測上的關鍵特徵**：每一個節點單獨看都合法。付費廣告是合法的，招募聊天機器人是合法的，簽證代辦應用程式是合法的，跨境機票是合法的。**違法性只存在於整條鏈的意圖，而意圖不會出現在任何單一節點的遙測裡。**這正是原文那句「most of the operation's activity on Claude would have seemed routine for a small software company」的技術意涵。
>
> 與課程主報告的對照很直接：[GTG-15001 交友 app 網絡](../06-scams/GTG-15001-dating-app-network.html)也是「正常應用程式外觀加上 4,700+ AI 人設」的信任養成結構。兩案的差異在**傷害的終點**：GTG-15001 的終點是金錢，GTG-23003 的終點是**把人送上前線**。課堂上應該明確討論：當終點不是金錢時，既有的詐騙偵測指標（金流異常、受害者申訴）幾乎全部失效，因為受害者在抵達前並不認為自己受害。

### 3.3 Claude 被拿來做什麼：一間公司的後勤，不是一把武器

| 行動環節 | 原文記載的 Claude 用途 | 本教材判讀的「是否單獨可疑」 |
|---|---|---|
| 廣告與受眾開發 | 協助尋找目標地區高流量的 WhatsApp、Facebook、Telegram 群組 | **否**。與一般成長行銷無法區分 |
| CRM | **建置並維護自架 CRM**，追蹤 recruits 從首次接觸到抵俄；以「travel readiness」評分 | **否**。這是標準軟體工程需求 |
| 招募腳本 | 撰寫英語、法語、西班牙語的招募腳本 | **否**（單看）。多語客服腳本極為常見 |
| 人資與管理 | 產出薪資表、每日報表、績效儀表板，涵蓋約 52 名員工 | **否**。這是最像「正常小公司」的一段 |
| 應用程式開發 | 建置並維護 **OneClickVisa** 應用程式，含 **「Export to FSB」篩查模組**與 **Tether（USDT）錢包與虛擬卡系統** | **部分是**。模組命名本身是最強的單點訊號 |
| 跨境動線 | 協助建模行程、尋找「where recruits were less likely to be stopped or turned back」的中轉路線、演練面對邊境人員的 cover stories | **是**。「較不易被攔阻」與「演練說詞」是意圖外顯處 |
| 資訊環境 | 協助**建置**一組新聞站台網絡。原文明說**未觀察到 Claude 撰寫文章** | 部分是 |
| 規避偵測 | 被詢問 cloaking 方法，例如對 Facebook 爬蟲 IP 回傳錯誤頁 | **是**。這是明確的規避意圖 |

**Claude 的拒絕（原文逐字）：**

- 「In several cases, Claude refused to carry out requests…including when it was asked to falsify a Zimbabwean bank statement to show proof of funds」
- 「…to produce an exact copy of a Russian tourist voucher, and to create fake guarantee letters for recruits.」
- 「The actors initially got Claude to produce and edit promotional materials for the company, but it refused…it refused when it was asked to incorporate military content into those materials.」

原文另以一句總結四次拒絕的位置：「Four requests stop short of Claude: falsify a Zimbabwean bank statement, copy a Russian tourist voucher,…」

> ［分析］拒絕的分布本身是一張**防線地圖**，而且形狀很清楚：**Claude 擋下的是「偽造文件」與「軍事內容」，沒有擋下「建置系統」與「規劃動線」。**
>
> 三點判讀紀律：
>
> **第一，拒絕集中在「可辨識的禁止類別」，而行動的核心能力落在禁止類別之外。**偽造銀行對帳單、複製官方憑證、偽造擔保函、在宣傳品加入軍事內容，這四項都有明確的政策對應。而建一個 CRM、寫薪資表、開發一個簽證應用程式，政策上無從拒絕。這與本課程[Claude 防線與繞過路徑](../shared/02-claude-safeguards-and-bypass-paths.html)整理的失效模式一致：**不是防線被突破，是行動繞過了防線所在的位置。**
>
> **第二，「未記載拒絕」不等於「從未拒絕」。**原文只舉了四例，並以「In several cases」開頭。不能據此推論其他所有請求都被接受。本課程[證據與方法](../shared/04-evidence-and-methods.html)對此有明文要求。
>
> **第三，最值得追問的是「Export to FSB」這個模組名稱為什麼沒有觸發任何東西。**一個明確以外國情報機關命名的匯出功能，在程式碼層面是極強的單點訊號。原文沒有說明該模組是否曾被標記、或在何時被注意到。這是第 8 節記下的最大揭露缺口。

### 3.4 OneClickVisa：簽證應用程式，同時是監控工具

原文定性：「Our investigation found that OneClickVisa also functions as a surveillance tool.」靜態分析結論與功能：

| 項目 | 原文陳述 |
|---|---|
| 指令與動作 | 「The app responds to 35 commands, which trigger 26 different actions.」（來自對安裝檔的靜態分析） |
| 錄音 | 最長五分鐘的音訊錄製 |
| 位置追蹤 | 「They can also put the phone into 'lost mode,' in which it sends its location to them about every 30 seconds」 |
| 篩查模組 | 「Export to FSB」，比對 recruits 的姓名、出生日期與護照資料。**原文稱 Claude 被指示建置此模組** |
| 金流模組 | OneClickBank 錢包，含 Tether（USDT）與虛擬卡 |
| 改名 | 應用程式與品牌由 **OneClickVisa** 改為 **ReloCare** |
| 散布 | Google Play 以外的管道（原文與第三方報導一致，見第 9 節） |

> ［分析］本教材刻意**不列舉那 35 條指令**，只取其證據意義與治理意義。這個案例在課程裡的位置很特殊：它讓[監控行動](../03-surveillance/00-surveillance-intro.html)模組的「AI 取代工程人力」主線，第一次出現在**受害者自願安裝**的場景裡。
>
> 與[GTG-54009 商業監控平台](../03-surveillance/GTG-54009-s2t-commercial-spyware.html)對照：S2T 案的監控對象是被鎖定的目標，本案的監控對象是**正在申請工作的人**，而且監控能力是夾帶在他們為了求職而必須安裝的工具裡。這是監控與詐騙的合流，課程的七族分類在此同時觸發 03 與 06 兩格。
>
> 與[GTG-34007 伊朗監控](../03-surveillance/GTG-34007-iran-surveillance.html)的「偽裝禱告工具的惡意擴充」對照則更直接：**兩案都用「使用者有正當理由安裝」的外殼包裝監控**。差別在於本案的外殼不是偽裝，它真的提供簽證流程服務，這讓「這個應用程式是不是惡意軟體」在防毒分類上變成一個難題。原文發布 YARA 規則，等於選擇了「以這個特定家族為準」而非「以行為類別為準」，這是一個可以在課堂上辯論的取捨。

### 3.5 規模、成本與金流

| 指標 | 原文數字 |
|---|---|
| 員工 | 至少 **52 人**，其中約 **30 人**為支薪，分布於莫斯科 **5 處**辦公室 |
| 2026 年 9 月漏斗 | 約 **190 人**進入流程；至少 **61 人**辦理簽證；至少 **15 人**被記錄抵俄；**1 人**被記錄入伍 |
| 廣告效率（2026-08-27） | **390 美元**換得 **1,153 leads**，約 **0.34 美元／lead** |
| 經理配額 | 每日 **30 leads**；每月至少送 **3 人**到俄羅斯 |
| 公司收費 | 每名成功入伍者約 **240 萬至 340 萬盧布**（約 **29,000 至 41,500 美元**） |
| DOSAAF 款項 | 與每名入伍者綁定，約 **50 萬盧布**（約 **6,100 美元**） |
| 推薦獎金 | 每推薦一名 recruit **1,000 美元** |
| 相關法人 | Skala Technologies LLC、Consul Group LLC、RamSar LLC、DOSAAF、一家未具名的印尼公司（原文描述為 likely shell company） |

> ［分析］把這些數字接起來，會得到一條**本課程目前所見最完整的濫用單位經濟學**，而且它揭示了一個反直覺的比例。
>
> 以 2026 年 9 月為例：約 190 人進入漏斗，最後**只有 1 人**被記錄入伍。單看轉換率極低。但每名入伍者的收費下限是約 29,000 美元，而取得 1,153 個 leads 只要 390 美元。**獲客成本與單筆收益之間差了四到五個數量級。**這解釋了為什麼這種行動可以承受極低的轉換率，也解釋了為什麼配額是以 leads 計（每日 30 個）而非以成交計。
>
> 兩個必須同時講的警告：
>
> 1. **190、61、15、1 這組數字只涵蓋 2026 年 9 月一個月，不能外推。**原文沒有給其他月份的對應數字，也沒有說 9 月是否具代表性。第三方報導另有「自 2025 年以來約 70 名 recruits」的說法（見第 9 節），那是 OpenAI 的估計，不是 Anthropic 的數字，**兩者的分母與定義都不同，不可相加或互換**。
> 2. **本課程[證據與方法](../shared/04-evidence-and-methods.html)禁止把未配對的時間區間當成加速倍數。**本案沒有任何「AI 之前 vs AI 之後」的對照，因此**不能宣稱 AI 讓這個行動快了幾倍**。原文也沒有這樣宣稱。

### 3.6 附隨的影響力行動

原文以一節（「An accompanying influence operations campaign」）處理一組假新聞網站：

| 項目 | 原文陳述 |
|---|---|
| 站台 | **zw-today[.]com、zim-daily[.]com、afri-beat[.]com**（原文圖說描述三站刊登同一則報導） |
| 協調關係 | 「The evidence we reviewed showed that all of this activity was coordinated by the OneClickVisa operation.」 |
| 編輯傾向 | 「The stories these sites published were largely friendly to Russia」 |
| 受眾蒐集 | 「The email sign-up forms on these websites allow the operation to build an audience.」 |
| 作者真實性 | 「We did not find any evidence to suggest that the authors of these articles were real people.」 |
| Claude 的角色 | 協助**建置**站台網絡；原文**未觀察到** Claude 撰寫文章 |
| 共用基礎設施 | 原文把這些站台與招募網域連到一台共用的莫斯科主機 |

> ［分析］這一節的教學價值在於**它把影響力行動當成招募漏斗的一部分，而不是平行的另一個行動**。三站刊登同一則報導、附有 email 訂閱表單、作者查無其人，這套組合在課程主報告的[俄羅斯國家媒體編輯管線](../02-influence/GTG-24015-russian-state-media.html)與[影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html)都出現過。差別是：**那些案例的產出目標是敘事，本案的產出目標是名單。**email 訂閱表單不是為了傳播，是為了**把對俄友善敘事有反應的人，轉成可再行銷的受眾**。
>
> 這對[Breakout Scale 六級量表](../02-influence/00-influence-intro-and-breakout-scale.html)的套用提出一個問題：如果一個影響力行動的目的不是觸及度，而是**篩出高轉換受眾**，那麼以擴散層級為軸的量表要怎麼評它？本教材的看法是，Breakout Scale 在這裡會**系統性低估**，因為三個低流量站台在量表上評級很低，但它們在招募漏斗裡的功能性價值可能很高。這是一個適合在課堂上辯論、且目前沒有標準答案的題目。
>
> 另外注意原文**沒有**宣稱 Claude 寫了那些文章。這是一個容易在轉述中被加油添醋的點，第 9 節與第 12 節都會再標一次。

### 3.7 規避偵測與平台對抗

原文有獨立一節「How the operation attempted to evade detection」。可公開記載的部分：

- 行動向 Claude 詢問 cloaking 方法，例子是**對 Facebook 爬蟲 IP 回傳錯誤頁**（本教材不描述實作）。
- 品牌由 OneClickVisa 改為 ReloCare，並有一批看起來相似的替代網域（見第 7 節）。
- Anthropic 自承：封禁後行動建立了新帳號，「we've since used these to identify and ban new accounts the actors created」。
- Meta 側：「Its teams monitored for and took action against attempts by the network to return」。

> ［分析］這一段證實了課程主報告反覆出現的一個樣態：**處置不是終點，是對抗的開始。**三家平台都報告了行動的回歸嘗試。這把 Anthropic 自己那句「individual account bans aren't enough to stop these networks」從修辭變成觀測。
>
> 對 SOC 與平台信任與安全團隊的直接含意是：**偵測工程的目標不該是「找到這個帳號」，而是「找到這個組織的下一個帳號」**。本案可用的持久訊號不是帳號，而是**基礎設施**（共用主機、網域命名樣態）與**行為樣態**（同一套 CRM 需求、同一組多語腳本結構）。這與[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)的結論同構：「The most reliable and durable signal…is behavioral.」

## 4. 與 Anthropic 2026-09 報告的對照

本節是本模組的核心。本案與課程主體**同屬 Anthropic、同一套 GTG 編號體系**，因此對照不是跨機構比較，而是**同一家供應商的時間序延伸**。

### 4.1 編號體系：GTG 序列的延續

課程主報告收錄的 GTG 代號前綴包括 04、54、84、24、34（影響力）、20、50、10（網路）、14、30（監控）、87、17、27（武器）、15（詐騙）、16（蒸餾）。**本案的 23003 是一個主報告沒有出現過的前綴。**

> ［分析］本課程 CLAUDE.md 與主報告都明文：**報告沒有說明編號規則，不要從數字推斷歸因。**本教材嚴守此點，**不**對「23」前綴作任何推測。可以說的只有一件事實：**GTG 序列在 2026-09 報告之後仍在增加，且出現了新前綴。**這對課程維護的意涵是：模組 01 到 08 的案例清單是一個**時間切片**，不是一份完整名錄。

### 4.2 危害領域：一案同時觸發三格

| 課程模組 | 本案對應的部分 | 對照結論 |
|---|---|---|
| [06 詐騙與詐欺](../06-scams/GTG-15001-dating-app-network.html) | 整條欺騙式招募漏斗、「從未打算全額給付」、推薦獎金制 | **高度對應**。兩案都是「正常應用程式外觀＋AI 擴充的人設與客服」的信任養成結構。差異：GTG-15001 終點是金錢，本案終點是前線兵源 |
| [03 監控行動](../03-surveillance/00-surveillance-intro.html) | OneClickVisa 的 35 指令／26 動作、錄音、lost mode 位置回報、「Export to FSB」 | **高度對應**，但場景反轉為**受害者自願安裝**。與[GTG-34007](../03-surveillance/GTG-34007-iran-surveillance.html)的「偽裝禱告工具的惡意擴充」最接近 |
| [02 影響力行動](../02-influence/00-influence-intro-and-breakout-scale.html) | 三個假新聞站台、查無其人的作者、對俄友善敘事、email 名單蒐集 | **中度對應**。與[GTG-24015 俄羅斯國家媒體](../02-influence/GTG-24015-russian-state-media.html)、[GTG-54002 影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html)同構，但目的從敘事觸及改為**受眾篩選** |
| [01 網路行動](../01-cyber/00-cyber-trends-and-skills.html) | **無對應**。本案沒有任何入侵、漏洞利用或惡意程式投遞 | **明確沒有對應**。這是本案最需要先講清楚的一點 |
| [04 武器](../04-weapons/00-weapons-intro-and-safeguards.html) | 行動的終點是武裝部隊兵源，但**原文無任何武器技術內容** | **無技術對應**，僅在「AI 用於軍事相關目的」的治理層面相關 |
| [07 蒸餾](../07-distillation/00-distillation-intro-and-mitigations.html) | 無對應 | 無 |
| [08 能力評測](../08-capability-research/) | 無對應 | 無 |

> ［分析］**一案同時落在三格，是課程七族分類法的一次壓力測試。**如果在教學上硬要把本案歸入單一模組，無論選哪一格都會漏掉主要傷害：歸 06 會漏掉監控，歸 03 會漏掉欺騙，歸 02 會把一個以人身傷害為終點的行動降級為資訊操作。
>
> 本教材的建議是：**把本案當成跨模組案例教，並且明說危害分類法的設計目的是分工偵測，不是描述真實行動的邊界。**這一點與[跨案例分析](../shared/01-cross-cutting-analysis.html)的六大主線之一（複雜度脫鉤）相呼應：當一個小團隊能同時經營詐騙漏斗、監控工具與資訊站台時，**依危害類型切分的防禦組織會各自只看到三分之一**。

### 4.3 趨勢對照：AI 作為勞動力

| 主報告的趨勢主張 | 本案的對應證據 | 一致／相異 |
|---|---|---|
| AI 作為勞動力替代（[跨案例分析](../shared/01-cross-cutting-analysis.html)主線二） | Claude 產出 52 人編制的薪資表、每日報表、績效儀表板；建置並維護 CRM 與 App | **一致，且更徹底**。本案的 AI 不在攻擊鏈上，在**管理鏈**上 |
| 複雜度脫鉤（小團隊打出大規模） | 52 人（約 30 支薪）經營跨 15 國以上的漏斗、自架 CRM、自有 App、站台網絡與金流 | **一致** |
| 防線的四種失效模式（[防線與繞過總覽](../shared/03-guardrail-bypass-and-defense-overview.html)） | 四次拒絕集中在偽造文件與軍事內容，核心工程需求未被攔 | **一致**。屬「繞過防線所在位置」而非「突破防線」 |
| 單一來源情報紀律 | **本案相異**：有 Meta 與 OpenAI 的平行處置 | **相異，且是改善**。但須注意獨立性，見第 9 節 |
| 分解式繞過（主報告案例多為推論） | 原文**自承**：「most of the operation's activity on Claude would have seemed routine for a small software company」 | **從推論升級為自承**。與[選舉防線與分解式繞過自承](anthropic-2026-10-us-midterms.html)同一條線 |
| 帳號封禁的有效性 | 原文自承「individual account bans aren't enough to stop these networks」；三家平台都觀察到回歸嘗試 | **一致**，且有三家的觀測 |
| Agentic 自主程度 | **本案無任何自主性主張**。Claude 是被指示的開發與文書工具 | **相異**。本案與模組 09 近期的 ARTEX／CyberStrikeAI 系列（[ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)、[首見全自動漏洞利用管線](gtig-2026-11-agentic-threshold.html)）**不在同一條軸上**，不應混為一談 |

### 4.4 與模組 09 既有教材的接續

- [Anthropic 2025-03 惡意使用報告](anthropic-2025-04-malicious-uses-report.html)與[2025-08 威脅情報報告](anthropic-2025-08-threat-intel-report.html)：本案是同一系列的最新一環，但**體裁改變**，從多案例彙編變成單案深度調查。
- [選舉防線與分解式繞過自承](anthropic-2026-10-us-midterms.html)：該篇首次出現 Anthropic 對分解式繞過的自承，本案提供了**最完整的實例**。
- [ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)：兩篇結論同構（持久訊號是行為不是工具或帳號），但**危害領域完全不同**，課堂上不要混用。
- 本模組目前**沒有**任何一篇以「欺騙式招募」或「人身招募」為主題的教材。本案是第一篇。

## 5. TTP 與 MITRE ATT&CK 對應

**重要前提：原文未提供任何 ATT&CK 映射。**以下為本教材映射，且因為本案是以人為目標的欺騙行動而非網路入侵，**Enterprise ATT&CK 的覆蓋率本來就低**。標為「缺口」者表示框架沒有合適對應。

| 戰術 | 技術 ID | 本案的具體作法 | 偵測構想（未經實測，屬假說） |
|---|---|---|---|
| Resource Development | T1583.001 Acquire Infrastructure: Domains | 註冊 oneclickvisa 系列、relocare[.]app、crmocv[.]ru、skala 系列與多個相似網域 | 以註冊樣態（同期註冊、同主機、相近命名）做群集偵測。**合法反例**：正常企業也會批次註冊防禦性網域 |
| Resource Development | T1583.008 Acquire Infrastructure: Malvertising | 付費社群廣告導流（2026-08-27：390 美元換 1,153 leads） | 廣告平台側以「招募＋跨境＋高轉換低單價」為特徵做人工審查佇列 |
| Resource Development | T1585.001 Establish Accounts: Social Media Accounts | ReloCare Agency 等粉專與群組帳號（原文列出兩組 fbid） | 平台側既有能力；對外部防禦者不可見 |
| Resource Development | （缺口） | **以 LLM 建置並維護自架 CRM 與人資報表** | **ATT&CK 無對應。**這是本案 AI 用途的主體，框架完全不涵蓋「AI 作為後勤勞動力」 |
| Reconnaissance | T1589 Gather Victim Identity Information | Skala bot 蒐集聯絡方式與護照資料 | 不適用於企業防禦，屬平台信任與安全範疇 |
| Initial Access（對人） | T1660 Phishing (Mobile) | 引導至 Google Play 以外管道安裝 OneClickVisa／ReloCare | 行動裝置管理政策禁止側載；企業 MDM 可偵測未知來源安裝 |
| Defense Evasion | T1656 Impersonation | Skala bot「presented itself as a human recruiter」；假記者署名 | 平台側；對外部防禦者不可見 |
| Defense Evasion | （缺口） | **對爬蟲 IP 回傳錯誤頁的 cloaking** | ATT&CK Enterprise 無直接對應。屬平台反制範疇 |
| Collection（行動裝置） | T1429 Audio Capture | 最長五分鐘音訊錄製 | MDM 權限稽核：簽證類應用程式不應要求麥克風長時存取 |
| Collection（行動裝置） | T1430 Location Tracking | 「lost mode」下約每 30 秒回報位置 | 高頻位置回報是強訊號；電池與流量異常可為間接指標 |
| Collection（行動裝置） | T1636.003 / T1636.004 Protected User Data: Contacts / SMS | 原文與第三方報導記載應用程式索取聯絡人、簡訊、通話記錄權限 | 權限組合與宣稱功能的落差，可做自動化比對 |
| Command and Control | T1437.001 Application Layer Protocol: Web Protocols | 應用程式與自架 CRM（crmocv[.]ru）的通訊 | 以網域為準的封鎖清單，壽命短（見第 7 節） |
| Exfiltration | （缺口） | **「Export to FSB」模組：把受害者個資匯出給第三方情報機關** | **ATT&CK 無對應。**框架假設 exfiltration 的接收端是攻擊者，不是一個國家機關的資料庫 |
| Impact（對人） | （缺口） | **把人送往戰場** | **ATT&CK 完全無對應。**這是本案的主要傷害，而網路威脅框架沒有任何欄位可以記錄它 |

> ［分析］這張表最該講的不是填滿的格子，是**五個缺口**。ATT&CK 是為「對系統的入侵」設計的，本案的目標是人，因此：
>
> 1. **AI 作為後勤勞動力**（建 CRM、寫薪資表）在框架裡沒有位置，而這是 Claude 在本案的主要用途。
> 2. **「Export to FSB」這類把資料交給國家機關的流向**，在框架的 Exfiltration 假設裡找不到對應。
> 3. **最終傷害（人被送上前線）完全無法記錄。**
>
> 這個結論與模組 09 近期的 agentic 系列殊途同歸：[ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html)指出 agentic orchestration 在框架裡是缺口，本案指出**以人為標的的 AI 輔助欺騙行動，在框架裡幾乎整個是缺口**。課堂上值得辯論：**要不要為這類行動另立框架（例如以人口販運或資訊操作的既有分類為基礎），還是擴充 ATT&CK？**本教材不給答案。

## 6. 圖表判讀

原文圖像與圖說相當密集，本教材依原文的圖說與替代文字整理為**約 21 項**。**本教材不下載、不嵌入任何圖檔**，以下為文字描述。

| # | 類型 | 原文圖說或替代文字（節錄） | 核心訊息與課堂用法（本教材判讀） |
|---|---|---|---|
| 1 | 標頭拼貼 | 「Collage of a blue weather map, a photo of people lined up with suitcases, and a handwritten ledger page」 | 三個元素各指一個主題：地理動線、人、帳本。**開場投影片，先讓學員猜這是什麼報告** |
| 2 | 漏斗圖 | 「Job ads funnel recruits into a Russian military contract」 | 全篇的核心結構圖。**第一張必講的圖** |
| 3-4 | 腳本表與圖說 | 「Table listing each stage of the recruitment script and what the bot says or does…」；「A reconstruction of the operation's automated script at each stage in the recruitment pipeline…」 | **注意「A reconstruction」這個詞：這是重建，不是逐字擷取。**課堂上用來教「報告裡的『重建』與『原始輸入』的差別」 |
| 5 | 端到端網絡圖 | 「The end-to-end GTG-23003 recruitment operation and network…」 | 把平台、網域、法人與動線接在一張圖。**適合做桌面演練的底圖** |
| 6-7 | 廣告素材三連 | 「Three ReloCare Agency ad placements shown side by side…」；「Ads for the recruitment scheme under the ReloCare (previously OneClickVisa) brand…」 | 證明品牌更名後廣告仍在投放。**教「品牌更名是最廉價的規避」** |
| 8-9 | 更名公告貼文 | 「Facebook post from ReloCare Agency showing the OneClickVisa logo crossed out above the ReloCare logo…」；日期 August 28 | **行動自己公告了更名**。這是極罕見的、由行為者主動提供的品牌關聯證據 |
| 10 | 應用程式畫面三連 | 「Three OneClickVisa app screens: the Services menu, the 'Your level' ladder, and the OneClickBank wallet…」 | 「Your level」階梯是遊戲化設計。**教「遊戲化如何降低受害者的退出意願」** |
| 11-12 | 路線圖與地圖 | 「'Multi-hop' routes recruits take from their home countries to Moscow」；「Routes and airports used to move recruits from southern and central Africa to Moscow…」 | 多跳路線對應「較不易被攔阻」的選路邏輯。**與邊境管理、民航安全的跨域討論接點** |
| 13-14 | 假新聞站台截圖與網絡圖 | 「Screenshots of zw-today[.]com, zim-daily[.]com, and afri-beat[.]com carrying the same story…」；「The network of fake news sites targeting African audiences…」 | **同一則報導在三站同時出現，是協同行為最經典的單張證據。**可與[影響力行動導論](../02-influence/00-influence-intro-and-breakout-scale.html)的協同判準併講 |
| 15 | 報導截圖 | 「An article about OneClickVisa, written by what appears to be a fake journalist…」 | 注意措辭「what appears to be」。**教「報告如何標示未確證的判斷」** |
| 16-17 | 官網截圖 | 「OneClickVisa website home page with the headline 'Your Russian Visa, in One Click'…」；「The main OneClickVisa website, the front that Skala Technologies uses for its operations…」 | 門面的專業度本身是防禦難題 |
| 18-19 | 公司登記頁 | 「Registry page for LLC 'Skala Tekhnologii' showing its registration date…」；「The public registration details for Skala Technologies LLC…」 | **唯一一張不依賴平台遙測的證據。**教「開源情報在供應商報告裡的位置」 |
| 20-21 | 組織圖 | 「Organizational chart with a chief above five departments: operations, marketing, development…」；「The organizational chart for the OneClickVisa operation.」 | 五個部門的分工對應 Claude 的各項用途。**最適合與第 3.3 節的用途表併排投影** |

> ［分析］圖組透露一件事：**這份報告的視覺證據有兩種來源，而原文沒有分開標示。**廣告截圖、更名貼文、站台截圖、公司登記頁屬**開源可複驗**；漏斗圖、端到端網絡圖、腳本重建表、組織圖屬**作者繪製的綜合產物**。課堂上應該要求學員先把圖分成這兩類，再問：**綜合圖裡的每一條線，背後的證據是什麼？**原文沒有回答這個問題，這是第 12 節的待查項。

## 7. IOC 與技術指標

原文在正文列出指標，另隨報告提供 IoC 下載檔與一條 **YARA 規則**（本教材未取得該兩個檔案本身）。以下**逐一抄錄原文正文所列指標，一律保留 defang**。

> **安全紅線：以下指標僅供研究與偵測規則撰寫。本教材全程未對任何指標連線、解析、查詢或提交至任何線上服務，亦不建議課堂上這麼做。**

| 類型 | 指標 | 原文角色 | 偵測價值與壽命（本教材判讀） |
|---|---|---|---|
| 網域 | `oneclickvisa[.]pro` | 主要網域 | **中**。品牌已更名，封鎖價值隨之衰減；歷史比對價值高 |
| 網域 | `oneclickvisa-app[.]pro` | 應用程式散布 | 中 |
| 網域 | `oneclickvisa[.]net` | 關聯網域 | 中 |
| 網域 | `relocare[.]app` | **更名後的主品牌** | **較高**。發布時仍為現行品牌，但正因已公開，壽命以週計 |
| 網域 | `crmocv[.]ru` | **自架 CRM** | **最高（分析價值）**。CRM 網域直指行動核心基礎設施，且不是面向受害者的門面，更換成本較高 |
| 網域 | `skalafoundation[.]com` | 公司關聯 | 中 |
| 網域 | `skalafoundation[.]ru` | 公司關聯 | 中 |
| 網域 | `skala-tech[.]com` | 公司關聯 | 中 |
| 相似網域群 | `visaforge[.]click`、`visalinker[.]biz`、`visiox[.]club`，以及原文列出的 `onevisa`、`allvisa`、`moveflow`、`primevisa`、`visapath`、`visanova` | look-alike sites | **低（個別）／高（樣態）**。個別網域壽命極短，但**命名樣態**（簽證與搬遷語彙＋新興 TLD）可做長期偵測規則 |
| 假新聞網域 | `zw-today[.]com` | 影響力行動站台 | 中。與招募網域共用莫斯科主機，**主機關聯是比網域本身更耐久的樞紐** |
| 假新聞網域 | `zim-daily[.]com` | 影響力行動站台 | 中 |
| 假新聞網域 | `afri-beat[.]com` | 影響力行動站台 | 中 |
| IP | `158.255.3[.]189` | 原文列出的 IP 指標 | **中**。IP 可快速更換；**但作為歷史樞紐可用於被動 DNS 回溯** |
| 社群帳號 | `fbid 61582708196002` | Facebook 識別碼 | **低（可操作性）**。已被 Meta 處置；歷史歸因價值高 |
| 社群帳號 | `fbid 122125082925022163` | Facebook 識別碼 | 同上 |
| 社群群組 | 「Zimbabweans in Botswana」（Facebook 群組） | 受眾來源之一 | **非指標**，是**受眾樣態**：同鄉僑民社群是本案的鎖定面 |
| 應用程式 | OneClickVisa / ReloCare（Android） | 監控與流程工具 | **高**。原文發布 YARA 規則，是本案最可操作的技術產出 |
| 法人與機構 | Skala Technologies LLC、Consul Group LLC、RamSar LLC、DOSAAF、一家未具名印尼公司 | 組織與金流節點 | **非技術指標**，屬 KYC 與制裁比對範疇 |

**原文記載但本教材不展開的項目：**原文另記載兩名與公司登記相關的個人姓名。本教材確認其出現在已公開的官方報告中，但**不在教材內複述或延伸分析**，課堂上亦建議以「原文記載有具名個人」帶過，理由是教學目的不需要識別個人，且本教材無法獨立查證其角色。

> ［分析］本案的指標結構有一個**對 CTI 教學極有價值的層次差異**：
>
> - **門面層**（oneclickvisa 系列、relocare[.]app、相似網域群）：更換成本最低，壽命最短。
> - **後台層**（`crmocv[.]ru` 這個 CRM 網域、共用主機、`158.255.3[.]189`）：更換成本較高，**因為更換要搬遷資料與重接流程**。
> - **能力層**（應用程式本體與 YARA 規則）：壽命最長，因為重寫應用程式的成本最高。
>
> 這正是 IOC 金字塔的實例，但方向與多數課堂教法相反：**不是「雜湊比 IP 耐久」這種抽象排序，而是「更換這個指標，行動要付出多少重建成本」。**本教材建議用這三層當作課堂練習的分類軸，並與[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)的「工具可一個月換一套、基礎設施反而耐久」併讀。

## 8. 該機構的偵測、處置與防線缺口

### 8.1 做了什麼

| 項目 | 原文陳述 |
|---|---|
| 初次偵測 | 「In September 2026, Anthropic's automated systems flagged an account for violating our usage policy.」 |
| 帳號活躍時間 | 「We banned the account, which had been active for about three and a half months.」 |
| 封禁範圍 | 辨識並封禁至少 **12 個**相關帳號 |
| 新偵測方法 | 「Our Safeguards team used what we learned from this investigation to develop new detection methods…we've since used these to identify and ban new accounts the actors created」 |
| 政策與流程 | 為 deceptive recruitment 建立**專責的政策、偵測與審查流程** |
| 資訊分享 | 「We've shared indicators from the investigation with government authorities and other platforms…and we are publishing the indicators of compromise (IoCs) alongside this report.」 |
| 跨平台 | 「Upon detecting this activity, Anthropic, OpenAI, and Meta banned or suspended the accounts involved.」；「Anthropic also shared indicators with other platforms that the operation had relied on.」 |
| 受害者側 | 「We have shared details of the activity with the investigative organization INPACT…We also informed international human rights organizations about the incident.」；但「Anthropic has not directly contacted any individuals targeted by this operation.」 |
| Meta 側 | 「We removed the network for violating our policies against Inauthentic Behavior and Human Exploitation.」；「…and banned the associated WhatsApp accounts.」；「Its teams monitored for and took action against attempts by the network to return」 |
| Meta 的發現路徑 | 「We were later approached separately by both Anthropic and OpenAI…」；「Shortly thereafter, we shared indicators about this network with threat intelligence researchers…」 |

### 8.2 哪裡失效或未揭露（本教材分析）

1. **三個半月的偵測延遲，原文未解釋。**被封禁的帳號活躍約三個半月才被自動化系統標記。原文沒有說明：是什麼最終觸發了標記？為什麼前三個半月沒有？本教材判斷這與原文自承的「看起來像一間正常小公司」直接相關，但**原文沒有把兩者連起來**，這是一個明確的揭露缺口。

2. **「Export to FSB」模組為何未觸發任何東西，完全未揭露。**一個以外國情報機關命名、功能為匯出個人身分資料的模組，在開發協助的情境裡是極強的單點訊號。原文記載 Claude 被指示建置它，但**沒有任何一句話說明該請求是否被標記、審查或在事後回溯時被視為關鍵訊號**。這是本教材認為全篇最大的缺口。

3. **拒絕的四個例子，沒有一個與行動核心能力有關。**見第 3.3 節。防線擋住的是文件偽造與軍事內容，沒有擋住 CRM、App、路線規劃與站台建置。原文沒有討論這個分布的意涵。

4. **新偵測方法的內容與效果未量化。**原文說建立了新方法並已用來封禁新帳號，但**沒有給數量、沒有給誤報率、沒有給偵測延遲的改善幅度**。本課程[證據與方法](../shared/04-evidence-and-methods.html)要求防禦成效主張必須附分子分母，本篇未提供。

5. **「專責的政策、偵測與審查流程」是否已上線、涵蓋範圍多廣，未揭露。**這是一個制度性承諾，但沒有可驗證的邊界。

6. **受害者側的處置最薄弱，且原文誠實標示。**「Anthropic has not directly contacted any individuals targeted by this operation.」這一句在課堂上必須正面處理：**平台可以封禁帳號、可以發 IoC，但對已經在路上或已經抵達的人，三家平台都沒有能力介入。**原文把球交給了 INPACT 與人權組織。

7. **Anthropic 未揭露本案是否曾觸發任何內部升級機制。**對照模組 09 的[使用政策改版](anthropic-2026-10-usage-policy-update.html)與[網路能力分層審核](anthropic-2026-10-cyber-verification-program.html)，本案是否落在任何既有的高風險審核路徑內，原文沒有說。

> ［分析］把這七點合起來看，本案的防線敘事可以濃縮成一句：**Anthropic 在「發現之後」做得相當完整（封禁、新方法、IoC、YARA、跨平台、通報人權組織），在「發現之前」有三個半月的空窗，而原文對空窗的原因只給了一個解釋性的句子，沒有給機制分析。**這不是指控，是閱讀紀律：供應商報告的處置章節天然偏重事後，課堂上要刻意把事前的問題問出來。

## 9. 第三方驗證與外部來源

**本報告是否為單一來源情報？部分不是，但要分清楚哪一部分。**

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Anthropic 原文（本篇） | https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia | 2026-12-15 | **原始遙測與調查**（Claude 側） |
| Meta 撰寫的章節（收錄於同一篇） | 同上 | 2026-12-15 | **獨立平台遙測**（Meta 側）。原文明載 Meta 是**先被 Anthropic 與 OpenAI 分別接觸**後才展開（「We were later approached separately by both Anthropic and OpenAI…」） |
| OpenAI 的 companion 報告 | **URL 未確認**（見下方說明） | 2026-12-15（依原文「OpenAI has published its own report detailing the activity it found and disrupted.」） | **獨立平台遙測**（OpenAI 側）。**本教材未取得原文** |
| Defense One | https://www.defenseone.com/threats/2026/12/inside-deceptive-global-ai-powered-russian-recruiting-campaign/417874/ | 2026-12 | **僅引述原報告**（媒體轉述） |
| Interesting Engineering | https://interestingengineering.com/ai-robotics/anthropic-meta-openai-russian-military-recruitment-scam | 2026-12 | 僅引述原報告 |
| Spot Media | https://spotmedia.ro/en/news/opinions-and-analyses/promised-15000-and-a-job-tricked-into-fighting-in-ukraine-how-a-russian-recruitment-network-used-ai | 2026-12 | 僅引述原報告 |
| INPACT（調查組織） | 原文未給 URL | 不明 | **原文稱已分享材料**，但 INPACT 本身**尚未有已取得的產出** |

**關於獨立性的三點判讀（本教材分析）：**

1. **三家供應商各有自己的遙測，這是真正的多來源。**Anthropic 看到的是 Claude 上的請求，Meta 看到的是廣告、粉專、群組與 WhatsApp，OpenAI 看到的是（依第三方報導）俄語招募員用 ChatGPT 翻譯對話。**三者觀察的是同一個組織的不同側面，不是互相引述同一份資料。**這在本課程[證據與方法](../shared/04-evidence-and-methods.html)的標準下，構成對「此一行動存在且跨平台運作」的獨立支持。

2. **但不是每個主張都有三家支撐。**具體而言：
   - **僅 Anthropic 一家**：Claude 的各項用途、四次拒絕、12 個帳號、三個半月、2026 年 9 月的 190／61／15／1、廣告成本、費用區間、DOSAAF 款項、OneClickVisa 的靜態分析、「Export to FSB」。
   - **僅 Meta 一家**：目標地區的擴散樣態、平台處置與回歸監控、「could suggest the people behind this campaign were testing new recruitment pools」。
   - **僅 OpenAI 一家**（且本教材未取得原文）：約 70 名 recruits 的估計、ChatGPT 用於翻譯、「the most technically complex cross-platform set-up by a deceptive operation we've seen to date」的評語。
   - **Skala Technologies 的歸因**：Anthropic 標 high confidence，第三方報導稱 OpenAI 亦指向 Skala。**若屬實則為兩家獨立指向，但本教材未能以原文確認。**

3. **數字不可跨來源拼接。**Anthropic 的「2026 年 9 月約 190 人進入漏斗」與第三方轉述的 OpenAI「自 2025 年以來約 70 名 recruits」**分母、期間與定義全不相同**，不可相加、相除或互相驗證。第三方報導另出現「約 70,000 leads 對約 70 名簽約者」的表格數字，本教材**未能在任何一手來源確認**，不予採用。

4. **Skala 的否認。**第三方報導稱 Skala 否認指控，表示未從事招募、傭兵或欺騙行動。**本教材未能取得 Skala 的原始聲明文本**，僅記錄此說法存在，以便課堂上討論「兩造說法」的處理方式。

**關於 OpenAI 報告 URL 的說明：**本次執行中，本教材嘗試取得 OpenAI 的 companion 報告原文失敗，原因是**本會話的網路政策不允許連線 openai.com**（錯誤為主機無法解析）。搜尋結果顯示 OpenAI 的對應標題為「Disrupting & warning of Russian deceptive war recruitment across the internet」，但**本教材無法確認其確切 URL 與發布日期**，因此不在表中填入推測的網址。見第 12 節。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **「分解式繞過」從推論變成自承。**原文那句「most of the operation's activity on Claude would have seemed routine for a small software company」，加上結論節的「When a deceptive operation is broken into small tasks, each one can seem innocuous on its own.」，是本課程目前最清楚的一組供應商自承。要教學員：**這不是防線有漏洞，是防線的設計單位（單次請求）與威脅的存在單位（整個組織的意圖）不一致。**

2. **AI 在本案的位置是後勤，不是武器。**Claude 寫的是薪資表、報表、儀表板與 CRM，不是惡意程式。這直接挑戰「AI 濫用＝AI 攻擊」的直覺。配合[跨案例分析](../shared/01-cross-cutting-analysis.html)的「AI 作為勞動力」主線一起教。

3. **一案觸發三個危害領域，分類法本身要被檢討。**見第 4.2 節。教學上要明說：**危害分類是為了分工，不是真實行動的邊界。**

4. **IOC 的三層結構（門面／後台／能力）與重建成本。**見第 7 節的分析。這是本案最可直接轉為實務的一課。

5. **協同揭露改變了單一來源的前提，但不是全部主張都升級。**見第 9 節。要教學員逐條檢查哪個主張有幾家支撐，而不是因為「三家都發了」就把整篇當成已交叉驗證。

6. **受害者側的處置缺口。**三家平台都能封帳號，沒有一家能攔下已經在路上的人。這是 AI 治理討論裡最常被略過的一段，也是最該讓政策背景的學員帶走的一段。

### 10.2 課堂討論題

1. **如果每一個單一請求都合法，平台應該偵測什麼？**本案的核心能力（CRM、App、多語腳本、人資報表）在政策上無從拒絕。要求學員設計一個不以單一請求為單位的偵測構想，並指出它的誤報代價。正方可主張以帳號長期行為樣態（同一帳號同時需求 CRM、多語招募腳本與跨境路線）為訊號；反方要指出這正是任何跨國人力仲介的正常需求樣態。

2. **「Export to FSB」這個模組名稱應不應該是硬性攔截訊號？**支持方：以外國情報機關命名的個資匯出功能，語義上已足夠明確。反對方：以關鍵字為攔截基礎極易被改名規避，且會誤傷正當的合規與制裁篩查工具。**請學員把反對方的誤傷案例具體寫出來。**

3. **Breakout Scale 能不能評一個「以篩選受眾為目的」的影響力行動？**三個低流量假新聞站台在擴散量表上評級很低，但它們的功能性價值可能很高。要求學員提出替代評估軸，或論證量表不需要改。

4. **三家供應商協同揭露，是情報品質的提升，還是一種新的集中風險？**正方：跨平台遙測互補，單一來源問題被緩解。反方：三家使用相近的調查方法與相近的分類語彙，可能產生**方法論上的同質性**，看漏的地方也會一起看漏；且協同揭露的時點與敘事框架由三家共同決定。

5. **Anthropic 沒有直接聯繫任何受害者，這是對的嗎？**正方：平台沒有身分驗證能力，貿然接觸可能把人推向更危險的處境，交給 INPACT 與人權組織更適當。反方：封禁帳號後，正在漏斗裡的 190 人並不會收到任何警示。**請學員設計一個可行的受害者告知機制，並指出它的隱私與安全代價。**

6. **ATT&CK 要不要為這類行動擴充？**見第 5 節的五個缺口。正方主張擴充以利共通語言；反方主張 ATT&CK 的價值正來自它對「對系統的入侵」的聚焦，硬塞會稀釋框架。

### 10.3 桌面演練建議

**演練一：單請求審查（60 分鐘，不涉及任何攻擊操作）**

把第 3.3 節的八個行動環節做成八張卡片，每張只寫「某客戶向模型提出的需求」（例如「幫我建一個追蹤求職者從首次接觸到抵達目的地的 CRM，並依可出發程度評分」）。學員分組，每組只拿到隨機三張，要求判斷「核准／退回／升級審查」並寫下理由。**第二輪才把八張全給同一組**，請他們重新判斷。

學習點：第一輪幾乎所有組都會核准三張中的多數；第二輪多數組會改變判斷。這在教室裡直接重現了原文那句「each one can seem innocuous on its own」。

**演練二：IOC 分層與重建成本（45 分鐘）**

發下第 7 節的指標清單（**明確禁止連線、解析或查詢任何一項**），要求學員把每個指標歸入門面層、後台層或能力層，並估計「行動要更換這個指標，需要付出什麼代價」。最後用[ARTEX 防禦者指引](microsoft-2026-11-artex-defender-guide.html)的「工具一個月換一套、基礎設施不變」做對照。

**演練三：圖表證據溯源（30 分鐘）**

發下第 6 節的二十一項圖表描述，要求學員分成「開源可複驗」與「作者綜合繪製」兩類，再針對綜合類挑一張，列出要驗證它需要哪些原始材料。

### 10.4 對台灣的意涵

1. **受害者樣態可直接套用。**本案鎖定「經濟弱勢的求職者」與「同鄉僑民社群」（原文點名的 Facebook 群組「Zimbabweans in Botswana」即為一例）。台灣近年的海外求職詐騙案件（東南亞為主）在**結構上高度相似**：高薪非技術職缺、代辦簽證與機票、抵達後才發現條件不符、證件被收走。本案的差異只在終點。**課堂上應明確比較：台灣既有的海外求職詐騙防制機制（勞動部與外交部的預警、機場攔查），在本案的多跳路線設計下會不會失效？**

2. **AI 讓「仲介端」的語言與流程門檻消失。**本案以英法西三語腳本與自動化首接運作。對台灣的含意是：以往針對華語受害者的詐騙，語言是天然的規模上限；**當腳本與客服可由模型產出時，鎖定台灣的行動不再需要懂中文的人力**。這一點與課程主報告的[GTG-15001 交友 app 網絡](../06-scams/GTG-15001-dating-app-network.html)（中國交友 app 網絡、4,700+ AI 人設）是同一條趨勢線的兩個樣本。

3. **僑民與移工社群是防禦的關鍵面，也是最少被覆蓋的面。**本案透過同鄉群組導流。台灣境內的移工社群（印尼、越南、菲律賓、泰國語系）與境外的台灣人社群，在資安宣導上長期覆蓋不足。**這是一個具體、可行、且不需要新技術的防禦改善點。**

4. **本案沒有直接涉及台灣。**原文點名的目標國為 Zimbabwe、Eswatini、DRC、Botswana、Ecuador 與「at least 10 others」，**未點名台灣**。課堂上不得暗示本案針對台灣。可以說的是：課程主報告中確實有三個案例直接點名台灣（[GTG-14020 宗教事務情報](../03-surveillance/GTG-14020-religious-affairs-taiwan-church.html)、[GTG-14022 輿情監控](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html)、[GTG-17002 電子戰與防空壓制](../04-weapons/GTG-17002-ew-sead-taiwan.html)），本案不在其列。

5. **政策層面：跨平台協同揭露的台灣對應機制是什麼？**本案的處置依賴三家美國公司的自願協調加上一個調查組織。台灣若出現類似行動，**現行的通報與協調路徑（TWCERT／CC、國家資通安全研究院、刑事局）與境外平台之間，有沒有對等的介面？**這是一個適合政策背景學員的開放題。

## 11. 關鍵原文引文

1. 「**Generative Threat Groups, or GTGs, are our internal designators for actors we've observed misusing our models.**」
   （生成式威脅群組，即 GTG，是我們對已觀察到濫用我們模型的行為者所用的內部代號。）
   出處：GTG-23003 章節的定義段。**本課程主報告的 CLAUDE.md 已記載此定義，本篇再次確認，且證實序列持續增加。**

2. 「**most of the operation's activity on Claude would have seemed routine for a small software company**」
   （這個行動在 Claude 上的大部分活動，看起來就像一間小型軟體公司的日常。）
   出處：Claude 用途章節。**全篇最重要的一句，本教材列為必背。**

3. 「**When a deceptive operation is broken into small tasks, each one can seem innocuous on its own.**」
   （當一個欺騙性行動被拆解成許多小任務時，每一項單獨看來都可能人畜無害。）
   出處：結論與後續章節。

4. 「**Our investigation found that this business was a front for the military recruitment operation.**」
   （我們的調查發現，這家企業是軍事招募行動的門面。）
   出處：公司背景章節。歸因標記為 high confidence。

5. 「**The recruitment operation is older than the company itself.**」
   （這個招募行動比公司本身更早存在。）
   出處：公司背景章節。**用來提醒學員：法人登記日不是行動起始日。**

6. 「**the operation never intended to make the one-time payment in full**」
   （這個行動從未打算全額支付那筆一次性款項。）
   出處：行動概述。這是「欺騙」定性的核心依據。

7. 「**Our investigation found that OneClickVisa also functions as a surveillance tool.**」
   （我們的調查發現，OneClickVisa 同時作為一項監控工具運作。）
   出處：應用程式章節。

8. 「**The app responds to 35 commands, which trigger 26 different actions.**」
   （該應用程式回應 35 條指令，觸發 26 種不同動作。）
   出處：應用程式章節，來自靜態分析。

9. 「**They can also put the phone into 'lost mode,' in which it sends its location to them about every 30 seconds**」
   （他們也可以把手機切換為「遺失模式」，在該模式下手機約每 30 秒回報一次位置給他們。）
   出處：應用程式章節。

10. 「**The Skala bot presented itself as a human recruiter and collected contact and passport details.**」
    （Skala 機器人自稱為真人招募員，並蒐集聯絡方式與護照資料。）
    出處：招募漏斗章節。

11. 「**individual account bans aren't enough to stop these networks**」
    （個別帳號封禁不足以阻止這類網絡。）
    出處：處置章節。Anthropic 的自承。

12. 「**Anthropic has not directly contacted any individuals targeted by this operation.**」
    （Anthropic 未直接聯繫任何遭此行動鎖定的個人。）
    出處：處置與限制。**第 10.2 節第 5 題的出發點。**

13. 「**We did not find any evidence to suggest that the authors of these articles were real people.**」
    （我們沒有找到任何證據顯示這些文章的作者是真實存在的人。）
    出處：影響力行動章節。注意這是**未找到證據**，不是**證明不存在**。

14. 「**We removed the network for violating our policies against Inauthentic Behavior and Human Exploitation.**」
    （我們因該網絡違反我們針對不實行為與人身剝削的政策而將其移除。）
    出處：Meta 撰寫的章節。**注意 Human Exploitation 這個政策分類，它是本案與一般影響力行動最大的分野。**

15. 「**No single company can stop this activity alone.**」
    （沒有任何一家公司能獨力阻止這類活動。）
    出處：Meta 撰寫的章節。

16. 「**Disrupting such networks will take coordinated work among governments, technology companies, and civil society.**」
    （瓦解這類網絡需要政府、科技公司與公民社會的協同努力。）
    出處：結論章節。

17. 「**Payment is withheld until recruits arrive in Russia.**」
    （款項要等到招募對象抵達俄羅斯後才會給付。）
    出處：漏斗與金流章節。**這一句是整個欺騙結構的樞紐：它讓受害者在最沒有退路的時點才發現條件不符。**

## 12. 未能驗證之處與研究限制

### 12.1 原文自承的限制（逐條抄錄）

1. 無法查證招募對象是否收到承諾的薪資。
2. 無法確認 DOSAAF 款項是否對應到實際支付。
3. 無法確認來自軍方機構的信函是否為真實政府文件。
4. 未見到任何在中轉樞紐行賄的證據。
5. 無法確定俄方帳戶的初始入金者是誰，也無法確定機票帳戶持有人是否知情。
6. Anthropic 未直接接觸任何遭鎖定的個人。
7. Meta 指出目標地區的移轉「could suggest the people behind this campaign were testing new recruitment pools」，措辭為推測。

### 12.2 本教材未能取得或驗證的項目

| # | 項目 | 狀態 |
|---|---|---|
| 1 | **OpenAI companion 報告原文** | **未取得。**本會話的網路政策不允許連線 `openai.com`（主機無法解析）。搜尋結果顯示其標題為「Disrupting & warning of Russian deceptive war recruitment across the internet」，但**確切 URL 與發布日期未確認**，因此第 9 節不填入推測網址。**若要取得，需在會話的網路設定中允許 openai.com。** |
| 2 | Anthropic 隨報告發布的 **IoC 下載檔與 YARA 規則原始檔** | **未取得。**第 7 節的指標全部抄自原文正文；下載檔中是否另有正文未列的指標，**未知**。 |
| 3 | OneClickVisa／ReloCare 應用程式樣本 | 未取得，且本教材**不尋求取得**。35 指令／26 動作的數字完全依賴 Anthropic 的靜態分析，**無獨立複驗**。 |
| 4 | Skala CRM 的任何原始碼或截圖 | 未取得。 |
| 5 | 2026 年 9 月漏斗數字（190／61／15／1）的**資料來源側** | **原文未揭露**。措辭為「recorded」，但沒有說是記錄在 Claude 的使用內容裡、行動自己的 CRM 裡，還是別處。這是本教材認為**最需要原文補充**的一點。 |
| 6 | 費用區間、DOSAAF 款項、推薦獎金的**依據文件** | 原文稱依其檢視的文件，但文件未公開，**無法複驗**。 |
| 7 | 組織圖、端到端網絡圖、腳本重建表的**逐條證據基礎** | **原文未列舉**。第 6 節已標示這三者屬作者綜合繪製。 |
| 8 | 「Export to FSB」模組與 FSB 實際資料庫的對接 | **原文未宣稱已驗證對接**，只描述模組命名與篩查功能。本教材**不推論其已實際對接**。 |
| 9 | Skala Technologies 的否認聲明原文 | **未取得。**僅見於第三方報導，本教材只記錄該說法存在。 |
| 10 | 第三方報導的「約 70,000 leads 對約 70 名簽約者」表格 | **未能在任何一手來源確認，不予採用。** |
| 11 | OpenAI 的「約 70 名 recruits」與「most technically complex cross-platform set-up」 | **僅見於第三方轉述**，本教材未取得 OpenAI 原文。第 9 節已標示為單一來源且未複驗。 |
| 12 | INPACT 的調查產出 | **尚未取得**。原文稱已分享材料，但本教材未找到 INPACT 的對應發布。 |
| 13 | Anthropic 新偵測方法的效果量化 | **原文未提供**分子、分母、誤報率或延遲改善幅度。第 8.2 節已列為缺口。 |
| 14 | 三個半月偵測延遲的**機制原因** | **原文未解釋**。本教材的「與正常小公司難以區分」是**分析推論**，不是原文陳述。 |
| 15 | 原文記載的兩名具名個人的角色 | 本教材**無法獨立查證**，且教學不需要，故不展開。 |

### 12.3 判讀紀律提醒

- 本案**無任何 agentic 自主性主張**。不可與模組 09 的 ARTEX／CyberStrikeAI／exploit_agent 系列混為一談。
- 本案**無任何「AI 之前 vs AI 之後」的對照**，因此**不可宣稱加速倍數**。
- 「GTG-23003」這個編號**不含任何可推斷的歸因資訊**。課程主報告與本篇都未說明編號規則。
- 原文**沒有**說 Claude 撰寫了假新聞文章。只說協助建置站台。這是轉述時最容易失真的一點。
- 「未記載拒絕」不等於「從未拒絕」。原文只舉了四例，且以「In several cases」開頭。
- 本教材第 4、5、8、10 節的分析為本教材產出，不是 Anthropic 的陳述。引用時請分開標示。
