---
title: Custom Pipeline Node
description: Learn how to extend the Amplimix pipeline with custom audio processing nodes.
diataxis: tutorial
---

This tutorial walks you through creating a custom pipeline node for the Amplitude engine. You will build a **Gain LFO Node** — a node that modulates the gain of a sound with a low-frequency oscillator — and learn how to register it so it can be used in any pipeline asset.

## Architecture Overview

Pipeline nodes in Amplitude follow a two-class pattern:

1. **Node** — Defines the node metadata (name, inputs, parameters) and acts as a factory for creating instances.
2. **NodeInstance** — Holds per-layer state and performs the actual audio processing.

```mermaid
classDiagram
    class Node {
        +CreateInstance() shared_ptr~NodeInstance~
        +CanConsume() bool
        +CanProduce() bool
        +GetMinInputCount() AmSize
        +GetMaxInputCount() AmSize
        +GetChannelPolicy() eNodeChannelPolicy
    }

    class NodeInstance {
        +Configure(frameCount, channelCount)
        +Process(input) AudioBuffer
        +Reset()
        +GetParameter(index) AmReal32
        +GetOutputChannelCount() AmUInt16
        +ShouldSkip() bool
    }

    Node --> NodeInstance : creates
```

At runtime, the engine creates a `NodeInstance` for each active mixer layer that uses the pipeline containing your node.

## Step 1: Choose a Base Class

Amplitude provides several `NodeInstance` base classes depending on your node's role:

| Base Class | Role |
|------------|------|
| `ProcessorNodeInstance` | Transforms the audio of one node. You implement `Process()`. |
| `MixerNodeInstance` | Sums the audio of several nodes. |
| `InputNodeInstance`, `OutputNodeInstance` | The start and the end of the pipeline. |

For a gain LFO, we need `ProcessorNodeInstance` because we transform the audio of a single node.

## Step 2: Define the Node Classes

Create a header file for your custom node:

```cpp
// GainLFONode.h

#pragma once

#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

using namespace SparkyStudios::Audio::Amplitude;

class GainLFONodeInstance final : public ProcessorNodeInstance
{
public:
    // The index of each parameter in the pipeline asset
    enum eParam : AmSize
    {
        kRate = 0,
        kDepth,
        kCount
    };

    const AudioBuffer* Process(const AudioBuffer* input) override;

private:
    AmReal32 _phase = 0.0f;
};

class GainLFONode final : public Node
{
public:
    GainLFONode()
        : Node("GainLFO")
    {}

    std::shared_ptr<NodeInstance> CreateInstance() const override
    {
        return ampoolshared(eMemoryPoolKind_Amplimix, GainLFONodeInstance);
    }

    // The node reads one other node, and other nodes can read it
    bool CanConsume() const override { return true; }
    bool CanProduce() const override { return true; }
    AmSize GetMinInputCount() const override { return 1; }
    AmSize GetMaxInputCount() const override { return 1; }

    // The same gain applies to each channel
    eNodeChannelPolicy GetChannelPolicy() const override { return eNodeChannelPolicy_PerChannel; }

    // The parameters of the node in the pipeline asset
    AmSize GetParameterCount() const override { return GainLFONodeInstance::kCount; }
    AmString GetParameterName(AmSize index) const override { return index == GainLFONodeInstance::kRate ? "Rate" : "Depth"; }
    eParameterType GetParameterType(AmSize index) const override { return eParameterType_Float; }
    AmReal32 GetParameterMin(AmSize index) const override { return 0.0f; }
    AmReal32 GetParameterMax(AmSize index) const override { return index == GainLFONodeInstance::kRate ? 50.0f : 1.0f; }
};
```

## Step 3: Implement the Instance

