# lejianwen/rustdesk-api vs. official client API contract — gap analysis

> Scope: read-only review of the locally checked-out Go source at `rustdesk-api/`, compared path-by-path against
> `docs/api-server-compat.md` (baseline commit `990f09f`, client snapshot 1.4.9). The client source in
> `vendor/rustdesk/` is treated as the source of truth where the contract prose and the code disagree.
> No production system was touched. All examples use placeholders; no deployment-specific values are recorded.

## 0. Source state (verified first)

- `rustdesk-api` is a full git checkout on `master` at `v2.7-1-gc5687e1` (clean tree at review time): `go.mod`,
  `http/router/*`, `http/controller/api/*`, `model/*`, `service/*`, templates and resources are all present. Not a
  shallow/partial copy.
- **Route registration tables (first-hand source for coverage):**
  - client-facing API: `rustdesk-api/http/router/api.go:14-148` (`ApiInit`, `PersonalRoutes`, `WebClientRoutes`);
  - admin console: `rustdesk-api/http/router/admin.go:14-324`; static/web: `rustdesk-api/http/router/router.go:10-23`;
  - engine wiring and middleware: `rustdesk-api/http/http.go:13-39` (note `g.Use(Logger, Limiter, Recovery)`; CORS is **not** registered).
- Gin 1.9.0; its default validator reads the `binding:` tag, so `validate:"required"` in the request structs is inert
  under `ShouldBindQuery`. This matters for pagination (see §2, rows 5/13/14/24).

Build/test baseline: `go build ./cmd` succeeds. `go test ./...` — all packages pass except 5 tests in `lib/cache`
that require an external Redis instance and time out; those are environment failures, not API failures.

## 1. Coverage matrix (37 contract paths)

Statuses: ✅ complete · ⚠️ route exists but semantics/fields/boundaries are incomplete · ❌ no route at all ·
🚫 Pro-private / not part of the open-source client contract.

| # | Method / path | Status | Handler (in `rustdesk-api/`) | Gap |
|---|---|---|---|---|
| 1 | GET + HEAD `/api/login-options` | ⚠️ | `http/router/api.go:37`; `http/controller/api/login.go:103` | GET returns a JSON array, but HEAD is **not** registered (404). With no OIDC providers the array is `["common-oidc/null"]`, which the Flutter parser treats as a decoded `null` result. |
| 2 | POST `/api/login` | ⚠️ | `http/router/api.go:38`; `http/controller/api/login.go:29` | Password login works (`type=access_token`). `LoginForm` has no `verificationCode`/`tfaCode`/`secret` (`http/request/api/user.go:17-26`); `email_code`/`sms_code`/`tfa_code` and `email_check`/`tfa_check` responses are never produced. |
| 3 | POST `/api/currentUser` | ⚠️ | `http/router/api.go:80`; `http/controller/api/user.go:39`; `http/response/api/user.go:17-24` | Payload has `name/email/note/is_admin/status/info` but no `display_name`, `avatar` or `verifier`; client stores empty display name/avatar. |
| 4 | POST `/api/logout` | ✅ | `http/router/api.go:84`; `http/controller/api/login.go:134-141`; `service/user.go:197` | 200 `null`; deletes the token row and unbinds the device UUID. |
| 5 | GET `/api/users` | ⚠️ | `http/router/api.go:88`; `http/controller/api/group.go:30` | Query struct binds `page`, client sends `current` (`http/request/api/user.go:28-33`); `accessible`/`status=1` ignored. Pagination is silently reset to page 1. |
| 6 | POST `/api/oidc/auth` | ✅ | `http/router/api.go:45`; `http/controller/api/ouath.go:29` | Returns `{code,url}`. `apiDomain` in the client body is unused, harmless. |
| 7 | GET `/api/oidc/auth-query` | ⚠️ | `http/router/api.go:47`; `http/controller/api/ouath.go:63-137` | **No `{body:"<JSON string>"}` wrapper**: both the success `LoginRes` and the "in progress" `{error:"No authed oidc is found"}` are sent unwrapped. The Rust client deserializes `HttpResponseBody{body:String}` and fails → OIDC login cannot complete. |
| 8 | GET `/api/ab` | ⚠️ | `http/router/api.go:97`; `http/controller/api/ab.go:32` | `{data:"<JSON string>"}` wrapper is correct; `licensed_devices` is commented out; reads only `page=1,size=1000` (`ab.go:35`). |
| 9 | POST `/api/ab/get` | ❌ | — | No route registered (legacy Sciter pull). |
| 10 | POST `/api/ab` | ⚠️ | `http/router/api.go:99`; `http/controller/api/ab.go:69`; `service/addressBook.go:55` | Wrapper/200-`null` correct, but `UpdateAddressBook` deletes every DB peer absent from the uploaded list; combined with the 1000-row read cap in row 8, a >1000-peer book is truncated on the next push. |
| 11 | POST `/api/ab/settings` | ✅ | `http/router/api.go:112`; `http/controller/api/ab.go:371` | `{max_peer_one_ab:0}`. |
| 12 | POST `/api/ab/personal` | ⚠️ | `http/router/api.go:110`; `http/controller/api/ab.go:337` | **Never returns 404.** `personal=1` → 200 `{guid,...}`; `personal=0` → 200 `null`. The client's legacy-mode discriminator (`404`) is unreachable, so legacy AB mode can never be selected. |
| 13 | POST `/api/ab/shared/profiles` | ⚠️ | `http/router/api.go:114`; `http/controller/api/ab.go:389` | Ignores `current`/`pageSize`; `total` is hardcoded `0` (`ab.go:443-446`); `note`/`info` fields are empty. |
| 14 | POST `/api/ab/peers` | ⚠️ | `http/router/api.go:116`; `http/controller/api/ab.go:536` | Ignores `current`/`pageSize`; calls service with fixed `(1,1000)` (`ab.go:551`). |
| 15 | POST `/api/ab/tags/:guid` | ✅ | `http/router/api.go:118`; `http/controller/api/ab.go:112` | Read privilege checked. |
| 16 | POST `/api/ab/peer/add/:guid` | ✅ | `http/router/api.go:120`; `http/controller/api/ab.go:570` | Write privilege checked. |
| 17 | PUT `/api/ab/peer/update/:guid` | ⚠️ | `http/router/api.go:124`; `http/controller/api/ab.go:674` | Only `password/hash/tags/alias` are applied (`ab.go:710`); `note/username/hostname/platform` edits are silently dropped. `fid.(string)` (`ab.go:702`) panics on a numeric id. |
| 18 | DELETE `/api/ab/peer/:guid` | ✅ | `http/router/api.go:122`; `http/controller/api/ab.go:626` | Full-control privilege checked. |
| 19 | POST `/api/ab/tag/add/:guid` | ✅ | `http/router/api.go:126`; `http/controller/api/ab.go:141` | — |
| 20 | PUT `/api/ab/tag/rename/:guid` | ✅ | `http/router/api.go:128`; `http/controller/api/ab.go:190` | — |
| 21 | PUT `/api/ab/tag/update/:guid` | ✅ | `http/router/api.go:130`; `http/controller/api/ab.go:242` | — |
| 22 | DELETE `/api/ab/tag/:guid` | ✅ | `http/router/api.go:132`; `http/controller/api/ab.go:288` | — |
| 23 | GET `/api/device-group/accessible` | ⚠️ | `http/router/api.go:91`; `http/controller/api/group.go:138` | Admin-only; `total` hardcoded `0`; `current`/`pageSize` ignored. Client tolerates failure, so this degrades rather than breaks. |
| 24 | GET `/api/peers` | ⚠️ | `http/router/api.go:89`; `http/controller/api/group.go:74`; `http/request/api/user.go:34-39` | Same `page` vs `current` mismatch as row 5; `status=1`/`accessible` ignored. |
| 25 | POST `/api/heartbeat` | ⚠️ | `http/router/api.go:31`; `http/controller/api/index.go:41` | Only refreshes `LastOnlineTime`; always returns `{}`. No `sysinfo` force-resync, `disconnect[]`, `strategy.config_options` or `modified_at` — remote configuration is never delivered. Client treats heartbeat failure as non-fatal. |
| 26 | POST `/api/sysinfo` | ✅ | `http/router/api.go:60`; `http/controller/api/peer.go:26` | Literal `SYSINFO_UPDATED`; ownership inferred from login log by UUID/device id. |
| 27 | POST `/api/sysinfo_ver` | ✅ | `http/router/api.go:61`; `http/controller/api/peer.go:70` | Plain version text (plus a second line with start time) — client compares strings. |
| 28 | POST `/api/switch-grant` | ❌ | — | No route (`sync.rs` switch flow). |
| 29 | POST `/api/record` | ❌ | — | No route for session-recording upload. |
| 30 | POST `/api/audit/conn` | ⚠️ | `http/router/api.go:71`; `http/controller/api/audit.go:26`; `http/request/api/audit.go:7-17` | Lifecycle audit works (fire-and-forget from client). The note variant `{id,session_id,note}` has no `note` field; its `action==""` branch writes empty `FromPeer`/`FromName` over the existing row, so notes are lost/corrupt. |
| 31 | POST `/api/audit/file` | ✅ | `http/router/api.go:73`; `http/controller/api/audit.go:71` | Client ignores the response body; the `{code:0,...}` envelope is harmless. |
| 32 | POST `/api/audit/alarm` | ❌ | — | No route. |
| 33 | GET `/api/audit/conn/active` | ❌ | — | No route (Flutter "note at end of session" lookup). |
| 34 | PUT `/api/audit` | ❌ | — | No route (Flutter note save). |
| 35 | POST `/api/devices/deploy` | ❌ | — | No route. |
| 36 | POST `/api/devices/cli` | ❌ | — | No route. |
| 37 | POST `/lic/web/api/plugin-sign` | 🚫 | — | Pro-private plugin licence signing; not needed by the open-source client. |

