<p align="right"><a href="README.md">Русский</a> | <b>English</b></p>

<p align="center">
  <img src="img/logo.png" width="96" height="96" alt="MacProxy logo">
</p>

<h1 align="center">MacProxy</h1>

<p align="center"><b>Claude Code, Codex, Telegram and the apps you choose — through your own VPN/proxy.</b><br>
A macOS menu bar app: only the apps you pick go through the tunnel, the rest of your Mac stays direct.</p>

<p align="center">
  <a href="https://github.com/agwor/macproxy/releases/download/v11.0.37-786/MacProxy-11.0.37-786-macos-arm64.dmg"><b>Download MacProxy 11.0.37</b></a> (DMG, 26.9 MB) ·
  <a href="https://github.com/agwor/macproxy/releases">All releases</a> ·
  <a href="https://agwor.github.io/macproxy/">Website</a>
  <br>
  <sub>Apple Silicon only · macOS 14 or later · build 786, December 26, 2026 · the app's interface is in Russian for now</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/home-dark.png">
    <img src="img/home-light.png" width="300" alt="MacProxy panel: Connected, Amsterdam; Claude, ChatGPT and Terminal go through the tunnel">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/apps-dark.png">
    <img src="img/apps-light.png" width="300" alt="The Apps sheet: starred apps always go through the tunnel">
  </picture>
</p>

> [!NOTE]
> MacProxy is a VPN client for individual apps, not a VPN service: it does not sell servers. You need your own subscription or
> proxy from a VPN provider — a link like `https://…`, `vless://…` or `socks5://…`.

## Why MacProxy

- **Only the apps you choose.** Claude, ChatGPT, Codex, Cursor and other Electron and Chromium apps are started with a proxy setting for
  that app only. Starred (★) apps always go through the tunnel: open one from the Dock or Spotlight and MacProxy restarts it through the
  tunnel.
- **Terminal and Claude Code.** The `claude` and `codex` commands go through the tunnel on their own, `proxy_env` turns it on for the current
  tab. Claude Code also gets the proxy in `~/.claude/settings.json`. Shell files change only if you tick Claude Code, Codex CLI or Terminal.
- **Browsers in a separate profile.** Chrome, Arc, Brave, Edge, Firefox and other browsers open in a MacProxy profile: the whole browser or
  only the sites on your list.
- **Telegram:** MacProxy can fill in the proxy for you (the button opens the proxy settings in Telegram; you confirm there). For other apps with their own proxy settings it shows the address.
- **Your Mac's network settings stay as they are.** No system proxy, no changes to routes or DNS, no admin password. Safari and Apple apps
  go direct.
- **Subscriptions and servers.** Subscription links, `vless://`, `vmess://`, `trojan://`, `ss://`, your own SOCKS5 and HTTP(S) proxies,
  QR codes. “Fastest” picks a server for you; latency is shown for each.
- **Checks.** A step-by-step connection check, the exit country and a services check (Claude, the Anthropic API, ChatGPT, GitHub).
- **When the tunnel is off.** By default, MacProxy’s local proxy stops forwarding traffic.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/connect-dark.gif">
    <img src="img/connect-light.gif" width="300" alt="The button: Off → Connecting… → Connected">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/restart-dark.gif">
    <img src="img/restart-light.gif" width="300" alt="Claude was opened directly; Restart brings it back through the tunnel">
  </picture>
  <br>
  <sub>One button connects the tunnel · an app opened directly comes back through the tunnel with “Restart”</sub>
</p>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/how-en-dark.svg">
  <img src="img/how-en-light.svg" width="800" alt="Chosen apps go through MacProxy and a tunnel to your VPN/proxy; everything else goes direct">
</picture>

MacProxy runs the Xray core and a local proxy that listens only on `127.0.0.1`. The apps you pick reach it in the way that suits each of
them — launch flags, environment variables in Terminal, a separate browser profile or the app's own proxy setting — and their traffic goes
through the tunnel to your server. Other apps don't know about the tunnel.

## More screens

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/servers-dark.png">
    <img src="img/servers-light.png" width="710" alt="Window: Servers and subscriptions">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/settings-dark.png">
    <img src="img/settings-light.png" width="710" alt="Window: Settings → General with Autostart">
  </picture>
</p>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/place-dark.png">
    <img src="img/place-light.png" width="300" alt="Choosing a country: Fastest and the servers of every subscription">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/update-dark.png">
    <img src="img/update-light.png" width="300" alt="The MacProxy update sheet with release notes">
  </picture>
</p>

