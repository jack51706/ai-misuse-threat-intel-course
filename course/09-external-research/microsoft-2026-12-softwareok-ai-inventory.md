# 微軟安全研究團隊《Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor》（2026-12）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/) ｜ 整理日期：2026-12-07
>
> 證據邊界：本篇核對微軟官方該篇原文（含供應鏈投遞敘述、DeviceSync Python RAT 的指令處理器清單、原生後門與 plugin 架構、三張圖的圖說、完整 IOC 表、Defender 防毒與端點偵測名稱、五段獵捕查詢的邏輯、緩解與復原指引、MITRE ATT&CK 技術清單）。本教材**未取得**：SoftwareOK 官方的任何聲明或事件說明、任何樣本檔案、受害者身分與數量、上游被入侵的確切機制、行為者歸因資料，以及任何第三方鑑識報告。本教材**不取得也不轉錄**可操作的攻擊內容：原文的獵捕查詢屬防禦用途，本教材只描述其偵測邏輯與前提；RAT 與後門的能力只以清單方式記述其**偵測面意義**，不描述任何實作或重現方式。IOC 一律保留原文的 defang 格式抄錄，全程未對任何指標連線、解析或查詢。
>
> **收錄理由的誠實說明：**本篇**不是一份 AI 濫用報告**。它是一份供應鏈投毒的惡意程式分析，AI 只出現在一個環節：入侵後的一次 PowerShell 作業**清點受害主機上的 AI 與機器學習套件**。原文對此的定性極為保守（「it does not establish collection of models or training data」）。本模組收錄它的理由是：這是目前所見**最乾淨的一個「AI 資產成為入侵後偵察目標」樣本**，可與本課程[GTG-50020 攻擊 AI 產業](../01-cyber/GTG-50020-ai-supply-chain.html)、[模型閘道供應鏈入侵](microsoft-2026-10-litellm-supply-chain.html)、[盜用雲端模型存取與轉售](gtig-2026-11-llmjacking.html)三篇構成一條完整的「AI 基礎設施作為攻擊標的」主線。第 1 節與第 12 節都標示了這個收錄邊界。

## 1. 一頁速覽

- **學習目標：**本篇在課程裡的位置與其他 09 模組教材不同。它不教「AI 被拿來攻擊」，而教**「AI 資產被當成戰利品清點」**，以及一個更難的技能：**如何在證據薄弱時不過度解讀 AI 相關性**。
- 2026-12-02 發布，Research 分類，標籤 Malware，掛名作者 **Parth Jomadkar、Sagar Patil、Ivan Macalintal、Asutosha Panigrahi** 與 Microsoft Security Research。原文標示調查狀態「**As of November 9, 2026**」。
- **攻擊面：**德國小型工具軟體商 **SoftwareOK** 的兩款常用工具 **Q-Dir**（檔案管理器）與 **DesktopOK**（桌面圖示版面工具）的安裝程式與更新程式被動過手腳，而且是**經由官方下載與更新通道、套件管理器、以及軟體派送系統**散布。
- **唯一的 AI 環節，也是本篇在本課程的核心：**受害主機被植入 RAT 後，一次 PowerShell 作業搜尋 Python 的 `site-packages` 目錄，比對的關鍵詞是 **ollama、vllm**（模型執行環境）、**langchain、llama_index**（應用框架）、**mlflow**（ML 工作流）。原文對此的措辭是「A subsequent PowerShell task searched Python's site-packages directories for AI and machine-learning tools.」
- **微軟的保留要逐字記下：**「**The command inventoried installed software; it does not establish collection of models or training data.**」原文同時對 RAT 的檔案、截圖與中繼功能作了同型保留：「does not establish that operators used them」。**這篇報告對「能力」與「已使用」的區分做得比多數廠商報告嚴格。**
- **三階段鏈條：**被動過手腳的安裝程式開啟真正的工具當掩護，同時安裝 **DeviceSync** Python RAT（自帶 Python 3.9 執行環境，不依賴系統 Python，對外自稱 **VmBaseTool 5.17.6**）；RAT 建立持續性後，在部分主機上再部署**獨立連線的原生後門**（`winhost.exe`、`backgroundTask.exe`），後門以**命名管道**與短命的 plugin worker 程序（前綴 `KKKD.PluginHost`）通訊。
- **持續性機制與「移除工具沒用」：**目前使用者的 Run 值 `DeviceSyncUpdate_b2`，加上排程工作 `\UPnp\MicrosoftEdge_dcntel`。原文明說**移除或重裝 Q-Dir 或 DesktopOK 都不會移除任何一個元件**。
- **上游機制未確認、無歸因：**原文明說**未能確認**套件管理器、派送服務或儲存服務供應商被入侵；**未對任何行為者歸因**；**未揭露受害者範圍與地理分布**。
- **C2 設計上一個值得注意的細節：**RAT 走 **WebSocket over TCP 9876，使用 `ws://`（無 TLS）**，但應用層訊息以 **AES-GCM** 加密。兩個變體都在 `127.0.0.1:3660` 開本機監聽做健康檢查，**不是對外 C2**。
- **這份研究在課程裡要教什麼：**（一）**AI 開發環境已經是入侵後的清點目標**，而最常見的第一步只是「有沒有裝」，不是「偷模型」；（二）**如何讀一份對自己的發現設限的報告**，以及為什麼「列出能力」不等於「觀察到使用」；（三）供應鏈投毒下**「移除應用程式」與「清除持續性」是兩件事**的復原紀律。
- 限制：**AI 相關性僅限一次軟體清點**，不可用來論證模型或訓練資料被竊；**無受害者資訊、無歸因、無上游機制**；RAT 多數能力只在程式碼中被識別，**未觀察到實際使用**；本篇是單一廠商遙測，本教材未取得 SoftwareOK 官方說明或任何第三方鑑識。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | **Microsoft Security Research**（微軟資安部落格，Research 分類，Malware 標籤），掛名 **Parth Jomadkar、Sagar Patil、Ivan Macalintal、Asutosha Panigrahi** 與 Microsoft Security Research |
| 發布日期 | **2026-12-02** |
| 調查狀態基準日 | 原文標示「**As of November 9, 2026**」 |
| 文件形式 | 微軟資安部落格長文。含 **3 張以上的圖**（本教材核對到圖 1、圖 3、圖 6 的圖說）、**完整 IOC 表**（投遞 URL、網路指標、檔案路徑、登錄與排程、**31 個 SHA-256 雜湊**）、Defender 防毒與端點偵測名稱清單、**5 段獵捕查詢**（30 天回溯）、MITRE ATT&CK 技術清單 |
| 資料型態 | **微軟端點與網路遙測**，加上對樣本的**靜態與動態分析** |
| 涵蓋期間 | 無統一宣告。可知：調查狀態至 **2026-11-09**；原生後門「在多日內活躍」 |
| 行為者 | **無。原文未作任何歸因** |
| 受害者 | **未揭露**。產業、國別、數量皆無 |
| 涉及的 AI 元素 | **僅一處**：入侵後清點 Python 的 AI／ML 套件（ollama、vllm、langchain、llama_index、mlflow）。**無 LLM 被用於攻擊的證據，原文亦未作此主張** |
| MITRE ATT&CK | **有清單**，見第 5 節 |

