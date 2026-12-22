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

2026-12-15에 leekh4232가 아래와 같이 고쳤다(초안은 커밋 `96d7f20`, 2판은 그 다음 커밋들). 2026-12-22의 「본문 축약」 전까지는 나머지 줄이 원본과 같았다.

- 머리말의 `name`을 `Attention-kind-cards`로, `description`을 카드 스타일 설명으로 바꿨다
- 상류 주석 `<!-- body-start -->`와 버전 주석은 그대로 두고, 그 아래에 변경 사실·날짜·원본·라이선스를 밝히는 주석 한 줄을 더했다. 2판에서 이 주석에 「second draft」를, 색 점을 기본으로 켜면서 「color dots on by default」를 적었다
- 「Format for scanning」의 첫 블릿을 바꿨다. 원본은 요점을 `**→ Lead-in.** rest` 문단으로 쓰고 `-` 블릿을 쓰지 말라고 했다. 파생본은 요점마다 H3 제목(`### 상태: 짧은 결론`), 빈 줄, `-` 블릿 몸통을 두고, 카드 사이에 앞뒤 빈 줄이 있는 `---`를 두게 했다. 원본이 블릿을 막은 이유(터미널이 붙은 목록을 몰아 붙임)는 이 빈 줄과 구분선으로 막는다
- 「Format for scanning」 바로 뒤에 「Card layout」 절을 새로 넣었다. 2판의 하위 절은 Title, Body, List detail, Between cards, Reply shape, When to use a card, Long lines and wide characters, Color dots, HTML cards, only on request, Warnings stay in the card, Decisions and question tools, Not a choice interface다

### 2판에서 바꾼 것

2판은 커밋 `1af8f38`과 그 다음 커밋에 걸쳐 들어갔다.

- 카드 제목을 H3(`### 상태: 짧은 결론`)로 통일했다. `1af8f38`에서는 `→ **…**` 굵은 머리줄이었고, 주인 결정(2026-12-15)으로 H3로 바꿨다. 「Format for scanning」 첫 블릿도 H3 카드에 맞게 다시 썼다
- 제목과 블릿 사이 빈 줄, 카드 사이 `---`(앞뒤 빈 줄 필수), 깊은 설명의 `##` 주제 소제목을 정했다
- 제목은 상태 낱말과 짧은 명사형 결론으로 쓰고, 정확한 결론은 첫 블릿 문장으로 쓰게 했다. 끝난 것과 실패를 함께 쓰고, 불명확하면 「확인 필요」로 쓰게 했다
- 블릿은 짧은 완결 문장으로 쓰고, 꼬리표는 위험과 다음 두 가지로 줄였다. 블릿 문체를 한 답변 안에서 하나로 맞추게 했다
- 목록 상세도 세 단계(Brief, Standard, Detailed)를 넣고, 기본값을 본문 한 줄(`**List detail default: Standard.**`)에서만 정하게 했다
- 한 가지 답은 제목 없이 쓰고, 명령과 코드는 한 번만 쓰게 했다
- 질문 도구가 있으면 도구의 질문과 설명을 완결되게 쓰고 본문에서 다시 묻지 않게 했다. 긴 비교를 도구에 짧게 다시 적는 것만 반복 금지의 예외로 두고, 도구 흉내 금지는 유지했다
- 결정 비교를 대안당 카드 하나로, 글로 묻는 경우의 번호와 답하는 법 문장을 정했다. 권장은 확인된 사실에만 기대게 하고, 질문은 사실 하나만 묻게 했다
- 답변에서 이 레이아웃을 「카드」라고 부르지 않게 하고, 사용자 지침의 「카드」가 실제 선택 화면을 뜻하면 그 뜻이 우선한다고 적었다
- ANSI 코드·HTML·인라인 스타일·색을 내려는 코드 블록을 금지하고, 기본으로 꺼진 색 점 선택 규칙(🟢 🟡 🔴 ⚪, 섞이면 더 나쁜 색)을 넣었다
- 기본 출력은 언제나 Markdown이고, HTML은 사용자가 명시적으로 요청했을 때만 그 범위에서 쓰게 했다. 그때 적용하는 HTML 카드 규칙(같은 정보 구조, `<h3>` 제목, 모든 블릿의 점, 직각 모서리, 카드 사이 12px, 본문과 같은 글자 크기, 상태 색)을 넣었다

### 색 점 기본 켜기

주인 결정(2026-12-15)으로 `6475e81` 다음 커밋에서 색 점을 기본으로 켰다.

- 「Optional color dots」 절을 「Color dots」로 바꾸고, 기본값을 본문 한 줄(`**Color dots default: On.**`)에서만 정하게 했다. 이 줄을 `Off`로 고치면 꺼진다
- 상태가 있는 카드 제목마다 `### ` 바로 뒤에 색 점 하나를 둔다. 설명의 주제나 결정의 대안처럼 상태가 없는 제목에는 점을 두지 않는다
- 네 가지 뜻, 섞이면 더 나쁜 색, 블릿에 쓰지 않음, 상태 낱말을 함께 씀은 그대로다. 「Status is a word, not an icon」의 예외 문장에서 「optional」을 뺐다
- 「Format for scanning」 첫 블릿과 모양 예시의 제목에 색 점을 붙였다
- 요청한 HTML에서는 상태 색 표시(왼쪽 색 띠 등)가 색 점의 역할을 하므로 `<h3>`에 이모지 점을 다시 쓰지 않는다는 문장을 넣었다

### 끝맺는 줄 보완

