# 운동/건강 상태 질문형 사이트 MVP 실행 계획

## TL;DR
> **Summary**: Next.js + TypeScript 기반으로 회원 질문 입력→요약 모달→요약 카드 PNG 캡처가 가능한 비영속 MVP를 1회성 폼으로 구현한다.
> **Deliverables**: 루트 페이지 1개, 질문 유효성 검사, 요약 모달, 캡처/복사 버튼, 모바일 반응형, Playwright 스모크 1개
> **Effort**: Short
> **Parallel**: YES - 3 waves
> **Critical Path**: 1 -> 2 -> 3/4 -> 5 -> 6 -> 9 -> 11

## Context
### Original Request
- 사용자 요청: "회원의 운동 및 건상 동상태를 질문하는 형태의 간단한 사이트"
- 추가 결정: Next.js + TypeScript, 비영속, 제출 시 요약 팝업, PNG 캡처 제공, 이름/이메일/연락처 포함

### Interview Summary
- 저장소 `/Users/anna/dev/260308_workoutsolution`는 완전 비어 있음; 기존 패턴/테스트/CI 없음
- MVP에서는 회원 저장소를 두지 않음(로그인/DB 미구현)
- QA는 Playwright 경량(P0) + 수동 점검으로 시작

### Metis Review (gaps addressed)
- 불확실성: 화면/컴포넌트 패턴은 기존 `scholar-ai`에서 검증된 RHF+Zod, Radix Dialog, 타입 기반 컴포넌트 패턴을 재사용
- 불확실성: 요약 캡처 대상은 전체 페이지가 아닌 요약 카드로 제한, PNG 다운로드 방식으로 단일 결정

## Work Objectives
### Core Objective
단일 페이지에서 10개 문항 응답을 받아 즉시 검증 후 요약 모달을 띄우고, 요약 카드만 PNG로 캡처 저장한다.

### Deliverables
- `src/app/page.tsx` 기본 Q&A 페이지
- `src/app/page.module.css`(또는 Tailwind 클래스) 기반 모바일 우선 스타일
- `src/components/member-health-form.tsx` 폼 컴포넌트
- `src/components/summary-modal.tsx` 요약 모달 컴포넌트
- `src/lib/screenshot.ts` html2canvas 캡처 유틸
- Playwright P0 테스트 1개 + README 실행 절차

### Definition of Done (verifiable conditions)
- [ ] `npm run build` 통과
- [ ] 데스크톱/모바일에서 폼 제출이 정상 동작
- [ ] 필수값 누락 시 인라인 에러 노출
- [ ] 제출 즉시 요약 모달이 열림
- [ ] 요약 카드 영역 PNG 다운로드 버튼 동작
- [ ] 복사 버튼으로 요약 텍스트 클립보드 복사

### Must Have
- 한국어 라벨/에러 메시지
- 최소 1개 Playwright 스모크
- 모바일 우선 레이아웃
- 비영속(메모리 상태 유지만)

### Must NOT Have
- 회원 인증, 관리자 페이지, DB/세션 저장, 알림, 결제, 의료진단 로직

## Verification Strategy
> ZERO HUMAN INTERVENTION — 실행은 에이전트 수행.
- Test decision: tests-after, 최소 Playwright 스모크
- QA policy: 모든 작업에 최소 1개 이상 수락/실패 시나리오 부착
- Evidence: `.sisyphus/evidence/task-{N}-{slug}.md`

## Execution Strategy
### Parallel Execution Waves
> 목표: 3 wave, 핵심 의존성 보존.

- Wave 1 (Foundation): 프로젝트 초기화, 의존성, 기본 레이아웃
- Wave 2 (Feature): Q&A 폼, 질문 데이터/유효성, 상태, 요약 모달
- Wave 3 (Capture + QA): 캡처 유틸, Playwright, 문서화

### Dependency Matrix
- Task 1,2 -> Tasks 4,5
- Task 5 -> Tasks 6,7
- Task 6,7,8 -> Task 9
- Task 9 -> Task 10,11

