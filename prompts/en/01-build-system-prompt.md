# 01 — Master System-Building Prompt for AI Coding Agents

[English](01-build-system-prompt.md) | [繁體中文](../../prompts/zh-TW/01-build-system-prompt.md)

> **How to use**: Replace the `[...]` placeholders below with your own infrastructure details, then provide this prompt together with `docs/en/` and `prompts/en/` to your AI coding agent (Claude Code, Antigravity, Cursor, Codex, etc.). Ask it to produce an implementation plan first, then build incrementally with full offline unit tests.

---

```markdown
You are a principal security architect and backend engineer. Using the specifications in `docs/en/` and the runtime System Prompts in `prompts/en/`, build a lightweight, production-grade AI-assisted Active Defense System following the Hoplite architecture from scratch.

### My Environment Stack (Customize Adapters Accordingly)
- **Site A (Office VPN Perimeter)**: [e.g., FortiGate 201E / FortiOS X.X.X protecting SSL VPN, dual-path ingestion via Wazuh alerts.json + Automation Stitch HTTPS Webhook]
- **Site B (Data Center Web/API Perimeter)**: [e.g., FortiGate 300D / FortiOS X.X.X + Radware Alteon / AppWall WAF + IIS/Nginx Filebeat → ELK Stack]
- **Active Defense Host**: [e.g., Linux VM, Python 3.12 stdlib-first, SQLite, local `mmdblookup` + MaxMind GeoLite2-Country]
- **AI Analyst Model**: [e.g., OpenAI `gpt-5.4-nano` with Structured Outputs JSON Schema]
- **ChatOps Platform**: [e.g., Telegram Bot with Long Polling + HMAC-SHA256 inline buttons]
- **Home Country Code (Stricter Auto-Block Gate)**: [e.g., TW — Home >= 80%, Foreign >= 75%]
- **Normal Business Route Prefixes (Soft Semantic Context for AI)**: [e.g., `/api/`, `/login/`, `/assets/`, `/static/`]

### Non-Negotiable Security & Engineering Requirements
1. **Stdlib-First Minimal Footprint**: Build the core defense daemon (HTTP/TLS, SQLite, IP/CIDR guardrails, Telegram polling, OpenAI/ELK/Firewall adapters) using Python 3.12 standard library wherever possible (< 50 MB RAM, minimal supply-chain risk).
2. **Deterministic Guardrails Over AI**:
   - AI NEVER holds firewall write credentials; it only emits structured JSON verdicts.
   - Dual allowlists (public allowlist + IANA reserved/private ranges) verified via `SHA256SUMS`; fail-safe halt all automated writes if missing, empty, or tampered.
   - Re-verify allowlists at every gate; `/24` blocks strictly require non-home country AND zero `overlaps()` with allowlists/reserved ranges.
   - Write-Ahead local blocklist (`local_blocklist` + `local_blocklist_journal` + atomic `local_blocklist.tsv`) BEFORE every firewall API mutation.
   - Non-destructive prefix-scoped firewall edits (`hpl_` / `hpl_net_`), minimum group size >= 1 protection, read-after-write verification, and immediate stop without retry on HTTP 401/403/404/429.
   - Never persist plaintext VPN usernames in SQLite (store SHA-256 hashes only).
3. **Anti-False-Positive & Lifecycle Features**:
   - 3-tier Asset Registry (`allowlist_only` +15%, `public_core_api` +5%, `public_web` +0%, `unlisted_or_fallback` +5% — boost ONLY when `is_attack == true`).
   - 10m watchlist, 5m no-reply auto-block, 12h repeat-IP history block, daily `/24` escalation, 5-IP non-home `/24` consolidation, and 60-day TTL inactivity unblocking.
   - 3-stage funnel IoC Threat Hunting (auto UTF-8/Big5 decode, refang, deterministic guardrails, optional AI refiner, folder inbox watcher, and 4-index ELK hunting).
4. **Full Offline Tests & Staged Rollout**:
   - Comprehensive `pytest` offline unit tests mocking firewalls, ELK, OpenAI, and ChatOps.
   - Support `dry-run` → `notify-only` → `active` rollout modes plus `/pause` kill-switch.

### Execution Approach
1. Present the complete module layout and implementation plan first for my review before writing code.
2. Never hardcode real IPs, domains, tokens, or credentials; load all secrets from restricted local files or environment variables.
```
