---
title: Pipeline
description: Pipelines are node graphs where you decide how Amplitude will process the incoming audio data before it is consumed by the audio device.
diataxis: reference
---

Pipelines define how audio data flows through the Amplimix processing system before reaching the audio device. Using a node-graph architecture, pipelines allow you to chain together various processing nodes to create custom audio rendering paths.

## Pipeline Architecture

A pipeline is a directed acyclic graph (DAG) of processing nodes. Audio data enters through an **Input** node, flows through various processing nodes, and exits through an **Output** node.

```mermaid
flowchart LR
    Input --> Attenuation
    Attenuation --> Occlusion
    Occlusion --> SpeakerPanning
    Occlusion --> NearFieldEffect
    SpeakerPanning --> Mixer
    NearFieldEffect --> Mixer
    Mixer --> Output
```

Each sound source in your game gets its own pipeline instance, allowing per-sound processing with unique spatial properties.

!!! note
    The pipeline used by the engine is configured in the [engine configuration](./engine-config.md). Currently, the same pipeline is applied to all sounds.

## Pipeline Definition

Pipelines are defined as JSON files in your project's `pipelines/` directory and compiled to `.ampipeline` binary assets when building your project. Each pipeline contains:

- **id** — Unique identifier for the pipeline
- **name** — Human-readable name
- **nodes** — Array of node definitions

### Node Definition

Each node in the pipeline has:

- **id** — Unique node ID within this pipeline
- **name** — The registered node type name
- **consume** — Array of node IDs this node receives input from
- **parameters** — Optional array of float parameters for node configuration

## Available Nodes

Amplitude provides a comprehensive set of built-in pipeline nodes:

### Input/Output Nodes

| Node | Description |
|------|-------------|
| `Input` | Entry point for audio data. Every pipeline must have exactly one. |
| `Output` | Exit point for processed audio. Every pipeline must have exactly one. |

### Mixer Nodes

Mixer nodes combine multiple audio streams into one.

| Node | Description |
|------|-------------|
| `Mixer` | Mixes multiple inputs to the pipeline's output channel layout |
| `AmbisonicMixer` | Mixes multiple inputs to Ambisonic format |

### Spatial Processing Nodes

These nodes handle 3D audio positioning and spatialization.

| Node | Description |
|------|-------------|
| `Attenuation` | Applies distance-based volume attenuation |
| `SpeakerPanning` | Pans the sounds which are not rendered with HRTF to the speakers of the output, based on source position |
| `AmbisonicPanning` | Encodes the sounds with the `HRTF` spatialization into Ambisonic format, based on source direction |
| `AmbisonicRotator` | Rotates Ambisonic audio to match listener orientation |
| `AmbisonicBinauralDecoder` | Decodes Ambisonic audio to binaural stereo for headphone playback |
| `AmbisonicSpeakerDecoder` | Decodes Ambisonic audio to the speakers of the output |
| `NearFieldEffect` | Boosts the low frequencies of the sounds closer than 1 meter to the listener |

### Environmental Processing Nodes

These nodes simulate acoustic environments.

| Node | Description |
|------|-------------|
| `AirAbsorption` | Lowers the frequencies absorbed by the air over the distance, as set in the [attenuation model](./attenuation-model.md) |
| `Reverb` | Applies room-based reverberation based on configured Room properties |
| `Freeverb`, `Dattorro`, `RoomReverb` | Same as `Reverb`, with a given reverberation algorithm |
| `Reflections` | Simulates early reflections from room surfaces |
| `EnvironmentEffect` | Applies Environment zone effects based on entity position |

### Obstruction/Occlusion Nodes

These nodes simulate sound passing through obstacles.

| Node | Description |
|------|-------------|
| `Obstruction` | Filters the direct sound only: an obstacle is between the source and the listener, but they share the same space |
| `Occlusion` | Filters the direct sound and its reflections: the source and the listener are in separate spaces. Applies the directivity of the entity and of the listener too |

### Dynamics/Limiting Nodes

These nodes control signal levels.

| Node | Description |
|------|-------------|
| `Limiter` | Peak limiter, with a threshold, an attack and a release |
| `Clamp` | Clips the samples at full scale |
| `HardClip` | Clips the samples at full scale |
| `RoundoffClip` | Rounds the peaks before full scale, for a smoother distortion |

