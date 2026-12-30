<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-en-dark.png">
    <img alt="Line Them Up · VALORANT lineup trainer" src=".github/assets/banner-en-light.png" width="860">
  </picture>
</p>

# Line Them Up — 精确制导

[简体中文](README.md) | **English**

Line Them Up is a VALORANT lineup trainer for Windows. Pick a starting position and a target on any of 13 maps, compare flight times and margins for error, then try a throw in first person. For a two-shot lineup, follow the ground markers to the second position and practice both shots in sequence.

## Install

**[Download for Windows x64](https://github.com/tonyDango/LineThemUp/releases/latest/download/LineupLab-Setup-x64.exe)** · [Releases and checksums](https://github.com/tonyDango/LineThemUp/releases) · [Quark Drive](https://pan.quark.cn/s/03f2485ed4e2)

- **System**　64-bit Windows, a Direct3D 11 compatible GPU and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
- **Game**　Install and update VALORANT first. The trainer reads map resources from your local game installation. The international and mainland China clients are supported.

Run `LineupLab-Setup-x64.exe` and choose an installation directory. To upgrade, close the app and run the installer again in the same directory. Your local lineups and sign-in profile are preserved.

Starting with 2.9.9, the first launch after installation or an upgrade from an earlier version switches to **Direct3D 11 at native resolution** and **borderless fullscreen**. Changes you make afterward are saved. If you need a higher frame rate, try Balanced (均衡) in the display settings.

The installer has no Windows code signature. If Windows displays “Unknown publisher,” check the download source and compare the file’s SHA-256 with the checksum on the release page.

## Practice your first lineup

1. Choose a map and agent. Start training, stand where you want to throw from and press **J** to pick a target.
2. Compare the suggested routes and try one. Press **N** to magnify an aiming reference. Press **V** after release to see where the projectile bounces and lands.
3. Press **R** to retry. During free practice, press **F9** after landing to save a lineup. Open saved lineups with **O**.

Press **G** to browse the community. Click an ability icon next to the agent’s name and filter by difficulty, tags or number of shots. These are the default bindings.

### Share a pro lineup

Turn on **职业点位** when uploading and enter the team and player ID. The app adds a fixed `【Team Player】` prefix and the **职业同款** tag. To correct either field on a published lineup, open your post and choose **编辑点位资料 → 编辑选手 ID**.

Contributors supply the player attribution. A `+2` on the thumbnail means two more featured tags are visible in the lineup details.

### Support the developer

If the trainer helped you learn a lineup, you can support the developer through **投喂作者** in the top right of the home screen.

## Feedback

Use [GitHub Issues](https://github.com/tonyDango/LineThemUp/issues) for suggestions and bug reports. When reporting a missed landing, include the app version, map, agent, ability and steps to reproduce. Screenshots of your starting position and aiming reference help.

Remove personal information from public posts. To attach a local lineup privately, use **上报 Bug** in the app. Only the developer can view those reports.

## FAQ

**Do I need an account?**\
You can practice and save lineups locally while offline. Sign in to browse community posts, upload a lineup or sync favorites.

**What if a map fails to load?**\
Update VALORANT, then click the folder in the bottom right of the home screen to check your region and game directory.

**How do I match the game’s aspect ratio?**\
Match your in-game resolution and scaling mode. On a 16:10 display, select a 16:9 resolution and choose Fit (适应) to keep the black bars above and below the picture.

**How do I update?**\
Check for updates in the bottom right of the home screen. Compatible updates apply in the app. If the update needs new desktop components, download the latest installer.

**Which release file should I download?**\
Choose the `.exe` under Assets. This repository contains documentation and release artwork. GitHub’s automatic source archives only include those files.

## About

Line Them Up is an independent community project unaffiliated with Riot Games or Tencent Games. VALORANT and related game content belong to their respective owners.
