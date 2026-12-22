# Robot Poncots: Sun Version - Comic Bom Bom Special Version (Game Boy) - AI English translation patch v1.0.2

**Robot Poncots: Sun Version - Comic Bom Bom Special Version** (ロボットポンコッツ コミックボンボンスペシャルバージョン) is the Comic BomBom magazine's special edition of Red and Hudson Soft's robot-collecting RPG. You take over your grandfather's company, collect and upgrade Robopon, and battle your way up the island. It is built on the game released in the US as *Robopon Sun Version*, with its own story lines and robots, and it stayed in Japan.

> **Check your ROM:** this patch is for the Game Boy edition of the Comic Bom Bom Special Version, the one built on Sun Version (CRC32 `857B4019`, Super Game Boy, no Color support). The Game Boy Color *Comic Bom Bom Special Version* (CRC32 `4AA209CD`) is a different game with [its own patch](../robopon-bombom-gbc/README.md). This patch will not work on it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original on the left and patched on the right](images/title.png)

In the first three pictures the original game is on the left and the patched game on the right. The others show two screens of the patched game.

![Dialogue](images/01-dialogue.png) ![Main menu](images/02-menu.png)
![Robot data](images/03-robot-data.png) ![Status and parts](images/04-status-parts.png)
![Battle](images/05-battle.png)

**What's translated**

* The whole story script and the Robopon and item descriptions.
* Menus, battle messages, shop, name entry and the GB KISS screens.
* The names of the Robopon, parts, moves and items, using the official US *Sun Version* names and terms wherever it has them.
* The title logo (redrawn) and the staff credits.
* The hidden debug menu.

The translation is our own, made from the Japanese. Text this version shares with *Star Version* was compared with the official US *Sun Version* script as a check on meaning; the US text is not reused. A few crude or insulting lines are toned down.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text from the Japanese in the ROM and did the hacking: an English font and the script moved into unused space in the ROM.
* The script was read by an independent Claude reviewer against the Japanese, and its fixes were applied.
* Automated checks compared every line with its box, and menus, battles and the staff credits were checked in an emulator against the Japanese screens.
* The title logo was redrawn with Codex.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**Secrets**

The game contains the developers' debug menu, with field, sprite, world map and continue tests, test battles, a sound test, a battle animation viewer, a shop and elevator menu and the staff credits. Some entries do nothing visible or need a second console. No button code for it was found in this version, so the retail game cannot reach it. Changing the two bytes at file offset `0x1BD7` from `12 45` to `EC 44` adds a **Debug** entry to the start menu; use that only for exploring, on a copy.

The staff credits also hold three pages (Total Coordinator, Super Advisor and Special Thanks) that the game never shows, and there is an unused goodbye message written for a trial version.

![Debug menu](images/06-debug-menu.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Robot Ponkots - Sun Version - Comic Bom Bom Special Version (Japan), CRC32 `857B4019`, SHA-1 `aa59c7852897fb612dd20fc65aba64d1785fe5d2` (1 MB).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `94615099` and SHA-1 `60fb53f8c4c397194590229d890af5ed4aa6726d`.
3. Keep the `.gb` extension.

The game uses Hudson's HuC1 cartridge chip, so use an emulator that supports HuC1, such as mGBA. It is a Game Boy game with a Super Game Boy border; it has no Game Boy Color palette of its own.

**Download:** `robopon-bombom-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/robopon-bombom-v1.0.2).

**Known issues**

* The story messages were checked one by one, not by playing the whole game from start to finish.
* In battle, running away was not seen on screen, and catching was checked only by forcing the result.
* GB KISS transfers, infrared and link battles need a second device and were not tested.
* Tested in mGBA only, not on real hardware.

**Technical notes (for the curious)**

* The ROM stays 1 MB.
* Some menu boxes are wider than in the original to fit English words.

**Changelog**

* **v1.0.2**: fixes from a second review. If you patched with v1.0 or v1.0.1, apply v1.0.2 to a fresh copy of the original ROM. In-game saves still work.
  * The five badges and the Participation Certificate are announced by name instead of "Got Lamp!".
  * Prince Tail's Robopon and Princess Darcy's software are named correctly when you get them.
  * 29 lines spoken by townsfolk show the speaker's name again.
  * The upgrade prompt says "Upgrade?" like the rest of the game.
  * The software list shows version numbers correctly (for example "OILv1", not "OILv1 1").
  * The "more below" arrow in the skills box no longer shows as "Ω".
  * On the part screen, parts that can't be equipped are marked × again instead of *.
  * A failed capture now says the Robopon was not caught, not that it got away.
  * Battle lines read more naturally ("NORI used / ELCMAGNET!", "Defiant now!", "Berserk").
  * Star signs on the birthday screen are no longer cut to a few letters (only Sagittarius and Capricorn are still shortened), and "Water" is spelled in full.
  * The start signal in races now fits its box ("Go!").
  * A few lines reworded: "Parts Shop", "Locker Room", the fuel names and some shouts.
* **v1.0.1**: the W and L headings on the battle record screen now line up with their numbers. If you patched with v1.0, apply v1.0.1 to a fresh copy of the original ROM. In-game saves still work.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
* Names and terms: the US release of *Robopon Sun Version*.