**體裁判讀（本教材分析）：**這是一篇**標準的惡意程式與入侵鏈分析**，不是 AI 威脅報告。它的特徵是：IOC 極完整（31 個雜湊）、能力描述細到指令處理器層級、對上游與歸因完全留白。對本課程的意義因此是**對照性的**：

1. **它是 09 模組目前 IOC 最完整的一篇。**與前一天發布的[CyberStrikeAI 與 ISP 的 13 分鐘](microsoft-2026-12-cyberstrike-linux-isp.html)（同機構、僅 4 個指標）形成強烈對比。兩篇可以用來教**體裁決定情報的可操作性**：代理式行動的報告偏行為、傳統惡意程式的報告偏指標。
2. **它示範了對自身發現設限的寫法。**「inventoried installed software; it does not establish collection」這一句，與[CyberStrikeAI 與 ISP 的 13 分鐘](microsoft-2026-12-cyberstrike-linux-isp.html)的「does not establish complete autonomy」是同一種紀律。同一週、同一機構的兩篇都這樣寫，值得當作撰稿範本。
3. **它的 AI 內容極薄，但不是零。**本模組若為了「湊 AI」而把這次清點誇大為「針對 AI 模型的竊取」，就會犯下本課程反覆警告的過度解讀。本教材的處理方式是：**把這一處當成一個訊號點，而不是一條主線**。

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| 被動手腳的安裝程式與其雜湊、投遞 URL | **樣本直接分析** | **最高**。31 個雜湊可供獨立比對（本教材未取得樣本，未重現） |
| 持續性機制（Run 值、排程工作名稱） | 遙測與樣本分析 | **最高**。名稱具體、可直接查詢 |
| RAT 自帶 Python 3.9、自稱 VmBaseTool 5.17.6 | 樣本分析 | **高** |
| RAT 的指令處理器清單（檔案、截圖、中繼、MinIO 等） | **程式碼中識別，非觀察到使用** | **中**。原文主動標示「does not establish that operators used them」 |
| **實際觀察到的使用**（系統探索、ToDesk 程序檢查、AI／ML 套件清點、啟動原生後門） | 遙測的直接觀測 | **高**。這四項與上一列必須分開引用 |
| AI／ML 套件清點的**意圖** | **未知** | **低**。原文只說清點了已安裝軟體，未推測意圖 |
| 原生後門與 plugin 架構、命名管道 | 樣本分析 | **高** |
| 上游被入侵的機制 | **未確認** | **無主張**。原文明說未能確認套件管理器、派送服務或儲存服務被入侵 |
| 受害者範圍、歸因 | **未揭露** | **無主張** |

> ［分析］這張表最重要的一行是中間那兩列的**分割**：RAT 有一長串能力（檔案讀寫、截圖、任意主機中繼、MinIO 物件儲存傳輸），但**實際被觀察到使用的只有四項**，而其中一項就是 AI／ML 套件清點。課堂上要讓學員自己發現這個落差，並回答：**如果只讀「能力清單」，你會如何描述這次事件？如果只讀「觀察到的使用」，描述會變成什麼？**兩者的差距正是威脅誇大最常見的來源。

## 3. 主要發現與逐段摘要

### 3.1 投遞鏈：官方通道、套件管理器、派送系統

```mermaid
flowchart TD
    A["SoftwareOK 官方下載與更新通道<br/>（上游機制未確認）"] --> B["被動手腳的 Q-Dir / DesktopOK<br/>安裝程式與更新程式"]
    B --> C1["套件管理器更新至 Q-Dir 12.83.0"]
    B --> C2["舊版安裝的更新程式取得被動過的版本"]
    B --> C3["可攜版自同步資料夾、儲存庫、檔案共享執行"]
    B --> C4["受管派送：靜默安裝，無使用者提示"]
    C1 --> D["開啟真正的工具當掩護"]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E["安裝 DeviceSync Python RAT<br/>自帶 Python 3.9 執行環境"]
    E --> F["持續性：Run 值 DeviceSyncUpdate_b2<br/>＋ 排程工作 UPnp／MicrosoftEdge_dcntel"]
    F --> G["入侵後作業：系統探索、ToDesk 檢查<br/>AI／ML 套件清點"]
    G --> H["部分主機：原生後門<br/>winhost.exe / backgroundTask.exe<br/>（獨立 C2，多日活躍）"]
    style G fill:#ffd,stroke:#333
    style H fill:#fdd,stroke:#333
```

| 面向 | 原文陳述 |
|---|---|
| 受影響產品 | **Q-Dir**（檔案管理器）、**DesktopOK**（桌面圖示版面工具），皆為 SoftwareOK 出品 |
| 散布通道 | SoftwareOK **官方下載與更新通道**、套件管理器、軟體派送系統 |
| 已知版本線索 | 一次執行發生在**套件管理器更新至 Q-Dir 12.83.0** 之後；另有舊版安裝的**更新程式**取得被動過的版本 |
| 可攜版路徑 | 自**同步資料夾、儲存庫、檔案共享**執行 |
| 受管派送 | **靜默安裝，無使用者提示** |
| 同一檔案的多個檔名 | `Q-Dir_Installer_x64.exe`、`Q-Dir.exe`、`Q-Dir_Autoupdate.exe`。原文建議**以 SHA-256 比對**，不要依檔名 |
| 上游機制 | **未確認**。原文明說未能確認套件管理器、派送服務或儲存服務供應商被入侵 |

> ［分析］這條投遞鏈有一個對企業防禦極不友善的性質：**四種投遞路徑中有三種不經過使用者**。套件管理器自動更新、舊版程式自動更新、受管派送靜默安裝，都不會產生任何使用者可感知的事件；可攜版自檔案共享執行則會在**完全沒有安裝行為**的情況下運行。這意味著：
>
> 1. **「我們沒有核准安裝這個軟體」不等於「我們沒有這個軟體」。**可攜版與同步資料夾會繞過軟體資產管理。
> 2. **自動更新是信任的傳遞，不是信任的檢驗。**本課程[模型閘道供應鏈入侵](microsoft-2026-10-litellm-supply-chain.html)（LiteLLM 1.107.0）與[後訓練投毒劫持編碼代理](microsoft-2026-11-post-training-supply-chain.html)是同一結構的 AI 版本：**信任鏈的某一節被替換，下游全部自動接受**。
> 3. **原文明說上游機制未確認，所以不能宣稱「SoftwareOK 被入侵」。**這是一個重要的引用紀律：已確認的是「官方通道散布了被動過手腳的檔案」，未確認的是「哪一環被攻破」。兩者在法律與公關層面意義完全不同。

### 3.2 本篇唯一的 AI 環節：入侵後的 AI／ML 套件清點

| 類別 | 被搜尋的套件關鍵詞（原文列舉） |
|---|---|
| 模型執行環境 | **ollama**、**vllm** |
| 應用框架 | **langchain**、**llama_index** |
| ML 工作流 | **mlflow** |

原文的兩句相關敘述：

> 「...attackers using the Python RAT for system discovery and searches for AI and machine-learning software.」
>
> 「A subsequent PowerShell task searched Python's site-packages directories for AI and machine-learning tools.」

原文的保留（**本節最重要的一句**）：

> 「The command inventoried installed software; it does not establish collection of models or training data.」

