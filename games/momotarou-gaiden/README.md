# Momotarou Densetsu Gaiden (Game Boy) - AI English translation patch v1.0

**Momotarou Densetsu Gaiden** (桃太郎伝説外伝) is Hudson's 1991 Game Boy side story to its Momotaro RPGs, released only in Japan. It holds three tales: the Poverty God who turns thief for justice, Yashahime's war on the Mandala Hell, and Urashima's quest to teach the Tanuki King a lesson.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Title menu, original and English](images/01-menu.png)

![The opening story, original and English](images/02-story.png)

![Field menu and status, original and English](images/03-status.png)

![Shop signs in town, original and English](images/04-signs.png)

![The monster gallery, original and English](images/05-gallery.png)

**What's translated**

* All three tales: the story, town talk, battles, shops, menus, item, art and monster names, the credits and the monster gallery.
* A new English title logo, redrawn from the Japanese one.
* Writing in pictures: the town signs (the arms shop now shows a sword) and Great King Zeni's shout.
* The word-chain puzzle is rebuilt with English words.
* Text uses a new proportional font.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logo was redrawn with OpenAI's Codex.
* The screens were captured in an emulator and an independent AI reviewer checked the script and screens. Its fixes were applied.
* The judgement calls (the logo, signs, names and short forms) were put on a decision page with screenshots, and I decided each one.
* Names and terms follow our Momotarou Densetsu 1-2 translation. Many odd monster names are names of Buddhist hells, matched by their readings.

**How to patch**

1. Get your own copy of the original Japanese ROM: Momotarou Densetsu Gaiden (Japan), CRC32 `BA5611EF`, SHA-1 `1a819534e7e29a17d5644ef190998cea781a69a6`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `643CD231`.
3. Keep the `.gb` extension. The patched ROM is 512 KB, twice the size of the original.

**Download:** `momotarou-gaiden-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/momotarou-gaiden-v1.0). Apply it to the original Japanese ROM, not to an already patched one.

**Secrets**

* Clear all three tales to add **Afterword** to the title menu: the staff credits, a music and sound test, and a gallery of every monster.
* Hold Start and press Select to reset.
* No debug menu, button cheat or unused text was found.

**Known issues**

* The patch has not been tried on a real Game Boy. It was checked in an emulator.
* The tales have not been played through to their endings. Story text was checked by drawing it one message at a time.
* The cartridge type changed from MBC2 to MBC1, so a save file made with the Japanese ROM may not load.
* Status words are shortened to Psn, Inj and Nmb to fit their box.

**Technical notes (for the curious)**

* Text is drawn by a new variable-width renderer, and the ROM is expanded from 256 KB to 512 KB.
* The logo and signs are redrawn tile by tile.

**Changelog**

* **v1.0**: first release.

**Sources consulted**

* Japanese text: the ROM itself.
* Our Momotarou Densetsu 1-2 translation and [mtlgames/momotarou-densetsu-en](https://github.com/mtlgames/momotarou-densetsu-en) for names.
* Japanese Wikipedia's lists of Buddhist hells and hungry ghosts for monster names.
