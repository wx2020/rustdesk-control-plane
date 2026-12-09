# rustdesk（RustDesk Control Plane）项目记忆

## 项目定位

保留 RustDesk 官方通信层（hbbs/hbbr），在上层增加独立管理后台（控制面）。工作区 `/home/openchamber/workspaces/rustdesk`；已是 git 仓库并推送公开仓库（`main`）。

- 客户端不修改；通信数据不经过管理后台；直连会话不经过 hbbr。
- 管理数据使用独立 PostgreSQL（`DATABASE_URL`），不依赖 hbbs 的 SQLite。
- 架构边界（已文档化，勿对外承诺）：客户端协议无稳定源端 RustDesk ID → 不能做源设备→目标设备 ACL；直连会话无法由后台断开/精确观测。

## 当前结构（2026-09-21 更新）

- `vendor/rustdesk-server`：官方 1.1.17 快照（a7736be）+ **本仓库策略补丁**（已突破"vendor 不改"旧约定，决策记录：静态代码接入，待 Rust 环境编译验证）
  - `src/policy.rs`：策略客户端、800ms 超时、缓存 `CONTROL_PLANE_CACHE_TTL`（默认5s）、熔断 `CONTROL_PLANE_CIRCUIT_OPEN_FOR`（默认15s）、事件重试3次（内存态，无持久化队列）
  - `src/rendezvous_server.rs`：RegisterPeer/RegisterPk/Punch Hole/Request Relay 接入策略
  - `src/relay_server.rs`：Relay 建立前策略 + `disconnect <sessionKey>` console 命令 + 生命周期事件
- `vendor/rustdesk-server-demo`、`vendor/rustdesk`：未改动的官方快照
- `admin/`：Node.js ≥20 控制面（唯一运行时依赖 `pg`）
  - `server.js`：HTTP API、子进程管理、策略判定、保留清理、Token 轮换、OAuth 路由
  - `store.js`：MemoryStore（测试）/PostgresStore，自动执行 `admin/migrations/`（001-008）
  - `auth.js`：scrypt 本地登录、HttpOnly SameSite Cookie、CSRF、RBAC、持久化会话（admin_sessions 表）、可信代理身份映射
  - `oauth.js`：OAuth 2.0 / OIDC (Authelia) 客户端、PKCE (S256)、State 签名与防篡改校验、UserInfo 抽取与 JIT 用户建档
  - `observability.js`：Prometheus 指标、固定窗口限流、日志脱敏、X-Forwarded-For
  - `migrations/`：8 个版本化 SQL；`schema_migrations` 记录已应用版本
  - `backup.sh` / `restore.sh`：`npm run backup` / `npm run restore`（restore 需 `RESTORE_CONFIRM=Y`）
  - `oauth.test.js` / `server.test.js`：OAuth PKCE、发现与回调单测与集成测试
  - `postgres.test.js`：需 `TEST_DATABASE_URL`，否则跳过
  - `public/`：中文单页控制台（原生 HTML/CSS/JS，无框架），首屏三轨状态、状态色体系、响应式布局、单点登录 UI 适配
- `patches/`：`patches/rustdesk-server/0001-control-plane-policy.patch` 标准 Patch 资产
- `scripts/`：`scripts/sync-server.js` 跨平台上游同步与补丁管理工具（`npm run sync:server:check` / `sync:server:apply` / `sync:server:export`）
- `.github/workflows/upstream-sync.yml`：上游定时版本探测与补丁门禁自动化工作流
- `vendor/rustdesk-server/.upstream-rev`：上游基准仓库、Commit、Tag 与 Patch 映射清单
- `docs/`：`AUTHENTICATION-OAUTH.md`（Authelia 接入指南与配置范例）、`IMPLEMENTATION-TODO.md`、`OPERATIONS-RUNBOOK.md`、`SE-ARCHITECTURE.md`、`api-server-compat.md`（官方客户端 HTTP API 服务器接口清单、MVP 边界、hbbs 依赖与两条兼容路线，源码位置为单一事实源，勿在此重复）、`api-server-gap.md`（lejianwen/rustdesk-api v2.7 与该契约的逐条覆盖矩阵、语义差异、改动清单）、`feature-matrix.md`（Pro 11 项功能清单 + 客户端三项网络设置的源码/运行证据核对；结论以这三篇为准，勿在此重复）

