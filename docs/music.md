# Music and sound in Seima Densetsu 3x3 Eyes

Where the game's music comes from and which scripts and files choose it. Made from the event scripts, text scripts, text strings, map scripts and hint scripts of all EV, MAP and PLAY files, and from _000PRG.DAT.

## How it works

- **Two kinds of music.** Most field music is PCM: a sound bank (a complete sub-CPU sound driver with its songs and samples) plays on the RF5C164 chip. Cutscenes mostly use CD audio tracks (the disc has 47 tracks).
- **Sound banks.** Every MAP file has its own bank at file offset 0x28000 (0x20000 bytes). The 18 BNK files are extra banks. Each bank is named `3X3BNK<id>.S28` in its header; the id is used below. A bank holds one song or two: in two-song banks song 0x81 is the battle theme (the same in every bank) and 0x82 is the area theme; one-song banks have just 0x81.
- **Which bank is loaded.** The byte at RAM $7022 selects it: 0 or FF = the current MAP's own bank, 0x01-0x9F = the bank in 00MAPnn.DAT, 0xA0+n = BNK file n. It is cleared on every map load (RAM 0x742E), so a map always starts with its own bank, and reloaded after each battle when it is not 0/FF (RAM 0x17ED4). The loader is SUB_603E in the SP module.
- **Commands** go to SUB_6042 as a word: 00xx = sound effect xx; 01xx = PCM driver command (0x81/0x82 songs, E0 fade out, E1 stop all, E2 pause, E3 resume, E4 key off); 02xx-06xx = CD audio track xx (the high byte is a mode); 07xx-09xx = further CD commands.

## Where music commands are found

| Place | Bank select | Sound command | Used for |
|---|---|---|---|
| Event scripts (EV event block) | opcode 4D (`load_bank`) | opcode 42 (`sound`) | changing the music in cutscenes and special areas, CD tracks |
| Text strings (EV text block) | - | control code E7F8 + word, inside the dialogue | CD tracks and fades timed with the dialogue (59 strings) |
| Text scripts (EV text block) | opcode 75 (never used) | opcode 66 | sound effects only |
| Hint scripts (PLAY files) | opcode 75 | opcode 66 | not used |
| Map scripts (MAP files, EV +0x2A) | - | - | none |
| Battle animation scripts | - | RAM 0x1D0F8 | battle sound effects |
| _000PRG.DAT | clears $7022 on map load, reloads it after battles | - | - |

The MAP header has no music field: a map plays the area theme of its own bank.

## Sound banks

"Loaded by" lists the event scripts that switch to the bank with opcode 4D (value in brackets). Entries marked * are in event code that the script dumper does not reach (found by searching for the opcode followed by a sound command); the bank number is still certain.

