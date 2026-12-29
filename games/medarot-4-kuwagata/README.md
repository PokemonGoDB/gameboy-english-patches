# Medarot 4: Kuwagata Version (Game Boy Color) - AI English translation patch v1.0.2

**Medarot 4: Kuwagata Version** (メダロット4 クワガタバージョン) is a 2001 *Medarot* (*Medabots*) RPG for the Game Boy Color, released only in Japan. Ikki (or whatever you name him) is back with his Medabot for another round of Robattles, contests and trouble from the Rubberrobo Gang. The Kabuto version is patched separately ([Kabuto page](../medarot-4-kabuto/README.md)).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Title menu, original and English](images/01-menu.png)

![Setup, original and English with the Animations line](images/02-settings.png)

![Opening, original and English](images/03-intro.png)

![Shop, original and English](images/04-shop.png)

![Buying parts, original and English](images/05-shop-list.png)

![Robattle commands, original and English](images/06-robattle.png)

![Attack, original and English](images/07-attack.png)

![Medabird Contest, original and English](images/08-medabird.png)

**Battle animations can be turned off.** On the title screen, open **Setup** and switch **Animations** to **Off**. Attack scenes are not shown; messages stay on screen as long as before and the rules do not change. It is **On** by default and is kept with your save. Link battles work with any mix of settings.

**Two editions**

* **Standard** uses the English *Medabots* names: Medabot, Robattle, Erika, Koji and so on. The title logo reads MEDABOTS 4.
* **Medarot names** uses the Japanese series names: Medarot, Robottle, Arika and so on. The title logo reads MEDAROT 4.

The two are otherwise the same translation. Pick one and apply it to the original Japanese ROM.

**What's translated**

* A new English title logo for each edition, redrawn from the Japanese one.
* The whole script: every conversation, battle message and item message.
* Medabot, part, move, medal, item and character names.
* Menus, status screens, shops, chapter cards, signs and lettering drawn as pictures, the mini-games, and the link menus.
* English name entry with upper and lowercase letters.
* The hidden test mode and the developer menu left in the ROM.
* The ending staff credits (names are written in Roman letters).
* Menus and dialogue use the same proportional font as our Medarot 5 patch.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logos were redrawn with OpenAI's Codex.
* Independent AI reviewers checked the English and the patched game, and their fixes were applied.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original game. Japanese ROM: Medarot 4 - Kuwagata Version (Japan), CRC32 `6A29B9D8`, SHA-1 `10b3e69d19897fd233915e3949d02be71af0e521`.
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `4A99DCCF`. The Medarot names edition's has CRC32 `9C27BCD0`.
3. Keep the `.gbc` extension.

**Download:** `medarot-4-kuwagata-en-1.0.2.bps` (Medabots names) or `medarot-4-kuwagata-en-medarot-names-1.0.2.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-4-kuwagata-v1.0.2).

**Secrets and unused content**

* **Test mode.** On the title screen with PUSH START blinking, hold SELECT and press START. It has a sound test and a save delete option.
* **Voice clips.** After you have seen the ending, save, restart and open Test Mode: the Effect row goes on to 43 voice clips.
* **Developer menu.** The ROM holds a debug menu with no button code; it can only be opened with a memory editor. Its text is translated.

**Known issues**

* Not tested on real hardware. It was checked in emulators.
* Not played through by hand. Messages were displayed one by one, and menus, shops, battles and other screens were checked in the emulator, many of them opened directly.
* A save made in the Japanese game works in the patched game, and names typed there still show in Japanese. Names typed in English may show wrong letters if you take the save back to the Japanese game.
* Link play was tested between two emulated consoles running Kabuto and Kuwagata: Robattles, Link Dark Robo, a part trade and giving a medal. Transfer from Medarot 3 was not tried.

**Changelog**

* **v1.0.2** fixes a freeze on the black screen before Meda Speed-King. Apply the new patch to a clean Japanese ROM and load your in-game save from before the race.

* **v1.0.1**: fixes an empty text box after the "Guard" entry in Terms, blank keys the cursor could stop on in name entry (z now follows y, and & and é were added), long names running over the Road Race name plates, the money label on the paint screen, and & ' , : missing from your name in the ending. In Link Dark Robo and the Dark Robattle it restores the missing placement instruction and removes junk between messages and in the Armor view (the Dark Robattle status screen, garbled in 1.0, is now readable). Long names (such as names typed in Japanese) no longer push letters off the end of a line. The last Japanese lettering found (a fortune stall sign and two race words) is now English, and the artist card at the start is in black with the name in the same order as the staff roll. Patch a fresh copy of the Japanese ROM; saves carry over.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* Medabot, part and character names follow existing English fan and official naming, including Medapedia.
