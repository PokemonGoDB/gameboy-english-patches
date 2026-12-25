# Super Chinese Fighter GB (Game Boy) - AI English translation patch v1.1

**Super Chinese Fighter GB** (スーパーチャイニーズファイターGB) is Culture Brain's 1996 one-on-one fighting game for the Game Boy, released only in Japan. You pick Jack, Ryu or one of ten rivals, choose three of five special moves, and fight through the circuit to your character's ending. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Move names:** all 60 (12 characters, 5 moves each), shown on the move-select screen. Each name fits two lines of six letters, so many are abbreviated (BLAST FIST, KABOOM BLOW, GALE BOLT).
* **Command glyphs:** the four kanji in the command lists are now letters: **N** = close range (near), **J** = jump / in the air, **+** = hold (as in "while guarding"), **R** = rapid press (mash the button). Arrows and A/B are unchanged.
* **Super moves:** the "C" tile after a super move's name is kept.
* **Endings:** all 12 characters' endings, with their speaker tags.
* **Staff roll:** all nine screens. Nicknames are romanized, except the two word jokes, which are translated: DOODLING TAKUCHAN and CATS IN HEAT.
* **Roulette:** the "DORE GA DERUKANA?" line now reads "WHICH WILL IT BE?".
* **VS results:** the win and loss counts under the VS result screen.
* **Graphics:** GENZIRO's ending curtain (ODEN), the title logo redrawn as SUPER CHINESE FIGHTER GB, the mode menu (CIRCUIT / VS / OPTION), "Continue?", the game-over "SIGH", the MISS roulette icon, the "(C) CULTURE BRAIN" line, and the Super Game Boy border logos.
* Already in English in the original and left alone: the character names, the player select, the options screen, the round and battle banners and most other menus.

**Names**

The English names in the ROM are kept as they are: Jack, Ryu, Syuba, Kamanchyai, Astro Joe, Gofire, Donchyu, Poi, Bokuchin, Genziro, Linlin and Kyon2. Gingara-Mao uses the fan spelling (the game's font has no macron). Don Chuka is spelled that way in the text.

**Secrets**

* **Five moves:** on the title screen, hold **Down + A** and press **Start**. On the move-select screen you then equip all 5 moves instead of 3.
* No debug menu or sound test was found (the whole ROM was searched for button combinations and unused text).

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking. The text is in two tile encodings over the game's kana font; the patch swaps in a Latin font drawn to match, re-packs the endings and staff roll into free space and redraws the graphics that held Japanese.
* The translation was drafted, then reviewed by separate Claude passes against the Japanese.
* On screen: the move select of all 12 characters, every ending, the staff roll, the menus, roulette, continue and game over were captured in the emulator (PyBoy) on both the Japanese and the English ROM and compared screen by screen. A runtime scan found no Japanese text left on those screens.
* For 1.1, scripted runs went through all 12 circuits to their endings on both ROMs, VS matches to the result screen (link cable and Super Game Boy), and scans of the captured screens for leftover Japanese (text recognition and picture matching).
* The judgement calls (move-name wording, command letters, the staff-roll jokes, the logo) were decided by hand.

**Changelog**

* **v1.1**: fixes the VS result screen, where the win and loss line was garbled and CONTINUE read "ONTINUE". The curtain in GENZIRO's ending, still in Japanese in 1.0, now reads ODEN.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Mode menu

   ![Mode menu](images/02-mode-menu.png)

3. Move select: Jack

   ![Move select: Jack](images/03-moves-jack.png)

4. Move select: Jack's super move

   ![Move select: Jack's super move](images/04-moves-jack-super.png)

5. Move select: Ryu

   ![Move select: Ryu](images/05-moves-ryu.png)

6. Move select: Poi's super move

   ![Move select: Poi's super move](images/06-moves-poi-super.png)

7. Ryu's ending

   ![Ryu's ending](images/07-ending-ryu.png)

8. Staff roll: DOODLING TAKUCHAN

   ![Staff roll: DOODLING TAKUCHAN](images/08-staff-doodling-takuchan.png)

9. Staff roll: CATS IN HEAT

   ![Staff roll: CATS IN HEAT](images/09-staff-cats-in-heat.png)

10. Copyright screen

   ![Copyright screen](images/10-copyright.png)

11. Continue

   ![Continue](images/11-continue.png)

12. Game over

   ![Game over](images/12-game-over.png)

13. Roulette

   ![Roulette](images/13-roulette.png)

14. Super Game Boy border

   ![Super Game Boy border](images/14-sgb-border.png)

15. VS result

   ![VS result](images/15-vs-result.png)

16. GENZIRO's ending

   ![GENZIRO's ending](images/16-ending-genziro.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Super Chinese Fighter GB (Japan) (SGB Enhanced)" (CRC32 B526A116, SHA-1 081a6f607c4a07fc0bab2f86cf0d1adff1173239) with Floating IPS, beat or ROM Patcher JS: `super-chinese-fighter-gb-en-1.1.bps`. The result should be CRC32 87026C91 (SHA-1 6536954a163ee0843cc8bdaf8453b38a5599a1a7). Apply it to the original Japanese ROM, not to a ROM already patched with 1.0.

The ROM keeps its size (1 MB). It's a Game Boy game (Super Game Boy enhanced), so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `super-chinese-fighter-gb-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/super-chinese-fighter-gb-v1.1).

**Known issues**

* Not tested on real hardware.
* Not played through by hand. The screens were captured in an emulator and the endings were reached by script. If you find leftover Japanese or anything broken, please tell me where it happened.
* VS mode works with a link cable between two Game Boys, or on a Super Game Boy with two controllers. Both were played to the result screen in an emulator (two linked emulated Game Boys; a simulated second controller).
* Move names are abbreviated to fit their 2 x 6 tile boxes.
* The Super Game Boy border was seen in an emulator's Super Game Boy mode, not on a real Super Game Boy.

**Technical notes (for the curious)**

* Move names use one byte encoding (tile = 0x80 + font index) and endings and the staff roll another (tile = font index); both read the same kana font, which the patch replaces with Latin letters.
* Endings are re-packed from 0x2250E with the pointer table at 0x224F6 rewritten. The staff roll stays in place if it fits, otherwise it follows the endings.
* The game's own tile data is re-encoded for the redrawn logo, menus and border; tile sets shared with other screens aren't changed.
* The patched ROM's header and global checksums are updated.
