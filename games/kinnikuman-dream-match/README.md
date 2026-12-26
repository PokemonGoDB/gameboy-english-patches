# Kinnikuman: The Dream Match (Game Boy) - AI English translation patch v1.0.2

**Kinnikuman: The Dream Match** (キン肉マン ザ・ドリームマッチ) is Yutaka's 1992 Game Boy wrestling fighter based on Yudetamago's manga and anime, released only in Japan. Pick Kinnikuman, Terryman, Robin Mask, Ramenman, Brocken Jr. or Warsman and fight through five bouts in rings around the world to become champion. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

The game was already almost entirely in English (menus, select screens, stage and round text, results). The patch translates the rest:

* **Fighter names** on the select, profile, bout and ending screens.
* **All seven special-move shouts** in the cut-in scenes, with the real move names: KINNIKU DRIVER, TEXAS CALF BRANDING, RED RAIN OF BERLIN, KOWLOON WALL DROP, ROBIN SPECIAL and PALO SPECIAL.
* **Title screen:** the subtitle is redrawn as THE DREAM MATCH in the original's slanted style, and the copyright line credits YUDETAMAGO. The キン肉マン logo itself is the series' official logo and is kept.
* The original's typo CHALLANGE on the YOU WIN screen is corrected to CHALLENGE.

**Names**

The series' English names, as in Netflix's *Kinnikuman: Perfect Origin Arc* and the fan standard: Kinnikuman, Terryman, Brocken Jr., Ramenman, Robin Mask, Warsman. Names on the select, profile and bout screens use narrow letters of the same height, because those fields are only six or seven letters wide.

**Secrets**

* No debug menu, sound test or cheat code was found.
* Unused leftovers in the ROM, never shown in play and already in English: a hex-digit debug value display, a placeholder TITLE screen, and an earlier "CONGRATURATION!! YOU ARE BEST FIGHTER" win screen.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking. The game stores its maps, font and title as compressed graphics; the patch decodes them with the game's own codec, draws the new names and subtitle, re-encodes them and moves them into free space.
* The translation was drafted by one Claude pass and checked by an independent Claude reviewer against the Japanese and the screens. Its findings were fixed.
* On screen: all seven shouts and all six endings were captured in the emulator (PyBoy), along with the title, menus, select, profile and bout screens.
* The judgement calls (the subtitle, the narrow name letters, two shout wordings, the typo fix) were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.2**: fixes the special-move shouts being cut off ("CALF BRANDIN") and then reappearing under the defender's portrait when a move was blocked. Shouts now type twice as fast, so they also finish sooner when a move lands.
* **v1.0.1**: fixes the attract demo. In v1.0, leaving the title screen idle turned the screen white after the first demo fight until Start was pressed.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Mode menu

   ![Mode menu](images/02-menu.png)

3. Player select

   ![Player select](images/03-select.png)

4. Fighter profile

   ![Fighter profile](images/04-profile.png)

5. Bout screen

   ![Bout screen](images/05-bout.png)

6. Kinnikuman's special move

   ![Kinnikuman's special move](images/06-shout-kinnikuman.png)

7. Terryman's special move

   ![Terryman's special move](images/07-shout-terryman.png)

8. Brocken Jr.'s special move

   ![Brocken Jr.'s special move](images/08-shout-brocken.png)

9. Ramenman's special move

   ![Ramenman's special move](images/09-shout-ramenman.png)

10. Robin Mask's special move

   ![Robin Mask's special move](images/10-shout-robin.png)

11. Warsman's special move

   ![Warsman's special move](images/11-shout-warsman.png)

12. Counter shout

   ![Counter shout](images/12-shout-counter.png)

13. YOU WIN screen

   ![YOU WIN screen](images/13-you-win.png)

14. Kinnikuman's ending

   ![Kinnikuman's ending](images/14-ending-kinnikuman.png)

15. Warsman's ending

   ![Warsman's ending](images/15-ending-warsman.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Kinnikuman - The Dream Match (Japan)" (CRC32 48C2CD38, SHA-1 cc55e811024f60c0097efdff5962d85830626ab0) with Floating IPS, beat or ROM Patcher JS: `kinnikuman-dream-match-en-1.0.2.bps`. The result should be CRC32 8656874F (SHA-1 9cb1756d79108caf9bab387521847d1c12ea197c). Apply it to the original Japanese ROM, not to a ROM already patched with an earlier version.

The ROM keeps its size (128 KB). It's a Game Boy game, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `kinnikuman-dream-match-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/kinnikuman-dream-match-v1.0.2).

**Known issues**

* Not tested on real hardware.
* Not played through by hand. The screens were captured in emulators, with the endings and many others reached by jumping to them in a test setup. If you find leftover Japanese or anything broken, please tell me where it happened.
* 2P VS MODE needs two Game Boys and a link cable. It was checked with two linked emulators; sound in 2P was not checked.

**Technical notes (for the curious)**

* Graphics and tile maps use one block codec (loader at 00:2CEB, resource table at 06:4006): zero blocks, masked literals, masked literals with a row-delta or byte-delta XOR, and raw blocks. The patch's decoder reproduces all 88 resources exactly.
* The katakana tiles of the game font hold the narrow name lettering; the shout text is repointed into free space and its window moved two columns left for 16-letter lines.
* The patched ROM's header and global checksums are updated.
