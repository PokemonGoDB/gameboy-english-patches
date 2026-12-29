# Super Chinese Land 1-2-3' (Game Boy) - AI English translation patch v1.0.3

**Super Chinese Land 1-2-3'** (スーパーチャイニーズランド1・2・3') is Culture Brain's 1996 cartridge of three Super Chinese games, released only in Japan. The first game is an action game that came out in English as *Ninja Boy*. Games 2 and 3' are action RPGs, where Jack and Ryu walk a world map and fight in real time, alone or with a second player over a link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Collection menu, original and English](images/01-menu.png)

![Game picker, original and English](images/02-picker.png)

![First game title screen, original and English](images/03-title-game1.png)

![Second game title screen, original and English](images/04-title-game2.png)

![Third game title screen, original and English](images/05-title-game3.png)

![Opening story, original and English](images/06-story.png)

![Shop, original and English](images/07-shop.png)

![Status screen, original and English](images/08-status.png)

![Using a ninjutsu, original and English](images/09-ninjutsu.png)

![Two linked players: Jack's screen and Ryu's screen](images/10-two-players.png)

**What's translated**

* **Games 2 and 3':** all the dialogue, items, techniques, enemies, shops, menus, the password screen (with a Latin keyboard), the story viewer and other hidden screens, the endings and the staff roll.
* **The collection menu, the Super Game Boy borders and all the title logos.**
* The first game was already in English apart from its title logo and border.

**Names**

Jack, Ryu and Chinaland follow the official English releases of the first two games, *Ninja Boy* and *Ninja Boy 2*. Game 2 calls its technique points NP and game 3' calls them KP, as the originals do.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* The English title lettering was drawn with OpenAI's Codex.
* An independent Claude reviewer checked the screens and the English, and its findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Super Chinese Land 1-2-3' (Japan), CRC32 `7D1D8FDC`, SHA-1 `2c2a1c2de0c2a88bc0a73b44f04f2ca434573d68`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `2B18A8FE` (SHA-1 `fba77029f6cc4bde5a9cab4b6c2d48ef0e68d4c0`).
3. Keep the `.gb` extension. The ROM stays 1 MB.

**Download:** `super-chinese-land-123-en-1.0.3.bps` and `super-chinese-land-123-en-compatibility-edition-1.0.3.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/super-chinese-land-123-v1.0.3).

**Which one?** Use the standard patch first. We tested v1.0.3 in mGBA. Earlier testing also covered SameBoy.

This cartridge holds four programs in one (an "MBC1 multicart"), which many emulators don't support, with the Japanese original too. If picking a game starts the wrong one or sends you back to the title screen (Ares does this), apply the **Compatibility Edition** patch to the original ROM instead. It is the same translation in a 2 MB file that an ordinary MBC1 emulator reads correctly. Its patched ROM's CRC32 is `AD3B1F9A`. We tested this update in mGBA. Earlier testing also covered SameBoy and PyBoy.

The Compatibility Edition does not help Gambatte. If your desktop Gambatte has a "Multicart compatibility" setting, turn it on and use the standard patch. The RetroArch Gambatte core has no such setting, so use the SameBoy or mGBA core there.

**Secrets**

*First game*

* At PUSH START, press **Up Up Down Down A**, then Start, for stage select with 9 lives. Entering **Up Up Down Down A B A** instead adds equipment, and **Up Up Down Down A B A B A** gives 80 lives. The full **Up Up Down Down A B A B A A B** plays the ending.
* Select + Start during play returns to the title.

*Games 2 and 3'*: choose Resume, press A through the player settings to reach the password screen, type one of these and choose End. Where two are given, the first is for game 2 and the second for game 3'.

| Password | What it does |
| --- | --- |
| `JBRZRDD` / `KAJB` | Start at level 50 with full items |
| `RDD` / `eFLTG` | Start at level 50 |
| `GHffiR` | Sound test (game 2) |
| `ZUM` / `EZUL` | Story viewer |
| `EIR` | Ending |
| `afR` | Message viewer |
| `ZFN` / `LXe` | Information screens |
| `FBiY` | Item shop |
| `YNS` | Vehicle shop |
| `LPB` | Inn |
| `EOB` | Convenience store |
| `fNS` | Field status menu |
| `fNU` | Shows the password for your current game |
| `fPU` | Loads a password without starting |
| `PPFC` | Command battles |
| `ABUh` | Ryu joins as a second character |

* Some two-letter entries are refused twice, and the third try starts you in a town with preset stats (for example `IR` in game 2 or `Be` in game 3').
* **Debug warp (game 2):** after starting with `JBRZRDD` or `RDD`, hold Select + Start on the map to jump to any map or event.
* The menu program still carries a staff roll, unused by the collection, with names that appear in neither game 2 nor 3'.
* Game 3' has a sound test whose password needs a character the keyboard doesn't have, so it can't be entered, in Japanese either.

**Known issues**

* It hasn't been played start to finish by a person. Many scenes were reached with the hidden passwords and by forcing them in the emulator.
* Two-player mode was checked through the opening, the map, the menus and the first battles, not a whole game.
* The patch has not been tried on real hardware.

* Testing covered selected routes and menus in all three games. Campaign and menu coverage is incomplete.
* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.0.3** — Shop and inn signs now read SHOP and INN in games 2 and 3′. The Red Sword has the same name in the shop and pickup message. Both the standard and Compatibility Edition patches include these changes. Apply only one patch.

* **v1.0.2, Compatibility Edition added**: a second patch for emulators that can't start the games. The standard patch is unchanged.
* **v1.0.2**: in game 2, the station sign in the town of Gunmecha read "GJ" and now reads "Stn". One line in game 3' calls the heroes' techniques Ki Arts, as its menu does. Apply it to the original ROM, not to an earlier patched build. Saves and passwords are unaffected.
* **v1.0.1**: the Culture Brain card before games 2 and 3' showed wrong letters and now reads CULTURE BRAIN. PRESS START! no longer shows wrong letters while the collection menu fades in. Apply it to the original ROM, not to a v1.0 build. Saves and passwords are unaffected.
* **v1.0**: first release.
