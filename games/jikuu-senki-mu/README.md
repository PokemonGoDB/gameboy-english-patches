# Jikuu Senki Mu (Game Boy) - AI English translation patch v1.0

**Jikuu Senki Mu** (時空戦記ムー, "Space-Time Saga Mu") is a 1991 Game Boy RPG by Hudson, released only in Japan. A boy or girl wakes in the lost land of Mu, where a monster army is closing in on King Lars, and gathers a party to fight back in turn-based battles. You give your hero a name and build their face. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/01-title.png)

![Name entry and face editor, original and English](images/02-opening.png)

![Camp menu, status and magic, original and English](images/03-menus.png)

![Battle, original and English](images/04-battle.png)

![Church, original and English](images/05-church.png)

**What's translated**

* The whole story, every townsperson, the opening crawl and the staff roll, with a new variable-width font.
* The title screen, redrawn in English.
* A Latin-letter name entry screen and the face editor.
* Every menu, item, spell, monster, battle message, shop, inn, church and storehouse screen.
* A leftover debug menu.

**Names**

There is no earlier English naming to follow. The party includes Tarkus, Haman, Mikhail, Flare, Jean, Hilda, Manon and Rosanna, and the towns include Prina, Nimol, Dizara, Elibe, Sura and Goddess.

**How it was made: AI translation and independent checks**

* Claude translated the game and wrote new code so English text fits.
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator, with many of them reached by setting up the game's state rather than by playing there. I have not played it from start to finish. Battles against several monsters and swapping members of a full party were not tested. Real hardware is untested.

**How to patch**

1. Get your own copy of the original Japanese ROM: Jikuu Senki Mu (Japan), 256 KB, CRC32 `435C4697`, SHA-1 `799790fdf14c6202a44e5c9a18023fa4245243b8`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `04FD7B01`.
3. Keep the `.gb` extension. The patched ROM is 512 KB and uses the MBC5 mapper with battery save.

Once the hero knows many spells, the status screen takes a second or two longer to open than in the Japanese game. During character creation, the stat labels can flicker for a moment after you pick a face part.

Start a new game. A battery save from the Japanese game loads, but the hero's Japanese name shows as blank, and save states from the original do not work.

**Download:** `jikuu-senki-mu-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/jikuu-senki-mu-v1.0).

**Secrets**

* The game holds a debug menu that cannot be opened in normal play. It can open all areas and towns, set event flags and list warp spells.
* No sound test or cheat code was found.
