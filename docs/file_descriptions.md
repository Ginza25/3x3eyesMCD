# _000PRG.DAT

The file _000PRG.DAT contains the game program and some data.

## Filemap

0x174e8 Start of LZ (Kosinski) decompression function run on SCD 68K processor.

0x37602 Start of LZ (Kosinski) decompression function run on MD 68K processor.

0x3e000 LZ-compressed limited font characters used for static menu graphics.

0x3e6a0 LZ-compressed additional Kanji-characters

0x3ea10 LZ-compressed additional thin (1 pixel line) Kanji-characters

0x3eec0 LZ-compressed character status-text Kanji (displayed on top of character portraits)

0x423c0 LZ-compressed tilemap for the New game/Load savegame background with Pai

0x424b0-0x42d4f LZ-compressed Pai graphic from the New game/Load savegame screen

# BNK files

Contains 8-bit PCM instrument samples.

# EV files

EV files (Event?) contain scenario specific sprites, event data, text and portraits for a scenario/script/location. They are loaded, at least, together with a MAP file, which contains the map as expected and a PLAY file, which contains the scenario hints and additional portraits.

The file starts with sprite data from 0x0 to some point before 0xc800. At 0xc800 an event type script data is stored. This includes for example different actions to take depending on if some flags have been set when attempting to open a door. Some times text data is stored here instead. There seems to be at least two variations of the EV files - with text data either at 0xc800 or 0x14800. If no text data at 0xc800, then text data is stored at 0x14800. In that case portraits to use with the text are stored Kosinski-compressed, with a preceding header at 0x1b000, 0x1bd00, 0x1ca00, 0x1d700 and 0x1e400 and an attached tilemap and palette.

The portrait tilemap has primary two byte code attached which specifies which sets of bytes are compressed with XOR delta compression and which are uncompressed. Then each set of 8 bytes has additional two byte control code which specifies which tiles are repeated (00) or direct copy (10) or flipped/rotated (11 - not researched further at this point).

The game CD contains 310 EV files, which gives a hint regarding how large the game is, however for some reason several are duplicates and only 231 are unique.

## Text data block

The first two bytes in the text block (e.g. at 0x14800-14801 in the EV-file) is an offset to the start of the text string pointer table. Usually this is 0x0008, meaning the pointers start at e.g. 0x14808. These text strings are connected to game actors and events in the event data block.

The next two bytes (e.g. 0x14802-14803) is an offset to the start of a pointer table, which again contains opcodes which point to shop text.

The next two bytes (e.g. 0x14804-14805) is an offset to a block of numbers of unknown purpose.

The final two bytes (e.g. 0x14806-14807) is an offset to a pointer table, which again contains opcodes which point to special message text, such as opening chests.

## Story order of MAPS and EV files

Using the debug menu, you can warp to the relevant map using the decimal number (in paranthesis)

Which EV file a MAP uses is read from the MAP itself: header word 0x12 points to a table of 28 words, one EV file number per story stage (the stage counter at $BE80C). `[st N]` below is the stage range in which the EV file is loaded. Entry 27 of the table is not a stage; it simply holds the next EV number (see the end of this file).

00MAP26.DAT (038)
* EV000A0.DAT Benares intro [st 0-26]

00MAP48.DAT (072)
* EV000FD.DAT Yakumo meeting Pai in bar in Tokyo [st 0-26]

00MAP80.DAT (128) Side quest (job 0)
* EV00005.DAT Side Quest「あなたしか見えない」 "I can only see you" (EV00053.DAT contains an older/different version of this scenario)

00MAP03.DAT (003) Hong Kong
* EV00006.DAT Hong Kong [st 0]
* EV00007.DAT Hong Kong after getting clues to Huang mansion in Yougekisha [st 1]
* EV00008.DAT Hong Kong (later) [st 2]
* EV00009.DAT Hong Kong (later) [st 3]
* EV0000A.DAT Hong Kong (later) [st 4]
* EV0000B.DAT Hong Kong (later) [st 5]
* EV0000C.DAT Hong Kong (later) [st 6]
* EV0000D.DAT Hong Kong (later) [st 7]
* EV0000E.DAT Hong Kong (later) [st 8]
* EV0000F.DAT Hong Kong (later) [st 9]
* EV00010.DAT Hong Kong (later) [st 10-26]

00MAP81.DAT (129) Side quest (job 2)
* EV00011.DAT Side Quest「夢の狂宴!!.ああ、美女対決!?」 "A Feast of Dreams!! Ah, a Beauty Showdown!?"

00MAP04.DAT (004) Kowloon
* EV00012.DAT Kowloon [st 0]
* EV00013.DAT Kowloon after getting clues to Huang mansion in Yougekisha [st 1]
* EV00014.DAT Kowloon (later) [st 2]
* EV00015.DAT Kowloon (later) [st 3-4 and 6-17]
* EV00001.DAT Kowloon at stage 5 (the MAP04-format file with the 5C story content: Benares/Aberdeen talk) [st 5]
* EV00016.DAT Kowloon (later) [st 18-26]

