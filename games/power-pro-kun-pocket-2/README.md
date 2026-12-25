# Power Pro Kun Pocket 2 (Game Boy Color) - AI English translation patch v1.4

**Power Pro Kun Pocket 2** (パワプロクンポケット2) is Konami's 2000 handheld entry in the Powerful Pro Yakyuu baseball series, released only in Japan. In its story mode, Success, you are a rookie drafted by the Drill Moles, a pro team that is deep in the red. It also has exhibition matches, and a data room for your finished players, who can be passed to a friend over the link cable. It runs on a Game Boy Color and on the original Game Boy.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Main menu, original and English](images/01-menu.png)

![Data menu, original and English](images/02-data-menu.png)

![Story scene, original and English](images/03-story.png)

![Player contract, original and English](images/04-contract.png)

![Ability Up, original and English](images/05-ability-up.png)

![Pitcher data, original and English](images/06-pitcher.png)

![Team select, original and English](images/07-teams.png)

![At bat, original and English](images/08-batting.png)

![Score screen, original and English](images/09-score.png)

**What's translated**

* A new English title logo and story title card, redrawn from the Japanese ones.
* The Success story: scenes, events, training, ability and status screens, the war chapter and the minigames.
* Versus mode, team select, the in-match panels, banners and result screens.
* The data screens, the passwords, which now show in Latin letters, digits and symbols, and name entry, which now types in English letters.
* Menus, signs and labels drawn as pictures, in color and in black and white.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title artwork was redrawn with OpenAI's Codex.
* The script was checked against the Japanese by an independent AI reviewer, and Japanese and English screens were captured side by side and reviewed. The fixes were applied.
* The judgement calls (the logo, the title card, short labels and running jokes) were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Power Pro Kun Pocket 2 (Japan), CRC32 `C2A4A3EB`, SHA-1 `5c0ba404cf30296dceeb427a54e3644415c9e8db`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `C1DC4977`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB, twice the size of the original.

**Download:** `power-pro-kun-pocket-2-en-1.4.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/power-pro-kun-pocket-2-v1.4).

**Passwords**

Data > Password shows the password of a player you have registered, for use in a later Power Pro game. Those games expect Japanese kana, and no screen in this game takes a password. Each character on screen stands for one kana, in the same position, so you can turn it back by hand with this table (the same as in the first game). Capitals are tall and small letters are short. There is no `I`, `O`, `l`, `o`, `0` or `1`.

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

The Japanese screen writes the first of these values as either あ or び, and another as either む or せ, picking at random. The English screen always shows `A` and `h`, which you can type back as あ and む.

![Password screen, original and English](images/10-password.png)

**Link play**

The link cable is used by Data > Rebirth > Give and Receive, which moves a finished player from one cartridge to another. It was tested between two linked emulators on an earlier version, in color and in black and white. It was not reached in the testing of v1.4.

**Secrets**

* The Konami input (up, up, down, down, left, right, left, right, B, A) on the title screen is detected by the game, but nothing visible happens.
* The ROM holds developer test menus for story events, dorm rooms and minigames that nothing in the game is known to open. Their Japanese text is translated too.
* A leftover "Quit" / "Go on" choice sits unused in the mine minigame's graphics.
* No sound test or unlock password was found.

**What was not tested** (v1.4)

* Most of the game was not reached in automatic play: matches in natural play, war mode to its end, endings, Versus and link play. That play showed 51 of 2082 translated scripts.
* Lists and popups (items, abilities, shop, player names) were not opened entry by entry.
* Of 481 groups of screens flagged for possible leftover picture pieces, 48 were looked at (no fault) and 433 were not looked at.
* Text that moves on by itself: 96 scripts were watched on screen, the rest of the dialogue was checked only by a simulator, which flagged two that may overflow. Match banners were not watched.
* Never seen on screen: "Average Hitter", "Head-First Slide", "Nothing equipped", the item names in thirteen "is gone!" lines, and some branches of the ski invitation.
* A few name-like pieces of text were not traced to where they appear.
* A save from an earlier version was not tried on this exact build. It worked on the one before.

**Known issues**

* Not tested on real hardware (Game Boy or Game Boy Color). It was checked in emulators.
* Not played through by hand.

**Technical notes (for the curious)**

* Text is drawn by a new variable-width renderer, and the ROM is expanded from 2 MB to 4 MB.
* The lettering in graphics (banners, signs, menus and logo) is redrawn tile by tile within the original tile budgets.
* The Super Game Boy border is artwork with no Japanese text, so it is unchanged.

**Changelog**

* **v1.4**: translates text that v1.2 showed in Japanese: the New Year's event, two short event messages, Bonda's ski invitation, the war mode "the ship has not come" conversation and headquarters return lines, the travel screens, a phone call from Kasumi, five "illness is cured" messages, "breaking ball points went down", the "You did not use the item" and "item is gone" messages, an event counter line, a random event line, the abilities "Average Hitter" and "Head-First Slide", and the developer notices and test menus. Also fixes the "Game time!" line, which showed half in Japanese when loaded as a script. v1.3 was not released. A save made in v1.2 was continued on an earlier v1.4 build; it was not tried on the final one.
* **v1.2**: Name entry: `g`, `i`, `8` and `9` can now be chosen (the cursor skipped them), and the "abc" key no longer cuts off half of the characters. Names with `.`, `-`, `'` or `&` no longer show Japanese characters. Saves from v1.0 and v1.1 carry over.
* **v1.1**: Data > Password now shows in English characters. The health bar is called HP, so "Stamina" now always means the pitching ability. The pitch Shoot and the Running stat each have one name everywhere. Saves from v1.0 carry over.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* [Konami Wiki](https://konami.fandom.com/wiki/Power_Pro_Kun_Pocket_2) and [Japanese wiki](https://ja.wikid.org/%E3%83%91%E3%83%AF%E3%83%97%E3%83%AD%E3%82%AF%E3%83%B3%E3%83%9D%E3%82%B1%E3%83%83%E3%83%882) for the release details and known secrets.
