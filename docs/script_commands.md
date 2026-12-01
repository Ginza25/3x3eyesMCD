# Introduction
The Event files first have a block of **event opcodes** which are run if an event occurs, probably according to an event index number, such as talking to a person or attempting to open a door. These event opcodes are typically located at 0xC800 in the EV-files. Event opcodes seem to run functions for moving characters around, panning the screen and printing text etc. One (or more) event opcode can point to an entry in the text block, typically located at 0x14800. The text block starts with a pointer table to each of the entries. Each entry in the text block begins with a separate set of **text opcodes**. Text opcodes include testing flags and selecting alternative dialogue options etc. Each text entry may (or may not) include an opcode to print text data (such as 0x24). The print text data function includes separate **text control codes**, relating more to the actual presentation of text/portraits etc., which are handled by the text processing engine.

Text opcodes include references to offsets. For this reason if the location of text opcodes within the text data block is moved around or expanded, all following text opcodes with offset references must be updated. It is not enough to update the preceding pointer table pointing to the start of each text entry. It is therefore necessary to analyse the many text opcodes and find which ones contain offsets vs. other parameters (flags to check etc.). Text opcodes which do not reference offsets, can probably be left untouched, at least for translation purposes.

There are in total 82 event opcodes (according to the jump table in _000PRG.DAT at 0x1cd1e (0x23f1e in memory)) and 121 text opcodes (according to the jump table in _000PRG.DAT at 0x1b7ce (0x229ce in memory)). However, several of the text opcodes overlap, e.g. with the only difference being whether to continue processing the next opcode or to stop.

# Event opcodes (EV event block)

Jump table at _000PRG.DAT 0x1CD1E (RAM 0x23F1E), 83 entries (0x00–0x52). Opcode FF ends a script like 06. B = byte, W = 16-bit big-endian word. "actor" = actor slot number (struct at RAM 0xB4000 + n×0x80), FF = the actor running the script. "wait" = the script pauses for that many frames before the next opcode. Addresses are offsets in the event block. Message numbers index the text block's first pointer table (evtext label T_xxxx).

