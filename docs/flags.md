# Event flags of Seima Densetsu 3x3 Eyes

This lists every event flag the game uses, what it means, and where it is set, cleared and tested. It was made from the event scripts, text scripts and map scripts of all EV and MAP files, the spawn conditions in the EV files and the program code in _000PRG.DAT.

## How flags work

- A flag id is 13 bits (0x0000-0x1FFF).
- Storage: ids below 0x100 at $BE180 + id/8. 0x100-0x10FF at $BE200 + (id-0x100)/8, bit id&7. Ids from 0x1100 wrap: (id-0x1200)&0x3FF gives a bit in $BE100-$BE17F.
- 0x10C0-0x10FF ($BE3F8-$BE3FF) and 0x1300-0x14FF ($BE120-$BE15F) are used by the engine. Part of $BE140-$BE15F is overwritten by the engine (see below).
- In flag-op words (event opcode 27, map-script flag_op, text opcode lists) the top 3 bits are the action: 0 set, 1 clear, 2 toggle.
- Spawn records (EV header +0E) start with a condition list. Each word is a flag; the top 3 bits say how it is combined: 0 = take, 1 = or, 2 = xor, 3 = and not, 4 = and. FFFE = not, FFFF = end, FFFD = always. The table below lists these as "spawn".

## Flags used by the program (_000PRG.DAT)

Addresses are RAM addresses (file offset + 0x7200).

| Flag | Name | What the program does |
|---|---|---|
| 0x10C0 | Cutscene mode | BE3F8 bit 0. While set there are no random encounters (0x26A5C) and no tile triggers (0x24FF8). Set by event opcode 5D and by many event scripts; cleared by them and by the main loop when a job ends (0x781E). |
| 0x10C8 | Start the ending | BE3F9 bit 0, tested every frame by the main loop (0x76E8). Set by the ending event scripts (EV000A0, EV000FD, EV0012D). |
| 0x10D0 | Palette animation | Set and cleared by event scripts (EV00011, EV000C1) and the MAP05 map script. |
| 0x10C1-0x10C4 | Temporary event flags | Engine range, used as scratch flags by a few event scripts (dog race, Jusendou, Jukki, job 4). |
| 0x1080-0x1087 | Dog race (Macau) | Set and cleared by EV0003A and the MAP07/MAP08 map scripts; ticket and prize state. |
| 0x1300 | Temporary | Set when a menu choice is confirmed (0x21334); cleared on every map load (0x74DA). |
| 0x0625 | Kunlun prompt | Cleared on every map load (0x74E2). After 0x619 is set, standing in a certain rectangle on MAP30, MAP8B or another map shows a button prompt and sets it (0x177F0). |
| 0x13F0 | Airport menu used | $BE13E, set to 1 by the flight menu (0x21322), cleared on map load (0x743E). Tested by the airport texts EV000E2-E9. |
| 0x13F8 | Airport menu choice | $BE13F = (map number x 2) or choice (0x2131C); text scripts test bit 0. |
| 0x1320 | Result store | Not touched by the PRG; text scripts store the result byte here (Maten scroll pieces). |
| 0x1440 | Yes/No answer | $BE148, written by text opcodes 08/09 after the Yes/No box (0x230F2). Set probably means No. |
| 0x1450 | $BFBA0 bit 0 | $BE14A = low byte of $BFBA0, copied by 0x23CA2. $BFBA0 is set to 1-4 on map entry (0x8AF0). Meaning unclear. |
| 0x1400-0x145F | Actor selection cache | $BE140-$BE15A are rebuilt by ActorSelectionCache_Rebuild (0x23C76): do not use these ids as story flags. |
| 0x14F0 | Job chosen | Set by the job/route menu when you commit to a job (0x2676E), cleared when the menu is opened (0x267F4). While set, the field start-up (0x17FC4) and the code after message 0xA3 (0x7920) put you back at Yougekisha (MAP05, spawn 2); 0x15C24 and 0x1756E skip a leader script while it is set. Probably the return after a failed or given-up job. |
| 0x14F1 | On a job | Set by the area scripts of every job map MAP80-8A, cleared by the job menu. When MAP05 is entered with it set (0x75FC, 0x77FE) the job ends: the saved party is restored, 0x10C0 is cleared and the PLAY number is restored. |
| 0x14F2 | Job succeeded | Set by the job events, cleared by the job menu (0x26782). When set, the warp back restores the party saved before the job (0x26900). |
| 0x02F3 | Map-entry auto-walk | Set on map entry when an auto-walk starts (0xC54A), cleared when it ends (0xC6FE). Tested by the MAP00 map script. |
| 0x1204 | Changsha inn walk | Set by the inn text (EV0004D-4F). While set, an actor walk type is changed (0xC506); cleared when the walk ends (0xC6D4). |
| 0x0700 | Beast cave actors | An actor routine (0xC0C0) only keeps its state while 0x700 is set. |
| 0x0485 | 魂憧鏡 received | Set by the PRG when 魂憧鏡 (Soul-Yearning Mirror, 0x10AA) is written to a character slot (0x12C9E). |
| 0x0018, 0x065B | 聖魔の杖 received | Both set by the PRG when 聖魔の杖 (Staff of the Holy Demon / Staff of Seima, 0x10AB) is written to a character slot (0x12CBE). |
| 0x132F | $BFDB0 = 0x18 | Set at 0x1746A when $BFDB0 is 0x18 after a counter update. |
| 0x019F | No encounters in Tokyo | On MAP53-MAP55, no random encounters while 0x19F is set (0x26A4E). |

### Map redirects

Before a MAP is loaded, the program looks up the map in the redirect table (RAM 0x7FA8) and may load another map instead (routines at RAM 0x7D4C-0x7F6A).

| Map | Condition | Loaded instead |
|---|---|---|
| MAP04 Kowloon | 0x1D9 set | MAP5C |
| MAP5C Kowloon | 0x2D9 set and 0x2F4 clear | MAP04 |
| MAP01, MAP64-68 Western world map | 0x4C9 set | MAP01 -> MAP5B, MAP64-68 -> MAP6C-70 |
| MAP36, MAP37 | 0x4C9 set | MAP5E |
| MAP00 China world map | EV index < 3 | MAP41 spawn 2 or MAP03 (no flag) |
| MAP13, MAP14, MAP15 (Tokyo) | EV index < 3 | MAP53, MAP54, MAP55 (no flag) |
| MAP1F Kunming | 0x505 set and 0x50C clear | MAP57 |
| MAP24 Donington | 0x63F set | MAP58 |
| MAP39 | 0x529 set and 0x52A clear | MAP38 spawn 2, then sets 0x52A |
| (no map uses it) | 0x2D7 set and 0x2D9 clear | MAP56 |
| (no map uses it) | 0x427 and 0x429 set | MAP5A |
| (unreachable code at 0x7F16) | 0x194 set and 0x195 clear | MAP53 spawn 6, then sets 0x195 |

### Story progression table

RAM 0x7C46 (file 0x0A46), read by AreaRouter_SelectNextArea (RAM 0x7BAA) when a map is entered. 8-byte records: flag (byte, 0x00-0xFF), map (FF = any), second flag (word, FFFF = none), new EV index, new PLAY number, highest current EV index for which the record applies. The low flags 0x0001-0x0018 are therefore the chapter flags that move the story on.

| Flag | Map | Also needs | EV index | PLAY |
|---|---|---|---|---|
| 0x0001 | MAP05 | - | 1 | 02 |
| 0x0002 | MAP04 | - | 2 | 03 |
| 0x0002 | MAP53 | 0x0183 | 2 | 04 |
| 0x0003 | MAP03 | - | 3 | 05 |
| 0x0004 | MAP03 | - | 4 | 06 |
| 0x0007 | MAP03 | - | 5 | 07 |
| 0x0007 | MAP05 | - | 5 | 07 |
| 0x0007 | MAP13 | 0x02CE | 5 | 08 |
| 0x0007 | MAP34 | 0x02DA | 5 | 09 |
| 0x0007 | MAP00 | 0x02EF | 5 | 0A |
| 0x0006 | MAP05 | - | 6 | 0C |
| 0x0006 | MAP0C | 0x0280 | 6 | 0C |
| 0x0009 | MAP05 | - | 7 | 0E |
| 0x0012 | MAP0E | - | 8 | 0F |
| 0x0012 | MAP00 | 0x0589 | 8 | 10 |
| 0x0010 | MAP05 | - | 9 | 12 |
| 0x000C | MAP1A | - | 10 | 13 |
| 0x000E | MAP1B | - | 11 | 14 |
| 0x000F | MAP19 | - | 12 | 15 |
| 0x0014 | MAP20 | - | 13 | 16 |
| 0x0015 | MAP02 | - | 14 | 17 |
| 0x0015 | MAP2B | 0x0654 | 14 | 19 |
| 0x0018 | MAP02 | - | 15 | 1A |

### Party members met

The word at $BE126 (flags 0x1330-0x133F) has one bit per party member: bit 0 Yakumo (0x1338), 1 Pai (0x1339), 2 Ling Ling (0x133A), 3 Meixing (0x133B), 4 Long (0x133C), 5 Haan (0x133D), 6 Gupta (0x133E), 7 Jake (0x133F), 8 Sati (0x1330), 9 Homura (0x1331). The new-game code writes 3 (Yakumo and Pai, RAM 0x738E); each joining scene sets its member's flag. The routine at RAM 0x21714 ANDs a character mask with this word and prints the names.

### Hint scripts (PLAY files)

The hint scripts in the PLAY files test many story flags to choose the hint. A few flags are used only there: 0x0128 is set by the hint itself (shown once), and 0x01A2, 0x0347, 0x048C and 0x04CB are toggled every time a hint is shown, to alternate between two hints. Others (for example 0x058A-0x058E in the Longmen Grottoes) are only tested; where they are set was not found.

### Other places that hold flags

- Door condition sets (EV header +06) and MAP exits (MAP header +8) use condition words: 0x2000 + flag = flag must be set, 0x6000 + flag = flag must be clear (Door_CheckCondition, RAM 0x25204).
- Spawn records (EV header +0E), see above.
- Item records (+0x12): the flag set when the item is obtained.

### Arrival scenes

When you arrive at Yougekisha (MAP05) or Changsha (MAP0E) from the world map, the program (RAM 0x15C9C) checks pairs of flags. If the first is set and the second is clear, you start at spawn 0, where the story scene is.

| Map | Start flag | End flag |
|---|---|---|
| MAP05 | 0x0002 | 0x0181 |
| MAP05 | 0x0007 | 0x02C0 |
| MAP05 | 0x0006 | 0x028D |
| MAP05 | 0x028A | 0x028B |
| MAP05 | 0x0010 | 0x0500 |
| MAP0E | 0x0012 | 0x0594 |

### Tokyo forced script

When 0x10C0 is clear, the program (RAM 0x24FF8) starts actor script 0x27 on the party leader in these cases: 0x184 set and 0x189 clear; 0x195 set and 0x19A clear; 0x19F set and 0x1A1 clear; or 0x188 clear.

## All flags

Files are EV files with the maps that load them in brackets, or MAP files (map scripts). "spawn" = used in a spawn condition. The example is the dialogue shown where the flag is set.


