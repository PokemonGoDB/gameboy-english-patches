# Go Go Ackman (Game Boy) - AI English translation patch v1.1

**Go Go Ackman** (ゴーゴーアックマン) is Banpresto's 1995 Game Boy action game based on Akira Toriyama's manga about a young demon who collects souls. It was released only in Japan and has a Super Game Boy border. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude, with fixes and review by Codex for v1.1), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

The game has no dialogue boxes. All of its Japanese is drawn art, so each picture was redrawn in English:

* **The intro's sound effects** and Ackman's laugh.
* **The ranking table** and its five rank names.
* **The STAGE card** before each level.
* **The lines spoken in the endings.**

The title logo, menus and status bar were already in English. The small Japanese reading over the title logo is kept as part of the original art.

**Changes from the original**

* The fourth and fifth default scores now use the initials E.J and C.J.

**Secrets**

* **Stage select:** on the title screen, hold B and press START, and keep holding while the screen fades. Use Up or Down to pick a stage and press START to play.
* **All abilities:** on the title screen, hold A, B and SELECT and press START.
* **Difficulty stars:** press left or right on the title screen for one to four stars. The ending depends on them, and only four stars ends the game.
* An unused score tester remains in the ROM. It has no in-game shortcut. In a test copy, redirecting the call at `00:039E` to `00:0494` opened it. Up and Down change the score, A speeds up the count and Select runs the ability check.
* The archive also contains an unused pose, hexadecimal lettering and a second copy of the stage graphic.
* I found no reachable debug menu or sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and drew the English lettering.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.1** fixes the stage selector, which could keep showing the previous number after a move. It also puts the English STAGE lettering on an unused copy of the graphic. Codex made these changes and a separate Codex reviewer checked the patch.
* **v1.0** introduced the English translation.

**Images** (original on the left, English on the right)

1. Title screen

   ![Original logo and small Japanese reading in both versions](images/00-title.png)

2. Intro

   ![Intro](images/01-intro.png)

3. Ranking table

   ![Ranking table](images/02-ranking.png)

4. Stage card

   ![Stage card](images/03-stage.png)

5. Endings

   ![Endings](images/04-endings.png)

6. Stage selector with 5-1 selected

   ![The original still shows 4-4 and v1.1 shows 5-1](images/05-selector.png)

**How to patch**

1. Start with your own unpatched copy of Go Go Ackman (Japan), CRC32 `61D80946`, SHA-1 `28ce08f67b4fb26e7a5a46f853b053d20ec9d7cd`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `21ED22AD` (SHA-1 `06fcecd8b32fc5435155b5e835e3f3815b2f7462`).

**Download:** `go-go-ackman-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/go-go-ackman-v1.1).

**Testing**

Scripted PyBoy runs covered all 20 stages, both initials, all five score positions and all four difficulty outcomes. The runs used the built-in selector and set counters to trigger clears and qualifying scores. In 640 moves through the selector, v1.0 missed 30 number changes and v1.1 missed none. A second check with the Super Game Boy border in mGBA also found no missed changes in v1.1.

Not tested on real hardware.

Not played through by hand.

If you find unexpected Japanese text, broken graphics or a crash, please say where it happened.
