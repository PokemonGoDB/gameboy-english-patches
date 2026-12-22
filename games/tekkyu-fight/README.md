# Tekkyu Fight! The Great Battle Gaiden (Game Boy) - AI English translation patch v1.0

**Tekkyu Fight! The Great Battle Gaiden** (鉄球ファイト！ ザ・グレイトバトル外伝) is a 1993 Game Boy action game by Sun L and Banpresto, in which SD Gundam, Kamen Rider Black RX, Ultraman Great and Roa fight with iron balls. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The whole story,** from the opening to the ending, with a new variable-width font.
* **Stage cards,** the weapon menu and the game over screen.
* **The title logo,** redrawn in English.

**Names**

The two sides of the ancient war are **Saint Sphere**, the Iron Ball God, and **Dark Iron**, the Demon King of Steel. The villain who revives Dark Iron is **Dark Brain**.

**Secrets**

Enter these on the title screen. Each one takes effect when you press START, and they can be combined. They were checked in an emulator.

| Code | Effect |
| --- | --- |
| Press A exactly 5 times, then START | Start with 9 lives |
| Press B exactly 10 times, then START | 9 continues that never run out |
| Press SELECT exactly 20 times, then START | Invincibility |
| Hold B, RIGHT and UP, then press START | Special weapons use no MP |
| Hold SELECT and DOWN, then press START | The WEAPON row of the SELECT menu offers all seven weapons |
| Hold B, SELECT and LEFT, then press START | Jump straight to the final boss |

The game also holds two stage-card lines and a stage selector that nothing reaches. The two lines are translated, and the selector's text was already English. I found no sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* An independent Claude reviewer checked the screens and the English.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Opening

   ![Opening](images/02-story.png)

3. Dark Iron returns

   ![Dark Iron returns](images/03-dark-iron.png)

4. Stage card

   ![Stage card](images/04-stage.png)

5. Weapon menu

   ![Weapon menu](images/05-weapon.png)

6. Game over

   ![Game over](images/06-game-over.png)

7. Ending

   ![Ending](images/07-ending.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Tekkyu Fight! - The Great Battle Gaiden (Japan), CRC32 `B8DA8EB5`, SHA-1 `06a6ab3ba59286772f915053cfcd6e1e873358b1`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `448B11D2` (SHA-1 `0dfdca45265615591bac42f13d07446281463ddb`).
3. The patched ROM is 256 KB (the original is 128 KB).

**Download:** `tekkyu-fight-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tekkyu-fight-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Later stages and the ending were reached with the game's cheat codes and by forcing them in the emulator.
* It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
