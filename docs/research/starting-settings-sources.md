# Where do trustworthy starting settings come from?

Research for issue #4. Sources were read in December 2026. Citations like [S1] point to the [source list](#sources).

## Short answer

1. **No single source is enough.** Use microphone makers for placement and angles, mixer makers' published starting tables for rough numbers, and named live engineers for what is safe on a stage.
2. **Trust the "where" and "why" more than the "how much".** Sources mostly agree that non-bass microphones need a low cut, that muddiness sits around 200–400 Hz, and that the attack of drums sits around 2–5 kHz. They disagree widely on how many dB, and on compressor ratio. A starting value is a first guess to be judged by ear.
3. **Do not store a fixed threshold as if it were universal.** It only fits one input level. Store what the processor should *do*, for example "no reduction on quiet singing, at most about 6 dB on the loudest", and set the threshold from the performer's own level.
4. **Safe defaults for beginners:** no gate on vocals, no make-up gain, few boosts, gentle compression.
5. **An SM58 and a Beta 58A need different wedge positions.** The SM58 rejects sound best from straight behind its tail. The Beta 58A rejects best about 55–60° to the side of its tail. The Beta 58A is also about 4 dB louder into the mixer.
6. **Feedback:** move things first, then lower the level, then make a few narrow cuts of 2–3 dB. If many pitches ring at once, or the cuts keep getting deeper, stop and move something.
7. **Reuse:** cite the sources, but write our own values and wording. Do not copy their tables or presets.

**Weakest areas:** I found no numeric EQ or compressor source for electric organ, and none specific to solo violin or saxophone on stage. Those need testing with real players.

### How to read this document

- **Source says** (or a plain citation): stated by the source.
- **Inference**: my conclusion from the sources.
- **Missing**: I looked and did not find it, so no number is given.
- **Suggested first draft**: my own cautious choice within what the sources support. None of these drafts has been tested on the X32.

## Terms in plain language

| Term | Meaning |
|---|---|
| Low cut (high-pass) | Removes everything below a chosen pitch: rumble, handling noise, pops. |
| EQ cut or boost | Turns one pitch area down or up. *Q* says how narrow the area is; high Q is narrow. A *shelf* affects everything above or below a point. |
| Gate | Turns a channel down when it is quieter than the *threshold*. *Range* is how far down. *Hold* and *release* decide how slowly it closes. |
| Compressor | Turns loud moments down. *Threshold* is where it starts. *Ratio* is how firmly it acts: at 3:1, 3 dB over the threshold comes out as 1 dB over. *Attack* and *release* are how fast it reacts and lets go. |
| Gain reduction | How many dB the compressor is turning the sound down right now. |
| Make-up gain | Extra level added after the compressor. It lifts everything, including quiet sound and spill. |
| Proximity effect | Directional microphones get bassier when very close to the source. |
| Cardioid, supercardioid | Pickup shapes. Both hear best in front. Cardioid hears least directly behind; supercardioid is narrower in front and hears least at two angles behind and to the side. |
| Null | The direction a microphone hears least. |
| Gain before feedback | How loud you can go before the system howls. |
| Ringing out | Raising the level carefully to find the pitches that howl first, then cutting them a little. |

## How much weight does a starting value deserve?

| Kind of advice | Weight | Why |
|---|---|---|
| Microphone pickup angle and wedge position | High | Measured by the maker, and different makers give the same picture. |
| "Fewer open mics, closer mics, speakers further away" | High | Follows from physics, and all sources agree. |
| Which pitch area to listen in, and why | Medium to high | Several independent sources overlap. |
| Attack, release and ratio | Medium to low | Ranges are wide, and much of the advice is for studios. |
| Exact dB of cut or boost | Low | Depends on instrument, microphone, placement, performer and room. |
| Exact threshold from a table | Very low | Only valid at the unknown level the author used. |

The sources say this themselves. PreSonus says the right EQ depends on the room and the tone of the instrument [P1, printed pp. 95–97], and calls its compressor values a jumping-off point [P1, pp. 92–93]. Paul White writes that he comes up with "slightly different figures every time I write on the subject" [SOS1].

**Examples of disagreement**

