# NW-112에서 Ubuntu 26.04 사용

확인일 2026-12-07

## Hyper-V 가상 머신

Ubuntu 26.04.1 LTS Desktop amd64 ISO로 설치하면 GNOME 로그인, 설정, 그래픽 앱을 사용할 수 있다. NW-112의 Hyper-V 서비스가 실행 중인 것을 확인했다. 시작 구성은 2세대 VM, vCPU 4개, RAM 8 GB, 동적 VHDX 최대 100 GB를 권장한다. Secure Boot는 Microsoft UEFI Certificate Authority 템플릿을 사용한다.

게스트 OS를 별도로 유지하고 체크포인트를 사용할 수 있다. 실행 중 호스트 RAM과 저장 공간을 더 사용하며, 그래픽 성능과 USB 장치 연결에는 제약이 있다.

- [Ubuntu Desktop 다운로드](https://ubuntu.com/download/desktop)
- [Ubuntu Hyper-V 설정](https://ubuntu.com/os/docs/latest/how-to/windows-integration/ubuntu-on-hyper-v/)

## Docker

공식 ubuntu:26.04 이미지는 터미널, 패키지 테스트, 빌드 환경에 적합하다. 이미지로 환경을 빠르게 재현할 수 있으며, 컨테이너를 삭제한 뒤에도 보존할 데이터는 볼륨이나 바인드 마운트에 둔다. 기본 이미지에는 GNOME 데스크톱이 없으며 GUI를 제공하려면 별도 구성과 유지보수가 필요하다.

- [공식 Ubuntu Docker 이미지](https://hub.docker.com/_/ubuntu)

## VM 사용 중 절전 조건

- 전원 연결 및 덮개 열림 상태에서 Windows의 일반 유휴 절전 타이머는 꺼져 있다. 화면은 30분 후 꺼진다.
- 배터리 사용 중 Windows의 유휴 절전 타이머는 15분이며 화면은 3분 후 꺼진다.
- 덮개를 닫으면 전원 연결 여부와 관계없이 Windows가 절전 모드로 전환된다.
- Ubuntu 게스트의 자동 절전 설정과 실제 VM의 유휴 동작은 확인 대상이다.

## Windows에서 원격 접속

- Ubuntu의 GNOME 원격 로그인(RDP)을 사용한다. 지정된 LAN IP를 적용한 뒤 Windows에서 연결한다.
- Ubuntu 설치 후 설정 → 시스템 → 원격 데스크톱 → 원격 로그인을 켜고 접속 정보를 확인한다.
- Windows에서 원격 데스크톱 연결(mstsc)을 열고 192.168.0.99:3389로 접속한다. VM 초기 설치는 Hyper-V 콘솔에서 진행한다.
- 연결 테스트는 Ubuntu 설치와 원격 로그인 설정이 끝난 후 진행한다.

[Ubuntu 원격 데스크톱 안내](https://documentation.ubuntu.com/desktop/en/24.04/how-to/share-your-desktop-remotely/)

## VM 설치 진행

- Hyper-V VM을 생성하고 이름을 099-U26-NW-112로 변경했다. 2세대, vCPU 4개, RAM 8 GB, 기본 스위치, 최대 100 GB 동적 VHDX.
- Ubuntu 26.04.1 Desktop amd64 ISO 다운로드 및 SHA-256 검증 완료. ISO를 연결하고 VM을 부팅한 뒤 사용자 요청으로 설치를 중단했다. VM이 꺼진 상태임을 확인했다. Ubuntu 설치와 원격 접속 설정은 완료되지 않았다.
## 지정 IP

- 목표 주소는 192.168.0.99/24이며, 현재 Windows Wi-Fi의 기본 게이트웨이는 192.168.0.1이다.
- 삭제된 VM은 기본 스위치에 연결되어 있었다. LAN 주소를 사용하려면 외부 가상 스위치로 연결한 뒤 공유기에서 DHCP 예약을 하거나 Ubuntu 내부에 고정 IP를 설정한다.
- 실제 적용 전 192.168.0.99의 사용 여부와 DHCP 범위를 확인한다. Ubuntu 설치가 중단된 상태라 IP 및 원격 접속 설정은 적용되지 않았다.
## VM 삭제

- 요청에 따라 Hyper-V에서 099-U26-NW-112를 삭제하고 목록에서 제거된 것을 확인했다.
- 100 GB 동적 VHDX와 Ubuntu 설치 ISO 파일은 보존했다.

## Hyper-V 기본 저장 경로

- Hyper-V 호스트에서 새 VM 구성 파일과 가상 디스크의 기본 경로가 모두 C:\Virtual Hard Disks로 설정된 것을 확인했다.

## VM 재생성

- 099-U26-NW-112를 C:\Virtual Hard Disks에 새로 생성했다. 2세대, vCPU 4개, RAM 8 GB, 100 GB 동적 VHDX, NW-112 Wi-Fi External 스위치.
- Ubuntu 26.04.1 LTS Desktop 설치 완료 화면을 확인했다. 가상 디스크로 재부팅하여 Ubuntu 로그인 화면을 확인했다. 192.168.0.99 원격 접속 점검 결과는 아래에 기록했다.

## Windows 접속 확인

- 2026-12-08 Windows에서 192.168.0.99의 ping 응답을 확인했다. TCP 3389 연결은 거부되어 RDP 로그인은 확인하지 못했다.
- Ubuntu 원격 로그인을 켠 뒤 TCP 3389 연결은 성공했다. RDP 초기 협상에서는 원격 호스트가 연결을 종료했으며, 원격 로그인 성공은 확인되지 않았다.
- Ubuntu 콘솔에서 원격 로그인과 포트 3389를 확인했다. 원격 로그인 사용자 이름과 암호 입력란은 비어 있었다.
- 후속 점검에서 192.168.0.99는 ping에 응답했으나 TCP 3389는 연결을 거부했다. Ubuntu 콘솔에서 원격 로그인 자격 증명이 저장되어 있고 원격 로그인 스위치는 꺼져 있으며 포트가 표시되지 않는 것을 확인했다.
- 원격 로그인을 다시 켠 뒤 Windows에서 192.168.0.99:3389 TCP 연결과 RDP 네트워크 수준 인증(NLA) 협상 성공을 확인했다. 사용자 계정 로그인은 확인하지 않았다.
- Windows 원격 데스크톱에서 Ubuntu 로그인 화면에 도달했다. Ubuntu의 보안 경고는 RDSTLS를 사용하도록 RDP 파일에 `use redirection server name:i:1`을 설정하라고 안내했다.
- 2026-12-08 Windows에서 192.168.0.99:3389로 Ubuntu 원격 접속에 성공했다고 사용자가 확인했다. 접속에 사용한 RDP 파일에는 `use redirection server name:i:1`을 적용했다.
