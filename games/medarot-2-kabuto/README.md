# Medarot 2: Kabuto Version (Game Boy Color) - AI English translation patch v1.0.1

**Medarot 2: Kabuto Version** (メダロット2 カブトバージョン) is a 1999 *Medarot* (*Medabots*) RPG for the Game Boy Color, released only in Japan. Ikki (or whatever you name him) loves Medabots but doesn't own one, until an errand to buy curry ends with a Medal, a Medawatch and a Medabot of his own. From there you collect Parts and Medals, build your own Medabots and Robattle your way through the Rubberrobo Gang's schemes. The Kuwagata version is patched separately ([Kuwagata page](../medarot-2-kuwagata/README.md)).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Title menu, original and English](images/01-menu.png)

![Setup screen: original, then English with Animations on and off](images/03-setup.png)

![Opening scene, original and English](images/02-intro.png)

![Parts list, original and English](images/04-parts.png)

![Part details, original and English](images/05-details.png)

![Shop, original and English](images/06-shop.png)

![Paint shop, original and English](images/07-paint.png)

![Choosing a target in a Robattle, original and English](images/08-battle.png)

![Attack message, original and English](images/09-attack.png)

**Battle animations can be turned off.** On the title screen, open **Setup** and press UP or DOWN to switch **Animations** to **Off**. Attack scenes, explosions, Medaforce cut-ins and support effects are left out rather than sped up. Messages stay on screen as long as before and the rules and results do not change. It is **On** by default and is kept with your save. Link battles always play in full. (When a Medaforce does damage, the target's picture and HP bar still appear.)

**Two editions**

* **Standard** uses the English *Medabots* names: Medabot, Robattle, Erika, Koji and so on. The title logo reads MEDABOTS 2.
* **Medarot names** uses the Japanese series names: Medarot, Robottle, Arika and so on. The title logo reads MEDAROT 2.

The two are otherwise the same translation. Pick one and apply it to the original Japanese ROM.

**What's translated**

* A new English title logo for each edition, redrawn from the Japanese one.
* The whole script: every conversation, battle message and item message.
* Medabot, part, move, medal, item and character names.
* Menus, status screens, shops, signs and lettering drawn as pictures, and the link and transfer menus.
* English name entry with upper and lowercase letters.
* The hidden test mode and the developer menu left in the ROM.
* The ending staff credits (names are written in Roman letters).
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logos were redrawn with OpenAI's Codex.
* An independent AI reviewer checked the English and the patched game, and its fixes were applied.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original game. Japanese ROM: Medarot 2 - Kabuto Version (Japan), CRC32 `BF6BD446`, SHA-1 `01adf621d6e2cbfec46306d69882fc2eb3d92de5`.
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `5460D9C8`. The Medarot names edition's has CRC32 `DDB50060`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB, twice the size of the original.

**Download:** `medarot-2-kabuto-en-1.0.1.bps` (Medabots names) or `medarot-2-kabuto-en-medarot-names-1.0.1.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-2-kabuto-v1.0.1).

**Secrets and unused content**

* **Test mode.** On the title screen, hold SELECT while pressing START, and keep holding until the screen changes. It has a sound test and Delete Save Data.
* **Developer menu.** The ROM holds a debug menu (shop, get items, Parts, Medabots and Medals, enemy battles, message checker, staff roll and more) that we found no way to open in the normal game. Its text is translated.
* **Unused text.** A developer's test line that only the message checker shows.
* **Soft reset:** A + B + SELECT + START. We found no other button cheats.

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* Messages were displayed one by one, and menus, shops, battles and other screens were checked in the emulator, many of them opened directly.
* Start a new game if you are coming from the Japanese game. A save made on the Japanese game stores names in Japanese, and they can show up scrambled in English.
* Link play was tested between two emulated consoles: casual and serious Robattles, a Part trade, a Medal trade, closing the link, and linking Kabuto with Kuwagata.
* The data transfer from *Medarot* (1) or *Parts Collection* was not tried with those games. Its screens and help are translated.

**Changelog**

* **v1.0.1**: fixes to text that did not fit or was left behind. Your v1.0 save works; apply the new patch to the original ROM.
    * Leg Part stats no longer leave letters behind when you scroll the list.
    * On the Medaforce page, "Berserk" and "Support" no longer cover the slash and the number beside it.
    * "Destruction" and "Hot-Blooded" now fit inside their boxes, and a stray mark in the Medal list is gone.
    * The shop's Head, R. Arm, L. Arm and Legs headings no longer show leftover Japanese marks.
    * The Part-grab screen after a serious link Robattle is now in English.
    * A hint that read "Abutton" now reads "A button".
    * In the Medabots names edition, dialogue now calls the games "Medabots 1" and "Medabots 2", as the title screen does.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* Medabot, part and character names follow existing English fan and official naming, including Medapedia.
