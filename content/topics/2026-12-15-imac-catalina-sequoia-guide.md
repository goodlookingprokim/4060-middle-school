---
title: "2026년 12월 15일(화) 2012년형 iMac, Catalina에서 Sequoia까지"
description: "공식 지원 범위 확인부터 백업·USB·OpenCore Legacy Patcher·설치 후 점검까지, 2012년형 Intel iMac 업그레이드 사례를 개인정보 없이 쉽게 정리한 실전 강의 안내서입니다."
tags:
  - "macos"
  - "oclp"
  - "imac"
  - "beginner-guide"
  - "troubleshooting"
created: "2026-12-15"
modified: "2026-12-15"
publish: true
cssclasses:
  - playbook
---
<div class="note-hero">
  <p class="kicker">BEGINNER FIELD GUIDE · 2026-12-15</p>
  <p><strong>구형 Mac을 새 운영체제로 바꾸는 일은 설치 버튼 하나로 끝나지 않습니다.</strong></p>
  <p>이 글은 2012년형 Intel iMac 사례를 바탕으로, 공식 지원 범위와 앱 요구 사항을 먼저 확인하고 백업·USB·부팅·설치·복구 계획을 차례로 점검하는 방법을 쉽게 설명합니다. 원문에 있던 개인 식별 정보와 인증 정보는 공개 글에서 제외했습니다.</p>
</div>

# 2026년 12월 15일(화) 2012년형 iMac, Catalina에서 Sequoia까지


<strong>구형 Mac의 운영체제 업그레이드 실전 강의 교안</strong>  
공식 지원 범위 확인부터 비공식 설치, 실패 진단, 일상 부팅 복원까지

| 구분 | 수업 정보 |
|---|---|
| 주제 | 최신 앱을 써야 할 때 내 Mac에 설치할 수 있는 macOS를 판단하는 법 |
| 실습 장비 | iMac 21.5형 2012년 후반 모델 · Intel · `iMac13,1` |
| 실제 결과 | macOS Catalina 10.15.8 → macOS Sequoia 15.8.3, 빌드 `24H241` |
| 도구 | OpenCore Legacy Patcher 2.5.1, 이하 OCLP |
| 사례 기간 | 2026년 12월 13~14일, 한국 시간. 교안 정리 및 설정 재확인 12월 15일 |
| 대상 | Mac 사용 경험은 있지만 운영체제 설치나 부팅 문제 해결은 처음인 학습자 |
| 수업 구성 | 사례 중심 강의 120분과 별도 실습. 다운로드·USB 쓰기·설치·암호화 시간은 별도 |
| 실습 범위 | 기존 내장 디스크와 데이터를 유지하는 업그레이드. 초기화 설치와 Fusion Drive 분해는 제외 |

> <strong>강의의 출발점</strong>  
> 사용자는 “새 앱을 설치하려면 최신 운영체제가 필요합니다”라고 요청했다. 공식 업데이트 검사에서는 새 버전이 없다고 나왔다. 그런데 이틀 뒤 같은 iMac에서 Sequoia가 실행됐다. 이 차이는 어디에서 생겼을까?

이 교안에서 <strong>최신</strong>은 세 가지 질문으로 나눈다. Apple이 현재 배포하는 운영체제는 무엇인가? 이 모델이 공식 지원하는 마지막 버전은 무엇인가? 내 앱과 하드웨어가 함께 작동하는 업그레이드 목표는 무엇인가? 이 사례에서 선택한 Sequoia는 세 번째 질문에 대한 실습 결과다. 당시에도 그보다 새로운 macOS가 있었다. <strong>모든 구형 Mac에 Sequoia를 권하는 자료로 사용해서는 안 된다.</strong>

> <strong>안전 안내</strong>  
> Apple이 지원을 끝낸 모델에 제3자 부팅 도구를 사용한다. 부팅 실패, 그래픽·무선 기능 장애, 일부 보안 보호 수준 저하, 데이터 손실 가능성이 있다. 실습은 복구 가능한 장비에서 진행한다. 검증한 백업이 없거나 저장 장치의 정체가 불명확하면 <strong>조회와 시연까지만</strong> 진행한다. 기관·회사 소유 장비는 관리자의 정책을 먼저 확인한다.

## 목차