**Counts:** ✅ 13 · ⚠️ 15 · ❌ 8 · 🚫 1 = 37 paths.
**MVP (6 paths / 7 method+path pairs):** `GET`/`HEAD /api/login-options` ⚠️, `POST /api/login` ⚠️,
`POST /api/currentUser` ⚠️, `POST /api/logout` ✅, `GET /api/ab` ⚠️, `POST /api/ab` ⚠️ —
**只有 1/6 完全完整**； the six paths all have handlers, so the gaps are semantic, not missing routes.

## 2. Semantic核对（重点，运行时实证）

All checks below were run against a temporary SQLite instance on a loopback port with a disposable config; no
production host, port or database was used.

1. **`POST /api/ab/personal` 的 404 语义缺失（最严重）。** `ab.go:346-356` has only two branches, both `c.JSON(200, ...)`.
   Observed: `personal=1` → `200 {"guid":"<gid>-<uid>-0",...}`; `personal=0` → `200 null`. Client
   `flutter/lib/models/ab_model.dart:262-286` treats **404** as "legacy mode" and `guid` presence as "modern mode";
   a 200 with `null` leaves `_personalAbGuid=null` while still continuing in non-legacy mode. There is no config that
   yields 404, so legacy AB is unreachable. 400/401 side effects elsewhere are correct in the client: 401 wipes token
   *and* AB/group caches (`user_model.dart:85-87`), 400 wipes only the token — the server's `{"error":...}` envelope at
   `http/response/response.go:45-49` and the RustAuth 401 envelope make these distinguishable.
2. **`GET /api/login-options` 必须支持 HEAD。** Only `frg.GET` is registered (`api.go:37`); Gin's `GET` shortcut does not
   register HEAD (`gin@v1.9.0/routergroup.go:116-118`), so `HEAD .../api/login-options` → **404 text/plain** in the local
   test. Note: client 1.4.9's Rust probe (`hbbs_http/http_client.rs:125-200`) only checks the transport result of
   `client.head(url).send()` and not the status code, so a 404 response usually still "works" as a TLS probe — but it
   violates the contract and a proxy that rejects HEAD outright would break the fallback chain. Also observed
   `GET → 200 ["common-oidc/null"]` with no providers: `login.go:108-118` always emits `common-oidc/` +
   `json.Marshal(nil)`; Flutter `user_model.dart` `queryOidcLoginOptions` decodes that suffix and returns `null`
   where a `List<dynamic>` is expected.
3. **包装格式。** Legacy AB `GET /api/ab` correctly returns `{"data":"<JSON string>"}` (observed
   `{"data":"{\"tag_colors\":\"{}\"}"}` on an empty book) and `POST /api/ab` accepts the same shape, returning 200
   `null`. But OIDC auth-query has **no** `body` wrapper: observed `400 {"error":"Oauth expired,please try again."}`;
   the success path at `ouath.go:132-137` likewise returns a bare `LoginRes`, while
   `src/hbbs_http/account.rs:179-199` requires `{"body":"<JSON string>"}` (and the "not yet authed" error must be
   inside that string). Heartbeat `{}` and sysinfo literal `SYSINFO_UPDATED` are correct in shape, but heartbeat is an
   empty stub — see row 25.
