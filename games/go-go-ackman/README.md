# Go Go Ackman (Game Boy) - AI English translation patch v1.0

**Go Go Ackman** (ゴーゴーアックマン) is Banpresto's 1995 Game Boy action game based on Akira Toriyama's manga about a young demon who collects souls. It was released only in Japan and has a Super Game Boy border. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

The game has no dialogue boxes. All of its Japanese is drawn art, so each picture was redrawn in English:

* **The intro's sound effects** and Ackman's laugh.
* **The ranking table** and its five rank names.
* **The STAGE card** before each level.
* **The lines spoken in the endings.**

The title logo, menus and status bar were already in English. The small Japanese reading over the title logo is kept as part of the original art.

**Changes from the original**

* Two of the default initials in the ranking table are different.

**Secrets**

* **Stage select:** on the title screen, hold B and press START, and keep holding while the screen fades.
* **All abilities:** on the title screen, hold A, B and SELECT and press START.
* **Difficulty stars:** press left or right on the title screen for one to four stars. The ending depends on them, and only four stars ends the game.
* A leftover tester for the clear tally is in the ROM, but nothing in the game calls it.
* I found no reachable debug menu or sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and drew the English lettering.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Intro

   ![Intro](images/01-intro.png)

2. Ranking table

   ![Ranking table](images/02-ranking.png)

3. Stage card

   ![Stage card](images/03-stage.png)

4. Endings

   ![Endings](images/04-endings.png)

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Go Go Ackman (Japan), CRC32 `61D80946`, SHA-1 `28ce08f67b4fb26e7a5a46f853b053d20ec9d7cd`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `AD291251` (SHA-1 `a6512ab50f2843f42c81f0beab7e2b7661ab6fb5`).

**Download:** `go-go-ackman-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/go-go-ackman-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Later stages and the endings were reached by setting the stage in the emulator's memory.
* It hasn't been tried on real hardware.
* If you find leftover Japanese, broken graphics or a crash, please say where it happened.
