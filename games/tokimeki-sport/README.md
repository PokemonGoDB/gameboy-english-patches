# Tokimeki Memorial Pocket: Sport Hen - Koutei no Photograph (Game Boy Color) - AI English translation patch v1.2

**Tokimeki Memorial Pocket: Sport Hen - Koutei no Photograph** (ときめきメモリアルPocket スポーツ編 校庭のフォトグラフ, here titled "Heartthrob Memorial Pocket: Sport Chapter - Photograph of the Schoolyard") is Konami's 1999 Game Boy Color dating sim, released only in Japan. You spend three years at Kirameki High: you plan each week's study, club and rest, raise your stats, call girls on the phone, ask them out, and hope that on graduation day one of them confesses under the Legendary Tree. This "Sport" half of the Pocket pair centres on the athletic crowd: Shiori Fujisaki, Saki Nijino, Yukari Koshiki, Nozomi Kiyokawa, Yuko Asahina, the American exchange student Pat and the rest.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Prologue](images/01-prologue-speaker-label.png) ![Player label](images/02-dialogue-player-label.png)
![Status panel and date bar](images/03-status-date.png) ![Info magazine](images/04-info-magazine.png)
![Stat guide](images/05-stat-guide.png) ![Battle message](images/06-battle-line.png)
![Battle command box](images/07-battle-command-box.png) ![Credits logo](images/08-credits-logo.png)
![Cast credits](images/09-credits-cast.png)

**What's translated**

* The whole script: 7,261 dialogue strings (every date, phone call, event, gift, the RPG-style battle scenes, the confession endings and the bad ending) and the menu and system text (name entry, birthday entry, the weekly command menu, System menu, Stat Guide, save and load, phone and gift lists, the calendar, battle messages and the staff and cast credits).
* Speaker labels: each line shows who is talking ("Shiori: ...") where the original showed a name and a bracket.
* Name entry takes Latin letters, with room for 6-letter family and given names and an 8-letter nickname. The default names are English too.
* Graphics: the title logo and title menu, the logo in the ending credits, the command-bar labels, the date bar ("SUN, NOV 2, '97"), the girls' profile labels, the Info magazine (all 143 picture panels and its logo), the battle command box (Attack / Defend / Secret), the headings of the seven minigame instruction panels (new in v1.2) and the lettering in 18 scene pictures (since v1.1): the school gate sign, the art, baseball and swim club recruiting banners, the science club door, Rei's gold name card, the culture and sports festival banners, the science club's laser show and transporter boards, the speech contest and brass band stage signs, the ending newspaper and award pictures, and the skating rink and pool signs.

Names follow the Heartthrob Memorial fan translation of the Super Famicom game, with given name first ("Shiori Fujisaki"). Honorifics are dropped. Terms shared with the Culture Chapter patch match it ("Boss" for 番長, the Rising Dragon firework, Koshien). Pat's sudden slips into Kansai dialect are rendered as Brooklyn-style tough talk, and the game's 1999 parody names stay parodies (Philosopher Chef, Kapcon High).

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: a variable-width English font, an 8 MB ROM with room for the English, and the redrawn graphics.
* Each line was translated, then revised by a second, independent Claude pass, and harmonised so repeated lines read the same.
* An independent Claude reviewer read a wide sample of the script and all system text against the Japanese, and its fixes were applied. A final short review checked for leftover Japanese, text in pictures, the endings and credits, and the patch file.
* Automatic checks cover every line's width in pixels, including the space the speaker label takes, along with control codes and the agreed terms. Random-input runs in an emulator covered about two in-game years (around 18 hours of play) looking for leftover Japanese and crashes. The prologue, menus, name entry, the Info magazine, a battle, two confession endings, the bad ending and the full credits were checked in an emulator against the original.
* The game was searched for debug menus and other secrets: it has a developer "GAME TYPE SELECT" menu reachable only with a cheat device, and its text is already in English.
* The judgement calls were put on a decision page with screenshots, the Japanese and options, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Tokimeki Memorial Pocket - Sport Hen - Koutei no Photograph (Japan), CRC32 `78E14FA9`, SHA-1 `ce39fcf903bb3b0529205cab4a412bfa0e8a2ebf`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 8 MB, with CRC32 `9C84285C` and SHA-1 `45c1dae92f253589ba4adbb277b6bf8de6a5de8b`.
3. Keep the `.gbc` extension.

**Download:** `tokimeki-sport-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tokimeki-sport-v1.2). The patch applies to the original Japanese ROM, not to a v1.0- or v1.1-patched one. Saves carry over.

**Known issues**

* The endings were checked by jumping to graduation day from a late save, not by playing three full years. Only Shiori's and Saki's confessions and the bad ending were seen on screen; the other confessions use the same display.
* Only one battle was played on screen; the battle messages of the others were checked by drawing them on screen and by width.
* The seven instruction panels were checked by drawing each in the 100m dash screen.
* Small details in a few pictures stay as drawn, such as the "NEW DATE SPOT" tag, the file screen and the Koshien place name.

**Technical notes (for the curious)**

* The original draws 12x12 kanji and kana. The patch adds a variable-width English font and moves all English text into a new upper 4 MB, reached through far jumps from the original text positions. A per-scene table redirects each message part the scene engine selects.
* Speaker labels are drawn as "Name: " by the game's own label routine. The first line of each box was re-flowed to fit the space left after the label.
* The longer player names need a moved glyph buffer and new name-entry code; the save format is unchanged.
* The command-bar labels, date bar, title menu, magazine panels and both logos are new tile data loaded through the game's own VRAM request lists. The title logo uses the unused second VRAM bank.

**Changelog**

* **v1.2**: fixes a freeze in battle when you shield a girl from an attack (present in v1.0 and v1.1), and text cut off at the right edge. Many long lines in v1.1 lost their last letters into an extra text box, and many replies in date choices wrapped onto a second line, which broke the choice menu (no highlight, and the cursor would not move). Dialogue is now re-wrapped with no words changed, and the long choices are reworded to fit on one line with the same meaning. Profile text, battle messages, minigame instructions and the file menu no longer run past their boxes, and the headings of the seven minigame instruction panels, which were still Japanese, are now in English. The same battle message now shows Mira's name in English instead of Japanese. A few choices that had the wrong meaning or tone were corrected.
* **v1.1**: fixes a stray Japanese speaker name (自分) that could appear instead of "AAAAAA:" at the start of the class-introduction scene, and rarely elsewhere. The cause was a timing fault in the patch's text reader, which is now fixed. Long player names (6-letter family and given names, 8-letter nickname) no longer push the first line of 66 text boxes past the edge. The lettering in 18 scene pictures is now in English, including the school gate, the club recruiting banners and a hand-drawn gold name card for Rei.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the Heartthrob Memorial fan translation of the Super Famicom Tokimeki Memorial.
