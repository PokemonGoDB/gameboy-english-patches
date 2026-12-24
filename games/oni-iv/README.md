# ONI IV: Bloodline of the Demon God (Game Boy) - AI English translation patch v1.0.1

**ONI IV: Kijin no Ketsuzoku** (ＯＮＩⅣ 鬼神の血族) is a 1994 role-playing game from Pandora Box and Banpresto for the Game Boy, set in a Japan of folklore, oni and yokai. Otogimaru, the fifteen-year-old son of a human mother and an oni father, keeps hearing someone calling him, and sets out to find the twin sister who vanished on a stormy night when they were babies. It was released only in Japan. The only earlier English patch I know of is an unfinished one by Akujin from 2000; this is a new translation made from the Japanese.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The title screen**, with the logo kept and the subtitle and company lines in English.
* **The whole story:** all dialogue, the prologue, the ending and the staff roll.
* **Menus, status screens, shops and battles**, with a new variable-width font.
* **Items, arts, enemies, places and characters.**
* **Name entry** with a Latin alphabet and names up to nine letters.
* **The hidden developer menu.**

**Names**

The hero is **Otogimaru**. The game bends the names of some real places (Eto for Edo), and the English keeps that. Well-known Chinese beasts use their Chinese names; other creatures keep their Japanese ones. Several treasures are inventions written only in kana, so names such as Biko Stone and Kokuten Seal are my best reading.

**Secrets**

* **Developer menu:** the game has one that no button press reaches. The Game Genie code `58F-51D-083` puts it on the B button of the main menu: warp, music and sound tests, random battles on or off, party size and level. I checked the underlying change in an emulator, not the code on a Game Genie.
* One speech is cut off in the original ROM, and its second half never appears. The patch leaves it as it was.
* I found no button cheats or player-facing sound test.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation, lettering and hacking.
* The title screen lettering was drawn with OpenAI's Codex and checked in the game.
* Independent Claude reviewers checked the screens, the English and the code.

**Changelog**

* **v1.0.1**: in the armory, fixes a stray mark after "Speed" and extra dots after selling the last item of a list; long names and "Sword arts" now stay inside their boxes; the party list keeps names clear of the HP numbers; a few small wording fixes.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry

   ![Name entry](images/02-name-entry.png)

3. Difficulty

   ![Difficulty](images/03-difficulty.png)

4. Opening scene

   ![Opening scene](images/04-opening.png)

5. Prologue

   ![Prologue](images/05-prologue.png)

6. Main menu

   ![Main menu](images/06-menu.png)

7. Status

   ![Status](images/07-status.png)

8. Items

   ![Items](images/08-items.png)

9. Battle

   ![Battle](images/09-battle.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Oni IV - Kijin no Ketsuzoku (Japan), CRC32 `BEFF4F57`, SHA-1 `5af71863e48afe1fb5f16aee6fbe7f4e97ef54ce`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `2B501B01` (SHA-1 `8b2ec4469c2aa8dbbd7256bf074b938195d1e2ab`).
3. The patched ROM is 512 KB (the original is 256 KB).

**Download:** `oni-iv-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/oni-iv-v1.0.1).

**Known issues**

* Not played through by hand. Late-game screens were checked by forcing them in an emulator.
* Not tested on real hardware.
* Full item and equipment lists respond a little more slowly than in the original.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
