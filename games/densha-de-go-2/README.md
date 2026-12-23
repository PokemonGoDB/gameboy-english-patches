# Densha de Go! 2 (Game Boy Color) - AI English translation patch v1.2

**Densha de Go! 2** (電車でGO!2, "Go by Train! 2") is the Game Boy Color version of Taito's train driving sequel, released only in Japan. You take one of ten runs on lines across Japan, from the HK100 on the Hokuhoku Line to the Sonic limited express in Kyushu, keep to the timetable, obey signals and speed limits, and stop on the mark. It also has a picture book of 100 trains.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Main menu, original and English](images/01-menu.png)

![Train select, original and English](images/02-train-select.png)

![Station map, original and English](images/03-stations.png)

![Driving, original and English](images/04-driving.png)

![Station results, original and English](images/05-results.png)

![Drive rating, original and English](images/06-rating.png)

![Picture book, original and English](images/07-picture-book.png)

**What's translated**

* The title logo, which now reads DENSHA de GO!2, also on the warning a non-Color Game Boy shows.
* Menus, game setup, rankings and the scrolling announcements.
* Train select, the departure board and the station maps.
* The driving screen: pop-up warnings, the track-side signs and signal panels, and the pause menu.
* Station results, the drive rating and the grades (now A, B, C and F).
* All 100 picture book pages, plus its movie, music and print screens.
* The photo and stamp screens and the staff roll.

Station names are written without macrons.

**How it was made: AI translation, independent checks, human decisions**

* The game has no text engine: every word is drawn as a picture. Claude redrew those pictures in English.
* The Japanese and English screens were captured side by side with the same inputs, and an independent reviewer checked them. Its fixes were applied.
* All ten trains were driven to the end of their routes by an emulator script to look for any sign that had been missed.
* The judgement calls (grades, the departure call and name readings) were put on a decision page with screenshots, and I decided each one by hand.

**Title logo**

The English title logo comes from Gio-74's [logo add-on](https://github.com/mariovirgili/Gameboy-AI_Translation/releases/tag/DenshaDeGoLogosGBC_1.0), made with AI (drawn by Gemini, fitted to the game by Claude). It is redrawn in grey here for the non-Color warning screen. Thank you!

**How to patch**

1. Get your own copy of the original Japanese ROM: Densha de Go! 2 (Japan), CRC32 `B72603FC`, SHA-1 `63bcca7177712a9bc6f032c83c2e129d9b9af0fa` (the GoodGBC `[C][!]` dump).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `16EA955B`.
3. Keep the `.gbc` extension. The game runs on Game Boy Color only.

**Download:** `densha-de-go-2-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/densha-de-go-2-v1.2).

**Secrets**

* **Sound test:** Picture Book, then Music. It plays music and sound effects by number.
* **Unused content:** data left over from the first Densha de Go! (its route select, a hidden route message and four train cards) is still in the ROM. No screen shows it, so it is left in Japanese. A route card for the Series 200 Shinkansen that no train uses is translated.
* No debug menu or button code was found.

**Known issues**

* Name entry after a ranking record and the message for collecting all 122 stamps could not be reached in play, so they were checked only as graphics.
* Long routes, endings and the full picture book were checked with an emulator script and an edited save, not by playing them through by hand.
* Printing to a Game Boy Printer was not tested.
* The patch has not been tried on real hardware.

**Technical notes (for the curious)**

* All text is tile graphics, redrawn in place. The ROM stays 8 MB.

**Changelog**

* **v1.2**: the title screen logo is now in English, also on the warning a non-Color Game Boy shows. Patch your original Japanese ROM again; you can keep your save.
* **v1.1**: the labels on the station results screen now line up with their values, and one staff name reading is corrected. Patch your original ROM again; saves carry over.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
