# Metal guitar pedal

A guitar pedal that combines an analog overdrive with a Teensy 4.1 for digital effects. It is designed to sit between a guitar and an amp that has no effects loop.

**Status: in progress.** On the breadboard, the power supply, input buffer and overdrive work, all three relays (K1, K2 and K3) switch, and clean audio passes through the Teensy and audio shield. The rev B circuit board is designed and passes KiCad's ERC and DRC with no violations. The digital effects are still to be written; there is no firmware in this repo yet.

![Render of the rev B board](docs/pcb-render.png)

## Signal path

```
guitar -> input buffer -> [K1: overdrive or bypass] -> [K2: Teensy or bypass] -> amp
                                             K3: isolated contact for the amp's footswitch jack
```

## Design

- **Analog:** TL072 input buffer and a Tube Screamer-style overdrive with 1N4148 clipping diodes and Drive and Level knobs.
- **Digital:** Teensy 4.1 with the Audio Adapter Rev D. Planned effects: noise gate, pitch shifter, looper, tuner, delay and reverb.
- **Relay bypass:** with K1 and K2 off, the signal skips the overdrive and the Teensy, so the guitar still works when the Teensy is off. Both paths sit at the same DC bias to avoid switching thumps.
- **Power:** 9 V centre-negative input, with a filtered analog rail, a half-supply bias and a 7805 for the 5 V rail.
- **Board:** 2 layers, 100 x 100 mm, through-hole parts, with off-board jacks, knobs and switches.

## Measured on the breadboard

| Node | Reading (9.37 V adapter, no op-amps fitted) |
|---|---|
| 9 V after the protection diode | 9.11 V |
| Analog rail | 9.055 V |
| Half-supply bias | 4.495 V |

## Files

- `hardware/`: KiCad project with its own symbols and footprints
- `hardware/fabrication/`: schematic PDF, BOM, Gerbers and a 1:1 test-fit print

**Safety:** remove jumper JP1 before connecting USB to the Teensy, or the pedal supply and USB will be tied together.
