# Feature matrix: official client checklist vs. our OSS stack

> Scope: feature-by-feature check against the RustDesk Server Pro "Individual" checklist (official pricing page,
> 2026-12) and the three client network settings. Stack reviewed: official OSS `hbbs`/`hbbr` 1.1.16,
> `lejianwen/rustdesk-api` (local `fix/client-contract` branch, deployed), Caddy in front of the API.
> Evidence is from the vendored client 1.4.9 snapshot, the vendored server 1.1.17 snapshot, the API source,
> and **read-only** production checks (`ss`, `docker inspect`, `docker logs`, config `cat`, public `curl`).
> No production configuration was changed. Public hostnames and port numbers only; no internal addresses or secrets.

## A. Pro checklist — what actually works here

Legend: ✅ open-source stack already provides it (often with fewer guardrails) · ⚠️ partially present / needs work ·
❌ Pro-only closed-source feature, absent from OSS · 🔧 only works because of this round's API changes.

| # | Claimed feature | Status | Evidence and honest caveat |
|---|---|---|---|
| 1 | 1 login user | ✅ | No user-count limit or license check exists in the API: `rustdesk-api/model/user.go` has no quota fields; `model/` has no license table; user creation is an ordinary admin endpoint (`http/router/admin.go:24,90`). OSS hbbs accepts any peer registration (`vendor/rustdesk-server/src/rendezvous_server.rs:358-369`). Our stack can hold many accounts — this is **absence of enforcement**, not a Pro entitlement. |
| 2 | 20 managed devices | ✅ | No device-count cap: `model/peer.go` / `model/addressBook.go` have no quota; the AB response's `licensed_devices` is a hard-coded best-effort value (`http/controller/api/ab.go:23-24`, `licensedDevices=999`, and `99999` in the paginated variant), i.e. **not** a real license. |
| 3 | Unlimited concurrent connections | ✅ | The accept loops spawn per connection without a count cap (`vendor/rustdesk-server/src/relay_server.rs:355-390`); the `Limiter` there is a **bandwidth** limiter (`set_speed_limit`/`consume`), not a connection semaphore. Practical limits are OS `ulimit`/RAM, not code. Production use >N simultaneous sessions was not load-tested (**未验证**). |
| 4 | 2FA | ⚠️ | Our API now implements the client's two-stage `email_check`/`tfa_check` protocol (`http/controller/api/login.go`, `service/user.go`, `utils/totp.go`) with tests, but production config is `two-factor-type: ""` (`docker exec rustdesk-api cat conf/config.yaml`) → **disabled**. Credentials are logged, not emailed; there is no per-user enrollment UI. Pro's 2FA is a product feature with management. |
| 5 | Web console | ⚠️ | Two consoles exist: the API's `/_admin` static SPA (`http/router/router.go:22`, `/api/admin/*`) and the separate Node admin at `rustdesk.wx2020.cn` (systemd service, active). Caddy protects both with `basic_auth`, not with Pro-style RBAC/licensing. Neither is Pro's web console for device permissions/strategies/license entry. |
| 6 | Address book | ✅ | rustdesk-api provides legacy + personal/shared AB endpoints (`http/router/api.go:97-132`, `http/controller/api/ab.go`). Production E2E (login, server↔client AB sync, explicit delete, wrong-password error) is recorded in `docs/api-server-gap.md` §10. This round additionally fixed pagination, 404 mode detection and lossy full-book writes (🔧 enhancement). |
| 7 | Audit log | ✅ | `model/audit.go` + `http/controller/api/audit.go` store connection/file audits; admin list endpoints under `/api/admin/audit_*`; `service/audit.go` persists them. This round added alarm audits, GUID lookup and session-note saving (🔧 enhancement). Retention/export is not Pro-equivalent; the Node admin has its own CSV export. |
| 8 | Change ID | ⚠️ | The open-source client can change its own local ID (`src/flutter_ffi.rs:944`, `src/ui.rs:608-622`; `is_ok_change_id` only checks `machine_uid`). OSS hbbs accepts a client-supplied non-empty ID (`rendezvous_server.rs:358-369`, `RegisterPk` needs length ≥ 6 at `:388`) — no license gate. Pro's "Change ID" is a **managed, server-side** feature; we have no admin-driven ID change/rotation. Distinguish from renaming the display name. |
| 9 | Access control | ❌ | Official OSS image runs `hbbs -r <relay>` with no policy callback (`docker inspect hbbs` → `Cmd=[hbbs -r qcloud.wx2020.cn:21117]`); the vendored patched server has `policy.rs`, but production deliberately uses the unpatched official image. The Node admin has a `/api/policy/check` API, but **nothing calls it** — ACL is bypass. rustdesk-api has no `policy/check` route. Offline device approval in the admin console is therefore not enforced at connect time. |
| 10 | Centralized settings | 🔧 | Only the **transport layer** exists thanks to this round: heartbeat can return `sysinfo`, `disconnect[]`, `modified_at` and `strategy{config_options,extra}` (`service/heartbeat.go`, `http/controller/api/index.go:63-80`), with client-compatible types (`sync.rs:44-50,245-268`). There is **no** strategy editor, no persistence, no per-device/group policy database and no admin UI — directives are in-memory and reset on restart. Do not count this as Pro's centralized settings. |
| 11 | Distributed relay servers | ⚠️ | OSS can be given several relays by `-r a,b` and rotates them (`rendezvous_server.rs:979-991`, `ROTATION_RELAY_SERVER`), but production uses a **single** relay (`hbbs -r qcloud.wx2020.cn:21117`, `hbbr` default 21117). Pro's feature adds managed multi-relay selection/health/failover. Our stack is one `hbbr` instance. |

