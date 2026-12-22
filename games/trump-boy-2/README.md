# Trump Boy II (Game Boy) - AI English translation patch v1.0

**Trump Boy II** (トランプボーイII) is a 1990 Game Boy card game collection by Pack-In-Video, released only in Japan. It has three games, Daifugo, Page One and Sevens, with twenty computer opponents and two-player link play ("trump" is the Japanese word for playing cards).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title, original and English](images/01-title.png)

![Game select, original and English](images/02-select.png)

![Game banners, original and English](images/03-banners.png)

![Rules, original and English](images/04-rules.png)

![Turn order, tournament and opponent screens, original and English](images/05-screens.png)

**What's translated**

* The title screen, game select and game banners.
* The rules screens and every rule option.
* Opponent names, the opponent picker, turn order, tournament standings and results.
* In-game calls, the link play screens and the hidden sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game and redrew the lettering. The title art was redrawn from the original by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, including all three games over an emulated link cable. Real hardware is untested.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Trump Boy II (Japan), 64 KB, CRC32 `39157849`, SHA-1 `ac526cf1b1463b2af83e2b3eef3680caa5dae94f`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `146E88A7`.
3. Keep the `.gb` extension. The patched ROM is 128 KB and uses the same MBC1 mapper.

**Download:** `trump-boy-2-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/trump-boy-2-v1.0).

**Secrets**

* **Sound test and staff screen:** on the title screen press Up, Down, Left, Right, Up, Down, Left, Right, then Start. It plays the music and sound effects and shows the only staff list in the game.
* Pressing B on the title screen turns the title music off and on.
* No debug menu was found.
