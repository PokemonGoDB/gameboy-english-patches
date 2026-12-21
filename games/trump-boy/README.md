# Trump Boy (トランプボーイ) — English v1.0-rc1

[Download the BPS patch](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/trump-boy-v1.0-rc1/trump-boy-en-1.0-rc1.bps) · [Screenshots](https://github.com/PokemonGoDB/gameboy-english-patches/releases/download/trump-boy-v1.0-rc1/trump-boy-screens-1.0-rc1.zip) · [Release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/trump-boy-v1.0-rc1)

Play Daifugo, Speed and Memory in English on Game Boy. This release candidate includes translated menus, opponent names, match results and the hidden sound test.

### Applying the patch

1. Make a copy of your Japanese Trump Boy ROM (32 KiB, CRC32 `FD16AC45`).
2. Apply `trump-boy-en-1.0-rc1.bps` to the copy with [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or another BPS patcher.
3. Check that the English ROM has CRC32 `F635C6BB`. No ROM is included.

### Sound test and credits

Leave **1PLAYER** selected at the title screen. Tap **Up, Down, Left, Right** twice, releasing each direction, then press **Start**. Up and Down switch between BGM and SFX. Left and Right select a track. **A** plays it and **B** stops it.

### Testing and credits

Build 37 corrects Memory’s single-player timing while preserving linked play. Emulator tests compared two full Daifugo tournaments and 22 Speed and Memory matches with the Japanese game. Link tests included English and Japanese players in both host positions. Physical link hardware remains untested.

Local AI models produced the initial translation. Codex reviewed and revised the text, lettering and game code. Independent review and final editorial decisions are still pending. Please don’t repost this hobby translation on ROM hacking sites.

The screenshot archive shows the Japanese original on the left and English on the right, starting with the title, then game selection, Daifugo results, Speed results, Memory results and the sound test.
