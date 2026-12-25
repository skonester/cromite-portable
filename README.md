<div align="center">

<a href="https://github.com/uazo/cromite"><img src="docs/images/cromite.png" width="120" alt="Cromite logo (green)" title="Cromite" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://github.com/askanen/kromite"><img src="docs/images/kromite.png" width="120" alt="Kromite logo (yellow)" title="Kromite" /></a>

# Cromite Portable

**Cromite or Kromite on Windows, in one folder you can move anywhere.**

[![Cromite Portable release](https://img.shields.io/github/v/release/skonester/cromite-portable?label=Cromite%20Portable&color=4285f4)](https://github.com/skonester/cromite-portable/releases/latest)
[![Cromite release](https://img.shields.io/github/v/release/uazo/cromite?label=Cromite&color=2a915d)](https://github.com/uazo/cromite/releases/latest)
[![Kromite release](https://img.shields.io/github/v/release/askanen/kromite?label=Kromite&color=e6b012)](https://github.com/askanen/kromite/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

[**Download**](https://github.com/skonester/cromite-portable/releases/latest) · [Install](#install) · [Which browser?](#cromite-or-kromite) · [Updating](#updating) · [Build](#building-from-source)

</div>

[Cromite](https://github.com/uazo/cromite) is a Chromium browser with ad blocking and privacy protections built in. [Kromite](https://github.com/askanen/kromite) is an independent fork of Cromite that follows newer Chromium versions. Cromite Portable downloads whichever has the newest build, checks it, and runs it with your profile stored in the same folder.

## Install

You need 64-bit Windows 10 or 11.

1. Download `Cromite-Portable.zip` from the [latest release](https://github.com/skonester/cromite-portable/releases/latest).
2. Extract the whole folder somewhere you can write to, not `Program Files`.
3. Run `Cromite-Updater.exe` first and click **Update**. The browser is not included in the zip, so the updater downloads the newest build and starts it.

From then on, start the browser with `Cromite Portable.exe`.

To update Cromite Portable itself, close the browser, extract the new zip, and copy its files into your existing folder, replacing the old ones. Your browser and profile are kept.

The programs are not code-signed, so Windows SmartScreen may warn you the first time. You can compare your download with `SHA256SUMS.txt` on the release page.

## Cromite or Kromite?

The updater offers the build with the highest Chromium version. As of December 2026 that is Kromite. The updater window shows which project a build comes from before you install it.

> [!WARNING]
> **Kromite deletes your history, cache, saved passwords and form data when you close it, by default.** Cromite keeps them. Both use the same `data` folder here, so before you go from Cromite to Kromite, export your passwords and back up `data`. After switching, check Kromite's privacy settings before you close it for the first time.

| Default behaviour | Cromite | Kromite |
| :--- | :--- | :--- |
| History, cache, passwords, form data | Kept | Deleted on close |
| Unencrypted HTTP sites | Allowed | Blocked, including routers and printers |
| Site permissions | Mostly ask first | Blocked until you allow them |
| Search engine | Google | DuckDuckGo |
| Time zone websites see | Yours | Random |

These can be changed in the browser's settings. The comparison comes from [Kromite's README](https://github.com/askanen/kromite#kromite-and-cromite), which has the full list.

**To stay on Cromite,** choose **Launch current** when the updater offers a Kromite build. The updater has no setting to follow only one project.

## Updating

Run `Cromite-Updater.exe` whenever you want to check for a new build. Nothing updates in the background.

- **Checked:** each download must match the SHA-256 digest GitHub lists for it. Files replaced after a release was published are refused.
- **Safe to interrupt:** the new build is unpacked separately and swapped in only once it is complete. If something fails, your current browser stays in place.
- **No downgrades:** you are never offered an older Chromium version than the one installed.
- **Works offline:** if neither project can be reached, the installed browser starts as usual.

The digest shows that a download is the file the project published. It does not vouch for the project itself.

<details>
<summary>Command-line options</summary>

```text
Cromite-Updater.exe [--no-launch] [--yes] [--root <folder>] [browser arguments]
```

| Option | Effect |
| :--- | :--- |
| `--no-launch` | Update without starting the browser |
| `--yes` | Install without asking, including a change from Cromite to Kromite |
| `--root <folder>` | Use a Cromite Portable folder somewhere else |

Anything else, such as a web address, is passed to the browser.

</details>

## Your data

| Folder | Contents |
| :--- | :--- |
| `app` | The browser. Replaced by each update. |
| `data` | Your profile: bookmarks, extensions, settings. Updates leave this folder alone. |

To back up or move your profile, close the browser and copy `data`. To uninstall, delete the whole folder.

The launcher also turns on dark mode and turns off crash reporting, link pings, background networking and browser component updates. The exact flags are in [LauncherSource.cs](LauncherSource.cs).

### Make it your default browser

Run `SetDefaultBrowser.bat` as administrator. This is the one step that writes to the Windows registry, and deleting the folder does not remove those entries. Run it again if you move the folder.

## What's in the folder

| File | Purpose |
| :--- | :--- |
| `Cromite Portable.exe` | Starts the browser |
| `Cromite-Updater.exe` | Installs and updates the browser |
| `SetDefaultBrowser.bat` | Registers the browser with Windows |
| `Cromite.bat` | Starts the browser if the `.exe` launcher is blocked |
| `Update-Cromite.ps1` | Older menu script, also used to rebuild the launcher |

`Update-Cromite.ps1` only knows about Cromite. Its update option deletes `app` before unpacking, does not check the download, and can replace Kromite with an older Cromite build. Use `Cromite-Updater.exe` instead.

## Building from source

You need Windows, [Rust](https://rustup.rs) and [PowerShell 7](https://github.com/PowerShell/PowerShell). The launcher is compiled with the .NET Framework compiler included in Windows.

```powershell
git clone https://github.com/skonester/cromite-portable.git
cd cromite-portable/updater
cargo test --locked
cargo build --release --locked
cd ..
pwsh .github/scripts/package.ps1 -UpdaterExe updater/target/release/Cromite-Updater.exe
```

The finished zip is written to `dist`. The updater's source is in [updater/src](updater/src), and the projects it checks are listed in `SOURCES` in [github.rs](updater/src/github.rs).

## Reporting problems

- **Launcher, updater or packaging:** [open an issue here](https://github.com/skonester/cromite-portable/issues).
- **The browser itself:** report it to [Cromite](https://github.com/uazo/cromite/issues) or [Kromite](https://github.com/askanen/kromite/issues), depending on which one you have installed.

## Credits and license

- [Cromite](https://github.com/uazo/cromite) by uazo, based on [Bromite](https://github.com/bromite/bromite) by csagan5
- [Kromite](https://github.com/askanen/kromite) by askanen, whose logo recolours an original icon by [austinhuang0131](https://github.com/austinhuang0131)
- [Nomad Launcher](https://github.com/cyph3rpuNk-dev/Nomad-Launcher), the basis for the updater ([third-party notices](updater/THIRD_PARTY_NOTICES.md))

Cromite Portable is released under the [GNU GPL v3](LICENSE). It is an unofficial project, not affiliated with Cromite or Kromite.
