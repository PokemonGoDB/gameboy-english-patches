# Kitchen Panic (Game Boy) - AI English translation patch v1.0

**Kitchen Panic** (キッチンパニック) is a 1991 Game Boy action game by Coconuts, released only in Japan. A boy called Chii asks God to shrink him so he can clear the bugs out of his mom's kitchen.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title, original and English](images/01-title.png)

![Intro, original and English](images/02-intro.png)

![Reward choice, original and English](images/03-reward.png)

![Before the last boss, original and English](images/04-god.png)

![Bonus game card, original and English](images/05-bonus.png)

![Kitchen shelf, original and English](images/06-shelf.png)

**What's translated**

* The title logo.
* The intro, both ending scenes, the staff list and the last screen.
* The reward choice and God's message before the last boss.
* The bonus card game's name card and its "miss" card.
* The labels drawn on the last stage's kitchen shelves.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game and redrew the lettering. The title logo and the bonus game card were redrawn from the originals by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, including all 25 rounds through the game's hidden round select. Nobody has played it through from start to finish, and real hardware is untested.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Kitchen Panic (Japan), CRC32 `909937CB`, SHA-1 `0e1b2f25c29ebabb1bc67737f3e47b263579423b`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `7FC82432`.
3. Keep the `.gb` extension. The patched ROM is the same size (128 KB) and uses the same MBC1 mapper.

**Download:** `kitchen-panic-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/kitchen-panic-v1.0).

**Secrets**

* **Round select:** on the title screen hold Down + Left + Start. Right changes the stage.
* **Soft reset:** A + B + Select + Start.
* No sound test or debug menu was found.