그 다음 커밋에서 「Reply shape」의 「다음 행동이나 막힌 질문으로 답을 끝낸다」 문장을 고쳤다. 답변은 마지막 카드로 끝나고, 끝맺는 줄은 막힌 질문이나 첫 줄과 어느 카드의 다음 블릿에도 없는 다음 행동이 있을 때만 쓰며, 첫 줄의 결론을 끝에서 되풀이하지 않는다. 원본 「Big tasks」의 문장은 고치지 않았다.

### 첫 줄 뒤 구분선

2026-12-15, 주인 요청으로 `0c5b782` 다음 커밋에서 첫 줄과 첫 카드 사이에도 앞뒤 빈 줄이 있는 `---`를 두게 했다. 「Between cards」의 「No rule at the edges」에서 첫 줄과 첫 카드 사이를 빼고, 그 자리에 구분선을 두는 규칙과 위 빈 줄이 필요하다는 문장을 넣었다. 「Format for scanning」 첫 블릿과 모양 예시도 맞췄다. 카드가 없는 답변, 마지막 카드 뒤, `##` 주제 소제목 앞에는 여전히 두지 않으며 HTML 카드 규칙은 그대로다.

### 선택 카드 규칙

2026-12-16, 주인 요청으로 `b212176` 다음 커밋에서 주인의 확인이 필요한 상황에는 선택 카드를 쓰는 규칙을 명시했다.

- 「Card layout」 안, 「Decisions and question tools」 바로 앞에 「Choice cards for every confirmation」 절을 새로 넣었다. 확인·결정·승인은 모두 눌러서 고르는 선택 카드(질문 도구나 웹 선택 팝업)로 묻고, push·삭제 전 한 줄 확인도 포함하며, 질문을 글에만 적고 끝내지 않는다
- 선택 카드 안에 판단 근거(사실, 수치, 위험)를 적고, 권장안을 맨 앞에 두어 권장이라고 표시하며, 되돌릴 수 없는 선택지를 표시하게 했다
- Orca 앱 안(`ORCA_APP_VERSION` 또는 `ORCA_AGENT_SESSION_ID`가 있음)에서는 대화 안의 질문 도구를 쓰고 웹 팝업을 띄우지 않으며, 터미널에서는 필요하면 사용자 환경의 웹 팝업 스크립트(주인 환경은 `ask_choices.py`)를 쓰게 했다
- 취소, 창 닫기, 시간 초과, 무응답을 승인으로 보지 않고 기본값이나 권장안으로 대신 진행하지 않게 했다. 질문 도구도 팝업도 쓸 수 없을 때만 번호 선택지를 글로 보이는 기존 규칙은 그대로 두었다
- 「Decisions and question tools」 첫 블릿에서 「사용자 지침이 그 도구를 요구할 때」 조건을 빼고 새 절을 가리키게 했다. 「Reply shape」의 「카드」 낱말 규칙은 이 스타일의 「choice card」와 사용자 지침에서 실제 선택 화면을 뜻하는 「카드」가 그 화면을 가리킨다고 고쳤다. 레이아웃을 「카드」라고 부르지 않는 규칙과 「Not a choice interface」는 그대로다
- 파일 맨 위 변경 주석에 날짜 2026-12-16과 「choice cards for every confirmation」을 더했다

### 문서의 명사구 종결

2026-12-22, 주인 요청으로 `a6c9e8b` 다음 커밋에서 문서의 절 제목과 목록을 명사구로 끝내는 규칙을 넣었다.

- 「Files you write」의 둘째 블릿 뒤에 「End every heading and list item with a noun phrase」 블릿 하나를 더했다. 원본의 줄은 지우거나 고치지 않았다
- 수치·조건·경고·부정 표현을 빼지 않고, 까닭과 결론은 본문 문장으로 쓰게 했다
- 「Card layout」의 블릿 규칙과 모양 예시도 짧은 명사구로 바꿨다
- 파일 맨 위 변경 주석에 날짜와 「noun-phrase headings and lists in files」, 「noun-phrase card bullets」를 더했다

### 본문 축약

2026-12-22, 주인 요청으로 `c8c50f7` 다음 커밋에서 스타일 파일을 뜻은 그대로 두고 29,534바이트에서 14,414바이트로 줄였다. 원본에서 가져온 문장도 줄여 썼으므로, 이제 원본과 글자 그대로 같지 않다.

- 되풀이 문장 통합: 경고 보존, 수치 보존, 첫 줄 결론, 질문 방식, 블릿 모양
- 설명과 예시 축소: 규칙마다 붙은 까닭, 같은 뜻의 예문, 도입부의 비유
- 절 통합: 「Warnings stay in the card」는 「Body」로, 「Reply shape」는 「Between cards and reply shape」로, 「Decisions and question tools」는 「Choice cards for every confirmation」으로, 「Long lines and wide characters」와 「Not a choice interface」는 「What cards are made of」로 이동
- HTML 카드 절 축소: 요청했을 때만 쓰는 조건과 모양 수치만 유지
- 파일 맨 위 변경 주석 축소: 원본·작성자·라이선스·변경 날짜 유지, 자세한 목록은 이 파일로 일원화

축약 전 파일은 원본의 줄 가운데 머리말 2줄과 「Format for scanning」 첫 블릿 1줄만 바꾼 상태였다. 그 대조는 `c8c50f7`의 파일을 원본과 `diff`로 비교하면 볼 수 있다.

## 이 저장소의 라이선스

파생 파일과 이 저장소의 문서는 원본과 같은 AGPL-3.0을 따른다. 전문은 `LICENSE`에 있다.
