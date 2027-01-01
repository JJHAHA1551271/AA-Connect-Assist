<p align="center">
  <img width="256" height="256" alt="AA-Connect-Assist" src="https://github.com/user-attachments/assets/2ac846c3-5bdb-4116-9c56-1cfa998ec7af" />
</p>

<h1 align="center">AA Connect Assist</h1>

<p align="center">
  현대·기아·제네시스 Gen5W 무선 안드로이드 오토 자동 연결 보완
  <br>
  Wireless Android Auto connection enhancement for NEMESIS
</p>

<p align="center">
  <a href="https://github.com/JJHAHA1551271/AA-Connect-Assist/releases">다운로드 · Releases</a>
  &nbsp; | &nbsp;
  <a href="https://github.com/JJHAHA1551271/AA-Connect-Assist/issues">질문 및 제보 · Issues</a>
</p>

## 어떤 프로젝트인가요?

AA Connect Assist는 시동을 걸거나 헤드유닛을 다시 켰을 때 무선 안드로이드 오토가 자동으로 연결되지 않아 수동으로 연결해야 하는 문제를 보완하기 위한 NEMESIS 패키지입니다.

연결 과정에서 준비 신호가 먼저 전달되고 순정 프로젝션 서비스가 뒤늦게 초기화되는 경우를 감지 후 실제 연결 준비 조건이 충족되면 순정 리스너에 준비 신호를 한 번 더 전달합니다.

## 주요 기능

- 부팅 중 무선 안드로이드 오토 연결 준비 상태 감시
- 네트워크 상태 변경 신호 감지 시 즉시 검사
- 불필요한 고정 대기 및 중복 검사 최소화
- 이벤트를 받지 못할 경우 50ms 간격 보조 검사
- 필요한 경우에만 연결 준비 신호 최대 1회 추가 전송
- 이미 연결되었거나 사용자가 연결을 취소한 경우 개입하지 않음
- NEMESIS Manager를 통한 전용 로그 수집

Wi-Fi나 블루투스를 강제로 껐다 켜거나 안드로이드 오토 화면을 강제로 실행하지 않으며 실제 연결 및 화면 전환은 순정 프로젝션 서비스에 맡깁니다.

## 지원 환경

| 항목 | 내용 |
| --- | --- |
| 헤드유닛 | Gen5W |
| 차종 및 펌웨어 | 제한 없음 |
| 무선 Android Auto | 지원 대상 |
| 무선 Apple CarPlay | 지원 대상 아님 |

<details>
<summary>확인된 차량</summary>

| 차종 | 펌웨어 | 설치 버전 | 성공 여부 |
| --- | --- | --- | --- |
| 현대 쏘나타 하이브리드 (DN8) 2022 대한민국 | V040 261103 | 1.0.0 | O |

</details>

> [!CAUTION]
> 차량 제한을 따로 두지는 않았지만 모든 차량에서 정상 작동한다는 의미는 아니며 실제 적용에는 차량의 순정 GPM 코드와 LivePatch 호환성이 필요합니다.

## 필수 패키지

| 구분 | 패키지 | 버전 |
| --- | --- | --- |
| 필수 | NEMESIS | 1.18.0 이상 |
| 필수 | Enable Wireless Features | 2.0.12 이상 |
| 필수 | Wireless CarPlay and Improved Android Auto | 1.0.31 이상 |

> [!IMPORTANT]
> 위 패키지들이 기본적으로 설치된 상태에서 본 패키지를 설치해야 합니다.
> NEMESIS 단독 패키지로 HMG-API와 함께 설치된 환경을 권장하지 않습니다.


## 설치 방법

