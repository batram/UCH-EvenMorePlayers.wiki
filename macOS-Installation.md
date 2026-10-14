## Installation

**1. Install Rosetta 2** (Macs with an Apple chip, M1 or newer)

Open the **Terminal** app and run:
```
softwareupdate --install-rosetta
```

**2. Open the game folder**

In Steam, right-click **Ultimate Chicken Horse** → **Manage** → **Browse local files**.

**3. Install BepInEx**

Download `BepInEx_macos_universal_5.4.23.5.zip` from the [BepInEx releases](https://github.com/BepInEx/BepInEx/releases), unzip it and copy everything inside into the game folder.

**4. Replace `run_bepinex.sh`**

Open the [run_bepinex.sh for Ultimate Chicken Horse](https://gist.github.com/batram/0c4c816bd660a3e068e5631b07f39505) page, click **Download ZIP** and unzip it. Copy `run_bepinex.sh` into the game folder and choose **Replace**.

**5. Install Even More Players**

Download `MorePlayersMod-x.x.x.zip` from the [releases](https://github.com/batram/UCH-EvenMorePlayers/releases) and unzip it. Copy the `MorePlayersMod` folder (inside `BepInEx/plugins`) into the `BepInEx` folder of the game, in a folder named `plugins`. Create the `plugins` folder if it doesn't exist.

**6. Set the launch options**

In Steam, right-click **Ultimate Chicken Horse** → **Properties…**

<img width="338" height="222" alt="steam-properties" src="https://github.com/user-attachments/assets/dd545a99-cc8b-486c-ba84-6e6c5feec006" />

Under **Launch Options**, enter:
```
/bin/sh run_bepinex.sh %command%
```

<img width="914" height="669" alt="steam-launch-options" src="https://github.com/user-attachments/assets/43ee4d1d-038f-431e-b164-33aa4b97fdfd" />

**7. Play**

Start the game from Steam. Online play now has a **More** button.

To play without mods, clear the launch options.

## Common errors

**OS Error 260**

<img width="488" height="237" alt="os-error-260" src="https://github.com/user-attachments/assets/f34f2c4d-482c-41bb-ae14-bc7191952780" />

The launch options are wrong. Enter exactly `/bin/sh run_bepinex.sh %command%`.

**OS Error 257** / "You do not have permission to open the document run_bepinex.sh"

<img width="717" height="290" alt="os-error-257" src="https://github.com/user-attachments/assets/f86de1e0-7c95-48f2-b828-a33fda6a77ed" />

This mostly happened with the old full-path launch option and shouldn't happen with `/bin/sh run_bepinex.sh %command%`.

If it does: in the **Terminal**, type `chmod u+r ` (with a space at the end), drag `run_bepinex.sh` from the game folder into the Terminal window and press Return.

**"libdoorstop.dylib" Not Opened** / "Apple could not verify libdoorstop.dylib is free of malware"

<img width="318" height="341" alt="libdoorstop-not-opened" src="https://github.com/user-attachments/assets/ff8d1681-7c8a-4b31-adda-322c417459dc" />

Click **Done**, not Move to Trash. You are likely using the default `run_bepinex.sh` file. Check that you downloaded the correct `run_bepinex.sh` replacement (step 4): https://gist.github.com/batram/0c4c816bd660a3e068e5631b07f39505

If you want to use the default `run_bepinex.sh` file, you can unquarantine `libdoorstop.dylib` with `xattr -d com.apple.quarantine "libdoorstop.dylib"` in the terminal.

**OS Error 0** / "Bad CPU type in executable"

Rosetta is missing, e.g. after a macOS update. Repeat step 1.
```
softwareupdate --install-rosetta
```

**No More button**

Check steps 4–6 and start the game from Steam.

**The mouse cursor stays visible over the game**

Click outside the game and back into it, or restart the game.

## Barnyard mod manager

[Barnyard](https://github.com/grcarette/Barnyard-Mod-Loader) installs and updates mods. Steps 1–4 and 6 above are still needed.

1. Download `Barnyard-vX.X.X-osx-arm64.tar.gz` (Intel Macs: `osx-x64`) from the [Barnyard releases](https://github.com/grcarette/Barnyard-Mod-Loader/releases/latest) and unzip it.
2. Open the **Terminal**, type `cd ` (with a space at the end), drag the Barnyard folder into the Terminal window and press Return.
3. Run:
```
xattr -d com.apple.quarantine Barnyard
xattr -d com.apple.quarantine libAvaloniaNative.dylib
xattr -d com.apple.quarantine libHarfBuzzSharp.dylib
xattr -d com.apple.quarantine libSkiaSharp.dylib
chmod u+x Barnyard
./Barnyard
```

<img width="624" height="429" alt="barnyard-terminal" src="https://github.com/user-attachments/assets/8c27c9be-2f83-423e-b8dc-a080f319698f" />

Steps 2 and 3 are needed once per download. Afterwards, open Barnyard by repeating step 2 and running `./Barnyard`.

## Help
Ask in the [UCH Mods discord](https://discord.gg/DACBGXVww7).


Tested on:
MacBook M4 (Apple Silicon), macOS 27, BepInEx 5.4.23.5
