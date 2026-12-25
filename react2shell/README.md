# React2Shell

Indicators for requests and files aimed at **React2Shell**, seen by a network of low-interaction honeypots that imitate unpatched Windows servers. Nothing sent to a honeypot is ever executed. Last update: **2026-12-25**.

| File | What it holds |
|---|---|
| `ips.txt` | 26 addresses seen sending exploit requests (one per line) |
| `ips.csv` | all 30 addresses, with kind (`exploit` or `scan`: only probes or tool checks), first and last seen, request count and user agents |
| `hashes.csv` | 10 captured files: SHA-256, file name, type, size, download URL, VirusTotal and sandbox links, family |
| `urls.csv` | 10 download URLs (query strings removed) and the file each served |
| `c2.csv`, `c2.txt` | 0 command-and-control endpoints (host:port) an analyst recovered from the code of a captured file by static analysis; the file was never run and the address never contacted. The file itself may be withheld, then sha256 is empty. Columns: value, ip, port, sha256, family_or_label (a short description, not an attribution), first_seen (day the file was first captured), method |
| `stix.json` | the same as a STIX 2.1 bundle, TLP:CLEAR (TLP 2.0 marking), one campaign for this vector, a sighting per address, infrastructure for download hosts and C2 endpoints; address and URL indicators expire 30 days after the last activity |
| `campaign.md` | write-up of an operation seen under this vector |

See the top-level README for how to read these files. Many addresses are other people's compromised servers; use them for detection and short-lived blocks. Attribution is a hypothesis, never a finding.
