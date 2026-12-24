# Bug Professor 2 (Game Boy Color) - AI English translation patch v1.0

**Bug Professor 2** (昆虫博士2, Konchuu Hakase 2) is J-Wing's 1999 bug-collecting game, released only in Japan. After a glimpse of the legendary Spirit Bug, you set out with your net to find it again: catching and raising insects, entering them in contests, selling them at auction and filling an encyclopedia of 250 species.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made the judgement calls before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The story and the start of the game](images/01-story.png)

![The main menu, the settings and the encyclopedia](images/02-play.png)

**What's translated**

* The story and all dialogue, items, menus, settings, the raising, contest and auction screens and the credits.
* All 250 encyclopedia entries, with real insects under their English names.
* The title screen, the season cards and the signs drawn as pictures.
* A new proportional font, so English fits the original windows. Names can be typed in English.

**Changed from the original**

* In the auction, the Japanese game repeats one letter in a message because of a bug in its own code. The message is correct in English.

**Secrets**

* I found no debug menu, sound test or level select, and no published cheat codes.
* Pressing A + B + Select + Start restarts the game.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* An independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and the findings were fixed.
* The title art and the choices that needed a person were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Konchuu Hakase 2 (Japan), CRC32 `B6381744`, SHA-1 `e4bcfb94aa1c09a013a03f26f978b32e74f70d23`. This is the first release of the cartridge.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `9D3B1B75`.
3. Keep the `.gbc` extension. The game also runs on the original Game Boy.

**Download:** `konchuu-hakase-2-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/konchuu-hakase-2-v1.0).

**If you have the later cartridge (Rev 1)**

The publisher also released a corrected cartridge. If your ROM's CRC32 is `D390430E` (SHA-1 `59fa1707247f12b0c48eeb2e8fec274b9231d968`), take [the Rev 1 patch](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/konchuu-hakase-2-v1.0/konchuu-hakase-2-rev1-en-1.0.bps) instead. The patched ROM's CRC32 is `40FCB644`.

**Known issues**

* The game has not been played from start to finish with the patch. Most screens and the script were checked in an emulator by jumping to them. The contest entry screen was not reached.
* The two-player auction was tested on two linked emulators, not on real hardware.
* A save made on one cartridge release does not load on the other. This is also true of the Japanese game.
* Japanese fan pages report that the original game can slow down over a long session and damage the save. I could not reproduce this, and the patch does not claim to fix it.
* It has not been tested on real hardware.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, built on the game's own text format.
* The ROM is expanded from 2 MB to 4 MB to hold the English text and graphics.

**Changelog**

* **v1.0**: first release.
