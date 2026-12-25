# Six Gates Mon Colle Knights GB (Game Boy Color) - AI English translation patch v1.0.1

**Rokumon Tengai Mon-Colle-Knight GB** (六門天外モンコレナイトGB) is Kadokawa's 2000 Game Boy Color RPG based on the *Mon Colle Knights* anime, released only in Japan. Mondo and Rockna travel to Mon World with Professor Hiiragi, collect monsters and race Prince Eccentro to the six Mon Items. We found no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** redrawn in English after the original, with the title menu and the boot copyright screen.
* **Story:** all the dialogue, in a new proportional font.
* **Menus and battle:** field menus, party building, monster stats, items, skills, element and ally combos, and battle messages.
* **Monsters:** every monster and skill name.
* **Extras:** link battle screens, the bonus menu and its pictures, the unused demo screen, the staff roll and the
  notice shown on a Game Boy without color.

**Good to know**

* Names follow the English dub of the anime: Mondo, Rockna, Professor Hiiragi, Prince Eccentro, Batch and Gluko.
* The four dragons' final forms are shortened to fit the name limit: Final Fire Drgn, Win Water Drgn, Emp. Earth Drgn and Sup. Storm Drgn.
* Start a new game. The game stores monster names in your save, so a save made on the Japanese version may show wrong names on some screens. Saves made with v1.0 keep working.

**Secrets**

* After you finish the game, a **Bonus** entry appears on the title menu. It opens a present menu.
* The game still holds the end screen of a trial version, which the released game never shows. It is translated too.
* No debug menu, sound test or button code was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer checked the English against the Japanese and tested the patched game in an emulator. Its findings were fixed.
* The patch was played along scripted routes in PyBoy next to the Japanese game, and link battles were run on two emulated consoles (SameBoy), both using the patch.
* The title logo was drawn by OpenAI's Codex from the original.

**Images** (Japanese first, then English)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-menu.png)

3. Story

   ![Story](images/03-story.png)

4. Battle Manor

   ![Battle Manor](images/04-manor.png)

5. Monster stats

   ![Monster stats](images/05-monster.png)

6. Items

   ![Items](images/06-items.png)

7. Dragon evolutions

   ![Dragon evolutions](images/07-evolution.png)

**How to patch**

Japanese ROM: Rokumon Tengai Mon-Colle-Knight GB (Japan), CRC32 `E48ADF8D` (SHA-1 `ab0a9630c16407549da28ff47ac4da33579975e4`), 2097152 bytes.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result should be CRC32 `B6A3B823` (SHA-1 `57caafa0ce418b8bce6dd98538e6dd096d2ede43`). Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `mon-colle-knight-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/mon-colle-knight-v1.0.1).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* The Kadokawa Shoten logo at start-up stays in Japanese.
* The later chapters were not played through in order. Their text and screens were checked by opening them directly in an emulator.

**Changelog**

* **v1.0.1**: fixed the Race line on the monster screens (split and cut-off words, and two monsters' race left in
  Japanese). Translated four bonus pictures and the unused demo screen. Fixed the start-up copyright text, which was
  very faint, translated the notice shown on a Game Boy without color, fixed the message shown after an item
  restores SP, a missing period and a few small wording slips. Apply this version to the original Japanese ROM,
  not to v1.0.
* **v1.0**: first release.
