# Hoplite — AI-Assisted Active Defense Blueprint

[English](README.md) | [繁體中文](README.zh-TW.md)

> **Concept & Architecture Blueprint Repository**  
> This repository intentionally contains **architecture specifications, operational rules, pre-flight checklists, and AI build prompts** — **not** production source code or environment-specific credentials. Anyone can take this blueprint and feed it to an AI coding agent (or engineering team) to build a tailored, production-grade active defense system for their own infrastructure.  
> We are living in an era where virtually any requirement can be realized — an era in which traditional hand-coding is rapidly being replaced by AI. Software development no longer works the old way, where requesters had to wait for code to be written, sent to QA, and finally deployed. The role of the developer may remain, but the way we work must change. Turning ideas and requirements into on-demand, environment-tailored implementations — and embracing open-source specifications — is the very first skill to master in this era.  
> As for whether AI/LLMs can be fully trusted, that is a question for the next era. Right now, there is only one choice: trust them — otherwise your work and progress will simply grind to a halt.

---

## Why Hoplite?

Traditional firewalls and WAFs generate thousands of alerts daily, while naive "auto-block everything" scripts inevitably lock out real users, search crawlers, or mobile carrier NAT gateways.

**Hoplite** solves this by separating **deterministic safety guardrails** from **AI semantic judgment**:

- **Code owns the brakes (Deterministic Guardrails)**: Allowlists with SHA-256 integrity checks, private/reserved CIDR exclusion, write-ahead local blocklist, non-destructive firewall edits, read-after-write verification, minimum group-size protection, HMAC-signed approval buttons, and `/pause` emergency kill-switch. **The AI never holds firewall credentials.**
- **AI owns the context (Semantic Triage)**: Evaluates correlated WAF + Web access logs (5-minute trigger window + 1-hour behavioral summary) with structured JSON output, prompt-injection defense, SPA fixed-byte fallback detection, and regional confidence thresholds.
- **Humans stay in the loop (ChatOps Closed-Loop)**: Telegram notifications deliver structured evidence with one-click **Block / Ignore / Unblock** buttons, paired with a **5-minute no-reply auto-block timer** (only above confidence thresholds) so operators stay in control without 24/7 alert fatigue.
- **Proactive IoC Threat Hunting**: A 3-stage funnel turns messy CSV/TXT advisories or ChatOps messages into standardized indicators and hunts across WAF, Web, Syslog, and Windows Event logs in one click.

---

## Reference Example Stack

The blueprint uses the following real-world mid-enterprise stack as a concrete example (every adapter is modular and replaceable with Palo Alto, Cloudflare, pfSense, Splunk, Slack, etc.):

| Layer | Reference Example | Role |
|---|---|---|
| **HQ Perimeter** | FortiGate 201E (FortiOS X.X.X) | SSL VPN gateway; dual-path alert source (Wazuh + Automation Stitch Webhook) & address-group blocking |
| **IDC Perimeter** | FortiGate 300D (FortiOS X.X.X) | Edge firewall for public Web/API servers; single-IP & controlled `/24` blocking |
| **Web Application Firewall** | Radware Alteon + AppWall | Inline WAF emitting Syslog (`Security` events) to ELK |
| **SIEM / Log Lake** | Wazuh + ELK Stack (Elasticsearch + Filebeat) | Centralizes WAF, IIS/Nginx, Syslog, and Winlogbeat logs |
| **Active Defense Host** | Linux VM (Python 3.12 stdlib + SQLite + `mmdblookup`) | Lightweight daemon (~25 MB RAM, near-zero external dependencies) |
| **AI Analyst** | OpenAI (`gpt-5.4-nano`, Structured Outputs) | Low-cost, fast JSON verdict engine (never touches firewalls directly) |
| **ChatOps** | Telegram Bot (Long Polling + HMAC Inline Buttons) | Approval workflow, `/blocklist`, `/unblock`, `/pause`, `/ioc` |

---

## Repository Map

### Architecture & Operational Specifications (`docs/en/`)
1. **[01 — Prerequisites & Reference Stack](docs/en/01-prerequisites-and-stack.md)**: Pre-flight readiness, least-privilege API accounts, allowlist integrity (`SHA256SUMS`), GeoIP setup, and 3-tier asset classification.
2. **[02 — Architecture, Rules & Safety Guardrails](docs/en/02-architecture-and-rules.md)**: Complete HQ SSL VPN dual-path flow, IDC 6-stage polling loop (3a/3b/3c triggers, 10m watchlist, history table, 12h IP / daily `/24` / `/24` consolidation, 60-day TTL expiry), regional confidence thresholds, and Write-Ahead local blocklist.
3. **[03 — IoC Threat Hunting Pipeline](docs/en/03-ioc-threat-hunting.md)**: Handling messy CSV/TXT/advisory feeds via a 3-stage funnel (refang + deterministic guardrails + optional AI refiner), shared-folder inbox watcher, and multi-index ELK hunting.
4. **[04 — Database Schema & ChatOps Operations](docs/en/04-database-and-operations.md)**: SQLite table blueprint, Telegram command/button UX, and go-live staged rollout checklist (`dry-run` → `notify-only` → `active`).

### AI Build & Runtime Prompts (`prompts/en/`)
1. **[01 — Master System-Building Prompt](prompts/en/01-build-system-prompt.md)**: Copy-paste prompt to instruct an AI coding agent to build your own Hoplite tailored to your firewall/SIEM/ChatOps stack.
2. **[02 — AI Log Analyst System Prompt](prompts/en/02-ai-analyst-system-prompt.md)**: De-identified production-tested System Prompt with prompt-injection defense, WAF request-vs-response rules, SPA fallback detection, and confidence rubric.
3. **[03 — AI IoC Refiner System Prompt](prompts/en/03-ioc-refiner-system-prompt.md)**: Structured-output System Prompt for stripping benign reference links from narrative threat advisories.

---

## Quick Start (How to Use This Blueprint)

1. Read **[01 — Prerequisites & Reference Stack](docs/en/01-prerequisites-and-stack.md)** and prepare your allowlists, read-only SIEM credentials, and dedicated firewall address group.
2. Review **[02 — Architecture & Rules](docs/en/02-architecture-and-rules.md)** and adjust thresholds (e.g., home-country confidence threshold, 5m auto-block timer, 60-day TTL) to match your risk tolerance.
3. Open **[01 — Master System-Building Prompt](prompts/en/01-build-system-prompt.md)**, fill in your environment placeholders, and hand it together with `docs/en/*` to your AI coding agent.
4. Roll out in three phases: `dry-run` (logs only) → `notify-only` (ChatOps buttons, manual block) → `active` (timed auto-block + TTL unblocking).

---

## License

Licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** — see [LICENSE](LICENSE).  
You are free to share, adapt, and build your own active defense system from this blueprint (including commercial or internal enterprise use), provided you retain attribution to **`sharbui`**.
