# Medarot 5: Kuwagata Version (Game Boy Color) - AI English translation patch v1.2

**Medarot 5: Susutake Mura no Tenkousei** (メダロット5 すすたけ村の転校生, Kuwagata version) is a 2001 *Medarot* (*Medabots*) RPG for the Game Boy Color, released only in Japan. You move to Susutake Village, rebuild the school's failing Medabot club, build your own Medabots from Parts and Medals, and Robattle your way through the school tournament while someone in town is stealing Medals. The Kabuto version is patched separately ([Kabuto page](../medarot-5-kabuto/README.md)).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen: original, Medabots edition and Medarot names edition](images/title.png)

![Config screen, original and English with the Animations setting](images/10-config.png)

![Field menu, original and English](images/02-menu.png)

![Medawatch menu, original and English](images/03-watch.png)

![Part details, original and English](images/04-part.png)

![Parts list, original and English](images/05-parts.png)

![Shop, original and English](images/06-shop.png)

![Robattle, original and English](images/07-battle.png)

![Parts library, original and English](images/08-library.png)

![Combo Viewer, original and English](images/09-combo.png)

**Battle animations can be turned off** (new in v1.1). On the title screen, open **Config** and set **Animations** to **Off**. The attack animations are skipped; the messages, GUARD and CRITICAL, damage and HP bars still show, and battles run about 20% shorter. It is **On** by default, is kept with your save, and link battles always play in full.

**Two editions**

* **Standard** uses the English *Medabots* names: Medabot, Robattle, Henry and so on. The title logo reads MEDABOTS 5.
* **Medarot names** uses the Japanese series names: Medarot, Robottle, Hikaru and so on. The title logo reads MEDAROT 5.

The two are otherwise the same translation. Pick one and apply it to the original Japanese ROM.

**What's translated**

* A new English title logo for each edition, redrawn from the Japanese one.
* The whole script: every conversation, battle message and item message.
* Medabot, part, move, medal, item and character names.
* Menus, status screens, shops, battle lettering and other signs drawn as pictures, and the link menus.
* English name entry, and default nicknames for your Medabots.
* The hidden test mode and the developer menus left in the ROM.
* The ending staff credits (names are written in Roman letters).
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logos were redrawn with OpenAI's Codex.
* An independent AI reviewer checked the English against the Japanese, and its fixes were applied.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original game. Japanese ROM: Medarot 5 - Susutake Mura no Tenkousei - Kuwagata (Japan), CRC32 `014083A8`, SHA-1 `3fcc292449da992f04c61d9117f3d5cc1bef446f`.
2. Apply one patch with Floating IPS, beat or ROM Patcher JS. The standard edition's patched ROM has CRC32 `473CB622`. The Medarot names edition's has CRC32 `89594956`.
3. Keep the `.gbc` extension. The patched ROM is the same 4 MB size as the original.

**Download:** `medarot-5-kuwagata-en-1.2.bps` (Medabots names) or `medarot-5-kuwagata-en-medarot-names-1.2.bps` (Medarot names) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/medarot-5-kuwagata-v1.2).

**If your copy has CRC32 `A6A7D206`:** some dumps in circulation differ from the ROM above only in the title bytes of the cartridge header. The release page also has `medarot-5-kuwagata-en-1.2-for-A6A7D206.bps` and `medarot-5-kuwagata-en-medarot-names-1.2-for-A6A7D206.bps` for that copy. They give the same patched ROMs.

**Secrets and unused content**

* **Test mode.** On the title screen, press A or START while holding SELECT, and keep SELECT held until the screen changes (about three seconds). It has a music test, a sound effect test and Erase Save Data.
* **Developer menus.** The ROM holds a map warp panel and a tool menu (items, parts, medals, portraits, sprites, sound, enemies, messages) that nothing in the game opens. Their Japanese text is translated.
* **Unused content.** Eight empty item slots, placeholder names and test battle lines for a dummy opponent.
* **Soft reset:** A + B + SELECT + START. We found no cheat code.

**What was not tested** (v1.2)

* The story after the first school hallway, the tutorials, and the ending with its staff roll have not been seen on screen.
* Link play screens, popups in the two minigames and the part won or part lost screens have not been seen.
* Part sell lists, part and medal detail pages, 9 of the 12 sweets names and popups outside the opening are unseen.
* Only one robattle was checked in the list sweep, started from a saved state: other foes, skills, terrains and the results are unseen.
* Messages that close by themselves were checked by page count only, not watched on screen.
* The text-reading (OCR) scan and the screen-by-screen review record were not redone for this version, and the flagged differences between Japanese and English screenshots were not all reviewed.
* Saves made with 1.0 or with the Japanese game were not tried on 1.2.

**Known issues**

* Not tested on real hardware. It was checked in emulators.
* Not played through by hand.
* Saves made with v1.1 of this patch carry over. Save states made with v1.1 should not be used: save in the game instead.
* Start a new game if you are coming from the Japanese game. A save made on the Japanese game stores names in Japanese, and they can show up scrambled in English.
* A name in kana kept from an older save can show wrong letters.
* Opening the hidden developer menu (only possible by editing memory or with cheats) can leave garbled text on the screen behind it.
* Link play was tested between two emulators with an earlier version: friendly and serious Robattles, part trades and handing over a Medal. The link screens were not looked at again on v1.2.

**Changelog**

* **v1.2**: bug fix. The climbing minigame turned the screen white and froze after a few seconds; this happened in v1.0 and v1.1. The translation itself is unchanged.
* **v1.1**: adds the Animations On/Off setting. The ending staff credits, which showed scrambled letters in v1.0, are now in English. Fixes a few misspelled character names, one honorific, two awkward line breaks, a brief flicker of Japanese on the battle's Combo panel and a "BACK" button that could read as "BUCK".
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* Medabot, part and character names follow existing English fan and official naming, including Medapedia.
