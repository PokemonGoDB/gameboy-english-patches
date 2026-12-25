# Pocket Love 2 (Game Boy) - AI English translation patch v1.0.3

**Pocket Love 2** (ポケットラブ2) is KID's 1998 high-school dating sim for the Game Boy, with Super Game Boy support, released only in Japan. It starts on Valentine's Day weekend with an unsigned letter in your shoe locker. From there you plan each week's study, club, part-time job and rest, raise your stats, shop, phone the girls, ask them out and give them presents, for about a year of school.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Valentine's Day](images/01-valentine.png) ![The letter](images/02-letter.png)
![Weekly schedule](images/03-schedule.png) ![Phone call](images/04-phone-call.png)
![Profile](images/05-profile.png) ![Relationship chart](images/06-relationships.png)
![Shop](images/07-shop.png) ![Background signs](images/09-signs.png)

Super Game Boy border:

![Super Game Boy border](images/08-sgb-border.png)

**What's translated**

* The whole script: 7,084 messages, including dates, phone calls, gifts, school events, choices, endings and staff credits.
* Menus and system text: name and birthday entry, the weekly schedule, clubs and part-time jobs, shops, belongings, the girls' profiles, the phone, save, load and delete, the sticker booth and sticker album.
* A variable-width English font. Name entry takes Latin letters, up to 6 for each name.
* Graphics: the title logo, the Super Game Boy border logo and the Japanese signs painted into the background pictures.

There was no earlier English release, so the spellings of the girls' names were chosen for this patch and approved by hand. The game's parody brand names stay parodies (Naike, Laike, Lowvi's, J-Shock, Domicom).

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: the font, a 2 MB ROM with room for the English, and the redrawn graphics.
* The script was revised in a second pass and read by an independent Claude reviewer against the Japanese, and its fixes were applied.
* An automated playthrough ran from the first day to the staff credits with a check for lines cut off by the game's limited text memory. Menus, phone calls, shops, saving and the other side screens were checked in an emulator, and a second reviewer checked the screenshots.
* The game was searched for debug menus and secrets. It holds a developer variable editor that nothing in the game calls (it shows only numbers) and a sticker album that appears after you finish the game. No cheat code or sound test was found.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**How to patch**

1. Get your own copy of the original Japanese ROM: Pocket Love 2 (Japan), CRC32 `9F8440B5`, SHA-1 `b35c25ae2a621748abb68a7c2fc7a3c7927467e8` (1 MB, Super Game Boy enhanced).
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 2 MB, with CRC32 `45F1AE95` and SHA-1 `ad10342efef078580601d10d49bac71c5cc4768d`.
3. Keep the `.gb` extension.

**Download:** `pocket-love-2-en-1.0.3.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-love-2-v1.0.3).

**Known issues**

* The endings were checked by jumping to each one in an emulator, not by playing a full year for every girl.
* The names on the relationship chart use a very small font so that each fits under its portrait.
* A few menu and phone-call labels are spaced out more widely than the rest of the text.
* The game can link to a CD for voice tracks. The text for this is translated, but the link to a CD player itself was not tested.

Not tested on real hardware.

Not played through by hand. The playthrough from the first day to the credits was scripted.

**Technical notes (for the curious)**

* The patch adds a variable-width English font drawn into background tiles as each line appears, and moves the English script into new ROM banks.
* When a screen is running short of free tiles, dialogue turns the page early so that no line is cut off.
* Background signs are redrawn pictures stored in new banks.

**Changelog**

* **v1.0.3**: the school newspaper shown after losing the tournament is now in English; two quit choices for the clubs and the job are corrected; a movie listing in the town magazine is translated; two lines no longer run onto the window frame; the station on the town map is labelled better; two signs are tidied; two lines in the opening no longer show pieces of the next picture as the background changes (a fault since v1.0); the opening keeps step with the CD voice track; punctuation, shouts and a few lines are polished. Saves from earlier versions work.
* **v1.0.2**: phone calls show your whole last name instead of its first four letters; the map that opens a date reads "Today with ..." without a stray letter, and the figure marking the place is back on the map. Saves from earlier versions work.
* **v1.0.1**: fixed a rare fault that could garble a word of the English text while it was being drawn. Saves from v1.0 work.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy ROM itself.
