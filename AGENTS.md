# AGENTS.md — Codex 진입점

이 저장소의 최신 프로젝트 규칙과 문서 지도는 `CLAUDE.md`에 있다.

## 작업 시작 전 필수 절차

1. 계획이나 수정 전에 `CLAUDE.md`를 처음부터 끝까지 읽는다.
2. 아래 명령으로 현재 Markdown 문서 목록을 다시 찾는다.
   `rg --files -g '*.md' -g '!node_modules/**' -g '!dist/**' -g '!build/**' -g '!coverage/**'`
3. `README.md`와 `CLAUDE.md`의 참고 문서를 읽고, 변경 대상에 따라 `docs/DEVELOPMENT.md`, `FEATURES.md`, `DATABASE.md`, `UI_GUIDELINES.md`, `IMPROVEMENTS.md` 및 관련 분석 문서를 선택해 읽는다.
4. 이력성 분석·초안 문서는 현재 작업과 직접 관련된 경우에만 읽는다.
5. 더 가까운 하위 `CLAUDE.md` 또는 `AGENTS.md`가 생기면 함께 적용하며 범위가 좁은 규칙을 우선한다.

## 문서 우선순위와 동기화

- 저장소 문서끼리 내용이 다르면 프로젝트 규칙은 `CLAUDE.md`를 최신 기준으로 삼는다.
- `CLAUDE.md`가 `@AGENTS.md`를 다시 가리키면 재귀적으로 다시 읽지 않는다.
- 구현으로 기능, DB, UI, 개발 절차 또는 개선 상태가 바뀌면 `CLAUDE.md`가 지정한 관련 문서를 같은 작업에서 갱신한다.
- 새 문서를 만들거나 이동하면 `CLAUDE.md`의 참고 문서 목록도 갱신한다.

