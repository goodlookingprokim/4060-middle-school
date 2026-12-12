---
title: "2026년 12월 12일(토) 뮤즈 + Muse Code + Orca 초보자 가이드"
description: "터미널이 처음인 선생님도 macOS에서 Muse Code와 Orca를 설치하고, 안전하게 첫 AI 코딩 실습을 시작하도록 돕는 눈높이 안내서입니다."
tags:
  - "muse-code"
  - "orca"
  - "beginner-guide"
  - "macos"
created: "2026-12-12"
modified: "2026-12-12"
publish: true
cssclasses:
  - playbook
---
<div class="note-hero">
  <p class="kicker">BEGINNER FIELD GUIDE · 2026-12-12</p>
  <p><strong>처음에는 설치 명령과 한국어 부탁을 어디에 입력해야 하는지만 구분해도 충분합니다.</strong></p>
  <p>이 글은 Mac 터미널, Muse Code, Orca의 역할을 나누어 설명하고, 첫 성공 뒤에 퀴즈 페이지와 버그 수정까지 이어 가는 순서를 담았습니다. 계정·결제·권한은 화면에서 한 번 더 확인해 주세요.</p>
</div>

# 2026년 12월 12일(토) 뮤즈 + Muse Code + Orca 초보자 가이드


> 2026-12-12 (KST) · 터미널이 처음인 선생님을 위한 macOS 안내
> 화면 기준은 Apple Silicon Mac의 Orca 1.4.304와 Muse Code 1.4.28이에요.

## 처음이라면 이 순서로 따라 해요

1. <strong>Muse Code를 설치해요.</strong> `⌘+Space`로 <strong>터미널</strong>을 열고 아래 두 줄을 한 줄씩 실행해요. 첫 줄은 설치가 끝날 때까지 기다려요. 둘째 줄에서 `Muse Code`와 버전 숫자가 나오면 설치 성공이에요. 이미 버전이 나오면 첫 줄은 건너뛰세요.

   ```bash
   curl -fsSL https://dev.meta.ai/install.sh | bash
   muse --version
   ```

2. <strong>Orca에서 연습할 폴더를 열어요.</strong> Orca가 없다면 <a href="https://orca.dev/docs/install" target="_blank" rel="noopener noreferrer">설치 안내 ↗</a>에서 내 Mac에 맞는 버전을 설치해요. 이어서 6-1절대로 빈 폴더를 추가하고 워크스페이스를 열어요. 이 단계에는 Git이나 GitHub 계정이 필요 없어요.
3. <strong>Orca에서 Muse를 켜고 로그인해요.</strong> <strong>Settings → Agents → Muse</strong>에서 <strong>Permissions</strong>가 <strong>Use Muse’s own settings</strong>를 쓰는지 확인해요. 연습 워크스페이스를 열어 에이전트 목록에서 <strong>Muse</strong>를 선택해요. 터미널에 <strong>Log in with browser</strong>가 보이면 Enter를 눌러요. 브라우저에서 Meta 계정으로 로그인하고, 양쪽에 코드가 표시되면 같은 코드인지 확인한 뒤 승인해요. 요금 선택이 나오면 화면에서 청구 조건을 확인해요.
4. <strong>첫 답변을 확인해요.</strong> Orca의 Muse 터미널로 돌아와 “파일을 열거나 수정하지 말고, ‘Muse 연결 확인’이라고만 답해 줘.”라고 입력해요. 답변이 나오면 8장의 퀴즈 예시를 해 보세요. <strong>API error 402</strong>가 나오면 9장 Q4에서 Meta 계정의 청구 상태를 확인해요.

설치 명령은 Mac의 <strong>터미널</strong>에, 한국어로 하는 부탁은 <strong>Muse Code</strong>가 켜진 뒤 그 안에 입력해요. 어디에 써야 할지 헷갈리면 화면에 `Muse Code`가 떠 있는지 먼저 봐요. 막힌 문구가 있으면 9장 FAQ에서 찾아보세요. <strong>이미 Cursor에서 Muse Spark를 쓸 수 있다면</strong>, 7-4절에서 Orca의 Cursor 채팅을 여는 법과 추가 청구를 확인하는 법을 따라 해요.

---

## 0. 이 가이드로 할 수 있는 것

Orca는 작업대, Muse Code는 그 작업대에서 파일을 읽고 고치는 코딩 도우미예요. Muse Code 프로그램은 내 Mac에서 실행되고, 답변을 받으려면 인터넷과 Meta 인증이 필요해요.

<strong>이야기로 먼저 볼게요.</strong>
정보 교사 2년 차 <strong>민서 선생님</strong>(가상의 인물이에요)은 수업에 쓸 퀴즈 웹페이지를 만들고 싶어요. 코드는 아직 서툴러요. 그래서 이렇게 하기로 했어요.

1. 컴퓨터에 <strong>Muse Code</strong>와 <strong>Orca</strong>를 설치해요.
2. Orca에 빈 연습 폴더를 열어요.
3. <strong>Muse</strong>를 실행하고 Meta 계정으로 로그인해요.
4. 짧은 시험 질문이 잘 되면 “퀴즈 페이지 만들어 줘”라고 말해요.
5. 결과를 눈으로 확인하고, 마음에 들면 남기고, 아니면 버려요.

<strong>한 장 그림</strong>

```mermaid
flowchart LR
    A["1. Muse Code와 Orca 설치"] --> B["2. 빈 연습 폴더 열기"]
    B --> C["3. Orca에서 Muse 실행"]
    C --> D["4. Meta 로그인"]
    D --> E["5. 첫 답변 확인"]
```

뮤즈 앱은 일상 비서 서비스예요. 이 가이드에서 Orca에 추가하는 것은 내 작업 폴더에서 실행하는 <strong>Muse Code</strong>예요. 휴대폰 앱 설치나 별도 앱 가입 단계 없이 Muse Code에서 바로 인증을 시작할 수 있어요. 이용 조건은 Muse Code의 로그인 화면과 공식 문서에서 확인해요. <a href="https://dev.meta.ai/docs/muse-code/auth" target="_blank" rel="noopener noreferrer">Meta 인증과 요금 ↗</a>

<strong>스스로 설명해 보기 (0장)</strong>
- 뮤즈 앱과 Muse Code의 차이를 친구에게 한 문장으로 말해 보세요.
- Orca는 AI인가요, 아니면 AI가 일하는 책상인가요? (정답: 책상이에요. Orca 문서에도 "Orca는 모델이 아니다"라고 적혀 있어요.)

---

## 1. 준비물

| 준비물 | 설명 | 확인 방법 |
|---|---|---|
| 맥(Mac) | Orca는 macOS 13.4 이상이 필요해요. | 왼쪽 위 사과 아이콘 → <strong>이 Mac에 관하여</strong> |
| 인터넷 | 설치 파일을 내려받아요. | — |
| Meta 인증 | 처음에는 브라우저에서 Meta 계정으로 로그인하는 방법이 쉬워요. | 4-2절 참고 |
| (선택) Git | 파일을 별도로 복사해 실험하는 워크트리 예시에서 써요. | 3-5절 참고 |
| (선택) Python 3 | 8장의 버그 고치기 예시에서 써요. | 3장에서 확인해요 |
| (선택) Claude Code, Codex | 8장의 "세 에이전트 비교" 예시에서만 써요. 없어도 따라 할 수 있어요. | — |

<strong>내 맥이 어떤 칩인지 모르겠다면</strong>
사과 아이콘 → <strong>이 Mac에 관하여</strong>를 열어 보세요. <strong>칩</strong>에 Apple M으로 시작하는 이름이 나오면 Apple Silicon이고, <strong>프로세서</strong>에 Intel이 나오면 Intel이에요. Orca를 내려받을 때 맞는 버전을 골라요. 이 가이드의 실제 실행 확인은 Apple Silicon Mac에서 했어요.

---

## 2. 뮤즈 앱도 따로 써 보고 싶다면

이 장은 선택이에요. Orca에 Muse Code를 연결하려면 4장 또는 맨 위의 「처음이라면 이 순서로 따라 해요」를 따라가세요.

### 2-1. 가입 순서 (공식 도움말 기준)

Meta 고객 센터의 「Muse를 시작하는 방법」에 따르면 앱이나 웹에서 <strong>Meta 계정</strong>으로 연결해요. 계정이 없거나 기존 계정에 연결하고 싶지 않으면 Facebook·Instagram 계정을 쓰거나 <strong>이메일 주소·전화번호로 새로 만들 수 있어요.</strong>

1. 아래 둘 중 하나로 들어가요.
   - <strong>웹:</strong> 브라우저에서 <a href="https://muse.ai" target="_blank" rel="noopener noreferrer">muse.ai ↗</a>를 열고 "Log in or create an account"에서 시작해요.
   - <strong>앱:</strong> 앱스토어(아이폰) 또는 Google Play(안드로이드)에서 Muse를 검색해 설치해요. 앱 이름은 "Muse from Meta"라고 소개하는 글이 있지만, 공식 화면에서 직접 확인하지는 못했어요. [확인 필요]
