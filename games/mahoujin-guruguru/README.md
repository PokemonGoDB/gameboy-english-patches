# Mahoujin GuruGuru: Yuusha to Kukuri no Daibouken (Game Boy) - AI English translation patch v1.0

**Mahoujin GuruGuru: Yuusha to Kukuri no Daibouken** (魔法陣グルグル 勇者とククリの大冒険, "The Hero and Kukuri's Great Adventure") is a 1995 Game Boy adventure by Takara, based on Hiroyuki Eto's manga *Magical Circle Guru Guru*. The reluctant hero Nike and the young magician Kukuri set out to beat the Demon Lord Giri, with ten mini-games along the way. It supports the Super Game Boy and was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The whole story,** both endings and the credits, with a new variable-width font.
* **All ten mini-games:** menus, how-to-play screens, the rock-paper-scissors bubbles, the memory game bubbles and the Word Chain cards.
* **The title screen** and the Super Game Boy border logo, redrawn in English.
* **The password screen,** now in Latin letters, with a smaller selection box.

**Names**

Nike, Kukuri, Gipple and the Kita Kita Old Man follow existing English usage. Kukuri's clan is the Migu Migu, Nike's dad is Bud and the first town is Kita Town. The Great Demon Lord Dud and the monster-like "Ba-dump" are jokes carried over from the Japanese.

**Word Chain King**

This mini-game chains the last sound of one Japanese word to the first sound of the next, so the cards keep the Japanese word in Latin letters with its meaning, such as "Inu (dog)".

**Passwords**

A password from the Japanese game still works. Use this chart to swap each character for its English one; digits and symbols are unchanged.

|   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Japanese | ア | イ | ウ | エ | オ | カ | キ | ク | ケ | コ | サ | シ | ス | セ | ソ | タ |
| English | A | B | C | D | E | F | G | I | J | K | L | N | O | Q | R | S |
| Japanese | チ | ツ | テ | ト | ナ | ニ | ヌ | ネ | ノ | ハ | ヒ | フ | ホ | マ | ミ | ム |
| English | T | U | V | W | X | Y | Z | a | b | c | d | e | f | g | h | i |
| Japanese | メ | モ | ヤ | ユ | ヨ | ラ | リ | ル | レ | ロ | ワ | ン | ャ | ュ | ョ | ッ |
| English | j | k | m | n | o | p | q | r | s | t | u | v | w | x | y | z |

**Secrets**

* I found no debug menu, sound test, button code or special password.
* 76 lines in the game's text are never called by a script command, including a longer version of the sword scene. They may be cut content. They are translated anyway.
* A password is checked by a single character, so about 1 in 64 random ones is accepted. The original does the same.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* Codex drew the English title art.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger, and its findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen on Super Game Boy

   ![Title screen](images/01-title.png)

2. Story

   ![Nike's dad appears](images/02-bud.png)

3. Story

   ![Migu introduces herself](images/03-migu.png)

4. Mini-game select

   ![Mini-game select](images/04-select.png)

5. How to play

   ![How to play](images/05-howto.png)

6. Rock-paper-scissors

   ![Rock-paper-scissors](images/06-janken.png)

7. Memory game

   ![Memory game](images/07-memory.png)

8. Password entry

   ![Password entry](images/08-password.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Mahoujin GuruGuru - Yuusha to Kukuri no Daibouken (Japan), CRC32 `2D439D0D`, SHA-1 `10a55c546c68cb117cc47d49304f807a7bb63687`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `10D4DB09` (SHA-1 `1f507b05d8be52cd91c237924709a0d07078a1f5`).

**Download:** `mahoujin-guruguru-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/mahoujin-guruguru-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Late story scenes were checked by forcing them in the emulator.
* It hasn't been tried on real hardware.
* The two-player mode needs a Super Game Boy. It was tested in an emulator with the first controller only.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
