# Chibi Maruko-chan: Operation Allowance! (Game Boy) - AI English translation patch v1.0.1

**Chibi Maruko-chan: Okozukai Daisakusen!** (ちびまる子ちゃん おこづかい大作戦！) is Takara's 1990 game based on Momoko Sakura's manga and anime, released only in Japan. Maruko has a long list of things she wants and not nearly enough allowance. Walk around town, beat family and friends at rock-paper-scissors and mini games, try the lottery, and save up enough to buy everything on the list. Two players can link up.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![A game with Grandpa, rock-paper-scissors and the menus](images/01-play.png)

![The first deposit, a two-player savings notice and the price of the Laughing Bag](images/02-town.png)

**What's translated**

* The whole script, the mini game rules, menus, the status screen, two-player mode and the endings.
* The title screen and the lettering drawn into pictures, such as the store sign.
* A new proportional font, so English fits the original windows.

**Secrets**

* I found no debug menu, sound test or cheat codes. Select + Start resets the game.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art.
* An independent Claude reviewer checked the English against the Japanese and the patch in an emulator, and its findings were fixed.
* The art, names and wording choices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: Chibi Maruko-chan - Okozukai Daisakusen! (Japan), CRC32 `EAB175FF`, SHA-1 `1b6838b9711ecbc6c09606da53d53309593103b2`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `81150A87`.

**Download:** `chibi-maruko-okozukai-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/chibi-maruko-okozukai-v1.0.1).

**Testing**

Scripted runs in PyBoy covered all 118 messages and all six ending paths. The first deposit was tested from power-on using only button presses. Some purchases, rare events and endings used preset funds or game states. Two linked SameBoy emulators tested the two-player mode. A separate Codex review confirmed all three fixes.

Not tested on real hardware.

Not played through by hand.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, and the ROM is expanded from 64 KB to 128 KB to hold it.
* The Japanese game could freeze if a link signal arrived at the wrong moment in two-player mode. The patch fixes that.

**Changelog**

* **v1.0.1** fixes the savings total on the first deposit before opening Status, keeps townspeople from covering messages and lines up prices with “yen” in the department store.
* **v1.0** was the first release.
