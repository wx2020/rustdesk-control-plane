# Official RustDesk client API-server compatibility analysis

> Scope: read-only analysis of the vendored client/server snapshots in this repository.
> Client snapshot: `vendor/rustdesk/Cargo.toml` = `1.4.9`; server snapshot: `vendor/rustdesk-server/Cargo.toml` = `1.1.17`.
> All hostnames/addresses below are placeholders (`<API_ORIGIN>`, `<ID_SERVER>`, `<RELAY_SERVER>`, `api.example.invalid`).
> No specific deployment, credential or network-topology information is recorded here.

## 1. Conclusion

**Yes — the vendored client contains a full HTTP API client implementation.** It is not hbbs protocol traffic: the client builds URLs by concatenating the configured `api-server` value with `/api/...` and sends ordinary HTTP requests through `reqwest` (Rust) or `package:http` (Flutter/Dart). The table below lists 37 concrete paths (35 if `/api/audit/{conn,file,alarm}` is collapsed into one template); counting the extra `HEAD /api/login-options` probe gives 38 method+path pairs. They are spread across the Flutter UI layer, the Rust background sync layer, and the legacy Sciter UI.

**MVP is 7 method+path pairs (6 paths; `GET` and `HEAD` on `/api/login-options` count separately)**: `GET` + `HEAD /api/login-options`, `POST /api/login`, `POST /api/currentUser`, `POST /api/logout`, `GET /api/ab`, `POST /api/ab` (legacy address-book mode). "Full basic compatibility" (login + modern/shared address book + groups + heartbeat/sysinfo) is about 20 more-focused pairs; adding every optional/scenario-triggered provider brings the total to 37 paths / 38 method+path pairs.

**The official OSS hbbs/hbbr has no HTTP API server at all.** In the vendored server tree the only `/api/` strings are *outbound* policy calls to this project's control plane (`vendor/rustdesk-server/src/policy.rs:80-81`). The "API server" is a separate service (Pro uses port 21114; OSS has none); the client only needs it for account, address book, groups and optional telemetry.

## 2. How this was confirmed (search commands and results)

All commands were run from the repository root; they are read-only.

```bash
# API URLs in client source, any file type (excluding localisation)
grep -rIn --exclude-dir=.git -E "['\"]/api/|/api/[a-zA-Z0-9_{}:/.\$-]+" vendor/rustdesk \
  | grep -vE 'lang/|learn\.microsoft|docs\.microsoft|api/win|example\.com/api/login'

# Configuration/entry points
grep -rn --include='*.rs' -E 'api_server|api-server' vendor/rustdesk | head -100
grep -rn --include='*.dart' -E 'mainGetApiServer|apiServer' vendor/rustdesk/flutter/lib

# Auth token transport
grep -rIn --exclude-dir=.git -E 'api[-_]token|access_token|Authorization|Bearer' \
  vendor/rustdesk/src vendor/rustdesk-server/src | head -120

# Server side: is there an HTTP API endpoint implementation?
grep -rIn --exclude-dir=.git -E '"/api/|/api/[a-zA-Z]' vendor/rustdesk-server vendor/rustdesk-server-demo
# -> only policy.rs:80-81 (outbound), no server route registration
```

Representative hits (the URLs are assembled at each call site, so a plain `grep '/api/'` alone would miss many of them):

- `vendor/rustdesk/flutter/lib/models/user_model.dart:73,177,195,243` — currentUser / logout / login / login-options
- `vendor/rustdesk/flutter/lib/models/ab_model.dart:233,265,297,1010,1064,1433,1500,1551,1584,1755,1780,1813,1837,1860`
- `vendor/rustdesk/flutter/lib/models/group_model.dart:105,161,226`
- `vendor/rustdesk/src/hbbs_http/account.rs:155,175,186`; `sync.rs:284,333`; `record_upload.rs:34,100`
- `vendor/rustdesk/src/common.rs:1123`; `core_main.rs:630`; `ui_interface.rs:1102`; `plugin/callback_msg.rs:283`
- `vendor/rustdesk/src/ui/index.tis:1541,1599,1639,1652`; `ab.tis:650,669`
- `vendor/rustdesk/flutter/lib/common/widgets/dialog.dart:1773`; `models/model.dart:1241-1301`

## 3. How the client picks the API server (affects deployment shape)

