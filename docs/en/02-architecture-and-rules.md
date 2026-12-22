# 02 — Architecture, Rules & Safety Guardrails

[English](02-architecture-and-rules.md) | [繁體中文](../../docs/zh-TW/02-architecture-and-rules.md)

This document defines the deterministic safety guardrails, dual-site defense workflows (HQ SSL VPN + IDC Web/WAF), field-tested anti-false-positive techniques, and automated blocklist lifecycle management.

---

## 1. Global Deterministic Guardrails (Code-Enforced, AI Cannot Bypass)

1. **Re-Verify Dual Allowlists at Every Gate**: Candidate selection, watchlist entry, history write, 5-minute timeout auto-block, 12-hour repeat-offender block, `/24` escalation, and manual button clicks **all re-check both allowlists and reserved ranges**.
2. **Strict Target Constraints**:
   - Single-IP blocks accept only valid global IPv4 `/32` (`hpl_<IP>`).
   - `/24` subnet blocks require `prefixlen == 24`, `is_global == True`, **non-home country (`country_code != "<HOME_CC>"` and known)**, and **zero overlap (`overlaps()`) with any allowlist or reserved range** (`hpl_net_<a.b.c.0>_24`).
3. **Local Write-Ahead Log (WAL) Before Firewall Mutation**:
   - Before every firewall write/remove, persist intent to SQLite `local_blocklist` (`pending_block`/`pending_unblock`) and `local_blocklist_journal` (`pre_write`), and atomically export `local_blocklist.tsv`. Update to `blocked`/`unblocked` or `failed` after API completion.
4. **Non-Destructive Writes & Read-After-Write Verification**:
   - Append/remove only prefix-owned objects; never overwrite an entire address group.
   - Read back the group after mutation to confirm enforcement; halt immediately on HTTP `401`/`403`/`404`/`429` without retrying.
   - Enforce minimum group size >= 1 member.
5. **Credential & PII Hygiene**:
   - VPN usernames are sanitized in memory for real-time alert display only; **SQLite stores only SHA-256 hashes, never plaintext usernames**.
6. **Signed ChatOps & Kill-Switch**:
   - Every Telegram inline button `callback_data` is signed with HMAC-SHA256; only authorized numeric `user_id`s can execute actions.
   - `/pause` immediately halts all auto-blocking globally; `/resume` re-enables it.

---

## 2. Site A: HQ SSL VPN Defense Flow

```mermaid
flowchart TD
    A["HQ Firewall SSL VPN Login Fail"] --> B1["Wazuh alerts.json Tailer"]
    A --> B2["HTTPS Webhook (:9443)<br/>TLS + Source IP Allowlist + Bearer Token"]
    B1 --> C["Schema Validation + SHA-256 Dual-Path Dedup"]
    B2 --> C
    C -->|Duplicate / Invalid| Z1["Audit & Exit"]
    C -->|New Event| D{"Allowlist / Reserved / Already Blocked?"}
    D -->|Yes| Z2["Exclude Silently"]
    D -->|No| E["5-Minute Sliding Window Counter"]
    E -->|"1 - 5 failures OR /pause"| F["Send Instant TG Alert (with Username + Privileged Warning)<br/>Buttons: [Block Now] [Ignore]<br/>Start 5-Minute No-Reply Auto-Block Timer"]
    E -->|"> 5 failures (6th+)"| G["Immediate Block in HQ Hoplite-Block<br/>Read-After-Write + Send TG with [Unblock]"]
```

- **Privileged Account Warning**: Attempts targeting `admin`, `root`, etc. are explicitly flagged.
- **5-Minute No-Reply Auto-Block**: If no operator clicks **Block Now** or **Ignore** within 5 minutes (and not paused), a background watcher automatically enforces the block and edits the original message to replace buttons with **Unblock**.

---

## 3. Site B: IDC Web / WAF 6-Stage Polling Engine (Every 60s)

