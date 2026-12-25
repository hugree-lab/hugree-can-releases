# hugree-can

CAN · CAN FD 버스를 한 화면에서 보고 송신하는 무료 데스크톱 도구 · A free desktop tool to watch and transmit on CAN and CAN FD buses — hugree lab

**[최신 판 받기 · Download the latest release](https://github.com/hugree-lab/hugree-can-releases/releases/latest)** · [한국어](#한국어) · [English](#english)

이 저장소에는 설치 파일(Releases)과 안내만 있습니다. 소스 코드는 공개하지 않습니다.
This repository holds only the installers (Releases) and this guide. The source code is not public.

## 한국어

### hugree-can은

PEAK · Vector · Intrepid CAN 장치, 리눅스 SocketCAN 장치, 저가 USB 시리얼 어댑터(slcan)를 한 앱에서 씁니다. 여러 채널을 같이 열어 한 Trace에서 봅니다.

- 연결: PEAK · Vector · Intrepid(윈도우), SocketCAN(리눅스 x64 · arm64: 라즈베리 파이 CAN HAT, 커널 드라이버가 있는 USB CAN 어댑터), USB 시리얼 어댑터(slcan: CANable · CANtact · Arduino + MCP2515, 드라이버 설치 없음), 가상 버스. CAN FD 지원
- Trace(시간순 · ID 고정, Trace 창 여러 개, 여러 ID · 제외 · 정확한 ID · 시그널 이름 필터, 행을 펼쳐 시그널 보기, 조건 검색 · 조건 강조 · 북마크, 필터 결과를 로그로 저장)
- 송신(1회 · 주기 · 단축키 · 카운터 · 체크섬 자동 계산(AUTOSAR E2E 프로파일 1 · 2 · 5 포함), 노드의 메시지 모두 송신, 버스트 · 수신 ID 트리거 · 시그널 파형), DBC 해석 · 편집(여러 DBC를 함께 열기 · 채널마다 다른 DBC, DBC 비교, PEAK .sym 읽기, 확장 멀티플렉싱, C 헤더로 내보내기). DBC가 없으면 비트를 드래그해 시그널을 만듭니다
- 시그널 그래프(실시간 · 열어 둔 로그 전체, 조건 트리거, PNG 복사 · CSV 저장), 모든 시그널 표, 워치, 패널(게이지 · 램프 · 슬라이더 · 버튼을 DBC 시그널에 연결), 자동화 스크립트('메시지를 수신하면' · '몇 ms마다')
- 진단: ISO-TP · UDS(세션 · DID 읽기 · DTC · 0x27 보안 접근), OBD-II(차대번호 · 고장 코드 · 실시간 값), J1939 PGN 해석, 버스 통계, 채널 사이 게이트웨이(전달하면서 값 바꾸기)
- 로깅 · 로그 열기 · 재생(BLF · candump · ASC · TRC · CSV, 사전 트리거 로깅), 프로젝트 저장 · 열기, 다시 켜면 이어서, 파일 드래그 앤 드롭, 버스 로드 %, 진단 정보 복사
- 라이트 · 다크 테마, 글자 크기, 화면 배치 저장, 화면 언어 한국어 · English
- 사용 설명서(PDF, 한국어 · 영어)가 함께 설치됩니다. **도움말 → 사용 설명서(PDF)**에서 엽니다

장치가 없으면 처음 화면의 **장치 없이 체험**을 클릭하세요. 가상 버스 · 연습용 ECU · 예제 DBC로 바로 써 볼 수 있습니다.

### Trace 필터 쓰는 법

| 입력 | 보이는 것 |
|---|---|
| `100 200` | ID나 메시지 이름에 `100` 또는 `200`이 들어 있는 프레임(`18FEF100`도 보입니다) |
| `0x100 0x200` | ID가 정확히 0x100 또는 0x200인 프레임 |
| `0x18FEF100` | 확장 ID 18FEF100만(확장 ID는 8자리로 씁니다) |
| `!400` | ID나 이름에 `400`이 들어 있는 것을 뺀 나머지 |
| `Engine !0x200` | 이름에 Engine이 들어 있는 것 가운데 0x200을 뺀 것 |

행을 오른쪽 클릭하면 그 ID만 보기 · 제외 · 송신 목록에 추가 · DBC에서 편집 · 행 복사를 할 수 있습니다.

### 지금 상태: 0.1.5 미리 보기판

장치 없이 되는 기능은 가상 버스로 시험했지만, 실제 장치 시험은 끝나지 않았습니다. 아래 실제 장치 확인은 0.1.0까지 한 것이고, **0.1.1 ~ 0.1.5로 다시 확인하지는 않았습니다.** 바뀐 것은 [Releases](https://github.com/hugree-lab/hugree-can-releases/releases)에 있습니다.

| 연결 | 시험한 것 |
|---|---|
| 윈도우 · PEAK (PCAN-USB FD) | 윈도우 11에서 실제 장치로 주요 항목 확인(클래식 · CAN FD 비트 타이밍, Listen-only, PCAN-View와 같이 쓰기, USB를 다시 꽂으면 저절로 다시 연결). 나머지는 시험 중 |
| 윈도우 · Vector (VN5640) | CAN FD 설정을 실제 장치로 확인. 나머지는 시험 중 |
| 윈도우 · Intrepid (ValueCAN 4-2) | 실제 장치로 시험 중 |
| 리눅스 · SocketCAN | GitHub Actions에서 가상 CAN(vcan) · 설정 도우미 시험(x64 · arm64). .deb는 GitHub Actions의 데비안 12 컨테이너(가상 화면)에서 설치 · 실행 · 삭제, 우분투 24.04 · 데비안 13 컨테이너에서 설치(필요한 라이브러리 확인) |
| 라즈베리 파이 CAN HAT (MCP2515 · MCP2518FD), 리눅스 USB 어댑터 | **실제 장치로 아직 시험하지 않았습니다.** 실제 라즈베리 파이 보드에서도 아직입니다 |
| USB 시리얼 어댑터 (slcan) | **실제 장치로 아직 시험하지 않았습니다.** 가짜 어댑터로만 확인했습니다 |

### 받기

| 파일 | 대상 |
|---|---|
| `hugree-can_0.1.5_x64-setup.exe` | 윈도우 10 · 11 (64비트) — 보통 이것 |
| `hugree-can_0.1.5_x64_en-US.msi` | 윈도우 10 · 11 (64비트), MSI(배포 도구로 설치할 때) |
| `hugree-can_0.1.5_arm64.deb` | 라즈베리 파이 4 · 5 (64비트 Raspberry Pi OS), ARM64 리눅스 |
| `hugree-can_0.1.5_amd64.deb` | 리눅스 PC (x64) |
| `SHA256SUMS` | 파일 확인용 SHA-256 값 |

### 설치 — 윈도우

1. `hugree-can_0.1.5_x64-setup.exe`를 실행합니다. 코드 서명이 없어 'Windows의 PC 보호' 화면이 나오면, 파일을 확인(아래 '받은 파일 확인')한 뒤 **추가 정보 → 실행**을 클릭합니다. 브라우저가 경고하면 파일을 유지하도록 선택합니다.
   - 윈도우 11에서 **스마트 앱 컨트롤**(Smart App Control)이 켜져 있으면 서명 없는 설치 파일과 앱이 차단되고 '실행' 버튼이 나오지 않습니다. 코드 서명된 판이 나오기 전까지는 그런 PC에서 설치할 수 없습니다. 스마트 앱 컨트롤을 끄면 설치되지만 PC의 보호 기능을 끄는 일이고, 윈도우 버전에 따라 다시 켜려면 윈도우를 새로 설치해야 할 수 있습니다. 회사 PC라면 관리자와 먼저 상의하세요.
2. 설치 화면에서 사용 조건을 읽고 동의합니다. WebView2 런타임이 없는 PC에서는 설치 프로그램이 Microsoft에서 받아 설치합니다(인터넷 필요).
3. hugree-can에는 제조사 드라이버 · DLL이 들어 있지 않습니다. 쓰는 장치의 드라이버를 제조사에서 받아 먼저 설치하면, hugree-can이 실행 중에 찾아 불러옵니다. 가상 버스는 드라이버 없이 됩니다.

| 장치 | 설치할 것 |
|---|---|
| PEAK | PEAK-System 장치 드라이버(PCAN-Basic 포함, 4.4 이상) |
| Vector | Vector Driver Setup(XL Driver Library 포함, 9.7 이상) |
| Intrepid | Vehicle Spy 3 또는 Intrepid 장치 드라이버(`icsneo40.dll`) |
| USB 시리얼 (slcan) | 따로 없음. 어댑터에 slcan 펌웨어가 들어 있어야 합니다 |

앞 판(0.1.0 ~ 0.1.3)을 쓰고 있었다면 지우지 말고 같은 종류의 새 설치 파일로 덮어 설치합니다(setup.exe로 설치했으면 setup.exe, MSI면 MSI). 프로젝트 · 설정 · 로그는 그대로 남습니다.

앱을 켠 뒤에 드라이버를 설치했으면 연결 창의 ↻(장치 · 드라이버 다시 검색)를 클릭합니다. 지울 때는 윈도우 설정 → 앱에서 hugree-can을 제거합니다.

### 설치 — 리눅스 · 라즈베리 파이

대상: 64비트 Raspberry Pi OS(bookworm 이후), 데비안 12 이상, 우분투 24.04 이상. 데스크톱(화면)이 있는 판이어야 합니다(Raspberry Pi OS Lite처럼 데스크톱이 없으면 창을 띄울 수 없습니다). .deb는 데비안 12에서 만듭니다. 32비트(armhf) OS에는 설치되지 않습니다.

설치하기 전에 `dpkg --print-architecture`로 OS의 아키텍처를 확인합니다. `arm64`면 `_arm64.deb`, `amd64`면 `_amd64.deb`입니다. `armhf`가 나오면 32비트 OS라 설치할 수 없습니다(라즈베리 파이 4 · 5에서 32비트 OS를 쓰면 `uname -m`은 `aarch64`로 나와도 OS는 32비트입니다).

```bash
sudo apt install ./hugree-can_0.1.5_arm64.deb   # 리눅스 PC는 _amd64.deb. 앞의 ./까지 적습니다
```

필요한 라이브러리(WebKitGTK · libcap2-bin)는 apt가 같이 받습니다. 홈 폴더에서 설치하면 `N: Download is performed unsandboxed as root …` 줄이 나올 수 있는데, 알림일 뿐 설치는 정상입니다. 메뉴에서 켜거나 터미널에서 `hugree-can`을 실행합니다. 앱(`/usr/bin/hugree-can`), 메뉴 항목, 사용 조건 · 제3자 고지(`/usr/share/doc/hugree-can/`)와 함께 **설정 도우미** `/usr/lib/hugree-can/hc-canctl`이 설치됩니다.

- 설정 도우미는 CAN 인터페이스의 비트 타이밍 · CAN FD · Listen-only · Bus Off 복구(restart-ms) · 송신 큐 길이를 넣고 인터페이스를 켜고 끄는 일만 하는 작은 프로그램입니다. 이 일에는 관리자 권한(CAP_NET_ADMIN)이 필요해서, 설치할 때 이 파일 하나에만 `cap_net_admin` 파일 권한을 줍니다. setuid가 아니어서 root로 돌지 않습니다. 그래서 연결 창에서 비밀번호 없이 비트레이트를 바꿉니다.
- 이 컴퓨터의 **모든 사용자**가 비밀번호 없이 도우미로 CAN 인터페이스 설정을 바꾸고 켜고 끌 수 있습니다(CAN 인터페이스만, 다른 네트워크는 건드리지 않습니다). 여러 사람이 쓰는 컴퓨터에서 이것을 막으려면 `sudo setcap -r /usr/lib/hugree-can/hc-canctl`로 권한을 뺍니다.
- 도우미를 쓸 수 없으면(위처럼 권한을 뺐을 때 등) 연결 창이 터미널에서 실행할 설정 명령(`sudo ip link set …`)을 **복사** 버튼과 함께 보여 줍니다. 실행한 뒤 다시 연결합니다.

**CAN HAT 켜기.** `sudo nano /boot/firmware/config.txt`를 열어 **맨 끝**에 `[all]` 한 줄과 보드의 줄을 넣고 재부팅합니다. 아래는 예입니다. oscillator(크리스털 주파수) · interrupt(GPIO 번호) · SPI 자리는 보드마다 다르니 **보드 제조사 안내와 CAN 칩 옆 크리스털 표시**(16.000 · 12.000 · 8.000 · 40.000)를 확인하세요. 크리스털 값이 틀리면 칩은 잡히지만 모든 비트레이트가 틀어져 통신이 되지 않습니다.

```ini
[all]
dtparam=spi=on
# MCP2515 — 크리스털 16 MHz, 인터럽트 GPIO25
dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
# MCP2518FD는 위 줄 대신 — 40 MHz(기본값이라 적지 않음), SPI0 CE0, 인터럽트 GPIO25
# dtoverlay=mcp251xfd,spi0-0,interrupt=25
```

- 오버레이 이름은 꼬리 없이 씁니다(옛 안내의 `mcp2515-can0-overlay` 꼴이 아님). 2채널 보드는 두 번째 줄(`mcp2515-can1`, `mcp251xfd,spi0-1` 등)에도 보드의 `interrupt=`를 꼭 적습니다.
- 재부팅 뒤 `sudo dmesg | grep -i mcp25`에 `successfully initialized`가 있고, `ip -details link show can0`에 `link/can`과 `clock`(16 MHz MCP2515는 `8000000` — 크리스털의 절반, MCP2518FD는 `40000000`)이 보이면 됩니다.
- 그다음 **채널 연결** → SocketCAN → `can0 (mcp251x)`(MCP2518FD는 `mcp251xfd`)를 선택해 연결합니다. 꺼져 있는 인터페이스는 이름 뒤에 ' — 꺼짐'이 붙고, 앱이 비트레이트를 넣고 켭니다. '고급: 비트 타이밍' 미리 보기는 장치 클록으로 계산하므로, 크리스털이 12 · 8 MHz인 보드에서 낼 수 없는 비트레이트를 연결 전에 알려 줍니다.

커널 드라이버가 있는 USB CAN 어댑터(candleLight 등 `gs_usb`, PCAN-USB `peak_usb`)도 꽂으면 `can0` · `can1`처럼 SocketCAN 채널로 보입니다.

slcan 펌웨어가 든 USB 시리얼 어댑터는 연결 창에서 **USB 시리얼 (slcan)**을 고릅니다. 포트를 열 권한이 없다고 나오면 `sudo usermod -aG dialout $USER`를 실행하고 다시 로그인합니다.

리눅스에서 창이 하얗게 비거나 깨지면(라즈베리 파이, 일부 그래픽 카드 · 가상 머신) 터미널에서 `HUGREE_CAN_SAFE_RENDER=1 hugree-can`으로 켭니다.

지울 때는 `sudo apt remove hugree-can`(설정 도우미와 그 권한도 같이 지워집니다). 새 판은 새 .deb로 같은 `apt install`을 합니다.

### 받은 파일 확인

받은 파일과 `SHA256SUMS`를 같은 폴더에 두고, 리눅스는 `sha256sum -c --ignore-missing SHA256SUMS`(파일 이름 뒤에 `OK`), 윈도우는 PowerShell에서 `Get-FileHash .\hugree-can_0.1.5_x64-setup.exe -Algorithm SHA256`을 실행합니다. 윈도우는 나온 Hash가 `SHA256SUMS`의 같은 파일 줄과 같으면 됩니다(대소문자는 상관없습니다).

### 개인정보

- 앱에는 인터넷에 접속하는 기능이 없습니다. 텔레메트리 · 사용 통계 · 광고 · 계정 · 로그인 · 자동 업데이트가 없고, 오프라인에서 다 됩니다. 새 판은 이 저장소의 Releases에서 확인하세요.
- **진단 정보 복사**는 클립보드에 복사만 합니다. 장치 일련번호 · 사용자 이름이 들어가지 않게 만들었지만, 보내기 전에 한 번 훑어봐 주세요.
- 윈도우 설치 프로그램은 PC에 WebView2 런타임이 없을 때만 Microsoft에서 받습니다.

### 사용 조건

hugree-can은 오픈 소스가 아닌 프리웨어입니다. 전문은 [LICENSE](LICENSE)(한국어 원문 + 영어 번역, 뜻이 다르면 한국어 원문을 따름).

- 누구나 무료로 쓸 수 있습니다(개인 · 회사 업무 · 상업적 작업 포함).
- hugree lab이 배포한 설치 파일을 고치지 않고 LICENSE · THIRD-PARTY-NOTICES.txt와 함께 두면 무료로 나눠 줄 수 있습니다. 판매하거나 대가를 받거나 판매하는 제품에 넣을 수는 없습니다.
- 수정 · 디컴파일 · 리버스 엔지니어링은 금지입니다(법이 명시적으로 허용하는 경우와, 앱이 쓰는 라이브러리의 라이선스(예: 리눅스의 LGPL 시스템 라이브러리)가 허용하도록 요구하는 범위는 예외).
- 보증이 없습니다. CAN 버스에 송신한 프레임의 결과는 사용자의 책임입니다.

함께 들어간 오픈 소스 구성 요소와 그 라이선스는 설치 파일 안의 `THIRD-PARTY-NOTICES.txt`에 있습니다(윈도우: 설치 폴더, 리눅스: `/usr/share/doc/hugree-can/`).

### 피드백

문제나 의견은 이 저장소의 [Issues](https://github.com/hugree-lab/hugree-can-releases/issues)에 남겨 주세요(GitHub 계정이 필요하고, 쓴 글은 누구나 볼 수 있습니다). 문제를 알릴 때는 한 일, 빨간 오류 메시지 그대로, 상태 표시줄의 **진단 정보 복사** 결과를 같이 적어 주세요. 회사 · 차량 정보가 담긴 로그 · DBC 파일은 올리지 마세요.

## English

### What hugree-can is

One app for PEAK, Vector and Intrepid CAN devices, Linux SocketCAN devices and low-cost USB serial adapters (slcan). Open several channels at once and see them in one Trace.

- Connect: PEAK, Vector, Intrepid (Windows), SocketCAN (Linux x64 and arm64: Raspberry Pi CAN HATs, USB CAN adapters with kernel drivers), USB serial adapters (slcan: CANable, CANtact, Arduino + MCP2515; no driver to install), virtual bus. CAN FD supported
- Trace (Chronological, Fixed; several Trace windows; filters for several IDs, exclusions, exact IDs and signal names; expand rows to see signals; find by condition, highlight rules, bookmarks; save the filtered frames as a log)
- Transmit (once, cyclic, shortcut keys, counters, automatic checksums including AUTOSAR E2E profiles 1, 2 and 5; all messages of a node; bursts, Rx ID triggers, signal waveforms), DBC decoding and editing (several DBCs at once, a different DBC per channel, DBC compare, PEAK .sym reading, extended multiplexing, export as a C header). Without a DBC, drag over bits to create a signal
- Signal graphs (live, or a whole open log; condition trigger; copy as PNG, save as CSV), a table of all signals, Watch, panels (gauges, lamps, sliders and buttons bound to DBC signals), scripts ("on message received", "every N ms")
- Diagnostics: ISO-TP and UDS (sessions, DID reads, DTCs, 0x27 security access), OBD-II (VIN, trouble codes, live data), J1939 PGN decoding, bus statistics, a gateway between channels that can change values
- Logging, opening and replaying logs (BLF, candump, ASC, TRC, CSV; pre-trigger logging), projects, resume where you left off, drag and drop files, bus load %, Copy diagnostics
- Light and dark themes, zoom, saved layouts; UI in Korean and English
- A user manual (PDF, English and Korean) is installed with the app. Open it with **Help → User manual (PDF)**

No device? Click **Try without a device** on the start screen to use the virtual bus, the Demo ECU and the Sample DBC right away.

### Trace filters

| Type | Shows |
|---|---|
| `100 200` | Frames whose ID or message name contains `100` or `200` (`18FEF100` matches too) |
| `0x100 0x200` | Frames with exactly ID 0x100 or 0x200 |
| `0x18FEF100` | Only extended ID 18FEF100 (write extended IDs with 8 digits) |
| `!400` | Everything except frames whose ID or name contains `400` |
| `Engine !0x200` | Names containing Engine, without 0x200 |

Right-click a row to show only that ID, exclude it, add it to the transmit list, edit it in the DBC, or copy the row.

### Status: 0.1.5 preview

Everything that works without a device was tested on the virtual bus, but testing with real devices is not finished. The real-device checks below were done up to 0.1.0 and **have not been repeated with 0.1.1 to 0.1.5.** See [Releases](https://github.com/hugree-lab/hugree-can-releases/releases) for what changed.

| Connection | What was tested |
|---|---|
| Windows · PEAK (PCAN-USB FD) | Main items checked with a real device on Windows 11 (classic and CAN FD bit timing, Listen-only, sharing with PCAN-View, automatic reconnect after replugging USB). The rest is being tested |
| Windows · Vector (VN5640) | CAN FD settings checked with a real device. The rest is being tested |
| Windows · Intrepid (ValueCAN 4-2) | Being tested with a real device |
| Linux · SocketCAN | Virtual CAN (vcan) and the setup helper tested on GitHub Actions (x64, arm64). The .deb was installed, started and removed in a Debian 12 container on GitHub Actions (virtual display), and installed in Ubuntu 24.04 and Debian 13 containers (required libraries checked) |
| Raspberry Pi CAN HATs (MCP2515, MCP2518FD), Linux USB adapters | **Not yet tested with real hardware.** Not yet run on a real Raspberry Pi board either |
| USB serial adapters (slcan) | **Not yet tested with real hardware**, only with simulated adapters |

### Downloads

| File | For |
|---|---|
| `hugree-can_0.1.5_x64-setup.exe` | Windows 10 and 11 (64-bit) — use this one in most cases |
| `hugree-can_0.1.5_x64_en-US.msi` | Windows 10 and 11 (64-bit), MSI (for deployment tools) |
| `hugree-can_0.1.5_arm64.deb` | Raspberry Pi 4 and 5 (64-bit Raspberry Pi OS), ARM64 Linux |
| `hugree-can_0.1.5_amd64.deb` | Linux PCs (x64) |
| `SHA256SUMS` | SHA-256 checksums |

### Install — Windows

1. Run `hugree-can_0.1.5_x64-setup.exe`. The installer is not code-signed, so Windows may show "Windows protected your PC". Check the file (see "Verify downloads"), then click **More info → Run anyway**. If your browser warns about the download, choose to keep the file.
   - On Windows 11 with **Smart App Control** turned on, Windows blocks unsigned installers and apps and offers no "Run anyway". Until a code-signed version is available, this preview cannot be installed on such PCs. Turning Smart App Control off allows the installation, but it turns off a protection of the PC, and depending on the Windows version it may only be turned back on by reinstalling Windows. On a company PC, ask your administrator first.
2. Read and accept the license terms in the installer. If the PC has no WebView2 Runtime, the installer downloads it from Microsoft (internet needed).
3. hugree-can does not include vendor drivers or DLLs. Install the driver for your device from its vendor first; hugree-can finds and loads it at run time. The virtual bus needs no driver.

| Device | Install |
|---|---|
| PEAK | PEAK-System device driver (includes PCAN-Basic, 4.4 or later) |
| Vector | Vector Driver Setup (includes XL Driver Library, 9.7 or later) |
| Intrepid | Vehicle Spy 3 or the Intrepid device driver (`icsneo40.dll`) |
| USB serial (slcan) | Nothing. The adapter needs slcan firmware |

If you already have an earlier version (0.1.0 to 0.1.3), do not uninstall it: install the new file of the same kind over it (setup.exe over setup.exe, MSI over MSI). Projects, settings and logs are kept.

If you install a driver while the app is running, click ↻ (Rescan devices and drivers) in the Connect channel dialog. To uninstall, remove hugree-can under Windows Settings → Apps.

### Install — Linux and Raspberry Pi

For 64-bit Raspberry Pi OS (bookworm or later), Debian 12 or later, Ubuntu 24.04 or later. A desktop edition is required (without a desktop, as on Raspberry Pi OS Lite, the app cannot open its window). The .deb is built on Debian 12. It does not install on 32-bit (armhf) systems.

Before installing, check the system's architecture with `dpkg --print-architecture`: `arm64` takes `_arm64.deb`, `amd64` takes `_amd64.deb`. `armhf` means a 32-bit system, which is not supported (on a Raspberry Pi 4 or 5 running a 32-bit OS, `uname -m` can still show `aarch64`).

```bash
sudo apt install ./hugree-can_0.1.5_arm64.deb   # Linux PCs: _amd64.deb. Keep the leading ./
```

apt also fetches the libraries it needs (WebKitGTK, libcap2-bin). When you install from your home folder, apt may print `N: Download is performed unsandboxed as root …`; this is only a notice and the installation is fine. Start hugree-can from the menu or run `hugree-can` in a terminal. The package installs the app (`/usr/bin/hugree-can`), a menu entry, the license terms and third-party notices (`/usr/share/doc/hugree-can/`), and the **setup helper** `/usr/lib/hugree-can/hc-canctl`.

- The setup helper is a small program that only sets a CAN interface's bit timing, CAN FD, Listen-only, Bus Off recovery (restart-ms) and transmit queue length, and brings the interface up and down. Linux requires administrator rights (CAP_NET_ADMIN) for this, so the package gives this one file the `cap_net_admin` file capability when it installs. It is not setuid and does not run as root. This lets you change the bitrate in the Connect channel dialog without a password.
- **Every user** of the computer can use the helper to change CAN interface settings and bring CAN interfaces up and down without a password (CAN interfaces only; other network interfaces are not touched). To prevent this on a shared computer, remove the capability with `sudo setcap -r /usr/lib/hugree-can/hc-canctl`.
- If the helper cannot be used (for example after removing its capability as above), the Connect channel dialog shows a setup command (`sudo ip link set …`) with a **Copy** button. Run it in a terminal, then connect again.

**Enabling a CAN HAT.** Open `sudo nano /boot/firmware/config.txt`, add an `[all]` line and your board's lines at the **very end**, and reboot. The lines below are examples. The oscillator (crystal frequency), interrupt (GPIO number) and SPI position differ between boards, so check **your board maker's guide and the crystal marking next to the CAN chip** (16.000, 12.000, 8.000, 40.000). With a wrong crystal value the chip still initializes, but every bitrate is off and nothing gets through.

```ini
[all]
dtparam=spi=on
# MCP2515 — 16 MHz crystal, interrupt on GPIO25
dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
# MCP2518FD instead of the line above — 40 MHz (the default, so not written), SPI0 CE0, interrupt on GPIO25
# dtoverlay=mcp251xfd,spi0-0,interrupt=25
```

- Write overlay names without a suffix (not the old `mcp2515-can0-overlay` form). On two-channel boards, also give the second line (`mcp2515-can1`, `mcp251xfd,spi0-1`, …) the board's `interrupt=` value.
- After rebooting, `sudo dmesg | grep -i mcp25` should show `successfully initialized`, and `ip -details link show can0` should show `link/can` and a `clock` value (`8000000` for a 16 MHz MCP2515 — half the crystal; `40000000` for an MCP2518FD).
- Then click **Connect channel** → SocketCAN, select `can0 (mcp251x)` (`mcp251xfd` for an MCP2518FD) and connect. Interfaces that are down show ' — down' after the name; the app sets the bitrate and brings them up. The 'Advanced: Bit timing' preview is calculated from the device clock, so it tells you before connecting when a board with a 12 or 8 MHz crystal cannot make a bitrate.

USB CAN adapters with kernel drivers (candleLight and others with `gs_usb`, PCAN-USB with `peak_usb`) also appear as SocketCAN channels such as `can0` and `can1` when plugged in.

For USB serial adapters with slcan firmware, choose **USB serial (slcan)** in the Connect channel dialog. If the app reports no permission to open the port, run `sudo usermod -aG dialout $USER` and log in again.

If the window stays blank or looks broken on Linux (Raspberry Pi, some graphics cards or virtual machines), start it from a terminal with `HUGREE_CAN_SAFE_RENDER=1 hugree-can`.

To uninstall, run `sudo apt remove hugree-can` (the setup helper and its capability go with it). To update, run the same `apt install` with the new .deb.

### Verify downloads

Put the downloaded file and `SHA256SUMS` in the same folder. On Linux run `sha256sum -c --ignore-missing SHA256SUMS` (`OK` after the file name). On Windows run `Get-FileHash .\hugree-can_0.1.5_x64-setup.exe -Algorithm SHA256` in PowerShell; the Hash shown must match the line for the same file in `SHA256SUMS` (upper or lower case does not matter).

### Privacy

- The app has no feature that connects to the internet. There is no telemetry, usage statistics, advertising, account, login or automatic update, and everything works offline. Check this repository's Releases for new versions.
- **Copy diagnostics** only copies text to the clipboard. It is designed to leave out device serial numbers and user names, but please read it through before sending it to anyone.
- The Windows installer contacts Microsoft only to download the WebView2 Runtime when the PC does not have it.

### License

hugree-can is freeware, not open source. The full terms are in [LICENSE](LICENSE) (Korean original with an English translation; if they differ, the Korean text governs).

- Anyone may use it free of charge, including for work at a company and for commercial projects.
- You may give away the unmodified installers published by hugree lab free of charge, together with LICENSE and THIRD-PARTY-NOTICES.txt. You may not sell it, charge for passing it on, or include it in a product that is sold.
- Modifying, decompiling and reverse engineering are not allowed, except where the law expressly permits it or to the extent that the license of a library the app uses (for example, LGPL system libraries on Linux) requires it to be permitted.
- No warranty. You are responsible for the results of frames you send onto a CAN bus.

The open-source components included and their licenses are listed in `THIRD-PARTY-NOTICES.txt` inside each installer (Windows: the install folder; Linux: `/usr/share/doc/hugree-can/`).

### Feedback

Please report problems and send feedback through this repository's [Issues](https://github.com/hugree-lab/hugree-can-releases/issues) (a GitHub account is needed, and what you write is public). When reporting a problem, please include what you did, the red error message as shown, and the output of **Copy diagnostics** from the status bar. Do not upload logs or DBC files that contain company or vehicle information.
