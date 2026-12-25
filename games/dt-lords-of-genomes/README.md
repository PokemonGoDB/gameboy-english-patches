# DT: Lords of Genomes (Game Boy Color) - AI English translation patch v1.0.2

**DT: Lords of Genomes** (DT ロード・オブ・ゲノム) is a card battle game released only in Japan, by Media Factory and Game Studio in 2001. In the near future, a secret nanomachine called "DT" lets its hosts synthesize creatures inside their own bodies. Spies from governments and corporations hunt for it, and "DT masters" fight each other with cards. You follow high-school student Takuma Sakaki after Dr. Awashima's vial makes him a master. The game has a story mode, free battles, the five-bout Battle Five mode and a shop. The Hyper Text encyclopedia holds about 1,800 entries, and each of the 199 cards has its own short "card novel".

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Prologue](images/01-prologue.png) ![Chapter select](images/02-chapter-select.png)
![Card entry](images/03-card-entry.png) ![Card novel](images/04-card-novel.png)
![Introduction](images/05-introduction.png) ![Battle](images/06-battle.png)
![Battle Five](images/07-battle-five.png) ![Battle Five bout](images/08-battle-five-bout.png)
![VS ante](images/09-vs-ante.png) ![Tutorial](images/10-tutorial.png)
![Shop](images/11-shop.png) ![Password](images/12-password.png)

**What's translated**

* The game's text, about 5,900 strings in all (Japanese drawn in pictures is redrawn in English too; the kana subtitle under the title logo is kept):
  * the story (prologue, chapters 1-10, both endings and the extra chapter);
  * every Hyper Text entry (card novels, people, terms, the History series, the introduction and all tutorials);
  * battle commentary and card effects;
  * Battle Five;
  * the shop, trade, deck and team editing, options, help lines and name entry.
* Card names, deck and team names, and the menus drawn in tiles.
* Graphics:
  * the title menu and main menus;
  * the chapter cards;
  * the battle panel labels;
  * the Battle Five screens (bout titles, BONUS cards, VS cards, Victory and Defeat);
  * the battle results (YOU WIN / YOU LOSE);
  * the VS ante screen;
  * the tutorial diagrams;
  * the three GET PASSWORD pictures;
  * the opening demo's story cards, the "To Part 2" card, the two bonus card screens and the staff roll.

**Names and presentation**

* The ROM already has a lot of official English: every card has an English name, and the encyclopedia and profiles give English spellings for most people and coined terms (Limerge, Reorg, DTam, Elixir, Macht...). The patch uses them. Where the ROM's spelling reads like a typo, a cleaner form was chosen on the decision page (Pamela Xu instead of "Pamelah", Brahm Bryce instead of "Brham'Bryce").
* **Japanese and English name lines are kept, as the game does it.** The original prints many names twice: encyclopedia headers and the battle profiles show the Japanese name line and then an English line. The patch keeps that layout: the original Japanese line stays, and the one English line underneath now uses this translation's spelling (for example パメラ・シュウ / Pamela Xu). The game made this presentation choice itself, and showing two English lines would make no sense. The katakana subtitle under the title logo is kept too.
* Card names fit in 10 characters, as in the original, so some are abbreviated on the card lists and in battle (KO Mouse, D.Beetle, K.Wombat). The full name is in each card's text and Hyper Text entry.

**Secrets**

* **Homepage passwords.** Three hidden "GET PASSWORD!!" pictures each give a keyword for the publisher's old homepage. When you earn one, the Option menu gains a PASSWORDS row that shows them again.
  * **YOGURT**: own 64 or more different cards.
  * **ROBERT**: beat all 19 Kagarimatsu teams in free battle.
  * **AMBIVALENT**: clear Part 1. At the end of chapter 5, answer "No" when asked whether to hear Bara's name.
* **Extra chapter.** Clear chapters 6 to 10 in one run without a continue (that is, without losing a story battle) to get an extra chapter with one more battle after chapter 10. If you do continue, the game shows the normal ending and a hint about the condition. The chapter select then offers the ending and, once played, the extra chapter.
* **Hidden Dr. Awashima card.** GameShark `01FF71C4` sets the cursor of Hyper Text > Cards to card 0, a placeholder card for Dr. Awashima ("There is no data for this card yet."). It is translated.
* **Unused content.** A ready-made deck named "Debug only" and two rental decks are in the ROM but can never be chosen. An unused Part 1 hint about clearing chapters 1-5 with your own deck and no continues is translated. No debug menu, button code or sound test was found.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking.
* Each line was translated, then revised by a second, independent Claude pass, and harmonised so names and repeated lines match.
* An independent Claude reviewer read the whole story and samples of every other kind of text against the Japanese, and its fixes were applied.
* Automatic checks cover:
  * every line's width in pixels against its window;
  * story pages: 6 lines per box, paged at sentence ends;
  * control codes and the agreed terms.
* Play routes in an emulator, run the same way on the original and the patched game, covered:
  * the title and name entry;
  * the prologue and story chapters through the chapter select;
  * all Hyper Text sections and tutorials;
  * free battles;
  * a full Battle Five match;
  * the shop, trade and deck and team editing;
  * the options and the secrets.
* About 550 screens were compared side by side for v1.0. That pass missed the pictured example screens inside the tutorials, which v1.0.2 translates.
* The game was searched for debug menus, codes and unused content (see Secrets).
* The judgement calls were put on decision pages with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: DT - Lords of Genomes (Japan), CRC32 `42CEB854`, SHA-1 `66988a201f77cd4c33fb0a9b3981ff5831206c9d`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 4 MB, with CRC32 `59D645B1` and SHA-1 `849589a025d808201e5644ee706dac12ba3d9f91`.
3. Keep the `.gbc` extension.