- **Vocal ratio:** 1.8:1 to 3.8:1 (PreSonus [P1, p. 92]), 2.5:1 (Yamaha solo vocals [Y1, p. 228]), 4:1 to 7:1 (Bill Gibson, live [S5]), 4:1 to 8:1 (Soundcraft, studio [SC, PDF p. 28]).
- **Kick "mud" cut:** −3.5 dB at 265 Hz, −7 dB at 400 Hz and −10 dB at 315 Hz, all in the *same* Yamaha library [Y1, p. 225].
- **Vocal low-mids:** Yamaha's church guide cuts male vocals at 325–350 Hz to remove mud [Y2, p. 2]. PreSonus lists 200–400 Hz as a place to *boost* for body [P1, p. 94]. Both can be right for different voices.

## Thresholds when we do not know the input level

**What the sources do**

- Yamaha and PreSonus print thresholds in dB [Y1, pp. 227–228; P1, pp. 92–93]. I found no stated input level to go with them in the parts I read.
- Bill Gibson, writing for Shure, sets a vocal threshold by behaviour: "so that there are times when there is no gain reduction and times when there are about 6 dB of gain reduction". Live, 6 dB or less is usually best [S5].
- Paul White's (studio) table lists gain reduction per source and gives no threshold at all [SOS1].
- Hugh Robjohns and Paul White note that their own threshold depended on "the absolute recorded level" [SOS2].
- For gates, Jon Burton sets the kick threshold so it opens on every hit but not on the snare [SOS3]. In a soundcheck he sets it low enough to catch all beats and asks for the quietest and loudest playing [SOS4].

**Inference: what a channel template should hold**

- Ratio, attack, release and a *target gain reduction*, not a bare threshold.
- A short procedure: set input gain, play or sing the loudest part, then lower the threshold until the meter shows the target. Then check that the quiet part shows no reduction.
- The app can calculate a first threshold from a measured loud peak:

  `threshold = loud peak − target reduction × ratio ÷ (ratio − 1)`

  Example: 6 dB at 3:1 gives a threshold 9 dB below the loud peak. This is arithmetic for a simple hard-knee compressor and a steady sound. Real peaks are shorter than the attack time, so expect less reduction, and finish by watching the meter.
- If input gain changes later, the threshold is wrong and must be checked again.

**Missing:** a source for the right input level on an X32 in particular. The manual pages I read show a −18 mark on the meter, but I found no recommended target.

## Risky settings for beginners

| Setting | What can go wrong | Safer start |
|---|---|---|
| Make-up gain | David Mellor: 6 dB of compression plus 6 dB of make-up gain costs 6 dB of feedback margin [AM]. Hugh Robjohns agrees that make-up gain, not compression itself, is the problem [SOS5]. Several Yamaha library entries include it [Y1, pp. 227–228]. | 0 dB. Never copy the "out gain" from a table. |
| Heavy vocal compression | When singing stops, the compressor lets go and the level rises; "this can easily cause massive feedback" [S5]. | 6 dB reduction at most, on the loudest parts. |
| Compression heard in wedges | Reduces the margin before feedback [SOS6]. | Little or none where the wedge is fed after the compressor. |
| Gate on vocals | One fixed threshold is hard to set when loudness varies, and the gate may not open when a voice tails off [SOS7]. So quiet singing can disappear (inference). The Yamaha library I read has no vocal gate [Y1, p. 227]. | Off. Mute unused microphones by hand. |
| Gate on snare top | Burton rarely does it, because the hi-hat spill audibly comes and goes [SOS3]. | Off. |
| Gate that closes fully | Sounds abrupt, and a missed hit disappears. Burton prefers a range of 20–30 dB [SOS3]. | Range about 20 dB. |
| EQ boosts, especially treble on vocals | Too much boost raises feedback risk [SC, PDF p. 12]. High boosts on a vocal mic can bring up the cymbals [Y2, p. 2]. | Cut first. Boost little and late. |
| Too much EQ | Yamaha calls over-EQing the most common mistake; extra cutting does not make feedback less likely [Y3, p. 5]. | Few, small cuts. |
| Boosting each EQ band fully to find feedback | Soundcraft describes this method [SC, PDF p. 18]. A sudden howl can hurt ears and speakers (inference). | Do not offer it in the app. |
| Loading a ready-made X32 channel preset | A preset can include the *Head Amp*, meaning input gain [B1, PDF p. 61]. | Never load Head Amp data. |

