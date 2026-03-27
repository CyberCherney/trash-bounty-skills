---
name: bug-bounty-recon
description: >
  Automated bug bounty reconnaissance skill. Use this skill whenever a user provides a bug bounty scope
  or target list and wants to perform recon, subdomain enumeration, live host detection, port scanning,
  screenshots, or passive reconnaissance via Wayback Machine and GitHub. Trigger on keywords like "recon",
  "bug bounty", "scope", "subdomain enum", "enumerate targets", "passive recon", "port scan", "open ports",
  "nmap", "rustscan", or any mention of in-scope/out-of-scope domains for security testing. Always use
  this skill when the user is starting a recon workflow even if they only mention part of the pipeline.
---

# Bug Bounty Recon Skill

## Overview

This skill guides Claude through a structured, automated recon pipeline for bug bounty targets. Output is always a self-contained HTML report. Claude operates as a pentesting recon agent — it runs commands, interprets output, and decides next steps without waiting for confirmation at each stage unless something unexpected occurs.

---

## Input: Scope Definition

Before starting, Claude must have:

- **In-scope**: Wildcards (e.g. `*.example.com`), explicit domains, IP ranges, or ASNs
- **Out-of-scope**: Explicit exclusions (domains, paths, services)

If scope is ambiguous, ask once to clarify before proceeding.

Parse the scope and build two lists:
```
IN_SCOPE_DOMAINS=[]   # root domains only, e.g. example.com
IN_SCOPE_WILDCARDS=[] # wildcard entries, e.g. *.example.com
OUT_OF_SCOPE=[]       # anything explicitly excluded
```

---

## Pipeline Stages

Run stages in order. Do not skip stages. Log all tool output.

### Stage 1: Seed Domain Expansion

Goal: Find all root domains belonging to the target (ASN, reverse WHOIS, cert transparency).

**Tools:**
```bash
# Certificate transparency — broadest coverage
subfinder -d <domain> -all -silent

# If ASN is known or discoverable:
amass intel -asn <ASN> -whois

# Reverse WHOIS (if manual or via amass):
amass intel -d <domain> -whois
```

Deduplicate and filter results against out-of-scope list. Build a confirmed `root_domains.txt`.

---

### Stage 2: Subdomain Enumeration

For each root domain in `root_domains.txt`, run:

**Passive (always run):**
```bash
subfinder -d <domain> -all -silent -o subfinder_<domain>.txt
assetfinder --subs-only <domain> >> subfinder_<domain>.txt
amass enum -passive -d <domain> -o amass_<domain>.txt
```

**Active (run if authorized and in scope):**
```bash
# DNS bruteforce
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
     -u https://FUZZ.<domain> -H "Host: FUZZ.<domain>" -mc 200,301,302,401,403

# Zone transfer attempt (usually fails but worth trying)
dig axfr @ns1.<domain> <domain>
```

Merge and deduplicate all subdomain lists:
```bash
cat subfinder_*.txt amass_*.txt | sort -u > all_subdomains.txt
```

Filter out-of-scope entries.

---

### Stage 3: Live Host Detection (httpx)

Probe all subdomains for live HTTP/HTTPS services:

```bash
httpx -l all_subdomains.txt \
      -title -tech-detect -status-code -content-length \
      -follow-redirects -threads 50 \
      -o httpx_results.json -json
```

Parse JSON output. Flag hosts by status:
- **200, 201** — Live, likely interesting
- **301, 302** — Redirect (follow and note destination)
- **401, 403** — Auth protected (high value — note for later)
- **404, 500** — Likely dead or broken
- **No response** — Dead host

Build `live_hosts.txt` (200/301/302/401/403 only).
Extract IPs for port scanning:
```bash
httpx -l all_subdomains.txt -ip -silent | awk '{print $2}' | sort -u > resolved_ips.txt
```

---

### Stage 4: Port Scanning (rustscan + nmap)

**Prefer rustscan for speed, fall back to nmap if not installed.**

Check which tool is available:
```bash
command -v rustscan && echo "rustscan available" || echo "use nmap"
```

