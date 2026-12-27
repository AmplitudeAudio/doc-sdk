---
title: Custom Driver
description: Learn how to extend the Engine by implementing a custom audio Driver for outputting sound to a physical device.
diataxis: tutorial
---

This tutorial walks you through creating a custom audio driver for the Amplitude engine. You will build a **Timer Driver** — a simple cross-platform driver that renders the audio on a fixed interval, without any device — and learn how to register it so the engine can use it for playback.

## Architecture Overview

In Amplitude, a **Driver** is the bridge between the engine's mixer and the physical audio hardware. To create a custom driver, you need one class that inherits from `Driver`:

```mermaid
classDiagram
    class Driver {
        +Open(device) bool
        +Close() bool
        +EnumerateDevices(devices) bool
        +GetName() AmString
        +GetDeviceDescription() DeviceDescription
    }
```

The driver is responsible for:

1. **Opening** the audio device with the requested format (sample rate, channels, buffer size).
2. **Rendering** the audio with a callback or thread that periodically calls `Amplimix::MixInterleaved()`.
3. **Closing** the device cleanly when the engine shuts down.
4. **Enumerating** available devices so users can select which one to use.

## Step 1: Define the Driver Class

Create a header file for your custom driver:

```cpp
// TimerDriver.h

#pragma once

#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

#include <atomic>

using namespace SparkyStudios::Audio::Amplitude;

class TimerDriver final : public Driver
{
public:
    TimerDriver();
    ~TimerDriver() override;

    bool Open(const DeviceDescription& device) override;
    bool Close() override;
    bool EnumerateDevices(std::vector<DeviceDescription>& devices) override;

    bool IsRunning() const { return _running; }

private:
    bool _initialized;
    std::atomic<bool> _running; // Read by the mixing thread
    AmThreadHandle _thread;
};
```

And the implementation:

```cpp
// TimerDriver.cpp

#include "TimerDriver.h"

#include <chrono>
#include <thread>
#include <vector>

static void timer_mix_thread(void* param)
{
    using Clock = std::chrono::steady_clock;

    const auto* driver = static_cast<TimerDriver*>(param);
    auto* engine = Engine::GetInstance();
    auto* mixer = engine->GetMixer();

    const DeviceDescription device = driver->GetDeviceDescription();
    const auto channels = static_cast<AmUInt32>(device.mRequestedOutputChannels);

    // The buffer size counts the samples of all the channels
    const AmUInt32 frames = device.mOutputBufferSize / channels;

    // The largest formats use 4 bytes per sample
    std::vector<AmUInt8> buffer(static_cast<size_t>(frames) * channels * 4);

    const auto period = std::chrono::duration_cast<Clock::duration>(
        std::chrono::duration<double>(static_cast<double>(frames) / device.mRequestedOutputSampleRate));
    auto deadline = Clock::now();

    while (driver->IsRunning() && !engine->IsStopping())
    {
        // Render the next chunk of audio, in the format requested by the game
        mixer->MixInterleaved(buffer.data(), frames);

        // A real driver gives the buffer to the audio device here

        // Wait until the device would need the next chunk
        deadline += period;
        std::this_thread::sleep_until(deadline);

        // After a long stall, like a breakpoint, start again from now instead of rendering all the late chunks at once
        if (const auto now = Clock::now(); now - deadline > std::chrono::milliseconds(100))
            deadline = now;
    }
}

TimerDriver::TimerDriver()
    : Driver("Timer")
    , _initialized(false)
    , _running(false)
    , _thread(nullptr)
{}

TimerDriver::~TimerDriver()
{
    Close();
}

bool TimerDriver::Open(const DeviceDescription& device)
{
    if (_initialized)
        return true;

    m_deviceDescription = device;

    // The game wants the layout of the device: ours is stereo
    if (m_deviceDescription.mRequestedOutputChannels == PlaybackOutputChannels::Default)
        m_deviceDescription.mRequestedOutputChannels = PlaybackOutputChannels::Stereo;

    // Tell the mixer what the device really uses
    amEngine->GetMixer()->UpdateDevice(
        0, "Timer Virtual Device", m_deviceDescription.mRequestedOutputSampleRate, m_deviceDescription.mRequestedOutputChannels,
        m_deviceDescription.mRequestedOutputFormat);

    m_deviceDescription.mDeviceState = eDeviceState_Opened;
    CallDeviceNotificationCallback(eDeviceNotification_Opened, m_deviceDescription, this);

    // Start the mixing thread
    _running = true;
    _thread = Thread::CreateThread(timer_mix_thread, this);
    _initialized = true;

    {
        // The mixing thread can read the description from now on
        const std::lock_guard lock(m_deviceDescriptionMutex);
        m_deviceDescription.mDeviceState = eDeviceState_Started;
    }

    CallDeviceNotificationCallback(eDeviceNotification_Started, GetDeviceDescription(), this);

    return true;
}

bool TimerDriver::Close()
{
    if (!_initialized)
        return true;

    CallDeviceNotificationCallback(eDeviceNotification_Stopped, GetDeviceDescription(), this);

    // Stop the mixing thread, and wait for its end
    _running = false;
    Thread::Wait(_thread);

    m_deviceDescription.mDeviceState = eDeviceState_Closed;
    _initialized = false;

    CallDeviceNotificationCallback(eDeviceNotification_Closed, m_deviceDescription, this);
    return true;
}

bool TimerDriver::EnumerateDevices(std::vector<DeviceDescription>& devices)
{
    // Report a single virtual device
    DeviceDescription device{};
    device.mDeviceID = 0;
    device.mDeviceName = "Timer Virtual Device";
    device.mDeviceState = eDeviceState_Closed;
    device.mDeviceOutputChannels = PlaybackOutputChannels::Stereo;
    device.mDeviceOutputFormat = PlaybackOutputFormat::Float32;
    device.mDeviceOutputSampleRate = 48000;

    devices.push_back(device);
    return true;
}
```

