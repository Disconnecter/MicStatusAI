# MicStatusAI

<a href="https://wall.sololemonx.com/en/microphone-guard-u03f?utm_source=wall-badge"
   target="_blank" rel="nofollow noopener">
  <img src="https://wall.sololemonx.com/wall-badges/en-light.png"
       alt="We’re on wall. A showcase for founder projects by solo lemon."
       width="288" height="72">
</a>

[![Pull Request Build](https://github.com/Disconnecter/MicStatusAI/actions/workflows/pr-build.yml/badge.svg)](https://github.com/Disconnecter/MicStatusAI/actions/workflows/pr-build.yml)

Native macOS 15+ menu-bar utility for monitoring and controlling default microphone mute state and input volume.

## Features

- **Live menu-bar status:** green when active, red when muted, gray when monitoring is stopped
- **Mute / unmute hotkey:** Control-Option-M by default; configurable in Settings
- **Walkie-talkie mode:** hold Control-Option-W to unmute, then release to mute again; shortcut is configurable and mode appears in menu bar
- **Input controls:** monitor mute state, adjust input volume, and control monitoring from status panel
- **Status overlay:** configurable duration, placement, transparency, and live preview
- **Device switching:** current mute state follows newly selected default microphone
- **Privacy controls:** anonymous Aptabase analytics can be disabled in Settings

Walkie-talkie mode keeps microphone muted until shortcut is held. Disabling mode restores mute state from before mode was enabled.

MicStatusAI reads and changes CoreAudio input-mute and input-volume properties. Mute writes are read back for verification. It does not capture or record audio and therefore does not request microphone-recording permission.

## Screenshots

### Status panel

![MicStatusAI status panel showing microphone input level and controls](ScreenShots/status-panel.png)

### Menu-bar states

| Microphone active | Microphone muted |
| --- | --- |
| ![Green active microphone icon in the macOS menu bar](ScreenShots/menu-bar-active.png) | ![Red muted microphone icon in the macOS menu bar](ScreenShots/menu-bar-muted.png) |

### Status overlay

| Microphone active | Microphone muted |
| --- | --- |
| ![Status overlay showing microphone on at 80 percent](ScreenShots/status-overlay-active.png) | ![Status overlay showing microphone muted](ScreenShots/status-overlay-muted.png) |

### Settings

| Mute / unmute hotkey | Walkie-talkie hotkey |
| --- | --- |
| ![MicStatusAI mute and unmute hotkey settings](ScreenShots/settings.png) | ![MicStatusAI walkie-talkie hotkey settings](ScreenShots/settings-walkie-talkie.png) |

| Status overlay | Privacy and app information |
| --- | --- |
| ![MicStatusAI status overlay settings](ScreenShots/settings-overlay.png) | ![MicStatusAI privacy and about settings](ScreenShots/settings-privacy-about.png) |

## Install

```sh
brew tap Disconnecter/tap
brew install --cask micstatusai
```

MicStatusAI supports Apple silicon Macs only.

> **If macOS blocks the app on first launch remove the quarantine attribute:**
>
> ```sh
> xattr -dr com.apple.quarantine /Applications/MicStatusAI.app
> open /Applications/MicStatusAI.app
> ```

### Direct download

Alternatively, download the app directly from the [Releases](../../releases) page.

## Build

Install project tools and generate Xcode project:

```sh
brew install xcodegen swiftlint disconnecter/l10n/l10n_xcstrings
Scripts/generate-l10n.sh
xcodegen generate
```

Open `MicStatusAI.xcodeproj` in Xcode and run the `MicStatusAI` scheme. SwiftLint runs automatically during builds.

Anonymous analytics use Aptabase. Supply its client app key without committing it:

- Local Xcode runs: add `APTABASE_APP_KEY` to scheme environment variables.
- Archives or command-line builds: pass `APTABASE_APP_KEY=A-REGION-ID` to `xcodebuild`.

Analytics stay inactive when no valid key is configured.

`project.yml` is project source of truth. Generated `MicStatusAI.xcodeproj` is ignored by Git.

## Anonymous Analytics

When configured, Aptabase analytics are enabled by default and can be disabled under Settings → Privacy. Events cover feature usage and sanitized error categories. MicStatusAI never sends audio, microphone names, shortcut keys, or raw error descriptions.

## Localization

Add short keys and translations to `MicStatusAI/Resources/Localizable.xcstrings`, then run `Scripts/generate-l10n.sh`. [L10nXcstrings](https://github.com/Disconnecter/L10nXcstrings) generates `MicStatusAI/Generated/L10n.swift`; never edit generated code manually.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup and pull request workflow.

Some microphones, including certain digital or virtual devices, do not expose software input-mute or input-volume controls. MicStatusAI reports those devices as unavailable.

## License

MicStatusAI is available under the [MIT License](LICENSE).
