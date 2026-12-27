---
title: Ambisonics
description: Understand how Amplitude uses Ambisonics for spatial audio encoding, mixing, and decoding.
diataxis: explanation
---

Ambisonics is a full-sphere surround sound technique that represents a 3D sound field mathematically using spherical harmonics. Unlike traditional channel-based audio (stereo, 5.1, 7.1), Ambisonics separates the sound field capture from the reproduction, allowing the same audio content to be decoded for headphones, stereo speakers, or arbitrary multi-speaker arrays.

## Why Ambisonics?

Traditional audio panning places a sound at a specific speaker location. This works well for one listener position but breaks down when:

- The listener moves or turns their head.
- The speaker layout is unknown or non-standard.

Ambisonics solves these problems by encoding the entire sound field. The decoder then reconstructs the appropriate speaker signals for any given listener orientation and speaker layout.

## Spherical Harmonics

Ambisonics represents the sound field around a point using spherical harmonics — mathematical functions defined on the surface of a sphere. Each "order" of Ambisonics adds more angular resolution:

| Order | Channels | Angular Resolution | Use Case |
|-------|----------|-------------------|----------|
| 0th | 1 | Omnidirectional | Mono ambience |
| 1st | 4 | Broad directional | Basic VR |
| 2nd | 9 | Moderate directional | Desktop VR, games |
| 3rd | 16 | Fine directional | High-end cinematic |

Higher orders capture more directional detail but require more channels and processing power.

## B-Format

The encoded Ambisonic signal is called **B-Format**. Amplitude uses the modern **AmbiX** convention:

- **ACN channel ordering**
- **SN3D** (Schmidt Semi-Normalization) for energy consistency

| Channel | 0th | 1st | 2nd | 3rd |
|---------|-----|-----|-----|-----|
| 0 | W | W | W | W |
| 1 | — | Y | Y | Y |
| 2 | — | Z | Z | Z |
| 3 | — | X | X | X |
| 4 | — | — | V | V |
| 5 | — | — | T | T |
| ... | | | | |

The W channel is omnidirectional. The X, Y, Z channels encode front-back, left-right, and up-down respectively.

## The Amplitude Ambisonic Pipeline

Amplitude uses Ambisonics as the internal format of the sounds with the `HRTF` [spatialization](../project/sound-object.md#spatialization). Each playing sound has its own pipeline, so it is encoded, rotated, and decoded on its own. Here is how audio flows through the Ambisonic pipeline:

```mermaid
graph LR
    A[Sound Source] --> B[AmbisonicPanningNode]
    B --> C[AmbisonicRotatorNode]
    C --> D[AmbisonicMixerNode]
    D --> E{Output Target}
    E -->|Headphones| F[AmbisonicBinauralDecoderNode]
    E -->|Speakers| G[AmbisonicSpeakerDecoderNode]
    F --> H[Stereo Output]
    G --> I[Multi-channel Output]
```

### Encoding (AmbisonicPanning)

The `AmbisonicPanningNode` takes a mono sound source and encodes it into B-Format channels based on its 3D position relative to the listener:

```
B-Format channels = mono_sample × spherical_harmonic(direction)
```

Each channel of a multichannel sound is encoded the same way, spread around the direction of the sound.

### Rotation (AmbisonicRotator)

When the listener turns their head, the entire sound field must rotate in the opposite direction to keep sounds stable in world space. The `AmbisonicRotatorNode` applies a spherical harmonic rotation matrix:

```
rotated_BFormat = rotation_matrix(yaw, pitch, roll) × BFormat
```

The matrix is computed once per audio block, for each sound.

### Mixing (AmbisonicMixer)

The `AmbisonicMixerNode` sums the B-Format streams of the pipeline channel-by-channel, so they can share a single decoder. Because Ambisonics is linear, decoding the sum gives the same result as summing the decoded streams.

### Decoding

#### Binaural Decoding

For headphone output, the `AmbisonicBinauralDecoderNode` decodes the Ambisonic field to binaural stereo by convolving each spherical harmonic with pre-computed HRIR data:

```
left_ear = sum_over_channels(BFormat_channel × HRTF_left)
right_ear = sum_over_channels(BFormat_channel × HRTF_right)
```

This produces a spatially accurate headphone experience.

#### Speaker Decoding

For speaker arrays, the `AmbisonicSpeakerDecoderNode` decodes with an AllRAD matrix (ITU-R BS.2127 style): the sound field is first decoded onto a dense virtual array (a 1202-point Lebedev grid), then each of those directions is panned to the real speaker layout with the same constant-power law [`SpeakerPanningNode`](../reference/pipeline-nodes.md#speakerpanningnode) uses, extended to cover the whole sphere with imaginary poles above and below the speaker plane. The result is split into two frequency bands by the ambisonic shelf filter, with the high band energy-matched to max-rE above the crossover, so a speaker array doesn't get an uneven loudness spread around the listener. A decoder is built once per output layout and Ambisonic order and shared by every voice.

## Energy Compensation

Higher-order Ambisonic channels contain less energy than lower-order ones, and decoding to a finite virtual loudspeaker array can flatten the spectrum further. To keep loudness perception consistent across orders, Amplitude applies energy compensation **inside** `AmbisonicBinauralDecoder` rather than as a separate pipeline node:

- **Max-rE weighting** optimizes the horizontal plane.
- **In-place gain compensation** keeps overall loudness perceptually constant when switching between `BinauralLowQuality`, `BinauralMediumQuality`, and `BinauralHighQuality` panning modes.

## Advantages in Games

Ambisonics is particularly well-suited to game audio because:

1. **Fixed decoding filters**: Moving a source only changes the gains of its encoder. The HRIR filters of the decoder never change, so there are no clicks nor crossfades between filters.
2. **Sounds with a width**: Several channels or directions are encoded in the same field, and decoded at the cost of one.
3. **Independent from the output**: The same encoding works for headphones and for any speaker layout. Only the decoder changes.

## Limitations

- **Sweet spot**: Speaker decoding has a limited sweet spot where spatialization is accurate.
- **CPU cost**: Higher orders are expensive to encode, rotate, and decode.
- **Angular resolution**: Low orders blur the direction of the sounds.

## Next Steps

- Follow the [Ambisonic Setup Guide](../integration/ambisonic-setup.md) to configure your project for headphone output.
- Follow the [Surround Output Setup Guide](../integration/surround-output-setup.md) to render to speaker layouts instead.
- Review the [Pipeline Reference](../project/pipeline.md) for node configuration.
- Learn about [HRTF and Binaural Audio](hrtf-binaural.md).
