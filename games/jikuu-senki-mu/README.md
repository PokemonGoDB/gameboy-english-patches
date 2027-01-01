# Jikuu Senki Mu (Game Boy) - AI English translation patch v1.1

**Jikuu Senki Mu** (時空戦記ムー, "Space-Time Saga Mu") is a 1991 Game Boy RPG by Hudson, released only in Japan. A boy or girl wakes in the lost land of Mu, where a monster army is closing in on King Lars, and gathers a party to fight back in turn-based battles. You give your hero a name and build their face. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/01-title.png)

![Name entry and face editor, original and English](images/02-opening.png)

![Camp menu and shop, original and English](images/03-menus.png)

![Four-enemy battle, original and English](images/04-battle.png)

![Church, original and English](images/05-church.png)

## v1.1 release notes

Apply `jikuu-senki-mu-en-v1.1.bps` directly to the original Japanese ROM
(CRC32 `435C4697`). The resulting English ROM has CRC32 `3FF8743C`.
If you played v1.0, keep your battery save and choose Continue.

* Leaving the name blank now gives the hero the default name Chokki. Continue also recognizes that default in v1.0 battery saves. The cursor tracks the selected character in both directions and skips empty cells. Selecting the colon leaves a gap before Next. Capital O and zero now look different in typed names, including names loaded from a save. The face editor keeps stat labels intact.
* Shop labels leave a gap above prices and keep the right border intact. Thunder Sword and Holy Vestment are now Storm Sword and Holy Robe.
* Dialogue now waits for input before lines scroll out of view. Two long shop and welcome messages fit the window.
* Move shows Radol, the last town. Party conditions, the swap warning, spare prompts and all 28 debug warp labels now display in English.
* Rosanna’s full name fits beside HP in Camp and the status selector. The debug warp list clears the previous label when you change destinations.
* Enemy graphics no longer overwrite the Attack command in crowded battles.

### How far we replayed

We started a new game in Japanese and English, left Elibe, defeated Devil Ant and beat Big Worm in the opening cave.
The rest of the first 90 minutes, later story events and the ending were not reached.
The continuous route covered 20 of 729 script IDs. We checked the staff roll separately. We used temporary emulator states to check shops, parties, battles, debug labels and later dialogue. Those checks do not establish the timing of later scenes during normal play. We cycled through the debug warp names without visiting each destination. Save tests used scratch files.

Not tested on real hardware.

Not played through by hand.

**What's translated**

* The whole story, every townsperson, the opening crawl and the staff roll, with a new variable-width font.
* The title screen, redrawn in English.
* A Latin-letter name entry screen and the face editor.
* Every menu, item, spell, monster, battle message, shop, inn, church and storehouse screen.
* A leftover debug menu.

**Names**

There is no earlier English naming to follow. The party includes Tarkus, Haman, Mikhail, Flare, Jean, Hilda, Manon and Rosanna, and the towns include Prina, Nimol, Dizara, Elibe, Sura and Goddess.

**How v1.0 was made and checked**

* Claude translated the game and wrote new code so English text fits.
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, with many of them reached by setting up the game's state rather than by playing there. The original checks stopped short of a full campaign. See the v1.1 recheck above for the expanded battle and party tests.

**How to patch v1.1**

1. Get your own copy of the original Japanese ROM: Jikuu Senki Mu (Japan), 256 KB, CRC32 `435C4697`, SHA-1 `799790fdf14c6202a44e5c9a18023fa4245243b8`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `3FF8743C`.
3. Keep the `.gb` extension. The patched ROM is 512 KB and uses the MBC5 mapper with battery save.

Once the hero knows many spells, the status screen takes a second or two longer to open than in the Japanese game.

If you played the Japanese game, start a new game. Japanese battery saves load with a blank hero name. Emulator save states from the Japanese game are incompatible.

**Download:** `jikuu-senki-mu-en-v1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/jikuu-senki-mu-v1.1).

**Secrets**

* The game holds a debug menu that cannot be opened in normal play. It can open all areas and towns, set event flags and list warp spells.
* No sound test or cheat code was found.
