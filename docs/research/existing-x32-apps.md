# Existing X32 apps: what they already solve

Research for issue #3. All prices, versions and dates were checked on **2026-12-22** unless noted. App Store prices are from the US store; Norwegian prices may differ.

## Short answer

**Much of our idea already exists, but not finished, and not in one place.** Two very new projects come closest:

- **[tabula](https://github.com/yoda-jm/tabula)** (free, source visible) has a guided soundcheck that is very close to our plan. It suggests starting settings per instrument *and* microphone (the Beta 58A included), says why, walks through placement and then ringing out wedges and speakers, and has undo. Its author marks it "experimental". The project started in October 2026 and the guided soundcheck was added on 15 December. It has **no licence**, so we may read it but not copy it.
- **[SoundX](https://soundx.one/)** (€4.99 for Mac or Windows) is a more finished mixer remote. It has over 35 starting presets, a feedback finder with one-tap cuts, offline preparation, undo, and an automatic soundcheck in beta. It lists the X32 Compact as supported. Version 0.1.0 came out on 28 November 2026.

**The gap that remains for us** is narrower than we assumed:

1. Starting points for violin, saxophone and electric organ, tied to a microphone or line input, with a reason for every setting.
2. Settings kept in three layers: channel template, performer profile, venue profile. We found no app that does this, only parts: X32 EQ Assistant saves EQ per singer, and MixMaster AI and Live Sound Toolkit keep notes per venue.
3. A web app for learning and planning away from the mixer, for more than vocals, that shares its templates with the soundcheck program.
4. A program that sends settings to the mixer but has strict limits for beginners. Both projects above can set input gain for you once you approve it, and tabula's "Apply the starting points" also sets phantom power. Our app never does.
5. Reasons a beginner understands. tabula's step texts are plain, but its reason for an EQ move is often one word, such as "proximity" or "mud".

**Recommendation:** try the tabula and SoundX demos before settling the spec. Neither demo needs a mixer. If one of them is good enough for the group, a smaller app, or adding the missing parts to tabula, may beat building everything.

**Reusable now:** `magical-mixers` (JavaScript) or `x32scene` (Python) for talking to the X32 or handling its files, and one of several free simulated X32s for testing.

### How to read this

- **Stated** means the maker's page, manual or code says so. We did not install or run any app, so no feature has been tried.
- **Inferred** marks our own conclusion.
- "Ringing out" means deliberately raising a microphone until it starts to howl, then cutting the narrow band of sound that howls.
- "OSC" is the message format the X32 uses for remote control over the network.

---

## 1. Closest matches

| | tabula | SoundX | Magical Mixing Console | X32 EQ Assistant | Mixing Station |
|---|---|---|---|---|---|
| Starting settings | Per instrument and mic | Over 35, by source | Simple wizard, by source | Vocals only | Only ones you or others saved |
| Explains why | Yes, partly in jargon | Not found | General help only | Yes, per band | No |
| Feedback help | Guided, PA and wedges | Finder with one-tap cut | None found | Phone finder with suggested cut | Automatic ringing out |
| Show preparation | Emulator, checks, patch list | Offline mode, channel list | App scenes and presets | No | Offline mode |
| Undo | Yes | Yes | Not checked | Sends nothing | Not checked |
| X32 Compact | Emulator can pose as one; no Compact test found | Listed | Listed, not tested on one | Not stated | X32/M32 listed as a family |
| Price | Free | €4.99 once | Free | Free | US$6.99 for X32 on iOS |
| Licence | None given | Commercial | Apache-2.0 | None given | Commercial |
| Latest | 18 Dec 2026 | 21 Dec 2026 | 18 Dec 2026 | 16 Dec 2026 | 15 Dec 2026 |

### tabula

- **What it is (stated):** a program for Windows, macOS or Linux. It connects to the mixer and shows its screens in a browser on laptop, tablet or phone. That is the same shape as we chose. ([README](https://github.com/yoda-jm/tabula))
- **Guided soundcheck (stated):** one screen per step and channel, with what to do and why. It marks which steps the engineer does alone and which need the musicians. It has *Quick baseline*, *Full soundcheck* and *Learning* sets. ([GUI guide, "Soundcheck"](https://github.com/yoda-jm/tabula/blob/main/docs/gui.md))
- **Feedback (stated):** it lists placement fixes before any equaliser cut, then guides ringing out the PA and each wedge. It never raises a level itself. For the PA it cuts on **the microphone's own channel**; for wedges it cuts on the wedge's output. Our rule is to cut only on the output, so this is a real difference to discuss.
- **Settings data (checked in the source):** one readable [JSON file](https://github.com/yoda-jm/tabula/blob/main/web/src/data/soundcheck-presets.json) with 14 instruments and 18 microphones and line boxes. A microphone can cancel a boost it does not need: the Beta 58A already lifts the "presence" range, so that move is dropped. There is **no violin or saxophone**, and organ is treated as "Keys".
- **Safety:** starts read-only; writing must be switched on; changes can be undone (stated). The button that applies starting points writes phantom power, gain, filters, EQ and dynamics to every chosen channel at once, after a confirmation ([source](https://github.com/yoda-jm/tabula/blob/main/web/src/pages/StartingPoints.tsx)).
- **Status:** the last numbered release is v0.3.0 (13 Nov 2026). The guided soundcheck is newer and is only in the "latest" build, updated 18 Dec 2026 ([releases](https://github.com/yoda-jm/tabula/releases), [changelog](https://github.com/yoda-jm/tabula/blob/main/CHANGELOG.md)). The README says much of what it does to a console has been checked more against its emulator than a real M32.
- **Licence:** none in the repository, which [generally means no permission](https://choosealicense.com/no-permission/) to use, change or share the software. The author does offer ready-made downloads to try, so trying the demo looks intended (inferred), but building on the code or copying its settings needs the author's permission.
- **What a beginner still lacks (inferred):** it is one page inside a large engineer's tool. It has no layers for performers and venues, and no planning on the web away from the program.

### SoundX

- **Platforms and price:** Mac and Windows, €4.99 once, in a launch offer that the page data marks as valid until 31 Jan 2027 ([site](https://soundx.one/)). iPad and iPhone, US$3.99 to unlock ([App Store](https://apps.apple.com/us/app/soundx/id6840815858)). Android is "coming soon". There is a 14-day trial, and offline preparation stays free.
- **Starting settings (stated):** "over 35 starting points" for drums, bass, guitar, voice, keys, winds and strings, suggested from the channel name. The [manual](https://soundx.one/docs/) describes the microphone as a free-text note, so presets appear **not** to depend on it (inferred).
- **Automatic soundcheck, beta (stated):** measures while the band plays, then sets gain, low cut, EQ, compressor, pan and faders. You see the suggestions first, and one Undo reverts everything.
- **Feedback (stated):** "Find feedback" marks steady tones; "Cut" places a narrow cut on a bus, main mix or channel. The manual warns that long organ and synth notes can be flagged by mistake. That matters for our electric organ.
- **What a beginner still lacks:** we found no reason given for each setting, no advice on where to put wedges and microphones, and no performer or venue profiles. Its presets cover "strings" and "winds" as groups; we could not see whether violin and saxophone have their own. It is also a full mixer remote, so it offers every control, including the risky ones.
- **Age:** [27 small releases in under four weeks](https://soundx.one/changelog/). Too new to judge how reliable it is.

### Magical Mixing Console

- Free and open source for Android, iOS and desktop; version 3.1.0 on 18 Dec 2026 ([source](https://github.com/matiasbarrios/magical-mixing-console), [Google Play](https://play.google.com/store/apps/details?id=com.magicalmixing.console)).
- Its setup wizard offers 11 sources, saxophone included. In the [source](https://github.com/matiasbarrios/magical-mixing-console/tree/main/src/console/gui/pages/wizard/setupNew) most of them, saxophone too, get only the same low cut at 110 Hz as their EQ. It is a quick start, not a considered template per instrument.
- X32 support was [checked in one session on a full-size X32](https://github.com/matiasbarrios/magical-mixing-console/blob/main/docs/release-notes/x32.md), not on a Compact.

### X32 EQ Assistant (DanielHeslop)

- A phone [web app](https://danielheslop.github.io/x32-eq-assistant/) plus an Android app for church vocals ([source](https://github.com/DanielHeslop/x32-eq-assistant)). It gives starting EQ for voices with a plain reason per band, a "muddy / harsh / can't hear the words" fixer, and a ring-out page with cuts listed per wedge. It works offline.
- The Android app can listen through the X32's own analyser and suggest EQ. It never changes EQ or mix.
- Published 16 Dec 2026, **not tested on a real mixer**, no licence. Good inspiration for wording and for our web app.

### Mixing Station

- The most established third-party remote: iOS, Android, Windows, macOS, Linux, and many mixer brands. Version 3.3.0, 15 Dec 2026, rated 4.5 by 633 users ([App Store](https://apps.apple.com/us/app/mixing-station/id1438352631)).
- **Feedback (stated):** a detection view for ringing out monitors, with an automatic mode that turns down the howling bands. It is not meant for use while music plays. It is in the paid Pro set. ([manual](https://mixingstation.app/ms-docs/print_page/))
- It also has presets that work across mixers, sharing between users, and an Auto EQ for the speakers that needs a measurement microphone.
- **Licence:** a [one-time purchase](https://mixingstation.app/ms-docs/license/overview/) covers one mixer series on one platform; a subscription covers all. We could not confirm the desktop or subscription price.
- **What a beginner still lacks (inferred):** it assumes you know what to do. We found no built-in starting settings or reasons.

---

## 2. Behringer's and Midas's own apps

| App | What it does | Platforms | Latest | Beginner help |
|---|---|---|---|---|
| X32-Edit | Full remote control and offline editing | Windows, macOS, Linux, Raspberry Pi | v4.4 / v4.4.1 | None found |
| MX-Mix | Current tablet remote for X32, M32 and X Air | iPad, Android | 3.0, 21 Dec 2026 | None found; see note |
| MX-Q | Musicians control their own monitor mix | iPhone; Android not confirmed | 2.2, 18 Mar 2026 | None found |
| X32-Mix | Older iPad remote | iPad | 3.1.0, Nov 2017 | None found |
| X32-Q, M32-Q | Older personal monitor apps | iPhone | 2013 and 2015 | None found |

All are free. X32-Edit and MX-Mix name the Compact as supported. M32-Q is the Midas twin of X32-Q.

Sources: [X32 Compact product page](https://www.behringer.com/en/products/0603-AAB) (X32-Edit versions, firmware 4.15), [X32 Edit](https://apps.apple.com/us/app/x32-edit/id6754563545), [MX-Mix](https://apps.apple.com/us/app/mx-mix/id1612663928), [MX-Q](https://apps.apple.com/us/app/mx-q/id1471505954), [X32-Mix](https://apps.apple.com/us/app/x32-mix/id542646451). Dates come from Apple's store data.

- **MX-Mix note:** its release notes say "Presets for all Behringer X32 and Midas M32 digital mixers variants added". We could not confirm whether that means ready-made starting settings or just access to saved presets. Its rating is 2.3 from 36 users.
- **On the mixer itself:** the [Compact manual](https://cdn-media.empowertribe.com/13241f187345464c84d59367d5ea4e54/8849797021726.pdf) (section 7.6) describes saving and loading channel presets and choosing parts such as EQ or compressor. We found no list of factory channel presets in it. The "preset names" it mentions are only name labels.
- **Artist Presets:** Behringer announced a [free library in 2014](https://sonicstate.com/news/2014/03/17/behringer-launches-artist-presets-library-for-x32/), bundled with firmware 2.0. It is not on the current product page, and the firmware 4.15 download holds only the firmware file. We could not confirm an official download today.

**Conclusion:** we found nothing from Behringer that teaches a beginner or explains starting settings on the X32.

---

## 3. Other tools worth knowing

### Assisted mixing for the X32

| Tool | What it does | Status and licence |
|---|---|---|
| [x32-mcp](https://github.com/jimb-cc/x32-mcp) (jimb-cc) | Lets an AI assistant run an X32, with a careful feedback detector | Last change 25 Sep 2026. Mixer control tested on an X32 Rack; **feedback part not yet tried with a real mic and wedge**. MIT named in its settings file, no licence file |
| [x32-soundcheck](https://github.com/pwgray/x32-soundcheck) (pwgray) | One-button check that every microphone has signal, with undo | Prototype, Dec 2026. Tested only on a fake mixer. No licence |
| [MixMaster AI](https://github.com/rkweekley/mixmaster-ai) | Measures the sound and suggests or makes changes | Dec 2026. Its own notes say it is not checked on real hardware. No licence |
| [ChurchTune](https://github.com/mihailShumilov/ChurchAutoTune) | Guides volunteers through tuning speakers to a room | "Pre-alpha", macOS, GPL-3.0. Needs a measurement microphone |
| [Magical Mixing MCP](https://github.com/matiasbarrios/magical-mixing-mcp) | An AI assistant sets up the mixer from the band's equipment list | v1.0.1, 9 Dec 2026, Apache-2.0. Needs internet |
| [AutoFonic Mixer](https://francescorizzo-cyber.github.io/autofonic-mixer/) | Remote with instrument presets, undo and automatic balance | X32 on PC only; automatic part needs a USB card. €11.99 for PC (its change list says €9.99). The Compact is not mentioned |
| [BandPilot](https://github.com/herve8940/BandPilot) | Guided band soundcheck, monitor mixes, setlist | v3.0.5, 2 Dec 2026, MIT. X32 support is "partial, experimental" |

### Show planning

- **[load·in](https://www.goforshow.io/consoles/behringer-x32):** draws the stage, builds the channel list and **writes an X32 scene file** with names, colours, icons and any EQ, gate and compressor values you enter. X32 files are free without an account. It works offline for planning, but making the file needs internet. The maker says to check the file on the actual model, the Compact included.
- **[Stageplot Pro](https://stageplotpro.app/):** stage drawing, channel list, microphones and monitor mixes. It uses AI to write an X32 scene with levels, EQ and effects. Free for up to three plots; US$12 for 30 days or US$79 a year.

We found no beginner explanations of the settings in either. Both write a **whole scene**, and loading one can overwrite routing and gain (inferred). Our app has ruled that out.

### Finding feedback with any mixer

These listen through the phone and never touch the mixer.

| App | Platform and price | Notes |
|---|---|---|
| [Check1.2](https://check12.da-win.net/en/feedback-frequency/) | iPhone, free download | The best beginner wording we saw: lower the level first, then move mic or wedge, then EQ |
| [Live Sound Toolkit](https://apps.apple.com/us/app/live-sound-toolkit/id6829530877) | iPhone, US$14.99 | Suggests cuts and logs them per venue; also holds stage plot and checklist |
| [SoundCheck RTA](https://apps.apple.com/us/app/soundcheck-rta/id6788231499) | iPhone and iPad, US$2.99 | Highlights the ringing bands |
| [Feedback Finder Pro](https://apps.apple.com/us/app/feedback-finder-pro/id6755850937) | iPhone, free | Shows the strongest frequencies |
| [Jōgan](https://jogan.marcit.app/) | Any browser | Finds feedback, suggests a cut; no price seen |
| [Sound Spectrum Analyzer](https://play.google.com/store/apps/details?id=com.pcmehanik.splspectrumanalyzer) | Android | A general sound display, not a feedback guide |

**Limit for all of them (inferred):** a phone hears the room, not which microphone or wedge is causing the howl. The X32's own analyser can be pointed at one output, which is an advantage for our laptop program.

### Ear training

[Quiztones](https://apps.apple.com/us/app/quiztones-eq-ear-training/id436707254) (iPhone, free with paid extras, updated 17 Dec 2026), [SoundGym](https://www.soundgym.co/) (web) and [TrainYourEars](https://www.trainyourears.com/) (its page lists €49) teach you to recognise frequency ranges. They are aimed mostly at studio work. The [X32 Training Desk](https://github.com/johnborillo/X32-Training-Desk) is a small practice mixer in a browser with a "coach" and a simulated feedback loop; no licence. We need not build ear training for version one.

---

## 4. Preset collections for the X32

| Collection | Contents | Price | Fit for us |
|---|---|---|---|
| [Drew Brashler](https://drewbrashler.com/product/channel-presets-library-for-the-behringer-x32-midas-m32/) | 98 channel presets and a 60+ page PDF that "explains why" | US$57 (a search result showed US$39) | Closest to our idea. Has saxophones and Beta 57A/87. Its list shows **no Beta 58, violin or organ** |
| [Markex](https://www.markexproductions.com/behringer-x32-bundle) | A scene, 93 channel presets, video | US$67 | Offers Compact routing presets |
| [Jake Russell](https://jakerussellaudio.com/x32starterpack/) | Presets, scenes and video training | US$47 or US$67, "limited time" | Aimed at church volunteers |
| [Worship Sound Guy](https://worshipsoundguy.com/behringer-x32-presets-and-show-files/) | Over 230 presets | US$47 | Page blocked us; from a search summary only |
| [Live Mix Settings](https://livemixsettings.com/) | 16 free X32 guides with reasons, [violin](https://livemixsettings.com/x32/violin/) included | Free | Good to compare against. By source, not by mic. No saxophone or organ card |

**Copyright:** buying or reading a collection does not let us republish it. Live Mix Settings has an open-source website engine, but its [README](https://github.com/livemixsettings/livemixsettings) says the actual settings were removed from the repository. That README also says AI bots draft the guides and the owner approves them, so treat them as a cross-check, not as an authority.

**Useful reference:** [Yamaha's TF preset list](https://usa.yamaha.com/business/audio/products/mixers/tf/presets.html) names presets made with microphone makers, including **vocal with Beta 58** and saxophone with several microphones. The files are for Yamaha mixers. We did not open them or check their terms.

---

## 5. Helpers built into other mixers

| Mixer | What it does | What we can learn |
|---|---|---|
| [QSC TouchMix](https://www.qscaudio.com/resource-files/productresources/mix/q_mix_tmix_specs_web.pdf) | Over 135 presets by instrument and mic; wizards for gain, effects, room and feedback | Its [Feedback Wizard](https://training.qsc.com/mod/book/tool/print/index.php?id=595) never changes a filter you have already set. Once stopped, it only shows new suspects and waits for a button press, because a held synth note can look like feedback |
| [Allen & Heath CQ](https://www.soundonsound.com/reviews/allen-heath-cq-18t) | Gain and feedback assistants; "Quick channels" with a few controls per instrument | Show a beginner only the controls that matter for that source |
| [Yamaha TF](https://usa.yamaha.com/business/audio/products/mixers/tf/presets.html) | Presets per microphone | Tying a template to a mic is a proven idea |
| [Soundcraft Ui24R](https://www.soundcraft.com/en/product_documents/ui24r_manual_v1-0_web-pdf) | Factory channel presets; feedback filters on outputs | Keep "fixed" soundcheck cuts apart from "live" automatic ones |
| [Behringer FLOW 8](https://apps.apple.com/us/app/flow-mix/id1473097916) | "Assisted Setup" for beginners and automatic gain | Behringer offers this on its small mixer; we found no such thing for the X32 |

---

## 6. Code we could build on

We read the source of these projects but ran none of it. "Last change" is the latest code commit.

### Libraries

| Library | Language | Licence | Last change | What the code really covers |
|---|---|---|---|---|
| [magical-mixers](https://github.com/matiasbarrios/magical-mixers) | JavaScript | Apache-2.0 | 8 Dec 2026 | Finds the mixer; EQ, gate, compressor, low cut, buses, meters, analyser. Knows the Compact by name. We found no automated tests |
| [x32scene](https://github.com/phierceweb/x32scene) | Python | Apache-2.0 | 19 Dec 2026 | Reads and writes scene **and channel preset files** (`.chn`), shows differences, reads the live mixer. Its only live write is loading a file |
| [MXfriend](https://github.com/mxfriend/mxfriend) | TypeScript | MIT | Jun 2024 | Broad typed X32 model with an emulator. Quiet for 2½ years |
| [behringer-mixer](https://github.com/wrodie/behringer-mixer) | Python | MIT | May 2026 | Faders, mutes, names, scenes, gain. **No EQ or compressor** |
| [xair-api](https://github.com/onyx-and-iris/xair-api-python) | Python | MIT | Oct 2026 | Made for X Air; says the X32 is only "partially supported" |
| [x32-sdk](https://github.com/alantoewsio/x32-sdk) | Python | GPL-3.0 | Jul 2026 | Thin access to a list of 19,634 generated addresses. You must convert values to dB and Hz yourself |
| [X32Client](https://github.com/suhock/X32Client) (suhock) | C# | MIT | Oct 2022 | Channel EQ, dynamics, gate and more. Built for .NET 7. No meters found |
| [x32_osc_state](https://github.com/jtsage/x32_osc_state) | Rust | ISC (crates.io) | Dec 2025 | Tracks faders, names and cues. No EQ |
| [x32_remote](https://github.com/wisq/x32_remote) | Elixir | MIT | Nov 2023 | A subset; no EQ |
| [Companion module](https://github.com/bitfocus/companion-module-behringer-x32) | TypeScript | MIT | 20 Dec 2026 | Well kept, but a plug-in for button panels: faders, mutes, scenes. No EQ |

The leads from the first search are weak: `FlowingSPDG/x32deck` holds **no code**, only a licence and an ignore file, and `9600org/x32` (Go, Apache-2.0) is a Reaper bridge last changed in 2019. `tjoracoder/python-x32` dates from 2013 and has no licence.

**No library enforces our safety rules.** The block on phantom, gain, routing, faders, mutes and saved scenes must be our own code, whichever library we choose.

Mixing Station's desktop version also has a [programming interface](https://mixingstation.app/ms-docs/print_page/) other programs can use. That would make every user depend on a paid app, so we do not recommend it.

### Simulated mixers for testing

| Simulator | Licence | What it can do |
|---|---|---|
| [tabula-emu](https://github.com/yoda-jm/tabula/blob/main/docs/emulator.md) | None given | The most complete we found. Can report itself as a Compact. Meters and analyser react; presets and scenes work |
| [x32-mixer-emulator](https://github.com/DavidAlmeida23/x32-mixer-emulator) (Python) | GPL-3.0 | All parameters, meters, and an analyser that follows channel EQ. Can also record a real X32 **read-only**. No scenes or presets yet |
| [Maillot's X32 emulator](https://sites.google.com/site/patrickmaillot/x32) (C) | GPL-3.0 in the [repository](https://github.com/pmaillot/X32-Behringer) | The original; source at version 0.88, modelled on firmware 4.06. No sound |
| `x32-mixer` in [magical-mixers](https://github.com/matiasbarrios/magical-mixers) | Apache-2.0 | Easy if we use that library. Meter and analyser values are made up |
| `fakedesk.py` in [x32-mcp](https://github.com/jimb-cc/x32-mcp) | MIT named, no licence file | The only one we saw that imitates a **feedback ring** which fades when you cut the right band |

Using a GPL program as a separate test tool is different from copying its code into ours. Copying would bind our app to the GPL. Maillot's [project page](https://pmaillot.github.io/X32-Behringer/) also asks commercial users to contact him, although the repository says GPL.

**A simulator is not enough.** x32-mcp passed 930 tests against its fake mixer, and then [five faults appeared on a real X32 Rack](https://github.com/jimb-cc/x32-mcp#what-real-hardware-taught-us). One was a wrong assumption about which input feeds a channel on firmware 4.

---

## 7. What to do with this

### Reuse

- **A library, not our own protocol code.** `magical-mixers` if we build in JavaScript or TypeScript; it suits a browser-based app and has a permissive licence. `x32scene` if we build in Python, above all for backup files and `.chn` presets. Test either on the Compact first.
- **A simulator** for daily development: `x32-mixer-emulator`, or the one in `magical-mixers`. `tabula-emu` is more complete, but only if its author adds a licence.
- **The mixer's own channel preset format (`.chn`)** as a possible export, so a template can be loaded without our app.

### Learn from

- **tabula:** the step order, "alone / with musicians" labels, a "why" on every step, and microphones that cancel unneeded EQ moves.
- **SoundX:** guess the source from the channel name; preview before Apply; one Undo for everything.
- **Check1.2 and X32 EQ Assistant:** plain words such as "muddy" beside the numbers.
- **QSC:** never overwrite a filter the user has set; ask before cutting a tone that may be music.
- **x32-mcp:** its [detector notes](https://github.com/jimb-cc/x32-mcp/blob/main/docs/DETECTOR.md) on telling a howl from a held note.

### The gap, honestly

A person who only wants presets and a feedback finder on an X32 can probably use SoundX today. A person who wants to be guided and taught can try tabula. We should not claim that "nothing like this exists".

What we did not find anywhere:

- a template for *source + microphone* covering our full list, with violin, saxophone and electric organ, and a plain reason for each setting;
- performer and venue settings kept apart, so a singer's settings follow them while room corrections stay on the outputs;
- one set of templates shared by a web app for learning and planning and a program at the mixer;
- a tool that sends EQ and dynamics to the mixer but **cannot** touch phantom power, gain, routing, faders or mutes. (X32 EQ Assistant is safe in another way: it changes no mix settings at all.)

These suit one group sharing one mixer and moving between venues. They are not a reason to rebuild a complete mixer remote.

**Risk:** SoundX and tabula both change weekly. Check them again before building starts.

---

## 8. What we could not confirm

- How well any app works. Nothing was installed, bought or tested on the Compact.
- Mixing Station's desktop and subscription prices.
- Whether MX-Q is still offered for Android.
- What the "Presets" in MX-Mix 3.0 contain, and what X32-Edit's library holds when new.
- Whether Behringer still offers its 2014 Artist Presets.
- Whether tabula's author would grant a licence. We did not contact anyone.
- Allen & Heath's own support pages and Worship Sound Guy's page blocked us; we used a magazine review and a search summary instead.
- PreSonus and Mackie helpers were not studied; a search showed only that PreSonus mixers ship with channel presets.
- The search covered English-language pages and GitHub. Small projects appear every week, so some are surely missing.
