# 04 — 資料表藍圖、ChatOps 維運與上線檢查清單

[English](../../docs/en/04-database-and-operations.md) | [繁體中文](04-database-and-operations.md)

整套系統只需要單一本地 **SQLite** 檔案即可支撐雙據點去重、觀察名單、歷史累計、TTL 生命週期、地端封鎖 WAL 與 IoC 狩獵紀錄，無需額外架設資料庫伺服器。

---

## 1. SQLite 核心資料表藍圖

| 資料表 | 用途 | 核心欄位 |
|---|---|---|
| `events` | HQ SSL VPN 雙路去重與 5 分鐘視窗 | `id (PK, SHA-256)`, `ip`, `ts`, `account (SHA-256 雜湊)` |
| `audit` | HQ 事件與防火牆操作稽核 | `seq (PK)`, `record (JSON)` |
| `hq_pending_approvals` | HQ 通知後 5 分鐘自動封鎖佇列 | `ip (PK)`, `chat_id`, `message_id`, `deadline`, `status` |
| `idc_ai_audit` | IDC 所有 AI 判讀紀錄（含靜音正常流量） | `id`, `ts`, `ip`, `target_hosts`, `triggers`, `is_attack`, `confidence`, `severity`, `summary_zh`, `notified`, `verdict_json` |
| `idc_watchlist` | 10 分鐘觀察名單（WAF 命中但無後端 Log） | `ip (PK)`, `reason`, `country_code`, `target_hosts`, `waf_count`, `iis_count`, `first_seen`, `expires_at` |
| `idc_attack_history` | 結案攻擊歷史表（供 12h 單 IP 與當日 `/24` 檢核） | `id`, `ts`, `day_local`, `ip`, `cidr24`, `country_code`, `target_hosts`, `reason`, `waf_count`, `iis_count`, `detail` |
| `idc_pending_approvals` | IDC 5 分鐘無人回應自動封鎖佇列 | `ip (PK)`, `chat_id`, `message_id`, `deadline`, `status` |
| `idc_subnet_alerts` | 當日 `/24` 網段處置去重表 | `(day_local, cidr24) PK`, `country_code`, `count`, `action`, `ts` |
| `idc_blocked_ttl` | 60 天 TTL 到期解封追蹤表 | `target (PK)`, `is_subnet`, `blocked_at`, `expires_at`, `last_checked_at`, `status` |
| `local_blocklist` | 雙據點地端封鎖主表（Write-Ahead Log） | `(site, target) PK`, `is_subnet`, `object_name`, `group_name`, `status`, `actor`, `reason`, `updated_at`, `last_error` |
| `local_blocklist_journal` | 防火牆異動流水帳 | `id`, `ts`, `site`, `action`, `target`, `actor`, `phase (pre_write/success/failed)`, `detail` |
| `ioc_batches` / `ioc_items` | IoC 情資批次與標準化指標清單 | `batch_id`, `source_name`, `status`, `total_count`, `parsed_csv_path`, `report_path` / `ioc_type`, `value`, `tag` |
| `tg_approvers` | Telegram 審核人員白名單 | `user_id (PK)`, `label`, `added_by`, `added_at` |

---

## 2. Telegram 人機協作指令設計

僅限 `tg_approvers` 內授權人員使用（建議透過 `setMyCommands` 自動註冊選單）：

- `/status`：檢視雙據點運行模式、白名單校驗狀態、觀察名單／歷史表／待回應與已封鎖數量。
- `/blocklist [all|idc|hq]`：以等寬字體分頁表格顯示生效中的封鎖清單（含國別），每筆附 **一鍵解封** 按鈕。
- `/unblock [idc|hq] <IP 或 /24>`：手動解封指定目標。
- `/ioc [list | check <文字>]`：IoC 情資整理與跨庫狩獵（亦支援直接上傳或回覆 `.csv`/`.txt`/`.tsv`）。
- `/pause` / `/resume`：一鍵緊急暫停或恢復自動封鎖。
- `/whitelist [list|add|del]`：由 Owner 動態管理審核人員白名單。
- `/help`：列出所有可用指令。

---

## 3. 三階段安全上線檢查清單（強烈建議遵守）

不要第一天就打開全自動封鎖！請務必依序通過三個階段：

1. **階段一：`dry-run`（觀察期，1～2 天）**
   - 不寫防火牆、不啟用自動封鎖；檢查 `idc_ai_audit` 與日誌。
   - 確認 WAF 時差補償正確、白名單沒有漏掉公司出口與主要爬蟲、AI 對正常業務路徑（如結帳／登入／靜態缺檔）皆判 `is_attack = false`。
2. **階段二：`notify-only`（人工核准期，2～3 天）**
   - 開啟 Telegram 通知與 HMAC 按鈕，但先 `/pause` 關閉 5 分鐘自動封鎖。
   - 實測人工按 **封鎖** 與 **撤銷封鎖**，確認防火牆寫後回讀、地端 `local_blocklist.tsv` 與群組最少保留 1 筆保護皆正常。
3. **階段三：`active`（正式自動防禦）**
   - 執行 `/resume` 開啟 5 分鐘無人回應自動封鎖（受分區信心門檻保護）、12 小時單 IP、當日 `/24` 升級、同段 5 IP 合併 `/24` 與 60 天 TTL 自動解封。
   - 每週抽查一次 `/blocklist` 內本國 IP，持續微調資產清單與 AI System Prompt。
