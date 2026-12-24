# Super Chinese Land 3 (Game Boy) - AI English translation patch v1.0

**Super Chinese Land 3** (スーパーチャイニーズランド3) is Culture Brain's 1995 Game Boy action RPG, released only in Japan. Jack and Ryu walk a world map and fight in real time, alone or with a second player over a link cable, to seal the demons away again and bring peace back to their land.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen with its Super Game Boy border](images/01-title.png)

![Dialogue](images/02-dialogue.png) ![Shop](images/03-shop.png)
![Inn](images/04-inn.png) ![Field menu](images/05-menu.png)
![Password screen](images/06-password.png)

**What's translated**

* All the dialogue, items, techniques, enemies, shops, menus, the password screen (with a Latin keyboard), the story viewer and other hidden screens, the ending and the staff roll.
* The title logo and the Super Game Boy border.
* Kanji that is part of a picture, such as the festival banner and the helmet marks, is left as drawn.

**Names**

Jack, Ryu and Chinaland follow the official English releases of the first two games, *Ninja Boy* and *Ninja Boy 2*. This game is also on the *Super Chinese Land 1-2-3'* cartridge (as 3'), and the script matches [our translation of that cartridge](../super-chinese-land-123/README.md).

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* The English title lettering was drawn with OpenAI's Codex.
* An independent Claude reviewer checked the screens and the English before release.
* The title screen was shown with screenshots and approved by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Super Chinese Land 3 (Japan), CRC32 `E01CAF0B`, SHA-1 `6d8ef3fdd1702d629c679636698e1d483fc3723b`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `5387A0F1` and SHA-1 `a78a88bb718cc4893b376e28613b57807d823a5c`.
3. Keep the `.gb` extension. The ROM grows from 256 KiB to 512 KiB.

**Download:** `super-chinese-land-3-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/super-chinese-land-3-v1.0).

**Secrets**

At the title, choose **Resume**, pick the players, level and hero, type one of these passwords and choose **End**.

| Password | What it does |
| --- | --- |
| `KAJB` | Start at level 50 with full items |
| `eFLTG` | Start at level 50 with fewer items |
| `EZUL` | Story viewer |
| `EIR` | Ending |
| `afR` | Message viewer |
| `LXe` | Screen viewer |
| `FBiY` | Item shop |
| `YNS` | Vehicle shop |
| `LPB` | Inn |
| `EOB` | Convenience store |
| `fNS` | Field status menu |
| `fNU` | Show the current password |
| `fPU` | Load a password without starting |
| `PPFC` | Command battles (enter `fPU` and a password first) |
| `ABUh` | Ryu joins as a second character |

* In the viewers, Left and Right change the number by one, Up and Down by sixteen, A runs it and B leaves.
* Some two-letter entries are refused twice, and the third try starts you in a town with preset stats (for example `Be` in Donko).
* The game has a sound test whose password needs a character the keyboard doesn't have, so it can't be entered, in Japanese either.
* A debug warp routine is still in the game, but nothing opens it.

**Known issues**

* It hasn't been played start to finish. Many scenes were reached with the hidden passwords.
* Two-player mode was checked through character selection and the opening between two emulated consoles, not a whole game.
* The patch has not been tried on real hardware.

**Changelog**

* **v1.0**: first release.
