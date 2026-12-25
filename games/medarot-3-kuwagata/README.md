# Medarot 3: Kuwagata Version (Game Boy Color) - AI English translation patch v1.0.2

**Medarot 3: Kuwagata Version** (メダロット3 クワガタバージョン) is a 2000 *Medarot* (*Medabots*) RPG for the Game Boy Color, released only in Japan. Ikki (or whatever you name him) sets his sights on being the best Medafighter in the world. With his Medabot he enters the Medalympics, a Robattle tournament whose winners get to travel into space, while the Rubberrobo Gang gets up to its usual schemes. The Kabuto version is patched separately ([Kabuto page](../medarot-3-kabuto/README.md)).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Title menu, original and English](images/01-menu.png)

![Settings, original and English with the Animations line](images/02-settings.png)

![Opening, original and English](images/03-intro.png)

![Parts, original and English](images/04-parts.png)

![Shop, original and English](images/05-shop.png)

![Medals, original and English](images/06-medals.png)

![Robattle, original and English](images/07-battle.png)

![Attack message, original and English](images/08-attack.png)

**Battle animations can be turned off.** On the title screen, open **Settings** and switch **Animations** to **Off**. Attack, support and Medaforce scenes are left out rather than sped up. Messages print at the same speed. Attack and action announcements stay for two seconds after they finish (A or B moves on sooner), and result messages stay as long as in the Japanese game. The rules and results do not change. It is **On** by default and is kept with your save. Link battles always play in full.

**Two editions**

* **Standard** uses the English *Medabots* names: Medabot, Robattle, Erika, Koji and so on. The title logo reads MEDABOTS 3.
* **Medarot names** uses the Japanese series names: Medarot, Robottle, Arika and so on. The title logo reads MEDAROT 3.

The two are otherwise the same translation. Pick one and apply it to the original Japanese ROM.

**What's translated**

* A new English title logo for each edition, redrawn from the Japanese one.
* The whole script: every conversation, battle message and item message.
* Medabot, part, move, medal, item and character names.
* Menus, status screens, shops, chapter cards, signs and lettering drawn as pictures, and the link and transfer menus.
* English name entry with upper and lowercase letters.
* The hidden test mode and the developer menu left in the ROM.
* The ending staff credits (names are written in Roman letters).
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logos were redrawn with OpenAI's Codex.
* Independent AI reviewers checked the English and the patched game, and their fixes were applied.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original game. Japanese ROM: Medarot 3 - Kuwagata Version (Japan), CRC32 `BC617834`, SHA-1 `5207698702d206046dd105b07e0c0bbdbc6ed39c`.
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `E70E4066`. The Medarot names edition's has CRC32 `109D4F40`.
3. Keep the `.gbc` extension.

**Download:** `medarot-3-kuwagata-en-1.0.2.bps` (Medabots names) or `medarot-3-kuwagata-en-medarot-names-1.0.2.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-3-kuwagata-v1.0.2).

**Secrets and unused content**

* **Test mode.** On the title screen, hold SELECT while pressing START, and keep holding until the screen changes. It has a sound test and Delete Save Data.
* **Shop shortcut.** Press SELECT on a shop's main menu to jump to the next shop.
* **Shop passwords.** The shop's Password entry accepts 604 codes, one for each Part. The English game takes the same codes as the Japanese one.
* **Developer menu.** The ROM holds a debug menu that we found no way to open in the normal game. Its text is translated.

**Known issues**

* Not tested on real hardware. It was checked in emulators.
* Not played through by hand.
* The story was not played from start to finish. Messages were displayed one by one, and menus, shops, battles and other screens were checked in the emulator, many of them opened directly.
* A save works in both the Japanese game and the patched game, but names typed in one show wrong letters in the other. Start a new game if that bothers you.
* Link play was tested between two emulated consoles running Kabuto and Kuwagata: a Robattle, a Part trade, giving a Medal and closing the link. It has not been tried on real hardware.

**Changelog**

* **v1.0.2**: the Drive A, B and C labels of a transformed Medabot no longer show garbled letters; the right page arrow on the medal pages no longer covers the last letter of long medal names; with battle animations off, attack announcements stay on screen longer; the money label in the shop and paint shop no longer runs into its frame; a misspelled Medaforce short name and the map check label are corrected; the developer menu no longer wipes its own window. Saves from earlier versions carry over; apply the new patch to the original ROM.
* **v1.0.1**: quoted words and titles now use English quotation marks instead of the Japanese corner brackets, and nine battle quips have a colon after the speaker's name. Saves from v1.0 carry over; apply the new patch to the original ROM.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* Medabot, part and character names follow existing English fan and official naming, including Medapedia.
