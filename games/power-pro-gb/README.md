# Power Pro GB (Game Boy) - AI English translation patch v1.1

**Power Pro GB** (パワプロGB, *Pawapuro GB*) is Konami's 1998 Game Boy entry in the Jikkyou Powerful Pro Yakyuu baseball series, released only in Japan. It has the twelve Japanese professional teams with their 1998 rosters, one-player games against the computer, two-player games over the link cable, saved versus records and a colour border on the Super Game Boy.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen on a Super Game Boy, original and English](images/title.png)

![Team select, original and English](images/01-teams.png)

![Game format, original and English](images/02-format.png)

![Game setup, original and English](images/03-setup.png)

![Lineup screen, original and English](images/04-lineup.png)

![Play ball, original and English](images/05-play-ball.png)

![At bat, original and English](images/06-batting.png)

![Name entry, original and English](images/07-name-entry.png)

**What's translated**

* A new English title logo and Super Game Boy border, redrawn to follow the Japanese ones.
* Menus, team and ballpark select, game setup and lineup editing.
* All 312 player surnames, with foreign players under their English names.
* The calls, banners and signs during play, the stat panels and the result screens.
* The two-player screens, the saved records and the erase screen.
* Name entry now types in upper and lower case English letters.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logo and the border were redrawn with OpenAI's Codex.
* The Japanese and English screens were captured side by side, and an independent AI reviewer checked them. Its fixes were applied.
* The judgement calls (the logo, the border, the team emblems and the names) were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Power Pro GB (Japan) (Rev 1), CRC32 `71BEA855`, SHA-1 `ebca3bce624d19a0fa3a92d30a5c543c12541ea4`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `11BFA8A6`.
3. Keep the `.gb` extension.

**Download:** `power-pro-gb-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/power-pro-gb-v1.1).

**Super Game Boy**

The English border is used when the game runs as a Super Game Boy game.

![Title screen with the English Super Game Boy border](images/08-super-game-boy.png)

**Secrets**

* On the title menu, hold A + B + Select to erase the saved versus records. The game asks you to press START to confirm.
* The ROM holds a developer debug screen (`-LONG SCREEN-`) that nothing in the game opens. Its Japanese mode names are translated too.
* No sound test, unlock or cheat code was found.

**Known issues**

* The patch has not been tried on a real Game Boy or a real Super Game Boy. It was checked in emulators, including a Super Game Boy emulation for the border.
* The two-player mode was tested with two linked emulators.
* Some in-play calls are short to fit the game's five-tile window.

**Technical notes (for the curious)**

* Text is drawn by a new variable-width renderer, and each Japanese string is looked up by its own bytes.
* The lettering in graphics (banners, signs, menus, logo and border) is redrawn tile by tile within the original tile budgets.

**Changelog**

* **v1.1**: the pitch names under the mound are no longer cut off (they now read "Fork" and "Palm"), the batter Carreon is spelled correctly, and the name entry heading and the two-player menu entry no longer crowd the edges. Apply it to the original Japanese ROM, not to a ROM already patched with v1.0.
* **v1.0**: first release.

**Sources consulted**

* Japanese text and player rosters: the Game Boy ROM itself.
