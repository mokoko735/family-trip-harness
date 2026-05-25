# 산출물 지도 — 가족 여행 준비 하네스

이 파일은 어떤 결과물이 어디에 있고, 다음 실행이 무엇을 읽어야 하는지 안내합니다.

## 산출물 흐름

```
[사용자 입력]
      ↓
00-input.md          ← 여행 기본 정보 (모든 Agent가 참조)
      ↓
01-research-report.md ← 목적지·숙소·교통 조사 (trip-researcher)
      ↓
02-itinerary.md      ← 날짜별 일정표 (trip-planner)
02-budget.md         ← 항목별 예산 계획 (trip-planner)
      ↓
03-checklist.md      ← 짐·서류·예약·시점별 체크리스트 (trip-checker)
      ↓
[사람 검토 및 승인]
      ↓
final-trip-plan.md   ← 최종 종합 계획서 (Orchestrator 통합)
trip-dashboard.html  ← HTML 대시보드 (Orchestrator 통합)
improvement-log.md   ← 개선 기록 (실행마다 갱신)
```

## 파일별 역할

| 파일 | 만드는 주체 | 다음에 읽는 주체 | 설명 |
|------|------------|----------------|------|
| `00-input.md` | Orchestrator | 전체 Agent | 여행 목적지·기간·가족·예산·국내해외 |
| `01-research-report.md` | trip-researcher | trip-planner | 숙소·교통·관광지 조사 결과 |
| `02-itinerary.md` | trip-planner | trip-checker, Orchestrator | 날짜별 일정표 |
| `02-budget.md` | trip-planner | Orchestrator | 항목별 예산과 합계 |
| `03-checklist.md` | trip-checker | 사람 (직접 확인) | 짐·서류·예약·D-30~당일 체크포인트 |
| `final-trip-plan.md` | Orchestrator | 사용자 | 최종 종합 여행 계획서 |
| `trip-dashboard.html` | Orchestrator | 사용자 (브라우저) | 카드형 HTML 대시보드 |
| `improvement-log.md` | Orchestrator | 다음 실행 | 실행 기록과 개선 메모 |

## 재실행 가이드

| 요청 | 재실행 범위 | 보존 파일 |
|------|------------|----------|
| "숙소만 바꿔줘" | T02-research 재실행 | 00-input.md |
| "일정 다시 짜줘" | T03-plan 재실행 | 00-input.md, 01-research-report.md |
| "체크리스트 업데이트" | T04-check 재실행 | 00-input.md, 02-itinerary.md |
| "새 여행으로 다시" | 전체 재실행 | 기존 파일 → archive/ 이동 |

## 사람이 직접 해야 하는 일

- ✋ 최종 계획 검토 및 확정
- ✋ 숙소·항공·교통 예약 및 결제
- ✋ 여권 유효기간 확인
- ✋ 해외 여행 시 비자 신청 및 여행보험 가입
- ✋ 03-checklist.md를 보면서 실제 짐 싸기
