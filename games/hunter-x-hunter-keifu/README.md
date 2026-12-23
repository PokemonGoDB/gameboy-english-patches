# Hunter x Hunter: Hunter no Keifu (Game Boy Color) - AI English translation patch v1.0

**Hunter x Hunter: Hunter no Keifu** (ハンター×ハンター ハンターの系譜, "Hunter's Genealogy") is Konami's 2000 story and raising game for the Game Boy Color, released only in Japan. You register for the Hunter Exam as a new applicant, pick a training master, and make your way through the exam alongside Gon, Killua, Kurapika and Leorio. You collect items and cards, and two players can trade or battle over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Story scenes, a training master and the application card](images/01-story.png)

![Title menu, item list, item card and a battle](images/02-menus.png)

**What's translated**

* The whole script, the exam's field mode, every item, training master, hunter title and menu, and the link screens.
* The title screen logo, subtitle and title menu.
* A new proportional font, so English fits the original windows.
* An English name entry screen.
* The unused Jump Festa 2000 splash screen.
* The staff credits were already in English in the Japanese game.

**Secrets**

* **Built-in item codes.** On the title menu choose Trade, then Code Input, and enter one of these numbers.

| Code | Item | Code | Item |
|---|---|---|---|
| 56314872 | Glasses | 95948505 | Headlamp Helmet |
| 25393228 | Fishing Rod | 54950160 | Swim Goggles |
| 82604793 | Training Gi | 22039416 | Apron |
| 51683149 | Power Wrists | 89040861 | Handcuffs |
| 10695492 | First Aid Kit | 58029115 | Skis |
| 86786847 | Ice Skates | 17130560 | Skateboard |
| 55765393 | Roller Skates | 84121016 | Playing Cards |
| 14776758 | Stomach Meds | 42321381 | Ninja Scroll |
| 81867004 | Bounty List | 11412736 | Bamboo Spear |
| 40866459 | Bat | 78423080 | Bug Spray |
| 19857903 | Tonfa | 47402635 | Nunchaku |
| 75959358 | Shinai | 06513971 | Wooden Sword |
| 44948624 | Stone Tablet | 73592346 | Bow |
| 03159979 | Sling | 41583692 | Crossbow |
| 70238524 | Pistol | 00695247 | Rifle |
| 39249878 | Candle | 77674591 | Firebomb |
| 07230223 | Camera | 36785946 | Binoculars |
| 64339569 | Night Scope | 05776212 | Telescope |
| 33321934 | Projector | 61975767 | Land Mine |
| 92332480 | Penlight | 30066112 | Flag |
| 69411835 | Cutting Board | 99067466 | Chopsticks |
| 27402189 | Lure | 66057811 | Hammock |
| 94401534 | Gas Stove | 25168357 | Pencil |
| 63592000 | Quill Pen | 91147722 | Ink Bottle |

* **Unused content.** A Jump Festa 2000 splash screen that the released game never shows, three test hunters that nothing loads, and a few developer test lines.
* I found no debug menu or sound test. A + B + Select + Start restarts the game.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art and menu lettering.
* An independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and its findings were fixed.
* The title screens, the made-up Hunter alphabet and new names were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Hunter x Hunter - Hunter no Keifu (Japan), CRC32 `A1361642`, SHA-1 `cf31b713b6039ba18675fa5d4caa83934ae1f216`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `13FF0F23`.
3. Keep the `.gbc` extension.

**Download:** `hunter-x-hunter-keifu-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/hunter-x-hunter-keifu-v1.0).

**Known issues**

* Start a new save. A name saved by the Japanese game shows as the wrong letters.
* Infrared trading has not been tested between two consoles.
* The patch has been play-tested mostly in the early story, the exam field mode and link play; later story scenes were checked in the script.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer and runs each message from added banks. The ROM stays 4 MB.

**Changelog**

* **v1.0**: first release.
