<img src="UI/AppIcon.png" alt="Sypac app icon" width="80" align="right">

# Sypac

**A local recorder and profile runner for Anime Adventures on Roblox.**

Sypac is the desktop app in the **AAMarco** repository. Use it to record and replay inputs, or import a Capys profile and edit its Actions before running it.

[Download Sypac](https://github.com/Sussy-Studio/AAMarco/releases/latest) · [Report an issue](https://github.com/Sussy-Studio/AAMarco/issues)

> **Compatibility:** v2.1.0 was tested with screenshots and simulations, not in live Roblox matches. Automatic map entry, challenge flows, and item handling are incomplete.

## Download

| Platform | Package | How to open |
| --- | --- | --- |
| macOS · Apple silicon | [Sypac.dmg](https://github.com/Sussy-Studio/AAMarco/releases/download/v2.1.0/Sypac.dmg) | Open the DMG and move Sypac to Applications. |
| Windows · x64 | [Sypac-Windows-x64.zip](https://github.com/Sussy-Studio/AAMarco/releases/download/v2.1.0/Sypac-Windows-x64.zip) | Extract the entire ZIP, then open `Sypac.exe`. |

On macOS, grant **Input Monitoring** for recording, **Accessibility** for playback, and **Screen Recording** for capture and detection when prompted. If a permission does not take effect, reopen Sypac.

## Quick start

1. **Select your Roblox window or capture region.** In **Detection**, capture the game or import a screenshot. The preview starts blank by design.
2. **Pick a workflow.** Use **Recorder** to record or import a recording, or open **Configs** to import a Capys profile. If you imported that profile in v2.0.1, re-import the original file to load the new Action fields.
3. **Review before running.** In **Actions**, check placement, wave timing, upgrade level (including MAX), target priority, and Auto Ability. Try a short run with Roblox at the same size as when you recorded it. During playback, **F2** pauses or resumes and **Esc** stops.

With match detection enabled, Sypac can recognize result screens, count completed runs, and attempt Replay or Retry. Verify it on a short run before relying on it for a session.

## Project layout

| Path | Purpose |
| --- | --- |
| [`UI/`](UI) | Desktop dashboard, recorder, Actions editor, and detection preview |
| [`Engine/`](Engine) | .NET engine for native input, screen capture, and match detection |
| [`profiles.cjs`](profiles.cjs) | Profile parsing, recording validation, and Action planning |
| [`main.cjs`](main.cjs), [`runtime.cjs`](runtime.cjs) | Electron app, local workspace, and engine integration |

### Build from source

The current packaging script runs on **macOS** and needs **Node.js with npm** and the **.NET 10 SDK**. It uses macOS packaging tools even when producing the Windows build.

```sh
npm ci
npm run package
```

Packages are written to `dist/<version>/`. The script runs a smoke test on the packaged macOS app; it does not test a live Roblox match.

## Reporting issues

Include the Sypac version, OS and architecture, the workflow you used, and the smallest set of steps that reproduces the issue. Redact any personal information from screenshots or recordings before sharing them.

Sypac is an independent project by [Sussy Studio](https://github.com/Sussy-Studio). It is not affiliated with Roblox or the Anime Adventures developers. Check the applicable game and platform rules before using input automation.
