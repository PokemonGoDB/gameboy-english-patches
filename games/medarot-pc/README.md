# Medarot: Parts Collection (Game Boy) - AI English translation patch v1.1.1

**Medarot: Parts Collection** (メダロット パーツコレクション) is a 1998 Game Boy side game to the first *Medarot* (*Medabots*), released only in Japan. The witch Milky carries Yuuki off to a world where only Medabot owners may live, and you go after her: climbing towers, winning Robattles, collecting up to 240 parts and building your own team. It supports the link cable and has a Super Game Boy border.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

## New in v1.1: battle animation skip

* In a Robattle, **hold START and press RIGHT** to turn the skip on. Do the same again to turn it off. A sound confirms each switch. It is off every time you turn the game on.
* With it on, attacks move much faster: about 40% less time per attack in testing. Messages keep their normal speed so you can read them, and battles play out exactly as they would with animations.
* At the "START to fight" screen, pressing START also starts the turn, as usual. To switch the skip without starting the turn, hold RIGHT and then press START.
* Link battles always play in full.

v1.1 also fixes a few small display faults, listed in the changelog.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Opening scene, original and English](images/01-intro.png)

![Phone menu, original and English](images/02-phone-menu.png)

![Medabot parts, original and English](images/03-medabot.png)

![Save screen, original and English](images/04-save.png)

![Choosing a team, original and English](images/05-team.png)

![Robattle, original and English](images/06-battle.png)

![Hidden options menu, original and English](images/07-options.png)

![Super Game Boy border, original and standard edition](images/08-sgb-border.png)

**Two editions**

* **Standard** uses the English *Medabots* names: Medabot, Robattle, Henry, Metabee and so on.
* **Medarot names** uses the Japanese series names: Medarot, Robottle, Hikaru, Metal Beetle and so on. The title logo reads MEDAROT.

The two are otherwise the same translation. Pick one and apply it to the original Japanese ROM.

**What's translated**

* A new English title logo for each edition, redrawn from the Japanese one.
* The whole script: every conversation, battle message and item message.
* Medabot, part, move, medal, item and Medafighter names.
* Menus, status screens, the opening notice, the story captions and cutscene lettering drawn as pictures, the link menus and the credits.
* The hidden options menu and the unused test screens.
* The Super Game Boy border (standard edition), which now says MEDABOTS.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logos were redrawn with OpenAI's Codex.
* An independent AI reviewer checked the English against the Japanese, and its fixes were applied.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original game. Japanese ROM: Medarot - Parts Collection (Japan), CRC32 `F4CAB596`, SHA-1 `eec1245abb1d97cd2df976fdf179c924a4efa720`.
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `F2C309EE`. The Medarot names edition's has CRC32 `28E0E75E`.
3. Keep the `.gb` extension. The patched ROM is 1 MB, twice the size of the original, and uses an MBC5 mapper.

**Download:** `medarot-pc-en-1.1.1.bps` (Medabots names) or `medarot-pc-en-medarot-names-1.1.1.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-pc-v1.1.1).

**Secrets and unused content**

* **Hidden options menu.** On the title screen, hold SELECT and press START. It has a music test, a sound effect test and Erase Data.
* **Unused screens.** The ROM also holds a sound test, a map and message test and a story, event and level select that nothing in the game opens. Their text is translated.
* **Shop and lottery.** The ROM holds shop and lottery text, apparently carried over from the first game. We found no way to open them, so they look unused. The messages for winning or losing a part after a story battle were never seen in play either.
* **Soft reset:** A + B + SELECT + START. We found no cheat code.

**Known issues**

* The patch has not been tried on a real Game Boy. It was checked in emulators.
* The story was not played from start to finish. Its field scripts were run in the emulator, and menus, battles and link screens were checked there.
* Start a new game. A save made on the Japanese game stores names in Japanese, and they show up scrambled in English.
* Link play (a friendly Robattle, a part trade and a serious Robattle) was tested between two emulators, both running the patched game.
* The company logos are unchanged. The Medarot names edition keeps the original Super Game Boy border.

**Changelog**

* **v1.1.1** (both editions): small icons could be left on top of the medal screen, over the word "Spec" for example. They are now cleared.
* **v1.1** (both editions):
  * New battle animation skip (hold START, press RIGHT).
  * Leftover letters after a shorter prompt on the team screen are gone.
  * The win rate on the save screen lines up with the other figures.
  * The medal card says "Lvl", so the number no longer runs into the label.
  * Fixed a broken frame line on the tutorial's parts screen.
  * The "Link Menu" heading no longer touches its frame.
  * Fixed a wrong letter in the small badge on the standard edition's title screen.
* **v1.0.1**: the standard edition's Super Game Boy border says MEDABOTS. The Medarot names edition is the same as in v1.0.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* Medabot and part names follow the [Medabots team's English translation of the first Medarot](https://github.com/Medabots/medarot1) where it has them.