2. Meta 계정으로 로그인하거나 새로 만들어요.
3. 화면 안내에 따라 처음 설정을 마쳐요.
4. 뮤즈에게 가볍게 말을 걸어 봐요. 예: "오늘 수업 준비 체크리스트를 만들어 줘."

### 2-2. 가입 전에 알아 둘 것

- <strong>나이:</strong> 뮤즈 약관에 따르면 만 18세 미만(또는 거주 국가의 성년 나이 미만)은 쓸 수 없어요. 나이를 가늠하려고 기술적 방법을 쓰고, 필요하면 신용카드 확인을 할 수 있다고 적혀 있어요. 학생 계정으로는 가입하면 안 돼요.
- <strong>이용 조건과 요금</strong>은 계정에 표시되는 가입 화면에서 확인해요. 학생은 계정의 이용 조건을 먼저 확인하고, 실습에서는 교사의 화면과 가상 자료를 써요.

### 2-3. 앱 가입과 Muse Code는 같은 문일까?

Muse Code에는 <strong>브라우저로 로그인</strong>과 <strong>API 키로 로그인</strong> 두 가지 방법이 있어요. Meta는 Muse Code의 요금 방식으로 사용량 결제와 월 구독을 안내해요. 내 계정의 무료 이용 가능 여부와 요금은 Muse Code 로그인 화면에서 확인해요. <a href="https://dev.meta.ai/docs/muse-code/auth" target="_blank" rel="noopener noreferrer">Meta 인증과 요금 ↗</a>

4장에서 결제 화면이 나오면 <strong>무엇에 얼마가 청구되는지</strong> 읽고 진행해요. 계정이나 결제 화면을 공유해야 할 때는 이메일, 결제 정보, 인증 코드를 가려요.

<strong>스스로 설명해 보기 (2장)</strong>
- 뮤즈를 쓰려면 어떤 계정이 필요한가요? (Meta 계정)
- 학생과 함께 한 계정으로 써도 될까요? (안 돼요. 18세 이상 본인 계정으로 써야 해요.)
- 요금표를 보고 "이 숫자가 맞다"고 말하려면 어디를 봐야 할까요? (내 가입 화면)

---

## 3. 터미널 기초, 아주 조금만

<strong>터미널이 뭔가요?</strong> 마우스 대신 글자로 컴퓨터에게 심부름을 시키는 창이에요. 식당에서 메뉴판을 손으로 가리키는 대신, 주방장에게 "된장찌개 하나요"라고 말로 주문하는 것과 비슷해요.

### 3-1. 터미널 열기
1. <strong>Command(⌘) + Space</strong>를 눌러요. (Spotlight 검색이 열려요.)
2. <strong>터미널</strong>이라고 입력하고 Enter를 눌러요.
3. 검은(또는 흰) 창이 열리면 성공이에요.

### 3-2. 꼭 쓰는 명령 네 개

```bash
pwd
ls
mkdir -p ~/muse-practice/quiz-app
cd ~/muse-practice/quiz-app
```

한 줄씩 풀어 볼게요.
- `pwd` : "지금 내가 어느 폴더에 있지?"를 물어봐요. 폴더 주소를 보여 줘요.
- `ls` : 지금 폴더 안에 뭐가 있는지 목록을 보여 줘요.
- `mkdir -p ~/muse-practice/quiz-app` : 새 폴더를 만들어요. `mkdir`는 폴더 만들기, `-p`는 중간 폴더가 없으면 같이 만들라는 뜻, `~`는 내 홈 폴더를 줄여 쓴 말이에요. 그러니까 "내 홈 아래에 `muse-practice` 폴더를 만들고 그 안에 `quiz-app` 폴더를 만들어라"예요.
- `cd ~/muse-practice/quiz-app` : 그 폴더로 들어가요. `cd`는 "이동해라(change directory)"예요.

<strong>팁:</strong> 글자를 다 치지 말고 앞부분만 치고 <strong>Tab 키</strong>를 누르면 자동으로 완성돼요.

### 3-3. 필요한 도구 확인 (한 줄씩 붙여넣어 보세요)

```bash
git --version
python3 --version
```

- `git --version` : git이 깔려 있는지 확인해요. 맥에서는 처음 실행하면 "개발자 도구를 설치하시겠습니까?" 같은 창이 뜨는 경우가 있어요. 그때는 <strong>설치</strong>를 누르고 끝날 때까지 기다리세요. [확인 필요] (맥의 일반적인 동작이라 이 가이드의 공식 확인 범위 밖이에요.)
- `python3 --version` : 파이썬 3 버전을 보여 줘요. 버전이 나오면 8장 예시 2를 그대로 따라 할 수 있어요.

### 3-4. Git 연습이 필요한 때

첫 대화나 퀴즈 하나 만들기만 하려면 6-1절의 <strong>일반 폴더</strong>로 충분해요. 버그 수정이나 여러 에이전트 결과를 비교하려면 3-5절에서 별도의 Git 연습 폴더를 준비해요.

### 3-5. 새 연습 폴더를 Git 저장소로 만들기

`quiz-git`은 이 실습용으로 비어 있는 새 폴더를 써요. 이미 같은 이름으로 연습한 적이 있다면 처음 두 줄에서 새 이름을 정하고, 이후에도 같은 이름을 사용해요.

```bash
mkdir -p "$HOME/muse-practice/quiz-git"
cd "$HOME/muse-practice/quiz-git"
git init -b main
git config user.name "Muse 연습"
git config user.email "muse-practice@example.invalid"
printf '%s\n' '# 퀴즈 연습' > README.md
git add README.md
git commit -m "처음 시작"
git branch --show-current
git log -1 --oneline
```

- `git init -b main`은 이 폴더에 Git 기록을 만들고 처음 가지 이름을 `main`으로 정해요.
- `git config` 두 줄은 <strong>이 연습 폴더에만</strong> 저장 기록의 이름과 이메일을 설정해요. 메일을 보내는 명령은 없어요.
- `printf … > README.md`는 “# 퀴즈 연습”이라는 글을 파일에 써요. 뒤의 `git add README.md`는 그 파일을 저장할 목록에 올려요.
- `git commit -m "처음 시작"` : 목록을 한 번 저장해요. `-m` 뒤는 저장 메모예요.
- `git branch --show-current`는 `main`을, `git log -1 --oneline`은 “처음 시작”이라는 첫 저장 기록을 보여 줘요. 6-2절에서 `main`을 고를 거예요.

워크트리는 Git에 저장한 한 시점에서 출발해요. 그래서 첫 커밋을 만든 뒤 새 워크트리를 열어요. 기록을 남기지 않은 파일은 새 워크트리에 기본으로 들어가지 않아요. <a href="https://orca.dev/docs/model/worktrees" target="_blank" rel="noopener noreferrer">Orca 워크트리 안내 ↗</a>

<strong>스스로 설명해 보기 (3장)</strong>
- `pwd`와 `ls`는 각각 무엇을 알려 주나요?
- `git commit`을 게임의 "세이브"에 비유해서 말해 보세요.

---

## 4. Muse Code 설치하고 로그인하기

<strong>한 줄로 말하면:</strong> 터미널에 `muse`라는 새 명령어를 심고, 그 명령어로 코딩 도우미를 불러내는 단계예요.

### 4-1. 설치

공식 문서(<a href="https://dev.meta.ai/docs/muse-code" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code ↗</a>)의 설치 명령이에요.

```bash
curl -fsSL https://dev.meta.ai/install.sh | bash
muse --version
```

- 첫 줄은 설치 프로그램을 내려받아 바로 실행해요.
  - `curl` : 인터넷 주소의 내용을 가져오는 도구예요.
  - `-fsSL` : 오류는 조용히 넘기지 않고(`f`), 진행 표시는 줄이되(`s`) 오류 메시지는 보이게(`S`), 주소가 다른 곳으로 옮겨졌으면 따라가라(`L`)는 옵션 묶음이에요.
  - `|` : 왼쪽 결과를 오른쪽 명령에게 넘겨요. 여기서는 내려받은 설치 글을 `bash`(명령을 실행하는 프로그램)에게 넘겨서 바로 실행해요.
- 설치 파일을 받는 데 몇 분 걸릴 수 있어요. 설치 완료 문구가 나오고 다시 명령을 입력할 수 있을 때 둘째 줄로 버전을 확인해요.

<strong>보안 한마디:</strong> 이런 "내려받아서 바로 실행" 명령은 <strong>주소가 공식 사이트(dev.meta.ai)인지</strong> 꼭 눈으로 확인하고 붙여넣으세요. 비슷하게 생긴 가짜 주소가 있을 수 있어요.

