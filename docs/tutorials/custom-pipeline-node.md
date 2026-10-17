---
title: Custom Pipeline Node
description: Learn how to extend the Amplimix pipeline with custom audio processing nodes.
diataxis: tutorial
---

This tutorial walks you through creating a custom pipeline node for the Amplitude engine. You will build a **Gain LFO Node** — a node that modulates the gain of a sound with a low-frequency oscillator — and learn how to register it so it can be used in any pipeline asset.

## Architecture Overview

Pipeline nodes in Amplitude follow a two-class pattern:

1. **Node** — Defines the node metadata (name) and acts as a factory for creating instances.
2. **NodeInstance** — Holds per-layer state and performs the actual audio processing.

```mermaid
classDiagram
    class Node {
        +CreateInstance() shared_ptr~NodeInstance~
    }

    class NodeInstance {
        +Initialize(config)
        +Reset()
        +Process(in, out, frames)
        +GetOutputFrameCount() AmUInt64
        +GetOutputChannelCount() AmUInt16
        +ShouldSkip() bool
    }

    Node --> NodeInstance : creates
```

At runtime, the engine creates a `NodeInstance` for each active mixer layer that uses the pipeline containing your node.

## Step 1: Choose a Base Class

Amplitude provides several `NodeInstance` base classes depending on your node's role:

| Base Class | Role | Methods |
|------------|------|---------|
| `ProcessorNodeInstance` | In-place transformation | `Process()`, `Consume()`, `Connect()`, `Provide()` |
| `MixerNodeInstance` | Multi-input mixing | `Consume()` (multi), `Connect()`, `Provide()` |
| `ConsumerNodeInstance` | Output/sink | `Consume()`, `Connect()` |
| `ProviderNodeInstance` | Input/source | `Provide()` |

For a gain LFO, we need `ProcessorNodeInstance` because we transform audio in-place.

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
    GainLFONodeInstance();
    ~GainLFONodeInstance() override = default;

    void Initialize(AmObjectID id, const AmplimixLayer* layer, const PipelineInstance* pipeline, AmSize paramCount) override;
    void Reset() override;
    bool ShouldSkip() const override;

protected:
    const AudioBuffer* Process(const AudioBuffer* input) override;

private:
    // Parameter indices (must match the Node factory below).
    enum eParam : AmSize { kRate = 0, kDepth = 1, kCount = 2 };

    AmReal32 _phase;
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

    // Parameter declaration. Amplimix uses these to validate `parameters: [...]`
    // entries in the pipeline asset and to surface parameter metadata to tools.
    AmSize GetParameterCount() const override                   { return GainLFONodeInstance::kCount; }
    AmString GetParameterName(AmSize index) const override      { return index == GainLFONodeInstance::kRate ? "rate" : "depth"; }
    eParameterType GetParameterType(AmSize) const override      { return eParameterType_Float; }
    AmReal32 GetParameterMin(AmSize index) const override       { return 0.0f; }
    AmReal32 GetParameterMax(AmSize index) const override       { return index == GainLFONodeInstance::kRate ? 50.0f : 1.0f; }
};
```

## Step 3: Implement the Instance

```cpp
// GainLFONode.cpp

#include "GainLFONode.h"

#include <cmath>

GainLFONodeInstance::GainLFONodeInstance()
    : _phase(0.0f)
{}

void GainLFONodeInstance::Initialize(AmObjectID id, const AmplimixLayer* layer, const PipelineInstance* pipeline, AmSize paramCount)
{
    // The base implementation copies the `parameters: [...]` array from the
    // pipeline asset into `m_parameters`. Always forward the call.
    NodeInstance::Initialize(id, layer, pipeline, paramCount);
}

void GainLFONodeInstance::Reset()
{
    _phase = 0.0f;
}

bool GainLFONodeInstance::ShouldSkip() const
{
    // Skip when depth is zero (the node would be a no-op).
    return GetParameter(kDepth) <= 0.0f;
}

