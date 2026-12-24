# Senkai Ibunroku: Juntei Taisen (Game Boy Color) - AI English translation patch v1.0

**Senkai Ibunroku: Juntei Taisen - TV Animation Senkaiden Houshin Engi Yori** (仙界異聞録 準提大戦 TVアニメーション仙界伝封神演義より) is Banpresto's 2000 strategy RPG based on the *Hoshin Engi* anime (*Soul Hunter*). It was released only in Japan. At the end of his duel with Bunchu, Taikobo is thrown into a copy of the Yin kingdom made by someone unknown. He gathers his allies again, fights through stages full of revived enemies and goes after the maker of this false world.

> **Please read:** this translation was made **with AI** (Anthropic's Claude, with OpenAI's Codex for the title and border art), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Dialogue](images/01-dialogue.png) ![Dialogue](images/02-dialogue.png)
![Status](images/03-status.png) ![Paope upgrade](images/04-upgrade.png)
![World map](images/05-map.png) ![Chapter cards](images/06-chapter.png)
![Super Game Boy border](images/07-border.png) ![Staff roll](images/08-credits.png)

**What's translated**

* The whole script, including choices, farewell lines and every ending.
* Menus, battles, paope, items, skills, terrain, records and system messages, with a proportional font for dialogue.
* Graphics: the title logo, the Super Game Boy border logo, the opening, the 36 chapter title cards, the character and paope name pictures, the battle banners, the game over heading, the world map label and the staff roll.

Chinese characters painted on a few weapon pictures and on a tag in the border art are part of the drawings and are left as they are.

**Secrets and unused content**

* **Erase all play data.** On the title menu, hold SELECT and START. A prompt asks whether to erase everything; the cursor starts on No.
* The game still holds a full-screen character chart that looks like a developer's leftover. Nothing opens it.
* No debug menu, cheat code or sound test was found.

**How to patch**

1. Get your own copy of the original Japanese ROM. Japanese ROM: Senkai Ibunroku Juntei Taisen (Japan), CRC32 `23FA5F53`, SHA-1 `C10249EF96A1989C3532A48917862B4DD8BAD12A`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `22FE7DA4` and SHA-1 `C16621537997B952B8D86715DCCA2558E6B3E4ED`.
3. Keep the `.gbc` extension.

**Download:** `senkai-ibunroku-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/senkai-ibunroku-v1.0).

**Known issues**

* The game was not played from start to finish. Later chapters were checked by clearing each map with a memory edit, and the endings and staff roll were viewed the same way.
* Adding and removing units on the team selection screen was not tested.
* Not tested on real hardware.

**Changelog**

* **v1.0**: first release.
