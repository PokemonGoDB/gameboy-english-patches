# Columns GB: Tezuka Osamu Characters (Game Boy Color) - AI English translation patch v1.0

**Columns GB: Tezuka Osamu Characters** (コラムスGB 手塚治虫キャラクターズ) is Media Factory's 1999 Game Boy version of Sega's Columns, with Astro Boy, Black Jack, Sapphire and other Osamu Tezuka characters. It was released only in Japan. It also runs on an original Game Boy and has a Super Game Boy border. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All 56 puzzle hints.**
* **The 12 character cards** shown in the ending.
* **The title screen and the Super Game Boy border,** with the subtitle redrawn in English.
* **Menus:** pause, try again, rematch, the data erase dialog and a hidden "erase all records" screen.
* **Name entry:** an alphabet keyboard, with names up to eight letters, and English default names.

The credits and most menu lettering were already in English.

**Names**

The characters use their official English names: Astro (*Astro Boy*), Black Jack, Pinoko, Sapphire (*Princess Knight*), Leo (*Jungle Emperor Leo*, known to American viewers as Kimba), Melmo (*Marvelous Melmo*), Hosuke Sharaku (*The Three-Eyed One*), Don Dracula, Unico, Professor Ochanomizu and Phoenix. Hyoutan-Tsugi is written as it sounds.

**Changes from the original**

* Name entry offers only the alphabet, so kana names can't be typed. B now deletes the last letter.
* The names and scores in the rankings sit a little further left, to make room for eight-letter names.
* A save made with the Japanese cartridge keeps its kana names. They show as before until you type a new one.

**Secrets**

* On the 1 player / VS screen, hold SELECT and press START for a screen that erases every record.
* During a game, hold SELECT and press START to jump back to that screen.
* One unused Japanese "getting ready to link" message is in the ROM. The game never shows it.
* I found no debug menu or sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the game.
* Codex drew the English subtitle art.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger, and the findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Super Game Boy border

   ![Super Game Boy border](images/02-border.png)

3. Name entry

   ![Name entry](images/03-name.png)

4. Puzzle hint

   ![Puzzle hint](images/04-hint.png)

5. Pause

   ![Pause](images/05-pause.png)

6. Ending cards

   ![Astro's card](images/06-ending.png)

   ![Leo's card](images/07-ending-leo.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Columns GB - Tezuka Osamu Characters (Japan), CRC32 `FBE5DE37`, SHA-1 `a8d9a6631f1d203d99be38fb90135c10e5f0c880`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `5645197B` (SHA-1 `a233d7c095d0862f73287d75089d28c8103a4310`).

**Download:** `columns-gb-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/columns-gb-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Some screens were reached by forcing them in the emulator.
* It hasn't been tried on real hardware. Two-player mode was tested in an emulator only.
* A score of a million or more runs right up against the name in the score ranking.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
