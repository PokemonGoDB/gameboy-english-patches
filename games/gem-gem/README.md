# Gem Gem (Game Boy) - AI English translation patch v1.0.1

**Gem Gem** (ジェムジェム) is a 1991 Game Boy maze game by Graphic Research, published by Vic Tokai, with rock-paper-scissors battles. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The story** and the ending.
* **Menus:** title, save, load and erase, and the "Give up?" prompt.
* **Battles:** all 18 monster names and the battle messages.
* **Items** and level-up messages, the area cards, the staff roll and the sound test.

The title logo was already in English and is unchanged.

**Changes from the original**

* Names can be 8 letters (the original allows 4), typed on an alphabet screen. START finishes the name.
* If you leave the name blank, you are called Ender. The original does not accept a blank name.
* Messages type out a little faster, because the English lines are longer.

**Secrets**

* **Sound test:** start a new game, enter the name `Tamayama` (the composer) and press START.
* **Give up:** press A and B together on the map to restart the area.
* **Soft reset:** A + B + SELECT + START.
* The ROM holds codes for an ending viewer and a level select that need a blank name. The name screen never accepts one, so they can't be used.
* An unused pickup has no name or effect in the original game.
* I found no debug menu.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.
* Codex made the v1.0.1 display fixes. A separate Codex review checked all 275 Japanese and English screenshot pairs.

**Changelog**

* **v1.0.1** aligns numbers and level symbols with the surrounding text. Battle messages, nameplates, pickup text, staff cards and The End are now centered. The script, title art and save format are unchanged.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title menu

   ![Title menu](images/01-title.png)

2. Name entry

   ![Name entry](images/02-name-entry.png)

3. Story

   ![Story](images/03-story.png)

4. Battle

   ![Battle](images/04-battle.png)

5. Level up

   ![Level up](images/05-level-up.png)

6. Saving

   ![Saving](images/06-save.png)

7. Ending

   ![Ending](images/07-ending.png)

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Gem Gem (Japan), CRC32 `A64A8710`, SHA-1 `90a29d7a56f64b596cda1c64c8998b63d12c321e`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `D3C92774` (SHA-1 `349233a7a874dc3cf3daaaff137463cff344608f`).
3. The patched ROM is 128 KB (the original is 64 KB).

**Download:** `gem-gem-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/gem-gem-v1.0.1).

**Testing and save compatibility**

Scripted PyBoy tests included a 90-minute walk from a fresh save. Separate emulator runs selected items, monsters, later areas and the ending to check the text and staff roll. The walk did not solve every room in sequence. Sound Mode checks covered the selectors only.

* Not tested on real hardware.
* Not played through by hand.
* Test saves from the v1.0 English patch loaded in all three slots.
* A save made with the Japanese cartridge loads, but its kana name shows as unrelated letters.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
