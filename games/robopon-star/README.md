# Robopon: Star Version (Game Boy Color) - AI English translation patch v1.0.4

**Robopon: Star Version** (ロボットポンコッツ スターバージョン) is a 1998 robot-collecting RPG by Red and Hudson Soft. You take over your grandfather's company, collect and upgrade Robopon, and battle your way up the island. It is the sister game of **Sun Version**, which was released in the US as *Robopon Sun Version*. Star Version itself stayed in Japan.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Dialogue](images/01-dialogue.png) ![Main menu](images/02-menu.png)
![Status](images/03-status.png) ![Parts and software](images/04-parts.png)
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
* Automated sweeps showed every story message in the game's own text box, and menus, battles and the staff credits were checked in an emulator against the Japanese screens.
* The title logo was redrawn with Codex.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**Secrets**

The retail game has a button code for the developers' debug menu. On the title screen press **Up, Up, Down, Left, Right, Select, Right, Down**, then **Start**. Hold each button for about a second and let go for about a second. A **DEBUG** entry appears on the start menu, with field, sprite, world map and continue tests, test battles, a sound test, a battle animation viewer, a palette editor, a shop and elevator menu, ready-made test save files and the staff credits. Some entries do nothing visible or need a second console. Back up your save before trying it.

![Debug menu](images/07-debug-menu.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Robot Ponkottsu - Star Version (Japan), CRC32 `B28F32AC`, SHA-1 `27a96410b38e695d9b80ae861af3b472f0e84c60` (1 MB).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 2 MB, with CRC32 `2A30D50B` and SHA-1 `1d2b8e68359234608a3beac633a9ff3c8cd643ed`.
3. Keep the `.gbc` extension.

The game uses Hudson's HuC3 cartridge chip (clock and infrared), so use an emulator that supports HuC3, such as mGBA.

**Download:** `robopon-star-en-1.0.4.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/robopon-star-v1.0.4).

**Known issues**

* Names typed in the Japanese game show as other letters if you carry that save over to the patch.
* Not tested on real hardware.
* Not played through by hand.
* Link battles, trades and the link mini-games were tested on two emulated consoles. A GB KISS transfer over infrared did not finish in emulation and was not tested.
* The story messages were checked one by one. The automated new-game playthrough reaches the first town. Capture, level-up and upgrade screens were checked by forcing them from the debug menu.

**Technical notes (for the curious)**

* The ROM is expanded from 1 MB to 2 MB, and the English script is moved into the new banks.
* Some menu boxes are wider than in the original to fit English words.

**Changelog**

* **v1.0.4**: if you patched with an earlier version, apply v1.0.4 to a fresh copy of the original ROM. In-game saves still work.
  * Fixed a hidden fault from v1.0.3: the lab's upgrade message was read from the wrong place. It looked right in testing, but it could have shown stray characters.

* **v1.0.3**: if you patched with an earlier version, apply v1.0.3 to a fresh copy of the original ROM. In-game saves still work.
  * In battle, the "Which Robopon?" question is now split over two rows so it fits its box.
  * Five-letter software names keep the "v" before the version number (for example "VACUMv1", not "VACUM1").
  * On the robot status page, the Move list no longer leaves old letters behind when it scrolls, and the ATK, DEF and SPD numbers line up with the original.
  * The "Lv" mark on the Robopon list and in battle reads more clearly.
  * The return time on the job screen no longer ends with a stray period.
  * At the lab, the upgrade question is no longer hidden behind Yes and No, and the upgrade message no longer runs past its box.
  * The lab's upgrade panel shows ":" after the robot name instead of stray letters, and says "Low Energy" (it said "Low EP").
  * In the link battle stage menu, the names and descriptions now fit their boxes.
  * The GB KISS menu says "Swap" so that the word fits its box.
  * Link refusal messages and one dispatch message no longer lose their last period.

* **v1.0.2**: fixes from a second review. If you patched with v1.0 or v1.0.1, apply v1.0.2 to a fresh copy of the original ROM. In-game saves still work.
  * The software list shows version numbers correctly (for example "OILv1", not "OILv1 1").
  * The "more below" arrow in the skills box no longer shows as "Ω".
  * On the part screen, parts that can't be equipped are marked × again instead of *.
  * A failed capture now says the Robopon was not caught, not that it got away.
  * Battle lines read more naturally ("NORI used / ELCMAGNET!", "Defiant now!", "Berserk").
  * Refusing to swap a Robopon that is fighting no longer breaks the message box.
  * Star signs on the birthday screen are no longer cut to a few letters (only Sagittarius and Capricorn are still shortened), and "Water" is spelled in full.
  * The start signal in races now fits its box ("Go!").
  * A few lines reworded: "Parts Shop", "Locker Room", the fuel names and some shouts.
* **v1.0.1**: on the robot data pages, the height and weight labels (now "Ht." and "Wt.") no longer touch their values. On the battle record screen, the W and L headings sit over their numbers. Three robot descriptions reworded.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names and terms: the US release of *Robopon Sun Version*.
