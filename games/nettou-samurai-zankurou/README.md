# Nettou Samurai Spirits: Zankurou Musouken (Game Boy) - AI English translation patch v1.2

**Nettou Samurai Spirits: Zankurou Musouken** (熱闘サムライスピリッツ 斬紅郎無双剣) is Takara's 1996 Game Boy version of SNK's **Samurai Shodown III**, released only in Japan. You pick one of ten swordsmen, fight a string of one-on-one duels, and finally face Jubei Yagyu and the demon Zankuro Minazuki. This is the first English patch for it. (The first Nettou Samurai Spirits was released in English as Samurai Shodown, so it needs no patch.)

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** all 12 openings, the scenes before Zankuro ("Fools who seek to destroy me!"), the 12 endings including Jubei and Zankuro, the Zankuro scenes, Kuroko's lines, and the CONTINUE / GAME OVER screen.
* **Secret tricks corner:** the Nakoruru and Rimururu pages with Jubei's and Zankuro's move lists and the three cheat codes.
* **Graphics:** the intro poem, the character select labels (SLASH / BUST and NOVICE / ADEPT / MASTER), the VS screen with its bout numbers, the READY / FIGHT! banners, the round result banners (IPPON!!, VICTORY!, PERFECT, DRAW, TIME UP), and the HUD readouts (N HIT, DMG).
* **Brush lettering:** the victory cards shown after you win a fight, Zankuro's brush lines and the big character beside his face, the speech bubble before the mirror match, the end card and its stamp, and the fans' flag in Ukyo's ending.
* **OPTION menu:** every item and value.
* The original Japanese title logos and the 怒 rage icon are unchanged.

**Names**

SNK's official English Samurai Shodown III names: Haohmaru, Shizumaru Hisame, Nakoruru, Rimururu, Genjuro Kibagami, Ukyo Tachibana, Basara, Galford, Hanzo Hattori, Amakusa, Jubei Yagyu, Zankuro Minazuki, Poppy, Mamahaha, Kuroko, and so on.

**Secrets**

Enter these on the TAKARA logo screen. Only one code works per visit to the logo, and it has to be the first thing you press there.

* **All Fighters Mode:** press SELECT three times. Jubei and Zankuro become selectable.
* **Demo Check Mode:** A, Up, B, Left, A, Down, B, Right. Pick a fighter and the game plays that fighter's opening and ending with no fights in between.
* **Super Game Boost Mode:** Up, Up, Up, A, Down, Down, Down, B. It only works on a Super Game Boy and switches to a faster speed.
* In **OPTION**, select Music, Sound FX or Voice, choose a number with Left or Right and press A to play it.
* **Script viewer (unused debug screen):** the game has a leftover message-test screen that nothing can reach. In a copy of the patched ROM, change the byte at file offset 0x13DA from 00 to 0B. After the logo you get a list of script numbers: Down goes to the next, Up to the previous, A plays it, START goes back to the logo. Use numbers 000 through 054 only. Higher numbers are empty or read past the script table.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking. The game's font and graphics are compressed with its own scheme; the patch decodes them, adds a variable-width English font, expands the ROM to 2 MB and relocates the scripts and the re-drawn graphics into the new space.
* The translation was drafted, then reviewed by separate Claude passes, and an independent Claude reviewer checked the text against the Japanese. Its findings were fixed.
* On screen: the openings, endings, Zankuro scenes, secret corner and CONTINUE page were captured in the emulator (PyBoy), along with the poem, select screens, VS screen, fight banners, HUD and the OPTION menu.
* The judgement calls were decided by hand: the level names (NOVICE / ADEPT / MASTER), the banners (READY / 1ST / FIGHT!, IPPON!! and the rest), the wording of the poem, the mode names, and the spelling of the move names (long vowels, "Weapon Flip move", "Shikuru").
* Codex made the v1.2 fixes. A separate Codex review compared the results with the Japanese game and v1.1.

**Changelog**

* **v1.2** Galford’s opening and Shizumaru’s ending now keep each passage on screen through the original pauses. New line breaks on eight other pages keep letters on adjacent lines from touching. In OPTION, the Hit Info value now lines up with Difficulty and Rage.
* **v1.1**: the 12 victory cards and five other drawn screens that v1.0 left in Japanese are now in English. Start again from the Japanese ROM when patching.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen (unchanged)

   ![Title screen](images/00-title.png)

