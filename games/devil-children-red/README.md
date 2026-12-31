# Shin Megami Tensei: Devil Children - Red Book (Game Boy Color) - AI English translation patch v1.3

**Devil Children: Red Book** (真・女神転生デビルチルドレン 赤の書, *Shin Megami Tensei: Devil Children - Aka no Sho*) is Atlus's 2000 monster-collecting RPG for the Game Boy Color, released only in Japan. Red Book and White Book tell different sides of the story and have their own patches. The two can link for battles, trades and fusion.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Opening](images/01-opening.png) ![Battle](images/02-battle.png)
![Battle menu](images/03-battle-menu.png) ![Demon encyclopedia](images/04-devidas.png)
![Status](images/05-status.png) ![Vinecom](images/06-vinecom.png)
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

* **Debug menu.** A full developers' menu is in the ROM. The retail game has no way to open it.
* **Music player and maps.** Music and map items open a track player and a map viewer.
* **Passwords.** Five extra demons join if you type their names at the right places: Behemoth, Leviathan, Horn Dragon, Gabriel and Metatron. Spaces and capitals do not matter. The places come from Japanese fan pages and were not tried.

**How to patch**

1. Get your own copy of the original Japanese ROM: Shin Megami Tensei Devil Children - Aka no Shou (Japan), CRC32 `F90C4977`, SHA-1 `b15cbd01a21048d0fd022f0e023ab5d91faaf442`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `A557B587` and SHA-1 `f2dd851a5e897b435815e357f29639ea9465b247`.
3. Keep the `.gbc` extension. The patched ROM is 4 MB.

**Download:** `devil-children-red-en-1.3.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/devil-children-red-v1.3).

**Known issues**

* **Saves made on the Japanese game would show the wrong letters for names**, because the English letters take the place of the kana. Start a new file.

**What we checked for v1.3**

We compared Japanese and English screens in an emulator. We opened all 25 Devidas combos and their partner lists, including scrolling past both ends. We also drew all 160 skill names directly. We don't know whether the twelve corrected names appear in normal play.

* The new game run reached the charm scene in the school hallway. We used saved states and direct calls for later screens and the staff roll. We did not replay the full first 90 minutes, all tutorials and modes, later story branches, chapter cards or endings, including Deep Hole.
* The game looked up 806 of 4,301 messages during testing, including messages we called directly. We did not see the other 3,495 in context.
* We sampled battles, shops, items, saves and debug menus. We did not try every battle outcome, item drop, shop stock, party, bag, bank, destination, save slot or error. We checked only some filtered lists, popups, nested debug options, event choices and timed or scrolling messages. We did not replay every item acquisition or the fusion tutorial’s ally list.
* We loaded two v1.2 saves. We did not try saves from v1.0 or v1.1.
* We checked name entry and password matching. We did not follow every name through later screens and reloads, verify partner name persistence or trigger password rewards in the story.
* We did not replay fusion, link battles, trades, transfers, infrared or connection errors end to end for this update. Earlier tests used two emulators for link battles, trading and fusion.
* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.3**
  * The Devidas Combo list now says “Combos” in place of garbled letters.
  * Removed stray question marks before twelve skill names, including Escape and Guard Up.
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

The save format is unchanged from v1.2. Use an in-game save to carry your progress over.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the Japanese originals and the usual English spellings of the mythological demons.