<sub>Screenshots use demo data. The interface is in Russian; an English version is not available yet.</sub>

## Install

**Requirements:** a Mac with Apple Silicon (M1 or later), macOS 14 or later. There is no build for Intel Macs.

1. Open the downloaded image and drag **MacProxy** into **Applications**, then eject the image.
2. Open MacProxy from Applications. The build is not notarized by Apple yet, so macOS will say it cannot verify the app — click
   **Done**.
3. Open **System Settings → Privacy & Security** and, at the bottom, click **Open Anyway** next to MacProxy; confirm with your password or
   Touch ID.

A fallback instead of steps 2–3 — one command in Terminal once MacProxy is in Applications:

```sh
xattr -dr com.apple.quarantine /Applications/MacProxy.app
```

There is no Dock icon: MacProxy lives in the menu bar.

### Verify the download

Compare the checksum of the downloaded image with this one (it is also in the `SHA256SUMS` file of every release):

```sh
shasum -a 256 ~/Downloads/MacProxy-11.0.37-786-macos-arm64.dmg
```

```
2415528c0010934a429bc2a65724b9d12629d1faac27a72f4e3b75d08733a598  MacProxy-11.0.37-786-macos-arm64.dmg
```

## Updates

MacProxy checks for updates itself and shows a new version on its main screen; the update sheet shows the release notes and installs it
with one button. Updates come through [Sparkle](https://sparkle-project.org): the update feed and every archive are signed (EdDSA), and
MacProxy installs only what is signed with the project's key. The Xray core can be updated separately in Settings → Updates.

## Uninstall

1. In MacProxy: **Settings → General → “Удалить MacProxy…”** (Uninstall). It turns off the tunnel, removes the MacProxy block from
   `~/.zshrc` (for bash — from `~/.bash_profile`, `~/.bash_login` or `~/.profile`) and its proxy keys from `~/.claude/settings.json`
   (nothing else in these files changes), the “… (proxy)” launchers in `~/Applications`, autostart and relaunch after a crash, and then
   moves the app to the Trash. Subscriptions and settings are erased only if you tick the checkbox.
2. If the app is already in the Trash:
   - in `~/.zshrc`, `~/.bash_profile`, `~/.bash_login`, `~/.profile` and `~/.bashrc` (whichever exist) delete the lines from
     `# >>> macproxy >>>` to `# <<< macproxy <<<`;
   - in `~/.claude/settings.json` — `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` under `env` (the proxy ones point to `127.0.0.1`); delete the copy
     `~/.claude/settings.json.bak-macproxy` (your file before MacProxy) if you don't need it;
   - delete the `~/.config/macproxy` folder and the “… (proxy).app” launchers in `~/Applications` (and from the Dock, if you put them there);
   - remove MacProxy in **System Settings → General → Login Items & Extensions**.
3. Data lives in `~/Library/Application Support/MacProxy`, `~/Library/Logs/MacProxy` and `~/Library/Caches/MacProxy` — you can delete them.
   App preferences: `defaults delete io.github.agwor.macproxy`.

## Privacy

**On your Mac.** Subscriptions, servers and settings are kept in `~/Library/Application Support/MacProxy` in files readable only by your
user account; logs are in `~/Library/Logs/MacProxy` (kept 14 days, at most 20 MiB, without server addresses, subscription links or
passwords).

**Where MacProxy connects on its own** — nowhere else; no analytics, no telemetry:

| What | Where |
| --- | --- |
| MacProxy updates | the update feed on GitHub Pages |
| Xray core versions | GitHub; a new core comes from there too |
| Subscriptions | your provider: the subscription address, the app name and a Mac fingerprint (a one-way hash) when the server list is refreshed |
| Connection check | an empty Google response (`generate_204`), through the tunnel |
| Exit country | ipinfo.io through the tunnel, Cloudflare as a fallback; can be turned off |
| Services check | Claude, the Anthropic API, ChatGPT and GitHub through the tunnel — only when you press the button |

Error reports are never sent automatically: a report is built when you press the button, shown in full, and goes wherever you send it.

## FAQ

<details>
<summary><b>Is MacProxy a VPN?</b></summary>

It is a VPN client for individual apps. MacProxy has no servers of its own: it connects to your VPN provider's server or to your proxy and
sends only the apps you chose through it.
</details>

<details>
<summary><b>Which servers does it support?</b></summary>

Subscriptions (`https://…`, a list of links as text or base64), `vless://`, `vmess://`, `trojan://` and `ss://` links, and your own SOCKS5,
HTTP and HTTPS proxies. Hysteria, TUIC, WireGuard and Clash or sing-box subscriptions are not supported.
</details>

<details>
<summary><b>Does it change my Mac's network settings?</b></summary>

No. MacProxy does not turn on a system proxy and does not change routes or DNS. Shell files and `~/.claude/settings.json` change only if
you tick Claude Code, Codex CLI or Terminal, and the uninstaller removes those changes.
</details>

<details>
<summary><b>How does MacProxy work with Antigravity?</b></summary>

You can launch the standalone macOS apps from the Apps section — Antigravity (called Antigravity App by Google) and Antigravity IDE.
The editor must be installed in `/Applications` or `~/Applications`. The VS Code extension is unsupported.

After updating or restarting MacProxy, save your work and relaunch the editor from Apps in MacProxy.
When launched this way, macOS blocks new direct network connections from the editor and its descendants, including direct DNS requests.
With HTTP CONNECT, the destination hostname is passed to the proxy. The Mac’s system DNS settings stay the same.

Launching directly from Finder or the Dock and launching other apps separately are outside these restrictions.
Sign-in, the built-in terminal, helpers, and extensions may lose some functionality.
The restrictions were verified locally with test processes. The actual editors have yet to be tested.

For the standalone `agy` CLI, wait for Connected and run
`/Applications/MacProxy.app/Contents/MacOS/macproxyctl antigravity run` with your usual `agy` arguments.
Install the CLI separately. For this launch, macOS restricts outbound connections from the process and its children
to the local MacProxy gateway and control socket. Tools that open their own connections may stop working.
If the system sandbox is unavailable, the command will not start. Launching `agy` normally applies no such restrictions.

Settings → Network → Check Antigravity requests («Проверять запросы Antigravity») is off by default. Turning it on adds a global
`PreInvocation` hook to `~/.gemini/config/hooks.json` for all projects and the CLI. Before each model call, the command asks Antigravity
to stop the call if the tunnel is off, the app was launched without the expected proxy settings, a direct connection is detected, or the
check cannot be completed. For standalone CLI use, the hook requires `macproxyctl antigravity run`. Antigravity may ignore errors or timeouts
in the hook itself. [Google’s hook documentation](https://antigravity.google/docs/hooks/)

Antigravity App 2.39+ also supports [`UserPromptSubmit`](https://antigravity.google/docs/build-plugins/) to check a message
before it enters the queue. With MacProxy in Applications, run
`agy plugin install /Applications/MacProxy.app/Contents/Resources/Antigravity`. Disable `macproxy-pre-submit` in Antigravity
before removing MacProxy. The MacProxy toggle controls only the global check.

MacProxy also checks the editor and its helpers in the background. If it detects a direct connection or a DNS request,
the enabled hook rejects further calls until the editor is restarted.
The check cannot guarantee anonymity. MacProxy does not read prompt text or Antigravity keys.
The model still receives any request sent to it. To opt out of usage data collection, turn off Account → Enable Telemetry
in [Antigravity settings](https://antigravity.google/docs/settings/).
</details>

<details>
<summary><b>Why can't Safari go through MacProxy?</b></summary>

Safari and other Apple apps go direct: MacProxy cannot tell which Apple app a connection belongs to. Use a browser in a MacProxy profile
instead.
</details>

<details>
<summary><b>Why does macOS warn me on first launch?</b></summary>

The build is signed ad hoc, without an Apple Developer ID, and is not notarized yet. Allow it once in Privacy & Security (see Install);
updates after that are checked by MacProxy's own signature.
</details>

<details>
<summary><b>Is there an English interface or an Intel build?</b></summary>

Not yet: the interface is in Russian, and builds are for Apple Silicon only.
</details>

<details>
<summary><b>Is the source code available?</b></summary>

No. This repository holds the ready builds, the update feed and this page.
</details>

## Components and licenses

MacProxy itself is closed-source; it bundles:

- [Xray-core](https://github.com/XTLS/Xray-core) — MPL 2.0, a separate `xray` binary inside the app;
- [Sparkle](https://sparkle-project.org) — MIT, updates;
- [Rive runtime](https://github.com/rive-app/rive-ios) — MIT, the main button animation;
- [circle-flags](https://github.com/HatScripts/circle-flags) — MIT, country flags.

The globe on the button, visible in the screenshots, is derived from “The Golden Glow Button” (Rive Community, #18655) by AmritAaryan, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Full license texts are in `MacProxy.app/Contents/Resources/THIRD-PARTY-NOTICES.txt`.
