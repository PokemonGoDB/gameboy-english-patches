# Game Boy Wars Turbo (Game Boy) - AI English translation patch v1.2

**Game Boy Wars Turbo** (ゲームボーイウォーズTURBO) is Hudson's 1997 turn-based war game for the Game Boy, with Super Game Boy support, released only in Japan. The Red Star and White Moon armies build units from their factories and fight over cities, airports and ports, with the computer or another player in charge of either side.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. I chose the names, wording and title art for the original release. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Title menu and game settings, original and English](images/01-menus.png)

![Map selection and the battle introduction, original and English](images/02-map-select.png)

![Building a unit and checking a factory, original and English](images/03-build.png)

![A battle message, command menu and selected unit, original and English](images/04-battle.png)

![The battle report, original and English](images/05-report.png)

![The campaign endings, original and English](images/06-endings.png)

![The rock hitting the helicopter in the Red Star ending, original and English](images/07-helicopter.png)

**What's translated**

* A new English title logo, drawn to follow the Japanese one.
* Menus, game settings, map names, unit and weapon names and terrain.
* Battle messages, save screens, ranks, the battle report and the story cards after the last map.
* The artwork with Japanese writing in it, including the two campaign endings.

**How it was made: AI translation, independent checks, human decisions**

* Codex rechecked the screens and adjusted the save prompts, menu lettering and unit selector for v1.2.
* Claude wrote the English from the Japanese in the ROM and drew the new title logo and artwork.
* The Japanese and English screens were captured side by side, and an independent reviewer checked them. Its fixes were applied.
* The judgement calls (the logo, names, abbreviations and wording) were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Game Boy Wars Turbo (Japan), CRC32 `94563424`, SHA-1 `27121450bee04790e7a0d8a08086ad42302f17e9`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `F51A5DD5`.
3. Keep the `.gb` extension. The patched ROM is the same size as the original (512 KB).

[Download the v1.2 patch](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/game-boy-wars-turbo-v1.2) (`game-boy-wars-turbo-en-1.2.bps`).

**Secrets**

* **Erase all save data:** on the title menu, hold A and B and press Left, Right, Start. There is no confirmation, so only do this if you mean it.
* The ROM holds an earlier title logo that no screen we checked ever shows. It is left in Japanese.
* The game has "this record will be erased" warnings that normal saving never seems to show. They are translated anyway.
* No debug menu, sound test or other cheat code turned up.

**Testing**

* Automated emulator runs covered all 102 campaign map entries, every unit and weapon, and both endings. The tests set campaign progress in memory to reach late maps and results.
* Super Game Boy emulator checks included the unit list, saving and the battle report.
* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.2** moves the animated markers below the selected unit so they no longer hide its name or numbers. It removes a gray square after BACK on the victory screen, centers the save prompts and evens out the borders around REFILL, SUPPLY and ATTACK.
* **v1.1**: the sound effect in the Red Star campaign ending, which v1.0 left in Japanese, now reads CLANG!
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
