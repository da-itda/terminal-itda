# terminal-itda

Your computer's AI at work, live in your pocket.

terminal-itda is a remote control for the AI coding agents on your computer — Claude Code, Codex, Antigravity CLI, Gemini CLI, Hermes and any other you run in herdr, tmux, Ghostty or a plain terminal — from your iPhone or Android phone. Start a task at your desk, walk away, and pick it up on the phone: read the replies, answer its questions, send the next instruction. You get a notification when the work is done.

Unlike a single AI's own remote control (Claude Code Remote Control, Antigravity Remote Control), it brings every AI and every computer you use into one app, and new work can be started from the phone.

It has two parts: a phone app, and a small program you install on your computer. This repository has the computer program. The source code is not public.

**Phone app:** [Android (Google Play)](https://play.google.com/store/apps/details?id=com.newer.terminalitda) · [iPhone (App Store)](https://apps.apple.com/app/id6827886220)<br>
**Website:** https://newer.co.kr/terminalitda/<br>
**What's new:** [releases](https://github.com/da-itda/terminal-itda/releases) · [CHANGELOG](CHANGELOG.md)<br>
**Contact:** [customer@newer.co.kr](mailto:customer@newer.co.kr)

## What you can do from the phone

- See what each AI is working on, on every computer you connect
- Read the conversation and reply in a chat view, or open the real terminal
- Get a notification when a task finishes or needs your answer; it goes away once you've looked
- Notifications reach your watch too (Wear OS, Galaxy Watch, Apple Watch): no watch app needed
- Answer the AI's questions (run this command? which option?) with a tap: the choices show on the phone
- Send photos, screenshots or clipboard images for the AI to look at
- Tap a file the AI mentions (`docs/PLAN.md:12`) to read it from the computer
- See how much of your Claude, Codex and Antigravity plan is left, and when it resets
- Keep a laptop awake, even with the lid closed, and see its battery and heat (Pro)

Whatever AI you run on your computer shows in the app, found from what is installed and running there: as a chat where its conversation can be read (Claude Code, Codex, Antigravity CLI, Hermes), otherwise as its screen. A new AI is recognized from a list updated every day, with no update to install.

If you already use the Herdr TUI (0.9), Orca or cmux, their agents show up in the app too, so you keep working in the tools you use now, each shown as working, waiting for you, or done.

## Works with

- **Phones:** Android (Google Play), iPhone (App Store)
- **Watches:** notifications on Wear OS, Galaxy Watch and Apple Watch (no watch app needed)
- **Computers:** macOS 13 or later, Linux with systemd, Windows 10 (1809) or later; Intel/AMD and ARM
- **AI on your computer:** whatever AI you run there shows on your phone — found from what is installed and running, not from a fixed list. New AIs are recognized from a list updated every day, with no update to install
  - As a chat where its conversation can be read (Claude Code, Codex, Antigravity CLI, Hermes), otherwise as its screen
  - Started from the phone: any AI installed there, the ones you use most first
  - Plan usage left: Claude, Codex, Antigravity
- **Where it runs:** Herdr TUI (0.9), Orca, cmux, tmux, iTerm2, Ghostty, macOS Terminal, Windows consoles — type and press keys from the phone; any other terminal: take the work over to the phone
- **Local models:** Ollama, LM Studio
- **Remote access:** Tailscale (SSH from your phone, and between your computers)

## Get started

**1. Install the app on your phone.** [Android (Google Play)](https://play.google.com/store/apps/details?id=com.newer.terminalitda); [iPhone (App Store)](https://apps.apple.com/app/id6827886220).

**2. Install terminal-itda on your computer.** Open a terminal and paste one line.

macOS or Linux:

```sh
curl -fsSL https://github.com/da-itda/terminal-itda/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/da-itda/terminal-itda/releases/latest/download/install.ps1 | iex
```

The installer asks before it changes anything. It sets terminal-itda to start when you log in and, at the end, shows a QR code.

**3. Scan the QR code with the app.** Approve the phone on the computer, and the computer appears in the app.

To connect another phone later, run `terminal-itda pair`.

To update later, run `terminal-itda update` (or *Check for updates* in the menu). What changed in each version is in the [CHANGELOG](CHANGELOG.md).

On macOS and Windows, terminal-itda also has an icon in the menu bar (macOS) or the notification area (Windows). Its menu shows the connected phones, work in progress and the computer's IP addresses (click one to copy it). From the same menu you can turn keep awake on or off, connect a smartphone, check for updates and install them, and quit terminal-itda.

## Requirements

- macOS, Linux with systemd (Ubuntu, Debian, Fedora, …), or Windows 10 (1809) or later
- Claude Code or Codex, installed and signed in on the computer
- The computer needs to be on and awake while you use it from the phone

At home the phone connects to the computer over Wi-Fi. Elsewhere it goes through our relay server. Either way the connection is end-to-end encrypted between your phone and your computer, and the relay can't read it.

If Windows Firewall asks about terminal-itda, allow it so phones on the same Wi-Fi can connect directly.

## Commands

`itda` is a short alias for `terminal-itda`.

| Command | What it does |
|---|---|
| `terminal-itda status` | What is running and which phones are connected |
| `terminal-itda pair` | Connect a phone |
| `terminal-itda devices` | List connected phones (`devices remove <n>` to remove one) |
| `terminal-itda tools` | herdr, Orca and cmux: which ones the app uses (`tools off orca`) |
| `terminal-itda ssh` | Set up SSH from your phone through Tailscale (optional) |
| `terminal-itda awake setup` | macOS: let it stay awake with the lid closed (asks for your password once) |
| `terminal-itda todo app` | macOS, Windows: open the to-do app (your account's to-dos on the computer; downloaded the first time, linked with the phone's QR scan) |
| `terminal-itda update` | Update to the latest version |
| `terminal-itda service restart` | Restart the background service |
| `terminal-itda uninstall` | Stop the service and undo setup |

## Privacy

- Your conversations stay on your computer. The app reads them from the computer when you open them; they aren't uploaded anywhere.
- Your Claude and Codex logins never leave the computer. For plan usage, only the percentages and reset times go to your phone.
- Images you send are saved on the computer in `~/.itda/uploads` and deleted after 7 days.
- Notifications are encrypted on the computer and only your phone can read them.

## Pricing

terminal-itda is free with one computer. Pro connects more computers and keeps a laptop awake with the lid closed. Prices will be on the website.
The AI tools themselves (Claude, Codex) are billed by their own providers.

## Help

Questions, problems or ideas: [customer@newer.co.kr](mailto:customer@newer.co.kr)

When something doesn't work, `terminal-itda status` usually shows why. Include its output in your email.

---

© Newer. terminal-itda is not open source. See [LICENSE](LICENSE).