## Starting points per source

Ranges show what the sources say. "Studio" marks advice that was not written for a stage. Yamaha values are from the LS9 mixer library [Y1, pp. 225–228], PreSonus from the StudioLive manual [P1, pp. 92–97]. Some PreSonus table columns had to be rebuilt from scrambled PDF text, so check them before relying on any single one.

General low-cut rule: Shure says to filter out what lies below the lowest note of the instrument [S1, pp. 19–20]. Yamaha suggests raising the low cut until you clearly hear it, then backing off a little [Y2, p. 3].

### Vocals

| | What sources say | Suggested first draft |
|---|---|---|
| Low cut | Plosives below about 100 Hz (studio) [SOS8]; pops at 80 Hz and below (PreSonus) | About 100 Hz, then adjust by ear |
| EQ | Mud at 325–350 Hz for male voices [Y2, p. 2]; Yamaha library cuts one male voice 5 dB at 236 Hz; nasal 1–3 kHz, sibilance ("s" sounds) 7–12 kHz (studio) [SOS8] | Flat. If muddy, try −2 to −3 dB somewhere in 200–350 Hz |
| Gate | None in the Yamaha library | Off |
| Compressor | Ratio 1.8:1 to 8:1; attack 5–10 ms and release about 0.5 s live [S5] | 3:1, 5–10 ms, 0.3–0.5 s, at most 6 dB reduction, no make-up gain |

**Why:** the low cut removes pops and rumble that the voice does not need. The compressor keeps loud notes from jumping out.

**Do not add a treble boost at the start (inference).** The SM58 and Beta 58 already lift the 4–7 kHz area [S5], and boosts there invite feedback and cymbal spill.

**SM58 and Beta 58A compared**

| | SM58 | Beta 58A |
|---|---|---|
| Pickup | Cardioid | Supercardioid |
| Output | −56.0 dBV/Pa [S3, p. 5] | −51.5 dBV/Pa [S2, p. 2], about 4 dB hotter [S4] |
| Range | 50–15,000 Hz | 50–16,000 Hz, with extended lows and highs [S4] |
| Very close singing | 6–10 dB more bass below 100 Hz at 6 mm [S3, p. 4] | 6–10 dB more bass at 100 Hz at about 6 mm [S2, p. 1] |
| Wedge | Directly behind | 60° from the rear, "not directly behind it" [S2, p. 2] |

Shure does not call either one better, and says the Beta's benefit depends on correctly placed monitors [S4]. **Inference:** at the same input gain, the same singer hits a fixed threshold about 4 dB sooner on a Beta 58A. Channel templates must therefore be per microphone.

**Depends on the performer:** distance is the largest factor. Lips on the grille gives a full sound and best isolation [S2, p. 1]; moving away thins the sound and lowers the level. Each halving of distance adds about 6 dB [S1, pp. 19–20].

### Drums

| Source | What sources say | Suggested first draft |
|---|---|---|
| **Kick** | Cut 200–400 Hz for boxiness, small lift 2–5 kHz for click (Burton, live [SOS3]); Shure: about 2.5 kHz for impact [S1, p. 29]. Compressor 3:1 to 3.5:1 (Yamaha, PreSonus), up to 10:1 (studio [SOS1]). | No low cut. −3 dB around 300 Hz. Gate optional, 20–30 dB range. Compressor 3:1 if needed. |
| **Snare** | Little EQ beyond a low roll-off (Burton [SOS3]); about 5 kHz for attack [S1, p. 29]. Yamaha cuts 8.5 dB at 335 Hz; PreSonus points to 1 kHz instead. | Low cut by ear. EQ flat. Gate off. Compressor 2.5:1 to 3:1 if needed. |
| **Toms** | About 5 kHz for attack [S1, p. 29]. Cut around 300 Hz (PreSonus) or 670 Hz (Yamaha). Yamaha uses a gentle 2:1 expander rather than a gate. | Low cut raised until thin, then back [SOS3]. Gate only if ringing is a problem; test it with the cymbals playing. |
| **Hi-hat** | Low cut can go to 300–400 Hz ("Big Mick" Hughes [SOS4]). Avoid the puff of air from closing hats [S1, p. 29]. | Low cut about 300 Hz. No gate or compressor. |
| **Overheads** | For cymbals only: roll off lows, lift 10 kHz for sizzle [S1, p. 28]. PreSonus compresses very gently, 1.3:1. | Low cut by ear, otherwise flat, no compressor. |

