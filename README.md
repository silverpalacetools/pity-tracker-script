# Silver Palace Tools — Gacha Tracker Scripts

Official documentation entry point for the **Silver Palace Tools** gacha history (Revelation Records) import scripts.

The script sources are not mirrored in this repository. All script versions, localized execution commands, and tracker features are served directly from:

- **Tracker Page:** https://silverpalacetools.com/tracker
- **Beta 1 Script (1-run, no proxy):** `https://silverpalacetools.com/tracker/import/import-tracker.beta1.ps1`
- **Standard Script (local proxy capture):** `https://silverpalacetools.com/tracker/import/import-tracker.ps1`

## Script Variants

### 1. `import-tracker.beta1.ps1` (Beta 1 — Direct Session Read)

Reads the local Silver Palace login session on disk and fetches history tokens for all 5 banners in a single run without network interception.

- **Local Data Read:** Reads `HeSDKGlobal/Data` on disk and the launcher `DeviceUDID` from the Windows Registry.
- **No Proxy / No Certificate:** Does not install temporary certificates, modify system proxy settings, or read game process memory.
- **Direct Auth Flow:** Your local login session is encrypted and sent directly to the official game hosts (`login.elementagames.com` and `pd-release-<region>-gacha.silverpalacegame.com`) to request banner history tokens. Credentials are never transmitted to Silver Palace Tools or any third party.
- **Parameters:**
  - `-GameDir "<path>"`: Specify the Silver Palace installation folder manually if auto-detection fails.
  - `-ServerId "<id>"`: Specify the target server ID directly.
  - `-NoVerify`: Skip token verification requests against the gacha host.

### 2. `import-tracker.ps1` (Standard — Local Proxy Capture)

Captures gacha history tokens via a temporary loopback HTTPS proxy while you open the in-game gacha history.

- **Mechanism:** Starts a local `SpGachaProxy` on `127.0.0.1` with a temporary self-signed certificate (`SilverPalace Tracker Temp`) to intercept requests to the gacha host (`/server/index.php/gacha/get_list`).
- **Automatic Cleanup:** Restores Windows Internet Settings (`HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings`) and removes the temporary certificate upon exit.
- **Parameters:**
  - `-TimeoutSec <seconds>`: Auto-stop timeout.
  - `-NoVerify`: Skip token verification requests.
  - `-NoRootInstall`: Do not install the temporary certificate into the Windows root store.

## Usage

Full instructions and language-specific commands are provided on https://silverpalacetools.com/tracker.

```powershell
# Beta 1 (recommended, no proxy/certificate)
iwr -useb "https://silverpalacetools.com/tracker/import/import-tracker.beta1.ps1" | iex

# Standard (local proxy capture)
iwr -useb "https://silverpalacetools.com/tracker/import/import-tracker.ps1" | iex
```

Both scripts copy the resulting import payload (`<roleId>|<worldId>|<poolId>:<token>...`) to the clipboard for pasting into the Gacha Tracker web interface.

## License & Copyright

- **SPDX-License-Identifier:** `AGPL-3.0-only`
- **Copyright:** Copyright (C) 2026 Silver Palace Tools — https://silverpalacetools.com

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU Affero General Public License version 3** as published by the Free Software Foundation. See https://www.gnu.org/licenses/agpl-3.0.html for the full license text.

### Attribution (AGPL-3.0 Section 7(b))

When copying, modifying, or redistributing these scripts in whole or in part:

1. You must keep the copyright notice intact and credit the source: `"Silver Palace Tools - https://silverpalacetools.com"`.
2. Modified versions must be clearly marked as modified.
3. The source code of modified versions must be released under the same `AGPL-3.0` license, including when the software is only offered to users over a network.

## Disclaimer

This project is an independent community utility for Silver Palace and is not affiliated with or endorsed by the game's developers or publishers.