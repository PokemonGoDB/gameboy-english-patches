# Nekketsu! Beach Volley Da yo Kunio-kun (Game Boy) - AI English translation patch v1.0

**Nekketsu! Beach Volley Da yo Kunio-kun** (熱血！ビーチバレーだよ くにおくん) is Technos Japan's 1994 beach volleyball game in the Kunio-kun series, released only in Japan. Pick one of eight teams, stock up on items and play through the story, or play head to head over the link cable. We found no earlier English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** redrawn in English after the original.
* **Story:** all the openings and endings, in a new proportional font.
* **Menus:** the title menu, password box, versus setup, item lists and stage names.
* **Pictures:** the team name plates, lettering in the story art, the signs on two courts, the staff roll and the end card.
* The Tengu court's hanging 天狗 board is left in Japanese, as scenery.

**Names**

Romanised Japanese names, the ones English-speaking Kunio-kun fans use (Kunio, Riki, Nekketsu High), not the River City names.

**Secrets**

* OPTION > SOUND is a sound test that plays the music and effects by number.
* Passwords are four hex digits, so passwords from the Japanese game work in the English one.
* No debug menu, cheat code or unused Japanese screen was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* Independent Claude reviewers read the English against the Japanese and tested the finished patch; their findings were fixed.
* On screen: the routes were played by script in emulators (PyBoy, SameBoy and mGBA), and versus mode was played on two linked emulators.
* The judgement calls (the logo, names and signs) were shown with screenshots and decided by hand. The title artwork was drawn by OpenAI's Codex from the original.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-menu.png)

3. Team select

   ![Team select](images/03-team.png)

4. Story

   ![Story](images/04-story.png)

5. Item lists

   ![Item lists](images/05-items.png)

6. Team name plates

   ![Team name plates](images/06-teams.png)

7. Court signs

   ![Court signs](images/07-sign.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Nekketsu! Beach Volley da yo - Kunio-kun (Japan)" (CRC32 ABFB84DF, SHA-1 d3ad43c40c21d9825b4879dbf28ca58835da658a) with Floating IPS, beat or ROM Patcher JS: `beach-volley-en-v1.0.bps`. The result should be CRC32 0093A06E (SHA-1 b1285c7adad98d0aab0411f4e18bddc8a5cfe20c).

The ROM grows from 256 KB to 512 KB. It runs on the original Game Boy and Super Game Boy, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `beach-volley-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/beach-volley-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. The endings were reached by script with the match scores set in memory.
* It hasn't been tested on real hardware.

**Changelog**

* **v1.0**: first release.

**Technical notes (for the curious)**

* The story pages are pre-rendered at build time and stored in the new banks.
* The team name plates were widened from four tiles to six and are loaded on demand.
* The patched ROM's header and global checksums are updated.