### Agent Dispatch Summary
- Wave 1: 2 tasks / quick
- Wave 2: 4 tasks / 2 quick + 2 unspecified-high
- Wave 3: 6 tasks / 4 quick + 2 unspecified-high

## TODOs
> 구현+테스트는 하나의 태스크로 묶는다.

- [ ] 1. 프로젝트 발판 생성 및 스크립트 정합

  **What to do**: `package.json` 생성, Next.js TypeScript 프로젝트 골격, 기본 lint/build 스크립트, 초기 `.gitignore` 구성.

  **Must NOT do**: 백엔드 라우트나 DB 패키지를 같이 추가하지 않는다.

  **Recommended Agent Profile**:
  - Category: `unspecified-low` — 초기화가 명확하고 단순
  - Skills: `[]`
  - Omitted: `git-master` — 코드 실행 없이 계획 단계

  **Parallelization**: Can Parallel: NO | Wave 1 | Blocks: 4 | Blocked By: none

  **References**:
  - `/Users/anna/dev/scholar-ai/package.json:1` — Next.js 스크립트/의존성 패턴
  - `/Users/anna/dev/260308_workoutsolution/.sisyphus/drafts/workout-health-qa-site.md:11` — 현재 의사결정(Next.js 고정)

  **Acceptance Criteria**:
  - [ ] `npm run build` 실행 시 Next.js 앱 루트가 생성되어 있고 기본 타입체크 통과

  **QA Scenarios**
  ```
  Scenario: 프로젝트 스캐폴딩
    Tool: Bash
    Steps:
      - npm run dev 실행으로 로컬 서버가 기동되는지 확인
      - curl -I http://localhost:3000 | grep -q "200 OK"
    Expected: 200 응답 수신
    Evidence: .sisyphus/evidence/task-1-bootstrap.md

  Scenario: 실패
    Tool: Bash
    Steps:
      - npm run build 실행 후 의존성 누락 발생시 즉시 보고
    Expected: 빌드 실패 시 라이브러리 추가 항목 식별
    Evidence: .sisyphus/evidence/task-1-bootstrap-error.md
  ```

- [ ] 2. 스타일 토대: CSS 변수·타입 및 모바일 우선 기본 UI 기본값

  **What to do**: 전역 배경/텍스트/포인트 컬러, 버튼/카드/라벨 기본 규칙 정의. 반응형 최소 브레이크포인트 설정.

  **Must NOT do**: 무난한 기본 흰색 배경만 고정하지 않는다.

  **Recommended Agent Profile**:
  - Category: `frontend-ui-ux` — 색/타이포/모바일 비주얼 균형 설계
  - Skills: `[]`
  - Omitted: `playwright` — 정적 스타일 단계에서 불필요

  **Parallelization**: Can Parallel: NO | Wave 1 | Blocks: 5 | Blocked By: 1

  **References**:
  - `src/app/globals.css:1` (생성 예정) — 글로벌 토큰 적용 기준
  - `https://nextjs.org/docs/app/building-your-application/styling` (권장 패턴)

  **Acceptance Criteria**:
  - [ ] 루트 페이지 렌더 시 배경 그라데이션 + 기본 카드 그림자/테두리가 시각적으로 확인됨

  **QA Scenarios**
  ```
  Scenario: 반응형 레이아웃
    Tool: Playwright
    Steps:
      - 화면 폭 390, 1024에서 메인 카드가 깨지지 않고 가시성 확인
    Expected: 주요 입력 필드가 화면 너비 초과 없이 표시
    Evidence: .sisyphus/evidence/task-2-style-viewport.md

  Scenario: 색상 토큰 존재
    Tool: Bash
    Steps:
      - globals.css 내 --color-primary 변수 선언 존재 확인
    Expected: 필수 변수 4개 이상 존재
    Evidence: .sisyphus/evidence/task-2-style-vars.md
  ```

