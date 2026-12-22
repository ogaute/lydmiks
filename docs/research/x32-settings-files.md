# Can the X32 load settings files made by our app?

Research for issue #5, 22 December 2026. Nothing here has been tried on our own mixer.

## Short answer

**Very likely yes, for a channel preset (`.chn`) holding only EQ, gate and compressor. Low cut is the exception, and it should stay out of the file.**

- A `.chn` file is plain text, one setting per line. It names no channel; it loads onto whichever strip is selected on the mixer.
- Files with only some sections are normal. One that seems to come with every mixer has no gate, preamp or low cut section.
- **Low cut shares a load switch with input gain and phantom power.** The console calls that switch "Head Amp". To load low cut from a file, the user must allow the switch that also covers gain and phantom. Our file can leave the gain and phantom line out, but the low cut line still resets two neighbouring settings (digital trim and polarity).
- A file with no gain, phantom, preamp, name, fader or send lines has nothing in it that could change those things. That protection sits in our file, not in the user remembering to switch something off.
- Buses can use the same file type, and the protocol document says matrices and the main output can too. This is less proven than channels.
- **Recommendation:** support `.chn` as an optional export for people without the laptop program, but only after the tests at the end. The laptop program stays the normal route, because a file cannot show what it will change, check the result, or undo it.

How sure each point is: **[S]** a source states it, **[F]** seen directly in real files, **[I]** my inference, **[?]** could not be confirmed.

## Sources and how far to trust them