> ［分析］這是本課程目前所見**最小、也最乾淨的一個「AI 資產被清點」樣本**，值得仔細拆解它能支持與不能支持的推論。
>
> **能支持的：**（一）攻擊方認為「這台機器上有沒有 AI 開發環境」是值得花一次 PowerShell 作業去問的問題；（二）他們問的方式是**最便宜的一種**，查 `site-packages` 目錄名稱，不是列舉模型檔案、不是讀設定檔、不是抓 API 金鑰；（三）這五個關鍵詞的組合是**本機推論環境**（ollama、vllm）加**代理應用框架**（langchain、llama_index）加**實驗追蹤**（mlflow），對應的是一台**開發者或研究者的工作機**，不是生產推論叢集。
>
> **不能支持的：**不能說模型被竊、不能說訓練資料被竊、不能說 API 金鑰被竊、不能說這是「針對 AI 的攻擊行動」。原文自己就否認了第一項與第二項。
>
> **為什麼這個小訊號對課程重要：**本課程主報告的[GTG-50020 攻擊 AI 產業](../01-cyber/GTG-50020-ai-supply-chain.html)記錄了財務動機行為者**轉向 AI 產業**，並在評測沙箱以 prompt injection 竊取金鑰；[GTG-50021 假轉售商](../01-cyber/GTG-50021-fake-reseller.html)則提出 Loot／Compute／Cover 三分法。本篇提供的是這條主線**最上游、最平凡的一步**：在一次與 AI 完全無關的供應鏈投毒之後，攻擊方順手問了一句「這台機器上有 AI 嗎」。
>
> 把三篇串起來看，一條完整的因果鏈浮現：**先清點（本篇）、再取用（LLMJacking 的轉售、GTG-50020 的金鑰竊取）、最後變現**。本篇是這條鏈上**最容易被忽略、也最容易偵測**的一環，見第 8.2 節。
>
> 一個必須標為未知的問題：**為什麼清點？**原文未推測。可能性包括尋找 API 金鑰與憑證、尋找可盜用的本機推論資源、評估受害者價值、或只是通用的軟體清點樣板的一部分。**本教材不在原文之外替它選一個答案**，但建議課堂上把這四種可能並列討論（見第 10.2 節），因為不同答案會導向完全不同的防禦優先序。

### 3.3 DeviceSync Python RAT

| 面向 | 原文陳述 |
|---|---|
| 自我識別 | 對外自稱 **VmBaseTool 5.17.6** |
| 執行環境 | **自帶 Python 3.9（64-bit）**，不依賴系統 Python |
| 安裝邏輯 | 可續傳下載、停止舊實例、升級或替換既有代理 |
| C2 通道 | **WebSocket over TCP 9876，使用 `ws://`（無 TLS）**；應用層訊息以 **AES-GCM** 加密。另觀察到 TCP 9092 連線 |
| 本機監聽 | 兩個變體皆在 **`127.0.0.1:3660`** 監聽健康檢查，**非對外 C2** |
| 指令處理器（**程式碼中識別**） | `terminal.exec`（cmd.exe，隱藏視窗）、長時間指令的 task 介面、`plugin.exec` 與 Python 擴充處理器（啟動子解譯器）、檔案瀏覽／讀／寫／刪、分塊檔案傳輸、URL 下載、截圖（JPEG，base64 編碼）、對運用者指定主機的 TCP／UDP 中繼、**MinIO 物件儲存傳輸**、安全產品探索（**僅清點，不停用**） |
| **實際觀察到的使用** | 系統探索（`ver`、`whoami /groups`、`ipconfig /all`）、**ToDesk 程序檢查**（僅探索）、**AI／ML 套件清點**、啟動原生後門 |
| 原文保留 | 檔案、截圖、中繼功能存在於程式碼中，「does not establish that operators used them」 |

> ［分析］三個設計細節值得偵測工程師注意：
>
> **第一，`ws://` 無 TLS、應用層自行 AES-GCM 加密。**這個組合在網路側會呈現為**明文 WebSocket 握手加上不可讀的訊息內容**，而不是 TLS 流量。對只看 TLS SNI 與憑證的監控是盲區，但對看協定與埠的監控反而**更容易**：9876 埠上的 WebSocket 握手是明文可見的。
>
> **第二，自帶 Python 3.9 執行環境。**這直接繞過「我們沒有在端點裝 Python」的假設。原文的緩解指引也點出 App Control 的限制：「App Control does not directly enforce script policy inside non-enlightened Python hosts.」即**應用程式控制擋得住執行檔，擋不住在被允許的解譯器裡跑的腳本**。這是一個常被誤解的控制邊界。
>
> **第三，`127.0.0.1:3660` 的本機監聽是個高價值訊號。**它不是 C2，所以不會出現在任何出站封鎖清單裡，但它是一個**穩定、具體、低誤報**的本機指標。原文把它寫出來是慷慨的揭露。
>
> 另外 **ToDesk 程序檢查**值得一提：ToDesk 是常見於中文使用環境的遠端桌面工具。原文只說是探索，未作任何推論，本教材亦不推論，但這在受害者輪廓的分析上是一條可記錄的線索。

### 3.4 原生後門與 plugin 架構

| 面向 | 原文陳述 |
|---|---|
| 檔案 | `C:\Temp\winhost.exe`、`C:\Users\Public\backgroundTask.exe`；另觀察到 `C:\Users\Public\backgroundTaskHost.exe` 被建立於磁碟 |
| 載入行為 | 執行期解析 Windows API、把內嵌緩衝區複製到可執行記憶體、在自身程序內以執行緒執行 |
| 架構 | 主程序維持 C2 連線；執行 plugin 時啟動**短命子程序**，名稱前綴 **`KKKD.PluginHost`**，父子以**命名管道**通訊；worker 在記憶體中映射 Windows 執行檔、解析匯入、呼叫 plugin 函式（如 `Plugin_Execute`） |
| 已觀察的 plugin | **plugin-1001**：以 cmd.exe、curl.exe、nslookup.exe 做公開 IP 探索，標記 `__KKKD_PUBIP__`；**plugin-1009**：worker 以引數 `master#plugin-1009` 啟動，使用動態命名的管道 |
| 獨立性 | 原生 payload **獨立於 Python 代理連線**，且**多日活躍** |

> ［分析］「獨立連線、多日活躍」這一句是整篇在**復原**層面最關鍵的事實，它造成一個常見的處置失敗模式：**清掉 Python RAT 之後主機看起來乾淨了，但原生後門還在，而且它從來不經過 Python 代理。**原文的復原指引因此分成三段獨立動作（移除 Python 套件與其持續性、**分別**移除原生後門與 plugin worker、受控重啟後再確認），並明說「Before releasing containment, confirm both backdoors and startup entries are gone.」
>
> 圖 6 的圖說把這件事講得最清楚：「Modules, commands, and results pass through a local named pipe, rather than the Python extension interface.」**命名管道是刻意用來避開 Python 擴充介面的**，也就是說，任何以 Python 代理為中心的偵測與清除都看不到 plugin 的活動。

## 4. 與 Anthropic 2026-09 報告的對照

### 4.1 「AI 作為標的」主線：本篇是最上游的一步

