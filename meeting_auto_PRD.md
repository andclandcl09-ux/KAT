# PRD — 회의록 자동화 (Meeting Notes)

## Context (왜 만드나)
한대협 각 팀은 주말(토·일)에 회의를 하고, 에이닷 앱으로 녹음·전사·화자분리까지 한다. 그 전사를 사람이 읽고 회의록으로 정리하는 데 시간이 많이 든다. 이 기능은 **전사를 붙여넣으면 AI가 회의록 초안(제목+요약)을 자동 작성**해 주고, 담당자가 다듬어 **팀별로 누적 관리**하게 한다.

- 대상/규모: 1차 ~15명 → 운영진 ~100명. 월 약 600시간 전사(~1,500만 토큰), **토·일 집중**.
- 제약: **비용 0원 목표**, 요약 시간 최소화(+로딩 스켈레톤), 기수·팀별 관리, DB 용량 최소화.
- 환경: Next.js(App Router) + Supabase + **Vercel 무료(함수 10초 제한)**. 기존 커뮤니티/게시판·memberships·RLS 패턴 재사용.

상세 설계 근거: `docs/superpowers/specs/2026-06-22-meeting-notes-design.md`

---

## 1. 목표 / 성공기준
- 회의록 작성 시간 대폭 단축.
- 회의 기록이 **기수·팀 단위로 구조화 누적**(요약 메인 + 전사 txt 보존).
- 주말 동시 사용에도 **안 끊김**, 비용 거의 0원(v1 Groq 단일 무료).
- **★차별화: 팀별 맞춤 지침(한대협 용어사전·규칙)** 으로 팀마다 자기 맥락에 맞는 요약 품질.

## 2. 사용자 흐름
```
① 에이닷: 녹음→전사→화자분리 (앱 밖)
② 앱 "회의록" 메뉴 → 새 회의록 → 회의날짜 + 전사 붙여넣기 → 저장
③ (백그라운드) AI 요약: 지침 MD 반영해 제목+요약 생성 — 화면은 "요약 중" 스켈레톤
④ 담당자: 초안 수정 → 저장
⑤ 팀별 게시판에 적재(이후 수정 가능)
⑥ 팀원: 요약+전사 열람 / 링크 복사 공유
```

## 3. 확정 결정사항
| 항목 | 값 |
|---|---|
| 요약 LLM | **v1: Groq `llama-3.1-8b-instant` 단일** + 청킹(map-reduce). (Gemini/DeepSeek 폴백은 후속) |
| 한도 대응(v1) | 429 시 재시도/백오프 → 안 되면 큐에 남겨 다음 cron 재시도(실패 아님) + 작은 모델·큐 분산 |
| 처리 | **비동기 큐** (제출 즉시 저장 → 백그라운드 요약 → 자동 갱신) |
| 워커 | **Supabase Edge Function + pg_cron(1분)** — Vercel 10초·주말 스파이크 회피 |
| 저장 우선순위 | **요약(summary)이 메인 데이터.** 전사 raw는 `.txt`로 Storage 별도 보관·불러오기 |
| 지침 MD | **기본 지침 제공 + 팀별 커스텀**(★차별화). 한대협 용어사전·규칙 포함 |
| 열람 | 같은 팀만 |
| 카카오 공유 | v1=링크 복사 / 카톡 SDK는 후속 |
| 전사 보관 | Supabase Storage 텍스트 파일(`transcripts` 버킷), DB엔 경로만 |
| 작성·수정·저장 | 같은 팀 팀원 누구나 |
| 삭제 | rank '팀장' 이상 또는 system_role ≤ 3 |
| 범위 | 현재 기수(cohort) 본인 팀 (memberships) |

## 4. 데이터 모델 (신규 마이그레이션)
- `meeting_notes`: id, cohort_id, team_id, author_id, author_name, title, summary, transcript_path, meeting_date, `status`(summarizing|draft|saved|failed), error, created_at, updated_at
- `meeting_guideline`: id, **team_id(nullable: null = 기본 지침)**, content(MD), updated_at, updated_by. → 기본 1행 + 팀별 0~1행. 요약 시 **팀 지침 우선, 없으면 기본 지침** 사용. (용어사전·규칙 포함)
- 전사 본문(raw): DB 아님 → Storage 비공개 버킷 `transcripts/{team_id}/{uuid}.txt`. **요약이 메인이고 전사는 별도 txt로 보관 → 상세에서 불러와 열람.**
- 전 테이블 RLS + 인덱스(team_id, created_at). enum `meeting_note_status_t`.
- 패턴: `supabase/migrations/0035_community.sql` 의 테이블/RLS 스타일, RLS 헬퍼 `current_user_role()` 재사용.

## 5. 비동기 요약 파이프라인
- **제출(서버액션)**: `meeting_notes` insert(status=summarizing) → 전사 Storage 업로드. 즉시 응답.
- **워커(Edge Function `summarize-meeting`)**: pg_cron(1분)이 트리거(pg_net로 함수 호출). status=summarizing N건 처리 → Storage에서 전사 읽기 → 청킹 → **Groq 요약 + (팀/기본) 지침 MD 주입** → title/summary 저장, status=draft. 429/일시오류 시 **재시도/백오프 → 안 되면 status는 summarizing 유지(다음 cron 재시도)**, 영구 오류만 status=failed+error. 1회 실행당 처리량 제한(분당 한도 분산).
- **키 보관**: **`GROQ_API_KEY` 단일**을 Edge Function 시크릿에 저장(클라이언트 비노출). 폴백용 추가 키는 후속.
- **UI**: status=summarizing 동안 스켈레톤 + 폴링/새로고침 → draft 되면 초안 표시.