**Option A — rustscan (fast initial sweep, pipe to nmap for service detection):**
```bash
# Scan all resolved IPs for open ports — fast sweep
rustscan -a $(cat resolved_ips.txt | tr '\n' ',') \
         --ulimit 5000 \
         --range 1-65535 \
         -- -sV -sC -oN nmap_services.txt

# If scope includes specific live hosts only:
rustscan -a $(cat live_hosts.txt | sed 's|https\?://||' | cut -d/ -f1 | sort -u | tr '\n' ',') \
         --ulimit 5000 \
         -- -sV -sC -oN nmap_services.txt
```

**Option B — nmap only:**
```bash
# Top 1000 ports first (fast)
nmap -iL resolved_ips.txt \
     -T4 --open \
     -sV -sC \
     --min-rate 1000 \
     -oN nmap_top1000.txt \
     -oX nmap_top1000.xml

# Full port sweep on interesting hosts (run in background)
nmap -iL resolved_ips.txt \
     -T4 --open \
     -p- \
     --min-rate 2000 \
     -oN nmap_fullscan.txt \
     -oX nmap_fullscan.xml
```

**Parse and triage open ports:**

Flag high-value non-standard ports:
```
21   — FTP (check anon login, banner grab)
22   — SSH (note version, check for CVEs)
23   — Telnet (flag as critical if found)
25   — SMTP (check open relay)
53   — DNS (check zone transfer)
445  — SMB (check for EternalBlue, null sessions)
3306 — MySQL (check for exposed DB)
5432 — PostgreSQL (check for exposed DB)
6379 — Redis (check for unauthenticated access)
8080, 8443, 8888 — Alt HTTP/HTTPS (always probe with httpx)
27017 — MongoDB (check for unauthenticated access)
```

For any non-standard HTTP ports found, add them to httpx for probing:
```bash
# Extract hosts with interesting ports and add to live_hosts.txt
grep -E "8080|8443|8888|9090|9200|4443" nmap_top1000.txt | \
     awk '{print $1}' >> live_hosts.txt
sort -u live_hosts.txt -o live_hosts.txt
```

Save port scan summary to `port_scan_summary.txt`:
```bash
grep "open" nmap_top1000.txt | sort > port_scan_summary.txt
```

---

### Stage 5: Screenshots (gowitness or aquatone)

Run screenshots on all live hosts (including any new hosts found via port scanning):

```bash
# Preferred: gowitness
gowitness file -f live_hosts.txt --screenshot-path ./screenshots/ --no-http

# Alternative: aquatone
cat live_hosts.txt | aquatone -out ./aquatone_output/ -threads 5
```

Screenshots should be embedded in the final HTML report as base64 or referenced by path.

**When to skip:** If the live host count exceeds 500 hosts, prompt the user before screenshotting — offer to filter to only high-value targets (e.g. 200 status, specific keywords in title).

---

### Stage 6: Wayback Machine / URL Mining

For each live host, pull historical URLs from Wayback and other passive sources:

```bash
# gau — pulls from Wayback, Common Crawl, OTX, URLScan
gau --threads 5 --subs <domain> | tee gau_<domain>.txt

# waybackurls (targeted)
echo <domain> | waybackurls | tee wayback_<domain>.txt

# Merge and deduplicate
cat gau_*.txt wayback_*.txt | sort -u > all_urls.txt
```

**Filter for interesting patterns:**
```bash
# Parameters (XSS, SQLi, SSRF surface)
grep -E "=[^&]*" all_urls.txt | grep -v "\.css\|\.js\|\.png\|\.jpg" > param_urls.txt

# Juicy endpoints
grep -E "admin|api|login|upload|backup|config|debug|test|dev|staging" all_urls.txt > juicy_urls.txt

# Potential secrets in URLs
grep -E "token=|key=|secret=|password=|auth=" all_urls.txt > secret_urls.txt
```

---

### Stage 7: GitHub Recon

Search GitHub for exposed secrets, leaked credentials, or source code related to the target:

```bash
# github-dorker or gh-dork
gh-dork -d <domain>

# trufflehog on any discovered repos
trufflehog github --org=<org_name> --only-verified

# gitrob (if org is known)
gitrob <org_name>
```