4. **URL 形态。** The client strips a trailing slash and rewrites `https://host:21114` to `https://host`
   (`src/common.rs:1047-1062`; `flutter/lib/common.dart:3635-3641`). The API does not depend on the absolute URL for
   these client flows; the configured `rustdesk.api-server` value is used for web-client config/advertising, not for
   signing or validating client requests. Publishing a normal TLS URL with a working HEAD is sufficient.
5. **access_token 生命周期。** Issued at `service/user.go:97-106` and `lib/jwt/jwt.go:26-43`: HS256 JWT when
   `jwt.key` is configured (matching the hbbs fork), otherwise `md5(username + time.Now().String())`. Stored verbatim in
   `user_tokens.token` with `expired_at` (default 168 h); `InfoByAccessToken` rejects expired rows (`service/user.go:74-85`);
   `Logout` deletes the row; `AutoRefreshAccessToken` (`service/user.go:504-511`) silently extends expiry on use.
   Bearer parsing in `http/middleware/rustauth.go:13-30` just strips the first 7 characters — it never checks the
   `Bearer ` prefix, but an empty `Bearer ` is 401 (observed `{"error":"Unauthorized"}`), which is the client's
   expected reset signal. When `jwt.key` is set, a failed `VerifyJWT` error is discarded and only `uid==0` is checked;
   the DB token remains authoritative.
6. **分页/gzip。** Client sends `current`/`pageSize` and loops while `current*100 < total`; server request structs bind
   `page` (`http/request/api/user.go:28-39`) and `validate:"required"` is inert under Gin's `binding:` tag, so the
   mismatch is **silent**, not a 400. Local test with 4 users: both `?current=1&pageSize=1` and `?current=2&pageSize=1`
   returned the same first user with `total:4` — the client would loop 4 times and see only 1 user. Same bug in
   `POST /api/ab/peers` (fixed `(1,1000)`) and `total:0` hardcodes in shared profiles/device groups. `GET /api/ab` with
   `Accept-Encoding: gzip` returned plain JSON with no `Content-Encoding` header; harmless (the hint is optional), but
   no gzip support exists server-side.
7. **错误响应形态。** `response.Error` → HTTP 400 `{"error":"..."}` (observed on malformed AB data), RustAuth →
   HTTP 401 `{"error":"Unauthorized"}`. Both are client-recognizable. Caveats: validation errors leak raw engine text
   (e.g. `invalid character 'o' in literal null`), and some handlers return `200 {"code":0,...}` envelopes where the
   contract expects an empty body — tolerated by the native client on fire-and-forget calls, but not uniform.

## 3. 鉴权与安全

- **默认管理员**：首次迁移创建 `admin` + 8 位随机口令，口令只打印到日志（`cmd/apimain.go:270-295`）；口令用 bcrypt
  落库（`utils/password.go:10-38`），可用 CLI `reset-admin-pwd` 重置。口令不参与 API 客户端登录之外的管理面鉴权。
- **token 存储/撤销**：明文 token 存 DB（见 §2.5），登出删行；无多设备强制失效接口（管理端 `user_token` 可批量删）。
  JWT 模式与 hbbs fork 共用密钥时，改密钥会使所有已签发 token 失效。
- **越权**：`CheckGuid` (`ab.go:484-521`) 校验 gid/uid/cid 一致性；`CheckUser{Read,Write,FullControl}Privilege`
  (`service/addressBook.go:263-271`) 基于共享规则；未发现"用 A 的 token 直接读 B 的地址簿"的路径。但
  `UpdateAddressBook` 按 `user_id` 全量替换，且读侧 1000 行上限，属于自身数据丢失风险而非越权。
- **CORS**：`http/middleware/cors.go` 实现了中间件但 `http/router/api.go:16` 中注册被注释；原生客户端不受影响，浏览器
  Web 客户端需同源或由反代补头。该中间件还会把 `Origin` 原样回显，启用前应改为白名单。
- **输入校验**：`http/controller/api/webClient.go:51-55` 对 `share_token` 做无检查的类型断言，畸形 JSON 触发 panic
  （由 gin.Recovery 转 500）；`/upload` 为公开 StaticFS（`api.go:104`），上传接口本身已注释；
  `/api/admin/user/register` 无鉴权，是否开放取决于 `app.register`（默认 false）。审计端点按契约无鉴权，服务端也不校验
  `nonce`，仅作日志采集。
- **管理面暴露**：`/_admin` 静态后台与 API 共监听（`http/router/router.go:22`），Swagger 由 `show-swagger` 控制，
  必须在反代层单独保护，不能因为 API 主机公开就一并放行。

## 4. hbbs fork 依赖边界（严格区分）

- **API 自身能独立工作**：`/api/login`、`/api/currentUser`、`/api/ab/*`、heartbeat/sysinfo、audit 等都是 HTTP
  接口，与 hbbs 镜像版本无关；用官方 OSS hbbs 也能登录并同步地址簿。
- **必须换 fork 才能生效**：强制登录（`MUST_LOGIN=Y`）与 hbbs 侧的 token 校验。客户端把 `access_token` 放进
  `PunchHoleRequest.token` / `RequestRelay.token`（`src/client.rs:462-474, 877-886`），但官方 hbbs 不读这两个字段，
  且 `RegisterPeer`/`RegisterPk` 根本没有 token 字段。因此**用官方镜像时"必须先登录才能连接"是静默失效**（没有报错、
  未登录设备照常注册/连接），不是 API 报错。要落地需 lejianwen/rustdesk-server fork + API `jwt.key` 与 fork 同密钥；
  若密钥不一致，`RustAuth` 会 401，这是显式失败而非静默失效。
- **WebSocket**：仓库 README 的 `ws-host` 只是写入 Web 客户端 JS 配置的自定义 WS Host
  (`http/controller/web/index.go:25`)，不是原生客户端与 hbbs 之间的鉴权通道，也不依赖 fork。
- **两条 hbbs 改造路线**（与契约文档 §6 一致）：扩展既有 policy hook，或整包换 fork；后者需重新验证既有 policy/relay 补丁。

## 5. 改动清单（按优先级，含相对工作量）

