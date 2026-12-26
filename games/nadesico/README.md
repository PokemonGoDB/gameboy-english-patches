# Kidou Senkan Nadesico: Ruri Ruri Mahjong (Game Boy Color) - AI English translation patch v1.2

**Martian Successor Nadesico: Ruri Ruri Mahjong** (機動戦艦ナデシコ ルリルリ麻雀, *Kidou Senkan Nadesico - Ruri Ruri Mahjong*) is King Records' 1999 Game Boy Color mahjong game based on the anime, released only in Japan. A New Captain Contest turns into a shipwide mahjong tournament, and Captain Yurika Misumaru has to tour the Nadesico, chat with the crew and win enough stars to keep her seat. It also has free and link play, a trading card corner and the Naze Nani Nadesico mahjong lessons.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. I make the release decisions. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen, original and English](images/title.png)

![Setup, rule and game settings, original and English](images/01-menus.png)

![The opening, the save prompt and a conversation, original and English](images/02-story.png)

![Character select and a mahjong match, original and English](images/03-mahjong.png)

![The shipboard menu and the Naze Nani Nadesico segment, original and English](images/04-ship.png)

**What's translated**

* The whole story and every conversation, free match banter and voice line bubbles, choices and endings.
* Menus, rule and game settings, the mahjong table, calls, hand names and scoring.
* The mahjong lessons, the trading cards and the staff credits.
* Artwork with Japanese writing in it, and an English subtitle on the title screen. The series logo and the Naze Nani Nadesico segment logo stay in Japanese.

Names follow the official English release of the anime (Yurika Misumaru, Ruri Hoshino, Inez Fressange and so on).

Seven staff names in the credits have unconfirmed readings. We used Kaita Hamamoto (浜本塊太), Ryo Nakaji (中路亮), Shinji Tachikawa (立川伸治), Jin Murakami (村神仁), Masayasu Hirotomi (広富正康), Satoru Higashida (東田悟) and Toshinobu Kondo (近藤敏信).

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the English from the Japanese in the ROM, built the variable-width font and redrew the artwork.
* Codex also fixed layout, the Game Over sprite and an unused diagnostic for v1.2.
* The English title lettering was drawn with OpenAI's Codex, following the Japanese original.
* Independent reviewers checked the text against the Japanese and the screens side by side, and their fixes were applied.
* Automatic checks ran every line and every choice option in the game's own script engine, checked that every line fits its box, and played the tournament from a new game. Separate scripts checked both endings.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**Secrets and unused content**

The whole ROM was searched for debug menus, cheat codes, sound tests and cut content. The text in all of them is translated.

* **Developer menu.** Under "Stars", a developer menu can view every character's stars and luck and change their luck. The retail game keeps it switched off.
* **Test Mode.** A hidden eighth title menu item that nothing in the game turns on. It plays the staff credits.
* **Match skipper.** A developers' switch that asks before each story match whether to count it as a win, loss or draw.
* The optional **Debug Edition** below turns on all three. After the opening it asks whether to play mahjong; choose "Don't play mahjong" to skip the story matches.
* **Unused content:** a sound test screen with a grumbling note from a developer, a debug status screen, and a strip mahjong joke that no path in the game reaches. All are left unreachable.

**How to patch**

1. Get your own copy of the original Japanese ROM: Kidou Senkan Nadesico - Ruri Ruri Mahjong (Japan), CRC32 `6427CD7A`, SHA-1 `7f3f408f3835bc8aa9312ba76374436bfbe136fe`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `43A0FCC6` and SHA-1 `5e64acf05a440e85ea70112a75de78ce32dd4a54`.
3. Keep the `.gbc` extension. The game only runs on a Game Boy Color.

The optional Debug Edition is the same English game with the developers' menus and match skipper switched on. Apply it to the original Japanese ROM instead of the main patch, not on top of it. Its patched ROM has CRC32 `E5E5DADD` and SHA-1 `86f885cffc12aa1e0a4d1cd61e38a913534206b6`.

**[Download the v1.2 patches](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nadesico-v1.2)**

* Standard edition `nadesico-en-1.2.bps`
* Debug Edition `nadesico-en-debug-1.2.bps`

**Testing**

* Scripted matches covered free play and the tournament. The ending checks used the developers' match shortcut or started directly at the ending.
* Emulated cable matches paired English with both English and Japanese. All six Pocket Printer cards matched the Japanese printouts.
* Not played through by hand.
* Not tested on real hardware.

**Changelog**

* **v1.2** for both editions
  * In Debug Edition, the subtitle stays visible when Continue and Test Mode appear together.
  * Restored spaces after button prompts in 24 conversations.
  * One button press now advances Harumi’s challenge after you tell her “Not really...”.
  * The developer menu now shows event progress in three pages of 20 values each.
  * “The End” appears below the Game Over lettering. The original Japanese sprites used to cover it.
  * Translated the missing module message and put long place names on their own line in an unused developer script.

* **v1.1**: both editions.
  * The row of red "T"s along the bottom of every winning-hand panel is gone.
  * Seven hand names that showed as a blank line (Chanta, Chinitsu, Chiitoitsu, Chankan, Chiihou, Chinroutou,
    Chuuren) now appear.
  * Hand names and ship place names are easier to read ("Yakuhai" no longer looks like "Takuhai", "Tsumo" and "Room" have a real "m").
  * The third Sound setting reads "SFX" instead of "Sound".
  * The "tomato" and "newspaper" quips, said when a wait reads the same both ways, are now "racecar" and "kayak".
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the official English release of *Martian Successor Nadesico*.
