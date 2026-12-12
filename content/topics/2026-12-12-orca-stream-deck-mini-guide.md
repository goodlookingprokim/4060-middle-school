---
title: "2026년 12월 12일(토) Orca와 Stream Deck Mini를 처음 연결하는 법"
description: "Orca의 작업 창과 Stream Deck Mini 버튼을 처음 연결하는 과정을, 실물 기기 없이 확인하는 방법부터 Attention 버튼과 첫 작업 창 지정까지 차근차근 안내합니다."
tags:
  - "orca"
  - "stream-deck"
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
  <p><strong>버튼을 누르면 원하는 작업 창으로 바로 가고, Attention 숫자가 뜨면 확인이 필요한 작업을 찾을 수 있습니다.</strong></p>
  <p>처음에는 실물 Mini 없이 두 앱이 연결됐는지 확인하고, 기기를 연결한 뒤 작업 창 하나만 지정해도 충분합니다. 이 글은 설치·프로필·연결 확인·첫 버튼 지정 순서를 한 번에 따라가도록 정리했습니다.</p>
</div>

# 2026년 12월 12일(토) Orca와 Stream Deck Mini를 처음 연결하는 법


<strong>Mac · Apple Silicon 기준</strong>　|　Agent Deck for Orca 1.1.0　|　2026년 12월 12일

> 수업 자료를 만들면서 회의록도 정리하고 있다고 해 볼까요? 어느 작업이 내 답을 기다리는지 확인하려고 창을 계속 바꿀 필요가 없습니다. <strong>Attention</strong> 버튼에 숫자가 뜨면 눌러서 해당 작업으로 이동할 수 있습니다. 오늘은 이 기능을 준비하고, 원하는 작업 창으로 바로 가는 버튼 하나를 만들어 봅니다.

## 지금 어디서 시작하면 될까요?

| 지금 내 상황 | 먼저 할 일 |
|---|---|
| 이미 설정한 이 Mac을 쓰고 있어요 | <strong>1장</strong>에서 현재 화면을 확인하세요. 설치를 반복할 필요가 없습니다. |
| 새 Mac에 처음 설치해요 | <strong>2장</strong>에서 준비물을 확인하고 <strong>3~4장</strong>을 따라 하세요. |
| 실물 Mini가 아직 없어요 | <strong>5장</strong>에서 앱끼리 연결됐는지 확인하세요. |
| Mini를 연결했어요 | <strong>6장</strong>에서 왼쪽 위 버튼에 작업 창 하나를 연결하세요. |
| 경고 문구가 떠요 | <strong>8장</strong>에서 화면과 같은 문구를 찾으세요. |

## 1. 먼저 버튼이 무엇을 하는지 알아보기

교실에서 학생 네 명이 각각 다른 과제를 한다고 상상해 보세요. 선생님 책상 위에는 학생별 이름표 네 개와 손든 학생 수를 알려 주는 표시등 하나가 있습니다.

- <strong>작업 창(Pane)</strong>은 학생 한 명의 책상입니다. Orca에서 프로그램이나 AI 에이전트가 일하는 개별 터미널 영역을 말합니다.
- <strong>Pane slot</strong>은 책상으로 가는 이름표입니다. 어느 창을 연결할지 정하면, 그 버튼에 작업 상태가 뜹니다.
- <strong>Attention</strong>은 손든 학생 수를 알려 주는 표시등입니다. 누르면 확인이 필요한 창으로 이동합니다.
- <strong>프로필(Profile)</strong>은 이름표와 표시등을 어디에 둘지 정한 버튼 배치표입니다.

여기서 중요한 점이 하나 있습니다. <strong>Attention에 2가 뜬다고 두 작업을 자동으로 처리해 주지는 않습니다.</strong> 버튼은 해당 창을 찾아 줍니다. 내용을 읽고 답하거나 승인하는 일은 사용자가 합니다.

### 이 Mac에서 보이는 첫 화면

