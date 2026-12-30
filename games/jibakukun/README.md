# Jibaku-kun: Zero no Ki no Kajitsu (Game Boy Color) - AI English translation patch v1.0.3

**Jibaku-kun: Zero no Ki no Kajitsu** (ジバクくん 〜零の樹の果実〜, "Fruit of the Zero Tree") is an action RPG based on Ami Shibata's *Jibaku-kun*, the manga and anime shown in English as *Bucky: The Incredible Kid*. It was made by GungHo for Media Factory and never released; it survives as a prototype. A boy from Firsta dreams of becoming a GC, one of the Great Children who command Spirits, and travels through the Twelve World with his Spirit partner Jibaku-kun toward Needle Tower and the legendary Fruit of the Zero Tree.

> **Please read:** this translation was made **with AI**, as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

![Title screen, original and English](images/title.png)

![The opening battle](images/01-opening-battle-hud.png) ![A chapter card](images/02-card-05-rock.png) ![A shop](images/03-shop-buy-p1.png) ![Combat](images/04-combat-hud-stop.png) ![The GC Watch](images/05-gcwatch-overview-firsta.png) ![Jibaku Arts](images/06-gcwatch-jibaku-arts.png) ![The final choice](images/07-final-choice-01.png) ![The staff roll](images/08-credits-00.png)

**What's translated**

* The whole script: every story scene across all twelve worlds and Needle Tower, the endings, townsfolk, shops and the staff roll.
* Menus: the GC Watch (items, key items, equipment, Jibaku Arts, system), shops, save and load, name entry (an A-Z chart), the text-speed option and all 84 item names and descriptions.
* Graphics: the title logo (redrawn as JIBAKU-KUN, with the original's "TWELV" banner typo fixed), the subtitle, the 13 chapter cards, the world banners, the HP/MOOD combat HUD, shop signs and the Game Boy error screen.
* The prototype's unused text (an early text-speed menu, a cut levelling and equipment system, developer test lines): see Secrets below.

Names follow the English anime dub where it has one: Bucky, Spaak, Pinky, Hail, Rumaru, Count Bucklets and Master Geki. The Spirit stays Jibaku-kun to match King Jibaku and the Jibaku Arts, and the worlds keep Shibata's own playful names (Firsta, Secan, Thir, Forth, Goi, Rock, Saven, Eighton, Nainai, Tenpa, Elevs, Twelv). Characters created for this game (Rei, Shizuma, Ivory, Utsurou and others) are romanised. The name entry refuses the anime cast's names, as the original does.

**How it was made: AI translation, independent checks, human decisions**

* The translation and hacking were done with Google's Gemini (in the Antigravity editor): text extraction, a variable-width font, the translation, the graphics and the build.
* Six independent Claude reviewers then read every line against the Japanese. They found no critical errors and four real meaning slips, which were fixed along with about forty smaller wording points. A further Claude review checked the fixes.
* An emulator sweep rendered all 3,561 text screens through the game's own text engine, checking for leftover Japanese, text running out of its box and hangs: none found. A live tour of 138 screens (title, menus, every chapter card, shops, combat, saves, endings and credits) was compared with the original.
* The judgement calls (names, the title, the skill names, sensitive jokes) were put on decision pages with screenshots and options, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese prototype ROM, CRC32 `73250DD4`, SHA-1 `2e7be45099251239f06c0b4097f27721ecfd88f8` (2 MB; its global checksum is wrong, as in the prototype dump). Other dumps with a different CRC won't work.
2. Apply the patch with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `4FFF7F6E`.
3. Keep the `.gbc` extension. The game is Game Boy Color only.

**Download:** `jibakukun-en-1.0.3.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/jibakukun-v1.0.3).

**Secrets**

* No debug menu, sound test or cheat code can be reached in normal play.
* Bank 7F holds a developer's sprite and hitbox viewer that nothing calls (its labels are already in English).
* Thirteen unused scripts are translated in the patch although the game never shows them: an early text-speed menu, a debug status card from a cut level and EXP system, a cut equipment menu with head, body, arm and leg slots, an "under construction" notice, a developer checking that page breaks work, three parodies of old anime theme songs (the last one crude in the original, toned down here), an early Game Over line and a farewell from D'Artagnan that was cut.

**Known issues**

* In a shop's Buy list and on the Jibaku Arts screen, a letter can flicker for a single frame now and then.
* Only about eight minutes of this version were played straight through; later parts were checked by setting up the game's state directly. Not tested on real hardware. Not played through by hand.
* This is a prototype, so any rough edges in the game itself are left as they are.

**Technical notes (for the curious)**

* The original prints 8x8 kana. The patch adds a variable-width 8-pixel font rendered into a tile pool by a hook in the text engine, so English lines hold about twice as many letters.
* Item, skill, mood and world names are drawn through the same renderer; the second column of the skill lists is snapped to a fixed position so it lines up.
* The font engine keeps track of which of its tiles are still on screen (the game uploads its tile map a frame or more after drawing), and switches video memory banks only when no graphics copy is running.
* Script blocks that grew in English are relocated, with their pointers rewritten, and the header and global checksums are fixed.

**Changelog**

* **v1.0.3**: fixes the garbled Money title on Change Equip, the Aero Boots skill line overwriting its box, a leftover kanji on the Cat City shop sign, old text left behind in Jibaku Arts descriptions, and the name keyboard's cursor stopping on blank spaces (the space key is now labelled SP). The shop Buy list flickers less, and the "Very Good" mood label is now "Good".
* **v1.0.2**: on the name-entry screen the cursor now sits on the next empty space, as in the original, instead of covering the letter just typed.
* **v1.0.1**: fixes found in play testing: text scraps from other panels flashing over shop and menu lists, wrong tiles and colours in the room after leaving a shop, corrupted text on the name-entry screen, the Equip screen showing new text in the old panels, and the Jibaku Arts list filling with junk. Name entry also responds faster.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the Game Boy Color ROM itself.
* English dub names: *Bucky: The Incredible Kid* (Enoki Films) and Wikipedia's *Jibaku-kun* article.
