---
title: Built-in Pipeline Nodes
description: Reference for all built-in nodes available in the Amplimix audio processing pipeline.
diataxis: reference
---

This reference documents every built-in pipeline node in the Amplitude Audio SDK. Pipeline nodes are the building blocks of the audio processing graph executed by Amplimix each frame.

## Node Categories

All nodes fall into one of four categories:

| Category | Description |
|----------|-------------|
| **Input** | Marks the entry point of audio into the pipeline. |
| **Output** | Marks the exit point of processed audio. |
| **Processor** | Transforms audio in-place (single input, single output). |
| **Mixer** | Combines multiple inputs into one output. |

## Input / Output

### InputNode

Marks the start of the pipeline. Receives audio from the sound source.

```json
{ "id": 1, "name": "Input", "consume": [] }
```

### OutputNode

Marks the end of the pipeline. Sends audio to the audio device.

```json
{ "id": 99, "name": "Output", "consume": [98] }
```

## Spatial Nodes

### AttenuationNode

Applies distance-based gain attenuation using the sound's assigned attenuation model.

```json
{ "id": 2, "name": "Attenuation", "consume": [1] }
```

### SpeakerPanningNode

Pans a source to the pipeline's output speaker layout (stereo, quad, 5.1 or 7.1) using constant-power panning, placing each of the source's channels as a virtual emitter around its direction.

```json
{ "id": 3, "name": "SpeakerPanning", "consume": [2] }
```

