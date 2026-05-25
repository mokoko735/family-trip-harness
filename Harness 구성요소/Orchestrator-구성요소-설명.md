# Orchestrator 파일 구성요소 설명

Orchestrator도 Skill 파일의 일종이다. 구조는 같지만 본문 내용이 훨씬 많다.

```
--- (frontmatter) ---
name
description
--- (frontmatter 끝) ---

본문
## 목적
## 실행 모드 확인
## Agent Team 구성
## Task 등록 계약
## 실행 흐름
## SendMessage 규칙
## 실패 처리
## 개선 기록 형식
```

---

## Frontmatter — Skill과 동일

**`name`**
반드시 `-orchestrator`로 끝나야 한다. 이게 일반 Skill과 구분하는 규칙이다.
```
name: trip-planning-orchestrator
```

**`description`**
초기 실행 키워드뿐 아니라 재실행·부분 수정·보완 같은 후속 요청 키워드도 함께 적는다.
```
description: 초기 실행("여행 계획 세워줘", "일정 짜줘")뿐 아니라
             재실행("다시 짜줘"), 부분 수정("숙소만 바꿔줘"),
             보완("체크리스트 업데이트해줘") 요청에도 사용한다.
```

> 일반 Skill description은 "언제 쓰는지"만 적으면 됐지만,
> Orchestrator는 **재실행 상황까지** 커버해야 한다.

---

## 본문 — Orchestrator 전용 섹션들

**`## 목적`**
이 Orchestrator가 전체 흐름에서 무엇을 묶는지 한 문장으로 정의한다.

**`## 실행 모드 확인`**
가장 먼저 실행되는 단계. `artifacts/` 파일이 있는지 확인해서 세 가지 중 하나로 분기한다.
```
기존 산출물 없음              → 초기 실행
기존 산출물 있음 + 부분 수정 요청 → 해당 단계만 재실행
기존 산출물 있음 + 새 여행       → 기존 파일 archive 후 새 실행
```
이게 없으면 이전 결과물을 덮어쓰거나 처음부터 다시 하는 실수가 생긴다.

**`## Agent Team 구성`**
어떤 Agent가 팀원인지, 각자 어떤 파일을 만드는지 표로 정의한다.
```
| 팀원             | 역할      | 주요 산출물                      |
|-----------------|----------|--------------------------------|
| trip-researcher | 조사 담당 | artifacts/01-research-report.md |
| trip-planner    | 기획 담당 | artifacts/02-itinerary.md       |
| trip-checker    | 확인 담당 | artifacts/03-checklist.md       |
```

**`## Task 등록 계약`**
T01~T05처럼 작업을 번호로 나누고, 입력·출력·의존관계·완료 기준을 표로 명시한다.
의존관계가 없으면 순서가 뒤바뀐다. (일정을 짜기 전에 체크리스트가 먼저 만들어지는 등)

**`## 실행 흐름`**
Step별로 Orchestrator가 직접 수행하는 지시를 적는다.
각 Agent에게 보내는 메시지 형식까지 포함한다.
```
Step 2 — trip-researcher에게 보내는 메시지:
수신: trip-researcher
관련 Task: T02-research
내용: 조사를 시작해주세요. 완료 시 결과 파일 경로를 알려주세요.
```

**`## SendMessage 규칙`**
어떤 상황에서 누구에게 어떤 유형의 메시지를 보내는지 표로 정의한다.
```
| 상황           | 수신자       | 유형     |
|---------------|------------|---------|
| Task 시작 지시 | 담당 Agent  | 작업 요청 |
| 예산 초과 발견  | Orchestrator | 발견   |
| Task 완료     | Orchestrator | 완료   |
```

**`## 실패 처리`**
Agent가 멈추거나 예산 초과, 산출물 충돌 같은 예외 상황별 대응을 정의한다.
이게 없으면 문제 발생 시 멈추거나 틀린 정보로 계속 진행한다.

**`## 개선 기록 형식`**
실행이 끝날 때마다 `improvement-log.md`에 남길 기록의 템플릿이다.
다음 실행에서 이전 문제점을 참고해 하네스를 개선하는 근거가 된다.

---

## 일반 Skill과 비교하면

| 일반 Skill | Orchestrator |
|---|---|
| Workflow (내가 직접 하는 일) | 실행 흐름 (Agent들에게 지시하는 일) |
| 산출물 형식 | Task 등록 계약 (누가 무엇을 만드는지) |
| 품질 기준 | 실패 처리 (문제 시 어떻게 하는지) |
| ❌ 없음 | 실행 모드 확인 |
| ❌ 없음 | Agent Team 구성 |
| ❌ 없음 | SendMessage 규칙 |
| ❌ 없음 | 개선 기록 형식 |

일반 Skill은 **"내가 직접 하는 일"** 을 정의하고
Orchestrator는 **"Agent들이 어떤 순서로, 어떻게 협업하는지"** 를 정의한다.

---

## 한 줄 요약

```
frontmatter = 선택 기준 (이 Orchestrator를 쓸지 말지)
본문        = 실행 기준 (팀 전체를 어떻게 이끌지)
```

> Orchestrator = **"누가 언제 무엇을 하고, 결과를 어떻게 넘기고, 문제가 생기면 어떻게 하는지"**
> 전체 흐름을 혼자 추측 없이 관리할 수 있는 팀장 매뉴얼
