# SimpliPrint releases

Binary releases for **SimpliPrint**, the SimpliServ desktop print daemon.

The source code lives in a private repository. This repository exists only to host signed (or, for now, unsigned) installer binaries published by CI.

## Downloads

- **Latest version**: see the [Releases](https://github.com/LMConnect/simpliprint-releases/releases/latest) page.
- **From the SimpliServ web app**: Settings → Print service.

Each release publishes:

- `simpliprint-<version>-x86_64.exe` / `-aarch64.exe` — Windows
- `simpliprint-<version>-x86_64.pkg` / `.dmg`, `-arm64.pkg` / `.dmg` — macOS
- `simpliprint-<version>-x86_64.run` / `-aarch64.run` / `-riscv64.run` — Linux
- `latest.json` — machine-readable manifest used by the web app
- `SHA256SUMS` — verify downloads with `shasum -a 256 -c SHA256SUMS`

## Unsigned warning

Until code-signing certificates are provisioned, installers are not signed:

- **macOS** — right-click the installer, choose *Open*, then confirm.
- **Windows** — click *More info* → *Run anyway* in the SmartScreen dialog.

## Support

Issues and feature requests: contact your SimpliServ administrator or email support@simpliserv.com.

## License

SimpliPrint is a fork of [QZ Tray](https://github.com/qzind/tray) (LGPL-2.1). See the binary `LICENSE.txt` bundled with each installer.
