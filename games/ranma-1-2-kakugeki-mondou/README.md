# Ranma 1/2: Kakugeki Mondou!! (Game Boy) - AI English translation patch v1.0.1

**Ranma 1/2: Kakugeki Mondou!!** (らんま½ 格劇問答!!) is Banpresto's 1993 Game Boy quiz RPG. Ranma walks around town looking for three stolen treasures, and settles his fights by answering questions about the series and picking a battle strategy. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** the story, everyone in town, and all 298 quiz questions with their answers, in a new proportional font.
* **Battles:** the status screens, strategy and move names, shouts and results, plus the two-player-style VS mode.
* **Passwords:** shown and typed in letters.
* **Drawn art:** the title screen and logos, WIN and LOSE, the bomb's KABOOM, the town signs, a sound effect in one move, Tsubasa's shout in another and the THE END! sign.

Names follow the English release of the manga and anime.

**Changes from the original**

* One wrong quiz answer was a slur for gay men. It is replaced with a different wrong answer.
* The small laugh symbols in Kodachi's ball attack are kept as drawn.

**Converting a Japanese password**

Passwords work the same way, with a letter where each kana was. Digits, `?` and `!` are unchanged.

| Kana | Letters |
| --- | --- |
| あいうえお | `ABCDE` |
| かきくけこ | `FGHIJ` |
| さしすせそ | `KLMNO` |
| たちつてと | `PQRST` |
| なにぬねの | `UVWXY` |
| はひふへほ | `Zabcd` |
| まみむめも | `efghi` |
| や ゆ よ | `jkl` |
| らりるれろ | `mnopq` |
| わ を ん | `rst` |
| ぁぃぇぉっゃ | `uvwxyz` |

**Secrets**

* **Hidden message:** on the last THE END! screen after the credits, press A 50 times and B 50 times, in either order. Three lines appear.
* **"Shampoo? Cute" password:** `LztbC?FrBB` starts chapter 1 as girl Ranma with very high stats and 992 battle points.
* **Maximum stats** (all stats 640 and 999 points):

  | Chapter | Boy Ranma | Girl Ranma |
  | --- | --- | --- |
  | 1 | `uCK0AuA!4f` | `uCK0AuAr4p` |
  | 2 | `uCK0AuB!4e` | `uCK0AuBr4o` |
  | 3 | `uCK0AuC!4J` | `uCK0AuCr4n` |
  | 4 | `uCK0AuD!4I` | `uCK0AuDr4m` |

* **Unused sound test:** nothing in the game calls it. With the Game Genie codes `0B2-AFF-D5A` and `032-B0F-E6B`, choose Password on the title screen; Up and Down select and A plays. The same byte changes work in an emulator; the codes themselves haven't been tried on a Game Genie.
* **VS mode:** all 14 characters are available from the start.
* **Unused text:** a general introduction to the quiz is in the ROM but never shown.
* I found no debug menu and no other button codes.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the hacking, the translation and most of the lettering. The title screen and small logo were drawn by OpenAI's Codex from the originals.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.1**:
  * Tsubasa's shout in the Charge! (Pole) cut-in was still in Japanese. It now reads YAH!
  * In damage messages, Pantyhose Taro's and Mariko Konjo's names no longer run into the number.
  * Two "up" and "down" kanji left in the graphics, which the English screens do not use, are now arrows.
  * A stray dot or two left over from the old lettering in Genma's lullaby picture are gone.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. Quiz

   ![Quiz](images/03-quiz.png)

4. Battle

   ![Battle](images/04-battle.png)

5. Results

   ![Results](images/05-results.png)

6. Stage clear

   ![Stage clear](images/06-stage-clear.png)

7. Password entry

   ![Password entry](images/07-password.png)

8. Town signs

   ![Town signs](images/08-signs.png)

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Ranma 1/2 - Kakugeki Mondou!! (Japan), CRC32 `613E657A`, SHA-1 `57fd028fd44d6096967a3c80afd9e17c38c2513e`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `D0088740` (SHA-1 `b50d213a1e3c76692d55dd9149fa6a840a1f7cfa`).

**Download:** `ranma-1-2-kakugeki-mondou-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/ranma-1-2-kakugeki-mondou-v1.0.1). Apply it to the original Japanese ROM, not to a v1.0 patched one.

**Known issues**

* Not played through by hand.
* A script did play from a new game to the ending in an emulator. Ranma's stats were raised in memory for the last fight, which it could not win otherwise.
* Not tested on real hardware.
* If you find leftover Japanese, broken graphics or a crash, please say where it happened.
