# Items of Seima Densetsu 3x3 Eyes

The Japanese names are read directly from the two item tables in `_000PRG.DAT`, decoded with `3x3eyes_fixed.tbl`. English names are our translations. Effects come from the official guidebook (pp. 113-114) where it has the item; the rest were worked out from the item records in the PRG and from the EV/MAP scripts. In-game descriptions (the shop texts in the EV files) are quoted where they exist.

## Item numbers and record format

**Items 0x0000-0x0074.** Table at RAM 0x16456 (file 0xF256): a word offset table, then a 0x16-byte record per item followed by the name (ends with DB). Fields, as loaded by LoadScriptBankPointers (RAM 0x163F8):

- +0x00 word: signed offset from 0x16456 to the item's use script. All plain key items share the script at RAM 0x1788A (no direct use); the healing pills share RAM 0x154A2.
- +0x08 word: buy price / 10. +0x0A word: sell price / 10.
- +0x12 word: flag set when the item is added to a character's inventory (RAM 0x12C06; FFFF = none). This explains several flags that no script sets (for example 0x014A Master Key, 0x01A8 Earth-Claw Egg, 0x0626 Sanctuary Key).

**Equipment 0x1000-0x10B6** (0x1000 + index). Table at RAM 0x1EA8E (file 0x1788E), 0x1A-byte records followed by the name. Fields, as used by the stat routine at RAM 0x1231E:

- +0x05 kind: low 2 bits 0 weapon, 1 body armour, 2 accessory, 3 protective charm. For weapons the whole byte is the weapon kind (04 sword, 08 fist, 0C staff, 10 gun, 14 knife, 18 talisman, 1C Hyouma gear, 00 special fist).
- +0x07 who can equip: one bit per character, bit 0 Yakumo, 1 Pai, 2 Ling Ling, 3 Meixing, 4 Long, 5 Haan, 6 Gupta, 7 Jake (FF = everyone).
- +0x08, +0x09, +0x0A: added (x 2) to three stats, stored at character +0x80, +0x82, +0x84 (capped at 999). From the item kinds these are attack (Atk), defence (Def) and mobility (Mob, 機動力).
- +0x0B: technique cast when the item is used in battle (FF = none). The number is the technique index; its name is from the technique descriptions in the PRG (message 73 + index).
- +0x0C word: buy price / 10 (x 10 confirmed for items only). +0x0E word: sell price / 10.
- +0x14 long: 4-bit resistance levels added to the character, one nibble per status (nibble 0 poison, 1 life drain, 2 spirit drain, 5 stiffness, 6 sealing; 2 weak, 4 medium, 6 strong). Magic weapons have other bits here whose meaning is not known.

**Monster drops.** Each monster record in the MAP files (in the battle data after the sound bank, from file 0x48000) holds one drop item and its chance: +0x08 level, +0x0A HP, +0x0C MP, +0x0E attack, +0x10 defence, +0x12 mobility, +0x18 experience, +0x1A drop item, +0x1C drop chance (chance = (value + 1) / 256). The "Where found" column gives the number of monsters that drop the item and the best chances; the full list is at the end.

Some entries share one record with an earlier entry (marked "same record as"); they are duplicates or placeholders.

## Items (0x0000-0x0074) (117)

