# Airgetlam

Airgetlam is the local parser that supplies live game information to Nuadha companions. This repository contains compiled x64 releases and checksums. Source code is private.

## Set up with Nuadha

Open **Settings → Setup → Installation wizard** in Nuadha. Choose where to run Airgetlam.

- **WSL 2** uses Debian on the game PC. This is the simplest setup. Windows 10 22H2 is the minimum target. Windows Home support is still being tested.
- **Hyper-V** uses a separate Linux or Windows guest with a mirrored switch.
- **Separate machine** uses a Linux or Windows computer connected to a network tap or mirrored port.

Use the Linux file `airgetlam` for Debian or another Linux guest. Use `airgetlam.exe` only on the Windows capture guest or separate capture PC. Keep the parser off the Windows game host.

If Nuadha asks for a file, download the matching binary and `SHA256SUMS` from the [same release](https://github.com/Root50199/Airgetlam-Releases/releases/latest). Keep them in one folder and select the binary. Nuadha checks its checksum. Follow the wizard to prepare game data, then confirm that capture is active and your character appears.

## Privacy

Use only connections you have permission to monitor. This build processes traffic locally and disables raw packet recording and the developer inspector. Character names, inventory, and other game history can persist in local databases. Treat databases and backups as private. Keep the Web UI and companion API on a trusted network and restrict access to your own devices.

The release includes no game dump, personal databases, credentials, or recordings.