1. **[Releases](https://github.com/JJHAHA1551271/AA-Connect-Assist/releases)** 에서 USB 설치용 ZIP을 받습니다.
2. ZIP 파일을 빈 USB의 최상위 폴더에 풉니다.
3. USB 최상위에 `NEMESIS.data` 파일과 `packages` 폴더가 있는지 확인합니다.
4. 주차 상태에서 USB를 차량에 연결하고 NEMESIS에서 AA Connect Assist를 설치합니다.
5. 설치가 완료되면 헤드유닛을 재부팅합니다.

> [!NOTE]
> 설치 충돌이나 호환성 경고가 표시되면 무리하게 진행하지 마세요.

## 작동 방식

AA Connect Assist는 일정 시간마다 연결 신호를 반복 전송하는 방식이 아닌, 실제 시스템 상태의 변화를 감지하는 **이벤트 기반(Event-driven)** 방식으로 작동합니다.

<details>
  <summary>작동 방식 세부 그림</summary>
  
```mermaid
flowchart TD
    A["초기 연결 준비 신호 감지"] --> B["순정 폰 프로젝션 서비스 초기화 확인"]
    B --> C{"연결 보완 조건 충족 여부"}
    C -->|충족| D{"핫스팟 및 IP 준비 완료 여부"}
    C -->|중단 조건| H["개입 종료"]
    D -->|미완료| E["네트워크 이벤트 감시 및 보조 검사"]
    E --> C
    D -->|완료| F["최종 연결 상태 검증"]
    F -->|유효| G["Ready(1) 신호 1회 재전송"]
    F -->|무효| H
    G --> H
```

</details>

50ms는 네트워크 이벤트가 감지되지 않았을 때 사용하는 보조 검사 간격이며, 실제 연결 완료 시간은 헤드유닛과 스마트폰의 상태에 따라 달라질 수 있습니다.

## 로그 수집 및 문제 제보

문제가 발생하면 주차 상태에서 NEMESIS Manager를 실행해 다음 순서로 로그를 복사해 주세요.

1. **Logs** 메뉴를 엽니다.
2. **AA Connect Assist**를 선택합니다.
3. USB를 연결한 상태에서 **Copy to USB**를 선택합니다.

USB에 복사된 로그에서 다음 파일을 확인합니다.

```text
NEMESIS-logs/
├── local.aa.connect-assist/
│   └── aa-connect-assist.log
└── livepatch-local.aa.connect-assist.log
```

- `aa-connect-assist.log`: 연결 준비 상태와 신호 재전송 기록
- `livepatch-local.aa.connect-assist.log`: 패치 적용 및 충돌 확인 기록

연결이 정상적으로 된 차량도 [Issues](https://github.com/JJHAHA1551271/AA-Connect-Assist/issues)에 제보해 주시면 호환성 검증에 도움이 됩니다.

제보 시 아래 정보를 함께 남겨 주세요.

- 차종, 연식, 국가(ex. 현대 쏘나타 하이브리드 (DN8), 2022, 대한민국)
- 펌웨어 버전(ex. V040.261103)
- 현재 설치된 모든 NEMESIS 패키지 이름과 버전
- 시동 또는 헤드유닛 재부팅 후 자동 연결 여부(O, X)
- 문제가 발생한 상황 및 관련 로그

**전체 로그에는 개인정보가 포함될 수 있으므로 공개 제보 전에 내용을 확인하고 필요한 파일만 첨부해 주세요.**

## 삭제 방법

NEMESIS Manager에서 AA Connect Assist를 제거하고 헤드유닛을 재부팅하면 됩니다. 제거하면 패키지 로그도 정리될 수 있으므로 필요한 로그는 미리 USB에 복사해 주세요.

## 감사의 말

- [NEMESIS](https://github.com/xwtk/hmg_nemesis) — xwtk 님, Gen5W에서 패키지를 개발하고 적용할 수 있는 환경을 만들어 주셔서 감사합니다.
- [Korea Projection (KP)](https://github.com/StopDragon/korea-projection) — StopDragon 님, 무선 안드로이드 오토 자동 연결 실패 시 재시도하는 방식을 참고했습니다. 감사합니다.
