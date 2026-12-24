# Monster Race Okawari (Game Boy) - AI English translation patch v1.0

**Monster Race Okawari** (もんすたあ★レース おかわり) is Koei's 1998 sequel to Monster Race, a monster-raising racing game for the Game Boy, with Super Game Boy support, released only in Japan. You collect monsters, level them up, mix them into new kinds and race them in cups. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the story and town dialogue,** race and shop messages, menus, monster pages and credits.
* **Name entry** in English letters, upper and lower case, with a new variable-width font.
* **All monster, skill, item, town and cup names.**
* **Signs** in the towns, the ending card, the **title logo** and the **Super Game Boy border logo**, redrawn in English after the originals.

**Names**

The monsters have no official English names. Names shared with the first game are the same as in our [Monster Race translation](../monster-race/README.md); new ones follow the same approach.

**Secrets**

* No debug menu, cheat code or sound test was found.
* Characters in the game hint that the weak-looking monster of the Imomoo family hides a secret.
* Five guidebook entries (Persia, Hamster, Candy, Musette II and Centipede) have a placeholder picture and no description, and look like unused monsters.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM. The patch adds a variable-width text renderer and moves the text into new space.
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

**How to patch**

1. Get your own copy of the original Japanese ROM: Monster Race Okawari (Japan) (SGB Enhanced), CRC32 `BD3039E5`, SHA-1 `a566012977dbcede8066c06e445b6a346d158e53`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `792033B0` (SHA-1 `467477f6af0e6cfb96360dbaf6a4dc395e4d3aad`).
3. Start a new game (a save from the Japanese ROM does not work, see Known issues). Keep the `.gb` extension. The patched ROM is 1 MB with an MBC5 cartridge type (the original is 512 KB, MBC1).

**Download:** `monster-race-okawari-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/monster-race-okawari-v1.0).

**Known issues**

* **Start a new game.** A save made with the Japanese ROM does not work with the patch: its names show as wrong text and the game can crash. Use a new save file.
* It hasn't been played start to finish by a person. Later towns, the cups, shops and most dialogue were shown on screen by forcing them in the emulator.
* Link cable play (trading and a normal race) was tested on two linked emulators. It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
