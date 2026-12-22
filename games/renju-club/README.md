# Renju Club (Game Boy) - AI English translation patch v1.0

**Renju Club** (連珠倶楽部 五目ならべ, *Renju Club: Gomoku Narabe*) is a 1996 Game Boy board game by HECT and Natsu System: five-in-a-row under renju rules, with a computer opponent, two-player play and 50 puzzles. It was released only in Japan, and it has Super Game Boy colors. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The title screen,** redrawn in English.
* **Menus:** match and puzzle setup.
* **The board:** the side panel, all 24 opening names, the "Thinking" message and the results.
* **Puzzles:** the three goal types and the answer messages.

The "1P VS COM" menu and the copyright lines were already in English.

**Names**

The openings use the romanized names renju players use in English (Chosei, Kyogetsu, Kosei and so on). Puzzle goals are "Win in 2", "4s only" (win by making fours one after another) and "3s & 4s" (win by chaining threats of three and four).

**Secrets**

* Hold A+B+Select+Start to return to the title.
* Two Game Boys can play over the link cable. Connect it, turn one on and then the other; the second one works the menus. Nothing on screen mentions this.
* The game holds two opening names it never shows (Yusei and Suisei) and an unused "Back" label.
* I found no debug menu, sound test or other button code.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the hacking and the translation.
* Codex drew the English title art.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-menu.png)

3. Match setup

   ![Match setup](images/03-match-setup.png)

4. Choosing an opening

   ![Choosing an opening](images/04-opening.png)

5. Result

   ![Result](images/05-result.png)

6. Puzzle select

   ![Puzzle select](images/06-puzzle-select.png)

7. Puzzle

   ![Puzzle](images/07-puzzle.png)

8. Solved puzzle

   ![Solved puzzle](images/08-correct.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Renju Club - Gomoku Narabe (Japan), CRC32 `52F5E960`, SHA-1 `d5d2a3f194af308a2e7fbbf0f893537bd9e44a68`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `7ADA148B` (SHA-1 `b6af7d8b0394b8dcd2f1dcef2240a9331bd02503`).

**Download:** `renju-club-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/renju-club-v1.0).

**Known issues**

* It hasn't been played start to finish by a person, and not every puzzle was solved in testing.
* It hasn't been tried on real hardware. Two-player link play was tested in an emulator only.
* Link play keeps the original's quirks: in 1P VS COM and puzzles the two screens can differ, and a resignation may show on one screen only.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
