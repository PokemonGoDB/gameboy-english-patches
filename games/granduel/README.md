# Granduel: Treasure of Deep Dungeon (Game Boy Color) - AI English translation patch v1.0.1

**Granduel: Fukaki Dungeon no Hihou** (グランデュエル ～深きダンジョンの秘宝～, listed in some ROM sets as *Shinki Dungeon no Hihou*) is a 1999 card battle RPG from Bottom Up for the Game Boy Color. You fight with a deck of cards in arena tournaments and deep dungeons, fuse cards into new ones, and search for the legendary card. It was released only in Japan, and I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The whole story and all dialogue**, with a new variable-width font.
* **Menus, shops, battles, card descriptions, help books and the sound test titles.**
* **The name entry screen**, now with English letters.
* **Drawn Japanese:** the opening story, village signs, round and fusion banners, dungeon name cards, the element chart, the black-and-white Game Boy warning and an unused demo notice.
* The title screen is the original. It already reads GRANDUEL, with the Japanese name under it.

**Secrets**

* **Card passwords** (the Password option in your house). Each gives one rare card. The Japanese passwords were random kana, so this patch uses new English ones:

  | Password | Card |
  | --- | --- |
  | FOCACCIA | Mud Golem |
  | TIRAMISU | First Potetchi |
  | PANCETTA | Quatrant |
  | LINGUINE | Southern Cross |
  | BISCOTTI | Black Dragon |
  | MARINARA | Gold Dragon |
  | PARMESAN | Green Dragon |
  | MACARONI | Red Dragon |
  | ENDERPIE | Brown Dragon |
  | CLARKPIE | Blue Dragon |

* **Sound test:** *Museum* on the title menu plays every music track and sound effect.
* **Unused content:** a "trial version" notice left over from a demo, and an "Under development!" message. Neither is ever shown.
* I found no debug menu or button codes.

**A fix for the original game**

The Japanese game can freeze or go black, for example when you back out of a card list menu, because it sometimes restores the wrong part of the ROM after an interrupt. This patch fixes it.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation and hacking.
* Separate Claude reviewers checked the screens, the English and the code.

**Changelog**

* **v1.0.1**:
  * The Chief's line after you enter your name now says your name, and the item-used and full-bag messages show in English.
  * Messages that move on by themselves no longer flash past.
  * The Card Maker help pages no longer turn into garbled tiles when you turn pages.
  * Shop prices line up, "Pineapple Gummy" fits in the card view, and the sound test and help rows written in capitals use the same small font as the rest.
  * The dot counts on the line-thickness help page line up.
  * A stray tile no longer shows in the bush on the name entry and password screens.
  * The "…" and quote characters on the name screen now look like what they type. The arrows are gone from that screen, since a name with one showed a wide gap.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Opening story

   ![Opening story](images/01-story.png)

2. Title menu

   ![Title menu](images/02-menu.png)

3. Choosing cards

   ![Choosing cards](images/03-items.png)

4. Shop

   ![Shop](images/04-shop.png)

5. Library

   ![Library](images/05-library.png)

6. Battle

   ![Battle](images/06-battle.png)

7. Element chart

   ![Element chart](images/08-element-chart.png)

8. Dungeon name card

   ![Dungeon name card](images/09-dungeon-card.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Gran Duel - Shinki Dungeon no Hihou (Japan), CRC32 `D589C501`, SHA-1 `7fe6da989e95a6e228c8d01ad650ed26ee42551b`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `1E2EBAA0` (SHA-1 `e341777af286a32e0895dcf40ee2a1e6a04715c6`). If you played v1.0, patch a fresh copy of the Japanese ROM; your save carries over.

**Download:** `granduel-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/granduel-v1.0.1).

**Known issues**

* Not played through by hand. Late-game screens were checked by forcing them in an emulator.
* Not tested on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
