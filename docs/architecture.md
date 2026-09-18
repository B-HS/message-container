# 아키텍처

> 최종 갱신: 2026-08-25 · 기준: dev 브랜치

macOS Messages(`chat.db`)를 읽어 조회 API 로 제공하는 백엔드의 계층 구조·데이터 흐름·설계 근거.
스택 합의는 [docs/acknowledge/2026-08-25-project-stack.md](./acknowledge/2026-08-25-project-stack.md), 실행 절차는 [docs/setup.md](./setup.md), API 스펙은 [docs/api.md](./api.md), MCP 가이드는 [docs/mcp.md](./mcp.md), 테스트 구성은 [docs/testing.md](./testing.md) 참고.

## 0. 노출 모델 (단일 origin)

웹(Next, 32000)이 유일한 노출면이다. 브라우저·스크립트·MCP 클라이언트 모두 웹 origin 으로 접근하고, 웹의 라우트 핸들러가 내부 네트워크의 백엔드(33000)로 중계한다: `/api/be/[...path]`(쿠키 또는 Bearer 패스스루) · `/mcp`(스트리밍 프록시) · `/openapi.json`(패스스루). 백엔드 직접 노출은 compose `ports` 옵트인 + `CORS_ALLOWED_ORIGINS` 옵트인. 근거: [acknowledge/2026-08-25-single-origin-proxy.md](./acknowledge/2026-08-25-single-origin-proxy.md)

## 1. 계층 구조

backend.md 의 계층형 구조를 따른다: `Route → Service → ServiceDb(compose 구현) → Drizzle`.

| 계층      | 위치                                     | 책임                                                                                                                                                                                                                   |
| --------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Route     | `route/*.ts`                             | DTO 검증(`validator` + Zod), `withErrorHandling` 으로 감싼 핸들러, 응답 봉투 직렬화. HTTP 이외의 것을 모른다                                                                                                           |
| Service   | `service/domain/{message,auth,log}/*.ts` | 도메인 로직. HTTP·Drizzle 을 모르며, `*ServiceDb` 인터페이스에만 의존한다. "없음"은 `null` 반환으로 표현하고, 그걸 에러로 바꾸는 것은 Route 의 몫이다                                                                  |
| ServiceDb | `compose/provider/{sqlite,mysql,pg}.ts`  | Service 가 정의한 `*ServiceDb` 인터페이스(`SyncServiceDb`·`ChatServiceDb`·`MessageServiceDb`·`AttachmentServiceDb`·`AuthServiceDb`·`LogServiceDb`)를 provider 별 Drizzle 쿼리로 구현한다. Drizzle 은 여기서만 등장한다 |
| DB        | `db/schema.{sqlite,mysql,pg}.ts`         | 컨테이너 자체 DB 스키마(3 dialect 각각 정의)                                                                                                                                                                           |

Route 는 `compose()` 가 반환한 Service 인스턴스만 주입받는다(`route/index.ts` → `createRouter(composed)`). Service 는 자신의 `*ServiceDb` 타입을 직접 선언하고, provider 구현이 그 계약을 채우는 구조라 Service 코드는 provider 를 몰라도 된다.

## 2. 데이터 흐름

```
chat.db(macOS, read-only) → chatDbReader.readBatch() → syncService.runOnce() → normalizeBatch() → serviceDb.sync.saveBatch() → 컨테이너 DB
컨테이너 DB → serviceDb.{chat,message,attachment}.* → *Service → Route → 조회 API 응답
```

