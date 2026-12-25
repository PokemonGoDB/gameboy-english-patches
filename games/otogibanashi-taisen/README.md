# Otogibanashi Taisen (Game Boy) - AI English translation patch v1.0.2

**Otogibanashi Taisen** (おとぎ話大戦, "Fairy Tale Wars") is Yojigen's 1995 role-playing game for the Game Boy, with Super Game Boy support, released only in Japan. Ogres are rewriting the old Japanese folk tales so that they win. A bear cub jumps out of your storybook and pulls you inside, where you gather Kintaro, Momotaro, Urashima Taro and Issun-boshi and set the stories right.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![New Story](images/01-new-story.png) ![Name entry](images/02-name-entry.png)
![Opening](images/03-opening.png) ![The bear cub](images/04-bear.png)
![On the road](images/05-field.png) ![Status](images/06-status.png)
![Equipment](images/07-equip.png) ![Battle](images/08-battle.png)
![Damage](images/09-damage.png)

Super Game Boy border:

![Super Game Boy border](images/10-sgb-border.png)

**What's translated**

* The whole script: the opening, every conversation, battle and shop messages, choices, the story recap pages and the ending.
* Menus and system text: the file screens, settings, name entry, status, equipment, items, the map, the battle menus and every item and monster name.
* A variable-width English font. Name entry takes Latin letters and digits.
* Graphics: the title logo and the ending word on the closing book.

No official or fan English name was found for the game, so the title screen reads "Fairy Tale Wars".

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: the font, a larger ROM with room for the English, and the redrawn graphics. The title lettering was drawn with OpenAI's Codex from the Japanese original.
* The script was revised in a second pass against the Japanese. A separate Claude reviewer then spot-checked it and tested the game before release.
* Every message in the game was shown in the dialogue window in an emulator. Menus, battles, shops, name entry, saving and loading, and the other side screens were checked the same way.
* The game was searched for debug menus and secrets. No cheat code, sound test or reachable debug menu was found. There is one unused developer routine that fills your bag with items, and two shop lines the game never shows.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Otogibanashi Taisen (Japan), CRC32 `98500521`, SHA-1 `49176ced7152d6d411db1aa77d7a131f46e7a081` (256 KB, Super Game Boy enhanced).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 512 KB, with CRC32 `490A7FF8` and SHA-1 `c526989d372e218233fa5bb93d7dcb6cd97f9cec`.
3. Keep the `.gb` extension.

**Download:** `otogibanashi-taisen-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/otogibanashi-taisen-v1.0.2).

**Known issues**

* The patched ROM uses a different cartridge type (MBC5 with 8 KB of save RAM instead of MBC2). Saves from the original game load, but a name typed in Japanese shows as scrambled letters.
* Not played through by hand. A scripted playthrough covers the opening and the first stretch of the hills; later scenes were checked by showing them directly in an emulator.
* Not tested on real hardware.

**Technical notes (for the curious)**

* The patch adds a variable-width English font drawn into background tiles, and moves the English script and recompressed screens into new ROM banks.

**Changelog**

* **v1.0.2**: closing the map no longer leaves the field menu blank, the file list no longer cuts off "Level" after a restart, long item and equipment lists no longer overwrite other names, scrolling the Sell list keeps the shopkeeper’s question intact, one line of the story no longer scrolls away before it can be read, prices and stats line up with their labels, and three small text errors are fixed. Saves from v1.0 and v1.0.1 carry over.
* **v1.0.1**: names no longer touch the party portraits, and closing the field menu with companions no longer blanks part of its frame. Saves from v1.0 carry over.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
