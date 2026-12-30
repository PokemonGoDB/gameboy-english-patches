# Pocket Family GB 2 (Game Boy Color) - AI English translation patch v1.0

**Pocket Family GB2** (ポケットファミリーGB2) is a Game Boy Color life sim by Hudson, released only in Japan in 1999. You are a landlord with four houses. Families move in, and you look after them, their pets and a helper robot: play games with them, remodel their homes, match them up and watch the generations go by.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Text:** all the dialogue, events, menus, help pages, items, pets and names, in a new proportional font.
* **Name entry:** an English letter grid. A name that begins with a small letter is shown with a capital.
* **Pictures:** the title screen logo.
* **Printer:** the Game Boy Printer menus and printouts.

**Secrets**

* The developers' staff room (with a sound test, a family viewer and an event test) and a debug menu are still inside the game, translated. Neither can be reached without modifying the ROM, and we found no button cheats.
* The Link menu has a "Special Character" option. Its families came from data handed out outside the game, so there are none to use.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering, the translation and the hacking.
* An independent Claude reviewer checked the English against the Japanese. Its findings were fixed.
* The patch was checked with scripted routes and forced setups in emulators: the link modes between two copies of the English game, the printer on an emulated Game Boy Printer, and the events through the staff room's event test.

**Images** (Japanese on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. A family moving in

   ![Moving in](images/02-move-in.png)

3. Main menu

   ![Main menu](images/03-menu.png)

4. An event

   ![Event](images/04-halloween.png)

5. Naming a baby

   ![Name entry](images/05-name.png)

6. A Game Boy Printer photo

   ![Printer photo](images/06-printer.png)

**How to patch**

Japanese ROM: Pocket Family GB2 (Japan), CRC32 `2A273244` (SHA-1 `fc88fcf5aab548936cd6617c4e2ea07b77ee43c8`), 2 MB.

Apply the BPS file to it with Floating IPS, beat or [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). The result has CRC32 `32614672` and is 2 MB. Keep the .gbc extension.

The cartridge has Hudson's HuC3 chip (a clock and infrared), so use an emulator that supports it, such as mGBA or SameBoy.

You must provide your own copy of the original Japanese game.

**Download:** `pocket-family-gb2-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/pocket-family-gb2-v1.0).

**Known issues**

* Not tested on real hardware.
* Not played through by hand. The events were reached by forcing them in an emulator.
* The Special Character screens were checked only with forced, empty save slots, because no data for them exists here.

**Changelog**

* **v1.0**: first release.
