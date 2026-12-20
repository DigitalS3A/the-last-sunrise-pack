# The Last Sunrise

A Minecraft modpack for NeoForge 21.1.265 on Minecraft 1.21.1. Tend a Vesper Ray, build a workshop and bring light back to a sunless world.

This repository is the pack's download list. A small updater reads `pack.toml` each time the game starts and fetches only what changed, so nobody has to swap files by hand.

## Install with Prism Launcher

1. Create an instance with Minecraft 1.21.1 and NeoForge 21.1.265, and give it 6 GB of memory.
2. Download `packwiz-installer-bootstrap.jar` from the [packwiz project](https://github.com/packwiz/packwiz-installer-bootstrap/releases) and put it in the instance's `minecraft` folder.
3. In the instance's Settings, under Custom commands, set the pre-launch command to:

   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/DigitalS3A/the-last-sunrise-pack/main/pack.toml
   ```

4. Press Launch. The first start downloads about 145 MB. Later starts download only what changed.

Your own key bindings and settings in `options.txt` are kept across updates.

## What is in here

- `pack.toml` and `index.toml`: the list of files and their checksums.
- `mods/*.pw.toml`: one small file per mod, pointing at that mod's own download on Modrinth or the FTB Maven. No third-party mod file is stored here.
- `mods/sunrise-molds.jar`, `mods/sunrise-pressure.jar` and, on the releases page, `lastsunrise-dev.jar`: the pack's own mods.
- `config/`: the pack's settings and its quest book.

## Licence

The Last Sunrise mods, art, sounds, quests and text are the pack authors' own work. All rights reserved. Every other mod belongs to its authors and is downloaded from where they publish it, under their licence.