<strong>`muse: command not found`가 뜨면?</strong>
- 터미널 창을 닫고 새로 열어 `muse --version`을 다시 입력해요. 그래도 안 되면 아래 두 줄을 하나씩 실행해요.

  ```bash
  command -v muse
  "$HOME/.local/bin/muse" --version
  ```

  둘째 줄만 성공하면 설치는 되어 있고 터미널이 그 위치를 자동으로 찾지 못한 거예요. 7-2절대로 Orca에 전체 경로를 지정할 수 있어요. 둘째 줄에서도 파일이 없다고 나오면, 설치 명령에서 나온 오류를 확인한 뒤 다시 실행해요.

<strong>설치 중 `sha256sum: Bad CPU type in executable`이 뜨면?</strong> 아래 명령은 설치가 진행되는 동안에만 Mac 기본 도구를 찾아 쓰도록 해요. 이 Mac에서 이 방법으로 설치를 마쳤어요. 기존에 쓰는 터미널 설정은 따로 바꿀 필요 없어요.

```bash
curl -fsSL https://dev.meta.ai/install.sh | env PATH="$HOME/.local/bin:/usr/bin:/bin:/usr/sbin:/sbin" MUSE_NO_MODIFY_PATH=1 /bin/bash
"$HOME/.local/bin/muse" --version
```

참고로 2026-12-08자 변경 기록에는 1.4.28 버전이 올라와 있어요. 내 화면의 버전과 달라도 당황하지 마세요.

### 4-2. 첫 실행과 로그인

```bash
mkdir -p "$HOME/muse-practice/quiz-app"
cd ~/muse-practice/quiz-app
muse
```

Mac 터미널에서 바로 실행해 보는 방법이에요. Orca에서 이미 Muse를 켰다면 같은 터미널 창을 또 띄울 필요 없이 보이는 로그인 절차를 이어가요. 인증을 완료한 계정이라면 로그인 선택이 생략될 수 있어요.

<strong>질문 1. "이 폴더를 믿으시겠어요?"</strong>
이 확인이 나타나면 내가 방금 만든 연습 폴더인지 먼저 확인해요. 허용하면 폴더에 있는 스킬이나 규칙 등을 불러올 수 있어요. 남이 준 폴더는 그 안의 자동 실행 설정을 살핀 뒤 결정해요. Orca가 이 확인을 건너뛸 수 있으니 7-1절도 함께 봐요.

<strong>질문 2. "어떻게 로그인할까요?"</strong>
- <strong>브라우저로 로그인.</strong> <strong>Log in with browser</strong>를 선택하고 Enter를 눌러요. 브라우저가 자동으로 열리지 않으면 터미널에 나온 로그인 주소를 브라우저에 직접 열어요. 양쪽에 표시된 확인 코드가 일치하는지 보고, 내가 사용할 Meta 계정으로 승인해요. 코드와 로그인 주소는 다른 사람에게 보내지 않아요. <strong>Waiting for approval…</strong>이 오래 계속된다면 브라우저에서 승인까지 끝냈는지 확인해요. 링크나 코드가 만료됐다면 Orca에서 Muse의 로그인 절차를 다시 시작해요.
- <strong>API 키 붙여넣기:</strong> 키를 직접 붙여넣어요. 자동화(CI)에는 환경 변수 `META_API_KEY`를 써요. 키는 비밀번호와 같아서 <strong>채팅·문서·깃허브에 올리면 안 돼요.</strong>

나중에 로그인 방법을 바꾸려면 Muse 화면에서 `/login`을 입력해요. 로그아웃하려면 일반 터미널에서 `muse logout`을 실행해요. 터미널 환경에 직접 설정한 `META_API_KEY`가 있다면 별도로 해제해요.

> 로그인 중 결제·카드 등록 화면이 나오면 내 계정에 표시된 요금과 청구 조건부터 확인해요.
> 또한 API 키가 있으면 브라우저 로그인 기록보다 <strong>API 키가 항상 먼저</strong> 쓰여요. 환경 변수에 예전 키가 남아 있으면 의도와 다르게 청구될 수 있으니 기억해 두세요.

### 4-3. 첫 대화

처음에는 파일을 건드리지 않는 질문으로 시작해요.

```text
파일을 열거나 수정하지 말고, ‘Muse 연결 확인’이라고만 답해 줘.
```

답변으로 “Muse 연결 확인”이 나오면 모델 응답까지 작동한 거예요. 빈 폴더에서도 할 수 있어요. <strong>You are logged in</strong>은 계정 인증을 마쳤다는 뜻이에요. 그 뒤에 `402 Billing verification failed`가 나오면 9장 Q4를 봐요.

<strong>자주 쓰는 조작 (공식 문서의 "Working with the agent")</strong>
- `/help` : 쓸 수 있는 슬래시 명령 목록을 보여 줘요. 모르겠으면 이것부터 쳐요.
- `Enter` : 에이전트가 일하는 도중에 내 말을 끼워 넣어요(방향 수정).
- `Alt+Enter` : 이번 일이 끝난 뒤 보낼 말로 줄 세워 둬요.
- `Esc` : 지금 하는 한 번의 일(턴)만 멈춰요. 뒤에서 도는 작업은 멈추지 않아요.
- `/stop` : 뒤에서 돌고 있는 작업(오래 걸리는 명령, 터미널)을 멈춰요. `Esc`는 지금 하는 한 번의 일만 멈추고 뒤에서 도는 작업은 그대로 둬요. 서브 에이전트는 `/stop`으로 한꺼번에 멈추지 않으니 `/tasks`에서 하나씩 관리해요.
- `/resume`, `/resume --last` : 지난 대화를 이어서 해요.
- `/plan` : 바로 고치지 않고 <strong>계획서를 먼저</strong> 쓰게 하고 내 승인을 기다려요.
- `/side` : 본 대화를 흐트러뜨리지 않고 곁가지 질문을 해요.

실행 중인 일이 없다면 Orca의 Muse 터미널 탭을 닫아 연습을 마쳐요. 다음에 같은 폴더에서 다시 열고 `/resume`으로 남아 있는 대화를 찾아요. <a href="https://dev.meta.ai/docs/muse-code/interactive" target="_blank" rel="noopener noreferrer">Meta 대화 조작 안내 ↗</a>

<strong>스스로 설명해 보기 (4장)</strong>
- "폴더를 믿는다"는 말은 무슨 뜻이고, 언제 믿지 않아야 할까요?
- API 키를 비밀번호에 비유하면 왜 채팅에 붙여넣으면 안 될까요?
- `Esc`와 `/stop`은 어떻게 다를까요? (`Esc`는 지금 하는 한 번의 일만 멈추고, 뒤에서 도는 작업은 `/stop`으로 멈춰요.)

---

## 5. Orca 설치하기

Orca는 AI 에이전트와 터미널을 한곳에서 여는 작업대예요. 같은 폴더에서 여러 에이전트를 열면 파일을 공유해요. 파일까지 따로 두고 싶을 때 6-2절의 워크트리를 만들어요.

Orca 공식 문서(<a href="https://orca.dev/docs/install" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/install ↗</a>)의 방법은 두 가지예요.

<strong>방법 A. 내려받기</strong>
1. <a href="https://orca.dev/docs/install" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/install ↗</a> 에서 <strong>macOS: Apple Silicon</strong> 또는 <strong>Intel</strong>을 골라 내려받아요. (1장의 칩 확인 결과대로 고르세요.)
2. 내려받은 파일을 열어 앱을 <strong>응용 프로그램</strong> 폴더로 옮겨요.
3. 처음 실행할 때 macOS가 "열겠습니까?" 하고 물어보면 확인하세요. 문서에 "서명과 공증이 되어 있고, 이런 확인은 정상"이라고 적혀 있어요.

<strong>방법 B. Homebrew (이미 Homebrew를 쓰는 분만)</strong>

```bash
brew install --cask stablyai/orca/orca
```

- `brew install --cask` : 맥 앱을 설치해요.
- `stablyai/orca/orca` : 설치할 앱의 <strong>전체 이름</strong>이에요. 문서에서 "그냥 `orca`라고만 치면 전혀 다른 앱(Plotly)이 설치된다"고 경고해요. 꼭 전체 이름을 쓰세요.

<strong>처음 실행하면</strong>
- Orca에서 작업할 폴더를 선택해요. macOS가 그 폴더에 대한 접근 권한을 묻는다면 표시된 위치를 확인해요.
- 다른 에이전트 설정을 가져오라는 화면이 나오면 건너뛸 수 있어요.
- 왼쪽 <strong>Projects</strong>에서 6장의 연습 폴더를 추가해요.

<strong>알아 둘 점:</strong> Orca는 모델이 아니에요. 그래서 Orca만 설치해서는 AI가 일하지 않아요. 에이전트(Muse Code 등)는 4장처럼 따로 설치해서 로그인해 둬야 해요.

