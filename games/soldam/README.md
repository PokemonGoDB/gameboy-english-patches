# Soldam (Game Boy) - AI English translation patch v1.1

**Soldam** (ソルダム) is a 1993 Jaleco falling-block puzzle game for the Game Boy. You drop blocks of four fruit, and completing a row turns the fruit trapped between two of a colour into that colour. It has a normal mode, a Rod-Land mode with enemies to beat and a two-player versus mode over the link cable. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The mode select screen and the level select panel.**
* **The enemy names** in Rod-Land mode, including the large boss introductions.
* **The round shouts** in versus mode.
* **The ending:** Sekiro's speech, the story, the end card and the names in the staff roll.
* **The hidden music mode and the hidden second ending.**

The title logo was already in English. The small katakana reading beside it is kept.

**Names**

The boss is **Sekiro** and the fairy sisters are **Rit** and **Tam**, from Rod-Land. Enemy names follow Rod-Land's English fan names where there are any, and are otherwise romanised and shortened to fit.

**Secrets**

These were checked in an emulator.

1. **See the ending:** on the title screen press **Up, Down, Left, Right, Select, Start**.
2. **Music mode:** on the title screen press **Down, Up, Down, Up, Select, B**. Left and Right pick a tune or sound effect and A plays it.
3. **Hidden second ending,** a tribute to the voice actress and singer Kasahara Hiroko: in music mode choose `02` and press A, choose `19` and press A, then enter:
   Up, Up, Down, Down, Left, Left, Right, Right, Select, Select, Up, Up, Down, Down, Left, Left, Right, Right, B, B, Up, Down, Left, Right, Select, Up, Down, Left, Right, B, Select, Right, Left, Down, Up, B, Right, Left, Down, Up, Select, Select, Right, Right, Left, Left, Down, Down, Up, Up, B, B, Right, Right, Left, Left, Down, Down, Up, Up, Start.

I found no debug menu or level select.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation, lettering and hacking.
* An independent Claude reviewer checked the screens and the English.

**Changelog**

* **v1.1**: the enemy name CLANGCLACK no longer touches the frame of its name box.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Mode select

   ![Mode select](images/01-mode-select.png)

2. Level select

   ![Level select](images/02-level-select.png)

3. Rod-Land mode

   ![Rod-Land mode](images/03-rod-land.png)

4. Versus mode

   ![Versus mode](images/04-versus.png)

5. Ending speech

   ![Ending speech](images/05-ending-speech.png)

6. Ending story

   ![Ending story](images/06-story.png)

7. The end

   ![The end](images/07-the-end.png)

8. Staff roll

   ![Staff roll](images/08-staff.png)

9. Music mode

   ![Music mode](images/09-music-mode.png)

10. Boss introduction

    ![Boss introduction](images/10-boss.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Soldam (Japan), CRC32 `7C5AEC86`, SHA-1 `b50a35a605baefba743819c2f0f3a494eaec4e11`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `8FB24E08` (SHA-1 `4f57cc62506c82368aae0e579bb32008b74ccfd0`).
3. The patched ROM is 256 KB (the original is 128 KB).

**Download:** `soldam-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/soldam-v1.1).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* The endings were reached with the codes above, not by clearing the game.
* On level 6 a couple of letters of the boss's name blink out for a moment as it slides past the boss (the Game Boy's sprite limit).
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
