# Nintama Rantarou GB (Game Boy) - AI English translation patch v1.0.1

**Nintama Rantarou GB** (忍たま乱太郎GB) is Culture Brain's 1995 Game Boy adventure based on the *Nintama Rantaro* anime and Sobee Amako's comics, released only in Japan. Rantaro, Kirimaru and Shinbei are sent after the seven Rainbow Scrolls as a make-up lesson. Explore castles and villages, learn ninja arts and fight side-on action battles, alone or with a second player over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made the judgement calls before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Story](images/01-story.png) ![Items](images/02-items.png) ![Shop](images/03-shop.png) ![Fight](images/04-fight.png)

![Town signs, original and English](images/signs.png)

**What's translated**

* The whole script: story, town talk, shops, the teahouse, items, ninja arts, equipment and battle messages.
* Menus, the password screens (the 35 kana keys become A-Z and a-i), the staff roll.
* Graphics: the title logo, the Super Game Boy border, the tea house, inn and item shop signs, the ending picture and the fight call-outs.

Some menus have fixed widths, so a few names are short there (the Treasure list shows the scrolls by colour).

**How to patch**

1. Get your own copy of the original Japanese ROM: Nintama Rantarou GB (Japan) (SGB Enhanced), CRC32 `BD223184`, SHA-1 `4110bd38bde1d9a9a20c2a0c73a3e9f799a72847`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `D22FDC77`. Patch the original Japanese ROM, not one already patched with v1.0.
3. Keep the `.gb` extension.

**Download:** `nintama-rantarou-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nintama-rantarou-v1.0.1).

**Changes in v1.0.1**

* In two-player mode the game swaps who is Rantaro and who is Kirimaru in some lines. v1.0 always wrote one of the two, and the teahouse could say "2P" when it meant "1P".
* Two armor names and two boss names were cut short in menus. They are now "Cadet Garb", "Bamboo Mail", "J. Unazuki" and "S. Shinnojo".
* A menu line in the story viewer is indented like the original.
* Some battle and shop-errand messages left one word alone on a line or a page. They are reworded to fit.

**Secrets**

The password screen has hidden words. Type one, then choose **End**.

| Type | Does |
|---|---|
| `KAJB` | start at level 50 with everything |
| `EZUL` | story viewer |
| `EIR` | ending and staff roll |
| `fNS` | field status menu |

Type one of these and choose **End** three times to start in that town: `Ad` Grave Village, `BW` Gadget Village, `Ch` Hanami Village, `EY` Turtle Village, `Fe` Pirate Ship, `Ig` Hidden Fort. The game also holds an unused slot-reel sentence game and an unused warp menu. No way to reach either was found.

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* Text screens were checked in the emulator through the game's own viewers and shortcuts, and by a scripted new game that covers the opening part of the story.
* The sound test has a code that cannot be typed on the keyboard in either version.

**Technical notes (for the curious)**

* The ROM grows from 256 KB to 512 KB to hold the English text.