- [ ] 3. 핵심 의존성 설치 및 타입 유틸 기초

  **What to do**: `react-hook-form`, `zod`, `@hookform/resolvers`, `@radix-ui/react-dialog`, `html2canvas` 추가. 타입 정의/스크립트 설정 검증.

  **Must NOT do**: 불필요한 상태관리 라이브러리 추가하지 않는다.

  **Recommended Agent Profile**:
  - Category: `unspecified-low`
  - Skills: `[]`
  - Omitted: `metis` — 명확한 의존성 결정 단계

  **Parallelization**: Can Parallel: NO | Wave 1 | Blocks: 5,6,7 | Blocked By: 1

  **References**:
  - `https://github.com/react-hook-form/react-hook-form` — 설치/사용
  - `https://zod.dev/` — 스키마 검증 패턴
  - `https://www.npmjs.com/package/html2canvas` — 캡처 도구
  - `/Users/anna/dev/scholar-ai/src/components/auth/register-form.tsx:15` — RHF 등록 패턴

  **Acceptance Criteria**:
  - [ ] npm install 의존성 설치 후 타입스크립트 import 에러 없음

  **QA Scenarios**
  ```
  Scenario: 의존성 설치 검증
    Tool: Bash
    Steps:
      - node_modules/.bin/tsc --noEmit 실행
    Expected: 타입 에러 없음
    Evidence: .sisyphus/evidence/task-3-deps.md

  Scenario: 실패
    Tool: Bash
    Steps:
      - import 없는 의존성으로 빌드 실행
    Expected: 명확한 모듈 경로 오류 출력
    Evidence: .sisyphus/evidence/task-3-deps-error.md
  ```

- [ ] 4. 질문 데이터 타입/상수 정의(10문항 고정)

  **What to do**: 아래 10문항을 타입으로 고정하고, 기본값/옵션을 상수화.
  1) 이름, 2) 이메일, 3) 연락처, 4) 7일 운동횟수, 5) 운동강도, 6) 통증부위(체크박스), 7) 수면시간, 8) 피로도, 9) 기존질환, 10) 목표 텍스트.

  **Must NOT do**: 질문 수를 런타임에서 동적으로 확장하지 않는다(과도한 일반화 금지).

  **Recommended Agent Profile**:
  - Category: `unspecified-low`
  - Skills: `[]`
  - Omitted: `frontend-ui-ux`

  **Parallelization**: Can Parallel: YES | Wave 2 | Blocks: 6 | Blocked By: 3

  **References**:
  - `/Users/anna/dev/260308_workoutsolution/.sisyphus/drafts/workout-health-qa-site.md:19` — 확정 질문 리스트
  - `/Users/anna/dev/scholar-ai/src/components/auth/register-form.tsx:20` — zod 스키마 구조

  **Acceptance Criteria**:
  - [ ] 모든 문항 ID와 라벨이 번들 데이터에서 일치

  **QA Scenarios**
  ```
  Scenario: 고정 질문 수 확인
    Tool: Bash
    Steps:
      - 타입 파일에서 질문 길이 값이 10인지 체크
    Expected: 10
    Evidence: .sisyphus/evidence/task-4-question-count.md

  Scenario: invalid 타입
    Tool: Bash
    Steps:
      - 타입 파일에서 email 필드 정규식 미적용 시나리오 실행
    Expected: 스키마/타입 불일치로 lint 실패
    Evidence: .sisyphus/evidence/task-4-question-count-error.md
  ```