1. **읽기**: `service/shared/chat-db-reader.ts` 가 live `chat.db` 를 `bun:sqlite` 로 `readonly: true` 열어, `message.ROWID > afterRowId` 조건으로 커서 이후 배치를 SELECT 한다. 연관된 `chat`·`handle`·`chat_message_join`·`chat_handle_join`·`attachment`·`message_attachment_join` 도 같은 배치에서 함께 읽어 Zod 스키마(`rawMessageSchema` 등)로 파싱한다. 날짜(`m.date`)는 나노초/초 단위 판별 SQL을 거쳐 ms 로 변환된다.
2. **정규화**: `sync-service.ts` 의 `normalizeBatch()` 가 원시 row 를 저장용 타입(`SyncMessageRow` 등)으로 바꾼다. `text` 가 비어 있으면 `attributedBody` 를 `extractTypedstreamText()` 로 best-effort 추출하고, Apple epoch(`msSinceAppleEpoch`)를 `appleEpochMsToUtcMs()` 로 Unix ms 로 변환한다.
3. **적재**: `serviceDb.sync.saveBatch(batch, cursor)` 가 provider 트랜잭션 안에서 `handles → chats → chatHandles → messages → attachments` 순으로 upsert(`onConflictDoUpdate`/`onConflictDoNothing`)하고, 마지막에 커서(`sync_state.cursor`)를 같은 트랜잭션으로 갱신한다. 대량 배치는 `chunk()` 로 `INSERT_CHUNK_SIZE`(500)씩 나눠 삽입한다.
4. **조회**: `chatService`/`messageService`/`attachmentService` 가 같은 컨테이너 DB 를 읽어 API 응답을 만든다. 메시지 조회는 `handles` 를 LEFT JOIN 해 발신자 주소(`senderAddress`)를 함께 반환한다.

## 3. 디렉토리 맵

| 경로                         | 내용                                                                                                                                                                                                                               |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `index.ts`                   | 부트스트랩 — `getEnv()` → `createDbClient` → `runMigrations` → `compose()` → `createPanelRoute`·`createMcpRoute`·`createAuthRoute`·`createRouter()` mount → `/openapi.json` → sync 워커(`setInterval`) 시작                        |
| `route/`                     | HTTP 엔드포인트 팩토리(`createChatRoute` 등) + `route/index.ts` 의 `createRouter` 조립, `panel.ts`(웹 패널), `mcp.ts`(MCP 서버), `auth.ts`(REST 인증: status·setup·login·revoke), `key.ts`(REST 키 관리: 목록·생성·폐기)           |
| `middleware/`                | Hono 미들웨어 — `require-api-key.ts`(`/api/*` 전체 게이트, §6)                                                                                                                                                                     |
| `service/domain/message/`    | 도메인 서비스 — `chat-service.ts`·`message-service.ts`·`attachment-service.ts`·`sync-service.ts`                                                                                                                                   |
| `service/domain/auth/`       | 인증 서비스 — `auth-service.ts`(패스워드·세션·API 키, §6). 인증 이벤트를 §10 의 logService 로 기록한다                                                                                                                             |
| `service/domain/log/`        | 로깅 서비스 — `log-service.ts`(기록·조회·보존 상한 정리, §10)                                                                                                                                                                      |
| `service/shared/`            | 도메인에 속하지 않는 공유 서비스 — `chat-db-reader.ts`(원본 chat.db 읽기)                                                                                                                                                          |
| `dto/`                       | Zod 스키마 — `common.ts`(페이지네이션·id 파라미터), `message.ts`(검색 쿼리), `attachment.ts`(messageIds 일괄 조회), `panel.ts`(패스워드 설정·로그인·키 생성, §6), `auth.ts`(setup·login 바디), `log.ts`(로그 조회 쿼리·level enum) |
| `compose/`                   | 의존성 조립 — `index.ts`(compose 루트), `provider/{sqlite,mysql,pg}.ts`(ServiceDb 구현), `provider/constants.ts`(상태 키·청크 크기)                                                                                                |
| `db/`                        | `index.ts`(provider 별 Drizzle 클라이언트 생성 + 마이그레이션 실행), `schema.{sqlite,mysql,pg}.ts`(3 dialect 스키마)                                                                                                               |
| `lib/`                       | 횡단 유틸 — `env.ts`·`error*.ts`·`api-response.ts`·`with-error-handling.ts`·`validation-hook.ts`·`bearer-token.ts`·`apple-time.ts`·`typedstream.ts`·`collection.ts`                                                                |
| `drizzle/{sqlite,mysql,pg}/` | provider 별 마이그레이션 산출물                                                                                                                                                                                                    |
| `tests/`                     | `lib/`·`dto/`·`service/`·`compose/`(단위·통합) + `e2e/`(전체 배선·패널·MCP·실 프로세스 부트) — 상세는 [docs/testing.md](./testing.md)                                                                                              |

