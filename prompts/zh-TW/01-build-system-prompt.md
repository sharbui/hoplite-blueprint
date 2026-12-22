# 01 — 給 AI Coding Agent 的「從零打造主動防禦系統」主提示詞

[English](../../prompts/en/01-build-system-prompt.md) | [繁體中文](01-build-system-prompt.md)

> **使用方式**：將下方提示詞中的 `[...]` 佔位符替換成你自己的設備與環境資訊，並把本專案的 `docs/zh-TW/` 與 `prompts/zh-TW/` 一起交給你的 AI Coding Agent（Claude Code、Antigravity、Cursor、Codex 等），請它先產出實作計畫再分階段施工與撰寫完整離線單元測試。

---

```markdown
你是一位資深資安架構師與後端工程師。請參考本專案 `docs/zh-TW/` 內的所有規格文件與 `prompts/zh-TW/` 內的執行期 System Prompt，為我從零建置一套輕量級、高安全性的「AI 輔助主動防禦系統（Hoplite 架構）」。

### 我的環境清單（請依此客製化 Adapter）
- **據點 A（辦公室 VPN 邊界）**：[例如：FortiGate 201E / FortiOS 6.4.x，保護 SSL VPN，使用 Wazuh alerts.json + Automation Stitch HTTPS Webhook 雙路收件]
- **據點 B（機房 Web/API 邊界）**：[例如：FortiGate 300D / FortiOS 6.0.x + Radware Alteon / AppWall WAF + IIS/Nginx Filebeat → ELK Stack]
- **主動防禦主機**：[例如：Linux VM，Python 3.12 標準函式庫為主、SQLite、本地 `mmdblookup` + MaxMind GeoLite2-Country]
- **AI 判讀模型**：[例如：OpenAI `gpt-5.4-nano`（Structured Outputs JSON Schema）]
- **ChatOps 通知平台**：[例如：Telegram Bot（Long Polling + HMAC-SHA256 Inline 按鈕）]
- **本國代碼（較寬鬆防誤封）**：[例如：TW（本國自動封鎖門檻 >= 80%，海外 >= 75%）]
- **自家正常業務路徑前綴（提供 AI 軟性對照）**：[例如：`/api/`, `/login/`, `/assets/`, `/static/`]

### 不可妥協的安全與工程硬性要求
1. **零外部套件優先**：核心防禦引擎（HTTP/TLS、SQLite、IP/CIDR 護欄、Telegram Polling、OpenAI/ELK/Firewall Client）優先以 Python 3.12 標準函式庫實作，確保部署輕量、記憶體低於 50 MB、零供應鏈風險。
2. **確定性安全護欄優先於 AI**：
   - AI 絕不持有任何防火牆寫入權限，只輸出結構化 JSON 判決。
   - 雙白名單（公網白名單＋IANA 保留與私有段）必帶 `SHA256SUMS` 校驗；任一檔案遺失、為空或雜湊不符時安全失效停止自動封鎖。
   - 每一關卡重查白名單；`/24` 封鎖嚴格限制非本國且 `overlaps()` 零重疊白名單。
   - 異動防火牆前必先寫入地端 `local_blocklist`（Write-Ahead Log）與原子匯出 `local_blocklist.tsv`。
   - 防火牆操作僅允許前綴物件（`hpl_` / `hpl_net_`）非破壞性單筆追加／移出、強制群組最少保留 1 筆成員、寫後回讀驗證、遇 HTTP 401/403/404/429 立即中止。
   - VPN 嘗試登入帳號絕不以明文存入資料庫（僅存 SHA-256 雜湊）。
3. **實戰防誤封與維運體驗**：
   - 實作三級資產分級表（`allowlist_only` +15% / `public_core_api` +5% / `public_web` +0% / `unlisted_or_fallback` +5%，僅於 AI 判攻擊時加權）。
   - 實作 10 分鐘觀察名單、5 分鐘無人回應自動封鎖、12 小時單 IP 歷史累計、當日 `/24`、同非本國 `/24` 已封 >= 5 IP 自動合併升級、60 天 TTL 到期無活動自動解封。
   - 實作 IoC 三層漏斗（Big5/UTF-8 自動解碼、defang 還原、確定性護欄、選配 AI 去噪、收件夾監控與跨 4 大 ELK 日誌庫一鍵狩獵）。
4. **完整離線測試與三階段上線**：
   - 所有規則、護欄、Webhook、Wazuh Tailer、ELK 關聯、AI Mock、防火牆 Mock、Telegram 按鈕與 IoC 流程皆須具備完整的 `pytest` 離線單元測試。
   - 支援 `dry-run` → `notify-only` → `active` 三階段模式與 `/pause` 緊急煞車。

### 請你分步驟進行
1. 先提出完整模組架構與實作計畫，等我確認關鍵技術細節後再開始寫碼。
2. 絕不在程式碼、設定檔或測試中寫死任何真實 IP、網域、Token 或憑證；所有機敏資訊皆透過外部檔案或環境變數載入。
```
