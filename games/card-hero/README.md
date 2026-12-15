# Trade & Battle Card Hero (Game Boy Color) - AI English translation patch v1.0

**Trade & Battle Card Hero** (トレード&バトル カードヒーロー) is a card battle RPG released only in Japan, by Nintendo and Intelligent Systems in 2000. A TV anime called *Card Hero* has just started, and its hero, Masaru Kado, wins every card battle. Nintendo's own parody company, NANTENDO, has released a card game of the same name, and every kid in town is playing it. You are a shy boy who wants to battle as coolly as Masaru. You collect cards, build decks, join Mr. Kurama's club, take on bullies and rivals, and work your way up the Battle Center classes (Junior, Senior and Pro) toward the legendary Wonder Master. The game is told as TV-anime episodes, with the hero's diary pages between scenes.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Grandpa comes home](images/01-grandpa.png) ![Battle](images/02-battle.png)
![Card page](images/03-card-page.png) ![Card collection](images/04-collection.png)
![Card shop](images/05-shop.png) ![Ending](images/06-ending.png)

**What's translated**

* The whole script: about 5,400 text boxes (every story scene and episode, the hero's diary pages, Grandpa's, Kurama's and the shopkeeper's lines, all battle speech, the lessons and rule pages, the Battle Center, the tournaments and both endings).
* Card names and card text for the whole set (69 monsters, the magic and Super cards, attack and status names), the pause menus, deck editor, binder, collection, ranking, shop, clock and save menus, and the name entry.
* Graphics:
  * the title logo (TRADE & BATTLE / CARD HERO) and the TV end card;
  * the episode title cards (EP. 1 and on, FINAL);
  * the HUD labels (MONEY, MEDALS), the Info page and the Collection page;
  * the card shop counter and "today's pick";
  * the battle labels (Draw Chance, Deck, front/back row, Thinking);
  * the medal tally after a battle (Normal Finish, Super Finish, Class Bonus);
  * the deck editor buttons, binder dividers and class rankings;
  * the debug screens (see Secrets).

**Names and presentation**

* No official English release or fan translation exists, so names are this patch's own: Japanese names in Hepburn without macrons (Shiro, Yuichi, Kurama), English for names that are English words or puns. The anime hero is **Masaru Kado**, the card shop **Maruhigeya**, and the game's Nintendo and Pokémon jokes stay jokes (NANTENDO, "Rocket Monsters"). The pun names became English puns (Rock Paperson, Hit and Miss).
* Bobokov's broken katakana speech, Tameo's "see", Jun's Kansai-flavoured talk, Totoride's "jo" and Grandpa's "y'see" are kept as speech styles, not flattened.
* Names must fit the game's fixed-width name fields, so some card names are short forms (Bombsuke, BounceShield, MegaBazooka).

**Notes**

* **Start a new save.** Saves from the Japanese game still show the hero's name and deck names as garbled characters in the patched game, so don't carry a Japanese save over.
* **Name entry** takes Latin letters (capitals, small letters, digits and a few marks), with a **5-letter limit** as in the original. The default name is **Ender**. Typing a first letter replaces the whole default name.
* The game uses the cartridge's real-time clock for birthday gifts, the daily allowance, the daily shop stock and the weekday tournaments (White Battle Day on Wednesday and Black Battle Day on Friday). Set the clock when asked.

**Secrets**

