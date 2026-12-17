<img src="UI/AppIcon.png" alt="Sypac app icon" width="80" align="right">

# Sypac - Anime Adventure's Marco

Sypac is a desktop app for recording and replaying Roblox inputs in Anime Adventures. You can also bring in a Capys profile and change when units get placed, how far they upgrade, and which enemies they target.

[Download Sypac](https://github.com/Sussy-Studio/AAMarco/releases/latest) · [Report an issue](https://github.com/Sussy-Studio/AAMarco/issues)

**What we've tested:** v2.1.0 was tested with screenshots and simulations. We haven't verified it in a live Roblox match yet. Automatic map entry, challenges, and item handling are still incomplete.

## Install

- **Mac (Apple silicon):** Open [Sypac.dmg](https://github.com/Sussy-Studio/AAMarco/releases/download/v2.1.0/Sypac.dmg) and drag Sypac into Applications.
- **Windows (x64):** Extract [Sypac-Windows-x64.zip](https://github.com/Sussy-Studio/AAMarco/releases/download/v2.1.0/Sypac-Windows-x64.zip), then open `Sypac.exe` from the extracted folder.

On Mac, give Sypac Input Monitoring to record inputs, Accessibility to replay them, and Screen Recording to capture the game or use detection. If a permission doesn't take effect, quit and reopen the app.

## Try a short run

1. Open **Detection** and capture the Roblox window or region you want to use. You can also import a screenshot. The preview stays blank until you add a capture.
2. Record a short sequence in **Recorder**, or import an existing recording there. If you're using a Capys profile, import it in **Configs** and check the placement, wave, upgrade level (including MAX), target priority, and Auto Ability in **Actions**. Re-import the original profile if it was first imported in v2.0.1 so the new fields come through.
3. Keep Roblox at the same size as when you recorded the inputs. Run the sequence once and watch it back. Press **F2** to pause or resume and **Esc** to stop.

With match detection on, Sypac can recognize win and loss screens, count finished runs, and attempt Replay or Retry. Watch it handle a result screen before leaving it to run on its own.

## Build from source

Run the packaging script on macOS with Node.js, npm, and the .NET 10 SDK. It uses macOS packaging tools even for the Windows build.

```sh
npm ci
npm run package
```

Look for the packages in `dist/<version>/`. The build runs a smoke test on the packaged Mac app. It doesn't start a Roblox match.

The desktop screens are in [`UI/`](UI). The .NET code for input, capture, and detection is in [`Engine/`](Engine). [`profiles.cjs`](profiles.cjs) reads profiles and validates recordings; [`main.cjs`](main.cjs) and [`runtime.cjs`](runtime.cjs) connect the desktop app to the engine and manage the local workspace.

## Reporting a bug

Include the Sypac version, your OS and architecture, and the steps that reproduce the problem. Say whether you were replaying a recording or running a profile. If you include a screenshot or recording, remove any personal information first.

Sypac is made by [Sussy Studio](https://github.com/Sussy-Studio). It's independent of Roblox and the Anime Adventures developers. Check the game and platform rules before using input automation.
