# Ou Dorobou Jing: Angel Version (Game Boy Color) - AI English translation patch v1.0.1

**Ou Dorobou Jing: Angel Version** (王ドロボウJING エンジェルバージョン, "Jing: King of Bandits") is a 1999 monster-battling RPG for the Game Boy Color, released only in Japan by NCS (Masaya) and based on Yuichi Kumakura's manga. Jing, a boy thief, and his talking bird partner Kir come to the sea of Aqua Vitae, where the twin towns of Malt and Grain settle their quarrels with "Monster Bet" fights, each side staking one monster. We found no earlier English translation. The Devil Version is patched separately ([Devil page](../ou-dorobou-jing-devil/README.md)).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title screen:** the logo is redrawn as "KING OF BANDITS JING", in the style of the original.
* **Story:** the opening poem, the whole script and the ending, in a new proportional font.
* **Battle:** monster, skill and item names and battle messages.
* **Menus:** status screens, the monster files and skill diary, training, class change, save and load, and the link trade and battle screens.
* **Pictures:** the place-name plates on the map and other lettering drawn as graphics.

**Good to know**

* Character names follow the English release of the manga, *Jing: King of Bandits*.
* **Start a new save.** A save made on the Japanese game loads, but its monster names show up scrambled in English.
* **Link play needs two patched games.** Trades and battles between the Angel and Devil versions work.
* Where a full monster name will not fit (battle messages and narrow boxes), a short form is used.
* A monster you have never renamed opens an empty name box. Confirm it empty to keep its current name.
* The publisher logo and copyright screen are left as they were.

**Secrets and unused content**

* The start menu has a third entry, **Story only**, that appears to be unlocked by progress. It is translated.
* The game holds an unused link menu with developer entries for copying save data between carts. We found no way to open it. Its text is translated.
* We found no debug menu, sound test or button codes.
* Some battle messages show "??" where an ability or element name should be. The Japanese game does the same.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer checked the English against the Japanese and the screens against the originals. Its findings were fixed.
* The judgement calls were put on a decision page with screenshots, and I decided each one.
* The English title logo was drawn by OpenAI's Codex from the original.

**Images** (Japanese on the left, English on the right. Apart from the title screen, they were taken on the Devil Version.)

1. Title

   ![Title screen](images/01-title.png)

2. Opening poem

   ![Opening poem](images/02-poem.png)

3. Story

   ![Story](images/03-story.png)

4. Continue

   ![Continue screen](images/04-continue.png)

5. Class change

   ![Class change](images/05-class-change.png)

6. Battle

   ![Battle](images/06-battle.png)

7. Skill details

   ![Skill details](images/07-skill.png)

8. Map place names

   ![Place names](images/08-places.png)

**How to patch**

Japanese ROM: Ou Dorobou Jing - Angel Version (Japan), CRC32 `D47C0DCF` (SHA-1 `493e37dac6d8b037e44e64f9f31dba7f08a89e08`), 1048576 bytes.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result should be CRC32 `715E32CC` (SHA-1 `903bc1a9e945a77f0e3c589c9b259f1723832b39`) and 2097152 bytes. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `ou-dorobou-jing-angel-en-v1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/ou-dorobou-jing-angel-v1.0.1).

**Known issues**

* The story was not played from start to finish. The ending's text was checked by displaying its lines, not by reaching it in play.
* It has been tested in emulators, not on real hardware.

**Changelog**

* **v1.0.1**: fixes stray characters next to "TTP" on the party select screen, and translates the note pinned to one monster, which was still in Japanese. Patch the original Japanese ROM, not one already patched with v1.0. Your in-game save carries over.
* **v1.0**: first release.
