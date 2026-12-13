# Yakouchuu GB (Game Boy Color) - AI English translation patch v1.0

**Yakouchuu GB** (夜光虫GB, "Noctiluca") is Athena's 1999 Game Boy Color sound novel, released only in Japan. You are the captain of the cargo ship Diana, setting out on a six-month voyage with your fiancée Yuka's promise waiting at home. Out at sea a stowaway, a storm and the first body turn the crossing into a nightmare of murder, treasure and things in the dark water. Your choices decide who lives and which of the many endings you reach.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The prologue](images/01-prologue.png) ![A story scene](images/03-story.png) ![A choice](images/04-choice.png) ![Meena](images/06-meena.png) ![The riddle](images/05-riddle.png)

**What's translated**

* The whole script: all 10,186 lines of story text, every route and ending, every choice.
* The name entry (an A-Z chart, names up to 12 letters), file select, file and save menus, the story menu and the backlog.
* Graphics: the title logo (redrawn as YAKOUCHUU in the original's red brush style), the boot and ending credit cards and the staff roll.

Names follow the game's own furigana readings, in Hepburn without macrons (Nanjo, Kondo, Suekichi, Mizuki, Yuka, Mitani, Noda, Gan). Japan-specific references (tsukudani, old TV catchphrases, the "May blues") are kept. Puns are adapted into English, and the kanji riddle near the end is rebuilt as an English word puzzle with the same answer and steps. Staff names are romanised from the credits; several look like pen names, so some readings are best guesses.

**How it was made: AI translation, independent checks, human decisions**

* Claude read the script straight from the ROM, identified every kanji in the game's font from the game's own furigana, translated the text, and did the hacking.
* A second Claude pass reviewed every line against the Japanese, and an independent reviewer then read a wide sample plus every choice; their fixes were applied.
* An emulator sweep played through every story page (2,955) checking for leftover Japanese, text running off screen and hangs: none found. Endings, the riddle and the staff roll were checked on screen.
* The judgement calls were put on decision pages with screenshots, the Japanese and options, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Yakouchuu GB (Japan), CRC32 `AA05DAF1`, SHA-1 `f40a651c7d21e37d4f9fa0cbe8460ec674c4a6d0`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `DD135CF5` (Debug Edition `1D83E3EF`).
3. Keep the `.gbc` extension.

**Download:** `yakouchuu-en-1.0.bps` (and the optional `yakouchuu-en-debug-1.0.bps`) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/yakouchuu-v1.0).

**Debug Edition**

The game contains a developers' debug menu that nothing in the original lets you reach. The Debug Edition patch opens it: choose New game, enter a name, then pick "Debug menu". It can start the story at eight chapters and run screen-effect and sound tests, all in English. Some chapter starts drop you mid-story with odd flags; treat it as a curiosity. The standard patch doesn't include it.

**Known issues**

* None known.

**Technical notes (for the curious)**

* The original prints text vertically, one 8x8 tile per character, loading each page's glyphs into VRAM. The patch switches story pages to horizontal text with a narrow font that packs two letters into each tile, 36 letters to a line, and rebuilds every page's glyph list.
* The ROM is expanded from 2 MB to 4 MB: the letter-pair tiles and the 2,981 rebuilt pages live in the new banks.
* The choice cursor and the name printer were patched for horizontal text; menus drawn in columns use English rotated into the same columns, so the game's own cursors work unchanged.

**Changelog**

* **v1.0**: first release.

**Sources consulted**

* Japanese text and furigana: the Game Boy Color ROM itself.
* Staff readings: Athena's credits on MobyGames (Athena no Kateiban: Family Games) and Wikipedia's Yakōchū article.
