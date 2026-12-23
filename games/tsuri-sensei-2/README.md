# Fishing Sensei 2 (Game Boy Color) - AI English translation patch v1.0

**Tsuri Sensei 2** (釣り先生2) is a 1999 fishing role-playing game from J-Wing for the Game Boy Color. You play Kenji, a boy who loves fishing and becomes the pupil of the odd old master known as the Fishing Sensei. You travel between islands catching fish, buying tackle, levelling up and taking on rival anglers. It was released only in Japan, and I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Both title screens**, redrawn as "Fishing Sensei 2".
* **The whole story:** all dialogue and the staff credits.
* **Menus, shops, the fish guide, fishing and versus screens**, with a new variable-width font.
* **Name entry**, with English letters.
* **Fish, items, places and characters.**

**Names**

"Sensei" means teacher or master. Kenji and Meg keep their names, and the dog's default name is Mudcat (a catfish, in the six letters the game allows). You can rename both Kenji and the dog.

**Secrets**

* **Sound test:** late in the game, in the developers' room, talk to Yakkun, the composer. Left and right choose, A plays, B stops.
* The ROM also holds a debug menu and some developer test characters. I found no way to reach them in the game, and no button codes.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation and hacking.
* The title lettering was drawn with OpenAI's Codex and checked in an emulator.
* An independent Claude reviewer checked the screens, the English and the code.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Second title screen

   ![Second title screen](images/02-title-2.png)

3. Data select

   ![Data select](images/03-data-select.png)

4. Name entry

   ![Name entry](images/04-name-entry.png)

5. Menu

   ![Menu](images/05-menu.png)

6. Dialogue

   ![Dialogue](images/06-dialogue.png)

7. A catch

   ![A catch](images/07-catch.png)

8. Level up

   ![Level up](images/08-level-up.png)

9. Fish guide

   ![Fish guide](images/09-fish-guide.png)

10. Shop

    ![Shop](images/10-shop.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Tsuri Sensei 2 (Japan), CRC32 `1BE00A6E`, SHA-1 `ecc0b306501f1a2371a83db808bda38af8bc28ce`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `915CDB2E` (SHA-1 `eec0e3b1ae30e5f82ef2473b4f12125e7cd12f59`).

**Download:** `tsuri-sensei-2-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tsuri-sensei-2-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Late-game screens were checked by forcing them in an emulator.
* It hasn't been tried on real hardware, and printing with a Game Boy Printer is untested.
* The link battle was run on two emulated Game Boys as far as the fishing; its result screen was checked by forcing it.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