| Op | Name (evscr3x3) | Arguments | What it does |
|---|---|---|---|
| 00 | nop | - | no operation |
| 01 | actor_init_move | W x, W y, B, B, B, B mode, B; mode≠0: W vx, W vy; mode=0: W x0, W y0, W x1, W y1; B wait | init this actor: x, y, b, b, b, mode, b; mode!=0: velocity x,y; mode=0: rectangle x0,y0,x1,y1; wait |
| 02 | set_velocity | W x, W y, B wait | set velocity words x, y (actor +18/+1C); wait |
| 03 | actor_config_move | B sprite (FF keep), B dir, B anim, B b (FF keep), B wait | set sprite/direction/anim bytes of this actor (FF = keep); wait |
| 04 | actor_clear_busy | B actor, B wait | clear busy flag (+05) of actor; wait |
| 05 | actor_set_busy | B actor, B wait | set busy flag of this actor (actor operand read but unused); wait |
| 06 | end | - (ends the script) | end script and release the actor slot |
| 07 | actor_reset | B actor, B wait | reset actor and release its slot; wait |
| 08 | actor_start_script | B actor, W script address, B slot type, B state, B wait | start script at address on actor: actor, script, slot type, state; wait |
| 09 | goto | W address, B wait (jump) | jump to address; wait |
| 0A | loop | B counter, B count, W address | counter (actor +54+n): set to count when 0, decrement, jump while not 0 |
| 0B | call | W address (jump, return offset saved) | jump to address and save the return offset (actor +6D) |
| 0C | ui_overlay | B, B, B | start UI overlay (BD414/16/18) |
| 0D | copy_words | W data address, B dest, B count, B wait | copy count+1 words from data to RAM 0xBEC00+dest; wait |
| 0E | palette_script | W (0, 1 or data address) | 0 = stop, 1 = stop and clear, else start palette/scroll data stream |
| 0F | native_call | W code address, B wait | jsr to 68000 code inside the event block; wait |
| 10 | field_and | B actor, B field, B value | actor byte field &= value |
| 11 | field_or | B actor, B field, B value | actor byte field /= value |
| 12 | field_xor | B actor, B field, B value | actor byte field ^= value |
| 13 | field_and_bnz | B actor, B field, B mask, W address | actor byte field &= value, jump if result not 0 |
| 14 | field_add | B actor, B field, B value | actor byte field += value |
| 15 | field_sub | B actor, B field, B value | actor byte field -= value |
| 16 | field_beq | B actor, B field, B value, W address | jump if actor byte field == value |
| 17 | field_blt | B actor, B field, B value, W address | jump if actor byte field < value (unsigned) |
| 18 | actor_init_move_msg | as 01, with W message after the 5 bytes | as actor_init_move, with a message number for talking |
| 19 | field_set | B actor, B field, B value | actor byte field = value |
| 1A | field_copy | B actor, B field, B actor, B field | actor byte field = other actor byte field |
| 1B | actor_setup_nomsg | B sprite, B slot type, B, B mode, B dir; mode=0: W x0, W y0, W x1, W y1 | set up this actor (no message): sprite, slot type, b, mode, dir; mode=0: patrol rect |
| 1C | actor_setup — Setup actor | B sprite, B slot type, B, B mode, B dir, W message; mode=0: W x0, W y0, W x1, W y1 | set up this actor: sprite, slot type, b, mode, dir, message; mode=0: patrol rect |
| 1D | halt | - (repeats forever) | stay on this opcode forever |
| 1E | actor_state6 | B, B, B wait | actor state 6 with 2 parameters; wait |
| 1F | actor_setup2 — Setup actor II | B sprite, B slot type, B state, B dir, B anim, B, W message, W x0, W y0, W x1, W y1 | set up this actor II: sprite, slot type, state, dir, anim, b, message, rect x0,y0,x1,y1 |
| 20 | op20 | B | B406A = value, BFBA0 from table |
| 21 | actor_wake | B actor | set state 1 on actor |
| 22 | show_text | - | display the current message (set with set_text) |
| 23 | stop | - | velocity = 0 |
| 24 | wait — Wait | B frames | wait frames |
| 25 | lock_wait | B, B wait | BFC3C = value, lock player input; wait |
| 26 | unlock | - | release player input / close menu, reset UI state |
| 27 | flag — Set flag | W flag: 0xxx set, 2xxx clear, 4xxx toggle (id = low 13 bits) | set / clear / toggle event flag |
| 28 | cursor_at | W x, W y | player target position x, y (B4064/66), state 8 |
| 29 | op29 | W | actor +54 = word, state 0x0C; wait 1 |
| 2A | text — Request text | W message | show message (request text). Request an entry in the dialogue text block according to an immediately following two byte index, and then starts processing dialogue opcodes for that entry. The two bytes at 0x14800 specify the location of the first two byte pointer pair in this index. Used in cutscenes, where there is no player interaction with NPCs.|
| 2B | op2B | - | state 0x10; wait 1 |
| 2C | lock | B | BFC3C = value, lock player input |
| 2D | set_text | W message | set the actor's message |
| 2E | cursor_rel | W dx, W dy | player target position relative to this actor |
| 2F | walk_to | W x, W y | walk to absolute position x, y; wait 1 |
| 30 | op30 | - | BFC3F = 1 |
| 31 | op31 | - | BFC3D = 1 |
| 32 | yield | - | wait 1 frame |
| 33 | set_state | B state | this actor's state = value; wait 1 |
| 34 | set_fields | list of (B field, B size, value: size 0 = B, 1 = W, else 4 bytes), ends with FF | this actor: list of (field, size 0/1/2+, value) up to FF; wait 1 |
| 35 | move — Move actor sprite | B actor, W vx, W vy; actor FF (self): + B wait | move actor with velocity x, y (self: then wait) |
| 36 | actor_set_state | B actor, B state | actor state = value; wait 1 |
| 37 | actor_sprite — Change actor sprite | B actor, B sprite (FF keep), B dir, B anim, B b (FF keep) | change actor sprite: actor, sprite (FF keep), dir, anim, b (FF keep) |
| 38 | battle | B count, B side bits, W monsters, W formation, B | start battle: count, side bits, monsters, formation, b |
| 39 | op39 | B | BFC20 = value |
| 3A | op3A | - | party actor states |
| 3B | op3B | - | BFC3D = 0 |
| 3C | effect | B slot, B effect | start effect slot (bit7 flag, slot 0-3) with effect table entry |
| 3D | copy_words2 | W dest, B count, W source (data address, or RAM if bit 15) | copy count+1 words to BEC00/BD480 + dest; source = data, or RAM if bit 15 |
| 3E | scroll | B on; on≠0: B dx, B dy; on=0: B, B wait | camera shift: nonzero dx dy = on, 0 b wait = off |
| 3F | op3F | - | wait for party |
| 40 | op40 | B | BFF1C = value, party state update |
| 41 | warp | B mode; mode&7F=1: B, B, W, W, W, W; =2: B, W map, W start, W; else: B, B, W, W | mode (bit7 flag): 0 = b,b,x,y  1 = b,b,x0,y0,x1,y1  2 = b, map, start, w (change map) |
| 42 | sound | W command, B | sound command: 00xx effect, 01xx PCM driver (81/82 songs, E0-E4), 02xx-06xx CD track, 07-09 CD pause/resume/stop |
| 43 | op43 | - | party actors state 6 |
| 44 | actor_setup3 | as 1C, with an extra B after the rectangle | as actor_setup, with an extra byte after the rectangle |
| 45 | party_byte5 | B | set +05 of party actors |
| 46 | cursor_at_ex | W x, W y, B, B | cursor_at + 2 bytes |
| 47 | walk_to_ex | W x, W y, B, B | walk_to + 2 bytes |
| 48 | load_play | B, B PLAY number | load PLAY file: b, PLAY number ($BE80C) |
| 49 | party_set | pairs (B, B), ends with a byte ≥ 80 | set up party actors: (sprite, member) pairs up to a byte >= 0x80 |
| 4A | actor_set_fields | B actor, then as 34 | actor: list of (field, size, value) up to FF; wait 1 |
| 4B | actor_move_dir | B actor, B direction, W speed, B sprite, B dir, B anim, B, B wait | actor, direction, speed, sprite, dir, anim, b; wait |
| 4C | op4C | - | party actors state 1, then unlock |
| 4D | load_bank | B bank | load sound bank: 00-9F = bank of MAP n, A0+n = BNK file n, FF = this map's |
| 4E | test_flag | W flag | test event flag (result for jump_false / jump_true) |
| 4F | jump_false | W address | jump if the last test was false |
| 50 | jump_true | W address | jump if the last test was true |
| 51 | obj_flag | W object number | mark map object (chest etc.) n as used/opened |
| 52 | test_actor | W id | test if actor/party member id is present (result for jump_*) |
| FF | end_ff | - | end the script (same handler as 06) |