```cpp
// GainLFONode.cpp

#include "GainLFONode.h"

#include <cmath>

const AudioBuffer* GainLFONodeInstance::Process(const AudioBuffer* input)
{
    if (input == nullptr)
        return nullptr;

    const AmUInt16 channels = input->GetChannelCount();
    const AmUInt64 frames = input->GetFrameCount();
    const AmUInt32 sampleRate = GetLayer()->GetSampleRate();

    const AmReal32 rate = GetParameter(kRate);
    const AmReal32 depth = GetParameter(kDepth);

    // Nothing to do: give the input as it is to the next node
    if (depth <= 0.0f)
        return input;

    // Copy the input into the output buffer, which is already allocated
    AudioBuffer::Copy(*input, 0, _output, 0, frames);

    for (AmUInt64 i = 0; i < frames; ++i)
    {
        // Compute LFO value: sine wave [-1, 1]
        const AmReal32 lfo = std::sin(2.0f * AM_PI * _phase);

        // Map to gain range [1 - depth, 1 + depth]
        const AmReal32 gain = 1.0f + lfo * depth;

        // Apply gain to all channels
        for (AmUInt16 ch = 0; ch < channels; ++ch)
        {
            _output[ch][i] *= gain;
        }

        // Advance phase
        _phase += rate / static_cast<AmReal32>(sampleRate);
        if (_phase >= 1.0f)
            _phase -= 1.0f;
    }

    return &_output;
}
```

## Step 4: Register the Node

Before initializing the engine, register your node:

```cpp
#include "GainLFONode.h"

int main(int argc, char* argv[])
{
    // ... initialize memory manager, file system, etc.

    // Register the custom pipeline node
    Node::Register(std::make_shared<GainLFONode>());

    // Register built-in extensions
    Engine::RegisterDefaultExtensions();

    // Now initialize the engine
    amEngine->Initialize(AM_OS_STRING("pc.config.amconfig"));
}
```

!!! tip "Registration order"
    Nodes must be registered **before** `amEngine->Initialize()` is called. Once the engine is initialized, the node registry is locked.

## Step 5: Use the Node in a Pipeline

Create a pipeline asset JSON file that includes your custom node and configures its parameters via the `parameters` array:

```json
{
  "id": 3,
  "name": "lfo_pipeline",
  "nodes": [
    { "id": 1, "name": "Input", "consume": [] },
    { "id": 2, "name": "Attenuation", "consume": [1] },
    { "id": 3, "name": "GainLFO", "consume": [2], "parameters": [5.0, 0.1] },
    { "id": 4, "name": "SpeakerPanning", "consume": [3] },
    { "id": 5, "name": "Output", "consume": [4] }
  ]
}
```

The `parameters` array is positional: index `0` is the rate (`5.0` Hz), index `1` is the depth (`0.1`). The order must match the parameter indices declared in `GainLFONodeInstance::eParam`.

