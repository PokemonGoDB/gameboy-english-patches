# Space-Net: Cosmo Red (Game Boy Color) - AI English translation patch v1.0.5

**Space-Net: Cosmo Red** (スペースネット コスモレッド) is Imagineer's 2001 Game Boy Color RPG, released only in Japan. You volunteer as an agent of ISNA and warp to the Rainbow System, seven planets whose stations have been seized by a mysterious army, the Crackers, who are brainwashing the people. You investigate planet by planet, recruit aliens into your party, develop new gear at the lab and trade or battle with a friend over the link cable. Cosmo Blue and Cosmo Red are two versions of the game and share the same script. This page is for **Cosmo Red**; [Cosmo Blue is here](../space-net-cosmo-blue/README.md).

> **Please read:** this translation was made **with AI** (Claude and Codex), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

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
* An independent Claude reviewer read the translation against the Japanese and its findings were applied. A final review checked the finished patch in an emulator, including saves, and link play was run between two emulated consoles.
* Automatic checks: every line's width in pixels, comparisons of English and Japanese screens, and random-input runs looking for freezes.
* The judgement calls were put on a decision page with screenshots and options, and I decided each one.

**Secrets and unused content**

* **Erase the save data (button code).** From power-on, before pressing anything else, tap: A+Select, B+Select, A+B, Up, Down, Right, Left, Select. Then press Start at the title. A frog asks whether to erase the save.
* **Soft reset.** Hold A+B+Start+Select.
* **Lab codes.** In the cockpit's Lab (opens at Rookie Class), choose Dev., press Start, set a four-digit number and press A to develop a secret item. Cosmo Red takes: 0096 Force Sapphire, 1354 Magic Pearl, 3920 Rainbow Gem, 4153 Rocket Yo-Yo, 5090 Escaper, 6651 Speed Ruby, 8847 Boot Key, 1210 Jet, 6073 Jet Boots, 7286 Hover.
* **Two minigames (unused).** A shooting gallery and a bomb-catching game are still in the ROM, but nothing in Blue or Red leads to them.
* **Link Dungeon (unused).** A dungeon for two linked players, with two start points, buttons, doors and a coded letter. No warp leads to it and its map appears to be empty.
* **Profile screen and points exchange (unused).** A second keyboard screen for a profile, and shops that take points instead of Bit, are in the ROM but never appear. The points exchange text is translated; the profile screen draws garbled in English if forced.
* **Debug menu (unused).** The text of a debug menu (change position, money, items, aliens and level, sound test and more) is still in the ROM, but the code behind it appears to have been removed. The text is translated.
* No working debug menu, sound test, password or level select was found.

**How to patch**

1. Get your own copy of the original Japanese ROM: Space-Net - Cosmo Red (Japan), CRC32 `01F96353`, SHA-1 `aa4669d5a6d1c3a53de889543d8477adae6f3ed4`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM has CRC32 `42BFF562` and SHA-1 `aa88e3aad3322ad9532dcd2a82955278c680b6dc`.
3. Keep the `.gbc` extension. The game needs a Game Boy Color or an emulator set to one.

**Download:** `space-net-cosmo-red-en-1.0.5.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/space-net-cosmo-red-v1.0.5).

**What we replayed for v1.0.5**

We compared Japanese and English screens in both editions, including all five requested elements, all 47 random poster names and all 256 mail slots. The fresh-save route reached Camellia on Orange Planet in about 30–32 minutes. We opened the staff roll separately in the emulator.

**What we didn't replay in full**

* The rest of the first 90 minutes, the later story and the ending through normal play. The route covers only part of the tutorials, modes and dialogue.
* Bookmarks, hints, messages, chat, contact details and calls, later mail deliveries and Time Castle.
* Lab development and sending, Locker lists, later shops, battle popups, the third status page and all link combinations. We repeated an item trade and the opening turns of a link battle.
* We checked how long text stays visible on the repaired screens and selected other windows. We didn't repeat the hands-off timing check for every window above.

**Known issues and test limits**

* While a list redraws, the lines that change can be blank or partly drawn for a moment before the new text appears, and now and then a single frame shows a few letters of the old text.
* In a save begun on the Japanese game, names you typed yourself are not translated, and some katakana in them show as Latin letters.
* On the longest dialogue lines the small ▼ sits right against the last letter.
* Some screens were checked by setting them up in emulator memory instead of playing to them, among them the nickname keyboard, the partner windows, the points exchange and level-up.
* Not tested on real hardware.
* Not played through by hand.

**Changelog**

* **v1.0.5** restores the requested element in Bulletin Board trades. Five long poster names now fit their nameplates. Opening a letter clears the inbox text before the letter appears. Existing saves carry over. Apply this patch to the original Japanese ROM.
* **v1.0.4**: The name field no longer flickers or shifts while you type a name, and the choose-character screen no longer shows a stray underscore. The numbers on your agent card line up. The nickname screen after a battle now says what it is asking for, in English. Five mail reply titles and several call questions that were cut off at the edge are shorter and now fit. Saves carry on. Apply the new patch to the original Japanese ROM, not on top of an earlier version.
* **v1.0.3**: Some alien description pages came out garbled after scrolling the list; fixed, as is a rare one-pixel slip in a letter. "Orange Planet" and "Yellow Planet" no longer lose their last letter. News headlines that were cut off in the news list are shorter and now fit. The pictured Lab menu on the About-Lab page shows the same words as the real menu, and one sentence there reads better. When a list or status page redraws, the old lines no longer flash wrong letters; they go blank for a moment instead. Long story names are no longer cut off on the Team > Skills page, where the short form is shown. In saves begun on the Japanese game, story characters' names now show in English. An opponent can no longer be shown under another character's name. The page now lists the Lab codes. Saves carry on. Apply the new patch to the original Japanese ROM, not on top of an earlier version.
* **v1.0.2**: At 13 places a message printed on top of or ran into the one before it, or vanished before it could be read; each now waits and starts on a new page. The "No" of the Yes/No box is readable. Japanese that was left in the two unused minigames (score and time labels), on an unused sample page and on a dimmed search button is now English. Saves carry on. Apply the new patch to the original Japanese ROM, not on top of an earlier version.
* **v1.0.1**: the highlighted "Home Page" menu entry lost its last letter; it now reads "Homepage" and fits. The link battle question showed a stray "Rex:" beside the other player's name; it now says "vs.". Saves from v1.0 carry on. Apply the new patch to the original Japanese ROM, not on top of v1.0.
* **v1.0**: first release.
