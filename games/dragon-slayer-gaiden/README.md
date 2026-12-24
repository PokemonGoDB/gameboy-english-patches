# Dragon Slayer Gaiden: Crown of Sleep (Game Boy) - AI English translation patch v1.2

**Dragon Slayer Gaiden: Nemuri no Oukan** (ドラゴンスレイヤー外伝 眠りの王冠) is a 1992 Game Boy action RPG spin-off of Nihon Falcom's Dragon Slayer series, developed by Agenda and published by Epoch only in Japan. You pick one of four classes, explore towns and dungeons, and find out what the Sleep Crown is really for. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the story and town dialogue,** shop, riddle and system messages, the opening, the ending and the staff roll.
* **Name entry** in English letters, upper and lower case.
* **All item, gear, spell, class, person and place names.**
* **The subtitle on the title screen,** redrawn in English after the original.

**Names**

The game has no earlier English naming that I could find, so the names are new. Spells are Bolt, Snowflake, Flame and Storm families. The classes are Knight, Wizard, Hunter and Tanker, and the Tanker's stomach gear is the Belly set (Big, Iron, Gold, Deep and Mega Belly).

**Secrets**

**Name codes.** Enter one of these as your name on a new game. Both are in the Japanese game; the patch renames them so they can be typed on the English name grid. Type a capital first letter and the rest in lower case.

| Name | Japanese | Effect |
| --- | --- | --- |
| `Horo` | ほろぽろ | Start with the Horo Plume in your bag. |
| `Dead` | あんデド | Start with 65535 money and take no damage from enemies. |

* **Soft reset:** press A, B, Start and Select together.
* **Pause:** Start pauses the field.
* No sound test, debug menu or button code was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM. The patch moves the English text into new space.
* The title subtitle was redrawn with OpenAI's Codex, asked to stay close to the Japanese.
* Independent Claude reviewers checked the translation and the screens against the Japanese, and their findings were fixed.
* The judgement calls (names, the secret codes, the equipment layout and the title art) were shown with screenshots and decided by hand.

**Changelog**

* **v1.2**: one line in the Sun Flame scene now starts with a capital letter ("Please let me go.").
* **v1.1**:
  * Fixed a garbled, wrong message when using Fly while your hero was still stepping.
  * "Continue / New Game" now fits inside its box.
  * Tidied the field menu, the item list page number and the staff roll.
  * Cries and robot noises that were still in romanized Japanese are now English, and one villager's line about the north temple is corrected.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Opening

   ![Opening](images/02-opening.png)

3. Name entry

   ![Name entry](images/03-name-entry.png)

4. Choosing a class

   ![Choosing a class](images/04-class.png)

5. Items

   ![Items](images/05-items.png)

6. Equipping spells

   ![Equipping spells](images/06-equip.png)

7. Shop

   ![Shop](images/07-shop.png)

8. A riddle at the bridge

   ![A riddle at the bridge](images/08-riddle.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Dragon Slayer Gaiden - Nemuri no Oukan (Japan), CRC32 `10DCBDC3`, SHA-1 `ef58063d896533398288a4f07245f23efa3aee4a`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `159A4B02` (SHA-1 `dcb6c4130f9361c910c77390033721093ca7fccf`).
3. Keep the `.gb` extension. The patched ROM is 256 KB (the original is 128 KB).

**Download:** `dragon-slayer-gaiden-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/dragon-slayer-gaiden-v1.2).

**Known issues**

* Not played through by hand.
* Not tested on real hardware.
* A scripted playthrough covered the first town. Later rooms, shops, lists, dialogue and bosses were shown on screen by warping and forcing state in the emulator, including the final boss through to the last screen.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
