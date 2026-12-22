# Pocket Color Trump (Game Boy Color) - AI English translation patch v1.0

**Pocket Color Trump** (ポケットカラートランプ) is a 1999 card game collection by Bottom Up, released only in Japan. It has five games: Daifugo, Speed, Dobon, Page One and Blackjack ("trump" is the Japanese word for playing cards). It also runs on the original Game Boy.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title, original and English](images/01-title.png)

![Game select, original and English](images/02-select.png)

![Rules, original and English](images/03-rules.png)

![Controls, original and English](images/04-controls.png)

![In-game calls and pop-ups, original and English](images/05-popups.png)

**Two editions**

* **Regular** (`pocket-color-trump-en-v1.0.bps`): the translation. It plays like the original.
* **Special Edition** (`pocket-color-trump-en-special-edition-1.0.bps`): the same translation with a **1 PLAYER / 2 PLAYERS** choice on the title screen. It switches on the two-player link mode for Daifugo and Speed that was finished but left unreachable on the retail cartridge.

![Special Edition title screen](images/06-special.png)

**Playing with two players (Special Edition)**

1. Both players need the Special Edition, two Game Boys and a link cable.
2. On both title screens, pick **2 PLAYERS** with the D-pad or Select.
3. Press Start on one, then on the other. **GAME SELECT -2P** appears, with Daifugo and Speed.

If only one player picks 2 PLAYERS, the first try goes back to 1 PLAYER and a second try keeps waiting. To leave a waiting Game Boy, press A, B, Select and Start together.

**What's translated**

* The title logo, game select, rules and control screens.
* In-game calls and pop-ups, rank badges, Dobon's menu, the stage and round cards, and the ending.

**How it was made: AI translation, independent checks, human decisions**

* All the Japanese in this game is drawn art. Claude translated it and redrew each picture for the English words. The title logo was redrawn from the original by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, in colour and in black and white.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Pocket Color Trump (Japan), CRC32 `C73EB10E`, SHA-1 `ddc9846964a19e8702f226ffd9060b94a60011c3`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `01C93507`.
3. Keep the `.gbc` extension. The patched ROM is the same size (1 MB).

For the Special Edition, apply its patch to the original ROM instead (not on top of the regular patch). Its CRC32 is `23D59091`.

**Download:** `pocket-color-trump-en-v1.0.bps` and `pocket-color-trump-en-special-edition-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-color-trump-v1.0).

**Secrets**

* The cartridge holds a finished two-player link mode for Daifugo and Speed that the retail game has switched off. The regular patch leaves it off; the Special Edition turns it on.
* Art left over from the maker's earlier Trump Collection GB is still on the cartridge, never shown: a Sevens heading, the Memory game's screen words and ten level cards, a Joker prompt, a poker "bust" call and a second "Continue?" box. The patch translates it too.
* A, B, Select and Start together reset the game.
* No debug menu, sound test or button code was found.

**Known issues**

* The ending screen and a few rare pop-ups were checked without playing to them.
* Neither patch has been tried on real hardware. Two-player mode was tested on two emulated, linked consoles.
* In two-player Speed the other player is still labelled "COM".

**Changelog**

* **v1.0**: first release, in a regular and a Special Edition.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Card game wording: matches the released Trump Collection GB patch.
