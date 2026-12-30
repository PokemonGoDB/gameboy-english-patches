# Renju Club (Game Boy) - AI English translation patch v1.0.1

**Renju Club** (連珠倶楽部 五目ならべ, *Renju Club: Gomoku Narabe*) is a 1996 Game Boy board game by HECT and Natsu System: five-in-a-row under renju rules, with a computer opponent, two-player play and 50 puzzles. It was released only in Japan, and it has Super Game Boy colors. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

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
* Two Game Boys can play over the link cable. Connect the cable and turn on one system, then the other. Use the second system to choose Match and 1P VS 2P.
* The game holds two opening names it never shows (Yusei and Suisei) and an unused "Back" label.
* I found no debug menu, sound test or other button code.

**How it was made: AI translation, independent checks, human decisions**

* Claude developed the original patch and translated the game.
* Codex drew the English title art and made the v1.0.1 fixes.
* Independent reviewers checked both versions in emulators. A separate Codex review verified v1.0.1.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.1** fixes a one-frame glitch that mixed two opening names when you switched between them in either match mode. It also centers “First” under the player badge and translates the unused labels Yusei, Suisei and Back. The 24 playable openings are unchanged.
* **v1.0** was the first release.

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
2. Apply [renju-club-en-v1.0.1.bps](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/renju-club-v1.0.1/renju-club-en-v1.0.1.bps) with Floating IPS, beat or ROM Patcher JS. The English ROM has CRC32 `DEC23DB2` and SHA-1 `90763926b2aaa2244114b1a09be813eab01abad9`.

[Release notes and download](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/renju-club-v1.0.1)

**Testing**

Scripted emulator tests covered all 24 openings in both match modes, all 50 puzzle boards, a solution for each of the three goal types, Super Game Boy colors and two linked consoles. The English opening names stayed intact through all 192 direction changes in the frame-by-frame test.

Not tested on real hardware.
Not played through by hand.

**Link play**

In the original game and in this patch, the two screens can differ in 1P VS COM and puzzles. A resignation may appear on only one screen. Choose 1P VS 2P for a shared match.