### 0x0000-0x00FF: chapter markers and misc

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0001 | Story: Hong Kong opening done (story table: advances the EV index to 1 at Yougekisha; set location not found) |  |  | PRG story table |  |
| 0x0002 | Story: Huang Mansion chapter done - next arrival at Yougekisha starts the report scene (until 0x181); story table: advances the EV index to 2 | EV00027 (06) |  | PRG story table | 黄： よかった。 何か金銭的に困ったことがあったら 私のところへ来てね。 場合によりけりだけど 援助してあげる。 |
| 0x0003 | Tokyo: express letter from Ling Ling (clue to the human statue); story table: advances the EV index to 3 | EV0011A (53), EV0011B (unused) |  | PRG story table | ママ： 速達が来てたぞ。香港からだ。 八雲： 鈴鈴さんから？なに¨¨？えっ？ パイっ、鈴鈴さんが『人間の像』の 手がかり… |
| 0x0004 | Story: Huang Mansion stage 3 over - Pai gone, Aberdeen exploded (set with 1D9-1DC); story table: advances the EV index to 4 | EV00029 (06) |  | PRG story table | ヤクモ¨¨¨¨¨¨。 |
| 0x0006 | Story: chapter done (set on the China world map) - arrival at Yougekisha starts the report scene (until 0x28D); story table: advances the EV index to 6 | EV00000 (00/5F/60/61/62/63) |  | PRG story table | 三只眼： 醜い妖魔に生まれながら、人間として 生きたおぬしの心、わしは忘れん。 元気でな¨¨¨化蛇。 八雲： 綾小路¨¨… |
| 0x0007 | Nanning: traveller's letter read - arrival at Yougekisha starts the report scene (until 0x2C0); story table: advances the EV index to 5 | EV00045 (0C), EV00046 (0C) |  | PRG story table | 宿屋： 旅人からの手紙¨¨？ おお、確かに預かってるぞ。 ほれ、これじゃ。 読んでみなされ。 鈴鈴： ありがとう。 じゃ… |
| 0x0009 | Story: set at Hong Kong stage 6 and at the Ryo Seisen (呂醒仙人) hermitage; story table: advances the EV index to 7 | EV0000C (03), EV000B5 (2E/75) |  | PRG story table | ほら、ほら 究極の薬が完成したわよ！ ウソ。 あげましょうか？ ウソ。 はぁーい、あげた。 あっ¨¨¨見えないわよねぇ。… |
| 0x000C | Kunming: got リンドへの鍵 (Key to Lind, 0x0063) from the pessimist old man ("the world is heading for ruin"); story table: advances the EV index to 10 | EV0008D (1F) |  | PRG story table | 世界は破滅に向かっているのじゃ。 闇の王だかなんだか知らんが¨¨¨ ムダじゃよ、ムダ。人間は確実に、 自分で自分の首をし… |
| 0x000E | Hyouma palace: Pai woke up; story table: advances the EV index to 11 | EV00081 (1C) |  | PRG story table | パイ： あ¨¨れ¨¨？ ヤクモ¨¨？ 八雲： パイ‼目がさめたのか！ 大丈夫か？ パイ： うん‼もう全然！それよりヤクモ… |
| 0x000F | Danupaa: got ダヌパァの鍵 (Danupa's Key, 0x0047) from the elder; Saaji gone; story table: advances the EV index to 12 | EV0008A (1E) |  | PRG story table | そうですか、もうしわけない ¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨ ¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨ ワシのような老い… |
| 0x0010 | Ningbo: got 破邪鬼の双刀 (Twin Swords of the Evil-Breaking Demon, 0x10A9) for 七翔の首飾り (0x10B6); with 0x500 clear, arrival at Yougekisha starts the report scene; story table: advances the EV index to 9 | EV00059 (11), EV000BB (30/77) |  | PRG 0x15CE8, PRG story table | おお、それだ！ありがとう！ お礼にこの 『破邪鬼の双刀』をあげよう。 |
| 0x0012 | Old man's village: done - arrival at Changsha starts the scene (until 0x594); story table: advances the EV index to 8 | EV00051 (0F) |  | PRG 0x15D08, PRG story table, EV0004D (0E) spawn, EV0004E (0E) spawn | 遠いところをよく来なさった。 ちょっと長いが わしの話を聞いてくれるか？ |
| 0x0014 | Shunki (迅鬼) boss map event done; story table: advances the EV index to 13 | EV000CC (37) |  | PRG story table | 隠し扉を見つけた！ |
| 0x0015 | Kunlun path event done; story table: advances the EV index to 14 | EV000D4 (3A/79/7A), EV000D5 (unused) |  | EV0009F (25) door cond, PRG story table | アジャラーン改： ひさしぶりだな¨¨。 俺様のことをおぼえているか？ |
| 0x0018 | Item 聖魔の杖 (Staff of the Holy Demon / Staff of Seima, 0x10AB) received (set by the PRG with 0x65B); story table: advances the EV index to 15 | PRG 0x12CC2 |  | EV00001 (04) door cond, EV00012 (04) door cond, EV00013 (04) door cond, EV00014 (04) door cond, EV00015 (04) door cond, EV00016 (04) door cond, EV00128 (5C) door cond +3 more |  |
| 0x0019 | Job 1: (tested only) |  |  | EV00031 (83) |  |
| 0x0099 | Job 1: done | EV00031 (83) |  |  |  |

### 0x0100-0x017F: Hong Kong, Kowloon, Huang mansion

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0100 | Unused map 48: event done | EV000FD (48) |  |  | 八雲： パイっ‼ |
| 0x0101 | Hong Kong: talked to the old man once ("you came to talk to me, kind boy") | EV00006 (03) |  | EV00006 (03) | おお、 わざわざ話しかけに来てくれたか。 やさしい子じゃの¨¨。 |
| 0x0102 | Yougekisha: talked to Ling Ling once (first meeting, "I'm Li Ling Ling, the cashier") | EV00017 (05) |  | EV00017 (05), PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, PLAY01C hint | かうああうう鈴鈴： 始めまして。 あたしが妖撃社の金庫番、李鈴鈴よ。あなた、 あの藤井教授の息子さんですって？ ふーん、… |
| 0x0103 | Yougekisha: told off by Ling Ling ("heh, she got mad") | EV00017 (05) |  | EV00017 (05) | へへっ。 怒られちまったな。 |
| 0x0104 | Yougekisha: talked to Ling Ling twice ("busy, later!") | EV00017 (05) |  | EV00017 (05) | 鈴鈴： いそがしいから後々っ‼ |
| 0x0105 | Yougekisha: talked to Ling Ling three times (Aguri is out loafing) | EV00017 (05) |  | EV00017 (05) | 鈴鈴： あー、もう嫌んなっちゃう‼ 亜栗の奴、このいそがしいのに どこで油売ってるのかしらっ‼ |
| 0x0106 | Yougekisha: talked to Ling Ling four times (Aguri not back; you may sleep in the nap room) | EV00017 (05) |  | PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, EV00017 (05) door cond, EV00018 (05) door cond, EV00019 (05) door cond +12 more | 鈴鈴： なんか亜栗、帰ってこないみたいね。 また明日来てくれるかしら？ あ、そうそう。 カンヅメ作業用に仮眠室があるから… |
| 0x0107 | Yougekisha: talked about the nap room on the third floor (went to bed) | EV00017 (05) |  | EV00017 (05), PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint | 今日はもう寝るっ‼ |
| 0x0108 | Ling Ling has joined the party | EV00017 (05) |  | EV00006 (03), EV00017 (05), EV00018 (05), EV00019 (05), EV0001A (05), EV0001B (05), EV0001C (05) +15 more | 鈴鈴： ありがとう。 じゃ、行くわよ。 鈴鈴が仲間に加わった‼ |
| 0x0109 | Ling Ling has joined (main flag, tested in most Hong Kong dialogue) | EV00017 (05) |  | EV00017 (05), EV00018 (05), EV00019 (05), EV0001A (05), EV0001B (05), EV0001C (05), EV0001D (05) +8 more | 鈴鈴： ありがとう。 じゃ、行くわよ。 鈴鈴が仲間に加わった‼ |
| 0x010A | Hong Kong: talked to the girl in the red dress (Aguri went to Kowloon) | EV00006 (03) |  | EV00006 (03), PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, PLAY01C hint | 亜栗さんなら 九龍城の方へ行きましたよ。 |
| 0x010B | Hong Kong: the guard on the road to Kowloon has moved (Aguri passed yesterday) | EV00006 (03) |  | EV00006 (03), MAP03, PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint | げ、李鈴鈴‼九龍に行くのか？ 陳亜栗も昨日、ここを通っていったぞ。 |
| 0x010C | Kowloon: Dr. Zhang's "altar detector" event in progress | EV00012 (04) | EV00012 (04) | EV00012 (04) | わしゃ発明家の張博士じゃ。 また新しい発明をしたぞい。 祭壇に行くと勝手に作動し そこをどういう人間が使ってるかが わか… |
| 0x010D | Kowloon: got 祭壇探知機 (Altar Detector, 0x002B) from Dr. Zhang | EV00012 (04) |  | EV00012 (04) | よし、持って行け。 『祭壇探知機』を手にいれた‼ |
| 0x010E | Kowloon: heard about people gathering at the harbour warehouse (cult) | EV00012 (04) |  | PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, EV00001 (04) spawn, EV00002 (01/64/65/66/67/68) spawn, EV00006 (03) spawn +206 more | 最近、港にある倉庫に 人が集まってるって話聞いた？ 私、新しいディスコでも出来るんじゃ ないかとワクワクしてたのに、 な… |
| 0x010F | Kowloon: boy asks to come along to the fight (Meimei/cult scene) | EV00012 (04) | EV00012 (04) | EV00012 (04) spawn | 戦いに行くなら 僕も連れて行ってよ‼ |
| 0x0110 | Kowloon: cult scene variant ("forget what I just said") |  | EV00012 (04) |  |  |
| 0x0112 | Kowloon: cult scene, follow-up | EV00012 (04) |  | EV00012 (04), PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, EV00001 (04) door cond, EV00012 (04) door cond +217 more | 今言ったことは忘れてください‼ |
| 0x0113 | Kowloon: Raiden says wait in the back room to meet the cult leader | EV00012 (04) |  | EV00012 (04), PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, EV00001 (04) door cond, EV00012 (04) door cond +9 more | 雷電： 教祖様と話したい？ 誰が見たって今は無理だろう？ 奥の間で待っててくれ。 この正面の右側の扉の奥だ。 |
| 0x0114 | Kowloon: Meimei told you Aguri heard about the sacrifice ritual in the Kowloon building | EV00012 (04) |  | EV00001 (04) spawn, EV00002 (01/64/65/66/67/68) spawn, EV00006 (03) spawn, EV00007 (03) spawn, EV00008 (03) spawn, EV00009 (03) spawn, EV0000A (03) spawn +201 more | 明明： 実は昨日、九龍ビルで 妖魔達がいけにえの儀式をしてるらしい、 という話を亜栗さんとしたんですよ。 |
| 0x0115 | Kowloon: Raiden took a girl into the Kowloon building - party sets off after them | EV00012 (04) |  | EV00012 (04), MAP04, MAP5C, PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint +209 more | 鈴鈴： 一緒に行こう、 っていうヒマもないわね。 本当に 彼らにしても、亜栗にしても せっかちなんだから¨¨。 しかたが… |
| 0x0116 | Kowloon: remembered the building has a back door | EV00012 (04) |  | PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, PLAY01C hint, EV00001 (04) door cond, EV00012 (04) door cond +9 more | そういえばこのビルには裏口が あるんだったよな¨¨。 |
| 0x0117 | Kowloon: Raiden still inside the Kowloon building |  |  | EV00012 (04), MAP2C, MAP7F, PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint |  |
| 0x0118 | Hong Kong: talked to the boy (new RPG) | EV00006 (03) |  | EV00006 (03), PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint | 僕、ちょうど今 新しいロープレ始めたところなんだ。 オープニングのアニメ、 すごかったな¨¨。 |
| 0x0119 | Hong Kong: talked to the bookshop owner (Aguri is often in the building next to Yougekisha) | EV00006 (03) |  | EV00006 (03), PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint | 季刊『妖撃』を買いたいじゃと？ おまえも物好きだな¨¨。 何？編集長の亜栗を探しとるのか？ 亜栗はよく妖撃社の隣のビルを… |
| 0x011A | Hong Kong: confronted Aguri |  |  | MAP03, PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint, EV00006 (03) door cond, EV00007 (03) door cond +9 more |  |
| 0x011B | Kowloon: heard the harbour warehouse is always locked | EV00012 (04) |  | EV00012 (04) spawn | その倉庫って いつもカギかかってるのよ。 なんか不気味よね。 |
| 0x011E | Kowloon hint: Ling Ling is interested in the Kowloon cult's mass (PLAY01C; set location not found) |  |  | PLAY01C hint |  |
| 0x0128 | Hint shown once: Pai wants to take Shusa meat home (set and tested by the hint scripts PLAY000/001/00D/011) | PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint |  | PLAY000 hint, PLAY001 hint, PLAY00D hint, PLAY011 hint |  |
| 0x0129 | Kowloon: talked to the old man who "split into four personalities" | EV00012 (04), EV00013 (04) |  | EV00012 (04), EV00013 (04) | こわくなんかないぞぅ。 こわくなんかないぞぅ。 こわくなんか¨¨。 と言いつつ、気が付いたら精神分裂して 四重人格になっ… |
| 0x012F | Have 人間の像 (Human Statue, 0x002F) - set by the engine when obtained |  |  |  |  |
| 0x013B | Kowloon: party sets off after Raiden (Ling Ling: "no time to go together") | EV00012 (04) |  | EV00012 (04) spawn | 鈴鈴： 一緒に行こう、 っていうヒマもないわね。 本当に 彼らにしても、亜栗にしても せっかちなんだから¨¨。 しかたが… |
| 0x0140 | Yougekisha: talked to the blue-suit woman or the bald man (restaurant next to the Huang mansion) | EV00018 (05) |  | EV00013 (04), EV00016 (04), EV00018 (05), EV00043 (88) | 黄邸ねぇ¨¨。 おとなりにある「うまい飯屋」には よく行ってたんだけど¨¨。 |
| 0x0141 | Yougekisha: talked to one of the basement men (lifelike statues at the Huang mansion) | EV00018 (05) |  | EV00018 (05) | なんでも黄邸に 運び込まれた石像ってのは 今にも動きだしそうなくらい 良くできてるものばかりだそうだ。 |
| 0x0142 | Yougekisha: talked to all of 140/141/14B/14C - got Aguri's message: investigate Mr Huang | EV00018 (05) |  | EV00007 (03), EV00013 (04), EV00016 (04), EV00018 (05), EV00043 (88), MAP04, MAP5C +1 more | あ、鈴鈴さん。 出かけてる間に亜栗さんから 電話がありましたよ。 「香港島に住んでいる大金持ちの 黄氏について調べて欲し… |
| 0x0143 | Kowloon: talked to the Huang mansion guards (need an introduction letter) | EV00013 (04), EV00016 (04), EV00043 (88) |  | EV00013 (04), EV00016 (04), EV00043 (88), PLAY002 hint | なんだ、おまえ達？ この黄邸に入れるのは 黄氏の知人友人か そのうちの誰かから 紹介状をもらった人間だけだ。 |
| 0x0144 | Kowloon: have うまいラーメン (Tasty Ramen, 0x002D) and 紹介状 (Letter of Introduction, 0x002C) | EV00013 (04), EV00016 (04), EV00043 (88) |  | EV00013 (04), EV00016 (04), EV00043 (88), PLAY002 hint | おっといけねぇ¨あそこんちは 紹介状がないと入れねぇんだったな。 いま書くから待ってろよ。 ¨¨¨¨¨¨¨¨¨¨¨¨¨¨… |
| 0x0145 | Kowloon: guard took 紹介状 (Letter of Introduction, 0x002C); Huang mansion open | EV00013 (04), EV00016 (04), EV00043 (88) |  | EV00007 (03), EV00013 (04), EV00016 (04), EV00043 (88), MAP04, MAP5C, PLAY002 hint | お‼紹介状。 何々？ うまい飯屋の出前を持ってきたのか。 よし通れ。 |
| 0x0146 | Huang Mansion: delivered うまいラーメン (Tasty Ramen, 0x002D) | EV00027 (06) |  | EV00013 (04), EV00027 (06) | おお、出前を持ってきてくれたか。 ご苦労、ご苦労。 大変おいしいという話だから 一度食べてみたかったんだ。 |
| 0x0147 | Huang Mansion: asked about entering the "sealed room" (開かずの部屋) | EV00027 (06) |  | EV00027 (06), PLAY002 hint | 「開かずの部屋」に入りたいだ？ じょ、冗談じゃないっ‼ それにあの部屋の鍵は 雷電さんが執事だった頃に 処分したハズじゃ… |
| 0x0148 | Huang Mansion: heard the sealed-room key is gone but a マスターキー (Master Key, 0x002E) exists | EV00027 (06) |  | EV00027 (06), PLAY002 hint | 「開かずの部屋」の鍵？ そんなもんは とっくに処分されちまったよ。 だがマスターキーなら 「開かずの部屋」はもちろん、 … |
| 0x0149 | Huang Mansion: マスターキー (Master Key, 0x002E) lost; butler Zhou (周) had it | EV00027 (06) |  | EV00027 (06), PLAY002 hint | マスターキー持ってたろ？ それをちょっと借りれば¨¨、 何？なくしたって!? 勘弁してくれよ¨¨。 ¨そういえば執事の周… |
| 0x014A | Have マスターキー (Master Key, 0x002E) - set by the engine when obtained (Huang mansion) |  |  | EV00027 (06), EV00028 (06), EV00029 (06), EV0002A (06), EV0002B (06), EV0002C (06), EV0002D (06) +24 more |  |
| 0x014B | Yougekisha: talked to the white-shirt man or the "Rambo" man (Huang has private guards) | EV00018 (05) |  | EV00018 (05) | 黄邸には 私設のガードマンみたいな奴らが いるそうだ。 ま、俺らには縁のないところだな¨¨。 |
| 0x014C | Yougekisha: talked to the blue-suit woman or the receptionist | EV00018 (05) |  | EV00018 (05) | あ、鈴鈴さん。 出かけてる間に亜栗さんから 電話がありましたよ。 「香港島に住んでいる大金持ちの 黄氏について調べて欲し… |
| 0x014D | Kowloon: got うまいラーメン (Tasty Ramen, 0x002D), not yet 紹介状 (Letter of Introduction, 0x002C) | EV00013 (04) |  | EV00013 (04), PLAY002 hint | 黄氏は大のお得意様だ。 今日だって出前を頼まれてるが 持ってくヒマなんざありゃしねぇ。 何？持って行ってくれる？ そいつ… |
| 0x014E | Huang Mansion: Mrs Huang has come back (waits in the back room) | EV000AF (2C/7F) |  | EV00027 (06), MAP06, MAP2C, MAP7F, PLAY002 hint |  |
| 0x014F | Huang Mansion: offered Mrs Huang to deal with Zhou | EV00027 (06) |  | EV00027 (06), PLAY002 hint, EV000BE (31) spawn | 鈴鈴： あの¨¨。 黄： はい？ 鈴鈴： もしよろしければ 私達でその周を退治しましょうか？ 実は私達¨¨。 黄： 妖撃… |
| 0x0150 | Huang Mansion: welcomed into the mansion | EV00027 (06) |  | EV00027 (06), PLAY002 hint | ようこそ黄邸へ。 |
| 0x0151 | Huang Mansion: Mrs Huang thanks you and offers money help | EV00027 (06) |  | EV00007 (03), EV00013 (04), EV00027 (06), PLAY002 hint | 黄： よかった。 何か金銭的に困ったことがあったら 私のところへ来てね。 場合によりけりだけど 援助してあげる。 |
| 0x0152 | Huang Mansion: hint "use Examine a lot in Zhou's room" | EV00027 (06) |  | EV00027 (06), EV00028 (06), EV00029 (06), EV0002A (06), EV0002B (06), EV0002C (06), EV0002D (06) +4 more | ここだけの話だけど、 周の部屋では「調べる」を 多用するといいわよ。 特にタンスやベッドが あやしいんじゃないかな¨¨。… |
| 0x0153 | Huang Mansion: gatekeeper explained the layout (house, warehouse, tower, sealed room) | EV00016 (04), EV00027 (06), EV00043 (88) |  | EV00016 (04), EV00027 (06), EV00043 (88), PLAY002 hint | 黄氏はお得意様だ。 今日だって出前を頼まれてるが 持ってくヒマなんざありゃしねぇ。 何？持って行ってくれる？ そいつぁ、… |
| 0x0154 | Story: the sealed room in the Huang mansion has been opened (Pai's third eye opens) | EV000BE (31) |  | EV00027 (06), MAP2C, MAP31, MAP7F, EV000BE (31), PLAY002 hint, EV000BE (31) door cond +3 more | 鈴鈴： パイちゃん、あなた¨¨。 パイ： はにゃ？ 鈴鈴： 今、おでこで目が開かなかった¨¨？ まさか三只眼吽迦羅!? … |
| 0x0155 | Huang Mansion: maid saw Zhou talking with Mrs Huang |  |  | EV00027 (06) |  |
| 0x0156 | Huang Mansion: Zhou defeated - Mrs Huang avenged her husband | EV00027 (06) |  | EV00027 (06) | 黄： あなた方のおかげで 主人のかたきを取ることができました。 ありがとうございました。 私は先に屋敷に戻ってます。 |
| 0x0157 | Kowloon: shopkeeper "customers will come" (tested only) |  |  | EV00016 (04), EV00043 (88) |  |
| 0x0160 | Huang Mansion: gave マスターキー (Master Key, 0x002E) to the tower guard; he tells where Zhou buried something | EV00027 (06), EV00028 (06) |  | EV00027 (06), EV00028 (06), EV00029 (06), EV0002A (06), EV0002B (06), EV0002C (06), EV0002D (06) +4 more | ありがとう‼ これで塔の見張りから解放される。 ¨お礼にいいことを教えよう。 周が何か大事なものを 埋めたらしい場所を知… |
| 0x017B | Underground passage: found the hidden door | EV000BE (31) |  | EV000BE (31) spawn | 隠し扉を見つけた！ |
| 0x017C | Map 48 (unused): "okama" greets you | EV000FD (48) |  | EV000FD (48) | かがうがオカマ： いらっしゃぁぁい。 |

### 0x0180-0x01BF: Tokyo

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0180 | Yougekisha: Ling Ling arranges the plane ticket (tested only) |  |  | EV00019 (05), PLAY003 hint, PLAY004 hint |  |
| 0x0181 | Yougekisha: Ling Ling went back to the editorial office first (ends the report-scene arrival of 0x0002) | EV00019 (05) |  | EV00008 (03), EV00019 (05), MAP05, PRG 0x15CA8, PLAY003 hint, PLAY004 hint | 鈴鈴： じゃ、あたしは 先に編集部に戻ってるわよ。 |
| 0x0182 | Yougekisha: told about Mr Sun in the basement (customs trick) | EV00019 (05) |  | EV00019 (05), PLAY003 hint, PLAY004 hint | 鈴鈴： チケットは空港カウンターで 受け取れるように手配しておくから。 あ、それから、地下室にいる ミスター孫に、武器を… |
| 0x0183 | Yougekisha: Mr Sun taught the trick to pass customs | EV00019 (05) |  | EV00008 (03), EV00019 (05), EV000E2 (41), MAP03, PRG story table | 八雲： ミスター孫ですか？ おう！俺が孫だが？ 八雲： 税関をすり抜ける方法を 教えてほしいんですけど¨¨。 へっ？ちっ… |
| 0x0184 | Hong Kong airport: departed for Tokyo (Tokyo forced-script check, with 0x189) | MAP41 |  | EV0011A (53), EV0011B (unused), MAP41, PRG 0x2500A, PLAY003 hint, PLAY004 hint, EV0011A (53) spawn +1 more |  |
| 0x0185 | Tokyo: Pai "I have Yakumo" scene seen | EV0011A (53), EV0011B (unused) |  | PLAY003 hint, PLAY004 hint | パイ： ウン。そーだよね。ダイジョウブダネ。 パイには八雲がいるもんっ！ |
| 0x0186 | Tokyo: Pai "I have Yakumo" scene seen (2) | EV0011A (53), EV0011B (unused) |  |  | パイ： ウン。そーだよね。ダイジョウブダネ。 パイには八雲がいるもんっ！ |
| 0x0187 | Tokyo: Pai "I have Yakumo" scene seen (3) | EV00062 (13), EV0011A (53), EV0011B (unused) |  | MAP53, PLAY003 hint, PLAY004 hint | 八雲： ちょっといないうちにこんなに手紙が¨ ゲッ！ヤッベー！ ツーリングの約束してたんだ。 |
| 0x0188 | Tokyo: arrived at Mama's bar (until set, the Tokyo forced-script check runs) | EV00062 (13), EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused), MAP53, PRG 0x25052, EV0011A (53) spawn, EV0011B (unused) spawn | パイ： ウン。そーだよね。ダイジョウブダネ。 パイには八雲がいるもんっ！ |
| 0x0189 | Tokyo: phone call from Hide-san (ends the 0x184 forced-script check) | EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused), PRG 0x25016, PLAY003 hint, PLAY004 hint | 八雲： もしもし、藤井ですが¨¨。 ヒデさん： あっ八雲か？よかった。 やっぱり帰ってきてたのか。 八雲： ヒデさん？ … |
| 0x018A | Tokyo hint: "why are there monsters here?" (PLAY003/004; set location not found) |  |  | PLAY003 hint, PLAY004 hint |  |
| 0x018B | Tokyo: Saru says a strange man burst into the school looking for Yakumo | EV00060 (unused), EV0011A (53), EV0011B (unused) |  | EV0011E (55), EV0011F (unused), PLAY003 hint, PLAY004 hint, EV0011A (53) spawn, EV0011B (unused) spawn | 八雲： みんなは？いったいどうしたんだよ？ サル： いきなり変な男が藤井八雲を出せって 殴り込んできたんだよ！ ヒデさん… |
| 0x018C | School: Hide-san tells about the monstrous man | EV0011E (55), EV0011F (unused) |  | EV0011E (55), EV0011F (unused), MAP55, PLAY003 hint, PLAY004 hint | ヒデさん： 八雲¨¨。あいつ¨¨なんなんだよ。 ちょっとさわられただけで 何人もふっ飛んだ¨¨。 あの怪力は人間じゃない… |
| 0x018D | School: Tacchan says the man is on the roof with Natsuko | EV0011E (55), EV0011F (unused) |  | EV0011E (55), EV0011F (unused), MAP55, PLAY003 hint, PLAY004 hint | タッちゃん： くっ、ちきしょう¨¨ヤツは屋上だ。 八雲： 夏子は？ タッちゃん： 夏子も一緒だよ¨¨おまえヤツと どうい… |
| 0x018E | School: result store (temporary) | EV0011E (55), EV0011F (unused) |  | EV0011E (55) door cond, EV0011F (unused) door cond, EV0011E (55) spawn, EV0011F (unused) spawn | ヒデさん： 八雲¨¨。あいつ¨¨なんなんだよ。 ちょっとさわられただけで 何人もふっ飛んだ¨¨。 あの怪力は人間じゃない… |
| 0x018F | School: Tacchan "hope you become human soon" | EV0011E (55), EV0011F (unused) |  | EV0011E (55), EV0011F (unused), MAP55, PLAY003 hint, PLAY004 hint, EV0011E (55) spawn, EV0011F (unused) spawn | タッちゃん： 早く、人間になれるといいな¨¨。 |
| 0x0190 | School: Pai sleeping ("can't eat any more") | EV0011E (55), EV0011F (unused) |  | EV0011E (55), EV0011F (unused), MAP55, PLAY003 hint, PLAY004 hint | サル： ばっ、化け物だぁぁぁぁぁ～！ |
| 0x0191 | School: Pai sleep talk seen | EV0011E (55), EV0011F (unused) |  | EV0011E (55), EV0011F (unused) | パイ： う～ん、もう食べられないアルよ。 |
| 0x0192 | School: Pai woke up and joined | EV0011E (55), EV0011F (unused) |  | EV0011E (55), EV0011F (unused), MAP55, PLAY003 hint, PLAY004 hint | パイ： ふぁ¨¨ん？あっ、おあよう、八雲。 パイが仲間に加わった。 |
| 0x0193 | School: Yakumo shouts "Pai!" | EV0011E (55), EV0011F (unused) |  | MAP55, PLAY003 hint, PLAY004 hint, EV0011E (55) spawn, EV0011F (unused) spawn | 八雲 パイィィィィィィィィィ！ |
| 0x0194 | School: heard someone was left behind on the 3rd floor (unused PRG redirect: school -> MAP53 spawn 6 until 0x195) | EV0011E (55), EV0011F (unused) |  | MAP55, PRG 0x7F1A, PLAY003 hint, PLAY004 hint, EV0011E (55) door cond, EV0011F (unused) door cond, MAP55 exit W1 cond +2 more | え？夏子？その娘、何組の人？ 確か、３階に逃げ遅れた人がいるって さっき誰かがいってたけど¨¨。 警察にまかせたほうがい… |
| 0x0195 | Tokyo: Pai "going out again already?" (Tokyo forced-script check, with 0x19A) | EV0011A (53), EV0011B (unused), EV0011E (55), EV0011F (unused), PRG 0x7F3E |  | EV0011A (53), EV0011B (unused), PRG 0x7F24, PRG 0x25022, MAP53 exit W0 cond, MAP53 exit W1 cond, MAP53 exit W3 cond +3 more | パイ： せっかく帰ってきたのに、もう 出かけるアルか？ パイは休みたいアル¨¨¨。 |
| 0x0196 | Tokyo: found father's diary (Sealing sword) | EV00062 (13), EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused), PLAY003 hint, PLAY004 hint | ママ： いま組の若い奴に情報を集めさせてる。 すぐ何か連絡があんだろ。 |
| 0x0197 | Tokyo: searched the desk once | EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused), PLAY003 hint, PLAY004 hint | 八雲： これは¨親父の日記か¨ ん？封魔の刀を手に入れたって？ ¨親父も妖魔と戦ってたのか¨？？？ 日付は¨ちょうど日本… |
| 0x0198 | Tokyo: searched the desk twice | EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused) | 八雲： うーん¨机の中には無いようだなぁ。 大事な物はいつも、ここなのに。 |
| 0x0199 | Tokyo: searched under the bed | EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused) | 八雲： ベッドの下は¨¨¨無い、か¨¨。 まっオレじゃないんだから当然か¨。 |
| 0x019A | Tokyo: found 封魔の刀 (Demon-Sealing Sword, 0x10A1) behind the bookshelf (ends the 0x195 forced-script check) | EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused), PRG 0x2502E | 八雲： 本の間には無しと¨¨¨¨¨¨¨¨ん？ なんでこの本だなだけ、ちょっと前に でっぱってるんだ？ あっ‼‼‼‼ 刀だ… |
| 0x019B | Tokyo: Mama calls Yakumo (MS building monster) | EV00062 (13), EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused), EV0011C (54), EV0011D (unused), MAP53, PLAY003 hint, PLAY004 hint +1 more | サル： や、八雲ぉ、な、なんとかしてくれよ。 八雲： サル！ サル： 夏子がＭＳビルにいるんだ。学校から 追っかけたんだ… |
| 0x019C | East Shinjuku: Hide-san joins (staff entrance of the building) | EV0011C (54), EV0011D (unused) |  | MAP54, PLAY003 hint, PLAY004 hint, EV00065 (14) door cond, EV00066 (unused) door cond, EV0011C (54) door cond, EV0011D (unused) door cond | 八雲： ヒデさん！ ヒデさん： 八雲！こっちだ！ ビルの脇に業務員用の通用口がある。 タッちゃんが中に入った！ ヒデさん… |
| 0x019D | East Shinjuku: Tacchan met (Natsuko in the hall ahead) | EV000C4 (33), EV000C5 (unused) |  | MAP33, MAP55, PLAY003 hint, PLAY004 hint, EV000C4 (33) spawn, EV000C5 (unused) spawn, EV0011E (55) spawn +1 more | タッちゃん： 八雲、サル、ヒデさん！ ヒデさん： 夏子は？ タッちゃん： あの変な男と一緒に、この先の広間 にいる。八雲… |
| 0x019E | School: Saru "you're leaving school?" | EV00067 (unused), EV0011E (55), EV0011F (unused) |  | EV00067 (unused), PLAY003 hint, PLAY004 hint, EV000C4 (33) spawn, EV000C5 (unused) spawn, EV0011E (55) spawn, EV0011F (unused) spawn | ヒデさん： ご、ごめんな。なんていうかさ、 ビビッちまって¨¨。 八雲： もういいって。しょうがねえよな。 オレだってき… |
| 0x019F | School: friends said goodbye (no random encounters on MAP53-55 from now; forced-script check with 0x1A1) | EV00067 (unused), EV0011E (55), EV0011F (unused) |  | EV0011A (53), EV0011B (unused), PRG 0x2503A, PRG 0x26A52 | 三只眼： おろか者！こんなヤツも倒せんでは ワシの奴隸はつとまらんぞ。 八雲： 三只眼！ 三只眼： ¨¨こんどだけじゃか… |
| 0x01A0 | School: Pai "your friends are nice" | EV00067 (unused), EV0011E (55), EV0011F (unused) |  |  | パイ： 八雲のトモダチ、いい人たちだね。 パイ、大好きだよ！ |
| 0x01A1 | Tokyo: express letter from Hong Kong received (ends the 0x19F forced-script check) | EV0011A (53), EV0011B (unused) |  | EV000E2 (41), EV0011A (53), EV0011B (unused), MAP05, PRG 0x25046, PLAY003 hint, PLAY004 hint +1 more | ママ： 速達が来てたぞ。香港からだ。 八雲： 鈴鈴さんから？なに¨¨？えっ？ パイっ、鈴鈴さんが『人間の像』の 手がかり… |
| 0x01A2 | Hint alternator for the Tokyo hints (toggled every time a hint is shown, PLAY003/004) |  |  | PLAY003 hint, PLAY004 hint |  |
| 0x01A3 | East Shinjuku: Tacchan says Natsuko is in the hall ahead with the man | EV000C4 (33), EV000C5 (unused) |  | EV0011E (55), EV0011F (unused), EV000C4 (33) spawn, EV000C5 (unused) spawn | タッちゃん： 八雲、サル、ヒデさん！ ヒデさん： 夏子は？ タッちゃん： あの変な男と一緒に、この先の広間 にいる。八雲… |
| 0x01A8 | Have 土爪の卵 (Earth-Claw Egg, 0x0018) - set by the engine when obtained (found in the Huang mansion) | EV00027 (06), EV00028 (06), EV00029 (06), EV0002A (06), EV0002B (06), EV0002C (06), EV0002D (06) +3 more |  | EV00027 (06), EV00028 (06), EV00029 (06), EV0002A (06), EV0002B (06), EV0002C (06), EV0002D (06) +3 more | 『土爪の卵』がある。 |
| 0x01B6 | Tokyo: Pai "leaving for Hong Kong without greeting Mama?" | EV0011A (53), EV0011B (unused) |  | EV0011A (53) spawn, EV0011B (unused) spawn | パイ： 八雲～、ママさんにあいさつしないで 香港行くアルか？まったく最近の 若者は礼儀をしらないアルよ。 |
| 0x01BF | Tokyo: found 封魔の刀 (Demon-Sealing Sword, 0x10A1) (2) | EV0011A (53), EV0011B (unused) |  | EV0011A (53), EV0011B (unused) | 八雲： 本の間には無しと¨¨¨¨¨¨¨¨ん？ なんでこの本だなだけ、ちょっと前に でっぱってるんだ？ あっ‼‼‼‼ 刀だ… |

### 0x01C0-0x01FF: Macau, Royal Soarer

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x01C0 | Yougekisha: heard Ling Ling met the psychic Steve Long about the human statue | EV0001A (05) |  | EV0001A (05), PLAY005 hint, EV0011A (53) door cond, EV0011B (unused) door cond, EV0011E (55) door cond, EV0011F (unused) door cond | 鈴鈴さんは 『人間の像』を見つけたとかで スティーブ龍とかいう霊能者と よく会ってたらしいよ。 |
| 0x01C1 | Yougekisha: heard Steve Long's office is in Macau | EV0001A (05) |  | EV00009 (03), EV0001A (05), EV00029 (06), EV00033 (07), EV000E3 (41), PLAY005 hint | え、スティーブ龍の家？ 事務所ならマカオにあるって話だよ。 |
| 0x01C2 | Macau: heard Steve Long was attacked and has disappeared | EV00033 (07) |  | MAP07, PLAY005 hint, EV00033 (07) spawn | スティーブ龍を探しているって？ この前、誰かに襲われたらしい。 それっきり見当たらんのだよ。 部屋もめちゃくちゃでさ、 … |
| 0x01C3 | Macau/Huang Mansion: Ling Ling missing period (tested only) |  |  | EV00009 (03), EV00015 (04), EV0001A (05), EV00029 (06), EV00033 (07), EV000E3 (41), MAP06 +3 more |  |
| 0x01C4 | Story: wounded man said "Hotel... Royal Soarer" (Ling Ling found later) | EV00029 (06) |  | EV00009 (03), EV00015 (04), EV0001A (05), EV00029 (06), EV00033 (07), EV000E3 (41), PLAY005 hint +12 more | ホ、ホテル¨¨。 ロ¨イヤル¨¨ソアラ¨¨。 |
| 0x01C5 | Royal Soarer: heard of a skilled locksmith in Macau | EV0003F (0A/72/73) |  | EV00033 (07), EV0003F (0A/72/73), PLAY005 hint | マカオに腕利きの鍵師がいるという。 どんな扉も開けられるという ふれこみだそうだが、本当だろうか？ |
| 0x01C6 | Royal Soarer: drunk's story of the monster on floor 17 (tested only) |  |  | EV00033 (07), MAP0A, MAP72, MAP73, PLAY005 hint, EV0003F (0A/72/73) door cond, EV00040 (0A/72/73) door cond |  |
| 0x01C7 | Macau: got 鍵束 (Key Ring, 0x0030) from the locksmith | EV00033 (07) |  | EV00033 (07), EV0003C (09), EV0003F (0A/72/73), PLAY005 hint | 『鍵束』を入手した‼ |
| 0x01C8 | Royal Soarer: got 小部屋の鍵 (Small-Room Key, 0x0031) | EV00042 (0B) |  | EV0001A (05), EV00033 (07), EV00042 (0B), PLAY005 hint | 『小部屋の鍵』を入手した‼ |
| 0x01C9 | Royal Soarer: girl says a man is held on the floor below (Long found later) | EV00042 (0B) |  | EV0001A (05), EV00029 (06), EV00033 (07), MAP0B, PLAY005 hint, EV00042 (0B) spawn | うい「け龍： ありがとう、助かったよ。 おまけに妹まで助けてくれて¨¨ あらためて自己紹介しよう。 私はスティーブ龍。 … |
| 0x01CA | Royal Soarer: captured-man event, follow-up | EV00042 (0B) |  | MAP0B, PLAY005 hint, EV00042 (0B) spawn | 男の人がこの下の階に捕まっているの。 化物にめちゃくちゃにされて もう死んでるかも¨¨。 |
| 0x01CB | Royal Soarer: Ryouko scene ("escape by helicopter from the roof") / returned safely | EV00042 (0B) |  | EV00029 (06), EV00042 (0B), MAP06, PLAY005 hint | 八雲： リョウコ、上にいく抜け道はないか？ 屋上でみんなが待ってるんだ。 そこからヘリで脱出したい。 リョウコ： くっ、… |
| 0x01CC | Royal Soarer: Ryouko scene, part 2 | EV00042 (0B) |  | PLAY005 hint | 八雲： リョウコ、上にいく抜け道はないか？ 屋上でみんなが待ってるんだ。 そこからヘリで脱出したい。 リョウコ： くっ、… |
| 0x01CD | Royal Soarer: found the hidden door (floor 17+) | EV00042 (0B) |  | EV00015 (04), EV00029 (06), EV0003C (09), MAP04, MAP06, MAP09, MAP0A +7 more | 隠し扉を見つけた！ |
| 0x01CE | Huang Mansion: heard the captive girls of the Royal Soarer were rescued | EV00029 (06) |  | EV00029 (06), PLAY005 hint | ロイヤルソアラにとらわれていた 女の子達も無事救出されたそうよ。 何人かの子はすでに龍蠱の犠牲になって 助からなかったそ… |
| 0x01CF | Huang Mansion: Long thanks Yakumo ("a real Sanjiyan Unkara") | EV00029 (06) |  | EV00029 (06), PLAY005 hint | 八雲君、助けてくれてありがとう、 感謝するよ。 しかし、幻の民、 三只眼吽迦羅が本当にいたなんて¨¨。 |
| 0x01D0 | Huang Mansion: Meixing thanks Yakumo for saving her brother | EV00029 (06) |  | EV00029 (06), PLAY005 hint | 八雲、いろいろありがとう。 あたしだけじゃなくて、 アニキまで助けてもらって¨¨。 |
| 0x01D1 | Huang Mansion: Mrs Huang offers beds and a party | EV00029 (06) |  | EV00029 (06), PLAY005 hint | 黄夫人： 八雲くん、パイちゃん、 つかれたでしょう。 ベッドを用意したから 今日は休んだら？ 近いうちにみんなの無事を祝… |
| 0x01D2 | Huang Mansion: Takuhi missing ("Yakumo...") | EV00029 (06) |  | EV00029 (06), EV00033 (07), MAP0A, MAP72, MAP73, PLAY005 hint | ヤクモ¨¨¨¨¨¨。 |
| 0x01D3 | Huang Mansion: Mrs Huang told about Shinsendou (深仙洞) island shrine | EV00029 (06) |  | EV00000 (00/5F/60/61/62/63), EV00015 (04), EV0001A (05), EV00029 (06), EV0003C (09), MAP04, MAP06 +2 more | 黄夫人： 深仙洞？香港の南に浮かぶ 小島にあるほこらのこと？ でも、そんなところに行って 何をしようっていうの？ たしか… |
| 0x01D4 | Huang Mansion: party night (guard must stay outside) (tested only) |  |  | EV00029 (06), MAP06, MAP2D, PLAY005 hint |  |
| 0x01D5 | Huang Mansion: Mrs Huang warns you are targeted (secret of the human statue) | EV00029 (06) |  | EV00015 (04), EV00029 (06), MAP04, MAP06, MAP5C | 八雲くん、こんな時になんだけど 間違いなくあんた達、狙われてるわよ。 人間の像に秘められた謎って パイちゃんとあなたに … |
| 0x01D6 | Huang Mansion: Pai went to the balcony with the photo | EV00029 (06) |  | EV00029 (06), MAP06, PLAY005 hint | 八雲： パイィッ！ |
| 0x01D7 | Huang Mansion: balcony scene with Pai | EV00029 (06) |  | EV00029 (06), PLAY005 hint | ヤクモ¨¨¨¨¨¨。 |
| 0x01D8 | Huang Mansion: got パイの写真 (Photo of Pai, 0x0042) ("thank me with prints") | EV00029 (06) |  | EV00029 (06) | 八雲、親切なこの私に感謝しろよ。 あ、お礼は焼き増しした写真で 構わないから¨¨。 |
| 0x01D9 | Story: Pai has disappeared, Aberdeen exploded (Kowloon becomes MAP5C) | EV00029 (06) |  | EV00029 (06), MAP04, MAP05, MAP06, MAP31, MAP5C, PRG 0x7D90 +1 more | ヤクモ¨¨¨¨¨¨。 |
| 0x01DA | Story: Pai has disappeared (Kowloon variant) | EV00029 (06), MAP5C |  | MAP06, PLAY005 hint | 八雲： パイィッ！ |
| 0x01DB | Story: Pai has disappeared (NPC variant) | EV00029 (06) |  | EV00009 (03), EV00015 (04) | 八雲： パイィッ！ |
| 0x01DC | Story: Pai has disappeared (4) | EV00029 (06) |  | PLAY005 hint | ヤクモ¨¨¨¨¨¨。 |
| 0x01DD | Have the second 人間の像 (Human Statue, 0x0050) - set by the engine when obtained (Royal Soarer chest); spawn condition in EV00042 |  |  | EV00042 (0B) spawn |  |
| 0x01F9 | Royal Soarer: Rinki dance scene (tested only) |  |  | EV0003C (09) |  |

