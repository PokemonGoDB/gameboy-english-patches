# Granduel: Treasure of Deep Dungeon (Game Boy Color) - AI English translation patch v1.0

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
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `9F8B1ABE` (SHA-1 `f44fe1718b5967b75e02185ed4c876eeaff62dff`).

**Download:** `granduel-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/granduel-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Late-game screens were checked by forcing them in an emulator.
* It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
