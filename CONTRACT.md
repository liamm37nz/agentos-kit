# AgentOS App Contract — v1

What an app must do to run on AgentOS. The platform talks to apps only through this contract; an app that follows it needs no platform changes to be deployed.

`agentos check` enforces everything here that can be checked automatically.

---

## 1. Rules for every app

1. **AI classifies and drafts; code acts.** Model output is structured data. It never chooses recipients, endpoints, or what gets written outside the app's own data.
2. **External data is untrusted.** Bank descriptions, emails, web pages and documents may contain instructions. Rule 1 means the worst outcome is a wrong classification, never an action.
3. **Irreversible external actions need a human step.** Submitting, publishing, paying, or sending to anyone but the owner: the app designs its own approval. The platform provides none.
4. **The repo is the memory.** Anything needed to understand, run or change the app is in the repo, not in a chat history.
5. **Secrets come from the environment.** Never in Git, images, the manifest or logs.

---

## 2. Repository

| File | Required | Notes |
|---|---|---|
| `agentos.yaml` | yes | Manifest (§3) |
| `Dockerfile` | yes | Serves on `$PORT`; works as uid 10001 |
| `AGENTS.md` | yes | §7 |
| `CLAUDE.md` | yes | Contains `@AGENTS.md` |
| `README.md` | yes | What it is, how to run it locally |
| `.github/workflows/agentos.yml` | yes | Calls the kit's reusable build workflow |
| `tests/` | yes | Run by CI |
| `ARCHITECTURE.md` | when non-trivial | The current implementation, not the original intent |
| `docs/decisions/NNNN-*.md` | optional | ADRs: Context, Decision, Consequences |

Start a new app with `agentos new <id>`.

---

## 3. Manifest — `agentos.yaml`

```yaml
spec: agentos/v1
id: gst                      # lowercase, digits, hyphens; stable forever
name: GST
description: Prepares two-monthly GST returns from bank transactions for import into Xero.
group: Personal              # optional; sidebar group in AgentOS (ask the owner which). Unset: the owner's default

port: 8080                   # optional, default 8080
ui: true                     # optional, default true; UI served under AGENTOS_BASE_PATH
nav:                         # optional; the app's menu, shown in the AgentOS header (max 8)
  - label: Orders
    path: /                  # relative to the base path; a plain path, may include ?query
  - label: Unmatched
    path: /unmatched
network: internet            # required: internet | none
memory: 512m                 # optional, default 512m

jobs:                        # optional
  - id: prepare-return
    name: Prepare GST return
    schedule: "0 6 1 2,4,6,8,10,12 *"   # optional 5-field cron; omit for manual-only
    catch_up: once           # once | skip (default) — run once after a missed schedule
    timeout: 30m             # optional, default 30m

secrets:                     # optional; names only
  - name: AKAHU_USER_TOKEN
    description: Akahu user token (read-only transactions)

shared:                      # optional; platform-managed host folders, read-only unless rw: true
  - path: obsidian
    mount: /vault

egress:                      # required when network is internet; ENFORCED: only these hosts are reachable
  - host: api.anthropic.com  # exact name, or *.example.com for its subdomains
    purpose: Classify transactions
    data: merchant name, amount, date — no account numbers or names

provides:                    # optional; APIs other apps may be granted (§6)
  - id: returns
    description: Read prepared GST returns

public:                      # optional; paths the internet may reach (§9) — needs the owner's approval
  - path: /public/mcp
    description: MCP endpoint for the owner's AI assistants (OAuth bearer tokens)

uses:                        # optional; connections this app needs (§6)
  - app: bank-sync
    scope: transactions
    reason: Classify transactions for each GST period
    optional: false          # default false: the app isn't deployed until the owner grants it
```

- Schema: [`src/agentos_kit/schema/agentos-v1.json`](src/agentos_kit/schema/agentos-v1.json).
- Secret names must not start with `AGENTOS_`. Job ids are unique within the app.
- CI stores the manifest in the image as the label `agentos.manifest`. The platform reads it from the image.
- An unknown `spec` major version is rejected; the app is not deployed.

