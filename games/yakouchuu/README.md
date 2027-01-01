# Yakouchuu GB (Game Boy Color) - AI English translation patch v1.1

**Yakouchuu GB** (夜光虫GB, "Noctiluca") is Athena's 1999 Game Boy Color sound novel, released only in Japan. You are the captain of the cargo ship Diana, setting out on a six-month voyage with your fiancée Yuka's promise waiting at home. Out at sea a stowaway, a storm and the first body turn the crossing into a nightmare of murder, treasure and things in the dark water. Your choices decide who lives and which of the many endings you reach.

> This translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

[**Download v1.1**](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/yakouchuu-v1.1)

![Japanese and English title screens](images/title.png)

## What changed in v1.1

More than 200 story pages that went black in v1.0 now show their pictures. The resume and quit prompts show the full question, and the file list displays names correctly. Erasing one letter in **Change name** keeps the rest of the name in the story and backlog, including on v1.0 saves.

The name grid now skips empty cells. Zero is square and capital O is round. The English word puzzle appears in the story and credits. The choice brackets, advance arrow and book icon stay clear of the text, and the credit and end cards have been recentered.

## How to patch

Start with your own copy of the original game. Japanese ROM: Yakouchuu GB (Japan), CRC32 `AA05DAF1`, SHA-1 `f40a651c7d21e37d4f9fa0cbe8460ec674c4a6d0`. Apply **one** BPS file to that original ROM with Floating IPS, beat or ROM Patcher JS. Save the 4 MiB result with the `.gbc` extension.

| Edition | Patch | Patched CRC32 |
| --- | --- | --- |
| Standard | [yakouchuu-en-1.1.bps](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/yakouchuu-v1.1/yakouchuu-en-1.1.bps) | `146608EB` |
| Debug Edition | [yakouchuu-en-debug-1.1.bps](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/yakouchuu-v1.1/yakouchuu-en-debug-1.1.bps) | `F2B7DB41` |

**Download:** `yakouchuu-en-1.1.bps` (and the optional `yakouchuu-en-debug-1.1.bps`) on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/yakouchuu-v1.1).

## Playing

Enter up to 12 characters. **A** enters a character, **B** erases and **Start** finishes. Use **SP** for a space. In the story, press **Left** for the next option, **Right** for the previous one and **A** to choose. **Down** opens the backlog and **Start** opens the speed and save menu. **A+B+Select+Start** resets the game.

The **Debug Edition** adds a launcher. Choose **New game**, enter a name and select **Debug menu** for chapter starts and the developers’ graphics and effects tests. Chapter starts can put you mid-story with unusual flags. No access code or playable sound test was found in the original. The unused Extras labels are translated. Even a 100% save showed only the four regular file commands.

## Translation and testing

Both editions translate all 10,186 script entries, covering every story route, choice and ending, along with name entry, menus, the backlog, title and credits. The English story reads horizontally, with two letters per tile and up to 36 letters per line. Some menus keep the original columns and use rotated English text.

Names follow the game's own furigana readings, in Hepburn without macrons (Nanjo, Kondo, Suekichi, Mizuki, Yuka, Mitani, Noda, Gan). Japan-specific references (tsukudani, old TV catchphrases, the "May blues") are kept. Puns are adapted into English, and the kanji riddle near the end is rebuilt as an English word puzzle with the same answer and steps. Staff names are romanised from the credits. Several look like pen names, so some readings are best guesses.

Claude translated the script and checked it against the Japanese in a second pass. Codex worked on the fixes and an independent review of both v1.1 editions. Scripted emulator runs reached one ending in Japanese and both English editions. Separate display tests covered the other branches, all 249 story choice lists, all 13 popups, the credits and the developer menus. Save tests covered continuing, resuming and renaming with v1.0 saves.

Not tested on real hardware.
Not played through by hand.

## Screenshots

The Japanese game is on the left and v1.1 is on the right.

![The captain introduces himself](images/03-story.png)
![A choice before departure](images/04-choice.png)
![Restored picture aboard the Diana](images/10-ship.png)
![Name entry](images/07-name-entry.png)
![Resume prompt](images/09-resume.png)
![Staff credits](images/08-staff-roll.png)

<details>
<summary>Word puzzle solution (spoiler)</summary>

![Japanese and English puzzle answers](images/05-riddle.png)

</details>

**Sources consulted**

* The Japanese text and furigana come from the Game Boy Color ROM.
* Staff readings draw on Athena’s credits on MobyGames (*Athena no Kateiban: Family Games*) and Wikipedia’s Yakōchū article.
