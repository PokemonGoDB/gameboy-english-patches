# Tokimeki Memorial Pocket: Sport Hen - Koutei no Photograph (Game Boy Color) - AI English translation patch v1.3

**Tokimeki Memorial Pocket: Sport Hen - Koutei no Photograph** (ときめきメモリアルPocket スポーツ編 校庭のフォトグラフ, here titled "Heartthrob Memorial Pocket: Sport Chapter - Photograph of the Schoolyard") is Konami's 1999 Game Boy Color dating sim, released only in Japan. You spend three years at Kirameki High: you plan each week's study, club and rest, raise your stats, call girls on the phone, ask them out, and hope that on graduation day one of them confesses under the Legendary Tree. This "Sport" half of the Pocket pair centres on the athletic crowd: Shiori Fujisaki, Saki Nijino, Yukari Koshiki, Nozomi Kiyokawa, Yuko Asahina, the American exchange student Pat and the rest.

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and v1.3 on the right. Names, dates and stats can vary between runs.

![Title screen](images/title.png)

![Prologue](images/01-prologue-speaker-label.png) ![Yoshio introduces himself](images/02-dialogue-player-label.png)
![Status panel and date bar](images/03-status-date.png) ![Info magazine](images/04-info-magazine.png)
![Phone contacts](images/10-phone.png) ![Birthday entry](images/11-birthday.png)
![Stat guide](images/05-stat-guide.png) ![Battle message](images/06-battle-line.png)
![Battle command box](images/07-battle-command-box.png) ![Credits logo](images/08-credits-logo.png)
![Cast credits](images/09-credits-cast.png)

**What's translated**

* The whole script: 7,310 dialogue and list entries (every date, phone call, event, gift, the RPG-style battle scenes, the confession endings and the bad ending) and the menu and system text (name entry, birthday entry, the weekly command menu, System menu, Stat Guide, save and load, phone and gift lists, the calendar, battle messages and the staff and cast credits).
* Speaker labels: each line shows who is talking ("Shiori: ...") where the original showed a name and a bracket.
* Name entry takes Latin letters, with room for 6-letter family and given names and an 8-letter nickname. The default names are English too.
* Graphics: the title logo and title menu, the logo in the ending credits, the command-bar labels, the date bar ("SUN, NOV 2, '97"), the girls' profile labels, the Info magazine (all 143 picture panels and its logo), the battle command box (Attack / Defend / Secret), the headings of the seven minigame instruction panels (new in v1.2) and the lettering in 18 scene pictures (since v1.1): the school gate sign, the art, baseball and swim club recruiting banners, the science club door, Rei's gold name card, the culture and sports festival banners, the science club's laser show and transporter boards, the speech contest and brass band stage signs, the ending newspaper and award pictures, and the skating rink and pool signs.

Names follow the Heartthrob Memorial fan translation of the Super Famicom game, with given name first ("Shiori Fujisaki"). Honorifics are dropped. Terms shared with the Culture Chapter patch match it ("Boss" for 番長, the Rising Dragon firework, Koshien). Pat's sudden slips into Kansai dialect are rendered as Brooklyn-style tough talk, and the game's 1999 parody names stay parodies (Philosopher Chef, Kapcon High).

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese in the ROM and did the hacking: a variable-width English font, an 8 MB ROM with room for the English, and the redrawn graphics.
* The original translation received a second Claude pass to check the text and harmonize repeated lines. Codex translated Pat’s confession for v1.3 and fixed several display problems.
* An independent Claude reviewer read a wide sample of the script and all system text against the Japanese, and its fixes were applied. A separate Codex review of v1.3 checked the paired screens, endings, credits, save compatibility and patch file.
* Automatic checks measure line widths in pixels, including space for speaker labels, and check control codes. Random-input runs in an emulator covered about two in-game years (around 18 hours of play) looking for leftover Japanese and crashes. The prologue, menus, name entry, the Info magazine, a battle, two confession endings, the bad ending and the full credits were checked in an emulator against the original.
* GameShark code `010701C1` at the title opens the developer menu, GAME TYPE SELECT. It includes battle, ending and magazine tests. Use a disposable save. TEL TEST has limited functionality and GAME TYPE 5 stalls in the original too. The ROM also contains an unused menu with a Sound Test label. We found no working sound test or button code.
* The project owner reviewed the translation choices and artwork in five rounds.

**How to patch**

1. Get your own copy of the original Japanese ROM: Tokimeki Memorial Pocket - Sport Hen - Koutei no Photograph (Japan), CRC32 `78E14FA9`, SHA-1 `ce39fcf903bb3b0529205cab4a412bfa0e8a2ebf`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM is 8 MB, with CRC32 `D163E799` and SHA-1 `a94c314fdcf66ea41e4b83298db069900f476970`.
3. Keep the `.gbc` extension.

