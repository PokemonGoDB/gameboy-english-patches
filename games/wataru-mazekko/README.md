# Super Mashin Hero Wataru: Mix-Up Monsters (Game Boy) - AI English translation patch v1.0

**Mix-Up Monsters** (超魔神英雄伝ワタル まぜっこモンスター, Chou Mashin Eiyuu Den Wataru: Mazekko Monster) is a 1997 Game Boy monster-raising game by Banpresto, based on the Mashin Hero Wataru anime and released only in Japan. On Himiko's farm you water Mystery Seeds into MonPets, raise them, take them exploring, fuse them into new kinds and swap them with a friend.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title, original and English](images/01-title.png)

![Series logo, original and English](images/02-series-logo.png)

![Intro, original and English](images/03-intro.png)

![Himiko's tips, original and English](images/04-tips.png)

![Pet status, original and English](images/05-status.png)

![Records, original and English](images/06-records.png)

![Name entry, original and English](images/07-name-entry.png)

![Super Game Boy border, original and English](images/08-super-game-boy.png)

**What's translated**

* The title logo, the series logo and the Super Game Boy border.
* All of Himiko's lines, the hints and the care messages.
* The menus, maps, status and records screens.
* The names of all 128 MonPets, their families, the places and the food.
* The name entry screen, now with English letters and numbers.
* The staff roll.

There are no official English names for this game, so the MonPet names are new.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game. The logos and the border sign were redrawn from the originals by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, and swapping pets was tested on two linked emulated Game Boys. Some screens, such as the ending, were reached by forcing the game into them. Nobody has played it through from start to finish, and real hardware is untested.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Chou Mashin Eiyuu Den Wataru - Mazekko Monster (Japan) (SGB Enhanced), CRC32 `B3E8028D`, SHA-1 `66e8df39ac137fe2b92581f2d88adfa0b0c3ac14`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `DA2746F0`.
3. Keep the `.gb` extension. The patched ROM is larger (1 MB instead of 512 KB) and uses the MBC5 mapper. It keeps the same kind of save.

**Download:** `wataru-mazekko-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/wataru-mazekko-v1.0).

**Good to know**

* A save from the Japanese game loads in the English one. A player name typed in Japanese stays in Japanese.
* Swapping over the link cable is fussy about timing, as it is in the original. If it fails, try again.
* Scrolling through the Records list slows the music for a moment.

**Secrets**

No button codes, debug menu, sound test or unused text were found.