<strong>스스로 설명해 보기 (5장)</strong>
- Orca와 Muse Code의 역할을 "작업대와 목수"로 나누어 설명해 보세요.

---

## 6. Orca에서 연습 폴더 열기

<strong>프로젝트</strong>는 자료를 모아 둔 폴더, <strong>워크스페이스</strong>는 그 자료로 작업하는 책상이에요. 일반 폴더 프로젝트 아래의 책상들은 같은 폴더를 써요. <strong>워크트리</strong>를 만들면 Git에 저장된 파일이 새 폴더에 따로 펼쳐져요. 새 수업 자료 하나를 만들 땐 6-1절, 원본과 떨어진 곳에서 실험할 땐 6-2절을 따라가요.

### 6-1. 첫 실습에는 일반 폴더

1. 터미널에서 `mkdir -p "$HOME/muse-practice/quiz-app"`를 실행해요. 처음에는 비어 있는 연습 폴더를 쓰세요.
2. Orca 왼쪽의 <strong>Projects → Add project</strong>를 열고 기존 폴더를 추가하는 항목을 골라요. 폴더 선택 창에서 `⌘+Shift+G`를 누른 뒤 `~/muse-practice/quiz-app`을 입력하면 바로 찾아갈 수 있어요.
3. 목록에서 추가된 프로젝트를 선택해요. 작업 화면을 열어야 한다면 <strong>New workspace</strong>를 눌러 그 프로젝트를 고르고, 이름을 <strong>Muse 첫 연습</strong>으로 적어요. 일반 폴더에서는 Git 가지를 선택할 필요가 없어요.
4. 연습 워크스페이스가 열리면 7장으로 가요. 탭 배치나 대화는 워크스페이스에 따로 열려도 파일은 같은 연습 폴더에 저장돼요. <a href="https://orca.dev/docs/model/worktrees" target="_blank" rel="noopener noreferrer">Orca의 폴더와 프로젝트 안내 ↗</a>

### 6-2. 버그 수정·결과 비교에는 Git 워크트리

1. 3-5절에서 첫 커밋을 만든 `~/muse-practice/quiz-git`을 <strong>Projects → Add project</strong>에서 Git 프로젝트로 추가해요.
2. 그 프로젝트 이름 옆의 <strong>+</strong> 또는 <strong>New workspace</strong>를 눌러요. 프로젝트가 여러 개라면 <strong>Project</strong>에서 `quiz-git`을 골라요.
3. 작업 이름을 `quiz-page`로 정해요. <strong>Branch from</strong>(출발할 가지)에서 로컬 <strong>main</strong>을 고른 뒤 만들어요. 이 실습에는 GitHub나 `origin/main`이 없어도 돼요.
4. 새 워크트리를 열고, 새 터미널에서 `pwd`와 `git branch --show-current`를 실행해요. 폴더가 원본 `quiz-git`과 구분되고 다른 가지 이름이 표시되면 분리된 작업 파일을 연 거예요. <a href="https://orca.dev/docs/model/worktrees" target="_blank" rel="noopener noreferrer">Orca 워크트리 만들기 ↗</a>

워크트리는 복사한 연습장처럼 원본과 파일을 나눠 줘요. 에이전트가 어디까지 읽거나 고칠 수 있는지는 7장의 권한으로 정해요.

<strong>스스로 설명해 보기 (6장)</strong>
- 워크트리를 "복사한 연습장"이라고 할 때, 원본 폴더는 어떤 상태로 남나요? (원본 폴더의 파일은 그대로 남아요.)
- worktree가 "보안 금고"가 아닌 이유를 한 문장으로 말해 보세요.

---

## 7. Orca에서 Muse 실행하기

### 7-1. Muse의 권한 확인

1. Orca에서 <strong>Settings → Agents</strong>를 열고 <strong>Muse</strong>의 상세 설정을 펼쳐요. Muse 스위치를 켜고 <strong>Command</strong>에 `muse`가 들어 있는지 확인해요.
2. Muse의 <strong>Permissions</strong>가 <strong>Use Muse’s own settings</strong>를 쓰게 해요. <strong>Same as all agents · Use Muse’s own settings</strong>라고 나오면 공통 설정을 따르는 중이고, 현재 적용되는 권한은 Muse 자체 설정이에요. <strong>Full access</strong>로 되어 있으면 Muse의 항목에서 <strong>Use Muse’s own settings</strong>를 골라요. Orca 문서나 다른 버전에서는 이 방식의 공통 설정을 <strong>Manual</strong>이라고 부르기도 해요.
3. <strong>Arguments</strong>에 `--yolo`, `--disable-approval`, `--disable-sandbox`처럼 보호 기능을 끄는 옵션이 들어 있다면 뜻을 확인하고 연습에서는 사용하지 않아요.
4. 이미 Muse의 권한 프로필을 설정했다면 그 선택이 다음 실행에도 이어져요. 첫 확인은 <strong>Read-only</strong>를 선택할 수 있고, 퀴즈처럼 파일을 만들 때는 <strong>Ask me</strong>를 쓰면 Muse가 승인이 필요한 동작을 물어요. 기본 <strong>Auto-review</strong>는 승인 요청을 자동 검토하고 필요할 때 사용자에게 물어요. <a href="https://dev.meta.ai/docs/muse-code/permissions" target="_blank" rel="noopener noreferrer">Meta 권한 안내 ↗</a>

Orca가 실행할 때 폴더 신뢰 확인을 건너뛸 수 있어요. 이 Mac의 첫 실행은 `--trust-workspace`를 붙여 시작했어요. 출처를 모르는 폴더라면 프로젝트 설정에서 신뢰 확인을 건너뛰는 옵션을 끄거나, 일반 터미널에서 해당 폴더로 이동해 `muse`를 켜고 확인해요. <a href="https://orca.dev/docs/agents/supported" target="_blank" rel="noopener noreferrer">Orca 지원 에이전트 ↗</a>

### 7-2. Muse Code 실행하기

1. 6-1절의 <strong>Muse 첫 연습</strong> 또는 6-2절의 워크트리를 열어요.
2. 워크스페이스 시작 화면에서 에이전트 <strong>Muse</strong>를 골라요. 기존 탭이 먼저 열린 경우 새 탭에서 에이전트 선택 화면을 찾아요.
3. <strong>Muse Code</strong>와 버전이 터미널에 표시돼요. <strong>Log in with browser</strong>가 보이면 그 자리에서 로그인해요. 같은 Mac 사용자 환경에 저장된 인증이 있으면 입력 칸으로 넘어가요.
4. 4-3절의 한 문장으로 답변이 나오는지 확인해요. 탭에서 시작 화면을 찾기 어렵다면 워크스페이스의 일반 터미널 탭을 열고 `muse`를 실행해도 돼요.

이 버전에서 Muse는 Orca 안의 <strong>터미널 탭</strong>에서 대화해요. 왼쪽 <strong>Bots</strong>에서 새 봇을 만드는 메뉴와는 별개의 기능이에요.

<strong>Orca가 Muse를 못 찾을 때</strong>
Orca가 "설치되지 않음"이라고 하면 터미널에서 이렇게 쳐 보세요.

```bash
command -v muse
printf '%s\n' "$HOME/.local/bin/muse"
```

- 첫 줄에서 경로가 나오면 그 경로를 써요. 첫 줄에 아무것도 안 나오고 4-1절의 전체 경로로는 버전이 나오면, 둘째 줄이 보여 준 경로를 써요.
- 그 주소를 <strong>Settings → Agents → Muse → Command</strong>에 붙여넣어요. <strong>Refresh</strong>가 보이면 눌러 목록을 갱신한 뒤 다시 Muse를 열어요.

### 7-3. Orca가 Muse와 함께 해 주는 일 (공식 문서 기준)

- 작업 상태를 사이드바에 보여 줘요(일하는 중 / 끝남 / 나를 기다림). `⌘+J`로 그 에이전트에게 바로 이동해요.
- 사용량, 훅, 지난 세션 이어 하기를 지원해요.
- 각 worktree는 자기만의 화면 배치를 기억해요.
- Orca의 Muse 연결은 공식 지원표에 macOS와 Linux로 안내돼요.

<strong>스스로 설명해 보기 (7장)</strong>
- `--yolo`를 쓰면 어떤 보호 기능이 꺼지나요? (승인과 샌드박스(실행 보호 기능)가 함께 꺼지고, 작업 폴더도 믿은 것으로 처리돼요.)
- Orca에서 Muse 자체 설정을 쓰도록 하면 어디에서 파일 수정 권한을 고르나요? (Muse Code의 권한 프로필에서 골라요.)

### 7-4. 이미 Cursor를 쓴다면 Orca에서 Muse Spark 열기

