# Dai-2-ji Super Robot Taisen G (Game Boy) - AI English translation patch v1.0.1

**Dai-2-ji Super Robot Taisen G** (第2次スーパーロボット大戦G, "2nd Super Robot Wars G") is Banpresto's 1995 strategy game for the Game Boy, released only in Japan. It retells the second Super Robot Wars with Mazinger, Getter Robo and many Gundam series, and adds the fighters of G Gundam. It has Super Game Boy support. We found no earlier English translation.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title screen:** the logo is redrawn as "2nd SUPER ROBOT TAISEN G", in the style of the original, including the Super Game Boy border.
* **Story:** the opening, every stage, the dialogue before and during battles, and the ending, in a new proportional font.
* **Battle:** attack shouts, weapon, unit and pilot names, and battle messages.
* **Menus:** map commands, spirit commands, status screens, the screens between stages, and save and load.

**Good to know**

* Names and ranks follow our WonderSwan Super Robot Wars and Gundam translations where they overlap (for example Lt. Commander Char, Ryoma, Nu Gundam and Erupting God Finger).
* Saves carry over between the Japanese and English versions.
* We reached the title screen in 2GRecomp’s generic compatibility mode with v1.0. This check covers v1.0 only. The port’s extra features require the original ROM.

**Secrets**

* Quick resume: hold **A** while switching on to go straight back into a mid-stage save.
* Soft reset: A + B + Select + Start.
* The game still contains a battle test screen on a blank fourth title menu entry. No button code for it was found, so it can't be reached in normal play. Its text is translated too.

* The search found no stage select or sound test. Unused text includes duplicate battle cries and a placeholder for missing dialogue.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer checked the English against the Japanese, and a final review ran the built game in emulators. Their findings were fixed.
* A script played the patched game and the Japanese original from a new game to the staff roll in the PyBoy emulator, with health, luck and a few unit positions adjusted to get through the battles, and the screens were compared. Story lines, quotes, names and lists that run didn't show were put on screen separately and checked. v1.0 was also run on scripted routes in the Mesen and mGBA emulators.
* Codex drew the English title logo from the original and fixed the Grendizer menu in v1.0.1.

**Images** (Japanese on the left, English on the right)

1. Title

   ![Title](images/01-title.png)

2. Opening

   ![Opening](images/02-opening.png)

3. Stage 1

   ![Stage 1](images/03-stage.png)

4. Between stages

   ![Between stages](images/04-intermission.png)

5. Unit list

   ![Unit list](images/05-unit-list.png)

6. Battle

   ![Battle](images/06-battle.png)

7. Unit menu

   ![Unit menu](images/07-unit.png)

8. Special ability

   ![Special ability](images/08-ability.png)

**How to patch**

Japanese ROM: Dai-2-ji Super Robot Taisen G (Japan), CRC32 `DF8B2B20` (SHA-1 `0baa751363c05f9830656f98e77902d543822656`), 524288 bytes.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result should be CRC32 `18E21AD7` (SHA-1 `65c3951fd954decf9b2072c13878da2a6da41cda`) and 524288 bytes. Keep the .gb extension.

You must provide your own copy of the original Japanese game.

**Download:** `dai-2-ji-super-robot-taisen-g-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/dai-2-ji-super-robot-taisen-g-v1.0.1). If you have v1.0, apply the new patch to the original Japanese ROM, not to the patched one. Your saves carry over.

**Known issues**

* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.0.1**:
  * The title menu now lines up with the cursor on Game Boy and Super Game Boy.
  * The ability names "C.Armor" and "Brave" (before: "Chobham" and "Courage") now stay inside the status box.
  * Battle quotes that print a weapon name now put it on its own line instead of running into the speaker's name.
  * "Elite Sol." and "Cyber Sol." now fit inside the unit list.
  * The unit window on the map now has a space between the "W" mark and the unit's type ("W Ground").
  * The floor marking on Passage tiles now reads "K-17".
  * The Grendizer menu now shows the complete names of Grendizer, Double Spazer, Marine Spazer and Drill Spazer.
* **v1.0**: first release.
