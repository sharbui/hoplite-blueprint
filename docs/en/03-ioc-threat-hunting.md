# 03 — IoC Threat Hunting Pipeline (3-Stage Funnel)

[English](03-ioc-threat-hunting.md) | [繁體中文](../../docs/zh-TW/03-ioc-threat-hunting.md)

In real operations, Indicators of Compromise (IoCs) arrive in every imaginable format: CERT email advisories, messy chat pastes, legacy Big5/CP950 Excel CSVs, and defanged text (`1[.]2[.]3[.]4`, `hxxps://evil[.]com`). Forcing analysts into a rigid CSV schema guarantees the workflow gets abandoned.

Hoplite uses a **"format-agnostic intake → 3-stage funnel cleaner → one-click multi-index hunt & block"** pipeline.

---

## 1. End-to-End Pipeline

```mermaid
flowchart LR
    subgraph IN["Multi-Channel Intake (Any Format)"]
        A1["Email Automation (e.g., Workspace Studio)<br/>→ Cloud Drive → Server inbox/ Folder"]
        A2["Telegram Direct Upload (.csv / .txt / .tsv)"]
        A3["Telegram /ioc check Paste or Reply"]
    end

    subgraph FUNNEL["3-Stage Funnel Parser"]
        F1["Stage 1: Auto Encoding (UTF-8/Big5)<br/>+ Refang + Regex Extraction"]
        F2["Stage 2: Deterministic Guardrails<br/>Drop Private / Allowlist / Own Assets / File Exts / Benign Refs"]
        F3["Stage 3 (Optional): AI Semantic Refiner<br/>Strip News/Vendor Links + Summary & Tags"]
    end

    subgraph ACT["Human Confirmation & Multi-Index Hunt"]
        C1["Standardized CSV + TG Preview Card<br/>[Scan 7d] [Scan 30d] [Discard]"]
        C2["Hunt Across 4 ELK Index Groups<br/>waf-* / filebeat-* / syslog-* / winlogbeat-*"]
        C3["Markdown Report + Hit Summary Table<br/>+ One-Click [Block IDC / HQ] Buttons"]
    end

    IN --> F1 --> F2 --> F3 --> C1 --> C2 --> C3
```

---

## 2. Inside the 3-Stage Funnel

### Stage 1: Format-Agnostic Extraction
- **Auto Encoding Detection**: Tries `UTF-8-BOM` → `UTF-8` → `CP950/Big5` → `Latin-1` automatically.
- **Automatic Refanging**: Restores `[.]`, `(.)`, `hxxp://`, `hxxps://`, and `[:]` back to canonical forms.
- **Column-Independent Regex Extraction**: Extracts five indicator types regardless of column order or surrounding prose:
  - `ipv4`, `cidr` (`/16`–`/32` only; rejects overly broad `/8` ranges), `domain`, `url_path` (non-root suspicious paths like `/shell.php`), and `hash` (MD5/SHA1/SHA256, rejecting pure digits).

### Stage 2: Deterministic Safety Guardrails
- Drops non-global IPs (private/reserved/loopback/multicast).
- Drops any IP/CIDR overlapping the dual allowlists.
- Drops your own registered domains (`AssetRegistry`) so victim/self URLs in advisories are never hunted or blocked as malicious.
- Drops filename-extension false positives (`index.php`, `config.json`, `setup.exe`) and benign reference sites (`virustotal.com`, `cve.org`, `mitre.org`, `github.com`, `w3.org`).

### Stage 3: Optional AI Semantic Refiner
- Clean list inputs (short average line length) **skip AI completely** (zero latency, zero cost).
- Narrative advisories (longer prose lines) optionally invoke a lightweight Structured-Output model (`gpt-5.4-nano`) to drop benign news/vendor references and generate a concise summary and short tags.

---

## 3. Folder-Based Inbox State Machine (Cloud Drive Friendly)

When security policy prohibits giving the defense host direct email credentials, route advisory attachments from email automation (e.g., Google Workspace Studio / Power Automate) → Cloud Drive → one-way `rclone` sync into `inbox/`:

```text
data/ioc/
├── inbox/        # External drop zone (waits >= 3s file mtime stability before pickup)
├── processing/   # In-flight staging
├── parsed/       # Standardized CSV output (type, value, tag, batch_id)
├── done/         # Archived source files
├── failed/       # Quarantined parse failures
└── reports/      # Generated Markdown hunting reports
```

---

## 4. Multi-Index ELK Hunting

When an operator clicks **Scan 7d** or **Scan 30d**, Hoplite maps each indicator type to the appropriate ELK fields across all available log indices:
- **`waf-*`**: `Source.ip`, `DestinationHost`, `URI` (with automatic WAF timezone offset compensation).
- **`filebeat-*` (IIS + Nginx)**: `network.forwarded_ip`, `source.ip`, `destination.domain`, `url.path`, `url.original`.
- **`syslog-*`**: `source.ip`, `destination.ip`, and full-text `message`.
- **`winlogbeat-*`**: `source.ip`, `destination.ip`, `dns.question.name`, `file.hash.*`, and `message`.

Results are returned as a compact hit table + downloadable `.md` report, with one-click **Block IDC / Block HQ** buttons for every hit IPv4.