### 必须改（否则客户端主流程不可用）

| 改动 | 工作量 | 涉及文件 |
|---|---|---|
| `POST /api/ab/personal`：`personal=0` 返回 404，`personal=1` 返回 200+guid；不得再返回 200 `null` | S | `http/controller/api/ab.go:337-358` |
| OIDC auth-query 全部响应包一层 `{"body":"<JSON>"}`（含 "No authed oidc is found" 的轮询态） | M | `http/controller/api/ouath.go:63-137` |
| 注册 `HEAD /api/login-options`（200，与 GET 同体）；无 provider 时不输出 `common-oidc/` | S | `http/router/api.go:37`; `http/controller/api/login.go:103-123` |
| 分页统一用 `current`/`pageSize`：users、peers、ab/peers、shared/profiles、device-group，并返回真实 `total` | M | `http/request/api/user.go:28-39`; `http/controller/api/group.go:30,74,138`; `http/controller/api/ab.go:389,536` |
| `POST /api/login` 支持 `email_code`/`sms_code`/`tfa_code` 与 `email_check`/`tfa_check`/`secret`/`tfa_type`（若启用 2FA/邮箱验证则是硬需求） | L | `http/request/api/user.go:17-26`; `http/controller/api/login.go:29-92`; `service/user.go`; `model/user.go` |
| `UserPayload` 补 `display_name`/`avatar`/`verifier` | S | `http/response/api/user.go:17-30`; `model/user.go` |
| 去掉 legacy AB 的 1000 行读上限，或让全量替换只覆盖本次读取的页（防止 >1000 时被清空） | M | `http/controller/api/ab.go:32-56`; `service/addressBook.go:55-103` |

### 应该改（体验、控制通道或安全）

| 改动 | 工作量 | 涉及文件 |
|---|---|---|
| heartbeat 实现 `sysinfo`/`disconnect[]`/`strategy.config_options`/`modified_at` 响应字段 | M–L | `http/controller/api/index.go:41-63`; `model/serverCmd.go`; `service/` |
| 审计 note 变体解析 `note` 字段；避免 `action==""` 分支用空值覆盖既有行 | M | `http/request/api/audit.go:7-17`; `http/controller/api/audit.go:45-57` |
| `PeerUpdate` 支持 `note/username/hostname/platform`，`fid` 用安全类型断言 | S | `http/controller/api/ab.go:674-727` |
| Bearer 严格校验 `Bearer ` 前缀；CORS 改白名单后再启用 | S | `http/middleware/rustauth.go:13-30`; `http/middleware/cors.go`; `http/router/api.go:16` |
| Web 客户端 `share_token` 增加存在性/类型检查 | S | `http/controller/api/webClient.go:51-55` |
| shared profiles / device-group 去硬编码 `total:0`，`GET /api/ab` 补 `licensed_devices` | S | `http/controller/api/ab.go:389-447`; `http/controller/api/group.go:138-150` |
| 审计/组端点按需加输入校验与限流，错误文案不再回显底层异常原文 | S | `http/response/response.go:45-49`; `http/controller/api/audit.go` |

### 可选（仅当要求 37 路径 / 38 method+path 满覆盖）

| 改动 | 工作量 | 涉及文件 |
|---|---|---|
| `POST /api/ab/get`（legacy Sciter 拉取） | S | `http/router/api.go`; `http/controller/api/ab.go` |
| `POST /api/record` 分片录制上传（raw bytes + query 阶段） | L | 新 controller/service |
| `POST /api/switch-grant` Ed25519 验签 + `accepted`/`server_time` | M | 新 controller; `lib/jwt`-like key handling |
| `POST /api/audit/alarm`、`GET /api/audit/conn/active`、`PUT /api/audit` | M | `http/controller/api/audit.go`; `http/router/api.go` |
| `POST /api/devices/deploy`、`POST /api/devices/cli`（部署 token） | M | 新 controller + token 模型 |
| `/lic/web/api/plugin-sign`（Pro 私有，通常不需要） | — | 不适用 |

## 6. 本地验证记录（可复现、无环境特定值）

- `go build ./cmd` 成功；`go test ./...` 仅 `lib/cache` 的 5 个 Redis 集成测试因无外部 Redis 超时失败，其余包全绿。
- 用临时 SQLite + 回环端口起实例，逐个 curl 验证：
  - `HEAD /api/login-options` → 404 `text/plain`；`GET` → 200 `["common-oidc/null"]`（无 OIDC 配置）。
  - `POST /api/ab/personal` → 200 带 guid；`personal=0` 的另一实例 → 200 `null`；两者均非 404。
  - `GET /api/users?current=1&pageSize=1` 与 `current=2&pageSize=1` → 同一条首记录、`total=4`（4 个测试用户）。
  - `POST /api/ab` 畸形 data → 400 `{"error":"..."}`；空 Bearer 调 `currentUser` → 401 `{"error":"Unauthorized"}`。
  - `GET /api/ab` 带 `Accept-Encoding: gzip` → 无 `Content-Encoding` 头，返回纯 JSON。
  - `GET /api/oidc/auth-query` → 400 `{"error":"..."}`（无 `body` 包装）。
- 验证结束后进程与临时文件均已清理；未连接任何生产 hbbs，未占用生产端口。

## 7. 结论

按"登录 + 现代/旧版地址簿"这一实用范围，上游镜像已经能跑；但若按契约 37/38 严格核对，它不是即插即用：
地址簿模式判定、OIDC 包装、分页、HEAD 探测和 2FA 五处必须先修，强制登录还另需 hbbs fork 配合。

## 8. 对契约文档的修正

- `docs/api-server-compat.md:12`：原文 "**MVP is 6 method+path pairs** (the `HEAD` probe shares the `GET /api/login-options` path)"
  与同段"38 method+path pairs"的计数口径矛盾。按 method+path 计数，MVP 是 **7 对**（6 条路径；GET 与 HEAD 各算一对），
  已改为 "MVP is 7 method+path pairs (6 paths; GET and HEAD counted separately)"。其余各条经源码复核未发现错误。

## 9. 实现状态（2026-12-08，分支 `fix/client-contract`）

> 本轮在 `workspaces/rustdesk-api` 上按 §5 清单逐项修改并补回归测试。下面标记**已修 / 未修 / N/A**；
> §1–§8 保留为修复前的基线记录。分支只留在本地，origin 是上游仓库，未 push。

### 9.1 逐项状态