Orca에는 Muse 모델에 말을 거는 두 가지 길이 있어요. <strong>Muse Code 터미널</strong>에서 실행하면 Meta 계정의 청구 조건이 적용돼요. <strong>Cursor 채팅</strong>에서 Muse Spark를 고르면 Cursor 계정의 요금제와 사용 한도가 적용돼요. 앱 화면이 같아도 이용권은 각각 확인해요. <a href="https://dev.meta.ai/docs/muse-code/auth" target="_blank" rel="noopener noreferrer">Meta 인증과 요금 ↗</a> · <a href="https://orca.dev/docs/agents/cursor-cli" target="_blank" rel="noopener noreferrer">Orca의 Cursor 연결 안내 ↗</a>

1. Orca에서 연습 워크스페이스를 열고 새 탭에서 <strong>Cursor 채팅(Chat UI)</strong>을 선택해요. 로그인 안내가 뜨면 기존 Cursor 계정으로 로그인해요.
2. 입력 칸 아래의 모델 선택 메뉴에서 <strong>Muse Spark 1.3</strong>을 골라요. 예시 화면에는 <strong>Muse Spark 1.3 High, Cursor</strong>라고 표시돼요. 모델이 목록에 없으면 계정의 모델 사용 조건을 확인해요.
3. 추가 비용이 걱정되면 먼저 <a href="https://cursor.com/v2/usage" target="_blank" rel="noopener noreferrer">Cursor 사용량 ↗</a>의 <strong>Usage & Billing → Billing</strong>에서 <strong>Other Models</strong>의 남은 한도와 <strong>Allow additional usage</strong>가 꺼져 있는지 확인해요. 이 확인 방법은 기존 Cursor(지금 이름은 Grok Build) Pro 화면을 기준으로 해요.
4. 한도가 남아 있으면 “파일을 열거나 수정하지 말고, ‘연결 확인’이라고만 답해 줘.”라고 입력해요. 답변을 받은 뒤 <strong>Usage & Billing → Overview → Usage events</strong>에서 시간과 모델명이 일치하는 줄을 찾아요. 표의 시간은 UTC라서 한국 시간으로 보려면 9시간을 더해요. <strong>Usage type</strong>과 <strong>Cost</strong>에 모두 <strong>Included</strong>가 보이면 그 요청은 구독 한도에서 처리돼 별도 청구가 없어요.

<strong>추가 요금 없이 얼마나 쓸 수 있나요?</strong> 기존 Cursor Pro는 Muse Spark처럼 외부 회사가 만든 모델의 사용량을 <strong>Other Models</strong> 한도에서 차감해요. Pro 구독을 유지하고 <strong>Allow additional usage</strong>를 꺼 둔 상태라면, 남은 한도만큼 추가 요금 없이 쓸 수 있어요. 한도를 다 쓰면 갱신일까지 기다려요. Grok Build에 새로 가입해 'The X Subscription' 요금제를 쓰는 경우에는 Muse Spark 같은 외부 모델이 기본 사용량에 포함되지 않고, 미리 충전한 크레딧에서 따로 빠져나가요. 본인 계정 화면을 기준으로 확인해요. <a href="https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans" target="_blank" rel="noopener noreferrer">기존 Grok Build(옛 Cursor) 요금제 안내 ↗</a> · <a href="https://docs.grok.com/build/agents-window/models/muse-spark-1-3" target="_blank" rel="noopener noreferrer">Muse Spark 모델별 과금 안내 ↗</a>

> <strong>실제 확인 예시 · 2026-12-12</strong>  
> 한국 시간 오후 1시 1분의 `muse-spark-1.3-high` 요청은 11.8K 토큰을 사용했어요. 사용 유형과 비용 항목은 모두 <strong>Included</strong>였고 추가 요금은 없었어요. 점검한 계정은 <strong>Cursor Pro(월 US$20)</strong>였고, 당시 <strong>Other Models 1% 사용</strong>, <strong>On-demand $0.00</strong>, <strong>Allow additional usage 끔</strong>으로 표시됐어요. 화면의 다음 갱신일은 <strong>2027-01-01(UTC)</strong>이었어요. 이 숫자는 점검 시점의 예시예요.

---

## 8. 활용 예시

> 모든 예시는 가상의 수업 상황이에요. 학생 이름, 성적 같은 실제 개인정보는 <strong>절대 입력하지 마세요.</strong>

### 예시 1. 수업용 퀴즈 웹페이지 만들기

<strong>상황:</strong> 민서 선생님은 "파이썬 변수" 수업 마지막 5분에 쓸 4지선다 퀴즈 3문제를 만들고 싶어요.

<strong>1단계. 계획부터 받기 (`/plan`)</strong>
6-1절의 <strong>Muse 첫 연습</strong>에서 해 보세요. 6-2절을 이미 따라 했다면 `quiz-page` 워크트리를 써도 돼요. 파일을 만들 수 있도록 Muse의 권한 프로필을 <strong>Ask me</strong>로 확인한 뒤, 아래를 Muse 화면에 붙여넣어요.

```text
/plan 파이썬 변수 수업 마지막 5분에 쓸 퀴즈 웹페이지를 만들려고 해. 조건은 이래.
- 파일은 index.html 하나만 쓰고, 외부 라이브러리는 쓰지 마.
- 4지선다 3문제. 문제 내용은 가상의 예시로 네가 만들어 줘(변수, 문자열, 숫자의 차이).
- 보기를 누르면 맞았는지 바로 알려 주고, 마지막에 점수를 보여 줘.
- 글자는 크고 색 대비는 분명하게 해서 교실 뒤쪽에서도 보이게 해 줘.
- 코드를 쓰기 전에 어떤 순서로 만들지 계획부터 알려 줘.
```

- Meta 문서는 `/plan`을 계획을 먼저 제안하는 명령으로 안내해요. 내 환경에서 다른 `plan` 스킬을 사용한다는 안내가 뜨거나 명령이 없다면 첫 줄의 `/plan`만 빼고 같은 요청을 보내요. 계획만 보내고 내 확인을 기다리라는 마지막 조건은 남겨요.
- 조건을 문장으로 나눠 쓰면 AI가 오해할 일이 줄어요. 초보자일수록 "무엇을, 몇 개, 어떻게 보이게"를 적어 주세요.

<strong>기대하는 모습:</strong> 순서가 있는 계획이 나오고 "이대로 진행할까요?" 같은 확인을 기다려요. 계획이 마음에 들면 "좋아, 진행해 줘"라고 답하세요. 마음에 안 들면 "3번 문제는 쉽게 바꿔 줘"처럼 고쳐 달라고 해요.

<strong>2단계. 결과 확인</strong>
- Muse가 `index.html`을 만들면, 같은 워크스페이스에서 <strong>일반 터미널 탭</strong>을 하나 열고 아래를 입력해요.

```bash
pwd
ls
open index.html
```

- `pwd`로 연습 폴더에 있는지, `ls`로 `index.html`이 있는지 확인해요.
- `open index.html`은 맥에서 그 파일을 기본 브라우저로 열어요.
- 맞는 보기와 틀린 보기를 각각 눌러 보고, 세 문제를 끝까지 풀어 점수가 맞는지 확인해요.

<strong>3단계. 말로 고치기</strong>

```text
틀린 보기를 눌렀을 때는 왜 틀렸는지 한 줄 해설을 보여 줘. 마지막 화면에는 "다시 풀기" 버튼도 넣어 줘.
```

<strong>4단계. 바뀐 점 눈으로 확인</strong>
브라우저를 새로고침하고 한 번 더 풀어요. 틀린 보기의 해설과 <strong>다시 풀기</strong> 버튼을 확인해요. Git 워크트리를 썼다면 Orca의 <strong>diff 보기</strong>에서 수정한 파일을 확인하고, 보관할 결과는 커밋으로 남겨요. 일반 폴더에서 만들었다면 `index.html`은 처음 고른 연습 폴더에 저장돼 있어요.

<strong>무엇을 배웠나:</strong> "한 번에 완벽하게"가 아니라 "계획 → 만들기 → 눈으로 확인 → 한 줄씩 고치기"로 가면 초보자도 쉽게 결과물을 만들어요.

<strong>스스로 설명해 보기 (예시 1)</strong>
- `/plan`을 먼저 쓰면 어떤 점이 좋을까요? (엉뚱한 방향으로 한참 가기 전에 멈출 수 있어요.)
- 프롬프트에 "외부 라이브러리는 쓰지 마"를 넣은 이유는? (교실 인터넷이 약해도 파일 하나로 열리게 하려고요.)

---

### 예시 2. 버그 고치기

<strong>상황:</strong> 민서 선생님이 가상의 점수 평균을 내는 파이썬 파일을 받았는데 평균이 이상해요.

<strong>1단계. 일부러 버그 있는 파일 만들기</strong>

3-5절의 Git 연습을 마친 뒤, 원본 `quiz-git`의 `main`에서 해요. `cat`으로 시작해 마지막 `EOF`로 끝나는 덩어리는 통째로 붙여넣어요. 나머지는 한 줄씩 실행해요.

