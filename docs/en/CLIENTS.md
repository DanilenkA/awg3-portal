# Client applications

[Русский](../CLIENTS.md) · English

WireGuard and AmneziaWG clients are installed separately from the panel. The
"Files" section in the panel collects official links by platform; this page
repeats the matrix and adds connection order. Links were checked on 2026-12-01:
all respond 200 and lead to the vendor's site, its store or its GitHub.

The panel does not store client installers. Files uploaded by an administrator
to the artifacts directory are not client applications.

## Platform matrix

| Protocol | Platform | Client | Source |
| --- | --- | --- | --- |
| WireGuard | Windows | WireGuard: `.exe` installer or MSI | wireguard.com |
| WireGuard | macOS | WireGuard from the App Store | wireguard.com |
| WireGuard | Android | WireGuard from Google Play or APK | wireguard.com |
| WireGuard | iOS | WireGuard from the App Store | wireguard.com |
| WireGuard | Linux | `wireguard` and `wireguard-tools` packages | distribution |
| AmneziaWG | Windows | AmneziaWG, GitHub Releases | docs.amnezia.org |
| AmneziaWG | Android | AmneziaWG from Google Play | docs.amnezia.org |
| AmneziaWG | iOS and macOS | AmneziaWG from the App Store | docs.amnezia.org |
| AmneziaWG | Linux | no separate client | docs.amnezia.org |
| Amnezia JSON | Windows, macOS, Linux, Android, iOS | AmneziaVPN 5.x | amnezia.org |

## WireGuard

1. Install the WireGuard application for your OS. On Linux, install the
   `wireguard` and `wireguard-tools` packages from the distribution repository:
   there is no separate official GUI.
2. In the panel, open the peer and download the `.conf` or QR code.
3. Import the file into the application or scan the QR code.
4. Enable the tunnel. The handshake is visible in the application; on Linux use
   `wg show`.

## AmneziaWG

1. Install the AmneziaWG client for Windows, Android or iOS and macOS. For Linux
   there is no separate official client: the documentation describes
   `amneziawg-go`; you can also use AmneziaVPN if it supports AmneziaWG on your
   system.
2. In the panel, download the `.conf` for the AmneziaWG interface.
3. Import the file into the AmneziaWG client.
4. If the panel produced Amnezia JSON, open it in AmneziaVPN 5.x.

Community builds of AmneziaWG for Windows 7 and 8 exist. They are not official,
so they are not in the panel.

## Configuration formats

| File | Where it is imported |
| --- | --- |
| WireGuard `.conf` | WireGuard client only |
| AmneziaWG `.conf` | AmneziaWG client only |
| Amnezia JSON | AmneziaVPN 5.x only |

A `.conf` of one protocol is not imported into a client of the other:
AmneziaWG has its own obfuscation parameters and its own packet header. JSON is
an AmneziaVPN container with container settings, not a WireGuard configuration.

## Sources

Checked 2026-12-01.

WireGuard:

- installation for all platforms: <https://www.wireguard.com/install/>
- Windows installer: <https://download.wireguard.com/windows-client/wireguard-installer.exe>
- MSI builds: <https://download.wireguard.com/windows-client/>
- macOS, App Store: <https://itunes.apple.com/us/app/wireguard/id1451685025>
- Android, Google Play: <https://play.google.com/store/apps/details?id=com.wireguard.android>
- Android, APK: <https://download.wireguard.com/android-client/>
- iOS, App Store: <https://itunes.apple.com/us/app/wireguard/id1441195209>

AmneziaWG:

- documentation: <https://docs.amnezia.org/documentation/amnezia-wg/>
- Windows, GitHub Releases: <https://github.com/amnezia-vpn/amneziawg-windows-client/releases/latest>
- Android, Google Play: <https://play.google.com/store/apps/details?id=org.amnezia.awg>
- iOS and macOS, App Store: <https://apps.apple.com/app/amneziawg/id6478942365>

AmneziaVPN:

- download: <https://amnezia.org/downloads>
- releases: <https://github.com/amnezia-vpn/amnezia-client/releases>
