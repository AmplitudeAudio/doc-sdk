---
title: Custom Reverb
description: Learn how to implement a custom reverb algorithm and register it for use by the Reverb pipeline node.
diataxis: tutorial
---

This tutorial walks you through creating a custom reverb algorithm for the Amplitude engine. You will build a **Comb Reverb** — a single feedback comb filter per ear — and learn how to register it so a pipeline node can use it, as the [built-in reverb nodes](../reference/pipeline-nodes.md#reverbnode) do.

## Architecture Overview

In Amplitude, reverb is handled by the **Reverb** system. To create a custom reverb, you need two classes:

1. **Reverb** — Defines the algorithm's name and acts as a factory for creating instances.
2. **ReverbInstance** — Holds the runtime state (delay lines, filters) and performs the actual processing.

```mermaid
classDiagram
    class Reverb {
        +CreateInstance() shared_ptr~ReverbInstance~
    }

    class ReverbInstance {
        +Initialize(sampleRate)
        +Configure(frames)
        +SetRoomParameters(roomSize, absorption)
        +Process(in, out, frames, sampleRate)
        +Reset()
    }

    Reverb --> ReverbInstance : creates
```

A reverb node creates one `ReverbInstance` per layer, and gives it the room of the sound at each audio block, with [`SetRoomParameters()`](#room-parameters). Your algorithm decides what these numbers mean for its own parameters.

The reverb renders **only the reverberation**, in **stereo**. The node places it on the output, and the pipeline mixes it with the direct sound.

## Step 1: Define the Reverb Classes

Create a header file for your custom reverb:

```cpp
// CombReverb.h

#pragma once

#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

#include <array>
#include <vector>

using namespace SparkyStudios::Audio::Amplitude;

class CombReverbInstance final : public ReverbInstance
{
public:
    explicit CombReverbInstance(Reverb* parent);
    ~CombReverbInstance() override = default;

    void Initialize(AmUInt32 sampleRate) override;
    void Reset() override;
    void SetRoomParameters(AmReal32 roomSize, AmReal32 absorption) override;
    void Process(const AudioBuffer& in, AudioBuffer& out, AmUInt64 frames, AmUInt32 sampleRate) override;

private:
    static constexpr AmReal32 kMaxDelaySeconds = 0.1f;
    static constexpr AmReal32 kSpeedOfSound = 343.0f; // In meters per second

    std::array<std::vector<AmAudioSample>, 2> _delayLines; // One for each ear
    std::array<AmUInt32, 2> _delays;                       // In samples, from the size of the room
    AmUInt32 _writePos;
    AmUInt32 _sampleRate;
    AmReal32 _feedback; // From the absorption of the walls
};

class CombReverb final : public Reverb
{
public:
    CombReverb()
        : Reverb("Comb")
    {}

    std::shared_ptr<ReverbInstance> CreateInstance() override
    {
        return ampoolshared(eMemoryPoolKind_Filtering, CombReverbInstance, this);
    }
};
```

## Step 2: Implement the Reverb

```cpp
// CombReverb.cpp

#include "CombReverb.h"

#include <algorithm>
#include <cmath>

CombReverbInstance::CombReverbInstance(Reverb* parent)
    : ReverbInstance(parent)
    , _delays()
    , _writePos(0)
    , _sampleRate(0)
    , _feedback(0.0f)
{}

void CombReverbInstance::Initialize(AmUInt32 sampleRate)
{
    // Allocate for the longest delay, so nothing is allocated on the audio thread
    const auto maxDelay = static_cast<AmUInt32>(static_cast<AmReal32>(sampleRate) * kMaxDelaySeconds);
    for (auto& line : _delayLines)
        line.assign(maxDelay + 1, 0.0f);

    _sampleRate = sampleRate;
    _writePos = 0;

    SetRoomParameters(5.0f, 0.5f);
}

void CombReverbInstance::Reset()
{
    for (auto& line : _delayLines)
        std::fill(line.begin(), line.end(), 0.0f);

    _writePos = 0;
}

void CombReverbInstance::SetRoomParameters(AmReal32 roomSize, AmReal32 absorption)
{
    const auto maxDelay = static_cast<AmReal32>(_delayLines[0].size() - 1);

    // The time between two reflections
    const AmReal32 delay = roomSize / kSpeedOfSound * static_cast<AmReal32>(_sampleRate);
    _delays[0] = static_cast<AmUInt32>(AM_CLAMP(delay, 1.0f, maxDelay));

    // A different delay for each ear makes the reverb wider
    _delays[1] = static_cast<AmUInt32>(AM_CLAMP(delay * 1.07f, 1.0f, maxDelay));

    // The walls absorb energy, which is the square of the amplitude
    _feedback = 0.98f * std::sqrt(1.0f - AM_CLAMP(absorption, 0.0f, 1.0f));
}

void CombReverbInstance::Process(const AudioBuffer& in, AudioBuffer& out, AmUInt64 frames, AmUInt32 sampleRate)
{
    const AmUInt16 inputChannels = in.GetChannelCount();
    const auto lineSize = static_cast<AmUInt32>(_delayLines[0].size());

    for (AmUInt64 i = 0; i < frames; ++i)
    {
        AmAudioSample input = 0.0f;
        for (AmUInt16 ch = 0; ch < inputChannels; ++ch)
            input += in[ch][i];
        input /= static_cast<AmReal32>(inputChannels);

        for (AmUInt16 ear = 0; ear < 2; ++ear)
        {
            auto& line = _delayLines[ear];
            const AmAudioSample wet = line[(_writePos + lineSize - _delays[ear]) % lineSize];

            out[ear][i] = wet; // The pipeline adds the direct sound
            line[_writePos] = input + wet * _feedback;
        }

        _writePos = (_writePos + 1) % lineSize;
    }
}
```

!!! note
    A single comb filter sounds metallic, and its delay jumps when the size of the room changes. Real reverbs combine several filters with different delays, and move them smoothly.

## Step 3: Register the Reverb

Before initializing the engine, register your reverb:

```cpp
#include "CombReverb.h"

int main(int argc, char* argv[])
{
    // ... initialize memory manager, file system, etc.

    // Register the custom reverb
    Reverb::Register(std::make_shared<CombReverb>());

    // Register built-in extensions and initialize the engine
    Engine::RegisterDefaultExtensions();
    amEngine->Initialize(AM_OS_STRING("pc.config.amconfig"));
}
```

!!! tip "Registration order"
    Reverbs must be registered **before** `amEngine->Initialize()` is called. Once the engine is initialized, the reverb registry is locked.

## Step 4: Drive It From a Pipeline Node

The classes of the built-in reverb nodes are not part of the public API. To use your reverb in a pipeline asset, write a small [custom pipeline node](./custom-pipeline-node.md) which finds your algorithm by its name, and drives it:

```cpp
// CombReverbNode.h

#pragma once

#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

using namespace SparkyStudios::Audio::Amplitude;

class CombReverbNodeInstance final : public ProcessorNodeInstance
{
public:
    void Initialize(AmObjectID id, const AmplimixLayer* layer, const PipelineInstance* pipeline, AmSize paramCount) override
    {
        ProcessorNodeInstance::Initialize(id, layer, pipeline, paramCount);

        if (const auto reverb = Reverb::Find("Comb"); reverb != nullptr)
        {
            _reverb = reverb->CreateInstance();
            _reverb->Initialize(layer->GetSampleRate());
        }
    }

    void Configure(AmUInt64 frameCount, AmUInt16 channelCount) override
    {
        ProcessorNodeInstance::Configure(frameCount, channelCount);

        _wet = AudioBuffer(frameCount, 2);

        if (_reverb != nullptr)
            _reverb->Configure(frameCount);
    }

    // The node renders on the speakers of the output, whatever the channels of the sound
    AmUInt16 GetOutputChannelCount() const override { return GetPipelineOutputLayout().GetChannelCount(); }

    const AudioBuffer* Process(const AudioBuffer* input) override
    {
        if (_reverb == nullptr || input == nullptr)
            return nullptr;

        const Room room = GetLayer()->GetRoom();
        if (!room.Valid() || !UpdateRoomParameters(room))
        {
            // Don't play the end of this reverberation in the next room
            if (_playing)
                _reverb->Reset();

            _playing = false;
            return nullptr;
        }

        _playing = true;

        const AmUInt64 frames = input->GetFrameCount();
        _wet.Clear();
        _reverb->Process(*input, _wet, frames, GetLayer()->GetSampleRate());

        // How much of the sound is heard in this room
        const AmReal32 gain = GetLayer()->GetRoomGain();

        const ChannelLayout& layout = GetPipelineOutputLayout();
        const AmInt32 left = layout.FindSpeaker(eSpeaker_FrontLeft);
        const AmInt32 right = layout.FindSpeaker(eSpeaker_FrontRight);

        _output.Clear();
        for (AmUInt64 i = 0; i < frames; ++i)
        {
            if (left >= 0 && right >= 0)
            {
                _output[left][i] = _wet[0][i] * gain;
                _output[right][i] = _wet[1][i] * gain;
            }
            else
            {
                _output[0][i] = 0.5f * (_wet[0][i] + _wet[1][i]) * gain;
            }
        }

        return &_output;
    }

private:
    bool UpdateRoomParameters(const Room& room)
    {
        AmReal32 area = 0.0f;
        AmReal32 absorbingArea = 0.0f;

        for (AmSize i = 0; i < kAmRoomSurfaceCount; ++i)
        {
            const auto wall = static_cast<eRoomWall>(i);

            // The material has one coefficient for each frequency band: use their average
            AmReal32 absorption = 0.0f;
            for (const AmReal32 coefficient : room.GetWallMaterial(wall).m_absorptionCoefficients)
                absorption += coefficient / 9.0f;

            area += room.GetSurfaceArea(wall);
            absorbingArea += room.GetSurfaceArea(wall) * absorption;
        }

        // Walls which absorb everything don't reverberate
        if (area <= 0.0f || absorbingArea >= area)
            return false;

        _reverb->SetRoomParameters(4.0f * room.GetVolume() / area, absorbingArea / area);
        return true;
    }

    std::shared_ptr<ReverbInstance> _reverb;
    AudioBuffer _wet;
    bool _playing = false;
};

class CombReverbNode final : public Node
{
public:
    CombReverbNode()
        : Node("Comb")
    {}

    std::shared_ptr<NodeInstance> CreateInstance() const override
    {
        return ampoolshared(eMemoryPoolKind_Amplimix, CombReverbNodeInstance);
    }

    bool CanConsume() const override { return true; }
    bool CanProduce() const override { return true; }
    AmSize GetMinInputCount() const override { return 1; }
    AmSize GetMaxInputCount() const override { return 1; }

    // The node chooses its own output channels
    eNodeChannelPolicy GetChannelPolicy() const override { return eNodeChannelPolicy_Custom; }
};
```

Register the node alongside the reverb algorithm, before `amEngine->Initialize()`:

```cpp
Reverb::Register(std::make_shared<CombReverb>());
Node::Register(std::make_shared<CombReverbNode>());
```

Then add it to your [pipeline](../project/pipeline.md), next to the direct sound, and mix them together. For example:

```json
{
  "id": 4,
  "name": "comb_pipeline",
  "nodes": [
    { "id": 1, "name": "Input", "consume": [] },
    { "id": 2, "name": "Attenuation", "consume": [1] },
    { "id": 3, "name": "SpeakerPanning", "consume": [2] },
    { "id": 4, "name": "Comb", "consume": [2] },
    { "id": 5, "name": "Mixer", "consume": [3, 4] },
    { "id": 6, "name": "Output", "consume": [5] }
  ]
}
```

To hear it, play a sound with the `Entity` [scope](../project/sound-object.md#scope) in a [room](../integration/managing-game-objects.md#rooms) with a gain and walls.

## Room Parameters

`SetRoomParameters(roomSize, absorption)` is called at each audio block while the sound is in a room, so it must be fast. In the built-in nodes, as in the one above:

- `roomSize` is the mean distance between two reflections, in **meters**. It is computed from the volume and the surface of the room (`4 * volume / surface`).
- `absorption` is the part of the energy the walls absorb, from `0` to `1`. It depends on the [wall materials](../integration/managing-game-objects.md#wall-materials), and on the size of each wall.

The comb filter above uses `roomSize` for the delay between two reflections, and `absorption` for what remains after each of them. This gives the decay time expected from the room.

## Thread Safety

Like pipeline nodes and resamplers, `Process()` runs on the audio thread. It must be lock-free, allocation-free, and deterministic. `Initialize()` and `Configure()` run on the game thread and may allocate — do all your sizing there, as `CombReverbInstance` does.

## Next Steps

- Review the [Built-in Pipeline Nodes Reference](../reference/pipeline-nodes.md#reverbnode) for how `ReverbNode` dispatches to a reverb algorithm.
- Learn how [Rooms](../integration/managing-game-objects.md#rooms) shape the parameters your reverb receives.
- Explore the built-in `Freeverb`, `Dattorro`, and `RoomReverb` implementations in the SDK source for production-grade examples.
