# 실행 예시 2판 중간: 간단한 답변

이 파일은 2판 중간 스타일(커밋 `1af8f38`, 머리줄이 `→ **…**` 꼴이던 때)로 `claude -p`를 실제로 실행해 받은 출력을 고치지 않고 옮긴 기록이다. 이 상황의 3번째이자 마지막 실행이다.

## 실행 조건

- 날짜: 2026-12-15
- Claude Code 2.1.347, `claude -p --tools ""`(도구 없이 실행)
- 저장소 밖 임시 폴더의 `.claude/output-styles/`에 스타일을 두고 `.claude/settings.json`에 `"outputStyle": "Attention-kind-cards"`를 지정함
- 스타일 파일: 커밋 `1af8f38`의 `output-styles/attention-kind-cards.md`. 그 뒤 H3 제목, 목록 상세도, HTML 요청 원칙을 넣었으므로 지금 스타일과 다르다
- 주인의 사용자 지침(`~/.claude/CLAUDE.md`)이 함께 적용된 상태임
- 답변 속 기술 사실은 검증하지 않았음

## 요청

> git에서 방금 한 마지막 커밋의 메시지만 고치려면 어떤 명령을 쓰나요?

## 출력 원문

````markdown
`git commit --amend -m "새 메시지"`를 쓰시면 됩니다.

- `-m` 없이 `git commit --amend`만 입력하면 편집기가 열리고, 기존 메시지를 고쳐 저장할 수 있습니다.
- 스테이징된 변경이 있으면 메시지와 함께 그 변경도 같은 커밋에 들어갑니다. 메시지만 바꾸려면 먼저 `git status`로 스테이징된 것이 없는지 확인하세요.
- **위험:** amend를 하면 커밋 해시가 바뀝니다. 이미 push한 커밋이라면 `git push --force-with-lease`로 다시 올려야 하고, 같은 브랜치를 쓰는 다른 사람의 작업과 충돌할 수 있습니다.
````
