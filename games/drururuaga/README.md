# Seme COM Dungeon: Drururuaga (Game Boy Color) - AI English translation patch v1.0

**Seme COM Dungeon: Drururuaga** (攻めCOMダンジョン ドルルルアーガ) is Namco's 2000 card battle game set in the world of The Tower of Druaga, released only in Japan. Gils, a prince of Babylim and heir of the hero Gilgamesh, builds a deck of spell cards and fights through dungeons to take the enemy's Jewel.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Title menu, original and English](images/01-menu.png)

![Choosing a god, original and English](images/02-gods.png)

![Story dialogue, original and English](images/03-story.png)

![A card's details, original and English](images/04-card.png)

![World map, original and English](images/05-map.png)

![Deck editing, original and English](images/06-deck.png)

**What's translated**

* The story, tutorials and dialogue, battle messages, menus, and the names and descriptions of the cards.
* A new English title logo, redrawn from the Japanese one.
* Writing in pictures, including the world map signs, the story titles and the credits.
* The sound test and the hidden developer screens.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logo was redrawn with OpenAI's Codex.
* The screens were captured in an emulator and an independent AI reviewer checked the script and screens. Its fixes were applied.
* The title logo and the short map signs were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Seme COM Dungeon - Drururuaga (Japan), CRC32 `0B1B928C`, SHA-1 `24b9bea003a5653ff592d3d63f5ac116c1de2d60`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `E3C8BF97`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB, twice the size of the original.

**Download:** `drururuaga-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/drururuaga-v1.0). Apply it to the original Japanese ROM, not to an already patched one.

**Secrets**

* The ROM holds a battle debug menu (movement speed, instant win, enemy AI off and more). No button route to it was found in the released game. It reads in English.
* It also holds developer screens: an ID-check sound test, a save data copy tool and card drop counters.
* Nine picture slots were never filled. They hold a "now in production" placeholder, which reads "Under Construction" in English.
* Japanese sources mention a hard mode after clearing the game, a CG gallery filled by winning link battles, and a special Excalibur after 50 link wins. These have not been checked.

**Known issues**

* The patch has not been tried on a real Game Boy. It was checked in an emulator, mainly in Game Boy Color mode.
* Worlds 5 to 8 and the ending have not been played. Their text was checked from the ROM.
* Link battles and trading were only lightly checked, with two linked emulators.
* "World" is shortened to "Wrld" on the small map signs.

**Technical notes (for the curious)**

* Text is drawn by a new variable-width renderer, and the ROM is expanded from 2 MB to 4 MB.
* The logo and signs are redrawn tile by tile.

**Changelog**

* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* Japanese web pages on the game for its unlockable extras.
