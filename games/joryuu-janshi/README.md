# Challenge the Lady Pros GB (Game Boy Color) - AI English translation patch v1.0

**Challenge the Lady Pros GB** (女流雀士に挑戦GB 私達に挑戦してネ, Joryuu Janshi ni Chousen GB) is a 1999 Game Boy Color mahjong game by Culture Brain, released only in Japan. You play riichi mahjong against six real women professionals, either in Free Play with your own rules or by clearing each pro's room. It also runs on an original Game Boy and a Super Game Boy. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the messages:** room introductions, clear conditions and results, help pages and player profiles.
* **Menus,** rule settings, table calls, winning-hand names, score screens and records, with a new variable-width font.
* **The title logo** and the **Super Game Boy border,** redrawn in English after the originals.

**Names**

The pros are real players: Yoko Watanabe, Kaori Shimizu, Sayaka Okamoto, Ayumi Tachibana, Chisato Tanaka and Yuri Sakimi. Winning hands use the usual romaji riichi terms (Riichi, Tanyao, Sanshoku).

**Secrets**

* No debug menu, cheat code or sound test was found.
* A beginner's coach and a tournament mode were cut, but are still in the cartridge. Neither can be reached without changing memory, and the tournament screens are left in Japanese.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking and wrote the English from the Japanese.
* The title logo and the border lettering were redrawn with OpenAI's Codex, asked to stay close to the Japanese art.
* Independent Claude reviewers checked the screens and the English, and their findings were fixed.
* The logo art was shown with screenshots and decided by hand.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Mode select

   ![Mode select](images/02-menu.png)

3. A pro's room

   ![A pro's room](images/03-room.png)

4. Rule settings

   ![Rule settings](images/04-rules.png)

5. Winning hand (two different hands)

   ![Winning hand](images/05-hand.png)

6. Totals

   ![Totals](images/06-totals.png)

7. On a Super Game Boy

   ![On a Super Game Boy](images/07-super-game-boy.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Joryuu Janshi ni Chousen GB - Watashi-tachi ni Chousen Shitene! (Japan), CRC32 `9FA5CDB5`, SHA-1 `a332817b9561dcab7d1f3dc0cf300e1656b253c3`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `BEB6AF8A` (SHA-1 `261ec8ca3ce9a5aeefb8a88b20bc5a4a680bb547`).
3. Keep the `.gbc` extension.

**Download:** `joryuu-janshi-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/joryuu-janshi-v1.0).

**Known issues**

* Not played through by hand.
* The rooms were checked with scripted and automatic play, and some screens were reached by forcing them in the emulator.
* Not tested on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
