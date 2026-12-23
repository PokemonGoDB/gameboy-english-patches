# Evangelion: Mahjong Instrumentality Project (Game Boy Color) - AI English translation patch v1.0.2

**Neon Genesis Evangelion: Mahjong Instrumentality Project** (新世紀エヴァンゲリオン 麻雀補完計画, *Shinseiki Evangelion: Mahjong Hokan Keikaku*) is a Game Boy Color mahjong game released only in Japan. Shinji wants Gendo to come to class observation day, Gendo is too busy playing mahjong, and Asuka drags Shinji off to train and beat him. It has a story mode, free matches, link matches, a 13-Angel Gauntlet and a trading card album. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the dialogue:** the story, the in-match speech bubbles, the endings, the staff roll and the debug menus' text, with a new variable-width font.
* **Menus,** settings, in-match labels, hand names and result screens.
* **Lettering in pictures:** title cards, call banners, menu headings, end screens and the **title screen**.

**Names**

Characters and terms use their usual official English forms (Shinji, Rei, Asuka, NERV, SEELE, Angel, sync ratio and so on).

**One changed joke**

The opponent sometimes reacts when your discards read the same forwards and backwards, by saying a word that does too. In Japanese it is *tomato* (to-ma-to). In English it is **racecar**, so the joke still works.

**Secrets**

The codes are GameShark codes.

* **Debug menu:** `0100F2D5`, then pick 13-Angel Gauntlet and a character. It can view and change the hidden luck values, open the CG viewer (openings, faces, endings, stills and the card album) and turn on text skip.
* **Test Mode (sound test):** `01011BD5` adds it to the main menu. A plays the next music track, B the next sound effect, Select the next voice sample, and all four buttons reset.
* **Soft reset:** A + B + Start + Select.
* **Unused:** one palindrome line for every character (*shinbunshi*, "newspaper", now "kayak") that the game never asks for, and System and Debug entries for the story menu that no code uses.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* The English title lettering was drawn with OpenAI's Codex, asked to stay close to the Japanese art.
* An independent Claude reviewer checked the screens and the English, and its findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0.2**: small polish from a second review. The capital Y in hand names no longer looks like a T, score ranks are one word (Mangan), staff roll lines are evenly spaced and clear of the pictures, the title screen copyright lines keep the original lettering, and several lines read better (Shinji now calls Gendo "Father" throughout).
* **v1.0.1**: the "Chi" call menu was garbled, and the chombo (false win) result was still in Japanese. Both are fixed. Found by testing a link match between two emulated consoles.
* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-menu.png)

3. Story

   ![Story](images/03-story.png)

4. The palindrome call

   ![The palindrome call](images/04-call.png)

5. Winning hand

   ![Winning hand](images/05-hand.png)

6. End of a match

   ![End of a match](images/06-result.png)

7. Rule settings

   ![Rule settings](images/07-rules.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Shinseiki Evangelion - Mahjong Hokan Keikaku (Japan), CRC32 `5337FF55`, SHA-1 `f9b048c7c18148197ad82ec9dec65ce124d663e1`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `D50DA90D` (SHA-1 `9396a465b4a977fee06607a22748a0cb15a6a0c3`).
3. Keep the `.gbc` extension. The patched ROM is 4 MB (the original is 2 MB).

**Download:** `evangelion-mahjong-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/evangelion-mahjong-v1.0.2). If you patched with an earlier version, patch your original ROM again with this one.

**Known issues**

* It hasn't been played start to finish by a person. Many scenes were reached by forcing them in the emulator.
* Link play was tested between two emulated consoles over several hands, not on real cables. One late hand stopped responding, and the Japanese game did the same at the same point.
* Printing on a Pocket Printer wasn't tested.
* It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
