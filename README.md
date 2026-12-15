# Bulwark for Windows

A content blocker you can't switch off in a weak moment.

Bulwark filters adult content across your whole PC, and it has no off switch. To turn it off you start a countdown (72 hours unless you choose otherwise) and wait it out. No password, no support line, no shortcut. By the time the countdown ends, the urge that started it has usually passed.

**[Download the latest release](https://github.com/lukasaurus/bulwark-releases/releases/latest)** · Windows 10 and 11, 64-bit · Works with Edge and Chrome · Free

## Why another blocker

Most blockers stop an accidental click. They give way at the moment that matters, when you want in and know how the software works: the extension can be removed, the password was one you chose, the app has a pause button. Bulwark is built around that moment. The only way out is time.

## How it works

1. **Locked.** Everything is filtered.
2. **Countdown.** Start it from the Bulwark app. It runs for the length chosen at install, keeps counting while the PC is off, and can't be shortened.
3. **Disable window.** When it finishes, press Disable for a short window (10 minutes by default) to change settings or uninstall.
4. **Locked again.** When the window closes, Bulwark locks itself.

Underneath:

- **DNS filter for the whole PC**: about 790,000 adult, torrent and proxy domains, with Cloudflare's family filter behind it. Apps are covered, not just the browser.
- **Firewall rules** (Windows Filtering Platform): other DNS servers, encrypted DNS, VPN ports and Tor are blocked.
- **Locked-down browser**: Edge and Chrome only get internet while the Bulwark extension runs in them. Keyword blocking on addresses and page titles, forced SafeSearch, no InPrivate/Incognito. Other browsers are closed on start.
- **App blocks**: VPN, proxy and torrent apps, Steam games flagged Adult Only, and anything you add.
- **Self-protection**: a protected service with watchdog tasks. While it's on, System Restore and the Shift+Restart recovery menu are off.

## What it blocks

Bulwark is strict on purpose. Built in, and not removable: adult sites; explicit keywords; image search; AI image generators and "undress" sites; X/Twitter, Telegram, Bluesky, Tumblr, DeviantArt, Pixiv and imageboards; Reddit and Discord images and video (text still works); file hosts that tolerate adult content; torrents; VPNs and proxies; Adult Only Steam games and Wallpaper Engine.

Not blocked: YouTube, Google Drive, OneDrive, Dropbox, Steam itself, and ordinary sites.

## Install

1. Download `Bulwark-Windows-<version>.zip` from [Releases](https://github.com/lukasaurus/bulwark-releases/releases) and extract it.
2. Double-click `bulwark-setup.exe` and allow it to run as administrator. If SmartScreen warns, choose **More info → Run anyway** (the app isn't code-signed yet).
3. Choose a countdown length and type `INSTALL`. Bulwark installs switched **off**.
4. Go to `edge://extensions` (Edge) or `chrome://extensions` (Chrome), switch on **Developer mode**, click **Load unpacked** and choose `C:\Program Files\Bulwark\extension`. Do this in each browser you use.
5. Open Bulwark from the system tray and press **Turn on Bulwark**.

Using Chrome? Install it **before** Bulwark: Bulwark sets up the browsers it finds at install time, and closes any browser added later.

To uninstall: start the countdown, wait for it, press Disable, then Uninstall during the window.

## Privacy

No account, no subscription, no telemetry. Bulwark only goes online to update its block lists, check the time, and look up Steam age ratings. It doesn't record or report your activity.

## Honest limits

You keep your administrator account, and nothing on a PC you own is impossible to get around. Bulwark is designed to make getting around it slow and deliberate, so an impulse runs out first. Use it on your own computer; it isn't monitoring software.

## Credits

Block lists include [StevenBlack/hosts](https://github.com/StevenBlack/hosts) (MIT) and [The Block List Project](https://blocklistproject.github.io/Lists/) (Unlicense). DNS filtering backed by Cloudflare for Families.

Provided as is, without warranty.