| Bank id | In | Songs | Maps that use it as their own bank | Loaded by event scripts | Status |
|---|---|---|---|---|---|
| 01 | MAP 2D 3A 79 7A | 2 | 2D Takuhi scene, 3A Kunlun path, 79, 7A | - | used |
| 02 | BNK000 | 1 | - | EV00005 (A0)*, EV00031 (A0)*, EV0003B (A0), EV0003E (A0)*, EV00043 (A0) | used |
| 03 | MAP 81; BNK001 | 1 | 81 Side quest | EV00005 (A1)*, EV0003C (A1)*, EV0004B (A1)*, EV0004D (A1)* | used |
| 04 | MAP 30 3B 77 7B | 2 | 30 Longmen Grottoes 竜門石窟, 3B Kunlun, 77, 7B | - | used |
| 05 | MAP 16 17 | 2 | 16 Harajuku 原宿, 17 Setagaya 世田谷 | - | used |
| 06 | MAP 1E 45 | 1 | 1E Danupaa ダヌパァ, 45 Nomad tent | - | used |
| 07 | BNK002 | 1 | - | EV000FD (A2) | used |
| 08 | MAP 05 | 1 | 05 Yougekisha | - | used |
| 09 | BNK003 | 1 | - | - | **unused** |
| 0A | BNK004 | 1 | - | - | **unused** |
| 0B | MAP 42 4B 4C 4D 82 | 1 | 42 Old man who teaches a women', 4B 元老師, 4C Martial arts master who teac, 4D 拳術 … | - | used |
| 0C | MAP 1D 59 5A | 2 | 1D Palace prison, 59 Vienu, 5A Palace | EV000D7 (59)*, EV000D8 (59)*, EV000E0 (59), EV000E1 (59) | used |
| 0D | MAP 43 44 | 1 | 43 Shop and inn, 44 Shop and inn | - | used |
| 0E | MAP 3D 4E 4F 50 51 52 | 1 | 3D Barrier shrine 1, 4E Barrier shrine 2, 4F Barrier shrine 3, 50 Barrier shrine 4 … | - | used |
| 0F | BNK005 | 2 | - | EV00086 (A5), EV00087 (A5), EV00088 (A5), EV00099 (A5), EV000C8 (A5), EV000C9 (A5) | used |
| 10 | MAP 37 | 2 | 37 迅鬼 | - | used |
| 11 | MAP 06 | 2 | 06 Huang Mansion | - | used |
| 12 | MAP 08 | 1 | 08 | - | used |
| 14 | MAP 27 58 8B | 1 | 27 Dungeon leading to the holy , 58 Dungeon, 8B Passage between the Longmen  | - | used |
| 15 | MAP 41 | 2 | 41 Hong Kong International Airp | EV00031 (41) | used |
| 16 | MAP 2F 39 49 76 83 | 2 | 2F Kunlun 昆侖 entrance, 39 呪鬼, 49 Unknown, 76 … | - | used |
| 17 | BNK006 | 2 | - | - | **unused** |
| 18 | MAP 38 | 2 | 38 呪鬼 | EV0008D (38) | used |
| 19 | MAP 14 | 2 | 14 East Shinjuku 東新宿 | - | used |
| 1A | MAP 12 36 4A 5E 78 | 2 | 12 Road closed by a rockfall, 36 Meeting Benares after coming, 4A Dungeon, 5E Sati and the 小竜 … | - | used |
| 1B | MAP 2C 31 7F 87 8A | 2 | 2C Kowloon dungeon, 31 Underground passage between , 7F Kowloon dungeon, 87 Side quest … | - | used |
| 1C | MAP 04 5C 88 | 1 | 04 Kowloon, 5C Kowloon, 88 Kowloon | EV00012 (5C) | used |
| 1D | BNK007 | 1 | - | - | **unused** |
| 1E | MAP 0C 0E 10 11 1F 80 | 1 | 0C Nanning, 0E Changsha, 10 Fuzhou 福州, 11 Ningbo 寧波 … | - | used |
| 1F | MAP 13 | 1 | 13 Tokyo | - | used |
| 20 | MAP 28 29 2B | 1 | 28 Holy land town of the 三只眼, 29 鬼眼城下町, 2B Village whose chief has serv | EV000C8 (28), EV000C9 (28) | used |
| 21 | BNK008 | 1 | - | - | **unused** |
| 22 | MAP 1A 1B | 1 | 1A Vienu ヴィエヌ, 1B Bijaria ビジャリア | - | used |
| 23 | MAP 19 20 | 1 | 19 Pokhara, 20 Temple town of ダ・ラーラ | - | used |
| 24 | MAP 3C 7C | 2 | 3C 獣魔窟, 7C | - | used |
| 25 | MAP 53 54 | 2 | 53 Tokyo, 54 East Shinjuku | - | used |
| 26 | MAP 18 | 2 | 18 Kouka girls' school 講華女学院 | - | used |
| 27 | MAP 07 84 86 89 | 2 | 07 Macau, 84 Macau, 86 Macau, 89 Macau | - | used |
| 28 | MAP 09 | 2 | 09 Royal Soarer entrance and fi | - | used |
| 29 | MAP 01 5B 64 65 66 67 68 6C 6D 6E 6F 70 | 2 | 01 Western world map, 5B, 64, 65 … | - | used |
| 2A | MAP 03 | 2 | 03 Hong Kong | - | used |
| 2B | MAP 1C 85 | 2 | 1C 憑魔宮, 85 Side quest | EV00125 (1C) | used |
| 2C | MAP 21 23 71 | 2 | 21 ガル寺院 Garu temple, 23 Great temple 大寺院, 71 Great temple | EV0011E (21), EV0011F (21) | used |
| 2D | MAP 00 5F 60 61 62 63 | 2 | 00 China world map, 5F, 60, 61 … | EV00012 (00)* | used |
| 2E | MAP 56 | 2 | 56 Harajuku | - | used |
| 2F | MAP 15 | 2 | 15 Yakumo's school | - | used |
| 30 | BNK009 | 1 | - | - | **unused** |
| 31 | MAP 2E 57 75 | 2 | 2E 呂醒仙人, 57 呪鬼, 75 | EV000D2 (2E), EV000D3 (2E), EV0011E (2E), EV0011F (2E) | used |
| 32 | MAP 22 34 55 | 2 | 22 ルト寺院 Ruto temple, 34 Ayanokouji house, 55 Yakumo's school during the 剛 | EV00122 (34), EV00123 (34) | used |
| 33 | MAP 32 35 74 | 2 | 32 呪泉洞, 35 Camp before the 白魔狼, 74 | - | used |
| 34 | MAP 40 7E | 2 | 40 Kigan castle, 7E | - | used |
| 35 | BNK00A | 1 | - | - | **unused** |
| 36 | MAP 0A 0B 33 72 73 | 2 | 0A Royal Soarer floors 6, 0B Royal Soarer floors 17, 33 East Shinjuku, 72 … | EV00027 (0A), EV000B5 (0A), EV000BE (0A), EV000C1 (0A) | used |
| 37 | MAP 48 5D | 2 | 48 Prologue (Tokyo bar), 5D Ending scene | EV0011E (5D), EV0011F (5D) | used |
| 38 | MAP 26 3E | 2 | 26, 3E Approach to Kigan castle | EV000CA (3E), EV000CB (3E), EV000E0 (3E), EV000E1 (3E) | used |
| 39 | MAP 3F 7D | 2 | 3F Crystal room, 7D | EV000E0 (3F), EV000E1 (3F) | used |
| 3A | MAP 02 69 6A 6B | 2 | 02 Holy land world map. Variant, 69, 6A, 6B | - | used |
| 3B | BNK00B | 2 | - | EV00099 (AB), EV000B7 (AB)*, EV000B8 (AB)*, EV000C6 (AB), EV000C7 (AB), EV000D4 (AB), EV000D5 (AB) | used |
| 3C | MAP 2A | 1 | 2A 語り部の村 | - | used |
| 3D | BNK00C BNK00F BNK010 BNK011 | 1 | - | - | **unused** |
| 3E | MAP 0D 25 | 1 | 0D Shrine, 25 Dungeon between the great te | - | used |
| 3F | MAP 0F 24 46 47 | 1 | 0F Old man's village, 24 ドニントン, 46 Snake island village, 47 つぼじいさん | - | used |
| 6A | BNK00D | 2 | - | EV0006F (AD), EV000A9 (AD)*, EV000AA (AD)*, EV000C1 (AD) | used |
| 6B | BNK00E | 2 | - | - | **unused** |

