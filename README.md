<p align="center">
  <img src="docs/og.png" width="640" alt="Zlack">
</p>

# Zlack

<img src="src-tauri/icons/128x128.png" width="64" align="right" alt="Zlack icon">

<p align="center">
  <a href="https://github.com/ericklv/zlack/releases"><img alt="GitHub release" src="https://img.shields.io/github/v/release/ericklv/zlack?style=flat-square&color=4A154B"></a>
  <a href="https://github.com/ericklv/zlack/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-2EB67D?style=flat-square"></a>
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-native%20core-E01E5A?style=flat-square&logo=rust&logoColor=white">
</p>

[![Release](https://img.shields.io/github/v/release/sanguneo/zlack?color=36C5F0)](https://github.com/sanguneo/zlack/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-ECB22E)](LICENSE)

---

> [!NOTE]
> Fork of [sanguneo/zlack](https://github.com/sanguneo/zlack) migrated to Tauri 2.
> Tested on Arch Linux / CachyOS (webkit2gtk-4.1); Windows and macOS builds are untested.
> Uses the bundle identifier `com.elevelab.zlack`, so it installs alongside the upstream app
> with separate config and session data.

## Why Zlack

Zlack keeps the familiar Slack web experience and adds the desktop behavior that
matters: native operating-system integration, dependable notification routing,
and low-overhead packaging through the system WebView.

|        | Capability               | What it does                                                                                                                                   |
| ------ | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **01** | Native notifications     | Routes Slack alerts through Windows toast notifications or the native notification service on macOS/Linux.                                     |
| **02** | Native click activation  | Restores the originating workspace and hands the click back to Slack for in-app DM or channel routing without a full-page reload.              |
| **03** | Unread indicators        | Shows mentions and DMs in red, other unread activity in blue, and mirrors urgent activity in the window title and Windows taskbar.             |
| **04** | Fast workspace switching | Keeps up to two workspaces warm, adds workspace buttons to Slack's account switcher, and supports <kbd>Ctrl</kbd> + <kbd>1</kbd>–<kbd>9</kbd>. |
| **05** | Native footprint         | Uses Tauri and the operating system's WebView instead of bundling an entire Electron/Chromium runtime.                                         |
| **06** | Local customization      | Loads optional CSS, runtime icons, and a private WebView2 runtime from files beside the executable.                                            |

## Install

Download the latest package from
[GitHub Releases](https://github.com/ericklv/zlack/releases/latest), install it,
then sign in to your Slack workspace. Google and SSO sign-in continue in your
default browser, as in the official Slack app, and Zlack signs you in when you
finish there.

| System | File |
| --- | --- |
| Windows (x64) | `Zlack_<version>_x64-setup.exe` or `Zlack_<version>_x64_en-US.msi` |
| macOS 10.13 or later (Intel and Apple Silicon) | `Zlack_<version>_universal.dmg` |
| Linux (x86_64) | `Zlack_<version>_amd64.deb`, `Zlack-<version>-1.x86_64.rpm`, or `Zlack_<version>_amd64.AppImage` |

| Platform | Packages            | Runtime note                                     |
| -------- | ------------------- | ------------------------------------------------ |
| Windows  | `.exe`, `.msi`      | Uses Microsoft Edge WebView2, shared or private. |
| macOS    | `.dmg`, `.app`      | Uses the system WebKit webview.                  |
| Linux    | `.deb`, `.AppImage` | Uses the system WebKitGTK stack.                 |
| Arch     | `.pkg.tar.zst`      | `sudo pacman -U zlack-*.pkg.tar.zst`             |

## What it does

- Signs in to more than one workspace, each in its own window. The two most recently used stay loaded; the others reload when you switch back. Press `Ctrl+1` to `Ctrl+9` to switch between them.
- Shows Slack messages as native system notifications. On Windows and macOS, clicking one opens its conversation.
- Puts an icon in the system tray that shows unread and mention state. Closing the window hides it to the tray instead of quitting.
- Opens `slack://` links, including `slack://open?team=...` and `slack://channel?team=...&id=...`.
- Sends Google sign-in to your default browser, because Google blocks sign-in inside embedded webviews.
- Asks before saving an image or attachment, and never overwrites an existing file in Downloads.
- Remembers whether the window was maximized.

## Custom CSS

Put a file named `zlack.css` in the same folder as the Zlack executable. Zlack loads it into Slack on start, so you can restyle anything the page shows.

## Build from source

You'll need Node.js 18 or later, Rust, and the [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your system.

```sh
npm install
npm run tauri build
```

The `pretauri` hook synchronizes the version from `package.json` into the Rust
and Tauri manifests before each Tauri command.

### Build distributables

| Host    | Command                      | Output copied to `dists/` |
| ------- | ---------------------------- | ------------------------- |
| Windows | `npm run build:dist:windows` | NSIS `.exe`, WiX `.msi`   |
| macOS   | `npm run build:dist:unix`    | `.dmg`, `.app`            |
| Linux   | `npm run build:dist:unix`    | `.deb`, `.AppImage`       |

### Project map

```text
src/
└── index.html              # bundled fallback splash
src-tauri/
├── preload.js              # Slack-to-Tauri bridge
├── src/
│   ├── main.rs             # app lifecycle and workspace orchestration
│   ├── icons.rs            # runtime and unread badge icons
│   ├── platform.rs         # platform notification/runtime integration
│   └── security.rs         # URL and external-link boundaries
├── capabilities/         # remote IPC permissions for Slack windows
├── Cargo.toml
└── tauri.conf.json
scripts/
└── update-version.js       # manifest version synchronization
```

## Contributing

Issues and focused pull requests are welcome. For behavior changes, describe
the target platform and include steps that reproduce the current behavior.

- [Open an issue](https://github.com/ericklv/zlack/issues)
- [Read the changelog](CHANGELOG.md)

## License

[MIT](LICENSE). Zlack isn't affiliated with Slack Technologies.
