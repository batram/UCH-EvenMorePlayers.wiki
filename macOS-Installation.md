How to install BepInEx and Even More Players for Ultimate Chicken Horse on macOS.

Tested on a MacBook with an M4 chip (Apple Silicon) and macOS 27, using BepInEx 5.4.23.5 and the Steam version of the game.

**Why macOS needs extra steps:** BepInEx 5 can only patch the game when it runs as Intel (x86_64) code. On Apple Silicon Macs the game has to run under Rosetta 2. The `run_bepinex.sh` script that ships with BepInEx starts the game as native Apple Silicon code, which loads BepInEx but no mods. Use the [custom `run_bepinex.sh`](https://gist.github.com/batram/0c4c816bd660a3e068e5631b07f39505) from this page instead. It also keeps the Steam overlay (Shift+Tab, friend invites) working.

Contents:
- [Manual installation](#manual-installation)
- [Turning mods off](#turning-mods-off)
- [Common errors and fixes](#common-errors-and-fixes)
- [Barnyard mod manager](#barnyard-mod-manager)

## Manual installation

### 1. Install Rosetta 2 (Apple Silicon Macs only)
Open the Terminal app and run:
```
softwareupdate --install-rosetta
```
If Rosetta is already installed, this does no harm. Intel Macs don't need it.

### 2. Open the game folder
In Steam, right-click **Ultimate Chicken Horse** → **Manage** → **Browse local files**.
A Finder window opens. This is the game folder, the one containing `UltimateChickenHorse.app`. Usually it is:
```
/Users/<your username>/Library/Application Support/Steam/steamapps/common/Ultimate Chicken Horse
```

### 3. Install BepInEx 5
1. Download `BepInEx_macos_universal_5.4.23.5.zip` (or a newer BepInEx **5** `macos` zip) from the [BepInEx releases](https://github.com/BepInEx/BepInEx/releases).
2. Unzip it. Safari usually does this for you.
3. Copy **everything inside** the unzipped folder into the game folder: the `BepInEx` folder, `libdoorstop.dylib`, `run_bepinex.sh` and `changelog.txt`. They go next to `UltimateChickenHorse.app`.

### 4. Replace `run_bepinex.sh` with the custom version
Get the custom script from the gist: [run_bepinex.sh for Ultimate Chicken Horse on macOS](https://gist.github.com/batram/0c4c816bd660a3e068e5631b07f39505).

The easiest way is the Terminal. In the Finder window from step 2, right-click the folder name in the path bar at the bottom and choose **New Terminal at Folder**. If the path bar is hidden, turn it on with **View** → **Show Path Bar**.

<!-- image: finder-new-terminal.png -->

Then run this in the Terminal window. It downloads the script and replaces the old one:
```
curl -L -o run_bepinex.sh https://gist.githubusercontent.com/batram/0c4c816bd660a3e068e5631b07f39505/raw/run_bepinex.sh
```

Or, without the Terminal: open the gist, click **Raw**, save the page as `run_bepinex.sh` (File → Save As…, format "Page Source") and move it into the game folder, replacing the old file.

The custom script, compared to the BepInEx one:
- runs the game under Rosetta, so mods load on Apple Silicon
- keeps the Steam overlay working
- removes the macOS download quarantine flag from `libdoorstop.dylib`, so Gatekeeper doesn't block it
- is preset for Ultimate Chicken Horse

It doesn't need to be made executable (`chmod`) when you use the launch option below.

### 5. Install Even More Players
1. Download the latest `MorePlayersMod-x.x.x.zip` from the [Even More Players releases](https://github.com/batram/UCH-EvenMorePlayers/releases).
2. Unzip it. Inside is `BepInEx/plugins/MorePlayersMod`.
3. Copy the `MorePlayersMod` folder into `BepInEx/plugins` in the game folder. Create the `plugins` folder if it doesn't exist yet.

> Don't drag the whole `BepInEx` folder from the mod zip onto the one in the game folder. When Finder asks, **Replace** deletes the BepInEx folder that's already there, including BepInEx itself.

### 6. Set the Steam launch options
In Steam, right-click **Ultimate Chicken Horse** → **Properties…**

<!-- image: steam-properties.png -->

Under **General** → **Launch Options**, enter exactly:
```
/bin/sh run_bepinex.sh %command%
```

<!-- image: steam-launch-options.png -->

This works for every user and library location. Steam starts the game from the game folder, and `/bin/sh` finds `run_bepinex.sh` there.

Older guides put the full path to the script here instead, e.g. `"/Users/<you>/Library/Application Support/Steam/steamapps/common/Ultimate Chicken Horse/run_bepinex.sh" %command%`. That still works, but the script then also has to be executable. Short forms like `./run_bepinex.sh %command%` do **not** work on macOS (OS Error 260).

### 7. Start the game from Steam
Press **Play** in Steam. To check that the mod works, go to online play: Even More Players adds a **More** button there.

If something goes wrong, see [Common errors and fixes](#common-errors-and-fixes).

## Turning mods off
Clear the launch options in Steam (Properties… → General → Launch Options) and start the game. Put the launch option back to turn mods on again.

## Common errors and fixes

### OS Error 260: "Failed to start process for this game"
<!-- image: os-error-260.png -->

Steam can't find the program named in the launch options.
- Use exactly `/bin/sh run_bepinex.sh %command%` (see [step 6](#6-set-the-steam-launch-options)). Forms like `./run_bepinex.sh %command%` or `run_bepinex.sh %command%` never work on macOS. Steam on macOS needs an absolute path for the first word and looks for relative paths in its own folder, not in the game folder.
- If you use the full-path form, check the path for typos and keep the quotes around it.
- Make sure `run_bepinex.sh` is in the game folder, next to `UltimateChickenHorse.app`.

### OS Error 257 / "You do not have permission to open the document run_bepinex.sh"
<!-- image: os-error-257.png -->

The script's file permissions are wrong, so Steam isn't allowed to read or run it. Open a Terminal in the game folder ([step 4](#4-replace-run_bepinexsh-with-the-custom-version)) and run:
```
chmod u+rx run_bepinex.sh
```

### OS Error 0, or "arch: posix_spawnp: ... Bad CPU type in executable"
Rosetta 2 is missing or broken. This was seen after updating to macOS 27.0.1. Reinstall it:
```
softwareupdate --install-rosetta
```

### The game starts but there are no mods (no More button)
- Check that the launch options are set ([step 6](#6-set-the-steam-launch-options)) and that you start the game from Steam.
- Make sure you replaced `run_bepinex.sh` with the [custom version](#4-replace-run_bepinexsh-with-the-custom-version). The script that comes with BepInEx starts the game as native Apple Silicon code, where BepInEx 5 can't load mods.
- If you edited the custom script, `force_x86_64` must stay `"1"`.
- Check `BepInEx/LogOutput.log` in the game folder. Its date should match your last game start, and it should list `Loading [EvenMorePlayers ...]`. If it's old or missing, BepInEx didn't start. Look for `preloader_*.log` files in `UltimateChickenHorse.app/Contents/MacOS` (right-click the app → **Show Package Contents**). They contain the error.
- Check that the mod is at `BepInEx/plugins/MorePlayersMod/MorePlayersMod.dll`.

### "libdoorstop.dylib" can't be opened because Apple cannot check it for malicious software
The custom script removes the quarantine flag automatically. If the message still appears, open a Terminal in the game folder and run:
```
xattr -d com.apple.quarantine libdoorstop.dylib
```
Or allow it in **System Settings** → **Privacy & Security** → **Open Anyway**.

### Steam overlay (Shift+Tab) or friend invites don't work
Use the [custom `run_bepinex.sh`](#4-replace-run_bepinexsh-with-the-custom-version). With the BepInEx default script, macOS strips the overlay from the game when it starts.

### The mouse cursor isn't captured (a second, normal cursor stays visible over the game)
This sometimes happens when you click on another app or desktop while the game is starting and switching to its fullscreen desktop.
- Switch away from the game and back (Cmd+Tab twice, or click outside and back into the game). The cursor is captured again.
- If that doesn't help, restart the game, and avoid clicking elsewhere while it starts.

## Barnyard mod manager
[Barnyard](https://github.com/grcarette/Barnyard-Mod-Loader) is a mod manager for Ultimate Chicken Horse. It can install and update mods and start the game. You still need BepInEx, the custom `run_bepinex.sh` and the Steam launch options from the [manual installation](#manual-installation).

1. Download the latest macOS build from the [Barnyard releases](https://github.com/grcarette/Barnyard-Mod-Loader/releases/latest): `Barnyard-vX.X.X-osx-arm64.tar.gz` for Apple Silicon, `...-osx-x64.tar.gz` for Intel Macs.
2. Extract it and open the extracted folder in Finder.
3. Open a Terminal in that folder: right-click the folder name in the path bar → **New Terminal at Folder** (see [step 4](#4-replace-run_bepinexsh-with-the-custom-version)).
4. Run these commands. They remove the download quarantine (needed once, after each download) and start Barnyard:
```
xattr -d com.apple.quarantine Barnyard
xattr -d com.apple.quarantine libAvaloniaNative.dylib
xattr -d com.apple.quarantine libHarfBuzzSharp.dylib
xattr -d com.apple.quarantine libSkiaSharp.dylib

chmod u+x Barnyard
./Barnyard
```

<!-- image: barnyard-terminal.png -->

Barnyard should show **Game found** and **BepInEx installed**. You can then start the game from Steam or with Barnyard's **Launch game** button.

## Help
Questions or problems: join the [UCH Mods discord](https://discord.gg/DACBGXVww7).
