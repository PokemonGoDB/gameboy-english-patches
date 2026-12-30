# Kindaichi Shounen no Jikenbo: 10 Nenme no Shoutaijou (Game Boy Color) - AI English translation patch v1.1

**The Kindaichi Case Files: The 10th-Year Invitation** (金田一少年の事件簿 〜10年目の招待状〜) is Banpresto's 2000 mystery adventure for the Game Boy Color, released only in Japan. Akira Kawai, a first-year in the drama club, gets a strange letter: "I await you at Shiomi Lodge." Hajime Kindaichi and Miyuki Nanase go with her, Superintendent Akechi turns up, and an incident from ten years ago starts to repeat itself. Your choices decide where the story goes and which of its nine endings you reach. It also runs on the original Game Boy and on Super Game Boy.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![A story scene](images/01-story.png) ![Akechi's advice and the message log](images/02-hint-log.png) ![A choice and the room map](images/03-choice-map.png)

![Planner credit in Japanese and English](images/04-credits.png)

![Super Game Boy border, original and English](images/sgb.png)

**What's translated**

* The whole script: 8,535 lines, every route and ending, every choice.
* The title, options, pause and save menus, the message log and the results screen with its ending titles.
* Graphics: the title logo (on Game Boy Color, Game Boy and Super Game Boy), the logo inside the story, the Super Game Boy border, the copyright screen, and the signs, notes and floor plan in the story pictures.
* Both ending sequences, including the staff credits, closing invitation and copyright panel.

The credits list **Kazuhiro Tsukuma** as planner and scenario writer. This is a reading estimate for 津久間 一裕.

Franchise characters use their official English names (Hajime Kindaichi, Miyuki Nanase, Kengo Akechi, Kenmochi). Characters made for this game are romanised with the given name first.

**How it was made: AI translation, independent checks, human decisions**

* Claude read the script from the ROM, translated it, reviewed it against the Japanese and did the hacking.
* An independent reviewer then read about two thirds of the lines against the Japanese, including every choice, deduction and ending; its fixes were applied.
* An emulator sweep played every story branch checking for leftover Japanese and text running past the box.
* The title screen, names and font were put on a decision page with screenshots, and I approved them.
* Codex updated the credits and text layout for v1.1. A separate Codex review checked the update against the Japanese game.

**Hidden content**

No cheat codes, debug menu or sound test were found. The Game Info screen keeps track of how much of the script you have read and how many of the nine endings you have seen. Finish with at least 80% read and press Start on the results screen to see the bonus illustration. The same picture appears at 100%.

**How to patch**

1. Get your own copy of the original Japanese ROM: Kindaichi Shounen no Jikenbo - 10 Nenme no Shoutaijou (Japan), CRC32 `DE52FFDC`, SHA-1 `468ea148eb15eac3b771a2520e0b5248ea5085a1`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `7D01C239`.
3. Keep the `.gbc` extension.

**Download:** `kindaichi-en-v1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/kindaichi-v1.1).

**Testing**

A scripted playthrough from a fresh save reached ending 5 in both languages. Emulator checks covered the other eight endings from their final story blocks, both credit sequences, all 147 choices, all 115 location and character labels, menus, Recall and loading v1.0 saves. Testers set the bonus percentages and late save position directly and used forced displays for dialogue outside the played route.

Not tested on real hardware.

Not played through by hand.

**Technical notes (for the curious)**

* The original draws each Japanese character as a 16x16 glyph, nine to a line. The patch draws proportional English into the same 27 cells, so the box, the message log and the choice cursor work as before.
* The ROM is expanded from 2 MB to 4 MB to hold the rebuilt script.

**Changelog**

* **v1.1** translates both credit sequences and repeats the earlier clue word for word in the closing invitation. It centers the story cards, location and character labels, and ending titles. Menu and choice text now clears the borders.
* **v1.0** was the first release.
