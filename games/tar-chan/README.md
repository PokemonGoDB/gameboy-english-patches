# Jungle King Tar-chan (Game Boy) - AI English translation patch v1.0

**Jungle King Tar-chan** (ジャングルの王者ターちゃん, *Jungle no Ouja Tar-chan*) is Bandai's 1994 Game Boy action game based on Masaya Tokuhiro's gag manga, released only in Japan. Tar-chan, protector of the jungle, crosses Africa on foot, fights through side-view stages and borrows the powers of animals.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title screen:** the logo is redrawn in English after the Japanese one, with Start and Password.
* **All dialogue**, from the opening to the ending, in a proportional font.
* **Menus:** items and their descriptions, and the animal power pages.
* **Status bar:** the Serious and Gag mode labels.
* **Passwords:** the entry screen and the passwords the game gives you use letters and digits.

The game's own English (game over, continue) is left as it was. Passwords written down from the Japanese game still work: each kana has a letter or digit in the same place on the grid.

**Changed on purpose**

Two jokes in the original involve showing a child genitals, or a remark about a child's size. Both lines are reworded.

**Secrets**

* **Cheat password:** enter **TARCHANRULES** to start stage 6 with every item and every Animal Power.
* No debug menu or sound test was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, translation and hacking. Codex drew the English title logo from the Japanese original.
* The patch adds a proportional font for dialogue and menus and expands the ROM from 256 KB to 512 KB to make room.
* A second Claude pass checked the English against the Japanese, and a final review ran the finished patch in emulators.
* The title screen was shown with screenshots and decided by hand.

**Images** (original on the left, English on the right, shown as a Super Game Boy displays them unless noted)

1. Title screen (Game Boy)

   ![Title screen](images/01-title.png)

2. Title screen

   ![Title screen on Super Game Boy](images/02-title-sgb.png)

3. Password entry

   ![Password entry](images/03-password.png)

4. Items

   ![Items](images/05-items.png)

5. Animal Powers

   ![Animal Powers](images/06-powers.png)

6. Dialogue

   ![Dialogue](images/07-dialogue.png)

7. Late in the story

   ![Late in the story](images/08-ending.png)

8. The last picture

   ![The last picture](images/09-the-end.png)

**How to patch**

Japanese ROM: Jungle no Ouja Tar-chan (Japan), CRC32 `96555E9A` (SHA-1 `5312e1804848603c41ac804243e5b2b758c75d0d`).

Apply the BPS file to it with Floating IPS, beat or ROM Patcher JS. The result should be CRC32 `6867C053` (SHA-1 `20f47a1648738a85d057f2e265bb17e12eb9397c`) and 512 KB. It's a Game Boy game with Super Game Boy support, so keep the .gb extension.

You must provide your own copy of the original Japanese game.

**Download:** `tar-chan-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tar-chan-v1.0).

**Known issues**

* Not played through by hand.
* In checks, stages were reached by password and the ending was forced in an emulator.
* Not tested on real hardware.

**Changelog**

* **v1.0**: first release.
