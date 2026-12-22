# Trump Collection GB (Game Boy) - AI English translation patch v1.0

**Trump Collection GB** (トランプコレクションGB) is a 1997 Game Boy card game collection by Bottom Up, released only in Japan. It has five games: Daifugo, Speed, Memory, Sevens and Poker ("trump" is the Japanese word for playing cards).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title, original and English](images/01-title.png)

![Game select, original and English](images/02-select.png)

![Rules, original and English](images/03-rules.png)

![Speed controls, original and English](images/04-controls.png)

![Memory, original and English](images/05-memory.png)

![Card swap and bankrupt, original and English](images/06-popups.png)

**What's translated**

* The title logo, game select, rules and control screens.
* In-game calls and pop-ups, rank badges, the card swap box, Memory's header and level names, and the ending.
* Both one-player and two-player modes.

**How it was made: AI translation, independent checks, human decisions**

* All the Japanese in this game is drawn art. Claude translated it and redrew each picture for the English words. The title logo was redrawn from the original by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, including two-player games on two linked consoles.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Trump Collection GB (Japan), CRC32 `8341BE0F`, SHA-1 `fd8af42fecef8d1c826df7fed7859e2b03d861ba`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `9DCC02AD`.
3. Keep the `.gb` extension. The patched ROM is 256 KB (the original is 128 KB) and uses the same MBC1 mapper.

**Download:** `trump-collection-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/trump-collection-v1.0).

**Secrets**

* A, B, Select and Start together reset the game.
* No debug menu, sound test or button code was found.

**Known issues**

* Some end-of-round signs were checked in the emulator by setting the game's state, not by playing to them.
* The patch has not been tried on real hardware.

**Changelog**

* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
