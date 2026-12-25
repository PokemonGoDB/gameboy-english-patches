# SD Hiryuu no Ken Gaiden (Game Boy) - AI English translation patch v1.2

**SD Hiryuu no Ken Gaiden** (SD飛龍の拳外伝) is Culture Brain's 1995 Game Boy fighting game, released only in Japan, with Super Game Boy support. It's a super-deformed entry in the series released in English as Flying Dragon. Fifteen fighters take on a story mode, and two players can fight over the link cable. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** FLYING DRAGON GAIDEN, using the series' official English name, redrawn in the original logo's style. The Super Game Boy border has a matching logo.
* **All dialogue:** the opponent quotes for every matchup and every ending, in a new proportional font.
* **Menus and credits:** the main menu and the staff roll. The two-player result screen shows W and L after the counts.
* Character names, the option screen, the fight HUD and the round calls were already in English and are unchanged.

**Names**

The game's own spellings are kept for the fighters (RYUHI, SUZAKU, URUKA and so on), with "Dragon Warriors" as in the official releases. Names match the SD Hiryuu no Ken EX patch. The one professor, unnamed in Japanese, is called Dr. Clark.

**Secrets**

* No cheat code, debug menu, sound test or unused text was found. The title screen code from SD Hiryuu no Ken EX does nothing here; one-round matches are an ordinary OPTION setting.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking: the dialogue is pre-rendered with a proportional font and drawn through the game's own message window.
* An independent Claude reviewer read the English against the Japanese; its findings were fixed.
* On screen: the story mode was played by script in an emulator (PyBoy) in Japanese and English, the versus mode was played on two linked emulators (SameBoy), and the Super Game Boy border was checked in mGBA. Automatic text recognition and template matching on those screenshots found no Japanese text left.
* The judgement calls (the logos and the name) were shown with screenshots and decided by hand. The title artwork was drawn by OpenAI's Codex from the original.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-menu.png)

3. The next challenger

   ![The next challenger](images/03-challenger.png)

4. An old friend

   ![An old friend](images/04-rival.png)

5. The final battle is won

   ![The final battle is won](images/05-ending.png)

6. The closing screen

   ![The closing screen](images/06-end.png)

7. Super Game Boy border

   ![Super Game Boy border](images/07-sgb-border.png)

**How to patch**

Apply the BPS file to the Japanese ROM "SD Hiryuu no Ken Gaiden (Japan)" (CRC32 C4D09768, SHA-1 e62b70188b146b82196f09720e99c7dd6f03036f) with Floating IPS, beat or ROM Patcher JS: `sd-hiryuu-gaiden-en-1.2.bps`. The result should be CRC32 30DCDFC0 (SHA-1 70604c1789ec2a995a079dfb13569d242fec32c7).

The ROM keeps its size (512 KB). It's an original Game Boy game with Super Game Boy support, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `sd-hiryuu-gaiden-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/sd-hiryuu-gaiden-v1.2).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* The story fights were reached by script with a test setup that keeps the opponent's health low.
* The Japanese signs painted on the dojo stage's background are left as they are, as scenery.

**Changelog**

* **v1.2**: Some opponent quotes had English on a last page that moved on by itself before it could be comfortably read. That page now holds only what the Japanese last page holds, and everything else waits for a button. This changes 11 quotes; their wording is the same. The two-player result screen now reads W and L after the win and loss counts, which were still in Japanese.
* **v1.1**: Wiler's ending now says "He got away" instead of "It got away", as in the Gaiden 2 patch.
* **v1.0**: first release.

**Technical notes (for the curious)**

* The dialogue is pre-rendered at build time into 1bpp strips stored in the ROM's empty bank space, and a small loader in bank 0 copies one page at a time into the unused kana tile slots.
* The patched ROM's header and global checksums are updated.