## 4. Provider 선택 구조

`DB_PROVIDER`(`mysql`(기본) · `sqlite` · `postgres`, `lib/env.ts` 의 `envSchema`)에 따라 컨테이너 자체 DB 구현이 갈린다.

- `db/index.ts` 의 `createDbClient(env)` 가 provider 별 Drizzle 인스턴스(`drizzle-orm/bun-sqlite` · `drizzle-orm/mysql2` · `drizzle-orm/bun-sql`)와 마이그레이션 폴더(`drizzle/{sqlite,mysql,pg}`)를 고른다. `sqlite` 이외는 `DATABASE_URL` 이 필수이며, 없으면 `envSchema` 의 `superRefine` 에서 검증 에러로 막는다.
- `compose/index.ts` 의 `createServiceDb(client)` 가 `client.provider` 값으로 `createSqliteServiceDb` / `createMysqlServiceDb` / `createPgServiceDb` 중 하나를 골라 `*ServiceDb` 세트(`sync`·`chat`·`message`·`attachment`·`auth`·`log`)를 만든다.
- 세 provider 구현은 같은 `*ServiceDb` 인터페이스를 채우므로, Service·Route 코드는 provider 분기를 전혀 갖지 않는다.
- provider 별 실 연동 검증 상태는 [docs/quality-assurance/provider-verification.md](./quality-assurance/provider-verification.md) 참고 — sqlite 는 자동 테스트로 상시 검증되고, mysql·postgres 는 실 DB 기동이 필요해 별도 확인 대상이다.

## 5. 에러 체계

backend.md §6 의 3-파일 중앙화를 그대로 따른다.

- `lib/error-code.ts` — `ERROR_CODE` 상수(`UNAUTHORIZED`·`AUTH_ALREADY_SETUP`·`AUTH_INVALID_PASSWORD`·`AUTH_LOCKED`·`VALIDATION_ERROR`·`CHAT_NOT_FOUND`·`ATTACHMENT_NOT_FOUND`·`ATTACHMENT_FILE_NOT_FOUND`·`ATTACHMENT_PATH_INVALID`·`SYNC_SOURCE_UNAVAILABLE`·`INTERNAL_ERROR`) + `ErrorCode` union
- `lib/error-message.ts` — 코드별 한국어 메시지(`ERROR_MESSAGE`)
- `lib/error.ts` — `STATUS_MAP`(코드 → HTTP 상태, `UNAUTHORIZED` → 401), `createAppError(code, details?)`, `isAppError()`

Route 는 `null` 을 받으면 `throw createAppError('CHAT_NOT_FOUND')` 식으로 도메인 부재를 HTTP 에러로 바꾼다. 모든 핸들러는 `lib/with-error-handling.ts` 의 `withErrorHandling()` 으로 감싸져 있어, `isAppError` 인 에러는 해당 `statusCode` 로, 그 외 처리되지 않은 예외는 `console.error('[unhandled]', ...)` 로 로깅 후 `INTERNAL_ERROR`(500) 로 변환된다. 요청 검증 실패는 `lib/validation-hook.ts` 의 `validationHook` 이 Zod 결과를 받아 `VALIDATION_ERROR`(400) 봉투로 직접 응답한다. 응답 `details` 는 `lib/api-response.ts` 의 `errorResponse()` 가 `NODE_ENV !== 'production'` 일 때만 포함시킨다. `UNAUTHORIZED` 는 route 가 아니라 §6 의 `require-api-key` 미들웨어와 `route/mcp.ts` 가 직접 `errorResponse()` 로 응답한다(`withErrorHandling` 을 거치지 않는다).

## 6. 인증 계층

개인용 단일 사용자 전제로 별도 계정 시스템(OAuth 등) 없이 앱 패스워드 + API 키 방식을 쓴다. 합의 근거는 [docs/acknowledge/2026-08-25-auth-mcp.md](./acknowledge/2026-08-25-auth-mcp.md) 참고.