| 档位 | # | 项目 | 状态 | 实现位置（相对 `rustdesk-api/`） |
|---|---|---|---|---|
| 必须 | 1 | `POST /api/ab/personal` 404 语义 | **已修** | `http/controller/api/ab.go` `Personal`：`personal=0` → 404；`personal=1` → 200+guid |
| 必须 | 2 | OIDC auth-query `{body:"..."}` 包装 | **已修** | `http/controller/api/ouath.go` `writeOidcBody` 统一包装成功/轮询/错误 |
| 必须 | 3 | `HEAD /api/login-options` + `common-oidc/null` | **已修** | `http/router/api.go` 注册 HEAD；`login.go` 仅在有 provider 时输出 `common-oidc/` |
| 必须 | 4 | `current`/`pageSize` 分页与真实 `total` | **已修** | `http/request/api/page.go`；`group.go` `Users/Peers/Device`；`ab.go` `SharedProfiles/Peers` |
| 必须 | 5 | 登录 2FA / 邮箱验证码响应路径 | **已修** | `service/user.go` 挑战存储 + `utils/totp.go`；`http/controller/api/login.go` 两阶段 |
| 必须 | 6 | `UserPayload` 补 `display_name`/`avatar`/`verifier` | **已修** | `http/response/api/user.go` |
| 必须 | 7 | legacy AB 不截断、不全量替换丢 peer | **已修**（见偏差说明） | `service/addressBook.go` `ListAllByUserIdAndCollectionId` / `UpsertAddressBook`；`ab.go` `Ab/UpAb` |
| 应该 | 8 | heartbeat 控制通道 | **已修** | `service/heartbeat.go`；`http/controller/api/index.go` `Heartbeat` |
| 应该 | 9 | 审计 note 解析与防覆盖 | **已修** | `http/controller/api/audit.go`；`service/audit.go`；`model/audit.go` 增 `Guid`/`Note` |
| 应该 | 10 | PeerUpdate 字段白名单与类型断言 | **已修** | `http/controller/api/ab.go` `PeerUpdate`；`model/addressBook.go` 增 `Note` |
| 应该 | 11 | Bearer 前缀校验与 CORS 白名单 | **已修** | `http/middleware/rustauth.go`；`http/middleware/cors.go`；`config/gin.go` |
| 应该 | 12 | Web 客户端 `share_token` 空断言 | **已修** | `http/controller/api/webClient.go` `SharedPeer` |
| 应该 | 13 | `licensed_devices` / `total` 硬编码 | **已修** | `ab.go` `Ab`（`licensed_devices`）、`SharedProfiles`/`group.go` `Device`（真实 `total`），随 #4/#7 完成 |
| 可选 | 14 | `POST /api/ab/get` | **已修** | `http/controller/api/ab.go` `AbGet` |
| 可选 | 15 | `POST /api/record` | **已修** | `http/controller/api/record.go` |
| 可选 | 16 | `POST /api/switch-grant` | **已修** | `http/controller/api/switchgrant.go`（Ed25519 验签，公钥取自 deploy 登记的 `peer.pk`） |
| 可选 | 17 | `POST /api/audit/alarm` | **已修** | `http/controller/api/audit.go`；`model/auditAlarm.go`；按 `nonce` 去重 |
| 可选 | 18 | `GET /api/audit/conn/active` | **已修** | `http/controller/api/audit.go`，返回 JSON 字符串 GUID |
| 可选 | 19 | `PUT /api/audit` | **已修** | `http/controller/api/audit.go` `AuditNote` |
| 可选 | 20 | `POST /api/devices/deploy` | **已修** | `http/controller/api/devices.go`，部署 token 来自配置 |
| 可选 | 21 | `POST /api/devices/cli` | **已修** | `http/controller/api/devices.go` `Cli` |
| 可选 | 22 | `/lic/web/api/plugin-sign` | **N/A** | Pro 私有，按要求不实现 |
| — | — | 未修项 | **无** | 除 N/A 外全部完成 |

### 9.2 覆盖率前后对比

| 口径 | 修复前 | 修复后 |
|---|---|---|
| 37 路径：✅ 完整 | 13 | **36** |
| 37 路径：⚠️ 部分 | 15 | **0** |
| 37 路径：❌ 未实现 | 8 | **0** |
| 37 路径：🚫 / N/A | 1 | 1 |
| method+path 对（含 HEAD，共 38 对） | 29 对可用 | **37 对可用 + 1 对 N/A** |
| MVP（6 路径 / 7 对） | 1/6 路径完整 | **6/6 路径、7/7 对完整** |

### 9.3 明确偏差与理由（没有静默改变契约）

1. **legacy `POST /api/ab` 改为 upsert-only，不再整本替换删除。** 原实现配合 1000 行读上限会在客户端推送部分数据时静默删除其余 peer；
   删除统一走显式 `DELETE /api/ab/peer/{guid}`。代价：legacy 客户端单方面删掉的 peer 不会被服务端同步删除。
2. **2FA 凭据不通过邮件/短信投递。** 不引入 SMTP/短信依赖；邮箱验证码与 TOTP 种子写入服务日志，由外部投递系统或运维取用。
   顶层 `type` 固定 `email_check`，`tfa_type` 为 `email_check`/`tfa_check`，与 Flutter 的 `switch(resp.type)` 严格对齐。
3. **heartbeat 指令存内存，重启即清空**；未新增管理 UI，可由运维通过 `service.SetHeartbeatDirective` 下发。响应字段类型与客户端一致。
4. **switch-grant 要求设备先经 `deploy` 登记公钥**；无公钥时返回 `accepted:false` + `server_time`，不会误接受未登记设备。
5. **CORS 默认关闭**（`gin.cors-allow-origins` 留空），白名单模式下才回显 Origin；原生客户端不需要 CORS。
6. **可选端点按最小可用实现**：record 使用本地目录分片写、audit alarm 按 nonce 去重、devices/cli 只更新字段映射中列出的项。

### 9.4 验证证据（本地临时实例，全部已清理）

- `GOFLAGS=-mod=mod go build ./...` → OK；`go test ./... -skip TestRedis` → 所有包通过。
  仅跳过 `lib/cache` 的 5 个 Redis 集成测试：它们需要外部 Redis，与本次改动无关。
- 42+ 个新增回归测试随主题提交落地，覆盖 404/200 分支、HEAD、包装层、分页翻页去重、
  AB 增删不丢 peer、跨用户越权、two-stage 登录重放、TOTP、审计 note 防覆盖、switch-grant 验签等。