| 本篇 | Anthropic 2026-09 報告對應案例 | 關係 |
|---|---|---|
| 入侵後清點 ollama、vllm、langchain、llama_index、mlflow | [GTG-50020 攻擊 AI 產業](../01-cyber/GTG-50020-ai-supply-chain.html)：財務動機行為者轉向 AI 產業，在評測沙箱以 prompt injection 竊取金鑰 | **同一主線的上下游**。GTG-50020 是**已經在 AI 環境內取用**，本篇是**還在問有沒有**。本篇證據強度低但樣本平凡，正因平凡才顯示這一步可能已成常規 |
| 清點對象是開發者工作機上的 AI 環境 | [GTG-50021 假 Claude 轉售商](../01-cyber/GTG-50021-fake-reseller.html)：Loot／Compute／Cover 三分框架 | **部分對應**。以該框架判讀，本篇的清點同時服務 **Loot**（金鑰與憑證）與 **Compute**（本機推論資源），但原文**未揭露意圖**，故無法歸入任一類 |
| 供應鏈投毒作為初始存取 | [GTG-50014 ShinyHunters 附屬犯罪產業鏈](../01-cyber/GTG-50014-shinyhunters.html) | **結構相似、手法不同**。兩者都是規模化的犯罪運作，但本篇**完全沒有 AI 參與攻擊的證據** |

### 4.2 與主報告在「AI 參與」上的根本差異

這是本篇在本課程中最重要的對照點，而且是**反向**的：

| 面向 | Anthropic 2026-09 報告 | 本篇 |
|---|---|---|
| AI 的角色 | **工具**：行為者用 Claude 執行攻擊階段 | **標的**：AI 軟體是被清點的資產 |
| 遙測位置 | 平台側（模型供應商） | 端點側（受害主機） |
| 可回答的問題 | 用了哪個模型、什麼提示、被阻擋了嗎 | 裝了什麼軟體、哪些檔案、哪些連線 |
| 無法回答的問題 | 受害端發生了什麼 | **有沒有用到 AI、意圖是什麼** |

> ［分析］把本篇與[CyberStrikeAI 與 ISP 的 13 分鐘](microsoft-2026-12-cyberstrike-linux-isp.html)（同機構、相隔一天）併讀，會得到一組漂亮的三角對照：主報告是「AI 作為工具、平台側可見」，CyberStrikeAI 那篇是「AI 作為工具、端點側可見（故模型層盲）」，本篇是「AI 作為標的、端點側可見」。三者合起來說明一件事：**「AI 與這起事件有關」這句話至少有三種完全不同的意思**，而混用它們是目前 AI 威脅情報最常見的品質問題。這正是本課程[證據與方法](../shared/04-evidence-and-methods.html)要求逐項標註主張狀態的理由。

### 4.3 「信任鏈被替換」：與三篇 AI 供應鏈教材的對照

| 本篇 | 本模組既有教材 | 關係 |
|---|---|---|
| 官方更新通道散布被動過手腳的安裝程式 | [模型閘道供應鏈入侵與憑證竊取](microsoft-2026-10-litellm-supply-chain.html)（LiteLLM 1.107.0） | **同構**。都是「可信來源的某一版被替換，下游自動接受」。LiteLLM 那篇的標的是 AI 閘道本身，本篇的標的是通用工具 |
| 真正的工具作為掩護、背景安裝 RAT | [假冒 Claude Code 套件與 SSH 後門](microsoft-2026-10-claude-code-branded-extension.html) | **手法相近、信任來源不同**。那篇靠**冒名**取得信任，本篇靠**真正的官方通道** |
| 自動更新即自動信任 | [後訓練投毒劫持編碼代理](microsoft-2026-11-post-training-supply-chain.html) | **同一主線的模型層版本**。那篇被替換的是模型權重，本篇是安裝程式 |

### 4.4 沒有對應的部分

- **行為者歸因：**本篇無任何歸因，無法與主報告的 GTG 案例作行為者層對照。
- **影響力行動、監控、生物、武器、蒸餾：**完全不涉及，與模組 02 到 08 無對照點。
- **uplift 三軸：**本篇**沒有任何 AI 參與攻擊的證據**，故 speed／scale／depth 三軸**皆不適用**。這一點必須在課堂上明說，以免學員把它誤讀成一起 AI 攻擊案例。

## 5. TTP 與 MITRE ATT&CK 對應

原文自帶技術清單。偵測構想為**本教材分析**，未經實測，屬假說。

| 戰術 | 技術 ID | 本報告的具體作法（原文陳述） | 偵測構想（本教材假說） |
|---|---|---|---|
| Initial Access | T1195.002 Compromise Software Supply Chain | 官方通道散布被動過手腳的 Q-Dir／DesktopOK | 以 SHA-256 比對已部署的安裝程式與獨立可信發行版 |
| Execution | T1059.006 Python | **自帶** Python 3.9 執行 `py_client_b2_dll.py` 等 | **非系統路徑的解譯器**執行腳本，父程序為安裝程式 |
| Execution | T1059.001 PowerShell | **AI／ML 套件清點作業** | **由自帶 Python 執行環境啟動**的 PowerShell，命令行含 `site-packages` |
| Execution | T1059.003 Windows Command Shell | `terminal.exec` 以 cmd.exe 隱藏視窗執行 | 隱藏視窗的 cmd.exe，父程序為解譯器 |
| Persistence | T1547.001 Registry Run Keys | Run 值 `DeviceSyncUpdate_b2` | 登錄事件比對該值名稱（高鑑別力、低誤報） |
| Persistence | T1053.005 Scheduled Task | 排程工作 `\UPnp\MicrosoftEdge_dcntel` | 排程工作名稱含 `MicrosoftEdge_dcntel`（偽裝成瀏覽器更新） |
| Discovery | T1518 Software Discovery | **AI／ML 套件清點**；安全產品探索（僅清點） | `site-packages` 目錄的關鍵詞式列舉（見第 8.2 節） |
| Discovery | T1057 Process Discovery | ToDesk 程序檢查 | 對特定遠端桌面工具的程序查詢 |
| Command and Control | T1071.001 Web Protocols | **`ws://` WebSocket over TCP 9876**，AES-GCM 應用層加密 | 非標準埠上的**明文 WebSocket 握手** |
| Command and Control | T1105 Ingress Tool Transfer | 自投遞 URL 下載 7zr.exe 與代理壓縮檔 | 工具下載至 ProgramData 子目錄 |
| Inter-Process Communication | T1559 | plugin worker 與主程序以**命名管道**通訊 | 程序名稱前綴 `KKKD.PluginHost`，引數含 `--plugin-host`、`--pipe` |

**框架缺口（本教材分析）：**

1. **「清點 AI 資產」沒有對應的技術或子技術。**ATT&CK 的 T1518 Software Discovery 是通用的軟體探索，無法表達「專門針對 AI／ML 堆疊的清點」。隨著 AI 開發環境成為常態標的，這個區分對偵測工程有實益：**一般軟體清點的誤報率遠高於 AI 套件清點**，因為後者的合法情境少得多。
2. **「自帶解譯器」削弱了執行類技術的鑑別力。**T1059.006 Python 預設讀者會想到系統 Python。本篇的 RAT 自帶一份，使任何以「系統解譯器路徑」為基礎的偵測失效。
3. **原文明說 App Control 的邊界，而這個邊界在 ATT&CK 的緩解項中沒有對應說明：**「App Control does not directly enforce script policy inside non-enlightened Python hosts.」

## 6. 圖表判讀

原文含多張圖，本教材核對到三張的圖說。本教材不下載、不嵌圖。

