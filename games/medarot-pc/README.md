# Medarot: Parts Collection (Game Boy) - AI English translation patch v1.2

**Medarot: Parts Collection** (メダロット パーツコレクション) is a 1998 Game Boy side game to the first *Medarot* (*Medabots*), released only in Japan. The witch Milky carries Yuuki off to a world where only Medabot owners may live, and you go after her: climbing towers, winning Robattles, collecting up to 240 parts and building your own team. It supports the link cable and has a Super Game Boy border.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**New in v1.2:** battle animations can be turned off from the Options menu, and a few faults are fixed (see the changelog). If you already play an earlier version, patch a fresh copy of the Japanese ROM with v1.2; your save carries over.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Opening scene, original and English](images/01-intro.png)

![Phone menu, original and English](images/02-phone-menu.png)

![Medabot parts, original and English](images/03-medabot.png)

![Save screen, original and English](images/04-save.png)

![Choosing a team, original and English](images/05-team.png)

![Robattle, original and English](images/06-battle.png)

![Hidden options menu, original and English](images/07-options.png)

![Super Game Boy border, original and standard edition](images/08-sgb-border.png)

**Turning battle animations off (optional)**

**Options** on the title screen now has **Anims: Off / Normal / Fast**. With Off, an attack plays without the big Medabot pictures and the shot and hit effects; the field, the messages and the armor bar stay, and attacks take about a third less time. Battle results are the same either way, and the choice is kept in your save. Link battles always play in full.

This replaces the hold START, press RIGHT shortcut of earlier versions, which has been removed.

![The Options menu, original and English](images/09-anims.png)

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
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `277FA10A`. The Medarot names edition's has CRC32 `FF97B24E`.
3. Keep the `.gb` extension. The patched ROM is 1 MB, twice the size of the original, and uses an MBC5 mapper.

**Download:** `medarot-pc-en-1.2.bps` (Medabots names) or `medarot-pc-en-medarot-names-1.2.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-pc-v1.2).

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

* **v1.2** (both editions):
  * Battle animations can now be turned off in Options. The START + RIGHT shortcut is gone.
  * The speed settings read Slow, Normal and Fast (they read Low, Mid and Max).
  * An opponent's name on the versus and result screens could turn into pieces of the dialogue. It now stays.
  * The staff roll ran about six times too long. It now takes as long as the original's, and fewer of its lines run under the two characters.
  * A hint about "Conceal" said the reverse of the original.
  * The part detail screen says "Chrg", so the number no longer touches the label.
  * The part "Pharynx" is now "Phalanx".
  * Opening a Medabot's details during a battle no longer leaves the part names blank afterwards.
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
