# Animastar GB (Game Boy Color) - AI English translation patch v1.0.1

**Animastar GB** (アニマスターGB) is a 2001 Game Boy Color racing RPG by AKI and Media Factory, released only in Japan, a follow-up to AKI's Dreamcast game Animastar. You become an Anima racer on the network ANIM@NET: collect and trade electronic creatures called Anima, race them across boards with dice and cards, and work toward the title of Animastar. We found no earlier English translation.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** all the dialogue and mail, in a new proportional font, with English name entry.
* **Anima:** all 159 names and library profiles, skills and special moves.
* **Races:** dice, cards, board messages, link racing and trading.
* **Art:** the title screen, screen headers, link banners and the original Game Boy warning screen.
* **Staff roll:** full names.

**Good to know**

* Japanese saves and link trades retain voiced and small katakana such as ジ, ボ and ッ. Some letters switch between hiragana and katakana. For example, ケンジ appears as ケんジ.
* The creature names are new: we found no official or fan English names for this game.
* The patched ROM is 4 MB and keeps the .gbc extension.

**Secrets**

* An unused developers' debug menu is still in the game (server event flags, a cheat page and a race event picker). Nothing in the game opens it. Its text is translated.
* Anima Codes, entered from the title screen, are a normal feature and work in English.
* No sound test or button cheat codes were found.
* The ROM holds a leftover turn order banner with Japanese lettering and the caption "DECIDE OF THE TURN". We found nothing that shows it, so it is unchanged.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game and built the patch. Codex worked on names, link play and text layout in v1.0.1.
* An independent Claude reviewer checked the English against the Japanese and the screens in an emulator. Its findings were fixed.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry

   ![Name entry](images/02-name.png)

3. Entry map

   ![Entry map](images/03-entry-map.png)

4. Before a race

   ![Deciding who goes first](images/04-first-turn.png)

5. A chance card

   ![Chance card](images/05-chance-card.png)

6. Your Anima

   ![My Anima](images/06-my-anima.png)

7. Racing link

   ![Racing link](images/07-racing-link.png)

8. Settings

   ![Settings](images/08-settings.png)

**How to patch**

Japanese ROM: Animastar GB (Japan), CRC32 `B14920F0` (SHA-1 `4f141e012fc46cab0dd36655c2548dfaed0a862f`), 2 MB.

Apply `animastar-gb-en-v1.0.1.bps` to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The patched ROM has CRC32 `5F44636A` and is 4 MB.

You must provide your own copy of the original Japanese game.

**Download:** `animastar-gb-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/animastar-gb-v1.0.1).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* **If a saved name can be read as English or Japanese, the patch uses the English reading.** This preserves names from English v1.0 saves. Some Japanese saves and link partners use the same codes for hiragana, even in names with digits, capitals or symbols. For example, さとし appears as “ktl” and あい2 as “ab2”.
* We tested link races and trades in SameBoy with two English copies and with one English and one Japanese copy. The Japanese game displays English lowercase letters as hiragana.

**Changelog**

* **v1.0.1**:
  * Fixed a link error during races with the Japanese game.
  * The name cursor skips blank spaces on the symbol and number pages. You can enter a double quote.
  * Aligned level numbers with LV and separated Anima names from their status icons.
  * Separated text from window borders and player names from portraits. Centered glossary headings.
  * Restored the red cost bars on the Special page and aligned Anima Data values with their units.
  * Added space around names in race headers and chat portraits.
  * Kept lowercase letters clear of the next line in races, Anima Data and the glossary.
  * Fixed clipped lines in the Level, Chance Card and Virtual Link glossary entries.
  * Japanese names with a long vowel mark now keep their kana. For example, こーた appears as コータ.
  * Fixed the messages for a stolen or discarded card (wide gap, missing quote mark, stray apostrophe).
  * Translated a leftover word ("But") and the labels on the Hacking screen.
  * Fixed a letter that could come out garbled, and lines hidden under the continue arrow.
  * Fixed a white or black box beside your name on the race records.
  * Names made of four or more letters in a row (such as "abcd") no longer come out as junk.
  * Translated two lines that were still in Japanese (Pierre's greeting and a gasp) and the "please wait" box shown while runners are picked.
  * Three small script corrections.
  * Tab labels no longer paint over their frames, and one card's question mark no longer sits on its own.
  * Fixed letters disappearing from Japanese names on Continue, in dialogue, on race records and in trades.
* **v1.0**: first release.
