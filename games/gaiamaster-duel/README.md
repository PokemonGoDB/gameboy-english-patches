# Gaiamaster Duel: Card Attackers (Game Boy Color) - AI English translation patch v1.2

**Gaiamaster Duel: Card Attackers** (ガイアマスターデュエル カードアタッカーズ) is Capcom's card and board game for the Game Boy Color, released only in Japan. Up to four players roll dice around a board, buy land, build a deck and fight over property with weapon cards. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All dialogue:** story mode, character lines, rules, shop and event messages, endings and staff credits.
* **All card, skill, character and place names,** the card catalog, deck editor and its button bar, skill editor, character profiles and options.
* **Graphics:** menu headings, stage, rule and card pack banners, name plates, stat labels and the line under the title logo, drawn in English. The logo itself keeps its Japanese lettering, since it already says GAIAMASTER DUEL in English.
* A new **variable-width font**, and a letters-and-numbers keyboard for deck names.
* **Link play** screens: versus battles and card trading.

**Names**

There is no earlier English release to follow, so the names are translated fresh: Jiggar, Meg-Meg, Tiara, Galahad, Sinbad, Yasutsuna, Hayate, Goliath, Agatha, Sun Goku, Dante and Belial.

**Secrets**

* No debug menu, cheat code or sound test was found.
* The ROM holds an unused password entry screen that nothing in the game opens. Its buttons and error message are translated; its grid of letters, kana and digits is left as it was, so a Japanese password could still be typed.
* It also holds two unused placeholder messages.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM. The patch adds a variable-width text renderer and moves the text into unused space.
* An independent Claude reviewer checked the translation and the screens against the Japanese, and its findings were fixed.
* Link play was run on two linked emulated consoles: all five battle modes and card trading.
* The judgement calls (names, the title lettering, the keyboard) were shown with screenshots and decided by hand.

**Changelog**

* **v1.2**: the letters l, n, v and x can now be typed on the deck name keyboard (two of its three tabs skipped them and stopped on blank spaces instead). Card descriptions, Meg-Meg's profile and the Versus Rules window no longer write over their frames. Dante, Sun Goku and Belial, who have no favorite weapon, now show "None" instead of a blank. Dante's and Sun Goku's name plates on the profile screen were swapped and are now right. Some ending scenes no longer show extra blank pages, two farewell messages have better line breaks, the title of mission 41 no longer has a wide gap, and a few small wordings were polished. Existing save data still works.
* **v1.1**: the deck editor's button bar and card pop-up, the page label on the deck view screen and the two card pack banners, which were still in Japanese, are now in English. The turn menu item that opens Save and Retire now says "Save" and no longer breaks out of its window. "Son Goku" in one list is now "Sun Goku", and battle shouts that were left in romanized Japanese are now in English. Existing save data still works.
* **v1.0.1**: fixes leftover letters from the previous message showing in some text pages (Jiggar’s and Tiara’s story introductions).
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Character select

   ![Character select](images/02-character-select.png)

3. Character profile

   ![Character profile](images/03-profile.png)

4. Stage select

   ![Stage select](images/04-stage-select.png)

5. Versus rules

   ![Versus rules](images/05-rules.png)

6. The board

   ![The board](images/06-board.png)

7. Asset data

   ![Asset data](images/07-asset-data.png)

8. Card catalog

   ![Card catalog](images/08-card-catalog.png)

9. Card trade over the link cable

   ![Card trade](images/09-card-trade.png)

10. Deck editor

   ![Deck editor](images/10-deck-editor.png)

11. Card packs

   ![Card packs](images/11-card-packs.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Gaiamaster Duel - Card Attackers (Japan), CRC32 `78206460`, SHA-1 `26601cd806c588b232ea1275b2bcb434ccd81e6d`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `A77404B4` (SHA-1 `97b4f1b54d2fc734b5afb4d1e1a8892af7e12333`).
3. Keep the `.gbc` extension. The patched ROM is the same size as the original (2 MB).

**Download:** `gaiamaster-duel-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/gaiamaster-duel-v1.2). Apply it to the original Japanese ROM, not to a ROM already patched with an earlier version.

**Known issues**

* Not played through by hand. The menus, cards, missions and battles were checked by script in an emulator.
* Not tested on real hardware. Link play was tested in an emulator only, and the two tag team modes only as far as picking teams.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
