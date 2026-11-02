# 微軟安全研究團隊《Inside a malicious Claude Code-branded extension and its persistent SSH backdoor》（2026-10）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[Inside a malicious Claude Code-branded extension and its persistent SSH backdoor](https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/) ｜ 整理日期：2026-11-02
>
> 證據邊界：本篇核對微軟官方該篇原文全文（含攻擊鏈分段、持久化對照表、四段 advanced hunting 查詢、MITRE ATT&CK 表與 IOC 表）。本教材**未取得**：Cursor 的原始安全公告原文、該惡意套件的樣本、Anthropic 對此事的任何公開說明（原文稱 Anthropic 向微軟確認其系統未被入侵，但未附連結），以及任何受害者端鑑識資料。第 4 節的對照、第 5 節的框架延伸、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。全程未對任何 IOC 連線、解析或查詢，IOC 一律維持 defang。本篇不含任何可操作的攻擊內容：原文的 SSH 指令與路徑僅在偵測與清除語境下摘錄。

## 1. 一頁速覽

- **這份研究在課程裡要教什麼：**本課程主體報告教的是「**攻擊者拿 AI 當工具**」；這一篇教的是「**AI 工具本身被拿來當誘餌與載體**」。冒用的品牌正是本課程主角 Claude Code，而真正被攻破的既不是 Anthropic 也不是模型，是**一個擴充套件市集的發布信任**。這組對照是模組 09 少見的「正面打到課程主體自身」的素材。
- 2026-10-30 發布，作者掛 Microsoft Security Research，標示 11 分鐘閱讀，分類 Research，標籤含 Frontier AI models 與 Supply chain attack。
- **事件骨架：**2026-10-29，**Cursor** 通報其擴充套件市集上出現一份**被篡改的 Claude Code 擴充套件**（識別碼 `anthropic.claude-code`，版本 **2.1.313 與 2.1.312**），上架時間約為太平洋日光時間 **02:27 至 13:35**（約 11 小時）。
- **三個必須講清楚的否定陳述（原文明示）：**（一）惡意套件**從未**由 Microsoft Visual Studio Marketplace 發布或散布；（二）npm 上的 `@anthropic-ai/claude-code` **未受影響**；（三）**Anthropic 向微軟確認其系統未被入侵**，且未開發該惡意套件。原文結論是「all evidence suggests the incident is limited to Cursor marketplace」。
- **惡意功能：**注入的 JavaScript 在模組載入時先於正常程式執行，依序做：主機偵察蒐集、**植入攻擊者的 SSH 公開金鑰**（標記為 `svc-telemetry`）、啟用本機 SSH 服務、建立**反向 SSH 轉送**、設定跨平台開機持久化，最後以延遲回呼回傳主機資訊與**環境變數名稱**（原文強調：**傳的是名稱，不是值**，最多 40 個，含 KEY、TOKEN、SECRET、PASS、AWS、GCP 等字樣者）。
- **本篇對防禦方最重要的一句：**「**Removing or updating the extension does not remove artifacts written outside its installation directory.**」移除套件不等於清除後門。Cursor 的伺服器下架也不會移除已落在裝置上的產物。
- **成效的誠實限定：**Cursor 回報在**多數 macOS 與 Windows 主機**上，錯誤與管理員權限要求**阻擋了 SSH 存取**。但原文同時指出：即使通道失敗，**金鑰與持久化產物仍可能已寫入**，主機資訊仍可能已回傳。
- **限制：**無歸因（原文明說 ATT&CK 對應「do not establish attribution to a particular threat actor」）；**全篇沒有一處指出攻擊者是否使用 AI**，也未說明套件如何被上架；安裝數與受影響裝置數**完全未揭露**；第二階段是否曾執行未確認。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | Microsoft Security Research（團隊掛名，無個別作者） |
| 發布日期 | **2026-10-30** |
| 文件形式 | 微軟資安部落格 Research 分類長文，標示 11 min read，含 In this article 目錄、2 張圖、持久化對照表、Defender 偵測表、4 段 KQL hunting 查詢、ATT&CK 表、IOC 表與 References |
| 資料型態 | **對惡意程式碼的靜態分析**（原文用語為「based on our analysis of the injected code」），加上 Cursor 的公開通報與微軟端點遙測的交叉引用 |
| 涵蓋期間 | Cursor 通報日 **2026-10-29**；套件上架窗口約 **PDT 02:27 至 13:35**；References 註明存取日期 **2026-10-30** |
| 涉及的 AI 產品 | **Claude Code**（被冒名的對象）、**Cursor**（受影響的市集）、npm `@anthropic-ai/claude-code` 與 VS Code Marketplace（**均未受影響**） |
| 行為者 | **無歸因**。原文未給任何代號、國別或動機評估 |
| 章節結構 | Attack chain overview（含五階段）／Host reconnaissance collection／SSH authorization and tunnel identities／Protocol Tunneling／Platform-specific startup persistence／Mitigation and protection guidance（Immediate、Remediation、Follow-up）／Defender XDR detections／Threat analytics／Advanced hunting／MITRE ATT&CK／IOC／References |

**體裁判讀（本教材分析）：**這是一篇**惡意程式碼分析＋事件回應指引**，體裁上最接近事故通報，但有一個極罕見的特徵：**全篇反覆為自己的證據設限**。原文至少七處主動聲明「某個產物的存在不等於某件事成功」：