## 核心机制

- 设备状态：`pending/approved/rejected/disabled`；未知设备默认 `UNKNOWN_DEVICE_POLICY=pending`
- 策略版本 `device-owner-department-v1`：目标设备 approved 且未禁用、负责人未禁用、部门未禁用 → allow；规则（设备/组/标签匹配，allow/deny/force_relay，priority 升序）在此之后
- 策略 API：`/api/policy/check`、`/api/policy/events`，Bearer Token = `CONTROL_PLANE_TOKEN` + 轮换期 `CONTROL_PLANE_TOKEN_NEXT`（timingSafeEqual）
- 事件：`eventId` 幂等（communication_events）；`relay_start/relay_end` 按 `sessionKey` 投影 sessions
- 保留清理：审计365天/事件90天/已结束会话180天（环境变量可调），定时+手动 `POST /api/admin/retention/run`
- 审计导出：`GET /api/admin/audit/export`（CSV）
- Metrics：`/metrics`，可用 `METRICS_TOKEN` Bearer 或管理员会话

## 验证状态（2026-09-21）

- `npm test`：**19 通过 / 4 跳过**（4 项 PostgreSQL 集成测试：migration 幂等、20 并发设备唯一约束、20 并发事件幂等+会话投影、JSONB——需 TEST_DATABASE_URL）
- 语法检查全部通过（node --check、bash -n）；restore 脚本无凭据时正确拒绝执行
- 预览实例验证过：`ADMIN_PORT=3001 ADMIN_PASSWORD=... ADMIN_ALLOW_MEMORY_STORE=Y npm start`，静态资源 200
- **未验证（环境阻塞，本容器无 cargo/rustc/docker/psql）**：Rust 编译、hbbs/hbbr 启动、官方客户端互操作、真实 PostgreSQL 执行、fail-open/closed 故障注入

## 上游 API 审查与修复（2026-12-08）

