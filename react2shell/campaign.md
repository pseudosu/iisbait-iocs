# React2Shell scan-node kit (CVE-2025-55182)

An operation that exploits React Server Components servers, turns each hit into a "scan node", and mines the host for secrets. Seen against a honeypot on the dates in the main README. Everything below was captured from the attacker's own scripts; nothing was run.

## What it does

- The exploit is a multipart Flight request whose chunk resolves `$1:__proto__:then` (boundary string `bissa_cve_boundary`). It runs a recon script on the target and reads the result back through the error digest.
- A hit is recruited with `node_boot.sh`, which downloads the scanner, registers the host with the operator (`POST /intake/node`), harvests readable `.env` and credential files once, then loops: it asks the server for domains it has not handed out before (a "claims" table) and scans them with the same exploit.
- A one-shot script (`helena_dig.py`) reads AI-tool and developer credentials from the target: `~/.codex/auth.json`, `~/.claude/.credentials.json`, `.git-credentials`, `gh` hosts, `.netrc`, `.npmrc`, AWS keys, SSH keys and shell history, and posts each file to `/intake/file`, where a "vault" extractor mines it. It names specific victims by domain.
- The operator's panel presents as a "keysdash" sign-in page.

## Infrastructure

Command and payload host (a Cloudflare quick tunnel):

- `range-miscellaneous-wrapped-terminology.trycloudflare.com`

Operator token, as it appears in the scripts (`?k=`):

- `QmvpwitQ95mYKi3mEqNQ-oWU7RcQHyvi`

Endpoints: `/payload/<file>?k=<token>` (downloads), `/intake/node`, `/intake/hit`, `/intake/file`, `/claim`, `/report`. A newer variant talks to `http://<host>:8099`.

## Files

| File | SHA-256 |
|---|---|
| `db_stage.sh` | `24772fd4b5c4136d859171e01a2cae7d289c557a3e40073af5f7ab7126ac3937` |
| `node_boot.sh` | `a64b335b1a30f64c65bf9bce46f7bbf4977f944083c3271c472451de6b624ff1` |

Working directory on a node: `/tmp/.knode`; marker files `/tmp/.hd_once` and `/tmp/.fz_once`.

## Addresses that sent the exploit to the honeypot

- `1.14.75.247`
- `109.123.250.11`
- `119.28.22.72`
- `12.111.31.98`
- `142.165.131.5`
- `144.91.106.106`
- `146.59.144.68`
- `149.245.195.43`
- `16.112.244.240`
- `161.35.148.247`
- `161.97.178.227`
- `161.97.78.198`
- `165.22.218.222`
- `167.224.64.134`
- `172.238.221.138`
- `185.156.138.51`
- `185.242.3.103`
- `198.58.111.247`
- `199.46.117.254`
- `212.54.182.42`
- `24.51.54.236`
- `34.61.29.137`
- `43.128.131.76`
- `43.156.238.207`
- `43.156.55.233`
- `43.173.30.97`
- `45.138.12.74`
- `46.105.77.141`
- `51.222.50.172`
- `64.89.162.140`
- `76.13.155.56`
- `78.46.69.40`
- `8.218.234.19`
- `91.92.47.16`
- `92.5.50.60`

These are likely compromised hosts acting as scan nodes, not the operator.
