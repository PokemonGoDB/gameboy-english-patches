# Monster Race Okawari (Game Boy) - AI English translation patch v1.0.2

**Monster Race Okawari** (もんすたあ★レース おかわり) is Koei's 1998 sequel to Monster Race, a monster-raising racing game for the Game Boy, with Super Game Boy support, released only in Japan. You collect monsters, level them up, mix them into new kinds and race them in cups. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**New in v1.0.2**

* Messages keep the letters behind them intact when you confirm a name or use an item.
* Changing case and paging through Stats and Species clear the old letters before drawing the new ones.
  This also protects the Start menu when you return from the item list.
* Using one of several copies of an item no longer scrambles the bag while it reappears.
* The name cursor skips empty rows. The open box after Z enters a space. Press Select to change case,
  B to delete a letter and Start to jump to ED. B now deletes letters correctly on monsters you receive
  during the story. If a default name is longer than six letters, the first letter you type
  replaces it. Press B on an empty field to restore the original name.

Saves from the v1.0 and v1.0.1 English patches still work.

**New in v1.0.1**

* Using a herb or drink now names the stat that went up. In v1.0 the name was missing from the message.
* The species page in the photo book is laid out less tightly.
* Paging through the Album with Next or Back no longer turns the end of many monster descriptions into one
  repeated character.
* Photo printouts now show the monster's name and the album title. In v1.0 both were left blank.
* Three messages that drew as garbled characters are fixed.
* The garbled Start menu, the town name on the map label and the habitat box that read over its edge are fixed.
* The hidden sound test is now listed under Secrets.

**What's translated**

* **All the story and town dialogue,** race and shop messages, menus, monster pages and credits.
* **Name entry** in English letters, upper and lower case, with a new variable-width font.
* **All monster, skill, item, town and cup names.**
* **Signs** in the towns, the ending card, the **title logo** and the **Super Game Boy border logo**, redrawn in English after the originals.

**Names**

The monsters have no official English names. Names shared with the first game are the same as in our [Monster Race translation](../monster-race/README.md); new ones follow the same approach.

**Secrets**

* **Hidden sound test.** In Morrison Town there is a house with a large rug in its upstairs room. Stand on the
  rug, on the middle square of its top row, hold **B** and press **Select**. Left and right pick a tune or sound effect and **A** plays it. (v1.0's notes wrongly said there
  was none.)
* No debug menu or cheat code was found.
* Characters in the game hint that the weak-looking monster of the Imomoo family hides a secret.
* The monster data has five entries with no description that look unused: Persia, Hamster, Candy, Musette II and
  Centipede. Four show a placeholder picture. Forcing Hamster's page open hangs the game, in Japanese too.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM. Codex fixed menu rendering and name entry in v1.0.2. The patch adds a variable-width text renderer and moves the text into new space.
* The title logo and the border logo were redrawn with OpenAI's Codex, asked to stay close to the Japanese logo.
* Independent Claude reviewers checked the translation and the screens against the Japanese, and their findings were fixed.
* The judgement calls (names and the logos) were shown with screenshots and decided by hand.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Opening

   ![Opening](images/02-opening.png)

3. Name entry

   ![Name entry](images/03-name-entry.png)

4. Shop

   ![Shop](images/04-shop.png)

5. Link Center

   ![Link Center](images/05-link-center.png)

6. Monster Lodge

   ![Monster Lodge](images/06-lodge.png)

7. Monster page

   ![Monster page](images/07-monster-page.png)

8. Super Game Boy border

   ![Super Game Boy border](images/08-super-game-boy.png)

9. Hidden sound test

   ![Sound test](images/09-sound-test.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Monster Race Okawari (Japan) (SGB Enhanced), CRC32 `BD3039E5`, SHA-1 `a566012977dbcede8066c06e445b6a346d158e53`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `4FE62D81` (SHA-1 `c386c192d6f47b54604641b7e01f7d353a1a58e6`).
3. Start a new game (a save from the Japanese ROM does not work, see Known issues). Keep the `.gb` extension. The patched ROM is 1 MB with an MBC5 cartridge type (the original is 512 KB, MBC1).

**Download:** `monster-race-okawari-en-v1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/monster-race-okawari-v1.0.2).

**Known issues**

* **Start a new game.** A save made with the Japanese ROM does not work with the patch: its names show as wrong text and the game can crash. Use a new save file.
* Not tested on real hardware.
* Not played through by hand.
* Scripted play from a new game covered the first 90 minutes in both languages, through the Morrison Cup
  and into Su Town. Separate emulator tests opened later scenes, races, menus, dialogue and the ending
  directly. Trading, racing and mixing ran on two linked emulators. Photo printing used an emulated
  Game Boy Printer.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
