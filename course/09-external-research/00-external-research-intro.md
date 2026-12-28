# 模組 09 導論：延伸研究，其他機構的 AI 濫用研究

> 課程模組：09 延伸研究 ｜ 整理日期：2026-09-14 ｜ 維護方式：每週由排程研究代理自動增補，人工事後審核

## 1. 這個模組是什麼

模組 01 到 08 逐案拆解 Anthropic 2026-09 的威脅情報報告。那份報告最大的方法論限制，是它幾乎全部建立在**單一平台的遙測**上：Anthropic 只看得到 Claude 上發生的事。要判斷一個趨勢是「AI 濫用的普遍現象」還是「某一家平台的觀察偏差」，就必須拿其他平台、其他機構的同類研究來對照。

本模組收錄這些同類研究，每份一份教材，固定十二節，其中第 4 節「與 Anthropic 2026-09 報告的對照」是全模組的核心：同一個行為者在不同平台留下什麼痕跡、哪些 TTP 跨平台重複出現、哪些結論只有一家說了算。

## 2. 收錄標準

- **一手來源**：機構官方發布的報告、部落格長文、PDF，或同行審查的學術論文。新聞轉述只能當佐證。
- **同類主題**：AI 模型被濫用的實際案例與趨勢，或針對這類濫用的偵測與防線研究。
- **固定掃描來源**：Anthropic、OpenAI、Google GTIG、Microsoft、Meta、英國 NCSC、美國 CISA、ENISA、Europol、Graphika、DFRLab、Recorded Future、CSET、RAND、arXiv，以及台灣的國家資通安全研究院與 TWCERT／CC。
- **排除**：無新資料的評論、無法取得原文的二手報導、與 AI 濫用無直接關係的一般資安報告。

## 3. 怎麼讀這個模組

建議兩條路徑：

1. **時間軸**：先讀 Anthropic 自己的前作（2025-03、2025-08、2025-11、2026-02），看同一家平台的觀察怎麼從「對話式協助」演變到「agentic 編排」，再回頭讀 2026-09 報告的趨勢章節。
2. **橫向比較**：挑觀察期間接近的 OpenAI 與 Google GTIG 報告，和 2026-09 報告並讀，先對齊行為者、TTP 與分類定義，再檢查底層資料是否獨立。三家轉述同一線索仍可能是單一來源；兩家有獨立遙測則可能支持指定的跨平台主張，沒有固定的機構數門檻。

每份教材第 9 節應分開標示「來源類型、資料獨立性、驗證了哪個主張」。媒體轉述、官方編目與第三方評論，不自動增加事件證據。共用判讀規則見[證據與方法](../shared/04-evidence-and-methods.html)。

## 4. 收錄清單

下表由建置腳本依各教材的中繼資料自動產生，新到舊排序。

