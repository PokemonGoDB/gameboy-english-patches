# Twin (Game Boy) - AI English translation patch v1.0

**Twin** is a role-playing game from Athena, released only in Japan in 1992. Monsters have appeared in the kingdom, and the king sends you to find the Orb that can seal them away. Things do not go to plan. You play as a warrior or a wizard, and can hire a golem to fight beside you. I don't know of an earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Japanese ROM: Twin (Japan), CRC32 `2413ACAA`. Patched ROM CRC32 `0DD72CAB`.

**Download:** `twin-en-v1.0.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/twin-v1.0). Apply it to your own copy of the Japanese ROM with any BPS patcher.

**What's translated**

* **The whole story:** all dialogue, events and the ending.
* **Menus, status screens, shops and battles**, with a new variable-width font.
* **Spells, items, weapons, armour, golems and monsters.**
* **Name entry and passwords** in Latin letters.
* The TWIN logo was already in English and is unchanged.

**Passwords**

The game has no battery save. The king gives you **Mystic Words**, a password, when you want to stop. A password written down from the Japanese game still works. Convert it symbol by symbol with this table (digits are unchanged):

|   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|
| あ = A | い = B | う = C | え = D | お = E | か = F | き = G | く = H |
| け = I | こ = J | さ = K | し = L | す = M | せ = N | そ = O | た = P |
| ち = Q | つ = R | て = S | と = T | な = U | に = V | ぬ = W | ね = X |
| の = Y | は = Z | ひ = a | ふ = b | へ = c | ほ = d | ま = e | み = f |
| む = g | め = h | も = i | や = j | ゆ = k | よ = l | ら = m | り = n |
| る = o | れ = p | ろ = q | わ = r | が = s | ぎ = t | ぐ = u | げ = v |
| ご = w | ざ = x | じ = y | ず = z | ぜ = & | ぞ = = |  |  |

**Secrets**

* I found no debug menu, sound test or button codes.
* Two items have names and data but, according to the Japanese fan site gesato.com/gb/twin, cannot be obtained in normal play: the **Baian Needle** and **Angel Breath**. Both are translated. I did not check the claim myself.

**Quirks in the original** (reported by the same site, not changed)

* Losing to the final boss returns you to the king's room with a broken map.
* A golem's defense is recalculated from your level after entering a password.
* Treasure chests (except key items) refill after entering a password.

**How it was made: AI translation and an independent check**

* Claude did the reverse engineering, translation and hacking.
* Independent Claude reviewers checked the screens, the English and the code.
* It was tested in emulators, not on a real Game Boy.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Story

   ![Story](images/02-story.png)

3. The Spirit King (the hero is called Hero here)

   ![The Spirit King (the hero is called Hero here)](images/03-spirit-king.png)

4. Magic menu

   ![Magic menu](images/04-magic.png)

5. Item and weapon shops

   ![Item and weapon shops](images/05-shops.png)

6. Golems for hire

   ![Golems for hire](images/06-golems.png)

7. Battles

   ![Battles](images/07-monsters.png)

8. Mystic Words

   ![Mystic Words](images/08-password.png)
