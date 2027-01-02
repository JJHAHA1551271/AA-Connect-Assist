# 증상별 확인 방법

[README로 돌아가기](./README.md) · [차량 제보 양식](https://github.com/JJHAHA1551271/AA-Connect-Assist/issues/new?template=01-vehicle-report.yml)

<details>
<summary><strong>자동 연결은 되는데 화면이 열리지 않아요.</strong></summary>

화면 전환은 순정 폰 프로젝션 서비스가 처리합니다. AA Connect Assist는 화면을 강제로 열지 않습니다. [차량 제보 양식](https://github.com/JJHAHA1551271/AA-Connect-Assist/issues/new?template=01-vehicle-report.yml)에는 자동 연결 O, 자동 전환 X로 기록하세요.

</details>

<details>
<summary><strong>원격시동 후에는 재시도 기록이 없어요.</strong></summary>

`STOP_NO_EARLY_CANDIDATE`는 순정 서비스가 시작되기 전 준비 신호가 감지되지 않아 추가 전송 없이 종료했다는 뜻입니다. 탑승 후 자연스럽게 연결된다면 재시도할 필요가 없습니다.

</details>

<details>
<summary><strong>신호를 다시 보냈는데 연결되지 않아요.</strong></summary>

`READY_1_CALLBACK_RETURNED`는 순정 서비스의 준비 신호 처리가 반환됐다는 기록입니다. 실제 연결 여부는 휴대전화와 차량에서 별도로 확인해 주세요.

</details>

<details>
<summary><strong>제보할 때 어떤 로그가 필요한가요?</strong></summary>

연결 문제는 `aa-connect-assist.log`, 패치 문제는 `livepatch-local.aa.connect-assist.log`에서 해당 구간을 확인하세요. 개인정보를 지운 뒤 필요한 부분만 첨부해 주세요.

</details>
