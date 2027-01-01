# Gyouten Ningen Batseelor: Doctor Guy's Ambition (Game Boy Color) - AI English translation patch v1.0.1

**Gyouten Ningen Batseelor: Doctor Guy no Yabou** (仰天人間バトシーラー ドクトルガイの野望) is Konami's 2001 comedy RPG based on the children's anime known in some countries as *Captain Fatz and the Seamorphs*. It was released only in Japan. Captain Fatz, a round hero with a huge appetite who can morph into Captain Guts, chases the mad Doctor Guy across eight worlds to recover the Peace Stones, gathering friends and collecting stickers on the way.

> **Please read:** this translation was made **with AI** (Anthropic's Claude, with OpenAI's Codex for the title art), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

Each picture shows the original game on the left and the patched game on the right.

![Title screen](images/title.png)

![Dialogue](images/01-dialogue.png) ![Field menu](images/02-menu.png)
![Status](images/03-status.png)
![Captain Fatz with all skills learned](images/03-skills.png)
![Sticker book](images/04-sticker.png)
![Battle](images/05-battle.png) ![Staff roll](images/06-credits.png)

**What's translated**

* The whole script: every conversation, choice, narration screen and chapter.
* Menus, battles, items, skills, monsters, the sticker book and system messages.
* Graphics: the title logo and subtitle, the chapter cards and the staff roll.

**Secrets and unused content**

No button codes were found. The developers' own menus are still in the game, but nothing opens them. Their text is translated, and the optional **Debug Edition** makes them reachable.

* **Debug Menu.** *Jump Ahead* starts any of chapters 1 to 10 or jumps to a map, *View Art* is a picture viewer and *SE & Music* is a sound test (reset to leave it).
* **Longer options list.** Wall walking, All Stickers, a save-anywhere debug save and load, Level Up, All Skills, Item +1 and Full Heal.

![Debug menu](images/secret-debug-menu.png)

## How to patch

Start with your own copy of the original game.
Japanese ROM: Gyouten Ningen Batseelor - Doctor Guy no Yabou (Japan), CRC32 `B17DC263`, SHA-1 `B72E885BAEEB27CB32DE5B5DCEDB632537898C33`.

Download **one** patch from the [v1.0.1 release](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/batseelor-v1.0.1).
Apply it directly to the Japanese ROM with Floating IPS, beat or ROM Patcher JS.
Keep the `.gbc` extension. The game requires Game Boy Color.

| Edition | Patch | Patched CRC32 | Patched SHA-1 |
|---|---|---|---|
| Standard | `batseelor-en-v1.0.1.bps` | `C4ECBFA9` | `654CB425C9AE303288F73B966CED5524CAE075A3` |
| Debug | `batseelor-debug-en-v1.0.1.bps` | `FB9FEB38` | `7EB633F6C7F6E80D4FBD3FC96CF33A85BFF61BC2` |

## Testing and limits

Both editions passed emulator comparisons against the Japanese game for
all ten party members and all 140 skill names in both directions. These
checks used a full party and learned skills set in memory. All Skills was
also tested through the Debug Edition menus. Both patches were rebuilt
and tested for crashes.

The continuous new-game replay reached the first town and field menus.
It did not cover the full first 90 minutes, every lesson, story battle
or later chapter through the ending. Chapter starts, battles and the staff
roll were checked separately using debug or forced entry. Rare enemy
messages, cures and conditional popups were not all triggered in live play.
The sticker trade ran between two emulated consoles. We sampled the sound
test controls with audio muted and did not assess sound output. We displayed
all chapter jump options and launched only the first point in each chapter.

Not tested on real hardware.
Not played through by hand.

## Changelog

**v1.0.1** — When a party member knew many skills, the last few names on the Status
screen could overwrite the character's name, level, heading and first skills.
Both editions now show the full list and respond to left and right presses
while you switch party members.

**v1.0** — First release.
