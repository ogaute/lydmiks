# What a program can read and change on the X32 Compact

Research for issue #2, done 22 December 2026. Nothing here has been tried on our own mixer yet.

## Short answer

- **Yes, everything version one needs is reachable over the network.** A program can read and change low cut, EQ, gate and compressor on all 32 channels, EQ on every output, and names. It can read level meters and the 100-band analyzer.
- **Channels have 4 EQ bands plus a separate low cut. Outputs have 6 EQ bands and no separate low cut.** Outputs here means the 16 buses, 6 matrices, main left/right and main mono.
- **The console pushes changes made on its surface** to an app that asks every few seconds (`/xremote`). It does *not* send back the app's own changes, so the app must read each value back.
- **Messages can vanish without an error.** The app must check every write, retry, and re-read everything now and then.
- **There is one shared analyzer.** To look at another wedge, the app must move the analyzer's source, and the operator or another app can move it away again. How visible that is on the console screen is the main open question.
- **At most four apps** can receive pushed changes at once, according to the protocol document. What a fifth gets is unknown.
- **The protocol is unofficial.** It fits several independent programs and one published capture from a real X32 Producer, but it must be tested on our Compact.

## Words used here

| Word | Meaning |
|---|---|
| OSC | The message format. A message has an address, such as `/ch/01/eq/1/f`, and values. |
| UDP | How messages travel. Fast, but with no receipt: a lost message gives no error. |
| Client | Any program talking to the mixer: our app, X32-Edit, Mixing Station. |
| Bus, matrix | Outputs inside the mixer. A wedge or in-ear mix is normally fed from a bus. |
| Q | How narrow an EQ band is. High Q is narrow, low Q is wide. |
| Analyzer (RTA) | Shows how much sound there is at each pitch, in 100 slices. |

## Sources and how far to trust them