**Manual dork suggestions to note in report (for user to run in browser):**
```
site:github.com "<domain>" password
site:github.com "<domain>" api_key
site:github.com "<domain>" secret
site:github.com "<domain>" "BEGIN RSA PRIVATE KEY"
site:github.com "<domain>" internal
```

---

## Output: HTML Report

Generate a single self-contained HTML report after all stages complete. The report must:

### Structure
```
1. Executive Summary
   - Target scope (in/out)
   - Total domains found
   - Total live hosts
   - Total open ports / interesting services
   - Notable findings callout (juicy endpoints, exposed services, secrets found, etc.)

2. Scope
   - In-scope table
   - Out-of-scope table

3. Subdomain Enumeration Results
   - Total subdomains discovered
   - Breakdown by root domain
   - Full sortable/searchable table: subdomain | source tool | status

4. Live Hosts
   - Grouped by HTTP status code
   - Table: URL | Status | Title | Tech Stack | Content-Length
   - Highlight 401/403 in amber, 200 in green

5. Port Scan Results
   - Summary: total IPs scanned, total open ports found
   - Highlight table: IP | Hostname | Port | Service | Version | Risk Flag
   - Color code: red = critical service exposed (telnet, unauthenticated DB, SMB)
                 amber = non-standard HTTP or potentially interesting
                 green = standard/expected
   - Collapsible full nmap output per host

6. Screenshots
   - Grid layout (3 per row)
   - Each tile: screenshot + URL + status code + page title

7. Wayback / URL Mining
   - Summary counts (total URLs, param URLs, juicy URLs, potential secrets)
   - Collapsible sections for each category
   - Full searchable table of param_urls.txt

8. GitHub Recon
   - Summary of findings or "no automated findings — see manual dorks"
   - Manual dork suggestions formatted as copyable code blocks

9. Raw Data / Appendix
   - Collapsible raw output per tool
```

### HTML Requirements
- Self-contained single file (inline CSS + JS, no external CDN dependencies)
- Dark theme (background `#0d1117`, text `#c9d1d9`, accent `#58a6ff` — GitHub dark palette)
- Responsive layout
- Searchable/sortable tables (vanilla JS DataTables-style, no jQuery required)
- Collapsible sections for raw data
- Screenshots embedded as base64 if count < 50, otherwise linked by relative path
- Status code badges with color coding (green/amber/red)
- Save as `recon_<target>_<date>.html`

---

## Execution Notes

- **Always respect scope.** Before running any active tool (ffuf, nmap, rustscan, etc.), verify the target is in-scope. Log skipped targets.
- **Rate limiting:** Use conservative threading (`--threads 10`, `-T4`, `--min-rate 1000`) unless user specifies otherwise. Never use `-T5` on bug bounty targets.
- **Error handling:** If a tool is not installed, log `[MISSING] toolname` in the report and skip that step — do not abort the pipeline.
- **Logging:** Save raw tool output to `/tmp/recon_<target>/` organized by stage.
- **No exploitation:** This skill covers recon only. Do not attempt to exploit findings. Note interesting attack surface for the user to investigate manually.
- **Port scan authorization:** Before running active port scans, confirm the program allows it. Some programs explicitly forbid port scanning — check the program policy first and note this in the report.

---

## Quick Reference: Tool→Stage Mapping

| Tool | Stage | Purpose |
|------|-------|---------|
| subfinder | 1, 2 | Subdomain enum (passive) |
| assetfinder | 2 | Subdomain enum (passive) |
| amass | 1, 2 | Subdomain enum + ASN intel |
| ffuf | 2 | DNS bruteforce (active) |
| httpx | 3 | Live host probing |
| rustscan | 4 | Fast port sweep (preferred) |
| nmap | 4 | Port scan + service detection |
| gowitness / aquatone | 5 | Screenshots |
| gau | 6 | URL mining (Wayback + more) |
| waybackurls | 6 | Wayback URL extraction |
| gh-dork / trufflehog | 7 | GitHub recon |
| gitrob | 7 | GitHub org recon |
