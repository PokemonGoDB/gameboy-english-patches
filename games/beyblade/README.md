# Jisedai Begoma Battle Beyblade (Game Boy Color) - AI English translation patch v1.0

**Jisedai Begoma Battle Beyblade** (次世代ベーゴマバトル ベイブレード) is Hudson's 1999 Beyblade role-playing game for the Game Boy Color, released only in Japan. You are Tyson, a boy in Bayside City, who collects Bits, builds up his Beyblades and battles his way through tournaments against other Bladers.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/01-title.png)

![Title menu, original and English](images/02-menu.png)

![Name entry and the opening story](images/03-signup-and-story.png)

![Before a battle, and a battle](images/04-battle.png)

![Beyblade status and the Bit File](images/05-status-and-bit-file.png)

**What's translated**

* All the dialogue, menus, Bits, items, parts, opponents, battle messages and trades.
* The title screen, the drawn menu screens, special move cutscenes, tutorial pictures and the staff roll.
* An English name entry screen. Your name can be five letters long (the original allows four).
* The infrared mail program behind **Link** on the title menu.

**Names**

The hero is Tyson by default, as in the English anime, and you can change it. Beyblades and Bits use English names, and other characters mostly keep their Japanese ones.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking, and wrote the script from the Japanese in the ROM.
* The English title lettering was drawn with OpenAI's Codex.
* An independent Claude reviewer checked the screens and the English, and its findings were fixed.
* The judgement calls were shown with screenshots and decided by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Jisedai Begoma Battle Beyblade (Japan), CRC32 `9C56977E`, SHA-1 `fc2af4ebd10ca20158d231089a8378f6c4641329`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `62689EF7` (SHA-1 `c817cea7254cc104a687e4fac9a0f32f1d41c713`).
3. Keep the `.gbc` extension. The ROM grows from 2 MB to 4 MB.

**Download:** `beyblade-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/beyblade-v1.0).

**Secrets**

* **Soft reset:** A + B + Start + Select.
* One character claims that pressing Up, Up, Left, Left, Down, Down, Right, Right, A, B, A, B on the title screen does... nothing at all. It's a joke: there is no such code.
* **Link** on the title menu opens a whole infrared program made for Hudson's GB KISS system, with a file menu and **KISS MAIL**, a small mail writer that sends to another Game Boy Color or to a pager. It needs an infrared port, so most emulators can't run it.
* The game still carries the developers' test lines and sample records.

No debug menu, stage select or sound test was found.

**Known issues**

* It hasn't been played start to finish by a person. Many screens were reached by forcing them in the emulator.
* For a link battle, use the patched ROM on both sides. Playing against the Japanese version hasn't been tested and may not work.
* Saves made with the Japanese version haven't been tested, so start a new game.
* The patch has not been tried on real hardware.

**Changelog**

* **v1.0**: first release.
