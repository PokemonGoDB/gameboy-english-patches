# Nettou Garou Densetsu 2: Aratanaru Tatakai (Game Boy) - AI English translation patch v1.1

**Nettou Garou Densetsu 2: Aratanaru Tatakai** (熱闘餓狼伝説2 あらたなるたたかい) is Takara's 1994 Game Boy version of SNK's **Fatal Fury 2**, released only in Japan. You fight through the King of Fighters tournament as Terry, Andy, Joe, Kim, Big Bear, Jubei, Cheng or Mai, then take on Billy, Axel, Laurence and Wolfgang Krauser. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** redrawn as FATAL FURY 2 in the original's lettering style, with the subtitle "-THE NEW BATTLE-".
* **Intro:** the scrolling caption "Once more, the legends have returned...".
* **Story mode:** all 24 CHALLENGER and WINNER quotes, Krauser's three-page cutscene before the final fight, all 12 two-page endings, and the Congratulation page with its boss-unlock hint.
* **Fights:** all 36 special-move and taunt popups, using SNK's official English move names (POWER WAVE, ZAN'EI KEN, HURRICANE UPPER, KACHO SEN, KAISER WAVE and so on). The six longest names are on two smaller lines.
* **Hidden debug menu:** its two romanized-Japanese entries now read NO TIME OUT and INVINCIBLE.
* Already in English in the original and left alone: the menus, character select, round text, option screen and staff roll.

**Names**

SNK's official English Fatal Fury 2 names: Terry Bogard, Andy Bogard, Joe Higashi, Kim Kaphwan, Big Bear, Jubei Yamada, Cheng Sinzan, Mai Shiranui, Billy Kane, Axel Hawk, Laurence Blood, Wolfgang Krauser, and Richard Meyer.

**Secrets**

* **Bosses:** press SELECT three times on the TAKARA screen to unlock Billy, Axel, Laurence and Krauser.
* **Sound test:** on the main menu, highlight STORY MODE or VS MODE, hold SELECT and press START.
* **Debug menu:** Game Genie `00D-83A-D5A`, then hold any D-pad button while resetting. It offers a CPU meter, an infinite timer, invincibility, a pause on every hit and CPU vs CPU.
* **Unfinished extras:** Game Genie `F5D-3BA-A2D` adds a BATTLE ROYAL mode; `3F2-B3D-A2F` shows an unused BEST PLAYERS ranking; `452-B3D-A2F` shows an unused NAME ENTRY screen. These were already in English.
* **Unused content:** an extra Jubei CHALLENGER line that the game never shows (translated anyway), and a second, Japanese title screen in bank 10 that no code loads (left as is).
* The Game Genie codes work on the patched ROM too. Credit to [TCRF](https://tcrf.net/Nettou_Garou_Densetsu_2) for documenting them.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking. The game stores its text boxes, font, popups and title as compressed graphics and tile maps. The patch re-encodes them with the game's own codec, adds a lowercase font drawn to match the game's capitals, and moves the text that no longer fits into free space.
* The translation was drafted, then reviewed by separate Claude passes, and an independent Claude reviewer checked every line and screen against the Japanese. Its findings were fixed.
* On screen: every quote, ending and the Congratulation page were captured in the emulator (PyBoy), along with the intro, title, menus, popups in real fights and the debug menu.
* The judgement calls (the logo, the move names, the two-line popups, the tone of the quotes) were shown with screenshots and decided by hand. The final touch-up of the logo's "2" was done with Codex.

**Changelog**

* **v1.1**: Krauser's cutscene before the final fight is now in English (thanks to the player who reported it), along with one extra Jubei CHALLENGER screen found while checking for others.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Intro caption

   ![Intro caption](images/02-intro.png)

3. Main menu (already in English)

   ![Main menu](images/03-menu.png)

4. Challenger: Terry

   ![Challenger: Terry](images/04-challenger-terry.png)

5. Winner: Kim

   ![Winner: Kim](images/05-winner-kim.png)

6. Winner: Cheng

   ![Winner: Cheng](images/06-winner-cheng.png)

7. Terry's ending, page 1

   ![Terry's ending, page 1](images/07-ending-terry-1.png)

8. Terry's ending, page 2

   ![Terry's ending, page 2](images/08-ending-terry-2.png)

9. Krauser's ending, page 2

   ![Krauser's ending, page 2](images/09-ending-krauser-2.png)

10. Congratulation page with the boss hint

   ![Congratulation page](images/10-congratulation.png)

11. All 36 move-name popups

   ![All move-name popups](images/11-move-popups.png)

12. Hidden debug menu

   ![Hidden debug menu](images/12-debug-menu.png)

13. Krauser's cutscene before the final fight (pages 1 to 3)

   ![Krauser's cutscene, page 1](images/13-krauser-cutscene-1.png)
   ![Krauser's cutscene, page 2](images/13-krauser-cutscene-2.png)
   ![Krauser's cutscene, page 3](images/13-krauser-cutscene-3.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Nettou Garou Densetsu 2 - Aratanaru Tatakai (Japan) (SGB Enhanced)" (CRC32 AA98687F, SHA-1 74b1e1b53235eb356ae1ef4bce940873a96bd076) with Floating IPS, beat or ROM Patcher JS: `nettou-garou-2-en-1.1.bps`. The result should be CRC32 422163A0 (SHA-1 a85391bd22519728a1ea5e110c01a3d08f8c17f6).

The ROM keeps its size (512 KB). It's a Game Boy game (Super Game Boy enhanced), so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `nettou-garou-2-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nettou-garou-2-v1.1).

**Known issues**

* v1.0 missed Krauser's cutscene, which a player found on a full playthrough; v1.1 fixes it, and a scan of every compressed screen in the ROM found no other untranslated text box. Every text screen was captured in the emulator. If you find leftover Japanese or anything broken, please tell me where it happened.
* Six long move names (such as POWER GEYSER) use two lines of smaller capitals to fit their popups.
* Super Game Boy borders and palettes weren't checked.

**Technical notes (for the curious)**

* The game's graphics and tile maps use one block codec (decoder at 00:0FCC): each block is zero-filled, masked literals, masked literals with a 2bpp row-delta XOR, or raw. The patch's encoder reproduces the original data byte for byte before changing it.
* The game switches banks only through $2100, so everything stays in the cartridge's 512 KB. Relocated text maps, ending pages and the Congratulation page get their pointer and bank bytes patched.
* Krauser's cutscene has its own table (1D:603D) and loads a second copy of the font from 10:4AB9, which v1.1 patches too.
* The patched ROM's header and global checksums are updated.
