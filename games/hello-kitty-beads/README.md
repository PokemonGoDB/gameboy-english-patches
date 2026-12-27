# Hello Kitty's Bead Factory (Game Boy Color) - AI English translation patch v1.1

**Hello Kitty no Beads Koubou** (ハローキティのビーズ工房) is Imagineer's 1999 Game Boy Color puzzle game. Hello Kitty makes bead accessories as presents for her family and friends: line up beads to clear them and collect the ones each accessory needs. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* The title screen, with the logo redrawn in English.
* The opening story, menus, how-to-play pages and every message.
* Accessory, present and picture names.
* **Versus**, including a new English keyboard for your name, the messages between two players and the wagering screens.
* **Print Studio** lists, menus and printer errors.
* The ending and staff roll.

**Changes from the original**

* The name entry keyboard has English letters in place of kana.
* The reading of each staff member's name is my best reading of the kana in the credits.

**Link play**

* With two v1.1 copies, enter your names normally. Both players see the spelling and case you typed.
* With a Japanese copy, the English screen shows the other player's name exactly as entered. The original game has no full Latin alphabet for names, so it receives an approximate katakana reading. For example, `A1a` becomes `ア1ア`. Try spelling a name in romaji, such as `Mika` for `ミカ`. Capitalization is ignored and punctuation becomes a dash on that console.
* With an English v1.0 copy, **hold Select on the v1.1 console as you press A on 2P Versus**. Release Select when the connection screen appears. This tells v1.1 to use English names. Without that shortcut, v1.0 looks like a Japanese cartridge.

**Secrets**

* **Soft reset:** A + B + SELECT + START returns to the start.
* I found no debug menu, sound test or cheat code.
* The game holds spare copies of some screens and four greyed-out menu labels that I never saw it use. They are translated too.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking. The title logo was redrawn with Codex.
* For v1.0, an independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Testing**

Scripted emulator tests included two linked consoles. Some tests used memory edits to unlock collections, finish rounds and trigger rare messages. Physical printer output remains unchecked.

Not tested on real hardware.

Not played through by hand.

**Changelog**

* **v1.1** fixes overwritten names in Versus prize and wager lists. It also fixes player names when linking to a Japanese copy. Codex aligned digits in player names and adjusted the Round and Music labels.

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title

   ![Title](images/01-title.png)

2. Opening story

   ![Story](images/02-story.png)

3. Menu

   ![Menu](images/03-menu.png)

4. Round start

   ![Round](images/04-round.png)

5. Versus

   ![Versus](images/05-versus.png)

6. Print Studio

   ![Print Studio](images/06-print-studio.png)

7. Staff roll

   ![Staff roll](images/07-credits.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Hello Kitty no Beads Koubou (Japan), CRC32 `12F74CD4`, SHA-1 `539ddbe7f73b33ffb886143dd14869d486f3fecf`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `C4C3210B` (SHA-1 `66504d063ed86f0ad585326d8082500130d6e065`).

**Download:** `hello-kitty-beads-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/hello-kitty-beads-v1.1).

**Known issues**

* If you find leftover Japanese, broken graphics or a crash, please say where it happened.
