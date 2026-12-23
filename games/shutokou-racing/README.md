# The Shutokou Racing (Game Boy Color) - AI English translation patch v1.0

**Shutokou Racing** (ザ・首都高レーシング, "The Shutokou Racing") is a 1998 Game Boy Color racing game by Pony Canyon, released only in Japan. You race up the Tokyo expressways in a 1500 and then a 2500 class, buying and tuning parts between races. It also has a classic mode and a hidden chicken mode.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title and title menu, original and English](images/01-title.png)

![Course menu and course briefing, original and English](images/02-course.png)

![Parts shop, original and English](images/03-shop.png)

![Tune-up, original and English](images/04-tune.png)

![Road warning signs for cleaning and merging, original and English](images/05-signs.png)

**What's translated**

* The title logo and title menu.
* Every menu, the parts shop, tune-up, all eight course briefings, results and endings.
* The race HUD, records screens, classic mode and chicken mode.
* The two road warning signs that had Japanese on them (road cleaning and merging traffic), now pictures.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the text and fitted it to the game's screens. The title logo was redrawn from the original by a second AI model (Codex).
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, in color and in monochrome.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Shutokou Racing, The (Japan), CRC32 `36E781CD`, SHA-1 `0f29818190ea9ce8c242b648ba64d50cc5408e5a`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `8EBB2DC0`.
3. Keep the `.gbc` extension. The patched ROM is 256 KB (the original is 128 KB) and uses the same MBC2 mapper.

**Download:** `shutokou-racing-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/shutokou-racing-v1.0).

**Secrets**

* **Test config menu** (a developer screen, already in English): on the title menu put the cursor on OPTION, hold B, then hold SELECT, then START. It lets you choose a course and parts.
* **Chicken mode:** win both the 1500 and 2500 classes.
* **Name cheat:** enter a space followed by `NANA` as your name. Pause a race and press A + B + SELECT to finish it at once. The game's code also gives A + B (retire) and the direction buttons (test values), which were not tried on screen.
* No sound test was found.

**Known issues**

* The championship endings and some results screens were checked by setting the game's state, not by playing to them.
* The patch has not been tried on real hardware.

**Changelog**

* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
