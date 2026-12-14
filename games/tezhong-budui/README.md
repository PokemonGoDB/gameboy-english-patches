# Special Forces Plan A (Final Fantasy VIII) – Game Boy Color English v1.1

**Choose your edition.** Standard keeps the original difficulty of Waixing’s unlicensed Chinese adaptation of Final Fantasy VIII (特种部队A计划). Balanced gives Squall and Quistis a better start, keeps the cast leveled through party changes and reworks several punishing battles. Both include the full English translation and the same story.

> **Please read** — This is a hobby translation made with AI (OpenAI Codex). The project owner chose the centered title artwork. The translation and independent language checks were done by AI. Please don't upload the patch to ROM hacking sites. Feedback on Swan Revival is welcome.

Each comparison shows the original Chinese game on the left and the English patch on the right.

![Title screen](images/title.png)

![Infirmary dialogue](images/infirmary.png)
![Field menu](images/equip.png)
![Battle commands](images/combat.png)
![Weapon upgrades](images/shop.png)

**How to patch**

1. Start with your own clean Chinese ROM: Tezhong budui A jihua - Final Fantasy VIII (China) (Unl).gbc, CRC32 `C13653C5`, 1 MiB.
2. Apply **one** BPS file to that original with the [Swan Revival browser patcher](https://swanrevival.com/gameboy/tezhong-budui-a-jihua-final-fantasy-viii/#patch-box), Floating IPS, beat or ROM Patcher JS. Do not stack the two patches. Save the result as a new 2 MiB `.gbc` file.
3. Check the result. **Standard** has CRC32 `5061E641`. **Balanced Edition** has CRC32 `9392C3C9`. Standard is byte-for-byte identical to v1.0. If you already play Standard, there is nothing to update.
4. **Start a new game for Balanced.** Give it a separate filename and back up your battery saves. Older saves retain their existing inventory, levels and EXP targets. Keep emulator save states with the exact build that created them.

**Download:** Standard `tezhong-budui-en-1.1.bps` and Balanced Edition `tezhong-budui-en-balanced-edition-1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/tezhong-budui-v1.1).

**Balanced Edition • first steps**

* New Game gives the party two Fire and two Cure spells. Loading a save never grants extras. Open Start → Equip → Squall → Magic, select ST, then Fire. Repeat for Quistis. Each character goes from 4 to 14 strength.
* New tips explain equipping spells, drawing magic and healing. From the central lift, head east and take the south branch to the library. At the back wall, stand on the light tiles just left of the dark strip. Press A, listen for the sound and check Magic for your stock.
* Try Life on HP (+500), Firaga on ST (+20) and Cyclone on SP (+25). Raising maximum HP leaves room to heal. Two field casts of Curaga per character fill the extra 500 HP at level one. Keep spare spells for new teammates.

**Drawing and healing**

* Draw points recharge in 256 field updates instead of 768. Waiting five seconds on the field between presses works. Standard takes about 13 seconds and gives no confirmation sound.
* Each successful draw still rolls a random spell. Balanced then adds one cast of the least-stocked spell among Life, Firaga, Cyclone and Curaga while any are below four. Ties follow that order. A draw can award the same spell twice. The sound plays when your inventory increases.
* From empty stock, 16 successful draws guarantee at least four of each if you spend none along the way. You can replenish them after equipping. The random roll still works once all four reserves are full.
* Field healing uses the recipient’s magic stat plus 15. This helps early characters most. Magic used in battle retains its original effects.

**Random battles and Attack**

* Random battles draw from eight groups based on average party level. They exclude story and one-time formations. The rate at which battles trigger stays the same.
* Level 1 encounters have one enemy. Levels 2–11 allow up to two, levels 12–79 up to three, and levels 80–99 up to two. Scripted fights keep their original lineups and waves.
* Normal Attack still uses strength and a random roll from 0 to 7. Its starting multiplier rises from 1 to 5, so a poor roll hurts less. The bases at levels 8, 16, 24, 32, 40 and 48 are now 8, 11, 14, 17, 20 and 23. From level 56 the original values apply.

**Experience and party changes**

* All nine human characters receive the full battle EXP award, even when absent or knocked out. Guardian Forces still need to participate. Check equipment and current HP when the story switches teams.
* The first four level costs stay the same. After that, the EXP needed for the next level rises by 40 each level through level 60, then by 80 starting at 61. Advancing from level 20 takes 930 EXP instead of 2,290. At level 80 it takes 4,130 instead of 32,590.
* The cliff trio pays 4,500 EXP in total, down from 7,200. Eight high-reward random enemies keep the first 1,500 EXP each plus a quarter of the excess. This slows the rush to level 99 on longer routes.
* Reaching the displayed EXP target now triggers a level-up reliably. Excess EXP carries through multiple levels. At 99, further awards stop granting extra stat increases and HP refills.
* Balanced fixes a reset seen during a multi-character level-up in development. The fix keeps the correct ROM bank selected when an audio interrupt occurs.

**Story fights • minor spoilers**

The original fights, party restrictions and enemy actions remain. The changes below adjust HP, strength, magic, speed and physical damage for selected enemies. HP figures are per enemy.

* Ifrit goes from 5,000 to 4,600 HP and acts a little more slowly. Dollet still has three consecutive waves. The two soldier types drop from 5,000 and 3,000 to 4,100 and 2,700 HP. The last opponent drops from 10,000 to 7,800 HP.
* The Timber train trio goes from 3,800 to 3,200 HP each. Laguna’s cliff trio goes from 24,000 to 4,400 each. Facing three attackers at once had made this an especially steep jump.
* The Brothers go from 24,000 and 26,000 HP to 12,000 and 12,500. The two enemies facing Squall and Irvine during the rescue go from 28,000 to 9,600 each.
* Laguna’s dragon goes from 55,000 to 46,000 HP. Seifer and Edea and the Lunatic Pandora chain retain their original stats. Save before long sequences and visit the smith if your attacks fall behind.
* All four final HP totals stay intact. The first three opponents have lower magic and speed. The last opponent is unchanged. Story order, shop prices, weapon requirements and gold rewards stay the same.

[Full stat comparison for every adjusted enemy and EXP reward](https://github.com/PokemonGoDB/gameboy-english-patches/blob/tezhong-budui-v1.1/games/tezhong-budui/BALANCE.md)

**What's translated**

The English patch covers 1,668 dialogue and interaction entries and 198 menu entries. It retains 57 existing Latin labels. It also translates the publisher screen, title, equipment and battle graphics, location signs and ending. Character names follow the English Final Fantasy VIII series names where the roles match. Some narrow equipment fields use abbreviations such as Shear Trg and Mtl Knuckle.

**Testing and known issues**

The released Balanced build reached THE END at level 91 in PyBoy. The automated route read game state to navigate and used controller inputs to play. It lost twice, restarted and loaded normal in-game saves. A separate button replay reproduced both losses and the ending. The run used no cheats, memory edits or emulator save-state reloads. It used the library, equipped spells and upgraded weapons. Timing and preparation still matter, especially at Dollet and the Brothers.

For Standard, the opening, a victory, a defeat and all four save slots were tested. The ending was checked with emulator assistance. A full controller-only clear of Standard remains unverified. Standard retains the original EXP and random encounter quirks. Both editions fix a display error that could fill Bahamut’s status page with unrelated text.

**Secrets and unused material**

No working debug menu, level select, sound test or title cheat was found. A citizen's line has an empty trigger area. It was translated and checked separately. Seven of the 21 location signs required forced display during testing. The publisher credit appears at startup. No separate end credits roll was found.

**Changelog**

* **v1.1** adds the optional Balanced Edition, with a complete English translation in each patch. The Standard patch is unchanged.
* **v1.0** was the first English release for the Chinese Game Boy Color cartridge. No ROM is included.
