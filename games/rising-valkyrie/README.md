# Super B-Daman: Rising Valkyrie (Game Boy Color) - AI English translation patch v1.0

**Bakukyuu Renpatsu!! Super B-Daman: Gekitan! Rising Valkyrie!!** (爆球連発!!スーパービーダマン 激誕!ライジングヴァルキリー!!) is Takara's 2000 marble-shooting RPG for the Game Boy Color, released only in Japan. You join the JBA as a new B-Der, build up your B-Daman with new parts, train across the country and fight your way through the tournaments. It also runs on the original Game Boy and on Super Game Boy, and two players can battle or trade parts over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The park, the map and a tournament bracket](images/01-story.png)

![A battle, a part and a new machine](images/02-battle.png)

**What's translated**

* The whole script, part and move names, part descriptions, menus, status cards, link screens and the ending.
* The title screen, the Super Game Boy border, the region maps, signs and banners.
* An English name entry screen.
* A new proportional font, so English fits the original windows.
* The credits, with names romanised.

**Secrets**

* The ROM holds an unused music and sound effect test. No button input reaches it. The Game Genie code `147-C39-A2E` should make Start open it; I haven't tried that code on real hardware or in a cheat-capable emulator.
* Two unused placeholder messages and some unused "NET WORK" art are translated too. I found no debug menu and no secret names.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* Independent Claude reviewers checked the English against the Japanese and the patch in an emulator and debugger, and their findings were fixed.
* The title screen, names and wording choices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Bakukyuu Renpatsu!! Super B-Daman - Gekitan! Rising Valkyrie!! (Japan), CRC32 `5C95D5A2`, SHA-1 `952933a658f0b4182619e7184f49aa4a47fc5f84`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `132D2932`.
3. Keep the `.gbc` extension.

**Download:** `rising-valkyrie-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/rising-valkyrie-v1.0).

**Known issues**

* Long part names run a little over the price column in shops.
* The ending was checked by jumping to it in an emulator, not by playing to it.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer and looks each original string up in added tables.
* The ROM is expanded from 1 MB to 2 MB to hold the English script.

**Changelog**

* **v1.0**: first release.
