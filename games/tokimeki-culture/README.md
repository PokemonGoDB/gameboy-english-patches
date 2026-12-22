# Tokimeki Memorial Pocket: Culture Hen - Komorebi no Melody (Game Boy Color) - AI English translation patch v1.0.2

**Tokimeki Memorial Pocket: Culture Hen - Komorebi no Melody** (ときめきメモリアルPocket カルチャー編 木漏れ日のメロディ, here titled "Heartthrob Memorial Pocket: Culture Chapter - Melody of Sunlight Through the Leaves") is Konami's 1999 Game Boy Color dating sim, released only in Japan. You spend three years at Kirameki High: you plan each week's study, club and rest, raise your stats, call girls on the phone, ask them out, and hope that on graduation day one of them confesses under the Legendary Tree. This "Culture" half of the Pocket pair centres on the arts, literature and brass-band crowd: Shiori Fujisaki, Mio Kisaragi, Yuina Himoo, Ayako Katagiri, Mira Kagami and the rest.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Prologue](images/01-prologue-girls.png) ![Speaker labels](images/02-prologue-yoshio.png)
![Status panel and date bar](images/03-status-and-date.png) ![Phone list](images/04-phone-list.png)
![Stat guide](images/05-stat-guide.png) ![Credits logo](images/06-credits-logo.png)
![Cast credits](images/07-credits-cast.png) ![Info magazine](images/08-info-magazine.png)

**What's translated**

* The whole script: 8,349 dialogue strings (every date, phone call, event, gift, the RPG-style battle scenes, all nine confession endings and the bad ending) and 668 menu and system strings (name entry, birthday entry, the weekly command menu, System menu, Stat Guide, save and load, phone and gift lists, the calendar and the staff and cast credits).
* Speaker labels: each line shows who is talking ("Shiori: ...") where the original showed a name and a bracket.
* Name entry takes Latin letters. The random default names are English too.
* Graphics: the title logo, the title menu (START / OPTIONS), the logo in the ending credits, the 15 command-bar labels, the date bar ("SUN, NOV 2, '97"), the Info magazine (all 143 picture panels and its logo) and the battle command box (Attack / Defend / Secret).
* Signs inside scene pictures: the school gate, the club recruiting posters, the festival and prize banners, the skating rink and more.

Names follow the Heartthrob Memorial fan translation of the Super Famicom game, with given name first ("Shiori Fujisaki"). Honorifics are dropped. Names and terms with no earlier English were chosen for this patch and approved by hand, among them "Boss" for 番長, Gargy, Stumble Cat, Totem and the Rising Dragon firework.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: a variable-width English font, an 8 MB ROM with room for the English, and the redrawn graphics.
* Each line was translated, then revised by a second, independent Claude pass, polished for natural English with a separate verifier, and harmonised so repeated lines read the same.
* A final independent Claude reviewer read a wide sample of the script, every confession ending and all system text against the Japanese, and its fixes were applied.
* Automatic checks cover every line's width in pixels, including the space the speaker label takes, along with control codes and the agreed terms. The prologue, menus, name and birthday entry, the phone list, the Stat Guide, a confession ending, the bad ending and the full credits were checked in an emulator against the original.
* The judgement calls were put on a decision page with screenshots, the Japanese and options, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Tokimeki Memorial Pocket - Culture Hen - Komorebi no Melody (Japan), CRC32 `4BE4A8ED`, SHA-1 `0f64c4afe74b6cfd693b6c65f0168dcb26224443`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 8 MB, with CRC32 `154D35AC` and SHA-1 `e4f73f6ac2559c31ca4053e19a5c5ab273c64c27`.
3. Keep the `.gbc` extension.

**Download:** `tokimeki-culture-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tokimeki-culture-v1.0.2).

**Known issues**

* The game's name buffers hold only 3 letters each for the family and given name and 5 for the nickname, so English names have to be short ("Ken", "Kon").
* The endings were checked by jumping to graduation day from a late save, not by playing three full years. The text shown is the same either way.
* A few very small pieces of background lettering are still Japanese.

**Technical notes (for the curious)**

* The original draws 12x12 kanji and kana. The patch adds a variable-width English font and moves all English text into a new upper 4 MB, reached through far jumps from the original text positions. A per-scene table redirects each message part the scene engine selects.
* Speaker labels are drawn as "Name: " by the game's own label routine. The first line of each box was re-flowed to fit the space left after the label.
* The command-bar labels, date bar, title menu and both logos are new tile data loaded through the game's own VRAM request lists. The title logo uses the unused second VRAM bank.

**Changelog**

* **v1.0.2**: fixes a freeze in the battle scenes when one character shields another; fixes choice menus (mostly on dates) that came out garbled when a reply was too long for one line; many lines that dropped their last letters onto a new box now fit; lines that were only "..." no longer show garbled characters; one surname in a battle message that stayed Japanese is now in English; signs inside scene pictures are now in English; a rare wrong speaker label and a few menu, file screen and battle layout faults are fixed. Start from your original ROM: apply this patch to the Japanese ROM, not to an earlier patched one. Saves carry over.
* **v1.0.1**: fixes a rare crash (about once in many hours of play) in the text reader; the Info magazine and the battle command box are now in English; two list names that stayed Japanese are fixed.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the Heartthrob Memorial fan translation of the Super Famicom Tokimeki Memorial.
