# Zoids: Genobreaker (Game Boy Color) - AI English translation patch v1.0

**Zoids: Jashin Fukkatsu! Genobreaker Hen** (ゾイド 邪神復活!〜ジェノブレイカー編〜) is Tomy's 2000 role-playing game based on the *Zoids* anime, released only in Japan. Van, Fiona and Zeke look into a run of earthquakes, fight with Zoids in turn-based battles, and collect, upgrade and remodel Zoids along the way. It also has link battles and trading.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/01-title.png)
![Splash screen](images/02-splash.png)

![Opening](images/03-intro.png) ![Dialogue](images/04-dialogue.png)
![Name entry](images/05-name-entry.png) ![Battle](images/06-battle.png)
![Skills](images/07-skills.png) ![Field menu](images/08-menu.png)
![Super Game Boy border](images/09-super-game-boy.png)

**What's translated**

* The story, the Zoid encyclopedia, menus, battles, shops, Doctor D's workshop, link play screens and all the Zoid, part, item and skill names.
* The name entry screen, now with a Latin keyboard.
* The title logo, the splash screen and the Super Game Boy border.
* The seven passwords (see below).
* A developer menu left in the game.

**Names**

Zoid, character and place names follow Tomy's English releases and the English dub of the anime. A few were shortened to fit their boxes, for example CannonTortoise, DoubleSworder, DeathSaurer II and Cmd Wolf II.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* The English title lettering was drawn with OpenAI's Codex.
* An independent Claude reviewer checked the English against the Japanese and the screens against the original, and its findings were fixed before release.
* The title screen, splash screen, border and passwords were shown with screenshots and approved by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Zoids - Jashin Fukkatsu! Genobreaker Hen (Japan), CRC32 `F36C874D`, SHA-1 `4ddb1d66d909d453374bd195a4a7dbe328ed41be`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `DE3568D6` and SHA-1 `8a4fca053a7f3639665517c5372e77f84d45f587`.
3. Keep the `.gbc` extension. The ROM stays 2 MiB.

**Download:** `zoids-genobreaker-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/zoids-genobreaker-v1.0).

**Secrets**

A villager in Wind Colony asks for a password. Each one gives its Zoid once per save file. The English words are new, because the Japanese ones can't be typed on a Latin keyboard.

| Password | Japanese original | Zoid received |
| --- | --- | --- |
| `DRAKEFALL` | 魔装竜降臨 | Geno Breaker |
| `WOODSKING` | 森の王者 | Forest |
| `FEARBLADE` | 恐怖の刃 | Blade Kong |
| `MK2SQUAD` | マーク2部隊 | Dibison II |
| `PROTOTYPE` | プロトタイプ | Hammerrock III |
| `ZOIDON` | ゾイドオン | Gilvader |
| `BLACKORG` | 黒いオーガノイド | Shadow |

* A full developer menu (map, battle and sound viewers, among others) is still in the game, but nothing in normal play opens it. No button code for it was found.

**Known issues**

* It hasn't been played start to finish. Much of the script was checked against the Japanese as text but not seen on screen.
* Link battles and the trade screens were checked between two emulated consoles. A trade was never completed, and item trading and prizes were not tried.
* The patch has not been tried on real hardware.

**Changelog**

* **v1.0**: first release.