## Step 2: Register the Driver

Before initializing the engine, register your driver and optionally set it as the default:

```cpp
#include "TimerDriver.h"

int main(int argc, char* argv[])
{
    // ... initialize memory manager, file system, etc.

    // Register built-in extensions
    Engine::RegisterDefaultExtensions();

    // Register the custom driver
    Driver::Register(std::make_shared<TimerDriver>());

    // Optionally make it the default driver
    Driver::SetDefault("Timer");

    // Now initialize the engine
    amEngine->Initialize(AM_OS_STRING("pc.config.amconfig"));
}
```

The driver named in the engine configuration file is used first. The default one is used when this field is not set, or when its driver is not registered:

```json
{
  "driver": "Timer"
}
```

This is an excerpt, see the [engine configuration](../project/engine-config.md) for the other settings.

## Step 3: Device Notifications

Your driver should call `CallDeviceNotificationCallback()` at the appropriate times to inform the engine about device state changes:

| Notification | When to call |
|--------------|--------------|
| `eDeviceNotification_Opened` | After the device is successfully opened. |
| `eDeviceNotification_Started` | After playback begins. |
| `eDeviceNotification_Stopped` | Before stopping playback. |
| `eDeviceNotification_Closed` | After the device is fully closed. |
| `eDeviceNotification_Rerouted` | When the system changes the active device (e.g., headphones plugged in). |

The engine uses these notifications to update internal state and to forward them to any user-registered callbacks.

## The Mix Loop

The heart of any driver is the mix loop. In the example above, a dedicated thread repeatedly calls:

```cpp
mixer->MixInterleaved(buffer.data(), frames);
```

`MixInterleaved()` renders all the playing sounds into your buffer. The samples are interleaved, in the format and the channels the game [requested](../project/engine-config.md#output). When nothing plays, the buffer is filled with silence.

Most audio APIs (e.g., CoreAudio, WASAPI, AAudio, ALSA) call you back when they need audio. Give the buffer of the device to `MixInterleaved()` in that callback, instead of creating a thread. If the device expects another format, the driver must convert the audio.

## Buffer Size and Latency

The buffer size directly affects latency:

| Buffer Size | Latency at 48kHz | Use Case |
|-------------|------------------|----------|
| 128 frames | ~2.7ms | Low-latency games, rhythm games |
| 512 frames | ~10.7ms | General games |
| 1024 frames | ~21.3ms | Turn-based games, ambient apps |
| 2048 frames | ~42.7ms | Background music, non-interactive |

A frame has one sample for each channel. The game sets the buffer size with [`output.buffer_size`](../project/engine-config.md#buffer_size), which counts the samples of all the channels: divide it by the number of channels to get the frames.

## Thread Safety

The mix thread runs independently of the main game thread. You do not need to add synchronization around `mixer->MixInterleaved()` — the mixer handles thread safety internally. Call it from a single thread.

The engine calls `Open()` and `Close()` from the game thread. `m_deviceDescription` can be read by other threads through `GetDeviceDescription()`, so lock `m_deviceDescriptionMutex` to modify it while the device is open.

Read the device description once, before the loop: `GetDeviceDescription()` locks and copies it. For the same reason, avoid locks, memory allocations, and logs in the loop.

## Next Steps

- Review the [Null Driver](https://github.com/AmplitudeAudio/sdk/blob/main/src/Core/Drivers/Null/Driver.cpp) in the SDK for the simplest possible reference implementation.
- Review the [MiniAudio Driver](https://github.com/AmplitudeAudio/sdk/blob/main/src/Core/Drivers/MiniAudio/Driver.cpp) for a full-featured cross-platform example.
- Explore the [Driver API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_driver.md) for the full interface.
- Learn how to write [custom codecs](custom-codec.md) to play new audio formats.
