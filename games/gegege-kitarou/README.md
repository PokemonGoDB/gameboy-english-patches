# GeGeGe no Kitaro: The Yokai Creator Appears! (Game Boy) - AI English translation patch v1.0.1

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
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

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
2. Apply the patch (to the original ROM, not to a v1.0 one) with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `58617BBB` (SHA-1 `51a40ca87ffc05b604c2aa04129d8babc6f5c302`).
3. The patched ROM is 512 KB (the original is 256 KB) and uses a different cartridge type (MBC5 with battery save).

**Download:** `gegege-kitarou-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/gegege-kitarou-v1.0.1).

**Known issues**

* It hasn't been played start to finish by a person. Later chapters, bosses and the ending were checked by forcing them in the emulator.
* It hasn't been tried on real hardware.
* A list redrawn after a message can show a letter blank for a moment.
* Start a new game. A save made with the Japanese cartridge hasn't been tried.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
