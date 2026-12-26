# Trump Collection GB (Game Boy) - AI English translation patch v1.0.1

**Trump Collection GB** (トランプコレクションGB) is a 1997 Game Boy card game collection by Bottom Up, released only in Japan. Its five games are Daifugo, Speed, Memory, Sevens and Poker ("trump" is the Japanese word for playing cards).

> I made this hobby translation **with AI** (Claude and Codex). I approved the original translation choices. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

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

**How it was made**

* All the Japanese in this game is drawn art. Claude translated it and redrew each picture for the English words. Codex redrew the title from the original and worked on the Memory fix.
* An independent reviewer checked the original release’s English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, including two-player games on two linked consoles.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM, Trump Collection GB (Japan), CRC32 `8341BE0F`, SHA-1 `fd8af42fecef8d1c826df7fed7859e2b03d861ba`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `ECD16CED`.
3. Keep the `.gb` extension. The patched ROM is 256 KB (the original is 128 KB) and uses the same MBC1 mapper.

Use [trump-collection-en-v1.0.1.bps](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/trump-collection-v1.0.1/trump-collection-en-v1.0.1.bps) with the original Japanese ROM, even if you already have v1.0.

**Secrets**

* A, B, Select and Start together reset the game.
* No debug menu, sound test or button code was found.

**Testing**

The emulator checks covered all five games, all ten Memory levels and all four link games. Scripted play reached the Memory ending. Some rare pop-ups and results were checked by setting the game state in the emulator.

Not tested on real hardware.

Not played through by hand.

**Changelog**

* **v1.0.1** restores the dimmed progress dots after each cleared Memory level and aligns “Level” with the number beside it.
* **v1.0** was the first English release.

**Sources consulted**

* The Japanese Game Boy ROM supplied the original text and graphics.
