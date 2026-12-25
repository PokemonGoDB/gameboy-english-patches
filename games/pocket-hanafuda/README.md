# Pocket Hanafuda (Game Boy Color) - AI English translation patch v1.1

**Pocket Hanafuda** (ポケット花札) is Bottom Up's 1999 hanafuda game for the Game Boy Color, released only in Japan. It has two classic games, **Hana-Awase** and **Koi-Koi**, played against a ladder of 13 computer opponents (5, 7, 10 or 12 rounds). Each opponent greets you with a line of their own; beat one and the next takes their seat.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What changed in v1.1**

In v1.0, a 10- or 12-round match could crash when round 9 began. This update fixes the crash in both games. It also translates the warning shown on a monochrome Game Boy and lines up scoring labels and the Chaff count with their numbers.

**[Download the v1.1 patch](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-hanafuda-v1.1)** and apply it to a clean Japanese copy. If you played v1.0, start again from the original ROM.

**What's translated**

* **Title logo:** redrawn as "POCKET / HANA FUDA" in the original's yellow, red and black.
* **Menus:** "Which game?" with Hana-Awase and Koi-Koi, and "How many rounds?" with 5, 7, 10 and 12 Rds.
* **Dialogue:** all 13 opponents' opening lines and the four dealer lines ("I'm the dealer!", "You're the dealer!" and so on), each opponent with their own voice.
* **Play:** every yaku popup (all 26 scoring entries across both games), the round banners (Round 1 to Round 12), the Koi-Koi / Stop! choice and its banners, the score boxes ("Total … pt") and the captured-cards count ("Chaff 5").
* Already in English in the original and left alone: PUSH START, the copyright line, GAME OVER and the numbers. The calligraphy printed on the cards is part of the card art and is not translated.

**Terms**

There is no official English release, so the terms follow common English hanafuda usage and match the [Hanafuda Shiyouyo](https://github.com/PokemonGoDB/wonderswan-english-patches/blob/main/games/hanafuda-shiyouyo/README.md) patch: Five Lights, Four Lights, Seven and Six Ribbons, Blue Ribbons, Poetry Ribbons, Grass Ribbons, Sugawara, Drinking, Pine, Paulownia & Moon, Boar Deer Butterfly, Moon Viewing, Flower Viewing, Wisteria / Rain / Paulownia Set, Animals, Ribbons and Chaff. Koi-Koi and Hana-Awase keep their names, 勝負 (ending the round) is "Stop!", and both score units (点 and 文) are "pt".

**Translation and testing**

Claude translated the game and built the original patch. The owner reviewed screenshots and approved all eight translation decisions, including the title logo, scoring terms and opponent voices. Codex corrected label alignment for v1.1. A separate Codex review checked the final build against the Japanese game.

Scripted emulator tests completed 5, 7, 10 and 12 rounds in both games from power-on. Additional tests used controlled scores and opponent selections to check all 13 opponents and both endings. The tests also displayed every scoring popup, checked both captured-card views and verified the warning on a monochrome emulator.

Not tested on real hardware.
Not played through by hand.

No debug menu, cheat code or sound test was found.

**Changelog**

* **v1.1** fixes the round 9 crash, translates the Game Boy Color warning and corrects label alignment.
* **v1.0** was the first release.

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

6. Round 9

   ![Round 9](images/v1.1/06-round-banner.png)

7. Koi-Koi: a yaku popup (Moon Viewing)

   ![Koi-Koi: a yaku popup (Moon Viewing)](images/v1.1/07-yaku-popup.png)

8. Koi-Koi or Stop?

   ![Koi-Koi or Stop?](images/08-koikoi-or-stop.png)

9. Koi-Koi!

   ![Koi-Koi!](images/09-koikoi-banner.png)

10. Stop!

   ![Stop!](images/10-stop-banner.png)

11. Round score

   ![Round score](images/v1.1/11-round-score.png)

12. Running total

   ![Running total](images/v1.1/12-total.png)

13. Six Ribbons

   ![Six Ribbons](images/v1.1/13-six-ribbons.png)

14. Yaku popup with the widest value: Five Lights, 200 pt

   ![Yaku popup with the widest value: Five Lights, 200 pt](images/v1.1/14-five-lights.png)

15. Hana-Awase yaku: Pine, Paulownia & Moon

   ![Hana-Awase yaku: Pine, Paulownia & Moon](images/v1.1/15-pine-paulownia-moon.png)

16. Captured cards: the Chaff count

   ![Captured cards: the Chaff count](images/v1.1/16-captured-cards-chaff.png)

17. Game Boy Color warning

   ![Game Boy Color warning](images/v1.1/17-warning.png)

**How to patch**

Apply `pocket-hanafuda-en-1.1.bps` to an unpatched copy of Pocket Hanafuda (Japan) with Floating IPS, beat or ROM Patcher JS. Keep the `.gbc` extension and play on a Game Boy Color or compatible emulator.

| File | CRC32 | SHA-1 |
| --- | --- | --- |
| Japanese original | `AF0C51B8` | `339e97a223da844efe889e18eaced20756b0ba28` |
| English v1.1 | `132F1139` | `d6b8aa1d04536c4b800f83875aa8f95faaa73456` |

**Technical notes**

The v1.0 patch stored the round 9 banner three bytes too early. The rounds menu overwrote its length. The banner now starts immediately after the menu, and the build checks all 35 relocated records.

The dialogue uses 159 distinct 16×16 picture cells in bank 8. Two small code hooks handle glyph lookup and layout. The menu and title graphics fit the original tile budgets. The patch preserves the 256 KB ROM size and updates both checksums.
