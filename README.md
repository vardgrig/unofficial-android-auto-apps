# Unofficial Android Auto Apps

A community-maintained catalog of Android Auto apps and helper tools that may require Android Auto Developer Settings -> Unknown sources, sideloading, AAAD, KingInstaller, root, LSPosed, or other unofficial install paths.

Some guides call this setting "External Sources". In Android Auto Developer Settings, it is commonly shown as "Unknown sources".

## Warning

> [!WARNING]
> Use everything listed here at your own risk.
>
> Unofficial Android Auto apps, sideloaded APKs, root tools, LSPosed modules, and Android Auto tweaks can break at any time after Android, Google Play Services, Android Auto, or car firmware updates. They may also affect security, privacy, device stability, warranty, app compatibility, and compliance with local laws or service terms.
>
> Do not watch video, browse the web, mirror your phone, or configure apps while driving. Browser, video, gaming, and screen-mirroring apps should only be used when parked or by a passenger where legal and safe.
>
> This repository links to upstream projects only. Do not upload paid apps, copyrighted APKs, modified APKs, or files you do not have permission to redistribute. Always verify the upstream source, license, release notes, checksums, and permissions before installing anything.

For general safety context, Google describes video streaming, gaming, and browsing as parked or passenger experiences for cars: https://developers.google.com/cars/design/create-apps/app-types/parked-passenger

## Labels

| Label | Meaning |
|---|---|
| `[PARKED/PASSENGER ONLY]` | Video, browser, mirroring, or other content that should not be used by the driver while moving. |
| `[DRIVING-SUITABLE]` | Audio, navigation, telemetry, or utility use that may be appropriate when used safely. |
| `[HELPER TOOL]` | Installer, unlocker, patcher, or setup tool rather than an Android Auto app itself. |
| `[ROOT]` | Requires root for some or all features. |
| `[LSPOSED]` | Requires LSPosed or a similar Xposed-style framework. |
| `[EXPERIMENTAL]` | Alpha, proof-of-concept, fragile, or not widely tested. |
| `[LEGACY]` | Old, archived, unmaintained, or likely to need extra work on modern Android Auto versions. |

## Quick category menu