- 临时 SQLite 实例 + 回环端口 curl 实测：
  - `curl -I /api/login-options` → `200`；`GET /api/login-options`（无 provider）→ `[]`。
  - `personal=1` → `200 {"guid":...}`；`personal=0` → **`404`**。
  - `GET /api/oidc/auth-query?code=missing` → `400 {"body":"{\"error\":\"Oauth expired,please try again.\"}"}`。
  - `GET /api/users?current=1&pageSize=1` → `admin`；`current=2&pageSize=1` → `paged-1`，两者 `total=5`。
  - 预置 3 个 peer 后 `POST /api/ab` 推 1 个新 peer → 库内 4 个；`DELETE /api/ab/peer/1-1-0 ["orig-1"]` → 3 个，原 peer 未丢。
- **未能完成**：真实客户端 GUI E2E（Xvfb + 容器化官方客户端登录并同步地址簿）——
  本机没有 `docker` 也没有 `Xvfb`（只有 Flutter SDK），无法起无头 GUI；未假装完成。

## 10. 生产部署 + 真客户端 E2E（2026-12-08）

> §9 末尾的「未能完成」由本节补做：在 510s-dev（有 docker）构建镜像并部署到 qcloud-sh 生产，
> 再用 Xvfb 中的官方 1.5.4 客户端连生产 API 做实测。本节只记录可复现的拓扑、命令与结果；
> 不写任何密码/token 值，凭据只在宿主 600 文件里。

### 10.1 拓扑与产物

| 项 | 值 |
|---|---|
| 源码 | `rustdesk-api` 本地分支 `fix/client-contract`（9 提交，未推上游） |
| 镜像 | `rustdesk-api:contract-20261208`（sha256 `e0a3c5bfde9b14a3…`，156MB），多阶段 `golang:1.23-bookworm` builder（`CGO_ENABLED=1`）→ `debian:bookworm-slim`（glibc，不用 alpine/musl） |
| 构建机 | 510s-dev（`192.168.100.11`），源码 tar 过去后 `docker build -f .tmp/Dockerfile.contract` |
| 生产机 | qcloud-sh（`100.64.0.2`，公网 `110.40.168.232`），`docker save | ssh … docker load`（不走 registry：本机产物、免推凭据、无新基础设施） |
| 容器 | `rustdesk-api`，**host 网络但只监听 `127.0.0.1:21114`**，内存约 27MiB，数据卷 `/opt/rustdesk/api-data:/app/data`，`gorm.type=sqlite` |
| 反代 | Caddy vhost `rustdesk-api.wx2020.cn`，`route` 内先 `@admin path /api/admin/* /admin/* /_admin/* /webclient*`（basic_auth），再 `handle /api/*`（公开，原生客户端自带 Bearer），最后 catch-all basic_auth；`caddy validate` + `caddy reload`，未重启 Caddy |
| DNS | 华为云 `rustdesk-api.wx2020.cn` **A → 110.40.168.232**（recordset `ff808082a131148d01a254e8e15f0f4a`，TTL 300，只 A 无 CNAME/AAAA）；223.5.5.5 / 8.8.8.8 DoH 均返回该 A |
| 安全组 | 无新增端口，全部经 443 |

host 网络的取舍：与该机既有容器惯例一致、无 docker-proxy NAT，且 `127.0.0.1:21114` 由 `RUSTDESK_API_GIN_API_ADDR` 显式绑定，公网侧不可达；替代方案是 bridge + `-p 127.0.0.1:21114:21114`，更隔离但多一层 NAT，且 Caddy 与 API 分处两个网络命名空间会增加排障成本。

### 10.2 客户端 E2E 方法与结果

一次性容器 `ubuntu:22.04` + Xvfb/DBus/xdotool（**宿主不 apt 装包、不装桌面环境**），内置官方 1.5.4 客户端与私有运行库，配置写 `~/.config/rustdesk/RustDesk2.toml` 的 `[options]`（`api-server`、`custom-rendezvous-server`、`relay-server`、`key`、`allow-linux-headless`）。无窗口管理器时鼠标点击不稳定，**提交表单用 Enter 键**（登录/对话框按钮点击经常无效）。截图见 `docs/e2e/`。

| # | 场景 | 结论 | 证据 |
|---|---|---|---|
| 1 | GUI 登录 | **通过** | 填 `e2e-contract` + 密码后按 Enter，界面从 `Login` 变成 `Logout (e2e-contract)` 并显示用户卡片（`01-login-success.png`）；服务端生成 32 字符 token（`GET /api/admin/user_token/list` user_id=2, total=1）。 |
| 2 | 地址簿双向同步 | **通过** | 客户端登录后界面显示 **My address book**（说明 `POST /api/ab/personal` 返回 200+guid，非 legacy 404）。用该客户端 token 调 `POST /api/ab/peer/add/1-2-0` 新增 → `POST /api/ab/peers` total=1；服务端 `PUT /api/ab/peer/update/…` 改 alias → `GET /api/ab` 返回 `e2e-peer-B`；客户端点刷新后卡片显示 `keep-1`/`keep-2`/`new-3`（`02-address-book-synced.png`），证明 server→client 拉取生效。 |
| 3 | 删除语义（legacy AB upsert-only 的风险点） | **通过，风险已澄清** | 按 Flutter 原样发 `DELETE /api/ab/peer/1-2-0` + JSON 数组 `["1234567890"]` → `GET /api/ab` 目标 alias 消失（200/空列表）。upsert-only 只影响整本 `POST /api/ab`：预置 `1111111111`/`2222222222` 后只推 `3333333333`，结果 before/after 各三条全部保留，新增也落地（200/`null`）。即 **显式删除会同步删除；部分整本推送不会误删**。 |
| 4 | 强制 relay 连接 | **未通过（本轮失败，非服务端故障）** | 对端（qcloud 上一次性容器，ID `1220670`）已向 hbbs 注册；主控用 `/r` 后缀、`--relay`、`force-always-relay=Y` 三种方式都只得到 GUI `Connection error: Failed to secure tcp: deadline has elapsed: Please try later`（`04-relay-connection-error.png`），hbbr 日志没有本次 `New relay request`。同时段 hbbr 有真实成对中转记录（`New relay request … got paired … Both are raw`），说明生产 hbbr 本身可用；跨机无头客户端的握手失败原因未定位。不能声称该项通过。 |
| 5 | 失败报错 | **通过** | 错密码：GUI 登录框内联显示 **用户名或密码错误。**（`03-wrong-password.png`），API 为 `400 {"error":"用户名或密码错误。"}`；错 token：`GET /api/users` → `401 {"error":"Unauthorized"}`，与 `user_model.dart` 的 401 清 token 分支一致。均不是笼统网络错误。 |

