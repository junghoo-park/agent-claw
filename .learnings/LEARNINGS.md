# Learnings

<!-- 형식 (자세한 내용: harness/references/self-improvement-workflow.md):
## [LRN-YYYYMMDD-XXX] category

**Logged**: ISO-8601
**Priority**: low | medium | high | critical
**Status**: pending
**Area**: frontend | backend | infra | tests | docs | config

### Summary
한 줄 요약

### Details
무엇이 잘못됐고, 올바른 것은 무엇인가

### Suggested Action
구체적인 수정/개선 방법

### Metadata
- Source: conversation | error | user_feedback
- Pattern-Key: (반복 패턴 추적용, 선택)
- Recurrence-Count: 1
- First-Seen: YYYY-MM-DD

---
-->

## [LRN-20260414-001] best_practice

**Logged**: 2026-04-14T00:00:00+09:00
**Priority**: medium
**Status**: pending
**Area**: docs

### Summary
`jogiyo/` 루트는 `openclaw/` 단일 프로젝트의 컨테이너 — CI/CD 및 빌드 도구는 하위에만 존재

### Details
`/Users/a202205003/Workspace/jogiyo/` 는 `openclaw/` 하나만 담는 워크스페이스 컨테이너다.
`.github/`, `pnpm-workspace.yaml`, `package.json` 등 모든 설정이 `openclaw/` 하위에 있으므로
루트에서 npm/pnpm 명령을 실행하면 동작하지 않는다.
항상 `cd openclaw/` 후 작업할 것.

### Suggested Action
작업 전 현재 디렉터리가 `openclaw/` 인지 확인

### Metadata
- Source: conversation
- Pattern-Key: workspace-root-confusion
- Recurrence-Count: 1
- First-Seen: 2026-04-14

---

## [LRN-20260414-002] best_practice

**Logged**: 2026-04-14T10:48:34Z
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary
P1 (P1_entry_point) gate 실패 — 루트에 CLAUDE.md 없음

### Details
gate 기준: `[ -f AGENTS.md ] && [ -f CLAUDE.md ] && [ $(wc -c < AGENTS.md) -gt 100 ]`
AGENTS.md(57줄, 충실)는 존재하나 루트에 CLAUDE.md가 없어 실패.
openclaw/CLAUDE.md는 있지만 harness_audit.py는 현재 작업 디렉터리 기준으로 체크.
해결: 루트에 CLAUDE.md (slim index, ≤100줄, 링크 포함) 생성 → P1+P2 동시 해결 가능.

### Suggested Action
1. `/Users/a202205003/Workspace/jogiyo/CLAUDE.md` 생성 (≤100줄 slim index)
2. AGENTS.md 링크 + openclaw/CLAUDE.md 포인터 포함
3. 해결 후 Status를 resolved로 변경

### Metadata
- Source: auto-stop-hook
- Pattern-Key: gate-p1-fail
- Recurrence-Count: 1
- First-Seen: 2026-04-14

---

## [LRN-20260414-003] best_practice

**Logged**: 2026-04-14T10:48:34Z
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary
P2 (P2_map_not_manual) gate 실패 — 루트 CLAUDE.md 없음

### Details
gate 기준: `[ $(wc -l < CLAUDE.md || echo 999) -le 100 ] && grep -q '\[.*\](.*\.md)' CLAUDE.md`
루트 CLAUDE.md가 없어 999줄로 처리 → 조건 실패. LRN-20260414-002 해결(CLAUDE.md 생성)시 자동 해결.
AGENTS.md에는 링크가 있지만 gate는 CLAUDE.md를 체크함.

### Suggested Action
1. LRN-20260414-002 조치(루트 CLAUDE.md 생성)로 연계 해결
2. 해결 후 Status를 resolved로 변경

### Metadata
- Source: auto-stop-hook
- Pattern-Key: gate-p2-fail
- Recurrence-Count: 1
- First-Seen: 2026-04-14

---

## [LRN-20260414-004] best_practice

**Logged**: 2026-04-14T10:48:34Z
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary
P3 (P3_invariant_enforcement) gate 실패 — .github/workflows가 openclaw/ 하위에만 위치

