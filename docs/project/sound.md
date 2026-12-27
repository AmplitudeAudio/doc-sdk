---
title: Sound
description: A Sound is the most basic sound object handled by the engine. This page helps you create sound assets for your Amplitude project.
diataxis: reference
---

Sound is where you define sources for any sound objects that will be used in the runtime. They also represent the most basic form of sound objects, allowing you to trigger audio directly from a file.

!!! info
    The flatbuffers schema of this file can be found [here](https://github.com/AmplitudeAudio/sdk/blob/main/schemas/sound_definition.fbs).

Apart from the common properties of [sound object](./sound-object.md) assets, a sound asset contains the following properties:

## near_field_gain

`RtpcCompatibleValue` `optional`

The `near_field_gain` property defines an additional linear gain (in the `[0.0, 1.0]` range) applied by the [`NearFieldEffect`](../reference/pipeline-nodes.md) pipeline node when the sound source is closer than 1 meter to the listener. The value should match the schema of a [RtpcCompatibleValue] object.

## spread

`RtpcCompatibleValue` `optional`

For sounds with more than one channel, `spread` sets the width of the sound's image in degrees (`0` - `360`). Amplitude keeps a multichannel sound's channels distinct until the pipeline maps them to the output: each channel is placed as its own virtual emitter spread around the sound's direction, and this property controls how wide that spread is.

- `0` collapses every channel to the sound's direction, i.e. a mono point source.
- Omitting the property uses the native width of the asset's channel layout (60° for stereo, 220° for 5.1).
- Ignored for mono assets, which have no image to spread.

The value should match the schema of a [RtpcCompatibleValue] object.

Use [`attenuation.spread_curve`](./attenuation-model.md#spread_curve) to shrink the spread as the listener gets farther away.

## stream

`bool` `default: false`

Whether this sound should be streamed from disk or entirely loaded into memory. This allows you to optimize the memory consumed by the engine. In general, sounds like background music or cinematic voices are streamed, and sound effects like gunfire or footsteps are loaded in memory. The choice can also be made to optimize the amount of time the engine will need to access/play the sound, as sounds loaded in memory play faster than streamed sounds. A sound that is not streamed is decoded when its file loads, and uses memory until its sound bank is unloaded: about 23 MB for each minute of a stereo sound at 48 kHz. Stream the long ones.

## loop

`object` `required`

Configures how the engine should loop the sound. The property stores an object with the following keys.

### enabled

`bool` `required`

Defines if the engine should loop the sound or not. If this value is `false`, the sound will be played once each time the engine will receive a play request for it.

### loop_count

`uint32` `default: 0`

Specifies the number of times the sound should loop until it is automatically stopped by the engine. Set this value to `0` to loop the sound until manually stopped.

## path

`string` `required`

This value points to the source file of the sound. The file may be of any format supported by the engine (MP3, WAV, or AMS), or from a format you have created a Codec plugin for.

!!! note
    Additional formats such as OGG and FLAC are available through plugins. See the [Audio Files and Codecs](../deep-dive/concepts.md#audio-files-and-codecs) section for more details.

## Example

```json {title="forest.ambient.json"}
{
  "id": 100,
  "name": "AMB_Forest",
  "effect": 0,
  "gain": {
    "kind": "Static",
    "value": 1
  },
  "pitch": {
    "kind": "Static",
    "value": 1.0
  },
  "bus": 2,
  "priority": {
    "kind": "Static",
    "value": 1.0
  },
  "near_field_gain": {
    "kind": "Static",
    "value": 0.0
  },
  "spread": {
    "kind": "Static",
    "value": 60.0
  },
  "stream": true,
  "loop": {
    "enabled": true,
    "loop_count": 0
  },
  "spatialization": "None",
  "attenuation": 0,
  "fader": "SCurveSmooth",
  "path": "environment/AMB_Forest_ID_0100_BSB.wav"
}
```

[RtpcCompatibleValue]: ./api.md#rtpc-compatible-value
