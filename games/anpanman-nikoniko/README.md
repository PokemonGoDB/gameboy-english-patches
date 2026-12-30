# Go! Anpanman: The Mysterious Smile Album (Game Boy Color) - AI English translation patch v1.0

**Soreike! Anpanman: Fushigi na Nikoniko Album** (それいけ!アンパンマン ふしぎなニコニコアルバム) is a Game Boy Color game released only in Japan, based on Takashi Yanase's *Anpanman*. Baikinman is after your photos, and you walk the town with a camera, fill a 150-picture Smile Album and take to the air in flying mini games. We found no earlier English translation.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** all the dialogue, in a new proportional font, from the opening to the ending.
* **Album:** all 150 names, their page text and the album menus.
* **Menus and games:** the field menu, saving, the warning to parents about erasing, photo sharing and the flying games.
* **Pictures:** the title screen, the album heading, the START, PAUSE, clear and game over signs and the other drawn words.
* **Ending:** the closing pages and the staff roll, with names romanised.

**Good to know**

* Saves carry over: in an emulator, a save made on the Japanese version continues on the English one, and the other way round.
* The game still works on the original Game Boy and on the Super Game Boy, as the Japanese one does.
* Familiar names are used for the main cast (Uncle Jam, Batako, Cheese, Baikinman, Dokin-chan, Melonpanna, Rollpanna). The other food heroes keep their Japanese names.

**Secrets**

* A debug mode is still in the game. On the title screen press Up, Down, Left, Right, START. While walking, hold SELECT and press Up for a map and character viewer, Down for the camera, or Right, Left, A or B for one of the four flying games. Holding B stops random flying games.
* To erase the save, hold Down and SELECT on the title screen and press START.
* No sound test was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer checked the English against the Japanese and played screens in an emulator. Its findings were fixed.
* The patch was checked with scripted routes and forced setups in emulators.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. Field menu, album and an album page

   ![Album](images/03-album.png)

4. Taking a photo

   ![Photo](images/04-photo.png)

5. Flying game

   ![Flying game](images/05-flying.png)

**How to patch**

Japanese ROM: Soreike! Anpanman - Fushigi na Nikoniko Album (Japan), CRC32 `A80EEEAD` (SHA-1 `fe75b7b7a904ce76130d65b67d24e291ba3c2693`), 1 MB.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result has CRC32 `D4818C21` and is 1 MB. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `anpanman-nikoniko-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/anpanman-nikoniko-v1.0).

**Known issues**

* Not tested on real hardware.
* Not played through by hand. The ending and the story events were reached by forcing them in an emulator.
* Sending a photo between two Game Boys fails in the emulator, on the Japanese game exactly as on the English one, so a successful transfer was not seen with two consoles.

**Changelog**

* **v1.0**: first release.
