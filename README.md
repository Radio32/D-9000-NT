# D-9000 for the disting NT

**A drum machine that tries to pull you out of boring sample libraries and into the fun again.**

It's all about kits and patterns that are ready for you when you're in the groove. Load a kit and a
pattern and just press play. And with the browser-based
[D-9000 Manager](https://radio32.github.io/D-9000-NT/), you can edit the patterns or create your
own, and you can build your own kits too.

It's one plug-in for the [Expert Sleepers disting NT](https://www.expert-sleepers.co.uk/distingNT.html),
with four parts that work together:

- **Drums:** eight drum sounds from a kit of WAV files, played by MIDI, by gates or by patterns.
- **Patterns:** 64 pattern slots, and a chain that plays them one after another as a song.
- **Sampler:** eight more sounds, played as notes from a keyboard.
- **FX:** drive, plate reverb, delay and tape, for drums and sampler alike.

It has its own screen: the encoders choose what you work on, the three pots change it.

> **This is a beta, and its first time out in public.** So far it has only been played on our own
> module, so you may meet a rough edge or two. Tell us on Discord what you find, good or bad.

![The DRUMS page while a pattern plays, with the bass drum selected](docs/img/drums.png)

**[Download D-9000 (zip)](../../releases/download/v0.9.0-beta.5/D-9000-0.9.0-beta.5.zip)** ·
**[D-9000 Manager](https://radio32.github.io/D-9000-NT/)** (make kits and patterns, and set up a controller, in your browser) ·
**[Quick reference](QUICK-REFERENCE.md)**

**On this page:** [Install](#install) · [Your first beat](#your-first-beat) ·
[Finding your way](#finding-your-way) · [Kits](#kits) · [Patterns and songs](#patterns-and-songs) ·
[Sampler](#sampler) · [FX](#fx) · [Inputs, outputs and MIDI](#inputs-outputs-and-midi) ·
[Knobs and faders](#knobs-and-faders) · [If something's wrong](#if-somethings-wrong)

## Install

You need a disting NT with firmware **1.20 or later** (a beta when this was written). On older
firmware the plug-in won't load.

1. Download the [zip](../../releases/download/v0.9.0-beta.5/D-9000-0.9.0-beta.5.zip) and unzip it.
   It has the plug-in, six kits and 16 patterns.
2. Turn the NT off and put its SD card in your computer.
3. Copy two things onto the SD card:

   | From the zip | To this folder on the SD card |
   |---|---|
   | `D9000.o` (in `programs/plug-ins`) | `programs/plug-ins` |
   | the folder `D-9000` (in `samples`) | `samples` |

   > **Careful:** copy just those two, not the zip's whole `programs` and `samples` folders. On a
   > Mac, "Replace" would delete everything that's already in yours.

4. Eject the SD card, put it back in the NT and turn it on.
5. Add **D-9000 BETA** from the algorithm menu. The version shows for a moment, then the DRUMS page.
   If you see a plain list of parameters instead, press **button 2**.

**Updating:** copy the new `D9000.o` over the old one. Leave your `D-9000` folder as it is, unless
you want the new kits or patterns.

## Your first beat

1. Patch outputs **1 and 2** to your mixer.
2. Press **PLAY**, the button under Shift (button 3). The first pattern starts. It's only a bass
   drum, so let's find a busier one.
3. Turn **encoder L** to the left until you see **PATTERN**. Turn the left pot to pick another
   pattern, up to P16. It starts when the one playing ends.
4. Turn **encoder L** one more step left, to **KIT**. Turn **encoder R** to change the kit.
5. Turn **encoder L** to the right, to one of the drums. The three pots are now its Drive, Pan and
   Level. Hold **Shift** (button 4) and they are Pitch, Decay and Tilt.
6. Push **encoder R** for a list of sounds for that drum. Turn to hear them, push to load one.

Save an NT preset to keep it all: the kit, every sound and setting, the patterns and the chain.

## Finding your way

| Control | What it does |
|---|---|
| **Encoder L**, turn | Chooses what you work on: KIT, PATTERN, MASTER, then the eight drums |
| **Encoder R**, turn | Changes the bank, the tabs on the right of the screen. On KIT it changes the kit |
| **Encoder R**, push | Goes in: the sounds for a drum, the kits on KIT, the pages on PATTERN |
| **The three pots** | The settings named at the bottom of the screen. Push a pot to reset its setting |
| **Shift** (button 4) | Hold it for three more settings on the pots. Double-tap to lock it |
| **Shift + encoder L**, turn | Switches between DRUMS and SAMPLER |
| **PLAY** (button 3) | Starts and stops the patterns, on any page |
| **Button 2** | Switches to the NT's own parameter view and back |

In a list: turn to browse, push to load, Shift + push to leave without changing anything.

In the parameter view, almost everything can be controlled by CV, MIDI or I2C, as with any NT
algorithm.

## Kits

![KIT: kit 1 of 6](docs/img/kit.png)

A kit is a folder with up to eight WAV files, in `samples/D-9000` on the SD card. The zip has six to
start with: 606, 707, DMX, Linn, Naive and Synth. They're free to use in your music.

**Make your own in the [D-9000 Manager](https://radio32.github.io/D-9000-NT/).** It opens
your SD card in the browser (choose the SD card itself, not a folder on it) and shows the kits as the
module will see them. Drop sounds on the eight
drums, trim silence or normalise them if they need it, and press Save. It also tells you if a file won't
play or a kit is too big. Saving straight to the
SD card needs Chrome or Edge on a computer; other browsers give you a zip. Your files never leave your
computer.

**Or do it by hand:** make a folder in `samples/D-9000`, with any name, and put WAV files in it.
D-9000 reads the file names to find the right drum:

| Drum | Names it knows |
|---|---|
| BD, bass drum | `Kick`, `BD`, `Bass Drum` |
| SNR, snare | `Snare`, `SD` |
| CHH, closed hi-hat | `Hat`, `HH`, `CH`, `Closed Hat` |
| OHH, open hi-hat | `Open Hat`, `OH` |
| CLP, clap | `Clap`, `CP` |
| P1, percussion 1 | `Tom`, `Rim` |
| P2, percussion 2 | `Cowbell`, `Shaker` |
| CYM, cymbal | `Crash`, `Ride`, `Cymbal` |

The name can be anywhere in the file name, so `808 Kick 03.wav` works. Files with other names go to
the drums that are still free.

Kits are in alphabetical order, and their place is their number: MIDI program 1 picks the first kit,
program 2 the second.

## Patterns and songs

![PATTERNS: slots 1 to 16, with pattern 7 playing](docs/img/patterns.png)

D-9000 has 64 **pattern slots**, P1 to P64. A new D-9000 fills the first 16 from its pattern library,
the file `DRUMS.LIB` in `samples/D-9000`. A pattern is up to four bars of 1/16 steps, with accents and
swing.

Go to **PATTERN** and choose a tab with encoder R:

- **PATTERNS**, push encoder R to open it. Encoder L picks a slot, and it plays next. The left pot
  puts another pattern from the library in the slot.
- **CHAIN**, push encoder R to open it. Push encoder L to add a pattern to the song, then set which
  slot it plays and for how many bars. When there's a chain, PLAY plays the chain. To go back to single
  patterns, select any entry, turn the right pot to CLEAR CHAIN and push it.

Push encoder R to go back.

**Making patterns:** you can't edit the steps on the module yet. Use the Patterns page in the
[D-9000 Manager](https://radio32.github.io/D-9000-NT/), where you can also bring in MIDI files.
Patterns already in a preset stay as they were: put the changed one in its slot again, or add a new
D-9000.

**Tempo:** each pattern has its own, and you can set one for all. D-9000 also follows MIDI clock, or a
clock on **input 12** (one pulse for each 1/16).

## Sampler

![SAMPLER: eight voices, S1 to S8](docs/img/sampler.png)

Hold **Shift** and turn **encoder L** to get to SAMPLER. Push **encoder R** on S1 to S8 to choose any
WAV file on the SD card, then play it on **MIDI channel 9**. It comes out on **outputs 5 and 6**.

- **Root, Low and High** (the KEYS bank) set the sound's own note and which keys play it, so you can
  split the keyboard or layer sounds.
- **Mode** is One shot, which plays the whole sound, or AR, which fades in and out with the key.

## FX

![FX: drive, reverb, delay and tape, with the reverb selected](docs/img/fx.png)

1. On a drum, turn encoder R to the **ROUTE** bank and turn up **Send**. (On a sampler voice it's in
   the KEYS bank: hold Shift and turn the right pot.)
2. You hear the reverb and delay at once, mixed with the drums on outputs 1 and 2.
3. To change them, go to DRUMS **MASTER** and turn encoder R to **FX**. The drums on the screen become
   DRIVE, REVERB, DELAY and TAPE: choose one with encoder L.
4. To get back, turn encoder L left to FX MASTER, then encoder R to another tab.

DRUMS MASTER also has a compressor (**COMP**), off to begin with, and low and high shelf EQ.

## Inputs, outputs and MIDI

| Jack | What it is |
|---|---|
| Inputs **1–8** | Gates for BD, SNR, CHH, OHH, CLP, P1, P2 and CYM |
| Input **11** | Audio into the FX |
| Input **12** | Clock for the patterns |
| Outputs **1 + 2** | Drums and FX |
| Outputs **3, 4** | A single drum, if you choose one (Out in its ROUTE bank) |
| Outputs **5 + 6** | Sampler |

These are only where things start: every input and output can be moved.

**MIDI:** drums on channel **10**, sampler on channel **9**.

| BD | SNR | CLP | CHH | OHH | P1 | P2 | CYM |
|---|---|---|---|---|---|---|---|
| 36 | 38 | 39 | 42 | 46 | 37 | 45 | 49 |

## Knobs and faders

![The Controller page in the D-9000 Manager, with a job for each control of the Launch Control XL 3](docs/img/controller.png)

You can play D-9000 from a **Novation Launch Control XL 3**: levels, decay and FX on the knobs and
faders, mutes and patterns on the buttons. It works in every preset.

> **Without a computer or a USB host box, a controller only works over MIDI TRS.** The NT isn't a USB
> host, so a USB cable straight from the controller to the NT does nothing.

1. In the [D-9000 Manager](https://radio32.github.io/D-9000-NT/), open your SD card, go to
   **Controller** and press **Set up a Launch Control XL 3**. Change what you like and press Save.
2. Connect the XL 3's **MIDI Out** to the NT's **MIDI TRS input**, with a 5-pin to TRS type A cable or
   adapter. The input is a socket on the breakout panel that came with the NT, wired as the NT's manual
   shows. Power the XL 3 through its USB socket; a phone charger will do.
3. On the XL 3, press **Mode**, then the last of the 16 buttons (**mode 16**), then Mode again.

The top line of the screen shows what you're turning. A knob never makes a setting jump: it moves it
from where it is. A muted drum's name is struck through.

Over MIDI TRS you get the 24 knobs, 8 faders and 16 buttons. The XL 3's own Play, Record, Page and
Track buttons send nothing there, so Play is on the first button of the bottom row.

**Another controller?** Use the NT's own mapping: in the parameter view, press button 4 for Mappings and
push encoder R to learn. That's kept in the preset.

## If something's wrong

| What you see | What to do |
|---|---|
| D-9000 isn't in the algorithm menu | Check that `D9000.o` is in `programs/plug-ins`, and that the firmware is 1.20 or later |
| `No kits` | Check that the kits are in `samples/D-9000`, each in its own folder |
| `No SD card` | Push the SD card all the way in and turn the NT off and on |
| `CAN'T READ` | That WAV file is damaged or of a kind the NT can't play |
| `CUT SHORT` | The sounds are too long for the memory. Use shorter ones, or raise **Drum memory MB** when you add D-9000 |
| `NOT FOUND` on PATTERN | There's no `DRUMS.LIB` in `samples/D-9000` |
| The controller does nothing | Go to DRUMS **MASTER** and turn encoder R all the way right, to **SYSTEM**. It shows the controller it has a map for, and the last MIDI message. No message: check the cable, the breakout panel and mode 16 |
| New kits don't show up | The NT looks for sounds when it starts, so turn it off and on |
| A kit from `samples` is missing from KIT | When there are kits in `samples/D-9000`, KIT shows only those. Copy the folder there. Presets that use the old one still work |

The **Check** page in the [D-9000 Manager](https://radio32.github.io/D-9000-NT/) looks for
most of these on your SD card.

## Telling us what you find

Tell us on Discord. It helps to know:

- the version (it shows when you add D-9000) and your NT's firmware
- what you did, what you expected and what happened
- which other algorithms were in the preset

Not there yet: recording, editing pattern steps on the module, loops and slices in the sampler, and
velocity layers.

## Licence and credits

MIT licence, © 2026 Kolbjørn Lyslo (Radio32). See [LICENSE](LICENSE). The kits' sounds are public domain
or made for D-9000.

D-9000 was made alongside
[Conducting Performer](https://github.com/Radio32/Conducting-Performer-docs), a fork of the Performer
sequencer firmware. Its drum tracks match D-9000's drums and notes, and the two can share a pattern
library.

The reverb follows Jon Dattorro's "Effect Design Part 1" (JAES 1997), with
[el-visio/dattorro-verb](https://github.com/el-visio/dattorro-verb) as a cross-check. The delay is in the
spirit of [yonie/wetdelay](https://github.com/yonie/wetdelay). The compressor, drive and tilt EQ are
modelled on the dbx 160X, the Empirical Labs EL8 Distressor and the Tonelux Tilt; those names belong to
their owners. Built with the [disting NT API](https://github.com/expertsleepersltd/distingNT_API) by
Expert Sleepers. The pictures of the screen are from a simulator, so the letters look slightly different
on the module.