- `vendor/rustdesk/src/common.rs:1047-1084` `get_api_server(api, custom)`:
  - if `no_register_device` is set → empty (API disabled);
  - explicit `api-server` option wins;
  - otherwise it is derived from the ID server by lowering the port by 2 (`increase_port(custom, -2)`), which is why Pro conventionally uses 21114 next to hbbs 21116;
  - fallback is the public `https://admin.rustdesk.com`;
  - a `https://...:21114` value has `:21114` stripped unless a built-in option is set (so do not publish a TLS endpoint on 21114; use a normal 443 URL).
- `common.rs:1086-1090` `is_public()` — audit/heartbeat/sysinfo are deliberately skipped for public rustdesk.com URLs.
- `flutter/lib/common.dart:3610,3635-3641` — the UI requires the value to start with `http://` or `https://` and strips a trailing `/`. Changing it while logged in logs out from the old server (`common.dart:3643-3656`).
- `vendor/rustdesk/src/hbbs_http/http_client.rs:125-200` and `common.rs:1392-1406` — the client issues a `HEAD <api>/api/login-options` probe to choose the TLS backend and whether to accept an invalid certificate, and can fall back to a raw TCP proxy path. A reverse proxy must answer HEAD sanely.
- `flutter/lib/utils/http_service.dart:20-45,125-145` — on desktop, requests may be executed by the Rust HTTP stack rather than Dart; both paths carry the same headers.

## 4. Layer / priority legend

- **M — MVP hard requirement**: without these the official client cannot log in and/or cannot synchronise the address book.
- **S — strongly recommended**: needed for configuration delivery, heartbeat-driven features, or the modern (shared) address-book mode; absence usually degrades silently rather than breaking login.
- **O — optional / scenario-triggered**: OIDC, group browsing, audit, recording upload, deployment CLI, plugin signing, Web client, and Pro management-plane APIs. Some are Pro-private; the open-source client only calls them in specific situations.

Authentication legend:

- `Bearer(user)` = `Authorization: Bearer <access_token>` from local option `access_token` (`flutter/lib/common.dart:2744-2748`); note the client sends this header even when the token is empty.
- `Bearer(token)` = deployment/API token supplied on the command line (`--deploy` / `--assign`), **not** the user access token.
- `none` = identity carried in the JSON body (`id`, `uuid`) or in query parameters; no token header.
- `sig` = detached Ed25519 signature over a canonical message.

## 5. Complete endpoint inventory

Paths are relative to the configured API origin. Source paths are relative to the repository root.

### 5.1 Login / user

| # | Method | Path | Purpose | Auth | Key request fields | Key response fields | Source | Priority |
|---|--------|------|---------|------|--------------------|---------------------|--------|----------|
| 1 | GET + HEAD | `/api/login-options` | List third-party login options; also used as TLS/proxy probe | none | — | JSON array of strings; `oidc/<name>` or `common-oidc/<json>` | `vendor/rustdesk/flutter/lib/models/user_model.dart:240-264`; `vendor/rustdesk/src/hbbs_http/account.rs:149-157`; `record_upload.rs:29-35` | **M** |
| 2 | POST | `/api/login` | Password / 2FA / OIDC-bound login | none | `username`, `password`, `id`, `uuid`, `autoLogin`, `type` (`account`/`email_code`/`sms_code`/`tfa_code`), `verificationCode`, `tfaCode`, `secret`, `deviceInfo{os,type,name}` | `access_token`, `type` (`access_token`/`email_check`/`tfa_check`), `tfa_type`, `secret`, `user{name,display_name,avatar,status,is_admin,email,note,verifier}`, `error` | `user_model.dart:193-235`; `flutter/lib/common/hbbs/hbbs.dart:10-20,133-196`; `vendor/rustdesk/src/ui/index.tis:1541,1599` | **M** |
| 3 | POST | `/api/currentUser` | Refresh user on startup / token validation | Bearer(user) | `id`, `uuid` | same `user` shape as above; `error`; `verifier` (legacy UI) | `user_model.dart:53-114`; `src/ui/index.tis:1652-1672` | **M** |
| 4 | POST | `/api/logout` | Clear server-side session | Bearer(user) | `id`, `uuid` | empty / `error` | `user_model.dart:170-190`; `src/ui/index.tis:1637-1644` | **M** |
| 5 | GET | `/api/users` | Browse accessible users for group view (paged) | Bearer(user) | query `current`, `pageSize`, `accessible`, `status=1` | `total`, `data[]{name,display_name,avatar,status,is_admin}` | `flutter/lib/models/group_model.dart:160-222` | O |
| 6 | POST | `/api/oidc/auth` | Start OIDC device-authorisation flow | none | `op`, `id`, `uuid`, `deviceInfo`, `apiDomain` | `code`, `url` (or `error`) | `src/hbbs_http/account.rs:160-177` | O |
| 7 | GET | `/api/oidc/auth-query` | Poll for OIDC result (`code`,`id`,`uuid` query) | none (code is the bearer) | query `code`, `id`, `uuid` | **wrapper** `{body: "<JSON string>"}`; inner string is `{access_token,type,user,...}` or `{error:"No authed oidc is found"}` | `src/hbbs_http/account.rs:179-199,291-343` | O |

