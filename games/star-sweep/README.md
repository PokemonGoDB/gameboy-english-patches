# Star Sweep (Game Boy) - AI English translation patch v1.1

**Star Sweep** (スタースイープ) is a 1997 Game Boy falling-block puzzle game by Axela, with a story mode, 96 puzzles and two-player matches. It was released for Game Boy only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the story dialogue,** with a new variable-width font.
* **Menus,** buttons, difficulty and puzzle level names, options, rankings, name entry, versus and result screens.

The title screen is unchanged: its logo is already in English, and the Japanese subtitle stays.

**Names**

The heroine is **Tia**, as in the North American PlayStation release (*Puzzle Star Sweep*).

**Secrets**

* **Special puzzles:** clear all 96 puzzles to unlock a second set, Special 1 to 6.
* I found no debug menu, button code or sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* An independent Claude reviewer checked the screens and the English, and its findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.1**: small polish. On the name entry screen the rank now reads "1." with no stray gap and sits in the middle. Word spacing is evened out in "VERY EASY", "VERY HARD", "WHO WILL IT BE?" and "ERASE WHICH?", and the first puzzle set is now called MAIN, so it is not confused with the NORMAL level.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Main menu

   ![Main menu](images/01-menu.png)

2. Story

   ![Story](images/02-story.png)

3. Options

   ![Options](images/03-options.png)

4. Level select

   ![Level select](images/04-levels.png)

5. Two-player select

   ![Two-player select](images/05-versus.png)

6. Story mode ranking

   ![Story mode ranking](images/06-ranking.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Star Sweep (Japan), CRC32 `D6FD967C`, SHA-1 `caabaa2e9cbab27859db80ef6b0e90e7b94b3bd0`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `BA2B2CA7` (SHA-1 `befd5942ce56e2bb7841af7215507615f8e3f4ed`).
3. The patched ROM is 512 KB (the original is 256 KB).

**Download:** `star-sweep-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/star-sweep-v1.1).

**Known issues**

* It hasn't been played start to finish by a person. Many scenes were reached by forcing them in the emulator.
* It hasn't been tried on real hardware. Two-player mode was tested in an emulator only.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
