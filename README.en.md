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

**[Download for Windows x64](https://github.com/tonyDango/LineThemUp/releases/latest/download/LineupLab-Setup-x64.exe)** · [Releases and checksums](https://github.com/tonyDango/LineThemUp/releases) · [Quark Drive backup installer](https://pan.quark.cn/s/867eb2df480d)

- **System**　64-bit Windows, a Direct3D 11 compatible GPU and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
- **Game**　Install and update VALORANT first. The trainer reads map resources from your local game installation. The international and mainland China clients are supported.

**Current version 2.12.26**. For a new installation, download the Windows x64 installer above and run `LineupLab-Setup-x64.exe`. Each map takes longer to open the first time while the app builds a local cache.

New installations default to **linethemup** on the desktop. The installer offers to move a registered installation from the previous default folder. After an in-app update, the move happens on the next normal exit. Custom paths are kept and existing destination folders are left untouched.

- **2.12.0 and later**　Choose **立即更新** (Update now) in the lower right of the home screen. The Quark backup installer contains 2.12.0, so update in the app after installing.
- **2.11.0 and earlier**　Close the app and use the latest GitHub installer. Select **更新安装** in the original directory to keep your saved lineups and sign-in profile.

Starting with 2.9.9, the first launch after installation or an upgrade from an earlier version switches to **Direct3D 11 at native resolution** and **borderless fullscreen**. Changes you make afterward are saved. If you need a higher frame rate, try Balanced (均衡) in the display settings.

The installer has no Windows code signature. If Windows displays “Unknown publisher,” check the download source and compare the file’s SHA-256 with the checksum on the release page.

## Practice your first lineup

On your first visit to the home screen, sign in or create a free account. To try route planning as a guest, close the sign-in window and select **稍后再说** (Maybe later). Guests can plan three routes.

1. Choose a map and agent. Start training, stand where you want to throw from and press **J** to plan from your current view. The barrier drops when you start picking a target and reappears when you review the starting position.
2. Compare the suggested routes and try one. Look around the starting position, then left-click **下一步** (Next) to restore the precise aim. Press **N** to magnify an aiming reference. Press **V** after release to see where the projectile bounces and lands.
3. Press **R** to retry. During free practice, press **F9** after landing to save a lineup. Open saved lineups with **O**.

Press **CapsLock + Space** to preview a jump throw from the ground. You jump on release. Press **CapsLock + Ctrl** to stay crouched, including on retries. Repeat the same combination to cancel. In a match, settings open on the Training tab. Use Controls to hide the key hints on both sides.

The map and 3D scene show the 15 m suppression radius of KAY/O’s knife. You can now choose from 30 community avatars. Press **Alt + Enter** or **F11** to switch between windowed and borderless fullscreen.

Press **5** to switch between holding the mouse button to draw the bow and setting the charge with the wheel. Hold **Alt** and scroll to zoom the magnifier. Scrolling alone still adjusts bow charge in wheel mode. Set the lens diameter in display settings.

Press **G** to browse the community. Click an ability icon next to the agent’s name and filter by difficulty, tags or number of shots. These are the default bindings.

### Browse and upload lineups

The main image shows where to aim. Choose either thumbnail to see the landing area or the full trajectory. Use the arrow buttons to move between views. Each shot in a two-shot lineup has its own set of images.

Browse other maps while training. The app loads the selected map when you start a trial. New screenshots hide the personal crosshair, arms and equipment. The circle marks the aiming reference. The HUD and previously published images stay intact. Mark the reference, pick the aiming method and add instructions for each shot. The list loads small previews, and full-size images are fetched on demand and cached locally. The popular-lineup overlay reads only marker data for the current map.

### Author profiles and lineup names

Click the author below a lineup to browse their public posts and see total likes and favorites. Profiles use the same filters and sorting as the community. **返回** returns to the previous lineup. Imported posts are grouped by their original byline.

While training, choosing an agent in the community only filters the list. Start a trial to switch agents and maps. A flame marks popular lineups, and pro credits appear in color.

The upload form shows the map separately and removes the default map prefix from the title. To rename one of your published lineups, open **编辑点位资料**.

### Correct a published lineup

Choose the shot you want to change and open **编辑点位资料**. Use **重新圈选** to move the marker on the original image or **重新瞄准试投** to aim again from the same position. Press **R** to retry or **Enter** after landing to review your new throw. Confirm the new images to save. The share code, likes, favorites and other shot stay intact.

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
Check for updates in the lower right of the home screen. Choose **暂不更新** (Later) or **立即更新** (Update now). The app verifies desktop components before restarting. If you are on 2.12.4 or earlier, update before viewing or uploading community images.

**Which release file should I download?**\
Choose the `.exe` under Assets. This repository contains documentation and release artwork. GitHub’s automatic source archives only include those files.

## About

Line Them Up is an independent community project unaffiliated with Riot Games or Tencent Games. VALORANT and related game content belong to their respective owners.
