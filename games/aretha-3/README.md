# Aretha III (Game Boy) - AI English translation patch v1.2

**Aretha III** (アレサIII) is a 1992 Game Boy RPG by Japan Art Media and Yanoman, released only in Japan and the third of the Game Boy Aretha games. Two years after Materia defeated Howard, she and Doll are sent twenty years into the past, where they meet King Leparton and Familsa as young people.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Opening, original and English](images/01-opening.png)

![Dialogue, original and English](images/02-dialogue.png)

![Main menu, original and English](images/03-menu.png)

![Status screen, original and English](images/04-status.png)

![Shop, original and English](images/05-shop.png)

![Battle, original and English](images/06-battle.png)

**What's translated**

* All story and townspeople dialogue.
* Menus, shops, status screens, party change, name change and save/load.
* Battle messages, and the names of every character, monster, item and spell.

Names match the Aretha II patch. The title screen is already in English and is unchanged.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text from the Japanese ROM and rebuilt the text tables, with a new lowercase alphabet drawn to match the game's own capitals. The game's slanted capital A and its Y, which read like a 4, were redrawn.
* An independent reviewer checked the English against the Japanese and the screens against the originals. Its fixes were applied.
* Every script record with text, and every answer to its questions, was run on screen in the emulator and compared with the Japanese game.
* The judgement calls (names, a few jokes and item names) were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Aretha III (Japan), CRC32 `430D3D6B`, SHA-1 `f57ff26d31283c88cc4c414b18ef6f182d07da9d`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `73EE31B4`.
3. Keep the `.gb` extension. The patched ROM is 512 KB (the original is 256 KB) and uses the same MBC1 mapper with battery save.

Start a new game if you can. A save from the Japanese game keeps its stored names, which show as garbled letters until you change them (System, then Name Change).

**Download:** `aretha-3-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/aretha-3-v1.2).

**Coming from an earlier version?** Apply v1.2 to the original Japanese ROM again. Your save works. If you won a story fight on v1.0, the rest of that scene could freeze or be skipped: load a save from before the fight if you have one.

**Secrets**

* **Music mode:** using the Aretha CD item shows MUSIC MODE, where A plays the tracks.
* **Hidden character** (spoiler): the script has a "Hidden CHR 2" who says you actually found them, hands over an item that teaches every spell, and can be followed by a fight with three monsters called Game Boy. How to reach them in normal play is not known.
* **Test items** are still in the game's data (ARETHA1, ARETHA2 and others).
* No debug menu and no button code was found.

**Known issues**

* Later story scenes, battles and menus were checked in the emulator by jumping to them, not by playing the game through.
* Not tested on real hardware.
* Not played through by hand.

**Technical notes (for the curious)**

* The ROM is expanded from 256 KB to 512 KB to hold the English text.
* A few windows, boxes and list columns are wider or moved so that English names fit.
* Four long monster names are shortened to fit the battle boxes.

**Changelog**

* **v1.2**: in battle, the label for a condition (asleep, confused and so on) no longer covers the H.P number next to it. Five labels are now shorter words: SLEEP, FEAR, VENOM (poisoned), DAZED (confused) and DUPED (hallucinating). Broken equipment on the status screen now shows its full name, with BRK on the line below (before, BRK covered the end of long names). The level-up message keeps the number on the same line. The text of the debug items now stays inside its frame, and so do the titles of two choice boxes (choosing a partner, and rock-paper-scissors). Three unused debug items again do what they did in the Japanese game. In battle, the command window no longer covers party names longer than five letters. The amount of money you win stays on screen as long as it does in Japanese, and the title of the treasure chest message is no longer cut off by the YES/NO window.
* **v1.1**: using a MachoVite healing drug no longer freezes the game. After a story fight, the rest of the scene now plays (in v1.0 it could freeze or be skipped, with its rewards). The character in the first room is no longer a black shape. Long monster names now fit the Capsule message, and long item names fit the battle messages. MegaFlash and MachoVite are spelled the same way in the combination notes as in the item list.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
* Names: the Hardcore Gaming 101 article on the Aretha series, as used for Aretha II.
