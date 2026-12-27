---
title: Effect
description: Effects allows you to apply sound effects to any sound object. Effects are applied at the playback time through a pipeline processor.
diataxis: reference
---

Effects allow you to apply sound effects to any sound object. Effects are applied at the playback time through a pipeline processor.

!!! info
    The flatbuffers schema of this file can be found [here](https://github.com/AmplitudeAudio/sdk/blob/main/schemas/effect_definition.fbs).

An effect file contains the following properties:

## id

`uint64` `required`

A unique identifier for the effect. This will be used later by the engine and other sound objects to get a reference to this effect. This value should be different from `0`.

## name

`string` `required`

A unique name for the effect. This may be used in runtime to access the effect instance from the engine.

## effect

`string` `required`

The name of the effect to apply to the sound object. That name should have been registered in the engine through the Effect API. By default, the engine comes shipped with these built-in effects. Give their [parameters](#parameters) in this order:

| Effect             | Parameters |
| ------------------ | ---------- |
| `BassBoost`        | `Wet`, `Boost` (0 to 10) |
| `BiquadResonant`   | `Wet`, `Type`, `Frequency` (10 to 30000 Hz), `Resonance` (0.025 to 40), `Gain` (-30 to 30 dB) |
| `CompressorFilter` | `Wet`, `Threshold` (-60 to 0 dB), `Ratio` (1 to 20), `Attack` (0.1 to 100 ms), `Release` (10 to 1000 ms), `Knee` (0 to 12 dB), `MakeupGain` (0 to 24 dB) |
| `DCRemoval`        | `Wet`, `Length` (up to 1 second) |
| `Delay`            | `Wet`, `Delay` (0 to 1 second), `Decay` (0 to 1), `Delay Start` (0 or 1) |
| `Equalizer`        | `Wet`, then the gain of each of the 8 bands (0 to 4) |
| `Flanger`          | `Wet`, `Delay` (0.001 to 0.1 second), `Frequency` (0.1 to 100 Hz) |
| `Lofi`             | `Wet`, `Samplerate` (100 to 22000 Hz), `Bit Depth` (0.5 to 16) |
| `MonoPole`         | `Wet`, `Coefficient` (0 to 1) |
| `PitchShift`       | `Wet`, `Pitch Shift` (-24 to 24 semitones) |
| `Robotize`         | `Wet`, `Frequency` (0.1 to 100 Hz), `Waveform` |
| `WaveShaper`       | `Wet`, `Amount` (-1 to 1) |

`Wet` goes from 0 (only the original sound) to 1 (only the effect). `PitchShift` delays the sound by 1024 frames, about 21 ms at 48 kHz.

!!! note
    `Freeverb`, `Dattorro` and `RoomReverb` are not effects, but nodes of the [pipeline](./pipeline.md).

!!! info
    You have the ability to create [custom effects](../tutorials/custom-effect.md) as plugins and register them with the engine at runtime.

## parameters

`RtpcCompatibleValue[]` `required`

The list of parameters to pass to the effect when instantiated. These parameters are RTPC compatible, meaning they can be static or dynamic following RTPC changes from the game.

## Example

```json {title="small_room.reverb.json"}
{
  "id": 1,
  "name": "echo",
  "effect": "Delay",
  "parameters": [
    {
      "kind": "Static",
      "value": 1.0
    },
    {
      "kind": "Static",
      "value": 5
    },
    {
      "kind": "Static",
      "value": 1
    },
    {
      "kind": "Static",
      "value": 0.0
    }
  ]
}
```
