# Medarot: Parts Collection 2 (Game Boy) - AI English translation patch v1.0.1

**Medarot: Parts Collection 2** (メダロット パーツコレクション2) is a 1999 Game Boy side game to the first *Medarot* (*Medabots*), released only in Japan. It is the sister game of Parts Collection with the roles swapped: you play Yuuki, a smug rich kid, and go after Paddy, climbing towers, winning Robattles, collecting up to 240 parts and building your own team. It supports the link cable and has a Super Game Boy border.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Opening scenes, original and English](images/01-intro.png)

![Phone menu, original and English](images/02-phone-menu.png)

![Medabot and medal, original and English](images/03-medabot.png)

![Save screen, original and English](images/04-save.png)

![Choosing a team, original and English](images/05-team.png)

![Robattle, original and English](images/06-battle.png)

![Options, original and English](images/07-options.png)

![Super Game Boy border, original and standard edition](images/08-sgb-border.png)

**New in v1.0.1:** fixes a timing fault in v1.0 where a screen that took longer to draw in English could keep old sprites in memory. If you already patched with v1.0, patch a fresh copy of the Japanese ROM with v1.0.1; your save carries over.

**Two editions**

* **Standard** uses the English *Medabots* names: Medabot, Robattle, Henry, Metabee and so on.
* **Medarot names** uses the Japanese series names: Medarot, Robottle, Hikaru, Metal Beetle and so on. The title logo reads MEDAROT.

The two are otherwise the same translation. Pick one and apply it to the original Japanese ROM.

**Skipping battle animations (optional)**

In a Robattle, hold START and press RIGHT to turn the skip on or off; a sound confirms it. It is off every time you turn the game on. With it on, attack animations rush past while messages keep their normal speed, so an attack takes a little over half as long. Battle results are the same either way. Link battles always play in full.

**What's translated**

* A new English title logo for each edition, redrawn from the Japanese one.
* The whole script: every conversation, battle message and item message.
* Medabot, part, move, medal, item and Medafighter names.
* Menus, status screens, the opening notice, the story captions and cutscene lettering drawn as pictures, the link menus and the credits.
* The hidden options menu and the unused test screens.
* The Super Game Boy border (standard edition), which now says MEDABOTS and CRAYFISH.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the new lines from the Japanese in the ROM. Lines the two games share come from our translation of the first Parts Collection. The title logos were redrawn with OpenAI's Codex.
* An independent AI reviewer checked the English against the Japanese, and another checked the screens. Their fixes were applied.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original game. Japanese ROM: Medarot - Parts Collection 2 (Japan) (SGB Enhanced), CRC32 `89F94482`, SHA-1 `edd74afbfca5e3d3366fb231c4bedd80fcf8a81e`.
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `CE6F439A`. The Medarot names edition's has CRC32 `CB919BE3`.
3. Keep the `.gb` extension. The patched ROM is 1 MB, twice the size of the original, and uses an MBC5 mapper.

**Download:** `medarot-pc-2-en-1.0.1.bps` (Medabots names) or `medarot-pc-2-en-medarot-names-1.0.1.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-pc-2-v1.0.1).

**Secrets and unused content**

* **Hidden options menu.** On the title screen, hold SELECT and press START. It has a music test, a sound effect test and Erase Data.
* **Unused screens.** The ROM also holds a sound test, a map and message test and a story, event and level select that nothing in the game opens. Their text is translated.
* **Shop and lottery.** The ROM holds the same shop and lottery text as the first game. We found no way to open them there, so they look unused.
* **Soft reset:** A + B + SELECT + START. We found no cheat code.

**Known issues**

* The patch has not been tried on a real Game Boy. It was checked in emulators.
* The story was not played from start to finish. The opening, menus, battles and link screens were checked in the emulator.
* Start a new game. A save made on the Japanese game stores names in Japanese, and they show up scrambled in English.
* Link play (a friendly Robattle, a part trade and a serious Robattle) was tested between two emulators, both running the patched game.
* The company logos are unchanged. The Medarot names edition keeps the original Super Game Boy border.

**Sources consulted**

* Japanese text: the ROM itself.
* Medabot and part names follow the [Medabots team's English translation of the first Medarot](https://github.com/Medabots/medarot1) where it has them.
