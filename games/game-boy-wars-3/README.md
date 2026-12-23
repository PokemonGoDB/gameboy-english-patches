# Game Boy Wars 3 (Game Boy Color) - AI English translation patch v1.0.2

**Game Boy Wars 3** (ゲームボーイウォーズ3) is Hudson's 2001 turn-based war strategy game for the Game Boy Color, released only in Japan. You command an army on hex maps: capture cities and factories, build units and take the enemy capital, through beginner lessons, a campaign, dozens of standard maps and a map editor.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/01-title.png)

![Main menu, original and English](images/02-menu.png)

![Mission briefing, original and English](images/03-briefing.png)

![Standard map list, original and English](images/04-maps.png)

![Map menu, original and English](images/05-map-menu.png)

![Unit information, original and English](images/06-unit.png)

![Save data, original and English](images/07-save-data.png)

**What's translated**

* Briefings, lessons, battle results and endings.
* Menus, command buttons, pop-up banners, officer ranks and the save screens.
* Every unit, weapon, terrain and map name, and the unit descriptions.
* The in-game manual and help, the map editor, and the infrared and Mobile Adapter screens.
* The title logo.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text from the Japanese ROM and rebuilt the text tables, with a new lowercase alphabet and narrower capitals. Picture text (buttons, banners and ranks) was redrawn.
* An independent reviewer checked the English against the Japanese and the screens against the originals. Its fixes were applied.
* Briefings, lessons, endings, unit descriptions and error messages were shown on screen in the emulator and checked.
* The title logo was redrawn by a second AI (Codex), asked to stay as close to the Japanese logo as possible.
* The judgement calls (the logo, names, ranks and short forms) were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Game Boy Wars 3 (Japan), CRC32 `30C26262`, SHA-1 `61e08f96261b5f85c65c70db5464b4298f9f2cf8`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `7BED87C3`. Apply it to the original Japanese ROM, not to a ROM already patched with an earlier version; saves from v1.0 and v1.0.1 carry over.
3. Keep the `.gbc` extension. The patched ROM is the same size as the original (1 MB).

Start a new game if you can. A name typed in Japanese in an old save shows as the wrong letters.

**Download:** `game-boy-wars-3-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/game-boy-wars-3-v1.0.2).

**Secrets**

* **Erase all save data:** hold Up + Left + A + Select while turning the game on, until the title screen appears. It asks twice before erasing.
* **Unused screens:** the game holds a test menu, an "anime demo" placeholder and a Mobile Adapter test screen. No way to reach them in normal play was found.
* No sound test or cheat codes were found.

**Known issues**

* The game has not been played through from start to finish. Many later screens were checked in the emulator by jumping to them.
* Two-player infrared play has not been tested between two consoles.
* Mercenary units, map downloads and mail need the Mobile Adapter GB, whose service has closed. Their text is translated, but most of those screens were only checked by forcing them.
* The patch has not been tried on real hardware.

**Technical notes (for the curious)**

* The English text is moved into unused space, so the ROM does not grow.
* English map names run to 12 letters, so a few screens drop a label or the map number to fit them.
* A few menu words are shortened, such as AIRPAD for the airfield button and Matl for materials.

**Changelog**

* **v1.0.2**: the last card of the worst campaign ending, still in Japanese in earlier versions, now reads "The End". The map editor's message about filling with a unit or building no longer suggests that things already on the map block the fill.
* **v1.0.1**: the unit list's "not placed yet" mark, a small Japanese character in v1.0, is now a U. Two words in the unit sort box were shortened to Unplaced and Unmoved, because the first ran into the frame.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Unit and terrain names: a list shared with our translations of other Game Boy Wars games.
