# SRK Merge

**Use Wi-Fi and mobile data at the same time — on your Android phone.**
No root, no account, no server in between. Part of the SRK app family by Dr. M. Rajkumar.

## Download
Get **SRK-Merge.apk** from the [latest release](../../releases/latest) and open it on your phone to install (Android 8.0+).

## What it does
Your phone normally uses one network at a time. SRK Merge keeps Wi-Fi, mobile data (and USB Ethernet, if plugged in)
all connected and spreads your apps' connections across them — faster networks get more connections, and a network
that loses internet gets none until it recovers.

**Gets faster:** web pages, torrents, cloud backup/sync, download managers that split files (ADM, 1DM), Speedtest "Multi".
**Does not get faster:** a single download/stream/game/video call — one connection always stays on one network.

## Good to know
- Android allows only **one VPN app at a time**, so SRK Merge and SRK VPN cannot run together.
- Mobile data stays on while merging is active — watch your data plan.
- Quick Settings tile and start-on-boot are included.

## Build
Every push to `main` builds a signed APK with GitHub Actions and publishes it under Releases.
Needs the repo secret `SRK_SIGNING_PASSWORD` (the same one used by the other SRK apps).

## Credits
Based on [net-merge for Android](https://github.com/net-merge/android) and [net-merge](https://github.com/net-merge/net-merge),
MIT license — see [LICENSE](LICENSE). Rebranded and maintained as SRK Merge.