| Short name | What it is | Trust |
|---|---|---|
| Compact manual | [Behringer X32 Compact user manual](https://www.adorama.com/col/productManuals/BEX32COMPACT.pdf) | Official, but written around firmware 2.0. Page numbers are the printed ones. |
| Rack manual | [Behringer X32 Rack user manual](https://cdn-media.empowertribe.com/1cac2faf617a4c548ffd4dc893ec4ebb/8849854726174.pdf) | Official. Same menus described more fully. |
| Protocol document | Patrick-Gilles Maillot, *Unofficial X32/M32 OSC Remote Protocol*, v4.09-03, 3 Dec 2026, [PDF](https://drive.google.com/file/d/1Yt_S1mpPt3CAzeq3Dnpe_IqctQ-1GlTz/view) linked from [the author's page](https://sites.google.com/site/patrickmaillot/x32) | Unofficial, long-standing. Behringer does not support it. |
| Console backups | Public folders exported by two real mixers: an [X32 on firmware 4.06](https://github.com/kirche365/x32-settings/tree/a3fd88a10b8660851d2288257b248a3043cfb8d7/X32_2024-12-22_11h43) and a [Midas M32C on 4.09](https://github.com/annunlord/audio/tree/f1feec546770048b151a6a51188fe4ce9c3c860a/backup/usb/M32C_1970-01-01_00h00) | The best evidence for what a file looks like. The model and firmware are in each `console.bak` header. |
| x32scene | [Open-source file tool](https://github.com/phierceweb/x32scene/tree/c5daeea37965e4075e8f33deda0500e870c1c8e6) whose author documents tests on a console with firmware 4.06 | One independent author. Its loads went through X32-Edit or the network; the author says loading from a USB stick "has not been watched". |
| Brashler | [X32 library tutorial](https://drewbrashler.com/2016/behringer-x32-library-tutorial/) (2016) and [preset product page](https://drewbrashler.com/?p=39745), by a sound engineer who sells X32 presets | Practical experience, third party. |
| Forum | behringer.world threads [1396](https://behringer.world/viewtopic.php?t=1396) and [1397](https://behringer.world/viewtopic.php?t=1397) | The site blocked me, so I only saw search-engine extracts. Weak. |

I found no official Behringer description of the file format.

## File types

| File | Holds | Format | Fit for us |
|---|---|---|---|
| `.chn` | One strip's settings | Text | **Yes** |
| `.efx` | One effect and its settings | Text | No: also carries the effect's input source |
| `.rou` | Routing | Text | Never: routing is off limits |
| `.mon` | Personal monitor (DP48) setup | Text | No |
| `.snp` | Snippet: chosen settings on chosen, fixed channels | Text | Possible, second choice |
| `.scn` | Scene: nearly the whole mixer | Text | Never |
| `.shw` | Show: a list pointing to its scene and snippet files | Text | Never |
| `console.bak` | Full backup, preferences included | Text | Never |

- All eight appear in the two console backups, and all are readable text. **[F]**
- `.mon` was missing from the expected list. The protocol document says these presets arrived with firmware 4.0 (p. 53). **[S]**
- The Compact manual says channel and effect presets can be stored on a USB drive and used "on a completely different X32 console" (p. 30), and it describes import and export for channel, effect and routing presets (pp. 31, 57) and scenes (p. 65). **[S]**
- Brashler says his `.chn` presets work on "all X32 and M32 models". **[S]** I found no example exported by a Compact itself. **[?]**

## What a channel preset looks like

This is a preset exactly as an M32C exported it, apart from spaces trimmed at the end of the first line. Seventy-five presets, this one included, are byte-for-byte the same on both mixers, so I take them to be factory presets **[I]** ([source](https://github.com/annunlord/audio/blob/f1feec546770048b151a6a51188fe4ce9c3c860a/backup/usb/M32C_1970-01-01_00h00/Channel/60-TJ%20Vocal.chn)):

```
#2.0# 48 "TJ Vocal" 0 %0011111100010100 1
/config "VOCAL" 1 BL
/delay OFF   0.3
/preamp +0.0 OFF ON 24 149
/gate OFF GATE -80.0 60.0 1  502  983 0
/gate/filter OFF 3.0 990.9
/dyn OFF COMP PEAK LOG 0.0 3.0 1 0.00 10 10.0  151 POST 0
/dyn/filter OFF 3.0 990.9
/eq ON
/eq/1 PEQ 124.7 +0.00 2.0
/eq/2 PEQ 479.8 -6.25 2.0
/eq/3 PEQ 1k97 +0.00 2.0
/eq/4 HShv 10k02 +4.25 2.0
```

### The first line

`#version# slot "name" type %flags 1` (protocol document, p. 135). **[S]**

The flags are 16 digits, read from the right starting at 0 (protocol document, p. 49):

| Digits | Meaning |
|---|---|
| 0 to 5 | Switched on: phantom, delay, low cut, gate, EQ, compressor |
| 8 to 13 | Section present: preamp, config, low cut, gate, EQ, compressor |

I compared flags with contents in all 156 channel presets in the two backups. The gate, EQ, compressor, delay and low cut flags always matched. **[F]** The "preamp present" flag did not: 149 presets set it without having a gain/phantom line. So the flags cannot be used to tell whether a file touches gain. Look at the lines.

### The lines

Field meanings are from [x32scene's format notes](https://github.com/phierceweb/x32scene/blob/c5daeea37965e4075e8f33deda0500e870c1c8e6/docs/format.md) and match the files. **[S]**

| Line | Contents | In our file? |
|---|---|---|
| `/gate`, `/gate/filter` | Gate | Yes |
| `/dyn`, `/dyn/filter` | Compressor | Yes |
| `/eq`, `/eq/1` to `/eq/4` | EQ, four bands on a channel | Yes |
| `/preamp` | Digital trim, polarity, **low cut** on/off, slope, frequency | No |
| `/headamp/NNN` | **Input gain and phantom power** | **Never** |
| `/config` | Name, icon, colour | No |
| `/delay` | Channel delay | No |
| `/mix` | **On/mute, fader**, main assignment, pan | **Never** |
| `/mix/01` to `/mix/16` | **Sends** to buses | **Never** |

- In the console-written files, `/config` has no input source field. **[F]** A forum user also reports that a preset does not change the source. **[S, extract only]**
- Presets that users saved on the X32 contain the whole `/mix` block, and four of the five contain the gain/phantom line. **[F]** So a preset a user saves on the console and shares is much riskier than one our app writes. If the app ever imports `.chn` files, it should strip those lines.

### Details that can break a file

- **A wrongly written value can silently spoil the rest of its line.** x32scene reports that a compressor ratio written `4` instead of `4.0` was rejected, and every later value on that line was ignored ([source](https://github.com/phierceweb/x32scene/blob/c5daeea37965e4075e8f33deda0500e870c1c8e6/docs/console-behavior.md#a-bad-token-aborts-the-rest-of-the-line)). **[S]**
- The mixer rounds values to its own steps, for example 200 Hz becomes 202.3 Hz (same page). **[S]** The app should write values that are already on those steps.
- Console files use plain line feeds, not Windows line endings, and pad the first line with spaces. **[F]** x32scene says the first line is optional; copying the console's form is safer.

## Loading a file on the console

1. Copy the `.chn` file to a FAT-formatted USB stick and put it in the mixer. (The Compact manual asks for FAT when recording to USB, p. 33.)
2. Press LIBRARY and open the Channel tab.
3. Import the file into one of the 100 preset slots. The manuals say to tap the **5th encoder**, pick the file with the 1st encoder and leave with the 2nd (Compact manual p. 31; Rack manual p. 44). Brashler says to press **UTILITY, then USB Drive Import**. This probably changed with firmware. **[?]**
4. SELECT the channel that should get the settings.
5. Use the 1st encoder to choose which parts to load.
6. Use the 2nd encoder to highlight the preset, then tap it to load.

Steps 4 to 6 are in the Compact manual, p. 57. **[S]**

**Importing and loading are separate.** Importing fills a library slot; loading changes the sound. **[S]** Importing into a used slot would presumably replace that preset, so the instructions must say "pick an empty slot". **[I]**

### What loading overwrites

The user can switch six parts on or off (Compact manual, p. 57). Brashler lists what each covers:

| Switch | Covers |
|---|---|
| **Head Amp** | **Gain, phantom power, polarity, low cut**, channel delay |
| Configuration | Name, colour, scribble strip |
| Gate | Gate |
| Compressor | Compressor |
| Equalizer | EQ, **not** low cut |
| **Sends** | All sends and **main bus settings** |

| Can loading change it? | Answer |
|---|---|
| Input gain, phantom | **Yes**, if the file has a `/headamp` line and Head Amp is on. A forum user reports the values landed on whichever channel was loaded. **[S, extract only]** |
| Sends | **Yes**, if the file has them and Sends is on. **[S]** |
| Fader | **Probably yes**, with Sends on: the file stores it and Brashler includes main bus settings. **[I]** |
| Mute | **Possibly.** The console writes the on/off state in the file. x32scene says it is not carried. The sources disagree. **[?]** |
| Input source, routing | **No** sign of it in channel presets. **[F]** |

**Which switches are on by default?** I found no source for the console. x32scene describes them all being on in X32-Edit. Assume all on. **[?]**

### Can a file hold only some parts?

**Yes, with good evidence.**

- The factory preset "Moshay Mix Bus" has no gate, preamp, low cut or delay lines, and its flags say so ([file](https://github.com/annunlord/audio/blob/f1feec546770048b151a6a51188fe4ce9c3c860a/backup/usb/M32C_1970-01-01_00h00/Channel/36-Moshay%20Mix%20Bus.chn)). **[F]**
- x32scene's author made a preset with only gate, EQ and compressor. X32-Edit showed exactly those three, and loading "wrote only those sections", with every switch on ([source](https://github.com/phierceweb/x32scene/blob/c5daeea37965e4075e8f33deda0500e870c1c8e6/docs/console-behavior.md#getting-a-file-onto-the-desk)). **[S]**
- Whether the console itself behaves the same from a USB stick is unconfirmed. **[?]**

### The low cut problem

Low cut is what removes rumble and handling noise from a vocal, so it matters. There are three ways to handle it:

1. **Tell the user to set it by hand (recommended).** On the mixer it is one encoder: turn for the frequency, tap for on or off (Compact manual, chapter 7, channel config screen). The web app shows "Low cut: on, 100 Hz" next to the file.
2. **Include `/preamp` without `/headamp`.** All 75 factory presets shared by both backups lack the gain/phantom line, and 74 of them do carry `/preamp`, so this shape is normal. **[F]** But it resets trim and polarity, and requires the Head Amp switch, which teaches a beginner to allow the one switch we want left alone.
3. **Use EQ band 1 as a low cut.** The EQ has a low cut band type (protocol document, p. 26). It stays under the Equalizer switch but uses up one of only four bands. **[I]**

## Outputs: buses, matrices and main

This matters because feedback cuts belong on the affected output.

- "Moshay Mix Bus" is a `.chn` file with **six** EQ bands. Channels have four, buses have six. So bus settings do live in the channel library. **[F]**
- The protocol document's load command accepts targets 0 to 71 (p. 52). [Maillot's own preset loader](https://github.com/pmaillot/X32-Behringer/blob/73870aa103bde6d7f5fe6898e837188b1107b3ea/X32SetPreset.c#L1060-L1070) uses the top of that range for buses, matrices (64 to 69), main stereo (70) and mono (71). **[S]**
- I found no real preset file saved from a matrix or main output, and no report of loading one there. **[?]**
- An output file should hold only `/eq` lines. A bus preset with `/mix` can set that bus's own fader: the factory one stores it fully down. **[F]**
- What happens when a four-band channel preset is loaded onto a six-band bus, or the reverse, is unknown. **[?]**

Even if this works, it is a weak fit for feedback. The right cut is found by listening at the mixer, where the laptop program is already connected. It could be useful for carrying a venue profile's known EQ.

## X32-Edit instead of a USB stick

X32-Edit is Behringer's free computer program for the mixer.

- It imports `.chn` files and can load them onto the connected mixer (x32scene, Brashler). **[S]** So a stick is not needed if there is a computer on the mixer's network.
- Its library is separate from the mixer's. x32scene found that importing and loading an effect preset left the mixer's own slot empty. **[S]**
- Anyone who can do this can run our laptop program instead, which is safer.
- **Its best use for us is checking files.** We can open a generated file in X32-Edit without a mixer and see which sections it recognises, before the real test. **[I]**

## Snippets as an alternative

A real `.snp` from the X32 backup holds only channel 4's EQ ([file](https://github.com/kirche365/x32-settings/blob/a3fd88a10b8660851d2288257b248a3043cfb8d7/X32_2024-12-22_11h43/Show_Scenes_Snippets/Trostberg.012.snp)). **[F]** Snippets can also hold bus, matrix and main EQ (protocol document, p. 134). **[S]**

They suit us less well:

- The channel number is fixed in the file, so a mistake in the web app hits the wrong channel. With `.chn`, the user picks the channel at the mixer.
- They sit in the show memory beside scenes and cues, where a stray press during a show can fire them. **[I]**
- They can hold mutes, faders and routing, and I found no load switches like the six above. **[S/?]**

A snippet's one advantage is setting several channels at once.

## Firmware versions

- `#4.0#` or `#2.0#` marks the format version, not the exact firmware: mixers on 4.06 and 4.09 write `#4.0#`. **[F]**
- **Older files on newer firmware are fine.** Both mixers hold factory presets marked `#2.0#`. **[F]** Brashler reports his work on firmware 2, 3 and 4. **[S]**
- Lines have grown: the compressor line has two more values in `#4.0#` than in `#2.0#`. **[F]** The app must write a matching version and line.
- **Newer files on older firmware: unknown.** I found nothing on whether the mixer warns, refuses or loads part of the file. **[?]** Ask users to have firmware 4 or later.

## Recommendation

**Worth supporting as a small optional extra, after testing. Do not make it part of the core of version one.**

- **Type:** `.chn` only, one per channel template.
- **Contents:** gate, compressor and EQ lines only. Never `/headamp`, `/preamp`, `/mix`, `/config` or `/delay`. Enforce this with an allow-list in the code.
- **Low cut:** shown as an instruction to set by hand.
- **Instructions:** import to an empty slot, turn Head Amp, Configuration and Sends off, select the right channel, then load.
- **Outputs:** wait until tested. If supported, EQ lines only.
- **Laptop program:** should set values directly over the network, not through files.

### Risks

| Risk | How bad | What to do |
|---|---|---|
| Wrong channel selected | Changes a good channel's sound | Load at soundcheck only; say "check the selected channel" |
| No preview and no confirmed undo | Old settings lost | Tell the user to save the channel to a free slot first |
| A badly written value is half-applied | Confusing, hard to spot | Copy the console's exact format; test by reading back |
| Library slot replaced | User loses a preset | "Pick an empty slot" |
| Stereo-linked channels | The partner channel may change too (x32scene) | Mention it; test it |
| Compressor or EQ boost raises level | Feedback | Keep make-up gain at 0; fader down when loading |
| Format is unofficial | A firmware update could break it | State which firmware was tested |

## What to test on the real X32 Compact

Do this outside events, with speakers down. Save a full backup to USB first, and note the firmware version.

Use a file like this. **It is my construction and has not been tested.** It has only allowed lines, in the format firmware 4 writes:

```
#4.0# 1 "App test" 0 %0011100000110000 1
/gate OFF GATE -80.0 60.0 1 502 983 0
/gate/filter OFF 3.0 990.9
/dyn ON COMP PEAK LOG -15.5 3.0 1 0.00 10 10.0 151 POST 0 100 OFF
/dyn/filter OFF 3.0 990.9
/eq ON
/eq/1 PEQ 124.7 +0.00 2.0
/eq/2 PEQ 496.6 -3.00 2.0
/eq/3 PEQ 1k97 +0.00 2.0
/eq/4 HShv 10k02 +0.00 2.0
```

First open it in X32-Edit, not connected to the mixer, and check that it shows only gate, EQ and compressor. Then:

1. **Import.** Does the Compact accept the file? Which buttons does it take, does it ask for a slot, and does it warn before replacing one?
2. **Default switches.** Which of the six are on, and is that remembered after a restart?
3. **The safety test.** Give a spare channel unusual gain, trim, polarity, low cut, delay, name, source, fader, mute and sends, with phantom on and nothing plugged in. Export a scene. Load the test file with **all six switches on**. Export again and compare. Only gate, compressor and EQ may differ.
4. **Did every value arrive?** Compare each value with the file, especially those late in the compressor line.
5. **Low cut.** Add a `/preamp` line but no `/headamp`. Do gain and phantom stay put? Are trim and polarity reset?
6. **Mute and fader.** Load a preset saved on the console, with Sends on and then off. Does the fader or mute move?
7. **Outputs.** Load a file with six EQ bands and nothing else (flags `%0001000000010000`) onto a bus, a matrix and main. Then try a four-band file on a bus.
8. **Undo.** Can the console undo a preset load?
9. **Linked pair.** Load onto one side of a stereo-linked pair. Does the other side change?
10. **Bad files.** Try Windows line endings, ratio `4` instead of `4.0`, and a missing first line. Is there an error, or a silent partial load?

Tests 1, 3 and 4 decide whether to build this at all.

## Side note for other tickets

The [reference skill](https://github.com/DXBMARK/x32-m32-osc-skill/blob/main/skill/x32-m32-osc-expert/references/scenes-snippets-presets-actions.md) names the network command types `chstrip`, `fx`, `routing` and `monitor`, sent as one piece of text. The current protocol document says `libchan`, `libfx`, `librout` and `libmon`, with separate values (pp. 50 to 53). Trust the protocol document, and test before using either.
