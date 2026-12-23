# Zerd no Densetsu 2 (Game Boy) - AI English translation patch v1.0

**Zerd no Densetsu 2** (XERD!!, ザードの伝説2 "XERD!! 偽神の領域", "Realm of the False Gods") is Vic Tokai's follow-up to [Zerd no Densetsu](../zerd-no-densetsu/README.md), released only in Japan. It is set twenty years after the first game, follows a hero who has lost his memory, and turns from a fantasy into science fiction. We found no earlier English translation.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title screen:** the subtitle is redrawn in English ("Realm of the False Gods"). The XERD!! logo is untouched.
* **Story:** the opening scroll and the dialogue, in a new proportional font.
* **Menus and battle:** name entry, field menus, items and equipment, Force moves, shops, inns, taverns, travel and camp screens, save and load, battle commands and messages.

**Good to know**

* **One story is left bleeped, by our choice.** In one scene a man tells a very messed up story, and the person listening acknowledges that it is messed up. Because of its subject matter, we chose not to translate the story itself. You see a few boxes of BLEEP!, then the listener says "………That's messed up."
* Two other spots are reworded, because the original aims adult jokes at a character drawn as a child.
* Names follow the first game where they carry over.
* The title menu's "BIGINNING" typo now reads "BEGINNING".
* Start a new game. Saves from the Japanese version were not tested, and a Japanese name may not display properly.
* The hero's and heroine's names can be up to 5 letters.

**Secrets**

* Sound test: name the hero `Sound`. After you name the heroine, a sound checker opens instead of the story (Right and Left change the number, A plays). Turn the power off to leave.
* Soft reset: A + B + Start + Select.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer checked the English against the Japanese, and a final review ran the built game in an emulator. Their findings were fixed.
* The patch was played along scripted routes in the SameBoy emulator.
* The English subtitle was drawn by OpenAI's Codex from the original.

**Images** (Japanese on the left, English on the right)

1. Opening

   ![Opening](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. Town

   ![Town](images/03-town.png)

4. Shop

   ![Shop](images/04-shop.png)

5. Status

   ![Status](images/05-status.png)

6. Battle

   ![Battle](images/06-battle.png)

7. Travel

   ![Travel](images/07-travel.png)

**How to patch**

Japanese ROM: Zerd no Densetsu 2 - Xerd!! Gishin no Ryouiki (Japan), CRC32 `A197BDB7` (SHA-1 `cfa91da4120c6e1ee0f1f121d944d44532506cfa`), 524288 bytes.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result should be CRC32 `53F5B682` (SHA-1 `9d6b4b6ed83f9aac0e6956467d0f95b9f2082afc`) and 1 MB. Keep the .gb extension. A flash cart needs to support MBC5.

You must provide your own copy of the original Japanese game.

**Download:** `zerd-no-densetsu-2-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/zerd-no-densetsu-2-v1.0).

**Known issues**

* A person hasn't played it from start to finish. The endings, battles with three or four party members and the game over screen were not reached in play, and level-up and new-move messages were only tested with forced setups.
* It has been tested in emulators, not on real hardware.

**Changelog**

* **v1.0**: first release.
