---
title: "2026년 12월 26일(토) 4060 미들스쿨 세미나 통합 강의 교안"
description: "오래된 iMac의 재활용부터 AI 협업, Blender MCP, 화면 조작 AI까지 4060 회원님 눈높이로 정리한 통합 세미나 교안입니다."
tags:
  - ai-agents
  - practical-guide
  - middle-school
  - mac
  - blender
created: "2026-12-26"
modified: "2026-12-29"
publish: true
cssclasses:
  - field-note
  - seminar-guide
---

# 4060 미들스쿨 세미나 통합 강의 교안

<p class="kicker">2026년 12월 26일(토) · 통합 강의 자료</p>

<div class="note-hero">
  <p><strong>오래된 컴퓨터를 다시 살리고, AI에게 일을 나누어 맡기고, 내 일에 맞는 도구를 연결하는 방법을 한 번에 살펴본 세미나 교안입니다.</strong></p>
  <p>전문 용어는 생활 속 비유로 풀고, 4060 회원님들이 자신의 일과 생활에 바로 대입해 볼 수 있도록 실제 사례와 시연 흐름을 중심으로 정리했습니다.</p>
<p><strong>부제: 14년 된 아이맥의 부활에서 Antigravity × Blender MCP, GPT-6.3 Astra, Skydive 생태계까지 — 비전공자 4060의 AI 실무 생산성 극대화</strong></p>
</div>

- <strong>일시</strong>: 2026년 12월 26일(토)
- <strong>대상</strong>: 4060 미들스쿨 회원님 (40~60대 이상, 비전공자 중심 — 각자의 고유 도메인에 AI를 바로 접목하려는 분)
- <strong>강의 방향</strong>:
  - 전문 용어는 생활 속 비유로 쉽게 풀어 설명
  - 실제 경험한 사례와 눈앞의 시연으로 최신 AI 흐름을 빠르게 이해
  - 듣는 데서 끝나지 않고 내 업무와 생활에 즉시 적용할 수 있는 실전 가이드 제시
