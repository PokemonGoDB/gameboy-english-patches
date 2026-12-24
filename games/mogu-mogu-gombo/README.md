# Mogu Mogu Gombo (Game Boy) - AI English translation patch v1.0

**Mogu Mogu Gombo: Legend of Super Cooking** (モグモグGombo 遥かなる超料理伝説) is Bandai's 1995 cooking RPG for the Game Boy, tied to a Japanese TV show, with Super Game Boy support, released only in Japan. Mogu sets out to find their mother, gathering ingredients and recipes and feeding what they cook to friends and monsters.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/01-title.png)

![Name entry, original and English](images/02-name-entry.png)

![A new friend, original and English](images/03-dialogue.png)

![Battle menu, original and English](images/04-battle.png)

![Shop, original and English](images/05-shop.png)

![Super Game Boy border, original and English](images/06-super-game-boy.png)

**What's translated**

* The title screen and the Super Game Boy border ribbon.
* The whole story, every conversation and the battle messages.
* The menus, name entry (now up to eight letters) and all ingredient, dish and monster names.
* Kitchen Mode's eight real recipes and the staff roll.
* Text uses a proportional font.

There is no official English release of this game, so the English names are new.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the game. The title screen and border ribbon were redrawn from the originals by a second AI model (Codex).
* A second pass went over the script, and an independent reviewer checked the English against the Japanese and the screens against the originals.
* Every dialogue message was rendered in the game's text box. Many screens were reached by forcing the game into them. Nobody has played it through from start to finish, and real hardware is untested.
* The title screen, border ribbon and names were put on a decision page with screenshots, and I approved them by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Mogu Mogu Gombo - Harukanaru Chou Ryouri Densetsu (Japan), CRC32 `85C984F2`, SHA-1 `a4524d11f2a86e28bc319335b5c05ea6550b26e1`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `6BC1B015`.
3. Keep the `.gb` extension. The patched ROM is larger (512 KB instead of 256 KB) and uses an MBC1 cartridge type instead of MBC2.
4. **Saves made with the Japanese game do not carry over**, because the save type changes. Start a new game.

**Download:** `mogu-mogu-gombo-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/mogu-mogu-gombo-v1.0).

**Secrets**

Finishing the game adds **Kitchen Mode** to the title screen, with step-by-step instructions for eight real dishes. The title menu also has a **Cooking Timer** from the start, and holding A, B, SELECT and START together resets the game. No debug menu, sound test or button cheats were found.
