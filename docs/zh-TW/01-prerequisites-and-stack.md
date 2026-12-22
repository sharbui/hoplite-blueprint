# 01 — 前期準備與參考設備清單

[English](../../docs/en/01-prerequisites-and-stack.md) | [繁體中文](01-prerequisites-and-stack.md)

在寫任何一行自動封鎖程式碼之前，**先把地基打穩**。主動防禦系統最怕的不是漏封，而是**誤封自己人、把防火牆群組寫壞、或把管理權限暴露出去**。以下為建議的前期準備清單，並以一套真實的中型雙據點環境作為範例。

---

## 1. 參考設備與軟體拓樸（範例）

你可以直接沿用下表作為架構參考，或將任一元件替換成自己現有的防火牆／WAF／SIEM／通訊工具：

```mermaid
flowchart LR
    subgraph HQ["據點 A：辦公室邊界（SSL VPN）"]
        FG_HQ["FortiGate 201E<br/>(FortiOS 6.4.x)"]
        WZ["Wazuh Manager<br/>(alerts.json)"]
    end

    subgraph IDC["據點 B：機房邊界（Web / API）"]
        FG_IDC["FortiGate 300D<br/>(FortiOS 6.0.x)"]
        WAF["Radware Alteon + AppWall<br/>(WAF Syslog)"]
        WEB["IIS / Nginx Web Servers<br/>(Filebeat)"]
        ELK["ELK Stack<br/>(Elasticsearch 唯讀查詢)"]
    end

    subgraph BRAIN["主動防禦主機（Linux VM）"]
        HPL["Hoplite Service<br/>(Python 3.12 + SQLite + mmdblookup)"]
    end

    FG_HQ -->|Syslog| WZ
    FG_HQ -->|Automation Stitch HTTPS Webhook| HPL
    WZ -->|alerts.json 唯讀 tail| HPL
    WAF -->|Syslog| ELK
    WEB -->|Filebeat| ELK
    ELK -->|HTTPS 唯讀輪詢 60s| HPL
    HPL -->|受控寫入 Hoplite-Block| FG_HQ
    HPL -->|受控寫入 Hoplite-Block| FG_IDC
    HPL <-->|Structured JSON 判讀| AI["OpenAI API<br/>(gpt-5.4-nano)"]
    HPL <-->|Long Polling + HMAC 按鈕| TG["Telegram Bot<br/>(SecOps 群組)"]
```

---

## 2. 防火牆前期準備（最小權限與安全隔離）

### 2.1 建立專屬封鎖群組（絕不碰既有人工作業清單）
- 在每台要自動封鎖的防火牆上，**新建一個系統專用位址群組**（例如 `Hoplite-Block`），綁定到對應的 `local-in-policy`（保護 SSL VPN）或 `firewall policy`（保護機房對外服務），動作設為 `DENY`。
- **群組最少保留 1 筆成員原則**：許多防火牆（如 FortiGate）不允許已綁定於 Policy 的位址群組變成「空群組」，因此在系統建立初期放 1 筆安全佔位物件（例如 RFC 5737 測試 IP `192.0.2.1/32`），或由程式強制「剩最後 1 筆時拒絕移出」。
- **統一物件命名前綴**：系統建立的物件一律使用固定前綴（如 `hpl_<IP>`、`hpl_net_<a.b.c.0>_24`），系統只允許操作自己前綴的物件，絕不誤刪網管手動建立的物件。

### 2.2 建立最小權限 REST API 帳號
- 為自動化系統建立獨立 API Admin（例如 `hoplite_api`），**僅開啟防火牆位址／群組（`fwgrp`）的讀寫權限**，關閉系統設定、路由、VPN、帳號管理權限。
- 限制 `trusthost` 僅允許主動防禦主機的固定內網 IP（例如 `10.0.10.20/32`）。
- 若防火牆使用自簽憑證，於主機端進行 **TLS 憑證 SHA-256 指紋鎖定（Pinning）** 並驗證設備序號。

