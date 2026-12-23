# Gem Gem (Game Boy) - AI English translation patch v1.0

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
* I found no debug menu.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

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
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `C6DAC42C` (SHA-1 `6d9438ea392a5f27def81f5554ec2e64ec83c7cc`).
3. The patched ROM is 128 KB (the original is 64 KB).

**Download:** `gem-gem-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/gem-gem-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Most monsters, the area cards and the ending were reached by forcing them in the emulator.
* It hasn't been tried on real hardware.
* A save made with the Japanese cartridge loads, but its kana name shows as unrelated letters.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
