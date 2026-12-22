# Game de Hakken!! Tamagotchi: Osutchi & Mesutchi (Game Boy) - AI English translation patch v1.1

**Game de Hakken!! Tamagotchi: Osutchi to Mesutchi** (ゲームで発見!!たまごっち オスっちとメスっち) is Bandai's 1998 Tamagotchi raising game for the Game Boy, with Super Game Boy support, released only in Japan. You raise a male or female pet from the egg, play with it, and link two cartridges to breed pets or send one on a sleepover. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All menus and messages,** including care screens, mini games, the quiz, the card and link screens, the ending and the credits.
* **The character guide,** status screen and life stages (Baby, Child, Teen, Adult, Senior).
* **Name entry and messages** in English letters, upper and lower case.
* **The title screen**, redrawn in English after the original, and the Super Game Boy border words.
* The hidden debug menu and sound test.

**Secrets**

* **Erase the save:** on the "Continue / New game" screen, hold **B + Select + Right**. A sound plays and the save is cleared, with no confirmation.
* **Soft reset:** A + B + Select + Start.
* A debug menu and a test screen for the cartridge's alarm clock are still in the game, but no code that opens either one was found (pictures below).
* A warning screen that fills the display with "CHEAT" seems to be meant for tampered save data.
* Unused: a coat condition meter, "Tamagotchi 3" lettering that looks like an earlier title, and the words for "birth" and "parting" in the ending's graphics.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the English from the Japanese on screen.
* The title screen was redrawn with OpenAI's Codex, asked to stay close to the Japanese original.
* Independent Claude reviewers checked the translation and the screens against the Japanese, and their findings were fixed.
* The judgement calls (wording and the title screen) were shown with screenshots and decided by hand.

**Changelog**

* **v1.1**: the status page reads "Slow" instead of "Slo:t" at the slow time speed, and the message screen shows the right characters after you change page.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen on a Super Game Boy

   ![Title screen](images/01-title.png)

2. Super Game Boy border

   ![Super Game Boy border](images/02-border.png)

3. Name entry

   ![Name entry](images/03-name-entry.png)

4. Status

   ![Status](images/04-status.png)

5. Rock paper scissors

   ![Rock paper scissors](images/05-game.png)

6. Time speed

   ![Time speed](images/06-time-speed.png)

7. Character guide

   ![Character guide](images/07-character-guide.png)

8. Breeding over the link cable

   ![Breeding](images/08-breeding.png)

9. Life story

   ![Life story](images/09-life-story.png)

10. Hidden debug menu (English)

    ![Debug menu](images/10-debug-menu.png)

11. Hidden sound test (English)

    ![Sound test](images/11-sound-test.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Game de Hakken!! Tamagotchi - Osutchi to Mesutchi (Japan) (SGB Enhanced), CRC32 `9694D69D`, SHA-1 `e61f7faad888e5a1c56ffe66fa3c0330b5ee459b`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `9172F438` (SHA-1 `c0b6b300fa2e52ef0a630eb075eb2668a8c9290c`).
3. Keep the `.gb` extension. The cartridge uses Bandai's TAMA5 chip, so you need an emulator that supports it, such as mGBA.

**Download:** `tama-osumesu-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tama-osumesu-v1.1).

**Known issues**

* It hasn't been played start to finish by a person. Many screens were shown by forcing them in the emulator.
* Breeding and sleepovers were tested on two linked emulators, using a modified copy of the patched game because those emulators lack TAMA5. It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
