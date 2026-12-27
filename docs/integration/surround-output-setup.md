---
title: Surround Output Setup
description: Configure Amplitude to render natively to quad, 5.1 or 7.1 instead of folding everything down to stereo.
diataxis: how-to
---

Amplitude can render directly to quad, 5.1 or 7.1 speaker layouts. This guide walks through picking a layout, using a pipeline that actually decodes to it, and giving your multichannel sources the right width.

## Step 1: Pick an Output Layout

Set [`output.channels`](../project/engine-config.md#channels) in your engine configuration. The configurations of this page are excerpts:

```json {title="pc.config.json"}
{
  "output": {
    "channels": "Surround_5_1"
  }
}
```

`Default` picks the largest of Mono, Stereo, Quad, 5.1 and 7.1 that fits the audio device's native layout. A layout the device refuses to open falls back to `Stereo`, with the reason logged, so it's always worth checking what actually got applied:

```cpp
const ChannelLayout& layout = amEngine->GetOutputLayout();
amLogInfo("Rendering to %d channels", layout.GetChannelCount());
```

## Step 2: Use a Pipeline That Decodes to Speakers

Picking a layout only changes how many channels the mixer renders — the pipeline still decides how the Ambisonic streams get there. The default pipeline uses [`AmbisonicBinauralDecoder`](../reference/pipeline-nodes.md#ambisonicbinauraldecodernode), which decodes to binaural stereo for headphones; on a non-stereo output it only fills the left and right channels and warns once.

For a speaker layout, use a pipeline built on [`AmbisonicSpeakerDecoder`](../reference/pipeline-nodes.md) instead, which decodes with an AllRAD (ITU-R BS.2127 style) matrix built for the pipeline's actual output layout. The `surround` pipeline in the sample project is the `default` pipeline with its binaural decoder nodes swapped for speaker decoder ones — point your [`mixer.pipeline`](../project/engine-config.md#pipeline) at it, or a pipeline derived from it:

```json {title="pc.config.json"}
{
  "mixer": {
    "pipeline": "surround.ampipeline"
  }
}
```

[`SpeakerPanningNode`](../reference/pipeline-nodes.md#speakerpanningnode) and [`MixerNode`](../reference/pipeline-nodes.md#mixernode) already adapt to whatever layout the pipeline renders to — they don't need to change between the `default` and `surround` pipelines.

## Step 3: Set the Width of Multichannel Sources

A multichannel sound asset (a stereo or 5.1 ambience bed, for instance) keeps its own channels through the pipeline instead of being folded down: each channel is placed as its own virtual emitter around the sound's direction. Use [`spread`](../project/sound.md#spread) to control how wide that image is:

```json
{
  "spread": {
    "kind": "Static",
    "value": 90.0
  }
}
```

Omitting `spread` uses the asset's native width (60° for stereo, 220° for 5.1); `0` collapses it to a mono point source. [`attenuation.spread_curve`](../project/attenuation-model.md#spread_curve) can shrink that width as the listener gets farther away.

## Next Steps

- Review the [Pipeline](../project/pipeline.md) and [Built-in Pipeline Nodes](../reference/pipeline-nodes.md) references for the full node graph.
- Read [Ambisonics](../deep-dive/ambisonics.md) for how the AllRAD speaker decoder fits into the wider Ambisonic pipeline.
- See [Ambisonic Setup](./ambisonic-setup.md) if you're targeting headphones instead of speakers.