### 5.2 Address book — legacy mode

| # | Method | Path | Purpose | Auth | Key request fields | Key response fields | Source | Priority |
|---|--------|------|---------|------|--------------------|---------------------|--------|----------|
| 8 | GET | `/api/ab` | Pull whole legacy address book | Bearer(user) + `Accept-Encoding: gzip` | — | `null` (empty AB) or `{data: "<JSON string>", licensed_devices, error}`; inner data `{tags[], peers[], tag_colors}` | `flutter/lib/models/ab_model.dart:1008-1053,1309-1357` | **M** (if legacy mode chosen) |
| 9 | POST | `/api/ab/get` | Legacy Sciter UI pull | Bearer(user) | `{}` | `{data: "<JSON string>", updated_at}` | `src/ui/ab.tis:646-666` | O (legacy Sciter UI) |
| 10 | POST | `/api/ab` | Push whole legacy address book | Bearer(user) | `{data: "<JSON string of {tags,peers,tag_colors}>"}` | empty / `null` / `error` | `ab_model.dart:1055-1096`; `src/ui/ab.tis:668-672` | **M** (if legacy mode chosen) |

The client chooses legacy vs modern mode by calling `POST /api/ab/personal`: **HTTP 404 means "legacy mode"** (`ab_model.dart:262-286,154`), not an error. A 401/500 there aborts address-book initialisation.

### 5.3 Address book — personal / shared (modern mode)

All calls use `Bearer(user)`. Empty-body POSTs additionally set `Content-Length: 0` (`ab_model.dart:2027-2030`). Action endpoints return an empty body or `{"error": "..."}`.

| # | Method | Path | Purpose | Auth | Key request fields | Key response fields | Source | Priority |
|---|--------|------|---------|------|--------------------|---------------------|--------|----------|
| 11 | POST | `/api/ab/settings` | Capabilities (`max_peer_one_ab`) | Bearer(user) | empty | `max_peer_one_ab`; 404 disables shared AB | `ab_model.dart:230-258` | S |
| 12 | POST | `/api/ab/personal` | Discover personal AB GUID / select mode | Bearer(user) | empty | `guid`; 404 = legacy | `ab_model.dart:260-293` | S |
| 13 | POST | `/api/ab/shared/profiles` | List shared AB profiles (paged) | Bearer(user) | query `current`, `pageSize`; empty body | `total`, `data[]{guid,name,owner,note,info,rule}` | `ab_model.dart:295-357` | S |
| 14 | POST | `/api/ab/peers` | List peers in an AB (paged) | Bearer(user) | query `current`,`pageSize`,`ab=<guid>` | `total`, `data[]{id,alias,username,hostname,platform,hash,note,tags,...}` | `ab_model.dart:1432-1497` | S |
| 15 | POST | `/api/ab/tags/{guid}` | List tags | Bearer(user) | empty | `[]{name,color}` | `ab_model.dart:1499-1544` | S |
| 16 | POST | `/api/ab/peer/add/{guid}` | Add peer(s) | Bearer(user) | peer JSON (`id`, `alias`, `hash` for personal / `password` for shared, `note`, `tags`, ...) | empty / `error` | `ab_model.dart:1548-1578` | S |
| 17 | PUT | `/api/ab/peer/update/{guid}` | Update tag/alias/note/hash/password/synced metadata | Bearer(user) | `{id, tags|alias|note|hash|password|username|hostname|platform}` | empty / `error` | `ab_model.dart:1581-1599,1607-1625,1628-1646,1648-1679,1682-1729` | S |
| 18 | DELETE | `/api/ab/peer/{guid}` | Delete peers | Bearer(user) | JSON array of ids | empty / `error` | `ab_model.dart:1752-1771` | S |
| 19 | POST | `/api/ab/tag/add/{guid}` | Add tag | Bearer(user) | `{name,color}` | empty / `error` | `ab_model.dart:1776-1802` | S |
| 20 | PUT | `/api/ab/tag/rename/{guid}` | Rename tag | Bearer(user) | `{old,new}` | empty / `error` | `ab_model.dart:1805-1831` | S |
| 21 | PUT | `/api/ab/tag/update/{guid}` | Change tag colour | Bearer(user) | `{name,color}` | empty / `error` | `ab_model.dart:1834-1855` | S |
| 22 | DELETE | `/api/ab/tag/{guid}` | Delete tags | Bearer(user) | JSON array of tag names | empty / `error` | `ab_model.dart:1858-1876` | S |

