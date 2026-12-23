# Shin Megami Tensei: Devil Children - White Book (Game Boy Color) - AI English translation patch v1.2

**Devil Children: White Book** (真・女神転生デビルチルドレン 白の書, *Shin Megami Tensei: Devil Children - Shiro no Sho*) is Atlus's 2000 monster-collecting RPG for the Game Boy Color, released only in Japan. Red Book and White Book tell different sides of the story and have their own patches. The two can link for battles, trades and fusion.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Opening](images/01-opening.png) ![Battle](images/02-battle.png)
![Battle menu](images/03-battle-menu.png) ![Demon encyclopedia](images/04-devidas.png)
![Status](images/05-status.png) ![Field menu](images/06-field-menu.png)
![Shop](images/07-shop.png)

**What's translated**

* The story, every conversation, demon negotiation and system message.
* Demon, skill, item and place names, the demon encyclopedia, menus, battle screens and name entry.
* The title screen and the staff roll.
* The developers' hidden debug menu.

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the English from the Japanese in the ROM and built the variable-width font.
* The English title lettering was drawn with OpenAI's Codex, following the Japanese original.
* An independent reviewer checked the text against the Japanese, and the fixes were applied.
* Menu and battle screens were photographed by script and scanned for leftover Japanese.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**Secrets**

* **Debug menu.** A full developers' menu is in the ROM. The retail game has no way to open it.
* **Music player and maps.** Music and map items open a track player and a map viewer.
* **Hidden demons.** A few demons are tied to hidden spots. The locations come from Japanese fan pages and were not tried. When asked to guess a name, type it as the game shows it (Mame-danuki, Black Baron, Shadow, Shroom Monk); spaces, hyphens and capitals do not matter.
* **Infrared fusion.** The game explains fusion through the infrared port. It was not tested.

**How to patch**

1. Get your own copy of the original Japanese ROM: Shin Megami Tensei Devil Children - Shiro no Sho (Japan), CRC32 `39A10855`, SHA-1 `0ad803e30cd4653855a0c878e4c7a63f1183e369`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `5EFA838D` and SHA-1 `c0fcacad5d24d53807b702b2855ad86c32a75397`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB.

**Download:** `devil-children-white-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/devil-children-white-v1.2).

**Known issues**

* **Saves made on the Japanese game would show the wrong letters for names**, because the English letters take the place of the kana. Start a new file.
* The story has not been played from start to finish. The endings and credits that were checked were opened directly, not reached by playing.
* Some staff names are written only in kana in the game, so their romanised spellings are unconfirmed readings.
* Link battle, trade and fusion were tested between two emulated consoles. Infrared was not tested.
* The patch has not been tried on real hardware.

**Changelog**

* **v1.2**:
  * Fixed: the heading of some choice boxes ("What will you do?") was too wide and overwrote the digit 0. Menus, prices and the save screen then showed odd marks in its place until the game reloaded its symbols. The heading now reads "What now?".
* **v1.1**:
  * The boss Rei is named properly instead of a jumble of letters.
  * The password screen now accepts Mame-danuki, Black Baron and Shroom Monk, which v1.0 could never match.
  * The H, M, LV, EXP and money icons line up with the numbers beside them.
  * Three paralysis messages and the spacing after "…" were tidied.
* **v1.0**: first release.

Saves from v1.0 and v1.1 carry over (use the in-game save, not an emulator save state).

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the Japanese originals and the usual English spellings of the mythological demons.