### 10.3 坑与清理

1. **无 WM 的 Xvfb**：鼠标点击对 Flutter 对话框按钮经常无效，`xdotool key Return` 可靠；标签页切换要点右上角汉堡菜单而不是顶部标签。
2. **容器缺中文字体**：服务端中文错误首轮显示成方框；容器内 `apt-get install fonts-wqy-zenhei`（只在容器里）后可正常显示。
3. **Add ID 菜单点不开**：`address_book.dart` 的 Tags ⋮ 用局部坐标构造 `RelativeRect`，无 WM 时弹窗不在可视区域；因此 client→server 方向改用**客户端自己登录拿到的 token**调同一契约端点，server→client 方向仍由 GUI 刷新验证。这是本轮的验证边界，不是产品行为结论。
4. **两个 host-network 容器都用 `:99`** 时第二份 Xvfb 会撞 abstract X socket，表现为 `BadAccess (MIT-SHM)`；改用不同 DISPLAY（`:98`）。
5. **同宿主多实例 ID 相同**：`/proc/sys/kernel/random/boot_id` 在容器间共享，第二容器生成同一 RustDesk ID；把被控端放到另一台机器（qcloud）才拿到独立 ID。
6. 测试账号 `e2e-contract`（id=2）及其地址簿/token 已通过 `POST /api/admin/user/delete` 级联删除并复核（用户列表只剩 admin，user_id=2 的 token total=0）；两端一次性容器、临时镜像与构建目录已清理；首次启动打印的 8 位初始 admin 密码已被强随机密码替换（600 文件只在宿主），容器日志已清空。

### 10.4 回滚要点

停 `rustdesk-api` 容器、从主 compose 删该 service、从 Caddyfile 删 `rustdesk-api.wx2020.cn` vhost 后 `caddy validate && caddy reload`、删 DNS A 记录；`/opt/rustdesk/api-data` 与镜像可保留。操作前备份的 Caddyfile/compose 在 qcloud 的 `/root/backup/{caddy,root-compose}/`（时间戳 `20261208-170836` / `20261208-171346`）。

### 10.5 WebSocket 放行 + 强制 relay 复测（2026-12-09）

**安全组/端口**：qcloud-sh 与本案容器均**无**腾讯云 CLI 或凭据（`which tccli` 空、`/root/.tccli` 不存在、无 `TENCENTCLOUD_*` 环境变量），所以没走 API 改安全组。但从 510s-dev 直连出口实测 `110.40.168.232` 的 21118/21119 已是**真实可达**：不是 `/dev/tcp` 假阳性，而是对两口发 HTTP Upgrade 后都收到 `HTTP/1.1 101 Switching Protocols` + `sec-websocket-accept`。本机 `ss` 也确认 hbbs 监听 21118、hbbr 监听 21119，生产容器未重启。若需在控制台显式固化，只加两条（不动既有规则）：

| 协议 | 端口 | 源 | 备注 |
|---|---|---|---|
| TCP | 21118 | `0.0.0.0/0` | RustDesk hbbs WebSocket |
| TCP | 21119 | `0.0.0.0/0` | RustDesk hbbr WebSocket |

**强制 relay 复测（通过）**：照 `homelab-docs/runbooks/rustdesk-control-plane-e2e.md` §7 的双容器方案重跑——510s-dev 上一次性 `rd-hbbs`（`ALWAYS_USE_RELAY=Y`、`-r 127.0.0.1:21130`）/`rd-hbbr`（`-p 21130`，`RUST_LOG=debug`）；被控 GUI 容器在 510s-dev，主控 GUI 容器在 qcloud-sh，经本容器 SSH `-L/-R` 隧道（远端用 22116/22130 避开生产 21116）+ qcloud 临时 `192.168.100.11/32` 别名与用户态 TCP 转发。

- 被控 ID `1769386561`，主控连接 `1769386561/r`；永久密码经 `rustdesk --password` 写入（`Done!`）。
- 主控客户端日志：`#1 request relay attempt, id: 1769386561, uuid: 46198925-b1e1-4350-9fda-1e57850ecaba, relay_server: 192.168.100.11:21130, secure: true`；`96.176191ms used to establish Relay connection with TCP punch`；`Received first video frame`。
- 本次 rd-hbbr 日志（ strongest ）：`New relay request 46198925-… from [::ffff:192.168.100.11]:43993` → `Relayrequest 46198925-… from [::ffff:192.168.100.11]:44206 got paired` → `Both are raw`。rd-hbbs 日志 `ALWAYS_USE_RELAY=Y`、`relay-servers=["127.0.0.1:21130"]`。
- 截图 `docs/e2e/05-relay-forced-controller.png`：主控窗口标签 `1769386561/r`，画面里是被控端 Xvfb 的 xlogo/X 与 xclock。
- 上一轮 `Failed to secure tcp` 的原因在复测中定位为**客户端 key 用错**：首轮把生产 hbbs 的公钥填给了本地测试 hbbs，客户端报 `Key mismatch(2)`；改用本地 hbbs 自己的公钥后即连成。不是 relay 通道问题。

**WebSocket 客户端实测（未通过，如实记录）**：`allow-websocket = 'Y'`（来自 `consts.dart` 的 `kOptionAllowWebSocket`）写入 `[options]` 后，客户端确实改走 WS：

- 日志 `start tcp: ws://192.168.100.11:21118`（IP+21116 配置被 client 自动 +2 成 WS 口）；域名写法 `ws://qcloud.wx2020.cn/ws/id` 会先吃 Caddy 的 `308 → https`，必须显式用 IP 或端口。
- hbbs 侧有对应连接：`Tcp connection from …:52786, ws: true` → `Server handshake done.`（同一轮生产 hbbs/hbbr 未重启）。
- 但随后客户端报 `unknown RegisterPkResponse`，紧接着 `WebSocket protocol error: Connection reset without closing handshake`、`rendezvous mediator error: WebSocket protocol error`；hbbs 在同一毫秒记 `Tcp connection … closed`。生产 IP `110.40.168.232:21118`、本地测试 hbbs、带/不带 `-k`、带/不带 `ws://` 前缀四种组合都复现同一错误。
- 结论：**WS 传输层已打通（端口与握手都验过），但 1.5.4 客户端在该服务端的 WS 注册阶段失败，WS 模式当前不可用**；不再继续改生产配置去凑通，未把「生产 hbbr 有别的配对」当成本项证据。

