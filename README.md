<p align="center">
  <img width="160" height="160" alt="AA-Connect-Assist" src="./assets/icon.webp" />
</p>

<h1 align="center">AA Connect Assist</h1>

<p align="center">
  현대·기아·제네시스 Gen5W 무선 안드로이드 오토 자동 연결 보완
</p>

<p align="center">
  <a href="https://github.com/JJHAHA1551271/AA-Connect-Assist/releases/latest"><img alt="최신 버전" src="https://img.shields.io/github/v/release/JJHAHA1551271/AA-Connect-Assist?label=release&amp;color=168643" /></a>
  <a href="https://github.com/JJHAHA1551271/AA-Connect-Assist/releases"><img alt="전체 다운로드 수" src="https://img.shields.io/github/downloads/JJHAHA1551271/AA-Connect-Assist/total?label=downloads&amp;color=1475c5" /></a>
  <img alt="Platform · Gen5W" src="https://img.shields.io/badge/platform-Gen5W-21262d" />
  <img alt="Framework · NEMESIS" src="https://img.shields.io/badge/framework-NEMESIS-7850b6" />
  <img alt="Android Auto · Wireless" src="https://img.shields.io/badge/Android%20Auto-Wireless-007b75" />
</p>

<p align="center">
  <a href="https://github.com/JJHAHA1551271/AA-Connect-Assist/releases/latest">다운로드 · Releases</a>
  &nbsp;|&nbsp;
  <a href="./COMPATIBILITY.md">호환 차량 · Compatibility</a>
  &nbsp;|&nbsp;
  <a href="https://github.com/JJHAHA1551271/AA-Connect-Assist/issues/new?template=01-vehicle-report.yml">차량 제보 양식</a>
  &nbsp;|&nbsp;
  <a href="https://github.com/JJHAHA1551271/AA-Connect-Assist/issues">질문 및 제보 · Issues</a>
</p>

> [!TIP]
> **처음 설치하시나요?**<br>
> 릴리스의 **Assets**에서 이름이 `-USB.zip`으로 끝나는 파일을 받으세요.

## 어떤 프로젝트인가요?

AA Connect Assist는 차량 탑승 후 시동을 걸거나 헤드유닛을 재부팅했을 때 무선 안드로이드 오토가 자동으로 연결되지 않아 수동으로 연결해야 하는 문제를 보완하기 위한 NEMESIS 패키지입니다.

연결 과정에서 준비 신호가 먼저 전달되고 순정 폰 프로젝션 서비스가 뒤늦게 초기화되는 경우를 감지 후 실제 연결 준비 조건이 충족되면 준비 신호를 한 번 더 전달합니다.

## 주요 기능

- 부팅 중 무선 안드로이드 오토 연결 준비 상태 감시
- 네트워크 상태 변경 신호 감지 시 즉시 검사
- 불필요한 고정 대기 및 중복 검사 최소화
- 이벤트를 받지 못할 경우 50ms 간격 보조 검사
- 필요한 경우에만 연결 준비 신호 최대 1회 추가 전송
- 이미 연결되었거나 사용자가 연결을 취소한 경우 개입하지 않음
- NEMESIS Manager를 통한 전용 로그 수집

Wi-Fi나 블루투스를 강제로 껐다 켜거나 안드로이드 오토 화면을 강제로 실행하지 않으며 실제 연결 및 화면 전환은 순정 폰 프로젝션 서비스에 맡깁니다.

## 지원 환경 및 필수 패키지

### 지원 환경

| 항목 | 내용 |
| --- | --- |
| 헤드유닛 | Gen5W |
| 차종 및 펌웨어 | 제한 없음 |
| 무선 Android Auto | 지원 대상 |
| 무선 Apple CarPlay | 지원 대상 아님 |

[차량별 호환성](./COMPATIBILITY.md)에서 차종과 펌웨어별로 자동 연결 및 화면 전환 결과를 확인할 수 있습니다.