00MAP5C.DAT (092) Kowloon (Pai is gone and Aberdeen has exploded, the program switches MAP04 for MAP5C if flag 0x01D9 is set)
* EV00128.DAT [st 0-4]
* EV00129.DAT Aberdeen talk, Benares, amnesiac girl washed up in Fuzhou [st 5]
* EV0012A.DAT Rumours that the Huang lady went missing on a journey [st 6]
* EV0012B.DAT The rumours have died down [st 7-17]
* EV0012C.DAT Old man recognises Pai from the grandparents' photo [st 18-26]

00MAP05.DAT (005) Yougekisha
* EV00017.DAT Yougekisha [st 0]
* EV00018.DAT Yougekisha after first boss/dungeon [st 1]
* EV00019.DAT Yougekisha (later) [st 2]
* EV0001A.DAT Yougekisha (later) [st 3]
* EV0001B.DAT Yougekisha (later) [st 4]
* EV0001C.DAT Yougekisha (later) [st 5]
* EV0001D.DAT Yougekisha (later) [st 6]
* EV0001E.DAT Yougekisha (later) [st 7]
* EV0001F.DAT Yougekisha (later) [st 8]
* EV00020.DAT Yougekisha (later) [st 9]
* EV00021.DAT Yougekisha (later) [st 10-11]
* EV00022.DAT Yougekisha (later) [st 12]
* EV00023.DAT Yougekisha (later) [st 13]
* EV00024.DAT Yougekisha (later) [st 14]
* EV00025.DAT Yougekisha (later), contains the job board with all eight job titles and descriptions [st 15-26]

00MAP2C.DAT (044) Kowloon dungeon (Kowloon exit W1, used while flag 0x154 is clear)
* EV000AE.DAT 焔鬼 (Enki, "flame demon") at the altar, Linlin's 『祭壇探知機』 ("altar detector") points to a rich person on Hong Kong Island [st 0]
* EV000AF.DAT 周 (Zhou) fight: 「まさか土爪を倒したというのか」 "don't tell me you beat 土爪 (Dosou, "Earth Claw")?" [st 1]
* EV000B2.DAT Same 周 texts as EV000AF [st 2-16]
* EV000B0.DAT Meixing and Homura scene (same scene as EV0004C) [st 17]
* EV000B1.DAT Same as EV000B0 [st 18-26]

00MAP7F.DAT (127) Kowloon dungeon (Kowloon exit W0, used when flag 0x154 is set: the sealed room in the Huang mansion is opened). Same stage table as MAP2C (EV000AE, EV000AF, EV000B2, EV000B0, EV000B1)

00MAP82.DAT (130) Side quest (job 3)
* EV00026.DAT Side Quest「獣になった少年」"The Boy Who Became a Beast" (client 簡簡 (Jianjian) in Shanghai; Pai is sent)

00MAP06.DAT (006) Huang Mansion
* EV00027.DAT Yellow Mansion [st 0-1]
* EV00028.DAT Yellow Mansion (later) [st 2]
* EV00029.DAT Yellow Mansion (later) [st 3]
* EV0002A.DAT Yellow Mansion (later) [st 4]
* EV0002B.DAT Yellow Mansion (later) [st 5]
* EV0002C.DAT Huang Mansion (later) [st 6-11]
* EV0002D.DAT Huang Mansion (later) [st 12]
* EV0002E.DAT Huang Mansion (later) [st 13]
* EV0002F.DAT Huang Mansion (later) [st 14]
* EV00030.DAT Yellow Mansion (later) [st 15-26]

00MAP83.DAT (131) Side quest (job 1)
* EV00031.DAT Side Quest「愛は山脈を越えて」"Love Across the Mountains" (client: Dr. Esaki Banzai, a sorcery doctor)

00MAP07.DAT (007) Macau
* EV00032.DAT Macau [st 0-2]
* EV00033.DAT Macau (later) [st 3]
* EV00034.DAT Macau (later) [st 4-5]
* EV00035.DAT Macau (later) [st 6]
* EV00036.DAT Macau (later) [st 7-16]
* EV00037.DAT Macau (later) [st 17]
* EV00038.DAT Macau (later), identical copy of EV00037 [st 18-26]

00MAP84.DAT (132) Macau, side quest (job 4)
* EV00039.DAT Side Quest「マカオが熱いとき」"When Macau is Hot" (requested by the Macau police; Steve Long is asked for)

00MAP08.DAT (008)
* EV0003A.DAT Macau dog racing [st 0-26]

00MAP85.DAT (133) Side quest (job 5)
* EV0003B.DAT Side Quest 「失われし憑魔の秘宝」 "The Lost Treasure of the Demonic Possession" (the old king of the 憑魔 (Hyouma, "possessing demon") clan calls Gupta back to the palace)

00MAP09.DAT (009) Royal Soarer entrance and first floors
* EV0003C.DAT Royal Soarer [st 0-3]
* EV0003D.DAT Royal Soarer [st 4-26]

