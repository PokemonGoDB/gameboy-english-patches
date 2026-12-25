# Sanrio Timenet: Kako Hen (Game Boy Color) - AI English translation patch v1.1

**Sanrio Timenet: Kako Hen** (サンリオタイムネット 過去編, "Sanrio Timenet: Past Edition") is Imagineer's 1998 Game Boy Color monster-collecting RPG, released only in Japan. The Pillar of Time, which keeps past, present and future flowing in the computer world Timenet, has been smashed, and the world has split in two. The Old Man of Time e-mails you and sends you into the past to gather the Time Fragments. You catch monsters with Get Cards (and later a digital camera), raise your party, race a rival of the other gender, and meet Hello Kitty, My Melody, Keroppi, Pochacco, Badtz-Maru, Pekkle, Kiki and Lala and many more Sanrio characters along the way. The future half of the story is the separate Mirai Hen cartridge.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Game settings](images/01-options.png) ![Opening](images/02-opening.png)
![Name entry](images/03-name-entry.png) ![Start menu](images/04-start-menu.png)
![Hello Kitty's shop](images/05-shop.png) ![Computer menu](images/06-computer.png)
![Battle](images/07-battle.png)

**What's translated**

* The whole script: 3,022 strings. That covers every NPC and story line, the event scripts, the hints and rumours in the Data menu, the monster encyclopedia (every monster's name and description), items, skills, places, shops, inns, the computer (monster lists, storage, party setup, link screen), battle messages, the race, the points exchange and the save screens.
* Menus and system text: the title menu (New Game / Continue / Options), game settings, the start menu, name entry with an English A-Z / a-z / 0-9 grid, and the copyright line.
* Graphics: a new English SANRIO / TIMENET title logo with a PAST badge, the copyright screen and the other screens with Japanese lettering.
* The password riddle was rewritten so it works in English (the answer is LILY), and the game accepts the English answer.

Sanrio characters use their official English names (Hello Kitty, My Melody, Keroppi, Pochacco, Badtz-Maru, Pekkle, Tuxedosam, Little Twin Stars Kiki & Lala, Hangyodon, Tabo, Gimmefive, the Seven Silly Dwarfs and so on). Story terms follow the Sanrio Wiki where it has them (Old Man of Time, Pillar of Time, Time Fragments, Get Cards, Earth Watch, Zakki, White Zakki). The other monsters, items, skills and places have new English names that keep the original jokes (the starter monsters are Zappup, Lil' Poo and Wispo).

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: a variable-width English font drawn into the unused second tile bank, 4-line text boxes, room for the longer English text, and the redrawn graphics.
* Each line was translated, then revised by a second Claude pass, and harmonised so repeated names and lines read the same.
* An independent Claude reviewer read the script against the Japanese. It found nothing that had to be fixed; its consistency suggestions were applied.
* Automatic checks: every line's width in pixels; every string drawn by the game's own text routines in an emulator and compared pixel for pixel with the expected English; random-input runs looking for freezes. Play routes (opening, name entry, menus, shop, computer, battle, hints) were checked on screen against the original, and their screenshots were scanned with Japanese OCR and with picture templates of Japanese menu words. They found no leftover Japanese.
* The judgement calls were put on a decision page with screenshots, the Japanese and options, and I decided each one by hand.

**Secrets and unused content**

The whole ROM was searched for debug menus, cheat codes, sound tests and cut content. The text in all of them is translated.

* **Debug sign (unused).** A copy of My Melody's flower-field sign in the starting field says "and Debug Mode" and "and strong monsters". It gives the Loot Radar, Solar Bike, Foe-Away x96, Escapeway x96, Digicam, Jetboat and Earth Watch, then a level 96 Hangyo Robo to name. Nothing in the game uses it. The optional **debug patch** below turns the real sign into this one.

  ![Debug sign](images/secret-debug-sign.png)

* **Sound test.** Use the MD Player from the Event Items list (B button in the field) to play any of 44 songs. The MD Player is in a chest. The original's song list showed garbage once it had English names; the patch fixes the routine that reads them.

  ![Sound test](images/secret-sound-test.png)

* **Secret Photo.** The points exchange's photo list has a hidden 7th slot, "??????? ", that becomes "Secret Photo" (1000 points) after about 100 finished races.
* **Unused items.** The Canteen (endless healing water) and the Kitty Ribbon are named and described, but no script, chest or the points exchange gives them. An NPC still mentions the Canteen as a rumour.
* **Test scripts and maps.** Map 0 has placeholder NPC scripts ("Talk at random", a test battle), and two empty template maps hold the text "MAP01 LINE 1" to "LINE10". These are translated in place.
* **No button codes.** The only multi-button check is the soft reset (A+B+Start+Select).

**How to patch**

1. Get your own copy of the original Japanese ROM: Sanrio Timenet - Kako Hen (Japan), CRC32 `458B579D`, SHA-1 `8421e0d0fc356b25df62cde1967e7775a91983c2`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `D1C8ADAA` and SHA-1 `c5225202c015bb9aef20fc30332a754f66035366`.
3. Keep the `.gbc` extension.

The optional debug patch is the same English game plus a one-byte change (byte `0x0859CD`, 05 to 0F) that makes My Melody's flower-field sign the debug sign. Apply it to the original Japanese ROM instead of the main patch, not on top of it. Its patched ROM has CRC32 `D0E5D03F` and SHA-1 `857dee2a676624a95a24eebb719bd25e249ae83c`.

**Download:** `sanrio-timenet-kako-en-1.1.bps` and the optional debug patch `sanrio-timenet-kako-en-debug-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/sanrio-timenet-kako-v1.1).

**Known issues**

* Not played through by hand. The ending, the staff roll and the Old Man of Time's closing speech were checked on screen beside the Japanese by starting the ending script directly; the final battle and the Mars finale maps were checked through the text sweep (every string drawn by the game's own routines).
* Not tested on real hardware.
* Level-up and defeat screens were seen only through the text sweep, not in play.
* Link-cable play (trading and battling with a friend) was not tested with two consoles.
* English lists and menus redraw more slowly than the Japanese ones. Very fast repeated presses can still land the cursor a row or two short of where the original would.

**Technical notes (for the curious)**

* The original draws an 8x8 kana font. The patch adds a variable-width font whose glyphs are drawn into VRAM bank 1 tiles, which the game never uses, so the game's own pictures and frames are untouched.
* English text that does not fit in place moves to new ROM banks, reached through far records from the original text positions. The script interpreter's own text runs stay in place with their opcodes.
* Long English monster names needed a moved name-label buffer: the original 8-character buffer let the key-repeat timer corrupt longer names ("Hangyo RoCo").

**Changelog**

* **v1.1**: fixes found by a re-check of v1.0 against the original.
  * The slot machine's messages, its Quit Yes/No box and its POINTS / BITS labels showed garbage, and winning lines painted white blocks over the reels.
  * The certificate for recording all 161 monsters, the "Sanrio Characters" line under every monster description, and the whole staff roll were unreadable. They are now in English (the staff names in given-name, family-name order).
  * Hello Kitty and the shop counter were covered with leftover letters after closing a shop list, buying or selling, and with white strips and money digits while the Buy and Sell lists were drawn.
  * Shop lists and menus redraw faster when you move the cursor, and quick presses are no longer lost while the English text is drawn.
  * After the ending dialogue, the staff roll's role titles were garbled letters.
  * In the race, the TIME counter and the Retire question showed leftover letters from the course menu.
  * Monster descriptions ended in a small arrow where the original had its end mark; they now end with a full stop.
  * The "remove all gear" question was partly hidden by its Yes/No box; two hints had a word alone on a line; one ending comment ran into the window border.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: Sanrio's official English character names and the Sanrio Wiki.