Panning is constant-power: a centred mono source reaches each side at -3.01 dB. A multichannel source plays at its [`spread`](../project/sound.md#spread) width, at unity on its own channels.

This node leaves the sounds with the `HRTF` spatialization to the Ambisonic nodes. It renders them only when the pipeline can't: see [Rendering HRTF Sounds](../project/pipeline.md#rendering-hrtf-sounds). `StereoPanning` is another name of this node.

### AmbisonicPanningNode

Encodes the sounds with the `HRTF` spatialization into Ambisonic B-Format channels, based on their 3D position. Each channel of a multichannel sound is placed according to its [`spread`](../project/sound.md#spread). The [`panning_mode`](../project/engine-config.md#panning_mode) sets the Ambisonic order.

```json
{ "id": 4, "name": "AmbisonicPanning", "consume": [2] }
```

### AmbisonicRotatorNode

Rotates the Ambisonic sound field to match listener orientation.

```json
{ "id": 5, "name": "AmbisonicRotator", "consume": [4] }
```

### AmbisonicBinauralDecoderNode

Decodes Ambisonic B-Format to binaural stereo using HRIR convolution.

```json
{ "id": 6, "name": "AmbisonicBinauralDecoder", "consume": [5] }
```

### AmbisonicSpeakerDecoderNode

Decodes Ambisonic B-Format to the speaker layout of the output. Use it instead of `AmbisonicBinauralDecoder` when the game plays on speakers: see [Surround Output Setup](../integration/surround-output-setup.md).

```json
{ "id": 6, "name": "AmbisonicSpeakerDecoder", "consume": [5] }
```

### AmbisonicMixerNode

Mixes multiple Ambisonic streams together.

```json
{ "id": 7, "name": "AmbisonicMixer", "consume": [5, 10] }
```

### MixerNode

Mixes multiple streams of the pipeline's output channel layout together. `StereoMixer` is another name of this node.

```json
{ "id": 8, "name": "Mixer", "consume": [3, 6] }
```

## Effect Nodes

### EnvironmentEffectNode

Applies the environment's assigned effect to sounds inside the zone. The node only gives the processed sound, scaled by the amount of the environment the sound is in: mix it with the direct sound, as the default pipeline does.

```json
{ "id": 9, "name": "EnvironmentEffect", "consume": [2] }
```

### NearFieldEffectNode

Boosts the low frequencies of the sources closer than 1 meter to the listener, up to the [`near_field_gain`](../project/sound.md#near_field_gain) of the sound. The node only gives what is added: mix it with the direct sound.

```json
{ "id": 10, "name": "NearFieldEffect", "consume": [2] }
```

### AirAbsorptionNode

Lowers three frequency bands according to the distance between the sound and the listener, as set in the `air_absorption` property of its [attenuation model](../project/attenuation-model.md).

```json
{ "id": 20, "name": "AirAbsorption", "consume": [2] }
```

### ReflectionsNode

Computes early reflections based on room geometry. The output is an Ambisonic stream: connect it to an `AmbisonicRotator`, then to a decoder.

```json
{ "id": 11, "name": "Reflections", "consume": [1] }
```

### ReverbNode

Applies late reverberation based on room materials and dimensions, through a pluggable reverb algorithm. The reverberation lasts longer in larger rooms, and in rooms whose walls absorb less, up to 10 seconds. A room whose walls are all `Transparent` does not reverberate.

The algorithm receives the mean distance the sound travels between two walls (4 times the volume of the room, divided by the area of its walls), and the part of the energy the walls absorb.

```json
{ "id": 12, "name": "Reverb", "consume": [1] }
```

The node name selects the algorithm: `Reverb` uses `Freeverb`; `Freeverb`, `Dattorro`, and `RoomReverb` select that algorithm explicitly.

```json
{ "id": 12, "name": "Dattorro", "consume": [1] }
```

See the [Custom Reverb Tutorial](../tutorials/custom-reverb.md) to register your own.

## Occlusion / Obstruction

### OcclusionNode

Applies a gain and a low-pass filter based on the occlusion of the entity, using the curves of the [`occlusion`](../project/engine-config.md#occlusion) setting of the engine. This node applies the directivity of the entity and of the listener too.

```json
{ "id": 13, "name": "Occlusion", "consume": [2] }
```

### ObstructionNode

Applies a gain and a low-pass filter based on the obstruction of the entity, using the curves of the [`obstruction`](../project/engine-config.md#obstruction) setting of the engine.

```json
{ "id": 14, "name": "Obstruction", "consume": [2] }
```

## Dynamics Nodes

### LimiterNode

Limits the peaks of one sound. The final mix has [its own limiter](../deep-dive/concepts.md#output-stage), which is always active.

| Index | Parameter | Range | Description |
|-------|-----------|-------|-------------|
| 0 | Threshold | -60 to 0 dB | Level above which limiting begins. |
| 1 | Attack | 0.1 to 100 ms | Time to respond to peaks. |
| 2 | Release | 20 to 2000 ms | Time to return to unity gain. |

```json
{ "id": 15, "name": "Limiter", "consume": [8], "parameters": [-3.0, 1.0, 100.0] }
```

### ClampNode

Clips the samples at full scale, from -1 to 1.

```json
{ "id": 16, "name": "Clamp", "consume": [15] }
```

### HardClipNode

Clips the samples at full scale, from -1 to 1, like `Clamp`.

```json
{ "id": 17, "name": "HardClip", "consume": [15] }
```

### RoundoffClipNode

Applies a softer clipping: the peaks are rounded before they reach full scale. The output never goes above 0.986.

```json
{ "id": 18, "name": "RoundoffClip", "consume": [15] }
```

## Default Pipeline

The `default` pipeline of the sample project combines most of these nodes:

```json
{
  "id": 1,
  "name": "default",
  "nodes": [
    { "id": 1, "name": "Input", "consume": [] },
    { "id": 2, "name": "Attenuation", "consume": [1] },
    { "id": 3, "name": "Occlusion", "consume": [2] },
    { "id": 20, "name": "AirAbsorption", "consume": [3] },
    { "id": 4, "name": "SpeakerPanning", "consume": [17] },
    { "id": 5, "name": "AmbisonicPanning", "consume": [17] },
    { "id": 6, "name": "NearFieldEffect", "consume": [20] },
    { "id": 7, "name": "AmbisonicMixer", "consume": [18] },
    { "id": 8, "name": "Mixer", "consume": [4, 6, 10, 12, 14] },
    { "id": 10, "name": "AmbisonicBinauralDecoder", "consume": [7] },
    { "id": 11, "name": "Reflections", "consume": [3] },
    { "id": 12, "name": "AmbisonicBinauralDecoder", "consume": [19] },
    { "id": 13, "name": "HardClip", "consume": [8] },
    { "id": 14, "name": "Reverb", "consume": [3] },
    { "id": 15, "name": "Obstruction", "consume": [20] },
    { "id": 16, "name": "EnvironmentEffect", "consume": [20] },
    { "id": 17, "name": "Mixer", "consume": [15, 16] },
    { "id": 18, "name": "AmbisonicRotator", "consume": [5] },
    { "id": 19, "name": "AmbisonicRotator", "consume": [11] },
    { "id": 9, "name": "Output", "consume": [13] }
  ]
}
```

## Custom Nodes

You can implement custom pipeline nodes by subclassing `Node` and `NodeInstance`. See the [Custom Pipeline Node Tutorial](../tutorials/custom-pipeline-node.md) for details.

## Next Steps

- Review the [Pipeline Reference](../project/pipeline.md) for DAG architecture and rules.
- Learn how to create [custom pipeline nodes](../tutorials/custom-pipeline-node.md).
- Explore the [Node API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_node.md).
