# Legend: Ashita e no Tsubasa (Game Boy) - AI English translation patch v1.0

**Legend: Ashita e no Tsubasa** (レジェンド 明日への翼) is a 1991 Game Boy RPG by Quest, released only in Japan. You are a young hero who has to find the four sacred Mantles before the Millennium of Yobel begins, with a party of four and turn-based battles.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Name entry and opening, original and English](images/01-story.png)

![Party menus, original and English](images/02-menus.png)

![Weapon shop and inn, original and English](images/03-shop.png)

![Battle, original and English](images/04-battle.png)

![Ending, original and English](images/05-ending.png)

**What's translated**

* The whole story, every townsperson and the ending.
* A new English name entry screen with names up to six letters.
* Every menu, item, spell, monster, battle message, shop, inn and church screen.
* The warp destination list.

The title screen was already in English and is unchanged.

**How it was made: AI translation and independent checks**

* Claude translated the game and wrote new code so English text fits.
* An independent reviewer checked the English against the Japanese and the screens against the originals.
* The screens were checked in the emulator. Shops, warps, battles and the ending were reached by pointing the game's own routines at them rather than by playing the whole game. Town, cave, tower and shrine maps were not walked. Real hardware is untested.

**How to patch**

1. Get your own copy of the original Japanese ROM: Legend - Ashita e no Tsubasa (Japan), 128 KB, CRC32 `FC20EBF0`, SHA-1 `7447b3faa1d15e80815cdace3c6c0691bc28aa90`.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `E8FD0F32`.
3. Keep the `.gb` extension. The patched ROM is 256 KB and uses the same MBC2 mapper.

**Download:** `legend-tsubasa-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/legend-tsubasa-v1.0).

**Secrets**

* No debug menu, sound test or cheat code was found.
* The game holds an unused set of default party names: Cain, Iria, Albel and Summers.