### 5.4 Groups / device browsing (Pro-style group tab)

| # | Method | Path | Purpose | Auth | Key request fields | Key response fields | Source | Priority |
|---|--------|------|---------|------|--------------------|---------------------|--------|----------|
| 23 | GET | `/api/device-group/accessible` | List accessible device groups (paged) | Bearer(user) | query `current`,`pageSize` | `total`, `data[]{name}`; failure is tolerated ("old server doesn't support") | `flutter/lib/models/group_model.dart:103-158` | O |
| 24 | GET | `/api/peers` | Browse devices visible to the user | Bearer(user) | query `current`,`pageSize`,`accessible`,`status=1` | `total`, `data[]{id,info{username,os,device_name},status,user,user_name,device_group_name,note}` | `group_model.dart:224-278` | O |

### 5.5 Heartbeat / configuration delivery / switch grant

These are called by the Rust background sync loop, not by the Flutter UI. They are skipped when the API origin is empty or public (`src/hbbs_http/sync.rs:276-285`).

| # | Method | Path | Purpose | Auth | Key request fields | Key response fields | Source | Priority |
|---|--------|------|---------|------|--------------------|---------------------|--------|----------|
| 25 | POST | `/api/heartbeat` | Every 3s/15s; presence, remote config, disconnect commands | none | `id`, `uuid`, `ver`, `conns[]?`, `modified_at` | `sysinfo` (force resync), `disconnect[]` (connection ids), `modified_at`, `strategy{config_options,extra}` | `src/hbbs_http/sync.rs:17-19,94-110,231-269,276-285` | S |
| 26 | POST | `/api/sysinfo` | Upload device inventory (on change / every 120s) | none | sysinfo object + `version`,`id`,`uuid`, optional preset AB/group/strategy fields | literal `SYSINFO_UPDATED` / `ID_NOT_FOUND` / other | `sync.rs:125-230` (URL derived by `url.replace("heartbeat","sysinfo")` at line 210) | S |
| 27 | POST | `/api/sysinfo_ver` | Compare sysinfo schema version (public API origins only) | none | empty | version string | `sync.rs:181-208` (derived by replace at line 192) | O |
| 28 | POST | `/api/switch-grant` | Register a signed grant for "switch" feature (desktop Flutter) | sig | `{id,switch_code_verifier,timestamp,signature}`; signature covers `switch-grant\0id\0verifier\0timestamp` | `{accepted:bool,server_time?}` | `sync.rs:312-407` | O |

### 5.6 Audit / recording (Pro-private semantics; client calls only in specific flows)

