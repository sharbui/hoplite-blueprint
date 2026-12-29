# Hoplite（盾衛）— AI 輔助主動防禦系統架構藍圖

[English](README.md) | [繁體中文](README.zh-TW.md)

> **架構想法與規格藍圖專案**  
> 本儲存庫刻意**只分享系統規劃書、防禦規則、安全護欄設計、前期準備清單與 AI 建置提示詞**，**不包含**實際上線程式碼或任何環境機敏資料。任何人都可以拿這份藍圖搭配自己的設備清單，交給 AI Coding Agent 或工程團隊，快速打造出一套專屬於自己環境的主動封鎖防禦系統。
> 這是個實現所有需求的年代, 亦可稱做程式碼編程寫手被AI快速取代的年代, 新的開發模式不在像過往, 需求者要等著程式完成, 送測, 再上線。開發員的角色可以不變, 但做法也一定要變。把想法或需求, 依不同環境, 隨時進行客制開發, 與開源(規格書開源)會是這個時代首先要學會的一件事。 
> 至於AI/LLM 可不可信, 那是下一個時代的問題, 現在只有一個選擇就是相信他, 不然工作或進步的腳步就會被停下來。

---

## 為什麼要這樣設計 Hoplite？

傳統防火牆與 WAF 每天產生成千上萬筆告警；如果寫死腳本「看到告警就自動封鎖」，遲早會誤封正常使用者、搜尋引擎爬蟲或行動電信 CGNAT。

**Hoplite** 的核心哲學是把 **「確定性程式護欄」** 與 **「AI 語意判讀」** 徹底分離：

- **程式握住煞車（確定性護欄）**：SHA-256 校驗雙白名單、保留／私有網段排除、異動防火牆前的地端 Write-Ahead 封鎖清單、非破壞性單筆追加／移出、寫後回讀驗證、群組最少保留 1 筆保護、HMAC 防偽審核按鈕、`/pause` 緊急煞車。**AI 永遠不持有任何防火牆寫入權限。**
- **AI 負責語意判讀（降低誤封）**：把 WAF 告警與後端 Web 日誌（5 分鐘觸發視窗＋1 小時行為摘要）合併判讀，輸出結構化 JSON，內建防提示詞注入、SPA 固定位元組假 200 識別、真假手機 UA 辨識與分區信心度門檻。
- **人類留在迴路中（ChatOps 閉環）**：透過 Telegram 推播證據與一鍵 **封鎖／忽略／撤銷** 按鈕，搭配 **5 分鐘無人回應自動封鎖**（僅高於信心門檻才自動執行），既保有人工覆核權，又不必 24 小時盯哨。
- **主動式 IoC 威脅情資狩獵**：透過三層漏斗把格式不一的 CSV/TXT 情資通報自動清洗成標準指標，一鍵跨查 WAF、Web、Syslog、Winlogbeat 日誌庫並直接附帶封鎖按鈕。

---

## 參考範例設備拓樸（Reference Example Stack）

本藍圖以一套真實的中型企業雙據點架構作為範例（所有整合層皆為可替換 Adapter，你可以自由替換成 Palo Alto、Cloudflare、pfSense、Splunk、Slack 或 Teams）：

| 層級 | 參考設備／軟體範例 | 扮演角色 |
|---|---|---|
| **總部邊界（HQ）** | FortiGate 201E（FortiOS X.X.X） | SSL VPN 閘道；雙路告警來源（Wazuh + Automation Stitch Webhook）與位址群組封鎖 |
| **機房邊界（IDC）** | FortiGate 300D（FortiOS X.X.X） | 對外 Web / API 邊界防火牆；單一 IP 與受控 `/24` 封鎖 |
| **網站應用防火牆** | Radware Alteon + AppWall | Inline WAF，透過 Syslog 即時傳送安全事件至 ELK |
| **SIEM / 日誌中心** | Wazuh + ELK Stack（Elasticsearch + Filebeat） | 集中收納 WAF、IIS/Nginx、Syslog 與 Winlogbeat 日誌 |
| **主動防禦主機** | Linux VM（Python 3.12 標準函式庫 + SQLite + `mmdblookup`） | 輕量常駐服務（記憶體約 25 MB，近乎零外部套件依賴） |
| **AI 判讀層** | OpenAI（`gpt-5.4-nano`，Structured Outputs） | 低成本、高速結構化 JSON 判讀（絕不直連防火牆） |
| **互動審核介面** | Telegram Bot（Long Polling + HMAC 防偽按鈕） | 告警審核、`/blocklist`、`/unblock`、`/pause`、`/ioc` |

