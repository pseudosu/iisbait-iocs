# Observed exploitation indicators, by vector

Indicators collected by low-interaction honeypots that imitate unpatched Windows servers (IIS, ASP.NET, SharePoint). Sensors in several regions contribute to the same set. Nothing sent to a honeypot is ever executed. Updated automatically. Last update: **2027-01-01**.

Each vector is the thing the attack was aimed at, taken from the request that carried it. A request that matches several is filed under the first of the list below; a captured file is listed under every vector whose request delivered it, and an extracted file under its parent's. Every file that a request held itself is listed (plain text is not). A file that was only downloaded, or that was packed in another one, and every download link needs proof first: VirusTotal, a sandbox or our own analysis calls the file malicious.

| Vector | Directory | Addresses | Files | URLs |
|---|---|---|---|---|
| NemesIIS (CVE-2026-142748) | [`nemesiis/`](nemesiis/) | 1173 | 1689 | 111 |
| IIS2Bleed (CVE-2026-145705) | [`iis2bleed/`](iis2bleed/) | 10 | 0 | 0 |
| SharePoint (ToolShell and related) | [`sharepoint/`](sharepoint/) | 151 | 1 | 0 |
| React2Shell | [`react2shell/`](react2shell/) | 59 | 11 | 11 |
| Other exploit activity | [`other/`](other/) | 2128 | 404 | 67 |

`all/` holds the same rows for every vector in one file each, with a `vector` column, and one STIX 2.1 bundle (also at `stix/bundle.json`). `c2.csv` lists command-and-control endpoints that an analyst read out of the code of a captured file by static analysis (never run, never contacted); each is a confirmed finding about that file, and a label there describes the file, it does not attribute it.

## Read this before blocking

- Many source addresses are **other people's compromised servers**, not the attacker's own. Expect them to change hands. Use them for detection and short-lived blocks, not as permanent evidence against an owner.
- Kind `scan` means the address only probed or ran a tool check; kind `exploit` means it sent an exploit request.
- Download URLs point at attacker infrastructure or abused cloud storage. Do not open them on a machine you care about. Handle files in an isolated environment.
- Attribution is a hypothesis: where a family or an operation is named, it is a possible overlap with the named public report.

The NemesIIS (CVE-2026-142748) indicators have their own, richer repository.

## Changes

- 2026-12-28: files that were only downloaded or unpacked, and all download links, are listed only with proof that the file is malicious. Entries without it were removed.
- 2026-12-16: STIX bundles use the official TLP 2.0 TLP:CLEAR marking-definition (`marking-definition--94868c89-83c2-464b-929b-a1a8aa3c8487`) instead of a homemade statement marking, and file object ids follow the spec (UUIDv5). Ids of those objects changed once. New: a sensor identity, sightings, infrastructure objects, `valid_until` on address and URL indicators, and the bundle at `stix/bundle.json`.

Provided as is. Released under CC0 1.0: use freely.
