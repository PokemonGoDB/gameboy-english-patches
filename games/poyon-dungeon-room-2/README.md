# Daikaijuu Monogatari: Poyon's Dungeon Room 2 (Game Boy Color) - AI English translation patch v1.0

**Daikaijuu Monogatari: Poyon no Dungeon Room 2** (大貝獣物語 ポヨンのダンジョンルーム2) is Hudson and Birthday's 2000 sequel to Poyon's Dungeon Room, released only in Japan. The Shell Monster Sage wants to retire, and Poyon, a lazy, food-loving former hero, has to beat the other candidates in the Dragon Stamp Rally: dig through the dungeons of Shelldorado, call on summon beasts in battle and collect the stamps of seven dragons. Two players can link up for MiniMech battles.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The opening: the Sage announces the Dragon Stamp Rally](images/01-village.png)

![The world map, a battle and the item menu](images/02-dungeon.png)

**What's translated**

* The whole script, item, monster, skill and summon beast names, descriptions, menus, status screens, link battles, the world map and the staff roll.
* The title screen, the attack banners, the signs and sound words in the pictures, and the summon beast class labels.
* A new proportional font, so English fits the original windows.
* The passwords and typed riddle answers are now English words, and the game's hints point to them. Upper and lower case both work. The entry grid has no space, so type a two-word answer as one word (GimmeSushi).

**Secrets**

* The ROM holds a debug menu that I found no way to open in normal play. It is translated too.
* An unused "effect test" line and its room and item names are translated. I found no button cheats.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* Independent Claude reviewers checked the English against the Japanese and the patch in an emulator, and their findings were fixed.
* The art, names and wording choices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Daikaijuu Monogatari - Poyon no Dungeon Room 2 (Japan), CRC32 `5E312730`, SHA-1 `e9bc47efd971f2caf9ebe9b4d85516d3813d8247`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `83ABFE70`.
3. Keep the `.gbc` extension. The game runs on Game Boy Color and later only.

**Download:** `poyon-dungeon-room-2-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/poyon-dungeon-room-2-v1.0).

**Known issues**

* Start a new game with the patch. A save made on the Japanese game keeps its Japanese letter codes, so the MiniMech's default name may show up garbled until you rename it.
* The game has not been played from start to finish with the patch. Screens, battles and the script were checked in an emulator by jumping to them.
* Link battles were tested between two emulated Game Boys, not on real hardware.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, built on the game's own text format.
* The ROM is expanded from 2 MB to 4 MB to hold the English text and graphics.

**Changelog**

* **v1.0**: first release.
