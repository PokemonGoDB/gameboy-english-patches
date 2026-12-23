# Gyouten Ningen Batseelor: Doctor Guy's Ambition (Game Boy Color) - AI English translation patch v1.0

**Gyouten Ningen Batseelor: Doctor Guy no Yabou** (仰天人間バトシーラー ドクトルガイの野望) is Konami's 2001 comedy RPG based on the children's anime known in some countries as *Captain Fatz and the Seamorphs*. It was released only in Japan. Captain Fatz, a round hero with a huge appetite who can morph into Captain Guts, chases the mad Doctor Guy across eight worlds to recover the Peace Stones, gathering friends and collecting stickers on the way.

> **Please read:** this translation was made **with AI** (Anthropic's Claude, with OpenAI's Codex for the title art), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Dialogue](images/01-dialogue.png) ![Field menu](images/02-menu.png)
![Status](images/03-status.png) ![Sticker book](images/04-sticker.png)
![Battle](images/05-battle.png) ![Staff roll](images/06-credits.png)

**What's translated**

* The whole script: every conversation, choice, narration screen and chapter.
* Menus, battles, items, skills, monsters, the sticker book and system messages.
* Graphics: the title logo and subtitle, the chapter cards and the staff roll.

**Secrets and unused content**

No button codes were found. The developers' own menus are still in the game, but nothing opens them. Their text is translated, and the optional **Debug Edition** makes them reachable.

* **Debug Menu.** *Jump Ahead* starts any of chapters 1 to 10 or jumps to a map, *View Art* is a picture viewer and *SE & Music* is a sound test (reset to leave it).
* **Longer options list.** Wall walking, All Stickers, a save-anywhere debug save and load, Level Up, All Skills, Item +1 and Full Heal.

![Debug menu](images/secret-debug-menu.png)

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Gyouten Ningen Batseelor - Doctor Guy no Yabou (Japan), CRC32 `B17DC263`, SHA-1 `B72E885BAEEB27CB32DE5B5DCEDB632537898C33`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `40F784E6` and SHA-1 `52039E865999E2E9413D762667C0A8D24749D47B`.
3. Keep the `.gbc` extension. The game only runs on a Game Boy Color.

The optional Debug Edition is the same English game with a Debug Menu entry on the title menu and the longer options list. Apply it to the original Japanese ROM instead of the main patch, not on top of it. Its patched ROM has CRC32 `1404D220` and SHA-1 `BFECEE297AF075A67840F667CFBDFA7C36B385E6`.

**Download:** `batseelor-en-v1.0.bps` and the optional Debug Edition `batseelor-debug-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/batseelor-v1.0).

**Known issues**

* The game was not played from start to finish. The later chapters and the ending were reached with the developers' chapter jump and edited battle states.
* The sticker trade was checked between two emulated consoles, not on real hardware.

**Changelog**

* **v1.0**: first release.
