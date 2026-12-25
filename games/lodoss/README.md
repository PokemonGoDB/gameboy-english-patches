# Lodoss-tou Senki: Eiyuu Kishiden GB (Game Boy Color) - AI English translation patch v1.0.1

**Lodoss-tou Senki: Eiyuu Kishiden GB** (ロードス島戦記 英雄騎士伝GB, "Record of Lodoss War: Chronicles of the Heroic Knight GB") is Tomy's 1998 Game Boy Color strategy adventure, released only in Japan. You lead Spark, a young knight of Flaim, and his party across Lodoss over five stages: chase the dark elves who stole Flaim's Soul Crystal, sail to Kanon to help its Liberation Army, and finally storm Marmo, the Accursed Island. Parn, Deedlit, Slayn, Leylia and the rest of the original heroes join along the way. Each stage is a map you cross a set number of turns at a time; story scenes and illustrated battle-card fights play out in text.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen and menu](images/title.png)

![Opening narration](images/10-03-00.png) ![A battle-card scene](images/12-00-4F.png) ![Stage map](images/10-0F-06.png) ![A story scene](images/10-0B-41.png)

**What's translated**

* All 660 of the game's text strings: the opening, every story scene, battle-card scenes and boss battles, map events, enemy and spirit names, stage and chapter titles, character profiles, the sound test, the ending and the staff credits.
* Graphics: the title logo (Record of Lodoss War, Heroic Knight GB), the copyright lines, PUSH START, the title menu, the option screens, the sound-test banner and the map status window.
* Left as in the original: text that was already English (PRODUCED BY, END, the hidden developer debug menu's own headings).

Names follow the official English Record of Lodoss War releases (Spark, Neese, Garrack, Leaf, Greevus, Aldonova, Ryna, Parn, Deedlit, Slayn, Leylia, Pirotess, Ashram, Wagnard, Karla, Narse, Kashue, Etoh, Flaim, Valis, Kanon, Marmo, Marfa, Kardis). Names with no licensed spelling were chosen for this patch and approved by hand: Marle, Randy, Hilt, Blade, Rood, Blanche, Port Salvad, Marnie, Dark Town, Castle Conqueror, South Fort, the Holy Palace of Roid, the Kanon Liberation Army, the Dawn Mercenaries, the Soul Crystal, Ilk, Dragontooth Warrior, Sand Crawler and Mud Man.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM (all kana, no kanji) and did the hacking: a new variable-width English font and renderer, extra ROM banks for the longer English text, and redrawn graphics.
* A second, independent Claude reviewer read every line against the Japanese, and its fixes were applied.
* For v1.0, every dialogue string was shown through the game's own text renderer in an emulator, 1,582 pages in all, and each page matched the expected English pixel for pixel. Emulator play covered all five stages, and the ending, credits and character profiles were checked against the original. No overflow, no leftover Japanese, no hangs were seen in that pass.
* For v1.0.1, 658 of the 660 strings were opened again on the final build in both languages (the other two are multi-line debug-menu strings).
* The judgement calls were put on a decision page with screenshots, the Japanese and options, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Lodoss-tou Senki - Eiyuu Kishiden GB (Japan), CRC32 `66E166BB`, SHA-1 `3431247ffae511b6c2a836759e5ed0545d11ba05`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `48429A22`.
3. Keep the `.gbc` extension.

**Download:** `lodoss-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/lodoss-v1.0.1).

**Testing limits**

Not tested on real hardware. Not played through by hand.

No stage clear or ending was reached by play in testing; those screens were checked by forced display. A few lines in the hidden developer debug menu were not shown properly in testing.

**Technical notes (for the curious)**

* The original prints one 8x8 tile per kana. The patch adds a variable-width English font and renderer in bank 0, hooked into the game's character printer, so English fits the original boxes.
* Story and battle text moved from banks 16-19 into new banks 32-39 (the ROM stays 1 MB); a small hook on the game's bank-switch call sends each message to its new bank.
* Compressed graphics (title logo, menus, option screens, status window) were decompressed, redrawn and recompressed with the game's own LZ format; blocks that grew were moved to free space.

**Changelog**

* **v1.0.1**: step and turn messages read correctly for any number; encounter messages no longer need an article before the name; the card-layout prompt now says "confirm"; debug menu text fixed; CONTINUE?, name and scene plates and password lines are centred; a gap between the STAGE heading and the stage title; an indented clear line; two wording fixes.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the English Record of Lodoss War: Chronicles of the Heroic Knight releases and Wikipedia's character list.
