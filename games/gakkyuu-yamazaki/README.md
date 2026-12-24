# Gakkyuu Ou Yamazaki (Game Boy Color) - AI English translation patch v1.0

**Gakkyuu Ou Yamazaki** (学級王ヤマザキ, "Class King Yamazaki") is Koei's 1999 pet-raising game based on the manga and anime, released only in Japan. Yamazaki raises three Poos, feeds them, takes them around town and enters them in matches made of minigames, aiming to become Class King. Two players can link up to battle.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Screens from the English patch](images/screens.png)

**What's translated**

* The whole script, menus, meals, activities, fortunes, matches, link battle and the endings.
* The title screen, the opening card and narration, the stage select screen and the minigame banners.
* A new proportional font, so English fits the original windows, and an English name entry screen with upper and lower case.

**Secrets**

* On the first title screen (PUSH START), press Up, Down, Up, Down, Left, Left, Right, Right, B, A, Select, B, A. Then press Start, choose "Play a game" and pick a save slot: the file menu has a fifth entry, **Check**. It starts any minigame or story event, plays music and sounds and shows the Poo sprites. It is translated.
* On the "Play a game / Play a stage" menu, press Start and Select together to erase all data (it asks first).

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art and opening card.
* An independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and its findings were fixed.
* The title screen, names and wording choices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Gakkyuu Ou Yamazaki (Japan) (Rev 1), CRC32 `EF2CFD99`, SHA-1 `3a2718efa3d1cac7345fbbcddb7c3f666fc6c70c`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `9F87F7B2`.

**Download:** `gakkyuu-yamazaki-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/gakkyuu-yamazaki-v1.0).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* A new game was run from the start to the game over in an emulator by script. Winning every match takes real skill, so the later scenes and the winning ending were checked by jumping to them.
* Two-player battle was tested between two emulated Game Boys.
* The small brush calligraphy on a hallway bulletin board is picture art and is not translated.

**Changelog**

* **v1.0**: first release.
