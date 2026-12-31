# Doraemon: You & Your Pet's Story (Game Boy Color) - AI English translation patch v1.1

**Doraemon: Kimi to Pet no Monogatari** (ドラえもん きみとペットの物語) is a 2001 Game Boy Color RPG from Epoch, released only in Japan. You and your pet join Doraemon and friends on an adventure, with turn-based battles, a card album and four mini games. It also runs on the original Game Boy.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

## Changes in v1.1

This update fixes text that disappeared or overlapped in v1.0. All eight affected quiz questions now stay on screen with their answers. “100,000 light-years” fits on one line, and the Medium, Hard and Pro victory messages fit inside the frame.

Shop prices, equipment counts and BP costs now have room beside longer names. Equipping a Leather Beanbag keeps its name on one line. Scrolling now keeps each name with its price, item count or BP cost. The Card Album no longer mixes parts of two names. Closing an item or skill list restores the battle commands, even after a long scroll.

**What's translated**

* **Story:** all the dialogue, in a new proportional font, with English name entry.
* **Menus and battle:** field menus, items, gadgets, skills, the card album and battle messages.
* **Mini games:** the quiz, eating race, shuffle and memory games, with their signs and rankings.
* **Art:** the title screen, the game over screen and the signs drawn as pictures.

**Good to know**

* Start a new game. A save from the Japanese version loads, but the names typed in Japanese show as odd letters.
* The opening scrolls a little longer than in Japanese, because English uses more letters.
* Some quiz questions and answers are worded shortly to fit the game's boxes.
* Character names follow the Japanese (Nobita, Shizuka, Gian, Suneo), including the default names Toru and Mukku.

**Secrets**

* A developers' debug menu is still in the ROM, with warps, a portrait viewer and a music and sound test. The game never opens it and no button code was found. Its labels are translated.
* No cheat codes were found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* Independent Claude reviewers checked the English against the Japanese and played screens in an emulator. Their findings were fixed.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. Name entry

   ![Name entry](images/03-name.png)

4. Status

   ![Status](images/04-status.png)

5. Battle

   ![Battle](images/05-battle.png)

6. Mini games

   ![Mini games](images/06-mini-games.png)

7. Game over (v1.0)

   ![Game over](images/07-game-over.png)

8. Quiz question and answers in v1.1

   ![Quiz prompt above the answer choices](images/08-quiz.png)

9. Shop prices in v1.1

   ![Leather Beanbag listed at 2000](images/09-shop.png)

10. Skill costs in v1.1

    ![Lightning Speed listed at 10 BP](images/10-skills.png)

**How to patch**

Japanese ROM: Doraemon - Kimi to Pet no Monogatari (Japan), CRC32 `2FA46211` (SHA-1 `1fb01a4a492243c1768bdbf5db88fd95d0cc4f59`), 1 MB.

Apply the v1.1 BPS file directly to the original Japanese ROM with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result has CRC32 `36D3D5A8` and is 2 MB. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `doraemon-pet-en-v1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/doraemon-pet-v1.1).

## What we checked

We compared Japanese and English screens in an emulator, including all 150 quiz questions, 450 answers, four rank clears, 24 shop inventories, 200 cards, equipment and skill lists. We checked scrolling frame by frame in both directions, including battle inventories with one and three party members. Some checks used forced game states. A separate reviewer checked the fixes. The crash test ran for 189,000 frames from 21 starting points without a flag.

## Replay limits

- The continuous new game reached the first town. The first 90 minutes, later tutorials, story branches and ending were not replayed in sequence. The staff roll was triggered separately.
- The text logger recorded 1,696 of 4,949 entries. We did not replay every line of dialogue, hint, location label, timed message or battle outcome. We did not check multi-member party ordering, the full Friendship command with sufficient points, or all enemy and partner actions.
- We wrote all three slots on temporary cartridge RAM and loaded a v1.0 save from slot 1 at First Town. Other saved locations, later uses of every custom name character and carrying mini-game data forward were outside this replay.
- We did not repeat a two-console trade or game over on this version. We checked the link menu and the response without a partner.
- Feast Rankings showed five zero scores after a timeout. We didn’t check populated rankings or every mini-game stage, score and result. We also didn’t try every debug setting, warp destination or piece of unused content.
- Not tested on real hardware.
- Not played through by hand.

## Changelog

* **v1.1** fixes disappearing quiz prompts, text overlap and mixed rows while scrolling.
* **v1.0** was the first release.
