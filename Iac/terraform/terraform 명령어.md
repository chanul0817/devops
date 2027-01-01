# Terraform 명령어 정리

## 1. 초기화
```bash
terraform init
```
- Terraform 초기화
- provider 다운로드, .terraform 폴더 생성

## 2. 실행 계획 확인
```bash
terraform plan
```
- 적용 전 시뮬레이션
- 어떤 리소스가 생성/변경/삭제될지 보여줌

## 3. 실제 적용
```bash
terraform apply
```
- 실제로 리소스를 배포함
- 자동 승인 옵션: `-auto-approve`

## 4. 리소스 삭제
```bash
terraform destroy
```
- 모든 리소스를 삭제
- 자동 승인 옵션: `-auto-approve`

## 5. 상태 확인
```bash
terraform show
```
- 현재 상태 파일(tfstate)에 저장된 정보 출력

```bash
terraform state list
```
- 관리 중인 리소스 목록 출력

## 6. 문법 검사 & 포맷팅
```bash
terraform validate
```
- 문법 검사

```bash
terraform fmt
```
- 코드 자동 정리 (형식 맞춤)

## 7. output 값 출력
```bash
terraform output
```
- output 블록에 정의된 변수 출력

## 8. 모듈 다운로드
```bash
terraform get
```
- 필요한 모듈들 다운로드

## 9. 백엔드 재설정
```bash
terraform init -reconfigure
```
- 백엔드 설정 바뀐 경우 재초기화

### apply 전에 plan 보기

```bash
terraform plan
terraform apply
```

- `plan`은 실제로 무엇이 생성/수정/삭제될지 미리 보여줌
- 운영 환경에서는 `apply` 전에 `plan` 결과를 꼭 확인하는 게 안전함

### drift 확인

- 콘솔에서 직접 바꾼 리소스는 코드와 실제 상태가 벌어질 수 있음
- `terraform plan`에서 의도하지 않은 변경이 보이면 먼저 원인을 확인
- 운영에서는 직접 수정보다 코드 변경으로 맞추는 편이 좋음

### output 쓰는 이유

- 생성된 리소스 주소나 이름을 다음 단계에서 확인하기 쉽게 남김
- 민감한 값은 output으로 그대로 노출하지 않도록 조심
- 모듈 간 연결 값을 정리할 때도 자주 사용함

### terraform 작업 - 처음 볼 때

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제는 처음부터 결론내기보다 증상을 먼저 작게 나누는 게 좋음
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 배포 직후

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- 배포 직후 terraform 쪽 지표가 흔들리면 변경 범위부터 다시 확인
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 장애 시간대

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 확인은 장애가 시작된 시간과 마지막 정상 시간을 같이 잡고 봄
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 권한 볼 때

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제가 권한처럼 보여도 경로, 대상, 실행 주체를 같이 확인
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 되돌리기 전

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- terraform을 되돌리기 전에는 현재 상태를 남겨둬야 비교가 쉬움
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 운영에서 조심할 점

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 작업은 작은 변경이라도 영향 범위를 먼저 생각하고 진행
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 재현할 때

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 이슈는 한 번 더 재현되는지 확인해야 임시 현상과 구분됨
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 로그 남길 때

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- terraform 확인 결과는 다음 사람이 이어 볼 수 있게 짧게라도 기록
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 원인 좁히기

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 원인은 네트워크, 권한, 설정, 리소스로 나눠 보면 덜 헤맴
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 반복 장애

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제가 반복되면 자동 복구보다 왜 반복되는지 먼저 확인
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 체크리스트

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- terraform 체크리스트는 실제 장애 때 바로 칠 수 있을 정도로 짧게 유지
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 마무리 확인

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 조치 후에는 정상 지표가 돌아왔는지 마지막으로 확인
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 처음 볼 때 2

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제는 처음부터 결론내기보다 증상을 먼저 작게 나누는 게 좋음
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 배포 직후 2

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- 배포 직후 terraform 쪽 지표가 흔들리면 변경 범위부터 다시 확인
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 장애 시간대 2

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 확인은 장애가 시작된 시간과 마지막 정상 시간을 같이 잡고 봄
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 권한 볼 때 2

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제가 권한처럼 보여도 경로, 대상, 실행 주체를 같이 확인
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 되돌리기 전 2

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- terraform을 되돌리기 전에는 현재 상태를 남겨둬야 비교가 쉬움
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 운영에서 조심할 점 2

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 작업은 작은 변경이라도 영향 범위를 먼저 생각하고 진행
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 재현할 때 2

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 이슈는 한 번 더 재현되는지 확인해야 임시 현상과 구분됨
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 로그 남길 때 2

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- terraform 확인 결과는 다음 사람이 이어 볼 수 있게 짧게라도 기록
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 원인 좁히기 2

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 원인은 네트워크, 권한, 설정, 리소스로 나눠 보면 덜 헤맴
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 반복 장애 2

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제가 반복되면 자동 복구보다 왜 반복되는지 먼저 확인
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 체크리스트 2

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- terraform 체크리스트는 실제 장애 때 바로 칠 수 있을 정도로 짧게 유지
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 마무리 확인 2

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 조치 후에는 정상 지표가 돌아왔는지 마지막으로 확인
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 처음 볼 때 3

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제는 처음부터 결론내기보다 증상을 먼저 작게 나누는 게 좋음
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 배포 직후 3

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- 배포 직후 terraform 쪽 지표가 흔들리면 변경 범위부터 다시 확인
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 장애 시간대 3

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 확인은 장애가 시작된 시간과 마지막 정상 시간을 같이 잡고 봄
- 민감한 값이 plan이나 output에 노출되지 않게 조심

### terraform 작업 - 권한 볼 때 3

- 콘솔에서 직접 바꾼 값은 drift로 잡힐 수 있음
- terraform 문제가 권한처럼 보여도 경로, 대상, 실행 주체를 같이 확인
- provider 버전과 lock 파일 변경도 같이 확인

### terraform 작업 - 되돌리기 전 3

- apply 전에는 plan에서 삭제 항목을 먼저 확인
- terraform을 되돌리기 전에는 현재 상태를 남겨둬야 비교가 쉬움
- 운영 IaC는 작은 변경으로 나눠서 보는 편이 안전함

### terraform 작업 - 운영에서 조심할 점 3

- state가 실제 리소스와 맞는지 의심될 때가 있음
- terraform 작업은 작은 변경이라도 영향 범위를 먼저 생각하고 진행
- 민감한 값이 plan이나 output에 노출되지 않게 조심