清理：两端一次性容器、镜像、SSH 隧道、qcloud loopback 别名与转发进程、临时目录全部删除；510s-dev 与 qcloud 容器清单/端口复核回基线，生产 hbbs/hbbr uptime 未变。

### 10.6 WS 注册失败根因（2026-12-09，源码 + 裸帧实证）

**一句话根因**：OSS `hbbs` 的 **TCP/WS 路径对 `RegisterPk` 直接回 `NOT_SUPPORT(=6)`**，而桌面客户端在 WS 上正好走这条路径；客户端只识别 OK/UUID_MISMATCH/NOT_DEPLOYED，收到 6 就打 `unknown RegisterPkResponse` 并断链。**不是路径、子协议、版本错配或反代问题**；官方定义 `allow-websocket` 只支持 **Pro server ≥ 1.5.7**，OSS hbbs 1.1.16 本就不支持原生客户端 WS 注册。

源码证据（均在 `vendor/` 快照内，可读）：

| 事实 | 位置 |
|---|---|
| WS 监听 = `port+2`（21116→21118）；`accept_hdr_async` 回调**只读 X-Real-IP/X-Forwarded-For**，不校验路径、不协商 `Sec-WebSocket-Protocol`；循环只处理 `Message::Binary`，protobuf 字节直接进 `handle_tcp(..., ws=true)` | `vendor/rustdesk-server/src/rendezvous_server.rs:118`, `:1200-1260` |
| `handle_tcp` 的 `RegisterPk` 分支：`let res = register_pk_response::Result::NOT_SUPPORT; … send_to_sink` | `vendor/rustdesk-server/src/rendezvous_server.rs:601-609` |
| 对照：`handle_udp` 的 `RegisterPk` 分支才做真正的 uuid/pk 校验并返回 `OK` | `vendor/rustdesk-server/src/rendezvous_server.rs:379-465` |
| protobuf：`RendezvousMessage.register_pk=15`、`register_pk_response=16`；`RegisterPkResponse.Result.NOT_SUPPORT=6` | `vendor/rustdesk-server/libs/hbb_common/protos/rendezvous.proto:95-116`, `:243-268` |
| 客户端收到未知 enum 即打 `unknown RegisterPkResponse`（1.4.9 快照在 `:378`；1.5.4 二进制为 `:579`） | `vendor/rustdesk/src/rendezvous_mediator.rs:350-379` |
| 客户端 `check_ws`：IP → `ws://IP:21118`（无路径），域名 → `ws(s)://domain/ws/id`（relay 为 `/ws/relay`）；`ws_config=None`，无子协议 | 上游 `rustdesk/hbb_common/src/websocket.rs:350-415`（`vendor/rustdesk/libs/hbb_common` 是空子模块） |
| 官方参数说明：`allow-websocket` 仅 client ≥1.4.0 **且 Pro server ≥1.5.7**，WS 只支持 relay；OSS 文档说 21118/21119 是「用于 web client」，不用 web client 时应关闭 | `rustdesk.com/docs/en/self-host/client-configuration/advanced-settings#allow-websocket`、`.../rustdesk-server-oss/install#firewall` |

**裸帧实证**（本地一次性 hbbs，`RUST_LOG=debug`，不做 MITM）：Python 直接对 `192.168.100.11:21118` 做 WS Upgrade（返回 `101`），发一帧 protobuf `RendezvousMessage{register_pk{id,uuid,pk}}`（字段 15，WS binary frame，带 mask），收到响应帧 `82 05 82 01 02 08 06` → payload `82 01 02 08 06` = 字段 16 `register_pk_response`、内嵌字段 1 `result` = **6 (NOT_SUPPORT)**；hbbs 同毫秒 `ws: true` / `Server handshake done.` / `Tcp connection … closed`。这与客户端日志的错误完全对齐。

**1.4.9 vs 1.5.4 对照**：从 GitHub Release 取 `rustdesk-1.4.9-x86_64.deb`，解包进一次性容器，对**同一个本地 hbbs** 开 `allow-websocket='Y'`：

| 客户端 | 日志 | 结果 |
|---|---|---|
| 1.4.9（deb 解包） | `start tcp: ws://192.168.100.11:21118` → `rendezvous_mediator.rs:378 unknown RegisterPkResponse` → `websocket.rs:282 Connection reset without closing handshake` | 失败 |
| 1.5.4（既有解包客户端） | `start tcp: ws://192.168.100.11:21118` → `rendezvous_mediator.rs:579 unknown RegisterPkResponse` → 同样连接重置 | 失败 |

两者现象一致（仅源码行号不同），**排除版本错配**。

**Web 客户端**：官方 Web 客户端与原生客户端共用 `/ws/id`、`/ws/relay` 两个路径（由反代转到 21118/21119）；hbbs 侧不区分「原生 WS」和「Web WS」，只按是否 Binary protobuf 处理。OSS 文档明确这两口「用于 web client」，且**警告**：WS 上 `X-Real-IP`/`X-Forwarded-For` 被无条件信任，直接对公网开放可被伪造 IP 绕过限流；因此上一节给出的 `0.0.0.0/0` 规则**应更正为仅允许反代源**，不通过反代时建议关闭 21118/21119。

**最小可行方案（按成本排序）**：

1. **保持现状**：OSS 架构继续用 21115/21116(UDP+TCP)/21117；原生客户端不开 WS。要公网收敛只能上 Pro。
2. **Pro 路线**：升级到 RustDesk **Pro ≥1.5.7**（带 license），客户端 `allow-websocket=Y` + ID/中继填**域名**（`api-server` 为 https 时自动 `wss://`），Caddy/Nginx 把 `/ws/id`→21118、`/ws/relay`→21119、读超时 ≥120s、覆盖 `X-Forwarded-For`，只放 443。注意 WS 模式强制中继。
3. **自改 OSS hbbs**：把 `handle_tcp` 的 `RegisterPk` 分支改成复用 UDP 的注册逻辑并返回 `OK`（第三方 fork 如 CortenDesk/betterdesk 已这样做）；需 Rust 工具链编译与长期跟上游，工作量明显大于 1/2，不在本次范围。
