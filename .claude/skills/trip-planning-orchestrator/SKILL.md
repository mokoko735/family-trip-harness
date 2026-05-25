---
name: trip-planning-orchestrator
description: 가족 여행 준비 전 과정을 조사→기획→확인 순으로 묶어 최종 계획서와 HTML 대시보드를 만들 때 사용한다. 초기 실행("여행 계획 세워줘", "여행 준비 시작해줘", "일정 짜줘")뿐 아니라 재실행("다시 짜줘"), 부분 수정("숙소만 바꿔줘", "예산 다시 짜줘"), 보완("체크리스트 업데이트해줘"), 이전 결과 기반 개선 요청에도 사용한다.
---

# 가족 여행 준비 Orchestrator

## 목적

이 Orchestrator는 가족 여행 준비를 조사·기획·확인 세 역할로 나누고,
중간 산출물을 파일로 이어받아 최종 여행 계획서와 HTML 대시보드를 만든다.

---

## 실행 모드 확인 (항상 첫 번째로 실행)

1. `artifacts/` 폴더와 기존 산출물이 있는지 확인한다.
2. **기존 산출물 없음** → 초기 실행으로 진행한다.
3. **기존 산출물 있음 + 사용자가 일부 수정만 요청** → 해당 단계만 부분 재실행한다.
   - "숙소만 바꿔줘" → T02-research만 재실행
   - "예산 다시 짜줘" → T03-plan만 재실행
   - "체크리스트 업데이트해줘" → T04-check만 재실행
4. **기존 산출물 있음 + 새 여행으로 다시 시작** → 기존 산출물을 `artifacts/archive/{YYYYMMDD}/`에 보존하고 새 실행을 시작한다.
5. **의도 불명확** → "이어서 하기", "부분 수정", "새 여행으로 다시"  중 무엇인지 먼저 확인한다.

---

## Agent Team 구성

| 팀원 | Agent 파일 | 역할 | 주요 산출물 |
|------|-----------|------|------------|
| trip-researcher | `.claude/agents/trip-researcher.md` | 목적지·숙소·교통 조사 | `artifacts/01-research-report.md` |
| trip-planner | `.claude/agents/trip-planner.md` | 일정표·예산 기획 | `artifacts/02-itinerary.md`, `artifacts/02-budget.md` |
| trip-checker | `.claude/agents/trip-checker.md` | 짐·서류·예약 체크리스트 | `artifacts/03-checklist.md` |

---

## Task 등록 계약

| Task | 담당 | 입력 | 출력 | 의존 | 완료 기준 | 상태 갱신 |
|------|------|------|------|------|----------|----------|
| T01-input | Orchestrator | 사용자 요청 | `artifacts/00-input.md` | 없음 | 목적지·기간·가족·예산·국내해외 정리 | 작성 완료 |
| T02-research | trip-researcher | `00-input.md` | `artifacts/01-research-report.md` | T01 | 숙소 3개 이상, 교통 2가지 이상, 관광지 5개 이상 | 시작·차단·완료 |
| T03-plan | trip-planner | `01-research-report.md` | `02-itinerary.md`, `02-budget.md` | T02 | Day별 일정 완성, 예산 합계 확인 | 시작·차단·완료 |
| T04-check | trip-checker | `02-itinerary.md` | `03-checklist.md` | T03 | 짐·서류·예약·시점별 항목 포함 | 시작·차단·완료 |
| T05-integrate | Orchestrator | 01~03 산출물 전체 | `final-trip-plan.md`, `trip-dashboard.html` | T04 | 사람 승인 후 최종 파일 저장 | 완료 |

---

## 실행 흐름 (초기 실행 기준)

### Step 1 — 입력 정리

1. 사용자 요청에서 여행 기본 정보를 확인한다.
   - 필수: 목적지, 기간(출발일·귀국일), 가족 구성, 국내/해외
   - 선택: 예산 상한, 출발지, 특별 요구사항(아이 연령, 선호 활동 등)
2. 필수 정보가 없으면 먼저 질문한다. 추측하지 않는다.
3. `artifacts/00-input.md`를 작성하고 T01 완료 처리한다.

### Step 2 — 팀 구성 및 조사

1. `TeamCreate`로 trip-researcher, trip-planner, trip-checker를 팀원으로 구성한다.
2. `TaskCreate`로 T01~T05를 의존 관계와 함께 등록한다.
3. trip-researcher에게 T02 시작 메시지를 보낸다.
   ```
   수신: trip-researcher
   유형: 작업 요청
   관련 Task: T02-research
   관련 파일: artifacts/00-input.md
   내용: 여행 조사를 시작해주세요. destination-research Skill을 따라 진행하고 완료 시 결과 파일 경로를 알려주세요.
   필요한 조치: artifacts/01-research-report.md 저장 후 완료 보고
   ```
4. trip-researcher가 `TaskUpdate`(완료)와 완료 메시지를 보내면 `TaskGet`으로 T02 상태를 확인한다.

### Step 3 — 일정·예산 기획

