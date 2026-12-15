# Versus Hero: Kakutou Ou e no Michi (Game Boy) - AI English translation patch v1.0

**Versus Hero: Kakutou Ou e no Michi** (バーサスヒーロー 格闘王への道, "Versus Hero: The Road to Fighting King") is Banpresto's 1992 Game Boy fighting game, released only in Japan. Six super-deformed heroes from three Japanese franchises face off: Gundam F91 and Knight Gundam, Kamen Rider Black RX and Kamen Rider V3, and Ultraman Great and Ultraman Taro. Fight through a single or a tag tournament to become world champion, or link two Game Boys for one-on-one and 3-on-3 team matches. This is the first English patch for it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

The game has very little text, almost all of it in pictures, so the patch is mostly redrawn graphics:

* **Title logo:** VERSUS HERO, hand-drawn in the original logo's chrome style, with the subtitle ROAD TO FIGHTING KING.
* **Mode menu:** SINGLE and TAG, and the SINGLE TOURNAMENT and TAG TOURNAMENT banners.
* **Character names** on the select, winner and champion screens, and the WORLD CHAMPION banner.
* **Link-cable VS mode:** the menus (SINGLE / 3 VS 3, 1-ROUND / 3-ROUND, TEAM / TAG), the four match banners (1 ROUND, BEST OF 3, 3 VS 3 TEAM BATTLE, 3 VS 3 6-MAN TAG MATCH) and the 3-on-3 team order (1ST, 2ND, 3RD).
* The 1P ONLY / VS PLAY menu, the WINNER and LOSER signs and the copyright line were already in English and are unchanged.

**Names**

The heroes' official English names, shortened on screen where the game's labels are short: F91 (Gundam F91), KNIGHT (Knight Gundam), RX (Kamen Rider Black RX), V3 (Kamen Rider V3), GREAT (Ultraman Great), TARO (Ultraman Taro). English uses capitals only, like the game's own English text.

**Secrets**

* No debug menu, sound test, cheat code or hidden character was found. Every button check in the ROM was traced.
* One unused banner, TAG CHAMPION, is in the ROM but never shown (both tournaments end on WORLD CHAMPION). It is translated anyway.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking: the game's tiles are compressed, so the patch decodes them, draws the English, re-encodes them and places them in free space.
* An independent Claude reviewer checked every screen against the Japanese; its findings were fixed.
* On screen: the title, menus, banners, select screens, fights, winner and champion screens were captured in an emulator (PyBoy) in Japanese and English. Automatic text recognition and template matching over about 1,400 English screens found no Japanese left.
* The judgement calls (the logo, the menu words, the names) were shown with screenshots and decided by hand. The title logo was redrawn by hand twice until it matched the original's style.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Mode menu

   ![Mode menu](images/02-menu.png)

3. Tournament banners

   ![Tournament banners](images/03-banners.png)

4. Character select

   ![Character select](images/04-select.png)

5. Champion and tag winner screens

   ![Champion and tag winner screens](images/05-winner.png)

6. Link-cable VS menus

   ![Link-cable VS menus](images/06-vs-menus.png)

7. Link-cable match banners

   ![Link-cable match banners](images/07-vs-banners.png)

8. 3-on-3 team order

   ![3-on-3 team order](images/08-team-order.png)

**How to patch**

Apply the BPS file to the Japanese ROM "Versus Hero - Kakutou Ou e no Michi (Japan)" (CRC32 449CF2E4, SHA-1 ac60beecccea7537ad6c6779176d92056c1436fe) with Floating IPS, beat or ROM Patcher JS: `versus-hero-en-1.0.bps`. The result should be CRC32 A4702690 (SHA-1 abd2b3abd18493b22176ff9389a6c8a3c27a574d).

The ROM keeps its size (128 KB). It's a Game Boy game, so keep the .gb extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `versus-hero-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/versus-hero-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Fights, winner and champion screens were reached in the emulator with a test setup that keeps the opponent's health low.
* VS PLAY needs two Game Boys and a link cable. Its screens were rendered from the game's own data with its loaders, not tested in a live link session.

**Changelog**

* **v1.0**: first release.

**Technical notes (for the curious)**

* Tiles are compressed with a per-tile codec (blank, raw, masked, and masked with a row XOR; decoder at 00:09A9). The patch's encoder reproduces the originals byte for byte, and the new tiles and tile maps go into free space in banks 1 and 7 through the game's own tile and map records.
* The tournament banners are split between the background and the window layer, overlapping by one pixel column, and were redrawn to match that split.
* Odd-length names (F91, GREAT) can't be centred under a portrait on the tile grid, so they get their own tiles drawn half a tile to the right.
* The patched ROM's header and global checksums are updated.