```bash
cd "$HOME/muse-practice/quiz-git"
cat > average.py << 'EOF'
scores = [80, 90, 100]

def average(values):
    total = 0
    for v in values:
        total = total + v
    return total / (len(values) + 1)

print("평균:", average(scores))
EOF
python3 average.py
git add average.py
git commit -m "평균 계산 파일 추가"
```

- `cat > average.py << 'EOF'` ... `EOF` : 두 `EOF` 사이의 글을 `average.py` 파일로 저장해요. 파일 내용을 직접 붙여넣는 방법이에요.
- 파이썬 코드는 이런 뜻이에요. `scores`는 점수 목록(80, 90, 100)이에요. `average`는 평균을 구하는 함수예요. `for` 반복문이 점수를 하나씩 `total`에 더하고, 마지막에 `total`을 개수로 나눠요. 그런데 마지막 줄이 개수에 <strong>1을 더해서</strong> 나눠요. 이게 일부러 넣은 버그예요.
- `python3 average.py` : 실행해 보면 평균이 <strong>67.5</strong>로 나와요. 정답은 <strong>90.0</strong>이에요.
- `git add`와 `git commit` : 이 파일을 기록에 남겨요. <strong>이 단계를 먼저 해야</strong> 다음에 만드는 worktree에 파일이 들어 있어요.

<strong>2단계. Orca에서 새 worktree 만들기</strong>
Git 프로젝트의 <strong>+</strong> 버튼 → 이름 `fix-average` → <strong>Branch from</strong>에서 로컬 `main` → 에이전트 <strong>Muse</strong>를 골라요.

<strong>3단계. 이렇게 부탁하기</strong>

```text
average.py를 실행하면 평균이 90이어야 하는데 67.5가 나와. 원인을 찾아서 고쳐 줘.
고친 뒤 실행해서 90.0이 나오는지 확인하고, 어떻게 고쳤는지 파이썬 초보자가 이해할 수 있게 한국어로 설명해 줘.
고치는 범위는 average.py 안으로만 해 줘.
```

<strong>기대하는 모습</strong>은 `len(values) + 1`을 `len(values)`로 바꾸고 평균이 <strong>90.0</strong>으로 나오는 거예요. 승인을 물으면 `python3 average.py`가 연습 파일을 실행하는지 읽고 <strong>이번만 허용</strong>을 선택해요. Orca의 `fix-average` 일반 터미널에서도 같은 명령을 직접 실행해 숫자를 확인해요.

<strong>4단계. 설명 점검</strong>
"왜 +1이 문제였나요?"를 AI에게 되물어 보세요. 그리고 <strong>내 말로</strong> 한 번 설명해 보세요. 설명이 막히면 막힌 부분을 그대로 AI에게 물어보면 돼요.

<strong>스스로 설명해 보기 (예시 2)</strong>
- 평균은 "더한 값 ÷ 개수"인데, 왜 개수에 1을 더하면 값이 작아질까요?
- "범위를 average.py 안으로만 해 줘"라고 쓴 이유는? (AI가 다른 파일을 마음대로 고치지 않게 하려고요.)

---

### 예시 3. `muse exec`로 한 번에 맡기기 (선택)

<strong>상황:</strong> 매번 Muse 창을 열지 않고 README 소개 문장 하나를 받고 싶어요. 이 예시는 3-5절에서 만든 Git 연습 폴더(`quiz-git`)에서 해요. 자동 실행(`muse exec`)은 Meta API 인증과 결제 설정이 되어 있어야 동작해요. 첫 대화와 퀴즈 실습은 이 예시를 건너뛰어도 할 수 있어요.

공식 문서의 `muse exec`는 <strong>프롬프트 하나를 끝까지 하고 종료</strong>하는 방식이에요.

```bash
cd "$HOME/muse-practice/quiz-git"
muse exec --disable-write --disable-shell --no-foreign-personal-context --max-model-steps 20 "README.md를 읽고, 초보 교사용 소개 문장 한 줄을 답변에만 적어 줘. 파일은 고치지 마."
git status --short
```

한 줄씩 볼게요.
- `muse exec` : 대화창 없이 한 번 실행해요.
- `--disable-write`와 `--disable-shell`은 각각 파일 쓰기와 터미널 명령 실행을 끄는 옵션이에요. 이 실습은 README를 읽어서 한 줄만 답하면 돼요.
- `--no-foreign-personal-context`는 이 실행에 다른 에이전트의 개인 규칙과 스킬을 가져오지 않도록 해요.
- `--max-model-steps 20` : AI가 일할 단계를 최대 20번으로 제한해요. 길을 잃고 계속 도는 일을 막아 줘요.
- 따옴표 안은 지시문이에요. "파일은 고치지 마"처럼 범위를 못 박아 두세요.
- `git status --short`는 바뀐 파일 목록을 보여 줘요. 실행 전부터 새로 바뀐 파일이 없었다면, 실행 뒤에도 빈 출력이 기대한 모습이에요.

<strong>알아 둘 점</strong>
- 명령이 끝나면 답변 한 줄의 내용과 Git 상태를 각각 확인해요.
- 긴 지시는 파일에 써서 `muse exec --prompt-file ./task.txt`로 넘길 수 있어요.
- 기계가 읽기 쉬운 출력이 필요하면 `--json`을 붙여요(한 줄에 하나씩 사건이 기록되는 JSONL 형식).
- <strong>`API error 402` 또는 `Billing verification failed`가 나오면</strong> 9장 Q4대로 해당 Meta 계정의 청구 상태를 확인해요. Orca에서 질문이 정상적으로 처리되는 계정이라면 따옴표 안의 부탁만 Muse 터미널에 입력해 대화형으로 실습할 수도 있어요. <a href="https://dev.meta.ai/docs/muse-code/extending" target="_blank" rel="noopener noreferrer">Meta 자동 실행 안내 ↗</a>, <a href="https://dev.meta.ai/docs/muse-code/auth" target="_blank" rel="noopener noreferrer">Meta 인증과 청구 ↗</a>

<strong>스스로 설명해 보기 (예시 3)</strong>
- 대화형(`muse`)과 한 번에 실행(`muse exec`)의 차이를 "식당에서 주문"과 "도시락 예약"에 비유해 보세요.
- 소개 문장만 받아 볼 때 파일 쓰기를 끈 이유를 한 문장으로 말해 보세요.

---

### 예시 4. 같은 일을 세 에이전트에게 맡겨 비교하기

<strong>상황:</strong> 퀴즈 페이지를 Muse, Claude Code, Codex 세 곳에 같은 문장으로 시키고 가장 마음에 드는 결과를 고르고 싶어요. Orca가 가장 잘하는 일이에요.

<strong>준비:</strong> Claude Code와 Codex가 이미 설치·로그인되어 있어야 해요. 하나만 있어도, 아예 없어도 괜찮아요. 아래 "대신하는 방법"을 보세요.

1. 6-2절처럼 같은 로컬 `main`에서 워크트리 세 개를 만들어요. 이름은 `quiz-a`, `quiz-b`, `quiz-c`로 정해요.
2. 각각 다른 에이전트를 골라요. `quiz-a`는 Muse Code, `quiz-b`는 Claude Code, `quiz-c`는 Codex예요.
3. <strong>세 곳에 같은 문장</strong>을 붙여넣어요. 예를 들면 예시 1의 프롬프트 중 `/plan`을 뺀 부분이에요. (`/plan` 같은 슬래시 명령은 에이전트마다 달라요.)
4. 사이드바 상태 표시를 보며 기다려요. 끝나면 각 worktree의 diff 화면을 열어서 비교해요.
5. <strong>Annotate AI Diff</strong>로 마음에 안 드는 줄에 메모를 달아 가장 가까운 에이전트에게 돌려보낼 수 있어요.
6. 선택한 결과를 커밋하고, 이후 원본에 반영할지 결정해요. 결과를 남기려면 워크트리를 치우기 전에 저장할 파일과 가지 이름을 먼저 확인해요.

<strong>대신하는 방법 (에이전트가 Muse뿐일 때):</strong> worktree 두 개에 Muse를 띄우고 한쪽에는 "문제를 카드 한 장씩 보여 줘", 다른 쪽에는 "문제를 한 화면에 목록으로 보여 줘"라고 다르게 시켜서 비교하세요. 같은 두뇌여도 지시에 따라 결과가 꽤 달라져요.

<strong>비교할 때 보면 좋은 기준</strong>
- 학생이 첫 화면에서 무엇을 눌러야 하는지 바로 보이나요? (시인성)
- 글자 크기와 색 대비로 뒤에 앉은 학생도 읽을 수 있나요? (가독성)
- 코드가 짧고 읽기 쉬운가요? 모르는 부분을 AI에게 설명해 달라고 했을 때 알아듣게 설명하나요?

