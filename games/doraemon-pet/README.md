# Doraemon: You & Your Pet's Story (Game Boy Color) - AI English translation patch v1.0

**Doraemon: Kimi to Pet no Monogatari** (ドラえもん きみとペットの物語) is a 2001 Game Boy Color RPG from Epoch, released only in Japan. You and your pet join Doraemon and friends on an adventure, with turn-based battles, a card album and four mini games. It also runs on the original Game Boy.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** all the dialogue, in a new proportional font, with English name entry.
* **Menus and battle:** field menus, items, gadgets, skills, the card album and battle messages.
* **Mini games:** the quiz, eating race, shuffle and memory games, with their signs and rankings.
* **Art:** the title screen, the game over screen and the signs drawn as pictures.

**Good to know**

* Start a new game. A save from the Japanese version loads, but the names typed in Japanese show as odd letters.
* The opening scrolls a little longer than in Japanese, because English uses more letters.
* Some quiz questions and answers are worded shortly to fit the game's boxes.
* Character names follow the Japanese (Nobita, Shizuka, Gian, Suneo), including the default names Toru and Mukku.

**Secrets**

* A developers' debug menu is still in the ROM, with warps, a portrait viewer and a music and sound test. The game never opens it and no button code was found. Its labels are translated.
* No cheat codes were found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* Independent Claude reviewers checked the English against the Japanese and played screens in an emulator. Their findings were fixed.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. Name entry

   ![Name entry](images/03-name.png)

4. Status

   ![Status](images/04-status.png)

5. Battle

   ![Battle](images/05-battle.png)

6. Mini games

   ![Mini games](images/06-mini-games.png)

7. Game over

   ![Game over](images/07-game-over.png)

**How to patch**

Japanese ROM: Doraemon - Kimi to Pet no Monogatari (Japan), CRC32 `2FA46211` (SHA-1 `1fb01a4a492243c1768bdbf5db88fd95d0cc4f59`), 1 MB.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result has CRC32 `7EF2CDAF` and is 2 MB. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `doraemon-pet-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/doraemon-pet-v1.0).

**Known issues**

* A person hasn't played it from start to finish.
* It has been tested in emulators only, not on real hardware.

**Changelog**

* **v1.0**: first release.