## 6. 권한 (RLS)
- 범위 키: 사용자의 현재 기수 `memberships.team_id`.
- 조회/작성/수정: 같은 team_id 멤버. 삭제: rank '팀장'↑ 또는 system_role ≤ 3.
- 지침 수정: **팀별 지침 = 본인 팀 팀장↑**, **기본 지침 = system_role ≤ 2**.
- Storage `transcripts`: 같은 팀 멤버만 read/insert.
- 기존 `getMyMentoringContext`(membershipId/cohortId/teamId/systemRole) 재사용해 팀 컨텍스트 취득.

## 7. UI (기존 디자인 시스템 violet, 모바일 우선)
- **목록** `app/(app)/meetings/page.tsx`: 우리 팀 회의록 카드(날짜·제목·요약 2줄·상태 배지·작성자), 요약중 스켈레톤, 새 회의록 버튼(FAB).
- **새 회의록** `meetings/new` (또는 팝업): 회의날짜·제목(선택)·전사 붙여넣기 → 저장.
- **상세/편집** `meetings/[id]`: 제목·요약(수정), 전사 펼쳐보기(Storage txt 불러오기, 화자분리), 저장 / 링크 복사 / 삭제(팀장↑).
- **지침 편집** `meetings/guideline`: 팀별 지침 편집(팀장↑). 비어있으면 기본 지침 상속 표시. (기본 지침은 관리자만)
- 목업: `docs/superpowers/mockups/meeting-notes-mockup.html` 기준.
- 서비스/액션 패턴: `core/services/community/*`, `app/(app)/community/actions.ts` 그대로 차용(서버액션+폼, 작성자 = `getCommunityAuthor` 유사 헬퍼).

## 8. 파일 구조 (생성/수정 대표 경로)
- 마이그레이션: `supabase/migrations/00NN_meeting_notes.sql` (+ Storage/pg_cron)
- Edge Function: `supabase/functions/summarize-meeting/index.ts`
- 스키마: `core/schemas/meeting.ts`
- 서비스: `core/services/meeting/notes.ts`, `guideline.ts`
- 라우트: `app/(app)/meetings/` (layout, page, new, [id], actions.ts)
- 공용: `lib/meeting/*`(전사 업로드·요약 호출 헬퍼), 청킹 로직은 Edge Function 내부
- 네비: `components/nav/Sidebar.tsx`, `BottomNav.tsx` 에 "회의록" 항목 추가

## 9. 비용·용량
- 작은 모델 + 청킹 + 큐 분산(+후속 폴백) → 목표 0원, 최악 월 수천 원.
- 전사 Storage 텍스트(1GB 무료, 텍스트라 수천 건). DB는 요약만 → 가벼움. 추후 Turso 등 이전 여지.

## 10. 단계적 구현 (제안 순서)
1. 마이그레이션(테이블·RLS·Storage·enum) + 개발/운영 적용, advisor 점검
2. 서비스/스키마 + 제출 흐름(전사 Storage 업로드, status=summarizing)
3. 목록·상세·편집 UI(스켈레톤·폴링) + 권한
4. Edge Function `summarize-meeting`(청킹·Groq 단일·재시도) + pg_cron 연결 + `GROQ_API_KEY` 시크릿
5. 네비 추가 + 지침 편집 화면(기본 지침 시드 + 팀별 커스텀)
6. (후속) 카카오 공유, LLM 폴백(Gemini/DeepSeek)

## 11. 준비물 (외부 의존)
- **Groq 무료 API 키**: console.groq.com 가입 → API Key 발급 → Supabase Edge Function 시크릿 `GROQ_API_KEY` 등록. (Step 4 전까지 필요, 대표님 직접 발급)

## Verification (테스트 방법)
- **DB**: 마이그레이션 적용 후 `get_advisors(security)`로 RLS 누락 0 확인. 팀A 사용자가 팀B 회의록 조회 불가 / 본인 팀 작성·수정 가능 / 팀원은 삭제 불가·팀장은 삭제 가능.
- **요약 파이프라인**: 전사 샘플 제출 → status=summarizing 확인 → cron 1분 후 Edge Function 로그에서 Groq 호출·요약 저장·status=draft 전환 확인.
- **UI**: 로컬 `npm run dev` + 팀장/팀원 계정으로 목록·작성·요약중 스켈레톤·초안 수정·저장·링크복사·삭제권한 확인. `npm run typecheck && npm run build` 통과.
- **부하(주말 모사)**: 여러 건 동시 제출 → 큐가 순차 처리되고 실패 없이 모두 draft로 가는지(재시도 동작).

## 범위 밖 (v1 비포함)
- **다중 LLM 폴백(Gemini Flash / DeepSeek)** — v1은 Groq 단일, 한도 대응은 재시도+큐. 폴백은 후속.
- 카카오톡 공유 버튼(SDK) — v1은 링크 복사.
- 전사 외부 DB 이전(Turso 등) — 1차 Storage로 충분.
- 앱 내 녹음/전사/화자분리(에이닷 담당), 검색.