### 0x0200-0x027F: Nanning

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0200 | Yougekisha: Ling Ling finished counting, leaving for Nanning | EV0001B (05) |  | EV0000A (03), EV0001B (05), EV00045 (0C), EV00046 (0C), MAP05, MAP0C, PLAY006 hint | 鈴鈴： え、もう呼んできたの？ 早いわよ¨¨。 ちょっと待って、すぐ終わるから¨¨。 ¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨… |
| 0x0201 | Yougekisha: Ling Ling "Pai has been found! Call Long" | EV0001B (05) |  | EV0001B (05) | 鈴鈴： 八雲くん、遅いじゃない‼ パイちゃんが見つかったらしいのに‼ すぐに出発するから龍を呼んできて‼ |
| 0x0202 | Yougekisha: Long called, party leaves for Nanning | EV0001B (05) |  | EV0001B (05), MAP05 | 龍： え？もう行くのか？ 鈴鈴って今、 ソアラ関係の収支を数えてるんだろ？ もう終わったのかな¨¨。 ま、いいや。行こう… |
| 0x0203 | Nanning: met Pai, who has lost her memory | EV00045 (0C), EV00046 (0C) |  | EV0000A (03), EV0001B (05), EV00045 (0C), EV00046 (0C), MAP0C, PLAY006 hint | 八雲： パイっっ‼ パイ： ？？？？？ どなたでしょう？ 八雲： がーん。 パイ： ？？？？？ 鈴鈴： ¨¨¨¨¨。 本… |
| 0x0204 | Nanning: heard Kui's village is poor (Kui went for the north shrine's treasure) | EV00045 (0C), EV00046 (0C) |  | EV00045 (0C), EV00046 (0C) | なんでもクイの故郷の村は たいへん貧乏な村で、 食料も満足に手に入らんらしい。 で、クイは北のほこらの 金銀財宝を手に入… |
| 0x0205 | Nanning: "very well" (Kui doesn't ask why) | EV00045 (0C), EV00046 (0C) |  | EV00045 (0C), EV00046 (0C), PLAY006 hint | ならばよい。 |
| 0x0206 | Nanning: Kui has joined the party | EV00045 (0C), EV00046 (0C) |  | EV00045 (0C), EV00046 (0C), EV00106 (4B), MAP0C, PLAY006 hint | そうか、 わけは聞かぬのか。 ありがとう。 クイが仲間に加わった |
| 0x0207 | Master Gen: asked for the shrine key | EV00106 (4B) |  | EV00106 (4B), PLAY006 hint | 元老師： おお、ひさびさに術を マスターできそうな若者が来たの。 龍： ちがうんです。 実は鍵をもらいに来たんですよ。 … |
| 0x020E | Master Gen: Ling Ling learned the Whirlwind Kick (旋風脚); got ほこらの鍵 (Shrine Key, 0x0033) for うんちゃら (0x0032) | EV00106 (4B) |  | EV00045 (0C), EV00046 (0C), EV00106 (4B), PLAY006 hint | 元老師： よし‼では授けよう‼ これが奥義『旋風脚』じゃ‼ 鈴鈴は『旋風脚』を覚えた‼ |
| 0x020F | Master Gen: chose to go to the shrine first, got ほこらの鍵 (Shrine Key, 0x0033) (cleared when the kick is learned) | EV00106 (4B) | EV00106 (4B) | EV00106 (4B) | 元老師： そうか、まずはほこらへ急ぐか。 それもよいじゃろう¨¨。 が、覚えたくなったらいつでも来いよ‼ |
| 0x0213 | Shrine: the three strangers scene ("what were those three?") | EV0004A (0D), EV0004B (0D) |  | EV0000A (03), EV0001B (05), EV00045 (0C), EV00046 (0C), MAP0C, MAP0D, EV0004B (0D) +1 more | 龍： 結局、何だったんだ？ 今の３人は¨？ |
| 0x0214 | Nanning: heard the innkeeper keeps a letter from a traveller | EV00045 (0C), EV00046 (0C) |  | EV00045 (0C), EV00046 (0C) | 宿屋の主人が 「旅人から手紙を預かっている。」 と言っていたぞ。 |
| 0x0215 | Nanning: read the traveller's letter | EV00045 (0C), EV00046 (0C) |  | EV00045 (0C), EV00046 (0C), MAP05, PLAY006 hint | 宿屋： 旅人からの手紙¨¨？ おお、確かに預かってるぞ。 ほれ、これじゃ。 読んでみなされ。 鈴鈴： ありがとう。 じゃ… |
| 0x0216 | Master Gen: postponed learning the technique; got ほこらの鍵 (Shrine Key, 0x0033) | EV00106 (4B) |  |  | 元老師： そうか、まずはほこらへ急ぐか。 それもよいじゃろう¨¨。 が、覚えたくなったらいつでも来いよ‼ |

### 0x0280-0x02BF: Ryo Seisen job

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0280 | Yougekisha: Ling Ling has a new job via an acquaintance (go to Nanning) | EV0001D (05) |  | EV0001D (05), MAP0C, PLAY00B hint, PLAY00C hint, PRG story table | 鈴鈴： んっふっふっふ¨¨ 八雲： な、なんですか？ その気味の悪い笑いは¨¨。 あ、もしかして¨¨¨¨。 鈴鈴： そう… |
| 0x0281 | Nanning: met Haan (Ling Ling's acquaintance) | EV00047 (0C) |  | EV00047 (0C), MAP0C, PLAY00B hint, PLAY00C hint | ハーン： ん？ おまえが妖撃社のハンターか？ 无？？？？ 八雲： ああ¨¨そうだけど、 鈴鈴さんの知り合いって¨¨ かき… |
| 0x0282 | Nanning: Mr Wang (王大人) asks for help (southwest of Macau) | EV00047 (0C) |  | EV0001D (05), EV00035 (07), EV00047 (0C), PLAY00B hint, PLAY00C hint | 王大人： いやぁ¨¨あなたが妖撃社の 藤井さんですか¨¨ お若すぎる¨¨。いや¨¨ そんなことは関係なかったな。 実は¨… |
| 0x0283 | Have 表裏の鍵 (Front-and-Back Key, 0x0039) - set by the engine when obtained (Wang: "anything else? go home") |  |  | EV00035 (07), PLAY00B hint, PLAY00C hint, EV000B5 (2E/75) door cond, EV000B6 (2E/75) door cond |  |
| 0x0284 | Ryo Seisen job hint: "how is the demon outbreak related to the tower?" (PLAY00B/00C; set location not found) |  |  | PLAY00B hint, PLAY00C hint |  |
| 0x0285 | Ryo Seisen hermitage: woke the sealed demon | EV000B5 (2E/75) |  | MAP2E, MAP75, PLAY00B hint, PLAY00C hint | 誰だ¨¨我眠りを妨げるのは¨¨ 知らぬぞ¨¨¨¨その力は四百里を 殴打し、地にふし、界を崩さん¨¨ 怒天罠賢、貴隸！ 後… |
| 0x0286 | Ryo Seisen hermitage: beat the guardian Touhu (東斧) | EV000B5 (2E/75) |  | MAP2E, MAP75, PLAY00B hint, PLAY00C hint | 我こそは下西天呂醒候が四天王の１人 地音速、東斧！ 命によりここから先通す事あいならん どうしても通りたくば、 我を倒し… |
| 0x0287 | Ryo Seisen hermitage: beat the guardian Nanhu (南斧) | EV000B5 (2E/75) |  | MAP2E, MAP75, PLAY00B hint, PLAY00C hint | 我こそは下西天呂醒候が四天王の１人 空音速、南斧！ 命によりここから先通す事あいならん どうしても通りたくば、 我を倒し… |
| 0x0288 | Ryo Seisen hermitage: beat the guardian Seihu (西斧) | EV000B5 (2E/75) |  | MAP2E, MAP75, PLAY00B hint, PLAY00C hint | 我こそは下西天呂醒候が四天王の１人 気音速、西斧！ 命によりここから先通す事あいならん どうしても通りたくば、 我を倒し… |
| 0x0289 | Ryo Seisen hermitage: beat the guardian Hokuhu (北斧) | EV000B5 (2E/75) |  | EV000B5 (2E/75), PLAY00B hint, PLAY00C hint | 我こそは下西天呂醒候が四天王の１人 水音速、北斧！ 命によりここから先通す事あいならん どうしても通りたくば、 我を倒し… |
| 0x028A | Ryo Seisen hermitage: job done (with 0x28B clear, arrival at Yougekisha starts the report scene) | EV000B5 (2E/75) |  | EV00047 (0C), EV0001E (05), PRG 0x15CD6, PLAY00B hint, PLAY00C hint | ハーン： うそだろ、獣魔が独りでに生まれてくる なんて¨¨親父も言ってなかった¨¨！ |
| 0x028B | Story: "ultimate medicine" scene (ends the 0x28A report-scene arrival) | EV0000C (03), EV0001E (05) |  | MAP2E, MAP75, EV0001E (05), PRG 0x15CE0, PLAY00B hint, PLAY00C hint | ほら、ほら 究極の薬が完成したわよ！ ウソ。 あげましょうか？ ウソ。 はぁーい、あげた。 あっ¨¨¨見えないわよねぇ。… |
| 0x028D | Yougekisha: Meixing told about the new job (ends the 0x0006 report-scene arrival) | EV0001D (05) |  | EV0001D (05), PRG 0x15CCC | 美星： えっ？もう仕事だってぇ？ 鈴鈴さんも人使い荒いよなぁ。 |
| 0x028F | Nanning: Haan doubts Yakumo's skill | EV00047 (0C) |  | EV00047 (0C) | ハーン： ん？おまえが妖撃社の ハンターか？う～ん¨¨ 弱そうだな¨¨¨腕は大丈夫なのか？ 特殊術くらい何か使えるんだろ… |

### 0x02C0-0x033F: Shiva's Claw, Japan, Fuzhou, Jusendou

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x02C0 | Yougekisha stage 5: talked to the receptionist (ends the 0x0007 report-scene arrival) | EV0001C (05) |  | EV0000B (03), EV0001C (05), EV0002B (06), EV00129 (5C), EV0012C (5C), MAP05, MAP49 +5 more | 美星： 南寧でパイちゃんのニセモノに だまされたんだって？ 今度は、パイちゃん探すの、 私も手伝うからさ。 本物のパイち… |
| 0x02C1 | Yougekisha: Meixing caught for editorial work (special issue) | EV0001C (05) |  | EV0001C (05), MAP05 | あいかわらず、みんな元気で うらやましいぜ。 |
| 0x02C2 | Yougekisha: heard Meixing on Nanning (tested only) |  |  | EV0001C (05) |  |
| 0x02C3 | Photo of Pai shown (tested only) |  |  | EV00001 (04), EV0000B (03) |  |
| 0x02C4 | Huang Mansion: Mrs Huang heard of the fake Pai; find the Shiva's Claw | EV0002B (06) |  | EV0001C (05), EV0002B (06), EV00129 (5C), EV0012C (5C), PLAY007 hint, PLAY008 hint, PLAY009 hint +1 more | 黄夫人： パイちゃんのにせ者が現れたこと、 鈴鈴から電話で聞いたわ。 今後も現れるかもしれないこと考えると 頭が痛いわね… |
| 0x02C5 | Kowloon: shopkeeper recognises the girl in the photo (Japanese tourist had one) | EV00001 (04), EV00129 (5C), EV0012C (5C) |  | EV00001 (04), EV0001C (05), EV00129 (5C), EV0012C (5C), PLAY007 hint, PLAY008 hint, PLAY009 hint +1 more | おやっこの写真の娘、どこかで¨¨。 そうだ、こないだうちに寄った 日本人の客が持ってた写真の娘さんに そっくりだよ、こり… |
| 0x02C6 | Kowloon: Fuzhou merchant tells of a girl with amnesia washed ashore | EV00001 (04), EV0012C (5C) |  | EV00129 (5C), EV0012C (5C) | こないだうちの町福州に 記憶喪失の少女が流れついたよ。 ケガもひどくて、薬も沢山使ったんた。 それで香港に仕入れに来たん… |
| 0x02C7 | Kowloon: old couple's granddaughter looks like Pai | EV00001 (04), EV00129 (5C), EV0012C (5C) |  | EV00001 (04), EV00129 (5C), EV0012C (5C) | おや？こりゃ驚いた。 あんたの写真、あの老夫婦がわしに 見せた孫娘の写真とうり二つだよ。 何でも死んだと思ってた孫娘が … |
| 0x02C8 | Kowloon: heard the Japanese couple asked about the girl | EV00001 (04), EV00129 (5C), EV0012C (5C) |  | EV00001 (04), EV00129 (5C), EV0012C (5C), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 日本人老夫婦の出す写真見て驚いたよ。 彼らの孫だっていうのが 俺が昔この辺で見た娘にそっくりでな。 その話をしたら彼らは… |
| 0x02C9 | Story: the girl in Fuzhou is the old couple's granddaughter | EV00001 (04), EV00129 (5C), EV0012C (5C) |  | EV00055 (10), EV00129 (5C), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | え？日本人の老夫婦？ ああ、俺をたずねて来たよ。 記憶喪失の少女の話をしたら この娘かって、俺に写真を見せたんだ。 それ… |
| 0x02CA | Fuzhou: the girl went home to Japan with the Ayanokouji family | EV00055 (10) |  | EV0001C (05), EV00055 (10), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 何じゃ、あんたもあの少女と知合いか？ しかし、入れ違いで残念だのう。 あの子は家族と一緒に日本へ帰ったよ。 アヤノコウジ… |
| 0x02CB | Fuzhou: heard of Pot Grandpa (つぼじいさん) in the east of town | EV00055 (10) |  | EV000FA (47), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 町の東には変わり者のじいさんが 一人で住んでるよ。 家の中が、つぼでいっぱいだから 『つぼじいさん』と呼ばれている。 |
| 0x02CC | Pot Grandpa (つぼじいさん): has the Shiva's Claw | EV000FA (47) |  | EV000F9 (47), EV000FA (47), EV000FB (47), EV000FC (unused), PLAY007 hint, PLAY008 hint, PLAY009 hint +1 more | 三只眼を見分ける『シヴァの爪』を 探しておるとな？ 『シヴァの爪』ならここにあるが¨¨。 この道具にまつわる伝説によると… |
| 0x02CD | Have シヴァの爪 (Shiva's Claw, 0x003D) - set by the engine when obtained |  |  | EV0001C (05), EV0002B (06), EV00062 (13), EV000F9 (47), EV000FA (47), EV000FB (47), EV000FC (unused) +4 more |  |
| 0x02CE | Yougekisha: Shingyouji in Tokyo phoned - go to Japan now | EV0001C (05) |  | EV0000B (03), EV0001C (05), EV00062 (13), EV000E5 (41), EV0011A (53), EV0011B (unused), PLAY007 hint +4 more | 東京にいる真行寺さんって方から 八雲さんに電話がありましたよ。 「今すぐ日本に来い。詳しいことは 東京で。」と言ってまし… |
| 0x02CF | Tokyo: Mama gave 学生パイの写真 (Photo of Pai as a Student, 0x003B) (girl in Harajuku) | EV00062 (13), EV0011A (53), EV0011B (unused) |  | EV00062 (13), EV0011A (53), EV0011B (unused), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | ママ： 思ったより早かったな、八雲。 早速だが、これが渡したかったものだ。 この雑誌の、この『街で見かけた素敵な 彼女』… |
| 0x02D0 | Tokyo: heard the photo was taken in Harajuku | EV00062 (13), EV0011A (53), EV0011B (unused) |  | EV00062 (13), EV0006C (16), EV0011A (53), EV0011B (unused), MAP13 | ママ： おう、八雲！ ん？何だ、荷物が一杯じゃないか！ 持ち物減らして、出直しな！ お前に、渡すもんがあんだよ。 |
| 0x02D1 | Harajuku: heard about the doctor and the schoolgirls | EV0006C (16) |  | EV0006C (16), EV00072 (18), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 先生ったら、病人が女子高生だと すぐ喜んじゃって 女の子たちが困ってるのよね。 |
| 0x02D2 | Harajuku: Don-chan "glad Pa-bou is back" | EV0006C (16) |  | EV0006C (16), MAP16, PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | ドンちゃん： パー坊が戻って、本当によかった！ もう、何も言うことはないわ！ でも、強いてあげるとすれば¨¨ あとは、素… |
| 0x02D3 | Harajuku: doctor talk (2) | EV0006C (16) |  | EV0006C (16), MAP16 | 先生ったら、病人が女子高生だと すぐ喜んじゃって 女の子たちが困ってるのよね。 |
| 0x02D4 | Kouka school: Pai went home (directions to her house) | EV00072 (18) |  | EV00062 (13), EV0006F (17), EV0011A (53), EV0011B (unused), PLAY007 hint, PLAY008 hint, PLAY009 hint +1 more | ぱいちゃんだったら、もう帰ったわよ。 お家の方をたずねてみたら？ お家は公園より少し北西の、 玄関のドアの両側の外灯が目… |
| 0x02D5 | Harajuku: Tsukumo in Setagaya hasn't called (tested only) |  |  | EV0006C (16), EV0006F (17), EV00072 (18), MAP16, PLAY007 hint, PLAY008 hint, PLAY009 hint +1 more |  |
| 0x02D7 | Harajuku: got ディスコの鍵 (Disco Key, 0x003E) - disco "closed today", friend trapped inside (unused PRG redirect: Harajuku -> MAP56 until 0x2D9) | EV0006C (16) |  | EV0006C (16), PRG 0x7E4E | おう！ ディスコに来る気になったかい？ そんじゃあ、割引券を¨¨¨¨ ¨¨¨え？ ディスコが『本日貸切り』になってて 友… |
| 0x02D9 | Story: Harajuku, Kodama attacks Ayanokouji Pai | EV00120 (56), EV00121 (unused) |  | EV0006C (16), EV0006F (17), MAP17, MAP56, PRG 0x7E58, PRG 0x7F4E, PLAY007 hint +9 more |  |
| 0x02DA | Story: Kodama defeated at the Ayanokouji house | EV000C6 (34), EV000C7 (unused) |  | EV0001C (05), EV0002B (06), EV00055 (10), EV00062 (13), EV0006C (16), EV0006F (17), EV00072 (18) +15 more | 木霊： さあ、三只眼さま！ お父様に不死の術を授けて下さいまし。 綾小路ぱい： 何度言えば分かってくれるの‼ 私はフツー… |
| 0x02DB | Story: Ayanokouji couple know nothing of the seal (Japan part done) | EV0006F (17) |  | EV00001 (04), EV0000B (03), EV0001C (05), EV0002B (06), EV00062 (13), EV0006C (16), EV0006F (17) +11 more | 鈴鈴： どうやら綾小路夫妻も、パイちゃんの 封印については何も知らないようね。 龍： ここにいても何もわかりそうにないな… |
| 0x02DC | Yougekisha: "Pai, you're safe!" | EV0001C (05) |  | EV0006F (17), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | パイちゃん、無事だったのか‼ 俺たちも、パイちゃんのこと 心配してたんだぜ‼ |
| 0x02DD | Yougekisha: heard the Fuzhou snake legend (Kada / 化蛇) | EV0001C (05) |  | PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 化蛇？『化蛇』という名前は 知りませんけど、俺が生まれた福州では 蛇にまつわる伝説がありましたよ。 小さいころ悪いことを… |
| 0x02DE | Yougekisha: Mrs Huang asked about Pai on the phone | EV0001C (05) |  | EV0002B (06), EV00129 (5C), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 黄さんもパイさんのこと とても心配して 僕も電話で色々聞かれましたよ。 「三只眼は無事か」とか 「過去や術の使い方まで忘… |
| 0x02DF | Huang Mansion: Mrs Huang tells about the Senreiryou (穿霊菱) | EV0002B (06) |  | EV00001 (04), EV0000B (03), EV0001C (05), EV00055 (10), EV00062 (13), EV0006C (16), EV0006F (17) +7 more | 黄夫人： お帰りなさい、話は鈴鈴から聞いたわ。 大変なことになったわね。 さっそくだけど穿霊菱については 私も少しだけ聞… |
| 0x02E2 | Pot Grandpa: angry that you took the Shiva's Claw | EV000FA (47) |  | PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | お前は、あの時の‼ よくも長年隠していた『シヴァの爪』を 持ってってくれたな‼ お前らに話すことは、もうない‼ さあ、と… |
| 0x02E3 | Fuzhou: no ships leave this town | EV00055 (10) |  | EV00055 (10) | うちのカミさん、きびしいからさぁ、 時々、遠くへ行きたくなるんだけど でもこの町から、船、出ないんだよな。 近くの島へ行… |
| 0x02E4 | Fuzhou: grandfather's story of the snake demon's land | EV00055 (10) |  | EV00055 (10) | 私のおじいさんが言ってたよ。 若い頃、島の奥地に迷いこんで 大きな蛇の住む秘境へ入ったって。 何でも蛇の妖怪が住んでいる… |
| 0x02E5 | Fuzhou: old man tells of the hermit asking about Jusendou (呪泉洞) | EV00055 (10) |  | EV00055 (10) | わしが小さいころ やはり、あんたたちのように 呪泉洞のことを聞きに来た者がおった。 仙人のような不思議なじいさんで 「蛇… |
| 0x02E6 | Fuzhou: heard Pot Grandpa owns a boat | EV00055 (10) |  | EV00055 (10), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 『つぼじいさん』を知ってる？ 『つぼじいさん』って、つぼばかり 集めてるように見えるけど お船も持ってるんだって！ 前に… |
| 0x02E7 | Fuzhou: Pot Grandpa has more pots (2) | EV00055 (10) |  | EV00055 (10) | この前『つぼじいさん』の家を訪ねたら 以前よりいっそう、つぼが増えてて 実は中身より、つぼの方が好きなんじゃ ないかって… |
| 0x02E8 | Fuzhou: Pot Grandpa has even more pots | EV00055 (10) |  | EV00055 (10), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | この前『つぼじいさん』の家を訪ねたら 以前よりいっそう、つぼが増えてて 実は中身より、つぼの方が好きなんじゃ ないかって… |
| 0x02E9 | Fuzhou: Mr Ao (青大人) gives 金ピカの壺 (Gleaming Gold Pot, 0x003C) to help Mrs Huang | EV00055 (10) |  | EV00055 (10), EV000FA (47), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint | 青大人： おお、これはこれは、黄夫人‼ 香港ではいつもお世話になっとります。 黄夫人： こんにちは、青大人。 実は今日は… |
| 0x02EA | Pot Grandpa: gave him 金ピカの壺 (Gleaming Gold Pot, 0x003C) - learned where the boat is | EV000FA (47) |  | EV00055 (10), EV000FA (47), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint, EV00000 (00/5F/60/61/62/63) spawn | おおっこれは見事なつぼじゃ‼ よろしい、昔のことは水に流して 教えてやろう。 海沿いの山に昔、旅人が置いてあった 船があ… |
| 0x02EB | Snake island village: elder welcomes you, gives 飞腭の封印呪符 (Feike's Sealing Talisman, 0x0040) | EV000F6 (46) |  | EV000F6 (46), EV000F9 (47), EV000FA (47), EV000FB (47), EV000FC (unused) | おお、このような奥地に人がくるとは‼ この島には、空飛ぶ妖怪が出るとか 化蛇が出るとかで、恐れられとるのに！ しかし見た… |
| 0x02EC | Jusendou: sealed chest with something alive inside | EV000C1 (32/74) |  | EV000F6 (46), MAP32, MAP74, EV000C1 (32/74), PLAY007 hint, PLAY008 hint, PLAY009 hint +1 more | 宝箱の中から生き物の気配がするが 封印がかかっていて、開かない。 |
| 0x02ED | Jusendou: Jusen master on the lady's demonic aura | EV000C1 (32/74) |  | EV000C1 (32/74), PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint, EV000C1 (32/74) spawn | 呪泉導師： あの夫人の妖気も、普通ではないのう。 やっかいなことに、ならねばよいが。 |
| 0x02EE | Jusendou: event done | EV000C1 (32/74) |  | EV0002B (06), EV00055 (10), EV00129 (5C), MAP32, MAP74, PLAY007 hint, PLAY008 hint +3 more | 呪泉導師： あの夫人の妖気も、普通ではないのう。 やっかいなことに、ならねばよいが。 |
| 0x02EF | Jusendou: Kadas, spirit of the Kada (化蛇), gives 化蛇の涙 (Tear of the Serpent Spirit, 0x003F) | EV000C1 (32/74) |  | EV000C1 (32/74), MAP32, MAP74, PLAY007 hint, PLAY008 hint, PLAY009 hint, PLAY00A hint +2 more | 化蛇の霊カダス： 我らが宝珠を奪おうとするのは 誰だ¨¨？ むっその額のアザ¨¨‼ するとおぬしは、我らが仲間化蛇‼ し… |
| 0x02F0 | Story: Kada (化蛇) farewell - Pai's Jusendou part done (world map) | EV00000 (00/5F/60/61/62/63) |  | EV00001 (04), EV0000B (03), EV0001C (05), EV0002B (06), EV00055 (10), EV00062 (13), EV0006C (16) +24 more | 三只眼： 醜い妖魔に生まれながら、人間として 生きたおぬしの心、わしは忘れん。 元気でな¨¨¨化蛇。 八雲： 綾小路¨¨… |
| 0x02F3 | Engine: map-entry auto-walk in progress (PRG sets it on entry, clears it when the walk ends) | PRG 0xC54E | PRG 0xC702 | MAP00, MAP5F, MAP60, MAP61, MAP62, MAP63, EV00000 (00/5F/60/61/62/63) spawn |  |
| 0x02F4 | Story: Ayanokouji house event done | EV000C6 (34), EV000C7 (unused) |  | PRG 0x7F58 |  |
| 0x02F5 | Harajuku: Kodama scene ("the Sanjiyan is mine") - cleared |  | EV00120 (56), EV00121 (unused) | MAP16 exit W2 cond |  |
| 0x02F6 | Ayanokouji house: Kodama scene in progress (Kowloon stays MAP04 while set) | EV000C6 (34), EV000C7 (unused) | EV000C6 (34), EV000C7 (unused) | PRG 0x7D86 | 木霊： さあ、三只眼さま！ お父様に不死の術を授けて下さいまし。 綾小路ぱい： 何度言えば分かってくれるの‼ 私はフツー… |
| 0x02F9 | Kowloon: scared old man scene ("not scared...") | EV00001 (04) |  | EV00001 (04) | こわくなんかないぞぅ。 こわくなんかないぞぅ。 こわくなんかっ‼ それではみなさんご一緒に¨。 こわくなんかないぞぅ¨。… |
| 0x033C | Story: Pai given her Ayanokouji form and memories (Jusendou) | EV000C1 (32/74) | EV00000 (00/5F/60/61/62/63) | MAP00, MAP5F, MAP60, MAP61, MAP62, MAP63 | 三只眼： お前に、綾小路家の娘として新たな姿と 記憶を授けよう。 これからは、綾小路ぱいとして 暮らすがよい。 ける |

### 0x0340-0x03FF: Changsha, Kunlun entrance

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0340 | Changsha hint: Pai is hungry (PLAY00E; set location not found) |  |  | PLAY00E hint |  |
| 0x0341 | Yougekisha: Ling Ling decides to go to Changsha | EV0001E (05) |  | EV0000D (03), EV0001E (05), EV0005C (12), EV0005D (12), EV0012A (5C), EV0012B (5C), MAP05 +1 more | 鈴鈴： ＯＫ、ＯＫっ！そうと決まれば さっそく長沙へ向かうわよ。 龍もひまそうにしてたから 一緒に連れて行きましょう！ … |
| 0x0342 | Yougekisha: Long agrees to come to Changsha | EV0001E (05) |  | EV0000D (03), EV0001E (05), EV0005C (12), EV0005D (12), EV000E7 (41), MAP05, MAP12 +1 more | 龍： え、長沙に行くって？ どうせ断わっても 無理やり連れていくんだろ。 しょうがないな、私もついていこう。 やっぱり主… |
| 0x0343 | Changsha: told Mount Tougen (桃源山) is southwest | EV0004D (0E) |  | EV0000D (03), EV0001E (05), EV0005C (12), EV0005D (12), EV000B7 (2F/76), EV000B8 (2F/76), PLAY00E hint | 桃源山はこの町の南西、 山脈の果てにある。 南の山脈ぞいに西に向かえばよかろう。 ひとつ忠告しておくことがある。 この町… |
| 0x0344 | Kunlun entrance: event done | EV000B7 (2F/76), EV000B8 (2F/76) |  | EV0000D (03), EV0004D (0E), EV000B7 (2F/76), EV000B8 (2F/76), EV000D6 (3B/7B), PLAY00E hint, EV000B7 (2F/76) spawn +1 more |  |
| 0x0345 | Kunlun entrance: (tested only) |  |  | MAP2F, MAP76, PLAY00E hint |  |
| 0x0346 | Old man's village: heard the story of the Takuhi birds | EV00051 (0F) |  | EV0004D (0E), EV00051 (0F), EV0005C (12), EV0005D (12), EV000E7 (41), MAP0E, PLAY00E hint +1 more | おお、聞いてくれるか！ 古来この地には人の顔を持ち、 ひとつ足で立つタクヒと呼ばれる鳥が たくさんおったという。 わしは… |
| 0x0347 | Hint alternator for the Changsha hints (PLAY00E) |  |  | PLAY00E hint |  |
| 0x0348 | Old man's village: old man's long story begins | EV00051 (0F) |  | EV00056 (10), MAP10, PLAY00E hint, EV00051 (0F) spawn | 遠いところをよく来なさった。 ちょっと長いが わしの話を聞いてくれるか？ |

### 0x0400-0x047F: Lind (Vienu, Bijaria, Hyouma palace)

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0400 | Vienu: heard no children are born in Lind | EV0007A (1A) |  | EV0007A (1A) | ここリンド共和国じゃ 子供が生まれなくてねぇ¨¨。 このヴィエヌもそうなんだけど リンドのもう一つの町、ビジャリアでは … |
| 0x0401 | Vienu: heard of Garuga, young king of Bijaria | EV0007A (1A) |  | EV0007A (1A) | ガルガって言うのは、リンドの北東の町 ビジャリアを治める若王らしい。 ガルガが、やり手な貿易商のため 町の景気はいいそう… |
| 0x0402 | Vienu: shop celebrating Garuga's and Gupta's visit | EV0007A (1A) |  | EV0007A (1A) | らっしゃい‼ 今日はガルガ様とグプター様が このヴィエヌにいらっしゃった祝いだ‼ ちなみにグプター様というのは ビジャリ… |
| 0x0403 | Vienu: result store (temporary) | EV0007A (1A) |  | EV0007A (1A) | ここリンド共和国じゃ 子供が生まれなくてねぇ¨¨。 このヴィエヌもそうなんだけど リンドのもう一つの町、ビジャリアでは … |
| 0x0404 | Vienu: asked about people trained in the holy land (ask a temple) | EV0007A (1A) |  | EV0007A (1A), MAP1A | 聖なる地で修行した人々ねぇ¨¨。 よくわからんが、修行ってんなら 寺院とかで聞いてみちゃどうだい？ |
| 0x0405 | Vienu: priest remembers trainees of the holy land (go to Bijaria) | EV0007A (1A), EV00125 (59) |  | EV00125 (59) spawn | 聖なる地で修行した人々ですか。 うーん¨¨¨¨¨¨¨¨¨¨¨¨¨¨。 ¨¨¨¨¨¨¨¨¨¨そういえば¨¨。 リンドのもう… |
| 0x0406 | Vienu: holy-land trainees scene done | EV00125 (59) |  | EV0007A (1A), EV0007D (1B), EV00125 (59), MAP1A, PLAY013 hint, EV00125 (59) spawn | 聖なる地で修行した人々ですか。 うーん¨¨¨¨¨¨¨¨¨¨¨¨¨¨。 ¨¨¨¨¨¨¨¨¨¨そういえば¨¨。 リンドのもう… |
| 0x0407 | Bijaria: Garuga and Gupta live in the Hyouma palace | EV0007D (1B) |  | EV0007A (1A), EV0007D (1B), PLAY013 hint | ガルガ様とグプター様なら 村のまん中に建つ、憑魔宮とよばれる 大きな王宮に住んでるよ。 でも、警備がきびしくて 約束でも… |
| 0x0408 | Bijaria: rumours about the Hyouma clan | EV0007D (1B) |  | EV0007D (1B) | あの大きな王宮に住む、リンドの王族の 流れをくむ憑魔一族には 昔から不思議なうわさがある。 何でも、妖魔と合体する秘術が… |
| 0x0409 | Bijaria: fewest babies are born in the palace | EV0007D (1B) |  | EV0007D (1B) | この村はヴィエヌよりも、赤ん坊が生ま れないという話になっているようだが、 一番生まれないのは、王一族だよ。 屋敷の中か… |
| 0x040A | Bijaria: Hyouma clan member praying outside | EV0007D (1B) |  | EV0007D (1B) | 本当は、我ら憑魔一族は こうして外に祈りに出ることを ガルガ様に禁じられているのですが¨¨ 昔、聖なる地で修行をしたとま… |
| 0x040B | Bijaria: met Yuma the locksmith ("don't touch the pots") | EV0007D (1B) |  | EV0007D (1B) | 鍵屋のユマ： その辺のつぼにさわるでない‼ わしゃ鍵屋だ。 そこらのつぼには、鍵を造るための 材料が入っとるんじゃ‼ 王… |
| 0x040C | Bijaria: result store (palace entry talk) | EV0007D (1B) |  | EV0007D (1B) | あの大きな王宮に住む、リンドの王族の 流れをくむ憑魔一族には 昔から不思議なうわさがある。 何でも、妖魔と合体する秘術が… |
| 0x040D | Bijaria: asked Yuma about the palace back door key | EV0007D (1B) |  | EV0007D (1B), PLAY013 hint | なんだお前、憑魔宮に入りたいのか？ そんなの無理だ、できっこねぇよ‼ あそこは警備が厳重で 王宮の使用人だった俺ですら … |
| 0x040E | Bijaria: Yuma: hostages in the palace? (back gate key) | EV0007D (1B) |  | EV0007D (1B) | 鍵屋のユマ： 憑魔宮の中に、人質を取られている？ 確かに、憑魔宮外壁の裏口の鍵も わしが造ったものじゃが¨¨。 どんなに… |
| 0x040F | Bijaria: Yuma lost ユマの工具 (Yuma's Tools, 0x0035) | EV0007D (1B) |  | EV0007D (1B) | 鍵屋のユマさんは、最近 鍵造りに愛用していた工具を失くして イライラしてるんで あまり、話しかけない方がいいわ。 |
| 0x0410 | Bijaria: merchant Sapata seen sneaking into Yuma's house | EV0007D (1B) |  | EV0007D (1B) | こないだ、留守中のユマさん家に 商人のサパタさんが コソコソと入って行くのを見たけど¨¨ いったい何だったのかねぇ¨¨。 |
| 0x0411 | Bijaria: result store (Sapata) | EV0007D (1B) |  | EV0007D (1B) | 鍵屋のユマさんは、最近 鍵造りに愛用していた工具を失くして イライラしてるんで あまり、話しかけない方がいいわ。 |
| 0x0412 | Bijaria: Sapata confronted (seen near the old well) | EV0007D (1B) |  | EV0007D (1B), EV0007E (1B), EV0007F (1B), EV00080 (unused) | 何だ、お前は‼ 確かに俺は、鍵屋のユマに仕返しを するため、工具を盗んだ。 アイツの造った、ちゃちな鍵つき財布の せいで… |
| 0x0413 | Have ユマの工具 (Yuma's Tools, 0x0035) - set by the engine when obtained (Bijaria) |  |  | EV0007D (1B), EV0007E (1B), EV0007F (1B), EV00080 (unused) |  |
| 0x0414 | Bijaria: returned ユマの工具 (Yuma's Tools, 0x0035); inventory full, come back later | EV0007D (1B) |  | EV0007D (1B) | ¨¨と思ったが 荷物が一杯のようじゃな。 荷物を減らした後で、また来るがいい。 |
| 0x0415 | Bijaria: got ユマの銅の鍵 (Yuma's Copper Key, 0x0036) | EV0007D (1B) |  | EV0007D (1B), PLAY013 hint | もちろん、内緒にするのじゃぞ‼ 八雲は『ユマの銅の鍵』を手に入れた。 |
| 0x0416 | Hyouma palace: maid says Garuga acts strange | EV00081 (1C) |  |  | あら、あなたガルガ様のお客様？ ¨¨¨ここだけの話、最近のガルガ様は 様子が変じゃございません？ 何を考えているのか、わ… |
| 0x0417 | Hyouma palace: why no children are born (merging ability) | EV00081 (1C) |  |  | 我ら一族に子が生まれず、そればかりか 母子ともども死んでしまうのは、 我ら特有の、合身能力のせいなのです。 しかし、三只… |
| 0x0418 | Hyouma palace: warrior wants the merging rite | EV00081 (1C) |  |  | 戦士として、強くなるために そろそろ俺も憑魔合身の儀式を 受けたいんだが¨¨。 憑魔合身の儀式ができるのは 老王様と若王… |
| 0x0419 | Hyouma palace: friend locked in the dungeon | EV00081 (1C) |  | EV00081 (1C) | 俺の仲間は、ガルガ様に背いて 憑魔宮の地下にあるという地下牢に 閉じ込められてしまった。 助けることはできないまでも、顔… |
| 0x041A | Hyouma palace: Garuga's friend worried | EV00081 (1C) |  | EV00081 (1C) | 俺はグプターと同じくらいに ガルガに信用されるほど、 ヤツとは友人だと思っているが 最近のガルガは、何を考えているのか … |
| 0x041B | Hyouma palace: researcher of immortality | EV00081 (1C) |  |  | 今まで、ガルガ様の命令で 憑魔の能力を使って、不老不死の法を 造り出す研究を重ねてきたが 旅人や若い娘の命を犠牲に、実験… |
| 0x041C | Hyouma palace: Garuga stays in his room | EV00081 (1C) |  |  | ガルガ様は、お部屋にこもりっきりで 出てきそうにないですねぇ¨¨。 誰が呼んでも返事もないし¨¨。 グプター様がいらした… |
| 0x041D | Read the book about Hyouma arts (憑魔術) | EV0003B (85), EV00081 (1C), EV00082 (1C), EV00083 (1C), EV00084 (1C), EV00085 (unused) |  | EV00081 (1C) | 『憑魔術とは、古代インドの秘術で 昆虫や動物など、別の生物の身体を 自分の身体の中に取り込み、 細胞ゆう合を起こすことに… |
| 0x041E | Read the book about the Hyouma bloodline | EV0003B (85), EV00081 (1C), EV00082 (1C), EV00083 (1C), EV00084 (1C), EV00085 (unused) |  | EV00081 (1C) | 『憑魔の血を受け継ぐ者は、 母体の中にいる胎児のうちから 合身能力を身につけている。 よって、にんしん後、放置しておくと… |
| 0x041F | Hyouma palace: result store (Almaric's father) | EV00081 (1C) |  | EV00081 (1C) | アルマリック‼ 聖魔様は、まこと憑魔の救いの神じゃ。 心してお仕えするのだぞ‼ グプター： もとよりそのつもり¨¨言われ… |
| 0x0420 | Hyouma palace: father asks to save Almaric | EV00081 (1C) |  | EV00081 (1C), PLAY013 hint | おお、客人‼ 娘のアルマリックが、反逆罪で 地下牢に入れられたというのです‼ 何でもガルガ様に、たてついたとか¨¨ しか… |
| 0x0421 | Hyouma palace: Gupta is held in the dungeon | EV00081 (1C) |  | EV00081 (1C) | 何っ‼グプターが地下牢に 捕らえられた!? 一体、どういうつもりなんだ、ガルガ‼ あのグプターが、理由もなく ガルガに反… |
| 0x0422 | Got ユマの銀の鍵 (Yuma's Silver Key, 0x0037) | EV00081 (1C) |  | EV0007D (1B), EV00081 (1C), EV00081 (1C) door cond, EV00082 (1C) door cond, EV00083 (1C) door cond, EV00084 (1C) door cond, EV00085 (unused) door cond | 八雲は『ユマの銀の鍵』を手に入れた。 |
| 0x0423 | Hyouma palace: met the old king (hidden stairs behind the Shiva statue) | EV00081 (1C) |  | EV00081 (1C), PLAY013 hint, EV0003B (85) door cond, EV00081 (1C) door cond, EV00082 (1C) door cond, EV00083 (1C) door cond, EV00084 (1C) door cond +1 more | 老王： ここへ入って来られるとは¨¨¨おお、 額のその文字は¨¨そなた、一体!? 八雲： 俺は藤井八雲。ガルガに三只眼の… |
| 0x0424 | Palace prison: event done | EV00086 (1D), EV00087 (1D), EV00088 (unused) |  | EV00086 (1D) spawn, EV00087 (1D) spawn, EV00088 (unused) spawn |  |
| 0x0425 | Palace prison: freed Gupta (Garuga took Pai) | EV00086 (1D), EV00087 (1D), EV00088 (unused) |  | EV0007D (1B), EV00081 (1C), EV00086 (1D), EV00087 (1D), EV00088 (unused), MAP1D, PLAY013 hint | グプター： 礼を言うぞ、不死人のボーヤ。 八雲： グプター‼ パイはどこへ行ったんだ!? グプター： 三只眼の娘は、ガル… |
| 0x0426 | Bijaria: Yuma meets Gupta | EV0007D (1B) |  | EV0007D (1B) | 鍵屋のユマ： む!?お前また来たのか‼しかも、 グプター様まで、どうなさったのです？ グプター： ユマ、今日は頼みがあっ… |
| 0x0427 | Have ユマの金の鍵 (Yuma's Gold Key, 0x0038) - set by the engine when obtained, also by Yuma's text (unused PRG redirect: palace -> MAP5A with 0x429) | EV0007D (1B) | EV00126 (5A) | EV0007D (1B), MAP1C, PRG 0x7EAA, MAP1C exit W4 cond, MAP85 exit W4 cond | 鍵をお渡しいたしましょう。 その代わり、老王様を無事 お守り下さいますよう¨¨グプター様‼ 八雲は『ユマの金の鍵』を 手… |
| 0x0428 | Hyouma palace: Pai "help grandpa" - Garuga took her to the north tower | EV00081 (1C) |  | EV00081 (1C), MAP1C, MAP5A, PLAY013 hint, EV00081 (1C) spawn, EV00126 (5A) spawn | パイ： 八雲ォ¨‼パイは大丈夫だから、 おジィちゃんたちを助けてあげて‼ |
| 0x0429 | Story: Garuga dead (old king grieves) | EV00126 (5A) |  | EV0007D (1B), EV00081 (1C), EV00126 (5A), MAP1C, MAP1D, MAP5A, PRG 0x7EB4 +5 more | 老王： い、いかん¨¨ガルガは、あの魔神像と 合身する気じゃ‼ 聖魔殿の結界はわしが何とかいたそう！ 八雲殿とグプターは… |
| 0x042A | Palace prison: Garuga merges with the demon statue / found hidden door | EV00086 (1D), EV00087 (1D), EV00088 (unused) | EV00086 (1D), EV00087 (1D), EV00088 (unused) | EV0007D (1B), EV00081 (1C), MAP1B, MAP1C, MAP1D, MAP5A, EV00086 (1D) +15 more | 隠し扉を見つけた！ |
| 0x042B | Hyouma palace: Garuga's body vanished | EV00081 (1C) |  | EV00081 (1C) | どういうわけか、ガルガ様の遺体が 地下神殿から消えたらしいんですよ。 いったい、誰が何の目的で 運び出したのでしょう¨¨… |
| 0x042C | Hyouma palace: old king - Pai rests in Gupta's room | EV00081 (1C) |  | EV00081 (1C) | 老王： おお、八雲殿¨¨‼ あれだけの戦いの後です。 聖魔様はお疲れで、グプターの部屋で お休みしてますが¨¨。 我ら憑… |
| 0x042D | Hyouma palace: old king thanks you after the battle | EV00081 (1C) |  | EV00081 (1C), PLAY013 hint | 老王： おお、八雲殿¨¨‼ あれだけの戦いの後です。 聖魔様はお疲れで、グプターの部屋で お休みしてますが¨¨。 我ら憑… |
| 0x042E | Hyouma palace: Pai wakes up | EV00081 (1C) |  | MAP1C, PLAY013 hint | パイ： あ¨¨れ¨¨？ ヤクモ¨¨？ 八雲： パイ‼目がさめたのか！ 大丈夫か？ パイ： うん‼もう全然！それよりヤクモ… |
| 0x0430 | Vienu: holy-land trainee talk variant | EV0007A (1A) | EV00125 (59) | MAP1A exit W7 cond | 聖なる地で修行した人々ねぇ¨¨。 よくわからんが、修行ってんなら 寺院とかで聞いてみちゃどうだい？ |

### 0x0480-0x04BF: Danupaa, Hakumarou

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0480 | Bijaria: heard of the nomad village Danupaa | EV0007E (1B) |  | EV0008A (1E), PLAY014 hint | そう言えば、ここから西に行った所に ダヌパァと呼ばれる遊牧民の村が あります。 そこの長老はたいそうな物知りで 妖魔の伝… |
| 0x0481 | Danupaa: elder on the Sanjiyan and the guardians (守り人) | EV0008A (1E) |  | EV0007E (1B), EV0008A (1E), PLAY014 hint | なに三只眼とな。古の昔、我が部族は 三只眼から力をさずかったという¨¨。 それを我らは守り人と呼んだが¨¨ 部族の人数が… |
| 0x0482 | Danupaa: the forest of Naagpaja moves through the desert | EV0008A (1E) |  | EV0008A (1E), PLAY014 hint | ナーグパジャの森は 砂漠を移動しているのです。 先日、ここから西に現れました¨¨。 この機会をのがしたら、 次に見つかる… |
| 0x0483 | Danupaa: Saaji leaves to avenge his parents | EV0008A (1E) |  | EV0008A (1E), MAP01, MAP1E, MAP5B, MAP64, MAP65, MAP66 +10 more | サージ： 長老に何をいわれたか知らないけど、 俺は行くからね。 せっかく、父さんと母さんのカタキが 目の前にいるっていう… |
| 0x0484 | Hakumarou camp: event done | EV000C8 (35), EV000C9 (unused) |  | EV000C8 (35), EV000C9 (unused), PLAY014 hint, EV000C8 (35) spawn, EV000C9 (unused) spawn |  |
| 0x0485 | Item 魂憧鏡 (Soul-Yearning Mirror, 0x10AA) received (set by the PRG; tested at the Hakumarou camp) | PRG 0x12CA2 |  | EV000C8 (35), EV000C9 (unused), PLAY014 hint |  |
| 0x0486 | Hakumarou camp: found the hidden door | EV000C8 (35), EV000C9 (unused) |  | PLAY014 hint, EV000C8 (35) spawn, EV000C9 (unused) spawn | 隠し扉を見つけた！ |
| 0x0487 | Hakumarou camp: rested for the night | EV000C8 (35), EV000C9 (unused) |  | EV0008A (1E), MAP35, EV000C8 (35), EV000C9 (unused), PLAY014 hint, EV0008A (1E) spawn, EV000C8 (35) spawn +1 more | 八雲： 今日はもう休もう。 グプター： ああ、夜に中に入るのは 危険すぎるからな。 |
| 0x0488 | Danupaa: Sanjiyan got the Hakumarou (白魔狼) | EV0008A (1E) |  | PLAY014 hint, EV0008A (1E) spawn | 三只眼： いっしょにくるか？ 白魔狼： く～ん¨¨¨¨。 三只眼は『白魔狼』を手にいれた‼ |
| 0x0489 | Danupaa: elder prays for Saaji's soul; got ダヌパァの鍵 (Danupa's Key, 0x0047) | EV0008A (1E) |  | EV0008A (1E), PLAY014 hint | そうですか、もうしわけない ¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨ ¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨¨ ワシのような老い… |
| 0x048A | Hakumarou hint: "as expected of the Sanjiyan..." (PLAY014; set location not found) |  |  | PLAY014 hint |  |
| 0x048B | Hakumarou hint: "this passage is long" (PLAY014; set location not found) |  |  | PLAY014 hint |  |
| 0x048C | Hint alternator for the Danupaa/Hakumarou hints (PLAY014) |  |  | PLAY014 hint |  |

### 0x04C0-0x04FF: Pokhara, Shunki

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x04C0 | Pokhara: grandfather searched for the way to Kunlun | EV00075 (19) |  | EV00075 (19), PLAY015 hint | 私のおじいちゃんは若い頃、 中国に伝わる昆侖っていう 聖なる地へ行く道を探してたんだって。 まだ家に聖地に行くための道具… |
| 0x04C1 | Pokhara: got 古文書 (Ancient Document, 0x0034); old man sold the holy-land items (sword to Huang) | EV00075 (19) |  | EV00075 (19), PLAY015 hint | 聖なる地にまつわる道具？ ２つばっかし持っとったが、 聖地探しも楽じゃなかったから、 処分しちまったよ。 三ッ目の模様の… |
| 0x04C2 | Pokhara: a rich Chinese, Huang, asked about the incense burner | EV00075 (19) |  | PLAY015 hint, EV000CA (36/78) spawn, EV000CB (unused) spawn | そういや数日前、 黄とかいう中国の金持ちが やって来たんだよ。 町に住む老人の持っていた香炉の事や 三ッ目の模様が入った… |
| 0x04C3 | Meeting Benares: event done | EV000CA (36/78), EV000CB (unused) |  | MAP37, MAP5E, PLAY015 hint, EV000CA (36/78) spawn, EV000CB (unused) spawn |  |
| 0x04C4 | Shunki: Yakumo wants to ask Huang about Benares | EV000CC (37) |  | MAP37, EV000CC (37), PLAY015 hint, EV000CC (37) spawn | 八雲： ‼‼‼‼‼‼‼‼‼‼‼‼‼‼ 八雲： 黄さんには聞きたいことがあったんだ。 ベナレスが言ってたことは本当なのか？… |
| 0x04C6 | Shunki: Gupta joins the party | EV000CC (37) |  | EV000CC (37), MAP37, MAP5E, PLAY015 hint | グプター： 大丈夫か、八雲。 聖魔様はどこだ？ 聖魔様をお助けするんだ‼ グプターが仲間になった‼ |
| 0x04C7 | Shunki: cave collapsing, escape with Pai | EV000CC (37) |  | MAP37, MAP5E, PLAY015 hint | グプター： まずい、崩れるぞ！ 奥に道が続いている。 ボーヤ、聖魔様をお連れしろ！ 急げ‼ |
| 0x04C9 | Story: Shunki done / Huang missing (MAP01 becomes MAP5B) | EV000CC (37) |  | EV00022 (05), EV0002D (06), EV00075 (19), MAP45, PRG 0x7D50, PRG 0x7DA8, PLAY015 hint +1 more | 隠し扉を見つけた！ |
| 0x04CA | Shunki: event done (2) | EV000CC (37) |  |  |  |
| 0x04CB | Hint alternator for the Pokhara hints (PLAY015) |  |  | PLAY015 hint |  |

### 0x0500-0x057F: Kunming, Jukki

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0500 | Yougekisha: back from Kunlun attempt - the way to Kunlun was closed | EV00020 (05) |  | EV00020 (05), PRG 0x15CF4, PLAY012 hint | 鈴鈴： お帰りー。昆侖への道は閉ざされ ちゃったみたいね。 八雲： 目の前で壁が崩れちゃって¨¨。 鈴鈴： まっ、しょう… |
| 0x0501 | Yougekisha: Long says go to Tibet next; got 昆明ガイド (Kunming Guide, 0x0046) | EV00020 (05) |  | EV0000F (03), EV00010 (03), EV00020 (05), PLAY012 hint | 龍： おっ帰って来たな。 さっそくだが¨¨今度はチベットへ 行かなきゃならんようだぞ。 まっ正確には雲南省、昆明市だけど… |
| 0x0502 | Yougekisha: tickets arranged for Tibet ("send photos") | EV00020 (05) |  | EV00020 (05), EV000E2 (41), EV000E9 (41), PLAY012 hint | 鈴鈴： チケットの手配はすんでるから。 取材なんですからね。 忘れないように。写真送りなさいよ。 八雲： はーい。わかり… |
| 0x0503 | Yougekisha: Ling Ling asks if Kunlun was found (tested only) |  |  | EV00020 (05) |  |
| 0x0504 | Kunming: Jake bumped into you ("sorry!") | EV0008D (1F) |  | PLAY012 hint, EV0008D (1F) spawn | ジェイク： ごめんよ！ |
| 0x0505 | Kunming: asked to buy the incense burner (Kunming becomes MAP57 until 0x50C) | EV0008D (1F) |  | PRG 0x7ED2, PLAY012 hint, EV0008D (1F) spawn | 八雲： この香炉が欲しいんだが¨¨。 店主： お客さんも目が高いねぇ！ この香炉はチベットの桃源郷への鍵だと いわれてる… |
| 0x0506 | Jukki: event flag (EV00122) | EV00122 (57), EV00123 (unused) |  | EV00122 (57), EV00123 (unused), PLAY012 hint |  |
| 0x0507 | Jukki: event flag (EV00122) 2 | EV00122 (57), EV00123 (unused) |  | EV00122 (57), EV00123 (unused), PLAY012 hint, EV00122 (57) spawn, EV00123 (unused) spawn |  |
| 0x0508 | Jukki boss map: event done | EV000D0 (38), EV000D1 (unused) |  | PLAY012 hint |  |
| 0x0509 | Jukki boss map: (tested only) |  |  | EV000D0 (38), EV000D1 (unused), MAP38, PLAY012 hint |  |
| 0x050A | Jukki: Jake "easy, see?" | EV000D0 (38), EV000D1 (unused) |  | PLAY012 hint, EV000D0 (38) door cond, EV000D1 (unused) door cond | ジェイク： な？カンタンだろ？ |
| 0x050B | Jukki: underling finished the Ryougyokuzan (梁玉山) spell | EV000D0 (38), EV000D1 (unused) |  | PLAY012 hint, EV000D0 (38) spawn, EV000D1 (unused) spawn | 呪鬼部下： 梁玉山の術、仕上がりました。 呪鬼： ふっ、いかに妖撃社の藤井とはいえ、 我ら妖魔の闇の力が、 １００年以上… |
| 0x050C | Jukki: Jake sees something (ends the Kunming -> MAP57 redirect) | EV000D0 (38), EV000D1 (unused) |  | EV000D0 (38), EV000D1 (unused), PRG 0x7EDC, PLAY012 hint, EV000D0 (38) spawn, EV000D1 (unused) spawn | ジェイク： あ、あれは¨¨¨¨¨？？ |
| 0x050D | Jukki: Pai recognises Kaiyanwang (鬼眼王) | EV000D0 (38), EV000D1 (unused) |  | EV0008D (1F), MAP38, PLAY012 hint, EV000D0 (38) door cond, EV000D1 (unused) door cond, EV0008D (1F) spawn, EV000D0 (38) spawn +1 more | パイ： 鬼眼王！ ジェイク： こ、これが¨¨鬼眼王¨¨。 闇の王、妖魔を統べる王、力の王¨¨ その巨大な力を恐れた仲間の… |
| 0x050E | Kunming: Kounyan scene done | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint, EV0008D (1F) spawn | 紅娘： ガルルルルルルルルルルルルルルル。 八雲： なっ、なんだこいつ¨¨。 紅娘： ガル。 八雲： ん？おまえが着てる… |
| 0x050F | Kunming: old Nei angry at the intrusion | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | なんじゃ、なんじゃおまえは！ いきなり人の家に入ってきおって！ なに？梁玉山だと？ あの山は妖魔むらがる邪な地。 お主の… |
| 0x0510 | Kunming: old Nei recognises Yakumo's spirit power | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | ん？よく見ればこの霊気¨¨。 おぬし、ただの若僧ではないな。 すまなかった、私が寧じゃ。 わかった、梁玉山の場所が知りた… |
| 0x0511 | Kunming: asked about the Shuubyouki claw (醜猫鬼の爪) | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | 醜猫鬼の爪？なによそれ？ 寧のじいさんが封印ねぇ¨¨。 そういえば武器屋があのじいさんの 事をスゴイ人だってほめてたけど… |
| 0x0512 | Kunming: weapon shop doesn't sell claws | EV0008D (1F) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | へ？爪だって？ うちじゃ、あつかってないねぇ。 あん？寧のじいさんが言ってた？ こないだ町の北東の木に なんかしてたけど… |
| 0x0513 | Kunming: heard the inn lady knows about Nei | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | 寧のじいさん？こないだ宿屋の おばさんがなんか言ってたな。 |
| 0x0514 | Kunming: Nei was once the demon-slayer Saigai Doushi (砕骸道師) | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | あん？寧さんのことかい？ あの人は昔、砕骸道師と 呼ばれてたんだよ。 妖魔を滅ぼすその聖なる力は、 そりゃすごかったもん… |
| 0x0515 | Kunming riddle: found "武の右横、水気は木" carved on the tree | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 八雲： ん？木に何かほってある¨ 「武の右横、水気は木」 なんだ？こりゃ？ 紅娘： ガウ。 |
| 0x0516 | Kunming riddle: found "首飾りの脇に謎" | EV0008D (1F) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 寧のじいさんかい？ こないだ、裏の木の根元に 何かしてたねぇ。 |
| 0x0517 | Kunming riddle: found "わき出る水のほとり" | EV0008D (1F) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | え？寧道師？ そういえばこの寺の真南の川沿いに なにか封印したとおっしゃってました。 |
| 0x0518 | Kunming riddle: searched the tree (nothing) | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), PLAY012 hint | 八雲： ないなぁ¨ない。 ここじゃないのかなぁ¨¨？ 紅娘： ガウ。 |
| 0x0519 | Kunming riddle: found "ゴミはゴミの中へ" ("rubbish into the rubbish") | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 八雲： 文字が刻まれてる¨。 「首飾りの脇に謎」なんだかなぁ？ 紅娘： ガウ。 |
| 0x051A | Kunming riddle: spot already dug up | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 八雲： なにか埋まってる？「わき出る水の ほとり」？¨なんだかなぁ¨。 紅娘： ガウ。 |
| 0x051B | Kunming riddle: found "薬香の後、埋めたるかな" | EV0008D (1F) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 「武の右横、水気は木」 そりゃ「水気」が暗号だな。我が中国の 道教、五行説で水は北を表すんだよ。 つまりこの武器屋の右横… |
| 0x051C | Kunming riddle: the rubbish means Zhou's antique shop | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), PLAY012 hint | 八雲： あった！「ゴミはゴミの中へ」？ ？？？？？ 紅娘： ガウ。 |
| 0x051D | Kunming riddle: spot dug up (2) | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), PLAY012 hint | 八雲： あれ？掘り返されてる！ 誰だよ¨¨持ってっちゃったの。 紅娘： ガウ。 |
| 0x051E | Kunming riddle: dug-up spot found empty | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 八雲： あった！文字が書いてある！ 「薬香の後、埋めたるかな」 またかぁ¨¨ いいかげんにしてほしいよなぁ¨。 紅娘： … |
| 0x051F | Kunming: Zhou's antique shop owner complains | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | ゴミ、ゴミねぇ¨¨。この昆明で１番 グチャグチャなのは 周古物商じゃない？ |
| 0x0520 | Kunming: antique shop dog took something | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | へ？そこの木のとこ？ そういえば¨¨周古物商の犬が、 なんかくわえてったなぁ。 |
| 0x0521 | Kunming: heard a boy took the buried thing | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), EV000E9 (41), PLAY012 hint | 八雲： あれ？なにか埋まってた跡はあるけど なにもないぞ？ 紅娘： ガウ。 |
| 0x0522 | Kunming riddle: found "自らの寝るをもって封ずるべし" | EV0008D (1F) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 店主： あ、あんたか¨¨ もう近寄らないでくれ！ 面倒はごめんだ！ え？寧のじいさん？ そういや２～３日前に その辺を見… |
| 0x0523 | Kunming: fight with the antique-shop dog | EV0008D (1F) |  | EV0008D (1F), PLAY012 hint | ウゥゥゥゥゥゥ！ バウバウバウバウグァウグァウ！ 紅娘： ガウガウガウアガウガウガウガウガウ！ 八雲： あぁぁぁぁ、ダメ… |
| 0x0524 | Kunming: child threw it away in front of the item shop | EV0008D (1F) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | え？あれお兄ちゃんのなの？ ごめん¨¨捨てちゃったぁ。 えっとぉ¨¨道具屋さんの前かな |
| 0x0525 | Kunming riddle: final note found | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 八雲： あ¨あった¨。なに？ 「自らの寝るをもって封ずるべし」？ 紅娘： ガウ。 |
| 0x0526 | Kunming: dog fight done | EV0008D (1F) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | バウバウバババウグワォウ！ 紅娘： ガ、ガガッガガウガウガウ！ 八雲： え～い、やめい！なにも取っ組み 合いのケンカしな… |
| 0x0527 | Kunming riddle: final note found (2) | EV0008D (1F), EV0008E (1F), EV0008F (unused) |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint | 八雲： あっ！あった！ 「自らの寝るをもって封ずるべし」？ 紅娘： ガウ。 |
| 0x0528 | Have 封印の小ビン (Small Sealing Bottle, 0x004D) - set by the engine when obtained (Kunming) |  |  | EV0008D (1F), EV0008E (1F), EV0008F (unused), PLAY012 hint |  |
| 0x0529 | Kunming: Nei gives リンドへの鍵 (Key to Lind, 0x0063) and tells where the mountain is (MAP39 then sends you to MAP38 once, setting 0x52A) | EV0008D (1F) |  | EV0008D (1F), MAP39, PRG 0x7E76, PLAY012 hint, EV000D2 (39) spawn, EV000D3 (unused) spawn | やはり、見つけおったか¨¨。 なかなかのもんじゃ。 おぬしの探している山は、 この町より北西の方向にある。 梁玉山と呼ば… |
| 0x052A | Jukki: redirect MAP39 -> MAP38 done (set by the PRG) | PRG 0x7E9A |  | EV0008D (1F), PRG 0x7E80, PLAY012 hint |  |
| 0x052B | Jukki: Pai wakes Jake | EV000D0 (38), EV000D1 (unused) |  | PLAY012 hint, EV000D0 (38) spawn, EV000D1 (unused) spawn | かくパイ： あっ起きたぁ！ 大丈夫ですかぁ？ ジェイク： あ、あぁ¨¨大丈夫だ¨¨。 ちっ、いまいましい¨¨呪鬼の声で … |
| 0x052C | Jukki: takes hostages | EV000D0 (38), EV000D1 (unused) |  | EV000D0 (38), EV000D1 (unused), PLAY012 hint, EV000D0 (38) spawn, EV000D1 (unused) spawn | 呪鬼： 藤井さんには逃げられて しまいましたが¨¨ あなた方には人質に なってもらいましょう。 それまでおとなしくしてい… |
| 0x052D | Jukki hint: "what demonic aura" (PLAY012; set location not found) |  |  | PLAY012 hint |  |
| 0x052E | Kunming: Pai has joined the party | EV0008D (1F) |  | EV0008D (1F), MAP1F, MAP39, PLAY012 hint, EV000D2 (39) spawn, EV000D3 (unused) spawn | パイが仲間に加わった‼ |
| 0x052F | Jukki: escape scene (seaplane) | EV000D0 (38), EV000D1 (unused) | EV000D0 (38), EV000D1 (unused) | EV000D0 (38) spawn, EV000D1 (unused) spawn | ジェイク： これ以上はマズイ！見つかるぞ！ あの水上飛行機を奪えれば楽なんだが。 パイ： でも見張りの人がいるから¨¨。… |
| 0x0530 | Have 鬼眼王の絵 (Picture of the Demon-Eye King, 0x002A) - set by the engine when obtained (Jukki's hideout) |  |  | EV000D0 (38), EV000D1 (unused), EV000D0 (38) spawn, EV000D1 (unused) spawn |  |
| 0x0531 | Jukki: event done | EV000D0 (38), EV000D1 (unused) |  | MAP38, EV000D0 (38) spawn, EV000D1 (unused) spawn |  |
| 0x0532 | Jukki map 39: (tested only) |  |  | MAP39 |  |
| 0x0533 | Jukki map 39: (tested only) |  |  | MAP39 |  |
| 0x0534 | Jukki map 39: (tested only) |  |  | MAP39 |  |
| 0x0535 | Kunming: pessimist old man talked to | EV0008D (1F) |  | EV0008D (1F) | 世界は破滅に向かっているのじゃ。 闇の王だかなんだか知らんが¨¨¨ ムダじゃよ、ムダ。人間は確実に、 自分で自分の首をし… |
| 0x053D | Jukki: party escaped ("after them!") | EV00122 (57), EV00123 (unused) |  | EV00122 (57) spawn, EV00123 (unused) spawn | 呪鬼： しっ、しまった‼ 逃がすな！追え！ 絶対に逃がすんじゃないぞ！ |

### 0x0580-0x05FF: Ningbo, Longmen Grottoes

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0580 | Changsha: phone message - Kunlun clue, come to Ningbo | EV0004E (0E) |  | EV0004E (0E), MAP05, MAP11, PLAY00F hint, PLAY010 hint, EV0004D (0E) spawn | お客さんあてに電話がありましたよ！ 昆侖への手がかりを入手した。 ¨¨寧波まで至急来られたし。 ハーン ですって。 確か… |
| 0x0581 | Ningbo: Haan says a scholar broke a barrier at the Longmen Grottoes | EV00059 (11) |  | MAP11, MAP30, MAP77, PLAY00F hint, PLAY010 hint | ハーン： よう！ひさしぶりだな！ 実はな¨¨竜門石窟で遺跡を 発掘してた学者が、ぐうぜん、 何かの結界を 破っちまったら… |
| 0x0582 | Longmen Grottoes: event done | EV000BB (30/77) |  | EV00059 (11), EV000BB (30/77), PLAY00F hint, PLAY010 hint |  |
| 0x0583 | Ningbo: man whose sealed pot was stolen by a brat | EV00059 (11) |  | EV00059 (11), PLAY00F hint, PLAY010 hint | 妖魔を封じた壺を 悪ガキに盗まれてなぁ。 通りすがりのコートの兄ちゃんが 取り返してくれるって。 |
| 0x0584 | Ningbo: the brat ("hehe!") | EV00059 (11) |  | EV00059 (11), MAP11, PLAY00F hint, PLAY010 hint | へっへっーんだ！ |
| 0x0585 | Ningbo: Homura takes the pot from the boy | EV00059 (11) |  | EV00059 (11), EV000BB (30/77), MAP11, MAP30, MAP77, PLAY00F hint, PLAY010 hint | うた焔： そいつをこっちに渡してもらおうか。きた八雲： ？？？？？？？？ 焔： その壺は、子供には身に余る シロモノだ。… |
| 0x0586 | Ningbo: Homura handed over 封印の壺 (Sealed Vase, 0x0048) | EV00059 (11) |  | EV00059 (11), EV000BB (30/77), MAP30, MAP77, PLAY00F hint, PLAY010 hint | おっ、すまないねぇ。 焔は『封印の壺』を渡した！ なあ、あんたたち、 竜門の遺跡へ行くんだろ？ オレもこないだまで発掘に… |
| 0x0587 | Longmen Grottoes: Dr Nonaka meets Homura | EV000BB (30/77) |  | EV000BB (30/77), PLAY00F hint, PLAY010 hint | 野中博士： おお、焔くん！ひさしぶりだね！ 焔： 博士もお元気そうで。 野中博士： うんうん、よく来てくれた。 来てくれ… |
| 0x0588 | Have 貴羅の石版 (Kira's Stone Tablet, 0x0045) - set by the engine when obtained (Longmen Grottoes) |  |  | EV000BB (30/77), MAP30, MAP77, PLAY00F hint, PLAY010 hint, EV000BB (30/77) spawn |  |
| 0x0589 | Longmen Grottoes: searched the floor (nothing) | EV000BB (30/77) |  | MAP30, MAP77, PLAY00F hint, PLAY010 hint, EV000BA (30/77) door cond, EV000BB (30/77) door cond, EV000BC (30/77) door cond +3 more | [player]は足もとを調べた。 しかし何も見つからなかった。 |
| 0x058A | Longmen Grottoes hint: the aura grows stronger deeper in (PLAY00F/010; set location not found) |  |  | PLAY00F hint, PLAY010 hint |  |
| 0x058B | Longmen Grottoes hint: the aura is getting terrible (PLAY00F/010; set location not found) |  |  | PLAY00F hint, PLAY010 hint |  |
| 0x058C | Longmen Grottoes hint: Homura asks what Yougekisha wants with Kunlun (PLAY00F/010; set location not found) |  |  | PLAY00F hint, PLAY010 hint |  |
| 0x058D | Longmen Grottoes: Haan "don't trouble Homura" | EV000BB (30/77) |  | MAP30, MAP77, PLAY00F hint, PLAY010 hint, EV000BA (30/77) door cond, EV000BB (30/77) door cond, EV000BC (30/77) door cond +2 more | ハーン： 焔のだんなに迷惑かけるなよ。 |
| 0x058E | Longmen Grottoes hint: another, evil aura (PLAY00F/010; set location not found) |  |  | PLAY00F hint, PLAY010 hint |  |
| 0x058F | Longmen Grottoes: event flag | EV000BB (30/77) |  | EV000BB (30/77), PLAY00F hint, PLAY010 hint, EV000BA (30/77) door cond, EV000BB (30/77) door cond, EV000BC (30/77) door cond, EV000BD (unused) door cond |  |
| 0x0590 | Longmen Grottoes: event flag (2) | EV000BB (30/77) |  | EV000BB (30/77), PLAY00F hint, PLAY010 hint |  |
| 0x0591 | Longmen Grottoes: Dr Nonaka studies the seal | EV000BB (30/77) |  | EV00059 (11), EV000BB (30/77), MAP05, MAP30, MAP77, PLAY00F hint, PLAY010 hint | 野中博士： う～んこの法印は¨¨？ もしかして、術とは¨¨。 ブツブツブツブツ¨¨¨¨。 |
| 0x0592 | Ningbo: got 破邪鬼の双刀 (Twin Swords of the Evil-Breaking Demon, 0x10A9) for 七翔の首飾り (Seven-Soar Necklace, 0x10B6) | EV00059 (11) |  | EV00059 (11), PLAY00F hint, PLAY010 hint | おお、それだ！ありがとう！ お礼にこの 『破邪鬼の双刀』をあげよう。 |
| 0x0594 | Changsha: scene done (ends the 0x0012 arrival scene; spawn condition in EV0004E) |  |  | PRG 0x15D14, EV0004E (0E) spawn |  |
| 0x0595 | Longmen Grottoes: Dr Nonaka asks you to fetch someone from Ningbo | EV000BB (30/77) |  | EV000BB (30/77) | 野中博士： それじゃ、寧波まで迎えにいく件、 よろしく。 |
| 0x0597 | Longmen Grottoes: "inside is full of strong demons" | EV000BB (30/77) |  | EV000BB (30/77), MAP30, MAP77 | 気をつけて下さい。中は強力な妖魔で いっぱいですよ。 |

### 0x0600-0x063F: Tibet

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0600 | Da Lala town: Jake greets Yakumo (recovered) | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), MAP20, PLAY016 hint | ジェイク： よおっ、八雲‼‼ 元気になったのか？ そーか、そいつぁよかった‼ 見舞いに行った時ぁ もうグーグー寝てたもん… |
| 0x0602 | Da Lala town: asked about the girl caught in the Crystal palace explosion | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), PLAY016 hint | 水晶宮が爆発した時に 一緒にいた女の子を探しに行く？ 無理ですよ、あの大爆発じゃ¨、 いや待てよ？ドニントンさんが 助け… |
| 0x0603 | Da Lala town: Donington bought medicine after the explosion | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV0009C (24), EV0009D (24), EV0009E (unused), PLAY016 hint +3 more | ドニントンなら 水晶宮の大爆発のすぐ後に店に来たよ。 薬なんて買ってくのは初めて見たね。 なんでも女の子を拾ったとか 言… |
| 0x0604 | Donington's house: Pai wants to go to Lhasa | EV0009C (24), EV0009D (24), EV0009E (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV00093 (21), EV00094 (21), EV00095 (unused), EV0009C (24) +4 more | パイ： 八雲‼ ここって山の反対側だよね？ ラサって町に行こうよ‼ え？もう行ったの？ ぷんぷん‼ パイが仲間に加わった… |
| 0x0605 | Da Lala town: Lhasa old man skis better than Donington | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV0009C (24), EV0009D (24), EV0009E (unused) | ドニントンに会ったのか。 あやつはワシがライバルと認める程、 スキーが上手いからな。 今度会ったら よろしく言っておいて… |
| 0x0606 | Story: Da Lala has been kidnapped | EV00093 (21), EV00094 (21), EV00095 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV0009C (24), EV0009D (24), EV0009E (unused), MAP20 +1 more | 大変だ、大変だ‼ ダ・ラーラ様が何者かに さらわれたらしい‼ |
| 0x0607 | Garu temple: Napalba hears of the acting abbot's coup | EV00093 (21), EV00094 (21), EV00095 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused) | ナパルバ： まさか僧院長代理がクーデターを¨¨？ とにかく私もラサに行ってみよう‼ しかしその間にここも襲われたら!? … |
| 0x0608 | Da Lala town: got ナパルバへの文 (Letter to Naparuba, 0x004C) | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV00093 (21), EV00094 (21), EV00095 (unused), PLAY016 hint | どうぞ、ナパルバさんへの手紙です。 あの方と協力して ダ・ラーラ様を助けてください。 きっと、あなた方の目的にも 近付け… |
| 0x0609 | Da Lala town: monk regrets Da Lala | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV00093 (21), EV00094 (21), EV00095 (unused), MAP21, PLAY016 hint | 私がまだ修行僧だった頃、 ダ・ラーラ様には お世話になったのに¨¨。 もっと平和的な方法は なかったのだろうか¨¨？ |
| 0x060A | Da Lala town: asked about the acting abbot | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused) | 僧院長代理とは一体？ ナパルバさんなら 知っているのだろうか¨¨？ え、ナパルバさんに会った？ あの方は修行僧の頃から … |
| 0x060B | Garu temple: Napalba - refused to help | EV00093 (21), EV00094 (21), EV00095 (unused) |  | EV00093 (21), EV00094 (21), EV00095 (unused), PLAY016 hint | ナパルバ： そうですか¨¨。 残念です。 |
| 0x060C | Garu temple: refused to help Napalba | EV00093 (21), EV00094 (21), EV00095 (unused) |  | EV00093 (21), EV00094 (21), EV00095 (unused) | 協力してはくれないのですか¨¨。 残念です。 いえ、 ラサの様子を伝えてくれただけでも 感謝しています。 でも¨¨、 本… |
| 0x060D | Garu temple: Napalba has joined the party (took ナパルバへの文, 0x004C) | EV00093 (21), EV00094 (21), EV00095 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV00093 (21), EV00094 (21), EV00095 (unused), EV00096 (22) +7 more | ナパルバ： そうですか‼ ではよろしくお願いします。 ナパルバが仲間に加わった |
| 0x060E | Ruto temple: the acting abbot blocks the way | EV00096 (22), EV00097 (22), EV00098 (unused) |  | MAP22, PLAY016 hint, EV00096 (22) spawn | 僧院長代理： くっ¨¨。 今日のところは負けを認めよう¨¨。 だがこれで終わりだと思うなよ‼ |
| 0x060F | Ruto temple: Da Lala rescued | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV00096 (22), EV00097 (22), EV00098 (unused), EV0009C (24) +6 more | ダ・ラーラ： おお、ナパルバ。 それに異国の客人達よ。 ナパルバ： ああ、御無事でよかった¨¨。 ジェイク： いやいや、… |
| 0x0610 | Great temple: abbot welcomes the Sanjiyan | EV00099 (23), EV0009A (23), EV0009B (unused) |  | EV00099 (23), EV0009A (23), EV0009B (unused), EV00133 (71), PLAY016 hint | 僧院長： ほぉっほっほっ。 お待ちしておりましたぞ。 そなたが三只眼吽迦羅どのか。 わしも２００年ほど生きとるが、 本物… |
| 0x0611 | Great temple: heard of the Sanjiyan who came through Kunlun | EV00099 (23), EV0009A (23), EV0009B (unused), EV00133 (71) |  | EV00099 (23), EV0009A (23), EV0009B (unused) | 昔は昆侖を通って何人もの三只眼が こちらの世界にも来ていたらしい。 だが３００年前に１人の少女が来たのを 最後に扉は閉ざ… |
| 0x0612 | Great temple: Kunlun is a rift to another dimension (the sanctum) | EV00099 (23), EV0009A (23), EV0009B (unused) |  | EV00099 (23), EV0009A (23), EV0009B (unused) | 昆侖とは異次元へ通じる 時空の裂け目のことじゃ。 その昆侖のある部屋のことを 我々は聖堂と呼んでいるのじゃ。 |
| 0x0613 | Great temple: a key is needed for the sanctum and Kunlun | EV00099 (23), EV0009A (23), EV0009B (unused), EV00133 (71) |  | EV00099 (23), EV0009A (23), EV0009B (unused) | 昆侖を通るためには鍵が必要じゃ。 その昆侖は聖堂の中にあり、 聖堂に入るのにも鍵が必要じゃ。 そしてその聖堂は、 はるか… |
| 0x0614 | Story: acting abbot and abbot dead; temples reorganised | EV00099 (23), EV0009A (23), EV0009B (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV00093 (21), EV00094 (21), EV00095 (unused), EV00096 (22) +13 more | 僧院長： ほぉっほっほっ。 お待ちしておりましたぞ。 そなたが三只眼吽迦羅どのか。 わしも２００年ほど生きとるが、 本物… |
| 0x0615 | Great temple: accepted the switch puzzle | EV00133 (71), EV00099 (23) |  | EV00099 (23), EV0009A (23), EV0009B (unused), EV00133 (71), PLAY016 hint, EV00099 (23) spawn, EV00133 (71) spawn | ならば解いてみなされ。 他にも客人が挑戦しとるがの。 ちなみに宝箱の中身は なかなかいいものじゃぞ。 |
| 0x0616 | Great temple: puzzle postponed | EV00133 (71), EV00099 (23) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV00133 (71), MAP20, PLAY016 hint, EV00099 (23) spawn +2 more | そうか、 確かに今は僧院長から言われたことを 先にやった方がよい。 また後で来るがいい。 |
| 0x0617 | Kunlun path: Napalba "Jukki set many traps" | EV000D4 (3A/79/7A), EV000D5 (unused) |  | PLAY016 hint, EV000D4 (3A/79/7A) spawn, EV000D5 (unused) spawn | ナパルバ： 呪鬼の奴、 罠を大量に仕掛けてるんでしょうね。 |
| 0x0618 | Kunlun path: event done | EV000D4 (3A/79/7A), EV000D5 (unused) |  | PLAY016 hint, EV000D4 (3A/79/7A) spawn, EV000D5 (unused) spawn |  |
| 0x0619 | Story: reached Kunlun (Ajaraan Kai appears); enables the 0x625 prompt | EV000D4 (3A/79/7A), EV000D5 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), EV00093 (21), EV00094 (21), EV00095 (unused), EV00096 (22) +18 more | アジャラーン改： ひさしぶりだな¨¨。 俺様のことをおぼえているか？ |
| 0x061B | Ruto temple: warrior monk 1 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | ここがルト寺院だが¨¨、 今はとりこみ中で 通すわけにはいかんのだ。 |
| 0x061C | Ruto temple: warrior monk 2 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | ナパルバ‼ よそ者に助けを求めるとは 落ちぶれたな¨¨。 |
| 0x061D | Ruto temple: warrior monk 3 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | あまり戦いは好きではないのだが 僧院長代理様のためなら仕方がない。 行くぞ‼ |
| 0x061E | Ruto temple: warrior monk 4 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | ダ・ラーラ様には悪いが 我々は僧院長代理様の理想に ついて行きたいのだ‼ |
| 0x061F | Ruto temple: warrior monk 5 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | さっきからおまえ達 えらく強いみたいだな¨¨。 だがラサに残してきた息子のためにも 負けるわけにはいかん¨¨。 戦うぞっ… |
| 0x0620 | Ruto temple: warrior monk 6 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | あーあ、俺の番か¨¨。 多分負けるんだろうなぁ¨¨。 |
| 0x0621 | Ruto temple: warrior monk 7 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | まさか僧院長代理様を倒したのか!? 信じられん¨¨、いや、信じんぞ‼ 僧院長代理様が負けるわけがない‼ |
| 0x0622 | Ruto temple: warrior monk 8 challenged | EV00096 (22), EV00097 (22), EV00098 (unused) |  | EV00096 (22), EV00097 (22), EV00098 (unused) | きさまら 僧院長代理様に逆らうつもりか？ |
| 0x0623 | Great temple: acting abbot's barrier | EV00099 (23) |  | EV00099 (23), PLAY016 hint, EV00099 (23) spawn | 僧院長代理： はーっはっはっはっ‼ 数十人の僧兵の念のかかった結界だ。 得意の術も使えまい¨¨。 では死んでもらおう‼ … |
| 0x0625 | Engine: after Kunlun, a button prompt at a spot on MAP30/MAP8B shown (cleared on every map load) | PRG 0x177F4 | PRG 0x74E6 | MAP27 exit W0 cond, MAP30 exit W14 cond, MAP58 exit W0 cond, MAP77 exit W14 cond, MAP8B exit W0 cond |  |
| 0x0626 | Have 聖堂への鍵 (Sanctuary Key, 0x0053-0x0056) - set by the engine when obtained (great temple) |  |  | EV00002 (01/64/65/66/67/68), EV00099 (23), EV0009A (23), EV0009B (unused), EV00127 (5B/6C/6D/6E/6F/70), PLAY016 hint |  |
| 0x0627 | Great temple: switch puzzle explained (red/yellow switches) | EV00099 (23), EV0009A (23), EV0009B (unused) |  | EV00099 (23), EV0009A (23), EV0009B (unused), EV00099 (23) door cond, EV0009A (23) door cond, EV0009B (unused) door cond | ならばやってみるがよい。 赤スイッチは赤い壺を出したり 消したりする。 黄スイッチは黄色の壺を並べ変える。 行きづまった… |
| 0x0628 | Great temple: found the hidden door | EV00127 (5B/6C/6D/6E/6F/70) |  | EV00127 (5B/6C/6D/6E/6F/70), MAP5B, MAP6C, MAP6D, MAP6E, MAP6F, MAP70 +1 more | 隠し扉を見つけた！ |
| 0x0629 | Da Lala town: Gupta meets Jake | EV00090 (20), EV00091 (20), EV00092 (unused) |  | EV00090 (20), EV00091 (20), EV00092 (unused), PLAY016 hint | ジェイク： お目覚めかな¨¨？ グプター： ？？？ 誰だ、その男は¨¨？ 八雲： ああ、紹介するよ。 こちらジェイク・マ… |
| 0x062A | Great temple: puzzle accepted (2) | EV00099 (23), EV0009A (23), EV0009B (unused) |  | EV00099 (23), EV0009A (23), EV0009B (unused), EV00099 (23) door cond, EV0009A (23) door cond, EV0009B (unused) door cond | ならば解いてみなされ。 他にも客人が挑戦しとるがの。 ちなみに宝箱の中身は なかなかいいものじゃぞ。 |
| 0x062B | Da Lala town: Gupta reunited with Pai | EV00090 (20), EV00091 (20), EV00092 (unused) |  | PLAY016 hint | グプター： 聖魔様っ‼ パイ： パイはパイだよぉ。 グプター： よかった¨¨、 やはり生きていてくれたか。 ¨これでいよ… |
| 0x062D | Da Lala town: Jake visited while you slept | EV00090 (20), EV00091 (20), EV00092 (unused) |  | PLAY016 hint | あなたが寝てる間に何度か ジェイクって人が訪ねて来ましたよ。 まだこの町にいるはずですが¨¨。 |
| 0x0630 | Western world map: forced-open door found | EV00002 (01/64/65/66/67/68), EV00127 (5B/6C/6D/6E/6F/70) |  | MAP01 exit W6 cond, MAP5B exit W6 cond, MAP64 exit W6 cond, MAP65 exit W6 cond, MAP66 exit W6 cond, MAP67 exit W6 cond, MAP68 exit W6 cond +5 more | パイ： あれ？鍵が開いてる¨¨？ というより扉が壊れてるのかな？？ ナパルバ： 強引なことを¨¨¨¨。 この扉の封印を強… |
| 0x0636 | Kunlun path: trap event | EV000D4 (3A/79/7A), EV000D5 (unused) |  | EV000D4 (3A/79/7A), EV000D5 (unused), EV000D4 (3A/79/7A) spawn, EV000D5 (unused) spawn | ナパルバ： 呪鬼の奴、 罠を大量に仕掛けてるんでしょうね。 |
| 0x0638 | Great temple (later): spawn condition in EV00133 (never set by any script) |  |  | EV00133 (71) spawn |  |
| 0x0639 | Great temple: monks busy | EV00099 (23) |  | EV00099 (23) | いそがしい、いそがしい‼ 各寺院の体制の見直しで 我々、僧侶は大いそがしだ‼ |
| 0x063A | Great temple: Jake - "she's dying!" | EV00099 (23) |  | EV00099 (23) | ジェイク： 何？ 彼女が死にかけているっ!? ¨わかった、すぐ戻る‼ |
| 0x063C | Great temple hint: the abbot waits beyond the great hall (PLAY016; set location not found) |  |  | PLAY016 hint |  |
| 0x063F | Donington's house becomes MAP58 when set |  |  | PRG 0x7EFA |  |

### 0x0640-0x06FF: Holy land

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0640 | Holy land world map: event done | EV00003 (02/69/6A/6B) |  | MAP05, EV00003 (02/69/6A/6B), PLAY017 hint, PLAY018 hint, PLAY019 hint |  |
| 0x0641 | Holy land: told of the fourth Parvati (Pai) against Kaiyanwang | EV000A2 (28) |  | EV000A2 (28), EV000A5 (29), EV000A8 (2A), EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B), PLAY017 hint, PLAY018 hint +1 more | 四代目パールバティー様、 つまり、あなた様は 暴力に酔いしれる鬼眼王に立ち向かって 最後には鬼眼王を聖魔石に封じた 尊い… |
| 0x0642 | Holy land: "all other Sanjiyan are dead" | EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B) |  | EV000A2 (28), EV000A5 (29), EV000A8 (2A), EV00003 (02/69/6A/6B), PLAY017 hint, PLAY018 hint, PLAY019 hint | 八雲： パイ、おまえ以外の三只眼は みんな死んじまったんだな¨¨ パイ： ¨¨¨¨¨¨。 八雲： パイ、悲しいのか？ 泣… |
| 0x0643 | Holy land: Rinki "this ends here" | EV000A5 (29) |  | EV00083 (1C), EV000A2 (28), EV000A5 (29), EV000A8 (2A), EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B), PLAY017 hint +2 more | 燐鬼： ふふふっ、また会ったわねボーヤ。 いままで色々あったけど、 これでおしまいにしましょう。 あんた達のあとについて… |
| 0x0644 | Holy land, storyteller village: villager surprised Pai (Seima) is here | EV000A8 (2A) |  | EV000A2 (28), EV000A5 (29), EV000A8 (2A), EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B), PLAY017 hint, PLAY018 hint +1 more | パールバティー様？ いや、聖魔様はこの地を去ったはず。 なぜ、ここにいるのだ？ ええい、おまえら何者だ‼ あやしい奴をこ… |
| 0x0645 | Holy land, storyteller village: Kigan castle gate has opened | EV000A8 (2A) |  | EV000A2 (28), EV000A5 (29), EV000A8 (2A), EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B) | 鬼眼城の入口が開門されたという。 まさか、おまえら ベナレスの使いではなかろうな？ だったらお引き取り願おうか¨。 |
| 0x0646 | Holy land: "all other Sanjiyan are dead" scene seen | EV000A2 (28), EV000A5 (29), EV000A8 (2A), EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B) |  | EV000A2 (28), EV000A5 (29), PLAY017 hint, PLAY018 hint, PLAY019 hint | 四代目パールバティー様、 つまり、あなた様は 暴力に酔いしれる鬼眼王に立ち向かって 最後には鬼眼王を聖魔石に封じた 尊い… |
| 0x0647 | Kigan castle town: got 通行証 (Pass, 0x004A) | EV000A5 (29) |  | EV000A5 (29), PLAY017 hint, PLAY018 hint, PLAY019 hint | 八雲は『通行証』を手にいれた‼ |
| 0x0648 | Kigan castle town: allowed through the gate | EV000A5 (29) |  | EV000A5 (29), MAP29, MAP3E, PLAY017 hint, PLAY018 hint, PLAY019 hint, EV000DB (3E) spawn | よし、通れ‼ |
| 0x064B | Approach to Kigan castle: found the hidden door | EV000DB (3E) |  | EV000A8 (2A), MAP02, MAP2A, MAP3E, MAP69, MAP6A, MAP6B +4 more | 隠し扉を見つけた！ |
| 0x064C | Storyteller village: old servant greets Pai | EV000A8 (2A) |  | EV000A8 (2A), PLAY017 hint, PLAY018 hint, PLAY019 hint | 聖魔様、お久しゅうございます¨¨。 こんなに立派になられて¨¨。 門番が聖魔様を見たといいましたが ベナレスの企みだとも… |
| 0x064D | Storyteller village: Haan arrived with Ling Ling's group | EV000A8 (2A) |  | EV000A8 (2A), MAP2A, PLAY017 hint, PLAY018 hint, PLAY019 hint | ハーン： よお、八雲。 俺もここまで来ちまったよ。 鈴鈴さん達と一緒に来たんだけど はぐれちまった。 みんなを探しださな… |
| 0x064E | Storyteller village: got 道標の札 (Signpost Tag, 0x004B) | EV000A8 (2A) | MAP28 | EV000A2 (28), EV000A8 (2A), MAP28, PLAY017 hint, PLAY018 hint, PLAY019 hint | 『道標の札』を入手した‼ |
| 0x064F | Holy land village: asked to show the holy power of humans | EV000AB (2B) |  | EV000A8 (2A), EV000AB (2B), PLAY017 hint, PLAY018 hint, PLAY019 hint | 聖魔様、 人間の持つ聖なる力を 我々の前にお示し下さい¨¨。 |
| 0x0650 | Holy land village: Sati remembers - she is a Wu (无) | EV000AB (2B) |  | EV000A2 (28), EV000A8 (2A), EV000AB (2B), MAP2B, MAP5E, PLAY017 hint, PLAY018 hint +1 more | サティ： あなたの額の文字¨¨ 私と同じ¨¨‼ 私、思いだしたわ‼ 私は无で、私の命を食べて无にした 三只眼の小竜を探し… |
| 0x0651 | Storyteller village: Sati's story (300 years ago, human-making rite) | EV000A8 (2A) |  | EV00024 (05), EV00077 (19), EV000A2 (28), EV000A8 (2A), PLAY017 hint, PLAY018 hint, PLAY019 hint | サティ、この娘はサティじゃないのか？ 今をさかのぼる３００年もの昔、 人化の法の最中に逃げ出した三只眼、 小竜の无ではな… |
| 0x0652 | Pokhara: old man gave the three-eyed elder a boat to the Crystal palace | EV00077 (19) |  | EV00077 (19), MAP5B, MAP5E, MAP6C, MAP6D, MAP6E, MAP6F +8 more | わしは三只眼様に会ったんじゃ。 水晶宮に行きたいとゆうたから 船を買い、差し上げたのじゃ。 有り金はたいてな。 なんとい… |
| 0x0653 | Sati and Shouryuu: event done | EV0012F (5E), EV00130 (unused), EV00131 (unused), EV00132 (unused) |  | MAP37, MAP5E, EV0012F (5E), EV00130 (unused), EV00131 (unused), EV00132 (unused), PLAY017 hint +6 more |  |
| 0x0654 | Sati and Shouryuu: Shouryuu is dying | EV0012F (5E), EV00130 (unused), EV00131 (unused), EV00132 (unused) |  | EV00077 (19), EV000A2 (28), EV000A8 (2A), EV000AB (2B), MAP37, MAP5E, PLAY017 hint +3 more | パイ： ヤクモ、小竜が死んじゃう‼ サティが一人になっちゃうよ。 八雲： ¨¨¨¨¨¨ 鬼眼王ならわかるかも知れない。 … |
| 0x0655 | Holy land village: Sati has died | EV000AB (2B) |  | EV000AB (2B), PLAY017 hint, PLAY018 hint, PLAY019 hint | そうですか。 サティはなくなりましたか¨¨。 しかし聖魔様、私はサティのおかげで 聖魔様のおっしゃる聖なる力の意味が ま… |
| 0x0656 | Holy land village: Ling Ling joins the trip in the holy land | EV000AB (2B) |  | EV000AB (2B), MAP2B, PLAY017 hint, PLAY018 hint, PLAY019 hint | 鈴鈴： 八雲君、私も一緒に聖地を旅するわ。 いいでしょ？ 離ればなれになったみんなとも 早く会いたいし、サティのことも … |
| 0x0657 | Holy land village: got 紋章 (Crest, 0x004E) | EV000AB (2B) |  | EV000AB (2B), MAP2B, PLAY017 hint, PLAY018 hint, PLAY019 hint, EV000AB (2B) door cond, EV000AC (2B) door cond +1 more | さあ、どうぞ『紋章』をお持ち下さい。 そして鬼眼王、ベナレスに 真の聖なる力をお示し下さい。 |
| 0x0658 | Have 紋章 (Crest, 0x004E) - set by the engine when obtained; needed for the meditation cave |  |  | EV000A2 (28), EV000A8 (2A), EV000AB (2B), PLAY017 hint, PLAY018 hint, PLAY019 hint |  |
| 0x0659 | Kunlun: map script flag | EV000D6 (3B/7B) |  | PLAY017 hint, PLAY018 hint, PLAY019 hint | MAP3B st0-26 MAP7B st0-26 |
| 0x065A | Kunlun: Takuhi cries | EV000D6 (3B/7B) |  | PLAY017 hint, PLAY018 hint, PLAY019 hint, EV000D6 (3B/7B) spawn | タクヒ： クエーッ！ |
| 0x065B | Got 聖魔の杖 (Staff of the Holy Demon / Staff of Seima, 0x10AB), the key to Kunlun (set by the PRG) | PRG 0x12CCC |  | EV000A2 (28), EV000A8 (2A) |  |
| 0x065F | Holy land village: has Madurai's sword, robe and crown; got マドゥライの鏡 (Madurai Mirror, 0x10A5) | EV000AB (2B), EV000AC (2B), EV000AD (unused) |  | EV000AB (2B), EV000AC (2B), EV000AD (unused) | な、なんと‼ マドゥライの名を継ぐ剣、衣、冠を そろえる者が現れるとは¨¨。 ¨よろしい、わが家に伝わる マドゥライの名… |

