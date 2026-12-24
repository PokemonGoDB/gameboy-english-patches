# Monster Race (Game Boy) - AI English translation patch v1.2

**Monster Race** (もんすたあ★レース) is Koei's 1998 monster-raising racing game for the Game Boy, with Super Game Boy support, released only in Japan. You collect monsters, level them up, mix them into new kinds and race them in cups. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the story and town dialogue,** race and shop messages, menus, monster pages and credits.
* **Name entry** in English letters, upper and lower case, with a new variable-width font.
* **All monster, skill, item, town and cup names.**
* **Signs** in the towns, the ending card, and the **title logo**, redrawn in English after the originals, including the logo in the Super Game Boy border.

**Names**

The monsters have no official English names. Most new names are built from the monster's picture, its description and the wordplay in the Japanese name.

**Secrets**

* No debug menu, cheat code or sound test was found.
* In the game: there is a secret cave at the far end of Trial Island; the Catfish Whisker causes an earthquake that opens the way through the rocky mountain; some monsters can only be had by mixing over the link cable.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM. The patch adds a variable-width text renderer and moves the text into new space.
* The title logo and the border logo were redrawn with OpenAI's Codex, asked to stay close to the Japanese ones.
* Independent Claude reviewers checked the translation and the screens against the Japanese, and their findings were fixed.
* The judgement calls (names and the logo) were shown with screenshots and decided by hand.

**Changelog**

* **v1.2**: the logo in the Super Game Boy border is now in English, and a name in the Special Thanks credits reads "ZERO2 Atsushi Kume" as in the Japanese game (it showed as "67892"). Saves from v1.0 and v1.1 carry over.
* **v1.1**: a monster's stats and species pages could now and then appear with scrambled labels; fixed. The two empty cells on the name screen could change the last letter of a name; they now do nothing. The save command is now called "Save" (it said "Records"). Saves from v1.0 carry over.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Opening

   ![Opening](images/02-intro.png)

3. Name entry

   ![Name entry](images/03-name-entry.png)

4. Town

   ![Town](images/04-town.png)

5. Monster Lodge

   ![Monster Lodge](images/05-lodge.png)

6. Shop

   ![Shop](images/06-shop.png)

7. Cup course

   ![Cup course](images/07-course.png)

8. Mix Shop

   ![Mix Shop](images/08-mix-shop.png)

9. Monster page

   ![Monster page](images/09-monster-page.png)

10. Super Game Boy border

   ![Super Game Boy border](images/10-sgb-border.png)

**How to patch**

**Start a new game.** A save made with the Japanese game does not work with the English patch: names turn into nonsense, and depending on the names a monster's stats can be wiped or the game can crash. Keep a copy of the Japanese save if you want to go back to it.

1. Get your own copy of the original Japanese ROM: Monster Race (Japan) (SGB Enhanced), CRC32 `C191BD66`, SHA-1 `bb305ec61ec272a7a2fada1c03ba6784c5168f86`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `E4EF71E1` (SHA-1 `133fcc383b4d8cbaf18f2df71105e77e743c9843`). Patch the original ROM, not one already patched with an earlier version.
3. Keep the `.gb` extension. The patched ROM is 1 MB with an MBC5 cartridge type (the original is 512 KB, MBC1).

**Download:** `monster-race-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/monster-race-v1.2).

**Known issues**

* It hasn't been played start to finish by a person. Later towns, the cups, shops and most dialogue were shown on screen by forcing them in the emulator.
* Link cable play was tested on two linked emulators: trading, normal and bet races, mixing and the battle record. It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
