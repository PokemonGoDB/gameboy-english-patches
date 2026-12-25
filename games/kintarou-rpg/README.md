# Axe Legend: Kintaro RPG (Game Boy) - AI English translation patch v1.1

**Masakari Densetsu: Kintarou RPG Hen** (マサカリ伝説 金太郎RPG編) is a 1994 role-playing game from Tonkin House and Tomcat System for the Game Boy, with Super Game Boy borders. It takes the folk hero Kintaro, a very wild child, and has him grow up into the samurai Sakata no Kintoki in the service of Minamoto no Raiko. Then ogres carry off Princess Kaguya. It was released only in Japan, and I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The title screen**, redrawn as "Axe Legend: Kintaro RPG".
* **The Super Game Boy borders:** the logo in all three, and the publisher's name.
* **The inn signs** on the town streets and porches, now reading INN.
* **The whole story:** all dialogue, the ending and the staff roll.
* **Menus, status screens, shops and battles**, with a new variable-width font.
* **Items, spells, monsters, places and characters.**

**Names**

The game's title means roughly "Legend of the Broad Axe", after the axe Kintaro carries. Characters use the usual spellings of the legends: Kintaro, Sakata no Kintoki, Tsuna, Suetake, Raiko, Shuten-doji. The spells are short sound words in Japanese, so they are in English too (Flick, Clink, Zap, Boom).

**Secrets**

* **Debug mode:** hold **Down + A + B + Select** while turning the game on, and let go at the title screen.
  * Hold B while walking to walk through walls.
  * Press Start to turn random battles off and on.
  * Hold A and press Start for a flag editor, or hold B and press Start for a memory editor (Select leaves).
  * **Careful: holding Select and pressing Start erases all save data and freezes the game.**
* I found no sound test or other button codes.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation and hacking.
* The title and border lettering were drawn with OpenAI's Codex and checked in an emulator.
* An independent Claude reviewer checked the screens, the English and the code.

**Changelog**

* **v1.1**: fixes garbled item names on the Equip screens with late-game gear, fixes several battle messages that read wrongly (such as Rika's kick and fang attacks), and translates the inn sign on the town maps.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Super Game Boy

   ![Super Game Boy](images/02-super-game-boy.png)

3. Opening scene

   ![Opening scene](images/03-opening.png)

4. Story

   ![Story](images/04-story.png)

5. Main menu

   ![Main menu](images/05-menu.png)

6. Status

   ![Status](images/06-status.png)

7. Equip

   ![Equip](images/07-equip.png)

8. Battle

   ![Battle](images/08-battle.png)

9. Damage

   ![Damage](images/09-battle-damage.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Masakari Densetsu - Kintarou RPG Hen (Japan), CRC32 `D8BAB8E0`, SHA-1 `a9bcb90df5b19a372ceed81c614bb7eb295ec74c`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `D6A943DA` (SHA-1 `e21e4254b551b77ea6df6dcb537733af40fc0ac0`). Apply it to the original ROM, not to a v1.0 patched one. Saves from v1.0 carry over.

**Download:** `kintarou-rpg-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/kintarou-rpg-v1.1).

**Known issues**

* Not played through by hand.
* The opening was replayed by script; later parts were checked by forcing them in an emulator.
* Not tested on real hardware.
* With a full party, the Status and Equip screens take up to two seconds to appear (about a quarter of a second in the original).
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
