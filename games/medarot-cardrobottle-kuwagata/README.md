# Medarot Cardrobottle: Kuwagata Version (Game Boy Color) - AI English translation patch v1.0

**Medarot Cardrobottle: Kuwagata Version** (メダロット カードロボトル クワガタバージョン) is a *Medarot* (*Medabots*) card game RPG for the Game Boy Color, released only in Japan. You pick up a flyer for a card tournament, build a deck of Medabot parts and Medals, and Robattle your way around town with cards. This patch is for the Kuwagata version only.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Title menu, original and English with the Anims setting](images/01-menu.png)

![Opening conversation, original and English](images/02-story.png)

![Opening the Basic Kit, original and English](images/03-packs.png)

![Before a Robattle, original and English](images/04-vs.png)

![Bet card pledge, original and English](images/05-bet.png)

![The playing field, original and English](images/06-board.png)

![A card in play, original and English](images/07-card.png)

![Rules glossary, original and English](images/08-glossary.png)

![Deck making menu, original and English](images/09-deck.png)

![Town map, original and English](images/10-map.png)

![Super Game Boy border, original and standard edition](images/11-sgb-border.png)

**Turning battle animations off (optional)**

The title menu has a new line, **Anims: On/Off**. Press A on it to switch. It is **On** by default and the game remembers your choice. With Off, card attacks skip their pictures and screen shake and the damage counts quickly; the sounds and messages stay, and battles play out the same. Link battles always play in full.

**Two editions**

* **Standard** uses the English *Medabots* names: Medabot, Robattle, Henry, the Rubberrobo Gang and so on. The title logo reads MEDABOTS.
* **Medarot names** uses the Japanese series names: Medarot, Robottle, Hikaru, the RoboRobo and so on. The title logo reads MEDAROT.

The two are otherwise the same translation. Pick one and apply it to the original Japanese ROM.

**What's translated**

* A new English title logo and card game logo for each edition, redrawn from the Japanese ones.
* The whole script: every conversation, battle message and rule text.
* Card, part, Medal, deck and character names, and the text on the cards.
* Menus, the deck builder, card viewer, town map, battle lettering and other signs drawn as pictures, and the link menus.
* English name entry.
* The Super Game Boy title border (standard edition).
* The ending staff credits (names are written in Roman letters).
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logos were redrawn with OpenAI's Codex.
* An independent AI reviewer checked the English against the Japanese and tested the new setting, and its fixes were applied.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original game. Japanese ROM: Medarot Cardrobottle - Kuwagata Version (Japan), CRC32 `A3735F81`, SHA-1 `26b5516170ea0fa1669cafb9484e1aeb5d2cae6c`.
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `4AAC667C`. The Medarot names edition's has CRC32 `E8646421`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB, twice the size of the original.

**Download:** `medarot-cardrobottle-kuwagata-en-1.0.bps` (Medabots names) or `medarot-cardrobottle-kuwagata-en-medarot-names-1.0.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-cardrobottle-kuwagata-v1.0).

**Secrets and unused content**

* We found no debug menu, sound test or cheat code.
* **Unused content.** Test deck names left over from development, placeholder entries in the name lists, one battle effect picture that no script shows, and "Power Down" and "Mobility Down" pop-ups that nothing seems to call. The test deck names and the pop-ups are translated.

**Known issues**

* The patch has not been tried on a real Game Boy. It was checked in emulators.
* The story was not played from start to finish. Menus, battles and other screens were checked in the emulator.
* Start a new game. A save made on the Japanese game stores names in Japanese, and they show up scrambled in English.
* Link play was tested between two emulators, both running the patched game: starting a link Robattle and sending a card.

**Changelog**

* **v1.0**: first release.
