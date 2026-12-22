# Othello World (Game Boy) - AI English translation patch v1.0.1

**Othello World** (オセロワールド) is Tsukuda Original's 1994 Othello game for the Game Boy, with Super Game Boy borders, released only in Japan. Play as Pinocchio (black) or Alice (white), against another person or against four computer opponents: the Cheshire Cat, Humpty Dumpty, a dragon and Tamenori.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

The game was already mostly in English. This patch translates all of the Japanese in it:

* **Title logo:** redrawn as "OTHELLO WORLD".
* **Player names:** PINOCCHIO, ALICE, CHESHIRE, HUMPTY, DRAGON and TAMENORI, on the menu, above and below the board, and in the winner box.
* **Results:** "WINS!" and "DRAW".

**Controls the game doesn't tell you about**

* Hold **SELECT** and press **A** on the main menu or pause menu to swap the black and white players.
* During a game, hold **START** and press **B** to take back your last move and the reply to it.

No debug menu or sound test was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and all the hacking: the game has no Japanese font, so every Japanese word was a picture. The title tiles were replaced, and a small code hook draws the English names into the space the kana used.
* A separate, independent Claude reviewer checked the screens against the Japanese; the two name-bar layout faults it found were fixed.
* On screen: the English and Japanese ROMs were played with the same inputs, covering the menus, every name, player swap, take-back, edit mode, the time limit running out, every result and the replay viewer.
* The title logo in v1.0.1 was drawn by a second AI (Codex), asked to stay as close to the Japanese logo as possible.
* The judgement calls (names, the logo and the result messages) were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.1**: new English title logo, closer to the Japanese one. Nothing else changed. Patch your original Japanese ROM again with this file.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. The menu with both human players, Pinocchio and Alice

   ![The menu with both human players, Pinocchio and Alice](images/02-menu.png)

3. Cheshire chosen as the black player

   ![Cheshire chosen as the black player](images/03-player-select-menu.png)

4. Name bars: Cheshire against Humpty

   ![Name bars: Cheshire against Humpty](images/04-board.png)

5. Name bars: Dragon against Tamenori

   ![Name bars: Dragon against Tamenori](images/05-board-names.png)

6. Black wins

   ![Black wins](images/06-winner.png)

7. White wins

   ![White wins](images/07-white-wins.png)

8. A draw

   ![A draw](images/08-draw.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Othello World (Japan)" (CRC32 `64D13A6D`, SHA-1 089013eb2dac79c5525c442bfc9cda74e8660597) with Floating IPS, beat or ROM Patcher JS: `othello-world-en-1.0.1.bps`; the result should be CRC32 DA2FCB5D (SHA-1 67378c8e7a8b5ed3b2fe4abe761f20f02806b355).

The ROM keeps its size (64 KB). It's a Game Boy game, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `othello-world-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/othello-world-v1.0.1).

**Known issues**

* Tested in an emulator only: not on real hardware, and not with the Super Game Boy borders running.
* The draw screen and the time limit running out were reached by setting the board and clock in the emulator, not by playing to them.
* The title screen already had an "Othello World" in script, so the new logo repeats it.

**Technical notes (for the curious)**

* Graphics are compressed with HAL's "exhal" format; the changed streams are recompressed and are no larger than the originals.
* The name hook sits in unused space in the fixed bank and bank 2, and writes the name straight to video memory, waiting for the screen to be free, because the game's own transfer queue lost data when given this much at once.
* The patched ROM's header and global checksums are updated.
