# Jinsei Game Densetsu (Game Boy) - AI English translation patch v1.0.1

**Jinsei Game Densetsu** (人生ゲーム伝説, "The Game of Life Legend") is Takara's 1991 fantasy take on The Game of Life for the Game Boy, released only in Japan. Up to four players spin their way around a board as adventurers, train for a job, duel monsters, gamble and pick up pupils and debts on the way to the castle. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the board events,** shops, training school, duels, casino games, the king's verdicts and the credits.
* **Name entry** in English letters, and a new variable-width font for messages.
* **All menus, classes, kingdoms and the status page.**
* **The title logo,** redrawn in English after the carved stone original.

**Secrets**

* No debug menu, cheat code or sound test was found.
* One unused line ("Under construction") is in the game and is translated.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM. The patch adds a variable-width text renderer and moves the text into new space.
* The title logo was redrawn with OpenAI's Codex, asked to stay close to the Japanese logo.
* Independent Claude reviewers checked the translation and the screens against the Japanese, and their findings were fixed.
* The judgement calls (names and the logo) were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.1**: on the second name page Down now moves one row at a time and the doubled "-" is gone, the "next page" arrow follows the text instead of sitting alone on the third line, the credits are centred, and a line at the King's gate is no longer cut off by the EVEN / ODD window.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry

   ![Name entry](images/02-name-entry.png)

3. A board event

   ![Board event](images/03-event.png)

4. Training school

   ![Training school](images/04-classes.png)

5. Status page

   ![Status page](images/05-status.png)

6. Monster duel

   ![Monster duel](images/06-duel.png)

7. Medicine seller

   ![Medicine seller](images/07-medicine.png)

8. The king

   ![The king](images/08-king.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Jinsei Game Densetsu (Japan), CRC32 `590F4AFC`, SHA-1 `106f9671e52d15dd06d614d87b4d690ab95d4131`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `26FF20BD` (SHA-1 `8e71056bc7f5155050f2c68ca8fcd6b8c1af66a6`).
3. Keep the `.gb` extension. The patched ROM is 256 KB (the original is 128 KB).

**Download:** `jinsei-game-densetsu-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/jinsei-game-densetsu-v1.0.1).

**Known issues**

* It hasn't been played start to finish by a person. It was played by automated input to both endings, and the remaining messages were shown on screen by forcing them in the emulator.
* It hasn't been tried on real hardware, and two-player and four-player link play weren't tested.
* The slot machine and card flip were reached in play but not checked screen by screen.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