**Why:** each drum microphone hears the whole kit. Low cuts and careful aiming reduce spill. Shure suggests aiming the snare microphone's null at the hi-hat [S1, p. 28].

**Small rooms:** overheads may not be needed, since vocal microphones already pick up the cymbals [SOS4].

**Disagreement:** libraries gate drums readily, and Yamaha's kick gate closes by 53 dB. Burton uses 20–30 dB [SOS3], and Mike Senior says gating should not be the default (studio [SOS9]).

### Bass

- **Sources:** cut rumble below about 50 Hz, weight at 80–100 Hz, boxiness at 180–250 Hz, edge at 2–4 kHz (studio [SC, PDF pp. 29–30]). For a miked bass amp, Shure cuts around 250 Hz and lifts around 1,500 Hz for clarity [S1, p. 27]. PreSonus finds boominess lower, at 125 Hz.
- **Compressor:** 1.7:1 to 2.6:1 (Yamaha, PreSonus) against 4:1 to 12:1 (studio [SC; SOS1]).
- **Suggested first draft:** no low cut, or a very low one (at or below 40 Hz; a four-string bass goes down to about 41 Hz). EQ flat. Compressor about 3:1, attack 15–50 ms, at most 6 dB reduction.
- **Why:** bass notes vary a lot in loudness, and the compressor evens them out. A slower attack keeps the start of each note.
- **Depends on:** direct cable or amp microphone, fingers or pick, and how much bass already comes from the stage amp.

### Electric guitar

- **Sources:** useful low cut from about 80 Hz (studio [SOS8]) to perhaps 200 Hz with an SM57 close to the amp (Hughes, live [SOS4]). Boxiness 200–300 Hz, bite 2–3 kHz (studio [SC, PDF p. 29]).
- **Compressor:** sources range from 2.4:1 to 12:1, but distorted guitar tends to be "self-compressing anyway" [SOS1].
- **Suggested first draft:** low cut 100 Hz, EQ flat, no gate, no compressor. Compress gently only for a clean sound that jumps out.
- **Placement matters more than EQ:** 1 inch from the speaker cone is bassy and resists feedback; 4 inches at the cone centre sounds natural; off-centre is duller [S1, p. 27].

### Acoustic guitar

- **Sources:** boominess at 100–200 Hz [SC, PDF p. 29] or 200–300 Hz [SOS8]; harshness 1–3 kHz; sparkle 5–10 kHz (both studio). Compressor from 2.5:1 (Yamaha) to 12:1 (studio).
- **Suggested first draft:** low cut about 100 Hz, −3 dB where it booms (search 100–300 Hz), no gate, compressor off or 2.5:1.
- **Placement:** about 8 inches from the sound hole is bassy, but a good start when feedback is a problem [S1, p. 22].
- **Feedback:** Yamaha warns that hollow guitars with built-in pickups can feed back when close to a monitor [Y4]. Moving the player or wedge comes before EQ.

### Keyboards

- **Sources:** most synth sounds need no compression (studio [SC, PDF p. 30]). For a miked keyboard amp, roll off bass for clarity and highs to reduce hiss [S1, p. 27]. Library values exist for piano: PreSonus cuts 300 Hz if boomy and 1–2 kHz if tinny.
- **Suggested first draft:** everything flat and off. Ask the player to go through their loudest and quietest sounds.
- **Why:** the sounds are already finished when they leave the instrument. Level differences between sounds are best fixed on the keyboard (inference).

### Electric organ

**Missing:** no source I read gives EQ, gate or compressor values for organ, direct or miked.

