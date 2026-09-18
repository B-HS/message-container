# PROCESS

기준 문서: `~/.claude/convention/*.md` (특히 backend.md · common.md · git.md), `docs/acknowledge/2026-08-25-project-stack.md`

## 작업: 문서-코드 정합성 스윕 (2026-09-18)

- [x] a. 코드 재확인 — `route/auth.ts`·`key.ts`, `dto/auth.ts`·`attachment.ts`, `log-service.ts`(LogServiceDb), `index.ts`(createAuthRoute mount), `compose/index.ts`(ServiceDb 6종), `error-code.ts`(11 코드)
- [x] b. architecture.md — §1 Service 위치 `{message,auth,log}` + `LogServiceDb` 인터페이스, §3 디렉토리 맵(index.ts `createAuthRoute`·route/ `auth.ts`·`key.ts`·dto/ `attachment.ts`·`auth.ts`), §4 ServiceDb 4→6종, §5 에러코드 +`AUTH_*` 3종, §6 REST 인증·키 관리 라우트 2행 + 공개 경로
- [x] c. api.md — §2 `/api/keys` 엔드포인트 3종, §5 에러코드 +`AUTH_*` 3종
- [x] d. 검증 — `format:check` 통과 (문서만 수정, 코드 변경 없음)

## 작업: 행 갱신 감지 + 로깅 시스템 (2026-08-25)

기준: docs/acknowledge/2026-08-25-row-update-logging.md

- [x] a. 스키마 확장 — messages 에 isRead·dateReadMs·associatedMessageGuid·associatedMessageType (3 dialect + 마이그레이션 0002 생성)
- [x] b. chat-db-reader — SELECT 에 is_read·date_read(ns/s 판별, 0=미읽음→null)·associated_message_guid·associated_message_type 추가
- [x] c. sync-service — SyncMessageRow·normalizeBatch 확장(type 0→null 정규화) + runOnce 재스캔 스텝(RESCAN_WINDOW_ROWS 500/매 틱, 커서 무전진)
- [x] d. provider 3종 — saveBatch upsert set 확장, 메시지 조회 selection 에 새 필드 노출
- [x] e-1. 조회 API — 메시지 응답에 isRead·readAt(ISO)·associatedMessageGuid·associatedMessageType 포함 (MCP 는 동일 Service 라 자동 반영)
- [x] f. 재현 검증 — e2e "기존 행 text 수정·읽음 처리 재동기화"·"tapback 행 associated 정보 동기화" + 재스캔 단위 테스트 5건 (서버 152 pass)
- [x] g. 로깅 BE — logs 테이블(3 dialect)·logService(기록·조회·보존 상한 1만건 정리)·/api/logs(level 필터)·배선(sync 에러 천이/복구/synced>0·auth 이벤트는 AuthService 내부·500 관측 미들웨어)
- [x] e-2. FE 말풍선 tapback 배지(상쇄 집계·guid prefix 파싱) + 마지막 발신 메시지 "읽음" 마커
- [x] h. 로깅 FE — 사이드바 "로그" 메뉴 + /logs 페이지(SSR prefetch·level 필터·DataTable·스켈레톤)
- [x] i. compose — db(MySQL) 3306 호스트 포트 매핑 제거 + (사용자 교정) FE 쿠키명 mc_api_key → msg_api_key
- [x] j. 검증 — typecheck·format·test(서버 152·웹 6)·web build + sqlite 로컬(34110)·mysql(34306)·postgres(34432) 실 DB 로 "기존 행 text 수정 재동기화·읽음·tapback·/api/logs" 실기동 확인
- [x] k. README 스크린샷 재촬영(데모 34150/34151, 로그 메뉴·tapback·읽음 포함) + docs 갱신(architecture §8.1·§10, api.md, testing.md, README, QA, history) + 커밋 5건
- [x] l. push — dev(`af13e0f`)·prod(ff 동일 커밋)·chore/containers(merge `3eb582a`, compose.containers.yaml 은 web 32000/127.0.0.1 만 노출이라 무수정) — 실행 중 스택 재기동은 사용자 결정 대기(HANDOFF §6)

## 작업: 단일 origin 프록시 모델 전환 (2026-08-25)

