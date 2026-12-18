<p align="center">
  <img src=".github/readme/icon.png" width="80" height="80" alt="terminal-itda icon" />
</p>

<h1 align="center">terminal-itda</h1>

<p align="center"><b>Your computer's AI at work, live in your pocket.</b></p>

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="https://play.google.com/store/apps/details?id=com.newer.terminalitda">Android</a> ·
  <a href="https://apps.apple.com/app/id6827886220">iPhone</a> ·
  <a href="https://newer.co.kr/terminalitda/">Website</a> ·
  <a href="#troubleshooting">Help</a> ·
  <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <img src=".github/readme/demo-en.webp" width="100%" alt="A Claude Code task finishes in the terminal on the computer; the phone gets a notification, opens the chat, and sends the next instruction, which appears in the terminal" />
</p>

Start a task with Claude Code or Codex at your desk. When it finishes, or asks you something, your phone tells you. Read what it did, answer, and send the next step from the phone; it goes straight into the same terminal on your computer.

terminal-itda has two parts: the phone app, and a small program on your computer (this repository has its installer and releases).

## Why

AI coding agents work for minutes at a time and then stop to wait for you. Step away from the desk and the work stops too. terminal-itda keeps it going: you see when it's done, and you can answer from wherever you are.

- **Not another AI.** It doesn't sell tokens or change your AI. It shows the agents you already run, signed in with your own plans.
- **Your conversations stay on your computer.** The phone reads them from the computer when you open them, end-to-end encrypted.
- **Keep the tools you use.** herdr, tmux, Ghostty, iTerm2, Orca, cmux, or a plain terminal.

## What you get

- **Every AI, every computer, one app.** Claude Code, Codex, Antigravity CLI, OpenCode, Hermes and any other AI you run, on Mac, Windows and Linux.
- **A notification when it's done.** Or when it needs your answer, on your watch too. It goes away once you've looked.
- **Answer with a tap.** "Run this command?" "Which option?" The choices show on the phone.
- **Hand off to-dos.** Write a to-do and give it to the AI; it's checked off when the work is done.
- **Keep the laptop working.** Close the lid and the work goes on (Pro).
- **Plan usage at a glance.** How much of your Claude, Codex and Antigravity plan is left, and when it resets.

## Install

**1. Get the app.** [Android (Google Play)](https://play.google.com/store/apps/details?id=com.newer.terminalitda) · [iPhone (App Store)](https://apps.apple.com/app/id6827886220)

**2. Install on your computer.** Open a terminal and paste one line:

macOS · Linux:

```sh
curl -fsSL https://github.com/da-itda/terminal-itda/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/da-itda/terminal-itda/releases/latest/download/install.ps1 | iex
```

The installer asks before it changes anything, starts terminal-itda when you log in, and shows a QR code at the end.

**3. Scan the QR code with the app** and approve the phone on the computer. Done.

You don't need to download the files on the [releases](https://github.com/da-itda/terminal-itda/releases) page yourself: the command picks the right one.

<details>
<summary><b>Requirements</b></summary>

- macOS 13 or later, Linux with systemd, or Windows 10 (1809) or later; Intel/AMD or ARM
- An AI coding agent installed and signed in (Claude Code, Codex, …)
- The computer on and awake while you use it from the phone
</details>

## Pricing

| | Free | Pro |
|---|---|---|
| Computers with terminal-itda | 1 | Unlimited |
| SSH servers | 1 | Unlimited |
| Notifications, chat, to-dos, plan usage | ✓ | ✓ |
| Keep a laptop awake with the lid closed | | ✓ |

Pro's price is shown in the app, with a 14-day free trial. The AIs themselves are billed by their own providers.

## Troubleshooting

<details>
<summary><b>The computer doesn't show up in the app</b></summary>

Run `terminal-itda status` on the computer: it shows whether the service runs and which phones are connected. To connect the phone again, run `terminal-itda pair` and scan the new QR code.
</details>

<details>
<summary><b>No notifications</b></summary>

Allow notifications for terminal-itda in the phone's settings, then check `terminal-itda status` shows the phone. Notifications come when a task finishes or asks you something, not for every message.
</details>

<details>
<summary><b>Windows asks about the firewall</b></summary>

Allow it, so a phone on the same Wi-Fi can connect directly. Away from home it goes through our relay either way.
</details>

<details>
<summary><b>The computer uses a lot of memory</b></summary>

Versions before 1.0.3 could grow to several GB while AIs worked for days. Run `terminal-itda update`.
</details>

<details>
<summary><b>Update, restart or uninstall</b></summary>

`terminal-itda update` · `terminal-itda service restart` · `terminal-itda uninstall`. All commands: `terminal-itda help`.
</details>

Still stuck? Email [customer@newer.co.kr](mailto:customer@newer.co.kr) with the output of `terminal-itda status`.

## Privacy

Conversations and AI logins stay on your computer. Notifications are encrypted on the computer so only your phone can read them. Images you send are kept on the computer for 7 days.

---

[What's new](CHANGELOG.md) · [Releases](https://github.com/da-itda/terminal-itda/releases) · © Newer. terminal-itda is not open source; see [LICENSE](LICENSE).