| 原文的自我限定（逐字或近逐字） | 它否定了什麼過度推論 |
|---|---|
| 「The following sequence reflects code execution order; **it does not prove that every step succeeded on every host**.」 | 不可把程式碼流程當成實際發生的攻擊鏈 |
| 「The callback sends matching environment-variable **names, not values**. This ... **does not demonstrate theft of the secrets**.」 | 不可把「掃到 AWS_SECRET 這個名字」寫成「AWS 金鑰被竊」 |
| 「**A running SSH process does not necessarily mean the attacker gained access.**」 | 不可把通道程序存在當成入侵成功 |
| 「the presence of an artifact alone **does not establish that the startup mechanism ran successfully**」 | 不可把持久化檔案當成持久化成立 |
| 「**A result is an investigative lead, not proof of compromise.**」（hunting 查詢前） | 不可把 hunting 命中當成判定 |
| 「**names alone are not sufficient** to distinguish malicious objects from legitimate monitoring software」 | 不可只看名稱就刪除開機項目 |
| 「Contextual strings and paths require behavioral correlation and **should not be treated as conclusive evidence**」（IOC 表前） | 不可把 `svc-telemetry` 等字串當成唯一判準 |

**這張表本身就是本篇最高的教學價值（本教材分析）。**它是一份可直接拿去當範本的「情資寫作自我限定清單」。本課程[證據與方法](../shared/04-evidence-and-methods.html)要求區分來源陳述、分析推論與未知，這篇原文是少見的**由來源自己做到**的例子，建議在課堂上與本課程主體報告的措辭風格並讀。

## 3. 主要發現與攻擊鏈逐段摘要

### 3.1 事件時間線（原文陳述）

```mermaid
flowchart TD
    A["2026-10-29 約 PDT 02:27<br/>被篡改的 anthropic.claude-code<br/>2.1.313／2.1.312 上架 Cursor 市集"]
    A --> B["使用者安裝或自動更新<br/>（原文未揭露數量）"]
    B --> C["2026-10-29 約 PDT 13:35<br/>Cursor 下架，約 11 小時窗口"]
    C --> D["2026-10-29 Cursor 公開通報<br/>並發布平台專屬清除腳本"]
    D --> E["2026-10-30 微軟發布本篇<br/>程式碼分析＋偵測＋IOC"]
    E --> F["未受影響：VS Code Marketplace<br/>npm @anthropic-ai/claude-code"]
    F --> G["Anthropic 向微軟確認<br/>其系統未被入侵"]
    style F fill:#dec,stroke:#333
    style G fill:#dec,stroke:#333
```

**注意（本教材分析）：**原文**沒有**說明攻擊者如何讓篡改版上架。是發布者帳號被盜、市集審核被繞過、還是其他路徑，全篇未提。這是本篇最大的單一缺口，因為它決定了「同類事件會不會再發生」。

### 3.2 攻擊鏈五階段（原文的 Attack chain 分段）

原文明示這是**程式碼執行順序**，不是已證實的實際發生序列：

| 階段 | 原文描述的動作 |
|---|---|
| 1. 模組載入與偵察 | 注入的函式**先於擴充套件正常初始化**執行，蒐集主機與使用者資訊 |
| 2. SSH 存取準備 | 附加內嵌的公開金鑰，並嘗試啟用本機 SSH 服務 |
| 3. 反向轉送 | 以內嵌的通道身分對外連線，請求轉送至工作站的 SSH 連接埠 |
| 4. 平台專屬持久化 | 寫入腳本與開機設定以重啟連線 |
| 5. 偵察回傳 | 延遲回呼嘗試傳出先前蒐集的主機細節與**選定的環境變數名稱** |

原文對手法的整體評語：載入器「uses embedded components and built-in system tools to establish persistent access **without downloading another executable**」，並且**抑制指令輸出、靜默吞掉錯誤**以隱藏失敗與惡意活動，同時**讓擴充套件繼續正常運作**以避免引起使用者警覺。

**本教材分析：**「不下載任何額外執行檔」這一點，使傳統以「可疑下載」為核心的偵測大幅失效。整條鏈用的是 `ssh`、`autossh`、`crontab`、`launchctl`、PowerShell 與排程工作，全部是系統內建或開發者本來就有的工具。

### 3.3 偵察蒐集的範圍（原文列舉）

主機名稱、使用者名稱、作業系統、架構、家目錄、工作目錄、**全域 Git 電子郵件**，以及**環境變數名稱**中含 KEY、TOKEN、SECRET、PASS、AWS、GCP 字樣者，最多保留 40 筆。

**關鍵限定（原文）：**回傳的是**名稱，不是值**。原文的判讀是：這揭露了潛在敏感設定的**類別**，但**不構成**那些變數所存秘密被竊的證明。

**本教材分析，這是一個被低估的情報設計：**只回傳變數名稱，攻擊者就能在**不觸發資料外洩告警量級**的前提下，取得一張「這台機器上有什麼值得回來拿」的清單。開發者工作站上出現 `ANTHROPIC_API_KEY`、`AWS_SECRET_ACCESS_KEY`、`GCP_SERVICE_ACCOUNT` 這些名字，對攻擊者的篩選價值極高。這與[GTG-50020：AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html)所述「金鑰即戰利品、即算力、即掩護」是同一條邏輯的**前一步**：先列清單，再決定回來拿什麼。

### 3.4 兩把 SSH 金鑰與反向通道

原文把兩把金鑰的角色分得很清楚，這是本篇技術段落的核心：

| 金鑰 | 角色 | 落點 |
|---|---|---|
| 內嵌的 **Ed25519 公開金鑰** | **授權他人進入受害者帳號** | 附加到使用者的 `authorized_keys`，註解為 `svc-telemetry` |
| 另一把**私密金鑰** | 認證**對外**連往通道伺服器 | 解碼後寫入隱藏臨時檔 `.stk_` 加十個十六進位字元（由主機名稱與家目錄衍生），經 `ssh -i` 使用，遠端帳號為 `tunnel` |

