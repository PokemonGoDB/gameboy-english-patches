# Jisedai Begoma Battle Beyblade (Game Boy Color) - AI English translation patch v1.0.1

**Jisedai Begoma Battle Beyblade** (次世代ベーゴマバトル ベイブレード) is Hudson's 1999 Beyblade role-playing game for the Game Boy Color, released only in Japan. You are Tyson, a boy in Bayside City, who collects Bits, builds up his Beyblades and battles his way through tournaments against other Bladers.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**Download:** `beyblade-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/beyblade-v1.0.1).

Apply the patch to the original Japanese game, even if you already play v1.0.

![Title screen, original and English](images/01-title.png)

![Title menu, original and English](images/02-menu.png)

![Name entry and the opening story](images/03-signup-and-story.png)

![Practice battle challenge](images/04-battle.png)

![Beyblade status and the Bit File](images/05-status-and-bit-file.png)

![Parts shop and BBS holder names](images/06-parts-and-bbs.png)

**What's translated**

* All the dialogue, menus, Bits, items, parts, opponents, battle messages and trades.
* The title screen, the drawn menu screens, special move cutscenes, tutorial pictures and the staff roll.
* An English name entry screen. Your name can be five letters long (the original allows four).
* The infrared mail program behind **Link** on the title menu.

**Names**

The hero is Tyson by default, as in the English anime, and you can change it. Beyblades and Bits use English names, and other characters mostly keep their Japanese ones.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* The English title lettering was drawn with OpenAI's Codex.
* An independent Claude reviewer checked the screens and the English, and its findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.
* Codex made the v1.0.1 fixes. A separate Codex review checked the rebuilt patch against the Japanese game.

**How to patch**

1. Get your own copy of the original Japanese ROM: Jisedai Begoma Battle Beyblade (Japan), CRC32 `9C56977E`, SHA-1 `fc2af4ebd10ca20158d231089a8378f6c4641329`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `5664568F` (SHA-1 `c7454f9e02ac1902c220c789d05ac90b5438641c`).
3. Keep the `.gbc` extension. The ROM grows from 2 MB to 4 MB.

**Secrets**

* **Soft reset:** A + B + Start + Select.
* One character claims that pressing Up, Up, Left, Left, Down, Down, Right, Right, A, B, A, B on the title screen does... nothing at all. It's a joke: there is no such code.
* **Link** on the title menu opens a whole infrared program made for Hudson's GB KISS system, with a file menu and **KISS MAIL**, a small mail writer that sends to another Game Boy Color or to a pager. It needs an infrared port, so most emulators can't run it.
* The game still carries the developers' test lines and sample records.

No debug menu, stage select or sound test was found.

## Changes since v1.0

- Adjacent lines stay separate in dialogue, item descriptions, parts shops, equipment selectors, Bit profiles and BBS listings.
- “Next” has a clear gap before the arrow on Status, BB Bank Withdraw, the Bit File list and Bit profiles.
- Buy Parts and Sell Parts show the correct TP balance and a single sign for each stat.
- Both BBS lists display holder names without repeating the first letters.
- The WBA Sign-Up heading stays centered from name entry through registration.
- Lowercase f now displays in player names. Two blank spaces on the name grid now enter + and /.
- The shooter terminal shows the whole saved name even when it contains ? or &. Its startup messages fit the screen.
- Four dialogue lines now wrap correctly with the widest five-letter names.
- Two battle challenges now stay on screen in full while you choose a response.
- Eight crystals now show the actual stat change instead of zero.

## Testing limits

The scripted new game reached the first practice launch. Tests also used
emulator states and seeded inventories to show specific entries and messages.
The two late challenges were checked in the practice window. The staff roll
was started separately.

- Not tested through the first 90 minutes, every lesson and mode, later story battles, tournaments or the ending in sequence.
- Not tested in every story or battle context, including alternate choices, special moves, evolution, results, ranks, stadiums, opponents and the waits on those screens.
- Not tested with a full party, bag or parts list, populated bank withdrawals, overflow or all equipment and item transfers.
- Not tested for all item effects, warp confirmation and arrival, conditional prompts, bulletin board searches, matchmaking or automatic saves.
- Not tested end to end for cable battles, trading, remote names, infrared mail, all editor modes, transfers or connection errors. Use the same English version on both systems.
- Not tested with Japanese saves or a Japanese link partner. Start a new game.
- Not tested again on every map, optional event, hidden record or the original Game Boy warning screen.
- Not tested on real hardware.
- Not played through by hand.

[Read the original v1.0 release notes](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/beyblade-v1.0).
