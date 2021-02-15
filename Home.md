The Junko Ozawa's driver has been used in The Tower of Druaga and Dig Dug 2 games both featuring a [Mappy hardware board](https://github.com/mamedev/mame/blob/master/src/mame/drivers/mappy.cpp) consisting of two 6809 CPUs: the main and sound one. The RAM memory is mapped between both CPUs so that addresses starting from $4000 for the main CPU correspond to addresses starting from $0000 for the sound CPU. The sound driver is located in $E000.

There are 32 patterns representing different songs and sound effects. The address table for the patterns is at $E5E5. The pattern data contains a series of addresses for individual tracks followed by a byte indicating one of three note scales (0-2) and terminated by $E0. The note scales contain 3-byte frequency register values for 12 notes. The patterns are assigned to specific voices by RAM address mapping. The scales and RAM mappings are stored in values depicted in Table 2. [_It looks like specific RAM addresses are dedicated to specific voice assignments e.g. 8-track music at $2C2 but 4-track music at $23B allowing fx patterns to be played simultaneously. This requires further investigation._]. 

The individual tracks contain commands responsible for voice, volume and track control, and notes. The commands are indicated by bytes >= $F0 followed by a number of value bytes (0-1). The notes are represented by two bytes: AB CD, where A indicates the note (0-B), B indicates the octave (freq. divider) and CD is the duration in clock ticks * F2. 

|command|value|description|
|---|---|---|
|F0|X0|waveform number|
|F1|XX|volume envelope|
|F2|XX|duration multiplier|
|F3|-|end of track|
|F4|XX YY YY|conditional jump to address YYYY XX-1 times|
|F5|XX YY YY|conditional jump to address YYYY after XX-1 repetitions|
|F6|YY YY|jump to absolute address XXYY|

|parameter|The Tower of Druaga|Dig Dug 2|
|---|---|---|
|notes|$E685|0xE581|
|songs|0xE5E5|0xE46D|
|volume fx|$E517|0xE4DB|
|RAM map|$E645|0xE4AF|

## Waveforms
The WSG 15xx is internally clocked at 24 kHz (rather than 96kHz as in the original Pacman 3-voice hardware). The 15xx features 8 voices each featuring a 20-bit accumulator which is used to select a 4-bit volume value from one of the 8 waveforms (32 values each). The value of the accumulator is increased by the value of the freq register and the top 5 bits of the accumulator are used as an index for the wavetable. The relationship between register values and actual frequencies are represented by the following expression: `freq = reg_val * clock_freq / 2^reg_size`, which results in `freq = reg_val * 24000 / 2^20` for the WSG.

