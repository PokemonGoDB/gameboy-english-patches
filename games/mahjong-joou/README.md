# Mahjong Queen (Game Boy Color) - AI English translation patch v1.1

**Mahjong Queen** (麻雀女王, Mahjong Joou) is a 2000 Game Boy Color mahjong game by Warashi and Mahjong Kobo, released only in Japan. You play riichi mahjong against twelve professional women players, work through their cups in the Queens' Palace, and take two kinds of quiz. It also runs on an original Game Boy and a Super Game Boy. I know of no earlier English patch.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**Changes in v1.1**

The score labels in hand results, Records and Match Replay have their grey background back. A dark outline keeps the letters clear of the frame, even on long names like Haneman and Sanbaiman. The wording and rules are unchanged.

**What's translated**

* **All the messages:** player and opponent profiles, table talk, rule and quiz explanations.
* **Menus,** rules, table calls, winning-hand names, score screens, records, replays and the quizzes.
* **The title logo,** redrawn in English after the original.
* **The Final Stage, the ending and the staff roll.**
* Both the colour art and the separate black and white art for the original Game Boy.

The Warashi and Mahjong Kobo logos are left as they are.

**Names**

The pros are real players. Kaori Shimizu's reading was confirmed; the others use the ordinary reading of their characters, with an initial where the given name was less certain. Winning hands use the usual romaji riichi terms (Riichi, Tanyao, Sanshoku).

**Secrets**

* A developer test menu and a sound test are still in the cartridge, already in English. No button code to open either one was found.
* No cheat codes were found.

**How it was made: AI translation, independent checks, human decisions**

* Claude did the reverse engineering and the hacking and wrote the English from the Japanese. Every word in this game is a drawn picture, so each one was redrawn.
* The title logo was redrawn with OpenAI's Codex, asked to stay close to the Japanese art.
* An independent Claude reviewer checked the screens and the English, and its findings were fixed.
* The judgement calls (title, names and wording) were shown with screenshots and decided by hand.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-menu.png)

3. Opponent profile

   ![Opponent profile](images/03-profile.png)

4. Rules

   ![Rules](images/04-rules.png)

5. Winning hand with the revised Haneman label

   ![Winning hand](images/05-hand.png)

6. All stages clear

   ![All stages clear](images/06-clear.png)

**How to patch**

1. Get your own copy of the original Japanese ROM: Mahjong Joou (Japan) (SGB Enhanced) (GB Compatible), CRC32 `7D83A5E8`, SHA-1 `68f2326f7fa70d0ed0207bd087c6fe26ec6f9a53`.
2. Apply v1.1 directly to the original Japanese ROM with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `C7E06461` (SHA-1 `d1040cf8f20a70d01a7a8b608990f7bef4d44cbe`).
3. Keep the `.gbc` extension.

**Download:** `mahjong-joou-en-v1.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-english-patches/releases/tag/mahjong-joou-v1.1).

**Testing**

Codex fixed the score labels. A separate Codex review checked all 17 result labels and all nine ranks in both Records and Match Replay in colour and monochrome. The reviewer sampled playback in all eight replay slots. Super Game Boy 2 emulation checks covered startup through the Free Play introduction.

* Not played through by hand. The later scenes and the ending were reached by having the game count the cups as won.
* Not tested on real hardware.
* If you find leftover Japanese, cut-off text or a crash, please say where it happened.