| Hex | Japanese | English | Buy | Sell | Effect / use | Where found |
|---|---|---|---|---|---|---|
| 0000 | 薬箱 | Medicine Chest | 100 | 50 | Holds up to 8 medicines (cannot be sold). | 2 events |
| 0001 | 小癒丸 | Minor Healing Pill | 20 | 10 | Restores 50 HP (one ally). In game: 「味方一人のＨＰを５０回復」 | 12 shops, 82 chests, dropped by 52 monsters (回針蟲 (Spinning-Needle Bug) 50.4%, ネルフィス (Nelfis) 25.4%, ハイジャパラ (High Japara) 25.4%, ジャパラ (Japara) 12.9%, …) |
| 0002 | 来治丸 | Recovery Pill | 2,980 | 980 | Restores 150 HP (one ally). In game: 「味方一人のＨＰを２００回復」 | 7 shops, 45 chests, dropped by 11 monsters (塔の番人 (Tower Guardian) 100.0%, 火の人形 (Fire Doll) 9.8%, ジャフス (Jafus) 6.6%, 呪の人形 (Cursed Doll) 6.6%, …) |
| 0003 | 快来丸 | Swift Recovery Pill | 4,980 | 1,980 | Restores HP to half of max (one ally). In game: 「味方一人のＨＰを最大値の半分 まで回復」 | 4 shops, 50 chests, dropped by 12 monsters (リョウコ (Ryoko) 100.0%, 嵐屍鬼 (Storm Corpse Demon) 100.0%, キラーズ (Killers) 6.6%, ラディス (Radis) 6.6%, …) |
| 0004 | 全快丸 | Full Recovery Pill | 10,000 | 3,980 | Fully restores HP (one ally). | 30 chests, dropped by 25 monsters (聖牛人 (Holy Ox Man) 100.0%, 聖牛人 (Holy Ox Man) 100.0%, 鬼眼ドール (Demon-Eye Doll) 12.9%, 燐鬼 (Phosphor Demon) 6.6%, …) |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 6,980 | 2,980 | Revives from near-death (one ally). In game: 「半死状態を回復させる / 番死状態を回復させる」 | 2 shops, 50 chests, 1 event, dropped by 21 monsters (焔鬼 (Blaze Demon) 100.0%, 周 (Zhou) 100.0%, 木霊 (Kodama (Tree Spirit)) 100.0%, 木霊 (Kodama (Tree Spirit)) 100.0%, …) |
| 0006 | 浄毒丹 | Antidote Pill | 120 | 60 | Cures poison (one ally). In game: 「毒の状態から回復させる」 | 12 shops, 3 chests, dropped by 2 monsters (ダスト (Dust) 25.4%, 毒崩爪 (Poison Crumbling Claw) 6.6%) |
| 0007 | 軟身丹 | Limb-Softening Pill | 80 | 40 | Cures stiffness (one ally). In game: 「硬直の状態から回復させる」 | 10 shops, 9 chests |
| 0008 | 金丹 | Gold Elixir | 800 | 400 | Cures poison and stiffness (one ally). In game: 「毒と硬直を回復させる」 | 9 shops, 16 chests |
| 0009 | 癒しの水 | Water of Healing | 20,000 | 5,980 | Restores 200 HP, several uses (whole party). | 13 chests, dropped by 9 monsters (ピンキー (Pinky) 5.1%, ピンキー (Pinky) 5.1%, 邪鬼王 (Evil Demon King) 3.5%, 水とかげ (Water Lizard) 0.4%, …) |
| 000A | 導師の石 | Guru's Stone | 200,000 | 59,800 | Restores 400 HP, several uses (whole party). | 8 chests, 1 event, dropped by 4 monsters (ガルガ (Garuga) 100.0%, デスオアシス (Death Oasis) 100.0%, 呪鬼 (Curse Demon) 100.0%, ギプノス (Gipnos) 2.0%) |
| 000B | 気力丸 | Spirit Pill | 3,980 | 1,580 | Restores 80 spirit (one ally). In game: 「味方一人のＭＰを３０回復」 | 4 shops, 62 chests, dropped by 18 monsters (剛瘡鬼 (Mighty-Sore Demon) 100.0%, 塔の番人 (Tower Guardian) 100.0%, 塔の番人 (Tower Guardian) 100.0%, スカルジャー (Skull Jar) 6.6%, …) |
| 000C | 気力玉 | Spirit Orb | 40,000 | 12,800 | Restores 200 spirit (one ally). | 33 chests, dropped by 14 monsters (食妖蟲 (Demon-Eating Bug) 100.0%, ピータン (Pi-Tan) 12.9%, 繰術燐鋭 (Puppet-Art Wisp Elite) 12.9%, オチュー (Ochu) 3.5%, …) |
| 000D | 封気鏡 | Qi-Sealing Mirror | 100,000 | 29,800 | Restores 80 spirit, several uses (one ally). | 6 chests, dropped by 9 monsters (ガルガ (Garuga) 100.0%, ガルガ (Garuga) 100.0%, ポロプドール (Poropu Doll) 1.2%, ナスカドール (Nazca Doll) 1.2%, …) |
| 000E | 黄金丹 | Golden Pill | 50,000 | 19,800 | Fully restores near-death state, HP and spirit (one ally). | 5 chests, dropped by 7 monsters (迅鬼 (Swift Demon) 100.0%, 石爪 (Stone Claw) 3.5%, レアスティグ (Reastig) 3.5%, ゴーラン (Goran) 0.8%, …) |
| 000F | 重撃の奥義書 | Heavy-Strike Secret Book | 3,600 | 1,800 | In battle: allows consecutive attacks. In game: 「必ず連続攻撃ができる」 | 1 shop, 14 chests, 1 event |
| 0010 | 多福扇 | Fortune Fan | 42,000 | 18,000 | In battle: double EXP and money on victory. | 11 chests, 2 events |
| 0011 | 縛糸 | Binding Thread | 100 | 50 | In battle: stiffens one enemy. In game: 「敵を硬直させる」 | 2 shops, 10 chests |
| 0012 | 鏡蠱の卵 | Mirror-Insect Egg | 36,000 | 18,000 | Use at the magic circle in the beast-acquisition place to learn the special art Mirror-Insect. | 6 chests |
| 0013 | 走鱗の卵 | Running-Scale Egg | 62,000 | 31,000 | Use at the magic circle in the beast-acquisition place to learn the special art Running-Scale. | 4 chests |
| 0014 | 金のなる木 | Money Tree | 14,400 | 7,200 | In battle: double money on victory. In game: 「戦闘中使うと倍の所持金が もらえる」 | 2 shops, 3 chests, 1 event, dropped by 6 monsters (バーウィ (Barwi) 2.0%, キルフィ (Kilfi) 2.0%, ダブゥ (Dabu) 2.0%, 森老王 (Forest Elder King) 2.0%, …) |
| 0015 | 練打の書 | Book of Drilled Strikes | 480 | 240 | In battle: raises attack. In game: 「戦闘中使うと攻撃力が上がる」 | 5 shops, 22 chests, dropped by 11 monsters (雷獄堕 (Thunder-Hell Fallen) 100.0%, 邪怪王 (Evil Strange King) 6.6%, 雷醜 (Thunder Ugly One) 6.6%, 崩衝王 (Collapsing-Strike King) 6.6%, …) |
| 0016 | 助速の書 | Book of Speed Assist | 480 | 240 | In battle: raises agility. In game: 「戦闘中使うと機動力が上がる」 | 5 shops, 33 chests, dropped by 9 monsters (一眼閃鬼 (One-Eyed Flash Demon) 100.0%, ハーピィ (Harpy) 3.5%, スクブス (Succubus) 3.5%, イナンナ (Inanna) 3.5%, …) |
| 0017 | 身羅の書 | Book of Body Net | 480 | 240 | In battle: raises defense. In game: 「戦闘中使うと防御力が上がる」 | 5 shops, 25 chests, dropped by 12 monsters (ガナオン (Ganaon) 100.0%, 痺鼠頭 (Paralysis Rat-Head) 3.5%, 赤鼠頭 (Red Rat-Head) 3.5%, 怒霊 (Wrathful Spirit) 3.5%, …) |
| 0018 | 土爪の卵 | Earth-Claw Egg | 24,000 | 12,000 | Use at the magic circle in the beast-acquisition place to learn the special art Earth-Claw. Obtaining it sets flag 0x01A8. | 3 chests, 11 events |
| 0019 | 風爪の卵 | Wind-Claw Egg | 92,000 | 46,000 | Use at the magic circle in the beast-acquisition place to learn the special art Wind-Claw. | 3 chests, 1 event |
| 001A | 光牙の卵 | Light-Fang Egg | 134,000 | 67,000 | Use at the magic circle in the beast-acquisition place to learn the special art Light-Fang. | 3 chests |
| 001B | 雷蛇の卵 | Thunder-Serpent Egg | 248,000 | 124,000 | Use at the magic circle in the beast-acquisition place to learn the special art Thunder-Serpent. | 3 chests |
| 001C | 憑獣卵 | Possessing-Beast Egg | - | - | Not given anywhere in the scripts (unused). Has its own use script (RAM 0x174D2), shared with nothing else. | - |
| 001D | 天人の羽根 | Celestial Feather | 1,200 | 600 | On the map: return to the last saved town. In game: 「最後にセーブした町や村に戻る」 | 15 shops, 3 chests |
| 001E | 地虫 | Earthworm | 200 | 100 | Return to the dungeon entrance (not usable everywhere). In game: 「ダンジョンの入口に戻る」 | 16 shops, 13 chests, dropped by 4 monsters (鎌双掌 (Scythe Twin-Palms) 1.2%, 鎌鬼 (Scythe Demon) 1.2%, 鎌溶 (Scythe Melt) 1.2%, 鎌氷風 (Scythe Ice-Wind) 1.2%) |
| 001F | 退魔の鈴 | Demon-Banishing Bell | 1,400 | 700 | On the map: no enemies for a while. In game: 「少しの間、敵と出会わなくなる」 | 6 shops, 5 chests |
| 0020 | 妖魔寄せの書 | Book of Demon Summoning | 8,000 | 800 | On the map: makes enemy encounters more likely. In game: 「瞬時に敵を呼び寄せる」 | 2 shops, 8 chests |
| 0021 | 携帯電話 | Mobile Phone | 100,000 | 6,800 | Same effect as the spell Transfer; can call the storage depot. | 11 chests |
| 0022 | 練金術師の書 | Alchemist's Book | 300,000 | 150,000 | Duplicates items other than special items and medicines. | 8 chests |
| 0023 | 宝石 | Gemstone | 200 | 200 | Key-type item with no use. Found in a chest on MAP86 (job 6). | 1 chest |
| 0024 | 浮走石 | Floating-Walk Stone | 800 | 400 | No damage from damage floors. In game: 「地上を浮いて移動できる」 | 2 shops, 6 chests |
| 0025 | 十万度量修行書 | Training Manual (100,000 measures) | 100,000 | 100 | On the map: +100000 EXP. In game: 「移動時に使うと経験値が １０００００上がる」 | 1 shop, 9 chests |
| 0026 | 一千度量修行書 | Training Manual (1,000 measures) | 100 | 100 | On the map: +1000 EXP. | 6 chests |
| 0027 | 五千度量修行書 | Training Manual (5,000 measures) | 100 | 100 | On the map: +5000 EXP. | 11 chests, 1 event |
| 0028 | 一万度量修行書 | Training Manual (10,000 measures) | 100 | 100 | On the map: +10000 EXP. | 66 chests |
| 0029 | パスポート | Passport | - | - | Allows travel between airports. | - |
| 002A | 鬼眼王の絵 | Picture of the Demon-Eye King | 100 | 50 | Used to escape the curse demon's hideout. Obtaining it sets flag 0x0530. | 2 events |
| 002B | 祭壇探知機 | Altar Detector | 100 | 50 | At an altar, shows who is using it. | 1 event |
| 002C | 紹介状 | Letter of Introduction | 100 | 50 | Lets you into the Huang mansion. | 1 event |
| 002D | うまいラーメン | Tasty Ramen | 300 | 150 | Obtained at the "tasty restaurant". | 1 event |
| 002E | マスターキー | Master Key | 100 | 50 | Opens the "never-opened room" of the Huang mansion. Obtaining it sets flag 0x014A. | 10 events |
| 002F | 人間の像 | Human Statue | 100 | 50 | Statue needed for the humanization rite; other uses unknown. Obtaining it sets flag 0x012F. | 2 events |
| 0030 | 鍵束 | Key Ring | 100 | 50 | Opens a closed door in Royal Soara. | 1 event |
| 0031 | 小部屋の鍵 | Small-Room Key | 100 | 50 | Opens a closed door in Royal Soara. | 1 event |
| 0032 | うんちゃら | "Unchara" (Unkara) | 7,000 | 3,500 | Quest item possessed by the Forest Old Man demon (Nanning area, battle drop); hand to Gen Roshi (EV00106) for the Shrine Key (0033). | dropped by 1 monster (森老人 (Forest Old Man) 12.9%) |
| 0033 | ほこらの鍵 | Shrine Key | 100 | 50 | Lets you into the shrine north of Nanning. | 2 events |
| 0034 | 古文書 | Ancient Document | 100 | 50 | Instruction sheet that came with the three-eye-pattern incense burner. | 1 event |
| 0035 | ユマの工具 | Yuma's Tools | 100 | 50 | Needed to obtain Yuma's copper key. Obtaining it sets flag 0x0413. | 4 events |
| 0036 | ユマの銅の鍵 | Yuma's Copper Key | 100 | 50 | Opens the back entrance of the Possessed-Demon Palace. | 2 events |
| 0037 | ユマの銀の鍵 | Yuma's Silver Key | 100 | 50 | Opens the old king's room in the palace. | 2 events |
| 0038 | ユマの金の鍵 | Yuma's Gold Key | 100 | 50 | Opens Garuga's room in the palace. Obtaining it sets flag 0x0427. | 2 events |
| 0039 | 表裏の鍵 | Front-and-Back Key | 100 | 50 | Opens the entrance door of the Demon Tier Tower. Obtaining it sets flag 0x0283. | 1 event |
| 003A | 奥義の巻物 | Secret-Art Scroll | 100 | 50 | Needed for Meisei to learn the special art "Rumbling Kick". Obtaining it sets flag 0x1241. | 1 chest |
| 003B | 学生パイの写真 | Photo of Pai as a Student | 100 | 50 | Photo of Pai from a Japanese magazine (needed to search for Pai). | 1 event |
| 003C | 金ピカの壺 | Gleaming Gold Pot | 100 | 50 | Take it to Grandpa Tsubo to borrow a boat. | 1 event |
| 003D | シヴァの爪 | Shiva's Claw | 100 | 50 | Draws out the Three-Eyed's power while keeping his personality sealed. Obtaining it sets flag 0x02CD. | 4 events |
| 003E | ディスコの鍵 | Disco Key | 100 | 50 | Opens the Harajuku disco door. | 1 event |
| 003F | 化蛇の涙 | Tear of the Serpent Spirit | 100 | 50 | Tool for dissolving a (OCR-garbled) curse/seal. | 1 event |
| 0040 | 飞腭の封印呪符 | Feike's Sealing Talisman | 100 | 50 | Given by the elder of the snake island village (EV000F6). Use it in front of the sealed chest in Jusendou to break the seal and free Feike (飞腭). Has its own use script (RAM 0x17720). | 1 event |
| 0041 | 魔天三十二禍図 | Diagram of the 32 Calamities of the Demon Heavens | 100 | 50 | Not kept as an item: each of the 32 pieces is burned as soon as it is found (flags 0x1340-0x135F) and adds 1 to the counter byte of flag 0x1320. The hermit Ryo Seisen (呂醒仙人, EV000B6, MAP2E/75) trades the count for rewards: 32 pieces 時空の刀, 31 破魔の手甲, 30 癒しの杖, 27+ 大地の衣, 23+ 青狼の爪, 20+ 五千度量修行書, 15+ 導師の石, 6+ 多福扇, 3+ 還魂の霊薬 (each reward costs that many pieces). | - |
| 0042 | パイの写真 | Photo of Pai | 100 | 50 | Needed to search for Pai. | 1 event |
| 0043 | 壊れた杖 | Broken Staff | 100 | 50 | The staff Takuhi was in. Obtaining it sets flag 0x1200. | 1 chest |
| 0044 | タクヒの杖 | Takuhi's Staff | 100 | 50 | Contains the summon beast Takuhi. | 3 events |
| 0045 | 貴羅の石版 | Kira's Stone Tablet | 100 | 50 | Opens a closed door in the Ryumon Grottoes. Obtaining it sets flag 0x0588. | 1 chest |
| 0046 | 昆明ガイド | Kunming Guide | 100 | 50 | Kunming travel guide; there is one each for Pai and Yakumo. | 1 event |
| 0047 | ダヌパァの鍵 | Danupa's Key | 100 | 50 | Opens the entrance door of the Three-Eyed's Great Passage. | 1 event |
| 0048 | 封印の壺 | Sealed Vase (cursed jar) | 100 | 50 | Ningbo (EV00059): Homura hands it over after the jar-thief scene; the shopkeeper takes it back (op 61) and sends you for the Seven-Soar Necklace (10B6) for the Twin Swords (10A9). No text-script give op: set by actor script/battle. | - |
| 0049 | 通行証 | Pass (1) | 100 | 50 | Needed to use the instant-teleport relief to New Kikan Castle. | - |
| 004A | 通行証 | Pass (2) (same record as 0049) | 100 | 50 | Needed to use the instant-teleport relief to New Kikan Castle. | 1 event |
| 004B | 道標の札 | Signpost Tag | 100 | 50 | Needed to enter the town of Pitori. | 1 event |
| 004C | ナパルバへの文 | Letter to Naparuba | 100 | 50 | Letter addressed to Naparuba at Gal Temple. | 9 events |
| 004D | 封印の小ビン | Small Sealing Bottle | 100 | 50 | Give it to a certain person in Kunming and...?. Obtaining it sets flag 0x0528. | 3 events |
| 004E | 紋章 | Crest | 100 | 50 | Needed to enter the Three-Eyed Meditation Cave. Obtaining it sets flag 0x0658. | 1 chest |
| 004F | マドゥライの玉 | Madurai Orb | 100 | 50 | Key item. Found in a chest in the storyteller village (MAP2A). Used at the six barrier shrines to absorb the pots' power (flags 0x070C-0x0711). Obtaining it sets flag 0x070B. | 1 chest |
| 0050 | 人間の像 | Human Statue (2) | 100 | 50 | Second copy of the human statue. Found in a chest on Royal Soarer floors 17+ (MAP0B). Obtaining it sets flag 0x01DD. | 1 chest |
| 0051 | 像のかけら | Statue Fragment | 100 | 50 | Plot item held before the Royal Soarer boss scene; Benares takes it (EV00042 op 61). Give op not in the text script. | - |
| 0052 | 崩守の書 | Book of Collapsing Guard | 260 | 130 | In battle: lowers enemy defense. | 23 chests, dropped by 3 monsters (現在未使用 ((Currently unused)) 3.5%, 合掌獣 (Praying-Hands Beast) 3.5%, 光掌獣 (Light-Palm Beast) 3.5%) |
| 0053 | 聖堂への鍵 | Sanctuary Key (1) | 100 | 50 | Sanctuary key (one of four copies). Found hidden in the great temple (EV00099). Obtaining it sets flag 0x0626. | - |
| 0054 | 聖堂への鍵 | Sanctuary Key (2) (same record as 0053) | 100 | 50 | Sanctuary key, copy 2. Obtaining it sets flag 0x0626. | - |
| 0055 | 聖堂への鍵 | Sanctuary Key (3) (same record as 0053) | 100 | 50 | Sanctuary key, copy 3. Obtaining it sets flag 0x0626. | - |
| 0056 | 聖堂への鍵 | Sanctuary Key (4) (same record as 0053) | 100 | 50 | Sanctuary key, copy 4: 「なんと！聖堂の鍵が隠してあった！」 (examine spot in the great temple, EV00099-9B). Obtaining it sets flag 0x0626. | 3 events |
| 0057 | 引換券 | Exchange Voucher | 100 | 50 | Not given anywhere in the scripts (unused). | - |
| 0058 | 香炉 | Incense Burner | 100 | 50 | Key that opens the Kunlun leading to the holy land. | 2 chests, 1 event |
| 0059 | ゼナのハンドル | Zena's Handle | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from the World GP Cup. No use. | 1 event |
| 005A | ガンダーラ全集 | Complete Works of Gandhara | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from the Sunrise Grand Prix. No use. | 1 event |
| 005B | さくら肉１年分 | One Year's Supply of Horse Meat | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from the MRA (Macau Racing Association). No use. | 1 event |
| 005C | マルハチふとん | Maruhachi Futon | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from the International Sumo Association. No use. | 1 event |
| 005D | イノチのパンツ | Inochi's Underpants | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from the Pro Race Association. No use. | 1 event |
| 005E | ＣＤ軍歌の全て | The Complete CD of Military Songs | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from the World Fighter Plane Association. No use. | 1 event |
| 005F | リエのふんどし | Rie's Loincloth | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from an idol agency. No use. | 1 event |
| 0060 | ガンマのカギ | Gamma's Key | 20 | 10 | Joke prize from the Macau dog race (EV0003A), from the LYC building Ota office. No use. | 1 event |
| 0061 | 蜘蛛の姿焼き | Whole Roast Spider | 20 | 10 | In-game description: restores 30 HP to one ally, "tasty". Uses the same script as the healing pills. In game: 「味方一人のＨＰを３０回復 おいしい」 | 1 shop |
| 0062 | タクヒの杖 | Takuhi's Staff (2) | 100 | 50 | Second copy of Takuhi's staff (no reference found in the scripts). | - |
| 0063 | リンドへの鍵 | Key to Lind | 100 | 50 | Given by the pessimist old man in Kunming (EV0008D). Opens the way to Lind. | 1 event |
| 0064 | 老邸の鍵 | Old Mansion Key | 100 | 50 | Job 6: given by Mr Lao's secretary (EV0003E). Opens the Lao mansion. | 1 event |
| 0065 | 冥送符の書 | Book of Underworld-Send Talisman | 100 | 50 | On the map: "use" to learn the talisman art Underworld-Send. | 2 chests |
| 0066 | 死計符の書 | Book of Death-Count Talisman | 100 | 50 | On the map: "use" to learn the talisman art Death-Count. | 2 chests |
| 0067 | 全滅符の書 | Book of Annihilation Talisman | 100 | 50 | On the map: "use" to learn the talisman art Annihilation. | 2 chests |
| 0068 | 枯衰符の書 | Book of Withering Talisman | 100 | 50 | On the map: "use" to learn the talisman art Withering. | 2 chests |
| 0069 | 破結符の書 | Book of Bond-Breaking Talisman | 100 | 50 | On the map: "use" to learn the talisman art Bond-Breaking. | dropped by 1 monster (迅鬼 (Swift Demon) 100.0%) |
| 006A | 復仙符の書 | Book of Immortal-Restoring Talisman | 100 | 50 | On the map: "use" to learn the talisman art Immortal-Restoring. | 1 chest |
| 006B | 加護符の書 | Book of Protection Talisman | 100 | 50 | On the map: "use" to learn the talisman art Protection. | 4 chests |
| 006C | 妙効符の書 | Book of Wondrous-Effect Talisman | 100 | 50 | On the map: "use" to learn the talisman art Demon-Banishing (guidebook: 退妖符の書; ROM name: 妙効符の書). | - |
| 006D | 氷刹符の書 | Book of Ice-Demon Talisman | 100 | 50 | On the map: "use" to learn the talisman art Ice-Demon. | 1 chest |
| 006E | 黒嵐符の書 | Book of Black-Storm Talisman | 100 | 50 | On the map: "use" to learn the talisman art Black-Storm. | 1 chest |
| 006F | 変な人形 | Strange Doll | 100 | 50 | Job 2: found in a chest on MAP81; taken in the Rinki scene. Obtaining it sets flag 0x0A05. | 1 chest |
| 0070 | 生命の紅水晶 | Crimson Crystal of Life | 100 | 50 | Lost Treasure side quest (EV0003B): obtained from the merchant Balrara; show it to the Old King. Obtaining it sets flag 0x0A05. | 1 event |
| 0071 | ＧＧホワイト | GG White | 8,000 | 8,000 | Job 3: reward from Jianjian (EV00026) after the prayers. Obtaining it sets flag 0x0A05. | 1 event |
| 0072 | 古い日記 | Old Diary | 1,000 | 1,000 | Job 4: found in the lodger's room (EV00039), shown to the policeman. Obtaining it sets flag 0x0A05. | 1 event |
| 0073 | タムの写真 | Photo of Tam | 1,000 | 1,000 | Job 4: given after Tam is unmasked (EV00039), shown to the witness. Obtaining it sets flag 0x0A05. | 1 event |
| 0074 | 昆明ガイド | Kunming Guide (2) | 100 | 50 | Second Kunming guide, given by Long at Yougekisha before Tibet (EV00020). | 1 event |

