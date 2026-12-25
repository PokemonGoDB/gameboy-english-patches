# Mogura de Pon! (Game Boy) - AI English translation patch v1.0.1

**Mogura de Pon!** (もぐらでポン!, "Bop! with the Mole") is Athena's 1994 whack-a-mole game for the Game Boy, released only in Japan. A young master and his aide Gramps go out to thrash bad guys: a mole, a penguin, a bear and an octopus. There is a story quest, a normal score-and-time mode, and a two-player showdown over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Opening, original and English](images/01-opening.png)

![Level select, original and English](images/02-levels.png)

![Rival select, original and English](images/03-rivals.png)

![A briefing from Gramps, original and English](images/04-briefing.png)

![A rival's taunt, original and English](images/05-taunt.png)

![Two-player game, original and English](images/06-two-player.png)

![A result grade, original and English](images/07-grade.png)

**What's translated**

* A new English title logo, redrawn to follow the Japanese one.
* Menus, level select and rival select.
* The whole story quest: the opening, Gramps's briefings, the rivals' lines and the endings.
* The result screens, the grade banners and comments, and the two-player screens.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the script from the Japanese in the ROM. The title logo was redrawn with OpenAI's Codex.
* The Japanese and English screens were captured side by side along every mode, and an independent reviewer checked them. Its fixes were applied.
* The judgement calls (the logo, names and wording) were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Mogura de Pon! (Japan), CRC32 `E1E3629F`, SHA-1 `3c6586f3d591cee7415ed76d92355a27ad42e1e3`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `C957D6DA`.
3. Keep the `.gb` extension. The patched ROM is 64 KB (the original is 32 KB).

**Download:** `mogura-de-pon-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/mogura-de-pon-v1.0.1). Apply it to the original Japanese ROM, not to a v1.0 patched ROM.

**Secrets**

* No debug menu, cheat code, sound test or unused text was found.
* A+B+Start+Select returns to the title on some screens, as in the original.

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* Checks were run in an emulator: a script finished the quest on all three levels with button presses only, and two-player play used two linked emulators.

**Technical notes (for the curious)**

* The graphics and script are LZ-compressed. The cartridge was expanded from a plain 32 KB ROM to 64 KB MBC1 to make room for English.

**Changelog**

* **v1.0.1** moves NO and its arrow one space to the right in the AGAIN? prompt, making the two choices easier to tell apart.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
