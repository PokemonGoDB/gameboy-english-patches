# Guruguru Garakutas (Game Boy Color) - AI English translation patch v1.0

**Guruguru Garakutas** (ぐるぐるガラクターズ) is Atlus's 1999 monster-collecting RPG for the Game Boy Color, with character designs from Tatsunoko Production, released only in Japan. A thief carries your little sister's toy box off to Bring World, and you chase it, making friends out of living junk (the garakuta) along the way. It also runs on the original Game Boy and on Super Game Boy, and two players can connect over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![A story scene and name entry](images/01-story.png)

![Town shop signs](images/02-town.png)

![A battle](images/03-battle.png)

![Item pictures, original above and English below](images/04-items.png)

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
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `1A20ED63`.
3. Keep the `.gbc` extension.

**Download:** `guruguru-garakutas-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/guruguru-garakutas-v1.0).

**Known issues**

* Link play was tested with two emulated consoles; the three-way link battle was not tested.
* The patch has not been played through from start to finish by hand; later scenes were checked in the script and by forcing them in an emulator.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer and keeps the English script in added ROM banks.
* The ROM is expanded from 1 MB to 2 MB.
