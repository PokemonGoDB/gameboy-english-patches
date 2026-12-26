# 3-pun Yosou: Umaban Club (Game Boy) - AI English translation patch v1.2

**3-pun Yosou: Umaban Club** (3分予想 馬番倶楽部, "three-minute forecast: horse number club") is a 1992 Game Boy horse-racing tool by Hect, released only in Japan. You enter a race's popularity index or win odds, say which horses you want to bet on or leave out, and it lists the quinella combinations to back. It is a betting helper, not a racing game.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to use it. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**New in v1.2**

The hand cursor now leaves two pixels of space before the selected text. When you open **Results / Finish**, the previous question disappears completely.

**Warning** — Pressing A+B+Start+Select together erases all saved races in both the Japanese game and the English patch.

![Title screen, original and English](images/01-title.png)

![Main menu and entry type, original and English](images/02-menu.png)

![Racecourse list, original and English](images/03-track.png)

![Number of horses and popularity index entry, original and English](images/04-entry.png)

![Results menu, forecast and your picks, original and English](images/05-results.png)

![Saved race list, original and English](images/06-saved.png)

**What's translated**

* The title logo.
* Every menu, prompt and message.
* The eleven racecourse names, the race header and the saved-race list.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text from the Japanese ROM and drew an English alphabet for it.
* The title logo was redrawn by a second AI (Codex), asked to stay as close to the Japanese logo as possible.
* An independent reviewer checked the English against the Japanese and the screens against the originals. Its fix was applied.
* The screens were run in the emulator and compared with the Japanese game, with random button presses on top to look for crashes.
* The judgement calls (the logo, the wording and the layout changes) were put on a decision page with screenshots, and I decided each one by hand.

**How to use it**

Choose **Manage Data**, then **New Entry**, and pick **Popularity** (popularity index) or **Win Odds**. Choose the racecourse, meeting, day, race and number of horses, enter the number for each horse, and then say which horses you want to bet on or skip.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: 3-pun Yosou - Umaban Club (Japan), CRC32 `CAFE0D2B`, SHA-1 `76643f3f3481f7e515a24482779870862dd8b373`.
2. Apply the patch to the original Japanese ROM with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `FA9887D2`.
3. Keep the `.gb` extension. The patched ROM is the same size as the original (64 KB) and uses the same MBC2 mapper with battery save.

The save format is unchanged. The v1.2 save check loaded all 12 races from a v1.1 save and verified the forecasts and picks.

**Download:** `3-pun-yosou-en-v1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/3-pun-yosou-v1.2).

**Secrets**

* No debug menu, sound test or cheat code was found.
* One unused prompt, "Which data?", is left in the game and never shown.

**Testing**

Scripted PyBoy runs covered all 11 tracks, both entry modes, every saved race and erase prompt, and what happens when you add a 13th race. The oldest race drops off the list. A separate Codex review compared the Japanese game with both English versions.

Not tested on real hardware.

Not played through by hand.

**Technical notes (for the curious)**

* The racecourse list is two columns instead of four, so every name fits in full.
* The header shows the meeting and day as `1-1`.
* The saved-race list marks popularity entries **P** and win odds entries **W**.

**Changelog**

* **v1.2** adds space after the cursor and clears the question behind the Results / Finish menu.
* **v1.1** shortened "Popularity Index" to "Popularity" so the heading fits inside its frame.
* **v1.0** was the first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