- [Installers and app catalogs](#installers-and-app-catalogs)
- [Browsers and web video](#browsers-and-web-video)
- [Media players and music](#media-players-and-music)
- [Screen mirroring and casting](#screen-mirroring-and-casting)
- [Widgets and small utilities](#widgets-and-small-utilities)
- [OBD, telemetry and performance](#obd-telemetry-and-performance)
- [Navigation and passenger helpers](#navigation-and-passenger-helpers)
- [Advanced unlockers and root tools](#advanced-unlockers-and-root-tools)
- [Not included yet or needs verification](#not-included-yet-or-needs-verification)
- [Contributing](#contributing)

## Installers and app catalogs

| Name | Short description | Notes |
|---|---|---|
| [AAAD](https://github.com/shmykelsa/AAAD) | Android Auto Apps Downloader. Downloads and installs popular third-party Android Auto apps from upstream sources. | `[HELPER TOOL]` Good starting point for many users. Compatibility can vary by Android and Android Auto version. |
| [Android Auto Store / AAStore](https://github.com/croccio/Android-Auto-Store) | Alternative community downloader/store for Android Auto apps. | `[HELPER TOOL]` `[LEGACY]` The upstream README marks it as deprecated, so verify before relying on it. |
| [KingInstaller](https://github.com/fcaronte/KingInstaller) | Installer helper that attempts to install APKs as if they came from Google Play Store. | `[HELPER TOOL]` Advanced compatibility helper. It does not solve every Android Auto restriction. |

## Browsers and web video

| Name | Short description | Notes |
|---|---|---|
| [AABrowser](https://github.com/kododake/AABrowser) | WebView browser designed for Android Auto head units, with tabs, start page features, themes, and fullscreen media support. | `[PARKED/PASSENGER ONLY]` Designed for stationary use. Check Android version requirements before installing. |
| [AABrowser Widescreen](https://github.com/str8spir/AABrowserWidescreen) | Widescreen-focused fork of AABrowser for ultra-wide dashboards, with video scaling and wide display controls. | `[PARKED/PASSENGER ONLY]` Useful for 21:9 and 32:9 head units. |
| [CarStream](https://github.com/thekirankumar/carstream-android-auto) | YouTube, Plex, and local video player project for Android Auto. | `[PARKED/PASSENGER ONLY]` `[LEGACY]` Older project. May require root or older Android Auto behavior. |
| [CarTube](https://github.com/Raperowy/CarTube) | YouTube for Android Auto without root, using a separate installer approach. | `[PARKED/PASSENGER ONLY]` `[EXPERIMENTAL]` Alpha project. Test carefully. |
| [AATube](https://github.com/thucngv/AATube) | YouTube-oriented Android Auto app/module. | `[PARKED/PASSENGER ONLY]` `[ROOT]` `[LSPOSED]` `[EXPERIMENTAL]` Very small project with limited release information. |

## Media players and music

| Name | Short description | Notes |
|---|---|---|
| [Fermata](https://github.com/AndreyPavlenko/Fermata) | Free open-source audio, video, and TV player with Android Auto support, playlists, IPTV, bookmarks, and multiple playback engines. | `[DRIVING-SUITABLE]` for audio. `[PARKED/PASSENGER ONLY]` for video. |
| [Tempus](https://github.com/eddyizm/tempus) | Open-source Subsonic music client for Android. The GitHub build includes Android Auto support. | `[DRIVING-SUITABLE]` Best for users with a self-hosted Subsonic-compatible music server. |

## Screen mirroring and casting

| Name | Short description | Notes |
|---|---|---|
| [AAMirror](https://github.com/slashmax/AAMirror) | Mirrors the phone screen to Android Auto and can provide touch, key, orientation, and resize features. | `[PARKED/PASSENGER ONLY]` `[ROOT]` `[LEGACY]` Root is needed for several control features. No releases are published in the repo. |
| [AAStream](https://github.com/endyrubbin/AAStream) | Unofficial Android Auto screen-mirroring app inspired by AAMirror. | `[PARKED/PASSENGER ONLY]` `[ROOT]` `[LEGACY]` Requires root according to the upstream README. |

## Widgets and small utilities

| Name | Short description | Notes |
|---|---|---|
| [Widgets for Auto](https://github.com/ns130291/widgets-for-auto) | Shows a selected Android widget inside Android Auto. | `[DRIVING-SUITABLE]` or `[PARKED/PASSENGER ONLY]` depending on the widget. Use simple, non-distracting widgets only. |

## OBD, telemetry and performance

| Name | Short description | Notes |
|---|---|---|
| [AA Torque](https://github.com/agronick/aa-torque) | Torque Pro plugin and performance monitor for showing OBD data and custom PIDs in Android Auto. | `[DRIVING-SUITABLE]` Requires Torque Pro and an OBD2 adapter. Keep dashboards simple while driving. |
| [MQB Performance Monitor](https://github.com/jilleb/mqb-pm) | Performance monitor for VAG-group cars with Android Auto. | `[DRIVING-SUITABLE]` `[LEGACY]` Repository is archived and read-only. |
| [OBD2AA](https://github.com/borconi/obd2aa) | Displays OBD2 data using Torque on Android Auto. | `[DRIVING-SUITABLE]` `[LEGACY]` Upstream notes that the code is not maintained. |

## Navigation and passenger helpers

| Name | Short description | Notes |
|---|---|---|
| [Nav2Contacts](https://github.com/frankkienl/Nav2Contacts) | Searches contact addresses and starts navigation from Android Auto. | `[DRIVING-SUITABLE]` Needs contacts and location permissions. Verify installation method on modern Android versions. |
| [AA Passenger](https://github.com/martoreto/aapassenger) | Lets a passenger control an Android Auto-connected device, send map destinations, play audio, or display pictures. | `[PARKED/PASSENGER ONLY]` for image display. `[EXPERIMENTAL]` Alpha quality and requires two devices. |

## Advanced unlockers and root tools

| Name | Short description | Notes |
|---|---|---|
| [Android Auto XLauncher Unlocked](https://github.com/Rikj000/Android-Auto-XLauncher-Unlocked) | Custom Android Auto launcher and LSPosed module that can unlock more third-party Android Auto apps. | `[HELPER TOOL]` `[ROOT]` `[LSPOSED]` Advanced users only. |
| [AA AIO Tweaker](https://github.com/shmykelsa/AA-Tweaker) | Root utility for tweaking Android Auto behavior and patching custom app support. | `[HELPER TOOL]` `[ROOT]` Use carefully. Some tweaks may reduce driver-safety protections. |

## Not included yet or needs verification

These projects are often mentioned in Android Auto modding discussions, but they need a confirmed upstream source repository or clearer provenance before being added to the main list.

| Name | Why not in the main list yet | Suggested action |
|---|---|---|
| Screen2Auto | Popular screen-mirroring app, but a clear official source repository was not confirmed here. | Add only after finding the canonical upstream source or trusted maintainer page. |
| AA Mirror Plus | Commonly referenced as an AAMirror alternative, but many links are APK-only mirrors. | Avoid APK-only archives unless license, source, and checksums are clear. |
| APK archive repositories | Some repositories only host APK files without source or provenance. | Prefer upstream source repos and official release pages. Do not mirror APKs by default. |

## Contributing

Contributions are welcome. Please keep entries easy to scan and safe for users.

Before adding an app:

1. Link to the upstream repository or official maintainer page.
2. Do not link to random APK mirrors when a source repo exists.
3. Add the correct safety labels, especially for video, browser, and mirroring apps.
4. Mention root, LSPosed, KingInstaller, AAAD, or Android Auto Unknown sources requirements when known.
5. Check whether the project is active, archived, deprecated, or experimental.
6. Respect licenses and do not upload APKs unless redistribution is clearly allowed.

Suggested row format:

```md
| [App Name](https://github.com/owner/repo) | One-sentence description. | `[LABEL]` Important install or safety notes. |
```

## Disclaimer

This list is for research and discovery. The maintainers of this repository are not affiliated with Google, Android Auto, Android, car manufacturers, or the listed projects unless explicitly stated. Android Auto behavior can change without notice, and some apps may stop working after updates.

Last checked: 2026-05-11.