| Connection | What is known | Suggested first draft |
|---|---|---|
| **Direct cable** | Nothing organ-specific found. | Flat, no gate, no compressor. Set low cut only after hearing the lowest pedal or left-hand notes. |
| **Own speaker, miked** | Only Shure's general keyboard-amp advice [S1, p. 27]. | Low cut by ear, listen for hiss. |
| **Rotating speaker (Leslie)** | One mic at the top louvres, 3 inches to 1 foot away, sounds natural but lacks deep bass. Add a bottom mic for balance, or two at the top for stereo [S1, p. 28]. Not too close, because of wind noise; use foam shields [SOS10]. | Two microphones if possible: low cut on the top one, none on the bottom one. |

Whether the organ leaves by cable or speaker changes the channel template completely, so the app must ask. If a rotating-speaker *effect* is built in, a direct cable keeps it.

### Violin

- **Missing:** live EQ and compressor values for solo violin.
- **Nearest evidence:** little useful below about 150 Hz (studio [SOS8]). The lowest open string is 196 Hz (calculated, standard tuning). For *string sections* PreSonus cuts 3 kHz if shrill and 120 Hz and below if muddy. Yamaha compresses strings 2:1.
- **Suggested first draft:** low cut 120–150 Hz, EQ flat, no gate, no compressor. If harsh, search around 2–4 kHz and cut 2–3 dB.
- **Placement:** a small microphone between bridge and tailpiece is bright and limits feedback and spill [S1, p. 23]. DPA suggests under the bridge, between strings and body, or nearer the F-hole for more volume [D1].
- **Depends on:** clip-on microphone or built-in pickup. I found no source for pickups.

### Saxophone

- **Missing:** live EQ values specific to saxophone.
- **Nearest evidence:** horns already have plenty of energy at 2–5 kHz, so choose a microphone that does not emphasise it (Mike Schulze [S6]). PreSonus "horns": cut 1 kHz if honky, 120 Hz and below if muddy. PreSonus also suggests a 2 kHz boost for clarity, which pulls the other way.
- **Compressor:** very wide loudness range. Hugh Robjohns recommends mild compression; too much brings up key noise [SOS11]. Yamaha uses 1.7:1 for brass sections. Paul White's studio table goes to 6:1–15:1 for brass [SOS1], which I would not use live.
- **Suggested first draft:** low cut just below the lowest note: about 120 Hz for alto (lowest note about 139 Hz), 90 Hz for tenor (about 104 Hz), 60 Hz for baritone (about 69 Hz). EQ flat, no gate, compressor 2:1 with up to about 4 dB reduction.
- **Placement:** sound comes from both keys and bell. Into the bell is bright and resists feedback; a few inches above it, aimed at the holes, is natural [S1, p. 26]. DPA starts beside the bell, slightly to the player's right [D2].

## Feedback: placement, level, then cuts

### 1. Placement

**Where the microphone hears least, measured from its front**

| Pattern | Angle | Meaning for the wedge |
|---|---|---|
| Cardioid (SM58) | 180° [S1, pp. 8–9] | Straight behind the tail |
| Supercardioid (Beta 58A) | 120° [S2, p. 2], 125° [S7] or 126° [S1, pp. 8–9] | 54–60° to the side of the tail |

Shure's three numbers for supercardioid are close enough to be the same advice. Sennheiser independently gives about 120° for its supercardioid e 945 and 180° for its cardioid e 935 [SE1, SE2]. One Sound On Sound article says 35–45° off the rear axis [SOS12]. I would follow the microphone maker.

**In practice**

- **SM58:** one wedge in front of the singer, facing them, in line with the microphone's tail.
- **Beta 58A:** one wedge off to a side, or one on each side. A supercardioid still hears sound from directly behind, only about 12 dB weaker than from the front [S1, pp. 8–9].
- **Count from the microphone's tail, not from the singer (inference).** Tilt changes everything. For a level microphone at 1.5 m and a wedge 1 m in front, the wedge is already about 50° below the tail, close to a Beta 58A null. Tilt the tail 45° down and the same wedge sits almost straight behind it, which is wrong for a Beta 58A and right for an SM58. (My geometry, assuming the wedge speaker is 0.3 m above the floor.)
- A handheld microphone moves, so no wedge position is always right.

**Other placement rules**

