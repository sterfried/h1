# h1 on the M-VAVE SMK-37 Elite

This repo targets the **SMK-37 Elite only**. The Pro and the MKE-P37 are the same hardware under other package
identities, but nothing here is built, tested or released for them; the FM-1 is h1's own.

> **Early.** On one SMK-37 Elite so far: sound, screen, the FM-1's controls and all 37 keys work. The pads as
> steps, the faders, the bank buttons, the wheels and the pedal pass h1's tests in fm1-base's simulated SMK-37
> but are new on a unit. Back up first, and read "Known gaps" before you install.

The SMK-37 Pro, Elite and MKE-P37 are built around the FM-1's chip (JieLi AC791N) and the same 1.54" 240 x 240
panel. felucca-bsp's `boards/smk37/` layer and fm1-base's `smk37-inhouse` branch run fm1-base apps on them with
the FM-1's controls laid out on the SMK's buttons and encoders. h1 runs that way: the same instruments, pictures,
loop recorder and step sequencer as on the FM-1.

## Building

```
./build.sh                                # app/build/h1-smk37-elite.fwsc (app/fm1.toml: board = "smk37", model = "elite")
sh tests/run_tests.sh                     # the tests, on the simulated SMK-37 Elite
FM1B_BOARD=fm1 sh tests/run_tests.sh      # the FM-1's, kept passing so the port can go back to h1 (not a target here)
```

The firmware needs JieLi's toolchain and the AC79 SDK (`JIELI_TOOLCHAIN`, `AC79_SDK`: see `base/README.md` and
`.github/workflows/ci.yml` for where CI gets them). On Linux kernels with high-entropy ASLR (WSL2 on 6.x among
them) the tests' AddressSanitizer runs loop on `DEADLYSIGNAL`: run them under `setarch "$(uname -m)" -R`.

## Installing

The installer refuses an FM-1 package on an SMK-37 and the other way round (the update loader checks the board's
layout), so use the `-smk37-elite` file:

```
pip3 install mido python-rtmidi
python3 base/tools/fm1_install.py app/build/h1-smk37-elite.fwsc
```

If something goes wrong, hold **REC** (SEQ REC) while switching on: that is the chip's own update mode, in ROM.

## Controls

The FM-1's controls, on the SMK-37 (fm1-base `include/plat.h`, `PLAT_SMK37`). Everything in the README's
[Hotkeys](../README.md#hotkeys) table works the same, under these names:

| FM-1 | SMK-37 |
|---|---|
| KNOB 1-4 | encoders K1-K4 |
| MASTER | encoder K5 (a virtual knob: its level is kept through a power-off) |
| SELECT | encoder K6 |
| ALGORITHM | encoder K7 |
| PRESETS | encoder K8 |
| FX | FX |
| SEL | SCALE |
| ENV | CHORD |
| LFO | NOTE REPEAT |
| EDIT | PARA |
| GLO | GLOBE |
| HOME | PATCH |
| SAVE | BT |
| ARP | ARP |
| SEQ | SEQ |
| PLAY | SEQ PLAY |
| REC | SEQ REC |
| OCT - / + | OCTAVE - / + |
| the 27 keys (F3-G5) | all 37 keys, C3-C6: F3 plays what the FM-1's lowest key plays, the five below and the five above go on from it |

The pictures answer to the notes played, so the ten outer keys draw too (TWANG's eight strings, BARD's staff); KOI's
pond spans the SMK's keyboard, C3 to C6, where on the FM-1 it spans F3 to G5.

### The SMK-37's own controls

| Control | What it does |
|---|---|
| Pads in STEP mode | The FM-1's 16 white keys as steps, in reading order (1-8 the top row, 9-16 the bottom): lit in the instrument's colour where the pattern has notes, as the white keys show it (one step a pad up to 16 steps, two up to 32, four up to 64). A pad moves the step cursor to its step and turns step writing on, and you hear what is there: then the keys write it and PARA (EDIT) leaves a rest, as at any cursor. Pads past a shorter pattern stay dark |
| Pads in the layer view | Hold SEQ PLAY: the pads are the layers, as the white keys are (tap to mute, hold to solo, hold one and turn K6 for its volume), lit while heard |
| Pads in LOOP mode | 16 notes from C3 (moved by OCTAVE and TRANSPOSE), chromatic and not snapped to the scale, at the velocity you hit them: the bottom row C to G left to right, the top row G# to D#. On BONK, TILT and PLUNK that is a drum on every pad. They record into the loop like the keys. Their lights: dim, the two C pads brighter |
| < and > | The previous and next settings page, in SELECT's order (from HOME, the first or the last) |
| KNOB BANK | K1-K4 on the home screen: the instrument's four live knobs, or the FX page's four (ECHO, TIME, SPACE, TONE), shown in the same strip at the top. Its LED is lit on FX. Settings pages are unchanged: K1-K4 turn that page's columns either way |
| Faders 1-3 | The volume of three loop layers, numbered as in the layer view (hold SEQ PLAY): 1-3 at first. The same volume as holding a layer's key and turning SELECT |
| Fader 4 | The volume of the instrument in hand, as holding PARA (EDIT) and turning K5 (MASTER) |
| FADER BANK | Faders 1-3 to the next three layers: 4-6, 7-9, 10-12, 13-15, 16, then 1-3 again. Its LED is lit off 1-3 |
| Pitch wheel | Bends the sound over the MIDI page's BEND range: 2 semitones, or 12 when BEND is 12. (BEND OFF only stops pitch bend from MIDI in; the wheel always bends) |
| Mod wheel | Vibrato, as CC 1 over MIDI does |
| Sustain pedal | Sustains. Either kind of pedal works: plug it in before switching on, as the rest position is read then |

A fader does nothing until it moves, so faders left anywhere change nothing at power-on or when the bank changes;
when it moves, the volume goes to where it stands. A layer that holds nothing says `EMPTY`, and with LAYERS off
faders 1-3 say `LAYERS OFF`. KNOB BANK and the fader bank are not saved: every start is on the live knobs and
layers 1-3. With a screen reader on, the banks and the layers' volumes are said as they change. The wheels and the
pedal go out over USB MIDI (pitch bend, CC 1, CC 64) as the knobs' CC 20-23 do, so a computer records them.

## Known gaps

- **No key LEDs.** The SMK has none, so the step pattern and the scale are not shown on the keys.
- **The keys play at a fixed velocity** (PLAY's KEY VEL), as on the FM-1, though the SMK's keys sense it. The
  pads use theirs.
- **Not used yet:** pad pressure.
- **The panel** gets fm1-base's bare setup, not the FM-1's M-VAVE register values (`app.c`), as the board layer
  was checked with. SETUP's SCREEN still changes its clock.
- **Storage:** the settings are at the SMK's settings pair (`PLAT_GLOB`, 0xEB000) instead of the FM-1's 0xFC000
  (inside the SMK's stock resources). At first boot h1 clears its windows (its owner tag is `H1`), so whatever
  another firmware saved there is gone: back it up first. The stock firmware's presets are in flash h1 also
  uses.