| 圖 | 類型與內容 | 圖說（原文） | 核心訊息 | 課堂用法 |
|---|---|---|---|---|
| **圖 1** | 投遞與安裝流程圖 | 「The installer opens the genuine utility and deploys a Python RAT.」 | **掩護與投遞同時發生**：使用者看到的是正常啟動的工具 | 教「使用者體驗正常」不構成任何安全保證。可與[假冒 Claude Code 套件與 SSH 後門](microsoft-2026-10-claude-code-branded-extension.html)的對應圖併看 |
| **圖 3** | shell 指令處理器的程式碼或流程 | 「The shell handler captures command output and uses the client's hidden-window startup settings.」 | **隱藏視窗是由客戶端設定控制的**，不是硬編碼 | 教「可設定的隱匿」：同一支程式在不同設定下的可觀測性完全不同，這影響樣本分析結論的適用範圍 |
| **圖 6** | 原生後門的 plugin 通訊架構 | 「Modules, commands, and results pass through a local named pipe, rather than the Python extension interface.」 | **命名管道刻意避開 Python 擴充介面** | 本篇最重要的一張圖。教「以第一階段為中心的偵測與清除，為什麼會漏掉第二階段」，直接連到第 3.4 節的復原紀律 |

> ［分析］圖 6 的圖說用了 **rather than**，這是作者在明確告訴讀者「設計者有兩個選項，選了避開 Python 介面的那個」。這個措辭值得在課堂上停下來討論：**報告作者對設計意圖的判斷，是從實作選擇反推的，而這類反推通常比遙測觀測弱。**原文在這裡沒有加保留語，與它在 AI 清點與 RAT 能力兩處都加了保留語相比，是一個可以討論的不一致（見第 12 節）。

## 7. IOC 與技術指標

原文提供完整 IOC。以下完整抄錄，**保留原文的 defang 格式**，**本教材全程未對任何指標連線、解析或查詢**。

### 7.1 投遞 URL

| 指標 | 偵測價值與壽命（本教材分析） |
|---|---|
| `hxxps[:]//mail[.]c1a2[.]top/dl/7zr[.]exe` | **短期**。投遞路徑易更換；但 proxy 日誌的**回溯**價值高 |
| `hxxps[:]//mail[.]c1a2[.]top/dl/dsv2_py39_agent[.]7z` | **短期**，同上。檔名 `dsv2_py39_agent` 具高鑑別力，可用於日誌字串搜尋 |

### 7.2 網路指標

| 角色 | 指標 | 偵測價值與壽命（本教材分析） |
|---|---|---|
| Python 代理 C2 與下載主機 | `8[.]210[.]69[.]51:9876`（TCP）；另觀察到 TCP 9092 | **中期**。埠 9876 配合明文 WebSocket 握手，**協定特徵比 IP 更耐久** |
| 行動 C2 | `47[.]238[.]130[.]37:443`（TCP） | **短期**。443 埠使其在出站監控中不顯眼，僅靠 IP 比對 |
| `winhost.exe` C2 | `8[.]210[.]203[.]136:443`（TCP） | **短期** |
| `backgroundTask.exe` C2 | `47[.]239[.]64[.]37:7006` 與 `:7007`（TCP） | **中期**。非標準埠 7006／7007 的組合具鑑別力 |
| `backgroundTask.exe` C2 | `8[.]210[.]20[.]147:443`（TCP） | **短期** |
| 與 Python RAT 相關 | `47[.]238[.]75[.]255`、`47[.]238[.]204[.]139` | **短期**。原文僅標「associated」，未說明角色 |

**網域：**`mail[.]c1a2[.]top`（屬 `c1a2[.]top`，staging）、`cloudfronts[.]top`（相關基礎設施）。

> ［分析］`cloudfronts[.]top` 這個命名值得記下：它**刻意模仿 AWS CloudFront**。這是本篇唯一的品牌冒用跡象，與[冒用 AI 品牌的攻擊與處置](microsoft-2026-09-ai-themed-attacks-defender.html)、[AI 品牌作誘餌](microsoft-2026-06-ai-brands-as-bait.html)兩篇的手法同型，只是冒用對象是雲端 CDN 而非 AI 品牌。另注意多個 IP 落在 `8[.]210[.]*` 與 `47[.]238[.]*` 兩個區段，**但原文未對基礎設施供應商作任何陳述，本教材亦不推論**。

### 7.3 檔案路徑、登錄與排程

| 類型 | 指標 | 偵測價值與壽命（本教材分析） |
|---|---|---|
| 目錄 | `C:\ProgramData\Microsoft\DeviceSync\b2`（及 `dsv2` 變體） | **高、耐久**。路徑偽裝在 `Microsoft` 之下，但目錄名 `DeviceSync` 具鑑別力 |
| 檔案 | `C:\Temp\winhost.exe` | **高**。`C:\Temp` 下的執行檔本身即可疑 |
| 檔案 | `C:\Users\Public\backgroundTask.exe`、`C:\Users\Public\backgroundTaskHost.exe` | **高**。`Users\Public` 下的執行檔同理 |
| 程序與管道 | 前綴 `KKKD.PluginHost` | **最高、最耐久**。字串極為特異，誤報近乎為零（但改版即失效） |
| 登錄 | Run 值 `DeviceSyncUpdate_b2` | **最高**。名稱具體，可直接查詢 |
| 排程工作 | `\UPnp\MicrosoftEdge_dcntel` | **最高**。偽裝成瀏覽器更新，但完整名稱極特異 |
| 本機監聽 | `127[.]0[.]0[.]1:3660` | **高**。本機指標，不受出站封鎖影響；原文明說非對外 C2 |

### 7.4 SHA-256 雜湊

原文提供 31 個雜湊，分三組。**雜湊無須 defang。**

**被動過手腳的 Q-Dir（10 個）：**
```
434b67dd403c74752b336fbb4fc94ee3a6fb615168e3fd31baea71d1a356ecd8
8ac6901a941788ab9675a9ec9bebdbc00074cb76f19a7d84c2e1b0ddbcee4f48
cf9e2433540d0b8ae8c9f4c9d5f11770343d413c1cfb201c5edae7155f88585a
d1a2cf8882c254156848f4a12b6c6837a3cf0e460f876c6f8b00d32a1560640a
7afa1e77c115eaa7798237039fde67c8a69686e7d9a4034a8df54aff2d1a126d
1b7b7947527a05f0fae268b16894440549c2dd512d421a06960e27b5fb1d5fa0
c41bd9eefd7a63fa329b24144a3483abac012ebc11bd5606b6c8295251d46422
551e5744b24019f016f9ee8dd3a2c00429da587b20321abaef55c18c0a655a5d
7524fcf3ffc44fc2e9a53af761c2a308edac31d02df3dfb1a4b57504243aec48
b45ba4a1d9a25116b94e95ef48d63fffda7d77bd358d17d74c7575ce39986b84
```

**被動過手腳的 DesktopOK（8 個）：**
```
ee782d990bdeb1d8dd12ad36f1202f8810c63be92a56ad382ba8f117a5c05be3
c12651f2988bb5e05afd1f4b1e6bce618111a4703f1aadc006bfacc6ac7e1d90
f96cab94d9f0e0000dfef8b9fce16bcefd23679443cc8ba8f7811a55ea5799ec
8c172c421129bda890b504e89d1bb72af477be9896b22a576920c050442b4a04
5b43284e48edee4acbab49bc5a68eb21d3a369a058d859689b6a5dd2042a5e2a
bdbbe28cde3dee061536e524bc2a14316015db0c958cad83023790d32a4f8d99
393d2f9f05affa88aaa19f29f041d28fe5c3e1fc2fd84c76d1e2f1aa6da74a83
ff4ec1cca4746e33d1205ed434e1e2ac9cee71fec477b032f56d3bde577626d2
```

