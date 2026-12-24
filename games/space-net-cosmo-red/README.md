# Space-Net: Cosmo Red (Game Boy Color) - AI English translation patch v1.0.2

**Space-Net: Cosmo Red** (スペースネット コスモレッド) is Imagineer's 2001 Game Boy Color RPG, released only in Japan. You volunteer as an agent of ISNA and warp to the Rainbow System, seven planets whose stations have been seized by a mysterious army, the Crackers, who are brainwashing the people. You investigate planet by planet, recruit aliens into your party, develop new gear at the lab and trade or battle with a friend over the link cable. Cosmo Blue and Cosmo Red are two versions of the game and share the same script. This page is for **Cosmo Red**; [Cosmo Blue is here](../space-net-cosmo-blue/README.md).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right. The pictures after the title screen are from Cosmo Blue; the two versions share the same text.

![Title screen](images/title.png)

![A town in the field](images/01-dialogue.png) ![Warp map](images/02-map.png)
![Party](images/03-party.png) ![Battle](images/04-battle.png)
![Alien list](images/05-aliens.png)

**What's translated**

* The whole script: story, briefings and field dialogue, mail, the home pages and Bulletin Board on the in-game network, items, skills, places, shops, battle messages, hints, link-play screens and the staff credits.
* Menus and system text, including an English name-entry keyboard.
* Graphics: a new English SPACE-NET title logo, the screen shown on a Game Boy that is not a Color, and the other pictures with Japanese lettering.

All 183 alien names are new: there was no earlier English version, so each was chosen from the alien's picture and description and keeps the Japanese joke where possible. Story characters are shown with their full names. Your own name and typed nicknames can still be four letters, as in the original.

**Saves**

A save made on the Japanese game continues in the patched one, and a patched save also works in the Japanese game.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script from the Japanese in the ROM and did the hacking: a variable-width English font, automatic line wrapping, room for the longer English text and the redrawn graphics.
* An independent Claude reviewer read the translation against the Japanese and its findings were applied. A final review checked the finished patch in emulators, including save round trips and two-console link play.
* Automatic checks: every line's width in pixels, comparisons of English and Japanese screens, and random-input runs looking for freezes.
* The judgement calls were put on a decision page with screenshots and options, and I decided each one.

**Secrets and unused content**

* **Erase the save data (button code).** From power-on, before pressing anything else, tap: A+Select, B+Select, A+B, Up, Down, Right, Left, Select. Then press Start at the title. A frog asks whether to erase the save.
* **Soft reset.** Hold A+B+Start+Select.
* **Two minigames (unused).** A shooting gallery and a bomb-catching game are still in the ROM, but nothing in Blue or Red leads to them.
* **Link Dungeon (unused).** A dungeon for two linked players, with two start points, buttons, doors and a coded letter. No warp leads to it and its map appears to be empty.
* **Debug menu (unused).** The text of a debug menu (change position, money, items, aliens and level, sound test and more) is still in the ROM, but the code behind it appears to have been removed. The text is translated.
* No working debug menu, sound test, password or level select was found.

**How to patch**

1. Get your own copy of the original Japanese ROM: Space-Net - Cosmo Red (Japan), CRC32 `01F96353`, SHA-1 `aa4669d5a6d1c3a53de889543d8477adae6f3ed4`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `12C93A5C` and SHA-1 `75c06a9fe1094cb5ee67cb39581977423755b3cf`.
3. Keep the `.gbc` extension. The game needs a Game Boy Color or an emulator set to one.

**Download:** `space-net-cosmo-red-en-1.0.2.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/space-net-cosmo-red-v1.0.2).

**Known issues**

* The game was not played to the end. Late-game scenes were checked through the text tools, not on screen in play.
* Some screens were not seen in play, among them level-up, the points exchange, partner and profile screens and the nickname keyboards.
* Link play was tested between two emulated consoles (both versions together and each with itself), not on real hardware.

**Changelog**

* **v1.0.2**: 13 messages that printed on top of or ran into the message before them now start on a new page. The "No" of the Yes/No box is readable. Japanese that was left in the two unused minigames (score and time labels), on an unused sample page and on a dimmed search button is now English. Saves carry on. Apply the new patch to the original Japanese ROM, not on top of an earlier version.
* **v1.0.1**: the highlighted "Home Page" menu entry lost its last letter; it now reads "Homepage" and fits. The link battle question showed a stray "Rex:" beside the other player's name; it now says "vs.". Saves from v1.0 carry on. Apply the new patch to the original Japanese ROM, not on top of v1.0.
* **v1.0**: first release.
