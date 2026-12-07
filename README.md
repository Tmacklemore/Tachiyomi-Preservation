# Tachiyomi Preservation

Independent Windows desktop and Android editions.

## Android — one APK, sources included

**[Download the Android installer](https://github.com/Tmacklemore/Tachiyomi-Preservation/releases/download/mobile-easy-0.14.7-1-20261207/Tachiyomi-Mobile-Easy-0.14.7-1-arm64.apk)**

1. Download the APK on your ARM64 Android phone.
2. Open it and tap **Install**, approving Android's prompts when asked.
3. Open **Tachiyomi → Browse → Sources**, choose a source and title, and read.

The original interface and reading controls remain. Asura, Mangabat, Mangafreak, Cyanide & Happiness, MangaRead.org, and Toomics are included: no ZIP extraction, separate extension installs, or trust step is needed for these built-ins. Toomics supports public/free episodes; provider limitations and the tested Android 11 scope are documented in the [Easy release](https://github.com/Tmacklemore/Tachiyomi-Preservation/releases/tag/mobile-easy-0.14.7-1-20261207), together with full clean source and checksums.

This is a fresh-install, independently signed edition. Existing original-app users should keep their app and data and use the [connector-only update package](https://github.com/Tmacklemore/Tachiyomi-Preservation/releases/tag/mobile-0.14.7-connectors-20261207) if Android reports a signing conflict. Future Easy updates use the same publisher key and retain the Easy app's data. Mobile releases remain separate from the Windows update feed.

## Windows desktop

A Windows manga library and reader with Tachiyomi-compatible extension packages, reading controls, tracking integrations, local comics, downloads and full backups. This is an independent preservation build.

### Install

Download the newest `Tachiyomi-Desktop-Native-<version>-Setup.exe` from [Releases](https://github.com/Tmacklemore/Tachiyomi-Preservation/releases). Run it, complete the setup, then open **Tachiyomi Desktop Native** from Start. The installer includes .NET, the JVM extension service and its browser; no Android device, emulator, SDK or separate Java installation is needed.

Supported package: Windows 10 build 19041 or later and Windows 11, x64. This installer does not run on macOS, Linux, Android or iOS. A Windows Authenticode signing certificate has not been configured, so Windows may show an unknown-publisher warning.

Each installation starts with its own local library. The download contains no publisher library, downloads, tracker logins, cookies or private signing key. Data stays in `%LOCALAPPDATA%/TachiDesktopNative`, outside the application installation. Installing a new release preserves that data. Use the app's full backup before moving a library between devices; account credentials can require signing in again on another Windows account.

### Updates

Version 4.1.0 and later check for a new release at startup, at most once a day. You can disable checks or check manually in **Settings > App updates**. A newer release appears in Settings and the sidebar. Choose **Download and install update** when ready. The app verifies a publisher signature, release version, repository address, installer size and SHA-256 before opening setup. It never installs an update without your action.

Publishing a stable release makes it available to existing installations the next time they check online. This is an update feed, not remote control or a forced background installation. Older 4.0.1 installations need a one-time manual installation of 4.1.0 or later to gain this updater.

### Source and third-party components

Each release includes a separate Source ZIP. It contains application source, the pinned runtime, host compatibility source, build/publishing scripts and third-party notices. It excludes development evidence, captured library data, personal profiles and signing secrets. Build with the .NET 10 SDK and Inno Setup 6 (`ISCC.exe` on PATH), then run `Build-Native.ps1`.

The bundled [Suwayomi v2.4.2373](https://github.com/Suwayomi/Suwayomi-Server/releases/tag/v2.4.2373) server JAR is unchanged. Its [corresponding source revision](https://github.com/Suwayomi/Suwayomi-Server/tree/9f8cc818b5df6d0e7e10e0de415903635d2c04de), Java/JCEF provenance, licenses and all local Java compatibility source are recorded under `runtime/suwayomi`. Third-party names and projects belong to their respective owners. Source availability and website operation remain controlled by source publishers.

### Publishing a new version

On the publishing Windows account, update `<Version>` in `App/TachiNative.csproj`, build and test the change, then run `New-SharePackage.ps1` with a release-notes file. The script generates a self-contained installer package, clean source archive, checksums and a signed update feed. The app reads its version from the built assembly; the installer and feed read the same project version.

Run `Publish-Release.ps1 -PackageDirectory <generated folder>` to upload a **draft** GitHub release. Review it, then run the command with `-Publish` to make it the latest release. GitHub CLI must be signed in to an account with write access to `Tmacklemore/Tachiyomi-Preservation`. Friends need no GitHub account for public downloads.

The publisher's private update-signing key is DPAPI-protected under `%LOCALAPPDATA%/TachiyomiPublisher/update-key.dpapi`. It is never included in the package or uploaded. Keep the publishing account and signing key recoverable; replacing that key without a migration prevents installed copies from trusting new updates. This manifest signature is separate from Windows Authenticode signing.