**執行環境安裝程式、壓縮檔與後門（13 個）：**

| 雜湊 | 原文標註 |
|---|---|
| `1e94b4d50d9d10e20b509d4606c7ca0b35d35c6d7f0bf24242c4050c238e054d` | dsv2 runtime installer |
| `b64997b57f3b9459fef2ba8d5ab5826a72b1532937c8f9104d63c9f5d5266924` | dsv2 console installer |
| `ca512d73d5b91f415342e8dfd98aaacb8125cbd448ef95e784af64ab45705ff6` | b2 agent archive |
| `2035d4fd9474e8f765ea23b16b748018c0001cdd82e68991b768d7d4b654ce55` | dsv2 agent archive |
| `2d382bd5998d06dc6a7ab111c077e4468c6d7694af94933f869976115f8e139c` | VmBaseTool Python agent |
| `288ec3ce9379e2f29f246d2fb1286bdf95c4dade99d6b037ead18db35b2a859c` | `winhost.exe` |
| `be30ca3f9298487611dd1d689d963665d8a74e494ad22006b6257518acf8ca44` | `backgroundTask.exe` |
| `7b4d5c4ab6db6ccdd0a0ad40d4177c85e7c1daa7c58b691303ff9608e8397b6c` | `backgroundTaskHost.exe` |
| `efff67d3ac9fc5f70710c3d915f58c1e9a35ad86a3bc9f716ba72533f13ee1a1` | KKKD worker（winhost 側） |
| `4b2097d8cbec7d29068111628a7689941c047fcf5478ab0796b9638979c2a535` | KKKD worker（backgroundTask 側） |

**偵測價值與壽命（本教材分析）：**雜湊的壽命**取決於用途**。對**被動過手腳的安裝程式**（18 個），雜湊是**本篇最高價值的指標**，因為原文明說同一份二進位檔用了三個不同檔名，**只有雜湊能可靠識別**，而且軟體資產管理系統通常保有安裝程式的雜湊紀錄，可立即回溯。對**後門與 worker**（10 個），壽命較短，重編譯即失效，但在同一波行動內仍有價值。

## 8. 該機構的偵測、處置與防線缺口

### 8.1 微軟的偵測

**Defender 防毒：**`Trojan:Win64/GlassWorm.DB!MTB`、`Trojan:Python/VmBaseTool.MA!MTB`、`Trojan:Python/Multiverze!rfn`、`Trojan:Win64/GlassWorm.DC!MTB`、`Trojan:Win64/GlassWorm.DD!MTB`。

**Defender for Endpoint：**Possible initial access from an emerging threat、Possible remote access tool activity、Anomaly detected in Auto-Start Extensibility Point (ASEP) registry、Suspicious scheduled task、Suspicious Task Scheduler activity、Suspicious Scheduled Task Process Launched、'MasqueradingFile' malware was prevented、Command and Control behavior was blocked、Network Protection blocked a potential C2 connection。

> ［分析］告警清單的分布本身是情報：**九項端點告警中有三項是排程工作相關、兩項是 C2 相關、一項是 ASEP 登錄相關**，也就是說**偵測的重心落在持續性與通訊，不在投遞**。這與供應鏈投毒的本質一致：投遞端看起來完全合法（官方通道、合法工具、有效流程），**唯一不合法的是它之後做了什麼**。這對採購與資產管理的含意是：**以來源可信度為基礎的防護在此類攻擊中無效**，必須靠行為偵測接手。

### 8.2 原文獵捕查詢的邏輯（本教材只述邏輯，不轉錄查詢）

原文提供五段 KQL 查詢，30 天回溯。邏輯如下：

| # | 偵測邏輯 | 前提與誤報風險（本教材分析） |
|---|---|---|
| 1 | `python.exe` 或 `pythonw.exe` 位於 `\DeviceSync\b2\py39` 之下，執行 `py_client_b2_dll.py` 或 `py_client_dsv2.py` | 誤報**近乎為零**，但**鑑別力完全來自路徑與檔名**，改版即失效 |
| 2 | 登錄與排程事件中出現 `DeviceSyncUpdate_b2` Run 值，或工作名稱含 `MicrosoftEdge_dcntel` | 誤報近乎為零。**本篇最值得立即部署的一段** |
| 3 | **自帶 Python 執行環境啟動的 cmd.exe 或 PowerShell，命令行含 `site-packages` 與列舉的套件名稱** | **本篇與 AI 最相關的一段偵測**。誤報風險中等：合法的環境檢查腳本與 CI 作業也會列舉 site-packages。**需以「父程序是非系統路徑的解譯器」收斂** |
| 4 | 對已記錄的 IP 與埠的成功連線 | 誤報低，覆蓋窄，壽命短 |
| 5 | 程序名稱以 `KKKD.PluginHost.` 開頭且引數含 `--plugin-host`、`--pipe` | 誤報近乎為零。**最高鑑別力，但最易因改版失效** |

**原文自己的警告：**「a connection alone does not establish command execution or data transfer」。

> ［分析］五段裡有四段（1、2、4、5）是**字串比對**，壽命以「攻擊方何時改版」計；只有第 3 段帶有行為成分（父子程序關係加命令行模式）。但第 3 段也是**唯一需要調校的一段**。對本課程而言，第 3 段特別值得拿出來討論，因為它是**一條專門偵測「有人在清點你的 AI 環境」的規則**，而這類規則在一年前不會出現在任何廠商的獵捕清單裡。
>
> 本教材建議的課堂作法：讓學員把第 3 段的邏輯改寫成**與本案無關的通用版本**（不綁 `DeviceSync` 路徑，只看「非預期父程序列舉 AI 套件」），然後自己評估誤報來源。這是把**事件導向的獵捕**轉成**資產導向的獵捕**的練習。必須強調：原文**未提供任何誤報率或部署驗證資料**，上表評估為本教材假說，部署前須在自家環境以歷史資料建立基準，並準備合法反例清單（環境檢查、CI、相依套件稽核、授權盤點）。不得宣稱低誤報或可直接部署。

### 8.3 緩解與復原（原文陳述，分三組）

| 組別 | 原文要點 |
|---|---|
| **阻止再散布與未核准執行** | 自共享、鏡像、套件快取、同步資料夾與更新流程中**撤下受影響的安裝程式與可攜套件**；替換品須對照**另一個可信發行版**驗證；**檢查將被執行的外層檔案，不只檢查裡面的工具**；以 App Control for Business 限制未核准的安裝程式與解譯器（含位於可寫入位置的可攜執行環境），並**對合法工作流程做測試**；保持防毒情資更新、啟用雲端防護與防竄改、第三方防毒為主時評估 EDR block mode |
| **偵測與控制** | 以獵捕查詢找解譯器、持續性、C2 連線與 plugin worker；對確認執行後門的裝置**隔離**；**保存**安裝程式雜湊、程序血統、工作定義、Run 值資料與連線遙測；封鎖已確認的惡意檔案與目的地 |
| **移除持續性與驗證復原** | 移除 Python 套件與其 Run 值或排程工作；**分別**移除原生後門與 plugin worker；完整性無法確立時**自可信映像重建**；已確立曝露時撤銷工作階段並輪替憑證；**解除控制前先確認兩個後門與啟動項都已消失**，並在**受控重啟後**檢查是否出現新的解譯器啟動、plugin worker 與 C2 連線；**僅自已驗證的套件恢復散布** |

