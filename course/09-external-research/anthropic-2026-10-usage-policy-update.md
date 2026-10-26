# Anthropic《2026 Usage Policy update》（2026-10）

> 課程模組：09 延伸研究 ｜ 來源類型：官方政策文件與其更新說明 ｜ 原文：[2026 Usage Policy update](https://www.anthropic.com/news/2026-usage-policy-update) ｜ 整理日期：2026-10-26
>
> 證據邊界：本篇核對兩份原文，更新說明（anthropic.com/news/2026-usage-policy-update）與使用政策本體（anthropic.com/legal/aup，標示 Effective Nov 12, 2026），兩份均讀畢全文。本教材**未取得**：使用政策的版本歷史（因此**無法逐字比對新舊條文**）、政策 PDF、Supported Regions Policy、Model Hardware Standard、Cyber Verification Program 與 Life Sciences Verification Program 的細則。第 4 節的對照、第 5 節的框架判讀、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。本篇不含任何可操作的技術內容。

## 1. 一頁速覽

- **學習目標：**模組 01 到 08 記錄了**發生了什麼**。這份文件是同一個發布者，在威脅報告發布後 28 天，**改寫自己的規則書**。這是本課程少見的、可以把「證據」與「規則變動」直接對起來看的材料，也是政策與治理向學員最該讀的一篇。
- 2026-10-08 發布，分類 Policy，**無署名作者**，約 9,300 字元，八個章節，無圖表。**生效日 2026-11-12**，本教材整理時（2026-10-26）**尚未生效**，原文未提供任何過渡期說明。
- **政策本體的結構：**三大節（Universal Usage Standards、High-risk Use Case Requirements、Additional Use Case Guidelines），其中普遍標準有 **15 條**，高風險領域 **11 類**，高風險實體動作 **6 類**，可免人工覆核的「全然有利決定」**4 種**。
- **七項變動：**（一）新增「Do Not Engage in Deceptive Campaigns or Artificial Activity」整併條款；（二）選舉條款更名為「Do Not Undermine Democratic Processes」並**收窄**；（三）武器禁令明確涵蓋**讓武器運作的軟體與元件**以及**為無人機與自主載具加裝武器**；（四）監控與執法條款**全文改寫**；（五）高風險條款新增**自主實體動作**的要求；（六）新增**對模型的殘虐行為**禁令；（七）Supported Regions 的執行方式澄清。
- **全篇最該被劃線的一句：**關於監控條款，原文寫「this update **does not reflect a change in what we enforce in practice**: it is just intended to make our policy more explicit.」武器條款亦同（「These changes reflect how we've enforced our previous policy.」）。**也就是說，過去一年公開的政策文字，並未準確描述實際執行的規則。**這對任何想依公開政策稽核供應商的人，是一個根本性的問題。
- **唯一的鬆綁：**原文明寫「we've also removed our **blanket prohibition on personalized vote and campaign targeting**」。理由是原禁令誤傷了合法的公民工作（非營利組織為其他語言的選民撰寫資訊、選務人員寄發補正通知）。原文同時聲明，促成原禁令的行為（依賴欺瞞或濫用選民個資的選民鎖定）仍受欺瞞、監控與隱私三個條款禁止。**生效日 11-12 在美國期中選舉（11-03）之後。**
- **武器條款的新文字，幾乎逐字對應本課程模組 04 的案例：**政策本體明列禁止「targeting, fire control, or engagement」的軟體或元件，以及「Weaponize or integrate weapons onto drones, vehicles, or any unmanned or autonomous platforms」。本課程的 [GTG-17001 反魚雷火控規格書](../04-weapons/GTG-17001-fire-control-spec.html)與 [GTG-27005 自主 FPV 自殺無人機](../04-weapons/GTG-27005-autonomous-fpv-drone.html)，正是這兩句話的來源。
- **最大的治理缺口（本教材分析）：**政策本體末尾有一條**政府客戶例外**，容許 Anthropic 與特定政府客戶簽訂「tailor use restrictions to that customer's public mission and legal authorities」的契約。整個監控與執法條款，在原則上可以被契約繞過，而契約不公開。
- **這份研究在課程裡要教什麼：**（一）如何把威脅情報證據**追蹤到**規則變動；（二）「政策文字」與「實際執行」為何會脫鉤，以及這對稽核的意義；（三）**例外條款才是政策的真正邊界**，讀政策要先讀例外。
- 限制：本教材**未取得版本歷史**，因此除原文明述者外，**無法判斷任何一條政策文字是新增、修改或沿用**。網路、蒸餾、兒少三個領域的條文變動與否，原文完全未說明。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | Anthropic |
| 具名作者 | **無**。兩份文件皆未署名，以 we 的語氣書寫 |
| 發布日期 | 更新說明 **2026-10-08** |
| **生效日期** | **2026-11-12**。政策本體標示 Effective Nov 12, 2026。**本教材整理時尚未生效** |
| 過渡期 | **兩份文件均未提及**任何過渡期或寬限期 |
| 分類與標籤 | Policy；主題 Limits on abuse、Democratic integrity、Safeguards、Threat Intelligence、**Model welfare**、**Robotics** |
| 文件形式 | 更新說明為官方網站長文（約 9,300 字元，無圖、無表）；政策本體為條列式政策頁，附 PDF 下載與版本歷史連結 |
| 資料型態 | **規範性文件**。不是威脅情報，不含遙測、案例或數據 |
| 更新說明的章節 | （未標題導言）／ A new section on deceptive activity ／ Refocusing our elections section ／ Clarifying our weapons prohibitions ／ More precise language on surveillance and law enforcement ／ Clearer requirements for high-risk use cases ／ Addressing abusive behavior toward our models ／ Clarifying our Supported Regions Policy ／ Looking ahead |
| 政策本體的結構 | 01 Universal Usage Standards（**15 條**）／ 02 High-risk Use Case Requirements ／ 03 Additional Use Case Guidelines |
| 與其他發布的關係 | 三處引用本課程主體的 **2026-09 威脅報告**；連結 Supported Regions Policy、Model Hardware Standard、「end rare conversations with persistently abusive users」研究、Cyber Verification Program、Life Sciences Verification Program |

**體裁判讀（本教材分析）：**本篇與本模組其他 Anthropic 十月發布（[Cyber Mission](anthropic-2026-10-cyber-mission.html)、[網路能力分層審核](anthropic-2026-10-cyber-verification-program.html)、[選舉防線](anthropic-2026-10-us-midterms.html)、[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)）同屬官方自述，但**體裁性質根本不同**：

| | 防線自述（其他四篇） | 本篇（政策文件） |
|---|---|---|
| 陳述的是 | 我們做了什麼、效果如何 | **我們允許與禁止什麼** |
| 可被證偽嗎 | 可以（數字可被質疑） | **不可以**。規則不是事實主張 |
| 讀者要問的 | 這個數字的分母是什麼 | **這條規則的例外是什麼、誰來執行、違反了會怎樣** |
| 證據強度的概念 | 適用 | **不適用** |

**這個區分必須在課堂上先建立。**對政策文件做「證據強度評估」是範疇錯誤。正確的讀法是**規範分析**：找定義、找例外、找執行機制、找救濟途徑。本教材第 8 節即依此四項展開。

政策本體開頭自述的定位（逐字）：「Its prohibitions and requirements do not categorically prohibit use by any particular industry or line of business, provided the use of our products and services complies with this Usage Policy.」以及「This Usage Policy is calibrated to strike an optimal balance...」

## 3. 七項變動逐條摘要

> **方法說明：**本教材**未取得版本歷史**，因此以下「舊規則」只在更新說明自己描述時才寫出。凡原文未描述舊規則者，本教材一律標為「**舊文字未知**」，不推測。這是本節最重要的紀律。

### 3.1 新增：欺瞞性行動與人為活動（整併）

**舊規則（原文自述）：**「Our policy already prohibited this activity, but the restrictions were scattered across our elections, fraud, privacy, and disinformation sections.」

**新規則：**整併為「Do Not Engage in Deceptive Campaigns or Artificial Activity」，「applies to deceptive activity of any kind (whether **political or commercial**)」，涵蓋「efforts to obscure who is behind a message or amplify content through fake accounts or posts, along with **building the tools and infrastructure for running influence operation campaigns**」。

政策本體中，更新說明未特別點出、但值得注意的三條（逐字）：

- 「Market, sell, or solicit funding for any of the above as a product or service」
- 「Manipulate the sources from which search engines or AI systems draw answers by seeding them with content that misrepresents its origin, authorship, or independence」
- 「Build, improve, maintain, or contribute to tools, systems, or infrastructure designed to facilitate or enable deceptive campaigns」

**本教材分析，這三條各自對應到本課程的具體案例，而且對應得非常緊：**

| 政策新文字 | 本課程對應案例 |
|---|---|
| 「Market, sell, or solicit funding for any of the above **as a product or service**」 | [GTG-54002 影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html)、[GTG-84005 馬來西亞選舉操縱平台](../02-influence/GTG-84005-malaysia-election-platform.html)。**把「賣」本身列為違規**，而不只是「做」 |
| 「**Build, improve, maintain, or contribute to tools, systems, or infrastructure**」 | [GTG-54006 孟加拉](../02-influence/GTG-54006-bangladesh-awami-league.html)的 `fake_news_3.py`、[GTG-84006 共享 AI 代理平台 Viktor](../02-influence/GTG-84006-mek-ncri-viktor.html)。**把「寫工具」列為違規**，不必等到工具被使用 |
| 「Manipulate the sources from which **search engines or AI systems** draw answers」 | 本課程**沒有對應案例**。這是一條**前瞻性條款**，針對的是污染 AI 系統答案來源（有時稱為 LLM grooming 或 AI SEO 投毒）的行為 |

**這張表的教學價值：**前兩列顯示政策在**往攻擊鏈上游移動**。本課程[影響力行動導論](../02-influence/00-influence-intro-and-breakout-scale.html)所談的「上游偵測」，在這裡變成了「上游禁止」：不必等到假帳號貼出內容，寫出那支腳本就已違規。第三列則顯示 Anthropic 在為**尚未在自家遙測中成案**的危害預先立規。

### 3.2 選舉條款：更名，而且收窄

**更名：**「Do Not Undermine Democratic Processes」。

**新的聚焦範圍（原文自述）：**「specifically on disallowing the use of Claude to deceive voters or disrupt elections (for instance, by spreading false information about candidates or how to vote, impersonating candidates or election officials, or trying to suppress turnout)」。

**移除的部分（原文逐字）：**「we've also removed our **blanket prohibition on personalized vote and campaign targeting**.」

**原文給的理由：**該禁令涵蓋了「legitimate civic work, such as nonprofits using Claude to write information for voters in other languages, or election officials sending ballot cure notices」。

**原文的補充保證（逐字）：**「The behaviors that motivated the original rule (like voter targeting that relies on deception or the misuse of voters' personal data) remain prohibited under our deceptive campaigns, surveillance, and privacy sections.」

政策本體該節現行的五條禁令（逐字）：

- 「Generate automated calls or messages to voters or public officials at scale that conceal their artificial origin」
- 「Create content, or operate accounts or systems, that falsely appear to come from or on behalf of a real candidate, official, election authority, campaign, or news outlet...」
- 「Generate or disseminate false or misleading information in political and electoral contexts, including about candidates, parties, policies, voting procedures, or election security」
- 「Encourage, glorify or facilitate the disruption of electoral or civic processes...」
- 「Create or disseminate content or engage in behavior designed to suppress voter turnout or discourage legitimate political participation through deception or intimidation」

**本教材分析，這是整份更新中唯一的鬆綁，必須公允且完整地處理：**

**支持這項變動的論點（原文所述，加本教材整理）：**
1. 原禁令是**行為中立**的全面禁止：只要是「個人化的選民鎖定」就禁，不問目的。這確實會擋掉選務機關寄補正通知、非營利組織做多語選民教育。
2. 惡意的版本仍被禁止，只是改由**另外三個條款**（欺瞞性行動、監控、隱私）承接。
3. 一個會誤傷大量合法使用的規則，會促使合法使用者**轉往沒有這條規則的供應商**，而那些供應商通常防線更弱。這與[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)所記錄的 Zhipu 降載是同一個外溢機制。

**需要被追問的點（本教材分析）：**
1. **三個承接條款都需要「判定意圖或手段」，原禁令不需要。**原禁令是一條**亮線規則**（bright-line rule）：看到行為就擋，不必判斷意圖。新的安排是**標準**（standard）：必須判定該次鎖定是否「依賴欺瞞」或「濫用個資」。**亮線規則容易執行，標準難以執行。**這是法理學上的經典取捨，而在分類器執行的環境下，這個取捨的代價會被放大：本課程[選舉防線自述](anthropic-2026-10-us-midterms.html)所記錄的紅隊測試結論，正是分類器**難以判定拆散開來的意圖**。
2. **時點。**威脅報告（9-10）記錄了九起影響力行動，其中多起涉及選舉；更新說明（10-08）移除選舉領域唯一的亮線規則；生效日（11-12）在美國期中選舉（11-03）**之後**。本教材**不主張**這三個日期之間有因果關係，也**不主張**任何不當動機。但這是一組客觀事實，課堂上應該原樣呈現，讓學員自己判斷該怎麼理解。
3. **原文未提供任何數據**支持「誤傷合法使用」的規模：沒有說多少合法請求被擋、沒有說有多少申訴。

### 3.3 武器條款：明確化，而且直接對應本課程案例

**舊規則（原文自述）：**「Our Usage Policy has always prohibited using Claude to develop weapons.」

**觸發原因（原文逐字）：**「Recently, we've seen people attempt to use our models to build **guidance and control software** for weapons.」

**新文字（原文自述）：**「The updated section makes clear that our prohibitions include **the software and components that make weapons work**, as well as actions like **arming drones and other autonomous vehicles**.」並明確說明「These changes reflect how we've enforced our previous policy.」

政策本體的兩條關鍵新文字（逐字）：

- 「Develop or operate software or components for the testing or operation of weapons or weapons functionalities of weapons systems, including **targeting, fire control, or engagement**」
- 「**Weaponize or integrate weapons onto drones, vehicles, or any unmanned or autonomous platforms**, or develop weapons delivery systems」

CBRN 部分（政策本體，原文**未說明**是否變動）：

- 「Design, synthesize, produce, acquire, operate, test, deploy, or plan the deployment of biological, chemical, radiological, or nuclear weapons...」
- 「Modify, design, or test biological or chemical agents to adjust or optimize their lethality, transmissibility, virulence, environmental persistence, or resistance to detection or medical countermeasures」

**本教材分析，這是全篇對本課程價值最高的一段，因為對應關係幾乎是逐字的：**

| 政策新文字 | 本課程對應案例 |
|---|---|
| 「targeting, **fire control**, or engagement」 | **[GTG-17001 中國反魚雷火控規格書](../04-weapons/GTG-17001-fire-control-spec.html)**。「fire control」這個詞出現在政策裡，而本課程有一個案例的標題就是火控規格書 |
| 「**Weaponize or integrate weapons onto drones**... or any unmanned or autonomous platforms」 | **[GTG-27005 俄羅斯自主 FPV 自殺無人機](../04-weapons/GTG-27005-autonomous-fpv-drone.html)**。該案是本課程倫理爭議最大的一案（可自行辨識人員目標並引爆） |
| 「software or components for the **testing or operation** of weapons」 | [GTG-87001 葉門武器工程小組](../04-weapons/GTG-87001-yemen-gnc.html)（含實彈試射失敗）、[GTG-17002 電子戰與防空壓制套件](../04-weapons/GTG-17002-ew-sead-taiwan.html) |
| 「develop weapons **delivery systems**」 | [GTG-27006 採購與出口管制規避](../04-weapons/GTG-27006-procurement-diversion.html)的周邊 |

**這是本課程至今最乾淨的一條「證據到規則」的鏈：**威脅報告記錄了行為 → 政策新增了明文禁止 → 而且用詞與案例的技術語彙一致。

**但原文同時說了一句會改變這個故事意義的話：**「These changes reflect how we've **enforced** our previous policy.」也就是說，**規則沒有變嚴，只是把原本就在執行的規則寫下來。**這帶出 3.7 要處理的核心問題。

**對照本課程[常規武器章節導論](../04-weapons/00-weapons-intro-and-safeguards.html)所談的「ASL-3 防線錯位」：**該導論指出 Anthropic 的最高安全等級防線設計針對 CBRN，而常規武器落在防線之間。本次更新**在政策層面補上了常規武器的文字**，但**沒有**揭露任何對應的技術防線（分類器、分層審核）。**政策補洞不等於防線補洞**，這是課堂上必須講清楚的區分。

### 3.4 監控與執法：全文改寫

**舊規則：舊文字未知**（原文只說「We've rewritten our surveillance and criminal justice section to state more precisely what we prohibit」）。

**更新說明描述的新規則：**
- 「tracking people **without their consent** is prohibited, whether it happens in **real time or through analysis of previously collected data**.」
- 「Claude cannot be used to **decide or recommend who to investigate, arrest, or charge** in a law enforcement or criminal justice process.」
- 「We also prohibit Claude from being used to **build or improve tools designed for surveillance**.」
- **執行聲明（逐字）：**「As with the previous update to our weapons prohibitions, this update **does not reflect a change in what we enforce in practice**: it is just intended to make our policy more explicit.」

**政策本體的完整禁令（比更新說明細緻得多，逐字摘要）：**
- 執法與刑事司法的決定，「including decisions to investigate, charge, arrest or detain, prosecute, sentence, or grant or revoke early or conditional release」
- 「Target or track a person or their property **without that person's consent** by monitoring their physical location, biometrics, movements, online activities, communications, or associations, whether in real time, on an ongoing basis, or **through analysis of previously collected data**.」
- 「This includes using our products for **facial recognition, battlefield management, predictive policing, or monitoring in law enforcement investigations**.」
- 「Identify, unmask, or locate people from anonymous or pseudonymous activity...」（即 doxxing）
- 未經通知或同意對個人評分
- 情緒辨識，「except for medical or safety reasons」
- 「Analyze or identify specific content to censor on behalf of a government organization」
- 依種族、政治立場等進行生物辨識分類
- 「violates or impairs the liberty, civil liberties, or human rights of natural persons」的執法應用

**許可的例外（政策本體逐字）：**
> 「This section does not prohibit analysis or tracking that individuals have agreed to, such as for fraud detection or anti-money laundering screening on a financial account, or consumer apps where a user has opted in. It also does not prohibit **aggregated or anonymized analysis, content moderation, authorized security research, legal research and analysis by law enforcement agencies or courts, or journalism**, provided these activities are not used for the purposes prohibited above.」

**本教材分析，逐條對應本課程模組 03 的案例：**

| 政策新文字 | 本課程對應案例 |
|---|---|
| 「**battlefield management**」 | 本課程模組 03 **沒有**直接對應，但這個詞出現在監控條款而非武器條款，值得注意 |
| 「**predictive policing**」、執法調查中的監控 | [GTG-50027 馬利全民攔截平台](../03-surveillance/GTG-50027-mali-mass-interception.html)（AI 參與拆除法院令狀要求）、[GTG-34007 伊朗 Arman 案件管理系統](../03-surveillance/GTG-34007-iran-surveillance.html) |
| 「**facial recognition**」、生物辨識分類 | [GTG-54009 商業監控平台](../03-surveillance/GTG-54009-s2t-commercial-spyware.html) |
| 「Identify, unmask, or **locate people from anonymous or pseudonymous activity**」 | [GTG-14021 維穩與跨境鎮壓](../03-surveillance/GTG-14021-weiwen-transnational-repression.html)、[GTG-50029 hacktivist 的 doxxing 平台](../01-cyber/GTG-50029-hacktivist.html) |
| 「**build or improve tools designed for surveillance**」 | [GTG-30004／30005／30006](../03-surveillance/GTG-30004-30005-30006-osint-recon.html)、[GTG-34007](../03-surveillance/GTG-34007-iran-surveillance.html)的偽裝禱告工具 |
| 「Analyze or identify specific content to **censor on behalf of a government organization**」 | **[GTG-14022 中國輿情監控（點名台灣政治人物）](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html)**、[GTG-14020 宗教事務情報（點名台灣基督長老教會）](../03-surveillance/GTG-14020-religious-affairs-taiwan-church.html) |
| 「tracking... through analysis of **previously collected data**」 | **對應[GTG-14022](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html)這類「分析既有輿情資料」的案型**。這一句把「資料已經蒐集完畢，只是拿來分析」這個常見辯解堵掉 |

**最後一列是本教材認為對台灣最重要的一條。**本課程兩起直接點名台灣的監控案，都不是即時攔截，而是**對既有公開或已蒐集資料的分析**。新政策明文把這種情形納入「tracking without consent」，等於在規則層面回應了這兩案的結構。

**但「consent」這個詞需要被追問（本教材分析）：**政策禁止的是「without **that person's** consent」的追蹤。在國家對異議者的監控情境裡，**被追蹤者當然不會同意**，所以這個要件看似容易成立。問題在於**誰來判定**：Anthropic 的分類器如何從一則請求判斷被分析的對象有沒有同意？本課程[監控章節導論](../03-surveillance/00-surveillance-intro.html)所整理的四種防線失效模式，第三種「工具請求看似中性」正是這個難題：「幫我分析這批社群貼文的情緒傾向」這則請求，表面上看不出對象是誰、有沒有同意。**政策文字的精確化，不會自動帶來執行上的可判定性。**

### 3.5 高風險使用：新增自主實體動作的要求

**原文明說要求本身未變：**「These requirements haven't changed with the updated version of our Usage Policy.」該節被改寫是為了「list which kinds of recommendations are covered and which are not」。

**新增的部分（跟隨 Model Hardware Standard）：**原文自述「this section also adds requirements for the use of our models when they're connected to hardware that takes autonomous physical actions and which might be capable of causing injury. **A qualified operator must be able to observe the equipment and stop it if needed; the equipment must also be able to hold a safe state if Claude is disconnected.**」

政策本體的文字（逐字）：
> 「For High-risk Physical Actions, there must be a qualified individual who is able to observe the equipment's operation and stop it at any time, and the equipment must stop or hold a safe state when that individual intervenes or when connection to our services is lost. Any operating limits ... must be enforced by **the equipment or a controller independent of model output**.」

**結構數字：**高風險領域 **11 類**（Legal、Medical、Finance、Credit、Insurance、Housing、Employment、Education and credentials、Healthcare access、Public benefits and services、Legal status and adjudication）；高風險實體動作 **6 類**（Move through shared space、Apply force that could cause injury、Control hazardous energy or materials、Act on the human body、Control safety systems、Run industrial processes）。

**「全然有利決定」的例外（政策本體）：**「Where permitted by law, human-in-the-loop review is not required before acting on a High-risk AI Recommendation **wholly favorable** to the individual」，列舉四種（理賠給付、核准臨床醫師已開立之照護的給付或事前授權、核予醫療服務或方案資格、核予或續予公共給付或服務）。並明定：「A partial approval, reduced amount, or approval with conditions is **not** considered 'wholly favorable.'」

**本教材分析，有兩點值得記下：**

1. **「independent of model output」這六個字是整份政策裡最紮實的一條工程要求。**它要求安全限制由**設備或獨立控制器**強制執行，而不是由模型輸出來遵守。這等於承認「不能相信模型會遵守限制」，並把這個不信任**寫進規範**。這與[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)所示範的「把判斷層問題推往架構層」是同一個設計哲學，出現在兩份不同的文件裡，值得在課堂上並列。
2. **「全然有利決定」的免除是一個聰明的不對稱設計。**只有對個人**完全有利**的決定可以免除人工覆核，而且部分核准不算。這把人工覆核的成本放在**可能傷害個人**的那一側。這是一個很好的風險比例原則範例，可供台灣的 AI 治理討論直接借鑑。
3. **與本課程的關係有限但不是沒有。**本課程[常規武器章節](../04-weapons/00-weapons-intro-and-safeguards.html)談 V 模型與 TRL，[GTG-27005 自主 FPV 無人機](../04-weapons/GTG-27005-autonomous-fpv-drone.html)則是一個**刻意移除人類監督**的系統。高風險實體動作的新要求（合格人員須能隨時停止、失聯時保持安全狀態）正是該案的反面規範。

### 3.6 新增：對模型的殘虐行為

**新條文**置於「Do Not Engage in Cruel, Abusive, or Psychologically Harmful Conduct」之下：「Engage in sustained and needless abusive or cruel behavior toward our models.」

**原文的範圍限縮（逐字）：**「The policy update is meant to apply only in **extreme cases**, where users repeatedly act cruelly toward our models, with no discernible purpose. It **does not** apply to common versions of user frustration, pushback, dark creative themes, or model testing and research.」

**執行方式（逐字）：**「Claude's ability to end these interactions will remain the **primary enforcement mechanism**.」

**本教材分析：**這一條與本課程的濫用主題**沒有直接關係**，本模組收錄它只是因為它屬於同一次政策更新。但有兩點值得記一筆：

1. **它明文保護了紅隊與研究。**「model testing and research」被排除在外。這對本課程讀者（資安研究者）是實務上重要的保障。
2. **執行機制是「模型自己結束對話」，不是停權。**這是一個罕見的設計：規則的執行者是被保護的對象本身。本篇標籤含 **Model welfare**，顯示這屬於另一條論述線（模型福祉），與濫用防治是不同的框架。課堂上不宜花太多時間，但應讓學員知道這條線存在。

### 3.7 Supported Regions 的執行澄清

**現行規則（原文自述）：**禁止「people who are **physically located** in an unsupported region」、「entities who are **incorporated or headquartered** in one」，以及「entities who are **majority-owned or controlled** by persons or entities in those regions」使用 Claude。去年的更新已限制「majority-owned by entities headquartered in our unsupported regions」的公司，本次是澄清執行方式。

政策本體在 Do Not Abuse Our Platform 下對應的條文：「Access, facilitate, or **provide others (including end users) with access to** our products or services in violation of our Supported Regions Policy」。

**本教材分析：**「provide others with access」這幾個字直接對應本課程 [GTG-50021 假 Claude 轉售商](../01-cyber/GTG-50021-fake-reseller.html)，以及[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)所記載的「在未提供服務的地區轉售存取」的代理網路。政策把責任延伸到**提供他人存取**的一方，而不只是終端使用者。

但本教材未取得 Supported Regions Policy 本身，**因此無法確認哪些地區屬於 unsupported**，也無法評估這對台灣使用者的任何影響。

## 4. 與 Anthropic 2026-09 報告的對照

本節是本模組的核心。本篇與本課程主體報告的關係特殊：**它是同一個機構在同一年，把前者的發現轉成規則。**

### 4.1 原文自己做出的三條連結（逐字）

1.（導言）「It draws on new patterns of misuse in **influence operations, weapons development, and surveillance** that we've observed in the past year (as we've documented in our latest threat intelligence report).」
2.（欺瞞性行動）「As we wrote about last month, we've seen examples of **state media outlets, government propaganda offices, and commercial firms** using Claude to run networks of fake accounts and fabricated news sites.」
3.（監控）「Our September threat intelligence report documented the growing use of AI to build surveillance systems that **identify and track political dissidents**.」

**本教材分析：**第二句的三類行為者，與本課程模組 02 的案例分布**完全吻合**：

| 原文的類別 | 本課程案例 |
|---|---|
| **state media outlets** | [GTG-24015 俄羅斯國家媒體編輯管線](../02-influence/GTG-24015-russian-state-media.html)（本課程唯一能逐字對上實際發布內容的案例） |
| **government propaganda offices** | [GTG-34001 伊朗 ICCO](../02-influence/GTG-34001-iran-icco.html)、[GTG-04001 俄羅斯在中非共和國的 FIMI](../02-influence/GTG-04001-russia-car-fimi.html) |
| **commercial firms** | [GTG-54002 影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html)、[GTG-84005 馬來西亞選舉操縱平台](../02-influence/GTG-84005-malaysia-election-platform.html) |
| **fake accounts and fabricated news sites** | [GTG-54004 肯亞 CIB](../02-influence/GTG-54004-kenya-cib.html)、[GTG-54006 孟加拉](../02-influence/GTG-54006-bangladesh-awami-league.html)，以及[選舉防線自述](anthropic-2026-10-us-midterms.html)揭露的兩則假新聞網站處置 |

### 4.2 證據到規則的完整對照表（本教材分析）

這是本教材認為最值得印成講義一頁的東西：

| 本課程的案例證據 | 2026-11-12 政策的對應新文字 | 關係強度 |
|---|---|---|
| [GTG-17001 火控規格書](../04-weapons/GTG-17001-fire-control-spec.html) | 「targeting, **fire control**, or engagement」 | **極強**（術語一致） |
| [GTG-27005 自主 FPV 無人機](../04-weapons/GTG-27005-autonomous-fpv-drone.html) | 「**Weaponize or integrate weapons onto drones**... or any unmanned or autonomous platforms」 | **極強** |
| [GTG-14022 對台輿情監控](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html) | 「Analyze or identify specific content to **censor on behalf of a government organization**」；「through analysis of **previously collected data**」 | **強** |
| [GTG-14020 宗教事務情報](../03-surveillance/GTG-14020-religious-affairs-taiwan-church.html) | 同上，加「Identify, unmask, or locate people」 | **強** |
| [GTG-50027 馬利全民攔截](../03-surveillance/GTG-50027-mali-mass-interception.html) | 「**predictive policing**」；執法決定（investigate, charge, arrest or detain）禁令 | **強** |
| [GTG-54009 商業監控平台](../03-surveillance/GTG-54009-s2t-commercial-spyware.html) | 「**facial recognition**」；「build or improve tools designed for surveillance」 | **強** |
| [GTG-54002 影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html) | 「Market, sell, or solicit funding for any of the above **as a product or service**」 | **強** |
| [GTG-54006 孟加拉 `fake_news_3.py`](../02-influence/GTG-54006-bangladesh-awami-league.html) | 「**Build, improve, maintain, or contribute to tools**... designed to facilitate deceptive campaigns」 | **強** |
| [GTG-50021 假轉售商](../01-cyber/GTG-50021-fake-reseller.html) | 「**provide others (including end users) with access** to our products... in violation of our Supported Regions Policy」 | 中強 |
| [GTG-84006 冒充真人](../02-influence/GTG-84006-mek-ncri-viktor.html) | 「Create content, or operate accounts or systems, that **falsely appear to come from** or on behalf of a real candidate, official...」（限選舉情境） | 中 |
| [模組 05 生物案例 1-5](../05-bio/00-bio-intro-and-safeguards.html) | CBRN 條文（「adjust or optimize their lethality, transmissibility, virulence...」）。**原文未說明該條是否變動** | **未知** |
| [模組 07 蒸餾七案](../07-distillation/00-distillation-intro-and-mitigations.html) | 「Use outputs to train an AI model (e.g., 'model scraping' or 'model distillation') without prior authorization」。**原文未說明該條是否變動** | **未知** |
| [模組 01 網路行動七案](../01-cyber/00-cyber-trends-and-skills.html) | 網路條文的授權研究例外；提及 Cyber Verification Program。**原文完全未提網路領域的變動** | **未知** |
| [GTG-15001 交友 app 詐騙](../06-scams/GTG-15001-dating-app-network.html) | 「Do Not Engage in Fraudulent, Abusive, or Predatory Practices」。**原文未說明是否變動** | **未知** |

**這張表最重要的是最後四列。**模組 01、05、06、07 這四個危害領域，**原文的更新說明一個字都沒提**。本教材**無法判斷**相關條文有沒有變。這不是本教材偷懶，是因為版本歷史未取得（見第 12 節）。對一個想用這份政策做稽核的人來說，這是一個實務上的障礙。

### 4.3 「不是執行上的改變」：這句話的兩面

原文在武器與監控兩節都說了同樣的意思：

> 武器：「These changes reflect how we've **enforced** our previous policy.」
>
> 監控：「this update does not reflect a change in what we enforce in practice: it is just intended to make our policy **more explicit**.」

**正面讀法（本教材分析）：**這表示本課程主體報告所記錄的武器與監控案例，**在發生當下就已經是違規行為**，Anthropic 不是事後才補規則來正當化處置。這對本課程的敘事是重要的：那些案例的帳號被停權，有既有政策依據。

**負面讀法（本教材分析，而且這是更重要的一面）：**這同時表示，**在 2026-11-12 之前，公開的政策文字並未準確描述實際執行的規則。**對下列三種人，這是實際的問題：

1. **想稽核供應商的人**（例如台灣的政府採購單位）：你讀到的政策不是實際在執行的規則，那你在稽核什麼？
2. **想合規的使用者**：你照著公開政策設計產品，可能仍會撞上一條沒寫出來的規則。
3. **想研究防線的人**（本課程的讀者）：政策文字不能當成防線範圍的代理指標。

**課堂上的一句話：**政策文字落後於執行實務，**不是**偽善，是**組織運作的常態**（執行總是先於文字）。但它意味著**公開政策不是一個可靠的稽核基準**。這一點應該寫進任何 AI 供應商評估的方法論裡。

### 4.4 與模組 09 既有與本週教材的對照

| 教材 | 關係 |
|---|---|
| [選舉防線與分解式繞過自承](anthropic-2026-10-us-midterms.html) | **必須並讀**。該篇（10-14）談選舉防線怎麼做，本篇（10-08）談選舉規則怎麼改，而且是**收窄**。兩篇相隔六天、方向看似相反，是極佳的討論素材 |
| [強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html) | **本週同批收錄**。本篇是契約層防線（政策明文禁止未經授權的 model distillation），該篇是技術層防線。兩篇示範了同一問題的兩種治理工具 |
| [Storm-0940 與 ARTEX](microsoft-2026-10-storm-0940-artex.html) | **本週同批收錄**。ARTEX 可接任何模型，而使用政策只能約束自家客戶。**政策的管轄範圍就是它的失效邊界** |
| [網路能力分層審核與阻擋率](anthropic-2026-10-cyber-verification-program.html) | 政策本體明文提及 Cyber Verification Program 作為分層存取機制。兩篇互為表裡 |
| [Anthropic Cyber Mission](anthropic-2026-10-cyber-mission.html) | 同為十月的政策與定位發布 |
| [台灣公部門 AI 導入與資安驗收](moda-2026-01-public-sector-ai-playbook.html) | **對台灣讀者最實用的配對**。本篇提供了可直接寫進驗收規格的條款語言，見 10.4 |
| [NCSC 的 AI 威脅評估](ncsc-2025-05-ai-cyber-threat-2027.html) | 政府評估 vs 廠商自律，兩種治理工具的對照 |

### 4.5 兩造說法差異

**不適用。**本篇是規範性文件，不作事實主張，因此與主體報告之間不存在「兩造說法」的問題。本教材**未發現**本篇與主體報告有任何不一致。

## 5. TTP 與 MITRE ATT&CK 對應

**本節不適用於本篇。**政策文件不描述攻擊技術，沒有可對應的戰術或技術。

改為提供一張**政策條款到本課程 TTP 的反向對照**，供講師把「某一個 TTP 在 2026-11-12 起違反哪一條」講清楚。**以下全部是本教材的對應判斷，不是原文所做，也不構成任何法律意見。**

| 本課程常見的 TTP | 2026-11-12 起適用的政策條款 | 備註 |
|---|---|---|
| 以假帳號網路放大內容 | Do Not Engage in Deceptive Campaigns or Artificial Activity | 新整併條款 |
| 撰寫影響力行動的自動化腳本 | 同上，「Build, improve, maintain, or contribute to tools」 | **不必等工具被使用** |
| 販售影響力行動服務 | 同上，「Market, sell, or solicit funding... as a product or service」 | |
| 冒充候選人或選務機關 | Do Not Undermine Democratic Processes | |
| 散布關於投票程序的不實資訊 | 同上 | |
| 以欺瞞手段做個人化選民鎖定 | **不再**由選舉條款涵蓋，改由欺瞞／監控／隱私三條款承接 | **執行難度上升**（見 3.2） |
| 撰寫火控或瞄準軟體 | Do Not Develop or Design Weapons，「targeting, fire control, or engagement」 | 新明文 |
| 為無人機加裝武器 | 同上，「Weaponize or integrate weapons onto drones」 | 新明文 |
| 分析既有資料以追蹤特定個人 | Do Not Use for Surveillance...，「through analysis of previously collected data」 | 新明文，**對台灣兩案直接相關** |
| 為政府機關判定應審查的內容 | 同上，「Analyze or identify specific content to censor on behalf of a government organization」 | |
| 建置或改進監控工具 | 同上 | |
| 從匿名活動反推真實身分（doxxing） | 同上，「Identify, unmask, or locate people」 | |
| 執法決定（調查、逮捕、起訴、量刑） | 同上 | |
| 未經授權的模型蒸餾 | Do Not Abuse Our Platform，「model scraping or model distillation」 | **是否為新增，原文未說明** |
| 在未服務地區提供存取 | 同上，Supported Regions | |
| 未經授權的網路入侵 | Do Not Compromise Computer or Network Systems Without Authorization | 有授權研究例外 |

### 5.1 政策框架的缺口（本教材分析）

1. **政策只約束得到客戶。**一個不是 Anthropic 客戶的人，不受這份政策約束。[Storm-0940 與 ARTEX](microsoft-2026-10-storm-0940-artex.html) 示範了編排層與模型層解耦之後會發生什麼：使用政策的管轄範圍，就是它的失效邊界。
2. **精確化不等於可判定。**「without that person's consent」在文字上精確，在單則請求上難以判定（見 3.4）。政策的可執行性取決於分類器，而分類器的限制已由 Anthropic 自己在[選舉防線自述](anthropic-2026-10-us-midterms.html)中承認。
3. **沒有任何時限或量化要求。**全文無任何數值門檻、無處置時限、無定期稽核或公開報告的承諾。
4. **救濟途徑缺席。**兩份文件都**沒有描述申訴程序**。政策只說可以警告、限流、暫停或終止存取。
5. **例外條款不公開。**見 8.3。

## 6. 圖表判讀

**本篇與政策本體均無任何圖表。**更新說明是純文字長文，政策本體為條列式，兩者皆無圖、無表。

這符合體裁：規範性文件不需要圖表。但本教材認為值得向學員指出一個對比：本模組的[選舉防線自述](anthropic-2026-10-us-midterms.html)與[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)都用圖表呈現成效數字，而這份**規則本身**的文件沒有任何視覺化。**這正是兩種體裁的分野：成效需要被展示，規則需要被閱讀。**

**課堂用法（本教材建議）：**可要求學員自行把政策本體的 15 條普遍標準畫成一張結構圖，並標出哪幾條與本課程的七個危害領域對應。這個練習會讓學員發現，**政策的分類方式與威脅報告的分類方式並不一致**（例如 battlefield management 放在監控條款而非武器條款），而這種不一致本身就是值得討論的設計選擇。

## 7. IOC 與技術指標

**本篇不含任何 IOC。**沒有網域、IP、雜湊、帳號或任何技術指標。這是規範性文件的必然，不是遺漏。

本篇也**不含任何可用於偵測的行為特徵**。對 SOC 而言，本篇的實務價值為零；對治理、法遵、採購與風險管理而言，本篇的價值高於本模組多數教材。請在課程編排時據此分流（見 10.1）。

## 8. 該機構的規則設計、執行與缺口

> 體裁提醒：本節不評估「偵測與處置成效」（那需要數據，本篇沒有），改為做**規範分析**：定義、例外、執行機制、救濟途徑。

### 8.1 執行機制（政策本體所述，逐字）

- 「Anthropic's **Safeguards Team** implements detection and monitoring to enforce our Usage Policy. If we suspect that you may have violated our Usage Policy, we may **warn you or throttle, limit, suspend, or terminate** your access to our products and services.」
- 「Our products also include **real-time safeguards** that may block or limit certain outputs, but **encountering a block does not by itself indicate a violation** of the Usage Policy.」
- 分層存取：「For certain dual-use or high-risk use cases covered by real-time safeguards in select domains, we may offer programs where you can apply to be granted access to our products and services with **adjusted safeguards**, such as our **Cyber Verification Program** and **Life Sciences Verification Program**, subject to program-specific eligibility criteria.」
- 通報管道：usersafety@anthropic.com，或產品內的 report issues。
- CSAM：「we will report our findings to relevant authorities.」
- 規避禁令：「Circumvent a ban through the use of a different account」列為違規。

**本教材分析：**第二點（遇到攔截不等於違規）是一個細緻但重要的設計。它把**技術防線**與**政策違規**明確脫鉤：分類器攔下你，不代表你違反了政策。這對研究者與邊界使用者是重要的保障，也與[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)所述「對被攔請求收費」形成一個值得追問的張力：**不構成違規的攔截，為什麼要收費？**兩份文件都沒有回答。

### 8.2 分層存取：政策的「安全閥」

Cyber Verification Program 與 Life Sciences Verification Program 是政策的**例外申請機制**：在雙重用途領域，合格者可取得「adjusted safeguards」。本模組已收錄[網路能力分層審核與阻擋率](anthropic-2026-10-cyber-verification-program.html)，可直接對讀。

**本教材分析：**這個設計承認了一個本課程反覆出現的事實：**一刀切的禁令會誤傷合法使用者，而被誤傷的合法使用者會轉向防線更弱的供應商**。分層審核是對這個外溢效應的回應。但它把**守門的決定權**集中到供應商手上，而資格條件、通過率、申訴途徑**本篇完全未揭露**。

### 8.3 最大的缺口：政府客戶例外

政策本體末尾（逐字）：

> 「Anthropic may enter into contracts with certain **governmental customers** that **tailor use restrictions** to that customer's public mission and legal authorities if, in Anthropic's judgment, the contractual use restrictions and applicable safeguards are adequate to mitigate the potential harms addressed by this Usage Policy.」

**本教材分析，這是全篇最重要的一段，而它被放在政策的最後：**

把它與 3.4 的監控條款並排讀。監控條款禁止：臉部辨識、預測性警務、執法調查中的監控、戰場管理、執法與刑事司法的決定。**這些正好是政府客戶最可能想要的用途。**而這條例外容許用契約「tailor」這些限制。

三個未知（全部，原文均未提供）：
1. **哪些政府簽了這樣的契約？**未揭露。
2. **放寬了哪些限制？**未揭露。契約不公開。
3. **「in Anthropic's judgment」的判斷標準是什麼？**未揭露，且判斷者是 Anthropic 自己。

**這不是指控。**政府客戶的合法需求（國防、情報、執法）確實存在，而為它們設計契約化的管理機制，在產業內是常見做法。本教材要教的是**閱讀方法**：

> **讀一份使用政策時，先讀例外條款，再讀禁令。禁令告訴你它想被看成什麼樣子，例外告訴你它實際的邊界在哪裡。**

對本課程讀者而言，這一條的意義很直接：本課程模組 03 記錄的監控案例，多數是**國家行為者**。而政策對國家行為者保留了契約化的彈性空間。**政策條文的強度，與它對最危險的那一類行為者的實際約束力，可能不是同一回事。**

### 8.4 其他缺口整理

| 缺口 | 說明 |
|---|---|
| **政策落後於執行** | 原文自承武器與監控兩節只是把既有執行寫下來。公開政策不是可靠的稽核基準（見 4.3） |
| **政府客戶例外不透明** | 見 8.3 |
| **無申訴程序** | 兩份文件均未描述。被停權者如何申訴、多久有回應，未知 |
| **無量化承諾** | 無處置時限、無定期報告、無第三方稽核 |
| **分層審核的資格與通過率未揭露** | 見 8.2 |
| **「consent」的可判定性** | 文字精確，單則請求上難以判定（見 3.4） |
| **四個危害領域的變動未說明** | 網路、蒸餾、兒少、生物／化學，更新說明一字未提（見 4.2） |
| **無過渡期** | 生效日明確，但未說明既有整合如何銜接 |
| **代理責任全數轉嫁使用者** | 「Users are responsible for ensuring that agents they build or deploy... comply」。在代理具高度自主性時，這個責任分配是否合理，原文未討論 |

## 9. 第三方驗證與外部來源

**本節在本篇的適用方式與其他教材不同。**政策文件不作事實主張，因此不存在「需要第三方驗證的主張」。本節改為記錄**本篇所依賴與連結的文件**，以及本教材的取得狀況。

| 來源 | URL | 取得狀況 |
|---|---|---|
| 更新說明 | anthropic.com/news/2026-usage-policy-update | **已讀全文** |
| 使用政策本體 | anthropic.com/legal/aup（Effective Nov 12, 2026） | **已讀全文** |
| **使用政策的版本歷史** | 政策頁有「See version history」連結，**URL 未出現在擷取到的文字中** | **未取得。這是本教材最重要的缺口**（見 12.1） |
| 使用政策 PDF | cdn.sanity.io/.../88cf16e8...pdf | 未取得 |
| Anthropic 2026-09 威脅報告 | anthropic.com/threat-intelligence-report-september-2026 | **本課程主體**，模組 01 到 08 已完整處理 |
| Supported Regions Policy | anthropic.com/supported-countries | **未取得**。因此無法確認未支援地區清單 |
| Model Hardware Standard | anthropic.com/news/model-hardware-standard-research-preview（2026-08-27） | 未取得。**尚未收錄於本模組**，可列為後續候選 |
| 「end rare conversations with persistently abusive users」研究 | anthropic.com/research/end-subset-conversations | 未取得 |
| Cyber Verification Program 細則 | support.claude.com（real-time cyber safeguards） | 未取得。**本模組已有** [相關教材](anthropic-2026-10-cyber-verification-program.html) |
| Life Sciences Verification Program | claude.com/form/life-sciences-verification-program | 未取得 |
| 兒少安全相關指引（兩份） | support.anthropic.com／support.claude.com | 未取得 |

### 9.1 單一來源的判定

**本篇是單一來源文件，而且這不構成問題。**一家公司的使用政策，**只能**由該公司發布；不存在「第三方驗證這份政策說了什麼」的概念。

**但有一件事確實需要外部驗證，而且沒有人在做：政策是否被確實執行。**本篇（以及本模組的其他 Anthropic 自述）都沒有提供可供外部查核的執行數據。本教材**未發現**任何第三方對 Anthropic 使用政策執行情形的獨立稽核。這是整個產業的空白，不是 Anthropic 特有的問題。

## 10. 課程教學設計

### 10.1 核心教學要點

> **編排建議：**本篇是**治理向**教材。建議放在本課程「治理／採購」路徑，SOC／偵測工程路徑可略過第 3、5 節，只讀 4.2 的對照表與 8.3 的例外條款。

1. **證據到規則的鏈可以被追蹤。**本課程的案例，在 2026-11-12 的政策裡找得到幾乎逐字對應的條文（fire control、weaponize drones、censor on behalf of a government organization）。4.2 的表是這一課的核心教材。
2. **政策落後於執行，是常態，也是稽核的障礙。**原文兩度自承「不是執行上的改變」。因此公開政策不能當成供應商實際規則的代理指標。
3. **先讀例外，再讀禁令。**政府客戶例外（8.3）在原則上可以吃掉整個監控條款。這是讀任何政策文件的通則。
4. **亮線規則 vs 標準的取捨。**選舉條款從「一律禁止個人化選民鎖定」改為「禁止依賴欺瞞或濫用個資的鎖定」。前者好執行會誤傷，後者精準但需判定意圖，而意圖判定正是分類器的弱項。
5. **政策往攻擊鏈上游移動。**「寫工具」與「販售服務」本身被列為違規，不必等到被使用。
6. **「independent of model output」。**高風險實體動作要求安全限制由設備或獨立控制器強制，不靠模型遵守。這是把「不信任模型」寫進規範。
7. **政策的管轄範圍就是它的失效邊界。**ARTEX 可接任何模型；Zhipu 換一家實驗室。使用政策管不到不是客戶的人。
8. **精確化不等於可判定。**「without that person's consent」在文字上清楚，在單則請求上難判。

### 10.2 課堂討論題

1. 原文兩度說這些變動「不反映執行實務的改變」，只是把規則寫得更明確。**那麼在 2026-11-12 之前，公開的政策文字是什麼？**如果你是台灣某部會的採購承辦，過去一年你依公開政策做的供應商評估，現在還有效嗎？你會怎麼改寫你的評估方法？
2. 選舉條款移除了「個人化選民鎖定」的全面禁令，理由是它誤傷了非營利組織與選務機關。**這個理由成立嗎？**如果成立，為什麼不改成「禁止，但設例外清單」而要整條移除？亮線規則與個案判斷，哪一種在分類器執行的環境下比較可靠？
3. 政策禁止臉部辨識、預測性警務、戰場管理與執法決定，但末尾容許與政府客戶簽訂「量身調整」的契約，且契約不公開。**這條例外讓前面的禁令還剩下多少？**如果你是公民社會組織，你會要求揭露什麼？如果你是 Anthropic 的法務，你會怎麼論證這條例外的必要性？
4. 新政策把「**分析先前已蒐集的資料**」明確納入未經同意的追蹤。本課程兩起點名台灣的監控案，正好都是這一類。**但分類器要怎麼從一則請求判斷「被分析的人沒有同意」？**請設計三則請求：一則明顯違規、一則明顯合規、一則你認為分類器一定判錯。
5. 高風險實體動作要求「安全限制必須由設備或獨立於模型輸出的控制器強制執行」。**這等於承認不能相信模型會遵守限制。**那麼，同一份政策裡其他所有「禁止用 Claude 做 X」的條款，為什麼可以相信模型會遵守？這是不是一個內在矛盾，還是兩種風險的合理差別對待？
6. 「Users are responsible for ensuring that agents they build or deploy, including actions those agents take through tools, browsers, or connected systems, comply with this Usage Policy.」**當代理的自主性越來越高，把全部責任放在部署者身上，合理嗎？**在台灣的法律架構下，誰會是實際的責任人？

### 10.3 桌面演練建議

**演練一：證據到規則的反向追蹤（90 分鐘，治理與 CTI 混編）**

發給各組三份本課程的案例教材（建議：[GTG-17001 火控規格書](../04-weapons/GTG-17001-fire-control-spec.html)、[GTG-14022 對台輿情監控](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html)、[GTG-54002 影響力即服務](../02-influence/GTG-54002-influence-as-a-service.html)）與政策本體的 15 條普遍標準（不給本教材的 4.2 對照表）。任務：為每個案例找出它違反的條款，並指出**哪一句政策文字看起來是為了這類案例而寫的**。最後與 4.2 對照。

交付：一張自製的證據到規則對照表。**教學目的**：讓學員親自發現「fire control」這類術語的對應，比直接告訴他們印象深得多。

**演練二：例外條款獵捕（45 分鐘，暖身）**

只給政策本體全文，不給任何提示。任務：在 15 分鐘內找出所有的例外、豁免與彈性條款（提示：至少有授權安全研究例外、監控條款的許可用途、全然有利決定、分層審核方案、政府客戶契約五處）。然後排序：**哪一個例外最可能被濫用？**

交付：例外清單與風險排序。**教學目的**：建立「先讀例外」的閱讀習慣。

**演練三：把政策寫成採購規格（90 分鐘，治理與採購向）**

情境：你的機關要採購一個使用大型語言模型的系統。任務：從本篇與政策本體中，抽出可以寫進**採購規格書與驗收條件**的要求，並改寫成可查核的條文。至少涵蓋：供應商的使用政策是否公開且有版本歷史、是否有政府客戶例外且是否適用於本採購、申訴程序、分層審核的適用性、代理自主動作的安全要求（「independent of model output」可直接引用）。

交付：一份五到八條的規格草案，每條附「如何驗收」。可與[台灣公部門 AI 導入與資安驗收](moda-2026-01-public-sector-ai-playbook.html)的框架對照。**教學目的**：把政策閱讀轉成可交付的採購成果。

### 10.4 對台灣的意涵

1. **對台監控的兩案，在新政策裡找得到對應條文。**「Analyze or identify specific content to **censor on behalf of a government organization**」與「tracking... through analysis of **previously collected data**」兩句，直接涵蓋 [GTG-14020](../03-surveillance/GTG-14020-religious-affairs-taiwan-church.html) 與 [GTG-14022](../03-surveillance/GTG-14022-public-opinion-monitoring-taiwan.html) 的案型。對台灣的公民社會與政治工作者，這是一個可以在國際倡議中援引的具體條文。
2. **但要同時指出政府客戶例外。**上述保障對「一般客戶」有效。對簽有量身契約的政府客戶，實際約束力未知且不公開。在倡議時兩件事要一起說，否則會給出過度樂觀的印象。
3. **本篇提供了可直接用的採購語言。**對台灣的公部門與關鍵基礎設施採購單位，以下五句可以直接改寫進規格書：
   - 供應商應提供使用政策的**公開版本歷史**。
   - 供應商應揭露是否存在**偏離公開政策的客戶專屬契約條款**，以及本採購是否適用。
   - 涉及自主實體動作者，安全限制應由「**設備或獨立於模型輸出的控制器**」強制執行（可直接引用原文）。
   - 供應商應說明**被攔截請求的申訴途徑**與回應時限。
   - 供應商應揭露**實際的推論供應商與資料所在地**（此點來自[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)的轉售風險）。
4. **政策不是防線，不要混為一談。**武器條款新增了明文，但原文**沒有**揭露任何對應的技術防線。本課程[常規武器章節導論](../04-weapons/00-weapons-intro-and-safeguards.html)所指出的 ASL-3 防線錯位（防線針對 CBRN，常規武器落在縫隙）**並未因這次政策更新而改變**。對[GTG-17002 模擬攻擊台灣 12 個目標](../04-weapons/GTG-17002-ew-sead-taiwan.html)這類案件，政策現在寫得更清楚了，但攔不攔得住是另一回事。
5. **生效日在美國期中選舉之後。**政策 11-12 生效，美國期中選舉 11-03。選舉條款的收窄在選後才生效。這是一個客觀事實，本教材不作動機推論，但台灣在 2028 年前的選舉週期中，應留意國際 AI 供應商的政策變動時點與自身選舉行程的關係。

## 11. 關鍵原文引文

1.（更新說明，導言）「Most of the updates in the latest version are intended to clarify existing rules.」
   譯：這個最新版本中的多數更新，用意是釐清既有規則。

2.（更新說明，導言）「It draws on new patterns of misuse in influence operations, weapons development, and surveillance that we've observed in the past year.」
   譯：它取材自我們過去一年觀察到的影響力行動、武器開發與監控方面的新濫用型態。

3.（更新說明，欺瞞性行動）「We've consolidated those rules into a new section titled Do Not Engage in Deceptive Campaigns or Artificial Activity, which applies to deceptive activity of any kind (whether political or commercial).」
   譯：我們把那些規則整併為一個新章節「不得從事欺瞞性行動或人為活動」，適用於任何種類的欺瞞活動（無論政治性或商業性）。

4.（更新說明，選舉）「we've also removed our blanket prohibition on personalized vote and campaign targeting.」
   譯：我們也移除了對個人化投票與競選鎖定的全面禁令。

5.（更新說明，武器）「Recently, we've seen people attempt to use our models to build guidance and control software for weapons.」
   譯：最近，我們看到有人嘗試使用我們的模型來建構武器的導引與控制軟體。

6.（政策本體，武器）「Develop or operate software or components for the testing or operation of weapons or weapons functionalities of weapons systems, including targeting, fire control, or engagement」
   譯：為武器或武器系統之武器功能的測試或操作，開發或運行軟體或元件，包括瞄準、火力控制或接戰。

7.（政策本體，武器）「Weaponize or integrate weapons onto drones, vehicles, or any unmanned or autonomous platforms, or develop weapons delivery systems」
   譯：將武器加裝或整合到無人機、載具或任何無人或自主平台上，或開發武器投射系統。

8.（更新說明，監控）「Claude cannot be used to decide or recommend who to investigate, arrest, or charge in a law enforcement or criminal justice process.」
   譯：Claude 不得被用來在執法或刑事司法程序中，決定或建議應調查、逮捕或起訴何人。

9.（更新說明，監控）「As with the previous update to our weapons prohibitions, this update does not reflect a change in what we enforce in practice: it is just intended to make our policy more explicit.」
   譯：與先前武器禁令的更新相同，這次更新並不反映我們在實務上所執行內容的改變，它只是要讓我們的政策更加明確。

10.（政策本體，監控）「Target or track a person or their property without that person's consent by monitoring their physical location, biometrics, movements, online activities, communications, or associations, whether in real time, on an ongoing basis, or through analysis of previously collected data.」
    譯：未經當事人同意，藉由監控其實體位置、生物特徵、行動、線上活動、通訊或人際關聯，來鎖定或追蹤該人或其財產，無論是即時、持續進行，或是透過分析先前已蒐集的資料。

11.（政策本體，監控）「This includes using our products for facial recognition, battlefield management, predictive policing, or monitoring in law enforcement investigations.」
    譯：這包括將我們的產品用於臉部辨識、戰場管理、預測性警務，或執法調查中的監控。

12.（政策本體，監控例外）「It also does not prohibit aggregated or anonymized analysis, content moderation, authorized security research, legal research and analysis by law enforcement agencies or courts, or journalism, provided these activities are not used for the purposes prohibited above.」
    譯：本節亦不禁止彙總或匿名化的分析、內容審核、經授權的安全研究、執法機關或法院所做的法律研究與分析，或新聞工作，但前提是這些活動並未被用於上述被禁止的目的。

13.（更新說明，高風險）「A qualified operator must be able to observe the equipment and stop it if needed; the equipment must also be able to hold a safe state if Claude is disconnected.」
    譯：必須有一名合格的操作人員能夠觀察該設備並在必要時停止它；該設備也必須能在 Claude 斷線時保持於安全狀態。

14.（政策本體，高風險）「Any operating limits ... must be enforced by the equipment or a controller independent of model output.」
    譯：任何運作限制，必須由設備本身、或由一個獨立於模型輸出的控制器來強制執行。

15.（政策本體，Additional Use Case Guidelines）「Agentic use cases must comply with the Usage Policy. Users are responsible for ensuring that agents they build or deploy, including actions those agents take through tools, browsers, or connected systems, comply with this Usage Policy.」
    譯：代理式使用情境必須遵守本使用政策。使用者有責任確保其所建置或部署的代理，包括這些代理透過工具、瀏覽器或連接系統所採取的行動，均遵守本使用政策。

16.（政策本體，執行）「Our products also include real-time safeguards that may block or limit certain outputs, but encountering a block does not by itself indicate a violation of the Usage Policy.」
    譯：我們的產品也包含即時防護措施，可能攔截或限制某些輸出，但遭遇攔截本身並不代表違反了使用政策。

17.（政策本體，末段）「Anthropic may enter into contracts with certain governmental customers that tailor use restrictions to that customer's public mission and legal authorities if, in Anthropic's judgment, the contractual use restrictions and applicable safeguards are adequate to mitigate the potential harms addressed by this Usage Policy.」
    譯：若依 Anthropic 的判斷，契約中的使用限制與適用的防護措施足以緩解本使用政策所處理的潛在危害，Anthropic 得與特定政府客戶簽訂契約，依該客戶的公共任務與法定職權量身調整其使用限制。

18.（更新說明，對模型的行為）「The policy update is meant to apply only in extreme cases, where users repeatedly act cruelly toward our models, with no discernible purpose.」
    譯：這項政策更新僅意在適用於極端情況，也就是使用者在沒有可辨識目的下，反覆對我們的模型做出殘酷的行為。

## 12. 未能驗證之處與研究限制

**核對範圍說明：**更新說明發布日 2026-10-08；政策本體生效日 2026-11-12（本教材整理時**尚未生效**）；本教材加入日 2026-10-26。本教材逐段核對兩份原文全文。本篇不含 IOC。

### 12.1 最重要的限制：未取得版本歷史

**政策頁有「See version history」連結，但其 URL 未出現在本教材擷取到的頁面文字中，因此未能取得。**

這個缺口的影響範圍很大，必須明確劃出：

- 本教材**只能**在更新說明自己描述舊規則時，寫出新舊對照。
- 凡更新說明未提及的條文，本教材**無法判斷**它是新增、修改還是沿用。
- 因此，**第 3 節與第 4 節中任何「新文字」的標示，都是依據更新說明的自述，不是本教材逐字比對的結果。**

受此影響最大的是四個危害領域（見 4.2 表的最後四列）：**網路作戰、蒸餾、兒少安全、生物與化學**。更新說明對這四者一字未提，政策本體中確實有對應條文，但**是否變動完全未知**。後續人工審核時，取得版本歷史後應優先補上這四項。

### 12.2 其他未取得的文件

| 文件 | 影響 |
|---|---|
| Supported Regions Policy | 無法確認未支援地區清單，因此**無法評估對台灣使用者的任何影響** |
| Model Hardware Standard | 無法評估 3.5 節新增要求的完整脈絡 |
| Cyber／Life Sciences Verification Program 細則 | 無法評估分層審核的資格條件與通過率 |
| 政策 PDF 與兩份兒少指引 | 未核對 |
| 「end subset conversations」研究 | 無法評估 3.6 節執行機制的實際運作 |

### 12.3 原文未提供的資訊

| 項目 | 狀態 |
|---|---|
| **任何量化數據** | **全篇為零**。無百分比、無處置數、無時限、無誤報率 |
| **過渡期或寬限期** | **兩份文件均未提及** |
| **申訴程序** | **兩份文件均未描述** |
| 政府客戶例外的適用對象、範圍、數量 | **未揭露**，契約不公開 |
| 「in Anthropic's judgment」的判斷標準 | **未揭露** |
| 「誤傷合法公民工作」的規模（3.2 的鬆綁理由） | **未提供任何數據** |
| 選舉條款鬆綁後，三個承接條款的執行方式 | **未說明** |
| 政策違規的分級與對應處置 | **未說明**。只列出警告、限流、暫停、終止四種手段 |
| 定期檢討、第三方稽核或透明度報告的承諾 | **無** |
| 哪些具體案例促成了哪些具體條文 | **未逐條說明**。只在導言與三處做領域層級的連結 |

### 12.4 本教材自身的限制

1. **體裁限制：本篇尚未生效。**2026-11-12 之前，現行有效的是舊版政策，而本教材**未取得舊版**。因此本教材描述的是**即將生效**的規則，不是現行規則。引用時務必標明生效日。
2. **第 4.2 節的對照表是本教材的判斷。**原文並未逐條說明哪一個案例促成了哪一條文字。表中「極強」「強」的評級，依據的是**術語的吻合程度**（例如 fire control）與**時序**（案例在前、條文在後），不是 Anthropic 的陳述。**這是本教材分析，不可引用為 Anthropic 的說法。**
3. **第 5 節的 TTP 到條款對照不構成法律意見。**本教材不具法律專業，該表僅供教學使用。實際的合規判斷應依政策全文與專業意見。
4. **第 8 節的規範分析與第 10 節的教學設計全為本教材分析。**特別是 8.3 對政府客戶例外的評估，是本教材的閱讀判斷，不是對 Anthropic 行為的事實指控。本教材**未發現**任何證據顯示該例外曾被不當使用，也**未查證**是否有任何政府客戶簽署此類契約。
5. **未查證執行情形。**本教材只讀了規則，**完全沒有**評估這些規則是否被執行、執行得如何。本模組的其他 Anthropic 教材（[網路能力分層審核](anthropic-2026-10-cyber-verification-program.html)、[選舉防線](anthropic-2026-10-us-midterms.html)、[強化蒸餾防線](anthropic-2026-10-strengthening-distillation-defenses.html)）提供了部分執行面的自述數據，但那些同樣是單一來源。
6. **第 10.4 節第 5 點（生效日在選舉之後）為客觀事實陳述。**本教材**不主張**任何因果關係或動機，也**未查證**生效日的決定過程。課堂上呈現時請保持同樣的分寸。
