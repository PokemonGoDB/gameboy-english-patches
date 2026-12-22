# Nekketsu Koukou Dodgeball-bu (Game Boy) - AI English translation patch v1.0

**Nekketsu Koukou Dodgeball-bu - Kyouteki! Dodge Soldier no Maki** (熱血高校ドッジボール部 強敵！闘球戦士の巻) is Technos Japan's 1991 dodgeball game in the Kunio-kun series, released only in Japan. Kunio's team is lured into a specially built dome and has to beat six teams to get out. There is also versus play over the link cable and a free-for-all mode. We found no earlier English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title screen and menu logo:** redrawn in English after the originals.
* **Story:** the opening, the breaks between stages and the ending, in a new proportional font.
* **Menus:** the main menu, team and player pick, positions, stage cards, team and player names and the staff roll.
* **Pictures:** the shouts in the story art, the ninjas' parting words and the signs and graffiti on two courts.

**Names**

Romanised Japanese names, the ones English-speaking Kunio-kun fans use (Kunio, Nekketsu High), not the River City names.

**Secrets**

* On the main menu, pick 1 Player and press A+START. Losing a match then moves you on to the next stage.
* Clear stage 6 on Normal or Hard without losing a player, and the team captains come back one at a time for a second run.
* A+B+SELECT+START resets the game.
* No debug menu or sound test was found. The ROM has one unused graphic, an earlier layout of the logo.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* Independent Claude reviewers read the English against the Japanese and tested the finished patch; their findings were fixed.
* On screen: the routes were played by script in emulators (PyBoy and SameBoy), and the link modes were played on two linked emulators.
* The judgement calls (the logos, names and signs) were shown with screenshots and decided by hand. The title artwork was drawn by OpenAI's Codex from the original.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-menu.png)

3. Story

   ![Story](images/03-story.png)

4. Stage card

   ![Stage card](images/04-stage.png)

5. Positions

   ![Positions](images/05-positions.png)

6. Shouts

   ![Shouts](images/06-shout.png)

7. Court sign

   ![Court sign](images/07-sign.png)

8. The ninjas' goodbye

   ![Ninja goodbye](images/08-ninja.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Nekketsu Koukou Dodgeball-bu - Kyouteki! Dodge Soldier no Maki (Japan)" (CRC32 7EAF671A, SHA-1 4ad83d6edc948cae10221b7aaf8fd8b999d4b489) with Floating IPS, beat or ROM Patcher JS: `nekketsu-dodgeball-en-v1.0.bps`. The result should be CRC32 4E8D7174 (SHA-1 e11cc01ff38d51a5570885d88389034915054b9e).

The ROM grows from 128 KB to 256 KB. It runs on the original Game Boy, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `nekketsu-dodgeball-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nekketsu-dodgeball-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Later stages and the ending were reached by script with match results set in memory.
* It hasn't been tested on real hardware.

**Changelog**

* **v1.0**: first release.

**Technical notes (for the curious)**

* The story pages are pre-rendered at build time and stored in the new banks.
* Stage cards, position lists and the staff roll are drawn by hooks in the game's own code.
* The patched ROM's header and global checksums are updated.