## Weapons (71)

| Hex | Japanese | English | Kind | Buy | Sell | Stats and data (PRG) | Effect | Where found |
|---|---|---|---|---|---|---|---|---|
| 1000 | 革手袋 | Leather Gloves (variant 0, sold in shops) | Fist | 210 | 100 | Atk +8; Equip: Yakumo, Ling Ling, Meixing |  | 1 shop, 1 chest |
| 1001 | 革手袋 | Leather Gloves (same record as 1000) | Fist | 210 | 100 | Atk +8; Equip: Yakumo, Ling Ling, Meixing |  | - |
| 1002 | 白木の杖 | Whitewood Staff | Staff | 160 | 80 | Atk +8; Equip: Pai |  | 1 shop |
| 1003 | ブラスナックル | Brass Knuckles | Fist | 510 | 250 | Atk +14; Equip: Yakumo, Ling Ling, Meixing |  | 1 shop, 3 chests |
| 1004 | あすなろの杖 | Hiba Cypress Staff | Staff | 430 | 210 | Atk +12; Equip: Pai |  | 1 shop |
| 1005 | 土龍の剣 | Mole-Dragon Sword | Sword | 1,240 | 620 | Atk +22; Equip: Yakumo, Gupta |  | 1 shop |
| 1006 | 鋼鉄の杖 | Steel Staff | Staff | 900 | 450 | Atk +18; Equip: Pai |  | 1 shop |
| 1007 | メタルフィスト | Metal Fist | Fist | 4,920 | 2,460 | Atk +40; Equip: Yakumo, Ling Ling, Meixing |  | 3 shops |
| 1008 | 紅蓮の杖 | Crimson Lotus Staff | Staff | 2,520 | 1,260 | Atk +28; Equip: Pai; Battle use: casts 火走 (Flame Dash); Extra attribute bytes 0000000000000008 |  | 5 shops, 1 chest |
| 1009 | リベットブロー | Rivet Blow | Fist | 7,720 | 3,860 | Atk +52; Equip: Yakumo, Ling Ling, Meixing |  | 5 shops, 1 chest |
| 100A | 氷河の杖 | Glacier Staff | Staff | 5,440 | 2,720 | Atk +44; Equip: Pai; Battle use: casts 凍砕 (Freeze Break); Extra attribute bytes 0000000000008000 |  | 5 shops, 1 chest |
| 100B | 鉄の爪 | Iron Claw | Fist | 13,560 | 6,780 | Atk +70; Equip: Yakumo, Ling Ling, Meixing |  | 5 shops, 1 chest |
| 100C | 旋風の杖 | Whirlwind Staff | Staff | 14,180 | 7,090 | Atk +58; Equip: Pai; Battle use: casts 風刃 (Wind Blade); Extra attribute bytes 0000000008000000 |  | 2 shops, 2 chests |
| 100D | 黒豹の爪 | Black Panther Claw | Fist | 21,360 | 10,680 | Atk +88; Equip: Yakumo, Ling Ling, Meixing |  | 5 shops, 1 chest |
| 100E | 炎符 | Flame Talisman | Talisman (符) | 22,140 | 11,070 | Atk +74; Equip: Long, Haan |  | 6 shops |
| 100F | トカレフ | Tokarev | Gun | 29,700 | 14,850 | Atk +86; Equip: Ling Ling, Jake |  | 1 shop |
| 1010 | 泰山鳴動符 | Mount Tai Tremor Talisman | Talisman (符) | 27,540 | 13,770 | Atk +82; Equip: Long, Haan |  | 7 shops |
| 1011 | 飛燕の爪 | Flying Swallow Claw | Fist | 39,240 | 19,620 | Atk +98; Equip: Yakumo, Ling Ling, Meixing |  | 1 shop |
| 1012 | 癒しの杖 | Healing Staff | Staff | 26,000 | 13,000 | Atk +76; Equip: Pai; Battle use: casts 小癒 (Minor Heal) |  | 2 shops, 1 event |
| 1013 | ウッズマン | Woodsman | Gun | 44,600 | 22,300 | Atk +100; Equip: Ling Ling, Jake |  | 1 shop |
| 1014 | 月光霊撃符 | Moonlight Spirit-Strike Talisman | Talisman (符) | 36,200 | 18,100 | Atk +90; Equip: Long, Haan |  | 1 shop |
| 1015 | 妖刀正宗 | Demon Blade Masamune | Sword | 61,200 | 30,600 | Atk +118; Equip: Yakumo, Gupta; Battle use: casts 瞬光 (Flash); Extra attribute bytes 0000000008000000 |  | 1 shop |
| 1016 | 雷鳴の杖 | Thunder Staff | Staff | 36,800 | 18,400 | Atk +92; Equip: Pai; Battle use: casts 雷刃 (Thunder Blade); Extra attribute bytes 0000000000008000 |  | 1 shop |
| 1017 | ワルサーＰ３８ | Walther P38 | Gun | 61,600 | 30,800 | Atk +120; Equip: Ling Ling, Jake |  | 1 shop |
| 1018 | 金鳳の剣 | Golden Phoenix Sword | Sword | 82,400 | 41,200 | Atk +140; Equip: Yakumo, Gupta |  | 1 shop |
| 1019 | 黒龍砲水符 | Black Dragon Water-Cannon Talisman | Talisman (符) | 59,600 | 29,800 | Atk +118; Equip: Long, Haan |  | 2 shops |
| 101A | 白虎の爪 | White Tiger Claw | Fist | 94,800 | 47,400 | Atk +150; Equip: Yakumo, Ling Ling, Meixing |  | 1 shop, 1 chest |
| 101B | ４４オートマグ | .44 Auto Mag | Gun | 80,000 | 40,000 | Atk +138; Equip: Ling Ling, Jake |  | 2 shops |
| 101C | 対馬潮流符 | Tsushima Current Talisman | Talisman (符) | 70,800 | 35,400 | Atk +130; Equip: Long, Haan |  | 1 shop, 1 chest |
| 101D | 不知火の杖 | Shiranui Staff | Staff | 52,800 | 26,400 | Atk +112; Equip: Pai |  | 2 shops, 1 chest |
| 101E | 護身ナイフ | Self-Defense Knife | Knife | 83,800 | 41,900 | Atk +142; Equip: Haan |  | 1 shop |
| 101F | 赤龍の爪 | Red Dragon Claw | Fist | 115,000 | 57,500 | Atk +168; Equip: Yakumo, Ling Ling, Meixing |  | 2 shops |
| 1020 | 流星の杖 | Meteor Staff | Staff | 64,200 | 32,100 | Atk +126; Equip: Pai; Battle use: casts 風裂斬 (Wind Rend) |  | 1 shop |
| 1021 | ブラッドソード | Blood Sword | Sword | 129,000 | 64,500 | Atk +178; Equip: Yakumo, Gupta |  | 2 shops, 1 chest |
| 1022 | 憑猫装具 | Possessing-Cat Gear | Hyouma gear (憑魔装具) | 68,500 | 100 | Atk +184; Equip: Gupta |  | 1 chest |
| 1023 | 金剛の杖 | Vajra Staff | Staff | 72,800 | 36,400 | Atk +134; Equip: Pai |  | 1 shop |
| 1024 | 斬妖剣 | Demon-Slaying Sword | Sword | 151,800 | 75,900 | Atk +196; Equip: Yakumo, Gupta |  | 1 shop, 2 chests |
| 1025 | 紫水晶の杖 | Amethyst Staff | Staff | 89,000 | 44,500 | Atk +150; Equip: Pai |  | 1 shop, 1 chest |
| 1026 | 憑豹装具 | Possessing-Leopard Gear | Hyouma gear (憑魔装具) | 80,000 | 110 | Atk +202; Equip: Gupta |  | 1 chest |
| 1027 | 練銀の剣 | Refined Silver Sword | Sword | 167,200 | 83,600 | Atk +206; Equip: Yakumo, Gupta; Battle use: casts 裂斬光 (Rending Light) |  | 1 shop |
| 1028 | 憑狼装具 | Possessing-Wolf Gear | Hyouma gear (憑魔装具) | 88,000 | 120 | Atk +212; Equip: Gupta |  | 1 chest |
| 1029 | 裁きの杖 | Staff of Judgment | Staff | 98,800 | 49,400 | Atk +160; Equip: Pai |  | 1 shop |
| 102A | 光陰の剣 | Sword of Fleeting Time | Sword | 183,600 | 91,800 | Atk +218; Equip: Yakumo, Gupta |  | 1 shop |
| 102B | 憑虎装具 | Possessing-Tiger Gear | Hyouma gear (憑魔装具) | 94,500 | 130 | Atk +222; Equip: Gupta |  | 2 chests |
| 102C | 純銀のナイフ | Pure Silver Knife | Knife | 142,800 | 71,400 | Atk +192; Equip: Haan |  | 1 shop |
| 102D | 電光石火の剣 | Lightning-Flash Sword | Sword | 204,000 | 102,000 | Atk +232; Equip: Yakumo, Gupta |  | 1 shop |
| 102E | ラピスの杖 | Lapis Staff | Staff | 114,800 | 57,400 | Atk +174; Equip: Pai |  | 1 shop |
| 102F | 真空拳 | Vacuum Fist | Special fist | 178,400 | 89,200 | Atk +216; Equip: Ling Ling, Meixing |  | 1 shop |
| 1030 | 破砕符 | Shattering Talisman | Talisman (符) | 164,000 | 82,000 | Atk +208; Equip: Long, Haan |  | 1 shop |
| 1031 | 憑龍装具 | Possessing-Dragon Gear | Hyouma gear (憑魔装具) | 109,000 | 140 | Atk +240; Equip: Gupta |  | 1 chest |
| 1032 | 聖剣 | Holy Sword | Sword | 232,000 | 116,000 | Atk +250; Equip: Yakumo, Gupta |  | 1 shop |
| 1033 | 裂地の杖 | Earth-Splitting Staff | Staff | 135,000 | 67,500 | Atk +190; Equip: Pai |  | 1 shop |
| 1034 | オーラナックル | Aura Knuckle | Special fist | 180,800 | 90,400 | Atk +220; Equip: Ling Ling |  | 1 shop |
| 1035 | 憑鳳装具 | Possessing-Phoenix Gear | Hyouma gear (憑魔装具) | 120,000 | 150 | Atk +254; Equip: Gupta |  | 2 chests |
| 1036 | 蝶のナイフ | Butterfly Knife | Knife | 181,600 | 90,800 | Atk +222; Equip: Haan |  | 1 shop |
| 1037 | 覇王の剣 | Sword of the Overlord | Sword | 277,200 | 138,600 | Atk +262; Equip: Yakumo |  | 1 shop |
| 1038 | 賢者の杖 | Sage's Staff | Staff | 155,200 | 77,600 | Atk +206; Equip: Pai; Battle use: casts 爆風崩 (Blast Crash) |  | 1 shop |
| 1039 | サイコハンド | Psycho Hand | Special fist | 222,000 | 111,000 | Atk +246; Equip: Ling Ling |  | 1 shop |
| 103A | 聖光神符 | Holy-Light Divine Talisman | Talisman (符) | 96,300 | 10 | Atk +230; Equip: Haan |  | 1 chest |
| 103B | 憑魔の宝刀 | Treasure Sword of Possessing Demons | Sword | 126,000 | 10 | Atk +260; Equip: Gupta |  | 1 chest |
| 10A1 | 封魔の刀 | Demon-Sealing Sword | Sword | 8,500 | 4,250 | Atk +60 Def +14; Equip: Yakumo |  | 4 events |
| 10A2 | マドゥライの剣 | Madurai Sword | Sword | - | 10 | Atk +270; Equip: Yakumo |  | 1 chest |
| 10A3 | 時空の刀 | Sword of Time and Space | Sword | - | 650,000 | Atk +510; Equip: Yakumo; Battle use: casts 雷撃波 (Thunder Wave) |  | 1 event |
| 10A6 | Ｊスペシャル | J Special | Gun | 176,500 | 88,250 | Atk +274; Equip: Jake |  | 1 shop |
| 10A7 | 青狼の爪 | Blue-Wolf Claw | Fist | 85,000 | 42,500 | Atk +154; Equip: Yakumo, Pai, Meixing |  | 1 event |
| 10A8 | 破魔の手甲 | Demon-Breaking Gauntlets | Fist | 34,000 | 17,000 | Atk +254; Equip: Yakumo, Ling Ling, Meixing |  | 1 event |
| 10A9 | 破邪鬼の双刀 | Twin Swords of the Evil-Breaking Demon | Sword | 126,000 | 63,000 | Atk +168; Equip: Yakumo |  | 1 event |
| 10AB | 聖魔の杖 | Staff of the Holy Demon | Staff | - | 10 | Atk +244; Equip: Pai | Key to Kunlun. Receiving it sets flags 0x0018 and 0x065B (RAM 0x12CB4). | 1 chest |
| 10AC | 革手袋 | Leather Gloves (placeholder 1) (same record as 1000) | Fist | 210 | 100 | Atk +8; Equip: Yakumo, Ling Ling, Meixing |  | - |
| 10AD | 革手袋 | Leather Gloves (placeholder 2) (same record as 1000) | Fist | 210 | 100 | Atk +8; Equip: Yakumo, Ling Ling, Meixing |  | - |
| 10AE | 革手袋 | Leather Gloves (placeholder 3) (same record as 1000) | Fist | 210 | 100 | Atk +8; Equip: Yakumo, Ling Ling, Meixing |  | - |

