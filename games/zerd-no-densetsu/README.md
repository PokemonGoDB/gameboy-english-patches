# Zerd no Densetsu (Game Boy) - AI English translation patch v1.0.1

**Zerd no Densetsu** (ザードの伝説, "Legend of Zerd") is Vic Tokai's 1991 Game Boy RPG, released only in Japan. A prince sets out to stop his brother, meets a sorceress, and finds that the legendary hero he is looking for is closer than he thinks. We found no earlier English translation (an existing hack only adds Game Boy Color compatibility).

**This patch also fixes the game on Game Boy Color:** the Japanese cartridge stays on a blank screen on a Game Boy Color or Game Boy Advance, and the patched game starts on them as well as on the original Game Boy.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** redrawn in English after the original, with New Game / Continue.
* **Story:** all the dialogue, in a new proportional font.
* **Menus and battle:** name entry, field menus, items and equipment, spells, shops, inns, storage, battle commands and messages.
* **Ending:** the staff roll, with the same names romanised.

**Game Boy Color fix**

* The Japanese game never gets past a blank screen on a Game Boy Color or Game Boy Advance. It relies on a screen-timing quirk that only the original Game Boy has.
* The patch changes that timing code, so the game now starts on the original Game Boy, Game Boy Color and Game Boy Advance. This was tested in the SameBoy emulator, not on real hardware.

**Good to know**

* Start a new game. A save made on the Japanese version loads, but the hero's kana name can show wrong characters in the English game.
* Hero names can be up to 5 letters.

**Secrets**

* Hidden sound test: on the title screen, move to Continue, press B, then Right, Left, Right, Left, Down. Up and Down cycle through tracks 01 to 12. Press A to play a track. Use the soft reset to leave.
* Soft reset: A + B + Start + Select.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, translation and initial programming. Codex expanded the tests and fixed missing use counts in menus, shops and storage.
* An independent Claude reviewer compared the story with the Japanese and checked screens in an emulator.
* The scripted routes ran in SameBoy. PyBoy and mGBA also reached the game menu.
* For v1.0.1, lists, popups, shops, battle messages and story text were captured again in both languages with scripted setups and compared.
* The title logo was drawn by OpenAI's Codex from the original.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry

   ![Name entry](images/02-name.png)

3. Story

   ![Story](images/03-story.png)

4. Items

   ![Items](images/04-menu.png)

5. Shop

   ![Shop](images/05-shop.png)

6. Battle

   ![Battle](images/06-battle.png)

7. Staff roll

   ![Staff roll](images/07-staff.png)

**How to patch**

Japanese ROM: Zerd no Densetsu (Japan), CRC32 `492EDB36` (SHA-1 `8db8ad90505d9a2b4485e903b9f5d67bb9c0c149`), 131072 bytes.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result should be CRC32 `ECDBC79A` (SHA-1 `a4e05ea05a33b0bbdd5002d2b2611ab017bdfc62`) and 256 KB. Keep the .gb extension.

You must provide your own copy of the original Japanese game.

**Download:** `zerd-no-densetsu-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/zerd-no-densetsu-v1.0.1).

**Known issues**

* Not played through by hand.
* A script played the first part of the game from a new save (59 story scenes). It raised the party's health and attack and ended long fights early. The remaining story text and the ending were checked with forced setups.
* Not tested on real hardware.

**Changelog**

* **v1.0.1**: fixes display faults in v1.0. A v1.0 save carries over.
  * The Run icon in battle is no longer damaged.
  * Items with unlimited uses show two dashes after their name, including in Magic slots on the equipment screen, the Sell list and both storage lists.
  * The key item list shows "Sea Stone" and "Sky Stone" in full, and no longer erases the right border.
  * The warp list keeps its right border.
  * The equipment screen shows "Mage Robe" in full.
  * Long names no longer erase the borders of the battle item and spell lists.
  * The "can't be tossed" message no longer erases the right border.
  * The save data error screen no longer has a stray mark.
* **v1.0**: first release.
