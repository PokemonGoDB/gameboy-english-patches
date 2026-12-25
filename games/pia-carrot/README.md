# Welcome to Pia Carrot!! 2.2 (Game Boy Color) - AI English translation patch v1.0.1

**Welcome to Pia Carrot!! 2.2** (Piaキャロットへようこそ!! 2.2, *Pia Carrot e Youkoso!! 2.2*) is Cocktail Soft's 2000 Game Boy Color winter spin-off of *Pia Carrot 2*, released only in Japan. It is an all-ages version for the Game Boy Color. Koji Maeda, a high-school senior who can't decide what to do after graduation, goes back to the Pia Carrot family restaurant for one last part-time stint over the winter break, from December 21 to January 7. You plan his days (study, jogging, rest, phone calls, visits), work shifts in six minigames (Waiter, Cashier, Cooking, Sweeping, Dishwashing and Warehouse), and spend the holidays with the restaurant's staff and its three new mascot girls: the Christmas Eve event, a cosplay contest, New Year's Eve and the first shrine visit of the year.

> **Please read:** this translation was made **with AI** (Google's Gemini and Anthropic's Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Name entry](images/01-name-entry.png) ![Dialogue](images/02-dialogue.png)
![Status](images/03-status.png) ![Staff schedule](images/04-schedule.png)
![Waiter minigame](images/05-waiter.png) ![Records](images/06-records.png)
![Title menu](images/07-title-menu.png)

**What's translated**

* The whole script: 16,010 strings. That covers the story and every conversation, the phone calls, choices, the 522 New Year fortune combinations, the endings and epilogues, the speaker name plates and the backlog.
* Menus and system text: name entry with an English A-Z / a-z grid, the hub and system menus, status, save and load, options, the weekly and shift schedules, the album, Music Mode (song titles) and the staff credits.
* Graphics: a new hand-drawn English title logo, the title menu ovals, the six minigames' instructions, HUDs, results and records screens, the uniform select, and the other screens with Japanese lettering.

Names follow the *Pia Carrot* series' usual romanisation (Koji Maeda, Azusa Hino, Ryoko Futaba, Tsukasa Enomoto, Yusuke Kinoshita and so on), given name first. Honorifics are dropped where English doesn't need them.

**How it was made: AI translation, independent checks, human decisions**

* Gemini did the first hacking and translation from the Japanese in the ROM: a variable-width English font, room for the longer English text, and the redrawn graphics.
* Claude then reviewed every line against the Japanese and fixed what it found, re-flowed the dialogue so text boxes don't break in the middle of a phrase, and had a second, independent Claude reviewer check the reworded lines. Its fixes were applied.
* The English title logo was redrawn by hand with OpenAI's Codex after I turned down the first version.
* Automatic checks: every line's width in pixels; all 16,010 strings drawn by the game's own text routines in an emulator and compared pixel for pixel with the expected English; 317 screens (every menu, minigame, records screen, ending card and credits page) checked side by side with the original, with a detector for any leftover Japanese glyphs. None was found.
* The judgement calls were put on a decision page with screenshots, the Japanese and options, and I decided each one by hand.

**Secrets and unused content**

The whole ROM was searched for debug menus, cheat codes, sound tests and cut content. The text in all of them is translated.

* **Developer debug menu.** A debug menu with Affection, Stats, a Characters scene viewer, Reset Save Data and a Go-Go Waitress launcher is still in the game, but the developers disabled its button combination (Up + Select + A) with a single instruction. The standard patch leaves it disabled, like the original. The optional **Debug Edition** below adds a sixth "Debug" oval to the title menu that opens it, and turns the in-game button combination back on. "Reset Save Data" wipes your save with no confirmation, as in the original, and Go-Go Waitress is silent because its voice clip is missing from the retail cartridge too.

  ![Debug menu](images/secret-debug-menu.png)

* **Hidden Omake screen.** After you've cleared an ending, press Left 10, 20 or 30 times on the title menu and then Right. Page 1 erases the save, page 2 plays Azusa's ending in the maid uniform with the staff credits, and page 3 shows an unused promo screen.
* **Unused promo screen.** A "coming this winter!" advert card, only reachable through the Omake screen, plus unused lines of Koji reacting to it.

  ![Promo screen](images/secret-promo.png)

* **Cut scenes.** An 18-line walk home with Azusa and a few end-of-shift monologue lines are in the ROM with nothing that calls them. They are translated.
* **Soft reset:** A + B + Select + Start. There is no sound test beyond Music Mode (open from the start) and no level select.

**How to patch**

1. Get your own copy of the original Japanese ROM: Pia Carrot e Youkoso!! 2.2 (Japan), CRC32 `2267360B`, SHA-1 `e18cd437c52ca37c6c13ba71e0bd50f1b517a8d6`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `92D25973` and SHA-1 `f60dbe0a9de2d34ddda2ed77d6c76a2fac19c002`.
3. Keep the `.gbc` extension. The game only runs on a Game Boy Color.

The optional Debug Edition is the same English game plus the debug menu on the title screen. Apply it to the original Japanese ROM instead of the main patch, not on top of it. Its patched ROM has CRC32 `F18ABDD1` and SHA-1 `da0b9e9ac537029a07a1573837db15e6f2dfe6bb`.

**Download:** `pia-carrot-en-1.0.1.bps` and the optional Debug Edition `pia-carrot-en-debug-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pia-carrot-v1.0.1).

**Known issues**

* Not tested on real hardware. It was tested in emulators only.
* The game was not played to the end. The endings and epilogues were reached by jumping to them, and all of their text was checked through the text sweep.
* On the shift schedule, the job names sit one row lower than in the original (there aren't enough free tiles to move them).
* With the widest possible names (five hearts and five W's) the first and last names touch on the save screen.
* The Japanese "カクテル・ソフト" boot logo is kept as it is, since it's the company's logo.

**Technical notes (for the curious)**

* The patch adds a variable-width font and a renderer hook so English text uses proportional letters in the original 16-pixel-tall text boxes.
* English text that doesn't fit in place moves to unused ROM banks; the game's compressed graphics are rebuilt with the original compressor.
* Names are stored in one byte per letter (up to five), and the save data checksums still match, so saves are compatible between the standard patch and the Debug Edition.

**Changelog**

* **v1.0.1**: the wavy dash (~) in dialogue was drawn as a small ring that looked like a degree sign; it is now a wave. The Yes/No buttons had partly white lettering on some screens, such as the uniform choice; the letters are now solid dark, as in the original.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the *Pia Carrot* series' established romanisations.
