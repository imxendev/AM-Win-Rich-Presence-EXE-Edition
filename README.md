# AMWin-RP

[English](README.md) | [한국어](README-KO.md) | [日本語](README-JA.md) | [Русский](README-RU.md) | [Español (Latinoamérica)](README-ES_419.md) | [Español (España)](README-ES.md) | [Deutsch](README-DE.md)

Show what you’re playing in Apple Music on your Discord profile. AMWin-RP is a Rich Presence client for the native Windows Apple Music app, with optional scrobbling to Last.FM and ListenBrainz.

AMWin-RP was created by [PKBeam](https://github.com/PKBeam/AMWin-RP). This repository adds a Windows installer script.

<img width="450" alt="AMWin-RP screenshot" src="https://github.com/user-attachments/assets/df5d6a83-4630-4384-b521-bc80c286a499">
&nbsp;&nbsp;
<img width="300" alt="AMWin-RP screenshot" src="https://github.com/user-attachments/assets/ea63ddf1-d822-4ffd-be9d-24e13701fce9">

## Requirements

- Windows 11 24H2 or later
- [Apple Music from the Microsoft Store](https://apps.microsoft.com/detail/9PFHDD62MXS1)
- Discord, with activity status sharing turned on

## Installation

### Installer (x64)

For Intel and AMD PCs, download the setup file from this repository’s Releases page and run it. It installs the official v1.6.3 release for your user account, so you can delete the setup file afterwards. If Windows shows a warning, choose **More info**, then **Run anyway**.

### Other builds

The original project’s [releases page](https://github.com/PKBeam/AMWin-RP/releases) has x64 and ARM64 downloads. Each comes in two versions:

- **Standard:** includes the .NET components the app needs. Choose this if you’re unsure.
- **NoRuntime:** much smaller, but needs the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). The app prompts you if it’s missing.

## Using the app

- The app runs in the background in the system tray.
- Double-click the tray icon to open settings, including run on startup, scrobbling and song detection.
- To quit, right-click the tray icon and choose **Exit**.
- By default, your status appears only while Apple Music is open and playing.

**Using virtual desktops?** Keep AMWin-RP and Apple Music on the same one. The library that reads the Apple Music window can’t see across desktops.

## Scrobbling

Songs played while you’re offline are not scrobbled later.

**Last.FM:** [Create an API account](https://www.last.fm/api) to get an API key and secret. Enter them in settings along with your username and password. Your password is stored in [Windows Credential Manager](https://support.microsoft.com/en-us/windows/accessing-credential-manager-1b5c916a-6a16-889f-8581-fc16e8165ac0).

**ListenBrainz:** Add your user token in settings.

## Reporting bugs

First, check that Discord’s activity status sharing is on (**Settings > Activity Privacy**) and search open and closed issues for your problem. If it’s new, open an issue and attach the relevant `.log` files from `%localappdata%\AMWin-RichPresence`.

## Building the installer

See [installer/README.md](installer/README.md).

## License

[GPL v3](LICENSE). Source for the packaged release: [v1.6.3](https://github.com/PKBeam/AMWin-RP/tree/v1.6.3).
