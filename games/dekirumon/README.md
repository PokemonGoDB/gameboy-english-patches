# Hitori de Dekirumon! Cooking Densetsu (Game Boy) - AI English translation patch v1.0

**Hitori de Dekirumon! Cooking Densetsu** (ひとりでできるもん！ クッキング伝説, "I Can Do It Myself! Cooking Legend") is VAP's 1992 quiz role-playing game, based on NHK's children's cooking show and released only in Japan. The villain Tenma has taken Mai's little brother to the Paradise Realm. To get him back, Mai travels its food islands, wins battles by answering questions about food and cooking, gathers ingredients and cooks them into dishes.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The opening, the ransom letter and the island map](images/01-story.png)

![A quiz battle, the status screen and the password screen](images/02-play.png)

**What's translated**

* The whole script, all 287 quiz questions with their answers and hints, item, ingredient and dish names, menus, status and password screens and the credits.
* The title screen, the island map labels and the ransom letter in the opening.
* A new proportional font, so English fits the original windows.
* The password screens use 0-9, A-Z, a-z, ! and ?. A password from the Japanese game works in English when you enter the matching symbols position by position.

**Changed from the original**

Some quiz questions in the Japanese game mark a wrong answer as correct, or give a hint that rules out the right one. These were changed so that the marked answer is true. For example, the question asking for the lowest-calorie dish marks a deep-fried pork cutlet, so it now asks for the highest.

**Secrets**

* I found no debug menu, cheat code or sound test.
* One unused test message is in the ROM. It is translated too.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* An independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and the findings were fixed.
* The art, names and wording choices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Hitori de Dekirumon! - Cooking Densetsu (Japan), CRC32 `59DB5E75`, SHA-1 `d7b744b84de2097fe77e55c76676256a14b20d74`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `F8022604`.
3. Keep the `.gb` extension. The game runs on the original Game Boy.

**Download:** `dekirumon-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/dekirumon-v1.0).

**Known issues**

* The game has not been played from start to finish with the patch. Screens, battles and the script were checked in an emulator by jumping to them.
* It has not been tested on real hardware.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, built on the game's own text format.
* The ROM is expanded from 128 KB to 256 KB to hold the English text and graphics.

**Changelog**

* **v1.0**: first release.
