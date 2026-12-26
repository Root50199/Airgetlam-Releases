# Airgetlam

Airgetlam is the local parser that supplies live game information to Nuadha companions. This repository contains compiled x64 releases and checksums.

**Downloads** [Windows x64, Linux x64 and WSL 2](https://github.com/Root50199/Airgetlam-Releases/releases/latest)

Windows v0.1.2 was withdrawn after a Microsoft Defender detection. Do not run that Windows build.

## Launch on Windows

**Windows capture requires [Npcap](https://npcap.com/#download).** Install it inside the Windows VM running Airgetlam. If the viewer reports a loading error, install or repair Npcap, close Airgetlam with Ctrl+C and reopen it. Linux and WSL 2 builds do not need Npcap.

In a Windows VM, use a standard account without administrator privileges. Double-click `airgetlam.exe` to start the server and open [the local viewer](http://127.0.0.1:8317). Airgetlam runs as a console application. Keep the console open and press Ctrl+C to stop. Closing the browser leaves the server running. Double-click again to reopen the viewer.

## Set up with Nuadha

Open **Settings → Setup → Installation wizard** in Nuadha. Choose where to run Airgetlam.

- **WSL 2** uses Debian on the game PC. This is the simplest setup. Windows 10 22H2 is the minimum target.
- **Hyper-V** uses a separate Windows or Linux guest with a mirrored switch.
- **Separate machine** uses a Windows or Linux computer connected to a network tap or mirrored port.

Use `airgetlam.exe` for Windows and `airgetlam` for Debian or another Linux guest. Keep the parser off the Windows machine the game is on.

Nuadha setup will guide you through setup and you shouldn't need to manually download anything from this repo.

## Privacy

Use only connections you have permission to monitor. This build processes traffic locally and disables raw packet recording and the developer inspector. Character names, inventory, and other game history can persist in local databases. Treat non-general databases and backups as private. Keep the Web UI and companion API on a trusted network and restrict access to your own devices.

The release includes no game dump, personal databases, credentials, or recordings.

[![Buy me a coffee on Ko-fi](https://img.shields.io/badge/Buy_me_a_coffee-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/root50199)
