# Brave Saga: Shinshou Astaria (Game Boy Color) - AI English translation patch v1.0

**Brave Saga: Shinshou Astaria** (ブレイブサーガ 新章アスタリア) is Takara's 2001 role-playing game for the Game Boy Color, released only in Japan. It crosses over Sunrise's Brave robot shows (Exkaiser, Fighbird, Da-Garn, Might Gaine, J-Decker, Goldran, Dagwon and GaoGaiGar) with other robot anime, including VOTOMS, Dougram, Granzort and Raijin-Oh, plus the Samurai Troopers. You play Kanta or Mei, whose twin is carried off after a stray baseball breaks the Guardian Orb and frees the demon Demon Jerkin.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Story scenes in the opening](images/01-story.png)

![A battle in the Cave of Braves](images/02-battle.png)

**What's translated**

* The whole script, about 4,000 strings: the story, battle messages, menus, items, skills, the calls to Father and your allies, item transfer and the ending.
* The title screen logo and subtitle, the copyright screen and the seven world map banners.
* A new proportional font, so English fits the original windows.
* The credits, with names romanised.

Robot and character names follow the Brave series fan names and official English names. The Samurai Troopers keep their Japanese names (Ryo, Toma, Seiji, Shin and Shu).

**Secrets**

* The ROM still holds a developer debug menu with a map warp, maze warp, picture viewers and a sound test. No button input in the released game reaches it. Its labels are translated.
* No cheat codes turned up in the code.
* Face portraits 65 and 84 and some item and skill slots are unused placeholders.
* The name entry screen refuses "Astal", as the Japanese game does.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* Independent Claude reviewers checked the English against the Japanese and the patch in an emulator, and their findings were fixed.
* The title screen, character names and place names were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Brave Saga - Shinshou Astaria (Japan), CRC32 `5D5D294A`, SHA-1 `952b9e16a938b986a6216b8db6d62f71c4f853fa`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `5A6B7E88`.
3. Keep the `.gbc` extension.

**Download:** `brave-saga-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/brave-saga-v1.0).

**Known issues**

* The patch has been play-tested mostly in the opening hours. Later areas, bosses and the ending were checked in the script and not played through.
* Long lists redraw from top to bottom when you scroll them.
* Save files from the Japanese game load, but a name typed in kana shows as unrelated English letters. Start a new game to pick an English name.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer and looks each original string up in added tables.
* The ROM is expanded from 2 MB to 4 MB to hold the English script.

**Changelog**

* **v1.0**: first release.
