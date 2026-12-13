# LTBookmarkManager

A Windows desktop bookmark manager for Brave, developed independently by LazyTomorrow.

## Development status

The first public beta (v0.5.0) is in preparation. **Downloads are not yet available.** The documentation below describes the intended release and remains subject to final validation.

## Features

- Visual bookmark library with locally stored thumbnail previews.
- Folder navigation, split-pane browsing and drag-and-drop organization.
- Bookmark synchronization through an unpacked Brave extension and an authenticated local connection.
- Recycle bin for supported desktop deletion operations.
- Optional automatic website thumbnails, disabled by default for new installations.

## Requirements

- 64-bit Windows (Windows 10/11 compatibility subject to final testing).
- A compatible Microsoft Visual C++ v14 x64 Runtime (initial requirement: 14.51.36247.0 or newer). Obtain or repair it directly through [Microsoft's official download page](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/). The two standalone runtime DLLs are not bundled. No automatic runtime installation is performed.
- Brave browser for bookmark synchronization and web thumbnail capture.
- No separate Python installation required.

## Installation (planned)

1. Download the Windows x64 ZIP from [GitHub Releases](https://github.com/LazyTomorrow/LTBookmarkManager/releases) once available. Compare its SHA-256 checksum with the published release checksum.
2. Extract the entire ZIP to a permanent folder you own. Do not move the runtime or extension separately.
3. Run `Launch LTBookmarkManager.bat`. If prompted, install or repair the required runtime from Microsoft and relaunch.
4. Review the Terms of Use and choose your thumbnail preference.
5. In Brave, open `brave://extensions`, enable Developer mode, and load the unpacked `extension` folder from the extracted package. Pair using the desktop application's menu and the extension's pairing interface.

Export your bookmarks before testing and preferably start with a disposable Brave profile. Bookmark changes may propagate through Brave Sync. Keep pairing codes and local data private. Only one desktop instance/profile should be connected at a time. Follow the packaged README for migration, updates and recovery.

The planned beta is unsigned and Windows may display a security warning. Verify the download source and checksum; a checksum alone does not prove software is safe. Do not disable security protections to run the application.

## Privacy and network access

The application is designed for local-first operation without a publisher-operated account or bookmark upload service. Website thumbnail generation visits eligible websites, which may receive your IP address and ordinary request information. It uses an isolated Brave session without existing login cookies, not a complete network sandbox. Updates contact GitHub; approved updates are downloaded from the official release repository. See the [Privacy Policy](PRIVACY_POLICY.txt) for details.

## Terms and licensing

The planned beta is free for personal use, professional work and internal business operations, including income-generating activities. Unauthorized commercial distribution, resale and commercial bundling are restricted, subject to applicable law and independent third-party licensing rights. See the [Terms of Use](TERMS_OF_USE.txt). Third-party license notices accompany the compiled release. This is a binary distribution repository, not the application source repository.

## Support

- [GitHub Issues](https://github.com/LazyTomorrow/LTBookmarkManager/issues): public bug reports and suggestions.
- Confidential privacy, security and licensing inquiries: LazyTomorrow.dev@proton.me.
- See [SECURITY.md](SECURITY.md) for vulnerability reporting.

Do not include private bookmarks, pairing codes, passwords, sensitive screenshots or unredacted diagnostics in public reports.

LTBookmarkManager is not affiliated with or endorsed by Brave Software or Microsoft.
