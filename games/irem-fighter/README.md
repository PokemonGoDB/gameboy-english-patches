# Shuyaku Sentai Irem Fighter (Game Boy) - AI English translation patch v1.0

**Shuyaku Sentai Irem Fighter** (主役戦隊アイレムファイター) is a 1993 Game Boy game by Irem in which heroes from R-Type, Mr. Heli, Ninja Spirit and Hammerin' Harry cross a stage map, fight card battles and run through side-scrolling action scenes. It was released only in Japan. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

All of the game's Japanese is drawn art, and all of it is redrawn in English:

* **The title screen,** now ALL-STAR SQUAD / IREM FIGHTER.
* **Banners and pop-ups:** hero select, the card draw, who goes first, the stage map pop-ups and the surprise attack.
* **Messages** from the two card givers, the healing screen and the ending.
* **The staff roll.**

The original spells CANCEL as CANSEL on the hero confirmation; the patch corrects it.

**Secrets**

I found no debug menu, button code or sound test. There is one unused scene of a walking robot, with no text in it.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and translated the Japanese from the game's screens.
* The title logo and the FIRST and SECOND bursts were redrawn by Codex, another AI.
* Independent Claude reviewers checked the screens, the English and the patch, and their findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Hero select

   ![Hero select](images/02-hero-select.png)

3. Card draw

   ![Card draw](images/03-draw.png)

4. Who goes first

   ![Who goes first](images/04-turn-order.png)

5. A card gift

   ![A card gift](images/05-card-gift.png)

6. Surprise attack

   ![Surprise attack](images/06-sneak-attack.png)

7. Stage map

   ![Stage map](images/07-turn-end.png)

8. Ending

   ![Ending](images/08-ending.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Shuyaku Sentai Irem Fighter (Japan), CRC32 `ECD61F03`, SHA-1 `714134877092ddb688ded5d3516d7db4b22e329e`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `9B7955FC` (SHA-1 `581b2578050420d7024893eef300da48fd802cc5`).
3. Keep the `.gb` extension.

**Download:** `irem-fighter-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/irem-fighter-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Later stages and the ending were partly reached by forcing them in the emulator.
* It hasn't been tried on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