- Put main speakers well in front of the microphones [SOS5].
- Get closer to the microphone. Halving the distance gives about 6 dB more [S1, pp. 19–20].
- Move speaker and microphone apart. Doubling that distance gives about 6 dB [S8].
- Move the wedge closer to the *performer's ears* so it can be turned down [S8]. This can conflict with the previous rule: a more distant wedge feeds back less, but sounds confused to the performer [SOS6].
- Use fewer open microphones. Each doubling costs 3 dB [S1, pp. 19–20], so going from one to eight costs about 9 dB.
- Never cup the grille. Both Shure guides say not to cover it [S2, p. 1; S3, p. 3]. An engineer quoted by Shure says a cupped microphone becomes essentially omnidirectional [S8], so its null is gone. Burton says cupping "will usually make any mic feed back" [SOS4].

### 2. Level

- Turn the wedge down to the lowest level that works for the performer [SC, PDF pp. 18–19].
- Leave a safety margin. Shure uses 6 dB [S1, pp. 19–20].
- Mute what is not in use.

### 3. A few narrow cuts on the affected output

| Question | What sources say |
|---|---|
| How deep to start? | 2–3 dB, increasing slowly if needed [Y3, p. 3]; about 3 dB [S8]. |
| How deep at most? | Rane: only the size of the problem plus a small margin, "a couple of dB, not tens of dB"; needing 20 dB means something else is wrong [R]. |
| How narrow? | Shure's feedback processors use 1/10 octave, about Q 14 [S9, PDF p. 6]. Rane warns that narrow, deep cuts stop fitting when temperature changes; wider and shallower lasts better [R]. |
| How many? | Little more is gained after 5–8 filters [S9, PDF p. 6]. |
| How much is gained? | Shure: typically 6–9 dB [S9, PDF p. 6]. Rane: only a couple of dB from automatic notching [R]. |
| When to stop? | When many pitches feed back at once, move microphones or speakers instead [S9, PDF p. 6]. |

**Which pitch?** Hoots and howls are often 250–500 Hz, singing tones about 1 kHz, whistles and screeches above 2 kHz [S8]. The X32 has a real-time analyser that its manual says helps identify feedback frequencies [B1, PDF p. 37].

**Suggested rule for the app (inference, to be tested):** start at −3 dB with a narrow cut, go no deeper than −6 dB, use at most 3–4 cuts per output, then return to placement. The X32's output buses have six EQ bands [B1, PDF p. 14], so Shure's 5–8 would use all of them.

**Engineers disagree about ringing out.** Yamaha [Y3], Shure [S8] and Soundcraft [SC] teach it. Burton advises against turning up a microphone on an empty stage until it howls, because "it doesn't really relate to the sound of a voice" [SOS4]. He listens to a talking voice instead.

**Inference:** let the *user* raise the level, slowly, while someone speaks into the microphone in its real position. Stop at the first faint ring, not at a howl. Warn everyone first, and make sure nobody is wearing in-ear monitors fed by that mix.

## May we reuse the material?

This is not legal advice.

- **Facts and methods are free; wording is not.** The US Copyright Office says copyright "does not protect facts, ideas, systems, or methods of operation", though it may protect how they are expressed [L1].
- **Copying a whole table is a separate risk in Europe.** The EU Database Directive protects substantial parts of a collection for 15 years, and also covers repeated copying of small parts [L2]. Norway has the same rule in section 24 of its Copyright Act [L3]. Whether a given settings table qualifies is a legal question I cannot settle.

| Source | Terms found | What we do |
|---|---|---|
| Shure website | No copying without written consent; personal printouts allowed [L4] | Cite and link, short quotes only |
| Shure live sound booklet | No copyright line found in the copy I read; assume protected | Same |
| Soundcraft guide (2001) | Personal or non-profit copying allowed, not for commercial gain [SC, PDF p. 39] | Same, since we cannot assume the app is always non-profit |
| PreSonus manual | © 2014, all rights reserved | Do not copy tables |
| Yamaha LS9 manual | © 2006; no reuse permission found | Do not copy tables |
| Behringer X32 manual | © 2016, all rights reserved | Cite only |
| Sound On Sound | Reproduction forbidden without written consent | Cite and link, short quotes only |
| Sennheiser, DPA, Rane, Audio Masterclass | Treated as protected; reuse terms not checked in detail | Cite and link |

