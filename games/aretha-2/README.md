# Aretha II (Game Boy) - AI English translation patch v1.0.2

**Aretha II** (アレサII) is a 1991 Game Boy RPG by Japan Art Media and Yanoman, released only in Japan and the sequel to Aretha. Peace has returned to the Kingdom of Aretha after King Howard's defeat, and Materia is back with old Floyd, who raised her. Then word comes that the Aretha-Gi has been found, and Warwick is sent to bring back her head.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title, original and English](images/00-title.png)

![Opening, original and English](images/01-opening.png)

![Dialogue, original and English](images/02-dialogue.png)

![Main menu, original and English](images/03-menu.png)

![Shop, original and English](images/04-shop.png)

![Battle menu, original and English](images/05-battle.png)

![Magic list, original and English](images/06-magic.png)

**What's translated**

* The opening, all story dialogue, the endings and the staff roll.
* Menus, shops, status screens, party change, name entry and save/load.
* Battle messages, and the names of every character, monster, item and spell.

Character and place names follow the Hardcore Gaming 101 article on the Aretha series. The title screen is already in English and is unchanged.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text from the Japanese ROM and rebuilt the text tables, with a new lowercase alphabet drawn to match the game's own capitals. The game's slanted capital A and its Y, which read like a 4, were redrawn.
* Independent reviews of earlier builds compared the English with the Japanese and the screens with the originals. The reported fixes are included.
* The emulator started 1,235 script labels from a saved state and skipped fights for this check. It compared 1,453 runs with the Japanese game, including 326 paths through Yes/No questions. It checked the answer the game actually received at each prompt.
* For v1.0.1, every scripted battle was fought and the healing drugs were used, in the emulator, against the Japanese game.
* For v1.0.2, the emulator opened the lists and popups in both languages. All 61 area names were checked during an Irkuda Wing map transition by changing the name index. The emulator also displayed the remaining nonempty text records separately.
* The judgement calls (names) were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Aretha II (Japan), CRC32 `086E4FC5`, SHA-1 `5634a05ea8e93af3dd0e41823576bf6295f8df1f`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `E4D9A184` and SHA-1 `189041f3d949a507b6791d5c26ca029afbb43535`.
3. Keep the `.gb` extension. The patched ROM is 512 KB and uses the MBC1 mapper with battery save (the original uses MBC2).

A save from the Japanese game loads, but names stored in it can display incorrectly with the English font. Use System, then Rename to re-enter them.

**Download:** `aretha-2-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/aretha-2-v1.0.2).

**Secrets**

No debug menu and no button code was found. These are in the game already:

* **Title bubbles:** wait on the title menu until the screen with rising bubbles appears, then hold Left or Right to push them.
* **Music player:** buy CD/Aretha (2800 PERA) at the Apple Mart counter that also sells the Secret Box, use it and answer YES. It plays 34 tracks with their names.
* **Fortune teller:** Aretha Luck, sold at the same counter for 17800 PERA, gives one of seven fortunes.

**Hidden opponents** (found in the game's scripts and run in the emulator by jumping to them; spoilers):

| Talk to | When | You fight | Prize |
| --- | --- | --- | --- |
| Goddess's Light | after speaking with the Queen Ant | DeathDarter and Meganeura | Testament A |
| The soldier who asks where you are going | after beating the Red Dragon, before using the Amulet | three monsters called Game Boy | Millennium B |
| The wizard who says it is too early for you | after the battle in the Barbara scene, until the Lux scene | ??? | PentaDrgn C |

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* Later story scenes, battles and menus were checked in the emulator by jumping to them. Only the opening was walked as a route.

**Technical notes (for the curious)**

* The ROM is expanded from 256 KB to 512 KB to hold the English text.
* A few windows, boxes and list columns are wider or moved so that English names fit.

**Changelog**

* **v1.0.2**: The blinking menu cursor now leaves a gap before letters. On the status screen, "BRK" now appears under the equipment slot label so it clears long item names. Member names are no longer cut off by the battle command window, and status conditions no longer run into a large H.P. A blank pixel row separates shop prices and battle target H.P from the names above them. The PERA sign lines up with the digits. The gold you win or find stays on screen as long as it does in Japanese. In a few scenes with a character portrait, English lines no longer scroll away before you can press. Item questions, shop greetings and a few other messages are no longer split over two pages, and the treasure chest title is no longer cut off. Battle messages now distinguish Dazed from Duped. In Rename, confirming the initial A enters A and pressing Down selects B. Saves from v1.0 and v1.0.1 carry over.
* **v1.0.1**: using a MachoVite healing drug no longer freezes the game. A long monster name now fits the Capsule message, and a long item or spell name now fits the battle message that uses it. Enemy spell messages now say who the spell is aimed at. Joy is called "Lady Joy" instead of "Lord Joy". A save made with v1.0 carries over.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
* Names: the Hardcore Gaming 101 article on the Aretha series.
