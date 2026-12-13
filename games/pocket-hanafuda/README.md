# Pocket Hanafuda (Game Boy Color) - AI English translation patch v1.0

**Pocket Hanafuda** (ポケット花札) is Bottom Up's 1999 hanafuda game for the Game Boy Color, released only in Japan. It has two classic games, **Hana-Awase** and **Koi-Koi**, played against a ladder of 13 computer opponents (5, 7, 10 or 12 rounds). Each opponent greets you with a line of their own; beat one and the next takes their seat.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** redrawn as "POCKET / HANA FUDA" in the original's yellow, red and black.
* **Menus:** "Which game?" with Hana-Awase and Koi-Koi, and "How many rounds?" with 5, 7, 10 and 12 Rds.
* **Dialogue:** all 13 opponents' opening lines and the four dealer lines ("I'm the dealer!", "You're the dealer!" and so on), each opponent with their own voice.
* **Play:** every yaku popup (all 21 Hana-Awase and Koi-Koi yaku with their points), the round banners (Round 1 to Round 12), the Koi-Koi / Stop! choice and its banners, the score boxes ("Total … pt") and the captured-cards count ("Chaff 5").
* Already in English in the original and left alone: PUSH START, the copyright line, GAME OVER and the numbers. The calligraphy printed on the cards is part of the card art and is not translated.

**Terms**

There is no official English release, so the terms follow common English hanafuda usage and match the [Hanafuda Shiyouyo](https://github.com/PokemonGoDB/wonderswan-english-patches/blob/main/games/hanafuda-shiyouyo/README.md) patch: Five Lights, Four Lights, Seven and Six Ribbons, Blue Ribbons, Poetry Ribbons, Grass Ribbons, Sugawara, Drinking, Pine, Paulownia & Moon, Boar Deer Butterfly, Moon Viewing, Flower Viewing, Wisteria / Rain / Paulownia Set, Animals, Ribbons and Chaff. Koi-Koi and Hana-Awase keep their names, 勝負 (ending the round) is "Stop!", and both score units (点 and 文) are "pt".

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and all the hacking: the dialogue is drawn from 16x16 glyph pictures, so the English is rendered in a 12-dot font into new glyph cells in the cartridge's empty space, with two small code hooks; every label picture was redrawn, and the menu and title screens were decoded, the Japanese lettering replaced by the rebuilt background pattern, and the screens re-tiled within their original tile budgets.
* The translation was drafted and then reviewed by separate Claude passes, and a separate, independent Claude reviewer checked every word and screen against the Japanese; its findings were fixed.
* On screen: the English and Japanese ROMs were played side by side from power-on with the same inputs; every dialogue line, every yaku popup (also with the widest value, 200), both menus, the title, the Koi-Koi choice and banners, the score boxes and the Hana-Awase totals were checked.
* The judgement calls (logo, yaku names, menus, Stop!, the units, the Chaff label, the opponents' voices and one suggestive line) were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Choosing the game: Hana-Awase or Koi-Koi

   ![Choosing the game: Hana-Awase or Koi-Koi](images/02-mode-menu.png)

3. How many rounds?

   ![How many rounds?](images/03-rounds-menu.png)

4. The first opponent's opening line

   ![The first opponent's opening line](images/04-opponent-line.png)

5. Choosing the dealer

   ![Choosing the dealer](images/05-dealer-line.png)

6. Round banner

   ![Round banner](images/06-round-banner.png)

7. Koi-Koi: a yaku popup (Moon Viewing)

   ![Koi-Koi: a yaku popup (Moon Viewing)](images/07-yaku-popup.png)

8. Koi-Koi or Stop?

   ![Koi-Koi or Stop?](images/08-koikoi-or-stop.png)

9. Koi-Koi!

   ![Koi-Koi!](images/09-koikoi-banner.png)

10. Stop!

   ![Stop!](images/10-stop-banner.png)

11. Round score

   ![Round score](images/11-round-score.png)

12. Running total

   ![Running total](images/12-total.png)

13. Hana-Awase: final totals

   ![Hana-Awase: final totals](images/13-hana-awase-final-total.png)

14. Yaku popup with the widest value: Five Lights, 200 pt

   ![Yaku popup with the widest value: Five Lights, 200 pt](images/14-five-lights.png)

15. Hana-Awase yaku: Pine, Paulownia & Moon

   ![Hana-Awase yaku: Pine, Paulownia & Moon](images/15-pine-paulownia-moon.png)

16. Captured cards: the Chaff count

   ![Captured cards: the Chaff count](images/16-captured-cards-chaff.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Pocket Hanafuda (Japan)" (CRC32 AF0C51B8, SHA-1 339e97a223da844efe889e18eaced20756b0ba28) with Floating IPS, beat or ROM Patcher JS: `pocket-hanafuda-en-1.0.bps`; the result should be CRC32 BC4A428F (SHA-1 ad0c9fb994bd591dd24fffa7644d976d27d829fe).

The ROM keeps its size (256 KB). It's a Game Boy Color game, so keep the .gbc extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `pocket-hanafuda-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-hanafuda-v1.0).

**Known issues**

* It hasn't been played start to finish by a person, and only the first opponent was reached in testing (every line was checked in the dialogue box, but not with each opponent's own portrait). If you find leftover Japanese or anything broken, please tell me where it happened.
* The opponents' animal-flavoured voices are guesses from their lines (they seem to follow the zodiac); if a voice doesn't match its portrait, let me know.
* The "Chaff" count on the captured-cards screen was checked by loading its new picture into that screen, not reached in play.
* Short spaces put some yaku names on two small lines (for example "Moon / Viewing").

**Technical notes (for the curious)**

* Dialogue strings in bank 6 are lists of glyph codes; each glyph is a 16x16 picture. The patch renders each English line, cuts it into 16x16 cells, de-duplicates them into 158 codes in the empty bank 8, and hooks the glyph lookup (the original lookup doubled the code in 8 bits, so codes past 127 would wrap) and the per-glyph layout.
* Full-screen pictures (menus, title) are stored as a width/height header, an (attribute, tile) map and raw tiles. The patch decodes them to colour indices, rebuilds the background pattern under the old letters by majority vote, draws the English and re-cuts the tiles, merging duplicates (also flipped copies) so each screen stays within its original tile count.
* The patched ROM's header and global checksums are updated.
