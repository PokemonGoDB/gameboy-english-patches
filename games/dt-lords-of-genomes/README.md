# DT: Lords of Genomes (Game Boy Color) - AI English translation patch v1.0.1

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

* The whole script, 5,863 strings in all:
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
  * the three GET PASSWORD pictures.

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
* About 550 screens were compared side by side. Japanese text detection (OCR) and Japanese text-shape scans found no leftover Japanese except the name lines kept on purpose.
* The game was searched for debug menus, codes and unused content (see Secrets).
* The judgement calls were put on decision pages with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: DT - Lords of Genomes (Japan), CRC32 `42CEB854`, SHA-1 `66988a201f77cd4c33fb0a9b3981ff5831206c9d`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 4 MB, with CRC32 `1398D0CF` and SHA-1 `ceb52a433965c1f8c3d7dcdd4bc2249b2d7811ca`.
3. Keep the `.gbc` extension.

**Download:** `dt-lords-of-genomes-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/dt-lords-of-genomes-v1.0.1). Apply it to the original Japanese ROM, not to a v1.0-patched one.

**Known issues**

* Card names are limited to 10 characters, as in the original. Two 10-letter names side by side on a Battle Five VS card touch each other ("KomodoChamAirEspadon").
* On the Battle Five scoreboard, team names longer than the column are cut on the left, just as the Japanese cuts its katakana.
* The Hercules beetle keeps the ROM's own spelling "Herkles" on the card list and its card, while the text says "Hercules".
* The tiny labels on the battle panel touch the numbers below them, as the Japanese labels do.
* Battle Five VS over a link cable was not tested with two consoles. The extra chapter's text was reviewed but the chapter was not reached on screen in normal play.

**Technical notes (for the curious)**

* The game already draws its main text with a variable-width font. The patch adds Latin glyphs to that font and moves the English into free space. It repoints the text references: story text from the scene code, plus encyclopedia links, menus and help lines.
* Card names and other tile labels are fixed 10-cell fields drawn by one shared routine. They use a new Latin tile set.
* The picture text (Battle Five, results, ante screen, tutorial diagrams, passwords) is redrawn tile data. Some screens needed small code changes to load or clear the longer English labels.

**Changelog**

* **v1.0.1**: bug fix. In the card view (press START on a card in the Workshop lists), the first line of many card descriptions scrolled past before it could be read. Every description page now fits the 3-line window and waits for A, as in the Japanese. Thanks to the player who reported it.
* **v1.0**: first release.

**Sources consulted**

* Japanese text and official English names: the Game Boy Color ROM itself.
* The hidden card: The Cutting Room Floor's page on the game.
