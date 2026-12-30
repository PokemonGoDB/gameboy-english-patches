# Doraemon Study Boy: Kanji Game (Game Boy Color) - AI English translation patch v1.0

**Doraemon no Study Boy: Gakushuu Kanji Game** (ドラえもんのスタディボーイ 学習漢字ゲーム) is a Game Boy Color study game from Shogakukan, released only in Japan. It teaches the 1,006 kanji of Japanese elementary school with quizzes, a kanji chart with stroke order, and three mini games.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Lessons:** the kanji and the Japanese phrases stay as they are, because they are what the game teaches. About 2,400 quiz phrases get an English meaning once the answer is shown, and every kanji gets a meaning in the chart.
* **Menus:** file select, grades, quiz and game signs, kanji search, options and the three mini games, including link battles.
* **Instructions:** all the help pages.
* **Art:** the title screen and the signs drawn as pictures.

**Good to know**

* Readings are still written in kana, so you need to be able to read kana.
* Meanings are short, to fit the small card beside the question.
* Tested in emulators, including link battles between two emulated consoles.
* Not played through by hand.
* Not tested on real hardware.

**Secrets**

* Three option menus that were cut (difficulty, text speed and window) are still in the ROM. The game never opens them. Their labels are translated.
* An unused Shogakukan title card is also still in the ROM, and is translated too.
* No debug menu, cheat codes or sound test were found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking. The English title lettering was drawn with OpenAI's Codex.
* An independent Claude reviewer checked the English against the Japanese and played screens in an emulator. Its findings were fixed.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. File select and world map

   ![Menus](images/02-menus.png)

3. Picking grades

   ![Grades](images/03-grades.png)

4. Stroke order

   ![Stroke order](images/04-chart.png)

5. Instructions

   ![Instructions](images/05-instructions.png)

6. The English added to the lessons: a reading answer, a writing answer, and two kanji chart pages

   ![Meanings](images/06-meanings.png)

**How to patch**

Japanese ROM: Doraemon no Study Boy - Gakushuu Kanji Game (Japan), CRC32 `67413F65` (SHA-1 `1f8aad0fc2a8d03244c69f3a6d80af1a21164ddc`), 1 MB.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result has CRC32 `5ED959F3` and is 2 MB. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `doraemon-kanji-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/doraemon-kanji-v1.0).
