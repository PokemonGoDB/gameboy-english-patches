# SD Lupin the 3rd: Safecracking Caper (Game Boy) - AI English translation patch v1.0

**SD Lupin Sansei: Kinko Yaburi Daisakusen** (SDルパン三世 金庫破り大作戦) is a 1989 Banpresto action puzzle game for the Game Boy. You steer a small Lupin III across tiled floors, grabbing keys and cracking safes while old enemies chase him. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The title screen,** with the logo redrawn in English.
* **Stage select and the boss introductions.**
* **The item menu.**
* **The stage-clear message,** including a fix to the Japanese game's own "CONGRATULATION !".

The rest of the game's text was already in English.

**Names**

The five bosses are **Zenigata**, **Mamo**, **Cagliostro**, **Lambda & Sigma** and **Pycal**.

**Secrets**

On the title screen, while CONTINUE is still greyed out:

1. Hold **Left** and press **SELECT, START, B, A**.
2. Let go, hold **Right** and press **START, SELECT, B, A**.

What it does depends on how many demos have played since you turned the game on (the count goes from 1 to 5, then starts again). It was checked in an emulator.

| Demos watched | Effect |
| --- | --- |
| 1 | Start with 10 of every item |
| 2 | Start with 5 lives |
| 3 | Every boss starts at round 6 |
| 4 | Picture viewer: pick a boss to see that stage-clear picture |
| 0 or 5 | Nothing |

I found no debug menu, sound test or unused text.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, translation and hacking. Codex drew the English title logo from the Japanese original.
* An independent Claude reviewer checked the screens and the English.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Stage select

   ![Stage select](images/02-stage-select.png)

3. Boss introduction

   ![Boss introduction](images/03-stage-intro.png)

4. Item menu

   ![Item menu](images/04-item-menu.png)

5. Stage-clear picture

   ![Stage-clear picture](images/05-stage-clear.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: SD Lupin Sansei - Kinko Yaburi Daisakusen (Japan), CRC32 `F0B73DB4`, SHA-1 `758ff1bf4fe54feba8750238cd062a1ad37843e7`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `9949AABA` (SHA-1 `625b784b4a8528fb2bf304b3bb140aad5fbb8614`).
3. The patched ROM is 128 KB (the original is 64 KB).

**Download:** `sd-lupin-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/sd-lupin-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Later rounds, the other stage-clear pictures and the ending were checked by forcing them in the emulator.
* It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
