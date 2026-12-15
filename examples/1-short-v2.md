# 실행 예시 2판: 간단한 답변

이 파일은 2판 1차 스타일로 `claude -p`를 실제로 실행해 받은 출력을 고치지 않고 옮긴 기록이다. 이 상황의 2번째 실행이다.

## 실행 조건

- 날짜: 2026-12-15
- Claude Code 2.1.347, 모델 claude-opus-5-5, `claude -p --tools ""`(도구 없이 실행)
- 저장소 밖 임시 폴더의 `.claude/output-styles/`에 스타일을 두고 `.claude/settings.json`에 `"outputStyle": "Attention-kind-cards"`를 지정함
- 스타일 파일: 2판 1차 파일. 이 파일과 같은 커밋의 `output-styles/attention-kind-cards.md`에서 21~23번 추가 규칙 문장(머리줄 굵기와 순수 텍스트, 블릿은 짧은 완결 문장, HTML 화면과 같은 구조)이 빠진 상태이며, 이 중간 파일은 커밋하지 않았다
- 주인의 사용자 지침(`~/.claude/CLAUDE.md`)이 함께 적용된 상태임
- 답변 속 기술 사실은 검증하지 않았음

## 요청

> git에서 방금 한 마지막 커밋의 메시지만 고치려면 어떤 명령을 쓰나요?

## 출력 원문

````markdown
`git commit --amend`를 쓰면 마지막 커밋의 메시지만 고칠 수 있습니다.

```
git commit --amend -m "새 커밋 메시지"
```

- `-m` 없이 `git commit --amend`만 실행하면 편집기가 열리고, 기존 메시지를 보면서 고칠 수 있습니다
- 스테이징된 변경이 있으면 그 변경도 커밋에 함께 들어갑니다. 메시지만 바꾸려면 실행하기 전에 `git status`로 스테이징된 것이 없는지 확인하세요
- **위험:** 이미 push한 커밋이라면 커밋 해시가 바뀌어 원격 기록과 어긋납니다. 이때는 `git push --force-with-lease`로 올려야 하고, 같은 브랜치를 쓰는 사람이 있으면 그 사람의 작업과 충돌할 수 있습니다
````
