# Super Mashin Hero Wataru: Mix-Up Monsters 2 (Game Boy) - AI English translation patch v1.0.1

**Mix-Up Monsters 2** (超魔神英雄伝ワタル まぜっこモンスター2, Chou Mashin Eiyuu Den Wataru: Mazekko Monster 2) is a Game Boy monster-raising game by Banpresto, the sequel to [Mix-Up Monsters](https://swanrevival.com/gameboy/chou-mashin-eiyuu-den-wataru-mazekko-monster/), based on the Mashin Hero Wataru anime and released only in Japan. You keep MonPets in Pet Bottles, gather food across the land, feed them, fuse them into new kinds, fill three Dexes and trade with a friend.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title menu, original and English](images/01-title.png)

![Series logo, original and English](images/02-series-logo.png)

![Opening, original and English](images/03-intro.png)

![Player select, original and English](images/04-player-select.png)

![Name entry, original and English](images/05-name-entry.png)

![Village map, original and English](images/06-map.png)

![MonPet Dex, original and English](images/07-monpet-dex.png)

![MonPet memo, original and English](images/08-memo.png)

![Food Dex, original and English](images/09-food-dex.png)

**What's translated**

* The title logo, the series logo, the maps and the place signs.
* The story, Obaba's explanations, the link trade and every other message.
* The menus, status, storage and Dex screens.
* All 100 MonPets with their memos, the 64 foods with their recipes and tips, and the 16 items.
* The name entry screen, now with English letters, lower case, numbers and signs.
* The staff roll.

There are no official English names for this game. Names shared with the first game match its patch, and the new ones are new.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game. The logos were redrawn from the originals by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* Every message and every Dex page was viewed in the emulator, and MonPet and food trades were tested on two linked emulated Game Boys. Some screens were reached by forcing the game into them. Nobody has played it through from start to finish, and real hardware is untested.
* The title screens were put on a decision page with screenshots, and I approved them by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Chou Mashin Eiyuu Den Wataru - Mazekko Monster 2 (Japan) (SGB Enhanced), CRC32 `E5520693`, SHA-1 `54d2672d9720fa4322a7a45244aa898d321c1dd1`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `E20557B9`.
3. Keep the `.gb` extension. The patched ROM is larger (1 MB instead of 512 KB) and uses the MBC5 mapper. It keeps the same kind of save.

**Download:** `wataru-mazekko-2-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/wataru-mazekko-2-v1.0.1). Apply it to the original Japanese ROM, not to a v1.0-patched one.

**Good to know**

* A save from the Japanese game loads in the English one. A name typed in Japanese stays in Japanese.
* The link cable is used for trading MonPets, food and items.

**Secrets**

No button codes or sound test were found. Two leftover developer screens, a MonPet animation viewer and a screen selector, are still in the game but no button input reaches them.

**Changelog**

* **v1.0.1**: fixes garbled lists when turning the contents pages of the MonPet Dex and Food Dex, and puts the Item Dex contents back in the game's order. A save made with v1.0 carries over.
* **v1.0**: first release.
