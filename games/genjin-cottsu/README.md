# Genjin Cottu (Game Boy) - AI English translation patch v1.0

**Genjin Cottu** (原人コッツ, *Genjin Cottsu*) is B-AI's 1995 Game Boy platformer about a young caveman who sets out to bring rhythm back to his island by winning six legendary instruments. It was released only in Japan and supports the Super Game Boy. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The title logo** and the logo in the Super Game Boy border.
* **The intro story, the elders' dialogue and the ending.**
* **The Skill Contest** banner, menus, rules and messages.
* **The continue screen.**
* **The one or two player screen** (Super Game Boy only).

The staff roll, status bar and stage screens were already in English.

**Changes from the original**

* The hero's name is spelled **Cottu**, as in the game's own staff roll.
* The Japanese "うでじまん" mode is called **Contest** on the title screen and **Skill Contest** on its banner.

**Secrets**

* **Soft reset:** hold A+B+SELECT+START.
* **Two players:** on a Super Game Boy, START on the title screen opens a one or two player choice.
* The ROM holds text for an unused password screen and an unused character select.
* I found no cheat codes, debug menu or sound test.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the hacking and the translation. Codex drew the English logos and the contest banner.
* An independent Claude reviewer checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Intro

   ![Intro](images/02-story.png)

3. An elder

   ![Elder](images/03-elder.png)

4. Learning a rhythm

   ![Lesson](images/04-lesson.png)

5. Skill Contest

   ![Skill Contest](images/05-contest.png)

6. Contest rules

   ![Rules](images/06-rules.png)

7. Player choice (Super Game Boy)

   ![Players](images/07-players.png)

8. Super Game Boy border

   ![Border](images/08-sgb-border.png)

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Genjin Cottsu (Japan), CRC32 `95E8FCB1`, SHA-1 `70e3cd1df16fbff644c32f588bf80a116b043bb2`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `3F6FA2FA` (SHA-1 `e97318e4177c3ebee6088a979139ae64cc0db652`).

**Download:** `genjin-cottsu-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/genjin-cottsu-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Later stages and the ending were reached with save states and by setting memory in the emulator.
* It hasn't been tried on real hardware, and the sound wasn't checked by ear.
* Three of the longer intro pages take under half a second more to appear than in Japanese.
* If you find leftover Japanese, broken graphics or a crash, please say where it happened.
