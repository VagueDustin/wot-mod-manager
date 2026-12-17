<div align="center">

<img src="art/icon.png" alt="VagueDustin's WoT Mods: a gold shield with a tank on it" width="120">

# VagueDustin's WoT Mods

**I'm VagueDustin, and this installs my World of Tanks mods from one small window, always the latest releases.**

[**Download vaguedustin-wot-mods.exe**](https://github.com/VagueDustin/wot-mod-manager/releases/latest/download/vaguedustin-wot-mods.exe) · Windows 10 and 11 · free

<img src="art/window.png" alt="The VagueDustin's WoT Mods window: six mods and Aslain's Mod Menu with tick boxes, the game folder at the top and the install buttons at the bottom" width="720">

</div>

## What it does

Tick the mods you want and press **Install**, or **Install then close** if that is all you came for. There are no mods inside the download: it fetches the latest release of each one from its GitHub page. Open it again any time, and it updates itself and every mod of mine you have. Each mod has buttons to its WG Mods and GitHub pages.

| Mod | What it is |
|---|---|
| [NextGen Minimap](https://github.com/VagueDustin/wot-nextgen-minimap) | A battle minimap with names and health, last seen positions and live front lines. HD maps are optional |
| [NextGen Reticle](https://github.com/VagueDustin/wot-nextgen-reticle) | An animated crosshair with reload, chance to penetrate and damage rolls on the aim point |
| [NextGen Battle Tracker](https://github.com/VagueDustin/wot-nextgen-battle-tracker) | Both teams' health, the score and every tank by class |
| [Exact Sensitivity](https://github.com/VagueDustin/wot-exact-sensitivity) | Type your mouse sensitivity as a number, with a box that converts Arcade Aim to and from CS2 |
| [Hollow Bell](https://github.com/VagueDustin/wot-hollow-bell) | A crew voice that reacts to your battle |
| [Sergeant Biscuit](https://github.com/VagueDustin/wot-sergeant-biscuit) | My other crew voice: a loud little shiba sergeant |
| [Aslain's Mod Menu](https://github.com/Aslain/modmenu) | Not mine: Aslain made it. The garage window where you change my mods' settings |

- **The right folder, every time.** It reads the version of the game you have now. A `mods` folder for an update that is not out yet does not fool it. After a game update, open it once and your mods move to the new folder.
- **Works with Aslain's Mod Manager.** It also saves your mods in `Aslain_custom_mods`, so the manager's clean install puts them back.
- **The settings window comes along.** The first mod you tick that has settings also ticks Aslain's Mod Menu. Untick it if you don't want it: my mods then run on their defaults. It comes straight from Aslain's own GitHub releases, with the [OpenWG Gameface](https://gitlab.com/openwg/wot.gameface) loader it needs if you don't have one. If you use Aslain's Mod Manager, the app leaves updating the menu to it.
- **Your settings stay.** What you changed in the Mod Menu is kept through every update.
- **Nothing half done.** Each download is checked against its published checksum, and the old version only goes once the new one is in place beside it.

## Questions

**Windows says it protected my PC.**
The exe is not code-signed. Click **More info > Run anyway**.

**It says World of Tanks is running.**
The game holds its mods open. Close it, then press the button again.

**It did not find my game.**
Press **Browse** and pick the folder that has `WorldOfTanks.exe`.

**How do I remove a mod?**
Untick it and press **Remove** or **Remove then close**.

**Why can I only tick one "Spotted callout and icon"?**
Both crew voices replace the same game files for it, so the game can only load one.

**Can I still use the separate installers?**
Yes. This app picks up whatever they installed.

## Privacy

The app collects nothing and has no account, analytics or ads. It reads your game folder to see which of these mods are there. It contacts `api.github.com` and `github.com` to look up and download releases, and `gitlab.com` only when the Mod Menu needs its loader. The WG Mods and GitHub buttons open a page in your browser. GitHub, and GitLab for the loader, see your IP address, as GitHub does when you open this page: see [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Questions: contact@vaguedustin.com.

---

<div align="center"><sub>Fan made. Not affiliated with or endorsed by Wargaming. World of Tanks is a trademark of Wargaming.<br>
Provided by VagueDustin Enterprises™ · © 2026 VagueDustin. All rights reserved.</sub></div>
