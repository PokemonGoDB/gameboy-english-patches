# Kakurenbo Battle: Monster Tactics (Game Boy Color) - AI English translation patch v1.0

**Kakurenbo Battle: Monster Tactics** (かくれんぼバトル モンスタータクティクス) is a 2000 monster-hunting RPG from Nintendo and SPIRAL for the Game Boy Color. You play Kevin, who enters the Kingdom of Iraldi's Monster Hunting Tournament. Battles are hide-and-seek: you search a dungeon for the enemy, ambush it, and take a print of every monster you beat. It was released only in Japan, and I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The title screen**, redrawn as "Hide-and-Seek Battle: Monster Tactics".
* **The whole story:** all dialogue and the staff credits.
* **Battles, menus, skills, the Monster File and the rankings**, with a new variable-width font.
* **Name entry**, with upper and lower case English letters.
* **Picture text:** monster cries, the leader tag, the link screens and the match intro.

**Names**

A **MonPrint** is the print you take of a beaten monster, like a fish print (モンタク). **TakuPon**, the face-off game played with those prints, keeps its Japanese name. The default team is called **Doomsday** (アポカリプス, Apocalypse, is too long for the name box).

**Secrets**

* The ROM holds an unused debug title menu (character viewer, sound test and palette viewer) and a font viewer. I found nothing that opens them, and no button codes.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation and hacking.
* The title lettering was drawn with OpenAI's Codex and checked in an emulator.
* An independent Claude reviewer checked the screens, the English and the code, and its findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry

   ![Name entry](images/02-name-entry.png)

3. The tournament announcement

   ![The tournament announcement](images/03-story.png)

4. At the Gunter Dojo

   ![At the Gunter Dojo](images/04-dojo.png)

5. A monster appears

   ![A monster appears](images/05-monster-appears.png)

6. The battle skill bar

   ![The battle skill bar](images/06-skills.png)

7. Hunter status

   ![Hunter status](images/07-hunter-status.png)

8. Team status

   ![Team status](images/08-team-status.png)

9. TakuPon

   ![TakuPon](images/09-takupon.png)

10. Tournament rankings

   ![Tournament rankings](images/10-rankings.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Kakurenbo Battle - Monster Tactics (Japan), CRC32 `9CFA76C3`, SHA-1 `45bf50f9ff80df20d25d40cc8f78d829d6a8fab7`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `5AA9A1B5` (SHA-1 `190f66269adb8fa7ba79d6581ec431a02fe2e5d7`).

**Download:** `kakurenbo-battle-monster-tactics-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/kakurenbo-battle-monster-tactics-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. Late-game screens were checked by forcing them in an emulator.
* It hasn't been tried on real hardware.
* The link battle, the infrared face-off and the infrared gift trade were checked on two emulated Game Boys.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