**Count:** ✅ 5 (1,2,3,6,7) · ⚠️ 4 (4,5,8,11) · ❌ 1 (9) · 🔧 1 (10).

### SSO — two different things, neither is Pro's Basic-tier SSO

- **Client OIDC (open-source API implementation).** `rustdesk-api` can list providers via `/api/login-options`
  (`http/controller/api/login.go:103-123`), start `/api/oidc/auth`, and poll `/api/oidc/auth-query`; this round fixed the
  required `{body:"<JSON string>"}` wrapper, so the Rust client's `HttpResponseBody{body:String}`
  (`src/hbbs_http/account.rs:179-199`) can parse it. Prerequisites: a provider row in the `oauths` table with
  `client_id`, `client_secret`, `issuer`, valid OIDC type (`service/oauth.go:172-212`), and the provider must register
  the callback `<configured api-server>/api/oidc/callback`. The Flutter login menu auto-populates from
  `common-oidc/` and `oidc/<op>` entries (`flutter/lib/models/user_model.dart:queryOidcLoginOptions`).
  **Production today:** public `GET https://rustdesk-api.wx2020.cn/api/login-options` returns
  `["common-oidc/[{\"name\":\"webauth\"}]","oidc/webauth"]` — only the `webauth` pseudo-provider, no real OIDC
  provider. So client OIDC login is **not currently usable**; it needs provider configuration + callback registration.
  Official pricing lists OIDC (SSO) as a **Basic-tier Pro** feature — our implementation is independent of that license.
- **Web-console `web-sso`.** Production `conf/config.yaml` has `web-sso: true`. This only makes `LoginOptions`
  append a `webauth` entry (`http/controller/api/login.go:136`); `BeginAuth("webauth")` returns
  `<api-server>/_admin/#/oauth/<state>` (`service/oauth.go:102-105`), i.e. the API's own admin SPA, whose OIDC
  bind/login routes are `/api/admin/oauth/*` (`http/router/admin.go:165-185`). Caddy protects `/_admin/*`,
  `/api/admin/*` and `/webclient*` with `basic_auth` — **no `forward_auth`/Authelia** on these vhosts, and the
  Authelia config has no rustdesk client. Therefore this is an admin-web pseudo-provider, **not** Authelia
  forward-auth and not the client OIDC flow.
- One-line conclusion: client OIDC and `web-sso` are two separate mechanisms; the former is protocol-ready but
  unconfigured in production, the latter is an admin-console pseudo-provider behind Caddy basic_auth, not SSO.

## B. The three client network settings

Production listeners (read-only): `ss -tlnp` shows `hbbs` on TCP 21115, 21116, **21118**, `hbbr` on TCP 21117,
**21119**, and the API bound to loopback on port 21114; `ss -ulnp` shows UDP 21116. `docker logs` confirms
`Listening on websocket :21118` (hbbs) and `:21119` (hbbr). `docker inspect` shows no TLS flags/env on either.
The published port set is TCP 21115/21116/21117 + UDP 21116; **21118/21119 are not published** (云安全组未放行).

