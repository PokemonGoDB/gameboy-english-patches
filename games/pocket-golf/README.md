# Pocket Golf (Game Boy) - AI English translation patch v1.0.1

**Pocket Golf** (ポケットゴルフ) is a 1998 Game Boy golf game by Bottom Up, released only in Japan. You play a knockout run against twelve opponents (one of them a cat), a tournament, or match and stroke play against a friend over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**Changes in v1.0.1**

Names now line up with the scores for all 12 Knockout opponents and all 16 computer golfers in the Tournament standings. Knockout opponent names also start in the same column as PLAYER. Passwords from v1.0 still work.

![Title, original and English](images/01-title.png)

![Mode menus, original and English](images/02-menus.png)

![Opponents, original and English](images/03-opponents.png)

![Course screens, original and English](images/04-course.png)

![Knockout scorecard, Tournament standings and final victory, original and English](images/05-results.png)

**What's translated**

* The title screen and every menu.
* All twelve opponents, their names and opening lines, and the tournament field.
* Course labels, shot result banners, standings, the password screens and the winning screens.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game and redrew the lettering. The title art was redrawn from the original by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**Testing**

Scripted emulator tests covered all 18 Tournament holes, two Knockout matches and all 36 password characters. The tests used prepared match data to check wins, a draw, both winning screens and the computer's stroke limit. In Match Play and Stroke Play, linked emulators played through the opening shots. Both link scorecards were checked separately using prepared states. The tests did not play a full winning campaign or a full link round from the start.

Not tested on real hardware.

Not played through by hand.

**How to patch**

1. Start with an unpatched copy of Pocket Golf (Japan), 128 KB, CRC32 `755152BB`, SHA-1 `7747dc7e6beaf824c79dd4308735e259445d5e19`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `491247CF`.
3. Keep the `.gb` extension. The patched ROM is 256 KB and uses the same MBC1 mapper.

**Download:** `pocket-golf-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-golf-v1.0.1).

**Secrets**

* No debug menu, sound test or cheat password was found.
* The game keeps a leftover two-number debug readout that nothing ever switches on.
* A+B+SELECT+START resets the game.