### 0x0700-0x07FF: Holy land (end)

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0700 | Holy land village: heard the beast cave was sealed (PRG: some actors only act while set) | EV000AC (2B), EV000AD (unused) |  | MAP29, PRG 0xC0C4, PLAY01A hint, PLAY01B hint | 獣魔窟？ 私の父がベナレスの命令で 何日もかかって封印したそうだよ。 封印した直後は夜な夜な 獣魔の叫び声がこの聖地に響… |
| 0x0701 | Beast cave: the seal has been broken (set by the beast cave map script) | MAP3C, MAP7C |  | EV000A9 (2A), EV000AA (unused), EV000AC (2B), EV000AD (unused), MAP02, MAP69, MAP6A +3 more |  |
| 0x0702 | Beast cave: touched the beast egg | EV000D7 (3C/7C), EV000D8 (unused) |  | EV000D7 (3C/7C), EV000D8 (unused), PLAY01A hint, PLAY01B hint | 八雲が獣魔の卵に手を触れると あたたかな何かが頭の中に ささやきかけてくるような気がした。 |
| 0x0703 | Holy land: the beast egg still asleep (Long offers to look) |  |  | EV000A3 (28), EV000A4 (unused), PLAY01A hint, PLAY01B hint |  |
| 0x0704 | Holy land: Gupta goes for the beast (tested only) |  |  | EV000A3 (28), EV000A4 (unused), MAP28, MAP2B, PLAY01A hint, PLAY01B hint, EV000D7 (3C/7C) spawn +1 more |  |
| 0x0705 | Beast cave hint: Gupta urges the pact with the egg (PLAY01A/01B; set location not found) |  |  | PLAY01A hint, PLAY01B hint |  |
| 0x0706 | Holy land: late-game state (Garuga mourned; tested very often) |  |  | EV00084 (1C), EV00085 (unused), EV000A3 (28), EV000A4 (unused), EV000A9 (2A), EV000AA (unused), EV000AC (2B) +7 more |  |
| 0x0707 | Storyteller village: Madurai spent 300 years of spirit power for Pai | EV000A9 (2A), EV000AA (unused) |  | EV000A9 (2A), EV000AA (unused), PLAY01A hint, PLAY01B hint | マドゥライ様は３００年間少しづつ たくわえた霊力のすべてを 聖魔様のために使おうとしています‼ 鬼眼城の結界の動力源の番… |
| 0x0708 | Storyteller village: Madurai lost his power as a sorcerer | EV000A9 (2A), EV000AA (unused) |  | EV000A9 (2A), EV000AA (unused), PLAY01A hint, PLAY01B hint | マドゥライ様は 術者としての力を抜かれた身。 闇の大魔導師と呼ばれたベナレスが 无を封じるほどの力を秘めた壺を使って 張… |
| 0x0709 | Storyteller village: result store (temporary) | EV000A9 (2A), EV000AA (unused) |  | EV000A9 (2A), EV000AA (unused), PLAY01A hint, PLAY01B hint | マドゥライ様は 術者としての力を抜かれた身。 闇の大魔導師と呼ばれたベナレスが 无を封じるほどの力を秘めた壺を使って 張… |
| 0x070A | Holy land: the final battle is near (tested only) |  |  | EV00025 (05), EV000A9 (2A), EV000AA (unused), MAP2A, PLAY01A hint, PLAY01B hint |  |
| 0x070B | Have マドゥライの玉 (Madurai Orb, 0x004F) - set by the engine when obtained; used at the barrier shrines |  |  | EV000A3 (28), EV000A4 (unused), EV000A9 (2A), EV000AA (unused), EV000AC (2B), EV000AD (unused), PLAY01A hint +1 more |  |
| 0x070C | Barrier shrine 1: absorbed the first pot with Madurai's orb | EV000D9 (3D), EV000DA (unused) |  | EV000A9 (2A), EV000AA (unused), EV000D9 (3D), EV000DA (unused), MAP02, MAP3D, MAP69 +4 more | 八雲達は『マドゥライの玉』を 天高くかざした。 玉は一瞬、閃光を放ち、 『一の壺』の霊力を吸い取った‼ |
| 0x070D | Barrier shrine 2: absorbed the second pot | EV00110 (4E), EV00111 (unused) |  | EV00110 (4E), EV00111 (unused), MAP02, MAP4E, MAP69, MAP6A, MAP6B +2 more | 八雲達は『マドゥライの玉』を 天高くかざした。 玉は一瞬、閃光を放ち、 『二の壺』の霊力を吸い取った‼ |
| 0x070E | Barrier shrine 3: absorbed the third pot | EV00112 (4F), EV00113 (unused) |  | EV00112 (4F), EV00113 (unused), MAP02, MAP4F, MAP69, MAP6A, MAP6B +2 more | 八雲達は『マドゥライの玉』を 天高くかざした。 玉は一瞬、閃光を放ち、 『三の壺』の霊力を吸い取った‼ |
| 0x070F | Barrier shrine 4: absorbed the fourth pot | EV00114 (50), EV00115 (unused) |  | EV00114 (50), EV00115 (unused), MAP02, MAP50, MAP69, MAP6A, MAP6B +2 more | 八雲達は『マドゥライの玉』を 天高くかざした。 玉は一瞬、閃光を放ち、 『四の壺』の霊力を吸い取った‼ |
| 0x0710 | Barrier shrine 5: absorbed the fifth pot | EV00116 (51), EV00117 (unused) |  | EV00116 (51), EV00117 (unused), MAP02, MAP51, MAP69, MAP6A, MAP6B +2 more | 八雲達は『マドゥライの玉』を 天高くかざした。 玉は一瞬、閃光を放ち、 『五の壺』の霊力を吸い取った‼ |
| 0x0711 | Barrier shrine 6: absorbed the sixth pot | EV00118 (52), EV00119 (unused) |  | EV00118 (52), EV00119 (unused), MAP02, MAP52, MAP69, MAP6A, MAP6B +2 more | 八雲達は『マドゥライの玉』を 天高くかざした。 玉は一瞬、閃光を放ち、 『六の壺』の霊力を吸い取った‼ |
| 0x0712 | Holy land world map: all six barrier pots absorbed (set by the map script) | MAP02, MAP69, MAP6A, MAP6B |  | EV00004 (02/69/6A/6B), PLAY01A hint, PLAY01B hint |  |
| 0x0713 | Holy land world map: met the fourth Parvati's spirit ("welcome, fellow traveller") | EV00004 (02/69/6A/6B) |  | EV000A3 (28), EV000A4 (unused), EV000A9 (2A), EV000AA (unused), EV000AC (2B), EV000AD (unused), MAP02 +8 more | かなああパールバティー： うなようこそおいでくださいました 旅する同胞よ。 私は四代目パールバティーです。 しかし、お願… |
| 0x0714 | Kigan castle town: learned how to reach the king's tower (twin towers' crystals) | EV000A6 (29), EV000A7 (unused) |  | EV000A6 (29), EV000A7 (unused), EV000A9 (2A), EV000AA (unused), MAP29, MAP2B, MAP3E +5 more | ベナレス様以外の者が 新鬼眼城の王塔に上がるためには 三只眼にまつわる道具を持った上で 双子の塔、それぞれの最上階にある… |
| 0x0715 | Approach to Kigan castle: Benares appears ("the return of the Seima") | EV000DB (3E), EV000DC (3E), EV000DD (unused) |  | MAP3E, PLAY01A hint, PLAY01B hint, EV000DB (3E) spawn, EV000DC (3E) spawn, EV000DD (unused) spawn | うにベナレスね： よくここまで来たな。 聖魔の帰還といったところか。 しかし、 ここからさきは鬼眼王様が眠る場所、 おま… |
| 0x0716 | Approach to Kigan castle: Shunki tells of chasing Benares | EV000DC (3E), EV000DD (unused) |  | EV00030 (06), EV000A6 (29), EV000A7 (unused), EV000A9 (2A), EV000AA (unused), MAP29, MAP31 +7 more | うねあバ迅鬼： 私は仲間の仇を討つためにょ、 長いことベナレスを追い続けてきた。 「ベナレスを倒せる力さえ手に入れば、 … |
| 0x0717 | Crystal room: touched the first crystal | EV000DE (3F/7D), EV000DF (unused) |  | EV00025 (05), EV000DE (3F/7D), EV000DF (unused), PLAY01A hint, PLAY01B hint | 八雲が水晶に触れると 水晶は一瞬光り、その輝きを増した。 |
| 0x0718 | Crystal room: touched the second crystal | EV000DE (3F/7D), EV000DF (unused) |  | EV000DE (3F/7D), EV000DF (unused), PLAY01A hint, PLAY01B hint | 八雲が水晶に触れると 水晶は一瞬光り、その輝きを増した。 |
| 0x0719 | Crystal room: "Hey, Yakumo!" (companions arrive) | EV000DE (3F/7D), EV000DF (unused) |  | EV000A6 (29), EV000A7 (unused), EV000DE (3F/7D), EV000DF (unused), PLAY01A hint, PLAY01B hint, EV000DE (3F/7D) spawn +1 more | おい、八雲‼ |
| 0x071A | Crystal room: result store (temporary) | EV000DE (3F/7D), EV000DF (unused) |  | PLAY01A hint, PLAY01B hint, EV000E0 (40/7E) door cond, EV000E1 (unused) door cond, EV000E0 (40/7E) spawn, EV000E1 (unused) spawn | おい、八雲‼ |
| 0x071C | Kigan castle: Ling Ling will follow with Long's group | EV000E0 (40/7E), EV000E1 (unused) |  | EV00084 (1C), EV00085 (unused), MAP40, MAP7E, EV000E0 (40/7E), EV000E1 (unused), PLAY01A hint +3 more | 鈴鈴： 龍達と合流して後からいくわ。 だいじょうぶ、先にいって。 |
| 0x071D | Kigan castle: "damn, wait!" (chase) | EV000E0 (40/7E), EV000E1 (unused) |  | MAP40, MAP7E, EV000E0 (40/7E) spawn, EV000E1 (unused) spawn | 八雲： ちくしょう、待てっ‼ |
| 0x071E | Kigan castle: event flag | EV000E0 (40/7E), EV000E1 (unused) |  |  |  |
| 0x071F | Kigan castle: event flag (2) | EV000E0 (40/7E), EV000E1 (unused) |  | MAP40, MAP7E |  |
| 0x0720 | Ending: Long "good luck, Yakumo" | EV0012D (5D), EV0012E (unused) |  |  | うれラこ龍： 八雲、がんばれよ。 応援してるからな。 パイちゃんもな。 |
| 0x0722 | Barrier shrine 1: map script flag |  |  | MAP3D |  |
| 0x0723 | Barrier shrine 2: map script flag |  |  | MAP4E |  |
| 0x0724 | Barrier shrine 3: map script flag |  |  | MAP4F |  |
| 0x0725 | Barrier shrine 4: map script flag |  |  | MAP50 |  |
| 0x0726 | Barrier shrine 5: map script flag |  |  | MAP51 |  |
| 0x0727 | Barrier shrine 6: map script flag |  |  | MAP52 |  |