| # | Method | Path | Purpose | Auth | Key request fields | Key response fields | Source | Priority |
|---|--------|------|---------|------|--------------------|---------------------|--------|----------|
| 29 | POST | `/api/record?type=new|part|tail|remove&file=&offset=&length=` | Streaming session-recording upload (raw bytes) | none | raw file bytes in body; query selects phase | JSON map, optional `error` | `src/hbbs_http/record_upload.rs:27-115,117-210` | O |
| 30 | POST | `/api/audit/conn` | Connection lifecycle audit; **also** carries the Rust "session note" payload | none | lifecycle: `id`,`uuid`,`peer_id`,`conn_id`,`type`,`path`,`is_file`,`info`,`nonce`, optional `conn_audit_ref`; note variant: `{id,session_id,note}` | empty on success; client retries transport/5xx within 120s and relies on a ~5 min server nonce window | `src/server/connection.rs:1471-1478,1555-1595,1618-1650`; note variant `src/ui_session_interface.rs:593-600,2076-2079`; URL template `src/common.rs:1118-1124` | O |
| 31 | POST | `/api/audit/file` | File-transfer audit (same template, `typ=file`) | none | as above with `path`,`is_file`,`info` | empty | `connection.rs:1482-1492` | O |
| 32 | POST | `/api/audit/alarm` | Alarm audit (IP/ID whitelist etc.) | none | `id`,`uuid`,`typ`,`info`,`conn_id`,`nonce` | empty | `connection.rs:1575-1595` | O |
| 33 | GET | `/api/audit/conn/active?id=&session_id=&conn_type=` | Resolve audit GUID for the "note at end of session" UI | Bearer(user) | query as shown | JSON **string** (GUID) | `flutter/lib/models/model.dart:1241-1301`; endpoint built in `src/ui_session_interface.rs:582-590`, `src/common.rs:1118-1124` | O |
| 34 | PUT | `/api/audit` | Save audit note by GUID (Flutter path) | Bearer(user) | `{guid,note}` | 200 expected | `flutter/lib/common/widgets/dialog.dart:1765-1795` | O |

### 5.7 Deployment CLI / plugin / Web client

| # | Method | Path | Purpose | Auth | Key request fields | Key response fields | Source | Priority |
|---|--------|------|---------|------|--------------------|---------------------|--------|----------|
| 35 | POST | `/api/devices/deploy` | `rustdesk --deploy --token …` pre-registers a device | Bearer(token) | `{id,uuid,pk}` | `{result:"OK" | ...}` | `src/ui_interface.rs:1056-1108` | O |
| 36 | POST | `/api/devices/cli` | `rustdesk --assign --token …` sets owner/strategy/AB/group/note | Bearer(token) | `{id,uuid,user_name?,strategy_name?,address_book_name?,address_book_tag?,address_book_alias?,address_book_password?,address_book_note?,device_group_name?,note?,device_username?,device_name?}` | empty text = success, otherwise printed text | `src/core_main.rs:544-640` | O |
| 37 | POST | `/lic/web/api/plugin-sign` | Plugin licence signing | Pro-private | plugin payload | signature | `src/plugin/callback_msg.rs:283` | O |

Not called by the native client, but present in the same server ecosystem and useful as a coverage reference:

- Web client only: `POST /api/shared-peer`, `POST /api/server-config`, `POST /api/server-config-v2`.
- Pro admin scripts shipped in `vendor/rustdesk/res/*.py`: `/api/ab/shared/add`, `/api/ab/shared/update/profile`, `/api/ab/shared`, `/api/ab/rules`, `/api/ab/rule`, `/api/strategies[/{guid}[/status|/assign]]`, `/api/device-groups[/{guid}]`, `/api/users[/{guid}/disable|enable|invite|force-logout|...]`, `/api/audits/{endpoint}`. These are management-plane APIs; a client-compatible server does not need them.

## 6. Does hbbs need to change? (forced-login dependency)

**For plain API compatibility: no.** The client can log in and synchronise the address book against an HTTP API server while continuing to use the unmodified OSS hbbs for rendezvous/relay.

The user `access_token` is transported in two places — do not assume it is HTTP-only:

- HTTP `Authorization: Bearer <access_token>` for the client-facing API calls (`flutter/lib/common.dart:2744-2748`, `core_main.rs:577`, `ui_interface.rs:1101`); the separate `--token` of `--deploy`/`--assign` is a deployment token sent to `/api/devices/*`.
- **hbbs protocol**: `src/ui_session_interface.rs:1953` reads `access_token` and passes it through `remote.io_loop(&key,&token,…)` (`:2042`) → `Client::start` (`src/client/io_loop.rs:172-178`) → `PunchHoleRequest.token` (`src/client.rs:462-474`, sent to the rendezvous server at `:394,:483`) and `RequestRelay.token` (`src/client.rs:877-886`, sent at `:858,:886`). This is how a Pro-style server can validate the *caller's* login.