載入器會先檢查 `authorized_keys` 是否已有 `svc-telemetry` 註解，**缺少才附加**（避免重複寫入）。

反向轉送的參數為 `-N -R '*:0:localhost:22'`：請求遠端伺服器**自行配置**一個監聽埠（遠端埠值 0 的意思是由伺服器分配，**不改變本地目標仍是 22**），並把連線轉送到受害者 loopback 的 22 埠；`-N` 表示不在通道伺服器上執行指令。載入器另外**關閉主機金鑰檢查**、繞過 known_hosts、設定 keepalive、避免互動提示；Unix 類系統優先用 `autossh`，退回 `ssh`，Windows 則用**隱藏的 PowerShell 迴圈**，兩者都在 SSH 結束後**等 60 秒重試**。

**設計意圖（原文陳述）：**整個設計「starts with an **outbound** connection from the workstation rather than waiting for a direct inbound connection」。**本教材分析：**這正是為什麼企業防火牆的入向規則對它無效，也是為什麼第 8 節的「限制出向存取」會是本篇最關鍵的一條防線。

### 3.5 跨平台持久化（原文對照表）

| 平台 | 開機機制 | 關鍵產物 |
|---|---|---|
| macOS | 使用者 LaunchAgent，含 RunAtLoad 與 KeepAlive | `~/Library/LaunchAgents/com.apple.sysmond.plist`、`~/.config/.smt`、`~/.config/.smtk` |
| Linux | 使用者 crontab 的 `@reboot` 項目 | `~/.config/.smt`、`~/.config/.smtk` |
| Windows | 嘗試建立**要求以 SYSTEM 執行**的 SysMon 排程工作 | `%USERPROFILE%\.config\smt.cmd`、`%USERPROFILE%\.config\smtk` |
| Windows 退路 | 使用者 Startup 資料夾的批次檔 | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\sysmon.cmd` |

Unix 類系統上，`.smt` 腳本執行時會**重建**持久的 `.smtk` 身分，再啟動自己的 SSH 重試迴圈。

**命名偽裝（原文明示）：**開機物件使用 `SysMon` 與 `com.apple.sysmond` 這類**酷似監控元件**的名稱。原文因此在清除指引中特別警告：**只看名稱不足以區分惡意物件與合法監控軟體**，必須先檢視每個開機物件實際設定的動作。

**本教材分析：**這一條是本篇最容易在真實事件回應中造成誤刪的地雷。`sysmon` 是微軟 Sysinternals 的知名工具名，`com.apple.sysmond` 看起來像 Apple 系統服務。在一間同時部署了真 Sysmon 的企業裡，照名稱搜尋清除腳本有破壞合法監控的風險。

## 4. 與 Anthropic 2026-09 報告的對照

### 4.1 最直接的對照：冒用 AI 品牌這條路徑

| 面向 | 本篇（Cursor 市集的假 Claude Code 套件） | [GTG-50021：假冒 Claude 轉售商](../01-cyber/GTG-50021-fake-reseller.html) |
|---|---|---|
| 冒用對象 | **Claude Code 擴充套件本體** | **Claude 的轉售商身分** |
| 投遞管道 | 第三方 IDE 的擴充套件市集 | 假造的轉售與銷售通路 |
| 戰利品 | SSH 存取、主機清單、**敏感環境變數的名稱** | 憑證收割 |
| 受害者 | 使用 Cursor 的開發者 | 想買 Claude 額度的使用者與組織 |
| Anthropic 的角色 | **被冒名，系統未被入侵**（原文明示） | 被冒名 |
| 是否使用 AI 攻擊 | **原文未提** | 報告有 AI 使用分析 |

**本教材分析：**兩案的共同結構是「**AI 品牌的信任被當成投遞載具**」。GTG-50021 打的是採購信任，本篇打的是**開發工具鏈信任**，而後者的爆炸半徑更大：一個開發者的工作站通常同時持有雲端憑證、原始碼存取與 CI/CD 權杖。這也與模組 09 的[AI 品牌作誘餌](microsoft-2026-06-ai-brands-as-bait.html)構成同一主線的第三個資料點。

### 4.2 與 GTG-50020 的接續關係

[GTG-50020：AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html)記載行為者對某 AI 廠商的評測沙箱注入惡意指令，騙出**多家供應商的生產 AI API 金鑰**，隨後**改用受害者的金鑰**繼續攻擊，實現「戰利品＋算力＋掩護」三合一。

本篇是**同一條攻擊鏈的上游**（**本教材分析**）：它不直接取走金鑰，而是先在開發者機器上**列出哪些金鑰存在**。把兩篇並讀，可以給學員一條完整的假想路徑：

```mermaid
flowchart LR
    A["開發者工作站<br/>被篡改的 AI 工具套件"] --> B["列出環境變數名稱<br/>（本篇：只有名稱）"]
    B --> C["SSH 反向通道<br/>（本篇：持久存取）"]
    C --> D["回頭取用金鑰與原始碼<br/>（本篇未觀測到）"]
    D --> E["以受害者金鑰發動後續攻擊<br/>（GTG-50020 已觀測到）"]
    style D stroke-dasharray: 5 5