Notes:
- 1B, 1C, 1F and 44 put the actor into its walking/talking state, so the script does not go on after them.
- 4E and 52 store their result at $BE008; 4F jumps when it is 0, 50 when it is 1.
- 27 uses the same flag numbers as the text opcodes: below 0x100 at $BE180, 0x100–0x10FF at $BE200, 0x1200 and up at $BE100.
- 41 with mode 2 changes the map (writes $BFE82 = map, $BFE84 = start).
- 42 sound command: 00xx effect, 01xx PCM driver (81/82 songs, E0–E4 control), 02xx–06xx CD audio track xx, 07xx/08xx/09xx CD pause/resume/stop.
- 4D sound bank: 00–9F = bank inside 00MAPnn.DAT, A0+n = BNKn, FF = the current map's bank.

# Text opcodes

## 0x01 Return

Ends processing of text opcodes. Some text opcodes automatically set the return flag, otherwise a 0x01 opcode is needed.

## 0x06 Process text offset if flag true

Format is 0x06 XX XX YY YY, where XX XX is the flag to check and YY YY is the offset with text data to process if the flag is true. If the flag is not true, the byte following YY YY is processed as a text opcode. In theory this could be 0x01 to stop processing text opcodes. In practice it often seems to be a 0x24 opcode to print a default text if the flag is not set. Example: 06 0108 00D2 24 00AE, checks if Ling Ling is present (flag 0108), if so, process text data at offset 00D2, otherwise opcode 0x24 will process text data at offset 00AE and return.
 
## 0x0A Test flag

Test flag immediately following, e.g. 0108 (is Ling Ling present). Store result in be008 (0x00 if fail, 0x01 if true).

## 0x0B Test flag AND

Check for additional flag immediately following. Store success 0x01 in be008 if previous condition in be008 was true and current condition is also true/0x01.

## 0x12 Process text offset if flag(s) not true

Process text data starting at two byte text offset immediately following, if flag(s) are not yet set. Typically combined with a preceding 0x0A (and 0x0B if two flags) text opcode.

## 0x13 Process text offset if flag(s) true

Process text data starting at two byte text offset immediately following, if flag(s) are already set. Typically combined with a preceding 0x0A (and 0x0B if two flags) text opcode.

## 0x1A Process text offset, set flag and return

Process text data starting at two byte text offset immediately following, then sets flag defined by next two bytes and stops processing text opcodes.

For example 1a 0a16 0118: starts text processing at offset 0a16, then sets flag 0118 and ends processing text opcodes.

This text opcode is used a lot - typically if you need to talk to a number of NPCs in an area to set flags and proceed in the game, but there is no specific feedback from the NPC. For example you need to talk to a shopkeeper to set a flag, but his dialogue is always the same.

**0x3E** is the same text opcode as **0x1A**, only it does not return, but continues processing text opcodes.

## 0x24 Process text offset and return

Processes text data starting at two byte text offset immediately following and then stops processing text opcodes.

**0x4C** is the same script command as **0x24**, only it does not return, but continues processing text opcodes.

# Text control codes

Text control codes are arguments to the text processing function/engine and are more related to the presentation than conditions for printing text etc. (handled by **text opcodes**). They are evaluated if a text opcode to run the process text data function is run first, such as 0x1A or 0x24.

## 0xE0 Show portrait
The **E0** control code takes a single byte argument, observed from 0x00 to 0x0B, which indicates a character portrait to print by a text box. The portraits available depend on the current EV-file, where up to 5 portraits are stored Kosinski-compressed, and additional PLAY-files, where additional portraits may be stored.

## 0xE1 Hide portrait
To hide the portrait, the **E1** control code is used.

## 0xE7F9 Pause text printing

Pause text printing according to a two byte argument. Observed values from 0x0018 to 0x0220. This is used to synch up text printing with spoken audio.

## 0xE7FE Text printing speed

Sets the speed to print text based on a single byte argument. Observed values from 0x00 to 0xA0. This is used to synch up text printing with spoken audio.