### 0x0900-0x09FF: Jobs 6, 7, 0

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0941 | Job 6: Mr Lao Ning asks about his granddaughter | EV0003E (86) |  | EV0003E (86), PLAY01D hint | 老大人： なに、妖撃社のかた？ おぉ¨よくおいでくださった¨¨。 私は老寧。この家の主です¨¨。 実は孫娘のことでご相談… |
| 0x0942 | Job 6: secretary explains Xiaomei (小梅) is possessed; got 老邸の鍵 (Old Mansion Key, 0x0064) | EV0003E (86) |  | EV0003E (86), MAP86, PLAY01D hint | 秘書： 老様は、このあいだ 娘さん夫婦を事故で失いまして¨¨。 小梅という孫にあたるおじょう様を 引きとったのです。 が… |
| 0x0943 | Job 6: advice - find what the possessed girl hates | EV0003E (86) |  | EV0003E (86), PLAY01D hint | へ？封印？霊に取り付かれた 女のコねぇ¨霊力が強けりゃ力づくで いけるんだが¨¨。 その取りつかれた女のコのキライな物を… |
| 0x0944 | Job 6: secretary says she hates spiders | EV0003E (86) |  | EV0003E (86), PLAY01D hint | 秘書： おじょう様のキライなものですか？ そうですねぇ¨たまねぎ、にんじん¨¨ あっ、そういえば、 特に「蜘蛛」は大キラ… |
| 0x0945 | Job 6: lock removed, seal broken | EV0003E (86) |  | MAP2C, MAP7F, PLAY01D hint | 鍵がはずれ、封印が解けた！！ |
| 0x0946 | Job 6 hint: an underground maze (wartime tunnels) (PLAY01D; set location not found) |  |  | PLAY01D hint |  |
| 0x0947 | Job 6: met Homura | EV00041 (87) |  | MAP2C, MAP7F, MAP86, MAP87, PLAY01D hint | 焔： ふぅ¨¨なんだ¨¨ 妖撃社か¨¨ 後からプロを呼ぶというから 誰が来るかと思えば¨¨。 まあいい。とりあえず急ぐぞ… |
| 0x0948 | Job 6: Soujaki (操邪鬼) fight | EV00041 (87) |  | EV0003E (86), EV00049 (89), MAP2C, MAP7F, MAP86, MAP87, PLAY01D hint | 操邪鬼： なんだキサマらは¨この娘を取り戻しに 来たな！俺はもっと遊びたいんだっ！ 闇の復活、全ては予定された事¨¨、 … |
| 0x0949 | Job 6: secretary thanks you (Homura left) | EV0003E (86) |  | EV0003E (86), PLAY01D hint | 秘書： ありがとうございました¨お礼は 妖撃社に振りこんでおきます。 焔？ああ¨舜青さんですか¨¨。 先ほど旅立たれまし… |
| 0x094A | Job 6: Mr Lao thanks you | EV0003E (86) |  | EV0003E (86), PLAY01D hint, EV00041 (87) door cond, EV0004C (8A) door cond, EV000AE (2C/7F) door cond, EV000AF (2C/7F) door cond, EV000B0 (2C/7F) door cond +4 more | 老大人： そうですか¨舜青は、 そんな事を¨¨。 妖撃社さんとは同じ職についている様子 今後もなにかありましたら、 よろ… |
| 0x094B | Job 6: seal lock removed (2) | EV0003E (86) |  | MAP87, EV0003E (86) door cond, EV00049 (89) door cond | 鍵がはずれ、封印が解けた！！ |
| 0x097F | Job 7: Meixing "so many of them" (Kowloon basement) | EV000B1 (2C/7F) |  | EV000B1 (2C/7F) | 美星： こうも数が多いと¨¨。 |
| 0x0980 | Job 7: Kowloon basement (tested only) |  |  | MAP2C, MAP7F |  |
| 0x0981 | Job 7: lady asks Meixing to find her puppy lost under Kowloon | EV00049 (89) |  | EV00049 (89), PLAY01E hint | 美星！大変なのよ！ あたしのかわいいパピイが 九龍城地下で行方不明なのぉ¨¨。 お願い¨¨。パピイを助け出して！ 美星：… |
| 0x0982 | Job 7: Kowloon dungeon event done | EV0004C (8A) |  | MAP8A, PLAY01E hint |  |
| 0x0983 | Job 7: Kowloon basement (tested only, 2) |  |  | MAP2C, MAP7F |  |
| 0x0984 | Job 7: heard Raiden went east with the cult leader | EV00016 (04), EV00043 (88) |  | MAP88, EV00016 (04), EV00041 (87) door cond, EV0004C (8A) door cond, EV000AE (2C/7F) door cond, EV000AF (2C/7F) door cond, EV000B0 (2C/7F) door cond +2 more | 雷電は 教祖様のお供として 一緒に東の国に行ったらしいよ。 なんかゲームみたいだね。 |
| 0x09C0 | Job 0: Kirigakure ninja 1 (tested only) |  |  | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  |
| 0x09C1 | Job 0: Kirigakure ninja 2 (tested only) |  |  | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  |
| 0x09C2 | Job 0: Kirigakure ninja 3 (tested only) |  |  | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  |
| 0x09C3 | Job 0: Kirigakure ninja 4 (tested only) |  |  | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  |
| 0x09C4 | Job 0: Kirigakure ninja 5 (tested only) |  |  | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  |
| 0x09C5 | Job 0: Kirigakure ninja 6 (tested only) |  |  | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  |
| 0x09C6 | Job 0: Kirigakure ninja 7 (tested only) |  |  | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  |
| 0x09C7 | Job 0: a Kirigakure ninja beaten (last: Red Lizard 紅とかげ - all seven beaten) | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused), PLAY01F hint | ぐふぅ¨¨見事¨¨。 この霧隠れ七人衆の一人、 紅とかげ様を倒すとはな¨¨。 これで霧隠れ七人衆は全滅だ。 だが我らのお… |
| 0x09C8 | Job 0: found the invisible key (見えない鍵) | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused) |  | EV00005 (80), EV00053 (unused) door cond, EV00057 (unused) door cond, EV0005B (unused) door cond, EV0005F (unused) door cond, EV00064 (unused) door cond | 『見えない鍵』を見つけた。 |
| 0x09C9 | Job 0: used the invisible key | EV00005 (80) |  | EV00005 (80) door cond | 『見えない鍵』を使った。 |