<!-- LEDGER:START -->
| 機構 | 發布 | 原文標題 | 教材 |
|---|---|---|---|
| 微軟安全研究與威脅情報團隊（Microsoft Security Research） | 2026-12-23 | [Behind the prompts: What agentic attackers' own conversations reveal](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/) | [攻擊者與代理的對話紀錄](microsoft-2026-12-behind-the-prompts.html) |
| 微軟安全研究與 Defender Experts（Microsoft Security Research） | 2026-12-22 | [Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/) | [Storm-3429 濫用整合憑證](microsoft-2026-12-storm-3429-ivanti-credentials.html) |
| 微軟安全研究團隊（Microsoft Security Research） | 2026-12-21 | [Beyond ARTEX: What CyberStrikeAI teaches defenders about agentic offensive frameworks](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/) | [CyberStrikeAI 框架側寫與下架](microsoft-2026-12-cyberstrike-defender-lessons.html) |
| Anthropic（Responsible Scaling Officer 具名）（Anthropic） | 2026-12-18 | [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) | [封鎖 LLM 預訓練研究用途](anthropic-2026-12-expanding-safeguards-ai-research.html) |
| Anthropic 威脅情報與 Safeguards 團隊（Anthropic） | 2026-12-15 | [Disrupting the use of Claude in a deceptive recruitment operation for Russia's war in Ukraine](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia) | [GTG-23003 欺騙式招募行動](anthropic-2026-12-deceptive-recruitment-russia.html) |
| 微軟安全研究團隊（Microsoft Security Research）（Microsoft Security Research） | 2026-12-14 | [Agentic offensive framework used in software supply chain attack affecting hundreds](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/) | [更新通道變成可持續改寫的通道](microsoft-2026-12-aof-supply-chain-updater.html) |
| 微軟資安（Microsoft Security） | 2026-12-11 | [Beyond patching: Protecting your business against AI-enabled attacks like ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/) | [修補之後，存取仍在](microsoft-2026-12-artex-beyond-patching.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-12-08 | [ClickFix campaign targets crypto users with AI coding agent](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/) | [編碼代理成為受害端執行引擎](microsoft-2026-12-clickfix-opencode-agent.html) |
| 微軟安全研究團隊（Microsoft Security Research） | 2026-12-02 | [Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/) | [供應鏈投毒後清點 AI 套件](microsoft-2026-12-softwareok-ai-inventory.html) |
| 微軟安全研究團隊（Microsoft Security Research） | 2026-12-01 | [Threat actors use AI-assisted framework to target Linux systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/) | [CyberStrikeAI 與 ISP 的 13 分鐘](microsoft-2026-12-cyberstrike-linux-isp.html) |
| 微軟安全研究團隊（Microsoft Security Research） | 2026-11-29 | [Defending against ARTEX with Microsoft Perception](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/) | [防禦代理的產出與那個零](microsoft-2026-11-perception-artex-defense.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-11-25 | [What defenders need to know about ARTEX, the agentic AI framework threat actors abuse](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) | [ARTEX 防禦者指引與來源揭露](microsoft-2026-11-artex-defender-guide.html) |
| 微軟安全研究團隊（Microsoft Security Research） | 2026-11-17 | [The risks of device code authentication for AI coding agents](https://www.microsoft.com/en-us/security/blog/2026/11/17/the-risks-of-device-code-authentication-for-ai-coding-agents/) | [AI 編碼代理的裝置代碼風險](microsoft-2026-11-device-code-ai-coding-agents.html) |
| Google 威脅情報小組與 Mandiant（Google GTIG） | 2026-11-16 | [GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) | [首見全自動漏洞利用管線](gtig-2026-11-agentic-threshold.html) |
| 微軟 Defender Research 與 AI Red Team（Microsoft AI Red Team） | 2026-11-12 | [Trained to betray: How post-training supply chain attacks hijack coding agents](https://www.microsoft.com/en-us/security/blog/2026/11/12/trained-to-betray-how-post-training-supply-chain-attacks-hijack-coding-agents/) | [後訓練投毒劫持編碼代理](microsoft-2026-11-post-training-supply-chain.html) |
| 微軟威脅情報團隊與微軟研究院（Microsoft Threat Intelligence） | 2026-11-10 | [Detecting sleeper agents hiding in AI model neurons](https://www.microsoft.com/en-us/security/blog/2026/11/10/detecting-sleeper-agents-hiding-in-ai-model-neurons/) | [權重層後門與模型稽核](microsoft-2026-11-sleeper-agent-neurons.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-11-06 | [ARTEX abuse expands as cybercriminals target financial sector](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/) | [ARTEX 擴散至東南亞金融業](microsoft-2026-11-artex-financial-sector.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-11-05 | [Threat actors use agentic AI tooling to find and abuse exposed secrets](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/) | [代理搜捕外洩 secrets 與雲端濫用](microsoft-2026-11-agentic-secret-hunting.html) |
| Google 威脅情報小組與 Mandiant（Google GTIG） | 2026-11-02 | [The Rise of LLMJacking: How Threat Actors Monetize Compromised Cloud and Model Resources](https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models) | [盜用雲端模型存取與轉售](gtig-2026-11-llmjacking.html) |
| Google 威脅情報小組與 Mandiant（Google GTIG） | 2026-10-30 | [ARTEX and Friends: Enter Agentic Offensive Frameworks](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) | [ARTEX 與代理式攻擊框架](gtig-2026-10-artex-agentic-offensive-frameworks.html) |
| 微軟安全研究團隊（Microsoft Security Research） | 2026-10-30 | [Inside a malicious Claude Code-branded extension and its persistent SSH backdoor](https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/) | [假冒 Claude Code 套件與 SSH 後門](microsoft-2026-10-claude-code-branded-extension.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-10-29 | [Tracking AI adoption in North Korean threat actor tradecraft](https://www.microsoft.com/en-us/security/blog/2026/10/29/tracking-ai-adoption-in-north-korean-threat-actor-tradecraft/) | [北韓行為者的 AI 採用分級](microsoft-2026-10-dprk-ai-adoption.html) |
| 微軟安全研究團隊（Microsoft Security Research） | 2026-10-23 | [Inside the LiteLLM 1.107.0 supply chain compromise: Credential theft through Python startup hooks](https://www.microsoft.com/en-us/security/blog/2026/10/23/inside-the-litellm-1-107-0-supply-chain-compromise-credential-theft-through-python-startup-hooks/) | [模型閘道供應鏈入侵與憑證竊取](microsoft-2026-10-litellm-supply-chain.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-10-21 | [AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) | [ARTEX 代理框架與供應鏈入侵](microsoft-2026-10-storm-0940-artex.html) |
| Anthropic（Anthropic） | 2026-10-14 | [Preparing for the 2026 US midterms](https://www.anthropic.com/news/2026-us-midterms) | [選舉防線與分解式繞過自承](anthropic-2026-10-us-midterms.html) |
| Anthropic（Anthropic） | 2026-10-12 | [Strengthening our defenses against distillation attacks](https://www.anthropic.com/news/distillation-defenses) | [蒸餾防線成效與跨供應商降載](anthropic-2026-10-strengthening-distillation-defenses.html) |
| Anthropic 對齊團隊（Anthropic） | 2026-10-09 | [Investigating unintended model actions in our evaluations and internal use](https://www.anthropic.com/research/investigating-unintended-model-actions) | [模型在評測中的未預期動作](anthropic-2026-10-unintended-model-actions.html) |
| Anthropic（Anthropic） | 2026-10-08 | [2026 Usage Policy update](https://www.anthropic.com/news/2026-usage-policy-update) | [使用政策改版與政府客戶例外](anthropic-2026-10-usage-policy-update.html) |
| Anthropic（Anthropic） | 2026-10-08 | [Introducing the Anthropic Cyber Mission](https://www.anthropic.com/news/anthropic-cyber-mission) | [關鍵基礎設施與開源防禦計畫](anthropic-2026-10-cyber-mission.html) |
| 微軟 FORGE Lab（Microsoft Security）（Microsoft） | 2026-10-07 | [3 lessons from frontier AI vulnerability research](https://www.microsoft.com/en-us/security/blog/2026/10/07/3-lessons-from-frontier-ai-vulnerability-research/) | [AI 漏洞探勘的規模與成本](microsoft-2026-10-forge-frontier-ai-vuln-research.html) |
| Anthropic（Anthropic） | 2026-10-06 | [Expanding the Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program) | [網路能力分層審核與阻擋率](anthropic-2026-10-cyber-verification-program.html) |
| 微軟（Microsoft） | 2026-10-01 | [Microsoft Digital Defense Report 2026](https://www.microsoft.com/en-us/corporate-responsibility/topics/cybersecurity/reports/microsoft-digital-defense-report/) | [微軟數位防禦報告 2026](microsoft-2026-10-digital-defense-report.html) |
| Google 威脅情報小組（Google GTIG） | 2026-09-30 | [Vulnerability Discovery and Exploitation Trends in the AI Era](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era) | [AI 時代的漏洞揭露與利用趨勢](gtig-2026-09-vulnerability-trends-ai-era.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-09-25 | [Storm-3168: Agentic-driven cloud attacks using compromised service principals](https://www.microsoft.com/en-us/security/blog/2026/09/25/storm-3168-agentic-driven-cloud-attacks-using-compromised-service-principals/) | [Azure 服務主體盜用與破壞](microsoft-2026-09-storm-3168-agentic-cloud.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-09-22 | [Unmasking EvilTokens: Getting to the root of device code phishing](https://www.microsoft.com/en-us/security/blog/2026/09/22/unmasking-eviltokens-getting-to-the-root-of-device-code-phishing/) | [AI 釣魚即服務與授權竊取](microsoft-2026-09-eviltokens-device-code-phishing.html) |
| Hacktron AI（獨立資安研究）（Hacktron AI） | 2026-09-13 | [Hacking OpenAI (libheif Heist)](https://www.hacktron.ai/blog/hacking-openai) | [用 Claude Opus 5 攻進 OpenAI：libheif 影像鏈與 CTF 框定繞過](hacktron-2026-09-openai-libheif-rce.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-09-10 | [Detect and disrupt AI-themed attacks with Microsoft Defender](https://www.microsoft.com/en-us/security/blog/2026/09/10/detect-and-disrupt-ai-themed-attacks-with-microsoft-defender/) | [冒用 AI 品牌的攻擊與處置](microsoft-2026-09-ai-themed-attacks-defender.html) |
| Google 威脅情報小組（Google GTIG） | 2026-09-09 | [GTIG AI Threat Tracker: From Prompting to Autonomy – The Evolution of Adversarial AI](https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai) | [從提示到自主：對抗性 AI](gtig-2026-09-ai-threat-tracker.html) |
| Mandiant（Google Cloud）（Mandiant） | 2026-08-18 | [Staying Ahead of Adversarial AI Through Agentic Source Code Review](https://cloud.google.com/blog/topics/threat-intelligence/staying-ahead-of-adversarial-ai-through-agentic-source-code-review) | [防禦側的 agentic 漏洞探勘](mandiant-2026-08-agentic-vulnerability-discovery.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-07-31 | [CaptiveCrunch: Midnight Blizzard targets travelers worldwide for malware delivery and credential theft](https://www.microsoft.com/en-us/security/blog/2026/07/31/captivecrunch-midnight-blizzard-targets-travelers-worldwide-for-malware-delivery-and-credential-theft/) | [旅館 WiFi 劫持與 CaptiveCrunch](microsoft-2026-07-captivecrunch-storm-2945.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-06-08 | [AI brands as bait: How threat actors are using the AI hype in social engineering](https://www.microsoft.com/en-us/security/blog/2026/06/08/ai-brands-as-bait-how-threat-actors-are-using-the-ai-hype-in-social-engineering/) | [AI 品牌作誘餌：四條行動線](microsoft-2026-06-ai-brands-as-bait.html) |
| Google 威脅情報小組（Google GTIG） | 2026-05-12 | [GTIG AI Threat Tracker: Adversaries Leverage AI for Vulnerability Exploitation, Augmented Operations, and Initial Access](https://cloud.google.com/blog/topics/threat-intelligence/ai-vulnerability-exploitation-initial-access) | [AI 漏洞利用與初始存取](gtig-2026-05-ai-threat-tracker.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-04-06 | [Inside an AI-enabled device code phishing campaign](https://www.microsoft.com/en-us/security/blog/2026/04/06/ai-enabled-device-code-phishing-campaign-april-2026/) | [AI 賦能裝置代碼釣魚活動](microsoft-2026-04-ai-device-code-phishing.html) |
| 微軟威脅情報團隊（Microsoft Threat Intelligence） | 2026-03-06 | [AI as tradecraft: How threat actors operationalize AI](https://www.microsoft.com/en-us/security/blog/2026/03/06/ai-as-tradecraft-how-threat-actors-operationalize-ai/) | [AI 作為技術手法：力量倍增器](microsoft-2026-03-ai-as-tradecraft.html) |
| OpenAI 威脅情報團隊（OpenAI） | 2026-02-25 | [Disrupting malicious uses of AI](https://openai.com/index/disrupting-malicious-ai-uses/) | [AI 濫用處置報告 2026-02](openai-2026-02-disrupting-malicious-uses.html) |
| Anthropic（Anthropic） | 2026-02-23 | [Detecting and preventing distillation attacks](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) | [偵測與防範蒸餾攻擊](anthropic-2026-02-distillation-disclosure.html) |
| Google 威脅情報小組（Google GTIG） | 2026-02-13 | [GTIG AI Threat Tracker: Distillation, Experimentation, and (Continued) Integration of AI for Adversarial Use](https://cloud.google.com/blog/topics/threat-intelligence/distillation-experimentation-integration-ai-adversarial-use) | [蒸餾、實驗與對抗性 AI 整合](gtig-2026-02-ai-threat-tracker.html) |
| 數位發展部（moda） | 2026-01-28 | [公部門人工智慧應用參考手冊 V1.0](https://www-api.moda.gov.tw/File/Get/moda/zh-tw/WwHCroVhwWy52dw) | [台灣AI導入與資安驗收](moda-2026-01-public-sector-ai-playbook.html) |
| Anthropic 威脅情報團隊（Anthropic） | 2025-11-13 | [Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage) | [首起 AI 編排網路間諜行動](anthropic-2025-11-ai-orchestrated-espionage.html) |
| Google 威脅情報小組（Google GTIG） | 2025-11-06 | [GTIG AI Threat Tracker: Advances in Threat Actor Usage of AI Tools](https://cloud.google.com/blog/topics/threat-intelligence/threat-actor-usage-of-ai-tools) | [執行期 AI 惡意程式登場](gtig-2025-11-ai-threat-tracker.html) |
| OpenAI 威脅情報團隊（OpenAI） | 2025-10-07 | [Disrupting malicious uses of AI: October 2025](https://openai.com/global-affairs/disrupting-malicious-uses-of-ai-october-2025/) | [AI 濫用處置報告 2025-10](openai-2025-10-disrupting-malicious-uses.html) |
| Anthropic 威脅情報團隊（Anthropic） | 2025-08-27 | [Detecting and countering misuse of AI: August 2025](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025) | [AI 濫用報告 2025-08](anthropic-2025-08-threat-intel-report.html) |
| OpenAI 威脅情報團隊（OpenAI） | 2025-06-05 | [Disrupting malicious uses of AI: June 2025](https://openai.com/global-affairs/disrupting-malicious-uses-of-ai-june-2025/) | [AI 濫用處置報告 2025-06](openai-2025-06-disrupting-malicious-uses.html) |
| 英國國家網路安全中心（NCSC） | 2025-05-07 | [Impact of AI on cyber threat from now to 2027](https://www.ncsc.gov.uk/report/impact-ai-cyber-threat-now-2027) | [AI威脅政府概率評估](ncsc-2025-05-ai-cyber-threat-2027.html) |
| Anthropic 威脅情報團隊（Anthropic） | 2025-04-23 | [Detecting and countering malicious uses of Claude: March 2025](https://www.anthropic.com/news/detecting-and-countering-malicious-uses-of-claude-march-2025) | [首份 Claude 濫用報告](anthropic-2025-04-malicious-uses-report.html) |
| Google 威脅情報小組（Google GTIG） | 2025-01-30 | [Adversarial Misuse of Generative AI](https://cloud.google.com/blog/topics/threat-intelligence/adversarial-misuse-generative-ai) | [生成式 AI 的對抗性濫用](gtig-2025-01-adversarial-misuse-generative-ai.html) |
| Fang等研究團隊（Fang et al.） | 2024-04-17 | [LLM Agents can Autonomously Exploit One-day Vulnerabilities](https://arxiv.org/abs/2404.08144v2) | [已知漏洞代理實驗判讀](arxiv-2024-04-one-day-agent-benchmark.html) |
<!-- LEDGER:END -->

## 5. 維護方式

每週一由排程的研究代理掃描固定來源，找出尚未收錄的新研究，依 `_brief.md` 的規格寫成教材與中繼資料，重新建置後發布。收錄與否的判斷、以及教材內容，都由人工事後審核；發現錯誤時直接修改教材並重新發布即可。
