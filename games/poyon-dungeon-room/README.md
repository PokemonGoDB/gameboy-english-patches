# Daikaijuu Monogatari: Poyon's Dungeon Room (Game Boy Color) - AI English translation patch v1.0

**Daikaijuu Monogatari: Poyon no Dungeon Room** (大貝獣物語 ポヨンのダンジョンルーム) is Hudson and Birthday's 1999 dungeon-digging RPG for the Game Boy Color, released only in Japan. Poyon, a lazy, food-loving shell monster and former hero, flunks his promotion match and has to collect seven Dragon Stamps from the ruins of Shelldorado, digging through the floors and calling on summon beasts in battle. It also runs on the original Game Boy and on Super Game Boy, and two players can link up.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The sage, the Item Depot and the friends' house](images/01-village.png)

![A dungeon floor, a battle and a summon beast](images/02-dungeon.png)

**What's translated**

* The whole script, item, monster, spell and summon beast names, descriptions, menus, status screens, link screens, the sound test and the staff roll.
* The title screen, the Super Game Boy border, the story banner, the signs in the story pictures, the summon beast class labels and the ending card.
* A new proportional font, so English fits the original windows.
* The passwords and typed riddle answers are now English words, and the game's hints point to them. Upper and lower case both work.

**Secrets**

* The sound test is a normal option on the title menu.
* The ROM holds a debug menu that nothing in the game can open. Its text was already in English.
* A few messages the game never shows are translated too. I found no button cheats.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art, the story banner and the signs.
* Independent Claude reviewers checked the English against the Japanese and the patch in an emulator, and their findings were fixed.
* The art, names and wording choices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Daikaijuu Monogatari - Poyon no Dungeon Room (Japan), CRC32 `2F368DA6`, SHA-1 `0854b7ea4791a460c75ce9096583934b1af053e8`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `AD7BD1C5`.
3. Keep the `.gbc` extension.

**Download:** `poyon-dungeon-room-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/poyon-dungeon-room-v1.0).

**Known issues**

* Start a new game with the patch. A save made on the Japanese game keeps its Japanese letter codes, so names from it may show up garbled.
* The ending was checked by jumping to it in an emulator, not by playing to it.
* Link play was tested between two emulated Game Boys, not on real hardware.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, built on the game's own text format.
* Names too long for the game's fixed-width slots are stored in added tables.

**Changelog**

* **v1.0**: first release.