> ［分析］這份復原指引有三句話應該直接抄進任何供應鏈事件的 playbook：
>
> 1. **「檢查將被執行的外層檔案，不只檢查裡面的工具。」**多數驗證流程檢查的是最終安裝的應用程式，而本案被動手腳的是**安裝器與更新器**。
> 2. **「分別移除原生後門與 plugin worker。」**對應第 3.4 節的獨立性問題。
> 3. **「解除控制前，在受控重啟後再確認一次。」**兩個持續性機制都在登入時觸發，**不重啟就無法確認是否清除**。
>
> 另一句值得注意的是 App Control 的保留：原文要求**對合法工作流程做測試**，並明說它管不到被允許的 Python 宿主內的腳本政策。這是一個誠實的能力邊界揭露，與許多產品文件的語氣不同。

### 8.4 防線缺口（本教材分析）

| 缺口 | 說明 |
|---|---|
| **上游機制未確認** | 原文明說未能確認套件管理器、派送服務或儲存服務供應商被入侵。**這意味著「如何防止再次發生」在本篇無法回答** |
| **受害者範圍完全未知** | 無數量、無產業、無國別。**無法評估影響規模，也無法判斷是否針對性** |
| **AI 清點的意圖未知** | 原文不推測。因此**無法判斷 AI 開發環境是目標還是副產品**，這直接影響防禦優先序 |
| **能力與使用的落差未解釋** | RAT 有檔案、截圖、中繼、MinIO 傳輸等能力，但只觀察到四項使用。**原文未說明為何其餘未被使用**（未部署？未觀察到？遙測不足？） |
| **無歸因** | 無行為者、無國別、無動機判讀。限制戰略層運用 |
| **指標壽命未討論** | 五段獵捕查詢中四段為字串比對，原文未提醒其壽命特性 |
| **SoftwareOK 側無任何資訊** | 本教材未取得該廠商的任何聲明、修補版本公告或事件說明 |

## 9. 第三方驗證與外部來源

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Microsoft Security Blog（原文） | https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/ | 2026-12-02 | **一手來源**。微軟端點與網路遙測，加上樣本分析 |
| 微軟《Inside the LiteLLM 1.107.0 supply chain compromise》 | https://www.microsoft.com/en-us/security/blog/2026/10/23/inside-the-litellm-1-107-0-supply-chain-compromise-credential-theft-through-python-startup-hooks/ | 2026-10-23 | **同機構前作**，非獨立。提供「AI 工具鏈供應鏈投毒」的對照結構，見[本課程教材](microsoft-2026-10-litellm-supply-chain.html) |
| 微軟《Inside a malicious Claude Code-branded extension》 | https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/ | 2026-10-30 | **同機構前作**，非獨立。冒名型信任濫用的對照，見[本課程教材](microsoft-2026-10-claude-code-branded-extension.html) |

**單一來源情報判定：本篇是單一來源情報。**全部事件、樣本分析、IOC 與遙測觀測**只有微軟一家**。本教材**未取得**：SoftwareOK 的任何官方聲明或修補公告、任何獨立的樣本分析、任何受害者自述、任何第三方鑑識報告。

> ［分析］本篇的 31 個雜湊理論上**可被任何持有樣本的第三方獨立驗證**，這使它的可驗證性在結構上高於只有行為描述的報告。但「可被驗證」與「已被驗證」是兩回事：**本教材未取得任何第三方驗證**，因此在課堂引用時應描述為「單一來源、但高度可驗證」。這個區分值得與[CyberStrikeAI 與 ISP 的 13 分鐘](microsoft-2026-12-cyberstrike-linux-isp.html)（單一來源、且**不易**驗證，因為核心主張是時間與推斷）對照。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **AI 開發環境已經是入侵後的清點目標，而第一步只是「有沒有裝」。**五個關鍵詞（ollama、vllm、langchain、llama_index、mlflow）對應的是開發者工作機，不是生產叢集。這是「AI 作為標的」主線上最平凡、也最可能已成常規的一步。
2. **「列出能力」不等於「觀察到使用」。**原文對 RAT 能力與 AI 清點兩處都加了保留語。要求學員能在任何報告中把這兩類主張分開。
3. **供應鏈投毒下，來源可信度不構成防護。**官方通道、合法工具、有效流程，三者齊備仍被投毒。偵測重心必須落在持續性與通訊。
4. **「移除應用程式」與「清除持續性」是兩件事，而且第二階段可能完全獨立。**原生後門不經過 Python 代理、獨立連線、多日活躍。解除控制前必須受控重啟再驗證。
5. **自帶解譯器會繞過一整類假設。**「我們沒裝 Python」與「App Control 擋得住」都在本案失效，原文自己揭露了後者的邊界。

### 10.2 課堂討論題

1. 原文說這次清點「does not establish collection of models or training data」。**如果你是這篇報告的作者，要什麼證據才能升級這個主張？**你的答案裡有哪幾項是端點遙測看不到的？
2. 攻擊方為什麼要清點 AI 套件？請為以下四種可能各找出一項支持與一項反對的理由：（一）尋找 API 金鑰與憑證；（二）尋找可盜用的本機推論資源；（三）評估受害者價值以決定後續；（四）只是通用軟體清點樣板的一部分。**不同答案會導向什麼不同的防禦優先序？**
3. 本篇列出 31 個雜湊，前一天發布的[CyberStrikeAI 那篇](microsoft-2026-12-cyberstrike-linux-isp.html)只有 4 個指標。**這個差異說明了什麼？**哪一篇對你的組織更可操作，哪一篇對你的威脅模型更重要？兩個答案一樣嗎？
4. 原文明說未能確認上游是哪一環被攻破。在這個前提下，**一份對外的事件通報可以怎麼描述 SoftwareOK？**請寫出一句你願意署名的措辭，並說明你刻意避開了哪些詞。
5. 第 8.2 節的第 3 段查詢是一條「偵測有人清點你的 AI 環境」的規則。請把它改寫成不綁本案路徑的通用版本，然後列出你環境中會觸發它的**合法**作業。**改寫後它還有用嗎？**
6. RAT 具備截圖、檔案存取與任意主機中繼的能力，但原文只觀察到四項使用。**在事件通報中，你會提到那些未觀察到使用的能力嗎？**提到與不提到各有什麼風險？

### 10.3 桌面演練建議

**演練一：AI 資產清查（90 分鐘，不需任何攻擊操作）**
以本篇的五個關鍵詞為起點，要求小組回答：我們環境中有哪些機器裝了這些套件？誰裝的？有沒有納入資產管理？這些機器上有哪些 API 金鑰、模型檔案與資料集？產出：一份「AI 開發資產清單」與「這些機器被入侵時的最壞情況」一頁說明。此演練純屬自家盤點，不涉及任何攻擊技術。

