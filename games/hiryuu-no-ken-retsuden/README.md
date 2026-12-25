# Hiryuu no Ken Retsuden GB (Game Boy Color) - AI English translation patch v1.0.1

**Hiryuu no Ken Retsuden GB** (飛龍の拳 烈伝GB) is Culture Brain's 2000 Game Boy Color entry in the Flying Dragon series, released only in Japan. Ryuhi, heir to the Hiryu-no-Ken fighting art, sets out to stop the Tusk Soldiers before the red star falls and the Demon God returns. It mixes a side-scrolling action mode with one-on-one tournament fights. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** every dialogue box of the action mode and the attract intro.
* **Mission cards:** the five Secret File cards that appear before a mission fight when you hold three gems (FINISH IT WITH HIRYU-NO-KEN!, LAND 2 THROWS!, HIT HIGH THEN MID THEN LOW 3 TIMES!, LAND 5 LOW KICKS!, ATTACK ONLY WITH HIRYU-NO-KEN!).
* **Menus:** mode select, controls (ATHLETIC / MASTER), game level, fighting style, number of matches and the pause screen (WATER, GEMS, SEAL, MORPH).
* **Staff roll:** all names romanized.
* **Title logo** redrawn as FLYING DRAGON with RETSUDEN GB below it, in the original's colours.
* Already in English in the original and left alone: the fighters' profile cards, the fight HUD, PUSH START and the game-over screen.

**Names**

Official Flying Dragon names are used where they exist: Ryuhi, Gengai, Suzaku, the Tusk Soldiers, the Secret Scroll, Hiryu-no-Ken. Fighter names follow the romanized names on the game's own profile cards. Terms with no official English were translated fresh: the Five Tusks, the Gekko Clan, the Demon God, the Dark Realm, the Shadow Dragon and Dark Dragon.

**Secrets**

* **Second loop:** finish Action Mode, then press START or SELECT on the ending screen instead of resetting. The story starts again, and after the last of the Five Tusks you face a hidden final boss, Suzaku of the Gekko Clan, with his own cutscenes.
* **Debug stage select:** a cut stage-select screen is still in the ROM but can't be reached; it is not switched back on.
* **Unused text:** an older version of the scenario (an evil double, a medal broken into dinosaur-named pieces) and about 30 unused dictionary words are in the ROM; they are translated anyway.
* **1P Battle** has 18 fights, including fighters that Action Mode never uses.
* No sound test or cheat code was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking. The game draws text two tiles tall from a kana font; the patch adds lowercase letters and punctuation in the kana tiles, switches the text engine to one row per character, re-packs all text and the word dictionary into the same bank and widens the style menu.
* The translation was drafted, then reviewed twice by separate Claude passes against the Japanese.
* On screen: the intro, menus, every story message in its box, the five mission cards, the 1P and 2P battle screens, the pause screen and the staff roll were captured in the emulator (PyBoy) on both the Japanese and the English ROM and compared screen by screen. OCR and glyph scans of those screens found no Japanese text left.
* The judgement calls (title logo, names, pause labels) were decided by hand.

**Changelog**

* **v1.0.1**: the five mission cards are now in English (v1.0 left them in Japanese). The attract intro pages stay on screen as long as in the original, and the lowercase g is clearer.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Intro

   ![Intro](images/02-intro.png)

3. Mode select

   ![Mode select](images/03-mode-menu.png)

4. Fighting style

   ![Fighting style](images/04-style-menu.png)

5. Story

   ![Story](images/05-story.png)

6. Pause screen

   ![Pause screen](images/06-pause.png)

7. Staff roll

   ![Staff roll](images/07-staff-roll.png)

8. Mission cards (all five)

   ![Mission cards](images/08-mission-cards.png)

**How to patch**

Japanese ROM: Hiryuu no Ken - Retsuden GB (Japan), CRC32 `BDAE91E8`, SHA-1 75db7acdfa206e539c385b928da07c6b0c776308.

Apply the BPS file with Floating IPS, beat or ROM Patcher JS: `hiryuu-no-ken-retsuden-en-1.0.1.bps`. The result should be CRC32 6B4AEFF7 (SHA-1 663d9c534e14044cfbbb1fb331c7476f48ee73dc).

The ROM keeps its size (1 MB). It's a Game Boy Color game, so keep the .gbc extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `hiryuu-no-ken-retsuden-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/hiryuu-no-ken-retsuden-v1.0.1).

**Known issues**

* It hasn't been played start to finish by a person. The screens were captured in the emulator, and late scenes were reached through a test copy with the debug select switched on.
* Longer messages fill the box with four or five single-spaced lines; that's the most the box holds.

**Technical notes (for the curious)**

* Text is a byte stream with control codes (F0-FF) and a 74-entry word dictionary (80+n). The message table is at 05:4C45 and the dictionary pointer at 00:09C6.
* The text region 05:5546-6FFF is rebuilt; the staff roll table is at 05:5394.
* The title logo tiles at 08:4010 and the attribute stream at 11:58C6 are redrawn; RETSUDEN GB replaces the 烈伝GB sprites.
* The patched ROM's header and global checksums are updated.