- [ ] 5. RHF 폼 컴포넌트 구현 (회원 식별 + 10문항 응답)

  **What to do**: `useForm` + `zodResolver`로 제어 컴포넌트 구성, submit 시 메모리 상태에 `HealthSurveySubmission` 저장.

  **Must NOT do**: localStorage/DB에 저장하지 않는다.

  **Recommended Agent Profile**:
  - Category: `unspecified-low`
  - Skills: `[]`
  - Omitted: `git-master`

  **Parallelization**: Can Parallel: NO | Wave 2 | Blocks: 7 | Blocked By: 3,4

  **References**:
  - `/Users/anna/dev/scholar-ai/src/components/auth/register-form.tsx:15` — RHF 기본 구성
  - `/Users/anna/dev/scholar-ai/src/components/ui/dialog.tsx:10` — Radix 유사 사용 방식
  - `/Users/anna/dev/scholar-ai/src/components/auth/register-form.tsx:65` — onSubmit 연결 패턴

  **Acceptance Criteria**:
  - [ ] 필수 필드 미입력 제출 시 각각의 에러 메시지 표시

  **QA Scenarios**
  ```
  Scenario: 필수 입력 누락 실패
    Tool: Playwright
    Steps:
      - / 로 이동
      - 이름/이메일/연락처 중 1개 이상 비워 제출
    Expected: 해당 필드 에러가 인라인 표시
    Evidence: .sisyphus/evidence/task-5-form-validation.md

  Scenario: 정상 제출
    Tool: Playwright
    Steps:
      - 10개 항목 모두 입력 후 제출 클릭
    Expected: 요약 모달 열림
    Evidence: .sisyphus/evidence/task-5-form-success.md
  ```

- [ ] 6. 요약 모달 컴포넌트 구현(요약 표시 + 재작성)

  **What to do**: Radix Dialog 또는 접근성 동등한 팝업으로 제출 데이터 전체 표시, 재작성 버튼으로 모달 종료.

  **Must NOT do**: 요약을 단일 문자열로 평문 출력만 하지 않고 항목별 구조 유지.

  **Recommended Agent Profile**:
  - Category: `frontend-ui-ux`
  - Skills: `[]`
  - Omitted: `playwright` — UI 구현 이후 점검

  **Parallelization**: Can Parallel: NO | Wave 2 | Blocks: 8,9 | Blocked By: 5

  **References**:
  - `/Users/anna/dev/scholar-ai/src/components/ui/dialog.tsx:1` — Dialog primitive 구성
  - `https://www.radix-ui.com/primitives/docs/components/dialog` — 접근성 패턴

  **Acceptance Criteria**:
  - [ ] 모달 내에 10개 질문 답변 항목이 모두 표시됨

  **QA Scenarios**
  ```
  Scenario: 요약 내용 일치
    Tool: Playwright
    Steps:
      - 정상 응답 입력 후 모달 열기
      - 항목명(운동횟수/통증부위/피로도) 표시 확인
    Expected: 모든 항목의 라벨/값 쌍 렌더링
    Evidence: .sisyphus/evidence/task-6-summary-modal.md

  Scenario: 모달 닫기 동작
    Tool: Playwright
    Steps:
      - 취소/재작성 클릭
    Expected: 모달 종료 및 폼 화면 복귀
    Evidence: .sisyphus/evidence/task-6-summary-close.md
  ```

- [ ] 7. 요약 카드 영역 캡처 유틸 구현 (PNG 다운로드)

  **What to do**: 요약 카드 DOM만 선택해 `html2canvas`로 PNG 생성 후 다운로드. `scale`, `useCORS`, `backgroundColor` 명시.

  **Must NOT do**: 전체 페이지 캡처하지 않는다.

  **Recommended Agent Profile**:
  - Category: `unspecified-low`
  - Skills: `[]`
  - Omitted: `frontend-ui-ux`

  **Parallelization**: Can Parallel: NO | Wave 3 | Blocks: 9 | Blocked By: 6

  **References**:
  - `/Users/anna/dev/260308_workoutsolution/.sisyphus/drafts/workout-health-qa-site.md:14` — 요약 카드 캡처 기준
  - `https://html2canvas.hertzen.com/` — 캡처 API
  - `https://github.com/niklasvh/html2canvas` — 구현 가이드

  **Acceptance Criteria**:
  - [ ] PNG 파일 링크가 브라우저에서 다운로드 트리거됨

  **QA Scenarios**
  ```
  Scenario: 요약 캡처 다운로드
    Tool: Playwright
    Steps:
      - 폼 제출 -> 요약 모달 열기 -> 캡처 버튼 클릭
      - downloads를 모니터링
    Expected: image/png 확장자 파일 다운로드 1개 생성
    Evidence: .sisyphus/evidence/task-7-capture-success.md

  Scenario: 캡처 대상 제한 확인
    Tool: Playwright
    Steps:
      - 캡처 전후 이미지 크기 체크, 특정 섹션 미포함 여부 확인
    Expected: 요약 카드가 캡처 영역의 중심
    Evidence: .sisyphus/evidence/task-7-capture-scope.md
  ```