**演練二：主張分級（60 分鐘）**
發給學員本篇與[CyberStrikeAI 那篇](microsoft-2026-12-cyberstrike-linux-isp.html)中所有帶保留語的句子（「does not establish...」系列），移除出處，要求分類為「能力陳述」、「觀測陳述」、「推斷陳述」、「明示未知」。再要求學員在自己單位最近一份情報產品中找出同類句子，若找不到，討論為什麼。

**演練三：供應鏈復原檢核表（90 分鐘）**
以本篇第 8.3 節的三組指引為基礎，要求小組寫出自家的供應鏈事件復原檢核表，必須包含：撤下散布點的完整清單（含同步資料夾與可攜版）、兩階段持續性的分別清除、**受控重啟後的再驗證步驟**、以及「什麼條件下我們選擇重建而不是清除」的判準。產出：一頁可納入 playbook 的檢核表。

### 10.4 對台灣的意涵

本篇**未揭露任何受害者的國別**，因此**不能據此主張任何針對台灣的活動**。以下為結構性推論（本教材分析），不是原文陳述：

1. **Q-Dir 與 DesktopOK 這類小型免費工具在台灣企業與公部門端點的滲透率可能不低，而且多半不在資產管理清單內。**它們的典型取得方式正是本篇的高風險路徑：自官網下載、放在共享資料夾、以可攜版執行。**可立即執行的動作**：以本篇的 18 個安裝程式雜湊，比對自家軟體派送系統與檔案共享中的既有安裝檔。這件事不需要採購，而且可以今天做。
2. **「可攜版自同步資料夾執行」對台灣常見的工作型態特別關鍵。**共用磁碟、雲端同步資料夾與隨身碟在許多單位是常態，這使「我們沒核准安裝」的說法失去保障。建議把**可寫入位置的執行檔與解譯器**納入 App Control 的評估範圍（並依原文提醒，先對合法工作流程做測試）。
3. **AI 開發資產的清查在台灣多數單位尚未制度化。**本篇顯示攻擊方已經在問「這台機器上有 AI 嗎」。無論意圖為何，**被問到的一方應該先知道自己的答案**。這與本課程[台灣AI導入與資安驗收](moda-2026-01-public-sector-ai-playbook.html)（數位發展部公部門 AI 應用參考手冊）的導入驗收要求可直接銜接：導入清單本身就是資產清單。
4. **ToDesk 程序檢查這條線值得台灣的 SOC 記錄。**ToDesk 是中文使用環境常見的遠端桌面工具。原文只說是探索、未作任何推論，本教材亦不推論，但在受害者輪廓分析上這是一條可記錄的線索，建議納入自家遠端工具盤點的觀察項。

## 11. 關鍵原文引文

1. 「The command inventoried installed software; it does not establish collection of models or training data.」
   （該指令清點了已安裝的軟體，但並不足以確立模型或訓練資料被蒐集。）
2. 「A subsequent PowerShell task searched Python's site-packages directories for AI and machine-learning tools.」
   （隨後一項 PowerShell 作業搜尋了 Python 的 site-packages 目錄，尋找 AI 與機器學習工具。）
3. 「...attackers using the Python RAT for system discovery and searches for AI and machine-learning software.」
   （攻擊方以該 Python RAT 進行系統探索，並搜尋 AI 與機器學習軟體。）
4. 「does not establish that operators used them」（指 RAT 的檔案、截圖與中繼功能）
   （並不足以確立運用者使用了這些功能。）
5. 「The installer opens the genuine utility and deploys a Python RAT.」（圖 1 圖說）
   （該安裝程式開啟真正的工具，同時部署一個 Python RAT。）
6. 「Modules, commands, and results pass through a local named pipe, rather than the Python extension interface.」（圖 6 圖說）
   （模組、指令與結果經由一個本機命名管道傳遞，而非 Python 擴充介面。）
7. 「App Control does not directly enforce script policy inside non-enlightened Python hosts.」
   （App Control 不會直接在未適配的 Python 宿主內強制執行腳本政策。）
8. 「Before releasing containment, confirm both backdoors and startup entries are gone.」
   （在解除控制之前，先確認兩個後門與啟動項都已消失。）
9. 「a connection alone does not establish command execution or data transfer」
   （單一條連線本身並不足以確立指令執行或資料傳輸。）

> 出處說明：以上九條均出自原文正文或圖說；該部落格無頁碼。第 1 至 4 條出自入侵後作業與 RAT 能力段落，第 5 與第 6 條為圖說，第 7 條出自阻止未核准執行的緩解段落，第 8 條出自移除持續性與驗證復原段落，第 9 條出自獵捕查詢的說明。

## 12. 未能驗證之處與研究限制

1. **收錄邊界：本篇不是 AI 濫用報告。**AI 相關性僅限入侵後一次軟體清點。**不得引用本篇主張任何模型、訓練資料或 API 金鑰被竊**，原文明確否認前兩項、未提及第三項。本篇在課程中的價值在於「AI 資產作為標的」這一條主線的最上游樣本，以及證據克制的寫作示範。
2. **本篇是單一來源情報。**全部事件、樣本分析與 IOC 只有微軟一家。本教材未取得 SoftwareOK 的任何官方聲明、任何獨立樣本分析、任何受害者自述或第三方鑑識。31 個雜湊**可被持有樣本者獨立驗證，但本教材未重現、未驗證**。
3. **上游被入侵的機制未確認。**原文明說未能確認套件管理器、派送服務或儲存服務供應商被入侵。因此**不得描述為「SoftwareOK 遭入侵」**，只能描述為「官方通道散布了被動過手腳的檔案」。
4. **受害者資訊全部未揭露。**數量、產業、國別、受影響資料皆無。第 10.4 節的台灣相關推論因此只能是結構性推論。
5. **無歸因。**無行為者代號、無國別、無動機判讀。`8[.]210[.]*`、`47[.]238[.]*` 區段與 ToDesk 檢查雖可作為線索，**原文未作任何推論，本教材亦不推論**。
6. **AI 清點的意圖未知。**原文不推測。第 10.2 節列出的四種可能性是**本教材提出的討論框架**，不是任何來源的陳述。
7. **RAT 能力與實際使用的落差未被解釋。**原文列出完整指令處理器清單，但僅觀察到四項使用，未說明原因（未部署、未觀察到、或遙測不足）。
8. **一處撰稿不一致：**原文在 AI 清點與 RAT 能力兩處都加了保留語，但在圖 6 圖說以 **rather than** 斷言設計意圖（刻意避開 Python 擴充介面）時未加保留。本教材照原文引用，但標示此為**從實作選擇反推意圖**，證據強度低於遙測觀測。
9. **指標壽命與誤報評估為本教材分析。**第 7 節的壽命判讀、第 8.2 節的誤報評估、第 8.4 節的缺口分析、第 5 節的偵測構想與第 10 節的教學設計均未經實測，屬假說。部署前須在自家環境以歷史資料建立基準並準備合法反例清單。
10. **核對範圍與日期：**來源發布日 2026-12-02（原文標示調查狀態至 2026-11-09）；本教材核對日 2026-12-07，核對對象為該篇官方原文全文（含 IOC 表、ATT&CK 清單、獵捕查詢邏輯、Defender 偵測名稱、緩解與復原指引、核對到的三張圖說）。**未逐項複核**：原文的五段 KQL 查詢全文（只閱讀邏輯）、圖 2、圖 4、圖 5 的內容、微軟前作的細節（僅引用本課程既有教材的記載）、本篇發布後是否有更新或勘誤。
