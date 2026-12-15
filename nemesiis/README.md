# NemesIIS (CVE-2026-142748)

Indicators for requests and files aimed at **NemesIIS (CVE-2026-142748)**, seen by a network of low-interaction honeypots that imitate unpatched Windows servers. Nothing sent to a honeypot is ever executed. Last update: **2026-12-15**.

| File | What it holds |
|---|---|
| `ips.txt` | 104 addresses seen sending exploit requests (one per line) |
| `ips.csv` | all 105 addresses, with kind (`exploit` or `scan`: only probes or tool checks), first and last seen, request count and user agents |
| `hashes.csv` | 58 captured files: SHA-256, file name, type, size, download URL, VirusTotal and sandbox links, family |
| `urls.csv` | 38 download URLs (query strings removed) and the file each served |
| `stix.json` | the same as a STIX 2.1 bundle, TLP:CLEAR, one campaign for this vector |

See the top-level README for how to read these files. Many addresses are other people's compromised servers; use them for detection and short-lived blocks. Attribution is a hypothesis, never a finding.
