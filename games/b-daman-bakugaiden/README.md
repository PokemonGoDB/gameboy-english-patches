# B-Daman Bakugaiden: Victory e no Michi (Game Boy Color) - AI English translation patch v1.0.1

**B-Daman Bakugaiden: Victory e no Michi** (Bビーダマン爆外伝 ビクトリーへのみち) is Media Factory's 1999 card battle RPG for the Game Boy Color, released only in Japan. White Bomber and his friends travel through four worlds, from the ancient past to outer space, to stop the Dark B-Da from rewriting history, collecting items and B-Daron partners to build their battle capsules. It also runs on the original Game Boy and on Super Game Boy, and two players can trade items or battle over the link cable.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The opening scene, Dr. Gray’s lab and the trip into the past](images/01-story.png)

![Battle commands, a Fake B-Daman profile and the Fox Ron item card](images/02-battle.png)

**What's translated**

* The whole script: the story, shops, the How to Play lessons, battle messages, every item and character card, the link modes and the ending.
* The title screen logo and subtitle.
* A new proportional font, so English fits the original windows.
* The credits, with names romanised.

The heroes are White Bomber, Black Bomber, Red Bomber, Blue Bomber and Yellow Bomber. The narrow party list shows their colours only.

**Secrets**

At the W3-1 Egg Center, enter the command for the egg you hold. All
seven codes worked in this build.

| Egg from | B-Daron | Command |
| --- | --- | --- |
| W1-1 | Byakko Ron | ← → ↑ ↓ B A A B |
| W1-4 | Spear Ron | ↓ ↓ ↓ B A ↑ ↑ ↑ |
| W2-5 | Sea Owl | B ↓ → ↑ A A ↓ A |
| W3-2 | Buffalo Ron | A B ↓ ↑ ↓ ↑ B A |
| W3-5 | Behemoth Ron | → B ← ↑ A B A ← |
| W4-4 | Turtle Ron | A → B ↓ A ← B ↑ |
| W4-6 | Snail Ron | A ← ↓ → B ← ↑ → |

* The ROM holds an unused "Sound Test" menu and a few developer placeholder lines. I found no way to reach the sound test, and no debug menu.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the script from the Japanese in the game.
* Codex drew the English title art and made the v1.0.1 fixes. A separate Codex review checked the fixes against the Japanese game.
* Two independent Claude reviewers checked the English against the Japanese and the patch in an emulator and debugger, and their findings were fixed.
* The title screen, names and character voices were put on a decision page with screenshots, and I approved them.

**How to patch**

1. Get your own copy of the original Japanese ROM: B-Daman Bakugaiden - Victory heno Michi (Japan), CRC32 `DDCE76D6`, SHA-1 `4904102846a5fd0176c6f4bfd421f86fb1fab45b`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `74B0D8DB`.
3. Keep the `.gbc` extension.

**Download:** `b-daman-bakugaiden-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/b-daman-bakugaiden-v1.0.1).

**Testing and replay limits for v1.0.1**

Automated comparisons covered the Japanese and English games, including
126 character pages, 136 item pages, all six tutorials, 22 save locations,
trade and battle screens, both epilogues and the 25 credit cards. Some
checks used temporary inventory, discovery flags or direct scene entry.

- The story replay covered W1-1. W1-2 through W4-7, including later
  destinations, event choices and story-only popups in their original windows, were not replayed in full.
- Testing did not cover every late boss, combination of battle effects or
  sequence and timing of automatic battle messages.
- Both ending scripts were opened directly. The transitions into them
  from a late-game save and the timing of those transitions were not replayed.
- Not tested on real hardware.
- Not played through by hand.

**Technical notes (for the curious)**

* The patch draws proportional English with a new text renderer and looks each original string up in added tables.
* The ROM is expanded from 1 MB to 2 MB to hold the English script.
* Save files from the Japanese cartridge load in the patched game, and the other way round.

**Changelog**

* **v1.0.1** fixes clipped names and stray letters in Data Mode, the W2-5 save heading, and touching lines of text. It also aligns counters, battle and inventory headings, the publisher screen, both ending captions and the credits.
* **v1.0** was the first release.
