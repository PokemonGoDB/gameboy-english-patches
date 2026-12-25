# Super Momotarou Dentetsu II (Game Boy) - AI English translation patch v1.0

**Super Momotarou Dentetsu II** (スーパー桃太郎電鉄II, "Super Momotaro Railway II") is Hudson's 1994 railway board game for the Game Boy. Up to four players roll dice around a map of Japan, race to the destination station, buy up properties, play cards and try to shake off Bonby, the god of poverty. It was released only in Japan, and I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the story, event and menu text**, with a new variable-width font.
* **All station, property and card names.** Money is shown in yen with M for millions.
* **The name entry screen**, now with English letters and names of up to eight characters.
* **Drawn Japanese:** the title logo, the map signs, the step counter, the calendar pages, the news backdrop, the award banners, the computer opponents' cards, the baseball scoreboard and victory banner.
* The names follow the series: Momotaro, Bonby, King Bonby, Kintaro, Urashima, Princess Yasha, Ashura and Enma.

**Secrets**

* I found no debug menu, sound test or button codes.
* The turn menu's *Tricks* entry is a normal part of the game and is translated.
* The game holds staff roll lines that I found no way to reach. They're translated anyway.
* One set of animation graphics holds a small "Best in Japan" (日本一) flag that I never saw on screen. It reads "No1" now.

**Small changes**

When you set up a subsidiary, a roulette changes the first letter of its name. In Japanese it runs through kana. In English it runs through letters and symbols.

On the baseball scoreboard, six long station names are shortened to fit the name column (for example *Shimono.* for Shimonoseki).

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation and hacking.
* A separate Claude reviewer read the English against the Japanese and played the patched game.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry

   ![Name entry](images/02-names.png)

3. Your turn

   ![Your turn](images/03-turn.png)

4. Choosing computer opponents

   ![Choosing computer opponents](images/04-opponents.png)

5. PBS News

   ![PBS News](images/05-news.png)

6. Year-end awards

   ![Year-end awards](images/06-award.png)

7. Calendar

   ![Calendar](images/07-calendar.png)

8. Cards

   ![Cards](images/08-cards.png)

9. Station properties

   ![Station properties](images/09-station.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Super Momotarou Dentetsu II (Japan), CRC32 `E8B4891F`, SHA-1 `4974d8e868cc359dca73312749b71b0f163df92e`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `2BF4BE88` (SHA-1 `6ec4b465c13b0b1f7212a235a5f144e7d5de9358`).

**Download:** `super-momotarou-dentetsu-2-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/super-momotarou-dentetsu-2-v1.0).

**Known issues**

* Not tested on real hardware.
* Not played through by hand.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
