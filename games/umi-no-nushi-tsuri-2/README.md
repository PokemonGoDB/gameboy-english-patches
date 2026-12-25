# Legend of the Sea King 2 (Umi no Nushi Tsuri 2, Game Boy) - AI English translation patch v1.2

**Umi no Nushi Tsuri 2** (海のぬし釣り2) is a 1998 fishing RPG for the Game Boy, with Super Game Boy support, released only in Japan. It belongs to the series that began as *Legend of the River King* in English. You set out to catch the Sea King and prove yourself to your dad: you walk the coast, choose your bait and tackle, fish, sell your catch, fend off animals, and raise fish in a tank in the separate Fish Watch mode.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Opening](images/01-opening.png) ![Field menu](images/02-menu.png)
![Fish market](images/03-market.png) ![Battle](images/04-battle.png)
![Fish tank settings](images/05-fish-watch.png) ![Link setup](images/06-link.png)

**What's translated**

* The whole script: dialogue, system messages, fish, bait, tackle, food and item names, and the staff credits.
* Menus and screens drawn as pictures: the title logo, main menu, file select, name entry, field menu, shops, fish market, memo book, ending screens, shop signs and banners, and every Fish Watch screen.
* A variable-width English font. Name entry takes Latin letters.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: the font, a 1 MB ROM with room for the English, and the redrawn graphics.
* The script was revised in a second pass and read by an independent Claude reviewer against the Japanese, and its fixes were applied.
* Every dialogue page was captured in an emulator and read. A new game was played through its opening in both languages, and screens were compared side by side with the original by a second reviewer.
* Link fusion and fish trading were tested on two emulated consoles.
* The game was searched for debug menus and secrets. A developer debug menu is still in the game, but its button combination was switched off before release. Its text is translated. Holding A + B + Select + Start returns to the title. No cheat code or sound test was found. Three fish picture sheets carry an unused artists' label (アイナメ, greenling), which is translated too.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original. Japanese ROM: Umi no Nushi Tsuri 2 (Japan), CRC32 `19FF5B3E`, SHA-1 `8e533bea9ce1ce1f5a984e7cc4414f02bc98f1c1` (512 KB, Super Game Boy enhanced).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 1 MB, with CRC32 `A262004C` and SHA-1 `4c25b6e92a8fe62689e60ad3e7840a7b25e1869d`.
3. Keep the `.gb` extension.

**Download:** `umi-no-nushi-tsuri-2-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/umi-no-nushi-tsuri-2-v1.2).

**Known issues**

* **Saves made on the Japanese game load, but the names in them show as the wrong letters.** Start a new file for the English version.
* The ending was checked by jumping to it in an emulator, not by playing the whole game.
* A few place names in the status window sit slightly left of centre, as some do in the original.
* Tested in emulators only. Not tested on real hardware.
* Not played through by hand.

**Technical notes (for the curious)**

* The patch converts the cartridge to MBC5 and moves the English script and the font engine into new ROM banks.
* The English font is variable-width, drawn into background tiles as each line appears.

**Changelog**

* **v1.2**: fixes the Fishing Log and the Fish Watch memo, where four long fish names ran past their column (a size of 30 cm could read 3 cm and the name on the facing page was garbled). Young Yellowtail is now written Yng. Yellowtail and Big-Eye Flathead is now Big-Eye Flathd. The troll rig's menu label Squid Jig is now Jigs, because it spilled onto the window border. Saves from v1.1 carry over.
* **v1.1**: a few lines read better (the boy now says it is his own dad catching the sardines, and the canoe maker's name tag now reads Canoe Master, as in the dialogue), a rod named "30ft" in an unused message now reads 10ft, and the company in the staff credits reads Yuyu Ltd. Saves from v1.0 carry over; emulator save states made on v1.0 may show garbled text until the next screen change.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