## Body armour (47)

| Hex | Japanese | English | Buy | Sell | Stats and data (PRG) | Effect | Where found |
|---|---|---|---|---|---|---|---|
| 103C | Ｇジャン | Denim Jacket | 220 | 110 | Def +12; Equip: all |  | 1 shop |
| 103D | チベット服 | Tibetan Clothes | 700 | 350 | Def +30; Equip: Pai, Ling Ling, Meixing, Gupta |  | 1 shop |
| 103E | 革のジャケット | Leather Jacket | 560 | 280 | Def +18; Equip: all |  | 1 shop, 1 chest |
| 103F | 拳法着 | Kung-Fu Gi | 740 | 370 | Def +40; Equip: Ling Ling, Meixing |  | 1 shop |
| 1040 | 人民服 | People's Suit (Mao suit) | 720 | 360 | Def +22; Equip: all |  | 1 shop |
| 1041 | 迷彩服 | Camouflage Fatigues | 960 | 480 | Def +32; Equip: Yakumo, Gupta, Jake |  | 3 shops, 2 chests |
| 1042 | 武闘服 | Martial Arts Outfit | 3,240 | 1,620 | Def +66; Equip: Ling Ling, Meixing |  | 5 shops |
| 1043 | 薄絹の衣 | Thin Silk Robe | 1,680 | 840 | Def +88; Equip: Pai |  | 5 shops |
| 1044 | プロテクター | Protector | 1,480 | 740 | Def +42; Equip: Yakumo, Gupta, Jake |  | 5 shops, 1 chest |
| 1045 | チャイナドレス | Chinese Dress | 2,920 | 1,460 | Def +90; Equip: Pai, Ling Ling, Meixing, Gupta |  | 5 shops, 1 chest |
| 1046 | レザースーツ | Leather Suit | 2,760 | 1,380 | Def +60; Equip: Yakumo, Gupta, Jake |  | 5 shops |
| 1047 | 九星拳法着 | Nine-Star Kung-Fu Gi | 8,080 | 4,040 | Def +100; Equip: Ling Ling, Meixing |  | 4 shops |
| 1048 | 風水師の衣 | Feng Shui Master's Robe | 9,210 | 4,600 | Def +114; Equip: Long, Haan |  | 4 shops |
| 1049 | 涼風の御衣 | Cool-Breeze Robe | 5,160 | 2,580 | Def +130; Equip: Pai |  | 4 shops, 1 chest |
| 104A | 神威の装束 | Divine-Might Attire | 14,940 | 7,470 | Def +108; Equip: Ling Ling, Meixing |  | 1 shop, 1 chest |
| 104B | チェーンメイル | Chain Mail | 6,650 | 3,320 | Def +66; Equip: Yakumo, Gupta, Jake |  | 1 shop, 1 chest |
| 104C | 舞踏服 | Dance Costume | 11,480 | 5,740 | Def +112; Equip: Pai, Ling Ling, Meixing, Gupta |  | 1 shop |
| 104D | 陰陽道衣 | Yin-Yang Robe | 25,000 | 12,500 | Def +138; Equip: Long, Haan |  | 1 shop, 1 chest |
| 104E | 霊波の衣 | Spirit-Wave Robe | 14,960 | 7,480 | Def +156; Equip: Pai |  | 1 shop |
| 104F | 疾風の武闘服 | Gale Martial Outfit | 26,000 | 13,000 | Def +126; Equip: Ling Ling, Meixing |  | 1 shop |
| 1050 | 五行道衣 | Five-Elements Robe | 32,000 | 16,000 | Def +150; Equip: Long, Haan |  | 1 shop, 1 chest |
| 1051 | 鋼鉄の胸当て | Steel Breastplate | 12,780 | 6,390 | Def +82; Equip: Yakumo, Gupta, Jake |  | 1 shop, 1 chest |
| 1052 | 仙人の服 | Immortal's Clothes | 38,400 | 19,200 | Def +164; Equip: Long, Haan |  | 1 shop |
| 1053 | 九紋龍の武闘着 | Nine-Dragon Martial Outfit | 36,600 | 18,300 | Def +146; Equip: Ling Ling, Meixing |  | 1 shop |
| 1054 | 若草の御衣 | Young-Grass Robe | 22,800 | 11,400 | Def +188; Equip: Pai |  | 1 shop |
| 1055 | 蒼竜の武闘服 | Azure Dragon Martial Outfit | 43,000 | 21,500 | Def +158; Equip: Ling Ling, Meixing |  | 1 shop |
| 1056 | 鉄冠子の衣 | Tiegua Zi's Robe | 48,800 | 24,400 | Def +182; Equip: Long, Haan |  | 2 shops |
| 1057 | 子龍の革服 | Zilong's Leather Garb | 18,900 | 9,450 | Def +110; Equip: Yakumo, Gupta, Jake |  | 3 shops |
| 1058 | サリー | Sari | 30,400 | 15,200 | Def +162; Equip: Pai, Ling Ling, Meixing, Gupta |  | 3 shops |
| 1059 | 氷波のかたびら | Ice-Wave Light Robe | 26,280 | 13,140 | Def +136; Equip: Yakumo, Gupta, Jake |  | 1 shop, 1 chest |
| 105A | 防弾チョッキ | Bulletproof Vest | 29,160 | 14,580 | Def +142; Equip: Yakumo, Gupta, Jake |  | 1 shop |
| 105B | 大地の衣 | Robe of the Earth | 43,200 | 21,600 | Def +226; Equip: Pai |  | 1 shop, 2 events |
| 105C | 摩利支天の祝着 | Marici's Festive Garb | 34,020 | 17,010 | Def +146; Equip: Yakumo, Gupta, Jake |  | 1 shop, 2 chests |
| 105D | 紫の法衣 | Purple Vestments | 101,200 | 50,600 | Def +228; Equip: Long, Haan |  | 1 shop |
| 105E | 妖邪の天着 | Demon Heaven Garment | 38,520 | 19,260 | Def +156; Equip: Yakumo, Gupta, Jake |  | 1 shop, 1 chest |
| 105F | 妖女精の羽衣 | Fairy Feather Robe | 56,800 | 28,400 | Def +250; Equip: Pai |  | 1 shop |
| 1060 | スカンダの装束 | Skanda's Attire | 99,400 | 49,700 | Def +216; Equip: Ling Ling, Meixing |  | 1 shop |
| 1061 | 望楼のかたびら | Watchtower Light Robe | 48,600 | 24,300 | Def +176; Equip: Yakumo, Gupta, Jake |  | 1 shop |
| 1062 | 魔導士の服 | Mage's Clothes | 131,600 | 65,800 | Def +250; Equip: Long, Haan |  | 1 shop |
| 1063 | 光波の古着 | Light-Wave Old Clothes | 54,000 | 27,000 | Def +190; Equip: Yakumo, Gupta, Jake |  | 1 shop |
| 1064 | 流星の御衣 | Meteor Robe | 73,000 | 36,500 | Def +274; Equip: Pai |  | 1 shop |
| 1065 | 真紅の拳法着 | Crimson Kung-Fu Gi | 128,000 | 64,000 | Def +236; Equip: Ling Ling, Meixing |  | 1 shop |
| 1066 | マドゥライの鎧 | Madurai Armor | 35,000 | 10 | Def +220; Equip: Yakumo |  | 1 chest |
| 1067 | 三只眼の聖衣 | Sacred Robe of the Three-Eyed | 40,600 | 10 | Def +284; Equip: Pai |  | 1 chest |
| 1068 | 羅漢の武服 | Arhat's Battle Garb | 71,200 | 10 | Def +244; Equip: Ling Ling, Meixing |  | 1 chest |
| 1069 | 古えの法衣 | Ancient Vestments | 80,800 | 10 | Def +264; Equip: Long, Haan |  | 1 chest |
| 106A | 憑魔の聖衣 | Sacred Robe of Possessing Demons | 35,000 | 10 | Def +224; Equip: Gupta |  | 1 chest |

