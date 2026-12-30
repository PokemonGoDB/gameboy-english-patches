# Hunter x Hunter: Hunter no Keifu (Game Boy Color) - AI English translation patch v1.0.1

**Hunter x Hunter: Hunter no Keifu** (ハンター×ハンター ハンターの系譜, "Hunter's Genealogy") is Konami's 2000 story and raising game for the Game Boy Color, released only in Japan. You register for the Hunter Exam as a new applicant, pick a training master, and make your way through the exam alongside Gon, Killua, Kurapika and Leorio. You collect items and cards, and two players can trade or battle over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. The original release included human decisions about names and art. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Story scenes and application card](images/01-story.png)

![Title menu, item list, item card and field commands](images/02-menus.png)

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
* The developer menu has a minigame selector and a 128-page background gallery. Both work in an emulator by redirecting the story script. No ordinary button shortcut or sound test has been found. A + B + Select + Start restarts the game.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art and menu lettering.
* For v1.0 an independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and its findings were fixed.
* Codex checked the update in emulation and fixed pause timing, timed answers, field cursor spacing and the gallery return.
* The title screens, the made-up Hunter alphabet and new names were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Hunter x Hunter - Hunter no Keifu (Japan), CRC32 `A1361642`, SHA-1 `cf31b713b6039ba18675fa5d4caa83934ae1f216`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `8C2549F1`.
3. Keep the `.gbc` extension.

**Download:** `hunter-x-hunter-keifu-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/hunter-x-hunter-keifu-v1.0.1).

**Save compatibility and testing**

* If you played the Japanese game, start a new save. The English patch uses different letters for saved names. We verified that a v1.0 English save resumed with its name intact.
* We tested cable and infrared trades between emulated consoles on an earlier build.
* Not tested on real hardware.
* Not played through by hand.

**What we replayed for v1.0.1**

The paired Japanese and English new-game run covered about 14 minutes, through Search and Wait in the first exam field. Separate tests covered the item database, all 317 cards, the developer gallery and the three minigame modes. We checked story text separately in the game engine. On the release build we replayed all four timed choices in both languages through the last accepted input and first timeout. Two quiz scenes used a forced starting point. We selected every field item with test quantities, checked all eight dishes in a cooking exam test and scrolled a six-item list in both directions.

* We did not play continuously through the first 90 minutes, every tutorial or the later exams. We started the farewell and credits separately, so we did not see the normal transition between them.
* The story sweep covered all 1,690 units in isolation. We used test saves or forced game states for some lists, popups, battles and name checks. We checked the lists and popups separately.
* We did not repeat cable, infrared or disconnect tests on this build. We did not replay every battle outcome, hunter cards with valid equipment or every combination of battle messages.
* We checked pauses and paging in representative windows. We did not wait through and page back and forth in every window of every mode.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer and runs each message from added banks. The ROM stays 4 MB.

**Changelog**

### v1.0.1

* Restores names after scrolling the hunter list and keeps the numbers on Trap 1 through Trap 5.
* Keeps dialogue clear of the wait arrow and restores the original pauses and the full five or six seconds for timed choices.
* Fixes the Height highlight, six-symbol names and blank cursor stops on the number page.
* Translates the opening credit card and restores the gray artwork on the item card.
* Corrects Toolbox, Deodorizer, Softshell Turtle, Preventive Meds and the last four dish names.
* Repairs field unit names, the first applicant’s line and the attack message. The turn penalty now fits its window.
* Leaves a gap between the pointing hand and the first letter of field commands, items and dishes.
* Clears old captions after leaving the developer gallery or minigames.

### v1.0

First release.
