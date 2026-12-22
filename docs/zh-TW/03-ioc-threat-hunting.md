# 03 — IoC 威脅情資狩獵流程（三層漏斗設計）

[English](../../docs/en/03-ioc-threat-hunting.md) | [繁體中文](03-ioc-threat-hunting.md)

實務上威脅情資（IoC）的來源五花八門：政府／CERT 通報信、群組轉貼的雜亂文字、Big5 編碼的 Excel CSV、甚至夾雜 `1[.]2[.]3[.]4` 或 `hxxps://evil[.]com` 的防誤點（defanged）清單。如果硬規定大家照固定欄位填表，沒多久就沒人想用。

因此 Hoplite 採用 **「入口不挑食、中間三層漏斗清洗、出口一鍵跨庫狩獵與封鎖」** 的設計。

---

## 1. 整體資料流

```mermaid
flowchart LR
    subgraph IN["多路入口（不挑格式）"]
        A1["郵件自動化（例如 Workspace Studio）<br/>→ Google Drive → 伺服器 inbox/ 資料夾"]
        A2["Telegram 直接上傳 .csv / .txt / .tsv"]
        A3["Telegram /ioc check 貼文字或回覆通報"]
    end

    subgraph FUNNEL["三層漏斗解析器"]
        F1["第 1 層：編碼偵測（UTF-8/Big5）<br/>+ Defang 還原 + 正則全域抽取"]
        F2["第 2 層：確定性防呆護欄<br/>排除內網 / 白名單 / 自家網域 / 副檔名 / 良性網站"]
        F3["第 3 層（選配）：AI 語意去噪<br/>長篇通報濾除新聞與官網連結＋中文摘要與標籤"]
    end

    subgraph ACT["人機確認與跨庫狩獵"]
        C1["輸出標準化 CSV + TG 預覽確認卡片<br/>〔🔍 掃近 7 天〕〔🔍 掃近 30 天〕〔❌ 捨棄〕"]
        C2["跨 4 大 ELK 日誌庫狩獵<br/>waf-* / filebeat-* / syslog-* / winlogbeat-*"]
        C3["產出 Markdown 戰報 + 命中表<br/>+ 命中 IP 一鍵〔🚫 封鎖 IDC / HQ〕"]
    end

    IN --> F1 --> F2 --> F3 --> C1 --> C2 --> C3
```

---

## 2. 三層漏斗拆解

### 第 1 層：無視格式的強力抽取（Format-Agnostic Extraction）
- **自動偵測編碼**：依序嘗試 `UTF-8-BOM` → `UTF-8` → `CP950 / Big5` → `Latin-1`，徹底解決台灣常見 Excel 匯出 CSV 中文亂碼問題。
- **自動還原 Defang**：將 `[.]`、`[.]`、`hxxp://`、`hxxps://`、`[:]` 還原為標準格式。
- **不依賴欄位順序**：無論輸入是 3 欄 CSV、10 欄報表還是整段新聞文字，統一以正則抽取五類指標：
  - `ipv4`（單一 IPv4）
  - `cidr`（`/16`～`/32` 網段，拒絕過寬的 `/8`）
  - `domain`（網域）
  - `url_path`（惡意 URL 中的非根目錄路徑，例如 `/shell.php`）
  - `hash`（MD5 / SHA1 / SHA256，並排除純數字誤判）

### 第 2 層：確定性防呆護欄（零誤傷核心）
- **排除非公網 IP**（私有／保留／迴路／群播）。
- **排除公司雙白名單**（含已核准合作夥伴與官方搜尋爬蟲）。
- **排除自家資產網域**（串接 `AssetRegistry`，避免情資裡提到受害站台或自家網域反被掃成惡意）。
- **排除常見檔名副檔名誤判**（例如 `index.php`、`config.json`、`setup.exe` 不會被當成 Domain）。
- **排除良性參考網站**（例如 `virustotal.com`、`cve.org`、`mitre.org`、`github.com`、`w3.org`）。

### 第 3 層：選配 AI 語意去噪（針對敘述型文章）
- 若輸入是乾淨清單（平均行長短）→ **跳過 AI，零成本秒出結果**。
- 若輸入是長篇情資文章（平均行長 > 45 字元且候選數適中）→ 呼叫輕量模型（`gpt-5.4-nano` Structured Output）區分「真正攻擊者指標」與「新聞來源／廠商官網」，並產出一句繁中摘要與簡短標籤。

---

## 3. 伺服器收件夾狀態機（適合搭配雲端硬碟同步）

當企業不方便讓防禦主機直接登入 Gmail 時，可改由郵件自動化工具（如 Google Workspace Studio / Power Automate）將情資附件存至雲端硬碟，再以 `rclone` 單向同步至防禦主機的 `inbox/`：

```text
data/ioc/
├── inbox/        # 外部同步投入區（檔案穩定寫入 >= 3 秒才抓取，避免讀到半成品）
├── processing/   # 解析中暫存
├── parsed/       # 產出的標準化 CSV（type, value, tag, batch_id）
├── done/         # 已完成解析的原檔歸檔
├── failed/       # 解析異常隔離區
└── reports/      # 跨庫狩獵產出的 Markdown 戰報
```

---

## 4. 跨日誌庫狩獵策略

人員在 Telegram 預覽卡片按下 **〔🔍 掃描近 7 天〕** 或 **〔🔍 掃描近 30 天〕** 後，系統自動將各類指標映射到對應 ELK 欄位跨查：
- **`waf-*`**：比對 `Source.ip`、`DestinationHost`、`URI`（自動補償 WAF 時差）。
- **`filebeat-*`（IIS + Nginx）**：比對 `network.forwarded_ip`、`source.ip`、`destination.domain`、`url.path`、`url.original`。
- **`syslog-*`**：比對 `source.ip`、`destination.ip` 與全文 `message`。
- **`winlogbeat-*`**：比對 `source.ip`、`destination.ip`、`dns.question.name`、`file.hash.*` 與 `message`。

掃描結束後，回傳精簡命中表格＋完整 `.md` 戰報附件，並對命中的惡意 IPv4 直接附上 **一鍵封鎖 IDC / HQ 防火牆** 按鈕，形成「情資收件 → 清洗 → 狩獵 → 封鎖」完整閉環。