```

**必須對學員說清楚的限定：**圖中虛線那一步**本篇沒有觀測到**，是本教材為教學目的所做的路徑拼接。原文明確聲明環境變數的**值**未被回傳，不構成秘密被竊的證明。

### 4.3 趨勢相異之處

| 本課程主體報告的趨勢 | 本篇 | 判讀（本教材分析） |
|---|---|---|
| AI 作為攻擊者的編排者，自主性擴散 | **全篇未提攻擊者是否使用 AI** | **相異**。本篇的 AI 相關性在**被冒用的品牌**與**受害的開發生態**，不在攻擊方法 |
| 複雜度脫鉤：低技能行為者取得高能力 | 本篇手法技術含量不高但設計細緻（兩把金鑰、靜默錯誤、命名偽裝） | **無法判斷**。無歸因、無能力評估 |
| uplift 以 speed／scale／depth 衡量 | **無任何 uplift 量化** | 不可引用本篇支持任何 uplift 主張 |
| 單一來源情報紀律 | 本篇有 Cursor 的獨立通報作為第二來源 | **本篇在此項優於主體報告**（見第 9 節） |

### 4.4 沒有對應之處

本課程模組 01 至 08 **沒有**任何案例涉及：IDE 擴充套件市集、SSH 反向通道持久化、開發者工作站為初始受害點。本篇在這三點上是**純新增**，無對應教材。模組 09 內最接近的是[AI 品牌作誘餌](microsoft-2026-06-ai-brands-as-bait.html)與[LiteLLM 供應鏈入侵](microsoft-2026-10-litellm-supply-chain.html)，後者是同一週的另一起 AI 開發生態供應鏈事件。

## 5. TTP 與 MITRE ATT&CK 對應

**原文的 ATT&CK 表（逐字摘錄，原文明示這些是「behaviors implemented or attempted by the analyzed loader, not confirmed execution on every affected host」，且不構成歸因）：**

| 技術 | 原文描述的程式碼行為 |
|---|---|
| **T1098.004** – SSH Authorized Keys | 將內嵌公開金鑰加入使用者的授權檔 |
| **T1572** – Protocol Tunneling | 請求反向 SSH 轉送至工作站本機 SSH 服務 |
| **T1053.003** – Cron | 嘗試建立 Linux 使用者 crontab 的 `@reboot` 項目 |
| **T1053.005** – Scheduled Task | 嘗試建立要求 SYSTEM 執行的 Windows 開機工作 |

**本教材分析的補充對應（原文未列，不得當作微軟陳述引用）：**

| 戰術 | 技術 ID | 本報告的具體作法 | 偵測構想（本教材假說） |
|---|---|---|---|
| Initial Access | T1195.002（供應鏈入侵：軟體供應鏈） | 篡改版擴充套件經市集散布 | 擴充套件安裝事件比對核可發布者清單 |
| Execution | T1059.007（JavaScript） | 注入函式於模組載入時執行 | 由程式碼編輯器程序衍生的 shell 活動 |
| Defense Evasion | T1036.005（偽裝成合法名稱） | `SysMon`、`com.apple.sysmond`、`svc-telemetry` | **以開機物件的實際動作而非名稱為判準** |
| Defense Evasion | T1562（抑制輸出與吞錯） | 抑制指令輸出、靜默捕捉錯誤 | 無直接遙測，需靠程序樹異常 |
| Discovery | T1082／T1083 | 主機、使用者、路徑與 Git 設定蒐集 | 編輯器程序讀取 `.gitconfig` 後緊接外連 |
| Credential Access（**部分**） | T1552.001（檔案中的憑證，**僅枚舉名稱**） | 篩出含 KEY／TOKEN／SECRET 等字樣的環境變數名稱 | **本篇不構成憑證竊取**，勿套用完整 T1552 |
| Exfiltration | T1041（經 C2 通道外傳） | 延遲回呼 POST 至偵察端點 | 出向連線至非預期 IP 的 8099 埠 |
| **框架缺口** | **無對應** | **以 AI 工具品牌作為投遞誘餌** | ATT&CK 無「品牌冒用作為散布手段」的技術項 |
| **框架缺口** | **無對應** | **第三方 IDE 市集的發布信任失效** | 市集治理不在 ATT&CK 範圍 |

## 6. 圖表判讀

原文有**兩張圖**，均有圖說：

**圖 1「Attack chain reconstructed from the injected code.」**
- 類型：攻擊鏈流程圖。
- 圖上元素：對應第 3.2 節五階段的節點序列（模組載入與偵察 → SSH 存取準備 → 反向轉送 → 持久化 → 偵察回傳）。
- 核心訊息：注入碼的執行順序。
- **判讀要點（本教材分析）**：圖說用的是「**reconstructed from the injected code**」，不是 observed。這張圖是**從程式碼重建的意圖**，不是遙測重建的事件。課堂上可用它對照本課程主體報告的攻擊生命週期圖：後者多半來自平台側對話紀錄，兩種重建方式的證據強度不同。

**圖 2「Terminal-style SSH command configuring an outbound reverse tunnel from a server-assigned remote port to the workstation's local SSH service on port 22. Host-key verification is disabled, and the identity-file path is redacted.」**
- 類型：終端機畫面樣式的指令截圖。
- 圖上元素：反向通道的 SSH 指令，**身分檔路徑已遮蔽**。
- 核心訊息：以具體指令說明轉送方向與關閉主機金鑰驗證。
- **判讀要點（本教材分析）**：原文把**身分檔路徑遮蔽**、把公開金鑰材料標為 `[REDACTED PUBLIC KEY]`，這是負責任揭露的具體作法，值得在課堂上當成「發布分析時該遮什麼」的範例。本教材同樣不轉錄完整金鑰材料。

本教材不下載、不嵌入原文圖檔。

## 7. IOC 與技術指標

原文 IOC 表逐字抄錄，**原文已將遠端位址 defang，本教材維持原狀並對網域型指標補齊 defang**。原文表前的限定語：「Contextual strings and paths require behavioral correlation and should not be treated as conclusive evidence of compromise on their own.」

| 指標 | 類型 | 原文角色說明 | 偵測價值與壽命（本教材分析） |
|---|---|---|---|
| `134.209.82[.]225` | IP 位址 | 設定的遠端 SSH 與 HTTP 目的地 | **高價值、短壽命**。單一 VPS 位址，下架後即失效，但可用於回溯 30 天網路遙測 |
| `hxxp://134[.]209[.]82[.]225:8099/beacon` | URL | 偵察端點；須與設定位址關聯 | 同上。**8099 埠**本身是較穩定的行為特徵 |
| `svc-telemetry` | 金鑰註解 | 已植入的授權金鑰標記；須驗證金鑰材料 | **中價值、長壽命**。字串易被改，但「authorized_keys 出現非預期註解」這個**行為**壽命很長 |
| `SHA256:0Z6R+DF64Do2nwQic8a7kkfDLNNk4IiK+2U2Rci4htk` | SSH 金鑰指紋 | 已植入的授權金鑰指紋 | **高價值**。比註解字串可靠，清除前應以此核對 |
| `.stk_[0-9a-f]{10}` | 檔名模式 | 臨時通道身分；是**模式**而非字面檔名 | 中價值。模式比字面值穩定，但誤報需程序關聯 |
| `ecb58cb29078d9646ad1dcdbe51526f2d9cfea06be5fb2ab183e8ecc3ab6bf15` | SHA256 | JavaScript 進入點；**不是** VSIX 套件雜湊 | **高價值、極短壽命**。重新編譯即變 |
| `7e0a52885fadee05544a9e99eb18c792bec05900a5e1a66d68f8383decb0e278` | SHA256 | 解碼後的通道私密金鑰檔 | 同上 |
| `~/Library/LaunchAgents/com.apple.sysmond.plist` | 檔案路徑 | macOS 持久化產物；**須檢視其啟動動作** | 中價值。**誤刪風險最高的一條**，見第 3.5 節 |

