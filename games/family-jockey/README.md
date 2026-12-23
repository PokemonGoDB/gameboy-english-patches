# Family Jockey (Game Boy) - AI English translation patch v1.0

**Family Jockey** (ファミリージョッキー) is Namcot's 1991 Game Boy horse racing game. You pick a horse and ride it race by race, or play the family game, where you also bet on the result. Two Game Boys can race each other over the link cable. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The title logo and the race banners.**
* **All 65 horse names and 27 race names,** drawn in a narrow proportional font so they fit.
* **The menus, horse select, race card, finishing order, betting, pay out, career record and winner screens.**
* **The bettor's four-letter name,** which is now entered with A to Z.

**Names**

There was no English release, so the names are new. Parodies of real horses and nods to Namco games follow the English spelling of what they play on. A few long names are shortened to fit, for example GANBA RUDOLF.

**Secrets**

These were checked in an emulator.

1. **Hidden horse:** hold **A, B, Select and Start** while switching the game on, until the title appears. EXPRESS is replaced by **SYLPHIRO**, rated A in every ability.
2. **Betting screen:** Select changes the bettor's portrait. Left and Right move along the name, Up and Down change the letter.

I found no debug menu, sound test or level select.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation, lettering and hacking.
* The title logo and race banners were drawn with OpenAI's Codex from the Japanese originals.
* An independent Claude reviewer checked the screens and the English.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Horse select

   ![Horse select](images/02-select.png)

3. Race card

   ![Race card](images/03-card.png)

4. Derby banner

   ![Derby banner](images/04-derby-banner.png)

5. Betting

   ![Betting](images/05-betting.png)

6. Finishing order

   ![Finishing order](images/06-results.png)

7. Pay out

   ![Pay out](images/07-payout.png)

8. Career record

   ![Career record](images/08-career.png)

9. Winner screen

   ![Winner screen](images/09-winner.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Family Jockey (Japan), CRC32 `D6EF1450`, SHA-1 `e463999d178489e050504298f4a3ffe30b48494a`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `53CA4B03` (SHA-1 `2dfddfe2ca6b50c9ab566b7e3dfbb583990a209f`).
3. The patched ROM is 256 KB (the original is 128 KB).

**Download:** `family-jockey-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/family-jockey-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. The winner screen was reached by editing the game's memory.
* It hasn't been tried on real hardware.
* In a two-player race, the two Game Boys can show different names for the same computer horse. The Japanese game does the same.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
