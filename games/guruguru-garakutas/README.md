# Guruguru Garakutas (Game Boy Color) - AI English translation patch v1.0.1

**Guruguru Garakutas** (ぐるぐるガラクターズ) is Atlus's 1999 monster-collecting RPG for the Game Boy Color, with character designs from Tatsunoko Production, released only in Japan. A thief carries your little sister's toy box off to Bring World, and you chase it, making friends out of living junk (the garakuta) along the way. It also runs on the original Game Boy and on Super Game Boy, and two players can connect over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![A story scene and name entry](images/01-story.png)

![Town shop signs](images/02-town.png)

![A battle](images/03-battle.png)

![Item pictures, original above and English below](images/04-items.png)

**New in v1.0.1**

* **Important:** v1.0 could damage the saved data of the allies you had collected (names, fainted state, levels) after using menus. v1.0.1 stops this. An ally that v1.0 already damaged stays damaged.
* The call list showed every ally as "Level 0".
* One monster's name showed as garbage in battle.
* Fixed garbled or broken screens: long item lists, the photo album, the equipment screen, stray letters in item counts, about 67 item descriptions that spilled out of their box, a line that could be lost when the game waited for a button, and one line in the debug menu.
* The Auto setup screen showed scrambled letters instead of each ally's setting.
* The bank's "Withdraw" row showed scrambled letters, and a shop item's name could be overwritten after "Sold out!".
* Level-up and damage messages no longer read "by 1 points".
* The stat the status screen calls WP was called MP in messages; two item effects and two status-screen slashes are corrected too.

**What's translated**

* The whole script: the story, shops, the bank, battle messages, monster and item names and descriptions, the link features and the ending.
* The title screen logo, the award certificate, the town's shop signs and the lettering on the item pictures (the 円 sign on one price card stays as it was).
* An English name entry screen with capitals, small letters, digits and symbols.
* A new proportional font, so English fits the original windows.
* The credits, with names romanised.

The hanging scroll keeps its Japanese brush writing, as part of the artwork.

**Secrets**

* The ROM holds a developer's debug menu (item viewer, warp, monster viewer, flag checks, move animations, sound test, and more), signed "Snufkin 990701". Its text is translated, but no way to open it in normal play was found.
* The sound test is only inside that debug menu.
* No button codes or passwords were found.
* An unused developer's menu list (link, shop, clone, message, friend, battle) is in the ROM.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art, certificate and item lettering.
* Independent Claude reviewers checked the English against the Japanese and the patch in an emulator, and their findings were fixed.
* The title screen, names and pictures were put on decision pages with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Guruguru Garakutas (J) [C][!], CRC32 `7EAEEEAC`, SHA-1 `86fea7dd8d815a51c1b75b816125ab4ba731dba1`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `6972B2F0`.
3. Keep the `.gbc` extension.

**Download:** `guruguru-garakutas-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/guruguru-garakutas-v1.0.1). Apply it to the original Japanese ROM, not to a v1.0 ROM. A v1.0 save works with it.

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* An automated script played the opening; later scenes were checked by printing every message and opening every list, and by jumping to battles, link play and the ending in an emulator.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer and keeps the English script in added ROM banks.
* The ROM is expanded from 1 MB to 2 MB.