![](https://github.com/gcielniak/ArcadeSound/blob/master/images/todruaga_waveforms.png)
![](https://github.com/gcielniak/ArcadeSound/blob/master/images/digdug2_waveforms.png)
![](https://github.com/gcielniak/ArcadeSound/blob/master/images/mappy_waveforms.png)

## Scales
The three note scale lookups store WSG register values corresponding to the notes on a 12-note scale. The 0 index represents an A7 midi note (105) and the consecutive indices represent half-note increments. The final entry ($C) contains all zeros and is equivalent to note off. The 12 WSG register values can be further divided by an octave parameter to cover the entire range of musical notes (/2^octave). The following table presents an example mapping between index values and midi notes for octave divider 3 resulting in the first note being A4. 

|command|note|
|---|---|
|0 | A4|
|1 |A#4|
|2 | B4|
|3 | C5|
|4 |C#5|
|5 | D5|
|6 |D#5|
|7 | E5|
|8 | F5|
|9 |F#5|
|A | G5|
|B |G#5|
|C |note off|

The three lookup tables correspond to the scales with a small offset in base frequency (potentially for the chorus effect?) corresponding to the A4 note base frequency of 437, 440, 443 Hz respectively. The first and the third shifts are equivalent to -/+ 12 cent difference from the base 440 Hz frequency.

## Volume Envelopes

There are 27 volume envelopes. Each envelope consists of a series of volume values and/or modifiers terminated by $10. All modifiers are indicated by bytes >= $10.

|modifier|description|
|---|---|
|10| ends the envelope, keeps the last value|
|11| ramps down to the next value|
|12| ramps down with decreasing note duration|
|13| resets the envelope (repeat)|
|14| does not reset the envelope on new note|
 

## Track info in RAM

|offset|description|
|---|---|
|00-01|current event ptr|
|02||
|05|current volume|
|06|wave nr (F0)|
|07|current duration in ticks|
|08|duration multiplier (F2)|
|09|volume command (F1)|
|0A-0B|volume envelope pointer|
|0C|scale nr (track info)|
|0D|repetition counter for conditional jump F4|
|0E|repetition counter for conditional jump F5|

## Song Analysis

The list of songs on [iTunes](https://music.apple.com/us/album/the-tower-druaga-original/342433886)

|song nr|name|description|
|---|---|---|
|00| Start Music |tempo 152 bmp, 4/4, 4 tracks + 4 fx (echo + chorus)|
|01| Clear Music |tempo 121 bmp, 4/4|
|02| Ending Fanfare |tempo 114 bmp, 4/4|
|03| Zap (fx) |tempo 227 bmp, 4/4|
|04| Theme of Ishtar |tempo 182 bmp|
|05| In-Game Music |tempo 173 bmp|
|06| The Theme of Quox |tempo 152 bmp|
|07| The Theme of Druaga |tempo 152 bmp|
|24| Unused Sound #2 |tempo 91 bmp|
|28| Game Over |tempo 114 bmp|
|29| Name Entry |tempo 152 bmp|
|30| Extend Sound |tempo 152 bmp|
|31| Credit Sound |tempo 152 bmp|

### 00 - Start Music
The lead synth emulates the brass section (fanfare) using voices 0,2,4 and wave 4. Voices 1, 3, 5 are used as delay channels (+6 ticks) but using a different wave (wave 4). The bass sound (voice 6, wave 2) features a nice tremolo effect achieved by a fast-changing and repeating volume envelope (0xXX). Voice 7 acts as a chorus line making the bass sound fatter. 

### 01 - Clear Music
Also a fanfare-like theme with voices 0, 2, 3 (wave 4) and delay voice 5 (for 0) and voice 6 for 2 with 10 tick delay. The bass part is played on voice 1 (wave 2) with the double chorus in voice 4 and 7. The final note is with a tremolo.
 
### 05 - In-Game Music
21 tbp, 173 bpm, 4/4 and 7/4. The main in-game tune with 4 voices so that the rest can be used for sound effects. The track consists of one lead track, harmonised with two chord tracks (brass section) and the bass (tuba?). The middle part has a nice time signature change and the reassignment of voices to create a fanfare effect.

### 06 - The Theme of Quox
Aka "When a Dragon Appears". 24 tpb, 150 bpm, 4/4. 6 voice tune with 3 main tracks (2 lead and 1 bass) and 3 fx tracks (echo + chorus). The fx tracks are all implemented with a delay of 6 ticks for lead voices and 12 ticks for the bass. This is realised with a short pattern which sets up waves and volume parameters, realises the desired delay (note-off) and then jumps (F6) to the main pattern of the corresponding track. The lead fx tracks are also detuned by +12 cents to create a chorus effect. The fx tracks have also volume envelopes of a lower level.

## Interesting Bits
The sound routine stops playing a song after the first F3 command is encountered. This implementation hides some peculiar behaviour in songs 7 and 28. 

In song 7, the second conditional jump (F4) in track 4 goes back to $FD76 which takes it before the first conditional jump taking it to the same place. This causes an infinite loop which is prevented only by the aforementioned behaviour of the sound driver. The most likely command in that track should have been F4 03 FD 7C which would correspond to a conditional jump just after the first one, similar to other two tracks.

In song 28, tracks 3-5 use the same pattern which has a missing F3 command at the end.

In song 5, there is potentially miscoded note which sounds off but that is difficult to judge as it might be an intentional procedure. 

## References
 - game description on [GiantBomb](https://www.giantbomb.com/the-tower-of-druaga/3030-4567/)
 - [Rhythm and Pixels on Junko Ozawa](https://www.youtube.com/watch?v=sk1QBp9BW1Y) 