| Short name | What it is | Trust |
|---|---|---|
| **[P]** | [Unofficial X32/M32 OSC Remote Protocol][P], Patrick-Gilles Maillot, version 4.09-03 dated 3 Dec 2026, linked from [the author's page][Psite]. Page numbers are the printed ones. | Best available. It builds on Behringer's own 2012 document, but says Behringer is not involved and that some areas may be inaccurate (p. 2). |
| **[M]** | [X32 Compact user manual][M], Behringer | Official, but covers the surface, not the protocol. It says remote control is OSC-based (p. 11). |
| **[B]** | [X32 Compact product page][B] and [firmware 4.15 release notes][FW] | Official |
| **[E]** | [Notes on a capture from a real X32 Producer, firmware 4.13][E], by the author of an X32 emulator | Third party, one console, not checked by us |
| **[MS]** | [Mixing Station documentation][MS], a widely used remote app | Third party, practical experience |
| **[C]**, **[T]**, **[F]**, **[X]** | Source code of [Bitfocus Companion's X32 module][C], [tabula][T], [Feedback Fader][F] and [Maillot's own tools][X] | Shows what others do. [T] says it is tested mostly against an emulator. |
| **[S]** | [The DXBMARK skill][S] | Derived from an older version of [P] (4.06-09, March 2022). See the check below. |

"Inferred" below means our conclusion, not something a source states.

## How values work

A setting can be sent in two ways ([P] p. 12-14, 80):

1. **Direct**: `/ch/01/eq/1/g` with a number from 0.0 to 1.0, which stands for the lowest to the highest setting. Choices such as filter type are sent as whole numbers.
2. **As text**: address `/` with a line such as `ch/01/mix/fader -5`, using real units. Several settings can go in one line.

The mixer only knows fixed steps. A value between two steps is rounded to the nearest ([P] p. 13), so **the value you read back can differ slightly from the one you sent**.

- Even steps: `position = (value - min) / (max - min)`
- Logarithmic steps, used for frequency, Q, hold and release: `position = log(value / min) / log(max / min)`. For Q, use 10 as "min" and 0.3 as "max".

We compared the logarithmic formula with the printed low cut and Q tables ([P] p. 153-154). All 101 and 72 rows match to within display rounding.

**Undo must save the 0.0-1.0 numbers, not the text form.** The text is rounded. The 72 Q steps give only 51 different printed values ([P] p. 154), and [E] reports that an EQ gain of -11.25 dB is printed as "-11.2". Restoring from text could therefore land on a neighbouring step (inferred).

## Channel settings (`/ch/01` to `/ch/32`)

All from [P] p. 25-26. Step counts are the document's, or worked out from its step size.

### Low cut (removes rumble)

| Setting | Address after `/ch/NN` | Range | Steps |
|---|---|---|---|
| On/off | `/preamp/hpon` | off, on | 2 |
| Frequency | `/preamp/hpf` | 20-400 Hz, logarithmic | 101 |
| Steepness | `/preamp/hpslope` | 12, 18, 24 (dB per octave, inferred) | 3 |

The same `/preamp` group also holds `trim` (digital gain) and `invert` (polarity). Input gain is off limits for our app, so **write the three low cut addresses one by one, never the whole `/preamp` group**. Real input gain and phantom power are elsewhere, under `/headamp` ([P] p. 43).

### EQ: four bands (`/eq/1` to `/eq/4`)

| Setting | Address | Range | Steps |
|---|---|---|---|
| Whole EQ on/off | `/eq/on` | off, on | 2 |
| Type | `/eq/N/type` | low cut, low shelf, PEQ (normal bell), VEQ (vintage bell), high shelf, high cut | 6 |
| Frequency | `/eq/N/f` | 20 Hz-20 kHz, logarithmic | 201, about 1/20 octave each |
| Gain | `/eq/N/g` | -15 to +15 dB in 0.25 dB | 121 |
| Q | `/eq/N/q` | 10 (narrow) to 0.3 (wide), logarithmic | 72 |

There is no on/off for a single band in the list. Setting its gain to 0 dB neutralises a bell or shelf (inferred). It would not neutralise a low cut or high cut type.

### Gate (turns down a quiet channel)

| Setting | Address | Range | Steps |
|---|---|---|---|
| On/off | `/gate/on` | off, on | 2 |
| Mode | `/gate/mode` | EXP2, EXP3, EXP4, GATE, DUCK | 5 |
| Threshold | `/gate/thr` | -80 to 0 dB in 0.5 dB | 161 |
| Range (how far it turns down) | `/gate/range` | 3-60 dB in 1 dB | 58 |
| Attack | `/gate/attack` | 0-120 ms in 1 ms | 121 |
| Hold | `/gate/hold` | 0.02-2000 ms, logarithmic | 101 |
| Release | `/gate/release` | 5-4000 ms, logarithmic | 101 |
| What it listens to | `/gate/keysrc` | off or one of 64 sources | 65 |
| Listening filter | `/gate/filter/on`, `/type`, `/f` | on/off, 9 types, 20 Hz-20 kHz | 2, 9, 201 |

### Compressor (`/dyn`)

| Setting | Address | Range | Steps |
|---|---|---|---|
| On/off | `/dyn/on` | off, on | 2 |
| Mode | `/dyn/mode` | compressor, expander | 2 |
| Detection, curve | `/dyn/det`, `/dyn/env` | peak or RMS, linear or logarithmic | 2, 2 |
| Threshold | `/dyn/thr` | -60 to 0 dB in 0.5 dB | 121 |
| Ratio | `/dyn/ratio` | 1.1, 1.3, 1.5, 2, 2.5, 3, 4, 5, 7, 10, 20, 100 | 12 |
| Knee | `/dyn/knee` | 0-5 in 1 | 6 |
| Make-up gain | `/dyn/mgain` | 0-24 dB in 0.5 dB | 49 |
| Attack | `/dyn/attack` | 0-120 ms in 1 ms | 121 |
| Hold | `/dyn/hold` | 0.02-2000 ms, logarithmic | 101 |
| Release | `/dyn/release` | 5-4000 ms, logarithmic | 101 |
| Before or after EQ | `/dyn/pos` | before, after | 2 |
| Mix | `/dyn/mix` | 0-100 % in 5 % | 21 |
| Auto timing | `/dyn/auto` | off, on | 2 |
| What it listens to, and filter | `/dyn/keysrc`, `/dyn/filter/...` | as for the gate | as for the gate |

Ratio is a list, so templates can only use these 12 values. **Make-up gain raises the level and so the feedback risk**. The app should treat it with the same care as a fader (our advice).

## Output EQ

| Output | Address | Bands | Filter types | Source |
|---|---|---|---|---|
| 16 buses | `/bus/01`-`/bus/16` + `/eq/1`-`/eq/6` | **6** | the same 6 as channels | [P] p. 31 |
| 6 matrices | `/mtx/01`-`/mtx/06` + `/eq/1`-`/eq/6` | **6** | the same 6, plus 8 crossover types | [P] p. 33 |
| Main left/right | `/main/st/eq/1`-`/6` | **6** | the same 6, plus 8 crossover types | [P] p. 35 |
| Main mono/centre | `/main/m/eq/1`-`/6` | **6** | the same 6, plus 8 crossover types | [P] p. 37 |

Frequency, gain and Q have the same ranges and steps as on channels. The manual confirms six bands on buses, main and matrices ([M] p. 10, 31, 45).

- **Low cut on an output uses up an EQ band**, by setting that band's type to low cut. There is no separate low cut in the bus list ([P] p. 31).
- **Do not touch crossover types.** They split sound between speakers. When one is active, band 2 or band 5 may be ignored ([P] p. 33, [M] p. 31). If the app finds one, it should leave that EQ alone and say why (our advice).
- **One main left/right EQ serves both sides.** The protocol lists one `/main/st` EQ, not one per speaker.
- **Six bands is a small budget.** The app must count how many are free before suggesting a feedback cut, and must not overwrite a band already in use.
- The narrowest setting, Q 10, is about 1/7 octave wide (calculated with the standard formula). The mixer also has 31-band graphic EQs as effects, but using one takes an effect slot and changes an insert, which goes beyond version one's rule on routing.

## Linked pairs

Neighbouring channels, buses and matrices can be linked as stereo pairs (`/config/chlink`, `/config/buslink`, `/config/mtxlink`, [P] p. 20). `/config/linkcfg` decides whether EQ and dynamics follow the link (p. 21). **Changing channel 1 may therefore also change channel 2** (inferred). The app should read the links first, save both sides, and tell the user. Stereo keyboards and in-ear mixes are likely cases.

## Names

`config/name` holds up to 12 characters, on channels, buses, matrices and main ([P] p. 25, 31, 33, 35). Icon and colour can also be set. Two cautions:

- The app can guess a source from the name, but should ask the user. Names are free text.
- Norwegian letters are untested. We found nothing on æ, ø and å.

## Meters

- Ask with `/meters`, or `/batchsubscribe` under a name of your own. Updates come about every **50 ms**, or slower if you ask, for **10 seconds** ([P] p. 16, 78).
- The rate "may be variable" depending on how busy the console is ([P] p. 16).

| Request | Gives | Useful for |
|---|---|---|
| `/meters/1` | 32 input levels, 32 gate reductions, 32 compressor reductions | Is there sound? Is the gate or compressor working? |
| `/meters/2` | Buses, matrices and main, with compressor reductions | Output levels |
| `/meters/6` + channel number | Four meters for one channel | A detailed view of one channel |
| `/meters/15` | The 100-band analyzer | Feedback |

Contents are from [P] p. 17-19. Levels are linear, where 1.0 is digital full scale. A gate or compressor reading of 1.0 appears to mean "no reduction". That is inferred from an example of a quiet channel ([P] p. 78), so test it.

## The 100-band analyzer

**Format** ([P] p. 19): each update holds a count and then 100 signed 16-bit numbers, low byte first. Divide each by 256 to get dB, from -128 (silence) to 0 (clipping). [F] reports the same decoding against a real X32 Rack.

**Rate**: up to about 20 updates per second. We found nothing on how much smoothing the console adds. Analyzer decay, detector type, gain and peak hold can be set ([P] p. 58-59), but whether they alter these numbers is unknown.

**Frequencies** ([P] p. 19): fixed, from about 20 Hz to 18.66 kHz. We checked the printed list: it follows **ten bands per octave**, `1250 x 2^((n - 60) / 10)` Hz for n = 0 to 99, to within rounding.

| Band n | 0 | 20 | 40 | 60 | 70 | 80 | 99 |
|---|---|---|---|---|---|---|---|
| Hz | 20 | 78 | 313 | 1250 | 2500 | 5000 | 18,660 |

- [F] instead assumes an even spread from 20 Hz to 20 kHz and says it never confirmed it. The two differ by up to about 7 %, nearly one band. Use the document's list, and check it with a test tone.
- One band is about 7 % wide, twice the size of an EQ frequency step. The analyzer can point to the right area, but not the exact pitch. Comparing neighbouring bands may narrow it down (inferred, test it).

### Choosing what the analyzer listens to

The protocol lists a single analyzer source, not one per screen or client ([P] p. 62), and [MS] says most mixers have only one analyzer. Three addresses are involved, **with different numbering**:

| Address | Role | Numbering |
|---|---|---|
| `/-action/setrtasrc` | Command that selects the source ([P] p. 69) | Same as the row below. The document's own list is garbled for some ranges. |
| `/-stat/rtasource` | What it listens to now ([P] p. 62) | 0-31 channels, 48-63 buses, 64-69 matrices, 70 main, 71 mono, 72 monitor. **Add 98 for after the EQ.** |
| `/-prefs/rta/source` | The stored choice for the analyzer page ([P] p. 58) | 0 none, 1 monitor, 2-33 channels, 50-65 buses, 66-71 matrices, 72 main, 73 mono |

Example: bus 1 after its EQ is `48 + 98 = 146`. A [capture of start-up traffic, in a file named for the iPad][G], shows `setrtasrc` sent with 98 and 118, so the +98 rule seems to apply there too (inferred).

[P] warns that after a console reset, `rtasource` "may not reflect" what the analyzer page shows (p. 62).

### Does this disturb the operator?

**Not settled by any source.** What we know:

- The manual says the channel EQ and graphic EQ pages always show their own channel or bus, whatever the general analyzer source is ([M] p. 33). With only one analyzer, opening such a page probably moves the source, and **our stream would then silently show something else** (inferred).
- With "Solo Priority" on, pressing solo swaps the analyzer to the monitor signal on the analyzer page and the graphic EQ view ([M] p. 47).
- Mixing Station has an option that always moves the source to the open channel ([MS], "RTA Follow"). So other apps on the network can move it too. Its notes for another brand say that mixer always takes the analyzer back, "in comparison to the XM32 series", which hints that the X32 does so less often.
- Changing `/-prefs/rta/...` changes the operator's stored preferences. Prefer the `setrtasrc` command (our advice).

**Suggested behaviour:** say that the analyzer will be borrowed, remember the source, switch, keep checking `/-stat/rtasource`, throw away readings when it does not match, and put it back afterwards. If someone moves it, pause and ask. Do not fight over it.

This changes no sound. It still changes something on the console, so the user should approve it.

## Seeing changes made on the console

1. Send `/xremote`. For the next **10 seconds** the console sends every parameter change, from its own surface or from another client ([P] p. 9-10).
2. Send it again before the time is up. Published programs vary: every 9 seconds (Maillot's examples, [P] p. 177), about 6 ([T]) or 1.5 ([C]). About every 5 seconds leaves room for a lost message (our advice).
3. Changes that only affect the console's screen, such as its view buttons, may not be sent ([P] p. 9).
4. **Your own changes are not sent back to you.** The document describes the push as answering "a set command from another client" or a console change (p. 10). [C] works around this by sending commands from a different network port than it listens on, so that the console treats it as two clients. That gives confirmation, but may cost one of the four places (inferred).

`/xremote` sends only changes, never the current state. On connecting, the app must first read everything it needs.

`/subscribe`, `/formatsubscribe` and `/batchsubscribe` instead repeat chosen values at a fixed pace. They also last 10 seconds and are extended with `/renew`, or by asking again. A late `/renew` has no effect ([P] p. 76-78).

**After someone loads a scene, re-read everything.** The author of [F] [writes][F2] that the console does not reliably send every change after a scene recall. We found no confirmation, and re-reading is safe either way.

## How many programs can connect

| Claim | Source |
|---|---|
| At most **four** active `/xremote` clients | [P] p. 9 |
| **Ten** remote devices at once | [A networking guide][D], a blog |
| Some mixers have a hard limit, see the mixer's manual | [MS] FAQ |

The Compact manual gives no number that we could find. Search results also quote an older X32-Edit manual as saying it is designed for up to four wired clients. We could not open that document, so treat it as a lead.

Plan for four. **Our laptop program should be the only thing that talks to the mixer**, with phones and tablets connecting to the laptop. Then our app takes one place however many screens are open. That fits the shape already chosen. No source describes an error when the places are full, so the app may simply hear nothing. It should warn if a known change never arrives.

## Lost messages

UDP reports no error when a message is lost. The document warns especially about large bursts of replies over slow Wi-Fi (p. 6, 54). Others have seen it: one project notes 20-50 of 693 replies lost on a busy network, though on the smaller XR18 mixer ([source][H]). Mixing Station re-reads everything in the background and says it can still be out of step for up to a minute ([MS], network traffic).

**Recipe for one approved change (our advice):**

1. Read and store the current 0.0-1.0 value.
2. If it differs from what the user saw when approving, stop and ask again.
3. Send the change.
4. Read it back after a short pause. A library author warns that a value read straight after a change can still be [the old one][W].
5. Compare with the nearest allowed step, not the exact number sent.
6. If there is no answer or an old value, try again a couple of times, then tell the user plainly.

Undo is the same recipe with the stored values. If someone has changed the setting since, ask before overwriting it.

- Read in small batches and wait for the answers. [T] keeps at most 32 questions open.
- Text commands sent to `/` are echoed back ([P] p. 80). This shows that the message arrived. It does not show which rounded value was stored.
- The console's own undo has **one step only** ([P] p. 71). Do not rely on it, and do not use it: it may be the operator's safety net.
- Several changes sent together are not all-or-nothing. A template can end up half applied, so check every value and offer to finish or undo.

## Finding the mixer

- The mixer listens on UDP port **10023** and answers to the address and port the question came from ([P] p. 6).
- `/xinfo` returns its network address, name, model and firmware ([P] p. 10). In `/info`, a Compact calls itself **`X32C`** ([P] p. 11).
- **Broadcast search:** send `/xinfo` to everyone on the local network and see who answers. The document does not describe this, but Maillot's own [X32_Command][X], [C] and [T] all do it.
- **It will not always work.** Broadcasts normally stay within one network, and guest Wi-Fi often blocks devices from each other. The laptop may also be on two networks, and its firewall may block the answer. Offer typing the address by hand, which is shown on the mixer under Setup, Network ([M] p. 33, 54), and remember the last one that worked.
- **More than one mixer may answer.** Show name and model and let the user pick.
- The document describes no login or password, so assume that anyone on the network can change the mixer (inferred). Keep it off public Wi-Fi.

## The Compact, and firmware differences

**The Compact has the full processing with fewer sockets and faders:** 16 microphone inputs, 17 faders and 8 XLR outputs, but 32 channels, 16 buses, 6 matrices and main left/right/centre ([B], [M] p. 4). For our app:

- Same addresses as the large X32. [P] lists no Compact exceptions for EQ, gate, compressor or analyzer.
- Channels 17-32 exist, but have no microphone socket on the Compact itself. They normally come from a stage box or the computer ([M] p. 9).
- Which wedge hangs on which bus depends on routing. The app may read routing but must not change it. Ask the user which bus feeds which wedge.
- Bank and button numbering differ slightly ([P] p. 61, 119). We need neither.

**Firmware:**

- Newest official version is **4.15**, dated July 2026 in its file name. Its notes list new stage box and hardware support and one fix, nothing about remote control ([FW]).
- [P] covers firmware 4.0 and later. It marks some addresses as new in 4.0, and none of the ones listed above are among them.
- [F] read the analyzer on a Rack with firmware 2.07, so that part is old and stable.
- [E] reports that about 16,000 settings on a Producer with 4.13 answered with the expected type of value.
- We did not find a complete official change history covering remote control. Read the version on connecting, show it, and warn if it is below 4.0. **We do not know which version our mixer has.**

## Check of the DXBMARK reference

Compared with the current original document. Correct: ranges for low cut, channel EQ, gate and compressor; output EQ bands; all 100 analyzer frequencies (identical list); analyzer decoding; the four-client limit. Problems:

| The skill says | The original says | Matters? |
|---|---|---|
| `/preamp/hpon` "Sets **Phantom power** off or on" (address catalogue, OSC-0179) | "Sets **HPF** off or on" (p. 25). Phantom is `/headamp/.../phantom` (p. 43). Probably a mistake copied from the older edition. | **Yes.** Phantom power is off limits for us, low cut is not. |
| There is no `/renew` for meters | Its example is `/renew` with `meters/5` (p. 9). The iPad-named [capture][G] does the same. | Yes |
| A bare `/renew` also extends `/xremote` | It renews subscriptions (p. 78-79). For `/xremote` it says to send `/xremote` again (p. 9). | **Yes.** Trusting this could silently stop updates. |
| `/formatsubscribe` and `/batchsubscribe` take an alias, a pattern and an optional rate | They also need two whole numbers before the rate (p. 76-78) | Yes |
| Level formula changes slope at -50 dB, and 0.0625 is -70 dB | It changes at -60 dB, and 0.0625 is -60 dB (p. 131, 157) | Only for faders and sends, which we do not change |
| `/meters/5` group choices start at 1 | 0 is also valid: DCA 1-8 (p. 18) | No |

It is based on an edition more than four years older. Use it as an index, and the original as the reference.

## Must be tested on the real mixer

With speakers and wedges off or turned down, unless noted. Save a scene first.

**Before building anything on it**

1. Read model and firmware. Does the Compact answer `/xinfo`, both directly and by broadcast?
2. Change one value of each kind (low cut, EQ, gate, compressor; bus, matrix and main EQ) and read it back. Compare with the screen.
3. **Low cut on/off (`hpon`) must not touch phantom power.** Test with nothing plugged into that input.
4. Send values between steps. Does the console round as expected?
5. Turn knobs on the surface. Does every change reach the app? How fast?
6. Confirm that our own changes are not sent back, and whether a second port solves it.
7. How soon after a change is the new value readable?

**Analyzer**

8. Does `setrtasrc` change `/meters/15`? What happens on the console's analyzer page and EQ page, and to the stored choice?
9. While the app listens, open an EQ page, press Select and press solo. Does the source move, and does `/-stat/rtasource` tell us?
10. Play tones at known frequencies. Do the band numbers match the list? Try some between two bands.
11. Do gain, auto gain, decay, detector and peak hold change the numbers?
12. How many updates per second really arrive?
13. Can feedback be told apart from a long sung or organ note? This needs a wedge and the Beta 58 at low level, with ear protection and someone at the fader.

**Reliability**

14. Connect several programs. What does a fifth client get? Do meters count towards the limit?
15. Read all channels and outputs over the Wi-Fi we will really use. How many answers go missing?
16. Load a scene. Are all changes sent, or only some?
17. Change one side of a linked pair. Does the other follow, and are we told about both?
18. Save, change and undo a whole channel. Are all values identical afterwards?
19. Does it still accept changes when the console is locked ([M] p. 11)?
20. Names with æ, ø, å and with 12 characters.
21. Pull the network cable and restart the mixer. Does the app notice and recover?

## What we could not confirm

- Anything on a real X32 Compact. No message was sent to a mixer.
- The four-client limit from an official source, and what happens beyond it.
- What the operator sees when the analyzer source is changed.
- Whether broadcast search is officially supported.
- Firmware changes that affect remote control between 4.0 and 4.15.
- Tables in [P] were read as extracted text, not as page images. Where columns ran together, we compared them with the DXBMARK catalogue, which was made from the same tables.

[P]: https://drive.google.com/file/d/1Yt_S1mpPt3CAzeq3Dnpe_IqctQ-1GlTz/view
[Psite]: https://sites.google.com/site/patrickmaillot/x32
[M]: https://cdn-media.empowertribe.com/13241f187345464c84d59367d5ea4e54/8849797021726.pdf
[B]: https://www.behringer.com/en/products/0603-AAB
[FW]: https://cdn-media.empowertribe.com/bb23e8fae45174d1ffa9702b6fdaf040/X32-firmware-4.15_release-notes.pdf
[E]: https://github.com/DavidAlmeida23/x32-mixer-emulator/blob/8823aa82c0fa/DIFFERENCES.md#confirmed-on-a-real-console-x32-producer-firmware-413-november-2026-capture
[MS]: https://mixingstation.app/ms-docs/print_page
[C]: https://github.com/bitfocus/companion-module-behringer-x32/blob/c249bffbbecb75bd62e19c8b4f54b585c22cf875/src/main.ts#L248
[T]: https://github.com/yoda-jm/tabula/blob/83f1572c552a/pkg/console/client.go
[F]: https://github.com/cmcluckie/fader/blob/042feeb417ed/src/FeedbackFader.Core/X32Rta.cs
[F2]: https://github.com/cmcluckie/fader/blob/042feeb417ed/README.md#configure
[X]: https://github.com/pmaillot/X32-Behringer/blob/73870aa103bde6d7f5fe6898e837188b1107b3ea/X32_Command.c#L328
[S]: https://github.com/DXBMARK/x32-m32-osc-skill/tree/33572291a0fafeaf2d572606040ae74c80b96898/skill/x32-m32-osc-expert
[G]: https://github.com/MickMake/GoX32/blob/af79c652bbe1/iPadInit.txt
[D]: https://drewbrashler.com/2016/behringer-x32-wifi-setup-networking-guide/
[H]: https://github.com/radio-crestin/church-hub/blob/990ae9784369/app/packages/mixer-osc/src/drivers/x32/x32-driver.ts
[W]: https://github.com/wisq/x32_remote/blob/6973f2776a489a8fdb6e3b80ff1efba52e212a2a/lib/x32_remote/session.ex
