# Robopon: Moon Version (Game Boy Color) - AI English translation patch v1.0.2

**Robopon: Moon Version** (ロボットポンコッツ ムーンバージョン) is a 1999 robot-collecting RPG by Hudson Soft and Red. You take over your grandfather's company, collect and upgrade Robopon, and battle your way up the island. It is the third version of the game whose **Sun Version** was released in the US as *Robopon Sun Version*. Moon Version itself stayed in Japan.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Dialogue](images/01-dialogue.png) ![Main menu](images/02-menu.png)
![Status](images/03-status.png) ![Robot data](images/04-data.png)
![Shop](images/05-shop.png) ![Battle](images/06-battle.png)

**What's translated**

* The whole story script and the Robopon and item descriptions.
* Menus, battle messages, shop, name entry and the GB KISS screens.
* The names of the Robopon, parts, moves and items, using the official US *Sun Version* names and terms wherever it has them.
* The title logo (redrawn) and the staff credits.
* The hidden debug menu.

The story is our own translation from the Japanese. It was compared with the official US *Sun Version* script, which tells the same story, as a check on meaning; the US text is not reused. A few crude or insulting lines are toned down.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text from the Japanese in the ROM and did the hacking: an English font and a 2 MB ROM with room for the text.
* The script was read by an independent Claude reviewer against the Japanese, and its fixes were applied.
* Automated sweeps showed every story message in the game's own text box, and menus, battles, all 168 robot data pages and the staff credits were checked in an emulator.
* The title logo was redrawn with Codex.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**Secrets**

The retail game has a button code for the developers' debug menu. On the title screen press **Up, Up, Down, Left, Right, Select, Right, Down**, then **Start**. Hold each button for about a second and let go for about a second. A **Debug** entry appears on the start menu, with field, sprite, world map and continue tests, test battles, a shop and elevator menu and ready-made test save files. Some entries do nothing visible or need a second console. Back up your save before trying it.

![Debug menu](images/07-debug-menu.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Robot Ponkottsu - Moon Version (Japan), CRC32 `87A29030`, SHA-1 `7d6424bfecfeb17aee9f779dcb9bac47114730cd` (1 MB).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 2 MB, with CRC32 `A8E00225` and SHA-1 `5530e7ce8c5e4f76432017c9033fad244ee00f6a`.
3. Keep the `.gbc` extension.

The game uses Hudson's HuC3 cartridge chip (clock and infrared), so use an emulator that supports HuC3, such as mGBA.

**Download:** `robopon-moon-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/robopon-moon-v1.0.2).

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

* **v1.0.2**: if you patched with an earlier version, apply v1.0.2 to a fresh copy of the original ROM. In-game saves still work.
  * In battle, the "Which Robopon?" question is now split over two rows so it fits its box.
  * At the lab, the upgrade question is no longer hidden behind Yes and No, and the upgrade message is readable inside its box.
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

* **v1.0.1**: fixes from a second review. If you patched with v1.0, apply v1.0.1 to a fresh copy of the original ROM. In-game saves still work.
  * The level-up box in battle fits its frame (ATK, DEF and SPD).
  * The part screen no longer shows a wrong speed number.
  * The software list shows version numbers correctly (for example "OILv1", not "OILv1 1").
  * The "more below" arrow in the skills box no longer shows as "Ω".
  * On the part screen, parts that can't be equipped are marked × again instead of *.
  * A failed capture now says the Robopon was not caught, not that it got away.
  * Battle lines read more naturally ("NORI used / ELCMAGNET!", "Defiant now!", "Berserk").
  * Refusing to swap a Robopon that is fighting no longer breaks the message box.
  * Star signs on the birthday screen are no longer cut to a few letters (only Sagittarius and Capricorn are still shortened), and "Water" is spelled in full.
  * The start signal in races now fits its box ("Go!").
  * A few lines reworded ("Parts Shop", "Locker Room" and some shouts), and a broken word fixed.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names and terms: the US release of *Robopon Sun Version*.