- [x] 웹(32000)을 유일한 노출면으로 — BE 포트 매핑 제거, /api/be 프록시에 Bearer 패스스루+공개 allowlist(auth/status), /mcp 스트리밍 프록시, /openapi.json 패스스루
- [x] 설정 화면 주소를 window.location.origin 으로 단순화(MESSAGE_API_PUBLIC_* 폐기), 서버에 옵트인 CORS(CORS_ALLOWED_ORIGINS) 추가
- [x] smoke-test·api.md·mcp.md·setup·architecture·containers-integration·acknowledge(ADR) 갱신 — 기존 :33000/mcp 등록은 :32000/mcp 로 재등록 필요

## 작업: containers 통합 + 정합 스윕 (2026-08-25)

- [x] chore/containers 브랜치 신설 — compose.containers.yaml(edge 네트워크 합류·하드닝·bun 헬스체크·message-* 서비스명) + docs/containers-integration.md
- [x] 서버 이미지 /data 를 bun 소유로 선생성 (named volume + non-root 조합에서 sqlite 쓰기 실패 근본 수정)
- [x] 문서 정합 스윕 — api.md ChatSummary 병합 반영, GET /api/chats/:id 절 추가, setup.md 브랜치 안내, acknowledge 기록

## 작업: README·워드마크 마감 (2026-08-25)

- [x] 사이드바 워드마크 "Message Container" 로 변경, 데모 데이터 인스턴스(별도 포트)로 스크린샷 촬영(assets/screenshot-chat.png, 실데이터 미노출), README 를 사진·소개·사용법 중심으로 재작성

## 작업: 대화 병합 — 대표 1행 (2026-08-25)

- [x] identifier 기준 chat 행 병합(대표 선택·건수 합산·서비스 union·참여자 dedup) — chat-service 도메인 로직으로 구현
- [x] 상세·MCP 메시지 조회를 병합 그룹(chatIds IN) 기준으로 변경, 헤더에 서비스 배지
- [x] 테스트 재작성(병합 단위) + 병합 시나리오 실기동 검증

## 작업: 대화 UI 고도화 + 설정 FE 완결 (2026-08-25)

- [x] 대화 상세를 AI Elements 말풍선 대화 뷰로 교체 (stick-to-bottom·발신자 라벨·첨부 인라인, 경량화)
- [x] BE 키 관리 JSON API(/api/keys 목록·생성·폐기) + e2e, 설정 화면에서 FE 직접 관리
- [x] 연결·MCP 주소를 브라우저 origin + 공개 포트(MESSAGE_API_PUBLIC_PORT) 기반으로 표시

## 작업: 대화 로직 수정 + 저장소 정리 (2026-08-25)

- [x] 대화 목록을 최근 메시지 기준 정렬로 수정 + 미리보기·시각·건수 추가 (drizzle 상관 서브쿼리 비정규화 함정 해결, 3 provider 실 DB 검증)
- [x] 잘못 커밋된 apps/web/.next 제거 및 gitignore 보강 — 소스는 전부 TypeScript(strict) 126파일 확인
- [x] FE 대화 목록 컬럼 개편(마지막 메시지·시각·건수), DataTable 고정폭 truncate 지원

## 작업: 기본 포트 변경 (2026-08-25)

- [x] 서버 33000·웹 32000 으로 기본 포트 전면 변경 — env 기본값·Dockerfile·compose·스크립트·FE 폴백 URL·문서 일괄 갱신, docker 실 기동으로 양 포트 확인

## 작업: 반응형·보안 마감 (2026-08-25)

- [x] a. 반응형 — <768px: 레일 숨김 + 모바일 헤더(h-12·트리거) + 288px 오버레이 드로어(50% 스크림·Escape/스크림 닫기), 콘텐츠 패딩 전환
- [x] b. BE 보안 — secure headers 미들웨어, POST /api/auth/revoke(제시된 키 자기 폐기), e2e 추가
- [x] c. FE 보안 — next.config 보안 헤더 + poweredByHeader off, /api/session·프록시 POST Origin 검증, 로그아웃 시 BE 키 폐기 후 쿠키 삭제
- [x] d. 컨테이너 — 양 이미지 non-root(USER bun) 전환 및 볼륨 쓰기 검증
- [x] e. 마감 — (shell)/error.tsx(401→/setup 리다이렉트 포함), app/icon.svg
- [x] f. 검증 — typecheck·test(server 133·web 6)·build·docker 스모크(보안 헤더·Origin 403·revoke 401·non-root·모바일 트리거)
- [x] g. 문서 — api.md·QA(security-responsive)·history·PROCESS 갱신
- [x] h. 커밋 + push (dev, prod fast-forward)

