# Gensomaden Saiyuki: The Four Gods of the Desert (Game Boy Color) - AI English translation patch v1.0

**Gensomaden Saiyuki: The Four Gods of the Desert** (幻想魔伝 最遊記 砂漠の四神) is a 2001 Game Boy Color card battle RPG by J-Wing, released only in Japan and based on Kazuya Minekura's Saiyuki. Genjo Sanzo, Son Goku, Sha Gojyo and Cho Hakkai cross the desert on their way west, building decks from 132 cards and fighting their battles with them. We found no earlier English translation.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Story:** all the dialogue and choices, in a new proportional font.
* **Cards:** all 132 names, descriptions and lines.
* **Battles and menus:** the battle messages and prompts, deck editor, town and inn menus.
* **Art:** the title screen and the original Game Boy warning screen.

**Good to know**

* The patch also fixes a crash in the original game: on the card prize screen, moving cards back and forth could corrupt a card list and freeze the game.
* A save made on the Japanese version loads. If it was made in the middle of a battle, a few small card faces stay in Japanese until those cards are drawn again.
* The patched ROM stays 1 MB.

**Secrets**

* In a battle, on your turn, hold Down + Right + B + Start to win at once. Holding Left + B + Start loses at once.
* An unused developers' debug menu is still in the game, with a picture gallery. Nothing in the game opens it. Its text is translated.
* No sound test was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* Independent Claude reviewers checked the English against the Japanese and the screens in an emulator. Their findings were fixed.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Opening

   ![Opening narration](images/02-story.png)

3. In town

   ![Town menu](images/03-town.png)

4. In the tavern

   ![Tavern](images/04-tavern.png)

5. Building a deck

   ![Deck editor](images/05-deck.png)

6. A card battle

   ![Battle](images/06-battle.png)

7. Cards on an original Game Boy

   ![Warning screen](images/07-warning.png)

**How to patch**

Japanese ROM: Gensoumaden Saiyuuki - Sabaku no Shikami (Japan), CRC32 `918A40E7` (SHA-1 `9226b76621495ae0fc893c0a835973605414638f`), 1 MB.

Apply `saiyuki-en-v1.0.bps` to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The patched ROM has CRC32 `ED6906B8`.

You must provide your own copy of the original Japanese game.

**Download:** `saiyuki-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/saiyuki-v1.0).

**Known issues**

* Not played through by hand.
* Not tested on real hardware.

**Changelog**

* **v1.0**: first release.
