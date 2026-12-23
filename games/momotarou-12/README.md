# Momotarou Densetsu 1-2 (Game Boy Color) - AI English translation patch v1.2

**Momotarou Densetsu 1-2** (桃太郎伝説1→2) is Hudson's 2001 cartridge holding its first two Momotarou RPGs, released only in Japan. You play Momotaro, the boy born from a peach, who sets out to beat the oni. Along the way there are villages full of jokers, hermits who teach new arts, and a lot of bad puns. The second game opens after you finish the first.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The peach comes down the river, original and English](images/01-story.png)

![Field menu, original and English](images/02-menu.png)

![Status screen, original and English](images/03-status.png)

![The village sign in the second game, original and English](images/04-sign.png)

![Shop signs on the map, original and English](images/05-map-signs.png)

**What's translated**

* Both games: the story, town talk, hermits, battles, shops, inns, the bank, menus, item, art and monster names, and the bestiary.
* A new English title logo, redrawn from the Japanese one.
* Pictures with writing on them: the village sign, the ending card and the shop signs on the maps.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logo and the ending card were redrawn with OpenAI's Codex, which also helped with the village sign.
* The screens were captured in an emulator and an independent AI reviewer checked the script and screens. Its fixes were applied.
* The judgement calls (the logo, names, shortened item names, jokes and the typed secret code) were put on a decision page with screenshots, and I decided each one.
* Character names follow the English fan translation of the PlayStation Momotarou Densetsu.

**How to patch**

1. Get your own copy of the original Japanese ROM: Momotarou Densetsu 1-2 (Japan), CRC32 `DA7FB08F`, SHA-1 `acffa3417c85be574aa28432e29e1d40f28a565b`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `D8C56D0F`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB, twice the size of the original.

**Download:** `momotarou-12-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/momotarou-12-v1.2). Apply it to the original Japanese ROM, not to an already patched one.

**Secrets**

* In the second game, the Wake Up Hermit asks you to repeat what he said. The answer in the English patch is `MOMOMOMOMO`, and it teaches Urashima the Wake Up art.
* The ROM holds a developer title menu and a developer debug menu that normal play cannot open. Their Japanese text is translated too.
* No button cheat and no sound test was found.

**Known issues**

* The patch has not been tried on a real Game Boy Color. It was checked in an emulator.
* Some long item names are shortened to fit the two-column item list.
* A few screens late in both games were not seen on screen in testing. Their text was rendered and checked one string at a time.

**Technical notes (for the curious)**

* Text is drawn by a new variable-width renderer, and the ROM is expanded from 2 MB to 4 MB.
* The signs and the logo are redrawn tile by tile within the original tile budgets.

**Changelog**

* **v1.2**: fixed some bestiary names showing as scrambled letters when many cards are collected.
* **v1.1**: smoother wording in battle and system messages. Battle rewards now read "Hearts +N", damage lines read "took N damage!", poison reads "was poisoned!", the Monkey's new skill is worded the same way both times, and the bestiary header reads "Page 1/26".
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* [mtlgames/momotarou-densetsu-en](https://github.com/mtlgames/momotarou-densetsu-en) for names used by the PlayStation fan translation.
