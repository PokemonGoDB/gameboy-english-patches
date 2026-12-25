# Downtown Nekketsu March: Field Day Anywhere! (Game Boy) - AI English translation patch v1.0

**Downtown Nekketsu Koushinkyoku - Dokodemo Daiundoukai** (ダウンタウン熱血行進曲 どこでも大運動会) is Technos Japan's 1992 Game Boy sports game in the Kunio-kun series, released only in Japan. Four school teams compete in Reiho Academy's field day: a cross-country race, a bread-eating brawl, an obstacle course, bomb tag and a last-man-standing fight. Up to two players can compete over the link cable. We found no earlier English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title screen and menu logo:** redrawn in English after the originals.
* **Story:** the opening, the cheerleaders' comments, the announcer and all four winning-team endings, in a new proportional font.
* **Menus:** team, player, event order and music menus, results, standings, awards, and all team and player names.
* **Pictures:** the signs in the courses, the ceremony ball and banner, Riki's daydream logo and the closing caption.

**Names**

Romanised Japanese names, the ones English-speaking Kunio-kun fans use (Kunio, Riki, Nekketsu High), not the River City names.

**Secrets**

* Win a full game as Nekketsu, then soft reset (A+B+SELECT+START): the hidden Technos team takes Nekketsu's place. Win as the Alliance and the hidden Yumemi team takes theirs.
* No debug menu or sound test was found. The ROM has an unused trash sign, now also in English.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer read the English against the Japanese and tested the patch; its findings were fixed.
* On screen: the routes were played by script in emulators (PyBoy and SameBoy), and link play was checked on two linked emulators.
* The judgement calls (the logos, name and signs) were shown with screenshots and decided by hand.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Opening

   ![Opening](images/02-opening.png)

3. Event program

   ![Event program](images/03-program.png)

4. Player select

   ![Player select](images/04-players.png)

5. Course sign

   ![Course sign](images/05-course.png)

6. Results

   ![Results](images/06-results.png)

7. Awards

   ![Awards](images/07-awards.png)

8. Closing ceremony

   ![Ceremony](images/08-ceremony.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Downtown - Nekketsu Koushinkyoku - Dokodemo Daiundoukai (Japan)" (CRC32 82511A8F, SHA-1 1b8f59467ddce14db359e22567e29f6955c7c92a) with Floating IPS, beat or ROM Patcher JS: `daiundoukai-en-v1.0.bps`. The result should be CRC32 0806692F (SHA-1 dfda123a3368cfbc04b0b9bed21f5901634b85ae).

The ROM grows from 256 KB to 512 KB. It runs on the original Game Boy, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `daiundoukai-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/daiundoukai-v1.0).

**Known issues**

* Not tested on real hardware.
* Not played through by hand. Events were finished by script with the clock and results set in memory.

**Changelog**

* **v1.0**: first release.