```mermaid
flowchart TD
    S0["60s Poll Cycle Starts"] --> S1["Stage 1: Re-Verify Dual Allowlists (Fail-Safe Stop)"]
    S1 --> S2["Stage 2: Process 5m No-Reply Timeout Queue<br/>→ Auto-Block IDC FW & Edit Original Message"]
    S2 --> S3["Stage 3: Query ELK Last 5m<br/>WAF Security (Auto TZ Offset) + Web Access Aggregation"]
    S3 --> S4["Stage 4: Inspect 10-Minute Watchlist"]
    S4 -->|Web Access Appeared| AI["Fetch 5m Compact Logs + 1h Summary → AI Triage"]
    S4 -->|10m Expired with 0 Web Logs| H1["WAF Blocked Cleanly → Archive to History & Remove"]
    S3 --> S5["Stage 5: Filter 3a / 3b / 3c Candidates (Allowlist / Blocked / 10m Cooldown)"]
    S5 -->|3a WAF Only & Web=0| WL["Add to 10m Watchlist (Skip AI, Zero Noise)"]
    S5 -->|3a+Web>0 OR 3b OR 3c| AI
    AI --> AUD["Always Log to idc_ai_audit (Including Benign/Silent)"]
    AI -->|is_attack = false| SIL["Stay Silent"]
    AI -->|is_attack = true| CONF{"Apply Asset Boost &<br/>Regional Confidence Gate"}
    CONF -->|Home >= 80% / Foreign >= 75%| H2["Write History + Send TG + Start 5m Auto-Block Timer"]
    CONF -->|Below Auto Gate| H3["Write History + Send TG (Manual Only)"]
    H2 --> S6["Stage 6: Periodic Rollups & Lifecycle"]
    S6 -->|Every 12h: Single IP History > 50| BLK1["Direct Single-IP Block + Notify"]
    S6 -->|Every 1h: Daily /24 History > 10| BLK2["Non-Home & No Overlap → Block /24; Home → Notify Only"]
    S6 -->|Each Cycle: >= 5 Blocked IPs in Same Non-Home /24| BLK3["Consolidate into /24 & Clean Single IPs"]
    S6 -->|Every 24h: 60-Day TTL Expired| TTL["0 Logs in 60d → Auto-Unblock; Active → Extend 60d"]
```

### 3.1 Three Detection Triggers (5-Minute Window)
| Code | Source | Trigger Condition | Purpose |
|---|---|---|---|
| **3a** | ELK `waf-*` (`Type=Security` only) | >= 1 event | Auto-compensates WAF clock offset (ignoring mgmt logs). If backend Web logs = 0, park in 10m watchlist instead of wasting AI calls. |
| **3b** | ELK `filebeat-*` (Web Access) | Requests per IP **> 100** | Catches high-volume scrapers, directory brute-forcers, and credential stuffing bypassing WAF signatures. |
| **3c** | ELK `filebeat-*` (Web Access) | Non-`200/302/304/404` errors **> 10** AND **`500` > 1** | Excludes normal cache hits (304) and missing assets (404), focusing on application-breaking probes. |

### 3.2 Battle-Tested Anti-False-Positive Lessons
1. **Regional Confidence Thresholds**: Use a stricter auto-block gate for your home country (e.g., **>= 80%** to protect mobile carrier CGNAT users) and **>= 75%** for foreign traffic; anything below is manual-approval only.
2. **TransID-Verified WAF Callback Filtering**: When inline WAFs like Radware AppWall fetch a custom block page from the backend (`UA=AppWall`, `_event_transid=...`), filter those callbacks **only when the `_event_transid` exists in that IP's actual WAF logs** — preventing attackers from spoofing `UA=AppWall`.
3. **1-Hour Context + Compact Single-Line Logs**: Feed AI both compact 5-minute lines (`HH:MM:SS | method | status | bytes | host | path | ref=... | ua`, stripped of cookies and internal IPs) and a **1-hour behavioral summary** (total volume, status breakdown, distinct paths & UAs) so AI easily distinguishes an active user hitting an occasional 500 from a slow scanner.
4. **SPA Fixed-Byte HTTP 200 Detection**: Single-page apps often return HTTP `200` with identical byte sizes for `.env`/`.git` probes. Always pass response `bytes` to AI and instruct it never to claim data exfiltration on fixed-size 200s, while still flagging the scan as `is_attack: true`.
5. **60-Day TTL Expiry & `/24` Consolidation**: Keeps firewall address groups lean automatically; only **non-home `/24`** subnets with **>= 5 blocked single IPs** are consolidated into a `/24` object followed by single-IP cleanup.
