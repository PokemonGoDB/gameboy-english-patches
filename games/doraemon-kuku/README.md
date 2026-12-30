# Doraemon's Study Boy: Times Tables (Game Boy Color) - AI English translation patch v1.0

**Doraemon no Study Boy: Kuku Game** (ドラえもんのスタディボーイ 九九ゲーム) is a Game Boy Color learning game, released only in Japan. Doraemon helps you learn your times tables with games, quizzes, spoken drills and timers.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Lessons:** the instructions, the introduction and every quiz explanation, in a new proportional font.
* **Practice:** all 81 lines of the times tables are written in English as they are read out.
* **Games, quizzes and clocks:** menus, buttons, signs and results.
* **Art:** the title screen and the words drawn as pictures.

**Fixed from the original**

* Opening and quitting the clocks quickly could freeze the Japanese game on a white screen. The patched game does not.

**Good to know**

* The recorded voice is still Japanese. The English line on screen says the same sum.
* The game is for the Game Boy Color. A monochrome Game Boy shows a notice, which is translated.

**Secrets**

* A sound test is still in the ROM. No menu opens it and no button code was found. Its heading is translated.
* The ROM also holds a "Movie Room" button, a Shogakukan banner and pieces of an earlier logo that no screen shows. They are translated too.
* No cheat codes were found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* Codex drew the title screen.
* Independent Claude reviewers checked the English against the Japanese and played screens in an emulator. Their findings were fixed.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-menu.png)

3. Introduction

   ![Introduction](images/03-intro-lesson.png)

4. Instructions

   ![Instructions](images/04-instructions.png)

5. Practice

   ![Practice](images/05-practice.png)

6. Games

   ![Games](images/06-games.png)

7. Clocks

   ![Clocks](images/07-clocks.png)

**How to patch**

Japanese ROM: Doraemon no Study Boy - Kuku Game (Japan), CRC32 `A8A353D8` (SHA-1 `9b5c8b89b6e69d3803fbd43b2fe5130ad6d2f50b`), 1 MB.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result has CRC32 `00E2064C`. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `doraemon-kuku-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/doraemon-kuku-v1.0).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.0**: first release.