- [ ] 8. 텍스트 복사 기능 구현(요약 복사)

  **What to do**: `navigator.clipboard.writeText`로 요약 텍스트를 한 번에 복사, 성공 토스트 표시.

  **Must NOT do**: 비동기 실패 시 사용자 피드백 없이 무시하지 않는다.

  **Recommended Agent Profile**:
  - Category: `unspecified-low`
  - Skills: `[]`
  - Omitted: `oracle` — 단순 구현

  **Parallelization**: Can Parallel: YES | Wave 3 | Blocks: 9,10 | Blocked By: 6

  **References**:
  - `https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText` — 브라우저 클립보드 표준
  - `/Users/anna/dev/260308_workoutsolution/.sisyphus/drafts/workout-health-qa-site.md:30` — 복사 기능 요구(버튼 존재)

  **Acceptance Criteria**:
  - [ ] 10개 항목 요약이 한 번에 클립보드에 복사됨

  **QA Scenarios**
  ```
  Scenario: 복사 성공
    Tool: Playwright
    Steps:
      - 요약 모달에서 복사 버튼 클릭
      - navigator.clipboard.readText() 확인
    Expected: 텍스트에 이름/이메일/연락처 포함
    Evidence: .sisyphus/evidence/task-8-copy.md

  Scenario: 클립보드 권한 실패
    Tool: Playwright
    Steps:
      - 비허용 환경에서 복사 트리거
    Expected: 실패 메시지 표시 + 수동 안내 텍스트 출력
    Evidence: .sisyphus/evidence/task-8-copy-fallback.md
  ```

- [ ] 9. 단일 페이지 결합(최종 제출/팝업/재작성 루프)

  **What to do**: `page.tsx`에서 폼, 모달, 버튼, 상태를 통합해 제출-확인-닫기 플로우 구성.

  **Must NOT do**: 별도 라우트 분할 없이 단일 페이지 흐름을 해치지 않는다.

  **Recommended Agent Profile**:
  - Category: `unspecified-high`
  - Skills: `[]`
  - Omitted: `playwright` — 통합 후 테스트 단계

  **Parallelization**: Can Parallel: NO | Wave 3 | Blocks: 10 | Blocked By: 5,6,7,8

  **References**:
  - `/Users/anna/dev/260204_paperIssue/src/components/wizard/PaperWizard.tsx:127` — 단계별 진행 UI와 요약전환 구조
  - `/Users/anna/dev/260308_workoutsolution/.sisyphus/drafts/workout-health-qa-site.md:27` — 단일 페이지 요구사항

  **Acceptance Criteria**:
  - [ ] 제출 -> 요약 -> 캡처/복사 -> 재작성로 흐름 연결

  **QA Scenarios**
  ```
  Scenario: End-to-end flow
    Tool: Playwright
    Steps:
      - 페이지 진입
      - 전체 항목 입력
      - 제출
      - 요약 확인
      - 캡처 버튼 클릭
    Expected: 한 번의 플로우로 에러 없이 종료
    Evidence: .sisyphus/evidence/task-9-endflow.md

  Scenario: 재작성
    Tool: Playwright
    Steps:
      - 제출 후 재작성 클릭
      - 폼 입력값 초기화 확인
    Expected: 기본 상태로 복귀
    Evidence: .sisyphus/evidence/task-9-reset.md
  ```

