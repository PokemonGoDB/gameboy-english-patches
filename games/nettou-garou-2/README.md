# Nettou Garou Densetsu 2: Aratanaru Tatakai (Game Boy) - AI English translation patch v1.2

**Nettou Garou Densetsu 2: Aratanaru Tatakai** (熱闘餓狼伝説2 あらたなるたたかい) is Takara's 1994 Game Boy version of SNK's **Fatal Fury 2**, released only in Japan. You fight through the King of Fighters tournament as Terry, Andy, Joe, Kim, Big Bear, Jubei, Cheng or Mai, then take on Billy, Axel, Laurence and Wolfgang Krauser. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

[Download the v1.2 BPS patch](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nettou-garou-2-v1.2) and apply it to the original Japanese game.

## What changed in v1.2

Ten fighters now shout in English after winning a round. Terry and Billy keep their original “O·K!” Terry’s thrown cap no longer covers his name in the ending.

The opening caption now scrolls fully off screen, including the three dots after “returned,” even when it replays after Story.

Quotes and endings are centered with a clear pixel row between lines. All six two-line move names now have a clear row above the letters. This update also translates the sign in Joe’s ending, the Super Game Boy border and an unused title screen. The hidden name-entry screen now lets you edit the first initial.

## What's translated

* **Title logo:** redrawn as FATAL FURY 2 in the original's lettering style, with the subtitle "-THE NEW BATTLE-".
* **Intro:** the scrolling caption "Once more, the legends have returned...".
* **Story mode:** all 24 CHALLENGER and WINNER quotes, Krauser's three-page cutscene before the final fight, all 12 two-page endings, and the Congratulation page with its boss-unlock hint.
* **Fights:** all 36 special-move and taunt popups, using SNK's official English move names (POWER WAVE, ZAN'EI KEN, HURRICANE UPPER, KACHO SEN, KAISER WAVE and so on). The six longest names are on two smaller lines.
* **Hidden debug menu:** its two romanized-Japanese entries now read NO TIME OUT and INVINCIBLE.
* Already in English in the original and left alone: the menus, character select, round results, option screen and staff roll.

**Names**

SNK's official English Fatal Fury 2 names: Terry Bogard, Andy Bogard, Joe Higashi, Kim Kaphwan, Big Bear, Jubei Yamada, Cheng Sinzan, Mai Shiranui, Billy Kane, Axel Hawk, Laurence Blood, Wolfgang Krauser, and Richard Meyer.

## Secrets and hidden screens

- Press SELECT three times on the TAKARA screen to unlock Billy, Axel, Laurence and Krauser for PLAYER SELECT.
- To open SOUND TEST, highlight STORY MODE or VS MODE, hold SELECT and press START.

Use one Game Genie code at a time. For BEST PLAYERS and NAME ENTRY, select **Game Boy** mode before starting. Both screens stayed black in mGBA’s Super Game Boy mode.

| Code | How to use it |
|---|---|
| `00D-83A-D5A` | Hold a direction while resetting to open DEBUG! The options include a CPU meter, infinite time, invincibility, pausing on each hit and CPU vs CPU. Two rows are blank in the original. |
| `F5D-3BA-A2D` | Choose the unfinished BATTLE ROYAL mode from the main menu. |
| `3F2-B3D-A2F` | Enable before boot to see BEST PLAYERS briefly before the intro. |
| `452-B3D-A2F` | Run the NAME ENTRY score check at boot. This code alone skips the editor on a fresh start. |

**To try NAME ENTRY**, enable Game Genie `452-B3D-A2F` and GameShark `015021D0` together before booting in Game Boy mode. The editor needs at least 20,000 points when it checks the score. The GameShark code supplies 20,480 for fifth place. Up and Down change a letter, Left and Right move the cursor, and A advances or confirms. Turn off both codes and restart for normal play. Rankings disappear on power-off.

The cartridge also contains an unused Jubei challenge, an alternate title screen and five unused result labels. These have no known button code.

Thanks to [TCRF](https://tcrf.net/Nettou_Garou_Densetsu_2) for documenting the Game Genie codes.

## How the patch was made

* Claude developed the original patch. The game stores its text boxes, font, popups and title as compressed graphics and tile maps. The patch re-encodes them with the game's own codec, adds a lowercase font drawn to match the game's capitals, and moves the text that no longer fits into free space.
* The translation was drafted, then reviewed by separate Claude passes, and an independent Claude reviewer checked every line and screen against the Japanese. Its findings were fixed.
* On screen: every quote, ending and the Congratulation page were captured in the emulator (PyBoy), along with the intro, title, menus, popups in real fights and the debug menu.
* The judgement calls (the logo, the move names, the two-line popups, the tone of the quotes) were shown with screenshots and decided by hand. The final touch-up of the logo's "2" was done with Codex.

* Codex prepared the v1.2 fixes. A separate Codex review checked the English and layout of 369 paired screens. The project owner approved the new Super Game Boy border.

## Changelog

* **v1.2** translates the remaining victory shouts, Joe’s sign, the border and an unused title. It fixes Terry’s ending, caption playback, text spacing and the hidden initials editor.

* **v1.1**: Krauser's cutscene before the final fight is now in English (thanks to the player who reported it), along with one extra Jubei CHALLENGER screen found while checking for others.
* **v1.0**: first release.

## Screenshots

The original is on the left and English is on the right.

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

14. Mai’s round win and all 12 fighters’ victory bubbles

    ![Mai wins a round](images/14-mai.png)
    ![Victory bubbles for all 12 fighters](images/14-victories.png)

15. Joe’s ending sign

    ![Joe’s BIG WIN sign](images/15-joe.png)

16. Super Game Boy border

    ![Super Game Boy title and border](images/16-sgb.png)

## How to patch

Apply the BPS file to the Japanese ROM "Nettou Garou Densetsu 2 - Aratanaru Tatakai (Japan) (SGB Enhanced)" (CRC32 AA98687F, SHA-1 74b1e1b53235eb356ae1ef4bce940873a96bd076) with Floating IPS, beat or ROM Patcher JS: `nettou-garou-2-en-1.2.bps`. The result should be CRC32 E3349866 (SHA-1 ba65bd332c49adbed5eb85c44ba71f6efe8c4858).

The ROM keeps its size (512 KB). It's a Game Boy game (Super Game Boy enhanced), so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `nettou-garou-2-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nettou-garou-2-v1.2).

## Testing

The scripted Story run used button inputs alone to clear Easy with Terry. Additional emulator runs covered all 12 fighters’ endings on Easy and Normal with assistance, cable matches, the Super Game Boy border and hidden screens. Some unused screens required emulator overrides.

Not tested on real hardware.
Not played through by hand.

**Technical notes (for the curious)**

* The game's graphics and tile maps use one block codec (decoder at 00:0FCC): each block is zero-filled, masked literals, masked literals with a 2bpp row-delta XOR, or raw. The patch's encoder reproduces the original data byte for byte before changing it.
* The game switches banks only through $2100, so everything stays in the cartridge's 512 KB. Relocated text maps, ending pages and the Congratulation page get their pointer and bank bytes patched.
* Krauser's cutscene has its own table (1D:603D) and loads a second copy of the font from 10:4AB9, which v1.1 patches too.
* The patched ROM's header and global checksums are updated.
