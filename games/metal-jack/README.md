# Kikou Keisatsu Metal Jack (Game Boy) - AI English translation patch v1.0

**Kikou Keisatsu Metal Jack** (機甲警察メタルジャック, Armored Police Metal Jack) is a Game Boy strategy game by Takara, based on the anime of the same name and released only in Japan. Three cyborg detectives in powered suits take on a crime syndicate over a series of turn-based battles. We found no earlier English translation.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** the opening, every story scene, the talk during battles and the ending, in a new proportional font.
* **Battle:** commands, unit and weapon names, battle messages, shouts and stats.
* **Title screen:** the logo is redrawn in English.
* **Passwords:** they are the same letters as in the Japanese game, so old ones still work.

**Secrets**

* **Hidden enemy list:** end your turn, then hold Select while closing the "Player turn over" message. A list of the computer's units and their HP opens before they move.
* **Soft reset:** hold Start and press Select to go back to the title screen.
* A question asking whether you want to see the staff list is in the game but never appears, and there is no staff list behind it.
* No debug menu, sound test or other button cheats were found.

**Passwords**

The game hands these out as you go. These ones load the start of each listed scenario.

| Scenario | First round | Second round |
| --- | --- | --- |
| 1 | DMXCA | DGWFA |
| 3 | DBNUA | CVMXA |
| 5 | CQEMA | CKDPA |
| 7 | CEVEA | BYUHA |
| 9 | BTLWA | BNKZA |
| 11 | BICOA | BCBRA |
| 13 | AWTGA | AQSJA |
| 15 | ALJYA | AFJBA |

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer checked the English against the Japanese and played screens in an emulator. Its findings were fixed.
* The patch was checked with scripted play and forced setups in emulators (PyBoy, plus a short run in SameBoy).

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. Command menu

   ![Command menu](images/03-menu.png)

4. Battle

   ![Battle](images/04-battle.png)

5. Unit stats

   ![Unit stats](images/05-stats.png)

6. Password

   ![Password](images/06-password.png)

**How to patch**

Japanese ROM: Kikou Keisatsu Metal Jack (Japan), CRC32 `F3CC5E62` (SHA-1 `8245f9f91126faad1f30502e1fc8012cc26c43c1`), 128 KB.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The patched ROM has CRC32 `E1389163` and is 256 KB. Keep the .gb extension.

You must provide your own copy of the original Japanese game.

**Download:** `metal-jack-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/metal-jack-v1.0).

**Known issues**

* Not played through by hand.
* Not tested on real hardware.

**Changelog**

* **v1.0**: first release.
