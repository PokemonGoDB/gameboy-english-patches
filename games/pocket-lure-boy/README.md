# Pocket Lure Boy (Game Boy Color) - AI English translation patch v1.0

**Pocket Lure Boy** (ポケットルアーボーイ) is King Records' 1999 fishing RPG, released only in Japan. You are a young angler who fishes the lakes around town, buys and collects lures and tackle, fills out a fish record and takes on a whole line-up of rival anglers. Two players can link up to trade and to compete.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Name entry, the world map and the tackle shop](images/01-play.png)

![Player status, the field menu and a rival match](images/02-status.png)

**What's translated**

* The whole script, item and fish descriptions, menus, shops, the fish record, link screens and the ending.
* The title screen, season names, the catch screen, staff credits, the ending card and the Game Boy Color only notice.
* A new proportional font, so English fits the original windows, and an English name entry screen with upper and lower case.

**Secrets**

* Hold **Down** while the game starts, before the King Records logo, to open the developers' test mode. It plays any music track or sound effect and jumps to any cutscene, map or message. It is translated.
* One islander has a second sentence that the Japanese game never shows because of a stray end marker. The patch shows it.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* An independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and its findings were fixed.
* The title screen and wording choices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Pocket Lure Boy (Japan), CRC32 `35A29628`, SHA-1 `2cc7337a2b6ac37238ac1cdaf8e7966bd9493295`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `ADCD4D9F`.

**Download:** `pocket-lure-boy-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-lure-boy-v1.0).

**Known issues**

* The game has not been played from start to finish with the patch. Screens and the script were checked in an emulator, partly by jumping to them.
* Link trades and a link match were tested between two emulated Game Boys, not on real hardware.
* The background behind rival matches spells "POKET". That is how the original art has it.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, and the ROM is expanded from 1 MB to 2 MB to hold it.

**Changelog**

* **v1.0**: first release.
