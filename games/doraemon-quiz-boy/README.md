# Doraemon's Quiz Boy (Game Boy Color) - AI English translation patch v1.0

**Doraemon no Quiz Boy** (ドラえもんのクイズボーイ) is a Game Boy Color quiz game from Shogakukan, released only in Japan. You pick a character and answer school-subject and Doraemon questions in three kinds of quiz, on your own, against a friend over the link cable, or in a Challenge against six computer opponents.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Questions:** all 4,378 quiz entries, with their answers.
* **Story and dialogue:** the opening, the opponents and the help pages.
* **Menus and screens:** every menu, the quiz screens, results, name entry (now an English letter grid) and the certificate.
* **Art:** the title screen and the signs drawn as pictures.

**Good to know**

* The Japanese-language school subject (1,051 questions) is now an English language subject at the same grade levels.
* Where a question's marked answer was wrong, or two answers were right, the English wording is changed so that exactly one answer is right. Facts that were true in 2000 are left as they were.
* Questions are about Japanese school subjects and Japan, so some are hard for players who did not grow up there.
* Saves made with the Japanese game keep their names, but kana names show as Latin letters.
* After a linked Time Trial one console can stay on "Linking". The Japanese game does this too.
* "Error 2" when printing the certificate without a printer is also how the Japanese game behaves.
* Tested in emulators, including link battles between two emulated consoles.
* Not played through by hand.
* Not tested on real hardware.

**Secrets**

* A hidden question viewer shows any single question. From the main menu open Options, then Sound, and press Left, Right, Left, Left, Right, Left, Right, Left, Left, Right, Left, Right, Left, Left, Right, holding each press briefly. It is translated.
* Unused player-card names for the six opponents, an early draft of the opening and a second copy of the help text are still in the ROM. The game never shows them.
* No sound test, level select or passwords were found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking. The English title lettering was drawn with OpenAI's Codex.
* An independent Claude reviewer checked the English against the Japanese and played screens in an emulator. Its findings were fixed.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu, character card and options

   ![Menus](images/02-menus.png)

3. Questions

   ![Questions](images/03-questions.png)

4. Name entry and the first Challenge opponent

   ![Challenge](images/04-challenge.png)

5. The end of the Challenge

   ![Ending](images/05-ending.png)

6. Help

   ![Help](images/06-help.png)

**How to patch**

Japanese ROM: Doraemon no Quiz Boy (Japan), CRC32 `3BBF9EA8` (SHA-1 `fd05adb1a6face86ff263883fdf4cebf14e055e9`), 1 MB.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result has CRC32 `93BA57C7` and is 2 MB. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `doraemon-quiz-boy-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/doraemon-quiz-boy-v1.0).