It is **not** sent in `RegisterPeer`/`RegisterPk` (`src/rendezvous_mediator.rs:816-820`; proto `vendor/rustdesk-server/libs/hbb_common/protos/rendezvous.proto:4-7,95-101` has no token field there). The vendored OSS hbbs never reads the token fields in punch/relay requests (`grep -nE '\btoken\b' vendor/rustdesk-server/src/rendezvous_server.rs` → 0 hits): it checks the licence key and runs its policy hook, but accepts the connection regardless of API login. (The client's own `vendor/rustdesk/libs/hbb_common` submodule is empty in this checkout, so the server-side proto copy is the available definition evidence.)

**For enforced "must log in before connecting": yes, hbbs must be changed.** Two ways:

1. **Extend this project's existing hbbs policy hook** (lower risk for this codebase). `PolicyClient::decision` currently posts only `{targetId, action, sourceIp}` to `/api/policy/check` (`vendor/rustdesk-server/src/policy.rs:94-134`). It is called on registration (`rendezvous_server.rs:361,385`, action `register`) and on connection setup (`rendezvous_server.rs:751`, punch-hole, and `:538`, relay; both action `connect`). Note the `connect` checks key on the **target** peer id (`ph.id` / `rf.id`), so they can enforce "target must be logged in"; to enforce *caller* login, extend the policy request with caller id/token and have the server parse `ph.token`/`rf.token` (currently ignored). Cost: extend `policy.rs` + the control-plane check endpoint + recompile/redeploy the already-forked server; no new server fork is introduced. The client already handles a `NOT_DEPLOYED` registration response (`src/rendezvous_mediator.rs:364-375`), so registration-time rejection has an existing UI path.
2. **Adopt a server fork such as `lejianwen/rustdesk-server`** with `MUST_LOGIN=Y` and a shared JWT key (as its README prescribes), replacing the official hbbs. Cost: lose/re-apply this repository's policy and relay patches, plus a second server image to maintain.

A key operational caveat: clients can be configured with an API origin independently of the ID server; simply publishing an API server does not force anyone to use it. Enrollment must distribute the `api-server` setting (and key) to clients.

## 7. Two implementation routes

### Route A — extend the existing Node admin console into a compatible API server

**Do**

- Mount a separate `/api/...` handler branch on the existing HTTP server, with its own auth middleware; keep the existing `/api/policy/*` Bearer-token contract intact (`admin/server.js:296,319`).
- Add storage/migrations for: users (hashed passwords, status, display name/avatar/admin flag), user access tokens (expiry/revocation), device↔account ownership, address books/peers/tags (legacy blob and/or modern rows).
- Implement MVP first (6 endpoints), then the modern AB set (12), then optional heartbeat/groups/audit.
- Return the exact status semantics the client relies on (§8), and implement `HEAD /api/login-options`.
- Add contract tests that replay the request bodies/response shapes listed in §5; exercise with a real official client before declaring compatibility.

**Missing today**

- No user/token/address-book schema in the Node store; no client-facing token auth on that server; no HEAD handler for login-options; no API-origin validation.
- Existing device approval records and a new API user/device registry would be two sources of truth unless deliberately merged.

**Risks**

- A large surface (37 paths / 38 method+path pairs) written from reverse-engineered shapes; subtle status/field mismatches degrade silently in the client.
- Token storage and rate limiting become newly security-critical on the admin process.
- Local validation cannot substitute for an official-client E2E run.

### Route B — deploy `lejianwen/rustdesk-api` and reverse-proxy it to a TLS endpoint

**Do**

- Run the upstream Go API service (SQLite or MySQL), set ID/relay origins, key, advertised API URL, admin credentials; disable Swagger/web client if not needed.
- Reverse-proxy a dedicated hostname to its listener with a normal TLS certificate; allow `HEAD`; set `RUSTDESK_API_GIN_TRUST_PROXY` appropriately if behind a proxy.
- Configure clients with `api-server=https://<API_ORIGIN>` (scheme required, no trailing slash, no `:21114` on TLS — see §3).
- Decide whether users/address books live in this service's DB while device approval/policy remains in the existing control plane; define a sync or ownership rule.
- Only if forced login is required: use its matching server fork with `MUST_LOGIN=Y` and a shared JWT key, or extend the existing hbbs policy hook instead (§6).

**Missing / caveats**

- Upstream covers the client's main flows (`/api/login-options`, `/api/login`, `/api/currentUser`, `/api/logout`, heartbeat/sysinfo, legacy `/api/ab`, personal/shared AB CRUD, groups, OIDC, audit conn/file, Web client), but **not** every endpoint in §5: no `/api/record`, `/api/switch-grant`, `/api/devices/deploy|cli`, `/lic/web/api/plugin-sign`, Flutter's `PUT /api/audit` note or `/api/ab/get`. Those are optional/scenario-triggered and do not block login/AB.
- Its OIDC route set (`/api/oidc/callback`, `/oauth/*`) is server-side callback infrastructure, not additional client calls.
- The Web admin panel must be protected independently at the reverse proxy; do not expose it merely because the API host is public.

**Risks**

- Two administrative planes and two databases; operator confusion about which one owns users/devices.
- Upstream changes may drift from the vendored client snapshot (1.4.9); every upgrade needs a contract re-check.
- If the server fork replaces the existing hbbs, previously applied policy/relay patches must be re-applied and re-verified.

### Recommendation

**Start with Route B for fast, low-risk official-client compatibility (login + address book), keep the existing control plane as the policy authority, and treat Route A as the longer-term single-database consolidation — because B's contract is already exercised upstream, whereas A means re-implementing 37 reverse-engineered API paths and their status semantics.**

## 8. Most likely compatibility traps

1. **Status codes are protocol, not decoration.** `POST /api/ab/personal` returning 404 selects legacy mode; returning 401/500 stops address-book init (`ab_model.dart:262-293`). `POST /api/ab/settings` and `/api/ab/shared/profiles` returning 404 disable shared AB (`ab_model.dart:239-242,320-324`). 401 on authenticated calls wipes local token **and** AB/group caches (`user_model.dart:85-87`, `ab_model.dart:225-227`); 400 resets only the token. A blanket 404/401 middleware will silently break features in different ways.
2. **The API URL form is strict.** Scheme required; trailing slash stripped; `https://host:21114` is rewritten to `https://host` unless a built-in option is set (`common.rs:1047-1062`, `common.dart:3635-3641`). Publish a normal 443 URL and make `HEAD /api/login-options` work, since it doubles as the TLS-backend probe (`http_client.rs:125-200`); a proxy that rejects HEAD causes needless TLS fallbacks/invalid-cert retries.
3. **Response envelopes are not uniform.** OIDC auth-query wraps the real JSON in a `body` string (`account.rs:190-198`); legacy AB wraps a JSON document in a `data` string (`ab_model.dart:1023-1035`); heartbeat/sysinfo use literal strings such as `SYSINFO_UPDATED` (`sync.rs:210-229`); most UI calls look for an in-band `error` key before checking HTTP status (`hbbs_http.rs:24-39`, `ab_model.dart:1024-1028`). Returning a structurally valid but differently wrapped body makes the client fail with a generic network error.
4. **Paged list endpoints must honour `current`/`pageSize`/`total`.** The client loops until `current * 100 >= total` (`group_model.dart:108-149`, `ab_model.dart:1436-1482`); ignoring these parameters yields an incomplete group/address-book list or an infinite loop.
5. **Heartbeat is a control channel.** `POST /api/heartbeat` can carry `disconnect[]` and `strategy.config_options` (`sync.rs:244-269,287-304`). Do not stub it with an empty `{}` if remote configuration is expected; conversely, if it is not implemented, the client treats failure as non-fatal and works offline for login/AB.
6. **Forced login cannot be delivered by the API server alone.** The client does put the access token into hbbs PunchHole/Relay requests, but OSS hbbs ignores it and registers peers without consulting the API server; plan the policy-hook/server-fork work explicitly (§6) rather than assuming API compatibility equals access enforcement.

## 9. Verification checklist (no environment-specific values)

- `curl -I <API_ORIGIN>/api/login-options` → 2xx with HEAD allowed; `GET` returns a JSON array.
- `POST /api/login` → `type=access_token` plus `access_token` and `user`; verify 2FA shape (`email_check` + `tfa_type` + `secret`) as well.
- `POST /api/currentUser` with and without a valid Bearer token → correct 200 vs 401 behaviour.
- `GET/POST /api/ab` round-trip `{tags,peers,tag_colors}`; verify empty AB returns `null`.
- Negative test: `POST /api/ab/personal` → 404 and confirm the client falls back to legacy mode.
- With a real client: configure the API origin, log in, add/remove a peer and a tag, restart the client, confirm state survives.
- If heartbeat is implemented: check `conns`/`modified_at` handling and that `disconnect`/`strategy` are applied.
