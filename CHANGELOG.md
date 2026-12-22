# Changelog

## 1.5.1
- New installer, `SecureBrowsing-Setup-1.5.1.exe`: puts Secure Browsing in its own folder (only for you, no administrator needed), with a Start menu entry and an uninstaller. The single exe is still there; both update themselves.

## 1.5.0
- Ad blocker with a list of about 90,000 ad domains, kept up to date. The shield button turns it off everywhere or for one site.
- Tracker blocking is now its own switch.
- Allowing the physical keyboard in pages hides the on-screen keyboard; blocking it again shows it.
- The update check at start no longer depends on the browser starting and retries when there's no internet. About shows the last check.
- Fixed: after switching tabs the address bar could show the other tab's address.
- Settings drop-downs and lists match the dark theme.

## 1.4.1
- Updates now come from the public download page, so no GitHub token is needed any more. The token settings were removed.
- Falls back to the release page when GitHub's hourly limit for update checks is used up.

## 1.4.0
- Self-update: the app checks GitHub for a new version when it starts (⋯ → Updates → Check for updates any time). The repository is private, so it needs a read-only GitHub token, saved encrypted for your Windows account.
- Updates are verified against `SHA256SUMS.txt` before the app replaces itself and restarts.
- Two downloads per release: `SecureBrowsing.exe` (needs the .NET 10 Desktop Runtime) and `SecureBrowsing-standalone.exe`.

## 1.3.0
- Site permissions: camera, microphone, location, notifications and more are asked for, remembered per site and shown in the address bar.
- HTTPS-only mode with a warning before opening a site that has no secure connection.
- Drag tabs to reorder them; right-click menu on tabs.
- Bookmark manager: rename, reorder, delete, password-protected export and import.
- Downloads panel with progress, Open, Show in folder and Cancel.
- Settings window (search engine, default zoom, privacy, downloads, site permissions).

## 1.2.0
- Tabs; pop-ups open as tabs inside the protected window.
- Start page with bookmarks; bookmarks saved encrypted.
- Greek layout with accent keys on the on-screen keyboard.
- Find in page, zoom, ad and tracker blocking, clipboard clearing, download confirmation, private taskbar thumbnails, remembered settings.

## 1.1.1
- Fixed an error message when closing the window.

## 1.1.0
- New dark interface, embedded on-screen keyboard with scrambling, private session, safer browser settings.
