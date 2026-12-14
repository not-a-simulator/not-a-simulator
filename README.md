<p align="center"><img src="assets/icon.png" width="128" height="128" alt="Not A Simulator icon"></p>

<h1 align="center">Not A Simulator</h1>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License Apache-2.0"></a> <a href="https://github.com/not-a-simulator/not-a-simulator/labels/good%20first%20issue"><img src="https://img.shields.io/github/issues/not-a-simulator/not-a-simulator/good%20first%20issue" alt="good first issues"></a></p>


<p align="center"><b>Mirror and control your real iPhone from your Mac, in its own window.</b><br>
Free · Works in the EU, where Apple's iPhone Mirroring is unavailable · No Xcode, no Developer Mode, nothing installed on the iPhone</p>

<p align="center"><a href="https://not-a-simulator.neodigit.fr/en/"><b>Download for Mac</b></a> · <a href="https://not-a-simulator.neodigit.fr/">Version française</a></p>

![Not A Simulator: an iPhone screen shown and controlled in a Mac window](assets/og.png)

## What it does

Plug your iPhone into your Mac with USB: its screen shows up live in a window (up to 60 fps), and you control it with your mouse and keyboard. Your other displays stay free.

- **Click** to tap, **hold** for a long press, **drag** to swipe, **scroll** with the wheel or trackpad.
- **Type** with the Mac keyboard, accents and shortcuts included.
- **Shortcuts**: <kbd>⇧</kbd><kbd>⌘</kbd><kbd>H</kbd> Home, <kbd>⌘</kbd><kbd>L</kbd> Lock, <kbd>⌘</kbd><kbd>S</kbd> full-resolution PNG screenshot.
- **Video calls**: share the window in Teams, Zoom or Google Meet and drive the iPhone while you talk.
- **iPhone sound** on the Mac, as an option.
- **Coming soon**: a local MCP server so AI assistants (Claude Code, Cursor, Codex) can see and control the iPhone to test apps.

## How it works

| | |
|---|---|
| Video | USB cable, captured locally by macOS (CoreMediaIO) |
| Control | Bluetooth LE: the Mac presents itself to the iPhone as a keyboard and mouse (AssistiveTouch pointer), which iOS supports natively |
| On the iPhone | Nothing: no app, no profile, no Developer Mode, no Apple developer account |
| Privacy | 100% local, no account, no telemetry |

## Compared with other ways (EU, December 2026)

| | Not A Simulator | iPhone Mirroring (Apple) | AirPlay mirroring | QuickTime Player |
|---|---|---|---|---|
| Available in the EU | Yes | No | Yes | Yes |
| Mouse and keyboard control | Yes | Yes | No | No |
| In a window, other displays free | Yes | Yes | No, full screen | Yes |
| iPhone still usable in hand | Yes | No, locked | Yes | Yes |
| Connection | USB + Bluetooth | Wireless | Wi-Fi | USB |
| Price | Free | Included in macOS | Included in macOS | Included in macOS |

Developer tools such as Xcode 27 Device Hub or WebDriverAgent-based projects can also control an iPhone, but they need Xcode and development pairing. Not A Simulator needs neither.

## Requirements

- Mac on macOS 14 Sonoma or later, Apple Silicon or Intel (universal binary), with Bluetooth
- iPhone on iOS 16 or later recommended (tested on iOS 26)
- A USB cable

## Install

1. [Download the latest version](https://not-a-simulator.neodigit.fr/en/#telecharger) and check its SHA-256 shown on the page.
2. Open the zip and drag **Not A Simulator** to Applications. On first launch, right-click the app and choose **Open**.
3. Plug in the iPhone, unlock it and tap **Trust**. The screen appears.
4. Click **Pair** and follow the assistant (Bluetooth and AssistiveTouch, once).

## Current limits

No multi-finger gestures (pinch), no wireless video yet, no built-in video recording, no file drag and drop. Mac only. iPad not guaranteed.

## Guides

- [iPhone Mirroring in the EU: why it is blocked and what to use instead](https://not-a-simulator.neodigit.fr/en/iphone-mirroring-eu/)
- [Show your iPhone on a video call from your Mac](https://not-a-simulator.neodigit.fr/en/iphone-on-video-calls/)
- [Recopie de l'iPhone en France : pourquoi elle est bloquée et que faire](https://not-a-simulator.neodigit.fr/recopie-iphone-france/)

## En français

**Not A Simulator** est une app Mac gratuite qui affiche votre iPhone en direct dans une fenêtre et le pilote à la souris et au clavier. C'est l'alternative à la Recopie de l'iPhone, indisponible en France et dans l'UE. Rien à installer sur l'iPhone, ni Xcode ni Mode développeur. [Télécharger](https://not-a-simulator.neodigit.fr/#telecharger).

## Contributing

Not A Simulator is open source (Apache-2.0) and made by a small team. You can help:
- **Code**: start with a [good first issue](https://github.com/not-a-simulator/not-a-simulator/labels/good%20first%20issue), then read [CONTRIBUTING.md](CONTRIBUTING.md).
- **Test**: tell us whether your iPhone model works ([report a bug](https://github.com/not-a-simulator/not-a-simulator/issues/new/choose)).
- **Translate** the app into your language.

**Contribuer** : le projet est open source (Apache-2.0). Commencez par une [good first issue](https://github.com/not-a-simulator/not-a-simulator/labels/good%20first%20issue), signalez si votre modèle d'iPhone fonctionne, ou aidez à traduire l'app. Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## Feedback and support

Questions, bugs and ideas: open an [issue](../../issues). Security reports: see [SECURITY.md](SECURITY.md).

## About

Designed and developed by [Neodigit](https://neodigit.fr) (Jimmy Lefevre, Dijon, France). The source code is developed on Neodigit's own GitLab; this repository hosts the public page, issues and release notes.

Not A Simulator is an independent project by Neodigit, not affiliated with, endorsed or sponsored by Apple Inc. iPhone, Mac, macOS and AssistiveTouch are trademarks of Apple Inc. Bluetooth® is a registered trademark of Bluetooth SIG, Inc.

License: [Apache-2.0](LICENSE). Name and logo: [TRADEMARKS.md](TRADEMARKS.md).
