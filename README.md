<p align="center">
  <img src="assets/logo/polyptyque-512.png" alt="Polyptyque logo" width="112">
</p>

<h1 align="center">Polyptyque</h1>

<p align="center">
  <strong>Record several windows at once, each in its own file, with its own sound.</strong><br>
  Built for multi-angle editing and archiving, over sessions that can run for twelve hours.
</p>

<p align="center">
  <a href="https://polyptyque.vena.city/en/"><strong>polyptyque.vena.city</strong></a><br>
  <strong>English</strong> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/captures/en/recording.png" alt="Polyptyque during a recording: three sources, each with its preview, sound level and file size" width="860">
</p>

<!-- Permanent links to the latest stable release. Each stable publication must attach all three files below, including the plugin. -->

## Download

**Windows 10 and 11** (64-bit):

- **[Download the installer](https://github.com/venaciteam/polyptyque/releases/latest/download/Polyptyque-Setup.exe)**: the standard version, installed like any other program. If in doubt, choose this one.
- **[Download the portable version](https://github.com/venaciteam/polyptyque/releases/latest/download/Polyptyque-portable.zip)**: no installation, unzip it to any folder, even on a USB stick.
- **[Download the Stream Deck plugin](https://github.com/venaciteam/polyptyque/releases/latest/download/city.vena.polyptyque.streamDeckPlugin)**: in beta, in English and French. Double-click the file to install it in Stream Deck 7.1 or later. From Polyptyque 1.1.0 on, Polyptyque offers to update the installed plugin itself; [connection guide](streamdeck/README.en.md#install-and-connect).

macOS and Linux: not available yet.

Polyptyque isn’t signed: the Windows warning on first launch, the requirements and the steps are in [Installation](#installation). All versions: [releases](../../releases).

| Browser source | App source | Before recording |
| --- | --- | --- |
| ![Adding a browser source: browser, name and address on first launch](docs/captures/en/browser-source.png) | ![Adding an app source: picking one of the open windows](docs/captures/en/app-source.png) | ![Three sources ready to record, each with its preview and sound level](docs/captures/en/previews.png) |

## Contents

- [Why Polyptyque](#why-polyptyque)
- [What Polyptyque does](#what-polyptyque-does)
- [Lightweight by design](#lightweight-by-design)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Control Polyptyque with an AI assistant](#control-polyptyque-with-an-ai-assistant)
- [Stream Deck](#stream-deck)
- [For editing](#for-editing)
- [Known limitations](#known-limitations)
- [Updates](#updates)
- [Uninstalling](#uninstalling)
- [Privacy](#privacy)
- [Reporting a problem](#reporting-a-problem)
- [For developers](#for-developers)
- [License](#license)

## Why Polyptyque

Typical recording software composites several sources into a single picture and saves it as **one file** with **one audio mix**. Editing each source separately afterwards takes fragile plugins, and the sound stays mixed: two browser windows play through the same program, so they land on the same track.

Polyptyque works the other way around: **each window is recorded on its own**, in its own file, with **only its own sound**. Three windows make three files, on the same clock, ready to stack in a video editor.

## What Polyptyque does

**Each window’s sound, and nothing else**
- Every browser source has its own profile: sound from one Firefox tab doesn’t mix with another Firefox, or with Chrome or Discord.
- An app’s sound (Discord, a game, Tor Browser…) is captured at the source, without the rest of the system.
- Optional mic, in a separate file, which can be tested in Settings before recording.

**Files ready for editing**
- One file per source, all on a shared clock: picture and sound stay aligned from one file to the next.
- Constant frame rate, as video editors expect, even when a window doesn’t change.
- Lossless conversion to MP4, for Premiere Pro and other editors that struggle with MKV.

**Built for long sessions**
- Tested over 14 h 15 min of continuous recording with three sources: no dropouts, files aligned to within a few milliseconds, stable memory use.
- Files are written as they go: a crash only loses about one second, and a file cut off abruptly (power outage) stays playable.
- Disk space is monitored, with a clean stop if it runs out.
- Automatic sleep is blocked. Sleep that’s requested (closing the lid, power button) can’t be: the recording is then stopped cleanly, and Polyptyque offers to resume it on wake.
- If Windows shuts down or signs out during a recording, it says so and lets you cancel; otherwise the files are finalized before closing.

**Scheduled recordings**
- Start and end at set times, once or on specific days of the week: each scheduled recording starts a scene, including overnight (time slots that cross midnight) and across daylight saving time changes.
- While a scheduled recording is active, the computer and screen don’t go to sleep on their own. Closing the window offers to keep running in the background, with Polyptyque’s icon next to the clock, and Polyptyque can start with Windows straight into the background, so scheduled recordings survive a restart.
- Missed start (Polyptyque closed or computer asleep at the set time): when it’s back during the time slot, Polyptyque asks whether to start recording, and starts on its own after two minutes without an answer.
- A scheduled recording only stops what it started: a recording started by hand during a time slot is only stopped at the end time if you agree. Stopping a scheduled recording by hand asks for confirmation.

**Recovers from incidents**
- After a crash or power outage, Polyptyque checks the files at the next launch, offers to repair those that were cut off (losslessly) and to resume recording.
- If the encoder stops or freezes, Polyptyque restarts it on its own, in a new file, without interrupting the other sources.
- A window that’s closed or crashes turns black, then is reattached automatically as soon as it’s back. A browser closed by mistake reopens on its own; a minimized window comes back in one click, even if its screen was unplugged.
- External drive unplugged mid-recording: the rest is saved to `Videos\Polyptyque`.
- Settings are protected: previous version and daily backup, restored automatically if the file is damaged.

**It finds your windows**
- Browsers are recognized by their profile, not by their title, which changes with every tab.
- At launch, Polyptyque opens the current scene’s windows (can be turned off in Settings). The “Open windows” button opens them on demand, and each card’s button opens just one.
- When you quit Polyptyque, the source browsers close with it and get their tabs back at the next launch (can be turned off in Settings). Apps stay open.
- When a recording starts, Polyptyque reopens any missing windows: each browser comes back to its tabs, still signed in.

**Simple to use**
- Scenes (groups of sources), live previews of each source, global keyboard shortcuts.
- The same source in several scenes: copy and paste it (right-click, or <kbd>Ctrl</kbd> + <kbd>C</kbd> / <kbd>Ctrl</kbd> + <kbd>V</kbd>), or duplicate a whole scene. It’s the same window and, for a browser, the same sign-ins: nothing to set up again.
- Reorder sources by drag and drop, in the list or right in the preview grid (or with the arrows).
- Each source’s sound level is always shown, even when not recording: a silent source stands out before you start.
- One button to record everything, or one button per source to record a single source.
- Encoding on the graphics card (NVIDIA, AMD, Intel) when available, or on the CPU. If the card refuses one more encode (a GeForce limit, other software included), that source alone switches to the CPU.
- Controllable by an AI assistant, a script or a Stream Deck, if you allow it: see [Control Polyptyque with an AI assistant](#control-polyptyque-with-an-ai-assistant).
- In English and French: Polyptyque follows the Windows display language (French if Windows is in French, English otherwise), and its clock follows the Windows regional format (12-hour or 24-hour). Both can be changed in Settings.

## Lightweight by design

Polyptyque has to run for hours alongside a game, a video call or several browsers, without slowing them down.

- **Native program**, written in [Rust](https://www.rust-lang.org): no embedded browser or web engine for the interface. The interface ([Slint](https://slint.dev)) is drawn directly.
- **The graphics card does the heavy lifting**:
  - window capture;
  - scaling and color conversion;
  - video encoding (NVENC, AMF, Quick Sync).
- **Nothing is recomputed for no reason**: a frame is only processed if the window has changed, and a repeated frame costs no memory copy.
- **Measured previews**: about ten frames per second, at a resolution matched to their size on screen, and a shortcut to turn them off.
- **One encoder per source**: each works independently, and a failure stays confined to its source.

## Installation

**Requirements**
- Windows 10 (version 2004 or later) or Windows 11, 64-bit.
- NVIDIA graphics card: driver 570 or later. AMD and Intel cards, or CPU encoding, work too.

**Install**
1. Download [`Polyptyque-Setup.exe`](https://github.com/venaciteam/polyptyque/releases/latest/download/Polyptyque-Setup.exe).
2. Run it: no questions, no administrator rights. Polyptyque opens when it’s done, with a shortcut on the desktop and in the Start menu.

> [!TIP]
> For long sessions, set the “active hours” of Windows Update (in its advanced options) to the time range when you record: Windows won’t restart on its own during those hours, unless an organization enforces an update. With scheduled recordings, also turn on “Start Polyptyque when Windows starts”.

> [!NOTE]
> Polyptyque isn’t digitally signed yet. Windows may show “Windows protected your PC”: click “More info”, then “Run anyway”.

**Portable version**

`Polyptyque-portable.zip` runs without installation: unzip it anywhere (drive, USB stick), then run `Polyptyque.exe` at the root of the folder.
- Scenes, settings, browser sign-ins and logs are stored in the `données` subfolder (French for “data”). Nothing is written anywhere else on the PC: moving the folder, or copying it to another PC, takes everything with it.
- Recordings go to the folder chosen in Settings, or to `Videos\Polyptyque` if that folder doesn’t exist on this PC.

**Language and clock**

Polyptyque is in English and French, in a single version. It uses French if Windows is in French, and English for any other language; times follow the Windows regional format (12-hour or 24-hour). Settings > “Language” and “Clock” change them right away, without restarting.

## Getting started

1. **Add a browser source**: pick the browser, a name, and optionally an address. Polyptyque opens it with a profile of its own: sign in and set up your tabs. Everything is kept for next time.
2. **Add an app source**: pick an open window (Discord, a game, Tor Browser…).
3. **Reuse a source in another scene**: right-click the source > “Copy”, pick the other scene, then “Paste”. It’s the same source in both scenes, with the same sign-ins; removing it from one scene doesn’t remove it from the other. The “Duplicate scene” button does the same for all of a scene’s sources.
4. **Open windows**: at launch, Polyptyque opens the current scene’s windows by itself (browsers, and apps set to relaunch). The “Open windows” button in the sources panel does it on demand, and each card’s button opens a single source. Opening at launch can be turned off in Settings, as can closing browsers when you quit Polyptyque.
5. **Start recording**: Polyptyque finds or reopens any missing windows, then shows the status of each source.
6. **Stop all**: files are finalized cleanly. The round button on each preview starts or stops a single source.
7. **Schedule**: the “Schedule” button at the top opens scheduled recordings. For each one: the scene, the start and end times, once or on specific days. The button then shows the next time slot. Polyptyque has to stay open; the “Start Polyptyque when Windows starts” option is there too.
8. **Files**: by default in `Videos\Polyptyque` (the folder can be changed in Settings), one MKV file per source, named `date_time_scene_source.mkv` by default (`2026-10-20_14-32_Podcast_Discord.mkv`). The “Files” button opens this folder.

**Keyboard shortcuts**, active even when Polyptyque is in the background, and customizable in Settings:

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F9</kbd> | Start or stop recording |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F10</kbd> | Show or minimize Polyptyque |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F11</kbd> | Turn previews on or off |

In the Polyptyque window, <kbd>Ctrl</kbd> + <kbd>C</kbd> copies the selected source and <kbd>Ctrl</kbd> + <kbd>V</kbd> pastes it into the current scene.

## Control Polyptyque with an AI assistant

An AI assistant (Claude, or any assistant that supports MCP), a script or a Stream Deck can do everything the window does: add sources, pick the right settings for your computer, start, schedule and stop recordings. For example: “Set up Polyptyque to record my Firefox and Discord windows, then record tonight from 9 to 11 PM.”

**1. Allow it**: in Polyptyque, Settings › “Allow control by other programs” (off by default), then “Connect an AI assistant…”.

**2. Choose your assistant**: Claude Code, Claude Desktop, Codex, OpenClaw or Hermes Agent. Select **Connect**: Polyptyque prepares the local configuration, without commands to type or files to edit by hand. Follow the numbered steps for your assistant: close or reload it, find its tools menu, then send a first request. “Configuration saved” means Polyptyque has finished its setup; you don’t need to select Repair to complete it.

**3. Check the connection**: **Copy request** copies “List my scenes in Polyptyque.” Send it in your assistant: the status changes from **Configuration saved** to **Connected** when it uses a Polyptyque tool.

**Repair** updates an existing connection, including after moving the portable version. **Disconnect** removes only Polyptyque’s entry; restart the assistant to close any remaining sessions. A backup of the original file is kept beside its configuration. Other servers and settings stay in place; JSON5 and YAML comments aren’t kept in the modified file. Polyptyque won’t overwrite a different server with the same name.

Automatic setup supports **native Windows installations on this PC**. Use “Choose configuration…” if a custom configuration isn’t detected. WSL, Docker and remote servers require a separate setup. Polyptyque doesn’t manage AI accounts, API keys or subscriptions: conversations stay in your usual assistant.

For other assistants and scripts, `polyptyque-cli.exe`, next to `polyptyque.exe`, remains available in JSON (`polyptyque-cli help`). Manual MCP configuration: [docs/control.md](docs/control.md#mcp-server).

**What stays in your hands**
- Only programs running on this computer, under your Windows account, can control Polyptyque: never a web page, never another computer.
- Turning the mic on needs your approval, in Polyptyque’s own window.
- A recording always shows: in the background, a red dot on the icon next to the clock and a Windows notification when it starts; the start message names the program that asked for it. A “Remote control” pill at the top shows which program is connected.
- Anything the window would ask you to confirm (deleting a scene, stopping a scheduled recording, quitting…), the assistant has to ask you first.
- Window titles can be private: the assistant only sees them when two windows of the same program need telling apart. An online assistant sends what it reads (scene and source names, for example) to its provider.

Full reference for developers and assistants: [docs/control.md](docs/control.md); skill for assistants: [skills/polyptyque](skills/polyptyque/SKILL.md).

## Stream Deck

A beta Windows plugin provides seven actions with live feedback: recording all sources or one source, scenes, windows, previews, scheduled recordings and disk space. It uses the same local command channel as AI control and requires Polyptyque 1.0.0-beta.9 or later and Stream Deck 7.1 or later. Installation, settings and package build: [streamdeck/README.en.md](streamdeck/README.en.md). Marketplace publication will be decided after testing.

The global shortcuts above also work with Stream Deck’s **Hotkey** action, without state feedback.

## For editing

- **MKV or MP4**: while recording, Polyptyque writes MKV, a format that stays readable even after a power cut. “Convert to MP4…” creates an MP4 copy alongside, losslessly, and conversion can run automatically when a recording ends. The MKV is kept: plan for twice the disk space.
- **Mic**: its `…_Mic.mka` file becomes `…_Mic.m4a` after conversion.
- **Parts**: if the encoder was restarted, the rest of a source is in `…_part2.mkv`, to place right after the first part.
- **File cut off abruptly** (power outage): it plays, but without a duration or index. The repair offered at the next launch rebuilds them without re-encoding; converting to MP4 does too.
- **Source added mid-recording**: its file starts at the time shown in its name.

## Known limitations

- Sound is isolated **per program**, not per tab: all tabs in the same browser profile share one track. One browser source per piece of content to isolate gets around this.
- Windows stops drawing a window minimized to the taskbar: its picture freezes, and its card shows “Minimized”. The card’s “Restore window” button brings it back, even during a recording. A window hidden behind others records normally.
- Protected content (Netflix, Disney+…) often shows up black.
- Some games in exclusive fullscreen give a black picture: use “borderless windowed” mode instead.
- Scheduled recordings only start if Polyptyque is open and the computer is on: Windows doesn’t launch Polyptyque at the set time yet, or wake the computer from sleep.
- If a source’s browser has several windows, only the source’s window comes back at the next launch when Polyptyque closes them: Firefox and Chrome only reopen the last window closed. The others stay under “Recently closed windows” in the browser’s history.
- Control by other programs needs Polyptyque to be running (`polyptyque-cli app launch` starts it in the background). The interrupted-recording summary and problem reports stay in the window.

The full list, technical choices and roadmap are in the [specification](docs/cahier-des-charges.md) (in French).

## Updates

Polyptyque checks for a new version at startup, then every six hours, and offers it in one click, never during a recording. In Settings, “Updates” lets you choose:
- **Stable versions**;
- **Stable and beta versions**: new features sooner, with more risk;
- **Don’t check**.

A beta copy gets the following betas by default, then the stable version. Switching back to stable versions doesn’t reinstall an older version: the beta stays until the next stable version.

## Uninstalling

If an AI assistant is connected, disconnect it in Polyptyque first. Then: Windows Settings › Apps › Polyptyque › Uninstall. Scenes, settings, browser sign-ins and logs are kept, in `%APPDATA%\Polyptyque` and `%LOCALAPPDATA%\Polyptyque`: these folders can be deleted by hand. Recordings aren’t touched.

Portable version: first turn off “Start Polyptyque when Windows starts” if it’s on, then delete the folder. Scenes, settings and sign-ins go with it.

## Privacy

Polyptyque collects nothing and sends nothing. Recordings, settings, browser sign-ins and logs stay on your computer. It only goes online to check GitHub for updates and download them, which can be turned off in Settings. The browsers it opens connect to the sites you choose, as usual.

“Report a problem…” opens a GitHub page in your browser, with the version, Windows and graphics card already in its address. At launch, Polyptyque deletes its logs older than 30 days.

Control by another program is off by default and limited to programs on this computer; an online AI assistant sends what it reads to its provider (see [Control Polyptyque with an AI assistant](#control-polyptyque-with-an-ai-assistant)).

## Reporting a problem

Settings > “Report a problem…” (also offered after an interrupted recording) prepares a report file: version, Windows, graphics card, a summary of the settings without any paths, and the recent logs. Your user folder and Windows account name are masked. Polyptyque then shows the file in File Explorer and opens a pre-filled GitHub issue page: describe the problem there and attach the file, after reading it if you like. Polyptyque never sends anything by itself. Issues are public, and a GitHub account is required.

The report and logs are written in French, so that diagnostics stay searchable in a single language.

Without a GitHub account, or for a private message: contact@vena.city.

## For developers

**Layout**

| Folder | Role |
|---|---|
| `crates/polyptyque-core` | Scenes, sources, settings and their backups, naming, sync calculations, FFmpeg commands, portable version, current session log, scheduled recordings (time slots and decisions), reading the translation catalog, command channel protocol and command catalog; the `Platform` contract each system has to fulfill |
| `crates/polyptyque-windows` | Windows implementation: picture capture (Windows.Graphics.Capture) and sound capture (WASAPI), windows, browsers, pipes (including the command channel’s), single instance, sleep and session end, start with Windows, regional clock format |
| `crates/polyptyque-engine` | Recording sessions: shared clock, capture, monitored and restarted FFmpeg encoders, fallback folder, MP4 conversion and repair of files cut off abruptly |
| `crates/polyptyque-app` | Graphical interface: look in `ui/` (theme in `ui/theme.slint`), logic in `src/` (including the post-incident summary), updates, translations in `lang/` |
| `crates/polyptyque-cli` | Command line (`polyptyque-cli.exe`) and MCP server: control by other programs, through the command channel |
| `assets/logo` | Logo and icons, generated by `generer.py` |
| `docs` | Specification, risk analysis, test sheets, screenshots, and the [control reference](docs/control.md) |
| `skills/polyptyque` | Skill that teaches an AI assistant how to use Polyptyque |

Only `polyptyque-windows` depends on the operating system: a port to macOS or Linux would mean writing its equivalent. Code comments and working documents are in French. Coding agents: see [AGENTS.md](AGENTS.md).

**Build and test**

Everything is built locally. `packaging/fabrication-locale.ps1` builds the Windows app, and the [Stream Deck plugin](streamdeck/README.en.md#build-and-verify) has its own local build.

```sh
cargo test --workspace                                    # tests, including simulated sessions (requires FFmpeg)
cargo build --release -p polyptyque-app -p polyptyque-cli
cargo run -p polyptyque-app                               # outside Windows: demo mode
```

The simulated sessions replay full recordings with fake windows and a real FFmpeg, and check:
- file durations and sync;
- MP4 conversion;
- recording source by source;
- recovery after a real FFmpeg crash or freeze, and repair of the file cut off abruptly;
- continuing the recording in the fallback folder when the chosen folder disappears;
- switching to the CPU when the graphics card refuses an encode.

Demo mode makes it possible to work on the interface without Windows. Environment variables simulate situations to test:

| Variable | Simulated situation |
|---|---|
| `POLYPTYQUE_DEMO_REDUITE` | The Discord window is minimized |
| `POLYPTYQUE_DEMO_PERDUE` | The Chrome window is closed |
| `POLYPTYQUE_DEMO_MISE_A_JOUR` | A new version is available |
| `POLYPTYQUE_LANG` | `fr` or `en`: stands in for the Windows language (interface set to Automatic, demo data) |

**Translations**

French is the source language, written in the code (`@tr()` in Slint, `tr!` in Rust). The English text lives in a gettext catalog, `crates/polyptyque-app/lang/en/LC_MESSAGES/polyptyque-app.po`, built into the executable. `cargo test -p polyptyque-app --test catalogue` fails if any text has no English version or if its placeholders don’t match; `POLYPTYQUE_CATALOGUE=maj` before the same command updates the catalogs. Terms and writing rules for English: [English glossary](docs/lexique-anglais.md) (in French).

### Publishing a release

On a Windows PC, with `scripts/publier.ps1`: the steps are in [AGENTS.md](AGENTS.md#branches-and-releases).

## License

Polyptyque is free and open source, under the [GPL v3 or later](LICENSE). © 2026 Venacity

It relies on:
- [FFmpeg](https://ffmpeg.org), shipped alongside under its own GPL license;
- [Slint](https://slint.dev);
- [Velopack](https://velopack.io);
- Microsoft’s [`windows`](https://github.com/microsoft/windows-rs) crate.