## Unused songs

No event script, text script, text string, hint script, map script or PRG routine selects these banks, and no MAP file has them as its own bank. Searching the event code that the dumper does not reach (opcode 4D followed by a sound command) found 25 more bank loads, but all of them load banks that are already used (A0, A1, AB, AD, 00, 59, FF). So the unused songs stay unused:

| BNK file | Bank id | Would be selected with | Song |
|---|---|---|---|
| BNK003 | 09 | 4D A3 | 1 song (0x81) |
| BNK004 | 0A | 4D A4 | 1 song (0x81) |
| BNK006 | 17 | 4D A6 | battle theme + 1 song (0x82) |
| BNK007 | 1D | 4D A7 | 1 song (0x81) |
| BNK008 | 21 | 4D A8 | 1 song (0x81) |
| BNK009 | 30 | 4D A9 | 1 song (0x81) |
| BNK00A | 35 | 4D AA | 1 song (0x81) |
| BNK00C | 3D | 4D AC | 1 song (0x81) |
| BNK00F | 3D | 4D AF | 1 song (0x81) |
| BNK010 | 3D | 4D B0 | 1 song (0x81) |
| BNK011 | 3D | 4D B1 | 1 song (0x81) |
| BNK00E | 6B | 4D AE | battle theme + 1 song (0x82) |

Bank 07 (BNK002) is loaded only by EV000FD on MAP48, the prologue in the Tokyo bar, so it is the prologue music.

BNK00F, BNK010 and BNK011 are copies of BNK00C (bank 3D). The song in BNK007 (bank 1D) is a variant of the battle theme. The rendered songs are in `unused_songs_mp3.zip`.

## PCM driver commands used

| Command | Meaning | Event scripts | Text strings |
|---|---|---|---|
| 0182 | song 0x82 (area theme) | 77 | 4 |
| 01E0 | fade out | 69 | 15 |
| 01E1 | stop all | 3 | 0 |
| 01E2 | pause | 1 | 1 |
| 01E3 | resume | 1 | 0 |

Typical sequence in an event script: `sound 0x01E0` (fade out), `load_bank` with another bank, then `sound 0x0182` to start its song; at the end `load_bank 0xFF` and `sound 0x0182` bring back the area theme.

