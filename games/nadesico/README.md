# Kidou Senkan Nadesico: Ruri Ruri Mahjong (Game Boy Color) - AI English translation patch v1.1

**Martian Successor Nadesico: Ruri Ruri Mahjong** (機動戦艦ナデシコ ルリルリ麻雀, *Kidou Senkan Nadesico - Ruri Ruri Mahjong*) is King Records' 1999 Game Boy Color mahjong game based on the anime, released only in Japan. A New Captain Contest turns into a shipwide mahjong tournament, and Captain Yurika Misumaru has to tour the Nadesico, chat with the crew and win enough stars to keep her seat. It also has free and link play, a trading card corner and the Naze Nani Nadesico mahjong lessons.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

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

**How it was made: AI translation, independent checks, human decisions**

* Claude wrote the English from the Japanese in the ROM, built the variable-width font and redrew the artwork.
* The English title lettering was drawn with OpenAI's Codex, following the Japanese original.
* Independent reviewers checked the text against the Japanese and the screens side by side, and their fixes were applied.
* Automatic checks ran every line and every choice option in the game's own script engine, checked that every line fits its box, and played the story from a new game to the ending.
* The judgement calls were put on a decision page with screenshots, and I decided each one.

**Secrets and unused content**

The whole ROM was searched for debug menus, cheat codes, sound tests and cut content. The text in all of them is translated.

* **Developer menu.** Under "Stars", a developer menu can view every character's stars and luck and change their luck. The retail game keeps it switched off.
* **Test Mode.** A hidden ninth title menu item that nothing in the game turns on. It plays the staff credits.
* **Match skipper.** A developers' switch that asks before each story match whether to count it as a win, loss or draw.
* The optional **Debug Edition** below turns on all three. After the opening it asks whether to play mahjong; choose "Don't play mahjong" to skip the story matches.
* **Unused content:** a sound test screen with a grumbling note from a developer, a debug status screen, and a strip mahjong joke that no path in the game reaches. All are left unreachable.

**How to patch**

1. Get your own copy of the original Japanese ROM: Kidou Senkan Nadesico - Ruri Ruri Mahjong (Japan), CRC32 `6427CD7A`, SHA-1 `7f3f408f3835bc8aa9312ba76374436bfbe136fe`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `AC7C5E38` and SHA-1 `dd82837737ad7ec37bf3bea0d6f6f863ec4a4c3e`.
3. Keep the `.gbc` extension. The game only runs on a Game Boy Color.

The optional Debug Edition is the same English game with the developers' menus and match skipper switched on. Apply it to the original Japanese ROM instead of the main patch, not on top of it. Its patched ROM has CRC32 `2A0B2EC7` and SHA-1 `4306265403ed5f6f360e615bd6a89892734d0b70`.

**Download:** `nadesico-en-1.1.bps` and the optional Debug Edition `nadesico-en-debug-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/nadesico-v1.1).

**Known issues**

* The automated runs to the ending counted the story matches as wins. Matches were played in separate checks, not a whole tournament from start to finish.
* Link play was checked only up to the screens before two consoles connect.
* The sound test screen, the Big Bath sign, one sob effect and the lesson's grade stamps were not seen on screen.
* The patch has not been tried on real hardware.

**Changelog**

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
