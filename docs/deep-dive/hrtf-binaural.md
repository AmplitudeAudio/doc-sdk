---
title: HRTF and Binaural Audio
description: Understand how Amplitude uses Head-Related Transfer Functions to create immersive 3D audio over headphones.
diataxis: explanation
---

Head-Related Transfer Function (HRTF) processing is the foundation of Amplitude's 3D binaural audio. This document explains the science behind HRTF, how Amplitude implements it, and how to get the best results.

## What is HRTF?

When sound travels from a source to your ears, it interacts with your head, torso, and outer ears (pinnae). These interactions create filtering, delays, and reflections that your brain uses to localize sound in 3D space.

An HRTF is a pair of digital filters (one for each ear) that captures this acoustic transformation for every possible direction around the head.

```
Sound Source --> [Head blocking] --> [Pinna filtering] --> [Ear drum]
                     |                    |
                     v                    v
                 Left HRTF            Right HRTF
```

## HRIR vs. HRTF

| Term | Meaning | Domain |
|------|---------|--------|
| **HRIR** | Head-Related Impulse Response | Time domain (raw audio) |
| **HRTF** | Head-Related Transfer Function | Frequency domain (spectrum) |

The HRTF is simply the Fourier transform of the HRIR. In practice, the terms are often used interchangeably because audio engines convolve with the HRIR (time domain) rather than filtering with the HRTF (frequency domain).

## The HRIR Sphere

Amplitude stores HRTF data as an **HRIR Sphere** — a 3D mesh where each vertex contains:

- A direction vector (position on the sphere)
- Left ear impulse response
- Right ear impulse response
- Interaural time difference (ITD) delay

When it needs the HRIR of a direction, Amplitude:

1. Finds the triangle on the sphere mesh that contains the direction.
2. Barycentrically interpolates the three vertex HRIRs (bilinear sampling), or takes the one of the closest vertex.

This happens when the engine is initialized, for the fixed set of directions its decoder needs. See [How Amplitude Renders Binaural Audio](#how-amplitude-renders-binaural-audio).

## Spatial Cues

HRTF provides several cues that the brain uses for localization:

### Interaural Time Difference (ITD)

Sound arrives at the nearer ear slightly before the farther ear. For a source at 90° azimuth, the delay is approximately 0.6–0.7 ms.

- **Primary cue for** horizontal localization (left/right).
- **Effective below** ~1.5 kHz (above this, phase becomes ambiguous).

### Interaural Level Difference (ILD)

The head shadows the farther ear, reducing high-frequency energy. The shadowing is strongest above ~4 kHz.

- **Primary cue for** horizontal localization at high frequencies.
- **Amplitude** varies with direction and frequency.

### Spectral Filtering (Pinna Cues)

The pinna creates direction-dependent notches and peaks in the spectrum. These cues are especially important for:

- **Elevation** (up/down discrimination)
- **Front/back discrimination**

## Supported Datasets

Amplitude supports multiple publicly available HRIR datasets:

| Dataset | Subjects | Resolution | Best For |
|---------|----------|------------|----------|
| **IRCAM LISTEN** | 51 | Medium | General use, averaged listener |
| **MIT KEMAR** | 1 (dummy head) | Medium | Baseline reference |
| **SADIE II** | 71 | High | Research, personalized selection |
| **SOFA** | Varies | Varies | Custom measurements |

The `amir` CLI tool converts these datasets into Amplitude's optimized `.amir` format.

## How Amplitude Renders Binaural Audio

A simple renderer convolves each sound with the HRIRs of its direction. When the sound or the listener moves, these filters change all the time, and the renderer must hide each change.

Amplitude uses **Ambisonic binauralization** instead. In the pipeline of each sound with the `HRTF` [spatialization](../project/sound-object.md#spatialization):

1. The sound is encoded into Ambisonics, from its direction.
2. The field is rotated to follow the head of the listener.
3. The field is decoded to the two ears, with one pair of filters per Ambisonic channel. These filters come from the HRIRs of virtual loudspeakers around the listener. They are computed once, and shared by all the sounds.

This gives smooth movements, and a cost which depends on the Ambisonic order rather than on the movement:

| [`panning_mode`](../project/engine-config.md#panning_mode) | Order | Channels to convolve | Virtual loudspeakers |
|------|-------|----------|----------|
| `BinauralLowQuality` | 1st | 4 | 8, on a cube |
| `BinauralMediumQuality` | 2nd | 9 | 20, on a dodecahedron |
| `BinauralHighQuality` | 3rd | 16 | 26, on a Lebedev grid |

## Sampling Modes

When looking up HRIR data for an arbitrary direction, Amplitude supports two sampling modes:

| Mode | Method | Quality |
|------|--------|---------|
| **NearestNeighbor** | Uses the closest vertex | Lower |
| **Bilinear** | Interpolates within the nearest triangle | Higher |

The sphere is sampled when the engine is initialized, so the mode has no effect on the CPU usage of the playing sounds. Prefer `Bilinear`.

## Personalization

HRTF is highly individual. A generic HRTF works for most listeners, but personalization improves accuracy:

1. **Select by anthropometry**: Choose a dataset subject with similar head width and ear shape.
2. **Perceptual selection**: Let the user choose the dataset that sounds most natural.
3. **Custom measurement**: Use the SOFA format to import individually measured HRTF data.

## Performance

HRTF convolution is the most expensive operation in the spatial audio pipeline:

| Factor | Impact |
|--------|--------|
| HRIR length | Longer IRs = more convolution cost. 128–512 samples is typical. |
| Panning mode | A higher order has more channels to convolve. |
| Sound count | Each rendered sound with the `HRTF` spatialization has its own decoder. Early reflections add another one. |

To lower the cost, use a lower panning mode, reduce `active_channels`, or keep the `HRTF` spatialization for the sounds that need it. Amplitude convolves in the frequency domain, by partitions, which keeps long HRIRs affordable.

## Limitations

- **Headphones required**: HRTF does not work well on speakers due to crosstalk.
- **Individual variation**: Generic HRTFs may cause front/back confusion or inside-the-head localization.
- **Elevation ambiguity**: Elevation perception is less reliable than azimuth.

## Next Steps

- Follow the [HRTF Setup Guide](../integration/hrtf-setup.md) to configure your project.
- Learn about the [Ambisonics Pipeline](ambisonics.md).
- Generate custom `.amir` files with the [`amir` CLI tool](../reference/cli-tools.md#amir).