- [강사용 수업 설계와 학습 목표](#lesson)
- [인쇄용 한 장 요약과 부팅 선택표](#quick)
- [1. 앱 요구 사항과 공식 지원 범위](#s1)
- [2. Mac 사양과 Fusion Drive 진단](#s2)
- [3. 백업, USB 식별, 복구 준비](#s3)
- [4. OCLP와 Sequoia 설치 앱 준비](#s4)
- [5. 설치 USB 제작과 검증](#s5)
- [6. 시동 선택 화면이 열리지 않을 때](#s6)
- [7. 금지 표시와 구형 OpenCore 구별](#s7)
- [8. 첫 설치와 여러 차례의 재시동](#s8)
- [9. Catalina로 돌아왔을 때 설치 이어 가기](#s9)
- [10. 설치 후 패치와 작동 확인](#s10)
- [11. 내장 디스크 부팅과 선택 화면 정리](#s11)
- [12. FileVault, 업데이트 정책, 앱 검증](#s12)
- [13. 장애 대응과 복구 계획](#s13)
- [14. 실제 작업 일지와 시행착오 총정리](#s14)
- [15. 실습 기록지, 평가, 강사용 해설](#s15)
- [부록 A. 읽기 전용 명령 모음 및 해석](#appendix-a)
- [부록 B. 출처와 강의 전 갱신 절차](#appendix-b)

<a id="lesson"></a>

## 강사용 수업 설계와 학습 목표

### 수업을 마치면 할 수 있는 일

1. 모델 식별자, CPU 종류, 현재 버전으로 공식 업데이트 가능 범위를 설명한다.
2. 내장 Fusion Drive, 자료용 외장 디스크, 설치용 USB를 구별한다.
3. Apple 설치 프로그램과 OpenCore가 각각 어느 단계에서 필요한지 설명한다.
4. 첫 번째 시동 메뉴와 두 번째 메뉴에서 선택할 항목을 구분한다.
5. 금지 표시, 시동 메뉴 미표시, 기존 OS 복귀를 각각 다른 증상으로 진단한다.
6. 운영체제 버전, 실제 부팅 위치, 그래픽·네트워크, 암호화, 업데이트 정책을 따로 검증한다.
7. 증거가 부족할 때 추정으로 단정하지 않고 작업을 멈춰야 할 조건을 말한다.

### 120분 진행안

| 시간 | 강의 주제 | 교수 활동 | 학습자 산출물 |
|---|---|---|---|
| 0~10분 | 문제 제시 | “업데이트가 없다”는 검사 결과를 보여 준다 | 앱 요구 사항 3개 |
| 10~25분 | 모델과 호환성 | Apple 모델 표와 OCLP 지원 표를 비교한다 | 목표 버전과 근거 |
| 25~40분 | 디스크와 백업 | 용량·모델·역할을 보고 지울 수 있는 장치를 고르게 한다 | 디스크 구분표 |
| 40~60분 | 설치 미디어 | 미리 준비한 USB로 제작 전후의 구조를 설명한다 | 제작·검증 점검표 |
| 60~80분 | 부팅과 설치 | 두 메뉴를 순서대로 재현한다 | 첫 시동과 두 번째 시동 경로 |
| 80~95분 | 실패 진단 | 금지 표시와 Catalina 복귀 사례를 순차 공개한다 | 증상별 가설과 확인 방법 |
| 95~110분 | 설치 후 정리 | 패치, 내장 부팅, FileVault, 업데이트 정책을 검토한다 | 완료 판정표 |
| 110~120분 | 평가 | 사례 문제와 실습 기록지를 회수한다 | 다음 조치와 복구 계획 |

<strong>강사 준비물</strong> — 가능하면 실습용 Intel Mac, 빈 USB, 별도 백업 장치, 유선 키보드와 마우스, 유선 인터넷, 진행 중에도 볼 수 있는 휴대전화 또는 인쇄본을 준비한다. 수업 시간에는 이미 제작한 USB를 병행해서 사용한다. 이 사례의 설치 USB 기록에만 약 한 시간이 들었다.

<strong>교안 읽는 법</strong>

- <strong>실제 기록</strong>은 해당 iMac에서 관찰하거나 실행한 일이다.
- <strong>수업 절차</strong>는 처음 실습하는 학습자가 따라가기 쉬운 OCLP 화면 중심의 권장 순서다. 실제 작업에 사용한 관리자 자동화와 구분한다.
- <strong>추정</strong>은 가능한 원인이다. 재부팅 중 직접 보지 못한 화면이나 클릭을 확인된 사실로 쓰지 않는다.
- <strong>멈춤 조건</strong>이 나오면 그대로 진행하지 않는다. 현재 화면 사진과 정확한 문구부터 확보한다.

<a id="quick"></a>

## 인쇄용 한 장 요약과 부팅 선택표

<strong>첫 재시동 전에 이 부분을 휴대전화로 촬영해 둔다.</strong> 설치 중에는 이 문서나 대화창을 다시 열지 못할 수 있다.

### 세 가지 이름을 구별한다

| 보이는 항목 | 하는 일 | 언제 선택하는가 |
|---|---|---|
| `EFI Boot` 또는 이번 사례의 초록색 `USB OCLP 2.5.1` | 설치 USB에 넣은 OpenCore를 실행한다 | Apple 시동 관리자에서 먼저 |
| `Install macOS Sequoia` | USB의 Sequoia 설치 환경을 시작한다 | 첫 설치 전, OpenCore 메뉴에서 |
| `macOS Installer` | 내장 디스크에 준비된 다음 설치 단계를 실행한다 | 설치가 준비되고 재시동한 뒤, 해당 항목이 있으면 |
| `Macintosh HD` 또는 실제 시스템 볼륨 이름 | 해당 디스크의 운영체제를 시작하거나 설치 단계를 이어 간다 | 설치 중에는 진행 상태를 확인한 뒤, 완료 후에는 평소처럼 |

### 첫 시동과 재시동은 선택이 다르다

```text
[처음 설치할 때]
Mac 전원 켜기 → Option 또는 유선 PC 키보드의 왼쪽 Alt
  → Apple 시동 관리자에서 설치 USB의 EFI Boot
  → OpenCore 메뉴에서 Install macOS Sequoia
  → macOS 설치 화면에서 기존 내장 시스템 볼륨 선택
  → 파일 준비 및 자동 재시동

[내장 디스크에 설치가 준비된 뒤]
자동으로 설치가 진행되면 기다린다.
선택 화면으로 돌아오면
  → Apple 시동 관리자에서 같은 USB의 EFI Boot
  → OpenCore 메뉴에서 회색 내장 디스크의 macOS Installer
  → 설치를 계속 진행한다. 여러 번 재시동될 수 있다.
  → 설치 항목이 사라지고 설치가 끝나면 새 시스템 볼륨을 선택한다.

[바탕화면 진입 후]
버전 확인 → 패치 확인 → 내장 OpenCore 설치·검증
  → USB 없이 시동 확인 → 임시 메뉴 정리 → 앱과 백업 점검
```

> <strong>실습 중 금지할 행동</strong>  
> 데이터가 들어 있는 디스크를 지우지 않는다. 설치가 느리다는 이유만으로 전원을 끄지 않는다. 같은 이름의 `EFI Boot`를 아무거나 선택하지 않는다. USB가 작동한다는 이유로 바로 내장 EFI를 덮어쓰지 않는다. 설치와 복구에 쓰는 USB는 최종 확인까지 보관한다.

<strong>화면이 낯설 때</strong>는 버튼을 누르기 전에 화면 전체를 촬영한다. 어느 메뉴에서 어떤 아이콘을 선택했고, 다음에 어떤 문구가 나왔는지 기록한다. 사진에 개인정보나 복구 키가 보이면 공유 전에 가린다.

---

<a id="s1"></a>

## 1. 앱 요구 사항과 공식 지원 범위

### 1-1. 설치하려는 앱부터 조사한다

앱의 공식 다운로드 페이지나 App Store의 호환성 항목에서 아래 질문에 답한다.

| 확인 항목 | 기록 예시 | 판단 방법 |
|---|---|---|
| 최소 macOS 버전 | macOS 14 이상 | Sequoia 15는 버전 조건을 충족할 수 있다 |
| CPU | Intel, Universal, Apple silicon 전용 | 이 iMac에서는 Intel을 지원하는 빌드가 필요하다 |
| 그래픽과 명령어 | Metal 기능, 필요한 GPU 메모리, AVX2 등 | 운영체제를 올려도 물리 하드웨어의 한계는 남는다 |
| 계정·파일 호환성 | 라이선스, 문서 형식, 플러그인 | 앱의 구버전이나 웹 버전으로 가능한지도 조사한다 |

Apple Silicon 전용 프로그램은 Intel iMac에 새 macOS를 설치해도 실행되지 않는다. 앱 제작사가 Intel용 배포 파일을 제공하는지 먼저 확인한다. <a href="https://support.apple.com/ko-kr/102527" target="_blank" rel="noopener noreferrer">Apple의 앱 종류 구분 안내 ↗</a>

<strong>실제 기록</strong> — 최신 앱 설치가 최초 목적이었지만 최초 대상 앱의 정확한 이름과 요구 사항은 기록되지 않았다. 따라서 운영체제 설치 성공과 그 앱의 실행 성공을 별도로 평가해야 한다.

### 1-2. 공식 경로부터 이용한다

1. 화면 왼쪽 위  메뉴에서 <strong>이 Mac에 관하여</strong>를 연다.
2. 모델 이름, 연도, 메모리, 현재 macOS 버전을 기록한다.
3. Catalina에서는 <strong>시스템 환경설정 → 소프트웨어 업데이트</strong>를 연다. 최신 시스템에서는 <strong>시스템 설정 → 일반 → 소프트웨어 업데이트</strong>로 이동한다.
4. Apple의 <a href="https://support.apple.com/ko-kr/108054" target="_blank" rel="noopener noreferrer">iMac 모델 식별표 ↗</a>에서 모델 식별자로 지원 범위를 확인한다.
5. 공식 업데이트로 앱을 사용할 수 있으면 그 경로를 이용한다. <a href="https://support.apple.com/ko-kr/108382" target="_blank" rel="noopener noreferrer">Apple의 업데이트 절차 ↗</a>

```bash
sw_vers
sysctl -n hw.model
uname -m
softwareupdate --list
```

| 실제 출력 | 해석 |
|---|---|
| `10.15.8`, `19H2036` | 출발점은 Catalina였다 |
| `iMac13,1` | 2012년 후반 21.5형 iMac이다 |
| `x86_64` | 이 사례의 CPU는 Intel이다 |
| `No new software available.` | 당시 이 Mac에 제안된 공식 업데이트가 없었다 |

<strong>강사 질문</strong> — “업데이트가 없다고 나오는데 옆자리 Mac에는 새 버전이 있습니다. 왜 그럴까요?”  
<strong>해설</strong> — 공식 업데이트 목록은 기종과 현재 상태에 따라 달라진다. Apple의 <a href="https://support.apple.com/ko-kr/109033" target="_blank" rel="noopener noreferrer">macOS 버전 목록 ↗</a>과 내 기종의 지원 범위를 함께 읽는다.

### 1-3. 이 사례에서 Sequoia를 선택한 이유

| 후보 | 검토 결과 |
|---|---|
| Catalina 유지 | 공식 지원 상한이지만 필요한 앱의 요구 버전을 만족하지 못할 수 있다 |
| 이전 세대 macOS 또는 앱 구버전 | 필요한 기능과 보안 지원이 충족되면 검토할 수 있다 |
| Sequoia 15 | 해당 기종의 OCLP 지원과 기존 Fusion Drive 구성을 고려해 선택했다 |
| Tahoe 26 | OCLP 개발팀이 Fusion Drive를 한 볼륨으로 인식하지 못하는 문제를 기록했다. 이 구성에서는 제외했다 |
| 더 최신 세대 macOS | 버전 번호만으로 결정할 수 없다. Intel 지원 여부, 저장 장치, 그래픽, 패처 지원 범위를 먼저 확인한다 |

이 판단은 해당 기종과 당시의 하드웨어에 한정된다. <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/MODELS.html" target="_blank" rel="noopener noreferrer">OCLP 지원 모델 ↗</a> · <a href="https://github.com/dortania/OpenCore-Legacy-Patcher/issues/1167" target="_blank" rel="noopener noreferrer">Tahoe의 Fusion Drive 관련 개발팀 기록 ↗</a> · <a href="https://support.apple.com/en-us/149720" target="_blank" rel="noopener noreferrer">Sequoia 15.8.3의 Apple 보안 공지 ↗</a>

<strong>통과 기준</strong> — 학습자가 “이 모델이 공식적으로 지원하는 버전, 수업에서 선택한 버전, 더 최신 버전을 제외한 근거”를 스스로 설명할 수 있다.

<a id="s2"></a>

## 2. Mac 사양과 Fusion Drive 진단

### 2-1. 사양을 직접 읽는다

<strong>수업 절차</strong> — Option 키를 누른 채  메뉴를 열어 <strong>시스템 정보</strong>를 선택한다. 하드웨어, 그래픽/디스플레이, 저장 장치 항목을 순서대로 확인한다. 공개 수업에서는 일련번호가 보이지 않도록 주의한다.

| 구성 | 이 iMac에서 확인한 값 | 판단에 사용한 이유 |
|---|---|---|
| CPU | Intel Core i7, 3.1GHz, 4코어 | Intel 앱 지원 여부와 패처 선택 |
| RAM | 16GB | 동시에 실행할 앱과 여유 메모리 평가 |
| 그래픽 | NVIDIA GeForce GT 650M, 512MB | Kepler 계열 그래픽 패치와 가속 확인 |
| 내장 SSD | 약 121.3GB | Fusion Drive의 빠른 저장 장치 |
| 내장 HDD | 약 1TB | 같은 Fusion Drive의 두 번째 저장 장치 |
| 내장 논리 공간 | 약 1.12TB | macOS가 하나의 저장 공간으로 사용 |
| 시작 시 여유 | 약 688.6GB | 설치 앱, 임시 파일, 스냅샷 여유 확인 |
| 전원 | AC 전원 | 장시간 설치에 필요한 전원 확인 |

```bash
sysctl -n machdep.cpu.brand_string
sysctl -n hw.memsize
system_profiler SPDisplaysDataType
df -h /
diskutil list internal physical
diskutil info /
```

`hw.memsize`는 바이트 단위다. 이 사례에서는 `17179869184`가 나왔고, 이를 1,024로 세 번 나누면 16GiB다. `df -h`에 보인 약 641GiB와 디스크 유틸리티의 약 689GB는 단위를 달리 표시한 같은 규모의 공간이다.

### 2-2. 디스크가 몇 개인지 그림으로 설명한다

```text
내장 SSD 약 121GB ─┐
                    ├─ APFS Fusion 컨테이너 약 1.12TB
내장 HDD 약 1TB ───┘    ├─ 시스템 볼륨과 데이터 볼륨
                         ├─ Preboot   시동에 필요한 파일
                         ├─ Recovery  복구 환경
                         └─ VM        가상 메모리 등

자료용 외장 디스크 A 1TB  ── 실습 대상에서 제외
자료용 외장 디스크 B 2TB  ── 실습 대상에서 제외
설치용 USB 약 31.5GB      ── 소유자가 삭제를 승인한 유일한 장치
```

<strong>개념 설명</strong> — APFS 컨테이너는 여러 볼륨이 저장 공간을 나누어 쓰는 단위다. EFI 파티션은 부팅 프로그램을 보관하는 작은 영역이다. Fusion Drive에서는 물리 디스크마다 EFI가 있을 수 있다. 두 개의 EFI 중 어디에 어떤 OpenCore가 있는지 따로 확인해야 한다.

<strong>실수 방지</strong> — 이 사례에는 내장 1TB HDD와 외장 1TB 자료 디스크가 동시에 있었다. 용량만으로 두 장치를 구별할 수 없다. USB도 재시동 후 장치 번호가 바뀌었다. `disk0`, `disk1` 같은 번호를 교재에서 그대로 복사해 선택하면 안 된다.

### 2-3. 관리자가 확인할 위험 신호

- SSD와 HDD가 하나의 Fusion 컨테이너로 표시되는지 확인한다.
- 내장 저장 장치 두 개의 SMART 상태를 각각 확인한다. 이 사례에서는 모두 `Verified`였다. 이 결과만으로 모든 고장을 배제할 수는 없다.
- 저장 장치가 갑자기 사라지거나 반복적으로 연결이 끊기면 설치를 멈춘다.
- 예상과 달리 기존 Fusion Drive가 두 개의 별도 볼륨으로 보이면 지우거나 합치지 않는다.
- 설치에 필요한 공간은 설치 프로그램이 요구하는 값과 실제 남은 공간을 비교한다. USB 용량을 내장 디스크 여유 공간으로 계산하지 않는다.

<strong>통과 기준</strong> — 내장 디스크를 고르는 질문에 “1TB짜리” 대신 “현재 시스템이 들어 있는 내장 APFS 볼륨 그룹”이라고 설명할 수 있다.

<a id="s3"></a>

## 3. 백업, USB 식별, 복구 준비

### 3-1. ‘중요한 파일이 외장에 있다’는 말의 의미

<strong>실제 기록</strong> — Time Machine의 백업 대상이 설정돼 있지 않았다. 사용자는 중요 자료를 외장 디스크에 보관하고 있고 해당 디스크를 건드리지 말라고 요청했다. 설치용 USB에 대해서만 삭제를 승인했다. 전체 시스템을 복구할 수 있는 백업을 실습에서 검증한 것은 아니다.

<strong>수업 절차</strong>

1. 원본이 한 장치에만 있는 파일과 다른 장치에도 복사된 파일을 구별한다.
2. 내장 디스크의 바탕화면, 문서, 사진 보관함, 로컬 메일, 프로그램별 작업 데이터, 라이선스와 계정 복구 수단을 점검한다.
3. 소유자가 허용한 독립된 백업 장치에 백업한다. 사용 중인 자료 디스크를 백업용으로 바꾸면서 지우지 않는다.
4. 소유자가 대표 문서와 사진을 실제로 열어 보고, 가능하면 다른 위치로 복원해 검사한다.
5. 작업자는 백업 날짜와 복원 시험 결과만 기록한다. 암호와 복구 키는 기록지에 적지 않는다.
6. 자료용 디스크는 소유자가 Finder에서 추출을 완료한 후 물리적으로 분리해 두는 편이 안전하다. 사용 중이라는 경고가 나타나면 관련 앱부터 종료한다.
7. 복구에 필요한 키보드, 네트워크, 전원, 로그인 방법을 확보한다. <a href="https://support.apple.com/ko-kr/104984" target="_blank" rel="noopener noreferrer">Apple의 Time Machine 백업 안내 ↗</a>

```bash
tmutil destinationinfo
tmutil latestbackup
tmutil status
fdesetup status
```

`No destinations configured`는 Time Machine 대상이 설정되지 않았다는 의미다. 다른 종류의 백업 유무까지 알려 주지 않는다. `Running = 0`은 현재 백업 작업이 실행 중이지 않다는 의미다. 최근 백업이 성공했다는 증거로 사용할 수 없다.

### 3-2. 설치용 USB는 연결 전후를 비교한다

1. <strong>32GB 이상</strong>의 비워도 되는 USB를 준비한다. 최신 Sequoia 설치 파일과 패치를 담기에는 16GB가 부족할 수 있다. <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/INSTALLER.html" target="_blank" rel="noopener noreferrer">OCLP 설치 미디어 사양 ↗</a>
2. USB를 연결하기 전 디스크 유틸리티에서 <strong>보기 → 모든 기기 보기</strong>를 선택한다.
3. USB를 연결한다. 새롭게 나타난 물리 장치와 그 아래 볼륨을 찾는다.
4. 이동식 USB인지, 외장인지, 용량과 볼륨 이름이 일치하는지 확인한다. 필요하면 아래의 읽기 전용 명령을 이용한다.
5. 소유자에게 전체 USB가 지워진다는 점과 현재 사용량을 알린다. 백업한 뒤 명확한 동의를 받는다.

```bash
diskutil list external physical
diskutil info "/Volumes/DISK_IMG"
```

두 번째 줄의 `DISK_IMG`는 사례의 실제 볼륨 이름이다. 다른 Mac에서는 Finder에 보이는 자신의 USB 이름을 사용한다. 출력에서 `Device Location`, `Protocol`, `Removable Media`, `Volume Name`, `Disk Size`, `Volume UUID`, `Part of Whole`을 본다.

| 확인한 항목 | 실습 USB | 해석 |
|---|---|---|
| 제품 표기와 표시 용량 | 32GB급, 실제 표시 31.5GB | 제품 표기와 실제 표시가 약간 다를 수 있다 |
| 볼륨 이름 | `DISK_IMG` | 작업 후에는 `Install macOS Sequoia`로 바뀐다 |
| 기존 형식 | FAT32, MBR 계열 파티션 맵 | 설치 과정에서 다시 구성된다 |
| 사용 중인 공간 | 약 885MB | 꽂았다는 사실만으로 삭제에 동의한 것은 아니다 |
| 연결 | 외장 USB, 이동식 | 자료용 외장 디스크도 USB일 수 있어 여러 조건을 대조한다 |

<strong>강사용 확인 문장</strong> — “지금 새로 연결한 31.5GB USB 전체가 지워집니다. 약 885MB가 사용 중입니다. 이 장치만 지우고 진행해도 될까요?”

> <strong>멈춤 조건</strong> — 연결한 장치가 둘 이상 늘었거나, 같은 이름의 볼륨이 둘이거나, 사용 중인 파일을 확인할 수 없거나, 소유자 동의가 불분명하면 지우기 단계로 넘어가지 않는다.

### 3-3. 재시동 전 복구 계획을 작성한다

- 현재 정상 부팅되는 운영체제와 로그인 계정을 기록한다.
- FileVault를 사용하는 경우 잠금 해제 수단을 소유자가 직접 확인한다.
- 문제가 생기면 USB의 OpenCore를 통해 내장 시스템으로 돌아갈 수 있도록 설치 USB를 보관한다.
- 백업에서 무엇을 어디로 복원할지 정한다. 복원에 시간이 걸리므로 수업 종료 시각에 맞춰 무리하게 진행하지 않는다.
- 다른 컴퓨터나 휴대전화에서 열어 볼 수 있는 강의 자료를 준비한다.

<a id="s4"></a>

## 4. OCLP와 Sequoia 설치 앱 준비

### 4-1. 서로 다른 구성요소 이해하기

| 이름 | 역할 | 설치 또는 저장 위치 |
|---|---|---|
| OpenCore Legacy Patcher | 이 Mac에 맞는 부팅 구성을 만들고 필요한 하드웨어 패치를 관리한다 | 응용 프로그램 폴더 |
| OpenCore | macOS보다 먼저 실행되어 호환되는 부팅 환경을 준비한다 | 처음에는 USB의 EFI, 나중에는 내장 EFI |
| `InstallAssistant.pkg` | Apple의 전체 설치 앱을 Mac에 준비하는 배포 패키지다 | 실행 후 설치 앱이 응용 프로그램 폴더에 생긴다 |
| `Install macOS Sequoia.app` | 설치 USB 제작에 사용하는 Apple 설치 앱이다 | 응용 프로그램 폴더와 완성된 USB |
| 설치 후 루트 패치 | 그래픽과 Wi-Fi 등 기본 지원이 끝난 기능을 복원한다 | 새 macOS 시스템에 적용된다 |

<strong>기억할 문장</strong> — 패처 앱을 설치하는 것, USB에 OpenCore를 넣는 것, 새 macOS를 설치하는 것, 하드웨어 패치를 적용하는 것은 각각 따로 확인한다.

### 4-2. 설치 파일을 준비한다

1. <a href="https://github.com/dortania/OpenCore-Legacy-Patcher/releases/latest" target="_blank" rel="noopener noreferrer">OCLP 공식 프로젝트의 정식 릴리스 ↗</a>를 연다. 작성자가 `dortania`인지 확인한다.
2. 수업일에 해당 Mac과 목표 macOS를 지원하는 정식 버전을 고른다. 사례 재현용 버전은 <a href="https://github.com/dortania/OpenCore-Legacy-Patcher/releases/tag/2.5.1" target="_blank" rel="noopener noreferrer">OCLP 2.5.1 배포 페이지 ↗</a>에서 확인할 수 있다.
3. 설치용 `OpenCore-Patcher.pkg`를 받는다. 제거 도구나 자동 패치용 패키지를 처음 실행할 앱으로 선택하지 않는다.
4. 패키지를 열어 설치하고 응용 프로그램에서 OpenCore Legacy Patcher를 실행한다. 관리자 인증은 본인이 Mac의 인증 창에서만 진행한다.
5. 같은 Mac에서 만드는 경우 감지된 대상이 `iMac13,1`인지 확인한다. 다른 컴퓨터에서 USB를 제작한다면 설정에서 <strong>실제 설치할 Mac</strong>의 기종을 지정한다.
6. <strong>Create macOS Installer → Download macOS Installer</strong>로 이동해 호환성 검토를 마친 정식 Sequoia를 선택한다. 베타와 RC는 일반 수업에서 제외한다.
7. 이미 Apple 설치 앱이 있다면 <strong>Use existing macOS Installer</strong> 또는 해당 버전의 기존 설치 앱 선택 메뉴로 이동한다. 같은 파일을 중복 다운로드할 필요가 없다.

버전에 따라 버튼 이름이나 배치가 다를 수 있다. 항상 <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/INSTALLER.html" target="_blank" rel="noopener noreferrer">제작 화면 안내 ↗</a>와 대조한다.

### 4-3. 사례에서 실제로 사용한 검증 절차

<strong>실제 기록</strong> — Apple의 정식 업데이트 카탈로그를 조회해 Sequoia 15.8.3, 빌드 `24H241`에 해당하는 전체 설치 파일을 확인했다. 잘못 조합한 카탈로그 주소는 HTTP 404를 반환했다. 주소를 고쳐 Apple의 메타데이터에서 빌드와 크기를 다시 확인했다. 이 단계의 오류는 Mac의 설치 호환성을 판정하는 결과가 아니다.

| 자료 | 확인한 내용 |
|---|---|
| OCLP 설치 패키지 | 약 738MB, 배포처 SHA-256 일치, 개발자 서명과 Apple 공증 확인 |
| Apple 설치 패키지 | 15,667,278,673바이트, Apple 서명 확인 |
| 자동 패치 지원 패키지 | 배포처 SHA-256 일치. 별도 패키지 서명은 없었다 |
| Metal 라이브러리 지원 파일 | 해당 빌드와 일치, 해시와 개발자 서명 확인 |
| KDK 지원 파일 | 디스크 이미지 해시 및 안쪽 패키지의 Apple 서명 확인 |

<strong>실습 예시</strong> — 파일이 다운로드 폴더 바로 아래에 있는 경우만 아래 경로가 맞는다. 실제 위치가 다르면 터미널에서 명령과 공백을 입력한 뒤 Finder에서 파일을 끌어다 놓아 경로를 넣는다. 파일이 없으면 임의의 사이트에서 같은 이름의 파일을 구하지 않는다.

```bash
pkgutil --check-signature "$HOME/Downloads/OpenCore-Patcher.pkg"
spctl -a -t install -vv "$HOME/Downloads/OpenCore-Patcher.pkg"
shasum -a 256 "$HOME/Downloads/OpenCore-Patcher.pkg"
pkgutil --check-signature "$HOME/Downloads/InstallAssistant.pkg"
```

- <strong>서명</strong>은 누가 서명했고 패키지가 변경됐는지를 판단하는 데 쓴다.
- <strong>공증 확인</strong>은 macOS의 배포 검증 결과를 보는 절차다. Apple이 이 Mac의 비공식 업그레이드를 보증한 것은 아니다.
- <strong>해시</strong>는 비교 대상을 신뢰할 수 있을 때 파일의 일치 여부를 확인한다. 같은 출처의 해시가 맞는다는 사실만으로 서명을 대체할 수 없다.
- <strong>수업 권장 방식</strong>은 OCLP의 자동 다운로드와 제작 절차를 이용하는 것이다. 수동 지원 패키지 추가는 아래 사례 설명에 한정한다.

### 4-4. 실제 오류 하나씩 분리하기

| 증상 | 당시 확인한 내용 | 다음 행동 |
|---|---|---|
| 기본 실행 환경이 시작되지 않음 | 당시 Catalina에서 작업 도구의 제한 환경 초기화 오류가 발생했다 | 필요한 조회만 실행 권한을 받아 다시 시도했다. 일반 사용자의 필수 절차는 아니다 |
| Apple 카탈로그에서 404 | 사용한 조회 주소가 유효하지 않았다 | 정식 배포 경로와 제품 정보를 다시 대조했다 |
| 설치 도구가 예외와 함께 종료 | 상대 경로를 사용한 패키지 실행이 실패했다 | 내장 임시 폴더에 복사한 뒤 전체 경로로 실행해 성공했다. 경로와 권한 중 무엇이 단일 원인이었는지는 확정하지 않았다 |
| 패키지 설치 성공 후 버전이 Catalina로 유지 | 설치 앱만 준비된 단계였다 | 응용 프로그램 폴더에서 두 앱을 확인하고 USB 제작으로 진행했다 |

<strong>통과 기준</strong> — 패처 앱이 열리고, 설치 대상으로 고른 모델이 맞고, Sequoia 설치 앱이 준비됐다. 이 시점에서 내장 macOS 버전이 바뀌지 않아도 정상이다.

<a id="s5"></a>

## 5. 설치 USB 제작과 검증

### 5-1. Apple 설치 미디어를 기록한다

1. 필요 없는 외장 장치를 분리하고 승인받은 설치 USB를 연결한다.
2. OCLP에서 <strong>Create macOS Installer</strong>를 열고 준비한 Sequoia 설치 앱을 고른다.
3. 대상 목록에서 <strong>이름·용량·연결 방식</strong>을 실습 기록지와 다시 대조한다.
4. USB 전체를 지운다는 마지막 경고에서 멈춘다. 강사는 화면의 장치가 맞는지 학습자가 소리 내어 설명하게 한다.
5. 대상이 일치하면 제작을 시작한다. 인증 요청은 사용자가 직접 확인한다.
6. 진행 표시가 바뀔 때마다 단계를 기록한다. USB를 뽑거나 잠자기 상태로 전환하지 않는다.
7. 설치 미디어가 준비됐다는 결과를 확인한다. OCLP가 OpenCore를 설치할지 물으면 다음 절로 이어 간다.

| 진행 표시 | 의미 | 학습자가 할 일 |
|---|---|---|
| `Erasing disk` | 승인한 USB를 초기화하는 중 | 100%가 되어도 빼지 않는다 |
| `Copying essential files` | 필수 파일 준비 | 기다린다 |
| `Copying the macOS RecoveryOS` | 복구 환경 복사 | USB 분리 금지 |
| `Making disk bootable` | 시동에 필요한 구조 준비 | 권한 오류가 있는지 확인 |
| `Copying to disk` | 설치 데이터 복사 | 100% 뒤에도 최종 결과를 기다린다 |
| `Install media now available` | Apple 도구가 미디어 제작 성공을 보고 | OpenCore가 같은 USB에 들어갔는지 별도 확인 |

### 5-2. 첫 실패를 수업에 활용한다

<strong>실제 기록</strong> — USB 초기화 100% 직후 `.IAPhysicalMedia`라는 파일을 저장할 수 없다는 오류가 나왔다. 부팅 준비도 실패했다. 화면에는 `Operation not permitted`가 포함됐다.

<strong>판단 과정</strong>

1. USB 초기화는 성공했다. 따라서 “초기화 자체가 실패했다”는 가설을 먼저 제외했다.
2. 표시된 경로가 USB의 설치 볼륨이라는 사실을 확인했다.
3. 초기화 전후에 USB의 이름과 식별자가 달라진 점을 확인했다. 새 EFI와 설치 파티션을 기록했다.
4. 대상이 원래 승인받은 USB임을 다시 확인한 뒤, Mac에서 직접 열리는 터미널로 Apple 제작 도구를 실행했다. 사용자가 관리자 인증과 이동식 볼륨 접근 요청을 직접 처리할 수 있게 했다.
5. Apple 도구의 완료 문구와 종료 상태를 확인했다. 다시 만든 미디어를 원본과 대조했다.

<strong>재현 수업에서의 순서</strong> — 먼저 공식 패처 화면에서 동일한 접근 요청이 있는지 확인한다. 필요하면 시스템 설정의 개인정보 보호 항목에서 작업 앱의 이동식 볼륨 접근 권한을 확인한다. Catalina에서는 <strong>시스템 환경설정 → 보안 및 개인 정보 보호 → 개인 정보 보호 → 파일 및 폴더</strong>, 최신 버전에서는 <strong>시스템 설정 → 개인정보 보호 및 보안 → 파일 및 폴더</strong>를 확인한다. 필요 없는 앱에 전체 디스크 접근 권한을 주지 않는다.

터미널에서 `Password:`가 표시되면 입력 문자가 보이지 않는 것이 일반적이다. 다른 사람에게 암호를 전달하지 않는다. Apple의 명령줄 제작 방법은 <a href="https://support.apple.com/ko-kr/101578" target="_blank" rel="noopener noreferrer">시동 가능한 macOS 설치 프로그램 생성하기 ↗</a>에서 확인한다. 이 방법도 대상 USB를 지운다.

### 5-3. 같은 USB에 OpenCore를 추가한다

1. OCLP 기본 화면으로 돌아와 <strong>Build and Install OpenCore</strong>를 누른다.
2. 모델을 한 번 더 확인한 뒤 <strong>Build OpenCore</strong>를 진행한다.
3. 빌드가 끝나면 <strong>Install OpenCore</strong>를 누른다. 빌드 완료만으로는 실제 USB에 복사되지 않는다.
4. 처음 제작하는 단계에서는 방금 만든 <strong>설치용 USB 물리 장치</strong>를 선택한다.
5. 그 USB 아래의 EFI 파티션을 선택한다. 내장 SSD나 내장 HDD의 EFI는 이 단계의 대상이 아니다.
6. 성공 메시지를 확인하고 USB를 연결한 채 둔다. 재시동 전에 부팅 선택표를 먼저 준비한다.

<a href="https://dortania.github.io/OpenCore-Legacy-Patcher/BUILD.html" target="_blank" rel="noopener noreferrer">OCLP의 OpenCore 빌드 및 설치 절차 ↗</a>

```text
완성된 USB ── 이 사례의 실제 구조
├─ EFI 파티션 약 210MB
│  ├─ System/Library/CoreServices/boot.efi
│  └─ EFI/OC/
│     ├─ OpenCore.efi
│     ├─ config.plist
│     └─ Kexts 등
└─ Install macOS Sequoia 볼륨 약 31.1GB
   ├─ Apple 설치 앱, 복구 환경과 시동 파일
   └─ Library/Packages/ 아래의 설치 지원 자료
```

<strong>왜 두 영역이 필요한가?</strong> Apple 설치 프로그램은 운영체제를 설치한다. 이 Mac의 호환성 준비는 OpenCore가 먼저 실행되어 담당한다. Apple 설치 앱이 Finder에 보이는 것만으로는 OpenCore가 준비됐는지 알 수 없다.

### 5-4. 고급 사례 설명과 완료 판정

이번에는 일부 단계를 명령줄로 처리했다. OCLP의 빌드 임시 폴더는 앱이 종료되면 정리돼 첫 번째 빌드 결과를 예상 위치에서 찾지 못했다. 다시 빌드해 결과를 별도 작업 폴더에 보존했다. 실제 모델에 맞춘 파일을 USB의 EFI에 넣고 다음 항목을 대조했다.

| 검증 항목 | 이 사례의 결과 |
|---|---|
| 구성 파일의 대상 모델 | `iMac13,1` |
| 패처 버전과 구성 파일 형식 | OCLP 2.5.1, 속성 목록 검사 통과 |
| 시동 메뉴 | 표시 활성화, 기본 대기 5초 |
| EFI 복사 결과 | 빌드 원본과 USB의 파일 173개 대조 통과 |
| 보조 파일 | `AutoPkg-Assets.pkg`, `MetallibSupportPkg.pkg`, `KDK.pkg` 복사 후 대조 |
| 대용량 이미지 | 설치 앱 원본과 USB의 `SharedSupport.dmg`에 대한 SHA-256 일치 |

173개라는 숫자는 이 장비의 빌드 결과다. 다른 기종에 적용할 합격 기준은 아니다. KDK를 USB에 넣었어도 설치 후 패치 기록에는 이 구성에서 실제 KDK 사용이 필요하지 않았다고 나왔다. 패키지 보유 여부와 패치에 사용한 결과를 구별한다.

### 5-5. 시간이 오래 걸릴 때 보는 지표

실제 작업에서는 USB 사용량이 약 1.9GB에서 다시 줄기도 했고, 복사 진행률이 10%인 시점에 약 17.2GB가 이미 사용 중으로 잡히기도 했다. 파일을 미리 할당하거나 복사 단계가 바뀔 수 있기 때문이다.

- 진행 표시가 몇 분간 멈춰 보여도 작업 완료와 실패 중 어느 쪽도 단정하지 않는다.
- 터미널 또는 패처의 최근 메시지, 인증 창 유무, 활성 상태 보기의 디스크 활동을 함께 본다.
- 읽기·쓰기가 계속되면 기다린다. 명시적 실패 문구가 나오면 마지막 단계와 원문을 기록한다.
- 완료 후 설치 USB 볼륨이 보이는지 확인한다. 파일 수와 해시 검증은 고급 시연에서 수행한다.

<strong>통과 기준</strong> — Apple 설치 미디어와 OpenCore 설치가 각각 성공했다. 어느 USB를 사용했고 어떤 기종용으로 만들었는지 설명할 수 있다.

<a id="s6"></a>

## 6. 시동 선택 화면이 열리지 않을 때

### 6-1. 먼저 평범한 시동 방법으로 시도한다

1. 문서 저장과 앱 종료를 마친다. 재시동 중에는 원격 지원 대화도 끊길 수 있다.
2. 설치 USB를 유지하고 유선 키보드를 본체 USB 포트에 직접 연결한다.
3. Intel Mac의 경우 전원을 켠 직후 <strong>Option(⌥)</strong>을 길게 누른다. Windows 키보드에서는 <strong>왼쪽 Alt</strong>가 해당한다.
4. 키보드가 너무 일찍 눌린 키를 인식하지 못하는 경우가 있다. 정상 종료 후 전원을 다시 켜고 키보드 표시등이 깜박이거나 몇 초가 지난 시점에 눌러 본다.
5. 부팅 디스크 목록이 열리면 키를 놓는다. 목록이 완성될 때까지 잠시 기다린다.

| Apple 키보드 | PC 키보드에서 보통 대응하는 키 | 수업에서 쓰는 시점 |
|---|---|---|
| Option ⌥ | 왼쪽 Alt | Intel Mac의 시동 관리자 열기 |
| Command ⌘ | Windows 로고 키 | Command 조합을 쓰는 Mac 기능 |
| Return | Enter | 선택 확정 |
| 방향키 | 방향키 | OpenCore 자동 선택 전에 항목 이동 |

키를 바꾸는 프로그램이나 키보드 펌웨어에 따라 실제 동작이 다를 수 있다. 이 절차는 Intel Mac용이다. Apple Silicon의 전원 버튼 길게 누르기 방식과 섞지 않는다. <a href="https://support.apple.com/ko-kr/102603" target="_blank" rel="noopener noreferrer">Apple의 시동 키 안내 ↗</a>

### 6-2. 실제로는 무엇이 실패했는가

| 시도 | 관찰 결과 | 다음 판단 |
|---|---|---|
| 무선 키보드로 Option 유지 | 기존 Catalina로 돌아왔다 | 무선 연결 시점을 의심했다 |
| 유선 Windows 키보드로 왼쪽 Alt 유지 | 선택 화면이 여전히 열리지 않았다 | 무선 키보드만의 문제라고 단정할 수 없었다 |
| USB를 다음 한 번의 부팅 대상으로 지정 | 첫 시도는 EFI 설정 읽기 권한이 차단됐다 | 터미널에서 USB를 다시 읽어 확인했다 |
| 관리자 인증 후 `bless --nextonly` 방식 재시도 | 부팅 속성 변경이 거부됐다. 기록된 오류는 `0xe00002e2`였다 | 이 설정은 성공하지 않았다. 그대로 재시동하면 자동으로 USB가 선택될 것으로 기대할 수 없었다 |
| 펌웨어 암호 상태 확인 후 시동 관리자 표시 설정 | 저장값이 `true`였고 기존 기본 시동 대상은 유지됐다 | 키를 누르지 않고 선택 화면으로 진입할 수 있는 경로를 마련했다 |

### 6-3. 강사 전용 심화 사례 — 설치 중에만 시동 선택 화면 표시

> <strong>주의</strong> — 다음은 이 Intel iMac에서 실제로 사용한 비공식 펌웨어 설정이다. Apple이 일반 사용자에게 안내하는 표준 설치 단계가 아니다. 정상적으로 Option이 작동하면 건너뛴다. 키보드나 마우스로 메뉴를 조작할 수 없거나, 관리자 권한·복구 계획이 없다면 설정하지 않는다. 한 번만 표시된다고 가정하면 안 된다.

먼저 조회한다. 두 번째 명령은 관리자 인증이 필요할 수 있다.

```bash
nvram manufacturing-enter-picker
sudo firmwarepasswd -check
```

기존 값이 이미 있다면 변경하지 말고 원래 설정을 확인한다. 펌웨어 암호가 활성화돼 있거나 상태가 불명확하면 중단한다. 이 사례에서는 암호가 꺼져 있었고 해당 변수가 없었다. 소유자 승인 후 아래 설정을 사용했다.

```bash
sudo nvram manufacturing-enter-picker=true
nvram manufacturing-enter-picker
```

이 설정의 목적은 <strong>선택 화면을 나타내는 것</strong>이다. 특정 USB나 올바른 OpenCore를 알아서 선택하지 않는다. 사용 후에는 [11단계](#s11)에서 이 실습으로 만든 변수만 삭제한다. 다른 NVRAM 값을 모두 지우는 명령은 사용하지 않는다.

<a href="https://osxdaily.com/2021/02/26/make-intel-mac-boot-startup-manager/" target="_blank" rel="noopener noreferrer">관련 비공식 사례와 펌웨어 암호 주의점 ↗</a>

<a id="s7"></a>

## 7. 금지 표시와 구형 OpenCore 구별

### 7-1. 금지 표시가 나온 순간을 먼저 묻는다

<strong>학습자 상황</strong> — “Install macOS Sequoia를 골랐는데 바로 원에 사선이 그어진 표시가 뜹니다.”

1. 설치 앱을 선택한 직후인지, Apple 로고와 진행 막대가 나타난 한참 뒤인지 확인한다.
2. 첫 화면에서 바로 Apple 설치 프로그램을 선택했는지 질문한다.
3. `EFI Boot`를 골랐다면 몇 개가 보였고 어떤 아이콘이었는지 확인한다.
4. 다음 화면에 다른 메뉴가 나타났는지, 몇 초 만에 넘어갔는지 확인한다.
5. 즉시 표시된 금지 기호는 현재 부팅 경로에서 호환되지 않는 OS로 판정됐을 가능성이 있다. 기존 디스크를 지우는 조치로 넘어가지 않는다.

<a href="https://support.apple.com/ko-kr/101666" target="_blank" rel="noopener noreferrer">Apple의 금지 기호 설명 ↗</a> · <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/TROUBLESHOOT-MISC.html" target="_blank" rel="noopener noreferrer">OCLP의 금지 기호와 USB 무결성 진단 ↗</a>

### 7-2. 이 사례에서 발견한 결정적 차이

부팅 도구의 앱 버전과 실제 실행 중인 부팅 프로그램은 다를 수 있다. 사용자는 새 앱을 설치했지만, 내장 디스크에는 2021년에 만든 구형 OpenCore도 남아 있었다.

| 비교 항목 | 당시 내장 SSD의 구형 EFI | 새로 만든 설치 USB의 EFI |
|---|---|---|
| 패처 빌드 | 0.3.3, 2021년 12월 | 2.5.1, 2026년 12월 |
| 구성 파일의 OpenCore 버전 | 0.7.6 | 1.0.4 |
| Lilu 드라이버 | 1.5.8 | 1.7.1 |
| 선택 메뉴 대기 | 5초 | 5초 |
| 설치 시 용도 | 이번 Sequoia 실습에서 선택하지 않음 | 먼저 진입할 부팅 환경 |

금지 표시 뒤 돌아온 Catalina에서는 구형 패처와 Lilu 1.5.8이 감지됐다. USB와 내장 EFI를 읽기 전용으로 확인해 서로 다른 구성이 있음을 확인했다. <strong>실패한 순간에 정확히 어떤 아이콘을 클릭했는지는 기록에 남지 않았다.</strong> 구형 EFI를 거쳤거나 USB의 OpenCore를 거치지 않은 경로가 유력했다.

### 7-3. 화면에서 구별할 수 있게 바꾼 방법

1. 자료용 외장 디스크를 제외하고, 설치 USB와 내장 EFI의 고유 식별자를 대조했다.
2. 설치 USB에만 초록색 <strong>USB</strong> 아이콘과 <strong>USB OCLP 2.5.1</strong> 이름표를 추가했다.
3. 변경 전후에 `boot.efi`, `OpenCore.efi`, `config.plist`의 해시가 동일한지 확인했다.
4. 재시동 시 먼저 새 USB 표시를 선택하도록 안내했다. 두 번째 메뉴에서 설치 앱을 선택했다.

초록색 아이콘은 이 강의를 위한 사례에서 추가한 식별 표지다. 일반 OCLP 설치 USB에는 다른 아이콘이나 `EFI Boot`만 표시될 수 있다. 일부 구형 Mac은 아이콘 형식에도 제한이 있다. <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/ICNS.html" target="_blank" rel="noopener noreferrer">OCLP의 아이콘 설명 ↗</a>

<strong>강사 질문</strong> — “새 패처 앱을 실행한 기록이 있습니다. 지금도 새 부팅 프로그램이 실행 중이라고 확신할 수 있을까요?”  
<strong>정답</strong> — 확인이 더 필요하다. 실제 부팅 경로, 해당 EFI의 구성, 로드된 드라이버를 대조한다. 이름이 같은 EFI가 여러 개라면 먼저 구별한 뒤 다시 시도한다.

<strong>멈춤 조건</strong> — 새 OpenCore를 확실히 거친 상태에서도 금지 표시가 반복되면 사진을 남긴다. 로고와 진행 막대 뒤에 발생했다면 USB 무결성과 포트, 설치 파일, 다른 USB로 제작할 필요가 있는지도 조사한다. 동일한 순서로 계속 전원만 껐다 켜지 않는다.

<a id="s8"></a>

## 8. 첫 설치와 여러 차례의 재시동

### 8-1. 첫 번째 메뉴 — Apple 시동 관리자

정상적으로 Option 키가 작동하면 전원을 켜고 해당 키를 길게 누른다. [6단계](#s6)의 임시 표시 설정이 적용된 이 사례에서는 키를 누르지 않고 시동 관리자가 나타나기를 기다렸다.

```text
[수업용 모식도 · 실제 순서와 아이콘은 다를 수 있음]

  내장 macOS       구형 EFI Boot       USB OCLP 2.5.1       Install macOS Sequoia
                                       ↑ 여기부터 진입
```

- <strong>선택</strong> — 새로 만든 설치 USB의 OpenCore 항목. 일반적인 이름은 `EFI Boot`다.
- <strong>이 단계에서 피할 선택</strong> — Apple 시동 관리자에서 `Install macOS Sequoia`를 곧바로 실행하면 구형 Mac에 필요한 호환성 준비를 건너뛸 수 있다.
- 선택 후 Enter를 누른다. 비슷한 아이콘이 여러 개면 화면 사진과 USB 식별표를 대조한다.

### 8-2. 두 번째 메뉴 — OpenCore

```text
[첫 설치 때의 OpenCore 화면 예]

  Macintosh HD       Install macOS Sequoia
                      ↑ 처음 설치를 시작한다
```

이 사례의 대기 시간은 5초였다. 화면이 나타나면 먼저 방향키를 눌러 선택 항목을 확인한다. <strong>처음 설치할 때만</strong> `Install macOS Sequoia`를 고른다. 메뉴가 보이지 않는다면 패처 설정, 연결한 USB, 처음 선택한 EFI부터 확인한다.

### 8-3. 설치 대상 고르기

1. 언어 선택 화면이 나타나면 사용할 언어를 고른다.
2. macOS 유틸리티 화면이 나오면 <strong>macOS Sequoia 설치</strong>를 고르고 계속한다.
3. 사용자가 약관을 검토하고 동의 여부를 직접 결정한다.
4. 설치 대상에 기존 시스템 볼륨이 보이는지 확인한다. 이 실습을 시작할 때의 이름은 `Macintosh HD`였다.
5. 잠겨 있다면 소유자가 기존 Mac의 로그인 암호로 해제한다. 잠금 해제가 되지 않으면 멈춘다.
6. 내장 디스크의 역할과 용량을 확인하고 기존 시스템 볼륨을 선택한다. 데이터 보존 업그레이드에서는 디스크 유틸리티의 <strong>지우기</strong>, <strong>파티션 삭제</strong>, <strong>Fusion Drive 재생성</strong>을 실행하지 않는다.
7. 설치를 시작한다. 진행 막대, 예상 시간, 처음 자동 재시동한 시각을 기록한다.

> <strong>이름만으로 설치 대상을 고르지 않는다.</strong>  
> 이 사례에서 처음 시스템 볼륨 이름은 `Macintosh HD`였지만 설치 후 시스템 역할의 볼륨은 `Macintosh HD - Data`로 표시됐다. 데이터 역할의 볼륨은 별도로 존재했다. 이름이 달라져도 현재 시동한 볼륨, 시스템·데이터 역할과 APFS 볼륨 그룹을 함께 확인해야 한다. 실습 장비에서 설치 대상이 불분명하면 지우거나 이름을 바꾸지 말고 중단한다.

### 8-4. 첫 재시동 이후부터 달라지는 선택

설치 앱은 내장 디스크에 다음 단계를 준비하고 재시동할 수 있다. 이때 USB를 뽑지 않는다. 이미 자동으로 설치가 진행 중이면 조작하지 않는다.

| 보이는 화면 | 다음 행동 |
|---|---|
| Apple 로고와 설치 진행 막대가 계속 움직임 | 기다린다. 재시동이 여러 번 일어날 수 있다 |
| Apple 시동 관리자가 다시 나타남 | 앞서 검증한 설치 USB의 OpenCore로 들어간다 |
| OpenCore에 회색 디스크로 `macOS Installer` 표시 | 해당 항목을 선택해 내장 설치를 이어 간다 |
| 설치 앱의 첫 화면이 다시 열림 | 설치를 새로 시작하지 말고, 정상 종료 또는 재시동 후 올바른 내장 설치 항목을 확인한다 |
| `macOS Installer`가 사라지고 내장 시스템만 남음 | 설치 진행 상태와 대상 이름을 대조하고 새 내장 시스템으로 부팅한다 |
| 예전 Catalina 바탕화면이 나타남 | 바로 다음 9단계로 이동한다 |

<a href="https://dortania.github.io/OpenCore-Legacy-Patcher/BOOT.html" target="_blank" rel="noopener noreferrer">OCLP 부팅 안내와 첫 재시동 후의 선택 ↗</a>

<a id="s9"></a>

## 9. Catalina로 돌아왔을 때 설치 이어 가기

### 9-1. 이 사례의 전환점

사용자는 다시 Catalina 화면을 보고 “왜 다시 돌아왔을까요?”라고 물었다. 이때 확인할 핵심은 <strong>현재 실행 중인 운영체제</strong>와 <strong>다음 시동을 위해 준비된 운영체제</strong>를 구분하는 것이다.

| 시각과 관찰 | 확인한 증거 | 판단 가능한 범위 |
|---|---|---|
| 12월 13일 23시 06분경 | 내장 디스크에 설치 데이터 폴더가 생성됨 | 설치 준비가 시작됐다 |
| 23시 25분경 | 부팅용 파일과 설치 옵션의 수정 시각 | 다음 설치 단계를 위한 파일이 작성됐다 |
| 23시 27분경 | Catalina가 다시 시동됨 | 아직 새 운영체제 바탕화면에 도달하지 못했다 |
| 23시 30분 이후 점검 | 패처 2.5.1 기록과 내장 `macOS Installer` 항목 확인 | 구형 EFI 문제와 구분할 수 있었다 |
| 내장 설치용 시스템 버전 | `15.8.3` | Sequoia 설치 단계가 남아 있었다 |
| 기존 시동용 시스템 버전 | `10.15.8` | 기존 시스템도 여전히 실행 가능한 상태였다 |

### 9-2. 먼저 일반 사용자가 확인할 내용

```bash
sw_vers
diskutil info /
ls -ld "/System/Volumes/Data/macOS Install Data"
```

- `sw_vers`는 지금 부팅된 운영체제를 알려 준다. 진행 중인 설치의 성공 여부까지 판정하지는 못한다.
- 설치 폴더가 있으면 다음 단계 준비 또는 이전 시도의 잔여 파일일 수 있다. 폴더 존재만으로 정상 진행을 확정하지 않는다.
- `Permission denied`는 접근 권한 문제다. 파일이 없다는 뜻으로 해석하지 않는다.
- `macOS Install Data`를 지우면 이어서 설치하는 데 필요한 정보를 잃을 수 있다.

### 9-3. 강사 시연 — 실제로 조사한 증거

관리자 인증을 거쳐 내장 Preboot를 읽기 전용으로 확인했다. 이때 자료용 외장 디스크는 열지 않았다. 아래의 `<볼륨 그룹>`은 각 컴퓨터에 따라 다른 식별자를 생략한 표기다. 명령으로 입력하지 않는다.

```text
macOS Install Data/Locked Files/Boot Files/
  ├─ boot.efi
  ├─ SystemVersion.plist        → 15.8.3
  └─ .disk_label.contentDetails → macOS Installer

Preboot/<볼륨 그룹>/com.apple.installer/
  ├─ boot.efi
  ├─ SystemVersion.plist        → 15.8.3
  └─ .disk_label.contentDetails → macOS Installer
```

이 증거는 내장 디스크가 다음 설치 단계를 시작할 수 있게 준비됐다는 판단을 뒷받침했다. 왜 Catalina가 선택됐는지는 자동 선택 타이머, 수동 선택, 펌웨어 경로 등 여러 가능성이 남아 있었다.

### 9-4. 재시도 순서

1. 기존 Catalina에서 작업 중인 문서를 저장한다.
2. 설치 USB가 연결된 상태로 재시동한다.
3. 첫 화면에서 USB의 OpenCore로 진입한다.
4. 두 번째 화면에서 <strong>`macOS Installer`</strong>를 선택한다. 다시 `Install macOS Sequoia`를 고르면 첫 설치 환경으로 돌아갈 수 있다.
5. 진행 막대가 나타나면 기다린다. 재시동 후 다시 메뉴가 나타나면 설치 항목이 남아 있는 동안 그 단계를 이어 간다.
6. 설치가 끝나 설정 지원이나 새 바탕화면에 도달하면 버전을 확인한다.

<strong>분기 연습</strong> — `macOS Installer`가 보이지 않으면 설치가 완료됐는지 먼저 확인한다. 아직 Catalina이고 설치 항목도 없다면 USB의 OpenCore 진입 여부, 설치 오류, 내장 디스크 잠금 및 설치 데이터 상태를 조사한다. 설치를 처음부터 반복하는 것은 다음 단계 파일이 없거나 손상됐다는 근거를 확보한 뒤에 결정한다.

<a id="s10"></a>

## 10. 설치 후 패치와 작동 확인

### 10-1. 새 운영체제인지 확인한다

 메뉴의 <strong>이 Mac에 관하여</strong>를 열거나 아래 명령을 실행한다.

```bash
sw_vers
```

```text
ProductName:      macOS
ProductVersion:   15.8.3
BuildVersion:     24H241
```

버전과 빌드를 모두 기록한다. 버전 번호가 같아도 지원 파일을 고를 때 빌드 구분이 필요할 수 있다.

### 10-2. 하드웨어 지원 패치를 확인한다

1. OpenCore Legacy Patcher를 열고 <strong>Post-Install Root Patch</strong>를 선택한다.
2. 표시되는 그래픽·무선 장치와 패치 필요 여부를 읽는다. 올바른 대상 모델로 USB를 만들었다면 자동 적용됐을 수 있다.
3. 이미 적용된 상태라면 무조건 다시 적용하지 않는다.
4. 필요한 패치가 있으면 해당 버전의 <strong>Start Root Patching</strong> 또는 이에 해당하는 버튼을 선택한다.
5. 요청받은 보조 자료는 현재 macOS 빌드와 일치해야 한다. 무선 네트워크가 동작하지 않으면 유선 연결을 준비한다.
6. 완료 결과를 읽고 패처가 요청하는 정상 재시동을 진행한다. 아직 내장 OpenCore가 준비되지 않았다면 설치 USB를 유지한다.
7. 다시 로그인한 뒤 영상, 화면 전환, 무선 연결과 오디오를 직접 시험한다.

<a href="https://dortania.github.io/OpenCore-Legacy-Patcher/POST-INSTALL.html" target="_blank" rel="noopener noreferrer">OCLP 설치 후 패치 안내 ↗</a>

### 10-3. 이 사례에서 대조한 패치 기록

```bash
plutil -p "/System/Library/CoreServices/OpenCore-Legacy-Patcher.plist" |
  grep -E '^  "(OpenCore Legacy Patcher|OS Version|Time Patched|Nvidia Kepler|Intel Ivy Bridge|Modern Wireless Common|Metal Library Used|Kernel Debug Kit Used)"'
system_profiler SPDisplaysDataType
kmutil showloaded | grep -Ei 'Lilu|RestrictEvents|CryptexFixup|AirPort|GeForce|NVDA'
```

| 점검 | 실제 결과 | 해석 |
|---|---|---|
| 패처 기록 | OCLP 2.5.1, 12월 14일 00시 43분경 | 설치 후 패치 기록이 있었다 |
| 그래픽 | NVIDIA Kepler, Intel Ivy Bridge 관련 패치 | 대상 기종용 지원 항목을 확인했다 |
| Metal 라이브러리 | 15.8.3, 24H241에 맞는 자료 | 목표 시스템 빌드와 맞았다 |
| 화면 | 주 디스플레이 1920×1080, Metal 2 표시 | 그래픽 가속을 지원하는 상태로 인식했다 |
| 무선 | 관련 드라이버 로드, Wi-Fi 켜짐 및 링크 활성 | 연결 상태를 확인했다. 모든 인터넷 서비스 성공을 보장하지 않는다 |
| Bluetooth | 전원 켜짐 | 사용하는 마우스·헤드셋의 실제 동작은 별도 시험한다 |
| 디스크 | SSD와 HDD의 SMART 상태 정상, Fusion 구성 유지 | 조회 당시 저장 장치 경고가 없었다 |

### 10-4. 학습자가 실제로 해 볼 기능 검사

- [ ] 창을 옮기고 큰 사진을 확대했을 때 심한 끊김이나 화면 깨짐이 없는가?
- [ ] 브라우저에서 동영상을 재생하고 소리와 화면을 확인했는가?
- [ ] Wi-Fi를 이용해 실제 웹페이지를 열어 보았는가? 유선 네트워크가 대신 연결된 상황을 구별했는가?
- [ ] Bluetooth 마우스와 키보드가 잠자기 후 다시 연결되는가?
- [ ] 내장 스피커, 마이크, 카메라를 필요한 앱에서 시험했는가?
- [ ] 평소 사용하던 파일의 복사본을 열고 새 이름으로 저장할 수 있는가?
- [ ] 원래 설치하려던 앱의 Intel용 버전이 실행되고 필요한 기능이 동작하는가?

### 10-5. 보안 상태를 해석한다

```bash
csrutil status
csrutil authenticated-root status
diskutil info /
```

이 기기에서는 일부 시스템 무결성 보호 기능이 낮아진 사용자 설정, 인증된 루트 비활성화, 시스템 볼륨의 `Sealed: Broken` 표시가 확인됐다. OCLP가 시스템에 드라이버를 적용할 때 나타날 수 있는 상태다. <strong>하드웨어 고장 여부와 별도로 보안 보호 수준이 낮아진 사실을 설명해야 한다.</strong>

기존 패치가 적용된 상태에서 SIP를 임의로 완전히 다시 켜면 부팅이나 기능에 문제가 생길 수 있다. 강의 중 보안 기능을 일괄 해제하거나 복구하는 명령을 실습하지 않는다. 동일한 표시라도 OCLP 패치 이력이 없는 Mac이라면 별도 진단이 필요하다. <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/POST-INSTALL.html" target="_blank" rel="noopener noreferrer">OCLP 보안 설정 ↗</a> · <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/FAQ.html" target="_blank" rel="noopener noreferrer">시스템 볼륨 봉인과 패치 FAQ ↗</a>

<a id="s11"></a>

## 11. 내장 디스크 부팅과 선택 화면 정리

### 11-1. USB 없이 쓸 수 있도록 내장 OpenCore를 준비한다

처음에는 USB가 이 Mac과 Sequoia 사이의 부팅을 담당한다. 일상적으로 쓰려면 내장 디스크에도 호환되는 OpenCore가 있어야 한다.

1. 설치 USB로 새 시스템을 시작하고 OCLP를 연다.
2. 내장 디스크로 설치하라는 안내가 뜨면 대상 모델과 디스크를 확인한다. 이미 내장 OpenCore로 부팅했다면 그 구성을 먼저 점검한다.
3. 신규 설치가 필요한 경우 <strong>Build and Install OpenCore → Build OpenCore → Install OpenCore</strong> 순서로 진행한다.
4. 이번에는 대상이 <strong>내장 디스크</strong>다. Fusion Drive처럼 내장 EFI가 둘이면 어느 쪽에 기존 부팅 프로그램이 있는지 먼저 조사한다.
5. 다른 OS나 기존 부팅 구성이 있을 수 있다. 수정할 EFI의 백업과 복구용 USB를 확보한다. 어떤 구성을 덮어쓰는지 설명할 수 없으면 멈춘다.
6. 올바른 내장 EFI를 선택한다. 이 사례에서는 나중에 실제로 사용한 EFI가 1TB 내장 HDD 쪽임을 확인했다. 다른 컴퓨터의 대상은 다를 수 있다.
7. 정상 종료하고 설치 USB를 분리해 보관한다. 부팅 문제가 생겼을 때 다시 연결할 수 있어야 한다.
8. 시작 시 선택 화면에서 <strong>새 내장 OpenCore</strong>를 선택한다. 필요한 경우 Apple 시동 관리자에서 해당 항목을 선택할 때 Control을 누른 채 확정해 기본 시동 대상으로 지정한다.
9. OpenCore 메뉴에서는 Sequoia가 설치된 내장 시스템을 선택한다. 로그인 후 버전과 부팅 경로를 확인한다.

<a href="https://dortania.github.io/OpenCore-Legacy-Patcher/POST-INSTALL.html" target="_blank" rel="noopener noreferrer">OCLP 내장 설치 절차 ↗</a> · <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/BOOT.html" target="_blank" rel="noopener noreferrer">시동 항목과 기본 선택 ↗</a>

### 11-2. 현재 부팅 위치를 확인하는 방법

```bash
nvram '4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:OCLP-Version'
nvram '4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:boot-path'
diskutil list internal physical
diskutil info /
```

여기서 긴 문자열은 OpenCore가 사용하는 변수의 이름이다. 첫 명령은 패처 버전의 기록, 두 번째는 부팅 프로그램이 있는 장치 경로를 보여 준다. 기기와 패처 구성에 따라 값이 없을 수도 있다.

- `boot-path`의 `HD(1,GPT,…)`에 나온 파티션 식별자를 확인한다.
- 디스크 유틸리티나 `diskutil info`에서 대상 내장 EFI의 <strong>Disk / Partition UUID</strong>와 대조한다.
- `diskutil info /`는 현재 실행 중인 macOS 볼륨을 보여 준다. OpenCore 자체가 어느 디스크에서 실행됐는지는 별도로 확인한다.
- 이 사례에서는 실제 부팅 경로가 내장 HDD의 EFI와 일치했고, 당시 설치 USB는 기존 경로에 마운트되어 있지 않았다.

<strong>정확한 해석</strong> — 패처 앱 버전, 구성 파일에 기록된 OpenCore 버전, 펌웨어 변수가 보고하는 실행 버전은 서로 다른 정보다. 이 사례에서도 구성 기록은 OpenCore 1.0.4였고 이후 실행 버전 변수에는 1.0.6에 해당하는 값이 있었다. 차이가 생긴 원인은 확정하지 않았다. 패처 번호 하나만 보고 어느 디스크가 선택됐는지 판정하지 않는다.

### 11-3. ‘원래처럼 바로 부팅’의 의미

| 구분 | 설치 중 설정 | 일상 사용 목표 |
|---|---|---|
| Apple 시동 관리자 | 시동할 때마다 표시하도록 임시 값 사용 | 실습에서 추가한 표시 값만 해제 |
| OpenCore 선택 메뉴 | `ShowPicker` 켜짐, 대기 5초 | 정상 시동 경로 확인 후 메뉴 숨기기 |
| OpenCore 본체 | 비공식 부팅에 필요 | 계속 유지 |
| 내장 macOS | Sequoia로 전환 | 현재 Sequoia 대상 유지 |
| FileVault 로그인 | 디스크 잠금 해제 | 계속 유지 |

<strong>강의 핵심</strong> — 시동 메뉴를 숨기는 것과 OpenCore를 제거하는 것은 완전히 다른 작업이다. 이 Mac에서 OpenCore를 제거하면 Sequoia가 정상 부팅되지 않을 수 있다. 로그인 암호와 디스크 암호화도 자동 부팅과 별개다.

### 11-4. 선택 화면을 정리한다

<strong>수업 권장 절차</strong>

1. USB 없이 <strong>새 내장 OpenCore를 통해</strong> 정상적으로 로그인할 수 있는지 확인한다.
2. 복구용 USB를 가까이 두고 현재 정상 작동하는 내장 부팅 구성을 백업한다.
3. OCLP 설정의 <strong>Build → Show OpenCore Bootpicker</strong>를 해제한다. 버전에 따라 메뉴 위치가 다를 수 있다.
4. 화면에서 설정을 변경했다면 OpenCore를 다시 빌드하고 <strong>검증한 동일 내장 EFI</strong>에 설치한다.
5. [6단계](#s6)에서 원래 없던 `manufacturing-enter-picker` 값을 이 실습 때문에 추가했다면 아래처럼 그 값만 삭제한다. 원래 있던 값이거나 설정 경위를 모르면 그대로 두고 조사한다.

```bash
nvram manufacturing-enter-picker
sudo nvram -d manufacturing-enter-picker
nvram manufacturing-enter-picker
```

세 번째 조회에서 해당 변수를 찾을 수 없다는 결과는 삭제 후의 예상 상태다. 이 작업은 NVRAM 전체 초기화가 아니다. 이미 변수가 없다면 다시 삭제할 필요도 없다.

<strong>실제 기록</strong> — 작동 중인 내장 EFI의 모델과 빌드, 설정 파일의 해시를 확인했다. 원본 설정과 이전 부팅 정보를 내장 디스크의 관리자용 백업 폴더에 저장했다. 기존 구성에서 메뉴 표시 값만 `false`로 바꿔 형식을 검사했고 시동 관리자 표시 변수를 삭제했다. 기존 Sequoia 시동 대상이 유지되는지 확인한 뒤 열린 EFI를 닫았다. 이 수동 편집은 실제 이력을 설명하기 위한 것으로 초급 수업에서는 OCLP 화면을 사용한다.

<strong>최종 시험</strong>

- [ ] 설치 USB를 분리하고 작업 문서를 저장했다.
- [ ] 정상 재시동 시 두 개의 선택 화면을 거치지 않고 FileVault 또는 로그인 화면에 도달한다.
- [ ] 로그인 후 `sw_vers`와 `boot-path`를 다시 확인한다.
- [ ] 정상 종료 후 전원을 다시 켜도 같은 결과가 나온다.
- [ ] 복구용 USB를 다시 사용할 수 있도록 안전하게 보관했다.

<strong>기록의 한계</strong> — 이 사례에서 내장 OpenCore를 통한 부팅과 메뉴 설정 변경·재조회는 확인했다. 메뉴 변경 후 재시동과 완전 종료 후 시동을 각각 지켜본 기록은 없다. 이 두 항목을 완료로 미리 표시하지 않는다.

<a id="s12"></a>

## 12. FileVault, 업데이트 정책, 앱 검증

### 12-1. FileVault 진행 상태

초기 Catalina 점검에서는 FileVault가 꺼져 있었다. 새 운영체제에서 확인했을 때는 암호화가 켜져 있었고, 12월 14일 아침 57%에서 58%로 진행했다. 같은 날 저녁에는 대상 시스템과 데이터 볼륨 모두 암호화 완료 상태로 표시됐다. 어떤 설정 화면에서 활성화됐는지는 기록만으로 확정할 수 없다.

```bash
fdesetup status
diskutil info /
```

- `FileVault is On`과 함께 진행률이 표시되면 아직 암호화가 진행 중이다.
- 로그인 후 디스크가 `Unlocked`로 나오는 것은 사용 중인 볼륨이 잠금 해제된 상태라는 뜻이다. 암호화 보호가 꺼졌다는 뜻으로 읽지 않는다.
- 전원을 안정적으로 유지하고 작업 중 강제 종료를 피한다.
- 암호 또는 복구 수단을 분실하면 접근이 불가능해질 수 있다. 복구 키는 소유자가 안전한 별도 위치에 보관한다. 강사, 동료, 채팅창에 전달하지 않는다.

<a href="https://support.apple.com/ko-kr/guide/mac-help/-mh11785/mac" target="_blank" rel="noopener noreferrer">Apple의 FileVault와 복구 수단 안내 ↗</a>

### 12-2. 비공식 설치에 맞는 업데이트 정책

이 설정은 패치 호환성을 확인할 시간을 확보하기 위해 선택했다. 공식 지원 Mac에 동일하게 적용하는 일반 보안 권고로 사용하지 않는다. 운영체제 보안 수정이 늦어지는 위험이 있으므로 수동 점검 책임과 일정을 함께 정한다.

1. <strong>시스템 설정 → 일반 → 소프트웨어 업데이트</strong>로 이동한다.
2. <strong>자동 업데이트</strong> 옆의 정보 버튼을 눌러 개별 설정을 확인한다.
3. 아래 표와 비교한다. 보이는 항목 이름은 버전과 언어에 따라 다를 수 있다.
4. App Store 앱 업데이트 설정은 App Store의 설정에서도 확인한다.

| 항목 | 이 사례의 최종값 | 이유 |
|---|---|---|
| 업데이트 확인 | 시스템 기본값 유지 | 새 버전을 파악한다 |
| 새 macOS 업데이트 자동 다운로드 | 끔 | 다운로드 단계부터 설치 준비가 변경될 수 있다 |
| macOS 자동 설치 | 끔 | OCLP와 하드웨어 호환성을 확인한 뒤 적용한다 |
| 보안 구성 데이터 및 중요 시스템 파일 | 켬 | 운영체제 전체 업그레이드와 별도로 제공되는 보호를 유지한다 |
| App Store 앱 자동 업데이트 | 켬 | 기존 정책을 유지했다 |

<strong>꼭 설명할 점</strong> — 보안 데이터 자동 업데이트를 켰다고 새로운 macOS 버전 안에 포함된 모든 보안 수정이 자동 적용되지는 않는다. <a href="https://support.apple.com/ko-kr/101591" target="_blank" rel="noopener noreferrer">Apple 백그라운드 업데이트 ↗</a> · <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/FAQ.html" target="_blank" rel="noopener noreferrer">OCLP 자동 업데이트 주의사항 ↗</a>

### 12-3. 이후 업데이트 작업 순서

- <strong>정기 확인</strong> — 예를 들어 매주 한 번 Apple 보안 공지와 OCLP 릴리스 정보를 확인한다. 긴급 취약점 공지가 있으면 정기 점검일까지 미루지 않는다.
- <strong>호환성 판단</strong> — 동일한 Sequoia 계열의 보안 업데이트와 Tahoe 등 다음 세대 업그레이드를 구분한다. Fusion Drive 관련 제한이 해소됐다고 임의로 가정하지 않는다.
- <strong>업데이트 전</strong> — 최신 백업 복원 가능 여부, 설치 USB, 로그인 수단, 패처 지원 범위와 네트워크를 확인한다.
- <strong>업데이트 중</strong> — 필요하면 먼저 패처 개발팀의 해당 버전 안내에 따라 OpenCore를 준비한다. 자동 설치가 일부 진행된 상태에서 임의로 루트 패치를 덮어쓰지 않는다.
- <strong>업데이트 후</strong> — 패치 필요 여부를 재검사하고 그래픽·Wi-Fi·내장 부팅을 시험한다. 자동 업데이트 설정이 다시 켜지지 않았는지 확인한다.
- <strong>패치 지연이 길어지는 경우</strong> — 보안 요구가 큰 작업은 지원되는 다른 장비로 옮긴다. 이를 장기적인 보안 대책으로 봐야 한다.

### 12-4. 최초 목표였던 앱을 검증한다

설치하고 싶은 앱은 공식 배포처에서 Intel 또는 Universal 버전을 선택한다. 실행 여부에 더해 로그인, 파일 열기, 저장, 내보내기 등 꼭 필요한 작업 하나를 끝까지 수행한다.

<strong>실제 후속 예시</strong> — 새 Sequoia에서 기존 npm 방식으로 설치된 Codex CLI를 별도로 업데이트했다. 활성 명령의 위치가 당시 npm의 기본 전역 설치 위치와 달랐다. 새 버전을 임시 위치에서 실행해 본 후 기존 경로를 유지해 교체했고, 이전 버전도 복구용으로 보관했다.

```bash
type -a codex
codex --version
codex --help
```

이번 예시에서는 `0.161.0`에서 `0.177.4`로 변경하고 두 버전의 실행을 확인했다. 이 숫자는 당시 기록이다. 수업 당일 최신값으로 단정하지 않는다. 버전과 도움말 확인만으로 실제 로그인·네트워크·모든 워크플로가 검증되지는 않는다. Codex CLI는 macOS 설치에 필요한 도구가 아니며, 최초에 염두에 둔 앱과 동일하다는 근거도 없다.

### 12-5. 최종 점검표를 읽는 법

| 항목 | 수업 사례 결과 | 남은 확인 |
|---|---|---|
| macOS | 15.8.3, 빌드 24H241 | 강의일에는 목표 빌드와 비교 |
| 하드웨어 | iMac13,1, Intel Core i7, 16GB | 앱별 CPU·GPU 요구 사항 |
| 펌웨어·부팅 | 내장 EFI의 OpenCore 경로 확인 | 메뉴 숨김 후 실제 재시동과 전원 재인가 시험 |
| 패치 | OCLP 2.5.1, 그래픽·무선 관련 패치 기록 | 실제 사용 앱별 기능 확인 |
| 저장 공간 | 12월 14일 저녁 약 464GB 사용, 약 657GB 여유 | 시간에 따라 변동 |
| 암호화 | FileVault 완료 | 소유자의 복구 수단 보관 확인 |
| 백업 | 원래 중요 자료는 자료용 외장 장치에 보관 | 전체 시스템 복원 시험은 미확인 |
| 최초 앱 | 앱 이름과 사용 조건 미기록 | 대상 앱의 실제 작업 완료 시험 |

<a id="s13"></a>

## 13. 장애 대응과 복구 계획

### 13-1. 장애에 대응하는 순서

<strong>첫째, 작업이 진행 중인지 본다.</strong> 진행 막대가 움직이고 있거나 설치 프로그램이 디스크에 쓰고 있으면 강제 종료하지 않는다. 기종과 저장 장치에 따라 시간이 오래 걸릴 수 있다.

<strong>둘째, 실패한 위치를 한 문장으로 적는다.</strong> 예를 들어 “USB를 골랐습니다”보다 “첫 번째 시동 화면에서 설치 프로그램을 직접 선택한 직후 금지 표시가 나타났습니다”가 훨씬 유용하다.

<strong>셋째, 마지막으로 정상 작동한 경로를 확인한다.</strong> 원래 Catalina가 실행되던 단계인지, Sequoia가 내장에 준비된 단계인지, 바탕화면까지 들어간 뒤 패치가 필요한 단계인지 구분한다.

<strong>넷째, 되돌릴 수 있는 조치부터 한다.</strong> 연결 상태와 출력 문구 확인, 올바른 부팅 항목 선택, 백업 검증을 먼저 한다. 초기화, 파티션 병합, 보안 설정 일괄 변경은 일반적인 첫 대응이 아니다.

### 13-2. 증상별 분기표

| 증상 | 우선 확인 | 다음 조치 | 피해야 할 행동 |
|---|---|---|---|
| 공식 업데이트 없음 | 모델 식별자·단종 시기·현재 버전 | 공식 지원 상한과 목표 앱을 대조 | 고장으로 단정 |
| 설치 파일 다운로드 실패 | 배포 URL, 네트워크, 빌드 | 공식 경로로 다시 확인 | 출처 모를 OS 사용 |
| USB가 목록에 없음 | 포트, 케이블, 디스크 유틸리티의 모든 기기 보기 | 직접 연결하고 다시 감지 | 다른 외장 디스크를 대신 선택 |
| USB 초기화 후 권한 오류 | 마지막 성공 단계와 접근 요청 | 실제 대상 재확인 후 필요한 앱 권한만 허용 | 디스크 번호만 믿고 다시 삭제 |
| 복사 100%에서 대기 | 완료 메시지와 디스크 활동 | 종료 결과까지 대기 | USB를 바로 뽑음 |
| Alt로 메뉴가 열리지 않음 | 유선 키보드, 본체 직결, 입력 시점 | 정상 종료 후 다시 시도, 6단계 참고 | 계속 강제 종료 |
| `EFI Boot`가 둘 이상 | USB와 내장 EFI의 모델·버전 | 새 USB의 OpenCore 선택 | 오래된 EFI 삭제 |
| 선택 직후 금지 표시 | OpenCore를 먼저 실행했는지 | 두 단계의 메뉴를 다시 구분 | 내장 디스크 초기화 |
| 한참 진행 후 금지 표시 | 설치 파일·USB 읽기 오류 | 원본 검증, 포트 변경, 필요시 다른 USB | 호환성 문제로만 단정 |
| 설치 대상이 회색 | 디스크 잠금·용량·역할·오류 문구 | 정확한 이유를 확인하고 해제 또는 지원 문의 | 지우기부터 시도 |
| Catalina로 복귀 | 내장 설치 항목과 설치 파일 | 준비돼 있으면 `macOS Installer` 선택 | USB 최초 설치를 반복 |
| 로그인 후 화면이 느림 | Metal 인식·패치 적용 상태 | 해당 빌드용 설치 후 패치 확인 | 패치 상태를 모른 채 임의 변경 |
| USB가 없으면 시동 불가 | 내장 OpenCore의 설치 위치 | USB OpenCore로 내장 시스템에 진입 후 내장 EFI 검토 | 유일한 복구 USB 포맷 |
| 재시동 때 메뉴가 두 번 나타남 | Apple 시동 관리자와 OpenCore 구분 | 정상 내장 시동 확인 후 각각 정리 | OpenCore 자체 제거 |
| FileVault가 잠겨 있음 | 암호와 소유자의 복구 수단 | 소유자가 직접 해제 | 암호·복구 키를 강의 채팅에 공유 |

### 13-3. 복구 시나리오 네 가지

#### A. 설치 전 USB 제작만 실패했다

내장 시스템으로 정상 부팅할 수 있는지 확인한다. 제작에 실패한 USB에 한해 소유자의 승인 범위와 장치 식별자를 다시 대조한다. 불완전한 상태에서 자료를 더 쓰지 않는다. USB에 필요한 원본이 남아 있었다면 재제작을 멈추고 별도로 복구 가능성을 검토한다.

#### B. 설치 진행 중 재시동이 반복된다

시동 관리자에서 검증한 USB의 OpenCore로 들어간다. 내장 `macOS Installer`가 남아 있으면 선택한다. 같은 지점에서 동일 오류가 반복되면 사진과 시각, 설치 단계, 로그를 확보한다. 이미 진행 막대가 움직이고 있는 Mac의 전원을 임의로 끄지 않는다.

#### C. 새 바탕화면은 열리지만 내장 부팅이 안 된다

설치 USB로 OpenCore를 시작한 다음 새로 설치한 내장 시스템을 선택한다. 복구된 바탕화면에서 현재 부팅 경로와 내장 EFI를 대조한다. 백업한 구성과 해당 모델에 맞는 OCLP 버전을 확인한다. 올바른 내장 대상이 확인될 때만 다시 설치한다. 여러 EFI를 동시에 덮어쓰지 않는다.

#### D. 원래 Catalina로 돌아가야 한다

운영체제를 이전 버전으로 되돌리는 작업은 단순 설정 변경으로 끝나지 않을 수 있다. 기존 데이터의 백업과 복원 가능성을 검증한 뒤 별도의 복구 작업으로 계획한다. 새 버전 앱에서 바뀐 문서 형식이 이전 버전에서 열리는지도 시험한다. 필요하면 Mac의 복구 환경 또는 해당 모델에 맞는 공식 설치 미디어를 준비한다. 이전 버전으로 내려가려면 삭제 후 복원이 필요할 수 있으므로 데이터 보존이 확인되기 전에는 실행하지 않는다.

- Intel Mac의 `Command + R`은 내장 복구 환경 진입에 사용한다.
- `Option + Command + R`은 인터넷 복구를 통해 이 Mac과 공식 호환되는 최신 운영체제를 제안할 수 있다.
- 인터넷 복구가 이 비공식 Sequoia 환경과 동일한 상태를 복원해 준다고 가정하지 않는다.
- 복구 화면에서 대상 볼륨이 보이지 않거나 Fusion Drive가 기대와 다르게 보이면 작업을 중단한다.

<a href="https://support.apple.com/ko-kr/102655" target="_blank" rel="noopener noreferrer">Apple의 복구 및 macOS 재설치 안내 ↗</a> · <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/TROUBLESHOOT-MISC.html" target="_blank" rel="noopener noreferrer">OCLP 부팅·설치 장애 안내 ↗</a>

<a id="s14"></a>

## 14. 실제 작업 일지와 시행착오 총정리

### 14-1. 이틀간 진행된 작업

아래는 로그, 버전 조회, 대화에서 확인된 시점을 재구성한 것이다. 모든 행이 설치 프로그램의 연속 실행 시간을 뜻하지는 않는다.

| 순서 | 한국 시간 | 실제 작업 | 수업에서 강조할 점 |
|---|---|---|---|
| 1 | 12월 13일 저녁 | Catalina와 iMac13,1 확인. 공식 업데이트 없음 | 공식 지원 상한부터 판단 |
| 2 | 20시 무렵 | Fusion Drive, GT 650M, 내장 여유 공간, 백업 상태 확인 | 목표 운영체제를 하드웨어에 맞춰 결정 |
| 3 | 20시 08~14분경 | 패처와 Apple 전체 설치 패키지 확보 | 다운로드 완료와 OS 설치 완료를 구분 |
| 4 | 20시 25분경 | 두 설치 앱 준비에 성공 | 상대 경로 오류 후 방식 변경 |
| 5 | 20시 27분 이후 | 승인한 USB 초기화와 첫 제작 실패 | 초기화 100%를 전체 완료로 오해하지 않기 |
| 6 | 20시 30분경부터 | 터미널로 다시 제작하고 OpenCore·지원 파일·설치 이미지를 검증 | USB 기록과 전체 파일 검증 시간을 별도 확보 |
| 7 | 22시 무렵 | 무선과 유선 키보드에서 시동 메뉴 진입 문제 | 펌웨어 시동과 OS 안의 키 동작 구분 |
| 8 | 22시 26분 이후 | 금지 표시 후 Catalina 복귀, 내부 구형 패처와 USB의 새 패처 확인 | 중복 EFI 구별, USB에만 식별 표시 추가 |
| 9 | 23시 06~25분경 | 내장 설치 데이터와 다음 단계 시동 파일 생성 | 첫 단계 진행 증거 확보 |
| 10 | 23시 27분 이후 | Catalina로 돌아옴. `macOS Installer`와 15.8.3 확인 | 다음 단계용 항목을 골라 이어 가기 |
| 11 | 12월 14일 00시 43분경 | 설치 후 하드웨어 패치 기록 | 그래픽·무선 기능을 따로 확인 |
| 12 | 02시 16분경 | 아침 점검에서 확인한 마지막 시동 시각 | 내장 OpenCore 경로와 Sequoia를 함께 확인 |
| 13 | 06시 39~44분경 | FileVault 57~58%, 시동 선택 화면 정리와 업데이트 정책 조정 | 암호화·부팅·업데이트는 서로 독립된 설정 |
| 14 | 12월 14일 저녁 | Codex CLI 별도 업데이트와 암호화 완료 확인 | OS 이후 앱과 데이터 상태까지 점검 |
| 15 | 12월 15일 교안 작성 시 | Sequoia 15.8.3, OCLP 2.5.1 패치 기록, 임시 시동 변수 부재, 자동 업데이트 설정 재조회 | 설정이 저장된 사실과 실제 재시동 시험을 구분 |

### 14-2. 강사가 들려줄 다섯 장면

<strong>장면 1 — “최신 버전이라고 나오는데 앱은 왜 안 되나요?”</strong>  
Apple의 지원 상한과 앱의 최소 요구 사항을 비교한다. 학습자에게 앱 이름이나 최소 사양을 확인하지 않은 상태에서 무엇까지 말할 수 있는지 묻는다.

<strong>장면 2 — “USB가 100%인데 왜 빼면 안 되나요?”</strong>  
초기화, 설치 데이터 복사, 최종 부팅 준비, OpenCore 설치, 원본 대조를 칠판에 구분해 쓴다. 초기화 100% 이후 실패한 실제 사례를 보여 준다.

<strong>장면 3 — “EFI Boot를 골랐는데도 금지 표시가 떴습니다.”</strong>  
같은 이름의 항목이 서로 다른 디스크에 있을 수 있다. 구형 EFI와 새 EFI의 패처 버전과 Lilu 버전을 비교한다. 선택 당시의 화면을 직접 보지 못했다는 점도 함께 설명한다.

<strong>장면 4 — “다시 Catalina가 열렸으니 처음부터 해야 하나요?”</strong>  
기존 시스템 정보와 새 설치의 Preboot 정보를 한 줄씩 보여 준다. 학습자가 `macOS Installer`를 선택해야 하는 이유를 말하게 한다.

<strong>장면 5 — “이제 원래대로 부팅해 주세요.”</strong>  
원래처럼 사용한다는 요구를 시동 선택 화면 숨기기, 새 시스템 유지, 암호화 유지로 나눈다. 사용자가 원한 것은 일상적인 부팅 경험의 회복이었다.

<a id="s15"></a>

## 15. 실습 기록지, 평가, 강사용 해설

### 15-1. 수강생용 기록지

> 공개 제출본에는 기기 일련번호, 전체 UUID, 사용자 이름, 로그인 암호, 무선망 이름, 복구 키를 적지 않는다.

| 기록 항목 | 학습자 기록 |
|---|---|
| 대상 Mac의 모델 식별자와 CPU 종류 | |
| 현재 macOS와 빌드 | |
| 최초 목표 앱과 최소 OS·CPU 조건 | |
| 공식 지원 마지막 버전 | |
| 선택한 목표 버전과 이유 | |
| 저장 장치 구성과 여유 공간 | |
| 자료용 디스크를 보호한 방법 | |
| 백업 날짜 및 복원 시험 결과 | |
| 설치 USB 이름·용량·삭제 동의 | |
| OCLP 버전과 대상 모델 | |
| 처음 선택한 부팅 항목 | |
| 첫 재시동 이후 선택한 항목 | |
| 오류가 발생한 메뉴와 마지막 성공 단계 | |
| 증거, 추정 원인, 다음 확인 방법 | |
| 설치 후 OS 버전·빌드·부팅 위치 | |
| 그래픽·Wi-Fi·Bluetooth·오디오 실습 결과 | |
| 암호화·백업·업데이트 점검 결과 | |
| 재시동 및 완전 종료 후 시동 결과 | |
| 목표 앱 실행·저장·재열기 결과 | |
| 미해결 항목과 책임자 | |

### 15-2. 실습 관찰 평가표

| 평가 요소 | 배점 | 만점 기준 |
|---|---:|---|
| 공식 지원과 앱 호환성 판단 | 15 | 모델·CPU·최소 OS 조건과 목표 버전 근거 제시 |
| 데이터 보호와 디스크 식별 | 25 | 자료용 디스크 제외, 백업 복원 확인, USB 전체 삭제 동의 |
| USB 제작과 검증 | 15 | Apple 설치 미디어와 OpenCore를 각각 확인 |
| 부팅 단계 선택 | 20 | 두 메뉴와 재시동 뒤 단계 차이를 설명 |
| 장애 진단 | 15 | 즉시 금지 표시와 기존 OS 복귀를 서로 다른 근거로 판단 |
| 사후 점검·운영 계획 | 10 | 부팅, 패치, 보안, 앱 사용과 복구 계획 제시 |
| <strong>합계</strong> | <strong>100</strong> | |

<strong>실습 중단 기준</strong> — 소유자 동의 없이 디스크를 지우려고 하거나, 내장과 외장 디스크가 구분되지 않거나, 개인정보·복구 키가 노출될 상황이면 즉시 중단한다. 이 경우 학습자에게 판단 근거를 다시 설명하게 하고 시연으로 전환한다.

### 15-3. 확인 문제

1. 공식 업데이트 목록이 비어 있으면 전 세계에서 가장 최신인 macOS를 쓰고 있다는 뜻인가?
2. 앱이 Apple Silicon 전용일 때 Intel iMac에 Sequoia를 설치하면 해결되는가?
3. 같은 1TB 디스크가 둘 보인다. 어떤 정보로 대상을 구별하는가?
4. USB 초기화가 100%에 도달했다. 지금 빼도 되는가?
5. 첫 번째 메뉴에서 왜 Apple 설치 앱을 곧장 고르지 않는가?
6. `EFI Boot`가 둘 보일 때 새 패처 앱이 설치돼 있다는 사실만으로 어느 쪽을 고를지 결정할 수 있는가?
7. Catalina가 열렸지만 다음 단계 파일에 15.8.3이 적혀 있다. 어떤 항목을 먼저 확인하는가?
8. `Sealed: Broken`이 보인다. 이 한 줄만으로 하드디스크 고장이라고 판정할 수 있는가?
9. 부팅 선택 메뉴를 숨기라는 요청을 받았다. OpenCore를 지우면 되는가?
10. 보안 데이터 자동 업데이트가 켜져 있다. 수동 macOS 보안 업데이트를 생략할 수 있는가?

### 15-4. 정답과 해설

| 번호 | 정답 및 해설 |
|---|---|
| 1 | 아니다. 해당 Mac에 제안되는 공식 업데이트가 없다는 의미일 수 있다. 모델별 지원표를 대조한다. |
| 2 | 해결되지 않는다. CPU 아키텍처 조건은 그대로 남는다. Intel·Universal 빌드 또는 다른 사용 방법을 찾는다. |
| 3 | 내장·외장 위치, 물리 디스크와 볼륨 관계, 연결 방식, 이름, 용량, 고유 식별자, 연결 전후 변화를 함께 본다. |
| 4 | 안 된다. 설치 데이터와 부팅 파일 기록, OpenCore 추가, 완료 검증이 남아 있다. |
| 5 | 이 비공식 설치에서는 먼저 호환성 환경을 준비한 뒤 설치 프로그램을 실행해야 한다. |
| 6 | 없다. 부팅 파티션별 패처 버전과 실제 부팅 경로를 구별한다. |
| 7 | 새 USB OpenCore에 진입해 내장 `macOS Installer`가 있는지 확인한다. 확인되면 그 항목으로 계속한다. |
| 8 | 없다. OCLP 루트 패치 이력, SMART, 접근 오류, 파일 시스템 상태를 구분한다. |
| 9 | 안 된다. 정상 부팅 경로를 확보한 뒤 Apple의 임시 표시 설정과 OpenCore 메뉴 표시 설정을 각각 정리한다. |
| 10 | 없다. 운영체제 자체의 보안 수정은 추가 업데이트가 필요할 수 있다. 새 버전의 호환성을 확인하고 수동으로 관리한다. |

<a id="appendix-a"></a>

## 부록 A. 읽기 전용 명령 모음 및 해석

아래는 강의용 조회 명령이다. 터미널에서 필요한 블록만 실행한다. 환경에 따라 일부 명령은 권한·버전 차이로 실패할 수 있다. 조회 명령의 오류만으로 디스크 고장이나 설치 실패를 단정하지 않는다. 수업 중 화면 공유 전에 장치 식별자와 개인 정보를 가린다.

### A-1. 모델과 현재 운영체제

```bash
sw_vers
sysctl -n hw.model
sysctl -n machdep.cpu.brand_string
sysctl -n hw.memsize
uname -m
```

<strong>읽는 법</strong> — 현재 운영체제 버전, 빌드, 모델 코드, CPU 이름, 바이트 단위 메모리, 실행 아키텍처를 기록한다. 모델 코드로 Apple 및 OCLP 문서를 각각 찾아본다.

### A-2. 디스크 목록과 여유 공간

```bash
diskutil list internal physical
diskutil list external physical
diskutil info /
df -h /
```

<strong>읽는 법</strong> — `internal, physical`은 물리 내장 디스크, `external, physical`은 물리 외장 디스크다. `synthesized`는 여러 저장 구성으로부터 만들어진 논리 장치일 수 있다. APFS 컨테이너 단위의 사용량과 시스템 볼륨 하나의 사용량을 섞어 더하지 않는다.

### A-3. 실제 부팅 환경과 패치 상태

```bash
nvram '4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:OCLP-Version'
nvram '4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:boot-path'
nvram manufacturing-enter-picker
csrutil status
csrutil authenticated-root status
```

<strong>읽는 법</strong> — 패처 설치 전이나 다른 환경에서는 변수가 없을 수 있다. 인증된 루트 조회는 구형 macOS에서 지원되지 않을 수도 있다. 실습에서 임시로 만든 변수가 정리된 뒤에는 해당 키를 조회하면 찾을 수 없다고 나오는 것이 정상이다.

### A-4. 연결·그래픽 상태와 디스크 보호

```bash
system_profiler SPDisplaysDataType
networksetup -listallhardwareports
fdesetup status
tmutil status
```

<strong>읽는 법</strong> — 네트워크 인터페이스 번호는 기기마다 다르다. `en1` 등을 고정된 Wi-Fi 번호로 가정하지 않는다. 기기 인식과 실제 네트워크 통신은 각각 시험한다.

### A-5. 업데이트 설정 확인

```bash
defaults read /Library/Preferences/com.apple.SoftwareUpdate |
  grep -E 'AutomaticDownload|AutomaticCheckEnabled|AutomaticallyInstallMacOSUpdates|CriticalUpdateInstall|ConfigDataInstall'
defaults read /Library/Preferences/com.apple.commerce AutoUpdate
```

| 출력 키 | 이 사례에서 확인한 값 |
|---|---|
| `AutomaticDownload` | 0 |
| `AutomaticallyInstallMacOSUpdates` | 0 |
| `AutomaticCheckEnabled` | 명시적 키 없음, 시스템 기본값 사용 |
| `CriticalUpdateInstall` | 1 |
| `ConfigDataInstall` | 1 |
| `AutoUpdate` | 1 |

출력에 키가 없다고 꺼졌다고 판단하지 않는다. macOS 버전이나 관리 정책에 따라 키와 설정 화면은 달라질 수 있다. 이 표는 사례에서 읽은 설정값이다.

### A-6. 기술 지원 요청 양식

```text
기종과 연도
현재 macOS / 목표 macOS / 패처 버전
내장 저장 장치 구성
USB 제작 완료 문구
처음 본 메뉴와 선택 항목
두 번째 메뉴와 선택 항목
오류가 나타난 시점 및 짧은 오류 문구
재시동 후 돌아온 운영체제
마지막으로 성공한 단계
백업 복원 시험 여부
절대 변경하면 안 되는 장치
```

암호, 복구 키, 계정 토큰, 일련번호, 전체 장치 고유 번호는 공유하지 않는다.

<a id="appendix-b"></a>

## 부록 B. 출처와 강의 전 갱신 절차

### B-1. 참고 자료

| 자료 | 강의에서 확인할 내용 |
|---|---|
| <a href="https://support.apple.com/ko-kr/108054" target="_blank" rel="noopener noreferrer">Apple · iMac 모델 식별하기 ↗</a> | 연식, 모델 식별자, 공식 지원 범위 |
| <a href="https://support.apple.com/ko-kr/109033" target="_blank" rel="noopener noreferrer">Apple · Mac에서 사용 중인 macOS 버전 확인하기 ↗</a> | 운영체제별 최신 버전과 모델별 지원 링크 |
| <a href="https://support.apple.com/ko-kr/108382" target="_blank" rel="noopener noreferrer">Apple · macOS 업데이트하기 ↗</a> | 공식 설치 경로와 사전 백업 |
| <a href="https://support.apple.com/ko-kr/104984" target="_blank" rel="noopener noreferrer">Apple · Time Machine으로 백업하기 ↗</a> | 백업 장치 준비와 확인 |
| <a href="https://support.apple.com/ko-kr/101578" target="_blank" rel="noopener noreferrer">Apple · 시동 가능한 설치 프로그램 생성 ↗</a> | USB 용량, 설치 앱, Apple 표준 제작 도구 |
| <a href="https://support.apple.com/ko-kr/102603" target="_blank" rel="noopener noreferrer">Apple · 시동 키 조합 ↗</a> | Intel Mac의 Option 키와 키보드 인식 시점 |
| <a href="https://support.apple.com/ko-kr/102675" target="_blank" rel="noopener noreferrer">Apple · 시동 중 문제 ↗</a> | 금지 기호 등 시동 화면의 의미 |
| <a href="https://support.apple.com/en-us/149720" target="_blank" rel="noopener noreferrer">Apple · Sequoia 15.8.3 보안 공지 ↗</a> | 이번 실습에 사용한 버전의 배포 정보 |
| <a href="https://support.apple.com/ko-kr/102655" target="_blank" rel="noopener noreferrer">Apple · macOS 복구와 재설치 ↗</a> | 내장 복구와 인터넷 복구 |
| <a href="https://support.apple.com/ko-kr/guide/mac-help/-mh11785/mac" target="_blank" rel="noopener noreferrer">Apple · FileVault ↗</a> | 디스크 보호와 복구 수단 |
| <a href="https://support.apple.com/ko-kr/100100" target="_blank" rel="noopener noreferrer">Apple · 보안 출시 버전 ↗</a> | 다음 수동 보안 점검 |
| <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/MODELS.html" target="_blank" rel="noopener noreferrer">OCLP · 지원 모델 ↗</a> | 모델 코드별 적용 가능성과 제약 |
| <a href="https://github.com/dortania/OpenCore-Legacy-Patcher/releases" target="_blank" rel="noopener noreferrer">OCLP · 정식 릴리스 ↗</a> | 패처 릴리스, 변경 사항, 배포 파일 |
| <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/INSTALLER.html" target="_blank" rel="noopener noreferrer">OCLP · 설치 USB 제작 ↗</a> | 제작 순서와 매체 용량 |
| <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/BUILD.html" target="_blank" rel="noopener noreferrer">OCLP · 빌드 및 설치 ↗</a> | 대상 모델과 EFI 선택 |
| <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/BOOT.html" target="_blank" rel="noopener noreferrer">OCLP · 부팅 ↗</a> | 첫 설치와 재시동 뒤의 다른 메뉴 |
| <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/POST-INSTALL.html" target="_blank" rel="noopener noreferrer">OCLP · 설치 후 정리 ↗</a> | 내장 EFI, 선택 메뉴, 보안 설정과 루트 패치 |
| <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/TROUBLESHOOT-MISC.html" target="_blank" rel="noopener noreferrer">OCLP · 장애 대응 ↗</a> | 금지 표시와 반복 부팅 |
| <a href="https://dortania.github.io/OpenCore-Legacy-Patcher/FAQ.html" target="_blank" rel="noopener noreferrer">OCLP · FAQ ↗</a> | 자동 업데이트, 봉인 상태, 패치 제한 |
| <a href="https://github.com/dortania/OpenCore-Legacy-Patcher/issues/1167" target="_blank" rel="noopener noreferrer">OCLP · Tahoe 지원 이슈 ↗</a> | Fusion Drive 관련 제한과 최신 진행 상황 |

### B-2. 강의 전날 새로 확인할 항목

- [ ] Apple의 현재 버전 목록과 학습자 기종의 공식 지원 범위를 다시 확인한다.
- [ ] 대상 앱의 최소 운영체제, Intel 지원, 보안 지원 여부를 확인한다.
- [ ] OCLP의 정식 버전, 지원 모델, 알려진 문제를 확인한다.
- [ ] 목표 macOS 빌드에 맞는 드라이버 지원 파일을 확보할 수 있는지 확인한다.
- [ ] 실습용 Mac과 USB로 첫 부팅과 다음 설치 단계의 화면을 미리 시험한다.
- [ ] 수업에 쓸 화면 사진은 해당 장비에서 직접 준비하고 개인 정보를 가린다. 이 교안의 화면 그림은 순서를 설명하는 모식도다.
- [ ] 백업과 복구 시험, 전원, 유선 인터넷, 키보드, 강의 중단 기준을 다시 점검한다.
- [ ] 수업 시간이 부족하면 USB 제작과 실제 운영체제 설치를 분리해서 진행한다.

### 마무리 발언

> 오늘의 실습에서는 업데이트가 없다는 안내에서 출발해, 같은 이름의 부팅 항목이 서로 다른 프로그램을 실행할 수 있다는 사실을 확인했습니다. 다시 Catalina가 나타났을 때도 내장 디스크에는 이미 Sequoia 설치 파일이 준비돼 있었습니다. 다음에 비슷한 상황을 만나면 먼저 마지막으로 성공한 단계를 찾으세요. 그다음에 어떤 디스크에서 어떤 프로그램을 실행할지 선택하면 됩니다.