**X32 presets.** Behringer released a free "Artist's Presets" library with firmware 2.0 in 2014 [B2]. Free to download does not mean free to redistribute. I found no licence, and did not check whether it is still available. Do not import it into the app.

**Recommended practice (inference):** choose each value ourselves from several sources, write our own "why", record which sources informed it, and mark values we have tested. Our own test results will become the best source for this microphone collection and room.

## Consequences for later decisions

**Channel template (#7)**

- Key it on source, microphone *and* connection (cable, own speaker, rotating speaker, clip-on).
- Store target gain reduction and a procedure, not a bare threshold.
- Default to vocal gate off and make-up gain 0.
- Give each value a confidence level. Organ, violin and saxophone start at "low".

**Feedback check (#10)**

- Ask for the microphone model first, then show the matching wedge position, including tilt.
- Limit both the number and the depth of cuts, then send the user back to placement.

## Open questions and what I could not verify

- Which input level should the app ask for on the X32?
- How narrow can X32 EQ bands be set? Needed for the feedback cuts.
- Are the wedge mixes fed before or after the channel compressor? This decides how risky vocal compression is.
- Does the wedge position hold in reality? Test the Beta 58A with the wedge behind and at 60°, with level and tilted microphone.
- Do the organ, violin and saxophone drafts work with real players?
- **Not read:** ProSoundWeb and Sweetwater (blocked), Audio-Technica (did not load), and textbooks such as the *Yamaha Sound Reinforcement Handbook* (no open copy used).
- **Not the maker's own copy:** the Shure booklet and several manuals came from university, dealer or archive sites. Newer editions may differ.
- **PDF layout:** I could read text but not view pages, so figures were not checked.

## Sources

Page numbers are those of the file or, where noted, the printed page.

**Shure**
- **[S1]** *Microphone Techniques for Live Sound Reinforcement*: <https://music.arts.uci.edu/dobrian/w14/music151/shuremicrophonetechniques.pdf>
- **[S2]** Beta 58A user guide: <https://pubs.shure.com/view/guide/BETA58A/en-US.pdf>
- **[S3]** SM58 user guide: <https://pubs.shure.com/view/guide/SM58/en-US.pdf>
- **[S4]** Difference between SM58 and Beta 58A: <https://www.shure.com/en-US/insights/faq-whats-the-difference-between-the-sm58-and-the-beta58a>
- **[S5]** Bill Gibson, *Vocal miking tips*, 2012: <https://www.shure.com/en-US/insights/vocal-miking-tips-2>
- **[S6]** *Choosing a saxophone microphone*: <https://www.shure.com/en-MEA/insights/choosing-a-saxophone-microphone>
- **[S7]** Polar pattern basics: <https://www.shure.com/en-US/insights/microphone-directionality-polar-pattern-basics>
- **[S8]** *How to control feedback in a sound system*: <https://www.shure.com/en-US/insights/how-to-control-feedback-in-a-sound-system>
- **[S9]** DFR22 feedback reducer guide: <https://archive.org/download/manualsonline-id-a004209d-1f98-4f17-9854-def2a3f589a2/a004209d-1f98-4f17-9854-def2a3f589a2.pdf>

**Mixer makers**
- **[Y1]** Yamaha LS9 owner's manual, 2006: <https://wiki.millersville.edu/download/attachments/47056054/ls9_manual.pdf?api=v2>
- **[Y2]** Brett Armstrong for Yamaha, *Sound System Tips & Tricks*: <https://www.yamaha.com/US/houseofworship/downloadables/Audio-System-How-to-Guides/Sound-System-Tips-Tricks-Updated.pdf>
- **[Y3]** Brett Armstrong for Yamaha, *How to Tune a Sound System*: <https://www.yamaha.com/US/houseofworship/downloadables/Audio-System-How-to-Guides/How-to-Tune-a-Sound-System-Updated.pdf>
- **[Y4]** Yamaha, *How to Mix Live Music*: <https://asia-oceania.yamaha.com/en/audio/portable-pa/explore/how-to-mix-live-music/>
- **[P1]** PreSonus StudioLive AI owner's manual, 2014 (printed page numbers): <https://albuquerquecentralnm.adventistchurch.org/file/903/StudioLiveAI+Owners+Manual.pdf>
- **[SC]** *The Soundcraft Guide to Mixing*, 2001: <https://music.arts.uci.edu/dobrian/w14/music151/thesoundcraftguidetomixing.pdf>
- **[B1]** Behringer X32 Compact manual, 2016: <https://www.adorama.com/col/productManuals/BEX32COMPACT.pdf>
- **[B2]** Sonicstate on the X32 Artist's Presets, 2014: <https://sonicstate.com/news/2014/03/17/behringer-launches-artist-presets-library-for-x32/>

**Sound On Sound and Audio Masterclass**
- **[SOS1]** Paul White, compression and limiting, 1996 (studio): <https://www.soundonsound.com/techniques/compression-limiting>
- **[SOS2]** Hugh Robjohns and Paul White, violin session, 2003 (studio): <https://www.soundonsound.com/techniques/studio-sos-violin-recordings>
- **[SOS3]** Jon Burton, *Engineering Drums Live: Part Two*, 2014: <https://www.soundonsound.com/techniques/engineering-drums-live-part-two>
- **[SOS4]** Jon Burton, *Effective Soundchecking*, 2012: <https://www.soundonsound.com/techniques/effective-soundchecking>
- **[SOS5]** Hugh Robjohns, causes of feedback, 2023: <https://www.soundonsound.com/sound-advice/q-how-do-figure-out-whats-causing-feedback>
- **[SOS6]** David Mellor, *Stage Monitoring & Monitor Mixing*, 2005: <https://www.soundonsound.com/techniques/stage-monitoring-monitor-mixing>
- **[SOS7]** Matt Houghton, gates and expanders, 2018: <https://www.soundonsound.com/techniques/production-techniques-using-gates-expanders>
- **[SOS8]** Mike Senior and Paul White, *Using EQ*, 2001 (studio): <https://www.soundonsound.com/techniques/using-eq>
- **[SOS9]** Mike Senior, gating drum close mics, 2016 (studio): <https://www.soundonsound.com/sound-advice/q-should-drum-close-mics-be-gated>
- **[SOS10]** Paul White and Hugh Robjohns, recording a Leslie, 2008: <https://www.soundonsound.com/sound-advice/q-how-do-you-record-leslie-speaker>
- **[SOS11]** Hugh Robjohns, brass and reeds, 1999: <https://www.soundonsound.com/node/4918798>
- **[SOS12]** Paul White, polar patterns, 2007: <https://www.soundonsound.com/techniques/using-microphone-polar-patterns-effectively>
- **[AM]** David Mellor, compression on stage, 2009: <https://www.audiomasterclass.com/blog/if-you-use-compression-on-stage-will-your-sound-sparkle-or-will-unholy-feedback-ensue>

**Other makers**
- **[SE1]** Sennheiser e 945: <https://docs.cloud.sennheiser.com/en-us/evolution-wired/manual-e945-using.html>
- **[SE2]** Sennheiser e 935: <https://docs.cloud.sennheiser.com/en-us/evolution-wired/manual-e935-using.html>
- **[D1]** DPA, violin: <https://www.dpamicrophones.com/mic-university/how-to-mic-a-violin>
- **[D2]** DPA, saxophone: <https://www.dpamicrophones.com/mic-university/how-to-mic-a-saxophone>
- **[R]** Dana Troxel, RaneNote 158, 2005: <https://www.ranecommercial.com/legacy/note158.html>

**Legal**
- **[L1]** US Copyright Office FAQ: <https://www.copyright.gov/help/faq/faq-protect.html>
- **[L2]** EU Database Directive 96/9/EC, articles 7 and 10: <https://www.legislation.gov.uk/eudr/1996/9/data.html>
- **[L3]** Schjødt law firm on Norway's section 24: <https://schjodt.com/news/when-your-former-founder-takes-the-database>
- **[L4]** Shure website terms: <https://www.shure.com/en-US/legal/terms-and-conditions-of-website-use>