각 에이전트에 별도의 요청이 들어가고 사용량은 서비스마다 따로 집계돼요. 작은 예시로 비교를 시작해요.

<strong>스스로 설명해 보기 (예시 4)</strong>
- "같은 문제를 세 번 풀게 하는 것"이 왜 한 번 맡기는 것보다 안전할 수 있을까요?

---

### 예시 5. 지난 작업 이어서 하기

<strong>상황:</strong> 어제 하던 퀴즈 페이지를 오늘 이어서 하고 싶어요.

<strong>방법 A. Orca에서 (쉬운 방법)</strong>
1. Orca 오른쪽 사이드바를 열고 <strong>Agents</strong> 탭으로 가요. 머리말이 "Agent Session History"예요.
2. 위쪽의 범위 버튼으로 보고 싶은 워크스페이스나 프로젝트를 골라요.
3. 검색창에 "퀴즈" 같은 글자를 쳐서 찾아요.
4. 찾은 세션에서 <strong>Resume</strong>을 눌러요. Orca가 같은 폴더에서 이어 하는 명령을 새 터미널에 실행해 줘요.

Orca는 Muse Code가 컴퓨터에 남긴 세션 기록을 읽어요. 목록에 안 보이면 <strong>Refresh Session History</strong>로 갱신하고, 터미널에서 시작했던 폴더가 현재 폴더와 같은지 확인해요. <a href="https://orca.dev/docs/agents/session-history" target="_blank" rel="noopener noreferrer">Orca 세션 기록 ↗</a>

<strong>방법 B. 터미널에서</strong>

```bash
muse resume
```

- 이전 대화를 골라 이어서 열어요.
- Muse 화면 안에서는 `/resume`으로 고르거나 `/resume --last`로 가장 최근 것을 이어요. 이 기능은 <strong>현재 작업 폴더 안의 기록</strong>만 보여 줘요.
- `/name 퀴즈-1차`처럼 이름을 붙여 두면 나중에 찾기 쉬워요.
- 중간에 갈림길에서 다른 방향을 시험해 보고 싶으면 `/fork`로 가지를 쳐요. 원래 대화는 그대로 남아요.

<strong>스스로 설명해 보기 (예시 5)</strong>
- 대화 기록이 컴퓨터에 남으면 좋은 점과, 조심할 점(비밀번호나 개인정보를 적지 않기)을 말해 보세요.

---

### 보너스. 일을 나눠 맡기는 서브 에이전트 (맛보기)

Muse Code에는 대장 에이전트가 <strong>자식 에이전트</strong>에게 일을 쪼개 주는 기능이 있어요. 공식 문서 기준으로 정리할게요.

- 한 번에 최대 <strong>8개</strong>까지 함께 일해요(기본값). 설정 파일의 `agents.execution_capacity`로 1~64 사이로 바꿀 수 있어요.
- 같은 파일을 동시에 고칠 위험이 있을 때는 자식에게 <strong>worktree 분리</strong>를 요청해요. 읽기만 하는 자식은 같은 폴더를 써도 돼요.
- `/subagents` : 일하는 자식과 끝난 자식을 보여 줘요. `/tasks` : 백그라운드 작업을 관리해요.
- 관찰자 에이전트(기억, 스킬, 목표 추적, 검증)가 기본으로 켜져 있고, 이들도 모델을 호출하므로 <strong>토큰 사용량이 늘어요.</strong>

처음에는 쓰지 않아도 돼요. 몇 번 써 보고 "이 일은 서로 안 겹치게 쪼갤 수 있겠다" 싶을 때 도전하세요.

---

## 9. 자주 막히는 곳 (FAQ)

<strong>Q1. `muse: command not found`</strong>
터미널을 닫고 다시 열어요. 그래도 안 되면 4-1절의 전체 경로로 버전을 확인해요. 전체 경로에서만 버전이 나오면 7-2절대로 Orca의 <strong>Command</strong>에 그 경로를 넣어요. 설치 중 `Bad CPU type in executable` 오류가 나왔다면 4-1절의 해당 명령을 써요.

<strong>Q2. Orca가 Muse Code를 "설치되지 않음"이라고 해요.</strong>
<strong>Settings → Agents → Muse</strong>에서 스위치가 켜져 있는지 보고, <strong>Command</strong>를 7-2절대로 확인해요. 터미널에서는 버전이 나오는데 Orca에서만 안 보이는 경우 전체 경로를 넣은 뒤 새 Muse 탭을 열어요.

<strong>Q3. Orca에서 worktree를 못 만든다고 해요.</strong>
Git 연습 폴더의 일반 터미널에서 `git log -1 --oneline`을 실행해 첫 커밋을 확인해요. <strong>Branch from</strong>에서 로컬 `main`을 골라요. 처음 한 번만 써 보는 목적이라면 6-1절의 일반 폴더로 바로 시작해도 돼요.

<strong>Q4. 로그인이 안 돼요 / 결제 화면이 나와요.</strong>
Orca에서 <strong>Log in with browser</strong>를 골랐는지 보고, 브라우저에 뜬 로그인이나 세션 승인을 마친 뒤 Orca 터미널로 돌아가요. 승인이 안 끝났다면 첫 질문도 전송되지 않아요. 계정에 요금 선택이 나오면 청구 조건부터 확인해요. 업무용 계정은 조직의 인증 방식을 따르세요. <a href="https://dev.meta.ai/docs/muse-code/auth" target="_blank" rel="noopener noreferrer">Meta 인증 안내 ↗</a>

<strong>`402 Billing verification failed`가 보이면</strong>, 로그인한 Meta 계정의 Model API 대시보드에서 해당 계정이나 팀의 <strong>Billing</strong> 상태를 확인해요. 로그인에 성공했어도 요청할 때 청구 확인이 실패할 수 있어요. 결제 상태가 해결된 뒤 Orca에서 짧은 질문을 다시 보내요. 같은 Orca에서 <strong>Cursor 채팅</strong>은 답하는 경우라면, 두 연결의 요금 확인 방법은 7-4절을 참고해요. <a href="https://dev.meta.ai/docs/error-handling" target="_blank" rel="noopener noreferrer">Meta의 오류 402 안내 ↗</a>

<strong>Q5. 한국에서 Muse Code를 쓸 수 있나요?</strong>
네, 쓸 수 있어요. Meta의 지역 정책에 한국은 사용 가능 지역으로 되어 있어요. 다만 가장 큰 모델인 Muse Wonder와 Muse Wonder Full은 한국에서 쓸 수 없어서, 한국 구독에는 이 두 모델이 빠져요. 로그인은 되는데 요청을 보낼 때 402나 청구 오류가 나면 지역 문제가 아니라 결제 설정 문제예요. Muse Code 구독이나 사용한 만큼 내는 결제를 설정해야 해요. 이 Mac에서도 첫 인사는 됐지만 이어진 요청에서 청구 오류가 났어요. 4-2절과 4-3절 순서로 확인하고, 자동 실행을 쓰려면 예시 3의 인증·결제 조건도 확인해요.

<strong>Q6. 윈도우 컴퓨터는요?</strong>
Muse Code 자체는 윈도우도 지원하지만 음성 입력과 세션 간 메시지는 안 돼요. 그리고 <strong>Orca 안에서 Muse Code는 맥과 리눅스만</strong> 지원한다고 적혀 있어요. 그래서 이 가이드는 맥만 다뤄요.

<strong>Q7. 대화가 너무 길어져 답이 이상해져요.</strong>
`/compact`로 앞부분을 요약해 공간을 확보하거나, `/new`로 새 대화를 시작하세요. 앞서 한 일은 파일에 남아 있어요.

<strong>Q8. AI가 엉뚱한 방향으로 가요.</strong>
`Esc`로 멈추고 방향을 다시 말해 주세요. 일하는 도중에 `Enter`로 의견을 끼워 넣을 수도 있어요.

<strong>Q9. Muse Code가 내 정보를 Meta로 보내나요?</strong>
Muse Code는 답변을 만들 때 모델에 요청을 보내요. 프롬프트와 읽도록 맡긴 자료에는 학생 정보가 들어가지 않게 해요. <strong>Discounted tokens</strong> 또는 <strong>Contributor mode</strong> 안내가 보이면, 입력 내용 등이 제품 개선에 사용될 수 있다는 뜻이에요. 이 모드를 끄면 계정의 사용 조건이 달라질 수 있으니, Meta 설정 문서에서 현재 계정에 적용되는 조건을 확인해요. <a href="https://dev.meta.ai/docs/muse-code/configuration" target="_blank" rel="noopener noreferrer">Meta 설정과 Contributor mode 안내 ↗</a>

