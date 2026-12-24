# Animastar GB (Game Boy Color) - AI English translation patch v1.0

**Animastar GB** (アニマスターGB) is a 2001 Game Boy Color racing RPG by AKI and Media Factory, released only in Japan, a follow-up to AKI's Dreamcast game Animastar. You become an Anima racer on the network ANIM@NET: collect and trade electronic creatures called Anima, race them across boards with dice and cards, and work toward the title of Animastar. We found no earlier English translation.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** all the dialogue and mail, in a new proportional font, with English name entry.
* **Anima:** all 159 names and library profiles, skills and special moves.
* **Races:** dice, cards, board messages, link racing and trading.
* **Art:** the title screen, screen headers, link banners and the original Game Boy warning screen.
* **Staff roll:** full names.

**Good to know**

* Start a new game. A save made on the Japanese version keeps its kana player name, which shows as wrong characters.
* The creature names are new: we found no official or fan English names for this game.
* The patched ROM is 4 MB and keeps the .gbc extension.

**Secrets**

* An unused developers' debug menu is still in the game (server event flags, a cheat page and a race event picker). Nothing in the game opens it. Its text is translated.
* Anima Codes, entered from the title screen, are a normal feature and work in English.
* No sound test or button cheat codes were found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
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

Apply `animastar-gb-en-v1.0.bps` to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The patched ROM has CRC32 `01BC6692` and is 4 MB.

You must provide your own copy of the original Japanese game.

**Download:** `animastar-gb-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/animastar-gb-v1.0).

**Known issues**

* A person hasn't played it from start to finish.
* It has been tested in emulators only, not on real hardware.
* Link racing and trading were tested between two copies of the English patch, not with a Japanese cartridge.

**Changelog**

* **v1.0**: first release.