| 구성 요소                  | 위치                                  | 책임                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AuthService`              | `service/domain/auth/auth-service.ts` | 패스워드 설정(1회)·검증(`Bun.password`, argon2id) + 5회 연속 실패 시 30초 잠금, 인메모리 패널 세션(`Map<token, expiresAtMs>`, TTL 12시간), API 키 발급(`msg_` prefix, 원문은 생성 응답에만 포함되고 DB 엔 SHA-256 해시만 저장)·목록·폐기·검증(`verifyApiKey`)                                                                                                                                                                |
| `require-api-key` 미들웨어 | `middleware/require-api-key.ts`       | `route/index.ts` 에서 `api.use('*', ...)` 로 `/api/*` 전체에 적용. `lib/bearer-token.ts` 의 `getBearerToken()` 으로 `Authorization: Bearer` 헤더를 파싱해 `authService.verifyApiKey()` 로 검증하고, 실패 시 `401 UNAUTHORIZED` 봉투로 즉시 응답한다(라우트 핸들러까지 가지 않는다)                                                                                                                                           |
| 패널 라우트                | `route/panel.ts`                      | `GET /panel`(패스워드 미설정/미로그인/로그인 상태에 따라 설정·로그인·키 관리 화면 분기 렌더링), `POST /panel/setup·/login·/logout·/keys·/keys/:id/revoke`. 세션은 `panel_session` httpOnly 쿠키로 관리하며, 서버가 직접 렌더한 HTML 이라 사용자 입력(키 이름 등)은 `escapeHtml()` 로 이스케이프한다                                                                                                                          |
| REST 인증 라우트           | `route/auth.ts`                       | `GET /api/auth/status`(공개, `passwordSet`), `POST /api/auth/setup`(공개, 최초 1회 패스워드 설정 + 키 발급, 재호출 `409 AUTH_ALREADY_SETUP`), `POST /api/auth/login`(공개, 패스워드 검증 + 키 발급, 실패 `401`·잠금 `429`), `POST /api/auth/revoke`(제시한 키 자기 폐기). `createRouter` 밖이라 `require-api-key` 미들웨어 적용을 받지 않으며, 웹 대시보드의 `/api/session` 이 이 REST 를 호출해 httpOnly 쿠키 키를 발급한다 |
| REST 키 관리 라우트        | `route/key.ts`                        | `GET /api/keys`(키 목록, 해시·원문 제외), `POST /api/keys`(키 생성, 원문 1회 반환), `POST /api/keys/:id/revoke`(폐기). `/api/*` Bearer 게이트 보호                                                                                                                                                                                                                                                                           |
| DTO                        | `dto/panel.ts`·`dto/auth.ts`          | `panelSetupSchema`(password 최소 8자 + confirm 일치 `refine`), `panelLoginSchema`, `apiKeyCreateSchema`(name 1~100자), `authSetupSchema`·`authLoginSchema`(REST setup·login 바디, keyName 기본 `web`)                                                                                                                                                                                                                        |

`/mcp` 는 별도 인증 로직 없이 같은 `authService.verifyApiKey()` 를 직접 호출해 API 와 동일한 키로 보호된다(§7). `/panel`·`/openapi.json`·`/api/auth/status`·`/api/auth/setup`·`/api/auth/login` 은 API 키 검증 대상이 아니다(공개).

## 7. MCP 계층

`route/mcp.ts` 의 `createMcpRoute()` 가 `/mcp` 하나의 경로에 `route.all('/', ...)` 로 붙는다.

- 요청마다 `Authorization: Bearer` 를 검증한 뒤, **요청마다 새 `McpServer` + `StreamableHTTPTransport`(`@hono/mcp`)를 생성**해 `connect()` 하고 `transport.handleRequest(c)` 로 위임한다 — 서버 프로세스에 MCP 세션을 유지하지 않는 stateless 처리다.
- 도구는 `server.registerTool(name, { description, inputSchema }, handler)` 로 6종 등록한다: `list_chats`·`get_chat_messages`·`search_messages`·`get_sync_status`·`run_sync`·`get_attachment`. `inputSchema` 는 `dto/common.ts`(`paginationQuerySchema`)·`dto/message.ts`(`messageListQuerySchema`)를 그대로 재사용하거나 필요한 Zod 객체를 직접 선언한다.
- 정상 결과는 `text`(`JSON.stringify`) 콘텐츠로 반환한다. `get_attachment` 만 예외로, 이미지 MIME 은 `image` 콘텐츠(base64 `data`)로, 그 외 MIME 은 `resource` 콘텐츠(base64 `blob`)로 반환한다. 존재하지 않는 리소스·읽기 실패는 예외를 던지지 않고 `{ isError: true, content: [{ type: 'text', ... }] }`(`errorResult()`)로 반환한다.
- API(`route/*.ts`)와 MCP 도구가 같은 Service(`ChatService`·`MessageService`·`AttachmentService`·`SyncService`)를 호출하므로, 조회 결과는 REST API 응답과 MCP 도구 반환값 사이에 차이가 없다.
- 상세 도구 스펙·연동 방법은 [docs/mcp.md](./mcp.md) 참고.

## 8. 동기화 커서·재시도 설계

`sync-service.ts` 의 `runOnce()` 는 `serviceDb.sync.getCursor()` 로 마지막 커서(message ROWID)를 읽고, `chatDbReader.readBatch(cursor, batchSize)` 로 그 이후 행만 가져와 `saveBatch()` 로 적재한 뒤 커서를 배치의 마지막 `rowId` 로 갱신한다. 배치가 `batchSize` 미만이면(더 읽을 게 없으면) 루프를 끝낸다. `index.ts` 는 이 `runOnce()` 를 `SYNC_INTERVAL_MS` 주기 `setInterval` 로 반복 호출하며, `isSyncRunning` 플래그로 이전 틱이 끝나기 전 중복 실행을 막는다.

### 8.1 최근 윈도 재스캔 — 기존 행 갱신 감지

커서 증분은 신규 행만 잡으므로, 기존 행의 in-place UPDATE(메시지 편집·읽음 상태 변화)는 별도 경로가 필요하다. `runOnce()` 는 신규분 루프가 끝난 뒤 `readBatch(max(0, cursor - RESCAN_WINDOW_ROWS), RESCAN_WINDOW_ROWS)` 로 **최근 500행 윈도를 매 틱 다시 읽어** `saveBatch()` 로 재적재한다.

- 커서는 전진시키지 않는다 — `saveBatch(batch, cursor)` 에 현재 커서 값을 그대로 전달해 동일 값을 재기록한다.
- 충돌 처리는 기존 `onConflictDoUpdate(sourceRowId)` 전 컬럼 갱신을 그대로 재사용하므로 3 provider 공통이며 재스캔 전용 로직이 없다.
- iMessage 편집은 발신 후 15분까지만 가능하므로 최근 윈도로 충분하다. 윈도(500행) 밖의 늦은 읽음 처리·편집은 잡지 못하는 것이 알려진 한계다.
- 읽음 상태(`is_read`·`date_read`)와 tapback 구조(`associated_message_guid`·`associated_message_type`)는 messages 테이블 컬럼(`isRead`·`dateReadMs`·`associatedMessageGuid`·`associatedMessageType`)으로 저장된다. tapback 자체는 신규 행이라 커서 증분이 적재하고, 재스캔은 편집·읽음 갱신을 맡는다. `date_read`(0=미읽음)는 `m.date` 와 같은 ns/s 판별 SQL 로 ms 변환된다.

합의 근거: [acknowledge/2026-08-25-row-update-logging.md](./acknowledge/2026-08-25-row-update-logging.md)

이 설계는 아래 두 제약에서 나왔다(합의 근거는 [docs/acknowledge/2026-08-25-project-stack.md](./acknowledge/2026-08-25-project-stack.md) 참고).

- **WAL 모드 chat.db 를 VirtioFS 로 읽는 것은 SQLite 가 보장하지 않는다** — Docker 의 macOS 파일 공유(VirtioFS)는 WAL 파일(`-wal`)의 mmap·잠금 시맨틱을 완전히 보장하지 않아, 특정 틱에서 읽기가 실패하거나 최신 커밋 이전 상태를 볼 수 있다. `chatDbReader.readBatch()` 는 실패 시 `SYNC_SOURCE_UNAVAILABLE` 을 throw 하고, `index.ts` 의 `runSyncTick()` 은 이를 잡아 `syncService.recordError()` 로 `lastError` 만 기록한 뒤 다음 틱을 그대로 진행한다.
- **파일 변경 이벤트(inotify)가 VM 경계를 넘지 않는다** — 호스트(macOS)의 파일 변경을 컨테이너(Linux)가 이벤트로 받을 수 없어, push 기반 동기화 대신 폴링(`SYNC_INTERVAL_MS`) 기반으로 설계했다.

커서가 "처리 완료 지점"만 전진시키고 실패 시 전진시키지 않으므로, 읽기 실패는 유실이 아니라 다음 틱까지의 지연으로만 나타난다. 실패 사유는 `/api/sync/status` 의 `lastError` 로 노출된다.

## 9. typedstream 추출의 한계

신규 macOS 버전은 메시지 본문을 `message.text` 대신 `message.attributedBody`(NSAttributedString 을 담은 typedstream 바이너리)에만 저장하는 경우가 많다. 전용 typedstream 파서(Apple 비공개 포맷) 없이, `lib/typedstream.ts` 의 `extractTypedstreamText()` 는 버퍼에서 `NSString` 마커를 찾고 그 직후 길이-프리픽스 문자열을 best-effort 로 디코딩하는 방식만 쓴다.

- 마커·길이 태그(`0x81`/`0x82`)를 못 찾거나 UTF-8 디코딩이 실패하면 `null` 을 반환한다 — 예외를 던지지 않고 조용히 실패한다.
- 첨부파일 placeholder 문자(`￼`)는 제거하지만, 서식(굵게·링크 등) 메타데이터나 다중 run 으로 나뉜 문자열, tapback·리액션 메시지의 구조화된 내용은 복원하지 않는다.
- 추출 실패 시 `sync-service.ts` 의 `normalizeBatch()` 는 해당 메시지의 `text` 를 `null` 로 저장한다. 클라이언트는 `text: null` 을 "본문 없음"이 아니라 "추출 실패 가능성 있음"으로 해석해야 한다.
- 실 chat.db 기준 추출률 검증은 아직 수행되지 않았다 — [docs/quality-assurance/provider-verification.md](./quality-assurance/provider-verification.md) 의 attributedBody 추출률 항목 참고.

## 10. 로깅 계층

운영 이벤트를 컨테이너 DB 의 `logs` 테이블에 적재하고, `/api/logs` 와 웹 대시보드 "로그" 메뉴로 조회한다. 합의 근거: [acknowledge/2026-08-25-row-update-logging.md](./acknowledge/2026-08-25-row-update-logging.md)

- **LogService**(`service/domain/log/log-service.ts`) — `record({ level, event, message, details? })` 는 `details` 를 JSON 문자열로 직렬화해 삽입하고, 기록 직후 보존 상한(`LOG_RETENTION_MAX_ROWS` 1만 건) 초과분을 `pruneLogs()` 로 삭제한다. **로깅 실패는 본 기능을 깨지 않는다** — `record()` 내부에서 예외를 잡아 `console.error('[log]', ...)` 로만 남긴다. `list()` 는 페이지네이션 + `level` 필터 조회.
- **기록 지점** — sync: `SyncService.runOnce()` 가 `synced > 0` 일 때 `sync.batch` 를 기록하고(워커·수동 실행 공통), `index.ts` 의 워커가 실패 천이 시 `sync.error`(연속 실패 중 재기록 없음)·복구 시 `sync.recovered` 를 기록한다. auth: `AuthService` 내부에서 `auth.setup`·`auth.login.success/failure/locked`·`auth.key.created/revoked` 를 기록한다(라우트·패널 등 호출 경로와 무관하게 한 곳에서 잡힌다). api: `route/index.ts` 의 관측 미들웨어가 응답 상태 500 을 보고 `api.unhandled` 를 기록한다.
- **조회** — `createLogRoute`(`route/log.ts`) 가 `/api/logs` 로 노출하며 `/api/*` Bearer 게이트의 보호를 받는다. 웹은 `entities/log` + `widgets/logs` + `/logs` 페이지(SSR prefetch)로 표시한다.
