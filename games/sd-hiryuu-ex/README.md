# SD Hiryuu no Ken EX (Game Boy Color) - AI English translation patch v1.2

**SD Hiryuu no Ken EX** (SD飛龍の拳EX) is Culture Brain's 1999 Game Boy Color fighting game, released only in Japan. It's a super-deformed entry in the series released in English as Flying Dragon. Nineteen fighters meet in a story circuit, team battles, survival and perfect challenges, and two-player versus over the link cable, with an Attack & Defence mode where the two sides take turns. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** FLYING DRAGON, the series' official English name, redrawn in the original logo's colours and shape. The Super Game Boy border has a matching logo.
* **All dialogue:** the opponent quotes for every matchup, the team battle quotes, every ending and the epilogue, in a new proportional font.
* **Menus and results:** the mode menus, the CHAMPION plate, the WINS counters, the two-player W and L counts and the staff roll.
* Character names, the fight HUD and the round calls were already in English and are unchanged.

**Names**

The game's own spellings are kept for the fighters (RYUHI, SUZAKU, RYUMAOU and so on), with "Dragon Warriors" as in the official releases. Names with no official English form are Yuuka Kurenai (and her Kurenai style), Lord Kendara and Heavenly King Tiha.

**Secrets**

* Hold Down, A and B on the title screen and press Start: every match is then decided by a single round instead of best of three.
* In a two-player Attack & Defence match, player 1 can choose who attacks first on the NEXT BATTLE! screen: hold Select + Up (player 1 attacks) or Select + Down (player 2 attacks), then press A.
* The ROM has an unused message saying the title screen code unlocks Ryumaou. The game never shows it, and Ryumaou can already be picked on the character select (the portrait at the top). The message is translated anyway.
* No debug menu or sound test was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking: the dialogue is pre-rendered with a proportional font and drawn through the game's own typewriter, so text speed and page waits behave as before.
* An independent Claude reviewer read the English against the Japanese; its findings were fixed.
* On screen: the circuit, team and survival routes were played by script in an emulator (PyBoy) in Japanese and English, the versus modes were played on two linked emulators (SameBoy), and the Super Game Boy border was checked in mGBA. Automatic text recognition and template matching on the route screenshots found no Japanese left.
* The judgement calls (the logos and the names) were shown with screenshots and decided by hand. The title artwork was drawn by OpenAI's Codex from the original.

**Images** (Japanese on the left or top, English on the right or bottom)

1. Title screen

   ![Title screen](images/01-title.png)

2. Versus mode menu

   ![Versus mode menu](images/02-menu.png)

3. Circuit: the next challenger

   ![Circuit: the next challenger](images/03-challenger.png)

4. Team battle

   ![Team battle](images/04-team.png)

5. Survival result

   ![Survival result](images/05-result.png)

6. Champion screen

   ![Champion screen](images/06-champion.png)

7. The final boss is beaten

   ![The final boss is beaten](images/07-ending.png)

8. Super Game Boy border

   ![Super Game Boy border](images/08-sgb-border.png)

**How to patch**

Apply the BPS file to the Japanese ROM "SD Hiryuu no Ken EX (Japan)" (CRC32 365BF43F, SHA-1 bed7b913a395ae4b62eac39ff8d6b3093529ed45) with Floating IPS, beat or ROM Patcher JS: `sd-hiryuu-ex-en-1.2.bps`. The result should be CRC32 D804DD7E (SHA-1 1c756bd055c634372ab751d1fe930f5a20a61e16).

The ROM keeps its size (1 MB). It's a Game Boy Color game that also runs on the original Game Boy and Super Game Boy, so keep the .gbc extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `sd-hiryuu-ex-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/sd-hiryuu-ex-v1.2).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* The story fights were reached by script with a test setup that keeps the opponent's health low.
* The Japanese signs painted on the dojo stage's background are left as they are, as scenery.

**Changelog**

* **v1.2**: Some opponent quotes, team battle quotes and endings had English on a last page that moved on by itself before it could be comfortably read. That page now holds only what the Japanese last page holds, and everything else waits for a button. This changes 21 opponent quotes, 30 team quotes and 5 endings. The two-player result screen now reads W and L after the win and loss counts, which were still in Japanese.
* **v1.1**: Uruka's ending no longer calls Uruka "she".
* **v1.0**: first release.

**Technical notes (for the curious)**

* The dialogue is pre-rendered at build time into 1bpp strips stored in the ROM's empty banks, and a small loader in bank 0 copies one page at a time into the unused kana tile slots.
* The Super Game Boy border reuses one tile in two places; the patch moves the second to an unused blank tile so the new lettering fits.
* The patched ROM's header and global checksums are updated.