---

## 文件導覽

### 系統規格與防禦設計（`docs/zh-TW/`）
1. **[01 — 前期準備與參考設備清單](docs/zh-TW/01-prerequisites-and-stack.md)**：上線前準備事項、最小權限帳號規劃、白名單完整性校驗（`SHA256SUMS`）、本地 GeoIP 與三級資產分級表。
2. **[02 — 系統架構、防禦規則與安全護欄](docs/zh-TW/02-architecture-and-rules.md)**：HQ SSL VPN 雙路防禦、IDC 六階段輪詢引擎（3a/3b/3c 觸發、10 分鐘觀察名單、歷史表、12 小時單 IP / 當日 `/24` / 已封鎖合併 `/24`、60 天 TTL 到期解封）、分區信心門檻與地端 Write-Ahead 封鎖清單。
3. **[03 — IoC 威脅情資狩獵流程](docs/zh-TW/03-ioc-threat-hunting.md)**：如何用三層漏斗處理雜亂不一的 CSV/TXT/群組通報，結合共享收件夾同步與多日誌庫一鍵狩獵。
4. **[04 — 資料表藍圖與維運操作手冊](docs/zh-TW/04-database-and-operations.md)**：SQLite 核心資料表結構、Telegram 人機協作體驗與三階段安全上線清單（`dry-run` → `notify-only` → `active`）。

### AI 建置與執行期提示詞（`prompts/zh-TW/`）
1. **[01 — 系統建置主提示詞](prompts/zh-TW/01-build-system-prompt.md)**：可直接複製貼給 AI Coding Agent（Claude Code / Antigravity / Cursor / Codex 等），一步步搭建屬於你自己的主動防禦系統。
2. **[02 — AI 日誌攻擊判讀 System Prompt](prompts/zh-TW/02-ai-analyst-system-prompt.md)**：經實戰打磨的去識別化判讀提示詞（含防提示詞注入、WAF 請求端 vs 回應端判別、SPA 假 200 辨識與信心度尺規）。
3. **[03 — AI IoC 情資去噪 System Prompt](prompts/zh-TW/03-ioc-refiner-system-prompt.md)**：從長篇情資文章中自動濾除良性參考連結與自動打標籤的結構化提示詞。

---

## 快速上手（如何使用這份藍圖）

1. 先閱讀 **[01 — 前期準備與參考設備清單](docs/zh-TW/01-prerequisites-and-stack.md)**，準備好你的白名單、唯讀日誌查詢金鑰、與獨立的防火牆封鎖群組。
2. 參考 **[02 — 系統架構與防禦規則](docs/zh-TW/02-architecture-and-rules.md)**，依自家業務特性調整門檻（例如本國／外國信心度門檻、5 分鐘自動封鎖、60 天 TTL）。
3. 打開 **[01 — 系統建置主提示詞](prompts/zh-TW/01-build-system-prompt.md)**，把方括號 `[...]` 內的範例替換成你的設備與路徑，連同 `docs/zh-TW/` 一起交給 AI 開始建置。
4. 務必依序分三階段上線：`dry-run`（只記稽核）→ `notify-only`（發通知由人工點擊封鎖）→ `active`（開啟逾時自動封鎖與 TTL 自動解封）。

---

## 授權條款

本藍圖採用 **[創用 CC 姓名標示 4.0 國際授權條款（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)** — 詳見 [LICENSE](LICENSE)。  
歡迎自由分享、改作，並以此藍圖建置你自己的主動防禦系統（包含企業內部與商業用途），**僅須保留原作者署名（`sharbui`）**。
