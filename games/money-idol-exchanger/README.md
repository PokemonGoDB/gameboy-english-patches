# Money Idol Exchanger (Game Boy) - AI English translation patch v1.1

**Money Idol Exchanger** (マネーアイドルエクスチェンジャー) is a 1997 Game Boy coin-matching puzzle game by FACE and Athena, the handheld version of the arcade game known in English as *Money Puzzle Exchanger*. It was released for Game Boy only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Every character quote** and the staff roll, with a new variable-width font.
* **The title screen,** redrawn in English.
* **Menus and match screens:** mode select, side panel, pause, continue and the two-player versus screen.
* **Rank Exam:** the certificate, all 16 grades, the ranking and name entry.

The option menu, "Player Select", "Game Over" and other art lettering were already in English.

**Names**

The fighters' invented names use the English Wikipedia spellings: Exchanger, Coquetrybouncer, Mightdealer, Everyworker, Cherrybeiter, Debtmiser, Eldylabor and Mackermocally.

**Changes from the original**

* Two typos in the staff roll are fixed: "Copyrigt" and "GB Grafic".

**Secrets**

* The staff roll has a 22nd page the game never shows: "Thanks for playing! See you again!". It is translated anyway.
* I found no debug menu, button code or sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* Codex drew the English title art.
* Independent Claude reviewers checked the screens, the English and the patch in an emulator and debugger, and their findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.
* Codex made the v1.1 fixes. A separate Codex review checked them against the Japanese game and v1.0.

**Changes in v1.1**

* Resuming a link match no longer flashes part of PAUSE on the second Game Boy.
* The staff roll clears each page before the next one appears.
* Rank Exam leaves a gap between END and the grade when you confirm your initials.
* MAX CHAIN now leaves a one-pixel margin at the right edge of the screen.

**Testing**

Scripted emulator tests covered all four modes, the full Easy campaign through the credits, two-player link matches and Super Game Boy. The tests used forced results to check losses, ranking positions and all 16 grades.

Not tested on real hardware.

Not played through by hand.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Mode select

   ![Mode select](images/02-mode.png)

3. Story

   ![Story](images/03-story.png)

4. Match screen

   ![Match screen](images/04-level.png)

5. Two-player versus

   ![Two-player versus](images/05-versus.png)

6. Rank certificate

   ![Rank certificate](images/06-certificate.png)

7. Ranking

   ![Ranking](images/07-ranking.png)

8. Confirming initials in Rank Exam

   ![END beside the MASTER grade](images/08-initials.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Money Idol Exchanger (Japan), CRC32 `800226A9`, SHA-1 `a52cc4167316683c7ddc0b6fb5370a05ab49dbbe`.
2. Apply v1.1 directly to the original Japanese ROM with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `028746AD` (SHA-1 `7e95adca8739b56a8bf1134f275821c3940ea18e`).

**Download:** `money-idol-exchanger-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/money-idol-exchanger-v1.1).

If you find leftover Japanese, cut-off text or a crash, please say where it happened.