Stream Deck 앱 왼쪽 위에서 기기를 <strong>Stream Deck Mini</strong>로, 그 아래 프로필을 <strong>Orca Mini · Apple Silicon</strong>으로 선택합니다. 기존 <strong>OpenBot</strong>과는 별개입니다. 앱에서 각 키를 클릭하면 설정을 살펴볼 수 있습니다.

| Mini의 위치 | 왼쪽 | 가운데 | 오른쪽 |
|---|---|---|---|
| 윗줄 | ① Orca 실행 | ② 전체 검색 | ③ 파일 |
| 아랫줄 | ④ 덱 패널 | ⑤ Attention | ⑥ 작업 창 → |

| 버튼 | 눌렀을 때 하는 일 | 손으로 직접 해 보는 방법 |
|---|---|---|
| ① Orca | Orca를 실행하거나 앞으로 가져옵니다. | 응용 프로그램에서 Orca를 엽니다. |
| ② 전체 검색 | Orca에서 봇, 채팅, 작업 공간, 명령을 찾습니다. | Orca에서 `⌘ K`를 누릅니다. |
| ③ 파일 | 파일 사이드바를 엽니다. | Orca에서 `⌘ ⇧ E`를 누릅니다. |
| ④ 덱 패널 | Agent Deck 패널 전환을 요청합니다. 연결 상태에 따라 열리지 않을 수 있습니다. | Orca에서 `⌘ ⌥ K`를 누릅니다. |
| ⑤ Attention | 확인할 작업 수를 보여 주고, 누르면 해당 창으로 이동합니다. | 숫자와 함께 표시된 상태 단어를 읽어 보세요. |
| ⑥ 작업 창 | 작업 창을 배정하는 두 번째 페이지로 이동합니다. | Stream Deck 편집기에서 아래쪽 페이지 번호 `2`를 선택합니다. |

`⌘`는 Command, `⌥`는 Option, `⇧`는 Shift입니다. `⌘ ⌥ K`는 Command와 Option을 누른 채 K를 한 번 누른다는 뜻입니다.

> <strong>이 Mac의 확인 범위</strong>　Orca 1.4.304와 Stream Deck 7.6.1에서 양쪽 플러그인의 연결, 첫 화면의 실시간 표시, 저장된 두 페이지 구성을 확인했습니다. 실물 Mini는 연결하지 않았습니다. 2페이지의 네 자리는 원하는 창을 지정할 수 있도록 비워 두었습니다.

## 2. 설치할 것 세 가지 구별하기

학생이 손을 들었을 때 선생님 책상의 표시등을 켜려면 무엇이 필요할까요? 학생 쪽에서 신호를 보내고, 책상 쪽에서 신호를 받아야 합니다. Orca와 Stream Deck도 이렇게 신호를 주고받습니다. 각각의 앱에 이 기능을 더해 주는 작은 프로그램을 <strong>플러그인</strong>이라고 합니다.

| 구분 | 어디에 들어가나요? | 맡은 일 |
|---|---|---|
| Orca용 플러그인 | Orca의 Plugins | 작업 상태를 전달하고 창 전환을 돕습니다. |
| Stream Deck용 플러그인 | Elgato Stream Deck 앱 | 전달받은 상태를 키에 표시하고 버튼 입력을 처리합니다. |
| Mini용 프로필 | Stream Deck 앱의 프로필 목록 | 6개 키에 어떤 기능을 어떤 순서로 넣을지 정합니다. |

<strong>파일 이름 끝부분</strong>이 가장 좋은 단서입니다. `.streamDeckPlugin`은 기능을 설치하고, `.streamDeckProfile`은 버튼 배치를 가져옵니다. 둘을 바꿔서 사용할 수 없습니다.

### 새 Mac에서 준비하기

