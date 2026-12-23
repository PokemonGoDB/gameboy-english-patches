# Densha de Go! (Game Boy Color) - AI English translation patch v1.2

**Densha de Go!** (電車でGO!, "Go by Train!") is the Game Boy Color version of Taito's train driving game, released only in Japan. You drive four real lines (San'in, Keihin-Tohoku, Tokaido and Yamanote), keep to the timetable, obey signals and speed limits, stop on the mark at each station, and collect station stamps.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Route select, original and English](images/01-route-select.png)

![Train description, original and English](images/02-train.png)

![Station map, original and English](images/03-stations.png)

![Driving, original and English](images/04-driving.png)

![Driving report, original and English](images/05-drive-report.png)

![Station stamp, original and English](images/06-stamp.png)

**What's translated**

* The title logo, which now reads DENSHA de GO!, also on the warning a non-Color Game Boy shows.
* Menus, options, settings, sound test, name entry, passwords and score rankings.
* Route select, train descriptions, the departure board and the station maps.
* The driving screen: pop-up warnings, track-side signs, signal captions and the pause menu.
* Station results, the driving report, the grades (now A, B, C and F), time up, continue and the tips on the game over screen.
* The station stamp rally: all the stamps, the station lists, the stamp pages and the completed book.
* The endings and the staff roll.

Station names are written without macrons, and line names drop "Main" where space is tight.

**How it was made: AI translation, independent checks, human decisions**

* The game has no text engine: every word is drawn as a picture. Claude redrew those pictures in English.
* The Japanese and English screens were captured side by side along every route and menu, and an independent reviewer checked them. Its fixes were applied.
* The judgement calls (grades and name readings) were put on a decision page with screenshots, and I decided each one by hand.

**Title logo**

The English title logo comes from Gio-74's [logo add-on](https://github.com/mariovirgili/Gameboy-AI_Translation/releases/tag/DenshaDeGoLogosGBC_1.0), made with AI (drawn by Gemini, fitted to the game by Claude). It is redrawn in grey here for the non-Color warning screen. Thank you!

**How to patch**

1. Get your own copy of the original Japanese ROM: Densha de Go! (Japan), CRC32 `14375072`, SHA-1 `9661a5cfa2dc4fedbca1f15b69cf81a3fc7fc097` (the GoodGBC `[C][!]` dump).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `5B6F0D60`.
3. Keep the `.gbc` extension. The game runs on Game Boy Color only.

**Download:** `densha-de-go-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/densha-de-go-v1.2).

**Secrets**

* **Sound test:** in OPTIONS.
* **Passwords:** OPTIONS, then Password, shows one of four 10-letter passwords, a different one each time you clear the routes: `NYCEBFRORT`, `GEDSNAYEDO`, `GINTNNEODB`, `MTI_LRDAES`.
* **Full Yamanote loop:** after clearing the game, at route select put the cursor on the Yamanote Line, hold SELECT and press A.
* No debug menu, cheat code or unused text was found.

**Known issues**

* The endings, the staff roll, the completed stamp book and the hidden loop were checked in the emulator by jumping to them, not by clearing the game.
* The patch has not been tried on real hardware.

**Technical notes (for the curious)**

* All text is uncompressed tile graphics, redrawn in place. The ROM stays 4 MB and no game code is changed.

**Changelog**

* **v1.2**: the title screen logo is now in English, also on the warning a non-Color Game Boy shows. Patch your original Japanese ROM again; you can keep your save.
* **v1.1**: the Hard difficulty setting was labelled "Easy" and Easy was left in Japanese; both now read correctly. "sec" no longer touches the numbers on the results screen, and one staff name's reading is corrected. Patch your original Japanese ROM again; you can keep your save.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
