# Soul Getter: After-School Adventure RPG (Game Boy Color) - AI English translation patch v1.1

**Soul Getter** (ソウルゲッター 放課後冒険RPG) is Microcabin's 2000 Game Boy Color RPG, released only in Japan. A school child finds a magic pendant, collects Souls to make spells for it, and is drawn into the return of the Dark King. It also runs on the original Game Boy. An earlier fan patch (MageCraft, v0.10, 2000) was never finished; nothing was taken from it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Title logo:** redrawn in English after the original.
* **Story:** all the dialogue, in a new proportional font.
* **Menus and battle:** name entry, field menus, items and equipment, the pendant screens, spells, shops, the Adventurers' Shop, battle commands and messages.
* **Ending:** the staff roll, with the names romanised.

**Good to know**

* **Upgrading from v1.0?** You can keep your Adventure Log. Back up your battery save, apply v1.1 to a clean Japanese ROM and give the new ROM the same filename as your old English ROM. Start the game normally and choose **Continue**. Avoid loading an emulator save state taken during the crash.
* Saves from the Japanese version load, and keep their Japanese names.
* Hero names can be up to 5 letters.

**Secrets**

* The game holds a debug menu with a map warp, money and item cheats and a music and sound test, plus a test room with event replays. We found no way to open them in normal play: they need the debug flag at `$C8BD` set to 1 with a cheat or memory editor, after which SELECT on a map opens the debug choices. Their text is translated.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* Independent Claude reviewers checked the English against the Japanese and tested the patch in an emulator. Their findings were fixed.
* OpenAI's Codex redrew the title logo from the original and fixed the pendant crash in v1.1.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry

   ![Name entry](images/02-name.png)

3. Story

   ![Story](images/03-story.png)

4. Field menu

   ![Field menu](images/04-menu.png)

5. Spells

   ![Spells](images/05-spells.png)

6. Weapon shop

   ![Shop](images/06-shop.png)

**How to patch**

Japanese ROM: Soul Getter - Houkago Bouken RPG (Japan), CRC32 `3FFCD45B` (SHA-1 `ded83fde342a5dc9e56cdbb91acad2cd5f4ac754`), 2097152 bytes.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result should be CRC32 `56BD480B` (SHA-1 `3f4aa2bbf5e3fb346f7d23cc88d7dacb385fe75a`) and 4 MB. Keep the .gbc extension.

You must provide your own copy of the original Japanese game.

**Download:** `soul-getter-en-v1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/soul-getter-v1.1).

**Known issues**

* A person hasn't played it from start to finish. Every line was checked against the Japanese, and menus, shops, items and battles were tested with forced setups.
* It has been tested in emulators, not on real hardware.

**Changelog**

* **v1.1** fixes a crash when the game displays a completed spell, first encountered after setting both Water Souls in the Water Dragon pendant. The save format is unchanged.
* **v1.0** was the first English release.
