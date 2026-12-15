# 출처와 변경 고지

이 저장소의 `output-styles/attention-kind-cards.md`는 attention-span v0.14의 `Attention-kind` 출력 스타일을 고친 파생물이다. 이 파일은 무엇을 가져왔고 무엇을 바꿨는지 밝히는 AGPL-3.0 변경 고지다. 파생 파일을 다시 고쳐 배포하는 사람은 이 고지를 지우지 말고 자기 변경을 덧붙이면 된다.

## 원본

- 저장소: https://github.com/alexgreensh/attention-span
- 버전: 태그 `0.14`(커밋 `0a5b7387b1f4d16a36f238d8d55a54ee3fac7f68`, 2026-12-15 기준 `main`과 같음)
- 파일: `output-styles/attention-kind.md`(`plugins/attention-span/output-styles/attention-kind.md`와 내용이 같음)
- 작성자: Alex Greenshpun. 상류의 `LICENSE`와 `README.md`에는 따로 적힌 저작권 줄이 없고, 이 이름은 `plugins/attention-span/.claude-plugin/plugin.json`의 `author`와 `.claude-plugin/marketplace.json`의 `owner`에서 확인했다
- 라이선스: GNU Affero General Public License v3.0. 상류 README의 License 절은 "AGPL-3.0. See LICENSE."뿐이며, 그 밖의 출처 표기 요구는 없다

## 원본 대조

- 로컬 사본 `~/.claude/output-styles/attention-kind.md`는 상류 v0.14의 두 경로 파일과 글자 그대로 같다(`diff` 결과 차이 없음)
- 이 저장소의 `LICENSE`는 상류 `LICENSE`와 본문이 같다. 차이는 부록 "How to Apply These Terms"의 예시 문단 한 곳에서 줄을 바꾼 위치뿐이다(636~637행)

## 변경 내용

2026-12-15에 leekh4232가 아래와 같이 고쳤다. 나머지 줄은 원본과 같다.

- 머리말의 `name`을 `Attention-kind-cards`로, `description`을 카드 스타일 설명으로 바꿨다
- 상류 주석 `<!-- body-start -->`와 버전 주석은 그대로 두고, 그 아래에 변경 사실·날짜·원본·라이선스를 밝히는 주석 한 줄을 더했다
- 「Format for scanning」의 첫 블릿을 바꿨다. 원본은 요점을 `**→ Lead-in.** rest` 문단으로 쓰고 `-` 블릿을 쓰지 말라고 했다. 파생본은 요점마다 굵은 `→` 머리줄 아래에 `-` 블릿 몸통을 두고 카드 사이를 빈 줄로 나누게 했다. 원본이 블릿을 막은 이유(터미널이 붙은 목록을 몰아 붙임)는 카드 사이 빈 줄로 막는다
- 「Format for scanning」 바로 뒤에 「Card layout」 절을 새로 넣었다. 카드 모양, 카드를 쓰는 기준, 긴 줄과 폭 넓은 글자, 경고의 위치, 실제 선택 화면과의 구분, 사용자 지침과의 우선순위를 다룬다

원본의 다른 규칙 문장(첫 문장에 결론, 결정에 필요한 사실·수치·위험을 빼지 않음, 깊이 물으면 충분히 설명, deliverable purity, 평이한 문장 등)은 한 글자도 바꾸지 않았다. 확인은 `diff ~/.claude/output-styles/attention-kind.md output-styles/attention-kind-cards.md`로 할 수 있고, 원본 쪽에서 사라진 줄은 머리말 2줄과 위 첫 블릿 1줄뿐이다.

## 이 저장소의 라이선스

파생 파일과 이 저장소의 문서는 원본과 같은 AGPL-3.0을 따른다. 전문은 `LICENSE`에 있다.
