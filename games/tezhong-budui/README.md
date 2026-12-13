# Special Forces Plan A (Final Fantasy VIII) – Game Boy Color English patch v1.0

**Special Forces Plan A** is Waixing's unlicensed Chinese adaptation of Final Fantasy VIII. The original title screen reads 特种部队A计划. Squall wakes up at Balamb Garden and sets off with Quistis, but the handheld game has its own dialogue, battles and equipment rules. This standard edition preserves the original difficulty.

> **Please read** — This is a hobby translation made with AI (OpenAI Codex). The project owner chose the centered title artwork. The translation and independent language checks were done by AI. Please don't upload the patch to ROM hacking sites. Feedback on Swan Revival is welcome.

Each comparison shows the original Chinese game on the left and the English patch on the right.

![Title screen](images/title.png)

![Infirmary dialogue](images/infirmary.png)
![Field menu](images/equip.png)
![Battle commands](images/combat.png)
![Weapon upgrades](images/shop.png)

**How to patch**

1. Use your own copy of the Chinese ROM: Tezhong budui A jihua - Final Fantasy VIII (China) (Unl).gbc, CRC32 `C13653C5`, 1 MiB.
2. Apply the BPS patch with the Swan Revival browser patcher, Floating IPS, beat or ROM Patcher JS. Save the result as a new .gbc file.
3. The English game is 2 MiB, CRC32 `5061E641`. Back up existing battery saves. Avoid loading emulator snapshots from a different version.

**Download:** `tezhong-budui-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tezhong-budui-v1.0).

**What's translated**

The English patch covers 1,668 dialogue and interaction entries and 198 menu entries. It retains 57 existing Latin labels. It also translates the publisher screen, title, equipment and battle graphics, location signs and ending. Character names follow the English Final Fantasy VIII series names where the roles match. Some narrow equipment fields use abbreviations such as Shear Trg and Mtl Knuckle.

**Getting through the first fights**

Assign a GF to each character in Equip. From the central lift, head east and take the south branch to the library. Walk up the middle aisle and press A on the light tiles just left of the dark strip near the back wall. The game silently adds a spell. Check Magic to see what you received. The draw point takes about 13 seconds on the field to recharge. The spell varies with timing.

In Equip, choose a character, then Magic. Select the ST row before choosing a spell. Fire adds 10 ST and Life Hymn adds 30. With one Life Hymn on each character, Squall and Quistis defeated two blue enemies at level one using ordinary attacks. Use Data to save.

**Testing and known issues**

Independent AI review compared the translated lines with the Chinese. PyBoy rendered 3,193 dialogue pages and 255 menu entries. The opening, a victory, a defeat and all four save slots were tested. The last four waves were cleared with emulator assistance to check the reunion and THE END. A full unassisted playthrough remains unverified.

The original game can delay a level increase past the displayed EXP requirement and select story enemies in high-level random battles. Both behaviors remain in this edition. The patch fixes a display error that could fill Bahamut's status page with unrelated text.

**Secrets and unused material**

No working debug menu, level select, sound test or title cheat was found. A citizen's line has an empty trigger area. It was translated and checked separately. Seven of the 21 location signs required forced display during testing. The publisher credit appears at startup. No separate end credits roll was found.

**Changelog**

* **v1.0** — First English release for the Chinese Game Boy Color cartridge. No ROM is included.