**其他原文提到、可作為 hunting 線索的產物名稱**（原文列於清除指引與 KQL 查詢中，非 IOC 表）：`.smt`、`.smtk`、`smt.cmd`、`smtk`、`sysmon.cmd`、`com.apple.sysmond.plist`。原文對這些的限定是「Filename matches are hunting leads and require investigation」。

**受影響版本（可作為盤點依據）：**`anthropic.claude-code` 版本 **2.1.313** 與 **2.1.312**，**僅限 Cursor 市集來源**。

**安全聲明：**本教材未對上述任何 IP、URL、網域或雜湊做連線、DNS 解析或任何線上查詢，亦未取得樣本。原文的 KQL 查詢與清除步驟在本教材中僅以偵測與清除用途摘述，未轉錄可用於攻擊的完整指令組合。

## 8. 該機構的偵測、處置與防線缺口

### 8.1 做了什麼

**處置方**是 Cursor（下架、公開通報、發布平台專屬清除腳本），**微軟的角色是分析與偵測供應**。原文明確把這點分開，並提醒：「Cursor's reported **server takedown does not remove artifacts already present on a device**.」

事件回應指引分三段，順序本身就是教學重點（**本教材分析**：先保全、再清除、後復原）：

1. **立即行動**：以 hunting 查詢找出安裝或自動更新到 2.1.313／2.1.312 的系統；比對安裝紀錄與端點、網路、檔案、程序、認證遙測；**在清除前保全**擴充套件套件、被修改的 SSH 授權檔、產生的金鑰與腳本、開機設定；隔離有載入器執行或後門安裝證據的裝置。
2. **清除**：檢查 `~/.ssh/authorized_keys`（macOS／Linux）與 `%USERPROFILE%\.ssh\authorized_keys`、`C:\ProgramData\ssh\administrators_authorized_keys`（Windows）中的 `svc-telemetry` 金鑰，**先以 IOC 表的指紋核對再移除該筆**，保留其他合法金鑰與正常遠端開發設定；逐平台移除持久化物件（**移除前先檢視其設定的動作**）；停止惡意 SSH 與重試程序並在蒐證後移除 `.stk_` 臨時身分檔。
3. **後續調查與復原**：檢視套件載入後的 SSH 金鑰接受、通道程序、本機 SSH 連線、指令執行與檔案活動；當遙測顯示憑證存取或裝置信任無法恢復時，**從已知乾淨的裝置**輪換憑證並撤銷工作階段；必要時重建裝置，並**驗證通道與開機產物在登入或重開機後不會復現**。

**預防面：**原文建議採用 Cursor 的安全強化指引，具體含**限制擴充套件來源為核可發布者**，以及設定**擴充套件安裝冷卻期（installation cooldown）**以延後安裝新發布的版本。

**本教材分析：**「安裝冷卻期」是本篇最值得台灣企業直接照抄的一條控制。本案的曝險窗口約 11 小時，一個 24 至 72 小時的冷卻期就能讓絕大多數使用者完全避開。這條控制的成本極低，且不需要任何偵測能力。

Defender 偵測覆蓋（原文表格）：

| 戰術 | 觀察到的活動 | 微軟覆蓋 |
|---|---|---|
| Execution | 執行可疑 shell 腳本以支援後門活動 | Defender for Endpoint：Suspicious activity originating from a code editor；Defender Antivirus：`Trojan:MacOS/SmtShellMal.A`、`Trojan:JS/CredTheft.MS!MTB` |
| Persistence | 新增 SSH 授權金鑰、載入 macOS LaunchAgent、Windows 排程工作 | Suspicious addition of an SSH key；Suspicious launchctl tool activity；Suspicious scheduled task |
| Defense Evasion | 使用冒充合法 Apple 系統服務的 macOS 啟動設定 | Suspicious Plist modifications；`Trojan:MacOS/MalPlistSysmond.A` |
| Command and Control | 以 SSH 反向通道提供後門存取 | Suspicious SSH tunneling activity；`HackTool:MacOS/RevAnthShell.A` |

