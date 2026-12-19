# Recap releases

Installers for **Recap**, a post-game League of Legends review and coaching app for Windows.

This repository holds **releases only** (no source code). Recap checks the
[latest release](https://github.com/RedWins7/Recap-Releases/releases/latest) here to offer updates.

## Install or update

- **Recap 1.9 or newer** updates itself: when a new version is out, a bar in the app offers **Update now**.
  Nothing installs without your click.
- **First install, or an older Recap:** open the [latest release](https://github.com/RedWins7/Recap-Releases/releases/latest),
  download `Recap-Setup-<version>-build<N>.exe` and run it. Administrator rights are not needed.

Your games, reviews, settings and API key are kept when you update (they live in `%LOCALAPPDATA%\Recap`).

## Checking a download

Every installer has a matching `.sha256` file. The app compares the two before installing. To check by hand
in PowerShell:

```powershell
(Get-FileHash .\Recap-Setup-1.9.0-build20.exe -Algorithm SHA256).Hash
```

The result should match the text in the `.sha256` file (letter case doesn't matter).

---

Recap isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially
involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or
registered trademarks of Riot Games, Inc.