## CD audio tracks used

High byte = mode. In the dialogue strings a track is nearly always given twice: first with mode 06 (usually together with a PCM fade-out) and later with mode 03, so 06 probably prepares or cues the track and 03 starts it. Modes 07 and 08 occur with tracks 0x10, 0x11, 0x26 and 0x29, and 09 once (0x0900).

| Track | Modes | Used in |
|---|---|---|
| 0 (0x00) | 09 | EV000C1 (MAP32(呪泉洞) st0-5, MAP74 st0-5) (event script) |
| 2 (0x02) | 03, 06 | EV00042 (MAP0B(Royal Soarer floors 17) st0-26) (dialogue) |
| 3 (0x03) | 03, 06 | EV00017 (MAP05(Yougekisha) st0) (dialogue) |
| 4 (0x04) | 03, 06 | EV00033 (MAP07(Macau) st3) (dialogue) |
| 5 (0x05) | 03, 06 | EV00027 (MAP06(Huang Mansion) st0-1) (dialogue) |
| 6 (0x06) | 03, 06 | EV00125 (MAP59(Vienu) st0-26) (dialogue) |
| 7 (0x07) | 03, 06 | EV00047 (MAP0C(Nanning) st6) (dialogue) |
| 8 (0x08) | 03, 06 | EV000D0 (MAP38(呪鬼) st0-26) (dialogue); EV000D1 (unused EV) (dialogue) |
| 9 (0x09) | 03, 06 | EV00122 (MAP57(呪鬼) st0-26) (event script); EV00123 (unused EV) (event script); EV00122 (MAP57(呪鬼) st0-26) (dialogue); EV00123 (unused EV) (dialogue) |
| 10 (0x0A) | 03 | EV000D4 (MAP3A(Kunlun path) st0-26, MAP79 st0-26 …) (dialogue); EV000D5 (unused EV) (dialogue) |
| 11 (0x0B) | 03, 06 | EV0003C (MAP09(Royal Soarer entrance and fi) st0-3) (dialogue) |
| 13 (0x0D) | 03, 06 | EV000AB (MAP2B(Village whose chief has serv) st0-14) (dialogue) |
| 14 (0x0E) | 03, 06 | EV0012F (MAP5E(Sati and the 小竜) st0-26) (dialogue); EV00130 (unused EV) (dialogue); EV00131 (unused EV) (dialogue); EV00132 (unused EV) (dialogue) |
| 15 (0x0F) | 03, 06 | EV0012F (MAP5E(Sati and the 小竜) st0-26) (dialogue); EV00130 (unused EV) (dialogue); EV00131 (unused EV) (dialogue); EV00132 (unused EV) (dialogue) |
| 16 (0x10) | 03, 07, 08 | EV00059 (MAP11(Ningbo 寧波) st8) (dialogue) |
| 17 (0x11) | 03, 06, 07, 08 | EV00016 (MAP04(Kowloon) st18-26) (event script); EV00043 (MAP88(Kowloon) st0-26) (event script); EV00016 (MAP04(Kowloon) st18-26) (dialogue); EV00043 (MAP88(Kowloon) st0-26) (dialogue) |
| 18 (0x12) | 03, 06 | EV00099 (MAP23(Great temple 大寺院) st0-13) (event script); EV00099 (MAP23(Great temple 大寺院) st0-13) (dialogue); EV0009A (MAP23(Great temple 大寺院) st14-26) (dialogue); EV0009B (unused EV) (dialogue) |
| 19 (0x13) | 03, 06 | EV00099 (MAP23(Great temple 大寺院) st0-13) (dialogue); EV0009A (MAP23(Great temple 大寺院) st14-26) (dialogue); EV0009B (unused EV) (dialogue) |
| 20 (0x14) | 03, 06 | EV000D4 (MAP3A(Kunlun path) st0-26, MAP79 st0-26 …) (event script); EV000D5 (unused EV) (event script); EV000D4 (MAP3A(Kunlun path) st0-26, MAP79 st0-26 …) (dialogue); EV000D5 (unused EV) (dialogue) |
| 21 (0x15) | 03, 06 | EV00003 (MAP02(Holy land world map. Variant) st0-14, MAP69 st0-14 …) (event script); EV00003 (MAP02(Holy land world map. Variant) st0-14, MAP69 st0-14 …) (dialogue); EV00004 (MAP02(Holy land world map. Variant) st15-26, MAP69 st15-26 …) (dialogue) |
| 22 (0x16) | 03, 06 | EV000DB (MAP3E(Approach to Kigan castle) st0-14) (event script); EV000DB (MAP3E(Approach to Kigan castle) st0-14) (dialogue) |
| 23 (0x17) | 03, 06 | EV000DB (MAP3E(Approach to Kigan castle) st0-14) (dialogue) |
| 24 (0x18) | 03, 06 | EV000DC (MAP3E(Approach to Kigan castle) st15-26) (event script); EV000DD (unused EV) (event script); EV000DC (MAP3E(Approach to Kigan castle) st15-26) (dialogue); EV000DD (unused EV) (dialogue) |
| 25 (0x19) | 03, 06 | EV000E0 (MAP40(Kigan castle) st0-26, MAP7E st0-26) (event script); EV000E1 (unused EV) (event script); EV000E0 (MAP40(Kigan castle) st0-26, MAP7E st0-26) (dialogue); EV000E1 (unused EV) (dialogue) |
| 26 (0x1A) | 03, 06 | EV00125 (MAP59(Vienu) st0-26) (dialogue) |
| 27 (0x1B) | 03, 06 | EV00126 (MAP5A(Palace) st0-26) (dialogue) |
| 28 (0x1C) | 03 | EV000E0 (MAP40(Kigan castle) st0-26, MAP7E st0-26) (dialogue); EV000E1 (unused EV) (dialogue) |
| 30 (0x1E) | 03, 06 | EV0012D (MAP5D(Ending scene) st0-26) (dialogue); EV0012E (unused EV) (dialogue) |
| 31 (0x1F) | 03, 06 | EV000A0 (MAP26 st0-26) (event script); EV000A0 (MAP26 st0-26) (dialogue) |
| 32 (0x20) | 03, 06 | EV0011E (MAP55(Yakumo's school during the 剛) st0-26) (dialogue); EV0011F (unused EV) (dialogue) |
| 33 (0x21) | 03, 06 | EV0011E (MAP55(Yakumo's school during the 剛) st0-26) (dialogue); EV0011F (unused EV) (dialogue) |
| 34 (0x22) | 03, 06 | EV0011E (MAP55(Yakumo's school during the 剛) st0-26) (dialogue); EV0011F (unused EV) (dialogue) |
| 35 (0x23) | 03 | EV0011E (MAP55(Yakumo's school during the 剛) st0-26) (dialogue); EV0011F (unused EV) (dialogue) |
| 36 (0x24) | 03, 06 | EV00042 (MAP0B(Royal Soarer floors 17) st0-26) (dialogue) |
| 37 (0x25) | 03, 06 | EV00029 (MAP06(Huang Mansion) st3) (dialogue) |
| 38 (0x26) | 06, 08 | EV00029 (MAP06(Huang Mansion) st3) (dialogue) |
| 39 (0x27) | 03, 06 | EV000C6 (MAP34(Ayanokouji house) st0-26) (dialogue); EV000C7 (unused EV) (dialogue) |
| 40 (0x28) | 03, 06 | EV00001 (MAP04(Kowloon) st5) (event script); EV00001 (MAP04(Kowloon) st5) (dialogue); EV00129 (MAP5C(Kowloon) st5) (dialogue); EV0012C (MAP5C(Kowloon) st18-26) (dialogue) |
| 41 (0x29) | 03, 06, 07, 08, 09 | EV000C1 (MAP32(呪泉洞) st0-5, MAP74 st0-5) (event script); EV000C1 (MAP32(呪泉洞) st0-5, MAP74 st0-5) (dialogue) |
| 42 (0x2A) | 03 | EV0012D (MAP5D(Ending scene) st0-26) (dialogue); EV0012E (unused EV) (dialogue) |
| 43 (0x2B) | 03, 06 | EV0012D (MAP5D(Ending scene) st0-26) (dialogue); EV0012E (unused EV) (dialogue) |
| 44 (0x2C) | 03 | EV0012D (MAP5D(Ending scene) st0-26) (dialogue); EV0012E (unused EV) (dialogue) |
| 45 (0x2D) | 03 | EV0012D (MAP5D(Ending scene) st0-26) (dialogue); EV0012E (unused EV) (dialogue) |
| 46 (0x2E) | 03 | EV0012D (MAP5D(Ending scene) st0-26) (dialogue); EV0012E (unused EV) (dialogue) |
| 47 (0x2F) | 03, 06 | EV000FD (MAP48 st0-26) (dialogue) |

Tracks not used by any script: 12, 29. Track 1 is the data track.
