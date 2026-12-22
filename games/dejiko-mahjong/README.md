# Dejiko no Mahjong Party (Game Boy Color) - AI English translation patch v1.0

**Dejiko no Mahjong Party** (でじこの麻雀パーティ) is a 2000 Game Boy Color mahjong game starring Dejiko and friends from *Di Gi Charat*, released only in Japan. You play matches against the cast and a few Akihabara regulars, learn the rules in Dejiko's lessons, and spend your winnings at the Gamers shop and its cafe. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the dialogue,** the mahjong lessons, match commentary, speech balloons, shop and cafe talk, endings and staff roll.
* **Menus,** options, in-match labels, hand names and result screens, with a new variable-width font.
* **Shop goods, trading cards and cafe items.**
* **Lettering in pictures:** opponent cards, captions, shop banners, street and parlor signs, and the **title logo**, redrawn in English after the original.

The Broccoli publisher logo is left in Japanese.

**Names**

Characters use their usual English *Di Gi Charat* names (Dejiko, Puchiko, Usada or Rabi~en~Rose, Gema, Piyoko). Dejiko still says "nyo" and Puchiko "nyu".

**Secrets**

* **Bonus Mode:** finish Beginner's Guide lessons 1-9, then win the match in lesson 10. It adds an eighth item to the main menu where Dejiko explains the scoring hands.
* **Soft reset:** A + B + Select + Start.
* **Erase all save data:** Up + A + B + Select + Start. There is no confirmation, and it also removes Bonus Mode.
* **Unused:** a sound test, debug and test menus, and pictures left over from other mahjong games are still in the cartridge. None can be reached without changing memory. The test prompts in the script are translated.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM. The patch adds a variable-width text renderer and moves the text into new space.
* The title logo and the Akihabara sign were redrawn with OpenAI's Codex, asked to stay close to the Japanese art.
* Independent Claude reviewers checked the screens and the English, and their findings were fixed.
* The judgement calls (names, signs and the logo) were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-menu.png)

3. Mahjong lesson

   ![Mahjong lesson](images/03-lesson.png)

4. Match

   ![Match](images/04-match.png)

5. Opponent card

   ![Opponent card](images/05-opponent.png)

6. Card shop

   ![Card shop](images/06-shop.png)

7. Akihabara

   ![Akihabara](images/07-akihabara.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Dejiko no Mahjong Party (Japan), CRC32 `C5501FCE`, SHA-1 `d9dd4196a85bceee6e77a317a357e9e0b14d26eb`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `D33B15E5` (SHA-1 `6ed31f8ab025b8e5250aec0c13542c1835d7799a`).
3. Keep the `.gbc` extension. The patched ROM is 4 MB (the original is 2 MB).

**Download:** `dejiko-mahjong-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/dejiko-mahjong-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Many scenes were reached by forcing them in the emulator.
* A few rare lines (some shop remarks after buying several characters' goods, and the card-total messages) were checked from the script but never seen on screen.
* It hasn't been tried on real hardware, and link matches weren't tested.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
