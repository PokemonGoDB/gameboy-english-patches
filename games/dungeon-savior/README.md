# Dungeon Savior (ダンジョンセイバー) — English v1.0.1

[Download the BPS patch](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/dungeon-savior-v1.0.1/dungeon-savior-en-1.0.1.bps) · [Release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/dungeon-savior-v1.0.1)

Choose one of 12 Guardians and defend your dungeon in J-Wing’s Game Boy Color strategy RPG. This English patch covers the story, all six paired endings, menus, battle text, graphics, and the Archive. Press **A** to advance through longer Archive entries before the Print prompt.

### Applying the patch

1. Back up your save and make a copy of your Japanese Dungeon Savior ROM (4 MiB, CRC32 `2BCB5F78`).
2. Apply `dungeon-savior-en-1.0.1.bps` to the copy with [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or another BPS patcher.
3. Check that the English ROM has CRC32 `183AEDA2`. Only the patch is included.

### Changes in 1.0.1

- The Guardian’s line after you name a unit no longer writes over the letter grid, and the name no longer shows under it.
- Part descriptions in the dungeon editor now fit their one-line box.
- The missing top-left corner of the blue text box is back.
- Long win and loss lines after battles now show in full instead of being cut off.

Apply 1.0.1 to a clean Japanese ROM, not to a ROM already patched with 1.0. Keep your save file.

### Hidden opening

**Be careful with the D-pad. Up + Select + B + A erases all saves without confirmation.**

To see the translated secret opening, hold **Down + Select + B + A** during the J-Wing logo until it fades out. Press **Start** to skip the slideshow.

### Translation and testing

Gemini translated the game, and Codex reviewed and corrected the English text and rendering. The project owner made the naming and editorial decisions. This is an AI-assisted hobby translation. Please don’t repost it on ROM hacking sites.

Emulator testing used debugger shortcuts to reach the endings with all 12 Guardians and checked all 1,009 Archive pages. Some names and commands are abbreviated to fit the original menus. Testing did not include uninterrupted campaigns, completed multiplayer matches or trades, or physical accessories.
