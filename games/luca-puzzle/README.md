# Luca's Puzzle Adventure (Game Boy Color) - AI English translation patch v1.0

**Luca's Pocket Puzzle Adventure!** (ルーカのぱずるで大冒険!) is a 1999 Game Boy Color puzzle game by Human, released only in Japan. A young dolphin called Luca is swept away from home by a typhoon and solves Number Place (sudoku) puzzles to get back to Mom.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title, original and English](images/01-title.png)

![Intro, original and English](images/02-story.png)

![Menu, original and English](images/03-menu.png)

![Rules, original and English](images/04-rules.png)

![Dolphin show, original and English](images/05-dolphin-show.png)

![Ending, original and English](images/06-ending.png)

![Super Game Boy border, original and English](images/07-super-game-boy.png)

**What's translated**

* The title logo and the Super Game Boy border.
* The intro story and the ending.
* The menus, the rules and the five extra-game manuals.
* The save, erase and recovery messages, the Extra 100 screen and the extras list.
* The drawn banners: puzzle cleared, stage cleared, the dolphin show sign and PERFECT!

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game and redrew the lettering. The title logo and the border sign were redrawn from the originals by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator. Some, such as the ending, were reached by forcing the game into them. Nobody has played it through from start to finish, and real hardware is untested.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Luca no Puzzle de Daibouken! (Japan), CRC32 `3AEBFAD8`, SHA-1 `3c06fe05909ad632b761c6a1c00bc69da81aa358`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `561A3805`.
3. Keep the `.gbc` extension. The patched ROM is the same size (512 KB) and uses the same MBC5 mapper.

**Download:** `luca-puzzle-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/luca-puzzle-v1.0).

**Secrets**

* **Erase the save:** hold A + B + Up while turning the game on.
* **Soft reset:** Select + Start.
* **Second round:** clear all 50 stage puzzles and the title screen gets a big "2". Some emulators show it on a brand new save too.
* **Unused content:** a leftover test menu is in the ROM, but nothing opens it. No sound test or debug menu was found.