**Download:** `dt-lords-of-genomes-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/dt-lords-of-genomes-v1.0.2). Apply it to the original Japanese ROM, not to an already patched one.

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* In free Battle Five, during the rarity-star bonus the last letter of "Limerge" blinks together with the stars.
* The tutorial example screens shorten a few names to fit (Dr.K, T-02, Engr., Sond., Tong., Stego, Tort., Pomm.).
* Card names are limited to 10 characters, as in the original. Two 10-letter names side by side on a Battle Five VS card touch each other ("KomodoChamAirEspadon").
* On the Battle Five scoreboard, team names longer than the column are cut on the left, just as the Japanese cuts its katakana.
* The Hercules beetle keeps the ROM's own spelling "Herkles" on the card list and its card, while the text says "Hercules".
* The tiny labels on the battle panel touch the numbers below them, as the Japanese labels do.
* Battle Five VS over a link cable was not tested with two consoles.
* The readings of the staff names, in the staff roll and in the credits after the extra chapter, are best guesses.
* The second bonus card screen (the Tutor card, for a complete card collection) was checked in an emulator only by jumping straight to it.
* Two Hyper Text entries that nothing links to (a botanical garden and "Nanoplant") were checked only by opening them directly.
* The endings, the extra chapter, the staff roll, the "To Part 2" card and the first bonus card were reached in an emulator by forcing battle results, not by playing them. The new help lines and the Battle Five standings lines were not all seen on screen.

**What was not tested**

* Five new help and command lines (including "Draw card") were not seen on screen as listed commands.
* The new Battle Five standings lines (nine) and results lines (three) were not seen on screen.
* Four waiting messages for link play and trading were not seen on screen, and nothing was tested between two consoles.
* Some card-prize lines were not seen on screen and may not display properly. No code that uses them was found.
* A short line that flickers above "WhiteTiger" in the hand list for a few frames was not compared with the original.
* The story and battles were seen only in samples. The full card, profile and shop lists were not viewed one by one.
* Encyclopedia: for the repaired links, only the first page of each entry was viewed, opened directly and not by pressing the link. The check that text does not scroll away was not repeated on the entries since that repair.
* More Japanese text could still be hidden: the search for it did not cover everything.
* Line widths were not measured on screen in windows other than the card view.
* Two automatic screen checks were not run, there is no screen-by-screen sign-off list, and the last round of small fixes had no independent review.
* The staff-name spellings are guesses.

**Technical notes (for the curious)**

* The game already draws its main text with a variable-width font. The patch adds Latin glyphs to that font and moves the English into free space. It repoints the text references: story text from the scene code, plus encyclopedia links, menus and help lines.
* Card names and other tile labels are fixed 10-cell fields drawn by one shared routine. They use a new Latin tile set.
* The picture text (Battle Five, results, ante screen, tutorial diagrams, passwords) is redrawn tile data. Some screens needed small code changes to load or clear the longer English labels.

**Changelog**

* **v1.0.2**: bug fix.
  * Longer battle commentary lines were cut off at the edge of the window. All are now shortened to fit.
  * In the Battle Five tutorial, the cards on the VS screen show the habitat letters L, W, A and S instead of kanji.
  * The game no longer hangs at the end of chapter 5, at the question about Bara's name. Before this fix neither ending could be reached from there.
  * About 190 Hyper Text entries reached through links showed Japanese or lost their first lines. They are now in English from the start.
  * Two more Hyper Text entries, which nothing links to, were still in Japanese. They are now translated.
  * A small stray mark on the last page of the extra chapter's ending is gone.
  * Battle Five's standings lines between bouts and three of its results lines were half Japanese. Some help lines, the "Draw card" command and part of the extra chapter's credits had never been translated.
  * Hyper Text, Introduction and Primary Rules text no longer scrolls away before it can be read: it now waits for a button press.
  * Primary Rules topic titles that were still Japanese (6, 14 and 16-19, including the title page of topic 19) are translated.
  * In a duel, the "cost left to pay" label showed garbled letters, and the greyed "Battle start!" line was Japanese.
  * Labels that blink in the tutorial examples no longer turn into garbage.
  * The pictured example screens in the Primary Rules tutorials and in the Battle Five and ante tutorials still showed Japanese or garbled names. They are now in English. Small button and attack-type icons in the tutorial text are now inside their brackets instead of covering words, and the tutorial names the menu buttons as they are written.
  * Japanese that was left on screen is translated: the OK and Give up buttons and the student category in Battle Five, the screens shown when a battle ends by giving up or running out of cards, the VS Battle link failure screen, A. Horai's team line, several link and trade waiting messages (not all of them seen on screen), the "old data will be lost" warning on New Game over a save, and a battle-phase label in one tutorial picture.
  * Japanese drawn as pictures is redrawn in English: the opening demo's story cards, the staff roll, the "To Part 2" card between chapters 5 and 6, and the bonus card screens shown after the extra chapter and for a complete card collection.
  * The help line on "Try Again?" shows again, and the zeros after names on "Choose your master" are gone.
* **v1.0.1**: bug fix. In the card view (press START on a card in the Workshop lists), the first line of many card descriptions scrolled past before it could be read. Every description page now fits the 3-line window and waits for A, as in the Japanese. Thanks to the player who reported it.
* **v1.0**: first release.

**Sources consulted**

* Japanese text and official English names: the Game Boy Color ROM itself.
* The hidden card: The Cutting Room Floor's page on the game.