1. Apple 메뉴에서 <strong>이 Mac에 관하여</strong>를 열고 칩 이름을 확인합니다. Apple M 시리즈라면 다운로드할 때 <strong>Apple Silicon</strong> 또는 <strong>arm64</strong>를 선택합니다.
2. <a href="https://orca.dev/" target="_blank" rel="noopener noreferrer">Orca ↗</a>와 <a href="https://www.elgato.com/downloads" target="_blank" rel="noopener noreferrer">Elgato Stream Deck 앱 ↗</a>을 설치하고 두 앱을 실행합니다. 이 안내서의 개발자 권장 최소 환경은 macOS 13, Orca 1.4.248, Stream Deck 7.1입니다.
3. 새로 설치한 Orca에서는 <strong>Settings</strong>에서 `CLI`를 검색해 `orca` 명령 등록 상태를 확인합니다. 등록 옵션이 보이면 안내에 따라 등록합니다. CLI는 다른 프로그램이 Orca에 작업을 요청할 때 쓸 수 있는 통로입니다.
4. 기존 버튼을 쓰고 있다면 먼저 Stream Deck의 <strong>톱니바퀴 → Profiles → 아래쪽 화살표 → Backup All → Create Backup</strong>에서 백업합니다. 기존 프로필을 초기화할 필요는 없습니다.

<strong>버전 확인 팁</strong>　Mac 화면 맨 위의 앱 이름을 클릭하고 <strong>About(정보)</strong>을 열면 앱 버전을 확인할 수 있습니다. Orca 앱의 <strong>1.4.304</strong>와 Agent Deck의 <strong>1.1.0</strong>은 서로 다른 프로그램의 버전입니다. 같은 버전으로 맞출 대상은 양쪽에 설치하는 <strong>Agent Deck 플러그인 두 개</strong>입니다.

이 Mac에서는 두 앱과 Stream Deck 내장 Node.js가 모두 <strong>arm64</strong>임을 확인했습니다. 아래 실습을 위해 Intel용 프로그램이나 별도 Node.js, tmux를 설치할 필요는 없습니다.

## 3. 양쪽 플러그인 설치하기

### 3-1. Orca에 작업 상태를 전달하는 기능 넣기

1. <a href="https://orca.dev/plugins/1am/orca-agent-deck" target="_blank" rel="noopener noreferrer">Orca 플러그인 목록의 Agent Deck for Orca ↗</a>를 엽니다.
2. 개발자가 <strong>1am</strong>인지 확인한 뒤 <strong>Open in Orca</strong>를 누릅니다. 브라우저가 Orca를 열지 물어보면 대상 앱을 확인합니다.
3. Orca에 표시되는 설치 화면에서 이름, 버전, 접근 권한을 읽습니다. 설치에 동의하면 설치를 진행합니다.
4. Orca의 <strong>Settings → Plugins</strong>에서 <strong>Agent Deck for Orca</strong>가 설치되어 있고 활성화되어 있는지 확인합니다.
5. Orca에서 `⌘ K`를 누르고 `Agent Deck`을 검색합니다. <strong>Agent Deck: Show status</strong>가 검색되면 Orca 쪽 명령이 등록된 것입니다.

> <strong>권한을 읽어야 하는 이유</strong>　Orca는 이 플러그인을 커뮤니티 제작, 미검토, 전체 접근 권한으로 표시합니다. 파일을 읽고 네트워크를 사용하거나 다른 프로그램을 실행할 수 있는 권한입니다. 개발자와 출처를 확인한 뒤 신뢰할 수 있을 때만 설치하세요.

<strong>Open in Orca가 작동하지 않을 때</strong>는 Orca의 <strong>Settings → Plugins → Install from Git</strong>을 엽니다. 아래 주소 한 줄을 붙여 넣고 같은 개발자와 권한을 확인합니다. 이미 설치했다면 이 방법을 추가로 실행할 필요가 없습니다.

`https://github.com/1am/orca-agent-deck`

### 3-2. Stream Deck 앱에 버튼 기능 넣기

