# Robot Poncots: Comic Bom Bom Special Version (Game Boy Color) - AI English translation patch v1.0.4

**Robot Poncots: Comic Bom Bom Special Version** (ロボットポンコッツ コミックボンボンスペシャルバージョン) is the Comic BomBom magazine's Game Boy Color edition of Hudson Soft and Red's robot-collecting RPG. You take over your grandfather's company, collect and upgrade Robopon, and battle your way up the island. It is built on **Moon Version**, with its own story lines, guests and place names, and it stayed in Japan.

> **Check your ROM:** this patch is for the Game Boy Color Comic Bom Bom Special Version (CRC32 `4AA209CD`). The Game Boy *Sun Version - Comic Bom Bom Special Version* (CRC32 `857B4019`) is a different game with [its own patch](https://github.com/PokemonGoDB/gameboy-english-patches/tree/main/games/robopon-bombom).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Dialogue](images/01-dialogue.png) ![Main menu](images/02-menu.png)
![Status](images/03-status.png) ![Robot data](images/04-data.png)
![Shop](images/05-shop.png) ![Battle](images/06-battle.png)

![A guest from Comic BomBom](images/08-new-guest.png)

**What's translated**

* The whole story script, including the lines only this edition has, and the Robopon and item descriptions.
* Menus, battle messages, shop, name entry and the GB KISS screens.
* The names of the Robopon, parts, moves and items, using the official US *Sun Version* names and terms wherever it has them.
* The title logo (redrawn) and the staff credits.
* The hidden debug menu.

The story is our own translation from the Japanese, shared with our Moon Version patch wherever the two games use the same text. A few crude or insulting lines are toned down.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text from the Japanese in the ROM and did the hacking: an English font and a 2 MB ROM with room for the text.
* The lines new to this edition were read by an independent Claude reviewer against the Japanese, and its fixes were applied.
* The new story messages were shown in the game's own text box, and menus, battles, all 168 robot data pages and the staff credits were checked in an emulator against the Japanese game.
* The title logo is the same as Moon Version's, redrawn with Codex.
* A second independent Claude review with debugging tools checked the built ROM, and its faults were fixed in v1.0.1. A third checked the v1.0.2 fixes.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**Secrets**

The retail game has a button code for the developers' debug menu. On the title screen press **Up, Up, Down, Left, Right, Select, Right, Down**, then **Start**. Hold each button for about a second and let go for about a second. A **Debug** entry appears on the start menu, with field, sprite, world map and continue tests, test battles, a shop and elevator menu and ready-made test save files. Some entries do nothing visible or need a second console. Back up your save before trying it.

![Debug menu](images/07-debug-menu.png)

The ROM also holds a Kodansha copyright line that the game loads but never shows.

**How to patch**

1. Get your own copy of the original Japanese ROM: Robot Poncots - Comic Bom Bom Special Version (Japan), CRC32 `4AA209CD`, SHA-1 `79d1eda07e792497506ff1494e5222db2a52702f` (1 MB).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 2 MB, with CRC32 `EFB9D121` and SHA-1 `9f499a01c18e635f890d7c26c430a72a007fe3d0`.
3. Keep the `.gbc` extension.

The game uses Hudson's HuC3 cartridge chip (clock and infrared), so use an emulator that supports HuC3, such as mGBA.

**Download:** `robopon-bombom-gbc-en-1.0.4.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/robopon-bombom-gbc-v1.0.4).

**Known issues**

* Names typed in the Japanese game show as other letters if you carry that save over to the patch.
* Not tested on real hardware.
* Not played through by hand.
* Link battles, trades and the link mode menus were tested on two emulated consoles. A GB KISS transfer over infrared was not tested.
* We did not reach the single-player battle menus, magnet capture, level-up, Volt and gold messages in battle, the full elevator list, job dispatch and its area names, the job report or the status page with other software sets. Link battles were tested only partway through.
* The story messages were checked one by one. The automated new-game test covers the opening and field menus. We also loaded a save from the previous patch.

**Technical notes (for the curious)**

* The ROM is expanded from 1 MB to 2 MB, and the English script is moved into the new banks.
* Some menu boxes are wider than in the original to fit English words.

**Changelog**

* **v1.0.4**: if you patched with an earlier version, apply v1.0.4 to a fresh copy of the original ROM. In-game saves still work.
  * The lab's upgrade question and upgrade message were garbled. Both now read correctly.
  * In battle, the "Which Robopon?" question is now split over two rows so it fits its box.
  * Six-letter names now fit inside the lab's party list after an upgrade.
  * The upgrade preview shows a colon after the new name. If the robot lacks energy, the panel says “Energy too low!”
  * Five-letter software names keep the "v" before the version number (for example "WATERv2", not "WATER2").
  * On the robot status page, the Move list no longer leaves old letters behind when it scrolls.
  * The "Lv" mark on the Robopon list and in battle reads more clearly.
  * The return time on the job screen no longer ends with a stray period.
  * In the link battle stage menu, the names and descriptions now fit their boxes.
  * The GB KISS menu says "Swap" so that the word fits its box.
  * Link refusal messages and one job report no longer lose their last period, and one GB KISS line is reworded.
  * The description of the REGULAR item no longer runs over the list below it.
  * A "Just a sec" message and a "Student" label no longer show as stray letters.

* **v1.0.3**: matches the wording of the other Robopon patches. If you patched with an earlier version, apply v1.0.3 to a fresh copy of the original ROM. In-game saves still work.
  * Battle lines read more naturally ("NORI used / ELCMAGNET!", "Defiant now!", "Berserk").
  * Star signs on the birthday screen are no longer cut to a few letters (only Sagittarius and Capricorn are still shortened), and "Water" is spelled in full.
  * The start signal in races now fits its box ("Go!").
  * A few lines reworded ("Parts Shop", "Locker Room" and a shout).
* **v1.0.2**: fixes the level-up box running past its border, a stray digit left in the software list after scrolling, speed values that could show an extra zero in Part > Equip, a failed capture that said the enemy got away, battle swap messages that ran into the menu, and two lines that still spelled out Japanese cries. If you patched with an earlier version, apply v1.0.2 to a fresh copy of the original ROM. In-game saves should still work.
* **v1.0.1**: fixes six short menu and message lines that showed the wrong English (including the closing hour of one place, which is 6 P.M.) and the arrow, belt and times symbols. If you patched with v1.0, apply v1.0.1 to a fresh copy of the original ROM. In-game saves should still work.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names and terms: the US release of *Robopon Sun Version*.
