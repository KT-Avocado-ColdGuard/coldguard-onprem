# ColdGuard 온프레미스 설정

시설 VM(Ubuntu 24.04, k3s v1.37.2)에 배포한 설정 파일 모음입니다.
비밀번호·개인키는 포함하지 않습니다. Secret은 배포 시 별도로 생성합니다.

| 폴더 | 내용 |
|---|---|
| certs/ | 자체 CA 공개 인증서, 서버 인증서 SAN 설정 |
| mosquitto/ | 브로커 설정, ACL, k8s 매니페스트 |
| mysql/ | DB 매니페스트, 스키마, 계정 생성 스크립트 |
| apps/ | collector·controller·field-web 매니페스트 |
| monitoring/ | exporter, Prometheus Agent |
| host/ | netplan, ufw 규칙, cni0-guard(절전 복귀 시 k3s 네트워크 자동 복구) |

적용 순서: mosquitto → mysql → apps → monitoring