1. <a href="https://github.com/1am/orca-agent-deck/releases/tag/v1.1.0" target="_blank" rel="noopener noreferrer">개발자의 1.1.0 배포 페이지 ↗</a>를 엽니다. 이 안내서와 동일한 버전입니다. 다른 버전을 사용 중이라면 <a href="https://github.com/1am/orca-agent-deck/releases" target="_blank" rel="noopener noreferrer">전체 배포 목록 ↗</a>에서 Orca 쪽과 맞는 버전을 찾습니다.
2. 페이지 아래 <strong>Assets</strong>를 펼칩니다. 파일이 여러 개여도 여기서는 <strong>`orca-agent-deck-1.1.0.streamDeckPlugin`</strong> 하나를 받습니다.
3. Finder의 <strong>다운로드</strong> 폴더에서 받은 파일을 더블클릭합니다.
4. Stream Deck 설치창에서 <strong>Agent Deck for Orca</strong>라는 이름을 확인하고 <strong>Install</strong>을 누릅니다.
5. Stream Deck 오른쪽 <strong>Keys</strong> 탭의 검색창에 `Agent Deck`을 입력합니다. <strong>Pane slot</strong>, <strong>Status</strong>, <strong>Attention</strong> 세 항목이 보이면 설치가 끝났습니다. 검색어를 지우면 전체 목록으로 돌아갑니다.

<strong>헷갈리기 쉬운 파일</strong>　`orca-agent-deck-orca-plugin-1.1.0.zip`은 Orca 쪽 오프라인 설치용입니다. 3-1을 끝냈다면 필요하지 않습니다. `Source code`도 일반 설치에는 쓰지 않습니다.

## 4. Mini에 두 페이지짜리 배치 불러오기

### 이미 만들어 둔 프로필 사용하기

1. <a href="https://chatgpt.com/library?file_id=libfile_fde3_f-820dcf59c05c81918f54ae084492c054&account_id=personal" target="_blank" rel="noopener noreferrer">Orca-Agent-Deck-Mini.streamDeckProfile ↗</a>을 내려받습니다. 이 링크는 파일을 저장한 계정에서 열 수 있습니다. 이 Mac에서는 Finder의 <strong>문서 → StreamDeck</strong> 폴더에도 같은 파일이 있습니다.
2. 파일을 더블클릭합니다. 압축을 풀거나 앱 설정 폴더 안에 직접 넣을 필요가 없습니다.
3. 기기를 묻는 창에서 <strong>Stream Deck Mini</strong>를 선택하고 <strong>Install</strong>을 누릅니다.
4. 앱 왼쪽 위 프로필 이름이 <strong>Orca Mini · Apple Silicon</strong>으로 바뀌었는지 확인합니다. 아래에 페이지 번호 <strong>1</strong>과 <strong>2</strong>가 보이면 두 페이지를 가져온 것입니다.

이 Mac은 예전에 Mini를 연결한 기록이 있어 실물이 없어도 기기 목록에서 Mini를 선택할 수 있었습니다. 처음 사용하는 Mac에서 Mini가 보이지 않으면 플러그인 설치와 상태 확인까지 진행하고, 기기를 연결한 뒤 해당 모델에 프로필을 가져오세요.

### 직접 만들어 보는 가장 작은 실습

프로필 파일을 받지 못했거나 버튼 두 개로 원리를 먼저 익히고 싶을 때 사용합니다.

1. Stream Deck 왼쪽 위 프로필 메뉴에서 <strong>New Profile</strong>을 선택해 빈 프로필을 만듭니다. 이름은 `Orca 연습`으로 정합니다.
2. 오른쪽 <strong>Agent Deck for Orca</strong>에서 <strong>Pane slot</strong>을 왼쪽 위 빈칸으로 끌어 놓습니다.
3. <strong>Attention</strong>을 오른쪽 아래 빈칸으로 끌어 놓습니다.
4. 왼쪽 위에 `+`가 보이면 작업 창을 담을 자리가 만들어졌습니다. 6장에서 이 자리에 작업 창을 연결합니다.

이 연습용 프로필은 한 페이지입니다. 아래에서 2페이지를 열라는 안내가 나오면 연습용 프로필의 왼쪽 위 키를 그대로 쓰면 됩니다.

## 5. 실물 기기 없이 연결 확인하기

<strong>오늘의 합격 기준은 두 앱이 서로를 알아보는 것입니다.</strong> 실물 버튼을 누르는 시험은 기기를 연결한 뒤 진행합니다.