!!! note
    These nodes process each sound on its own, before the mix. The final mix has its own limiter, which is always active: see [Output Stage](../deep-dive/concepts.md#output-stage).

## Node Types

Pipeline nodes fall into three categories based on how they handle audio:

### Producer Nodes

Producer nodes generate or receive audio data and don't consume input from other nodes.

- `Input` — The only built-in producer node

### Consumer Nodes

Consumer nodes receive input from exactly one other node and produce output.

- All processing nodes (`Attenuation`, `SpeakerPanning`, `Reverb`, etc.)
- `Output` — The terminal consumer node

### Mixer Nodes

Mixer nodes can receive input from multiple nodes and combine them.

- `Mixer`
- `AmbisonicMixer`

## Pipeline Rules

When designing pipelines, follow these rules:

1. **One Input, One Output** — Every pipeline must have exactly one `Input` node and one `Output` node
2. **Connected Graph** — All nodes must be connected; no orphaned nodes
3. **No Cycles** — The graph must be acyclic (no circular dependencies)
4. **No Self-Consumption** — A node cannot consume its own output
5. **Single Consumer Input** — Consumer nodes (non-mixers) can only consume from one source
6. **Valid Node Names** — All node names must be registered in the engine

## Example Pipelines

### Simple Stereo Pipeline

A basic stereo pipeline suitable for games that don't need Ambisonic processing:

```json
{
  "id": 3,
  "name": "stereo",
  "nodes": [
    { "id": 1, "name": "Input", "consume": [] },
    { "id": 2, "name": "Attenuation", "consume": [1] },
    { "id": 3, "name": "Occlusion", "consume": [2] },
    { "id": 4, "name": "SpeakerPanning", "consume": [3] },
    { "id": 6, "name": "NearFieldEffect", "consume": [3] },
    { "id": 8, "name": "Mixer", "consume": [4, 6] },
    { "id": 9, "name": "Output", "consume": [8] }
  ]
}
```

This pipeline:

1. Takes audio input
2. Applies distance-based attenuation
3. Applies occlusion filtering
4. Branches into stereo panning and near-field effect processing
5. Mixes both branches together
6. Outputs the final stereo signal

### Full-Featured Pipeline

The `default` pipeline of the sample project, with all the spatial and environmental processing for headphones:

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

This pipeline includes:

- Distance attenuation, occlusion, and air absorption
- Both speaker panning and Ambisonic spatial paths
- Obstruction and environment effects
- Room reverb and early reflections
- Near-field processing
- Binaural decoding for headphone output
- Final clipping for safety

To render to [speakers](../integration/surround-output-setup.md), use the `surround` pipeline of the sample project. It is the same one with `AmbisonicSpeakerDecoder` nodes instead of the `AmbisonicBinauralDecoder` ones.

### Minimal Music Pipeline

A simple pipeline for background music that doesn't need spatial processing:

```json
{
  "id": 100,
  "name": "music",
  "nodes": [
    { "id": 1, "name": "Input", "consume": [] },
    { "id": 2, "name": "Limiter", "consume": [1] },
    { "id": 3, "name": "Output", "consume": [2] }
  ]
}
```

This only limits the peaks of each sound, which is ideal for pre-mixed audio content.

## Rendering HRTF Sounds

The sounds with the `HRTF` [spatialization](./sound-object.md#spatialization) go through the Ambisonic nodes: `AmbisonicPanning`, `AmbisonicRotator`, then a decoder. When a pipeline has an `AmbisonicPanning` node, its `SpeakerPanning` node skips these sounds, so they are never rendered twice.

`SpeakerPanning` renders them when the pipeline has no `AmbisonicPanning` node, or when it decodes with `AmbisonicBinauralDecoder` and no [HRIR sphere](./engine-config.md#hrtf) is loaded. Speakers are all at the height of the ears, so the closer a sound is to straight above or below the listener, the more it spreads over all of them.

!!! warning
    If your pipeline is a copy of the default one, give `AmbisonicPanning` the output of the obstruction and environment nodes, like `SpeakerPanning`. Otherwise, they have no effect on HRTF sounds.

## Performance Considerations

Pipeline complexity directly affects CPU usage:

- **More nodes = more processing** — Each node adds computational overhead
- **Ambisonic processing** — Higher order Ambisonics require more CPU
- **Room simulation** — Reverb and reflections are computationally expensive
- **Per-sound instances** — Each playing sound has its own pipeline instance

For mobile or CPU-constrained platforms, consider:

- Using simpler pipelines with fewer nodes
- Using a lower [`panning_mode`](./engine-config.md#panning_mode), or `Stereo` when not using headphones
- Limiting the number of simultaneous sounds

!!! tip "API Reference available"
    Check out the [API reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_pipeline.md) for the complete list of methods you can use with Pipelines.