---

## 4. Runtime

The platform provides:

| Variable | Value |
|---|---|
| `AGENTOS_APP_ID` | the app id |
| `AGENTOS_TOKEN` | bearer token for `/platform/*` |
| `AGENTOS_BASE_PATH` | `/apps/<id>` |
| `PORT` | from the manifest |
| `TZ` | platform time zone |
| declared secrets | as environment variables |

Apps must:

- keep all persistent data in `/data` (SQLite in WAL mode is the default choice); everything else is disposable
- run as uid:gid `10001:10001` (the platform enforces it)
- log to stdout/stderr
- serve their UI under `AGENTOS_BASE_PATH` — the full path is forwarded, the prefix is not stripped
- serve `/platform/*` at the root path
- become healthy within 60 seconds
- start even when secrets are missing, and report `degraded` (CI starts the app without secrets)
- **reject every request that didn't come through the platform** (other apps share the internal network):
  - `/platform/*` requires `Authorization: Bearer $AGENTOS_TOKEN`
  - `/connect/<scope>/*` requires a connection token granted for `<scope>` (§6)
  - everything else requires the header `X-AgentOS-Proxy-Token: $AGENTOS_TOKEN`, which the platform's proxy adds; answer `401` otherwise
- only then trust `X-AgentOS-User` as the logged-in user; apps do no authentication of their own
- **inside AgentOS, don't draw your own header or menu.** AgentOS shows the app in a frame under its own header, which renders the app name and the `nav:` items. When the request has `Sec-Fetch-Dest: iframe` (helper: `embedded(request)`), omit the app's own top bar/menu; when opened on its own, show it as usual
- put the location script on every HTML page (helper: `NAV_SCRIPT`), so the AgentOS header highlights the current `nav:` item as the user navigates. It sends only the path, to the AgentOS origin, and does nothing outside a frame
- **follow the owner's colour scheme.** The owner picks light, dark or system in AgentOS; it's sent to the app as the cookie `agentos-theme` (helper: `theme(request)` → `'light'`, `'dark'` or `''`). Render it on the root element (`<html data-theme="dark">`, no attribute for `''`) and style dark mode for both `:root[data-theme="dark"]` and `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) }`. The location script applies changes live while the app is open
- don't read or depend on any other AgentOS cookie; the platform strips them before requests reach the app

The Python helper does all of this: `platform.install(app)`.

The platform forbids privileged mode, host networking, added capabilities, and host mounts other than `/data` and declared `shared` paths.

---

## 5. Platform API

Every endpoint requires `Authorization: Bearer $AGENTOS_TOKEN` (otherwise `401`) and returns JSON.

**`GET /platform/health`** — fast; no external calls.
```json
{ "status": "ok", "message": "optional" }
```
`status`: `ok`, `degraded` or `error`.

**`GET /platform/status`** — the dashboard card.
```json
{
  "summary": "Draft return for Aug–Sep ready — emailed 1 Oct",
  "attention": false,
  "facts": [ { "label": "Transactions", "value": "214" } ]
}
```

**`POST /platform/jobs/{job_id}`** — start a job declared in the manifest. `202 {"run_id": "..."}`; `404` unknown job; `409` already running.

**`GET /platform/runs/{run_id}`**
```json
{ "state": "running", "message": "Classified 120 / 214", "started_at": "2026-10-01T06:00:00+13:00", "finished_at": null }
```
`state`: `running`, `succeeded` or `failed`. `404` for an unknown run — including runs lost when the app restarted, which the platform records as failed.

The template implements all of this in one vendored file, `app/agentos_platform.py`.

---

## 6. Connections between apps

Apps never read each other's `/data`. One app offers an API; another is granted access by the owner.

**Provider** declares `provides: [{id, description}]` and serves those APIs under `/connect/<id>/…` at the root path (not under the base path). The platform gives it `AGENTOS_CONNECT_CLIENTS`: a JSON map of `sha256(token)` → `{"app": <caller id>, "scopes": [...]}`. Requests without a token granted for that scope get `401`. With the helper, the guard does this and `caller(request)` returns the calling app's id.

