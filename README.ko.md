<p align="center">
  <img src=".github/readme/icon.png" width="80" height="80" alt="터미널잇다 아이콘" />
</p>

<h1 align="center">터미널잇다 (terminal-itda)</h1>

<p align="center"><b>내 컴퓨터의 AI 작업을, 폰에서.</b></p>

<p align="center">
  <a href="#설치"><b>설치</b></a> ·
  <a href="https://play.google.com/store/apps/details?id=com.newer.terminalitda">Android</a> ·
  <a href="https://apps.apple.com/app/id6827886220">iPhone</a> ·
  <a href="https://newer.co.kr/terminalitda/ko/">웹사이트</a> ·
  <a href="#문제-해결">도움말</a> ·
  <a href="README.md">English</a>
</p>

<p align="center">
  <img src=".github/readme/demo-ko.webp" width="100%" alt="컴퓨터 터미널에서 Claude Code 작업이 끝나면 폰에 알림이 오고, 채팅을 열어 다음 지시를 보내면 같은 터미널에 들어갑니다" />
</p>

책상에서 Claude Code나 Codex에 일을 맡기세요. 끝나거나 질문이 생기면 폰이 알려 줍니다. 무엇을 했는지 읽고, 답하고, 다음 지시를 폰에서 보내면 컴퓨터의 그 터미널에 바로 들어갑니다.

터미널잇다는 폰 앱과, 컴퓨터에 설치하는 작은 프로그램으로 이루어져 있습니다. 이 저장소에는 컴퓨터 프로그램의 설치 파일과 릴리스가 있습니다.

## 왜 만들었나

AI 코딩 에이전트는 몇 분씩 일하다가 멈춰서 사람을 기다립니다. 자리를 비우면 일도 멈춥니다. 터미널잇다는 일이 끝난 것을 바로 알려 주고, 어디서든 답할 수 있게 해서 작업이 계속 이어지게 합니다.

- **새 AI가 아닙니다.** 토큰을 팔거나 AI를 바꾸지 않습니다. 내 요금제로 로그인해 이미 쓰고 있는 AI를 그대로 보여 줍니다.
- **대화는 내 컴퓨터에 남습니다.** 폰은 열 때 컴퓨터에서 읽어 오고, 연결은 종단 간 암호화됩니다.
- **쓰던 도구 그대로.** herdr, tmux, Ghostty, iTerm2, Orca, cmux, 일반 터미널.

## 할 수 있는 것

- **모든 AI, 모든 컴퓨터를 한 앱에서.** Claude Code, Codex, Antigravity CLI, OpenCode, Hermes 등 컴퓨터에서 돌리는 AI를 Mac·Windows·Linux에서.
- **끝나면 알림.** 답이 필요할 때도 알려 주고, 워치에도 옵니다. 확인하면 사라집니다.
- **탭으로 답하기.** "이 명령을 실행할까요?" "어떤 방법으로 할까요?" 선택지가 폰에 보입니다.
- **할 일 맡기기.** 할 일을 적어 AI에게 맡기면, 작업이 끝날 때 자동으로 체크됩니다.
- **덮개를 닫아도 작업.** 노트북을 덮어도 일이 계속됩니다(Pro).
- **요금제 사용량 한눈에.** Claude·Codex·Antigravity 사용량이 얼마나 남았는지, 언제 초기화되는지.

## 설치

**1. 앱 설치.** [Android (Google Play)](https://play.google.com/store/apps/details?id=com.newer.terminalitda) · [iPhone (App Store)](https://apps.apple.com/app/id6827886220)

**2. 컴퓨터에 설치.** 터미널을 열고 한 줄을 붙여 넣으세요.

macOS · Linux:

```sh
curl -fsSL https://github.com/da-itda/terminal-itda/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/da-itda/terminal-itda/releases/latest/download/install.ps1 | iex
```

설치 프로그램은 무엇을 바꾸기 전에 먼저 묻고, 로그인할 때 자동으로 켜지게 설정한 뒤, 마지막에 QR 코드를 보여 줍니다.

**3. 앱으로 QR 코드를 스캔**하고 컴퓨터에서 폰을 승인하면 끝입니다.

[릴리스](https://github.com/da-itda/terminal-itda/releases) 페이지의 파일을 직접 받을 필요는 없습니다. 위 명령이 컴퓨터에 맞는 파일을 골라 설치합니다.

<details>
<summary><b>필요한 것</b></summary>

- macOS 13 이상, systemd를 쓰는 Linux, Windows 10 (1809) 이상. Intel/AMD와 ARM 모두 지원
- 설치하고 로그인한 AI 코딩 에이전트 (Claude Code, Codex 등)
- 폰에서 쓰는 동안 켜져 있고 잠들지 않은 컴퓨터
</details>

## 요금

| | 무료 | Pro |
|---|---|---|
| 터미널잇다를 설치한 컴퓨터 | 1대 | 무제한 |
| SSH 서버 | 1대 | 무제한 |
| 알림, 채팅, 할 일, 사용량 | ✓ | ✓ |
| 덮개를 닫아도 깨어 있기 | | ✓ |

Pro 가격은 앱에서 확인할 수 있고, 14일 무료 체험이 있습니다. AI 사용료는 각 AI 회사에 따로 냅니다.

## 문제 해결

<details>
<summary><b>앱에 컴퓨터가 보이지 않아요</b></summary>

컴퓨터에서 `terminal-itda status`를 실행하면 서비스가 돌고 있는지, 어떤 폰이 연결돼 있는지 보입니다. 폰을 다시 연결하려면 `terminal-itda pair`를 실행하고 새 QR 코드를 스캔하세요.
</details>

<details>
<summary><b>알림이 오지 않아요</b></summary>

폰 설정에서 터미널잇다 알림을 허용하고, `terminal-itda status`에 그 폰이 보이는지 확인하세요. 알림은 작업이 끝나거나 질문이 생겼을 때 옵니다. 메시지마다 오지는 않습니다.
</details>

<details>
<summary><b>Windows 방화벽 창이 떠요</b></summary>

허용해 주세요. 같은 Wi-Fi의 폰이 바로 연결할 수 있게 됩니다. 밖에서는 어느 쪽이든 relay 서버를 거쳐 연결됩니다.
</details>

<details>
<summary><b>컴퓨터 메모리를 많이 써요</b></summary>

1.0.3 이전 버전은 AI가 며칠씩 일하면 메모리가 수 GB까지 늘어날 수 있었습니다. `terminal-itda update`로 업데이트하세요.
</details>

<details>
<summary><b>업데이트, 재시작, 삭제</b></summary>

`terminal-itda update` · `terminal-itda service restart` · `terminal-itda uninstall`. 모든 명령: `terminal-itda help`.
</details>

해결되지 않으면 `terminal-itda status` 결과를 붙여 [customer@newer.co.kr](mailto:customer@newer.co.kr)로 보내 주세요.

## 개인정보

대화와 AI 로그인 정보는 내 컴퓨터에 남습니다. 알림은 컴퓨터에서 암호화되어 내 폰만 읽을 수 있습니다. 보낸 이미지는 컴퓨터에 7일 동안 보관됩니다.

---

[새로운 점](CHANGELOG.md) · [릴리스](https://github.com/da-itda/terminal-itda/releases) · © Newer. 터미널잇다는 오픈소스가 아닙니다. [LICENSE](LICENSE) 참고.