00MAP86.DAT (134) Macau, side quest (job 6), part 1
* EV0003E.DAT Side Quest「香港妖魔変」"Hong Kong Demon Transformation": 老大人 (old master Lao)'s granddaughter 小梅 (Xiaomei) is possessed; Yakumo and Meixing are sent. Ends with the 50000$ reward

00MAP0A.DAT (010) Royal Soarer floors 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16
* EV0003F.DAT Royal Soarer [st 0-3]
* EV00040.DAT Royal Soarer [st 4-26]

00MAP87.DAT (135) Side quest (job 6) 「香港妖魔変」, part 2. A Kowloon-dungeon-type map (exits to 04, 86, 31)
* EV00041.DAT 操邪鬼 (Soujaki, "evil-manipulating demon") holds 小梅 (Xiaomei); Homura turns up: 「なんだ¨¨妖撃社か¨¨後からプロを呼ぶというから」 "what… it's Yougekisha… they said they'd call in the professionals later"

00MAP0B.DAT (011) Royal Soarer floors 17, 18, 19, 20 and roof
* EV00042.DAT Royal Soarer [st 0-26]

00MAP89.DAT (137) Macau, side quest (job 7) 「香港妖魔変２」, part 1
* EV00049.DAT Side Quest「香港妖魔変２」"Hong Kong Demon Transformation 2": a friend of Meixing in Macau; Meixing goes alone. 老大人 (old master Lao), 小梅 (Xiaomei), the 老邸 (Lao residence) in south-west Macau

00MAP8A.DAT (138) Kowloon dungeon, side quest (job 7) 「香港妖魔変２」, part 2
* EV0004C.DAT Meixing in the Kowloon dungeon with Homura: 「またか¨¨最近の九龍城の異常妖気を調べに来れば¨¨」 "Again… I only came to look into the strange demonic aura (妖気) in the Kowloon Walled City (九龍城) lately…"; Homura: 「おまえたち妖撃社とは職種が同じだからな」 "you Yougekisha people are in the same line of work as me". Not in the job table and no exit leads here; probably entered from an event script

00MAP88.DAT (136) Kowloon (a copy with the same exits as MAP5C), side quest (job 7) 「香港妖魔変２」, ending
* EV00043.DAT Kowloon town text plus the epilogue 「焔と美星…このカップルがこの後どうなったのか、知る者はいない」 "Homura and Meixing… what became of this couple afterwards, no one knows" (EV00016.DAT has a different version of this, missing parts of the ending)

00MAP0C.DAT (012) Nanning
* EV00044.DAT Nanning [st 0-3]
* EV00045.DAT Nanning [st 4]
* EV00046.DAT Nanning [st 5]
* EV00047.DAT Nanning [st 6]
* EV00048.DAT Nanning [st 7-26]

00MAP0D.DAT (013) Shrine (ほこら) with a treasure; the key is the 『ほこらの鍵』 ("shrine key") from 元老師 (Master Gen/Yuan, MAP4B)
* EV0004A.DAT Pai finds the treasure; the Royal Soarer trio (燐鬼 Rinki and the others) take it, but find only a note: 「これぞ二段式の計なり 孔明」 "This is my two-stage stratagem. — Kongming"; shrine guardian (ほこらの番人) [st 0-3]
* EV0004B.DAT Same scene, text slightly revised [st 4-26]

00MAP0E.DAT (014) Changsha (hot spring)
* EV0004D.DAT Changsha [st 0-7]
* EV0004E.DAT Changsha [st 8]
* EV0004F.DAT Changsha [st 9-26]

00MAP8B.DAT (139) Passage between the Longmen Grottoes ruins (MAP30) and the holy land world map (MAP02/69/6A); not a job
* EV00050.DAT Only the standard messages (hidden door, locked, chest)

00MAP0F.DAT (015) Old man's village
* EV00051.DAT Old man talking about Takuhi; Linlin and the others return to Yougekisha ahead of Yakumo and Pai [st 0-7]
* EV00052.DAT Old man's inn [st 8-26]

00MAP10.DAT (016) Fuzhou 福州 (hot springs, doctor; the snake island lies offshore)
* EV00054.DAT Fuzhou [st 0-4]
* EV00055.DAT Fuzhou: 青大人 (master Qing), talk of the snake island and an amnesiac girl taken away by an old couple from Tokyo [st 5]
* EV00056.DAT Fuzhou (later) [st 6-26]

00MAP11.DAT (017) Ningbo 寧波
* EV00058.DAT Ningbo [st 0-7]
* EV00059.DAT Ningbo, Hahn appears [st 8]
* EV0005A.DAT Ningbo (later) [st 9-26]

00MAP12.DAT (018) Road closed by a rockfall (落石事故, "rockfall accident") with guards, and a tunnel
* EV0005C.DAT Road closed [st 0-6]
* EV0005D.DAT Road (alternative text) [st 7]
* EV0005E.DAT Road open, guard in the dark tunnel [st 8-26]

