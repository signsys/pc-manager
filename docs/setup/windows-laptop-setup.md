# Windows 노트북 설정 가이드

새 Windows 노트북을 초기 설정하고, 장비별 구성과 검증 결과를 기록하는 저장소입니다. [NW-112 관리 기록](../NW-112/Readme.md)은 실제 설정 사례입니다.

## 1. Windows 기본 설정

- [ ] Windows 업데이트를 실행하고 필요한 재부팅을 마칩니다.
- [ ] 장치 관리자에서 인식되지 않은 장치가 있는지 확인하고 제조사 지원 페이지에서 필요한 드라이버를 설치합니다.
- [ ] Windows 버전, 모델, CPU, 메모리, 디스크 여유 공간을 확인합니다. PowerShell에서 아래 명령을 실행합니다.
- [ ] 노트북을 전원에 연결했을 때와 배터리로 사용할 때의 절전 및 덮개 닫기 동작을 확인합니다. VM을 장시간 실행할 경우 호스트 절전이 작업에 영향을 줄 수 있습니다.

```powershell
winver
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model, TotalPhysicalMemory
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
Get-PSDrive C | Select-Object Used, Free
powercfg /getactivescheme
```

## 2. Git 설치 및 저장소 열기

PowerShell에서 Git 설치 여부를 확인합니다. Git이 없으면 아래 설치 명령을 실행하거나 Git for Windows 공식 설치 파일을 사용합니다. [Git for Windows 다운로드](https://git-scm.com/download/win)

```powershell
winget install --id Git.Git --exact --source winget
```

설치 후 PowerShell을 새로 열고 저장소를 둘 상위 폴더에서 실행합니다. 저장소 접근 권한이 필요하면 GitHub 계정으로 인증합니다.

```powershell
git --version
git clone https://github.com/signsys/pc-manager.git
Set-Location pc-manager
git status --short --branch
```

이미 클론한 저장소는 작업 내용을 확인한 뒤 `git pull --ff-only`로 업데이트합니다.

## 3. Docker Desktop 설치 및 검증

Linux 컨테이너가 필요한 경우 진행합니다. 작업 관리자에서 CPU 가상화 상태를 확인하고, WSL이 없는 경우 관리자 PowerShell에서 설치합니다. Windows가 요청하면 재부팅합니다. [Microsoft WSL 설치 안내](https://learn.microsoft.com/windows/wsl/install) · [Docker Desktop Windows 설치 안내](https://docs.docker.com/desktop/setup/install/windows-install/)

```powershell
wsl --install --no-distribution
wsl --version
```

Docker Desktop을 공식 설치 파일로 설치하고 WSL 2 백엔드를 사용합니다. Docker Desktop을 열어 엔진 시작을 기다린 뒤 아래 명령을 실행합니다. `docker version`에 서버 정보가 표시되고, `hello-world` 실행에서 `Hello from Docker!`가 나오면 검증이 완료됩니다.

```powershell
docker version
docker compose version
docker run --rm hello-world
```

## 4. Ubuntu Desktop VM과 원격 접속

전체 Ubuntu 데스크톱이 필요한 경우 Hyper-V를 사용할 수 있는 Windows 에디션인지 확인합니다. Ubuntu 터미널이나 패키지 테스트만 필요하면 Docker의 공식 Ubuntu 이미지를 사용할 수 있습니다. [Microsoft Hyper-V 설치 안내](https://learn.microsoft.com/windows-server/virtualization/hyper-v/get-started/install-hyper-v) · [공식 Ubuntu Docker 이미지](https://hub.docker.com/_/ubuntu)

1. Ubuntu LTS Desktop ISO를 내려받고 공식 체크섬과 비교합니다. [Ubuntu Desktop 다운로드](https://ubuntu.com/download/desktop)
2. Hyper-V에서 2세대 VM을 만들고 Secure Boot에 **Microsoft UEFI Certificate Authority** 템플릿을 적용합니다. NW-112는 vCPU 4개, RAM 8GiB, 최대 100GiB 동적 디스크를 사용했습니다. 새 장비에 맞게 조정합니다. [Ubuntu Hyper-V 설정](https://ubuntu.com/os/docs/latest/how-to/windows-integration/ubuntu-on-hyper-v/)
3. ISO로 설치한 뒤 가상 디스크에서 재부팅해 로그인 화면을 확인합니다.
4. LAN에서 고정 주소가 필요하면 VM 네트워크와 공유기 DHCP 범위를 확인한 뒤, 해당 네트워크에서 사용할 수 있는 주소를 예약하거나 할당합니다. NW-112의 IP를 다른 VM에 그대로 적용하면 주소가 충돌할 수 있습니다.
5. Ubuntu의 **설정 → 시스템 → 원격 데스크톱 → 원격 로그인**에서 기능과 자격 증명을 설정합니다. Ubuntu 콘솔에서 로그아웃한 뒤 Windows의 원격 데스크톱 연결(`mstsc`)에서 VM 주소로 접속합니다. [Ubuntu 원격 데스크톱 설정](https://documentation.ubuntu.com/desktop/en/24.04/how-to/share-your-desktop-remotely/)
6. 연결이 안 되면 Windows에서 `Test-NetConnection -ComputerName <VM-IP> -Port 3389`로 포트를 확인합니다. Ubuntu에서 RDSTLS 설정 안내가 나오면 저장한 `.rdp` 파일에 `use redirection server name:i:1`을 적용한 뒤 다시 접속합니다.

## 5. 장비별 기록 남기기

1. 저장소 루트 기준으로 `docs/<장비 ID>/`를 만들고, `Readme.md`에 장비 문서의 상대 링크를 정리합니다.
2. 사양, 설치한 도구와 버전, 설정값, 검증 날짜와 결과를 Markdown 문서로 기록합니다. 암호와 토큰은 저장소에 넣지 않습니다.
3. 새 PC에서 Codex로 작업할 때는 클론한 저장소를 프로젝트로 열고, 장비별 `Readme.md`와 [채팅 경로 설정](../../chat/chat-paths.txt)을 작업 문맥으로 사용합니다.

기존 사례는 [NW-112 관리 기록](../NW-112/Readme.md)에서 확인할 수 있습니다.
