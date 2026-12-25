# Command Master (Game Boy Color) - AI English translation patch v1.0.1

**Command Master** (コマンドマスター) is Enix's 2000 Game Boy Color action RPG, made with BrainDock and drawn in part by Mine Yoshizaki. A kid gets a VP Commander and fights "V-Battles" as a Neos hero, entering each move by tilting the Game Boy. The cartridge has its own tilt sensor. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* The title screen and the opening animation, with the logo redrawn in English.
* The story, the tutorial and V-Change practice.
* All menus, the Neos, hero and player files, and the descriptions and profiles.
* Battles: move names (including the 90 large finisher names), shouts and call-outs.
* Link battle screens and messages.
* Drawn signs and two sound effects inside attack pictures.
* The ending and staff roll.

**Changes from the original**

* Battle shouts are written across the speech bubble instead of down it.
* The name entry screen opens on the English alphabet.

**Secrets**

* **Soft reset:** A + B + SELECT + START returns to the start.
* There is a developer debug menu with a sound test, a move viewer and a battle editor. The game has no way to open it without changing memory. Its text is translated.
* I found no button cheat or name code.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking. The title logo was redrawn with Codex.
* Independent Claude reviewers checked the screens, the English and the patch in an emulator and debugger.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.1** (2026-12-24): fixes for faults found in a re-check of v1.0.
  * Practice mode could freeze with Neos that have long names, and the Practice menu could come back garbled.
  * The attract-mode profiles split words and cut off letters, and two names were missing from them.
  * Neos names no longer run into the portrait picture or the lines of the Neos list.
  * Practice result headings are centred.
  * Striped or speckled logos on the "Coming Winter 2000" screen and the warning on black-and-white Game Boys are cleaned up.
  * Story text no longer leaves a single word alone on its own page.
  * A second proofread of the whole script fixed 19 lines.
  * A player name entered in kana now keeps its voiced marks over the right letters.
  * A few small text and debug-menu fixes.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title

   ![Title](images/01-title.png)

2. Menu

   ![Menu](images/02-menu.png)

3. Field map

   ![Field map](images/03-map.png)

4. Story

   ![Story](images/04-story.png)

5. Battle

   ![Battle](images/05-battle.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Command Master (Japan), CRC32 `D10B5645`, SHA-1 `f1d3a1ff7a76c49ce3e094ca994d488dbdadf9a2`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `EE388B17` (SHA-1 `82c0dff642ae4c13fc9b74a130ee5534785ca2da`). Always patch the original Japanese ROM, not an already patched one.

The game uses a tilt sensor, so play it in an emulator that supports that cartridge type (MBC7), or on a flash cart that does.

**Saving:** this cartridge has a 512-byte save chip. mGBA and SameBoy give MBC7 games only 256 bytes, so in them your saved game is likely to be gone when you restart. That happens with the original Japanese game too. Use save states there, or play somewhere that provides all 512 bytes.

**Download:** `command-master-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/command-master-v1.0.1).

**Known issues**

* Not played through by hand. A script played the early and middle story; later parts were reached by setting the stage in the emulator's memory.
* Not tested on real hardware.
* In-game saves do not survive a restart in SameBoy, and very likely not in mGBA (see Saving above).
* Very rarely a speaker's name plate appears with a few pieces missing. The original does this too.
* If you find leftover Japanese, broken graphics or a crash, please say where it happened.
