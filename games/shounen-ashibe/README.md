# Shonen Ashibe: Amusement Park Panic (Game Boy) - AI English translation patch v1.0

**Shounen Ashibe: Yuuenchi Panic** (少年アシベ ゆうえんちパニック) is Takara's 1991 game based on Hiromi Morishita's manga and anime about a boy named Ashibe and his baby seal Goma, released only in Japan. A letter says Grandpa's company has opened an amusement park and is holding a treasure hunt there. Take Goma and your friends through the park's attractions, settle fights by shouting, and collect Grandpa's presents.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Grandpa's letter, the park map and Sea World](images/01-story.png)

![Battles](images/02-battle.png)

![The status screen, items and Goma](images/03-park.png)

**What's translated**

* The whole script, battles, menus, items, the status and password screens, the cast roll and the ending.
* The title screen and lettering drawn into pictures, such as the shouts in battle and the arch at the park entrance.
* A new proportional font, so English fits the original windows.

**Secrets**

* **Soft reset:** hold Start and press Select (also true in Japanese).
* **Stage select by password:** the four-symbol password only records which of the four outer attractions are cleared, so you can enter any of these combinations from Continue:

| Password | Cleared attractions (position on the park map) |
| --- | --- |
| □ □ ◺ ■ | bottom-right |
| □ ■ □ ○ | bottom-left |
| □ ■ ◺ ● | bottom-right, bottom-left |
| □ ○ □ ◺ | top-right |
| □ ○ ◺ ◣ | bottom-right, top-right |
| □ ● □ ☆ | bottom-left, top-right |
| □ ● ◺ ★ | bottom-right, bottom-left, top-right |
| □ ◺ ■ □ | top-left |
| □ ◺ ◣ ■ | bottom-right, top-left |
| □ ◣ ■ ○ | bottom-left, top-left |
| □ ◣ ◣ ● | bottom-right, bottom-left, top-left |
| □ ☆ ■ ◺ | top-right, top-left |
| □ ☆ ◣ ◣ | bottom-right, top-right, top-left |
| □ ★ ■ ☆ | bottom-left, top-right, top-left |

* The game contains a placeholder line, "It's a buuug!!", in slots that are apparently never shown. It is translated too.
* I found no debug menu, sound test or button cheats.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* An independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and its findings were fixed.
* The art and names were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Shounen Ashibe - Yuuenchi Panic (Japan), CRC32 `B3063DB5`, SHA-1 `0ba051e85f793db4466f10ab7452c778c55337df`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `6EAF0658`.

**Download:** `shounen-ashibe-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/shounen-ashibe-v1.0).

**Known issues**

* **Not tested on real hardware.** It has only been run in an emulator.
* **Not played through by hand.** An automatic player finished the game from a new save with button presses only, and every message was checked on screen, partly by jumping to it.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, and the ROM is expanded from 128 KB to 256 KB to hold it.

**Changelog**

* **v1.0**: first release.