### Details
gate 기준: `find .github/workflows -name '*.yml' | xargs grep -l 'run:' | grep -q .`
루트에 .github/workflows가 없어 실패. openclaw/.github/workflows에 18개 CI 파일 존재하나 루트 체크에서 미인식.
harness_audit.py가 현재 작업 디렉터리(jogiyo/) 기준으로 체크하므로 루트 레벨 CI 없음.
jogiyo/ 루트는 컨테이너 역할만 하므로 구조적으로 정상 — gate 오탐 가능성 있음.

### Suggested Action
1. 수용 가능 옵션 A: jogiyo/ 루트에도 심볼릭 링크 또는 최소 workflow 추가
2. 수용 가능 옵션 B: harness 체크를 openclaw/ 서브디렉터리 기준으로 변경
3. 선택 후 Status를 resolved로 변경

### Metadata
- Source: auto-stop-hook
- Pattern-Key: gate-p3-fail
- Recurrence-Count: 1
- First-Seen: 2026-04-14

---

## [LRN-20260414-005] best_practice

**Logged**: 2026-04-14T10:48:34Z
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary
P4 (P4_convention_over_config) gate 실패 — .claude/hooks/validate_rules.py 없음

### Details
gate 기준: `python3 .claude/hooks/validate_rules.py --check-only 2>/dev/null; [ $? -eq 0 ]`
.claude/hooks/ 디렉터리 자체가 없어 실패. openclaw/CLAUDE.md에 컨벤션은 상세히 기술되어 있으나 자동 검증 스크립트 없음.
해결: `.claude/rules/` 디렉터리 생성 + validate_rules.py 스크립트 작성 (또는 openclaw 기준 재사용).

### Suggested Action
1. `mkdir -p /Users/a202205003/Workspace/jogiyo/.claude/hooks/`
2. validate_rules.py 생성 (openclaw 컨벤션 규칙 검사 로직)
3. 해결 후 Status를 resolved로 변경

### Metadata
- Source: auto-stop-hook
- Pattern-Key: gate-p4-fail
- Recurrence-Count: 1
- First-Seen: 2026-04-14

---

## [LRN-20260414-006] best_practice

**Logged**: 2026-04-14T10:48:34Z
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary
P6 (P6_layered_architecture) gate 실패 — 루트에 ARCHITECTURE 파일 없음

### Details
gate 기준: `find . -name "ARCHITECTURE*" | grep -v node_modules | grep -q . || ls -d [0-9][0-9].* 2>/dev/null | grep -q .`
openclaw/docs/concepts/architecture.md + openclaw/docs/plugins/architecture.md 존재하지만 루트 기준 검색에서 실패.
openclaw/AGENTS.md에 boundary/layer 키워드 20회 언급. 실질적으로 레이어 구조는 잘 문서화됨.
gate 오탐: 루트 레벨 ARCHITECTURE.md만 없을 뿐 실제 아키텍처 문서는 존재.

### Suggested Action
1. 수용 가능 옵션: jogiyo/ 루트에 ARCHITECTURE.md 생성 (openclaw 아키텍처 요약 + 링크)
2. 해결 후 Status를 resolved로 변경

### Metadata
- Source: auto-stop-hook
- Pattern-Key: gate-p6-fail
- Recurrence-Count: 1
- First-Seen: 2026-04-14

---

## [LRN-20260414-007] best_practice

**Logged**: 2026-04-14T10:48:34Z
**Priority**: medium
**Status**: resolved
**Area**: config

### Summary
P9 (P9_knowledge_in_repo) gate 실패 — ADR 전용 디렉터리 없음

### Details
gate 기준: `find . -name "*.md" -path "*/10.*/*" | grep -q . || find . -name "ARCHITECTURE*" -o -name "design*" | grep -v node_modules | grep -q .`
`*/10.*/*` 패턴 없음, 루트에 ARCHITECTURE/design 파일 없음. openclaw/docs/ 하위에 20개+ 설계 문서 존재.
openclaw/docs/concepts/, openclaw/docs/platforms/, openclaw/docs/plugins/ 등 구조화된 지식 있음.
외부 의존: maintainer release docs → github.com/openclaw/maintainers (일부 지식 외부화).

### Suggested Action
1. gate는 오탐에 가까움 — openclaw/ 내 설계 문서 풍부
2. 개선 원한다면 `design/` 또는 `docs/` 루트 레벨 심볼릭 링크 고려
3. 해결 후 Status를 resolved로 변경

### Metadata
- Source: auto-stop-hook
- Pattern-Key: gate-p9-fail
- Recurrence-Count: 1
- First-Seen: 2026-04-14

---
