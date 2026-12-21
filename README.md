# Warhammer 40k Space Marine 2 - EAC Bypass guide
## Introduction
Usually, games that can be played offline can be started without AntiCheat and EasyAntiCheat supports this as well.    
It's up to the developers to add extra checks for whether EasyAntiCheat is running.
When Space Marine 2 starts, it checks if EAC is running and whether certain files were modified (hash comparison).    
If it finds modifications, it goes into **modded files** mode.  
Another check is for mods: if the game finds files in the *mods* directory, it goes into **mods detected** mode.
## Description
My EAC Bypass **v2** now patches **both** detection checks: the **modded files** detection and the **mods detected** detection.  
This allows you to start the game without EAC and with mods installed, while still playing online **Campaign** or **private PvE** games without losing progress.  
During this time you can cheat as you like.  

> **v1** only patched the **modded files** check, so installing mods still put the game into **mods detected** mode.  
> **v2** also patches the **mods detected** check, so mods no longer trigger that mode either.  
> **v3** reworked the launcher to act as patcher as well. (single exe)

According to the latest information, it seems like it's possible to play with friends if all have the Bypass installed and start the game without EAC.  
But I haven't tested it myself.

## How to install
### Steam
1. Download **SM2-EAC-Launcher_v(x.y.z)_Steam.zip** archive from latest [release](https://github.com/igromanru/SM2-EAC-Bypass-Doc/releases).
2. Extract the archive somewhere and copy and replace **Warhammer 40000 Space Marine 2.exe** in the game's installation directory with the downloaded one.   
   Default path: `C:\Program Files (x86)\Steam\steamapps\common\Space Marine 2\`  

### Xbox / Gamepass
1. Download **SM2-EAC-Launcher_v(x.y.z)_Xbox.zip** archive from latest [release](https://github.com/igromanru/SM2-EAC-Bypass-Doc/releases).
2. In the game's installation directory, rename the **start_protected_game.exe** to **start_protected_game_.exe**   
Common path: `C:\XboxGames\Warhammer 40,000- Space Marine 2\`  
3. Extract the archive somewhere and copy my launcher **start_protected_game.exe** into the game's installation directory.   

### Hint
You will have to reinstall the launcher after each game update!

## How to use
1. Launch the game as usual over the platform you use or shortcut. 
2. A MessageBox should appear. Select one:  
   **Yes** - Will start the game normally, with EAC and you will be able to play online  

   **No** - Will start the Patcher and the game without EAC

   **Cancel** - Will cancel the start

   ![MsgBox](./Resources/images/MsgBox.png)
3. Choose **No** to start without EAC and patch the game.  
4. Done. You can use Cheat Engine, [WeMod](https://www.wemod.com/cheats/warhammer-40000-space-marine-2-trainers), other cheating tools and mods, but don't try to join public games or PvP, you will be kicked out.  

## Troubleshooting
### What to do if the game detects "modded files" when starting with EAC
Right-click on the game in Steam, choose `Properties...`, open the `Installed Files` tab and execute **Verify integrity of the game files**.  
![Verify integrity](./Resources/images/verify_integrity.png)  

*If you're not on Steam, use Google to find out how to verify the file integrity there.*  
Then, even while it's running, open `/(game directory)/EasyAntiCheat/` directory and delete the `Settings.bak`, if it exists.  
After the integrity check is done, reinstall the EAC Launcher and Patcher.

### The Launcher doesn't work after game update
After each game update, you have to replace the original **Warhammer 40000 Space Marine 2.exe** with the Launcher.
See [How to use](#how-to-use) section above.

## Cheat Engine Guide
I was planning to write a guide on what is possible to do with Cheat Engine in the game, but I lost the interest in the game before that.  
For now, I have made Custom Types and a series of video tutorials for a few things.  
Credits go to people in the [Warhammer 40,000: Space Marine 2 Trainer Thread](https://fearlessrevolution.com/viewtopic.php?f=5&t=31139) who found out how to find values easily in the game with group-search and [doobiedoo](https://fearlessrevolution.com/memberlist.php?mode=viewprofile&u=63962) who contributed, bundled the information and keeps the thread alive for new players.  
**Disclaimer 05.12.2026:** The guides might be slightly outdated now. I haven't touched the game itself for a long time.

### Custom Types
**SM2 Default Type** for values that are stored as `value * 8 + 1`.  
**SM2 Non-Zero Type** for `(value - 1) * 8 + 1`.  
https://gist.github.com/igromanru/722acaf7c94dd4ca83f0d86c5490dded

### Video Tutorials
- [How to install and use custom types](https://www.youtube.com/watch?v=XJwlXrdPnzM)  
- [Currencies group search](https://www.youtube.com/watch?v=4hM799UBrA0)
- [Weapon Exp and Mastery Points group search](https://www.youtube.com/watch?v=3ru4vzSkQi8)
- [Class Level, Prestige and Experience group-search](https://www.youtube.com/watch?v=rpHXMpDjk00)