# Battle Crusher (Game Boy) - AI English translation patch v1.0

**Battle Crusher** (バトルクラッシャー) is Banpresto's 1995 Game Boy versus fighter, released only in Japan. Kamen Rider, Ultraman and Gundam fighters pair up with a partner each and fight their way through story mode, or against a friend over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title screen:** the logo is redrawn in English after the Japanese one, as is the faded copy behind the versus screen.
* **Super Game Boy border**, redrawn in English.
* **Menus:** mode and team select.
* **Fighter and partner names** on the select and versus screens, and the area names.
* **Story mode:** the dialogue, the finals banner and the ending.
* **Command help** shown after the ending.

The game's own English (the fight screens, win banners, continue and game over, credits) is left as it was.

**Names**

* Rider team: Rider 1, Super-1, Shadow Moon, Ambassador Hell. Partners: Cyclone, Snake Beast.
* Ultra team: Ultraman, Ultraseven, Gomora, Zetton. Partners: Jet Beetle, King Joe.
* Gundam team: Gundam, Gundam F91, Dom, Kämpfer. Partners: G-Fighter, Zakrello.
* Special team: Roar and Dark Emmy. Partners: Toryuo, Helzark.

**Secrets**

* **Special Team:** at the title screen press **Left, Left, Left, B, A**. You'll hear an explosion, and team select gets a fourth team with Roar and Dark Emmy. The game tells you this code itself after the ending.
* **Attract demo:** leave the title screen alone to watch a computer match.
* No debug menu or sound test was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, translation and hacking. Codex drew the English title logo and Super Game Boy border from the Japanese originals.
* The patch adds a small proportional font for the fighter names, widens the story lines from 16 to 18 letters, and expands the ROM from 256 KB to 512 KB to make room.
* An independent Claude reviewer checked the English against the Japanese, and a final review ran the finished patch in emulators. Their findings were fixed.
* The logo, the border and the names were shown with screenshots and decided by hand.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Super Game Boy border

   ![Super Game Boy border](images/12-sgb.png)

3. Mode menu

   ![Mode menu](images/02-menu.png)

4. Team select

   ![Team select](images/03-team.png)

5. The hidden Special Team

   ![The hidden Special Team](images/04-team-special.png)

6. Fighter select

   ![Fighter select](images/05-crusher.png)

7. Area select

   ![Area select](images/06-area.png)

8. Versus screen (the opponent is picked at random, so the two shots differ)

   ![Versus screen](images/07-versus.png)

9. Finals

   ![Finals](images/08-finals.png)

10. Story mode

   ![Story mode](images/09-helzark.png)

11. Story mode, the last boss beaten

   ![Story mode, the last boss beaten](images/10-story.png)

12. Command help after the ending

   ![Command help after the ending](images/11-help.png)

**How to patch**

Japanese ROM: Battle Crusher (Japan), CRC32 `EA4EB1A1` (SHA-1 `ae07172c69a7bdece4392016c6a6dd253623f5f8`).

Apply the BPS file to it with Floating IPS, beat or ROM Patcher JS. The result should be CRC32 `1A3456A0` (SHA-1 `5ccbfc8ceb38481c6543d3fee1c2ddc5050319a8`) and 512 KB. It's a Game Boy game with Super Game Boy support, so keep the .gb extension.

You must provide your own copy of the original Japanese game.

**Download:** `battle-crusher-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/battle-crusher-v1.0).

**Known issues**

* A person hasn't played it from start to finish. Story mode was run to the ending in an emulator with the fights forced.
* Two-player mode was tested with two linked emulators, not on real Game Boys. Real hardware is untested.

**Changelog**

* **v1.0**: first release.