1. Orca와 Stream Deck 앱을 둘 다 실행합니다.
2. Stream Deck에서 <strong>Orca Mini · Apple Silicon</strong>을 선택합니다. 첫 페이지 아래 가운데에 <strong>Attention</strong>이 표시되는지 봅니다. 확인할 일이 없으면 숫자가 보이지 않을 수도 있습니다.
3. Orca 오른쪽 사이드바에서 <strong>Agent Deck</strong> 아이콘을 클릭합니다. 기기가 없을 때는 단축키보다 이 아이콘으로 패널을 직접 여는 편이 확실합니다.
4. <strong>Refresh</strong>를 누르고 아래 표에서 같은 문구를 찾습니다.
5. 더 확인하려면 Orca에서 `⌘ K`를 누르고 `Agent Deck: Show status`를 검색해 실행합니다. 플러그인 연결과 장치 개수를 구분해서 읽습니다.

| 화면에서 읽은 문구 | 쉬운 뜻 | 다음 행동 |
|---|---|---|
| `Deck offline` 또는 `The Stream Deck plugin is not running.` | Orca가 Stream Deck 쪽 플러그인과 통신하지 못하고 있습니다. | Stream Deck 앱이 실행 중인지, 3-2의 세 동작이 보이는지 확인합니다. |
| `No Stream Deck` 또는 `The Stream Deck is not connected.` | 앱끼리 통신하지만, 작업 키를 표시할 연결 기기가 감지되지 않았습니다. | 실물이 없다면 여기까지 정상입니다. 연결 중이라면 Mini와 작업 창 페이지를 확인합니다. |
| `Update Agent Deck` | 두 플러그인의 버전을 확인해야 합니다. | Orca용과 Stream Deck용을 같은 배포 버전으로 맞춥니다. |
| `2 need you` | 확인이 필요한 작업이 두 개 있습니다. | Attention을 눌러 어떤 작업인지 살펴봅니다. |

<strong>직접 설명해 보기</strong>　“Stream Deck 앱은 켜져 있는데 왜 No Stream Deck일까요?”

학생 쪽과 선생님 책상 쪽에서 신호를 주고받을 준비는 끝났습니다. 다만 책상 위에 실제 버튼 기기가 아직 없거나, 지금 표시 중인 페이지에 작업 창 키가 없을 수 있습니다. 이때 플러그인을 반복해서 설치할 필요는 없습니다.

## 6. 실물 Mini를 연결한 뒤 첫 작업 창 지정하기

### 실습 목표

다른 창을 보고 있다가 <strong>왼쪽 위 키를 한 번 눌러 원래 작업 창으로 돌아오면 성공</strong>입니다. 처음부터 네 자리를 모두 채울 필요는 없습니다.

### 6-1. 연결할 작업 창 준비하기

Orca에서 연습용 작업 공간을 열고 <strong>터미널 탭</strong>을 하나 준비합니다. 터미널은 글자로 명령을 입력할 수 있는 창입니다. 이 실습에서는 명령을 입력하지 않아도 됩니다. 탭에 표시된 이름을 기억하세요. 예를 들어 `Terminal 1`입니다.

> <strong>‘회의박사’나 ‘총괄매니저’가 목록에 없어요.</strong> 이 버전은 주로 Orca 터미널 창을 버튼에 연결합니다. 왼쪽 Bots 목록의 일반 Home Chat은 선택 목록에 나타나지 않을 수 있습니다. 먼저 터미널 탭으로 연습하세요. 에이전트를 터미널에서 쓰려면 해당 에이전트가 지원하는 경우 새 작업을 시작할 때 <strong>Chat / CLI</strong>에서 <strong>CLI</strong>를 선택합니다. 기존 대화는 그대로 두세요.

### 6-2. 작업 창 페이지 열기

Mini를 Mac에 연결합니다. Stream Deck에서 <strong>Orca Mini · Apple Silicon</strong>을 고르고 첫 페이지 오른쪽 아래 <strong>작업 창 →</strong>을 누릅니다. 두 번째 페이지는 다음과 같습니다.

