# Secure Browsing

A private browser for Windows that **can't be captured in screenshots, screen recordings or screen sharing**, with an **on-screen keyboard** so you never have to type passwords on the real keyboard.

This repository only holds the downloads. Installed copies update themselves from here.

![Start page](docs/screenshots/1-start-page.png)

## Download

Get the latest version from [Releases](../../releases/latest):

| File | Needs |
|---|---|
| `SecureBrowsing-Setup-x.y.z.exe` | nothing extra: installer (recommended), own folder, Start menu entry, uninstall from Windows Settings |
| `SecureBrowsing-standalone.exe` | nothing extra; put it in a folder of its own |
| `SecureBrowsing.exe` | the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (smaller download) |

Both need the Microsoft Edge WebView2 Runtime, which Windows 11 already has. Put the exe in a folder you can write to (for example Documents) so it can update itself.

## What it does

- The window, its dialogs and its taskbar and Alt+Tab previews stay empty for screenshot and screen-sharing tools.
- On-screen keyboard in English and Greek (with accents), and a button that scrambles the keys. The real keyboard is blocked inside web pages unless you allow it.
- Every session is private: cookies, history and cache are deleted when you close the app.
- Ad blocker with a list of about 90,000 ad domains, kept up to date. One click turns it off, everywhere or just for one site.
- Blocks trackers, opens sites over HTTPS when it can, and asks before a site uses your camera, microphone or location.
- Copied text is wiped from the clipboard after 30 seconds.
- Tabs, a start page with your bookmarks, find in page, zoom, downloads panel.
- Bookmarks and settings are stored encrypted for your Windows account. Bookmarks can be exported to a password-protected file.

## Screenshots

| | |
|---|---|
| ![Browsing](docs/screenshots/2-browsing.png) | ![Find and Greek keyboard](docs/screenshots/3-find-greek-keyboard.png) |
| ![Settings](docs/screenshots/4-settings.png) | ![Bookmarks](docs/screenshots/5-bookmarks.png) |

## Updates

The app checks for a new version a few seconds after every start, and tries again later if there was no internet (you can turn this off in ⋯ → Updates). About shows when it last checked. Each download is checked against `SHA256SUMS.txt` before the app replaces itself and restarts.

See [CHANGELOG.md](CHANGELOG.md) for what changed.
