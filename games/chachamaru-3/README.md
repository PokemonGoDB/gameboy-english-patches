# Chachamaru Boukenki 3: Abyss no Tou (Game Boy) - AI English translation patch v1.0

**Chachamaru's Adventure 3: Abyss Tower** (茶々丸冒険記3 アビスの塔, Chachamaru Boukenki 3: Abyss no Tou) is Human's 1991 dungeon RPG for the Game Boy, released only in Japan. Chachamaru, a wandering fighter, climbs a tower full of monsters and odd characters to rescue a woodcutter's daughter from the demon king Yanonov.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/01-title.png)

![Opening, original and English](images/02-intro.png)

![A scalper at the arena, original and English](images/03-arena.png)

![A racer's challenge, original and English](images/04-rieko.png)

![Menu, original and English](images/05-menu.png)

![Status window, original and English](images/06-status.png)

![Items and equipment, original and English](images/07-items.png)

![Monster book, original and English](images/08-monster-book.png)

**What's translated**

* The title screen and the "END" card.
* The opening, the endings, every conversation and sign, and the battle messages.
* The menus, status, items, choice boxes and all monster and item names.
* The monster book, the sound test and the staff roll.

There is no official English release of this game, so the English names are new.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game. The title was redrawn from the original by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* Every message, sign and monster name was viewed in the emulator. Some screens were reached by forcing the game into them. Nobody has played it through from start to finish, and real hardware is untested.
* The title screen was put on a decision page with screenshots, and I approved it by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Chachamaru Boukenki 3 - Abyss no Tou (Japan), CRC32 `9DFD4BC0`, SHA-1 `9a92ccc5758506a7ad07d251bf6c401fe33ad215`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `14DDB069`.
3. Keep the `.gb` extension. The patched ROM is larger (256 KB instead of 128 KB) and uses the same MBC2 mapper and save.

**Download:** `chachamaru-3-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/chachamaru-3-v1.0).

**Good to know**

* A save from the Japanese game loads in the English one.

**Secrets**

On the title screen, **B, Select, Up, Up, Select, Down, Down, A** shows the ending (spoilers).

While walking, press **Select** to show the floor number. While it is up, press **Up**, then one of these:

| Keys after Up | Effect |
| --- | --- |
| Down, Start, Right, Start, Right, Left, A | Monster book |
| Start, Right, Down, Left, Start, Down, A | Sound test |
| Down, Left, Right, Start, Right, Down, A | 34,000 EXP (level 16 from a new game) |
| Right, Right, Left, Start, Start, Left, A | Super Weapon, Super Armor and Super Shoes |
| Left, Down, Start, Left, Start, Right, A | Bread never runs out |

The game also holds an unused walk-through-walls switch that no button code reaches.
