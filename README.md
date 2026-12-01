# AutoRejoin

**Owner & developer — [clxwnlessss](https://github.com/clxwnlessss), [wwesse2](https://discord.com/users/818219999607914516).**
Contact: Discord **overdosedclxwn** · Community server: **https://discord.gg/bZFB8dwBdw**

Keeps your Roblox **Bee Swarm Simulator** accounts in game 24/7 and rejoins on its own when something goes wrong:
disconnects, kicks, errors, frozen windows, bloated memory or a crashed script. Accounts join strictly one at a time,
main first.

![AutoRejoin](docs/screenshot-en.png)

## Download

[Releases](../../releases/latest) → `AutoRejoin.zip` → extract → run `AutoRejoin.exe`. Windows 10/11.

If Windows shows *“Windows protected your PC”*, click **More info → Run anyway** (the app isn't code-signed; every update is signed with the author's key and checked before install).
After that it updates itself (Settings → Data → **Check for updates**, plus a silent check on every start).

## Features

- **Auto-rejoin** — watches every window and rejoins on disconnect, kick, error, freeze, memory bloat or a dead script.
- **Strict queue** — the next account launches only after the previous one is in game; the main always goes first.
- **Discord alerts** — a report every 15 minutes, plus instant *🔴 dropped / 🟢 back in game* messages and pings for
  problems that need you (expired cookie, Roblox warning, captcha, Potassium signed out).
- **🏆 Monthly AFK leaderboard** — create an account in the app (or browse as a guest); while your accounts are in
  game, the server counts your AFK hours. A new board every month.
- **Memory control** — restarts bloated windows, waits for free memory, caps helper RAM, page file setup.
- **Scheduled restart** — reboot the PC or rejoin everyone daily at a set time.
- **Stop closes all Roblox windows** until you press Start again.
- **Log cleanup** — old Roblox logs and journals are deleted every 24 hours.
- **English / Russian** interface (defaults to your Windows language).
- **Auto-updates** from the releases of this repository.

## What's new

**2.3** — English language: RU/EN switch in Settings → Language.

**2.2** — Monthly AFK leaderboard with accounts, guest mode and a server on Render.

**2.1** — Automatic cleanup of old logs every 24 hours.

**2.0** — Brand-new design (Midnight Violet theme), smooth animations, *Contact on Discord* button, much less text.

## Your data

Cookies, passwords and the webhook URL are stored encrypted (Windows DPAPI) in `%LOCALAPPDATA%\AutoRejoin`,
not in the program folder. Never send that folder to anyone.

## Source code

AutoRejoin is closed source. This repository hosts only the website and the signed releases.

## Disclaimer

Automation tools may break Roblox's Terms of Use — use AutoRejoin at your own risk.

---

© clxwnlesss · AutoRejoin