* **Developer debug menu** (verified in an emulator). At the title screen, a cheat (Game Genie or an emulator cheat) that writes `17` to RAM address `FFD4` opens a 12-row debug menu: debug battle setup (the CPU can play both sides), lessons, rate setting, clock, backup clear, MAP (loads a ready-made mid-game save), sound test, debug HP, the Pro ranking board, Center medals, the Henka Machine tester and the Center debug battle (with a five-page CPU personality editor). No button code reaches it. It is translated, apart from a few cosmetic glitches (below).
* **Hidden difficulty** (read from the code, not tested). The CPU plays noticeably harder once you hold the Wonder Master and have 15 wins in the Pro class.
* **Suspended battle** (read from the code, not reproduced). Holding B and Select on the title menu while a suspended battle is saved goes to a restore scene.
* **Unused content.** About 28 test and placeholder decks (including work decks J1/J2/S1/S2/P1/P2, a deck built around each magic card, and Easy/Normal/Hard PC decks), a developer error message ("call extension 5141"), and a few lines with no reference found (a staff message from Kurama, a Master X completion message, a joke "I have bugged out" error). All are translated. One test deck is named "Clark's Deck".
* No player-facing cheat codes were found, and the ROM has no staff roll. Details are in the project's SECRETS.md.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: a variable-width English font for the dialogue, new menu and name renderers, and the English text moved into free ROM space.
* Each line was translated, then revised by a second, independent Claude pass, and harmonised so names and repeated lines match.
* An independent Claude reviewer read the script against the Japanese (a seeded sample of 160 lines across every kind of text, plus all the screens), and its fixes were applied.
* Automatic checks cover every line's width in pixels against its window, control codes, the agreed terms and every inserted text box (5,375, no faults).
* Play routes in an emulator, run the same way on the original and the patched game, covered the title, name entry, Grandpa, shop and pack opening, the map and every location, Kurama's club, the Battle Center, deck editor, binder, collection, tournaments, lessons, story battles, link menus, the debug screens and the ending. 294 screens were compared side by side, with Japanese text detection (OCR) and a Japanese text-shape scan finding no leftover Japanese. A random-input crash scan ran over 48 saved states.
* The judgement calls were put on decision pages with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Trade & Battle Card Hero (Japan), CRC32 `B18CBA2A`, SHA-1 `9787a4583899720ff80a9e478ca096ba5df38fb3`. The alternate CRC `D98A877D` listed in some databases is **not supported**.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 2 MB, with CRC32 `E644F165` and SHA-1 `5e1bc34ac626bb606f78498e71aef009043547a1`.
3. Keep the `.gbc` extension.

**Download:** `card-hero-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/card-hero-v1.0).

**Known issues**

* Some screens draw their text with the game's fixed 8x8 font, so the letters are evenly spaced ("S o r r y"): the shop counter, the binder sell prompt, the deck chooser, the rules screen, and the name fields ("K e n", "Deck 1"). They are readable and the meaning is right.
* The tournament bracket shows short names (YUI, SUGI) because its columns hold five characters.
* "BounceShield" (the Wonder Master's skill) is drawn without a space because of the name-field width.
* In the shop recommendation there is a one-cell gap before the closing quote, as in the Japanese screen.
* A few debug-menu screens are rough: the Junior/Senior/Pro labels on the debug medals screen, stray glyphs on the debug battle setup, and "HENKA MACHINE DBG" touching the screen edge. They can't be reached in normal play.
* A small katakana logo on the back of the cards is too small to read and is left as it was.
* Link-cable trading and battling were not tested with two consoles.

**Technical notes (for the curious)**

* The game's own text engine uses a fixed 8x8 font. The patch adds a variable-width renderer (SM83 assembly) for the dialogue, speech and name fields, and hooks the tile-string writer for menus. English text goes into empty banks and bank padding through small far-jump stubs, because the 2 MB MBC3 ROM is at the largest size the cartridge type allows.
* Pictures with text (title, chapter cards, shop, battle labels, collection) are redrawn tile data, re-compressed with the game's own LZ format and moved where they grew.
* The name entry is a new one-page English grid on the game's own screen, and the first letter typed clears the rest of the default name.

**Changelog**

* **v1.0**: first release.

**Sources consulted**

* Japanese text and the English names the game already contains: the Game Boy Color ROM itself.
* Original game: Nintendo / Intelligent Systems (2000). No ROM is distributed here.
