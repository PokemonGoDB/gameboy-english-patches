# GeGeGe no Kitaro: The Yokai Creator Appears! (Game Boy) - AI English translation patch v1.0.2

**GeGeGe no Kitaro: The Yokai Creator Appears!** (ゲゲゲの鬼太郎 妖怪創造主現る!) is a 1996 Game Boy role-playing game by Bandai, based on Shigeru Mizuki's manga and Toei's anime. Kitaro battles other yokai and recruits them to fight beside him. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The story**, all four chapters and the ending.
* **Battles:** commands, attack names, messages and the status marks beside a name.
* **Menus:** title menu, travel destinations, settings, yokai, items, the yokai picture book and saving.
* **Names:** 171 yokai, attacks and items.
* **Title screen:** redrawn in English, on the Game Boy and the Super Game Boy.

**Changes from the original**

* Text uses a proportional font, so more fits in each window.
* The yokai keep their Japanese names (Medama-Oyaji, Sunakake-Baba, Nezumi Otoko and so on).
* Status marks: PZ (numb), PS (poison), BL (dazzled), BD (bound), KO (fainted) and CR (turned to crystal).
* Chapter cards say "Chapter" where the Japanese says "Scenario".
* Two townspeople who are unnamed in Japanese are called Ender and Clark.

**Secrets**

* **After the ending:** the game explains four ways to go on, including a New Game Plus where Kitaro stays strong.
* **Save shortcut:** press A and B together on the last page of that explanation to go straight to saving.
* I found no debug menu, sound test or cheat code.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* For the original release, an independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* Codex rechecked v1.0.1 in PyBoy and made the v1.0.2 fixes.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.2** restores the full menu after you leave Settings and fixes the picture book in the field and on the title menu. Names and descriptions stay intact when you switch pages. Item counts, levels and HP bars now move with their names as you scroll. The reserve question stays readable when you change pages or open and close the action menu. Using or tossing an item clears the previous prompt. Suiko’s fourth move now reads “Judo Throw” in Stats and battle. Switching skills clears the entire previous type label.
* **v1.0.1**: the travel destination box at map exits and the Yes/No box for the roof stairs showed garbled characters in v1.0. Both are now in English. v1.0 saves carry over.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen and title menu

   ![Title screen](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. Battle and recruiting a yokai

   ![Battle](images/03-battle.png)

4. Menu

   ![Menu](images/04-menu.png)

5. Yokai picture book

   ![Picture book](images/05-book.png)

6. Travel destinations

   ![Destinations](images/06-destinations.png)

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Gegege no Kitarou - Youkai Souzoushu Arawaru! (Japan) (SGB Enhanced), CRC32 `28E507B0`, SHA-1 `fa52c8f0bb31e25be829c7d4f52a7f4db1d5ef5b`.
2. Apply the patch to the original Japanese ROM with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `3F5901F5` (SHA-1 `437a6ce9e23cf239128b8a51d3a3da0665c81aa3`).
3. The patched ROM is 512 KB (the original is 256 KB) and uses a different cartridge type (MBC5 with battery save).

**Download:** `gegege-kitarou-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/gegege-kitarou-v1.0.2).

**Known issues**

* Not played through by hand.
* Not tested on real hardware.
* Scripted emulator play covered the opening through the first cave. Later screens, including the ending and high-level skills, were checked with forced game states.
* Test saves from the Japanese game, v1.0.1 and v1.0.2 loaded in PyBoy. Back up your save before patching.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