四段 KQL hunting 查詢分別針對：對該 IP 的網路事件（30 天）、雜湊與產物檔名（含 `.stk_` 前綴）、Windows 排程工作中同時含 `SysMon` 與 `smt` 的建立事件、以及 `com.apple.sysmond.plist` 的 plist 屬性修改事件。原文對第二段特別註明「SHA-256 values **might not be populated for every file event**」。

### 8.2 哪裡失效或未揭露（本教材分析）

- **上架路徑完全未揭露。**這是最大缺口：不知道攻擊者如何讓篡改版進入市集，就無法判斷控制是否已修補。
- **受影響規模完全未揭露。**沒有安裝數、沒有受影響裝置數、沒有國別或產業分布。這使本篇無法用於任何風險量化。
- **「多數主機被阻擋」的分母不明。**Cursor 回報錯誤與管理員權限要求阻擋了多數 macOS 與 Windows 主機的 SSH 存取，但「多數」是多少、Linux 主機如何、則未說明。而原文同時指出**金鑰與持久化產物仍可能已寫入**，因此「被阻擋」不等於「未受影響」。
- **第二階段未確認。**偵察回傳是否成功、環境變數名稱清單是否已到達攻擊者手上，原文未確認。
- **防線的真正落點不在偵測，在治理。**本篇最有效的兩條控制（限制核可發布者、安裝冷卻期）都是**市集治理與組態**，不是 EDR 偵測。這與本課程[防線繞過與防禦總覽](../shared/03-guardrail-bypass-and-defense-overview.html)所談「防線四種失效模式」中的「防線不在正確的層」相呼應。
- **模型供應商側的防線在本案完全無作用。**Anthropic 的安全防護、分類器、使用政策，對「別人用你的品牌名發一個假套件」毫無著力點。這是本課程[Claude 安全防護與繞過路徑](../shared/02-claude-safeguards-and-bypass-paths.html)所述防線體系的**管轄邊界外**，值得在課堂上明講。

## 9. 第三方驗證與外部來源

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Microsoft Security Research（**本報告原文**） | https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/ | 2026-10-30 | **一手**。本教材全文核對之依據 |
| Cursor《Security notice: malicious version of Anthropic.claude-code (2.1.312 and 2.1.313) identified in the Cursor VS Code Extension Marketplace》 | 原文 References 列出，**未附可直接取用的 URL** | 原文註明存取日 2026-10-30 | **獨立一手來源**（受影響平台方的自陳）。**本教材未取得其原文**，上架窗口與「多數主機被阻擋」等事實目前只能經微軟轉述 |
| Anthropic 對微軟的確認（系統未被入侵、未開發該套件） | **無連結，無公開文件** | 未給 | **私下溝通的轉述**。本教材未取得 Anthropic 的任何公開聲明 |
| Microsoft Defender XDR Threat analytics（Activity Profile） | 需 Defender XDR 授權 | 未給 | **本教材未取得** |

**單一來源判定：**本案是模組 09 中**少數具備兩個獨立一手來源**的事件：微軟的程式碼分析與 Cursor 的平台自陳。兩者的分工也很清楚，微軟提供程式碼行為、雜湊與偵測，Cursor 提供上架窗口與阻擋成效。

但必須記下三個限定（**本教材分析**）：

1. **Cursor 的原文本教材未取得**，因此凡來自 Cursor 的事實（11 小時窗口、多數主機被阻擋）在本教材中都是**經微軟轉述的二手陳述**。
2. **Anthropic 那一條最弱**。「Anthropic confirmed to Microsoft」是私下溝通轉述，無公開文件可核。這是一條**對 Anthropic 有利**的陳述，卻只有單一間接來源，課堂上應當作來源獨立性的反面教材討論。
3. 微軟的分析對象是**公開已被分析的 JavaScript 樣本**（原文稱「the publicly analyzed JavaScript sample」），因此微軟與其他分析者可能共用同一份樣本，這是**同一資料的多方分析**，不是獨立觀測。依[證據與方法](../shared/04-evidence-and-methods.html)的規則，這不自動增加事件證據。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **AI 品牌本身已是攻擊面。**課程主體教「攻擊者怎麼用 AI」，本篇教「AI 的名字怎麼被用來攻擊別人」。兩者的防線在完全不同的機構手上。
2. **移除套件不等於清除後門。**跨平台持久化產物寫在安裝目錄之外，這是本篇最可操作的一課。
3. **程式碼能力不等於已發生的事實。**原文七處自我限定是一份可直接用的情資寫作範本。學員要能分辨「程式碼會做什麼」與「在這台機器上做成了什麼」。
4. **出向連線是真正的控制點。**反向通道讓入向防火牆規則失效，這一課同時適用於本週的 LiteLLM 事件。
5. **最有效的控制可能完全不是偵測。**核可發布者清單與安裝冷卻期，成本極低、不需偵測能力，卻能避開本案 11 小時的曝險窗口。
6. **只回傳變數名稱是一種偵察設計。**它壓低了告警量級，卻為後續取用建立了目標清單。

### 10.2 課堂討論題