| Mini의 위치 | 왼쪽 | 가운데 | 오른쪽 |
|---|---|---|---|
| 윗줄 | ① 작업 창 | ② 작업 창 | ③ 홈으로 돌아가기 |
| 아랫줄 | ④ 작업 창 | ⑤ 작업 창 | ⑥ Attention |

<strong>왜 1, 2, 4, 5번일까요?</strong> 버튼 번호는 왼쪽 위부터 가로로 셉니다. 3번은 홈 버튼이므로 작업 창으로 쓰는 자리는 네 곳입니다.

### 6-3. ①번 키에 터미널 연결하기

가장 쉬운 방법은 <strong>Stream Deck 편집기에서 목록을 보고 고르는 것</strong>입니다.

1. Stream Deck 앱에서 두 번째 페이지의 왼쪽 위 <strong>①번 키</strong>를 클릭합니다.
2. 아래 설정 영역에서 <strong>Search</strong>와 <strong>Pane</strong>을 찾습니다. 오른쪽의 동작 검색창과 위치가 다릅니다.
3. <strong>Search</strong>에 `Terminal` 또는 앞에서 확인한 탭 이름 일부를 입력합니다.
4. <strong>Pane</strong> 목록에서 원하는 작업 공간의 `Terminal 1`을 선택합니다. 이름이 같으면 위에 표시된 프로젝트나 경로도 봅니다.
5. <strong>Pinned</strong>라는 안내가 보이는지 확인합니다. 이 키가 해당 창을 기억한다는 뜻입니다.

<strong>Orca 안에서 지정하는 방법</strong>도 있습니다. Mini에서 작업 창 페이지를 표시한 채 Orca에서 `⌘ ⌥ K`를 누릅니다. 오른쪽 패널에 키 배열이 나타나면 <strong>①번 → Search panes → 원하는 창</strong> 순으로 선택합니다. 현재 터미널을 연결하려면 그 창을 먼저 클릭한 뒤 <strong>Use the focused pane</strong>을 사용합니다. 실물의 Pane 키를 약 1초간 길게 눌러 지정 화면을 열 수도 있습니다.

### 6-4. 실제로 이동해 보기

1. Orca 오른쪽의 Agent Deck 지정 패널을 닫습니다. 패널에서 키를 고르는 중에는 버튼을 눌러도 연결 대상 선택으로 처리될 수 있습니다.
2. 다른 터미널 탭으로 이동합니다.
3. Mini의 <strong>①번 키를 짧게 한 번</strong> 누릅니다.
4. 처음 선택한 `Terminal 1`이 앞으로 오면 성공입니다.

잘못 연결했다면 Stream Deck 편집기에서 해당 키를 선택하고 <strong>Unassign</strong>을 누릅니다. Orca 패널에서는 같은 기능의 이름이 <strong>Unmap</strong>입니다. 버튼과 작업 창의 연결만 풀리며 작업 창은 그대로 남습니다. 같은 창을 다른 키에 다시 지정하면 기존 자리에서 새 자리로 옮겨갈 수 있습니다.

<strong>거꾸로 가르쳐 보기</strong>　친구에게 “버튼을 짧게 누를 때와 길게 누를 때는 뭐가 다를까?”라고 물어보세요. 직접 답할 때는 “지정 화면을 닫은 상태에서 짧게 누르면 그 창으로 가고, 길게 누르면 연결할 창을 고를 수 있어”라고 말하면 됩니다.

## 7. 수업 준비에 활용하기

아래는 네 개의 터미널 작업을 각각 열어 두었다고 가정한 <strong>배치 예시</strong>입니다. 프로필을 가져와도 이 작업들이 저절로 생성되지는 않습니다.

| 자리 | 연결할 작업 예시 | 언제 누르면 좋을까요? |
|---|---|---|
| ① | 수업 자료 만들기 | 수업 예제 생성이 끝났는지 볼 때 |
| ② | 데이터 분석 | 그래프를 만드는 코드가 멈췄을 때 |
| ④ | 회의록 초안 정리 | 정리한 내용에 답할 때 |
| ⑤ | 웹앱 테스트 | 테스트 결과를 확인할 때 |