### 0x0A00-0x0AFF: Jobs 2, 4, 5, 1

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0A00 | Job 2: Ling Ling vows to get the treasure | EV00011 (81) |  |  | 鈴鈴： ふん！じょうだんじゃないわよ！ 呼ばれたからにはそのお宝、絶対に私が 手に入れてみせるわよ！ |
| 0x0A01 | Job 2: treasure-hunt scene 1 | EV00011 (81) |  | EV00011 (81) | 鈴鈴： ふん！じょうだんじゃないわよ！ 呼ばれたからにはそのお宝、絶対に私が 手に入れてみせるわよ！ |
| 0x0A02 | Job 2: Ling Ling "what a woman!" (Rinki) | EV00011 (81) |  | EV00011 (81), PLAY020 hint, EV00011 (81) spawn | 鈴鈴： なんて女！ あー、むかつく！ |
| 0x0A03 | Job 2: Ling Ling "idiot!" | EV00011 (81) |  | EV00011 (81), PLAY020 hint, EV00011 (81) spawn | 鈴鈴： バッカじゃないの！ |
| 0x0A04 | Job 2: Ling Ling "don't mess with me!" | EV00011 (81) |  | EV00011 (81), PLAY020 hint, EV00011 (81) spawn | 鈴鈴： ふん！ ざけんじゃないわよ‼ |
| 0x0A05 | A job item was obtained: set by the engine for 変な人形 (0x006F), 生命の紅水晶 (0x0070), ＧＧホワイト (0x0071), 古い日記 (0x0072), タムの写真 (0x0073); also by job 2 text (Ling Ling "what's this?") | EV00011 (81) |  | EV00011 (81), PLAY020 hint, EV00011 (81) spawn | 鈴鈴： 何これ？ |
| 0x0A40 | Job 4 (Macau murder): told not to trust two witnesses | EV00039 (84) |  | EV00039 (84), PLAY023 hint | 宿屋の２階の男と先生の事務所の下の 男の話は、信じちゃダメですよ。 あの二人は、ただいがみあっている だけなんですから。 |
| 0x0A41 | Job 4: examined the ransacked room (amateur crime) | EV00039 (84) |  | EV00039 (84) | かなり慌てていたのか 机の上のカップやあちこちに 何かをぶつけた跡がある！ 確かに素人の犯行に見える。 |
| 0x0A42 | Job 4: bar girl went out on an errand that night | EV00039 (84) |  | EV00039 (84) | 事件の会った日？そうねえ¨¨ ああ、あの日の夜中にお使いを マスターに頼まれて外に出たわ。 その時、何度か顔を見たことが… |
| 0x0A43 | Job 4: witness went to bed early | EV00039 (84) |  | EV00039 (84) | あの日は早く寝たんで事件の ことは、よく知らないな。 別に変わったこと¨¨ああ、そうそう。 事件とは関係ないかもしれない… |
| 0x0A44 | Job 4: saw a man run toward the item shop that night | EV00039 (84) |  | EV00039 (84) | あの先生、私見ちゃったんですよ！ 事件の日の夜遅く男の人が 道具屋のほうに走っていくのを¨¨。 お隣の居候に似てたような… |
| 0x0A45 | Job 4: reported the lodger above the item shop as suspect | EV00039 (84) |  | EV00039 (84) | 何か情報が得られましたか？ え、道具屋の２階の居候が怪しい？ そ、そうですか¨¨私は応援を呼ぶので先生は容疑者を探して下… |
| 0x0A46 | Job 4: the lodger denies the crime (search his bookcase) | EV00039 (84) |  | EV00039 (84), PLAY023 hint | 僕が犯人だって！そ、そんなバカな！ぼ、僕はただ¨¨！あっ！いや！ 僕じゃないんだ！僕じゃないんだよ！ 確かに僕は、美術品… |
| 0x0A47 | Job 4: lodger's room ransacked, hidden item stolen | EV00039 (84) |  | EV00039 (84), MAP84, PLAY023 hint | 部屋が、荒されている！ 何か隠していた形跡はあるが 本箱の奥には、何もない！ 何者かが盗んでいったようだ。 |
| 0x0A48 | Job 4: accused someone ("did you really do it?") |  |  | EV00039 (84), MAP84, PLAY023 hint |  |
| 0x0A49 | Job 4: "you're too kind" - warning about watchers | EV00039 (84) |  | EV00039 (84), PLAY023 hint | あなたは、人が良すぎるんですよ。 だから、背負わなくていい苦労を いつもしょっている。 今から言うヒントが分かれば、 南… |
| 0x0A4A | Job 4: found 古い日記 (Old Diary, 0x0072) | EV00039 (84) |  | EV00039 (84), PLAY023 hint | 古い日記を見つけた。 |
| 0x0A4B | Job 4: showed 古い日記 (Old Diary, 0x0072); the policeman recognised Long | EV00039 (84) |  | EV00039 (84), PLAY023 hint | 警官： あっ！思いだした！おまえは龍！ 龍： これに見覚えないか？ 警官： ないっ！力いっぱいないっ！ 龍： えーっ？う… |
| 0x0A4C | Job 4: Tam was the culprit; got タムの写真 (Photo of Tam, 0x0073) | EV00039 (84) |  | EV00039 (84), PLAY023 hint | やっぱり、タムが犯人だったのね。 彼は先生のことをにくんでるみたい だったから¨¨。 なぜ彼があなたをにくむのか、 理由… |
| 0x0A4D | Job 4: witness identified the man in タムの写真 (Photo of Tam, 0x0073) | EV00039 (84) |  | EV00039 (84), PLAY023 hint | 見てよ、やっと部屋をきれいに かたづけたんだ。 え？何この写真？¨¨。 あっ、こいつ、こいつだよ。 あの晩、会ったのは！… |
| 0x0A4F | Job 4: result store (Mr Wang talk) | EV00039 (84) |  | EV00039 (84), PLAY023 hint | 何者かが手荒に探した形跡があり 回りには美術品が散乱している。 |
| 0x0A50 | Job 4: bar girl's story heard | EV00039 (84) |  | EV00039 (84), MAP84, PLAY023 hint | 事件の会った日？そうねえ¨¨ ああ、あの日の夜中にお使いを マスターに頼まれて外に出たわ。 その時、何度か顔を見たことが… |
| 0x0A80 | Job 5 (Hyouma treasure): old king thanks Gupta for coming | EV0003B (85) |  | EV0003B (85), PLAY024 hint | 老王： おお、グプター、よくぞ来てくれた。 厚く礼を申す。 グプター： 私にそのような礼なぞ¨¨。 それより老王様、何か… |
| 0x0A81 | Job 5: palace guard welcomes Gupta home | EV0003B (85) |  | EV0003B (85) | おお、グプター様‼ お帰りなさいまし。 老王様もグプター様のお帰りを 首を長くしてお待ちしておいでです。 |
| 0x0A82 | Job 5: Enak - ask the young minister Wooley about the treasure | EV0003B (85) |  | EV0003B (85), PLAY024 hint | エナク： もし、秘宝が宮殿外に持ち出された とするなら、 若大臣のウーリーに 話を聞くのが良かろう。 ガルガ様が実権を握… |
| 0x0A83 | Job 5: Wooley's confession about Garuga | EV0003B (85) |  | EV0003B (85), PLAY024 hint | ウーリー： はあ、そのことでございますか。 大変、申し上げにくいのでございますが ガルガ様は貿易商と組み、不正な取引で大… |
| 0x0A84 | Job 5: old king: it was Garuga's doing | EV0003B (85) |  | EV0003B (85) | 老王： なに、やはりガルガの 仕業であったか？ どこまで一族を裏切れば 気が済むのか‼ うっ、ごほっ、ごほっ¨。 グプタ… |
| 0x0A85 | Job 5: Enak: servant Oldek acts strangely | EV0003B (85) |  | EV0003B (85) | エナク： 使用人のうちであやしい者？ そういえばオルデックは最近、なにやら妙にそわそわしておったようじゃが。 |
| 0x0A86 | Job 5: Oldek apologises | EV0003B (85) |  | EV0003B (85) | オルデック： わっ、グプター様、申し訳ありません。悪気はなかったんです。 お、お許しを¨¨。 グプター： もう、よい。そ… |
| 0x0A87 | Job 5: Gupta meets Esui (Oldek's gift) | EV0003B (85) |  | EV0003B (85), MAP85, PLAY024 hint | グプター： お前がエスイか？ エスイ： そうよ、何か御用？ グプター： わが宮の使用人オルデックから ネックレスを受け取… |
| 0x0A88 | Job 5: Enak and Almaric scene | EV0003B (85) |  | EV0003B (85), PLAY024 hint | エナク： おお、アルマリック、 ちょうど良いところに。 実は、ガルガ様についておった 使用人のメサが持ち場を離れ、 どこ… |
| 0x0A89 | Job 5: Mesa ran down the stairs | EV0003B (85) |  | EV0003B (85), MAP85 | メサならひどく急いで階段を 降りていったようですが、いったい なにが、あったんでしょうかね？ |
| 0x0A8A | Job 5: Mesa found | EV0003B (85) |  | EV0003B (85), MAP85, PLAY024 hint | メサがこちらに？ いえ、見かけませんでした。 恐らく、まだ宮殿内にいるのでは？ |
| 0x0A8B | Job 5: Mesa confesses (trade on Garuga's orders) | EV0003B (85) |  | EV0003B (85), PLAY024 hint | メサ： も、申し訳ございません‼ 私はただ、ガルガ様の御命令のままに 商人との取引を行ったのでございます。 しかし、いく… |
| 0x0A8C | Job 5: treasure recovered (immortal mother's secret) | EV0003B (85) |  | EV0003B (85), MAP85, PLAY024 hint | 老王： おおっ、グプター これこそは我ら憑魔が秘宝、 王家の秘伝、不死となった母体の胎内で胎児を仮死状態にする秘儀のため… |
| 0x0A8D | Job 5: visit the grave before leaving | EV0003B (85) |  | EV0003B (85) | もう、お行きになられるか。 お戻りになられる前に、ぜひお参りを。 |
| 0x0A8E | Job 5: Gupta prayed at the grave, got 大地の衣 (Robe of the Earth, 0x105B) | EV0003B (85) |  | EV0003B (85) | グプターは墓前で祈りを捧げた。 |
| 0x0A8F | Job 5: Gupta got 生命の紅水晶 (Crimson Crystal of Life, 0x0070) | EV0003B (85) |  | EV0003B (85), MAP85, PLAY024 hint | グプターは生命の紅水晶を手にいれた。 |
| 0x0AC0 | Job 1: shy man thrilled you talked to him | EV00031 (83) | EV00031 (83) |  | わっ¨¨！ぼぼくに話しかけてんの？ うわわあ¨¨ううれしいっす¨¨。 |
| 0x0AC1 | Job 1: (cleared on retreat) |  | EV00031 (83) |  |  |
| 0x0AC2 | Job 1: (cleared on retreat) 2 |  | EV00031 (83) |  |  |
| 0x0AC3 | Job 1: baby rescued 1 ("thank you, bye-bye") | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AC4 | Job 1: baby rescued 2 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AC5 | Job 1: baby rescued 3 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AC6 | Job 1: baby rescued 4 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AC7 | Job 1: babies rescued (group A) | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn | どうもありまとー！ バイバイってば！ |
| 0x0AC8 | Job 1: baby rescued 5 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AC9 | Job 1: baby rescued 6 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0ACA | Job 1: baby rescued 7 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0ACB | Job 1: baby rescued 8 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0ACC | Job 1: babies rescued (group B) | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn | どうもありまとー！ バイバイってば！ |
| 0x0ACD | Job 1: baby "babu!" | EV00031 (83) | EV00031 (83) | EV00031 (83) | ばぶー！ |
| 0x0ACE | Job 1: (cleared on retreat) 3 |  | EV00031 (83) |  |  |
| 0x0ACF | Job 1: event done | EV00031 (83) | EV00031 (83) | MAP83, EV00031 (83) spawn | どうもありまとー！ バイバイってば！ |
| 0x0AD0 | Job 1: (tested by map script) |  | EV00031 (83) | MAP83, PLAY022 hint |  |
| 0x0AD1 | Job 1: (cleared on retreat) 4 |  | EV00031 (83) |  |  |
| 0x0AD2 | Job 1: baby rescued 9 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AD3 | Job 1: baby rescued 10 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AD4 | Job 1: baby rescued 11 | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn |  |
| 0x0AD5 | Job 1: Jake "a mountain full of traps - my kind of job" | EV00031 (83) | EV00031 (83) | EV00031 (83), EV00031 (83) spawn | ジェイク： さまざまな仕掛けのある山か。 まさに俺にうってつけの仕事だな。 しかし妖撃社からいい情報をもらった もんだぜ… |
| 0x0AD8 | Job 1: baby boss ("eat my punch!") | EV00031 (83) |  | EV00031 (83) |  |

### 0x0B00-0x0BFF: Job 3

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x0B00 | Job 3: Ishiken said "Mother" - one prayer left | EV00026 (82) |  | MAP82, PLAY021 hint | ガルルルル¨¨¨ |
| 0x0B01 | Job 3: Jianjian explains her son Ishiken (石拳) | EV00026 (82) |  | EV00026 (82), PLAY021 hint | 簡簡： 妖撃社の方ですね、遠い所をありがとう ございます。 奥にいるのが私の息子、石拳です。 見ての通り、獣のような姿に… |
| 0x0B02 | Job 3: Pai's prayer 1 (hundred-times shrine visit) | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： ¨¨¨どうか、イシケンが 普通の人にもどれますように¨¨¨。 |
| 0x0B03 | Job 3: 8 prayers left | EV00026 (82) |  | EV00026 (82), PLAY021 hint | 簡簡： 本当にありがとうございます。 お参りは、あと、８回です。 どうかよろしくおねがいします。 |
| 0x0B04 | Job 3: Pai's prayer 2 | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： どうか、イシケンが普通の人に もどれますように¨¨¨ ナンマンダブナンマンダブ¨¨¨。 |
| 0x0B05 | Job 3: 7 prayers left | EV00026 (82) |  | EV00026 (82) | 簡簡： ありがとうございます。 お参りは、あと、７回です。 イシケンも喜ぶことと思います。 |
| 0x0B06 | Job 3: Pai's prayer 3 | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： イシケン¨¨¨¨ 早くよくなって¨¨¨ ナンマンダブナンマンダブ¨¨¨。 |
| 0x0B07 | Job 3: 6 prayers left | EV00026 (82) |  | EV00026 (82) | 簡簡： お参りは、あと、６回です。 すみません、 私がこんな体でなければ¨¨¨。 |
| 0x0B08 | Job 3: Pai's prayer 4 | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： イシケン¨¨¨¨ 早くよくなってね¨¨¨ ふー、パイはつかれたよ。 |
| 0x0B09 | Job 3: 5 prayers left | EV00026 (82) |  | EV00026 (82) | 簡簡： 申し訳ありません、 お参りは、あと、５回です。 本当に申し訳ありません¨¨¨。 |
| 0x0B0A | Job 3: Pai's prayer 5 | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： イシケンが早く普通の生活を おくることができますように¨¨¨。 |
| 0x0B0B | Job 3: 4 prayers left | EV00026 (82) |  | EV00026 (82) | 簡簡： ああ、ありがとうございます。 お参りは、あと、４回です。 どうか私たち母子を助けて下さい。 |
| 0x0B0C | Job 3: Pai's prayer 6 | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： 神様、仏様！ どうか、どうか、イシケンを！ |
| 0x0B0D | Job 3: Ishiken smiled - prayers left | EV00026 (82) |  | EV00026 (82) | 簡簡： 先ほど石拳が少し笑ったような顔を、 なんだか希望がわいてきました。 お参りは、あと、３回です。 |
| 0x0B0E | Job 3: Pai's prayer 7 | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： ¨¨¨イシケンが 普通の人に戻れますように¨¨¨ どうか、イシケンを¨¨¨。 |
| 0x0B0F | Job 3: Ishiken steps lightly | EV00026 (82) |  | EV00026 (82) | 簡簡： 先ほど石拳が軽やかにステップを¨¨¨ 少しづつ人らしくなっているようです。 お参りは、あと、２回です。 |
| 0x0B10 | Job 3: Pai's prayer 8 | EV00026 (82) |  | EV00026 (82), PLAY021 hint | パイ： パイはつかれたよー どうかイシケンが¨¨¨ ムニャムニャ¨¨¨ |
| 0x0B11 | Job 3: one prayer left | EV00026 (82) |  | EV00026 (82) | 簡簡： 先ほど石拳が「母さん」って言った ような¨¨¨お参りは、あと１回です。ああ！あなた様は生き神様です‼ |
| 0x0B12 | Job 3: Pai's last prayer | EV00026 (82) |  | EV00026 (82), PLAY021 hint, EV00026 (82) spawn | パイ： どうか、イシケンが普通の人に もどれますように¨¨¨ これで、終わりかな？ |

### 0x1000-0x11FF: Engine

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x1080 | Macau dog race: ticket valid (lost when leaving the track) | EV0003A (08) | EV0003A (08) | EV0003A (08) spawn | ドッグレース場の外へ出てしまうと、 買った犬券は無効になってしまう。 気をつけることだな。 後、一度に開かれるレースは２… |
| 0x1081 | Macau dog race: race state (map script) | MAP08 | MAP07, MAP08 | MAP08 |  |
| 0x1082 | Macau dog race: tipster talked | EV0003A (08) | EV0003A (08) | EV0003A (08) spawn |  |
| 0x1083 | Macau dog race: ticket bought (1) |  | EV0003A (08) | MAP08 |  |
| 0x1084 | Macau dog race: ticket bought (2) | EV0003A (08) | EV0003A (08) | MAP08 | どの犬券をおもとめですか？ |
| 0x1085 | Macau dog race: ticket bought (3) |  | EV0003A (08) | MAP08 |  |
| 0x1086 | Macau dog race: at the ticket counter | EV0003A (08) | MAP07, MAP08 | EV0003A (08) spawn | いらっしゃいませ、 ここは、犬券売り場です。 次のレースは、 ワールドジーピーカップ、 現代の名レース犬が、一流のスピー… |
| 0x1087 | Macau dog race: prize waiting (inventory full) | EV0003A (08) | EV0003A (08), MAP08 |  | と思ったら、賞品が持てないのね。 賞品を持てるようにしてきてね。 |
| 0x10C0 | Engine: cutscene mode (no encounters or tile triggers while set) | EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B), EV00005 (80), EV0000C (03), EV00011 (81), EV00012 (04), EV00019 (05) +85 more | EV00000 (00/5F/60/61/62/63), EV00003 (02/69/6A/6B), EV00004 (02/69/6A/6B), EV00005 (80), EV0000C (03), EV00011 (81), EV00012 (04) +86 more | MAP00, MAP5F, MAP60, MAP61, MAP62, MAP63, MAP83 +43 more | ジェイク： とうとうここまで来ちまった。 しかし、ずいぶんとさびれた場所だな。 パイ： パイ、すごくなつかしい気がするよ… |
| 0x10C1 | Engine/temporary: event flag (dog race prize, Jusendou, Jukki) | EV0003A (08), EV000C1 (32/74), EV000D2 (39), EV000D3 (unused) | EV00039 (84), EV0003A (08), EV000C1 (32/74), EV000D2 (39), EV000D3 (unused) | MAP32, MAP74, MAP84, EV0003A (08) spawn, EV000C1 (32/74) spawn, EV000D2 (39) spawn, EV000D3 (unused) spawn | ドッグレース協会からの賞品です。 八雲は「多福扇」をもらった。 |
| 0x10C2 | Engine/temporary: event flag (job 4, Jusendou) | EV00039 (84), EV000C1 (32/74) | EV00039 (84), EV000C1 (32/74) | MAP32, MAP74, MAP84 | 宿屋の２階にいる奴、怪しかったろ？ やっぱあいつが犯人だよきっと！ |
| 0x10C3 | Engine/temporary: event flag (Jusendou) | EV000C1 (32/74) | EV000C1 (32/74) | EV000C1 (32/74) spawn |  |
| 0x10C4 | Engine/temporary: event flag (Jusendou) | EV000C1 (32/74) | EV000C1 (32/74) | EV000C1 (32/74) spawn |  |
| 0x10C8 | Engine: scene finished, continue (used by endings) | EV000A0 (26), EV000FD (48), EV0012D (5D), EV0012E (unused) |  | PRG 0x76E8 |  |
| 0x10D0 | Engine: palette animation on | EV00011 (81), EV000C1 (32/74) | EV000C1 (32/74), MAP05 |  | 燐鬼： は、はなしなさいって！ ちょと！だ、誰かー、ひー！ 鈴鈴： おそるべし、燐鬼¨¨¨ あんたとはどこかでまた会えそ… |

### 0x1200-0x12FF: Technique teachers, misc

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x1200 | Have 壊れた杖 (Broken Staff, 0x0043) - set by the engine when obtained; deliver it to the old man of Mt Tougen |  |  | EV00056 (10), MAP0F, MAP2F, MAP76 |  |
| 0x1201 | Old man's village: met the old man of Mt Tougen (tested only) |  |  | EV00056 (10), MAP0F, MAP2F, MAP76 |  |
| 0x1202 | Approach to Kigan castle: (tested only) |  |  | MAP3E |  |
| 0x1203 | Approach to Kigan castle: (tested only, 2) |  |  | MAP3E |  |
| 0x1204 | Changsha: stayed at the inn (PRG: the inn guide walks you; cleared when the walk ends) | EV0004D (0E), EV0004E (0E), EV0004F (0E) | PRG 0xC6D8 | PRG 0xC50A, EV0004D (0E) spawn, EV0004E (0E) spawn, EV0004F (0E) spawn | では、ごゆっくり。 |
| 0x1205 | Changsha inn: spawn condition (never set by any script) |  |  | EV0004D (0E) spawn, EV0004E (0E) spawn, EV0004F (0E) spawn |  |
| 0x1207 | Old master: offered Meixing a women's technique | EV000EE (42), EV000EF (42), EV000F0 (unused) |  | EV000EE (42), EV000EF (42), EV000F0 (unused) | そこの娘さん、わしが極めた体術を 覚えてみる気はないか？ 実は、この術は女性用の術なのじゃ。 わが娘のために開発した術な… |
| 0x1208 | Old master: taught Meixing the technique | EV000EE (42), EV000EF (42), EV000F0 (unused) |  | EV000EE (42), EV000EF (42), EV000F0 (unused) | よし、では術を授けよう。 ¨¨¨¨¨¨ ¨¨¨¨¨¨ かぁぁぁぁぁぁぁぁぁぁぁぁーっ‼ 美星は『扇風脚』を会得した‼ |
| 0x1209 | Fist master (拳術): asks the woman with glasses her name | EV0010D (4D), EV0010E (4D), EV0010F (unused) |  | EV0010D (4D), EV0010E (4D), EV0010F (unused) | そこの女性、名はなんと申す？ いや、ピンクの服を着とる子じゃなく、 眼鏡をかけとる方の娘さんじゃ。 なに、鈴鈴とな？ええ… |
| 0x120A | Fist master: long talk refused / technique taught | EV0010D (4D), EV0010E (4D), EV0010F (unused) |  | EV0010D (4D), EV0010E (4D), EV0010F (unused) | ううむ、わしの話は聞けぬというのか。 確かに一度、わしの話を聞きはじめれば 十日くらいは余裕でかかってしまうが。 おぬし… |
| 0x1240 | Martial master: who could use his technique | EV0010A (4C), EV0010B (4C), EV0010C (unused) |  | EV0010A (4C), EV0010B (4C), EV0010C (unused), MAP49 | 何、強くなるための術が欲しい？ うーむ¨¨¨¨見たところ、わしの術を 使えそうなのは、美星。おぬしじゃな。 よかろう。 … |
| 0x1241 | Have 奥義の巻物 (Secret-Art Scroll, 0x003A) - set by the engine when obtained |  |  |  |  |
| 0x1242 | Martial master: took 奥義の巻物 (Secret-Art Scroll, 0x003A), taught Meixing his secret technique | EV0010A (4C), EV0010B (4C), EV0010C (unused) |  | EV0010A (4C), EV0010B (4C), EV0010C (unused) | おお、よくやった‼ それでは美星、おぬしにわしの奥義、 しかと、さずけよう。 美星は『鳴動脚』を 身につけた‼ |

### 0x1300-0x13FF: Temporary, Maten scroll pieces, job results

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x1300 | Temporary: set when a menu choice is confirmed (PRG 0x21334), cleared on every map load | EV00005 (80), EV00053 (unused), EV00057 (unused), EV0005B (unused), EV0005F (unused), EV00064 (unused), PRG 0x21334 | PRG 0x74DE |  | 妖魔は去り、町に平和が戻った。 町の人は鼻から大量出血していた ハーンを介抱し、感謝した。 そしてハーンはお礼として ３… |
| 0x1301 | Job 2: Rinki scene ("let go of me!"); 変な人形 (Strange Doll, 0x006F) taken | EV00011 (81) |  | EV00011 (81) spawn | 燐鬼： は、はなしなさいって！ ちょと！だ、誰かー、ひー！ 鈴鈴： おそるべし、燐鬼¨¨¨ あんたとはどこかでまた会えそ… |
| 0x1320 | Maten scroll counter: the whole byte of 0x1320-0x1327 ($BE124) counts burned pieces not yet traded; +1 per piece, the hermit Ryo Seisen (EV000B6) subtracts the cost of each reward | EV00000 (00/5F/60/61/62/63), EV00002 (01/64/65/66/67/68), EV00051 (0F), EV00052 (0F), EV0005C (12), EV0005D (12), EV0005E (12) +41 more |  | EV00000 (00/5F/60/61/62/63), EV00002 (01/64/65/66/67/68), EV00051 (0F), EV00052 (0F), EV0005C (12), EV0005D (12), EV0005E (12) +41 more | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x132F | Nanning: once-only flag; also set by the PRG when $BFDB0 is 0x18 | PRG 0x1746E |  | EV00047 (0C) |  |
| 0x1330 | Character met: Sati (bit 8 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV000AB (2B) |  |  | サティ： あなたの額の文字¨¨ 私と同じ¨¨‼ 私、思いだしたわ‼ 私は无で、私の命を食べて无にした 三只眼の小竜を探し… |
| 0x1331 | Character met: Homura (bit 9 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV00059 (11) |  |  |  |
| 0x1332 | Character met: unused bit 10 of the $BE126 member word |  |  |  |  |
| 0x1333 | Character met: unused bit 11 of the $BE126 member word |  |  |  |  |
| 0x1334 | Character met: unused bit 12 of the $BE126 member word |  |  |  |  |
| 0x1335 | Character met: unused bit 13 of the $BE126 member word |  |  |  |  |
| 0x1336 | Character met: unused bit 14 of the $BE126 member word |  |  |  |  |
| 0x1337 | Character met: unused bit 15 of the $BE126 member word |  |  |  |  |
| 0x1338 | Character met: Yakumo (bit 0 of the $BE126 member word, set at new game; read by the party-name list at RAM 0x21714) |  |  |  |  |
| 0x1339 | Character met: Pai (bit 1 of the $BE126 member word, set at new game; read by the party-name list at RAM 0x21714) |  |  |  |  |
| 0x133A | Character met: Ling Ling (bit 2 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV00017 (05) |  |  | 鈴鈴： ありがとう。 じゃ、行くわよ。 鈴鈴が仲間に加わった‼ |
| 0x133B | Character met: Meixing (bit 3 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV00033 (07) |  |  |  |
| 0x133C | Character met: Long (bit 4 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV00042 (0B) |  |  |  |
| 0x133D | Character met: Haan (bit 5 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV00047 (0C) |  |  | ハーン： ん？ おまえが妖撃社のハンターか？ 无？？？？ 八雲： ああ¨¨そうだけど、 鈴鈴さんの知り合いって¨¨ かき… |
| 0x133E | Character met: Gupta (bit 6 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV00086 (1D), EV00087 (1D), EV00088 (unused) |  |  | グプター： 礼を言うぞ、不死人のボーヤ。 八雲： グプター‼ パイはどこへ行ったんだ!? グプター： 三只眼の娘は、ガル… |
| 0x133F | Character met: Jake (bit 7 of the $BE126 member word, set by the joining scene; read by the party-name list at RAM 0x21714) | EV000D0 (38), EV000D1 (unused) |  |  |  |
| 0x1340 | Maten scroll piece 1 (魔天三十二禍図, Diagram of the 32 Calamities of the Demon Heavens, 0x0041) found and burned (China world map) | EV00000 (00/5F/60/61/62/63) |  | EV00000 (00/5F/60/61/62/63) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1341 | Maten scroll piece 2 (China world map) | EV00000 (00/5F/60/61/62/63) |  | EV00000 (00/5F/60/61/62/63) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1342 | Maten scroll piece 3 (Western world map) | EV00002 (01/64/65/66/67/68), EV00127 (5B/6C/6D/6E/6F/70) |  | EV00002 (01/64/65/66/67/68), EV00127 (5B/6C/6D/6E/6F/70) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1343 | Maten scroll piece 4 (Western world map) | EV00002 (01/64/65/66/67/68), EV00127 (5B/6C/6D/6E/6F/70) |  | EV00002 (01/64/65/66/67/68), EV00127 (5B/6C/6D/6E/6F/70) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1344 | Maten scroll piece 5 (Western world map) | EV00002 (01/64/65/66/67/68), EV00127 (5B/6C/6D/6E/6F/70) |  | EV00002 (01/64/65/66/67/68), EV00127 (5B/6C/6D/6E/6F/70) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1345 | Maten scroll piece 6 (Western world map / storyteller village) | EV00002 (01/64/65/66/67/68), EV000A8 (2A), EV000A9 (2A), EV000AA (unused), EV00127 (5B/6C/6D/6E/6F/70) |  | EV00002 (01/64/65/66/67/68), EV000A8 (2A), EV000A9 (2A), EV000AA (unused), EV00127 (5B/6C/6D/6E/6F/70) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1346 | Maten scroll piece 7 (Western world map / beast cave) | EV00002 (01/64/65/66/67/68), EV000D7 (3C/7C), EV000D8 (unused), EV00127 (5B/6C/6D/6E/6F/70) |  | EV00002 (01/64/65/66/67/68), EV000D7 (3C/7C), EV000D8 (unused), EV00127 (5B/6C/6D/6E/6F/70) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1347 | Maten scroll piece 8 (old man's village) | EV00051 (0F), EV00052 (0F) |  | EV00051 (0F), EV00052 (0F) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1348 | Maten scroll piece 9 (rockfall road) | EV0005C (12), EV0005D (12), EV0005E (12) |  | EV0005C (12), EV0005D (12), EV0005E (12) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1349 | Maten scroll piece 10 (Vienu) | EV0007A (1A), EV0007B (1A), EV0007C (unused) |  | EV0007A (1A), EV0007B (1A), EV0007C (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x134A | Maten scroll piece 11 (dungeon after the great temple) | EV0009F (25) |  | EV0009F (25) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x134B | Maten scroll piece 12 (dungeon after the great temple) | EV0009F (25) |  | EV0009F (25) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x134C | Maten scroll piece 13 (dungeon after the great temple) | EV0009F (25) |  | EV0009F (25) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x134D | Maten scroll piece 14 (dungeon after the great temple) | EV0009F (25) |  | EV0009F (25) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x134E | Maten scroll piece 15 (Kunlun entrance) | EV000B7 (2F/76), EV000B8 (2F/76) |  | EV000B7 (2F/76), EV000B8 (2F/76) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x134F | Maten scroll piece 16 (Kunlun entrance) | EV000B7 (2F/76), EV000B8 (2F/76) |  | EV000B7 (2F/76), EV000B8 (2F/76) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1350 | Maten scroll piece 17 (Kunlun entrance) | EV000B7 (2F/76), EV000B8 (2F/76) |  | EV000B7 (2F/76), EV000B8 (2F/76) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1351 | Maten scroll piece 18 (Longmen Grottoes) | EV000BA (30/77), EV000BB (30/77), EV000BC (30/77), EV000BD (unused) |  | EV000BA (30/77), EV000BB (30/77), EV000BC (30/77), EV000BD (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1352 | Maten scroll piece 19 (Longmen Grottoes) | EV000BA (30/77), EV000BB (30/77), EV000BC (30/77), EV000BD (unused) |  | EV000BA (30/77), EV000BB (30/77), EV000BC (30/77), EV000BD (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1353 | Maten scroll piece 20 (Longmen Grottoes) | EV000BA (30/77), EV000BB (30/77), EV000BC (30/77), EV000BD (unused) |  | EV000BA (30/77), EV000BB (30/77), EV000BC (30/77), EV000BD (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1354 | Maten scroll piece 21 (Sanjiyan town / Jusendou) | EV000A2 (28), EV000A3 (28), EV000A4 (unused), EV000C1 (32/74), EV000C2 (32/74), EV000C3 (unused) |  | EV000A2 (28), EV000A3 (28), EV000A4 (unused), EV000C1 (32/74), EV000C2 (32/74), EV000C3 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1355 | Maten scroll piece 22 (holy land village / Jusendou) | EV000AB (2B), EV000AC (2B), EV000AD (unused), EV000C1 (32/74), EV000C2 (32/74), EV000C3 (unused) |  | EV000AB (2B), EV000AC (2B), EV000AD (unused), EV000C1 (32/74), EV000C2 (32/74), EV000C3 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1356 | Maten scroll piece 23 (Hakumarou camp) | EV000C8 (35), EV000C9 (unused) |  | EV000C8 (35), EV000C9 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1357 | Maten scroll piece 24 (Hakumarou camp) | EV000C8 (35), EV000C9 (unused) |  | EV000C8 (35), EV000C9 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1358 | Maten scroll piece 25 (Sati and Shouryuu) | EV0012F (5E), EV00130 (unused), EV00131 (unused), EV00132 (unused) |  | EV0012F (5E), EV00130 (unused), EV00131 (unused), EV00132 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1359 | Maten scroll piece 26 (Sati and Shouryuu) | EV0012F (5E), EV00130 (unused), EV00131 (unused), EV00132 (unused) |  | EV0012F (5E), EV00130 (unused), EV00131 (unused), EV00132 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x135A | Maten scroll piece 27 (Jukki) | EV000D0 (38), EV000D1 (unused) |  | EV000D0 (38), EV000D1 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x135B | Maten scroll piece 28 (Jukki 2) | EV000D2 (39), EV000D3 (unused) |  | EV000D2 (39), EV000D3 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x135C | Maten scroll piece 29 (dungeon MAP4A) | EV00102 (4A), EV00103 (unused), EV00104 (unused) |  | EV00102 (4A), EV00103 (unused), EV00104 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x135D | Maten scroll piece 30 (Kunlun path) | EV000D4 (3A/79/7A), EV000D5 (unused) |  | EV000D4 (3A/79/7A), EV000D5 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x135E | Maten scroll piece 31 (Kunlun path) | EV000D4 (3A/79/7A), EV000D5 (unused) |  | EV000D4 (3A/79/7A), EV000D5 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x135F | Maten scroll piece 32 (Kunlun path) | EV000D4 (3A/79/7A), EV000D5 (unused) |  | EV000D4 (3A/79/7A), EV000D5 (unused) | なんと！ 魔天三十二禍図を見つけた！ [player]は魔天三十二禍図 のうちの１枚を燃やした！ |
| 0x1370 | Job 0 succeeded (cleared when the job fails) |  | EV00005 (80) |  |  |
| 0x1371 | Job 1 succeeded |  | EV00031 (83) |  |  |
| 0x1372 | Job 2 succeeded | EV00011 (81) | EV00011 (81) |  | こうして、金に目のくらんだ者同士の 対決にも一応の決着がつき、燐鬼は 金大小なる人物と共に姿を消した。 しかし、鈴鈴の魂… |
| 0x1373 | Job 3 succeeded | EV00026 (82) | EV00026 (82) |  | こうして、パイの捨て身の人助けは 空振りに終わったようでしたが、決してそれだけではなかったはずです。 簡簡さんや石拳には… |
| 0x1374 | Job 4 succeeded |  | EV00039 (84) |  |  |
| 0x1375 | Job 5 succeeded | EV0003B (85) | EV0003B (85) | EV0003B (85) door cond |  |
| 0x1376 | Job 6 succeeded |  | EV0003E (86) |  |  |
| 0x1377 | Job 7 succeeded | EV00043 (88) | EV00049 (89), EV0004C (8A) |  | 焔と美星¨¨このカップルがこの後 どうなったのか、知る者はいない。 はずかしがり屋さんの焔が、 口封じのため目撃者をこと… |
| 0x13F0 | Airport: flight destination chosen (engine, $BE13E) | EV000E2 (41), EV000E3 (41), EV000E4 (41), EV000E5 (41), EV000E6 (41), EV000E7 (41), EV000E8 (41) +1 more |  | EV000E2 (41) door cond, EV000E3 (41) door cond, EV000E4 (41) door cond, EV000E5 (41) door cond, EV000E6 (41) door cond, EV000E7 (41) door cond, EV000E8 (41) door cond +5 more | いらっしゃいませ！ 少々お待ちください¨¨¨¨¨¨¨¨¨ はい、妖撃社の李鈴鈴様から、うけた まわっております。藤井八雲… |
| 0x13F8 | Airport: chosen flight option (engine, $BE13F bit 0) | EV000E2 (41), EV000E3 (41), EV000E4 (41), EV000E5 (41), EV000E6 (41), EV000E7 (41), EV000E8 (41) +1 more |  |  | いらっしゃいませ！ 少々お待ちください¨¨¨¨¨¨¨¨¨ はい、妖撃社の李鈴鈴様から、うけた まわっております。藤井八雲… |

### 0x1400-0x14FF: Engine

| Flag | Description | Set in | Cleared in | Tested in | Example |
|---|---|---|---|---|---|
| 0x1440 | Engine: last Yes/No answer was No ($BE148) |  |  | EV00006 (03), EV00007 (03), EV0000A (03), EV0000C (03), EV0000D (03), EV0000E (03), EV0000F (03) +93 more |  |
| 0x1450 | Engine: bit 0 of $BFBA0 (value 1-4 set on map entry; meaning unclear) |  |  | EV00006 (03), EV00007 (03), EV00008 (03), EV00009 (03), EV0000A (03), EV0000B (03), EV0000C (03) +13 more |  |
| 0x14F0 | Engine: job chosen in the Yougekisha job menu (while set, re-entering the field puts you back at Yougekisha) | PRG 0x2676E | PRG 0x267F8 | PRG 0x7924, PRG 0x15C28, PRG 0x17572, PRG 0x17FC8 |  |
| 0x14F1 | On a Yougekisha job (set by every job map MAP80-8A) | MAP80, MAP81, MAP82, MAP83, MAP84, MAP85, MAP86 +4 more | PRG 0x26778, PRG 0x26802 | MAP80, MAP83, MAP84, MAP85, MAP86, PRG 0x7600, PRG 0x7802 |  |
| 0x14F2 | Current job succeeded (cleared when a job fails or restarts) | EV00011 (81), EV00026 (82), EV0003B (85), EV00043 (88) | EV00005 (80), EV00011 (81), EV00026 (82), EV00031 (83), EV00039 (84), EV0003B (85), EV0003E (86) +4 more | PRG 0x267E0, PRG 0x26904, EV00039 (84) door cond | こうして、金に目のくらんだ者同士の 対決にも一応の決着がつき、燐鬼は 金大小なる人物と共に姿を消した。 しかし、鈴鈴の魂… |

## Unused flag numbers

No script, hint script, spawn record, door condition, MAP exit, item record, story table or PRG routine refers to these numbers (gaps of up to 64 between used flags). Most are spare numbers at the end of an area's block; single gaps such as 0x0005 or 0x0111 were probably used by cut content. 0x1321-0x1327, 0x13F1-0x13F7 and 0x1441-0x1447 are not free: they are the other bits of bytes used as a whole (the Maten scroll counter, the airport menu byte and the Yes/No answer byte).

0x0005 0x0008 0x000A-0x000B 0x000D 0x0011 0x0013 0x0016-0x0017 0x0111 0x011C-0x011D 0x011F-0x0127 0x012A-0x012E 0x0130-0x013A 0x013C-0x013F 0x0158-0x015F 0x0161-0x017A 0x017D-0x017F 0x01A4-0x01A7 0x01A9-0x01B5 0x01B7-0x01BE 0x01DE-0x01F8 0x01FA-0x01FF 0x0208-0x020D 0x0210-0x0212 0x028C 0x028E 0x0290-0x02BF 0x02D6 0x02D8 0x02E0-0x02E1 0x02F1-0x02F2 0x02F7-0x02F8 0x033D-0x033F 0x042F 0x048D-0x04BF 0x04C5 0x04C8 0x04CC-0x04FF 0x0536-0x053C 0x0593 0x0596 0x0601 0x061A 0x0624 0x062C 0x062E-0x062F 0x0631-0x0635 0x0637 0x063B 0x063D-0x063E 0x0649-0x064A 0x065C-0x065E 0x071B 0x0721 0x094C-0x097E 0x0985-0x09BF 0x09CA-0x09FF 0x0A06-0x0A3F 0x0A4E 0x0A51-0x0A7F 0x0A90-0x0ABF 0x0AD6-0x0AD7 0x0AD9-0x0AFF 0x1088-0x10BF 0x10C5-0x10C7 0x10C9-0x10CF 0x1206 0x120B-0x123F 0x1302-0x131F 0x1321-0x132E 0x1360-0x136F 0x13F1-0x13F7 0x1441-0x144F