1. T02 완료 확인 후 trip-planner에게 T03 시작 메시지를 보낸다.
   ```
   수신: trip-planner
   유형: 작업 요청
   관련 Task: T03-plan
   관련 파일: artifacts/00-input.md, artifacts/01-research-report.md
   내용: 일정표와 예산 계획표를 작성해주세요. itinerary-creation Skill을 따라 진행하고 예산 초과 여부를 함께 보고해주세요.
   필요한 조치: artifacts/02-itinerary.md, artifacts/02-budget.md 저장 후 완료 보고
   ```
2. trip-planner 완료 확인 후 `TaskGet`으로 T03 상태를 확인한다.

### Step 4 — 체크리스트 작성

1. T03 완료 확인 후 trip-checker에게 T04 시작 메시지를 보낸다.
   ```
   수신: trip-checker
   유형: 작업 요청
   관련 Task: T04-check
   관련 파일: artifacts/00-input.md, artifacts/02-itinerary.md
   내용: 짐 목록, 서류, 예약 확인, 시점별 체크포인트를 작성해주세요. packing-checklist Skill을 따라 진행하세요.
   필요한 조치: artifacts/03-checklist.md 저장 후 완료 보고
   ```
2. trip-checker 완료 확인 후 `TaskGet`으로 T04 상태를 확인한다.

### Step 5 — 사람 승인 게이트

1. 모든 산출물을 읽고 누락·충돌·주의 사항을 정리한다.
2. 사용자에게 아래 형식으로 보고한다.

   ```
   ✅ 조사 완료: artifacts/01-research-report.md
   ✅ 일정표 완료: artifacts/02-itinerary.md
   ✅ 예산 완료: artifacts/02-budget.md
   ✅ 체크리스트 완료: artifacts/03-checklist.md

   ⚠️ 확인 필요 항목:
   - (예산 초과 여부, 비자 필요 여부, 특이사항 등)

   👉 이 계획을 확정하고 최종 파일을 만들어드릴까요?
      수정이 필요하면 어떤 부분을 바꾸고 싶은지 말씀해 주세요.
   ```

3. 사용자가 확정하면 Step 6으로 진행한다.
4. 수정 요청이 있으면 해당 Task만 부분 재실행한다.

### Step 6 — 최종 통합

1. 모든 산출물을 읽어 `artifacts/final-trip-plan.md`를 작성한다.
2. `artifacts/trip-dashboard.html`을 생성한다 (아래 HTML 형식 참고).
3. `artifacts/improvement-log.md`를 작성하거나 갱신한다.
4. `TaskUpdate`로 T05 완료 처리한다.
5. `TeamDelete`로 팀을 정리한다.

---

## HTML 대시보드 형식 (trip-dashboard.html)

TailwindCSS CDN을 사용한 단일 HTML 파일로 만든다.
인터넷 연결이 필요하며, 오프라인 환경에서는 스타일이 적용되지 않을 수 있다.

포함 섹션:
- 헤더: 여행 제목, 목적지, 기간, 가족 구성
- 요약 카드: 숙소, 교통, 총 예산, 체크리스트 항목 수
- 일정표: 날짜별 타임라인 카드
- 예산 표: 항목별 금액과 합계
- 체크리스트: 카테고리별 ☐ 항목 (브라우저에서 직접 클릭 가능)
- 주의 배너: 사람 승인 필요 항목

검증 기준:
- 모바일 폭(375px)에서 텍스트 겹침, 표 넘침, 카드 깨짐 없음
- 예산 표의 숫자가 `02-budget.md`와 일치
- 체크리스트 항목 수가 `03-checklist.md`와 일치

---

## SendMessage 규칙

| 상황 | 수신자 | 유형 |
|------|--------|------|
| 입력 정보 부족 | 사용자 | 질문 |
| Task 시작 지시 | 담당 Agent | 작업 요청 |
| 중간 발견이 다른 Agent 방향을 바꿈 | 해당 Agent + Orchestrator | 발견 |
| 예산 초과 발견 | Orchestrator | 발견 |
| 산출물 누락 또는 불완전 | 담당 Agent | 차단 |
| Task 완료 | Orchestrator | 완료 |

---

## 실패 처리

| 상황 | 처리 |
|------|------|
| 필수 입력 없음 | 추측하지 않고 질문한다 |
| Agent 1명이 멈춤 | `TaskGet` 확인 → `SendMessage`로 원인 질문 → 1회 재시도 |
| 재시도 실패 | 사용자에게 영향도 보고 후 지시를 기다린다 |
| 예산 초과 | 절감 옵션 2~3개를 제시하고 사용자 확인을 받는다 |
| 산출물 간 충돌 | 삭제하지 않고 두 버전을 병기하고 Orchestrator가 판단한다 |
| 위험 항목 발견 | 사람 승인 없이 예약·결제·발송을 완료하지 않는다 |

---

## 개선 기록 형식

```md
# 개선 기록 — 가족 여행 준비 하네스

## {YYYY-MM-DD} 실행 기록

- 여행: {목적지} {기간}
- 실행 결과: 성공 / 부분 성공 / 실패
- 잘 된 점:
- 아쉬운 점:
- 다음 실행 시 개선할 점:
```