### Attention 숫자를 읽는 요령

예를 들어 자료 만들기는 진행 중이고, 그래프 코드에 오류가 났으며, 회의록 작업이 질문을 보냈다고 해 봅시다. Attention이 <strong>2</strong>를 표시할 수 있습니다. 첫 번째로 누르면 오류가 난 창을 우선 보여 줍니다. 다시 누르면 다음으로 확인할 작업을 찾습니다.

- <strong>working</strong>은 작업 중이라는 뜻입니다. 기다려도 됩니다.
- <strong>needs you / asks you</strong>는 입력이나 답변을 기다린다는 뜻입니다. 창을 열고 내용을 읽습니다.
- <strong>error</strong>는 해당 작업에서 문제가 생겼다는 뜻입니다. 어떤 오류인지 그 창에서 확인합니다.
- <strong>done</strong>은 작업이 끝났다는 뜻입니다. 결과를 읽고 필요한 부분을 확인합니다.
- <strong>+N</strong>은 표시된 작업 중 현재 키에 연결되지 않은 작업 수입니다. 예를 들어 `2`와 `+2`가 함께 보이면 두 건 모두 키 바깥에 있다는 뜻입니다. 네 건으로 더하지 않습니다.

급한 작업이 없으면 Attention은 끝났지만 아직 읽지 않은 작업을 보여 줍니다. 새 소식도 없으면 최근 작업 창을 차례로 탐색합니다.

<strong>작은 글씨가 잘 안 보인다면</strong> Orca의 Agent Deck 패널에서 <strong>Theme</strong>를 바꿔 보세요. 기본 <strong>Graphite</strong>는 중요한 상태만 밝게 나타내고, <strong>Jewel</strong>은 상태별 색을 더 선명하게 보여 줍니다. Stream Deck에서 Pane 키를 선택하고 <strong>Appearance → High contrast</strong>를 켜면 글자와 배경의 대비가 커집니다.

## 8. 막힐 때 가장 먼저 확인할 것

| 증상 | 먼저 해 볼 일 |
|---|---|
| 프로필에 OpenBot 버튼만 보여요. | 왼쪽 위 기기 이름 바로 아래에서 <strong>Orca Mini · Apple Silicon</strong>을 선택합니다. |
| 앱에서 키를 클릭해도 작업이 실행되지 않아요. | 편집기 클릭은 보통 키 설정을 엽니다. 실물이 없으면 1장의 단축키로 Orca 동작부터 확인합니다. |
| ④ 덱 패널을 눌러도 열리지 않아요. | Mini에서 <strong>작업 창</strong> 페이지를 먼저 열고 Orca 오른쪽 <strong>Agent Deck</strong> 아이콘을 클릭합니다. 기기가 없을 때 단축키는 연결 안내만 표시할 수 있습니다. |
| Mini가 연결됐는데도 키 배열이 안 보여요. | 2페이지에 <strong>Pane slot</strong>이 있는지 확인하고 <strong>Refresh</strong>를 누릅니다. 첫 페이지에는 작업 창 키가 없습니다. |
| 키에 `+`만 떠요. | 연결 대상을 아직 지정하지 않은 자리입니다. 6-3에서 <strong>Pane</strong> 목록을 선택합니다. |
| `No panes found`가 떠요. | Orca에 터미널 탭을 하나 열고 검색어를 지웁니다. 다른 키를 선택했다가 원래 키를 다시 선택합니다. |
| 검색이나 파일 대신 다른 앱이 반응해요. | 먼저 Orca를 열고 완전히 뜬 뒤 다시 시도합니다. 이 프로필은 Orca 실행 요청 후 0.6초 뒤에 단축키를 보냅니다. |
| Attention이 빨간색이에요. | 표시 단어를 먼저 읽습니다. `errors`와 숫자가 보이면 해당 작업을 확인합니다. 연결 오류 문구라면 5장 표를 봅니다. |
| 약 1분마다 연결이 끊겼다가 돌아와요. | 이 Mac에서는 아래의 <strong>Status 키 주의사항</strong>을 먼저 확인합니다. |

