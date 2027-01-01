# Daikaijuu Monogatari: Poyon's Dungeon Room (Game Boy Color) - AI English translation patch v1.0.1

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

* **The Sea Dragon.** With 25 or more Dragon Stamps and room for another summon beast, Magma Man in Relic Red B1F asks for a summoning spell. If you hold the Demon Orb, he wants 30 stamps and gives you the Fat Badger for it first. The Japanese game never tells you the spell; in this patch he drops a hint about where to look. In Japanese it is だかも3ポダル1; in English type **SEADRAKE** (upper or lower case).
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
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `B4F5F389`.
3. Keep the `.gbc` extension.

**Download:** `poyon-dungeon-room-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/poyon-dungeon-room-v1.0.1).

**Known issues**

* Start a new game if your save comes from the Japanese game. A save made on the Japanese game keeps its Japanese letter codes, so names from it may show up garbled.
* The ending was checked by jumping to it in an emulator, not by playing to it.
* Link play was tested between two emulated Game Boys, not on real hardware.
* The v1.0.1 fixes were tested by jumping to each scene in an emulator. The game hasn't been played from start to finish, and link play wasn't tested again for this version.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, built on the game's own text format.
* Names too long for the game's fixed-width slots are stored in added tables.

**Changelog**

* **v1.0.1**: existing v1.0 saves keep working.
  * The summoning spell in Relic Red B1F can now be typed in English (SEADRAKE), so the Sea Dragon can be summoned. Magma Man now hints at where to find it.
  * The screen where you choose a stat to raise (Wish Gems) is in English.
  * The nut names that appear in battle after "Guess What?" are in English; they were garbled.
  * The moves of two enemies, Pagu and Green Dragon, are in English; they were garbled.
  * Room reports show "NO" before the room number again.
  * Second lines of dialogue no longer start one pixel too far left (44 pages).
* **v1.0**: first release.
