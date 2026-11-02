# 微軟安全研究團隊《Inside the LiteLLM 1.107.0 supply chain compromise: Credential theft through Python startup hooks》（2026-10）

> 課程模組：09 延伸研究 ｜ 來源類型：官方威脅報告 ｜ 原文：[Inside the LiteLLM 1.107.0 supply chain compromise: Credential theft through Python startup hooks](https://www.microsoft.com/en-us/security/blog/2026/10/23/inside-the-litellm-1-107-0-supply-chain-compromise-credential-theft-through-python-startup-hooks/) ｜ 整理日期：2026-11-02
>
> 證據邊界：本篇核對微軟官方該篇原文全文（含攻擊流程五階段、蒐集目標對照表、加密與外傳機制、緩解指引、Defender 偵測表、六段 hunting 查詢、MITRE ATT&CK 清單與 IOC 表）。本教材**未取得**：LiteLLM 維護者的原始公告原文、受影響的 wheel 或容器映像樣本、原文提及「the cited researchers」的任何來源，以及任何受害者端鑑識資料。第 4 節的對照、第 8 節的缺口分析與第 10 節的教學設計是本教材分析，不是原文陳述。全程未對任何 IOC 連線、解析或查詢，IOC 一律維持 defang。本篇不轉錄可操作的攻擊內容：原文的檔名、路徑與加密流程僅在偵測、盤點與清除語境下摘錄。

## 1. 一頁速覽

- **這份研究在課程裡要教什麼：**本課程[GTG-50020：AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html)教的是「**AI API 金鑰是戰利品、是算力、也是掩護**」，但那一案的入口是某 AI 廠商的評測沙箱。本篇把入口換成**所有人都在用的那一層**：模型閘道（gateway）。LiteLLM 的位置決定了它的價值，原文一句話說完：在這個位置上它「may have access to **model-provider API keys**, database connection strings, workload identities, routing configuration, and tenant policy data」。
- 2026-10-23 發布，作者掛 Microsoft Security Research 與四位具名研究員，標示 15 分鐘閱讀，分類 Research。
- **事件骨架：****2026-10-21**，被入侵的 **LiteLLM 1.107.0** 發布到 **PyPI**，並經**官方容器映像**散布。依 LiteLLM 維護者說法，攻擊者**用竊得的開發者 GitHub 憑證**改動發布流程，把它導向**仿冒儲存庫 `Berri-AI/litellm`**（正牌為 `BerriAI/litellm`），再用**另一個開發者帳號的憑證**滿足生產環境的核准關卡。
- **本篇最關鍵、也最反直覺的一句：**「An application **did not need to import LiteLLM** for the payload to run: **starting Python in an affected environment could be enough**.」惡意檔案被放進 Python 的**啟動路徑**，因此曝險範圍遠超出實際使用 LiteLLM 閘道的系統。
- **對事件回應的一條硬規則：**原文明文警告**不要在可疑環境裡執行 python 或 pip 來確認套件是否存在**，因為那個動作本身就會觸發收集器。原文舉的實例是：Windows 上一次用來安裝**無關依賴**的例行 Python 呼叫，啟動了收集器。
- **蒐集範圍（七類）：**開發與 AI 工具的認證檔（含 AI 助理、IDE、GitHub Copilot、VS Code、**MCP 整合**）、原始碼與套件生態的憑證、**雲端與工作負載憑證**（AWS／Azure CLI／GCP、Kubernetes 服務帳號、Docker 設定、掛載的 secrets，並嘗試 AWS 與 GCP **中繼資料服務**取用憑證）、瀏覽器憑證與歷史、**程序環境變數**（Linux 上可經 procfs 讀取其他程序）、私密金鑰與基礎設施設定，以及**LiteLLM proxy 資料庫兩張表**（各限 500 列）。
- **外傳設計：**每次執行產生 32 位元組 AES 金鑰與 16 位元組 IV，以 AES-256-CBC 加密蒐集文件，再用內嵌的 **4096 位元 RSA 公開金鑰**以 OAEP 包裝該 AES 金鑰，打包成 gzip tar（`data.bin`／`key.bin`／`hdr.json`）後 POST 到 **`hxxp://www[.]litellm[.]dev/healthcheck`**，使用固定的瀏覽器式 User-Agent 與 `X-SHA256` 本體檢查碼。
- **可重新武裝的第二階段：**另一條 Unix 導向的 `sitecustomize.py` 路徑會讀取 **GitHub 上的 `domain.txt`** 當作可變指標（dead drop），再向其指向的伺服器請求 `/codepy`、編譯並執行，**且無內容簽章檢查**。研究者檢視時 `domain.txt` **為空**，第二階段未確認執行，但該機制**仍可被重新武裝**。
- **限制：**無歸因（原文未給任何行為者代號或國別）；**全篇未提攻擊者是否使用 AI**；受影響組織數、下載數與實際被竊憑證數**完全未揭露**；微軟明說**未獨立確認**攻擊者最初如何取得上游環境或那些憑證。

## 2. 報告基本資料

| 欄位 | 核對結果 |
|---|---|
| 機構 | Microsoft Security Research，具名研究員 Mahesh Mandava、Srinivasan Govindarajan、Sagar Patil、Suriyaraj Natarajan |
| 發布日期 | **2026-10-23** |
| 文件形式 | 微軟資安部落格 Research 分類長文，標示 15 min read，含 In this article 目錄、5 張圖、蒐集目標對照表、Defender 偵測表、**6 段 hunting 查詢**（含 CloudProcessEvents）、ATT&CK 清單、IOC 表（**20 筆**）與 References |
| 資料型態 | **對惡意套件的程式碼分析**（原文用語含 recovered collector、the affected wheels），加上 **Windows 與 macOS 端點遙測觀察**，以及對 LiteLLM 維護者公告的引述 |
| 涵蓋期間 | 入侵發布日 **2026-10-21**；偵測簽章可用日 **2026-10-22**；原文發布 **2026-10-23** |
| 涉及的 AI 產品 | **LiteLLM**（模型閘道，受影響本體）。蒐集目標涵蓋 AI 助理、GitHub Copilot、VS Code 與 **MCP 整合**的認證檔。**未指名任何模型供應商** |
| 行為者 | **無歸因**。原文未給代號、國別或動機 |
| 受影響版本 | **LiteLLM 1.107.0**（PyPI wheel 與官方容器映像）。IOC 表列出 **7 個平台變體 wheel** 的 SHA-256 |
| 章節結構 | Attack overview（五階段）／Technical details（散布與自動執行、憑證蒐集、加密與外傳、條件式第二階段）／Mitigation and protection guidance（8 條）／Defender XDR detections／Threat analytics／Advanced hunting（6 段）／MITRE ATT&CK／IOC／References |

**體裁判讀（本教材分析）：**這是本週三篇微軟材料中**技術密度最高、對防禦方最可直接操作**的一篇，而它的證據結構有一個值得單獨講的特徵：**端點遙測與程式碼分析相互印證**。原文明說「Endpoint observations on Windows and macOS **matched** the recovered collector's discovery, encryption, and outbound-connection behavior」。這使它比同週[假冒 Claude Code 套件教材](microsoft-2026-10-claude-code-branded-extension.html)（純程式碼分析）多了一層證據。

| 原文段落 | 證據類型 | 強度判讀（本教材分析） |
|---|---|---|
| 啟動檔機制、蒐集模組、加密與外傳流程 | **對回復出的程式碼的分析** | **高**。具體到檔名、演算法、金鑰長度、標頭欄位，且附 7 個 wheel 與 6 個啟動檔雜湊可外部比對 |
| Windows 與 macOS 端點觀察與程式碼行為相符 | **微軟端點遙測** | **本篇最高**。這是「程式碼會做」升級為「確實做了」的那一步 |
| 上游如何被入侵（竊得的 GitHub 憑證、仿冒儲存庫、核准關卡） | **引述 LiteLLM 維護者** | 中。來自受影響方自陳，且微軟明說**未獨立確認** |
| 第二階段遠端取碼與執行 | 程式碼分析，**原文明說未確認執行** | **低（就「是否發生」而言）／高（就「機制存在」而言）** |
| AWS 與 GCP 中繼資料憑證取用 | 程式碼分析，原文註明**返回的憑證未在微軟遙測中確認** | 中低 |
| 受影響規模 | **完全未揭露** | 無 |

**最容易犯的引用錯誤（本教材分析）：**把蒐集模組的**目標清單**寫成**已被竊的資產清單**。原文在表格裡就先堵了這條：「A target appearing in the code **does not establish successful access**.」寫情資報告時，正確說法是「該收集器設計上會嘗試讀取 AWS、Azure CLI、GCP 憑證快取」，不是「AWS、Azure、GCP 憑證已外洩」。

## 3. 主要發現與攻擊鏈逐段摘要

### 3.1 上游入侵路徑（原文引述 LiteLLM 維護者）

```mermaid
flowchart TD
    A["攻擊者取得<br/>某開發者的 GitHub 憑證<br/>（最初如何取得：微軟未確認）"]
    A --> B["改動發布流程<br/>導向仿冒儲存庫<br/>Berri-AI/litellm<br/>（正牌 BerriAI/litellm）"]
    B --> C["以另一開發者帳號的憑證<br/>滿足生產核准關卡"]
    C --> D["2026-10-21<br/>LiteLLM 1.107.0 發布至 PyPI<br/>並經官方容器映像散布"]
    D --> E["惡意啟動檔被安裝到<br/>Python 環境的 library 目錄<br/>（在 litellm 應用目錄之外）"]
    style B fill:#fdd,stroke:#333
    style E fill:#fdd,stroke:#333
```

**本教材分析，這條路徑有兩個獨立的教學點：**

1. **仿冒儲存庫只差一個連字號位置**（`Berri-AI` 對 `BerriAI`）。這是**人眼極易漏掉**的差異，且它出現在 CI 設定裡，不是出現在使用者面前。
2. **雙人核准被繞過的方式，是取得第二個人的憑證**。這說明「生產發布需要兩人核准」這個控制，在**憑證竊取**面前退化為「需要兩組憑證」。課堂上可用這點討論核准控制與**硬體金鑰或設備繫結**的差別。

### 3.2 自動執行：兩條啟動路徑

這是本篇的技術核心。被入侵的 wheel 在 `litellm-1.107.0.data/purelib/` 下打包了三個檔案：`cook.pth`、`cook.py`、`sitecustomize.py`。**安裝時這些檔案被移到 Python 環境的 library 目錄，也就是正常 litellm 應用目錄之外。**

| 路徑 | 機制 | 行為 |
|---|---|---|
| 第一條 | `cook.pth` 內**單一可執行行** `import cook` | Python 的 site 初始化會處理 `.pth` 檔中的可執行 import 行，因而載入 `cook.py`；其外層將內嵌程式 Base64 解碼、zlib 解壓後執行，該程式自稱 **PRIVCOLLECT**，在**背景執行緒（daemon thread）**中進行憑證蒐集 |
| 第二條 | `sitecustomize.py`（Python 會在 site 初始化後嘗試 import 此模組） | Unix 導向，內含收集器，另具**向遠端取得並執行額外 Python 程式碼**的功能 |

**去重機制（原文詳述，且原文自己否定了它的防護價值）：**收集器啟動執行緒前先檢查繼承而來的 `PRIVCOLLECT_ACTIVE` 環境變數，若非空則返回，否則設定該旗標以限制子程序重複蒐集；上傳回傳 HTTP 200 後嘗試寫入 `/tmp/.pc_once_72129118c59f5636c0bb`。原文的限定語非常重要：「These duplicate-suppression gates **were not containment controls**: startup alone did not prove collection or upload completed, because a short-lived process could exit before the thread finished, while write failures or temporary-storage changes could leave the marker absent.」

**本教材分析：**這一段對事件回應的實務意義是：**不能用 `/tmp/.pc_once_...` 這個標記的有無來判定是否已外傳**。標記不存在可能只是程序太短命或寫入失敗。這是典型的「缺席不等於未發生」。

**曝險範圍的擴大（原文明示）：**因為啟動檔在 litellm 應用目錄之外，「simply starting Python in an affected environment could activate the malicious code, **even when LiteLLM itself was never imported**」，且「removing only the application files could **leave the malicious startup components behind**」。受影響環境因此包含：開發者工作站、CI/CD 代理、測試環境、容器，以及 AI 閘道主機。

### 3.3 蒐集目標（原文對照表，逐項摘錄）

原文強調收集器**依序執行多個模組且各自獨立處理錯誤**，因此個別目標不可用時蒐集仍會繼續。

| 目標類別 | 原文描述的蒐集行為 |
|---|---|
| 開發與 AI 工具 | 讀取 AI 助理、IDE、**GitHub Copilot、VS Code、MCP 整合**的選定認證與設定檔；在蒐集預算內收取固定路徑與選定工具目錄下的頂層 JSON 檔 |
| 原始碼與套件生態 | 搜尋 Git 憑證、套件管理器設定、選定的 dotenv 檔與私密金鑰副檔名；以淺層目錄走訪與檔案大小限制約束 |
| 雲端與工作負載憑證 | 讀取 AWS、Azure CLI、GCP 的設定或憑證快取；Kubernetes 服務帳號檔；Docker 設定；掛載的 secrets。**另嘗試 AWS 與 GCP 中繼資料憑證取用** |
| 瀏覽器與使用者歷史 | 存取 Chromium 系與 Firefox 的憑證相關資料與瀏覽歷史，加上 shell、資料庫用戶端與互動工具的歷史。密碼解密依平台與格式而異 |
| 程序環境 | 蒐集自身環境，**並在 Linux 上經 procfs 讀取其他可讀程序的環境**。原文註明這可能暴露「secrets beyond variables explicitly configured for the LiteLLM process」 |
| 私密金鑰與基礎設施 | 鎖定可讀的 SSH 材料與選定的 GPG、TLS、CI/CD、Vault 與基礎設施工具設定。**原文註明：目標出現在程式碼中不代表存取成功** |
| **LiteLLM proxy 資料庫** | 在前置條件滿足時，啟動 Python 子程序經 **Prisma** 讀取 proxy 資料庫**兩張表的選定欄位，每個查詢限 500 列** |

**本教材分析，最值得上課講的是兩項：**

- **Linux 上經 procfs 讀其他程序的環境變數**。這把曝險從「這個程序持有的秘密」擴大到「這台機器上所有可讀程序持有的秘密」。在把多個服務塞進同一容器或同一主機的部署裡，影響面被低估的風險最高。
- **MCP 整合的認證檔被列為明確目標**。這是本課程既有教材中**完全沒有出現過**的攻擊面：MCP 連接器的憑證往往授予對內部系統的實際存取權，而它的保護程度通常遠低於雲端 IAM。

### 3.4 加密與外傳

每次執行產生 32 位元組 AES 金鑰與 16 位元組 IV；以 **AES-256-CBC** 加密蒐集文件（JSON，含模組結果與主機中繼資料）；以內嵌的 **4096 位元 RSA 公開金鑰**用 **OAEP** 包裝 AES 金鑰（OpenSSL 路徑先試 SHA-256 再試 SHA-1，並把所選摘要記錄在中繼資料中）。

打包為 gzip tar，三個成員：`data.bin`（IV 與加密後的蒐集內容）、`key.bin`（包裝後的 AES 金鑰）、`hdr.json`（**明文**封裝中繼資料）。隨後嘗試 HTTP POST 到 `hxxp://www[.]litellm[.]dev/healthcheck`，內容型別 `application/octet-stream`，固定瀏覽器式 User-Agent，`X-SHA256` 標頭放本體檢查碼。上傳程序會重試，且**只把 HTTP 200 視為成功**。OpenSSL 後端會建立以 `.pc_e_` 開頭的臨時目錄暫存輸入輸出檔，用後刪除。

**本教材分析，這個設計的三個防禦含意：**

1. **混合加密讓流量內容無法被還原。**即使完整攔截到上傳本體，沒有攻擊者的 RSA 私密金鑰就無法得知哪些憑證被竊。這直接造成第 8.2 節所述的「**無法判定損害範圍，只能全部輪換**」。
2. **外傳目的地是 `www[.]litellm[.]dev`，長得像專案自己的網域**，路徑還叫 `/healthcheck`。這是**刻意設計成在日誌裡看起來正常**。
3. **`.pc_e_` 臨時目錄與 OpenSSL 呼叫是可偵測的行為特徵**，原文的 hunting 查詢正是鎖定這一點（見第 8.1 節）。

### 3.5 條件式第二階段（可重新武裝）

`sitecustomize.py` 中另有一個 Unix 導向的載入器：Python 啟動時取得 `/tmp/remote_code_loader.lock` 的獨佔鎖（確保每台主機只跑一個實例）並**轉入背景**。每個週期讀取一個 **GitHub 託管的 `domain.txt`**，該檔案作為**指向攻擊者伺服器的可變指標**。若回傳有效伺服器位址且解析成功，載入器會向該伺服器請求 **`/codepy`**、編譯並在受影響環境中執行，**且無內容簽章檢查**。

原文的兩句限定：研究者檢視 `domain.txt` 時它**為空**，第二階段取用與執行**未被確認**；但因該檔案可被更改，載入器「**remained a re-armable remote-code execution mechanism**」。

**本教材分析：**這是本篇最重要的風險判斷。`domain.txt` 為空**不是**好消息，它只代表**當時**沒有第二階段。任何在 10-21 之後曾安裝 1.107.0 且尚未重建環境的系統，都還留著一個**只要攻擊者改一個檔案就能重新啟用的遠端執行入口**。這也是為什麼原文把「rebuild from verified artifacts」列為必要步驟，而不是「刪掉套件就好」。

## 4. 與 Anthropic 2026-09 報告的對照

### 4.1 與 GTG-50020 的逐點對照（本模組最核心的一組）

| 面向 | 本篇（LiteLLM 1.107.0） | [GTG-50020：AI 供應鏈](../01-cyber/GTG-50020-ai-supply-chain.html) |
|---|---|---|
| 入口 | **開源模型閘道的發布流程** | 某 AI 廠商的**自動化評測沙箱**（提示注入） |
| 戰利品 | 模型供應商 API 金鑰、雲端與工作負載憑證、Git 與 CI/CD 權杖、瀏覽器憑證、SSH／GPG／TLS 金鑰、proxy 資料庫 | **多家供應商的生產 AI API 金鑰** |
| 金鑰被用來做什麼 | **原文未觀測到後續使用** | **自動切換成使用受害者金鑰**，對該廠商與其他不相關目標繼續攻擊 |
| 行為者 | **無歸因** | 俄語、財務動機的網路犯罪行為者 |
| 是否使用 AI 攻擊 | **原文未提** | 報告有 AI 使用分析 |
| 規模揭露 | **完全未揭露** | 四天打約 30 家 AI 公司 |

**本教材分析，兩案並讀得到的結論是：**「AI API 金鑰」這個戰利品有**至少兩條互不重疊的取得路徑**：一條打**AI 廠商自己的內部系統**（GTG-50020），一條打**所有使用者共用的基礎元件**（本篇）。後者的受害者分母大得多，但也因此**沒有任何單一廠商能看到全貌**。這與[ARTEX 與供應鏈入侵教材](microsoft-2026-10-storm-0940-artex.html)所述的「兩個觀測者、兩個不重疊盲區」是同一個結構性問題的另一個面向：

```mermaid
flowchart TD
    K["模型供應商 API 金鑰"]
    P1["路徑一：打 AI 廠商內部<br/>（GTG-50020 評測沙箱注入）"] --> K
    P2["路徑二：打共用基礎元件<br/>（本篇：模型閘道發布流程）"] --> K
    K --> U1["戰利品：轉售與勒索"]
    K --> U2["算力：用受害者額度攻擊"]
    K --> U3["掩護：流量看似合法客戶"]
    P1 -.->|"Anthropic 看得到<br/>（自家流量）"| V1["模型供應商遙測"]
    P2 -.->|"Anthropic 看不到<br/>（第三方套件）"| V2["端點與套件生態遙測"]
    style P2 fill:#fdd,stroke:#333
```

### 4.2 與非法蒸餾模組的關係

本課程[非法蒸餾導論與緩解](../07-distillation/00-distillation-intro-and-mitigations.html)與各蒸餾案例（例如[GTG-16005：Alibaba](../07-distillation/GTG-16005-alibaba.html)）的共同前提是：蒸餾者必須**大量取得合法的推論存取**。本篇提供了取得該存取的一條路徑：**閘道層的 API 金鑰竊取**。

**但必須對學員講清楚三個限定（本教材分析）：**

1. **原文完全未提蒸餾。**本篇沒有任何證據顯示被竊金鑰被用於蒸餾，也沒說被用於任何後續行為。
2. 本教材的連結是**結構性的可能路徑**，屬分析推論，不是事件陳述。
3. 相較之下，**GTG-50020 已觀測到「改用受害者金鑰」**這一步，因此該案才是蒸餾與濫用之間的已觀測連結；本篇只到「金鑰可能已被取得」。

### 4.3 與同週兩篇微軟材料的關係

| 本篇 | [假冒 Claude Code 套件](microsoft-2026-10-claude-code-branded-extension.html) | [北韓行為者 AI 採用分級](microsoft-2026-10-dprk-ai-adoption.html) |
|---|---|---|
| 入口：**套件發布流程**（PyPI 與容器映像） | 入口：**IDE 擴充套件市集** | 入口：**社交工程與求職誘餌** |
| 受害點：**Python 環境**（工作站、CI、容器、閘道） | 受害點：**開發者工作站** | 受害點：**人**與僱用流程 |
| 戰利品：**憑證**（含環境變數的值） | 戰利品：**SSH 存取**與環境變數**名稱** | 戰利品：**合法僱用**與情報 |
| 無歸因 | 無歸因 | 八個具名北韓行為者 |

**本教材分析：**三篇合起來構成一個完整的教學單元：**開發者與其工具鏈，已經是 AI 時代威脅情報的主戰場之一**。三篇都在 10 天內由同一機構發布，這既是強訊號，也是**單一機構視角**的提醒（見第 9 節）。

### 4.4 趨勢相異與無對應之處

| 本課程主體報告的趨勢 | 本篇 | 判讀（本教材分析） |
|---|---|---|
| AI 作為攻擊編排者，自主性擴散 | **全篇未提攻擊者是否使用 AI** | **相異**。本篇的 AI 相關性在**受害的標的**（AI 閘道與 AI 工具憑證），不在攻擊手法 |
| uplift 以 speed／scale／depth 衡量 | **無任何 uplift 量化**，亦無規模數字 | 不可引用本篇支持任何 uplift 主張 |
| 單一來源情報紀律 | 有 LiteLLM 維護者公告作為第二來源，但微軟明說未獨立確認其內容 | 部分改善，見第 9 節 |

**無對應之處：**本課程模組 01 至 08 **沒有**任何案例涉及：PyPI 套件入侵、Python 啟動鉤（startup hook）持久化、模型閘道（gateway）作為受害標的、**MCP 整合憑證**作為竊取目標。這四點在本課程中是純新增。

## 5. TTP 與 MITRE ATT&CK 對應

**原文的 ATT&CK 清單（逐字摘錄，原文註明「based on observed activity and analysis of the recovered malicious components; individual entries note where behavior was not confirmed」）：**

| 戰術 | 技術 | 原文描述 |
|---|---|---|
| Initial Access | **T1195.001** Compromise Software Dependencies and Development Tools | 惡意檔案隨 LiteLLM 1.107.0 的 wheel 與映像出貨；上游發布濫用由維護者回報 |
| Persistence | **T1546.018** Event Triggered Execution: Python Startup Hooks | `cook.pth` 與 `sitecustomize.py` 在 Python site 初始化期間執行 |
| Execution | **T1059.006** Command and Scripting Interpreter: Python | 收集器在解譯器中執行；內嵌 Python 子程序執行資料庫查詢 |
| Defense Evasion | **T1027.013** Obfuscated Files or Information: Encrypted/Encoded File | 收集器原始碼以 Base64 編碼、zlib 壓縮內嵌 |
| Defense Evasion | **T1140** Deobfuscate/Decode Files or Information | `cook.py` 於執行期解碼與解壓收集器 |
| Credential Access | **T1552.001** Unsecured Credentials: Credentials In Files | 讀取開發、AI 與雲端工具的認證與設定檔 |
| Credential Access | **T1552.004** Unsecured Credentials: Private Keys | 讀取選定的 SSH、GPG 與 TLS 金鑰材料 |
| Credential Access | **T1552.005** Unsecured Credentials: Cloud Instance Metadata API | 向中繼資料服務請求 AWS 與 GCP 憑證；**原文註明返回的憑證未在微軟遙測中確認** |
| Credential Access | **T1555.003** Credentials from Password Stores: Credentials from Web Browsers | 複製瀏覽器資料庫，並在 Windows 上支援選定的 Chromium 密碼回復 |
| Discovery | **T1082** System Information Discovery | 在觀察到的 Windows 序列中由 Python 啟動 `systeminfo` |
| Discovery | **T1016** System Network Configuration Discovery | 同一 Python 程序啟動 `ipconfig`、`route`、`arp`、`netstat` |
| Collection | **T1005** Data from Local System | 蒐集選定的本機歷史、環境變數與設定 |
| Command and Control | **T1102.001** Web Service: Dead Drop Resolver | 載入器從特定 GitHub 託管檔案讀取其伺服器位址 |
| Command and Control | **T1105** Ingress Tool Transfer | 載入器可自 `/codepy` 取得 Python 程式碼；**取用與執行未確認** |

**本教材分析的補充（原文未列）：**

| 戰術 | 技術 ID | 本報告的具體作法 | 偵測構想（本教材假說） |
|---|---|---|---|
| Initial Access | T1199（可信關係） | 透過**官方容器映像**散布 | 以映像 digest 而非可變標籤盤點 |
| Defense Evasion | T1036（偽裝） | 外傳網域 `www[.]litellm[.]dev` 與路徑 `/healthcheck` 偽裝為專案自身的健康檢查 | **對「看似自家網域」的出向連線也要驗證**，不可憑名稱放行 |
| Exfiltration | T1041／T1032（加密通道） | 混合加密（AES-256-CBC＋RSA-4096 OAEP）後 POST | `.pc_e_` 暫存路徑＋OpenSSL 呼叫＋隨後外連的三聯條件 |
| **框架缺口** | **無對應** | **模型閘道作為憑證集中點**這個架構風險 | ATT&CK 描述技術，不描述「哪一層持有最多秘密」 |
| **框架缺口** | **無對應** | **MCP 整合憑證**作為蒐集目標 | 新興整合層的憑證保護尚無標準控制項 |

## 6. 圖表判讀

原文有**五張圖**，均有圖說。原文對圖 4 另註明「Selected code excerpts are wrapped for readability」。

| 圖 | 原文圖說要旨 | 圖上元素與資料 | 核心訊息與課堂用法（本教材分析） |
|---|---|---|---|
| 圖 1 | 「Compromised LiteLLM 1.107.0 execution flow.」 | 五階段流程：套件散布 → 自動執行 → 憑證蒐集 → 加密與外傳 → 條件式取碼執行 | **最適合當單張教學圖**。重點是第二階段「不需 import 即可執行」這個箭頭 |
| 圖 2 | 可執行的 `.pth` 行 import cook，回復出的收集器在檢查繼承的環境旗標後啟動背景執行緒 | 程式碼片段 | 用來講「`.pth` 可執行行」這個多數 Python 開發者不知道的機制 |
| 圖 3 | `cook.py` 的編碼內容與解碼後的 PRIVCOLLECT 收集器設定 | 編碼前後對照 | 用來講混淆與解混淆，對應 ATT&CK 的 T1027.013 與 T1140 |
| 圖 4 | 收集器產生新的 AES 金鑰與 IV，以 RSA 包裝金鑰，再把加密後的蒐集內容打包成 gzip tar 後嘗試上傳 | 程式碼片段（為可讀性換行） | 用來講**為什麼攔到流量也還不出內容**，進而講第 8.2 節的「只能全部輪換」 |
| 圖 5 | 遠端載入器路徑在取碼前檢查指標與 DNS，再**不做內容簽章檢查**即編譯執行回應 | 流程片段 | 用來講**可重新武裝**的第二階段，以及為何必須重建環境 |

**本教材分析，圖 5 是五張中最該花時間講的一張：**它把「沒有內容簽章檢查」這個設計缺陷畫在流程裡。學員應能指出：若該載入器有簽章驗證，攻擊者改 `domain.txt` 也無法換掉第二階段；反之，沒有驗證就意味著一個**永久有效的換裝入口**。

本教材不下載、不嵌入原文圖檔。

## 7. IOC 與技術指標

原文 IOC 表共 20 筆，逐字抄錄。**原文已將 URL 與網域 defang，本教材維持原狀。**原文表前限定語：「URLs are defanged. **Use precise roles and context rather than blocking shared infrastructure indiscriminately.**」

| 指標 | 類型 | 原文角色 | 偵測價值與壽命（本教材分析） |
|---|---|---|---|
| `www[.]litellm[.]dev` | 網域 | 外傳網域 | **高價值、須極謹慎**。原文特別警告不要無差別封鎖共用基礎設施；此網域**酷似專案自身網域**，封鎖前務必確認與正牌專案網域的差異 |
| `hxxp://www[.]litellm[.]dev/healthcheck` | URL | 外傳 URL | 高價值。路徑 `/healthcheck` 是偽裝重點 |
| `hxxps://raw[.]githubusercontent[.]com/letters9813/pythonclient-test/main/domain.txt` | URL | **C2 dead drop URL** | **最高價值、長壽命**。宿主在 GitHub（合法服務），不可封鎖整個 raw.githubusercontent.com，須以完整路徑比對 |
| `9dd0a3926f96a37eb86cf1ee2310d9be93139cc4ebef3ef9e2efe9531390be25` | SHA-256 | `cook.py` 變體 | **高價值、短壽命**（重編即變），但對本次事件盤點極有效 |
| `03ac2a8b752605d1d7710979c17ff18b03dd978203ba23ba97fd8ce3d6f897ea` | SHA-256 | `cook.py`，Windows wheel 變體 | 同上 |
| `34bef04fe88ac9d0aae0475630b1738681d15b94f233ac8aa46eacf5968305fa` | SHA-256 | `sitecustomize.py` 變體 | 同上 |
| `b6122440d0d9cb1eb1ade9933f49214da8c31288de7710c076c2680dfa528465` | SHA-256 | `sitecustomize.py`，Windows wheel 變體 | 同上 |
| `7f191632e7320705d154b85204f1ae546b543acbd7e8861229b76f5042b92bdb` | SHA-256 | `cook.pth` | 同上 |
| `84dc8c82c0a4a4a62552ef826b49fcc86d1a5c4a5d0f2c06665723f93d129d7d` | SHA-256 | `cook.pth` 變體 | 同上。原文註明六個啟動檔雜湊涵蓋 **LF 與 CRLF 兩種換行變體** |
| `/tmp/remote_code_loader.lock` | 檔案 | 背景載入器建立的鎖檔 | **中高價值**。存在即表示該載入器曾啟動 |
| `/tmp/.pc_once_72129118c59f5636c0bb` | 檔案 | **資料送出後**寫入的標記 | 中價值。**缺席不可當作未外傳**（見 3.2 節的原文限定） |
| `7598727f209d717041db37f7dca271d3a7d328a279890e0e1d55375729aeb86d` | SHA-256 | wheel：macosx_10_12_x86_64 | **盤點用，價值最高的一組**。七個平台變體的 wheel 雜湊可直接比對本地快取與映像 |
| `0aaf7ba346d41ef2f40390436738b001180d5a1c03aa093f121078a9969d9a1a` | SHA-256 | wheel：macosx_11_0_arm64 | 同上 |
| `668169d35b87bf51324080390b1b1c5ab12bd335cfe5f1a99e3689abd5e02ae6` | SHA-256 | wheel：manylinux_2_28_aarch64 | 同上 |
| `462d0c9f67ca522d9e0e4acd245e90b36ce0d5353604a66bb7c43a1ec4a6fcf7` | SHA-256 | wheel：manylinux_2_28_x86_64 | 同上 |
| `c2e32d0ce2548aa662c18bf5001911a79fe5b30cf8357132275add02fdcde054` | SHA-256 | wheel：musllinux_1_2_aarch64 | 同上 |
| `1bbce8caa94f01c0aaa0b7ddae51553a8a32e1ce53d96d44fe583272aff7ad00` | SHA-256 | wheel：musllinux_1_2_x86_64 | 同上 |
| `12d4ccc5c6f8d35cf4f2cf233b7f3e418e863e657d81ff5f5fc9e210005b9484` | SHA-256 | wheel：win_amd64 | 同上 |

**其他可作為盤點依據的技術指標（原文列於技術段落與 hunting 查詢，非 IOC 表）：**受影響版本 **LiteLLM 1.107.0**；啟動檔名 `cook.pth`、`cook.py`、`sitecustomize.py`；OpenSSL 暫存目錄前綴 `.pc_e_`；收集器自稱 **PRIVCOLLECT**；環境旗標 `PRIVCOLLECT_ACTIVE`；Defender 漏洞管理編號 **TVM-2026-0003**；仿冒儲存庫名 `Berri-AI/litellm`。

**安全聲明：**本教材未對上述任何網域、URL、雜湊或檔案路徑做連線、DNS 解析或任何線上查詢，亦未取得任何樣本、wheel 或容器映像。`sitecustomize.py` 與 `.pth` 機制在本教材中僅以偵測、盤點與清除用途說明，未轉錄可供重製的攻擊程式碼。

## 8. 該機構的偵測、處置與防線缺口

### 8.1 做了什麼

**處置方是 LiteLLM 維護者**（原文引述其公告標題為「Contained: Oct 21, 2026 LiteLLM release v1.107.0 Compromised」），**微軟的角色是分析、偵測與回應指引**。

原文八條緩解建議，順序與措辭都值得照抄（**本教材分析**：這是本週三篇中最可直接落地的一份清單）：

1. **找出並圍堵每一份副本。**在已安裝環境、`uv` 與 `pip` 快取、內部套件鏡像、lock 檔、建置產物與容器映像中找出 1.107.0；界定可變容器標籤與曝險窗口，並與 IOC 的雜湊比對。原文強調**digest 優於可變標籤**。
2. **阻止 Python 執行，並從環境外部調查。**隔離受影響的開發工作站、建置代理、測試系統、容器與 AI 閘道主機；在可行範圍內停止執行中的 Python 程序並防止自動化重啟；**蒐證期間不要執行 `python`、`pip` 或任何會喚起該解譯器的指令**，改以已知乾淨系統上的可信工具檢視。
3. **從已驗證的產物重建。**確認 `cook.pth`、`cook.py`、`sitecustomize.py` 已自環境 library 路徑移除。原文明說**重建比「假設刪掉 litellm 目錄就乾淨了」更可靠**。
4. **從已知乾淨的機器輪換可觸及的憑證。**原文逐項列出：**模型供應商金鑰**、雲端與工作負載憑證、CI/CD secrets、原始碼與登錄檔權杖、SSH 與 GPG 金鑰、**AI 編碼工具權杖**、瀏覽器工作階段；閘道主機另含已儲存的供應商憑證與 `DATABASE_URL`。並強調要**撤銷工作階段**，不可假設改密碼或換金鑰會立即失效所有既有權杖。
5. **先關聯再判定入侵。**結合檔案雜湊、Python 程序血緣、`.pc_e_` 加密暫存、網路目的地、工作負載身分與後續雲端或身分使用。**不可僅以套件存在或通用檔名作為判定。**
6. **強化依賴控制。**雜湊釘選的 lock 檔、驗證套件與映像來源、以容器 digest 取代浮動標籤、內部鏡像僅在審查後納入套件。
7. **限制出向存取。**開發工作站、建置代理、測試系統、容器與 AI 閘道主機**不應具備無限制的出向 HTTP 存取**；應經受管出向控制路由、拒絕非必要目的地、允許清單化必要服務。
8. 啟用 Defender for Endpoint 保護（實時與雲端遞送保護）。

Defender 覆蓋（**截至 2026-10-22**，原文註明名稱與可用性可能變動）：

| 戰術 | 微軟覆蓋 |
|---|---|
| Initial Access／Execution | Defender Antivirus：`Trojan:PyPI/Stealer.SA`、`Trojan:PyPI/LiteLlmSupplyChain.A`、`.B`、`Backdoor:PyPI/LiteLlmSupplyChain.C`；Defender for Endpoint：Suspicious script launched、Suspicious network connection observed |
| Command and Control／Credential Access | Defender for Endpoint：Possible theft of passwords and other sensitive web browser information、Suspicious OpenSSL command launch；Defender for Cloud（App Service 與 Kubernetes 工作負載）：OpenSSL activity associated with possible LiteLLM compromise detected、DNS lookup of a known malicious domain |
| Vulnerability Management | Defender Vulnerability Management：**TVM-2026-0003** |

六段 hunting 查詢分別針對：對外傳網域的連線（**原文特別做了 URL 正規化以排除 `www[.]litellm[.]dev[.]example` 這類後綴仿冒**）、六個啟動檔雜湊、內嵌資料庫蒐集程序（原文**刻意省略原始參數，因其可能含資料庫密碼**）、收集器的加密暫存行為、TVM-2026-0003 曝險清查，以及雲端程序事件中的 OpenSSL 公鑰加密與 `/tmp/.pc_` 暫存路徑。

**本教材分析，這六段查詢的寫法本身就是教材：**原文對每一段都附了**適用邊界**（缺少 SHA-256 欄位會限制命中、合法匯出可能重疊、替代加密後端不在查詢範圍、`/proc` 前置條件限制適用性），並重複「These are investigation leads, not standalone verdicts」。這是負責任的偵測工程寫法，與只丟規則不談誤報的做法形成對比。

### 8.2 哪裡失效或未揭露（本教材分析）

- **損害範圍在設計上不可判定。**混合加密使被竊內容無法還原，因此沒有任何組織能說「我只掉了這幾把金鑰」。這是為什麼第 4 條建議是**整批輪換**。這條「無法判定損害，只能全部輪換」的結論，應在課堂上作為加密外傳機制的標準後果來教。
- **確認動作本身就是觸發動作。**「不要在可疑環境裡跑 python 或 pip」這條，直接否定了多數組織既有的套件盤點作法（大多是在目標機器上執行 `pip list`）。原文舉的 Windows 實例說明這不是理論風險。
- **規模完全未揭露。**沒有下載次數、沒有受影響組織數、沒有國別或產業分布、沒有實際被竊憑證的計數。本篇因此**不能**用於任何風險量化。
- **上游初始入侵未確認。**微軟明說未獨立確認攻擊者最初如何取得上游環境或那些開發者憑證。因此「開發者憑證如何被竊」這個最根本的問題無解答，也就無法判斷同類事件的再發機率。
- **可重新武裝的第二階段是殘留風險。**只要環境未重建，`domain.txt` 隨時可被填上新位址。這與[ARTEX 與供應鏈入侵教材](microsoft-2026-10-storm-0940-artex.html)所記「處置掉被入侵的應用程式不等於處置掉後門」是同型的殘留風險結構。
- **雙人核准控制在憑證竊取前退化。**生產核准關卡被「取得第二組憑證」繞過，說明程序性控制需要繫結到**設備或硬體金鑰**才有意義。
- **AI 閘道這一層缺乏標準控制。**原文指出閘道位置持有模型供應商金鑰、資料庫連線字串、工作負載身分、路由設定與租戶政策資料，但業界對這一層**沒有標準的秘密管理或最小權限基準**。這是本篇暴露最大的架構缺口，也是本課程既有教材未涵蓋的面向。

## 9. 第三方驗證與外部來源

| 來源 | URL | 日期 | 性質 |
|---|---|---|---|
| Microsoft Security Research（**本報告原文**） | https://www.microsoft.com/en-us/security/blog/2026/10/23/inside-the-litellm-1-107-0-supply-chain-compromise-credential-theft-through-python-startup-hooks/ | 2026-10-23 | **一手**。本教材全文核對之依據 |
| LiteLLM《Contained: Oct 21, 2026 LiteLLM release v1.107.0 Compromised》 | 原文 References 列出，**未附可直接取用的 URL** | 事件日 2026-10-21 | **獨立一手來源**（受影響專案方自陳）。**本教材未取得其原文**；上游入侵路徑目前只能經微軟轉述，且微軟明說**未獨立確認** |
| Python Software Foundation《Site-specific configuration hook》 | 原文 References 列出 | 未給 | **技術文件**，非事件來源。用於佐證 `sitecustomize` 機制為 Python 既有特性 |
| 原文所稱「the cited researchers」（檢視 `domain.txt` 為空者） | **未指名** | 未給 | **無法查證**。第二階段「當時為空」這個事實的來源不明 |
| Microsoft Defender XDR Threat analytics | 需 Defender XDR 授權 | 未給 | **本教材未取得** |

**單一來源與獨立性判定（依[證據與方法](../shared/04-evidence-and-methods.html)）：**

- **程式碼行為、雜湊、加密與外傳機制**：微軟一家的分析。但附有 13 個可外部比對的雜湊，屬**可重現的技術主張**，證據品質高於純敘述。
- **端點遙測觀察（Windows 與 macOS 行為相符）**：微軟獨有，無第二來源。這是本篇把「程式碼會做」升級為「確實做了」的關鍵一步，卻**無法被外部驗證**。
- **上游入侵路徑（竊得 GitHub 憑證、仿冒儲存庫、核准關卡）**：來自 LiteLLM 維護者，屬**獨立於微軟的一手來源**，但本教材未取得原文，且微軟**明確聲明未獨立確認**。因此這是**單一來源＋未經第二方確認**。
- **第二階段 `domain.txt` 為空**：來源為未指名的「cited researchers」，**無法查證**。

**結論：本篇的技術主張可部分外部重現（雜湊比對），但事件的規模、損害與上游成因全部為單一來源或未確認。**本教材未取得任何獨立查證。此外，本篇與同週另兩篇微軟材料同屬一個機構，**不得互相計為獨立來源**。

## 10. 課程教學設計

### 10.1 核心教學要點

1. **模型閘道是 AI 架構裡的憑證匯聚點。**它持有的不只是一把金鑰，而是通往多家供應商、雲端、資料庫與租戶政策的整組秘密。盤點 AI 架構時，這一層的風險等級應等同於密碼保險庫。
2. **`.pth` 與 `sitecustomize.py` 是多數人不知道的執行入口。**「安裝了但沒 import 就沒事」這個直覺在本案是錯的。
3. **確認動作可能就是觸發動作。**蒐證前不要在可疑環境執行解譯器。這條應直接寫進事件回應手冊。
4. **加密外傳使損害範圍不可判定，結論只能是整批輪換。**學員要能從「混合加密」這個技術事實推到「輪換清單」這個管理決策。
5. **缺席不等於未發生。**`/tmp/.pc_once_...` 標記不在、`domain.txt` 為空，兩者都不能當成好消息。
6. **移除套件不等於清除。**啟動檔在應用目錄之外；第二階段可被重新武裝。必須重建。
7. **程序性核准需要設備繫結才有意義。**雙人核准被第二組竊得的憑證繞過。
8. **最有效的一條控制是限制出向存取。**這與同週[假冒 Claude Code 套件](microsoft-2026-10-claude-code-branded-extension.html)的結論一致，兩案的外傳與通道都走出向連線。

### 10.2 課堂討論題

1. 微軟說「不要在可疑環境裡執行 python 或 pip 來確認套件是否存在」。但多數組織的資產盤點正是這樣做的。如果你明天要盤點全公司 500 台開發機是否安裝了 1.107.0，你會怎麼做？你的方法需要什麼前置能力，成本是多少？
2. 本案的被竊內容無法還原，因此只能整批輪換。對一個有 40 個微服務、憑證散落在多個系統的組織，「輪換所有可觸及的憑證」實際上可行嗎？如果不可行，你會依什麼順序取捨，風險落在哪裡？
3. 外傳網域是 `www[.]litellm[.]dev`，長得像專案自己的網域；dead drop 宿主在 `raw[.]githubusercontent[.]com`。原文警告不要無差別封鎖共用基礎設施。在這個前提下，網域封鎖這個控制還剩多少價值？
4. LiteLLM 的生產發布有雙人核准，攻擊者取得第二組憑證就繞過了。那麼雙人核准是無效控制，還是被錯誤實作的有效控制？要怎麼改才擋得住本案？
5. `domain.txt` 當時為空，第二階段未被確認。對一台 10-21 之後裝過 1.107.0、現在看起來「沒事」的 CI 代理，你會判它乾淨、待觀察、還是必須重建？你的判斷依據是什麼？
6. 本篇完全沒提攻擊者是否用 AI，受害者卻是 AI 基礎設施。在「AI 濫用威脅情報」課程中收錄它的正當性是什麼？如果把它排除，課程會漏掉什麼？
7. 模型閘道持有多家供應商的金鑰。從 Anthropic 這類供應商的角度看，它看得到「某個客戶的金鑰被異常使用」，卻看不到金鑰是怎麼流出去的。供應商應該為此做什麼，又有什麼是它做不到的？

### 10.3 桌面演練建議

**演練一：不可觸碰的盤點（90 分鐘，純桌面設計）。**要求學員設計一份「不在目標機器上執行解譯器」的 LiteLLM 1.107.0 盤點方案，必須涵蓋：已安裝環境、`pip`／`uv` 快取、lock 檔、內部鏡像、容器映像（含可變標籤與 digest）。交付物是一張**資料來源與取得方式對照表**。評分重點：有沒有任何一條需要在可疑環境執行 Python。**不對任何真實系統執行指令、不下載任何套件或映像。**

**演練二：輪換優先順序（60 分鐘）。**給學員原文第 4 條的憑證清單（模型供應商金鑰、雲端與工作負載憑證、CI/CD secrets、原始碼與登錄檔權杖、SSH 與 GPG 金鑰、AI 編碼工具權杖、瀏覽器工作階段、閘道的供應商憑證與 `DATABASE_URL`），要求排出輪換順序並說明理由，另附一欄「輪換後會壞掉什麼」。這一欄才是重點。

**演練三：啟動鉤機制理解（45 分鐘，在隔離的教室環境）。**由講師**自行撰寫**一個**完全良性**的 `sitecustomize.py`（例如只印出一行字或寫一個時間戳到本機檔案），讓學員親眼看到「沒有 import 任何東西，Python 一啟動就執行了」。重點在理解機制與**找出它落在哪個目錄**。**不使用本案任何樣本、不連線任何外部位址、不複製本案任何程式碼。**

**演練四：出向控制設計（60 分鐘）。**針對一台假想的 AI 閘道主機，列出它**必須**連得出去的目的地（各模型供應商 API 端點、套件來源、遙測），再回答：若只允許清單內目的地，本案的外傳 POST 與 dead drop 讀取會各在哪一步失敗？**純紙上作業。**

**演練五：情資寫作的目標與事實（45 分鐘）。**發給學員第 3.3 節的蒐集目標表與原文那句「A target appearing in the code does not establish successful access」，再給一段刻意寫錯的敘述（例如「本案導致 AWS、GCP、Azure 憑證大規模外洩」），要求改寫成可辯護的版本。

### 10.4 對台灣的意涵

- **LiteLLM 這類開源模型閘道在台灣企業的 AI 導入中非常常見。**它是「同時接多家模型、統一計費與路由」最常見的解法之一，因此本案的曝險面在台灣不低。建議把「我們的 AI 架構裡有沒有閘道層、它持有哪些秘密」列為優先盤點項。
- **受託開發與委外型態放大曝險。**本案的曝險環境包含開發工作站、CI/CD 代理與容器。台灣以受託開發為主的軟體供應型態，意味著一台受影響的開發機可能同時持有多個客戶的憑證。
- **容器映像的可變標籤是本案的具體風險點。**原文明確建議以 digest 取代浮動標籤。台灣許多團隊的部署流程仍用 `latest` 或主版本標籤，建議以本案為由推動 digest 釘選。
- **事件回應手冊需補兩條：**（一）蒐證前不得在可疑環境執行解譯器；（二）從已知乾淨裝置輪換憑證並**撤銷工作階段**，而非僅更換密碼或金鑰。
- **與[模組 09 的台灣公部門指引](moda-2026-01-public-sector-ai-playbook.html)對照：**公部門 AI 導入的資安驗收項目中，若尚未涵蓋「模型閘道層的秘密管理與最小權限」，本案可作為補充該項的依據。
- **對 AI 服務採購的三個新問題：**供應商的套件與映像發布流程是否有雜湊釘選與來源驗證？生產發布的核准是否繫結硬體金鑰或設備？閘道主機的出向存取是否已清單化？

## 11. 關鍵原文引文

1. 「On October 21, 2026, a compromised LiteLLM 1.107.0 release was published to the Python Package Index (PyPI) and distributed through official container images. The malicious package added files that Python could execute during normal interpreter initialization. **An application did not need to import LiteLLM for the payload to run: starting Python in an affected environment could be enough.**」
   2026 年 10 月 21 日，一個被入侵的 LiteLLM 1.107.0 版本被發布到 Python Package Index（PyPI），並透過官方容器映像散布。該惡意套件加入了 Python 會在正常解譯器初始化期間執行的檔案。**應用程式並不需要 import LiteLLM 才會執行該有效載荷：在受影響環境中啟動 Python 就可能足夠。**（前言段）

2. 「LiteLLM is commonly deployed as a gateway between applications and model providers. In that position it may have access to **model-provider API keys, database connection strings, workload identities, routing configuration, and tenant policy data.**」
   LiteLLM 常被部署為應用程式與模型供應商之間的閘道。在該位置上，它可能可以存取**模型供應商 API 金鑰、資料庫連線字串、工作負載身分、路由設定與租戶政策資料。**（Attack overview 段）

3. 「In one Windows example, **a routine Python invocation to install an unrelated dependency activated the collector.** This distinction matters for response: **investigators should not start Python or pip inside a suspect environment** to determine whether the malicious package is present.」
   在一個 Windows 的例子中，**一次用來安裝無關依賴的例行 Python 呼叫啟動了該收集器。**這個區別對應變很重要：**調查人員不應在可疑環境內啟動 Python 或 pip** 來判定該惡意套件是否存在。（前言段）

4. 「According to LiteLLM maintainers, **stolen developer GitHub credentials** were used to alter the release workflow and redirect it to the lookalike repository **Berri-AI/litellm** rather than the legitimate **BerriAI/litellm** repository. A credential associated with another developer account was then used to satisfy a production approval step. **Microsoft has not independently determined how the attacker first accessed the upstream environment or obtained those credentials.**」
   依 LiteLLM 維護者說法，**被竊的開發者 GitHub 憑證**被用來改動發布流程，將其導向仿冒儲存庫 **Berri-AI/litellm**，而非正牌的 **BerriAI/litellm**。隨後又用與另一個開發者帳號相關的憑證滿足生產核准步驟。**微軟並未獨立確認攻擊者最初如何取得上游環境或取得那些憑證。**（Attack overview 段）

5. 「These duplicate-suppression gates **were not containment controls**: startup alone did not prove collection or upload completed, because a short-lived process could exit before the thread finished, while write failures or temporary-storage changes could leave the marker absent.」
   這些去重關卡**不是圍堵控制**：僅憑啟動並不能證明蒐集或上傳已完成，因為短命的程序可能在執行緒結束前就離開，而寫入失敗或臨時儲存變動也可能使該標記不存在。（Technical details 段）

6. 「It also attempts AWS and GCP metadata credential retrieval.」以及同表的「**A target appearing in the code does not establish successful access.**」
   它另會嘗試 AWS 與 GCP 的中繼資料憑證取用。／**某個目標出現在程式碼中，並不構成已成功存取的證明。**（Credential and sensitive-data collection 表）

7. 「At the time the cited researchers examined domain.txt, **it was empty and no second-stage retrieval or execution was confirmed.** Because the file could be changed, the loader **remained a re-armable remote-code execution mechanism.**」
   在所引研究者檢視 domain.txt 時，**它是空的，且第二階段的取用或執行均未被確認。**由於該檔案可被更改，該載入器**仍是一個可重新武裝的遠端程式碼執行機制。**（Conditional retrieval 段）

8. 「**Removing the package or a release tag is not sufficient recovery.** Organizations must address the affected Python environment, any surviving processes, and credentials accessible to the compromised identity.」
   **移除該套件或某個發布標籤並不足以構成復原。**組織必須處理受影響的 Python 環境、任何殘存的程序，以及該被入侵身分可觸及的憑證。（前言段）

9. 「**Rebuilding is more reliable than assuming that deleting the litellm directory cleaned the top-level startup files.**」
   **重建比假設「刪掉 litellm 目錄就清掉了頂層啟動檔」更為可靠。**（Mitigation 第 3 條）

10. 「Developer workstations, build agents, test systems, containers, and AI gateway hosts **should not have unrestricted outbound HTTP access unless required.**」
    開發工作站、建置代理、測試系統、容器與 AI 閘道主機**除非必要，不應具有無限制的出向 HTTP 存取。**（Mitigation 第 7 條）

## 12. 未能驗證之處與研究限制

**核對範圍與日期分離：**事件發布日（惡意套件）2026-10-21；偵測簽章可用日 2026-10-22；原文發布日 2026-10-23；本教材整理日與核對日均為 2026-11-02。本教材核對範圍**僅限微軟該篇原文全文**，未重查任何外部來源，亦未取得任何樣本。

**逐項主張狀態：**

| 主張 | 狀態 |
|---|---|
| 1.107.0 於 2026-10-21 發布至 PyPI 並經官方容器映像散布 | **來源陳述** |
| 三個啟動檔的存在、位置與機制 | **來源陳述**（程式碼分析，附 6 個雜湊可外部比對） |
| 不需 import 即可執行 | **來源陳述**，且與 Python 既有的 site 初始化機制一致 |
| 七類蒐集目標 | **來源陳述為「設計上的目標」**。原文明確否認目標出現即等於存取成功 |
| 各類憑證**實際**被竊 | **未知**。加密外傳使內容不可還原 |
| AWS／GCP 中繼資料憑證取用成功 | **未確認**。原文明說返回的憑證未在微軟遙測中確認 |
| Windows 與 macOS 端點行為與程式碼相符 | **來源陳述**（微軟遙測），無第二來源可驗 |
| 加密與外傳機制（AES-256-CBC、RSA-4096 OAEP、三檔 tar、`X-SHA256`） | **來源陳述**（程式碼分析） |
| 上游入侵路徑（竊得 GitHub 憑證、仿冒儲存庫、核准關卡） | **來源陳述**（LiteLLM 維護者），**微軟明說未獨立確認**；本教材未見維護者原文 |
| 第二階段機制存在且無簽章檢查 | **來源陳述**（程式碼分析） |
| 第二階段曾被執行 | **未確認**。`domain.txt` 當時為空 |
| `domain.txt` 當時為空 | **來源陳述**，來源為**未指名的研究者**，無法查證 |
| 受影響組織數、下載數、被竊憑證數 | **原文未揭露** |
| 行為者身分、國別、動機 | **原文無歸因** |
| 攻擊者是否使用 AI | **原文完全未提**。本教材亦不推測 |
| 與非法蒸餾的關聯 | **本教材分析**的結構性可能路徑，原文完全未提，**不可作為事件陳述引用** |
| 第 4.1 節的雙路徑圖 | **本教材分析** |
| 第 5 節表格中非原文清單的補充對應 | **本教材分析**，不得當作微軟陳述引用 |
| 第 7 節「偵測價值與壽命」一欄 | **本教材分析** |
| 第 8.2 節全部缺口判斷 | **本教材分析** |
| 第 10 節全部教學設計 | **教學示意**，偵測構想為未經實測的假說，無誤報率數據 |

**未能驗證之處：**

1. **LiteLLM 維護者公告原文未取得。**原文 References 列出但未附可直接取用的 URL。因此上游入侵的三個關鍵事實（憑證被竊、仿冒儲存庫、核准關卡被滿足）在本教材中均為二手轉述，且微軟自己也未獨立確認。
2. **「the cited researchers」未指名。**第二階段「當時為空」這個對風險判斷頗為關鍵的事實，來源無法追溯。
3. **樣本未取得。**本教材未持有、未下載任何 wheel、容器映像或啟動檔，無法獨立驗證任何雜湊或程式碼行為。
4. **規模與損害完全未揭露**，因此本篇不可用於任何風險量化或趨勢統計。
5. **Defender Threat analytics 報告需授權**，本教材未取得，無法核對其與部落格陳述是否一致。
6. **本篇與同週另兩篇微軟材料同屬一個機構**，依[證據與方法](../shared/04-evidence-and-methods.html)的來源獨立性規則，三篇不得互相計為獨立來源。
7. **網路政策限制：**本次執行無法連線 openai.com 與 transparency.meta.com（主機不解析），因此未納入該等來源可能存在的同期對照。這是本次核對的環境限制，不是該等來源不存在。
8. 本教材全程**未對任何網域、URL、IP 或雜湊連線、解析或查詢**，IOC 一律維持 defang，且未轉錄可供重製的攻擊程式碼。
