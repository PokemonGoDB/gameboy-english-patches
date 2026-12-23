# Pocket Stadium (Game Boy) - AI English translation patch v1.0

**Pocket Stadium** (ポケットスタジアム) is Atlus's 1990 Game Boy baseball game, released only in Japan. Pick one of the twelve Japanese pro teams of the time, play a single game or a pennant run against the other eleven, or link two Game Boys to play a friend. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** POCKET STADIUM, drawn to match the original's two lines, shading and outline.
* **All menus and messages:** team and pitcher select, batting and pitching commands, play results, steals, pitcher changes, lineups, game results and the pennant screens.
* **All 180 player names**, written in a narrow capital font so they fit the game's three-character name spaces.

**Names**

The game shows a short form of each 1990 player's name, and the English keeps those short forms (YOSHI, HARA, CRO). Foreign players are spelled as in English (CRO, ALLEN, BERN). The team letters were already in English.

**Secrets**

* No debug menu, sound test, cheat code or unused text was found. Every button check in the ROM was traced.
* From the 5th inning on, a lead of 10 runs or more ends the game. The game says it has started to rain.
* There is no champion screen: winning all 11 pennant games returns to the title.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking: the menu text was rewritten in place or moved, and a small hook draws the player names.
* An independent Claude reviewer checked the text and screens against the Japanese; its findings were fixed.
* The screens were captured in an emulator (PyBoy) in Japanese and English, and two-player link play was run on two linked emulated consoles.
* The title logo was drawn by OpenAI's Codex and approved by hand.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Team select

   ![Team select](images/02-team-select.png)

3. Pitcher select

   ![Pitcher select](images/03-pitcher-select.png)

4. Batting menu

   ![Batting menu](images/04-batting-menu.png)

5. Pitch result

   ![Pitch result](images/05-pitch-result.png)

6. Pause menu

   ![Pause menu](images/06-pause-menu.png)

7. Batter list

   ![Batter list](images/07-batter-list.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Pocket Stadium (Japan)" (CRC32 C7BD9228, SHA-1 7ba422f2b48ff09673f7f1a258be6ecc1ff6a8d7) with Floating IPS, beat or ROM Patcher JS: `pocket-stadium-en-1.0.bps`. The result should be CRC32 896DC3FA (SHA-1 c47cf0c71a67ab71f082d7fc451441aae461e0ff).

The ROM grows from 64 KB to 128 KB. It's a Game Boy game, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `pocket-stadium-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-stadium-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Late innings, pennant rounds and the called game were reached in the emulator by changing the score and inning.
* It was tested in emulators only, not on real hardware.

**Changelog**

* **v1.0**: first release.