- 审查对象 `workspaces/rustdesk-api`（`lejianwen/rustdesk-api/v2`，`master` @ `v2.7-1-gc5687e1`），完整源码；路由总表是 `http/router/api.go`（客户端 API）+ `http/router/admin.go`（管理面），判覆盖必须先查它。
- 契约 37 路径中：完整 13 / 部分 15 / 未实现 8 / Pro 专属 1；MVP 6 路径只有 `POST /api/logout` 完整。**五处硬伤**：`POST /api/ab/personal` 永不返回 404（legacy AB 模式不可达）、OIDC auth-query 缺 `{body:"<JSON>"}` 包装、`GET /api/login-options` 未注册 HEAD 且无 provider 时吐 `common-oidc/null`、分页绑定 `page` 而客户端发 `current`（静默只给第一页）、`POST /api/login` 无 2FA/验证码响应。详见 `docs/api-server-gap.md`。
- **踩坑**：Gin 1.9.0 的默认 validator 读 `binding:` 标签，源码里的 `validate:"required"` 对 `ShouldBindQuery` 不生效——不要把分页错位误判成 400，它实际是静默回落到第 1 页。
- 上游 API 自身不依赖 hbbs 版本；**强制登录（MUST_LOGIN）必须换 hbbs fork**，用官方镜像时是静默失效（hbbs 不读 PunchHole/Relay 的 token），API 不会报错。仓库的 `ws-host` 只是 Web 客户端配置，不是原生鉴权通道。
- 本地验证套路：`go build ./cmd` 需 `GOFLAGS=-mod=mod`（`go.sum` 被 .gitignore）；`go test ./...` 仅 `lib/cache` 的 5 个 Redis 集成测试因无外部 Redis 失败；用临时 SQLite + 回环端口起实例即可 curl 验证 404/HEAD/包装/分页，验证后清理进程。`vendor/` 客户端快照 1.4.9 是语义冲突时的最终判据。
- 后续在同一仓库的本地分支 `fix/client-contract`（origin 是上游，**未 push**）按清单完成全部非 Pro 项：37 路径覆盖率从 ✅13/⚠️15/❌8 变为 ✅36/⚠️0/❌0（plugin-sign 为 Pro N/A），MVP 6/6。逐项状态、验证证据与偏差理由见 `docs/api-server-gap.md` §9。
- **偏差须记住**：legacy `POST /api/ab` 改 upsert-only（删除走显式 DELETE，防部分推送丢数据）；2FA 凭据只写日志、不引邮件依赖；heartbeat 指令存内存且重启清空；switch-grant 需用 deploy 登记的设备公钥验签；CORS 默认关闭。
- 本机没有 `docker`/`Xvfb`（只有 Flutter SDK），无法做无头 GUI 客户端 E2E；API 契约只能靠单测 + curl 验证，不要声称做过客户端联调（生产 Xvfb E2E 由另一会话完成，证据在 `api-server-gap.md` §10）。
- **Pro 功能清单核对（2026-12-09）**：11 条 = ✅5（用户/设备无上限、并发无代码上限、地址簿、审计、并发细节见文档）/ ⚠️4（2FA 生产关闭、Web 控制台非 Pro、Change ID 仅客户端自改、单中继）/ ❌1（访问控制：官方 hbbs 不回调策略）/ 🔧1（集中设置只有 heartbeat 传输层、无编辑器/持久化）。WebSocket 两口（TCP 21118/21119）已于 2026-12-09 实测公网可达（真实 WS Upgrade 返回 101；云上无 CLI/凭据故未走 API 改安全组），但客户端 1.5.4 开 `allow-websocket='Y'` 后只在注册阶段报 `unknown RegisterPkResponse` + 连接重置，**WS 模式当前不可用**；根因已定：OSS hbbs 的 TCP/WS 路径对 RegisterPk 直接回 `NOT_SUPPORT(6)`（`rendezvous_server.rs:601-609`），真正注册逻辑只在 UDP 分支（`:379-465`），客户端只认 OK/UUID_MISMATCH/NOT_DEPLOYED；1.4.9 与 1.5.4 对同一本地 hbbs 都失败，排除版本错配；官方 `allow-websocket` 仅支持 Pro server ≥1.5.7，OSS 21118/21119 是 webclient 用且无条件信任 X-Real-IP/X-Forwarded-For，不应直接公网放行。详见 `docs/api-server-gap.md` §10.5/§10.6；Disable UDP 切到 TCP 21116，客户端自称 OSS 不支持、未实测；insecure TLS 回退对无 TLS 的 hbbs 无意义。客户端 OIDC 与 `web-sso` 是两套：生产 `/api/login-options` 只有 `webauth` 伪 provider（无真实 OIDC provider），`/_admin` 由 Caddy basic_auth 保护而非 Authelia forward-auth。

## 关键环境变量（完整表见 README.md）

生产必填：`DATABASE_URL`、`ADMIN_PASSWORD`；非 loopback 需 `ADMIN_COOKIE_SECURE=Y`
安全联动：`ADMIN_PROXY_AUTH_TRUST=Y` 必须同时 `ADMIN_TRUST_PROXY=Y`（auth.js 与 server.js 双重校验）

## 当前待办（详见 docs/IMPLEMENTATION-TODO.md）

- P0：PostgreSQL 16 实测（`docker compose -f docker-compose.test.yml up -d && npm run test:postgres`）、备份恢复演练、Rust 构建与三种模式验证、官方客户端端到端、生产安全审查
- P1：列表分页下推 PostgreSQL、事件持久化队列/死信、结构化日志与告警、管理台组织 CRUD/批量审批/规则一键回滚
- P2：源端 ACL / 直连可观测性 / 直连断开——协议验证后的决策项，不作为交付承诺

## 行为约定

- vendor/ 内官方代码保持快照可对比；**唯一例外**是 rustdesk-server 的策略补丁（已发生，上游同步时需重放审查，见 Runbook 第9节）
- 定制代码一律放 `admin/`；后台定位"进程级运维控制 + 官方 console 透传 + 策略判定"，不重写通信逻辑
- 文档状态口径：`[x]` 仅代表 Node 本地验证，不代表 PostgreSQL/Rust/生产可用；`[V]`（目标验证）才是发布阻塞项的完成状态