- [ ] 10. Playwright P0 스모크 테스트 및 npm script 정리

  **What to do**: `playwright.config.ts` 기본 설정, 스모크 테스트 1개(정상 제출+모달+캡처) 작성, `package.json`에 `test` 스크립트 추가.

  **Must NOT do**: 모든 플로우의 full regression 작성하지 않는다(범위 초과).

  **Recommended Agent Profile**:
  - Category: `unspecified-high`
  - Skills: `[]`
  - Omitted: `frontend-ui-ux`

  **Parallelization**: Can Parallel: NO | Wave 3 | Blocks: 11 | Blocked By: 9

  **References**:
  - `https://playwright.dev/docs/intro`
  - `/Users/anna/dev/260308_workoutsolution/.sisyphus/plans/workout-health-qa-site.md` — test decision(후행 경량)

  **Acceptance Criteria**:
  - [ ] `npm run test` 또는 `npx playwright test`로 스모크 통과

  **QA Scenarios**
  ```
  Scenario: Playwright smoke
    Tool: Playwright
    Steps:
      - / 방문
      - 필수 10개 입력
      - 제출 → 모달 확인
    Expected: 콘솔 에러 0개, 모달 텍스트 포함
    Evidence: .sisyphus/evidence/task-10-smoke.md

  Scenario: 실패 시나리오
    Tool: Playwright
    Steps:
      - 이메일 형식 오류 + 제출
    Expected: 스크린샷 에러 메시지 캡처
    Evidence: .sisyphus/evidence/task-10-smoke-fail.md
  ```

- [ ] 11. 수동 QA 체크리스트 및 README 작성

  **What to do**: `README.md`에 실행/검증/문항 목록/캡처 사용법 기록. 수동 점검 항목(모바일 동작, 접근성 키보드 포커스) 추가.

  **Must NOT do**: 구현 상세를 누락한 채 실행 가이드를 생략하지 않는다.

  **Recommended Agent Profile**:
  - Category: `unspecified-low`
  - Skills: `[]`
  - Omitted: `playwright`

  **Parallelization**: Can Parallel: NO | Wave 3 | Blocks: Final Verification Wave | Blocked By: 10

  **References**:
  - `/Users/anna/dev/260308_workoutsolution/.sisyphus/plans/workout-health-qa-site.md:31` — 최종 승인 기준
  - `https://playwright.dev/docs/test-runners` — 테스트 실행 정리

  **Acceptance Criteria**:
  - [ ] README에 5개 항목 이상 실행/검증 문서화

  **QA Scenarios**
  ```
  Scenario: 문서 완결성
    Tool: Bash
    Steps:
      - README에 dev/build/test/캡처 사용 절차 존재 확인
    Expected: 항목 5개 이상
    Evidence: .sisyphus/evidence/task-11-docs.md

  Scenario: 접근성 기본 점검
    Tool: Playwright
    Steps:
      - 키보드 Tab으로 폼 필드 이동
    Expected: 모든 폼 요소 포커스 가능
    Evidence: .sisyphus/evidence/task-11-a11y.md
  ```

## Final Verification Wave (4 parallel agents, ALL must approve)
- [ ] F1. Plan Compliance Audit — oracle
- [ ] F2. Code Quality Review — unspecified-high
- [ ] F3. Real Manual QA — unspecified-high (+ playwright if UI)
- [ ] F4. Scope Fidelity Check — deep

## Commit Strategy
- Commit: NO in this planning stage
- Strategy: execute work then commit only if user requests or project policy requires
- Typical message format: `feat(survey): build no-persistence health check q&a site`

## Success Criteria
- `npm run build` 통과
- 질문 항목 10개가 폼 제출 시 모달 요약에서 일치
- 요약 모달에서 PNG 다운로드 및 텍스트 복사가 각각 1회 동작
- Playwright 스모크와 수동 점검이 모두 통과

## Self-Review (Post-check)
- Critical gaps: 없음(질문 세트/플로우/캡처 범위를 계획에서 결정)
- Minor gaps: 테스트 자동화 범위 보수적으로 제한
- Defaults applied: 단일 페이지 고정, 요약 카드 캡처 범위 단일화, 모바일 우선 디자인