## Accessories (49)

| Hex | Japanese | English | Buy | Sell | Stats and data (PRG) | Effect | Where found |
|---|---|---|---|---|---|---|---|
| 106B | 白沢の延命札 | Baize's Life-Extending Charm | 112,400 | 56,200 | Atk +30 Mob +30; Equip: all |  | 3 chests, dropped by 1 monster (マルガレーテ (Margarete) 0.8%) |
| 106C | 黄泉の黒真珠 | Black Pearl of the Underworld | 212,000 | 106,000 | Atk +76 Def +82 Mob +72; Equip: all |  | 1 chest, dropped by 1 monster (火掌獣 (Fire-Palm Beast) 0.8%) |
| 106D | 長龍の宝珠 | Jewel of the Long Dragon | 99,000 | 49,500 | Def +32 Mob +28; Equip: all |  | 3 chests, dropped by 2 monsters (蛇妖 (Serpent Spirit) 0.8%, 双火朱呆 (Twin-Fire Red Dullard) 0.8%) |
| 106E | 八坂の曲玉 | Yasaka Magatama | 158,400 | 79,200 | Equip: all |  | 4 chests |
| 106F | 聖賢の宝玉 | Gem of the Sage | 256,000 | 128,000 | Equip: all |  | 1 chest |
| 1070 | 黄銅の指輪 | Brass Ring | 30 | 10 | Atk +2; Equip: all |  | 1 shop, 1 chest |
| 1071 | ヘアバンド | Headband | 90 | 40 | Def +4; Equip: all |  | 1 shop |
| 1072 | 風水の銀鈴 | Feng Shui Silver Bell | 260 | 130 | Atk +4 Mob +4; Equip: all |  | 1 shop, 1 chest |
| 1073 | パワーリスト | Power Wrist | 600 | 300 | Atk +6 Def +6; Equip: all |  | 1 shop, 1 chest |
| 1074 | シルバーリング | Silver Ring | 1,890 | 940 | Atk +14; Equip: all |  | 5 shops, 1 chest |
| 1075 | メタルゴーグル | Metal Goggles | 1,630 | 810 | Def +14; Equip: all |  | 3 shops, 2 chests |
| 1076 | 電光の輝石 | Lightning Gemstone | 1,080 | 540 | Mob +18; Equip: all |  | 5 shops, 1 chest |
| 1077 | 白蛇の牙 | White-Snake Fang | 5,640 | 2,820 | Atk +20 Def +14; Equip: all |  | 5 shops, 1 chest |
| 1078 | 羅紗のケープ | Wool Cape | 4,170 | 2,080 | Def +22 Mob +12; Equip: all |  | 5 shops |
| 1079 | 義経の小手 | Yoshitsune's Gauntlets | 12,450 | 6,220 | Atk +24 Def +16 Mob +14; Equip: all |  | 1 shop, 1 chest |
| 107A | １８金リング | 18K Ring | 25,600 | 12,800 | Atk +40; Equip: all |  | 1 shop |
| 107B | 白銀のリボン | Silver Ribbon | 21,200 | 10,600 | Def +42; Equip: Pai, Ling Ling, Meixing, Gupta |  | 1 shop, 1 chest |
| 107C | 風魔の守札 | Fuma Amulet | 12,800 | 6,400 | Mob +48; Equip: all |  | 2 shops, 1 chest |
| 107D | 関帝の小手 | Guan Di's Gauntlets | 33,000 | 16,500 | Atk +42 Def +20; Equip: all |  | 1 shop, dropped by 1 monster (剛脚鬼 (Mighty-Leg Demon) 100.0%) |
| 107E | 白蛇の腕輪 | White-Snake Bracelet | 33,400 | 16,700 | Atk +18 Def +48 Mob +8; Equip: all |  | 2 chests |
| 107F | スカンダの靴 | Skanda's Boots | 108,000 | 54,000 | Mob +140; Equip: all |  | 2 shops, 1 chest |
| 1080 | 赤龍の牙 | Red-Dragon Fang | 59,400 | 29,700 | Atk +60; Equip: all |  | 1 shop |
| 1081 | 細氷の指輪 | Fine-Ice Ring | 50,800 | 25,400 | Def +64; Equip: all |  | 1 shop, 1 chest |
| 1082 | 闘志の小手 | Fighting-Spirit Gauntlets | 81,600 | 40,800 | Atk +66 Mob +38; Equip: all |  | 1 shop |
| 1083 | 白珠の首飾り | White-Pearl Necklace | 70,800 | 35,400 | Def +70 Mob +36; Equip: all |  | 1 shop, 1 chest |
| 1084 | チャクラバンド | Chakra Band | 80,600 | 40,300 | Atk +70; Equip: all |  | 1 shop |
| 1085 | カルマの腕輪 | Karma Bracelet | 69,600 | 34,800 | Def +76; Equip: all |  | 1 shop |
| 1086 | ギギの腕輪 | Gigi's Bracelet | 107,200 | 53,600 | Atk +76 Mob +42; Equip: all |  | 2 shops, 1 chest |
| 1087 | 陽炎のケープ | Heat-Haze Cape | 93,600 | 46,800 | Def +82 Mob +40; Equip: all |  | 2 shops |
| 1088 | 青嵐の小手 | Blue-Storm Gauntlets | 104,800 | 52,400 | Atk +80; Equip: all |  | 1 shop |
| 1089 | 水晶のティアラ | Crystal Tiara | 90,800 | 45,400 | Def +86; Equip: Pai, Ling Ling, Meixing, Gupta |  | 1 shop, 1 chest |
| 108A | アシュラの腕輪 | Ashura's Bracelet | 115,600 | 57,800 | Atk +84; Equip: all |  | 1 shop, 2 chests |
| 108B | アナンダの経文 | Ananda's Sutra | 97,200 | 48,600 | Def +90; Equip: all |  | 1 shop, 2 chests |
| 108C | 破邪の指輪 | Evil-Breaking Ring | 121,000 | 60,500 | Atk +86; Equip: all |  | 1 shop |
| 108D | 如来の数珠 | Tathagata's Prayer Beads | 103,800 | 51,900 | Def +92; Equip: all |  | 1 shop |
| 108E | クトゥフの腕輪 | Cthulhu's Bracelet | 138,400 | 69,200 | Atk +92; Equip: all |  | 1 shop, 1 chest |
| 108F | 織女のティアラ | Weaver Maiden's Tiara | 117,600 | 58,800 | Def +98; Equip: Pai, Ling Ling, Meixing, Gupta |  | 1 shop, 1 chest |
| 1090 | 紅玉の腕輪 | Ruby Bracelet | 153,600 | 76,800 | Atk +98; Equip: all |  | 1 shop |
| 1091 | クランの妖鈴 | Clan's Demon Bell | 132,400 | 66,200 | Def +104; Equip: Pai, Ling Ling, Meixing, Gupta |  | 1 shop |
| 1092 | 勇士の小手 | Hero's Gauntlets | 173,000 | 86,500 | Atk +104; Equip: all |  | 2 shops |
| 1093 | ラピスの首飾り | Lapis Necklace | 148,000 | 74,000 | Def +110; Equip: all |  | 2 shops |
| 1094 | 風神の指輪 | Wind God's Ring | 193,600 | 96,800 | Atk +110; Equip: all |  | 1 shop, 1 chest |
| 1095 | 三日月の首飾り | Crescent-Moon Necklace | 164,200 | 82,100 | Def +116; Equip: all |  | 1 shop |
| 1096 | 雷神の指輪 | Thunder God's Ring | 216,000 | 108,000 | Atk +116; Equip: all |  | 1 shop |
| 1097 | 真紅のケープ | Crimson Cape | 184,000 | 92,000 | Def +122; Equip: all |  | 1 shop |
| 1098 | ナーガの腕輪 | Naga Bracelet | 240,000 | 120,000 | Atk +122; Equip: all |  | 3 chests, dropped by 1 monster (バグナム (Bugnam) 0.8%) |
| 1099 | ナーガの護摩札 | Naga Homa Charm | 199,600 | 99,800 | Def +128; Equip: all |  | 3 chests, dropped by 1 monster (ダンガス (Dangas) 0.8%) |
| 10A4 | マドゥライの冠 | Madurai Crown | - | 10 | Atk +124 Def +124 Mob +450; Equip: Yakumo | Must be held with Madurai Sword (10A2) and Armor (1066) to receive the Madurai Mirror (10A5) from the elder (EV000AB/AC). Source not found | dropped by 1 monster (ヴァルキリー (Valkyrie) 0.8%) |
| 10AA | 魂憧鏡 | Soul-Yearning Mirror | - | - | Def +90; Equip: all | Equipping or receiving it sets flag 0x0485 (RAM 0x12C90). | 2 events |

## Protective charms (16)

| Hex | Japanese | English | Buy | Sell | Stats and data (PRG) | Effect | Where found |
|---|---|---|---|---|---|---|---|
| 109A | 縛の守り | Charm of Binding | 700 | 350 | Equip: all; Resists: stiffness weak | Protects against stiffness (weak) | 6 chests |
| 109B | 毒の守り | Charm of Poison | 700 | 350 | Equip: all; Resists: poison weak | Protects against poison (weak) | 3 chests |
| 109C | 奪の守り | Charm of Stealing | 700 | 350 | Equip: all; Resists: life drain weak, spirit drain weak | Protects against life/spirit drain (weak) | 2 chests |
| 109D | 封の守り | Charm of Sealing | 700 | 350 | Equip: all; Resists: sealing weak | Protects against sealing (weak) | 2 chests |
| 109E | 縛の御札 | Talisman of Binding | 7,000 | 3,500 | Equip: all; Resists: stiffness medium | Protects against stiffness (medium) | 1 chest |
| 109F | 毒の御札 | Talisman of Poison | 7,000 | 3,500 | Equip: all; Resists: poison medium | Protects against poison (medium) | 4 chests |
| 10A0 | 奪の御札 | Talisman of Stealing | 7,000 | 3,500 | Equip: all; Resists: life drain medium, spirit drain medium | Protects against life/spirit drain (medium) | 3 chests |
| 10A5 | マドゥライの鏡 | Madurai Mirror | - | 10 | Atk +500 Def +500 Mob +500; Equip: all; Resists: poison full, life drain full, spirit drain full, stiffness full, sealing full | Unknown in the guidebook. The record gives Atk/Def/Mob +500 each and full resistance to everything: probably a special item for the final battle. | 3 events |
| 10AF | 封の御札 | Talisman of Sealing | 7,000 | 3,500 | Equip: all; Resists: sealing medium | Protects against sealing (medium) | 2 chests |
| 10B0 | 縛の神紙 | Divine Paper of Binding | 70,000 | 35,000 | Equip: all; Resists: stiffness strong | Protects against stiffness (strong) | 1 chest |
| 10B1 | 毒の神紙 | Divine Paper of Poison | 70,000 | 35,000 | Equip: all; Resists: poison strong | Protects against poison (strong) | 1 chest |
| 10B2 | 奪の神紙 | Divine Paper of Stealing | 70,000 | 35,000 | Equip: all; Resists: life drain strong, spirit drain strong | Protects against life/spirit drain (strong) | - |
| 10B3 | 封の神紙 | Divine Paper of Sealing | 70,000 | 35,000 | Equip: all; Resists: sealing strong | Protects against sealing (strong) | 1 chest |
| 10B4 | 護身球 | Protective Orb | - | 10 | Def +120 Mob +60; Equip: Pai, Ling Ling, Meixing, Gupta |  | 1 event |
| 10B5 | 炎舞のピアス | Flame-Dance Earring | - | 10 | Atk +100 Mob +50; Equip: Pai, Ling Ling, Meixing, Gupta |  | - |
| 10B6 | 七翔の首飾り | Seven-Soar Necklace | 9,400 | 4,700 | Def +60 Mob +28; Equip: Pai |  | 1 event |

## Monster drops (all)

Sorted by item. Maps are the MAP files whose encounter tables use the monster. Scripted bosses with 32767 HP are left out.