const AudioBuffer* GainLFONodeInstance::Process(const AudioBuffer* input)
{
    if (input == nullptr)
        return nullptr;

    const AmUInt16 channels = input->GetChannelCount();
    const AmUInt64 frames = input->GetFrameCount();
    const AmUInt32 sampleRate = amEngine->GetMixer()->GetSampleRate();

    // Read the live parameter values for this layer.
    const AmReal32 rate = GetParameter(kRate);
    const AmReal32 depth = GetParameter(kDepth);

    // Copy input into the pre-allocated output buffer
    _output = *input;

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

!!! tip "Parameters change at runtime"
    `GetParameter(index)` always returns the latest value. You can also call `SetParameter(index, value)` from outside `Process()` (for example from a custom RTPC binding) and the next frame will pick it up.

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
  "name": "lfx_pipeline",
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

Assign this pipeline to a sound object or the engine mixer configuration:

```json
{
  "id": 10,
  "name": "pulsing_ambience",
  "path": "sounds/ambience.wav",
  "loop": { "enabled": true },
  "pipeline": "lfx_pipeline"
}
```

## Key Concepts

### Process Signature

The `Process()` method for a `ProcessorNodeInstance` receives:

- `input`: The input audio buffer provided by the upstream node (may be `nullptr` if upstream is skipped)

It must return a pointer to the output `AudioBuffer`. For in-place processors, copy `*input` into the pre-allocated `_output` member, apply your transformation, and return `&_output`.

### Channel Count

Your node can change the channel count (e.g., mono-to-stereo panning) or preserve it (like our gain LFO). Override `GetOutputChannelCount()` on `NodeInstance` to return a different value; the default returns `m_inputChannelCount` (pass-through).

### ShouldSkip()

Implement `ShouldSkip()` to let the mixer bypass your node when it has no audible effect:

```cpp
bool ShouldSkip() const override
{
    return GetParameter(kDepth) <= 0.0f;
}
```

This reduces CPU usage for layers where the node is inactive.

### Reset()

`Reset()` is called when a layer is recycled or reinitialized. Clear all state to ensure deterministic behavior:

```cpp
void Reset() override
{
    _phase = 0.0f;
}
```

## Channel Policies and Surround Output

Since the pipeline can now render to layouts beyond stereo (quad, 5.1, 7.1), every node declares how it wants to receive its provider's channels. The `Node` factory class exposes this through `GetChannelPolicy()`:

```cpp
[[nodiscard]] eNodeChannelPolicy GetChannelPolicy() const override
{
    return eNodeChannelPolicy_PerChannel;
}
```

| Policy | Behavior |
|--------|----------|
| `eNodeChannelPolicy_Mono` (default) | While no `Custom` node runs upstream, the node receives the ITU mono fold-down of its provider's channels; after a `Custom` node it receives its provider's channels unchanged. This matches how every node worked before channel policies existed, so an un-migrated node keeps behaving the same way. |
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

Finally, `PipelineInstance::Configure()` now returns `bool`. It returns `false` — and the pipeline renders silence until a later configuration succeeds — when the graph cannot render the requested dimensions: an output that is not a named layout, a mixer whose providers disagree on channel count, a fold-down of a channel count without a named layout, or a last node that does not produce the requested output channel count. The reason is logged.

The `GainLFONode` from this tutorial does not need any of this: it never overrides `GetChannelPolicy()`, so it keeps the default `Mono` policy and works unchanged on every output layout.

## Parameters

The pipeline schema declares an optional `parameters: [float]` array per node. Amplimix copies this array into the instance's `m_parameters` buffer during `Initialize()`, so all you need to do is:

1. Declare how many parameters the node accepts and their metadata on the **`Node` factory** by overriding `GetParameterCount()`, `GetParameterName()`, `GetParameterType()`, `GetParameterMin()`, and `GetParameterMax()`.
2. Read live values from inside `Process()` via `GetParameter(index)`.
3. Optionally update values at runtime with `SetParameter(index, value)` (the next frame picks them up).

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
- **Realtime-safe**: No memory allocation, file I/O, or logging.
- **Deterministic**: Same input must produce same output for a given state.

If you need to communicate with the game thread, use atomic variables or lock-free queues.

## Next Steps

- Review the [Pipeline Reference](../project/pipeline.md) for the full DAG architecture.
- Explore the [Node API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_node.md).
- Look at the built-in nodes in `sdk/src/Mixer/Nodes/` for production examples.