> [!CAUTION]
> 차량 제한을 따로 두지는 않았지만 모든 차량에서 정상 작동한다는 의미는 아니며 실제 적용에는 차량의 순정 GPM 코드와 LivePatch 호환성이 필요합니다.

### 필수 패키지

| 구분 | 패키지 | 버전 |
| --- | --- | --- |
| 필수 | [NEMESIS](https://github.com/xwtk/hmg_nemesis) | 1.18.0 이상 |
| 필수 | [Enable Wireless Features](https://github.com/xwtk/wireless.projection) | 2.0.12 이상 |
| 필수 | [Wireless CarPlay and Improved Android Auto](https://github.com/xwtk/projection.carplay-aa) | 1.0.31 이상 |

> [!IMPORTANT]
> 위 패키지들이 기본적으로 설치된 상태에서 본 패키지를 설치해야 하며 HMG-API와 함께 설치된 환경을 권장하지 않습니다.

## 설치 및 삭제 방법

### 설치 방법

1. **[Releases](https://github.com/JJHAHA1551271/AA-Connect-Assist/releases)** 에서 USB 설치용 ZIP을 받습니다.
2. ZIP 파일을 빈 USB의 최상위 폴더에 풉니다.
3. USB 최상위에 `NEMESIS.data` 파일과 `packages` 폴더가 있는지 확인합니다.
4. 주차 상태에서 USB를 차량에 연결하고 NEMESIS에서 AA Connect Assist를 설치합니다.
5. 설치가 완료되면 헤드유닛을 재부팅합니다.

> [!NOTE]
> 설치 충돌이나 호환성 경고가 표시되면 무리하게 진행하지 마세요.

### 삭제 방법

NEMESIS Manager에서 AA Connect Assist를 제거하고 헤드유닛을 재부팅하면 됩니다. 제거하면 패키지 로그도 정리될 수 있으므로 필요한 로그는 미리 USB에 복사해 주세요.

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

자동 연결에 성공한 경우에도 [차량 제보 양식](https://github.com/JJHAHA1551271/AA-Connect-Assist/issues/new?template=01-vehicle-report.yml)으로 결과를 알려 주시면 호환성 확인에 도움이 됩니다.

**전체 로그에는 개인정보가 포함될 수 있으므로 공개 제보 전에 내용을 확인하고 필요한 파일만 첨부해 주세요.**

[증상별 확인 방법](./TROUBLESHOOTING.md)

---

[차량별 호환성](./COMPATIBILITY.md) · [변경 이력](./CHANGELOG.md) · [문제 해결](./TROUBLESHOOTING.md)

<details>
<summary><a name="감사의-말"></a><strong>감사의 말</strong></summary>

- [NEMESIS](https://github.com/xwtk/hmg_nemesis) — xwtk 님, Gen5W에서 패키지를 개발하고 적용할 수 있는 환경을 만들어 주셔서 감사합니다.
- [Korea Projection (KP)](https://github.com/StopDragon/korea-projection) — StopDragon 님, 무선 안드로이드 오토 자동 연결 실패 시 재시도하는 방식을 참고했습니다. 감사합니다.

</details>

<details>
<summary><a name="기여자"></a><strong>기여자</strong></summary>

| 기여자 | 역할 |
| --- | --- |
| [JJHAHA1551271](https://github.com/JJHAHA1551271) | 프로젝트 기획·개발·실차 검증 |
| [Codex](https://github.com/codex) | 코드 작성·분석·최적화·문서화 지원 |

</details>

<details>
<summary><a name="라이선스"></a><strong>라이선스</strong></summary>

[1.0.0 소스 코드](https://github.com/JJHAHA1551271/AA-Connect-Assist/releases/download/1.0.0/AA-Connect-Assist-1.0.0-source.zip)를 포함한 AA Connect Assist의 자체 코드는 [GNU AGPL v3.0](./LICENSE) (`AGPL-3.0-only`)에 따라 배포합니다.

외부 구성 요소에는 각 저작권자의 라이선스가 적용됩니다.

</details>
