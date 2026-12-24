# Barcode Taisen Bardigun (Game Boy Color) - AI English translation patch v1.0

**Barcode Taisen Bardigun** (バーコード対戦 バーディガン) is Tamsoft's 1998 monster-raising RPG, released only in Japan. You scan real barcodes to hatch and power up creatures called Barroids, raise them on your uncle's farm, fight in teams of three and play through 40 story episodes, alone or against a friend over the link cable.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made the judgement calls before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![Story](images/01-story.png) ![Barcode screen](images/02-barcode.png) ![Battle](images/03-battle.png) ![Barroid data](images/04-data.png)

![Episode title cards, original and English](images/cards.png)

**What's translated**

* The whole script: the story episodes, farm, office, library, dojo, battles, help pages and system messages.
* Menus, the name keyboard (A-Z and a-z) and monster and attack names.
* Graphics: the title logo, menu buttons and the 40 episode title cards.

**The barcode reader**

The game is made for its own barcode reader accessory. **If you don't have one**, a debug code left in the game gets you past every barcode scan:

1. At **PUSH START**, press **Select, Select, Right, Up, A, B, Start**. Do this each time you turn the game on.
2. When the game asks you to scan a barcode, hold **Select** while you press **A**. If it sits on "Reading...", let go and press A again. It reports **Random Power!** and carries on with a random barcode.

**How to patch**

1. Get your own copy of the original Japanese ROM: Barcode Taisen Bardigun (Japan) (Rev 1) (SGB Enhanced) (GB Compatible), CRC32 `F6D291A9`, SHA-1 `21e386f60fcd3694c4a308de9e178762c5175b6c`. The patch is for **Rev 1 only**.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `1DAAB1CD`.
3. Keep the `.gbc` extension.

**Download:** `barcode-bardigun-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/barcode-bardigun-v1.0).

**Secrets**

| Secret | How |
|---|---|
| Unlock every story episode | Story Mode, Event List: Select, Start, Select, Start, Select, A |
| Date and time setup | Farm Office, Options: Left, Left, Right, Right, Select, Select |
| Sound test | Farm Office, Options, Sound |
| Debug mode | At PUSH START: Select, Select, Right, Up, A, B, Start |
| Stat editor (debug mode) | Hold Start while picking a Barroid in a data list |

The game also holds an unused "Press a button" prompt and a button code checker that nothing calls.

**Known issues**

* The game was not played through from start to end. Screens were checked in an emulator through the game's own menus and shortcuts, but most story episodes were only seen up to their first battle.
* Not tested on real hardware. Barcode scanning was tested with an emulated reader.
