# Qui Qui (Game Boy Color) - AI English translation patch v1.0.1

**Qui Qui** (クイクイ) is Magical Company's 1999 Game Boy Color creature-raising game, released only in Japan. You name your own little planet and raise three Qui Qui creatures (Earth, Water and Green). Each month you send them down Training Roads that you build from habitat panels, where they meet the road residents, grow and evolve into new forms. Then you take them to the spaceport to battle rivals, all to win the Galaxy One tournament. Your father is waiting somewhere beyond it, held on Battle Planet.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. I reviewed the original translation choices, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Intro](images/01-intro.png) ![Main menu](images/02-main-menu.png)
![Training road](images/03-training-road.png) ![Road resident](images/04-road-resident.png)
![Battle start](images/05-battle-start.png) ![Rival](images/06-rival.png)
![Ability chart](images/07-ability-chart.png) ![Evolution chart](images/08-evo-chart.png)
![Debug menu](images/09-debug-menu.png) ![Sound test](images/10-sound-test.png)
![Ending](images/11-ending.png)

**What's translated**

* The whole script: 876 dialogue messages (the intro, training roads and their residents, evolution, rival visits, battles, the Galaxy One tournament, the prison on Battle Planet, all four endings and the staff credits), including alternate and unused lines.
* Menu and screen text across 328 placements, including name entry (Latin letters), the main and training menus, the road map and road HUD, the ability and evolution charts, rival records, battle windows and messages, the spaceport and link-battle screens, and the title screen.
* The hidden debug menu and its sound test (see **Secrets** below).

No English names exist for this game, so every name is new: the Qui Qui species, the rivals and planets (Crona, Cyclo, Dremi, Volta), and the road residents (Tellme, Dr. Flare and the rest). Names and status labels have to fit the game's 5-letter name records, so species names are 5 letters and the elements are shortened to 3 (ERT, WTR, GRN, FIR, ELE, WND). The Visitor, an alien who speaks in stiff katakana in the original, talks in capitals.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: a 2 MB ROM with room for the English, a 4-line text box, an 8x8 English font and the redrawn screen text.
* Each line was translated, then revised by a second, independent Claude pass, and harmonised so repeated lines and names read the same.
* An independent Claude reviewer read the script against the Japanese, and its fixes were applied. It then went through 404 screenshots from scripted play routes (title, name entry, intro, training, rebuild, charts, results, spaceport, a full battle and every debug-menu option), each next to the same screen in the original. The four problems it found were fixed and checked again.
* Automatic checks cover every line's width, the control codes and the agreed names. We checked gameplay screenshots with Japanese OCR and searched for the original menu labels. The small クイクイ badge under the Latin title repeats the game’s name.
* For v1.0.1, Codex extended the scripted playthrough to cover the first Galaxy One tournament and the start of year two. Emulator checks covered final-form and trait messages by forcing them on screen, all four endings through the debug menu, and two-console battles by cable and infrared.
* For v1.0, I reviewed and approved nine decisions using screenshots, the original Japanese and proposed English options.

**How to patch**

1. Get your own copy of the original Japanese ROM: Qui Qui (Japan), CRC32 `56D76BA2`, SHA-1 `5617ca94d3c909beaccad4702e52ffaaa0279add`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 2 MB, with CRC32 `42E532D4` and SHA-1 `c8011e6ebf070d49229c0374e25838ab3472afd7`.
3. Keep the `.gbc` extension.

**Download:** `qui-qui-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/qui-qui-v1.0.1).

**Secrets**

Qui Qui has a developer debug menu left in the cartridge. You can't open it in the retail game: no button combo, name or save flag leads to it. A cheat code opens it:

* **Game Genie:** `046-9BB-FA2`. Choose New Game on the title screen and the game opens the debug menu instead of name entry. Only the 9-digit form is safe; the 6-digit form `046-9BB` also changes the same address in every other ROM bank.
* **GameShark:** `010400C0` + `010001C0`. Switch the codes on for a moment on the title screen, then switch them off again. The menu appears once they are off.

The debug menu is in English in this patch:

| Page 1 | What it does |
| --- | --- |
| Home | Starts the main game (home screen, "Tourney in 3 mo.") with test names. |
| Battle Mode | Starts the tutorial battle. |
| Name Entry | Opens the normal name entry screen. |
| Sound Test | BGM and SE players (see below). |
| GX1 Demo | Plays the opening "Galaxy One" intro. |
| None | Plays the Galaxy One victory ending (the same as Ending 1). |
| Next Page | Goes to page 2. |

| Page 2 | What it does |
| --- | --- |
| None | Plays the staff credits. |
| None | Starts the final battle against the prison on Battle Planet. |
| Ending 1-4 | Four versions of the Galaxy One victory ceremony and what follows it: the Battle Planet invitation, or the spaceship scene with Tellme. |
| Prev Page | Goes back to page 1. |

* **Sound Test:** BGM and SE numbers are shown in hex. Use left/right to change the number, A to play and B to stop. The game's 13 music tracks are BGM 31 to 3D. Choose "Done" to leave.
* The "None" labels are faithful to the original (なし), even though those options do something.
* The debug menu fills in test names: the player is Ender, the planet Clark, and the three Qui Qui are Earth, Water and Green. (The original's test names were Japanese characters that would show as junk in the English font.) Don't save a real game after using it.
* No other button codes, special names or hidden modes were found. The unused dialogue (extra rival lines, alternate attack messages and older copies of the ending scripts) is translated anyway.

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* For link battles, use the English patch on both systems. A Japanese cartridge can connect, but each game reads received names in its own alphabet.
* Short names leave a gap in a few prompts, because the game pads names to 5 letters ("AS      OK?").
* In the debug menu's Home start, the month banner shows leftover data; this happens in the original too.

**Technical notes (for the curious)**

* The game has 13 copies of the same dialogue engine, one per text bank. The patch doubles the ROM to 2 MB, stores the English from bank 40 on, and redirects each engine through one lookup table per bank, with a 4-line box instead of 2 lines of kana with a row for dakuten.
* Names live in 5-letter records drawn as two rows of tiles (dakuten row and kana row). The English uses the second row for letters, so the save format is unchanged.
* Menu and screen text is rebuilt per screen: each screen's own glyph set is redrawn with English letters (with a 4-pixel font where a set runs out of tiles), and the title's company name is redrawn in the same outlined style.

**Changelog**

**v1.0.1**

* Restores the arrival, victory and defeat messages in link battles. Clears stray characters from the connection and map update windows.
* Fixes rival names in battle records, balance and element labels, the digit 1 in the balance window, and a stray character on the planet-stone screen.
* Translates the tournament month notice and score heading, the last panel (Face Tree) and the message when all panels are in use. Keeps the panel counter readable in the Rebuild menu.
* Makes the stamina, speed and attack labels readable at the end of a training road. Lines up panel and road names with their counters and fixes clipped letters in technique names.
* Spells out “Next” on the evolution chart and fixes spacing in the one-month save message.

**v1.0** was the first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