| Item | Japanese | English | Monster | Monster (English) | Level | Chance | Maps |
|---|---|---|---|---|---|---|---|
| 0001 | 小癒丸 | Minor Healing Pill | 回針蟲 | Spinning-Needle Bug | 11 | 50.4% | 2E 55 61 |
| 0001 | 小癒丸 | Minor Healing Pill | ネルフィス | Nelfis | 8 | 25.4% | 2C 2D 30 31 76 77 7F |
| 0001 | 小癒丸 | Minor Healing Pill | ハイジャパラ | High Japara | 13 | 25.4% | 30 53 54 55 77 82 |
| 0001 | 小癒丸 | Minor Healing Pill | ジャパラ | Japara | 9 | 12.9% | 30 53 54 55 77 82 |
| 0001 | 小癒丸 | Minor Healing Pill | ヴォジャノイ | Vodyanoy | 9 | 12.9% | 00 2C 2D 2E 2F 30 31 5F 75 76 7F |
| 0001 | 小癒丸 | Minor Healing Pill | 単眼鬼 | Single-Eyed Demon | 3 | 6.6% | 0A 2C 33 36 65 6D 72 7F |
| 0001 | 小癒丸 | Minor Healing Pill | ザジル | Zajiru | 4 | 6.6% | 00 2C 2D 2E 2F 30 31 5F 75 76 7F 87 8A |
| 0001 | 小癒丸 | Minor Healing Pill | 死火人 | Dead-Fire Man | 10 | 6.6% | 0A 0B 1D 33 53 54 55 72 73 |
| 0001 | 小癒丸 | Minor Healing Pill | 鎌疾風 | Scythe Gale | 16 | 6.6% | 0A 2E 37 49 5E 60 72 78 87 8A |
| 0001 | 小癒丸 | Minor Healing Pill | カエンバ | Kaenba | 26 | 6.6% | 00 2C 2D 2E 2F 30 31 5F 75 76 7F |
| 0001 | 小癒丸 | Minor Healing Pill | シュサ | Shusa | 1 | 3.5% | 00 2C 2D 2E 2F 30 31 5F 75 76 7F |
| 0001 | 小癒丸 | Minor Healing Pill | 邪鬼 | Evil Demon | 6 | 0.4% | 00 0A 31 36 3A 49 60 78 79 |
| 0001 | 小癒丸 | Minor Healing Pill | 周 | Zhou | 10 | 0.4% | 31 7F |
| 0001 | 小癒丸 | Minor Healing Pill | 周 | Zhou | 12 | 0.4% | 31 7F |
| 0001 | 小癒丸 | Minor Healing Pill | 炎邪鬼 | Flame Evil Demon | 15 | 0.4% | 00 0A 31 36 3A 49 60 78 79 |
| 0001 | 小癒丸 | Minor Healing Pill | 火邪鬼 | Fire Evil Demon | 18 | 0.4% | 00 0A 31 36 3A 49 60 78 79 |
| 0001 | 小癒丸 | Minor Healing Pill | 鬼獣 | Demon Beast | 24 | 0.4% | 39 3F 67 6F 73 75 7D |
| 0001 | 小癒丸 | Minor Healing Pill | 雷邪鬼 | Thunder Evil Demon | 27 | 0.4% | 00 0A 31 36 3A 49 60 78 79 |
| 0001 | 小癒丸 | Minor Healing Pill | アシャス | Ashas | 30 | 0.4% | 02 2D 3C 3D 4E 4F 69 6A |
| 0001 | 小癒丸 | Minor Healing Pill | ケダモノ | Beast | 30 | 0.4% | 82 |
| 0001 | 小癒丸 | Minor Healing Pill | ケダモノ | Beast | 30 | 0.4% | 82 |
| 0001 | 小癒丸 | Minor Healing Pill | パピイ | Papii | 30 | 0.4% | 87 8A |
| 0001 | 小癒丸 | Minor Healing Pill | ほこらの番人 | Shrine Guardian | 31 | 0.4% | 0D 40 77 7C 7E |
| 0001 | 小癒丸 | Minor Healing Pill | ラオチューン | Lao Chun | 34 | 0.4% | 2F 3B 62 7B |
| 0001 | 小癒丸 | Minor Healing Pill | 操邪鬼 | Puppeteer Evil Demon | 35 | 0.4% | 87 8A |
| 0001 | 小癒丸 | Minor Healing Pill | ラオシャーン | Lao Shan | 36 | 0.4% | 2F 3B 62 7B |
| 0001 | 小癒丸 | Minor Healing Pill | 変体獣魔 | Mutant Beast Demon | 38 | 0.4% | 2E |
| 0001 | 小癒丸 | Minor Healing Pill | ゴテビテ | Gotebite | 40 | 0.4% | 87 8A |
| 0001 | 小癒丸 | Minor Healing Pill | ナボボナ | Nabobona | 40 | 0.4% | 87 8A |
| 0001 | 小癒丸 | Minor Healing Pill | ビモビモ | Bimobimo | 40 | 0.4% | 87 8A |
| 0001 | 小癒丸 | Minor Healing Pill | 喪脚骸鬼 | Mourning-Leg Skeleton Demon | 40 | 0.4% | 34 39 6B 75 |
| 0001 | 小癒丸 | Minor Healing Pill | ザッフォ | Zaffo | 44 | 0.4% | 0D 40 7C 7E |
| 0001 | 小癒丸 | Minor Healing Pill | ザッフォ | Zaffo | 44 | 0.4% | 77 |
| 0001 | 小癒丸 | Minor Healing Pill | 愚邪鬼 | Foolish Evil Demon | 44 | 0.4% | 00 0A 31 36 3A 49 60 78 79 |
| 0001 | 小癒丸 | Minor Healing Pill | グプター | Guptar | 46 | 0.4% | 59 5A |
| 0001 | 小癒丸 | Minor Healing Pill | ジャグシア | Jagushia | 47 | 0.4% | 1D 7C |
| 0001 | 小癒丸 | Minor Healing Pill | 合身ガルガ | Fused Garuga | 47 | 0.4% | 1D |
| 0001 | 小癒丸 | Minor Healing Pill | ラオシャ | Lao Sha | 48 | 0.4% | 2F 3B 62 7B |
| 0001 | 小癒丸 | Minor Healing Pill | ラムバゾンビ | Rambha Zombie | 48 | 0.4% | 22 3A 71 |
| 0001 | 小癒丸 | Minor Healing Pill | ラオギャ | Lao Gya | 49 | 0.4% | 2F 3B 62 7B |
| 0001 | 小癒丸 | Minor Healing Pill | ラオワーム | Lao Worm | 50 | 0.4% | 2F 3B 62 7B |
| 0001 | 小癒丸 | Minor Healing Pill | ラオバム | Lao Bam | 51 | 0.4% | 2F 3B 62 7B |
| 0001 | 小癒丸 | Minor Healing Pill | 僧院長代理 | Acting Abbot | 51 | 0.4% | 22 3A 71 |
| 0001 | 小癒丸 | Minor Healing Pill | 呪鬼 | Curse Demon | 53 | 0.4% | 7A |
| 0001 | 小癒丸 | Minor Healing Pill | 猟裂刃鬼 | Hunt-Rend Blade Demon | 53 | 0.4% | 34 39 6B 75 |
| 0001 | 小癒丸 | Minor Healing Pill | 邪牛人 | Evil Ox Man | 56 | 0.4% | 37 3A 3F 5E 66 68 6E 70 78 7B |
| 0001 | 小癒丸 | Minor Healing Pill | 冥怖魔封霊 | Netherworld-Dread Demon-Sealing Spirit | 58 | 0.4% | 0B 50 51 52 |
| 0001 | 小癒丸 | Minor Healing Pill | 幻殴魔封霊 | Phantom-Strike Demon-Sealing Spirit | 58 | 0.4% | 3D 4E 4F 5E 7D |
| 0001 | 小癒丸 | Minor Healing Pill | 惨忌魔封霊 | Gruesome-Taboo Demon-Sealing Spirit | 58 | 0.4% | 02 2D 3C 3D 4E 4F 69 6A |
| 0001 | 小癒丸 | Minor Healing Pill | 滅爆魔封霊 | Annihilating-Blast Demon-Sealing Spirit | 58 | 0.4% | 02 50 51 52 69 6A 6B |
| 0001 | 小癒丸 | Minor Healing Pill | 紅蓮魔封霊 | Crimson-Lotus Demon-Sealing Spirit | 58 | 0.4% | 3D 4E 4F |
| 0001 | 小癒丸 | Minor Healing Pill | 負刹魔封霊 | Negative-Instant Demon-Sealing Spirit | 58 | 0.4% | 50 51 52 7A |
| 0002 | 来治丸 | Recovery Pill | 塔の番人 | Tower Guardian | 34 | 100.0% | 2E |
| 0002 | 来治丸 | Recovery Pill | 火の人形 | Fire Doll | 28 | 9.8% | 34 3F 40 56 7D 7E 87 8A |
| 0002 | 来治丸 | Recovery Pill | ジャフス | Jafus | 25 | 6.6% | 2C 2D 30 31 76 77 7F |
| 0002 | 来治丸 | Recovery Pill | 呪の人形 | Cursed Doll | 26 | 6.6% | 34 3F 40 56 7D 7E |
| 0002 | 来治丸 | Recovery Pill | 魔の人形 | Demon Doll | 27 | 6.6% | 34 3F 40 56 7D 7E 87 8A |
| 0002 | 来治丸 | Recovery Pill | 影魂蟲 | Shadow-Soul Bug | 27 | 5.1% | 2E 55 61 |
| 0002 | 来治丸 | Recovery Pill | 瞬斬蟲 | Instant-Slash Bug | 30 | 5.1% | 2E 55 61 |
| 0002 | 来治丸 | Recovery Pill | 回針蟲４ | Spinning-Needle Bug 4 | 34 | 5.1% | 55 61 |
| 0002 | 来治丸 | Recovery Pill | 虚氷人 | Hollow-Ice Man | 17 | 2.3% | 0A 0B 1D 33 53 54 55 72 73 |
| 0002 | 来治丸 | Recovery Pill | 吐風人 | Wind-Spitting Man | 19 | 2.3% | 0A 0B 1D 33 53 54 55 72 73 |
| 0002 | 来治丸 | Recovery Pill | 屍光人 | Corpse-Light Man | 20 | 2.3% | 0A 0B 1D 33 53 54 55 72 73 |
| 0003 | 快来丸 | Swift Recovery Pill | リョウコ | Ryoko | 29 | 100.0% | 0B 50 51 52 |
| 0003 | 快来丸 | Swift Recovery Pill | 嵐屍鬼 | Storm Corpse Demon | 44 | 100.0% | 34 39 6B 75 |
| 0003 | 快来丸 | Swift Recovery Pill | キラーズ | Killers | 37 | 6.6% | 30 53 54 55 77 |
| 0003 | 快来丸 | Swift Recovery Pill | ラディス | Radis | 37 | 6.6% | 2C 2D 30 31 76 77 7F |
| 0003 | 快来丸 | Swift Recovery Pill | カルバス | Karubasu | 39 | 6.6% | 2C 2D 30 31 76 77 7F |
| 0003 | 快来丸 | Swift Recovery Pill | 一眼鬼 | One-Eyed Demon | 42 | 6.6% | 0A 2C 33 36 65 6D 72 7F |
| 0003 | 快来丸 | Swift Recovery Pill | 一眼貫鬼 | One-Eyed Piercing Demon | 43 | 6.6% | 0A 2C 33 36 65 6D 72 7F |
| 0003 | 快来丸 | Swift Recovery Pill | 単眼死鬼 | Single-Eyed Death Demon | 44 | 6.6% | 0A 2C 33 36 65 6D 72 7F |
| 0003 | 快来丸 | Swift Recovery Pill | 呪符人 | Curse-Talisman Man | 39 | 3.5% | 38 39 57 |
| 0003 | 快来丸 | Swift Recovery Pill | 操魔人 | Puppeteer Demon Man | 40 | 3.5% | 38 39 57 |
| 0003 | 快来丸 | Swift Recovery Pill | 葬骸使い | Corpse Handler | 40 | 3.5% | 38 39 57 |
| 0003 | 快来丸 | Swift Recovery Pill | ナッシュ | Nash | 37 | 2.3% | 30 53 54 55 77 82 |
| 0004 | 全快丸 | Full Recovery Pill | 聖牛人 | Holy Ox Man | 56 | 100.0% | 37 3F 5E 66 68 6E 70 78 7B |
| 0004 | 全快丸 | Full Recovery Pill | 聖牛人 | Holy Ox Man | 56 | 100.0% | 3A |
| 0004 | 全快丸 | Full Recovery Pill | 鬼眼ドール | Demon-Eye Doll | 60 | 12.9% | 34 3F 40 56 7D 7E 87 8A |
| 0004 | 全快丸 | Full Recovery Pill | 燐鬼 | Phosphor Demon | 32 | 6.6% | 81 |
| 0004 | 全快丸 | Full Recovery Pill | 牛魔 | Ox Demon | 44 | 6.6% | 37 3A 3F 5E 66 68 6E 70 78 7B |
| 0004 | 全快丸 | Full Recovery Pill | ダルヌン | Darunun | 45 | 6.6% | 37 3A 3F 5E 66 68 6E 70 78 7B |
| 0004 | 全快丸 | Full Recovery Pill | ガスペル | Gaspel | 46 | 6.6% | 37 3A 3F 5E 66 68 6E 70 78 7B |
| 0004 | 全快丸 | Full Recovery Pill | 忌精拒鬼 | Spirit-Cursing Rejecting Demon | 50 | 6.6% | 2D 32 35 3B 74 7B |
| 0004 | 全快丸 | Full Recovery Pill | バボーブラ | Babobura | 57 | 6.6% | 37 3A 3F 5E 66 68 6E 70 78 7B |
| 0004 | 全快丸 | Full Recovery Pill | ハイダスト | High Dust | 48 | 5.1% | 67 69 6F |
| 0004 | 全快丸 | Full Recovery Pill | バルバル | Barbar | 49 | 5.1% | 67 69 6F |
| 0004 | 全快丸 | Full Recovery Pill | 霊精鬼 | Spirit-Essence Demon | 32 | 3.5% | 2D 32 35 3B 74 7B |
| 0004 | 全快丸 | Full Recovery Pill | 芽精鬼 | Bud-Spirit Demon | 44 | 3.5% | 2D 32 35 3B 74 7B |
| 0004 | 全快丸 | Full Recovery Pill | 滅精拒鬼 | Spirit-Annihilating Rejecting Demon | 49 | 3.5% | 2D 32 35 3B 74 7B |
| 0004 | 全快丸 | Full Recovery Pill | 邪の人形 | Evil Doll | 56 | 3.5% | 34 3F 40 56 7D 7E 87 8A |
| 0004 | 全快丸 | Full Recovery Pill | 拷渦人形 | Torture-Vortex Doll | 57 | 3.5% | 34 3F 40 56 7D 7E 87 8A |
| 0004 | 全快丸 | Full Recovery Pill | 酷光屍人 | Cruel-Light Corpse Man | 41 | 2.3% | 0A 0B 1D 33 53 54 55 72 73 |
| 0004 | 全快丸 | Full Recovery Pill | 吸精鬼 | Essence-Draining Demon | 26 | 2.0% | 2D 32 35 3B 74 7B |
| 0004 | 全快丸 | Full Recovery Pill | エレハンド | Elehand | 46 | 2.0% | 67 69 6F |
| 0004 | 全快丸 | Full Recovery Pill | 掌象 | Palm Elephant | 46 | 2.0% | 67 69 6F |
| 0004 | 全快丸 | Full Recovery Pill | 双氷吐 | Twin Ice Spitter | 46 | 1.2% | 02 37 5E 64 65 66 6C 6D 6E |
| 0004 | 全快丸 | Full Recovery Pill | 双炎吐 | Twin Flame Spitter | 48 | 1.2% | 02 37 5E 64 65 66 6C 6D 6E |
| 0004 | 全快丸 | Full Recovery Pill | ドライセン | Draisen | 51 | 1.2% | 02 2D 3C 3D 4E 4F 69 6A |
| 0004 | 全快丸 | Full Recovery Pill | ツインバジル | Twin Basil | 39 | 0.8% | 02 37 5E 64 65 66 6C 6D 6E |
| 0004 | 全快丸 | Full Recovery Pill | 双頭口 | Twin-Head Mouth | 41 | 0.8% | 02 37 5E 64 65 66 6C 6D 6E |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 焔鬼 | Blaze Demon | 10 | 100.0% | 2C 3E 3F 62 63 72 73 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 周 | Zhou | 14 | 100.0% | 31 7F |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 木霊 | Kodama (Tree Spirit) | 32 | 100.0% | 34 56 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 木霊 | Kodama (Tree Spirit) | 34 | 100.0% | 34 56 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 塔の番人 | Tower Guardian | 36 | 100.0% | 2E |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 隸鬼獣士 | Servile Demon-Beast Warrior | 44 | 100.0% | 0B 39 3F 67 6F 73 75 7D |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 妖僧兵 | Demon Monk-Soldier | 46 | 25.4% | 22 68 70 71 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | ライザンバ | Raizanba | 33 | 6.6% | 00 2C 2D 31 5F 7F 87 8A |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | ライザンバ | Raizanba | 33 | 6.6% | 2E 2F 30 75 76 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 合身ガルガ | Fused Garuga | 61 | 6.6% | 1D |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | セザス | Sezas | 18 | 3.5% | 2C 3E 3F 62 63 72 73 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | シザーハンズ | Scissorhands | 35 | 3.5% | 2C 3E 3F 62 63 72 73 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 妖堕僧 | Fallen Demon Monk | 46 | 3.5% | 22 68 70 71 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 縛単眼鬼 | Binding Single-Eyed Demon | 6 | 2.3% | 0A 2C 33 36 72 7F |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 針鼠頭 | Needle Rat-Head | 15 | 0.8% | 00 2F 32 36 49 5F 60 61 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 鬼獣士 | Demon-Beast Warrior | 34 | 0.8% | 0B 39 3F 67 6F 73 75 7D |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 凶獣士 | Fierce Beast Warrior | 46 | 0.8% | 0B 39 3F 67 6F 73 75 7D |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 眼鬼 | Eye Demon | 15 | 0.4% | 65 6D |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 茶とかげ | Brown Lizard | 30 | 0.4% | 80 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | 黒とかげ | Black Lizard | 30 | 0.4% | 80 |
| 0005 | 還魂の霊薬 | Elixir of Soul Return | ベナレス | Benares | 65 | 0.4% | 7E |
| 0006 | 浄毒丹 | Antidote Pill | ダスト | Dust | 15 | 25.4% | 33 39 64 65 67 68 6C 6D 6F 70 74 |
| 0006 | 浄毒丹 | Antidote Pill | 毒崩爪 | Poison Crumbling Claw | 20 | 6.6% | 2C 3E 3F 62 63 72 73 |
| 0009 | 癒しの水 | Water of Healing | ピンキー | Pinky | 35 | 5.1% | 30 77 82 |
| 0009 | 癒しの水 | Water of Healing | ピンキー | Pinky | 35 | 5.1% | 53 54 55 |
| 0009 | 癒しの水 | Water of Healing | 邪鬼王 | Evil Demon King | 47 | 3.5% | 00 0A 31 36 3A 49 60 78 79 |
| 0009 | 癒しの水 | Water of Healing | 水とかげ | Water Lizard | 30 | 0.4% | 80 |
| 0009 | 癒しの水 | Water of Healing | 白とかげ | White Lizard | 30 | 0.4% | 80 |
| 0009 | 癒しの水 | Water of Healing | 紅とかげ | Crimson Lizard | 30 | 0.4% | 80 |
| 0009 | 癒しの水 | Water of Healing | 緑とかげ | Green Lizard | 30 | 0.4% | 80 |
| 0009 | 癒しの水 | Water of Healing | 黄緑とかげ | Yellow-Green Lizard | 30 | 0.4% | 80 |
| 0009 | 癒しの水 | Water of Healing | ベナレス | Benares | 65 | 0.4% | 7E |
| 000A | 導師の石 | Guru's Stone | ガルガ | Garuga | 46 | 100.0% | 40 59 5A |
| 000A | 導師の石 | Guru's Stone | デスオアシス | Death Oasis | 49 | 100.0% | 35 |
| 000A | 導師の石 | Guru's Stone | 呪鬼 | Curse Demon | 53 | 100.0% | 50 51 52 7A |
| 000A | 導師の石 | Guru's Stone | ギプノス | Gipnos | 51 | 2.0% | 6A |
| 000B | 気力丸 | Spirit Pill | 剛瘡鬼 | Mighty-Sore Demon | 14 | 100.0% | 33 55 |
| 000B | 気力丸 | Spirit Pill | 塔の番人 | Tower Guardian | 35 | 100.0% | 2E |
| 000B | 気力丸 | Spirit Pill | 塔の番人 | Tower Guardian | 37 | 100.0% | 2E |
| 000B | 気力丸 | Spirit Pill | スカルジャー | Skull Jar | 20 | 6.6% | 3B 3E 40 6B 73 75 7B |
| 000B | 気力丸 | Spirit Pill | 封印の番人 | Seal Guardian | 38 | 6.6% | 3B 3E 40 6B 73 75 7B |
| 000B | 気力丸 | Spirit Pill | 百面鬼 | Hundred-Faced Demon | 33 | 5.1% | 1D 2F 30 74 76 77 7C |
| 000B | 気力丸 | Spirit Pill | 裂面顔鬼 | Split-Face Demon | 36 | 5.1% | 1D 2F 30 74 76 77 7C |
| 000B | 気力丸 | Spirit Pill | 顔投 | Face Thrower | 38 | 5.1% | 1D 2F 30 74 76 77 7C |
| 000B | 気力丸 | Spirit Pill | 凶面鬼 | Fierce-Faced Demon | 42 | 5.1% | 1D 2F 30 74 76 77 7C |
| 000B | 気力丸 | Spirit Pill | 千面鬼 | Thousand-Faced Demon | 53 | 5.1% | 1D 2F 30 74 76 77 7C |
| 000B | 気力丸 | Spirit Pill | 鬼獣 | Demon Beast | 24 | 3.5% | 0B |
| 000B | 気力丸 | Spirit Pill | 水燐子 | Water Wisp | 32 | 3.5% | 36 74 79 |
| 000B | 気力丸 | Spirit Pill | シャクショク | Shakushoku | 37 | 3.5% | 63 |
| 000B | 気力丸 | Spirit Pill | 氷燐子 | Ice Wisp | 44 | 3.5% | 36 74 79 |
| 000B | 気力丸 | Spirit Pill | 魔汚坊 | Demon Filth Monk | 46 | 3.5% | 22 68 70 71 |
| 000B | 気力丸 | Spirit Pill | 炎術燐鋭 | Flame-Art Wisp Elite | 47 | 3.5% | 36 74 79 |
| 000B | 気力丸 | Spirit Pill | バシュバー | Bashubar | 24 | 2.0% | 00 2C 2D 2E 2F 30 31 5F 75 76 7F |
| 000B | 気力丸 | Spirit Pill | シキシキ | Shikishiki | 39 | 0.4% | 87 8A |
| 000C | 気力玉 | Spirit Orb | 食妖蟲 | Demon-Eating Bug | 51 | 100.0% | 22 71 |
| 000C | 気力玉 | Spirit Orb | ピータン | Pi-Tan | 46 | 12.9% | 00 0A 31 36 3A 49 60 78 79 |
| 000C | 気力玉 | Spirit Orb | 繰術燐鋭 | Puppet-Art Wisp Elite | 47 | 12.9% | 36 74 79 |
| 000C | 気力玉 | Spirit Orb | オチュー | Ochu | 44 | 3.5% | 35 |
| 000C | 気力玉 | Spirit Orb | 虚木精蟲 | Hollow-Tree Spirit Bug | 47 | 3.5% | 79 |
| 000C | 気力玉 | Spirit Orb | 食妖蟲 | Demon-Eating Bug | 51 | 3.5% | 79 |
| 000C | 気力玉 | Spirit Orb | バフォリス | Baphoris | 56 | 3.5% | 3B 3E 40 6B 73 75 7B |
| 000C | 気力玉 | Spirit Orb | フルーフェン | Flufen | 39 | 2.0% | 01 35 3C 5B 64 65 6C 6D |
| 000C | 気力玉 | Spirit Orb | 女蛇葉 | Snake-Woman Leaf | 41 | 2.0% | 01 35 3C 5B 64 65 6C 6D |
| 000C | 気力玉 | Spirit Orb | 狂痺葉 | Mad Paralysis Leaf | 43 | 2.0% | 01 35 3C 5B 64 65 6C 6D |
| 000C | 気力玉 | Spirit Orb | ゼキュラー | Zekyura | 51 | 2.0% | 3B 3E 40 6B 73 75 7B |
| 000C | 気力玉 | Spirit Orb | ダスパーム | Daspam | 51 | 2.0% | 01 35 3C 5B 64 65 6C 6D |
| 000C | 気力玉 | Spirit Orb | ワーメラス | Wormeras | 52 | 2.0% | 01 35 3C 5B 64 65 6C 6D |
| 000C | 気力玉 | Spirit Orb | ヴァゼリアン | Vazelian | 53 | 2.0% | 2E 3B 3E 40 6B 73 75 7B |
| 000D | 封気鏡 | Qi-Sealing Mirror | ガルガ | Garuga | 63 | 100.0% | 40 |
| 000D | 封気鏡 | Qi-Sealing Mirror | ガルガ | Garuga | 63 | 100.0% | 59 5A |
| 000D | 封気鏡 | Qi-Sealing Mirror | ポロプドール | Poropu Doll | 48 | 1.2% | 02 50 51 52 69 6A 6B |
| 000D | 封気鏡 | Qi-Sealing Mirror | ナスカドール | Nazca Doll | 52 | 1.2% | 02 50 51 52 69 6A 6B |
| 000D | 封気鏡 | Qi-Sealing Mirror | 童魔 | Child Demon | 31 | 0.8% | 32 3A 3E 7D |
| 000D | 封気鏡 | Qi-Sealing Mirror | 腹炎鬼 | Belly-Flame Demon | 46 | 0.8% | 32 3A 3E 7D |
| 000D | 封気鏡 | Qi-Sealing Mirror | 黒童魔 | Black Child Demon | 46 | 0.8% | 32 3A 3E 7D |
| 000D | 封気鏡 | Qi-Sealing Mirror | 腹雷鬼 | Belly-Thunder Demon | 54 | 0.8% | 32 3A 3E 7D |
| 000D | 封気鏡 | Qi-Sealing Mirror | ヘルガンナー | Hell Gunner | 55 | 0.8% | 32 3A 3E 7D |
| 000E | 黄金丹 | Golden Pill | 迅鬼 | Swift Demon | 51 | 100.0% | 37 3E |
| 000E | 黄金丹 | Golden Pill | 石爪 | Stone Claw | 54 | 3.5% | 2C 3E 3F 62 63 72 73 |
| 000E | 黄金丹 | Golden Pill | レアスティグ | Reastig | 56 | 3.5% | 2C 3E 3F 62 63 72 73 |
| 000E | 黄金丹 | Golden Pill | ゴーラン | Goran | 33 | 0.8% | 00 2C 2D 31 5F 7F 87 8A |
| 000E | 黄金丹 | Golden Pill | ゴーラン | Goran | 33 | 0.8% | 2E 2F 30 75 76 |
| 000E | 黄金丹 | Golden Pill | 狂獣士 | Mad Beast Warrior | 56 | 0.8% | 0B 39 3F 67 6F 73 75 7D |
| 000E | 黄金丹 | Golden Pill | 砕鬼獣 | Crushing Demon-Beast | 57 | 0.8% | 0B 39 3F 67 6F 73 75 7D |
| 0014 | 金のなる木 | Money Tree | バーウィ | Barwi | 40 | 2.0% | 5F 64 66 67 6C 6E 6F 76 78 7A |
| 0014 | 金のなる木 | Money Tree | キルフィ | Kilfi | 44 | 2.0% | 5F 64 66 67 6C 6E 6F 76 78 7A |
| 0014 | 金のなる木 | Money Tree | ダブゥ | Dabu | 45 | 2.0% | 5F 64 66 67 6C 6E 6F 76 78 7A |
| 0014 | 金のなる木 | Money Tree | 森老王 | Forest Elder King | 46 | 2.0% | 5F 64 66 67 6C 6E 6F 76 78 |
| 0014 | 金のなる木 | Money Tree | アジャラーン | Ajaran | 42 | 0.4% | 5F 64 66 67 6C 6E 6F 76 78 |
| 0014 | 金のなる木 | Money Tree | 超亜邪嵐 | Ultra Sub-Evil Storm | 50 | 0.4% | 7A |
| 0015 | 練打の書 | Book of Drilled Strikes | 雷獄堕 | Thunder-Hell Fallen | 51 | 100.0% | 01 3C 5B 6B |
| 0015 | 練打の書 | Book of Drilled Strikes | 邪怪王 | Evil Strange King | 39 | 6.6% | 01 3C 5B 6B 7A |
| 0015 | 練打の書 | Book of Drilled Strikes | 雷醜 | Thunder Ugly One | 52 | 6.6% | 01 3C 5B 6B 7A |
| 0015 | 練打の書 | Book of Drilled Strikes | 崩衝王 | Collapsing-Strike King | 53 | 6.6% | 01 3C 5B 6B 7A |
| 0015 | 練打の書 | Book of Drilled Strikes | 蛇妖封 | Sealing Serpent Spirit | 32 | 3.5% | 01 32 3C 5B 61 62 63 66 6E 79 7C |
| 0015 | 練打の書 | Book of Drilled Strikes | 蛇妖燐 | Phosphor Serpent Spirit | 38 | 3.5% | 01 32 3C 5B 61 62 63 66 6E 79 7C |
| 0015 | 練打の書 | Book of Drilled Strikes | 蛇妖氷汚 | Ice-Foul Serpent Spirit | 44 | 3.5% | 01 32 3C 5B 61 62 63 66 6E 79 7C |
| 0015 | 練打の書 | Book of Drilled Strikes | マリバテアス | Maribateas | 47 | 3.5% | 01 32 3C 5B 61 62 63 66 6E 79 7C |
| 0015 | 練打の書 | Book of Drilled Strikes | レキシャル | Rekishal | 52 | 3.5% | 01 32 5B 61 62 63 66 6E 79 |
| 0015 | 練打の書 | Book of Drilled Strikes | レキシャル | Rekishal | 52 | 3.5% | 3C 7C |
| 0015 | 練打の書 | Book of Drilled Strikes | アジャコーン | Ajakon | 50 | 0.4% | 7A |
| 0016 | 助速の書 | Book of Speed Assist | 一眼閃鬼 | One-Eyed Flash Demon | 18 | 100.0% | 0A 2C 33 36 65 6D 72 7F |
| 0016 | 助速の書 | Book of Speed Assist | ハーピィ | Harpy | 16 | 3.5% | 00 02 0B 49 5F 60 61 62 63 6A |
| 0016 | 助速の書 | Book of Speed Assist | スクブス | Succubus | 22 | 3.5% | 00 02 0B 49 5F 60 61 62 63 6A |
| 0016 | 助速の書 | Book of Speed Assist | イナンナ | Inanna | 25 | 3.5% | 00 02 0B 49 5F 60 61 62 63 6A |
| 0016 | 助速の書 | Book of Speed Assist | ベルリオ | Berlio | 39 | 3.5% | 01 3B 5B 68 69 70 |
| 0016 | 助速の書 | Book of Speed Assist | ダンフォーブ | Danforb | 46 | 3.5% | 01 3B 5B 68 69 70 |
| 0016 | 助速の書 | Book of Speed Assist | ヘカテー | Hecate | 48 | 3.5% | 00 02 0B 49 5F 60 61 62 63 6A |
| 0016 | 助速の書 | Book of Speed Assist | 焔熱獣 | Blaze-Heat Beast | 48 | 3.5% | 01 3B 5B 68 69 70 |
| 0016 | 助速の書 | Book of Speed Assist | 貫嵐獣 | Piercing-Storm Beast | 49 | 3.5% | 01 3B 5B 68 69 70 |
| 0017 | 身羅の書 | Book of Body Net | ガナオン | Ganaon | 44 | 100.0% | 39 |
| 0017 | 身羅の書 | Book of Body Net | 痺鼠頭 | Paralysis Rat-Head | 26 | 3.5% | 00 2F 32 36 49 5F 60 61 |
| 0017 | 身羅の書 | Book of Body Net | 赤鼠頭 | Red Rat-Head | 31 | 3.5% | 00 2F 32 36 49 5F 60 61 |
| 0017 | 身羅の書 | Book of Body Net | 怒霊 | Wrathful Spirit | 33 | 3.5% | 33 39 64 65 67 68 6C 6D 6F 70 74 |
| 0017 | 身羅の書 | Book of Body Net | 岩鼠頭 | Rock Rat-Head | 35 | 3.5% | 00 2F 32 36 49 5F 60 61 |
| 0017 | 身羅の書 | Book of Body Net | 砂人 | Sand Man | 41 | 3.5% | 33 39 64 65 67 68 6C 6D 6F 70 74 |
| 0017 | 身羅の書 | Book of Body Net | 砂魔人 | Sand Demon Man | 43 | 3.5% | 33 39 64 65 67 68 6C 6D 6F 70 74 |
| 0017 | 身羅の書 | Book of Body Net | ガナオン | Ganaon | 44 | 3.5% | 33 64 65 67 68 6C 6D 6F 70 74 |
| 0017 | 身羅の書 | Book of Body Net | 氷鼠頭 | Ice Rat-Head | 44 | 3.5% | 00 2F 32 36 49 5F 60 61 |
| 0017 | 身羅の書 | Book of Body Net | スノーマン | Snowman | 46 | 3.5% | 33 39 64 65 67 68 6C 6D 6F 70 74 |
| 0017 | 身羅の書 | Book of Body Net | アシュラ | Ashura | 53 | 3.5% | 0D 40 77 7C 7E |
| 0017 | 身羅の書 | Book of Body Net | ミトラ | Mitra | 55 | 3.5% | 0D 40 77 7C 7E |
| 001E | 地虫 | Earthworm | 鎌双掌 | Scythe Twin-Palms | 18 | 1.2% | 0A 2E 37 49 5E 60 72 78 87 8A |
| 001E | 地虫 | Earthworm | 鎌鬼 | Scythe Demon | 27 | 1.2% | 0A 2E 37 49 5E 60 72 78 |
| 001E | 地虫 | Earthworm | 鎌溶 | Scythe Melt | 33 | 1.2% | 0A 2E 37 49 5E 60 72 78 87 8A |
| 001E | 地虫 | Earthworm | 鎌氷風 | Scythe Ice-Wind | 45 | 1.2% | 0A 2E 37 49 5E 60 72 78 87 8A |
| 0032 | うんちゃら | "Unchara" (Unkara) | 森老人 | Forest Old Man | 27 | 12.9% | 5F 64 66 67 6C 6E 6F 76 78 7A |
| 0052 | 崩守の書 | Book of Collapsing Guard | 現在未使用 | (Currently unused) | 53 | 3.5% | 3D 4E 4F 5E 7D |
| 0052 | 崩守の書 | Book of Collapsing Guard | 合掌獣 | Praying-Hands Beast | 54 | 3.5% | 3D 4E 4F 5E 7D |
| 0052 | 崩守の書 | Book of Collapsing Guard | 光掌獣 | Light-Palm Beast | 58 | 3.5% | 3D 4E 4F 5E 7D |
| 0069 | 破結符の書 | Book of Bond-Breaking Talisman | 迅鬼 | Swift Demon | 61 | 100.0% | 37 3E |
| 106B | 白沢の延命札 | Baize's Life-Extending Charm | マルガレーテ | Margarete | 35 | 0.8% | 00 02 0B 49 5F 60 61 62 63 6A |
| 106C | 黄泉の黒真珠 | Black Pearl of the Underworld | 火掌獣 | Fire-Palm Beast | 57 | 0.8% | 3D 4E 4F 5E 7D |
| 106D | 長龍の宝珠 | Jewel of the Long Dragon | 蛇妖 | Serpent Spirit | 36 | 0.8% | 01 32 3C 5B 61 62 63 66 6E 79 7C |
| 106D | 長龍の宝珠 | Jewel of the Long Dragon | 双火朱呆 | Twin-Fire Red Dullard | 44 | 0.8% | 02 37 5E 64 65 66 6C 6D 6E |
| 107D | 関帝の小手 | Guan Di's Gauntlets | 剛脚鬼 | Mighty-Leg Demon | 34 | 100.0% | 34 39 6B 75 |
| 1098 | ナーガの腕輪 | Naga Bracelet | バグナム | Bugnam | 48 | 0.8% | 02 2D 3C 3D 4E 4F 69 6A |
| 1099 | ナーガの護摩札 | Naga Homa Charm | ダンガス | Dangas | 48 | 0.8% | 02 2D 3C 3D 4E 4F 69 6A |
| 10A4 | マドゥライの冠 | Madurai Crown | ヴァルキリー | Valkyrie | 48 | 0.8% | 00 0B 49 5F 60 61 62 63 |