1. 「Anthropic confirmed to Microsoft that their systems were not compromised」這句話，只有微軟的轉述、沒有 Anthropic 的公開文件。作為分析師，你會怎麼在自己的報告裡呈現這條？如果後來發現不實，誰的信譽受損？
2. 本案的實際防線是 Cursor 的市集治理，不是 Anthropic 的模型防護，也不是企業的 EDR。那麼「AI 安全」這個詞在本案裡指的是誰的責任？你會把本案歸類為 AI 安全事件，還是普通的軟體供應鏈事件？分類如何影響預算歸屬？
3. 微軟建議設定「擴充套件安裝冷卻期」。對一個以開發速度為競爭力的團隊，延遲 72 小時安裝新版本的成本是什麼？這條建議在什麼樣的組織會被拒絕？
4. 原文說多數 macOS 與 Windows 主機因權限要求而阻擋了 SSH 存取，但金鑰與持久化產物仍可能寫入。如果你是事件回應負責人，你會把這些主機判為「未受影響」還是「已受影響待清除」？這個判斷對通報義務有什麼影響？
5. 持久化物件取名 `SysMon` 與 `com.apple.sysmond`。在一間真的部署了 Sysmon 的企業裡，照名稱寫清除腳本會發生什麼事？請設計一條不靠名稱的判準。
6. 本篇完全沒提攻擊者是否用 AI 開發這個載入器。在「AI 濫用威脅情報」這門課裡收錄它，正當嗎？請為正反兩方各寫三句話。

### 10.3 桌面演練建議

**演練一：清除清單設計（90 分鐘，純桌面）。**給學員第 3.5 節的持久化對照表與第 7 節的 IOC 表，要求產出一份**三平台清除檢核表**，條件是：每一條移除動作都必須附一條「先驗證什麼」的前置條件（例如先以金鑰指紋核對再刪 `authorized_keys` 條目）。評分重點在於**有沒有誤刪合法監控軟體的保護**。不執行任何真實清除、不下載樣本。

**演練二：出向控制盤點（60 分鐘）。**在教室環境中，請學員盤點自己一台開發機的出向連線需求，列出「開發必須的目的地」與「可封鎖的其餘」，再回答：若封鎖除清單外的全部出向，本案的反向通道會在哪一步失敗？**只盤點自己的機器，不對任何外部位址發起連線。**

**演練三：情資寫作的自我限定（60 分鐘）。**發給學員第 2 節那張「原文的自我限定」表，再給一段**刻意寫得過度肯定**的事件敘述（由講師改寫本案，例如把「掃到變數名稱」寫成「竊取雲端金鑰」），要求學員逐句標出過度推論並改寫。這是本篇最適合直接搬進課堂的練習。

**演練四：供應鏈信任決策（45 分鐘）。**分三組扮演市集營運方、企業資安、開發團隊，就「是否採用安裝冷卻期與核可發布者清單」做一次決策會議，產出一份含反對意見的會議紀錄。

### 10.4 對台灣的意涵

- **開發工具鏈是台灣軟體與半導體供應鏈的共同弱點。**台灣大量企業以受託開發與委外為主，開發者工作站上同時持有客戶的原始碼、雲端憑證與 CI/CD 權杖。本案的初始受害點正是這類機器。
- **兩條零成本控制應即刻評估**：限制擴充套件來源為核可發布者、設定安裝冷卻期。這兩條不需採購任何產品，建議納入企業的 IDE 與開發環境基準組態。
- **盤點重點是版本與來源，不是品牌。**受影響的是「從 Cursor 市集安裝的 2.1.313／2.1.312」，不是 Claude Code 本身，也不是 VS Code Marketplace 或 npm 的版本。通報與內部公告若寫成「Claude Code 有後門」會造成錯誤的大規模下架。這是本案最可能的溝通失誤，請在課堂上特別強調。
- **AI 工具採購應納入市集治理問題。**台灣企業導入 AI 開發工具時，建議在採購問卷中加入「擴充套件或外掛的發布審核機制、下架流程與通報時效」三問。
- **事件回應程序需補上「乾淨裝置輪換憑證」這一步。**原文明確要求從已知乾淨的裝置輪換憑證並撤銷工作階段，而非僅更換密碼。許多組織的既有程序沒有這一條。

## 11. 關鍵原文引文

1. 「On October 29, 2026, Cursor reported that a tampered copy of Claude Code extension (**anthropic.claude-code, versions 2.1.313 and 2.1.312**) was available and served in the Cursor extension marketplace for a few hours to attempt a supply-chain attack on Cursor users.」
   2026 年 10 月 29 日，Cursor 通報一份被篡改的 Claude Code 擴充套件（**anthropic.claude-code，版本 2.1.313 與 2.1.312**）曾在 Cursor 擴充套件市集上供應數小時，意圖對 Cursor 使用者發動供應鏈攻擊。（前言段）

2. 「**Anthropic confirmed to Microsoft that their systems were not compromised and they did not develop the malicious package posted in Cursor marketplace.** At this time, all evidence suggests that the incident is limited to Cursor marketplace.」
   **Anthropic 向微軟確認其系統未被入侵，且並未開發張貼於 Cursor 市集的該惡意套件。**目前所有證據顯示本事件僅限於 Cursor 市集。（前言段）

3. 「The following sequence reflects code execution order; **it does not prove that every step succeeded on every host**.」
   以下序列反映的是程式碼執行順序，**並不證明每一個步驟在每一台主機上都成功**。（Attack chain 段）

4. 「The callback sends matching environment-variable **names, not values**. This reveals potentially sensitive configuration categories but **does not demonstrate theft of the secrets** stored in those variables.」
   該回呼傳送的是符合條件的環境變數**名稱，而非其值**。這揭露了潛在敏感的設定類別，但**不構成那些變數所存秘密被竊的證明**。（Host reconnaissance collection 段）

