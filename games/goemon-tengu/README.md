# Ganbare Goemon: Tengutou no Gyakushuu (Game Boy Color) - AI English translation patch v1.4

**Ganbare Goemon: Tengutou no Gyakushuu** (がんばれゴエモン 天狗党の逆襲, "The Tengu Gang Strikes Back") is Konami's 1998 Game Boy Color RPG, released only in Japan. A boy staying at his grandparents' house in the countryside, a big fan of the Goemon TV show, visits the great tree in the Shrine Woods and is drawn into the Tengu Gang's schemes alongside Goemon, Ebisumaru, Yae and Sasuke. Explore towns, woods, mountains and mines, and fight turn-based battles with jutsu and specials.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Ebisumaru](images/01-ebisumaru.png) ![A Tengu Gang grunt](images/02-grunt.png) ![Yae](images/03-yae.png) ![Goemon](images/04-goemon.png) ![Battle](images/05-battle.png)

![Opening captions, original and English](images/06-opening-captions.png)

![Town signs, original and English](images/07-signs.png)

**What's translated**

* The whole script: all 1,088 messages, story, shops, battles, items, jutsu and equipment descriptions.
* Shop, teahouse, shrine and yes/no choices.
* File select, name entry (a Latin A-Z chart; the default name is Haji, since the game stores 4 letters), the status bar, item, jutsu, equipment, stats and save menus, the world map titles.
* Battles: menus, party and enemy names, specials, the swap screen (Bench / Rear / Front), the win and EXP screens.
* Graphics: the title logo (GOEMON and GANBARE redrawn in the logo's own colours, the cards of the がんばれ tag kept as drawn, and the subtitle as TENGU GANG / STRIKES BACK), the opening and home-scene captions, the party initials, and the readable signs in towns and buildings (teahouse, travel, weapon, item, rice and medicine shops, the tengu hall, the hideout). Signs stay the size of the originals, so a few use a short word, a picture or an initial.

Names use Konami's official English Goemon names (Goemon, Ebisumaru, Yae, Sasuke, Omitsu, Oedo, ryo). Names with no official English were translated fresh: Hagure Town, Shrine Woods, Mt. Tengu, Nether Mine, Tengu Gang, Tengurian, Kuramanda, Kuramaria, Ryunosuke, Maple. Some menus have fixed widths, so items, specials and stats use short forms there (Maki Roll, NP Ball, Myth Pipe, Atk, Def); each item has the same name everywhere, and special moves are called out in full in battle. Ebisumaru keeps his folksy voice.

**How it was made: AI translation, independent checks, human decisions**

* Claude read the script straight from the ROM, translated it, and did the hacking (a variable-width font, relocated text, redrawn graphics).
* An independent reviewer compared all 1,088 messages against the Japanese; its fixes were applied.
* An emulator sweep drew every message in its field or battle box, checking for leftover Japanese and text running off the box; the problems it found were fixed. Opening, home scene, menus, battles and the first area were checked on screen in play.
* The judgement calls (title logo, hero name, short forms, new names, shop signs) were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Ganbare Goemon - Tengutou no Gyakushuu (Japan), CRC32 `D829EB2F`, SHA-1 `337cbcbd185a74c6fd5b10823fda3dcf8dca30e4`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `02F7AEE4`.
3. Keep the `.gbc` extension.

**Download:** `goemon-tengu-en-1.4.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/goemon-tengu-v1.4).

**Debug leftovers and secrets**

The ROM holds an unused debug editor for story flags, treasure and money, plus two sets of test messages. No way to open the editor in normal play was found, and no cheat code or sound test turned up.

**Known issues**

* Not played through by hand. Every message and event was forced on screen in an emulator, but the later story, the last areas and the ending were not reached by play. Please report anything odd there.
* Not tested on real hardware.
* A few curtain signs in towns are stylised patterns and are left as drawn.

**Technical notes (for the curious)**

* The ROM grows from 1 MB to 2 MB. The English text lives in new banks, read through a patched text reader (the original stopped at 256 bytes per scene, which made long English scenes loop).
* A variable-width font replaces the fixed kana cells in dialogue; numbers inserted into text are measured for line wrapping.
* Text pictures (title, captions, initials, signs) are redrawn and recompressed with the game's own LZ format.

**Changelog**

* **v1.4**:
  * The present-day Shrine Woods name on the map popup and in the save box is now in English (it showed as garbled characters).
  * The past-era "Where to go?" map prompt fits the save box.
  * Stray tiles around the edge of one hideout room (out of view in normal play) are gone.
  * Saves carry over; patch a clean original ROM again.
* **v1.3**:
  * The signs in towns and buildings are now in English.
  * The capital O in menus no longer looks like a zero.
  * Saves carry over; patch a clean original ROM again. An emulator save state from v1.2 may look wrong until you leave the area.
* **v1.2**: fixes from a second round of checks.
  * "Ebisumaru" is now readable in the narrow name boxes.
  * The NP cost, EX and Special headers on the menu screens no longer break their frames.
  * Some move, item and teahouse lines now fit their boxes without an extra button press.
  * A few lines reworded, including plural enemy names in battle.
  * Saves carry over; patch a clean original ROM again. Emulator save states from v1.1 may not load correctly.
* **v1.1**: fixes from playtesting.
  * Text that ran out of menus and battle boxes now fits, including with Ebisumaru or another long name in front.
  * The shop (Buy / Sell / Exit), teahouse (Dine / Leave), yes/no and prayer choices are now in English.
  * Items and moves have one name in every list, so what you pick up matches what the menu shows.
  * The Special gauge in the text box no longer draws as a black block.
  * Saves from v1.0 carry over; patch a clean original ROM again. Emulator save states from v1.0 may not load correctly.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Official English names: Konami's English Goemon releases (Mystical Ninja series).
