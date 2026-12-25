# Power Pro Kun Pocket (Game Boy Color) - AI English translation patch v1.3

**Power Pro Kun Pocket** (パワプロクンポケット) is Konami's 1999 handheld entry in the Powerful Pro Yakyuu baseball series, released only in Japan. Its story mode, Success, drops you into Gokuaku High as a transfer student with a baseball club to rebuild. It also has matches against the computer or a friend over the link cable, and a data room that shows your finished players and their passwords. It runs on a Game Boy Color and on the original Game Boy.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Main menu, original and English](images/01-menu.png)

![Data menu, original and English](images/02-data-menu.png)

![Story scene, original and English](images/03-story.png)

![Name entry, original and English](images/04-name-entry.png)

![Town map, original and English](images/05-town.png)

![Ability Up, original and English](images/06-ability-up.png)

![At bat, original and English](images/07-batting.png)

![Match-up screen, original and English](images/08-matchup.png)

![Team select with every school unlocked, original and English](images/09-team-select.png)

**What's translated**

* A new English title logo, redrawn from the Japanese one.
* The whole Success story: scenes, events, town, training, ability and status screens.
* Versus mode, team select, the in-match panels, calls, banners and result screens.
* The data screens, and the passwords, which now show in Latin letters, digits and symbols.
* Name entry now types in upper and lower case English letters.
* Menus, signs, team name plates and cap lettering drawn as pictures, in color and in black and white.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logo was redrawn with OpenAI's Codex.
* The Japanese and English screens were captured side by side, and an independent AI reviewer checked them. Its fixes were applied.
* The judgement calls (the logo, names, running jokes and the password alphabet) were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Power Pro Kun Pocket (Japan) (Rev 1), CRC32 `894D88F2`, SHA-1 `ae145f2de0d53c19b973c71baaf3f2cca2ca395a`. The first release of the cartridge (Rev 0) is not supported.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `0C7B1109`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB, twice the size of the original.

**Download:** `power-pro-kun-pocket-en-1.3.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/power-pro-kun-pocket-v1.3).

**Passwords**

Data > Password shows the password of a player you have registered, for use in other Power Pro games. Those games expect Japanese kana, and this game has no screen that takes a password. Each character on screen stands for exactly one kana, in the same position, so you can turn it back by hand with this table. Capitals are tall and small letters are short. There is no `I`, `O`, `l`, `o`, `0` or `1`.

| Screen | A | B | C | D | E | F | G | H | J | K | L | M |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Kana | あ | い | う | え | お | か | き | く | け | こ | さ | し |

| Screen | N | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Kana | す | そ | た | ち | つ | て | と | な | に | ぬ | ね | の |

| Screen | a | b | c | d | e | f | g | h | i | j | k | m |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Kana | は | ひ | ふ | へ | ほ | ま | み | む | め | も | や | ゆ |

| Screen | n | p | q | r | s | t | u | v | w | x | y | z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Kana | よ | ら | り | る | れ | ろ | わ | を | ん | が | ぎ | ぐ |

| Screen | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|
| Kana | げ | ご | ざ | じ | ず | ぜ | ぞ | だ |

| Screen | \# | % | & | \+ | \= | ? | @ | \* |
|---|---|---|---|---|---|---|---|---|
| Kana | ぢ | づ | で | ど | ば | ぶ | べ | ぼ |

For example, `A5A AAn AK` on screen is `あじあ ああよ あこ` in the original.

**Secrets**

* The Konami input (up, up, down, down, left, right, left, right, B, A) on the title screen is detected by the game, but nothing visible happens.
* The ROM holds a developer step-select menu for Success mode and two other test screens that nothing in the game opens. Their Japanese text is translated too.
* No sound test or unlock code was found.

**What was not tested** (v1.3)

* Most of the game was not reached in automatic play: shop buying, the late story, endings, Versus and link play. That play showed 49 of 1164 translated scripts.
* Lists and popups (items, abilities, shop, player names) were not opened entry by entry.
* Of 468 groups of screens flagged for possible leftover picture pieces, 48 were looked at (no fault) and 420 were not looked at.
* Text that moves on by itself: 99 scripts were watched on screen, the rest of the dialogue was checked only by a simulator. Match banners were not watched.
* One small stat label (the "kita" tile) has never been seen on screen.
* The last wrong-answer line of the cup quiz was seen on screen on an earlier build, not on this one.
* A save from an earlier version was not tried on this exact build. It worked on the one before.

**Known issues**

* Not tested on real hardware (Game Boy or Game Boy Color). It was checked in emulators.
* Not played through by hand.
* Two-player Versus over the link cable was tested with two linked emulators on an earlier version. In color it behaves like the original. In original Game Boy mode the emulated link showed a link error at some start-up timings, in both the original and the patched game. It was not reached in the testing of this version.
* On Data > Team: Fielders with an empty team, pressing right and then up freezes the game. The Japanese original does this too.

**Technical notes (for the curious)**

* Text is drawn by a new variable-width renderer, and the ROM is expanded from 2 MB to 4 MB.
* The lettering in graphics (banners, signs, menus and logo) is redrawn tile by tile within the original tile budgets.
* The Super Game Boy border is artwork with no Japanese text, so it is unchanged.

**Changelog**

* **v1.3**: translates text that v1.1 showed in Japanese: the last wrong-answer line of the cup quiz date question, one very rare random event line, "All right, it's game time!" and "A scheduled message event occurred". v1.2 was not released. A save made in v1.1 was continued on an earlier v1.3 build; it was not tried on the final one.
* **v1.1**: the line under THE END ("File erased...") is now in English. The health bar is called HP, so "Stamina" now always means the pitching ability. The Ability Up screen says POW for power, like the other screens. A few lines are reworded. Saves from v1.0 carry over.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* [Japanese Wikipedia](https://ja.wikipedia.org/wiki/%E3%83%91%E3%83%AF%E3%83%97%E3%83%AD%E3%82%AF%E3%83%B3%E3%83%9D%E3%82%B1%E3%83%83%E3%83%88) for what the passwords are used for.