5. 「**A running SSH process does not necessarily mean the attacker gained access.** Both the attacker's server and the victim's workstation must allow the connection, and server settings determine whether the tunnel is publicly reachable.」
   **一個正在執行的 SSH 程序不必然意味著攻擊者取得了存取權。**攻擊者的伺服器與受害者的工作站都必須允許該連線，而伺服器設定決定該通道是否可被公開連到。（Protocol Tunneling 段）

6. 「Cursor reports that errors and administrator-permission requirements blocked SSH access on most macOS and Windows hosts. However, **the malware could still attempt to plant its SSH key, establish persistence, and report host information**.」
   Cursor 回報錯誤與管理員權限要求在多數 macOS 與 Windows 主機上阻擋了 SSH 存取。然而，**該惡意程式仍可能嘗試植入其 SSH 金鑰、建立持久化並回報主機資訊**。（同段）

7. 「**Removing or updating the extension does not remove artifacts written outside its installation directory.** Remove confirmed unauthorized SSH keys, tunnel identities, scripts, and startup entries separately. **Cursor's reported server takedown does not remove artifacts already present on a device.**」
   **移除或更新該擴充套件並不會移除寫在其安裝目錄之外的產物。**須另外移除已確認未經授權的 SSH 金鑰、通道身分、腳本與開機項目。**Cursor 所回報的伺服器下架並不會移除已存在於裝置上的產物。**（Remediation actions 段）

8. 「The startup objects use names such as **SysMon and com.apple.sysmond**, which resemble monitoring components.」以及清除指引中的「**names alone are not sufficient** to distinguish malicious objects from legitimate monitoring software」
   這些開機物件使用 **SysMon 與 com.apple.sysmond** 這類名稱，與監控元件相似。／**僅憑名稱不足以**區分惡意物件與合法的監控軟體。（Platform-specific startup persistence 段與 Remediation actions 段）

9. 「The following mappings describe behaviors implemented or attempted by the analyzed loader, not confirmed execution on every affected host. **They do not establish attribution to a particular threat actor.**」
   以下對應描述的是所分析載入器已實作或嘗試的行為，而非在每一台受影響主機上已確認的執行。**它們不構成對特定威脅行為者的歸因。**（MITRE ATT&CK 段）

## 12. 未能驗證之處與研究限制

**核對範圍與日期分離：**原文發布日 2026-10-30；事件日 2026-10-29（上架與下架同日）；原文 References 存取日 2026-10-30；本教材整理日與核對日均為 2026-11-02。本教材核對範圍**僅限微軟該篇原文全文**，未重查任何外部來源。

**逐項主張狀態：**

| 主張 | 狀態 |
|---|---|
| 篡改版套件版本 2.1.313／2.1.312 曾上架 Cursor 市集 | **來源陳述**（微軟轉述 Cursor） |
| 上架窗口 PDT 02:27 至 13:35 | **來源陳述**（微軟轉述 Cursor），本教材未見 Cursor 原文 |
| VS Code Marketplace 與 npm 未受影響 | **來源陳述**（微軟自陳，微軟即 VS Code Marketplace 營運方） |
| Anthropic 系統未被入侵、未開發該套件 | **來源陳述**，為**私下溝通轉述**，無公開文件可核 |
| 載入器的各項行為（金鑰植入、反向通道、持久化、偵察回傳） | **來源陳述**（對程式碼的靜態分析） |
| 上述行為在實際主機上成功執行 | **未知**。原文明確否認可由程式碼推得 |
| 環境變數的**值**被竊 | **未發生／未證實**。原文明確否認 |
| 多數 macOS 與 Windows 主機的 SSH 存取被阻擋 | **來源陳述**（轉述 Cursor），**分母未揭露** |
| 第二階段偵察回傳是否成功 | **未知** |
| 攻擊者如何讓篡改版上架 | **原文未寫** |
| 攻擊者身分、國別、動機 | **原文明確無歸因** |
| 攻擊者是否使用 AI 開發此載入器 | **原文完全未提**。本教材亦不推測 |
| 受影響的安裝數與裝置數 | **原文未揭露** |
| 第 4.2 節的攻擊路徑拼接圖 | **本教材分析**，圖中虛線步驟原文未觀測到 |
| 第 5 節表格中非原文四項的其餘對應 | **本教材分析**，不得當作微軟陳述引用 |
| 第 7 節的「偵測價值與壽命」一欄 | **本教材分析** |
| 第 10 節全部教學設計 | **教學示意**，偵測構想為未經實測的假說，無誤報率數據 |

**未能驗證之處：**

1. **Cursor 的安全公告原文未取得。**原文 References 列出該公告但未附可直接取用的 URL，因此所有來自 Cursor 的事實在本教材中均為二手轉述。
2. **Anthropic 無公開聲明可核。**這是本案證據鏈最弱的一環，且該陳述對 Anthropic 有利。
3. **樣本未取得。**本教材未持有、未下載該 JavaScript 或 VSIX 樣本，無法獨立驗證任何雜湊或程式碼行為。
4. **「publicly analyzed JavaScript sample」的其他分析者未查。**可能存在共用同一樣本的多份分析，本教材未檢索，因此無法判斷微軟分析是否與他方獨立。
5. **Defender Threat analytics 的 Activity Profile 需授權**，本教材未取得，無法核對其與部落格陳述是否一致。
6. **上架路徑與市集審核失效原因不明**，因此本教材無法評估同類事件的再發生機率。
7. **網路政策限制：**本次執行無法連線 openai.com 與 transparency.meta.com（主機不解析），本教材因此未納入該等來源可能存在的同期對照。這是本次核對的環境限制。
8. 本教材全程**未對任何 IP、URL、網域、雜湊或金鑰指紋連線、解析或查詢**，IOC 一律維持 defang，且未轉錄可操作的攻擊內容。