## 작업: 모노레포 전환 + FE 신설 (2026-08-25)

기준: docs/acknowledge/2026-08-25-monorepo-fe.md, 사용자 제공 DESIGN.md(flunti-otel Surface A)

- [x] a. 모노레포 전환 — BE 를 apps/server 로 git mv, 루트 workspaces 설정, Docker/compose/스크립트 경로 갱신, BE 검증(typecheck·test·docker) 그린 유지
- [x] a-2. (후속 지시) 공개 JSON auth API(/api/auth/status·setup·login) + smoke-test 패스워드 제거(docker 만 의존) — 초기설정은 전부 웹에서 BE 로 기록
- [x] b. 공식 문서 확인 — Next 16(reactCompiler·standalone), Tailwind v4 + Next, shadcn CLI(aliases), MCP SDK zod4, bun install --filter
- [x] c. FE 스캐폴드 — apps/web: Next + Tailwind v4 + shadcn(new-york, shared/ui) + TanStack Query + FSD 구조 + DESIGN.md §16-1 토큰 CSS
- [x] d. 프록시·데이터 계층 — /api/be/[...path] 프록시(쿠키 키 서버 주입, 바이너리 지원), /api/session(로그인·로그아웃), entities(chat·message·attachment·sync) queryOptions + QUERY_KEY, 환경중립 apiFetch + Zod 봉투 검증
- [x] e. 쉘 — 좌측 레일 256px(풀블리드 nav 4항목·테마 토글·로그아웃), 1px 심 페이지 루트, 헤더 없음 (접힘/모바일 드로어는 후속)
- [x] f. 화면 — setup(초기설정/로그인) + 대화 목록 / 대화 상세(첨부 이미지) / 검색 / 동기화 / 설정 — 전부 prefetch+HydrationBoundary+useSuspenseQuery(SSR 첫 HTML 에 데이터 포함 확인), 스켈레톤 온리
- [x] g. FE Docker — standalone 빌드 + compose web 서비스, 컨테이너 간(web→api) 플로우 검증
- [x] h. 검증 — server 133 테스트·web typecheck/build/단위 테스트 그린, 로컬·docker 실연동 스모크(설정→쿠키→SSR→프록시→리다이렉트)
- [x] i. 문서 — acknowledge/README/setup/api/history 갱신
- [x] j. 커밋 (dev) + GitHub(B-HS/message-container) dev·prod push

## 작업: 기동·검증 스크립트 (2026-08-25)

- [x] scripts/smoke-test.sh 추가 — compose 기동+패널 설정/로그인+키 발급+API·MCP 검증 자동화, 3개 경로(초기 설정·재로그인·오류) 검증 완료, docs/utils/smoke-test.md 기록

## 작업: 인증(앱 패스워드 + API 키) + MCP + 스펙 문서 (2026-08-25)

기준: docs/acknowledge/2026-08-25-auth-mcp.md