| Setting (client option key) | What it actually changes | Verdict on this stack |
|---|---|---|
| **Use WebSocket** (`allow-websocket`) | `hbb_common::config::use_ws()` reads the option (`vendor/rustdesk-server/libs/hbb_common/src/config.rs:2843-2846`). `check_ws()` maps rendezvous 21115/21116 → `ws://<host>:21118` and relay 21117 → `ws://<host>:21119` (`hbb_common/src/websocket.rs:417-419`). It **forces relay-only**: `force_relay = ... || use_ws()` (`src/client.rs:1884-1890`), punch-hole/direct attempts are skipped (`src/rendezvous_mediator.rs:580,659`), and additional `secure_tcp` encryption is skipped because `wss` already encrypts (`src/common.rs:1991-1996`). Tooltip: "When using WebSocket, only relay connections are supported." | **Not usable as deployed.** Both WS listeners exist locally, but TCP 21118/21119 are not publicly reachable and Caddy has no WS upgrade route for them. Enabling the switch on clients would fail to reach the WS endpoints; the exact client error was **not captured (未验证)** — no enable test was run. To make it work: publish/proxy TCP 21118 (rendezvous) and 21119 (relay) with Caddy `wss` + a valid certificate, keep `proxy_read_timeout > 60s` (source comment at `rendezvous_mediator.rs:453`), then set the client's ID/relay host accordingly. Missing ports: **21118 and 21119**. |
| **Allow insecure TLS fallback** (`allow-insecure-tls-fallback`) | `hbb_common::tls::get_cached_tls_accept_invalid_cert()` returns `Some(false)` when the option is off (`vendor/rustdesk-server/libs/hbb_common/src/tls.rs:84-90`); when on, the HEAD probe on `<api>/api/login-options` can cache `danger_accept_invalid_cert` and retry with invalid-cert acceptance / native-tls (`src/hbbs_http/http_client.rs:125-200`). It affects **HTTPS API / wss** certificate checks, not hbbs/hbbr native traffic. | **No effect needed here.** The API is served over Caddy with a valid wildcard certificate (public probe `GET /api/login-options` → 200); hbbs/hbbr have no TLS listener/config (no TLS flags in `docker inspect`, no TLS code in `vendor/rustdesk-server/src`). With a valid cert the option is a no-op; with a broken/self-signed cert it would let clients proceed insecurely — leave it off. No port involved. |
| **Disable UDP** (`disable-udp`) | `is_udp_disabled()` (`src/common.rs:2367-2369`) makes `RendezvousMediator::start` choose TCP instead of UDP: `use_ws() || is_udp_disabled()` → `start_tcp` (`src/rendezvous_mediator.rs:482-489`). Tooltip: "TCP 21116 will be used instead", with the explicit note "RustDesk server OSS doesn't include this feature" (`src/lang/en.rs:262-263`). | **Transport exists, feature not validated.** TCP 21116 is open on our host, so the rendezvous switch has a target; UDP 21116 is also open today. We did **not** run a TCP-only client session, so direct/relay quality and NAT-hole-punching impact are **未验证**. The client itself labels this as an OSS-unsupported option, so do not promise it works. Missing port: **none** (TCP 21116 already open); risk is connection quality/hole punching, not reachability. |

## What would still be missing to honestly match the Pro checklist

- **Only Pro / buy it:** the licensed `1 user / 20 devices` entitlement and device disable/re-enable lifecycle,
  Pro web console with permission/strategy/license management, managed "Change ID", enforced device access control
  with group rules, the managed centralized-settings product (editor + persistence + rollout), managed multi-relay
  selection/failover, and OIDC/LDAP SSO as a supported plan feature.
- **Can be self-built on top of this stack:** (1) policy enforcement — extend a hbbs fork or the policy hook so
  connection requests actually consult the admin console; currently the hook is bypassed; (2) strategy persistence
  and an admin editor feeding `SetHeartbeatDirective`, since today it is in-memory only; (3) 2FA enrollment +
  real code delivery (TOTP/email) and per-user secrets — the protocol is done, the product is not; (4) relay health
  checks and selection logic if more than one hbbr is run; (5) Caddy `wss` routes for 21118/21119 if WebSocket is
  wanted, with the caveat that WS forces relay-only; (6) end-to-end client tests for each advertised setting.
- **Already usable today:** account login, address book (with the documented no-loss semantics), audit records,
  a web admin SPA behind basic_auth, and a JSON-array `/api/login-options` with a working HEAD probe.