### 이 Mac에서 Status 키를 뺀 이유

<strong>Status</strong>는 플러그인의 연결 상태를 점검하는 동작입니다. 이 Mac에서는 기존에 설치돼 있던 Intel용 `/usr/local/bin/tmux`를 Status가 점검할 때 플러그인이 약 1분 간격으로 재시작됐습니다. 최종 프로필에서는 두 페이지 모두 Status를 뺐고, 변경 직후 137초 동안 재연결 오류가 없었습니다.

기존 Intel용 파일은 그대로 남겨 두었습니다. 이 프로필을 쓰려고 해당 파일을 지우거나 Intel용 도구를 추가 설치할 필요는 없습니다. 상태 확인은 Orca의 <strong>Agent Deck: Show status</strong>를 사용하세요. 이 현상은 이 Mac에서 관찰한 사례입니다.

## 9. 마지막 1분 복습

아래 세 질문에 먼저 소리 내어 답해 보세요. 막힌 질문 하나만 해당 장으로 돌아가 다시 읽으면 됩니다.

1. 친구가 “프로필 파일을 열었는데 왜 버튼 기능이 없지?”라고 묻습니다. 무엇을 확인하라고 할까요?
2. “앱은 둘 다 켰는데 No Stream Deck이 보여요.” 무엇부터 살펴볼까요?
3. “①번 키에 회의록 작업을 연결했는데 눌러도 창이 안 바뀌어요.” 어떤 두 가지를 확인할까요?

<strong>답을 맞춰 봅시다.</strong>

1. 프로필은 배치표입니다. Orca와 Stream Deck 양쪽에 Agent Deck 플러그인이 설치돼 있는지 확인합니다.
2. 실물 기기 연결과 현재 페이지의 Pane slot을 확인합니다. 실물이 없다면 앱끼리 연결된 상태에서도 이 문구가 나올 수 있습니다.
3. ①번에 실제 터미널 창이 <strong>Pinned</strong>로 표시되는지 확인하고, 키 지정 패널을 닫은 뒤 실물 버튼을 짧게 누릅니다.

### 참고 자료

- <a href="https://orca.dev/plugins/1am/orca-agent-deck" target="_blank" rel="noopener noreferrer">Orca 플러그인 디렉터리 ↗</a>에서 개발자, 요구 버전, 권한, 설치 경로를 확인할 수 있습니다.
- <a href="https://github.com/1am/orca-agent-deck/releases/tag/v1.1.0" target="_blank" rel="noopener noreferrer">Agent Deck 1.1.0 배포 파일 ↗</a>과 <a href="https://github.com/1am/orca-agent-deck/blob/v1.1.0/docs/install.md" target="_blank" rel="noopener noreferrer">개발자 설치 안내 ↗</a>에서 두 플러그인의 설치 방법과 버전별 변경 사항을 확인할 수 있습니다.
- <a href="https://github.com/1am/orca-agent-deck/blob/v1.1.0/docs/known-issues.md" target="_blank" rel="noopener noreferrer">개발자가 정리한 알려진 제약 ↗</a>에는 일반 채팅과 터미널 창의 차이가 설명돼 있습니다.
- <a href="https://github.com/1am/orca-agent-deck/blob/v1.1.0/docs/troubleshooting.md" target="_blank" rel="noopener noreferrer">개발자 문제 해결 안내 ↗</a>와 <a href="https://help.elgato.com/hc/ko/articles/360048424432" target="_blank" rel="noopener noreferrer">Elgato 프로필 백업 및 복원 ↗</a>을 참고하세요.

버튼 배치와 단축키는 이 Mac에 적용한 <strong>Orca Mini · Apple Silicon</strong> 프로필을 기준으로 작성했습니다. 다른 프로필을 사용하면 각 버튼의 위치와 동작이 달라질 수 있습니다.