- [x] a. 공식 문서 확인 — @modelcontextprotocol/sdk(zod 호환·Streamable HTTP stateless), @hono/mcp
- [x] b. 스키마 — auth_state(KV)·api_keys 테이블 3 dialect + 마이그레이션 재생성
- [x] c. auth 서비스 — 패스워드 설정/검증(argon2id·실패 잠금), 인메모리 패널 세션, API 키 생성(msg_ prefix·SHA-256 해시)/목록/폐기/검증
- [x] d. API 보호 — UNAUTHORIZED 에러 코드, middleware/require-api-key(경로 게이트), /api/* 적용
- [x] e. 웹 패널 — /panel: 초기 패스워드 설정 → 로그인 → API 키 관리(생성 1회 표시·폐기)
- [x] f. MCP — /mcp Streamable HTTP, API 키 인증, 도구: list_chats·get_chat_messages·search_messages·get_sync_status·run_sync·get_attachment(base64)
- [x] g. OpenAPI — 항상 노출 + bearer security scheme 반영
- [x] h. 테스트 — auth 단위, 패널·보호 API·MCP e2e (기존 e2e 의 인증 반영 수정 포함)
- [x] i. 문서 — docs/api.md(스펙), docs/mcp.md(AI 용 가이드), setup·architecture·README 갱신
- [x] j. 검증(typecheck→format→test→실행: 로컬·docker mysql/postgres 패널·키·MCP 실 호출) 및 커밋 (dev)

검증 결과(a~i, 2026-08-25): `bun run typecheck` 통과(에러 0). `bun run format:check` 최초 실패(문서 작업 중 생성된 `docs/acknowledge/2026-08-25-auth-mcp.md` 미포맷) → `bun run format` 후 재검사 통과. `bun test` 전체 23개 파일 127 pass / 0 fail(244 expect) — 신규 단위 3개(auth-service·panel dto·bearer-token) + e2e 2개(panel·mcp) 포함. 소스·테스트 코드는 수정하지 않고 문서만 갱신했다. j(커밋)는 사용자 요청 전이라 미완료로 남긴다.

## 작업: 테스트 확충 + docs 정합화 (2026-08-25, workflow 병렬)

- [x] a. 공용 테스트 헬퍼 — tests/helpers/test-env.ts (getEnv 경로용 env 고정)
- [x] b. lib 단위 테스트 — api-response·error·collection·env(envSchema export)·validation-hook·with-error-handling
- [x] c. dto·service 단위 테스트 — dto/message, chat-service, message-service
- [x] d. e2e — fake chat.db 헬퍼 공용화 + compose·router 전체 배선(app.request) + bun index.ts 서브프로세스 부트 테스트
- [x] e. 전체 검증 — typecheck → format:check → bun test 일괄 통과
- [x] f. docs 정합 점검·고도화 — 기존 문서 사실 검증, architecture·history 추가, PROCESS·QA 갱신
- [x] g. mysql·postgres provider 실 DB 검증 (docker: mysql:8·postgres:18 + api 이미지, fake chat.db) 및 QA 체크 반영
- [x] h. 커밋 (dev)

검증 결과: `bun test` 84 pass / 0 fail (155 expect, 18 파일, tests/e2e 10건 포함) — `tsc --noEmit`·`prettier --check` 도 통과. mysql·postgres 는 docker 실 DB 로 동기화·조회 확인.

## 작업: message-container 초기 구축 (2026-08-25) — 완료

- [x] a. 스택·환경 합의 및 기록 — docs/acknowledge, git init + auto-commit 설정
- [x] b. 프로젝트 스캐폴드 — package.json, tsconfig, prettier.config.js, .gitignore, env.example (`.env.example` 은 권한 설정상 쓰기가 차단되어 `env.example` 로 대체)
- [x] c. 공식 문서 확인 — Drizzle(bun-sqlite·mysql2·bun-sql pg), hono-openapi(validator·describeRoute·openAPIRouteHandler, peer `@hono/standard-validator` 필요)
- [x] d. lib — getEnv, error 3파일, api-response(+errorResponses), with-error-handling, validation-hook, apple-time, typedstream, collection
- [x] e. db — 스키마 3 dialect(schema.sqlite/mysql/pg), createDbClient + runMigrations, drizzle 마이그레이션 생성
- [x] f. chat.db reader — service/shared/chat-db-reader.ts (read-only + Zod 경계 검증 + ns/s date 변환은 SQL 에서 처리, 실패 시 SYNC_SOURCE_UNAVAILABLE)
- [x] g. sync — sync-service(커서 루프·typedstream 추출·saveBatch 원자화) + index.ts interval 워커(중복 실행 가드)
- [x] h. API — /api/chats, /api/chats/:id/messages, /api/messages, /api/attachments/:id/file, /api/sync/status, /api/sync/run
- [x] i. compose — provider 별 ServiceDb 구현(sqlite/mysql/pg) 조립, index.ts 부트스트랩(+비프로덕션 /openapi.json)
- [x] j. Docker — Dockerfile, docker-compose.yml(mysql 기본)·docker-compose.sqlite.yml, docs/setup.md(FDA 절차)
- [x] k. 검증 — typecheck·prettier·bun test 34개 통과, 가짜 chat.db 스모크(로컬 + Docker 컨테이너 실행) 통과

### 검증 기록

- `bun run typecheck` / `bun run format:check` / `bun test` (34 pass) 통과
- 가짜 chat.db 로 로컬 서버·Docker 컨테이너 모두 기동해 sync/조회/검색/404/validation 응답 확인
- MySQL·PostgreSQL provider 는 타입 수준 검증만 완료 — 실 DB 연동 확인은 후속 과제 (docs/quality-assurance 참고)

### 후속 과제

- 기존 행 갱신(읽음 상태·메시지 편집·tapback) 감지 — 최근 윈도 재스캔
- MySQL/PostgreSQL 실 DB 연동 검증 (compose 로 mysql 기동 후 확인)
- 대화 목록의 최근 메시지 기준 정렬(lastMessageAt)
