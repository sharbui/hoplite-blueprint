# 04 — Database Schema, ChatOps & Rollout Checklist

[English](04-database-and-operations.md) | [繁體中文](../../docs/zh-TW/04-database-and-operations.md)

The entire system runs on a single local **SQLite** database — zero external DB servers required — supporting dual-site deduplication, watchlists, attack history, TTL tracking, local write-ahead blocklists, and IoC hunting batches.

---

## 1. SQLite Schema Blueprint

| Table | Purpose | Key Columns |
|---|---|---|
| `events` | HQ SSL VPN dual-path dedup & 5m window | `id (PK, SHA-256)`, `ip`, `ts`, `account (SHA-256 hash)` |
| `audit` | HQ decision & firewall audit trail | `seq (PK)`, `record (JSON)` |
| `hq_pending_approvals` | HQ 5m no-reply auto-block queue | `ip (PK)`, `chat_id`, `message_id`, `deadline`, `status` |
| `idc_ai_audit` | Complete AI triage log (including silent benign hits) | `id`, `ts`, `ip`, `target_hosts`, `triggers`, `is_attack`, `confidence`, `severity`, `summary`, `notified`, `verdict_json` |
| `idc_watchlist` | 10-minute watchlist (WAF hit with 0 backend logs) | `ip (PK)`, `reason`, `country_code`, `target_hosts`, `waf_count`, `iis_count`, `first_seen`, `expires_at` |
| `idc_attack_history` | Finalized attack history (12h IP & daily `/24` rollups) | `id`, `ts`, `day_local`, `ip`, `cidr24`, `country_code`, `target_hosts`, `reason`, `waf_count`, `iis_count`, `detail` |
| `idc_pending_approvals` | IDC 5m no-reply auto-block queue | `ip (PK)`, `chat_id`, `message_id`, `deadline`, `status` |
| `idc_subnet_alerts` | Daily `/24` action deduplication | `(day_local, cidr24) PK`, `country_code`, `count`, `action`, `ts` |
| `idc_blocked_ttl` | 60-day TTL expiry tracker | `target (PK)`, `is_subnet`, `blocked_at`, `expires_at`, `last_checked_at`, `status` |
| `local_blocklist` | Dual-site local Write-Ahead blocklist | `(site, target) PK`, `is_subnet`, `object_name`, `group_name`, `status`, `actor`, `reason`, `updated_at`, `last_error` |
| `local_blocklist_journal` | Immutable firewall mutation journal | `id`, `ts`, `site`, `action`, `target`, `actor`, `phase (pre_write/success/failed)`, `detail` |
| `ioc_batches` / `ioc_items` | IoC batches & normalized indicators | `batch_id`, `source_name`, `status`, `total_count`, `parsed_csv_path`, `report_path` / `ioc_type`, `value`, `tag` |
| `tg_approvers` | Dynamic ChatOps approver allowlist | `user_id (PK)`, `label`, `added_by`, `added_at` |

---

## 2. ChatOps Command Surface

Restricted to numeric `user_id`s in `tg_approvers` (auto-registered via `setMyCommands`):

- `/status`: Dual-site runtime mode, allowlist health, watchlist/history/pending/blocked counts.
- `/blocklist [all|idc|hq]`: Paginated monospace table of active blocks (with country code) and per-row **Unblock** buttons.
- `/unblock [idc|hq] <IP or /24>`: Immediate manual unblock.
- `/ioc [list | check <text>]`: IoC intake & multi-index ELK hunting (also supports uploading or replying to `.csv`/`.txt`/`.tsv`).
- `/pause` / `/resume`: Emergency global auto-block kill-switch.
- `/whitelist [list|add|del]`: Owner-only approver management.
- `/help`: Full command reference.

---

## 3. Staged Rollout Checklist (Strongly Recommended)

Never enable full auto-blocking on Day 1. Progress through three stages:

1. **Stage 1: `dry-run` (1–2 days)**
   - Zero firewall writes; inspect `idc_ai_audit` and service logs.
   - Verify WAF timezone compensation, allowlist coverage (office egress + major crawlers), and confirm normal user flows score `is_attack = false`.
2. **Stage 2: `notify-only` (2–3 days)**
   - Enable Telegram alerts and HMAC buttons while keeping auto-block paused (`/pause`).
   - Test manual **Block** and **Unblock** buttons; verify read-after-write checks, `local_blocklist.tsv` updates, and minimum group-size >= 1 protection.
3. **Stage 3: `active` (Production Auto-Defense)**
   - Run `/resume` to enable 5-minute no-reply auto-blocking (gated by regional confidence thresholds), 12h repeat-IP blocking, daily `/24` escalation, 5-IP `/24` consolidation, and 60-day TTL auto-unblocking.
   - Review home-country entries in `/blocklist` weekly to refine your asset registry and AI System Prompt.