- <strong>연동 자료</strong>:
  - 참고 블로그 원문: [2012년형 iMac, Catalina에서 Sequoia까지](https://goodlookingprokim.github.io/4060-middle-school/topics/2026-12-15-imac-catalina-sequoia-guide)
  - 3부(Blender MCP) 상세 발표 대본: `01_blender_mcp_머그컵목업_발표대본.md`
  - 3부(Blender MCP) 발표 슬라이드: `01_4060_blender_mcp_slides.html`
  - 3부 완성 목업 시안: `4060_mug_mockup_final.png` / `4060_mug_mockup_deepgreen.png` / `4060_mug_mockup.blend`

## 먼저 읽어둘 안내

이 글은 2026년 12월 26일 세미나에서 사용한 통합 강의 교안을, 블로그에서 읽기 편하도록 다듬어 옮긴 자료입니다. 원문의 흐름과 사례는 최대한 살렸습니다.

AI 서비스 이름, 모델 이름, 요금제, 운영체제 지원 범위와 설치 방법은 빠르게 바뀔 수 있습니다. 특히 3~5부의 도구 설명은 <strong>발표 당시의 기준과 시연 맥락</strong>으로 읽어 주세요. 실제 설치나 결제, 권한 부여를 하기 전에는 해당 서비스의 공식 안내와 현재 버전을 다시 확인하시기 바랍니다. 화면 조작 권한이나 서버 연결처럼 되돌리기 어려운 작업은 반드시 사본과 백업을 먼저 준비하세요.

## 오늘 강의에서 가져갈 것

- 오래된 컴퓨터도 용도에 맞는 목표를 정하면 AI 작업을 돕는 보조 컴퓨터가 될 수 있습니다.
- AI를 한 명의 만능 도구로 보기보다, 기획·제작·검증을 나누어 맡기는 팀으로 생각하면 일이 선명해집니다.
- 최신 도구를 많이 아는 것보다 내 분야에서 좋은 결과가 무엇인지 판단하는 안목과 마지막 확인 습관이 더 중요합니다.


---

## 전체 강의 흐름 및 시간 배분 (1~5부 통합)

| 순서 | 주제 | 핵심 메시지 (한 줄 요약) | 압축 (60분) | 표준 (90분) | 심화 (120분) |
| :---: | :--- | :--- | :---: | :---: | :---: |
| <strong>오프닝</strong> | 오늘의 여정 + Herdr(`hc`) 쉬운 AI 협업 | “창을 닫아도 일하는 AI 팀 인터폰 `hc`”로 여는 멀티 에이전트 협업 맛보기 | 4분 | 6분 | 7분 |
| <strong>1부</strong> | 구형 아이맥의 부활 → 오르카 홈서버 + 슬랙(오르카 봇·Grok Build) 실전 | 14년 된 iMac을 되살려 ‘24시간 슬랙 AI 비서실’로 만들고 Grok Build까지 연결한 실화 | 16분 | 24분 | 31분 |
| <strong>2부</strong> | 구글 제미나이의 진화와 Antigravity의 부상 | 똑똑해진 두뇌(Gemini) + 직접 일하는 손발(Antigravity)이 만나 인기 폭발 | 9분 | 13분 | 18분 |
| <strong>3부</strong> | Antigravity × 공식 Blender MCP 실무 활용 | 말로 빚는 3D 제품 스튜디오 — 4060 머그컵 목업 제작 및 도메인 확장 | 14분 | 20분 | 28분 |
| <strong>4부</strong> | GPT-6.3 Astra & Persistent 모드(∞) | 밤새 스스로 검증하며 끝까지 완수하는 ‘장기 자율 추론’ 시대의 개막 | 6분 | 9분 | 12분 |
| <strong>5부</strong> | OpenAI Skydive & 대체·확장 서비스 6종 | 내 화면을 보고 말로 클릭하는 AI + 무료 오픈소스 대안·맥/안드로이드 확장 | 9분 | 13분 | 17분 |
| <strong>마무리</strong> | 핵심 정리 & Q&A | “안목은 4060이, 실행은 AI와 내 컴퓨터가!” | 2분 | 5분 | 7분 |

---

## 오프닝: 오늘 우리가 나눌 5가지 연결된 이야기

### 학습 목표
이 강의를 마친 회원님은 아래 5가지를 자신의 언어로 이해하고 실무에 적용할 실마리를 얻습니다.
1. <strong>자산의 재발견과 상시 비서실 구축</strong>: 오래되어 못 쓸 줄 알았던 구형 아이맥을 <strong>오르카(Orca) 홈서버</strong>로 되살리고, <strong>슬랙(Slack)에 오르카 봇과 Grok Build를 연결</strong>해 언제 어디서나 스마트폰 메신저로 일 시키는 구조 이해
2. <strong>최신 AI 흐름 파악</strong>: 최근 <strong>구글 제미나이(Gemini)</strong> 모델의 발전과 <strong>Antigravity</strong>가 왜 단순 챗봇을 넘어 실무 도구로 인기인지 이해
3. <strong>즉각적인 실무 활용</strong>: Antigravity에 <strong>공식 Blender MCP</strong>를 연결해 코딩 없이 말만으로 <strong>3D 제품 목업(머그컵)</strong>을 만들고, 각자의 도메인에 응용하는 방법
4. <strong>장기 자율 작업 이해</strong>: <strong>GPT-6.3 Astra의 Persistent 모드(∞)</strong>처럼 AI가 몇 시간씩 스스로 검증하며 복잡한 과제를 끝까지 처리하는 새로운 작업 방식 이해
5. <strong>화면 조작 AI 생태계 파악</strong>: <strong>OpenAI Skydive</strong>의 핵심 개념과, 고가 유료 플랜 없이도 써볼 수 있는 <strong>무료 오픈소스 대안 및 Mac·Android 확장 도구 6종</strong> 선택법

### 오프닝 멘트 포인트
> “AI 시대가 오니 ‘몇백만 원짜리 최신 컴퓨터를 또 사야 하나?’, ‘개발자들만 쓰는 어려운 도구 아닌가?’ 하고 망설이시는 분들이 많습니다.
> 오늘은 먼저 <strong>여러 AI에게 일을 나눠 맡기고 서로 협업하게 하는 아주 간단한 도구(Herdr `hc`)</strong>로 몸을 풀고, 책상 구석에서 잠들 뻔했던 <strong>14년 된 2012년형 아이맥을 살려내 AI 홈서버·슬랙 비서실로 쓰게 된 실화</strong>, <strong>구글 제미나이 기반 Antigravity와 Blender MCP 머그컵 목업 시연</strong>, 그리고 12월 최신 화제인 <strong>GPT-6.3 Astra 지속 추론(Persistent) 모드</strong>와 <strong>OpenAI Skydive 및 무료 대체 서비스 6종</strong>까지 한 번에 정리해 드리겠습니다.”

### 오프닝 워밍업: Herdr의 `hc` 명령어로 AI와 쉽게 협업하기 (3분)
- <strong>Herdr(`hc`)란? (4060 생활 비유)</strong>:
  - <strong>“AI 팀원들에게 각자 작업 방을 하나씩 주고, 창을 닫고 나가도 계속 일하게 두면서 인터폰으로 지시하고 결과만 받아보는 초경량 협업 도구”</strong>입니다.
  - 일반 터미널은 창을 닫으면 실행 중이던 AI도 멈추지만, `hc`(herdr-core) 위에 올려두면 백그라운드에서 계속 살아 있으며 현재 상태(작업 중 / 확인 대기 / 완료)를 한눈에 추적할 수 있습니다.
- <strong>딱 4가지만 알면 되는 쉬운 협업 흐름</strong>:
  1. <strong>옆방에 AI 팀원 띄워 일 맡기기 (`hc run --bg`)</strong>: 메인 작업을 하는 동안, 배경 방에 다른 AI(예: 교정·리뷰·조사 담당)를 띄워 동시에 분업 *(예: `hc run --bg --name review codex "이 문서 검토해 줘"`)*
  2. <strong>누가 일하고 있는지 한눈에 보기 (`hc ls`)</strong>: 지금 돌아가는 AI 방 목록과 진행 상태를 한 줄로 확인
  3. <strong>결과 받아보고 추가 지시하기 (`hc wait` · `hc read` · `hc send`)</strong>: 작업이 끝날 때까지 기다렸다가(`wait`), 결과 화면을 읽고(`read`), 인터폰처럼 추가 지시 전송(`send`)
  4. <strong>필요할 때 내가 직접 들어가기 (`hc attach`)</strong>: 언제든 사람이 직접 그 방에 들어가 키보드를 넘겨받아 확인·조율 *(나올 땐 `Ctrl+\`, 원격 서버의 방도 `--on` 옵션으로 똑같이 호출!)*
- <strong>비전공자 4060을 위한 핵심 꿀팁</strong>:
  - 명령어를 억지로 외우실 필요가 없습니다! `hc --skill`로 사용법을 넘겨주거나, 내 메인 AI에게 <strong>“Herdr `hc` 명령어로 옆방에 다른 AI 띄워서 이 원고 교차 검토 좀 시켜 줘”</strong>라고 한국어로 말하면, <strong>AI가 스스로 `hc` 명령어를 써서 다른 AI와 협업하고 결과만 정리해 보고</strong>해 줍니다.

#### [방금 전 5분 실전 테스트] Claude · Codex · Antigravity 3자 협업 사례
- <strong>테스트 개요</strong>: 2026년 12월 26일(약 5분 소요) · Herdr 탭 3개에 AI 3종을 나란히 띄워 <strong>‘명단을 섞어 고르게 모둠을 나누는 도구’</strong>(예: 10명 → 4명·3명·3명) 제작
- <strong>3인 1조 역할 분담</strong>:

| 역할 | 담당 AI | 맡은 일 |
| :---: | :--- | :--- |
| <strong>총괄 팀장</strong> | <strong>Claude Code</strong> | 공통 규칙서(`SPEC.md`) 작성, `hc`로 업무 배분, 최종 직접 실행 검증 |
| <strong>제작 담당</strong> | <strong>Codex</strong> | 모둠 나누기 프로그램 구현 + 상대방 테스트 교차 검토 및 보강 |
| <strong>검증 담당</strong> | <strong>Antigravity</strong> | 독립 테스트 코드 작성 + 상대방 구현 코드 교차 검토 |

- <strong>진행 과정과 가장 큰 수확</strong>:
  1. <strong>사전 정리</strong>: `hc ls --table`과 `hc read`로 각 탭 상태를 확인하고, 열려 있던 팝업·입력 잔여물을 `hc keys`로 깔끔히 정리.
  2. <strong>동시 분업</strong>: 공통 규칙 파일(`SPEC.md`)을 기준으로 <strong>담당 파일을 겹치지 않게 나눠</strong> 동시에 구현과 테스트 작성 *(서로의 코드를 보지 않게 해 같은 실수를 따라 하는 현상 방지)*.
  3. <strong>교차 검토의 힘</strong>: 1차 실행에서 <strong>19개 테스트가 모두 통과</strong>했지만, 서로 바꿔서 검토하자 Codex가 <strong>“나중에 코드가 고장 나도 기존 테스트가 잡지 못하는 빈틈 2건”</strong>을 추가로 발견!
  4. <strong>최종 완성</strong>: 규칙을 명확히 보강하고 검사 2건을 추가해 <strong>총 21개 테스트 완벽 통과</strong> *(일부러 고장 낸 코드도 100% 탐지 확인)*.
- <strong>실전에서 바로 써먹는 협업 원칙 4가지</strong>:
  - ① 공통 규칙은 파일(`SPEC.md`)로 공유 · ② 담당 파일 분리로 충돌 방지 · ③ 다른 AI 모델에게 교차 검토 맡기기 · ④ 승인 대기(`blocked`) 상태를 살피며 총괄이 직접 최종 검증
- <strong>회원님들이 바로 복사해 쓸 수 있는 ‘만능 협업 요청 한 줄’</strong>:
  > *“네가 총괄을 맡아 [할 일]을 진행해 줘. 구현은 Codex, 테스트는 Antigravity에 맡기고, 서로 교차 검토하게 한 뒤 네가 직접 검증해서 알려 줘.”*

---

# 1부. 오래된 맥의 부활 — 2012년형 iMac 오르카 홈서버와 슬랙(오르카 봇 · Grok Build) 연결 실전

- <strong>기반 사례</strong>: 4060미들스쿨 기록 — [2026년 12월 15일(화) 2012년형 iMac, Catalina에서 Sequoia까지](https://goodlookingprokim.github.io/4060-middle-school/topics/2026-12-15-imac-catalina-sequoia-guide)
- <strong>권장 시간</strong>: 24분 (표준 기준 — 업그레이드 사례 10분 + 오르카 홈서버·슬랙 봇 & Grok Build 연동·활용 사례 14분)

## 1-1. 이야기의 출발점: “업데이트가 없다고 나오는데, 버려야 할까요?”
- <strong>실제 장비 사양</strong>: 2012년 후반형 21.5인치 Intel iMac (`iMac13,1` · Intel Core i7 3.1GHz · RAM 16GB · Fusion Drive 1.12TB)
  - 2026년 기준으로 무려 <strong>14년 된 구형 컴퓨터</strong>

> <strong>실습 장비 선택 메모 (2027년 1월 15일)</strong>: Intel Mac용 ChatGPT 데스크톱 앱과 Codex CLI·IDE 확장의 공식 지원이 끝납니다. 기존 설치가 그날 바로 꺼지는 것은 아니므로 2012년형 iMac은 복원 사례로 그대로 두고, Codex 실시간 실습만 Apple silicon이 확인된 Mac에서 미리 진행하는 것을 권합니다. 일반 ChatGPT 대화는 브라우저에서도 계속할 수 있습니다. <a href="https://help.openai.com/en/articles/20001756-end-of-intel-mac-support-for-chatgpt-and-codex" target="_blank" rel="noopener">OpenAI 공식 안내</a> <span class="external-link-note">(외부 링크 · 새 창)</span>
- <strong>당면한 문제</strong>:
  - 최신 AI·작업용 앱을 설치하려 했더니 “더 최신 macOS가 필요합니다”라는 안내가 뜸.
  - Apple 공식 소프트웨어 업데이트를 눌렀더니 돌아온 답은 단 한 줄: <strong>`No new software available.` (더 이상 새 업데이트 없음)</strong>
  - 이 모델의 공식 지원 마지막 버전이 <strong>macOS Catalina (10.15.8)</strong>에서 멈춰 있었기 때문.
- <strong>4060 눈높이 생활 비유</strong>:
  - *“엔진(i7 CPU)과 트렁크(16GB 램, 1TB 저장공간)는 아직 쌩쌩한데, 제조사 공식 정기점검 기간이 끝났다는 이유만으로 새 내비게이션 앱을 못 깔고 차고에 세워둔 클래식카 같은 상태였습니다.”*

## 1-2. 비전공자도 기억할 ‘현명한 업그레이드 판단 3가지 질문’
무작정 남들이 좋다는 최신 버전을 깔면 실패합니다. 4060 실무 현장에서 똑같이 써먹을 수 있는 <strong>판단 프레임워크</strong>입니다.

| 질문 | 쉽게 풀어보기 | 2012 iMac 사례의 실제 판단 |
| :--- | :--- | :--- |
| <strong>1. 내 앱이 원하는 조건은?</strong> | 최소 OS 버전 + Intel CPU 지원 여부 확인 *(Apple Silicon 전용 앱은 OS를 올려도 실행 불가)* | Intel 지원 여부와 macOS 14~15 이상 조건 확인 |
| <strong>2. 공식 지원 끝은 어디인가?</strong> | `이 Mac에 관하여`에서 모델 확인 → 공식 경로가 되면 공식 경로 우선 | 공식 상한은 Catalina 10.15.8 → 비공식 대안(OCLP) 검토 |
| <strong>3. 내 장비에 맞는 현실적 목표는?</strong> | 무조건 제일 높은 숫자가 정답이 아님! 저장장치·그래픽 호환성 확인 | 더 최신인 <strong>Tahoe 26</strong>은 Fusion Drive 호환 이슈로 제외 → 가장 안정적인 <strong>macOS Sequoia 15.8.3</strong> + <strong>OCLP 2.5.1</strong> 선택 |

> <strong>안전 원칙(필수 강조)</strong>:
> Apple 공식 지원이 끝난 장비에 제3자 도구(OpenCore Legacy Patcher, OCLP)를 쓰는 작업은 데이터 손실·부팅 실패 위험이 따릅니다. 따라서 <strong>① 중요 데이터 백업 검증 → ② 외장 자료 디스크 분리 → ③ 설치·복구용 USB 끝까지 보관</strong>이 철칙입니다.

## 1-3. 이틀간의 시행착오에서 건진 생생한 5장면 (스토리텔링)
단순히 “잘 깔렸습니다”가 아니라, 중간에 겪은 현실적인 고비를 나누면 비전공자 청중이 깊이 공감합니다.

1. <strong>장면 1 — “최신이라는데 앱은 왜 안 되죠?”</strong>: 공식 지원의 끝과 최신 앱의 요구 조건 사이의 간극을 이해.
2. <strong>장면 2 — “USB 진행률이 100%인데 왜 실패하죠?”</strong>: 초기화·복사·부팅 준비·OpenCore 설치는 서로 다른 단계임을 확인.
3. <strong>장면 3 — “EFI Boot를 눌렀는데 금지 표시(⊘)가 떴어요!”</strong>: 겉모습은 같은 이름(`EFI Boot`)이라도 내장 구형과 USB 신형이 다름을 화면으로 구분해 해결.
4. <strong>장면 4 — “재부팅했더니 다시 Catalina로 돌아왔어요!”</strong>: 포기할 뻔한 순간, 디스크를 확인해 보니 이미 Sequoia 설치 파일이 준비되어 있었고 `macOS Installer`로 이어가 극적으로 성공!
5. <strong>장면 5 — “이제 원래처럼 전원만 누르면 켜지게 해주세요”</strong>: 설치 성공에서 멈추지 않고, USB를 빼고도 일상처럼 깔끔하게 부팅되고 암호화(FileVault)까지 유지되도록 마무리.

- <strong>핵심 교훈</strong>: *“문제가 생겼을 때 당황해서 전원을 끄지 않고, 화면을 사진 찍어 기록하고 AI와 함께 ‘마지막으로 성공한 단계’부터 차근차근 짚어가면 비전공자도 14년 된 맥을 최신 운영체제로 살려낼 수 있습니다.”*

## 1-4. 진짜 하이라이트: 되살린 구형 아이맥을 ‘오르카(Orca) 서버’로 활용하게 된 사례
- <strong>“Sequoia를 깔고 나서, 이 아이맥을 어디에 썼을까요?”</strong>
- <strong>오르카(Orca)란? (생활 속 쉬운 비유)</strong>:
  - 개발·AI 작업을 할 때 여러 개의 AI 에이전트, 작업 공간(워크트리), 터미널, 내장 브라우저, 자동화 업무를 한 곳에서 지휘하고, <strong>페어링된 다른 컴퓨터(오르카 서버)에 원격으로 일을 맡기고 결과를 주고받을 수 있게 해주는 통합 작업 관제실</strong>입니다.
  - *비유*: <strong>“집 책상 위에 24시간 켜두는 나만의 전담 AI 비서실(원격 작업실)”</strong>
- <strong>구형 아이맥 × 오르카 서버의 환상 궁합</strong>:
  - <strong>역할 분담</strong>: 평소에 들고 다니는 메인 노트북은 가볍게 문서 작성·미팅·지시용으로 쓰고, 집에 놓인 <strong>2012년형 아이맥(16GB RAM, 1.12TB 디스크)</strong>에 최신 macOS Sequoia와 오르카 서버를 띄워 <strong>항상 대기 중인 전용 보조 작업 컴퓨터</strong>로 활용!
  - <strong>실무적 이점</strong>:
    1. <strong>비용 절감</strong>: 고가의 별도 맥 미니나 클라우드 서버를 새로 사지 않고도 집에 있던 구형 아이맥으로 훌륭한 개인 서버 확보.
    2. <strong>업무 연속성</strong>: 노트북을 덮거나 이동 중에도 오르카 서버에 연결해 둔 작업 환경·자동화·AI 에이전트 흐름을 깔끔하게 유지·연계.
    3. <strong>심리적 전환</strong>: “오래된 컴퓨터 = 못 쓰는 고철”이 아니라, <strong>“AI 시대에 24시간 내 일을 거들어 주는 든든한 파트너”</strong>로 바라보는 시각의 전환!

## 1-5. 오르카 홈서버의 봇을 슬랙(Slack)에 연결해 24시간 상시 이용하기
- <strong>왜 ‘노트북’이 아니라 ‘홈서버(2012 아이맥) + 슬랙’ 조합이 결정적인가?</strong>
  - 오르카 봇은 실행되는 컴퓨터(호스트)에 묶여 작동합니다. 내 노트북에 올려두면 가방에 넣고 덮는 순간 봇도 잠들어 버립니다.
  - 반면 <strong>집 책상에 24시간 켜둔 2012 아이맥(오르카 홈서버)</strong>에 봇 하나를 올려두고 <strong>슬랙</strong>과 연결해 놓으면, <strong>외출 중·카페·이동 중에도 스마트폰 슬랙에서 `@내오르카봇`에게 말만 걸면 집의 아이맥이 즉시 깨어나 일을 처리하고 스레드로 결과를 보고</strong>합니다!
  - *4060 생활 비유*: <strong>“집 안방에 24시간 상주하는 전담 비서에게 카카오톡(슬랙)으로 업무 지시를 내리고 결과 보고를 받는 구조”</strong>
- <strong>오르카 홈서버 봇 → 슬랙 연결 4단계</strong>:
  1. <strong>오르카 봇 준비</strong>: 홈서버(아이맥)의 오르카에서 전담 역할을 맡길 봇 하나를 생성 *(예: 4060 문서·블로그 정리 봇, 조사/개발 도우미 봇 등)*.
  2. <strong>토큰 발급 메뉴 열기</strong>: 오르카의 <strong>Bot connectors(봇 커넥터 / 연동 설정)</strong>에서 <strong>Get your configuration token</strong> 선택.
  3. <strong>슬랙 설정 토큰 생성</strong>: 슬랙 앱 설정(`Your App Configuration Tokens`)에서 내 워크스페이스를 선택해 <strong>Generate Token</strong> 클릭 → <strong>`xoxe-`로 시작하는 Refresh Token</strong> 복사.
  4. <strong>연결 승인 & 채널 초대</strong>: 복사한 토큰을 오르카 설정창에 붙여넣어 승인한 뒤, 슬랙 채널에 봇을 초대(또는 DM 열기) → 이제 `@봇이름`으로 언제든 상시 호출!
- <strong>실전 운영 꿀팁 1가지</strong>: 구형 아이맥의 `시스템 설정 → 에너지(배터리/디스플레이)`에서 <strong>‘디스플레이가 꺼져 있을 때 자동으로 잠자기 방지’</strong>를 켜두어야 밖에서 슬랙으로 불렀을 때 24시간 즉시 응답합니다.

> <strong>Hermes 관련 메모</strong>: 이 공지 때문에 Hermes를 다시 설정할 필요는 없습니다. Hermes의 구독 로그인은 Codex CLI 설치와 별개이므로, 다음에는 휴대폰에서 기존 텔레그램 봇에 짧은 메시지를 보내 답이 오는지만 확인하면 됩니다. <a href="https://hermesagent.com/docs/integrations/providers" target="_blank" rel="noopener">Hermes 공식 문서</a> <span class="external-link-note">(외부 링크 · 새 창)</span>

## 1-6. Grok Build를 슬랙(Slack)에 연결하는 방법
- <strong>Grok Build란? (4060 눈높이 쉬운 설명)</strong>:
  - xAI(그록 팀)가 선보인 AI 빌딩·코딩 에이전트입니다. 복잡한 일을 시키면 무작정 건드리지 않고 먼저 <strong>계획(Plan-First)</strong>을 세우고, 클라우드 격리 환경에서 파일 수정·웹 페이지 개선·작업 실행까지 처리해 주는 AI 실무자입니다.
  - 오르카 홈서버 봇이 <strong>“내 집 컴퓨터의 로컬 파일과 환경을 지키는 상주 비서”</strong>라면, Grok Build는 <strong>“클라우드에서 바로 달려와 모임·팀 프로젝트를 고쳐 주는 외부 전문 개발·기획 팀원(`@Build`)”</strong>입니다.
- <strong>Grok Build → 슬랙 연결 3단계 (초간단!)</strong>:
  1. <strong>연동 대시보드 접속</strong>: <a href="https://grok.com/dashboard/integrations" target="_blank" rel="noopener">grok.com/dashboard/integrations</a> <span class="external-link-note">(외부 링크 · 새 창)</span>에서 <strong>Slack</strong> 항목의 <strong>Connect</strong> 클릭.
  2. <strong>슬랙 워크스페이스 승인</strong>: 슬랙 권한 요청 화면(OAuth)에서 채널·스레드 읽기/쓰기 권한 승인.
  3. <strong>기본 설정 마무리 & 호출</strong>: 기본 저장소(Repository)와 사용 설정을 마치면 끝! 이제 슬랙 어느 채널이나 스레드에서 <strong>`@Build`</strong>를 태그해 지시하면, 해당 스레드의 대화 맥락을 통째로 읽고 작업을 진행하며 같은 스레드에 결과를 보고합니다. *(함께 있는 팀원·모임 회원들도 같은 스레드에 댓글을 달아 실시간으로 방향을 조율 가능!)*

## 1-7. 슬랙에서 두 봇을 함께 쓰는 4060 실제 활용 사례
*(현장에서는 강사 본인의 실제 슬랙 워크스페이스 화면이나 스레드 예시를 함께 보여주며 생생하게 나눕니다.)*

| 구분 | 오르카 홈서버 봇 (`@내오르카봇`) | Grok Build (`@Build`) |
| :--- | :--- | :--- |
| <strong>어디서 일하나?</strong> | <strong>내 집 2012 아이맥(로컬 홈서버)</strong> | <strong>xAI 클라우드 격리 환경</strong> |
| <strong>가장 잘하는 일</strong> | 내 컴퓨터 폴더·개인 메모·로컬 문서·블로그 초안·개인 자동화 | 깃허브 저장소 수정·웹사이트 개선·팀 스레드 공동 작업·PR 생성 |
| <strong>실제 활용 사례 1</strong> | 외출 중 떠오른 세미나 아이디어·참고 링크를 스마트폰 슬랙에 던져두면, 집 아이맥이 내 작업 폴더에 교안 초안으로 정리·저장 | 모임 블로그나 서비스 페이지에 오타·레이아웃 오류가 보일 때 슬랙 스레드에서 `@Build 여기 날짜와 표기 수정해 줘` 한 줄로 바로 수정안 생성 |
| <strong>실제 활용 사례 2</strong> | 정기 뉴스/자료 스크랩이나 개인 파일 점검을 홈서버가 24시간 상시 처리하고 슬랙으로 요약 알림 전송 | 팀원·회원들과 슬랙 스레드에서 논의하다가 그대로 `@Build 방금 논의한 내용 반영해서 초안 올려줘`로 즉시 실행 |

- <strong>4060 회원님께 드리는 핵심 통찰</strong>:
  - 새로운 앱을 열 개씩 배울 필요가 없습니다! 평소 쓰는 <strong>슬랙 메신저 창 하나</strong>에 <strong>① 내 집 아이맥(오르카 봇)</strong>과 <strong>② 클라우드 전문가(Grok Build)</strong>를 동료처럼 초대해 두면, 4060 비전공자도 <strong>‘손안의 스마트폰으로 나만의 AI 팀을 지휘하는 경험’</strong>을 오늘 바로 시작할 수 있습니다.

### [1부 → 2부 전환 브릿지 멘트]
> “자, 방금 1부에서는 14년 된 구형 아이맥을 되살려 <strong>오르카 홈서버</strong>로 만들고, 그 안의 봇과 <strong>Grok Build</strong>까지 <strong>슬랙</strong>에 연결해 24시간 손안에서 부려 먹는 실전 사례를 나눴습니다.
> 그렇다면 슬랙 너머, 내 눈앞의 컴퓨터 화면에서 직접 문서를 쓰고 디자인·3D 프로그램까지 다루는 데스크톱 AI 작업 공간 중 요즘 가장 뜨거운 도구는 무엇일까요?
> 바로 지금부터 2부, 최근 구글 제미나이 모델의 눈부신 발전과 함께 큰 인기를 얻고 있는 <strong>Antigravity</strong> 이야기를 쉽게 풀어드리겠습니다.”

---

# 2부. 구글 제미나이의 진화와 Antigravity가 주목받는 이유

- <strong>권장 시간</strong>: 13분 (표준 기준)

## 2-1. 왜 요즘 다들 ‘구글 제미나이(Gemini)’와 ‘Antigravity’를 이야기할까?
많은 분들이 1~2년 전 AI를 써보고 “말은 그럴듯한데, 내 진짜 일은 결국 내가 다 해야 하네”라고 느끼셨습니다. 최근 <strong>구글 제미나이(Gemini) 모델</strong>과 <strong>Antigravity</strong>가 큰 인기를 얻는 이유는 이 한계를 정면으로 돌파했기 때문입니다.

### 변화 1. ‘답만 하는 AI’에서 ‘깊이 생각하고 팀워크하는 두뇌’로 (구글 제미나이의 발전)
- <strong>생각의 깊이 조절(Thinking Level)</strong>:
  - 최신 구글 제미나이 모델들(Antigravity의 <strong>Gemini 4 Neon, Carbon, Helium, Hydrogen</strong> 등)은 간단한 일은 빠르게 답하고, 복잡한 기획·분석·문제 해결은 스스로 여러 단계를 깊이 사고(`Low` ~ `Extra`)한 뒤 정확한 답을 내놓습니다.
- <strong>눈과 귀가 밝아진 멀티모달 이해력</strong>:
  - 긴 문서, 표, PDF는 물론이고 <strong>화면 스크린샷과 렌더링된 이미지까지 사람 눈처럼 직접 보고</strong> “글씨가 살짝 치우쳤네요, 조명이 너무 밝네요”까지 스스로 판단합니다.
- <strong>2인 1조 팀워크 — ‘오케스트레이터(Orchestrator)’ 비유</strong>:
  - Antigravity에는 큰 그림을 설계하고 검수하는 <strong>수석 기획자 모델(Planner: Neon/Carbon)</strong>과, 파일 수정·검색·실행을 번개처럼 처리하는 <strong>손 빠른 실무자 모델(Executor: Helium/Hydrogen)</strong>이 한 대화 안에서 호흡을 맞추는 구조가 들어 있습니다.
  - *생활 비유*: <strong>“베테랑 팀장님이 설계도를 그리고 검수하면, 손 빠른 대리님이 척척 실행해 오는 완벽한 분업 체계!”</strong>

### 변화 2. ‘채팅창’에서 ‘실제 내 컴퓨터에서 일하는 플랫폼(Antigravity)’으로
기존 웹 챗봇과 Antigravity의 차이를 한눈에 비교합니다.

| 구분 | 기존 AI 웹 챗봇 | Google Antigravity |
| :--- | :--- | :--- |
| <strong>주된 역할</strong> | 질문에 글로 답해주는 <strong>상담사·컨설턴트</strong> | 내 폴더·파일·도구를 직접 다루는 <strong>실무 전담 조수</strong> |
| <strong>작업 방식</strong> | 답변을 복사해서 내가 직접 문서/프로그램에 붙여넣기 | 파일을 직접 생성·수정하고, 결과물까지 한 번에 정리 |
| <strong>확장성</strong> | 브라우저 창 안에 갇혀 있음 | <strong>플러그인·스킬·MCP</strong>를 꽂아 외부 전문 프로그램까지 직접 조종 |
| <strong>접근성</strong> | 도구마다 따로 가입하고 연동이 복잡함 | 무료 플랜(Gemini Helium/Hydrogen 등)부터 Pro·Ultra·팀 플랜까지 폭넓게 시작 가능 |

## 2-2. 4060 비전공자에게 Antigravity가 특히 매력적인 3가지 이유
1. <strong>한국어 지시만으로 끝까지 완결</strong>: “세미나 대본 써주고, 발표 슬라이드도 만들고, 오타와 이미지 깨짐까지 스스로 점검해 줘”처럼 <strong>기획 → 제작 → 검증</strong>을 한 번에 맡길 수 있습니다.
2. <strong>구글 생태계·일상 도구와의 매끄러운 연결</strong>: 구글 드라이브, 스프레드시트, 슬라이드, 노션, 웹 브라우저, 그리고 오늘 보여드릴 <strong>블렌더(Blender)</strong> 같은 전문 툴까지 플러그인·MCP로 자연스럽게 연결됩니다.
3. <strong>코딩 지식보다 ‘도메인 안목’이 빛나는 구조</strong>: 코드를 외울 필요가 없어지면서, 오히려 <strong>4060이 수십 년간 쌓아온 기획력·업종 이해도·결과물을 가려내는 안목</strong>이 가장 강력한 경쟁력이 됩니다.

### [2부 → 3부 전환 브릿지 멘트]
> “말로만 ‘Antigravity가 똑똑해졌다, 내 컴퓨터 프로그램까지 직접 다룬다’고 하면 아직 조금 추상적이죠?
> 백문이 불여일견입니다! 지금 바로 제 컴퓨터에 켜져 있는 전문 3D 디자인 프로그램 <strong>블렌더(Blender)</strong>에 Antigravity를 연결해서, 코딩 한 줄 없이 <strong>우리 4060 미들스쿨 공식 머그컵 제품 화보</strong>를 눈앞에서 뚝딱 만들어 보겠습니다.”

---

# 3부. Antigravity × 공식 Blender MCP — 말로 빚는 3D 제품 스튜디오

- <strong>권장 시간</strong>: 20분 (표준 기준)
- <strong>상세 진행 대본 및 웹 슬라이드</strong>: `01_blender_mcp_머그컵목업_발표대본.md`, `01_4060_blender_mcp_slides.html` 그대로 연계 진행!

## 3-1. 왜 4060이 ‘3D 제품 목업’에 주목해야 하는가?
- 굿즈 제작, 신제품 기획, 매장 인테리어, 강의안 삽화에서 늘 부딪히는 3가지 벽: <strong>비용(샘플·스튜디오 촬영비) · 시간(수정 대기) · 소통(머릿속 구상 전달의 어려움)</strong>.
- 이제는 <strong>시제품을 만들기 전에, 내 컴퓨터에서 5분 만에 완성품 사진(목업)부터 말로 찍어보는 시대!</strong>

## 3-2. 용어 2개만 생활 비유로 3분 정리
1. <strong>Blender(블렌더)</strong>: 할리우드 영화·건축·제품 광고에 쓰이는 <strong>100% 무료 3D 제작 프로그램</strong>(상업적 사용 무료).
   - *비유*: <strong>“공짜로 빌려주는 초호화 3D 목공소 겸 사진 스튜디오”</strong> (단, 수백 개 버튼과 단축키가 진입 장벽).
2. <strong>MCP(Model Context Protocol)</strong>: AI가 외부 프로그램을 직접 보고 조작할 수 있게 이어주는 표준 연결 규격.
   - *비유*: <strong>“AI에게 눈과 손을 달아주는 USB-C 만능 케이블”</strong>
   - 최근 <strong>블렌더 재단 공식(Blender Lab MCP)</strong> 애드온이 출시되고 <strong>Antigravity에서 간편히 자동 연결</strong>되면서 비전공자도 문턱 없이 활용 가능!

## 3-3. 코딩 0줄! 한글 UI 기준 설치·연결 4단계
1. <strong>Blender 설치 및 실행</strong>: 공식 홈페이지(`blender.org/download`)에서 최신 무료 버전(5.1 이상) 설치·실행.
2. <strong>온라인 접근 허용</strong>: `편집 → 환경 설정 → 시스템 → 네트워크 → 온라인 접근 허용` 체크.
3. <strong>공식 Blender Lab MCP 애드온 설치</strong>: 공식 페이지(`blender.org/lab/mcp-server`)의 설치 버튼을 블렌더 창 위로 두 번 드래그 앤 드롭 *(1차 저장소 등록, 2차 설치 / 또는 ZIP 파일 내려받아 `환경 설정 → 애드온 → 우측 상단 ∨ → 디스크에서 설치`)*.
4. <strong>활성화 및 서버 시작</strong>: `환경 설정 → 애드온`에서 `MCP` 검색 → 체크 활성화 및 ‘서버 실행 중’ 확인 → <strong>Antigravity 쪽은 별도 수동 설정 없이 자동 연결!</strong>

## 3-4. 라이브 시연: ‘4060 미들스쿨 머그컵’ 목업 5단계 (+ 10초 컬러 변형)
*(현장에서는 `01_4060_blender_mcp_slides.html`의 7~8번 슬라이드 ‘프롬프트 복사’ 버튼을 바로 클릭해 시연)*

- <strong>Step 1 (AI의 눈 확인)</strong>: 현재 블렌더 화면의 물체(정육면체·카메라·조명)를 AI가 직접 읽어내는지 확인.
- <strong>Step 2 (3D 형태 빚기)</strong>: 기본 상자를 지우고, 도자기 머그컵 본체·둥근 손잡이·나무 코스터·원목 테이블을 한국어 지시로 생성.
- <strong>Step 3 (브랜드 입히기)</strong>: 무광 크림 아이보리 도자기 + 안쪽 아메리카노 커피 + 곡면에 밀착된 네이비 입체 각인(`4060` / `MIDDLE SCHOOL`) + 월넛 원목 질감 적용.
- <strong>Step 4 (조명 & 구도)</strong>: 오른쪽 창문 아침 햇살 자연광 + 부드러운 베이지 배경 + 제품 화보 45도 구도.
- <strong>Step 5 (고화질 렌더링 & AI 자체 검수)</strong>: 고화질 제품 컷 저장 후, <strong>Antigravity가 결과 이미지를 자기 눈으로 직접 확인해 과노출·구도·글자 선명도를 스스로 보정!</strong>
- <strong>보너스 시연 (10초 컬러 변형)</strong>: *“딥그린 무광 도자기 + 샴페인 골드 각인으로 바꿔줘”* 한 줄로 2차 시안 완성 → <strong>`4060_mug_mockup_final.png` vs `4060_mug_mockup_deepgreen.png` 나란히 비교!</strong>

## 3-5. 4060 6대 도메인 실무 확장 사례 & 안전 습관
- <strong>6대 도메인 즉시 적용</strong>:
  1. <strong>공방·소상공인·상품 기획</strong>: 화장품 병·패키지 박스 상세페이지 목업
  2. <strong>카페·매장·인테리어</strong>: 실제 평수 기준 테이블·조명 배치 시뮬레이션
  3. <strong>강사·컨설턴트·교육자</strong>: 강의 PPT용 맞춤형 3D 입체 도식·아이콘
  4. <strong>부동산·건축·목공·조경</strong>: 거실·가구 치수 기반 입체 시점 미리보기
  5. <strong>출판·마케팅·콘텐츠</strong>: 전자책·단행본 하드커버 홍보 컷 제작
  6. <strong>모임·행사·굿즈 기획</strong>: 행사 현수막·웰컴 키트 구성 시안 시각화
- <strong>안전 습관 1가지</strong>: AI가 실제 블렌더 안에서 명령을 직접 실행하므로, <strong>소중한 기존 작업 파일은 반드시 사본을 저장한 뒤</strong> 실행.

### [3부 → 4부 전환 브릿지 멘트]
> “방금까지 구글 제미나이 기반 Antigravity와 Blender MCP로 <strong>‘지금 당장 눈앞에서 뚝딱 결과를 만들어 내는 AI’</strong>를 보셨습니다.
> 그럼 경쟁사인 OpenAI 쪽에서는 이번 달에 어떤 승부수를 던졌을까요? 4부에서는 최근 화제가 된 <strong>GPT-6.3 Astra의 ‘Persistent(지속 추론) 모드’</strong>를 아주 쉽고 간략하게 짚어보겠습니다.”

---

# 4부. GPT-6.3 Astra & Persistent 모드(∞) — ‘밤새 일하는 AI’의 등장

- <strong>권장 시간</strong>: 9분 (표준 기준, 핵심 위주 간략 브리핑)

## 4-1. GPT-6.3 Astra와 Persistent 모드란 무엇인가?
- <strong>배경</strong>: OpenAI가 <strong>2026년 12월 11일</strong> 공개한 플래그십 추론 모델 <strong>GPT-6.3 Astra</strong>의 가장 상징적인 기능.
- <strong>Persistent(지속 추론) 모드의 핵심</strong>:
  - 기존 AI는 아무리 깊은 생각을 시켜도 몇 초~몇 분 답하고 멈췄지만, <strong>Persistent 모드(추론 강도 옆 무한대 기호 `∞` 클릭)</strong>를 켜면 AI가 하나의 크고 복잡한 과제를 두고 <strong>몇 시간에서 최대 24시간 이상 스스로 매달려 끝까지 해결</strong>합니다.
  - 중간에 막히거나 오류가 나면 사람이 옆에서 “다시 해봐”라고 재촉하지 않아도, <strong>스스로 가설을 점검하고 → 시험해 보고 → 틀리면 다른 방법을 찾아 고치는(자체 검증·반복)</strong> 과정을 끝까지 밟습니다.

## 4-2. 4060 눈높이 생활 비유
| 구분 | 일반 모드 AI | GPT-6.3 Astra Persistent 모드 (`∞`) |
| :--- | :--- | :--- |
| <strong>생활 비유</strong> | 질문할 때마다 5분 안에 답해 주는 <strong>일일 아르바이트생</strong> | 저녁에 묵직한 프로젝트를 맡기고 퇴근하면, 밤새 스스로 검토·수정해 아침에 완성본을 올려두는 <strong>베테랑 책임 연구원</strong> |
| <strong>잘 맞는 일</strong> | 이메일 초안, 짧은 번역, 아이디어 브레인스토밍 | 대규모 자료 비교·심층 리서치, 복잡한 웹/앱 구축, 여러 파일이 얽힌 장기 프로젝트 완결 |

## 4-3. 실무에서 알아둘 현실 포인트 2가지
1. <strong>어디서 켜나요?</strong>: ChatGPT 데스크톱 앱이나 Codex에서 GPT-6.3 Astra 모델을 고른 뒤, 추론 강도(Effort) 슬라이더 옆의 <strong>무한대 버튼(`∞`)</strong>을 누르면 활성화됩니다.
2. <strong>사용량(비용) 주의</strong>: 오래, 여러 번 스스로 검증을 반복하는 만큼 일반 질문보다 <strong>토큰(사용량) 소모가 훨씬 큽니다.</strong> 간단한 일상 질문이 아니라, *“사람이 붙으면 이틀 걸릴 묵직한 한 방 과제”*에 아껴 쓰는 것이 현명합니다.

### [4부 → 5부 전환 브릿지 멘트]
> “4부에서는 AI가 <strong>‘혼자 오래 깊이 생각하는 능력(Persistent)’</strong>을 봤다면, 마지막 5부에서는 AI가 <strong>‘내 모니터를 실시간으로 보면서 내 목소리를 듣고 마우스까지 직접 클릭하는 시대’</strong>, 바로 <strong>OpenAI Skydive</strong>와 이를 무료·자유롭게 대체하거나 확장해 주는 오픈소스 도구 6가지를 소개해 드리겠습니다.”

---

# 5부. OpenAI ‘Skydive’와 무료 대체·확장 서비스 6종

- <strong>권장 시간</strong>: 13분 (표준 기준)

## 5-1. OpenAI Skydive란 무엇인가?
- <strong>한 줄 정의</strong>: ChatGPT 데스크톱 앱(macOS 14+ / Windows)에 통합된 <strong>실시간 화면 인식·음성 대화 기반 ‘컴퓨터 직접 조작(Computer-Use)’ AI</strong>입니다.
- <strong>4060 눈높이 생활 비유</strong>:
  - *“내 옆자리에 앉아 모니터를 같이 보면서, 내가 말로 ‘저기 설정 열어서 파일 좀 정리해 줘’ 하면 <strong>마우스와 키보드를 대신 눌러주고</strong>, 내가 직접 배우고 싶을 때는 화면에 <strong>빨간 동그라미와 화살표를 그려가며 과외 선생님처럼 가르쳐 주는 AI!</strong>”*
- <strong>기존 자동화 AI와 결정적으로 다른 3가지</strong>:
  1. <strong>실시간 영상 + 음성 루프</strong>: 예전처럼 화면 캡처 한 장 찍고 몇 초씩 멈칫하는 게 아니라, 실시간 영상처럼 화면을 보며 목소리를 동시에 들어 동작이 훨씬 빠름.
  2. <strong>실시간 끼어들기(Live Interruption)</strong>: AI가 작업하는 도중에도 *“잠깐! 거기 말고 오른쪽 메뉴 눌러줘”*라고 말하면 처음부터 다시 시작하지 않고 즉시 방향 수정.
  3. <strong>화면 위 직접 표시(On-Screen Annotations)</strong>: 직접 클릭을 맡기기 불안할 때는 AI가 화면 위에 화살표·강조 표시만 띄워 안내하고, 클릭은 내가 직접 하는 안전한 협업도 가능.

## 5-2. 그런데 왜 ‘대체·확장 오픈소스’가 이렇게 인기일까?
- 공식 OpenAI Skydive는 출시 기준 <strong>고가 유료 요금제(ChatGPT Pro / Business Premium)</strong>가 필요하고, <strong>데스크톱(macOS·Windows) 전용</strong>이며 OpenAI 모델만 쓸 수 있습니다.
- 그래서 전 세계 오픈소스 커뮤니티에서 <strong>① 무료로, 내가 원하는 모델(Gemini·Claude·로컬 AI)까지 연결해 쓰는 대체 앱 3종</strong>과 <strong>② 공식 Skydive를 Mac·음성·스마트폰(Android)으로 확장하는 도구 3종</strong>이 폭발적으로 인기를 끌고 있습니다!

## 5-3. 한눈에 보는 Skydive 대체·확장 GitHub 프로젝트 6종

### A. 공식 Skydive를 대체하는 무료 오픈소스 3대장 *(고가 Pro 플랜 없이도 체험!)*

| 서비스명 (링크) | 한 줄 특징 (4060 눈높이) | 지원 환경 & 강점 | 이런 분께 추천! |
| :--- | :--- | :--- | :--- |
| <strong><a href="https://github.com/walidboulanouar/freefall" target="_blank" rel="noopener">Freefall</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> | <strong>“말하면 클릭한다(Talk, it clicks)”</strong> — 가장 인기 있는 대표 오픈소스 Skydive 대안 | macOS 14+ (Win/Linux 프리뷰) · ChatGPT·Claude·Gemini 등 <strong>원하는 아무 모델이나 연결</strong> | 가장 검증된 대표 무료 대안으로 입문하고 싶은 맥 사용자 |
| <strong><a href="https://github.com/saadkamal/opensky" target="_blank" rel="noopener">Opensky</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> | 음성·텍스트로 데스크톱을 제어하며 <strong>오프라인 로컬 AI</strong>까지 지원하는 멀티 OS 대안 | macOS·Windows·Linux · ChatGPT·<strong>Gemini Live</strong> + <strong>오프라인(Ollama·Whisper)</strong> 지원 | 윈도우/맥 모두 쓰거나, 인터넷 없이 <strong>보안·프라이버시 중시</strong>하는 분 |
| <strong><a href="https://github.com/lymvista/DeskDive" target="_blank" rel="noopener">DeskDive</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> | Rust로 만든 <strong>21MB 초경량·초고속</strong> 네이티브 대안 + <strong>MCP 연동</strong> | Linux·macOS·Windows · 6ms 미만 초고속 캡처 · <strong>내가 마우스 건드리면 즉시 멈춤(Instant Takeover)</strong> · 데이터 수집 제로 | 가볍고 빠르면서 <strong>즉시 제어권 회수(안전성)</strong>와 MCP 연동을 중시하는 분 |

### B. 공식 Skydive를 더 편하고 넓게 확장해 주는 도구 3종

| 서비스명 (링크) | 용도 / 플랫폼 | 한 줄 설명 (4060 실무 포인트) |
| :--- | :---: | :--- |
| <strong><a href="https://github.com/bdjben/Skydive-Speech" target="_blank" rel="noopener">Skydive-Speech</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> | Mac 음성 읽기<br>*(Apple Silicon, macOS 14+)* | Skydive가 화면에 띄우는 답변을 <strong>자동으로 소리 내어 읽어주는</strong> 앱! 화면을 계속 안 봐도 다른 일을 하며 귀로 들을 수 있고, 맥 내장 음성을 쓰면 추가 비용·외부 전송 없이 로컬로 작동. |
| <strong><a href="https://github.com/PallavAg/skydive-mac-cli" target="_blank" rel="noopener">skydive-mac-cli</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> | <strong>For Mac CLI</strong><br>*(터미널·에이전트 연동)* | 맥의 터미널이나 <strong>다른 AI 에이전트(Antigravity·오르카 등)에서 명령어로 Skydive를 호출</strong>해 일을 시키고 결과(텍스트/JSON)를 돌려받는 연결 다리! *(1부 오르카·2부 Antigravity와 결합 가능)* |
| <strong><a href="https://github.com/fundotinc/joyride" target="_blank" rel="noopener">Joyride</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> | <strong>For Android</strong><br>*(Android 13+, 갤럭시 등)* | 아직 데스크톱만 지원하는 OpenAI Skydive를 <strong>안드로이드 스마트폰</strong>에서 쓸 수 있게 포팅한 실험적 앱! 접근성 설정 후 퀵 세팅/위젯으로 화면 공유 + 음성 모바일 조작 체험 가능 *(ChatGPT Pro 필요)*. |

### 5-4. 4060 회원을 위한 30초 선택 가이드
- <strong>“나는 ChatGPT Pro가 없는데, 말로 컴퓨터 조작하는 걸 무료로 써보고 싶다!”</strong> → <strong><a href="https://github.com/walidboulanouar/freefall" target="_blank" rel="noopener">Freefall</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> (맥) 또는 <strong><a href="https://github.com/saadkamal/opensky" target="_blank" rel="noopener">Opensky</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> / <strong><a href="https://github.com/lymvista/DeskDive" target="_blank" rel="noopener">DeskDive</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> (맥·윈도우·리눅스)
- <strong>“이미 ChatGPT Pro로 Skydive를 쓰고 있는데 더 편하게 쓰고 싶다!”</strong> → 눈이 편한 음성 읽기 <strong><a href="https://github.com/bdjben/Skydive-Speech" target="_blank" rel="noopener">Skydive-Speech</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> · 자동화/에이전트 연결 <strong><a href="https://github.com/PallavAg/skydive-mac-cli" target="_blank" rel="noopener">skydive-mac-cli</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong> · 갤럭시 폰 확장 <strong><a href="https://github.com/fundotinc/joyride" target="_blank" rel="noopener">Joyride</a> <span class="external-link-note">(외부 링크 · 새 창)</span></strong>
- <strong>안전 주의 한 줄</strong>: 화면 조작 AI는 내 마우스·키보드 권한(손쉬운 사용/접근성)을 쓰므로, <strong>결제·계좌이체·중요 문서 삭제 작업 앞에서는 반드시 직접 확인</strong>하고, 불안할 땐 마우스를 움직여 즉시 제어권을 가져오는 습관을 들입니다.

---

## 마무리: 오늘 1~5부를 관통하는 단 하나의 메시지

> <strong>1부</strong>에서 우리는 14년 된 구형 아이맥을 되살려 <strong>오르카(Orca) 홈서버</strong>로 만들고, 홈서버 봇과 <strong>Grok Build</strong>를 <strong>슬랙</strong>에 연결해 24시간 메신저로 일 시키는 실전 워크플로우를 보았습니다.
> <strong>2부</strong>에서는 구글 제미나이의 발전과 <strong>Antigravity</strong>가 어떻게 ‘말만 하는 AI’를 ‘실제로 손발이 되어 일하는 AI’로 바꿨는지 확인했습니다.
> <strong>3부</strong>에서는 그 Antigravity에 <strong>Blender MCP</strong>를 꽂아, 3D 단축키 하나 몰라도 말 몇 마디로 <strong>스튜디오급 4060 머그컵 화보</strong>를 뽑아내는 장면을 직접 보셨습니다.
> <strong>4부</strong>에서는 <strong>GPT-6.3 Astra의 Persistent 모드(`∞`)</strong>로 밤새 스스로 검증하며 복잡한 과제를 완수하는 AI의 진화를 짚어봤고,
> <strong>5부</strong>에서는 내 화면을 보고 말로 클릭해 주는 <strong>OpenAI Skydive</strong>와 이를 누구나 무료·확장해 쓸 수 있는 <strong>6가지 오픈소스 생태계</strong>까지 한눈에 정리했습니다.
>
> 다섯 이야기의 결론은 하나입니다.
> <strong>“최신 장비를 살 돈이나 코딩 실력이 아니라, 내 도메인에서 무엇이 좋은 결과물인지 아는 4060의 안목과 AI 도구를 내 환경에 맞게 연결하는 실행력이 진짜 생산성을 만듭니다.”</strong>

---

## 강사용 체크리스트 (강의 시작 전 최종 점검)

- [ ] <strong>1부 참고 자료 열기</strong>: 브라우저 탭에 [4060미들스쿨 iMac 업그레이드 글](https://goodlookingprokim.github.io/4060-middle-school/topics/2026-12-15-imac-catalina-sequoia-guide), 오르카 홈서버 봇·Grok Build가 연결된 <strong>실제 슬랙 채널/스레드 화면</strong>(개인정보·토큰 가림 확인!) 준비
- [ ] <strong>2부 참고 포인트</strong>: Antigravity 화면에서 모델 선택기(Gemini 4 Neon / Helium / Orchestrator 등)를 잠깐 열어 보여주며 설명하면 이해도 2배 상승
- [ ] <strong>3부 시연 준비</strong>: `01_4060_blender_mcp_slides.html` 전체화면 대기 + Blender에 `4060_mug_mockup.blend` (또는 새 파일) 및 MCP 서버 실행 상태 확인
- [ ] <strong>4부·5부 링크 대기</strong>: OpenAI Skydive 및 GitHub 대체·확장 6종 링크를 강의 후 회원님들께 공유할 수 있도록 채팅방/노션/블로그 복사 준비
- [ ] <strong>비상 백업 확인</strong>: 네트워크 지연 시에도 `4060_mug_mockup_final.png`, `4060_mug_mockup_deepgreen.png`가 슬라이드 9번에 내장되어 있어 즉시 시연 결과 공개 가능