00MAP13.DAT (019) Tokyo, Shinjuku (Mama's bar)
* EV00061.DAT Tokyo [st 0-4]
* EV00062.DAT Tokyo, back home with Pai [st 5]
* EV00063.DAT Tokyo (later) [st 6-26]

00MAP14.DAT (020) East Shinjuku 東新宿 (monster-infested area)
* EV00065.DAT Only one NPC line plus the standard messages [st 0-26]

00MAP33.DAT (051) East Shinjuku, 剛瘡鬼 (Gousouki) boss (reached from MAP14)
* EV000C4.DAT 剛瘡鬼 (Gousouki) holds Pai and Natsuko hostage; Yakumo's friends remove the talisman on Pai's forehead [st 0-26]

00MAP15.DAT (021) Yakumo's school (friends サル Saru, 夏子 Natsuko, タッちゃん Tacchan, ヒデさん Hide-san)
* EV00068.DAT School [st 0-4]
* EV00069.DAT School [st 5]
* EV0006A.DAT School (later) [st 6-26]

00MAP16.DAT (022) Harajuku 原宿 (talent agency, fans of Ayanokouji Pai)
* EV0006C.DAT Harajuku [st 0-5]
* EV0006D.DAT Harajuku (later) [st 6-26]

00MAP17.DAT (023) Setagaya 世田谷, the Ayanokouji home
* EV0006F.DAT The grandparents ask Yakumo to save their granddaughter Ayanokouji Pai [st 0-5]
* EV00070.DAT The grandparents thank Yakumo [st 6-26]

00MAP34.DAT (052) Ayanokouji house, 木霊 (Kodama, "tree spirit") boss (reached from MAP17)
* EV000C6.DAT 木霊 (Kodama) demands the immortality spell from Ayanokouji Pai for her "father": 「お父様に不死の術を授けて下さいまし」 "please grant Father the art of immortality"; 九十九 (Tsukumo) [st 0-26]

00MAP18.DAT (024) Kouka girls' school 講華女学院 (Kouka Jogakuin)
* EV00072.DAT School [st 0-5]
* EV00073.DAT School (later) [st 6-26]

00MAP19.DAT (025) Pokhara
* EV00075.DAT Pokhara, Dr. Nonaka's survey team, the Huang woman bought a sword with a three-eye pattern (三ッ目模様の剣) [st 0-12]
* EV00076.DAT Pokhara (later) [st 13]
* EV00077.DAT Pokhara: an amnesiac girl found in the northern mountains; Yougekisha passed through [st 14]
* EV00078.DAT Pokhara: Sati has died [st 15-26]

00MAP1A.DAT (026) Vienu ヴィエヌ, capital of the Lind republic
* EV0007A.DAT Vienu [st 0-10]
* EV0007B.DAT Vienu (later) [st 11-26]

00MAP59.DAT (089) Vienu, scene
* EV00125.DAT Gupta confronts the party and demands the 三只眼 girl [st 0-26]

00MAP1B.DAT (027) Bijaria ビジャリア, desert village
* EV0007D.DAT Bijaria (鍵屋のユマ, Yuma the locksmith) [st 0-10]
* EV0007E.DAT Bijaria: Garuga has died, Gupta is the next king [st 11]
* EV0007F.DAT Bijaria (later) [st 12-26]

00MAP1C.DAT (028) 憑魔宮 (Hyouma palace), palace of the 憑魔 (possessing demon) clan (老王, the old king)
* EV00081.DAT Palace [st 0-10]
* EV00082.DAT Palace (later) [st 11-13]
* EV00083.DAT Palace (later) [st 14]
* EV00084.DAT Palace (later) [st 15-26]

00MAP5A.DAT (090) Palace, scene
* EV00126.DAT Garuga seizes Pai; the old king tries to stop him [st 0-26]

00MAP1D.DAT (029) Palace prison
* EV00086.DAT Gupta and a trader locked up by Garuga; Pai was caged opposite [st 0-10]
* EV00087.DAT Same texts [st 11-26]

00MAP1E.DAT (030) Danupaa ダヌパァ, nomad village (Saaji)
* EV00089.DAT Danupaa [st 0-10]
* EV0008A.DAT Danupaa, Saaji [st 11]
* EV0008B.DAT Danupaa after Saaji's death [st 12-26]

00MAP35.DAT (053) Camp before the 白魔狼 (Hakumarou, "white demon wolf") lair
* EV000C8.DAT Saaji, the young guardian (守り人); Sanjiyan: 「あの白魔狼は、我ら三只眼一族…」 "that white demon wolf, of our 三只眼 clan…" [st 0-26]

00MAP1F.DAT (031) Kunming 昆明
* EV0008D.DAT Kunming: Jake, 呪鬼 (Juki, "curse demon"), old 寧 (Ning) tells where 梁玉山 (Mount Liangyu) is [st 0-9]
* EV0008E.DAT Kunming (later) [st 10-26]

00MAP20.DAT (032) Temple town of ダ・ラーラ (Da Lala) (Tibet): 「この奥にいるダ・ラーラ様がこの町の宗教、政治、経済すべての中心人物です」 "Lord Da Lala, further in, is the centre of this town's religion, politics and economy"
* EV00090.DAT Temple town [st 0-13]
* EV00091.DAT Temple town (later) [st 14-26]

00MAP21.DAT (033) ガル寺院 Garu temple
* EV00093.DAT Garu temple [st 0-13]
* EV00094.DAT Garu temple (later) [st 14-26]

00MAP22.DAT (034) ルト寺院 Ruto temple
* EV00096.DAT Ruto temple [st 0-13]
* EV00097.DAT Ruto temple (later) [st 14-26]

00MAP23.DAT (035) Great temple 大寺院 (僧院長 the abbot, ナパルバ Napalba)
* EV00099.DAT Great temple [st 0-13]
* EV0009A.DAT Great temple (later) [st 14-26]

00MAP71.DAT (113) Great temple, later version (same exits as MAP23)
* EV00133.DAT The abbot and his deputy are dead [st 0-26]

00MAP24.DAT (036) ドニントン (Donington)'s house; he saved Pai and Yakumo after the big explosion
* EV0009C.DAT [st 0-13]
* EV0009D.DAT [st 14-26]

00MAP25.DAT (037) Dungeon between the great temple and the world map
* EV0009F.DAT Only the standard messages [st 0-26]

00MAP27.DAT (039) Dungeon leading to the holy land world map (MAP02)
* EV000A1.DAT Only the standard messages [st 0-26]

00MAP58.DAT (088) Dungeon (between MAP27 and MAP7A)
* EV00124.DAT Only the standard messages [st 0-26]

00MAP28.DAT (040) Holy land town of the 三只眼 (Sanjiyan) (south of the 三只眼 cemetery and 鬼眼城, Kigan castle, "demon-eye castle")
* EV000A2.DAT Town; Long, Meixing and Gupta are here [st 0-14]
* EV000A3.DAT Town (later), talk of the village of Pitri (ピトリの村) [st 15-26]

00MAP29.DAT (041) 鬼眼城下町 (Kigan joukamachi), the castle town of Kigan castle
* EV000A5.DAT Castle town: 「ここは快楽の都だ」 "this is the city of pleasure" [st 0-14]
* EV000A6.DAT Castle town after the destruction [st 15-26]

00MAP2A.DAT (042) 語り部の村 (the storytellers' village) of マドゥライ (Madurai); the 三只眼瞑想窟 (Sanjiyan meditation cave) lies to the north
* EV000A8.DAT Village [st 0-14]
* EV000A9.DAT Village; Madurai is gone [st 15-26]

00MAP2B.DAT (043) Village whose chief has served the 三只眼 (possibly ピトリの村, the village of Pitri); サティ (Sati)
* EV000AB.DAT Village [st 0-14]
* EV000AC.DAT Village (later) [st 15-26]

00MAP2D.DAT (045) Takuhi scene
* EV000B3.DAT Benares' black-cloak messenger demands the human statue (人間の像, ningen no zou); Takuhi is killed. Pai: 「タクヒ、私の友達だった」 "Takuhi was my friend" [st 0-26]

00MAP2E.DAT (046) 呂醒仙人 (the hermit Ro Sei / Lü Xing)'s mountain
* EV000B5.DAT The four kings (四天王) of 下西天呂醒候 ("Lord Ro Sei of the Lower Western Heaven"): 東斧 (East Axe), 南斧 (South Axe), 西斧 (West Axe), … [st 0-6]
* EV000B6.DAT 呂醒仙人 (the hermit): 「誰だ¨¨我眠りを妨げるのは」 "who disturbs my sleep?" [st 7-26]

00MAP2F.DAT (047) Kunlun 昆侖 entrance (near Changsha)
* EV000B7.DAT Black-cloak (黒マント) guard of the Kunlun guardian 呪鬼 (Juki): 「ここは子供の来るところではない」 "this is no place for children"; Takuhi, Ajaraan (アジャラーン) [st 0-7]
* EV000B8.DAT Identical copy of EV000B7 [st 8-26]

00MAP30.DAT (048) Longmen Grottoes 竜門石窟, 三只眼 ruins (野中博士 Dr. Nonaka)
* EV000BA.DAT No entry without permission [st 0-7]
* EV000BB.DAT Dr. Nonaka, Hahn, Homura, Meixing [st 8]
* EV000BC.DAT Dr. Nonaka (later) [st 9-26]

00MAP31.DAT (049) Underground passage between the Kowloon dungeon and the Huang mansion
* EV000BE.DAT 周 (Zhou) fight: 「迅鬼様がきさまが本当に无か確かめよとおっしゃった」 "Lord Jinki told me to find out whether you really are a 无 (Wu, immortal)"; Huang [st 0-1]
* EV000BF.DAT Identical copy of EV000BE [st 2-26]

00MAP32.DAT (050) 呪泉洞 (Jusendou), the cursed spring cave
* EV000C1.DAT Snake spirit 化蛇の霊カダス (Kadasu, spirit of the Huashe snake), 呪泉導師 (master of the cursed spring), 黄夫人 (Mrs. Huang), Benares [st 0-5]
* EV000C2.DAT After the snake's soul has been saved [st 6-26]

00MAP36.DAT (054) Meeting Benares after coming down from the holy land
* EV000CA.DAT [st 0-26]

00MAP37.DAT (055) 迅鬼 (Jinki, "swift demon") fight; Mrs. Huang turns out to be a demon; Gupta joins
* EV000CC.DAT [st 0-26]

00MAP38.DAT (056) 呪鬼 (Juki)'s prison
* EV000D0.DAT Jake and Pai are held hostage by 呪鬼 [st 0-26]

00MAP39.DAT (057) 呪鬼 (Juki)'s lair
* EV000D2.DAT 呪鬼's trap formations: 「我が陣は強力にして最強！」 "my formation is mighty and the strongest!" [st 0-26]

00MAP3A.DAT (058) Kunlun path
* EV000D4.DAT Napalba, Gupta, Jake, Ajaraan (アジャラーン改, upgraded) [st 0-26]

00MAP3B.DAT (059) Kunlun (holy land side)
* EV000D6.DAT Black-cloak guard [st 0-26]

00MAP3C.DAT (060) 獣魔窟 (Juumakutsu), the beast-demon cave
* EV000D7.DAT Gupta fuses with the sacred beast (聖獣); Garuga [st 0-26]

00MAP3D.DAT (061) Barrier shrine 1
* EV000D9.DAT 変身妖魔 (shape-shifting demon); the 『マドゥライの玉』 (Madurai's orb) absorbs the power of 『一の壺』 (the first urn) [st 0-26]

00MAP4E.DAT (078) Barrier shrine 2
* EV00110.DAT 変身妖魔, 『二の壺』 (second urn) [st 0-26]

00MAP4F.DAT (079) Barrier shrine 3
* EV00112.DAT 変身妖魔, 『三の壺』 (third urn) [st 0-26]

00MAP50.DAT (080) Barrier shrine 4
* EV00114.DAT 変身妖魔, 『四の壺』 (fourth urn) [st 0-26]

00MAP51.DAT (081) Barrier shrine 5
* EV00116.DAT 変身妖魔, 『五の壺』 (fifth urn) [st 0-26]

00MAP52.DAT (082) Barrier shrine 6
* EV00118.DAT 変身妖魔, 『六の壺』 (sixth urn) [st 0-26]

00MAP3E.DAT (062) Approach to Kigan castle
* EV000DB.DAT Benares, Jake, Pai [st 0-14]
* EV000DC.DAT Linlin and Long's group split from Yakumo [st 15-26]

00MAP3F.DAT (063) Crystal room
* EV000DE.DAT Long: Garuga has kidnapped Gupta [st 0-26]

00MAP40.DAT (064) Kigan castle, where 鬼眼王 (Kigan-ou, the Demon-Eye King) sleeps
* EV000E0.DAT Benares: 「この先は鬼眼王様が眠る場所、一歩も先には行かせんぞ」 "beyond here sleeps Lord Kigan-ou; I won't let you take one more step"; Gupta: 「来るな、八雲！わ、罠だ」 "stay back, Yakumo! It's a trap" [st 0-26]

00MAP5D.DAT (093) Ending scene (a copy of MAP40 with one room in use)
* EV0012D.DAT Farewells: Long, Linlin, Jake, 亜栗 (Ari?) [st 0-26]

00MAP5E.DAT (094) Sati and the 小竜 (Xiaolong) statue
* EV0012F.DAT The petrification is undone [st 0-26]

00MAP41.DAT (065) Hong Kong International Airport
* EV000E2.DAT [st 0-2]
* EV000E3.DAT [st 3]
* EV000E4.DAT [st 4]
* EV000E5.DAT [st 5]
* EV000E6.DAT [st 6]
* EV000E7.DAT [st 7]
* EV000E8.DAT [st 8]
* EV000E9.DAT [st 9]
* EV000EA.DAT [st 10-11]
* EV000EB.DAT Identical copy of EV000EA [st 12]
* EV000EC.DAT Identical copy of EV000EA [st 13-26]

00MAP42.DAT (066) Old man who teaches a women's 体術 (martial art) technique for $5000
* EV000EE.DAT [st 0-3]
* EV000EF.DAT Identical copy of EV000EE [st 4-26]

00MAP43.DAT (067) Shop and inn (exit to the western world map)
* EV000F1.DAT [st 0-26]

00MAP44.DAT (068) Shop and inn (exit to the China world map)
* EV000F2.DAT [st 0-26]

00MAP45.DAT (069) Nomad tent (grandfather, girl and dog, looking for the holy land)
* EV000F3.DAT [st 0-12]
* EV000F4.DAT [st 13-26]

00MAP46.DAT (070) Snake island village
* EV000F6.DAT Old man asks the party to free 飞腭 (Fei'e, a flying creature) (use the talisman in front of the chest) [st 0-5]
* EV000F7.DAT 飞腭 freed: 「飞腭を助けて下さってかたじけのうございます」 "thank you kindly for rescuing Fei'e" [st 6-26]

00MAP47.DAT (071) つぼじいさん ("Grandpa Pot"), the pot collector NE of Fuzhou
* EV000F9.DAT [st 0-4]
* EV000FA.DAT 『シヴァの爪』 (Shiva's Claw) and the old boat to the offshore island [st 5]
* EV000FB.DAT [st 6-26]

00MAP49.DAT (073) Unknown (exit to the world map)
* EV000FE.DAT, EV000FF.DAT, EV00100.DAT Identical files, no text found [st 0-4, 5, 6-26]

00MAP4A.DAT (074) Dungeon (exits to the western world map)
* EV00102.DAT Only the standard messages [st 0-26]

00MAP4B.DAT (075) 元老師 (Master Gen/Yuan), martial arts master
* EV00105.DAT "Come back when you are fast enough" [st 0-3]
* EV00106.DAT Teaches 『旋風脚』 (Whirlwind Kick), gives the 『ほこらの鍵』 (shrine key) for MAP0D [st 4]
* EV00107.DAT [st 5-26]

00MAP4C.DAT (076) Martial arts master who teaches Meixing
* EV00109.DAT [st 0-4]
* EV0010A.DAT Meixing learns 『鳴動脚』 (Rumbling Kick) [st 5]
* EV0010B.DAT Identical copy of EV0010A [st 6-26]

00MAP4D.DAT (077) 拳術 (fist art) master who teaches "the girl with glasses"
* EV0010D.DAT [st 0-7]
* EV0010E.DAT Identical copy of EV0010D [st 8-26]

00MAP53.DAT (083) Tokyo, Shinjuku during the monster attack (later version of MAP13)
* EV0011A.DAT [st 0-26]

00MAP54.DAT (084) East Shinjuku (later version of MAP14)
* EV0011C.DAT Hide-san shows the staff entrance [st 0-26]

00MAP55.DAT (085) Yakumo's school during the 剛瘡鬼 (Gousouki) attack (later version of MAP15)
* EV0011E.DAT [st 0-26]

00MAP56.DAT (086) Harajuku, 木霊 (Kodama) attacks Ayanokouji Pai (later version of MAP16)
* EV00120.DAT [st 0-26]

00MAP57.DAT (087) 呪鬼 (Juki) and 狼暴暴 (Roubaobao) ambush; Yakumo escapes
* EV00122.DAT [st 0-26]

### World maps

00MAP00.DAT (000) China world map (Hong Kong, Macau, Nanning, Changsha, Fuzhou, Ningbo, …). Variants with the same exits: MAP5F, 60, 61, 62, 63
* EV00000.DAT Sanjiyan sends 飞腭 (Fei'e) to take the snake (化蛇) to the Ayanokouji house; "found a small boat" [st 0-26]

00MAP01.DAT (001) Western world map (Tibet, Lind, Kunming, airport, …). Variants: MAP64-68; MAP5B and MAP6C-70 are the later version (MAP01 is switched to MAP5B when flag 0x4C9 is set)
* EV00002.DAT Only the standard messages and 「妖気が強くて、オアシスに入れない！」 "the demonic aura is too strong to enter the oasis!" [st 0-26]
* EV00127.DAT Later version (MAP5B, MAP6C-70) [st 0-26]

00MAP02.DAT (002) Holy land world map. Variants: MAP69, 6A, 6B
* EV00003.DAT Parvati IV welcomes the party: 「ようこそおいでくださいました、旅する同胞よ」 "welcome, travelling kinsfolk"; all the other 三只眼 (Sanjiyan) are dead [st 0-14]
* EV00004.DAT Same scene, slightly shorter [st 15-26]

### Copies of other maps (same stage table)

* 00MAP72.DAT (114), 00MAP73.DAT (115): copies of MAP0A (EV0003F, EV00040)
* 00MAP74.DAT (116): copy of MAP32 (EV000C1, EV000C2)
* 00MAP75.DAT (117): copy of MAP2E (EV000B5, EV000B6)
* 00MAP76.DAT (118): copy of MAP2F (EV000B7, EV000B8)
* 00MAP77.DAT (119): copy of MAP30 (EV000BA, EV000BB, EV000BC)
* 00MAP78.DAT (120): copy of MAP36 (EV000CA)
* 00MAP79.DAT (121), 00MAP7A.DAT (122): copies of MAP3A (EV000D4)
* 00MAP7B.DAT (123): copy of MAP3B (EV000D6)
* 00MAP7C.DAT (124): copy of MAP3C (EV000D7)
* 00MAP7D.DAT (125): copy of MAP3F (EV000DE)
* 00MAP7E.DAT (126): copy of MAP40 (EV000E0)

### Yougekisha jobs (side quests)

Job table in _000PRG.DAT at $2FEB0 (8 entries of 10 bytes); titles and descriptions are in EV00025.DAT.

| Job | Title | Map(s) | EV |
|---|---|---|---|
| 0 |「あなたしか見えない」 "I Can Only See You" | 0x80 (128 / "(8" in debug warp)| EV00005 |
| 1 |「愛は山脈を越えて」 "Love Across the Mountains" | 0x83 (131 / ")1" in debug warp)| EV00031 |
| 2 |「夢の狂宴‼ ああ、美女対決!?」 "A Feast of Dreams!! Ah, a Beauty Showdown!?" | 0x81 | EV00011 |
| 3 |「獣になった少年」 "The Boy Who Became a Beast" | 0x82 (130 / ")0" in debug warp)| EV00026 |
| 4 |「マカオが熱いとき」 "When Macau is Hot" | 0x84 (132 / ")2" in debug warp)| EV00039 |
| 5 |「失われし憑魔の秘宝」 "The Lost Treasure of the Demonic Possession" | 0x85 | EV0003B |
| 6 |「香港妖魔変」 "Hong Kong Demon Transformation" | 86, 87 | EV0003E, EV00041 |
| 7 |「香港妖魔変２」 "Hong Kong Demon Transformation 2" | 89, 8A, 88 | EV00049, EV0004C, EV00043 |

### Story stages (when the EV files change)

* Stage 1-4: Hong Kong, Kowloon, Yougekisha, Huang mansion, Macau; Royal Soarer done at 4
* Stage 5-6: Back in Tokyo with Pai, Fuzhou, Nanning; Ayanokouji Pai (Harajuku, Setagaya, Kouka school) at 6
* Stage 7-9: Changsha, Fuzhou/Ningbo road, Kunlun entrance, Longmen Grottoes
* Stage 10-11: Kunming; Lind (Vienu, Bijaria, palace, Danupaa) at 11
* Stage 12-14: Pokhara (Sati); Tibetan temples at 14
* Stage 15: The holy land (三只眼 Sanjiyan town, castle town, villages, Kigan castle)
* Stage 17-18: Epilogue changes in Macau and Kowloon, Meixing/Homura scene in the Kowloon dungeon

### EV files not used by any stage

Entry 27 of each stage table just holds the next EV number. From MAP0F on it is a copy of a neighbouring file (EV00057, 5B, 5F and 64 are copies of EV00053; most others copy the map's last EV). These files are not loaded at any stage 0-26:

* EV00053.DAT「あなたしか見えない」 draft, written before it became a Yougekisha job: no "return to Yougekisha" prompt, no intro by Hahn, a different set of lizards of the 霧隠れ七人衆 ("Seven of the Hidden Mist"): 灰とかげ (grey lizard) instead of 白とかげ (white lizard), 黄 (yellow) instead of 黄緑 (yellow-green). Hahn finds them with the ミエールの符 ("Mieru talisman", a pun on 見える "visible"). The draft ending: 「おそるおそる福州に帰ってきた町の人は鼻から大量出血して気絶しているハーンを見つけ、壮絶な戦いを思いえがいた」 "the townspeople, timidly returning to Fuzhou, found Hahn passed out with a massive nosebleed and imagined a fierce battle" and no 30000$ reward at the end (EV00005.DAT is the used version)
* EV00060.DAT Draft of the Shinjuku-under-attack scene (used version: EV0011A, MAP53): police at the school gate, Saru: 「いきなり変な男が藤井八雲を出せって殴り込んできたんだよ！…夏子が見あたらなかったから」 "a weird guy suddenly stormed in demanding Yakumo Fujii! … and we couldn't find Natsuko"; 「どこへ行くんだよ。MSビルはこっちだろ」 "where are you going? The MS building is this way"
* EV00067.DAT Draft of the school farewell after the 剛瘡鬼 fight (used version: EV0011E, MAP55): 剛瘡鬼 (Gousouki) possesses Natsuko and demands to be made a 无 (Wu, immortal); Sanjiyan: 「もともと「无」は我々三只眼の身を守る道具、奴隸にすぎん」 "a 无 is no more than a tool, a slave, to protect us 三只眼"; Yakumo: 「オレはあんたの奴隸でも何でもかまわないですから、夏子を助けてください！」 "I don't care if I'm your slave or whatever, just save Natsuko!"; the friends: 「帰ってこいよな！早く人間になって」 "come back! Hurry up and become human"
* EV00134.DAT Great temple after 呪鬼 (Juki) is defeated (「おお、呪鬼を倒してくれたか‼」 "oh, you defeated Juki!"): only the 18 "after 呪鬼" lines that EV00133 (MAP71) also has (EV00135 is an identical copy)
* EV000B9.DAT, EV000CD.DAT (and the identical copies EV000CE, EV000CF): no text, only sprites and script. EV000CD has the same script and data blocks as EV000FE (MAP49), only the sprite area differs

EV00053, 60, 67 and 134 use the older punctuation (・・・ and single ¨ instead of ¨¨) in their shop and inn messages, like EV00037/38.

The other unused files are identical copies of used files.



# MAP files

Contain LZ (Kosinksi) compressed 8x8 tiles, tile color palettes and, probably, tilemaps for the game maps.

# PLAY files

Contain the main character sprite sets (each party configuration seems to have a separate file). Also contains the hint system text data.

PLAY000.DAT Hong Kong. Pai, Pai in Yellow dress and Yakumo sprites.

PLAY001.DAT Hong Kong. Pai, Ling Ling and Yakumo sprites.

# SMON files

Some kind of encoded graphics (monster graphics?)?

# SPLAY files

Some kind of encoded graphics (player graphics?)?