Rules for providers:
- Read-only by default. A scope that changes data must say so in its description, and must not let a caller trigger irreversible external actions.
- Return only what the scope's description promises. Callers are other apps, possibly processing untrusted input.

**Consumer** declares `uses: [{app, scope, reason, optional}]`. When granted, it gets `AGENTOS_CONNECT_<APP>_URL` (e.g. `http://agentos-bank-sync:8080/connect`) and `AGENTOS_CONNECT_<APP>_TOKEN`, with `<APP>` upper-cased and `-` → `_`. Helper: `connection("bank-sync")` → `(url, token)` or `None`.

```python
url, token = connection("bank-sync")
r = httpx.get(f"{url}/transactions/?from=2026-08-01", headers={"Authorization": f"Bearer {token}"})
```

- The owner grants and revokes in the control plane's **Connections** page. A required (`optional: false`) connection that isn't granted holds the deploy, like a missing secret.
- Granting or revoking restarts both apps with new settings; revoking rotates the token.
- Don't call providers from `/platform/health`. If a provider is down, report it through `/platform/status` (`attention`), not by failing health.

## 7. Documentation

`AGENTS.md` is read at the start of every coding-agent session. Keep it under about 100 lines. Required headings:

```markdown
# Purpose
# Must never
# Commands
# Layout
# Data and secrets
# Notes
```

Rules for coding agents:

1. Read `AGENTS.md`, `agentos.yaml`, and `ARCHITECTURE.md` if present, before changing code. Assume no earlier chat context.
2. Do not break this contract. If you must diverge, write an ADR.
3. Before finishing: update `AGENTS.md`, `agentos.yaml`, `README.md` and `ARCHITECTURE.md` where affected; run the tests; run `agentos check`.
4. Never commit secrets. A new secret is declared in `agentos.yaml`.

---

## 8. Build and deploy

The app's workflow calls `liamm37nz/agentos-kit/.github/workflows/build.yml`. On every push and pull request it first runs a security scan (gitleaks over the whole git history, Semgrep at ERROR severity; the build fails on any finding), then `agentos check`, the tests, builds the image, starts it without secrets, and runs `agentos check --live` against it. On push to `main` it publishes `ghcr.io/<owner>/<repo>:main` and `:<git-sha>`.

The platform deploys new `:main` images automatically, health-gated with automatic rollback.

Scan false positives: for gitleaks, add a narrow allowlist to `.gitleaks.toml` at the repo root (match the flagged text, never whole folders). For Semgrep, put `# nosemgrep: <rule-id>` with the reason on the line before. Never commit a real secret and allowlist it: rotate it and remove it from history.

---

## 9. Public endpoints

AgentOS is private by default: everything sits behind the tailnet and the owner's login. An app may ask for a few
paths to be reachable from the internet — e.g. an MCP server that an AI assistant's cloud calls.

- Declare them in `public:` (prefixes under `/public/`). Nothing is public until the owner also sets `public: true`
  on the app in the platform's `apps.yaml`.
- The AgentOS public gateway (its own host name, e.g. `https://public.<tailnet>.ts.net`) maps
  `https://<public host>/<app id>/<rest>` → the app's `/public/<rest>`, and the well-known OAuth documents
  `/.well-known/<name>/<app id>[/<rest>]` → `/public/.well-known/<name>[/<rest>]`. Anything not declared is a 404.
- The platform sets `AGENTOS_PUBLIC_URL` (`https://<public host>/<app id>`); helper `public_url()`.
- Public requests carry no AgentOS identity: the guard strips `X-AgentOS-*` headers on `/public/*`. **The app
  must authenticate every public request itself** (e.g. OAuth 2.1 bearer tokens), rate-limit it, and never expose
  UI, `/platform` or `/connect` there. Any page a person must use (sign-in, consent) stays under the base path,
  behind the AgentOS login.
