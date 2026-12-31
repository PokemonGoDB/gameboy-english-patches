# Shin Megami Tensei: Devil Children - White Book (Game Boy Color) - AI English translation patch v1.3

**Devil Children: White Book** (真・女神転生デビルチルドレン 白の書, *Shin Megami Tensei: Devil Children - Shiro no Sho*) is Atlus's 2001 monster-collecting RPG for the Game Boy Color, released only in Japan. Red Book and White Book tell different sides of the story and have their own patches. The two can link for battles, trades and fusion.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Opening](images/01-opening.png) ![Battle](images/02-battle.png)
![Battle menu](images/03-battle-menu.png) ![Demon encyclopedia](images/04-devidas.png)
![Status](images/05-status.png) ![Field menu](images/06-field-menu.png)
![Shop](images/07-shop.png) ![Devidas Combo list](images/08-combos.png)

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

* **Debug menu.** A full developers' menu is in the ROM. It includes a sound test and monster viewer. We found no way to open it in normal play.
* **Music player and maps.** Music and map items open a track player and a map viewer.
* **Hidden demons.** A few demons are tied to hidden spots. The locations come from Japanese fan pages and were not tried. When asked to guess a name, type it as the game shows it (Mame-danuki, Black Baron, Shadow, Shroom Monk); spaces, hyphens and capitals do not matter.
* **Infrared fusion.** The game explains fusion through the infrared port. It was not tested.

**How to patch**

1. Get your own copy of the original Japanese ROM: Shin Megami Tensei Devil Children - Shiro no Sho (Japan), CRC32 `39A10855`, SHA-1 `0ad803e30cd4653855a0c878e4c7a63f1183e369`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `AE43B46E` and SHA-1 `1378723c529b694c694bc12a8067026057ac7e00`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB.

**Download:** `devil-children-white-en-1.3.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/devil-children-white-v1.3).

**Known issues**

* **Saves made on the Japanese game would show the wrong letters for names**, because the English letters take the place of the kana. Start a new file.

**What we checked for v1.3**

We compared Japanese and English screens in an emulator. We opened all 35 Devidas combos and their partner lists, all 351 entries in the main encyclopedia and all 370 numbers in the hidden monster viewer. We called the game’s drawing routines directly to check all 190 skill names and the corrected battle message. We don’t know which of the twelve corrected skill names appear in normal play. We didn’t trigger that message in a real battle.

* The new game run reached the first menu at home. We used saved states and direct calls for later screens and the staff roll. We didn’t replay the full first 90 minutes, all tutorials and modes, later story branches, chapter transitions, endings or postgame.
* We checked dialogue separately from story events. We didn’t see every message, place name, profile or timed and scrolling window in context, or follow every choice.
* We sampled combat, shops, items, party management, the D.Phone, magic, settings, saves and debug menus. We didn’t cover every boss, negotiation, battle outcome, popup, stock or price, inventory, item effect, party, bank transaction, contact, save slot, error or debug setting. We checked the sound test’s numbers without listening to the audio.
* We checked both pages of the entry grids and all four password answers. We didn’t follow every typed name through later screens and reloads, test every older save or play to the password rewards.
* We didn’t replay link battles, trading, fusion, infrared, disconnects or connection errors for this update. Earlier tests used two emulators for link battles, trading and fusion.
* Some staff names are written only in kana in the game, so their romanised spellings are unconfirmed readings.
* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.3**
  * The Combo list in Devidas now says “Combos” where the heading used to show garbled letters.
  * Removed stray question marks before twelve skill names, including Escape and Guard Up.
  * Restored the space before a skill name in a battle message.
  * Translated the “Dummy” graphic in the developers’ monster viewer. We found no way to open that viewer in normal play.
* **v1.2**:
  * Fixed: the heading of some choice boxes ("What will you do?") was too wide and overwrote the digit 0. Menus, prices and the save screen then showed odd marks in its place until the game reloaded its symbols. The heading now reads "What now?".
* **v1.1**:
  * The boss Rei is named properly instead of a jumble of letters.
  * The password screen now accepts Mame-danuki, Black Baron and Shroom Monk, which v1.0 could never match.
  * The H, M, LV, EXP and money icons line up with the numbers beside them.
  * Three paralysis messages and the spacing after "…" were tidied.
* **v1.0**: first release.

The save format is unchanged from v1.2. Use an in-game save to carry your progress over.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the Japanese originals and the usual English spellings of the mythological demons.