<strong>Q10. 어제 대화가 이어지지 않아요.</strong>
작업했던 폴더와 지금 열린 워크스페이스의 폴더가 같은지 `pwd`로 확인해요. 폴더 이름을 바꾸거나 이동했다면 Orca에 표시된 옛 경로도 확인해요. 같은 폴더에서 Muse를 다시 연 뒤 `/resume`으로 지난 세션을 확인해요.

<strong>Q11. 기존 Claude·Codex 스킬을 불러오거나 같은 이름의 스킬이 있다는 안내가 떠요.</strong>
Muse가 이전 도구에 있던 개인 규칙이나 스킬을 읽을 때 나올 수 있어요. 입력 칸이 열리면 먼저 4-3절의 짧은 질문으로 답변을 확인해요. `plan`이 겹친다고 표시되면 예시 1에서 `/plan`을 빼고 계획을 문장으로 요청해요. Muse에서 어떤 개인 설정을 가져오는지는 `/settings`를 열어 살펴봐요.

---

## 10. 안전 수칙

1. <strong>연습은 Muse의 자체 권한을 써요.</strong> 7-1절에서 Muse의 <strong>Permissions</strong>를 확인해요. `--yolo`를 쓰면 승인과 실행 보호 기능이 함께 꺼져요.
2. <strong>worktree는 금고가 아니에요.</strong> 연습장은 분리해 주지만 컴퓨터의 다른 파일이나 인터넷까지 막아 주지는 않아요.
3. <strong>처음에는 직접 만든 연습 폴더에서 해요.</strong> 다른 사람이 준 폴더는 그 안의 스킬·규칙·자동 실행 설정을 살핀 뒤 신뢰 여부를 정해요.
4. <strong>비밀키(API 키, 비밀번호)는 코드·프롬프트·채팅에 붙여넣지 마세요.</strong> 환경 변수나 안전한 보관함을 쓰세요.
5. <strong>학생 개인정보는 넣지 마세요.</strong> 성적, 이름, 학번, 생활기록은 AI에게 보내는 글에 넣지 말고 가짜 데이터로 연습하세요. 설정에 따라 사용 기록이 Meta로 전송될 수 있어요(9장 Q9).
6. <strong>결과는 직접 확인해요.</strong> 퀴즈는 브라우저에서 풀어 보고, 파이썬은 직접 실행해서 숫자를 확인해요. 승인 창에서는 명령과 영향을 받는 파일을 확인한 뒤 필요한 동작만 허용해요.
7. <strong>자동화는 범위를 좁게 잡아요.</strong> 읽고 답하는 실습은 파일 쓰기와 터미널 실행을 끄고, `--max-model-steps`로 최대 단계를 정해요.

<strong>스스로 설명해 보기 (10장)</strong>
- "연습장은 되지만 금고는 아니다"를 한 문장으로 설명해 보세요.
- 위험한 명령 승인 창이 떴을 때 확인할 것 세 가지는? (무슨 명령인지, 어느 폴더에 영향을 주는지, 지우거나 보내는 일인지)

---

## 11. 확인한 출처와 날짜

2026-12-12(KST)에 확인했어요. 문서는 자주 바뀌니 이 날짜 이후에는 화면과 다를 수 있어요.

<strong>Muse Code (Meta 공식 개발자 문서)</strong>
- 개요·설치·첫 실행: <a href="https://dev.meta.ai/docs/muse-code" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code ↗</a>
- 인증과 요금: <a href="https://dev.meta.ai/docs/muse-code/auth" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code/auth ↗</a> (페이지 제목 "Authentication and billing")
- 에이전트와 일하기(슬래시 명령): <a href="https://dev.meta.ai/docs/muse-code/interactive" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code/interactive ↗</a>
- 권한과 안전: <a href="https://dev.meta.ai/docs/muse-code/permissions" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code/permissions ↗</a>
- 확장과 자동화(서브 에이전트, `muse exec`): <a href="https://dev.meta.ai/docs/muse-code/extending" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code/extending ↗</a>
- 설정과 컨텍스트: <a href="https://dev.meta.ai/docs/muse-code/configuration" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code/configuration ↗</a>
- 변경 기록: <a href="https://dev.meta.ai/docs/muse-code/changelog" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code/changelog ↗</a> (1.4.28, 2026-12-08)
- Muse Code 구독(한국에서는 Muse Wonder 제외): <a href="https://dev.meta.ai/docs/muse-code/subscriptions" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/docs/muse-code/subscriptions ↗</a>
- 지역별 이용 정책(2026-12-08 갱신): <a href="https://dev.meta.ai/legal/geographic-use-policy" target="_blank" rel="noopener noreferrer">https://dev.meta.ai/legal/geographic-use-policy ↗</a>

<strong>Orca (공식 문서)</strong>
- 소개: <a href="https://orca.dev/docs" target="_blank" rel="noopener noreferrer">https://orca.dev/docs ↗</a>
- 설치: <a href="https://orca.dev/docs/install" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/install ↗</a>
- 첫 세션: <a href="https://orca.dev/docs/first-session" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/first-session ↗</a>
- 지원 에이전트: <a href="https://orca.dev/docs/agents/supported" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/agents/supported ↗</a>
- Chat UI: <a href="https://orca.dev/docs/agents/native-chat" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/agents/native-chat ↗</a>
- Orca에서 Cursor 사용하기: <a href="https://orca.dev/docs/agents/cursor-cli" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/agents/cursor-cli ↗</a>
- 세션 기록: <a href="https://orca.dev/docs/agents/session-history" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/agents/session-history ↗</a>
- 워크트리와 폴더 워크스페이스: <a href="https://orca.dev/docs/model/worktrees" target="_blank" rel="noopener noreferrer">https://orca.dev/docs/model/worktrees ↗</a>

<strong>Cursor / Grok Build</strong>
- 기존 Cursor(현 Grok Build) Pro의 포함 한도와 초과 과금: <a href="https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans" target="_blank" rel="noopener noreferrer">https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans ↗</a>
- Muse Spark 1.3의 모델별 과금: <a href="https://docs.grok.com/build/agents-window/models/muse-spark-1-3" target="_blank" rel="noopener noreferrer">https://docs.grok.com/build/agents-window/models/muse-spark-1-3 ↗</a>

<strong>뮤즈 앱</strong>
- 시작 페이지: <a href="https://muse.ai" target="_blank" rel="noopener noreferrer">https://muse.ai ↗</a>
- Meta 고객 센터, Muse를 시작하는 방법: <a href="https://www.meta.com/ko-kr/help/superintelligence/1331373868832401/" target="_blank" rel="noopener noreferrer">https://www.meta.com/ko-kr/help/superintelligence/1331373868832401/ ↗</a>
- Meta 고객 센터, Muse 구독 안내: <a href="https://www.meta.com/ko-kr/help/subscriptions/1021145227643680/" target="_blank" rel="noopener noreferrer">https://www.meta.com/ko-kr/help/subscriptions/1021145227643680/ ↗</a>
- Muse 추가 서비스 약관(2026-11-17 시행): <a href="https://muse.ai/terms" target="_blank" rel="noopener noreferrer">https://muse.ai/terms ↗</a>
- 보안 설계 글(전용 클라우드 VM): <a href="https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse" target="_blank" rel="noopener noreferrer">https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse ↗</a>

<strong>공식 문서로 확인하지 않은 부분</strong>
맥 터미널 사용법(Spotlight, `pwd`, `cd` 등), git·python3 설치 방법, `curl` 옵션의 의미, `open` 명령, git의 기본 동작은 일반 상식을 바탕으로 썼어요. 위 문서로 직접 확인한 것이 아니에요.

---

## 부록. 내 화면에서 성공했는지 확인하기

| 화면에서 확인할 것 | 보이면 다음 단계로 |
|---|---|
| Mac 터미널에서 `Muse Code`와 버전 숫자가 나온다 | Orca에서 연습 워크스페이스를 열어요. |
| Orca의 에이전트 목록에서 <strong>Muse</strong>를 골라 터미널이 열린다 | 처음이면 Meta 로그인을 시작해요. |
| 첫 질문에 “Muse 연결 확인”이라고 답한다 | 원하는 활용 예시를 시작해요. |
| 브라우저에서 `index.html`을 열어 문제를 풀고 점수를 확인한다 | 퀴즈를 내 수업에 맞게 고쳐요. |

가이드를 점검한 Mac에서는 Muse 설치, Orca 목록 표시, 새 워크스페이스에서 실행, Meta 로그인과 `Hello!`에 대한 첫 답변까지 확인했어요. 이후 새 Orca 세션의 한국어 확인 질문과 `muse exec`에서 모두 `402 Billing verification failed`가 발생했어요. <strong>Cursor 채팅의 Muse Spark 한국어 응답</strong>과 <strong>Pro 한도에 포함된 사용 기록</strong>도 확인했어요(7-4절). Git 실습 명령은 임시 연습 폴더에서 실행해 워크트리 생성과 평균 `67.5 → 90.0`을 확인했어요.