2. Intro poem

   ![Intro poem](images/01-intro-poem.png)

3. Character select

   ![Character select](images/02-select.png)

4. Select screen with the level label

   ![Select screen with the level label](images/03-select-level.png)

5. VS screen, 1ST BOUT

   ![VS screen](images/04-vs-screen.png)

6. Fight start: READY

   ![READY](images/05-fight-ready.png)

7. Fight start: FIGHT!

   ![FIGHT!](images/06-fight-start.png)

8. Hit counter (different fights, so the scenes differ)

   ![Hit counter](images/07-hit-counter.png)

9. Round result: IPPON!!

   ![IPPON!!](images/08-result-ippon.png)

10. Round result: PERFECT

    ![PERFECT](images/09-result-perfect.png)

11. Haohmaru's opening

    ![Haohmaru's opening](images/10-opening-haohmaru.png)

12. A scene before Zankuro

    ![A scene before Zankuro](images/11-before-zankuro.png)

13. Haohmaru's ending

    ![Haohmaru's ending](images/12-ending-haohmaru.png)

14. OPTION menu

    ![OPTION menu](images/13-option.png)

15. CONTINUE

    ![CONTINUE](images/14-continue.png)

16. Secret tricks corner with the Demo Check code

    ![Secret tricks corner](images/15-secret-corner.png)

17. Victory card: Haohmaru

    ![Haohmaru's victory card](images/16-card-haohmaru.png)

18. Victory card: Galford

    ![Galford's victory card](images/17-card-galford.png)

19. Victory card: Zankuro

    ![Zankuro's victory card](images/18-card-zankuro.png)

20. Victory card: Shizumaru

    ![Shizumaru's victory card](images/19-card-shizumaru.png)

21. Zankuro's brush lines

    ![Zankuro's brush lines](images/20-zankuro-lines.png)

22. The character beside his face

    ![Slay](images/21-slay.png)

23. The speech bubble before the mirror match

    ![Speech bubble](images/22-speech-bubble.png)

24. The end card

    ![The End](images/23-the-end.png)

25. Ukyo's ending

    ![Ukyo's fans](images/24-ukyo-flag.png)

26. Galford’s opening

    ![Galford and Poppy](images/25-galford.png)

27. Shizumaru’s ending

    ![Shizumaru and Zankuro’s sword](images/26-shizumaru.png)

**How to patch**

Start from a clean Japanese ROM, even if you already have v1.0 or v1.1. Save the patched game to a new file.

Apply the BPS file to the Japanese ROM "Nettou Samurai Spirits - Zankurou Musouken (Japan) (SGB Enhanced)" (CRC32 995D0838, SHA-1 0ba93965808f7a96c92a85289678e16b41cb09ec) with Floating IPS, beat or ROM Patcher JS: `nettou-samurai-zankurou-en-1.2.bps`. The result should be CRC32 F2C524B3 (SHA-1 6c7dc98655c4e17e0c00a50d1ae2a8495fd11437).

The ROM grows from 1 MB to 2 MB. It's a Game Boy game (Super Game Boy enhanced), so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `nettou-samurai-zankurou-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nettou-samurai-zankurou-v1.2).

**Testing**

Scripted emulator tests covered a complete arcade run through the credits, all 12 openings and endings, every option value, all four secret corners and all three TAKARA codes. The tests included linked matches with Japanese and English opponents and Super Game Boost in Super Game Boy emulation. Some checks used emulator memory to select specific scenes or results.

Not tested on real hardware.

Not played through by hand.

**Technical notes (for the curious)**

* The English font is variable-width, about 28 to 34 characters a line. Only the last page of Zankuro’s Normal move list needs a second box. Press A to advance each half.
* The ROM is expanded to 2 MB (MBC1). The scripts are relocated to banks 42h-43h and the re-stored graphics go in banks 48h-52h.
* The game's own LZ-style compression was decoded and re-encoded.
* The title's "- options -" top rows are hidden, so the OPTION page uses a lowercase title.
* The patched ROM's header and global checksums are updated.
* The first two codes are also listed on Cheat Happens.