All the sounds use the pipeline of the mixer. Set it in the [`mixer.pipeline`](../project/engine-config.md#pipeline) field of the engine configuration, with the file name of the compiled asset.

## Key Concepts

### Process Signature

The `Process()` method for a `ProcessorNodeInstance` receives:

- `input`: The audio of the node it reads. Without audio, `Process()` is not called.

It must return a pointer to the output `AudioBuffer`. Copy `*input` into the `_output` member, apply your transformation, and return `&_output`. The input belongs to another node: never modify it.

### Channel Count

Your node can change the channel count (e.g., mono-to-stereo panning) or preserve it (like our gain LFO). Override `GetOutputChannelCount()` on `NodeInstance` to return a different value; the default returns `m_inputChannelCount` (pass-through). The node must then use the `Custom` [channel policy](#channel-policies-and-surround-output).

### ShouldSkip()

Override `ShouldSkip()` to return `true` when your node has nothing to play. For example, a node which renders the effect of a room has no output for a sound which is not in a room. The nodes it reads are not executed either, which saves CPU time:

```cpp
bool ShouldSkip() const override
{
    return !GetLayer()->GetRoom().Valid();
}
```

!!! warning
    A skipped node is **silent**. If your node only has no effect, like our LFO with a depth of `0`, return its input from `Process()` instead.

### Reset()

`Reset()` is called at **each audio block**, to forget the audio of the previous one. `ProcessorNodeInstance` already does it, so you rarely need to override this method. If you do:

- Call `ProcessorNodeInstance::Reset()`. Otherwise, the node plays the same block forever.
- Don't clear the state which must last between the blocks, such as the phase of the LFO, or the memory of a filter.

## Channel Policies and Surround Output

The pipeline can render to layouts beyond stereo (quad, 5.1, 7.1), so every node declares how it wants to receive its provider's channels. The `Node` factory class exposes this through `GetChannelPolicy()`:

```cpp
[[nodiscard]] eNodeChannelPolicy GetChannelPolicy() const override
{
    return eNodeChannelPolicy_PerChannel;
}
```

| Policy | Behavior |
|--------|----------|
| `eNodeChannelPolicy_Mono` (default) | While no `Custom` node runs upstream, the node receives the ITU mono fold-down of its provider's channels; after a `Custom` node it receives its provider's channels unchanged. |
| `eNodeChannelPolicy_PerChannel` | The node processes every channel of its provider and outputs as many. Use this for a node whose processing is the same on each channel (filters, gain, the gain LFO above). |
| `eNodeChannelPolicy_Custom` | The node handles layouts itself and reports its own output channel count. Use this for nodes that change the channel count or layout, like panners and mixers. |

A `NodeInstance` can read the layout the pipeline renders to — stereo until the pipeline sets it — via `GetPipelineOutputLayout()`; the pipeline calls `SetPipelineOutputLayout()` before each `Configure()`:

```cpp
void Configure(AmUInt64 frameCount, AmUInt16 channelCount) override
{
    const ChannelLayout& output = GetPipelineOutputLayout();
    // Size per-channel state from output.GetChannelCount(), etc.
}
```

`ProcessorNodeInstance` adds two more hooks for nodes that sit between a mono-only algorithm and a multichannel provider:

- `EnableFoldDown(frameCount, sourceChannelCount)` makes `Consume()` hand `Process()` the ITU mono fold-down of the provider's channels, allocating the fold-down buffer; it returns `false` when no named layout has `sourceChannelCount` channels. Call it once at configure time.
- `DisableFoldDown()` makes `Consume()` hand `Process()` the provider's buffer unchanged (the default).

Both `ProcessorNodeInstance` and `OutputNodeInstance` expose `GetProvider()`, returning the `AmObjectID` of the node they consume from — useful when a node needs to inspect its upstream node directly rather than only its output buffer.

Finally, `PipelineInstance::Configure()` returns `false` — and the pipeline renders silence until a later configuration succeeds — when the graph cannot render the requested dimensions: an output that is not a named layout, a mixer whose providers disagree on channel count, a fold-down of a channel count without a named layout, or a last node that does not produce the requested output channel count. The reason is logged.

The `GainLFONode` from this tutorial does not need any of this: with the `PerChannel` policy, it works unchanged on every output layout.

## Parameters

The pipeline schema declares an optional `parameters: [float]` array per node. When the pipeline is created, each value is given to the instance with `SetParameter()`, so all you need to do is:

1. Declare how many parameters the node accepts and their metadata on the **`Node` factory** by overriding `GetParameterCount()`, `GetParameterName()`, `GetParameterType()`, `GetParameterMin()`, and `GetParameterMax()`.
2. Read live values from inside `Process()` via `GetParameter(index)`.
3. Optionally, override `SetParameter()` to convert a value once, instead of doing it for each block. For example, from decibels to a linear gain.

The `GainLFONode` example above uses this pattern to expose `rate` (Hz) and `depth` ([0, 1]) as configurable parameters. No FlatBuffers schema extension is required — `parameters: [...]` is already part of `pipeline_definition.fbs`.

## Memory Management

Always use Amplitude's pool-aware allocation for node state:

```cpp
// Good: uses the Amplimix pool
return ampoolshared(eMemoryPoolKind_Amplimix, GainLFONodeInstance);

// Bad: bypasses memory tracking
return std::make_shared<GainLFONodeInstance>();
```

## Thread Safety

`Process()` is called from the audio thread. It must be:

- **Lock-free**: No mutexes, semaphores, or blocking operations.
- **Realtime-safe**: No memory allocation, file I/O, or logging. Allocate your buffers in `Configure()`.
- **Deterministic**: Same input must produce same output for a given state.

If you need to communicate with the game thread, use atomic variables or lock-free queues.

## Next Steps

- Review the [Pipeline Reference](../project/pipeline.md) for the full DAG architecture.
- Explore the [Node API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_node.md).
- Look at the [built-in nodes](https://github.com/AmplitudeAudio/sdk/tree/develop/src/Mixer/Nodes) for production examples.
