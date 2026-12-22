# 01 — Prerequisites & Reference Stack

[English](01-prerequisites-and-stack.md) | [繁體中文](../../docs/zh-TW/01-prerequisites-and-stack.md)

Before writing a single line of auto-blocking code, **build the safety foundation first**. The biggest risk in an active defense system is not missing an attacker — it is **locking out legitimate users, corrupting a firewall address group, or exposing admin credentials**. Below is the pre-flight checklist illustrated with a real-world dual-site enterprise stack.

---

## 1. Reference Example Topology

You can adopt this topology directly or swap any component for your own firewall, WAF, SIEM, or ChatOps platform:

```mermaid
flowchart LR
    subgraph HQ["Site A: Office Perimeter (SSL VPN)"]
        FG_HQ["FortiGate 201E<br/>(FortiOS X.X.X)"]
        WZ["Wazuh Manager<br/>(alerts.json)"]
    end

    subgraph IDC["Site B: Data Center Perimeter (Web / API)"]
        FG_IDC["FortiGate 300D<br/>(FortiOS X.X.X)"]
        WAF["Radware Alteon + AppWall<br/>(WAF Syslog)"]
        WEB["IIS / Nginx Web Servers<br/>(Filebeat)"]
        ELK["ELK Stack<br/>(Elasticsearch Read-Only)"]
    end

    subgraph BRAIN["Active Defense Host (Linux VM)"]
        HPL["Hoplite Service<br/>(Python 3.12 + SQLite + mmdblookup)"]
    end

    FG_HQ -->|Syslog| WZ
    FG_HQ -->|Automation Stitch HTTPS Webhook| HPL
    WZ -->|Read-Only Tail| HPL
    WAF -->|Syslog| ELK
    WEB -->|Filebeat| ELK
    ELK -->|HTTPS 60s Read-Only Poll| HPL
    HPL -->|Controlled Write: Hoplite-Block| FG_HQ
    HPL -->|Controlled Write: Hoplite-Block| FG_IDC
    HPL <-->|Structured JSON Triage| AI["OpenAI API<br/>(gpt-5.4-nano)"]
    HPL <-->|Long Polling + HMAC Buttons| TG["Telegram Bot<br/>(SecOps Group)"]
```

---

## 2. Firewall Pre-Flight (Least Privilege & Isolation)

### 2.1 Dedicated Block Group (Never Touch Human-Managed Groups)
- Create a dedicated address group on each firewall (e.g., `Hoplite-Block`) bound to a `DENY` `local-in-policy` (for SSL VPN) or edge `firewall policy` (for public Web/API traffic).
- **Minimum Group Size >= 1 Rule**: Many firewalls (including FortiGate) reject removing the last member of a group referenced by a policy. Seed one harmless placeholder (e.g., RFC 5737 `192.0.2.1/32`) or enforce in code that the final remaining member can never be removed.
- **Strict Object Naming Prefix**: Every automated object uses a dedicated prefix (`hpl_<IP>` or `hpl_net_<a.b.c.0>_24`). The system only mutates objects matching its own prefix and never touches manually created objects.

### 2.2 Least-Privilege REST API Account
- Create a dedicated API admin (e.g., `hoplite_api`) with **read/write permission ONLY on firewall addresses & address groups** — no system, routing, VPN, or user admin permissions.
- Restrict `trusthost` to the active defense host's fixed internal IP (e.g., `10.0.10.20/32`).
- For self-signed firewall certificates, enforce **TLS certificate SHA-256 pinning** and verify the device serial number on connection.

### 2.3 (Optional) Dual-Path Event Ingestion
- **HQ SSL VPN**: Combine Syslog → Wazuh `alerts.json` with FortiGate `Automation Stitch` HTTPS Webhook (triggered on SSL VPN login failure `logid=0101039426`). Deduplicate both paths via a deterministic SHA-256 event key for sub-second alerting with zero missed events.
- **IDC Web / WAF**: Radware Alteon / AppWall streams Syslog into ELK (`waf-*`), while IIS/Nginx ships access logs via Filebeat (`filebeat-*`). The defense host correlates both on a 60-second loop.

---

## 3. Authoritative Allowlists with Integrity Checks

Maintain two plain-text/Markdown allowlist files protected by a `SHA256SUMS` manifest:

1. **Public Allowlist (`allowlist-public.md`)**:
   - Office/DC egress IPs, partner gateways, payment/cloud webhook callbacks.
   - Official search engine and social platform crawler CIDRs (e.g., Googlebot, Meta Crawler).
2. **Reserved & Private Exclusion List (`allowlist-reserved.md`)**:
   - RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), CGNAT (`100.64.0.0/10`), Loopback (`127.0.0.0/8`), Link-local (`169.254.0.0/16`), Multicast, and documentation ranges.

> **Fail-Safe Principle**: Re-verify `SHA256SUMS` and non-empty content on every polling cycle. If allowlists are missing, corrupted, empty, or stale, the service **halts all automated firewall writes immediately**.

---

## 4. Three-Tier Asset Registry

Classify all external-facing hostnames into three tiers to inform AI triage and confidence boosting:

| Asset Tier | Definition | Example Hosts | Confidence Boost (Attack Only) |
|---|---|---|---|
| **`allowlist_only`** | Internal admin consoles, BI, and services restricted to allowlisted IPs | `admin.example.com`, `bi.example.com` | **+15%** |
| **`public_core_api`** | Public core APIs, authentication, member & billing portals | `api.example.com`, `member.example.com` | **+5%** |
| **`public_web`** | Active marketing sites, portals, and static event pages | `www.example.com`, `event.example.com` | **+0%** |
| **`unlisted_or_fallback`** | Legacy/retired hostnames or bare IP hits (typically 200 homepage fallback) | `203.0.113.10` | **+5%** |

> **Golden Rule**: Confidence boost is applied **ONLY when AI already concludes `is_attack = true`**. Benign traffic (`is_attack = false`) is never boosted into an attack simply because it hits a core API.

---

## 5. Supporting Infrastructure

- **Read-Only ELK API Key**: Grant `read` only on target index patterns (`waf-*`, `filebeat-*`, `syslog-*`, `winlogbeat-*`).
- **Local GeoIP Fallback**: Install `mmdblookup` + MaxMind GeoLite2-Country `.mmdb` locally. Use WAF GeoIP first; fall back to local `mmdblookup` only when missing or `UNKNOWN`.
- **AI API Key**: Provision a dedicated OpenAI API key with a monthly spend cap (fast, low-cost models like `gpt-5.4-nano` with Structured Outputs keep costs minimal).
- **Telegram Bot**: Create a dedicated bot via `@BotFather`, add it to your SecOps group, and maintain a numeric `user_id` approver allowlist. To allow direct file uploads in a group (for IoC hunting), make the bot a Group Admin or disable Privacy Mode in `@BotFather`.
- **Least-Privilege Runtime**: Run under a dedicated Linux service account (`hoplite`), store secrets in a `chmod 700` directory with `chmod 600` token files, and manage via `systemd` with `MemoryMax=512M`.
