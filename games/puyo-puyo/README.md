# Puyo Puyo (Game Boy) - AI English translation patch v1.0

**Puyo Puyo** (ぷよぷよ) is the 1994 Game Boy version of Compile's falling-blob puzzle game, published by Banpresto and released only in Japan. Arle plays through lessons and two story courses, and there are endless and two-player modes. We found no earlier English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made the judgement calls before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** redrawn in English after the original.
* **Story:** every conversation in all three courses, in a new proportional font, and the closing narration.
* **Menus:** mode and level select, the level bubbles, the records screen, the continue screen and the pause label.
* **Pictures:** the difficulty labels in endless and two-player modes, and Arle's victory line in the ending.

**Names**

Characters are spelled the way the game's own cast parade spells them (Arle, Skeleton-T, Draco Centauros, Schezo, Rulue, Satan, Carbuncle and the rest).

**Secrets**

* The sound test and time attack are ordinary entries in the Options menu.
* No debug menu, button code or unused Japanese screen was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer read the English against the Japanese and tested the finished patch; its findings were fixed.
* On screen: the routes were played by script in emulators (PyBoy and SameBoy), including a two-player match on two linked emulators and a Super Game Boy check.
* The title artwork was drawn by OpenAI's Codex from the original and approved by hand.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Mode select

   ![Mode select](images/02-menu.png)

3. Level select

   ![Level select](images/03-level.png)

4. Story

   ![Story](images/04-story.png)

5. Records

   ![Records](images/05-records.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Puyo Puyo (Japan) (Rev 1)" (CRC32 20E48285, SHA-1 ef05ab17131030554e0d820dd0e602af82e1fe54) with Floating IPS, beat or ROM Patcher JS: `puyo-puyo-en-v1.0.bps`. The result should be CRC32 CE3984C9 (SHA-1 cfe1d550062890f4fd8e52deadca412b69b3083a).

Japanese ROM: Puyo Puyo (Japan) (Rev 1), CRC32 20E48285

The ROM grows from 256 KB to 512 KB. It runs on the original Game Boy and Super Game Boy, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `puyo-puyo-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/puyo-puyo-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Matches were won by script with the opponent's board filled in memory.
* It hasn't been tested on real hardware.

**Changelog**

* **v1.0**: first release.
