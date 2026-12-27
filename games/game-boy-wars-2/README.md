# Game Boy Wars 2 (Game Boy Color) - AI English translation patch v1.3

**Game Boy Wars 2** (ゲームボーイウォーズ2) is Hudson's 1998 turn-based strategy game, the sequel to Game Boy Wars and a relative of Nintendo's Famicom Wars and Advance Wars. It was released only in Japan. Red Star and White Moon fight for each other's capital across 52 maps, against the computer or a friend, with a map editor for your own battlefields.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Title menu, original and English](images/01-menu.png)

![Map select, original and English](images/02-map.png)

![Buying a unit, original and English](images/03-deploy.png)

![Status screen, original and English](images/04-status.png)

![Start of a battle, original and English](images/05-battle.png)

![Battle report, original and English](images/06-report.png)

![Attacking a capital, original and English](images/07-attack.png)

**What's translated**

* The title screen, title menu, war and link settings and map select.
* All 52 map names.
* The command menus, the unit, weapon and terrain names, unit status and the unit list.
* All the battle pop-up messages, and the picture shown when a building is attacked.
* Saving, the map editor (with an English letter grid for naming your maps) and the map transfer screens.
* The victory screens: the mission card, the battle report with all ten ranks, the special map and final battle messages.

Where a unit matches one in Advance Wars it uses that name. Some map names are shortened to fit their boxes.

**How it was made: AI translation, independent checks, human decisions**

* The game's words are tile graphics and fixed-width name fields. Claude added an English alphabet and redrew the pictures.
* The Japanese and English screens were captured side by side along every menu and battle route, and an independent reviewer checked them. Its fixes were applied.
* The two-player link battle and the map transfer were tested on two linked emulated consoles.
* The title logo was redrawn with OpenAI's Codex, asked to stay close to the Japanese logo.
* The judgement calls (names, short menu words, rank names, the logo and letter sizes) were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Game Boy Wars 2 (Japan), CRC32 `E3B0319E`, SHA-1 `5da1bf00291dee9b478b739b73855bf4b49d63c7` (the GoodGBC `[C][!]` dump).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. For v1.3 the patched ROM’s CRC32 is `322B6E4F`.
3. Keep the `.gbc` extension. The game also runs on the original Game Boy.

Get [`game-boy-wars-2-en-1.3.bps`](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/game-boy-wars-2-v1.3) from the release page.

**Secrets**

* **Erase all save data:** on the title menu, hold A and B, then press Left, Right, Start.
* **Skip the opening:** hold SELECT and START while turning the game on.
* The unused battle report has a different top rank, Admiral. The regular report still shows Marshal.
* No debug menu, sound test, level select or cheat code was found.

**Testing limits**

* Scripted emulator tests covered all 52 map positions. Test flags opened alternate maps and endings without playing every map to victory.
* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.3** shows “Lost” when a unit is wiped out during animated combat. The map editor now marks the space key. Saved names still use the same space character. This version also translates the unused battle report graphics.

* **v1.2**: small tidying. The yellow brackets now sit against the save prompts, "Deploy", "Supply", "Attack" and "Unload" no longer touch their command boxes, "2nd Lieutenant" no longer touches the picture frame, the message after a full resupply reads "All Refilled" like its command, and the special map message ends with a period.
* **v1.1**: the label under the picture shown when a building is attacked, or when a side surrenders, was still in Japanese. It now reads Capital HP, Factory HP, Airport HP, Port HP or City HP.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the game's ROM itself.
