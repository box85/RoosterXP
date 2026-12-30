# RoosterXP

[![Windows installer downloads across all releases](https://img.shields.io/github/downloads/box85/RoosterXP/RoosterXPSetup.exe?displayAssetName=false&label=Installer%20downloads&color=1469a6)](https://github.com/box85/RoosterXP/releases)
[![Standalone addon downloads across all releases](https://img.shields.io/github/downloads/box85/RoosterXP/RoosterXP-Addon.zip?displayAssetName=false&label=Addon%20downloads&color=7053b5)](https://github.com/box85/RoosterXP/releases)
[![Combined downloads for the latest release](https://img.shields.io/github/downloads/box85/RoosterXP/latest/total?displayAssetName=false&label=Latest%20release%20downloads&color=036777)](https://github.com/box85/RoosterXP/releases/latest)

Track rested experience and profession cooldowns across WoW Forever characters in a Windows HUD.

## [⬇ Download RoosterXP for Windows (.exe)](https://github.com/box85/RoosterXP/releases/latest/download/RoosterXPSetup.exe)

**RoosterXP 1.6.0 for 64-bit Windows 10 and 11** includes the desktop HUD and both WoW addons.

### Updating from 1.5

1. Close WoW. In the 1.5 HUD, click **Check for updates**, then **Update available**. Accept the verified update to open setup.
2. Install RoosterXP and use the new **RoosterXP 1.6** shortcut. Setup leaves the old 1.5 shortcut and app available for rollback.
3. In the new HUD, approve the addon update. If prompted, select your `_forever_` folder. If you need to change it later, open **Options**.

The 1.5 updater needs Git for Windows. If you don’t have Git, use the installer link above. Version 1.6 checks for signed updates directly every 20 minutes by default. You can turn off automatic checks in **Options**.

### First sync

1. For a fresh install, close WoW, run **RoosterXPSetup.exe** and approve installation of both addons in the HUD.
2. Start WoW Forever. Check that **RoosterXP** and **RoosterXP | Cooldowns** are enabled under **AddOns**.
3. Log in to a character and open the professions you want to track. **Log out of that character to the character selection screen** to populate the HUD. Repeat for each alt. You can stay signed in to WoW. Typing `/reload` also saves a reading.

### Using the roster

Click a ruleset and faction heading to collapse or expand a group. Click a character for details, then click again to close. Leveling characters show rested experience and a progress bar. Level 60 characters stay visible for cooldowns without a rested bar.

**All**, **Ready** and **Running** count characters. Characters with a mix of timers can appear in both filtered views. Open a character to review a pulsing **READY** badge. Some cooldowns need a first use before they can be tracked.

Offline rested experience is an estimate. **Pin 7d** tracks time since a saved reading. The timer alone doesn’t establish whether the server stops granting rest after seven days.

### [⬇ Download both addons only (.zip)](https://github.com/box85/RoosterXP/releases/latest/download/RoosterXP-Addon.zip)

With WoW closed, extract **RoosterRest** and **RoosterCooldowns** directly into `World of Warcraft\_forever_\Interface\AddOns`. Keep both folder names. Check for `RoosterRest\RoosterRest.toc` and `RoosterCooldowns\RoosterCooldowns.toc` there. Restart WoW and use `/rooster` for rested experience or `/roostercd me` for cooldowns.
