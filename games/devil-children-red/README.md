# Shin Megami Tensei: Devil Children - Red Book (Game Boy Color) - AI English translation patch v1.2

**Devil Children: Red Book** (真・女神転生デビルチルドレン 赤の書, *Shin Megami Tensei: Devil Children - Aka no Sho*) is Atlus's 2000 monster-collecting RPG for the Game Boy Color, released only in Japan. Red Book and White Book tell different sides of the story and have their own patches. The two can link for battles, trades and fusion.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Opening](images/01-opening.png) ![Battle](images/02-battle.png)
![Battle menu](images/03-battle-menu.png) ![Demon encyclopedia](images/04-devidas.png)
![Status](images/05-status.png) ![Vinecom](images/06-vinecom.png)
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
* **Passwords.** Five extra demons join if you type their names at the right places: Behemoth, Leviathan, Horn Dragon, Gabriel and Metatron. Spaces and capitals do not matter. The places come from Japanese fan pages and were not tried.

**How to patch**

1. Get your own copy of the original Japanese ROM: Shin Megami Tensei Devil Children - Aka no Shou (Japan), CRC32 `F90C4977`, SHA-1 `b15cbd01a21048d0fd022f0e023ab5d91faaf442`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `E537D010` and SHA-1 `f50fccf4f08742a86553b2d3cffbf91f76bed583`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB.

**Download:** `devil-children-red-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/devil-children-red-v1.2).

**Known issues**

* **Saves made on the Japanese game would show the wrong letters for names**, because the English letters take the place of the kana. Start a new file.
* The story has not been played from start to finish. The endings and credits that were checked were opened directly, not reached by playing.
* Not seen on screen: the Deep Hole ending, the chapter cards in the middle of the story, and the tutorial list about item drops and fusion.
* Link battle, trade and fusion were tested between two emulated consoles. Infrared was not tested.
* The patch has not been tried on real hardware.

**Changelog**

* **v1.2**:
  * Fixed: the heading of some choice boxes ("What should I do?") was too wide and overwrote the digits 0 and 1. Menus, prices and the save screen then showed odd marks in their place until the game reloaded its symbols. The heading now reads "What now?".
* **v1.1**:
  * The first boss is called Souta instead of a jumble of letters, and Dust is fixed the same way.
  * The password screen now accepts "Holy Children", Leviathan and Horn Dragon, which v1.0 could never match.
  * The second password is now the whole phrase the game shows, "Savior Descends" (v1.0 took "Savior").
  * The H, M, LV, EXP and money icons line up with the numbers beside them.
  * Two paralysis messages and the spacing after "…" were tidied.
  * The class signs in the school use one style.
* **v1.0**: first release.

Saves from v1.0 and v1.1 carry over (use the in-game save, not an emulator save state).

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the Japanese originals and the usual English spellings of the mythological demons.