### 2.3 （選配）設定雙路事件來源
- **HQ SSL VPN**：除了讓防火牆送 Syslog 到 Wazuh 之外，可在 FortiGate 設定 `Automation Stitch`（觸發條件：SSL VPN Login Fail `logid=0101039426`）主動發送 HTTPS Webhook 到主動防禦主機；兩路事件以雜湊鍵去重，確保秒級通知又不漏單。
- **IDC Web / WAF**：Radware Alteon / AppWall 透過 Syslog 即時送進 ELK（`waf-*`），搭配 IIS/Nginx 的 `filebeat-*` 統一由防禦主機每 60 秒輪詢關聯。

---

## 3. 權威白名單與完整性校驗（最重要的一步）

建立兩份純文字／Markdown 白名單檔案，並以 `SHA256SUMS` 鎖定完整性：

1. **公網白名單（`allowlist-public.md`）**：
   - 公司辦公室、機房出口、合作夥伴、第三方金流／雲端服務回呼 IP。
   - 重要搜尋引擎與社群官方爬蟲網段（例如 Googlebot、Meta / Facebook Crawler 等官方公佈 CIDR）。
2. **保留與私有網段清單（`allowlist-reserved.md`）**：
   - RFC 1918 私有網段（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）、CGNAT（`100.64.0.0/10`）、Loopback（`127.0.0.0/8`）、Link-local（`169.254.0.0/16`）、Multicast 與測試網段。

> **安全失效原則（Fail-Safe）**：服務每輪執行前皆重檢 `SHA256SUMS` 與檔案非空；一旦白名單檔案損毀、遭竄改、過期或為空，系統**立即進入保護模式，拒絕任何自動寫入防火牆動作**。

---

## 4. 三級資產清冊（Asset Registry）

盤點所有對外服務的網域（Hostname），分成三個等級，提供給 AI 判讀層與信心度加權使用：

| 資產等級 | 定義 | 範例網域 | 攻擊信心度加權（僅 AI 判攻擊時） |
|---|---|---|---|
| **`allowlist_only`** | 僅限內部／白名單存取的管理後台、BI、核心內部服務 | `admin.example.com`, `bi.example.com` | **+15%** |
| **`public_core_api`** | 對外運作的核心 API、會員登入、儲值／金流站台 | `api.example.com`, `member.example.com` | **+5%** |
| **`public_web`** | 一般運作中的對外官網、活動頁、靜態站台 | `www.example.com`, `event.example.com` | **+0%** |
| **`unlisted_or_fallback`** | 未列管舊網域、裸 IP 存取（多僅回 200 首頁 fallback） | `203.0.113.10` | **+5%** |

> **關鍵紀律**：資產加權**只在 AI 已判定 `is_attack = true` 時才套用**；若 AI 判定為正常流量（`is_attack = false`），絕不因為打到核心站台就把正常用戶加權成攻擊者。

---

## 5. 其他基礎準備

- **ELK 唯讀 API Key**：僅授與目標索引（`waf-*`、`filebeat-*`、`syslog-*`、`winlogbeat-*`）的 `read` 權限，絕不開寫入權限。
- **本地 GeoIP 查詢**：於防禦主機安裝 `mmdblookup`（搭配 MaxMind GeoLite2-Country `.mmdb`）作為備援；WAF 若已有有效國別則直接沿用，無或為 `UNKNOWN` 時才查本地資料庫，零外部 API 延遲。
- **AI API Key**：申請獨立的 OpenAI API Key 並設定月預算上限（使用輕量快速模型如 `gpt-5.4-nano` 搭配 Structured Outputs，成本極低）。
- **Telegram Bot**：透過 `@BotFather` 建立專屬通知機器人，加入團隊 SecOps 群組；建立授權審核人員的數字 `user_id` 白名單（僅白名單成員可點擊封鎖／解封／查詢指令）。若要在群組直接上傳 IoC 檔案，記得將 Bot 設為群組管理員或於 BotFather 關閉 Privacy Mode。
- **低權限執行環境**：於 Linux 主機建立獨立低權限系統帳號（例如 `hoplite`），金鑰集中於 `chmod 700` 目錄且每個 token 檔為 `chmod 600`，由 `systemd` 搭配 `MemoryMax=512M` 託管。