**Download:** `tokimeki-sport-en-1.3.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tokimeki-sport-v1.3). Apply it directly to the original Japanese ROM. The save format is unchanged.

**What we tested and what we didn't replay**

* We compared 44 scripted runs in Japanese and English. A separate crash test ran for 163,200 frames from 17 checkpoints without a freeze. A new game reached graduation and Yoshio’s ending. We used Extras for all nine confessions and the developer menu for the bad ending and credits. We didn’t play every romance, affection level, date, opponent, rare event or dialogue branch from the start.
* We checked two pages of date destinations, the clubs offered after leaving baseball, Shiori’s three birthday gift lists and the Christmas exchange. Other unlock and membership combinations, gift recipients and group activities remain outside that replay.
* Debug battles covered Mira, the player getting hit, 256 battle message entries, ten Secret moves and a victory with the Mongoose assist. We triggered the 5% recovery banner directly. We didn’t measure the healing in a natural encounter or trigger the duel through its story invitation.
* We played all four sports festival events. We also called up all seven instruction panels from the dash and launched ring toss, goldfish scooping and rhythm directly. We didn’t replay those three games’ story introductions and follow-up scenes.
* On an earlier v1.3 build, two linked emulators exchanged data after we skipped the initial cable check. VS beatmania reached a draw, Screensaver showed the sending animation and Best Couple opened Shiori’s conversation. We repeated the link menus on the final build. We didn’t repeat the two-emulator test or verify a normal connection, mixed-language play, matching or cancelling transfers, saved data on the receiving end, wins and losses or the full Best Couple outcomes.
* All 15 weekly commands displayed in English. We found no screen using the alternate Science and Art graphics. Small background details such as the Koshien sign and lettering on a book retain their original Japanese artwork.
* Not tested on real hardware.
* Not played through by hand.

**Technical notes (for the curious)**

* The original draws 12x12 kanji and kana. The patch adds a variable-width English font and moves all English text into a new upper 4 MB, reached through far jumps from the original text positions. A per-scene table redirects each message part the scene engine selects.
* Speaker labels are drawn as "Name: " by the game's own label routine. The first line of each box was re-flowed to fit the space left after the label.
* The longer player names need a moved glyph buffer and new name-entry code; the save format is unchanged.
* The command-bar labels, date bar, title menu, magazine panels and both logos are new tile data loaded through the game's own VRAM request lists. On Game Boy Color the title logo uses the second VRAM bank. In monochrome mode the game reuses its Options display routine for both menu choices. The choices hide briefly during the voice cue after you select Game Start.

**Changelog**

* **v1.3** adds the English text for Pat’s confession. Earlier versions skipped the last scene in the script. Ring toss and goldfish scooping now finish with English results. Best Couple and Screensaver show given names so they fit beside the scores and page controls. Two phone calls now wait for a button press before showing Yoshio’s next line clearly. The title now fades back to the opening without a flash of scrambled tiles. The English title also displays correctly on the original monochrome Game Boy. This update also fixes battle freezes when Mira joins and when the player is hit. The battle recovery message now reads “5% HP” and the @ sign lines up with letters in player names. It restores the two columns in the phone, ratings and profile lists, shortens names in exam rankings and Extras, and fits club names on profile cards. The file menu uses “Wipe” for the delete action. Its hand and the list pointers now leave the lettering clear. Labels line up with numbers on profile cards, in exam results and in battle. Save slots show both names with a space. Exam Results shows just the given name when both names would be too wide. Wide letters now fit in the birthday and confirmation screens, battle HP panel and dialogue. The birthday arrows and Stat Guide columns line up again. The name cursor skips empty cells and follows the letters. An underline marks the space key. Sports festival lettering, speech titles and fortune grades are in English. Magazine names have been added to the glossary.

* **v1.2**: fixes a freeze in battle when you shield a girl from an attack (present in v1.0 and v1.1), and text cut off at the right edge. Many long lines in v1.1 lost their last letters into an extra text box, and many replies in date choices wrapped onto a second line, which broke the choice menu (no highlight, and the cursor would not move). Dialogue is now re-wrapped with no words changed, and the long choices are reworded to fit on one line with the same meaning. Profile text, battle messages, minigame instructions and the file menu no longer run past their boxes, and the headings of the seven minigame instruction panels, which were still Japanese, are now in English. The same battle message now shows Mira's name in English instead of Japanese. A few choices that had the wrong meaning or tone were corrected.
* **v1.1**: fixes a stray Japanese speaker name (自分) that could appear instead of "AAAAAA:" at the start of the class-introduction scene, and rarely elsewhere. The cause was a timing fault in the patch's text reader, which is now fixed. Long player names (6-letter family and given names, 8-letter nickname) no longer push the first line of 66 text boxes past the edge. The lettering in 18 scene pictures is now in English, including the school gate, the club recruiting banners and a hand-drawn gold name card for Rei.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* Names: the Heartthrob Memorial fan translation of the Super Famicom Tokimeki Memorial.
