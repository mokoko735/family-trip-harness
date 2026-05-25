# settings.json 구성요소 설명

settings.json은 frontmatter가 없다. 순수 JSON 파일이다.

```json
{
  "permissions": { ... },
  "hooks": { ... },
  "model": "...",
  "env": { ... }
}
```

> CLAUDE.md, Agent, Skill, Orchestrator, artifacts/가 **하네스 설계 요소**라면,
> settings.json은 **Claude Code 자체의 동작 환경 설정**이다.
>
> 비유하면:
> - 하네스 요소 = 직원들의 역할·매뉴얼·결과물
> - settings.json = 사무실 출입증·보안 정책·장비 설정

---

## 1. permissions — 가장 자주 쓰는 항목

```json
"permissions": {
  "allow": ["Write(**)", "Edit(**)", "Bash(git *)"],
  "deny":  ["Bash(rm -rf *)"],
  "defaultMode": "default"
}
```

**`allow`**
승인 팝업 없이 바로 실행할 도구 목록이다.
```
"Write(**)"      → 모든 경로에 파일 생성 허용
"Edit(**)"       → 모든 경로에 파일 수정 허용
"Bash(git *)"    → git으로 시작하는 모든 명령 허용
"WebSearch"      → 웹 검색 항상 허용
```

**`deny`**
절대 실행하지 못하도록 막는 도구 목록이다.
```
"Bash(rm -rf *)" → 재귀 삭제 명령 차단
```

**`defaultMode`**
allow/deny에 없는 나머지 도구를 어떻게 처리할지 기본값이다.
```
"default"      → 매번 물어봄 (기본값)
"acceptEdits"  → 파일 편집은 자동 허용, 나머지는 물어봄
"dontAsk"      → 전부 물어보지 않음 (위험)
```

---

## 2. hooks — 자동 실행 트리거

특정 이벤트가 발생했을 때 자동으로 명령을 실행한다.
```json
"hooks": {
  "PostToolUse": [{
    "matcher": "Write|Edit",
    "hooks": [{
      "type": "command",
      "command": "prettier --write"
    }]
  }]
}
```

파일을 저장할 때마다 자동으로 포맷터를 실행하는 식이다.
하네스에서는 잘 안 쓰지만, 개발 프로젝트에서는 자주 활용된다.

주요 Hook 이벤트:

| 이벤트 | 발생 시점 |
|---|---|
| `PreToolUse` | 도구 실행 직전 |
| `PostToolUse` | 도구 실행 직후 |
| `SessionStart` | 세션 시작 시 |
| `Stop` | Claude가 응답을 멈출 때 |
| `PreCompact` | 대화 압축 직전 |

---

## 3. model — 모델 지정

```json
"model": "claude-sonnet-4-6"
```

이 프로젝트에서 어떤 Claude 모델을 쓸지 고정할 수 있다.
지정하지 않으면 Claude Code 기본값을 따른다.

---

## 4. env — 환경 변수

```json
"env": {
  "DEBUG": "true",
  "NODE_ENV": "development"
}
```

이 프로젝트 세션에서 항상 적용되는 환경 변수를 설정한다.

---

## Agent tools: 와의 관계

Agent 파일의 `tools:` 와 settings.json `permissions.allow` 는 역할이 다르다.

```
Agent tools:          → "이 Agent는 이 도구를 쓴다" (선언)
permissions.allow:    → "이 도구는 물어보지 말고 써도 된다" (허가)
```

| 상황 | 결과 |
|---|---|
| Agent가 선언 O + allow O | 팝업 없이 바로 실행 |
| Agent가 선언 O + allow X | 실행할 때마다 승인 팝업 |
| Agent가 선언 X | 도구 자체를 안 씀 |

---

## 파일 3종류

| 파일 | 범위 | 언제 쓰나 |
|---|---|---|
| `~/.claude/settings.json` | 전역 | 내 모든 프로젝트에 공통 적용할 설정 |
| `.claude/settings.json` | 프로젝트 | 팀 전체가 공유할 설정 (git 커밋) |
| `.claude/settings.local.json` | 로컬 | 나만 쓰는 개인 설정 (git 제외) |

로딩 순서: 전역 → 프로젝트 → 로컬 (나중 파일이 앞 파일을 덮어씀)

---

## 한 줄 요약

```
permissions = 어디까지 허용할지
hooks       = 언제 자동으로 뭘 실행할지
model       = 어떤 Claude를 쓸지
env         = 어떤 환경 변수를 항상 적용할지
```

> settings.json = **Claude Code가 실제로 행동하기 전에 체크하는 보안·환경 정책**
> 하네스가 "무엇을 어떻게 할지" 정하면, settings.json은 "어디까지 허용할지" 정한다.
