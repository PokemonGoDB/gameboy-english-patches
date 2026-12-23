# Konchuu Fighters / Bug Fighters (Game Boy Color) - AI English translation patch v1.0

**Konchuu Fighters** (昆虫ファイターズ, "Bug Fighters") is Digital Kids' 2002 bug-raising RPG for the Game Boy Color, released only in Japan. A professor hands you a rearing pod; you feed and train a larva into a fighting insect, then take it through the towns against the DD Gang, who are turning bugs into killer bugs.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Story scene, battle settings and the rearing pod](images/01-story.png)

![Battles and the training menu](images/02-battle.png)

**What's translated**

* The whole script, every bug, item and move, the Bug Guide, all menus and the link screens.
* The title logo, menu screens, shop signs, mini games and animated labels.
* A new proportional font, so English fits the original windows.
* An English name entry screen; your name can be up to 10 letters and a bug's nickname up to 11.
* The publisher logo (デジタルキッズ) is left as it was.

**Secrets**

* **Unused debug menu.** The game ships with a debug menu a player cannot reach, with a sound test signed by Kojima Sound, a bug-fix log and a developer's note.
* **A second unused debug menu** ("DEBUG MODE") with walk-through-walls, battle and scenario switches.
* **Test data:** 18 dummy link battle records.
* Both menus are translated. I found no cheat codes.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title logo.
* Independent Claude reviewers checked the English against the Japanese and the patch in an emulator, and their findings were fixed.
* The title logo, the name and the publisher logo were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Konchuu Fighters (Japan), CRC32 `C6758B0B`, SHA-1 `8bb171b72c3bb761de07954299b5aa379145e8f1`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `088E5803` (SHA-1 `8b972edd1750945fce3a78ec4ab15dbfb2ad4b93`).
3. Keep the `.gbc` extension.

**Download:** `konchuu-fighters-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/konchuu-fighters-v1.0).

**Known issues**

* Start a new save. A name saved by the Japanese game shows as boxes.
* Link battles have not been tested between two consoles.
* The patch has been play-tested mostly in the opening, raising, training, battles and shops; later story scenes were checked in the script.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer, stores longer text in added banks and expands the ROM from 2 MB to 4 MB.

**Changelog**

* **v1.0**: first release.
